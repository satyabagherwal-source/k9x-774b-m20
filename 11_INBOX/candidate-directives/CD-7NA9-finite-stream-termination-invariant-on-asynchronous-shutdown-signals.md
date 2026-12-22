# Candidate Directive: [CD-7NA9] Finite Stream Termination Invariant on Asynchronous Shutdown Signals

<!-- PROVENANCE_START
{
  "source_repository": "kube-rs-kube-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T09:59:06.444Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kube-rs-kube-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kube-rs-kube-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T09:59:06.444Z`  
> **Learning ID**: `LEARN-EVO-kube-rs-kube-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When wrapping an asynchronous stream runner with a graceful shutdown trigger, the coordinator loop **MUST** evaluate termination readiness using a tri-state poll check: pending shutdown, draining active work, and terminal completion. Specifically, if the shutdown trigger fires before the underlying source stream has produced its initial event or completed initialization, the runner **MUST NOT** unconditionally yield `Poll::Pending` awaiting downstream worker completion when no active worker slots are executing. It **MUST** immediately terminate and return `Poll::Ready(None)`.

**WHY**:
In asynchronous event-driven state machines, if a shutdown signal fires before an internal store/buffer is primed (e.g., startup connection error or immediate test shutdown via `ready(())`), an invariant requiring "wait for all active tasks to drain" will deadlock the coordinator if it does not differentiate between "active tasks running" (`has_active_slots == true`) and "stream closed with zero active tasks" (`has_active_slots == false`). The consumer's `.await` on the stream never resolves, leaking memory, threads, and causing orchestrators to forcefully SIGKILL the container.

**WHEN TO APPLY**:
Apply to any asynchronous event stream, runner, controller, or worker pool (especially in Rust `futures::Stream` implementations or Go channel workers) that accepts an external cancellation/shutdown signal and orchestrates concurrent processing pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::pin::Pin;
use std::task::{Context, Poll};
use futures::Stream;

pub struct ControlledRunner<S, F> {
    scheduler: S,
    shutdown_signal: F,
    active_worker_count: usize,
    shutdown_triggered: bool,
}

impl<S, F> Stream for ControlledRunner<S, F>
where
    S: Stream + Unpin,
    F: std::future::Future<Output = ()> + Unpin,
{
    type Item = S::Item;

    fn poll_next(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>> {
        let this = &mut *self;

        // 1. Check if shutdown has been signalled
        if !this.shutdown_triggered && Pin::new(&mut this.shutdown_signal).poll(cx).is_ready() {
            this.shutdown_triggered = true;
        }

        // 2. Drive the upstream scheduler/event stream
        match Pin::new(&mut this.scheduler).poll_next(cx) {
            Poll::Ready(Some(item)) => {
                this.active_worker_count += 1;
                Poll::Ready(Some(item))
            }
            Poll::Pending => {
                // Upstream has no items right now. If shutting down and active workers
                // are still finishing, wait for them. If shutting down and ZERO workers
                // are active, terminate the stream immediately.
                if this.shutdown_triggered {
                    if this.active_worker_count == 0 {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T09:59:06.652Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797933546651",
    "title": "Finite Stream Termination Invariant on Asynchronous Shutdown Signals",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kube-rs-kube-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "26834405e10f7292738239a722a838aa508ad540c7eee811d32d2431fb397ce3"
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
        "Harvested/verified timestamp recorded: 2026-12-22T09:59:06.653Z"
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
  "auth_token": "ce9a8b6a5cd2d45bf14e6030576c12b823ef4faa4e3e9aa18459582c8607fae9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
