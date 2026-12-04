---
name: project-profile
description: Detect a repo's stacks and the exact commands to format, lint, type-check, test, build, and run each one, plus its API contracts, its database migrations, and which bekal convention skills apply to which files. Saves the result so later runs reuse it. Use before orchestrating or reviewing work in a repo, or when the user asks how a project is checked or run.
argument-hint: "[refresh]"
---

# Project profile

The profile tells the orchestrator, the implementers, and the reviewers how this repo is checked, so nobody guesses a test command. It lives at `$(git rev-parse --git-path bekal/profile.md)`. That is inside `.git`, so it never shows in `git status` and it survives across sessions.

Arguments: `$ARGUMENTS`

## 1. Reuse or rebuild

Read the profile if it exists. Rebuild it when any of these is true:

- The arguments say `refresh`.
- The profile does not exist.
- The manifest search in step 2 finds a different list of manifests than the profile's `manifests` line.
- The profile's `manifests-commit` differs from `git log -1 --format=%H -- <those manifests>`, or `git status --short -- <those manifests>` shows uncommitted changes.

Otherwise return the profile as it is and stop.

When you rebuild, copy the `## Overrides` section of the old profile into the new one unchanged. The user writes corrections there, and they win over everything you detect.

## 2. Find the areas

An area is a folder with its own manifest. List the manifests, skipping vendored code:

```sh
git ls-files --cached --others --exclude-standard \
  | grep -E '(^|/)(go\.mod|go\.work|package\.json|pnpm-workspace\.yaml|tsconfig\.json|pyproject\.toml|requirements\.txt|Cargo\.toml|pom\.xml|build\.gradle(\.kts)?|composer\.json|Gemfile)$' \
  | grep -vE '(^|/)(vendor|third_party|node_modules)/'
```

A workspace file means a monorepo: `go.work`, `pnpm-workspace.yaml`, the `workspaces` field of the root `package.json`, `turbo.json`, or `nx.json`. Record the root commands and each member area.

For each area, record the language, the framework, and the package manager:

| Manifest | Language | How to tell the tools and framework |
|---|---|---|
| `go.mod` | Go | Go version from the `go` line. Router, ORM, and query tools from the `require` block (chi, echo, gin, gorm, sqlc, ent). |
| `package.json` | JS or TS | TS when `tsconfig.json` sits next to it. Package manager from the lockfile: `pnpm-lock.yaml` pnpm, `yarn.lock` yarn, `bun.lock` or `bun.lockb` bun, `package-lock.json` npm. Framework from dependencies (next, react, vue, nuxt, svelte, @angular/core, express, fastify, @nestjs/core, hono). |
| `pyproject.toml`, `requirements.txt` | Python | Runner from the lockfile: `uv.lock` uses `uv run`, `poetry.lock` uses `poetry run`. Framework from dependencies (django, fastapi, flask). |
| `Cargo.toml` | Rust | Framework from dependencies (axum, actix-web, tokio). |
| `pom.xml`, `build.gradle(.kts)` | Java or Kotlin | Use the wrapper (`./mvnw`, `./gradlew`) when it exists. Spring Boot from the plugins. |
| `composer.json` | PHP | laravel/framework, symfony. |
| `Gemfile` | Ruby | rails. |

## 3. Find the commands

For each area, find one command per check. Take the first source that has it:

1. CI config: `.github/workflows/*.yml`, `.gitlab-ci.yml`, `.circleci/config.yml`, `Jenkinsfile`, `bitbucket-pipelines.yml`. What CI runs is what has to pass.
2. The repo's task runner: `Makefile`, `Taskfile.yml`, `justfile`, `package.json` scripts, composer scripts, tox or nox.
3. The repo's docs: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `README.md`.
4. The language default below, only when the tool is in the lockfile, in the config, or on `PATH`.

The checks to record:

- **format**: check mode only, never a command that rewrites files.
- **lint**
- **typecheck**: for Go, `go build ./...`.
- **test**: the whole area.
- **test one**: the pattern for one package or file, with a placeholder, such as `go test ./<pkg>/...` or `pnpm vitest run <file>`.
- **race**: a race detector or concurrency run, when the stack has one.
- **build**
- **run**: the dev server command, its port, and the services it needs.
- **migrate**: up and down.
- **codegen**: each command that turns a contract into code.

Language defaults:

