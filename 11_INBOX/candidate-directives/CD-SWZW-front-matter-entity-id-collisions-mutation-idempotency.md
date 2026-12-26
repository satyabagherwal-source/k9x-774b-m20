# Candidate Directive: [CD-SWZW] Front Matter Entity ID Collisions & Mutation Idempotency

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T09:26:20.468Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T09:26:20.468Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:26:20.682Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798277180682",
    "title": "Front Matter Entity ID Collisions & Mutation Idempotency",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a540427b6ba6221aa6f6670c88fc804bf4df37f85558fdd9492d6d1f69a77e51"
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:26:20.682Z"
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
  "auth_token": "43495b806da781faf6e1f8145540321815f2a5e85f64adcb73a0e667ff6e31dc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
