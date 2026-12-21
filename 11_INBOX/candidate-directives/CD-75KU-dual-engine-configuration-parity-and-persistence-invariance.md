# Candidate Directive: [CD-75KU] Dual-Engine Configuration Parity and Persistence Invariance

<!-- PROVENANCE_START
{
  "source_repository": "FalkorDB/FalkorDB",
  "source_url": "https://github.com/FalkorDB/FalkorDB",
  "source_version": "83b23318",
  "license": "NOASSERTION",
  "timestamp": "2026-12-21T12:31:01.374Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-falkordb-falkordb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB) (Revision: `83b23318`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-21T12:31:01.374Z`  
> **Learning ID**: `learn-github-falkordb-falkordb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Any configurable runtime parameter accepted via dynamic configuration commands (e.g., `GRAPH.CONFIG SET`) or initialization arguments MUST enforce boundaries that are mathematically identical to or strictly tighter than the host configuration validation engine. The module MUST NOT accept, store, or serialize any parameter whose value exceeds the host system's persistence validator ceiling.

**WHY**:
In Redis/Valkey architecture, `CONFIG REWRITE` serializes the current runtime configuration back into the persistent configuration file (`redis.conf` / `valkey.conf`) under module-prefixed directives (e.g., `graph.CACHE_SIZE`). When the server restarts, the host's native parser executes strict range validation against the module's registered descriptor bounds. If the module's dynamic command allowed setting a value above its registration bounds (e.g., setting `JS_HEAP_SIZE` to 5 GB when the registered host maximum is 4 GB), `CONFIG REWRITE` writes the invalid value to disk. The subsequent server startup fails validation, refusing to boot and causing prolonged, unrecoverable operational downtime.

**WHEN TO APPLY**:
- Daemon plugins, database extensions, and modular software running inside hosts that perform automated configuration rewriting (Redis, Valkey, Envoy, PostgreSQL extensions).
- Any configuration pipeline having multiple ingestion paths (CLI args, live runtime RPC, config file reloads).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Shared source-of-truth constants in config module
pub const CACHE_SIZE_MAX: i64 = 1_000;
pub const THREAD_COUNT_MAX: i64 = 1_024;
pub const NODE_CREATION_BUFFER_MAX: i64 = 1 << 30; // 1 GB
pub const JS_SIZE_MAX: i64 = 1 << 32;              // 4 GB
pub const JS_MIN_SIZE: i64 = 1 << 20;              // 1 MB

// Registration with host engine (Valkey / Redis)
valkey_module! {
    configurations: [
        i64: [
            ["CACHE_SIZE", &*CONFIGURATION_CACHE_SIZE, 25, 0, CACHE_SIZE_MAX, ConfigurationFlags::IMMUTABLE, None],
            ["JS_HEAP_SIZE", &*CONFIGURATION_JS_HEAP_SIZE, 268_435_456, 0, JS_SIZE_MAX, ConfigurationFlags::DEFAULT, None],
        ],
    ]
}

// Runtime validator applied during dynamic RPC execution (GRAPH.CONFIG SET)
pub fn validate_config_set(name: &str, value: &str) -> Result<ConfigValue, String> {
    match name {
        "CACHE_SIZE" => match value.parse::<i64>() {
            Ok(v) if v >= 0 && v <= CACHE_SIZE_MAX => Ok(ConfigValue::Int(v)),
            _ => Err(format!("CACHE_SIZE must be between 0 and {CACHE_SIZE_MAX}")),
        },
        "JS_HEAP_SIZE" | "JS_STACK_SIZE" => match value.parse::<i64>() {
            // Guard: Reject values higher than the registered max to protect CONFIG REWRITE
            Ok(v) if v > JS_SIZE_MAX => Err(format!("{name} must be at most 4GB ({JS_SIZE_MAX})")),
            Ok(v) if v >= JS_MIN_SIZE => Ok(ConfigValue::Int(v)),
            _ => Err(format!("{name} must be at least 1MB ({JS_MIN_SIZE})")),
        },
        _ => Err(format!("Unknown configuration parameter: {name}")),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Checking only internal minimums while ignoring host registration ceiling
"JS_HEAP_SIZE" => match value.parse::<i64>() {
    // Permitted 10 GB at runtime, but registered max is 4 GB!
    // CONFIG REWRITE writes 'graph.JS_HEAP_SIZE 10737418240' to redis.conf.
    // On restart, Redis refuses the line and exits with error code 1.
    Ok(v) if v >= JS_MIN_SIZE => Ok(ConfigValue::Int(v)),
    _ => Err(format!("{name} must be >= 1MB")),
}
```

**VERIFICATION METHOD**:
Implement a round-trip configuration lifecycle test:
```python
def test_config_rewrite_restart_invariance(server, client):
    limit = 4294967296  # Registered ceiling
    # 1. Assert rejection above ceiling
    with pytest.raises(redis.ResponseError):
        client.execute_command("GRAPH.CONFIG", "SET", "JS_HEAP_SIZE", limit + 1)
    
    # 2. Set to maximum allowed
    assert client.execute_command("GRAPH.CONFIG", "SET", "JS_HEAP_SIZE", limit) == "OK"
    
    # 3. Trigger rewrite and restart
    client.execute_command("CONFIG", "REWRITE")
    server.restart()
    
    # 4. Assert server boots successfully and value is preserved
    assert client.execute_command("GRAPH.CONFIG", "GET", "JS_HEAP_SIZE")[1] == limit
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T12:31:01.373Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797856261373",
    "title": "Dual-Engine Configuration Parity and Persistence Invariance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "FalkorDB/FalkorDB",
    "source_uri": "https://github.com/FalkorDB/FalkorDB",
    "source_version": "HEAD",
    "content_hash": "07bac28adb8f8744beb50adb6184caf321e51cbe520e96b8b031c218d185d936"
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
        "Harvested/verified timestamp recorded: 2026-12-21T12:31:01.373Z"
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
  "auth_token": "b3bb9cb17996b3b4871bfb1c34602700db5cb133aaf66a5411b242aabe015120"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
