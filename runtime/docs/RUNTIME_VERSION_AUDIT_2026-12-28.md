# SINGULYAR EIR runtime and Pentad branch-integrity audit

**Date:** 2026-12-28  
**Repository:** `rtynbirf/polymath-os`  
**Inspected main HEAD:** `15a9653719506b355f0d270cad0ad110ac6dcd4e`

## Findings

### Runtime version and test-count claims

1. The executable kernel `runtime/src/singulyar_runtime.py` labels its module as **v0.3** and emits `kernel_version: v0.3` in trace events.
2. `runtime/README.md` identifies the EIR prototype as **v0.3.0**; `runtime/docs/LIMITATIONS.md` also describes the limitations as v0.3.
3. Root README's EIR v0.6 badge conflated the kernel with the separate “v0.6 Decree matching” algorithm generation.
4. Test-count claims conflicted: root README **295**, runtime README **40**, checker comment **123**. The checked-in generated `runtime/docs/TEST_REPORT.md` records **290 tests**, **4 skipped**, run on **2026-11-06**. This report is historical and does not prove current-main results.

### Pentad branch contamination (P0)

The main-branch `.github/workflows/pentad.yml` had an unfiltered `push` trigger and no job-level ref guard. Its writer commits `dm/ledger.jsonl` and `dm/state.json`, then pushes to `$GITHUB_REF_NAME`.

During the first documentation audit branch, the workflow appended a branch-local Pentad event and changed the PR HEAD. The main state remained at `chain.n=146`; the contaminated branch state advanced to `chain.n=147`. This directly demonstrated that the writer could mutate feature branches and invalidate exact-HEAD PR evidence.

## Changes in this PR

- Restrict Pentad's automatic push trigger to `main` and add a job-level `github.ref == 'refs/heads/main'` guard. This also prevents manual dispatch on a feature branch from writing there.
- Correct the EIR kernel version labels to v0.3 and explicitly separate Decree matching v0.6.
- Remove hard-coded 295/40/123 test-count claims; the test runner discovers tests dynamically.
- Add this audit record.
- Preserve the historical test report and all existing append-only ledger events. No state/ledger rewrite, force-push, release, or production mutation.

## Verification limits

The workflow guard is present on this branch before the documentation commits. The branch's Pentad state was re-read after that first guarded commit and remained at event 146. The earlier contaminated audit branch was closed and not merged; its event 147 remains only on that isolated branch.

A fresh local `make verify` / `make test` run could not be executed because outbound access to `github.com` was unavailable. The PR must receive exact-HEAD GitHub Actions evidence before merge. No claim is made that the runtime is production-ready.
