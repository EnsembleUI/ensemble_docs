# Host app integration

This page is for Flutter developers who show Ensemble screens inside their own Android TV or Apple TV app. If your app is built with Ensemble alone (for example from the starter), you don't need anything on this page: Ensemble's built-in focus system handles the remote. See [Android TV](/tv/android-tv) and [Apple TV](/tv/apple-tv).

When Ensemble is embedded in a TV app, both apps have a focus system. Without integration they act as two separate grids, and the D-pad cannot move from the host's UI (for example a top navigation bar) into Ensemble content and back. A `TVFocusProvider` lets the host register Ensemble's focusable widgets in its own focus grid, so focus moves across both as one.

For general embedding, see [Embed Flutter screen in an Ensemble app](/extending-ensemble/external-screen) and the starter's `lib/integrate_existing_app_with_Ensemble.dart`.

## Pass a focus provider to EnsembleApp

`EnsembleApp` takes these TV-related parameters:

| Parameter         | Type                         | Description                                                                                                                                                                                                    |
| ----------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `tvFocusProvider` | `TVFocusProvider?`           | The host's focus system. When set, every focusable Ensemble widget is wrapped by the host's `wrapFocusable` instead of Ensemble's built-in focus widget. Default: `null` (Ensemble uses its own focus system). |
| `navigatorKey`    | `GlobalKey<NavigatorState>?` | The host's navigator. Screens opened with `asExternal: true` are pushed onto it. Default: `null`.                                                                                                              |
| `screenPayload`   | `ScreenPayload?`             | The Ensemble screen to show, for example `ScreenPayload(screenName: 'Home')`. Default: the app's home screen.                                                                                                  |

```dart
import 'package:ensemble/ensemble_app.dart';
import 'package:ensemble/framework/tv/apple_tv_back_bridge.dart';
import 'package:ensemble/page_model.dart';
import 'package:flutter/material.dart';

final hostNavigatorKey = GlobalKey<NavigatorState>();

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  // Apple TV only: must run before runApp. Does nothing on other platforms.
  AppleTVBackBridge.install();
  runApp(const MyTVApp());
}

class CategoryTab extends StatelessWidget {
  const CategoryTab({super.key});

  @override
  Widget build(BuildContext context) {
    return EnsembleApp(
      screenPayload: ScreenPayload(screenName: 'Category'),
      navigatorKey: hostNavigatorKey,
      tvFocusProvider: MyFocusProvider(),
    );
  }
}
```

## The TVFocusProvider interface

Import it from `package:ensemble/framework/tv/tv_focus_provider.dart`. Only `wrapFocusable` is required. Every other member has a default.

