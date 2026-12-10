# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agentvivekkumar-dontbemichael-learnings Core Invariants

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
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agentvivekkumar-dontbemichael-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T08:39:21.786Z`  
> **Learning ID**: `LEARN-EVO-agentvivekkumar-dontbemichael-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agentvivekkumar-dontbemichael-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agentvivekkumar-dontbemichael-learnings.md`  
> **Source**: github ([https://github.com/agentvivekkumar/dontbemichael](https://github.com/agentvivekkumar/dontbemichael))  
> **Source Version**: `9d77666d`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-10T08:39:01.594Z  
> **Learning ID**: `learn-github-agentvivekkumar-dontbemichael`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): agentvivekkumar/dontbemichael

---

## 1. Executive Forensic Architecture & System Mechanics

`agentvivekkumar/dontbemichael` is an autonomous local-first multi-agent desktop harness engineered on Electron, React, and Node.js. It transforms the Anthropic Claude Code CLI into an orchestrated business operations team overseen by a designated primary orchestrator ("Michael", or a user-configured God Agent) and specialized worker agents (e.g., Finance, Customer Support, Sales, Marketing).

```
                      +-------------------------------------------------------+
                      |                 Electron Host Process                 |
                      |                                                       |
  +-------------------+--------------------+     +----------------------------+---+
  |   Renderer Process (React 18 + xterm)  |     |   Main Process (Node.js Engine)    |
  |                                        |     |                                |
  |  +----------------------------------+  |     |  +--------------------------+  |
  |  | StudioStage / Office Floor View  |  |     |  | HookServer (Unix Socket) |  |
  |  | - Dark desks & clocking-in sync  |  |     |  | - Intercepts hook events |  |
  |  | - Single shared `firstSeen` Map  |  |     |  | - Classifies HITL state  |  |
  |  +-----------------+----------------+  |     |  +------------+-------------+  |
  |                    |                   |     |               |                |
  |  +-----------------v----------------+  |     |  +------------v-------------+  |
  |  | queueDelivery (Drain Engine)     |  | IPC |  | WorkerWakeWatchdog       |  |
  |  | - startWaveHold concurrency gate |<=======>  | - Edge-triggered wake       |  |
  |  | - Acknowledged PTY submission    |  |     |  | - Anti-throttling backstop |  |
  |  | - freshOfficeTime dynamic stamp  |  |     |  | - CLAUDE_WAIT_MAX_MS cap |  |
  |  +-----------------+----------------+  |     |  +------------+-------------+  |
  |                    |                   |     |               |                |
  |  +-----------------v----------------+  |     |  +------------v-------------+  |
  |  | xterm Pool & Latch Layer         |  |     |  | Node-PTY Subprocess Host |  |
  |  | - isTerminalAutomationSafe       |  |     |  | - Spawn via argfiles     |  |
  |  | - hasTerminalDraft detection     |  |     |  | - Git worktree GC gates  |  |
  |  +----------------------------------+  |     |  +--------------------------+  |
  +----------------------------------------+     +--------------------------------+
