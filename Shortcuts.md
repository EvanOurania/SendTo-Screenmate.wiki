# Shortcuts

Home screen shortcuts made in the Receiver (Android 8+). A shortcut either **navigates to a place**, or shows **a choice of places** (the *place chooser*). They are listed, made and edited in the **Shortcuts** tab.

## What a shortcut is

A `HomeShortcut`, saved as JSON in the DataStore `shortcuts` (key `shortcut_items`):

| Field | Content |
|---|---|
| `id` | A UUID, also the id of the Android shortcut on the Home screen |
| `name` | The label on the Home screen. Empty: the place's name, or "Choose the destination" for a place chooser |
| `kind` | `place` or `chooser` |
| `destination` | For `place`: `{title, url}`, a `geo:` or Google Maps link |
| `pages` | For `chooser`: the pages, each with its sections (see [The place chooser](#the-place-chooser)) |
| `noDuplicates`, `hideEmptyPages` | Place chooser options |
| `navigator` | Its own navigation apps, delay and Waze options (`NavigatorSettings`); absent: those of the settings |
| `icon` | Its own icon (see [Icons](#icons)); absent: the app's map pin icon |
| `createdAt` | The Shortcuts tab lists the newest first |

A shortcut can be saved once it has a place, or, for a place chooser, at least one section.

## On the Home screen

The Android shortcut carries **only the shortcut's id** (`HomeShortcuts.EXTRA_SHORTCUT_ID`). Tapping it opens `ChooserActivity`, which reads the rest from `ShortcutsRepository`. So editing a shortcut changes the one on the Home screen: after saving, `HomeShortcuts.update` updates its label and icon.

| Action | What happens |
|---|---|
| A new shortcut is saved | `requestPin`: the launcher asks for confirmation. HyperOS, with the app's *Home screen shortcuts* permission allowed, adds it without asking, possibly on another page |
| *Add to Home screen* on a favorite or a history entry | The place's shortcut is reused if there is one with that link, otherwise made; then pinned |
| A shortcut is edited | `update`: the pinned one changes too |
| A shortcut is deleted (swiped to the right) | `disableShortcuts`: an app can't remove a pinned shortcut, so its icon stays, greyed out, and says it was deleted. *Undo* enables it again |
| It's taken off the Home screen by the user | It stays in the Shortcuts tab, with a *Put on Home screen* button instead of *On Home screen* |

The Shortcuts tab learns which ones are pinned from `ShortcutManagerCompat.getShortcuts(FLAG_MATCH_PINNED)`, leaving out the disabled ones. Where the launcher can't pin shortcuts, a note says so.

**Android 7** isn't supported: its launchers would need the `INSTALL_SHORTCUT` permission, and an exported `ChooserActivity` that other apps could then start with any link.

**Renaming a favorite** renames it in the shortcuts where it has the old name: a place shortcut named after it, and the places picked for a place chooser (`HomeShortcut.withFavoriteRenamed`).

### Shortcuts from before the Shortcuts tab

In the first development builds, before the Shortcuts tab, a shortcut had the link and title in its intent (`url`, `title`, `fromShortcut`). At each start of the app `HomeShortcuts.importLegacy` puts them in the list with their own id, and with the settings' navigation apps and a delay of 0, since they navigated right away. It costs nothing once there are none left. Until then, `ChooserActivity` still opens them from their intent.

## Opening a shortcut

`ChooserActivity.openShortcut`:
- **A place**: as a received link, with the shortcut's settings (`navigatorSettings`): with a delay of 0 and a default app, the app opens at once, from the activity; otherwise the [navigation app chooser](Chooser-and-navigation-apps) counts down. *Ask Every Time* always shows the chooser.
- **A place chooser**: see below. The place tapped opens the same way.
- **A shortcut no longer in the list**: a toast, "This shortcut no longer exists".

The activity closes without an animation as soon as it has handed over, so the Home screen stays as it was.

## The place chooser

A card like the navigation app chooser, with the shortcut's name as its title. Its places are on **pages**, swiped from one to the next. On wide screens, as many pages as fit (about 360 dp each) are side by side. With more pages than fit, page titles become tabs, or dots without titles. The card's height follows the pages while they're swiped, instead of jumping when the swipe ends.

Each page has **sections**, each with an optional title, and a line between them. A section takes its places from one **source** (`SectionSource`):

| Source | Places | Default limit |
|---|---|---|
| `chosen` | The places picked by the user, in their order | All |
| `favorites` | The favorites, in the Favorites tab's order (pinned first) | All |
| `pinned` | The pinned favorites, in their order | All |
| `recent` | The places last opened in a navigation app, the newest first | The last 5 |
| `history` | The history, the newest first | The last 5 |
| `most_used` | The places received or opened most often (see [Usage counts](#usage-counts)) | The first 5 |

Only places are shown: web links and text are left out (`MapsUtils.isLocationLink`). A place in the favorites shows the name it has there, except in a `chosen` section, which keeps the name it was picked with.

`resolvePages` works out what each section shows:
- **Limit**: at most so many places (1 to 50), or all.
- **No duplicates in a section**: only the history can have a place more than once. Its sections start with this option on.
- **No duplicates in the whole shortcut** (`noDuplicates`): a place shows only the first time, and the sections after it show others in its place, up to their limit.
- **Hide the empty pages** (`hideEmptyPages`): pages with no places are left out. If all of them are empty, one stays, saying "No places".

Places are read when the chooser opens (`PlaceSources.load`), so the sections show the favorites, history and counts of that moment.

**Where it's drawn.** With *Display over other apps*, the place chooser is a window over the Home screen (`ChooserOverlay.showPlaces`), and the activity closes at once. HyperOS blurs the Home screen and hides its icons behind an activity started from it, even a transparent one. Without the permission, it's drawn in `ChooserActivity`. A place can be tapped only once, so a double tap doesn't open two choosers.

## The editor

`ShortcutEditorActivity`, opened from the Shortcuts tab (*New shortcut*, or a tap on a shortcut). From top to bottom:
1. The icon (tap to change it) and the name.
2. *Destination*: *One place* or *A choice of places*.
3. For one place: the place, picked by `DestinationPickerScreen` from the favorites, the history (each place once), or typed (`MapsUtils.destinationFromText`: a `geo:` or Google Maps link, also inside a shared text, coordinates such as `45.46, 9.19`, or an address, which becomes `geo:0,0?q=<address>`). An unnamed shortcut takes the place's name.
4. For a choice of places: the pages and their sections, and the options *No duplicates in the whole shortcut* and *Hide the empty pages*. Pages are dragged by their handle; sections are dragged within their page, or moved to the end of another page from their menu. Tapping a section edits it (`SectionEditorScreen`). The floating *Preview* button shows the place chooser with the unsaved changes and the places of now; tapping a place there does nothing.
5. *Navigation Apps and Auto-Open*: *Apps as in the settings*, or *Apps only for this shortcut*, which shows the settings' section of the same name (`NavigatorSettingsEditor`), starting from the settings' values. The delay is part of it.

Back with unsaved changes asks whether to discard them. Dragging uses the [Reorderable](https://github.com/Calvin-LL/Reorderable) library, as the pinned favorites do.

Removing an app added with *Add App* removes it from the shortcuts' own settings too (`ShortcutsRepository.removeApp`), and makes *Ask Every Time* the default where it was.

## Icons

`ShortcutIcon`, chosen in `IconPickerScreen`, with a preview as on the Home screen:

| Type | Content |
|---|---|
| `symbol` | One of 50 Material symbols (`ShortcutSymbols.kt`), on a color |
| `letters` | Up to 4 letters or emoji, counted as they're seen (an emoji made of several characters is one), on a color |
| `photo` | The middle square of a photo from the gallery |

The colors are 12 fixed ones (white with teal, as the app's icon, is the default), and on Android 12+ six from the device's theme: the three accent palettes, light and dark. Before Android 12 a theme color shows as white.

`ShortcutIcons.render` draws an adaptive icon's whole square (108 dp, 432 px): the launcher shows the middle 72 dp in its own shape. A shortcut without an icon of its own, or with the default look, gets the app's resource `ic_shortcut_place` instead, which has a themed version for launchers with themed icons.

**Photos** are picked with the system photo picker (no permission needed). The app keeps a 432 px JPEG copy of the middle square in `files/shortcut_icons/`, turned as it was taken. At each start, `deleteUnusedPhotos` deletes those no shortcut has, except the ones from the last hour, which an editor still open may have.

**Theme colors** are read when the icon is made. A launcher doesn't redraw a bitmap icon when the theme changes, so at each start of the app `refreshThemeIcons` compares the theme's colors with those saved (`theme_colors`) and, if they changed, makes those icons again. The app can't learn of the change sooner.

## Usage counts

`DestinationStatsRepository` (DataStore `destination_stats`) counts how each place is used, for the *Recently opened* and *Most used* sections. It's kept apart from the history, which holds only what was received and can be cleared.

| Field | Updated when |
|---|---|
| `lastReceivedAt` | The place arrives from the Sender, newly added to the history (not when ntfy sends it again) |
| `lastOpenedAt` | It's opened in a navigation app, from anywhere (`NavigatorLauncher`) |
| `uses` | +1 for each of those, except an opening as it arrives (by itself, or from the chooser that showed up), already counted as received |

At most 300 places; the ones used least recently are forgotten. The first time the counts are needed they're seeded: each history entry counts as received, and each favorite's open count as opens.
