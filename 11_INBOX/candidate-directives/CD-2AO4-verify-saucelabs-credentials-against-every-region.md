# Candidate Directive: [CD-2AO4] Verify SauceLabs credentials against every region

<!-- PROVENANCE_START
{
  "source_repository": "trufflesecurity/trufflehog",
  "source_url": "https://github.com/trufflesecurity/trufflehog",
  "source_version": "9a53ef55",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-14T22:17:24.868Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-trufflesecurity-trufflehog",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) (Revision: `9a53ef55`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-14T22:17:24.868Z`  
> **Learning ID**: `learn-github-trufflesecurity-trufflehog`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/detectors/saucelabs/saucelabs.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trufflesecurity/trufflehog. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9a53ef55`: Verify SauceLabs credentials against every region. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/detectors/saucelabs/saucelabs.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"slices"
	baseUrlPat  = regexp.MustCompile(`\b(api\.[a-z]+-[a-z]+-[0-9]+\.saucelabs\.com)\b`)

	// regionBaseURLs are the API hosts of every customer-facing region. A credential only exists in the region its
	// account lives in, so when the data doesn't name a host we try each of them.
	regionBaseURLs = []string{
		"api.us-west-1.saucelabs.com",
		"api.eu-central-1.saucelabs.com",
		"api.us-east-4.saucelabs.com",
		"api.asia-south-2.saucelabs.com",
	}
	// try known regions named in the data first, then the rest. Credentials are only ever sent to known regions, so
	// planted text can't direct them to another saucelabs.com host.
	var baseURLs []string
		if !slices.Contains(regionBaseURLs, match[1]) {
			continue
		}
		if _, ok := uniqueBaseURLMatches[match[1]]; !ok {
			uniqueBaseURLMatches[match[1]] = struct{}{}
			baseURLs = append(baseURLs, match[1])
		}
	for _, baseURL := range regionBaseURLs {
		if _, ok := uniqueBaseURLMatches[baseURL]; !ok {
			baseURLs = append(baseURLs, baseURL)
		}
			s1 := detectors.Result{
				DetectorType: detector_typepb.DetectorType_SauceLabs,
				Raw:          []byte(userName),
				SecretParts: map[string]string{
					"username": userName,
					"ke
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	baseUrlPat  = regexp.MustCompile(`\b(api\.(?:us|eu)-(?:west|east|central)-[0-9]\.saucelabs\.com)\b`)

	fixedBaseURL = "api.us-west-1.saucelabs.com"
		uniqueBaseURLMatches[match[1]] = struct{}{}

	// if no domain is found, add a fixed domain to try against
	if len(uniqueBaseURLMatches) == 0 {
		uniqueBaseURLMatches[fixedBaseURL] = struct{}{}
			for baseURL := range uniqueBaseURLMatches {
				s1 := detectors.Result{
					DetectorType: detector_typepb.DetectorType_SauceLabs,
					Raw:          []byte(userName),
					SecretParts: map[string]string{
						"username": userName,
						"key":      key,
					},
					RawV2: []byte(userName + key),
					ExtraData: map[string]string{
						// add base url in extradata to know which base url was used for verification
						"Base URL": baseURL,
					},
				}
				if verify {
					isVerified, verificationErr := verifySauceLabKey(ctx, s.getClient(), userName, key, baseURL)
					s1.Verified = isVerified
					s1.SetVerificationError(verificationErr, key)
				}
				results = append(results, s1)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9a53ef55` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T22:17:24.866Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797286644866",
    "title": "Verify SauceLabs credentials against every region",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "trufflesecurity/trufflehog",
    "source_uri": "https://github.com/trufflesecurity/trufflehog",
    "source_version": "HEAD",
    "content_hash": "213e0eeba1a2eb2b575fcfcc5aa22653d20d459117e04eea2ad3814f66f26191"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T22:17:24.866Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "23f51da012ba8559aca3ebb836b2ab65c2ccd9d9ba507dad6c7057f9fa32a89c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
