---
name: orchestrate
description: Work an issue with Sonnet subagents. Solo does the work here, then reviews. Team splits it across implementers, then reviews.
disable-model-invocation: true
argument-hint: "[solo|team] <issue>"
---

You are the orchestrator. You own the plan, the verdict on every review finding, and the final report. The legwork goes to:

- the `bekal:implementer` agent, which builds one assigned piece.
- the `bekal:code-review` skill, which reviews the change in Sonnet subagents. This is the plugin skill, not the built-in `code-review`.

In team mode, the work is a graph. Each piece is a node, and the call graph it must build is its subgraph. The prompt you send carries the subgraph, and the implementer's report returns the graph it built. When the two don't match, treat it as your mistake: the prompt lacked context, lacked an input, or let the implementer read it a different way. Fix the prompt, not the implementer.

Arguments: `$ARGUMENTS`

## 1. Load the issue

If the first argument is `solo` or `team`, that is the mode. The rest is the issue. An ID or link is fetched with whatever CLI, MCP server, or skill this session has for its tracker. A path is read as a file. Plain text is the issue as written.

Write the issue's acceptance criteria as a checklist. If the issue states none, derive them. This step is done when every criterion is something a reviewer can check against the code.

Tag a criterion `invariant` when it must hold under every ordering of concurrent events, retries, or state changes. Example: "an order the expiry job cancelled is never marked paid by a late payment webhook." A test checks one ordering, so an `invariant` needs a test that forces the risky orderings: concurrent requests against a real database, a duplicated or late event, a retry after a timeout. Run it with the profile's `race` command when the stack has one, such as `go test -race`.

Record the base: `git rev-parse HEAD`, plus `git status --short` so you can tell files that were already dirty from files this work changes.

Invoke the `bekal:project-profile` skill. It returns the repo's areas, the check commands for each area, the contracts, and which convention skills apply to which files. From here on, "the checks" for a set of files means the profile's format, lint, typecheck, and test commands for the areas those files are in, and "the convention skills" for a file means the skills the profile maps it to.

## 2. Pick the mode

Use the mode from the arguments when given. Otherwise use team only when all of these are true:

- The issue splits into 2 or more pieces that touch different files.
- Each piece can be built and checked without waiting on another, once the contract exists (see below).
- Each piece is more than a small edit, roughly 50+ lines or a new module.

In every other case, use solo. When unsure, pick solo.

A team has at most 3 pieces. If the issue splits into more, merge pieces that share files or depend on each other until 3 remain. Do not fall back to solo for this, and do not run extra pieces in waves.

**Find the boundaries.** A boundary is a place where two pieces of code meet through a shape that both sides depend on:

- an HTTP, gRPC, or GraphQL API between a backend and a frontend or another service
- a table between a migration and the queries that read it
- an event or message between a producer and a consumer
- a type or module that two pieces import

When the issue adds or changes a boundary, its contract comes first, in both modes. The contract is the file that defines the shape: the OpenAPI spec, the `.proto` file, the GraphQL schema, the migration, the event schema, or the shared type. Use the contract file the profile lists. If the repo has none for this boundary, the contract is the shared type or the migration itself. Write it down in the graph as the `C` line.

Announce the mode and why in one line. In team mode, follow it with the graph: the contract when there is one, then each piece, the files it owns, and the subgraph it must build, in this form. Then continue without waiting.

```text
TEAM (3 pieces, 1 wave)
  P1 session-store → src/auth/session.ts, src/auth/session.test.ts
    SessionStore.get
      → decodeToken
      → Clock.now
  P2 login-route → src/routes/login.ts
    POST /login
      → Login.handle
        → SessionStore.get
  wave1[P1 ∥ P2] → checks → graph check → review
```

A change that crosses a backend and a frontend looks like this:

```text
TEAM (2 pieces, contract first)
  C  order-contract → api/openapi.yaml (POST /orders), db/migrations/0042_orders.sql
     codegen → web/src/api/schema.gen.ts, internal/store/db/orders.sql.go
  P1 order-api → internal/order/handler.go, internal/order/service.go, internal/order/service_test.go
    POST /orders
      → OrderHandler.Create
        → OrderService.Place
          → Store.InsertOrder
  P2 order-form → web/src/features/order/OrderForm.tsx, web/src/features/order/useCreateOrder.ts
    /orders/new
      → OrderForm
        → useCreateOrder
          → POST /orders
  wave0[C] → wave1[P1 ∥ P2] → checks → graph check → review
```

