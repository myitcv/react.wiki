### Live Examples

* [Examples Showcase](http://blog.myitcv.org.uk/gopherjs_examples_sites/examplesshowcase/) - contains all the following examples (found in `github.com/myitcv/gopherjs/react/examples/...`)
* [`hellomessage.HelloMessage`](http://blog.myitcv.org.uk/gopherjs_examples_sites/hellomessage/) (_standalone_) - demonstrates the simple use of a Props type
* [`timer.Timer`](http://blog.myitcv.org.uk/gopherjs_examples_sites/timer/) (_standalone_) - demonstrates the use of a State type
* [`todoapp.TodoApp`](http://blog.myitcv.org.uk/gopherjs_examples_sites/todoapp/) (_standalone_) - demonstrates the use of state and event handling, but also the problems of having a non-comparable state struct type
* [`immtodoapp.TodoApp`](http://blog.myitcv.org.uk/gopherjs_examples_sites/immtodoapp/) (_standalone_) - a reimplementation of `todoapp.TodoApp` using immutable data structures
* [`markdowneditor.MarkdownEditor`](http://blog.myitcv.org.uk/gopherjs_examples_sites/markdowneditor/) (_standalone_) - demonstrates the use of an external Javascript library.

Each of these examples are separate web applications, the source for which can be found [here](https://github.com/myitcv/gopherjs/tree/master/sites).

The sites use various example components that can be found in sub directories beneath [here](https://github.com/myitcv/gopherjs/tree/master/react/examples).

### Get examples working locally

Requires:

* A working [Go](https://golang.org/dl/) installation (at least `1.7`)

First:




```bash
go get -u github.com/myitcv/gopherjs/react/examples

# amend GOPATH and PATH to use the vendored code
export GOPATH="$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/_vendor:$GOPATH"
export PATH="$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/_vendor/bin:$PATH"

go install github.com/gopherjs/gopherjs

cd "$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/sites"

gopherjs serve
```

Each of the sites under [`sites/`](https://github.com/myitcv/gopherjs/tree/master/sites) are now available: 

* [http://localhost:8080/github.com/myitcv/gopherjs/sites/examplesshowcase/](http://localhost:8080/github.com/myitcv/gopherjs/sites/examplesshowcase/)
* [http://localhost:8080/github.com/myitcv/gopherjs/sites/hellomessage/](http://localhost:8080/github.com/myitcv/gopherjs/sites/hellomessage/)
* [http://localhost:8080/github.com/myitcv/gopherjs/sites/timer/](http://localhost:8080/github.com/myitcv/gopherjs/sites/timer/)
* [http://localhost:8080/github.com/myitcv/gopherjs/sites/todoapp/](http://localhost:8080/github.com/myitcv/gopherjs/sites/todoapp/)
* [http://localhost:8080/github.com/myitcv/gopherjs/sites/immtodoapp/](http://localhost:8080/github.com/myitcv/gopherjs/sites/immtodoapp/)
* [http://localhost:8080/github.com/myitcv/gopherjs/sites/markdowneditor/](http://localhost:8080/github.com/myitcv/gopherjs/sites/markdowneditor/)


### Creating a GopherJS React application

See [here](https://github.com/myitcv/gopherjs/wiki/Creating-a-GopherJS-React-app)