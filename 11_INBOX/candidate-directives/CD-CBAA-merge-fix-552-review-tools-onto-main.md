# Candidate Directive: [CD-CBAA] merge fix/552-review-tools onto main

<!-- PROVENANCE_START
{
  "source_repository": "Ataraxy-Labs/sem",
  "source_url": "https://github.com/Ataraxy-Labs/sem",
  "source_version": "099315b0",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T06:50:21.346Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ataraxy-labs-sem",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Ataraxy-Labs/sem](https://github.com/Ataraxy-Labs/sem) (Revision: `099315b0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T06:50:21.346Z`  
> **Learning ID**: `learn-github-ataraxy-labs-sem`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/sem-mcp/src/agent_review.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ataraxy-Labs/sem. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `099315b0`: land: merge fix/552-review-tools onto main. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/sem-mcp/src/agent_review.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// The URL of `rest` under one diff. Issue #552: the diff id goes into the path, so anything but a plain id
    /// (letters, digits, `_`, `-`) is refused before a request is made; `../` could otherwise send the operator's
    /// key to any path on sem-cloud.
    fn diff_url(&self, diff_id: &str, rest: &str) -> Result<String, AgentReviewError> {
        if !valid_diff_id(diff_id) {
            return Err(AgentReviewError::Config(format!(
                "'{diff_id}' is not a diff id; ids are letters, digits, '_' and '-'"
            )));
        }
        Ok(self.url(&format!("/v1/diffs/{diff_id}/{rest}")))
    }

        let url = self.diff_url(diff_id, &format!("agent/next?wait_ms={wait_ms}"))?;
        let url = self.diff_url(diff_id, "agent/reply")?;
        let url = self.diff_url(diff_id, "agent/presence")?;
        let url = self.diff_url(diff_id, "manifest")?;
        let url = self.diff_url(diff_id, "comments")?;
/// A diff id as sem-cloud issues them: non-empty, at most 128 characters, only letters, digits, `_` and `-`.
pub(crate) fn valid_diff_id(diff_id: &str) -> bool {
    !diff_id.is_empty()
        && diff_id.len() <= 128
        && diff_id.bytes().all(|b| b.is
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let url = self.url(&format!("/v1/diffs/{diff_id}/agent/next?wait_ms={wait_ms}"));
        let url = self.url(&format!("/v1/diffs/{diff_id}/agent/reply"));
        let url = self.url(&format!("/v1/diffs/{diff_id}/agent/presence"));
        let url = self.url(&format!("/v1/diffs/{diff_id}/manifest"));
        let url = self.url(&format!("/v1/diffs/{diff_id}/comments"));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `099315b0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T06:50:21.344Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795935021344",
    "title": "merge fix/552-review-tools onto main",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Ataraxy-Labs/sem",
    "source_uri": "https://github.com/Ataraxy-Labs/sem",
    "source_version": "HEAD",
    "content_hash": "df8afbbe8dc0a6d9e5b355b63ed21a9ec7f00a415845cc868594da64058cbf41"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-11-29T06:50:21.344Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "bcade467bba50f490d41e56ada0c715471f5e1339e27b66cafa562bc5ea16ba0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
