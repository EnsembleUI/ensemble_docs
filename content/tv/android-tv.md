# Android TV

This page covers what is specific to running an Ensemble app on Android TV: setting up the Android project, running it on an emulator or a TV, how Ensemble detects a TV, and how it handles the remote. For focus navigation and the `tvOptions` property, start with the [TV overview](/tv/overview).

## Requirements

Android TV builds use the normal Flutter toolchain. There is no separate SDK.

- The same Flutter, JDK, Android Gradle Plugin and Kotlin versions as an Android phone build of your Ensemble app.
- An Android TV emulator image (Android Studio > Device Manager > **Television**), or an Android TV / Google TV device with developer options turned on.
- Your screens use [`tvOptions`](/tv/tv-options) on the widgets that should take focus. Without them, the remote cannot reach a widget.

## Set up the Android project for TV

The starter's `android/app/src/main/AndroidManifest.xml` is set up for phones. It does not declare Android TV support, so you must add the following entries yourself. Without them the app still runs from `adb` or `flutter run`, but it does not show on the TV home screen and Google Play does not offer it to TVs.

### 1. Declare TV support

Add these `uses-feature` entries inside `<manifest>`, before `<application>`:

```xml
<!-- The app does not need a touchscreen (TVs have none). -->
<uses-feature
    android:name="android.hardware.touchscreen"
    android:required="false" />

<!-- The app supports Android TV. Set required="true" for a TV-only app. -->
<uses-feature
    android:name="android.software.leanback"
    android:required="false" />
```

Use `android:required="false"` for `android.software.leanback` when the same APK also runs on phones and tablets. Use `true` only for an app that runs on TV alone.

### 2. Add the TV launcher category

Add `LEANBACK_LAUNCHER` to the intent filter of `MainActivity`, next to the existing `LAUNCHER` category:

```xml
<activity
    android:name=".MainActivity"
    ...>
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
        <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
    </intent-filter>
</activity>
```

Without `LEANBACK_LAUNCHER` the TV home screen does not list the app.

### 3. Add a banner

Android TV shows a banner, not the app icon, on its home screen. Add a 320 x 180 px image (for example `android/app/src/main/res/drawable-xhdpi/banner.png`) and reference it from `<application>`:

```xml
<application
    android:label="${appName}"
    android:icon="@mipmap/ic_launcher"
    android:banner="@drawable/banner"
    ...>
```

### 4. Check permissions that imply hardware

Some permissions make Google Play assume the app needs hardware that most TVs do not have, such as a camera, GPS or a microphone. The starter requests `ACCESS_FINE_LOCATION` by default. Remove permissions your TV app does not use, or declare the matching feature as optional:

```xml
<uses-feature android:name="android.hardware.camera" android:required="false" />
<uses-feature android:name="android.hardware.location.gps" android:required="false" />
<uses-feature android:name="android.hardware.microphone" android:required="false" />
```

Also leave optional modules (camera, QR scanner, location and so on) turned off unless the TV app needs them.

## Run on an Android TV emulator

1. In Android Studio, open **Device Manager** and create a virtual device from the **Television** category (for example "Television (1080p)"), with a recent system image.
2. Start the emulator.
3. From the starter directory, run:

```bash
flutter devices              # find the emulator id, for example emulator-5554
flutter run -d emulator-5554
```

Use the emulator's extended controls (the **...** button > **Directional pad**) or your keyboard's arrow keys to move focus. You can also send remote keys with `adb`:

```bash
adb shell input keyevent KEYCODE_DPAD_DOWN
adb shell input keyevent KEYCODE_DPAD_CENTER   # OK
adb shell input keyevent KEYCODE_BACK
```

## Run on a real Android TV

1. On the TV, open **Settings > Device Preferences > About** (the path varies by device) and select **Build** seven times to turn on developer options.
2. In **Developer options**, turn on **USB debugging** (some devices call it **ADB debugging** or **Network debugging**).
3. Find the TV's IP address in its network settings, then connect from your computer. Accept the prompt on the TV the first time.

```bash
adb connect 192.168.1.50:5555
flutter devices
flutter run -d 192.168.1.50:5555
```

For a release build, add `--no-tree-shake-icons` (for example `flutter run --release --no-tree-shake-icons -d <device id>`). Ensemble creates icons at runtime, the same as for phone builds. To publish on Google Play, follow [Android Play Store](/deploy/5-android-play-store) and add the Android TV form factor in the Play Console.

## How Ensemble detects Android TV

