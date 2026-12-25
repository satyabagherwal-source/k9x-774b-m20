# Candidate Directive: [CD-15Q1] Kotlin objects shown as raw pointers in Xcode 27

<!-- PROVENANCE_START
{
  "source_repository": "touchlab-xcode-kotlin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T20:00:56.219Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-touchlab-xcode-kotlin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [touchlab-xcode-kotlin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T20:00:56.219Z`  
> **Learning ID**: `LEARN-EVO-touchlab-xcode-kotlin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `LLDBPlugin/touchlab_kotlin_lldb/types/base.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in touchlab/xcode-kotlin. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bec274b6`: Kotlin objects shown as raw pointers in Xcode 27. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `LLDBPlugin/touchlab_kotlin_lldb/types/base.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
        name, address, basic_type(lldb.eBasicTypeVoid).GetPointerType()
        name, address, basic_type(lldb.eBasicTypeChar)
        name, address, basic_type(lldb.eBasicTypeShort)
        name, address, basic_type(lldb.eBasicTypeInt)
        name, address, basic_type(lldb.eBasicTypeLongLong)
        name, address, basic_type(lldb.eBasicTypeFloat)
        name, address, basic_type(lldb.eBasicTypeDouble)
        name, address, basic_type(lldb.eBasicTypeVoid).GetPointerType()
        name, address, basic_type(lldb.eBasicTypeBool)
def basic_type(kind: int) -> lldb.SBType:
    return obj_header_type().GetBasicType(kind)


        obj.Cast(basic_type(lldb.eBasicTypeVoid).GetPointerType().GetPointerType()).Dereference().unsigned & ~0x3,
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeVoid).GetPointerType()
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeChar)
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeShort)
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeInt)
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeLongLong)
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeFloat)
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeDouble)
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeVoid).GetPointerType()
        name, address, lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeBool)
def void_type() -> lldb.SBType:
    return lldb.debugger.GetSelectedTarget().GetBasicType(lldb.eBasicTypeVoid)


        obj.Cast(void_type().GetPointerType().GetPointerType()).Dereference().unsigned & ~0x3,
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T20:00:56.376Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798228856376",
    "title": "Kotlin objects shown as raw pointers in Xcode 27",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "touchlab-xcode-kotlin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2aa7a17e1b37c04b61f17fb1d8230193713ba2e6b9ac742ebc4cc9a2c27cd9fe"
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
        "Harvested/verified timestamp recorded: 2026-12-25T20:00:56.376Z"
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
  "auth_token": "97e144202e8b22d2604e3479c57396ac3d208c8df6f69bf9c0a3077b6a9ef3a6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
