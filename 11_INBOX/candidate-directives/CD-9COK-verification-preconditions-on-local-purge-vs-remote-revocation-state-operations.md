# Candidate Directive: [CD-9COK] Verification Preconditions on Local-Purge vs Remote-Revocation State Operations

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "f1845e4e",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-28T09:14:28.340Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `f1845e4e`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-28T09:14:28.340Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an operation clears or purges local metadata, cache entries, or profile records, the implementation MUST verify that the entity lacks valid persistent credentials before treating it as an "empty profile." If valid credentials exist or cannot be verified (e.g., storage contention or locked keyring), the system MUST NOT purge the local record under the assumption that it is an empty shell. Furthermore, local-only cleanup procedures MUST NEVER invoke remote revocation APIs (e.g., Telegram's `auth.logOut`).

**WHY**:
In multi-device, multi-datacenter protocols, triggering an upstream logout RPC (`auth.logOut`) invalidates the auth key globally on Telegram servers across all active DC sessions. If a user has a temporary OS keychain unlock failure or an interrupted local state write, their local profile might appear to lack credentials. If the application naively treats this as a broken session and invokes remote logout, it wipes out active downloads, revokes server-side session keys, and forces re-authentication on other devices. Local cache resets must be strictly decoupled from upstream session revocation.

**WHEN TO APPLY**:
Account managers, credential stores, cloud authentication caches, and resumable session pools.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub enum Removal<'a> {
    Logout(Option<&'a SessionRevision>),
    EmptyProfile(&'a SessionRevision),
}

pub async fn purge_namespace(
    storage: &StorageHandle,
    secrets: &SecretStore,
    namespace: Namespace,
    expected: Option<SessionRevision>,
    require_empty: bool,
) -> Result<(), StorageError> {
    let sec = secrets.lock().await;

    if require_empty {
        // Recheck under exclusive lock: Ensure no credentials actually exist in the secret store.
        match sec.load_account(&namespace) {
            Err(StorageError::SecretNotFound(_)) => {
                // Verified safe: No credentials exist. Delete local SQLite profile only.
                return storage.delete_namespace_unlocked(&namespace).await;
            }
            Err(err) => return Err(err),
            Ok(_) => {
                // Invariant violation: Credentials actually exist! Halt destructive cleanup.
                return Err(StorageError::InvalidConfig(format!(
                    "credentials exist for namespace '{namespace}'. Refresh account list before continuing"
                )));
            }
        }
    }

    // Full logout path: Purge credentials and delete storage with secret rollback on failure
    let prev = sec.purge_namespace_returning_previous(&namespace)?;
    storage.delete_namespace_unlocked(&namespace).await
        .map_err(|err| err.with_secret_rollback(sec.restore_namespace_secrets(&namespace, prev)))
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Conflating local profile cleanup with full account logout
pub async fn clear_profile_unsafe(engine: &Engine, ns: &str) -> Result<(), Error> {
    // BUG: If credentials were not loaded due to a transient D-Bus error,
    // calling logout() reaches out to Telegram servers and revokes the entire authorization!
    engine.backend.log_out().await?; // DESTRUCTIVE: Revokes valid session on Telegram DCs!
    engine.storage.delete_namespace(ns).await?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Mock test verifying that when local profile cleanup is invoked, no remote RPC is dispatched, and if credentials exist, the operation aborts:
```rust
#[tokio::test]
async fn test_empty_profile_purge_never_calls_remote_logout() {
    struct MockHooks;
    #[async_trait]
    impl InMemHooks for MockHooks {
        async fn on_log_out(&self) -> Option<Result<(), ProtocolError>> {
            panic!("clearing a local profile must NEVER revoke a Telegram session remotely");
        }
    }
    let engine = setup_mock_engine(Arc::new(MockHooks)).await;
    let revision = engine.storage().session_revision(&Namespace::default()).await.unwrap();
    // Must execute locally without hitting MockHooks::on_log_out
    let result = engine.try_clear_empty_profile_if_current(&revision).await;
    assert!(result.is_ok());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:14:28.339Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449268339",
    "title": "Verification Preconditions on Local-Purge vs Remote-Revocation State Operations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "786851314d809c109e6bef234177bc2961f29e462c4c36bbc11a825a0f0906c7"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:14:28.339Z"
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
  "auth_token": "dd021db98b15aae0b73f639edf01a7fba3bc3e614c2929788003066088630fc9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
