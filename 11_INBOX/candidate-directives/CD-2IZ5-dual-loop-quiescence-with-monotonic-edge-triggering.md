# Candidate Directive: [CD-2IZ5] Dual-Loop Quiescence with Monotonic Edge Triggering

<!-- PROVENANCE_START
{
  "source_repository": "agentvivekkumar/dontbemichael",
  "source_url": "https://github.com/agentvivekkumar/dontbemichael",
  "source_version": "9d77666d",
  "license": "MIT",
  "timestamp": "2026-12-10T08:39:05.873Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-agentvivekkumar-dontbemichael",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agentvivekkumar/dontbemichael](https://github.com/agentvivekkumar/dontbemichael) (Revision: `9d77666d`).  
> **License**: MIT | **Timestamp**: `2026-12-10T08:39:05.873Z`  
> **Learning ID**: `learn-github-agentvivekkumar-dontbemichael`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        // Clear history upon total drain: bounds memory and resets edge detection
        this.announcedInboxIds.delete(f.agentId);
        continue;
      }

      // Check Quiescence: PTY must have produced output, but none recently
      if (f.lastOutputAt <= 0 || (now - f.lastOutputAt) < SafeWorkerWakeWatchdog.QUIESCENT_IDLE_MS) {
        continue;
      }

      // Check Boot Grace Window
      const spawned = this.spawnedAt.get(f.ptyId) ?? 0;
      if (spawned > 0 && (now - spawned) < SafeWorkerWakeWatchdog.BOOT_GRACE_MS) {
        continue;
      }

      // Check Opening Wave Hold
      if ((now - this.launchedAt) < SafeWorkerWakeWatchdog.OPENING_HOLD_MS) {
        continue;
      }

      // Cooldown enforcement
      const lastNudge = this.lastNudgeAt.get(f.agentId) ?? 0;
      if ((now - lastNudge) < SafeWorkerWakeWatchdog.NUDGE_COOLDOWN_MS) {
        continue;
      }

      // Edge Trigger Check: Only wake if there are IDs NOT previously announced
      const previouslyAnnounced = this.announcedInboxIds.get(f.agentId);
      const hasNewMail = previouslyAnnounced === undefined || 
        [...validInboxIds].some((id) => !previouslyAnnounced.has(id));

      if (!hasNewMail) {
        continue;
      }

      // Mark announced and register dispatch
      this.announcedInboxIds.set(f.agentId, validInboxIds);
      this.lastNudgeAt.set(f.agentId, now);
      toNudge.push(f.agentId);
    }

    return toNudge;
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Indiscriminate polling without edge-detection and shared timers
setInterval(() => {
  for (const agent of agents) {
    // BUG 1: Continually pushes wake string into prompt on every tick!
    // BUG 2: Uses same timeout as renderer, firing simultaneously during window launch
    if (agent.inbox.length > 0 && Date.now() - agent.lastActive > 3000) {
      agent.pty.write(`You have unread mail: ${agent.inbox.length} messages\n`);
    }
  }
}, 5000);
```

**VERIFICATION METHOD**:
Verify using a deterministic mock-clock harness. Drive `decide()` with identical facts across consecutive ticks without state modification; assert `toNudge` is non-empty on tick 1, and strictly empty on tick 2. Advance time past `NUDGE_COOLDOWN_MS` without adding new IDs; assert `toNudge` remains empty. Add one new ID; assert `toNudge` contains the target ID.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:39:05.870Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796891945870",
    "title": "Dual-Loop Quiescence with Monotonic Edge Triggering",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "agentvivekkumar/dontbemichael",
    "source_uri": "https://github.com/agentvivekkumar/dontbemichael",
    "source_version": "HEAD",
    "content_hash": "f19e7c3138d37d5c24a1e92e20b37df594691babdeadd230677953003256d100"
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:39:05.870Z"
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
  "auth_token": "1bd006bc5e584ec82d85faa4061eb354c30370e50a4d38b3f5f9a1bd923094d4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
