### Next

* Better document the examples in code
* `vet` and `lint` the code (component method variable names are all over the place for example)
* Solve various bugs:
  * `Timer` example blows up when we `http.Get` our Go source code for the examples
  * `Timer` example blows up when clicking different tab in `Examples` component
* Complete definition of:
  * Intrinsic components and their props types (React props are subtly different to `honnef.co/go/js/dom`)
  * React types like `SyntheticEvent` etc
* Write a code generator per https://github.com/myitcv/gopherjs/wiki/Code-generator-design
* Create a means by which a user can init a GopherJS React app
* Deal with https://github.com/myitcv/gopherjs/wiki/General-design#intrinsic-components when we have a solution to https://github.com/gopherjs/gopherjs/issues/236
* Encourage use of (generated) immutable types for state and props (using some variant of https://github.com/myitcv/immutable)
* Implement support for custom `ShouldComponentUpdate`
* Generate tables of contents for wikis

### MaybeNext

* [React Native](https://facebook.github.io/react-native/) package and examples

### Unplanned

* Some form of JSX-like support; anything from a basic version which processes valid Go-code and generates helpers based on specially identified raw string literals, to the super advanced/hard compiler-level changes where `gopherjs` understands JSX-like code amongst regular Go code (clearly this then has an impact on other tools)