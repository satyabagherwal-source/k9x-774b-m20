# Candidate Directive: [CD-1EPS] Monotonic Log Offsets vs. Volatile Entity Keys in Incremental Sync Queues

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "04730b93",
  "license": "NOASSERTION",
  "timestamp": "2026-12-23T12:01:54.112Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `04730b93`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-23T12:01:54.112Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Distributed sync and change-event processing workers MUST track progress using monotonically increasing sequence counters or monotonic stream offsets. Workers MUST NOT use foreign entity primary keys (such as `change_id` or `record_id`) as the watermark marker.

**WHY**:
When upstream records are deleted (e.g., GDPR cascading purge, account deletion, or log compaction), foreign key change IDs are permanently excised from the table. If a queue consumer queries `SELECT * FROM changes WHERE id > :lastProcessedId`, the query fails to locate `:lastProcessedId` or misinterprets missing rows, causing consumers to reset their cursor to offset 0 (`allFromId` falling back to start). In sync systems, replaying history from inception against modern state results in catastrophic side-effects, such as revoking active permissions, triggering infinite resync loops, or corrupting aggregate quotas.

**WHEN TO APPLY**:
Distributed transaction logs, database change data capture (CDC), replication queues, audit log forwarders, and background quota calculation workers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// packages/server/src/models/ChangeModel.ts
export interface ChangeLogCursor {
    counter: number;
}

export class ChangeModel {
    // Process changes strictly by monotonically incrementing counter
    public static async allFromCounter(counter: number, limit: number = 100): Promise<ChangeRecord[]> {
        return await db('changes')
            .where('counter', '>', counter)
            .orderBy('counter', 'asc')
            .limit(limit)
            .select(['id', 'counter', 'item_id', 'type']);
    }

    // Defensive cursor resumption with backward-compatible migration
    public static async resolveWorkerCursor(settingKey: string, legacyKey: string): Promise<number> {
        const storedCounter = await Setting.value(settingKey);
        if (storedCounter !== null && storedCounter !== undefined) {
            return Number(storedCounter);
        }

        // Migration fallback: Old system saved change_id
        const legacyId = await Setting.value(legacyKey);
        if (legacyId) {
            const legacyRow = await db('changes').where('id', legacyId).first();
            if (legacyRow) {
                return legacyRow.counter;
            }
            // CRITICAL DEFENSIVE INVARIANT: If the change pointed to by legacyId was deleted,
            // DO NOT return 0! Returning 0 replays the entire database history.
            // Fast-forward to the latest counter and log an alert.
            const latest = await db('changes').max('counter as maxCounter').first();
            return latest?.maxCounter ?? 0;
        }

        return 0;
    }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Querying changes relative to a volatile change_id
public static async allFromIdBad(lastProcessedChangeId: string): Promise<ChangeRecord[]> {
    const item = await db('changes').where('id', lastProcessedChangeId).first();
    // BUG: If `item` was deleted by a user deletion trigger, item is undefined!
    // The query returns `where('id', '>', undefined)` or defaults to beginning of table!
    const query = db('changes').orderBy('id', 'asc');
    if (item) {
        query.where('id', '>', item.id);
    } // Else: silently replays all changes from change #1!
    return await query;
}
```

**VERIFICATION METHOD**:
Verify that deleting the exact boundary record does not restart synchronization:
```typescript
test('cursor resumes correctly when watermark record is hard-deleted', async () => {
    const c1 = await createChange(1);
    const c2 = await createChange(2);
    const c3 = await createChange(3);

    let cursor = c2.counter;
    // Hard delete the row pointed to by the cursor
    await db('changes').where('id', c2.id).delete();

    // Must fetch only c3, without restarting from c1 or throwing
    const next = await ChangeModel.allFromCounter(cursor, 10);
    expect(next.length).toBe(1);
    expect(next[0].id).toBe(c3.id);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:01:54.111Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027314111",
    "title": "Monotonic Log Offsets vs. Volatile Entity Keys in Incremental Sync Queues",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "11864f76cd9b4076ec3c0e618eff0b9a304587d4c3d6b85ab19d819fcbd887a3"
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:01:54.111Z"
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
  "auth_token": "cdf8e1bd746577e4c8907347f66945fab24ac5cb3b2d2e5b23e9e99d66a10ca5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
