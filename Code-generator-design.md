Need to:

1. work out how we tell the code generator that a particular prop and state type corresponds to a component
2. related to point 1, work out how we handle the zero-value state case
3. work out whether we support some sort of `Init` function then code-generate the `New*` function for a component?
4. prevent state and props types from being `*js.Object`-special