When the app starts, Ensemble reads the device's system features. The device is an Android TV when it reports any of these:

- `android.hardware.type.television`
- `android.software.leanback`
- `android.software.leanback_only`

When the device is a TV, Ensemble turns on TV focus handling: widgets with `tvOptions` become focusable and respond to the D-pad. On phones and tablets `tvOptions` has no effect, so the same screens work on both.

The device information loads asynchronously at startup. Until it has loaded, Android reports `isTV` as `false`.

You can check the device type in expressions and scripts:

| Getter               | Type    | Description                                                                 |
| -------------------- | ------- | --------------------------------------------------------------------------- |
| `device.isTV`        | boolean | `true` on Android TV and on Apple TV. `false` on every other device.        |
| `device.isAndroidTV` | boolean | `true` on Android TV only.                                                  |
| `device.isTvOS`      | boolean | `true` on Apple TV only. See [Apple TV](/tv/apple-tv).                      |
| `device.pixelRatio`  | number  | Physical pixels per logical pixel, for example `2.0` on a 1080p Android TV. |

`device.platform` is `android` on Android TV.

```yaml
View:
  body:
    Column:
      children:
        - Text:
            visible: ${device.isAndroidTV}
            text: Press OK to start watching
        - Text:
            visible: ${!device.isTV}
            text: Tap to start watching
```

## Remote keys

| Remote key                  | What Ensemble does                                                                                                          |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| D-pad up, down, left, right | Moves focus between focusable widgets, using their `tvOptions` row and order. See [Focus navigation](/tv/focus-navigation). |
| OK / Enter (center)         | Activates the focused widget, for example runs a button's `onTap`.                                                          |
| Back                        | Goes to Ensemble's Back handlers first, then to normal Back navigation. See below.                                          |

### Held OK activates once

When the user holds OK (or Enter, numpad Enter, or a game controller's A button), the focused widget activates once per press. Key repeats from the held button are ignored, so a held OK does not toggle a favorite or follow button several times. Held D-pad keys still repeat, so focus keeps moving while an arrow is held.

To let a widget repeat its action while OK is held, set `allowSelectRepeat: true` in its `tvOptions` (default: `false`). See [tvOptions](/tv/tv-options).

### Back

The Back button first arrives as a key press on the focused widget. Ensemble's Back handlers see it before navigation does:

- An open TV tooltip closes and focus returns to its anchor, when the tooltip's `dismissOnBack` option is `true` (the default). See [How tooltips work on TV](/actions/dismiss-tooltip#how-tooltips-work-on-tv).
- A `TabBar` with `tabFocusOnBack: true` in its styles moves focus from the tab content back to the selected tab.

If no handler uses the press, the normal Back runs: the current screen closes, or the app exits from its first screen. Apple TV follows the same order for its Menu button.

## Screen size

Most Android TV devices report a screen of **960 x 540 logical pixels**, drawn at a pixel ratio of 2.0 on a 1080p panel. Design TV screens for 960 x 540: `device.width` is `960` and `device.height` is `540` on these devices.

Apple TV reports 1920 x 1080 logical pixels. To make the same screens look the same size on Apple TV, see [Screen size on Apple TV](/tv/apple-tv#screen-size).

## Tips and limits

- Put `tvOptions` on the widget that has the action (for example the `Button`), not on a container around it. See [Focus navigation](/tv/focus-navigation).
- Leave room for overscan: keep important content away from the outer edges of the screen.
- Text that reads well on a phone can be too small from across a room. Check text sizes on a real TV.
- Text input on TV uses the system's on-screen keyboard, which is slow with a remote. Prefer choices the user can make with the D-pad.
- Features that need touch, a camera or GPS do not work on most TVs.
- Test with a real remote before release, including holding keys down.

## Testing checklist

- [ ] The app appears on the TV home screen with its banner.
- [ ] The app installs from Google Play on a TV (or `adb install` works, for internal testing).
- [ ] The first screen gives focus to a sensible widget when it opens.
- [ ] Every interactive widget can be reached with the D-pad and shows a visible focus indicator. See [Focus styling](/tv/focus-styling).
- [ ] Lists and grids scroll to keep the focused item visible. See [Scrolling](/tv/scrolling).
- [ ] Holding OK on a toggle or favorite button activates it once.
- [ ] Back closes open tooltips and dialogs before it leaves the screen.
- [ ] Back on the first screen exits the app (or does what your app intends).
- [ ] Layouts fit 960 x 540 without clipping.
- [ ] A release build (`--no-tree-shake-icons`) shows all icons.
