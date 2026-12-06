# Candidate Directive: [CD-5TOV] Multi-Tenant Identity Directory Ownership Assertion Rule

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh/zeron",
  "source_url": "https://github.com/zeronsh/zeron",
  "source_version": "7447166b",
  "license": "MIT",
  "timestamp": "2026-12-06T09:58:57.679Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zeronsh-zeron",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh/zeron](https://github.com/zeronsh/zeron) (Revision: `7447166b`).  
> **License**: MIT | **Timestamp**: `2026-12-06T09:58:57.679Z`  
> **Learning ID**: `learn-github-zeronsh-zeron`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: Local filesystem cache directories tied to external identity tokens MUST maintain an unforgeable owner marker (`.owner`). On bootstrap, if the runtime identity does not match the marker, the runtime MUST recursively purge the directory before acquiring ownership.

**WHY**: When switching WorkOS/SSO accounts or transitioning from development/demo modes to production credentials, stale workspace caches, decrypted tokens, and uncommitted agent sandboxes can cross-contaminate user contexts, leading to data exfiltration or state corruption.

**WHEN TO APPLY**: Multi-account desktop and mobile client runtimes storing encrypted databases, key stores, or CRDT doc chunks in persistent local storage.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified from apps/android/app/src/main/java/sh/zeron/android/core/AppModel.kt
private fun claimCoreDir(credentials: Credentials) {
    val owner = when (credentials) {
        is Credentials.WorkOs -> "${credentials.userId}/${credentials.orgId}"
        is Credentials.Dev -> "${credentials.userId}/${credentials.orgId}"
        is Credentials.Demo -> return
    }
    val marker = File(coreDir, ".owner")
    val existing = runCatching { marker.readText().trim() }.getOrNull()
    if (existing != owner) {
        // Enforce hard isolation boundary: purge stale context completely
        coreDir.deleteRecursively()
        coreDir.mkdirs()
        marker.writeText(owner)
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Trusting existing directory contents across authentication sessions
private fun unsafeDirAccess(credentials: Credentials) {
    coreDir.mkdirs() // Stale SQLite and CRDT states from a previous user remain active!
}
```

**VERIFICATION METHOD**: Unit test executing identity switches: Assert that switching from `UserA` to `UserB` yields an empty directory containing only `.owner` with `UserB` credentials.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:58:57.679Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796551137679",
    "title": "Multi-Tenant Identity Directory Ownership Assertion Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeronsh/zeron",
    "source_uri": "https://github.com/zeronsh/zeron",
    "source_version": "HEAD",
    "content_hash": "e59e1a0941e7364d0e2dee77551f616c1cdd863af6180515ef5bb28288c3fd25"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:58:57.679Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "37dbe5529d4b146c26a0b80df3f02ffc67f23ed68ee32d04d3c69c98a51dd82f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
