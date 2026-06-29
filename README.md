# ai-agent-skills

Opinionated [Agent Skills](https://agentskills.io) for AI-driven development, by
[@Uzu83](https://github.com/Uzu83).

## `init-ai` — audit an existing repo into AI-readiness, with minimal diffs

`/init-ai` is the **opposite of a template generator**. It audits a repository
you already have and adds **only** the gaps that AI coding agents need — a thin
`CLAUDE.md`, `docs/ARCHITECTURE.md` + `docs/CONVENTIONS.md`, CI, lint/format, and
a keys-only `.env.example` — as the smallest possible diff.

Static scaffolders rot from the moment they generate; `/init` stops at a one-shot
`CLAUDE.md`. Audit + minimal-diff, across a wider scope, doesn't. And it's
**opinionated**: it tells you what it deliberately does *not* add (CHANGELOG,
CONTRIBUTING, SECURITY.md, ADRs, issue/PR templates, …), because that boilerplate
just dilutes the agent's context in a small repo. It never overwrites a file
without your confirmation, and it never fabricates a command — every step is
derived from what's actually in the repo.

### Install

```bash
gh skill install Uzu83/ai-agent-skills init-ai --agent claude-code --scope user
```

Then run `/init-ai` inside any repository.

> `gh skill` is in preview (GitHub CLI). Without a tagged release the skill
> installs from the default-branch HEAD; for stable, pinned installs publish a
> tagged release (see Publishing).

### What it does

1. **Audits** the repo — stack, AI tools in use, what's present vs missing.
2. **Judges** — lists what to add *and what it deliberately won't, with reasons*.
3. **Plans → confirms** — shows a minimal-diff plan; anything destructive needs your OK.
4. **Applies** only the high-value core, respecting files that already exist.
5. Points you at a single **verify** entrypoint.

See [`skills/init-ai/SKILL.md`](skills/init-ai/SKILL.md) for the full principles
and procedure, and [`references/checklist.md`](skills/init-ai/references/checklist.md)
for the audit table and per-stack commands.

### Publishing (maintainers)

A plain `git push` is enough for HEAD installs, but a tagged release is
recommended:

```bash
gh skill publish --dry-run          # validate metadata first
gh skill publish --tag v0.1.0       # creates the GitHub Release
```

## License

MIT © Toshiki Togo
