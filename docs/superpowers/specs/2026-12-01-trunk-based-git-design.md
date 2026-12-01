# Trunk-Based Git Workflow — Design

Date: 2026-12-01
Status: awaiting maintainer approval

## Intent & why

pyPlentyAPI is a solo project that recently moved from Codeberg to GitHub.
The two-branch `staging` → `main` flow is overhead without benefit here, and
releases should be deliberate acts (tagging) instead of side effects of
merging. Target: trunk-based development on `main`, linear history via
rebase, releases cut by pushing a `v*` tag.

## Goals

- `main` is the only long-lived branch; feature/refactor branches are
  short-lived, rebased onto `main`, and merged directly into `main`.
- Releases are cut by pushing a `v*` tag (created by `cz bump`).
- Dev pre-releases (`0.x.y.devN`) remain available — ported from Codeberg
  Actions to GitHub Actions — but are published **only on manual trigger**
  (`workflow_dispatch`), never automatically on `main` pushes.
- No work is lost: the 32 commits currently only on `staging`
  (Orders Phase 4, version 0.5.0) land on `main`.

## Non-goals

- Rewriting historical plans/specs under `docs/superpowers/` that mention
  `staging` — they are dated records, not living documents.
- Changing the PATCH-only bump policy or any packaging/versioning rules.

## Approaches considered

**One-time reconciliation of `staging` → `main`:**
rebase the 32 `staging` commits onto `origin/main` (chosen) vs. one final
merge commit. Rebase gives the linear history the new workflow promises and
the only cost is re-pointing the `v0.5.0` tag — it was never released from
`main` (PyPI's latest is 0.4.0), so retagging is safe. The `main`-only
commits (release-workflow port, link updates) touch disjoint files, so the
rebase is expected to be conflict-free.

**Dev pre-releases:** drop them (rejected — maintainer wants to keep them)
vs. port to GitHub Actions (chosen): trigger **manually** via
`workflow_dispatch` (Actions UI or `gh workflow run`), keep the
`.devN`-suffix scheme and the PATCH cap, publish to PyPI + a GitHub
prerelease entry with artifacts, replacing all Codeberg API usage.

## Design

### CI layout after migration (all under `.github/workflows/`)

- `ci.yml` — **new**: `uv run pytest` on every push to `main` and every PR
  targeting `main`. Slim; tests only, matching what the release pipelines
  run today.
- `prerelease.yml` — **ported** from `.forgejo/workflows/prerelease.yml`:
  on `workflow_dispatch` only, run tests, compute the next PATCH version
  (`cz bump --dry-run --increment PATCH`, skip on `NO_COMMITS_TO_BUMP`),
  set ephemeral `X.devN` version (N = run number), build, publish to PyPI,
  create a GitHub **prerelease** (`softprops/action-gh-release@v2`,
  `prerelease: true`) with the dist artifacts. No Codeberg/GITEA usage.
- `release.yml` — **reworked**: triggered by `push: tags: ['v*']` instead of
  push to `main`. Version comes from the tag; a sanity check asserts
  tag version == `pyproject.toml` version (fail otherwise). Then tests,
  build, publish to PyPI, and a GitHub release with the matching
  `CHANGELOG.md` entry and artifacts (current steps otherwise unchanged).
- `.forgejo/` is deleted entirely once the port lands.

### Release process (documented in `.claude/CLAUDE.md`)

1. On `main`: `uv run cz bump --increment PATCH` — commits the bump and
   creates the `vX.Y.Z` tag (`tag_format = "v$version"`).
2. `git push origin main`, then `git push origin vX.Y.Z`.
3. The tag push triggers `release.yml` → tests, PyPI, GitHub release.
4. Plain `main` pushes (no tag) trigger only `ci.yml`. Dev builds are
   published by manually dispatching the Pre-release workflow (Actions
   UI or `gh workflow run`).

### Branch policy (replaces the `staging` rule in `.claude/CLAUDE.md`)

Branch short-lived feature/refactor branches off `main`, rebase onto
`main` before merging, merge directly into `main`. There is no
integration branch. `main` should stay releasable at all times.

### One-time migration, in order

1. Rebase `staging` onto `origin/main` (expected conflict-free — disjoint
   files; verify the result).
2. Commit the CI rework on the rebased branch: prerelease port to
   `.github/`, release tag trigger, new `ci.yml`, delete `.forgejo/`,
   and the updated branch policy in `.claude/CLAUDE.md`.
3. Fast-forward `main` and push **once** — only now, so the old
   main-push release workflow never fires on migrated history.
4. Delete `staging` (local + origin) and the already-merged local
   `feature/*`, `refactor/*` branches; sync local `main`.
5. Re-point `v0.5.0` at the rebased bump commit (force-push the tag),
   delete the orphaned `v0.5.1.dev15` tag (local + origin; its PyPI build
   stays, dev builds are ephemeral), push `v0.5.0` → first tag-based
   release publishes 0.5.0.

### Manual step outside the repo

GitHub branch protection on `main` must allow direct pushes (trunk-based
solo flow) and not block tag pushes. To be adjusted by the maintainer in
repo settings (or via `gh api`) right before the migration push.

## Constraints

- Conventional commits are enforced by the commit-msg hook; all migration
  commits must pass it.
- PyPI versions already published (up to 0.4.0, plus `0.5.1.dev15`) are
  immutable; nothing here republishes them.
- `v0.5.0` retagging is safe only because no release was ever cut from it.
