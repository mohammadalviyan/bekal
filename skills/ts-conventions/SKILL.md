---
name: ts-conventions
description: TypeScript conventions for writing and reviewing TS code, backend or frontend. Use when reading, writing, or reviewing any .ts or .tsx file, tsconfig, or TS tests.
paths: ["**/*.ts", "**/*.tsx", "**/*.mts", "**/*.cts", "**/tsconfig*.json"]
---

# TypeScript conventions

The repo's own conventions win. Read the code around the change first, and follow its module style, error handling, schema library, and test runner even where they differ from the rules below. Apply these rules where the repo is silent. For UI code, also follow `bekal:frontend-conventions`.

## Types

- No `any`. Use `unknown` and narrow it. When a library forces `any`, contain it in one typed wrapper.
- No `as` casts to silence the compiler, and no non-null `!`. Narrow with a check the compiler can follow. The exception is a value the compiler cannot see, with a comment that says why it is safe.
- Validate data where it enters the program: HTTP bodies, query params, env vars, `localStorage`, files, and third-party responses. Use the repo's schema library (zod, valibot, yup, typebox) and infer the type from the schema, so the type and the check cannot drift apart.
- Model states that exclude each other as a discriminated union, not as several booleans. `{ status: "error"; error: E }` cannot also have `data`.
- End a `switch` over a union with an exhaustive check (`const _exhaustive: never = x`), so a new member fails the build.
- Use `readonly` and `as const` for data that should not change.
- Import types with `import type`.

## Errors and async

- Throw `Error` objects, never strings. Pass the original with `new Error("load order", { cause: err })` when you rethrow.
- Do not swallow errors. A `catch` either handles the error, rethrows it, or returns it as a typed result. An empty `catch` needs a comment.
- Every promise is awaited, returned, or explicitly discarded with `void`. A floating promise loses its error.
- Run independent async work with `Promise.all`, or `Promise.allSettled` when one failure must not cancel the rest. Use `for...of` with `await` only when the order matters.
- Pass an `AbortSignal` to fetches and long work that a caller can cancel, and give every outbound request a timeout.

## Values

- Use `??` for defaults when `0`, `""`, or `false` are valid values. `||` replaces them.
- Money is an integer in minor units or a decimal library value, never a float.
- Dates cross a process boundary as UTC ISO 8601 strings. Convert to local time only for display.
- Numbers above 2^53 (database bigints, some ids) travel as strings.

## Design

- Pass dependencies in as arguments or constructor parameters. No module-level mutable state.
- Keep framework code thin. Business rules live in plain functions that tests can call without the framework.
- No folder named `utils`, `helpers`, or `common` for new code. Name the module after what it provides.

## Tests

- Use the repo's runner (vitest, jest, node:test, bun test).
- Test behaviour through the module's exported functions.
- Fakes over deep mocks. A small object that implements the interface beats mocking every import.
- No snapshot tests for logic. Assert the values that matter.

## Checks before reporting done

Run the commands from the bekal profile for the area you touched. Without a profile, use the repo's `package.json` scripts, or:

```sh
tsc --noEmit
eslint <changed files>
prettier --check <changed files>
vitest run <changed test files>
```
