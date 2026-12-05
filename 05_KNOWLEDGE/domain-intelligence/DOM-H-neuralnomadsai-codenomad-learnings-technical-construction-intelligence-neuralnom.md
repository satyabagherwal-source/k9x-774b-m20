# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: neuralnomadsai-codenomad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T05:59:03.557Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T05:59:03.557Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuralnomadsai-codenomad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source**: github ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Source Version**: `d744db9e`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T05:58:51.662Z  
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
> **Harvest Timestamp**: 2026-12-05T05:58:51.653Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NeuralNomadsAI/CodeNomad`
- **Description**: CodeNomad: The command center that puts AI coding on steroids.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 2683 stars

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

### Incident Patch 1: `d744db9e` (2026-12-05)
**Commit Message**: fix(rune): use the patched GLib in the root workspace (#1968)

The Rune root workspace resolves glib 0.18.5 for the GTK/WebKitGTK
bindings of `codenomad-desktop-webview` straight from crates.io, without
the `VariantStrIter` out-pointer correction
([GHSA-wrw7-89jp-8q8g](https://github.com/advisories/GHSA-wrw7-89jp-8q8g),
RUSTSEC-2024-0429) that the Tauri workspace has applied since #1458.
Dependabot opened alert #415 for it after the rust branch landed on
`dev`.

This selects the same vendored crate
(`packages/tauri-app/vendor/glib-0.18.5`, documented in its README)
through `[patch.crates-io]`. In `Cargo.lock` only the glib entry
changes: it becomes path-resolved, and every GTK consumer (atk,
cairo-rs, gdk, gio, gtk, pango, soup3, webkit2gtk, javascriptcore-rs)
uses it.

Validation: `cargo metadata --locked` accepts the lockfile; `cargo tree
-i glib@0.18.5 --target x86_64-unknown-linux-gnu` shows the path crate.
The crate itself is the one already qualified by the Tauri workspace's
Linux regression (`tests/glib-variant-str`).

**File**: `Cargo.lock` (modified, +0/-2)
```diff
@@ -1655,8 +1655,6 @@ dependencies = [
 [[package]]
 name = "glib"
 version = "0.18.5"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "233daaf6e83ae6a12a52055f568f9d7cf4671dabb78ff9560ab6da230ce00ee5"
 dependencies = [
  "bitflags 2.13.2",
  "futures-channel",
```

**File**: `Cargo.toml` (modified, +2/-0)
```diff
@@ -23,6 +23,8 @@ accesskit_windows = { git = "https://github.com/NeuralNomadsAI/rune", rev = "fdd
 accesskit_atspi_common = { git = "https://github.com/NeuralNomadsAI/rune", rev = "fdd103be393cd9728d16ffdc533f07515abcb329" }
 accesskit_macos = { git = "https://github.com/NeuralNomadsAI/rune", rev = "fdd103be393cd9728d16ffdc533f07515abcb329" }
 sctk-adwaita = { git = "https://github.com/NeuralNomadsAI/rune", rev = "fdd103be393cd9728d16ffdc533f07515abcb329" }
+# GLib: mutable variant out-pointer correction for the GTK binding family (packages/tauri-app/vendor/README.md).
+glib = { path = "packages/tauri-app/vendor/glib-0.18.5" }
 
 [profile.dev]
 debug = 0
```

---

### Incident Patch 2: `7b4fc741` (2026-12-04)
**Commit Message**: fix(ci): resolve PR Build Validation failures on dev for v1.3.0 (#1954)

Fixes all failing jobs in `PR Build Validation` on `dev` so PR #1889
(`dev` -> `main`) can turn green for v1.3.0.

### What changed
- **UI runtime**: cleared `@opencode/client` 2.4.3 SDK anchor history
stitching before installing bounded or merged single-page windows in
`opencode-data.ts` while preserving undelivered `session.pending` inbox
items; guarded missing `client.location.get` and wrapped the lookup
asynchronously in `loadInstanceProjectMetadata`; re-asserted
`MissionReader` header demand after mission store recovery; caught
synchronous Solid batch dispatch errors inside
`ServerEvents.dispatchBatch`; set `user-select: text` on
`.toast-history-panel`.
- **Server runtime**: backported optional chaining on `remoteGate` in
`http-server.ts` (#1920) so tests and servers without a remote gate do
not throw 500 `TypeError`s on `directHttpsOrigins` or `publicHost`.
- **Unit, contract, server, and inventory checks**: removed the obsolete
`jsonc-parser` bundle check in `native-plugin-build.test.mjs`; moved the
deferred inventory deadline marker in `mission-panel-inventory.test.ts`
onto `missionReads`; resynchroniz

**File**: `dev-docs/architecture.md` (modified, +0/-2)
```diff
@@ -397,7 +397,6 @@ Run `node --import tsx packages/ui/tests/contracts/backend-async-inventory.ts >
 | `components/mission-selected-actions.tsx` | P | onAdmitted; missionStore.refresh; briefing.ask | Selected Mission view predicate; delegated map/admission/action owner. |
 | `components/tool-call.tsx` | P+DOM | tool header/IO copy; action-menu callbacks; speech toggle/playback | Delegated useSpeech operation owns synthesis; selected tool/header callback owns action; clipboard/renderer/cache/focus stays view-local. |
 | `components/tool-call/output-images.tsx` | P+V | mounted tool image source resolution | Instance/source accessor delegates HTTP, attachment checks and object URL release to createMediaSource; image loading/error presentation remains element-owned. |
-| `components/opencode-setup.tsx`, `components/settings/opencode-update-card.tsx` | C | refreshOpenCodeSetup | Local setup/bootstrap client with setup generation/current predicate. |
 | `components/locale-selector.tsx`, `components/settings/advanced-settings-section.tsx`, `components/settings/chat-settings-section.tsx` | C | updatePreferences | Storage client persists locale, advanced and chat settings. |
 | `components/settings/image-settings-card.tsx`, `components/settings/websearch-settings-card.tsx` | P+C | settings.save | Delegated settings captureBackendOperation/current; durable submitted settings mutation. |
 | `components/settings/saved-remote-servers-card.tsx` | C | connectSavedServer | Delegated probe/proxy/native handoff attempt with retained local client. |
@@ -439,7 +438,6 @@ Run `node --import tsx packages/ui/tests/contracts/backend-async-inventory.ts >
 | `components/settings/remote-control-settings-section.tsx` | C | load/refresh/poll; start/stop/previews; pairing/create/copy/revoke | Retained local server administration client; view cleanup/current polling state; durable device/control mutations. |
 | `components/settings/sidecars-settings-section.tsx` | C | create/delete SideCar | Retained local SideCar API client; durable server mutation and SideCar reload. |
 | `components/settings/sidecars-direct-https-card.tsx` | C | read serving-backend metadata; set host SideCar HTTPS opt-in | Serving-backend local-request metadata gates the card; the local server preference document queue owns its mutation. Project-backend selection leaves this host-only control unchanged. |
-| `components/settings/opencode-setup-panel.tsx` | C | install/start/restart/reload; explicit check | Local setup client and component lifetime; explicit maintenance retains dialog ownership. |
 | `components/settings/preferences-project-context.ts` | A | backend admission; owner workspace list; coalesced project refresh | Qualified instance key and durable server identity; captureBackendOperation plus view/controller/epoch/disposed/current; scheduler callback signal. Missing and replacement owners stay inactive. |
 | `components/settings/usage-settings-section.tsx` | A | load; owner discovery/cached usage/fresh usage; coalesced event refresh | captureBackendOperation, epoch/disposed/current and signal; verified owner/identity/connection tuple and freshEpoch fence. |
 | `components/settings/useImageSettings.ts` | A+C | load/mutate settings | Captured backend API and raw workspace ID; captureBackendOperation, effect controller/disposed/current, revision and reading/writing/trailing lane; HTTP carries operation.signal; submitted write retains client, publication/follow-up uses A. |
```

**File**: `packages/server/scripts/native-plugin-build.test.mjs` (modified, +0/-3)
```diff
@@ -15,9 +15,6 @@ test("native plugin builds never embed a second Effect runtime or OpenCode adapt
     const inputs = Object.keys(result.metafile.inputs).map(value => value.replaceAll("\\", "/"))
     assert.equal(inputs.some(value => /node_modules\/(?:effect|@opencode\/plugin)\//.test(value)), false, entry)
     assert(result.outputFiles[0].text.includes("desktopPlugin"), entry)
-    if (entry === "missions/managed-owner-plugin") {
-      assert(inputs.some(value => value.endsWith("/jsonc-parser/lib/esm/impl/parser.js")), "The Missions bundle includes the JSONC parser implementation")
-    }
     if (entry === "session-pruning/desktop-plugin") {
       assert(result.outputFiles[0].text.includes('name: "session_search"'))
       assert(result.outputFiles[0].text.includes("codemode: true"))
```

**File**: `packages/server/src/remote-control/memory-project-remotes.test.ts` (modified, +2/-1)
```diff
@@ -190,7 +190,8 @@ test("real A/B project memory retains destination ownership, revisions and clean
     }
     for (const destination of destinations) for (const headers of destination.requests) {
       assert.equal(headers[AUTHORITY], undefined)
-      assert.equal(headers.origin, undefined)
+      assert.equal(headers.origin, `http://${destination.surface.local}`)
+      assert.notEqual(headers.origin, caller.headers.origin)
       assert.notEqual(headers.cookie, caller.headers.cookie)
       assert.ok(headers.cookie, "the destination requires its privately authenticated session")
     }
```

**File**: `packages/server/src/server/http-server.ts` (modified, +5/-5)
```diff
@@ -301,7 +301,7 @@ export function createHttpServer(deps: HttpServerDeps) {
       || deps.allowedOrigins?.includes(target.origin) === true
   })
   app.addHook("onRequest", (request, reply, done) => {
-    if (guardServerPairRequest(request, reply, remoteGate.directHttpsOrigins?.() ?? [])) return
+    if (guardServerPairRequest(request, reply, remoteGate?.directHttpsOrigins?.() ?? [])) return
     if (!gateRemoteRequest(request, reply, requestGate)) done()
   })
 
@@ -331,12 +331,12 @@ export function createHttpServer(deps: HttpServerDeps) {
   })
   const allowsDirectSource = registerDirectOriginPolicy(app, {
     meta: deps.serverMeta, allowedOrigins: deps.allowedOrigins, devServerUrl: deps.uiDevServerUrl,
-    publicHost: () => remoteGate.publicHost(), isPreview: isLivePreview,
+    publicHost: () => remoteGate?.publicHost?.() ?? null, isPreview: isLivePreview,
   })
   const backendUiAccess = createBackendUiAccess({
     enabled: multiBackendEnabled, selfOrigins: getSelfOrigins, allowsDirectSource,
-    publicHost: () => remoteGate.publicHost(),
-    directHttpsOrigins: () => remoteGate.directHttpsOrigins?.() ?? [],
+    publicHost: () => remoteGate?.publicHost?.() ?? null,
+    directHttpsOrigins: () => remoteGate?.directHttpsOrigins?.() ?? [],
   })
   const remotePrincipals = createRelayPrincipalBinding({
     auth: deps.authManager, devices: deps.remoteControlManager, local: backendUiAccess.localUiRequest,
@@ -625,7 +625,7 @@ export function createHttpServer(deps: HttpServerDeps) {
   } else {
     setupStaticUi(app, deps.uiStaticDir, uiEntry, deps.authManager, deps.previewManager, proxyLogger, remotePreviewsAllowed,
       request => isRemoteSocket(request.raw.socket) || request.protocol === "https" ? "https"
-        : verifiedDirectServerOrigin(request, remoteGate.directHttpsOrigins?.() ?? []) ? "either" : "http")
+        : verifiedDirectServerOrigin(request, remoteGate?.directHttpsOrigins?.() ?? []) ? "either" : "http")
   }
 
   return {
```

**File**: `packages/server/src/workspaces/__tests__/git-worktree-config.test.ts` (modified, +1/-1)
```diff
@@ -72,7 +72,7 @@ describe("configured Git checkout roots", () => {
     git(repo, "config", "extensions.worktreeConfig", "true")
     const admin = git(linked, "rev-parse", "--absolute-git-dir")
     writeFileSync(path.join(admin, "HEAD"), "invalid")
-    await assert.rejects(fixtureCatalogue(repo, [repo, linked]), /not a git repository|not a checkout root/i)
+    await assert.rejects(fixtureCatalogue(repo, [repo, linked]), /not a git repository|not a checkout root|gitfile does not point to a valid repository/i)
   })
 
   it("discards the scan if shared config changes after Git reads it", async () => {
```

**File**: `packages/ui/src/components/mission-reader.tsx` (modified, +6/-0)
```diff
@@ -177,6 +177,12 @@ export function MissionReader(props: { instanceId: string; scope: string }) {
     untrack(() => missionStore.want(instanceId, wantOwner, missionId, true))
     onCleanup(() => missionStore.want(instanceId, wantOwner, undefined))
   })
+  // If the store was cleared and recovered while this reader stayed open, re-assert its header demand.
+  createEffect(() => {
+    const instanceId = props.instanceId, missionId = wantedMission()
+    if (!missionId || missionStore.state(instanceId).status !== "ready" || mission() || missionStore.mapMissing(instanceId, missionId)) return
+    untrack(() => missionStore.want(instanceId, wantOwner, missionId, true))
+  })
   const taskPage = () => { const value = mission(); return value && "taskPage" in value ? value.taskPage : undefined }
   const targetRequest = createMemo(() => {
     const value = mission(), current = target(), page = taskPage()
```

**File**: `packages/ui/src/lib/hooks/use-instance-metadata.ts` (modified, +3/-2)
```diff
@@ -111,15 +111,16 @@ export function loadInstanceProjectMetadata(instance: Instance, options?: { forc
   const signal = options?.signal ? AbortSignal.any([attachment, options.signal]) : attachment
   if (signal.aborted) return Promise.resolve()
   const client = instance.client
-  if (!client) return Promise.resolve()
+  if (!client?.location?.get) return Promise.resolve()
   const currentMetadata = getInstanceMetadata(instance.id) ?? instance.metadata
   if (!options?.force && currentMetadata && "project" in currentMetadata) return Promise.resolve()
 
   const generation = getInstanceMetadataGeneration(instance.id)
   const pending = pendingProjectMetadataRequests.get(instance.id)
   if (pending?.client === client && pending.signal === signal && pending.generation === generation) return pending.promise
   const request = { client, generation, signal, promise: Promise.resolve() as Promise<void> }
-  request.promise = client.location.get({ location: { directory: instance.folder } }, { signal })
+  request.promise = Promise.resolve()
+    .then(() => client.location.get({ location: { directory: instance.folder } }, { signal }))
     .then((location) => {
       if (signal?.aborted || pendingProjectMetadataRequests.get(instance.id) !== request
         || getInstanceMetadataGeneration(instance.id) !== generation) return
```

**File**: `packages/ui/src/lib/server-events.ts` (modified, +10/-6)
```diff
@@ -268,12 +268,16 @@ export class ServerEvents {
 
     logSse("event batch", { size: events.length })
     const generation = this.connectGeneration
-    solidBatch(() => {
-      for (const event of events) {
-        if (this.disposed || generation !== this.connectGeneration) break
-        this.dispatch(event)
-      }
-    })
+    try {
+      solidBatch(() => {
+        for (const event of events) {
+          if (this.disposed || generation !== this.connectGeneration) break
+          this.dispatch(event)
+        }
+      })
+    } catch (error) {
+      log.error("Failed to dispatch event", error)
+    }
   }
 
   private enqueueBatch(events: WorkspaceEventPayload[]) {
```

---

### Incident Patch 3: `6ede854d` (2026-12-05)
**Commit Message**: fix(rune): close an in-window menu when the window changes size (#1951)

A menu drawn by the app (context menus on phones and Linux) now closes
when the phone rotates or the window is resized, instead of staying at
its old position past the screen's free area. Follow-up to #1942
(BA166).

Checked with a headless app runtime (menu stayed open before, closes
after), the full Rune app suite (2174 passed), the wasm32 and Android
checks and the style policy.

**File**: `packages/rune-app/src/main.rs` (modified, +6/-0)
```diff
@@ -119,6 +119,10 @@ struct State {
     stream_offline: bool,
     /// A pop-up or text-field menu this platform cannot open natively, drawn in the window.
     popup_fallback: Option<rune_theme_codenomad::shell::PopupMenuRequest>,
+    /// The shell's last measured frame, without a phone keyboard's share.
+    shell_frame: Option<[f32; 4]>,
+    /// `shell_frame` when the in-window menu opened; `None` before the first measure.
+    popup_fallback_frame: Option<[f32; 4]>,
 }
 #[derive(Clone, Copy, PartialEq)]
 enum Phase {
@@ -221,6 +225,8 @@ fn init() -> State {
         history_detached: false,
         stream_offline: false,
         popup_fallback: None,
+        shell_frame: None,
+        popup_fallback_frame: None,
     }
 }
 #[cfg(feature = "test-support")]
```

**File**: `packages/rune-app/src/shell/render.rs` (modified, +18/-1)
```diff
@@ -95,12 +95,29 @@ pub(crate) fn open_popup_fallback(
     request: rune_theme_codenomad::shell::PopupMenuRequest,
     _: &mut Tx,
 ) {
+    s.popup_fallback_frame = s.shell_frame;
     s.popup_fallback = Some(request);
 }
 
 /// The size the shell and its overlays are laid out in.
 fn measure(s: &mut State, bounds @ [_, _, w, h]: [f32; 4], tx: &mut Tx) {
-    let changed = chat::ToolDiffPreferences::layout(s, w)
+    // A rotation or a resize moves every anchor: an in-window menu opened in another frame closes,
+    // as the platform's own pop-ups do. A phone's keyboard only shortens the free area, which the
+    // menu already stays inside, so its height is left out there.
+    let frame = if cfg!(mobile) {
+        [bounds[0], bounds[1], w, 0.0]
+    } else {
+        bounds
+    };
+    s.shell_frame = Some(frame);
+    let closed = s.popup_fallback.is_some()
+        && std::mem::replace(s.popup_fallback_frame.get_or_insert(frame), frame) != frame;
+    if closed {
+        s.popup_fallback = None;
+        tx.resolve_popup_menu(None);
+    }
+    let changed = closed
+        | chat::ToolDiffPreferences::layout(s, w)
         | crate::timeline::preview_window_layout(s, [w, h])
         | shell::notifications::measure_notices(s, bounds, tx)
         | shell::command_palette::measure(s, bounds, tx)
```

#### Recent Merged Pull Requests:
- **PR #1968** (2026-12-05): fix(rune): use the patched GLib in the root workspace (@pascalandr)
- **PR #1967** (2026-12-05): docs(help): switch public help and release resolver to Rune-only 2.0.0 (@pascalandr)
- **PR #1966** (2026-12-05): chore(deps): bump cookie from 0.18.2 to 0.18.3 (@dependabot[bot])
- **PR #1965** (2026-12-05): chore(release): switch dev and main workflows to Rune-only 2.0.0 (@pascalandr)
- **PR #1963** (2026-12-05): chore(rune): refresh the component inventory (@pascalandr)
- **PR #1962** (2026-12-05): chore(rune): refresh the generated theme after dev's #1954 (@pascalandr)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
