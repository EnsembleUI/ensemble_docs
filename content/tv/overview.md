# TV overview

Ensemble apps run on TVs as well as on phones, tablets and the web. On a TV the user has no touch screen. They use a remote with a D-pad (up, down, left, right), an OK button and a Back button. Ensemble supports this with D-pad focus navigation: one widget at a time has focus, the user moves focus with the D-pad, and OK activates the focused widget.

## Supported platforms

| Platform   | How it runs                                                                                               | Details                      |
| :--------- | :-------------------------------------------------------------------------------------------------------- | :--------------------------- |
| Android TV | The standard Android build, with TV entries in the Android manifest.                                      | [Android TV](/tv/android-tv) |
| Apple TV   | A tvOS build made with [flutter-tvos](https://github.com/flutter-tvos), a Flutter fork that targets tvOS. | [Apple TV](/tv/apple-tv)     |

Both platforms share the same YAML. The focus, styling and scrolling features in this section work the same way on Android TV and Apple TV unless a page says otherwise.

## TV mode is automatic

You don't switch TV mode on. When the app starts, Ensemble checks the device:

- **Android TV**: the device is a TV when it reports one of the system features `android.hardware.type.television`, `android.software.leanback` or `android.software.leanback_only`. The device information loads asynchronously at startup, so `device.isTV` is `false` until it has loaded.
- **Apple TV**: the app runs on tvOS.
- **Web**: never a TV.

When the device is a TV, Ensemble turns on its TV features: widgets with [`tvOptions`](/tv/tv-options) become focusable, the focused widget shows a focus border, and lists scroll to keep the focused widget visible.

Nothing changes on phones, tablets or the web. `tvOptions` and the other TV-only properties are ignored there, so the same screens work on every device.

## Detect a TV in expressions and scripts

The [device object](/device-object) has three TV getters:

| Getter               | Type    | Description                                                          |
| :------------------- | :------ | :------------------------------------------------------------------- |
| `device.isTV`        | boolean | `true` on Android TV and on Apple TV. `false` on every other device. |
| `device.isAndroidTV` | boolean | `true` on Android TV only.                                           |
| `device.isTvOS`      | boolean | `true` on Apple TV only.                                             |

Apple TV reports `device.platform` as `ios`, so use `device.isTvOS` (not `device.platform`) to tell an Apple TV from an iPhone or iPad.

```yaml
View:
  body:
    Column:
      styles:
        gap: 16
        padding: 48
      children:
        - Text:
            visible: ${device.isTV}
            text: Press OK on your remote to start watching
        - Text:
            visible: ${!device.isTV}
            text: Tap to start watching
        - Text:
            visible: ${device.isTvOS}
            text: Running on Apple TV
```

The getters also work in JavaScript:

```yaml
onLoad:
  executeCode:
    body: |
      if (device.isTV) {
        ensemble.storage.columns = 6;
      } else {
        ensemble.storage.columns = 2;
      }
```

## How focus works on TV

A TV screen is a grid of focusable widgets. You place each focusable widget on the grid with two numbers in its `styles.tvOptions`:

- `row`: the widget's vertical position. Up and down move between rows.
- `order`: the widget's position within its row. Left and right move between orders in the same row.

```
            order 0        order 1        order 2        order 3
          +--------------+--------------+--------------+--------------+
  row 0   | Back         |              |              |              |
          +--------------+--------------+--------------+--------------+
  row 1   | Movie 1      | Movie 2      | Movie 3      | Movie 4      |   <- left / right
          +--------------+--------------+--------------+--------------+
  row 2   | Series 1     | Series 2     |              |              |
          +--------------+--------------+--------------+--------------+
                 ^
                 | up / down moves between rows
```

A widget without `tvOptions.row` is not focusable on TV. To be focusable, a widget also needs something to activate: an `onTap` or `onLongPress` on a layout widget such as `Column`, `Row` or `Stack`, or a widget that is interactive by itself, such as `Button` or a form input (a `Button` or `Icon` also needs a box style such as `backgroundColor` or `borderRadius`).

```yaml
Column:
  styles:
    gap: 16
  children:
    - Button:
        label: Back
        onTap: navigateBack
        styles:
          borderRadius: 8
          tvOptions:
            row: 0
            order: 0
    - Row:
        styles:
          gap: 12
        children:
          - Column:
              onTap:
                navigateScreen:
                  name: MovieDetails
              styles:
                padding: 12
                tvOptions:
                  row: 1
                  order: 0
              children:
                - Text:
                    text: Movie 1
          - Column:
              onTap:
                navigateScreen:
                  name: MovieDetails
              styles:
                padding: 12
                tvOptions:
                  row: 1
                  order: 1
              children:
                - Text:
                    text: Movie 2
```

Pressing down on **Back** moves focus to **Movie 1**. Pressing right on **Movie 1** moves focus to **Movie 2**. OK runs the focused widget's `onTap`. Back closes the screen, unless a widget handles it first (for example an open tooltip).

When a focused widget is outside the visible area of a scrollable list or page, Ensemble scrolls it into view.

## What to read next

- [Focus navigation](/tv/focus-navigation): rows and orders in detail, entry points, focus groups, edges, remembered positions and the Back key.
- [tvOptions reference](/tv/tv-options): every `tvOptions` key with its type and default.
- [Focus styling](/tv/focus-styling): the focus border, focused-state effects and app-wide focus tokens in the theme.
- [Scrolling](/tv/scrolling): how lists and pages scroll to follow focus, and the focusable ListView scrollbar.
- Widget reference pages: each widget that takes focus on TV, such as [Button](/widgets/button#tv), [Carousel](/widgets/carousel#tv), [ListView](/widgets/listview#tv), [GridView](/widgets/gridview#tv) and [TabBar](/widgets/tabbar#tv), has a TV section. TV tooltips are covered in [dismissTooltip](/actions/dismiss-tooltip#how-tooltips-work-on-tv), the collapsing header and page background in [Screen structure](/screens-and-widgets/screen-structure#headercollapsibleheader).
- [Embedding in a TV app](/tv/host-app): showing Ensemble screens inside an existing Flutter TV app with its own focus system.
- [Android TV](/tv/android-tv): project setup, emulator and device testing.
- [Apple TV](/tv/apple-tv): building for tvOS with flutter-tvos.
