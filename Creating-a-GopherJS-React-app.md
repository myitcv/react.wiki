### Init

_TBD - need a way to `init` a GopherJS React project_

For now, copy/paste/hack [the examples](https://github.com/myitcv/gopherjs/tree/master/react/examples) application.

### Writing components

_**TODO:** this is manual at the moment; [code-generation](https://github.com/myitcv/gopherjs/wiki/Code-generator-design) will slot in here_

The basic process:

```go
// 1. Declare a type that has (at least) an anonymous embedded react.ComponentDef 
// (it can have other fields)
type HelloMessageDef struct {
	ComponentDef
}

// 2. Optionally declare a props type
type HelloMessageProps struct {
	Name string
}

// 3. Optionally declare a state type
type HelloMessageState struct {
	count int
}
```

For examples see:

* [`HelloMessage`](https://github.com/myitcv/gopherjs/blob/master/react/examples/hellomessage/hello_message.go)
* [`Timer`](https://github.com/myitcv/gopherjs/blob/master/react/examples/timer/timer.go)
* [`TodoApp`](https://github.com/myitcv/gopherjs/blob/master/react/examples/todoapp/todo_app.go)
* [`MarkdownEditor`](https://github.com/myitcv/gopherjs/blob/master/react/examples/markdowneditor/markdown_editor.go)
* The [`Examples`](https://github.com/myitcv/gopherjs/blob/master/react/examples/examples.go) container component