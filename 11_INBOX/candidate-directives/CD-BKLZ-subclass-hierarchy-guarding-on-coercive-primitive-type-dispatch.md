# Candidate Directive: [CD-BKLZ] Subclass Hierarchy Guarding on Coercive Primitive Type Dispatch

<!-- PROVENANCE_START
{
  "source_repository": "lancedb/lancedb",
  "source_url": "https://github.com/lancedb/lancedb",
  "source_version": "92e68bc8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:31:30.071Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lancedb-lancedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb/lancedb](https://github.com/lancedb/lancedb) (Revision: `92e68bc8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:31:30.071Z`  
> **Learning ID**: `learn-github-lancedb-lancedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When branching on runtime primitive types in languages where boolean types inherit from integer types (e.g., Python's `bool` subclassing `int`), you MUST explicitly reject or isolate `bool` before performing integer range, boundary, or arithmetic evaluations.

**WHY**:
In Python, `isinstance(True, int)` evaluates to `True` and `issubclass(bool, int)` is `True`. Any arithmetic check like `flatten <= 0` or iteration counter like `while flatten > 0:` will treat `True` as `1` and `False` as `0`. If `flatten=False` (meaning "do not flatten") is evaluated by an integer validation branch (`if flatten <= 0: raise ValueError(...)`), the call will raise an invalid error because `False <= 0` evaluates to `True`.

**WHEN TO APPLY**:
Apply in all polymorphic parameter parsers, type-dispatch routines, schema flattening utilities, and numerical validators handling `Union[int, bool, ...]`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# File: python/python/lancedb/util.py
def flatten_columns(tbl: pa.Table, flatten: Optional[Union[int, bool]] = None):
    if flatten is True:
        while True:
            tbl = tbl.flatten()
            if any(pa.types.is_struct(col.type) for col in tbl.schema):
                continue
            else:
                break
    # Invariant: Guard against bool subclassing int before applying numeric bounds
    elif isinstance(flatten, int) and not isinstance(flatten, bool):
        if flatten <= 0:
            raise ValueError(
                "Please specify a positive integer for flatten or the boolean value `True`"
            )
        while flatten > 0:
            tbl = tbl.flatten()
            flatten -= 1
    # flatten=False or None is safely treated as no-op without raising ValueError
    return tbl
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Naive integer check consumes boolean False and crashes
elif isinstance(flatten, int): # True for False!
    if flatten <= 0: # 0 <= 0 is True!
        raise ValueError("Flatten must be positive integer") # Throws on flatten=False!
```

**VERIFICATION METHOD**:
Execute parametric unit tests asserting that `flatten_columns(tbl, flatten=False)` and `flatten_columns(tbl, flatten=None)` return the table unmodified without raising `ValueError`, while `flatten=0` and `flatten=-1` trigger `ValueError`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:30.070Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582690070",
    "title": "Subclass Hierarchy Guarding on Coercive Primitive Type Dispatch",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lancedb/lancedb",
    "source_uri": "https://github.com/lancedb/lancedb",
    "source_version": "HEAD",
    "content_hash": "124419533442c9c7c8e2af8d56e59deae326a6c81c485f02dd29af0a28cfc7a9"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:30.070Z"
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
  "auth_token": "00a76a410b23ff632cbacd9ff1dff9c56332398ea55ce90aefa4603cb8810614"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
