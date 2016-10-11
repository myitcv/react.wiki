### `SetState(...)` does not merge

[`setState` in ReactJS](https://facebook.github.io/react/docs/component-api.html#setstate) is defined as follows:

```
void setState(
  function|object nextState,
  [function callback]
)
```

It performs a shallow merge of nextState into current state.

In `gopherjs/react`, no merging is done as state is a struct value (i.e. it is defined in terms of structs). Hence to only partially update state, you need to take the current value into account:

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