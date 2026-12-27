# Candidate Directive: [CD-HND1] stop a cancelled scan between the steps of a request

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "d115e10d",
  "license": "MIT",
  "timestamp": "2026-12-27T09:33:15.013Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `d115e10d`).  
> **License**: MIT | **Timestamp**: `2026-12-27T09:33:15.013Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/protocols/network/request.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d115e10d`: network): stop a cancelled scan between the steps of a request. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/protocols/network/request.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	scanContext := input.Context()
	var (
		cancelErr    error
		inFlightRead bool
	)
	for step, input := range request.Inputs {
		// A cancelled scan stops between the steps of the request. The step in
		// flight is allowed to finish, because it has already been sent, but
		// the steps after it are not started: each of them would wait out the
		// read timeout of a scan that is already over.
		//
		// The final read after this loop belongs to that step in flight, not to
		// a step of its own: it reads the response to data that has already
		// been sent, and a matcher reads those bytes, so it is not skipped
		// here. A one-step request therefore still waits out the read timeout
		// once when the scan is cancelled, which is the same bound the step in
		// flight already has.
		//
		// The steps already answered still go to the matchers below, as they
		// did before the check, and the request then reports the cancellation.
		if err := scanContext.Err(); err != nil {
			if step == 0 {
				// nothing was sent: a skipped request is a processed request, not a failure.
				request.options.Progress.IncrementRequests()
				return err
			}
			cancelErr = err
			inFlightRead = request.Inp
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	for _, input := range request.Inputs {
	final, readErr := ConnReadNWithTimeout(conn, int64(bufferSize), request.options.Options.GetTimeouts().TcpReadTimeout)
	if readErr != nil {
		// The final read is optional (#4737), so its end is not an error. It
		// writes no trace entry: that would put an error in -elog and in the
		// -hps error table for a request that may have matched.
		gologger.Verbose().Msgf("could not read more data from %s: %s", actualAddress, readErr)
	return nil
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d115e10d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T09:33:15.011Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798363995011",
    "title": "stop a cancelled scan between the steps of a request",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery/nuclei",
    "source_uri": "https://github.com/projectdiscovery/nuclei",
    "source_version": "HEAD",
    "content_hash": "0b788a26c42abfbf628db2369088399342b6257759034b47f718aba8e7a00af1"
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
        "Harvested/verified timestamp recorded: 2026-12-27T09:33:15.011Z"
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
  "auth_token": "577761d0a9d1cadfbb57cf8b6c7679842993290237528567b28f6252ccd0615d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
