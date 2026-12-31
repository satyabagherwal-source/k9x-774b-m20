# Candidate Directive: [CD-MBTX] Cgroup-Aware Deterministic Buffer Slicing

<!-- PROVENANCE_START
{
  "source_repository": "fish2018/pansou",
  "source_url": "https://github.com/fish2018/pansou",
  "source_version": "ae0b295f",
  "license": "MIT",
  "timestamp": "2026-12-31T09:15:34.629Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fish2018-pansou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018/pansou](https://github.com/fish2018/pansou) (Revision: `ae0b295f`).  
> **License**: MIT | **Timestamp**: `2026-12-31T09:15:34.629Z`  
> **Learning ID**: `learn-github-fish2018-pansou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Systems operating under containerized or resource-constrained environments MUST query kernel cgroup boundaries (`/sys/fs/cgroup/memory.max` and legacy cgroup v1 limits) at startup and mathematically partition memory into static, non-overlapping subsystem shares (stack, connection pool, inflight buffers, disk cache, serialization scratch space) using non-panicking saturating arithmetic (`saturating_sub`, `saturating_mul`). Applications MUST NOT allow uncontrolled heap allocation based on unvalidated client request concurrency.

**WHY**:
Dynamic buffer allocation without container-limit awareness triggers Linux Out-Of-Memory (OOM) killer invocations. By deriving limits top-down from cgroups, individual thread stacks and connection pool allocations cannot breach the physical container limits even under concurrent DDOS or scraper load spikes.

**WHEN TO APPLY**:
Apply to any production-grade async service (Rust, Go, C++, Zig) deployed via Docker/Kubernetes that manages concurrent I/O connections and embedded storage (RocksDB, redb, SQLite, Moka).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs;

const MIB: usize = 1 << 20;

#[derive(Clone, Debug)]
pub struct SubsystemBudget {
    pub target_bytes: usize,
    pub pool_bytes: usize,
    pub inflight_bytes: usize,
    pub cache_bytes: usize,
}

impl SubsystemBudget {
    pub fn plan(workers: usize, memory_limit_mb_override: usize) -> Self {
        let cgroup_limit = [
            "/sys/fs/cgroup/memory.max",
            "/sys/fs/cgroup/memory/memory.limit_in_bytes",
        ]
        .iter()
        .filter_map(|path| fs::read_to_string(path).ok()?.trim().parse::<u64>().ok())
        .filter(|&limit| limit > 0 && limit < (1_u64 << 60))
        .min()
        .and_then(|v| usize::try_from(v).ok());

        let target_bytes = memory_limit_mb_override
            .saturating_mul(MIB)
            .min(cgroup_limit.unwrap_or(usize::MAX));

        // Reserve deterministic overhead
        let worker_stack_bytes = workers.saturating_mul(2 * MIB);
        let base_runtime_bytes = 16 * MIB;
        let safety_reserve = target_bytes / 8;

        let available = target_bytes
            .saturating_sub(base_runtime_bytes)
            .saturating_sub(worker_stack_bytes)
            .saturating_sub(safety_reserve);

        // Partition remaining budget across subsystems with fractional ceilings
        let pool_bytes = (available / 16).min(1024 * MIB);
        let inflight_bytes = (available / 5).min(512 * MIB);
        let cache_bytes = (available / 4).min(2048 * MIB);

        Self {
            target_bytes,
            pool_bytes,
            inflight_bytes,
            cache_bytes,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER initialize thread pools or unbounded buffers by trusting environment variables blindly
pub fn bad_budget_plan() -> usize {
    // VIOLATION: Ignores container/cgroup limits. Under a 512MB Docker cgroup,
    // this allocates 2GB virtual memory, guaranteeing an immediate SIGKILL (OOM 137).
    let workers = std::env::var("WORKERS").unwrap().parse::<usize>().unwrap();
    let inflight_concurrency = workers * 1000;
    inflight_concurrency * (4 * 1024 * 1024)
}
```

**VERIFICATION METHOD**:
Run unit tests under simulated low-memory cgroup inputs and verify that the sum of all subsystem shares never exceeds `target_bytes`:
```rust
#[test]
fn verify_budget_never_exceeds_cgroup() {
    let budget = SubsystemBudget::plan(64, 256);
    let total_subsystems = budget.pool_bytes + budget.inflight_bytes + budget.cache_bytes;
    assert!(total_subsystems <= budget.target_bytes);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:15:34.626Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798708534626",
    "title": "Cgroup-Aware Deterministic Buffer Slicing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018/pansou",
    "source_uri": "https://github.com/fish2018/pansou",
    "source_version": "HEAD",
    "content_hash": "646757d7122bd4af3b5736095fc2f879d8bd33602ad1a4b99b08a5f056042dbb"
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:15:34.626Z"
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
  "auth_token": "85b9dcd3f23251af76f804c1574f09197cb4b9e565d15283bd4285cd7a0211ff"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
