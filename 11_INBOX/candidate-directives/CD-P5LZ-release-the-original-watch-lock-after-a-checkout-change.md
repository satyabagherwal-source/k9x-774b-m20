# Candidate Directive: [CD-P5LZ] release the original watch lock after a checkout change

<!-- PROVENANCE_START
{
  "source_repository": "giancarloerra/SocratiCode",
  "source_url": "https://github.com/giancarloerra/SocratiCode",
  "source_version": "0041db34",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-29T22:18:15.335Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-giancarloerra-socraticode",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [giancarloerra/SocratiCode](https://github.com/giancarloerra/SocratiCode) (Revision: `0041db34`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-29T22:18:15.335Z`  
> **Learning ID**: `learn-github-giancarloerra-socraticode`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/services/watcher.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in giancarloerra/SocratiCode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cea7f41e`: watcher): release the original watch lock after a checkout change. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/services/watcher.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
/** The checkout can change before stop. Release the identity locked at start. */
const subscriptions = new Map<string, AsyncSubscription & { projectId: string }>();
  let projectId: string;
    projectId = projectIdFromPath(resolvedPath);
    await assertNoReclamationBarrier(projectId);
  const lockAcquired = await acquireProjectLock(resolvedPath, "watch", undefined, { reentrant: false, projectId });
    const subscription = {
      projectId,
    await releaseProjectLock(resolvedPath, "watch", projectId);
    await releaseProjectLock(resolvedPath, "watch", subscription.projectId);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
/** Active subscriptions per project path */
const subscriptions = new Map<string, AsyncSubscription>();
    await assertNoReclamationBarrier(projectIdFromPath(resolvedPath));
  const lockAcquired = await acquireProjectLock(resolvedPath, "watch", undefined, { reentrant: false });
    const subscription: AsyncSubscription = {
    await releaseProjectLock(resolvedPath, "watch");
    await releaseProjectLock(resolvedPath, "watch");
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cea7f41e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T22:18:15.333Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798582695333",
    "title": "release the original watch lock after a checkout change",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "giancarloerra/SocratiCode",
    "source_uri": "https://github.com/giancarloerra/SocratiCode",
    "source_version": "HEAD",
    "content_hash": "c5b1a29e4063dfe79b04e1b7d7fa4c59a6e2f05131836839074af25a0f9296d8"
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
        "Harvested/verified timestamp recorded: 2026-12-29T22:18:15.333Z"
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
  "auth_token": "ec928f08963428b1fcb8a7b34e8f0524dbee88d28552760df9ba1d07b6e9dcce"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
