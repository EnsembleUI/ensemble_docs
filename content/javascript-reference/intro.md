# Add logic using JavaScript

Welcome to the Ensemble Javascript manual. It provides how-to guides, API reference documentation and examples.

## Limitations

Ensemble's javascript is a limited subset of the javascript you may be used to. It is used primarily for manipulating the JSON response from the server, performing UI logic when handling events or writing re-usable functions.

ES5 is the baseline. A practical subset of ES6 and later is also supported. It is always on; you do not need to turn anything on.

**Supported ES6+ features**

- `let` and `const` with block scoping. Reassigning a `const`, or reading a `let`/`const` variable before it is declared, throws an error.
- Arrow functions, including the single-parameter form without parentheses (`x => x * 2`) and async arrows.
- Template literals (`` `Hello ${name}` ``) and tagged templates.
- Destructuring of objects and arrays in declarations, function parameters, assignments and `for...of` loops, with default values and rest elements (`const { id, ...rest } = item;`).
- Default parameters and rest parameters (`function f(a, b = 1, ...others)`).
- Spread in array literals, function calls and object literals (`[...a, ...b]`, `{ ...defaults, ...options }`).
- `for...of` loops over arrays, strings, `Map` and `Set`.
- Object property shorthand, method shorthand and computed property names.
- Optional chaining (`a?.b`, `a?.[key]`, `fn?.()`) and nullish coalescing (`??`).
- `Map`, `Set` and `Symbol` (as object keys).
- `Promise`, `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any` and `finally`, plus `async` functions with `await`.
- `Array.from`, `Array.of`, `findLast`, `findLastIndex`, `includes`, `flat`, `flatMap`, `Object.fromEntries`, `Object.hasOwn`, `startsWith` and `endsWith`.

ES5 features such as constructor functions with `new`, prototypes, `Object.create`, `Object.defineProperty`, getters and setters, and `call`/`apply`/`bind` are supported.

**Not supported**

- `class` declarations and expressions. Use constructor functions and prototypes instead.
- Modules: `import`, `export` and `require`. You cannot import libraries; use what Ensemble provides.
- Generators (`function*` and `yield`).
- Strict mode, direct `eval`, and full ES6 conformance in edge cases. `async`/`await` works in common patterns (awaited variable initializers, awaited return values and simple expressions), but not in every position.
- Browser APIs other than the globals Ensemble provides.

For the widest compatibility, use the features listed above and test new patterns in your app.

```yaml
executeCode:
  body: |
    //@code
    const items = getProducts.body.items ?? [];
    const inStock = items.filter(item => item.quantity > 0);
    const names = inStock.map(({ name, price }) => `${name} (${price})`);
    summary.text = `${inStock.length} items in stock: ${names.join(', ')}`;
```

Let us know on our [Discord server](https://discord.gg/k4CJeuRc) if you need any of these capabilities or open a [ticket](https://github.com/EnsembleUI/ensemble/issues)

## Where is Javascript code used?

Javascript is the language to build your logic in Ensemble. It is used either as code blocks or as inline expressions. We discuss both below.

### Code Block

Each code block must start with `//@code` as the first line. This tells the platform to process the text as code.

- Use code blocks to handling events or processing API responses.
- Each code block must be in the `body` of the `executeCode` action.

See below the two use cases where code blocks are used.

#### Handling Events

Specified as the `executeCode` action.
Example -

```js
    Button:
      label: Click Me
      onTap:
        executeCode:
          body: |
            //@code
            myText.text = 'tapped out';
```

#### Process API responses

Another common place code blocks are used is when the API response has to be handled to extract values to be set on widgets or response to be set so that one or more `item-template` on the page may get the data in the format that they expect. See both examples below.
Example 1: set widget property in API response

```js
    API:
      getDummyData:
        uri: https://dummyjson.com/users/1
        method: GET
        onResponse:
          executeCode:
            body: |
              //@code
              myText.text = 'Got Response!';
```

Example 2: processing response and setting it for the `item-template` that are bound to this API to use

```js
    API:
      getDummyData:
        uri: https://dummyjson.com/users/1
        method: GET
        onResponse:
          executeCode:
            body: |
              //@code
              //this will replace the response and be used by the item-templates that bind to this API
              response.body.data = [{"field1:"value1"}];
```

### Inline Expressions and bindings

Use inline expressions for dynamically assigning values to widget properties. Inline expressions automatically update the properties of widgets by `binding` them to API responses or template data.

More details coming soon... TBD

## Referencing Ensemble widgets and their properties inside javascript

All widgets on a screen can be referenced within the code block by their `id` field. This also means that ids need to be unique on a screen. Don't set id on your re-usable custom widgets.
No need to call a function, simply use the id of the widget and start accessing its properties. For example, if your widget has `id: myText`, you can reference it in code block or inside an expression as just `myText`. See below.

```js
  Column:
    styles:
      padding: 24
      gap: 8
    children:
      - Text:
          id: myText
          text: Hi there!
      - Button:
          label: Click Me
          onTap:
            executeCode:
              body: |
                //@code
                myText.text = 'tapped out';
```

Widgets within an item-template can be referenced by their index in the array using the `this.selectedItemIndex` syntax.
For example.

```js
  ListView:
    id: listView
    onItemTap:
      navigateScreen:
        name: ListView - Detail Page
        inputs:
          doc_type: ${getPeople.body.users[this.selectedItemIndex]}
    styles: {expanded: true }
    itemTemplate:
      data: ${getPeople.body.users}
      name: users
      template:
        MyRow:
          inputs:
            p: ${users}
```

## Core Libraries

- [The `ensemble` object](/javascript-reference/Ensemble)
- [String](/javascript-reference/String)
- [Numbers](/javascript-reference/Numbers)
- [Date](/javascript-reference/Date)
- [Object and Array](/javascript-reference/Map-and-Array)
- [Globals](/javascript-reference/Global)
- [Math](/javascript-reference/Math)
- [JSON](/javascript-reference/JSON)
- [JsonPath](/javascript-reference/JsonPath)

## Common Errors and Logging/Debugging

TBD
