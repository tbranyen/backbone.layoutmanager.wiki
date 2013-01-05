## Instance ##

#### `constructor([options])` ####

#### `getAllOptions` ####

#### `getView` ####

#### `getViews` ####

#### `insertView` ####

#### `insertViews` ####

#### `removeView` ####

#### `setView` ####

#### `setViews` ####

#### `remove` ####

#### `render` ####

## Class ##

Use these methods, when you are augmenting **LayoutManager** or an arbitrary View.

#### `cache(path, [contents])` ####

A hybrid getter/setter method.  If you provide only a `path` string it will act as a getter.  If you provide both a string `path` and template `contents` (any defined type) it will cache them internally.  This is one way to inject templates into **LayoutManager** dynamically.

``` javascript
// To store a template called: mytemplate.
Backbone.Layout.cache("mytemplate", _.template("<%= hello %>"));

// Fetching that same template.
var mytemplate = Backbone.Layout.cache("mytemplate");

// Referencing in a Backbone.Layout.
Backbone.Layout.extend({
  template: "mytemplate"
});
```

#### `cleanViews(views)` ####

Accepts a single View or an array of Views.  Will loop through every View passed and...

* Unbind all events on the View.
* Unbind events from any `model` or `collection` properties that have the View as the context.
* Call `stopListening` which is a new Backbone 0.9.9 method which will automatically unbind all `listenTo` events called from the View.
* Call an optional `cleanup` method on the View to further clean up.

This is a very useful for when you are finished with a View and want to ensure no lingering effects will happen once it's removed.  **LayoutManager** calls it automatically for you, this is exposed in case you are operating outside of a Layout.

``` javascript
// Clean a single View.
Backbone.Layout.cleanViews(existingView);

// Clean out several Views.
Backbone.Layout.cleanViews([existingView1, existingView2]);
```

#### `configure(options)` ####

This method accepts an `options` object that will apply to all View's managed by **LayoutManager**.  Two properties in the options object are special: `manage` and `el`.

These options may also be set at extend and invocation as well.

``` javascript
// Extend.
Backbone.View.extend({
  manage: true
});

// Invocation.
new Backbone.View({ manage: true });
```

If `manage` is set to `true`, **LayoutManager** will take over and manage all new View instances.

If `el` is set to `false`. **LayoutManager** will automatically call `setElement` on the children inside of all newly created View's.  This is true, unless you provide a value to `el` on a specific View.

#### `setupView(views, options)` ####

Accepts a single View or an array of Views.  This method will modify a `Backbone.View` to work with LayoutManager.  This is a manual method to do it instead of passing `manage: true` to `configure`.

``` javascript
// Create a normal View.
var MyView = Backbone.View.extend({});

// Initialize an instance.
var myView = new MyView();

// Give it superpowers.
Backbone.Layout.setupView(myView);
```