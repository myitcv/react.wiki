### [2017-03-15](https://github.com/myitcv/gopherjs/tree/9fe41b550ac2299624ad50aa0e90b446b198e772) - a spring in my step

* Generated files now contain comments consistent with https://github.com/golang/go/issues/13560#issuecomment-277804473
* Initial cut of an example component, `immtodoapp.TodoApp`, that uses `github.com/myitcv/immutable` to generate immutable data structures. `Examples` component also re-written to be immutable-based
* Separated example "sites" (i.e. web apps) from the components themselves. This is now reflected in the [Examples](https://github.com/myitcv/gopherjs/wiki/Examples) wiki. Also makes it easier to copy/paste/hack any of the sites and the example components they reference.
* Tidy up `_vendor` directory

### [2017-03-14](https://github.com/myitcv/gopherjs/tree/c19b110f5f7b154dd37d753b44f485146fa417f7) - spring clean

* Code cleanup and various bug fixes
* All the [examples](https://github.com/myitcv/gopherjs/tree/master/react/examples) updated to latest best practice; updated the [live examples site](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/)
* More code-level documentation, `go doc`-level comment updates, wiki updates (including improved instructions on [getting the examples running locally](https://github.com/myitcv/gopherjs/wiki/Examples))
* Initial cut of `reactGen`, a `go generate` tool to help with component development - see [Creating a GopherJS React App](https://github.com/myitcv/gopherjs/wiki/Creating-a-GopherJS-React-app)
* Support for `ComponentWillReceiveProps` lifecycle events
* **Breaking change**: synchronous `SetState(...)` (with respect to `State()`) - see [Gotchas](https://github.com/myitcv/gopherjs/wiki/Gotchas)
* Support for `Equals` methods on state and props types - see [Gotchas](https://github.com/myitcv/gopherjs/wiki/Gotchas) 

### [2016-10-16](https://github.com/myitcv/gopherjs/tree/2944fcd25f18439d6e7db90ff71e703cd2faabe7) - Initial Release

* Initial cut of React bindings demonstrated via examples that mirror the [React JS](https://facebook.github.io/react/) homepage examples
* The beginnings of a wiki, some examples
* No real code-level documentation

---

### WIP - Next "release"

Written based on [this diff](https://github.com/myitcv/gopherjs/compare/9fe41b550ac2299624ad50aa0e90b446b198e772...master)

* Fixed docs around use of `gopherjs serve`
* Examples now hosted via Github Pages
* `<span>` HTML element added
* Proper package docs so that snippets in on https://godoc.org/ are sane
* Remove dependency on NodeJS
* Fix `.gitattributes` of project for proper detection of language etc.
* Bundle React by default (with `debug` build tag allowing the inclusion of the non-minified React `.js` files)
* Initial cut of `stateGen`, a `go generate` program that helps with the creation of state trees for GopherJS React applications
* Fixed bug whereby [`Render` was unconditionally called](https://github.com/myitcv/gopherjs/pull/34) for state-only components when re-rendered by their parent components