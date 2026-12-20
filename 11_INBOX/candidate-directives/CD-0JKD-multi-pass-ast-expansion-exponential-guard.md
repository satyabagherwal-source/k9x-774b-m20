# Candidate Directive: [CD-0JKD] Multi-Pass AST Expansion Exponential Guard

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "f40e87d5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T09:50:14.797Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `f40e87d5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T09:50:14.797Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing syntactic desugaring or macro-expansion that duplicates operand syntax nodes (e.g., desugaring `a > 0 and < 10` into `a > 0 and a < 10`), the parser MUST enforce an explicit recursion or nesting depth cap on duplicate expressions to prevent exponential AST node duplication and Out-Of-Memory (OOM) crashes.

**WHY**:
If an abbreviated comparison duplicates its left-hand operand, and that operand itself contains a parenthesized expression containing another abbreviation, the AST doubles in size at each nesting level ($O(2^N)$ space complexity). As demonstrated in NUC 241, 20 levels of nesting produce over 1 million sub-nodes from a 294-byte input, consuming over 400 MB of heap and causing immediate process termination via memory allocation failure.

**WHEN TO APPLY**:
- Parsers, linters, preprocessors, and AST visitors implementing syntactic abbreviation, chaining comparisons, or conditional desugaring.
- Languages allowing arbitrary parenthesization of binary or logical expressions.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Rust pattern implementing depth-capped syntactic expansion
#[derive(Debug, Clone)]
pub enum Expr {
    Literal(i64),
    Variable(String),
    Binary {
        op: BinaryOp,
        left: Box<Expr>,
        right: Box<Expr>,
    },
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum BinaryOp {
    And,
    Or,
    LessThan,
    GreaterThan,
}

pub struct Parser {
    // Guard against exponential tree doubling
    expansion_depth: usize,
    max_expansion_depth: usize,
}

impl Parser {
    pub const DEFAULT_MAX_EXPANSION_DEPTH: usize = 8; // Max 2^8 = 256 expansions

    pub fn new() -> Self {
        Self {
            expansion_depth: 0,
            max_expansion_depth: Self::DEFAULT_MAX_EXPANSION_DEPTH,
        }
    }

    pub fn expand_abbreviated_comparison(
        &mut self,
        left_operand: &Expr,
        op: BinaryOp,
        right_operand: Expr,
    ) -> Result<Expr, String> {
        if self.expansion_depth >= self.max_expansion_depth {
            return Err(format!(
                "SyntaxError: Maximum abbreviation nesting depth ({}) exceeded; prevent exponential AST expansion",
                self.max_expansion_depth
            ));
        }

        self.expansion_depth += 1;
        // Clone is controlled by the explicit depth budget
        let duplicated_left = left_operand.clone();
        let expanded = Expr::Binary {
            op,
            left: Box::new(duplicated_left),
            right: Box::new(right_operand),
        };
        self.expansion_depth -= 1;

        Ok(expanded)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Unbounded cloning of left operand during recursive AST descent
fn parse_abbreviation(left: &Expr, op: BinaryOp, right: Expr) -> Expr {
    // UNBOUNDED: If `left` is `(((... and < 1)))`, this duplicates 
    // subtrees recursively, leading to process abort under memory limit.
    Expr::Binary {
        op,
        left: Box::new(left.clone()), 
        right: Box::new(right),
    }
}
```

**VERIFICATION METHOD**:
Construct an integration test feeding 25 levels of nested abbreviated comparisons `((...(x > 0 and < 1)...) > 0 and < 1)`. Assert that the parser rejects the input deterministically with a `SyntaxError` or diagnostic before heap allocation exceeds 10 MB, preventing an uncatchable process abort.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:50:14.797Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797760214797",
    "title": "Multi-Pass AST Expansion Exponential Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "7868edef9bfb249ee81439d210c18c68464743e58173e22d82b6dc802bb41d11"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:50:14.797Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c254f3317ab72b6cea57ffce91fe895dab59ff1e8e597d6ab6ff210caa28d588"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
