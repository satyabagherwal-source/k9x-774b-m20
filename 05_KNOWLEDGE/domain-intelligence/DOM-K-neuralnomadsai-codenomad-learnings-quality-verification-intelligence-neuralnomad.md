# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: neuralnomadsai-codenomad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T12:49:43.497Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T12:49:43.497Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuralnomadsai-codenomad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source**: github ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Source Version**: `5520c789`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T12:49:25.340Z  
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
> **Harvest Timestamp**: 2026-12-09T12:49:25.334Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NeuralNomadsAI/CodeNomad`
- **Description**: CodeNomad: The command center that puts AI coding on steroids.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 2686 stars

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
                .is_none_or(|r| (self.expected_revision..=revision).contains(&r))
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
            coordinator_location: self.coordinator.as_ref().and_then(|actor| {
                let location = &actor["location"];
                Some((
                    location["directory"].as_str()?.into(),
                    location["workspaceID"].as_str().map(str::to_owned),
                ))
            }),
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
) -> reqwest::RequestBuilder {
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
    fn lifecycle_ack_is_exact_and_only_revision_conflict_certifies_rejection() {
        let request = LifecycleRequest::new(LifecycleAction::Pause, 7, true).unwrap();
        assert_eq!(request.request_id.len(), 36);
        assert_eq!(request.request_id.as_bytes()[14], b'4');
        assert!(matches!(
            reque
```

### Core Architecture Module: `crates/rune-theme-codenomad/src/empty_state.rs`
```
//! Branded empty state for empty conversations and projects without an active session.
use crate::{Space, layout::dark, tokens};
use rune::{Align, El, Icon, TextStyle, col, icon, row, text};

const LOGO_VIEW: f32 = 230.94;
const LOGO_SIZE: f32 = 64.0;
const LOGO_SIZE_NARROW: f32 = 51.2;
const BRAND_TITLE_SIZE: f32 = 30.0;
const BRAND_TITLE_LINE: f32 = 36.0;
const BRAND_TITLE_SIZE_NARROW: f32 = 24.0;
const BRAND_TITLE_LINE_NARROW: f32 = 32.0;
const CONTENT_MAX_WIDTH: f32 = 384.0;
const CODE_FONT_SIZE: f32 = 13.0;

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

pub fn brand_logo_icon(size: f32) -> El {
    let glyph = if dark() {
        &LOGO_ON_DARK
    } else {
        &LOGO_ON_LIGHT
    };
    icon(glyph, size).a11y_hidden()
}

pub fn brand_logo(logo_alt: &str, size: f32) -> El {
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
    let base_size = t.number("font-size-base").px();
    let base_line = (base_size * t.number("line-height-normal").px()).ceil();
    let base_style = TextStyle::new(base_size, regular).lh(base_line);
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
    let code_line = (CODE_FONT_SIZE * t.number("line-height-tight").px()).ceil();
    let code_style = TextStyle::new(CODE_FONT_SIZE, regular).lh(code_line).mono();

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
                .py(2.0)
                .radius(0.0)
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

### Core Architecture Module: `packages/opencode-plugins/src/automation/page/engine-cases.ts`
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

### Core Architecture Module: `packages/opencode-plugins/src/missions/lifecycle-input.ts`
```

/** Existing finite native lifecycle receipt text ceiling (UTF-16 characters). */
export const MISSION_LIFECYCLE_TEXT_LIMIT = 16_384

/** Exact frozen synthetic payload. Playbook context is supplied separately by
 * MissionControl's actor context, not appended to this receipt-owned text. */
export function recurrenceStartText(config: { consigne: string }): string {
  const text = config.consigne
  if (!text.length || text.length > MISSION_LIFECYCLE_TEXT_LIMIT) throw new Error("Recurrence start text exceeds lifecycle capacity")
  return text
}

```

### Core Architecture Module: `packages/opencode-plugins/src/missions/lifecycle-model.ts`
```
import type { MissionEvent, MissionLocation, MissionMap } from "./model"
import type { SessionInboxSynthetic, SessionInterruptResponse } from "@opencode/client"
import { hasInvalidControlHistory, isControlReceipt } from "./receipt-identity"
import { MAX_REPORTED_DESCENDANTS, type MissionDescendantControl } from "./native-family-interrupt"

export type MissionAction = "start" | "pause" | "stop"
export type MissionRunState = "prepared" | "running" | "paused" | "stopped"
interface MissionNativeAcknowledgementIdentity {
  missionID: string
  operationID: string
  sessionID: string
}
/** Exact native admission/interrupt evidence, not activity or suspension proof. */
export type MissionNativeAcknowledgement = MissionNativeAcknowledgementIdentity & (
  | { action: "start"; disposition: "start-admitted"; admission: SessionInboxSynthetic }
  | { action: "pause" | "stop"; disposition: "interrupt-observed"; interrupt: SessionInterruptResponse
      cancellations: Array<{ inboxID: string; disposition: "native-acknowledged" | "observed-absent" }>
      /** Recursive native subagent interruption under this target; absent on older receipts. */
      descendants?: MissionDescendantControl }
  | { action: "pause" | "stop"; disposition: "target-missing" }
  /** Stop only: the actor now serves another active mission and was left untouched. */
  | { action: "stop"; disposition: "target-reused" }
)
export interface MissionLifecycleReceipt {
  receiptID: string
  sessionID: string
  acknowledgementState: "known" | "unknown"
  nativeAcknowledgement?: MissionNativeAcknowledgement
}
export interface MissionLifecycleInput {
  missionID: string
  requestID: string
  expectedRevision: number
  action: MissionAction
  /** Pause only: interrupt nothing. Actors and their sub-agents read the paused
   * context at their next model request, finish the step in progress and end
   * their turn. Absent: interrupt the native family at once. */
  graceful?: true
  /** Internal signed finite passage only; ordinary lifecycle omits this. */
  recurrence?: { grantID: string; passageID: string; messageID: string; coordinatorSessionID: string }
}
export interface MissionLifecycleOperation extends MissionLifecycleInput {
  id: string
  targets: Array<{ sessionID: string; location: MissionLocation }>
  pending: string[]
  receipts?: MissionLifecycleReceipt[]
  /** Journal revision when this exact operation's final target ACK was saved. */
  completedRevision?: number
  /** Start only: descendant sessions the latest preceding Pause reported
   * interrupting, or `graceful` when that Pause interrupted nothing. */
  pausedDescendants?: { sessions: string[]; partial: boolean; graceful?: true }
}
export interface MissionControlRequestedEvent extends MissionLifecycleInput {
  version: 1
  id: string
  projectID: string
  type: "mission.control-requested"
  targets: MissionLifecycleOperation["targets"]
  createdAt: number
}
export interface MissionControlAppliedEvent {
  version: 1
  id: string
  projectID: string
  missionID: string
  type: "mission.control-applied"
  operationID: string
  sessionID: string
  nativeAcknowledgement?: MissionNativeAcknowledgement
  createdAt: number
}

export function projectLifecycle(events: readonly MissionEvent[]): { runState: MissionRunState; control?: MissionLifecycleOperation; controlUnavailable?: boolean } {
  const created = events.find(event => event.type === "mission.created")
  const scoped = events.filter(event => !created || event.projectID === created.projectID && event.missionID === created.missionID)
  const operation = [...scoped].reverse().find(event => event.type === "mission.control-requested")
  const foreignControl = created && events.some(event => (event.type === "mission.control-requested" || event.type === "mission.control-applied")
    && (event.projectID !== created.projectID || event.missionID !== created.missionID))
  const unavailable = foreignControl || hasInvalidControlHistory(events) ? { controlUnavailable: true } : {}
  if (!operation || operation.type !== "mission.control-requested") return { ...unavailable, runState: created?.type === "mission.created" && created.prepared ? "prepared" : "running" }
  const receiptCounts = new Map<string, number>()
  for (const event of scoped) if (event.type === "mission.control-applied") receiptCounts.set(event.id, (receiptCounts.get(event.id) ?? 0) + 1)
  const receipts: MissionLifecycleReceipt[] = scoped.flatMap(event => event.type === "mission.control-applied" && receiptCounts.get(event.id) === 1 && isControlReceipt(event, operation, event.sessionID) ? [{
    receiptID: event.id, sessionID: event.sessionID, acknowledgementState: event.nativeAcknowledgement ? "known" as const : "unknown" as const,
    ...(event.nativeAcknowledgement ? { nativeAcknowledgement: event.nativeAcknowledgement } : {}),
  }] : [])
  const completedRevision = () => events.reduce((revision, event, index) =>
    event.id === operation.id || event.type === "mission.control-applied" && isControlReceipt(event, operation, event.sessionID) ? index + 1 : revision, 0)
  const paused = operation.action === "start" ? pausedDescendants(scoped, operation) : undefined
  return projectControl(operation, receipts, completedRevision, paused, Boolean(unavailable.controlUnavailable))
}

export function projectControl(operation: MissionControlRequestedEvent, receipts: MissionLifecycleReceipt[],
  lastRevision: number | (() => number), paused: MissionLifecycleOperation["pausedDescendants"], unavailable: boolean): ReturnType<typeof projectLifecycle> {
  const acknowledged = new Set(receipts.map(receipt => receipt.sessionID))
  const pending = operation.targets.filter(target => !acknowledged.has(target.sessionID)).map(target => target.sessionID)
  return {
    ...(unavailable ? { controlUnavailable: true } : {}),
    runState: operation.action === "stop" ? "stopped" : operation.action === "pause" ? "paused" : "running",
    control: {
      id: operation.id, missionID: operation.missionID, requestID: operation.requestID, expectedRevision: operation.expectedRevision,
      action: operation.action, targets: operation.targets, pending, receipts,
      ...(operation.graceful ? { graceful: true as const } : {}),
      ...(operation.recurrence ? { recurrence: operation.recurrence } : {}),
      ...(!pending.length ? { completedRevision: typeof lastRevision === "number" ? lastRevision : lastRevision() } : {}),
      ...(paused ? { pausedDescendants: paused } : {}),
    },
  }
}

/** Exact receipts of the latest Pause before `start`, so Play attributes only
 * the interruptions that Pause made, never older or user interruptions. */
function pausedDescendants(events: readonly MissionEvent[], start: MissionControlRequestedEvent) {
  const before = events.slice(0, events.indexOf(start))
  const pause = [...before].reverse().find(event => event.type === "mission.control-requested")
  if (!pause || pause.type !== "mission.control-requested" || pause.action !== "pause") return undefined
  return projectPauseEvidence(pause, sessionID => {
    const receipts = before.filter(event => event.type === "mission.control-applied" && isControlReceipt(event, pause, sessionID))
    return receipts.length === 1 && receipts[0].type === "mission.control-applied" ? receipts[0].nativeAcknowledgement : undefined
  })
}

