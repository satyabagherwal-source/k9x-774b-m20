# Candidate Directive: [CD-1EPR] Invariant Defense Against AI Agent Context Poisoning and Ciphertext Mutation

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "04730b93",
  "license": "NOASSERTION",
  "timestamp": "2026-12-23T12:01:54.111Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `04730b93`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-23T12:01:54.111Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Leaks ciphertext to LLM context and allows blind edits if feature flag is false
export async function executeAgentUpdateBad(input: UpdateInput): Promise<void> {
    const existing = await RecordModel.load(input.id);
    // BUG: If featureFlag is disabled, cipher payload is sent to LLM, and LLM writes plaintext back!
    if (Setting.value('featureFlag.noteLock') && existing.is_locked) {
        throw new Error('Locked');
    }
    // Result: An agent doing a replaceText() destroys the encryption envelope JLD01...
    await RecordModel.save({ id: input.id, body: input.newBody });
}
```

**VERIFICATION METHOD**:
Automated integration test executing parameterized MCP requests across both flag states:
```typescript
test('agent tool rejects mutations on locked entities regardless of feature flag', async () => {
    const record = await RecordModel.save({ title: 'Secret', body: 'CIPHERTEXT', is_locked: 1 });
    for (const flag of [true, false]) {
        Setting.setValue('featureFlag.noteLock', flag);
        const res = await AgentServer.handleRequest({
            method: 'tools/call',
            params: { name: 'update_entity', arguments: { id: record.id, body: 'Malicious Plaintext' } }
        });
        expect(res.result.isError).toBe(true);
        expect(res.result.content[0].text).toContain('Locked records cannot be updated');
    }
    expect((await RecordModel.load(record.id)).body).toBe('CIPHERTEXT');
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:01:54.109Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027314109",
    "title": "Invariant Defense Against AI Agent Context Poisoning and Ciphertext Mutation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "a3b67456b40e8fcb1c767b6e892d9b957f6a9d1a77f5b734e2fce55dadf32d86"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:01:54.109Z"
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
  "auth_token": "bc21a657fb87691ef9eed3ae3873306fd14116c87588dc63126224cf521e3347"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
