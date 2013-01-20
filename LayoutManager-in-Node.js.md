LayoutManager is fully compatible with [Node.js](http://nodejs.org). This means you can use the same API for rendering HTML on the server!

### Installation ###

Please see the [[Installation]] section for details on how to install LayoutManager for us in Node.js.

### Including ###

LayoutManager is included via Node.js's `require` API:

``` javascript
var LayoutManager = require("backbone.layoutmanager");
```

LayoutManager will use its own instance of Backbone.js unless you have installed Backbone.js prior to installing LayoutManager.

### Usage ###

Besides the special considerations listed below, usage of LayoutManager in Node.js is identical to usage in the browser. 

### Special Considerations ###

Because LayoutManager code traditionally runs in the browser, there are a number of conventions that should be avoided when writing code for Node.js:

- **DOM**: Simply put, there is no Document Object Model in Node.js. A view's `el` property may  *not* function as it does in the browser. Additionally, DOM events like “click” or “focus” will neither bind nor trigger.o traverse and manipulate HTML structures.
- **jQuery**: LayoutManager uses [the cheerio library](https://github.com/MatthewMueller/cheerio) to render and traverse HTML structures. You can access Cheerio via `LayoutManager.$`, but please refer to the Cheerio documentation for details regarding API parity with jQuery.
- **Promises API**: In Node.js, LayoutManager relies on [the underscore.deferred library](https://github.com/wookiehangover/underscore.Deferred)'s implementation of `when` and `Deferred`.

### Global Configuration ###

We've configured LayoutManager to work naturally when running in Node.js. This includes overrides to the following methods

- `fetch` reads from the filesystem
- `deferred` uses Underscore.Deferred
- `when` uses Underscore.Deferred
- `partial` uses Cheerio
- `contains` uses Cheerio

As always, you can override these methods as you please; see the documentation on [[Configuration]] for more details.

### Thanks ###

Node.js support would not be possible without the help of these fine libraries:

- [Cheerio](https://github.com/MatthewMueller/cheerio) for a fast Node.js implementation of the jQuery API
- [underscore.deferred](https://github.com/wookiehangover/underscore.Deferred) for a Node.js-ready implementation of [the Common.js Promises/A Spec](http://wiki.commonjs.org/wiki/Promises).