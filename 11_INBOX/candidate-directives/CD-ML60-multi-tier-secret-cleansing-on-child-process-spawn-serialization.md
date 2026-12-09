# Candidate Directive: [CD-ML60] Multi-Tier Secret Cleansing on Child Process Spawn & Serialization

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co-mirrord-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:39:01.670Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metalbear-co-mirrord-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co-mirrord-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:39:01.670Z`  
> **Learning ID**: `LEARN-EVO-metalbear-co-mirrord-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:39:01.799Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805541799",
    "title": "Multi-Tier Secret Cleansing on Child Process Spawn & Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co-mirrord-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "629a7a286ef16a6cd16aabe6a18095dd9e3e2800cd89ec810e225d77570c559f"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:39:01.799Z"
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
  "auth_token": "48f65f977cb4c2ae1a5100f937f3f804f7a60bf48f792be6e7f83445cb8bf4ff"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
