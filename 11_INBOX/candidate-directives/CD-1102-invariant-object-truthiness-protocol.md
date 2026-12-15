# Candidate Directive: [CD-1102] Invariant Object Truthiness Protocol

<!-- PROVENANCE_START
{
  "source_repository": "scrapy-plugins/scrapy-playwright",
  "source_url": "https://github.com/scrapy-plugins/scrapy-playwright",
  "source_version": "dd0fd459",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-15T08:04:17.619Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-scrapy-plugins-scrapy-playwright",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [scrapy-plugins/scrapy-playwright](https://github.com/scrapy-plugins/scrapy-playwright) (Revision: `dd0fd459`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-15T08:04:17.619Z`  
> **Learning ID**: `learn-github-scrapy-plugins-scrapy-playwright`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        return bool(self.body) or bool(self.exception)
```

**VERIFICATION METHOD**:
Enforce via unit tests verifying that boundary payloads with `b""` evaluate `bool(obj) is True`:
```python
def test_download_truthiness_invariant():
    dl = DownloadResult()
    assert not bool(dl), "Uninitialized download must be falsy"
    dl.mark_completed(url="https://example.com/empty.txt", body=b"")
    assert bool(dl), "Download with empty byte payload MUST evaluate to truthy"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:04:17.617Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797321857617",
    "title": "Invariant Object Truthiness Protocol",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "scrapy-plugins/scrapy-playwright",
    "source_uri": "https://github.com/scrapy-plugins/scrapy-playwright",
    "source_version": "HEAD",
    "content_hash": "33d3acab07955d25cea4a33ac04212037f9a02a9e2f501c1c6a5bc8c5f7beba7"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:04:17.617Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "6c71c7c709880fb4e6da940c0e0001ff4d27418a952a52c5bf31dd7dd6801536"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
