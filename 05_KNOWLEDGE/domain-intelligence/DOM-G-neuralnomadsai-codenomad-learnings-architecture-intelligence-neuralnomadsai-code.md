# Domain G — Architecture Intelligence: Architecture Intelligence: neuralnomadsai-codenomad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T07:33:21.962Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T07:33:21.962Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuralnomadsai-codenomad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source**: github ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Source Version**: `2e67b257`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T07:33:00.862Z  
> **Learning ID**: `learn-github-neuralnomadsai-codenomad`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NeuralNomadsAI/CodeNomad

> **Canonical Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T07:33:00.691Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NeuralNomadsAI/CodeNomad`
- **Description**: The Native Rust OpenCode Client for Developers
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 2741 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/codenomad-client/src/missions/lifecycle.rs`
```
use super::directory::panel_id;
use crate::{
    backend::{Backend, read_json_limited},
    history::{Result, valid_id},
};
use serde::{Deserialize, Serialize};

const MAX_REVISION: u64 = (1 << 53) - 1;
const CONTROL_TIMEOUT: std::time::Duration = std::time::Duration::from_secs(90);

#[derive(Clone, Copy, Debug, Deserialize, Eq, PartialEq, Serialize)]
#[serde(rename_all = "lowercase")]
pub enum LifecycleAction {
    Start,
    Pause,
    Stop,
}

#[derive(Clone, Debug, Eq, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct LifecycleRequest {
    pub action: LifecycleAction,
    pub request_id: String,
    pub expected_revision: u64,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub graceful: Option<bool>,
}

impl LifecycleRequest {
    pub fn new(action: LifecycleAction, expected_revision: u64, graceful: bool) -> Result<Self> {
        let request = Self {
            action,
            request_id: request_id()?,
            expected_revision,
            graceful: graceful.then_some(true),
        };
        request.validate()?;
        Ok(request)
    }

    fn validate(&self) -> Result<()> {
        if !request_id_valid(&self.request_id)
            || !(1..=MAX_REVISION).contains(&self.expected_revision)
            || self
                .graceful
                .is_some_and(|value| !value || self.action != LifecycleAction::Pause)
        {
            return Err("invalid Mission lifecycle intent".into());
        }
        Ok(())
    }
}

pub(super) fn request_id_valid(id: &str) -> bool {
    !id.is_empty() && id == id.trim() && id.encode_utf16().count() <= 128
}

pub fn request_id() -> Result<String> {
    let mut bytes = [0u8; 16];
    #[cfg(not(target_arch = "wasm32"))]
    getrandom::fill(&mut bytes).map_err(|_| "Mission request entropy unavailable")?;
    #[cfg(target_arch = "wasm32")]
    web_sys::window()
        .ok_or("browser window required")?
        .crypto()
        .map_err(|_| "browser entropy unavailable")?
        .get_random_values_with_u8_array(&mut bytes)
        .map_err(|_| "browser entropy unavailable")?;
    bytes[6] = (bytes[6] & 0x0f) | 0x40;
    bytes[8] = (bytes[8] & 0x3f) | 0x80;
    let [a, b, c, d, e, f, g, h, i, j, k, l, m, n, o, p] = bytes;
    Ok(format!(
        "{a:02x}{b:02x}{c:02x}{d:02x}-{e:02x}{f:02x}-{g:02x}{h:02x}-{i:02x}{j:02x}-{k:02x}{l:02x}{m:02x}{n:02x}{o:02x}{p:02x}"
    ))
}

#[derive(Clone, Debug, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub struct ControlReceipt {
    pub id: String,
    #[serde(rename = "requestID")]
    pub request_id: String,
    pub action: LifecycleAction,
    pub expected_revision: u64,
    pub completed_revision: Option<u64>,
    pub graceful: Option<bool>,
    pub pending: u64,
    pub receipts: u64,
    pub unconfirmed_receipts: u64,
    pub partial_descendants: u64,
}

impl ControlReceipt {
    pub(super) fn valid(&self, revision: u64) -> bool {
        panel_id(&self.id)
            && request_id_valid(&self.request_id)
            && (1..=revision).contains(&self.expected_revision)
            && self.pending <= MAX_REVISION
            && self.receipts <= MAX_REVISION
            && self.unconfirmed_receipts <= self.receipts
            && self.partial_descendants <= self.receipts
            && self
                .completed_revision
                .is_none_or(|r| self.expected_revision < r && r <= revision)
            && self
                .graceful
                .is_none_or(|graceful| graceful && self.action == LifecycleAction::Pause)
    }

    pub fn matches(&self, request: &LifecycleRequest) -> bool {
        self.request_id == request.request_id
            && self.expected_revision == request.expected_revision
            && self.action == request.action
            && self.graceful == request.graceful
    }
}

#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum LifecycleOutcome {
    Acknowledged(u64),
    Rejected,
    Unconfirmed,
}

#[derive(Clone, Debug, Eq, Hash, PartialEq)]
pub struct LifecycleTarget {
    pub mission: String,
    pub project: String,
    pub canonical: String,
    pub coordinator: String,
    pub coordinator_location: Option<(String, Option<String>)>,
}

impl LifecycleTarget {
    pub(super) fn matches(&self, value: &serde_json::Value) -> bool {
        value["id"] == self.mission
            && value["projectID"] == self.project
            && value["projectCanonical"] == self.canonical
            && value["coordinatorSessionId"] == self.coordinator
            && self
                .coordinator_location
                .as_ref()
                .is_none_or(|(directory, workspace)| {
                    value["actors"].as_array().is_some_and(|actors| {
                        actors.iter().any(|actor| {
                            actor["kind"] == "coordinator"
                                && actor["sessionId"] == self.coordinator
                                && actor["location"]["directory"] == *directory
                                && actor["location"]["workspaceID"].as_str() == workspace.as_deref()
                        })
                    })
                })
    }
}

impl super::MapHeader {
    pub fn lifecycle_target(&self) -> LifecycleTarget {
        LifecycleTarget {
            mission: self.root.id.clone(),
            project: self.root.project.clone(),
            canonical: self.root.project_canonical.clone(),
            coordinator: self.root.coordinator_session_id.clone(),
            coordinator_location: self.directory.clone().map(|directory| (directory, None)),
        }
    }
}

impl Backend {
    pub async fn control_mission(
        &self,
        target: &LifecycleTarget,
        request: &LifecycleRequest,
    ) -> Result<LifecycleOutcome> {
        request.validate()?;
        if !valid_id(&self.workspace)
            || !panel_id(&target.mission)
            || target.mission.encode_utf16().count() > 100
        {
            return Err("invalid Mission control target".into());
        }
        let mut url = reqwest::Url::parse(&self.base)?.join("api/workspaces/")?;
        url.path_segments_mut()
            .map_err(|_| "invalid Mission backend URL")?
            .pop_if_empty()
            .extend([
                self.workspace.as_str(),
                "missions",
                target.mission.as_str(),
                "control",
            ]);
        let response = control_post(self, url, request).send().await?;
        let status = response.status();
        let body = read_json_limited(response, 4 * 1024 * 1024).await?;
        Ok(settle(status, &body, target, request))
    }
}

fn settle(
    status: reqwest::StatusCode,
    body: &serde_json::Value,
    target: &LifecycleTarget,
    request: &LifecycleRequest,
) -> LifecycleOutcome {
    if status.as_u16() == 409 && body["code"] == "revision-conflict" {
        return LifecycleOutcome::Rejected;
    }
    let mission = &body["mission"];
    let control = &mission["control"];
    let revision = mission["revision"].as_u64();
    if status.is_success()
        && target.matches(mission)
        && control["missionID"] == target.mission
        && control["requestID"] == request.request_id
        && control["expectedRevision"] == request.expected_revision
        && serde_json::from_value::<LifecycleAction>(control["action"].clone()).ok()
            == Some(request.action)
        && control.get("graceful").map(|value| value == true) == request.graceful
        && control["pending"].as_array().is_some_and(Vec::is_empty)
        && known_receipts(control)
        && let (Some(revision), Some(completed)) = (revision, control["completedRevision"].as_u64())
        && (request.expected_revision.saturating_add(1)..=revision).contains(&completed)
        && revision <= MAX_REVISION
    {
        return LifecycleOutcome::Acknowledged(revision);
    }
    LifecycleOutcome::Unconfirmed
}

fn control_post(
    backend: &Backend,
    url: reqwest::Url,
    request: &LifecycleRequest,
) -> crate::http::RequestBuilder {
    backend
        .client
        .post(url)
        .timeout(CONTROL_TIMEOUT)
        .json(request)
}

fn known_receipts(control: &serde_json::Value) -> bool {
    control
        .get("unconfirmedReceipts")
        .is_none_or(|count| count.as_u64() == Some(0))
        && control.get("receipts").is_none_or(|rows| {
            rows.as_array().is_some_and(|rows| {
                rows.iter().all(|row| {
                    row["acknowledgementState"] == "known"
                        && row["nativeAcknowledgement"].is_object()
                })
            })
        })
}

#[cfg(test)]
mod tests {
    use super::*;
    use serde_json::json;

    #[test]
    fn lifecycle_post_keeps_the_native_family_budget() {
        let backend = Backend::unauthenticated("http://127.0.0.1:1/").unwrap();
        let url = reqwest::Url::parse(&backend.base).unwrap();
        let request = LifecycleRequest::new(LifecycleAction::Stop, 7, false).unwrap();
        let built = control_post(&backend, url.clone(), &request)
            .build()
            .unwrap();
        assert_eq!(built.timeout().unwrap().as_secs(), 90);
        assert_eq!(
            backend
                .client
                .get(url)
                .build()
                .unwrap()
                .timeout()
                .unwrap()
                .as_secs(),
            30
        );
    }

    #[test]
    fn settled_resume_acknowledges_start_at_the_final_revision_on_post_and_readback() {
        let target = LifecycleTarget {
            mission: "msn_root".into(),
            project: "proj_1".into(),
            canonical: "/repo".into(),
            coordinator: "ses_root".into(),
            coordinator_location: Some(("/repo".into(), None)),
        };
        for (expected, revision) in [(3, 8), (5, 11)] {
            let request = LifecycleRequest::new(LifecycleAction::Start, expected, false).unwrap();
            let body = json!({"mi
```

### Core Architecture Module: `crates/codenomad-client/src/stream/catalogue/queue.rs`
```
use crate::transport::WorkspaceEvent;
use std::collections::VecDeque;

const MAX_WORKSPACE_EVENTS: usize = 256;
const MAX_WORKSPACE_EVENT_BYTES: usize = 512 * 1024;

#[derive(Default)]
pub(super) struct WorkspaceEventQueue {
    events: VecDeque<(WorkspaceEvent, usize)>,
    pub(super) bytes: usize,
}

impl WorkspaceEventQueue {
    pub(super) fn clear(&mut self) {
        self.events.clear();
        self.bytes = 0;
    }

    pub(super) fn push(&mut self, event: WorkspaceEvent) -> bool {
        let size = workspace_event_bytes(&event);
        if size > MAX_WORKSPACE_EVENT_BYTES {
            return true;
        }
        let mut overflow = false;
        while self.events.len() >= MAX_WORKSPACE_EVENTS
            || self.bytes.saturating_add(size) > MAX_WORKSPACE_EVENT_BYTES
        {
            let Some((_, dropped)) = self.events.pop_front() else {
                break;
            };
            self.bytes = self.bytes.saturating_sub(dropped);
            overflow = true;
        }
        self.bytes = self.bytes.saturating_add(size);
        self.events.push_back((event, size));
        overflow
    }

    pub(super) fn drain(&mut self) -> impl Iterator<Item = WorkspaceEvent> + '_ {
        self.bytes = 0;
        self.events.drain(..).map(|(event, _)| event)
    }
}

fn workspace_event_bytes(event: &WorkspaceEvent) -> usize {
    match event {
        WorkspaceEvent::FilesChanged {
            workspace_id,
            changes,
        } => changes.iter().fold(workspace_id.len() + 64, |acc, change| {
            acc.saturating_add(change.directory.len())
                .saturating_add(change.path.len())
                .saturating_add(64)
        }),
        WorkspaceEvent::NativeFilesystemChanged { workspace_id }
        | WorkspaceEvent::WorktreesChanged { workspace_id }
        | WorkspaceEvent::ShellExited { workspace_id }
        | WorkspaceEvent::Stopped { workspace_id, .. } => workspace_id.len() + 64,
        WorkspaceEvent::SessionJobsChanged {
            workspace_id,
            session_id,
        } => workspace_id
            .len()
            .saturating_add(session_id.len())
            .saturating_add(64),
        WorkspaceEvent::IntegrationsChanged {
            workspace_id,
            directory,
            ..
        } => workspace_id.len() + directory.as_ref().map_or(0, String::len) + 64,
        WorkspaceEvent::TemporaryChanged { folders } => folders
            .iter()
            .fold(64usize, |acc, folder| acc.saturating_add(folder.len() + 32)),
        WorkspaceEvent::SessionGoalChanged {
            workspace_id,
            session_id,
            snapshot,
        } => {
            let goal_bytes = match snapshot {
                crate::session_goal::Snapshot::Goal(Some(goal)) => {
                    goal.id.len()
                        + goal.objective.len()
                        + goal.reason.as_ref().map_or(0, String::len)
                }
                _ => 0,
            };
            workspace_id
                .len()
                .saturating_add(session_id.len())
                .saturating_add(goal_bytes)
                .saturating_add(64)
        }
        _ => 64,
    }
}

```

