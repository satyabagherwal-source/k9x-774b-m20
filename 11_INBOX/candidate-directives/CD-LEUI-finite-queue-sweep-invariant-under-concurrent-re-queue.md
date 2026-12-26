# Candidate Directive: [CD-LEUI] Finite Queue Sweep Invariant Under Concurrent Re-Queue

<!-- PROVENANCE_START
{
  "source_repository": "appwrite-appwrite-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T08:52:30.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-appwrite-appwrite-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [appwrite-appwrite-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T08:52:30.730Z`  
> **Learning ID**: `LEARN-EVO-appwrite-appwrite-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:  
Queue recovery workers or sweeper loops MUST establish an immutable upper-bound iteration counter derived from the instantaneous queue size at the start of the sweep before executing state modifications. The sweep loop MUST decrement this counter on every step and terminate when it reaches zero, regardless of items appended during iteration.

**WHY**:  
When a failed message is retried or requeued, downstream execution can fail immediately within the same millisecond or sub-second window, placing the job right back into the failed queue. If the sweep condition dynamically inspects queue length or relies on timestamp boundaries without a decremented limit counter, a rapid re-failure causes an infinite or runaway loop. This starves the event loop, creates lock contention, exhausts Redis command limits, and inflates worker metrics.

**WHEN TO APPLY**:  
Any queue worker, dead-letter queue (DLQ) retry task, or background reconciler running over Redis lists (`RPUSH`/`LPOP`), database-backed job tables, or message brokers where recovered jobs can re-enter the queue being swept.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
<?php

declare(strict_types=1);

namespace Utopia\Queue\Broker;

use Utopia\Queue\Queue;

class RedisBroker
{
    /**
     * Retries failed jobs from the dead-letter list safely.
     */
    public function retry(Queue $queue, ?int $limit = null, ?int $maxAttempts = null): int
    {
        $processed = 0;
        $failedKey = "{$queue->namespace}.failed.{$queue->name}";
        $start = time();

        // Snapshot remaining jobs based exclusively on queue length before sweeping.
        $remaining = $this->commands->listSize($failedKey);

        // Terminate strictly when iteration budget is exhausted or limit is satisfied.
        while ($remaining-- > 0 && ($limit === null || $processed < $limit)) {
            $pid = $this->commands->listRange($failedKey, 0, 0)[0] ?? null;

            if ($pid === null) {
                break;
            }

            $job = $this->getJob($queue, $pid);
            if ($job === null) {
                // Remove expired or phantom payload reference to unblock the list
                $this->commands->listRemove($failedKey, $pid, 1);
                continue;
            }

            // Reject jobs published AFTER this sweep started (handles parallel sweeps)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T08:52:30.952Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798275150952",
    "title": "Finite Queue Sweep Invariant Under Concurrent Re-Queue",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "appwrite-appwrite-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "dcbfb1ba4ea791ef0b4afd5a412c4a531204c105e9999d72d95fb8e6dcb174f2"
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
        "Harvested/verified timestamp recorded: 2026-12-26T08:52:30.952Z"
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
  "auth_token": "386a34d67cd0aab39969ecba20f78d9d488af1d49ae3ea0e9c73358cff424947"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
