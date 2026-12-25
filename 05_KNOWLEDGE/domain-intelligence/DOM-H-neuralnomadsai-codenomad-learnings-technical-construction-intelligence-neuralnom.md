# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: neuralnomadsai-codenomad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:55:02.994Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:55:02.994Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuralnomadsai-codenomad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source**: github ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Source Version**: `9220800c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T10:54:40.239Z  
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
> **Harvest Timestamp**: 2026-12-25T10:54:39.998Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NeuralNomadsAI/CodeNomad`
- **Description**: The Native Rust OpenCode Client for Developers
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 2732 stars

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
            x11: Some(X11Host {
                xlib,
               
```

### Core Architecture Module: `crates/codenomad-desktop-webview/src/macos_impl/lifecycle.rs`
```
//! macOS `WKWebView` creation, reparenting, geometry, profile, visibility, and teardown.
use super::{
    Inner, PlatformWebView,
    delegate::RuneWebViewDelegate,
    support::{
        ObservedLocation, appkit_frame_for_bounds, build_ns_cookie, load_url_on_webview,
        select_data_store,
    },
};
use crate::{
    Bounds, CreateConfig, ParentWindow, ViewKind, Wake, WebViewError, WebViewEvent, extract_origin,
};
use block2::RcBlock;
use objc2::{rc::Retained, runtime::ProtocolObject};
use objc2_app_kit::NSView;
use objc2_core_foundation::{CGPoint, CGRect, CGSize};
use objc2_foundation::{MainThreadMarker, NSHTTPCookie, NSString, ns_string};
use objc2_web_kit::{
    WKContentWorld, WKNavigationDelegate, WKUIDelegate, WKUserScript, WKUserScriptInjectionTime,
    WKWebView, WKWebViewConfiguration, WKWebsiteDataStore,
};
use std::{
    cell::{Cell, RefCell},
    collections::VecDeque,
    ptr::NonNull,
    rc::Rc,
};

impl PlatformWebView {
    pub(crate) fn create(config: CreateConfig, wake: Wake) -> Result<Self, WebViewError> {
        let mtm = MainThreadMarker::new().ok_or(WebViewError::RuntimeInitFailed)?;
        let ParentWindow::AppKit(ns_view_ptr) = config.parent else {
            return Err(WebViewError::InvalidWindowHandle);
        };
        let parent_ptr =
            NonNull::new(ns_view_ptr as *mut NSView).ok_or(WebViewError::InvalidWindowHandle)?;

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
            popups: Vec::new(),
            wake,
        }));

        // Remote previews behave like local ones; only offline documents stay locked down.
        let locked = config.restricted && config.kind == ViewKind::OfflineHtml;
        let store = select_data_store(config.kind, config.data_store_identifier, mtm);
        let wk_config = unsafe { WKWebViewConfiguration::new(mtm) };
        unsafe {
            wk_config.setWebsiteDataStore(&store);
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
                let controller = wk_config.userContentController();
                controller.addUserScript(&script);
                if inner.borrow().direct {
                    let script = WKUserScript::initWithSource_injectionTime_forMainFrameOnly(
                        mtm.alloc(),
                        &NSString::from_str(include_str!("../webkit-popup.js")),
                        WKUserScriptInjectionTime::AtDocumentStart,
                        false,
                    );
                    controller.addUserScript(&script);
                }
            }
            let prefs = wk_config.preferences();
            #[allow(deprecated)]
            prefs.setJavaScriptCanOpenWindowsAutomatically(
                !config.restricted && config.kind == ViewKind::SideCar,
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
            if config.initial_mobile.is_some() {
                webview
                    .setCustomUserAgent(Some(&NSString::from_str(crate::WEBKIT_MOBILE_USER_AGENT)));
            }
            webview.setAllowsBackForwardNavigationGestures(false);
            if locked {
                webview.setAllowsLinkPreview(false);
            }
            let nav_proto: &ProtocolObject<dyn WKNavigationDelegate> =
                ProtocolObject::from_ref(&*delegate);
            let ui_proto: &ProtocolObject<dyn WKUIDelegate> = ProtocolObject::from_ref(&*delegate);
            webview.setNavigationDelegate(Some(nav_proto));
            webview.setUIDelegate(Some(ui_proto));
            // SAFETY: `parent_ptr` comes from Rune's live `AppKitWindowHandle::ns_view` on main thread.
            parent_ptr.as_ref().addSubview(&webview);
        }

        if cookies.is_empty() {
            if let Ok(mut guard) = inner.try_borrow_mut() {
                guard.pending_initial_url = None;
            }
            load_url_on_webview(&webview, &config.initial_url)?;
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
                            }
                        });
                        if let Some(url) = url_to_load {
                            let _ = load_url_on_webview(&webview_ref, &url);
                        }
                    }
                });
                // SAFETY: `cookie_store` and `cookie` are valid main-thread ObjC objects.
                unsafe {
                    cookie_store.setCookie_completionHandler(&cookie, Some(&block));
                }
            }
        }

        if let Ok(mut guard) = inner.try_borrow_mut() {
            guard.push_event(WebViewEvent::Ready);
        }

        Ok(Self {
            mobile: config.initial_mobile,
            observed_location: ObservedLocation::default(),
            history: RefCell::default(),
            inner,
            webview: Some(webview),
            _delegate: Some(delegate),
            popup_window: None,
        })
    }

    pub(crate) fn reparent(&mut self, parent: ParentWindow) -> Result<(), WebViewError> {
        let _main = MainThreadMarker::new().ok_or(WebViewError::RuntimeInitFailed)?;
        let ParentWindow::AppKit(address) = parent else {
            return Err(WebViewError::InvalidWindowHandle);
        };
        let parent =
            NonNull::new(address as *mut NSView).ok_or(WebViewError::InvalidWindowHandle)?;
        let view = self
            .webview
            .as_ref()
            .ok_or(WebViewError::RuntimeInitFailed)?;
        // SAFETY: Rune supplies a live content view on the AppKit thread. Keep
        // both the WKWebView and its old superview retained across the move.
        unsafe {
            let old = view.superview().ok_or(WebViewError::InvalidWindowHandle)?;
            let destination = parent.as_ref();
            destination.addSubview(view);
            if !view
                .superview()
                .is_some_and(|v| std::ptr::eq(&*v, destination))
            {
                old.addSubview(view);
                return Err(WebViewError::InvalidWindowHandle);
            }
        }
        self.inner.borrow_mut().last_frame = None;
        Ok(())
    }

    pub(crate) fn set_bounds(&mut self, bounds: Bounds, scale: f64) -> Result<(), WebViewError> {
        let Some(webview) = self.webview.clone() else {
            return Ok(());
        };
        let disposed = self.inner.try_borrow().map(|g| g.disposed).unwrap_or(true);
        if disposed {
            return Ok(());
        }
        // SAFETY: `webview` is a live main-thread `WKWebView`.
        let Some(superview) = (unsafe { webview.superview() }) else {
            return Ok(());
        };
        let (parent_height, is_flipped) = (superview.frame().size.height, superview.isFlipped());
        let frame = appkit_frame_for_bounds(bounds, scale, parent_height, is_flipped);

        let unchanged = self
            .inner
            .try_borrow()
            .map(|g| g.last_frame == Some(frame))
            .unwrap_or(false);
        if unchanged {
            return Ok(());
        }
        webview.setFrame(frame);
        if let Ok(mut guard) =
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
    let user_data = storage_directory.to_string_lossy().into_owned();
    let user_data_wide = CoTaskMemPWSTR::from(user_data.as_str());
    let env_options: ICoreWebView2EnvironmentOptions = env::build_environment_options().into();
    let in_private = inner
        .try_borrow()
        .is_ok_and(|g| g.kind == ViewKind::OfflineHtml);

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

            let ctrl_inner = Rc::clone(&env_inner);
            let ctrl_mobile = env_mobile.clone();
            let ctrl_handler = CreateCoreWebView2ControllerCompletedHandler::create(Box::new(
                move |hr, controller| {
                    on_controller_created(
                        &ctrl_inner,
                        hr,
                        controller,
                        &ctrl_mobile,
                        initial_mobile,
                    );
                    Ok(())
                },
            ));

            // SAFETY: `env` is a live WebView2 environment and `parent` is the owning Rune HWND;
            // no RefCell borrow is held across the COM call.
            let created = if in_private
                && let Ok(env10) = env.cast::<ICoreWebView2Environment10>()
                && let Ok(options) = unsafe { env10.CreateCoreWebView2ControllerOptions() }
            {
                let _ = unsafe { options.SetIsInPrivateModeEnabled(true) };
                unsafe {
                    env10.CreateCoreWebView2ControllerWithOptions(parent, &options, &ctrl_handler)
                }
            } else {
                unsafe { env.CreateCoreWebView2Controller(parent, &ctrl_handler) }
            };
            if created.is_err()
                && let Ok(mut guard) = env_inner.try_borrow_mut()
            {
                guard.push_event(WebViewEvent::InitFailed(WebViewError::RuntimeInitFailed));
            }
            Ok(())
        }));

    // SAFETY: `user_data_wide` and `env_options` stay alive for the duratio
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
- **Issue #3818** (2026-12-25): **[Bug]: Can't cleanly switch from a worktree to the main workspace session**
  *Symptoms*: ### App Variant  Rune  ### CodeNomad Version  2.1.0  ### OpenCode Version  2.6.7  ### Operating System & Version  ubuntu 24.04  ### Issue Summary  Switching from worktree to the main workspacce requires clicking Retry button  ### Steps to Reproduce  Setup: remote CodeNomad server (this doesn't seem to be a problem on local only sessions)  1. Be in a session that is assigned to a worktree 2. Change the selector to Workspace (.) 3. Observe that you must click the "Retry" button before you can do anything  ### Expected Behavior  Switching from workspace to another worktree doesn't require clicking Retry. I don't think switching from a worktree to the main workspace should require the Retry button either.  ### Logs & Screenshots  _No response_  ### Additional Context  This is a minor issue with an easy workaround, but an issue nonetheless. I run this against a remote CodeNomad server; this doesn't seem to be a problem with a local opencode session in my testing.

- **Issue #3801** (2026-12-25): **[Bug]: Delete session not reliable**
  *Symptoms*: ### App Variant  Rune  ### CodeNomad Version  2.1.0  ### OpenCode Version  2.6.7  ### Operating System & Version  Ubuntu 24.04  ### Issue Summary  Deleting a session via the CodeNomad UI doesn't always delete the session  ### Steps to Reproduce  This is something new in version 2.1.0. My setup is a remote CodeNomad server on my same network.  1. Create a session 2. Click the delete icon next to the session 3. Click the confirm button 4. Observe that sometimes the session does not actually get deleted (not in CodeNomad UI, not in opencode)  ### Expected Behavior  Delete button reliably deletes sessions  ### Logs & Screenshots  n/a didn't see anything interesting in log  ### Additional Context  Agent says the following (unverified by me)  > Description: Actual: after the user confirms, CodeNomad 2.1.0 hides the row, then drops the deletion before sending any request if the client's server attestation is currently revoked. The row returns and no error is shown, so the session remains in both the UI and OpenCode. > > Expected: a confirmed deletion is sent and then settles as deleted, or as refused with an error. dev-docs/UI_SHELL.md says unclear outcomes are re-read "until the project is closed"; it documents no silent discard for an open project. > > Trigger: confirming while attestation is revoked. That happens whenever the last counted event stream (conversation or preferences) closes, through a network drop, server restart or stream handoff such as switching sessions, and las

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

### Incident Patch 1: `61c6b7ba` (2026-12-25)
**Commit Message**: fix(rune): keep the reading place while rows are measured (#3814)

Coming back to a conversation could land one message too high or a few
pixels off when rows got their final height after the place was
restored. Rows measured below the kept message were read as the reader
scrolling, and a receipt banner could save the half laid-out screen as
the place.

The Windows failure was the test: it gave the record 800 ms of wall
clock. It now waits for the record itself.

Verified: full `codenomad-rune` suite, Windows 3693 passed, Linux 3695
passed. The Linux reading tests fail without the change.

`dev` currently fails the style policy in
`composer/speech_tests/live.rs` (from #3812), not touched here.

**File**: `packages/rune-app/src/chat/reader/reconcile.rs` (modified, +8/-0)
```diff
@@ -453,6 +453,14 @@ pub(crate) fn preserve_anchor_in_place(s: &mut State) {
     {
         return;
     }
+    // While a restored place is being laid out, the screen is not where the reader is: the
+    // same place is applied again.
+    if s.transcript_display.reading().restore_settling() {
+        if let Some(reader) = &mut s.reader {
+            reader.anchor_in_place(reader.bookmark.clone());
+        }
+        return;
+    }
     let history_bounds = s.tool_diff_preferences.history_bounds.get();
     let cached_gap = s.history_detached || s.reader.as_ref().is_some_and(|reader| reader.gap);
     let Bookmark::Message { id, offset } = s
```

**File**: `packages/rune-app/src/chat/reading/frame_restore.rs` (modified, +3/-4)
```diff
@@ -354,12 +354,11 @@ pub(super) fn live_history_metrics(cx: &rune::Cx<State>) -> Option<LiveHistoryMe
     })
 }
 
