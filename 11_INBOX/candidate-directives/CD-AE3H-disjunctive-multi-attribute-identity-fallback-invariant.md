# Candidate Directive: [CD-AE3H] Disjunctive Multi-Attribute Identity Fallback Invariant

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:02:16.923Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711336923",
    "title": "Disjunctive Multi-Attribute Identity Fallback Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aquasecurity-trivy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8c986200e59110b20819f0244df79e1fa6826d01909dc8fd6ea1c97983e7c8c2"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:02:16.924Z"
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
  "auth_token": "a665ba44123d8f8fbc4ce6b4916af5077949ce5e853d41d35c8712bf59330125"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
