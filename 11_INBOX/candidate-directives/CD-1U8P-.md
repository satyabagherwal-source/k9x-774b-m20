# Candidate Directive: [CD-1U8P] 加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全

<!-- PROVENANCE_START
{
  "source_repository": "makecindy/cindy",
  "source_url": "https://github.com/makecindy/cindy",
  "source_version": "15ad14bd",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T12:51:32.569Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-makecindy-cindy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy/cindy](https://github.com/makecindy/cindy) (Revision: `15ad14bd`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T12:51:32.569Z`  
> **Learning ID**: `learn-github-makecindy-cindy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/desktop/src/main/companion-cloud/__tests__/hotWindowPrune.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c43f18df`: local-db): 加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/main/companion-cloud/__tests__/hotWindowPrune.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    CREATE TABLE bot_session_links (
      id TEXT PRIMARY KEY,
      session_id TEXT NOT NULL,
      bot_id TEXT NOT NULL,
      role TEXT NOT NULL,
      route_key TEXT,
      archived_at INTEGER
    );
    seedMessage(db, { id: 'keep-media-ref', clientId: 'cid-keep-media-ref', sessionId: 's1', role: 'user', content: 'message with media ref', createdAt: 69 * DAY_MS });
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-1', 'h1', 'message', 'keep-media-ref', 1)").run();
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-2', 'h2', 'message', 'cid-keep-media-ref', 1)").run();
      [1, 1, false],
      'keep-media-ref',
    expect(db.prepare('SELECT id FROM media_refs ORDER BY id ASC').all()).toEqual([
      { id: 'mr-1' },
      { id: 'mr-2' },
      { id: 'mr-keep' },
    ]);
             VALUES
               ('s-worker', 'Cindy', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10),
               ('s-other', 'Other', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10)`,
          for (let i = 0; i < 6; i += 1) {
            seedDb.prepare(
              `INSERT INTO messages
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-1', 'h1', 'message', 'del-user', 1)").run();
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-2', 'h2', 'message', 'cid-del-user', 1)").run();
      [1, 0, false],
    expect(db.prepare('SELECT id FROM media_refs').all()).toEqual([{ id: 'mr-keep' }]);
             VALUES ('s-worker', 'Cindy', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10)`,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c43f18df` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T12:51:32.567Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797684692567",
    "title": "加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "makecindy/cindy",
    "source_uri": "https://github.com/makecindy/cindy",
    "source_version": "HEAD",
    "content_hash": "f3b51e09ef6d1042694990a8381cc92b04a17e32d9708ea0f252325a392f9ee7"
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
        "Harvested/verified timestamp recorded: 2026-12-19T12:51:32.567Z"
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
  "auth_token": "c3678af429778660721d5172ceef898640f5c8d5ededd05b6a2ea86b9b7959bc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
