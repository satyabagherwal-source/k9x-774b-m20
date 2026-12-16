# Candidate Directive: [CD-507Q] File Extension Equivalence in Cryptographic Hash Trees & Signatures

<!-- PROVENANCE_START
{
  "source_repository": "open-policy-agent/opa",
  "source_url": "https://github.com/open-policy-agent/opa",
  "source_version": "c0a60c29",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:51:02.870Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-policy-agent-opa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-policy-agent/opa](https://github.com/open-policy-agent/opa) (Revision: `c0a60c29`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:51:02.870Z`  
> **Learning ID**: `learn-github-open-policy-agent-opa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```go
// ANTI-PATTERN: Selective extension matching creates cryptographic verification divergence.
func BuggyCanonicalize(path string, raw []byte) ([]byte, error) {
	// DANGER: data.yml is parsed as valid data at runtime, but will NOT be canonicalized 
	// during signing, causing signature failure if whitespace or key-order changes!
	if filepath.Base(path) == "data.yaml" || filepath.Base(path) == "data.json" {
		return ToCanonicalYAML(raw)
	}
	return raw, nil
}
```

**VERIFICATION METHOD**:
Subsystem test asserting identical signature generation for equivalent `.yaml` and `.yml` fixtures:
```go
func TestSignatureEquivalenceYAML(t *testing.T) {
	yamlContent := []byte("b: 2\na: 1\n")
	hash1, err := HashCanonical("data.yaml", yamlContent)
	if err != nil {
		t.Fatal(err)
	}
	hash2, err := HashCanonical("data.yml", yamlContent)
	if err != nil {
		t.Fatal(err)
	}
	if hash1 != hash2 {
		t.Fatalf("Cryptographic divergence between .yaml and .yml: %s != %s", hash1, hash2)
	}
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:51:02.869Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411062869",
    "title": "File Extension Equivalence in Cryptographic Hash Trees & Signatures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-policy-agent/opa",
    "source_uri": "https://github.com/open-policy-agent/opa",
    "source_version": "HEAD",
    "content_hash": "a7a236c3804a993af34cc596e14f11d8102bc1c43c17da497a17fdb3b5b628fb"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:51:02.869Z"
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
  "auth_token": "d0f38ddb91174f1b4be210f2c8aa362f3fbb8447c88ba77a68122c00ecafc7df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
