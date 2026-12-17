# Candidate Directive: [CD-NS7O] Cryptographic Key Role Separation (No Symmetric Reuse of Public Keys)

<!-- PROVENANCE_START
{
  "source_repository": "gravitl-netmaker-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T09:21:18.790Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gravitl-netmaker-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gravitl-netmaker-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T09:21:18.790Z`  
> **Learning ID**: `LEARN-EVO-gravitl-netmaker-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
A public key MUST NOT be sliced, truncated, or directly passed as a symmetric encryption key into a cipher algorithm (e.g., AES-GCM). Cryptographic systems MUST derive symmetric transport keys using an Ephemeral-Static or Static-Static Diffie-Hellman Key Exchange (ECDH) passed through an RFC 5869 compliant HMAC-based Extract-and-Expand Key Derivation Function (HKDF).

**WHY**:
Public keys are distributed across unauthenticated directories, public databases, API payloads, and message queues by design. Using a public key directly as a symmetric key means anyone with read access to the node metadata or API can decrypt intercepted transit payloads. Static-static ECDH produces an authenticated shared secret ($S = abG$), which guarantees that an eavesdropper knowing only public keys ($A = aG$ and $B = bG$) cannot compute $S$ without solving the Computational Diffie-Hellman problem. HKDF prevents key material bias and binds cryptographic domain separation info tags.

**WHEN TO APPLY**:
Any distributed communication pipeline (MQTT, WebSockets, gRPC, Redis Pub/Sub) that encrypts configuration or control messages directed to a specific endpoint using known public identity keys.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package crypto

import (
	"crypto/aes"
	"crypto/cipher"
	"crypto/rand"
	"crypto/sha256"
	"fmt"
	"io"

	"golang.org/x/crypto/hkdf"
	"golang.org/x/crypto/nacl/box"
)

const InfoDomainLabel = "netmaker-traffic-key-v1"

// DeriveSharedKey computes an X25519 ECDH shared secret and extracts 32-bytes via HKDF-SHA256
func DeriveSharedKey(localPrivate, remotePublic *[32]byte) ([]byte, error) {
	var sharedSecret [32]byte
	// box.Precompute performs Curve25519 scalar multiplication: shared = localPrivate * remotePublic
	box.Precompute(&sharedSecret, remotePublic, localPrivate)

	derivedKey := make([]byte, 32)
	kdf := hkdf.New(sha256.New, sharedSecret[:], nil, []byte(InfoDomainLabel))
	if _, err := io.ReadFull(kdf, derivedKey); err != nil {
		return nil, fmt.Errorf("hkdf extraction failed: %w", err)
	}
	return derivedKey, nil
}

// EncryptPayloadAESGCM seals a payload using the derived ECDH symmetric key
func EncryptPayloadAESGCM(localPrivate, remotePublic *[32]byte, plaintext []byte) ([]byte, error) {
	key, err := DeriveSharedKey(localPrivate, remotePublic)
	if err != nil {
		return nil, err
	}

	block, err := aes.NewCipher(key)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T09:21:18.992Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797499278991",
    "title": "Cryptographic Key Role Separation (No Symmetric Reuse of Public Keys)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gravitl-netmaker-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f03e859487cf74495925bc8f1e9c5b4535dfd9f15fd1a924d717769f2775c634"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T09:21:18.992Z"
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
  "auth_token": "c0f76938d36764c457a02fb66750b221f94548d8ac6016919a9836a602503c4c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
