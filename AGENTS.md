<!-- BEGIN:ai-tools-rules v1.0.0 quality code security git writing -->

## Shared rules

This block is copied from version 1.0.0 of the shared rules at https://github.com/grezxune/ai-tools, and every sync rewrites it, so a change belongs there. A rule elsewhere in this file wins over a rule here.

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
- `audits/` holds a dated report from each full audit. The `audit` skill in https://github.com/grezxune/ai-tools runs one.

### Code

- bun is the package manager.
- Never use `@ts-nocheck`. Fix the types.
- Import everything explicitly.
- After every change, run build, typecheck, and lint for what you touched, plus targeted tests for the changed behavior. Merge only when every test passes.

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

<!-- END:ai-tools-rules -->
