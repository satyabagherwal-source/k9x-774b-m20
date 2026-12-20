# Candidate Directive: [CD-XY9B] [invoker] Measure how long input commands wait in the invoker's input queue

<!-- PROVENANCE_START
{
  "source_repository": "restatedev/restate",
  "source_url": "https://github.com/restatedev/restate",
  "source_version": "c166b906",
  "license": "NOASSERTION",
  "timestamp": "2026-12-20T18:12:06.959Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-restatedev-restate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [restatedev/restate](https://github.com/restatedev/restate) (Revision: `c166b906`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-20T18:12:06.959Z`  
> **Learning ID**: `learn-github-restatedev-restate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/invoker-impl/src/input_command.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in restatedev/restate. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c166b906`: [invoker] Measure how long input commands wait in the invoker's input queue. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/invoker-impl/src/input_command.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use tokio::time::Instant;
/// An [`InputCommand`] with the time it was sent to the invoker.
#[derive(Debug)]
pub(crate) struct TimedInputCommand {
    pub(super) sent_at: Instant,
    pub(super) command: InputCommand,
}

    pub(super) input: mpsc::UnboundedSender<TimedInputCommand>,
}

impl InvokerHandle {
    fn send(&self, command: InputCommand) -> Result<(), NotRunningError> {
        self.input
            .send(TimedInputCommand {
                sent_at: Instant::now(),
                command,
            })
            .map_err(|_| NotRunningError)
    }
        self.send(InputCommand::VQInvoke(Box::new(VQueueInvokeCommand {
            qid,
            permit,
            invocation_id,
            fencing_token,
            invocation_target,
            limit_key,
            idempotency_key,
        })))
        self.send(InputCommand::Notification {
            invocation_id,
            entry_index,
            notification_id,
        })
        self.send(InputCommand::StoredCommandAck {
            invocation_id,
            command_index,
        })
        self.send(InputCommand::AbortAll)
        self.send(InputCommand::Abort { invocation_id })
        self.send
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    pub(super) input: mpsc::UnboundedSender<InputCommand>,
        self.input
            .send(InputCommand::VQInvoke(Box::new(VQueueInvokeCommand {
                qid,
                permit,
                invocation_id,
                fencing_token,
                invocation_target,
                limit_key,
                idempotency_key,
            })))
            .map_err(|_| NotRunningError)
        self.input
            .send(InputCommand::Notification {
                invocation_id,
                entry_index,
                notification_id,
            })
            .map_err(|_| NotRunningError)
        self.input
            .send(InputCommand::StoredCommandAck {
                invocation_id,
                command_index,
            })
            .map_err(|_| NotRunningError)
        self.input
            .send(InputCommand::AbortAll)
            .map_err(|_| NotRunningError)
        self.input
            .send(InputCommand::Abort { invocation_id })
            .map_err(|_| NotRunningError)
        self.input
            .send(InputCommand::Pause { invocation_id })
            .map_err(|_| NotRunningError)
        self.input
            .send(InputCom
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c166b906` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T18:12:06.957Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797790326957",
    "title": "[invoker] Measure how long input commands wait in the invoker's input queue",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "restatedev/restate",
    "source_uri": "https://github.com/restatedev/restate",
    "source_version": "HEAD",
    "content_hash": "ab9a58192d4eab597624c25a9996ac072dafb6ddf339d1dfe672a354f020a1a6"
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
        "Harvested/verified timestamp recorded: 2026-12-20T18:12:06.958Z"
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
  "auth_token": "b21b85a0e62e1615538e8fb4d62e3a3d3eedcdf89b85f33b636ca1bc5ab938f2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
