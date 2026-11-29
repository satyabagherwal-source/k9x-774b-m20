# Candidate Directive: [CD-E4DF] feature/captiveportal: run detection once per network or connectivity change

<!-- PROVENANCE_START
{
  "source_repository": "tailscale/tailscale",
  "source_url": "https://github.com/tailscale/tailscale",
  "source_version": "16ffe73e",
  "license": "BSD-3-Clause",
  "timestamp": "2026-11-29T23:11:32.259Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tailscale-tailscale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale/tailscale](https://github.com/tailscale/tailscale) (Revision: `16ffe73e`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-11-29T23:11:32.259Z`  
> **Learning ID**: `learn-github-tailscale-tailscale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `feature/captiveportal/captiveportal.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `16ffe73e`: feature/captiveportal: run detection once per network or connectivity change. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `feature/captiveportal/captiveportal.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"sync/atomic"
	"tailscale.com/net/netmon"
	"tailscale.com/syncs"
// Captive portal detection is retried while connectivity remains impacted,
// after minRetryInterval at first and then doubling up to maxRetryInterval.
const (
	minRetryInterval = 2 * time.Second
	maxRetryInterval = 60 * time.Second
)

	// captiveDetectionDue is whether captive portal detection
	// should run the next time connectivity is found impacted.
	captiveDetectionDue atomic.Bool

	// captivePortalDetected is whether the last detection found
	// a captive portal and connectivity has been impacted since.
	captivePortalDetected atomic.Bool

	// retryTimer calls [Extension.retryCaptiveDetection].
	// It is running from the first detection after connectivity
	// became impacted until connectivity is no longer impacted.
	retryTimer *time.Timer

	// retryInterval is the delay before the next retry,
	// or zero if detection has not run since it was last reset.
	retryInterval syncs.AtomicValue[time.Duration]

	onDetectionForTest func() // called at the start of each detection
	e.captiveDetectionDue.Store(true)
	e.retryTimer = time.AfterFunc(minRetryInterval, e.retryCaptiveDetection)
	e.retryTimer.Stop()
	eventbus.Sub
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// captivePortalDetectionDelay is the duration to wait in an unhealthy state with connectivity broken
// before running captive portal detection.
const captivePortalDetectionDelay = 2 * time.Second
// state changes. It ignores changes to the [captivePortalWarnable], which are
// made by check itself.
	if c.Warnable != captivePortalWarnable {
// if connectivity has been impacted for [captivePortalDetectionDelay],
	if e.wantCaptiveDetection() {
		select {
		case <-e.ctx.Done():
			return
		case <-time.After(captivePortalDetectionDelay):
		}
		// If connectivity is not impacted, we know for sure
		// we're not behind a captive portal.
		e.health.SetHealthy(captivePortalWarnable)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `16ffe73e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T23:11:32.257Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795993892257",
    "title": "feature/captiveportal: run detection once per network or connectivity change",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tailscale/tailscale",
    "source_uri": "https://github.com/tailscale/tailscale",
    "source_version": "HEAD",
    "content_hash": "a89aaacf6b2f01e627d29fbad21ef927a066493bb1e1fc452203ffd3134fff55"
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
        "Harvested/verified timestamp recorded: 2026-11-29T23:11:32.257Z"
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
  "auth_token": "16e13ac63dea6716ce3c1b06561403d13b0227ef531724ce27326213ec526c57"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
