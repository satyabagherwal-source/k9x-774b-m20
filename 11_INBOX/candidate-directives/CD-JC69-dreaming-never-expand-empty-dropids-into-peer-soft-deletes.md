# Candidate Directive: [CD-JC69] dreaming): never expand empty dropIds into peer soft-deletes

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz-opencode-mem-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T20:15:18.161Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tickernelz-opencode-mem-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz-opencode-mem-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T20:15:18.161Z`  
> **Learning ID**: `LEARN-EVO-tickernelz-opencode-mem-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/services/dreaming-service.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tickernelz/opencode-mem. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c32cd621`: dreaming): never expand empty dropIds into peer soft-deletes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/services/dreaming-service.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
/**
 * Resolve explicit soft-delete targets for a dreaming merge/update/supersede.
 * Empty, omitted, or entirely invalid dropIds never expand to "everyone else".
 * Returns null when there is nothing safe to drop (caller must skip mutation).
 */
export function resolveDreamingDropIds(
  memberIds: Set<string>,
  keepId: string,
  dropIds: string[] | undefined
): string[] | null {
  const resolved = (dropIds || [])
    .filter((id) => memberIds.has(id) && id !== keepId)
    .filter((id, idx, arr) => arr.indexOf(id) === idx);
  return resolved.length > 0 ? resolved : null;
}

- keepId must be one of the input ids. dropIds must explicitly list every id to soft-delete (never empty for merge/update/supersede).
- Use "keep" when memories are only loosely related, or when you cannot name specific dropIds.
          // Never invent drop targets: empty/omitted/invalid dropIds skip the group
          // instead of soft-deleting every peer (issue #530).
          const finalDrop = resolveDreamingDropIds(memberIds, keepId, decision.dropIds);
          if (!finalDrop) {
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
- keepId must be one of the input ids. dropIds lists every other id when merging/updating/superseding.
- Use "keep" when memories are only loosely related.
          const dropIds = (decision.dropIds || [])
            .filter((id) => memberIds.has(id) && id !== keepId)
            .filter((id, idx, arr) => arr.indexOf(id) === idx);
          const finalDrop =
            dropIds.length > 0 ? dropIds : [...memberIds].filter((id) => id !== keepId);
          if (finalDrop.length === 0) {
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T20:15:18.368Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796069718368",
    "title": "dreaming): never expand empty dropIds into peer soft-deletes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz-opencode-mem-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "eb7f76771661feb1d99891f3069876924c79666550bccd42a54c27c99ec01438"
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
        "Harvested/verified timestamp recorded: 2026-11-30T20:15:18.368Z"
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
  "auth_token": "e315cccd8c9e5ccd3f77f369934404c4251c968e58c19bbedb7cb9bec76224b5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
