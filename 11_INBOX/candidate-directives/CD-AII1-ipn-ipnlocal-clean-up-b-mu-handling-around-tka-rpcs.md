# Candidate Directive: [CD-AII1] ipn/ipnlocal: clean up b.mu handling around TKA RPCs

<!-- PROVENANCE_START
{
  "source_repository": "tailscale/tailscale",
  "source_url": "https://github.com/tailscale/tailscale",
  "source_version": "bbf727de",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-14T15:23:54.025Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tailscale-tailscale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tailscale/tailscale](https://github.com/tailscale/tailscale) (Revision: `bbf727de`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-14T15:23:54.025Z`  
> **Learning ID**: `learn-github-tailscale-tailscale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `ipn/ipnlocal/local.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tailscale/tailscale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bbf727de`: ipn/ipnlocal: clean up b.mu handling around TKA RPCs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `ipn/ipnlocal/local.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	var notify ipn.Notify
	prefs, ok := b.setControlClientStatusPrefsLocked(c, st, &notify)
	if !ok {
		b.mu.Unlock()
		return
	}
	if st.NetMap != nil && b.tkaNeedsSyncLocked(st.NetMap) {
		// TKA sync does network RPCs, which must not be done while
		// holding b.mu. Nothing computed above carries across this
		// unlock except notify; [LocalBackend.setControlClientStatusNetmapLocked]
		// starts fresh from the current state.
		//
		// TODO(bradfitz): when TKA moves to feature/tailnetlock, replace
		// this with an ipnext hook called without b.mu, taking narrow
		// inputs (TKA enabled, TKA head, node key) rather than the netmap.
		b.mu.Unlock()
		if err := b.tkaSyncIfNeeded(st.NetMap, prefs); err != nil {
			// The netmap is still applied below. If the sync failed or was
			// abandoned (such as with [errTKAStateChanged] after a
			// concurrent TailnetLockForceLocalDisable), the netmap is
			// still the latest one from control for this profile, and it
			// is filtered against whatever b.tka is now. A profile switch
			// or logout replaces b.cc, which the netmap half checks.
			b.logf("[v1] TKA sync error: %v", err)
		}
		b.mu.Lock()
	}
	b.setControlClientStatusNetmapLocked(c, st
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	defer b.mu.Unlock()
	b.setControlClientStatusLocked(c, st)
// setControlClientStatusLocked is the locked version of SetControlClientStatus.
		return
			return
		return
	}

	if !b.applyControlClientStatusLocked(c, st) {
		return
	if st.URL != "" {
		b.logf("Received auth URL: %.20v...", st.URL)
		b.setAuthURLLocked(st.URL)
	}
	b.stateMachineLocked()
	// This is currently (2020-07-28) necessary; conditionally disabling it is fragile!
	// This is where netmap information gets propagated to router and magicsock.
	b.authReconfigLocked()
}
// applyControlClientStatusLocked applies a status that carries no error. It
// updates the login state, the prefs, the netmap, and the exit node, sends
// one [ipn.Notify] for everything it changed, and reports whether the caller
// should go on to run the state machine.
//
// b.mu must be held.
func (b *LocalBackend) applyControlClientStatusLocked(c controlclient.Client, st controlclient.Status) (runStateMachine bool) {
	// notify collects the login, prefs, netmap, and exit node changes from
	// this status. The deferred call sends it on every return, if any
	// field was set.
	var notify ipn.Notify
	defer func() {
		if !notify.IsZero() {
			b.sendL
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bbf727de` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T15:23:54.023Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797261834023",
    "title": "ipn/ipnlocal: clean up b.mu handling around TKA RPCs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tailscale/tailscale",
    "source_uri": "https://github.com/tailscale/tailscale",
    "source_version": "HEAD",
    "content_hash": "f94db981ffbacfd06255c33623726056abdaeda227c73a7f0c55d98fbf155bcd"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T15:23:54.023Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "6feb019a16cdf65f57256f8c483de2777ac5ceddc69e80d5be50121190851ff7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
