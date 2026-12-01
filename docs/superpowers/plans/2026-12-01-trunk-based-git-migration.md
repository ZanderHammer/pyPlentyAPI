# Trunk-Based Git Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Migrate pyPlentyAPI from a `staging`→`main` flow to trunk-based development on `main`, with tag-based releases, a manually dispatched pre-release pipeline, and GitHub branch protection — without losing the 6 work commits currently stranded on `staging`.

**Architecture:** One-time reconciliation: rebase the `staging`-only commits onto `origin/main`, rework the CI into three GitHub workflows (`ci.yml`, `prerelease.yml`, `release.yml`), land everything via a single PR using "Rebase and merge", then protect `main`, delete the old branches, and re-point the `v0.5.0` tag so the first tag-based release publishes 0.5.0.

**Tech Stack:** Git (rebase, tags), GitHub Actions (YAML), `gh` CLI (authenticated as ZanderHammer, ADMIN, token scopes include `repo` and `workflow`), uv + pytest, commitizen.

**Spec:** `docs/superpowers/specs/2026-12-01-trunk-based-git-design.md` (approved 2026-12-01)

## State at Plan Time (verify before starting)

- Origin: `github.com/ZanderHammer/pyPlentyAPI`, default branch `main`, tip `5d112d9`, pyproject version `0.4.0`. Only one workflow on GitHub: `Release` (triggers on push to `main`).
- Local HEAD is on `staging`, tip `d150e24`, **12 commits ahead** of `origin/main` after committing this plan: 6 work commits (`304e219` deprecated-endpoint removals, `91dea83` commitizen alpha cap, `99c60d7` bump to 0.5.0, `b1d1d77`+`97a47a6`+`6996924` Codeberg prerelease CI) + 5 design-doc commits + this plan.
- Tag `v0.5.0` → `99c60d7` (staging-side, **never released**; PyPI latest is 0.4.0 under dist name `plentymarkets-api-client`); tag `v0.5.1.dev15` → `6996924` (orphaned after migration; GitHub release entry of the same name was imported from Codeberg).
- Local branches `feature/stock-full-coverage`, `refactor/pim-module-split` and the three branches below are all fully merged into the pre-rebase `staging`.
- Remote branches to delete later: `origin/staging`, `origin/feature/order-items-transactions`, `origin/feature/order-lifecycle-statuses`, `origin/refactor/orders-module-split`.

## Global Constraints

- Conventional commits enforced by the commit-msg hook; every commit message below is pinned verbatim — use it or the hook rejects.
- The repo stays in the 0.x alpha range: automatic version computation is PATCH-only, never MINOR/MAJOR.
- After Task 3, no `.forgejo/` directory and no Codeberg/GITEA API usage may exist anywhere in the repo.
- Workflow style follows the existing `Release` workflow: `actions/checkout@v5`, uv installed via `curl -LsSf https://astral.sh/uv/install.sh`, `uv sync --extra dev`, `uv run pytest`.
- PyPI distribution name is `plentymarkets-api-client` (import name `plentymarkets` — do not confuse them in verification URLs).
- Never push directly to `main`. Everything, including this migration, lands via PR with "Rebase and merge". Branch protection is only applied *after* the migration PR is merged.
- PyYAML is available via `uv run python`. Note: `yaml.safe_load` parses the YAML key `on:` as boolean `True` — validate triggers with `grep`, not by indexing `d['on']`.

## Review Focus

1. **Accidental release during migration** — merging/pushing must never fire the old push-to-main `Release` workflow. Pinned in Task 6: after the merge, `gh run list --workflow=release.yml` must show no new run.
2. **No-op pre-release publishing** — with no version-bumping commits since the last tag, the prerelease workflow must skip (publish nothing). Pinned in Task 3: the `NO_COMMITS_TO_BUMP` guard and PATCH-cap block are ported verbatim; structural grep step verifies both.
3. **Tag/pyproject version mismatch** — a `v*` tag whose version differs from `pyproject.toml` must fail the release instead of publishing a wrong version. Pinned in Task 4: a dedicated assertion step, verified structurally; the happy path is exercised live by the `v0.5.0` push in Task 9.
4. **Required-check name mismatch** — the protection requires a status check named `test`; it must exactly match the job id in `ci.yml`. Pinned in Task 2 (job id `test`) and cross-checked in Task 7's verification.
5. **Rebase conflict on `pyproject.toml`** — the only file touched by both sides (main: repository URLs; staging: version + commitizen section). Pinned in Task 1: contingency step with the keep-both resolution.

