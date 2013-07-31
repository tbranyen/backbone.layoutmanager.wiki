This is a significant update compared to 0.8.  Lots of changes have been made to ensure a stable and consistent API.  High level changes are AMD support, batch rendering, and API reshaping.

* `render` now returns the View instance to maintain parity with other `Backbone.View` tutorials and plugins.
* `fetch` and `render` overrides have been renamed to `fetchTemplate` and `renderTemplate` respectively.
* New method `renderViews` which will only return nested Views and not the parent view, useful for top level layouts.
* Full on AMD support.  No more shimming necessary!
* Event bubbling has been removed.
* Batch rendering via jQuery collections has been added.  Check out the `htmlBatch` method.
* Named regions for selectors using the `section` object.
* Greatly refactored how the `async()` methods work.  This allows every method of the `render` lifecycle to be asynchronous and maintain the context of the View.

We will continue to upgrade and make changes along side the edge version of Backbone.  There is a very large structural change that is coming soon (removal of `View#options`).  We are working on refactoring LayoutManager to work with this change.