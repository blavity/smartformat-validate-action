# Agent instructions

GitHub Action to validate RSS feeds against the SmartNews SmartFormat v2.1 specification.

## Org rules

The org engineering rules are the statements in [`blavity/governance`](https://github.com/blavity/governance/tree/main/statements) under `statements/`. Before a change to code, infrastructure, CI, auth, data handling, docs or dependencies, use the `statements` skill to load the domains the change touches. Outside a `blavity/governance` checkout, read the skill and the statement files with `gh`:

```bash
gh api repos/blavity/governance/contents/.claude/skills/statements/SKILL.md -H "Accept: application/vnd.github.raw"
gh api repos/blavity/governance/contents/statements/invariants.yaml -H "Accept: application/vnd.github.raw"
```

If a read fails, say so. Do not act on a rule from memory.

- An `enforced` statement blocks a merge. An `approved` statement is advice. If you depart from one, say why in the pull request.
- Cite a statement id, for example `api.openapi-contract`. ADRs are retired and are history only. Do not cite an ADR as a rule.
- Org rules change only through a pull request to `statements/` in `blavity/governance`. An org rule wins over a repo-local rule (`conventions-and-docs.org-rules-win`).

## Agents

An agent opens pull requests. One human merge is the approval. The session that wrote a change does not merge it. An agent never merges to a protected branch. A proposer is a registered machine identity or an owner-identity session (`invariant.merge-is-the-approval`, `agents.registered-proposer`).

## Invariants

These are copied from `statements/invariants.yaml`, and that file wins on any difference. Every invariant is `enforced`. If a change would break one, stop and say so. A departure is allowed only under an unexpired entry in `statements/exceptions.yaml` that names the invariant and covers the exact scope. Cite the entry id in the pull request.

<!-- invariants:none:begin -->

No invariant group applies to this repo: it has no infrastructure, credential or deployment role, and no sign-in, personal data or model calls. Read `statements/invariants.yaml` before a change that adds one of these, and apply the group that then applies.

<!-- invariants:none:end -->

## Repository conventions

- Python project. Use the test command declared in the repo (pytest or the README).

## Agent environment

# Agent Guide — smartformat-validate-action

## Constitution check is mandatory

**Before making any change**, read the full constitution:

> `.specify/memory/constitution.md`

Every principle applies to every task. There are no exceptions scoped to
"small" or "quick" changes. If you have not read the constitution in this
session, read it now before proceeding.

---

## Repo at a glance

One **composite** GitHub Action:

```
action.yml     — public inputs/outputs contract
validate.py    — SmartFormat validation logic
tests/         — pytest + XML fixtures
```

Rules:
- `action.yml` inputs/outputs are a public API — removals and renames are
  BREAKING CHANGES (Principle II).
- Do **not** add private host-organization registration or policy-sync
  artifacts (Principle IX). This is a **public** OSS repo.

## Toolchain

Python 3.11+, [uv](https://docs.astral.sh/uv/). See `CONTRIBUTING.md`.

| Command | What it does |
| --- | --- |
| `uv sync` | Install dev dependencies |
| `uv run ruff check validate.py tests/` | Lint |
| `uv run ruff format --check validate.py tests/` | Format check |
| `uv run pytest tests/ -v` | Test |

**Run all three checks before proposing a PR.**

## Commit format

```
type(scope): description
```

Valid scopes: `validate`, `action`, `ci`, `docs` (see `CONTRIBUTING.md`).

## Before opening a PR

1. Lint + format check + pytest pass locally.
2. Compliance Statement in the PR body — principles affected and how they are met.
3. If you changed `action.yml` inputs/outputs, state Principle II impact and
   semver bump type.
4. If you added a runtime Python dependency, include Principle VII justification.
5. State that changes are agent-generated when applicable.
6. Push the branch; confirm `git status` is clean.

A human maintainer must approve before merge.

## Hard stops — ask before proceeding

- Changing `action.yml` inputs or outputs
- Adding runtime Python dependencies
- Adding private host-organization registration or policy-sync metadata
- Ambiguous requirements
- Non-trivial pre-existing CI failures

## What this repo does not have

No host-organization policy bundles, private inventory metadata, or repository
secrets beyond the default `GITHUB_TOKEN` in CI. If a task assumes otherwise,
stop and confirm with a maintainer.
