# Candidate Directive: [CD-CWG0] Protobuf Wire-Contract Parity for Domain Identifiers

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity-trivy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:32:31.856Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aquasecurity-trivy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity-trivy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:32:31.856Z`  
> **Learning ID**: `LEARN-EVO-aquasecurity-trivy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Any domain entity field used to filter, ignore, deduplicate, or correlate security findings (specifically vulnerability/misconfiguration aliases, CVE tags, and policy rules) MUST exist with identical schema semantics on the RPC protocol layer (`.proto`) and its domain model structs. When converting domain objects to protobuf messages, slice and map mappings MUST explicitly copy all alias projections. Upgrades across client/server models MUST account for historical content-addressed scan caches.

**WHY**:
When client/server boundaries exist, any field omitted from the wire schema (e.g., omitting `repeated string aliases` from `PolicyMetadata` in `service.proto`) causes silent degradation. The client computes findings and uploads the serialized blob; the server reconstructs the finding object with an empty alias list. If an operator configures an ignore file using an alias ID (`AVD-DS-0002` or `DS004`), the server's rule evaluation engine compares against an empty slice and silently skips the suppression, causing scans to fail or misreport.

**WHEN TO APPLY**:
Applies to any distributed client/server architecture where policy evaluation or finding suppression is executed downstream of an RPC serialization boundary.

**VERIFIED IMPLEMENTATION PATTERN**:
```protobuf
// rpc/common/service.proto
message PolicyMetadata {
  string id = 1;
  string title = 2;
  string description = 3;
  string severity = 4;
  repeated string aliases = 5; // Guaranteed wire field parity
}
```
```go
// pkg/rpc/convert.go
func ConvertToRPC(meta types.PolicyMetadata) *rpcCommon.PolicyMetadata {
	return &rpcCommon.PolicyMetadata{
		Id:          meta.ID,
		Title:       meta.Title,
		Description: meta.Description,
		Severity:    meta.Severity,
		Aliases:     slices.Clone(meta.Aliases), // Explicit copy across boundary
	}
}

func ConvertFromRPC(pb *rpcCommon.PolicyMetadata) types.PolicyMetadata {
	if pb == nil {
		return types.PolicyMetadata{}
	}
	return types.PolicyMetadata{
		ID:          pb.Id,
		Title:       pb.Title,
		Description: pb.Description,
		Severity:    pb.Severity,
		Aliases:     slices.Clone(pb.Aliases),
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// SILENT LOSS ANTI-PATTERN: Forgetting to propagate slice aliases in domain conversion

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:32:32.063Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582752063",
    "title": "Protobuf Wire-Contract Parity for Domain Identifiers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity-trivy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7bb2d0f718a66c65807d85174e033986e0301242c85f55cb0c3549b0ace5e9ce"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:32:32.063Z"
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
  "auth_token": "b48fb674f7ed71e892b740affe7923ff2a115b51500304ec7e16f644e0793eb7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
