# Candidate Directive: [CD-P87R] Dual-Path Encodings with Fallback Normalization

<!-- PROVENANCE_START
{
  "source_repository": "argoproj/argo-events",
  "source_url": "https://github.com/argoproj/argo-events",
  "source_version": "a5d4b427",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T08:57:47.223Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-argoproj-argo-events",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj/argo-events](https://github.com/argoproj/argo-events) (Revision: `a5d4b427`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T08:57:47.223Z`  
> **Learning ID**: `learn-github-argoproj-argo-events`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

	assert.NoError(t, err1)
	assert.NoError(t, err2)
	assert.Equal(t, testData, res1)
	assert.Equal(t, testData, res2)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:57:47.221Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670667221",
    "title": "Dual-Path Encodings with Fallback Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "argoproj/argo-events",
    "source_uri": "https://github.com/argoproj/argo-events",
    "source_version": "HEAD",
    "content_hash": "37c325a993f8536d6806ec1a48055fa1b77f458aee2f4d9d30c88a284646a2ad"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:57:47.221Z"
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
  "auth_token": "19b6397325d2f75c9c16bb49c9e8a441cf53273c5c86e47ff75616646655f064"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
