### Next

* Get resolution on these three core GopherJS issues:
  * https://github.com/gopherjs/gopherjs/issues/617 - tighten up semantics of `$internalize`
  * https://github.com/gopherjs/gopherjs/issues/186 - truly minimal JS output
  * https://github.com/gopherjs/gopherjs/issues/236 - for `*js.Object`-special struct types, auto-initialise the underlying `*js.Object` so that we can avoid the need for [proxy types](https://github.com/myitcv/react/blob/c336a0f015a717172fe23f04ac441b982c9252db/gen_PProps_reactGen.go#L16-L36)
* Contribute to https://github.com/tastejs/todomvc-app-template/
* Incorporate some ideas from http://reagent-project.github.io/
* Design a better pattern for inlining constant blocks of HTML: https://github.com/myitcv/react/issues/64
* Support within `reactGen` for receiving a pointer to props in a constructor (effectively when props for a user-defined component are optional)
* Remove the _horrendous_ amounts of duplication in the examples showcase
* Document use of `github.com/cespare/reflex` to wrap `go generate`
* Examples:
  * Using local storage
  * ...
* Add a another tab to the `examplesshowcase` that is a demonstration of the lifecycle of components (an outer and an inner component)
* Complete documentation of the code
* Complete `lint` of the code
* Complete definition of:
  * Intrinsic components and their props types (React props are subtly different to `honnef.co/go/js/dom`)
  * React types like `SyntheticEvent` etc
  * `CSS` type
* Further work on [code generator](https://github.com/myitcv/react/wiki/Code-generator-design)
* Extend `reactGen -init <template>` to understand more templates than simply `minimal`
* Reject any state or props types that are `*js.Object`-special until we are clear on the semantics of such types per https://github.com/gopherjs/gopherjs/issues/236
* When we are clear on the semantic of https://github.com/gopherjs/gopherjs/issues/236, remove/otherwise the [conversion methods](https://github.com/myitcv/gopherjs/blob/648bf1950ae20f0ad155e4faabc276252c7f3ff9/react/gen_DivProps_reactGen.go#L16-L36) we currently generate
* Ensure I have the proper license files included for React, Preact, https://github.com/simonwhitaker/github-fork-ribbon-css etc.
* Create a first cut of `reactVet` (and `reactLint`), a tool to statically catch correctness problems in GopherJS React applications
  * Ensure that arguments to `DangerouslyInnerHTML` are constant strings (similarly ensure this is the case for `react.JSX` or whatever solution comes out of the point above)
  * Include an example vet rule that errors on nested of `<p>` tags (for example)

### MaybeNext

* [React Native](https://facebook.github.io/react-native/) package and examples

### Unplanned

* Some form of JSX-like support; anything from a basic version which processes valid Go-code and generates helpers based on specially identified raw string literals, to the super advanced/hard compiler-level changes where `gopherjs` understands JSX-like code amongst regular Go code (clearly this then has an impact on other tools)