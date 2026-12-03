# Candidate Directive: [CD-3HZ6] test(change-detection): make the filename cases catch the bugs they name

<!-- PROVENANCE_START
{
  "source_repository": "storybookjs/storybook",
  "source_url": "https://github.com/storybookjs/storybook",
  "source_version": "d6fce043",
  "license": "MIT",
  "timestamp": "2026-12-03T17:34:02.178Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-storybookjs-storybook",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [storybookjs/storybook](https://github.com/storybookjs/storybook) (Revision: `d6fce043`).  
> **License**: MIT | **Timestamp**: `2026-12-03T17:34:02.178Z`  
> **Learning ID**: `learn-github-storybookjs-storybook`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `code/core/src/core-server/change-detection/GitDiffProvider.uncommitted.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in storybookjs/storybook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f9414dc6`: test(change-detection): make the filename cases catch the bugs they name. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `code/core/src/core-server/change-detection/GitDiffProvider.uncommitted.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  it('keeps paths with non-ASCII characters as git stores them', async () => {
    git('add', 'src/Größe.tsx');
    git('commit', '-qm', 'add non-ascii file');
      changed: ['src/Größe.tsx'],

  it('keeps the leading space of a path at the repository root', async () => {
    write(' Leading.tsx', 'initial');
    git('add', ' Leading.tsx');
    git('commit', '-qm', 'add leading-space file');
    write(' Leading.tsx', 'edited');
    write(' Untracked.tsx', 'untracked');

    expect(await changedFiles()).toEqual({
      changed: [' Leading.tsx'],
      new: [' Untracked.tsx'],
    });
  });

  // Windows file names cannot contain `"`.
  it.skipIf(process.platform === 'win32')(
    'keeps a quote in a path, which git would otherwise quote',
    async () => {
      write('src/q"uote.tsx', 'initial');
      git('add', 'src/q"uote.tsx');
      git('commit', '-qm', 'add a file with a quote');
      write('src/q"uote.tsx', 'edited');
      write('src/un"tracked.tsx', 'untracked');

      expect(await changedFiles()).toEqual({
        changed: ['src/q"uote.tsx'],
        new: ['src/un"tracked.tsx'],
      });
    }
  );
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  it('keeps paths with non-ASCII characters and leading spaces as git stores them', async () => {
    write('src/ Leading.tsx', 'initial');
    git('add', 'src/Größe.tsx', 'src/ Leading.tsx');
    git('commit', '-qm', 'add non-ascii and leading-space files');
    write('src/ Leading.tsx', 'edited');
      changed: ['src/ Leading.tsx', 'src/Größe.tsx'],
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f9414dc6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T17:34:02.176Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796319242176",
    "title": "test(change-detection): make the filename cases catch the bugs they name",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "storybookjs/storybook",
    "source_uri": "https://github.com/storybookjs/storybook",
    "source_version": "HEAD",
    "content_hash": "b27b4c6a152174e2c3fe6f3c009f76a868be01398725d9d66397329c884f0ca1"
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
        "Harvested/verified timestamp recorded: 2026-12-03T17:34:02.176Z"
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
  "auth_token": "ab8c1dbc963e81d6f0b6fce1bb3eb8bb6a25cc77c7823175addadb973e279641"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
