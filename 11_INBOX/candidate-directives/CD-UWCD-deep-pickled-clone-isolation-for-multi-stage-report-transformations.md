# Candidate Directive: [CD-UWCD] Deep Pickled Clone Isolation for Multi-Stage Report Transformations

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio-checkov-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T08:32:07.591Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bridgecrewio-checkov-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio-checkov-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T08:32:07.591Z`  
> **Learning ID**: `LEARN-EVO-bridgecrewio-checkov-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Reporting and post-processing filters that mutate or trim inspection reports MUST execute mutations exclusively against deep copies created via isolated serialization primitives (e.g., `pickle.loads(pickle.dumps(obj))` or explicit recursive cloning). Mutating report objects in-place across filter chains is strictly prohibited.

**WHY**:
In complex runners supporting multiple output formats (SARIF, JUnit XML, Console, JSON) and post-runner graph integrations, mutating a shared `Report` object (such as pruning `failed_checks` based on unresolved ARM template functions) alters shared runtime state. Downstream exporters or retry runners will receive truncated or inconsistent datasets, causing silent omissions and non-deterministic CLI output.

**WHEN TO APPLY**:
Report generation pipelines, post-scan aggregation filters, multi-target output formatters, and multi-tenant telemetry collectors.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from __future__ import annotations
import pickle
from typing import Any, List

class CheckResultRecord:
    def __init__(self, check_id: str, resource: str, status: str) -> None:
        self.check_id = check_id
        self.resource = resource
        self.status = status

class ScanReport:
    def __init__(self) -> None:
        self.passed_checks: List[CheckResultRecord] = []
        self.failed_checks: List[CheckResultRecord] = []

    def clone(self) -> ScanReport:
        """Executes a deep binary serialization clone bypass."""
        return pickle.loads(pickle.dumps(self, protocol=pickle.HIGHEST_PROTOCOL))

def filter_unresolved_function_checks(report: ScanReport, unresolved_tokens: List[str]) -> ScanReport:
    """
    Returns an isolated, filtered report copy without mutating the input object.
    """
    cloned_report = report.clone()
    cloned_report.failed_checks = [
        check for check in cloned_report.failed_checks
        if not any(token in check.resource for token in unresolved_tokens)
    ]
    return cloned_report
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Mutating shared state directly inside report sanitizers
def filter_unrendered_resources_unsafe(report: ScanReport) -> ScanReport:
    # Destructive in-place mutation corrupts subsequent runner consumers
    report.failed_checks = [c for c in report.failed_checks if "toLower(" not in c.resource]
    return report

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T08:32:07.741Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796113927741",
    "title": "Deep Pickled Clone Isolation for Multi-Stage Report Transformations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio-checkov-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2477ca89c77348fede05d1b35e610310eabd607d68539113c757318907c934cb"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-01T08:32:07.741Z"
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
  "auth_token": "43c16de0988f44cec3dfca1ecf4bf680d3909a570e3e9f98c2ebae8233a7a735"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
