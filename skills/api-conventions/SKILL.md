---
name: api-conventions
description: API conventions for HTTP, gRPC, and GraphQL endpoints in any backend language. Covers contracts, compatibility, validation, authorization, error shape, idempotency, pagination, and transactions. Use when reading, writing, or reviewing handlers, routes, controllers, or contract files (OpenAPI, proto, GraphQL schema).
paths: ["**/*.proto", "**/openapi*.yaml", "**/openapi*.yml", "**/openapi*.json", "**/swagger*.yaml", "**/swagger*.json", "**/*.graphql", "**/routes/**", "**/handlers/**", "**/handler/**", "**/controllers/**", "**/controller/**"]
---

# API conventions

The repo's own conventions win. Read the nearby handlers first, and follow their router, error shape, validation library, and auth middleware even where they differ from the rules below. Apply these rules where the repo is silent. Language rules come from the matching `bekal:*-conventions` skill.

## Contract

- The contract file is the source of truth: the OpenAPI spec, the `.proto` files, the GraphQL schema, or the shared types package. Change the contract first, then run the repo's codegen, then write the handler and the client against the generated code.
- Never break an existing client. Adding an optional field or a new endpoint is safe. Renaming, removing, retyping a field, making an optional field required, or changing a status code is breaking. A breaking change needs a new field or endpoint, or a new version, with the old one kept and marked deprecated.
- In proto, never reuse or renumber a field number. Mark removed numbers `reserved`.

## Input

- Validate every input at the handler: type, required fields, length, range, enum values, and formats such as email or UUID. Reject bad input before any business logic runs.
- Return all field errors at once, in the repo's error shape, with the field name for each.
- Cap request body size, list `limit` values, and the length of arrays in the body.

## Authorization

- Every endpoint checks that the caller may act on this specific resource, not only that the caller is logged in. Load the resource scoped by owner or tenant (`WHERE id = $1 AND tenant_id = $2`), so a guessed id returns nothing.
- Deny by default. A new endpoint without an auth check is a bug unless the issue says it is public.
- Return 404, not 403, for a resource the caller may not know exists.

## Errors

- One error shape across the API, such as `{ "code": "...", "message": "...", "details": [...] }`. Use the repo's shape if it has one.
- Status codes: 400 or 422 for invalid input (whichever the repo uses), 401 for no or bad credentials, 403 for a caller who may not do this, 404 for not found, 409 for a conflict with the current state, 429 for rate limits, 500 for bugs.
- A 500 response never contains a stack trace, SQL, or an internal error message. Log the details with the request id and return a generic message.
- Map errors from lower layers to API errors in one place, not in every handler.

## Idempotency and retries

- GET, PUT, and DELETE are safe to repeat. A repeated DELETE of a deleted resource returns success or 404, never 500.
- A POST that moves money, creates an order, or sends a message accepts an idempotency key, or relies on a unique business key, so a client retry does not do it twice.
- A webhook or queue consumer deduplicates by event id and tolerates events arriving late or out of order.

## Lists

- Every list endpoint paginates, with a default and a maximum page size. Prefer cursor pagination for data that changes while users page through it.
- Sort by a stable order with a unique tiebreaker, such as `created_at, id`, so pages never skip or repeat rows.

## Data on the wire

- Timestamps are UTC in RFC 3339 format.
- Money is an integer in minor units, or a decimal string, always with its currency.
- Ids above 2^53 travel as strings in JSON.
- Field naming follows the existing API (camelCase or snake_case), never a mix.

## Consistency

- Writes that must succeed or fail together run in one database transaction.
- Guard check-then-act races with the database: a unique constraint, a conditional update (`UPDATE ... WHERE status = 'pending'`), or a row lock. An application-level "check if it exists, then insert" is a race.
- Keep calls to other services (payment, email, storage) outside the database transaction. When the call and the write must both happen, use the repo's outbox or job queue.

## Calls to other services

- Every outbound call has a timeout and passes on the request's cancellation (Go `ctx`, JS `AbortSignal`).
- Retry only idempotent calls, with backoff and a cap.

## Logs

- Log the request id, the route, the status, and the duration.
- Never log passwords, tokens, API keys, full card numbers, or request bodies that hold personal data.

## Tests

For each new or changed endpoint, cover at least: success, invalid input, no credentials, another user's resource, and not found. Add a test for each `invariant` criterion that forces the risky ordering, such as two concurrent requests or a duplicated webhook.

## Checks before reporting done

Run the codegen from the bekal profile when you changed a contract, and confirm the generated files are up to date. Then run the area's tests and lint.
