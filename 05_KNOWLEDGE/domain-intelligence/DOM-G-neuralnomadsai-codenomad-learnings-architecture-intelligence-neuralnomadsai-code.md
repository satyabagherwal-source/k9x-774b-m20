# Domain G — Architecture Intelligence: Architecture Intelligence: neuralnomadsai-codenomad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T13:05:32.373Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T13:05:32.373Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuralnomadsai-codenomad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source**: github ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Source Version**: `218b850e`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T13:05:21.583Z  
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
> **Harvest Timestamp**: 2026-12-06T13:05:21.346Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NeuralNomadsAI/CodeNomad`
- **Description**: CodeNomad: The command center that puts AI coding on steroids.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 2684 stars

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

### Core Architecture Module: `packages/electron-app/electron/main/client-state-cross-host-child.ts`
```
import { existsSync, writeFileSync } from "node:fs"
import { CrossHostRegistration, createCrossHostOwner } from "./client-state-cross-host"
import { getProcessStartIdentity } from "./client-state-process-identity"
import { isPidAlive } from "./client-state-process"
import { ClientStateManager } from "./client-state"
import childProcess from "node:child_process"
import { syncBuiltinESMExports } from "node:module"

const [directory, startPath, readyPath, mode, userDataPath, participantReadyPath, participantContinuePath, legacyTauriDataPath, operation, payload] = process.argv.slice(2)
if (!directory || !startPath) throw new Error("Expected election directory and start path")
if (readyPath) writeFileSync(readyPath, "")
while (!existsSync(startPath)) Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 5)

const identityProbes: Record<string, unknown>[] = []
const originalSpawnSync = childProcess.spawnSync
if (process.platform === "win32") {
  childProcess.spawnSync = ((...args: Parameters<typeof originalSpawnSync>) => {
    if (args[0] !== "powershell.exe" || args[1]?.[3] !== `(Get-Process -Id ${process.pid} -ErrorAction Stop).StartTime.ToUniversalTime().Ticks`
      || identityProbes.length >= 2) return originalSpawnSync(...args)
    const started = performance.now()
    let result: ReturnType<typeof originalSpawnSync> | undefined, failure: unknown
    try { return result = originalSpawnSync(...args) }
    catch (error) { failure = error; throw error }
    finally {
      const error = failure ?? result?.error
      identityProbes.push({
        status: result?.status ?? null, signal: result?.signal ?? null,
        error: error === undefined ? undefined : {
          code: (error as NodeJS.ErrnoException).code?.slice(0, 1000),
          message: (error instanceof Error ? error.message : String(error)).slice(0, 1000),
        },
        timeout: args[2]?.timeout, elapsedMs: performance.now() - started,
        stdout: result?.stdout?.toString().slice(0, 1000) ?? "", stderr: result?.stderr?.toString().slice(0, 1000) ?? "",
      })
    }
  }) as typeof originalSpawnSync
  syncBuiltinESMExports()
}

const manager = mode === "full" && userDataPath
  ? new ClientStateManager(userDataPath, undefined, {
      crossHostElectionDirectory: directory,
      legacyTauriDataPath: legacyTauriDataPath || null,
      crossHostDependencies: {
        pidAlive: isPidAlive,
        processStartIdentity: getProcessStartIdentity,
        onParticipantPublished: participantReadyPath && participantContinuePath
          ? () => {
              writeFileSync(participantReadyPath, "")
              while (!existsSync(participantContinuePath)) Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 5)
            }
          : undefined,
      },
    })
  : undefined
const owner = manager ? undefined : createCrossHostOwner()
const registration = owner && CrossHostRegistration.register(directory, owner, true, {
  pidAlive: mode === "retire-crash" ? () => false : isPidAlive,
  processStartIdentity: getProcessStartIdentity,
  onOwnerPrepared: mode === "owner-crash" ? () => process.exit(91) : undefined,
  onOwnerRetired: mode === "retire-crash" ? () => process.exit(91) : undefined,
})
childProcess.spawnSync = originalSpawnSync
syncBuiltinESMExports()
if (manager?.isPrimary && operation === "save") {
  await manager.setRestoreEnabled(true)
  await manager.saveClientState(JSON.parse(payload))
}
const acquired = manager?.isPrimary ?? Boolean(registration?.isPrimary)
process.stdout.write(`${JSON.stringify({
  acquired,
  diagnostics: !acquired && identityProbes.length ? identityProbes : undefined,
  state: operation === "load" ? manager?.loadClientState() : undefined,
})}\n`)
process.stdin.resume()
process.stdin.once("end", () => {
  if (manager) void manager.drainAndReleasePrimary().finally(() => process.exit())
  else void registration?.release().catch((error) => { console.error(error); process.exitCode = 1 })
})

```

### Core Architecture Module: `packages/electron-app/electron/main/client-state-cross-host.ts`
```
import { randomUUID } from "node:crypto"
import { closeSync, existsSync, fsyncSync, linkSync, mkdirSync, openSync, readdirSync, readFileSync, renameSync, rmSync, unlinkSync, writeFileSync } from "node:fs"
import { lstat, readFile, readdir, rename, rm, unlink } from "node:fs/promises"
import { homedir } from "node:os"
import { basename, dirname, join, posix, win32 } from "node:path"
import { getProcessStartIdentity, type ProcessStartIdentityLookup } from "./client-state-process-identity"
import { hasErrorCode, isPidAlive, type ProcessOwner } from "./client-state-process"

export const CROSS_HOST_OWNER_DIRECTORY = "primary.owner.json"
const OWNER_FILENAME = "owner.json"
const PARTICIPANT_PREFIX = "participant."
const PARTICIPANT_SUFFIX = ".json"
const RECOVERY_PREFIX = "recovery."
const RECOVERY_SUFFIX = ".claim"
const RETIRED_PREFIX = "retired."
const ACQUIRE_ATTEMPTS = 10

export interface CrossHostLeaseDependencies {
  pidAlive(pid: number): boolean
  processStartIdentity: ProcessStartIdentityLookup
  onParticipantPublished?(): void
  onOwnerPrepared?(): void
  onOwnerRetired?(): void
  onGracefulOwnerChecked?(): void
  onGracefulOwnerRetiring?(): void
}

const defaultDependencies: CrossHostLeaseDependencies = {
  pidAlive: isPidAlive,
  processStartIdentity: getProcessStartIdentity,
}

function validHome(value: string | undefined, platform: NodeJS.Platform): string | undefined {
  if (!value) return undefined
  if (platform !== "win32") return posix.isAbsolute(value) ? value : undefined
  return /^(?:[A-Za-z]:[\\/]|\\\\)/.test(value) ? value : undefined
}

export function resolveCrossHostElectionDirectory(
  environment: NodeJS.ProcessEnv = process.env,
  platform: NodeJS.Platform = process.platform,
  fallbackHome = homedir(),
): string {
  const pathApi = platform === "win32" ? win32 : posix
  const configured = platform === "win32"
    ? validHome(environment.USERPROFILE, platform) ?? validHome(environment.HOME, platform)
    : validHome(environment.HOME, platform)
  return pathApi.join(configured ?? fallbackHome, ".codenomad", "client-state", "v2", "election")
}

export function resolveCrossHostStatePath(
  environment: NodeJS.ProcessEnv = process.env,
  platform: NodeJS.Platform = process.platform,
  fallbackHome = homedir(),
): string {
  const pathApi = platform === "win32" ? win32 : posix
  const configured = platform === "win32"
    ? validHome(environment.USERPROFILE, platform) ?? validHome(environment.HOME, platform)
    : validHome(environment.HOME, platform)
  return pathApi.join(configured ?? fallbackHome, ".codenomad", "client-state", "v2", "client-state.json")
}

export function resolveLegacyCrossHostStatePath(
  environment: NodeJS.ProcessEnv = process.env,
  platform: NodeJS.Platform = process.platform,
  fallbackHome = homedir(),
): string {
  const pathApi = platform === "win32" ? win32 : posix
  const configured = platform === "win32"
    ? validHome(environment.USERPROFILE, platform) ?? validHome(environment.HOME, platform)
    : validHome(environment.HOME, platform)
  return pathApi.join(configured ?? fallbackHome, ".codenomad", "client-state", "client-state.json")
}

export function resolveLegacyTauriDataDirectory(
  environment: NodeJS.ProcessEnv = process.env,
  platform: NodeJS.Platform = process.platform,
  fallbackHome = homedir(),
): string {
  const pathApi = platform === "win32" ? win32 : posix
  const home = platform === "win32"
    ? validHome(environment.USERPROFILE, platform) ?? validHome(environment.HOME, platform) ?? fallbackHome
    : validHome(environment.HOME, platform) ?? fallbackHome
  const root = platform === "win32"
    ? validHome(environment.APPDATA, platform) ?? pathApi.join(home, "AppData", "Roaming")
    : platform === "darwin"
      ? pathApi.join(home, "Library", "Application Support")
      : validHome(environment.XDG_DATA_HOME, platform) ?? pathApi.join(home, ".local", "share")
  return pathApi.join(root, "ai.neuralnomads.codenomad.client")
}

export function createCrossHostOwner(): ProcessOwner | undefined {
  const processStartIdentity = getProcessStartIdentity(process.pid)
  return processStartIdentity ? { pid: process.pid, runToken: randomUUID(), processStartIdentity } : undefined
}

function serializeOwner(owner: ProcessOwner): string {
  return JSON.stringify({ pid: owner.pid, runToken: owner.runToken, processStartIdentity: owner.processStartIdentity })
}

function parseOwner(value: string): ProcessOwner | undefined {
  try {
    const owner = JSON.parse(value) as Partial<ProcessOwner>
    if (Number.isInteger(owner.pid) && Number(owner.pid) > 0 && Number(owner.pid) <= 0xffff_ffff &&
      typeof owner.runToken === "string" && /^[A-Za-z0-9_-]+$/.test(owner.runToken) &&
      typeof owner.processStartIdentity === "string" && owner.processStartIdentity) {
      return { pid: Number(owner.pid), runToken: owner.runToken, processStartIdentity: owner.processStartIdentity }
    }
  } catch {}
  return undefined
}

function sameOwner(left: ProcessOwner, right: ProcessOwner): boolean {
  return left.pid === right.pid && left.runToken === right.runToken && left.processStartIdentity === right.processStartIdentity
}

function readIfExists(path: string): string | undefined {
  try { return readFileSync(path, "utf8") } catch (error) {
    if (hasErrorCode(error, "ENOENT")) return undefined
    throw error
  }
}

function sync(descriptor: number): void {
  try { fsyncSync(descriptor) } catch (error) {
    if (!["EINVAL", "ENOTSUP", "ENOSYS"].some((code) => hasErrorCode(error, code))) throw error
  }
}

function publishFile(path: string, value: string, replace = false): void {
  const temporary = join(dirname(path), `.publish.${randomUUID()}.tmp`)
  let descriptor: number | undefined
  try {
    descriptor = openSync(temporary, "wx", 0o600)
    writeFileSync(descriptor, value, "utf8")
    sync(descriptor)
    closeSync(descriptor)
    descriptor = undefined
    if (replace) renameSync(temporary, path)
    else linkSync(temporary, path)
  } finally {
    if (descriptor !== undefined) try { closeSync(descriptor) } catch {}
    try { unlinkSync(temporary) } catch {}
  }
}

