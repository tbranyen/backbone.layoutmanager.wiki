These methods pertain to Backbone.Layout and all managed Backbone.View instances (see `setupView`).

``` javascript
// Class methods only exist on Layout.
Backbone.Layout.configure({ el: false });

// You cannot do this.
Backbone.View.configure({ el: false });
```

## Instance ##

Use these methods on an instance of Backbone.Layout or managed Backbone.View.

__Quick access:__ `constructor` `getAllOptions` `getView` `getViews` `insertView` `insertViews` `removeView` `setView` `setViews` `remove` `render`

#### `constructor([options])` ####

This method contains the logic that allows Backbone.Layout to be automatically managed by **LayoutManager**.  When you initialize a new Layout, the constructor will call `setupView` to manage and then call the default Backbone.View constructor.

``` javascript
// Create a new Backbone.Layout, this calls the constructor automatically.s
var myLayout = new Backbone.Layout();

// Optionally with options.
var myLayout = new Backbone.Layout({ template: "someTemplate" });
```

#### `getAllOptions()` ####

This method is a convenience function that attempts to merge all places that options can end up on into a single location.  For instance if you add an option during definition, the options end up on the instance.  If you define options during invocation, they end up in the instance `options` object.

``` javascript
var options = myLayout.getAllOptions();

// Get the template property no matter where it was set on myLayout.
options.template;
```

#### `getView([fn])` ####

This method will get a nested View from a Layout.  You have several ways of filtering the nested Views to get the exact View you are looking for.

##### Function #####

If you wish to do a complicated lookup for the View, you can pass a filter function.

``` javascript
// This will search through all nested Views and return the first with an active class.
var activeView = myLayout.getView(function(nestedView) {
  // Find the first item that matches the condition.
  if (nestedView.$el.is(".active")) {
    return nestedView;
  }
});
```

##### String #####

If you are just looking for the View that matches a selector you can pass the string selector instead.

``` javascript
// Find the nested View set into the sidebar class.
myLayout.getView(".sidebar");
```

##### Object #####

If you are looking for a View, but only know a specific property on it, you can pass an object that contains the key and value to make a match.  This is most commonly used when you have a model and want to find the View that has rendered that model so you can do something to it.

``` javascript
// Remove the View that rendered someModel.
myLayout.getView({ model: someModel }).remove();
```

#### `getViews([fn])` ####

Internally `getView` calls this method and then only returns the first result.  This method will always return a wrapped underscore array even if only a single View is found.  It is wrapped so you can chain off it with underscore array methods.

``` javascript
// Remove all nested Views in the users class.
myLayout.getViews(".users").each(function(nestedView) {
  nestedView.remove();
});

// If you want a JavaScript array, call value().
var nestedUserViews = myLayout.getViews(".users").value();
```

#### `insertView` ####

#### `insertViews` ####

#### `removeView([fn])` ####

This method accepts the same arguments you can pass to `getView`.  Internally it passes that value to `getViews`.  It then iterates over the Views found and internally does the equivalent to `remove`, except it will not call the original Backbone.View `remove`.

#### `setView` ####

#### `setViews` ####

#### `remove()` ####

This method will call `cleanViews` and will internally remove the parent association (allowing garbage collection).  After calling those methods it will call the default Backbone.View `remove` method.

#### `render()` ####

Unlike the traditional Backbone View where you must provide your own custom render method, **LayoutManager** provides this for you.  You can configure the rendering process by providing a custom `render` method.  This is explained in the [[Configuration]] documentation.

The return value of a `render` call is a deferred.  You can get at the original View, by accessing the `view` property on that deferred object.  The context of all resolved functions is the View itself.

``` javascript
// Wait until myLayout has finished rendering internally before
// attaching to the page.
myLayout.render().done(function() {
  this.$el.appendTo("body");
});

// Render and then append to the page, if render is async 
// (fetching templates/async rendering) it will append into 
// the page first.
myLayout.render();
myLayout.$el.appendTo("body");

// Do the above in one line.
myLayout.render().view.$el.appendTo("body");
```

## Class ##

Use these methods, when you are augmenting **LayoutManager** or an arbitrary View.

__Quick access:__ [`cache`](#cache) `cleanViews` `configure` `setupView`

#### <a name="cache">`cache(path, [contents])`</a> ####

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

* `manage` is set to `true`, **LayoutManager** will take over and manage all new View instances.
* `el` is set to `false`. **LayoutManager** will automatically call `setElement` on the children inside of all newly created View's, unless you provide a value to `el` on a specific View.

#### `setupView(views, [options])` ####

Accepts a single View or an array of Views and optionally an `options` object.  These options are the same that you would pass when creating a new View.  This method will modify a `Backbone.View` to work with **LayoutManager**.  This is a manual method to do it instead of passing `manage: true` to `configure`.

``` javascript
// Create a normal View.
var MyView = Backbone.View.extend({});

// Initialize an instance.
var myView = new MyView();

// Give it superpowers.
Backbone.Layout.setupView(myView);
```