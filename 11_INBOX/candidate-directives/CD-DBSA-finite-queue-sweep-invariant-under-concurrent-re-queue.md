# Candidate Directive: [CD-DBSA] Finite Queue Sweep Invariant Under Concurrent Re-Queue

<!-- PROVENANCE_START
{
  "source_repository": "appwrite/appwrite",
  "source_url": "https://github.com/appwrite/appwrite",
  "source_version": "c53dfd56",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-26T08:46:13.738Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-appwrite-appwrite",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [appwrite/appwrite](https://github.com/appwrite/appwrite) (Revision: `c53dfd56`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-26T08:46:13.738Z`  
> **Learning ID**: `learn-github-appwrite-appwrite`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            if ($job->getTimestamp() > $start) {
                break;
            }

            $this->requeue($queue, $job);
            $processed++;
        }

        return $processed;
    }
}
```

**NEGATIVE CONSTRAINT**:
```php
<?php
// ANTI-PATTERN: Dynamic list consumption with inclusive timestamp comparisons
public function buggyRetry(Queue $queue, ?int $limit = null): void
{
    $start = time();
    $failedKey = "{$queue->namespace}.failed.{$queue->name}";

    // CRITICAL BUG: While loop runs dynamically without bounding iterations.
    // If requeued job fails in the same second ($job->getTimestamp() == $start),
    // >= causes it to terminate immediately on valid work, while > without a counter
    // causes an infinite loop if the job lands back at the tail!
    while ($limit === null || $processed < $limit) {
        $pid = $this->commands->listRange($failedKey, 0, 0)[0] ?? null;
        if (!$pid) break;
        
        $job = $this->getJob($queue, $pid);
        
        // Flawed boundary: treats jobs from the current second as self-wrap
        if ($job->getTimestamp() >= $start) {
            break; // Dropped work!
        }
        $this->requeue($queue, $job);
    }
}
```

**VERIFICATION METHOD**:  
Inject an execution interceptor that forces every retried job to immediately call `reject()` back onto the failed queue. Execute `retry()` and assert that:
1. The sweep loop terminates after exactly $N$ iterations (where $N = \text{listSize}$ at execution start).
2. The retry attempt count increments by exactly 1 per message.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T08:46:13.736Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798274773736",
    "title": "Finite Queue Sweep Invariant Under Concurrent Re-Queue",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "appwrite/appwrite",
    "source_uri": "https://github.com/appwrite/appwrite",
    "source_version": "HEAD",
    "content_hash": "b942d57db3317a4cb43c485cd2859bd27e79b651ca5c77c5c005fbf0802f9c5c"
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
        "Harvested/verified timestamp recorded: 2026-12-26T08:46:13.736Z"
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
  "auth_token": "d3d79f1f42927a4814dfd7a3bd11c08e5c2b92105bf8dbb72719ac6905662be1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
