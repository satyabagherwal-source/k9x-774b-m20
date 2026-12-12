# Candidate Directive: [CD-XZRT] Relative-to-Absolute Scope Resolution in Nested Query ASTs

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine-vespa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:10:55.005Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vespa-engine-vespa-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine-vespa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:10:55.005Z`  
> **Learning ID**: `LEARN-EVO-vespa-engine-vespa-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing hierarchical or scope-isolated query operators (e.g., `sameElement`, nested JSON fields, sub-document joins), all schema metadata, field analyzers, and linguistics profiles MUST be resolved against the fully qualified canonical path before delegating parsing to sub-parsers or term segmenters. Sub-parsers MUST NOT attempt unqualified identifier resolution on child field names.

**WHY**:
Child nodes inside scoped operators only carry unqualified, relative field identifiers (e.g., `name` instead of `people.name`). If a tokenizer or sub-parser attempts to look up indexing profiles using the local relative name, the lookup fails silently, falling back to global defaults. This silently discards language-specific tokenizers, custom stemmers, and normalization tables, producing corrupted search queries that fail to match indexed tokens.

**WHEN TO APPLY**:
Applies to any AST parser, query planner, or ORM compiler in systems supporting nested structs, multi-level JSON fields, or sub-document queries (Java, C++, Go, Rust, TypeScript).

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade pattern from com.yahoo.search.query.SelectParser
private Item buildText(String field, String key, Inspector value) {
    String grammar = getAnnotation(GRAMMAR, annotations, String.class, "linguistics");
    QueryType queryType = buildQueryType(grammar, annotations);

    // CRITICAL INVARIANT: Inside scoped elements (sameElement), field is relative.
    // Explicitly resolve the full path against the schema index facts before sub-tokenization.
    if (queryType.getProfile() == null && field != null && insideSameElement) {
        queryType = queryType.setProfile(linguisticsProfileFor(field));
    }

    Item item = parseTextWithQueryType(field, value, queryType);
    propagateTextAnnotations(annotations, item);

    // Explicit request must be preserved across natural language segmenters
    if (queryType.getComposite() == QueryType.Composite.phrase) {
        if (item instanceof PhraseItem phrase) {
            phrase.setExplicit(true);
        } else if (item instanceof PhraseSegmentItem segment) {
            segment.setExplicit(true);
        }
    }
    return item;
}

private String linguisticsProfileFor(String field) {
    String queryAssignedProfile = environment.getType().getProfile();
    if (queryAssignedProfile != null) return queryAssignedProfile;
    // CRITICAL: Must use indexOf() which accounts for sameElement context path,
    // NOT indexFactsSession.getIndex(field) which only looks up top-level fields.
    Index index = indexOf(field);
    if (index == null) return null;
    return index.getLinguisticsProfile();
}
```

**NEGATIVE CONSTRAINT**:
```java

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:10:55.191Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797063055191",
    "title": "Relative-to-Absolute Scope Resolution in Nested Query ASTs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine-vespa-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cd4ed299d7a898f6b74c300175a145813db64d60fc88c467335f7f742b7970e8"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:10:55.191Z"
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
  "auth_token": "2ccd8ca839bf9b1fe3b3bda9b5ef9c9ddd044c16eb4cc71e973ced6a1db14a47"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