export function projectPauseEvidence(pause: MissionControlRequestedEvent,
  acknowledgement: (sessionID: string) => MissionNativeAcknowledgement | undefined): NonNullable<MissionLifecycleOperation["pausedDescendants"]> {
  if (pause.graceful) return { sessions: [], partial: false, graceful: true as const }
  const sessions = new Set<string>()
  let partial = false
  for (const target of pause.targets) {
    const ack = acknowledgement(target.sessionID)
    if (ack?.disposition === "target-missing") continue
    const descendants = ack?.disposition === "interrupt-observed" ? ack.descendants : undefined
    if (!descendants || !descendants.complete || descendants.sessions.length < descendants.interrupted) partial = true
    for (const id of descendants?.sessions ?? []) if (sessions.size < MAX_REPORTED_DESCENDANTS) sessions.add(id)
  }
  return { sessions: [...sessions], partial }
}

/** The context a paused mission's actors (or their native descendants) read at
 * each model request: a graceful Pause stops the family through it. */
export function missionPausedInstruction(missionID: string, descendant = false): string {
  return `Mission ${missionID} is paused by the user. Start no new mission work, sub-agents or replacement mission. `
    + (descendant
      ? "Finish only the step already in progress, return what you have to your parent, stating that the mission was paused and where you stopped, and end your turn."
      : "Finish only the step already in progress, briefly state where you stopped, and end your turn. Wait for the user's Play action.")
}

export function missionIsRunning(mission: Pick<MissionMap, "status" | "runState" | "controlUnavailable" | "document">): boolean {
  return !mission.controlUnavailable && mission.status === "active" && (mission.runState === undefined || mission.runState === "running")
    && (!mission.document || mission.document.state === "running")
}

```

### Core Architecture Module: `packages/opencode-plugins/src/missions/lifecycle-schema.ts`
```
import { z } from "zod"
import { isDeepStrictEqual } from "node:util"
import type { MissionAction, MissionLifecycleInput, MissionNativeAcknowledgement } from "./lifecycle-model"
import { controlResumeAdmissionID, recurrenceMessageID } from "./receipt-identity"
import { MISSION_LIFECYCLE_TEXT_LIMIT } from "./lifecycle-input"
import { MAX_CONTROL_FAMILY_SESSIONS } from "./native-session-family"
import { MAX_REPORTED_DESCENDANTS } from "./native-family-interrupt"

const id = z.string().min(1).max(240)
const identity = { missionID: id, operationID: id, sessionID: id }
const recurrence = z.object({ grantID: id, passageID: id, messageID: id, coordinatorSessionID: id }).strict()
const cancellation = z.object({ inboxID: id, disposition: z.enum(["native-acknowledged", "observed-absent"]) }).strict()
const count = z.number().int().nonnegative().max(MAX_CONTROL_FAMILY_SESSIONS)
const descendants = z.object({ observed: count, interrupted: count, cancelled: z.number().int().nonnegative().max(1_000_000),
  unconfirmed: z.number().int().nonnegative().max(MAX_CONTROL_FAMILY_SESSIONS + 1), complete: z.boolean(),
  sessions: z.array(id).max(MAX_REPORTED_DESCENDANTS) }).strict()
  .refine(value => value.interrupted <= value.observed && value.sessions.length <= value.interrupted
    && new Set(value.sessions).size === value.sessions.length && (!value.complete || value.unconfirmed === 0))
const interruptAcknowledgement = z.object({ ...identity, action: z.enum(["pause", "stop"]),
  disposition: z.literal("interrupt-observed"), interrupt: z.object({ interrupted: z.boolean() }).strict(),
  cancellations: z.array(cancellation).max(128), descendants: descendants.optional() }).strict()
const startAcknowledgement = z.object({ ...identity, action: z.literal("start"), disposition: z.literal("start-admitted"),
  admission: z.object({ id, sessionID: id, type: z.literal("synthetic"), delivery: z.literal("queue"),
    time: z.object({ created: z.number().finite().nonnegative() }).strict(),
    payload: z.object({ text: z.string().min(1).max(MISSION_LIFECYCLE_TEXT_LIMIT), description: z.string().max(1_024).optional(),
      metadata: z.record(z.string(), z.unknown()).refine(boundedJson).optional() }).strict(),
  }).strict() }).strict()
const acknowledgement = z.union([startAcknowledgement, interruptAcknowledgement,
  z.object({ ...identity, action: z.enum(["pause", "stop"]), disposition: z.literal("target-missing") }).strict(),
  z.object({ ...identity, action: z.literal("stop"), disposition: z.literal("target-reused") }).strict()])

/** Strict known evidence only. Historical absence stays absent; never coerce an
 * old {applied:true}, void, unknown response or activity observation into an ACK. */
export function parseMissionNativeAcknowledgement(value: unknown, expected?: {
  missionID: string; operationID: string; sessionID: string; action: MissionAction
  recurrence?: MissionLifecycleInput["recurrence"]
}): MissionNativeAcknowledgement | undefined {
  const parsed = acknowledgement.safeParse(value)
  if (!parsed.success) return undefined
  const ack = parsed.data
  if (expected && (ack.missionID !== expected.missionID || ack.operationID !== expected.operationID
    || ack.sessionID !== expected.sessionID || ack.action !== expected.action)) return undefined
  if (ack.disposition === "start-admitted") {
    const metadata = ack.admission.payload.metadata?.["codenomad.mission"]
    const claimed = metadata !== null && metadata !== undefined && typeof metadata === "object" && !Array.isArray(metadata)
      ? recurrence.safeParse((metadata as Record<string, unknown>).recurrence) : { success: false as const }
    const bound = claimed.success ? claimed.data : undefined
    const wrongID = bound ? bound.messageID !== recurrenceMessageID(bound.passageID)
        || bound.coordinatorSessionID !== ack.sessionID || ack.admission.id !== bound.messageID
      : ack.admission.id !== controlResumeAdmissionID(ack.operationID, ack.sessionID)
    if (wrongID || expected && (Boolean(bound) !== Boolean(expected.recurrence)
        || bound && !isDeepStrictEqual(bound, expected.recurrence))
      || metadata && typeof metadata === "object" && !Array.isArray(metadata)
        && "recurrence" in metadata && !bound
      || ack.admission.sessionID !== ack.sessionID
      || !metadata || typeof metadata !== "object" || Array.isArray(metadata)
      || (metadata as Record<string, unknown>).version !== 1 || (metadata as Record<string, unknown>).kind !== "lifecycle"
      || (metadata as Record<string, unknown>).missionID !== ack.missionID
      || (metadata as Record<string, unknown>).operationID !== ack.operationID) return undefined
  }
  if (ack.disposition === "interrupt-observed" && (ack.action === "pause" && ack.cancellations.length
    || new Set(ack.cancellations.map(item => item.inboxID)).size !== ack.cancellations.length)) return undefined
  return ack as MissionNativeAcknowledgement
}

export function parseMissionLifecycleReply(value: unknown, expected: Parameters<typeof parseMissionNativeAcknowledgement>[1]): MissionNativeAcknowledgement | undefined {
  if (!value || typeof value !== "object" || Array.isArray(value) || Object.keys(value).length !== 1
    || !("nativeAcknowledgement" in value)) return undefined
  return parseMissionNativeAcknowledgement(value.nativeAcknowledgement, expected)
}

function boundedJson(value: unknown): boolean {
  const pending = [{ value, depth: 0 }]
  let nodes = 0, bytes = 0
  while (pending.length) {
    const item = pending.pop()!
    if (++nodes > 512 || item.depth > 16) return false
    const entry = item.value
    if (entry === null || typeof entry === "boolean") continue
    if (typeof entry === "number") { if (!Number.isFinite(entry)) return false; continue }
    if (typeof entry === "string") { bytes += entry.length; if (bytes > 16_384) return false; continue }
    if (typeof entry !== "object") return false
    if (!Array.isArray(entry) && Object.getPrototypeOf(entry) !== Object.prototype) return false
    for (const [key, child] of Object.entries(entry)) {
      bytes += key.length
      if (bytes > 16_384) return false
      pending.push({ value: child, depth: item.depth + 1 })
    }
  }
  return true
}

export const lifecycleInputSchema = {
  type: "object", properties: {
    missionID: { type: "string", minLength: 1, maxLength: 100 }, requestID: { type: "string", minLength: 1, maxLength: 128 },
    expectedRevision: { type: "integer", minimum: 1 }, action: { type: "string", enum: ["start", "pause", "stop"] },
    graceful: { const: true },
  }, required: ["missionID", "requestID", "expectedRevision", "action"], additionalProperties: false,
} as const
const ackIdentityProperties = { missionID: { type: "string", minLength: 1, maxLength: 240 },
  operationID: { type: "string", minLength: 1, maxLength: 240 }, sessionID: { type: "string", minLength: 1, maxLength: 240 } } as const
