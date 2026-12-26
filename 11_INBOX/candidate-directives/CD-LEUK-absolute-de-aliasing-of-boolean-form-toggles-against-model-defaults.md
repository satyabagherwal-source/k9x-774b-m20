# Candidate Directive: [CD-LEUK] Absolute De-aliasing of Boolean Form Toggles Against Model Defaults

<!-- PROVENANCE_START
{
  "source_repository": "appwrite-appwrite-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T08:52:30.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-appwrite-appwrite-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [appwrite-appwrite-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T08:52:30.730Z`  
> **Learning ID**: `LEARN-EVO-appwrite-appwrite-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T08:52:30.955Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798275150955",
    "title": "Absolute De-aliasing of Boolean Form Toggles Against Model Defaults",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "appwrite-appwrite-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e20af16e5eb7dcd028272fe1453ef187a9aa888687b624a46065a3c753e84601"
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
        "Harvested/verified timestamp recorded: 2026-12-26T08:52:30.955Z"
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
  "auth_token": "ff610d50807f7908d4a416bb0f84cbdee14babadebdff6108fe1cf46c89c0e00"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
