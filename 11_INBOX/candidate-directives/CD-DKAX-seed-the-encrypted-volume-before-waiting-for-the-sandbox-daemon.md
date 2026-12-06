# Candidate Directive: [CD-DKAX] seed the encrypted volume before waiting for the sandbox daemon

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "4f6dd8a7",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T03:05:04.521Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `4f6dd8a7`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T03:05:04.521Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `infra/runners-controller/controllers/sandbox_encryption.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tuist/tuist. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c2e36471`: infra): seed the encrypted volume before waiting for the sandbox daemon. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Elixir data structures, boundary deserialization, API parsing, or resource lifecycles matching `infra/runners-controller/controllers/sandbox_encryption.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```elixir
// Verified production-grade fix pattern:
//	           creates the volume and mounts it. Once it has, the template
//	           installer Pods started before are deleted so a new one seeds
//	           the volume: the daemon exits without a template, so it is
//	           Ready only after that.
//	verifying  the node must reconnect with a ready template.
//	           moves until a person resumes it: remove the phase annotation
//	           on a node that is not labeled yet, or set a labeled one back
//	           to encrypting (since now) and delete its sandboxd Pod.
	// dataKeyContainer is sandboxd's init container that mounts the volume.
	dataKeyContainer = "data-key"

		if daemon != nil && !daemon.CreationTimestamp.Time.Before(since) {
			// The daemon exits without a template, and the installer seeded
			// the plaintext directory the volume now covers. So once the
			// volume is mounted, restart the installers that started before
			// it; the new one seeds the volume. Not earlier: the installer
			// also starts on a plaintext directory that is not yet empty.
			if mounted, ok := volumeMountedAt(daemon); ok {
				templates, err := r.templatePods(ctx, node.Name)
				if err != nil {
					return err
				}
				for
```

**NEGATIVE CONSTRAINT**:
```elixir
// Induced defect failure mode:
//	           creates the volume and mounts it; the new Pod is Ready only
//	           once that succeeded.
//	verifying  the template installer Pod is deleted so it seeds the
//	           encrypted volume; the node must reconnect with a ready
//	           template.
//	           moves until a person removes the phase annotation.
		templates, err := r.templatePods(ctx, node.Name)
		if err != nil {
			return err
		}
		if err := r.setPhase(ctx, node, phaseVerifying, "", nil, nil, false); err != nil {
			return err
		}
		for _, pod := range templates {
			if err := client.IgnoreNotFound(r.Client.Delete(ctx, pod, client.Preconditions{UID: &pod.UID})); err != nil {
				return err
			}
		}
		return nil
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c2e36471` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T03:05:04.519Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796526304519",
    "title": "seed the encrypted volume before waiting for the sandbox daemon",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "2c2a5f1dc345de8c0329c3c9ae0e60956aa6f491631587095b2c22e5ddbdab1c"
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
        "Harvested/verified timestamp recorded: 2026-12-06T03:05:04.519Z"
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
  "auth_token": "f62af74374432041fc83fa529cc766cec64c1d3a7d5ae9e0ad4c2c840f18a44e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
