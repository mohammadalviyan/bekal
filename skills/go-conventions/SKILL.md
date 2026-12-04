---
name: go-conventions
description: Go conventions for writing and reviewing Go code. Use when reading, writing, or reviewing any .go file, go.mod, or Go tests.
paths: ["**/*.go", "**/go.mod"]
---

# Go conventions

The repo's own conventions win. Read the code around the change first, and follow its error style, logger, test helpers, and package layout even where they differ from the rules below. Apply these rules where the repo is silent.

## Errors

- Return errors, do not panic. Panic only for programmer errors that make the program unusable at startup.
- Wrap with context when you pass an error up: `fmt.Errorf("load user %d: %w", id, err)`. Use lower case, no trailing punctuation, no "failed to".
- Handle an error once. Either log it or return it, never both.
- Compare with `errors.Is` and `errors.As`, never with `==` on wrapped errors or with string matching.
- Define sentinel errors (`var ErrNotFound = errors.New("not found")`) or error types only when callers branch on them.

## Context

- `ctx context.Context` is the first parameter of any function that does I/O, blocks, or calls something that does.
- Never store a context in a struct. Never pass `nil`. Use `context.TODO()` only as a marked gap.
- Every goroutine has a way to stop: a cancelled context, a closed channel, or a `sync.WaitGroup` the caller waits on.

## Design

- Accept interfaces, return concrete types. Define an interface in the package that uses it, with only the methods it calls.
- Keep the zero value useful where you can. Use constructors (`NewX`) when it can't be.
- No package named `util`, `common`, or `helpers`. Name the package after what it provides.
- Keep `main` thin: parse config, wire dependencies, call `run(ctx) error`, exit non-zero on error.
- Pass dependencies explicitly. No package-level mutable state, no `init()` that does I/O.

## Concurrency

- Protect shared state with one mechanism: a mutex or a channel owner. Keep the mutex next to the fields it guards.
- Prefer `errgroup.Group` over a hand-rolled `WaitGroup` plus error channel.
- Run tests that touch concurrency with `go test -race`.

## Tests

- Table-driven tests with `t.Run(tc.name, ...)` for cases that share a shape.
- Use `t.Helper()` in helpers, `t.Cleanup()` for teardown, `t.TempDir()` for files.
- Test behaviour through the package's exported API. Use `package x_test` when the test needs no internals.
- Fakes over mocks: a small struct that implements the interface beats a mocking framework.

## Checks before reporting done

Run the commands from the bekal profile for the area you touched. Without a profile, use the repo's own make targets, or these for the packages you touched:

```sh
gofmt -l .
go vet ./...
go test ./...
```

Add `golangci-lint run` when the repo has a `.golangci.yml`.
