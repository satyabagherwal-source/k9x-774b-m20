# Candidate Directive: [CD-3CXS] Monotonic Log Offsets vs. Volatile Entity Keys in Incremental Sync Queues

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T12:03:24.913Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T12:03:24.913Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:03:25.120Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027405120",
    "title": "Monotonic Log Offsets vs. Volatile Entity Keys in Incremental Sync Queues",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d1dc08bd06d1a56b199db0c0caf9c76f8322e6f15b35399b72a8306e159574cc"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:03:25.120Z"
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
  "auth_token": "464ed92135860ddda7b07e03585eac22d015cfd2a126033f7eb8fc4d13ccee35"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
