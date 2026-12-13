<!-- BEGIN:grez-standards v2.0.0 quality code ui security git writing prds -->

## Shared rules

This block is copied from version 2.0.0 of the shared rules at https://github.com/grezxune/grez-standards, and every sync rewrites it, so a change belongs there. A rule elsewhere in this file wins over a rule here.

### Quality bar

The app scores 9 or higher out of 10 in six areas: security, reliability, performance, infrastructure, maintainability, and design. Its overall score is its lowest area, never an average.

An area's score comes from its worst open finding:

| Worst open finding | Score |
|---|---|
| None | 10 |
| Low: polish that no user or attacker would notice | 9 |
| Medium: breaks a rule or budget in this file, with limited reach | 7 to 8 |
| High: a likely breach, outage, data error, or broken flow | 4 to 6 |
| Critical: exploitable now, or loses or leaks data | 1 to 3 |

A score starts at the top of its band and drops a point for each further finding at that severity, down to the band's floor. A check that can't be verified counts as a medium finding until someone verifies it.

- Every change and every PRD holds each area at 9 or higher. Before finishing a change, check what it touches against the six areas. A PRD's Quality section says how the feature holds the bar.
- When a change leaves a medium or worse finding open, say so before finishing. Close a security or data-loss gap the safe way and report what changed, asking first only when the fix changes what users can do. For any other gap, ask the user to choose: fix it now, accept it, or leave it open.
- An accepted finding goes in `audits/accepted.md` with the reason, who accepted it, and a review date no more than 90 days out. It stops counting until that date. A finding left open keeps its area below 9, and every audit raises it again.
- `audits/` holds a dated report from each full audit. The `audit` skill in https://github.com/grezxune/grez-standards runs one.

### Code

- bun is the package manager.
- Never use `@ts-nocheck`. Fix the types.
- Import everything explicitly.
- After every change, run build, typecheck, and lint for what you touched, plus targeted tests for the changed behavior. Merge only when every test passes.

### UI

Every screen is built from the component library, so a change to one component reaches every screen that draws it.

- The component library owns every class and token: layout (stack, row, grid, split), text and headings, controls, feedback, tables, and the app shell. In a single app it is `src/components/ui/`. In a monorepo, a component two apps draw lives in `packages/ui`, and a component only one app draws stays in that app's `src/components/ui/`.
- Screens and domain components compose library components. Lint enforces it with `eslint/ui-library.mjs`, a shared file that every sync of these rules overwrites. Outside the library it fails `className`, `style`, and `*ClassName` props, `<style>` tags, color values, class helpers, CSS imports, and browser dialogs.
- Every app's `eslint.config.mjs` spreads `uiLibrary()` from that file. The app's own exemptions and extra restrictions go in its options. Never copy its rules into the config or loosen them there.
- Component props take named options such as `tone="muted"`, `columns="fields"`, or `gap={4}`, never raw classes or values.
- A missing piece becomes a new component or a new variant of one. A pattern that shows up twice becomes a component, and both uses move onto it.
- `/dev/ui` is each component's spec. It demos every shared component in each of its states, the way screens use it, and its labels say what each state does. It is a 404 outside development, and a test fails when a component has no demo. A change to a component updates its demo in the same commit.
- Tokens for color, type, spacing, radius, shadow, and motion live in the library's theme CSS, `globals.css` in a single app. `DESIGN.md`, or `UxStyle.md` in an older repo, sets the direction, names the tokens and each component, and leaves how a component behaves to its demo. Read it before changing UI.
- Every other rule in the theme CSS sits in a Tailwind layer: `@layer base` for element selectors such as `body > *`, `@layer components` for helper classes. A component's utility classes then always win. Unlayered CSS beats every layer, whatever its specificity.
- Ship a light and a dark theme with next-themes: `defaultTheme="system"` and `enableSystem`, plus a control that offers System, Light, and Dark.
- Never use a scroll indicator, animated dots, or "scroll" hint text.
- Never use Tailwind's `!` important modifier. Fix the layout or hierarchy instead.
- Use the project's branded modal for every alert, confirmation, and prompt. Never call `alert()`, `confirm()`, or `prompt()`.

#### Shell and scrolling

- The window scrolls the page, so `sticky` elements stick to the window.
- A sidebar is `sticky top-0 h-dvh` beside the main column. It fills the window's height and stays in place as the page scrolls. Its nav scrolls inside it when it runs long, and its footer stays pinned to the bottom.
- A header is `sticky top-0`. A sidebar under a header sticks just below it and fills the rest of the window's height.
- The page stays inside the window's width: layouts constrain themselves, and a wide table scrolls inside its own frame. Set `overflow-x: hidden` on `html` and `overflow-x: clip` on `body`. `hidden` on `body` makes the body its own scroll container, and every sticky element scrolls away with the page.
- `/dev/ui` draws inside the app shell, so the gallery is itself a page taller than the window. After changing the shell or the theme CSS, scroll it and check that the sidebar and header stay in place.

### Security

- No hardcoded secrets, keys, or credentials. Environment variables only.
- Validate tokens server-side. Never trust client state.
- Never trust a client-supplied `userId`, `email`, or `role` for authorization. Derive identity from the verified server session, then enforce ownership against stored records.
- Deny by default. Missing auth, missing ownership, or identity mismatch fails immediately.
- Filter on the server. Pass each view's filters, search, sort, and page as query arguments, and return only the rows and fields the current user needs for that view. A client never receives a full collection to filter, sort, or trim itself.
- Validate and sanitize untrusted input at every boundary: API, server actions, database writes, webhooks.
- Log errors with enough context to debug and no sensitive payloads.

### Git

- Conventional Commits: `feat:`, `fix:`, `chore:`, `refactor:`.
- Branch as `feature/{name}`. Squash before merging.
- Update `CHANGELOG.md` for meaningful changes.

### Writing

- Write docs, commit messages, PR descriptions, and UI copy in plain words: active voice, one idea per sentence, periods and commas. No em dashes, no puffery, no filler. Say what a thing does.

### PRDs

- Before building a feature, read its PRD in `prds/`. The template is in `prds/README.md`.

<!-- END:grez-standards -->
