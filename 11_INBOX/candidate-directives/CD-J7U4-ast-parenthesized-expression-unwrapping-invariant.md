# Candidate Directive: [CD-J7U4] AST Parenthesized Expression Unwrapping Invariant

<!-- PROVENANCE_START
{
  "source_repository": "NervJS/taro",
  "source_url": "https://github.com/NervJS/taro",
  "source_version": "398ade4c",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T09:11:05.068Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nervjs-taro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NervJS/taro](https://github.com/NervJS/taro) (Revision: `398ade4c`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T09:11:05.068Z`  
> **Learning ID**: `learn-github-nervjs-taro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing, traversing, or rewriting AST expression nodes (e.g., SWC, Babel, or TypeScript Compiler API), compilers MUST NOT assume return statements or function arguments are directly root expression types (`JSXElement`, `ArrayExpr`, `CallExpr`). Compilers MUST implement an iterative unwrap loop that strips enclosing `Expr::Paren(ParenExpr)` nodes before performing pattern matching or type assertions.

**WHY**:
Developers frequently format multi-line expressions wrapped inside parentheses:
```jsx
return (
  <View className="container" />
)
```
At the AST level, the return statement node's argument is not a `JSXElement`, but an `Expr::Paren` containing `ParenExpr { expr: Box<Expr> }`. Direct pattern matching on `Expr::JSXElement` fails silently when parentheses exist, skipping transformations, omitting template generation, and generating invalid runtime code.

**WHEN TO APPLY**:
All custom compiler plugins, Babel transformers, SWC visitors, and macro processors analyzing expressions within `ReturnStmt`, `ArrowExpr`, or `AssignExpr`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use swc_core::ecma::ast::*;

/// Recursively unwraps parenthesized expressions to reveal the true underlying AST node.
pub fn unwrap_paren_expr(mut expr: Box<Expr>) -> Box<Expr> {
    while let Expr::Paren(ParenExpr { expr: inner, .. }) = *expr {
        expr = inner;
    }
    expr
}

/// Safely inspects a JSX return expression regardless of formatting parentheses.
pub fn extract_return_jsx(stmt: &mut ReturnStmt) -> Option<&mut JSXElement> {
    if let Some(arg) = stmt.arg.as_mut() {
        // In-place AST node swapping to strip ParenExpr
        while let Expr::Paren(paren) = &mut **arg {
            *arg = std::mem::replace(&mut paren.expr, Box::new(Expr::Lit(Lit::Null(Null { span: swc_core::common::DUMMY_SP }))));
        }
        if let Expr::JSXElement(jsx_el) = &mut **arg {
            return Some(jsx_el);
        }
    }
    None
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Matching directly against JSXElement without stripping Paren
pub fn broken_extract_return(stmt: &ReturnStmt) -> bool {
    // If user writes: return (<View />);
    // stmt.arg is Expr::Paren, so this match returns false!
    match &stmt.arg {
        Some(box Expr::JSXElement(_)) => true,
        _ => false,
    }
}
```

**VERIFICATION METHOD**:
Compile a syntax fixture containing multi-nested parentheses and verify that AST visitor hooks trigger identically:
```rust
#[test]
fn test_unwraps_nested_paren_jsx() {
    let code = "return (((<View id=\"target\" />)));";
    let mut stmt = parse_return_statement(code);
    let extracted = extract_return_jsx(&mut stmt);
    assert!(extracted.is_some());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:11:05.068Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797153065068",
    "title": "AST Parenthesized Expression Unwrapping Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NervJS/taro",
    "source_uri": "https://github.com/NervJS/taro",
    "source_version": "HEAD",
    "content_hash": "84e13ccd85b9a746e516f47fd58a69888bf12304dfce261d75f68a2c27a59df2"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:11:05.068Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "0bce14b0a21a91785fcf4f8df9c0fa0635d858493828c55b466153bb6e0e4b99"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