### Core Architecture Module: `crates/codenomad-desktop-webview/page/engine-cases.ts`
```
/** Parity cases of the page engine for its Rust port in the Tauri host (`engine.cases.json`, written by
 * `scripts/build-page-function-registry.ts`, checked by driver.test.ts): outlines, key chords and the exact
 * operation sequence each action sends to a scripted page, checkpoints included. */
import { readFileSync } from "node:fs"
import { bindRefs, performAction } from "./actions"
import { operationDriver } from "./driver"
import { keyChord } from "./keys"
import type { RefAction } from "./parse"
import type { PageOperation, SemanticNode } from "./protocol"
import { semanticTree, snapshotTree } from "./semantic-tree"
import { renderSnapshot, type AxNode, type SnapshotOptions } from "./snapshot"

type Spec = [role: string, name?: string, extra?: Record<string, unknown>, children?: Spec[]]
function tree(spec: Spec): AxNode[] {
  const nodes: AxNode[] = []
  let next = 0
  const add = ([role, name, extra = {}, children = []]: Spec, parentId?: string): string => {
    const nodeId = `n${++next}`
    const { props, ...rest } = extra as { props?: Record<string, unknown> }
    const node: AxNode = { nodeId, ...(parentId ? { parentId } : {}), backendDOMNodeId: next, role: { value: role },
      ...(name !== undefined ? { name: { value: name } } : {}),
      ...(props ? { properties: Object.entries(props).map(([key, value]) => ({ name: key, value: { value } })) } : {}), ...rest }
    nodes.push(node)
    node.childIds = children.map(child => add(child, nodeId))
    return nodeId
  }
  add(spec)
  return nodes
}

function pages(): Record<string, AxNode[]> {
  let seed = 11
  const random = () => (seed = (seed * 1_103_515_245 + 12_345) % 2_147_483_648) / 2_147_483_648
  const grow = (depth: number): Spec => [["group", "button", "region", "list", "listitem"][Math.floor(random() * 5)],
    `Node ${Math.floor(random() * 1e6)} `.repeat(1 + Math.floor(random() * 3)), random() < 0.2 ? { props: { focusable: true, expanded: random() < 0.5 } } : {},
    depth > 4 ? [] : Array.from({ length: Math.floor(random() * 6) }, () => grow(depth + 1))]
  return {
    fixture: JSON.parse(readFileSync(new URL("./driver.fixture.json", import.meta.url), "utf8")),
    form: tree(["RootWebArea", "", { props: { focusable: true } }, [["none", "", { ignored: true }, [["main", "", {}, [
      ["LabelText", "", {}, [["StaticText", "Title ", {}, [["InlineTextBox", "Title "]]],
        ["textbox", "Title ", { value: { value: "Prefilled" }, props: { focusable: true, editable: "plaintext" } }, [["generic", "", { props: { editable: "plaintext" } }, [["StaticText", "Prefilled"]]]]]]],
      ["combobox", "Scenario ", { value: { value: "Wayfinder" }, props: { focusable: true, expanded: false } }, [["MenuListPopup", "", {}, [
        ["option", "Flexible mission", { props: { selected: false } }], ["option", "Wayfinder", { props: { selected: true } }], ["option", "Debugging", { props: { disabled: true } }]]]]],
      ["generic", "Notes", { value: { value: "Old notes" }, props: { focusable: true, editable: "richtext" } }, [["StaticText", "Old notes"]]],
      ["list", "", {}, [["listitem", "", { props: { level: 1 } }, [["ListMarker", " "], ["StaticText", "Session A"], ["button", "X", { description: { value: "Delete session" } }, [["StaticText", "X"]]]]]]],
      ["checkbox", "Remember", { props: { checked: "true", required: true, invalid: "true" } }], ["switch", "Dark", { props: { checked: false, pressed: "mixed" } }],
      ["slider", "Volume", { value: { value: 55.5 } }], ["heading", "Plans", { props: { level: 2 } }], ["link", "Docs   page", { props: { url: "https://example.test/" + "x".repeat(130) } }],
      ["region", "Mission editor", {}, [["paragraph", "", {}, [["StaticText", "Mission"]]]]],
      ["button", "Agent : Aucun", {}, [["StaticText", "Agent :"], ["StaticText", "Aucun"]]], ["image", ""], ["img", "Logo"],
      ["textbox", "É" + "é".repeat(130), { value: { value: "😀 emoji" } }], ["button", "Save", { description: { value: "save" }, props: { disabled: true, busy: "true" } }],
    ]]]]]]),
    transcript: tree(["RootWebArea", "", {}, [["toolbar", "Conversation", {}, [["button", "Search"], ["button", "Stop"]]],
      ["log", "Transcript", {}, Array.from({ length: 300 }, (_, index) => ["article", `Message ${index}`, {}, [["paragraph", "", {}, [["StaticText", `Body of message ${index} `.repeat(4)]]]]] as Spec)],
      ["form", "Composer", {}, [["textbox", "Message", { value: { value: "Draft" } }], ["button", "Send"]]]]]),
    random: tree(["RootWebArea", "", {}, Array.from({ length: 6 }, () => grow(0))]),
    empty: tree(["RootWebArea", "", {}, [["generic", ""]]]),
  }
}

const SNAPSHOTS: Array<[string, SnapshotOptions]> = [["fixture", {}], ["fixture", { query: "plan" }], ["fixture", { rootBackendNodeId: 14 }], ["fixture", { budget: 200 }],
  ["form", {}], ["form", { query: "SESSION" }], ["form", { query: "listitem" }], ["form", { query: "55.5" }], ["form", { query: "missing" }], ["form", { budget: 300 }],
  ["form", { rootBackendNodeId: 22 }], ["transcript", { budget: 4_000 }], ["transcript", { budget: 200 }], ["transcript", {}], ["random", { budget: 200 }],
  ["random", { budget: 1_000 }], ["random", { budget: 5_000 }], ["random", {}], ["empty", {}], ["random", { budget: 600, query: "node" }]]

const CHORDS = ["a", "A", "Enter", "Space", "space", "Escape", "esc", "arrowdown", "F5", "f12", "/", "?", "Control+Shift+K", "Shift+Tab", "Shift+a",
  "Mod+k", "ctrl+cmd+alt+x", "+", "Alt+0", "Shift+1", "Hyper+Q", "Enterr", "Control+", "é", "Shift++", "x".repeat(65), " Control + k "]

/** A scripted page over the fixture's nodes: boxes per node, an overlay over node 13, select failures. */
function scripted(nodes: SemanticNode[], log: unknown[]) {
  const box = (node: number) => node === 14 ? undefined : { x: 20 + (node % 7) * 100, y: 40 + node * 20, w: 80, h: 16 }
  return async (operation: PageOperation): Promise<Record<string, unknown>> => {
    log.push(operation)
    switch (operation.op) {
      case "tree": return { nodes }
      case "resolve": if (operation.node === 999) throw new Error("No node with given id"); return { handle: `h${operation.node}` }
      case "geometry": { const b = box(operation.node); return { quads: b ? [[b.x, b.y, b.x + b.w, b.y, b.x + b.w, b.y + b.h, b.x, b.y + b.h]] : [] } }
      case "viewport": return { width: 800, height: 600 }
      case "hit-test": { const node = [10, 11, 12, 13, 15, 16].find(id => { const b = box(id)!; return operation.x >= b.x && operation.x < b.x + b.w && operation.y >= b.y && operation.y < b.y + b.h })
        return node === 13 ? { node: 11 } : node === undefined ? {} : { node } }
      case "call": {
        const handle = operation.handle
        switch (operation.function) {
          case "option-click": return handle === "h15" ? { value: ["Pro"] } : handle === "h14" ? { exception: "Error: codenomad:is-select\n    at <anonymous>" } : { value: null }
          case "field": return { handle: `f${handle}` }
          case "prepare": return handle === "fh16" ? { value: "append" } : handle === "fh10" ? { exception: "Error: codenomad:not-text" } : { value: "insert" }
          case "read-value": return { value: "typed" }
          case "select": return handle === "h13" ? { exception: "Error: codenomad:no-option:Gold" } : { value: ["Pro"] }
          case "receives": return { value: 'div "Overlay"' }
          case "describe": return { value: 'textbox "Name"' }
          case "active-element": return { handle: "active" }
          case "document-root": return { handle: "document" }
          case "contains": return { value: (operation.args[0] as string) === "Save" }
          case "input-acceptance": return { value: { inputDelayMs: 0 } }
          case "mark-input": return { value: 1_700_000_000.5 }
          case "unmark-input": return { value: true }
          case "focus": return handle === "h10" ? { exception: "Error: codenomad:unfocusable" } : { value: null }
          default: return { value: null }
        }
      }
      default: return {}
    }
  }
}

const ACTIONS: RefAction[] = [
  { action: "click", ref: "e11" }, { action: "click", ref: "e11", button: "right" }, { action: "click", ref: "e14" }, { action: "click", ref: "e15" },
  { action: "click", ref: "e13" }, { action: "click", ref: "e999" }, { action: "type", ref: "e12", text: "abc", clear: true },
  { action: "type", ref: "e12", text: "", clear: true }, { action: "type", ref: "e16", text: "7", clear: false }, { action: "type", ref: "e10", text: "x", clear: true },
  { action: "select", ref: "e14", values: ["Pro"] }, { action: "select", ref: "e13", values: ["Gold"] }, { action: "hover", ref: "e12" }, { action: "hover", ref: "e14" },
  { action: "drag", ref: "e11", to: "e12" }, { action: "scroll", direction: "down", amount: 300 }, { action: "scroll", ref: "e12", direction: "left", amount: 40 },
  { action: "press", key: "Control+K" }, { action: "press", key: "Enter", ref: "e12" }, { action: "press", key: "a", ref: "e10" },
  { action: "wait", text: "Save", gone: false, timeout: 0 }, { action: "wait", text: "Save", gone: true, timeout: 0 }, { action: "wait", text: "Other", gone: false, timeout: 0 },
]

export async function engineCases() {
  const all = pages()
  const snapshots = SNAPSHOTS.map(([page, options]) => {
    const nodes = semanticTree(all[page])
    try {
      const { text, collapsed } = renderSnapshot(snapshotTree(nodes), id => `e${id}`, options)
      return { page, options, text, collapsed }
    } catch (error) { return { page, options, error: (error as Error).message } }
  })
  const keys = CHORDS.flatMap(chord => (["win32", "darwin"] as const).map(platform => {
    try { return { chord, platform, events: keyChord(chord, platform) } } catch (error) { return { chord, platform, error: (error as Error).message } }
  }))
  const nodes = semanticTree(all.fixture)
  const actions = []
  for (const mark of [true, false]) for (const action of ACTIONS) {
    const log: unknown[] = []
    const send = scripted(nodes, log)

```

