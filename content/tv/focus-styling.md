# Focus styling

On TV the user must always see which widget has focus. Ensemble gives you three tools for this:

- **Focus indicator**: a border that Ensemble draws around the focused widget. You set its color, width and corner radius per widget in `tvOptions`, for the whole app in the theme, or from a host app.
- **Focused-state effects**: `scale`, `elevation` and `opacity` in `tvOptions`, which change the widget itself while it has focus.
- **`hasFocus` bindings**: any style, text or child can depend on `${myWidget.hasFocus}`.

All three only apply on TV. See [tvOptions reference](/tv/tv-options) for every key.

## Focus indicator

The focus indicator is drawn around every widget that is focusable through `tvOptions` (layout widgets with `onTap` or `onLongPress`, `Button` and `Icon` with `onTap` that have a box style, and similar). Form inputs keep their own focus appearance and don't get this border.

| Property          | Type                          | Description                                     |
| :---------------- | :---------------------------- | :---------------------------------------------- |
| focusBorderColor  | [Color](/widgets/types#color) | Color of the border while the widget has focus. |
| focusBorderWidth  | number                        | Width of the border, in logical pixels.         |
| focusBorderRadius | number                        | Corner radius of the border, in logical pixels. |

```yaml
Button:
  label: Watch now
  onTap:
    navigateScreen:
      name: Player
  styles:
    borderRadius: 24
    tvOptions:
      row: 1
      order: 0
      focusBorderColor: 0xFFFFFFFF
      focusBorderWidth: 3
      focusBorderRadius: 24
```

### Where the values come from

For each of the three values, Ensemble uses the first source that defines it:

| Priority | Source                                                                    | Color                   | Width              | Radius              |
| :------- | :------------------------------------------------------------------------ | :---------------------- | :----------------- | :------------------ |
| 1        | The widget's `styles.tvOptions`                                           | `focusBorderColor`      | `focusBorderWidth` | `focusBorderRadius` |
| 2        | The theme's `Tokens.TV` (see [Theme tokens](#theme-tokens))               | `focusBorderColor`      | `focusBorderWidth` | `focusBorderRadius` |
| 3        | The host app's focus provider (see [Embedding in a TV app](/tv/host-app)) | provider color          | provider width     | provider radius     |
| 4        | The widget's own border styles                                            | `borderColor`           | `borderWidth`      | `borderRadius`      |
| 5        | Default                                                                   | The app's primary color | `3`                | `8`                 |

The animation that fades the border in and out uses the theme's `focusAnimationDuration`, then the host app's value, then `150` milliseconds. The same duration drives the `scale`, `elevation` and `opacity` effects.

A screen opened with `asExternal` (pushed on the host app's own navigator) has no access to the host app's focus provider, so step 3 is skipped there. Use theme tokens to style focus on such screens.

### Tips

- Match `focusBorderRadius` to the widget's shape. For a 44 x 44 circular button use `22`; for a pill use half its height.
- The border reserves its width around the widget even when the widget is not focused (it is drawn in a transparent color), so the widget does not shift when it gains focus. Account for `focusBorderWidth` on each side when you size tightly packed items.
- Make the widget and its content the same size. If a 48 x 48 `Column` holds a 40 x 40 image, a visible gap appears between the border and the image.
- Pick a focus color with strong contrast against your background. On a dark TV interface, white or a bright accent color works well.

## Theme tokens

Set the focus indicator for the whole app under a theme's `Tokens`, in a `TV` group. These values have no effect on phones, tablets or the web. See [Theme](/theme-and-styling/theme) for the theme file structure.

| Property               | Type                          | Description                                                                                                      |
| :--------------------- | :---------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| focusBorderColor       | [Color](/widgets/types#color) | Focus border color for all widgets that don't set their own. No default (falls through to the next source).      |
| focusBorderWidth       | number                        | Focus border width in logical pixels. No default (falls through to the next source).                             |
| focusBorderRadius      | number                        | Focus border corner radius in logical pixels. No default (falls through to the next source).                     |
| focusAnimationDuration | integer                       | Duration of the focus animation in milliseconds. Default: `150` when neither the theme nor the host app sets it. |

```yaml
Common:
  Tokens:
    TV:
      focusBorderColor: 0xFF00AAFF
      focusBorderWidth: 3
      focusBorderRadius: 8
      focusAnimationDuration: 150
```

## Focused-state effects

These `tvOptions` keys change the widget itself while it has focus. They animate with the focus animation duration and return to normal when focus leaves.

| Property  | Type    | Description                                                                                                                       |
| :-------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------- |
| scale     | number  | Scale factor while focused, for example `1.05` for 5% larger. Minimum: 0, Maximum: 3. TV interfaces usually use `1.025` to `1.2`. |
| elevation | integer | Shadow depth while focused. Minimum: 0, Maximum: 24.                                                                              |
| opacity   | number  | Opacity while focused, from `0.0` to `1.0`. When not focused, the widget uses its own `opacity` style, or `1.0`.                  |

A value outside the range is ignored. None of these keys has a default; when a key is not set, that effect is not applied.

```yaml
Column:
  onTap:
    navigateScreen:
      name: Details
  styles:
    opacity: 0.7
    borderRadius: 12
    tvOptions:
      row: 2
      order: ${idx}
      scale: 1.08
      elevation: 8
      opacity: 1.0
      focusBorderRadius: 12
  children:
    - Image:
        source: ${item.poster}
        styles:
          width: 180
          height: 270
```

Unfocused cards are dimmed to 70% opacity. The focused card is fully opaque, 8% larger and raised with a shadow, and shows the focus border.

## Styling with `hasFocus`

For anything other than scale, elevation and opacity, bind the style to the widget's `hasFocus` getter. Give the focusable widget an `id`, then use `${id.hasFocus}` in its own styles or in any widget inside it. The binding updates whenever focus moves.

`tvOptions` does not accept `backgroundColor`, `backgroundGradient`, `borderColor`, `borderWidth`, `borderRadius`, `boxShadow`, `padding` or `margin`. Use `hasFocus` bindings for these.

```yaml
Column:
  id: watchCard
  onTap:
    navigateScreen:
      name: Player
  styles:
    padding: "${watchCard.hasFocus ? 16 : 12}"
    borderRadius: 8
    backgroundColor: "${watchCard.hasFocus ? '0xFF1E88E5' : '0xFF263238'}"
    tvOptions:
      row: 1
      order: 0
      focusBorderColor: 0xFFFFFFFF
      focusBorderRadius: 8
      scale: 1.05
  children:
    - Text:
        text: "${watchCard.hasFocus ? 'WATCH NOW' : 'Watch now'}"
        styles:
          textStyle:
            color: white
            fontWeight: "${watchCard.hasFocus ? 'bold' : 'normal'}"
```

When this card gains focus, it grows 5%, its background turns blue, its padding grows, its label turns bold and upper case, and a white focus border appears around it.

| Approach                 | Use for                                                                                     |
| :----------------------- | :------------------------------------------------------------------------------------------ |
| `tvOptions` focus border | The focus indicator around the widget.                                                      |
| `tvOptions` effects      | `scale`, `elevation`, `opacity`.                                                            |
| `hasFocus` bindings      | Background, border, padding, margin, text styles, icons, visibility and any other property. |

Off TV, `hasFocus` stays `false`, so the unfocused value of each binding is used on phones, tablets and the web.

## Bracket module

The optional `Bracket` widget (from the `ensemble_bracket` module) draws tournament brackets and supports D-pad navigation on TV:

- The round tabs sit on the row set by `styles.tvOptions.row` (default: `0`). Left and right move between tabs.
- The matches start on the next row. Up and down move between matches in a round, left and right move between rounds. When the user changes rounds, focus stays on the same relative match, limited to the matches in the new round.

Style the focused round tab under `styles.tabStyles`:

| Property             | Description                                                                                                                                             |
| :------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| focusBorderColor     | Focus border color. Default: theme `Tokens.TV.focusBorderColor`, then the host app's color, then `tabStyles.borderColor`, then the app's primary color. |
| focusBorderWidth     | Focus border width. Default: theme `Tokens.TV.focusBorderWidth`, then the host app's value, then `tabStyles.borderWidth`, then `2`.                     |
| focusBorderRadius    | Focus border radius. Default: theme `Tokens.TV.focusBorderRadius`, then the host app's value, then `tabStyles.borderRadius`, then `8`.                  |
| focusBackgroundColor | Tab background color while focused. No default (the tab keeps its normal background).                                                                   |
| focusTextStyle       | Tab text style while focused. No default (the tab keeps its normal text style).                                                                         |

```yaml
Bracket:
  styles:
    scale: 0.4
    tvOptions:
      row: 1
    tabStyles:
      backgroundColor: 0xFF232323
      selectedBackgroundColor: 0xFF00C300
      borderRadius: 8
      focusBorderRadius: 12
      focusBorderColor: white
  items:
    data: ${bracketData}
    name: round
    title: ${round.title}
    item-template:
      data: ${round.matches}
      name: match
      height: 100
      template:
        MatchCard:
          inputs:
            match: ${match}
```

For a match card to show the focus border and focused-state effects, give the card's root widget `tvOptions` with a `row` (any value; the bracket sets the real position).
