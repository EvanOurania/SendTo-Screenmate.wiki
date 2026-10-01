# Messaging

The two apps never talk directly: they both talk to an [ntfy](https://docs.ntfy.sh) server over HTTPS. `https://ntfy.sh` is the default; a self-hosted server works the same way.

## Topics

| Topic | Who publishes | Who listens | Content |
|---|---|---|---|
| `<topic>` | Sender | Receiver | The messages (links, text) |
| `<topic>_ack` | Receiver | Sender, while waiting for a confirmation | The ids of the received messages |

The Receiver generates the topic as `sm_` followed by 16 random hexadecimal characters (*Generate Topic and Key*), together with a random 256-bit key. On a public server anyone who knows a topic name can read and publish to it, hence the random name and the encryption. The `_ack` suffix is a constant in both apps (`MessageSender.DELIVERY_RECEIPT_TOPIC_SUFFIX` and `NtfyListenerService.DELIVERY_RECEIPT_TOPIC_SUFFIX`): they must match.

## The message

```json
{"url": "https://maps.app.goo.gl/…", "title": "Colosseo"}
```

- Published with `POST https://<server>/<topic>`, `Content-Type: text/plain`.
- With encryption on, the body is the encrypted JSON (see below); otherwise the JSON itself.
- Limits: 3000 characters of JSON, and 4096 bytes of body. Over 4096 bytes ntfy stores the message as an attachment, which the Receiver doesn't download.
- The Receiver also accepts a bare link or text instead of JSON (`IncomingMessage.parse`).

### Encryption

AES-256-GCM, 128-bit tag, random 12-byte IV per message. The body is `Base64(IV ‖ ciphertext ‖ tag)` without line breaks. `CryptoManager` is the same in both apps.

The Receiver tells an encrypted message from a plain one by its shape (`CryptoManager.looksEncrypted`): only Base64 characters and at least 40 of them. JSON, links and text always contain other characters. This matters when decryption fails:

| Receiver has a key, decryption fails, and the message… | Result |
|---|---|
| looks encrypted | Encrypted with another key: ignored, notification "Message ignored: wrong encryption key" |
| is plain text, *Accept only encrypted messages* off | Accepted as it is |
| is plain text, *Accept only encrypted messages* on | Ignored, notification "Message ignored: not encrypted" |

Without a key on the Receiver, every message is taken as it is.

## Listening (Receiver)

`GET https://<server>/<topic>/json?since=<…>` keeps an HTTP response open and streams one JSON object per line: an `open` event, `keepalive` events about every 45 seconds, and `message` events.

**Resuming.** After every message the Receiver stores its `id` and `time` (`last_message_id`, `last_message_time`). On each (re)connection `since` is:
1. the last message id: ntfy then sends only the messages *after* it;
2. otherwise the last time (a timestamp is inclusive and would deliver that message again, hence the id first);
3. otherwise `none` on the very first connection, so that old messages on the topic are not replayed.

**Dead connections.** The read timeout is 90 seconds, twice the keepalive interval: a connection that went silent (e.g. after switching from Wi-Fi to mobile data) fails and is reopened. See [Receiver](Receiver#staying-connected) for the retry logic.

## Delivery receipts

```mermaid
sequenceDiagram
    participant S as Sender
    participant N as ntfy
    participant R as Receiver
    S->>N: GET topic_ack/json (stream)
    N-->>S: open
    S->>N: POST topic (message)
    N-->>S: {"id": "abc", "time": …}
    N-->>R: message abc (on its open stream)
    R->>N: POST topic_ack, body "abc"
    N-->>S: message "abc" on topic_ack
    Note over S: "✓ Received by the Receiver"
```

- The Sender opens the receipt stream **before** publishing. ntfy.sh stores a message a second or two after receiving it, so a receipt published before the Sender listens would be neither delivered live nor found among the stored ones yet.
- It then reads the stream for up to 10 seconds (read timeout). If the receipt hasn't arrived, it polls the stored receipts once: `GET topic_ack/json?poll=1&since=<time of the published message>`.
- If the stream couldn't be opened, it waits 10 seconds and polls.
- The Receiver sends a receipt only for messages at most 60 seconds old (by the server's clock). Messages replayed after a long disconnection get none: their Sender has stopped waiting long ago.
- A receipt contains only the message id, nothing about its content.