---

### Task 1: Rebase `staging` onto `origin/main`

**Files:** none created; rewrites the 12 local commits onto `5d112d9`.

**Interfaces:**
- Consumes: clean working tree on `staging` (tip `d150e24`), `origin/main` at `5d112d9`.
- Produces: local `staging` = `origin/main` + 12 commits, tree containing `.forgejo/workflows/prerelease.yml` (staging-side) **and** `.github/workflows/release.yml` (main-side), pyproject version `0.5.0`.

- [ ] **Step 1: Verify clean state**

Run: `git fetch origin && git status --porcelain && git log --oneline -1`
Expected: empty porcelain output; HEAD is `d150e24 docs: fix staging-only commit count in migration design`.

- [ ] **Step 2: Rebase**

Run: `git rebase origin/main`
Expected: `Successfully rebased and updated refs/heads/staging.` — no conflicts.

- [ ] **Step 3: Conflict contingency (only if Step 2 stops)**

The only plausible conflict is `pyproject.toml` (main changed repository-URL lines, the replayed commits change the `version =` line and the `[tool.commitizen]` section). Resolution: keep **both** sides — URL lines from `origin/main`, version/commitizen values from the replayed commit. Then `git add pyproject.toml && git rebase --continue`. Any other file conflicting means something drifted from this plan — stop and re-verify the state above instead of guessing.

- [ ] **Step 4: Verify the replayed history and tree**

Run all; expected outputs:
```bash
git log --oneline origin/main..HEAD | wc -l   # 12
git show HEAD:pyproject.toml | grep -m1 '^version'   # version = "0.5.0"
git ls-tree HEAD .forgejo/   # only .forgejo/workflows/prerelease.yml — release.yml must be gone
git cat-file -e HEAD:.github/workflows/release.yml && echo ok   # ok
```

- [ ] **Step 5: Run the test suite**

Run: `uv run pytest`
Expected: all tests pass (same suite the PR CI will run).

No commit — the rebase rewrote the existing 12.

### Task 2: Add `ci.yml` (PR-only test workflow, job `test`)

**Files:**
- Create: `.github/workflows/ci.yml`

**Interfaces:**
- Produces: workflow `CI`, job id **`test`** — this exact id is the required status-check context in Task 7.

- [ ] **Step 1: Write the workflow**

Exact content:

```yaml
name: CI

on:
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v5

      - name: Install uv
        run: |
          curl -LsSf https://astral.sh/uv/install.sh | sh
          echo "$HOME/.local/bin" >> $GITHUB_PATH

      - name: Install dependencies
        run: uv sync --extra dev

      - name: Run tests
        run: uv run pytest
```

- [ ] **Step 2: Validate structure**

Run: `uv run python -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml'))"`
Expected: exit 0. Also `grep -c pull_request .github/workflows/ci.yml` → `1` (the trigger, nothing else), `grep '^      - main' .github/workflows/ci.yml` → 1 hit, and no `push:` line anywhere in the file.

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/ci.yml
git commit -m "ci: add pull-request test workflow"
```

### Task 3: Port the pre-release workflow to GitHub Actions, delete `.forgejo/`

**Files:**
- Create: `.github/workflows/prerelease.yml`
- Delete: `.forgejo/workflows/prerelease.yml` (the whole `.forgejo/` tree disappears with it)

**Interfaces:**
- Consumes: `.forgejo/workflows/prerelease.yml` — the version-computation logic (`NO_COMMITS_TO_BUMP` guard, PATCH cap, `X.devN` suffixing via `github.run_number`, ephemeral pyproject rewrite) is ported **verbatim**; only the trigger and the release-attachment step change.
- Produces: workflow `Pre-release`, manually dispatchable (`workflow_dispatch`).

- [ ] **Step 1: Write the workflow**

Exact content:

```yaml
name: Pre-release

