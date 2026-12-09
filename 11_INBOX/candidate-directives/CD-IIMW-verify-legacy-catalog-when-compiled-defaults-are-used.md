# Candidate Directive: [CD-IIMW] verify legacy catalog when compiled defaults are used

<!-- PROVENANCE_START
{
  "source_repository": "goodrain/rainbond",
  "source_url": "https://github.com/goodrain/rainbond",
  "source_version": "0c37a4fb",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T01:07:58.040Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-goodrain-rainbond",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goodrain/rainbond](https://github.com/goodrain/rainbond) (Revision: `0c37a4fb`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T01:07:58.040Z`  
> **Learning ID**: `learn-github-goodrain-rainbond`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `builder/build/cnb/automatic_default_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in goodrain/rainbond. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c2652402`: cnb): verify legacy catalog when compiled defaults are used. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `builder/build/cnb/automatic_default_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:

// A legacy release trusts only its compiled default images; an operator override
// of either image leaves the catalog unknown so automatic defaults stay blocked.
func TestLegacyReleaseVerifiesOnlyCompiledDefaultImages(t *testing.T) {
	if constants.CNBReleaseVersion != cnbruntime.LegacyRelease {
		t.Skip("generated release pins images by digest")
	}
	t.Setenv("CNB_BUILDER_IMAGE", "")
	t.Setenv("CNB_RUN_IMAGE", "")
	for key, value := range RuntimeCapabilities().Languages {
		if value.State != "verified" || value.Identity == "" {
			t.Fatalf("legacy %s with compiled defaults must be verified: %+v", key, value)
		}
	}
	for _, env := range []string{"CNB_BUILDER_IMAGE", "CNB_RUN_IMAGE"} {
		t.Run(env, func(t *testing.T) {
			t.Setenv(env, "custom.example/changed:mutable")
			for key, value := range RuntimeCapabilities().Languages {
				if value.State != "unknown" || value.Identity != "" {
					t.Fatalf("legacy %s with %s override must stay unknown: %+v", key, env, value)
				}
			}
		})
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if constants.CNBReleaseManifestSHA256 == "" || constants.CNBReleaseLockSHA256 == "" {
		for key, value := range capabilities.Languages {
			if value.State != "unknown" || value.Identity != "" {
				t.Fatalf("legacy %s was attested: %+v", key, value)
			}
		}
		return
	}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c2652402` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T01:07:58.038Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796778478038",
    "title": "verify legacy catalog when compiled defaults are used",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "goodrain/rainbond",
    "source_uri": "https://github.com/goodrain/rainbond",
    "source_version": "HEAD",
    "content_hash": "3c7e2a8f133a1062f66360413a0667aec41757f714fdfdce194a9dd7eb899d59"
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
        "Harvested/verified timestamp recorded: 2026-12-09T01:07:58.038Z"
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
  "auth_token": "9933eb88efdb1b3c2379838c25585c54343ef6cac747bb97f6b8fd014d28e7fe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
