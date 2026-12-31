# Candidate Directive: [CD-8IJV] Multi-Resource Association Slice Preservation Rule

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "acbef9ad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T10:00:49.387Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `acbef9ad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T10:00:49.387Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
	`
	networks := adaptNetworksFromTerraform(t, tf)
	require.Len(t, networks, 1)
	assert.Len(t, networks[0].Firewalls, 2, "Both firewalls must be captured in the Firewalls slice")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:00:49.386Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711249386",
    "title": "Multi-Resource Association Slice Preservation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "7790a46166ceb76dbce53b57a15476c8f2b74d8d9d04d52c15bea3e59b9b0970"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:00:49.386Z"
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
  "auth_token": "6bdb18b81c119cf6d79b0b4079ccd2fd10877374ab56032ef1ff57b447448eec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
