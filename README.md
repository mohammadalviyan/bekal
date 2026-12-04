# bekal

Bekal: what you pack before you leave. A Claude Code plugin with my skills and
agent workflow, installed into every new project with two commands.

## Install

```sh
claude plugin marketplace add mohammadalviyan/bekal
claude plugin install bekal@bekal
```

Start a new session afterwards. The unslop hook fires at session start, so an
already-running session will not pick it up. To turn the plugin off, run
`/plugin` and disable it.

While developing, install from the local folder instead:

```sh
claude plugin marketplace add ./path/to/bekal
claude plugin install bekal@bekal
```

After editing a skill, run `claude plugin marketplace update bekal`, then
`/plugin` to update, and start a new session.

## Layout

```
.claude-plugin/plugin.json       plugin identity
.claude-plugin/marketplace.json  this repo is also its own marketplace
skills/<name>/SKILL.md           one folder per skill
agents/<name>.md                 subagents
hooks/hooks.json                 hooks, loaded automatically
```

Everything in the plugin is namespaced: call skills and agents as
`bekal:<name>`, for example `/bekal:code-review`.

## Skills

- **orchestrate** `/bekal:orchestrate [solo|team] <issue>`. Solo does the work
  in the main session, then reviews it. Team splits the issue across up to 3
  Sonnet implementers (`agents/implementer.md`), each with its own files and a
  call graph to build, compares the graph each one reports with the plan, then
  reviews. When the issue crosses a boundary (an API between backend and
  frontend, a table, an event, a shared type), the orchestrator writes the
  contract and runs its codegen first, and the implementers build both sides
  against it. Reviews run through `code-review`, at most twice, and only
  findings with impact get applied. Changes stay uncommitted.
- **orchestrate-batch** `/bekal:orchestrate-batch <source and selection>`, for
  example `/bekal:orchestrate-batch gh issues labelled bug, top 5`. Works a
  queue of issues with at most 3 implementers and 1 review at once, 10 issues
  per run, and keeps a ledger under `.git` so a later run resumes. Add `commit`
  to commit each issue after its review.
- **project-profile** `/bekal:project-profile [refresh]`. Finds the repo's
  areas (one per `go.mod`, `package.json`, `pyproject.toml`, and so on), the
  exact format, lint, typecheck, test, build, run, migrate, and codegen
  commands for each, the API contracts, and which convention skill applies to
  which folder. Saves it to `.git/bekal/profile.md` and rebuilds it when a
  manifest changes. Both orchestrate skills load it first, so implementers get
  real commands instead of guesses. Put corrections under `## Overrides`; they
  survive rebuilds.
- **code-review** `/bekal:code-review <fixed point>`. Reviews the diff since a
  commit, branch, or tag on two axes in parallel Sonnet subagents: repo
  standards (plus the matching convention skills and a baseline of Fowler code
  smells) and the originating spec, including whether both sides of a contract
  match it.

### Convention skills

Each loads on matching files and is passed by name to implementers and
reviewers. The repo's own conventions always win over them.

- **go-conventions** Go: errors, context, design, concurrency, tests.
- **ts-conventions** TypeScript, backend or frontend: no `any`, validation at
  the edges, discriminated unions, async errors, money and dates.
- **frontend-conventions** React, Vue, Svelte, Angular UI: data fetching,
  loading, empty, and error states, forms, accessibility, effects, UI security.
- **api-conventions** HTTP, gRPC, and GraphQL in any language: contract first,
  backward compatibility, validation, per-resource authorization, error shape,
  idempotency, pagination, transactions.
- **sql-migrations** Migrations on live tables, constraints, indexes,
  parameterized queries, N+1, row locks.
- **bro** `/bekal:bro`. Restate the last message in plain language.
- **unslop** Cut AI tells from writing. Loaded on every session and subagent by
  `hooks/hooks.json`, which runs `cat skills/unslop/SKILL.md`. Claude Code adds
  the hook's stdout to the context.

## Agents

- **implementer** Builds one assigned piece of an issue, edits only the files it
  owns, may stop with `STATUS: question`, and reports the call graph it built.
  Spawned by `orchestrate` and `orchestrate-batch`.

## Adding a skill

1. Create `skills/<name>/SKILL.md` with frontmatter:
   - `name` and `description`. Claude reads the description to decide when to
     load the skill, so say what it does and when to use it.
   - `disable-model-invocation: true` for skills that only run when you type
     `/bekal:<name>`.
   - `paths: ["**/*.go"]` to load the skill only for matching files.
   - `argument-hint` to show the expected arguments.
2. Put long material in `skills/<name>/references/*.md` and point to it from
   `SKILL.md`, so it loads only when needed.
3. Refer to other skills and agents with the `bekal:` prefix.

## Credits

The workflow comes from [anak-intern](https://github.com/derangga/anak-intern)
by derangga, MIT. Copied from there: `orchestrate`, `orchestrate-batch`,
`code-review`, `implementer`, `bro`, `unslop`, and the hook. I renamed the
plugin prefix, replaced the Effect `design-thinking` references with plain arrow
notation and `go-conventions`, and dropped the formal-verification steps.
anak-intern credits its own sources:

- `unslop` is from [pstack](https://github.com/cursor/plugins/tree/main/pstack)
  by the Cursor team, MIT.
- `bro` is from [dmmulroy/skills](https://github.com/dmmulroy/skills).
- The graph protocol in `orchestrate` and `orchestrate-batch` is adapted from
  [meta7 by r17x](https://gist.github.com/r17x/fb5d68381fa4cc4630b42740f72a1225).
- The hook approach is from [ponytail](https://github.com/DietrichGebert/ponytail).

## License

MIT
