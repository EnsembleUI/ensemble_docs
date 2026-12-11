# TripleSwitch widget

The TripleSwitch Widget enables the rendering of switch toggle elements, providing users with an intuitive and interactive way to toggle between three states (off, mixed, on) within your application.

[Test in Kitchen Sink](https://studio.ensembleui.com/app/e24402cb-75e2-404c-866c-29e6c3dd7992/screen/)

## Properties

| Property     | Type   | Description                                                                                                                                                                                              |
| :----------- | :----- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id           | string | ID to be referenced later                                                                                                                                                                                |
| onChange     | action | Call Ensemble's built-in functions or execute code when the input changes. Note for free-form text input, this event only dispatches if the text changes AND the focus is lost (e.g. clicking on button) |
| value        | string | Specifying the value of your switch widget (off, mixed, on)                                                                                                                                              |
| styles       | object | [see properties](#styles)                                                                                                                                                                                |
| leadingText  | string | Sets the text displayed before the checkbox                                                                                                                                                              |
| trailingText | string | Sets the text displayed after the checkbox                                                                                                                                                               |

### styles

| Property           | Type              | Description                                                                                                                                                                                                                          |
| :----------------- | :---------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| activeColor        | integer or string | Sets the active color of the switch widget, starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`         |
| inactiveColor      | integer or string | Sets the inactive color of the switch widget, starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`       |
| mixedColor         | integer or string | Sets the mixed state color of the switch widget, starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`    |
| activeThumbColor   | integer or string | Sets the active thumb color of the switch widget, starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`   |
| inactiveThumbColor | integer or string | Sets the inactive thumb color of the switch widget, starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange` |

## TV

On Android TV and Apple TV (only when `device.isTV` is true), a TripleSwitch takes D-pad focus when `styles.tvOptions.row` is set. The switch has one tap target per state (`off`, `mixed`, `on`), and OK sets the state of the target that has focus, the same as tapping that part of the switch. It honors the navigation keys `row`, `order`, `isRowEntryPoint`, `focusGroup`, `rememberRowPosition`, `edges`, `lockHorizontalNavigation` and `delegateHorizontalNavigation`, but keeps its own focus appearance: the focus border, the `scale`, `elevation` and `opacity` effects and the scroll keys in `tvOptions` don't apply, and its `hasFocus` getter is not updated. Holding OK activates it once per press unless `tvOptions.allowSelectRepeat` is `true`.

```yaml
TripleSwitch:
  id: subtitles
  trailingText: Subtitles
  styles:
    tvOptions:
      row: 2
      order: 0
```

All widgets that take focus also accept the common `tvOptions` keys (`row`, `order`, `isRowEntryPoint`, focus border, `scale`, ...). See the [tvOptions reference](/tv/tv-options).
