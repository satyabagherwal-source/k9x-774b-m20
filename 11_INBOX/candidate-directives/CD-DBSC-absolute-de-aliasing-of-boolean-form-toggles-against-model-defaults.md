# Candidate Directive: [CD-DBSC] Absolute De-aliasing of Boolean Form Toggles Against Model Defaults

<!-- PROVENANCE_START
{
  "source_repository": "appwrite/appwrite",
  "source_url": "https://github.com/appwrite/appwrite",
  "source_version": "c53dfd56",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-26T08:46:13.740Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-appwrite-appwrite",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [appwrite/appwrite](https://github.com/appwrite/appwrite) (Revision: `c53dfd56`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-26T08:46:13.740Z`  
> **Learning ID**: `learn-github-appwrite-appwrite`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:  
UI configuration form fields that map directly to access control lists (ACL) or security roles MUST NOT evaluate `false` or "disabled" states as a fallback to underlying schema defaults. An explicit user selection of `false` (e.g., `isPublic === false`) MUST unconditionally resolve to an empty set (`[]`) or a restricted explicit role, rather than falling back to `template.permissions || []`.

**WHY**:  
When templates, blueprints, or preset records contain default permissive access controls (e.g., `'permissions' => ['any']`), a ternary condition such as:  
`isPublic ? ['any'] : (template.permissions?.length ? template.permissions : [])`  
leads to catastrophic authorization bypass. Turning the "Public" toggle off evaluates the falsy branch, which falls back to the template’s default `['any']`. The resulting entity remains publicly readable/executable across the network despite the user explicitly toggling the switch off.

**WHEN TO APPLY**:  
Any front-end client, dashboard, CLI, or API gateway converting toggle states into backend permission sets, IAM roles, or execution scopes.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface PermissionModel {
  isPublic: boolean
  templateFallback?: string[]
}

/**
 * Derives explicit ACL permissions without allowing template defaults
 * to contaminate an explicitly toggled "private" state.
 */
export function deriveExecutionPermissions(config: PermissionModel): string[] {
  // If the toggle is explicitly OFF, the permission MUST be strictly private ([]).
  // The template permissions should ONLY seed the INITIAL form state, never the evaluated toggle result.
  if (!config.isPublic) {
    return []
  }

  return ['any']
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Falling back to template defaults when toggle is disabled
export function deriveBuggyPermissions(isPublic: boolean, template: { permissions?: string[] }): string[] {
  // CRITICAL DEFECT: If template.permissions contains ['any'], 
  // turning isPublic to false STILL RETURNS ['any']!
  return isPublic 
    ? ['any'] 
    : template.permissions?.length 
      ? template.permissions 
      : []
}
```

**VERIFICATION METHOD**:  
Run a Jest / Vitest unit test suite asserting permission resolution across truth tables:
```typescript
test('deriveExecutionPermissions enforces private mode regardless of template permissions', () => {
  const result = deriveExecutionPermissions({ isPublic: false, templateFallback: ['any'] });
  expect(result).toEqual([]);
  expect(result).not.toContain('any');
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T08:46:13.740Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798274773740",
    "title": "Absolute De-aliasing of Boolean Form Toggles Against Model Defaults",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "appwrite/appwrite",
    "source_uri": "https://github.com/appwrite/appwrite",
    "source_version": "HEAD",
    "content_hash": "474812957a787de8e840ae410a799df852ff5dd5eaf4d389888536b78961f160"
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
        "Harvested/verified timestamp recorded: 2026-12-26T08:46:13.740Z"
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
  "auth_token": "281e703c5216df7da8ba567a85d71d185cafcc4c7be7458f3404a25fa3b3aa69"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
