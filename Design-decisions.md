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

### Google Maps gets the link as it is

From v1.1.108 until v1.3.0, Google Maps got a `geo:` pin instead of a full Google Maps link whenever the link had coordinates, without a stated reason. A place lost its card, a route its stops (only the destination was kept), a `geo:` link its label. And in `/maps/dir/<stops>/@<lat,lon>,<zoom>z/…` the `@` coordinates are the center of the map shown, somewhere along the route: for a route without route details they were taken as the destination, putting the pin halfway (fixed in v1.2.2 by using the destination).

**Decision (v1.4.0):** Google Maps gets the link as it is, like the shared short links, which it already got expanded but unchanged. The map center problem can't happen anymore. Only a short link is still expanded, since Google Maps can't open it.

### Waze takes a single point

Waze can't take a route with several stops, and ScreenMate builds its link, so ScreenMate decides where it goes. The map center isn't used for that, for the reason above.

**Decisions (v1.4.0):**
- The user chooses between the route's final destination (the default, as before) and its first stop after the start. The Waze button says which one, for routes with stops in between.
- The user chooses whether Waze starts navigating right away (`navigate=yes`, the default, as before) or just shows the place.
- Google Maps and the other apps get the whole route: some can handle it, and reducing it to one point would take that away from them.

The same "start navigating right away" option was considered for Google Maps. It would need rewriting the link into a navigation link (`?api=1&destination=…&dir_action=navigate`): the route's start would be dropped (navigation starts from the user's location), Google allows at most 3 stops in between on mobile and may ignore them, and named places, whose full link has no coordinates, would be found by name and address. It was left out: Google Maps keeps showing the place or the route, then "Start".

### Apps that only take shares

ScreenMate Dash gets locations from Google Maps' *Share* button, but it declares only `ACTION_SEND`, not that it can open links, so it wasn't found among the map apps. Almost every app takes shared text (56 on the Xiaomi), so they can't be listed by themselves.

**Decision (v1.4.0):** the user adds such apps with *Add App*. The chooser shares the location with them as Google Maps shares a place: the title, then the short link as it was sent.

### ABRP charger links can't go to another app

A link like `https://abetterrouteplanner.com/?charger_id=810889577` contains only ABRP's id of the charger, and ABRP shares nothing else. The page it opens is the same for every charger: name and position are loaded afterwards from ABRP's servers, with the site's own access key. ABRP's public API has no call to get a charger by its id, and its keys must be requested from Iternio. So such links keep opening with their default app, ABRP itself when it's installed.

## The chooser

- **An overlay, not an activity.** An activity pauses the apps below it and gets a task of its own, so a split screen flickers when it closes. `ChooserActivity` remains for devices without the overlay permission, and for the notification's *Reopen* button, because only an activity makes the notification shade close.
- **Delay 0 opens from the service**, with only `FLAG_ACTIVITY_NEW_TASK` and `FLAG_ACTIVITY_SINGLE_TOP`, again to keep a split screen intact.
- **No button moves.** A version that found "Other apps" while the chooser was open made the card grow under the user's finger. Placeholders or delaying the whole chooser were considered; the user choosing the apps in the settings made every button known in advance (v1.3.0).
- **The default app comes first** and is highlighted; it can't be hidden, and the last shown app can't be unticked, so the chooser is never empty.
- **Copy is an option (v1.4.0)**, like an app: it can be hidden, or be the default, in which case it comes first and the countdown copies the link.
- **One code path for opening (v1.4.0).** With delay 0 the service used to build the links and start the apps with its own copy of the logic, which already got out of step once. It now uses `NavigatorLauncher`, like the chooser's buttons.
- **"Default App" is gone (v1.3.0).** It meant "let Android pick", which, as above, means Google Maps for Google Maps links on Android 12+. The user picks a specific app instead.
- **The fade-in includes the shadow.** With `Surface(shadowElevation = …)` inside a fading `graphicsLayer`, the shadow appeared at once. The shadow is now cast by the fading layer itself.

## History and favorites

