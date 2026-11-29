# Candidate Directive: [CD-QVTE] Guarded Parser Recursion Budget Invariant

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "f2f9e678",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:53:39.602Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `f2f9e678`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:53:39.602Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Every parser operating on user or LLM-generated code MUST enforce an explicit integer recursion limit (`depth <= MAX_NESTING`) checked at every recursive statement or expression entry point, using RAII or strict pre/post entry decrement invariants. Parser methods MUST NOT rely on OS thread stack overflow triggers or default language recursion unwinding.

**WHY**:
LLMs frequently hallucinate adversarial or deeply nested structures (e.g., thousands of nested brackets, chained unary operators, or malicious input strings). Unbounded recursion causes a native stack overflow (`SIGSEGV` or `STATUS_STACK_OVERFLOW`), bypassing standard application error handling, abruptly terminating the process, corrupting unpersisted world-model state, and creating denial-of-service vectors.

**WHEN TO APPLY**:
All custom tokenizers, recursive descent parsers, expression tree evaluators, and recursive AST serializers across native (Rust, C++, Go) and managed (Node.js, Python) platforms.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub const MAX_NESTING: usize = 256;

#[derive(Debug)]
pub struct ParseError {
    pub message: String,
}

pub struct Parser {
    pub depth: usize,
    tokens: Vec<String>,
    cursor: usize,
}

impl Parser {
    pub fn parse_statement(&mut self) -> Result<String, ParseError> {
        self.depth += 1;
        if self.depth > MAX_NESTING {
            self.depth -= 1;
            return Err(ParseError {
                message: "Statements are nested too deeply".to_string(),
            });
        }

        // Execute inner parsing logic with depth guaranteed to be decremented
        let result = self.statement_inner();

        self.depth -= 1;
        result
    }

    fn statement_inner(&mut self) -> Result<String, ParseError> {
        // Nested block or expression parsing recurses safely
        Ok("parsed".to_string())
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Recursive statement parsing without depth counter.
// A malformed script containing 10,000 unclosed '{' crashes the host binary via stack overflow.
impl NaiveParser {
    pub fn parse_block(&mut self) -> Result<AST, Error> {
        // Missing depth check:
        let stmt = self.parse_statement()?; // CRASH: Thread stack exhausted
        Ok(stmt)
    }
}
```

**VERIFICATION METHOD**:
Compile-time unit test passing an input string with $N > \text{MAX\_NESTING}$ nested braces or parentheses, verifying that the parser returns `Err("Statements are nested too deeply")` within milliseconds and preserves normal thread execution without crashing.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:53:39.601Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795942419601",
    "title": "Guarded Parser Recursion Budget Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "d70aa555c81877d4cbeeeab2f81f3d2359259a20bec6884b46d66d461f4b7f48"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:53:39.601Z"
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
  "auth_token": "c3b8b13b81464e7edd1259567ace7b8a065dda4c7a6feda57c1d01453f2a2699"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
