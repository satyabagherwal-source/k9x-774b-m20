# Candidate Directive: [CD-2RYO] Invariant Object Truthiness Protocol

<!-- PROVENANCE_START
{
  "source_repository": "scrapy-plugins-scrapy-playwright-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:05:39.046Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-scrapy-plugins-scrapy-playwright-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [scrapy-plugins-scrapy-playwright-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:05:39.046Z`  
> **Learning ID**: `LEARN-EVO-scrapy-plugins-scrapy-playwright-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
A data-transfer object or domain wrapper MUST NOT implement `__bool__` based on payload size or container length if an empty payload (`len == 0` or `b""`) represents a valid, successful domain state. Truthiness MUST evaluate identity, lifecycle completion, or execution state—never content payload.

**WHY**:
In Python, implementing `__bool__` on a container/data class by checking `bool(self.body)` causes an empty response body (e.g., HTTP 200 with an empty file `0 bytes`) to evaluate to `False`. Downstream conditionals expecting an optional object (`if download:`) will misinterpret a valid zero-byte download as nonexistent (`None`), causing silent fallback to erroneous defaults or discarded payloads.

**WHEN TO APPLY**:
Apply to all DTOs, response models, stream buffers, and result wrappers in data acquisition pipelines, caching layers, and protocol parsers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Compliant: Identity and terminal status determine truthiness, not payload length
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class DownloadResult:
    url: Optional[str] = None
    body: bytes = field(default_factory=bytes)
    exception: Optional[Exception] = None
    _completed: bool = False

    def mark_completed(self, url: str, body: bytes) -> None:
        self.url = url
        self.body = body
        self._completed = True

    def mark_failed(self, exception: Exception) -> None:
        self.exception = exception
        self._completed = True

    def __bool__(self) -> bool:
        # Evaluates True if an operation executed and resolved (even if body is b"")
        # or if an exception occurred.
        return self._completed or (self.url is not None) or (self.exception is not None)
```

**NEGATIVE CONSTRAINT**:
```python
# Non-Compliant: Anti-pattern that corrupts 0-byte valid downloads
@dataclass
class BrokenDownload:
    url: str = ""
    body: bytes = b""
    exception: Optional[Exception] = None

    def __bool__(self) -> bool:
        # FATAL: An empty file (body = b"") evaluates to False!
        # Downstream code doing `if download:` treats empty files as missing.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:05:39.213Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797321939212",
    "title": "Invariant Object Truthiness Protocol",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "scrapy-plugins-scrapy-playwright-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "880f083e92594a98679afa000e1d742644d924d4715ee432302947da94669f15"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:05:39.213Z"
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
  "auth_token": "c4861c9321297d5d2c53054f15e381ab06a255fcda4536344cd9aa4418d4c0e6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