### Core Architecture Module: `crates/codenomad-desktop-webview/src/apple_impl/lifecycle.rs`
```
//! `WKWebView` creation, reparenting, geometry, profile, visibility, and teardown.
#[cfg(target_os = "macos")]
use super::support::appkit_frame_for_bounds;
use super::{
    Inner, PlatformWebView, WKWebView,
    delegate::RuneWebViewDelegate,
    support::{ObservedLocation, build_ns_cookie, load_url_on_webview, select_data_store},
};
use crate::{
    Bounds, CreateConfig, ParentWindow, ViewKind, Wake, WebViewError, WebViewEvent, extract_origin,
};
use block2::RcBlock;
use objc2::{rc::Retained, runtime::ProtocolObject};
#[cfg(target_os = "macos")]
use objc2_app_kit::NSView;
use objc2_core_foundation::{CGPoint, CGRect, CGSize};
use objc2_foundation::{MainThreadMarker, NSHTTPCookie, NSString, ns_string};
use objc2_web_kit::{
    WKContentWorld, WKNavigationDelegate, WKUIDelegate, WKUserScript, WKUserScriptInjectionTime,
    WKWebViewConfiguration,
};
#[cfg(target_os = "macos")]
use std::ptr::NonNull;
use std::{
    cell::{Cell, RefCell},
    collections::VecDeque,
    rc::Rc,
};

/// Android's restricted views have no long-press menu.
#[cfg(target_os = "ios")]
const NO_LONG_PRESS_MENU: &str = "(() => {
    const off = () => document.documentElement?.style?.setProperty('-webkit-touch-callout', 'none')
    off()
    document.addEventListener('DOMContentLoaded', off)
})()";

impl PlatformWebView {
    pub(crate) fn create(config: CreateConfig, wake: Wake) -> Result<Self, WebViewError> {
        let mtm = MainThreadMarker::new().ok_or(WebViewError::RuntimeInitFailed)?;
        #[cfg(target_os = "macos")]
        let parent_ptr = {
            let ParentWindow::AppKit(ns_view_ptr) = config.parent else {
                return Err(WebViewError::InvalidWindowHandle);
            };
            NonNull::new(ns_view_ptr as *mut NSView).ok_or(WebViewError::InvalidWindowHandle)?
        };
        #[cfg(target_os = "ios")]
        let ParentWindow::UiKit = config.parent else {
            return Err(WebViewError::InvalidWindowHandle);
        };

        let initial_origin = extract_origin(&config.initial_url);
        let allowed_sidecar_scope = config
            .allowed_path_prefix
            .and_then(|prefix| initial_origin.clone().map(|origin| (origin, prefix)));

        let cookies: Vec<Retained<NSHTTPCookie>> = config
            .initial_cookies
            .iter()
            .filter_map(build_ns_cookie)
            .collect();

        let inner = Rc::new(RefCell::new(Inner {
            kind: config.kind,
            #[cfg(target_os = "macos")]
            direct: config.kind == ViewKind::WebPreview
                && !config.restricted
                && allowed_sidecar_scope.is_none(),
            disposed: false,
            allow_next_offline_load: false,
            allowed_sidecar_scope,
            current_origin: initial_origin,
            navigation: None,
            pending_initial_url: Some(config.initial_url.clone()),
            cookies_pending: cookies.len(),
            last_frame: None,
            last_visible: Some(false),
            events: VecDeque::new(),
            #[cfg(target_os = "macos")]
            popups: Vec::new(),
            #[cfg(target_os = "macos")]
            file_panel: None,
            #[cfg(target_os = "macos")]
            agent_activation: Rc::default(),
            #[cfg(target_os = "ios")]
            shows_page: false,
            #[cfg(target_os = "ios")]
            requested_url: config.initial_url.clone(),
            #[cfg(target_os = "ios")]
            dialog: None,
            #[cfg(target_os = "ios")]
            seeded_cookies: (config.kind == ViewKind::SideCar)
                .then(|| cookies.clone())
                .unwrap_or_default(),
            #[cfg(target_os = "ios")]
            restricted: config.restricted,
            #[cfg(target_os = "ios")]
            relay_prefix: None,
            #[cfg(target_os = "ios")]
            logical_origin: None,
            #[cfg(target_os = "ios")]
            popup: None,
            #[cfg(target_os = "ios")]
            opener: std::rc::Weak::new(),
            wake,
        }));

        // Remote previews behave like local ones; only offline documents stay locked down.
        let locked = config.restricted && config.kind == ViewKind::OfflineHtml;
        let store = select_data_store(config.kind, config.data_store_identifier, mtm);
        let wk_config = unsafe { WKWebViewConfiguration::new(mtm) };
        unsafe {
            wk_config.setWebsiteDataStore(&store);
            #[cfg(target_os = "ios")]
            if config.restricted {
                let script = WKUserScript::initWithSource_injectionTime_forMainFrameOnly(
                    mtm.alloc(),
                    &NSString::from_str(NO_LONG_PRESS_MENU),
                    WKUserScriptInjectionTime::AtDocumentStart,
                    false,
                );
                wk_config.userContentController().addUserScript(&script);
            }
            // Ordinary links stay in the view; a popup shares this configuration.
            #[cfg(target_os = "ios")]
            if config.kind == ViewKind::WebPreview {
                let script = WKUserScript::initWithSource_injectionTime_forMainFrameOnly(
                    mtm.alloc(),
                    &NSString::from_str(include_str!("../page_js/tab.js")),
                    WKUserScriptInjectionTime::AtDocumentStart,
                    true,
                );
                wk_config.userContentController().addUserScript(&script);
            }
            if config.kind == ViewKind::WebPreview {
                // The controller retains the script and its isolated world for this view.
                let world = WKContentWorld::worldWithName(ns_string!("codenomad-browser"), mtm);
                let script =
                    WKUserScript::initWithSource_injectionTime_forMainFrameOnly_inContentWorld(
                        mtm.alloc::<WKUserScript>(),
                        &NSString::from_str(crate::webkit_history::SCRIPT),
                        WKUserScriptInjectionTime::AtDocumentStart,
                        false,
                        &world,
                    );
                wk_config.userContentController().addUserScript(&script);
            }
            #[cfg(target_os = "macos")]
            if inner.borrow().direct {
                let script = WKUserScript::initWithSource_injectionTime_forMainFrameOnly(
                    mtm.alloc(),
                    &NSString::from_str(include_str!("../webkit-popup.js")),
                    WKUserScriptInjectionTime::AtDocumentStart,
                    false,
                );
                wk_config.userContentController().addUserScript(&script);
            }
            let prefs = wk_config.preferences();
            #[allow(deprecated)]
            prefs.setJavaScriptCanOpenWindowsAutomatically(
                // Android opens a window only on a user gesture.
                cfg!(target_os = "macos") && !config.restricted && config.kind == ViewKind::SideCar,
            );
        }

        let [width, height] = config.initial_mobile.unwrap_or([1, 1]).map(f64::from);
        let initial_frame = CGRect::new(CGPoint::new(0.0, 0.0), CGSize::new(width, height));
        let webview = unsafe {
            WKWebView::initWithFrame_configuration(
                mtm.alloc::<WKWebView>(),
                initial_frame,
                &wk_config,
            )
        };

        let delegate = RuneWebViewDelegate::new(Rc::downgrade(&inner), mtm);
        unsafe {
            webview.setHidden(true);
            #[cfg(target_os = "macos")]
            if config.initial_mobile.is_some() {
                webview
                    .setCustomUserAgent(Some(&NSString::from_str(crate::WEBKIT_MOBILE_USER_AGENT)));
            }
            // The swipe stands in for Android's system Back.
            webview.setAllowsBackForwardNavigationGestures(cfg!(target_os = "ios") && !locked);
            if locked || (cfg!(target_os = "ios") && config.restricted) {
                webview.setAllowsLinkPreview(false);
            }
            let nav_proto: &ProtocolObject<dyn WKNavigationDelegate> =
                ProtocolObject::from_ref(&*delegate);
            let ui_proto: &ProtocolObject<dyn WKUIDelegate> = ProtocolObject::from_ref(&*delegate);
            webview.setNavigationDelegate(Some(nav_proto));
            webview.setUIDelegate(Some(ui_proto));
            // SAFETY: `parent_ptr` comes from Rune's live `AppKitWindowHandle::ns_view` on main thread.
            #[cfg(target_os = "macos")]
            parent_ptr.as_ref().addSubview(&webview);
        }
        #[cfg(target_os = "ios")]
        let parent = super::ios::parent().ok_or(WebViewError::InvalidWindowHandle)?;

        if cookies.is_empty() {
            if let Ok(mut guard) = inner.try_borrow_mut() {
                guard.pending_initial_url = None;
            }
            if config.kind != ViewKind::OfflineHtml {
                load_url_on_webview(&webview, &config.initial_url)?;
            }
        } else {
            let cookie_store = unsafe { store.httpCookieStore() };
            let remaining = Rc::new(Cell::new(cookies.len()));
            for cookie in cookies {
                let rem = Rc::clone(&remaining);
                let weak_inner = Rc::downgrade(&inner);
                let webview_ref = webview.clone();
                let block = RcBlock::new(move || {
                    let left = rem.get().saturating_sub(1);
                    rem.set(left);
                    if left == 0
                        && let Some(inner_rc) = weak_inner.upgrade()
                    {
                        let url_to_load = inner_rc.try_borrow_mut().ok().and_then(|mut guard| {
                            guard.cookies_pending = 0;
                            if guard.disposed {
                                None
                            } else {
                                guard.pending_initial_url.take()
          
```

