# SendTo ScreenMate

Two Android apps that send a place, a route or a link from a phone to another Android screen (a car head unit, a tablet, a second phone), where it opens by itself in a navigation app.

- **SendTo ScreenMate** (the *Sender*, module `sender/`) runs on the phone. It's a target of Android's *Share* menu.
- **ScreenMate Receiver** (the *Receiver*, module `receiver/`) runs on the screen. A foreground service stays connected to an [ntfy](https://ntfy.sh) topic and opens what arrives.

The [README](https://github.com/EvanOurania/SendTo-Screenmate#readme) covers installing (with Obtainium, or by hand), setting up and releasing. This wiki explains how the apps work inside, and why they work that way. It describes **version 1.5.0**, and the changes on `main` since.

## The big picture

```mermaid
flowchart LR
    share["Google Maps or any app<br/>(Share menu)"] --> sender["Sender<br/>(phone)"]
    sender -- "POST, AES-256-GCM" --> ntfy[("ntfy server<br/>topic")]
    ntfy -- "JSON stream" --> receiver["Receiver service<br/>(screen)"]
    receiver -- "message id on topic_ack" --> ntfy
    ntfy -- "delivery receipt" --> sender
    receiver --> chooser{"Chooser<br/>with countdown"}
    chooser --> maps["Google Maps"]
    chooser --> waze["Waze"]
    chooser --> other["Other apps<br/>(GeoShare, Komoot, ScreenMate Dash…)"]
```

1. The user shares a place from Google Maps. The Sender extracts the link and a title and publishes them, encrypted, to the ntfy topic.
2. The Receiver's service gets the message from its open connection, decrypts it, confirms delivery on a second topic, and stores it in the history.
3. If the message is a location, the Receiver shows a *chooser* with the navigation apps picked in its settings. After a countdown it opens the default one by itself.

On the Receiver, places can also be opened again from the history and the favorites, and from **Home screen shortcuts** made in the app: to one place, or to a choice of places.

## Pages

| Page | What it covers |
|---|---|
| [Sender](Sender) | Share targets, how a shared text becomes a message, pairing, MacroDroid mode |
| [Messaging](Messaging) | The ntfy protocol between the apps: topics, payload, encryption, delivery receipts, resuming after a disconnection |
| [Receiver](Receiver) | The listener service, what happens to each message, auto-open rules, notification, pairing, history and favorites, settings |
| [Chooser and navigation apps](Chooser-and-navigation-apps) | The chooser, its settings, and exactly what each navigation app receives |
| [Shortcuts](Shortcuts) | Home screen shortcuts: how they're kept and opened, the place chooser, icons, usage counts |
| [Design decisions](Design-decisions) | Why things are done this way: Android behaviours found on real devices, and the fixes they led to |
| [Debugging on a device](Debugging-on-a-device) | `adb` commands used to investigate link handling on the Receiver's device |
| [Code map](Code-map) | Which file does what, and the tests |

## Identifiers

| | Sender | Receiver |
|---|---|---|
| Module | `sender/` | `receiver/` |
| Application id | `io.github.evanourania.screenmate.sender` | `io.github.evanourania.screenmate.receiver` |
| Kotlin package | `com.example.sendtoscreenmate` | `com.example.receiver` |
| Settings store (DataStore) | `settings` | `receiver_settings`, plus `history_settings`, `favorites`, `shortcuts` and `destination_stats` (see [Receiver](Receiver#settings-datastore-receiver_settings)) |

Both apps share the same `versionCode` and `versionName`, and the GitHub releases are signed with the same key, so new versions install over old ones.
