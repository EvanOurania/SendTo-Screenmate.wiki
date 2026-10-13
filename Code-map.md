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

| File | Role |
|---|---|
| `NtfyListenerService.kt` | The foreground service: connection, reconnections, message handling, delivery receipts, notification, auto-open |
| `IncomingMessage.kt` | Parses a decrypted message; `OpenAction`; the recency check |
| `ChooserOverlay.kt` | Shows the chooser as an overlay window, or starts `ChooserActivity` |
| `ChooserActivity.kt` | The chooser as an activity (no overlay permission, *Reopen* button) |
| `ChooserContent.kt` | The chooser's UI: buttons, countdown, fade-in |
| `NavigatorLauncher.kt` | Opens a location in Google Maps, Waze or another app, or shares it with apps that only take shares; copies it; expands the short link; finds the other map apps and the apps that take shares; `loadSettings`. Used by the chooser and, with delay 0, by the service |
| `MapsUtils.kt` | Link reading: short link expansion, coordinates, route stops (destination or first stop), place name, dropped pins, `waze://` links, the text to copy and to share |
| `ReceiverRepository.kt` | Settings (DataStore `receiver_settings`) and their defaults |
| `HistoryRepository.kt` | The last 100 messages (DataStore `history_settings`) |
| `MainActivity.kt` | The app: permissions, pairing (topic, key, QR code), settings including the chooser's apps, *Add App* and the Waze options, history |
| `BootReceiver.kt` | Starts the service at boot, after an update, on fast boot |
| `CryptoManager.kt` | AES-256-GCM; `looksEncrypted` |
| `QRCodeGenerator.kt` | The pairing QR code (ZXing) |

## Tests

Unit tests run on the JVM, without a device: `./gradlew testDebugUnitTest`. GitHub Actions runs them, with lint, on every push.

| Test | Covers |
|---|---|
| `receiver/…/MapsUtilsTest.kt` | Coordinates, route stops (destination and first stop, with real expanded links), `waze://` links with and without navigation, dropped pins, short link handling for Waze, the text to copy and to share |
| `receiver/…/IncomingMessageTest.kt` | Message parsing, `OpenAction`, the recency check |
| `receiver/…/CryptoManagerTest.kt` | `looksEncrypted`: telling encrypted messages from plain ones |
| `sender/…/ShareParserTest.kt` | Link and title extraction from shared texts |

Anything that depends on Android itself (which apps open which links, the chooser's look) is checked on a device: see [Debugging on a device](Debugging-on-a-device).
