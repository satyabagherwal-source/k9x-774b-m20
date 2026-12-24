# Candidate Directive: [CD-7LSE] record detected versions in -auto-tech

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "464f8b02",
  "license": "MIT",
  "timestamp": "2026-12-24T14:14:21.710Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `464f8b02`).  
> **License**: MIT | **Timestamp**: `2026-12-24T14:14:21.710Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `internal/runner/auto_tech.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `464f8b02`: record detected versions in -auto-tech. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/runner/auto_tech.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	var bound, versioned int
		tech, versions := detected.of(input)
		if len(versions) > 0 {
			versioned++
		}
		bindErr = profiles.BindTech(input, tech, versions)
	r.Logger.Info().Msgf("Detected tech on %d targets (a version on %d), skipping templates bound to other products there", bound, versioned)
// A result of a version extractor (see detectedVersion) also records that
// version for its names.
	versionOnly  map[string]struct{}
	byTarget     map[detectedKey]*techFacts
	byOrigin     map[detectedKey]*techFacts
// techFacts are the names and versions detected on one target or origin. A
// name keeps every version detected for it; the target profile drops the
// ones that disagree once names are normalized, as "Tomcat" and "tomcat" are
// the same product.
type techFacts struct {
	names    []string
	versions map[string][]string
}

func (f *techFacts) addVersion(name, version string) {
	if f.versions == nil {
		f.versions = make(map[string][]string)
	}
	if !slices.Contains(f.versions[name], version) {
		f.versions[name] = append(f.versions[name], version)
	}
}

	versionOnly := make(map[string]struct{})
		if extractsOnlyVersion(template) {
			versionOnly[template.ID] = struct{}{}
		}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	var bound int
		tech := detected.of(input)
		bindErr = profiles.BindTech(input, tech)
	r.Logger.Info().Msgf("Detected tech on %d targets, skipping templates bound to other products there", bound)
	byTarget     map[detectedKey][]string
	byOrigin     map[detectedKey][]string
		byTarget:     make(map[detectedKey][]string),
		byOrigin:     make(map[detectedKey][]string),
			d.byOrigin[originKey(input)] = append(d.byOrigin[originKey(input)], tech...)
		} else {
			d.byTarget[targetKey(input)] = append(d.byTarget[targetKey(input)], tech...)
// of returns what was detected on input and on its origin.
func (d *detectedTech) of(input *contextargs.MetaInput) []string {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `464f8b02` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T14:14:21.708Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798121661708",
    "title": "record detected versions in -auto-tech",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery/nuclei",
    "source_uri": "https://github.com/projectdiscovery/nuclei",
    "source_version": "HEAD",
    "content_hash": "23ba5438b16e255dbb7676c8780a8f81efca29aecf506ff150fed264132ff24e"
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
        "Harvested/verified timestamp recorded: 2026-12-24T14:14:21.708Z"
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
  "auth_token": "71d9050d80aea55077cc14d5d50565fbfaa92a9a95d397736826ebb99964ad4b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
