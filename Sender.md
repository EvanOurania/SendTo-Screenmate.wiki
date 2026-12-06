# Sender

The Sender turns whatever the user shares or types into a message `{"url": …, "title": …}` and publishes it to the Receiver's ntfy topic (see [Messaging](Messaging)).

## Ways in

| How the user sends | Handled by | What is sent |
|---|---|---|
| *Share* menu of any app (e.g. a place or a route in Google Maps) | `QuickSendActivity`, intent filter `ACTION_SEND` with `text/*` | `ShareParser.prepareSharedText(EXTRA_TEXT, EXTRA_SUBJECT)` |
| Another app opens a `geo:` link with the Sender (e.g. a "navigate to" button) | `QuickSendActivity`, `ACTION_VIEW` and `ACTION_NAVIGATE` with scheme `geo` | `ShareParser.prepareGeoLink(uri)` |
| **Send Text/Link** button in the app | `MainActivity.triggerManualSend` | `ShareParser.prepareSharedText(text)` |
| **Send Address** button in the app | `MainActivity.triggerAddressSend` | A Google Maps or `geo:` link as it is; any other text becomes `geo:0,0?q=<text>`, with the first 50 characters as the title |

`QuickSendActivity` is a transparent popup with a spinner, so sharing doesn't leave the app the user was in. Once the message has left, the popup says *Tap to close*: the user doesn't have to wait for the delivery confirmation. The result is shown as a toast.

## From a shared text to a message (`ShareParser`)

**The link** is the first `http://`, `https://` or `geo:` link in the text. Without one, the whole text is sent and the Receiver will treat it as plain text.

**The title**, in order of preference:
1. `EXTRA_SUBJECT`, which some apps provide.
2. The text before the link, up to the first line break, `·` or ` - `. Google Maps shares look like `Place name\nhttps://maps.app.goo.gl/…`, so this gives the place name.
3. For a `geo:` link, its label: the `(…)` part or the `q=` parameter, URL-decoded.
4. `Location` for a Google Maps or `geo:` link, `Link` for anything else, `Text Message` without a link.

A Google Maps link is recognised by `MapsUtils.isGoogleMapsLink`: it contains `google.` and `/maps/` or `/maps?`, or it contains `goo.gl`. The Receiver uses the same rule.

## Results

`MessageSender.send` returns a `SendResult`, shown as a toast:

| Result | Meaning |
|---|---|
| `DELIVERED` | The Receiver confirmed it got the message: "✓ Received by the Receiver" |
| `NOT_CONFIRMED` | Published, but no confirmation within 10 seconds: the Receiver is off, offline or stopped. It will get the message when it's back |
| `SENT` | Sent through MacroDroid, which can't confirm delivery |
| `FAILED` | The server couldn't be reached or refused the message |
| `TOO_LONG` | The JSON payload is over 3000 characters, or the body to publish (after encryption) is over 4096 bytes. ntfy would turn a longer message into an attachment, which the Receiver can't read |
| `MISSING_KEY` | Encryption is on but there is no key: the Sender refuses to send in plain text |
| `INVALID_TOPIC` | The topic has characters other than letters, digits, `-` and `_`, or is longer than 64 characters |

## Pairing

The Receiver shows a QR code containing `server|topic|key`, or `server|topic` when it has no key. **Scan Receiver QR** (ZXing, portrait `CaptureActivityPortrait`) saves the values and turns encryption on when there's a key, off when there isn't. Several phones can scan the same code.

Without a camera, the server, the topic and the key are typed in the ntfy settings, as the Receiver shows them. A typed key loses its spaces and line breaks, and is saved only when it's whole (Base64 of 32 bytes, `CryptoManager.isValidKey`) or empty: until then the previous key stays in use, and the field says so. It uses a password keyboard, so the keyboard neither suggests nor learns it.

## Settings (DataStore `settings`)

| Key | Default | Meaning |
|---|---|---|
| `service_type` | `ntfy` | `ntfy` or `macrodroid` |
| `ntfy_server` | `https://ntfy.sh` | A missing `https://` and a trailing `/` are fixed when used |
| `ntfy_topic` | empty | Filled by the QR code |
| `secret_key` | empty | Base64 of a 256-bit key, filled by the QR code |
| `encryption_enabled` | `true` | Off means plain text messages (the Receiver can be set to ignore them) |
| `webhook_url` | placeholder | MacroDroid webhook |

## MacroDroid mode

Instead of ntfy, the Sender can call a MacroDroid webhook: `GET <webhook_url>?value=<link>`. Only the link is sent (no title), without encryption and without delivery confirmation. Whatever happens next is up to the MacroDroid macro on the other device; the Receiver isn't involved.
