# Candidate Directive: [CD-VRFZ] Protocol Serialization Parity Between Standalone and Distributed Execution Modes

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity-trivy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:18:10.072Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aquasecurity-trivy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity-trivy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:18:10.072Z`  
> **Learning ID**: `LEARN-EVO-aquasecurity-trivy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Every field present in a core domain entity (`Metadata`, `PolicyMetadata`, `Finding`, `Package`) MUST have an explicit 1:1 mapping in the RPC/Serialization DTO layer (e.g., Protocol Buffers, JSON API). If an internal engine feature utilizes an attribute (e.g., `Aliases`, `Locations`, `Dev`), that attribute MUST NOT be omitted from client-server protobuf definitions.

**WHY**:
Omitting fields from intermediate serialization schemas creates "silent drift defects" where security scans yield divergent findings between standalone CLI mode and client/server mode. When finding suppressions or ignore rules depend on policy aliases, missing fields cause suppressions to fail silently in distributed environments.

**WHEN TO APPLY**:
Client-server architectures, CLI tools operating in distributed remote-daemon mode, RPC/gRPC boundaries, and microservices caching intermediate scan payloads.

**VERIFIED IMPLEMENTATION PATTERN**:
```protobuf
// rpc/common/service.proto
message PolicyMetadata {
  string id = 1;
  string title = 2;
  string description = 3;
  string severity = 4;
  repeated string aliases = 5; // INVARIANT: Required for cross-mode parity
  map<string, string> references = 6;
}
```
```go
// pkg/rpc/convert.go
func ConvertPolicyMetadataToRPC(in types.PolicyMetadata) *common.PolicyMetadata {
	return &common.PolicyMetadata{
		Id:          in.ID,
		Title:       in.Title,
		Description: in.Description,
		Severity:    in.Severity,
		Aliases:     slices.Clone(in.Aliases), // Fully preserved across wire
		References:  maps.Clone(in.References),
	}
}

func ConvertPolicyMetadataFromRPC(in *common.PolicyMetadata) types.PolicyMetadata {
	if in == nil {
		return types.PolicyMetadata{}
	}
	return types.PolicyMetadata{
		ID:          in.Id,
		Title:       in.Title,
		Description: in.Description,
		Severity:    in.Severity,
		Aliases:     slices.Clone(in.Aliases),
		References:  maps.Clone(in.References),
	}
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:18:10.222Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804290222",
    "title": "Protocol Serialization Parity Between Standalone and Distributed Execution Modes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity-trivy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b313d3237937f50747680a672f31a6071521e58ac43afcd38f088a6b68b6d5ff"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:18:10.222Z"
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
  "auth_token": "0dc943c91035dd47319a15309d36a5163bbe6aa02f9642f8430b47eddc06f921"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
