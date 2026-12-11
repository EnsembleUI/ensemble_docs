# navigateScreen

navigateScreen action allows users to transition to a specific screen or page within the app, facilitating seamless navigation and enhancing user interaction with different sections of the application.

Like any other action, navigateScreen may be called in YAML or in the JS code.

### Properties

| Property       | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                                                             |
| :------------- | :----- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name           | string | Enter the Name or ID of your Screen                                                                                                                                                                                                                                                                                                                                                                                                     |
| inputs         | object | Specify the key/value pairs to pass into the next Screen                                                                                                                                                                                                                                                                                                                                                                                |
| options        | object | [see properties](#properties-options)                                                                                                                                                                                                                                                                                                                                                                                                   |
| onNavigateBack | action | triggers when users returns back to a screen it previously visited using navigateScreen                                                                                                                                                                                                                                                                                                                                                 |
| transition     | Map    | [Screen transition](#screen-transition) , [Screen transition example](#screen-transition-example)                                                                                                                                                                                                                                                                                                                                       |
| stack          | array  | (Optional) The list of screens that should sit below the new screen in the navigation history. Each entry is an object with a `name` and optional `inputs`. Use `stack: []` to make the new screen the only screen in the history. When omitted, the new screen is pushed on top of the current history. Cannot be combined with `options.replaceCurrentScreen` or `options.clearAllScreens`. [See Navigation stack](#navigation-stack) |

#### Screen Transition

Animate screen transition from one to another.

| Property  | Type    | Description                                                                                                                                                                                           |
| :-------- | :------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type      | string  | [transition type](#transition-type). Default: the `type` set under `Transitions.page` in the [theme](/theme-and-styling/theme#transitions), otherwise `theme`. An unknown value falls back to `fade`. |
| alignment | string  | [transition alignment](#transition-alignment). Used by transitions such as `scale`, `rotate` and `size`. Default: the theme's `Transitions.page.alignment`, otherwise `center`.                       |
| duration  | integer | duration of transition in milliseconds. Default: the theme's `Transitions.page.duration`, otherwise `250`.                                                                                            |

#### transition-type

| name                | description                                                                                                                                       |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| theme               | The platform's standard page transition: zoom on Android, slide on iOS. This is the default.                                                      |
| predictiveBack      | Android's predictive-back page transition (fade-forwards) on Flutter 3.38 and later; zoom on older Flutter versions. Other platforms use `theme`. |
| fade                | Fades the new screen in.                                                                                                                          |
| rightToLeft         | Slides the new screen in from the right edge.                                                                                                     |
| leftToRight         | Slides the new screen in from the left edge.                                                                                                      |
| topToBottom         | Slides the new screen in from the top edge.                                                                                                       |
| bottomToTop         | Slides the new screen in from the bottom edge.                                                                                                    |
| scale               | Scales the new screen in around `alignment`.                                                                                                      |
| rotate              | Rotates the new screen into view.                                                                                                                 |
| size                | Reveals the new screen by animating its size.                                                                                                     |
| rightToLeftWithFade | Slides from right to left while fading in.                                                                                                        |
| leftToRightWithFade | Slides from left to right while fading in.                                                                                                        |
| leftToRightPop      | Accepted for compatibility; currently renders the same as `fade`.                                                                                 |
| rightToLeftPop      | Accepted for compatibility; currently renders the same as `fade`.                                                                                 |
| topToBottomPop      | Accepted for compatibility; currently renders the same as `fade`.                                                                                 |
| bottomToTopPop      | Accepted for compatibility; currently renders the same as `fade`.                                                                                 |

#### transition-alignment

| name         |
| :----------- |
| topLeft      |
| topCenter    |
| topRight     |
| centerLeft   |
| center       |
| centerRight  |
| bottomLeft   |
| bottomCenter |
| bottomRight  |

#### properties-options

| Property             | Type    | Description                                                                                                                                                                                   |
| :------------------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| replaceCurrentScreen | boolean | If true, the new screen will replace the current screen on the navigation history. Navigating back from the new screen will skip the current screen.                                          |
| clearAllScreens      | boolean | If true, clear out all existing screens in the navigation history. This is useful when navigating to a Logout or similar page where users should not be able to go back to the prior screens. |
| closeToasts          | boolean | Determines whether toasts (temporary messages) should be closed automatically. Default is `true`.                                                                                             |

**Example: Calling navigateScreen - Detailed Examples for YAML and JS**

```yaml
View:
  title: "Action: navigateScreen"
  styles:
    scrollableView: true

  Column:
    styles: { gap: 16, padding: 24 }
    children:
      - Markdown:
          text: You can navigate to another screen using action `navigateScreen`
      - Button:
          label: Navigate to Home
          onTap:
            navigateScreen:
              name: Home

      - Markdown:
          text: You can navigateScreen from code blocks using `ensemble.navigateScreen('ScreenName');`.
      - Button:
          label: Navigate to Home using code
          onTap:
            executeCode:
              body: |
                //@code
                ensemble.navigateScreen('Home');

      - Divider

      - Markdown:
          text: |
            #### Pass inputs
            You have the option of passing inputs to the target screen.

      - TextInput:
          id: messageInput
          label: Message to pass
          value: Hello there

      - Button:
          label: Navigate and pass inputs
          onTap:
            navigateScreen:
              name: "Action: navigateScreen inputs demo"
              inputs:
                message: ${messageInput.value}

      - Button:
          label: Navigate and pass inputs using code
          onTap:
            executeCode:
              body: |
                //@code
                ensemble.navigateScreen({
                  "name": "Action: navigateScreen inputs demo",
                  "inputs":  {
                    "message": messageInput.value
                  }
                });

      - Divider

      - Markdown:
          text: |
            #### options: clearAllScreens
            By default, Ensemble retains your previous screens. On browser, user can press back button and get the previous view.

            When you need to remove all the previous screens from the history stack, as in a logout scenario, use `clearAllScreens: true`.

      - Button:
          label: Navigate and clear all screen history
          onTap:
            navigateScreen:
              name: Home
              options:
                clearAllScreens: true

      - Divider

      - Markdown:
          text: |
            #### options: replaceCurrentScreen
            Sometimes when navigating to a new screen, you may not want the user to go back to the current screen. An example is after logging in, hitting back should not take the user back to the login screen. Use the flag `replaceCurrentScreen: true` to remove the current screen from the history stack.

      - Button:
          label: Navigate to new screen and replace the current screen
          onTap:
            navigateScreen:
              name: Home
              options:
                replaceCurrentScreen: true
```

You can try complete example [here](https://studio.ensembleui.com/app/e24402cb-75e2-404c-866c-29e6c3dd7992/screen/kgGUzKx0YiIWp96auaEO?propertyPanelEnabled=true&instantPreviewDisabled=false&editorV2Enabled=true)

**Example: Calling navigateScreen in Javascript**

```javascript
//navigating to a screen without any options
ensemble.navigateScreen('My Screen');
//navigating to a screen with options
ensemble.navigateScreen({name: 'My Screen',options: {replaceCurrentScreen: true}}
```

### onNavigateBack

We can also make use of onNavigateBack in our navigateScreen action to achieve certain goals like calling an API when returning to screen, updating something which was modified on visited screen etc.

**Example**
Below is only a snippet from a use case where we can perform any action inside the onNavigateBack event. We can call an API or update any particular parameter we want

```yaml
navigateScreen:
  name: "${booking.completion_status == 'confirmed' ? 'ConfirmedTrip' : 'ConfirmTripRequest'}"
  inputs:
    booking: ${booking}
  onNavigateBack: |-
    ensemble.debug("got back")
```

Another example where using in context of a button we are updating certain local storage items inside the context of the onNavigateBack

```yaml
- Button:
    label: Categories
    styles:
      outline: true
      padding: 0
    labelStyle:
      fontSize: 12
      color: 4288060321
    endingIcon:
      name: chevron_right
      color: 4288060321
      size: 16
    onTap: null
    navigateScreen:
      name: Spending
      onNavigateBack: |-
        //@code
        getCategoriesAggregate(ensemble.storage.timeSpan);

```

Note: here we are chaining actions onTap -> navigateScreen -> onNavigateBack etc. Also getCategories(...) is a function used to update certain local storage items.

- We can also pass data from the visited screen to current screen using navigateBack action. let see an example for that as well.

```yaml
View:
  header:
    title: Home
  body:
    Button:
      label: Checkout Ensemble Kitchen Sink
      onTap:
        navigateBack:
          data: #  optional, can be simple or complex
            var1: 1
            var2: "s t r i n g"
```

on visited screen using navigateBack we pass certain variables which can be accessed on previous screen using onNavigateBack event.

```yaml
View:
  header:
    title: Home
  body:
    Button:
      label: Checkout Ensemble Kitchen Sink
      onTap:
        navigateScreen:
          name: nextScreen
          onNavigateBack: |-
            //@code
            console.log("navigated back to main screen");
            console.log(event.data);
```

### Navigation stack

Use `stack` to set the screens that sit below the new screen in the navigation history, in order from bottom to top. This is useful when you open a screen from a deep link, a notification or a search result, and want the Back button to go through a fixed path (for example, back to a category screen and then to Home) instead of back to wherever the user came from.

Each entry in `stack` is an object:

| Property | Type   | Description                                                                                 |
| :------- | :----- | :------------------------------------------------------------------------------------------ |
| name     | string | (Required) The name or ID of the screen. Expressions are allowed.                           |
| inputs   | object | (Optional) Key/value pairs to pass to the screen when it is shown. Expressions are allowed. |

How the history is updated:

- Ensemble compares the requested stack with the current history from the bottom up. Screens that already match, in the same position, are kept as they are, including their state. From the first screen that does not match, the existing screens are removed and the requested ones are added.
- A stack entry without `inputs` (or with `inputs: {}`) matches an existing screen of the same name whatever its inputs are. An entry with `inputs` matches only when the inputs are equal.
- Screens added from `stack` are not loaded right away. A screen is built, and its `onLoad` and APIs run, only when the user navigates back to it.
- `stack: []` removes all previous screens, so the new screen becomes the only screen in the history. Omitting `stack` keeps the default behavior (push on top of the current history).
- Every screen name is checked before anything changes. If a name is missing or does not match a screen in your app, the action fails with an error such as `navigateScreen.stack[1] references unknown screen "MissingScreen"`, and the navigation history is not changed.
- `onNavigateBack` runs only when the user navigates back from the new screen. It does not run when the screen is removed because of a later `stack` navigation, `replaceCurrentScreen` or `clearAllScreens`.
- On the web, the browser Back and Forward buttons follow the same history.
- `stack` is only available on `navigateScreen`. It is not supported by `navigateModalScreen`, and it cannot be combined with `options.replaceCurrentScreen`, `options.clearAllScreens` or `asExternal` (see [Host app integration](/tv/host-app#screens-opened-with-asexternal)).

**Example**

The following opens `ProductDetails` so that Back goes to `ProductList` (filtered by category) and then to `Home`:

```yaml
Button:
  label: View product
  onTap:
    navigateScreen:
      name: ProductDetails
      inputs:
        productId: ${product.id}
      stack:
        - name: Home
        - name: ProductList
          inputs:
            category: ${product.category}
```

To make a screen the new root of the history (similar to `clearAllScreens`):

```yaml
navigateScreen:
  name: Home
  stack: []
```

In JavaScript:

```javascript
ensemble.navigateScreen({
  name: 'ProductDetails',
  inputs: { productId: product.id },
  stack: [
    { name: 'Home' },
    { name: 'ProductList', inputs: { category: product.category } }
  ]
});
```

#### Screen Transition Example

```yaml
View:
  header:
    title: Screen Transition

  body:
    Button:
      label: Navigate transition
      onTap:
        navigateScreen:
          name: <write-your-screen-name-here>
          transition:
            type: rotate
            duration: 1000
            alignment: center
```
