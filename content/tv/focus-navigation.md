# Focus navigation

On TV, the user moves focus with the D-pad and activates the focused widget with OK. This page explains how Ensemble decides which widget gets focus when the user presses a D-pad key, and the `tvOptions` keys that change that behavior. For the complete list of keys, see the [tvOptions reference](/tv/tv-options).

All of these keys go under `styles.tvOptions` and only take effect on TV. See [TV overview](/tv/overview) for how TV is detected.

## Which widgets can take focus

A widget is focusable on TV when its `tvOptions` has a `row` and the widget has something to activate:

- A layout widget (`Column`, `Row`, `Flex`, `FlexColumn`, `FlexRow`, `FittedColumn`, `FittedRow`, `Stack`) with an `onTap` or `onLongPress`.
- A widget that is interactive by itself, such as `Button` or an `Icon` with `onTap`. Today these also need a box style such as `backgroundColor` or `borderRadius`.
- A form input, such as `TextInput`, `PasswordInput`, `Dropdown`, `Date`, `Time`, `Checkbox`, `Switch`, `Radio`, `RadioGroup`, `Slider` or `TagInput`.

Put `tvOptions` on the widget that takes focus, not on a parent. A `Column` with `tvOptions` but no `onTap` does not pass focus to a `Switch` inside it.

```yaml
# The Switch itself carries tvOptions
Row:
  children:
    - Text:
        text: Autoplay next episode
    - Switch:
        value: ${ensemble.storage.autoplay}
        onChange:
          executeCode:
            body: ensemble.storage.autoplay = this.value
        styles:
          tvOptions:
            row: 3
            order: 0
```

## The row and order grid

Each focusable widget has a position on a grid:

| Key     | Type   | Description                                                                                                    |
| :------ | :----- | :------------------------------------------------------------------------------------------------------------- |
| `row`   | number | Vertical position. Up and down move between rows. Required: without a `row` the widget is not focusable on TV. |
| `order` | number | Position within the row. Left and right move between orders. Lower values are further left. Default: `0`.      |

Rows and orders don't have to be consecutive. Ensemble sorts the rows by their `row` value and the items in each row by `order`, so you can leave gaps (for example rows `0`, `10`, `20`) to make room for later additions. Decimal values are allowed. Give each focusable widget on a screen its own `row` and `order` pair.

The grid covers one screen. A dialog or a bottom sheet has its own grid, so focus doesn't move from a dialog to the screen behind it.

```
             order 0      order 1      order 2      order 3
           +------------+------------+------------+------------+
  row 0    | [Back]     |            |            | [Search]   |
           +------------+------------+------------+------------+
  row 1    | [Movie 1]* | [Movie 2]  | [Movie 3]  | [Movie 4]  |
           +------------+------------+------------+------------+
  row 2    | [Series 1] | [Series 2] |            |            |
           +------------+------------+------------+------------+

  * isRowEntryPoint: true
```

### Lists built from data

In an `item-template`, use the item index for `order` (a horizontal lane) or for `row` (a vertical list):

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
            inputs:
              movie: ${movie}
        styles:
          tvOptions:
            row: 1
            order: ${idx}
            isRowEntryPoint: ${idx == 0}
        children:
          - Image:
              source: ${movie.poster}
              styles:
                width: 200
                height: 300
```

When each item has more than one focusable widget, multiply the index so the orders don't overlap. With two focusables per item, use `order: ${idx * 2}` for the first and `order: ${idx * 2 + 1}` for the second.

For a grid of cards, compute the row and order from the index. With four columns:

```yaml
tvOptions:
  row: ${1 + Math.floor(idx / 4)}
  order: ${idx % 4}
```

## How each key moves focus

### Up and down

Up moves to the nearest row with a smaller `row` value, down to the nearest row with a larger one. In the target row, focus lands on:

1. The remembered position, if the target row uses [`rememberRowPosition`](#remember-the-position-in-a-row) and the user has been in that row before.
2. Otherwise the row's entry point: the widget with `isRowEntryPoint: true`.
3. Otherwise, in a row that uses `rememberRowPosition`, the first widget. In other rows, the widget with the same `order` as the current widget.
4. Otherwise the widget at the same position (first, second, third...) in the target row, or the last widget when the target row is shorter.

### Left and right

Left and right stay in the current row. Focus moves to the widget whose `order` is one less or one more. When there is no widget with that exact `order`, focus moves to the previous or next widget in the row.

### At the edge of the grid

When there is no widget in the pressed direction (up in the first row, down in the last row, left on the first widget of a row, right on the last widget), Ensemble checks in this order:

1. The widget's [`edges`](#edges) target for that direction, if one is set.
2. A built-in edge target, for example the [ListView scrollbar](/tv/scrolling#listview-focusable-scrollbar).
3. For left and right, `lockHorizontalNavigation: true` keeps focus where it is.
4. Otherwise the key press goes to the enclosing widgets. A [Carousel](/widgets/carousel#tv) can switch slides, an app that embeds Ensemble can move focus to its own controls (see [Embedding in a TV app](/tv/host-app)), and Flutter's built-in directional focus may move focus to the nearest focusable widget in that direction.

## Row entry point

`isRowEntryPoint: true` (default: `false`) marks the widget that gets focus when the user enters its row with up or down. Use it on the first item of a horizontal lane so that entering the lane always starts at its beginning. When several widgets in a row set it, the one with the lowest `order` wins.

```yaml
tvOptions:
  row: 2
  order: ${idx}
  isRowEntryPoint: ${idx == 0}
