# Candidate Directive: [CD-P4RJ] Front Matter Entity ID Collisions & Mutation Idempotency

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "f4f74e46",
  "license": "NOASSERTION",
  "timestamp": "2026-12-26T09:23:24.127Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `f4f74e46`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-26T09:23:24.127Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When importing or deserializing entities that declare a persistent client-side identifier (such as a 32-character hexadecimal UUID or hash) from external payloads (front matter, JSON headers, metadata sidecars), the ingest engine **MUST NOT** overwrite an existing entity sharing that identifier unless an explicit overwrite/rebase transaction has been verified. If a conflict occurs, the system **MUST** preserve the existing local entity intact, generate an ephemeral or net-new unique primary key for the incoming payload, and emit an audit warning.

**WHY**:
External import files are untrusted data boundaries. If an importer treats incoming IDs as authoritative primary keys, malicious or accidental identifier collisions cause silent destruction of existing user data (overwriting titles, bodies, and hierarchy placement). Silently ignoring the ID while stripping the front matter leads to data corruption, where incoming metadata is permanently lost while retaining raw markers in the body text.

**WHEN TO APPLY**:
Apply in any data ingestion, import/export layer, file synchronization adapter, or backup restoration engine where external entities carry user-editable or file-defined identifiers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface IngestedEntity {
  id?: string;
  title: string;
  body: string;
  userUpdatedTime: number;
}

interface IngestOptions {
  allowOverwrite: boolean;
}

async function ingestEntityWithCollisionGuard(
  incoming: IngestedEntity,
  db: DatabaseDriver,
  options: IngestOptions
): Promise<{ entityId: string; wasOverwritten: boolean; warning?: string }> {
  const sanitizeId = (id: string | undefined): string | null => {
    return id && /^[a-f0-9]{32}$/i.test(id) ? id.toLowerCase() : null;
  };

  const candidateId = sanitizeId(incoming.id);

  if (candidateId) {
    const existing = await db.findOne('SELECT id FROM items WHERE id = ? LIMIT 1', [candidateId]);

    if (existing) {
      if (!options.allowOverwrite) {
        const newUniqueId = db.generateUuid32();
        await db.insert('items', {
          id: newUniqueId,
          title: incoming.title,
          body: incoming.body,
          updated_time: incoming.userUpdatedTime,
        });

        return {
          entityId: newUniqueId,
          wasOverwritten: false,
          warning: `Entity ID conflict on import (${candidateId}). Reassigned to ${newUniqueId} to prevent accidental overwrite.`,
        };
      }

      await db.update('items', candidateId, {
        title: incoming.title,
        body: incoming.body,
        updated_time: incoming.userUpdatedTime,
      });

      return { entityId: candidateId, wasOverwritten: true };
    }

    // ID is valid and not currently in use; safe to adopt
    await db.insert('items', {
      id: candidateId,
      title: incoming.title,
      body: incoming.body,
      updated_time: incoming.userUpdatedTime,
    });
    return { entityId: candidateId, wasOverwritten: false };
  }

  // No ID declared; generate fresh ID
  const freshId = db.generateUuid32();
  await db.insert('items', {
    id: freshId,
    title: incoming.title,
    body: incoming.body,
    updated_time: incoming.userUpdatedTime,
  });
  return { entityId: freshId, wasOverwritten: false };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blindly upserting based on untrusted external IDs
async function dangerousImport(externalEntity: { id: string; content: string }, db: any) {
  // FATAL: Overwrites existing user notes matching this ID without prompting or checking!
  await db.query(`
    INSERT INTO items (id, content) VALUES (?, ?)
    ON CONFLICT(id) DO UPDATE SET content = excluded.content
  `, [externalEntity.id, externalEntity.content]);
}
```

**VERIFICATION METHOD**:
Run an automated integration test creating a fixture entity with ID `abc...123`. Trigger the import of an external payload possessing the identical ID with `allowOverwrite: false`. Assert that:
1. `db.findOne('items', 'abc...123')` remains unchanged.
2. A second record exists with a distinct ID matching the imported content.
3. The warning output is captured in the import result logger.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:23:24.125Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798277004125",
    "title": "Front Matter Entity ID Collisions & Mutation Idempotency",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "1ad14cc3a5f8d3993acae778c806f1bdaf3c3158f0f033026ba7196929f89c43"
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:23:24.125Z"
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
  "auth_token": "4eb2742549f79eb5e2512f89ae3d246a33bec3bbf7689a3441edeffce6d5ef58"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
