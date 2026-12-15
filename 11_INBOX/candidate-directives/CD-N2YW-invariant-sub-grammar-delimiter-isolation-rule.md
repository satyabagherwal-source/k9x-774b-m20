# Candidate Directive: [CD-N2YW] Invariant Sub-Grammar Delimiter Isolation Rule

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine-vespa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:21:26.424Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vespa-engine-vespa-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine-vespa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:21:26.424Z`  
> **Learning ID**: `LEARN-EVO-vespa-engine-vespa-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When embedding a grammar parser or sub-language consumer within an enclosing block-structured host grammar, the sub-grammar consumer MUST NOT execute lookahead across or consume closing delimiters of the enclosing host block. Sub-token consumers MUST enforce strict delimiter termination polarity via an explicit consumption mode enum (`ConsumeMode`) rather than binary flags (`multiline`).

**WHY**:
Consuming tokens blindly to the end of a line or stream swallows structural delimiters belonging to outer scopes (e.g., closing braces `}` of an enclosing block like `first-phase { expression: nativeRank }`). This leads to cascaded AST corruption, token misalignment, and spurious syntax errors where the parser reports missing enclosing braces while the true defect was premature consumption by an inner heuristic scanner.

**WHEN TO APPLY**:
Compilers, Language Server Protocol (LSP) parsers, DSL interpreters, template processors, and configuration deserializers where embedded expressions share boundary tokens with outer blocks.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade consume mode decoupling from Vespa SchemaParser
public enum ConsumeMode {
    /** Ends at a newline or immediately before an unbalanced right brace (EXPRESSION_SL). */
    EXPRESSION_LINE,
    /** Ends before the unbalanced right brace closing the block (EXPRESSION_ML). */
    EXPRESSION_BLOCK,
    /** Ends at a newline or before ANY right brace (*FEATURES_SL). */
    FEATURE_LIST_LINE,
    /** Ends before the first right brace encountered (*FEATURES_ML). */
    FEATURE_LIST_BLOCK,
    /** Ends at a newline only without looking at braces. */
    LINE
}

private SubLanguageData consumeRankingExpression(ConsumeMode mode) {
    boolean singleLine = (mode != ConsumeMode.EXPRESSION_BLOCK && mode != ConsumeMode.FEATURE_LIST_BLOCK);
    boolean isFeatureList = (mode == ConsumeMode.FEATURE_LIST_LINE || mode == ConsumeMode.FEATURE_LIST_BLOCK);
    boolean isExpression = (mode == ConsumeMode.EXPRESSION_LINE || mode == ConsumeMode.EXPRESSION_BLOCK);
    int braceLevel = 0;

    // Invariant: Break BEFORE consuming the boundary token so host grammar parser owns it
    while (getToken(1).getType() != TokenType.EOF) {
        TokenType type = getToken(1).getType();

        if (singleLine && type == TokenType.NL) break;
        if (isFeatureList && type == TokenType.RBRACE) break;

        if (isExpression) {
            if (type == TokenType.LBRACE) ++braceLevel;
            if (type == TokenType.RBRACE && --braceLevel < 0) break;
        }

        lastConsumedToken = nextToken(lastConsumedToken);
    }
    return buildSubLanguageData();
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:21:26.598Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322886598",
    "title": "Invariant Sub-Grammar Delimiter Isolation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine-vespa-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1c433edc2c58b8be6e58837f3a284617f60be060eade323086abc5f1b9433f22"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-15T08:21:26.598Z"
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
  "auth_token": "eda455e8d57d2cf186e7407fce625ffa474669202d43fffc38f38405cfa2d5a7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
