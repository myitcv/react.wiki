### `SetState(...)` updates `State()` synchronously

[`setState` in ReactJS](https://facebook.github.io/react/docs/react-component.html#setstate) is defined as follows:

```
void setState(
  function|object nextState,
  [function callback]
)
```
> _Performs a shallow merge of nextState into current state..._

> _`setState()` does not immediately mutate `this.state` but creates a pending state transition. Accessing `this.state` after calling this method can potentially return the existing value._

There are two significant differences to these semantics in `github.com/myitcv/gopherjs/react`:

* `SetState(...)` immediately reflects via `State()`
* There is no shallow merge as state is a struct value. Hence to only partially update state, you need only mutate a copy of the current value:

```go
type MyAppDef struct {
	ComponentDef
}

type MyAppState struct {
	name string
	age  int
}

// ...

func (p *MyAppDef) onNameChange(se *SyntheticEvent) {
	target := se.Target().(*dom.HTMLInputElement)

	ns := p.State()
	ns.name = target.Value

	p.SetState(ns)
}
```

### No requirement for `ShouldComponentUpdate()`

Both state and props are defined as struct types and struct values are used for current state or props. Hence we can generally rely on [comparison](https://golang.org/ref/spec#Comparison_operators) between new and old state/props values to determine whether or not a component should re-`Render`. 

In case either state or props struct types are defined with slice, map, and function fields (this is incidentally not advised, wiki on immutable values to follow), comparison between struct values cannot be used ([a simple example of this](https://play.golang.org/p/9JgaMsg4nV)). In this case you can define an `Equals` method:

```go
func (c TodoAppState) Equals(v TodoAppState) bool {
    // ...
}
```