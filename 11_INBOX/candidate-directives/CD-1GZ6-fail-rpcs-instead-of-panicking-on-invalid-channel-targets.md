# Candidate Directive: [CD-1GZ6] fail RPCs instead of panicking on invalid channel targets

<!-- PROVENANCE_START
{
  "source_repository": "grpc/grpc-rust",
  "source_url": "https://github.com/grpc/grpc-rust",
  "source_version": "43679483",
  "license": "MIT",
  "timestamp": "2026-12-29T07:04:02.610Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-grpc-grpc-rust",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [grpc/grpc-rust](https://github.com/grpc/grpc-rust) (Revision: `43679483`).  
> **License**: MIT | **Timestamp**: `2026-12-29T07:04:02.610Z`  
> **Learning ID**: `learn-github-grpc-grpc-rust`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `grpc/src/client/channel.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in grpc/grpc-rust. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `43679483`: grpc: fail RPCs instead of panicking on invalid channel targets. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `grpc/src/client/channel.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::client::name_resolution::NopResolver;
    /// The target's scheme determines the name resolver used. Valid examples of
    /// target names include:
    /// If the target is not a valid URI, or no name resolver is registered for
    /// its scheme, the channel is still created, but its RPCs fail with an
    /// `UNAVAILABLE` status describing the problem.
    ///
        // - error handling
        let resolver_config = ResolverConfig::from_target(&self.target);
        let authority = self.authority.unwrap_or_else(|| match &resolver_config {
            Ok(config) => config.builder.default_authority(&config.target),
            // Never used: a channel without a resolver makes no connections.
            Err(_) => String::new(),
        });
            resolver_config,
/// A channel's parsed target and the builder of the resolver that handles it.
struct ResolverConfig {
    target: Target,
    builder: Arc<dyn ResolverBuilder>,
}

impl ResolverConfig {
    /// Parses `target` and finds the resolver registered for its scheme.
    fn from_target(target: &str) -> Result<Self, String> {
        let parsed: Target = target
            .parse()
            .map_err(|err| form
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::str::FromStr;
    /// The target's scheme determines the name resolver used. If none is
    /// detected the default name resolver ("dns") is used, unless overridden
    /// by the user. Valid examples of target names include:
    /// "foo.googleapis.com:8080"
        // - error handling (inc. always-failing resolvers due to invalid targets))
        // TODO(nathanielford): Return errors here instead of panicking.
        let target = Target::from_str(self.target.as_str()).unwrap();
        let resolver_builder = global_registry().get(target.scheme()).unwrap();
        let resolver_builder = proxy_resolver::Builder::new_arc(resolver_builder);
        let authority = self
            .authority
            .unwrap_or_else(|| resolver_builder.default_authority(&target).to_owned());
            target,
            resolver_builder,
    target: Target,
    resolver_builder: Arc<dyn ResolverBuilder>,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `43679483` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T07:04:02.608Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798527842608",
    "title": "fail RPCs instead of panicking on invalid channel targets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "grpc/grpc-rust",
    "source_uri": "https://github.com/grpc/grpc-rust",
    "source_version": "HEAD",
    "content_hash": "1a2318b6b53d32a62a65f35f7d37b405984d3c829083980cb37899ca09a39b89"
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
        "Harvested/verified timestamp recorded: 2026-12-29T07:04:02.608Z"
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
  "auth_token": "14ccf61d752a7b35dc75102c18a377b5af1ff16f5e867e84d71aeb561d55ee54"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
