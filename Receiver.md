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
- **Tapping the notification** opens `ChooserActivity` too (`EXTRA_FROM_NOTIFICATION`), which reads the setting *Tapping the notification opens* only then, so changing it needs no new notification. It runs the chosen [shortcut](Shortcuts) as from the Home screen, or else starts `MainActivity` in its own task on the history or the favorites. A shortcut since deleted opens the history.

## What happens to each message

`processLine` handles every line of the stream:

1. **Resume point.** The message's `time` and `id` are saved, so that a reconnection resumes right after it.
2. **Decryption**, or the message is ignored (see [Messaging](Messaging#encryption)).
3. **Delivery receipt** on `<topic>_ack`, if the message is at most 60 s old.
4. **Parsing** into an `IncomingMessage` (below). A message without a link or text is dropped.
5. **History**: title and link are added at the top, with the message's time. At most 300 entries (100 up to v1.5.0); the same link with the same time isn't added twice. A place newly added also counts as received for the shortcuts' [usage counts](Shortcuts#usage-counts).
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

A **location** is a message containing a Google Maps link, or whose link is a `geo:` link (`MapsUtils.isLocationLink`). The default app and the delay come from the settings for that kind of location: Google Maps links, or addresses and coordinates.

### `IncomingMessage`

| Field | Content |
|---|---|
| `targetUrl` | The `url` of the JSON, or the whole message if it isn't JSON |
| `displayTitle` | The `title` of the JSON, possibly empty |
| `refinedTitle` | `displayTitle`, or the place name found in a `/maps/place/<name>` link when the title is empty or the generic `Location`. Used for the history and the notification |
| `isMapsLink` | The message contains a Google Maps link |
| `rawMapsUrl` | The `http(s)` link to give to the navigation apps (the first one in the message if `url` has none) |
| `finalUrl` | The link to open and to reopen from the notification. A map link written without `http`/`geo:` becomes `geo:0,0?q=<link>` |

## Pairing

*Generate Topic and Key* makes a random topic (`sm_` and 16 hexadecimal characters) and a random 256-bit key, starts the listener and shows the QR code. Below it, the server, the topic and the encryption key are text fields; the topic and the key have a button that copies them. Android 13+ is told the key is sensitive, so its clipboard preview doesn't show it.

A key typed by hand loses its spaces and line breaks, and is saved only when it's whole (Base64 of 32 bytes, 44 characters, as `CryptoManager.isValidKey` checks) or empty. Until then the previous key stays in use, and the field says so. The listener reconnects with each key saved.

The QR code (*Show QR code for the Sender*) holds `server|topic|key`, or `server|topic` without a key. It then says that links travel unencrypted, and the Sender turns encryption off when it scans it.

## History and favorites

The **History** tab lists the last 300 messages with their title, link and time, the newest first. The **Favorites** tab lists the links saved from it. On screens at least 600 dp wide they're side by side under one tab. This is decided by the width actually available, so rotating switches at once.

Tapping an entry (`openSavedLink`): a location opens the chooser, with the saved title so that dropped pins are recognised; with delay 0 the default navigation app opens directly. A web link opens with its default app. Anything else, or a link no app opens, is copied.

**Swipes**, as in Gmail (`SwipeableCard`):

| | History | Favorites |
|---|---|---|
| To the right | Delete, with *Undo* | Delete, with *Undo* |
| To the left | Add to the favorites (a star marks it in the history) | Pin, or unpin a pinned one |

A pill with the action's colors fills the space the card uncovers. Past the threshold (96 dp) the phone vibrates and the icon moves: the bin's lid lifts, the star pops. Only where the card is let go counts, never the speed of a flick. A deleted card flies off and its row collapses. For the actions to the left the card springs back. *Undo* is for the last deletion only, and puts the entry back in its place.

**Long press**: a menu with *Rename* (favorites only: their name comes from the history) and, for a place, *Add to Home screen* (see [Shortcuts](Shortcuts#on-the-home-screen)).

**Favorites order**: the pinned ones first, in the order they're dragged into, then the others sorted as chosen in the top bar: alphabetically, by date added (the default), by last opened or by times opened. Opening counts only from the Favorites tab.

**Add to favorites from any app**: `ShareToFavoritesActivity`, labelled *Add to favorites*, is in Android's *Share* menu for `text/*`. It saves the shared link straight to the favorites, with only a toast, "Added to favorites" or "Already in favorites". `SharedLink.parse` gives it the title it would get if it had been shared with the Sender: the subject some apps give, else the text before the link (the place name in a Google Maps share), else the place name in the link or a `geo:` link's label. Text without a link is saved as it is, as the history would keep it.

A link is in the favorites only once.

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
| `notification_tap` | `history` | What tapping the notification opens: `history`, `favorites` or `shortcut:<id>`. Until it's saved, `notification_opens_favorites`, from development builds where only the history or the favorites could be chosen, is still read |
| `last_message_id`, `last_message_time` | | Resume point (see [Messaging](Messaging#listening-receiver)) |

The keys from `auto_open_delay` to `waze_route_first_stop` are the section *Navigation Apps and Auto-Open*, read and saved as a whole (`NavigatorSettings`). A shortcut can have its own copy of them (see [Shortcuts](Shortcuts)).

Until version 1.2.2 the default app could be `other` ("let Android pick the app"). That option is gone: a saved `other` is read as `none`.

The other data is stored apart, each as JSON in a DataStore of its own:

| DataStore | Key | Content |
|---|---|---|
| `history_settings` | `history_items` | The history: `title`, `url`, `timestamp` (milliseconds; entries saved in seconds by old versions are read as such) |
| `favorites` | `favorite_items`, `sort` | The favorites: `title`, `url`, `addedAt`, `lastOpenedAt`, `openCount`, `pinned`, `pinOrder`; and the sort chosen |
| `shortcuts` | `shortcut_items`, `theme_colors` | The [shortcuts](Shortcuts#what-a-shortcut-is), and the theme colors their icons were made with |
| `destination_stats` | `stat_items`, `seeded` | The [usage counts](Shortcuts#usage-counts) |

## Permissions

| Permission | Why |
|---|---|
| Display over other apps (`SYSTEM_ALERT_WINDOW`) | Draw the chooser as an overlay, and start activities from the background. Without it the chooser is an activity |
| Ignore battery optimizations | Keep the service running |
| `POST_NOTIFICATIONS` | The service's notification |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED` | The always-on service |
| `BROADCAST_CLOSE_SYSTEM_DIALOGS` | Close the notification shade after *Restart* and *Stop* |
| `<queries>` for Google Maps, Waze, apps handling `geo:` and apps taking `text/plain` shares | See which navigation apps are installed, and which apps can be added with *Add App* (Android 11+ package visibility) |

The photos for the shortcuts' icons come from the system photo picker, which needs no permission.
