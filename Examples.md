### Live Examples

* [Examples Showcase](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/examplesshowcase/) - contains all the following examples (found in `github.com/myitcv/gopherjs/react/examples/...`)
* [`hellomessage.HelloMessage`](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/hellomessage/) (_standalone_) - demonstrates the simple use of a Props type
* [`timer.Timer`](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/timer/) (_standalone_) - demonstrates the use of a State type
* [`todoapp.TodoApp`](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/todoapp/) (_standalone_) - demonstrates the use of state and event handling, but also the problems of having a non-comparable state struct type
* [`immtodoapp.TodoApp`](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/immtodoapp/) (_standalone_) - a reimplementation of `todoapp.TodoApp` using immutable data structures
* [`markdowneditor.MarkdownEditor`](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/markdowneditor/) (_standalone_) - demonstrates the use of an external Javascript library.

Each of these examples are separate web applications, the source for which can be found [here](https://github.com/myitcv/gopherjs/tree/master/sites).

The sites use various example components that can be found in sub directories beneath [here](https://github.com/myitcv/gopherjs/tree/master/react/examples).

### Get examples working locally

Requires:

* A working [Go](https://golang.org/dl/) installation (at least `1.7`)
* [NodeJS](https://nodejs.org/en/) (tested with v6.6.0)

First:




```bash
go get -u github.com/myitcv/gopherjs/react/examples

# amend GOPATH and PATH to use the vendored code
export GOPATH="$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/_vendor:$GOPATH"
export PATH="$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/_vendor/bin:$PATH"

go install github.com/gopherjs/gopherjs

cd "$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/sites"
```

Each of the sites under [`sites/`](https://github.com/myitcv/gopherjs/tree/master/sites) can be run up locally. Let us assume we want to run the `examplesshowcase` web app:


```bash
# examplesshowcase

cd examplesshowcase
npm install
gopherjs serve
```

Now navigate to [http://localhost:8080/github.com/myitcv/gopherjs/sites/examplesshowcase/](http://localhost:8080/github.com/myitcv/gopherjs/sites/examplesshowcase/) (clearly substitue `examplesshowcase` for the site you want to run)

### More details

The components defined as part of this correspond (quite closely) to the [React homepage examples](https://facebook.github.io/react/):

* [`HelloMessage`](https://github.com/myitcv/gopherjs/blob/master/react/examples/hellomessage/hello_message.go)
* [`Timer`](https://github.com/myitcv/gopherjs/blob/master/react/examples/timer/timer.go)
* [`TodoApp`](https://github.com/myitcv/gopherjs/blob/master/react/examples/todoapp/todo_app.go) (and the [immutable reimplementation](https://github.com/myitcv/gopherjs/blob/master/react/examples/immtodoapp/todo_app.go))
* [`MarkdownEditor`](https://github.com/myitcv/gopherjs/blob/master/react/examples/markdowneditor/markdown_editor.go)

The [`Examples`](https://github.com/myitcv/gopherjs/blob/master/react/examples/examples.go) container component is a simple wrapper for showcasing the above examples.


### Creating a GopherJS React application

See [here](https://github.com/myitcv/gopherjs/wiki/Creating-a-GopherJS-React-app)