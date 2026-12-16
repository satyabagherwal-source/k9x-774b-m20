# Candidate Directive: [CD-77WH] File Extension Equivalence in Cryptographic Hash Trees & Signatures

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent-opa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:52:45.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-policy-agent-opa-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent-opa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:52:45.970Z`  
> **Learning ID**: `LEARN-EVO-open-policy-agent-opa-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When a security boundary verifies cryptographic signatures or manifests across multi-extension serializations (e.g., `.yaml` and `.yml`), the canonicalization and hashing pipeline **MUST** normalize and process all accepted extensions under identical canonical transforms. Systems **MUST NOT** parse multiple formats at runtime while canonicalizing only a subset during signature generation.

**WHY**:
If a parser accepts both `data.yaml` and `data.yml` as equivalent documents, but the signature canonicalization routine only matches `data.yaml`, then any bundle containing `data.yml` will either bypass canonicalization or be signed over raw, non-canonical bytes. An attacker or environment change (e.g., newline conversion CRLF vs LF, key reordering) will invalidate the signature or permit canonicalization evasion attacks, breaking interoperability and forward/backward compatibility between signing clients.

**WHEN TO APPLY**:
Cryptographic signing, content-addressable storage, admission controllers, and packaging formats that ingest human-readable declarative data formats (JSON, YAML, TOML).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package bundle

import (
	"path/filepath"
	"strings"
)

// IsDataFile checks if a file is a candidate for data document canonicalization.
// It strictly accounts for equivalent historical extensions.
func IsDataFile(path string) bool {
	clean := filepath.Clean(path)
	base := filepath.Base(clean)
	ext := strings.ToLower(filepath.Ext(base))

	nameWithoutExt := strings.TrimSuffix(base, ext)
	if nameWithoutExt != "data" {
		return false
	}

	switch ext {
	case ".json", ".yaml", ".yml":
		return true
	default:
		return false
	}
}

// CanonicalizeDocument applies deterministic sorting and formatting across all supported formats.
func CanonicalizeDocument(path string, raw []byte) ([]byte, error) {
	if !IsDataFile(path) {
		return raw, nil
	}
	// Route both .yaml and .yml to identical deterministic YAML canonicalization
	return ToCanonicalYAML(raw)
}
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:52:46.145Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411166145",
    "title": "File Extension Equivalence in Cryptographic Hash Trees & Signatures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent-opa-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "71ba47facb2ea5f685009adae04dc9fbb9204eb354cb487549a2770146464493"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:52:46.145Z"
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
  "auth_token": "fab58107544e758d14ff4b7a93564d59bc0da345ebfeefbbec9d7c2db02ea488"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
