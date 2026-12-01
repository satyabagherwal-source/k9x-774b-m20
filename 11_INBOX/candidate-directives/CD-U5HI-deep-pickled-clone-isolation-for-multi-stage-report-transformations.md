# Candidate Directive: [CD-U5HI] Deep Pickled Clone Isolation for Multi-Stage Report Transformations

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio/checkov",
  "source_url": "https://github.com/bridgecrewio/checkov",
  "source_version": "f77bbb86",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T08:31:32.934Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bridgecrewio-checkov",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio/checkov](https://github.com/bridgecrewio/checkov) (Revision: `f77bbb86`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T08:31:32.934Z`  
> **Learning ID**: `learn-github-bridgecrewio-checkov`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**VERIFICATION METHOD**:
```python
def test_report_filter_immutability():
    original = ScanReport()
    original.failed_checks.append(CheckResultRecord("CKV_1", "toLower(res_name)", "FAILED"))
    original.failed_checks.append(CheckResultRecord("CKV_2", "static_res_name", "FAILED"))

    filtered = filter_unresolved_function_checks(original, ["toLower("])

    assert len(original.failed_checks) == 2, "Original report was modified in-place!"
    assert len(filtered.failed_checks) == 1, "Filtered report did not remove expected element!"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T08:31:32.933Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796113892933",
    "title": "Deep Pickled Clone Isolation for Multi-Stage Report Transformations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio/checkov",
    "source_uri": "https://github.com/bridgecrewio/checkov",
    "source_version": "HEAD",
    "content_hash": "0c4262de57a97e5f17b6ed07516d2ab6c7c0f2fd1426c0f252d14bcb68215fc7"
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
        "Harvested/verified timestamp recorded: 2026-12-01T08:31:32.933Z"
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
  "auth_token": "403ab362a3feaab110e493112251ccc14606513c325cb01d85db23648bf99c0b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