```

## Remember the position in a row

By default a row doesn't remember where the user was. Leave a lane and come back, and focus lands on the entry point (or the same column).

`rememberRowPosition: true` (default: `false`) makes a row remember the last focused `order` and return to it when the user comes back with up or down. If the remembered widget no longer exists, focus goes to the widget with the nearest `order`.

- **Inherited.** Set it once on a container and every focusable widget inside inherits it. A widget's own value overrides the inherited one.
- **Per screen.** Each screen has its own memory, which is cleared when the screen closes. Rows with the same number in different `focusGroup`s are remembered separately.
- **Updated on every focus change**, not only on D-pad moves, so it also stays correct after an edge jump or a carousel slide change.

Use it for horizontal content lanes, where the user scrolls along a lane, moves to another lane and expects to return to the same item. Leave it off for grids where up and down should keep the column, such as an on-screen keyboard.

```yaml
Column:
  styles:
    tvOptions:
      rememberRowPosition: true   # inherited by both lanes below
  children:
    - Row:
        styles:
          scrollable: true
        item-template:
          data: ${movies}
          name: movie
          indexId: idx
          template:
            MediaCard:
              inputs:
                item: ${movie}
                tvOptions:
                  row: 1
                  order: ${idx}
                  isRowEntryPoint: ${idx == 0}
    - Row:
        styles:
          scrollable: true
        item-template:
          data: ${series}
          name: show
          indexId: idx
          template:
            MediaCard:
              inputs:
                item: ${show}
                tvOptions:
                  row: 2
                  order: ${idx}
                  isRowEntryPoint: ${idx == 0}
```

To pass `tvOptions` into a custom widget, declare it as an input and set it on the focusable widget inside:

```yaml
MediaCard:
  inputs:
    - item
    - tvOptions
  body:
    Column:
      onTap:
        navigateScreen:
          name: Details
          inputs:
            item: ${item}
      styles:
        tvOptions: ${tvOptions}
      children:
        - Image:
            source: ${item.poster}
```

## Lock horizontal navigation

`lockHorizontalNavigation: true` (default: `false`) stops left and right at the ends of the row. Without it, pressing right on the last item can let Flutter's directional focus jump to a widget in another row. Use it on horizontal lanes where focus should stay in the lane.

## Delegate horizontal navigation

`delegateHorizontalNavigation: true` (default: `false`) makes the widget ignore left and right completely, so the key press goes to its parent. Use it on a focusable widget inside a Carousel slide, so that left and right switch slides instead of moving focus. See [Carousel](/widgets/carousel#tv).

| Key                            | Left/right at the end of the row | Left/right inside the row |
| :----------------------------- | :------------------------------- | :------------------------ |
| (neither)                      | Passed to the parent             | Moves focus               |
| `lockHorizontalNavigation`     | Kept on the widget               | Moves focus               |
| `delegateHorizontalNavigation` | Passed to the parent             | Passed to the parent      |

## Focus groups

`focusGroup` (string, no default) splits a screen into regions that navigate separately. A widget with a `focusGroup` only moves focus to widgets in the same group. Widgets without a `focusGroup` can reach every widget on the screen.

`focusGroup` is inherited: set it on a container and every focusable widget inside belongs to the group, unless it sets its own.

Use groups when two regions on one screen reuse the same row numbers, for example a side menu and a content area. To move from one group to the other, use [edges](#edges).

## Edges

`edges` sends focus to a specific place when the user presses a D-pad key at the edge of the grid. It has one entry per direction: `top`, `bottom`, `left` and `right`. Each entry accepts:

| Key                | Type   | Description                                                                                                |
| :----------------- | :----- | :--------------------------------------------------------------------------------------------------------- |
| `targetFocusGroup` | string | The focus group to move to. When omitted, every focusable widget on the screen is a candidate.             |
| `targetRow`        | number | The row to move to. When the exact row doesn't exist, the nearest row is used.                             |
| `targetOrder`      | number | The order to move to within the target row. When the exact order doesn't exist, the nearest order is used. |

An entry needs at least `targetRow` or `targetFocusGroup`; otherwise it is ignored. When you leave out `targetRow` or `targetOrder`, Ensemble picks the target from the direction:

| Direction | Row (no `targetRow`)                | Widget in the row (no `targetOrder`)                                           |
| :-------- | :---------------------------------- | :----------------------------------------------------------------------------- |
| `right`   | The row nearest to the current row  | The first widget                                                               |
| `left`    | The row nearest to the current row  | The last widget                                                                |
| `bottom`  | The first (top) row of the target   | The entry point, else the widget with the nearest order, else the first widget |
| `top`     | The last (bottom) row of the target | The entry point, else the widget with the nearest order, else the first widget |

`edges` is inherited per direction, like `focusGroup`. Set it on a container to apply it to every focusable widget inside.

```yaml
Row:
  children:
    # Side menu
    - Column:
        styles:
          tvOptions:
            focusGroup: menu
            edges:
              right:
                targetFocusGroup: content
        children:
          - Button:
              label: Home
              onTap:
                executeCode:
                  body: ensemble.storage.section = 'home'
              styles:
                borderRadius: 8
                tvOptions:
                  row: 0
          - Button:
              label: Settings
              onTap:
                executeCode:
                  body: ensemble.storage.section = 'settings'
              styles:
                borderRadius: 8
                tvOptions:
                  row: 1
    # Content area
    - Column:
        styles:
          tvOptions:
            focusGroup: content
            edges:
              left:
                targetFocusGroup: menu
                targetRow: 0
        children:
          - Button:
              label: Play
              onTap:
                navigateScreen:
                  name: Player
              styles:
                borderRadius: 8
                tvOptions:
                  row: 0
                  order: 0
          - Button:
              label: Add to list
              onTap:
                executeCode:
                  body: ensemble.storage.saved = true
              styles:
                borderRadius: 8
                tvOptions:
                  row: 0
                  order: 1