function participantPath(directory: string, owner: ProcessOwner): string {
  return join(directory, `${PARTICIPANT_PREFIX}${owner.pid}.${owner.runToken}${PARTICIPANT_SUFFIX}`)
}

function recoveryPath(directory: string, owner: ProcessOwner): string {
  return join(directory, `${RECOVERY_PREFIX}${owner.pid}.${owner.runToken}${RECOVERY_SUFFIX}`)
}

function serializeParticipant(owner: ProcessOwner, cohort: ProcessOwner | null): string {
  const { pid, runToken, processStartIdentity } = owner
  return JSON.stringify({ pid, runToken, processStartIdentity, cohort })
}

function participantCohort(value: string): ProcessOwner | null | undefined {
  try {
    const record = JSON.parse(value)
    if (Object.hasOwn(record, "cohort")) return parseOwner(JSON.stringify(record.cohort)) ?? null
  } catch {}
}

function publishParticipant(path: string, owner: ProcessOwner): void {
  const value = serializeParticipant(owner, null)
  try { publishFile(path, value) } catch (error) {
    if (!hasErrorCode(error, "EEXIST") || readIfExists(path) !== value) throw error
  }
}

function ownerPath(directory: string): string {
  return join(directory, CROSS_HOST_OWNER_DIRECTORY, OWNER_FILENAME)
}

function retiredOwnerDirectory(directory: string, owner: ProcessOwner): string {
  return join(directory, `${RETIRED_PREFIX}${owner.pid}.${owner.runToken}`)
}

function ownerIsStale(owner: ProcessOwner, dependencies: CrossHostLeaseDependencies): boolean | undefined {
  if (!dependencies.pidAlive(owner.pid)) return true
  const identity = dependencies.processStartIdentity(owner.pid)
  return identity ? identity !== owner.processStartIdentity : undefined
}

function removeParticipantIfOwned(path: string, owner: ProcessOwner): void {
  const observed = readIfExists(path)
  const current = observed === undefined ? undefined : parseOwner(observed)
  if (!current || !sameOwner(current, owner)) return
  try { unlinkSync(path) } catch (error) {
    if (!hasErrorCode(error, "ENOENT")) throw error
  }
}

async function unlinkIfExists(path: string): Promise<void> {
  try { await unlink(path) } catch (error) {
    if (!hasErrorCode(error, "ENOENT")) throw error
  }
}

async function retireOwnerIfOwned(directory: string, owner: ProcessOwner, dependencies: CrossHostLeaseDependencies): Promise<void> {
  const observed = await readIfExistsAsync(ownerPath(directory))
  const current = parseOwner(observed ?? "")
  if (!current || !sameOwner(current, owner)) return
  dependencies.onGracefulOwnerChecked?.()
  // Freeze the retiring cohort before the rename admits a new owner.
  const participants = new Map<string, string>()
  for (const name of await readdir(directory)) {
    if (!name.startsWith(PARTICIPANT_PREFIX) || !name.endsWith(PARTICIPANT_SUFFIX)) continue
    const path = join(directory, name)
    const participant = await readIfExistsAsync(path)
    if (participant === undefined) continue
    const cohort = participantCohort(participant)
    if (cohort === undefined || (cohort && sameOwner(cohort, owner))) participants.set(path, participant)
  }
  if (await readIfExistsAsync(ownerPath(directory)) !== observed) return
  dependencies.onGracefulOwnerRetiring?.()
  const retired = retiredOwnerDirectory(directory, owner)
  try { await rename(join(directory, CROSS_HOST_OWNER_DIRECTORY), retired) } catch (error) {
    if (["ENOENT", "EEXIST", "ENOTEMPTY"].some((code) => hasErrorCode(error, code)) || await lstat(retired).catch(() => undefined)) return
    throw error
  }
  try {
    dependencies.onOwnerRetired?.()
    for (const [path, observedParticipant] of participants) {
      if (await readIfExistsAsync(path) !== observedParticipant) continue
      await unlinkIfExists(path)
      const participant = parseOwner(observedParticipant)
      if (participant) await unlink(recoveryPath(directory, participant)).catch(() => {})
    }
  } finally {
    
```

### Core Architecture Module: `packages/electron-app/electron/main/client-state-election-child.ts`
```
import { existsSync, writeFileSync } from "node:fs"
import { join } from "node:path"
import {
  electClientStateProcess,
  isPidAlive,
  REGISTRATION_LOCK_WAIT_MS,
  removeProcessOwnerLockIfOwned,
  removeRunningMarkerIfOwned,
  type ProcessOwner,
} from "./client-state-process"
import { getProcessStartIdentity } from "./client-state-process-identity"

const [directory, runToken, startPath, registrationWaitArgument, primaryPausedPath, primaryReleasePath] =
  process.argv.slice(2)
if (!directory || !runToken || !startPath) {
  throw new Error("Expected election directory, run token, and start path")
}

while (!existsSync(startPath)) {
  Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 5)
}

const owner: ProcessOwner = {
  pid: process.pid,
  runToken,
  processStartIdentity: getProcessStartIdentity(process.pid),
}
const primaryLockPath = join(directory, "client-state.primary.lock")
const registrationLockPath = join(directory, "client-state.registration.lock")
const registrationLockWaitMs = registrationWaitArgument
  ? Number(registrationWaitArgument)
  : REGISTRATION_LOCK_WAIT_MS
const warnings: string[] = []
const election = electClientStateProcess(
  directory,
  owner,
  { primaryLockPath, registrationLockPath },
  (message, error) => warnings.push(`${message}: ${String(error)}`),
  isPidAlive,
  registrationLockWaitMs,
  () => {
    if (!primaryPausedPath || !primaryReleasePath) {
      return
    }
    try {
      writeFileSync(primaryPausedPath, JSON.stringify(owner), { encoding: "utf8", flag: "wx" })
    } catch {
      // Only the contender that published the synchronization point owns the pause gate.
      return
    }
    while (!existsSync(primaryReleasePath)) {
      Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 5)
    }
  },
)

process.stdout.write(`${JSON.stringify({ isPrimary: election, owner, warnings })}\n`)
process.stdin.resume()
process.stdin.once("end", () => {
  removeRunningMarkerIfOwned(join(directory, `client-state.running.${owner.pid}.${owner.runToken}.json`), owner)
  removeProcessOwnerLockIfOwned(primaryLockPath, owner)
})

```

### Core Architecture Module: `packages/electron-app/electron/main/client-state-envelope.ts`
```
import { createHash, randomUUID } from "node:crypto"
import { isDeepStrictEqual } from "node:util"
import {
  CLIENT_STATE_PARTITION_ENVELOPE_VERSION,
  CLIENT_STATE_PARTITION_PROTOCOL_VERSION,
  MAX_CLIENT_STATE_ROOT_BYTES,
  validateClientStatePartitionRoot,
  validatePartitionKeys,
} from "./client-state-partitions"
import { normalizeNativeWindowState, type NativeWindowState } from "./window-state"
import { requirePreferencesRequest, type PreferencesRequest } from "./preferences-window"

export const CLIENT_STATE_MONOLITHIC_VERSION = 1
export const CLIENT_STATE_ENVELOPE_VERSION = 3
export const MAX_CLIENT_SNAPSHOT_BYTES = 1024 * 1024
export const MAX_CLIENT_STATE_WINDOWS = 16

export interface ClientWindowStateRecord {
  restoreEnabled: boolean
  snapshot?: unknown
  window?: NativeWindowState
  partitionProtocolVersion?: typeof CLIENT_STATE_PARTITION_PROTOCOL_VERSION
  partitionKeys?: string[]
}

export interface PersistedClientState {
  version: typeof CLIENT_STATE_ENVELOPE_VERSION
  activeWindowId: string
  windowOrder: string[]
  windows: Record<string, ClientWindowStateRecord>
  preferences?: PreferencesRequest
  lastPreferences?: PreferencesRequest
  preferencesWindow?: NativeWindowState
}

export interface ParsedClientState {
  state: PersistedClientState
  unsupportedFutureEnvelope: boolean
}

const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/
const hasOwn = (value: object, key: string) => Object.prototype.hasOwnProperty.call(value, key)
const hasOnlyKeys = (value: Record<string, unknown>, keys: readonly string[]) =>
  Object.keys(value).every((key) => keys.includes(key))

export function isWindowId(value: unknown): value is string {
  return typeof value === "string" && UUID.test(value)
}

export function createClientState(windowId: string = randomUUID()): PersistedClientState {
  if (!isWindowId(windowId)) throw new TypeError("Invalid client state window ID")
  return {
    version: CLIENT_STATE_ENVELOPE_VERSION,
    activeWindowId: windowId,
    windowOrder: [windowId],
    windows: { [windowId]: { restoreEnabled: true } },
  }
}

export function deterministicLegacyWindowId(content: string | Buffer): string {
  const bytes = createHash("sha256").update(content).digest().subarray(0, 16)
  bytes[6] = (bytes[6]! & 0x0f) | 0x50
  bytes[8] = (bytes[8]! & 0x3f) | 0x80
  const hex = bytes.toString("hex")
  return `${hex.slice(0, 8)}-${hex.slice(8, 12)}-${hex.slice(12, 16)}-${hex.slice(16, 20)}-${hex.slice(20)}`
}

function strictWindowState(value: unknown): NativeWindowState | undefined {
  const normalized = normalizeNativeWindowState(value)
  return normalized && isDeepStrictEqual(value, normalized) ? normalized : undefined
}

function snapshotSize(value: unknown): number | undefined {
  const serialized = JSON.stringify(value)
  return serialized === undefined ? undefined : Buffer.byteLength(serialized, "utf8")
}

function parseRecord(value: unknown): ClientWindowStateRecord | undefined {
  if (!value || typeof value !== "object" || Array.isArray(value)) return undefined
  const record = value as Record<string, unknown>
  if (!hasOnlyKeys(record, ["restoreEnabled", "snapshot", "window", "partitionProtocolVersion", "partitionKeys"])
    || typeof record.restoreEnabled !== "boolean") return undefined

  const window = hasOwn(record, "window") ? strictWindowState(record.window) : undefined
  if (hasOwn(record, "window") && !window) return undefined
  const hasProtocol = hasOwn(record, "partitionProtocolVersion")
  const hasPartitionKeys = hasOwn(record, "partitionKeys")
  const size = hasOwn(record, "snapshot") ? snapshotSize(record.snapshot) : undefined
  if (hasOwn(record, "snapshot") && size === undefined) return undefined

  let partitionKeys: string[] | undefined
  if (hasProtocol || hasPartitionKeys) {
    partitionKeys = validatePartitionKeys(record.partitionKeys)
    const rootKeys = validateClientStatePartitionRoot(record.snapshot)
    if (!hasProtocol || !hasPartitionKeys
      || record.partitionProtocolVersion !== CLIENT_STATE_PARTITION_PROTOCOL_VERSION
      || !hasOwn(record, "snapshot") || !partitionKeys || !rootKeys
      || size! > MAX_CLIENT_STATE_ROOT_BYTES
      || rootKeys.length !== partitionKeys.length
      || rootKeys.some((key, index) => key !== partitionKeys![index])) return undefined
  } else if (size !== undefined && size > MAX_CLIENT_SNAPSHOT_BYTES) {
    return undefined
  }

  return {
    restoreEnabled: record.restoreEnabled,
    ...(hasOwn(record, "snapshot") ? { snapshot: record.snapshot } : {}),
    ...(window ? { window } : {}),
    ...(partitionKeys ? {
      partitionProtocolVersion: CLIENT_STATE_PARTITION_PROTOCOL_VERSION,
      partitionKeys,
    } : {}),
  }
}

