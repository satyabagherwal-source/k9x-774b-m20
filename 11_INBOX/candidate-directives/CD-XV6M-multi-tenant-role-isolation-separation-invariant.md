# Candidate Directive: [CD-XV6M] Multi-Tenant Role Isolation Separation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:16:13.896Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:16:13.896Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:16:14.110Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791374110",
    "title": "Multi-Tenant Role Isolation Separation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine-openviking-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3c50a9c5a23e86d2093561f3e404e3fc57a124fee2ae2a47c427c6e4bb3e93c7"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:16:14.110Z"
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
  "auth_token": "9000b0a574de3542ba3737a3fd5ed7524c947764527c58d19eb2690998563f1a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
