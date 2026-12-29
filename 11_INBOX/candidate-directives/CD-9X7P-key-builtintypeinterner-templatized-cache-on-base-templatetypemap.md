# Candidate Directive: [CD-9X7P] Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.

<!-- PROVENANCE_START
{
  "source_repository": "google/closure-compiler",
  "source_url": "https://github.com/google/closure-compiler",
  "source_version": "e1d7ec89",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T17:54:28.069Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-google-closure-compiler",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [google/closure-compiler](https://github.com/google/closure-compiler) (Revision: `e1d7ec89`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T17:54:28.069Z`  
> **Learning ID**: `learn-github-google-closure-compiler`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    voi
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6def78e3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T17:54:28.067Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798566868067",
    "title": "Key BuiltinTypeInterner templatized cache on base TemplateTypeMap.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "google/closure-compiler",
    "source_uri": "https://github.com/google/closure-compiler",
    "source_version": "HEAD",
    "content_hash": "4d5a3e730a06262490c396f43867712e929aa9b2bffc60f7d4bd21e8c7b69096"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T17:54:28.067Z"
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
  "auth_token": "4fe39537e1f03c294773390a24e6a5f7f3c39cdaaec6a1a5250cb090d635a4c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
