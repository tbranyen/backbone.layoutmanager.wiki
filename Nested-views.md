There are many ways to work with a View hierarchy relationship.

*It's important to note here that all Layouts and managed Views are identical,
the only difference is semantics.*

## Setting/Replacing Views ##

The following method simply add the View's into the virtual hierarchy.  This
means that will not be visible until you render, which you need to do yourself.

### Using views object ###

Every View can have a `views` property which is an object that contains nested
Views.  This is a very declarative approach:

``` javascript
Backbone.Layout.extend({
  views: {
    "header": new HeaderView(),
    "section": new ContentView(),
    "footer": new FooterView()
  }
});
```

### Dynamically setting a single View ###

When you want to set a View or replace an existing View in a given selector,
you can use the `setView` method:

``` javascript
myLayout.setView("header", new HeaderView());
```

## Inserting Views ##

Inserting a single View is useful for rendering collections and injecting one
off modal-style Views.

Most useful when paired with `beforeRender`:

``` javascript
Backbone.View.extend({
  beforeRender: function() {
    this.collection.each(function() {
      this.insertView(new ListItemView());
    }, this);
  }
});
```
