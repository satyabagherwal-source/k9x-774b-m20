# Candidate Directive: [CD-9ZMM] Dual-Tier Memory Partitioning for Priority-Admitted Mempools

<!-- PROVENANCE_START
{
  "source_repository": "aleo-labs-protocol/snarkOS",
  "source_url": "https://github.com/ProvableHQ/snarkOS",
  "source_version": "741e511b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:02:16.606Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aleo-labs-protocol-snarkos",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aleo-labs-protocol/snarkOS](https://github.com/ProvableHQ/snarkOS) (Revision: `741e511b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:02:16.606Z`  
> **Learning ID**: `learn-github-aleo-labs-protocol-snarkos`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
A transaction pool or event ingestion buffer supporting mixed priority classes (e.g., zero-fee vs fee-paying, health-check vs data payloads) MUST partition memory into isolated sub-queues with strict global capacity caps. When accepting high-priority items at full capacity, the pool MUST only evict low-priority (zero-fee) entries or lower-paying high-priority entries. Under NO circumstances may a zero-fee submission evict an existing entry when the pool is at maximum capacity.

**WHY**:
Without physical queue partitioning and one-way eviction semantics, malicious or misconfigured peers can saturate node memory with zero-fee transactions, causing low-priority flooding to displace high-priority consensus messages or valid paying transactions. Furthermore, combined structures without strict capacity proofs will cause out-of-memory (OOM) panics or uncontrolled unbounded memory growth during chain reorgs.

**WHEN TO APPLY**:
Mempools, network packet schedulers, distributed consensus message buffers, and job execution engines where transactions carry dynamic priority fees or differing QoS tiers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct PartitionedQueue<K: std::hash::Hash + Eq + Copy, V> {
    capacity: usize,
    fifo_zero_fee: lru::LruCache<K, V>,
    priority_paying: PriorityQueue<K, V>,
}

impl<K: std::hash::Hash + Eq + Copy, V> PartitionedQueue<K, V> {
    pub fn len(&self) -> usize {
        self.fifo_zero_fee.len().saturating_add(self.priority_paying.len())
    }

    pub fn insert(
        &mut self,
        key: K,
        val: V,
        fee: u64,
    ) -> Result<QueueInsertion<K>, &'static str> {
        // Disallow duplicates from resetting LRU or modifying fee structure
        if self.fifo_zero_fee.contains(&key) || self.priority_paying.contains(&key) {
            return Ok(QueueInsertion::Duplicate);
        }

        // Room available: insert according to fee tier
        if self.len() < self.capacity {
            if fee == 0 {
                self.fifo_zero_fee.put(key, val);
            } else {
                self.priority_paying.insert(key, val, fee);
            }
            debug_assert!(self.len() <= self.capacity);
            return Ok(QueueInsertion::Inserted);
        }

        // Pool is full: Apply strict admission & eviction invariants
        if fee == 0 {
            // INVARIANT: Zero-fee items CANNOT evict anything when full
            return Err("Mempool capacity saturated; zero-fee transaction rejected");
        }

        // High priority insertion: evict from zero-fee queue first if available
        let eviction = if !self.fifo_zero_fee.is_empty() {
            let (evicted_key, _) = self.fifo_zero_fee.pop_lru().unwrap();
            self.priority_paying.insert(key, val, fee);
            QueueInsertion::InsertedWithEviction(evicted_key)
        } else {
            // Zero-fee queue is empty; compare-insert within priority queue
            let evicted_key = self.priority_paying.compare_and_evict_lowest(key, val, fee)?;
            QueueInsertion::InsertedWithEviction(evicted_key)
        };

        debug_assert!(self.len() <= self.capacity);
        Ok(eviction)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use a single unbounded HashMap or flat VecDeque for mixed fee tiers:
pub fn insert_naive(&mut self, id: TxId, tx: Tx, fee: u64) {
    if self.pool.len() >= MAX_CAPACITY {
        // ANTI-PATTERN: Indiscriminately popping oldest element allows
        // free transactions to evict high-fee transactions!
        self.pool.pop_front(); 
    }
    self.pool.push_back(tx);
}
```

**VERIFICATION METHOD**:
Property test with proptest: Generate a stream of random `(TxId, Fee)` actions where `Fee` is either 0 or $1..10^6$. Maintain invariants at every iteration:
1. `queue.len() <= CAPACITY`.
2. If `queue.len() == CAPACITY`, an insertion with `Fee == 0` MUST fail with saturation error.
3. Total number of zero-fee transactions never increases when the total size equals `CAPACITY` and `Fee > 0` insertions occur.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:02:16.605Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797580936605",
    "title": "Dual-Tier Memory Partitioning for Priority-Admitted Mempools",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aleo-labs-protocol/snarkOS",
    "source_uri": "https://github.com/ProvableHQ/snarkOS",
    "source_version": "HEAD",
    "content_hash": "c04603a8f3ed43fe32e49aca51c322ba6dea6c2c35b423245e3032cd6821567c"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:02:16.605Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a801b73c5798f995bcfb1337ef2bd68b14cee96a7cd6918a7335263fd984193d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
