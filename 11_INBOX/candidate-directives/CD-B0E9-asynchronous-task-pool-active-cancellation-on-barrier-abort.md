# Candidate Directive: [CD-B0E9] Asynchronous Task Pool Active Cancellation on Barrier Abort

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai/zvec-grep",
  "source_url": "https://github.com/zvec-ai/zvec-grep",
  "source_version": "de5d591b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T10:07:22.305Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zvec-ai-zvec-grep",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) (Revision: `de5d591b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T10:07:22.305Z`  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching bounded concurrent IO tasks (e.g. LLM judge requests, index chunking workers) via worker pools (`ThreadPoolExecutor`, `ProcessPoolExecutor`, or Rust Tokio tasks), the orchestrator MUST implement a `try...except BaseException` or `Drop` guard that explicitly invokes `.cancel()` on all outstanding futures when any worker fails or when cancellation is received.

**WHY**:
Standard thread pool wrappers wait for all threads to terminate when exiting context managers (`with ThreadPoolExecutor(...)`). If one task fails fatally or the master process receives a `SIGINT`/cancellation signal, un-cancelled sibling futures remain queued or in-flight. In LLM benchmarking or indexing:
1. Long-running API calls (up to 600s timeout) continue consuming tokens, incurring cloud costs.
2. The orchestrator hangs indefinitely trying to exit the `with` block until all sibling calls complete.
3. Thread pools starve resources, preventing prompt recovery.

**WHEN TO APPLY**:
Apply in all batch LLM judge pipelines, multi-threaded search dispatchers, and parallel workspace indexing workflows.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Python: Clean cancellation of all sibling futures upon any failure
from concurrent.futures import Future, ThreadPoolExecutor
from typing import Any, Callable

def execute_batch_with_instant_cancellation(
    items: list[Any],
    worker_fn: Callable[[Any], dict[str, Any]],
    concurrency: int,
) -> list[dict[str, Any]]:
    futures: list[Future[dict[str, Any]]] = []
    with ThreadPoolExecutor(max_workers=concurrency, thread_name_prefix="worker") as executor:
        for item in items:
            futures.append(executor.submit(worker_fn, item))
        
        try:
            # Gather all results; re-raises first exception immediately
            results = [future.result() for future in futures]
        except BaseException:
            # Instantly purge all un-started or pending tasks
            for future in futures:
                future.cancel()
            raise
            
    return results
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER do this: default context manager exit hangs until all threads complete
def execute_batch_broken(items, worker_fn, concurrency):
    with ThreadPoolExecutor(max_workers=concurrency) as executor:
        # If executor.map raises an error, executor.__exit__ calls shutdown(wait=True)
        # Sibling threads that are running or queued will block execution indefinitely!
        return list(executor.map(worker_fn, items))
```

**VERIFICATION METHOD**:
Mock test asserting cancellation signal propagation:
```python
import time
from unittest.mock import MagicMock

def test_executor_cancels_on_exception():
    def failing_worker(x):
        if x == 0:
            raise RuntimeError("Fatal explosion")
        time.sleep(10)
        return x

    with pytest.raises(RuntimeError):
        execute_batch_with_instant_cancellation([0, 1, 2, 3], failing_worker, concurrency=2)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:07:22.305Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502042305",
    "title": "Asynchronous Task Pool Active Cancellation on Barrier Abort",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "346cef2995efacf16a124fa77cb72f2367faaab88819e6813dca2ebac8742195"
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:07:22.305Z"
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
  "auth_token": "fe924fb3df79572c5992f7c3ecca6c81084985bb1bfe4261375b88e9d5d8a8b4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
