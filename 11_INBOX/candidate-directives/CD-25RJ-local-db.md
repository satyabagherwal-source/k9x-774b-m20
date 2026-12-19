# Candidate Directive: [CD-25RJ] local-db): 加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T12:51:47.297Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T12:51:47.297Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T12:51:47.501Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797684707501",
    "title": "local-db): 加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "makecindy-cindy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a5088c28a3b5dde82690c30dad2754dd09086a139ffdf5ea0270ddf88781a467"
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
        "Harvested/verified timestamp recorded: 2026-12-19T12:51:47.502Z"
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
  "auth_token": "12338468185879b75e02ca49113c2c392e7535948a2e257092e25ee508b2e60a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