```

### Critical Subsystem Boundaries & Invariant Contracts

1. **Dual-Loop Delivery & Backstop Architecture (`useHive` vs. `workerWake`)**:
   - The primary queue drain lives in the Renderer (`src/renderer/src/hooks/queueDelivery.ts`), debounced by 200 ms and governed by terminal quiescent states (`QUIESCE_IDLE_MS = 12_000`), boot grace intervals (`BOOT_GRACE_MS = 35_000`), and office opening throttling waves (`START_WINDOW_MS = 10 * 60_000`).
   - Because Chromium throttles background microtasks and `setInterval` timers when the window is occluded or minimized, workers could starve on pending inbox tasks. The Main process executes an out-of-band watchdog (`src/main/workerWake.ts`). It evaluates an immutable `WorkerWakeFacts` snapshot every beat, driving PTY input directly if and only if the agent is genuinely idle, not in a Human-In-The-Loop (HITL) prompt, and has unannounced inbox IDs.

2. **Hook Server Bridge (`src/main/hooks.ts`)**:
   - Instead of scraping raw PTY ANSI sequences, agents are launched with Claude CLI flags pointing `--settings` to a lightweight hook shim (`cth-hook.cjs`).
   - Hooks communicate back to the Main process via a local Unix domain socket (or Windows named pipe). Hook events (`PreToolUse`, `PostToolUse`, `Notification`, `SessionStart`, `UserPromptSubmit`) bypass UI rendering lags, allowing deterministic tool gating, subagent boundary detection, token usage calculation, and circuit breaker activation without race conditions.

3. **Subprocess Spawning & OS-Level Invariant Enforcement (`src/main/hookShell.ts`, `src/main/engineSetup.ts`)**:
   - Windows cmd.exe has a strict 8,191-character command line limit (Win32 `CreateProcess` max length is 32,767 characters). Passing large system prompts or JSON instructions via argv causes fatal OS crashes (`ERROR_FILENAME_EXCED_RANGE` / Win32 Error 206).
   - The engine abstracts instruction delivery through temporary runtime script files and environment variable pointers, bypassing shell interpolation bugs and command-line length boundaries entirely.

---

## 2. Net-New Universal Engineering Rules

### 1. Dual-Loop Quiescence with Monotonic Edge Triggering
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

### 2. Multi-Context Mailbox Boundary and Reply Isolation
**RULE**:
When generating email reply thread metadata or UI display targets across shared accounts or multi-mailbox systems, a reply MUST NOT thread on or reference a message identifier unless the parent message exists within the identical mailbox scope as the sender. Furthermore, UI cards MUST display the verified reply target rather than arbitrary user-specified reply pointers.

**WHY**:
In multi-tenant or shared-role systems, agents often inspect emails across distinct mailboxes (e.g., an invoice received in `billing@domain.com` answered by a member bound to `support@domain.com`). If the system constructs SMTP `In-Reply-To` and `References` headers referencing a `Message-ID` residing on an external or unshared mailbox, three catastrophic failures occur: (1) Outbound SMTP servers reject or flag the mail as spoofed/invalid threading; (2) The external client's email client fails to correlate the conversation; (3) The local UI displays the reply as belonging to an unrelated internal thread, misleading the operator regarding who sees the communication.

**WHEN TO APPLY**:
Apply in any agentic system or mail automation engine processing messages across multiple IMAP/SMTP mailboxes, multi-account routing tables, or cross-teammate delegators.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern extracted from src/shared/mailProposals.ts
export interface ThreadHeaders {
  readonly inReplyTo: string;
  readonly references: readonly string[];
}

export interface MailProposalTarget {
  readonly mailbox: string;
  readonly thread?: ThreadHeaders;
  readonly replyTo?: string;
  readonly answers?: {
    readonly mailbox: string;
    readonly messageId: string;
    readonly label?: string;
  };
}

/**
 * Returns ThreadHeaders ONLY when strict same-mailbox boundaries are preserved.
 * Prevents cross-mailbox threading leaks.
 */
export function approvedThread(
  p: Pick<MailProposalTarget, 'mailbox' | 'thread' | 'replyTo' | 'answers'>
): ThreadHeaders | undefined {
  if (p.thread) {
    return p.thread;
  }
  // INVARIANT: An answers link from another mailbox cannot be threaded onto
  if (p.replyTo || !p.answers?.messageId || p.answers.mailbox !== p.mailbox) {
    return undefined;
  }
  return { 
    inReplyTo: p.answers.messageId, 
    references: [p.answers.messageId] 
  };
}

/**
 * Derives the exact email displayed on UI approval cards.
 * Ensures the human operator sees the TRUE conversational destination.
 */
export function cardReplyEmail(
  p: Pick<MailProposalTarget, 'mailbox' | 'thread' | 'answers'>
): { mailbox: string; messageId: string; label?: string } | null {
  const t = p.thread;
  if (
    p.answers && 
    (!t || t.inReplyTo === p.answers.messageId || t.references.includes(p.answers.messageId))
  ) {
    return p.answers;
  }
  return t?.inReplyTo ? { mailbox: p.mailbox, messageId: t.inReplyTo } : null;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blindly threading across any referenced message ID
export function unsafeApprovedThread(p: any) {
  if (p.answers?.messageId) {
    // CRITICAL FLAW: Ignores whether p.answers.mailbox === p.mailbox!
    // Connects support@ to billing@ conversations, corrupting mail client threads.
    return { inReplyTo: p.answers.messageId, references: [p.answers.messageId] };
  }
  return p.thread;
}
```

