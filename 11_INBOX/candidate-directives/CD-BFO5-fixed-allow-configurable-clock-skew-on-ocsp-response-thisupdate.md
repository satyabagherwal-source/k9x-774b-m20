# Candidate Directive: [CD-BFO5] [FIXED] Allow configurable clock skew on OCSP response ThisUpdate

<!-- PROVENANCE_START
{
  "source_repository": "nats-io/nats-server",
  "source_url": "https://github.com/nats-io/nats-server",
  "source_version": "398dbe22",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T06:41:43.446Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nats-io-nats-server",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nats-io/nats-server](https://github.com/nats-io/nats-server) (Revision: `398dbe22`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T06:41:43.446Z`  
> **Learning ID**: `learn-github-nats-io-nats-server`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `server/ocsp.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nats-io/nats-server. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6cdf62e8`: [FIXED] Allow configurable clock skew on OCSP response ThisUpdate. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/ocsp.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	maxOCSPAllowedClockSkew  = 5 * time.Minute
		if err := validOCSPResponse(resp, oc.srv.ocspAllowedClockSkew()); err == nil {
	if err := validOCSPResponse(resp, oc.srv.ocspAllowedClockSkew()); err != nil {
				// Check that the OCSP response is effective, take our clockskew and the default validity
				peerOpts := certidp.OCSPPeerConfig{ClockSkew: srv.ocspAllowedClockSkew().Seconds(), TTLUnsetNextUpdate: -1}
func validOCSPResponse(r *ocsp.Response, skew time.Duration) error {
	now := time.Now()
	if !r.NextUpdate.IsZero() && r.NextUpdate.Before(now) {
		return fmt.Errorf("invalid ocsp NextUpdate, is past time: %s (now %s)", t, now.UTC().Format(time.RFC3339Nano))
	// Allow for the OCSP responder's clock being ahead of ours.
	if r.ThisUpdate.After(now.Add(skew)) {
		return fmt.Errorf("invalid ocsp ThisUpdate, is future time: %s (now %s, allowed clock skew %v)", t, now.UTC().Format(time.RFC3339Nano), skew)

// ocspAllowedClockSkew returns the clock difference allowed when checking
// OCSP responses, from the ocsp config or the default.
func (s *Server) ocspAllowedClockSkew() time.Duration {
	if oc := s.getOpts().OCSPConfig; oc != nil && oc.AllowedClockSkew != nil {
		return *oc.AllowedC
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		if err := validOCSPResponse(resp); err == nil {
	if err := validOCSPResponse(resp); err != nil {
				// Check that the OCSP response is effective, take defaults for clockskew and default validity
				peerOpts := certidp.OCSPPeerConfig{ClockSkew: -1, TTLUnsetNextUpdate: -1}
func validOCSPResponse(r *ocsp.Response) error {
	if !r.NextUpdate.IsZero() && r.NextUpdate.Before(time.Now()) {
		return fmt.Errorf("invalid ocsp NextUpdate, is past time: %s", t)
	if r.ThisUpdate.After(time.Now()) {
		return fmt.Errorf("invalid ocsp ThisUpdate, is future time: %s", t)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6cdf62e8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T06:41:43.444Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796971303444",
    "title": "[FIXED] Allow configurable clock skew on OCSP response ThisUpdate",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nats-io/nats-server",
    "source_uri": "https://github.com/nats-io/nats-server",
    "source_version": "HEAD",
    "content_hash": "aee6cb73f7b2147e7e20e2bc864927810980578a0a64307fd37f2130b9e0ec7d"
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
        "Harvested/verified timestamp recorded: 2026-12-11T06:41:43.444Z"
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
  "auth_token": "d72ad320c431167e2e8d837142b9a82ac2190e7bddbf34a6fe580e1d0e904c64"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