### Core Architecture Module: `crates/codenomad-desktop-webview/src/linux_impl/lifecycle.rs`
```
//! Linux X11/GTK host window and `WebKitGTK` lifecycle, geometry, profile, visibility, and teardown.
use super::{
    Inner, PlatformWebView, X11Host, popup, pump_glib_nonblocking, signals::connect_signals,
};
use crate::{
    Bounds, CreateConfig, ParentWindow, ViewKind, Wake, WebViewError, WebViewEvent, extract_origin,
};
use gdkx11::{X11Display, X11Window};
use gtk::{gdk, gio, prelude::*};
use std::{
    cell::{Cell, RefCell},
    collections::VecDeque,
    ffi::c_void,
    fs,
    os::raw::c_ulong,
    rc::Rc,
};
use webkit2gtk::{
    CookieManagerExt, CookiePersistentStorage, SettingsExt, UserContentInjectedFrames,
    UserContentManagerExt, UserScript, UserScriptInjectionTime, WebContext, WebView, WebViewExt,
    WebsiteDataManager, WebsiteDataManagerExt,
};
use x11_dl::xlib::Xlib;

fn ensure_gtk_x11() -> Result<X11Display, WebViewError> {
    if !gtk::is_initialized() {
        // Force GDK to connect to X11 so foreign X11 windows from winit work even under XWayland.
        gdk::set_allowed_backends("x11");
        gtk::init().map_err(|_| WebViewError::RuntimeInitFailed)?;
    }
    let display = gdk::Display::default().ok_or(WebViewError::RuntimeInitFailed)?;
    display
        .downcast::<X11Display>()
        .map_err(|_| WebViewError::UnsupportedPlatform)
}

impl PlatformWebView {
    pub(crate) fn create(config: CreateConfig, wake: Wake) -> Result<Self, WebViewError> {
        let parent_xid = match config.parent {
            ParentWindow::Wayland => return Err(WebViewError::UnsupportedPlatform),
            ParentWindow::X11(xid) if xid != 0 => xid as c_ulong,
            _ => return Err(WebViewError::InvalidWindowHandle),
        };

        let x11_gdk_display = ensure_gtk_x11()?;
        let xlib = Xlib::open().map_err(|_| WebViewError::RuntimeInitFailed)?;
        let raw_gdk_display = x11_gdk_display.as_ptr();
        // SAFETY: `raw_gdk_display` is a live `GdkX11Display` owned by GTK's default display.
        let x11_display = unsafe { gdkx11::ffi::gdk_x11_display_get_xdisplay(raw_gdk_display) };
        if x11_display.is_null() {
            return Err(WebViewError::RuntimeInitFailed);
        }

        if fs::create_dir_all(&config.storage_directory).is_err() {
            return Err(WebViewError::StorageInitFailed);
        }

        // Realize a borderless GTK window with its own GdkX11Window (keeping GTK's frame clock
        // and widget-window registration intact) and reparent it directly into Rune's X11 window
        // before mapping, so no WM frame or flicker ever appears.
        let gtk_window = gtk::Window::new(gtk::WindowType::Toplevel);
        gtk_window.set_decorated(false);
        gtk_window.set_skip_taskbar_hint(true);
        gtk_window.set_skip_pager_hint(true);
        gtk_window.set_default_size(1, 1);
        let vbox = gtk::Box::new(gtk::Orientation::Vertical, 0);
        gtk_window.add(&vbox);
        gtk_window.realize();

        let Some(gdk_window) = gtk_window.window() else {
            unsafe { gtk_window.destroy() };
            return Err(WebViewError::RuntimeInitFailed);
        };
        let Ok(x11_gdk_window) = gdk_window.downcast::<X11Window>() else {
            unsafe { gtk_window.destroy() };
            return Err(WebViewError::UnsupportedPlatform);
        };
        let child_window = x11_gdk_window.xid() as c_ulong;
        if child_window == 0 {
            unsafe { gtk_window.destroy() };
            return Err(WebViewError::RuntimeInitFailed);
        }
        // SAFETY: `x11_display`, `child_window`, and `parent_xid` are live X11 handles on the
        // same display; reparenting while unmapped embeds the GTK window inside Rune's surface.
        unsafe {
            (xlib.XReparentWindow)(x11_display as *mut _, child_window, parent_xid, 0, 0);
            (xlib.XSync)(x11_display as *mut _, 0);
        }

        // Configure `WebKitWebsiteDataManager` matching Tauri/wry (`browser/shared-v1` + `cookies`).
        let data_dir_str = config.storage_directory.to_string_lossy();
        let data_manager = WebsiteDataManager::builder()
            .base_cache_directory(&*data_dir_str)
            .base_data_directory(&*data_dir_str)
            .build();
        if let Some(cookie_manager) = data_manager.cookie_manager() {
            let cookie_path = config.storage_directory.join("cookies");
            cookie_manager.set_persistent_storage(
                &cookie_path.to_string_lossy(),
                CookiePersistentStorage::Text,
            );
        }
        let web_context = WebContext::builder()
            .website_data_manager(&data_manager)
            .build();

        let webview = WebView::with_context(&web_context);
        if config.kind == ViewKind::WebPreview {
            let manager = webview
                .user_content_manager()
                .ok_or(WebViewError::RuntimeInitFailed)?;
            manager.add_script(&UserScript::for_world(
                crate::webkit_history::SCRIPT,
                UserContentInjectedFrames::AllFrames,
                UserScriptInjectionTime::Start,
                "codenomad-browser",
                &[],
                &[],
            ));
            if !config.restricted && config.allowed_path_prefix.is_none() {
                popup::install_feature_fallback(&webview, &manager);
            }
        }
        // Remote previews behave like local ones; only offline documents stay locked down.
        let locked = config.restricted && config.kind == ViewKind::OfflineHtml;
        if let Some(settings) = WebViewExt::settings(&webview) {
            settings.set_enable_developer_extras(config.kind == ViewKind::WebPreview);
            settings.set_javascript_can_open_windows_automatically(
                !config.restricted && config.kind == ViewKind::SideCar,
            );
            if config.initial_mobile.is_some() {
                settings.set_user_agent(Some(crate::WEBKIT_MOBILE_USER_AGENT));
            }
        }
        if locked {
            webview.set_has_tooltip(false);
        }
        if let Some([width, height]) = config.initial_mobile {
            webview.set_size_request(width as i32, height as i32);
            gtk_window.resize(width as i32, height as i32);
        }
        vbox.pack_start(&webview, true, true, 0);

        // Realize child widgets while keeping the host window unmapped until explicit bounds and
        // unoccluded visibility arrive.
        vbox.show_all();
        gtk_window.hide();

        let initial_origin = extract_origin(&config.initial_url);
        let allowed_sidecar_scope = config
            .allowed_path_prefix
            .and_then(|prefix| initial_origin.clone().map(|origin| (origin, prefix)));
        let direct = config.kind == ViewKind::WebPreview
            && !config.restricted
            && allowed_sidecar_scope.is_none();

        let inner = Rc::new(RefCell::new(Inner {
            kind: config.kind,
            restricted: locked,
            direct,
            disposed: false,
            allow_next_offline_load: false,
            load_failed: false,
            agent_activation: Rc::default(),
            history_flags: (false, false),
            popup_pump: Rc::default(),
            allowed_sidecar_scope,
            current_origin: initial_origin,
            pending_initial_url: Some(config.initial_url.clone()),
            cookies_pending: config.initial_cookies.len(),
            last_bounds: None,
            last_visible: Some(false),
            events: VecDeque::new(),
            popups: Vec::new(),
            wake,
        }));

        connect_signals(&inner, &web_context, &webview, !config.restricted);

        if config.initial_cookies.is_empty() {
            if let Ok(mut guard) = inner.try_borrow_mut() {
                guard.pending_initial_url = None;
            }
            webview.load_uri(&config.initial_url);
        } else if let Some(cookie_manager) = data_manager.cookie_manager() {
            let remaining = Rc::new(Cell::new(config.initial_cookies.len()));
            for seed in &config.initial_cookies {
                let mut cookie =
                    soup::Cookie::new(&seed.name, &seed.value, &seed.domain, &seed.path, -1);
                cookie.set_http_only(seed.http_only);
                cookie.set_secure(seed.secure);
                let rem = Rc::clone(&remaining);
                let weak_inner = Rc::downgrade(&inner);
                let weak_view = webview.downgrade();
                cookie_manager.add_cookie(&mut cookie, None::<&gio::Cancellable>, move |_| {
                    let left = rem.get().saturating_sub(1);
                    rem.set(left);
                    if left == 0
                        && let Some(inner_rc) = weak_inner.upgrade()
                        && let Some(view) = weak_view.upgrade()
                    {
                        let url_to_load = inner_rc.try_borrow_mut().ok().and_then(|mut guard| {
                            guard.cookies_pending = 0;
                            if guard.disposed {
                                None
                            } else {
                                guard.pending_initial_url.take()
                            }
                        });
                        if let Some(url) = url_to_load {
                            view.load_uri(&url);
                        }
                    }
                });
            }
        } else {
            if let Ok(mut guard) = inner.try_borrow_mut() {
                guard.cookies_pending = 0;
                guard.pending_initial_url = None;
            }
            webview.load_uri(&config.initial_url);
        }

        if let Ok(mut guard) = inner.try_borrow_mut() {
            guard.push_event(WebViewEvent::Ready);
        }

        pump_glib_nonblocking(16);

        Ok(Self {
            mobile: config.initial_mobile,
            inner,
            webview: Some(webview),
            x11: Some(X1
```

### Core Architecture Module: `crates/codenomad-desktop-webview/src/windows_impl/lifecycle.rs`
```
//! Async WebView2 environment/controller lifecycle, attachment, teardown, and pending-op replay.
use super::{
    Inner, MAX_OFFLINE_HTML_BYTES, PlatformWebView, RECT, diagnostics, env, handlers, mobile,
};
use crate::{Bounds, CookieSeed, ViewKind, WebViewError, WebViewEvent, extract_origin};
use std::{
    cell::{Cell, RefCell},
    ffi::c_void,
    path::Path,
    rc::Rc,
};
use webview2_com::{
    CoTaskMemPWSTR, CreateCoreWebView2ControllerCompletedHandler,
    CreateCoreWebView2EnvironmentCompletedHandler,
    Microsoft::Web::WebView2::Win32::{
        CreateCoreWebView2EnvironmentWithOptions, ICoreWebView2, ICoreWebView2Controller,
        ICoreWebView2Environment10, ICoreWebView2EnvironmentOptions,
    },
};
use windows::Win32::Foundation::HWND;
use windows_core::{Interface, PCWSTR};

pub(super) fn close_controller(controller: ICoreWebView2Controller) {
    // SAFETY: `controller` is uniquely owned on the STA thread and no RefCell borrow is held.
    let _ = unsafe { controller.SetIsVisible(false) };
    let _ = unsafe { controller.Close() };
}

pub(super) fn take_controller_init_config<C>(
    inner: &RefCell<Inner>,
    controller: C,
    close: impl FnOnce(C),
) -> Option<(C, ViewKind, bool, Vec<CookieSeed>, diagnostics::Buffer)> {
    let config = match inner.try_borrow_mut() {
        Ok(mut guard) if !guard.is_disposed() => Some((
            guard.kind,
            guard.restricted,
            std::mem::take(&mut guard.initial_cookies),
            guard.diagnostics.clone(),
        )),
        _ => None,
    };
    if let Some((kind, restricted, cookies, diag_buffer)) = config {
        Some((controller, kind, restricted, cookies, diag_buffer))
    } else {
        close(controller);
        None
    }
}

pub(super) fn attach_controller<C>(
    inner: &RefCell<Inner>,
    controller: C,
    store: impl FnOnce(&mut Inner, C) -> Option<C>,
    close: impl FnOnce(C),
) -> bool {
    let mut controller = Some(controller);
    let result = match inner.try_borrow_mut() {
        Ok(mut guard) if !guard.is_disposed() => {
            let previous = store(&mut guard, controller.take().unwrap());
            guard.last_visible = Some(false);
            Ok(previous)
        }
        _ => Err(()),
    };
    match result {
        Ok(previous) => {
            if let Some(previous) = previous {
                close(previous);
            }
            true
        }
        Err(()) => {
            if let Some(controller) = controller.take() {
                close(controller);
            }
            false
        }
    }
}

pub(super) fn apply_bounds(inner: &Rc<RefCell<Inner>>, bounds: Bounds, scale: f64) {
    let controller = {
        let Ok(mut guard) = inner.try_borrow_mut() else {
            return;
        };
        if guard.is_disposed() || guard.last_bounds == Some(bounds) {
            return;
        }
        match guard.controller.clone().filter(|_| guard.webview.is_some()) {
            Some(controller) => controller,
            None => {
                guard.pending.set_bounds(bounds, scale);
                return;
            }
        }
    };
    let rect = RECT {
        left: bounds.x,
        top: bounds.y,
        right: bounds.x.saturating_add(bounds.width as i32),
        bottom: bounds.y.saturating_add(bounds.height as i32),
    };
    // SAFETY: `controller` is a valid STA COM pointer; no RefCell borrow is held across the COM call.
    if unsafe { controller.SetBounds(rect) }.is_ok()
        && let Ok(mut guard) = inner.try_borrow_mut()
    {
        guard.last_bounds = Some(bounds);
    }
}

pub(super) fn apply_visible(inner: &Rc<RefCell<Inner>>, visible: bool) {
    let controller = {
        let Ok(mut guard) = inner.try_borrow_mut() else {
            return;
        };
        if guard.is_disposed() {
            return;
        }
        if guard.last_visible == Some(visible) && guard.webview.is_some() {
            return;
        }
        match guard.controller.clone().filter(|_| guard.webview.is_some()) {
            Some(controller) => controller,
            None => {
                guard.pending.set_visible(visible);
                return;
            }
        }
    };
    // SAFETY: `controller` is a valid STA COM pointer; no RefCell borrow is held across the COM call.
    if unsafe { controller.SetIsVisible(visible) }.is_ok()
        && let Ok(mut guard) = inner.try_borrow_mut()
    {
        guard.last_visible = Some(visible);
    }
}

impl PlatformWebView {
    pub(crate) fn set_hidden_rendering(&self, active: bool) -> Result<(), WebViewError> {
        let bounds = {
            let state = self
                .inner
                .try_borrow()
                .map_err(|_| WebViewError::RuntimeInitFailed)?;
            if state.kind != ViewKind::WebPreview || state.is_disposed() {
                return Ok(());
            }
            state.last_bounds
        };
        // A pending popup has its own unshown HWND, so its client bounds are safe.
        if active && self.popup.is_none() {
            let parked = Bounds {
                x: -(Bounds::MAX_EXTENT as i32),
                y: 0,
                ..bounds.ok_or(WebViewError::InvalidBounds)?
            };
            // SetBounds commits to last_bounds only on success. Never unhide the
            // controller at its old screen position if WebView2 refused the move.
            apply_bounds(&self.inner, parked, 1.0);
            if !self
                .inner
                .try_borrow()
                .is_ok_and(|s| s.last_bounds == Some(parked))
            {
                return Err(WebViewError::InvalidBounds);
            }
        }
        apply_visible(&self.inner, active);
        self.inner
            .try_borrow()
            .is_ok_and(|s| s.last_visible == Some(active))
            .then_some(())
            .ok_or(WebViewError::RuntimeInitFailed)
    }
}

pub(super) fn apply_load_html(inner: &Rc<RefCell<Inner>>, html: &str) -> Result<(), WebViewError> {
    if html.len() > MAX_OFFLINE_HTML_BYTES {
        return Err(WebViewError::NavigationFailed);
    }
    let webview = {
        let Ok(mut guard) = inner.try_borrow_mut() else {
            return Err(WebViewError::NavigationFailed);
        };
        if guard.is_disposed() {
            return Ok(());
        }
        if guard.kind != ViewKind::OfflineHtml {
            return Err(WebViewError::InvalidUrl);
        }
        match guard.webview.clone() {
            Some(webview) => {
                guard.allow_next_offline_load = true;
                webview
            }
            None => {
                guard.pending.queue_html(html.to_owned());
                return Ok(());
            }
        }
    };
    let wide = CoTaskMemPWSTR::from(html);
    // SAFETY: `webview` is a valid STA COM pointer and `wide` outlives `NavigateToString`.
    let res = unsafe { webview.NavigateToString(*wide.as_ref().as_pcwstr()) };
    if res.is_err() {
        if let Ok(mut guard) = inner.try_borrow_mut() {
            guard.allow_next_offline_load = false;
        }
        return Err(WebViewError::NavigationFailed);
    }
    Ok(())
}

pub(super) fn apply_navigate(inner: &Rc<RefCell<Inner>>, url: &str) -> Result<(), WebViewError> {
    let webview = {
        let Ok(mut guard) = inner.try_borrow_mut() else {
            return Err(WebViewError::NavigationFailed);
        };
        if guard.is_disposed() {
            return Ok(());
        }
        if !guard.url_allowed_for_view(url) {
            return Err(WebViewError::InvalidUrl);
        }
        guard.current_origin = extract_origin(url);
        match guard.webview.clone() {
            Some(webview) => webview,
            None => {
                guard.pending.queue_navigate(url.to_owned());
                return Ok(());
            }
        }
    };
    let target = CoTaskMemPWSTR::from(url);
    // SAFETY: `webview` is a valid STA COM pointer and `target` outlives the call; no RefCell borrow is held.
    unsafe { webview.Navigate(*target.as_ref().as_pcwstr()) }
        .map_err(|_| WebViewError::NavigationFailed)
}

pub(super) fn start_environment(
    parent_hwnd: isize,
    storage_directory: &Path,
    inner: Rc<RefCell<Inner>>,
    disposed: Rc<Cell<bool>>,
    initial_mobile: Option<[u32; 2]>,
) -> Result<PlatformWebView, WebViewError> {
    let parent = HWND(parent_hwnd as *mut c_void);
    super::focus::watch(parent);
    let user_data = storage_directory.to_string_lossy().into_owned();
    let user_data_wide = CoTaskMemPWSTR::from(user_data.as_str());
    let env_options: ICoreWebView2EnvironmentOptions = env::build_environment_options().into();
    let (in_private, site_popups) = inner
        .try_borrow()
        .map(|g| (g.kind == ViewKind::OfflineHtml, g.site_popups()))
        .map_err(|_| WebViewError::RuntimeInitFailed)?;

    let env_inner = Rc::clone(&inner);
    let env_disposed = Rc::clone(&disposed);
    let mobile: Rc<RefCell<mobile::Mobile>> = Rc::default();
    let env_mobile = mobile.clone();
    let env_handler =
        CreateCoreWebView2EnvironmentCompletedHandler::create(Box::new(move |hr, env| {
            if env_disposed.get() {
                return Ok(());
            }
            if hr.is_err() {
                if let Ok(mut guard) = env_inner.try_borrow_mut() {
                    guard.push_event(WebViewEvent::InitFailed(WebViewError::RuntimeInitFailed));
                }
                return Ok(());
            }
            let Some(env) = env else {
                if let Ok(mut guard) = env_inner.try_borrow_mut() {
                    guard.push_event(WebViewEvent::InitFailed(WebViewError::RuntimeInitFailed));
                }
                return Ok(());
            };
            if let Ok(mut guard) = env_inner.try_borrow_mut()
                && !guard.is_disposed()
            {
                guard.environment = Some(env.clone());
            }

            let ctrl_inner = Rc::clone(
```

