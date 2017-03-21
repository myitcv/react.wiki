### Next

* ~Create immutable data examples, using `github.com/myitcv/immutable`~ - done but not announced via [Changelog](https://github.com/myitcv/gopherjs/wiki/Changelog)
* Introduce Bootstrap React package (with elements like `<nav>` etc)
* Make the examples page three tabs: a) ReactJS examples, b) Immutable examples and c) a demonstration of the lifecycle of components (an outer and an inner component). This will require:
  * A state instance to control what tab we are on
  * Implementing a top level control that does all the Bootstrap business
  * Implementing based Bootstrap components like `<nav>`
* Complete documentation of the code
* ~Remove dependency on NodeJS~ - done but not announced via [Changelog](https://github.com/myitcv/gopherjs/wiki/Changelog)
* Complete `lint` of the code
* Complete definition of:
  * Intrinsic components and their props types (React props are subtly different to `honnef.co/go/js/dom`)
  * React types like `SyntheticEvent` etc
* Further work on [code generator](https://github.com/myitcv/gopherjs/wiki/Code-generator-design)
* Create a means by which a user can init a GopherJS React app
* Deal with https://github.com/myitcv/gopherjs/wiki/General-design#intrinsic-components when we have a solution to https://github.com/gopherjs/gopherjs/issues/236

### MaybeNext

* [React Native](https://facebook.github.io/react-native/) package and examples

### Unplanned

* Some form of JSX-like support; anything from a basic version which processes valid Go-code and generates helpers based on specially identified raw string literals, to the super advanced/hard compiler-level changes where `gopherjs` understands JSX-like code amongst regular Go code (clearly this then has an impact on other tools)