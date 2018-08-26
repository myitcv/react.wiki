# PAGE HAS MOVED TO https://github.com/myitcv/x/blob/master/react/_doc/reactvet.md

`reactVet` is a vet program used to check the correctness of `myitcv.io/react`-based packages.

Like the `go` tool, it takes a list of packages as arguments:

```bash
reactVet ./...
```

If no packages are provided, the current directory is assumed as the package to test.