const ackIdentityRequired = ["missionID", "operationID", "sessionID", "action", "disposition"] as const
export const nativeAcknowledgementSchema = { oneOf: [
  { type: "object", properties: { ...ackIdentityProperties, action: { const: "start" }, disposition: { const: "start-admitted" },
    admission: { type: "object", properties: { id: ackIdentityProperties.sessionID, sessionID: ackIdentityProperties.sessionID,
      type: { const: "synthetic" }, delivery: { const: "queue" }, time: { type: "object", properties: { created: { type: "number", minimum: 0 } }, required: ["created"], additionalProperties: false },
      payload: { type: "object", properties: { text: { type: "string", minLength: 1, maxLength: MISSION_LIFECYCLE_TEXT_LIMIT },
        description: { type: "string", maxLength: 1_024 }, metadata: { type: "object" } }, required: ["text", "metadata"], additionalProperties: false },
    }, required: ["id", "sessionID", "type", "delivery", "time", "payload"], additionalProperties: false },
  }, required: [...ackIdentityRequired, "admission"], additionalProperties: false },
  { type: "object", properties: { ...ackIdentityProperties, action: { enum: ["pause", "stop"] }, disposition: { const: "interrupt-observed" },
    interrupt: { type: "object", properties: { interrupted: { type: "boolean" } }, required: ["interrupted"], additionalProperties: false },
    cancellations: { type: "array", maxItems: 128, items: { type: "object", properties: { inboxID: ackIdentityProperties.sessionID,
      disposition: { enum: ["native-acknowledged", "observed-absent"] } }, required: ["inboxID", "disposition"], additionalProperties: false } },
    descendants: { type: "object", properties: { observed: { type: "integer", minimum: 0 }, interrupted: { type: "integer", minimum: 0 },
      cancelled: { type: "integer", minimum: 0 }, unconfirmed: { type: "integer", minimum: 0 }, complete: { type: "boolean" },
      sessions: { type: "array", maxItems: MAX_REPORTED_DESCENDANTS, items: ackIdentityProperties.sessionID } },
    required: ["observed", "interrupted", "cancelled", "unconfirmed", "complete", "sessions"], additionalProperties: false },
  }, required: [...ackIdentityRequired, "interrupt", "cancellations"], additionalProperties: false },
  { type: "object", properties: { ...ackIdentityProperties, action: { enum: ["pause", "stop"] }, disposition: { const: "target-missing" } },
    required: ackIdentityRequired, additionalProperties: false },
  { type: "object", properties: { ...ackIdentityProperties, action: { const: "stop" }, disposition: { const: "target-reused" } },
    required: ackIdentityRequired, additionalProperties: false },
] } as const
export const lifecycleOperationSchema = {
  type: "object", properties: {
    ...lifecycleInputSchema.properties, recurrence: { type: "object", properties: {
      grantID: { type: "string" }, passageID: { type: "string" }, messageID: { type: "string" }, coordinatorSessionID: { type: "string" },
    }, required: ["grantID", "passageID", "messageID", "coordinatorSessionID"], additionalProperties: false },
    id: { typ
```

### Core Architecture Module: `packages/opencode-plugins/src/missions/lifecycle.ts`
```
import { MissionControlError } from "./control-error"
import type { MissionInputTransport } from "./control-types"
import { MissionJournal, parseMissionEvent } from "./journal"
import { isDeepStrictEqual } from "node:util"
import { parseMissionLifecycleReply, parseMissionNativeAcknowledgement } from "./lifecycle-schema"
import { controlOperationID, controlReceiptID, recurrenceMessageID } from "./receipt-identity"
import type { MissionLifecycleInput, MissionControlRequestedEvent, MissionNativeAcknowledgement } from "./lifecycle-model"
import { MISSION_SCHEMA_VERSION, type MissionMap, type MissionSnapshot } from "./model"

/** Targets controlled at once. Each one is a bridge call that walks and interrupts a
 * whole native family, so a mission with many actors controls them in waves. */
export const MISSION_CONTROL_CONCURRENCY = 8

export interface MissionLifecycleOptions {
  journal: MissionJournal
  transport?: MissionInputTransport
  isActive?: () => boolean
  timestamp(snapshot: MissionSnapshot): number
  changed(missionID: string, revision: number): Promise<void>
  beforeIntent?(mission: MissionMap, input: MissionLifecycleInput, at: number): Promise<void>
  acknowledged?(mission: MissionMap, acknowledgement: MissionNativeAcknowledgement): Promise<void>
  recordedAcknowledgement?(mission: MissionMap, sessionID: string, operationID: string): Promise<MissionNativeAcknowledgement | undefined>
  startText?(mission: MissionMap, operationID: string): Promise<string | undefined>
}

// Explicit user actions only. Report recovery never calls this module.
// The caller owns the same project lock used by dispatch and report admission.
export async function controlMission(input: MissionLifecycleInput, options: MissionLifecycleOptions): Promise<{ mission: MissionMap }> {
  const { journal } = options
  const eventID = controlOperationID(input.missionID, input.requestID)
  let snapshot = await journal.snapshot()
  let mission = snapshot.missions.find(mission => mission.id === input.missionID)
  if (!mission) throw new MissionControlError("Mission not found", "mission-not-found")
  if (snapshot.controlUnavailable || mission.controlUnavailable) throw new MissionControlError("Mission control evidence unavailable; damaged journal", "control-pending")
  const previous = await journal.event(input.missionID, eventID)
  if (previous) {
    if (previous.type !== "mission.control-requested" || previous.requestID !== input.requestID || previous.action !== input.action || previous.expectedRevision !== input.expectedRevision
      || Boolean(previous.graceful) !== Boolean(input.graceful) || !isDeepStrictEqual(previous.recurrence, input.recurrence)) {
      throw new MissionControlError("Control request ID already used", "request-conflict")
    }
    // A completed old action must never undo a newer pause or terminal stop.
    if (mission.control?.id !== eventID || !mission.control.pending.length) return { mission }
  } else {
    if (mission.control?.action === "stop" && input.action !== "stop") {
      throw new MissionControlError("Stopped missions cannot be restarted or paused", "mission-finished")
    }
    // Only Stop applies to a finished mission: the native transport rejects any
    // other control there, so accepting it would leave an unresolvable intent.
    if (mission.status !== "active" && input.action !== "stop") throw new MissionControlError("Finished missions cannot be restarted or paused", "mission-finished")
    if (mission.revision !== input.expectedRevision) throw new MissionControlError("Mission changed; reload before controlling it", "revision-conflict")
    if (mission.control?.pending.length && input.action === "start") throw new MissionControlError("Retry the pending control action first", "control-pending")
    const state = mission.runState ?? "running"
    if (input.graceful && input.action !== "pause") throw new MissionControlError("Only Pause can be graceful", "control-conflict")
    // A graceful Pause can be followed by an immediate one for work still finishing.
    const interruptsGracefulPause = input.action === "pause" && !input.graceful && state === "paused"
      && mission.control?.action === "pause" && Boolean(mission.control.graceful)
    if ((input.action === "start" && state !== "prepared" && state !== "paused")
      || (input.action === "pause" && mission.status === "active" && state !== "running" && state !== "prepared" && !interruptsGracefulPause)) {
      throw new MissionControlError("Action is not valid in the current mission state", "control-conflict")
    }
    // A graceful Pause has no native effect: the paused context stops the family.
    const targets = input.graceful ? [] : mission.actors.filter(actor => !mission!.tasks.some(task => task.actorSessionId === actor.sessionId && task.nativeBinding))
      .filter(actor => input.action !== "start" || actor.kind === "coordinator"
      || mission!.tasks.some(task => task.actorSessionId === actor.sessionId && (task.status === "queued" || task.status === "dispatching" || task.outstandingExecution)))
      .map(actor => ({ sessionID: actor.sessionId, location: { ...actor.location } }))
    if (input.recurrence && (input.action !== "start" || input.requestID !== input.recurrence.passageID
      || input.recurrence.messageID !== recurrenceMessageID(input.recurrence.passageID)
      || input.recurrence.coordinatorSessionID !== mission.coordinatorSessionId || targets.length !== 1
      || targets[0].sessionID !== mission.coordinatorSessionId)) throw new MissionControlError("Invalid recurrence start identity", "control-conflict")
    const event: MissionControlRequestedEvent = {
      ...input, version: MISSION_SCHEMA_VERSION, id: eventID, type: "mission.control-requested", projectID: mission.projectID,
      targets, createdAt: options.timestamp(snapshot),
    }
    await journal.assertCanAppend(event)
    await options.beforeIntent?.(mission, input, event.createdAt)
    await journal.append(event)
    snapshot = await journal.snapshot()
    mission = snapshot.missions.find(mission => mission.id === input.missionID)!
    await options.changed(mission.id, mission.revision)
  }
  const operation = structuredClone(mission.control!)
  const coordinatorID = mission.coordinatorSessionId, projectID = mission.projectID
  const currentMission = (snapshot: MissionSnapshot) => {
    const fresh = snapshot.missions.find(item => item.id === input.missionID)
    if (snapshot.controlUnavailable || !fresh || fresh.controlUnavailable || options.isActive?.() === false
      || fresh.projectID !== projectID || fresh.coordinatorSessionId !== coordinatorID
      || fresh.control?.id !== operation.id || fresh.control.action !== operation.action
      || fresh.control.requestID !== operation.requestID || fresh.control.expectedRevision !== operation.expectedRevision
      || !isDeepStrictEqual(fresh.control.recurrence, operation.recurrence)
      || !isDeepStrictEqual(fresh.control.targets, operation.targets)) throw new Error("Mission control authority changed")
    return fresh
  }
  const results = await settleBounded(operation.pending, MISSION_CONTROL_CONCURRENCY, async sessionID => {
    const before = await journal.snapshot()
    const fresh = currentMission(before)
    if (!fresh.control!.pending.includes(sessionID)) return
    if (options.isActive?.() === false) throw new Error("Mission controls unavailable")
    const expected = { missionID: fresh.id, operationID: operation.id, sessionID,
      action: operation.action, ...(operation.recurrence ? { recurrence: operation.recurrence } : {}) }
    const recorded = await options.recordedAcknowledgement?.(fresh, sessionID, operation.id)
    let nativeAcknowledgement: MissionNativeAcknowledgement | undefined
    if (recorded !== undefined) nativeAcknowledgement = parseMissionNativeAcknowledgement(recorded, expected)
    else {
      if (options.isActive?.() === false || !options.transport?.lifecycle) throw new Error("Mission controls unavailable")
      const startText = operation.action === "start" ? await options.startText?.(fresh, operation.id) : undefined
      const reply = await options.transport.lifecycle(fresh.coordinatorSessionId, { missionID: fresh.id, operationID: operation.id, sessionID,
        ...(startText === undefined ? {} : { startText }),
        ...(operation.recurrence ? { recurrence: operation.recurrence } : {}) })
      nativeAcknowledgement = parseMissionLifecycleReply(reply, expected)
    }
    if (!nativeAcknowledgement) throw new Error("Unknown native control acknowledgement")
    await options.acknowledged?.(fresh, nativeAcknowledgement)
    const after = await journal.snapshot()
    const settled = currentMission(after)
    if (!settled.control!.pending.includes(sessionID)) return
    const receipt = {
      version: MISSION_SCHEMA_VERSION, id: controlReceiptID(operation.id, sessionID),
      type: "mission.control-applied" as const, projectID: fresh.projectID, missionID: fresh.id,
      operationID: operation.id, sessionID, nativeAcknowledgement, createdAt: options.timestamp(after),
    }
    // Never let a not-yet-adopted journal parser silently turn new known evidence
    // into a historical unknown receipt. The original target stays pending.
    const durable = parseMissionEvent(receipt)
    if (durable?.type !== "mission.control-applied" || !isDeepStrictEqual(durable.nativeAcknowledgement, nativeAcknowledgement)) {
      throw new Error("Journal cannot retain native control acknowledgement")
    }
    await journal.append(receipt, () => { if (options.isActive?.() === false) throw new Error("Mission controls unavailable") })
  })
  mission = (await journal.snapshot()).missions.find(mission => mission.id === input.missionID)!
  await options.changed(mission.id, mission.revision)
  if (results.some(result => result.status === "rejected")) throw new MissionControlError("Mission state saved; retry the remaining native controls", "control-pending")
  return { mission }
}

/** `Promi
```

### Core Architecture Module: `packages/opencode-plugins/src/missions/mission-calendar-owner-state.ts`
```
import { z } from "zod"
import { documentCounter, documentTimestamp, nativeDocumentID, missionConfigurationSchema } from "./launch-policy"
import { missionCalendarWhenSchema } from "./mission-calendar-plan"
import { missionCalendarPlacementSchema } from "./mission-calendar-placement"

export const missionCalendarOwnerSlotSchema = z.object({ role: z.enum(["principal", "reconciliation"]), slot: documentCounter.max(7),
  timeGeneration: documentCounter.positive(), sessionID: nativeDocumentID, name: z.string().min(1).max(128),
  when: missionCalendarWhenSchema, endsAt: documentTimestamp.nullable(),
  anchorAt: documentTimestamp.optional(),
  creation: z.enum(["prepared", "attempted", "adopted"]), scheduleID: nativeDocumentID.nullable(),
  ambiguous: z.array(nativeDocumentID).max(16),
}).strict().refine(item => (item.creation === "adopted") === (item.scheduleID !== null)
  && (item.role !== "reconciliation" || item.slot === 0))
const retired = z.object({ descriptor: missionCalendarOwnerSlotSchema, highWater: documentCounter,
  scheduleRemoved: z.boolean(), sessionRemoved: z.boolean(), indexRemoved: z.boolean() }).strict()
export const missionPassageTextIntentSchema = z.object({ passageID: nativeDocumentID, missionID: nativeDocumentID,
  coordinatorSessionID: nativeDocumentID, expectedJournalRevision: documentCounter.positive(), createdAt: documentTimestamp,
  configuration: missionConfigurationSchema }).strict()
const operation = z.object({ requestID: z.string().min(1).max(128), expectedRevision: documentCounter, fingerprint: z.string().regex(/^[a-f0-9]{64}$/),
  action: z.enum(["play", "resume", "pause", "stop", "configure", "delete", "check", "reconcile"]), pending: z.boolean(), startedAt: documentTimestamp,
  textEdit: missionPassageTextIntentSchema.optional(),
}).strict()
export const missionCalendarOwnerSchema = z.object({ version: z.literal(1),
  installation: z.object({ registrationFile: z.string().min(1).max(4096), provider: z.object({ file: z.string().min(1).max(4096), sha256: z.string().regex(/^[a-f0-9]{64}$/) }).strict().optional(),
    runtime: z.object({ file: z.string().min(1).max(4096), sha256: z.string().regex(/^[a-f0-9]{64}$/) }).strict() }).strict(),
  profileSource: z.object({ profileID: nativeDocumentID, executionHost: nativeDocumentID, configYamlPath: z.string().min(1).max(4096) }).strict(),
  placement: missionCalendarPlacementSchema,
  operation, receipts: z.array(operation.refine(value => !value.pending && value.action !== "reconcile" && !value.textEdit)).max(16).default([]),
  checks: z.array(z.object({ requestID: z.string().min(1).max(128), expectedRevision: documentCounter,
    fingerprint: z.string().regex(/^[a-f0-9]{64}$/), originalRequestID: z.string().min(1).max(128) }).strict()).max(16).default([]),
  slots: z.array(missionCalendarOwnerSlotSchema).max(9), retired: z.array(retired).max(9),
  auxiliaryReady: z.boolean(),
  error: z.enum(["native-uncertain", "schedule-calendar-requires-code", "ambiguous-create", "wake-unresolved", "claim-held", "cleanup-pending"]).nullable(),
}).strict().refine(owner => (!owner.operation.textEdit || owner.operation.pending && owner.operation.action === "configure")
  && new Set(owner.slots.map(item => item.sessionID)).size === owner.slots.length
  && new Set(owner.slots.map(item => `${item.role}:${item.slot}`)).size === owner.slots.length
  && new Set(owner.retired.map(item => item.descriptor.sessionID)).size === owner.retired.length
  && owner.slots.filter(item => item.role === "principal").length <= 8)

```

### Core Architecture Module: `packages/opencode-plugins/src/missions/mission-document-state.ts`
```
import { canonicalAuthority } from "./authority-protocol"
import { stableToken } from "./receipt-identity"
import { missionCoordinatorSessionID } from "./session-identity"
import { documentID, documentTimestamp, missionConfigurationSchema, missionEventPrincipal, missionEventPrincipalSlot, missionLaunchLimit, missionLaunchModel,
  missionPrincipalCount, missionSlotEndsAt, requiresMissionCalendar, type MissionCondition, type MissionConfiguration } from "./launch-policy"
import { missionCheckpointsSchema, missionDocumentPassageID, missionSourceKey, missionWakeSchema, projectMissionDocument,
  type MissionCalendar, type MissionDocument, type MissionDocumentPending, type MissionSourceCheckpoint, type MissionWake } from "./mission-document"
import { missionDocumentDeletionIdentitySchema } from "./mission-document"

const same = (a: unknown, b: unknown) => canonicalAuthority(a) === canonicalAuthority(b)
function available(doc: MissionDocument) {
  if (doc.deletion || doc.preparation?.pending || doc.synchronization || doc.calendarOwner?.operation.pending || doc.blocked || doc.state !== "running") throw new Error("Mission admission blocked")
  const limit = missionLaunchLimit(doc.configuration.launch)
  if (limit !== null && doc.launchedCount >= limit) throw new Error("Mission launch budget exhausted")
}
function oneShotAt(config: MissionConfiguration, now: number): number | null {
  for (const timing of missionLaunchModel(config.launch).schedules) {
    // One native clock tick gives a first "else" slot a nonempty arming period.
    if (timing.kind === "now") return documentTimestamp.parse(now + 1)
    if (timing.kind === "at") {
      if (timing.at <= now) throw new Error("Mission date has passed")
      return timing.at
    }
    if (timing.kind === "in") return documentTimestamp.parse(now + timing.delayMs)
  }
  return null
}
function baseline(config: MissionConfiguration, checkpoints: MissionSourceCheckpoint[]) {
  for (const condition of missionLaunchModel(config.launch).events)
    if (!checkpoints.some(item => item.kind === condition.kind && item.key === missionSourceKey(condition)))
      throw new Error("Mission source baseline required")
}
/** Event changes since the last successful passage: trigger events and conditions, plus
 * the keys of every changed event so each schedule group reads only its own conditions. */
export type MissionEventNews = { triggers: boolean; conditions: boolean; changed?: readonly string[] }
/** An "else" schedule's own period runs from its previous slot (or the arming of its
 * calendar) to this slot. It is free when no passage launched by the criteria above its
 * group, or by Run now, was admitted for a slot in that period, even one that failed later.
 * Such a passage still awaiting admission is uncertain, so no fallback can be proven; so is
 * a period whose origin is not before this slot. */
export function missionFallbackClear(doc: MissionDocument, scheduleID: string, dueAt: number): boolean {
  const launch = doc.configuration.launch, model = missionLaunchModel(launch), eventSlot = missionEventPrincipalSlot(launch)
  const calendar = doc.calendars.find(item => item.scheduleID === scheduleID)
  const group = calendar ? model.plans[calendar.slot]?.group ?? 0 : 0
  const from = calendar?.lastDueAt ?? calendar?.armedAt ?? doc.firstPlayedAt ?? 0
  if (from >= dueAt) return false
  // A re-armed schedule answers for the calendars it replaced (`formerIDs`). A calendar no
  // longer listed belonged to a schedule since removed or changed: its place in the list is
  // unknown, so its passages count, which may skip a fallback slot but never doubles one.
  const above = (id: string) => {
    const item = doc.calendars.find(value => value.role === "principal" && (value.scheduleID === id || value.formerIDs?.includes(id)))
    return !item || item.slot === eventSlot || (model.plans[item.slot]?.group ?? 0) < group
  }
  // Only the calendars that decided a fan-in passage launched it.
  const deciders = (passage: Pick<MissionDocumentPending, "origin" | "launchedBy">) => passage.origin.kind === "wake"
    ? passage.launchedBy ?? passage.origin.wakes.map(wake => wake.scheduleID)
    : passage.origin.kind === "deferred" ? passage.origin.scheduleIDs : undefined
  // A wake passage stands for the latest slot of its deciding wakes, never for a later grouped one.
  const slot = (passage: Pick<MissionDocumentPending, "origin" | "launchedBy" | "dueAt">) => {
    if (passage.origin.kind !== "wake") return passage.dueAt
    const ids = deciders(passage)!
    return Math.max(...passage.origin.wakes.filter(wake => ids.includes(wake.scheduleID)).map(wake => wake.dueAt))
  }
  return ![doc.pending, ...doc.history].some(passage => passage && slot(passage) > from && slot(passage) <= dueAt
    && (passage.admittedAt !== null || passage === doc.pending)
    && (deciders(passage)?.some(above) ?? true))
}
/** Whether any of these principal wakes launches. The event check launches on a changed
 * trigger event; a schedule slot launches when one of its group's conditions changed ("if")
 * and, for a fallback group, when its own period is free ("else"). */
export function missionLaunches(doc: MissionDocument, wakes: readonly { scheduleID: string; dueAt: number }[], news: MissionEventNews): boolean {
  const launch = doc.configuration.launch, model = missionLaunchModel(launch), eventSlot = missionEventPrincipalSlot(launch)
  const changed = (conditions: readonly MissionCondition[]) => !conditions.length
    || (news.changed ? conditions.some(item => news.changed!.includes(missionSourceKey(item))) : news.conditions)
  return wakes.some(wake => {
    const calendar = doc.calendars.find(item => item.scheduleID === wake.scheduleID && item.role === "principal")
    if (!calendar) return false
    if (calendar.slot === eventSlot) return news.triggers
    // An unchanged one-shot may get a replacement native row after another timing
    // is edited. Its processed slot stays consumed across that replacement.
    if (model.schedules[calendar.slot]?.kind === "now" && calendar.lastDueAt !== undefined) return false
    const plan = model.plans[calendar.slot]
    return !!plan && changed(plan.conditions) && (!plan.fallback || missionFallbackClear(doc, wake.scheduleID, wake.dueAt))
  })
}
/** Saved launch criteria never turn back into a stored legacy policy. Checked by
 * `configure` and, before recording any intent, by one-time preparation. */
export function assertMissionLaunchShape(doc: MissionDocument, config: MissionConfiguration) {
  if ("when" in doc.configuration.launch && !("when" in config.launch)) throw new Error("Mission launch criteria cannot become a legacy policy")
}
/** Calendar-owned timing: schedules, the internal event check and end bounds. */
export function missionTemporalPolicy(config: MissionConfiguration) {
  const model = missionLaunchModel(config.launch)
  return { schedules: model.schedules, eventCheck: missionEventPrincipal(config.launch), until: model.until, endAfterMs: model.endAfterMs }
}

/** Mutates a detached, validated document under the store's CAS. Native evidence
 * and ownership are supplied by the caller's fresh synchronous commit guard. */
export const missionDocumentChanges = {
  configure(doc: MissionDocument, input: MissionConfiguration, now: number, checkpoints?: MissionSourceCheckpoint[]) {
    const config = missionConfigurationSchema.parse(input), edit = projectMissionDocument(doc).edit
    assertMissionLaunchShape(doc, config)
    if (!edit.structural) {
      const { objective: _oldObjective, notes: _oldNotes, coordinatorSelectionAuthor: _oldAuthor, ...oldStructure } = doc.configuration
      const { objective: _objective, notes: _notes, coordinatorSelectionAuthor: _author, ...structure } = config
      if (!["passage", "launched-once"].includes(edit.reason ?? "") || !same(oldStructure, structure)) throw new Error("Mission configuration locked")
      // Keep the pending's frozen instructions/profile unchanged.
      doc.configuration = config
      return
    }
    if (doc.everCreatedTask && config.template !== doc.configuration.template) throw new Error("Mission template locked")
    const temporal = missionTemporalPolicy
    const changedTime = !same(temporal(config), temporal(doc.configuration))
    const changedTiming = !same(temporal(config).schedules, temporal(doc.configuration).schedules)
    const keepsNow = temporal(config).schedules.some(item => item.kind === "now")
      && temporal(doc.configuration).schedules.some(item => item.kind === "now")
    if (doc.firstPlayedAt !== null && !same(missionLaunchModel(config.launch).events, missionLaunchModel(doc.configuration.launch).events)) {
      if (!checkpoints) throw new Error("Mission condition baseline reconciliation required")
      baseline(config, checkpoints)
    }
    if (checkpoints) doc.checkpoints = [...new Map([...missionCheckpointsSchema.parse(checkpoints), ...doc.checkpoints].map(item => [item.key, item])).values()]
    if (doc.calendars.some(item => item.pendingWake || item.wakePreparing)) throw new Error("Mission wake unresolved")
    // A deferred launch belongs to the launch criteria it was triggered under; the end
    // date is rechecked when it launches.
    const criteria = (value: MissionConfiguration) => {
      const model = missionLaunchModel(value.launch)
      return { schedules: model.schedules, plans: model.plans, triggers: model.triggers }
    }
    if (!same(criteria(config), criteria(doc.configuration))) {
      doc.deferred = null
      // A kept calendar that never had a slot starts any "else" period at this activation.
      for (const calendar of doc.calendars)
        if (calendar.role === "principal" && calendar.armedAt === undefined && calendar.lastDueAt === undefined) calendar.armedAt = now
    }
    doc.configuration = config
    doc.configurationGeneration++
    if (changedTime) {
      doc.fanIn = null
      doc.timeGeneration++
      if (doc.firstPlayedAt !== null) {
       
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1879** (2026-12-03): **[Bug]: message is sned, but still display as queued**
  *Symptoms*: ### App Variant  Electron  ### CodeNomad Version  .  ### OpenCode Version  .  ### Operating System & Version  .  ### Issue Summary  .  ### Steps to Reproduce  <img width="1608" height="1085" alt="圖片" src="https://github.com/user-attachments/assets/fc9874cc-f24b-4cb8-a6eb-44df12f4b406" />  ### Expected Behavior  .  ### Logs & Screenshots  _No response_  ### Additional Context  _No response_
  **Post-Mortem & Fix Analysis**:
  > Thanks. The QUEUED badge was also shown for messages already sent but not yet confirmed by OpenCode, so it could stay after delivery. Fixed in #1912: QUEUED now only marks messages waiting in OpenCode's queue.

- **Issue #1877** (2026-12-02): **[Bug]: can't cancel quered**
  *Symptoms*: ### App Variant  Electron  ### CodeNomad Version  .  ### OpenCode Version  .  ### Operating System & Version  .  ### Issue Summary  .  ### Steps to Reproduce  <img width="1442" height="345" alt="圖片" src="https://github.com/user-attachments/assets/e3e86e08-71bd-44c1-86db-17ae53c120fe" />  ### Expected Behavior  .  ### Logs & Screenshots  _No response_  ### Additional Context  _No response_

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

### Incident Patch 1: `36925a8f` (2026-12-09)
**Commit Message**: fix(rune): recover providers catalog and copy flight when reply channel closes (#2225)

Handle `TryRecvError::Closed` explicitly when polling the Providers
catalog load channel in `manager/poll.rs` and the `wasm32` `copy_flight`
channel in `manager/auth_flow.rs`.

Previously `try_recv().ok()` treated a closed channel as `Empty`,
leaving `self.flight` permanently active and `location_stale()` true
forever if a spawned catalog load dropped its sender without replying.

Verified with `rustfmt +1.99.1 --edition 2024 --check` and `cargo
+1.99.1 test -p codenomad-rune-app -- settings::providers status_usage`
(32 passed; new
`closed_catalog_flight_clears_loading_sets_error_and_allows_retry` test
failed before the fix and passes after).

**File**: `packages/rune-app/src/settings/providers/manager/auth_flow.rs` (modified, +17/-10)
```diff
@@ -193,17 +193,24 @@ impl Manager {
 
         #[cfg(target_arch = "wasm32")]
         {
-            if let Some((seq, rx)) = &self.copy_flight
-                && let Ok(copied) = rx.try_recv()
-            {
-                let seq = *seq;
-                self.copy_flight = None;
-                if let Some(flow) = &mut self.connect
-                    && flow.operation_seq == seq
-                {
-                    flow.link_copied = copied;
+            if let Some((seq, rx)) = &self.copy_flight {
+                match rx.try_recv() {
+                    Ok(copied) => {
+                        let seq = *seq;
+                        self.copy_flight = None;
+                        if let Some(flow) = &mut self.connect
+                            && flow.operation_seq == seq
+                        {
+                            flow.link_copied = copied;
+                        }
+                        changed = true;
+                    }
+                    Err(codenomad_client::TryRecvError::Closed) => {
+                        self.copy_flight = None;
+                        changed = true;
+                    }
+                    Err(codenomad_client::TryRecvError::Empty) => {}
                 }
-                changed = true;
             }
             if let Some(url) = self.pending_copy.take()
                 && let Some(flow) = &self.connect
```

**File**: `packages/rune-app/src/settings/providers/manager/poll.rs` (modified, +116/-3)
```diff
@@ -73,11 +73,15 @@ impl Manager {
             }
         }
 
-        if let Some(result) = self
+        let flight_result = self
             .flight
             .as_ref()
-            .and_then(|(_, reply)| reply.try_recv().ok())
-        {
+            .and_then(|(_, reply)| match reply.try_recv() {
+                Ok(result) => Some(result),
+                Err(codenomad_client::TryRecvError::Closed) => Some(Err(AuthError::Failed)),
+                Err(codenomad_client::TryRecvError::Empty) => None,
+            });
+        if let Some(result) = flight_result {
             self.flight = None;
             let expected = target.revision().wrapping_add(self.refresh_nonce);
             if self.seen == Some(expected) {
@@ -217,3 +221,112 @@ fn load_error_copy(err: AuthError) -> ErrorCopy {
         AuthError::Failed => ErrorCopy::Key("settings.providers.errors.loadFailed"),
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use crate::settings::providers::manager::AccountAction;
+    use codenomad_client::backend::Backend;
+    use std::sync::Arc;
+
+    fn test_target() -> Target {
+        let mut backend = Backend::unauthenticated("http://127.0.0.1:1/").unwrap();
+        backend.workspace = "ws1".into();
+        backend.session = "ses1".into();
+        Target {
+            backend,
+            workspace: "ws1".into(),
+            session: Some("ses1".into()),
+            owned_tab: false,
+            revision: 0,
+            mission_catalog: 0,
+            location_epoch: 0,
+            observed: None,
+            observed_location_revision: 0,
+            observed_upstream_healthy: true,
+            authority: 0,
+            native_authority: 0,
+            online: true,
+            native_online: true,
+            stats: [0; 2],
+            stats_status: None,
+            integrations: 0,
+            integrations_session: 0,
+        }
+    }
+
+    #[test]
+    fn closed_catalog_flight_clears_loading_sets_error_and_allows_retry() {
+        let target = test_target();
+        let wake: Waker = Arc::new(|| {});
+        let mut tx = Tx::default();
+
+        // Case 1: in-flight catalog load's sender drops while waiting on current revision.
+        let mut manager = Manager::default();
+        manager.expanded = true;
+        manager.scope = Some((
+            target.backend().client_id.clone(),
+            "ws1".into(),
+            Some("ses1".into()),
+        ));
+        manager.authority = target.provider_authority();
+        manager.seen_location = Some(target.location_epoch());
+        manager.seen = Some(0);
+        let (cancel, _cancelled) = bounded(1);
+        let (out, reply) = bounded(1);
+        drop(out);
+        manager.flight = Some((cancel, reply));
+        manager.pending_account = Some(AccountAction::AutoSelect {
+            integration_id: "openai".into(),
+            enabled: true,
+        });
+
+        let changed = manager.poll(
+            Some(&target),
+            1.0,
+            Some(&wake),
+            &mut tx,
+            true,
+            |c: &mut Catalog| c,
+        );
+        assert!(changed, "closed flight channel must trigger state update");
+        assert!(
+            manager.flight.is_none(),
+            "closed flight channel must not leave catalog stuck loading"
+        );
+        assert!(
+            manager.load_error.is_some(),
+            "closed flight channel on current revision must surface load_error"
+        );
+        assert!(
+            manager.pending_account.is_none(),
+            "closed flight channel must clear queued account actions"
+        );
+
+        // Case 2: a refresh bumped refresh_nonce before the old flight channel closed.
+        manager.load_error = None;
+        manager.refresh_nonce = 1;
+        let (cancel, _cancelled) = bounded(1);
+        let (out, reply) = bounded(1);
+        drop(out);
+        manager.flight = Some((cancel, reply));
+
+        let changed = manager.poll(
+            Some(&target),
+            2.0,
+            Some(&wake),
+            &mut tx,
+            false,
+            |c: &mut Catalog| c,
+        );
+        assert!(changed);
+        assert!(
+            manager.flight.is_none(),
+            "closed stale flight channel must clear flight"
+        );
+        assert!(
+            manager.load_error.is_none(),
+            "stale closed flight must not record load_error for a newer revision"
+        );
+    }
+}
```

---

### Incident Patch 2: `243c74ca` (2026-12-09)
**Commit Message**: fix(server-rs): narrow TLS certificate classification and ignore unrelated cookies (#2239)

Fixes two bugs in `packages/server-rs` uncovered while diagnosing #2044.

1. Narrow `is_tls_error` and log TLS verification causes
(`packages/server-rs/src/previews/backend/upstream.rs`): walk
`std::io::Error::get_ref()` as well as `Error::source()`, inspect typed
`rustls::Error` values first so only `InvalidCertificate(_)` and
`InvalidCertRevocationList(_)` match while non-certificate variants such
as `AlertReceived(UnrecognisedName)` return `false` immediately,
restrict string fallback matching to certificate-specific phrases (never
generic `tls` or `ssl`), and log a concise secret-free line (`code`,
host without credentials/path/query/fragment, and leaf cause) via
`host::log_file::info("remote-servers", ...)` when `transport_failure`
returns `Certificate` or `PinMismatch`.

2. Ignore unrelated cookies before percent-decoding
(`packages/server-rs/src/auth/mod.rs`): check whether a cookie belongs
to `devices::COOKIE` or `session` before validating `%` escapes and
calling `percent_decode_str`, so unrelated third-party cookies on shared
parent domains (such as `.opentunnel.xyz`) with raw `%` 

**File**: `packages/server-rs/src/auth/cookie_tests.rs` (added, +75/-0)
```diff
@@ -0,0 +1,75 @@
+use axum::{
+    Json,
+    http::{HeaderMap, HeaderValue, StatusCode as Status, header},
+};
+
+use super::{DEFAULT_COOKIE, cookies, devices};
+
+fn assert_invalid_cookie(result: Result<(Option<String>, Option<String>), crate::Error>) {
+    let (status, Json(body)) = result.expect_err("expected 400 Invalid cookie");
+    assert_eq!(status, Status::BAD_REQUEST);
+    assert_eq!(body["error"], "Invalid cookie");
+}
+
+#[test]
+fn unrelated_cookies_with_raw_percent_or_invalid_utf8_do_not_break_requests() {
+    let mut headers = HeaderMap::new();
+    headers.append(
+        header::COOKIE,
+        HeaderValue::from_str(&format!(
+            "cf_clearance=100%; bad_pct=foo%ZZbar; bad_utf8=%FF%FE; trailing=abc%; {}=dev%2Btoken; {DEFAULT_COOKIE}=sess%2F1",
+            devices::COOKIE
+        ))
+        .unwrap(),
+    );
+
+    let (session, device) = cookies(&headers, DEFAULT_COOKIE).expect("unrelated malformed cookies must be ignored");
+    assert_eq!(session.as_deref(), Some("sess/1"));
+    assert_eq!(device.as_deref(), Some("dev+token"));
+}
+
+#[test]
+fn unrelated_only_malformed_cookies_yield_none_without_error() {
+    let mut headers = HeaderMap::new();
+    headers.append(
+        header::COOKIE,
+        HeaderValue::from_static("third_party=50%off; other=%C0%AF; duplicate=1; duplicate=2; bare_flag"),
+    );
+
+    let (session, device) = cookies(&headers, DEFAULT_COOKIE).expect("unrelated cookies must be ignored");
+    assert_eq!(session, None);
+    assert_eq!(device, None);
+}
+
+#[test]
+fn malformed_codenomad_cookies_still_return_400_invalid_cookie() {
+    for raw in [
+        format!("{DEFAULT_COOKIE}=abc%2"),
+        format!("{DEFAULT_COOKIE}=abc%ZZ"),
+        format!("{DEFAULT_COOKIE}=%FF%FE"),
+        format!("{}=dev%1", devices::COOKIE),
+        format!("{}=dev%GG", devices::COOKIE),
+        format!("{}=%80", devices::COOKIE),
+        format!("good=1; {DEFAULT_COOKIE}=ok; {DEFAULT_COOKIE}=dup"),
+        format!("{}=one; {}=two", devices::COOKIE, devices::COOKIE),
+    ] {
+        let mut headers = HeaderMap::new();
+        headers.append(header::COOKIE, HeaderValue::from_str(&raw).unwrap());
+        assert_invalid_cookie(cookies(&headers, DEFAULT_COOKIE));
+    }
+}
+
+#[test]
+fn duplicate_codenomad_cookies_across_headers_return_400_invalid_cookie() {
+    let mut headers = HeaderMap::new();
+    headers.append(header::COOKIE, HeaderValue::from_str(&format!("{}=one", devices::COOKIE)).unwrap());
+    headers.append(header::COOKIE, HeaderValue::from_str(&format!("{}=two", devices::COOKIE)).unwrap());
+    assert_invalid_cookie(cookies(&headers, DEFAULT_COOKIE));
+}
+
+#[test]
+fn non_utf8_cookie_header_still_returns_400_invalid_cookie() {
+    let mut headers = HeaderMap::new();
+    headers.append(header::COOKIE, HeaderValue::from_bytes(b"other=\xff; codenomad_session=ok").unwrap());
+    assert_invalid_cookie(cookies(&headers, DEFAULT_COOKIE));
+}
```

**File**: `packages/server-rs/src/auth/mod.rs` (modified, +9/-7)
```diff
@@ -1,6 +1,8 @@
 //! The local password session (`/api/auth/*`, `/login`, `/auth/token`; loopback only) with the
 //! reference's `auth.json`, bootstrap token and named cookie, and the paired-device admission of
 //! the HTTPS listener (`devices`, `remote`, `tls`).
+#[cfg(test)]
+mod cookie_tests;
 pub mod devices;
 #[cfg(test)]
 mod logout_tests;
@@ -401,20 +403,20 @@ pub fn cookies(headers: &HeaderMap, session: &str) -> Result<(Option<String>, Op
         for field in value.to_str().map_err(|_| invalid_cookie())?.split(';') {
             let Some((name, value)) = field.split_once('=') else { continue };
             let name = name.trim();
-            let value = value.trim();
-            if value.as_bytes().iter().enumerate().any(|(i, b)| {
-                *b == b'%' && !value.as_bytes().get(i + 1..i + 3).is_some_and(|s| s.iter().all(u8::is_ascii_hexdigit))
-            }) {
-                return Err(invalid_cookie());
-            }
-            let value = percent_encoding::percent_decode_str(value).decode_utf8().map_err(|_| invalid_cookie())?;
             let slot = if name == devices::COOKIE {
                 &mut device
             } else if name == session {
                 &mut key
             } else {
                 continue;
             };
+            let value = value.trim();
+            if value.as_bytes().iter().enumerate().any(|(i, b)| {
+                *b == b'%' && !value.as_bytes().get(i + 1..i + 3).is_some_and(|s| s.iter().all(u8::is_ascii_hexdigit))
+            }) {
+                return Err(invalid_cookie());
+            }
+            let value = percent_encoding::percent_decode_str(value).decode_utf8().map_err(|_| invalid_cookie())?;
             if slot.replace(value.into_owned()).is_some() {
                 return Err(invalid_cookie());
             }
```

**File**: `packages/server-rs/src/previews/backend/upstream.rs` (modified, +175/-10)
```diff
@@ -149,36 +149,88 @@ async fn upstream_request(
     request.timeout(Duration::from_secs(8)).send().await.map_err(transport_failure)
 }
 
-pub(super) fn is_tls_error(err: &reqwest::Error) -> bool {
-    // Walk `err.source()` rather than `err` itself so the request URL in `reqwest::Error`'s
-    // display text (e.g. a hostname containing "tls" or "ssl") never triggers a false positive.
-    let mut current = std::error::Error::source(err);
+fn next_error_source<'a>(
+    error: &'a (dyn std::error::Error + 'static),
+) -> Option<&'a (dyn std::error::Error + 'static)> {
+    // std::io::Error::source() skips its wrapped custom error; inspect get_ref() first.
+    error
+        .downcast_ref::<std::io::Error>()
+        .and_then(std::io::Error::get_ref)
+        .map(|inner| inner as &(dyn std::error::Error + 'static))
+        .or_else(|| error.source())
+}
+
+fn is_certificate_error_chain(start: Option<&(dyn std::error::Error + 'static)>) -> bool {
+    // Prefer typed rustls errors first so non-certificate alerts (e.g. UnrecognizedName or
+    // BadCertificate) never fall through to string matching on an outer std::io::Error.
+    let mut current = start;
     while let Some(source) = current {
-        if source.is::<rustls::Error>() {
-            return true;
+        if let Some(tls) = source.downcast_ref::<rustls::Error>() {
+            return matches!(tls, rustls::Error::InvalidCertificate(_) | rustls::Error::InvalidCertRevocationList(_));
         }
+        current = next_error_source(source);
+    }
+    let mut current = start;
+    while let Some(source) = current {
         let msg = source.to_string().to_ascii_lowercase();
         if msg.contains("certificate")
-            || msg.contains("tls")
-            || msg.contains("ssl")
             || msg.contains("invalidpeer")
             || msg.contains("unknownissuer")
+            || msg.contains("self signed")
+            || msg.contains("notvalidforname")
+            || msg.contains("expired")
         {
             return true;
         }
-        current = source.source();
+        current = next_error_source(source);
     }
     false
 }
 
+pub(super) fn is_tls_error(err: &reqwest::Error) -> bool {
+    // Walk `err.source()` rather than `err` itself so the request URL in `reqwest::Error`'s
+    // display text never triggers a false positive.
+    is_certificate_error_chain(std::error::Error::source(err))
+}
+
+fn error_host(error: &reqwest::Error) -> String {
+    match error.url().and_then(|url| url.host_str().map(|host| (host, url.port()))) {
+        Some((host, Some(port))) => format!("{host}:{port}"),
+        Some((host, None)) => host.to_owned(),
+        None => "unknown".into(),
+    }
+}
+
+fn root_error_cause(error: &reqwest::Error) -> String {
+    let mut current = std::error::Error::source(error);
+    let mut deepest = current;
+    while let Some(source) = current {
+        deepest = Some(source);
+        current = next_error_source(source);
+    }
+    deepest.map(|source| source.to_string().replace(['\r', '\n'], " ")).unwrap_or_else(|| "unknown".into())
+}
+
 pub(super) fn transport_failure(error: reqwest::Error) -> ssh::Error {
-    if codenomad_tls_pin::is_pin_mismatch(&error) {
+    let classified = if codenomad_tls_pin::is_pin_mismatch(&error) {
         ssh::Error::PinMismatch
     } else if is_tls_error(&error) {
         ssh::Error::Certificate
     } else {
         ssh::Error::Network
+    };
+    if matches!(classified, ssh::Error::Certificate | ssh::Error::PinMismatch) {
+        crate::host::log_file::info(
+            "remote-servers",
+            &format!(
+                "TLS verification failed: code={} host={} cause={}",
+                classified.code(),
+                error_host(&error),
+                root_error_cause(&error),
+            ),
+        );
     }
+    classified
 }
 
 // hyper-util returns a drained HTTP/1.1 keep-alive connection to its idle pool asynchronously
@@ -423,3 +475,116 @@ pub async fn control(
         r = tokio::time::timeout(Duration::from_secs(10), call) => r.ok().flatten(),
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use std::io;
+
+    use tokio::io::{AsyncReadExt, AsyncWriteExt};
+
+    use super::*;
+
+    #[test]
+    fn certificate_error_chain_matches_only_certificate_failures() {
+        for cert_err in [
+            rustls::CertificateError::UnknownIssuer,
+            rustls::CertificateError::NotValidForName,
+            rustls::CertificateError::Expired,
+        ] {
+            let bare = rustls::Error::InvalidCertificate(cert_err.clone());
+            assert!(is_certificate_error_chain(Some(&bare)), "bare {cert_err:?}");
+            let wrapped = io::Error::new(io::ErrorKind::InvalidData, rustls::Error::InvalidCertificate(cert_err));
+            assert!(is_certificate_error_chain(Some(&wrapped)), "wrapped {wrapped}");
+        }
+
+        for non_cert in [
+            rustls::Error::AlertReceived(rustls::AlertDescription::Unrec
```

---

### Incident Patch 3: `31d76915` (2026-12-09)
**Commit Message**: build(ci): migrate all scripts and tests to OpenCode Bun and remove Node.js (#2230)

Complete the migration to OpenCode's embedded Bun (.opencode-bun): fix
all 57 plugin test failures under Bun (56 named-import mock bypasses in
node:fs/promises and node:child_process + 1 SQLite defensive-mode test
setup), remove tsx and .node-version, replace every actions/setup-node
and node command across workflows and scripts with bun, add the bundled
plugins CI job (typecheck, build, 158-file test suite, runtime glob
checks) on Ubuntu and Windows, and update docs and all 10 help locales.
Verified under pinned OpenCode 2.4.6 Bun 1.4.4 with zero Node: clean bun
install --frozen-lockfile --ignore-scripts (0 esbuild, 0 tsx), bun run
typecheck, bun run --cwd packages/opencode-plugins build, bun run
test:plugins (1505/1505 pass, 2 skip), bun run test:help (31/31), bun
scripts/test-release-workspace-version.mjs, 26 script/fixture test files
(141/141 pass, 2 skip), and end-to-end bun
scripts/test-plugin-runtime-native.mjs.

**File**: `.github/actions/download-cache/action.yml` (modified, +2/-2)
```diff
@@ -34,7 +34,7 @@ runs:
       shell: bash
       env:
         GH_TOKEN: ${{ github.token }}
-      run: node "$GITHUB_ACTION_PATH/../../scripts/download-cache.cjs" spec "${{ inputs.kind }}" >> "$GITHUB_OUTPUT"
+      run: bun "$GITHUB_ACTION_PATH/../../scripts/download-cache.cjs" spec "${{ inputs.kind }}" >> "$GITHUB_OUTPUT"
 
     - name: Restore ${{ inputs.kind }} cache
       id: restore
@@ -51,4 +51,4 @@ runs:
       env:
         CACHE_KEY: ${{ steps.spec.outputs.key }}
         CACHE_PATH: ${{ steps.spec.outputs.path }}
-      run: node "$GITHUB_ACTION_PATH/../../scripts/download-cache.cjs" verify "${{ inputs.kind }}"
+      run: bun "$GITHUB_ACTION_PATH/../../scripts/download-cache.cjs" verify "${{ inputs.kind }}"
```

**File**: `.github/scripts/release-pr-notes.cjs` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 // Prints the description of the pull request whose merge produced a release commit.
 // Usage: gh api "repos/<repo>/pulls?state=closed&base=main&sort=updated&direction=desc&per_page=50" \
-//   | node .github/scripts/release-pr-notes.cjs <merge commit sha>
+//   | bun .github/scripts/release-pr-notes.cjs <merge commit sha>
 // The PR is matched by merge_commit_sha: commits/<sha>/pulls returned no PR for a fresh
 // release merge commit, which exists only on main while the default branch is dev.
 
```

**File**: `.github/scripts/release-pr-notes.test.cjs` (modified, +1/-1)
```diff
@@ -32,6 +32,6 @@ test("the command prints the body unchanged, including Unicode and line breaks",
 
 test("the release workflow uses this lookup, not the default-branch-only commit association", () => {
   const workflow = fs.readFileSync(path.join(__dirname, "../workflows/reusable-release.yml"), "utf8")
-  assert.match(workflow, /pulls\?state=closed&base=main[^\n]*\n[^\n]*node \.github\/scripts\/release-pr-notes\.cjs "\$\{GITHUB_SHA\}"/)
+  assert.match(workflow, /pulls\?state=closed&base=main[^\n]*\n[^\n]*bun \.github\/scripts\/release-pr-notes\.cjs "\$\{GITHUB_SHA\}"/)
   assert.doesNotMatch(workflow, /commits\/\$\{GITHUB_SHA\}\/pulls/)
 })
```

**File**: `.github/workflows/download-cache.yml` (modified, +0/-4)
```diff
@@ -44,10 +44,6 @@ jobs:
         with:
           persist-credentials: false
 
-      - uses: actions/setup-node@v7.1.0
-        with:
-          node-version-file: .node-version
-
       - id: bun
         uses: ./.github/actions/setup-opencode-bun
         with:
```

**File**: `.github/workflows/help-pages.yml` (modified, +3/-8)
```diff
@@ -16,7 +16,6 @@ on:
       - '.opencode-bun'
       - '.github/actions/setup-opencode-bun/**'
       - 'scripts/setup-opencode-bun.sh'
-      - '.node-version'
       - '.github/workflows/help-pages.yml'
   pull_request:
     paths:
@@ -32,7 +31,6 @@ on:
       - '.opencode-bun'
       - '.github/actions/setup-opencode-bun/**'
       - 'scripts/setup-opencode-bun.sh'
-      - '.node-version'
       - '.github/workflows/help-pages.yml'
   workflow_dispatch:
   # Stable releases upload binaries from Release Binaries (main) or Rune Stable Release (rust/dev/main);
@@ -71,23 +69,20 @@ jobs:
         with:
           ref: ${{ github.event_name == 'workflow_run' && 'main' || '' }}
           persist-credentials: false
-      - uses: actions/setup-node@v7.1.0
-        with:
-          node-version-file: .node-version
       - uses: ./.github/actions/setup-opencode-bun
       - run: bun install --frozen-lockfile --ignore-scripts
       - run: bun run test:help
       - name: Resolve the latest complete stable release
         if: github.event_name != 'pull_request'
         env:
           GH_TOKEN: ${{ github.token }}
-        run: node scripts/resolve-help-release.mjs "$RUNNER_TEMP/help-release.json"
+        run: bun scripts/resolve-help-release.mjs "$RUNNER_TEMP/help-release.json"
       - name: Build help with release downloads
         if: github.event_name != 'pull_request'
-        run: node scripts/build-help.mjs --release "$RUNNER_TEMP/help-release.json"
+        run: bun scripts/build-help.mjs --release "$RUNNER_TEMP/help-release.json"
       - name: Build help without release data
         if: github.event_name == 'pull_request'
-        run: node scripts/build-help.mjs
+        run: bun scripts/build-help.mjs
       - uses: actions/upload-pages-artifact@v5.0.0
         with:
           path: dist/help
```

**File**: `.github/workflows/reusable-release.yml` (modified, +5/-5)
```diff
@@ -49,18 +49,18 @@ jobs:
         with:
           ref: ${{ inputs.ref || github.ref }}
 
-      - name: Setup Node
-        uses: actions/setup-node@v7.1.0
+      - name: Setup pinned OpenCode Bun
+        uses: ./.github/actions/setup-opencode-bun
         with:
-          node-version-file: .node-version
+          cache: "false"
 
       - name: Compute release versions
         id: versions
         env:
           BASE_VERSION_INPUT: ${{ inputs.base_version }}
           VERSION_SUFFIX: ${{ inputs.version_suffix }}
         run: |
-          BASE_VERSION=${BASE_VERSION_INPUT:-$(node -p "require('./package.json').version")}
+          BASE_VERSION=${BASE_VERSION_INPUT:-$(bun -e "console.log(require('./package.json').version)")}
           VERSION="${BASE_VERSION}${VERSION_SUFFIX}"
           TAG="v${VERSION}"
           echo "version=$VERSION" >> "$GITHUB_OUTPUT"
@@ -95,7 +95,7 @@ jobs:
             else
               payload_args+=(-F prerelease=false)
               pr_body="$(gh api "repos/${GITHUB_REPOSITORY}/pulls?state=closed&base=main&sort=updated&direction=desc&per_page=50" \
-                | node .github/scripts/release-pr-notes.cjs "${GITHUB_SHA}")"
+                | bun .github/scripts/release-pr-notes.cjs "${GITHUB_SHA}")"
               if [ -n "$pr_body" ]; then
                 payload_args+=(-f body="$pr_body")
               fi
```

**File**: `.github/workflows/reusable-rune-release.yml` (modified, +46/-43)
```diff
@@ -1019,11 +1019,6 @@ jobs:
           ref: ${{ needs.gate.outputs.sha }}
           persist-credentials: false
 
-      - name: Setup Node
-        uses: actions/setup-node@v7.1.0
-        with:
-          node-version-file: .node-version
-
       - name: Setup pinned OpenCode Bun
         uses: ./.github/actions/setup-opencode-bun
 
@@ -1063,7 +1058,7 @@ jobs:
           VER=$(awk '/name = "wasm-bindgen"/{getline; gsub(/"/, "", $3); print $3; exit}' Cargo.lock)
           cargo install --locked wasm-bindgen-cli --version "$VER"
           cargo build --locked --target wasm32-unknown-unknown --profile wasm-dist --no-default-features -p codenomad-rune-app
-          node scripts/rune/bundle-web.mjs \
+          bun scripts/rune/bundle-web.mjs \
             --wasm "${CARGO_TARGET_DIR}/wasm32-unknown-unknown/wasm-dist/codenomad-rune.wasm" --brotli-only-wasm \
             --out target/rune-web
           tar -cf "$RUNNER_TEMP/rune-web.tar" target/rune-web packages/opencode-plugins/dist/plugins
@@ -1104,10 +1099,10 @@ jobs:
           ref: ${{ needs.gate.outputs.sha }}
           persist-credentials: false
 
-      - name: Setup Node
-        uses: actions/setup-node@v7.1.0
+      - name: Setup pinned OpenCode Bun
+        uses: ./.github/actions/setup-opencode-bun
         with:
-          node-version-file: .node-version
+          cache: "false"
 
       - name: Setup Rust 1.99.1
         uses: dtolnay/rust-toolchain@master
@@ -1242,7 +1237,7 @@ jobs:
           $outDir = Join-Path $env:GITHUB_WORKSPACE "target\rune-release"
           New-Item -ItemType Directory -Force -Path $outDir | Out-Null
           $setupOut = Join-Path $outDir "CodeNomad-Rune-windows-x64-$env:VERSION-setup.exe"
-          node scripts/rune/package-windows-installer.mjs `
+          bun scripts/rune/package-windows-installer.mjs `
             --rune-exe target/dist/codenomad-rune.exe `
             --server-exe packages/server-rs/target/dist/codenomad-rs.exe `
             --plugins-dir packages/opencode-plugins/dist/plugins `
@@ -1271,7 +1266,7 @@ jobs:
         run: |
           $ErrorActionPreference = "Stop"
           $out = Join-Path $env:GITHUB_WORKSPACE "target\rune-release\CodeNomad-Server-windows-x64-$env:VERSION.zip"
-          node scripts/rune/package-server.mjs `
+          bun scripts/rune/package-server.mjs `
             --server-exe packages/server-rs/target/dist/codenomad-rs.exe `
             --public-dir target/rune-web `
             --plugins-dir packages/opencode-plugins/dist/plugins `
@@ -1570,10 +1565,10 @@ jobs:
             fi
           done
 
-      - name: Setup Node
-        uses: actions/setup-node@v7.1.0
+      - name: Setup pinned OpenCode Bun
+        uses: ./.github/actions/setup-opencode-bun
         with:
-          node-version-file: .node-version
+          cache: "false"
 
       - name: Setup Rust 1.99.1
         uses: dtolnay/rust-toolchain@master
@@ -1770,10 +1765,10 @@ jobs:
             fi
           done
 
-      - name: Setup Node
-        uses: actions/setup-node@v7.1.0
+      - name: Setup pinned OpenCode Bun
+        uses: ./.github/actions/setup-opencode-bun
         with:
-          node-version-file: .node-version
+          cache: "false"
 
       - name: Setup Rust 1.99.1
         uses: dtolnay/rust-toolchain@master
@@ -2224,10 +2219,10 @@ jobs:
           ref: ${{ needs.gate.outputs.sha }}
           persist-credentials: false
 
-      - name: Setup Node
-        uses: actions/setup-node@v7.1.0
+      - name: Setup pinned OpenCode Bun
+        uses: ./.github/actions/setup-opencode-bun
         with:
-          node-version-file: .node-version
+          cache: "false"
 
       - name: Setup Rust 1.99.1
         uses: dtolnay/rust-toolchain@master
@@ -2405,7 +2400,7 @@ jobs:
         run: |
           set -Eeuo pipefail
           OUT="target/rune-release/CodeNomad-Server-linux-x64-${VERSION}.tar.gz"
-          node scripts/rune/package-server.mjs \
+          bun scripts/rune/package-server.mjs \
             --server-exe packages/server-rs/target/dist/codenomad-rs \
             --public-dir target/rune-web \
             --plugins-dir packages/opencode-plugins/dist/plugins \
@@ -2507,10 +2502,10 @@ jobs:
           ref: ${{ needs.gate.outputs.sha }}
           persist-credentials: false
 
-      - name: Setup Node
-        uses: actions/setup-node@v7.1.0
+      - name: Setup pinned OpenCode Bun
+        uses: ./.github/actions/setup-opencode-bun
         with:
-          node-version-file: .node-version
+          cache: "false"
 
       - name: Setup Rust 1.99.1
         uses: dtolnay/rust-toolchain@master
@@ -2688,7 +2683,7 @@ jobs:
         run: |
           set -Eeuo pipefail
           OUT="target/rune-release/CodeNomad-Server-linux-arm64-${VERSION}.tar.gz"
-          node scripts/rune/package-server.mjs \
+          bun scripts/rune/package-server.mjs \
             --server-exe packages/server-rs/target/dist/codenomad-rs \
             --public-dir target/rune-we
```

**File**: `.github/workflows/rune-native.yml` (modified, +54/-27)
```diff
@@ -8,14 +8,16 @@ on:
       - 'Cargo.*'
       - 'packages/rune-app/**'
       - 'packages/server-rs/**'
-      - 'packages/opencode-plugins/src/automation/page/**'
+      - 'packages/opencode-plugins/**'
       - 'crates/**'
       - 'scripts/rune/**'
       - 'scripts/native-fixture-*'
       - 'scripts/native-product-fixture.mjs'
       - 'scripts/perf/**'
+      - 'scripts/test-runtime-globs.cjs'
       - 'scripts/vendored-patches.test.mjs'
       - 'vendor/**'
+      - '.github/scripts/**'
       - '.github/workflows/rune-native.yml'
       - '.github/workflows/rune-alpha-release.yml'
       - 'package.json'
@@ -36,6 +38,34 @@ concurrency:
   cancel-in-progress: ${{ github.ref != 'refs/heads/dev' }}
 
 jobs:
+  plugins:
+    name: Bundled plugins (${{ matrix.os }})
+    # Team pull requests are verified once after merge, by the push run on dev.
+    if: ${{ github.event_name != 'pull_request' || !contains(fromJSON('["OWNER","MEMBER","COLLABORATOR"]'), github.event.pull_request.author_association) }}
+    runs-on: ${{ matrix.os }}
+    timeout-minutes: 25
+    strategy:
+      fail-fast: false
+      matrix:
+        os: [ubuntu-latest, windows-latest]
+    defaults:
+      run:
+        shell: bash
+    steps:
+      - uses: actions/checkout@v7.0.1
+        with:
+          persist-credentials: false
+      - uses: ./.github/actions/setup-opencode-bun
+      - run: bun install --frozen-lockfile --ignore-scripts
+      - name: Typecheck and build bundled OpenCode plugins
+        run: |
+          bun run typecheck
+          bun run --cwd packages/opencode-plugins build
+      - name: Run OpenCode plugin unit tests and runtime dependency checks
+        run: |
+          bun run test:plugins
+          bun test --timeout 60000 ./scripts/test-runtime-globs.cjs ./.github/scripts/
+
   headless:
     name: Headless Rune (${{ matrix.os }})
     # Team pull requests are verified once after merge, by the push run on dev.
@@ -58,9 +88,6 @@ jobs:
       - uses: actions/checkout@v7.0.1
         with:
           persist-credentials: false
-      - uses: actions/setup-node@v7.1.0
-        with:
-          node-version-file: .node-version
       - uses: ./.github/actions/setup-opencode-bun
       - uses: dtolnay/rust-toolchain@master
         with:
@@ -97,9 +124,9 @@ jobs:
           kind: cargo
       - name: Run script tests
         run: |
-          node --test scripts/rune/*.test.mjs
-          node --test scripts/perf/*.test.mjs
-          node --test scripts/vendored-patches.test.mjs
+          bun test --timeout 60000 ./scripts/rune/
+          bun test --timeout 60000 ./scripts/perf/
+          bun test --timeout 60000 ./scripts/vendored-patches.test.mjs
       - name: Check Rust formatting, lints and style policy
         if: ${{ !cancelled() && steps.setup_env.outcome == 'success' && steps.cargo_cache.outcome != 'failure' }}
         run: |
@@ -118,13 +145,13 @@ jobs:
         run: |
           cargo build --locked -p codenomad-rune-app --bin codenomad-rune
           cargo build --locked -p codenomad-host-process --bin codenomad-fixture-job
-      - name: Run Node fixture guard and diagnostic tests
+      - name: Run fixture guard and diagnostic tests
         if: ${{ !cancelled() && steps.build_native.outcome == 'success' }}
         run: |
-          node --test scripts/native-fixture-guards.test.mjs
-          node --test scripts/native-fixture-environment.test.mjs
-          if [[ "$RUNNER_OS" == Windows ]]; then node --test scripts/native-fixture-windows-attestation.test.mjs; fi
-          node --test packages/rune-app/fixtures/*.test.mjs
+          bun test --timeout 60000 ./scripts/native-fixture-guards.test.mjs
+          bun test --timeout 60000 ./scripts/native-fixture-environment.test.mjs
+          if [[ "$RUNNER_OS" == Windows ]]; then bun test --timeout 60000 ./scripts/native-fixture-windows-attestation.test.mjs; fi
+          bun test --timeout 60000 ./packages/rune-app/fixtures/
       - name: Build shared client, state and views for WebAssembly
         id: build_wasm
         if: ${{ !cancelled() && steps.setup_env.outcome == 'success' && steps.cargo_cache.outcome != 'failure' }}
@@ -147,7 +174,7 @@ jobs:
         run: |
           suffix=''
           if [[ "$RUNNER_OS" == Windows ]]; then suffix='.exe'; fi
-          node scripts/rune/check-production.mjs --binary "$CARGO_TARGET_DIR/debug/codenomad-rune$suffix" --wasm "$CARGO_TARGET_DIR/wasm32-unknown-unknown/debug/codenomad-rune.wasm" --out "target/rune-evidence/$RUNNER_OS/production"
+          bun scripts/rune/check-production.mjs --binary "$CARGO_TARGET_DIR/debug/codenomad-rune$suffix" --wasm "$CARGO_TARGET_DIR/wasm32-unknown-unknown/debug/codenomad-rune.wasm" --out "target/rune-evidence/$RUNNER_OS/production"
       - name: Build explicit qualification support
         if: ${{ !cancelled() && steps.build_native.outcome == 'success' }}
         run: |
@@ -160,10 +187,10 @@ jobs:
         run: |
           suffix=''
           i
```

#### Recent Merged Pull Requests:
- **PR #2240** (2026-12-09): chore(opencode-plugins): remove unused fastify/pino deps and dead files (@pascalandr)
- **PR #2239** (2026-12-09): fix(server-rs): narrow TLS certificate classification and ignore unrelated cookies (@pascalandr)
- **PR #2238** (2026-12-09): perf(rune-app): avoid redundant fresh worktree scans on WorktreesChanged (@pascalandr)
- **PR #2237** (2026-12-09): refactor(rune): adopt Rune forward_wheel_to and release_wheel_owner in timeline rail (@pascalandr)
- **PR #2236** (2026-12-09): fix(rune): scope command palette action busy state and guard undo prefill (@pascalandr)
- **PR #2235** (2026-12-09): fix(rune): clear stale recall cursor and slash notice when loading edited drafts (@pascalandr)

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

## X. rune): recover providers catalog and copy flight when reply channel closes

**RULE**:
When implementing operations in `packages/rune-app/src/settings/providers/manager/auth_flow.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `36925a8f`: rune): recover providers catalog and copy flight when reply channel closes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/rune-app/src/settings/providers/manager/auth_flow.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            if let Some((seq, rx)) = &self.copy_flight {
                match rx.try_recv() {
                    Ok(copied) => {
                        let seq = *seq;
                        self.copy_flight = None;
                        if let Some(flow) = &mut self.connect
                            && flow.operation_seq == seq
                        {
                            flow.link_copied = copied;
                        }
                        changed = true;
                    }
                    Err(codenomad_client::TryRecvError::Closed) => {
                        self.copy_flight = None;
                        changed = true;
                    }
                    Err(codenomad_client::TryRecvError::Empty) => {}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            if let Some((seq, rx)) = &self.copy_flight
                && let Ok(copied) = rx.try_recv()
            {
                let seq = *seq;
                self.copy_flight = None;
                if let Some(flow) = &mut self.connect
                    && flow.operation_seq == seq
                {
                    flow.link_copied = copied;
                changed = true;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `36925a8f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
