# AI-readiness audit checklist

What `/init-ai` inspects, the commands it may use, and the rules it follows. The
scan is **read-only** — nothing here is modified during the audit. This file is
the canonical home for the detail; `SKILL.md` links here rather than repeat it.

## Presence scan

| Item | Look for | If missing |
|---|---|---|
| Project manifest | `package.json`, `pyproject.toml`, `pubspec.yaml`, `Cargo.toml`, `go.mod` | detect stack from whichever exists |
| Lockfile | `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `uv.lock`, `poetry.lock` | note the package manager |
| TS config | `tsconfig*.json` | add a typecheck step |
| Deno config | `deno.json`, `deno.jsonc` | detect Deno/Edge stack |
| CI | `.github/workflows/*.yml` | propose one minimal workflow |
| Lint/format | `biome.json`, `.eslintrc*`, `eslint.config.*`, `.prettierrc*`, `ruff.toml` | propose minimal config |
| Tests | `vitest.config.*`, `jest.config.*`, `*_test.*`, `test/` | wire `test` into verify |
| Docs | `docs/` (ARCHITECTURE, CONVENTIONS) | propose thin docs |
| Env (real) | `.env`, `.env.local`, `.env.*` | read **key names only, never values** — these seed `.env.example` |
| Env sample | `.env.example` | propose a keys-only sample |
| Command center | `CLAUDE.md` (and any parent/org CLAUDE.md) | propose a thin CLAUDE.md |
| Readme | `README.md` | leave to the human — don't auto-generate marketing copy |
| Agent files | `AGENTS.md`, `.github/copilot-instructions.md` | only if that tool is used |

## Stack detection → verify commands

Use these exact command sets for step 5 (omit any whose tool isn't present):

| Stack | Detect by | Verify chain |
|---|---|---|
| Next.js | `next` dep / `next.config.*` | `<pm> typecheck` · lint · format:check · `<pm> test` · `next build` |
| Vite + TS | `vite` + `vite.config.*` | `tsc -b` · lint · format:check · test · `vite build` |
| Flutter | `pubspec.yaml` | `dart format --set-exit-if-changed .` · `flutter analyze` · `flutter test` |
| Python | `pyproject.toml` / `requirements.txt` | `ruff check` · `ruff format --check` · `mypy` (if configured) · `pytest` |
| Rust | `Cargo.toml` | `cargo fmt --check` · `cargo clippy` · `cargo test` · `cargo build` |
| Go | `go.mod` | `gofmt -l .` · `go vet ./...` · `go test ./...` · `go build ./...` |
| Deno / Edge | `deno.json` / `supabase/functions/**` | `deno fmt --check` · `deno lint` · `deno check <entry>` · `deno test` |

`<pm>` = the detected package manager (pnpm / npm / yarn). For anything not
listed, fall back to the manifest's declared scripts. **Never assume a toolchain
that isn't present, and never fabricate a command** — omit the step or ask.

## AI-tool detection (generate only what's used)

- **Claude Code**: always the primary target (`CLAUDE.md`, `.claude/`).
- **Codex**: user states it / `AGENTS.md` present / `~/.codex` → maintain `AGENTS.md`.
- **Copilot**: `.github/copilot-instructions.md` present / user states it → maintain it.
- A tool not in use → do **not** create its instruction file.

## Detection priority & ambiguity

- **Polyglot / monorepo**: handle each package/workspace on its own terms; don't
  force one stack across all of them.
- **Ambiguous target** (multiple manifests, unclear which to set up): do **not**
  guess — list what was detected and ask the user which to target.

## Inheritance rule (parent CLAUDE.md)

1. Parent priority: `~/.claude/CLAUDE.md` (top) → monorepo-root `CLAUDE.md` (mid).
2. The local `CLAUDE.md` starts with `<!-- parent: <relative-path> -->` and a
   Markdown link to the parent.
3. For any section a parent already covers, omit the detail locally — keep the
   heading with a "→ see parent" pointer. Never duplicate inherited rules.

## The high-value core (default add set)

Thin `CLAUDE.md` · `docs/ARCHITECTURE.md` · `docs/CONVENTIONS.md` · CI (the
verify chain above) · lint+format config · `.env.example` · a single `verify`
entrypoint.

## Opt-in only (do NOT add by default)

CHANGELOG · CONTRIBUTING · SECURITY.md · ADRs · CodeQL / code-scanning · issue
templates · **PR templates** · instruction files for unused AI tools · heavy
README badges.

Rationale: in a solo/small repo these dilute agent context. (PR and issue
templates are the same kind of `.github/` boilerplate — both opt-in, for
consistency.) Add a single one **only** on explicit request.