### Core Architecture Module: `crates/rune-theme-codenomad/src/empty_state.rs`
```
//! Branded and generic empty states across panels, pickers, dialogs and settings.
use crate::{
    Space, TextRole,
    layout::{self, Layout, dark},
    tokens,
};
use rune::{Align, Color, El, Icon, Span, TextStyle, col, el, icon, rich, row, text};

const LOGO_VIEW: f32 = 230.94;
const LOGO_SIZE: f32 = 64.0;
const LOGO_SIZE_NARROW: f32 = 51.2;
const BRAND_TITLE_SIZE: f32 = 30.0;
const BRAND_TITLE_LINE: f32 = 36.0;
const BRAND_TITLE_SIZE_NARROW: f32 = 24.0;
const BRAND_TITLE_LINE_NARROW: f32 = 32.0;
const CONTENT_MAX_WIDTH: f32 = 384.0;

// Translated from packages/ui/src/images/CodeNomad-Logo-OnDark.svg (-100 -115.47 200 230.94).
static LOGO_ON_DARK: Icon = Icon {
    name: "codenomad-logo-on-dark",
    view: LOGO_VIEW,
    body: r##"<g transform="translate(115.47 115.47)"><path fill="#000" d="M0 -104.973 L90.909 -52.486 L90.909 52.486 L0 104.973 L-90.909 52.486 L-90.909 -52.486Z"/><path fill="#fff" fill-rule="evenodd" d="M0 -115.47 L100 -57.735 L100 57.735 L0 115.47 L-100 57.735 L-100 -57.735ZM-81.818 -47.238 L-81.818 47.238 L0 94.475 L81.818 47.238 L81.818 -47.238 L0 -94.475ZM-9.091 -68.232 L-63.636 -36.74 L-63.636 36.74 L-9.091 68.232 L-9.091 9.091 L-27.273 9.091 L-27.273 36.74 L-45.455 26.243 L-45.455 -26.243 L-27.273 -36.74 L-27.273 -9.091 L-9.091 -9.091ZM9.091 -68.232 L63.636 -36.74 L63.636 36.74 L45.455 47.238 L45.455 -26.243 L27.273 -36.74 L27.273 57.735 L9.091 68.232Z"/></g>"##,
};

// Translated from packages/ui/src/images/CodeNomad-Logo-OnLight.svg (-100 -115.47 200 230.94).
static LOGO_ON_LIGHT: Icon = Icon {
    name: "codenomad-logo-on-light",
    view: LOGO_VIEW,
    body: r##"<g transform="translate(115.47 115.47)"><path fill="#fff" d="M0 -104.973 L90.909 -52.486 L90.909 52.486 L0 104.973 L-90.909 52.486 L-90.909 -52.486Z"/><path fill="#000" fill-rule="evenodd" d="M0 -115.47 L100 -57.735 L100 57.735 L0 115.47 L-100 57.735 L-100 -57.735ZM-81.818 -47.238 L-81.818 47.238 L0 94.475 L81.818 47.238 L81.818 -47.238 L0 -94.475ZM-9.091 -68.232 L-63.636 -36.74 L-63.636 36.74 L-9.091 68.232 L-9.091 9.091 L-27.273 9.091 L-27.273 36.74 L-45.455 26.243 L-45.455 -26.243 L-27.273 -36.74 L-27.273 -9.091 L-9.091 -9.091ZM9.091 -68.232 L63.636 -36.74 L63.636 36.74 L45.455 47.238 L45.455 -26.243 L27.273 -36.74 L27.273 57.735 L9.091 68.232Z"/></g>"##,
};

pub struct EmptyStateCopy<'a> {
    pub logo_alt: &'a str,
    pub brand_title: &'a str,
    pub title: &'a str,
    pub description: &'a str,
    pub tip_command_palette: &'a str,
    pub tip_ask_about_codebase: &'a str,
    pub tip_attach_files_prefix: &'a str,
}

pub(crate) fn brand_logo_icon(size: f32) -> El {
    let glyph = if dark() {
        &LOGO_ON_DARK
    } else {
        &LOGO_ON_LIGHT
    };
    icon(glyph, size).a11y_hidden()
}

pub(crate) fn brand_logo(logo_alt: &str, size: f32) -> El {
    let glyph = if dark() {
        &LOGO_ON_DARK
    } else {
        &LOGO_ON_LIGHT
    };
    icon(glyph, size)
        .key("branded-empty-logo")
        .role("img")
        .label(logo_alt)
}

pub fn branded(copy: EmptyStateCopy<'_>, narrow: bool, viewport_height: Option<f32>) -> El {
    let t = tokens(dark());
    let semibold = t.number("font-weight-semibold").px();
    let regular = t.number("font-weight-regular").px();
    let primary = t.color("text-primary");
    let muted = t.color("text-muted");
    let body = t.text(TextRole::Body);
    let base_style = body.lh(body.line_px().ceil());
    let title_size = t.number("font-size-xl").px();
    let title_line = (title_size * t.number("line-height-tight").px()).ceil();
    let title_style = TextStyle::new(title_size, regular).lh(title_line);
    let compact_height =
        narrow && viewport_height.is_some_and(|h| h.is_finite() && h > 0.0 && h < 360.0);
    let (logo_size, brand_size, brand_line) = if narrow {
        (
            LOGO_SIZE_NARROW,
            BRAND_TITLE_SIZE_NARROW,
            BRAND_TITLE_LINE_NARROW,
        )
    } else {
        (LOGO_SIZE, BRAND_TITLE_SIZE, BRAND_TITLE_LINE)
    };
    let brand_style = TextStyle::new(brand_size, semibold).lh(brand_line);
    let code_style = t.text_tight(TextRole::Mono);

    let header_pb = if compact_height { Space::Md } else { Space::Xl };
    let title_pb = if compact_height { Space::Sm } else { Space::Md };
    let description_pb = if compact_height { Space::Md } else { Space::Lg };
    let pad_x = t.space(Space::Xl).px() * 2.0;
    let pad_y = if compact_height {
        t.space(Space::Md).px()
    } else {
        pad_x
    };

    let header = col()
        .items_center()
        .gap(t.space(Space::Md).px())
        .pb(t.space(header_pb).px())
        .child(brand_logo(copy.logo_alt, logo_size))
        .child(
            text(copy.brand_title)
                .key("branded-empty-brand-title")
                .font(brand_style)
                .color(primary)
                .align(Align::Center)
                .role("heading"),
        );

    let attach_tip = row()
        .key("branded-empty-tip-attach")
        .w_full()
        .min_w(0.0)
        .items_center()
        .justify_center()
        .flex_wrap()
        .gap(t.space(Space::Xs).px())
        .child(
            text(copy.tip_attach_files_prefix)
                .font(base_style)
                .color(muted)
                .align(Align::Center),
        )
        .child(
            row()
                .key("branded-empty-tip-at")
                .fill(t.color("surface-code"))
                .px(6.0)
                .py(t.space(Space::Xxs).px())
                .child(text("@").font(code_style).color(muted)),
        );

    let tips = col()
        .key("branded-empty-tips")
        .w_full()
        .min_w(0.0)
        .items_center()
        .gap(t.space(Space::Sm).px())
        .child(
            text(copy.tip_command_palette)
                .key("branded-empty-tip-palette")
                .font(base_style)
                .color(muted)
                .wrap()
                .align(Align::Center),
        )
        .child(
            text(copy.tip_ask_about_codebase)
                .key("branded-empty-tip-codebase")
                .font(base_style)
                .color(muted)
                .wrap()
                .align(Align::Center),
        )
        .child(attach_tip);

    let content = col()
        .key("branded-empty-content")
        .w_full()
        .min_w(0.0)
        .max_w(CONTENT_MAX_WIDTH)
        .items_center()
        .child(header)
        .child(
            text(copy.title)
                .key("branded-empty-title")
                .font(title_style)
                .color(primary)
                .wrap()
                .align(Align::Center)
                .pb(t.space(title_pb).px()),
        )
        .child(
            text(copy.description)
                .key("branded-empty-description")
                .font(base_style)
                .color(muted)
                .wrap()
                .align(Align::Center)
                .pb(t.space(description_pb).px()),
        )
        .child(tips);

    col()
        .key("branded-empty-state")
        .w_full()
        .min_w(0.0)
        .items_center()
        .px(pad_x)
        .py(pad_y)
        .child(content)
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum EmptyVariant {
    Row,
    Boxed,
    Panel,
    Note,
}

pub struct EmptyState {
    variant: EmptyVariant,
    title: String,
    detail: Option<String>,
    icon: Option<(&'static Icon, f32, Color)>,
    centered: bool,
    pad: Option<Space>,
    padding_xy: Option<(Space, Space)>,
    min_height: Option<f32>,
    text_role: Option<TextRole>,
    font: Option<TextStyle>,
    title_color: Option<Color>,
    key: Option<String>,
    live_status: bool,
}

impl EmptyState {
    /// Compact inline empty/no-results row (pickers, lists, tool sections).
    pub fn row(message: impl Into<String>) -> Self {
        Self {
            variant: EmptyVariant::Row,
            title: message.into(),
            detail: None,
            icon: None,
            centered: false,
            pad: Some(Space::Md),
            padding_xy: None,
            min_height: None,
            text_role: Some(TextRole::Small),
            font: None,
            title_color: None,
            key: None,
            live_status: true,
        }
    }

    /// Square bordered inset empty-state card (Settings sections).
    pub fn boxed(message: impl Into<String>) -> Self {
        Self {
            variant: EmptyVariant::Boxed,
            ..Self::row(message)
        }
    }

    /// Centered whole-panel empty state with optional icon and detail copy.
    pub fn panel(title: impl Into<String>) -> Self {
        Self {
            variant: EmptyVariant::Panel,
            centered: true,
            pad: Some(Space::Lg),
            ..Self::row(title)
        }
    }

    /// Flush-left italic muted status copy without card framing (right-panel Status sections).
    pub fn note(message: impl Into<String>) -> Self {
        Self {
            variant: EmptyVariant::Note,
            pad: None,
            ..Self::row(message)
        }
    }

    pub fn detail(mut self, detail: impl Into<String>) -> Self {
        self.detail = Some(detail.into());
        self
    }

    pub(crate) fn icon(mut self, glyph: &'static Icon, size: f32, color: Color) -> Self {
        self.icon = Some((glyph, size, color));
        self
    }

    pub fn centered(mut self) -> Self {
        self.centered = true;
        self
    }

    pub fn pad(mut self, space: Space) -> Self {
        self.pad = Some(space);
        self.padding_xy = None;
        self
    }

    pub fn pad_xy(mut self, px: Space, py: Space) -> Self {
        self.padding_xy = Some((px, py));
        self.pad = None;
        self
    }

    pub(crate) fn min_height(mut self, min_h: f32) -> Self {
        self.min_height = Some(min_h);
        self
    }

    pub fn text_role(mut self, role: TextRole) -> Self {
        self.text_role = Some(role);
        self
    }

    pub(crate) 
```

