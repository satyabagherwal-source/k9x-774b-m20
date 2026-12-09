# Candidate Directive: [CD-U9OI] Protocol Serialization Parity Between Standalone and Distributed Execution Modes

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "131ecc42",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:17:00.546Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `131ecc42`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:17:00.546Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Partial conversion silently discarding metadata fields
func ConvertPolicyMetadataToRPC_Buggy(in types.PolicyMetadata) *common.PolicyMetadata {
	return &common.PolicyMetadata{
		Id:          in.ID,
		Title:       in.Title,
		Description: in.Description,
		// OMITTING ALIASES: Causes ignore rules matching DS004/AVD-DS-0002 to fail on server!
	}
}
```

**VERIFICATION METHOD**:
Automated reflection test enforcing identical field definitions between domain model and protobuf representations:
```go
func TestSerializationParity_PolicyMetadata(t *testing.T) {
	orig := types.PolicyMetadata{
		ID:      "AVD-AWS-0001",
		Aliases: []string{"AWS001", "s3-bucket-public-read"},
	}
	protoMsg := ConvertPolicyMetadataToRPC(orig)
	roundTrip := ConvertPolicyMetadataFromRPC(protoMsg)
	assert.Equal(t, orig.Aliases, roundTrip.Aliases, "Field 'Aliases' lost across RPC serialization")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:00.546Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804220546",
    "title": "Protocol Serialization Parity Between Standalone and Distributed Execution Modes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "c8c9685e1c6c35f4455ced3e84931f44fe6d9c665b401138f72e9ada8467839a"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:00.546Z"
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
  "auth_token": "9efe6bf00cb06d740c2206d87a5ceba56883b0746c1f1da184781925df7df925"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
