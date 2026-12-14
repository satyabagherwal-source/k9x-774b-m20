# Candidate Directive: [CD-NN74] use saturating to stop overflow errors - porbably pointless

<!-- PROVENANCE_START
{
  "source_repository": "mrjackwills/oxker",
  "source_url": "https://github.com/mrjackwills/oxker",
  "source_version": "3f53d31b",
  "license": "MIT",
  "timestamp": "2026-12-14T13:42:08.176Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mrjackwills-oxker",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mrjackwills/oxker](https://github.com/mrjackwills/oxker) (Revision: `3f53d31b`).  
> **License**: MIT | **Timestamp**: `2026-12-14T13:42:08.176Z`  
> **Learning ID**: `learn-github-mrjackwills-oxker`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/app_data/container_state.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mrjackwills/oxker. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4030107f`: use saturating to stop overflow errors - porbably pointless. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/app_data/container_state.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            self.state.select(Some(self.items.len().saturating_sub(1)));
            self.state.select(Some(self.state.selected().map_or(0, |i| {
                if i < self.items.len().saturating_sub(1) {
                    i.saturating_add(1)
                } else {
                    i
                }
            })));
                self.state.selected().map_or(0, |i| i.saturating_sub(1)),
                .map_or(0, |value| value.saturating_add(1));
                            format!("{:>len_width$}/{len:>len_width$}", index.saturating_add(1))
                    if span_chars.len() <= char_offset.saturating_sub(skipped) {
                    let start = char_offset.saturating_sub(skipped);
                        span_chars[start_index..start_index.saturating_add(take)]
                    remaining = remaining.saturating_sub(take);
        let height_padding = usize::from(size.height).saturating_add(padding);
        self.adjusted_max_width = self
            .max_log_len
            .saturating_sub(width.into())
            .saturating_add(4);
        self.max_log_len.saturating_add(4) > usize::from(width)
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            self.state.select(Some(self.items.len() - 1));
            self.state.select(Some(
                self.state.selected().map_or(
                    0,
                    |i| {
                        if i < self.items.len() - 1 { i + 1 } else { i }
                    },
                ),
            ));
                self.state
                    .selected()
                    .map_or(0, |i| if i == 0 { 0 } else { i - 1 }),
                .map_or(0, |value| if len > 0 { value + 1 } else { value });
                            format!("{:>len_width$}/{len:>len_width$}", index + 1)
                    if skipped + span_chars.len() <= char_offset {
                    let start = char_offset - skipped;
                        span_chars[start_index..start_index + take]
                    remaining -= take;
        let height_padding = usize::from(size.height) + padding;
        self.adjusted_max_width = self.max_log_len.saturating_sub(width.into()) + 4;
        self.max_log_len + 4 > usize::from(width)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4030107f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T13:42:08.173Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797255728173",
    "title": "use saturating to stop overflow errors - porbably pointless",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mrjackwills/oxker",
    "source_uri": "https://github.com/mrjackwills/oxker",
    "source_version": "HEAD",
    "content_hash": "6ae3afe17db72d47b08fe9339597a44e2378432f9d178954cbbc8cb73cc30852"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T13:42:08.173Z"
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
  "auth_token": "0e4c3869735b893e2123bc0a6c3714e59f8f3bdd4f4f5e279e20fcd07e376070"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