function parsePreferences(value: unknown): PreferencesRequest | undefined {
  if (!value || typeof value !== "object" || Array.isArray(value)) return undefined
  try {
    const candidate = value as Record<string, unknown>
    const request = requirePreferencesRequest(candidate.section, candidate)
    return isDeepStrictEqual(value, request) ? request : undefined
  } catch {
    return undefined
  }
}

function parseV3(envelope: Record<string, unknown>): PersistedClientState | undefined {
  if (!hasOnlyKeys(envelope, ["version", "activeWindowId", "windowOrder", "windows", "preferences", "lastPreferences", "preferencesWindow"])
    || !isWindowId(envelope.activeWindowId)
    || !Array.isArray(envelope.windowOrder)
    || envelope.windowOrder.length > MAX_CLIENT_STATE_WINDOWS
    || !envelope.windows || typeof envelope.windows !== "object" || Array.isArray(envelope.windows)) return undefined

  const windowOrder = envelope.windowOrder
  if (windowOrder.some((id) => !isWindowId(id)) || new Set(windowOrder).size !== windowOrder.length
    || (windowOrder.length > 0 && !windowOrder.includes(envelope.activeWindowId))) return undefined
  const source = envelope.windows as Record<string, unknown>
  if (Object.keys(source).length !== windowOrder.length || Object.keys(source).some((id) => !windowOrder.includes(id))) return undefined
  const windows: Record<string, ClientWindowStateRecord> = {}
  for (const id of windowOrder) {
    if (!hasOwn(source, id)) return undefined
    const record = parseRecord(source[id])
    if (!record) return undefined
    windows[id] = record
  }
  const preferences = hasOwn(envelope, "preferences") ? parsePreferences(envelope.preferences) : undefined
  if (hasOwn(envelope, "preferences") && !preferences) return undefined
  const lastPreferences = hasOwn(envelope, "lastPreferences") ? parsePreferences(envelope.lastPreferences) : preferences
  const preferencesWindow = hasOwn(envelope, "preferencesWindow") ? strictWindowState(envelope.preferencesWindow) : undefined
  if ((hasOwn(envelope, "lastPreferences") && !lastPreferences) || (hasOwn(envelope, "preferencesWindow") && !preferencesWindow)) return undefined
  return {
    version: CLIENT_STATE_ENVELOPE_VERSION,
    activeWindowId: envelope.activeWindowId,
    windowOrder: [...windowOrder],
    windows,
    ...(preferences ? { preferences } : {}),
    ...(lastPreferences ? { lastPreferences } : {}),
    ...(preferencesWindow ? { preferencesWindow } : {}),
  }
}

function parseLegacy(envelope: Record<string, unknown>, windowId: string): PersistedClientState | undefined {
  const version = envelope.version
  if (version === CLIENT_STATE_PARTITION_ENVELOPE_VERSION) {
    if (!hasOnlyKeys(envelope, ["version", "restoreEnabled", "snapshot", "window", "protocolVersion", "partitionKeys"])
      || typeof envelope.restoreEnabled !== "boolean"
      || envelope.protocolVersion !== CLIENT_STATE_PARTITION_PROTOCOL_VERSION
      || !hasOwn(envelope, "snapshot")) return undefined
    const partitionKeys = validatePartitionKeys(envelope.partitionKeys)
    const rootKeys = validateClientStatePartitionRoot(envelope.snapshot)
    const window = hasOwn(envelope, "window") ? strictWindowState(envelope.window) : undefined
    const size = snapshotSize(envelope.snapshot)
    if (!partitionKeys || !rootKeys || size === undefined || size > MAX_CLIENT_STATE_ROOT_BYTES
      || rootKeys.length !== partitionKeys.length
      || rootKeys.some((key, index) => key !== partitionKeys[index])
      || (hasOwn(envelope, "window") && !window)) return undefined
    return {
      version: CLIENT_STATE_ENVELOPE_VERSION,
      activeWindowId: windowId,
      windowOrder: [windowId],
      windows: { [windowId]: {
        restoreEnabled: envelope.restoreEnabled,
        snapshot: envelope.snapshot,
        ...(window ? { window } : {}),
        partitionProtocolVersion: CLIENT_STATE_PARTITION_PROTOCOL_VERSION,
        partitionKeys,
      } },
    }
  }

  if (version !== CLIENT_STATE_MONOLITHIC_VERSION
    || !hasOnlyKeys(envelope, ["version", "restoreEnabled", "snapshot", "window"])
    || (hasOwn(envelope, "restoreEnabled") && typeof envelope.restoreEnabled !== "boolean")) return undefined
  const window = hasOwn(envelope, "window") ? strictWindowState(envelope.window) : undefined
  const size = hasOwn(envelope, "snapshot") ? snapshotSize(envelope.snapshot) : undefined
  if ((hasOwn(envelope, "snapshot") && (size === undefined || size > MAX_CLIENT_SNAPSHOT_BYTES))
    || (hasOwn(envelope, "window") && !window)) return undefined
  return {
    version: CLIENT_STATE_ENVELOPE_VERSION,
    activeWindowId: windowId,
    windowOrder: [windowId],
    windows: { [windowId]: {
      restoreEnabled: typeof envelope.restoreEnabled === "boolean" ? envelope.restoreEnabled : true,
      ...(hasOwn(envelope, "snapshot") ? { snapshot: envelope.snapshot } : {}),
      ...(window ? { window } : {}),
    } },
  }
}

