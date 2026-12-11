# TabBar

The TabBar Widget enables the creation of tab bars, providing a convenient and visually appealing way to navigate between different sections or views within your application.

[Test in Kitchen Sink](https://studio.ensembleui.com/app/e24402cb-75e2-404c-866c-29e6c3dd7992/screen/cebd491d-7d90-43f4-9f17-b8575de441ca)

## Properties

| Property             | Type    | Description                                                                                                                                                                                                                                                                                                                |
| :------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| styles               | object  | [See properties](#styles)                                                                                                                                                                                                                                                                                                  |
| selectedIndex        | integer | Selecting a Tab based on its index order. Minimum: 0. Default: `0`. If the index is out of range when the tabs are rebuilt, the first tab is selected.                                                                                                                                                                     |
| items                | array   | Define each of your Tab here. [See properties](#items)                                                                                                                                                                                                                                                                     |
| persistentTabBar     | boolean | Keep the TabBar header fixed while the selected tab body content scrolls. Only applies to the full `TabBar` container, not `TabBarOnly`. Default: `false`.                                                                                                                                                                 |
| useIndexedTab        | boolean | Build each tab body the first time the tab is selected, then keep it, so the body's state (scroll position, entered text, loaded data) survives switching tabs. When `false`, the selected tab body is rebuilt each time you switch tabs. Only applies to the full `TabBar` container, not `TabBarOnly`. Default: `false`. |
| onTabSelection       | action  | The action that will be performed when a tab is pressed.                                                                                                                                                                                                                                                                   |
| onTabSelectionHaptic | enum    | The type of haptic to perform when a tab is pressed. It should be one of heavyImpact, mediumImpact, lightImpact, selectionClick, and vibrate                                                                                                                                                                               |

### items

| Property  | Type              | Description                                                                                                                                                                                                               |
| :-------- | :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| label     | string            | The tab label. Each tab needs a `label`, an `icon` or a `tabWidget`.                                                                                                                                                      |
| icon      | object            | An icon shown on the tab.                                                                                                                                                                                                 |
| tabWidget | widget            | A custom widget to render as the tab instead of `label` and `icon`. `tabItem` is an alias.                                                                                                                                |
| body      | widget            | The widget shown when this tab is selected. `widget` and `bodyWidget` are aliases.                                                                                                                                        |
| visible   | boolean or string | Show or hide this tab. Accepts `true`, `false` or an expression such as `${user.isAdmin}`. When the value changes and a tab appears or disappears, the tab that was selected stays selected. Default: the tab is visible. |
| testId    | string            | A stable identifier for the tab. Test steps can find the tab by this id. When the TabBar is rebuilt with a new `items` list, the tab with the same `testId` stays selected. On TV, tabs are not keyed by `testId`.        |

### styles

| Property           | Type              | Description                                                                                                                                                                                                                                                                                                                                     |
| :----------------- | :---------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tabPosition        | string            | How to lay out the Tab labels: `start` (align to the start and scroll if needed) or `stretch` (spread the tabs across the full width). Default: `start`.                                                                                                                                                                                        |
| tabAlignment       | enum              | The TabBar alignments: `start`, `startOffset`, `fill`, `center`. Default: `start`.                                                                                                                                                                                                                                                              |
| tabPadding         | string or integer | Padding for each tab labels with CSS-style value. Default: 0 30 0 0 (right padding only)                                                                                                                                                                                                                                                        |
| tabFontSize        | integer           | Font size for the tab text                                                                                                                                                                                                                                                                                                                      |
| tabFontWeight      | string            | Font weight for the tab text                                                                                                                                                                                                                                                                                                                    |
| tabBackgroundColor | integer or string | The background color of the tab's navigation bar, which can be represented in different formats. It can be specified as a number, a predefined color name, or a hexadecimal value starting with '0x'. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange` |
| activeTabColor     | integer or string | The color of the selected tab's text, which can be represented in different formats. It can be specified as a number, a predefined color name, or a hexadecimal value starting with '0x'. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`             |
| inactiveTabColor   | integer or string | The color of the un-selected tabs' text, which can be represented in different formats. It can be specified as a number, a predefined color name, or a hexadecimal value starting with '0x'. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`          |
| indicatorColor     | integer or string | The color of the selected tab's indicator, which can be represented in different formats. It can be specified as a number, a predefined color name, or a hexadecimal value starting with '0x'. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`        |
| indicatorThickness | integer           | The thickness of the selected tab's indicator                                                                                                                                                                                                                                                                                                   |
| dividerColor       | integer or string | The color of the line below the tabs. Default: `transparent`. See [Divider](#divider).                                                                                                                                                                                                                                                          |
| dividerThickness   | integer           | The thickness of the divider line in logical pixels. Minimum: 0. Default: `1`.                                                                                                                                                                                                                                                                  |
| dividerPadding     | string or integer | Padding around the divider with CSS-style value. Left and right inset the line. Top and bottom add space between the tabs and the line, and below the line. Ignored when `overlayIndicator` is `true`, except for left and right.                                                                                                               |
| overlayIndicator   | boolean           | When `true`, the divider is drawn behind the bottom of the tabs, so the selected tab's indicator sits on top of the line. When `false`, the divider is drawn below the tabs. Default: `false`.                                                                                                                                                  |
| tvOptions          | object            | TV only. Focus and scroll options. See [TV](#tv) and [tvOptions](/tv/tv-options).                                                                                                                                                                                                                                                               |
| margin             | string or integer | Margin with CSS-style notation e.g. margin: 5 20 5                                                                                                                                                                                                                                                                                              |
| borderWidth        | integer           | The width of border of tabs in integer i.e, 10 .                                                                                                                                                                                                                                                                                                |
| borderRadius       | integer           | The radius of border of tabs in integer like 10, it applies on all sides.                                                                                                                                                                                                                                                                       |
| borderColor        | integer or string | The color of borders of the tabs, which can be represented in different formats. It can be specified as a number, a predefined color name, or a hexadecimal value starting with '0x'. `transparent` `black` `blue` `white` `red` `grey` `teal` `amber` `pink` `purple` `yellow` `green` `brown` `cyan` `indigo` `lime` `orange`                 |

### Divider

`dividerThickness`, `dividerPadding` and `overlayIndicator` only take effect when `dividerColor` is also set. With `dividerColor` alone, Flutter's default TabBar divider is used in that color (on TV, no line is drawn).

```yaml
TabBar:
  items:
    - label: Overview
      body:
        Text:
          text: Overview
    - label: Details
      body:
        Text:
          text: Details
  styles:
    indicatorColor: 0xFF1E88E5
    indicatorThickness: 3
    dividerColor: 0xFFE0E0E0
    dividerThickness: 1
    dividerPadding: 4 16 0 16
    overlayIndicator: true
```

## Methods

| Method            | Arguments         | Description                                                           |
| :---------------- | :---------------- | :-------------------------------------------------------------------- |
| navigateTo(index) | `index` (integer) | Selects the tab at `index`. `changeTabItem(index)` is a legacy alias. |

The `selectedIndex` getter returns the index of the selected tab.

## Example

```yaml
Column:
  styles:
    expanded: true
  children:
    - Button:
        label: Show activity
        onTap:
          executeCode:
            body: accountTabs.navigateTo(1);
    - TabBar:
        id: accountTabs
        selectedIndex: 0
        useIndexedTab: true
        onTabSelection:
          executeCode:
            body: console.log('Selected tab ' + accountTabs.selectedIndex);
        items:
          - label: Overview
            testId: overviewTab
            body:
              Text:
                text: Account overview
          - label: Activity
            testId: activityTab
            visible: ${account.showActivity == true}
            body:
              ListView:
                item-template:
                  data: ${account.events}
                  name: event
                  template:
                    Text:
                      text: ${event.title}
        styles:
          expanded: true
```

## TV

On Android TV and Apple TV (when `device.isTV` is `true`), each tab is a focusable button. The user moves between tabs with left and right and selects a tab with OK. The selected tab is the row's entry point, so moving up or down into the tab row lands on it. `autofocus: true` on the TabBar gives the first tab focus when the screen opens.

These styles only apply on TV:

| Property            | Type                          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| :------------------ | :---------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tvRow               | number                        | The row of the tabs on the screen's focus grid. Each tab's `order` is its index. If omitted, `tvOptions.row` is used. If neither is set, the tabs form their own focus group and the user moves between them with left and right. No default.                                                                                                                                                                                                  |
| focusIndicatorColor | [Color](/widgets/types#color) | The color of the indicator line under the focused tab. Default: `blue`.                                                                                                                                                                                                                                                                                                                                                                        |
| focusTabColor       | [Color](/widgets/types#color) | The text color of the focused tab. Default: the value of `activeTabColor`, which itself defaults to the app's primary color.                                                                                                                                                                                                                                                                                                                   |
| tabBarPadding       | string or integer             | Padding around the row of tabs with CSS-style value. Does not apply to the tab content. No default.                                                                                                                                                                                                                                                                                                                                            |
| revealTabBarOnFocus | boolean                       | When `true`, focusing a tab scrolls the whole TabBar into view, keeping `tvOptions.verticalScrollPadding` (default: `50`) between the TabBar and the edge of the screen, and scrolls the tab row sideways so the focused tab is visible. When the TabBar is `expanded` or uses `flex`, only the focused tab is scrolled into view. When `false`, only the focused tab is kept visible, and not on the tab row's first focus. Default: `false`. |
| tabFocusOnBack      | boolean                       | When `true`, pressing Back while focus is in the tab content moves focus to the selected tab and scrolls the tab content back to its start. The next Back press navigates as usual. Applies to the full `TabBar` container, not `TabBarOnly`. Default: `false`.                                                                                                                                                                                |

Give the focusable widgets in each tab's content rows larger than `tvRow`, so that up from the content reaches the tabs.

```yaml
TabBar:
  items:
    - label: Live
      body:
        Text:
          text: Live channels
    - label: Recordings
      body:
        Text:
          text: Your recordings
  styles:
    expanded: true
    tvRow: 1
    revealTabBarOnFocus: true
    tabFocusOnBack: true
    tabBarPadding: 16 48
    activeTabColor: white
    inactiveTabColor: grey
    focusTabColor: white
    focusIndicatorColor: 0xFF00B4FF
```

See [Focus navigation](/tv/focus-navigation) for how rows and orders work.

All widgets that take focus also accept the common `tvOptions` keys (`row`, `order`, `isRowEntryPoint`, focus border, `scale`, ...). See the [tvOptions reference](/tv/tv-options).
