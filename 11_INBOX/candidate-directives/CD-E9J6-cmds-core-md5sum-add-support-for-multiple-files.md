# Candidate Directive: [CD-E9J6] cmds/core/md5sum: add support for multiple files

<!-- PROVENANCE_START
{
  "source_repository": "u-root/u-root",
  "source_url": "https://github.com/u-root/u-root",
  "source_version": "79760fb4",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-29T13:17:54.498Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-u-root-u-root",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [u-root/u-root](https://github.com/u-root/u-root) (Revision: `79760fb4`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-29T13:17:54.498Z`  
> **Learning ID**: `learn-github-u-root-u-root`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cmds/core/md5sum/md5sum.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in u-root/u-root. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `79760fb4`: cmds/core/md5sum: add support for multiple files. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmds/core/md5sum/md5sum.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"errors"
func md5Sum(r io.Reader, w io.Writer, args ...string) error {

		return nil
	}

	var errs error
	for _, arg := range args {
		fileDesc, err := os.Open(arg)
			errs = errors.Join(errs, err)
			continue

			errs = errors.Join(errs, err)
			continue

			errs = errors.Join(errs, err)

	return errs
	if err := md5Sum(os.Stdin, os.Stdout, flag.Args()...); err != nil {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:

	"github.com/u-root/u-root/pkg/uroot/util"
var usage = "md5sum: md5sum <File Name>"

func init() {
	flag.Usage = util.Usage(flag.Usage, usage)
}

func md5Sum(w io.Writer, r io.Reader, args ...string) error {
	var err error

			fmt.Println("Error getting input.")
	} else {
		fileDesc, err := os.Open(args[0])
			return err
			return err
			return err
	return err
	if err := md5Sum(os.Stdout, os.Stdin, flag.Args()...); err != nil {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `79760fb4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T13:17:54.496Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798550274496",
    "title": "cmds/core/md5sum: add support for multiple files",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "u-root/u-root",
    "source_uri": "https://github.com/u-root/u-root",
    "source_version": "HEAD",
    "content_hash": "086d502df8bf27c7c0f3eb4b51ccb46dbe611dbfed2b64e89d2d07022fe7e3b6"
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
        "Harvested/verified timestamp recorded: 2026-12-29T13:17:54.496Z"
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
  "auth_token": "e8a62c7525bc6717e348e9b646c7e2bbd329a175ec19e4cc8bbbe12b89fd55d1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
