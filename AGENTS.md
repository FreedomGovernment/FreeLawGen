---
title: FreeLawGen — Agent Instructions
description: "Agent instructions for the FreeLawGen codebase: build, lint, and test commands (npm run build / lint / test) and development conventions."
kind: agent-instructions
---
# AGENTS.md

## Kanban board

This project belongs to the **FreedomGovernment** organization; its Kanban board slug is `freedom-gov` (see `~/FreedomGovernment/AGENTS.md`). Always target `freedom-gov` explicitly (`--board freedom-gov` / `board="freedom-gov"`). Court-simulation work belongs on the court-level boards (see `~/FreedomGovernment/FreeLawGen/Court/AGENTS.md`). Never rely on the current-board pointer. If a task's assigned board differs, report the mismatch before acting — do not silently switch.
## 1. Build, Lint, Test Commands
- **build**: `npm run build` – compiles the application for production.
- **lint**: `npm run lint` – runs ESLint and Prettier checks.
- **test**: `npm test` – launches Jest test runner.
- **test:single**: `npm test -- -t "<testPattern>"` – runs a single matching test.
- **watch**: `npm start` – starts the dev server with hot reload.
- **clean**: `rm -rf .webpack webpack-stats.json` – removes generated artifacts.
## 2. Detailed Command Reference
- To **build** the project, execute:
  ```bash
  npm run build
  ```
- To **lint** all files, execute:
  ```bash
  npm run lint
  ```
- To **test** the entire suite, execute:
  ```bash
  npm test
  ```
- To **test a single test** by name or regex:
  ```bash
  npm test -- -t "/my-test-pattern/"
  ```
- To **watch** files during development:
  ```bash
  npm start
  ```
- To **clean** generated artifacts:
  ```bash
  rm -rf .webpack webpack-stats.json
  ```
## 3. Code Style Guidelines
### 3.1 Import Order and Formatting
- Group imports logically:
  1. Node.js core modules
  2. Third‑party libraries
  3. Local relative paths
- Use **named imports** when possible; default imports only when required.
- Keep imports on separate lines for readability in large files.
- Sort imports alphabetically within each group.
- **Prefer** `import { Foo } from './foo'` over `import Foo from './foo'` when only one member is used.
### 3.2 TypeScript Typing
- All exported symbols must have explicit types in public APIs.
- Use `interface` for object shapes; `type` for unions or mapped types.
- Avoid `any`; use `unknown` when type is not yet known.
- Use generic constraints appropriately (`<T extends Base>`).
- Favor `readonly` for immutable references.
### 3.3 Naming Conventions
- Files: kebab-case for markdown, PascalCase for components, camelCase for utilities.
- Variables and functions: camelCase, descriptive, avoid abbreviations.
- Constants: UPPER_SNAKE_CASE for process env variables.
- Types: PascalCase for generic interfaces, CamelCase for type aliases when simple.
- Test files: append `.test` or `.spec` before module name.
### 3.4 Formatting Rules
- Use **Prettier** with default rules; enforce via Git hook.
- Indentation: 2 spaces, no tabs.
- Line length: 100 characters max; wrap beyond that.
- Braces and control statements on new lines where appropriate.
- No trailing whitespace; enforce with trim.
### 3.5 Error Handling
- Throw only `Error` subclasses or strings with clear messages.
- Use `try/catch` only when necessary; propagate errors with meaningful context.
- Reject promises with custom error objects containing `code` and `message`.
- Do not swallow errors; log them or re‑throw.
- For asynchronous functions, always return a promise; avoid missing `return`.
### 3.6 Commenting Practices
- JSDoc for public functions, classes, and interfaces.
- Describe parameters, return types, and thrown errors.
- Inline comments only for non‑obvious logic; avoid redundant statements.
- Remove commented‑out code; use Git history to recover.
### 3.7 Testing Conventions
- Test files live alongside source files with `.test.tsx` extension.
- Use `describe`, `it`, and `expect` from Jest; keep tests atomic.
- Mock external services with `jest.mock`; isolate unit under test.
- Run tests with `npm test -- -u` to update snapshots when appropriate.
- Ensure test coverage stays above 80% overall.
## 4. Git and Release Workflow
- Feature branches must be named `feat/<short-description>`.
- Hotfix branches must be named `fix/<description>`.
- Pull requests require at least one reviewer and passing CI.
- Commit messages follow Conventional Commits format.
- Tag releases using `semantic-release`; version is derived from commit messages.
- Hot releases are tagged with `patch`, `minor`, or `major` as appropriate.
## 5. Dependencies Management
- Run `npm audit` weekly to identify vulnerabilities.
- Keep dependencies up‑to‑date via `npm outdated` and `npm upgrade`.
- Do not commit `node_modules`; it is ignored via `.gitignore`.
- Update `package-lock.json` after any dependency change; commit the updated file.
## 6. Environment Variables
- Store secrets in `.env` files; do not commit them.
- Prefix environment variables with `NEXT_PUBLIC_` when exposed to client.
- Validate required env vars at startup; throw clear error if missing.
## 7. Project Structure
- `src/` – source code (TypeScript/React)
- `extension/` – Chrome extension source
- `scripts/` – automation scripts
- `tests/` – integration and e2e tests
- `docs/` – documentation, guidelines, and references
- `public/` – static assets served by webpack
## 8. Continuous Integration
- CI runs on every push and PR:
  - Linting (`npm run lint`)
  - Type checking (`npm run typecheck`)
  - Unit tests (`npm test`)
  - Build (`npm run build`)
