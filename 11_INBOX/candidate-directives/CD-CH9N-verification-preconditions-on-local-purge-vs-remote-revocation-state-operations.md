# Candidate Directive: [CD-CH9N] Verification Preconditions on Local-Purge vs Remote-Revocation State Operations

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:16:54.023Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:16:54.023Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:16:54.250Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449414250",
    "title": "Verification Preconditions on Local-Purge vs Remote-Revocation State Operations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9719dd8e5a0ae3aee011f6729d79e309f21e611a1734768d5090272d369d41af"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:16:54.250Z"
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
  "auth_token": "54c9da125e3c51c10b134e1a50d5014f6f35e71b2f1b4af2a7a6646e95546d7e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
