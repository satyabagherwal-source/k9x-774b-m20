# Candidate Directive: [CD-W0WL] Monotonic Token Reduction Invariant with Strict Non-Growth Fallback

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai-rtk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T12:33:39.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rtk-ai-rtk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai-rtk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T12:33:39.355Z`  
> **Learning ID**: `LEARN-EVO-rtk-ai-rtk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any transformation pass targeting context-window reduction MUST prove non-growth via an empirical, pre-pass vs post-pass token estimation guard. If `estimate_tokens(output) >= estimate_tokens(input)` OR if `output == input`, the engine MUST discard the transformation and return the untouched original input (`None` / pass-through). Under no circumstances may an elision marker or compression artifact increase the final token burden.

**WHY**:
Degenerate structural inputs (e.g., thousands of tiny 1-line records, pathological CSV/JSON layouts, or high-entropy binary fragments) can cause format-wrapping markers (such as `[+500 chars]`, `[base64 data elided]`, or JSON key re-encodings) to consume more tokens than the raw payload. Expanding context while attempting compression defeats agent cost-efficiency and poisons LLM context budgets.

**WHEN TO APPLY**:
Apply to all LLM middleware, text preprocessing pipelines, token compression algorithms, proxy gateways, and terminal sanitizers where output strings replace agent input streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::panic::{catch_unwind, AssertUnwindSafe};

/// Estimates tokens using a fast BPE/word-ratio heuristic without incurring allocator drag.
pub fn estimate_tokens(s: &str) -> usize {
    // Fast path: ~4 chars per token for typical source/log output
    s.len() / 4 + s.split_whitespace().count() / 2
}

pub fn never_worse(input: &str, output: String) -> Option<String> {
    if output == input {
        return None;
    }
    // Invariant: Output must be strictly smaller in estimated token count.
    if estimate_tokens(&output) > estimate_tokens(input) {
        return None;
    }
    Some(output)
}

pub trait Method: Sync {
    fn apply(&self, input: &str) -> String;
}

pub fn run_chain_guarded(methods: &[&dyn Method], input: &str) -> Option<String> {
    // Contain panics across all dynamic method dispatches
    let compressed = catch_unwind(AssertUnwindSafe(|| {
        let mut cur = input.to_string();
        for m in methods {
            cur = m.apply(&cur);
        }
        cur
    })).ok()?;

    // Enforce the size floor guard
    never_worse(input, compressed)
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T12:33:39.473Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796992419473",
    "title": "Monotonic Token Reduction Invariant with Strict Non-Growth Fallback",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai-rtk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "445a2f691fe4ed7663cfef7689218785814ea7293c54ec145c8cd4f978ed2460"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T12:33:39.474Z"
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
  "auth_token": "51e66cf7b0b67c468f78f5f1ced9f9528c4009e975ea394993e47b809d03c7d4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
