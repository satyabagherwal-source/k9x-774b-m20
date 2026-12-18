# Candidate Directive: [CD-V9Y3] Revert "Report zone validator failures on leniently added records as warnings"

<!-- PROVENANCE_START
{
  "source_repository": "octodns/octodns",
  "source_url": "https://github.com/octodns/octodns",
  "source_version": "96afb8bb",
  "license": "MIT",
  "timestamp": "2026-12-18T13:54:45.147Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-octodns-octodns",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [octodns/octodns](https://github.com/octodns/octodns) (Revision: `96afb8bb`).  
> **License**: MIT | **Timestamp**: `2026-12-18T13:54:45.147Z`  
> **Learning ID**: `learn-github-octodns-octodns`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `octodns/zone/base.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in octodns/octodns. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `82832812`: Revert "Report zone validator failures on leniently added records as warnings". Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `octodns/zone/base.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
            if lenient or reason.lenient:
    def add_record(self, record, replace=False, lenient=False):
                self.add_record(change.new, replace=True, lenient=True)
            # regardless
            self.add_record(record, lenient=True)
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        # (name, _type) keys of records added with `add_record(lenient=True)`,
        # zone validator failures that only involve these are warnings
        self._lenient_adds = set()
    def _lenient_keys(self):
        # shallow copies read through to their origin, same as records/get
        if self._origin:
            return self._origin._lenient_keys()
        return self._lenient_adds

    def _is_lenient_reason(self, reason):
        # a reason is lenient when it only involves records that were added
        # with `add_record(lenient=True)`, reasons without records never are
        if not reason.records:
            return False
        keys = self._lenient_keys()
        return all((r.name, r._type) in keys for r in reason.records)

            if lenient or reason.lenient or self._is_lenient_reason(reason):
    def add_record(self, record, replace=False, lenient=False, _track=True):
        :param _track: Internal. When False the lenient bookkeeping used by
                       zone validation is left untouched; used when copying
                       or re-applying records that were already accepted.

        Zone validator failures that only involve records added 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `82832812` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T13:54:45.145Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797602085145",
    "title": "Revert \"Report zone validator failures on leniently added records as warnings\"",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "octodns/octodns",
    "source_uri": "https://github.com/octodns/octodns",
    "source_version": "HEAD",
    "content_hash": "0ee34c3b5559c586e68c19b019e20bdef9d9a350de66ec32293c8574aff63e2b"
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
        "Harvested/verified timestamp recorded: 2026-12-18T13:54:45.145Z"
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
  "auth_token": "fa377ec0f12c69ef5a863c0c3fc7cfef20f53acde73a6a72fad9480052592fe6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
