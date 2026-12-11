# Device object

You have access to the following properties of the device.

## device.platform

Returns the device platform, such as `web`, `ios`, `android`, `windows`, and `mac`.

```yaml
View:
  body:
    Text:
      text: ${device.platform}
```

## device.width and device.height

Returns the device width and height as integers.

```yaml
View:
  body:
    Text:
      text: Current device is ${device.height} by ${device.width}
```

## Safe area

A safe area defines the area within a view that isn’t covered by a navigation bar, tab bar, toolbar, etc. Safe areas are essential for avoiding a device’s interactive and display features, like the Dynamic Island on iPhone.

[See Apple Guidelines](https://developer.apple.com/design/human-interface-guidelines/layout)

[Android Guidelines](https://developer.android.com/develop/ui/views/layout/display-cutout)

It is only relevant if your view does not have a `header` and uses `useSafeAra: false`.

```yaml
View:
  styles:
    useSafeArea: false

  body:
    Column:
      styles:
        padding: 40
      children:
        - Text:
            text: Size of top area used by device is ${device.safeAreaTop}
        - Text:
            text: Size of bottom area used by device is ${device.safeAreaBottom}
```

## device.pixelRatio

Returns the number of physical pixels per logical pixel, as a decimal number (for example `2.0` on a 1080p Android TV, or `3.0` on many phones).

```yaml
View:
  body:
    Text:
      text: Pixel ratio is ${device.pixelRatio}
```

## device.wakelockEnabled

Returns `true` while the screen wakelock is enabled, which keeps the screen from turning off because of inactivity, and `false` when the device follows its normal screen timeout. The value is read from the device when the app starts and updated each time the [wakelock action](/actions/wakelock) runs.

Changing the wakelock does not re-evaluate bindings such as `${device.wakelockEnabled}`, so read the value in code, for example in the action's `onComplete`.

```yaml
View:
  body:
    Column:
      styles: { gap: 16, padding: 24 }
      children:
        - Text:
            id: wakelockStatus
            text: "Wakelock is ${device.wakelockEnabled ? 'enabled' : 'disabled'}"
        - Button:
            label: Toggle Wakelock
            onTap:
              wakelock:
                enable: ${!device.wakelockEnabled}
                onComplete: |
                  //@code
                  wakelockStatus.text = 'Wakelock is ' + (device.wakelockEnabled ? 'enabled' : 'disabled');
```

## TV detection

Use these properties to adapt a screen when your app runs on a TV. Each one is available as a property (`device.isTV`) and as a method (`device.isTV()`), and returns `true` or `false`.

| Property    | Description                                                                                                                                                                                   |
| :---------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| isTV        | `true` on Android TV and Apple TV. `false` on phones, tablets, desktop and the web.                                                                                                           |
| isAndroidTV | `true` on Android TV only. Android TV is detected from the device's TV system features (`android.hardware.type.television`, `android.software.leanback` or `android.software.leanback_only`). |
| isTvOS      | `true` on Apple TV (tvOS) only. On Apple TV, `device.platform` returns `ios`, so use `isTvOS` to tell Apple TV apart from iPhone and iPad.                                                    |

On Android, device information loads in the background when the app starts. Until it has loaded, `isTV` and `isAndroidTV` return `false`.

```yaml
View:
  body:
    Column:
      styles:
        padding: "${device.isTV ? 48 : 16}"
        gap: 16
      children:
        - Text:
            text: "${device.isTvOS ? 'Running on Apple TV' : (device.isAndroidTV ? 'Running on Android TV' : 'Not a TV')}"
        - Button:
            label: Continue
            onTap:
              executeCode:
                body: |
                  if (device.isTV()) {
                    ensemble.navigateScreen('TVHome');
                  } else {
                    ensemble.navigateScreen('Home');
                  }
```

See [TV overview](/tv/overview) for building apps for Android TV and Apple TV.
