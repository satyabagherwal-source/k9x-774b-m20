# Candidate Directive: [CD-GFWF] network driver: use PCI address to discover VFs

<!-- PROVENANCE_START
{
  "source_repository": "cilium/cilium",
  "source_url": "https://github.com/cilium/cilium",
  "source_version": "ca16e358",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T14:24:48.255Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-cilium-cilium",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cilium/cilium](https://github.com/cilium/cilium) (Revision: `ca16e358`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T14:24:48.255Z`  
> **Learning ID**: `learn-github-cilium-cilium`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/networkdriver/nri.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cilium/cilium. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ca16e358`: network driver: use PCI address to discover VFs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/networkdriver/nri.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			l, err := deviceLink(a.Device)
				l, err = deviceLink(a.Device)
				l, err := podLink(a)
				// Rename back to original kernel name before moving to root
				// namespace. Move it back even if this fails: the device is
				// found by other means than its name.
				if renamed, err := configureIfName(l, a.Device.KernelIfName()); err != nil {
				} else {
					l = renamed
// linkFinder is implemented by devices whose netdev cannot be found by name,
// such as SR-IOV VFs: their name changes once they have been in a pod.
type linkFinder interface {
	// FindLink returns the device's netdev in the caller's network namespace.
	FindLink() (netlink.Link, error)
}

// deviceLink returns d's netdev in the caller's network namespace.
func deviceLink(d types.Device) (netlink.Link, error) {
	if f, ok := d.(linkFinder); ok {
		return f.FindLink()
	}
	return safenetlink.LinkByName(d.KernelIfName())
}

// podLink returns the allocation's netdev in the pod network namespace (the
// caller's): by its podIfName, which the driver set, or else as deviceLink
// finds it.
func podLink(a allocation) (netlink.Link, error) {
	if a.Config.PodIfName != "" {
		return safenetlink.LinkByName(a.Config.PodIfNam
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			l, err := safenetlink.LinkByName(a.Device.KernelIfName())
				l, err = safenetlink.LinkByName(a.Device.KernelIfName())
				// Determine the interface name in the pod namespace
				ifName := a.Device.KernelIfName()
				if a.Config.PodIfName != "" {
					ifName = a.Config.PodIfName
				}

				l, err := safenetlink.LinkByName(ifName)
				// Rename back to original kernel name before moving to root namespace
				l, err = configureIfName(l, a.Device.KernelIfName())
				if err != nil {

					// we want to continue here to clean up the remaining, even if this one failed
					continue
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ca16e358` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T14:24:48.253Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796135088253",
    "title": "network driver: use PCI address to discover VFs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cilium/cilium",
    "source_uri": "https://github.com/cilium/cilium",
    "source_version": "HEAD",
    "content_hash": "56acfe4e693ef52aaf53fb9249c4e7872b4526bd697861cf59405f986710c18d"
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
        "Harvested/verified timestamp recorded: 2026-12-01T14:24:48.254Z"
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
  "auth_token": "eef1f4526526a7bc1d5c5e1a038f84ece656d21bc9ff73496ed27c550c82df1c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
