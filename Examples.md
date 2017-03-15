A fully-working GopherJS React application can be found [here](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/), the source of which can be found [here](https://github.com/myitcv/gopherjs/tree/master/react/examples)

_I will try to maintain the live version `@master` of these examples_

[Examples Showcase](http://github.com.myitcv.gopherjs.react.examples.s3-website-eu-west-1.amazonaws.com/examplesshowcase/)

### Get it working locally

Requires:

* A working [Go 1.7.x](https://golang.org/dl/) installation
* [NodeJS](https://nodejs.org/en/) (tested with v6.6.0)

```bash
go get -u github.com/myitcv/gopherjs/react/examples

# amend GOPATH and PATH to use the vendored code
export GOPATH="$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/_vendor:$GOPATH"
export PATH="$(go list -f '{{.Dir}}' github.com/myitcv/gopherjs)/_vendor/bin:$PATH"

cd $(go list -f '{{.Dir}}' github.com/myitcv/gopherjs/react/examples)
npm install
go install github.com/gopherjs/gopherjs
gopherjs serve -w
```

Now navigate to [http://localhost:8080/github.com/myitcv/gopherjs/react/examples/](http://localhost:8080/github.com/myitcv/gopherjs/react/examples/)

### More details

The components defined as part of this correspond (quite closely) to the [React homepage examples](https://facebook.github.io/react/):

* [`HelloMessage`](https://github.com/myitcv/gopherjs/blob/master/react/examples/hellomessage/hello_message.go)
* [`Timer`](https://github.com/myitcv/gopherjs/blob/master/react/examples/timer/timer.go)
* [`TodoApp`](https://github.com/myitcv/gopherjs/blob/master/react/examples/todoapp/todo_app.go)
* [`MarkdownEditor`](https://github.com/myitcv/gopherjs/blob/master/react/examples/markdowneditor/markdown_editor.go)

The [`Examples`](https://github.com/myitcv/gopherjs/blob/master/react/examples/examples.go) container component is a simple wrapper for showcasing the above examples.


### Creating a GopherJS React application

See [here](https://github.com/myitcv/gopherjs/wiki/Creating-a-GopherJS-React-app)