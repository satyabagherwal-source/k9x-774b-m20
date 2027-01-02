# Candidate Directive: [CD-XQSY] Inverted Deterministic Memory Budgeting Under Cgroups

<!-- PROVENANCE_START
{
  "source_repository": "fish2018-pansou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T08:59:47.815Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fish2018-pansou-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018-pansou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T08:59:47.815Z`  
> **Learning ID**: `LEARN-EVO-fish2018-pansou-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:59:48.077Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798880388077",
    "title": "Inverted Deterministic Memory Budgeting Under Cgroups",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018-pansou-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2a89a227958be22ab51d2c94aac5c692d8c498ce2d8f511a0fe85e3f0e5b833b"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:59:48.078Z"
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
  "auth_token": "22e05316bbbb2b17d9b040bd9b99fec124c6e39557a85cb1c576d8d7dce6355b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
