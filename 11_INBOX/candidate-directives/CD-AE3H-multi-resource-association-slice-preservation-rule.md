# Candidate Directive: [CD-AE3H] Multi-Resource Association Slice Preservation Rule

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity-trivy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T10:02:16.712Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aquasecurity-trivy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity-trivy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T10:02:16.712Z`  
> **Learning ID**: `LEARN-EVO-aquasecurity-trivy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an entity in an object model can be referenced by or associated with multiple external resources (such as multiple firewall rules referencing the same virtual private cloud network), the entity MUST maintain a collection (`[]T`) representing all associated elements. A single pointer (`*T`) MUST NOT be overwritten by successive registrations; if backward compatibility demands a single pointer, it MUST be preserved as a deprecated alias pointing to a deterministic member while the canonical slice accumulates all elements.

**WHY**:
Overwriting an entity field (`network.Firewall = &firewall`) during graph traversal causes the last processed block to silently evict previously parsed definitions. Security scanners evaluating rules against the container entity (`network`) will then analyze only the final definition, completely dropping misconfigurations, open ports, and invalid policies present on earlier attached definitions.

**WHEN TO APPLY**:
Apply across relational schema mapping, AST normalization, and resource graph construction where 1-to-many relationships exist between declarative infrastructure declarations.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Definition in provider schema
type Network struct {
	Metadata  types.Metadata
	// Firewall holds only one firewall of the network.
	// Deprecated: Use Firewalls instead.
	Firewall  *Firewall
	Firewalls []Firewall
}

// Ingestion adapter logic (pkg/iac/adapters/terraform/google/compute/networks.go)
if network, ok := networkMap[nwblock.ID()]; ok {
	// Maintain backward-compatibility for legacy single-pointer readers
	network.Firewall = &firewall
	// Invariant: Always append to the cumulative slice to prevent data eviction
	network.Firewalls = append(network.Firewalls, firewall)
	networkMap[nwblock.ID()] = network
	continue
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Evicting previous associations on subsequent encounters
if network, ok := networkMap[nwblock.ID()]; ok {
	network.Firewall = &firewall // Silent destruction of previous firewall configurations!
	networkMap[nwblock.ID()] = network
	continue
}
```

**VERIFICATION METHOD**:
Enforce slice length validation when multiple child blocks reference the same parent ID:
```go
func Test_MultipleFirewallPreservation(t *testing.T) {
	tf := `
		resource "google_compute_network" "net" {}
		resource "google_compute_firewall" "one" { network = google_compute_network.net.name }
		resource "google_compute_firewall" "two" { network = google_compute_network.net.name }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:02:16.925Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711336925",
    "title": "Multi-Resource Association Slice Preservation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity-trivy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "92d8cf7fe62d6fed40611ee8930447c50f4b352c85c43ec48f119a2559f47cc9"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:02:16.925Z"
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
  "auth_token": "b6dbd140caafb7c0f4c1adbebafec15776b84b7bcee177bcd820377e3182403d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
