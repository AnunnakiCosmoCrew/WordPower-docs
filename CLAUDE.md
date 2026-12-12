# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

WordPower is a personal word notebook app built with Flutter (Web → iOS → Android). Users collect English words they encounter in daily life, and the app enriches them with definitions, pronunciation, CEFR levels, and semantic domains — then helps users learn through quizzes, flashcards, spelling drills, and spaced repetition.

**This repository (`WordPower-docs`) contains project documentation only.** The app lives in a separate repo.

## Production does not depend on a local machine

The founder's rule for every Luvita repository (2026-12-12): production is as independent of any
local environment as it can be. It is the Twelve-Factor App approach (all twelve factors, listed at
the end of this section) plus infrastructure as code.

Apply each point where it fits this repository. A static site, a library or an app that runs on
the user's own device has no live server, but its build and release still come from CI. Where a
point clashes with an older rule in this file, this section states the goal and the older rule
states today's setup: work towards the goal and don't break today's setup.

- Nothing that runs live needs the founder's Mac, an agent's workspace, or a file that only one
  machine holds.
- Build, test and deploy from the repository through CI (GitHub Actions). A deploy by hand from a
  laptop is the emergency path only, and each use is written down in the release's issue.
- Build once (a container image, or the stack's own artifact) and run that same build in every
  environment. Environments differ only in settings, never in code paths.
- Settings and secrets come from the environment and the hosting platform's secret store (Azure
  Key Vault on Azure, Secret Manager on Google Cloud, the platform's own secrets elsewhere), never
  from a file on one machine. Nothing secret is committed or logged.
- Cloud resources are created and changed from code kept in the repository (Bicep, Terraform or a
  script that is safe to run twice), not by hand in the portal. A step that still has to be done by
  hand is written down in the repository.
- Local development stays easy and is a copy of production for development, never a part of it.
- Where this repository still needs the founder's Mac today (a scheduled job, a token, a deploy by
  hand), that is a known gap, not the model: keep it working, add nothing new that needs it, and
  move it to CI when work touches it.
- A pull request that adds a step only one machine can do (a deploy or release by hand, a setting
  or secret in a local file, a path on one machine, a scheduled job on the Mac) says why in its
  body. The review treats a missing reason as a finding.

### The twelve factors here

All twelve Twelve-Factor rules, one line each for this repository. Where a line above already
says it, the list points there. This is a documentation repository with nothing deployed from
it, so the server factors say what holds here instead.

1. **Codebase:** this repository is the one home of WordPower's documents, ADRs and spikes;
   production code from a spike lands in `WordPower-app` (see `spikes/README.md`), never copied
   back and forth by hand.
2. **Dependencies:** the documents need no build. The spike and validation scripts have no
   dependency file today; a new script declares and pins what it needs, and nothing is assumed
   from the Mac.
3. **Config:** nothing secret is committed; a script reads its keys from the environment (for
   example `GEMINI_API_KEY` in `pipeline/validation/run_gemini_top1k.py`).
4. **Backing services:** none for the repository; a spike that calls an outside API reaches it
   through a key from settings.
5. **Build, release, run:** not a server here: a commit on `main` is the release, and nothing is
   built or published from it.
6. **Processes:** not a server here: nothing runs live from this repository.
7. **Port binding:** not a server here: nothing is served from this repository.
8. **Concurrency:** not a server here: the app's scaling is decided in `WordPower-app` and its
   ADRs (`adr/0002`, `adr/0003`).
9. **Disposability:** not a server here: a spike's run leaves its findings and data as committed
   files, so nothing depends on the machine it ran on.
10. **Dev/prod parity:** not a server here: what is read locally is what is on `main`.
11. **Logs:** not a server here: the repository keeps no logs, and each workflow's output is in
    its Actions run.
12. **Admin processes:** one-off tasks (a spike's measurement, a validation run) run from this
    repository's code with settings from the environment, and their results are committed here.

## Repository Map

| Repo | Purpose | Push to main? |
|------|---------|---------------|
| `AnunnakiCosmoCrew/WordPower-docs` (this repo) | Project docs, specs, competitive analysis | Yes — direct push |
| `AnunnakiCosmoCrew/WordPower-app` | Monorepo: Spring Boot backend + Flutter frontend | No — branch + PR only |

## Git Workflow (Trunk-Based Development)

`main` is the single integration branch. All code changes land via short-lived feature branches and squash-merge PRs.

### Docs repo (this repo)

Documentation changes are committed and pushed directly to `main`. No branch or PR needed.

### App repo (`AnunnakiCosmoCrew/WordPower-app`)

> The `WordPower-app` monorepo was created at the start of Phase 2 (April 2026). The conventions below apply from Phase 2 onwards.

**Never push directly to main** — always create a branch and PR, even for one-line changes.

#### Branch naming

`feature/wp-{N}-{slug}` where `{N}` is the GitHub Issue number (lowercase, e.g., `feature/wp-42-quick-capture-screen`).

#### Commit message format

`WP-{N} <type>[(<scope>)]: description`

Types: `feat`, `fix`, `chore`, `test`, `docs`, `refactor`

Examples:
- `WP-42 feat(notebook): add quick-capture word entry screen`
- `WP-15 fix(srs): correct interval calculation for hard-rated words`
- `WP-8 test: reproduce dictionary lookup timeout bug`

#### Issue workflow, bug fixes, branch protection

`WordPower-app/CLAUDE.md` and its skills (`wp-issue-start`, `wp-bug-fix`, `wp-pr-open`) are the
source of truth: worktrees, draft-first PRs, the four board fields, and the enforced checks.
Board: `gh project item-add 11 --owner AnunnakiCosmoCrew --url <issue-url>`.

## Project Management

- **Issue tracking**: GitHub Issues on the app repo + GitHub Projects board
- **Estimation**: Fibonacci story points (0, 1, 2, 3, 5, 8, 13) on the board's "Estimate" field
- **Architecture decisions**: Documented in `WordPower-docs` repo
