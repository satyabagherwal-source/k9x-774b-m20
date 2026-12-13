# Candidate Directive: Link Order Undefined References on aarch64 (BUG-BUILD-01)

- **Directive ID**: `CD-REV-3FDD1F`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `falkordb-falkordb`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`
- **Observed At**: 2026-12-13T11:07:04.228Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Never rely on behavior from multi-pass linkers (LLD/Gold) when writing cross-platform build scripts. Structure archive lists in strict consumer-to-dependency topological order, with dynamic runtimes placed at the terminal boundary.
```

## Identified Root Cause / Problem
1. `link_cxx_and_openssl()` was called *before* `link_redisearch()`. Because rustc emits `--as-needed`, GNU `ld` dropped `libstdc++.so` and `libssl.so` upon seeing no preceding unresolved symbols.
  2. Dependencies inside `deps/` were collected via alphabetical path sorting (`find_archives`). This placed low-level dependency archives like `_deps/fmt` before higher-level consumers like `VecSim`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