| Language | format | lint | typecheck | test |
|---|---|---|---|---|
| Go | `gofmt -l .` | `go vet ./...`, plus `golangci-lint run` when `.golangci.yml` exists | `go build ./...` | `go test ./...`, race `go test -race ./...` |
| TS or JS | `prettier --check .`, or `biome check .` with `biome.json` | `eslint .` | `tsc --noEmit` | `vitest run` or `jest`, whichever the dependencies have |
| Python | `ruff format --check .` | `ruff check .` | `mypy` or `pyright`, when configured | `pytest` |
| Rust | `cargo fmt --check` | `cargo clippy -- -D warnings` | `cargo check` | `cargo test` |
| Java or Kotlin | from the build plugins | from the build plugins | `./gradlew compileJava` or `./mvnw compile` | `./gradlew test` or `./mvnw test` |
| PHP | `vendor/bin/pint --test` or `php-cs-fixer fix --dry-run` | `vendor/bin/phpstan analyse` | | `vendor/bin/phpunit` or `php artisan test` |
| Ruby | | `bundle exec rubocop` | | `bundle exec rspec` or `bin/rails test` |

For JS and TS, prefer `<package manager> run <script>` whenever a script exists for the check.

Confirm each command can run without running it: the script exists, or the binary is in the lockfile or found by `command -v`. Mark a command you could not confirm `unverified`. Do not run the test suites here. They can be slow and can need services.

Record the services the tests and the dev server need, from `docker-compose.yml`, `compose.yaml`, `.env.example`, or the README. Example: "needs postgres: `docker compose up -d db`".

## 4. Find the contracts and the data layer

- **API contracts**: OpenAPI or Swagger files, `*.proto` with `buf.yaml`, GraphQL schemas, tRPC routers, a shared types package in a monorepo. Record each path, which areas use it, and its codegen command and output path.
- **Database**: the migration folder, the migration tool (golang-migrate, goose, atlas, prisma, drizzle, knex, alembic, flyway, liquibase, rails), the schema file, the folders that hold query or repository code, and the migrate command.
- **Events**: message schemas (JSON Schema, Avro, AsyncAPI) and the code that produces and consumes them.

## 5. Map files to convention skills

Map this repo's real folders to the bekal convention skills:

- Go files to `bekal:go-conventions`.
- TS files to `bekal:ts-conventions`.
- The UI files of each frontend area (`*.tsx`, `*.jsx`, `*.vue`, `*.svelte`, and its styles) to `bekal:frontend-conventions`.
- The contract files, and the folders that hold HTTP or gRPC handlers, routes, and controllers, to `bekal:api-conventions`.
- The migration folder, the schema file, and the folders that hold query or repository code to `bekal:sql-migrations`.

Write the globs with this repo's folder names, such as `internal/http/**`. A file can map to more than one skill.

List the repo's own standards too: `CLAUDE.md`, `AGENTS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, linter configs, `.editorconfig`. They win over every bekal skill.

## 6. Write the profile

Create the folder with `mkdir -p "$(git rev-parse --git-path bekal)"` and write the profile in this shape:

```markdown
# bekal profile
manifests: go.mod, web/package.json, web/tsconfig.json
manifests-commit: <sha>
updated: <date>

## Areas

### api (.) Go 1.23, chi, sqlc
- format: gofmt -l .
- lint: golangci-lint run
- typecheck: go build ./...
- test: go test ./...
- test one: go test ./<pkg>/...
- race: go test -race ./...
- run: go run ./cmd/api, port 8080, needs postgres: docker compose up -d db
- migrate: make migrate-up / make migrate-down

### web (web/) TypeScript, Next.js 15, pnpm
- format: pnpm --dir web format:check
- lint: pnpm --dir web lint
- typecheck: pnpm --dir web typecheck
- test: pnpm --dir web test
- test one: pnpm --dir web vitest run <file>
- build: pnpm --dir web build
- run: pnpm --dir web dev, port 3000

## Contracts
- HTTP: api/openapi.yaml, used by api and web. codegen: pnpm --dir web gen:api, writes web/src/api/schema.gen.ts
- DB: db/migrations (golang-migrate), queries in db/queries. codegen: sqlc generate, writes internal/store/db

## Conventions
- **/*.go: bekal:go-conventions
- web/**/*.{ts,tsx}: bekal:ts-conventions
- web/src/**/*.tsx: bekal:frontend-conventions
- api/openapi.yaml, internal/http/**: bekal:api-conventions
- db/**, internal/store/**: bekal:sql-migrations

## Repo standards
- CLAUDE.md, .golangci.yml, web/eslint.config.mjs

## Unverified
- e2e: pnpm --dir web test:e2e (script exists, needs a running app)

## Overrides
```

Print the profile in one block, then return it to the caller.