| Member                     | Type / signature                                                               | Description                                                                                                                                                                               |
| -------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `wrapFocusable(...)`       | `Widget`                                                                       | Required. Wraps one focusable Ensemble widget in the host's focus widget. See below.                                                                                                      |
| `rowOffset`                | `double`                                                                       | Added to every `tvOptions.row` from YAML, so Ensemble content starts at this row of the host's grid. Default: `0`.                                                                        |
| `orderOffset`              | `double`                                                                       | Added to every `tvOptions.order` from YAML, so Ensemble content starts at this column of the host's grid. Default: `0`.                                                                   |
| `focusBorderColor`         | `Color?`                                                                       | Focus border color. Default: `null` (Ensemble's own value applies).                                                                                                                       |
| `focusBorderWidth`         | `double?`                                                                      | Focus border width. Default: `null`.                                                                                                                                                      |
| `focusBorderRadius`        | `double?`                                                                      | Focus border corner radius. Default: `null`.                                                                                                                                              |
| `focusAnimationDurationMs` | `int?`                                                                         | Focus animation duration in milliseconds. Default: `null`.                                                                                                                                |
| `handlesHorizontalScroll`  | `bool`                                                                         | Set to `true` when the host scrolls horizontal lists to the focused item itself. Ensemble then skips its own horizontal scrolling, so the list doesn't scroll twice. Default: `false`.    |
| `requestFocusAt(...)`      | `void (BuildContext context, double row, [double? order, String? focusGroup])` | Moves focus to the widget at a grid position. Ensemble calls it from edge navigation. The default finds Ensemble's own focus widgets; override it if your focus widgets use another type. |
| `requestFocusByEdge(...)`  | `void`                                                                         | Moves focus into another focus group from an edge, in a `TVFocusDirection` (`left`, `right`, `top`, `bottom`). Same default as `requestFocusAt`.                                          |
| `saveRowPosition(...)`     | `void ({route, row, order, focusGroup})`                                       | Called when a widget with `rememberRowPosition` gains focus, so the host can restore the column later. `row` and `order` are relative (offsets not added). Default: does nothing.         |
| `dispose()`                | `void`                                                                         | Releases resources the provider holds. Default: does nothing.                                                                                                                             |

### What wrapFocusable receives

Ensemble calls `wrapFocusable` once for each widget that has `tvOptions` with a `row`, and for TV tab buttons and the TV scrollbar. The parameters come from the widget's [tvOptions](/tv/tv-options):

| Parameter                                                | Type                                  | Description                                                                                                                                      |
| -------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `row`                                                    | `double`                              | The widget's row in the host's grid: `tvOptions.row` plus `rowOffset`.                                                                           |
| `order`                                                  | `double`                              | The widget's column in the host's grid: `tvOptions.order` (default `0`) plus `orderOffset`.                                                      |
| `child`                                                  | `Widget`                              | The Ensemble widget to make focusable.                                                                                                           |
| `isRowEntryPoint`                                        | `bool`                                | This widget should get focus when the user moves into its row from another row. Default: `false`.                                                |
| `lockHorizontalNavigation`                               | `bool`                                | Keep focus in this row at its left and right ends. Default: `false`.                                                                             |
| `delegateHorizontalNavigation`                           | `bool`                                | Pass left and right to the parent scope instead of moving focus, for example so a carousel switches slides. Default: `false`.                    |
| `focusGroup`                                             | `String?`                             | Logical group. D-pad moves stay inside the group unless an edge handler moves focus. Default: `null`.                                            |
| `rememberRowPosition`                                    | `bool`                                | Return to the last focused column when the user comes back to this row. Default: `false`.                                                        |
| `primaryFocusNode`                                       | `FocusNode?`                          | The focus node of the Ensemble widget, when it has one. Default: `null`.                                                                         |
| `onRightEdge`, `onLeftEdge`, `onTopEdge`, `onBottomEdge` | `VoidCallback?`                       | Call these when the user presses that direction at the edge of the grid. They come from edge navigation and the list scrollbar. Default: `null`. |
| `onBackPressed`                                          | `KeyEventResult Function(FocusNode)?` | Part of the interface, but Ensemble does not pass it at present. Default: `null`.                                                                |

The widget you return should handle the arrow keys, take part in the host's focus grid, keep the focused item visible, and call the edge callbacks at the grid's edges.

```dart
import 'package:ensemble/framework/tv/tv_focus_provider.dart';
import 'package:flutter/material.dart';

class MyFocusProvider extends TVFocusProvider {
  // The host's tab bar is row 0. Ensemble content starts below it.
  @override
  double get rowOffset => 1;

  // The "Category" tab is at column 5. Up from Ensemble content lands on it.
  @override
  double get orderOffset => 5;

  @override
  Color? get focusBorderColor => const Color(0xFF00AAFF);

  @override
  Widget wrapFocusable({
    required double row,
    required double order,
    required Widget child,
    bool isRowEntryPoint = false,
    bool lockHorizontalNavigation = false,
    bool delegateHorizontalNavigation = false,
    String? focusGroup,
    bool rememberRowPosition = false,
    FocusNode? primaryFocusNode,
    KeyEventResult Function(FocusNode node)? onBackPressed,
    VoidCallback? onRightEdge,
    VoidCallback? onLeftEdge,
    VoidCallback? onTopEdge,
    VoidCallback? onBottomEdge,
  }) {
    // HostFocusable is the host app's own focus widget.
    return HostFocusable(
      row: row,
      order: order,
      isRowEntryPoint: isRowEntryPoint,
      lockHorizontalNavigation: lockHorizontalNavigation,
      delegateHorizontalNavigation: delegateHorizontalNavigation,
      onRightEdge: onRightEdge,
      onLeftEdge: onLeftEdge,
      onTopEdge: onTopEdge,
      onBottomEdge: onBottomEdge,
      child: child,
    );
  }
}
```

### Aligning Ensemble's grid with the host's grid

Rows and orders in YAML start at `0` on every Ensemble screen. The offsets place them in the host's grid. For example, with the host's tab bar at row 0 and the active tab at column 5:

```
Host tab bar (row 0):     [Home:0] [Live:1] [Movies:2] [Series:3] [Watchlist:4] [Category:5]
Ensemble content (row 1): [Item:5] [Item:6] [Item:7] [Item:8]
```

With `rowOffset: 1` and `orderOffset: 5`, the YAML below produces the second line. Up from the first item lands on the Category tab, and down from the tab lands on the first item.

```yaml
Row:
  children:
    - Button:
        label: News
        styles:
          tvOptions:
            row: 0
            order: 0
            isRowEntryPoint: true
    - Button:
        label: Sports
        styles:
          tvOptions:
            row: 0
            order: 1
    - Button:
        label: Kids
        styles:
          tvOptions:
            row: 0
            order: 2
    - Button:
        label: Music
        styles:
          tvOptions:
            row: 0
            order: 3
```

Change `orderOffset` when the host's active tab changes, so Up keeps landing on the right tab. `saveRowPosition` receives relative values, so add your offsets there yourself.

### Focus styling

The focus border is resolved in this order, highest first:

1. The widget's own `tvOptions` (`focusBorderColor` and so on).
2. The TV tokens in the app's theme. See [Focus styling](/tv/focus-styling).
3. The provider's `focusBorderColor`, `focusBorderWidth`, `focusBorderRadius` and `focusAnimationDurationMs`.
4. The widget's own border styles.
5. Ensemble's default.

## Screens opened with asExternal

`navigateScreen` with `asExternal: true` pushes the screen onto the host's navigator (the `navigatorKey` you passed to `EnsembleApp`) instead of Ensemble's own:

```yaml
Button:
  label: Details
  onTap:
    navigateScreen:
      name: ProgramDetails
      asExternal: true
      inputs:
        programId: ${item.id}
```

These screens sit outside `EnsembleApp`, so some things differ:

- **The `TVFocusProvider` is not used.** Ensemble's built-in focus widget handles focus on these screens, because the provider scope interferes with tab bar and text input focus there.
- **Focus colors come from the theme.** Ensemble wraps the screen in its theme, so set focus styling with the theme's TV tokens, not the provider. See [Focus styling](/tv/focus-styling).
- **Scrolling** gets Ensemble's Apple TV scroll behavior on Apple TV, the same as inside `EnsembleApp`.
- **Held OK** still activates once per press. See [Android TV](/tv/android-tv#held-ok-activates-once).
- **`APPLE_TV_ANDROID_TV_SIZE`** does not scale them. It only scales what is inside `EnsembleApp`. Your host's own scaling applies instead.
- `asExternal` can't be combined with `navigateScreen`'s `stack`.

## Back button

### Android TV

An embedded `EnsembleApp` never tells Android that it can't handle Back. Without this, its single-screen navigator would win over the host's, and Android would close the app before the host's `PopScope` runs. When Ensemble can handle Back, the request still reaches the host as usual.

If your host receives Back as a route pop (Android 13 and later with `android:enableOnBackInvokedCallback="true"`), call `TVTooltipRegistry.handleBack()` before your own Back handling. It closes the most recently opened TV tooltip on the current screen (unless that tooltip sets `options.dismissOnBack: false`) and returns `true`, or returns `false` and changes nothing. It also stops a single Back press that already closed a tooltip from navigating as well.

```dart
import 'package:ensemble/framework/tv/tv_tooltip_registry.dart';

PopScope(
  canPop: false,
  onPopInvokedWithResult: (didPop, result) {
    if (didPop) return;
    if (TVTooltipRegistry.handleBack()) return; // a tooltip used the Back press
    hostHandleBack();
  },
  child: content,
);
```

### Apple TV Menu button

flutter-tvos sends the Siri Remote's Menu button only as a system Back, so Back key handlers (TV tooltips, `tabFocusOnBack`, your own) would never see it. `AppleTVBackBridge` first sends Menu to the focused widget as a Back key press. If a handler uses it, Menu stops there. Otherwise the system Back runs. This is the same order as on Android TV.

Flutter asks Back listeners in the order they were registered, so the bridge must be registered before any navigator. `EnsembleApp` installs it itself, but in a host app your navigator exists before `EnsembleApp` starts. Call `AppleTVBackBridge.install()` before `runApp`:

```dart
import 'package:ensemble/framework/tv/apple_tv_back_bridge.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  AppleTVBackBridge.install();
  runApp(const MyTVApp());
}
```

`install()` does nothing outside Apple TV, and calling it more than once is safe.

## Hosts that scale their UI

Some hosts draw a smaller layout and scale it up, for example a 960 x 540 layout drawn at 2x on a 1920 x 1080 Apple TV. Ensemble's TV focus scrolling measures the focused item in the list's own coordinates, so it scrolls correctly inside a scaled host: items that are on screen are not treated as off screen, and lanes keep their leading margin. Unscaled hosts behave the same as before.

If your host already scales its Apple TV UI, leave `APPLE_TV_ANDROID_TV_SIZE` off. Turning it on as well would scale Ensemble content twice. See [Screen size on Apple TV](/tv/apple-tv#screen-size).

## Integration checklist

- [ ] A `TVFocusProvider` implementation that wraps Ensemble widgets in the host's focus widget and forwards `isRowEntryPoint`, `lockHorizontalNavigation`, `delegateHorizontalNavigation` and the edge callbacks.
- [ ] The host's focus widget hands left and right to its parent when `delegateHorizontalNavigation` is `true`, so carousels can switch slides.
- [ ] `rowOffset` and `orderOffset` place Ensemble content in the right row and column. Up from Ensemble lands on the expected host widget, and Down from it lands in Ensemble content.
- [ ] `handlesHorizontalScroll` is `true` only if the host scrolls horizontal lists itself.
- [ ] `EnsembleApp` receives `tvFocusProvider`, and `navigatorKey` if any screen uses `asExternal`.
- [ ] The theme's TV tokens style focus on `asExternal` screens.
- [ ] Android TV: Back closes tooltips first and never closes the app unexpectedly. Call `TVTooltipRegistry.handleBack()` if Back arrives as a route pop.
- [ ] Apple TV: `AppleTVBackBridge.install()` runs before `runApp`.
- [ ] Apple TV: `APPLE_TV_ANDROID_TV_SIZE` is off if the host scales its UI.