```

Pressing right on a menu button moves focus to the content area. Pressing left on **Play** moves focus back to **Home**.

## Initial focus

Set `autofocus: true` in a widget's `styles` (default: `false`) to give it focus when it first appears. On TV it applies to widgets that are focusable through `tvOptions`. Give one widget per screen `autofocus`, usually the first item the user expects to act on.

```yaml
Button:
  label: Start watching
  onTap:
    navigateScreen:
      name: Player
  styles:
    autofocus: true
    borderRadius: 8
    tvOptions:
      row: 0
      order: 0
```

## OK and held OK

OK (also Enter, numpad Enter and a game controller's A button) activates the focused widget. When the user holds OK, layout widgets with `onTap` or `onLongPress`, `Icon` with `onTap`, `Switch` and `Checkbox` activate once per press: repeats from the held key are ignored, so a held OK doesn't toggle a favorite several times. Held D-pad keys still repeat, so focus keeps moving while an arrow is held.

Set `allowSelectRepeat: true` in `tvOptions` (default: `false`) to let a widget activate repeatedly while OK is held, for example a volume or seek control. It applies to layout widgets with `onTap` or `onLongPress`, `Icon` with `onTap`, `Switch` and `Checkbox`.

```yaml
Icon:
  name: add
  onTap:
    executeCode:
      body: ensemble.storage.volume = Math.min(ensemble.storage.volume + 1, 100)
  styles:
    padding: 8
    tvOptions:
      row: 4
      order: 1
      allowSelectRepeat: true
```

## Back

Back (the Menu button on the Siri Remote) first reaches the focused widget and its parents as a key press. Ensemble's Back handlers act on it in this order:

1. An open [TV tooltip](/actions/dismiss-tooltip#how-tooltips-work-on-tv) closes and focus returns to the widget it belongs to, unless the tooltip sets `options.dismissOnBack: false`.
2. A [TabBar](/widgets/tabbar#tv) with `tabFocusOnBack: true` in its styles moves focus from the tab content back to the selected tab.

If no handler uses the press, the normal Back runs and the current screen closes, the same as [navigateBack](/actions/navigate-back).

## React to focus with `hasFocus`

Every widget with an `id` exposes a `hasFocus` getter. On TV it is `true` while the widget has focus, and bindings that use it update when focus changes. Use it to change any style, text or child when a widget is focused:

```yaml
Column:
  id: card
  onTap:
    navigateScreen:
      name: Details
  styles:
    padding: "${card.hasFocus ? 16 : 12}"
    backgroundColor: "${card.hasFocus ? '0xFF2A2A2A' : '0xFF1A1A1A'}"
    borderRadius: 8
    tvOptions:
      row: 1
      order: 0
  children:
    - Text:
        text: "${card.hasFocus ? 'Press OK to open' : 'Featured'}"
        styles:
          textStyle:
            color: "${card.hasFocus ? '0xFFFFFFFF' : '0xFF888888'}"
```

`hasFocus` is updated for the focusable widgets described in [Which widgets can take focus](#which-widgets-can-take-focus), except form inputs. Off TV it stays `false`. See [Focus styling](/tv/focus-styling) for the focus border and the `scale`, `elevation` and `opacity` effects.
