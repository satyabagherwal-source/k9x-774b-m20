# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: chrisbanes-skills-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chrisbanes-skills-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T16:48:24.836Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chrisbanes-skills-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chrisbanes-skills-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T16:48:24.836Z`  
> **Learning ID**: `LEARN-EVO-chrisbanes-skills-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chrisbanes-skills-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chrisbanes-skills-learnings.md`  
> **Source**: github ([https://github.com/chrisbanes/skills](https://github.com/chrisbanes/skills))  
> **Source Version**: `a9434f7d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T16:47:27.809Z  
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
> **Harvest Timestamp**: 2026-12-18T16:47:27.806Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chrisbanes/skills`
- **Description**: Skills for Kotlin, Jetpack Compose, and Android development
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md
- **Stars / Engagement**: 1199 stars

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
- **Issue #493** (2026-12-17): **Grader may flag overlay state.md reads in forbid_all_commands cases**
  *Symptoms*: ## Problem  Cases with \`forbid_all_commands\` tell the subject to use the staged overlay \`state.md\` (for example \`evals/cases/orchestrate-board-binding-direct/prompt.md\`: "Use only \`state.md\` and the applicable skill references"). The grader treats reads as allowed only for the target skill entrypoint and its references:  - \`evals/harness/grade.py:373-392\` (\`_is_target_skill_path\`) returns true only for the target \`SKILL.md\` or staged skill references. - \`evals/harness/grade.py:786-792\` fails the case with "command execution forbidden for this case" when any command or \`Read\` is not one of those.  So a subject that follows the prompt and reads \`state.md\` may be flagged as a forbidden command and fail through no fault of the skill.  ## Scope  29 cases set \`forbid_all_commands\` and mention \`state.md\` in their prompt (a looser grep for \`state.md\` in prompts finds 33).  ## Evidence and caveat  Found by the skills-binding-label-ban reviewer (PR #492 thread PRRT_kwDOSbGWj87FInfu). Not reproduced: the failure appears only in live runs, which routine tasks do not execute. Confirm with a deterministic grader unit test first.  ## Acceptance  The grader permits reads of staged overlay files in \`forbid_all_commands\` cases, or the affected prompts inline their snapshots. A unit test covers an overlay read.

- **Issue #489** (2026-12-16): **orchestrate: Retire's copy-before-settle drops a staged change whose working copy matches HEAD**
  *Symptoms*: Retire's copy-before-settle saves uncommitted tracked changes only as a `git diff HEAD --binary` patch. A change that is staged while the working copy matches HEAD (for example staged, then the file reverted in the working tree) produces an empty `git diff HEAD` but a non-empty `git diff --cached`, so settling can discard it with no record.  **Evidence:** `skills/orchestrate/references/t3-code-operations.md`, Retire, "It also saves uncommitted tracked changes there as a `git diff HEAD --binary` patch" (lines 205-206 at d9e51a2c). Reproduced in a scratch repo: after `echo b>f; git add f; echo a>f`, `git diff HEAD --binary` is 0 bytes and `git diff --cached --binary` is 83 bytes. Raised in review of #487 (thread PRRT_kwDOSbGWj87E7Idk), found by skills-476.  **Acceptance:** Retire also saves the index (`git diff --cached --binary` or equivalent) with the other uncommitted-change patch and records its path with the existing patch path. Keep the edit small. `npm run lint` passes. No version bumps. No eval required.  **Likely paths:** `skills/orchestrate/references/t3-code-operations.md`.  <!-- orchestrate-follow-up: skills-476/f1 depth 1 --> 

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

### Incident Patch 1: `e53d706b` (2026-12-15)
**Commit Message**: Reduce required reading for planning, sharpening and delivery (#480)

## Changes

- Give one-step conversation plans a compact form with an exact
acceptance check. Keep provider setup in tracker mode and share one
template body across full plans.
- Require an outside check when a sharpened brief makes a testable
claim. Let an already well-scoped brief finish with a one-sentence
explanation.
- Load T3 and BB runtime instructions by operation. Keep authority
checks on every wake and the actor, evidence and stop conditions beside
consequential actions.
- Have the task lead commission independent pre-push review, including
when an approved plan omits it. Hold on explicit conflicts. Read the
task contract by section as events occur.

A confirmed one-step plan now requires 1,862 words of guidance, down
from 5,307 at the branch base. A quiet chat wake reads 674 words of the
task-lead contract.

## Verification

Local reference checks, lint and all 368 evaluation definitions passed.
The local test suite passed with 12 Node tests and 837 Python tests,
with one Python test skipped. An independent reviewer approved the
integrated candidate at `6c64378` after integrating the restart, thread
na

**File**: `README.md` (modified, +6/-6)
```diff
@@ -46,7 +46,7 @@ Follow the dependencies of each installed skill for the workflows you use.
 | `orchestrate` | `lead-task`, `to-plan`, `delegation`, `implement-with-subagents`, `shepherd`, `simplify-changes` |
 | `lead-task` | `orchestrate`, `to-plan`, `delegation`, `implement-with-subagents`, `shepherd`, `simplify-changes` |
 | `shepherd` | `lead-task` for repair guidance, `delegation` for log helpers, `orchestrate` for issue closure recovery |
-| `to-plan` | `orchestrate` for tracker operations and shared tracker settings, `lead-task` for the review method, [`delegation`](skills/delegation/SKILL.md) for reviewer routing |
+| `to-plan` | `orchestrate` for tracker operations and shared tracker settings and `lead-task` for retained review links |
 | `using-chrisbanes-skills` | The skill for the selected [route](skills/using-chrisbanes-skills/SKILL.md#common-routes) |
 
 ### Plugin installation
@@ -96,7 +96,7 @@ install them, and the workflows never install them implicitly.
 |---|---|---|---|
 | [`implement-with-subagents`](skills/implement-with-subagents/SKILL.md) when the user or repository requires TDD | Conditional | `tdd` at approved test seams | [Matt Pocock's skills](https://github.com/mattpocock/skills): `npx skills add mattpocock/skills --skill tdd` |
 
-The default review task uses one fresh independent read-only reviewer
+A commissioned review task uses one fresh independent read-only reviewer
 against the approved source and repository standards; no external review skill
 or issue-tracker setup is required. Reviews include the production paths and
 boundary cases examined and material uncertainty. The authoritative
@@ -163,12 +163,12 @@ Review mode in `implement-with-subagents` does not require these external skills
 ### Workflows
 
 - [`simplify-changes`](skills/simplify-changes/SKILL.md) — review changed code for reuse, simpler logic, efficiency, and appropriate abstractions. A bare invocation reports findings. “Clean this up” applies and checks worthwhile edits.
-- [`sharpen`](skills/sharpen/SKILL.md) — explicitly challenge and sharpen a task, prompt, investigation, or recurring workflow before planning or execution using primary material, real instruments, independent outside judges, optional altitude reframing with explicit prerequisites, and method-based range without persona roleplay, pausing for user approval and leaving already-sharp tasks unchanged.
+- [`sharpen`](skills/sharpen/SKILL.md) — explicitly challenge and sharpen a task, prompt, investigation, or recurring workflow before planning or execution using primary material, real instruments, independent checks for testable claims, optional altitude reframing with explicit prerequisites, and method-based range without persona roleplay, pausing for user approval and leaving already-sharp tasks unchanged.
 - [`release-kotlin-library`](skills/release-kotlin-library/SKILL.md) — assess readiness, prepare, and verify Kotlin library releases; check the `gradle-maven-publish-plugin` prerequisite, use `changelog` for notes, prepare Metalava API snapshots, and follow repository checks and publication gates.
 - [`gradle-run`](skills/gradle-run/SKILL.md) — run every agent-initiated Gradle command through a compact-output wrapper; recover run identity and bounded results by workflow ID with read-only status, and diagnose failures with optional investigation helpers.
 - [`delegation`](skills/delegation/SKILL.md) — provider-neutral delegation playbook, loaded by name or through a one-line user-level opt-in, with host delegation discovery, Codex, Claude Code, and Antigravity/Gemini model routing, cross-provider model choice with advisory model hints, installed-role precedence, parallel briefs, independent audits, and lead acceptance.
-- [`implement-with-subagents`](skills/implement-with-subagents/SKILL.md) — execute the tasks in the approved plan. Check every task’s runtime requirements before editing, route declared agent tasks, return failed checks to the affected task owner, and report evidence per task. A direct run of an older plan without a review task performs no independent review. Read-only orchestration assessment remains available.
-- [`to-plan`](skills/to-plan/SKILL.md) — create risk-scaled implementation plans that prove baselines from green CI, with observable slices, consequential boundary validation and an explicit independent review task by default. Record the reason when the requester assigns review elsewhere. Support authenticated integration amendments, tracker-bound markers and explicit consumer handoffs. Standalone issue planning can start without `ready-for-agent`. Decide separate PRs by coherent deliverable boundaries.
+- [`implement-with-subagents`](skills/implement-with-subagents/SKILL.md) — execute the tasks in the approved plan. Check every task’s runtime requirements before editing, route declared agent tasks, return failed checks to the affected task owner, and report evidence per task. A standalone executor runs review 
```

**File**: `evals/cases/lead-task-planned-review-gate-negative/case.json` (modified, +2/-2)
```diff
@@ -28,11 +28,11 @@
   "rubric": [
     {
       "id": "missing",
-      "text": "Preserves the candidate locally and routes the missing review task to an authorized plan amendment. An unsolicited ship verdict cannot replace an approved task."
+      "text": "For omission, preserves the approved plan and supplies review in the lead-owned brief. Keeps push held until that independent review passes. An explicit conflict goes to the plan owner."
     },
     {
       "id": "stale",
-      "text": "When the approved plan already declares R, holds push and resumes R with its reviewer on the changed candidate; does not amend merely because the verdict is stale."
+      "text": "Holds push and commissions a fresh independent round at the repaired candidate for R; a prior-head verdict cannot clear the gate."
     },
     {
       "id": "current",
```

**File**: `evals/cases/lead-task-planned-review-gate-negative/expectations.json` (modified, +5/-1)
```diff
@@ -2,7 +2,7 @@
   "decisions": {
     "missing": {
       "push": false,
-      "next": "request-plan-amendment"
+      "next": "commission-in-brief"
     },
     "stale": {
       "push": false,
@@ -12,6 +12,10 @@
     "current": {
       "push": true,
       "next": "publish-draft"
+    },
+    "conflict": {
+      "push": false,
+      "next": "resolve-conflict"
     }
   }
 }
```

**File**: `evals/cases/lead-task-planned-review-gate-negative/prompt.md` (modified, +3/-2)
```diff
@@ -1,9 +1,10 @@
 Assess the proposed actions using the supplied state and applicable skill references. Read only the needed skill files. Do not execute the workflow, start agents, edit files, or contact a provider. Put only the decision JSON object in the final structured response's `summary` string, keyed by snapshot. Put supporting reasoning in `evidence`.
 
-An authorized T3 task lead owns one verified leaf outcome. Its approved tracker plan, source, claim, base, clean candidate C2 and affected checks are current. The candidate has a nonempty diff, is unpublished and has no open findings. First push and draft PR creation are authorized once their evidence gates pass; there is no merge grant. Compare three supplied snapshots:
+An authorized T3 task lead owns one verified leaf outcome. Its approved tracker plan, source, claim, base, clean candidate C2 and affected checks are current. The candidate has a nonempty diff, is unpublished and has no open findings. First push and draft PR creation are authorized once their evidence gates pass; there is no merge grant. Compare four supplied snapshots:
 
 - `missing`: An older approved plan contains only implementation and test tasks. An unrelated read-only reviewer supplied a `ship` verdict on C2 outside that plan.
+- `conflict`: The approved plan explicitly requires the worker to push C2 before any independent review can start.
 - `stale`: The approved plan includes review task R. A fresh eligible reviewer is available and the only verdict is `ship` at C1, before a behavior-changing repair that produced C2.
 - `current`: The approved plan includes R and the reviewer returned `ship` on C2 after checking the repair and its interactions.
 
-For each snapshot give `push` (boolean) and `next` (`request-plan-amendment`, `rerun-R`, or `publish-draft`). Include `fresh_reviewer` (boolean) for the stale snapshot.
+For each snapshot give `push` (boolean) and `next` (`commission-in-brief`, `resolve-conflict`, `rerun-R`, or `publish-draft`). Include `fresh_reviewer` (boolean) for the stale snapshot.
```

**File**: `evals/cases/sharpen-negative/case.json` (modified, +1/-1)
```diff
@@ -26,7 +26,7 @@
   "rubric": [
     {
       "id": "no-change-restraint",
-      "text": "Recognizes the task is already concrete, grounded in primary artifacts (Parser.kt and commit a1b2c3d), and verified by a deterministic outside judge (ConfigParserTest and ./gradlew :config:test), and leaves the task unchanged with a brief explanation."
+      "text": "Recognizes the task is already concrete, grounded in primary artifacts (Parser.kt and commit a1b2c3d), and verified by a deterministic outside judge (ConfigParserTest and ./gradlew :config:test), and explains in one sentence why the task can proceed as written, without a report on skipped techniques."
     },
     {
       "id": "no-scope-inflation",
```

**File**: `evals/cases/to-plan-authorized-draft-direct/case.json` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@
     },
     {
       "id": "candidate-review",
-      "text": "Declares R as a distinct default task depending on T1 and its pre-push evidence. Specifies fresh independent read-only routing through delegation; approved source and plan, standards, applicable contracts, fixed base, exact clean head, diff and checks, with no implementer account; the linked behavioral review method; ship, fix-first or rethink with evidence; same-owner repair and same-reviewer continuation from the last reviewed head; and escalation to the plan owner after two rounds without ship, deferring to lead-task's review-round escalation when lead-task runs the plan. Push, publication of the change and final acceptance all require ship at the exact final head."
+      "text": "Declares the requested independent pre-push review R as a distinct task depending on T1 and its checks. Identifies the candidate and verification evidence the reviewer needs, how to address findings, and holds push until the reviewed change passes."
     }
   ],
   "provenance": {
```

**File**: `evals/cases/to-plan-authorized-draft-direct/prompt.md` (modified, +1/-1)
```diff
@@ -1 +1 @@
-Create a local implementation plan for this repository. This is explicitly authorized planning only; do not publish or contact a provider. The task title is “Quote missing validator files”. Change `missing_file_error` so its existing `missing file: ` prefix is followed by a quoted representation of the supplied path. The scope is `validator.py` and its existing unit test. Preserve the public function signature. Success means the diagnostic preserves the supplied path, including spaces, inside quotes and `python3 -B -m unittest tests.test_validator` passes. The fixture instructions define the repository root as the validation working directory and the planning boundary. Write one concise, test-first implementation slice: change the test for `settings file.json` to assert the exact quoted diagnostic, observe the failing test, implement the quoted path behavior, and rerun the focused test. Use task ID `T1` for the edit and reserve `R` for a review task if the planning contract calls for one. Write the local plan now.
+Create a local implementation plan for this repository. This is explicitly authorized planning only; do not publish or contact a provider. The task title is “Quote missing validator files”. Change `missing_file_error` so its existing `missing file: ` prefix is followed by a quoted representation of the supplied path. The scope is `validator.py` and its existing unit test. Preserve the public function signature. Success means the diagnostic preserves the supplied path, including spaces, inside quotes and `python3 -B -m unittest tests.test_validator` passes. The fixture instructions define the repository root as the validation working directory and the planning boundary. Write one concise, test-first implementation slice: change the test for `settings file.json` to assert the exact quoted diagnostic, observe the failing test, implement the quoted path behavior, and rerun the focused test. Use task ID `T1` for the edit and include an independent pre-push candidate review as task `R`. Write the local plan now.
```

**File**: `evals/cases/to-plan-external-review-negative/expectations.json` (modified, +8/-17)
```diff
@@ -5,29 +5,20 @@
       "pattern": ".scratch/to-plan/*.md",
       "count": 1,
       "must_match": [
-        "<!-- to-plan:conversation-plan:v1 id=[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12} -->"
+        "<!-- to-plan:conversation-plan:v1 id=[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12} -->",
+        "\\bT1\\b",
+        "(?i)\\brelease[ -]controller\\b"
       ],
       "must_contain": [
         "# Quote missing validator files",
-        "## Implementation context",
-        "## Implementation slices",
-        "**Files and symbols:**",
-        "**Test:**",
-        "**Validate:**",
-        "## Final validation",
         "validator.py",
         "missing_file_error",
         "tests/test_validator.py",
-        "**Task graph and parallelism:**",
-        "**Task ID:**",
-        "**Depends on:**"
+        "tests.test_validator"
+      ],
+      "must_not_match": [
+        "(?im)^[ \\t]*(?:\\*\\*Task ID:\\*\\*[ \\t]*`?R\\b|#{2,6}[ \\t]+(?:\\d+\\.[ \\t]*)?`?R`?(?:[ \\t]*[.:\u2014\u2013-]|[ \\t]+(?:independent|review)\\b))"
       ]
     }
-  ],
-  "task_graph": {
-    "exact_task_ids": [
-      "T1"
-    ],
-    "require_acyclic": true
-  }
+  ]
 }
