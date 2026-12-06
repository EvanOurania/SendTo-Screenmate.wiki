# Chooser and navigation apps

The chooser is the card that asks which navigation app should open a location, and opens the default one by itself after a countdown. Its UI is `ChooserContent`; `NavigatorLauncher` does the opening; `MapsUtils` reads the links.

## Where it is shown

| Opened from | Link and title it gets |
|---|---|
| A new message (see [Receiver](Receiver#what-happens-to-each-message)) | `rawMapsUrl`, `displayTitle` |
| A history entry or a favorite | The saved link and title |
| *Reopen Last Link* in the notification | `finalUrl` and `refinedTitle` of the last message |
| A [shortcut](Shortcuts) to a place, or a place picked in a shortcut's place chooser | The place's link and name, with the shortcut's settings |

`ChooserOverlay.open` draws it in a window over the other apps (`TYPE_APPLICATION_OVERLAY`) when the app may *Display over other apps*. Otherwise it opens `ChooserActivity`, a transparent activity. The overlay is preferred because opening an activity pauses the apps below it and gives it a task of its own, which makes a split screen flicker when the chooser closes. The overlay provides the lifecycle that Compose would get from an activity, and handles the *Back* button itself.

If the auto-open delay is 0 and a default app is set, both skip the chooser and open the default app (or copy the link, if Copy is the default) right away.

Both take `ChooserOptions`, which `ChooserActivity` gets as extras:
- `fromReceived`: the link has just arrived. An opening then doesn't count again in the shortcuts' [usage counts](Shortcuts#usage-counts), since the arrival already counted.
- `navigator`: a shortcut's own settings (`NavigatorSettings`), used instead of the app's for the buttons, the default app, the delay and the Waze options.

## What it looks like

From top to bottom:
1. The title, "Choose Navigation App".
2. "Auto-opening in N seconds…", or "Auto-copying in N seconds…" when Copy is the default. There's room for it only when the countdown is active when the chooser opens; the room stays until the chooser closes, so that nothing moves.
3. "Warning: This generic pin might not resolve correctly in Waze", only for a Google Maps link whose title is a dropped pin's generic name, and only if Waze is among the buttons.
4. The buttons of the apps shown in the settings: the default one first and highlighted (`primaryContainer`), then Google Maps, Waze, and the other apps by name.
5. *Copy*, below a line, if it's shown and isn't the default (as the default it's the first button).
6. *Cancel*.

For a route with stops before its destination, the Waze button has a second line, "To the first stop" or "To the final destination", following the [Waze settings](#waze). For a short link this is known only once the link is expanded: the line fades in within the button's fixed height, so no button moves.

All the buttons are known before the chooser is drawn: nothing loads afterwards, so no button moves under the user's finger. The card fades in over 400 ms; its shadow is cast by the same graphics layer, so it fades in with it. The colors are those of the history screen: its background for the card, its items' color for the buttons.

Tapping a button stops the countdown, opens the app (or copies) and closes the chooser. *Cancel*, *Back* and tapping outside the card close it without doing anything. When the countdown ends the default app opens.

## Settings

In the Receiver's settings (*Navigation Apps and Auto-Open*) there's one list for **Google Maps links** and one for **addresses/coordinates** (`geo:` links):

```
Default  Show
   ○      ☑    Google Maps
   ●      ☑    Waze
   ○      ☐    Komoot
   ○      ☑    ScreenMate Dash     🗑
   ○      ☑    Copy
   ○           Ask Every Time (None)
+ Add App
```

- **The apps listed** are Google Maps, Waze, the installed apps that can open that kind of location (found by themselves, see [Finding the other apps](#finding-the-other-apps)), the apps added with *Add App*, and Copy.
- **Show** decides which buttons the chooser has. **Default** decides which app opens by itself after the countdown, or with delay 0; *Ask Every Time* means none.
- The default app is always shown: its checkbox stays ticked. Choosing an unticked app as the default ticks it, so it stays in the chooser if another app becomes the default later.
- The last ticked option can't be unticked, so the chooser always has at least one button. Copy counts.
- Each column is as wide as its header (and at least as wide as its button), so *Default* starts at the margin, aligned with the list's title.
- Out of the box: Google Maps, Waze and Copy shown, Waze the default.

**Add App** lists the apps that take shared text (`ACTION_SEND`, `text/plain`), except Google Maps, Waze, the ScreenMate apps and those already listed. Almost every app takes shares (about 55 on a typical phone), so they can't be listed by themselves: the user picks the ones that should get locations, e.g. ScreenMate Dash. An added app appears in **both** lists, ticked in the one it was added from. The bin removes it from both lists and, if it was a default app, sets that list to *Ask Every Time*.

### Waze

Below the two lists, options for Waze only, since its link is the only one ScreenMate builds:
- **Start navigating right away** (on by default). Off, Waze shows the destination and starts navigating when "Go" is tapped.
- **Routes with several stops, goes to**: the final destination (default) or the first stop. Waze takes a single point; Google Maps and the other apps get the whole route.

Google Maps, Waze and Copy are saved as `maps`, `waze` and `copy`, other apps by package name (see the [settings keys](Receiver#settings-datastore-receiver_settings)). Which list applies is decided by `MapsUtils.isGoogleMapsLink` on the chooser's link (`NavigatorSettings.forUrl`).

The whole section, delay included, is `NavigatorSettingsEditor`, which a shortcut's editor shows too for its own settings. The apps added with *Add App* are the same everywhere: removing one removes it from the shortcuts' own settings too.

## What each app receives

| | Google Maps short link (`maps.app.goo.gl`) | Full Google Maps link | `geo:` link |
|---|---|---|---|
| **Google Maps** | The full link it expands to | The link as it is | The link as it is |
| **Waze** | A `waze://` link built from the full link if it contains coordinates or a route, otherwise from the short link | A `waze://` link (below) | A `waze://` link (below) |
| **Other apps that open links** | The full link it expands to | The link as it is | The link as it is |
| **Apps that only take shares** | Shared text: the title, then the short link | The title, then the link | The title, then the address |
| **Copy** | The link | The link | The address after `q=`, decoded |

Every app is targeted explicitly (`Intent.setPackage`), so Android's default apps don't matter. If the targeted app can't open the link, Android picks an app for it instead; if none can, a toast says "Error opening link".

### Expanding short links

`MapsUtils.resolveShortLink` sends a `GET` to a `maps.app.goo.gl` or `goo.gl` link without following redirects, and reads the `Location` header. Timeout 5 s; on any failure (offline, expired link) the short link is kept. `NavigatorLauncher` starts it in the background as soon as it's created, i.e. when the chooser opens, so that the result is usually ready by the time a button is tapped or the countdown ends.

The full links Google returns come in a few forms:

| Shared from Google Maps | Full link | Coordinates? |
|---|---|---|
| A place with a name, from the app | `https://maps.google.com?q=<name, address>&ftid=0x…:0x…` or `…/maps/place/<name>/data=!4m2!3m1!1s0x…` | No |
| A place, in other shares (e.g. `entry=tts`) | `…/maps/place/<name>/@lat,lon,17z/data=…!3d<lat>!4d<lon>` | Yes |
| A dropped pin | `…/maps/search/lat,+lon` or `…/maps/place/lat,lon/…` | Yes |
| A route | `…/maps/dir/<stop>/<stop>/…/@<map center>/data=…!1d<lon>!2d<lat>…` | Yes, one pair per stop |

### Google Maps

Google Maps gets the link as it is, so a place keeps its card, a route its stops and a `geo:` link its label. The one exception is a short link, which is expanded first: Google Maps can't open short links at all, on Android they belong to Google Play services (see [Design decisions](Design-decisions)).

### Waze

`MapsUtils.getWazeUri` builds:
- **Routes**: Waze takes a single point. `waze://?ll=<lat,lon>` to the destination, or to the first stop after the start if so set (the destination when there's none in between), with the stop's coordinates when they are certain. Otherwise `waze://?q=<stop name>`.
- **Coordinates** (from the link, or from a dropped pin's title such as `41°53'24.0"N 12°29'32.0"E`): `waze://?ll=<lat,lon>`, plus `&q=<place name>` when there's a name.
- **No coordinates**: `waze://?q=<the whole link, URL-encoded>`. In practice Waze handles a Google Maps link given as a search better than the alternatives tried, which is why named places, whose full link has no coordinates, get the short link this way.
- **An address** (a `geo:0,0?q=<address>` link, e.g. from the Sender's *Send Address* or typed for a shortcut): `waze://?q=<the address>`. Before v1.5.0 Waze got the whole `geo:` link to search for, and didn't find it.

With *Start navigating right away* on, `&navigate=yes` is added: Waze starts navigating instead of just showing the place.

### Other apps

`NavigatorLauncher.openInApp`:
- **If the app opens this kind of link**, it gets the full link (or the `geo:` link) addressed to it. What it does with it is up to the app: GeoShare, for example, converts it and passes it on to another app.
- **Otherwise, if it takes shares**, the location is shared with it (`ACTION_SEND`, `text/plain`), as Google Maps shares a place: the title on the first line, then the short link as it was sent, or the address of a `geo:` link (`MapsUtils.getShareText`). No title line when the title is empty or the same as the address.

## Reading the links (`MapsUtils`)

**Coordinates** (`extractCoordinates`), the first that matches on the URL-decoded link:
1. `!3d<lat>!4d<lon>`: the exact position of a place.
2. The last `!1d<lon>!2d<lat>` pair: the last stop of a route, i.e. its destination (note the swapped order).
3. `ll=lat,lon`, `query=lat,lon`, `@lat,lon`, `loc:lat+lon`.
4. Any `lat,lon` pair of decimal numbers.

**Route stops** (`extractRouteStop`), the destination or the first stop after the start:
- `?api=1&destination=…&waypoints=A|B`: the destination, or the first waypoint.
- `?saddr=…&daddr=A+to:B+to:C`: the last, or the first, of the `to:` list.
- `/maps/dir/<start>/<stop>/…/<destination>/`: an empty start is the user's location. The stop's coordinates are used only when every named stop has its pair in the route details, because only then is the pair at the stop's position surely its own.

`hasStopsBeforeDestination` tells a route with stops in between (where the first stop and the destination differ) from one with only a destination, for the Waze button's second line.

**Place name**: the `<name>` in `/maps/place/<name>/`.

**Dropped pin**: a title containing one of the whole words `pin`, `segnaposto`, `marcador`, `repère`, `gesetzte nadel`. Whole words, so that "Pinerolo" or "Pizzeria Alpina" don't count.

## Finding the other apps

`NavigatorLauncher.findOtherApps`, for the settings' lists:
1. Asks Android for the apps that open `geo:0,0`. Nobody "owns" `geo:` links, so all of them are listed.
2. Leaves out Google Maps, Waze (handled apart) and the ScreenMate apps (the Sender opens `geo:` links too, and would send the location back).
3. Keeps those that can open the kind of link, asking Android app by app with an explicit intent. For Google Maps links two sample forms are tried, `https://www.google.com/maps/place/0,0` and `https://maps.google.com/?q=0,0`; an app qualifies if it opens either.

The detour through `geo:` is needed because on Android 12+ a query for a Google Maps link lists only the app verified for it, Google Maps (see [Design decisions](Design-decisions)).

Some apps open only some forms of Google Maps link. Komoot, for example, opens routes and pins but not `maps.google.com?q=…`, which is how named places shared from the app expand. For those, `openInApp` falls back to sharing if the app takes shares, otherwise to Android's choice.

`NavigatorLauncher.findShareApps` lists the apps for *Add App*: those that take `text/plain` shares, minus Google Maps, Waze and the ScreenMate apps.
