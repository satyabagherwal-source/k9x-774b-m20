# Candidate Directive: [CD-JLN9] Delimiter-Aware Telemetry Attribute Tokenization

<!-- PROVENANCE_START
{
  "source_repository": "linkerd/linkerd2",
  "source_url": "https://github.com/linkerd/linkerd2",
  "source_version": "106cccd0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T08:27:43.317Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkerd-linkerd2",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkerd/linkerd2](https://github.com/linkerd/linkerd2) (Revision: `106cccd0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T08:27:43.317Z`  
> **Learning ID**: `learn-github-linkerd-linkerd2`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
**RULE**:
Parsers ingesting multi-attribute environment variables (such as `OTEL_RESOURCE_ATTRIBUTES`) MUST strictly parse standard comma separators (ignoring internal spaces) and extract key-value assignments (`k=v`). They MUST NOT conflate newline-separated configuration formats with delimiter-separated specifications.

**WHY**:
Reusing a newline-based parser (`\n`) for comma-separated variables causes the parser to treat the entire string (`service=shop,env=prod`) as a single key-value token. The first key captures `shop,env=prod` as its raw string value, silently swallowing and dropping all subsequent attributes.

**WHEN TO APPLY**:
Any configuration ingest pipeline processing OpenTelemetry variables, POSIX environment mappings, or Kubernetes Downward API metadata.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package otelutil

import (
	"strings"
)

// ParseOtelResourceAttributes converts an OpenTelemetry spec-conformant string to a map.
func ParseOtelResourceAttributes(raw string) map[string]string {
	attributes := make(map[string]string)
	if strings.TrimSpace(raw) == "" {
		return attributes
	}

	// Spec mandates comma-separated list of key=value pairs
	pairs := strings.Split(raw, ",")
	for _, pair := range pairs {
		trimmed := strings.TrimSpace(pair)
		if trimmed == "" {
			continue
		}
		parts := strings.SplitN(trimmed, "=", 2)
		if len(parts) == 2 {
			k := strings.TrimSpace(parts[0])
			v := strings.TrimSpace(parts[1])
			if k != "" {
				attributes[k] = v
			}
		}
	}
	return attributes
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blindly parsing comma-separated spec with newline scanner
func BadParseOtelAttributes(raw string) map[string]string {
	attributes := make(map[string]string)
	// Splitting on newline leaves raw intact: "k1=v1,k2=v2"
	lines := strings.Split(raw, "\n")
	for _, line := range lines {
		parts := strings.SplitN(line, "=", 2)
		// parts[0] is "k1", parts[1] is "v1,k2=v2" (CORRUPTED STATE)
		if len(parts) == 2 {
			attributes[parts[0]] = parts[1]
		}
	}
	return attributes
}
```

**VERIFICATION METHOD**:
Automated property-based or table-driven test verifying multi-key extraction:
```go
func TestOtelAttributesParsing(t *testing.T) {
	input := "service.namespace=shop,deployment.environment=prod"
	res := ParseOtelResourceAttributes(input)
	if res["service.namespace"] != "shop" || res["deployment.environment"] != "prod" {
		t.Fatalf("Corrupted attributes parsed: %+v", res)
	}
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:27:43.317Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064063317",
    "title": "Delimiter-Aware Telemetry Attribute Tokenization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkerd/linkerd2",
    "source_uri": "https://github.com/linkerd/linkerd2",
    "source_version": "HEAD",
    "content_hash": "4fd2f8c3d29c48426295aa2ded6ee847322a9308557f0f1839307be7097ce116"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:27:43.317Z"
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
  "auth_token": "ed75865412e3439d33f3b293191d255c9b204aa3d9d647fc9982367e9613de8a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
