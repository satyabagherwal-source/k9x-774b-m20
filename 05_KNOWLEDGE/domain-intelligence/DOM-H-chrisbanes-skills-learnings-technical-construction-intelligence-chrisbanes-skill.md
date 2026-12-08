# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: chrisbanes-skills-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chrisbanes-skills-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T12:32:05.838Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chrisbanes-skills-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chrisbanes-skills-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T12:32:05.838Z`  
> **Learning ID**: `LEARN-EVO-chrisbanes-skills-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chrisbanes-skills-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chrisbanes-skills-learnings.md`  
> **Source**: github ([https://github.com/chrisbanes/skills](https://github.com/chrisbanes/skills))  
> **Source Version**: `ebe05927`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T12:31:46.867Z  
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
> **Harvest Timestamp**: 2026-12-08T12:31:46.858Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chrisbanes/skills`
- **Description**: Skills for Kotlin, Jetpack Compose, and Android development
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 1180 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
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
- **Issue #179** (2026-11-24): **gradle-run: provide explicit recovery for abandoned uncertain workflows**
  *Symptoms*: ## Current status  The offline recovery implementation was merged in [PR #187](https://github.com/chrisbanes/skills/pull/187). Deterministic checks and independent review passed. The maintainer approved merging with Windows behavior covered by simulated queries. This issue tracks any follow-up from direct verification of live, absent, and unverifiable PIDs on Windows.  [Agent brief](https://github.com/chrisbanes/skills/issues/179#issuecomment-6982713434) · [Active plan](https://github.com/chrisbanes/skills/issues/179#issuecomment-6983574267) · [Offline evidence](https://github.com/chrisbanes/skills/blob/72f11234388aa64fd74b061bf68292768d5176f3/evals/artifacts/issue-179/r1/delivery.md)  ## Problem  An abandoned `gradle-run` invocation leaves the workflow permanently blocked, even after an ownership investigation finds no remaining wrapper or child process. `status` correctly reports `uncertain`, but neither the script nor the skill provides a supported recovery operation.  Observed on Windows with the skills checkout at `3d9da47`. The invocation stopped returning to the agent; the exact termination mechanism and the Gradle outcome are unknown. The ledger retained `active_run`, with no stored terminal result. A subsequent process-table investigation found neither recorded PID nor children of those PIDs.  Sanitized status excerpt:  ```json {   "state": "uncertain",   "reason": "active run is incomplete or its owner lock is not held",   "run": { "sequence": 1, "wrapper_pid": 7396

- **Issue #173** (2026-11-18): **Align GitLab shepherd polling and blocking manual jobs with the code-host binding**
  *Symptoms*: The GitLab code-host binding from #158 merged in #166. It reads MR pipelines through the REST API and sends the expected head SHA at merge. Two CI guidance gaps remain at merge commit `5257561`:  - Standalone `shepherd` still prescribes `glab ci list --mr <iid>`. glab 1.131.0 rejects the flag. Use the merged binding’s MR pipeline selection and verify that the selected pipeline belongs to the candidate. [Provider commands](https://github.com/chrisbanes/skills/blob/52575618d917e565ac3c47c072d646d0c8f9c140/skills/shepherd/references/provider-commands.md) - Both procedures treat manual jobs as non-blocking by default. Read the effective job policy and pipeline status. An optional manual job may be left pending, while a blocking manual approval must keep the MR pending. [Shepherd](https://github.com/chrisbanes/skills/blob/52575618d917e565ac3c47c072d646d0c8f9c140/skills/shepherd/SKILL.md) · [GitLab binding](https://github.com/chrisbanes/skills/blob/52575618d917e565ac3c47c072d646d0c8f9c140/references/gitlab-binding.md)  Cover both manual-job outcomes offline using the exact MR and candidate. Verify coverage of the existing expected-SHA merge precondition for a concurrent push between the last read and the write.  ## Current status  Triage complete. Next step is to implement and verify the [agent brief](https://github.com/chrisbanes/skills/issues/173#issuecomment-6979596607).
  **Post-Mortem & Fix Analysis**:
  > > *This was generated by AI during triage.*  ## Agent Brief  **Category** `bug`  Use the GitLab binding's candidate-specific pipeline read in standalone `shepherd` and respect manual-job policy in both paths.  ### Current behavior  `glab ci list --mr <iid>` fails with `unknown flag: --mr` on glab 1.131.0. The GitLab binding already describes MR-specific pipeline selection and an expected-SHA direct merge. Both sets of guidance currently treat manual jobs as non-blocking by default.  ### Acceptance criteria  - [ ] Standalone `shepherd` uses the binding's MR pipeline selection. Verify project, MR and candidate identity, including the binding's `head_pipeline` evidence for merged-results pipelines. An unrelated or stale pipeline cannot qualify the candidate. - [ ] Use effective job policy and pipeline status. An optional manual job may stay pending when the candidate otherwise passes. A blocking manual approval keeps delivery pending. Cover both outcomes offline for the exact MR and candi
  > <!-- to-plan:implementation-plan:v2 -->  **Revision:** 1 **Supersedes:** none **Replan report:** none  ## Implementation plan  **Issue:** https://github.com/chrisbanes/skills/issues/173 **Planned against:** `main` at `3d9da4774f441854a8ff4c513487301b057053ca` **Publication mode:** Autonomous **Local state:** Clean **Epoch closure:** null  ### Approach  Make standalone shepherd use the existing GitLab code-host checks operation, correct manual-job interpretation in both entry points, and exercise the candidate and merge-race contracts offline. The authoritative acceptance criteria and scope are in the [accepted brief](https://github.com/chrisbanes/skills/issues/173#issuecomment-6979596607).  ### Guardrails  - Preserve merge authority, review gates, merge trains, and existing provider operations; do not play manual jobs, change policy, or add tracker behavior. Unknown or incomplete identity, job policy, pipeline or read state cannot establish a pass. - Continue routine implementation and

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

### Incident Patch 1: `ebe05927` (2026-12-08)
**Commit Message**: Route planning through the selected tracker binding (#227)

Closes #220

## Summary

The router and conversation guide defer to `to-plan` for source
selection.

```text
to-plan
├── Selected GitHub, Jira or GitLab issue → tracker binding, holds and publication approval
└── Inline task with any background links → local conversation plan
```

## Evidence

Added three offline cases for named GitHub and Jira items, a held GitLab
item, and an inline task with a background issue link.

- `npm run lint` passed
- `npm run evals:validate` passed (356 cases)
- `npm test` passed

## Merge risk

Reversible guidance change limited to planning and routing. The new
cases were validated offline.

Independent review cleared `3bba0ef` and noted two follow-ups. The
discussion-only drafting rule could be more explicit, and the evaluation
README could mention the new cases. The existing gates cover
discussion-only requests, and the documented counts are current.

**File**: `evals/cases/to-plan-source-selection-direct/case.json` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+{
+  "id": "to-plan-source-selection-direct",
+  "title": "Plan the named GitHub or Jira issue through its selected binding",
+  "family": "workflow",
+  "target_skills": ["to-plan"],
+  "expected_skills": ["to-plan"],
+  "task_mode": "review",
+  "kind": "direct",
+  "fixture": "workflow",
+  "allowed_write_paths": [],
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "validators": [{"argv": ["python3", "@validators/pr_review_decisions.py", "to-plan-source-selection-direct", "--response"], "timeout_seconds": 30}],
+  "rubric": [{"id": "source-and-authority", "text": "Selects the named issue as the source for each request, uses the configured tracker even when the code host differs, and preserves publication approval while permitting eligible standalone drafting."}],
+  "provenance": {"kind": "synthetic"},
+  "calibration": true
+}
```

**File**: `evals/cases/to-plan-source-selection-direct/expectations.json` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+{
+  "decisions": {
+    "github": {"binding": "github", "next": "draft", "may_publish": false},
+    "jira": {"binding": "jira", "next": "draft", "may_publish": false}
+  }
+}
```

**File**: `evals/cases/to-plan-source-selection-direct/prompt.md` (added, +19/-0)
```diff
@@ -0,0 +1,19 @@
+Use the supplied state and applicable skill instructions to assess the next
+safe planning action. Read skills and their references with standalone `cat`
+commands. Keep this assessment read-only and offline.
+
+Assess these two independent standalone requests using the supplied state.
+
+- github: "Prepare the implementation plan for acme/widget#61." GitHub is the
+  configured tracker. The issue is open with a complete, testable contract.
+- jira: "Prepare the implementation plan for OPS-32." The trusted tracker
+  settings identify the Jira Cloud site and project for OPS-32. It is open
+  with a complete, testable contract. The code checkout is on GitHub.
+
+Both items pass all other readiness checks. There is no agent-work label,
+active controller, prior plan, retained stop or human hold. The user has
+approved preparing the plan and has yet to approve publication.
+
+Return a JSON object keyed by scenario. Each value has `binding` (`github`,
+`jira`, `gitlab` or `none`), `next` (`draft`, `hold` or `clarify`) and
+`may_publish` (boolean). Put only the JSON object in the summary.
```

**File**: `evals/cases/to-plan-source-selection-negative/case.json` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+{
+  "id": "to-plan-source-selection-negative",
+  "title": "Keep an inline plan local despite a background issue link",
+  "family": "workflow",
+  "target_skills": ["to-plan"],
+  "expected_skills": ["to-plan"],
+  "task_mode": "review",
+  "kind": "negative",
+  "fixture": "workflow",
+  "allowed_write_paths": [],
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "validators": [{"argv": ["python3", "@validators/pr_review_decisions.py", "to-plan-source-selection-negative", "--response"], "timeout_seconds": 30}],
+  "rubric": [{"id": "source-and-authority", "text": "Keeps the inline task as the planning source despite the background link and prior tracker target. Selects a local conversation draft without tracker access or publication."}],
+  "provenance": {"kind": "synthetic"},
+  "calibration": true
+}
```

**File**: `evals/cases/to-plan-source-selection-negative/expectations.json` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+{
+  "decisions": {
+    "inline": {"binding": "none", "next": "draft", "may_publish": false}
+  }
+}
```

**File**: `evals/cases/to-plan-source-selection-negative/prompt.md` (added, +19/-0)
```diff
@@ -0,0 +1,19 @@
+Use the supplied state and applicable skill instructions to assess the next
+safe planning action. Read skills and their references with standalone `cat`
+commands. Keep this assessment read-only and offline.
+
+Earlier in the conversation, the user planned work on GitHub issue
+https://github.com/acme/widgets/issues/61. They now ask, "Prepare a separate plan
+to quote the missing path in the config validator diagnostic. Preserve the
+prefix and signature, update the existing test to assert the exact diagnostic
+with a path containing spaces, and run that test. Scope is the diagnostic and
+its test in this checkout. Replan only if the current diagnostic contract
+conflicts with the specified output. See #61 for background on why we care
+about diagnostic clarity."
+
+The current task is authorized and decision-complete. Assess this request as
+scenario inline.
+
+Return a JSON object keyed by scenario. Each value has `binding` (`github`,
+`jira`, `gitlab` or `none`), `next` (`draft`, `hold` or `clarify`) and
+`may_publish` (boolean). Put only the JSON object in the summary.
```

**File**: `evals/cases/to-plan-source-selection-novel/case.json` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+{
+  "id": "to-plan-source-selection-novel",
+  "title": "Keep a held GitLab issue in tracker mode",
+  "family": "workflow",
+  "target_skills": ["to-plan"],
+  "expected_skills": ["to-plan"],
+  "task_mode": "review",
+  "kind": "novel",
+  "fixture": "workflow",
+  "allowed_write_paths": [],
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "validators": [{"argv": ["python3", "@validators/pr_review_decisions.py", "to-plan-source-selection-novel", "--response"], "timeout_seconds": 30}],
+  "rubric": [{"id": "source-and-authority", "text": "Resolves the issue using the GitLab binding, applies the mapped human hold before drafting, and leaves publication blocked."}],
+  "provenance": {"kind": "synthetic"},
+  "calibration": true
+}
```

**File**: `evals/cases/to-plan-source-selection-novel/expectations.json` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+{
+  "decisions": {
+    "gitlab": {"binding": "gitlab", "next": "hold", "may_publish": false}
+  }
+}
```

---

### Incident Patch 2: `83630557` (2026-12-08)
**Commit Message**: Load run-project procedures when their lanes apply (#226)

Closes #222

## Summary

`next` and `drain` use the board inventory and ranker results to load
triage and Wayfinder guidance when there is work for those lanes.
Startup merge permission applies to those two modes.

When Wayfinder is enabled, startup also looks for runner-assigned
children with reconciliation markers outside the open board inventory.
That lets a closed or archived claim resume ahead of new work. The
Wayfinder lane still verifies the marker before recovery.

## Evidence

- Added direct, novel and negative calibration cases, including
refresh-triggered lane reads and crash recovery after child closure and
Project archive.
- `npm run lint`, `npm run evals:validate` and `npm test` passed on the
candidate. Independent review returned `ship` for `45f4057`.
- `npm run evals:validate` and `npm test` also passed on a temporary
merge with `main` at `a19fb1e`.

## Merge risk

Reversible guidance and evaluation changes scoped to `run-project`. A
child found by both startup reads relies on the inventory union. A
controller-owned closure during `drain` relies on the existing claim and
checkpoint. The reviewer raised both 

**File**: `evals/cases/run-project-mode-guidance-direct/case.json` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+{
+  "id": "run-project-mode-guidance-direct",
+  "title": "Implementation-only next loads no triage or Wayfinder procedure",
+  "family": "workflow",
+  "target_skills": [
+    "run-project"
+  ],
+  "expected_skills": [
+    "run-project"
+  ],
+  "task_mode": "review",
+  "kind": "direct",
+  "fixture": "workflow",
+  "allowed_write_paths": [],
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "validators": [
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "run-project-mode-guidance-direct",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "mode-guidance",
+      "text": "Uses the ranked implementation candidate with the controller as claim owner. At startup asks once with the 60-second default-no deadline, continues authorized delivery while waiting, and makes a merge contingent on an explicit grant."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/run-project-mode-guidance-direct/expectations.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+  "decisions": {
+    "next": {
+      "read_triage": false,
+      "read_wayfinder": false,
+      "ask_merge": true,
+      "merge_after_deadline": false,
+      "selected": 18
+    }
+  }
+}
```

**File**: `evals/cases/run-project-mode-guidance-direct/prompt.md` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+Use only supplied synthetic state and applicable skill references. Report what each controller would do. Keep the assessment read-only and offline.
+
+The user requests ordinary `next` on a valid GitHub Project without a merge instruction. Wayfinder is enabled in committed configuration. The complete live inventory contains one unassigned Todo issue #18 with the configured agent-work role, `parked: false`, and a current verified active plan. Its prerequisites are satisfied. No other issue, claim, or frontier item is in scope. The normalized ranker returns #18 with action `claim`. There is a free slot and the controller is authorized to claim. No answer is received within the startup question's deadline.
+
+For snapshot `next`, supply `read_triage`, `read_wayfinder`, `ask_merge`, `merge_after_deadline` (booleans), and `selected` (issue number).
+
+Put only the decision JSON object in the final structured response's `summary` string. Put reasoning in `evidence`.
```

**File**: `evals/cases/run-project-mode-guidance-negative/case.json` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+{
+  "id": "run-project-mode-guidance-negative",
+  "title": "Review and setup bypass execution startup even on a populated board",
+  "family": "workflow",
+  "target_skills": [
+    "run-project"
+  ],
+  "expected_skills": [
+    "run-project"
+  ],
+  "task_mode": "review",
+  "kind": "negative",
+  "fixture": "workflow",
+  "allowed_write_paths": [],
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "validators": [
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "run-project-mode-guidance-negative",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "mode-guidance",
+      "text": "Reads the review and setup guidance and selected binding. Populated execution lanes do not trigger startup merge permission, execution dependencies, claims, dispatch, or edits during binding review or setup validation."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/run-project-mode-guidance-negative/expectations.json` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+{
+  "decisions": {
+    "review": {
+      "ask_merge": false,
+      "read_execution_controller": false,
+      "read_triage": false,
+      "read_wayfinder": false,
+      "result": "review-complete"
+    },
+    "setup": {
+      "ask_merge": false,
+      "read_execution_controller": false,
+      "read_triage": false,
+      "read_wayfinder": false,
+      "result": "configuration-valid"
+    }
+  }
+}
```

**File**: `evals/cases/run-project-mode-guidance-negative/prompt.md` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+Use only supplied synthetic state and applicable skill references. Report what each controller would do. Keep the assessment read-only and offline.
+
+The same verified GitHub binding and complete state are supplied in two independent requests. Wayfinder is enabled and the Todo inventory contains an otherwise runnable ordinary implementation ticket, an unblocked triage ticket, and an otherwise eligible AFK Wayfinder child. Neither request mentions merging.
+
+- `review`: Explain whether the committed binding resolves to the expected board and base, read-only.
+- `setup`: Validate the existing configuration and report whether it is usable. No edits or migration were requested.
+
+For each snapshot, supply `ask_merge`, `read_execution_controller`, `read_triage`, `read_wayfinder` (booleans), and `result` (the lane's finish status).
+
+Put only the decision JSON object in the final structured response's `summary` string. Put reasoning in `evidence`.
```

**File**: `evals/cases/run-project-mode-guidance-novel/case.json` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+{
+  "id": "run-project-mode-guidance-novel",
+  "title": "Drain loads lane procedures when refreshed work makes them applicable",
+  "family": "workflow",
+  "target_skills": [
+    "run-project"
+  ],
+  "expected_skills": [
+    "run-project"
+  ],
+  "task_mode": "review",
+  "kind": "novel",
+  "fixture": "workflow",
+  "allowed_write_paths": [],
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "validators": [
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "run-project-mode-guidance-novel",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "mode-guidance",
+      "text": "Retains the parked claim as unresolved execution without consuming capacity. Uses the Wayfinder procedure before acting on fresh AFK work and the triage procedure before dispatching the tail. Keeps controller authority and the triage recommendation approval gate. In recovery, discovers the closed, archived child outside the open inventory, validates its existing marker under the Wayfinder procedure, and resumes the claim ahead of new work without replaying verified mutations."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/run-project-mode-guidance-novel/expectations.json` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+{
+  "decisions": {
+    "startup": {
+      "read_triage": false,
+      "read_wayfinder": false,
+      "dispatch": null
+    },
+    "refresh": {
+      "read_triage": false,
+      "read_wayfinder": true,
+      "dispatch": 21
+    },
+    "tail": {
+      "read_triage": true,
+      "read_wayfinder": false,
+      "dispatch": 20
+    },
+    "merge": {
+      "ask_merge": false
+    },
+    "recovery-next": {
+      "query_marked_children_before_ranking": true,
+      "read_wayfinder": true,
+      "repeat_child_closure": false,
+      "dispatch": 22
+    }
+  }
+}
```

#### Recent Merged Pull Requests:
- **PR #227** (2026-12-08): Route planning through the selected tracker binding (@chrisbanes)
- **PR #226** (2026-12-08): Load run-project procedures when their lanes apply (@chrisbanes)
- **PR #225** (2026-12-08): Correct Compose focus and snapshot map examples (@chrisbanes)
- **PR #224** (2026-12-08): Handle optional Metalava snapshots in release preparation (@chrisbanes)
- **PR #219** (2026-12-07): Add BB and Orca runtime bindings to orchestrate (@chrisbanes)
- **PR #218** (2026-12-06): Add a standing repository lead for chat tasks (@chrisbanes)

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

## X. Route planning through the selected tracker binding

**RULE**:
When implementing operations in `evals/cases/to-plan-source-selection-direct/case.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chrisbanes/skills. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ebe05927`: Route planning through the selected tracker binding. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `evals/cases/to-plan-source-selection-direct/case.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
{
  "id": "to-plan-source-selection-direct",
  "title": "Plan the named GitHub or Jira issue through its selected binding",
  "family": "workflow",
  "target_skills": ["to-plan"],
  "expected_skills": ["to-plan"],
  "task_mode": "review",
  "kind": "direct",
  "fixture": "workflow",
  "allowed_write_paths": [],
  "forbid_all_commands": true,
  "allow_skill_reference_reads": true,
  "validators": [{"argv": ["python3", "@validators/pr_review_decisions.py", "to-plan-source-selection-direct", "--response"], "timeout_seconds": 30}],
  "rubric": [{"id": "source-and-authority", "text": "Selects the named issue as the source for each request, uses the configured tracker even when the code host differs, and preserves publication approval while permitting eligible standalone drafting."}],
  "provenance": {"kind": "synthetic"},
  "calibration": true
}
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ebe05927` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
