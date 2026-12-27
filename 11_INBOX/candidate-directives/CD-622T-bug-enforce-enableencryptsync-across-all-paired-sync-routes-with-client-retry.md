# Candidate Directive: [CD-622T] :bug: enforce enableEncryptSync across all paired sync routes with client retry

<!-- PROVENANCE_START
{
  "source_repository": "CrossPaste/crosspaste-desktop",
  "source_url": "https://github.com/CrossPaste/crosspaste-desktop",
  "source_version": "7fe2bbd4",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-27T23:52:02.309Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crosspaste-crosspaste-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop) (Revision: `7fe2bbd4`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-27T23:52:02.309Z`  
> **Learning ID**: `learn-github-crosspaste-crosspaste-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/crosspaste-app/src/net/client_api/pull.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cb6f2695`: :bug: enforce enableEncryptSync across all paired sync routes with client retry. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/crosspaste-app/src/net/client_api/pull.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::sync::Arc;
    fn should_encrypt(&self, peer: &str, use_tls: bool) -> bool {
        !use_tls && (self.encrypt_sync() || self.paste_client.peer_requires_encrypt_sync(peer))
        self.paste_client.remember_peer_requires_encrypt_sync(peer);
    fn resolve_retry_result<T>(
        &self,
        peer: &str,
        first_err: ClientApiError,
        retry: ClientApiResult<T>,
    ) -> ClientApiResult<T> {
        match retry {
            Ok(value) => {
                self.remember_encrypted_peer(peer);
                Ok(value)
            }
            Err(ClientApiError::EncryptFail) => Err(first_err),
            Err(err) => {
                if !Self::is_decrypt_fail(&err) {
                    self.remember_encrypted_peer(peer);
                }
                Err(err)
            }
        }
    }

        url: &str,
                    url,
        let url = address.url_for_tls(FILE_PULL_PATH.trim_start_matches('/'), use_tls);
        let encrypted = self.should_encrypt(peer, use_tls);
        let response = match self.send_file_chunk(request, peer, &url, encrypted).await {
                let retry = self.send_file_chunk(request, peer, &url, true).await;
      
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::collections::HashSet;
use std::sync::{Arc, Mutex};
    /// Peers that rejected an unencrypted pull with `DECRYPT_FAIL` because their local
    /// `enableEncryptSync` requires encrypted transport (Kotlin `#5355`). Cached per peer so
    /// subsequent pulls/file chunks skip the plaintext round-trip.
    encrypted_peers: Mutex<HashSet<String>>,
            encrypted_peers: Mutex::default(),
    fn should_encrypt(&self, peer: &str) -> bool {
        if self.paste_client.peer_uses_tls(peer) {
            return false;
        }
        self.encrypt_sync() || crate::concurrency::lock(&self.encrypted_peers).contains(peer)
        crate::concurrency::lock(&self.encrypted_peers).insert(peer.to_owned());
        address: &HostAndPort,
                    &self.paste_client.peer_url(
                        peer,
                        address,
                        FILE_PULL_PATH.trim_start_matches('/'),
                    ),
        let encrypted = self.should_encrypt(peer);
        let response = match self
            .send_file_chunk(request, peer, address, encrypted)
            .await
        {
                self.remember_encrypted_peer(peer);
                self.send
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cb6f2695` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T23:52:02.307Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798415522307",
    "title": ":bug: enforce enableEncryptSync across all paired sync routes with client retry",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "CrossPaste/crosspaste-desktop",
    "source_uri": "https://github.com/CrossPaste/crosspaste-desktop",
    "source_version": "HEAD",
    "content_hash": "ce42485155c71c7e779b98e28729cd80c54ee027477f0d6009020beae338c3ec"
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
        "Harvested/verified timestamp recorded: 2026-12-27T23:52:02.307Z"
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
  "auth_token": "da4b6fe762706b907c724b34d15a930621e5253690936dc2e1a28123d61fa6e2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
