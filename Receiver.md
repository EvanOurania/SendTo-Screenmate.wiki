# Receiver

Everything starts in `NtfyListenerService`, a foreground service that keeps the connection to the ntfy topic open (see [Messaging](Messaging)) and handles each message that arrives.

## The service

- **Foreground service of type `specialUse`.** Not `dataSync`: since Android 15 a `dataSync` service may run only 6 hours a day and can't be started at boot, while this one must run all the time.
- **Started** by the app (*Generate Topic and Key*, or the start button shown while it isn't running), and by `BootReceiver` on `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED` (Android stops the service when the app is updated and doesn't restart it) and `QUICKBOOT_POWERON` (fast boot used instead of `BOOT_COMPLETED` by some devices, e.g. car head units). `BootReceiver` starts it only if a topic is saved.
- **`START_STICKY`**: Android restarts it if it kills it.
- **Partial wake lock**, taken with a 24-hour timeout and renewed every 12 hours, for as long as the service runs.
- *Disable Battery Optimization* in the app asks Android not to restrict it.

### Staying connected

| Situation | What happens |
|---|---|
| Connection fails or drops | Notification "Connection lost. Retrying…", new attempt after 5 s, then 10, 20, 40, up to 60 s while the server stays unreachable |
| A network becomes available while waiting | The wait ends at once (`networkAvailable` channel, fed by a `ConnectivityManager.NetworkCallback`) |
| The device switches network (Wi-Fi ↔ mobile data) | Immediate reconnection, without waiting for the old connection to time out |
| Nothing arrives for 90 s | The connection is considered dead and reopened (ntfy sends a keepalive every 45 s) |
| HTTP error from the server | Notification with the error code, new attempt after 10 s |
| Topic, server or key changed in the settings | Reconnection 1.5 s after the last change, so typing doesn't cause one reconnection per character |
| Topic missing or invalid | The service waits, showing it in the notification |

### The notification

- **Title**: "Listening", or the status when something is wrong (connection lost, server error, message ignored…).
- **Text**: the title of the last link received.
- **Buttons**, each one can be hidden in the settings: *Restart* (shown by default), *Stop* (hidden by default) and *Reopen Last Link* (shown by default).
- *Reopen Last Link* opens a location through `ChooserActivity`, because only an activity makes the notification shade close; with the overlay permission the activity just hands over to the overlay chooser. Other links open with their default app.

## What happens to each message

`processLine` handles every line of the stream:

1. **Resume point.** The message's `time` and `id` are saved, so that a reconnection resumes right after it.
2. **Decryption**, or the message is ignored (see [Messaging](Messaging#encryption)).
3. **Delivery receipt** on `<topic>_ack`, if the message is at most 60 s old.
4. **Parsing** into an `IncomingMessage` (below). A message without a link or text is dropped.
5. **History**: title and link are added at the top, with the message's time. At most 100 entries; the same link with the same time isn't added twice.
6. **Notification**: the message becomes the last link, for the text and the *Reopen* button.
7. **Too old?** If the message is more than 30 minutes older than the newest one seen (both times from the server's clock, so the device's clock doesn't matter), nothing else happens: it stays in the history. This covers links sent while the screen was off.
8. **Burst.** The rest waits 500 ms and is cancelled if another message arrives meanwhile. After a reconnection ntfy replays the missed messages in a quick burst: only the newest one opens.
9. **Auto-copy** of the link to the clipboard, if enabled (on by default). Writing the clipboard from the background is allowed; only reading it isn't. Skipped when Copy is the default app and the delay is 0, which copies anyway: the toast shows once.
10. **Opening**, depending on `IncomingMessage.openAction`:

| Case | `OpenAction` | What happens |
|---|---|---|
| Not a location (e.g. a web page) | `DEFAULT_APP` | Opened with its default app, usually the browser |
| Location, auto-open delay 0 and a default app set | `NAVIGATOR` | Opened straight from the service in the default app (or copied, if Copy is the default), without the chooser. This keeps a split screen intact. It goes through `NavigatorLauncher`, the same code as the chooser's buttons |
| Any other location | `CHOOSER` | The [chooser](Chooser-and-navigation-apps), with its countdown |

A **location** is a message containing a Google Maps link, or whose link is a `geo:` link. The default app and the delay come from the settings for that kind of location: Google Maps links, or addresses and coordinates.

### `IncomingMessage`

| Field | Content |
|---|---|
| `targetUrl` | The `url` of the JSON, or the whole message if it isn't JSON |
| `displayTitle` | The `title` of the JSON, possibly empty |
| `refinedTitle` | `displayTitle`, or the place name found in a `/maps/place/<name>` link when the title is empty or the generic `Location`. Used for the history and the notification |
| `isMapsLink` | The message contains a Google Maps link |
| `rawMapsUrl` | The `http(s)` link to give to the navigation apps (the first one in the message if `url` has none) |
| `finalUrl` | The link to open and to reopen from the notification. A map link written without `http`/`geo:` becomes `geo:0,0?q=<link>` |

## History

The *History* tab lists the last 100 messages with their title, link and time. Tapping a location opens the chooser (with the original title, so that dropped pins are recognised). Tapping another link opens it with its default app. With the auto-open delay at 0 the chooser is skipped here too, and the default navigation app opens directly.

## Settings (DataStore `receiver_settings`)

| Key | Default | Meaning |
|---|---|---|
| `ntfy_server`, `ntfy_topic`, `secret_key` | `https://ntfy.sh`, empty, empty | Connection, shown in the QR code for the Sender |
| `auto_open_delay` | 5 | Countdown in seconds, 0 to 30. 0 skips the chooser |
| `auto_open_maps_app`, `auto_open_geo_app` | `waze` | Default app for Google Maps links and for addresses/coordinates: `none` (ask every time), `maps`, `waze`, `copy`, or another app's package name |
| `chooser_maps_apps`, `chooser_geo_apps` | `{maps, waze, copy}` | The apps the chooser shows for each kind of location. A list saved by v1.3.0 has no `copy`: Copy is then hidden until ticked |
| `share_apps` | empty | Apps that only take shares, added with *Add App*; they appear in both lists |
| `waze_start_navigation` | on | Waze starts navigating right away (`navigate=yes`) |
| `waze_route_first_stop` | off | For a route with several stops, Waze goes to the first stop instead of the destination |
| `copy_to_clipboard` | on | Auto-copy |
| `only_encrypted` | off | Ignore plain text messages |
| `show_restart_button`, `show_stop_button`, `show_reopen_button` | on, off, on | Notification buttons |
| `last_message_id`, `last_message_time` | | Resume point (see [Messaging](Messaging#listening-receiver)) |

Until version 1.2.2 the default app could be `other` ("let Android pick the app"). That option is gone: a saved `other` is read as `none`.

The *History* is stored separately, as a JSON array in the DataStore `history_settings`.

## Permissions

| Permission | Why |
|---|---|
| Display over other apps (`SYSTEM_ALERT_WINDOW`) | Draw the chooser as an overlay, and start activities from the background. Without it the chooser is an activity |
| Ignore battery optimizations | Keep the service running |
| `POST_NOTIFICATIONS` | The service's notification |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED` | The always-on service |
| `BROADCAST_CLOSE_SYSTEM_DIALOGS` | Close the notification shade after *Restart* and *Stop* |
| `<queries>` for Google Maps, Waze, apps handling `geo:` and apps taking `text/plain` shares | See which navigation apps are installed, and which apps can be added with *Add App* (Android 11+ package visibility) |
