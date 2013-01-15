One of the best parts about **LayoutManager** is working with the super
flexible sync/async friendly `fetch` and `render` overridable methods.

## Fetching ##

There are several ways of loading your templates.  If you can, try to abstract
as much into the `fetch` method to make your `template` properties lean and
descriptive.

### Script tag hack ###

Out of the box **LayoutManager** has defaults in place to easily fetch
templates from script tags containing template contents.

If this is slightly confusing, check out the [[Overview]] section for more
information on how these work.

``` html
<script type="template" id="my-template">
  Hi <%= name %>!
</script>
```

You can now use this template easily by doing:

``` javascript
Backbone.Layout.extend({
  template: "#my-template"
});
```

This is not recommended for production applications.  Check out the recommended
best practices below for more information on alternative methods.

### How template is passed to fetch ###

When the template property is not `null`, `undefined`, or a `function` it will
be passed to a configurable method `fetch`.  You can read more about this in
[[Methods]].

If the template is not a string, it will be passed unchanged to `fetch`.  If
the template property is a string and you have a `prefix` property set, the
template will be prefixed with that properties value.

Path based string template example:

``` javascript
Backbone.Layout.extend({
  // Remember the prefix needs to have a trailing `/`.
  prefix: "/templates/", template: "my-template",

  // This method would be called with the `prefix` + `template`.
  fetch: function(path) {
    // Path would be `/templates/my-template` here.
  }
});
```

Selector based string template example:

``` javascript
Backbone.Layout.extend({
  // Remember the prefix needs to have a trailing `/`.
  prefix: "script#", template: "my-template",

  // This method would be called with the `prefix` + `template`.
  fetch: function(path) {
    // Path would be `script#my-template` here.
  }
});
```

### Pass in a template function ###

If you have access to the template function directly, perhaps through
RequireJS, or a global template namespace, you can directly assign it to the
template property.

``` javascript
// Assume `window.JST` is an object containing all your templates.
window.JST = {
  // Basic template demonstration.
  "some-template": _.template("<%= some template %>")
};

// Create a new Layout that uses the previously defined template function.
Backbone.Layout.extend({
  template: window.JST["some-template"]
});
```

### Recommended fetch implementation ###

The default implementation is not an ideal way of loading templates and we
highly recommend you explore other options, such as AJAX loading during
development and precompiling for production.

Here is an example:

``` javascript
Backbone.Layout.configure({
  // Set the prefix to where your templates live on the server, but keep in
  // mind that this prefix needs to match what your production paths will be.
  // Typically those are relative.  So we'll add the leading `/` in `fetch`.
  prefix: "templates/",

  // This method will check for prebuilt templates first and fall back to
  // loading in via AJAX.
  fetch: function(path) {
    // Check for a global JST object.  When you build your templates for
    // production, ensure they are all attached here.
    var JST = window.JST || {};

    // If the path exists in the object, use it instead of fetching remotely.
    if (JST[path]) {
      return JST[path];
    }

    // If it does not exist in the JST object, mark this function as
    // asynchronous.
    var done = this.async();
    
    // Fetch via jQuery's GET.  The third argument specifies the dataType.
    $.get(path, function(contents) {
      // Assuming you're using underscore templates, the compile step here is
      // `_.template`.
      done(_.template(contents));
    }, "text");
  }
});
```

## Serializing ##

When your template has been

### Function ###

### Object ###

## Rendering ##
