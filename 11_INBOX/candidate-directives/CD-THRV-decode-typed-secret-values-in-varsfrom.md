# Candidate Directive: [CD-THRV] decode typed secret values in varsFrom

<!-- PROVENANCE_START
{
  "source_repository": "flux-iac/tofu-controller",
  "source_url": "https://github.com/flux-iac/tofu-controller",
  "source_version": "bc99ec27",
  "license": "Apache-2.0",
  "timestamp": "2027-01-02T08:00:30.523Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flux-iac-tofu-controller",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flux-iac/tofu-controller](https://github.com/flux-iac/tofu-controller) (Revision: `bc99ec27`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-02T08:00:30.523Z`  
> **Learning ID**: `learn-github-flux-iac-tofu-controller`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `runner/characterisation_vars_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in flux-iac/tofu-controller. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bc99ec27`: runner): decode typed secret values in varsFrom. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `runner/characterisation_vars_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:

	t.Run("varsFrom secret with typed outputs", func(t *testing.T) {
		g := NewWithT(t)
		tf := newTerraform("app")
		tf.Spec.VarsFrom = []infrav1.VarsReference{{Kind: "Secret", Name: "out"}}

		out, err := generateVars(t, tf, secret("out", map[string]string{
			"string":       `s`,
			"number":       `3`,
			"number__type": `"number"`,
			"bool":         `true`,
			"bool__type":   `"bool"`,
			"null":         `null`,
			"null__type":   `"dynamic"`,
			"list":         `["a","b"]`,
			"list__type":   `["list","string"]`,
			"tuple":        `[1,"a"]`,
			"tuple__type":  `["tuple",["number","string"]]`,
			"set":          `[1,2,2]`,
			"set__type":    `["set","number"]`,
			"map":          `{"k":"v"}`,
			"map__type":    `["map","string"]`,
			"object":       `{"a":1}`,
			"object__type": `["object",{"a":"number"}]`,
		}))

		g.Expect(err).NotTo(HaveOccurred())
		g.Expect(out).To(Equal(`{"bool":true,"list":["a","b"],"map":{"k":"v"},"null":null,"number":3,"object":{"a":1},"set":[1,2],"string":"s","tuple":[1,"a"]}`))
	})

	t.Run("varsFrom secret varsKeys rename preserves type", func(t *testing.T) {
		g := NewWithT(t)
		tf := newTerraform("app")
		tf.Spec.VarsFrom = []infrav1.VarsReference
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// A secret input whose type information is bad fails the call, and neither
// the error nor anything else the runner logs carries the secret value.
func TestCharacterisation_ReadInputsBadTypeDoesNotLogValue(t *testing.T) {
	for name, data := range map[string]map[string]string{
		"type does not parse":           {"pw": "hunter2", "pw__type": `not a type`},
	} {
		t.Run(name, func(t *testing.T) {
			g := NewWithT(t)
			tf := newTerraform("app")
			tf.Spec.ReadInputsFromSecrets = []infrav1.ReadInputsFromSecretSpec{{Name: "in", As: "in"}}
			h := newHarness(t, secret("in", data))
			wd := t.TempDir()
			id := h.newSession(t, tf, newStubTerraform(t).Path(), wd)

			_, err := h.Client.GenerateVarsForTF(t.Context(), &runner.GenerateVarsForTFRequest{TfInstance: id, WorkingDir: wd})

			g.Expect(err).To(HaveOccurred())
			for _, text := range []string{status.Convert(err).Message(), h.Logs.String()} {
				g.Expect(text).NotTo(ContainSubstring("hunter2"))
				g.Expect(text).NotTo(ContainSubstring("'h'"))
			}
			g.Expect(h.Logs.String()).To(ContainSubstring(`"msg"="rpc failed"`))
		})
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bc99ec27` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:00:30.521Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798876830521",
    "title": "decode typed secret values in varsFrom",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flux-iac/tofu-controller",
    "source_uri": "https://github.com/flux-iac/tofu-controller",
    "source_version": "HEAD",
    "content_hash": "9338501b556a8a7ab6e17945913265cf1202f536b8723e2c2aed71b5a1fabf34"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:00:30.521Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "17f33a91a06ea1e99a128c8c04acbb51d3ec03ef586fee6bd190984de67007e4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
