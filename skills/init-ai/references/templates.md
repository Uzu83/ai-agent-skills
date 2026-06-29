# Generated file shapes

The shapes `/init-ai` produces. These are **ceilings, not quotas** — adapt to the
detected stack and minimize. Always fill from the real repository; **never invent
facts**. For a section with no real content, leave `<!-- TODO: fill from actual
repo -->` rather than guessing; if a whole file would be empty (very sparse repo),
skip it and say so in the step-2 Judge output. If a parent CLAUDE.md exists, drop
anything it already covers and link to it instead.

## CLAUDE.md — thin command center

A short map + invariants + links. Detail lives in `docs/`.

````md
<!-- parent: <relative path to parent CLAUDE.md, if any> -->
# <Project> — guide for humans and AI agents

> Purpose: tell a human or an AI, as fast as possible, where things are and what
> must not break. Detail lives in docs/.

<one-line description of what the project is>

## Repo map
| Path | Role |
|---|---|
| `src/...` | ... |
| `docs/ARCHITECTURE.md` | system overview & data flow |

## Stack & commands
<stack one-liner; note any intentional deviation from the org default and why>
```bash
<install>
<dev>
<verify chain for the detected stack — see checklist.md>
```

## Invariants (do not break)
1. <fragile thing + why breaking it causes an incident>

## Touch / caution
- Safe to edit: ...
- Caution: list ONLY concerns that actually exist in this repo (e.g. `.env*`
  secrets, billing/auth/payment code, destructive DB changes). Omit this block
  entirely for repos with none of them.

## Review
<link to the parent/org CLAUDE.md or review policy — do not duplicate it>
````

## docs/ARCHITECTURE.md
One-paragraph overview · data flow (or core primitives) · a directory map at a
coarser grain than the CLAUDE.md table.

## docs/CONVENTIONS.md
Naming & layout rules · commit / branch / PR rules · test policy (what must have
tests, what's exempt).

## CI — .github/workflows/verify.yml

Skeleton below. Swap setup + the run steps for the detected stack's verify chain
(see `checklist.md`), and **delete any step whose tool isn't present** — never
leave a fabricated command.

````yaml
name: verify
on: [push, pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # --- setup for the detected stack (node / python / flutter / rust / go / deno) ---
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
      - run: <install>        # e.g. pnpm install --frozen-lockfile
      - run: <typecheck>      # omit if no typechecker is present
      - run: <lint>
      - run: <format:check>
      - run: <test>
      - run: <build>          # omit if there is no build
````

## lint + format
Prefer the stack's standard tool (Biome or ESLint+Prettier for JS/TS, Ruff for
Python, `cargo fmt`/`clippy` for Rust, `gofmt`/`go vet` for Go, `deno fmt`/`lint`
for Deno). Generate a **minimal** config only if none exists; do not impose rules
the repo hasn't chosen.

## .env.example
The real `.env*` key names (gathered in the audit), values stripped, one short
comment per key. Never include real values.
