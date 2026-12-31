# Candidate Directive: [CD-8IJU] Disjunctive Multi-Attribute Identity Fallback Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aquasecurity/trivy",
  "source_url": "https://github.com/aquasecurity/trivy",
  "source_version": "acbef9ad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T10:00:49.386Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aquasecurity-trivy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aquasecurity/trivy](https://github.com/aquasecurity/trivy) (Revision: `acbef9ad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T10:00:49.386Z`  
> **Learning ID**: `learn-github-aquasecurity-trivy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an Infrastructure as Code (IaC) resource permits multiple alternative targeting mechanisms (e.g., CIDR ranges, tags, service account principals), a fallback default (such as open-world access `"0.0.0.0/0"`) MUST NOT be injected if *any* valid target discriminator attribute is populated. Default injection MUST be gated on the conjunction of absence across ALL alternative discriminator fields (`len(ranges) == 0 && !hasTags && !hasServiceAccounts`).

**WHY**:
Injecting a broad wildcard default (`0.0.0.0/0`) when an engineer has specified fine-grained alternative discriminators (e.g., `source_tags = ["bastion"]`) falsely models the resource as completely exposed to the public Internet. This causes critical-severity false-positive alerts, obscures genuine security risks, degrades trust in automated gate checks, and pollutes downstream Rego policy evaluations.

**WHEN TO APPLY**:
Apply in any static analysis adapter, parser, or normalizer converting declarative configurations (Terraform, CloudFormation, Kubernetes CRDs) to an internal abstract semantic graph.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// pkg/iac/adapters/terraform/google/compute/networks.go
func adaptFirewallRule(firewall *compute.Firewall, firewallBlock, ruleBlock *terraform.Block) {
	var sources []iacTypes.StringValue

	// 1. Collect direct IP ranges
	if sourceAttr := firewallBlock.GetAttribute("source_ranges"); sourceAttr.IsNotNil() {
		sources = append(sources, sourceAttr.AsStringValues()...)
	}

	// 2. Compute non-empty status of mutually alternative targeting attributes
	hasSourceTags := len(firewallBlock.GetAttribute("source_tags").AsStringValueSliceOrEmpty()) > 0
	hasSourceServiceAccounts := len(firewallBlock.GetAttribute("source_service_accounts").AsStringValueSliceOrEmpty()) > 0

	// 3. Fallback to open CIDR ONLY if NO targeting attribute exists
	if len(sources) == 0 && !hasSourceTags && !hasSourceServiceAccounts {
		sources = append(sources, iacTypes.StringDefault("0.0.0.0/0", firewallBlock.GetMetadata()))
	}

	// 4. Invariant: firewall rule maintains source ranges alongside alternative tags
	firewall.IngressRules = append(firewall.IngressRules, compute.IngressRule{
		SourceRanges: sources,
	})
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Premature, local fallback ignoring sibling fields
func adaptFirewallRule(firewall *compute.Firewall, firewallBlock *terraform.Block) {
	var sources []iacTypes.StringValue
	if sourceAttr := firewallBlock.GetAttribute("source_ranges"); sourceAttr.IsNotNil() {
		sources = append(sources, sourceAttr.AsStringValues()...)
	}
	
	// DANGER: If user configured source_tags or source_service_accounts,
	// this injects 0.0.0.0/0, generating an invalid high-severity finding!
	if len(sources) == 0 {
		sources = append(sources, iacTypes.StringDefault("0.0.0.0/0", firewallBlock.GetMetadata()))
	}
}
```

**VERIFICATION METHOD**:
Implement a tabular unit test suite verifying that every permutation of targeting fields prevents the default:
```go
func Test_FirewallSourceDefaulting(t *testing.T) {
	cases := []struct {
		name             string
		terraform        string
		expectedContains []string
	}{
		{
			name: "only source_tags sets no 0.0.0.0/0 default",
			terraform: `resource "google_compute_firewall" "t" {
				network = "default"
				source_tags = ["bastion"]
			}`,
			expectedContains: nil,
		},
		{
			name: "no source attrs defaults to 0.0.0.0/0",
			terraform: `resource "google_compute_firewall" "t" {
				network = "default"
			}`,
			expectedContains: []string{"0.0.0.0/0"},
		},
	}
	// Assert adapted IR matches expectedContains exactly
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:00:49.384Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711249384",
    "title": "Disjunctive Multi-Attribute Identity Fallback Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity/trivy",
    "source_uri": "https://github.com/aquasecurity/trivy",
    "source_version": "HEAD",
    "content_hash": "2b8fbb466a3f28f03b5e3df5b20977c53fdc84e8918981b7676ddf17a7833e44"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:00:49.384Z"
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
  "auth_token": "84f2b113bdb1be6ccbf3c6451365969670dccd33994b0742eb30dea42932ff2f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