**VERIFICATION METHOD**:
Execute an automated unit test supplying a proposal where `p.mailbox = "support@domain.com"` and `p.answers = { mailbox: "billing@domain.com", messageId: "msg-123" }`. Assert `approvedThread(p)` returns `undefined`. Assert `cardReplyEmail(p)` returns `null` or falls back strictly to `t.inReplyTo` matching `p.mailbox`.

---

### 3. Shared Single-Instance Module-Level Ephemeral Latches for UI Desynchronization
**RULE**:
When coordinating transient UI lifecycle states (e.g., initial boot phase, "Clocking in" banners, onboarding spinners) rendered concurrently by independent React components or mounted portals, the timing reference MUST be stored in an exported module-level singleton map and MUST NOT be instantiated as component-local React state or local component refs (`useRef`).

**WHY**:
When transient states rely on `useRef(new Map())` within individual components, independent UI trees (e.g., the top navigation bar, an agent detail panel, and the main stage canvas) record differing start timestamps when they mount or remount. If an agent remains idle, component reloads (or hot-module reloading in dev) reset the component-local timer while leaving the floor-wide timer expired. This leaves orphaned status badges (e.g., "Clocking in…") permanently stuck under an "Idle" status chip.

**WHEN TO APPLY**:
Apply in any React/Electron interface where multiple detached widgets visualize time-bounded transitions of shared background entities.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern extracted from src/renderer/src/hooks/useClockingIn.ts
// and src/renderer/src/shell/PanelChrome.tsx

// Exported module-level singleton map shared across all hook consumers
export const firstSeenClockingIn = new Map<string, number>();
export const CLOCK_IN_CAP_MS = 60_000;

export interface ClockingAgent {
  readonly id: string;
  readonly action?: string;
}

export function evaluateClockingIn(
  agents: ReadonlyArray<ClockingAgent>,
  since: Map<string, number>,
  now: number,
  marker: string
): Set<string> {
  const active = new Set<string>();

  for (const a of agents) {
    if (a.action !== marker) {
      since.delete(a.id);
      continue;
    }
    const seen = since.get(a.id) ?? now;
    since.set(a.id, seen);
    if (now - seen < CLOCK_IN_CAP_MS) {
      active.add(a.id);
    }
  }

  return active;
}

