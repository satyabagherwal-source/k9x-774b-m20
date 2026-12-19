# Candidate Directive: [CD-P87S] Leak-Proof Batch Timer Pipeline Invariant

<!-- PROVENANCE_START
{
  "source_repository": "argoproj/argo-events",
  "source_url": "https://github.com/argoproj/argo-events",
  "source_version": "a5d4b427",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T08:57:47.224Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-argoproj-argo-events",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj/argo-events](https://github.com/argoproj/argo-events) (Revision: `a5d4b427`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T08:57:47.224Z`  
> **Learning ID**: `learn-github-argoproj-argo-events`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing an asynchronous batching buffer channel driven by dual triggers (max slice size $N$ OR timeout $D$), the timer MUST be stopped and drained prior to resetting, and the batch slice MUST be explicitly set to `nil` rather than re-sliced to `batch[:0]` to guarantee garbage collection of batched object references.

**WHY**:
Using `batch[:0]` retains pointers to the underlying backing array elements, causing memory leaks for buffered objects that are otherwise out of scope. Furthermore, calling `timer.Reset()` on an active Go `time.Timer` without stopping and draining causes race conditions and premature batch firings.

**WHEN TO APPLY**:
Any stream aggregator, log forwarder, event buffer, or database bulk-insert worker in Go.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted and generalized from pkg/eventbus/kafka/base/utils.go
package pipeline

import "time"

// Batch batches items from channel 'in' until 'n' elements are accumulated or 'd' duration passes.
func Batch[T any](n int, d time.Duration, in <-chan T) <-chan []T {
	out := make(chan []T, 1)

	go func() {
		var batch []T
		timer := time.NewTimer(d)
		if !timer.Stop() {
			select {
			case <-timer.C:
			default:
			}
		}

		defer close(out)
		defer timer.Stop()

		for {
			select {
			case item, ok := <-in:
				if !ok {
					if len(batch) > 0 {
						out <- batch
					}
					return
				}
				if len(batch) == 0 {
					timer.Reset(d)
				}
				batch = append(batch, item)
				if len(batch) == n {
					if !timer.Stop() {
						select {
						case <-timer.C:
						default:
						}
					}
					out <- batch
					batch = nil // Releases pointers to avoid memory retention
				}
			case <-timer.C:
				if len(batch) > 0 {
					out <- batch
					batch = nil // Releases pointers to avoid memory retention
				}
			}
		}
	}()

	return out
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Leaks memory via underlying array retention and exposes timer race
func LeakyBatch[T any](n int, d time.Duration, in <-chan T) <-chan []T {
	out := make(chan []T)
	go func() {
		batch := make([]T, 0, n)
		timer := time.NewTimer(d)
		for {
			select {
			case item := <-in:
				batch = append(batch, item)
				if len(batch) == n {
					out <- batch
					batch = batch[:0] // LEAK: Retains object references in hidden memory!
				}
			case <-timer.C:
				out <- batch
				batch = batch[:0] // LEAK: Backing array elements not freed!
				timer.Reset(d)   // RACE: Reset without stop/drain check!
			}
		}
	}()
	return out
}
```

**VERIFICATION METHOD**:
Run unit tests with race detection (`go test -race -v`) and verify via heap allocation tests that memory drops to zero after consuming batches of large structs.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:57:47.223Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670667223",
    "title": "Leak-Proof Batch Timer Pipeline Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "argoproj/argo-events",
    "source_uri": "https://github.com/argoproj/argo-events",
    "source_version": "HEAD",
    "content_hash": "f13ef6f6b10f7ef0fe510296fed52351c76633ff3f8ccac6b6c1be141cc6848e"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:57:47.223Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "49d7b34703eb7344a98dc06b16dadface9afe7c18f05172b86b813089888fdb8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
