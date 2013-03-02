There are several ways to configure Layouts and managed Views.

### Options ###

There are a number of options you may wish to specify depending on how you wish
to use **LayoutManager**.

### Global ###

To configure at a global level, start with the configure call:

``` javascript
Backbone.Layout.configure({
  // Put options here.
});
```

From here you specify global values that will appear in `options` for all
Views (managed by **LayoutManager**).

### Definition ###

Useful for when you want options to exist for all instances created on a
specific View.

``` javascript
Backbone.Layout.extend({
  // Put options here.
});
```

### Instance ###

Lastly, you can specify options while creating a new instance, which can be
very handle for on-the-fly Views.

``` javascript
new Backbone.Layout({ /* Put options here. */ });
```

### Properties and methods ###

There are several predefined defaults that you may wish to change depending on
your setup.

__Quick access__: [`prefix`](#prefix) [`manage`](#manage) [`el`](#el)
[`deferred`](#deferred) [`fetch`](#fetch) [`partial`](#partial) [`html`](#html)
[`insert`](#insert) [`when`](#when) [`render`](#render) [`contains`](#contains)

#### <a name="prefix">`prefix`</a> ####

A string value that will be prefixed to the `template` property of all managed
Views when `fetch` is called.  You should always end with a trailing `/`.

__Default:__

``` javascript
prefix: ""
```

__Example:__

``` javascript
prefix: "app/templates/"
```

#### <a name="manage">`manage`</a> ####

A boolean value that determines if `setupView` should be called automatically
for the Backbone.View.  This is really useful to treat Views as Layouts.

__Example:__

``` javascript
manage: true
```

#### <a name="prefix">`el`</a> ####

A boolean value that determines if the View's element should derive from the
template or the View.  If you set to `false`, the View's internal `el` will be
set to the template.

__Example:__

``` javascript
el: false
```

#### <a name="deferred">`deferred`</a> ####
Uses jQuery deferreds for internal operation and the return value for `render`.

__Default:__

``` javascript
deferred: function() {
  return $.Deferred();
}
```

__Example:__

``` javascript
deferred: function() {
  return _.Deferred();
}
```

#### <a name="fetch">`fetch(path)`</a> ####
Uses jQuery to find a selector and returns its `innerHTML` content as a
template function.  This method may be asynchronous.

__Default:__

``` javascript
fetch: function(path) {
  return _.template($(path).html());
}
```

__Example:__

``` javascript
fetch: function(path) {
  // To put this method into async-mode, simply call `async` and store the
  // return value (callback function).
  var done = this.async();

  // Asynchronously fetch the path in `template` and compile the contents
  // into a template.
  $.get(path, function(contents) {
    // Call the asynchronous callback with the function.
    done(_.template(contents));
  }, "text");
}
```

#### <a name="partial">`partial($root, $el, rentManager, manager)`</a> ####
Uses jQuery to find the View's location and inserts the rendered element there.
Use the `manager` object to determine if the View is in `insert` mode, and if
so, the View should be inserted instead of replacing the parent's contents.
Defaults to replace via `innerHTML`.  The `rentManager` argument refers to the
root's `__manager__` object.  You can detect if the View is being inserted into
a View that's managing it's own element, in which case you'd want `filter`
instead of `find`.

You should typically not need to override this method.

__Default:__

``` javascript
partial: function($root, $el, rentManager, manager) {
  // If selector is specified, attempt to find it.
  if (manager.selector) {
    $root = $root[rentManager.noel ? "filter" : "find"](manager.selector);
  }

  // Use the insert method if insert argument is true.
  if (manager.insert) {
    this.insert($root, $el);
  } else {
    this.html($root, $el);
  }
}
```

#### <a name="html">`html($root, contents)`</a> ####
Override this with a custom HTML method, passed a root jQuery collection and an
contents (may be a DOM Element or a String) to replace the `innerHTML` with.

__Default:__

``` javascript
html: function($root, contents) {
  $root.html(content);
}
```

#### <a name="insert">`insert($root, $el)`</a> ####
Very similar to HTML except this one will appendChild and only every receives
jQuery collections.

__Default:__

``` javascript
append: function($root, $el) {
  $root.append($el);
}
```

#### <a name="when">`when(promises)`</a> ####
This function will trigger callbacks based on the success/failure of one or
more deferred objects.

``` javascript
when: function(promises) {
  return $.when.apply(null, promises);
}
```

#### <a name="render">`render(template, context)`</a> ####
Renders a template with the `Function` or `String` provided as the template
variable.  This method may be asynchronous.

__Default:__

``` javascript
render: function(template, context) {
  return template(context);
}
```

__Example:__

``` javascript
render: function(template, context) {
  // To put this method into async-mode, simply call `async` and store the
  // return value (callback function).
  var done = this.async();

  // Assuming the template function accepts the context object and a callback
  // function, this is how you would render the template.
  template(context, function(contents) {
    done(contents);
  });
}
```

#### <a name="contains">`contains(parent, child)`</a> ####

This method uses jQuery to determine if a child element exists in a parent
element.  This method will always received DOM Elements as arguments.

__Default:__

``` javascript
contains: function(parent, child) {
  return $.contains(parent, child);
}
```