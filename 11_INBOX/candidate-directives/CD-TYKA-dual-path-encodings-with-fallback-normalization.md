# Candidate Directive: [CD-TYKA] Dual-Path Encodings with Fallback Normalization

<!-- PROVENANCE_START
{
  "source_repository": "argoproj-argo-events-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:01:27.773Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-argoproj-argo-events-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj-argo-events-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:01:27.773Z`  
> **Learning ID**: `LEARN-EVO-argoproj-argo-events-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing external base64-encoded binary payloads originating from heterogeneous clouds or web agents, decoders MUST attempt URL-safe unpadded/padded base64 decoding first (`base64.URLEncoding`), and upon error, MUST fall back to standard base64 decoding (`base64.StdEncoding`) before throwing an unrecoverable parse error.

**WHY**:
Cloud messaging brokers (e.g., Azure Queue Storage, AWS SQS, Google Cloud Pub/Sub) and HTTP webhook senders encode binary message bodies inconsistently. Some client libraries substitute `+` with `-` and `/` with `_`, while others preserve standard Base64 characters. Failing to provide fallback normalization causes transient payload rejections, unacknowledged queue poison pills, and metric false alarms.

**WHEN TO APPLY**:
Apply in any message ingestion worker, webhook receiver, or queue consumer that decodes binary or base64 strings across untrusted multi-cloud boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted and generalized from pkg/eventsources/sources/azurequeuestorage/start.go
package encoding

import "encoding/base64"

// SafeBase64Decode attempts URL-safe base64 decoding first, falling back to standard base64 decoding.
func SafeBase64Decode(data string) ([]byte, error) {
	rawDecoded, err := base64.URLEncoding.DecodeString(data)
	if err != nil {
		rawDecoded, err = base64.StdEncoding.DecodeString(data)
		if err != nil {
			return nil, err
		}
	}
	return rawDecoded, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Strict single-scheme decoding causing drops on URL-safe characters
func UnsafeBase64Decode(data string) ([]byte, error) {
	// Rejects strings containing '-' or '_' characters produced by web clients
	return base64.StdEncoding.DecodeString(data)
}
```

**VERIFICATION METHOD**:
Implement a property test asserting that both standard (`a+b/c==`) and URL-safe (`a-b_c==`) inputs decode successfully:
```go
func TestSafeBase64Decode_DualScheme(t *testing.T) {
	testData := []byte("ArgoEvents::CloudNative::Payload12345!?")
	stdEncoded := base64.StdEncoding.EncodeToString(testData)
	urlEncoded := base64.URLEncoding.EncodeToString(testData)

	res1, err1 := SafeBase64Decode(stdEncoded)
	res2, err2 := SafeBase64Decode(urlEncoded)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:01:27.991Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670887991",
    "title": "Dual-Path Encodings with Fallback Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "argoproj-argo-events-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "47c936b70be01f0db1ca2d56f038f5e6d239b16e392973650a0f234a37574688"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:01:27.992Z"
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
  "auth_token": "c3a2e2b418b633ab7f4a0ccf9df6d1272a4e80d1f046c43059a59014b283a02b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
