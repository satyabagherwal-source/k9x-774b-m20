# Candidate Directive: [CD-3CXR] Invariant Defense Against AI Agent Context Poisoning and Ciphertext Mutation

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When exposing encrypted or access-controlled entities to autonomous agent tool harnesses (MCP, Function Calling), the system MUST redact locked/encrypted bodies to opaque constant sentinels at the data ingestion boundary, and MUST unconditionally reject write operations on locked records—regardless of whether runtime security feature flags are toggled on or off.

**WHY**:
LLMs treat raw ciphertext blocks (`JLD01...`) as random tokens, resulting in hallucinations, prompt context blowouts, or disastrous partial edits (e.g., regex substitutions or append operations). When an LLM executes a targeted search or batch read, searching against raw ciphertext leaks cryptographic metadata. Furthermore, relying on runtime UI feature flags (`featureFlag.noteLock`) to enforce edit protection allows headless agent sessions or misconfigured CLI runtimes to overwrite encrypted blobs with plaintext strings, corrupting user data permanently.

**WHEN TO APPLY**:
Apply across all agent tool executors, Model Context Protocol servers, RAG ingestion pipelines, and REST APIs exposing encrypted-at-rest or synchronized records.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// packages/lib/services/ai/tools/utils/loadNoteForReading.ts & updateNote.ts
export const lockedNoteBodyPlaceholder = '[Locked Note: Decryption Required]';

export async function loadEntityForAgent(id: string): Promise<AgentEntityPayload | null> {
    const record = await RecordModel.load(id);
    if (!record || record.is_conflict || (record.deleted_time && record.deleted_time > 0)) {
        return null;
    }

    // Invariant: Read-masking checks feature flag; if enabled, shield ciphertext completely
    const isLocked = isLockingEnabled() && Boolean(record.is_locked);

    return {
        metadata: {
            id: record.id,
            title: record.title,
            updated_time: record.updated_time,
        },
        // Sentinel replaces ciphertext to prevent LLM context pollution
        body: isLocked ? lockedNoteBodyPlaceholder : (record.body ?? ''),
        isLocked,
    };
}

export async function executeAgentUpdate(input: UpdateInput): Promise<void> {
    const existing = await RecordModel.load(input.id);
    if (!existing || existing.is_conflict || (existing.deleted_time && existing.deleted_time > 0)) {
        throw new ToolError(`Record not found: ${input.id}`);
    }

    // CRITICAL: Unconditional rejection regardless of user-space feature flag toggles.
    // Partial agent replacements (patching, search-and-replace) destroy encrypted payloads.
    if (existing.is_locked) {
        throw new ToolError('Locked records cannot be updated by automated agents.');
    }

    await RecordModel.save({ id: input.id, body: input.newBody });
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:03:25.118Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027405118",
    "title": "Invariant Defense Against AI Agent Context Poisoning and Ciphertext Mutation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "63f59d0b28682c2deeb8c39180cb0d92f6c2f1724c07fa43338fef30ba16b590"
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:03:25.118Z"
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
  "auth_token": "07e2fd0a1451fa7afb6db6b866593038c90bcbed3846bfbbab95eb5b9691af5a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
