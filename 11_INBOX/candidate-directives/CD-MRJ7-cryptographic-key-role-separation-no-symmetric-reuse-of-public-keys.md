# Candidate Directive: [CD-MRJ7] Cryptographic Key Role Separation (No Symmetric Reuse of Public Keys)

<!-- PROVENANCE_START
{
  "source_repository": "gravitl/netmaker",
  "source_url": "https://github.com/gravitl/netmaker",
  "source_version": "ff83827f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T09:20:31.459Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-gravitl-netmaker",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gravitl/netmaker](https://github.com/gravitl/netmaker) (Revision: `ff83827f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T09:20:31.459Z`  
> **Learning ID**: `learn-github-gravitl-netmaker`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
	if err != nil {
		return nil, fmt.Errorf("aes block creation failed: %w", err)
	}

	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return nil, fmt.Errorf("gcm wrapper failed: %w", err)
	}

	nonce := make([]byte, gcm.NonceSize())
	if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
		return nil, fmt.Errorf("nonce generation failed: %w", err)
	}

	// Seal appends ciphertext and authentication tag to prefix nonce
	ciphertext := gcm.Seal(nonce, nonce, plaintext, nil)
	return ciphertext, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: NEVER use the recipient's public key as an AES symmetric key!
func InsecureEncryptMsg(hostPublicKey []byte, plaintext []byte) ([]byte, error) {
	// CRITICAL SECURITY FLAW: hostPublicKey is public! Anyone inspecting the broker can decrypt!
	symmetricKey := hostPublicKey[0:32]
	block, _ := aes.NewCipher(symmetricKey)
	gcm, _ := cipher.NewGCM(block)
	nonce := make([]byte, gcm.NonceSize())
	io.ReadFull(rand.Reader, nonce)
	return gcm.Seal(nonce, nonce, plaintext, nil), nil
}
```

**VERIFICATION METHOD**:
Run automated static checks using `go/analysis` or custom AST linters searching for direct slicing of fields named `*PublicKey*` or `*PubKey*` when passed as the first argument to `aes.NewCipher(key)`. Enforce unit tests that verify two distinct public/private key pairs generate mathematically non-recoverable ciphertexts without the matching private key.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T09:20:31.456Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797499231456",
    "title": "Cryptographic Key Role Separation (No Symmetric Reuse of Public Keys)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gravitl/netmaker",
    "source_uri": "https://github.com/gravitl/netmaker",
    "source_version": "HEAD",
    "content_hash": "f5cf4f9e3bb8670456becce8ff9add02b5a9110835b12a3285e3d81f57815a88"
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
        "Harvested/verified timestamp recorded: 2026-12-17T09:20:31.457Z"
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
  "auth_token": "55564c5e3375639fafdb9424272dfdd376d54e867629185bafb04b52adb4da66"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
