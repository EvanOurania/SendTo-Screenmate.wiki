# Design decisions

Why things are done the way they are. Most of the navigation-related findings come from tests on two Receiver devices in October 2026: an LG G7 with Android 10 (Google Maps 26.38) and a Xiaomi with Android 16 (Google Maps 26.40). [Debugging on a device](Debugging-on-a-device) has the commands used.

## Navigation apps

### Google Maps can't open its own short links

Google Maps links shared from the app are short links, `https://maps.app.goo.gl/…`. Google Maps declares the full links (`www.google.com/maps/…`, `maps.google.com/…`) but **not** `maps.app.goo.gl`: those belong to Google Play services, which declares `*.app.goo.gl` (its Dynamic Links handler, `AppInviteAcceptInvitationActivity`). Asking Android to resolve a short link addressed to Google Maps returns "No activity found", on both devices; the full link resolves to `MapsActivity`.

Until v1.2.1 the *Google Maps* button sent the short link to Google Maps. The start failed, `NavigatorLauncher` fell back to "let Android pick an app", and the link reached Google Maps indirectly. Nobody noticed, until GeoShare was set to open Google Maps links and the button started opening GeoShare.

**Decision (v1.2.2):** short links are expanded by the app itself, and Google Maps gets the full link. It opens it with the place card, like the short link used to.

### On Android 12+, Play services sends short links to Google Maps, always

On the Android 16 device, opening a short link without naming an app goes to Play services, which expands it and starts the full link **addressed to Google Maps** (`pkg=com.google.android.apps.maps` in the log). No default-app setting changes that. On Android 10 Play services doesn't handle these links, and they went to GeoShare.

**Decision (v1.2.2):** every app other than Google Maps also gets the full link, never the short one.

### Android 12+ hides apps that aren't "verified" for a link

For a link whose domain an app has verified (Google Maps for Google's domains, Waze for `waze.com`), Android 12+ resolves and lists **only that app**, even when the query asks for all matches (`MATCH_ALL`). GeoShare can open Waze links when addressed directly, but it doesn't appear in the list for them. So Android's own "Open with" list, with Google Maps excluded, would be empty for a Google Maps link on a phone with default settings.

A link addressed to a package (`Intent.setPackage`) is resolved within that app only, ignoring both verification and the user's default apps: the *Google Maps* button opened Google Maps even with its "Open supported links" turned off.

**Decisions (v1.3.0):**
- The chooser addresses every button to its app, so the system's default apps don't matter.
- Other navigation apps are found among those that open `geo:` links, which no app owns, and then checked one by one with an explicit intent (see [Finding the other apps](Chooser-and-navigation-apps#finding-the-other-apps)).

The alternative was changing the device's defaults: turning off "Open supported links" for Google Maps and selecting all of GeoShare's 633 domains (one tap each in the settings, or `pm set-app-links-user-selection … true all`). It works for Android's own choice, but changes how Google Maps links open everywhere on the device, and still not for short links on Android 12+.

### Expanding a named place gives no coordinates

Eight real short links were expanded with the app's code. The places with a name shared from the app expanded to `maps.google.com?q=<name, address>&ftid=…` or `/maps/place/<name>/data=!4m2!3m1!1s0x…`: name, address and Google's internal place id, **no coordinates**. Dropped pins, routes and some other shares do have them. One link had expired (404).

**Consequences:**
- For Waze, the full link is used only when it has coordinates or a route; otherwise Waze gets the short link as a search (`waze://?q=<link>`), which is what works best with Waze.
- For Google Maps and the other apps the expansion is needed anyway, to get a link they can open.

### A route's map center isn't its destination

In `/maps/dir/<stops>/@<lat,lon>,<zoom>z/…` the `@` coordinates are the center of the map shown, somewhere along the route. For a route link without route details, the *Google Maps* button used to take them as the destination, putting the pin halfway (until v1.2.1; Waze already used the destination).

**Decision (v1.2.2):** for routes only the destination is used, by coordinates when they are certain, otherwise by name, for both Waze and Google Maps.

## The chooser

- **An overlay, not an activity.** An activity pauses the apps below it and gets a task of its own, so a split screen flickers when it closes. `ChooserActivity` remains for devices without the overlay permission, and for the notification's *Reopen* button, because only an activity makes the notification shade close.
- **Delay 0 opens from the service**, with only `FLAG_ACTIVITY_NEW_TASK` and `FLAG_ACTIVITY_SINGLE_TOP`, again to keep a split screen intact.
- **No button moves.** A version that found "Other apps" while the chooser was open made the card grow under the user's finger. Placeholders or delaying the whole chooser were considered; the user choosing the apps in the settings made every button known in advance (v1.3.0).
- **The default app comes first** and is highlighted; it can't be hidden, and the last shown app can't be unticked, so the chooser is never empty.
- **"Default App" is gone (v1.3.0).** It meant "let Android pick", which, as above, means Google Maps for Google Maps links on Android 12+. The user picks a specific app instead.
- **The fade-in includes the shadow.** With `Surface(shadowElevation = …)` inside a fading `graphicsLayer`, the shadow appeared at once. The shadow is now cast by the fading layer itself.

## Messaging

- **The receipt stream is opened before publishing**, because ntfy.sh stores messages a second or two after receiving them (see [Messaging](Messaging#delivery-receipts)).
- **Resuming by message id**, which is exclusive, rather than by time, which is inclusive and delivered the last message twice. `since=none` on the very first connection, so that a new Receiver doesn't replay the topic's history.
- **Only the newest message of a burst opens**, and only if it's at most 30 minutes old by the server's clock: after a long disconnection the user doesn't want every missed place to open in turn, nor a place sent hours ago.
- **Wrong key versus plain text** is told apart by the message's shape, so that a message from a Sender with a stale key is rejected instead of opened as gibberish.
- **ntfy's 4096-byte limit** is checked on the Sender, since a longer message would become an attachment the Receiver ignores.

## The service

- **`specialUse` instead of `dataSync`**: Android 15 limits `dataSync` services to 6 hours a day and forbids starting them at boot.
- **Restarted after an update** (`MY_PACKAGE_REPLACED`) and on **fast boot** (`QUICKBOOT_POWERON`), which car head units often use instead of a real boot.