export function parseClientState(value: string, legacyWindowId?: string): ParsedClientState {
  try {
    const candidate = JSON.parse(value) as unknown
    if (!candidate || typeof candidate !== "object" || Array.isArray(candidate)) throw new TypeError("Invalid client state envelope")
    const envelope = candidate as Record<string, unknown>
    c
```

### Core Architecture Module: `packages/electron-app/electron/main/client-state-file-drafts.ts`
```
import { open } from "node:fs/promises"
import { MAX_FILE_DRAFT_BYTES, changeWorkspaceFileDrafts, normalizeWorkspaceFileDrafts } from "../../../ui/src/stores/workspace-file-drafts-codec"
import { hasErrorCode } from "./client-state-process"

// Calls run on the profile manager's write queue. Holds outlive window-record removal.
export class ClientStateFileDrafts {
  private readers = new Map<string, Set<string>>()

  constructor(private readonly path: string) {}

  release(windowId: string): void {
    this.readers.delete(windowId)
  }

  private retain(windowId: string, key: string): void {
    const keys = this.readers.get(windowId) ?? new Set<string>()
    keys.add(key)
    this.readers.set(windowId, keys)
  }

  private async read() {
    const file = await open(this.path, "r").catch(error => {
      if (!hasErrorCode(error, "ENOENT")) throw error
      return null
    })
    if (!file) return []
    try {
      const buffer = Buffer.alloc(MAX_FILE_DRAFT_BYTES + 1)
      const { bytesRead } = await file.read(buffer, 0, buffer.length, 0)
      if (bytesRead > MAX_FILE_DRAFT_BYTES) return []
      try { return normalizeWorkspaceFileDrafts(JSON.parse(buffer.toString("utf8", 0, bytesRead))) } catch { return [] }
    } finally { await file.close() }
  }

  async load(windowId: string, key: unknown, assertCurrent: () => Promise<void>) {
    const drafts = await this.read()
    await assertCurrent()
    if (key === undefined) return drafts
    const found = drafts.filter(row => row.key === key)
    if (found.length && typeof key === "string") this.retain(windowId, key)
    return found
  }

  async save(raw: unknown, windowId: string, restoreEnabled: boolean, assertCurrent: () => Promise<void>,
    write: (path: string, contents: string) => Promise<void>, isCurrentRenderer: () => boolean,
  ): Promise<boolean> {
    if (!raw || typeof raw !== "object") return false
    const { key, draft, expected } = raw as { key?: unknown; draft?: unknown; expected?: { fingerprint?: unknown; text?: unknown } | null }
    if (typeof key !== "string" || (draft !== null && (!draft || typeof draft !== "object"))
      || (expected !== null && (!expected || typeof expected !== "object"))) return false
    const value = draft === null ? null : draft as { fingerprint: string; text: string }
    if (value !== null && !restoreEnabled) return false
    const drafts = await this.read()
    await assertCurrent()
    const previous = drafts.find(row => row.key === key)
    if (!value) {
      this.readers.get(windowId)?.delete(key)
      if (Array.from(this.readers.values()).some(keys => keys.has(key))) return true
    }
    if (previous?.fingerprint !== expected?.fingerprint || previous?.text !== expected?.text) return value === null
    const next = changeWorkspaceFileDrafts(drafts, key, value)
    if (!next) return false
    await write(this.path, JSON.stringify(next))
    if (value && isCurrentRenderer()) this.retain(windowId, key)
    return true
  }
}

```

### Core Architecture Module: `packages/electron-app/electron/main/client-state-ipc.ts`
```
import type { BrowserWindow, IpcMainInvokeEvent } from "electron"
import type { ClientStateManager } from "./client-state"
import { shouldResetRendererAccessTokenForNavigation } from "./client-state-navigation"
import { isAllowedRendererOrigin } from "./renderer-origin"

interface IPCRegistrar {
  handle(channel: string, listener: (event: IpcMainInvokeEvent, ...args: unknown[]) => unknown): void
}

function validateSender(event: IpcMainInvokeEvent, mainWindow: BrowserWindow | null, allowedOrigins: string[]) {
  if (
    !mainWindow ||
    mainWindow.isDestroyed() ||
    event.sender !== mainWindow.webContents ||
    event.senderFrame !== mainWindow.webContents.mainFrame
  ) {
    throw new Error("Client state IPC is only available to the local main window")
  }

  const currentUrl = mainWindow.webContents.getURL()
  if (
    !isAllowedRendererOrigin(currentUrl, allowedOrigins) ||
    !isAllowedRendererOrigin(event.senderFrame.url, allowedOrigins) ||
    new URL(currentUrl).origin !== new URL(event.senderFrame.url).origin
  ) {
    throw new Error("Client state IPC is not available to the current renderer origin")
  }
}

export function setupClientStateIPC(
  ipcMain: IPCRegistrar,
  clientState: ClientStateManager,
  resolveWindow: (sender: IpcMainInvokeEvent["sender"]) => { id: string; window: BrowserWindow; persisted?: boolean } | undefined,
  getAllowedOrigins: (window: BrowserWindow | null) => string[],
) {
  const validate = (event: IpcMainInvokeEvent) => {
    const record = resolveWindow(event.sender)
    const window = record?.window ?? null
    validateSender(event, window, getAllowedOrigins(window))
    return record!
  }
  const handle = (
    channel: string,
    operation: (argument: unknown, token: unknown, windowId: string) => unknown,
  ) => ipcMain.handle(channel, async (event, token: unknown, argument: unknown) => {
    const { id: windowId, persisted } = validate(event)
    if (persisted === false) throw new Error("Client state persistence is unavailable for this window")
    clientState.assertRendererAccessToken(token, windowId)
    return operation(argument, token, windowId)
  })

  ipcMain.handle("client-state:claimAccess", async (event, token: unknown) => {
    const record = validate(event)
    return record.persisted === false ? false : clientState.claimClientStateAccess(token, record.id)
  })
  handle("client-state:load", (_argument, token, windowId) => clientState.loadClientStateForRenderer(windowId, token))
  handle("client-state:save", (snapshot, token, windowId) => clientState.saveClientState(snapshot, token, windowId))
  handle("client-state:loadFileDrafts", (key, token, windowId) => clientState.loadFileDrafts(token, windowId, key))
  handle("client-state:saveFileDraft", (change, token, windowId) => clientState.saveFileDraft(change, token, windowId))
  handle("client-state:commitPartitions", (payload, token, windowId) => clientState.commitClientStatePartitions(payload, token, windowId))
  handle("client-state:loadPartition", (key, token, windowId) => clientState.loadClientStatePartition(key, token, windowId))
  handle("client-state:setRestoreEnabled", (enabled, token, windowId) => {
    if (typeof enabled !== "boolean") throw new Error("Restore enabled must be a boolean")
    return clientState.setRestoreEnabled(enabled, token, windowId)
  })
  handle("client-state:clear", (_argument, token, windowId) => clientState.clearClientState(token, windowId))

  return (window: BrowserWindow): void => {
    const webContents = window.webContents
    const attached = resolveWindow(webContents)
    webContents.on("did-navigate", (_event, url) => {
      const record = resolveWindow(webContents)
      if (record && record.persisted !== false && shouldResetRendererAccessTokenForNavigation(
        url,
        false,
        true,
        (target) => isAllowedRendererOrigin(target, getAllowedOrigins(window)),
      )) {
        clientState.resetRendererAccessToken(record.id)
      }
    })
    const resetDestroyedRenderer = () => {
      if (attached && attached.persisted !== false) clientState.resetRendererAccessToken(attached.id)
    }
    webContents.on("render-process-gone", resetDestroyedRenderer)
    webContents.on("destroyed", resetDestroyedRenderer)
  }
}

```

### Core Architecture Module: `packages/electron-app/electron/main/client-state-navigation.ts`
```
import type { BrowserWindow } from "electron"
import type { ClientStateManager } from "./client-state"
import { flushRendererClientStateBeforeShutdown } from "./renderer-client-state-flush"
import { SerializedLifecycle } from "./serialized-lifecycle"

interface ClientStateNavigationDependencies {
  clientStateManager: Pick<ClientStateManager, "isPrimary">
  isTrustedOrigin(url: string): boolean
  reportFlushError(error: unknown): void
  lifecycle?: SerializedLifecycle
}

export class ClientStateNavigationController {
  private readonly lifecycle: SerializedLifecycle
  private generation = 0

  constructor(
    private readonly window: BrowserWindow,
    private readonly dependencies: ClientStateNavigationDependencies,
  ) {
    this.lifecycle = dependencies.lifecycle ?? new SerializedLifecycle()
  }

  navigate(operation: (window: BrowserWindow, generation: number) => void | Promise<void>): Promise<void> {
    const generation = ++this.generation
    if (this.lifecycle.stopped) return Promise.resolve()
    return this.lifecycle.enqueue(() => this.performNavigation(operation, generation))
  }

  isCurrent(generation: number): boolean {
    return generation === this.generation
  }

  private async performNavigation(
    operation: (window: BrowserWindow, generation: number) => void | Promise<void>,
    generation: number,
  ): Promise<void> {
    const { window } = this
    if (this.lifecycle.stopped || window.isDestroyed() || window.webContents.isDestroyed()) return
    const flush = (phase: "navigation" | "navigation-cancel") => flushRendererClientStateBeforeShutdown(
      window,
      this.dependencies.clientStateManager.isPrimary,
      this.dependencies.isTrustedOrigin,
      undefined,
      phase,
      phase === "navigation-cancel",
    )
    const cancel = async () => { await flush("navigation-cancel").catch(this.dependencies.reportFlushError) }

    try {
      await flush("navigation")
    } catch (error) {
      this.dependencies.reportFlushError(error)
      await cancel()
      return
    }

    if (this.lifecycle.stopped || window.isDestroyed() || window.webContents.isDestroyed()) return cancel()
    try { await operation(window, generation) } catch (error) {
      await cancel()
      throw error
    }
    if (!this.isCurrent(generation)) await cancel()
  }
}

export function shouldResetRendererAccessTokenForNavigation(
  url: string,
  isInPlace: boolean,
  isMainFrame: boolean,
  isTrustedOrigin: (url: string) => boolean,
): boolean {
  return isMainFrame && !isInPlace && isTrustedOrigin(url)
}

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

### Incident Patch 1: `75a469cc` (2026-12-05)
**Commit Message**: fix(extensions): an unreadable panel script no longer blocks the others (#1977)

A stored panel script this version cannot read (from a newer build, or Luau) made the whole store unavailable, so no extension could be listed or installed. It is now hidden and kept until a package of the same id replaces it.

**File**: `packages/server-rs/src/extensions/scripts.rs` (modified, +40/-33)
```diff
@@ -54,7 +54,6 @@ const PERMISSIONS: [&str; 8] = [
 const ENTRIES: [&str; 4] = ["init.js", "init.ts", "init.tsx", "init.jsx"];
 pub(super) static MODULE: LazyLock<Regex> =
     LazyLock::new(|| Regex::new(r"^[a-z][a-z0-9_-]{0,39}\.(?:js|ts|jsx|tsx|json)$").unwrap());
-static LEGACY_LUAU_MODULE: LazyLock<Regex> = LazyLock::new(|| Regex::new(r"^[a-z][a-z0-9_-]{0,39}\.luau$").unwrap());
 static RELEASE: LazyLock<Regex> = LazyLock::new(|| Regex::new(r"^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$").unwrap());
 static FETCH: LazyLock<reqwest::Client> = LazyLock::new(|| {
     reqwest::Client::builder()
@@ -234,33 +233,47 @@ pub(super) fn has_entry(files: &BTreeMap<String, String>) -> bool {
     found.is_some_and(|entry| files.get(entry).is_some_and(|text| !text.trim().is_empty()))
 }
 
-fn is_legacy_luau(files: &BTreeMap<String, String>) -> bool {
-    files.contains_key("init.luau") && files.keys().all(|name| LEGACY_LUAU_MODULE.is_match(name))
+/// The stored records as written, including those this version cannot run.
+fn stored(app: &App) -> Result<Vec<Value>, Failure> {
+    let data = storage::read_bounded(&app.data.join(STORE), json!({"version":1,"records":[]}), STORE_LIMIT)
+        .map_err(|_| UNAVAILABLE)?;
+    match (data["version"].as_u64(), data["records"].as_array()) {
+        (Some(1), Some(records)) if records.len() <= 32 => Ok(records.clone()),
+        _ => Err(UNAVAILABLE),
+    }
+}
+
+/// A stored record this version runs. An older (Luau) or a newer package is not one: it stays
+/// hidden and kept, so that it never takes the other packages down with it.
+fn known(raw: &Value) -> Option<Record> {
+    let row: Record = serde_json::from_value(raw.clone()).ok()?;
+    let files = has_entry(&row.files) && row.files.keys().all(|name| MODULE.is_match(name));
+    (valid_manifest(&row.manifest) && digest(&row.digest) && files).then_some(row)
 }
 
 fn read(app: &App) -> Result<Vec<Record>, Failure> {
-    #[derive(Deserialize)]
-    #[serde(deny_unknown_fields)]
-    struct Store {
-        version: u8,
-        records: Vec<Record>,
-    }
-    let data = storage::read_bounded(&app.data.join(STORE), json!({"version":1,"records":[]}), STORE_LIMIT)
-        .map_err(|_| UNAVAILABLE)?;
-    let parsed: Store = serde_json::from_value(data).map_err(|_| UNAVAILABLE)?;
+    let rows: Vec<Record> = stored(app)?.iter().filter_map(known).collect();
     let mut ids = std::collections::HashSet::new();
-    let sound = parsed.version == 1
-        && parsed.records.len() <= 32
-        && parsed.records.iter().all(|row| {
-            let valid_files = (has_entry(&row.files) && row.files.keys().all(|name| MODULE.is_match(name)))
-                || is_legacy_luau(&row.files);
-            valid_manifest(&row.manifest) && digest(&row.digest) && valid_files && ids.insert(row.manifest.id.as_str())
-        });
-    if sound {
-        Ok(parsed.records.into_iter().filter(|row| !is_legacy_luau(&row.files)).collect())
-    } else {
-        Err(UNAVAILABLE)
+    let unique = rows.iter().all(|row| ids.insert(row.manifest.id.as_str()));
+    drop(ids);
+    if unique { Ok(rows) } else { Err(UNAVAILABLE) }
+}
+
+/// Writes `records` beside the stored ones this version cannot run, except one that a record of
+/// the same id replaces.
+fn persist(app: &App, records: &[Record]) -> Result<(), Failure> {
+    let mut all: Vec<Value> = stored(app)?
+        .into_iter()
+        .filter(|raw| {
+            known(raw).is_none() && !records.iter().any(|row| raw["manifest"]["id"] == row.manifest.id.as_str())
+        })
+        .collect();
+    all.extend(records.iter().map(|row| json!(row)));
+    let value = json!({"version":1,"records":all});
+    if all.len() > 32 || value.to_string().len() > STORE_LIMIT {
+        return Err(LIMIT);
     }
+    storage::write(&app.data.join(STORE), &value).map_err(|_| UNAVAILABLE)
 }
 
 // Keep the comparison and atomic write together even when backends share a profile.
@@ -277,11 +290,7 @@ fn lock_store(app: &App) -> Result<File, Failure> {
 }
 
 fn save(app: &App, records: &[Record]) -> Result<(), Failure> {
-    let value = json!({"version":1,"records":records});
-    if records.len() > 32 || value.to_string().len() > STORE_LIMIT {
-        return Err(LIMIT);
-    }
-    storage::write(&app.data.join(STORE), &value).map_err(|_| UNAVAILABLE)?;
+    persist(app, records)?;
     app.emit(json!({"type":"storage.stateChanged","owner":"panelScripts","value":{}}));
     super::lifecycle::refresh_design(app);
     Ok(())
@@ -726,12 +735,10 @@ fn preferences(app: &App, id: &str, exact: &str, write: bool, input: Value) -> R
         return Ok(json!("too-large"));
     }
     data[position].preferences = input;
-    let doc = json!({"version":1,"records":data});
-    if doc.to_string().len() > STORE_LIMIT {
-        return Ok(json!("too-large"));
+    match persist(app, &data) {
+        Err(failure) if failure == LIMIT => Ok(json!("too-large")),
+        result => result.map(|()| json!("saved")),
   
```

**File**: `packages/server-rs/src/extensions/scripts/route_tests.rs` (modified, +38/-0)
```diff
@@ -298,3 +298,41 @@ async fn legacy_luau_store_entries_are_ignored_without_blocking_install() {
     assert_eq!(rows.as_array().unwrap().len(), 1);
     assert_eq!(rows[0]["digest"], preview["digest"]);
 }
+
+/// A package this version cannot run (installed by a newer one, say) hides itself and is kept as
+/// it is: it never takes the others down with it.
+#[tokio::test]
+async fn a_package_this_version_cannot_read_neither_blocks_the_others_nor_is_lost() {
+    let profile = Profile::new();
+    let mut newer: Value = serde_json::from_str(&manifest(r#"["session.context","future.permission"]"#)).unwrap();
+    newer["id"] = json!("neuralnomads.newer");
+    let unreadable = json!({"manifest": newer, "files": {"init.js": "module.exports = {};"}, "digest": "a".repeat(64),
+        "enabled": true, "preferences": {"kept": true}});
+    let path = profile.0.join("panel-scripts.json");
+    fs::write(&path, json!({"version": 1, "records": [unreadable]}).to_string()).unwrap();
+    let server = TestServer::start(vetted(routes(), profile.app())).await;
+    let url = format!("{}/api/panel-scripts", server.address);
+    let client = Client::new();
+    assert_eq!(reply(client.get(&url), Status::OK).await, json!([]));
+
+    let bytes = zip(&[
+        ("manifest.json", &manifest(r#"["session.context","panel.preferences"]"#)),
+        ("init.js", "module.exports = {};"),
+    ]);
+    let exact = format!("{:x}", Sha256::digest(&bytes));
+    let install =
+        json!({"archiveBase64": STANDARD.encode(&bytes), "digest": exact, "installed": null, "acknowledged": true});
+    reply(client.post(&url).json(&install), Status::OK).await;
+    reply(
+        client.patch(format!("{url}/neuralnomads.design")).json(&json!({"digest": exact, "enabled": true})),
+        Status::OK,
+    )
+    .await;
+    let set = json!({"instanceId": "any", "digest": exact, "method": "preferences.set", "input": {"columns": 3}});
+    assert_eq!(reply(client.post(format!("{url}/neuralnomads.design/call")).json(&set), Status::OK).await, "saved");
+    let rows = reply(client.get(&url), Status::OK).await;
+    assert_eq!(rows.as_array().unwrap().len(), 1);
+    assert_eq!(rows[0]["digest"], exact);
+    let stored: Value = serde_json::from_str(&fs::read_to_string(&path).unwrap()).unwrap();
+    assert!(stored["records"].as_array().unwrap().contains(&unreadable), "{stored}");
+}
```

---

### Incident Patch 2: `3da0d29f` (2026-12-05)
**Commit Message**: fix(rune): discover active server integrations, add Rune panel i18n keys, and wake detached windows (#1973)

Fixes three issues caught during live end-to-end testing of the USD RTX
Rune panel extension: active OpenCode 2.4.3 server integrations
reporting features.server without features.rpc are now probed for
panelBundle (preferring a ready workspace), the three new
panelExtensions i18n keys are included in rune-panel-messages.json
across all 10 locales, and detached floating windows initialize with
their own Waker via AppSpec::setup.\n\nVerified live in CodeNomad Rune
(install/review/enable, live RGBA8 viewport, click pick, zoom, USD tree,
detach/re-dock) and with unit tests (rune-theme-codenomad 8/8, server-rs
10/10, rune-app 10/10).

**File**: `crates/rune-theme-codenomad/assets/rune-panel-messages.json` (modified, +30/-0)
```diff
@@ -1,5 +1,8 @@
 {
   "en": {
+    "panelExtensions.detach": "Detach to floating window",
+    "panelExtensions.reattach": "Reattach to panel",
+    "panelExtensions.api4.integration.viewport": "Render and interact with the live viewport of an attached OpenCode integration.",
     "panelExtensions.review.replaces": "Replaces {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Solid extensions unavailable. Refresh to retry.",
@@ -12,6 +15,9 @@
     "panelExtensions.zip.tooLarge": "ZIP exceeds package limits."
   },
   "fr": {
+    "panelExtensions.detach": "Détacher en fenêtre flottante",
+    "panelExtensions.reattach": "Rattacher au panneau",
+    "panelExtensions.api4.integration.viewport": "Afficher et piloter le viewport en direct d'une intégration OpenCode attachée.",
     "panelExtensions.review.replaces": "Remplace {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Extensions Solid indisponibles. Actualisez pour réessayer.",
@@ -24,6 +30,9 @@
     "panelExtensions.zip.tooLarge": "Le ZIP dépasse les limites du paquet."
   },
   "de": {
+    "panelExtensions.detach": "In schwebendes Fenster abdocken",
+    "panelExtensions.reattach": "Wieder im Panel andocken",
+    "panelExtensions.api4.integration.viewport": "Live-Viewport einer verbundenen OpenCode-Integration anzeigen und steuern.",
     "panelExtensions.review.replaces": "Ersetzt {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Solid-Erweiterungen nicht verfügbar. Zum Wiederholen aktualisieren.",
@@ -36,6 +45,9 @@
     "panelExtensions.zip.tooLarge": "ZIP überschreitet die Paketlimits."
   },
   "es": {
+    "panelExtensions.detach": "Separar en ventana flotante",
+    "panelExtensions.reattach": "Volver a acoplar al panel",
+    "panelExtensions.api4.integration.viewport": "Mostrar e interactuar con el viewport en vivo de una integración de OpenCode conectada.",
     "panelExtensions.review.replaces": "Reemplaza {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Extensiones de Solid no disponibles. Actualiza para reintentar.",
@@ -48,6 +60,9 @@
     "panelExtensions.zip.tooLarge": "El ZIP supera los límites del paquete."
   },
   "he": {
+    "panelExtensions.detach": "נתק לחלון צף",
+    "panelExtensions.reattach": "חבר מחדש לחלונית",
+    "panelExtensions.api4.integration.viewport": "הצגה ואינטראקציה עם חלון התצוגה החי של אינטגרציית OpenCode מחוברת.",
     "panelExtensions.review.replaces": "מחליף את {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "תוספי Solid אינם זמינים. יש לרענן כדי לנסות שוב.",
@@ -60,6 +75,9 @@
     "panelExtensions.zip.tooLarge": "קובץ ה־ZIP חורג ממגבלות החבילה."
   },
   "ja": {
+    "panelExtensions.detach": "フローティングウィンドウに分離",
+    "panelExtensions.reattach": "パネルに再結合",
+    "panelExtensions.api4.integration.viewport": "接続されたOpenCode統合のライブビューポートを表示・操作します。",
     "panelExtensions.review.replaces": "置き換え対象: {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Solid 拡張機能を取得できません。更新して再試行してください。",
@@ -72,6 +90,9 @@
     "panelExtensions.zip.tooLarge": "ZIP がパッケージの上限を超えています。"
   },
   "ne": {
+    "panelExtensions.detach": "फ्लोटिङ सञ्झ्यालमा अलग गर्नुहोस्",
+    "panelExtensions.reattach": "प्यानलमा पुन: जोड्नुहोस्",
+    "panelExtensions.api4.integration.viewport": "जडान गरिएको OpenCode एकीकरणको लाइभ भ्यूपोर्ट देखाउन र अन्तरक्रिया गर्न।",
     "panelExtensions.review.replaces": "{name} {version} प्रतिस्थापन हुन्छ",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Solid विस्तारहरू उपलब्ध छैनन्। फेरि प्रयास गर्न रिफ्रेस गर्नुहोस्।",
@@ -84,6 +105,9 @@
     "panelExtensions.zip.tooLarge": "ZIP प्याकेजको सीमाभन्दा ठूलो छ।"
   },
   "ru": {
+    "panelExtensions.detach": "Открепить в плавающее окно",
+    "panelExtensions.reattach": "Закрепить обратно в панель",
+    "panelExtensions.api4.integration.viewport": "Отображать и управлять живым вьюпортом подключённой интеграции OpenCode.",
     "panelExtensions.review.replaces": "Заменяет {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Расширения Solid недоступны. Обновите список для повтора.",
@@ -96,6 +120,9 @@
     "panelExtensions.zip.tooLarge": "ZIP превышает ограничения пакета."
   },
   "tr": {
+    "panelExtensions.detach": "Yüzen pencereye ayır",
+    "panelExtensions.reattach": "Panele yeniden bağla",
+    "panelExtensions.api4.integration.viewport": "Bağlı bir OpenCode entegrasyonunun canlı görünüm penceresini gösterir ve etkileşim kurar.",
     "panelExtensions.review.replaces": "Değiştirilen: {name} {version}",
     "panelExtensions.solid.label": "Solid",
     "panelExtensions.solid.error": "Solid eklentileri kullanılamıyor. Yeniden denemek için yenileyin.",
@@ -108,6 +135,9 @@
     "panelE
```

**File**: `crates/rune-theme-codenomad/src/status_panel/customize.rs` (modified, +7/-1)
```diff
@@ -163,7 +163,13 @@ pub fn right_panel_header_with_action(
                 .items_center()
                 .border_sides([0.0, 0.0, border, 0.0], edge)
                 .border_layout()
-                .children(trailing_action.map(|btn| row().h(action_h).items_center().child(btn))),
+                .children(trailing_action.map(|btn| {
+                    row()
+                        .key("right-panel-header-trailing")
+                        .h(action_h)
+                        .items_center()
+                        .child(btn)
+                })),
         )
 }
 
```

**File**: `packages/rune-app/src/panel_scripts/detached.rs` (modified, +29/-10)
```diff
@@ -34,6 +34,7 @@ struct Bridge {
     reattach: bool,
     prefills: Vec<String>,
     shows: Vec<String>,
+    window_wake: Option<codenomad_client::Wake>,
 }
 
 pub(super) struct DetachedWindow {
@@ -64,6 +65,7 @@ impl DetachedWindow {
 #[cfg(not(test))]
 struct FloatingState {
     title: String,
+    pending: Option<(Backend, Package, Vec<(String, String)>)>,
     panel: Option<Panel>,
     lent: Option<Rc<Lent>>,
     session_cell: Rc<RefCell<Option<String>>>,
@@ -77,6 +79,7 @@ impl Default for FloatingState {
     fn default() -> Self {
         Self {
             title: String::new(),
+            pending: None,
             panel: None,
             lent: None,
             session_cell: Rc::new(RefCell::new(None)),
@@ -87,6 +90,23 @@ impl Default for FloatingState {
     }
 }
 
+#[cfg(not(test))]
+fn setup_floating(state: &mut FloatingState, wake: rune::Waker) {
+    let floating_wake: codenomad_client::Wake = Arc::new(move || wake());
+    state.bridge.lock().unwrap().window_wake = Some(floating_wake.clone());
+    if let Some((backend, package, modules)) = state.pending.take() {
+        let (panel, lent) = build_panel::<FloatingState>(
+            backend,
+            &package,
+            modules,
+            state.session_cell.clone(),
+            &floating_wake,
+        );
+        state.panel = Some(panel);
+        state.lent = Some(lent);
+    }
+}
+
 #[cfg(not(test))]
 fn render_floating(state: &FloatingState, cx: &mut Cx<FloatingState>) -> El {
     let (locale, dark) = {
@@ -216,6 +236,7 @@ fn open_detached_window(
         reattach: false,
         prefills: Vec::new(),
         shows: Vec::new(),
+        window_wake: None,
     }));
 
     let digest = package.digest.clone();
@@ -230,26 +251,21 @@ fn open_detached_window(
     #[cfg(not(test))]
     let window = {
         let session_cell = Rc::new(RefCell::new(session));
-        let (panel, lent) = build_panel::<FloatingState>(
-            backend,
-            &package,
-            modules,
-            session_cell.clone(),
-            &main_wake,
-        );
+        let window_id = format!("panel-extension-{}", package.id);
         let state = FloatingState {
             title: package.name.clone(),
-            panel: Some(panel),
-            lent: Some(lent),
+            pending: Some((backend, package, modules)),
+            panel: None,
+            lent: None,
             session_cell,
             bridge: bridge.clone(),
             _lifetime: lifetime.clone(),
             main_wake: Some(main_wake),
         };
         let win_title = strings::with_locale(locale, || strings::t("panelExtensions.title"));
         let mut spec = settings::spec(win_title, FloatingState::default, render_floating);
+        spec.setup = Some(setup_floating);
         spec.poll = Some(poll_floating);
-        let window_id = format!("panel-extension-{}", package.id);
         Some(rune::open_window(
             rune::WindowSpec::new(&window_id, spec).state(state),
         ))
@@ -293,6 +309,9 @@ pub(super) fn poll_detached(
             b.session = session.clone();
             b.locale = locale;
             b.dark = dark;
+            if let Some(wake) = &b.window_wake {
+                wake();
+            }
             changed = true;
         }
         prefills.append(&mut b.prefills);
```

**File**: `packages/server-rs/src/app.rs` (modified, +2/-1)
```diff
@@ -260,7 +260,8 @@ impl App {
         self.inner.lock().unwrap().workspaces.iter().find(|w| w.id.to_string() == id).cloned().ok_or_else(not_found)
     }
     pub fn any_workspace(&self) -> Option<Workspace> {
-        self.inner.lock().unwrap().workspaces.first().cloned()
+        let inner = self.inner.lock().unwrap();
+        inner.workspaces.iter().find(|w| w.status == "ready").or_else(|| inner.workspaces.first()).cloned()
     }
     pub fn note_session_placement_change(&self, session_id: Option<&str>) {
         let mut tracker = self.session_placement.lock().unwrap();
```

**File**: `packages/server-rs/src/extensions/scripts_integration.rs` (modified, +4/-1)
```diff
@@ -322,7 +322,10 @@ pub(super) async fn discover_integration_panels(
     let integration_ids: Vec<String> = snapshot
         .runtime
         .iter()
-        .filter(|entry| matches!(entry.state, RuntimeState::Active) && entry.features.rpc == Some(true))
+        .filter(|entry| {
+            matches!(entry.state, RuntimeState::Active)
+                && (entry.features.rpc == Some(true) || entry.features.server == Some(true))
+        })
         .filter_map(|entry| entry.id.as_deref()?.strip_prefix("neuralnomads."))
         .filter(|id| valid_integration_id(id) && seen.insert((*id).to_owned()))
         .take(MAX_INTEGRATION_PROBES)
```

---

### Incident Patch 3: `218b850e` (2026-12-06)
**Commit Message**: fix(rune): restore inactive tabs in background and hydrate pending prompts (#1987)

Restored inactive project tabs in CodeNomad Rune showed a red
Unavailable dot on restart and surfaced no live activity or pending
questions/permissions until clicked, because their workspaces were never
opened in the background and pending requests were not hydrated without
an active agent::Ui.

This removes the spurious Unavailable status dot, opens matching
inactive restored workspace tabs in the background (reusing the
already-opened Project on click and releasing on close/stop), and
hydrates workspace-wide pending questions and permissions for opened
tabs without a live agent::Ui.

Verified with new regression tests in background_restore_tests, full
codenomad-rune-app test suite (2186 passed), cargo fmt,
rune-style-policy, wasm32 check, and workspace clippy.

**File**: `packages/rune-app/src/launcher/connection.rs` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ pub(super) struct ManagedRenewal {
 const MAX_ATTEST_ATTEMPTS: usize = 3;
 const MAX_RENEWAL_ATTEMPTS: u8 = 2;
 
-pub(super) fn watch_catalogue(l: &mut Launcher) {
+pub(crate) fn watch_catalogue(l: &mut Launcher) {
     if l.catalogue_watch.is_none()
         && let Some(backend) = &l.connection
     {
```

**File**: `packages/rune-app/src/launcher/mod.rs` (modified, +3/-1)
```diff
@@ -57,6 +57,7 @@ use crate::{
     history::Result,
 };
 use codenomad_client::{Receiver, bounded, runtime::Instant};
+pub(crate) use connection::watch_catalogue;
 #[cfg(all(test, feature = "test-support", not(target_arch = "wasm32")))]
 pub(crate) use connection::{
     ANDROID_QR_SCAN_MIME, apply_qr_scan_payload, finish_qr_scan_pick, qr_scan_error_key,
@@ -75,8 +76,8 @@ use poll::apply_connected;
 pub(crate) use poll::apply_connected_for_test;
 pub use poll::poll;
 pub(crate) use poll::session_loaded;
-pub(crate) use projects::set_project;
 pub use projects::{choose_project, open, open_temporary_folder, restore};
+pub(crate) use projects::{matches_saved_backend, restore_opened, set_project};
 #[cfg(target_arch = "wasm32")]
 pub(crate) use reopen::reopen;
 use rune::{Tx, edit::TextEdit};
@@ -247,6 +248,7 @@ enum Reply {
     },
     AuthenticationExpired(Backend),
     Opened(crate::workspace::opening::Opening, Sessions, Restored),
+    RestoredProject(Project, Sessions, Restored),
     Listed(String, Sessions, Option<String>),
     Created(
         Backend,
```

**File**: `packages/rune-app/src/launcher/poll.rs` (modified, +4/-1)
```diff
@@ -143,7 +143,10 @@ pub fn poll(s: &mut State, tx: &mut Tx) -> bool {
         }
         return changed;
     };
-    let protected_ids = if matches!(result, Ok(Reply::Opened(..) | Reply::Listed(..))) {
+    let protected_ids = if matches!(
+        result,
+        Ok(Reply::Opened(..) | Reply::RestoredProject(..) | Reply::Listed(..))
+    ) {
         protected_session_ids(s)
     } else {
         HashSet::new()
```

**File**: `packages/rune-app/src/launcher/projects.rs` (modified, +89/-50)
```diff
@@ -139,6 +139,63 @@ pub fn open_temporary_folder(
     true
 }
 
+pub(crate) fn matches_saved_backend(l: &Launcher, saved: &crate::workspace::Workspace) -> bool {
+    let local = l.local_connection();
+    if let Some(selected) = &l.saved_server {
+        saved.backend_id.as_deref() == Some(&selected.profile.id)
+            && saved.server_id.is_some()
+            && saved.server_id == l.server_id
+    } else if local {
+        saved.backend_id.is_none()
+    } else {
+        saved.backend_id.as_deref()
+            == Some(if cfg!(target_arch = "wasm32") {
+                "web"
+            } else {
+                "external"
+            })
+            && saved.server_id.is_some()
+            && saved.server_id == l.server_id
+    }
+}
+
+async fn bind_saved_session(
+    backend: &crate::backend::Backend,
+    project: &Project,
+    saved: &crate::workspace::Workspace,
+) -> crate::history::Result<Restored> {
+    let mut bound = Restored::Empty;
+    for id in saved
+        .active_session_id
+        .iter()
+        .chain(&saved.view.restore_parent_session)
+    {
+        let fence = super::sessions::placement_fence(backend, project, id);
+        match backend.bind_history_selection(project, id, false).await {
+            Ok((session_backend, session, slug, stamp)) => {
+                bound = Restored::Bound(
+                    session_backend,
+                    session.title,
+                    slug,
+                    fence.map(|fence| (fence, stamp)),
+                );
+                break;
+            }
+            Err(err) if err.is::<SessionMissing>() => {
+                if matches!(bound, Restored::Empty) {
+                    bound = Restored::Missing(
+                        id.clone(),
+                        err.downcast_ref::<SessionMissing>()
+                            .is_some_and(|reason| reason.is_deleted()),
+                    );
+                }
+            }
+            Err(err) => return Err(err),
+        }
+    }
+    Ok(bound)
+}
+
 pub fn restore(s: &mut State, saved: crate::workspace::Workspace) {
     let intent = s
         .workspace
@@ -157,24 +214,7 @@ pub fn restore(s: &mut State, saved: crate::workspace::Workspace) {
     if l.server_id.is_none() && backend.client.needs_capability_recheck() {
         return;
     }
-    let local = l.local_connection();
-    let identity = if let Some(selected) = &l.saved_server {
-        saved.backend_id.as_deref() == Some(&selected.profile.id)
-            && saved.server_id.is_some()
-            && saved.server_id == l.server_id
-    } else if local {
-        saved.backend_id.is_none()
-    } else {
-        saved.backend_id.as_deref()
-            == Some(if cfg!(target_arch = "wasm32") {
-                "web"
-            } else {
-                "external"
-            })
-            && saved.server_id.is_some()
-            && saved.server_id == l.server_id
-    };
-    if !identity {
+    if !matches_saved_backend(l, &saved) {
         l.error = Some("rune.restore_error");
         return;
     }
@@ -188,39 +228,38 @@ pub fn restore(s: &mut State, saved: crate::workspace::Workspace) {
     l.job("rune.restore_error", async move {
         let opening = pending.create(&saved.folder).await?;
         let rows = backend.sessions(&opening.project, None).await?;
-        let mut bound = Restored::Empty;
-        for id in saved
-            .active_session_id
-            .iter()
-            .chain(&saved.view.restore_parent_session)
-        {
-            let fence = super::sessions::placement_fence(&backend, &opening.project, id);
-            match backend
-                .bind_history_selection(&opening.project, id, false)
-                .await
-            {
-                Ok((session_backend, session, slug, stamp)) => {
-                    bound = Restored::Bound(
-                        session_backend,
-                        session.title,
-                        slug,
-                        fence.map(|fence| (fence, stamp)),
-                    );
-                    break;
-                }
-                Err(err) if err.is::<SessionMissing>() => {
-                    if matches!(bound, Restored::Empty) {
-                        bound = Restored::Missing(
-                            id.clone(),
-                            err.downcast_ref::<SessionMissing>()
-                                .is_some_and(|reason| reason.is_deleted()),
-                        );
-                    }
-                }
-                Err(err) => return Err(err),
-            }
-        }
+        let bound = bind_saved_session(&backend, &opening.project, &saved).await?;
         Ok(Reply::Opened(opening, rows, bound))
     });
     l.pending_restore_intent = Some(intent);
 }
+
+pub(crate) fn restore_opened(s: &mut State, project: Project, saved: crate::workspace::Workspace) {
+    let intent = s
+        .workspace
+        .as_ref()
+        .map(|ui| ui.active_
```

**File**: `packages/rune-app/src/launcher/reply.rs` (modified, +151/-109)
```diff
@@ -8,7 +8,12 @@ use super::{
 };
 #[cfg(target_arch = "wasm32")]
 use super::{linked, reopen};
-use crate::{Phase, State, backend::Backend, catalog::Session, history::Result};
+use crate::{
+    Phase, State,
+    backend::Backend,
+    catalog::{Project, Session, Sessions},
+    history::Result,
+};
 use rune::{Tx, edit::TextEdit};
 use std::collections::{HashMap, HashSet};
 
@@ -117,114 +122,31 @@ pub(super) fn apply(s: &mut State, result: Result<Reply>, ctx: ReplyContext, tx:
                 tx.instant();
                 return true;
             }
-            l.folder = TextEdit::new(&project.path);
-            l.removed_recents
-                .retain(|path| !codenomad_client::same_server_path(path, &project.path));
-            set_project(l, Some(project.clone()));
-            l.linked = Default::default();
-            l.creation_uncertain = false;
-            l.creation_uncertain_linked = None;
-            l.rebind_after_send = None;
-            l.failed_detached_workspaces.remove(&project.id);
-            let stopped_meta = stopped_during_pending.get(&project.id).copied();
-            let stopped_in_flight = stopped_meta.is_some();
-            let current_stream_generation = l.workspace_stream_generation;
-            let needs_reconcile = !stopped_in_flight
-                && (stopped_during_pending_overflow
-                    || (current_stream_generation % 2 == 1
-                        && pending_stream_generation != current_stream_generation));
-            if !stopped_in_flight {
-                if !stopped_during_pending_overflow
-                    && let Some((reconcile_generation, opened_after, _)) = &mut l.detached_reconcile
-                    && pending_stream_generation == *reconcile_generation
-                {
-                    opened_after.insert(project.id.clone());
-                } else if !l.authentication_required
-                    && let Some((reconcile_generation, mut opened_after, _)) =
-                        l.detached_reconcile.take()
-                {
-                    opened_after.remove(&project.id);
-                    spawn_detached_reconcile_with(l, reconcile_generation, opened_after);
-                }
-            }
-            connection::watch_catalogue(l);
-            l.apply_listing(rows, false, None);
-            l.search = TextEdit::new("");
-            let auth_required = l.authentication_required;
-            crate::workspace::opened(s, &project);
-            match restored {
-                Restored::Bound(backend, title, slug, proof)
-                    if !auth_required && !stopped_in_flight =>
-                {
-                    if stale_connection {
-                        choose_destination(s, backend.session, None, tx);
-                    } else {
-                        sessions::bind_restored(s, backend, title, &slug, proof, tx);
-                    }
-                }
-                Restored::Bound(..) if stopped_in_flight => {
-                    crate::git::project_opened(s);
-                    crate::workspace::restore_files_mode(s);
-                }
-                Restored::Bound(..) => {}
-                Restored::Missing(id, is_deleted) => {
-                    retire_session(s, &id, is_deleted);
-                    crate::git::project_opened(s);
-                    crate::workspace::restore_files_mode(s);
-                }
-                Restored::Empty => {
-                    crate::git::project_opened(s);
-                    crate::workspace::restore_files_mode(s);
-                }
-            }
-            if !auth_required
-                && stopped_meta.is_none()
-                && let Some((backend, listed)) = s
-                    .screen
-                    .launcher()
-                    .and_then(|l| Some((l.connection.clone()?, l.listed_sessions.clone())))
-            {
-                let empty = HashSet::new();
-                let verified_listed = if stale_connection { &empty } else { &listed };
-                crate::workspace::check_restored_draft_sessions(
-                    s,
-                    &backend,
-                    &project,
-                    verified_listed,
-                );
-            }
-            disconnected::clear_for_workspace(s, &project.id);
-            if let Some((deleted, temporary_retained)) = stopped_meta {
-                let _ = crate::workspace::detach_stopped_temporary(
-                    s,
-                    &project.id,
-                    deleted,
-                    temporary_retained,
-                    tx,
-                );
-                crate::workspace::deliver_detached_events(
-                    s,
-                    &[codenomad_client::transport::WorkspaceEvent::Stopped {
-                        workspace_id: project.id,
-                        deleted,
-                        temporary_retained,
-                    }],
-                );
-            } else if
```

**File**: `packages/rune-app/src/workspace/mod.rs` (modified, +13/-13)
```diff
@@ -51,19 +51,19 @@ pub(crate) use state::{
     auto_cleanup_abort_for_project, auto_cleanup_abort_for_session,
     auto_cleanup_abort_if_protected, auto_cleanup_is_deleting_session, bound_with_adopt,
     can_close_active, can_new, can_switch_tabs, capture, capture_files_mode,
-    check_restored_draft_sessions, clear_temporary_mark, close, close_after_keep, close_ordinary,
-    confirm_unconfirmed, connected, conversation_stream_clients_for, detach_dead_temporary,
-    detach_stopped_temporary, draft_changed, file_draft_status, file_wrap, files_tab,
-    finish_discarded, finish_saved_command, has_conversation_stream_for, has_temporary_tabs,
-    has_unconfirmed, input_ready, matches_saved_command, new_tab,
-    note_restored_draft_sessions_present, note_session_deleted, note_unconfirmed,
-    open_tab_for_folder, opened, panel_width, pasted_draft_admissible, pending_prompt_ids, poll,
-    poll_file_drafts, prepare_open, prompt_receipts_full, reconcile_saved_shells,
-    reconcile_temporary_folders, recover_missing_session_draft, remove_cleaned_session,
-    remove_closed_recent, rename_folder, rename_tab, renew_connection, restore_files_mode,
-    restore_stashed, resume, resume_restored_draft_checks, retry, schedule_blank_cleanup,
-    schedule_catalogue, schedule_catalogue_refresh, select, select_index, select_relative,
-    session_cleanup_protected, session_deleted_hook, stash_for_discard,
+    check_restored_draft_sessions, clear_failed_background_restore, clear_temporary_mark, close,
+    close_after_keep, close_ordinary, confirm_unconfirmed, connected,
+    conversation_stream_clients_for, detach_dead_temporary, detach_stopped_temporary,
+    draft_changed, file_draft_status, file_wrap, files_tab, finish_discarded, finish_saved_command,
+    has_conversation_stream_for, has_temporary_tabs, has_unconfirmed, input_ready,
+    matches_saved_command, new_tab, note_restored_draft_sessions_present, note_session_deleted,
+    note_unconfirmed, open_tab_for_folder, opened, panel_width, pasted_draft_admissible,
+    pending_prompt_ids, poll, poll_file_drafts, prepare_open, prompt_receipts_full,
+    reconcile_saved_shells, reconcile_temporary_folders, recover_missing_session_draft,
+    remove_cleaned_session, remove_closed_recent, rename_folder, rename_tab, renew_connection,
+    restore_files_mode, restore_stashed, resume, resume_restored_draft_checks, retry,
+    schedule_blank_cleanup, schedule_catalogue, schedule_catalogue_refresh, select, select_index,
+    select_relative, session_cleanup_protected, session_deleted_hook, stash_for_discard,
     stashed_has_in_memory_state, status, strip, sync_no_session_draft, tab_folder, tab_rename_seed,
     temporary_recent_folder, temporary_tab_info, toggle_file_wrap, unconfirmed_drafts_full,
     unselect_missing, unselect_session, window_inline_usage_without_history,
```

**File**: `packages/rune-app/src/workspace/state/background_restore.rs` (added, +142/-0)
```diff
@@ -0,0 +1,142 @@
+//! Opens restored inactive workspace tabs on the connected server in the background so
+//! catalogue SSE events and active/pending session hydration surface activity and prompts
+//! without requiring the user to visit each tab first.
+use super::{State, Tab, Tx, Ui};
+use crate::workspace::opening::Opening;
+use codenomad_client::{Receiver, TryRecvError, bounded};
+
+const MAX_BACKGROUND_RESTORES: usize = 2;
+
+pub(super) struct InFlight {
+    intent: String,
+    connection_generation: u64,
+    reply: Receiver<crate::history::Result<Opening>>,
+}
+
+impl InFlight {
+    pub(super) fn intent(&self) -> &str {
+        &self.intent
+    }
+}
+
+pub(super) fn poll(s: &mut State, ui: &mut Ui, tx: &mut Tx) -> bool {
+    let Some(l) = s.screen.launcher() else {
+        return false;
+    };
+    #[cfg(not(target_arch = "wasm32"))]
+    let booting = l.booting();
+    #[cfg(target_arch = "wasm32")]
+    let booting = false;
+    let auth_required = l.authentication_required;
+    let connection_generation = l.connection_generation;
+    let backend = l.connection.clone();
+    let can_launch = ui.ready
+        && !booting
+        && !auth_required
+        && !l.pending
+        && backend
+            .as_ref()
+            .is_some_and(|b| !(l.server_id.is_none() && b.client.needs_capability_recheck()));
+
+    let mut changed = false;
+    let mut adopted_any = false;
+    let mut active_in_flight = 0usize;
+
+    for (index, entry) in ui.entries.iter_mut().enumerate() {
+        let Some(in_flight) = entry.background_restore.take() else {
+            continue;
+        };
+        let still_applicable = index != ui.active
+            && entry.project.is_none()
+            && entry.cache.is_none()
+            && matches!(&entry.saved, Tab::Workspace(_))
+            && !auth_required
+            && in_flight.connection_generation == connection_generation;
+        if !still_applicable {
+            ui.openings.revoke_intent(&in_flight.intent);
+            continue;
+        }
+        match in_flight.reply.try_recv() {
+            Ok(Ok(opening)) => {
+                let project = opening.project.clone();
+                let binding = opening.backend.clone();
+                if opening.adopt().is_ok() {
+                    if let Tab::Workspace(saved) = &mut entry.saved {
+                        saved.workspace_id = Some(project.id.clone());
+                        saved.temporary = project.temporary;
+                    }
+                    entry.project = Some(project);
+                    entry.binding = Some(binding);
+                    entry.background_only = true;
+                    adopted_any = true;
+                    changed = true;
+                }
+            }
+            Ok(Err(_)) | Err(TryRecvError::Closed) => {}
+            Err(TryRecvError::Empty) => {
+                entry.background_restore = Some(in_flight);
+                active_in_flight += 1;
+            }
+        }
+    }
+
+    if adopted_any {
+        if let Some(l) = s.screen.launcher_mut() {
+            crate::launcher::watch_catalogue(l);
+        }
+        ui.changed();
+        tx.instant();
+    }
+
+    if !can_launch || active_in_flight >= MAX_BACKGROUND_RESTORES {
+        return changed;
+    }
+    let Some(backend) = backend else {
+        return changed;
+    };
+    let Some(l) = s.screen.launcher() else {
+        return changed;
+    };
+    let wake = s.wake.clone();
+
+    for (index, entry) in ui.entries.iter_mut().enumerate() {
+        if active_in_flight >= MAX_BACKGROUND_RESTORES {
+            break;
+        }
+        if index == ui.active
+            || entry.project.is_some()
+            || entry.cache.is_some()
+            || entry.background_restore.is_some()
+            || entry.background_restore_attempted == Some(connection_generation)
+        {
+            continue;
+        }
+        let Tab::Workspace(saved) = &entry.saved else {
+            continue;
+        };
+        if saved.folder.is_empty() || !crate::launcher::matches_saved_backend(l, saved) {
+            continue;
+        }
+        let intent = format!("bg-restore:{}", entry.key);
+        let Ok(pending) = ui.openings.begin(backend.clone(), &intent) else {
+            break;
+        };
+        entry.background_restore_attempted = Some(connection_generation);
+        let folder = saved.folder.clone();
+        let (out, reply) = bounded(1);
+        let wake = wake.clone();
+        crate::platform::spawn(async move {
+            let result = pending.create(&folder).await;
+            let _ = out.send(result).await;
+            wake();
+        });
+        entry.background_restore = Some(InFlight {
+            intent,
+            connection_generation,
+            reply,
+        });
+        active_in_flight += 1;
+    }
+
+    changed
+}
```

**File**: `packages/rune-app/src/workspace/state/background_restore_tests.rs` (added, +480/-0)
```diff
@@ -0,0 +1,480 @@
+use super::*;
+use crate::init;
+use codenomad_client::{
+    agent_api::{Form, FormOwner, FormsSnapshot, Permission},
+    http::Http,
+};
+use serde_json::json;
+use std::{
+    collections::HashMap,
+    io::{Read, Write},
+    net::TcpListener,
+    sync::{
+        Arc, Mutex,
+        atomic::{AtomicBool, Ordering},
+    },
+    time::{Duration, Instant},
+};
+
+fn saved_workspace(folder: &str, session_id: Option<&str>) -> Workspace {
+    Workspace {
+        backend_id: Some("external".into()),
+        server_id: Some("srv-restore".into()),
+        folder: folder.into(),
+        project_name: None,
+        temporary: false,
+        occurrence: 0,
+        workspace_id: None,
+        active_session_id: session_id.map(str::to_owned),
+        drafts: Default::default(),
+        attachment_drafts: Default::default(),
+        attachment_parts: Default::default(),
+        view: Default::default(),
+    }
+}
+
+fn tab_description(rt: &rune::Runtime<State>, tab_key: &str) -> Option<String> {
+    let key = format!("t-{tab_key}");
+    rt.elements()
+        .into_iter()
+        .find(|el| el.key.as_deref() == Some(key.as_str()))
+        .and_then(|el| el.description)
+}
+
+#[test]
+fn restored_inactive_tabs_have_no_unavailable_dot_hydrate_activity_and_pending_and_reuse_project() {
+    let listener = TcpListener::bind("127.0.0.1:0").unwrap();
+    listener.set_nonblocking(true).unwrap();
+    let address = format!("http://{}/", listener.local_addr().unwrap());
+
+    let create_counts: Arc<Mutex<HashMap<String, usize>>> = Arc::new(Mutex::new(HashMap::new()));
+    let released: Arc<Mutex<Vec<String>>> = Arc::new(Mutex::new(Vec::new()));
+    let stop = Arc::new(AtomicBool::new(false));
+
+    let creates_srv = create_counts.clone();
+    let released_srv = released.clone();
+    let stop_srv = stop.clone();
+
+    let server = std::thread::spawn(move || {
+        let mut next_id = 0usize;
+        while !stop_srv.load(Ordering::Relaxed) {
+            let Ok((mut socket, _)) = listener.accept() else {
+                std::thread::sleep(Duration::from_millis(2));
+                continue;
+            };
+            socket.set_nonblocking(false).unwrap();
+            socket
+                .set_read_timeout(Some(Duration::from_secs(2)))
+                .unwrap();
+            let mut raw = Vec::new();
+            let mut byte = [0u8; 1];
+            let mut ok = true;
+            while !raw.ends_with(b"\r\n\r\n") {
+                if raw.len() > 16384 || socket.read_exact(&mut byte).is_err() {
+                    ok = false;
+                    break;
+                }
+                raw.push(byte[0]);
+            }
+            if !ok {
+                continue;
+            }
+            let header = String::from_utf8_lossy(&raw).to_string();
+            let line = header.lines().next().unwrap_or("").to_string();
+            let content_length = header
+                .lines()
+                .find_map(|l| {
+                    l.split_once(':')
+                        .filter(|(k, _)| k.eq_ignore_ascii_case("content-length"))
+                        .and_then(|(_, v)| v.trim().parse::<usize>().ok())
+                })
+                .unwrap_or(0);
+            let mut body_bytes = vec![0u8; content_length];
+            if content_length > 0 && socket.read_exact(&mut body_bytes).is_err() {
+                continue;
+            }
+            let mut parts = line.split_whitespace();
+            let method = parts.next().unwrap_or("");
+            let path = parts.next().unwrap_or("");
+
+            if method == "GET" && path.starts_with("/api/events") {
+                let stop_sse = stop_srv.clone();
+                std::thread::spawn(move || {
+                    let _ = socket.write_all(
+                        b"HTTP/1.1 200 OK\r\nContent-Type: text/event-stream\r\nCache-Control: no-cache\r\n\r\n: ok\n\n",
+                    );
+                    let _ = socket.flush();
+                    while !stop_sse.load(Ordering::Relaxed) {
+                        std::thread::sleep(Duration::from_millis(20));
+                    }
+                });
+                continue;
+            }
+
+            let (status, resp_body) = if method == "POST" && path == "/api/workspaces" {
+                let input: serde_json::Value = serde_json::from_slice(&body_bytes).unwrap();
+                let folder = input["path"].as_str().unwrap().to_owned();
+                *creates_srv
+                    .lock()
+                    .unwrap()
+                    .entry(folder.clone())
+                    .or_insert(0) += 1;
+                let ws_id = match folder.as_str() {
+                    "/proj-a" => "ws-a".to_owned(),
+                    "/proj-b" => "ws-b".to_owned(),
+                    "/proj-c" => "ws-c".to_owned(),
+                    _ => {
+                        next_id += 1;
+                        format!("ws-extra-{
```

#### Recent Merged Pull Requests:
- **PR #1987** (2026-12-06): fix(rune): restore inactive tabs in background and hydrate pending prompts (@pascalandr)
- **PR #1985** (2026-12-06): chore(rune): sync NeuralNomadsAI/rune fork to upstream dev 35a841b12 (@pascalandr)
- **PR #1984** (2026-12-06): test(rune): draw the launcher's SideCar row before clicking it (@pascalandr)
- **PR #1981** (2026-12-06): feat(extensions): panel scripts carry their own OpenCode agents and skills (@pascalandr)
- **PR #1980** (2026-12-05): test(server-rs): skip CARGO_TARGET_TMPDIR inside Git checkouts in serve tests (@pascalandr)
- **PR #1979** (2026-12-05): chore(rune): sync NeuralNomadsAI/rune fork to upstream dev 79efb8e86 (@pascalandr)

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

## X. extensions): an unreadable panel script no longer blocks the others

**RULE**:
When implementing operations in `packages/server-rs/src/extensions/scripts.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `75a469cc`: extensions): an unreadable panel script no longer blocks the others. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/server-rs/src/extensions/scripts.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// The stored records as written, including those this version cannot run.
fn stored(app: &App) -> Result<Vec<Value>, Failure> {
    let data = storage::read_bounded(&app.data.join(STORE), json!({"version":1,"records":[]}), STORE_LIMIT)
        .map_err(|_| UNAVAILABLE)?;
    match (data["version"].as_u64(), data["records"].as_array()) {
        (Some(1), Some(records)) if records.len() <= 32 => Ok(records.clone()),
        _ => Err(UNAVAILABLE),
    }
}

/// A stored record this version runs. An older (Luau) or a newer package is not one: it stays
/// hidden and kept, so that it never takes the other packages down with it.
fn known(raw: &Value) -> Option<Record> {
    let row: Record = serde_json::from_value(raw.clone()).ok()?;
    let files = has_entry(&row.files) && row.files.keys().all(|name| MODULE.is_match(name));
    (valid_manifest(&row.manifest) && digest(&row.digest) && files).then_some(row)
    let rows: Vec<Record> = stored(app)?.iter().filter_map(known).collect();
    let unique = rows.iter().all(|row| ids.insert(row.manifest.id.as_str()));
    drop(ids);
    if unique { Ok(rows) } else { Err(UNAVAILABLE) }
}

/// Writes `records` beside the stored ones this version c
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
static LEGACY_LUAU_MODULE: LazyLock<Regex> = LazyLock::new(|| Regex::new(r"^[a-z][a-z0-9_-]{0,39}\.luau$").unwrap());
fn is_legacy_luau(files: &BTreeMap<String, String>) -> bool {
    files.contains_key("init.luau") && files.keys().all(|name| LEGACY_LUAU_MODULE.is_match(name))
    #[derive(Deserialize)]
    #[serde(deny_unknown_fields)]
    struct Store {
        version: u8,
        records: Vec<Record>,
    }
    let data = storage::read_bounded(&app.data.join(STORE), json!({"version":1,"records":[]}), STORE_LIMIT)
        .map_err(|_| UNAVAILABLE)?;
    let parsed: Store = serde_json::from_value(data).map_err(|_| UNAVAILABLE)?;
    let sound = parsed.version == 1
        && parsed.records.len() <= 32
        && parsed.records.iter().all(|row| {
            let valid_files = (has_entry(&row.files) && row.files.keys().all(|name| MODULE.is_match(name)))
                || is_legacy_luau(&row.files);
            valid_manifest(&row.manifest) && digest(&row.digest) && valid_files && ids.insert(row.manifest.id.as_str())
        });
    if sound {
        Ok(parsed.records.into_iter().filter(|row| !is_legacy_luau(&row.files)).collect())
    } else {
        Err(UNAVAILABLE)
    let val
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `75a469cc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
