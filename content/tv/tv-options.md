# tvOptions reference

`tvOptions` groups every TV setting of a widget. Set it under the widget's `styles`. It only takes effect on TV (Android TV and Apple TV) and is ignored on phones, tablets and the web.

```yaml
Column:
  onTap:
    navigateScreen:
      name: Details
  styles:
    tvOptions:
      row: 1
      order: 0
      isRowEntryPoint: true
      focusBorderRadius: 12
      scale: 1.05
```

`tvOptions` must be an object. Any other value (for example a string) is ignored.

## Which widgets accept tvOptions

| Widgets                                                                                                                                  | What tvOptions does                                                                                                                                                                                                                                                                                               |
| :--------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Column`, `Row`, `Flex`, `FlexColumn`, `FlexRow`, `FittedColumn`, `FittedRow`, `Stack` with `onTap` or `onLongPress`                     | Makes the widget focusable. All navigation, focus indicator, focused state and scroll keys apply.                                                                                                                                                                                                                 |
| `Button`, `Icon` with `onTap`, and other widgets with their own focusable control                                                        | Places the widget on the focus grid and draws the focus border, but only when the widget also has a box style such as `backgroundColor` or `borderRadius`. All navigation, focus indicator and focused state keys apply. In `legacy` mode only vertical scrolling follows focus (see [Scrolling](/tv/scrolling)). |
| Form inputs: `TextInput`, `PasswordInput`, `Dropdown`, `Date`, `Time`, `Checkbox`, `Switch`, `Radio`, `RadioGroup`, `Slider`, `TagInput` | Places the input on the focus grid. The navigation keys apply (`row`, `order`, `isRowEntryPoint`, `focusGroup`, `rememberRowPosition`, `edges`, `lockHorizontalNavigation`, `delegateHorizontalNavigation`). `Checkbox` and `Switch` also honor `allowSelectRepeat`. The input keeps its own focus appearance.    |
| `Carousel`                                                                                                                               | Configures slide navigation with the [Carousel keys](#carousel).                                                                                                                                                                                                                                                  |
| `ListView`                                                                                                                               | Adds a focusable scrollbar with [`scrollbarOptions`](#listview-scrollbar). Its `row` and `order` are used for the scrollbar when no item in the list is focusable.                                                                                                                                                |
| `TabBar`                                                                                                                                 | `row` places the tabs on the page grid (the TabBar's own `tvRow` style takes precedence). `verticalScrollPadding` sets the padding used to reveal a focused tab. See [TabBar](/widgets/tabbar#tv).                                                                                                                |
| Any widget with box styles, including containers without `onTap`                                                                         | `focusGroup`, `edges` and `rememberRowPosition` are passed down to the focusable widgets inside (they are inherited).                                                                                                                                                                                             |

A widget without `row` is not focusable on TV. Its `focusGroup`, `edges`, `rememberRowPosition` and (on Carousel and ListView) container keys still apply.

## Navigation

See [Focus navigation](/tv/focus-navigation) for how these keys move focus.

| Property                     | Type    | Description                                                                                                                                                                                                                      |
| :--------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| row                          | number  | Vertical position on the focus grid. Up and down move between rows. Required for the widget to be focusable; when omitted, the widget is not focusable on TV. Rows don't need to be consecutive and can be decimals.             |
| order                        | number  | Horizontal position within the row. Left and right move between orders; lower values are further left. Default: `0`.                                                                                                             |
| isRowEntryPoint              | boolean | Gives this widget focus when the user enters its row with up or down. Default: `false`.                                                                                                                                          |
| focusGroup                   | string  | Limits navigation to widgets in the same group. Widgets without a group can reach every widget on the screen. Inherited by focusable widgets inside. No default.                                                                 |
| rememberRowPosition          | boolean | Remembers the last focused order in a row and returns to it when the user comes back with up or down. Scoped to the current screen. Inherited by focusable widgets inside. Default: `false`.                                     |
| lockHorizontalNavigation     | boolean | Keeps focus on the widget when the user presses left on the first widget or right on the last widget of the row, instead of passing the key on. Default: `false`.                                                                |
| delegateHorizontalNavigation | boolean | Ignores left and right so the key goes to the parent, for example a Carousel that switches slides. Default: `false`.                                                                                                             |
| allowSelectRepeat            | boolean | Lets the widget activate repeatedly while OK is held. When `false`, a held OK activates once per press. Applies to layout widgets with `onTap` or `onLongPress`, `Icon` with `onTap`, `Switch` and `Checkbox`. Default: `false`. |

## Edges

`edges` sends focus to a target when the user presses a D-pad key at the edge of the grid. It is inherited per direction by the focusable widgets inside. See [Edges](/tv/focus-navigation#edges) for how the target is chosen.

| Property     | Type   | Description                                            |
| :----------- | :----- | :----------------------------------------------------- |
| edges.top    | object | Target when the user presses up in the first row.      |
| edges.bottom | object | Target when the user presses down in the last row.     |
| edges.left   | object | Target when the user presses left on the first widget. |
| edges.right  | object | Target when the user presses right on the last widget. |

Each target accepts:

| Property         | Type   | Description                                                                                                                        |
| :--------------- | :----- | :--------------------------------------------------------------------------------------------------------------------------------- |
| targetFocusGroup | string | The focus group to move to. When omitted, every focusable widget on the screen is a candidate.                                     |
| targetRow        | number | The row to move to. The nearest existing row is used. When omitted, the row is chosen from the direction.                          |
| targetOrder      | number | The order to move to in the target row. The nearest existing order is used. When omitted, the widget is chosen from the direction. |

A target needs `targetRow` or `targetFocusGroup`. A target with neither is ignored.

```yaml
tvOptions:
  focusGroup: menu
  edges:
    right:
      targetFocusGroup: content
      targetRow: 0
