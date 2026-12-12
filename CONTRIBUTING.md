# Contributing to ANP

ANP (Agent Notarization & Negotiation Protocol) is an open specification. It is currently a **draft concept** (v0.3), which means the most valuable contributions right now are *design feedback* — challenging assumptions, finding gaps, and pressure-testing the protocol against real use cases.

## Setup

This is a documentation repository — no dependencies to install, no build. "Tests" means `script/check` (documentation validation: required files present, balanced code fences); CI runs it as the required check `docs-check`. Run the setup script once to activate the git hooks (`git config core.hooksPath .hooks`) and run the check:

```bash
script/setup
```

The `pre-push` hook blocks direct pushes to `main`/`master`; the `pre-commit` hook refuses commits made in the main clone instead of a worktree. Override the push block only when explicitly instructed:

```bash
ALLOW_PUSH_TO_MAIN=1 git push origin main
```

## Working on this repository

These rules apply to everyone, humans and AI agents (Claude, Codex, Copilot, …) alike.

### Git workflow

- **Never push directly to `main`.** All changes go through feature branches and pull requests: branch off `main`, open a PR, let `docs-check` pass, then merge.
- **Branch names** use a prefix: `feat/`, `fix/`, `refactor/`, `docs/`, `chore/`.
- **Conventional commits:** `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `release:`.
- **Never force-push** to a shared branch.
- **Never commit secrets** (`.env`, API keys, tokens, credentials).
- **Never skip hooks** (`--no-verify`).
- **No AI-attribution trailers.** Do not add `Co-Authored-By:` or "Generated with …" footers to commits or PR bodies. Commits use the configured git identity only.

### Pull requests

- Short title (under 70 characters) with a conventional prefix.
- One logical change per PR.
- Cite the affected spec section (e.g. `§9.4`) in the description.
- State the **trust impact** if the change shifts a trust root (chain account/consensus, terminal arbiter/panel, data availability); otherwise write "none".
- `docs-check` (CI) must be green before the PR is merged.

### Releases

Spec versions are released as **annotated git tags + GitHub Releases** (e.g. `v0.3`); there is no package registry. Never release without explicit instruction from a maintainer. Process: [`RELEASING.md`](./RELEASING.md).

## How to contribute

- **Discuss a design question** → open a [GitHub Issue](../../issues). Describe the scenario, the part of the spec it touches (cite the section, e.g. `§9.4`), and what you think is wrong, missing, or ambiguous.
- **Propose a change to the spec** → open a Pull Request against [`SPEC.md`](./SPEC.md). Keep each PR focused on one coherent change and explain the *why* in the description.
- **Report a real-world use case** → open an Issue that describes the scenario. Concrete scenarios sharpen the spec more than abstract debate.

## Issues

Every issue has a **Type** (Bug, Feature or Task); open issues have exactly
one **Progress** value, optionally a **Priority** (Urgent, High, Medium, Low),
and any number of tags (labels).

- Bug: behaves differently than intended, regressions included.
  Feature: changes what the product can do. Task: everything else.
- Progress: Needs triage (opened from outside, not yet reviewed), Accepted,
  Needs info (waiting for the reporter), In progress,
  Needs maintainer (waiting for a decision or approval), Blocked (external).
- Whoever sets Needs info, Needs maintainer or Blocked says in a comment what
  is missing.
- Blocked by another issue: set the "blocked by" dependency.
- Rejected issues are closed as "Not planned" or "Duplicate", with a comment.
- Set field values via the API only with `POST …/issue-field-values`, never
  with `PUT`.

New issues get their first Progress value automatically
(`.github/workflows/issue-progress.yml`). Details: byte5 engineering
standards, issue classification.

## What makes a good spec contribution

- **Be concrete.** Cite the section. Prefer "in §7.4 the N-party fork case is undefined because …" over "the contracting flow is unclear."
- **Respect the design goals** ([§3](./SPEC.md#3-design-goals--non-goals)): machine-first, anchor-don't-publish, DLT-neutral, identity-rooted, post-quantum-ready at the binding layer, privacy-preserving. A change that breaks one of these needs to justify the trade-off.
- **State the trust impact.** ANP is honest about residual trust roots (chain account/consensus, terminal arbiter/panel, data availability). If a change shifts trust, say so.
- **Keep normative language precise.** Use RFC 2119 keywords (MUST / SHOULD / MAY) the way the spec does.

## Scope

This repository is the **protocol specification**. Reference implementations, SDKs, and tooling will live in separate repositories and are coordinated via Issues here.

## Decision process

While the spec is a draft, changes are merged by the maintainers (byte5) after discussion. As the project matures we intend to move to a more formal, RFC-style process with versioned releases and a public changelog. Open an Issue if you'd like to help shape that process.

## Code of Conduct

Participation is governed by the [Code of Conduct](./CODE_OF_CONDUCT.md). Be constructive and assume good faith.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](./LICENSE).