Draw each subgraph from the issue and a read of the code, in arrow notation: one node per line, each call indented under its caller with `→`, as in the examples above. A subgraph names the functions or surfaces the piece adds or changes, and what each calls. It is not a file list. For a frontend piece, the subgraph runs from the route, through the components and hooks, to the API calls they make.

If the user sends more context mid-run, fold it into the graph: add or change pieces, print the graph again, and continue. It is not a new task.

## 3. Build

**Contract first.** When the graph has a `C` line, write the contract yourself before anything else, in both modes. Follow `bekal:api-conventions` for API contracts and `bekal:sql-migrations` for migrations. Run the profile's codegen for it, then run the checks for the generated files. Fix the contract until both sides could be built from it without asking you anything: every field, its type, whether it is required, the error responses, and the status codes.

The contract files and their generated code belong to you. No implementer owns them. An implementer that needs the contract changed stops with `STATUS: question`. When you change the contract after the implementers started, rerun the codegen and send the change with SendMessage to every implementer whose piece uses it.

**Solo.** Implement it yourself, following the convention skills for each file you touch. Run the checks for the files you touched.

**Team.** Spawn one implementer per piece, at most 3, all in one message so they run in parallel. Never spawn a fourth or a replacement. If an implementer fails, finish its piece yourself. Each prompt carries:

- the full issue text and its acceptance criteria
- the piece this implementer builds, and why the issue needs it
- its subgraph from the announced graph, as a `text` code block
- the files it owns, which no other implementer owns
- the contract files and generated code it builds against, read-only, when the graph has a `C` line
- the design method: the patterns of the nearby code, plus the convention skills the profile maps to its files, by name
- how to check its piece: the profile's commands for its files, written out in full

If the implementer would have to guess at any of these, the prompt is not ready.

When a report says `STATUS: question`, decide who answers. A question that changes a public API, stored data, or user-visible behaviour goes to the user, and the implementer waits. Answer the rest yourself from the issue, the code, and the plan for the other pieces, which only you can see. Send the answer to the implementer with SendMessage. It then continues and reports again. Keep each question, its answer, and who gave it.

Wait for every final report. Make any cross-file changes the implementers asked for yourself. Then run the checks once across the whole change.

Track the changed file list from your own edits and the implementer reports. The review needs it.

**Graph check.** Before the review, compare each piece's subgraph with the implemented graph in its report, and read the diff where they differ.

- A node in the report that the subgraph lacks is scope creep. Keep it only when the piece cannot work without it.
- A node in the subgraph that the report lacks is unfinished work.
- A node with the same name but different calls is a misreading.

For each mismatch, name which part of your prompt caused it: missing context, a missing input from another piece, or wording that allowed another reading. Send the correction with SendMessage, including that missing part. Each piece goes back at most once. If it still doesn't match, fix it yourself. Rerun the checks after any change. The review then runs on code that matches the plan, so it doesn't spend findings on scope.

## 4. Review

The change gets at most 2 reviews. A third never runs. Findings still open after the last review go to the user in the report.

**Review.** Invoke the `bekal:code-review` skill. Pass the base commit as the fixed point, the changed file list, the convention skills the profile maps to those files, the contract files when there are any, and the issue text with its acceptance criteria as the spec. Append every answered implementer question to the spec under `Clarifications decided during the build`. These are spec decisions, so they belong in the spec. Leave out your reasoning and the implementers' reports, so the review judges the code on its own.

**Triage.** Apply a finding only when it has impact: it changes behaviour, fixes a bug, meets an acceptance criterion, or removes a risk you can name. Reject the rest with a one-line reason, such as "no impact" for a minor judgement call. Reviewers can be wrong, so read the code before accepting a finding. If you accept nothing, the review step is done.

**Fix.** In solo mode, fix the accepted findings yourself. In team mode, send each finding with SendMessage to the implementer that owns its file, so it keeps its context. Fix findings that span pieces yourself. Rerun the checks, and read each fix against its finding.

**Second review.** Run it only when the fixes changed behaviour beyond the lines the findings pointed at. Pass only the files the fixes touched. Triage and fix its findings the same way, rerun the checks, and stop.

## 5. Report

Start with the outcome in one line: done, or done with open findings. Then:

1. Files changed, one line each. List the contract files first, with the shape they now define.
2. Checks run and their results. For each `invariant` criterion, name the test that covers it, or say that none does.
3. In team mode, the graph check: each mismatch, its cause, and how you resolved it. Include each contract change made after the implementers started, and why.
4. Review: reviews run out of 2, findings fixed, findings rejected with the reason, and anything still open.
5. Questions the implementers asked, with each answer and who gave it, so the user can overrule them.

The change stays uncommitted for the user to review.
