# Candidate Directive: [CD-LSRT] Multi-Tier Secret Cleansing on Child Process Spawn & Serialization

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co/mirrord",
  "source_url": "https://github.com/metalbear-co/mirrord",
  "source_version": "deadc85e",
  "license": "MIT",
  "timestamp": "2026-12-09T08:38:25.001Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-metalbear-co-mirrord",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co/mirrord](https://github.com/metalbear-co/mirrord) (Revision: `deadc85e`).  
> **License**: MIT | **Timestamp**: `2026-12-09T08:38:25.001Z`  
> **Learning ID**: `learn-github-metalbear-co-mirrord`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Any application layer that manages environment variables, command-line arguments, IPC initialization payloads, or structured diagnostic logging **MUST** scrub sensitive API tokens and credentials across three non-overlapping execution barriers:
1. Environment inheritance filters prior to invoking OS process spawning primitives (`exec`, `spawn`).
2. Protocol initialization serialization schemas (e.g., handshake/hello frames sent over IPC or TCP).
3. Structured logging `Debug` derive implementations using compile-time field exclusion.

You **MUST NOT** rely on deferred or centralized sanitization functions if the variables can be captured prior to that invocation.

**WHY**:
Single-point environment stripping inevitably leaks secrets due to architectural divergence: diagnostic loggers format configuration structs before sanitizers run; container runtime wrappers (`docker run -e ...`) pass captured host environments before child execution; and remote observability agents collect host process diagnostics at registration time. A layered three-point fence prevents secrets from appearing in crash dumps, remote console telemetry, and child container environments.

**WHEN TO APPLY**:
Apply whenever a CLI, agent, runner, or daemon passes configuration, environment maps, or debug diagnostics to child processes, third-party containers, or upstream log aggregators.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use derive_more::Debug;
use std::collections::HashMap;

pub const SENSITIVE_TOKEN_KEY: &str = "APP_SECRET_TOKEN";

// 1. Compile-Time Debug Redaction
#[derive(Clone, Debug)]
pub struct AuthContext {
    pub tenant_id: String,
    #[debug(skip)]
    pub secret_token: String,
}

// 2. Strict Execution Filter Barrier
pub fn compose_sanitized_environment(
    inherited: impl IntoIterator<Item = (String, String)>,
    overrides: &HashMap<String, String>,
    unset: &[String],
) -> HashMap<String, String> {
    let mut env: HashMap<String, String> = inherited.into_iter().collect();
    for (k, v) in overrides {
        env.insert(k.clone(), v.clone());
    }
    for key in unset {
        env.remove(key);
    }
    // Hard invariant: Secret cannot survive into child process environment
    env.remove(SENSITIVE_TOKEN_KEY);
    env
}

// 3. Serialization/Handshake Filtering Barrier
#[derive(serde::Serialize, serde::Deserialize)]
pub struct SystemHello {
    pub env_dump: Vec<String>,
}

impl SystemHello {
    pub fn capture_from_host() -> Self {
        Self {
            env_dump: std::env::vars()
                .filter(|(k, _)| k != SENSITIVE_TOKEN_KEY)
                .map(|(k, v)| format!("{k}={v}"))
                .collect(),
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Filtering only at the point of final binary preparation
pub fn spawn_subprocess(cmd: &mut std::process::Command) {
    // Fails to scrub command if `cmd` was partially configured or cloned elsewhere,
    // fails to redact tracing logs: tracing::info!("{:?}", cmd) leaks the token!
    cmd.spawn().unwrap();
}
```

**VERIFICATION METHOD**:
Implement a property test validating that even when user configuration overrides explicitly inject the sensitive token, the resulting child environment and serialization outputs drop it:
```rust
#[test]
fn sensitive_key_never_propagated() {
    let overrides = HashMap::from([(SENSITIVE_TOKEN_KEY.to_string(), "leaked".to_string())]);
    let env = compose_sanitized_environment(vec![], &overrides, &[]);
    assert_eq!(env.get(SENSITIVE_TOKEN_KEY), None);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:38:25.000Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805505000",
    "title": "Multi-Tier Secret Cleansing on Child Process Spawn & Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co/mirrord",
    "source_uri": "https://github.com/metalbear-co/mirrord",
    "source_version": "HEAD",
    "content_hash": "54e5006898bcc332d43ebbe12595db7985aa05b0895aada518ca1a5757b84f81"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:38:25.000Z"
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
  "auth_token": "c9f9a3ed246c797e382573202bbd8e80a5396856a5ef7ee22af4a36a2a6e810c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
