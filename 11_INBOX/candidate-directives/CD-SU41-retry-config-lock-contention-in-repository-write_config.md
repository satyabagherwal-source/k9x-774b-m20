# Candidate Directive: [CD-SU41] retry config.lock contention in Repository::write_config

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "68e0e4af",
  "license": "Apache-2.0",
  "timestamp": "2026-12-28T15:05:32.785Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `68e0e4af`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-28T15:05:32.785Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/commands/config/plugins.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in max-sixty/worktrunk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1b5a3ddc`: config): retry config.lock contention in Repository::write_config. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/commands/config/plugins.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use worktrunk::git::{Repository, WorktrunkError};
/// Claude Code runs the marker events as async hooks, so it does not wait for
/// one write before starting the next event's hook, and sessions across
/// worktrees share the repository's `config.lock` (handled by
/// [`Repository::set_config`] and [`Repository::unset_config`]). Writes are
/// not ordered: within a session the events arrive far apart, and an
        if let Some(marker) = marker {
            let value = serde_json::json!({
                "marker": marker,
                "set_at": worktrunk::utils::epoch_now(),
            });
            repo.set_config(&key, &value.to_string())
        } else {
            repo.unset_config(&key).map(|_| ())
        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use worktrunk::git::{CommandError, Repository, WorktrunkError};
/// Claude Code runs the marker events as async hooks, so it no longer waits for
/// one write before starting the next event's hook, and every worktree's
/// sessions share the repository's `config.lock`. A write that finds the lock
/// held retries briefly instead of dropping the marker. Writes are not
/// ordered: within a session the events arrive far apart, and an
        retry_on_config_lock(|| {
            if let Some(marker) = marker {
                let value = serde_json::json!({
                    "marker": marker,
                    "set_at": worktrunk::utils::epoch_now(),
                });
                repo.set_config(&key, &value.to_string())
            } else {
                repo.unset_config(&key).map(|_| ())
            }
        })
/// Runs a `git config` write, retrying while another writer holds
/// `config.lock`. Git exits with -1 when it cannot take the lock (255 on Unix).
///
/// Git 2.56 waits for the lock itself, for `core.configLockTimeout` (1s by
/// default); older Gits fail at once. Retrying until the same 1s deadline gives
/// older Gits Git's own default and adds no wait on to
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1b5a3ddc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T15:05:32.783Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798470332783",
    "title": "retry config.lock contention in Repository::write_config",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "8bc19f17ff4386101f07c17c5678cd59530edca6ccf888626cfbe9fd94c75b49"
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
        "Harvested/verified timestamp recorded: 2026-12-28T15:05:32.783Z"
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
  "auth_token": "58b747486040440b52eefc28a10ad16b3ebc7030b8a9778d404f211da6ce12a4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
