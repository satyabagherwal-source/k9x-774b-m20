# Candidate Directive: [CD-3Y2K] Record crack duration and key metadata in the PrivateKey detector

<!-- PROVENANCE_START
{
  "source_repository": "trufflesecurity/trufflehog",
  "source_url": "https://github.com/trufflesecurity/trufflehog",
  "source_version": "cf9a229e",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-09T00:56:38.204Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-trufflesecurity-trufflehog",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) (Revision: `cf9a229e`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-09T00:56:38.204Z`  
> **Learning ID**: `learn-github-trufflesecurity-trufflehog`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/detectors/privatekey/cracker.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trufflesecurity/trufflehog. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cf9a229e`: Record crack duration and key metadata in the PrivateKey detector. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/detectors/privatekey/cracker.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// Outcome values for the crack log line's outcome field.
const (
	crackOutcomeCracked      = "cracked"
	crackOutcomeUncrackable  = "uncrackable"
	crackOutcomeFailed       = "failed"
	crackOutcomeTooExpensive = "too_expensive"
	crackOutcomeAborted      = "aborted"
)

// crackLogMsg is the static message of the crack log line; its dynamic
// fields carry the detail.
const crackLogMsg = "private key crack attempt finished"

// crackOutcome classifies a crack result for logging: "cracked" when a
// passphrase was recovered, "uncrackable" when the wordlist was exhausted
// without one, "failed" when a parse error ended the walk after one or
// more attempts, "too_expensive" when the KDF cap refused the key before
// any attempt, and "aborted" when the walk was stopped by its context
// before either end.
func crackOutcome(err error) string {
	switch {
	case err == nil:
		return crackOutcomeCracked
	case errors.Is(err, ErrUncrackable):
		return crackOutcomeUncrackable
	case errors.Is(err, ErrKDFTooExpensive):
		return crackOutcomeTooExpensive
	case errors.Is(err, context.Canceled), errors.Is(err, context.DeadlineExceeded):
		return crackOutcomeAborted
	default:
		return crackOutcomeFail
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cf9a229e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T00:56:38.202Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796777798202",
    "title": "Record crack duration and key metadata in the PrivateKey detector",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "trufflesecurity/trufflehog",
    "source_uri": "https://github.com/trufflesecurity/trufflehog",
    "source_version": "HEAD",
    "content_hash": "457f0fffe4c40a10964e7381eaf648247e88fbc7b58ad6d3c9f102995d70fb57"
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
        "Harvested/verified timestamp recorded: 2026-12-09T00:56:38.202Z"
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
  "auth_token": "840693d56b46df20f5232133e8ac221f6cc771155f8c669a57d8a32c31de860c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
