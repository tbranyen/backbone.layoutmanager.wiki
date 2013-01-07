There are several ways to configure Layouts and managed Views.

### Options ###

There are a number of options you may wish to specify depending on how you wish
to use **LayoutManager**.

### Global ###

To configure at a global level, start with the configure call:

``` javascript
Backbone.Layout.configure({

});
```

From here you specify global values that will appear in `options` for all
Views (managed by **LayoutManager**).


### Definition ###

### Instance ###

### Defaults ###

There are several predefined defaults that you may wish to change depending on
your setup.

__Quick access__: [`prefix`](#prefix) [`deferred`](#deferred) [`fetch`](#fetch)
[`partial`](#partial) [`html`](#html) [`insert`](#insert) [`when`](#when)
[`render`](#render) [`contains`](#contains)

#### <a name="prefix">`prefix`</a> ####

A string value that will be prefixed to the `template` property of all
managed Views when `fetch` is called.

``` javascript
prefix: ""
```

#### <a name="deferred">`deferred`</a> ####
Uses jQuery deferreds for internal operation, this may be overridden to use
a different Promises/A compliant deferred.

``` javascript
deferred: function() {
  return $.Deferred();
}
```

#### <a name="fetch">`fetch(path)`</a> ####
Uses jQuery to find a selector and returns its `innerHTML` content as a string
or template function (either works).

``` javascript
fetch: function(path) {
  return _.template($(path).html());
}
```

#### <a name="partial">`partial(root, name, $el, [insert])`</a> ####
Uses jQuery to find the View's location and inserts the rendered
element there.  The append property determines if the View should
append, defaults to replace via innerHTML.

``` javascript
partial: function(root, name, el, append) {
  // If no selector is specified, assume the parent should be added to.
  var $root = name ? $(root).find(name) : $(root);

  // If no root found, return false
  if (!$root.length) {
    return false;
  }

  // Use the append method if append argument is true.
  this[append ? "append" : "html"]($root, el);

  // If successfully added, return true
  return true;
}
```

#### <a name="html">`html($root, content)`</a> ####
Override this with a custom HTML method, passed a root element and an
element to replace the innerHTML with.

``` javascript
html: function(root, el) {
  $(root).html(el);
}
```

#### <a name="insert">`insert($root, $el)`</a> ####
Very similar to HTML except this one will appendChild.

``` javascript
append: function(root, el) {
  $(root).append(el);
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
variable.

``` javascript
render: function(template, context) {
  return template(context);
}
```

#### <a name="contains">`contains(parent, child)`</a> ####