- **The swipes copy Gmail's**, measured on a screen recording: a pill with the action's colors grows behind the card, and past the threshold the phone vibrates and the icon moves. The threshold is 96 dp, farther than Gmail's 56, so that a short swipe doesn't delete.
- **Only where the card is let go counts**, never the speed of a flick. Otherwise a short flick deleted, and the bin moved only as the card flew off.
- **A swipe's state is remembered, not saved.** `SwipeToDismissBox` deletes an entry whenever it shows it swiped away, and again whenever its callback changes meanwhile. With a saved state, an entry put back with *Undo* came back swiped away and was deleted again. So the state is only remembered, and the callback stays the same.
- **The cards are opaque.** Their half-transparent color is composed over the screen's background: they look the same, but the delete background shows only as a card is swiped away.
- **Side by side from the width actually available** (`BoxWithConstraints`): `LocalWindowInfo.containerSize` lagged one rotation behind.

## Shortcuts

- **A shortcut carries only its id.** `ChooserActivity` reads the shortcut from the app's list, so editing a shortcut changes the one on the Home screen. In the first development builds a shortcut carried the link instead; those shortcuts are imported at each start, as long as there are any.
- **Android 8+ only.** On Android 7, a launcher adds shortcuts by a broadcast that needs the `INSTALL_SHORTCUT` permission, and the shortcut's activity must be exported: any app could then start `ChooserActivity` with any link.
- **Deleting disables.** An app can't remove a pinned shortcut. A disabled one stays on the Home screen greyed out, and says it was deleted, rather than opening something that no longer exists. *Undo* enables it again.
- **The place chooser is a window over the Home screen** when the overlay permission is there. HyperOS blurs the Home screen and hides its icons behind an activity started from it, even a transparent one.
- **The delay goes with the navigation apps.** A shortcut either has the settings' navigation apps and delay, or its own of both. The shortcuts of the first development builds navigated right away, so they're imported with their own settings and a delay of 0.
- **Usage counts are kept apart from the history**, which holds only what was received and can be cleared. They count openings too, from anywhere. A place opened as it arrives counts once: by itself or from the chooser that showed up, it's the same use.
- **Theme-colored icons are made again at the app's start.** A launcher doesn't redraw a bitmap icon when the theme changes, and the app learns of the change only when it runs.
- **The notification opens `ChooserActivity` (v1.5.0)**, even to open the app: only an activity closes the notification shade. The activity reads the setting when the notification is tapped, so changing it needs no new notification. It starts `MainActivity` in its own task: in the activity's task, the app would be left out of the recent apps.

## Messaging

- **The receipt stream is opened before publishing**, because ntfy.sh stores messages a second or two after receiving them (see [Messaging](Messaging#delivery-receipts)).
- **Resuming by message id**, which is exclusive, rather than by time, which is inclusive and delivered the last message twice. `since=none` on the very first connection, so that a new Receiver doesn't replay the topic's history.
- **Only the newest message of a burst opens**, and only if it's at most 30 minutes old by the server's clock: after a long disconnection the user doesn't want every missed place to open in turn, nor a place sent hours ago.
- **Wrong key versus plain text** is told apart by the message's shape, so that a message from a Sender with a stale key is rejected instead of opened as gibberish.
- **ntfy's 4096-byte limit** is checked on the Sender, since a longer message would become an attachment the Receiver ignores.

## The service

- **`specialUse` instead of `dataSync`**: Android 15 limits `dataSync` services to 6 hours a day and forbids starting them at boot.
- **Restarted after an update** (`MY_PACKAGE_REPLACED`) and on **fast boot** (`QUICKBOOT_POWERON`), which car head units often use instead of a real boot. On HyperOS (Xiaomi) without the *Autostart* permission the system blocks `MY_PACKAGE_REPLACED` ("process is not permitted to auto start"): after an update the listener stays stopped until the app is opened.

## The build

- **R8 for the Receiver's release build (v1.5.0)**: Compose runs optimized, so scrolling is smoother, and the APK is about a quarter of the size. Names aren't obfuscated (`-dontobfuscate`), so that a crash's stack trace can be read without that build's mapping file.
