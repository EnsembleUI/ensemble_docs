# ListView

The ListView Widget enables the rendering of lists with dynamic and scrollable content, facilitating efficient display and navigation of large datasets within your application.

[Test in Kitchen Sink](https://studio.ensembleui.com/app/e24402cb-75e2-404c-866c-29e6c3dd7992/screen/w0Wmu9ZMP4csk7IELSx3)

## Properties

| Property            | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                        |
| :------------------ | :------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| item-template       | object  | [See properties](#item-template)                                                                                                                                                                                                                                                                                                                                                                                                   |
| children            | array   | List of widgets                                                                                                                                                                                                                                                                                                                                                                                                                    |
| onItemTap           | action  | Dispatch when an ListView item is selected/tapped.The event dispatches only when you tap on the item. The index of the item can be retrieved using 'selectedItemIndex'. You can access as this.selectedItemIndex. Tapping the item that is already selected does not dispatch the action again. See example linked above                                                                                                           |
| onItemTapHaptic     | enum    | The type of haptic to perform when item is pressed. It should be one of heavyImpact, mediumImpact, lightImpact, selectionClick, and vibrate                                                                                                                                                                                                                                                                                        |
| selectedItemIndex   | integer | Selecting a ListView item gives the index of selected item                                                                                                                                                                                                                                                                                                                                                                         |
| pullToRefresh       | object  | Enables pull to refresh. Set `onPullToRefresh` to the action to run when the user pulls the list down. Optional keys: `indicatorType` (`material` or `cupertino`, default `material`), `indicatorMinDuration` (the minimum time in milliseconds the indicator stays visible, minimum 0) and `indicatorPadding` (CSS-style padding). The top-level `onPullToRefresh` and `pullToRefreshOptions` keys still work but are deprecated. |
| nestedScroll        | boolean | Enable ScrollView synchronization with ListView if enabled. Default: `false`.                                                                                                                                                                                                                                                                                                                                                      |
| shrinkWrap          | boolean | ListView will be scrollable even inside ScrollView but with it's own scrollController if enabled. Default: `false` (`true` when the ListView is inside a page footer).                                                                                                                                                                                                                                                             |
| direction           | enum    | The scroll direction of the list: `vertical` or `horizontal`. Default: `vertical`.                                                                                                                                                                                                                                                                                                                                                 |
| cacheExtent         | number  | The distance in logical pixels before and after the visible area in which items are built ahead of time. A larger value makes fast scrolling smoother and uses more memory. If omitted, Flutter's default of 250 pixels is used.                                                                                                                                                                                                   |
| initialScrollOffset | number  | The scroll position, in logical pixels, that the list starts at. If omitted, the list starts at `0` (the top).                                                                                                                                                                                                                                                                                                                     |
| initialScrollIndex  | integer | The index of the item to scroll to after the list first renders. The list animates to the item using the same estimate as `scrollToIndex()` (see [Methods](#methods)). If omitted, the list does not scroll.                                                                                                                                                                                                                       |
| styles              | object  | [See properties](#styles)                                                                                                                                                                                                                                                                                                                                                                                                          |

### item-template

| Property | Type   | Description                                                                       |
| :------- | :----- | :-------------------------------------------------------------------------------- |
| data     | string | Bind to an array of data from an API response or a variable                       |
| name     | string | Set the name to reference as you iterate through the array of data                |
| template |        | The widget to render for each item                                                |
| indexId  | string | Set the name to reference the current item's index (starting at 0) as you iterate |

### styles

| Property                     | Type              | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| :--------------------------- | :---------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| expanded                     | boolean           | If the parent is a Row or Column, this flag will stretch this widget in the appropriate direction. (e.g stretch horizontally for parent of type Row)                                                                                                                                                                                                                                                                                                             |
| minHeight                    | integer           | The minimum height of the list in logical pixels. Only applies when `shrinkWrap` is `true`. When `maxHeight` is also set, the list sizes itself to its content, no smaller than `minHeight` and no larger than `maxHeight`. Minimum: 0. A value above `maxHeight` is reduced to `maxHeight`.                                                                                                                                                                     |
| maxHeight                    | integer           | The maximum height of the list in logical pixels. Only applies when `shrinkWrap` is `true`.                                                                                                                                                                                                                                                                                                                                                                      |
| showSeparator                | boolean           | Show a separator between the items. Default: `false`.                                                                                                                                                                                                                                                                                                                                                                                                            |
| separatorColor               | integer or string | Set the color for the separator between items, starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`                                                                                                                                                                                                                                  |
| separatorWidth               | integer           | The thickness of the separator between items                                                                                                                                                                                                                                                                                                                                                                                                                     |
| separatorPadding             | string or integer | Padding with CSS-style value e.g. padding: 5 20 5 Default 0 0 0                                                                                                                                                                                                                                                                                                                                                                                                  |
| borderRadius                 | string or integer | The border radius of the widget.This can be specified using CSS-like notation with 1 to 4 integers. Minimum value: 0.                                                                                                                                                                                                                                                                                                                                            |
| borderColor                  | integer or string | Sets the border color, starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`                                                                                                                                                                                                                                                          |
| borderWidth                  | integer           | Thickness of the border. Minimum value should be 0.                                                                                                                                                                                                                                                                                                                                                                                                              |
| shadowColor                  | integer or string | Sets the box shadow color starting with '0xFF' for full opacity. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`                                                                                                                                                                                                                                                       |
| shadowOffset                 | array             | The values in array define the horizontal and vertical offset of the shadow. Example: if the shadowOffset is set to [2, 4], the shadow will be offset by 2 pixels horizontally and 4 pixels vertically from its original position.                                                                                                                                                                                                                               |
| shadowRadius                 | string or integer | The border radius of the widget.This can be specified using CSS-like notation with 1 to 4 integers. Minimum value: 0.                                                                                                                                                                                                                                                                                                                                            |
| shadowStyle                  | string            | The blur style to apply on the shadow `normal`, `solid`, `outer`, `inner`                                                                                                                                                                                                                                                                                                                                                                                        |
| stackPositionTop             | integer           | The distance of the child's top edge from the top of the stack. This is applicable only for Stack's children.                                                                                                                                                                                                                                                                                                                                                    |
| stackPositionBottom          | integer           | The distance that the child's bottom edge from the bottom of the stack. This is applicable only for Stack's children.                                                                                                                                                                                                                                                                                                                                            |
| stackPositionLeft            | integer           | The distance that the child's left edge from the left of the stack. This is applicable only for Stack's children.                                                                                                                                                                                                                                                                                                                                                |
| stackPositionRight           | integer           | The distance that the child's right edge from the right of the stack. This is applicable only for Stack's children.                                                                                                                                                                                                                                                                                                                                              |
| captureWebPointer            | boolean           | Applicable for Web only. When overlaying widgets on top of certain HTML container (e.g. Maps), the mouse click is captured by the HTML container, causing issue interacting with the widget. Use this to capture and maintain the mouse pointer on your widget.                                                                                                                                                                                                  |
| margin                       | string or integer | Margin with CSS-style notation                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| padding                      | string or integer | Padding with CSS-style value                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| width                        | integer           | The width property determines the horizontal size of an element, allowing control over its width dimension within the layout.                                                                                                                                                                                                                                                                                                                                    |
| height                       | integer           | The height property determines the vertical size of an element, allowing control over its height dimension within the layout.                                                                                                                                                                                                                                                                                                                                    |
| backgroundImage              | object            | Background image of the box. [see properties](#stylesbackgroundImage)                                                                                                                                                                                                                                                                                                                                                                                            |
| backgroundGradient           | object            | Background gradient of the box [see properties ](#stylesbackgroundGradient)                                                                                                                                                                                                                                                                                                                                                                                      |
| backgroundColor              | integer or string | Background color of the box. which can be represented in different formats. It can be specified as a number, a predefined color name, or a hexadecimal value starting with '0x'. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`                                                                                                                                       |
| expanded                     | boolean           | If the parent is a Row or Column, this flag will stretch this widget in the appropriate direction. (e.g. stretch horizontally for parent of type Row)                                                                                                                                                                                                                                                                                                            |
| visibilityTransitionDuration | number            | Specify the duration in seconds when a widget animates between visible and not visible state. Note that setting this value will cause the widget to still occupy the UI space even when it is not visible.                                                                                                                                                                                                                                                       |
| elevation                    | integer           | The z-coordinate at which to place this material relative to its parent. A non-zero value will show a shadow, with its size relative to the elevation value. Minimum value: 0, Maximum value: 24                                                                                                                                                                                                                                                                 |
| elevationShadowColor         | integer or string | The shadow color for the elevation, which can be represented in different formats. It can be specified as a number, a predefined color name, or a hexadecimal value starting with '0x'. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`                                                                                                                                |
| elevationBorderRadius        | string or integer | The border radius of the widget.This can be specified using CSS-like notation with 1 to 4 integers. Minimum value: 0.                                                                                                                                                                                                                                                                                                                                            |
| alignment                    | string            | The alignment of the widget relative to its parent. `topLeft`, `topCenter`, `topRight`, `centerLeft`, `center`, `centerRight`, `bottomLeft`, `bottomCenter`, `bottomRight`                                                                                                                                                                                                                                                                                       |
| visible                      | boolean           | Toggle a widget visibility on/off. Note that an invisible widget will not occupy UI space, unless the visibilityTransitionDuration is specified.                                                                                                                                                                                                                                                                                                                 |
| opacity                      | double            | Adjusts the opacity of the widget. Values range from 0 (fully transparent) to 1 (opaque). Default is `1`.                                                                                                                                                                                                                                                                                                                                                        |
| fontSize                     | integer           | Sets the size of the text.                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| fontFamily                   | string or object  | Set the font family applicable for all widgets inside this container, see the list of all available font families [here](https://github.com/material-foundation/flutter-packages/blob/main/packages/google_fonts/generator/families_supported). You can specify the fontFamily name directly or specify a different fontFamily for each language, see [Here](../translations.mdx#optionally-configure-different-fontfamily-for-each-language-your-app-supports). |
| gap                          | integer           | The gap between the children in the main direction                                                                                                                                                                                                                                                                                                                                                                                                               |
| tvOptions                    | object            | TV focus and scroll options. Set `scrollbarOptions` here to add a focusable scrollbar on TV. See [tvOptions](/tv/tv-options) and [TV](#tv).                                                                                                                                                                                                                                                                                                                      |

## Methods

Call these methods from JavaScript using the ListView's `id`. They have no effect until the list has rendered.

| Method                 | Arguments         | Description                                                                                                                                                                                                                                                                                                                                                                 |
| :--------------------- | :---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| scrollToIndex(index)   | `index` (integer) | Scrolls to the item at `index` with a 300 ms animation. Values below 0 scroll to the first item; values past the end scroll to the last item. The position is estimated from the average item height, so it is exact only when all items have the same height. Only counts items built from `item-template`: on a list that uses only `children`, this method does nothing. |
| scrollToOffset(offset) | `offset` (number) | Scrolls to the given position in logical pixels with a 300 ms animation.                                                                                                                                                                                                                                                                                                    |
| scrollToTop()          |                   | Scrolls to the start of the list (offset `0`) with a 300 ms animation.                                                                                                                                                                                                                                                                                                      |
| scrollToBottom()       |                   | Scrolls to the end of the list with a 300 ms animation.                                                                                                                                                                                                                                                                                                                     |

Example:

```yaml
Column:
  styles:
    expanded: true
  children:
    - Row:
        children:
          - Button:
              label: Top
              onTap:
                executeCode:
                  body: myList.scrollToTop();
          - Button:
              label: Item 5
              onTap:
                executeCode:
                  body: myList.scrollToIndex(5);
          - Button:
              label: Bottom
              onTap:
                executeCode:
                  body: myList.scrollToBottom();
    - ListView:
        id: myList
        initialScrollIndex: 3
        cacheExtent: 500
        item-template:
          data: ${getProducts.body.items}
          name: product
          template:
            Text:
              text: ${product.name}
        styles:
          expanded: true
```

A horizontal list that sizes itself to its content:

```yaml
ListView:
  direction: horizontal
  shrinkWrap: true
  item-template:
    data: ${categories}
    name: category
    template:
      Text:
        text: ${category.title}
        styles:
          padding: 8 16
  styles:
    height: 48
```

## TV

On Android TV and Apple TV (when `device.isTV` is `true`), the user moves between items with the remote's D-pad. Items become focusable through their own `tvOptions`, usually set on the widget in `item-template` (or on each child): give each item a `row` and `order`. OK runs the focused item's `onTap`. When the focused item is off screen, the list scrolls to it (see [Scrolling on TV](/tv/scrolling)).

For content without focusable items, or to let the user scroll a long list quickly, add a focusable scrollbar with `styles.tvOptions.scrollbarOptions` (see [Focusable scrollbar](#focusable-scrollbar) below).

```yaml
ListView:
  styles:
    expanded: true
    tvOptions:
      scrollbarOptions:
        position: right
  item-template:
    data: ${episodes}
    name: episode
    indexId: idx
    template:
      Row:
        onTap:
          navigateScreen:
            name: Player
            inputs:
              episode: ${episode}
        styles:
          padding: 16
          gap: 16
          tvOptions:
            row: ${idx}
            order: 0
            isRowEntryPoint: true
        children:
          - Text:
              text: ${episode.title}
```

Layout widgets such as `Row` and `Column` only take focus when they also have `onTap` or `onLongPress`.

### Focusable scrollbar

Set `styles.tvOptions.scrollbarOptions` to add a scrollbar that the user can focus with the D-pad. It is useful for long text or items that are not focusable. The scrollbar is TV only and is hidden while the content fits without scrolling. When the user presses right at the right edge of the content (or left, for a scrollbar on the left), focus moves to the scrollbar. Up and down then scroll the list by 20% of its visible height. The scrollbar also uses the list's `tvOptions.verticalScrollPadding`, `scrollAnimationDuration` and `scrollAnimationCurve`.

| Property            | Type                          | Description                                                                                                                                                                                                                                                                  |
| :------------------ | :---------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| position            | string                        | `left` or `right`. Default: `right`. Any other value is treated as `right`.                                                                                                                                                                                                  |
| color               | [Color](/widgets/types#color) | The scrollbar color when it is not focused. Default: `0xFF666666`.                                                                                                                                                                                                           |
| focusedColor        | [Color](/widgets/types#color) | The scrollbar color when it is focused. Default: `0xFFFFFFFF`.                                                                                                                                                                                                               |
| width               | number                        | The scrollbar width in logical pixels when it is not focused. Default: `3`.                                                                                                                                                                                                  |
| focusedWidth        | number                        | The scrollbar width in logical pixels when it is focused. Default: `6`.                                                                                                                                                                                                      |
| radius              | number                        | The corner radius of the scrollbar. Default: `4`.                                                                                                                                                                                                                            |
| thumbHeight         | number                        | The minimum height of the scrollbar thumb in logical pixels. The thumb grows with the ratio of visible to total content. Default: `40`.                                                                                                                                      |
| autofocus           | boolean                       | Focus the scrollbar when the screen loads. The scrollbar claims focus only when it is the fallback focus target (see below); otherwise it is a plain autofocus request that any other focused widget wins over. Default: `false`.                                            |
| focusHighlightColor | [Color](/widgets/types#color) | The overlay painted behind the scrollbar while it is focused. Default: the theme's focus color. Use `transparent` to hide it.                                                                                                                                                |
| placement           | string                        | `inside` places the scrollbar inside the ListView's box, beside the content. `outside` places it next to the box (outside its background, border and clip), so the content can use the full width of the box. `outside` needs a bounded width and height. Default: `inside`. |
| gap                 | number                        | The space in logical pixels between the box and the scrollbar when `placement` is `outside`. Default: `0`.                                                                                                                                                                   |

**Fallback focus.** If the ListView itself has `tvOptions.row` set and none of its items are focusable, the scrollbar takes the list's `row` and `order` in the focus grid. The user can then reach the list with the D-pad and scroll it, for example to read long terms and conditions.

```yaml
ListView:
  children:
    - Text:
        text: ${termsText}
  styles:
    expanded: true
    tvOptions:
      row: 2
      order: 0
      scrollbarOptions:
        position: right
        placement: outside
        gap: 8
        focusedColor: 0xFFFFFFFF
```

See [Scrolling on TV](/tv/scrolling) for more on scroll tuning and the scrollbar.

All widgets that take focus also accept the common `tvOptions` keys (`row`, `order`, `isRowEntryPoint`, focus border, `scale`, ...). See the [tvOptions reference](/tv/tv-options).
