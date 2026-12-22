# conjugacy-separability

Conjugacy separability for free and orientable surface groups.

## Status

**Not started.** The repository is the initial project scaffold (a single commit,
2026-07-20). The library `ConjugacySeparability` contains only the placeholder module
`ConjugacySeparability/Basic.lean`, which has no declarations: there are no definitions or theorems yet
(and so no `sorry`, `axiom` or `admit`). Everything under *Goals* below is planned, not
formalised.

No lana-agents repository depends on this one: `iut` and its pinned lana-agents
dependencies do not `require` it.

## Goals

Formalise conjugacy separability for finitely generated free groups and for fundamental groups of compact orientable surfaces of genus at least two, together with its interpretation in their profinite completions.

Develop the normaliser/centraliser consequences needed to control profinite conjugates of discrete subgroups, including the ingredients used in IUT I, Theorem 2.6 and Corollary 2.8.

Mathlib already provides free groups, residual finiteness, subgroup normalisers, and categorical profinite completion; this project builds on that base.

## Established sources

* P. F. Stebe, *A residual property of certain groups* (1970).
* P. F. Stebe, *Conjugacy separability of certain Fuchsian groups* (1972).
* Ribes–Zalesskii, *Profinite Groups*.
* Stillwell, *Classical Topology and Combinatorial Group Theory*.

## Related repositories

Intended as an input to `tempered-fundamental-groups`, whose README lists it, but
`tempered-fundamental-groups` does not `require` it and does not use it.

## Layout

Lean 4 project pinned to `leanprover/lean4:v4.32.0` with Mathlib at `v4.32.0`
(commit `81a5d25`), its only direct dependency.
Library sources live under `ConjugacySeparability/`, and every file must be imported from
the root module `ConjugacySeparability.lean`.

```bash
lake exe cache get                       # fetch the Mathlib build cache
lake build                               # build the library
lake exe mk_all --lib ConjugacySeparability --git   # regenerate the root module after adding files
```

## Validation

`.orchestra/` tells the agent harness how to prepare the environment and how to
check that a change is complete:

* `before.sh` warms the Mathlib build cache before work starts.
* `validation.sh` checks the worktree is clean, that every `.lean` file is
  imported (`mk_all --check`), and that everything builds with warnings as
  errors (`lake build --wfail`).

Run it locally with `bash .orchestra/validation.sh`.

## Tracker

Work is tracked in taxis: [#14](https://taxis.lana.merten.dev/issues/14)

License: Apache 2.0 (see LICENSE).

## For agents: fast local builds

`lake exe cache get` covers Mathlib only. After every successful build of `main`, CI publishes
the build outputs of this repository as the public release `lake-cache-<key>`, where the key
hashes `lake-manifest.json` and `lean-toolchain`. Run

```bash
scripts/fetch-lake-cache.sh
```

instead of `lake exe cache get`: it runs `lake exe cache get`, downloads and extracts the
matching release with `curl` (no token; needs `xz`), and reports via `lake build --no-build`
which modules are not up to date (normally only those changed on your branch; `lake build`
rebuilds them). If your branch changed `lake-manifest.json` or `lean-toolchain`, the newest
release is used with a warning. See the comment at the top of the script for options.
