# Candidate Directive: [CD-GJB2] Stack-Depth Qualified Lexer-Boundary Token Recovery

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh/ruff",
  "source_url": "https://github.com/astral-sh/ruff",
  "source_version": "56fa04b1",
  "license": "MIT",
  "timestamp": "2026-12-14T10:20:39.230Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-astral-sh-ruff",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh/ruff](https://github.com/astral-sh/ruff) (Revision: `56fa04b1`).  
> **License**: MIT | **Timestamp**: `2026-12-14T10:20:39.230Z`  
> **Learning ID**: `learn-github-astral-sh-ruff`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing nested expressions containing ambiguous bracket-closing tokens across lexical boundaries (such as string interpolation, template literals, or f-strings), the parser MUST record the lexical nesting depth at the opening delimiter. Upon encountering an unexpected closing delimiter inside an invalid state, it MUST NOT consume the delimiter unless the current lexer stack depth is strictly greater than the entry depth.

**WHY**:
In programming languages with interpolated strings (Python f-strings, JavaScript template literals, Ruby strings), unexpected newlines or syntax errors cause premature transitions out of lexical states. If an expression like `x = ( f"hello )` has an unclosed string followed by a newline, the newline is non-logical, exposing `)` to the expression parser. If the parser consumes `)` while trying to recover the f-string, it robs the enclosing parenthesized expression `( ... )` of its closing bracket, producing cascading phantom errors (e.g., claiming a missing `)` 50 lines later).

**WHEN TO APPLY**:
Lexers and parsers supporting interpolated strings, multi-line string templates, macro invocations, or nested domain-specific languages (DSLs).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Parser recovery pattern for token stream bracket matching
pub struct Parser<'a> {
    lexer_nesting_depth: usize,
    // ...
}

impl<'a> Parser<'a> {
    pub fn parse_interpolated_string_expression(&mut self) -> Result<Expr, SyntaxError> {
        // Record lexer depth at entrance of interpolation field
        let entry_depth = self.lexer_nesting_depth;

        loop {
            match self.peek_token() {
                Token::CloseParen => {
                    // Only consume the CloseParen if we are still inside an inner expression
                    // nested strictly deeper than our string boundary entrance.
                    if self.lexer_nesting_depth > entry_depth {
                        self.bump(); // Consume legitimate inner close paren
                    } else {
                        // LEAVE token unconsumed: belongs to the enclosing parenthesized construct!
                        self.add_diagnostic(Diagnostic::UnterminatedStringLiteral);
                        break;
                    }
                }
                Token::EndOfFile | Token::Newline => {
                    self.add_diagnostic(Diagnostic::UnterminatedStringLiteral);
                    break;
                }
                _ => {
                    self.bump();
                }
            }
        }
        Ok(Expr::InterpolatedString(/* ... */))
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Greedy error recovery consuming tokens without lexical depth check
match self.peek_token() {
    Token::CloseParen => {
        // UNCONDITIONAL CONSUMPTION:
        // Consumes the parenthesized expression's closing parenthesis,
        // poisoning all subsequent outer parsing contexts!
        self.add_diagnostic(Diagnostic::UnexpectedToken);
        self.bump();
    }
}
```

**VERIFICATION METHOD**:
Implement property-based regression suites asserting that an unclosed string inside any parenthesized construct generates exactly one diagnostic and leaves outer AST nodes structurally sound:
```rust
#[test]
fn test_unclosed_fstring_leaves_closing_parenthesis() {
    let source = "x = (\n    f\"hello )\n";
    let (ast, diagnostics) = parse_with_recovery(source);
    assert_eq!(diagnostics.len(), 1);
    assert_eq!(diagnostics[0].message, "Unterminated f-string literal");
    assert!(matches!(ast.statements[0], Stmt::Assign(_)));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:20:39.229Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243639229",
    "title": "Stack-Depth Qualified Lexer-Boundary Token Recovery",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh/ruff",
    "source_uri": "https://github.com/astral-sh/ruff",
    "source_version": "HEAD",
    "content_hash": "859b9f50999540070abf18c9e77176523e86c4a7defd7d91b022f0a8cf389e8e"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:20:39.229Z"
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
  "auth_token": "c97192f8dd85c9900fc5eecf559a93da423cd5b5ae42b2ba8d5c04e3d12846da"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
