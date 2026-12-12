# Candidate Directive: [CD-BR89] File-Or-Literal Ambiguity Consolidation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "opentofu-opentofu-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:49:36.769Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-opentofu-opentofu-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [opentofu-opentofu-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:49:36.769Z`  
> **Learning ID**: `LEARN-EVO-opentofu-opentofu-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an API or CLI configuration allows a credential or secret to be provided either as an inline string literal or as a path to a filesystem source, the configuration engine MUST treat empty strings and non-empty inputs deterministically, MUST reject configuration when both sources are populated with non-identical values, and MUST NOT silently permit one input to shadow another.

**WHY**:
Allowing silent precedence (e.g., file overriding literal or literal overriding file) produces latent configuration drift, non-deterministic deployments across CI/CD environments where local shell variables collide with checked-in files, and catastrophic operational security holes where an expired secret in an environment variable masks a rotated secret on disk. Enforcing strict semantic identity when both are supplied guarantees zero ambiguity.

**WHEN TO APPLY**:
Apply to all configuration parsers, authentication loaders, and cloud backend initialization routines across Go, TypeScript, Python, and Rust whenever credentials, certificates, or tokens accept dual inputs (`<param>` and `<param>_file`).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package configutil

import (
	"bytes"
	"fmt"
	"os"
)

// ConsolidateFileAndLiteral validates that a target configuration field is either sourced
// from an inline string or an external file. If both are specified, they MUST be byte-for-byte identical.
func ConsolidateFileAndLiteral(directVal, filePath, fieldName string, allowEmpty bool) (string, error) {
	var fileVal string
	if filePath != "" {
		b, err := os.ReadFile(filePath)
		if err != nil {
			return "", fmt.Errorf("failed to read %s from path %q: %w", fieldName, filePath, err)
		}
		fileVal = string(b)
	}

	hasDirect := directVal != ""
	hasFile := fileVal != ""

	if !hasDirect && !hasFile {
		if allowEmpty {
			return "", nil
		}
		return "", fmt.Errorf("configuration constraint violation: %s must be provided via literal value or file path", fieldName)
	}

	if !hasDirect {
		return fileVal, nil
	}

	if !hasFile {
		return directVal, nil
	}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:49:36.919Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797065376919",
    "title": "File-Or-Literal Ambiguity Consolidation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "opentofu-opentofu-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f286ed377f20c5d9b5c205bd3eb9afde3ad2641f87d4220895a5aaf78dcff0d3"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-12T08:49:36.920Z"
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
  "auth_token": "35afe33e0a0ba2b66c1f30a8cc89d20f4ff3af47f0759790e57c8ee269f68275"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
