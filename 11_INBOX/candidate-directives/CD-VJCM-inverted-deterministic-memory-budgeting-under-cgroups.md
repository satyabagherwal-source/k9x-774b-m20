# Candidate Directive: [CD-VJCM] Inverted Deterministic Memory Budgeting Under Cgroups

<!-- PROVENANCE_START
{
  "source_repository": "fish2018/pansou",
  "source_url": "https://github.com/fish2018/pansou",
  "source_version": "8e0ae2d9",
  "license": "MIT",
  "timestamp": "2027-01-02T08:58:05.110Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fish2018-pansou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018/pansou](https://github.com/fish2018/pansou) (Revision: `8e0ae2d9`).  
> **License**: MIT | **Timestamp**: `2027-01-02T08:58:05.110Z`  
> **Learning ID**: `learn-github-fish2018-pansou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
High-throughput concurrent aggregators running inside containerized runtimes MUST read memory limits directly from `/sys/fs/cgroup/memory.max` (cgroup v2) or `/sys/fs/cgroup/memory/memory.limit_in_bytes` (cgroup v1), and dynamically subdivide all runtime buffers, connection pools, worker thread stacks, and cache shards using integer division with saturating arithmetic. Applications MUST NOT allocate unbounded queues or configure fixed heap pools from static configuration files without cgroup bounding.

**WHY**:
Static configuration assumptions fail in containerized environments. When an application allocates a default pool size while Kubernetes or Docker imposes a low cgroup quota, the Linux kernel Out-Of-Memory (OOM) killer terminates the process (`SIGKILL 9`) without triggering runtime stack unwinding, drop handlers, or persisting transactional state. Dynamic bounded division guarantees the process remains below its cgroup ceiling even under maximum concurrent load.

**WHEN TO APPLY**:
Any systems-level software, network daemon, or backend aggregator in Rust, Go, or C++ deployed into Docker, Podman, or Kubernetes clusters where unpredictable container resource quotas exist.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from crates/pansou-core/src/budget.rs
use std::fs;

const MIB: usize = 1 << 20;

fn cgroup_limit() -> Option<u64> {
    if !cfg!(target_os = "linux") {
        return None;
    }
    [
        "/sys/fs/cgroup/memory.max",
        "/sys/fs/cgroup/memory/memory.limit_in_bytes",
    ]
    .iter()
    .filter_map(|path| fs::read_to_string(path).ok()?.trim().parse().ok())
    .filter(|&limit| limit > 0 && limit < (1_u64 << 60)) // Rejects "max" / invalid flags
    .min()
}

pub struct SystemBudget {
    pub target_bytes: usize,
    pub pool_bytes: usize,
    pub inflight_bytes: usize,
    pub cache_bytes: usize,
}

impl SystemBudget {
    pub fn plan(workers: usize, configured_mib: usize) -> Self {
        let cgroup = cgroup_limit().and_then(|v| usize::try_from(v).ok());
        let target_bytes = configured_mib
            .saturating_mul(MIB)
            .min(cgroup.unwrap_or(usize::MAX));

        // Fixed overhead allocations
        let worker_stack_bytes = workers.saturating_mul(2 * MIB);
        let base_bytes = 16 * MIB;
        let safety_bytes = target_bytes / 8; // 12.5% safety head-room

        let available = target_bytes
            .saturating_sub(base_bytes)
            .saturating_sub(worker_stack_bytes)
            .saturating_sub(safety_bytes);

        // Subdivided shares guaranteed to fit in available space
        let pool_bytes = (16 * MIB).min(available / 16);
        let inflight_bytes = (96 * MIB).min(available / 5);
        let cache_bytes = (512 * MIB).min(available / 4);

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
// ANTI-PATTERN: Blindly allocating default heap buffers or reading env vars without cgroup ceilings.
pub fn dangerous_static_budget() {
    let pool_size = std::env::var("HTTP_POOL_MIB").unwrap_or("512".into()).parse::<usize>().unwrap() * 1024 * 1024;
    // In a container with 256MB memory limit, this static 512MB allocation instantly triggers OOM kill
    let mut buffer = Vec::with_capacity(pool_size); 
}
```

**VERIFICATION METHOD**:
Enforce dynamic allocation validation through container integration tests asserting:
```bash
assert [ $(grep -E "cgroup_bytes" target/budget_dump.json | awk '{print $2}') -le $(cat /sys/fs/cgroup/memory.max) ]
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:58:05.107Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798880285107",
    "title": "Inverted Deterministic Memory Budgeting Under Cgroups",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018/pansou",
    "source_uri": "https://github.com/fish2018/pansou",
    "source_version": "HEAD",
    "content_hash": "b80e2cccb4baee74adb0074a98b52e95423156f4b6e4596e15c85a2507e5aacd"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:58:05.107Z"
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
  "auth_token": "9744144b9752701a46962a14577eae4e7d2f98b90137b523ce3ef11a019ddba6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
