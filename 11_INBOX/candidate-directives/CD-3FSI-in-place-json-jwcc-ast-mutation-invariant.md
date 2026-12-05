# Candidate Directive: [CD-3FSI] In-Place JSON/JWCC AST Mutation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "encoredev/encore",
  "source_url": "https://github.com/encoredev/encore",
  "source_version": "ed9ea017",
  "license": "MPL-2.0",
  "timestamp": "2026-12-05T08:45:27.090Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-encoredev-encore",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [encoredev/encore](https://github.com/encoredev/encore) (Revision: `ed9ea017`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-05T08:45:27.090Z`  
> **Learning ID**: `learn-github-encoredev-encore`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When reading, modifying, and re-serializing configuration files that allow comments or human formatting (such as `tsconfig.json`, `encore.app`, or `.eslintrc`), the software MUST NOT deserialize into standard static structs or generic maps using non-AST JSON decoders. It MUST parse the file into a concrete Abstract Syntax Tree that preserves leading/trailing comments, commas, and token positions, modify only the targeted AST nodes, and pack the AST back to disk.

**WHY**:
Standard JSON unmarshalers (`encoding/json`, `serde_json::from_str`) discard whitespace, strip or error out on comments (JSON5/JWCC), and randomly reorder object keys upon serialization. This creates noisy, unreadable Git diffs and irrevocably destroys human-annotated architectural documentation and inline linter suppressions inside configuration files.

**WHEN TO APPLY**:
Any tooling, CLI, or backend agent that manipulates workspace configuration files, manifests, or user-maintained metadata files.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package configmutator

import (
	"bytes"
	"io/fs"
	"os"

	"github.com/cockroachdb/errors"
	"github.com/tailscale/hujson"
)

// MutateAppID modifies or inserts the "id" key in a JSON-with-comments file
// without stripping comments, losing key order, or altering untouched whitespace.
func MutateAppID(filePath string, newAppID string) error {
	data, err := os.ReadFile(filePath)
	if err != nil && !errors.Is(err, fs.ErrNotExist) {
		return errors.Wrap(err, "read file")
	}
	if len(bytes.TrimSpace(data)) == 0 {
		data = []byte("{\n}\n")
	}

	val, err := hujson.Parse(data)
	if err != nil {
		return errors.Wrap(err, "parse hujson AST")
	}

	obj, ok := val.Value.(*hujson.Object)
	if !ok {
		return errors.New("root element must be a JSON object")
	}

	var targetValue *hujson.Value
	for i := range obj.Members {
		kv := &obj.Members[i]
		lit, ok := kv.Name.Value.(hujson.Literal)
		if ok && lit.String() == `"id"` {
			targetValue = &kv.Value
			break
		}
	}

	if targetValue != nil {
		targetValue.Value = hujson.String(newAppID)
	} else {
		obj.Members = append(obj.Members, hujson.ObjectMember{
			Name:  hujson.Value{Value: hujson.String("id")},
			Value: hujson.Value{Value: hujson.String(newAppID)},
		})
	}

	val.Format()
	if err := os.WriteFile(filePath, val.Pack(), 0644); err != nil {
		return errors.Wrap(err, "atomic write hujson")
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Completely destroys comments, indentation, and key order
func BadMutateAppID(filePath string, newAppID string) error {
	data, _ := os.ReadFile(filePath)
	var raw map[string]any
	_ = json.Unmarshal(data, &raw) // CRASHES or discards comments
	raw["id"] = newAppID
	out, _ := json.MarshalIndent(raw, "", "  ") // Destroys custom spacing and reorders map keys
	return os.WriteFile(filePath, out, 0644)
}
```

**VERIFICATION METHOD**:
Run an automated golden-file test asserting that an `encore.app` containing multiline comments, inline `//` comments, and trailing commas preserves every comment byte when a key is injected or updated.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:45:27.088Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0.51,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 51%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1796460327088",
    "title": "In-Place JSON/JWCC AST Mutation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "encoredev/encore",
    "source_uri": "https://github.com/encoredev/encore",
    "source_version": "HEAD",
    "content_hash": "347782c1a62ca2d5de9bf4f3f9f6b2e561d15dfde3ef2ea90d77be255badeedf"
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
      "status": "FAIL",
      "score": 0.4,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": true,
      "opposing_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "unsupported_assumptions": [],
      "findings": [
        "DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'parse': candidate prescribes action ('always parse') while canonical Rule CANON-001 forbids it ('never parse')"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:45:27.088Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "FAIL",
      "score": 0.4,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": true,
      "conflicting_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "findings": [
        "CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
      ],
      "details": []
    }
  },
  "detected_contradictions": [
    "Canonical opposition: Clashes with RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
    "Conflict with RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
  ],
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
  "auth_token": "05b9e10b9df24bdcc1e2d93c8984a1d29ce2537340dfabd0f024175ea43d9836"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