```

## Focus indicator

The focus indicator is the border drawn around the focused widget. See [Focus styling](/tv/focus-styling) for the full fallback order.

| Property          | Type                          | Description                                                                                                                                                                                                                        |
| :---------------- | :---------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| focusBorderColor  | [Color](/widgets/types#color) | Color of the focus border. Default: the theme's `Tokens.TV.focusBorderColor`, then the host app's focus color, then the widget's `borderColor`, then the app's primary color.                                                      |
| focusBorderWidth  | number                        | Width of the focus border in logical pixels. Default: the theme's `Tokens.TV.focusBorderWidth`, then the host app's value, then the widget's `borderWidth`, then `3`.                                                              |
| focusBorderRadius | number                        | Corner radius of the focus border in logical pixels. Use half the widget's height for a circle or pill. Default: the theme's `Tokens.TV.focusBorderRadius`, then the host app's value, then the widget's `borderRadius`, then `8`. |

## Focused state

These effects apply while the widget has focus and animate in and out with the focus animation duration (default `150` ms, see [Focus styling](/tv/focus-styling#theme-tokens)). They apply to layout widgets with `onTap` or `onLongPress`, `Button`, `Icon` with `onTap`, and other widgets with their own focusable control.

| Property  | Type    | Description                                                                                                                                     |
| :-------- | :------ | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| scale     | number  | Scale factor while focused, for example `1.05` for 5% larger. Minimum: 0, Maximum: 3. When unfocused the scale is `1`. No default (no scaling). |
| elevation | integer | Shadow depth while focused. Minimum: 0, Maximum: 24. When unfocused the elevation is `0`. No default (no shadow).                               |
| opacity   | number  | Opacity while focused, from `0.0` to `1.0`. When unfocused the widget uses its own `opacity` style, or `1.0`. No default (no change).           |

A value outside the range is ignored, as if the key were not set.

To change other styles when focused, such as `backgroundColor`, `borderColor`, `padding`, `margin` or a text color, bind them to the widget's [`hasFocus`](/tv/focus-navigation#react-to-focus-with-hasfocus) getter. `tvOptions` does not accept `backgroundColor`, `backgroundGradient`, `borderColor`, `borderWidth`, `borderRadius`, `boxShadow`, `padding` or `margin`; those keys are ignored.

```yaml
Column:
  id: card
  onTap:
    navigateScreen:
      name: Details
  styles:
    backgroundColor: "${card.hasFocus ? '0xFF2A2A2A' : '0xFF1A1A1A'}"
    tvOptions:
      row: 1
      order: 0
      scale: 1.05
      elevation: 8
