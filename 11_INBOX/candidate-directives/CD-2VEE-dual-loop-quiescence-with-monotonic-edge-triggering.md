# Candidate Directive: [CD-2VEE] Dual-Loop Quiescence with Monotonic Edge Triggering

<!-- PROVENANCE_START
{
  "source_repository": "agentvivekkumar-dontbemichael-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T08:39:21.786Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agentvivekkumar-dontbemichael-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agentvivekkumar-dontbemichael-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T08:39:21.786Z`  
> **Learning ID**: `LEARN-EVO-agentvivekkumar-dontbemichael-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When coordinating terminal automation or subprocess input across an IPC boundary where one scheduler resides in a throttle-prone UI thread (e.g., Chromium Renderer) and the second resides in an unthrottled background runtime (e.g., Node.js Main process), the background scheduler MUST be edge-triggered by discrete message identity sets and MUST enforce a strictly greater boot-grace and hold-window duration than the UI scheduler.

**WHY**:
Chromium aggressively clamps background timers to $\ge 1000\text{ ms}$ or suspends them during window occlusion. If a background watchdog attempts to wake workers using an identical timeout to the UI's wave-hold, a race condition occurs where the background watchdog releases all queued workers simultaneously upon boot, causing CPU saturation, API rate-limit throttling (HTTP 429/529), and clobbering user terminal prompts. Furthermore, without edge-triggering on specific message IDs, the background watchdog will continuously inject "wake" keystrokes into an idle prompt indefinitely.

**WHEN TO APPLY**:
Apply in any hybrid Electron, Tauri, or browser/daemon architecture where user inputs or queued tasks are dispatched into long-lived stateful processes (PTYs, SSH shells, REPLs) that may run in the background.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern extracted from src/main/workerWake.ts
export interface WorkerWakeFacts {
  readonly agentId: string;
  readonly isGod?: boolean;
  readonly ptyId?: string;
  readonly lastOutputAt: number;
  readonly inboxIds: readonly string[];
  readonly autoDeliveryPaused: boolean;
  readonly paused: boolean;
  readonly halted: boolean;
}

export class SafeWorkerWakeWatchdog {
  private readonly announcedInboxIds = new Map<string, Set<string>>();
  private readonly lastNudgeAt = new Map<string, number>();
  private readonly spawnedAt = new Map<string, number>();

  // Renderer holds wave for up to 3 mins; Main watchdog extends hold to 5-15 mins
  // to account for slow window creation and PTY spinup latency.
  public static readonly BOOT_GRACE_MS = 35_000;
  public static readonly OPENING_HOLD_MS = 5 * 60_000;
  public static readonly NUDGE_COOLDOWN_MS = 60_000;
  public static readonly QUIESCENT_IDLE_MS = 12_000;

  constructor(private readonly launchedAt: number = Date.now()) {}

  public decide(facts: readonly WorkerWakeFacts[], now = Date.now()): string[] {
    const toNudge: string[] = [];

    for (const f of facts) {
      if (f.isGod || !f.ptyId || f.autoDeliveryPaused || f.paused || f.halted) {
        continue;
      }

      // Filter empty/whitespace IDs to prevent false wakeups
      const validInboxIds = new Set(f.inboxIds.filter((id) => typeof id === 'string' && id.trim().length > 0));
      
      if (validInboxIds.size === 0) {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:39:21.969Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796891961968",
    "title": "Dual-Loop Quiescence with Monotonic Edge Triggering",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "agentvivekkumar-dontbemichael-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "abccd2d7ccd9d302c710abd424505ff351ce5d30f472c396f1bd9445a07d7626"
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:39:21.969Z"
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
  "auth_token": "1b89596a4891ed4575533787947521898d069daa6dfbc342a1b591da8e2d7d5c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
