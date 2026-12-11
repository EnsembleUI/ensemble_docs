import { Callout } from 'nextra/components'

# Finding supported icons and their library

3 icon libaries
Remix, Default, fontAwesome

## **Remix Library**

```yaml
- Icon:
    name: account_circle_line
    library: remix
```

See all the Remix Icons from here: [Remix Library](https://studio.ensembleui.com/preview/index.html?appId=e24402cb-75e2-404c-866c-29e6c3dd7992&screenId=0o5HzVJWvnkAGxlZtCcV&showAction=false&devicePreview=true&instantPreview=true)

| Icon Name           |
| ------------------- |
| account_circle_line |
| add_circle_line     |
| arrow_down_s_line   |
| verified_badge_fill |
| verified_badge_line |

## **Default Library**

Specifying the library is not required when using default.

```yaml
- Icon:
    name: alarm
    library: default
```

See all the default Icons from here: [Material Library](https://studio.ensembleui.com/preview/index.html?appId=e24402cb-75e2-404c-866c-29e6c3dd7992&screenId=zZMFKXg1UAOaIGPJ2Y5S&showAction=false&devicePreview=true&instantPreview=true)

| Icon Name         |
| ----------------- |
| ac_unit           |
| access_alarm      |
| access_alarms     |
| access_time       |
| accessibility     |
| accessibility_new |
| accessible        |

## **Font Awesome library**

[Find supported images here!](https://fontawesome.com/search)

```yaml
- Text:
    text: Example 2 using FontAwesome
- Icon:
    name: coffee
    library: fontAwesome
    styles:
        color: red
```

See all the FontAwesome Icons from here: [FontAwesome Library](https://studio.ensembleui.com/preview/index.html?appId=e24402cb-75e2-404c-866c-29e6c3dd7992&screenId=SfR9shrC1lvBM1Lxvoss&showAction=false&devicePreview=true&instantPreview=true)

| Icon Name        |
| ---------------- |
| fiveHundredPx    |
| accessibleIcon   |
| accusoft         |
| alignCenter      |
| airbnb           |
| addressBook      |
| solidAddressBook |
| addressCard      |
| solidAddressCard |
| applePay         |

## TV

On Android TV and Apple TV (only when `device.isTV` is true), an Icon with `onTap` takes D-pad focus when `styles.tvOptions.row` is set. The focused Icon shows the focus border and focus effects, and OK runs its `onTap`; holding OK runs it once unless `tvOptions.allowSelectRepeat` is `true`.

```yaml
Icon:
  name: favorite
  onTap:
    navigateScreen:
      name: Favorites
  styles:
    padding: 4
    tvOptions:
      row: 1
      order: 2
      scale: 1.2
```

<Callout type="warning">
On TV, an Icon with only `tvOptions` does not receive focus. Also set a box style such as `padding`.
</Callout>

All widgets that take focus also accept the common `tvOptions` keys (`row`, `order`, `isRowEntryPoint`, focus border, `scale`, ...). See the [tvOptions reference](/tv/tv-options).
