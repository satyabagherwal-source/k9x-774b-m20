# Candidate Directive: [CD-11WT] docs(sync): mark #2418 Linux lock order and #2419 Windows Analyze guards impleme

<!-- PROVENANCE_START
{
  "source_repository": "tw93/Mole",
  "source_url": "https://github.com/tw93/Mole",
  "source_version": "1b414c50",
  "license": "GPL-3.0",
  "timestamp": "2026-12-14T07:20:39.150Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tw93-mole",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93/Mole](https://github.com/tw93/Mole) (Revision: `1b414c50`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-14T07:20:39.150Z`  
> **Learning ID**: `learn-github-tw93-mole`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `SYNC.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tw93/Mole. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `af03228c`: docs(sync): mark #2418 Linux lock order and #2419 Windows Analyze guards implemented. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `SYNC.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
| `mo analyze` clears a multi-selection on going back and on leaving a view, and Delete acts only on visible rows (`7bb20848`); a failed scan leaves no row of another listing actionable (`55aa7776`); a refused or partial Trash move and a log warning wrap in directory views (`d84167c0`) | Mole CLI (macOS): released in V1.77.0. Implemented in Mole CLI (Linux) source, released in V0.10.0-linux: `7bb20848` as `2a6da462` (PR #2365), `55aa7776` as `baff4dfb`, `d84167c0` as `899e88ef`. Partially implemented in Mole CLI (Windows) source (`59b609d8`, PR `#2419`, `CLI-SYNC-40`, `I-37`/`I-38` `616189a1` covers `7bb20848` selection clearing + visible-row confirmation and `55aa7776` failed-scan listing clearing); Pending on Windows: wrapped partial Recycle Bin results and log warnings in directory views (`d84167c0`) | `TestGoBackClearsSelectionAndPreventsSilentChildDelete`, `TestDeleteConfirmPrunesStaleSelectionAndRequiresVisibleTarget`, `TestEnterUncachedDirClearsParentRowsAndScanFailureCannotDeleteParent`, `TestDeleteFailurePartialAndAuditWarningRenderInViews`; Linux PR #2365 (`TestFailedDirectoryScanDropsStaleRows`, `TestFailedRescanInvalidatesListing`, `TestDeleteFailurePartialAndAuditWarni
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
| `mo analyze` clears a multi-selection on going back and on leaving a view, and Delete acts only on visible rows (`7bb20848`); a failed scan leaves no row of another listing actionable (`55aa7776`); a refused or partial Trash move and a log warning wrap in directory views (`d84167c0`) | Mole CLI (macOS): released in V1.77.0. Implemented in Mole CLI (Linux) source, released in V0.10.0-linux: `7bb20848` as `2a6da462` (PR #2365), `55aa7776` as `baff4dfb`, `d84167c0` as `899e88ef`. Pending (Mole CLI (Windows): `cmd/analyze/update.go` still collects deletions with `for path := range m.multiSelected`, `goBack` keeps the selection, and a scan failure only sets `m.status` to `Scan failed`, the pre-fix shape) | `TestGoBackClearsSelectionAndPreventsSilentChildDelete`, `TestDeleteConfirmPrunesStaleSelectionAndRequiresVisibleTarget` (`cmd/analyze/selection_navigation_test.go`, Linux PR #2365 3/3 CI green), `TestEnterUncachedDirClearsParentRowsAndScanFailureCannotDeleteParent`, `TestDeleteFailurePartialAndAuditWarningRenderInViews`; Linux `TestFailedDirectoryScanDropsStaleRows`, `TestFailedRescanInvalidatesListing` and `TestDeleteFailurePartialAndAuditWarningRenderInViews`. Next check: port al
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `af03228c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T07:20:39.148Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797232839148",
    "title": "docs(sync): mark #2418 Linux lock order and #2419 Windows Analyze guards impleme",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93/Mole",
    "source_uri": "https://github.com/tw93/Mole",
    "source_version": "HEAD",
    "content_hash": "e9dcb974504fa6018843ab40644e502f5391b525a6ba6c155d22695faa0a6ab7"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (4 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T07:20:39.148Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "1a0339d5429e483af0e6dc2f61076fd3f0b781ea2dfc057f43d9779dc7059302"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
