# Candidate Directive: [CD-A8YX] Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.

<!-- PROVENANCE_START
{
  "source_repository": "google-closure-compiler-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T17:54:43.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-google-closure-compiler-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [google-closure-compiler-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T17:54:43.131Z`  
> **Learning ID**: `LEARN-EVO-google-closure-compiler-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/com/google/javascript/rhino/jstype/BuiltinTypeInterner.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in google/closure-compiler. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6def78e3`: Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/com/google/javascript/rhino/jstype/BuiltinTypeInterner.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
          this.internedUnions.putIfAbsent(new IdentityKey(exactAlts), nativeUnion);
    // Include baseType's immutable TemplateTypeMap identity in the cache key so in-place
    // supertype template merges (JSType.mergeSupertypeTemplateTypes during an OPEN epoch) cannot
    // return stale pre-merge TemplatizedType instances.
    TemplateTypeMap baseTemplateTypeMap = baseType.getTemplateTypeMap();
    this.scratchLookupKey.setLookup(baseType, baseTemplateTypeMap, this.scratchTypes, count);
      this.internedTemplatized.put(
          new IdentityKey(baseType, baseTemplateTypeMap, exactArgs), created);
    this.scratchLookupKey.setLookup(this.scratchTypes, count);
        this.scratchLookupKey.setLookup(this.scratchTypes, builtCount);
                new IdentityKey(Arrays.copyOf(this.scratchTypes, builtCount)), builtUnion);
    this.internedUnions.put(new IdentityKey(orderedInputs), built);
    @Nullable TemplateTypeMap baseTemplateTypeMap;
      this.baseTemplateTypeMap = null;
    IdentityKey(@Nullable JSType[] exactTypes) {
      this(/* baseType= */ null, /* baseTemplateTypeMap= */ null, exactTypes);
    }

    IdentityKey(
        @Nullable ObjectType baseType,
        @Null
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
          this.internedUnions.putIfAbsent(new IdentityKey(/* baseType= */ null, exactAlts), nativeUnion);
    this.scratchLookupKey.setLookup(baseType, this.scratchTypes, count);
      this.internedTemplatized.put(new IdentityKey(baseType, exactArgs), created);
    this.scratchLookupKey.setLookup(/* baseType= */ null, this.scratchTypes, count);
        this.scratchLookupKey.setLookup(/* baseType= */ null, this.scratchTypes, builtCount);
                new IdentityKey(/* baseType= */ null, Arrays.copyOf(this.scratchTypes, builtCount)),
                builtUnion);
    this.internedUnions.put(new IdentityKey(/* baseType= */ null, orderedInputs), built);
    IdentityKey(@Nullable ObjectType baseType, @Nullable JSType[] exactTypes) {
      this.hash = computeHash(baseType, exactTypes, exactTypes.length);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T17:54:43.302Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798566883301",
    "title": "Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "google-closure-compiler-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7124f3da537b85d6d7edcf73e040971a3831ecadebc255c4179615773cc64a13"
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
        "Harvested/verified timestamp recorded: 2026-12-29T17:54:43.302Z"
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
  "auth_token": "f7a0d48a4552c4f48ba3c79de29f3fe8692c198e20ff1b918089a28d4a2fa488"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
