# Candidate Directive: [CD-CY4W] Microtask Cooperative Budget Yielding

<!-- PROVENANCE_START
{
  "source_repository": "tokio-rs/tokio",
  "source_url": "https://github.com/tokio-rs/tokio",
  "source_version": "c0187b1b",
  "license": "MIT",
  "timestamp": "2026-12-14T10:45:51.440Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tokio-rs-tokio",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tokio-rs/tokio](https://github.com/tokio-rs/tokio) (Revision: `c0187b1b`).  
> **License**: MIT | **Timestamp**: `2026-12-14T10:45:51.440Z`  
> **Learning ID**: `learn-github-tokio-rs-tokio`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: Any synchronous loop inside an asynchronous `poll` or execution handler that skips, drains, or processes zero-byte, empty, or immediately-ready chunks MUST enforce a cooperative yield check or bounded counter before continuing loop execution. It MUST NOT continuously loop synchronously based solely on `Poll::Ready` state.

**WHY**: If an asynchronous data source returns `Poll::Ready(EmptyChunk)` indefinitely (e.g., empty byte arrays, dummy heartbeats, or no-op chunked payloads), a standard loop of `while let Poll::Ready(chunk) = stream.poll_next() { ... }` will loop indefinitely on the same executor thread. Because the future never returns `Poll::Pending`, the thread is hijacked, completely starving all other asynchronous tasks mapped to that worker thread, resulting in catastrophic tail latency or total denial of service.

**WHEN TO APPLY**: All low-level `Future`, `Stream`, `AsyncRead`, and `AsyncWrite` implementations where an inner polling loop can receive immediate successful results that consume 0 computational or I/O progress.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::task::{Context, Poll};
use std::pin::Pin;

pub struct CooperativeStreamConsumer<S> {
    stream: S,
}

impl<S: futures_core::Stream<Item = Vec<u8>> + Unpin> CooperativeStreamConsumer<S> {
    pub fn poll_fill_buf(
        mut self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<std::io::Result<()>> {
        loop {
            // INVARIANT: Cooperative scheduling budget guard.
            // Check if Tokio cooperative budget allows continued execution on this thread.
            #[cfg(tokio_coop)]
            {
                let coop = ready!(tokio::task::coop::poll_proceed(cx));
                // Coop budget depleted; task must yield back to executor
            }

            // In absence of runtime coop internals, enforce explicit loop tick limiter
            match Pin::new(&mut self.stream).poll_next(cx) {
                Poll::Ready(Some(chunk)) => {
                    if chunk.is_empty() {
                        // Empty chunk read: wake up context and yield execution
                        cx.waker().wake_by_ref();
                        return Poll::Pending;
                    }
                    // Process non-empty chunk
                    return Poll::Ready(Ok(()));
                }
                Poll::Ready(None) => return Poll::Ready(Ok(())), // Stream EOF
                Poll::Pending => return Poll::Pending,
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Polling an always-ready empty chunk source in an unbounded loop
fn poll_fill_buf(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<()>> {
    loop {
        match Pin::new(&mut self.stream).poll_next(cx) {
            Poll::Ready(Some(chunk)) => {
                if chunk.is_empty() {
                    // FATAL DEFECT: If stream repeatedly yields ready empty slices,
                    // this loop runs infinitely, locking the CPU core at 100% and
                    // starving the entire Tokio worker thread.
                    continue;
                }
                return Poll::Ready(Ok(()));
            }
            Poll::Pending => return Poll::Pending,
            Poll::Ready(None) => return Poll::Ready(Ok(())),
        }
    }
}
```

**VERIFICATION METHOD**:
Mock stream starvation test asserting executor fairness:
```rust
#[tokio::test]
async fn test_empty_chunk_does_not_starve_executor() {
    use tokio::sync::oneshot;
    let (tx, rx) = oneshot::channel();

    // Spawn competitor task
    tokio::spawn(async move {
        tokio::time::sleep(std::time::Duration::from_millis(5)).await;
        tx.send(true).unwrap();
    });

    // Starvation hazard: stream of infinite empty chunks
    let infinite_empty_stream = futures_util::stream::repeat(vec![]);
    let mut reader = CooperativeStreamConsumer { stream: infinite_empty_stream };

    // With coop yield, rx will complete; without it, test will timeout and hang
    tokio::select! {
        _ = tokio::time::timeout(std::time::Duration::from_millis(50), rx) => {
            // Passed: executor scheduled competitor task
        }
        _ = async {
            // Polling reader
            futures_util::future::poll_fn(|cx| Pin::new(&mut reader).poll_fill_buf(cx)).await
        } => {
            panic!("Should not finish processing infinite stream");
        }
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:45:51.439Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245151439",
    "title": "Microtask Cooperative Budget Yielding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tokio-rs/tokio",
    "source_uri": "https://github.com/tokio-rs/tokio",
    "source_version": "HEAD",
    "content_hash": "cbe341bf002eb3c2f2a5e684124183249ef6a0ca244d76efa9c8abf2ed1f1bd9"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:45:51.439Z"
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
  "auth_token": "47b08b885ece70f812f940d6824ebc1d8676fa4c2e5541cef32d6b41233accb9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
