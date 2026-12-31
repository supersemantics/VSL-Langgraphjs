# Changelog

What changed in each release, and why. Newest first.

## 0.3.1 (2027-01-01, tag `v0.3.1`): the guide names the right vsl-core version

**Before:** the Install section said to depend on `@supersemantics/vsl-core` `^0.3.0`. This package needs `^0.4.0`, so npm installed two copies. `gatedNode` then didn't recognise a denial from a gate compiled with vsl-core's own `PlainJsReferenceAdapter`: the node still didn't run, but the graph crashed instead of going to the blocked step.

**After:** it says `^0.4.0`. The code is unchanged.

## 0.3.0 (2026-12-24, tag `v0.3.0`): works with vsl-core for JavaScript 0.4

**Before:** a rule that returned the text `"false"` or the number `1` passed. It required `@supersemantics/vsl-core` `^0.3.0`.

**After:** a rule must return `true` or `false`. Anything else throws a `TypeError` and the node does not run. It requires `@supersemantics/vsl-core` `^0.4.0`.

## 0.2.1 (2026-12-23, tag `v0.2.1`): Apache License 2.0

**Before:** the MIT License.

**After:** the Apache License 2.0, which also gives users a licence to any patents contributors hold on their work. Nothing else changes: the code behaves as in 0.2.0.

Versions up to 0.2.0 stay under the MIT License.

## 0.2.0 (2026-11-27, tag `v0.2.0`): vsl-corejs 0.3, no F2 claims

**Before:** vsl-langgraph required `@supersemantics/vsl-core` `^0.2.3`, and every gate in the README
and tests passed an `AssuranceBasis`. `LangGraphAdapter` read a monitor's or rule's source and warned
(`VSLGovernanceWarning`) when it claimed `F2Modification.FULL` but mentioned a hosted model API.

**After:** `@supersemantics/vsl-core` is `^0.3.0`. Gates are built without an assurance basis, and
the hosted-API heuristic, its tests and `tests/fixtures/hostedApiMonitor.ts` are removed. The
warning for a non-default `Fallback` stays. The README's F1/F2 section is now "What a gate reports",
and the ledger section shows `writeAction()` and `enforcement()`. Code that still passes
`assuranceBasis` keeps working, with one `DeprecationWarning` from vsl-core.

**Why:** vsl-core no longer takes a declared F2 level; enforcement is computed, not claimed.

## 0.1.3 (2026-11-13, tag `v0.1.3`): first release published from GitHub Actions, with provenance

The code is unchanged from 0.1.2.

**Before:** 0.1.2 was published by hand, the first time, because npm can only trust a workflow for a
package that already exists. It has no provenance.

**After:** this version is built, tested and published by `.github/workflows/publish.yml` when its tag
is pushed, through npm Trusted Publishing: no token is stored anywhere. npm shows a provenance
statement linking the package to the exact commit and workflow run that built it.

**Why:** anyone installing the package can check where it came from; and this first publish through
the workflow confirms the Trusted Publishing connection.

## 0.1.2 (2026-11-13, tag `v0.1.2`): published on npm

The first version on npm: `npm install @supersemantics/vsl-langgraph`. The code is unchanged from
0.1.1.

**Before:** installed from GitHub, with vsl-corejs from a Git URL pinned to `v0.2.0`.

**After:** `@supersemantics/vsl-core` is a normal dependency, `^0.2.3`, resolved from npm;
`package.json` names the repository and publishes publicly; and a pushed release tag publishes from
GitHub Actions through npm Trusted Publishing, with provenance (`.github/workflows/publish.yml`).

**Why:** installs from a registry, with a version range npm can share with an application's own
dependency on vsl-corejs, so there is one copy and `instanceof` works.

## 0.1.1 (2026-11-12, tag `v0.1.1`): vsl-corejs pinned to v0.2.0

**Before:** `@supersemantics/vsl-core` came from `github:supersemantics/vsl-corejs` with no ref,
so an install took whatever vsl-corejs's default branch was that day.

**After:** it is pinned to vsl-corejs's release tag, `github:supersemantics/vsl-corejs#v0.2.0`. An
application that also depends on vsl-corejs should name the same spec, so npm installs one copy:
`gatedNode` recognises a denial with `instanceof`, which needs the same copy on both sides.

**Why:** reproducible installs; tested against vsl-corejs 0.2.0.

**Also fixed:** `package-lock.json` pointed vsl-core at an old repository name, so `npm ci`
failed on a fresh clone. It is regenerated against the tag, over https.

**Also:** the docs no longer point to a separate hosted ledger package; they name the ledger stores this library's core ships with.

## 0.1.0

The first release.
