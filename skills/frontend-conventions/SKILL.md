---
name: frontend-conventions
description: Frontend conventions for UI code in any framework (React, Next.js, Vue, Svelte, Angular). Covers components, data fetching, loading and error states, forms, accessibility, and UI security. Use when reading, writing, or reviewing components, pages, hooks, or styles.
paths: ["**/*.tsx", "**/*.jsx", "**/*.vue", "**/*.svelte", "**/*.css", "**/*.scss"]
---

# Frontend conventions

The repo's own conventions win. Read the nearby components first, and follow their data library, state management, styling system, and test style even where they differ from the rules below. Apply these rules where the repo is silent. For TypeScript, also follow `bekal:ts-conventions`.

## Components

- One component does one job. Split a component when it fetches data, holds form state, and renders a large layout at once.
- Compute derived values during render. Do not copy props or server data into local state and then sync it.
- List keys are stable ids from the data, never the array index for a list that can change order.
- Business rules (prices, permissions, validation) live in plain functions outside components, so tests can call them directly.

## Data

- Fetch server data through the repo's data layer: TanStack Query, SWR, RTK Query, framework loaders, or server components. No new ad-hoc `fetch` inside `useEffect`.
- Keep UI state local to the component that owns it. Use a global store only for state that several pages read and write.
- Take API types from the contract or its generated code. Do not write a second copy of a response type by hand.
- After a mutation, invalidate or update the queries that show the changed data, so the screen does not show stale values.

## States

- Every view that loads data renders four states: loading, empty, error, and success. The empty state tells the user what to do next. The error state says what failed and offers a retry.
- Disable a submit button while its request is pending, so a double click cannot send it twice.
- An optimistic update rolls back and shows an error when the request fails.

## Forms

- Validate on the client with the same schema the server uses, when the repo shares one.
- Show each server validation error next to its field. Keep what the user typed after an error.
- Every input has a visible label or an `aria-label`.

## Accessibility

- Use the element for the job: `button` for actions, `a` with `href` for navigation, `label` for inputs, headings in order.
- Every action works with the keyboard, and focus is visible.
- A dialog moves focus inside when it opens, keeps it there, closes on Escape, and returns focus to the element that opened it.
- Images have `alt` text. Use an empty `alt=""` for decoration.
- Color is never the only signal. An error also has text or an icon with a label.

## Effects

- Every effect that subscribes, sets a timer, or adds a listener returns a cleanup.
- Cancel requests when the component unmounts, through `AbortController` or the data library.
- Keep effect dependency arrays complete. Do not disable the exhaustive-deps lint rule. Restructure the code instead.

## Security

- Never render user content as HTML (`dangerouslySetInnerHTML`, `v-html`, `{@html}`) without the repo's sanitizer.
- Env vars exposed to the client (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`) are public. Secrets stay on the server.
- Keep tokens where the repo keeps them. Do not move an httpOnly cookie session into `localStorage`.
- The client hides what a user cannot do, but the server enforces it. A hidden button is not a permission check.

## Performance

- Lazy-load routes and heavy components the first screen does not need.
- Give images a width and height, or an aspect ratio, so the layout does not jump.
- Add `memo`, `useMemo`, or `useCallback` only when a measured render is slow, or when a dependency array needs a stable reference.

## Styling

- Use the repo's system: Tailwind classes, CSS modules, design tokens, or the component library. No hard-coded colors, spacing, or font sizes the system already defines.
- Check the layout at a narrow mobile width and at desktop width.

## Tests

- Query by role, label, or text, the way a user finds things (Testing Library). Avoid test ids unless nothing else is stable.
- Test what the user sees and does: type, click, see the result. Do not test component internals or state variables.
- When the repo has end-to-end tests (Playwright, Cypress), cover each user flow in the acceptance criteria with one.

## Checks before reporting done

Run the commands from the bekal profile for the frontend area: typecheck, lint, unit tests, and build. The build catches server rendering and import errors that the typecheck misses.
