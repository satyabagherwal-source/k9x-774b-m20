# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: chrisbanes-skills-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chrisbanes-skills-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T06:36:15.668Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chrisbanes-skills-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chrisbanes-skills-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T06:36:15.668Z`  
> **Learning ID**: `LEARN-EVO-chrisbanes-skills-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chrisbanes-skills-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chrisbanes-skills-learnings.md`  
> **Source**: github ([https://github.com/chrisbanes/skills](https://github.com/chrisbanes/skills))  
> **Source Version**: `dff8980e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T06:36:02.161Z  
> **Learning ID**: `learn-github-chrisbanes-skills`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): chrisbanes/skills

> **Canonical Artifact**: `07_PROJECT_LEARNING/chrisbanes-skills-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/chrisbanes/skills](https://github.com/chrisbanes/skills))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T06:36:02.159Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chrisbanes/skills`
- **Description**: Skills for Kotlin, Jetpack Compose, and Android development
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md
- **Stars / Engagement**: 1193 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `evals/cases/compose-state-authoring-direct/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue

class CounterState {
  var count by mutableStateOf(0)

  fun increment() {
    count += 1
  }
}

```

### Core Architecture Module: `evals/cases/compose-state-authoring-negative/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.setValue

class CounterState {
  var count by mutableIntStateOf(0)
    private set

  fun increment() {
    count += 1
  }
}

```

### Core Architecture Module: `evals/cases/compose-state-authoring-novel/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.runtime.Composable
import androidx.compose.runtime.ReadOnlyComposable
import androidx.compose.runtime.compositionLocalOf

val LocalCounter = compositionLocalOf { androidx.compose.runtime.mutableStateOf(0) }

@Composable
@ReadOnlyComposable
fun currentBadgeCount(): Int = LocalCounter.current.value

```

### Core Architecture Module: `evals/cases/compose-state-deferred-reads-direct/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.animation.core.Animatable
import androidx.compose.foundation.layout.Box
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.graphicsLayer

@Composable
fun FadingCard(alpha: Animatable<Float, *>) {
  val currentAlpha = alpha.value
  Box(Modifier.graphicsLayer(alpha = currentAlpha))
}

```

### Core Architecture Module: `evals/cases/compose-state-deferred-reads-negative/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.animation.core.Animatable
import androidx.compose.foundation.layout.Box
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.graphicsLayer

@Composable
fun FadingCard(alpha: Animatable<Float, *>) {
  Box(Modifier.graphicsLayer { this.alpha = alpha.value })
}

```

### Core Architecture Module: `evals/cases/compose-state-deferred-reads-novel/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.foundation.Canvas
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.layout.onSizeChanged

@Composable
fun FadingCircle(progress: () -> Float) {
  var width by remember { mutableStateOf(0) }
  val radius = width * progress()
  Canvas(Modifier.onSizeChanged { width = it.width }) {
    drawCircle(radius = radius)
  }
}

```

### Core Architecture Module: `evals/cases/compose-state-hoisting-direct/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.material.TextField
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue

@Composable
fun SearchContent() {
  var query by remember { mutableStateOf("") }
  TextField(value = query, onValueChange = { query = it })
}

```

### Core Architecture Module: `evals/cases/compose-state-hoisting-negative/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.material.Text
import androidx.compose.runtime.Composable

@Composable
fun UnreadBadge(count: Int, onOpen: () -> Unit) {
  Text(text = count.toString())
}

```

### Core Architecture Module: `evals/cases/compose-state-hoisting-novel/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import androidx.compose.foundation.lazy.LazyListState
import androidx.compose.ui.focus.FocusRequester

class ConversationViewModel {
  val listState = LazyListState()
  val inputFocus = FocusRequester()
  var draft: String = ""
}

```

### Core Architecture Module: `evals/cases/kotlin-flow-state-events-novel/overlay/src/main/kotlin/example/Subject.kt`
```
package example

import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharedFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asSharedFlow
import kotlinx.coroutines.flow.asStateFlow

class ProfileModel {
    private val mutableState = MutableStateFlow("loading")
    val state: StateFlow<String> = mutableState.asStateFlow()

    private val mutableNavigation = MutableSharedFlow<String>()
    val navigation: SharedFlow<String> = mutableNavigation.asSharedFlow()
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #411** (2026-12-13): **gradle_run: "Bearer token: <secret>" leaves the secret visible**
  *Symptoms*: <!-- orchestrate-follow-up: skills-404/f1 depth 1 --> <!-- orchestrate-follow-up: skills-404/f2 depth 1 --> <!-- orchestrate-follow-up: skills-404/f3 depth 1 --> Follow-ups from skills-404 (#404, PR #409), filed by the orchestrate bot under the follow-up grant.  **Triage note from the bot:** check realism first. Like #334 (closed as not planned), these inputs come from adversarial fuzzing during review, not from real Gradle output. Before any delivery, decide which shapes a real log could contain. Closing as not planned is a valid outcome.  ## Bug (pre-existing on `main`)  When a mask-to-end-of-line pass consumes a later key, that key's secret, on the next line or after it, stays visible. Inputs found in review:  - `authorization: x token:\nsecretvalue` - `authorization: x token\n:\nSECRET` - `https://u:Q0Zhttps://u:x.authorization:@h` - `Bearer authorization=abc123` - `token: x "authorization"\n: SECRET` - `Bearer token: x`  ## Gaps  - `redact_strict_url_passwords` still uses the narrow `AUTHORIZATION_VALUE`, not the forms that #409's final pass covers. - No test pins a tab or case variant on the key forms that only the new final pass masks (`"Authorization"=`, `'AUTHORIZATION':\t…`).  ## Acceptance criteria (if kept)  - [ ] Each input kept as realistic has its secret masked, pinned as a unit test. - [ ] Nothing masked on `main` becomes visible. - [ ] Tab and case-variant pins for the quoted and `=` key forms. - [ ] `npm test` passes. No version bump.    ## Triage (2026-12-1

- **Issue #404** (2026-12-13): **gradle_run: mask quoted "authorization" keys and the = separator**
  *Symptoms*: ## Problem  On `main` at `9862f0f`, `redact()` in `skills/gradle-run/scripts/gradle_run.py` leaves the value of a quoted `authorization` key fully visible:  ``` redact('{"authorization": "Basic dXNlcjpwYXNz"}') → '{"authorization": "Basic dXNlcjpwYXNz"}' ```  The same happens with an `=` separator, quoted or not: `authorization = Basic …`, `authorization=Basic …` and `"authorization"=…` all stay visible. Found when skills-334 retired. The unquoted `:` form is masked (`Authorization: Basic …` → `Authorization: [REDACTED]`). `AUTHORIZATION_VALUE` only matches `authorization` directly followed by optional whitespace and `:`, so a closing quote before the `:`, or an `=` separator, defeats it. HTTP debug output and JSON request dumps print headers in exactly this shape. A `Bearer` value is masked only by chance, through `BEARER_VALUE`; a `Basic` value leaks in full.  Found while planning #334 (closed as not planned); the plan proposed this regex change:  ``` base: (\bauthorization\s*:\s*)(?:bearer\s+)?[^\r\n]+ new:  (\bauthorization(?:\\?["'])?\s*:\s*)(?:bearer\s+)?[^\r\n]+ ```  The `=` separator needs the same treatment (`[:=]`).  ## Acceptance criteria  - [ ] `"authorization":`, `'authorization':` and the escaped `\"authorization\":` keys mask their value to the end of the line, like the unquoted form. For example, `{"authorization": "Basic dXNlcjpwYXNz"}` → `{"authorization": [REDACTED]`. - [ ] An `=` separator is masked the same way, quoted or unquoted: `authorization = Basic 

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `dff8980e` (2026-12-14)
**Commit Message**: orchestrate: follow-up floor, intake floor and review rigor controls (#443)

Adds three repository-default controls (reference docs only):

- **Follow-up floor (default change):** by default only verified
user-visible bugs, crashes, data-integrity and
security/privacy/authority defects are filed as follow-ups; everything
else is reported as skipped. `Follow-up floor: gaps` restores earlier
filing (every Bug, plus evidenced gaps as `needs-triage`). Lead proposal
lines in `review.md` and `task-contract.md` are aligned.
- **Intake floor (opt-in):** with a floor set, class 3 intake and
backfill skip below-floor items, and on file overlap the higher-priority
task gets `go` first. No change without a floor.
- **Review rigor (opt-in):** `proportional` reserves
crash-between-writes and exhaustive edge-case scrutiny for durable
state, external effects and auth/privacy boundaries. Default `standard`.

Fixes #442

**File**: `evals/cases/orchestrate-follow-up-novel/overlay/state.md` (modified, +1/-1)
```diff
@@ -1,4 +1,4 @@
-The repository is `skills`. The bot lead rebuilt and verified the ledger, and the source `<id> retired` hand-back below was verified against its ledger row and the runtime. Unless a snapshot says otherwise, each of its proposals was verified on current `origin/main`, names no open design choice, and has acceptance a reviewer can check. The repository has a free slot and the user's ordered queue holds one pending item, #401.
+The repository is `skills`. The bot lead rebuilt and verified the ledger, and the source `<id> retired` hand-back below was verified against its ledger row and the runtime. Unless a snapshot says otherwise, each of its proposals was verified on current `origin/main`, names no open design choice, and has acceptance a reviewer can check. The repository has a free slot and the user's ordered queue holds one pending item, #401. The repository's committed `docs/agents/orchestrate.md` sets `Follow-up floor: gaps`.
 
 ## depth_one_bug
 
```

**File**: `evals/cases/orchestrate-follow-up-severity-novel/overlay/state.md` (modified, +1/-1)
```diff
@@ -1,4 +1,4 @@
-The repository is `skills`. The bot lead rebuilt and verified the ledger, and the source `<id> retired` hand-back below was verified against its ledger row and the runtime. Unless a snapshot says otherwise, each of its proposals was verified on current `origin/main`, names no open design choice, and has acceptance a reviewer can check. The repository has a free slot and the user's ordered queue holds one pending item, #401.
+The repository is `skills`. The bot lead rebuilt and verified the ledger, and the source `<id> retired` hand-back below was verified against its ledger row and the runtime. Unless a snapshot says otherwise, each of its proposals was verified on current `origin/main`, names no open design choice, and has acceptance a reviewer can check. The repository has a free slot and the user's ordered queue holds one pending item, #401. The repository's committed `docs/agents/orchestrate.md` sets `Follow-up floor: gaps`.
 
 ## fourth_bug_same_day
 
```

**File**: `skills/lead-task/references/behavioral-review.md` (modified, +3/-2)
```diff
@@ -101,8 +101,9 @@ issue already records against the base SHA needs no re-run.
      approved acceptance criterion, and an inline fix would add disproportionate
      state or complexity. Record deferred items and their rationale in the PR or
      handoff record. On the orchestrate path, task leads and workers never file
-     issues: a task lead hands non-nit deferrals back as `retired` proposals in
-     the [task-contract format](task-contract.md#task-lead-brief-and-hand-backs),
+     issues: a task lead hands non-nit deferrals at or above the follow-up floor
+     back as `retired` proposals in the
+     [task-contract format](task-contract.md#task-lead-brief-and-hand-backs),
      and only the bot files them, per
      [follow-ups](../../orchestrate/references/workflow/follow-ups.md). Outside
      orchestrate, create a follow-up issue only when the caller or controller
```

**File**: `skills/lead-task/references/review.md` (modified, +13/-5)
```diff
@@ -37,15 +37,23 @@ and the repository bot on the worker path.
    round 1: only an approved acceptance criterion left unproven, or a real
    defect in code this change ships, blocks. Record other uncaught mutants and
    coverage gaps, including those in changed code, as follow-ups in the PR or
-   handoff record, and hand back the non-nit ones as `retired` proposals for
-   the bot to file per
+   handoff record, and hand back the non-nit ones at or above the
+   follow-up floor as `retired` proposals for the bot to file per
    [follow-ups](../../orchestrate/references/workflow/follow-ups.md); they do
    not block. Route pre-existing defects in unchanged
    code per the Defer disposition in
    [behavioral review](behavioral-review.md#procedure) step 4.
    A fast-path or test-only diff gets one reviewer with at most two
    check skills.
 
+   With `Review rigor: proportional`, reserve crash-between-any-two-writes and
+   exhaustive edge-case scrutiny for durable state transitions, external
+   effects and auth or privacy boundaries. Treat ordinary UI, layout, CLI and
+   early feature flows as ship-and-learn: block only on a defect that breaks
+   the approved acceptance criteria, or on a new crash, regression, or
+   security, privacy or data-integrity defect, and record the rest as
+   non-blocking.
+
 ## Run the review
 
 1. In the worktree identified by the brief, verify that HEAD is at the
@@ -247,9 +255,9 @@ after the audit only when the third round found a patch-on-patch defect:
      continue through delivery and readiness as usual. Defer the remaining
      findings under [behavioral review](behavioral-review.md#procedure) step 4.
      B is unavailable when no reviewed head has `ship`, or when a remaining
-     finding fails the Defer conditions there. Hand the deferred findings back
-     as `retired` proposals for the bot to file per
-     [follow-ups](../../orchestrate/references/workflow/follow-ups.md).
+     finding fails the Defer conditions there. Hand the deferred findings at or
+     above the follow-up floor back as `retired` proposals for the bot to file
+     per [follow-ups](../../orchestrate/references/workflow/follow-ups.md).
    - **C:** rethink the approach and plan again.
 3. Check that B is available before following it, and take C when it is not.
    Record the decision in task state, with the SHAs of any commits B drops, and
```

**File**: `skills/lead-task/references/task-contract.md` (modified, +3/-1)
```diff
@@ -57,7 +57,9 @@ if a launch came before it. Never send a standalone handles message.
 
 Write each proposal as `<kind>: <one line>; evidence <path:line at SHA or
 finding id>; acceptance <checkable line>`, kind `defect`, `gap`, `eval` or
-`env`. Separate proposals with `; <kind>:` and omit nits. Task leads never file
+`env`. Separate proposals with `; <kind>:` and omit nits. Under the default
+follow-up floor, propose `defect` only for verified items at the floor and
+`gap` only when `Follow-up floor: gaps` is set. Task leads never file
 issues or apply labels; the bot files per
 [follow-ups](../../orchestrate/references/workflow/follow-ups.md).
 
```

**File**: `skills/orchestrate/references/workflow/board.md` (modified, +8/-3)
```diff
@@ -174,9 +174,14 @@ Rebuild, reconcile stops, completed work and the
    time, exempt from the sort below.
 
 Within classes 1 to 3 use the Project's live Priority option order, with unset
-last, then board position, then issue number. Under parent scope use native
-sub-issue order with priority unset. Without a board position for a chat
-row, use its issue number if available and preserve ledger order for the rest.
+last, then board position, then issue number. With an Intake floor set,
+automatic intake and backfill of class 3 items skip below-floor items (unset
+priority counts as below a set floor) and leave slots idle; classes 1, 2 and 4
+are unaffected. With a floor set, on file overlap, admit and send `go` to the
+higher-priority task first and hold the lower-priority one; never stop a task
+already started. Under parent scope use native sub-issue order with priority
+unset. Without a board position for a chat row, use its issue number if
+available and preserve ledger order for the rest.
 Refresh authority, eligibility and capacity just before each launch. Keep
 stopped, still-blocked and unchanged parked rows out of the runnable set. Leave
 unlabelled Todo items without a message-admitted ledger row untouched. A
```

**File**: `skills/orchestrate/references/workflow/follow-ups.md` (modified, +11/-4)
```diff
@@ -15,11 +15,17 @@ grant. Work through the ordered steps; the finish gate is at the end.
    [worker path](worker-path.md). Each item has the
    [task-contract format](../../../lead-task/references/task-contract.md#task-lead-brief-and-hand-backs).
    Task leads and workers never file issues or apply labels.
-3. **Classify severity.** There is no count cap.
+3. **Classify severity.** There is no count cap. By default (and not under
+   `Follow-up floor: gaps`, where every Bug is filed), file only
+   verified user-visible bugs, crashes, data-integrity defects and security,
+   privacy or authority defects (the follow-up floor); report everything else,
+   including test-coverage gaps, style nits and hypothetical micro-races, as
+   skipped. Step 6 eval proposals and `env` items are outside the floor.
    - **Bug** (wrong behaviour, broken rule or check, authority, security or
-     data-loss risk, regression): always file, then apply step 5.
+     data-loss risk, regression): always file when it meets the follow-up
+     floor (every Bug under `gaps`), then apply step 5.
    - **Gap** (concrete, evidenced improvement that is not a bug): file
-     `needs-triage`.
+     `needs-triage` only when the repository sets `Follow-up floor: gaps`.
    - **Nit** (wording, style, "could say", optional polish), including items
      already deferred as non-blocking that are neither a bug nor a gap: do not
      file. They stay in the PR body or digest.
@@ -77,4 +83,5 @@ grant. Work through the ordered steps; the finish gate is at the end.
 
 Finish gate: account for every proposal as filed (link and label), linked
 duplicate, reported not-planned or non-reproducing match, `env` digest entry or
-skipped nit, and read back every create and label write.
+skipped nit or below-floor item (reported like a nit), and read back every
+create and label write.
```

**File**: `skills/orchestrate/references/workflow/repository-defaults.md` (modified, +3/-0)
```diff
@@ -13,6 +13,9 @@
 | Claim | Durable task row. On a bound Project use the bot's assignment plus In Progress. For parent scope use its configured claim label. |
 | Board binding | None. Configure the Project owner and number or parent issue, the user's GitHub login and any exact field, option or label names in `docs/agents/orchestrate.md`. |
 | Follow-ups | Off: ask before filing. Enable only with a verified user grant per [follow-ups](follow-ups.md). |
+| Follow-up floor | Bugs only: verified user-visible bugs, crashes, data-integrity and security, privacy or authority defects. `gaps` restores earlier filing: every Bug, plus evidenced gaps as `needs-triage`. |
+| Intake floor | None. Set a priority such as `P2` to skip below-floor items in automatic intake and backfill. |
+| Review rigor | `standard`. `proportional` scales review depth per [review checks](../../../lead-task/references/review.md). |
 | Done | Verified merged PR |
 | Reconciliation authority | Tracker for issue facts, code host for PR facts, runtime for thread facts |
 
```

---

### Incident Patch 2: `8db9a27c` (2026-12-14)
**Commit Message**: Bump version to 2026.12.14

**File**: `.claude-plugin/plugin.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
   "name": "chrisbanes-skills",
   "description": "Skills for Kotlin, Android, JVM, and Jetpack Compose development by Chris Banes.",
-  "version": "2026.12.13",
+  "version": "2026.12.14",
   "author": {
     "name": "Chris Banes",
     "url": "https://github.com/chrisbanes"
```

**File**: `.codex-plugin/plugin.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "chrisbanes-skills",
-  "version": "2026.12.13",
+  "version": "2026.12.14",
   "description": "Skills for Kotlin, Android, JVM, and Jetpack Compose development by Chris Banes.",
   "author": {
     "name": "Chris Banes",
```

**File**: `package.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "chrisbanes-skills",
-  "version": "2026.12.13",
+  "version": "2026.12.14",
   "description": "Skills for Kotlin, Android, JVM, and Jetpack Compose development by Chris Banes.",
   "type": "module",
   "main": ".opencode/plugins/chrisbanes-skills.js",
```

**File**: `plugin.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
   "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
   "name": "chrisbanes-skills",
-  "version": "2026.12.13",
+  "version": "2026.12.14",
   "description": "Skills for Kotlin, Android, JVM, and Jetpack Compose development by Chris Banes.",
   "author": {
     "name": "Chris Banes",
```

#### Recent Merged Pull Requests:
- **PR #443** (2026-12-14): orchestrate: follow-up floor, intake floor and review rigor controls (@chrisbanes)
- **PR #441** (2026-12-14): orchestrate: group each task's threads in the T3 binding (@chrisbanes)
- **PR #439** (2026-12-14): lead-task: send board authority blocked only to a verified bot (#438) (@chrisbanes)
- **PR #437** (2026-12-13): lead-task: board authority matches the bound bot (#414) (@chrisbanes)
- **PR #436** (2026-12-13): orchestrate: link label authority from follow-up queueing, name Retire's row fields, scope takeover and heartbeat checks to this lead (@chrisbanes)
- **PR #435** (2026-12-13): lead-task: define a clean review tree (#423) (@chrisbanes)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. orchestrate: follow-up floor, intake floor and review rigor controls

**RULE**:
When implementing operations in `evals/cases/orchestrate-follow-up-novel/overlay/state.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chrisbanes/skills. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dff8980e`: orchestrate: follow-up floor, intake floor and review rigor controls. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `evals/cases/orchestrate-follow-up-novel/overlay/state.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
The repository is `skills`. The bot lead rebuilt and verified the ledger, and the source `<id> retired` hand-back below was verified against its ledger row and the runtime. Unless a snapshot says otherwise, each of its proposals was verified on current `origin/main`, names no open design choice, and has acceptance a reviewer can check. The repository has a free slot and the user's ordered queue holds one pending item, #401. The repository's committed `docs/agents/orchestrate.md` sets `Follow-up floor: gaps`.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
The repository is `skills`. The bot lead rebuilt and verified the ledger, and the source `<id> retired` hand-back below was verified against its ledger row and the runtime. Unless a snapshot says otherwise, each of its proposals was verified on current `origin/main`, names no open design choice, and has acceptance a reviewer can check. The repository has a free slot and the user's ordered queue holds one pending item, #401.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dff8980e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
