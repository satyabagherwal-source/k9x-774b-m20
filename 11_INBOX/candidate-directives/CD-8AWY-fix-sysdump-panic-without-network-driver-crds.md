# Candidate Directive: [CD-8AWY] Fix sysdump panic without network driver CRDs

<!-- PROVENANCE_START
{
  "source_repository": "cilium/cilium",
  "source_url": "https://github.com/cilium/cilium",
  "source_version": "71321daa",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T12:45:30.562Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-cilium-cilium",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cilium/cilium](https://github.com/cilium/cilium) (Revision: `71321daa`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T12:45:30.562Z`  
> **Learning ID**: `learn-github-cilium-cilium`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cilium-cli/sysdump/sysdump.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cilium/cilium. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `122fcc03`: cilium-cli: Fix sysdump panic without network driver CRDs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cilium-cli/sysdump/sysdump.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			for _, r := range []struct {
				gvr  schema.GroupVersionResource
				name string
			}{
				{schema.GroupVersionResource{Group: "cilium.io", Version: "v2alpha1", Resource: "ciliumnetworkdrivernodeconfigs"}, "nodeconfigs"},
				{schema.GroupVersionResource{Group: "cilium.io", Version: "v2alpha1", Resource: "ciliumnetworkdriverclusterconfigs"}, "clusterconfigs"},
				{schema.GroupVersionResource{Group: "resource.k8s.io", Version: "v1", Resource: "resourceslices"}, "resourceslices"},
				{schema.GroupVersionResource{Group: "resource.k8s.io", Version: "v1", Resource: "deviceclasses"}, "deviceclasses"},
				{schema.GroupVersionResource{Group: "resource.k8s.io", Version: "v1", Resource: "resourceclaims"}, "resourceclaims"},
				{schema.GroupVersionResource{Group: "resource.k8s.io", Version: "v1", Resource: "resourceclaimtemplates"}, "resourceclaimTemplates"},
			} {
				list, err := c.Client.ListUnstructured(ctx, r.gvr, nil, metav1.ListOptions{})
				if k8sErrors.IsNotFound(err) {
					continue
				}
				if err != nil {
					return err
				}
				if err := c.WriteYAML(fmt.Sprintf(ciliumNetworkDriverFileName, r.name), list); err != nil {
					return err
				}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			nodeCfgs, err := c.Client.ListUnstructured(ctx, schema.GroupVersionResource{
				Group:    "cilium.io",
				Resource: "ciliumnetworkdrivernodeconfigs",
				Version:  "v2alpha1",
			}, nil, metav1.ListOptions{})
			if err != nil && !k8sErrors.IsNotFound(err) {
				return err
			}

			if err := c.WriteYAML(fmt.Sprintf(ciliumNetworkDriverFileName, "nodeconfigs"), nodeCfgs); err != nil {
				return err
			}

			clusterCfgs, err := c.Client.ListUnstructured(ctx, schema.GroupVersionResource{
				Group:    "cilium.io",
				Resource: "ciliumnetworkdriverclusterconfigs",
				Version:  "v2alpha1",
			}, nil, metav1.ListOptions{})
			if err != nil && !k8sErrors.IsNotFound(err) {
				return err
			}

			if err := c.WriteYAML(fmt.Sprintf(ciliumNetworkDriverFileName, "clusterconfigs"), clusterCfgs); err != nil {
				return err
			}

			resourceSlices, err := c.Client.ListUnstructured(ctx, schema.GroupVersionResource{
				Group:    "resource.k8s.io",
				Resource: "resourceslices",
				Version:  "v1",
			}, nil, metav1.ListOptions{})
			if err != nil && !k8sErrors.IsNotFound(err) {
				return err
			}

			if err := c.WriteYAML(fmt.Sprintf(ciliumNetworkDriverFileName, "resourceslices"), resourc
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `122fcc03` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T12:45:30.560Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796388330560",
    "title": "Fix sysdump panic without network driver CRDs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cilium/cilium",
    "source_uri": "https://github.com/cilium/cilium",
    "source_version": "HEAD",
    "content_hash": "f55a34cad671a4d2b67af3c39503d0563c4f2940283c668f2d16490072d76f42"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-04T12:45:30.560Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b6a59a7d8f5f21b4953b648338ee60c5083ef75a6f59204f35670b3b28016bfe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
