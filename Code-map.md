# Code map

## Sender (`sender/src/main/java/com/example/sendtoscreenmate/`)

| File | Role |
|---|---|
| `MainActivity.kt` | The app: text field with *Send Text/Link* and *Send Address*, sending settings (ntfy or MacroDroid, server, topic, key, encryption), QR scanning |
| `QuickSendActivity.kt` | Transparent popup started by the *Share* menu and by `geo:` links; sends and shows the result |
| `ShareParser.kt` | Extracts the link and a title from a shared or typed text |
| `MessageSender.kt` | Publishes to ntfy (or calls MacroDroid) and waits for the delivery receipt; `SendResult` |
| `WebhookRepository.kt` | Settings (DataStore `settings`), topic validation, server URL normalisation |
| `CryptoManager.kt` | AES-256-GCM, same format as the Receiver's |
| `MapsUtils.kt` | `isGoogleMapsLink`, same rule as the Receiver's |
| `CaptureActivityPortrait.kt` | Portrait QR scanner (ZXing) |

## Receiver (`receiver/src/main/java/com/example/receiver/`)

**Listening and opening**

| File | Role |
|---|---|
| `NtfyListenerService.kt` | The foreground service: connection, reconnections, message handling, delivery receipts, notification, auto-open |
| `IncomingMessage.kt` | Parses a decrypted message; `OpenAction`; the recency check |
| `ChooserOverlay.kt` | Windows over the other apps: the navigation app chooser, a shortcut's place chooser; or starts `ChooserActivity` |
| `ChooserActivity.kt` | The chooser as an activity (no overlay permission, *Reopen* button); opens the Home screen shortcuts and the notification's tap |
| `ChooserContent.kt` | The navigation app chooser's UI: buttons, countdown, fade-in |
| `NavigatorLauncher.kt` | Opens a location in Google Maps, Waze or another app, or shares it with apps that only take shares; copies it; expands the short link; counts the opening; finds the other map apps and the apps that take shares; `loadSettings`. Used by the chooser and, with delay 0, by the service |
| `NavigatorSettings.kt` | `NavigatorSettings`: the section *Navigation Apps and Auto-Open* as a whole, the app's or a shortcut's; `ChooserOptions` |
| `MapsUtils.kt` | Link reading: short link expansion, coordinates, route stops (destination or first stop), place name, dropped pins, `waze://` links, the text to copy and to share, `isLocationLink`, `destinationFromText` (a place typed for a shortcut) |
| `BootReceiver.kt` | Starts the service at boot, after an update, on fast boot |
| `CryptoManager.kt` | AES-256-GCM; `looksEncrypted`; `isValidKey` |

**Screens**

| File | Role |
|---|---|
| `MainActivity.kt` | The app: tabs (Favorites, History, Shortcuts, Settings; favorites and history side by side from 600 dp), the history, the settings (permissions, pairing with its QR code, notification), start-up work for the shortcuts |
| `FavoritesScreen.kt` | The favorites: pinned and dragged into order, sorting, renaming |
| `SavedLinks.kt` | What the history and the favorites share: `openSavedLink`, the long-press menu, `SwipeableCard` (Gmail's swipes) |
| `ShareToFavoritesActivity.kt` | *Add to favorites* in Android's *Share* menu |
| `SharedLink.kt` | The link and title of a shared text, as the Sender's `ShareParser` would get them |
| `NavigatorSettingsEditor.kt` | The section *Navigation Apps and Auto-Open*, for the settings and for a shortcut |
| `NotificationTapSelector.kt` | *Tapping the notification opens*, with the shortcut picker |
| `QRCodeGenerator.kt` | The pairing QR code (ZXing) |

**Shortcuts** (see [Shortcuts](Shortcuts))

| File | Role |
|---|---|
| `Shortcuts.kt` | `HomeShortcut`, `Destination`, `ShortcutsRepository` (DataStore `shortcuts`) |
| `HomeShortcuts.kt` | The Android shortcuts: pin, update, disable and enable, the place's shortcut for *Add to Home screen*, renamed favorites, theme icons, importing the old ones |
| `PlacePages.kt` | A place chooser's pages and sections (`PlacePage`, `PlaceSection`, `SectionSource`), `resolvePages`, `PlaceSources` |
| `PlaceChooserContent.kt` | The place chooser's UI: pages, tabs or dots, side by side on wide screens |
| `DestinationStats.kt` | Usage counts (DataStore `destination_stats`), and their seeding |
| `ShortcutsScreen.kt` | The Shortcuts tab |
| `ShortcutEditorActivity.kt` | The shortcut editor: name, icon, place or pages, own settings, preview |
| `DestinationPicker.kt` | Picks a place: favorites, history or typed |
| `PlaceSectionEditor.kt` | Makes or edits a section |
| `ShortcutIcons.kt` | `ShortcutIcon`, `IconColor`; draws the icons, imports and cleans up the photos |
| `ShortcutSymbols.kt` | The 50 symbols: Material Icons, "Filled" style (Apache License 2.0), as SVG path data |
| `IconPicker.kt` | The Icon screen |

**Data**

| File | Role |
|---|---|
| `ReceiverRepository.kt` | Settings (DataStore `receiver_settings`) and their defaults |
| `HistoryRepository.kt` | The last 300 messages (DataStore `history_settings`) |
| `FavoritesRepository.kt` | The favorites and their sort (DataStore `favorites`); `sortFavorites` |

Libraries beyond AndroidX and Compose: OkHttp, ZXing, and [Reorderable](https://github.com/Calvin-LL/Reorderable) for dragging. The Receiver's release build is shrunk and optimized with R8, without obfuscation (`-dontobfuscate`), so a crash's stack trace reads without that build's mapping file.

## Tests

Unit tests run on the JVM, without a device: `./gradlew testDebugUnitTest`. GitHub Actions runs them, with lint, on every push.

| Test | Covers |
|---|---|
| `receiver/…/MapsUtilsTest.kt` | Coordinates, route stops (destination and first stop, with real expanded links), `waze://` links with and without navigation, typed addresses for Waze, dropped pins, short link handling for Waze, the text to copy and to share, `isLocationLink`, `destinationFromText` |
| `receiver/…/IncomingMessageTest.kt` | Message parsing, `OpenAction`, the recency check |
| `receiver/…/CryptoManagerTest.kt` | `looksEncrypted`: telling encrypted messages from plain ones |
| `receiver/…/SharedLinkTest.kt` | Link and title of a text shared to *Add to favorites* |
| `receiver/…/FavoritesSortTest.kt` | The favorites' order: pinned first, then each sort |
| `receiver/…/NavigatorSettingsTest.kt` | Apps for each kind of place, removing an added app, saving and reading back |
| `receiver/…/NotificationTapTest.kt` | The notification tap setting: reading back, the older setting, a deleted shortcut |
| `receiver/…/ShortcutsTest.kt` | Saving and reading shortcuts, their settings, the delay saved apart by earlier development builds |
| `receiver/…/PlacePagesTest.kt` | `resolvePages`: each source, favorites' names, limits, duplicates, empty pages; moving sections; renamed favorites |
| `receiver/…/DestinationStatsTest.kt` | Usage counts: an opening as it arrives counts once, seeding |
| `receiver/…/ShortcutIconTest.kt` | Icons: saving and reading, the default look, letters counted as they're seen |
| `sender/…/ShareParserTest.kt` | Link and title extraction from shared texts |

Anything that depends on Android itself (which apps open which links, the choosers' look, the launcher's shortcuts) is checked on a device: see [Debugging on a device](Debugging-on-a-device).
