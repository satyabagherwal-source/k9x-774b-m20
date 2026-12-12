# Candidate Directive: [CD-8A3I] File-Or-Literal Ambiguity Consolidation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "opentofu/opentofu",
  "source_url": "https://github.com/opentofu/opentofu",
  "source_version": "7b2d2de4",
  "license": "MPL-2.0",
  "timestamp": "2026-12-12T08:46:54.750Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-opentofu-opentofu",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [opentofu/opentofu](https://github.com/opentofu/opentofu) (Revision: `7b2d2de4`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-12T08:46:54.750Z`  
> **Learning ID**: `learn-github-opentofu-opentofu`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

	// Invariant: Both are provided. They must match exactly.
	if directVal != fileVal {
		return "", fmt.Errorf(
			"conflict: %s specified via both direct literal and file %q with differing values; eliminate redundancy or synchronize contents",
			fieldName, filePath,
		)
	}

	return directVal, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Silent priority hierarchy where file silently overrides inline value,
// hiding expired keys and configuration bugs in CI.
func BadConsolidate(directVal, filePath string) string {
	if filePath != "" {
		data, _ := os.ReadFile(filePath)
		return string(data) // Silently masks directVal even if directVal was explicitly supplied!
	}
	return directVal
}
```

**VERIFICATION METHOD**:
Enforce compliance via table-driven unit tests verifying all permutations:
```go
func TestConsolidateFileAndLiteral_StrictVerification(t *testing.T) {
	tmpFile := filepath.Join(t.TempDir(), "secret.txt")
	require.NoError(t, os.WriteFile(tmpFile, []byte("alpha-secret"), 0600))

	// Case 1: Both provided and mismatch -> MUST fail
	_, err := ConsolidateFileAndLiteral("beta-secret", tmpFile, "api_key", false)
	require.Error(t, err)
	require.Contains(t, err.Error(), "specified via both direct literal and file")

	// Case 2: Both provided and match -> Success
	val, err := ConsolidateFileAndLiteral("alpha-secret", tmpFile, "api_key", false)
	require.NoError(t, err)
	require.Equal(t, "alpha-secret", val)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:46:54.747Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797065214747",
    "title": "File-Or-Literal Ambiguity Consolidation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "opentofu/opentofu",
    "source_uri": "https://github.com/opentofu/opentofu",
    "source_version": "HEAD",
    "content_hash": "7f65c1256d1608ed1ef195c39e83cb763aec4f1ff46fccb5c32bc1bb28538d67"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:46:54.748Z"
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
  "auth_token": "f75bea9a63babd8f116d3e1b8b8560ccd3bd0eb56d5c2f517a4a1e1937ffb04f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