```

## Scroll behavior

These keys control how scrollable ancestors move to keep the focused widget visible. See [Scrolling](/tv/scrolling).

| Property                | Type    | Description                                                                                                                                                                                                                                                                                                                                  |
| :---------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| scrollMode              | string  | How focus scrolling works. `legacy`: Ensemble's own scrolling, which centers items in horizontal lists and honors the padding and fixed-focus keys below. `keepVisible`: scrolls each scrollable ancestor by the smallest amount needed to show the widget. The value is not case-sensitive; unknown values use `legacy`. Default: `legacy`. |
| fixedFocusScroll        | boolean | In a horizontal list, keeps the focused item at a fixed distance from the left edge while the content scrolls under it. `legacy` mode only. Default: `false`.                                                                                                                                                                                |
| fixedFocusOffset        | number  | Distance from the left edge of the horizontal list, in logical pixels, where the focused item stays when `fixedFocusScroll` is `true`. `legacy` mode only. Default: `48`.                                                                                                                                                                    |
| verticalScrollPadding   | number  | Space, in logical pixels, kept between the focused widget and the top or bottom edge of the vertical scrollable after it scrolls. Use a larger value when a header covers the top of the list. `legacy` mode only. Default: `50`.                                                                                                            |
| horizontalScrollPadding | number  | Margin, in logical pixels, from the left and right edges of a horizontal list. An item closer to an edge than this is treated as not fully visible and is scrolled to the center. `legacy` mode only. Default: `16`.                                                                                                                         |
| scrollAnimationDuration | integer | Duration of the focus scroll animation in milliseconds. Default: `200`.                                                                                                                                                                                                                                                                      |
| scrollAnimationCurve    | string  | Curve of the focus scroll animation. One of `easeIn`, `easeOut`, `easeInOut`, `linear`, `decelerate`, `ease`, `fastOutSlowIn`, `bounceOut`, `elasticOut` (not case-sensitive). Default: `easeOut` for horizontal scrolling and `easeInOut` for vertical scrolling and `keepVisible` mode. Unknown values use the default.                    |
| resetScrollOnFocus      | boolean | Scrolls the screen's main vertical scrollable back to the top when this widget gains focus. Useful on a top navigation row, so that going back up shows the top of the page. Works in both modes. Applies to layout widgets with `onTap` or `onLongPress` only. Default: `false`.                                                            |

## Carousel

Set these on the `Carousel` widget itself. See [Carousel](/widgets/carousel#tv).

| Property                 | Type    | Description                                                                                                                                                                                     |
| :----------------------- | :------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| interceptHorizontalNav   | boolean | Switches slides with left and right. Focus moves between the focusable widgets in a slide first; at the first or last one, left or right moves to the previous or next slide. Default: `false`. |
| pauseAutoplayOnFocus     | boolean | Pauses `autoplay` while any widget inside the carousel has focus, and resumes it when focus leaves. Default: `false`.                                                                           |
| restoreFocusOnPageChange | boolean | After a slide change while the carousel has focus, moves focus to the first focusable widget of the new slide. Default: `false`.                                                                |

## ListView scrollbar

`scrollbarOptions` adds a focusable scrollbar to a `ListView` on TV. Setting it (even to an empty object) turns the scrollbar on. The scrollbar is hidden while the content fits without scrolling. See [ListView focusable scrollbar](/tv/scrolling#listview-focusable-scrollbar).

| Property                             | Type                          | Description                                                                                                                                                                                                                                                                       |
| :----------------------------------- | :---------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| scrollbarOptions.position            | string                        | Side of the list: `left` or `right`. Any other value is treated as `right`. Default: `right`.                                                                                                                                                                                     |
| scrollbarOptions.placement           | string                        | `inside`: the scrollbar sits inside the ListView's box. `outside`: the scrollbar sits beside the box (its background, border and clipping), so the content can use the full width; the ListView needs a bounded width and height. Unknown values use `inside`. Default: `inside`. |
| scrollbarOptions.gap                 | number                        | Space in logical pixels between the box and the scrollbar when `placement` is `outside`. Default: `0`.                                                                                                                                                                            |
| scrollbarOptions.color               | [Color](/widgets/types#color) | Thumb color when the scrollbar is not focused. Default: `0xFF666666`.                                                                                                                                                                                                             |
| scrollbarOptions.focusedColor        | [Color](/widgets/types#color) | Thumb color when the scrollbar is focused. Default: `0xFFFFFFFF`.                                                                                                                                                                                                                 |
| scrollbarOptions.width               | number                        | Scrollbar width in logical pixels when not focused. Default: `3`.                                                                                                                                                                                                                 |
| scrollbarOptions.focusedWidth        | number                        | Scrollbar width in logical pixels when focused. Default: `6`.                                                                                                                                                                                                                     |
| scrollbarOptions.radius              | number                        | Corner radius of the thumb in logical pixels. Default: `4`.                                                                                                                                                                                                                       |
| scrollbarOptions.thumbHeight         | number                        | Minimum thumb height in logical pixels. The thumb is otherwise sized to the visible share of the content. Default: `40`.                                                                                                                                                          |
| scrollbarOptions.focusHighlightColor | [Color](/widgets/types#color) | Color painted behind the scrollbar while it has focus. Use `transparent` to hide it. Default: the theme's focus color.                                                                                                                                                            |
| scrollbarOptions.autofocus           | boolean                       | Gives the scrollbar focus once its content first overflows. Default: `false`.                                                                                                                                                                                                     |

## Complete example

```yaml
Column:
  styles:
    gap: 24
    tvOptions:
      rememberRowPosition: true
  children:
    - Button:
        label: Back
        onTap: navigateBack
        styles:
          borderRadius: 22
          tvOptions:
            row: 0
            order: 0
            focusBorderRadius: 22
    - Row:
        styles:
          scrollable: true
          gap: 12
        item-template:
          data: ${movies}
          name: movie
          indexId: idx
          template:
            Column:
              id: movieCard
              onTap:
                navigateScreen:
                  name: MovieDetails
                  inputs:
                    movie: ${movie}
              styles:
                borderRadius: 8
                backgroundColor: "${movieCard.hasFocus ? '0xFF2A2A2A' : '0xFF1A1A1A'}"
                tvOptions:
                  row: 1
                  order: ${idx}
                  isRowEntryPoint: ${idx == 0}
                  lockHorizontalNavigation: true
                  fixedFocusScroll: true
                  fixedFocusOffset: 48
                  scrollAnimationCurve: easeOut
                  focusBorderColor: 0xFFFFFFFF
                  focusBorderWidth: 3
                  scale: 1.05
              children:
                - Image:
                    source: ${movie.poster}
                    styles:
                      width: 200
                      height: 300
```