- Failed CI blocks further merges until resolved.
## 9. Helpful Scripts
- `npm run dev` – starts development server with hot reload.
- `npm run inspect` – runs code coverage analysis.
- `npm run lint:fix` – automatically fixes lintable issues.
- `npm run clean` – removes build artifacts.
## 10. Frequently Asked Questions
- **Q:** How do I run a single test?
  **A:** `npm test -- -t "/my‑test‑pattern/"`
- **Q:** Where are environment variables defined?
  **A:** In `.env` files at project root and in `config/` directory.
- **Q:** Which formatter is used?
  **A:** Prettier with the standard config shipped in the repo.
## 11. Cursor & Copilot Rules
- Check `.cursor/rules/` or `.cursor/rules/` for project‑specific rules.
- Check `.github/copilot-instructions.md` for Copilot usage guidelines.
- Incorporate any found rules into the sections above as needed.

## Code Style — Chimera+ (AStarship Standard)

All **code and filenames** in the AStarship ecosystem follow the **Chimera+** style guide
(`~/AStarStarship/ASCIICrabs/__ChimeraPlus.md`). The naming philosophy applies to code
identifiers and filenames fleet-wide.

### Core Rule: immutable vs mutable
- **Immutable** (can't change after init) → **CamelCase**
- **Mutable** (changes at runtime) → **lower_snake_case**

### Naming Summary
| Element | Convention | Example |
|---|---|---|
| Type aliases (fixed-width) | 3-letter CAPS codes | `CHA` char8, `ISC` int32, `IUD` uint64, `BOL` bool, `FPC` float32, `FPD` double64 |
| Structs / classes | CamelCase + T(POD)/A(utoject) prefix | `TArray`, `AMap`, `Crabs` |
| Struct members (mutable) | lower_snake_case | `socket_bytes`, `header_bytes` |
| Struct members (immutable) | CamelCase | `StackTotalMin`, `ColumnWidth` |
| Free functions / methods | CamelCase, type-prefixed | `CrabsInit`, `TArrayBytes`, `TMapFind` |
| Function suffixes | `_NC` (no-check), `C` (const/count), `T` (POD), `A` (autoject) | `TArrayInsert_NC`, `CSizeMin` |
| Local variables | lower_snake_case (always) | `bytes_data`, `read_cursor` |
| Macros / #define | UPPER_SNAKE_CASE | `CRABS_RUN_TESTS`, `CPU_X64` |
| Private/protected members | trailing underscore | `aobj_`, `array_` |
| Namespaces | `namespace _ { ... }` | single shared underscore namespace |
| DB names / tables / columns | lower_snake_case (mutable) | `user_sessions`, `order_items` |
| Client-facing API / headers | CamelCase (immutable contract) | `OrderService`, `PaymentGateway` |
| Filenames (client contract) | CamelCase | `OrderService.h` |
| Filenames (host/storage) | lower_snake_case | `user_sessions.py` |

### Header Boilerplate (C/C++)
```
// Copyright AStarship <https://astarship.net>.
#pragma once
#ifndef CRABS_<NAME>_<H|HPP>
#define CRABS_<NAME>_<H|HPP>
#include "..."
#if SEAM >= CRABS_<NAME>
... body ...
#endif
#endif
```

### Formatting
- 2-space indent
- Opening brace same line (functions/control), next line (structs/classes)
- `D_ASSERT()`, `D_COUT()`, `D_RETURNT(type, val)` for debug/assert/return
- `NILP` = nullptr
- `alignas(ACPUCacheLineSize)` for hot structs
- Doxygen `/** @param @return @pre @link @see @code */` comments

### The One-Sentence Version
**Immutable → CamelCase, mutable → lower_snake_case; macros UPPER_SNAKE; private/protected
get a trailing `_`; types are short CAPS width-codes (CHA/ISC/IUD/BOL); structs are
CamelCase with T(POD)/A(utoject) prefix; functions are CamelCase with T/A kind prefixes
and _NC/C markers; locals are snake_case; everything lives in `namespace _`; every file
starts with AStarship copyright, `#pragma once`, a `CRABS_*` guard, and `#if SEAM >= CRABS_*`
gating.** The name tells you the kind, width, access level, and mutability — before you
read the body.

## Git Protocol

- **Do NOT undelete files from git.** A deleted or renamed file was done so on
  purpose — it wasn't supposed to be there, it got merged into another file, or
  it wasn't named correctly. Fix the current files in place; do not try to
  rescue or restore stale files from git history (no `git checkout -- <path>`,
  `git restore <path>`, `git show <ref>:<path>` written back to disk, or
  `git revert` to bring a deleted path back).
- **Only `master-agent` and the Captain may modify git.** No other agent or
  profile may run git write operations on a tracked repo — no `git commit`,
  `git add`, `git push`, `git reset`, `git rebase`, `git merge`, `git rm`,
  branch creation, force-push, or PR changes. Read-only inspection
  (`git status`, `git log`, `git diff`, `git show`, `git ls-files`) is allowed
  for anyone.


## SOUL.md PII Removal Before Publishing
- Before any SOUL.md file is published or committed, all PII (personally identifiable information) and non-public data must be removed.
- The following profiles' SOUL.md files are approved for publishing (have been scrubbed of PII):
  - `freedom-attorney`
  - `red-team-attorney`
  - `freedom-legal-aid`
  - `red-team-legal-aid`
  - All judge profiles: `appeal-judge`, `appeal-clerk`, `district-judge`, `district-clerk`, `local-judge`, `local-clerk`, `supreme-judge`, `supreme-clerk`, `judge-claude`, `judge-gemini`, `judge-gemma`, `judge-gpt`, `judge-grok`, `judge-nemotron`
- To scrub PII from a SOUL.md file:
  1. Open the file and identify personal names, email addresses, and phone numbers.
  2. Replace personal names with role descriptors (e.g., "the attorney", "the judge", "the clerk").
  3. Remove or redact secrets and credentials (API keys, tokens). Do NOT remove source-available FreeLawGen/FreedomCourt architecture, paths, or configuration references — those are intended for publication.
  4. Replace specific case details with generic descriptions.
  5. Run `git diff` to verify only non-sensitive changes remain.
  6. Add the scrubbed file to the Profiles/ directory (not the original `~/.hermes/profiles/`).
- A scrubbed file must contain **no real-party names, institutional personnel names, judicial-officer names, docket numbers, case session IDs, or case-specific dates/venues**. Use role descriptors ("the plaintiff", "the institutional defendant", "the individual defendant", "the assigned judge") and placeholders such as `[REDACTED]` or `[DISTRICT NAME REDACTED]`.
- FreeLawGen and FreedomCourt are **source-available**. Their architecture, agent roles, task-board/Kanban slugs, model-routing references, document-metadata schema, summarization (LoD) workflow, queue implementation, and internal paths are intended for publication and must remain. Do not genericize them.
- **Closed-source IP must never appear** in a published SOUL.md. The operator maintains a private denylist of closed-source systems at `~/.hermes/private/soul-pub-denylist.md` (outside this repository). Consult it before naming any system or program; when in doubt, treat a system as closed-source and exclude it. Remove such references entirely and report them — do not genericize them into something that still hints at the system.
- Every published SOUL.md must contain the standard `## Confidentiality` section restating these rules. Do not remove or weaken it; a profile is not publishable until the section is present.
- Public brand/universe names (`FreeLawGen`, `FreedomCourt`, `Freedom Government`, `AStarEngineering`) and role names (attorney, legal-aid, clerk, judge) are intended for publication and may remain.
- Never publish SOUL.md files directly from `~/.hermes/profiles/` — always use the scrubbed `Profiles/` copies.
- If in doubt, consult the `freedom-attorney` or `freedom-legal-aid` scrub template before publishing new profiles.

