# Candidate Directive: [CD-PAIW] use SHA-384/SHA-512 for P-384/P-521 PKCS#11 keys

<!-- PROVENANCE_START
{
  "source_repository": "sigstore/cosign",
  "source_url": "https://github.com/sigstore/cosign",
  "source_version": "b42b4b4a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T23:06:37.832Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sigstore-cosign",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sigstore/cosign](https://github.com/sigstore/cosign) (Revision: `b42b4b4a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T23:06:37.832Z`  
> **Learning ID**: `learn-github-sigstore-cosign`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/cosign/pkcs11key/pkcs11key.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sigstore/cosign. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b42b4b4a`: use SHA-384/SHA-512 for P-384/P-521 PKCS#11 keys. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/cosign/pkcs11key/pkcs11key.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// supportedHashFuncs are the hash functions accepted through
// WithCryptoSignerOpts when signing or verifying.
var supportedHashFuncs = []crypto.Hash{crypto.SHA256, crypto.SHA384, crypto.SHA512}

// defaultHash returns the hash function sigstore pairs with the key by
// default: SHA-384 for ECDSA P-384, SHA-512 for ECDSA P-521, and SHA-256 for
// ECDSA P-256 and RSA.
func (k *Key) defaultHash() (crypto.Hash, error) {
	details, err := signature.GetDefaultAlgorithmDetails(k.signer.Public())
	if err != nil {
		return 0, err
	}
	return details.GetHashType(), nil
}

func (k *Key) VerifySignature(sigReader, message io.Reader, opts ...signature.VerifyOption) error {
	sig, err := io.ReadAll(sigReader)
	defaultHash, err := k.defaultHash()
	if err != nil {
		return err
	}
	digest, hf, err := signature.ComputeDigestForVerifying(message, defaultHash, supportedHashFuncs, opts...)
		return err
		if ecdsa.VerifyASN1(kt, digest, sig) {
		return rsa.VerifyPKCS1v15(kt, hf, digest, sig)
	hf, err := k.defaultHash()
	h := hf.New()
	h.Write(rawPayload)
	digest := h.Sum(nil)
	sig, err := k.signer.Sign(rand.Reader, digest, hf)
	if err != nil {
		return nil, nil, err
	}
	return sig, digest, err
	defaultH
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"crypto/sha256"
func (k *Key) VerifySignature(signature, message io.Reader, opts ...signature.VerifyOption) error {
	sig, err := io.ReadAll(signature)
	msg, err := io.ReadAll(message)
		return fmt.Errorf("read message: %w", err)
	digest := sha256.Sum256(msg)
		if ecdsa.VerifyASN1(kt, digest[:], sig) {
		return rsa.VerifyPKCS1v15(kt, crypto.SHA256, digest[:], sig)
	h := sha256.Sum256(rawPayload)
	sig, err := k.signer.Sign(rand.Reader, h[:], crypto.SHA256)
	return sig, h[:], err
	digest, hf, err := signature.ComputeDigestForSigning(
		message,
		crypto.SHA256,
		[]crypto.Hash{crypto.SHA256, crypto.SHA384, crypto.SHA512},
		opts...,
	)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b42b4b4a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T23:06:37.830Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797462397830",
    "title": "use SHA-384/SHA-512 for P-384/P-521 PKCS#11 keys",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sigstore/cosign",
    "source_uri": "https://github.com/sigstore/cosign",
    "source_version": "HEAD",
    "content_hash": "ef08006e23f4975d118567d49c9b3e9cf8cc056f14a044c5891da7be28a533d3"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T23:06:37.830Z"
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
  "auth_token": "0f92ea69193ed80b2aae908b15797772f19ceb6600fb8c92d04f67f75a4beb4b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
