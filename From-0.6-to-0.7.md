There have been a few small "breaking" changes that have been made to create a more unified and sane API.  You should have to change relatively little to gain the benefits from this release.  Please ask all questions in the comment area below and not open new issues.

* All `render` calls that previously took a function as a callback argument, should now be changed to `render().done` or `render().then` check out http://api.jquery.com/category/deferred-object/ for more information.
* Inside the `LayoutManager.configure` object, change the `paths` Object to `prefix` which is a single String property pointing to where your templates live.
* The above change may cause you to change your `template` properties for `Layouts`.
* If you were using `swapLayout` you can patch it back in, but it's removed due to lack of use case.

Every other change should be compatible with your existing implementation.
