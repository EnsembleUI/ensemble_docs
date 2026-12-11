# dismissTooltip

The dismissTooltip action closes the open TV tooltip and returns focus to the widget the tooltip is attached to (unless the tooltip sets `options.restoreFocus: false`).

**Works on TV only (Android TV and Apple TV).** On TV, a widget whose `tooltip` defines a `widget` shows that widget as a focusable tooltip when the anchor gains focus. Because the user can move focus into the tooltip (for example, to a button inside it), you need a way to close it from inside. dismissTooltip does this. On phones, tablets and the web, tooltips use the standard tooltip and this action does nothing.

The action takes no properties.

- When more than one tooltip is open, the action closes the tooltip on the current screen. A tooltip on another screen is not affected.
- When no tooltip is open, the action does nothing.
- The tooltip's `onTriggered` action runs when the tooltip closes, with `event.data.isOpen` set to `false`.

The user can also close a tooltip with the Back key on the remote (unless the tooltip sets `options.dismissOnBack: false`). The tooltip also closes when focus leaves it and its anchor (unless it sets `options.dismissOnFocusLoss: false`).

See [How tooltips work on TV](#how-tooltips-work-on-tv) below.

**Example**

```yaml
Button:
  label: Show details
  tooltip:
    widget:
      Column:
        styles:
          padding: 16
          gap: 8
          backgroundColor: 0xFF202020
        children:
          - Text:
              text: This item is available in HD and 4K.
              styles:
                textStyle:
                  color: white
          - Button:
              label: Close
              onTap: dismissTooltip
```

You can also call the action from JavaScript:

```yaml
onTap:
  executeCode:
    body: |
      ensemble.dismissTooltip();
```

## How tooltips work on TV

On TV, a widget's `tooltip` can show a widget instead of text. Set `tooltip.widget` on a focusable widget (one with `styles.tvOptions.row`):

- The tooltip opens when the widget gains focus, next to the widget.
- Focus moves into the tooltip, to its first focusable widget. While the tooltip is open, the D-pad moves focus only within it.
- Back closes the tooltip and returns focus to the widget it belongs to. The dismissTooltip action does the same from a button inside the tooltip.
- `onTriggered` runs when the tooltip opens and when it closes. `event.data.isOpen` is `true` on open and `false` on close.

Without `tooltip.widget`, and on phones, tablets and the web, the standard text tooltip (`message`) is used.

Use `tooltip.options` to set the tooltip's position (`position`, `alignment`, `offset`), when it opens and closes (`enabled`, `dismissOnFocusLoss`, `dismissOnBack`), whether focus returns to the widget (`restoreFocus`) and its `animation`. See [Tooltip properties](/widgets/button#tooltip-properties) and [Tooltip options](/widgets/button#tooltip-options) for every key and its default.

```yaml
Button:
  label: Episode info
  onTap:
    navigateScreen:
      name: Episode
  styles:
    tvOptions:
      row: 2
      order: 0
  tooltip:
    widget:
      Column:
        styles:
          padding: 16
          gap: 8
          backgroundColor: 0xFF202020
          borderRadius: 8
        children:
          - Text:
              text: Season 2, episode 4. 48 minutes.
              styles:
                textStyle:
                  color: white
          - Button:
              label: Close
              onTap: dismissTooltip
    options:
      position: right
      alignment: start
      offset: [8, 0]
      animation:
        type: fade
        duration: 150
```
