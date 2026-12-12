# Candidate Directive: [CD-WZ6H] Relative-to-Absolute Scope Resolution in Nested Query ASTs

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine/vespa",
  "source_url": "https://github.com/vespa-engine/vespa",
  "source_version": "cfd26b13",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T08:10:07.769Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vespa-engine-vespa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine/vespa](https://github.com/vespa-engine/vespa) (Revision: `cfd26b13`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T08:10:07.769Z`  
> **Learning ID**: `learn-github-vespa-engine-vespa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
// ANTI-PATTERN: Passing raw relative fields to the index facts dictionary.
// If field is "name" inside struct "people", this returns null and falls back to default linguistics!
private Item buildTextBroken(String relativeField, Inspector value) {
    QueryType queryType = buildQueryType("linguistics", annotations);
    // BUG: Index dictionary has "people.name", not "name". Profile lookup fails!
    Index index = indexFactsSession.getIndex(relativeField);
    if (index != null) {
        queryType = queryType.setProfile(index.getLinguisticsProfile());
    }
    return parseText(relativeField, value, queryType);
}
```

**VERIFICATION METHOD**:
Enforce AST integration tests verifying that struct sub-fields inherit exact non-default stemmers and tokenizers:
```java
@Test
void verifyNestedStructLinguisticsResolution() {
    var tokenizer = new MockTokenizer();
    tokenizer.putTokens("noStemProfile", "registered nurse", "registered", "nurse");
    var parser = createParserWithStructProfile("people.name", "noStemProfile", tokenizer);
    
    Item parsed = parser.parse("{ \"contains\": [ \"people\", { \"sameElement\": [ " +
                               "{ \"contains\": [ \"name\", { \"text\": \"registered nurse\" } ] } ] } ] }");
    assertEquals(List.of("noStemProfile"), tokenizer.getProfilesUsed());
    assertFalse(tokenizer.getProfilesUsed().contains("default"));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:10:07.766Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797063007766",
    "title": "Relative-to-Absolute Scope Resolution in Nested Query ASTs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine/vespa",
    "source_uri": "https://github.com/vespa-engine/vespa",
    "source_version": "HEAD",
    "content_hash": "4ee7684d70a50b2062494f9d8e09c093f46a44660a0c668457bd70ed6f5004f4"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:10:07.766Z"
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
  "auth_token": "61dc3f122c4cfccce31044de36bdeaea2bf3074407d3549a17a9d782a31acbd6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
