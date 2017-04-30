### Next

* Get resolution on these two core GopherJS issues:
  * https://github.com/gopherjs/gopherjs/issues/617 - tighten up semantics of `$internalize`
  * https://github.com/gopherjs/gopherjs/issues/186 - truly minimal JS output
  * https://github.com/gopherjs/gopherjs/issues/236 - for `*js.Object`-special struct types, auto-initialise the underlying `*js.Object` so that we can avoid the need for [proxy types](https://github.com/myitcv/react/blob/c336a0f015a717172fe23f04ac441b982c9252db/gen_PProps_reactGen.go#L16-L36)
* Contribute to https://github.com/tastejs/todomvc-app-template/
* Incorporate some ideas from http://reagent-project.github.io/
* A better pattern for inlining constant blocks of HTML within components. This ultimately needs to take the form of some changes within the compiler (a la JSX in TypeScript). Assuming we're not going to make any language changes, we would need to do this via something like `react.JSX(s string)` where the compiler ensures the `string` argument is a compile time constant (in this first instance, keep things simple), and then rewrites the AST to be the equivalent component constructor calls. In the short term, we could actually implement this at run time using https://godoc.org/golang.org/x/net/html and a reverse mapping from `js` tags to field names (and panic if there are problems)
* Support within `reactGen` for receiving a pointer to props in a constructor (effectively when props for a user-defined component are optional)
* Remove the _horrendous_ amounts of duplication in the examples showcase
* Document use of `github.com/cespare/reflex` to wrap `go generate`
* Put together a more comprehensive example that uses `stateGen`
* Add a third tab to the `examplesshowcase` that is a demonstration of the lifecycle of components (an outer and an inner component)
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