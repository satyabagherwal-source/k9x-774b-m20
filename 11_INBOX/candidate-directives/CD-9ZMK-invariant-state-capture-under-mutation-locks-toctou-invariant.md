# Candidate Directive: [CD-9ZMK] Invariant State Capture Under Mutation Locks (TOCTOU Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "aleo-labs-protocol/snarkOS",
  "source_url": "https://github.com/ProvableHQ/snarkOS",
  "source_version": "741e511b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:02:16.604Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aleo-labs-protocol-snarkos",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aleo-labs-protocol/snarkOS](https://github.com/ProvableHQ/snarkOS) (Revision: `741e511b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:02:16.604Z`  
> **Learning ID**: `learn-github-aleo-labs-protocol-snarkos`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an atomic transaction or batch processing pipeline relies on external state (such as ledger height, monotonic sequence counters, or database head pointers), the state MUST be sampled exclusively *after* acquiring the exclusive update/mutation lock. Code MUST NOT use state sampled prior to lock acquisition to compute ranges, slice queues, or trigger batch deletions.

**WHY**:
Sampling state outside the lock creates a Time-of-Check to Time-of-Use (TOCTOU) race condition. An external writer (e.g., a parallel fast-sync worker, consensus finalizer, or background catchup) can mutate the head state during the window between read and lock acquisition. If queues are sliced (`drain(0..n)`) based on pre-lock values, the head elements will already exist in the underlying storage, causing verification failure. Dropping the drained slice permanently deletes valid subsequent queue elements, leaving gaps in sequence numbers that synchronization loops may never recover.

**WHEN TO APPLY**:
Apply in any distributed systems pipeline, blockchain sync manager, database write-ahead log (WAL) flusher, or streaming queue where workers read the latest committed index and commit subsequent ranges.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub fn commit_pending_blocks<N: Network>(
    &mut self,
    commit_height: u32,
    pending_blocks: &mut VecDeque<Block<N>>,
) -> Result<bool> {
    // 1. Acquire exclusive write lock first.
    let mut ledger_update = self.ledger.begin_ledger_update()?;

    // 2. Read state ONLY after the lock is held.
    let ledger_block_height = self.ledger.latest_block_height();

    // 3. Purge redundant/already-committed blocks and assert linear chain continuity.
    while let Some(pending_block) = pending_blocks.front()
        && pending_block.height() <= ledger_block_height
    {
        let height = pending_block.height();
        if self.ledger.get_block_hash(height).ok() != Some(pending_block.hash()) {
            // Divergent chain: pending blocks build on an alternative fork.
            warn!("Ledger has alternative block at height {height}. Purging pending queue.");
            pending_blocks.clear();
            return Ok(false);
        }
        trace!("Removing obsolete pending block at height {height} already present in ledger.");
        pending_blocks.pop_front();
    }

    let start_height = ledger_block_height + 1;
    if commit_height < start_height {
        return Ok(true);
    }
    let num_blocks = (commit_height - start_height + 1) as usize;

    // 4. Safely consume elements one by one without bulk draining.
    for _ in 0..num_blocks {
        let Some(pending_block) = pending_blocks.pop_front() else {
            bail!("Pending blocks queue truncated before commit height {commit_height}");
        };

        let height = pending_block.height();
        let hash = pending_block.hash();

        match ledger_update.check_block_content(pending_block) {
            Ok(block) => {
                ledger_update.advance_to_next_block(&block)?;
            }
            Err(CheckBlockError::InvalidRound { .. }) => {
                debug!("Block at height {height} does not follow ledger round sequence. Clearing queue.");
                pending_blocks.clear();
                return Ok(false);
            }
            Err(err) => {
                pending_blocks.clear();
                return Err(err.into_anyhow().context(format!(
                    "Failed to check contents of pending block {hash} at height {height}"
                )));
            }
        }
    }

    ledger_update.finish()?;
    Ok(true)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER read shared atomic state before lock acquisition to slice or drain collections:
let ledger_block_height = self.ledger.latest_block_height(); // RACE: Window open
let mut ledger_update = self.ledger.begin_ledger_update()?;  // Block committed here by another thread!
let start_height = ledger_block_height + 1;
let num_blocks = (commit_height - start_height + 1) as usize;

// ANTI-PATTERN: Draining a range removes items immediately.
// If the first block fails validation, dropping this iterator discards all valid succeeding blocks!
for pending_block in pending_blocks.drain(0..num_blocks) {
    if let Err(err) = ledger_update.check_block_content(pending_block) {
        // BUG: Drained items (0..num_blocks) are discarded from memory forever!
        return Ok(false); 
    }
}
```

**VERIFICATION METHOD**:
Enforce via multi-threaded integration harness using randomized thread interleaving or `shuttle`. Spin up a competing ledger writer thread that advances the ledger immediately prior to the sync worker calling `begin_ledger_update()`. Verify through assertions that pending queue length is preserved, no non-duplicate blocks are dropped, and no holes appear in committed height sequences.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:02:16.602Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797580936602",
    "title": "Invariant State Capture Under Mutation Locks (TOCTOU Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aleo-labs-protocol/snarkOS",
    "source_uri": "https://github.com/ProvableHQ/snarkOS",
    "source_version": "HEAD",
    "content_hash": "773c858cddc9218d7f0c886f85a7b3f74157e2cc7a85d23b724d7b8e3b8d51b1"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:02:16.602Z"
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
  "auth_token": "21b26a217ece5fe825359414cccecdbd44300172753bebc1bf6f9c51b89d8782"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