export function useClockingIn(
  agents: ReadonlyArray<ClockingAgent>, 
  overrideMap?: Map<string, number>
): Set<string> {
  const [, setTick] = useState(0);
  const targetMap = overrideMap ?? firstSeenClockingIn;
  const arriving = evaluateClockingIn(agents, targetMap, Date.now(), 'clocking in…');

  useEffect(() => {
    if (arriving.size === 0) return;
    const timer = setInterval(() => setTick((t) => t + 1), 1000);
    return () => clearInterval(timer);
  }, [arriving.size]);

  return arriving;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Instantiating separate timers in each component hook
export function useBuggyClockingIn(agents: Agent[]) {
  // CRITICAL DEFECT: Every component that calls this hook tracks its own separate clock.
  // When an agent panel mounts 10 seconds later, it displays "clocking in" 10 seconds past
  // the office floor, and re-renders reset it indefinitely.
  const localFirstSeen = useRef(new Map<string, number>());
  return evaluateClockingIn(agents, localFirstSeen.current, Date.now(), 'clocking in…');
}
```

**VERIFICATION METHOD**:
Mount two distinct React components (`ComponentA` and `ComponentB`) consuming the hook. Simulate an agent with action `'clocking in…'`. Fast-forward system time by 30 seconds. Unmount and remount `ComponentB`. Verify that both `ComponentA` and `ComponentB` report the exact same time remaining ($30\text{ seconds}$), and both transition to expired simultaneously at $60\text{ seconds}$.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Windows Subprocess Spawning Failure (Win32 Error 206)
- **Context**: Subprocess execution layer during God agent ("Michael") launch on Windows 10/11 (`src/main/workerLaunch.ts`, `src/main/engineSetup.ts`).
- **What Was Expected**: The application should launch Claude Code via `node-pty` with comprehensive system prompts, office rules, and character definitions on all platforms.
- **What Actually Happened**: The app crashed immediately upon boot with:
  `Cannot create process, error code: 206`
  The God agent failed to spawn, preventing the entire application from starting.
- **Evidence in Repo**: GitHub Issues #773, #775, closed December 8, 2026.
- **Root Cause**: On Windows, the Win32 API function `CreateProcessW` enforces an absolute maximum command line length of 32,767 characters. Furthermore, invocations passing through `cmd.exe` are constrained to 8,191 characters. As the project added complex system prompts, business directory rules, and ontology guidelines, the formatted command line passed to `node-pty.spawn()` exceeded these OS limits.
- **Remediation Code Diff**:
```typescript
// - Buggy code / What failed
// Passing entire system prompt inline via CLI arguments
const argv = [
  '--system-prompt', 
  `${michaelRoleInstructions}\n${officeRules}\n${ontologyRules}`
];
return pty.spawn(claudeExe, argv, { env });

// + Fixed pattern / Safe invariant
// Serialize instructions to a dedicated local configuration file and pass pointer
const promptFilePath = join(appDataDir, `agent-${agentId}-instructions.txt`);
writeFileSync(promptFilePath, `${michaelRoleInstructions}\n${officeRules}\n${ontologyRules}`, 'utf8');
const argv = ['--instructions-file', promptFilePath];
return pty.spawn(claudeExe, argv, { env });
```
- **Lesson**: CLI command line arguments MUST NEVER be used as a transport layer for unbounded or growing strings (such as LLM prompts, schemas, or serialized contexts). Operating system limits (Win32 8k/32k, Linux ARG_MAX) are hard boundaries that fail without graceful degradation.

---

### Incident 2: Truncated Tail Buffer Reading in Fast Log Inspection
- **Context**: Transcript inspection watchdog in `src/main/index.ts` (`silentTranscript`).
- **What Was Expected**: When reading the trailing bytes of a running agent's transcript file (`TRANSCRIPT_TAIL_BYTES`), the system should convert only the bytes actually read from disk into a UTF-8 string.
- **What Actually Happened**: If a transcript file was concurrently modified or truncated between the `fstatSync(fd).size` call and the `readSync(fd, buf, ...)` call, `readSync` returned fewer bytes (`got < len`). The unread portion of `buf` contained zeroed (`\x00`) memory, which `buf.toString('utf8')` parsed into a corrupted string containing NUL bytes, crashing subsequent JSONL parsers.
- **Evidence in Repo**: Commit `8c49a274`, `src/main/index.ts:788`.
- **Root Cause**: Ignoring the return value of `fs.readSync()`. Allocating a buffer of size `len` and calling `buf.toString('utf8')` without slicing to the actual bytes populated causes buffer under-read corruption when files change concurrently.
- **Remediation Code Diff**:
```typescript
// - Buggy code: Converted entire buffer, including trailing unwritten bytes
const size = fstatSync(fd).size;
const len = Math.min(size, TRANSCRIPT_TAIL_BYTES);
const buf = Buffer.alloc(len);
readSync(fd, buf, 0, len, size - len);
return transcriptSince(buf.toString('utf8'), since);

// + Fixed pattern: Strictly slice to returned byte count
const size = fstatSync(fd).size;
const len = Math.min(size, TRANSCRIPT_TAIL_BYTES);
const buf = Buffer.alloc(len);
const got = readSync(fd, buf, 0, len, size - len);
return transcriptSince(buf.toString('utf8', 0, got), since);
```
- **Lesson**: The return value of synchronous or asynchronous file read operations (`readSync` / `read`) MUST ALWAYS be captured and used to define the exact slice of data decoded. Never assume `bytesRead === buffer.length`.

---

### Incident 3: Start Wave Hold Starvation via Failed Dispatch State Leaks
- **Context**: Main queue delivery orchestrator (`src/renderer/src/hooks/useHive.ts`).
- **What Was Expected**: During office launch, team members are dispatched in staged waves to avoid hammering Claude API rate limits. If a member's dispatch is blocked by a temporary break, pause, or draft, the member should yield its place and be re-evaluated on the next tick.
- **What Actually Happened**: When a dispatch was attempted, the worker was immediately registered as `letGo` before the dispatch completed. If the dispatch failed or was refused (e.g., due to an active office break or unsent draft), the agent remained recorded in `letGo`, permanently forfeiting its startup sequence slot. The agent remained frozen and unstarted.
- **Evidence in Repo**: Commit `8c49a274`, `src/renderer/src/hooks/useHive.ts:1162`.
- **Root Cause**: Optimistically updating state (`letGo.set(key, now)`) before an asynchronous dispatch operation resolved and proved that the prompt was actually typed into the terminal.
- **Remediation Code Diff**:
```typescript
// - Buggy code: Eagerly marked as let-go before dispatch proof
if (startWaveHold({ ... })) continue;
letGo.set(key, now);
waitingSince.delete(key);
if (!a.isGod) running++;
void dispatch(a.id, a);

// + Fixed pattern: In-flight tracking with Set + deferred mutation on dispatch success
if (startWaveHold({ ... })) continue;
starting.add(key);
if (!a.isGod) running++;
void dispatch(a.id, a).then((r) => {
  if (r.sent) { 
    letGo.set(key, Date.now()); 
    waitingSince.delete(key); 
  }
}, () => { 
  /* not sent: it waits for its place again */ 
}).finally(() => { 
  starting.delete(key); 
});
```
- **Lesson**: Concurrency control state representing work completion MUST NEVER be committed before the underlying asynchronous task acknowledges successful execution. Use intermediate "in-flight" sets with finalization guarantees.

---

### Incident 4: Corrupted Stored Missions Halting App Bootloader
- **Context**: Persistence bootstrapping in `src/main/index.ts` (`bootstrapHiveServices`).
- **What Was Expected**: On startup, default missions (such as hourly ops standups) should be verified and registered. Malformed rows in SQLite or JSON config should be repaired gracefully.
- **What Actually Happened**: If a user had an invalid mission record (e.g., non-string name/prompt or malformed JSON from an earlier crash or manual edit), `ensureDefaultMissions()` crashed during boot before the repair script ran, rendering the entire desktop application unstartable.
- **Evidence in Repo**: Commit `8c49a274`, `src/main/index.ts:2230`, Issue #779.
- **Root Cause**: Inversion of dependency ordering during boot initialization. The loader attempted to read, compare, and merge missions before executing the defensive sanitization/repair pass on the underlying data store.
- **Remediation Code Diff**:
```typescript
// - Buggy code: Default mission validation preceded repair pass
function bootstrapHiveServices(): void {
  migrateBusinessFolder();
  ensureDefaultMissions(); // CRASHES HERE on malformed stored mission
  migrateMissionOwners();  // Repair was buried inside migrateMissionOwners!
  syncMissions();
}

// + Fixed pattern: Decouple and execute repair as first invariant
function bootstrapHiveServices(): void {
  migrateBusinessFolder();
  repairStoredMissions();  // Invariant established: Drops bad rows, sanitizes strings
  ensureDefaultMissions(); // Safe to execute
  migrateMissionOwners();
  syncMissions();
}
```
- **Lesson**: Defensive sanitization, schema migration, and data integrity repair routines MUST execute unconditionally before any domain logic reads or evaluates persistent storage rows.

---

### Incident 5: Git Worktree Squash-Merge GC False Retention
- **Context**: Subprocess git worktree reclamation in `src/main/git.ts` (validated via `scripts/verify-worker-gc.mjs`).
- **What Was Expected**: Ephemeral worker git worktrees created for tasks should be automatically garbage collected (deleted) when their code has been integrated into the `main` branch.
- **What Actually Happened**: Worktrees whose branches were integrated via GitHub or local **squash merges** were never reclaimed and accumulated on disk indefinitely.
- **Evidence in Repo**: `scripts/verify-worker-gc.mjs`, Scenario C.
- **Root Cause**: The original GC test checked solely if the branch was reachable: `git rev-list --count <base>..HEAD === 0`. In a squash merge, a new commit is created on `main` containing all changes, but the original individual commits on the worktree branch are NOT reachable from `base`. Therefore, `rev-list --count` remains $> 0$, causing the engine to believe the work is un-integrated and keeping the directory forever.
- **Remediation Code Diff**:
```typescript
// - Buggy logic: Only checked commit reachability
function gcSafe(wtPath: string, base: string) {
  const status = git(wtPath, 'status', '--porcelain');
  if (status.out.length > 0) return false;
  const rl = git(wtPath, 'rev-list', '--count', `${base}..HEAD`);
  return rl.ok && parseInt(rl.out, 10) === 0; // FAILS ON SQUASH MERGES
}

// + Fixed pattern: Fallback to tree identity check via diff --quiet
function gcSafe(wtPath: string, base: string) {
  const status = git(wtPath, 'status', '--porcelain');
  if (!status.ok || status.out.length > 0) return { gc: false, detail: 'dirty' };
  
  // Fast check: fast-forward or standard merge
  const rl = git(wtPath, 'rev-list', '--count', `${base}..HEAD`);
  if (rl.ok && parseInt(rl.out, 10) === 0) return { gc: true, detail: 'ahead==0' };
  
  // Structural fallback: squash merge check (tree identical despite divergent commits)
  if (gitOkExit(wtPath, 'diff', '--quiet', base, 'HEAD')) {
    return { gc: true, detail: 'tree==base (squash)' };
  }
  
  return { gc: false, detail: 'unintegrated' };
}
```
- **Lesson**: When verifying integration in Git workflows, commit DAG reachability does not account for squash or rebase merges. A tree comparison (`git diff --quiet base HEAD`) is mandatory to verify content convergence when commit graphs diverge.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **PowerShell Quote Escaping**: PowerShell treats Unicode typographic quotation marks (`U+2018` ‘, `U+2019` ’, `U+201A` ‚, `U+201B` ‛) as functional delimiters. In `src/main/hookShell.ts`, when wrapping shell paths, standard ASCII single-quote replacement (`s.replace(/'/g, "''")`) is insufficient. The regex MUST double both ASCII and typographical single quotes:
  ```typescript
  const q = (s: string): string => `'${s.replace(/['\u2018\u2019\u201A\u201B]/g, '$&$&')}'`;
  ```
- **Zero-Value Port Fallbacks**: In network and server port evaluation (`AddMailboxDialog.tsx`), `port: Number(port) || fallback.port` is vulnerable to `0` being coerced to the fallback, but more critically, `NaN` from invalid strings must be strictly checked:
  ```typescript
  const parsedPort = Number.parseInt(portStr, 10);
  const safePort = !Number.isNaN(parsedPort) && parsedPort > 0 && parsed

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
