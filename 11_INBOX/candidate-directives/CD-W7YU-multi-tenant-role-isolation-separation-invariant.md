# Candidate Directive: [CD-W7YU] Multi-Tenant Role Isolation Separation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "03cee3e0",
  "license": "AGPL-3.0",
  "timestamp": "2027-01-01T08:14:57.366Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `03cee3e0`).  
> **License**: AGPL-3.0 | **Timestamp**: `2027-01-01T08:14:57.366Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In client systems managing multi-tier authentication topologies (e.g., Root System Operator vs Account Tenant Admin vs End User), provisioning or regenerating a credential for another identity MUST NOT automatically mutate, overwrite, or navigate the administrator's active session state in local storage. State transitions to newly created credentials MUST require explicit operator confirmation, and control-plane tokens MUST remain strictly separated from workspace data tokens.

**WHY**:
If provisioning a subordinate user automatically writes that user's API key to the active client session store and navigates to the workspace, the administrator loses their supervisory context and drops administrative permissions. Furthermore, pending asynchronous operations (such as OAuth handshakes or administrative audit jobs) are aborted or cross-contaminated with subordinate credentials.

**WHEN TO APPLY**:
- Admin portals, SaaS dashboards, and MCP authentication managers handling multi-tier auth tokens.
- State machines synchronizing browser `localStorage` or session contexts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface ConnectionState {
  accountId: string;
  userId: string;
  apiKey: string;        // Workspace Data Key
  adminApiKey: string;   // Control-plane Management Key
}

export function handleCredentialGenerated(
  currentConn: ConnectionState,
  newCredential: { accountId: string; userId: string; apiKey: string }
): { nextConn: ConnectionState; autoSignIn: boolean } {
  // Invariant 1: Only consider self-credential if caller has a valid active API key
  const isOwnIdentity =
    Boolean(currentConn.apiKey) &&
    currentConn.accountId === newCredential.accountId &&
    currentConn.userId === newCredential.userId;

  // Invariant 2: Rotating self-credential requires updating control plane if they shared keys
  if (isOwnIdentity) {
    const replacesControlKey = currentConn.adminApiKey === currentConn.apiKey;
    return {
      nextConn: {
        ...currentConn,
        apiKey: newCredential.apiKey,
        adminApiKey: replacesControlKey ? newCredential.apiKey : currentConn.adminApiKey,
      },
      autoSignIn: true,
    };
  }

  // Invariant 3: Subordinate or peer key MUST NOT touch admin state
  return {
    nextConn: currentConn,
    autoSignIn: false,
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// NEVER blindly apply generated credentials to the current session
function unsafeOnCredentialCreated(newKey: string, newUserId: string) {
  // ANTI-PATTERN: Forces immediate login as the created user, dropping admin privileges
  localStorage.setItem('auth_token', newKey);
  window.location.href = '/workspace';
}
```

**VERIFICATION METHOD**:
Property test ensuring state immutability when `currentConn.userId !== newCredential.userId`:
```typescript
test('subordinate credential creation preserves administrator state', () => {
  const adminState = { accountId: 'acc_01', userId: 'usr_admin', apiKey: 'k_adm', adminApiKey: 'k_adm' };
  const res = handleCredentialGenerated(adminState, { accountId: 'acc_01', userId: 'usr_worker', apiKey: 'k_work' });
  assert.equal(res.autoSignIn, false);
  assert.deepEqual(res.nextConn, adminState);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:14:57.365Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791297365",
    "title": "Multi-Tenant Role Isolation Separation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine/OpenViking",
    "source_uri": "https://github.com/volcengine/OpenViking",
    "source_version": "HEAD",
    "content_hash": "0589db6abe69f27059d66502a70b874e6683a489056323634ba9ddf4311c7e15"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:14:57.365Z"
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
  "auth_token": "4074cc1fe3e8d1fa382b4e038b46d05e2df2846323cbb0bf16fee823a95e2fd7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
