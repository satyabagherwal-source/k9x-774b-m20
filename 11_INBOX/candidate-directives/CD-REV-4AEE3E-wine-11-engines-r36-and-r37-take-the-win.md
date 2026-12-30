# Candidate Directive: Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with

- **Directive ID**: `CD-REV-4AEE3E`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `gauthierpiarrette-highball`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/gauthierpiarrette-highball-learnings.md`
- **Observed At**: 2026-12-30T00:58:58.491Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
When implementing operations in `Tests/HighballKitTests/BundledEngineTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gauthierpiarrette/highball. All inputs crossing module boundaries must be explicitly verified before state persistence.
```

## Identified Root Cause / Problem
Prevents defects observed in production commit `1c12b238`: Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with patches 0055 to 0058 and a MoltenVK with idtech-features. Neither revision has shipped (v0.10.32 carries r34 and r35 only, and the app reads engine manifests from its bundle), so they change in place as on the morning of 2026-12-25. The Wine (build-engine run 51853265097, engine-wine-11.0-20261225T230017Z-main-0055-0058, sha256 ac3212fd, 335,795,010 bytes) adds four patches to the build they had: 0055 lets an msync WaitAll on an abandoned mutex return instead of spinning, 0056 is upstream Wine a55cddce98 (Paul Gofman), RtlVirtualUnwind2 with NULL outputs, one of the changes a player needed for Forza Horizon 4 (highball#268), 0057 runs a rotate or shift with an F2 or F3 prefix under Rosetta as x86 does (Men of War, highball-db#1480), and 0058 lets HB_VK_VENDOR_ID, HB_VK_DEVICE_ID and HB_VK_DRIVER_VERSION change the GPU identity Vulkan reports for an Apple GPU (DOOM Eternal, highball#666), nothing without them. The MoltenVK (build-moltenvk run 51853196073, sha256 07e2d3be, 1,736,932 bytes) is r34's and r35's with idtech-features from #985, nothing unless HB_MVK_IDTECH_FEATURES=1. Its dylib is byte for by. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
