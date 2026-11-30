# Candidate Directive: [CD-69XK] allow ambiguous paths for catch-all endpoint rules

<!-- PROVENANCE_START
{
  "source_repository": "nolabs-ai/nono",
  "source_url": "https://github.com/nolabs-ai/nono",
  "source_version": "c95ddd89",
  "license": "Apache-2.0",
  "timestamp": "2026-11-30T16:49:11.624Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nolabs-ai-nono",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nolabs-ai/nono](https://github.com/nolabs-ai/nono) (Revision: `c95ddd89`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-30T16:49:11.624Z`  
> **Learning ID**: `learn-github-nolabs-ai-nono`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/nono-cli/src/query_ext.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nolabs-ai/nono. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c95ddd89`: proxy): allow ambiguous paths for catch-all endpoint rules. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/nono-cli/src/query_ext.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        let verdict = endpoint_rules_verdict(path, &de.endpoints);
        return if verdict == EndpointRulesVerdict::Allowed {
            let cause = nono_proxy::config::endpoint_rules_denial_cause(
                verdict == EndpointRulesVerdict::AmbiguousPath,
            );
                format!("{domain} is allowed but {path} is refused by its endpoint rules: {cause}"),
use nono_proxy::config::EndpointRulesVerdict;

/// `true` if the proxy would allow `path` for at least one method.
#[cfg(test)]
    endpoint_rules_verdict(path, rules) == EndpointRulesVerdict::Allowed
}

/// The proxy's verdict for `path` across methods: `Allowed` if at least one
/// method is allowed, otherwise why it is refused. `nono why` has no request
/// method here, so the check stays method-agnostic, but each method is
/// evaluated by the proxy's own matcher so the answer matches enforcement
/// (including ambiguous-path refusal).
fn endpoint_rules_verdict(
    path: &str,
    rules: &[crate::sandbox_state::EndpointRuleState],
) -> EndpointRulesVerdict {
        return EndpointRulesVerdict::Allowed;
    let to_proxy_rule =
        |r: &crate::sandbox_state::EndpointRuleState| nono_proxy::config::End
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// Normalize a URL path for endpoint rule matching (mirrors proxy behavior).
fn normalize_path(path: &str) -> String {
    let path = path.split('?').next().unwrap_or(path);
    let binary = urlencoding::decode_binary(path.as_bytes());
    let decoded = String::from_utf8_lossy(&binary);
    let segments: Vec<&str> = decoded.split('/').filter(|s| !s.is_empty()).collect();
    if segments.is_empty() {
        "/".to_string()
    } else {
        format!("/{}", segments.join("/"))
    }
}

        return if path_matches_endpoint_rules(path, &de.endpoints) {
                format!("{domain} is allowed but {path} does not match any endpoint rule"),
        return true;
    let normalized = normalize_path(path);
    rules.iter().any(|r| {
        let Ok(glob) = globset::GlobBuilder::new(&r.path)
            .literal_separator(true)
            .build()
        else {
            return false;
        let matcher = glob.compile_matcher();
        matcher.is_match(&normalized)
    })
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c95ddd89` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T16:49:11.622Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796057351622",
    "title": "allow ambiguous paths for catch-all endpoint rules",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nolabs-ai/nono",
    "source_uri": "https://github.com/nolabs-ai/nono",
    "source_version": "HEAD",
    "content_hash": "c864a00863b2c4e5b17c64521cb65dfb6e4c350f4fc0248c4d90baad1c36ee95"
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
        "Harvested/verified timestamp recorded: 2026-11-30T16:49:11.622Z"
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
  "auth_token": "2f58a0a2090709bb9d5cea3f43187b8dd1fb66b64d8eb3a6d6463db4a1ed28df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