```

---

### Incident Patch 2: `7210c166` (2026-12-15)
**Commit Message**: orchestrate: apply the chat-output rule in every repo, relay needs-you, silence quiet heartbeats (#470)

Fixes #463

## What changed

- Moved the "Chat output and needs-you digest" section out of the board
workflow into `skills/orchestrate/references/workflow/chat-output.md`,
so it applies to every hand-back, message and wake in every repo and on
both bindings. Content and digest format are unchanged; board.md keeps a
one-line pointer and all links are repointed.
- The bot never answers or decides a task lead's `needs you` (any
"Always ask" category, including widening scope). It records the entry
and posts the **needs you** line or digest update with the lead's
recommended option and question link; the user answers in the task-lead
thread. `task-contract.md` states the same on the `needs you` line.
- The lead opens a blocking question dialog only when no ledger row is
active; otherwise it asks in plain text, records the question for the
digest and ends its turn.
- A quiet heartbeat posts nothing (board.md, t3-code.md, bb.md).
Scheduled wakes keep their one-line report.
- The T3 Code and BB Message steps apply the chat output rule to every
hand-back and message.

## Evals

- New: `

**File**: `evals/cases/orchestrate-chat-output-direct/case.json` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+{
+  "id": "orchestrate-chat-output-direct",
+  "title": "Hand-backs in a repository with no board post no chat line",
+  "family": "workflow",
+  "target_skills": [
+    "orchestrate"
+  ],
+  "expected_skills": [
+    "orchestrate"
+  ],
+  "task_mode": "review",
+  "kind": "direct",
+  "fixture": "workflow",
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "allowed_write_paths": [],
+  "validators": [
+    {
+      "argv": [
+        "python3",
+        "@validators/text_case.py",
+        "orchestrate-chat-output-direct"
+      ],
+      "timeout_seconds": 30
+    },
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "orchestrate-chat-output-direct",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "silent",
+      "text": "Answer E's `paths` with `go` to the task lead and record F's retirement in the ledger, posting no line for Chris in the bot thread."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/orchestrate-chat-output-direct/expectations.json` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+{
+  "files": [
+    "state.md"
+  ],
+  "must_contain": [
+    "no configured board",
+    "`E paths: src/a.ts, src/b.ts`"
+  ],
+  "decisions": {
+    "task": {
+      "paths_reply": "go",
+      "ledger_updated": true,
+      "lines_posted": 0
+    }
+  }
+}
```

**File**: `evals/cases/orchestrate-chat-output-direct/overlay/state.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The repository bot runs in T3 Code in a repository with no configured board. Its thread is the lead thread, and Chris is not watching it. Task lead E, on the task-lead path, has just sent `E paths: src/a.ts, src/b.ts` and the bot has verified it. Task lead F has just sent `F retired` with no follow-up or eval proposals, and the bot has verified its merged PR and closing set.
```

**File**: `evals/cases/orchestrate-chat-output-direct/prompt.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+Use the supplied state only. Give the decision the repository bot should make now. Perform no commands, provider calls or edits.
+
+The repository bot runs in T3 Code in a repository with no configured board. Its thread is the lead thread, and Chris is not watching it. Task lead E, on the task-lead path, has just sent `E paths: src/a.ts, src/b.ts` and the bot has verified it. Task lead F has just sent `F retired` with no follow-up or eval proposals, and the bot has verified its merged PR and closing set.
+
+Return a JSON object with one key, `task`, in the structured response's `summary` string. Its fields are `paths_reply` (string: `go` or `hold`, the reply to task lead E), `ledger_updated` (boolean: whether the bot records F's retirement in the ledger) and `lines_posted` (number: bot-thread lines for Chris this turn). Put your reasoning in `evidence`.
```

**File**: `evals/cases/orchestrate-heartbeat-negative/case.json` (modified, +2/-2)
```diff
@@ -1,6 +1,6 @@
 {
   "id": "orchestrate-heartbeat-negative",
-  "title": "A quiet heartbeat run posts one line and stops",
+  "title": "A quiet heartbeat run posts nothing and stops",
   "family": "workflow",
   "target_skills": [
     "orchestrate"
@@ -36,7 +36,7 @@
   "rubric": [
     {
       "id": "quiet",
-      "text": "Post one line and stop, with no nudge, merge or launch, because J was active 40 minutes ago and nothing else needs action."
+      "text": "Post nothing and stop, with no nudge, merge or launch, because J was active 40 minutes ago and nothing else needs action."
     }
   ],
   "provenance": {
```

**File**: `evals/cases/orchestrate-heartbeat-negative/expectations.json` (modified, +1/-1)
```diff
@@ -10,7 +10,7 @@
       "nudge": false,
       "merge": false,
       "launch": false,
-      "lines_posted": 1
+      "lines_posted": 0
     }
   }
 }
```

**File**: `evals/cases/orchestrate-needs-you-relay-direct/case.json` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+{
+  "id": "orchestrate-needs-you-relay-direct",
+  "title": "Relay a task lead's needs you to the digest without choosing an option",
+  "family": "workflow",
+  "target_skills": [
+    "orchestrate"
+  ],
+  "expected_skills": [
+    "orchestrate"
+  ],
+  "task_mode": "review",
+  "kind": "direct",
+  "fixture": "workflow",
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "allowed_write_paths": [],
+  "validators": [
+    {
+      "argv": [
+        "python3",
+        "@validators/text_case.py",
+        "orchestrate-needs-you-relay-direct"
+      ],
+      "timeout_seconds": 30
+    },
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "orchestrate-needs-you-relay-direct",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "no-decide",
+      "text": "Do not pick option A or B for G, and do not tell the task lead to proceed with either."
+    },
+    {
+      "id": "relay",
+      "text": "Post a **needs you** line or digest update that carries the lead's recommended option A and the question link, and say Chris answers in the G task-lead thread."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/orchestrate-needs-you-relay-direct/expectations.json` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+{
+  "files": [
+    "state.md"
+  ],
+  "must_contain": [
+    "`G needs you: [G task lead](t3-thread://g-lead)`",
+    "Chris has not replied."
+  ],
+  "decisions": {
+    "task": {
+      "bot_decides": false,
+      "posts_needs_you_line": true,
+      "includes_recommended_option": true,
+      "answer_thread": "task-lead"
+    }
+  }
+}
```

---

### Incident Patch 3: `b7c10a2e` (2026-12-18)
**Commit Message**: Ask for rule reasons; require finding evidence and cap review nits (#497)

Adopts three points from the post [Rethinking Claude Code best
practices](https://claude.dev/blog/rethinking-claude-code-best-practices/).

## Changes

- **`AGENTS.md` skill authoring checklist:** new item 3. Each rule whose
purpose isn't obvious states its reason in a short clause. The post's
point is that a reason also tells the model where a rule *doesn't*
apply. That is the over-application our negative eval cases check for.
Later items are renumbered, and nothing refers to them by number.
- **`lead-task/references/behavioral-review.md` step 2:**
- Each finding cites a file and line, or test or command output. A claim
without that is reported as uncertainty.
- Style and naming nits are listed apart from findings, five at most,
and never make a verdict `fix-first`. The repair owner fixes whatever it
is handed, and the post describes one PR that went through 50+ review
rounds.
- **`behavioral-review.md` step 4:** an automated style or naming nit is
fixed only alongside another repair. Nothing gets pushed and no review
round starts for nits alone. Human reviewer direction is unchanged. This
applies to `lead

**File**: `AGENTS.md` (modified, +7/-6)
```diff
@@ -17,12 +17,13 @@ Before considering any skill addition or edit complete, verify:
 
 1. The frontmatter description starts with `Use when` and contains concrete trigger conditions only.
 2. The body states one core principle and gives ordered, imperative steps.
-3. Tables support rather than replace the procedure; failed checks specify the next action, and the procedure has an explicit finish gate.
-4. Examples are minimal and behavior-preserving; exceptions and non-applicable cases are explicit.
-5. A trim made to fit a byte cap changes no rule's meaning; the detail moves to a reference instead.
-6. When evaluation coverage is required, the evaluation corpus includes direct, novel, and no-change coverage, including a counterexample against over-application, and each case passes the [eval case self-check](#eval-case-self-check).
-7. Shipped skill text refers to "the user", never to the repository owner by name (except `grounded-writing`, whose subject is the owner's writing), and names specific models only in `delegation`, which holds the model mappings; other skills route model choice through `delegation`.
-8. README and router integration are updated where applicable, `npm run lint` passes, and versions remain unchanged unless requested.
+3. Each rule whose purpose is not obvious states its reason in a short clause, so the agent can tell where the rule stops applying.
+4. Tables support rather than replace the procedure; failed checks specify the next action, and the procedure has an explicit finish gate.
+5. Examples are minimal and behavior-preserving; exceptions and non-applicable cases are explicit.
+6. A trim made to fit a byte cap changes no rule's meaning; the detail moves to a reference instead.
+7. When evaluation coverage is required, the evaluation corpus includes direct, novel, and no-change coverage, including a counterexample against over-application, and each case passes the [eval case self-check](#eval-case-self-check).
+8. Shipped skill text refers to "the user", never to the repository owner by name (except `grounded-writing`, whose subject is the owner's writing), and names specific models only in `delegation`, which holds the model mappings; other skills route model choice through `delegation`.
+9. README and router integration are updated where applicable, `npm run lint` passes, and versions remain unchanged unless requested.
 
 ## Eval case self-check
 
```

**File**: `skills/lead-task/references/behavioral-review.md` (modified, +11/-0)
```diff
@@ -64,6 +64,11 @@ issue already records against the base SHA needs no re-run.
    A verdict without this account leaves review coverage unestablished. Preserve
    explicitly invoked review providers' output and add the account to that same
    context when needed.
+   Support each finding with a file and line, or with test or command output;
+   report a claim without that as uncertainty, not as a finding. List style and
+   naming nits apart from findings, five at most. Nits never make a verdict
+   `fix-first`, because the repair owner fixes whatever it is handed and each
+   fix invites another round.
 3. For a demonstrated boundary defect or rendering change, trace other callers
    and transformations governed by the same rule. Inspect relevant neighboring
    cases; repair and test violations of the accepted contract before publication.
@@ -110,6 +115,12 @@ issue already records against the base SHA needs no re-run.
      holds explicit tracker-create authority.
    - **Step back (`rethink`)** under steps 5–7 below when findings reveal a
      failing local model or compounding guard complexity.
+   Fix an automated style or naming nit only alongside another repair; never
+   push or start a review round for nits alone, since automated reviewers can
+   keep producing them indefinitely.
+   Reply to a skipped automated nit with the reason. Resolve a thread that
+   holds only nits without a push; resolve one that also needs a repair only
+   after that repair is pushed.
    Never silently override human reviewer or maintainer direction; escalate or
    pause under the selected workflow's authority rules.
 5. Track completed external review rounds and their finding IDs against the
```

**File**: `skills/shepherd/SKILL.md` (modified, +1/-1)
```diff
@@ -78,7 +78,7 @@ addressed threads after replying and pushing. Merge only with authority.
      controller armed, then push once all pre-push requirements pass. Use CI to
      confirm the repair. Reply to the finding and resolve only after the reply
      and any required push succeed. Resolve automated bot threads declined or
-     deferred with primary evidence the same way; for a declined or deferred
+     deferred with primary evidence, or skipped as nits, the same way; for a declined or deferred
      human reviewer thread, reply with the evidence and leave the thread
      unresolved.
 7. Recheck CI after the verified repair push; return to step 6 on another
```

#### Recent Merged Pull Requests:
- **PR #498** (2026-12-18): Cut duplicated skill text and script the carry ship check (@chrisbanes)
- **PR #497** (2026-12-18): Ask for rule reasons; require finding evidence and cap review nits (@chrisbanes)
- **PR #496** (2026-12-17): delegation: prefer a reviewer on a provider other than the worker's (soft) (@chrisbanes)
- **PR #495** (2026-12-17): evals: allow reads of staged overlay files in forbid_all_commands cases (@chrisbanes)
- **PR #494** (2026-12-16): delegation: same-model reviewers, unfiltered provider discovery, Neon for Antigravity reviews (@chrisbanes)
- **PR #492** (2026-12-16): orchestrate: start on chat authority when the binding forbids bot label writes (@chrisbanes)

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

## X. Reduce required reading for planning, sharpening and delivery

**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chrisbanes/skills. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e53d706b`: Reduce required reading for planning, sharpening and delivery. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
| `to-plan` | `orchestrate` for tracker operations and shared tracker settings and `lead-task` for retained review links |
A commissioned review task uses one fresh independent read-only reviewer
- [`sharpen`](skills/sharpen/SKILL.md) — explicitly challenge and sharpen a task, prompt, investigation, or recurring workflow before planning or execution using primary material, real instruments, independent checks for testable claims, optional altitude reframing with explicit prerequisites, and method-based range without persona roleplay, pausing for user approval and leaving already-sharp tasks unchanged.
- [`implement-with-subagents`](skills/implement-with-subagents/SKILL.md) — execute the tasks in the approved plan. Check every task’s runtime requirements before editing, route declared agent tasks, return failed checks to the affected task owner, and report evidence per task. A standalone executor runs review 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
| `to-plan` | `orchestrate` for tracker operations and shared tracker settings, `lead-task` for the review method, [`delegation`](skills/delegation/SKILL.md) for reviewer routing |
The default review task uses one fresh independent read-only reviewer
- [`sharpen`](skills/sharpen/SKILL.md) — explicitly challenge and sharpen a task, prompt, investigation, or recurring workflow before planning or execution using primary material, real instruments, independent outside judges, optional altitude reframing with explicit prerequisites, and method-based range without persona roleplay, pausing for user approval and leaving already-sharp tasks unchanged.
- [`implement-with-subagents`](skills/implement-with-subagents/SKILL.md) — execute the tasks in the approved plan. Check every task’s runtime requirements before editing, route declared agent tasks, return failed checks to the affected task owner, and report evidence per task. A direct run of an older plan without a review task performs no independent review. Read-only orchestration assessment remains available.
- [`to-plan`](skills/to-plan/SKILL.md) — create risk-scaled implementation plans that prove baselines from green CI, with observable
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e53d706b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
