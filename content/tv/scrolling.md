# Scrolling on TV

On TV the user can't drag a list. Instead, lists and pages scroll to follow focus: when the D-pad moves focus to a widget that is partly or fully off screen, Ensemble scrolls its scrollable ancestors until the widget is visible. You control how with keys in the focused widget's `styles.tvOptions`. For widgets that can't take focus, such as long text, a ListView can show a [focusable scrollbar](#listview-focusable-scrollbar).

Focus scrolling only happens on TV and only for widgets that are focusable through `tvOptions` (see [Focus navigation](/tv/focus-navigation#which-widgets-can-take-focus)).

## Scroll modes

`scrollMode` selects how Ensemble scrolls to the focused widget. Set it on each focusable widget, for example in the item template of a list.

| Value         | Behavior                                                                                                                                                                                                                                                                                                          |
| :------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `legacy`      | Default. Ensemble's own scrolling. Vertically, the nearest vertical scrollable moves the widget into view and leaves `verticalScrollPadding` of space to the edge. Horizontally, a widget near the edge is scrolled to the center of the list, or pinned at `fixedFocusOffset` when `fixedFocusScroll` is `true`. |
| `keepVisible` | Every scrollable ancestor (vertical and horizontal) moves by the smallest amount that makes the widget fully visible, and only when it is not already visible. Works correctly with pinned headers, content padding and nested scrollables.                                                                       |

`legacy` stays the default so that existing layouts don't change. For new TV layouts, `keepVisible` usually gives calmer, more predictable scrolling.

In `keepVisible` mode, `fixedFocusScroll`, `fixedFocusOffset`, `verticalScrollPadding` and `horizontalScrollPadding` are ignored. `scrollAnimationDuration`, `scrollAnimationCurve` and `resetScrollOnFocus` apply in both modes. The value is not case-sensitive, and an unknown value uses `legacy`.

```yaml
Row:
  styles:
    scrollable: true
    gap: 12
  item-template:
    data: ${movies}
    name: movie
    indexId: idx
    template:
      Column:
        onTap:
          navigateScreen:
            name: MovieDetails
        styles:
          tvOptions:
            row: 2
            order: ${idx}
            isRowEntryPoint: ${idx == 0}
            scrollMode: keepVisible
        children:
          - Image:
              source: ${movie.poster}
              styles:
                width: 200
                height: 300
```

`Button` and other widgets with their own focusable control only scroll vertically in `legacy` mode. Use `keepVisible` on them if they sit in a horizontal list.

## Legacy mode keys

### Vertical padding

`verticalScrollPadding` (number, default: `50`) is the space, in logical pixels, that Ensemble leaves between the focused widget and the top or bottom edge of the vertical scrollable after scrolling to it. The list only scrolls when the widget is outside the visible area. Use a larger value when a fixed header or navigation bar covers the top of the list.

### Horizontal lists

By default, when the focused widget in a horizontal list is closer than `horizontalScrollPadding` (number, default: `16`) to the left or right edge, the list scrolls to center it.

Set `fixedFocusScroll: true` (default: `false`) for a "lane" layout: the focused item stays at `fixedFocusOffset` (number, default: `48`) logical pixels from the left edge while the content scrolls underneath. Near the start and end of the list, where the content can't scroll further, focus moves across the visible items instead.

```yaml
Row:
  styles:
    scrollable: true
    gap: 8
  item-template:
    data: ${channels}
    name: channel
    indexId: idx
    template:
      Column:
        onTap:
          navigateScreen:
            name: Channel
            inputs:
              channel: ${channel}
        styles:
          tvOptions:
            row: 3
            order: ${idx}
            isRowEntryPoint: ${idx == 0}
            lockHorizontalNavigation: true
            fixedFocusScroll: true
            fixedFocusOffset: 48
        children:
          - Text:
              text: ${channel.name}
```

Page-snapping horizontal scrollables, such as a single-view Carousel, move by whole pages and are not scrolled by these keys. When a focused widget sits in such a pager, Ensemble first moves the pager to its page and then scrolls the enclosing horizontal list, if any.

If an app that embeds Ensemble handles horizontal scrolling itself, Ensemble skips horizontal focus scrolling (see [Embedding in a TV app](/tv/host-app)).

## Animation

| Property                | Type    | Description                                                                                                                                                  |
| :---------------------- | :------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| scrollAnimationDuration | integer | Duration of the scroll animation in milliseconds. Default: `200`.                                                                                            |
| scrollAnimationCurve    | string  | Animation curve. Default: `easeOut` for horizontal scrolling, `easeInOut` for vertical scrolling and for `keepVisible` mode. Unknown values use the default. |

`scrollAnimationCurve` accepts these values (not case-sensitive):

| Value           | Motion                                  |
| :-------------- | :-------------------------------------- |
| `linear`        | Constant speed.                         |
| `ease`          | Quick start, slow end.                  |
| `easeIn`        | Slow start, fast end.                   |
| `easeOut`       | Fast start, slow end.                   |
| `easeInOut`     | Slow start and end.                     |
| `decelerate`    | Starts fast and slows down steadily.    |
| `fastOutSlowIn` | The standard Material motion curve.     |
| `bounceOut`     | Bounces at the end.                     |
| `elasticOut`    | Overshoots and springs back at the end. |

In `legacy` mode, scrolls smaller than 2 logical pixels are skipped to avoid jitter.

## Reset the page scroll

`resetScrollOnFocus: true` (default: `false`) scrolls the screen's main vertical scrollable back to the top when this widget gains focus. It applies to layout widgets with `onTap` or `onLongPress`. Ensemble remembers which vertical scrollable the user last scrolled with focus on the current screen and resets that one (the outermost vertical scrollable around the focused widget).

Use it on the widgets at the top of a long page, such as a top navigation row, so that pressing up to reach them also shows the top of the page again.

```yaml
Row:
  onTap:
    navigateScreen:
      name: Home
  styles:
    padding: 12
    tvOptions:
      row: 0
      order: 0
      resetScrollOnFocus: true
  children:
    - Text:
        text: Home
```

## ListView focusable scrollbar

A ListView can show a scrollbar that the user focuses with the D-pad and then scrolls with up and down. It is useful for content without focusable widgets, such as long terms and conditions, or for scrolling a long list quickly.

Turn it on with `styles.tvOptions.scrollbarOptions` on the `ListView`. An empty object (`scrollbarOptions: {}`) uses the defaults. The scrollbar is TV only and hidden while the content fits without scrolling.

### Moving in and out

- **Entering**: when the user presses right on the rightmost focusable item of a row inside the list, focus moves to the scrollbar. For a scrollbar with `position: left`, press left on the leftmost item. In a list with several columns, the user moves through every column first.
- **Scrolling**: while the scrollbar has focus, up and down scroll the list by 20% of its visible height per press.
- **Leaving**: left (or right, for a left scrollbar) returns focus to the list content.

An item's own `edges` target for that direction takes precedence over the scrollbar.

### Fallback focus

If the ListView itself has `tvOptions.row` and none of its items are focusable, the scrollbar takes the ListView's place on the focus grid, using the ListView's `row`, `order`, `isRowEntryPoint` and `focusGroup`. The user reaches it with the D-pad like any other widget. While it has focus:

- Up and down scroll the list. At the top or bottom of the list, they move focus to the previous or next row of the screen.
- Left and right do nothing.

```yaml
ListView:
  styles:
    expanded: true
    tvOptions:
      row: 2
      scrollbarOptions:
        position: right
        color: 0xFF666666
        focusedColor: 0xFFFFFFFF
        width: 3
        focusedWidth: 6
  item-template:
    data: ${terms.paragraphs}
    name: paragraph
    template:
      Text:
        text: ${paragraph}
```

### Scrollbar outside the box

With `placement: outside`, the scrollbar sits next to the ListView's background, border and rounded corners instead of inside them, so the items can use the full width of the box. The ListView then needs a bounded width and height. The scrollbar keeps a slot as wide as the larger of `width` and `focusedWidth`, so the box doesn't change size when the scrollbar gains focus.

```yaml
ListView:
  styles:
    height: 600
    backgroundColor: 0xFF232323
    borderRadius: 9
    tvOptions:
      scrollbarOptions:
        placement: outside
        gap: 4
        focusHighlightColor: transparent
  item-template:
    data: ${settings}
    name: setting
    indexId: idx
    template:
      Column:
        onTap:
          navigateScreen:
            name: SettingDetail
        styles:
          padding: 16
          tvOptions:
            row: ${idx}
            order: 0
        children:
          - Text:
              text: ${setting.title}
```

### Scrollbar options

| Property            | Type                          | Description                                                                                                                                                       |
| :------------------ | :---------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| position            | string                        | `left` or `right`. Any other value is treated as `right`. Default: `right`.                                                                                       |
| placement           | string                        | `inside` or `outside` the ListView's box. Unknown values use `inside`. Default: `inside`.                                                                         |
| gap                 | number                        | Space between the box and the scrollbar when `placement` is `outside`, in logical pixels. Default: `0`.                                                           |
| color               | [Color](/widgets/types#color) | Thumb color when not focused. Default: `0xFF666666`.                                                                                                              |
| focusedColor        | [Color](/widgets/types#color) | Thumb color when focused. Default: `0xFFFFFFFF`.                                                                                                                  |
| width               | number                        | Width when not focused, in logical pixels. Default: `3`.                                                                                                          |
| focusedWidth        | number                        | Width when focused, in logical pixels. Default: `6`.                                                                                                              |
| radius              | number                        | Corner radius of the thumb, in logical pixels. Default: `4`.                                                                                                      |
| thumbHeight         | number                        | Minimum thumb height, in logical pixels. The thumb is otherwise as tall as the visible share of the content. Default: `40`.                                       |
| focusHighlightColor | [Color](/widgets/types#color) | Color painted behind the scrollbar while it has focus. `transparent` hides it. Default: the theme's focus color.                                                  |
| autofocus           | boolean                       | Gives the scrollbar focus once the content first overflows. If the content never overflows, the scrollbar never appears and doesn't take focus. Default: `false`. |

When the scrollbar gains focus, Ensemble scrolls it into view using the ListView's own `verticalScrollPadding`, `scrollAnimationDuration` and `scrollAnimationCurve`.

## Apple TV

Scrolling on Apple TV works like on Android TV, with two differences handled for you:

- **Lists clamp instead of bounce.** Apple TV reports itself as iOS, which normally gives lists bouncing physics. Ensemble uses clamping physics on Apple TV, as on Android TV, so a focus scroll never overshoots the end of a list and springs back.
- **The system focus engine doesn't scroll lists.** On tvOS, the system can scroll lists on its own while Ensemble scrolls the same list to follow focus, which shows as a jerk. Ensemble turns this off so only its own focus scrolling moves the list. When VoiceOver is on, the system scrolling stays enabled because VoiceOver needs it.

See [Apple TV](/tv/apple-tv) for the rest of the tvOS setup.
