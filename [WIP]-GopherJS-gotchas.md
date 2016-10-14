A page to capture GopherJS Gotchas when developing `github.com/myitcv/gopherjs/react`. Will ultimately be contributed back to [the main gotchas wiki](https://github.com/gopherjs/gopherjs/wiki/JavaScript-Tips-and-Gotchas) in some form.

* `js` tags only work for `*js.Object` structs; this seems an unnecessary restriction, because the externalisation of any struct could benefit from this
* Need to document when to use a `*js.Object` struct vs not
* Internalisation of `*js.Object` struct field values should reflect zero values per [this comment](https://github.com/gopherjs/gopherjs/issues/236#issuecomment-252469404)
* Provide examples of when to use certain types, when not
* When would it ever make sense to have two "sides" to a `*js.Object`-struct?
* Need a version of `MakeWrapper` that does not expose the methods... i.e. just bouncing the Go object to and from Javascript world