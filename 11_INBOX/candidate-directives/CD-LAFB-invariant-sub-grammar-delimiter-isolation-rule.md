# Candidate Directive: [CD-LAFB] Invariant Sub-Grammar Delimiter Isolation Rule

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine/vespa",
  "source_url": "https://github.com/vespa-engine/vespa",
  "source_version": "2158bdfb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T08:20:02.951Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vespa-engine-vespa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine/vespa](https://github.com/vespa-engine/vespa) (Revision: `2158bdfb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T08:20:02.951Z`  
> **Learning ID**: `learn-github-vespa-engine-vespa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Binary flags and line-swallowing loops
private SubLanguageData consumeRankingExpressionBad(boolean multiline) {
    int braceLevel = multiline ? 1 : 0;
    while (getToken(1).getType() != TokenType.EOF) {
        // HAZARD: Swallows enclosing '}' if written on the same line!
        if (!multiline && getToken(1).getType() == TokenType.NL) break;
        if (getToken(1).getType() == TokenType.LBRACE) ++braceLevel;
        if (getToken(1).getType() == TokenType.RBRACE) --braceLevel;
        if (multiline && braceLevel <= 0) break;
        lastConsumedToken = nextToken(lastConsumedToken);
    }
}
```

**VERIFICATION METHOD**:
Execute an automated AST round-trip assertion verifying that single-line nested statements preserve exact AST token boundaries and do not emit missing-token diagnostics:
```java
@Test
void verifySingleLineEnclosingBraceNotSwallowed() {
    var parseResult = parseString("rank-profile r { first-phase { expression: nativeRank } }");
    assertEquals(0, parseResult.diagnostics().size(), "Enclosing brace must not be swallowed");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:20:02.949Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322802949",
    "title": "Invariant Sub-Grammar Delimiter Isolation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine/vespa",
    "source_uri": "https://github.com/vespa-engine/vespa",
    "source_version": "HEAD",
    "content_hash": "2d6d478b9240c58a03fecc1b4153667b0e991b4a33a5a1a04e0ec2e9c5064688"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:20:02.949Z"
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
  "auth_token": "7e729fc2f72524de26a632f9775c2e0b77fc4b00c4af07e8d0a1e0eb6a8f82b7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
