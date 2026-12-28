# SINGULYAR EIR runtime version and verification audit

**Date:** 2026-12-28  
**Repository:** `rtynbirf/polymath-os`  
**Inspected main HEAD:** `15a9653719506b355f0d270cad0ad110ac6dcd4e`  
**Scope:** read-only source reconciliation; no runtime behavior, ledger, release, or production state changed.

## Findings

1. The executable kernel `runtime/src/singulyar_runtime.py` labels its module as **v0.3** and emits `kernel_version: v0.3` in trace events.
2. `runtime/README.md` identifies the EIR prototype as **v0.3.0**; `runtime/docs/LIMITATIONS.md` also describes the limitations as v0.3.
3. The root README labels the EIR runtime as **v0.6**, but its own section “v0.6 Decree matching” describes a distinct word-boundary/scope-filtering algorithm generation. That feature label must not be conflated with the kernel's version.
4. The test-count claims conflict:
   - Root README badge and quick-start/table claimed **295**.
   - `runtime/README.md` claimed **40**.
   - A comment in `scripts/check.py` claimed **123**.
   - The checked-in generated `runtime/docs/TEST_REPORT.md` records **290 tests**, **4 skipped**, run on **2026-11-06** with Python 3.12.16 on Linux.
5. The 2026-11-06 report is historical evidence only. It does not establish the test count or pass status on inspected main HEAD `15a9653719506b355f0d270cad0ad110ac6dcd4e`. The checker discovers tests dynamically; documentation should not assert a fixed current count without a fresh exact-HEAD run.

## Reconciled interpretation

- **Polymath OS release:** repository-level version (currently declared in the root README as v3.25.0).
- **EIR kernel implementation:** v0.3, as identified by the executable source and trace.
- **Decree matching:** v0.6 is a feature-generation label, not the EIR kernel semver.
- **Runtime test count:** dynamic; use the count emitted by the current exact-HEAD test run. The last saved report is 290 (2026-11-06), not a current-main certification.

## Changes in this audit PR

- Remove the misleading root README EIR v0.6 kernel label; identify the kernel as v0.3 and explicitly separate Decree matching v0.6.
- Remove hard-coded 295/40/123 test-count claims from the public README/checker commentary.
- Preserve the historical generated test report unchanged. No test report is regenerated or represented as a fresh run here.

## Verification status and limitation

Source reconciliation is complete. A fresh local `make verify` / `make test` run on this main SHA could not be executed from the audit environment because outbound access to `github.com` was unavailable. The PR's exact-HEAD GitHub Actions run must provide current execution evidence before merge. No claim is made that this audit PR has passed tests or that the runtime is production-ready.