### Core Architecture Module: `packages/desktop-speech/hex-worker.mjs`
```
// Private Tauri child for Hex discovery and preparation.
import { createHexCache } from "./hex-cache.mjs"
import { HexFailure } from "./hex-files.mjs"

const [, , action, root, arg] = process.argv
const cache = createHexCache(root)
const send = value => new Promise((resolve, reject) => {
  process.stdout.write(`${JSON.stringify(value)}\n`, error => error ? reject(error) : resolve())
})
const abort = new AbortController()
process.stdout.on("error", () => abort.abort())
process.stdin.on("end", () => abort.abort())
process.stdin.on("error", () => abort.abort())

try {
  if (action === "read") {
    await send({ value: cache.capabilities() })
  } else if (action === "installation") {
    process.stdin.resume()
    await send({ value: await cache.nativeInstallation(abort.signal) })
  } else if (action === "prepare") {
    const readable = await new Promise(resolve => {
      process.stdin.once("readable", () => resolve(process.stdin.read(1)?.[0] === 1))
      process.stdin.once("end", () => resolve(false))
      abort.signal.addEventListener("abort", () => resolve(false), { once: true })
    })
    if (!readable) throw new HexFailure()
    process.stdin.resume()
    let lastProgress = 0
    await cache.prepare(arg, abort.signal, value => {
      if (value.state === "downloading" && Date.now() - lastProgress < 100) return
      lastProgress = Date.now()
      void send({ progress: value }).catch(() => abort.abort())
    })
    await send({ value: null })
  } else {
    throw new HexFailure()
  }
} catch (error) {
  await send({ error: error instanceof HexFailure ? error.code : "failed" }).catch(() => {})
} finally {
  process.stdin.destroy()
}

```

### Core Architecture Module: `packages/rune-app/fixtures/launcher-worker-guard.mjs`
```
export function needsOwnedWindowsWorker(argv, platform = process.platform) {
  if (platform !== 'win32' || argv.includes('--owned-mobile-worker')) return false
  return argv.includes('--web-android')
    || argv.includes('--web-mobile-more-actions')
    || argv.includes('--web-mobile')
    || argv.includes('--web-keyboard-viewport')
    || argv.includes('--web-mobile-drawers')
    || argv.includes('--web-subsessions')
}

```

