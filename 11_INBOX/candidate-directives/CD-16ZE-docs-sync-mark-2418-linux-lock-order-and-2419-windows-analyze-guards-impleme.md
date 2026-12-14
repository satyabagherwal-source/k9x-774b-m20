# Candidate Directive: [CD-16ZE] docs(sync): mark #2418 Linux lock order and #2419 Windows Analyze guards impleme

<!-- PROVENANCE_START
{
  "source_repository": "tw93-mole-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T07:20:45.553Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-mole-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-mole-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T07:20:45.553Z`  
> **Learning ID**: `LEARN-EVO-tw93-mole-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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
  "validated_at": "2026-12-14T07:20:45.721Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797232845721",
    "title": "docs(sync): mark #2418 Linux lock order and #2419 Windows Analyze guards impleme",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93-mole-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e9dcb974504fa6018843ab40644e502f5391b525a6ba6c155d22695faa0a6ab7"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-14T07:20:45.722Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "1b3c6b740c5e629428f5bea3eab7fb7befe9c81e90ceacfc5f93b0bcc604e8bc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