on:
  workflow_dispatch:

concurrency:
  group: prerelease
  cancel-in-progress: true

jobs:
  prerelease:
    runs-on: ubuntu-latest
    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0

      - name: Install uv
        run: |
          curl -LsSf https://astral.sh/uv/install.sh | sh
          echo "$HOME/.local/bin" >> $GITHUB_PATH

      - name: Install dependencies
        run: uv sync --extra dev

      - name: Run tests
        run: uv run pytest

      - name: Compute next version
        id: next
        run: |
          set +e
          AUTO_OUTPUT=$(uv run cz bump --dry-run 2>&1)
          AUTO_STATUS=$?
          set -e
          echo "$AUTO_OUTPUT"

          if [ $AUTO_STATUS -ne 0 ] || echo "$AUTO_OUTPUT" | grep -q "NO_COMMITS_TO_BUMP"; then
            echo "No version-bumping commits since the last release -- skipping pre-release."
            echo "skip=true" >> "$GITHUB_OUTPUT"
            exit 0
          fi

          # This project stays on PATCH-only automatic bumps while in alpha
          # (see CLAUDE.md) -- minor/major bumps are only ever run
          # explicitly by a maintainer, even if a feat:/breaking commit
          # landed since the last tag and would otherwise justify one.
          PATCH_OUTPUT=$(uv run cz bump --dry-run --increment PATCH 2>&1)
          echo "$PATCH_OUTPUT"
          NEXT=$(echo "$PATCH_OUTPUT" | grep '^bump: version' | awk -F'→' '{print $2}' | xargs)
          CURRENT=$(echo "$PATCH_OUTPUT" | grep '^bump: version' | awk -F'[ →]+' '{print $3}')
          if [ -z "$NEXT" ] || [ "$NEXT" = "$CURRENT" ]; then
            echo "Could not determine a version newer than the last release -- skipping pre-release."
            echo "skip=true" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          echo "skip=false" >> "$GITHUB_OUTPUT"
          echo "version=${NEXT}.dev${{ github.run_number }}" >> "$GITHUB_OUTPUT"

      - name: Set ephemeral build version
        if: steps.next.outputs.skip == 'false'
        run: |
          python3 - "${{ steps.next.outputs.version }}" <<'EOF'
          import re
          import sys

          version = sys.argv[1]
          content = open("pyproject.toml").read()
          content = re.sub(
              r'(?m)^(version = )"[^"]+"',
              rf'\1"{version}"',
              content,
              count=1,
          )
          open("pyproject.toml", "w").write(content)
          EOF

      - name: Build distribution
        if: steps.next.outputs.skip == 'false'
        run: uv build

      - name: Publish pre-release to PyPI
        if: steps.next.outputs.skip == 'false'
        env:
          UV_PUBLISH_TOKEN: ${{ secrets.PYPI_TOKEN }}
        run: uv publish

      - name: Create GitHub pre-release and upload artifacts
        if: steps.next.outputs.skip == 'false'
        uses: softprops/action-gh-release@v2
        with:
          tag_name: v${{ steps.next.outputs.version }}
          name: v${{ steps.next.outputs.version }}
          body: "Automated dev pre-release (commit ${{ github.sha }})."
          prerelease: true
          files: dist/*
```

- [ ] **Step 2: Delete the Codeberg workflow tree**

Run: `git rm .forgejo/workflows/prerelease.yml`
Expected: `.forgejo/` no longer exists in the tree (it held only this file after Task 1).

- [ ] **Step 3: Validate structure and absence of Codeberg remnants**

Run: `uv run python -c "import yaml; yaml.safe_load(open('.github/workflows/prerelease.yml'))"` → exit 0.
Run: `grep -Eic 'codeberg|gitea' .github/workflows/prerelease.yml` → `0`.
Run: `grep -c 'workflow_dispatch\|NO_COMMITS_TO_BUMP\|--increment PATCH\|github.run_number\|action-gh-release' .github/workflows/prerelease.yml` → each pattern present at least once.
Run: `git ls-files .forgejo` → empty.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/prerelease.yml
git commit -m "ci: port prerelease workflow to GitHub Actions with manual trigger"
```

### Task 4: Rework `release.yml` to cut releases from `v*` tags

**Files:**
- Modify: `.github/workflows/release.yml` (the GitHub-ported version already in the tree after Task 1)

**Interfaces:**
- Consumes: existing steps (uv, pytest, build, PyPI publish, changelog extraction, existing-release guard, `softprops/action-gh-release@v2`) — unchanged; they already key off `steps.version.outputs.version` / `.tag`.
- Produces: workflow `Release` triggered by `push: tags: ['v*']`, where `steps.version.outputs.version` = tag minus the leading `v` and `.tag` = the tag itself.

- [ ] **Step 1: Replace the trigger block**

The file currently starts:

```yaml
name: Release

on:
  push:
    branches:
      - main
```

Replace the `on:` block with:

```yaml
on:
  push:
    tags:
      - "v*"
```

- [ ] **Step 2: Replace the version-extraction step and add the sanity check**

Replace the current `Extract version` step (which greps `pyproject.toml`) with these two steps, in this order:

```yaml
      - name: Extract version from tag
        id: version
        run: |
          TAG="${GITHUB_REF_NAME}"
          VERSION="${TAG#v}"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      - name: Assert tag matches pyproject version
        run: |
          PYPROJECT=$(grep '^version' pyproject.toml | head -1 | cut -d'"' -f2)
          if [ "$PYPROJECT" != "${{ steps.version.outputs.version }}" ]; then
            echo "Tag ${{ steps.version.outputs.tag }} does not match pyproject version $PYPROJECT -- refusing to release." >&2
            exit 1
          fi
```

Leave every later step untouched (they already use `steps.version.outputs.*`).

- [ ] **Step 3: Validate structure**

Run: `uv run python -c "import yaml; yaml.safe_load(open('.github/workflows/release.yml'))"` → exit 0.
Run: `grep -B1 -A2 'tags:' .github/workflows/release.yml` → shows `- "v*"` under `push:`.
Run: `grep -c 'branches' .github/workflows/release.yml` → `0`.
Run: `grep -c 'Extract version from tag\|Assert tag matches' .github/workflows/release.yml` → both present.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/release.yml
git commit -m "ci: cut releases from version tags instead of main pushes"
```

### Task 5: Update the branch policy in `.claude/CLAUDE.md`

**Files:**
- Modify: `.claude/CLAUDE.md` — the "Branch workflow" bullet (the `staging` rule) and the `.forgejo` reference in the version-bump bullet

**Interfaces:**
- Produces: the documented trunk-based policy + release process that future sessions read.

- [ ] **Step 1: Replace the branch-policy bullet**

Replace the existing bullet (line ~30):

```markdown
- **Branch workflow:** All changes must branch off `staging` and be merged back into `staging`. `main` is protected and only updated via merges from `staging`.
```

with:

```markdown
- **Branch workflow (trunk-based):** `main` is the only long-lived branch. Branch short-lived `feature/*`/`refactor/*` branches off `main`, rebase onto `main`, and merge via GitHub PR ("Rebase and merge"). `main` is protected: merging requires a PR plus a green `test` CI check.
- **Releases are cut by tag, not by merge.** On `main`: `uv run cz bump --increment PATCH` (creates the bump commit and the `vX.Y.Z` tag), then push branch and tag; the tag push triggers the release workflow (tests → PyPI → GitHub release). Dev pre-releases (`X.devN` on PyPI) are published only manually by dispatching the "Pre-release" workflow (Actions UI or `gh workflow run`).
```

- [ ] **Step 2: Fix the stale prerelease path reference**

In the PATCH-only versioning bullet (~line 25), replace `.forgejo/workflows/prerelease.yml` with `.github/workflows/prerelease.yml`.

- [ ] **Step 3: Verify no staging references remain in the living docs**

Run: `grep -i staging .claude/CLAUDE.md`
Expected: no matches. (Historical files under `docs/superpowers/` may still mention it — they are dated records and stay untouched.)

- [ ] **Step 4: Commit**

```bash
git add .claude/CLAUDE.md
git commit -m "docs: trunk-based branch policy in Claude guide"
```

### Task 6: Land the migration via PR with "Rebase and merge"

**Files:** none (git/gh operations only).

**Interfaces:**
- Consumes: rebased branch (Tasks 1–5), `ci.yml` job `test`.
- Produces: `origin/main` containing the full migration with **GitHub-rewritten SHAs**; local `main` synced to it. The temp branch is deleted.

- [ ] **Step 1: Pre-push test gate**

Run: `uv run pytest` → all pass (nothing since Task 1 changed Python code, but this is the state CI will see).

- [ ] **Step 2: Push to a temp branch and open the PR**

```bash
git push origin HEAD:refs/heads/chore/trunk-migration
gh pr create --repo ZanderHammer/pyPlentyAPI \
  --base main --head chore/trunk-migration \
  --title "chore: migrate to trunk-based git workflow" \
  --body "Rebases the staging-only work onto main and switches to trunk-based development: PR-only CI, manually dispatched pre-releases, tag-based releases. See docs/superpowers/specs/2026-12-01-trunk-based-git-design.md"
```

Expected: PR URL. The push itself must trigger nothing (no workflow listens on that branch).

- [ ] **Step 3: Wait for the CI check, then merge with rebase**

```bash
gh pr checks chore/trunk-migration --repo ZanderHammer/pyPlentyAPI --watch   # expect: test ✓
gh pr merge chore/trunk-migration --repo ZanderHammer/pyPlentyAPI --rebase --delete-branch
```

Expected: `Rebased and merged` — linear history, no merge commit, temp branch deleted. GitHub rewrites the SHAs, so local commits are now stale copies of the same changes.

- [ ] **Step 4: Sync local main and verify nothing published itself**

```bash
git fetch origin --prune --tags
git checkout main
git reset --hard origin/main
git log --oneline -3          # migration tip on top, new SHAs
gh run list --repo ZanderHammer/pyPlentyAPI --workflow=release.yml --limit 1
```

Expected: the last `Release` run is still the old one from 2026-11-25 (`ci: bump actions/checkout to v5`). **No new run** — proof the merge didn't fire the old push-to-main release (Review Focus #1).

### Task 7: Protect `main` and lock the merge method

**Files:** none in-repo; two `gh api` calls.

**Interfaces:**
- Consumes: status-check context `test` (Task 2's job id).
- Produces: protected `main` (PR + green `test` + up-to-date branch required, force pushes blocked, rules enforced for admins) and rebase-merge as the only allowed merge method.

- [ ] **Step 1: Apply branch protection**

```bash
gh api -X PUT repos/ZanderHammer/pyPlentyAPI/branches/main/protection --input - <<'EOF'
{
  "required_status_checks": {
    "strict": true,
    "contexts": ["test"]
  },
  "enforce_admins": true,
  "required_pull_request_reviews": null,
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false
}
EOF
```

(`strict: true` requires PR branches to be up-to-date with `main` — matches the rebase-before-merge policy. No approval requirement: solo project, GitHub doesn't count self-approvals.)

- [ ] **Step 2: Lock the merge method to rebase**

```bash
gh api -X PATCH repos/ZanderHammer/pyPlentyAPI \
  -F allow_rebase_merge=true \
  -F allow_merge_commit=false \
  -F allow_squash_merge=false
```

- [ ] **Step 3: Verify (Review Focus #4)**

```bash
gh api repos/ZanderHammer/pyPlentyAPI/branches/main/protection --jq '.required_status_checks.contexts, .enforce_admins.enabled'
```
Expected: `["test"]` and `true`.
```bash
gh api repos/ZanderHammer/pyPlentyAPI --jq '{rebase: .allow_rebase_merge, merge: .allow_merge_commit, squash: .allow_squash_merge}'
```
Expected: `{"rebase": true, "merge": false, "squash": false}`. If `contexts` ≠ `["test"]`, fix before proceeding — a mismatched context would block all future merges.

### Task 8: Delete the old branches

**Files:** none (git operations only).

**Interfaces:**
- Consumes: migration merged (Task 6) — all listed branches are fully contained in `origin/main` (verified against the pre-rebase `staging` at plan time).
- Produces: `main` as the only branch, locally and on origin.

- [ ] **Step 1: Delete local branches**

```bash
git branch -D staging feature/order-items-transactions \
  feature/order-lifecycle-statuses feature/stock-full-coverage \
  refactor/orders-module-split refactor/pim-module-split
```

(`-D` because their SHAs predate the GitHub rebase — mergedness was verified at plan time, not against the rewritten history.)

- [ ] **Step 2: Delete remote branches**

```bash
git push origin --delete staging feature/order-items-transactions \
  feature/order-lifecycle-statuses refactor/orders-module-split
git fetch --prune
```

- [ ] **Step 3: Verify**

Run: `git branch -a`
Expected: `main` plus `remotes/origin/main` (+ `remotes/origin/HEAD`) only.

### Task 9: Re-point `v0.5.0`, purge the orphaned dev tag, publish 0.5.0

**Files:** none (tag operations + release verification).

**Interfaces:**
- Consumes: `origin/main` post-merge; `release.yml` from Task 4; `PYPI_TOKEN` secret (proven working — the workflow published 0.4.0-era runs before).
- Produces: GitHub release `v0.5.0` at the rebased bump commit; PyPI `0.5.0` published; no `v0.5.1.dev15` refs left.

- [ ] **Step 1: Find the rebased bump commit and re-tag**

```bash
BUMP=$(git log origin/main --format='%H %s' | grep -F 'bump: version 0.4.0 → 0.5.0' | awk '{print $1}')
git tag -d v0.5.0
git tag v0.5.0 "$BUMP"
git log --oneline -1 "$BUMP"   # confirm it is the bump commit on main
```

- [ ] **Step 2: Push the tag (force — the old remote tag points at a pre-rebase commit)**

```bash
git push origin v0.5.0 --force
gh run list --repo ZanderHammer/pyPlentyAPI --workflow=release.yml --limit 1
```
Expected: a new `Release` run for the `v0.5.0` tag push. Watch it: `gh run watch <id>` → success. (Tags are not covered by branch protection.)

- [ ] **Step 3: Purge the orphaned dev tag and its imported release entry**

```bash
git tag -d v0.5.1.dev15
gh release delete v0.5.1.dev15 --repo ZanderHammer/pyPlentyAPI --yes
git push origin :refs/tags/v0.5.1.dev15 2>/dev/null || true   # only needed if the ref survived the release delete
git ls-remote --tags origin | grep -c dev15   # 0
```

- [ ] **Step 4: Verify the release end-to-end (Review Focus #3 happy path)**

```bash
gh release view v0.5.0 --repo ZanderHammer/pyPlentyAPI   # published, changelog body, dist artifacts
curl -s https://pypi.org/pypi/plentymarkets-api-client/json | grep -o '"version":"0.5.0"'   # match (PyPI indexing may lag a minute — retry)
```

Expected: release exists with the 0.5.0 changelog entry and artifacts; PyPI reports 0.5.0.

- [ ] **Step 5: Note the new operating manual for the maintainer**

No command to run — state in the completion report:
- Release: on `main`, `uv run cz bump --increment PATCH`, then `git push origin main` and `git push origin vX.Y.Z`.
- Dev build: `gh workflow run Pre-release.yml --repo ZanderHammer/pyPlentyAPI` (or Actions UI).
- Everything else: short-lived branch → PR → green `test` → "Rebase and merge".

---

## Post-Plan Self-Review Notes

- Spec coverage: reconciliation (T1), CI trio (T2–4), docs policy (T5), PR-based landing (T6), protection (T7), branch cleanup (T8), tags/release (T9) — all design sections map to tasks; no gaps found.
- The plan deletes remote feature branches although the spec names them only as local — consistent with the spec's no-stale-refs intent; flagged here so the maintainer can veto.
- Remote deletion of `v0.5.1.dev15`'s GitHub release entry goes beyond the spec's "delete the tag" because the release was imported to GitHub pointing at an orphaned SHA; included for the same reason.
