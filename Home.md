### About

[`myitcv.io/react`](https://godoc.org/myitcv.io/react) is a set of [GopherJS](http://www.gopherjs.org/) bindings for Facebook's [React](https://facebook.github.io/react/), a Javascript library for building user interfaces.

```
go get -u myitcv.io/react
```

See the [Changelog](https://github.com/myitcv/react/wiki/Changelog) for notices of significant updates.

### React 16

As of [b382bf4b89b3dcaa3e64eef8547f4abc02f81c7b](https://github.com/myitcv/react/commit/b382bf4b89b3dcaa3e64eef8547f4abc02f81c7b) `myitcv.io/react` bundles React 16.

For React 15, please use the `react_15` branch.

### Current state

* All key aspects of React are covered in these bindings
* You can create a GopherJS React-based web app, write components, run and distribute your web app
* GopherJS React components can be integrated with existing React applications, or vice versa
* Examples to get you started, and `reactGen -init` to create a skeleton web app
* Beta; API surface _may_ change

Please [raise issues](https://github.com/myitcv/react/issues) if you find problems

### Links

For consumers of the package:

* [Examples](https://github.com/myitcv/react/wiki/Examples)
* [Creating a GopherJS React app](https://github.com/myitcv/react/wiki/Creating-a-GopherJS-React-app)
* [Golang UK talk: _"Creating interactive frontend apps with GopherJS and React."_](https://youtu.be/emoUiK-GHkE)
 ([slides](http://blog.myitcv.io/gopherjs_examples_sites/present/?url=https://raw.githubusercontent.com/myitcv/react/master/_talks/2017/golang_uk.slide&hideAddressBar=true))
* [Gotchas](https://github.com/myitcv/react/wiki/Gotchas) (including significant differences to the React API)
* [Comparison with existing GopherJS React bindings and related work](https://github.com/myitcv/react/wiki/Comparison-with-existing-GopherJS-React-bindings-and-related-work)

For developers of this package:

* [General design](https://github.com/myitcv/react/wiki/General-design) - random thoughts about the design of this package
* [Code generator design](https://github.com/myitcv/react/wiki/Code-generator-design) - brainstorming the workings of the code generation step
* [TODO](https://github.com/myitcv/react/wiki/TODO) - a rough list of things to work on next

### Credits

With thanks to the following for their previous work on GopherJS and related projects:

* [@neelance](https://github.com/neelance)
* [@shurcooL](https://github.com/shurcooL)
* [@dominikh](https://github.com/dominikh)
* [@mpl](https://github.com/mpl)
* [@johanbrandhorst](https://github.com/johanbrandhorst) - in particular see Johan's [work on using a gRPC backend](https://github.com/johanbrandhorst/grpcweb-example)