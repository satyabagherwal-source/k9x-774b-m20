# Candidate Directive: [CD-JZK2] Asynchronous Task Pool Active Cancellation on Barrier Abort

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T04:54:05.619Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T04:54:05.619Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T04:54:05.762Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797569645762",
    "title": "Asynchronous Task Pool Active Cancellation on Barrier Abort",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai-zvec-grep-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6456ee514d23288f484388d58d4930cb85bbf57055a8db90971d13ae70667bbf"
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
        "Harvested/verified timestamp recorded: 2026-12-18T04:54:05.762Z"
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
  "auth_token": "745919ee87eddf6f3c92d4de7f5e5b36e1bf0b59caa001f8d3c9194cb34f05a8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
