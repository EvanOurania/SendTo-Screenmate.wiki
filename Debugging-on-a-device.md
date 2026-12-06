# Debugging on a device

Commands used to find out how the Receiver's device handles map links. They need USB debugging (or wireless debugging) and `adb` from the Android SDK's `platform-tools`. With several devices connected, add `-s <serial>` after `adb` (the serials are listed by `adb devices`).

## Who opens what

Which app Android would start for a link when no app is named, as happens for web links and when the app a button names can't open the link:

```sh
adb shell cmd package resolve-activity --brief -a android.intent.action.VIEW -d '"https://maps.app.goo.gl/2ZjYqkBPrcgeVoJS6"'
```

The same link addressed to one app, as the chooser's buttons do. "No activity found" means that app can't open it:

```sh
adb shell cmd package resolve-activity --brief -a android.intent.action.VIEW -d '"https://maps.app.goo.gl/2ZjYqkBPrcgeVoJS6"' -p com.google.android.apps.maps
```

All the apps that can open a link (`-c android.intent.category.DEFAULT` matches what `startActivity` does). On Android 12+ this lists only the verified app when there is one:

```sh
adb shell cmd package query-activities --brief -a android.intent.action.VIEW -c android.intent.category.DEFAULT -d '"https://www.google.com/maps/place/Colosseo"'
```

The map apps installed, i.e. the candidates for the chooser's other apps:

```sh
adb shell cmd package query-activities --brief -a android.intent.action.VIEW -c android.intent.category.DEFAULT -d 'geo:0,0'
```

The apps that take shared text, i.e. those *Add App* lists:

```sh
adb shell cmd package query-activities --brief -a android.intent.action.SEND -t text/plain -c android.intent.category.DEFAULT
```

The inner quotes in `-d '"…"'` keep the device's shell from cutting the link at `&` or `?`.

## Open a link the way the Receiver does

Addressed to an app, with the flags `NavigatorLauncher` uses (`0x30000000` = `NEW_TASK | SINGLE_TOP`). `-W` waits and prints the activity that was started:

```sh
adb shell am start -W -a android.intent.action.VIEW -d '"https://www.google.com/maps/place/Colosseo"' -p com.google.android.apps.maps -f 0x30000000
```

Without `-p` Android picks the app, as the *Default App* button of v1.2.2 did.

Share a location with an app, as the chooser does for apps that only take shares (`-n` is the app's activity, from `query-activities`):

```sh
adb shell am start -W -a android.intent.action.SEND -t text/plain --es android.intent.extra.TEXT "'https://maps.app.goo.gl/2ZjYqkBPrcgeVoJS6'" -n co.teslogic.teslogic_dash/.MainActivity
```

## What really happened

Every activity start is logged with the link, the target and the calling app's uid. After reproducing a problem:

```sh
adb logcat -d -v time | grep "START u0" | grep -iE "maps|waze|geo:|goo\.gl"
adb shell pm list packages -U | grep screenmate     # the Receiver's uid, to recognise its starts
```

A start that names a package (`pkg=…`) but no component (`cmp=…`) found no activity: it's followed, a few milliseconds later, by the fallback start without a package. That is how the Google Maps short link problem showed up (see [Design decisions](Design-decisions)).

## Default apps for links (Android 12+)

```sh
adb shell pm get-app-links --user cur com.google.android.apps.maps    # verified domains, "link handling allowed"
adb shell pm get-app-links --user cur page.ooooo.geoshare             # user-selected domains
```

Select all the domains an app declares in one go, instead of one tap per domain in *Settings → Apps → <app> → Open by default → Add links*:

```sh
adb shell pm set-app-links-user-selection --user cur --package page.ooooo.geoshare true all
```

`false all` undoes it. A selection doesn't override a domain verified by another app, unless that app's link handling is turned off. On Android 10 the equivalent information is in `adb shell dumpsys package d`.

## Expanding a short link by hand

```sh
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' -A okhttp/4.12.0 'https://maps.app.goo.gl/2ZjYqkBPrcgeVoJS6'
```

`302` and the full link, as `MapsUtils.resolveShortLink` gets it; `404` for an expired link.

## The Receiver's data

The settings, history, favorites, shortcuts and usage counts are DataStore files, one per store (see [Receiver](Receiver#settings-datastore-receiver_settings)). On a debuggable build:

```sh
adb shell run-as io.github.evanourania.screenmate.receiver ls files/datastore
adb exec-out run-as io.github.evanourania.screenmate.receiver cat files/datastore/shortcuts.preferences_pb > shortcuts.preferences_pb
```

The lists are JSON strings inside the protobuf file, readable with `strings`. To put a file back, force-stop the app first (`adb shell am force-stop io.github.evanourania.screenmate.receiver`), then write it with `adb exec-in run-as … sh -c 'cat > files/datastore/<name>.preferences_pb' < <file>`.

## The notification's tap

To check what tapping the notification opens, close the app's task first. A task started with `am start -n …/com.example.receiver.MainActivity` has the same base intent as the one the notification starts, so Android just brings it to the front and the tab doesn't change, which is misleading. The listener keeps running when the task is removed. The task id is in `adb shell dumpsys activity activities`, on the Receiver's task:

```sh
adb shell am stack remove <task id>
```