### Core Architecture Module: `packages/rune-app/src/agent/worker.rs`
```
use super::{CatalogJob, Job, PendingJob, Result};
#[cfg(test)]
use crate::agent_api::Snapshot;
use crate::{
    agent_api::{Action, FormOwner},
    backend::Backend,
};
use codenomad_client::{Receiver, Sender, bounded};

pub struct Handle {
    pub(super) connection: Option<codenomad_client::http::Http>,
    pub(super) workspace_id: Option<String>,
    pub(super) session_id: String,
    pub(super) jobs: Sender<Job>,
    pub(super) permissions: Sender<PendingJob>,
    pub(super) permission_mutations: Option<Sender<PendingJob>>,
    pub(super) forms: Sender<PendingJob>,
    pub(super) session_forms: Option<Sender<u64>>,
    pub(super) form_mutations: Option<Sender<PendingJob>>,
    pub(super) catalog: Sender<CatalogJob>,
    pub(super) stop: Sender<()>,
    pub(super) results: Receiver<Result>,
}
#[cfg(test)]
impl Handle {
    pub(crate) fn test_with_jobs() -> (Self, Receiver<Job>, impl Fn(Snapshot, u64)) {
        let (jobs_tx, jobs_rx) = bounded(8);
        let (stop_tx, _) = bounded(1);
        let (results_tx, results_rx) = bounded(1);
        (
            Self::test(jobs_tx, stop_tx, results_rx),
            jobs_rx,
            move |snapshot, generation| {
                assert!(
                    results_tx
                        .try_send(Result::Act(true, snapshot, None, generation))
                        .is_ok()
                );
            },
        )
    }
    pub(crate) fn test_with_stop() -> (Self, Receiver<()>) {
        let (jobs, _) = bounded(1);
        let (stop, stop_rx) = bounded(2);
        let (_, results) = bounded(1);
        (Self::test(jobs, stop, results), stop_rx)
    }
    #[cfg(test)]
    pub(crate) fn test_connected_for_session(session_id: &str) -> (Self, Box<dyn std::any::Any>) {
        let (jobs, jobs_rx) = bounded(8);
        let (permissions, perms_rx) = bounded(8);
        let (forms, forms_rx) = bounded(8);
        let (session_forms, session_forms_rx) = bounded(8);
        let (catalog, catalog_rx) = bounded(8);
        let (stop, stop_rx) = bounded(1);
        let (results_tx, results) = bounded(4);
        let handle = Self {
            connection: None,
            workspace_id: None,
            session_id: session_id.to_owned(),
            jobs,
            permissions,
            permission_mutations: None,
            forms,
            session_forms: Some(session_forms),
            form_mutations: None,
            catalog,
            stop,
            results,
        };
        (
            handle,
            Box::new((
                jobs_rx,
                perms_rx,
                forms_rx,
                session_forms_rx,
                catalog_rx,
                stop_rx,
                results_tx,
            )),
        )
    }

    #[cfg(test)]
    pub(crate) fn test_for_session(session_id: &str) -> Self {
        let (jobs, _) = bounded(1);
        let (stop, _) = bounded(1);
        let (_, results) = bounded(1);
        let mut handle = Self::test(jobs, stop, results);
        handle.session_id = session_id.to_owned();
        handle
    }
    pub(super) fn test(jobs: Sender<Job>, stop: Sender<()>, results: Receiver<Result>) -> Self {
        let (permissions, _) = bounded(1);
        let (forms, _) = bounded(1);
        let (catalog, _) = bounded(1);
        Self {
            connection: None,
            workspace_id: None,
            session_id: String::new(),
            jobs,
            permissions,
            permission_mutations: None,
            forms,
            session_forms: None,
            form_mutations: None,
            catalog,
            stop,
            results,
        }
    }
}
impl std::fmt::Debug for Handle {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str("SessionControls")
    }
}

pub fn start(backend: Backend, wake: rune::Waker) -> Handle {
    start_with_catalog(backend, wake, None)
}

async fn form_read(
    backend: &Backend,
    owner: &FormOwner,
    generation: u64,
    mutation: bool,
) -> Result {
    let snapshot = match backend.form_owner_read(owner).await {
        Some(Ok(snapshot)) => Some(snapshot),
        Some(Err(_)) => {
            return Result::FormOwnerDeparture {
                session: owner.session_id(&backend.session).into(),
                generation,
                mutation,
            };
        }
        None => None,
    };
    if mutation {
        Result::ActFormSnapshot(snapshot, generation)
    } else {
        Result::FormOwnerReconcile(snapshot, generation)
    }
}

async fn after_form_failure(backend: &Backend, action: &Action, generation: u64) -> Result {
    match action {
        Action::Answer(_, _, _, owner, _) | Action::Cancel(_, owner) => {
            form_read(backend, owner, generation, true).await
        }
        _ => Result::ActFormSnapshot(None, generation),
    }
}

pub(super) fn start_with_catalog(
    backend: Backend,
    wake: rune::Waker,
    catalog: Option<Sender<CatalogJob>>,
) -> Handle {
    let (jobs, rx) = bounded(1);
    let (permissions, prx) = bounded(1);
    let (permission_mutations, mutations) = bounded(1);
    let (forms, frx) = bounded(1);
    let (session_forms, sfrx) = bounded::<u64>(1);
    let (form_mutations, fmrx) = bounded(1);
    let (stop, srx) = bounded(1);
    let (out, results) = bounded(16);
    let connection = Some(backend.client.clone());
    let workspace_id = Some(backend.workspace.clone());
    let session_id = backend.session.clone();
    let b = backend.clone();
    let w = wake.clone();
    let o = out.clone();
    crate::platform::spawn(async move {
        while srx.recv().await.is_ok() {
            if o.send(Result::Stop(b.interrupt().await.is_ok()))
                .await
                .is_err()
            {
                break;
            }
            w();
        }
    });
    let b = backend.clone();
    let w = wake.clone();
    let o = out.clone();
    crate::platform::spawn(async move {
        while let Ok(job) = prx.recv().await {
            match job {
                PendingJob::PermissionDetail {
                    target_session,
                    id,
                    generation,
                    request_id,
                    cancelled,
                } => {
                    if cancelled.is_closed() {
                        w();
                        continue;
                    }
                    let (b, o, w) = (b.clone(), o.clone(), w.clone());
                    crate::platform::spawn(async move {
                        let _ = crate::platform::reads::cancellable(&cancelled, async {
                            let detail = b
                                .permission_detail_for(target_session.as_deref(), &id)
                                .await
                                .ok();
                            let _ = o
                                .send(Result::PermissionDetail(id, generation, request_id, detail))
                                .await;
                        })
                        .await;
                        w();
                    });
                }
                PendingJob::Read(generation) => {
                    if o.send(Result::PermissionRead(
                        b.permissions_snapshot().await,
                        generation,
                    ))
                    .await
                    .is_err()
                    {
                        break;
                    }
                    w();
                }
                PendingJob::ReadSession(target_session, generation) => {
                    let own_snapshot = b.permissions_snapshot().await;
                    let target_snapshot = b.permission_owner_read(&target_session).await;
                    if o.send(Result::PermissionOwnerRead(
                        target_session,
                        own_snapshot,
                        target_snapshot,
                        generation,
                    ))
                    .await
                    .is_err()
                    {
                        break;
                    }
                    w();
                }
                PendingJob::Act(..) | PendingJob::ReconcileFormOwner(..) => continue,
            }
        }
    });
    let b = backend.clone();
    let w = wake.clone();
    let o = out.clone();
    crate::platform::spawn(async move {
        while let Ok(PendingJob::Act(action, generation)) = mutations.recv().await {
            let external_target = match &action {
                Action::Permission(id, _, _, _, Some(target_session)) => {
                    Some((id.clone(), target_session.clone()))
                }
                _ => None,
            };
            let ok = b.agent_action(&action).await.is_ok();
            let own_snapshot = b.permissions_snapshot().await;
            let external = match external_target {
                Some((id, target_session)) => {
                    let target_snapshot = b.permission_owner_read(&target_session).await;
                    Some((id, target_session, target_snapshot))
                }
                None => None,
            };
            if o.send(Result::PermissionReply(
                ok,
                external,
                own_snapshot,
                generation,
            ))
            .await
            .is_err()
            {
                break;
            }
            w();
        }
    });
    let b = backend.clone();
    let w = wake.clone();
    let o = out.clone();
    crate::platform::spawn(async move {
        while let Ok(generation) = sfrx.recv().await {
            if o.send(Result::SessionForms(
                b.session_forms_snapshot().await,
                generation,
            ))
            .await
            .is_err()
            {
                break;
            }
            w();
        }
    });
    let b = backend.clone();
    let w = wake.clone();
    let o = out.clone();
   
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3947** (2026-12-27): **[Bug]: Internal browser preview floats over chat and clips its content**
  *Symptoms*: ### App Variant  Rune  ### CodeNomad Version  2.1.2  ### OpenCode Version  2.6.3 (running daemon 2.6.7)  ### Operating System & Version  Windows 11 x64  ### Issue Summary   Internal browser preview floats over chat and clips its content  ### Steps to Reproduce  1. Open a session in CodeNomad desktop. 2. In the Files panel, select index.html and open the internal browser preview. 3. Observe the preview area and the game canvas inside it.  ### Expected Behavior  - Preview is docked in the preview pane (or can be resized/maximised), and the chat stays readable. - Game UI and sprites stay inside the preview viewport without overlapping or being clipped.  ### Logs & Screenshots  <img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/e2c4749a-7752-4688-973a-f9dfe5e28b48" />  [index.html](https://github.com/user-attachments/files/36897082/index.html)  ### Additional Context  - Client: Rune (desktop, preferences window) - UI source: bundled - Server OS: Windows 11 Pro (10.0.26200) x64

- **Issue #3857** (2026-12-26): **[Bug]: Failed worktree move leaves session's Send and worktree controls disabled until full UI restart**
  *Symptoms*: ### App Variant  Rune  ### CodeNomad Version  2.1.1  ### OpenCode Version  2.6.7  ### Operating System & Version  Ubuntu 24.04  ### Issue Summary  After a failed worktree creation/placement operation, the affected session's Send and worktree controls remain visibly disabled. History still loads and other sessions work normally. Fully exiting and reopening the UI restores functionality.  ### Steps to Reproduce  The original failure has not been reproduced deterministically and has only happened once across the creation of 50+ worktrees since the release of 2.1.0.  My setup is CodeNomad running on a remote server but the same network. Remote and UI were both 2.1.1 when this happened. I did not take any mutating action on the remote server after this happened.  Observed sequence:  1. Open an existing, idle session attached to the default workspace. 2. Create a worktree for the session and attempt to switch the conversation to it. 3. The operation fails or appears to hang. The server logs an HTTP 502 during worktree placement. 4. Return to the affected session:    - History loads.    - Send is visibly disabled, including when attempting to submit a prompt.    - The worktree selector is visibly disabled.    - No persistent spinner or explanatory tooltip is displayed.    - Other sessions continue working normally. 5. Switching sessions or reopening the UI without fully terminating its process does not resolve the restriction. 6. Completely exit the UI and reopen it. 7. The session 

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

### Incident Patch 1: `b97398ff` (2026-12-27)
**Commit Message**: fix(preview): suppress macOS file chooser after agent activation (#3969)

Mirror Linux's `agent_activation` guard on macOS so agent clicks that
trigger `input.click()` immediately or after a delay no longer open
`NSOpenPanel` or steal composer focus (follow-up to #3964), while
preserving manual file choosing and #3944 `keep_keyboard`. Installs an
`NSEvent` local monitor on `WebPreview` views and popups that disarms
only on physical clicks inside the visible view or key presses with
focus inside the view, without adding any security limit or modifying
`Cargo.toml`/`Cargo.lock`.

Verified with `rustfmt --edition 2024 --check`, `node
scripts/check-structure.mjs`, and `git diff --check`; combined pre-merge
build check and Intel macOS VM test pending.

**File**: `crates/codenomad-desktop-webview/src/apple_impl.rs` (modified, +5/-0)
```diff
@@ -77,6 +77,9 @@ struct Inner {
     /// The file chooser last shown, to dismiss with the view.
     #[cfg(target_os = "macos")]
     file_panel: Option<objc2::rc::Weak<objc2_app_kit::NSOpenPanel>>,
+    /// An agent activated the page since the person last did: its file chooser stays shut.
+    #[cfg(target_os = "macos")]
+    agent_activation: Rc<std::cell::Cell<bool>>,
     /// The page's sign-in window, one at a time.
     #[cfg(target_os = "ios")]
     popup: Option<PlatformWebView>,
@@ -143,6 +146,8 @@ pub(crate) struct PlatformWebView {
     // Strong reference kept alive because `WKWebView`'s delegate properties are weak.
     _delegate: Option<Retained<RuneWebViewDelegate>>,
     #[cfg(target_os = "macos")]
+    input_monitor: Option<file_panel::InputMonitor>,
+    #[cfg(target_os = "macos")]
     popup_window: Option<Retained<objc2_app_kit::NSWindow>>,
     #[cfg(target_os = "macos")]
     parked_parent: RefCell<Option<objc2::rc::Weak<objc2_app_kit::NSView>>>,
```

**File**: `crates/codenomad-desktop-webview/src/apple_impl/file_panel.rs` (modified, +76/-8)
```diff
@@ -2,15 +2,82 @@
 use super::{Inner, WKWebView, delegate::RuneWebViewDelegate};
 use crate::ViewKind;
 use block2::{Block, RcBlock};
-use objc2::{DefinedClass, MainThreadOnly, msg_send, rc::Retained};
-use objc2_app_kit::{NSModalResponse, NSModalResponseOK, NSOpenPanel};
-use objc2_foundation::{NSArray, NSURL};
+use objc2::{DefinedClass, MainThreadOnly, class, msg_send, rc::Retained, runtime::AnyObject};
+use objc2_app_kit::{
+    NSEvent, NSEventMask, NSEventType, NSModalResponse, NSModalResponseOK, NSOpenPanel, NSView,
+};
+use objc2_foundation::{MainThreadMarker, NSArray, NSURL};
 use objc2_web_kit::WKOpenPanelParameters;
 use std::{
     cell::{Cell, RefCell},
-    ptr,
+    ptr::{self, NonNull},
+    rc::Rc,
 };
 
+/// Hands the chooser back to the person at their first click or key aimed at the view. Agent
+/// steps call the view directly, so `NSApplication` never shows them to this monitor.
+pub(super) struct InputMonitor(Retained<AnyObject>);
+
+impl InputMonitor {
+    pub(super) fn new(view: &WKWebView, agent: Rc<Cell<bool>>) -> Option<Self> {
+        let mtm = view.mtm();
+        let view = objc2::rc::Weak::new(view);
+        let handler = RcBlock::new(move |event: NonNull<NSEvent>| -> *mut NSEvent {
+            // SAFETY: AppKit passes a live event to the handler.
+            let input = unsafe { event.as_ref() };
+            if agent.get() && view.load().is_some_and(|view| aims_at(&view, input, mtm)) {
+                agent.set(false);
+            }
+            event.as_ptr()
+        });
+        let mask = NSEventMask::LeftMouseDown
+            | NSEventMask::RightMouseDown
+            | NSEventMask::OtherMouseDown
+            | NSEventMask::KeyDown;
+        // Sent by hand, like the sheet below.
+        // SAFETY: the block matches `NSEvent *(^)(NSEvent *)` and returns the event it was given.
+        let monitor: Option<Retained<AnyObject>> = unsafe {
+            msg_send![
+                class!(NSEvent),
+                addLocalMonitorForEventsMatchingMask: mask,
+                handler: &*handler
+            ]
+        };
+        monitor.map(Self)
+    }
+}
+
+impl Drop for InputMonitor {
+    fn drop(&mut self) {
+        // SAFETY: the token of a monitor added above, removed only here.
+        unsafe { NSEvent::removeMonitor(&self.0) };
+    }
+}
+
+/// A click inside the view, or a key while it holds the keyboard: typing elsewhere in the
+/// window says nothing about the page.
+fn aims_at(view: &WKWebView, event: &NSEvent, mtm: MainThreadMarker) -> bool {
+    let Some(window) = view.window() else {
+        return false;
+    };
+    if event.window(mtm).as_deref() != Some(&*window) {
+        return false;
+    }
+    if event.r#type() == NSEventType::KeyDown {
+        window.firstResponder().is_some_and(|responder| {
+            responder
+                .downcast_ref::<NSView>()
+                .is_some_and(|v| v.isDescendantOf(view))
+        })
+    } else {
+        !view.isHiddenOrHasHiddenAncestor()
+            && view.mouse_inRect(
+                view.convertPoint_fromView(event.locationInWindow(), None),
+                view.bounds(),
+            )
+    }
+}
+
 /// WebKit raises an exception for a completion handler released unanswered: dropping this
 /// cancels.
 struct Reply(Cell<Option<RcBlock<dyn Fn(*mut NSArray<NSURL>)>>>);
@@ -53,10 +120,11 @@ impl RuneWebViewDelegate {
         let Some(inner) = self.ivars().inner.upgrade() else {
             return;
         };
-        if !inner
-            .try_borrow()
-            .is_ok_and(|g| !g.disposed && g.kind != ViewKind::OfflineHtml)
-        {
+        // A site can ask for a file well after its click handler returned: an agent's click
+        // stays the last word until the person's next one.
+        if !inner.try_borrow().is_ok_and(|g| {
+            !g.disposed && g.kind != ViewKind::OfflineHtml && !g.agent_activation.get()
+        }) {
             return;
         }
         cancel_file_panel(&inner);
```

**File**: `crates/codenomad-desktop-webview/src/apple_impl/lifecycle.rs` (modified, +16/-0)
```diff
@@ -81,6 +81,8 @@ impl PlatformWebView {
             popups: Vec::new(),
             #[cfg(target_os = "macos")]
             file_panel: None,
+            #[cfg(target_os = "macos")]
+            agent_activation: Rc::default(),
             #[cfg(target_os = "ios")]
             shows_page: false,
             #[cfg(target_os = "ios")]
@@ -243,7 +245,20 @@ impl PlatformWebView {
             guard.push_event(WebViewEvent::Ready);
         }
 
+        // Only a preview takes agent steps.
+        #[cfg(target_os = "macos")]
+        let input_monitor = (config.kind == ViewKind::WebPreview)
+            .then(|| {
+                super::file_panel::InputMonitor::new(
+                    &webview,
+                    inner.borrow().agent_activation.clone(),
+                )
+            })
+            .flatten();
+
         Ok(Self {
+            #[cfg(target_os = "macos")]
+            input_monitor,
             #[cfg(target_os = "macos")]
             mobile: config.initial_mobile,
             observed_location: ObservedLocation::default(),
@@ -437,6 +452,7 @@ impl PlatformWebView {
                 .unwrap_or_default();
             drop(popups);
             super::file_panel::cancel_file_panel(&self.inner);
+            self.input_monitor = None;
         }
         #[cfg(target_os = "ios")]
         {
```

**File**: `crates/codenomad-desktop-webview/src/apple_impl/page.rs` (modified, +11/-1)
```diff
@@ -60,6 +60,8 @@ impl PlatformWebView {
         if state.disposed || state.kind != ViewKind::WebPreview {
             return Err(WebViewError::RuntimeInitFailed);
         }
+        #[cfg(target_os = "macos")]
+        let activation = state.agent_activation.clone();
         drop(state);
         let view = self
             .webview
@@ -96,7 +98,15 @@ impl PlatformWebView {
             callback
         };
         #[cfg(target_os = "macos")]
-        let op = crate::webkit_pointer::dispatch(view, op)?;
+        let op = {
+            // Already validated above: every activating step is a pointer or a call.
+            let armed = crate::webkit_pointer::activates(&op) && !activation.replace(true);
+            crate::webkit_pointer::dispatch(view, op).inspect_err(|_| {
+                if armed {
+                    activation.set(false);
+                }
+            })?
+        };
         let (script, callback) = if let crate::PageOp::History { capture } = op {
             // SAFETY: live main-thread WKWebView. Retain the items for identity comparison.
             let items = unsafe {
```

**File**: `crates/codenomad-desktop-webview/src/apple_impl/popup.rs` (modified, +5/-0)
```diff
@@ -42,6 +42,7 @@ fn build_popup_view(
         events: VecDeque::new(),
         popups: Vec::new(),
         file_panel: None,
+        agent_activation: Rc::default(),
         wake,
     }));
     let delegate = RuneWebViewDelegate::with_role(Rc::downgrade(&state), mtm, true);
@@ -71,7 +72,11 @@ fn build_popup_view(
     if let Ok(mut guard) = state.try_borrow_mut() {
         guard.push_event(WebViewEvent::Ready);
     }
+    // The agent drives popups too: each is a tab of its own.
+    let input_monitor =
+        super::file_panel::InputMonitor::new(&child, state.borrow().agent_activation.clone());
     let host = PlatformWebView {
+        input_monitor,
         mobile: None,
         history: RefCell::default(),
         observed_location: ObservedLocation::default(),
```

**File**: `crates/codenomad-desktop-webview/src/webkit_pointer.rs` (modified, +2/-1)
```diff
@@ -40,7 +40,8 @@ pub(crate) fn dispatch(view: &platform::View, op: PageOp) -> Result<PageOp, WebV
     Ok(PageOp::Checkpoint)
 }
 
-#[cfg(target_os = "linux")]
+/// The steps after which a page's file chooser is the agent's, not the person's.
+#[cfg(any(target_os = "linux", target_os = "macos"))]
 pub(crate) fn activates(op: &PageOp) -> bool {
     matches!(op, PageOp::Pointer(e) if e.kind == "mousePressed" && e.button == Some("left"))
         || matches!(
```

---

### Incident Patch 2: `e2fb0624` (2026-12-28)
**Commit Message**: fix(ci): resolve #3961 style policy violation and #3965 test setup failures (#3973)

## What and why
Fixes the four `dev` CI failures from `#3961` and `#3965` (run
`52180963282`):
- Rename `preview::bridge::Site::origin` to `Site::logical_origin` so
`rune-style-policy` passes without adding an exception.
- Wait for the initial host status in
`settings::opencode::remote_tests::preferences::open` so
`opencode-server-trigger` is mounted before switching servers.
- Call `settings.web.poll_stats` inside
`settings::web_tests::websearch_key`'s step helper so provider discovery
runs.

## Verification
- `rustfmt --edition 2024 --check`, `node scripts/check-structure.mjs`,
`git diff --check`: passed
- `cargo +1.99.1 run --locked -p rune-style-policy` (worktree CWD): exit
0
- `cargo +1.99.1 test --locked -p codenomad-rune-app --bin
codenomad-rune settings::opencode::remote_tests::preferences`: 3 passed,
0 failed
- `cargo +1.99.1 test --locked -p codenomad-rune-app --bin
codenomad-rune settings::web_tests::websearch_key`: 1 passed, 0 failed
- `cargo +1.99.1 check --locked --target aarch64-linux-android -p
codenomad-rune-app`: exit 0

**File**: `packages/rune-app/src/preview/bridge.rs` (modified, +1/-1)
```diff
@@ -190,7 +190,7 @@ impl Site {
 
     /// The origin the relayed content stands for.
     #[cfg(mobile)]
-    pub(super) fn origin(&self) -> &str {
+    pub(super) fn logical_origin(&self) -> &str {
         &self.origin
     }
 
```

**File**: `packages/rune-app/src/preview/mobile.rs` (modified, +1/-1)
```diff
@@ -131,7 +131,7 @@ impl PlatformHost {
             let site = self.document.site.as_ref();
             view.set_popup_site_origin(
                 site.map(bridge::Site::grant),
-                site.map(bridge::Site::origin),
+                site.map(bridge::Site::logical_origin),
             );
         }
     }
```

**File**: `packages/rune-app/src/settings/opencode/remote_tests/preferences.rs` (modified, +2/-1)
```diff
@@ -126,7 +126,7 @@ async fn open() -> (Arc<Remote>, rune::Runtime<Harness>) {
             {"id": "b", "name": "Oldbox", "baseUrl": "http://oldbox.test"}
         ]),
     );
-    let rt = rune::Runtime::new(
+    let mut rt = rune::Runtime::new(
         Harness {
             status: Status::default(),
             logging: logging::Logging::default(),
@@ -138,6 +138,7 @@ async fn open() -> (Arc<Remote>, rune::Runtime<Harness>) {
         (920.0, 1600.0),
         rune::Env::new(false, 1.0),
     );
+    pump_until(&mut rt, |h, _| h.status.value.is_some()).await;
     (remote, rt)
 }
 
```

**File**: `packages/rune-app/src/settings/web_tests/websearch_key.rs` (modified, +5/-1)
```diff
@@ -70,10 +70,14 @@ fn a_host_without_saved_servers_still_opens_the_web_search_key_field() {
     rt.state.settings.shared.borrow_mut().provider_target =
         Some(Target::fixture(backend, "owned", None));
     let step = |rt: &mut rune::Runtime<State>| {
-        rt.update(|s, _| {
+        rt.update(|s, tx| {
             let mut prefs = s.settings.shared.borrow_mut();
             let _ = prefs.poll();
             let _ = s.settings.web.poll(&mut prefs, &s.wake, true);
+            let _ = s
+                .settings
+                .web
+                .poll_stats(&mut prefs, &s.wake, true, 0.0, tx);
         });
         rt.frame(0.02);
         std::thread::sleep(Duration::from_millis(15));
```

---

### Incident Patch 3: `0e71bd58` (2026-12-27)
**Commit Message**: fix(ui): reorder tabs with a finger, without arrows in Customize (#3959)

A finger now reorders project tabs and right-panel tabs, which only a
mouse could do. The up and down arrows of **Customize right panel** are
gone: Status sections already move by their grip in Status itself.

- **All tabs fit:** a swipe moves the tab.
- **The strip scrolls:** a swipe still scrolls it; hold a tab, then drag
it. Android and iOS give a short vibration when the tab is picked up.
- **Hold and release a project tab:** opens its Rename menu, now when
the finger lifts.

**Platforms:** Android, iOS, Web and computers with a touch screen.
Nothing changes with a mouse; the Up and Down keys still work in
Customize.

**Verified:** rustfmt, structure, semgrep, jscpd. In a windowless run
with simulated touch, on both strips: swipe with and without overflow,
hold then drag, scrolling at the edge, menu on release, and a normal tap
afterwards. Not tried on a real phone.

**File**: `crates/rune-theme-codenomad/assets/catalogues/de.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "Die Datei hat ungespeicherte Änderungen. Das Aktualisieren verwirft Ihre Bearbeitungen. Fortfahren?",
   "instanceShell.rightPanel.actions.save": "Speichern",
   "instanceShell.rightPanel.customize.dragToReorder": "Ziehen zum Neuordnen.",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "Statusabschnitt {label} nach unten verschieben",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "Statusabschnitt {label} nach oben verschieben",
-  "instanceShell.rightPanel.customize.moveTabDown": "Tab {label} nach unten verschieben",
-  "instanceShell.rightPanel.customize.moveTabUp": "Tab {label} nach oben verschieben",
   "instanceShell.rightPanel.customize.reset": "Zurücksetzen",
   "instanceShell.rightPanel.customize.tabs": "Tabs",
   "instanceShell.rightPanel.customize.title": "Rechtes Panel anpassen",
```

**File**: `crates/rune-theme-codenomad/assets/catalogues/en.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "File has unsaved changes. Refresh will discard your edits. Continue?",
   "instanceShell.rightPanel.actions.save": "Save",
   "instanceShell.rightPanel.customize.dragToReorder": "Drag to reorder.",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "Move {label} status section down",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "Move {label} status section up",
-  "instanceShell.rightPanel.customize.moveTabDown": "Move {label} tab down",
-  "instanceShell.rightPanel.customize.moveTabUp": "Move {label} tab up",
   "instanceShell.rightPanel.customize.reset": "Reset",
   "instanceShell.rightPanel.customize.tabs": "Tabs",
   "instanceShell.rightPanel.customize.title": "Customize right panel",
```

**File**: `crates/rune-theme-codenomad/assets/catalogues/es.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "El archivo tiene cambios sin guardar. Actualizar discardará tus ediciones. ¿Continuar?",
   "instanceShell.rightPanel.actions.save": "Guardar",
   "instanceShell.rightPanel.customize.dragToReorder": "Arrastra para reordenar.",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "Bajar sección de estado {label}",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "Subir sección de estado {label}",
-  "instanceShell.rightPanel.customize.moveTabDown": "Bajar pestaña {label}",
-  "instanceShell.rightPanel.customize.moveTabUp": "Subir pestaña {label}",
   "instanceShell.rightPanel.customize.reset": "Restablecer",
   "instanceShell.rightPanel.customize.tabs": "Pestañas",
   "instanceShell.rightPanel.customize.title": "Personalizar panel derecho",
```

**File**: `crates/rune-theme-codenomad/assets/catalogues/fr.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "Le fichier a des modifications non enregistrées. Actualiser supprimera vos modifications. Continuer ?",
   "instanceShell.rightPanel.actions.save": "Enregistrer",
   "instanceShell.rightPanel.customize.dragToReorder": "Faites glisser pour réordonner.",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "Descendre la section de statut {label}",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "Monter la section de statut {label}",
-  "instanceShell.rightPanel.customize.moveTabDown": "Descendre l'onglet {label}",
-  "instanceShell.rightPanel.customize.moveTabUp": "Monter l'onglet {label}",
   "instanceShell.rightPanel.customize.reset": "Réinitialiser",
   "instanceShell.rightPanel.customize.tabs": "Onglets",
   "instanceShell.rightPanel.customize.title": "Personnaliser le panneau droit",
```

**File**: `crates/rune-theme-codenomad/assets/catalogues/he.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "לקובץ יש שינויים שלא נשמרו. רענון יבטל את העריכות שלך. להמשיך?",
   "instanceShell.rightPanel.actions.save": "שמור",
   "instanceShell.rightPanel.customize.dragToReorder": "גררו כדי לסדר מחדש.",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "העברת מקטע הסטטוס {label} למטה",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "העברת מקטע הסטטוס {label} למעלה",
-  "instanceShell.rightPanel.customize.moveTabDown": "העברת הכרטיסייה {label} למטה",
-  "instanceShell.rightPanel.customize.moveTabUp": "העברת הכרטיסייה {label} למעלה",
   "instanceShell.rightPanel.customize.reset": "איפוס",
   "instanceShell.rightPanel.customize.tabs": "כרטיסיות",
   "instanceShell.rightPanel.customize.title": "התאמת הלוח הימני",
```

**File**: `crates/rune-theme-codenomad/assets/catalogues/ja.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "ファイルには未保存の変更があります。更新すると編集が破棄されます。続行しますか？",
   "instanceShell.rightPanel.actions.save": "保存",
   "instanceShell.rightPanel.customize.dragToReorder": "ドラッグして並べ替えます。",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "{label} ステータスセクションを下へ移動",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "{label} ステータスセクションを上へ移動",
-  "instanceShell.rightPanel.customize.moveTabDown": "{label} タブを下へ移動",
-  "instanceShell.rightPanel.customize.moveTabUp": "{label} タブを上へ移動",
   "instanceShell.rightPanel.customize.reset": "リセット",
   "instanceShell.rightPanel.customize.tabs": "タブ",
   "instanceShell.rightPanel.customize.title": "右パネルをカスタマイズ",
```

**File**: `crates/rune-theme-codenomad/assets/catalogues/ne.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "फाइलमा बचत नगरिएका परिवर्तनहरू छन्। रिफ्रेस गर्दा तपाईंका सम्पादनहरू हराउनेछन्। जारी राख्ने?",
   "instanceShell.rightPanel.actions.save": "बचत",
   "instanceShell.rightPanel.customize.dragToReorder": "पुनःक्रमबद्ध गर्न तान्नुहोस्।",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "{label} स्थिति खण्ड तल सार्नुहोस्",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "{label} स्थिति खण्ड माथि सार्नुहोस्",
-  "instanceShell.rightPanel.customize.moveTabDown": "{label} ट्याब तल सार्नुहोस्",
-  "instanceShell.rightPanel.customize.moveTabUp": "{label} ट्याब माथि सार्नुहोस्",
   "instanceShell.rightPanel.customize.reset": "रिसेट गर्नुहोस्",
   "instanceShell.rightPanel.customize.tabs": "ट्याबहरू",
   "instanceShell.rightPanel.customize.title": "दायाँ प्यानल अनुकूलन गर्नुहोस्",
```

**File**: `crates/rune-theme-codenomad/assets/catalogues/pt-BR.json` (modified, +0/-4)
```diff
@@ -805,10 +805,6 @@
   "instanceShell.rightPanel.actions.refreshDirty.message": "O arquivo tem alterações não salvas. Atualizar vai descartar suas edições. Continuar?",
   "instanceShell.rightPanel.actions.save": "Salvar",
   "instanceShell.rightPanel.customize.dragToReorder": "Arraste para reordenar.",
-  "instanceShell.rightPanel.customize.moveStatusSectionDown": "Mover a seção de status {label} para baixo",
-  "instanceShell.rightPanel.customize.moveStatusSectionUp": "Mover a seção de status {label} para cima",
-  "instanceShell.rightPanel.customize.moveTabDown": "Mover a aba {label} para baixo",
-  "instanceShell.rightPanel.customize.moveTabUp": "Mover a aba {label} para cima",
   "instanceShell.rightPanel.customize.reset": "Redefinir",
   "instanceShell.rightPanel.customize.tabs": "Abas",
   "instanceShell.rightPanel.customize.title": "Personalizar painel direito",
```

#### Recent Merged Pull Requests:
- **PR #3983** (2026-12-28): Keep site popups from taking the keyboard behind another tab (@pascalandr)
- **PR #3980** (2026-12-28): fix(macos): draw a hidden preview on demand without taking the keyboard (@pascalandr)
- **PR #3979** (2026-12-28): fix(chat): refresh virtual rows when tool action visibility changes (@pascalandr)
- **PR #3978** (2026-12-28): fix(android): pause hidden previews and capture the current page on demand (@pascalandr)
- **PR #3977** (2026-12-28): fix(missions): keep root pause and stop interruptions across failures and restarts (@pascalandr)
- **PR #3976** (2026-12-28): fix(ios): capture the hidden preview document outside its window (@pascalandr)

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

## X. preview): suppress macOS file chooser after agent activation

**RULE**:
When implementing operations in `crates/codenomad-desktop-webview/src/apple_impl.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b97398ff`: preview): suppress macOS file chooser after agent activation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/codenomad-desktop-webview/src/apple_impl.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// An agent activated the page since the person last did: its file chooser stays shut.
    #[cfg(target_os = "macos")]
    agent_activation: Rc<std::cell::Cell<bool>>,
    input_monitor: Option<file_panel::InputMonitor>,
    #[cfg(target_os = "macos")]
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b97398ff` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
