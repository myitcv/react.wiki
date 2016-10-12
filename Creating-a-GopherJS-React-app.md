### Init

_TBD - need a way to `init` a GopherJS React project_

For now, copy/paste/hack [the examples](https://github.com/myitcv/gopherjs/tree/master/react/examples) application.

### Writing components

_**TODO:** this is manual at the moment; [code-generation](https://github.com/myitcv/gopherjs/wiki/Code-generator-design) will slot in here_

The basic process, assuming we want to create a variant on the `HelloMessage` component:

```go
// File: hello_message.go

// Step 1
// Declare a type that has (at least) an anonymous embedded react.ComponentDef 
// (it can have other fields)

type HelloMessageDef struct {
	react.ComponentDef
}

// Step 2
// Optionally declare a props type

type HelloMessageProps struct {
	Name string
}

// Step 3
// Optionally declare a state type

type HelloMessageState struct {
	count int
}

// Step 4
// Declare a function to create instances of the component. If your component
// requires props to be specified, add this to the function signature. If the 
// props are optional, use a props pointer type.
//  
// This function also needs to make a call to react.BlessElement

func HelloMessage(p HelloMessageProps) *HelloMessageDef {
	res := &HelloMessageDef{}

	react.BlessElement(res, p)

	return res
}

// Step 5
// Define a Render method on the component's pointer type

func (r *HelloMessageDef) Render() Element {
	return Div(nil,
		S("Hello "+r.Props().Name),
	)
}
```

Now we need to do some work by hand that will ultimately be handled by a code generator

```go
// File: gen_hello_message.go

// this is written by hand for now

// Step 6
// If you defined a props type, write a type-specific version of the 
// `Props` method on the component's pointer type receiver

func (p *HelloMessageDef) Props() HelloMessageProps {
	uprops := p.ComponentDef.Props()
	return uprops.(HelloMessageProps)
}

// Step 7
// If you defined a state type, define type-specific `SetState` and `State`
// methods, and make your state type implement the `react.State` interface
// with a non-pointer receiver

func (p *HelloMessageDef) SetState(s HelloMessageState) {
	p.ComponentDef.SetState(s)
}

func (p *HelloMessageDef) State() HelloMessageState {
	return p.ComponentDef.State().(HelloMessageState)
}

var _ react.State = HelloMessageState{}

func (p HelloMessageState) IsState() {}
```

At this point you should be good to go.

You can now optionally implement:

* `ComponentWillMount()`
* `ComponentDidMount()`
* `ComponentWillReceiveProps(...)` (requires hand-spun "generated" code, see `gen_*.go` files)
* `GetInitialState() ...` (requires hand-spun "generated" code, see `gen_*.go` files)
* `ComponentWillUnmount()`

See the examples for instances of these methods:

* [`HelloMessage`](https://github.com/myitcv/gopherjs/blob/master/react/examples/hellomessage/hello_message.go)
* [`Timer`](https://github.com/myitcv/gopherjs/blob/master/react/examples/timer/timer.go)
* [`TodoApp`](https://github.com/myitcv/gopherjs/blob/master/react/examples/todoapp/todo_app.go)
* [`MarkdownEditor`](https://github.com/myitcv/gopherjs/blob/master/react/examples/markdowneditor/markdown_editor.go)
* The [`Examples`](https://github.com/myitcv/gopherjs/blob/master/react/examples/examples.go) container component