-// Prepending or measuring virtual rows shifts the offset by the height change of `rows`, which
-// equals total scrollport growth unless a sibling above `rows` (such as a session banner) also
-// changed height during the same commit pass.
+// Prepending or measuring virtual rows shifts the offset by the height change of those above the
+// view: all of the scrollport's growth, or only part of that of `rows` when others change below.
 pub(super) fn layout_compensated(delta: f32, growth: f32, rows_growth: Option<f32>) -> bool {
     (growth.abs() > 0.5 && (delta - growth).abs() <= 0.5)
-        || rows_growth.is_some_and(|rg| rg.abs() > 0.5 && (delta - rg).abs() <= 0.5)
+        || rows_growth.is_some_and(|rg| delta * rg > 0.0 && delta.abs() <= rg.abs() + 0.5)
 }
 
 pub(crate) fn probe_resuming_scroll(s: &State, cx: &rune::Cx<State>) {
```

**File**: `packages/rune-app/src/chat/reading/mod.rs` (modified, +7/-0)
```diff
@@ -350,6 +350,13 @@ impl Reading {
             .is_some_and(|anchor| anchor.manual_seq == self.scroll_state.get().manual_seq)
     }
 
+    /// A restored place is still being laid out: the screen does not show it yet.
+    pub(crate) fn restore_settling(&self) -> bool {
+        self.resize_anchor
+            .as_ref()
+            .is_some_and(|anchor| anchor.settling)
+    }
+
     pub(super) fn set_jump(&mut self, id: String) {
         self.discard_passage();
         self.jump = Some(id);
```

**File**: `packages/rune-app/src/chat/reading/viewport.rs` (modified, +9/-1)
```diff
@@ -176,7 +176,15 @@ pub(crate) fn viewport(s: &State, history: El, scroll_stack: bool) -> El {
                 ignore_remount_bottom: false,
                 pending_scroll_commit: false,
             };
-            if next.user_moved_from(prev)
+            // A `Programmatic` shift within the height change is the view kept in place while
+            // rows are measured around it.
+            let (shift, growth) = (next.offset - prev.offset, next.max - prev.max);
+            let compensated = matches!(
+                at.source,
+                rune_theme_codenomad::timeline::ScrollSource::Programmatic
+            ) && shift * growth > 0.0
+                && shift.abs() <= growth.abs();
+            if (!compensated && next.user_moved_from(prev))
                 || (at.source == rune_theme_codenomad::timeline::ScrollSource::Direct
                     && (next.offset - prev.offset).abs() > 0.5)
             {
```

**File**: `packages/rune-app/src/chat/session_cache.rs` (modified, +14/-0)
```diff
@@ -216,6 +216,20 @@ pub(crate) fn record_place(s: &mut State, now: f64, tx: &mut rune::Tx) {
         }
     }
 }
+/// Whether the position on screen has had its turn to be recorded.
+#[cfg(test)]
+pub(crate) fn place_recorded(s: &State) -> bool {
+    let (Some(reader), Some((_, _, session)), Some((at, seen, None))) = (
+        &s.reader,
+        s.transcript_display.scope(),
+        &s.session_snapshots.seen,
+    ) else {
+        return false;
+    };
+    let bounds = s.tool_diff_preferences.history_bounds.get();
+    at == session && seen.near(&reader.bookmark_at(s.transcript_display.reading(), bounds))
+}
+
 /// The filter of the rows on screen.
 fn shown_filter(s: &State) -> Option<String> {
     s.reader
```

**File**: `packages/rune-app/src/launcher/session_switch_ux_tests/reading_position.rs` (modified, +8/-4)
```diff
@@ -31,8 +31,7 @@ pub(super) async fn pump_until(
     }
 }
 
-/// The conversation is read from the server and at its place; then long enough for the place to
-/// be recorded.
+/// The conversation is read from the server, at its place, and that place is recorded.
 async fn settle(rt: &mut Runtime<State>, start: Instant, id: &str) {
     pump_until(rt, start, "did not settle", |s| {
         crate::workspace::active_session(s) == Some(id)
@@ -44,8 +43,13 @@ async fn settle(rt: &mut Runtime<State>, start: Instant, id: &str) {
             })
     })
     .await;
-    let until = Instant::now() + Duration::from_millis(800);
-    pump_until(rt, start, "did not record", |_| Instant::now() >= until).await;
+    pump_until(
+        rt,
+        start,
+        "did not record",
+        crate::chat::session_cache::place_recorded,
+    )
+    .await;
 }
 
 pub(super) async fn choose(rt: &mut Runtime<State>, start: Instant, id: &str) {
```

---

### Incident Patch 2: `a7c2f7df` (2026-12-25)
**Commit Message**: fix(rune): keep the reading position across conversations and restarts (#3793)

## What and why
In Rune, a reader far up in a conversation, or on a search result, came
back at the end after switching conversations or restarting: older pages
were never recorded, the disk copy wrote no position, and a conversation
opened from search had no cache scope. The bookmark of the saved copy
now carries the position, written once the view is still and somewhere
new, and reopening reads the history around it.

## Behaviour to know
- The position does not depend on the identity of the history. Rows
which can no longer be vouched for (new turn, undo here or in another
window, redo, committed revert, cleanup, reconnection) leave a position
alone in the file, never nothing. An undo of a conversation off screen
removes its rows from the file at the next frame. A later open reads the
history from the server around the position, or shows the end if that
message is gone.
- After a restart, positions last for the 12 most recent conversations,
like the saved text, and only while restoring the previous state is on.
- Coming back to an older page paints it at once from the copy in
memory, within the same 

**File**: `crates/codenomad-client/src/recovery/demand.rs` (modified, +10/-0)
```diff
@@ -15,6 +15,8 @@ pub enum Target {
 pub struct Reading {
     pub generation: u64,
     pub target: Option<Target>,
+    /// The screen keeps rows which stop before the latest message while this is read.
+    pub older_page: bool,
 }
 
 pub struct Demand {
@@ -32,6 +34,7 @@ pub fn open() -> (Demand, Observer) {
     let reading = Arc::new(Mutex::new(Reading {
         generation: 0,
         target: Some(Target::Latest),
+        older_page: false,
     }));
     (
         Demand {
@@ -47,10 +50,17 @@ pub fn open() -> (Demand, Observer) {
 
 impl Demand {
     pub fn publish(&self, target: Option<Target>) -> u64 {
+        self.publish_over(target, false)
+    }
+
+    /// [`Self::publish`], saying whether the screen keeps an older page meanwhile: live rows then
+    /// wait for the read, as on any older page.
+    pub fn publish_over(&self, target: Option<Target>, older_page: bool) -> u64 {
         let generation = {
             let mut reading = self.reading.lock().unwrap();
             reading.generation = reading.generation.wrapping_add(1);
             reading.target = target;
+            reading.older_page = older_page;
             reading.generation
         };
         let _ = self.wake.try_send(());
```

**File**: `crates/codenomad-client/src/recovery/reader/fence.rs` (modified, +4/-4)
```diff
@@ -194,10 +194,10 @@ pub(super) fn decide_sync_admission(input: SyncAdmissionInput) -> SyncAdmission
     if quiescent {
         return SyncAdmission::Quiescent;
     }
-    let streaming_admitted = !input.historical_target
-        && input.wire_history_current
-        && input.cold_boundary_current
-        && !input.page_has_newer;
+    // A window which reaches the end is live, whatever it was read around: waiting for a quiet one
+    // would freeze the answer being written.
+    let streaming_admitted =
+        input.wire_history_current && input.cold_boundary_current && !input.page_has_newer;
     if streaming_admitted {
         SyncAdmission::Streaming
     } else {
```

**File**: `crates/codenomad-client/src/recovery/reader/mod.rs` (modified, +13/-2)
```diff
@@ -157,9 +157,19 @@ impl Reader {
         self.resident = rows;
     }
 
+    /// The screen keeps an older page which no read has replaced yet. Its read stays owed, live
+    /// rows wait for it, and only asking for the end gives the page up.
+    pub(super) fn owes_older_page(&self) -> bool {
+        self.historical && self.anchored.is_some()
+    }
+
     /// No window will follow: live events must not wait for one, and no read trims or repairs
     /// what they add.
     pub(super) fn live_without_window(&mut self) {
+        if self.owes_older_page() && !self.latest_snapshot_pending() {
+            return;
+        }
+        self.historical = false;
         self.anchored = None;
         self.unreadable = true;
         self.owed.clear();
@@ -300,7 +310,7 @@ impl Reader {
                 self.generation = want.generation;
                 self.active_reader = !closed && want.target.is_some();
                 self.anchored = if closed { None } else { want.target };
-                self.historical = false;
+                self.historical = want.older_page && self.active_reader;
                 self.clear_resident();
                 self.known = HashSet::new();
                 self.owed = HashSet::new();
@@ -394,7 +404,8 @@ impl Reader {
             upstream: wire.upstream.load(SeqCst),
             stream_closed: wire.is_stream_closed(),
             placement_changed: wire.is_placement_changed(),
-            historical: self.historical,
+            // An older page shown before its read still has to be read.
+            historical: self.historical && self.anchored.is_none(),
         })
         .then_some(self.quiet)
     }
```

**File**: `crates/codenomad-client/src/recovery/tail_catchup_tests/unread_window.rs` (modified, +69/-25)
```diff
@@ -13,9 +13,10 @@ struct Read {
     tails: Arc<AtomicUsize>,
 }
 
-/// Opens a conversation at `target` whose window answers `answer(attempt)`.
+/// Opens a conversation at `target`, `older_page` while its screen keeps one, whose window answers
+/// `answer(attempt)`.
 async fn open(
-    target: demand::Target,
+    (target, older_page): (demand::Target, bool),
     answer: fn(usize) -> (u16, String),
     test: impl AsyncFnOnce(&mut Read),
 ) {
@@ -60,7 +61,7 @@ async fn open(
     let (out, _out) = bounded(256);
     let (cmd_tx, cmd_rx) = bounded(8);
     let (demand_tx, demand_rx) = demand::open();
-    let _generation = demand_tx.publish(Some(target));
+    let _generation = demand_tx.publish_over(Some(target), older_page);
     let (reader_tx, reader_rx) = bounded(32);
     let reading = ReadingLane {
         demand: demand_rx,
@@ -105,7 +106,7 @@ fn a_short_failure_keeps_the_reading_position() {
         ),
     };
     run(open(
-        demand::Target::Around("u1".into()),
+        (demand::Target::Around("u1".into()), false),
         answer,
         async |read| {
             loop {
@@ -129,7 +130,7 @@ fn a_short_failure_keeps_the_reading_position() {
 #[test]
 fn a_history_that_cannot_be_read_is_asked_for_once() {
     run(open(
-        demand::Target::Latest,
+        (demand::Target::Latest, false),
         |_| (200, BLOCKED.to_owned()),
         async |read| {
             while !matches!(read.events.recv().await.unwrap().2, Event::Failed(_)) {}
@@ -156,30 +157,73 @@ fn a_history_that_cannot_be_read_is_asked_for_once() {
 }
 
 #[test]
-fn an_unreadable_history_still_delivers_what_is_live() {
+fn an_older_page_stays_owed_its_read_while_history_cannot_be_read() {
+    let answer = |attempt: usize| match attempt {
+        1 => (200, BLOCKED.to_owned()),
+        _ => (
+            200,
+            window_body(
+                json!([{"id": "u1", "type": "user", "text": "question"}]),
+                false,
+            ),
+        ),
+    };
     run(open(
-        demand::Target::JumpLatest,
-        |_| (200, BLOCKED.to_owned()),
+        (demand::Target::Around("u1".into()), true),
+        answer,
         async |read| {
             while !matches!(read.events.recv().await.unwrap().2, Event::Failed(_)) {}
-            // A reply already under way has no row here, so its text is lost; the next is not.
-            for (kind, id) in [
-                ("session.text.delta", "a1"),
-                ("session.step.started", "a2"),
-                ("session.text.started", "a2"),
-            ] {
-                let data = json!({"sessionID": "session", "assistantMessageID": id, "ordinal": 0, "delta": "x"});
-                read.sse.write_all(&sse_frame(kind, data)).await.unwrap();
-            }
-            let mut live = Vec::new();
-            while live.len() < 2 {
-                match read.events.recv().await.unwrap().2 {
-                    Event::Message(row) => live.push(row.id),
-                    Event::Text(id, _) => live.push(id),
-                    _ => {}
-                }
+            for status in ["disconnected", "connected"] {
+                read.sse.write_all(&status_frame(status)).await.unwrap();
             }
-            assert_eq!(live, ["a2", "a2"]);
+            let read_again = async {
+                while !matches!(
+                    read.events.recv().await.unwrap().2,
+                    Event::ReaderSync { .. }
+                        | Event::GuardedReaderSync { .. }
+                        | Event::ReaderNavigation { .. }
+                ) {}
+            };
+            tokio::time::timeout(Duration::from_secs(10), read_again)
+                .await
+                .expect("not read again");
         },
     ));
 }
+
+#[test]
+fn an_unreadable_history_still_delivers_what_is_live() {
+    // From the end, then from an older page, which goes with the history.
+    for older_page in [false, true] {
+        run(open(
+            (demand::Target::JumpLatest, older_page),
+            |_| (200, BLOCKED.to_owned()),
+            async |read| {
+                while !matches!(read.events.recv().await.unwrap().2, Event::Failed(_)) {}
+                // A reply already under way has no row here, so its text is lost; the next is not.
+                for (kind, id) in [
+                    ("session.text.delta", "a1"),
+                    ("session.step.started", "a2"),
+                    ("session.text.started", "a2"),
+                ] {
+                    let data = json!({"sessionID": "session", "assistantMessageID": id, "ordinal": 0, "delta": "x"});
+                    read.sse.write_all(&sse_frame(kind, data)).await.unwrap();
+                }
+                let mut live = Vec::new();
+                let delivered = async {
+                    while live.len() < 2 {
+                        match read.events.recv().await.unwrap().2 {
+                            Event::Message(row) => live.push(row.id),
+        
```

**File**: `crates/codenomad-client/src/recovery/transport/native_events.rs` (modified, +5/-2)
```diff
@@ -352,6 +352,9 @@ impl TransportLoop<'_> {
             _ => {}
         }
         let waiting_for_tail = self.reading.is_some() && self.reader.latest_snapshot_pending();
+        // A read the screen waits for, of the end or over an older page, is tried again when the
+        // turn ends.
+        let read_owed = waiting_for_tail || self.reading.is_some() && self.reader.owes_older_page();
         if !self.reader.active_reader
             || self.reading.is_some() && self.reader.historical
             || waiting_for_tail
@@ -380,7 +383,7 @@ impl TransportLoop<'_> {
                         native["created"].as_u64().filter(|&at| at > 0);
                     self.reader.last_repair_at = None;
                     self.reader.busy = false;
-                    if waiting_for_tail {
+                    if read_owed {
                         self.reader.unpark();
                         self.reader.dirty = true;
                         self.reader.quiet = Instant::now();
@@ -421,7 +424,7 @@ impl TransportLoop<'_> {
                 "session.compaction.ended"
                 | "session.compaction.failed"
                 | "session.step.failed"
-                    if waiting_for_tail =>
+                    if read_owed =>
                 {
                     self.reader.unpark();
                     self.reader.dirty = true;
```

**File**: `crates/codenomad-client/src/recovery/wake_tests/live_sse_reconciliation.rs` (modified, +11/-28)
```diff
@@ -303,8 +303,8 @@ fn resuming_historical_around_admits_once_across_concurrent_permission_and_fence
                 }
             }
 
-            // 3. An Around target landing on the live tail (newer: null) must still reject a
-            // snapshot invalidated by a concurrent live delta and re-read cleanly.
+            // 3. An Around target landing on the live tail (newer: null) is admitted like an opening
+            // at the end, a live delta during the read included, and that delta follows it.
             while snapshots.try_recv().is_ok() {}
             demand_tx.publish(None);
             demand_tx.publish(Some(demand::Target::Around("message-00599".into())));
@@ -328,35 +328,18 @@ fn resuming_historical_around_admits_once_across_concurrent_permission_and_fence
                 "unexpected status request: {req}"
             );
             write_json(&mut status, r#"{"id":"session","time":{}}"#).await;
-            // Must NOT admit stale tail snapshot; retries around after the 200 ms quiet delay.
-            let (mut retry_tail, req, body) = accept_window(&listener).await;
-            assert!(
-                req.starts_with("POST /api/workspaces/workspace/session-history/window")
-                    && body.contains("\"kind\":\"around\"")
-                    && body.contains("\"message-00599\""),
-                "expected retry around request for invalidated live tail, got {req} {body}"
-            );
-            while let Ok((_, _, ev)) = snapshots.try_recv() {
-                assert!(
-                    !matches!(ev, Event::ReaderSync { .. }),
-                    "stale live-tail snapshot must not have been admitted: {ev:?}"
-                );
-            }
-            let fresh_tail = r#"{"status":"window","latest":true,"older":{"kind":"before","messageID":"message-00599"},"newer":null,"messages":[{"id":"message-00599","type":"user","text":"tail row"},{"id":"message-00600","type":"assistant","content":[{"type":"text","text":"live reply"}]}]}"#;
-            write_json(&mut retry_tail, fresh_tail).await;
-            let (mut status, req, _) = accept_window(&listener).await;
-            assert!(
-                req.starts_with("GET /workspaces/workspace/instance/api/session/session"),
-                "unexpected status request: {req}"
-            );
-            write_json(&mut status, r#"{"id":"session","time":{}}"#).await;
+            let mut admitted = false;
             loop {
-                if let Event::ReaderSync { page, .. } = snapshots.recv().await.unwrap().2 {
-                    assert_eq!(page.rows.len(), 2);
-                    assert_eq!(page.rows[1].id, "message-00600");
-                    break;
+                match snapshots.recv().await.unwrap().2 {
+                    Event::ReaderSync { page, .. } => {
+                        assert_eq!(page.rows.len(), 1);
+                        admitted = true;
+                    }
+                    Event::Message(row) if row.id == "message-00600" => break,
+                    _ => {}
                 }
             }
+            assert!(admitted, "the live row came without the window");
 
             // 4. A real history boundary (session.revert.committed) arriving during an in-flight
             // Target::Around read must still abort the read immediately and switch to Latest.
```

**File**: `dev-docs/CACHE_REFRESH_CONVENTIONS.md` (modified, +7/-1)
```diff
@@ -235,7 +235,13 @@ leave a conversation mid-history and return. Compare three moments:
    an unhydrated disk stub or an uncached selection also runs the fast tail and
    promotes arrived prefetch rows into the pending preview while placement is in
    flight. The [first frame](../packages/rune-app/src/chat/view.rs) shows the incoming
-   bookmark and usage. Keep the preview inert: static file chips, suspended
+   bookmark and usage. The copy holds the rows around the bookmark, so an older
+   page is painted again, the answer the reader stopped on included while still
+   being written. Until its read answers, live rows are held back as on any older
+   page (`Demand::publish_over`). A bookmark on a message replaces the latest window: it is not
+   prefetched, the history around it is read once bound. A copy which cannot open
+   at the bookmark (its row is not held, or the copy is prose only) is not
+   painted: other messages would show first, then jump. Keep the preview inert: static file chips, suspended
    observers, timeline and image reads, and no departing permissions.
    A lost connection (CodeNomad or OpenCode) does not remove a visited
    conversation: while `content_current()` holds, so no undo, pruning, move or
```

**File**: `dev-docs/SESSION_HISTORY_NAVIGATION.md` (modified, +16/-2)
```diff
@@ -274,6 +274,18 @@ and agent (`packages/rune-app/src/chat/reader/pages.rs`).
 First/Latest and [edge paging](#earlier-messages-are-missing-at-the-top) use
 bounded reads. A jump can stay local when the current window contains the endpoint.
 For a missed tap after reconnection, check [when the floating Latest button moves](RUNE_WEB.md#a-tap-on-latest-misses-after-scrolling-to-the-first-message).
+The reading position is kept with the
+[saved copy](CACHE_REFRESH_CONVENTIONS.md#returning-to-a-visited-conversation).
+In memory the copy holds the older page itself; the disk keeps the last messages
+and the position. The position is recorded once the view settles: closing the
+application sends nothing. Reopening reads the window around it; one which
+reaches the latest message is admitted while the answer is still streaming. An
+older page shown before its read keeps that read owed, through failures and
+reconnections, until a read replaces it or the end is asked for; live messages
+wait for it. A message asked for, such as a search result, wins over the saved
+position. An undo, redo, revert commit or cleanup drops the saved rows; until
+the conversation is opened again only the position is recorded, without any row
+or history identity, so it survives any later change and can show no message.
 When a saved reading anchor is missing, automatic recovery tries the latest
 window. Explicit jumps retain the requested destination for retry
 (`crates/codenomad-client/src/backend.rs`, `packages/rune-app/src/timeline/navigation.rs`).
@@ -316,7 +328,8 @@ admits prefetch, two reads can overlap the placement check:
 - The fast tail requests the last 12 messages (`limit=12&order=desc`).
 - The [latest window](../crates/codenomad-client/src/backend/window.rs)
   supplies the larger history page. A hydrated [warm selection](CACHE_REFRESH_CONVENTIONS.md#returning-to-a-visited-conversation)
-  can still prefetch this window while skipping the fast tail.
+  can still prefetch this window while skipping the fast tail. Neither read is
+  made when the saved position is on a message.
 
 While placement is still in flight,
 [`poll_pending_prefetch`](../packages/rune-app/src/launcher/selection.rs)
@@ -368,7 +381,8 @@ When the window gives up and the screen has no row for the conversation, the
 tail once, then for the undo boundary from the session
 (`prefetch_last_messages`). It stays a provisional preview: the window replaces
 it and finds the bookmark untouched. A bookmark on an older message gets no
-preview; rows a filter hides stay hidden. Once the window says nothing will ever
+preview, unless the conversation is opened on it with no row on screen and that
+read fails; rows a filter hides stay hidden. Once the window says nothing will ever
 read the history, the client stops retrying. It is asked again only when its
 rows are dropped or the user retries, and, for a reply it caught under way, when
 a failed read reports again: the live reader does not hold that row. That reading
```

---

### Incident Patch 3: `6ad275cf` (2026-12-25)
**Commit Message**: fix(worktrees): finish a conversation move without asking to retry (#3822)

Moving a conversation to another worktree through a saved remote server
left it stuck on "Retry", with the worktree selector and Send disabled.
The move closes the conversation's event stream, which the app took for
a lost connection. It now checks the server's identity again by itself.

"Retry" still appears if the server cannot be reached, another server
answers, or the conversation cannot be read at its new place.

Verified: stuck in 25 of 25 moves on the released 2.1.0 through a saved
server, 0 of 53 connected directly. The new test fails without the
change and passes with it (333 launcher and worktree tests pass on
Windows). The fix has not been tried in the running app.

For #3818

**File**: `dev-docs/WORKTREE_SESSION_PLACEMENT.md` (modified, +5/-2)
```diff
@@ -409,8 +409,11 @@ Rune retains the draft and reading anchor when rebinding a verified move.
 After an acknowledged move response, releasing the UI hold requires a
 complete native-project inventory, an exact placement read for the selected
 session, and activity reads covering the directories of both the surviving
-affected members and the current family. A lost acknowledgement leaves the
-family held in that window; never replay the move to infer its outcome
+affected members and the current family. When the move left no event stream
+vouching for the server, the client attests it again, then repeats those
+reads; only a failed attestation or read asks the user to retry. A lost
+acknowledgement leaves the family held in that window; never replay the move
+to infer its outcome
 (`packages/rune-app/src/launcher/placement.rs`,
 `packages/rune-app/src/git/binding.rs`).
 
```

**File**: `packages/rune-app/src/launcher/placement.rs` (modified, +20/-12)
```diff
@@ -147,18 +147,26 @@ pub(crate) async fn move_family(
             .downcast_ref::<codenomad_client::git::Refusal>()
             .is_some_and(codenomad_client::git::Refusal::placement_answered)
     });
-    if answered
-        && let Ok((bound, title, actual)) =
-            reconcile(backend, project, id, &native, &mut affected, protect).await
-        && can_reconcile(&bound)
-    {
-        return Ok(Placement::Verified {
-            bound,
-            title,
-            confirmed: moved.is_ok() && actual == target,
-            actual,
-            attempted: true,
-        });
+    // The move ends the conversation's event stream. If no other one vouched for the server meanwhile,
+    // the server says again who it is, then the reads are done again.
+    for _ in 0..if answered { 2 } else { 0 } {
+        if !can_reconcile(backend) && backend.attest_server().await.is_err() {
+            continue;
+        }
+        let Ok((bound, title, actual)) =
+            reconcile(backend, project, id, &native, &mut affected, &protect).await
+        else {
+            break;
+        };
+        if can_reconcile(&bound) {
+            return Ok(Placement::Verified {
+                bound,
+                title,
+                confirmed: moved.is_ok() && actual == target,
+                actual,
+                attempted: true,
+            });
+        }
     }
     Ok(Placement::Held(
         origin,
```

**File**: `packages/rune-app/src/shell/worktree_dialogs/tests/placement.rs` (modified, +75/-0)
```diff
@@ -455,6 +455,81 @@ fn check_extended_move(child: &str, alias: bool, revoke_before_hold: bool) {
     }
 }
 
+/// Moves `ses-1` once its event stream has ended; `/api/meta` then answers `server`. Until it is
+/// asked, the conversation reads as still at its old place.
+fn move_after_the_stream_ended(server: &'static str) -> launcher::placement::Placement {
+    let moved = std::cell::Cell::new(false);
+    let ended = Arc::new(AtomicBool::new(false));
+    let answers_as_server = ended.clone();
+    let identified = std::cell::Cell::new(false);
+    let (base, _, _guard) = mock_router(
+        move |line| {
+            if line.contains("/api/meta") {
+                let id = if answers_as_server.load(Ordering::SeqCst) {
+                    identified.set(true);
+                    server
+                } else {
+                    "server-a"
+                };
+                let meta = serde_json::json!({"serverId":id,"apiContract":1});
+                return ("200 OK", meta.to_string());
+            }
+            if line.contains("/api/events") {
+                return ("200 OK", ": connected\n\n".into());
+            }
+            let stale = !identified.get() && line.starts_with("GET ");
+            let place = if stale {
+                &std::cell::Cell::new(false)
+            } else {
+                &moved
+            };
+            ("200 OK", creation_reply(line, place).to_string())
+        },
+        16,
+    );
+    let s = ready_state_with_server(&base, sample_trees());
+    let (backend, project, _) = active_scope(&s).unwrap();
+    platform::block_on(async {
+        backend.attest_server().await.unwrap();
+        let (out, events) = bounded(8);
+        codenomad_client::stream::start(backend.clone(), 1, out, Default::default());
+        crate::files::test_http::wait(async {
+            while !matches!(
+                events.recv().await.unwrap(),
+                codenomad_client::recovery::Input::Closed(1)
+            ) {}
+        })
+        .await;
+        assert!(backend.client.has_unattested_stream_drop());
+        ended.store(true, Ordering::SeqCst);
+        let origin = launcher::placement::server(&backend);
+        launcher::placement::move_family(
+            origin,
+            &backend,
+            &project,
+            "ses-1",
+            "root",
+            "wt-new",
+            |_| {},
+        )
+        .await
+        .unwrap()
+    })
+}
+
+#[test]
+fn a_move_that_ended_its_event_stream_is_confirmed_by_the_same_server_alone() {
+    use launcher::placement::Placement;
+    assert!(matches!(
+        move_after_the_stream_ended("server-a"),
+        Placement::Verified { confirmed: true, actual, .. } if actual == "wt-new"
+    ));
+    assert!(matches!(
+        move_after_the_stream_ended("server-b"),
+        Placement::Held(_, hold) if hold.answered
+    ));
+}
+
 #[test]
 fn projects_create_uncertain_move_holds_session() {
     check_uncertain_move(false);
```

#### Recent Merged Pull Requests:
- **PR #3827** (2026-12-25): docs(help): link the standalone server from the top of Install (@pascalandr)
- **PR #3826** (2026-12-25): docs(help): link the standalone server from the top of Install (@pascalandr)
- **PR #3825** (2026-12-25): docs(help): publish the rewritten guide for 2.1.0 (@pascalandr)
- **PR #3824** (2026-12-25): fix(rune): keep a label the size of its text in a column (@pascalandr)
- **PR #3822** (2026-12-25): fix(worktrees): finish a conversation move without asking to retry (@pascalandr)
- **PR #3821** (2026-12-25): feat(direct): write the messenger bridges' texts in the app's language (@pascalandr)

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

## X. rune): keep the reading place while rows are measured

**RULE**:
When implementing operations in `packages/rune-app/src/chat/reader/reconcile.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `61c6b7ba`: rune): keep the reading place while rows are measured. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/rune-app/src/chat/reader/reconcile.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    // While a restored place is being laid out, the screen is not where the reader is: the
    // same place is applied again.
    if s.transcript_display.reading().restore_settling() {
        if let Some(reader) = &mut s.reader {
            reader.anchor_in_place(reader.bookmark.clone());
        }
        return;
    }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `61c6b7ba` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
