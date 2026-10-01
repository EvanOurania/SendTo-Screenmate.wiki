# Chooser and navigation apps

The chooser is the card that asks which navigation app should open a location, and opens the default one by itself after a countdown. Its UI is `ChooserContent`; `NavigatorLauncher` does the opening; `MapsUtils` reads and rewrites the links.

## Where it is shown

| Opened from | Link and title it gets |
|---|---|
| A new message (see [Receiver](Receiver#what-happens-to-each-message)) | `rawMapsUrl`, `displayTitle` |
| A history entry | The saved link and title |
| *Reopen Last Link* in the notification | `finalUrl` and `refinedTitle` of the last message |

`ChooserOverlay.open` draws it in a window over the other apps (`TYPE_APPLICATION_OVERLAY`) when the app may *Display over other apps*. Otherwise it opens `ChooserActivity`, a transparent activity. The overlay is preferred because opening an activity pauses the apps below it and gives it a task of its own, which makes a split screen flicker when the chooser closes. The overlay provides the lifecycle that Compose would get from an activity, and handles the *Back* button itself.

If the auto-open delay is 0 and a default app is set, both skip the chooser and open the default app right away.

## What it looks like

From top to bottom:
1. The title, "Choose Navigation App".
2. "Auto-opening in N seconds…", with room for it only when the countdown is active when the chooser opens. The room stays until the chooser closes, so that nothing moves.
3. "Warning: This generic pin might not resolve correctly in Waze", only for a Google Maps link whose title is a dropped pin's generic name, and only if Waze is among the buttons.
4. One button per app chosen in the settings, the default app first and highlighted (`primaryContainer`), then Google Maps, Waze and the other apps by name.
5. *Copy*, then *Cancel*.

All the buttons are known before the chooser is drawn: nothing loads afterwards, so no button moves under the user's finger. The card fades in over 400 ms; its shadow is cast by the same graphics layer, so it fades in with it. The colors are those of the history screen: its background for the card, its items' color for the buttons.

Tapping a button stops the countdown, opens the app and closes the chooser. *Cancel*, *Back* and tapping outside the card close it without opening anything. When the countdown ends the default app opens.

## Settings

In the Receiver's settings (*Navigation Apps and Auto-Open*) the user chooses, separately for **Google Maps links** and for **addresses/coordinates** (`geo:` links):

```
Show                          Default
 ☑  Google Maps                  ○
 ☑  Waze                         ●
 ☐  Komoot                       ○
    Ask Every Time (None)        ○
```

- The list has Google Maps, Waze and the other installed apps that can open that kind of location (see [Finding the other apps](#finding-the-other-apps)).
- **Show** decides which buttons the chooser has. **Default** decides which app opens by itself after the countdown, or with delay 0; *Ask Every Time* means none.
- The default app is always shown: its checkbox stays ticked. Choosing an unticked app as the default ticks it, so it stays in the chooser if another app becomes the default later.
- The last ticked app can't be unticked, so the chooser always has at least one app.
- Out of the box: Google Maps and Waze shown, Waze the default.

Google Maps and Waze are saved as `maps` and `waze`, other apps by package name (see the [settings keys](Receiver#settings-datastore-receiver_settings)). Which settings apply is decided by `MapsUtils.isGoogleMapsLink` on the chooser's link.

## What each app receives

| | Google Maps short link (`maps.app.goo.gl`) | Full Google Maps link | `geo:` link |
|---|---|---|---|
| **Google Maps** | The full link it expands to, as it is | A route: `geo:` link to its destination. A link with coordinates: `geo:lat,lon?q=lat,lon`. Otherwise the link as it is | With coordinates: `geo:lat,lon?q=lat,lon`. Otherwise as it is |
| **Waze** | A `waze://` link built from the full link if it contains coordinates or a route, otherwise from the short link | A `waze://` link (below) | A `waze://` link (below) |
| **Other apps** | The full link it expands to | The link as it is | The link as it is |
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

Google Maps can't open short links at all: on Android they belong to Google Play services (see [Design decisions](Design-decisions)). So it gets the full link, which it opens with the place card. Full links received as they are (e.g. pasted from a browser) go through `MapsUtils.getMapsUri`:
- **Routes** (`/maps/dir/…`, `?api=1&destination=…`, `?daddr=…`): the destination only, as `geo:lat,lon?q=lat,lon` when its coordinates are certain, or `geo:0,0?q=<name>` (a search) otherwise. Never the map center `@lat,lon`, which lies somewhere along the route.
- **Other links with coordinates**: `geo:lat,lon?q=lat,lon`, a pin.

### Waze

`MapsUtils.getWazeUri` builds:
- **Routes**: `waze://?ll=<lat,lon>&navigate=yes` to the destination, or `waze://?q=<destination name>&navigate=yes`.
- **Coordinates** (from the link, or from a dropped pin's title such as `41°53'24.0"N 12°29'32.0"E`): `waze://?ll=<lat,lon>&navigate=yes`, plus `&q=<place name>` when there's a name.
- **No coordinates**: `waze://?q=<the whole link, URL-encoded>&navigate=yes`. In practice Waze handles a Google Maps link given as a search better than the alternatives tried, which is why named places, whose full link has no coordinates, get the short link this way.

`navigate=yes` makes Waze start navigating instead of just showing the place.

### Other apps

They get the full link (or the `geo:` link) addressed to them. What they do with it is up to them: GeoShare, for example, converts it and passes it on to another app.

## Reading the links (`MapsUtils`)

**Coordinates** (`extractCoordinates`), the first that matches on the URL-decoded link:
1. `!3d<lat>!4d<lon>`: the exact position of a place.
2. The last `!1d<lon>!2d<lat>` pair: the last stop of a route, i.e. its destination (note the swapped order).
3. `ll=lat,lon`, `query=lat,lon`, `@lat,lon`, `loc:lat+lon`.
4. Any `lat,lon` pair of decimal numbers.

**Route destination** (`extractDirectionsDestination`): the `destination=` or `daddr=` parameter (after the last `to:` of old multi-stop links), or the last stop in `/maps/dir/<stop>/…/<stop>/`. Its coordinates are used only when every named stop has its pair in the route details, because only then is the last pair surely the destination's.

**Place name**: the `<name>` in `/maps/place/<name>/`.

**Dropped pin**: a title containing one of the whole words `pin`, `segnaposto`, `marcador`, `repère`, `gesetzte nadel`. Whole words, so that "Pinerolo" or "Pizzeria Alpina" don't count.

## Finding the other apps

`NavigatorLauncher.findOtherApps`:
1. Asks Android for the apps that open `geo:0,0`. Nobody "owns" `geo:` links, so all of them are listed.
2. Leaves out Google Maps, Waze (handled apart) and the ScreenMate apps (the Sender opens `geo:` links too, and would send the location back).
3. Keeps those that can open the kind of link, asking Android app by app with an explicit intent. For Google Maps links two sample forms are tried, `https://www.google.com/maps/place/0,0` and `https://maps.google.com/?q=0,0`; an app qualifies if it opens either.

The detour through `geo:` is needed because on Android 12+ a query for a Google Maps link lists only the app verified for it, Google Maps (see [Design decisions](Design-decisions)).

Some apps open only some forms of Google Maps link. Komoot, for example, opens routes and pins but not `maps.google.com?q=…`, which is how named places shared from the app expand: for those, the fallback described above applies.
