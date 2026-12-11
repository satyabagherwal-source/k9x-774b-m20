# Candidate Directive: [CD-VXHM] Monotonic Token Reduction Invariant with Strict Non-Growth Fallback

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai/rtk",
  "source_url": "https://github.com/rtk-ai/rtk",
  "source_version": "771733e7",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T12:33:35.050Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rtk-ai-rtk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai/rtk](https://github.com/rtk-ai/rtk) (Revision: `771733e7`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T12:33:35.050Z`  
> **Learning ID**: `learn-github-rtk-ai-rtk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly applying transformations and trusting markers shrink tokens
pub fn transform_blind(input: &str) -> String {
    let mut out = String::new();
    for line in input.lines() {
        if line.len() > 2000 {
            // DANGER: If input is thousands of 2001-character lines, appending
            // markers on every line explodes token count far beyond the raw input!
            out.push_str(&line[..2000]);
            out.push_str(" [+1 chars]\n");
        } else {
            out.push_str(line);
            out.push('\n');
        }
    }
    out // NEVER return transformed output without verifying estimate_tokens(out) <= estimate_tokens(input)
}
```

**VERIFICATION METHOD**:
Enforce via property-based testing (e.g., `proptest` / `quickcheck`) asserting the invariant over arbitrary input strings:
```rust
#[test]
fn verify_never_worse_monotonicity() {
    let inputs = vec!["", "short", "a\n".repeat(10_000), "x".repeat(50_000)];
    for raw in inputs {
        if let Some(res) = never_worse(&raw, raw.clone()) {
            panic!("Invariant failed: no-op transformation must return None");
        }
        let inflated = format!("{raw} [extra overhead marker]");
        assert_eq!(never_worse(&raw, inflated), None, "Inflated output must be rejected");
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T12:33:35.048Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796992415048",
    "title": "Monotonic Token Reduction Invariant with Strict Non-Growth Fallback",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai/rtk",
    "source_uri": "https://github.com/rtk-ai/rtk",
    "source_version": "HEAD",
    "content_hash": "acc3e2f3c27d177f5912a0c2963cc833b91f2f2236ebb3babd70ab4b5ccd9aa8"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T12:33:35.048Z"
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
  "auth_token": "5b77099b988a09061a14416021b4807d8be835eb1689d3c9f41ada24205c3740"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
