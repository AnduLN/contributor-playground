# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **not a software project** — there is no source code, build system, linter, or test suite. It is a
sandbox/playground repository used by the Kubernetes New Contributor Workshop (NCW) and similar events to teach
newcomers the mechanics of the Kubernetes contribution workflow: forking, branching, opening PRs and issues,
responding to Prow bot commands (`/lgtm`, `/approve`, `/assign`, `/sig`, `/kind`, etc.), and navigating
OWNERS-based review/approval.

Because there's nothing to compile, lint, or test, there are no corresponding commands to run. The only "task" in
this repo is creating/editing small Markdown (or arbitrary placeholder) files inside the correct directory and
opening a PR — this is the exercise itself, not incidental tooling.

## Repository layout

The repo is organized into one top-level directory per event, city, or conference (e.g. `seattle/`, `denver/`,
`shanghai/`, `barcelona/`, `sandiego/`, `oscon-2019/`, `bay-area-kube-day/`, `paris/`, `aotearoa/`, `australia/`).
Larger/recurring programs nest further by year or event edition (`japan/cndt-2021/`, `japan/ood-2022/`,
`india/k8s-blr-2021/`, `shanghai/2019/`, etc.).

Each event directory typically contains:
- `OWNERS` — Kubernetes-style OWNERS file (`approvers:` / `reviewers:`) scoping who can `/approve` and `/lgtm` PRs
  touching that directory via the Prow bot. This is how review permissions are delegated per table/cohort at an
  event — see "Editing OWNERS files" below.
- `README.md` — event-specific instructions for attendees.
- Attendee-created files — typically named after a GitHub handle (e.g. `jberkus.md`), added as the practice
  exercise. Content is arbitrary/throwaway; some directories also contain intentionally-planted typos for
  attendees to find and fix (see `exercises/README.md`).

Some directories use a `learners/` subfolder convention (see `remote/`, `india/remote/`) instead of a shared
`LEARNERS` file, specifically to avoid many attendees' PRs conflicting on the same file — each learner adds their
own `<github-handle>.md` under `learners/` rather than appending a line to a shared list.

Other top-level directories:
- `exercises/` — the actual exercise write-ups used to run a workshop: `issues.md` (issue-creation/triage
  exercise) and `prs.md` (PR creation/review exercise), plus `cla-vs-git-author.md` (fixing a CLA/git-author email
  mismatch via `git config` + `commit --amend --reset-author` + force-push) and a contribution-process diagram.
- `presentations/` — links to workshop slide decks (no local content to edit).
- `.github/PULL_REQUEST_TEMPLATE.md` — standard Kubernetes PR template (`/kind <...>` line, release-note block,
  docs block).

## Key convention: where to add/edit files

From the root `README.md`, this is the load-bearing rule for this repo:

- **Practicing on demand / no specific event assigned:** add your file under `remote/` (or `remote/learners/` per
  that directory's own README).
- **At a live event:** use the specific event directory you were told to use (e.g. `seattle/`, `denver/`).
- **Never edit files in the repository root** while practicing — root-level files (`README.md`,
  `CONTRIBUTING.md`, `OWNERS`, etc.) are the actual repo scaffolding, not exercise targets.

When adding a new attendee file, follow the existing pattern in that directory: a Markdown file named after your
GitHub handle, containing a short greeting/intro — mirror whatever sibling files in that directory already do
rather than inventing a new format.

## Editing OWNERS files

OWNERS files follow the standard Kubernetes/Prow schema:

```yaml
approvers:
  - github-handle
reviewers:
  - github-handle
```

Per `exercises/issues.md`, workshop facilitators populate an event's OWNERS file from attendee GitHub handles
collected at the start of a session (favoring anyone who has contributed to Kubernetes before as an approver), with
roughly 2 approvers and 2+ reviewers per table/cohort, then land that as its own PR before the hands-on exercises
begin. Approvers/reviewers listed in a directory's OWNERS file can only `/approve`/`/lgtm` PRs under that
directory, not elsewhere in the repo — this is what lets many independent tables/cohorts run the exercise
concurrently without stepping on each other's review permissions.

## Community/process context

- Governed by the Kubernetes Code of Conduct (`code-of-conduct.md`, CNCF CoC) and standard Kubernetes contributor
  process (`CONTRIBUTING.md`), including the Kubernetes CLA.
- Root `OWNERS` lists the repo-wide approvers; `SECURITY_CONTACTS` lists who to contact privately about security
  issues rather than filing a public issue.
