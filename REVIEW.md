Independent review of lana-agents/conjugacy-separability PR #1 at d08148040200627f1f5191c7394e8a23b9f4cdbe

## Findings
1. **No Lean changes / no trust escapes**: the diff touches no `.lean` file (only the workflow, 5 scripts, `.orchestra/validation.sh`, README). No sorry/axiom/native_decide possible.
2. **Faithful port of iut PR #41**: I diffed the five scripts and the workflow against iut@82f5ee4. Differences are only repo-name/default-repo strings, the root-file header check (5 lines here, no blank line; matches `ConjugacySeparability.lean`, and `import-order` is green), the `$f`-only own/deps classification, and an added `shellcheck disable=SC2100`. Key formula identical: first 12 hex of sha256(lake-manifest.json ++ lean-toolchain). Default branch is `main` (verified via gh); the publish condition uses `refs/heads/main`.
3. **Manifest correctness**: packages are mathlib + its inherited deps (plausible, LeanSearchClient, importGraph, proofwidgets, aesop, Qq, batteries, Cli). All are excluded as "provided" by `lake exe cache get`, so only `.lake/build` of this repo is packed, including `.trace`/`.hash` (whole directory). The pack step skips manifest packages without `.lake/build` with a warning and records `notbuilt`. Parts are `split -b 1900M` (< 2 GiB). Old releases: keeps the newest `LAKE_CACHE_KEEP_OTHER`=2 others, deletes the rest with `--cleanup-tag`; stale assets of the same release are deleted.
4. **Security**: workflow-level `permissions: contents: read` is unchanged; only `lake-cache-publish` has `contents: write`, gated to main push/dispatch after `build`. The PR dry-run job uses `gh` read-only (`--dry-run`). All new actions are pinned by SHA (checkout v7.0.1, lean-action v1.7.1, same as iut). No untrusted input (PR title/branch) is interpolated into shell. (The pre-existing `build` job still uses unpinned `checkout@v5` / `lean-action@v1`; unchanged, optional follow-up.)
5. **Existing CI preserved**: the `build` job is unchanged (lean-action with default Actions cache, `--wfail`). `shell-lint` runs `bash -n` on every `scripts/*.sh` (plus shellcheck if available). I also ran `bash -n` locally on all scripts: OK.
6. **CI on the head**: all check runs for d081480 are green or skipped by design (build, shell-lint, import-order, lake-cache-dry-run, lake-cache-verify success on the PR run; publish skipped; the push run skips the dry-run).
7. **PR description**: accurate; says what to check after merge.

## Can only be verified after merge
- `lake-cache-publish` on main actually creates release `lake-cache-<key>` (needs the job-level `contents: write` to be honoured).
- `lake-cache-verify` green on main with `--strict` against the published release.
- The old-release cleanup path (needs more than 3 releases).

## Summary for the manager (suggested PR description)
Ports iut's downloadable lake build cache (iut PR #41, 82f5ee4) to this repository. After each successful build of `main`, CI publishes `.lake/build` of this repository (the manifest has only Mathlib and its dependencies, which `lake exe cache get` already provides) as release `lake-cache-<key>`, key = first 12 hex of sha256(lake-manifest.json ++ lean-toolchain); `scripts/fetch-lake-cache.sh` downloads it for agents. New jobs: `shell-lint` (bash -n + shellcheck), `import-order`, `lake-cache-dry-run` (PRs), `lake-cache-publish` (main only, the only job with `contents: write`), `lake-cache-verify`. The existing `build` job is unchanged; no Lean code changed; actions pinned by SHA. To check after merge: the release exists and `lake-cache-verify` is green on main.

VERDICT: APPROVE d08148040200627f1f5191c7394e8a23b9f4cdbe
