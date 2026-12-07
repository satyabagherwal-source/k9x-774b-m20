# Candidate Directive: [CD-SZBO] Empirical Invariant Guard in hosts.go

<!-- PROVENANCE_START
{
  "source_repository": "gravitl/netmaker",
  "source_url": "https://github.com/gravitl/netmaker",
  "source_version": "b706ecb3",
  "license": "NOASSERTION",
  "timestamp": "2026-12-07T15:12:34.260Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-gravitl-netmaker",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gravitl/netmaker](https://github.com/gravitl/netmaker) (Revision: `b706ecb3`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-07T15:12:34.260Z`  
> **Learning ID**: `learn-github-gravitl-netmaker`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `controllers/hosts.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gravitl/netmaker. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `36dc53c7`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `controllers/hosts.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// @Failure     400 {object} models.ErrorResponse
// @Failure     403 {object} models.ErrorResponse
	urlHostID := mux.Vars(r)["hostid"]
	if newHostData.ID != "" && newHostData.ID != urlHostID {
		logic.ReturnErrorResponse(w, r, logic.FormatError(
			errors.New("host id in request body does not match host id in url"),
			logic.BadReq,
		))
		return
	}

	hostID, err := uuid.Parse(urlHostID)
	newHostData.ID = hostID.String()

	// authorize before looking the host up, so out-of-scope callers
	// cannot probe which host ids exist.
	if !logic.HostInAPIKeyScope(r.Context(), hostID.String(), schema.APIKeyPermissionModify) {
		logic.ReturnErrorResponse(w, r, logic.FormatError(errors.New(logic.Forbidden_Msg), logic.Forbidden))
		return
	}
		if errors.Is(err, gorm.ErrRecordNotFound) {
			logic.ReturnErrorResponse(w, r, logic.FormatError(errors.New("host not found"), logic.BadReq))
		} else {
			logic.ReturnErrorResponse(w, r, logic.FormatError(errors.New("failed to fetch host"), logic.Internal))
		}
		sendDeletedNodeUpdate, sendPeerUpdate = logic.UpdateHostNode(r.Context(), currentHost, &hostUpdate.Node)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	hostID, err := uuid.Parse(newHostData.ID)
		logic.ReturnErrorResponse(w, r, logic.FormatError(err, "internal"))
		sendDeletedNodeUpdate, sendPeerUpdate = logic.UpdateHostNode(r.Context(), &hostUpdate.Host, &hostUpdate.Node)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `36dc53c7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T15:12:34.258Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796656354258",
    "title": "Empirical Invariant Guard in hosts.go",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gravitl/netmaker",
    "source_uri": "https://github.com/gravitl/netmaker",
    "source_version": "HEAD",
    "content_hash": "e9743e73fdfbce616bdcc4e104bb64a5147def50bc192b06a8827411af68d957"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-07T15:12:34.258Z"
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
  "auth_token": "6cad5ff98f72fb11d56710f4ef55baa113e9a0ebca4ba9e042634a95a15a0f03"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
