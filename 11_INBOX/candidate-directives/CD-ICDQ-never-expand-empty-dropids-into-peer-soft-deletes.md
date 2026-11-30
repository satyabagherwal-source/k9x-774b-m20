# Candidate Directive: [CD-ICDQ] never expand empty dropIds into peer soft-deletes

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz/opencode-mem",
  "source_url": "https://github.com/tickernelz/opencode-mem",
  "source_version": "d37f14f7",
  "license": "MIT",
  "timestamp": "2026-11-30T20:14:31.982Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tickernelz-opencode-mem",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem) (Revision: `d37f14f7`).  
> **License**: MIT | **Timestamp**: `2026-11-30T20:14:31.982Z`  
> **Learning ID**: `learn-github-tickernelz-opencode-mem`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c32cd621` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T20:14:31.979Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796069671979",
    "title": "never expand empty dropIds into peer soft-deletes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz/opencode-mem",
    "source_uri": "https://github.com/tickernelz/opencode-mem",
    "source_version": "HEAD",
    "content_hash": "f52541a5c4e6d2c154f6cec5b9391ec7b18347e55dd21065d3538d23ab6c131d"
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
        "Harvested/verified timestamp recorded: 2026-11-30T20:14:31.979Z"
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
  "auth_token": "2bcb636c00e8d946878940103ef3670bde03cd23809364c4986e757a1437fb63"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
