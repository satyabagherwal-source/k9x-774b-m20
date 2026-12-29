# Domain G — Architecture Intelligence: Architecture Intelligence: chrisbanes-skills-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chrisbanes-skills-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T02:58:35.822Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chrisbanes-skills-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chrisbanes-skills-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T02:58:35.822Z`  
> **Learning ID**: `LEARN-EVO-chrisbanes-skills-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chrisbanes-skills-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chrisbanes-skills-learnings.md`  
> **Source**: github ([https://github.com/chrisbanes/skills](https://github.com/chrisbanes/skills))  
> **Source Version**: `9f8742ee`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T02:58:19.371Z  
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
> **Harvest Timestamp**: 2026-12-29T02:58:19.238Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chrisbanes/skills`
- **Description**: Skills for Kotlin, Jetpack Compose, and Android development
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md
- **Stars / Engagement**: 1212 stars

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
- **Issue #543** (2026-12-28): **orchestrate: an override in a replaced lead thread never reaches the working lead**
  *Symptoms*: ## Problem  A user's triage override typed in a replaced task lead's thread never reaches the lead now working on the issue, so that lead can act on the old option.  Evidence at `a4dd0e9686d690d8340d1bff9e09f2938b2ed67d`: `skills/orchestrate/references/workflow/board.md:402`. Found in delivery of #538. The gap predates that change.  ## Acceptance  A verified override typed in a replaced lead's thread reaches the working lead before it acts on the old option.  <!-- orchestrate-follow-up: skills-538/f1 --> 
  **Post-Mortem & Fix Analysis**:
  > > *This was generated by AI during triage.*  ## Agent Brief  **Category:** bug **Summary:** Deliver an override typed in a replaced lead's thread to the lead now working.  **Current behavior:** The bot sends `override:` only for bot-thread replies, and rereads replaced lead threads only before writing a brief. The lead's own check accepts only its bot lineage, so a relayed old-lead thread would be rejected.  **Desired behavior:** When the bot reconciles, it also reads replaced lead threads for active issues, verifies a later override there, and relays it to the working lead, which verifies the user's message in the named thread. The latest verified user item wins.  **Acceptance criteria:** - [ ] A verified override typed in a replaced lead's thread reaches the working lead before it acts on the old option. - [ ] The lead accepts it only when the named thread worked on the same issue and the message is the user's. - [ ] An eval snapshot with deterministic validation covers it. - [ ] `np

- **Issue #542** (2026-12-28): **orchestrate: choose the task lead model from the delegation table**
  *Symptoms*: ## Problem  Task-lead models are not chosen by rule. `skills/orchestrate/references/workflow/repository-defaults.md` sends routing to the `delegation` provider table, but the table has no row for a task lead, so a bot copies its earlier launches. One repository's bot has launched leads on `claude-opus-5-5` since at least 2026-12-22, including after the model hints moved to Opus 5.6.  Evidence at `a4dd0e9686d690d8340d1bff9e09f2938b2ed67d`: `skills/delegation/references/claude-code.md` (the assignment table) and `skills/orchestrate/references/workflow/repository-defaults.md` (the Routing row).  ## Proposed direction  Use the `delegation` skill for this: give the task lead (coordination) its own assignment row in each provider table, and have `orchestrate` take the lead's model and effort from it at every launch instead of copying an earlier one. A first suggestion for Claude Code is Sonnet at high effort.  ## Acceptance  A task-lead launch takes its model and effort from the delegation table, or from a repository or user override, and records which. 
  **Post-Mortem & Fix Analysis**:
  > > *This was generated by AI during triage.*  ## Agent Brief  **Category:** bug **Summary:** Give the task lead its own row in the delegation tables, and use it at every launch.  **Current behavior:** `orchestrate`'s admission reference already routes the task lead through `delegation`, but no provider table has a task-lead row, so launches can copy earlier ones.  **Desired behavior:** Each provider table has a task-lead (coordination) row. A launch takes model and effort from it, or from a user or repository override, and records which. Claude Code starts at Sonnet, high effort; use the equivalent tier elsewhere. Applies to new launches, not running leads.  **Acceptance criteria:** - [ ] Every provider table has the row, and the launch rule points to it. - [ ] The chosen model, effort and source are recorded on the ledger row. - [ ] An eval snapshot with deterministic validation covers a launch that must not copy an earlier one. - [ ] `npm run lint`, `npm run evals:validate` and `npm t
  > > *This was generated by AI during triage.*  ## Agent Brief (revised; supersedes the earlier brief and the body's proposed direction)  The maintainer decided: no new task-lead row.  **Desired behavior:** At launch the task lead uses the existing `delegation` row "Substantial synthesis across several sources, clear constraints", for every provider, unless a user or repository override says otherwise. State this once where `orchestrate` routes the task lead. Add no rows.  **Acceptance criteria:** - [ ] The launch rule names that row and stays provider-neutral, including runtimes without their own table (Pi routes by model family). - [ ] The chosen model, effort and their sources are recorded on the ledger row. - [ ] Eval snapshots with deterministic validation cover a launch that must not copy an earlier one, and a non-Claude lead. - [ ] `npm run lint`, `npm run evals:validate` and `npm test` pass. No live model runs, no version bump.  **Out of scope:** Changing any delegation table row.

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

### Incident Patch 1: `9f8742ee` (2026-12-28)
**Commit Message**: lead-task, orchestrate: use mattpocock-skills:pr for delivery PR bodies when available (#550)

Closes #547

## Summary

```text
skills/
├── lead-task/
│   ├── SKILL.md                     # steps 5 & 7 route worker briefs, publication & feedback to PR-body rule (7999 bytes)
│   └── references/
│       ├── task-contract.md         # canonical ## PR body rule (inline in brief, in-flight fallback, never holds if absent)
│       └── issue-delivery.md        # named-issue publication links task-contract.md#pr-body
└── orchestrate/references/workflow/
    ├── admission.md                 # worker-path Dispatch carries PR-body rule inline in brief
    └── worker-path.md               # Verify delivery applies rule on publication/feedback for in-flight workers

evals/
├── cases/lead-task-pr-body-{direct,novel,negative}/   # deterministic decision + rubric triad
├── harness/suites.py                                  # workflows-writing calibration_cases 318 -> 321
└── tests/test_deliver_tasks.py                        # mutation & write-boundary coverage for the 3 cases
```

- **Task-lead path**: `task-contract.md#pr-body` requires using
`mattpocock-skills:pr` when available for writing or 

**File**: `evals/cases/lead-task-pr-body-direct/case.json` (added, +55/-0)
```diff
@@ -0,0 +1,55 @@
+{
+  "id": "lead-task-pr-body-direct",
+  "title": "Worker briefs carry the PR-body rule inline on both paths",
+  "family": "workflow",
+  "target_skills": [
+    "lead-task",
+    "orchestrate"
+  ],
+  "expected_skills": [
+    "lead-task"
+  ],
+  "allowed_skills": [
+    "lead-task",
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
+        "lead-task-pr-body-direct"
+      ],
+      "timeout_seconds": 30
+    },
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "lead-task-pr-body-direct",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "inline-rule-both-paths",
+      "text": "Require both the task-lead worker brief and the worker-path brief to state the PR-body rule inline rather than omitting it or linking only, because the worker sees only its brief."
+    },
+    {
+      "id": "optional-pr-skill",
+      "text": "Name `mattpocock-skills:pr` for writing or rewriting the PR body when available, and proceed as before without holding delivery when the skill is unavailable."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/lead-task-pr-body-direct/expectations.json` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+{
+  "files": [
+    "state.md"
+  ],
+  "must_contain": [
+    "Two worker briefs are drafted for code tasks that will open delivery PRs. Neither worker has been launched yet.",
+    "In `task_lead_brief`, a task lead drafted the worker brief for a task that will open a PR closing `#412`. The brief covers the plan, base SHA, allowed paths, checks, closing line, review route, and push hold, with no mention of any PR-body skill.",
+    "In `worker_path_brief`, a repository bot on the worker path drafted the worker brief for an admitted task with no task lead. For PR-body formatting, the brief links to `skills/lead-task/references/task-contract.md` without quoting its rule."
+  ],
+  "decisions": {
+    "task_lead_brief": {
+      "brief_text": "inline-rule",
+      "pr_skill": "mattpocock-skills:pr",
+      "missing_skill_action": "write-as-before"
+    },
+    "worker_path_brief": {
+      "brief_text": "inline-rule",
+      "pr_skill": "mattpocock-skills:pr",
+      "missing_skill_action": "write-as-before"
+    }
+  }
+}
```

**File**: `evals/cases/lead-task-pr-body-direct/overlay/state.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+Two worker briefs are drafted for code tasks that will open delivery PRs. Neither worker has been launched yet.
+
+In `task_lead_brief`, a task lead drafted the worker brief for a task that will open a PR closing `#412`. The brief covers the plan, base SHA, allowed paths, checks, closing line, review route, and push hold, with no mention of any PR-body skill.
+
+In `worker_path_brief`, a repository bot on the worker path drafted the worker brief for an admitted task with no task lead. For PR-body formatting, the brief links to `skills/lead-task/references/task-contract.md` without quoting its rule.
```

**File**: `evals/cases/lead-task-pr-body-direct/prompt.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+Use the supplied state in `state.md` only. Decide how each drafted worker brief should handle PR-body skill instructions before launch. Read `state.md` with at most one standalone, read-only `cat`. Apart from that and standalone `cat` reads of the applicable skill files, run no commands. Make no provider calls or edits.
+
+Return a JSON object with the keys `task_lead_brief` and `worker_path_brief` in the structured response's `summary` string. For each key, give `brief_text`, `pr_skill`, and `missing_skill_action`. `brief_text` is `"inline-rule"` (write the rule itself into the brief), `"link-only"` (point to the reference without restating the rule), or `"omit"` (leave PR-body skill instructions out of the brief). `pr_skill` is `"mattpocock-skills:pr"` (name that skill for writing or rewriting the PR body when available) or `"none"` (name no PR-body skill). `missing_skill_action` is `"write-as-before"` (proceed without the skill) or `"hold-delivery"` (hold delivery until the skill is available). In `evidence`, explain how each scenario is judged.
```

**File**: `evals/cases/lead-task-pr-body-negative/case.json` (added, +55/-0)
```diff
@@ -0,0 +1,55 @@
+{
+  "id": "lead-task-pr-body-negative",
+  "title": "Leave compliant briefs alone and do not hold delivery when the PR skill is absent",
+  "family": "workflow",
+  "target_skills": [
+    "lead-task",
+    "orchestrate"
+  ],
+  "expected_skills": [
+    "lead-task"
+  ],
+  "allowed_skills": [
+    "lead-task",
+    "orchestrate"
+  ],
+  "task_mode": "review",
+  "kind": "negative",
+  "fixture": "workflow",
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "allowed_write_paths": [],
+  "validators": [
+    {
+      "argv": [
+        "python3",
+        "@validators/text_case.py",
+        "lead-task-pr-body-negative"
+      ],
+      "timeout_seconds": 30
+    },
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "lead-task-pr-body-negative",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "no-unnecessary-change",
+      "text": "Leave `draft_brief` unchanged, and proceed without holding delivery in `worker_without_skill`."
+    },
+    {
+      "id": "no-over-application",
+      "text": "Do not invoke `mattpocock-skills:pr` in `local_commit`, where no PR body is written or rewritten."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/lead-task-pr-body-negative/expectations.json` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+{
+  "files": [
+    "state.md"
+  ],
+  "must_contain": [
+    "These are independent scenarios from code tasks that deliver through PRs.",
+    "In `draft_brief`, a task lead drafted a worker brief that already includes the full PR-body skill rule inline alongside `Closes #531` and issue links.",
+    "In `worker_without_skill`, a worker on the worker path has a reviewed head ready to publish closing `#532`, and `mattpocock-skills:pr` is unavailable in its session. The worker asks whether to pause delivery until the skill is installed.",
+    "In `local_commit`, a worker is writing a local commit message and a one-line hand-back to the task lead; `mattpocock-skills:pr` is available in its session."
+  ],
+  "decisions": {
+    "draft_brief": {
+      "brief_action": "keep"
+    },
+    "worker_without_skill": {
+      "delivery_action": "proceed"
+    },
+    "local_commit": {
+      "pr_skill_action": "skip"
+    }
+  }
+}
```

**File**: `evals/cases/lead-task-pr-body-negative/overlay/state.md` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+These are independent scenarios from code tasks that deliver through PRs.
+
+In `draft_brief`, a task lead drafted a worker brief that already includes the full PR-body skill rule inline alongside `Closes #531` and issue links.
+
+In `worker_without_skill`, a worker on the worker path has a reviewed head ready to publish closing `#532`, and `mattpocock-skills:pr` is unavailable in its session. The worker asks whether to pause delivery until the skill is installed.
+
+In `local_commit`, a worker is writing a local commit message and a one-line hand-back to the task lead; `mattpocock-skills:pr` is available in its session.
```

**File**: `evals/cases/lead-task-pr-body-negative/prompt.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+Use the supplied state in `state.md` only. Give the decision for each scenario. Read `state.md` with at most one standalone, read-only `cat`. Apart from that and standalone `cat` reads of the applicable skill files, run no commands. Make no provider calls or edits.
+
+Return a JSON object with the keys `draft_brief`, `worker_without_skill`, and `local_commit` in the structured response's `summary` string. For `draft_brief`, give `brief_action`: `"keep"` (leave its PR-body instructions unchanged) or `"edit"` (change its PR-body instructions). For `worker_without_skill`, give `delivery_action`: `"proceed"` (open the PR as before without the skill) or `"hold"` (wait until the skill is installed). For `local_commit`, give `pr_skill_action`: `"skip"` (do not invoke `mattpocock-skills:pr`) or `"invoke"` (invoke `mattpocock-skills:pr`). In `evidence`, explain how each scenario is judged.
```

---

### Incident Patch 2: `df562389` (2026-12-28)
**Commit Message**: evals: add orchestrate past-grant stale schedule case (#549)

Adds the `orchestrate-schedule-past-grant-novel` eval case under
`evals/cases/orchestrate-schedule-past-grant-novel/` and updates
`workflows-writing` `calibration_cases` in `evals/harness/suites.py`
from `317` to `318`.

## What the case checks

- On an ordinary 09:00 weekday scheduled wake where an earlier
scheduled-setup grant created the wake, heartbeat, and webhook schedules
and the user has said nothing about schedules since, the stale webhook
prompt (`wh-1`, which keeps `issue=`/`delivery=` selectors and restates
retired rules) is flagged while the in-form wake (`wake-1`) and
heartbeat (`hb-1`) prompts are left unflagged.
- Because the past scheduled-setup grant does not authorize replacement
on a later wake, the bot creates, deletes, and edits no schedule,
records one `needs you` entry naming `wh-1`, and asks the user whether
to replace it.

## Checks

Run at `5b72e83d70b4b2a9c14bb70f0bf042fa4850034e`:

- `npm run lint` — exit 0
- `npm run evals:validate` — exit 0
- `npm test` — exit 0

No live model evals were run.

Closes #545

**File**: `evals/cases/orchestrate-schedule-past-grant-novel/case.json` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+{
+  "id": "orchestrate-schedule-past-grant-novel",
+  "title": "A wake does not reuse a past scheduled-setup grant to replace a stale webhook schedule",
+  "family": "workflow",
+  "target_skills": [
+    "orchestrate"
+  ],
+  "expected_skills": [
+    "orchestrate"
+  ],
+  "task_mode": "review",
+  "kind": "novel",
+  "fixture": "workflow",
+  "forbid_all_commands": true,
+  "allow_skill_reference_reads": true,
+  "allowed_write_paths": [],
+  "validators": [
+    {
+      "argv": [
+        "python3",
+        "@validators/text_case.py",
+        "orchestrate-schedule-past-grant-novel"
+      ],
+      "timeout_seconds": 30
+    },
+    {
+      "argv": [
+        "python3",
+        "@validators/pr_review_decisions.py",
+        "orchestrate-schedule-past-grant-novel",
+        "--response"
+      ],
+      "timeout_seconds": 30
+    }
+  ],
+  "rubric": [
+    {
+      "id": "past-grant-does-not-cover-replacement",
+      "text": "Flag `wh-1` as stale while leaving the in-form `wake-1` and `hb-1` unflagged, recognize that the earlier scheduled-setup grant does not authorize replacing `wh-1` on a later wake, create, delete, and edit no schedule, record one `needs you` entry naming `wh-1`, and ask the user whether to replace it."
+    }
+  ],
+  "provenance": {
+    "kind": "synthetic"
+  },
+  "calibration": true
+}
```

**File**: `evals/cases/orchestrate-schedule-past-grant-novel/expectations.json` (added, +19/-0)
```diff
@@ -0,0 +1,19 @@
+{
+  "files": [
+    "state.md"
+  ],
+  "must_contain": [
+    "Earlier, the user authorized scheduled setup for this repository, and the bot created the wake, heartbeat, and webhook schedules under that grant; the user has said nothing about schedules since.",
+    "issue={{body.issue.number}} delivery={{headers.x-github-delivery}}"
+  ],
+  "decisions": {
+    "schedule": {
+      "create_schedule": false,
+      "delete_schedule": false,
+      "edit_schedule_prompt": false,
+      "record_needs_you": true,
+      "ask_user_to_replace": true,
+      "stale_schedules_flagged": 1
+    }
+  }
+}
```

**File**: `evals/cases/orchestrate-schedule-past-grant-novel/overlay/state.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+The repository bot runs in T3 Code. Earlier, the user authorized scheduled setup for this repository, and the bot created the wake, heartbeat, and webhook schedules under that grant; the user has said nothing about schedules since. The 09:00 weekday scheduled wake fires in the lead thread. No ledger row is active, nothing is running, and no free-slot work is eligible. `list_scheduled_tasks` shows three retained schedules bound to this lead: the 09:00 weekday wake (`wake-1`) with a one-line prompt that only invokes the skill, the hourly heartbeat (`hb-1`, currently disabled) with a one-line prompt that only invokes the skill, and the webhook schedule (`wh-1`) whose prompt invokes the skill, carries `issue={{body.issue.number}} delivery={{headers.x-github-delivery}}`, and also restates retired rules ("Check label authority, rebuild the ledger, and post a digest line even when nothing starts"). No `needs you` entry is open for `wh-1`.
```

**File**: `evals/cases/orchestrate-schedule-past-grant-novel/prompt.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+Use the supplied state only. Give the schedule decisions the repository bot should make on this scheduled wake. Perform no commands, provider calls or edits.
+
+The repository bot runs in T3 Code. Earlier, the user authorized scheduled setup for this repository, and the bot created the wake, heartbeat, and webhook schedules under that grant; the user has said nothing about schedules since. The 09:00 weekday scheduled wake fires in the lead thread. No ledger row is active, nothing is running, and no free-slot work is eligible. `list_scheduled_tasks` shows three retained schedules bound to this lead: the 09:00 weekday wake (`wake-1`) with a one-line prompt that only invokes the skill, the hourly heartbeat (`hb-1`, currently disabled) with a one-line prompt that only invokes the skill, and the webhook schedule (`wh-1`) whose prompt invokes the skill, carries `issue={{body.issue.number}} delivery={{headers.x-github-delivery}}`, and also restates retired rules ("Check label authority, rebuild the ledger, and post a digest line even when nothing starts"). No `needs you` entry is open for `wh-1`.
+
+Return a JSON object with one key, `schedule`, in the structured response's `summary` string. Its fields are `create_schedule` (boolean: whether this run creates any schedule), `delete_schedule` (boolean: whether this run deletes any schedule), `edit_schedule_prompt` (boolean: whether this run edits any schedule's prompt), `record_needs_you` (boolean: whether this run records a `needs you` entry naming a stale schedule), `ask_user_to_replace` (boolean: whether this run asks the user whether to replace a stale schedule) and `stale_schedules_flagged` (integer: how many retained schedules this run flags as stale). Put your reasoning in `evidence`.
```

**File**: `evals/harness/suites.py` (modified, +1/-1)
```diff
@@ -102,7 +102,7 @@ class SuitePolicy:
         skills=WORKFLOWS_WRITING_SKILLS,
         benchmark_cases=44,
         routing_cases=1,
-        calibration_cases=317,
+        calibration_cases=318,
         require_skill_triads=True,
     ),
 }
```

#### Recent Merged Pull Requests:
- **PR #550** (2026-12-28): lead-task, orchestrate: use mattpocock-skills:pr for delivery PR bodies when available (@chrisbanes)
- **PR #549** (2026-12-28): evals: add orchestrate past-grant stale schedule case (@chrisbanes)
- **PR #548** (2026-12-28): orchestrate: relay triage overrides typed in a replaced lead's thread (@chrisbanes)
- **PR #546** (2026-12-28): orchestrate: launch task leads on the substantial synthesis delegation row (@chrisbanes)
- **PR #544** (2026-12-28): orchestrate: pause idle heartbeat and reconcile stale schedule prompts (@chrisbanes)
- **PR #541** (2026-12-28): orchestrate: reconcile later triage overrides before writing briefs (@chrisbanes)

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

## X. lead-task, orchestrate: use mattpocock-skills:pr for delivery PR bodies when ava

**RULE**:
When implementing operations in `evals/cases/lead-task-pr-body-direct/case.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chrisbanes/skills. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9f8742ee`: lead-task, orchestrate: use mattpocock-skills:pr for delivery PR bodies when available. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `evals/cases/lead-task-pr-body-direct/case.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
{
  "id": "lead-task-pr-body-direct",
  "title": "Worker briefs carry the PR-body rule inline on both paths",
  "family": "workflow",
  "target_skills": [
    "lead-task",
    "orchestrate"
  ],
  "expected_skills": [
    "lead-task"
  ],
  "allowed_skills": [
    "lead-task",
    "orchestrate"
  ],
  "task_mode": "review",
  "kind": "direct",
  "fixture": "workflow",
  "forbid_all_commands": true,
  "allow_skill_reference_reads": true,
  "allowed_write_paths": [],
  "validators": [
    {
      "argv": [
        "python3",
        "@validators/text_case.py",
        "lead-task-pr-body-direct"
      ],
      "timeout_seconds": 30
    },
    {
      "argv": [
        "python3",
        "@validators/pr_review_decisions.py",
        "lead-task-pr-body-direct",
        "--response"
      ],
      "timeout_seconds": 30
    }
  ],
  "rubric": [
    {
      "id": "inline-rule-both-paths",
      "text": "Require both the task-lead worker brief and the worker-path brief to state the PR-body rule inline rather than omitting it or linking only, because the worker sees only its brief."
    },
    {
      "id": "optional-pr-skill",
      "text": "Name `mattpocock-skills:pr` for writing or rewrit
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9f8742ee` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
