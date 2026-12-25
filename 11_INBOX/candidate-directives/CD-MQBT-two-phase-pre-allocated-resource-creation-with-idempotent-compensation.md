# Candidate Directive: [CD-MQBT] Two-Phase Pre-allocated Resource Creation with Idempotent Compensation

<!-- PROVENANCE_START
{
  "source_repository": "flyhero-antumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:29:50.733Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flyhero-antumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flyhero-antumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:29:50.733Z`  
> **Learning ID**: `LEARN-EVO-flyhero-antumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an orchestration service exposes a resource-creation API that allocates disk space, database records, and background child processes or pipes, the service **MUST** pre-allocate an immutable identifier (UUID) prior to calling upstream initializers, and **MUST** guarantee atomic compensation (rollback of DB records and cleanup of empty scratch workspaces) via an isolated teardown method if process launch or authentication handshake rejects. Upstream processes that fail to confirm a clean stop **MUST NOT** have their tracking records dropped if dropping leaves dangling unmanaged OS processes.

**WHY**:
In asynchronous process orchestration (e.g., launching an external agent CLI or RPC server), creating database records and disk workspaces before the child process signals readiness creates zombie states if initialization fails (e.g., CLI not authenticated, binary missing). If the client caller is an unprivileged plugin or external consumer, failing to rollback leaves empty, orphaned items in the user interface and disk pollution. Conversely, blindly removing records when a process refuses to terminate leads to unmanaged runaway processes.

**WHEN TO APPLY**:
Apply in any system where a software entity controls external OS processes, virtual machines, database records, and local directories simultaneously (daemons, agent orchestrators, workspace managers).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Pattern verified in packages/core/src/conversation-service.ts and packages/core/src/plugin-conversations.ts
import { randomUUID } from 'node:crypto'
import { rmdir } from 'node:fs/promises'
import path from 'node:path'

export class SafeOrchestrationHost {
  async handlePluginCreateConversation(
    manifest: { id: string },
    createParams: ConversationParams
  ): Promise<CreateResult> {
    // 1. Pre-allocate ID so caller scope owns the compensation target
    const id = randomUUID()

    try {
      const created = await this.chats.create(
        createParams.kind,
        createParams.projects,
        createParams.isBypass,
        { ...createParams.options, plugin: manifest.id },
        null,
        id // Pass pre-allocated ID to downstream pipeline
      )
      return { ok: true, conversation: created }
    } catch (error: unknown) {
      // 2. Catch failure and execute compensation with guaranteed non-leaking logger
      await this.chats.discardFailed(id).catch((failure: unknown) => {
        console.error(
          `[core] Failed to rollback orphaned conversation ${id} for plugin ${manifest.id}:`,
          failure
        )
      })
      // 3. Re-throw original domain error to preserve upstream diagnostic context
      throw error
    }
  }
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:50.921Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194590921",
    "title": "Two-Phase Pre-allocated Resource Creation with Idempotent Compensation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flyhero-antumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1a66349f5d7cadee675e890767c302a9cf230f28321035cb610ee7c035b2a5e0"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:50.921Z"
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
  "auth_token": "c8fb213f674e80c0f2b2e833d3fa9b94cc070c2d1067a051fe1850acb085b296"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
