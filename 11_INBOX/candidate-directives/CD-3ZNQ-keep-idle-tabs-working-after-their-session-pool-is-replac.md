# Candidate Directive: [CD-3ZNQ] keep idle tabs working after their session pool is replac…

<!-- PROVENANCE_START
{
  "source_repository": "t8y2/dbx",
  "source_url": "https://github.com/t8y2/dbx",
  "source_version": "9e55debc",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T16:44:52.934Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-t8y2-dbx",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [t8y2/dbx](https://github.com/t8y2/dbx) (Revision: `9e55debc`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T16:44:52.934Z`  
> **Learning ID**: `learn-github-t8y2-dbx`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/dbx-core/src/connection/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in t8y2/dbx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4b83209b`: mysql): keep idle tabs working after their session pool is replac…. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/dbx-core/src/connection/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// One marker per tab pool generation. The checkout and its logical session
/// share it, so detaching a pool cannot erase evidence of a lost transaction
/// or let late cleanup from an old checkout modify the replacement.
#[derive(Debug)]
pub(crate) struct MysqlTransactionMarker {
    preserved: Arc<AtomicBool>,
    // Held until settlement or cancellation. The session keeps only a weak
    // reference, so abandoning a query cannot permanently block the tab.
    pending: Option<Arc<()>>,
}

#[derive(Clone)]
pub(crate) struct PoolGeneration(Arc<()>);

impl PoolGeneration {
    fn owns(&self, publication: &PoolPublication) -> bool {
        Arc::ptr_eq(&self.0, &publication.identity)
    }
}

impl MysqlTransactionMarker {
    pub(crate) fn is_preserved(&self) -> bool {
        self.preserved.load(Ordering::Acquire)
    }

    pub(crate) fn set_preserved(&self, preserved: bool) {
        self.preserved.store(preserved, Ordering::Release);
    }
}

    mysql_transaction: Option<Arc<AtomicBool>>,
    fn new(pool: &PoolKind) -> Self {
            mysql_transaction: matches!(pool, PoolKind::Mysql(pool, _) if pool.is_client_session_pool())
                .then(Arc::default),
    fn own
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    fn new() -> Self {
        self.publications.insert(pool_key.clone(), PoolPublication::new());
    /// Pool keys whose tab-scoped MySQL connection holds a transaction the user
    /// opened explicitly and DBX deliberately kept open
    /// (`preserve_explicit_transaction`). Keeping it here — not on the driver
    /// connection — makes the state die with the pool: a reconnect, a rebuilt
    /// pool, or a closed tab can never inherit a transaction that no longer
    /// exists.
    mysql_preserved_transactions: Arc<RwLock<HashSet<String>>>,
    /// Physical identity and last requested database of a logical MySQL tab.
    /// The same set as [`AppState::mysql_preserved_transactions`]. Every detach
    /// path (including `ClientSessionPoolCleanupGuard`'s `Drop`, which never
    /// reaches `AppState`) has to clear the marker together with the pool:
    /// otherwise a pool rebuilt under the same key would read a stale
    /// `already_preserved` and keep a leftover transaction the way #9479
    /// described, even with the opt-in turned off.
    mysql_preserved_transactions: Arc<RwLock<HashSet<String>>>,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4b83209b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T16:44:52.933Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798821892933",
    "title": "keep idle tabs working after their session pool is replac…",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "t8y2/dbx",
    "source_uri": "https://github.com/t8y2/dbx",
    "source_version": "HEAD",
    "content_hash": "64132d8221a960058f72b0e7345de60c30e366326a527d720f470507a74fef98"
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
        "Harvested/verified timestamp recorded: 2027-01-01T16:44:52.933Z"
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
  "auth_token": "de5a287ae6d4c94727ab77153734ebf34349f0693f461e97cbc90dd6974ad0de"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
