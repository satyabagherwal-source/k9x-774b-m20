# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: neuralnomadsai-codenomad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T20:34:07.275Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T20:34:07.275Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuralnomadsai-codenomad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source**: github ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Source Version**: `6ef5e1fb`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T20:33:56.702Z  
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
> **Harvest Timestamp**: 2026-12-12T20:33:56.484Z  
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

    pub fn icon(mut self, glyph: &'static Icon, size: f32, color: Color) -> Self {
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

### Core Architecture Module: `packages/opencode-plugins/src/opencode/desktop-plugin-lifecycle.ts`
```
import { readFile } from "node:fs/promises"
import { installDesktopPluginPresence, type DesktopPluginFeature, type DesktopPluginPaths } from "./desktop-plugin-installation"
import type { ServiceConnection } from "../workspaces/opencode-service"
import { isReadinessDirectory, READINESS_WAIT_MS } from "./desktop-plugin-readiness"
import { awaitNativePlugin } from "./plugin-activation"

export interface DesktopPluginReadinessTarget {
  connection: ServiceConnection
  location: { readonly directory: string }
  signal: AbortSignal
  deadlineAt?: number
  /** Caller has already authorized this exact Location. Recheck captured
   * workspace/placement identity and authority before every new admission. */
  assertCurrent(): void
}

function abortable<T>(pending: Promise<T>, signal: AbortSignal): Promise<T> {
  return new Promise((resolve, reject) => {
    const abort = () => reject(signal.reason)
    signal.addEventListener("abort", abort, { once: true })
    pending.then(resolve, reject).finally(() => signal.removeEventListener("abort", abort))
    if (signal.aborted) { signal.removeEventListener("abort", abort); abort() }
  })
}

const readPayload = (feature: DesktopPluginFeature, file: string) => {
  const dir = file === "plugin.mjs" && (feature === "codenomad" || feature === "missions") ? "codenomad" : feature
  return readFile(new URL(`../plugins/${dir}/${file}`, import.meta.url))
    .catch((error: NodeJS.ErrnoException) => {
      if (error.code !== "ENOENT") throw error
      return readFile(new URL(`../../dist/plugins/${dir}/${file}`, import.meta.url))
    })
}

type PreparedPlugin = { commit(): void; release(): Promise<void> }
type Presence = Awaited<ReturnType<typeof installDesktopPluginPresence>>
type Installation = {
  claims: Map<symbol, () => void>
  committed: boolean
  pending: Promise<Presence>
  closing?: Promise<void>
}

// One backend lease per namespace. Temporary claims keep overlapping connection
// attempts independent; only successful preparation retains the backend lease.
export class DesktopPluginLifecycle {
  private readonly installations = new Map<string, Installation>()
  private latest?: Installation
  private readonly connections = new WeakMap<ServiceConnection, Installation>()
  private stopped = false
  private leaseContent = ""

  constructor(
    private readonly feature: DesktopPluginFeature,
    private readonly readBundle = () => readPayload(feature, "plugin.mjs"),
  ) {}

  async start(paths: DesktopPluginPaths): Promise<void> {
    const prepared = await this.prepare(paths, () => {})
    try { prepared.commit() }
    finally { await prepared.release() }
  }

  async prepare(paths: DesktopPluginPaths, assertCurrent: () => void, connection?: ServiceConnection): Promise<PreparedPlugin> {
    const check = () => {
      if (this.stopped) throw new Error("Desktop plugin lifecycle has stopped")
      assertCurrent()
    }
    check()
    const key = paths.config
    const claim = Symbol()
    let entry = this.installations.get(key)
    if (!entry) {
      const claims = new Map<symbol, () => void>()
      const current = (): void => {
        if (this.stopped) throw new Error("Desktop plugin lifecycle has stopped")
        for (const validate of claims.values()) {
          try { validate(); return } catch { /* Another attempt may still own this installation. */ }
        }
        throw new Error("Desktop plugin preparation is no longer current")
      }
      entry = {
        claims, committed: false,
        pending: Promise.resolve().then(async () => {
          current()
          const bundle = await this.readBundle()
          current()
          return installDesktopPluginPresence(this.feature, bundle, paths, current, () => this.leaseContent)
        }),
      }
      this.installations.set(key, entry)
      const installation = entry
      void entry.pending.catch(() => {
        if (this.installations.get(key) === installation) this.installations.delete(key)
      })
    }
    const installation = entry
    installation.claims.set(claim, check)
    const release = async () => {
      installation.claims.delete(claim)
      if (installation.committed || installation.claims.size) return
      if (this.installations.get(key) === installation) this.installations.delete(key)
      await this.close(installation)
    }
    try {
      await installation.pending
      check()
      return {
        commit: () => {
          check(); installation.committed = true; this.latest = installation
          if (connection) this.connections.set(connection, installation)
        },
        release,
      }
    } catch (error) {
      await release()
      throw error
    }
  }

  /**
   * No argument: bounded startup marker wait. Targeted: fresh observed pruning
   * registration for an already-authorized Location, failing closed on timeout.
   */
  async ready(target?: DesktopPluginReadinessTarget): Promise<void> {
    if (!target) {
      await this.latest?.pending.then(presence => presence.ready, () => undefined)
      return
    }
    const { connection, assertCurrent } = target
    const location = { directory: target.location.directory }
    if (Object.keys(target.location).join(",") !== "directory" || !isReadinessDirectory(location.directory)) throw new Error("Invalid readiness Location")
    const controller = new AbortController()
    const signal = AbortSignal.any([target.signal, controller.signal])
    const deadlineAt = Math.min(Date.now() + READINESS_WAIT_MS, target.deadlineAt ?? Infinity)
    const check = () => {
      signal.throwIfAborted()
      if (Date.now() >= deadlineAt) throw new Error("Pruning Location readiness timed out or unsupported")
      if (this.stopped) throw new Error("Desktop plugin lifecycle has stopped")
      connection.assertCurrent()
      assertCurrent()
    }
    check()
    const timer = setTimeout(() => controller.abort(new Error("Pruning Location readiness timed out or unsupported")),
      Math.max(0, deadlineAt - Date.now()))
    try {
      const installation = this.connections.get(connection)
      if (!installation || installation.closing || (this.feature !== "codenomad" && this.feature !== "session-pruning")) {
        throw new Error("Pruning presence unavailable for captured connection")
      }
      const presence = await abortable(installation.pending, signal)
      check()
      const pluginId = this.feature === "codenomad" ? "codenomad" : "codenomad-session-pruning"
      await awaitNativePlugin(connection.client, pluginId, location, signal, check)
      check()
      await presence.prepare(location.directory, signal, check, deadlineAt)
      check()
    } finally { controller.abort(); clearTimeout(timer) }
  }

  /**
   * Backend state carried by every lease this lifecycle retains, one per
   * namespace. Pending and later installations are created with it; settles once
   * each existing lease has attempted its rewrite (a failure retries at its next heartbeat).
   */
  async setLeaseContent(content: string): Promise<void> {
    this.leaseContent = content
    await Promise.all([...this.installations.values()].map(installation =>
      installation.pending.then(presence => presence.sync(), () => {})))
  }

  private close(installation: Installation): Promise<void> {
    return installation.closing ??= installation.pending.then(dispose => dispose(), () => {})
  }

  async stop(): Promise<void> {
    this.stopped = true
    const pending = [...this.installations.values()].map(installation => this.close(installation))
    this.installations.clear()
    await Promise.all(pending)
  }
}

// Commit feature claims together. A failed/stale attempt relinquishes only
// its new claims, never another attempt's committed lease or another backend's.
export async function prepareDesktopPluginPresence(
  paths: DesktopPluginPaths,
  assertCurrent: () => void,
  lifecycles: { pruning: DesktopPluginLifecycle; automation?: DesktopPluginLifecycle; missions?: DesktopPluginLifecycle; memory?: DesktopPluginLifecycle },
  connection?: ServiceConnection,
): Promise<void> {
  const prepared: PreparedPlugin[] = []
  try {
    assertCurrent()
    prepared.push(await lifecycles.pruning.prepare(paths, assertCurrent, connection))
    assertCurrent()
    if (lifecycles.automation) prepared.push(await lifecycles.automation.prepare(paths, assertCurrent))
    assertCurrent()
    if (lifecycles.missions) prepared.push(await lifecycles.missions.prepare(paths, assertCurrent))
    assertCurrent()
    if (lifecycles.memory) prepared.push(await lifecycles.memory.prepare(paths, assertCurrent))
    assertCurrent()
    for (const entry of prepared) entry.commit()
  } finally {
    await Promise.all(prepared.map(entry => entry.release()))
  }
}

```

### Core Architecture Module: `packages/opencode-plugins/src/workspaces/service-state.ts`
```
import { isIP } from "node:net"

export function assertLoopbackServiceUrl(value: string): URL {
  const url = new URL(value)
  if (url.protocol !== "http:" && url.protocol !== "https:") {
    throw new Error(`Unsupported OpenCode service protocol: ${url.protocol}`)
  }
  if (url.hostname === "0.0.0.0") url.hostname = "127.0.0.1"
  const hostname = url.hostname.replace(/^\[|\]$/g, "").toLowerCase()
  const ipVersion = isIP(hostname)
  const loopback = hostname === "localhost"
    || (ipVersion === 4 && hostname.startsWith("127."))
    || (ipVersion === 6 && (hostname === "::1" || hostname.startsWith("::ffff:127.")))
  if (!loopback) throw new Error(`OpenCode service endpoint must be loopback: ${url.hostname}`)
  return url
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
use crate::{agent_api::Action, backend::Backend};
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
                PendingJob::PermissionDetail(target_session, id, generation) => {
                    let (b, o, w) = (b.clone(), o.clone(), w.clone());
                    crate::platform::spawn(async move {
                        let detail = b
                            .permission_detail_for(target_session.as_deref(), &id)
                            .await
                            .ok();
                        let _ = o
                            .send(Result::PermissionDetail(id, generation, detail))
                            .await;
                        w();
                    });
                }
                PendingJob::Read(generation) => {
                    if o.send(Result::Permissions(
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
                    let target_snapshot = b.permissions_snapshot_for(&target_session).await;
                    if o.send(Result::ExternalSessionPermissions(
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
                    let target_snapshot = b.permissions_snapshot_for(&target_session).await;
                    Some((id, target_session, target_snapshot))
                }
                None => None,
            };
            if o.send(Result::ActPermission(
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
    crate::platform::spawn(async move {
        while let Ok(job) = frx.recv().await {
            match job {
                PendingJob::PermissionDetail(..) | PendingJob::ReadSession(..) => continue,
                PendingJob::Read(generation) => {
                    if o.send(Result::GlobalForms(
                        b.global_forms_only_snapshot().await,
                        generation,
                    ))
                    .await
                    .is_err()
                    {
                        break;
                    }
                    w();
                }
                PendingJob::ReconcileFormOwner(owner, generation) => {
                    if o.send(Result::FormOwnerReconcile(
                        b.reconcile_form_owner(&owner).await,
                        generation,
                    ))
                    .await
                    .is_err()
                    {
                        break;
                    }
                    w();
                }
                PendingJob::Act(action, generation) => {
                    let outcome = b.agent_form_action(&action).await;
                    let ok = matches!(outcome, crate::agent_api::FormReplyOutcome::Ok);
                    if o.send(Result::ActFormOutcome(outcome, generation))
                        .await
                        .is_err()
                    {
                        break;
   
```

### Core Architecture Module: `packages/rune-app/src/chat/queue.rs`
```
//! Queued follow-up prompt state, header controls and scoped inbox mutations.
use super::{document, message_actions, transcript::format_message_timestamp};
use crate::{
    Phase, State,
    backend::Backend,
    content::Part,
    platform, screen,
    strings::{locale, t},
    transport::Command,
};
use codenomad_client::{
    Receiver, Sender, bounded,
    inbox::{FenceState, InboxDelta, InboxFence, InboxUnavailable, QueuedPrompt},
    prompt::Delivery,
};
use rune::{El, Tx, col};
use rune_theme_codenomad::{
    Space, attachment, form_controls,
    layout::{self, Layout},
    markdown::{self, ProseAccent},
    transcript,
};

#[cfg(all(test, not(target_arch = "wasm32")))]
mod tests;

const COPY_FEEDBACK_SECONDS: f64 = 2.0;

#[derive(Default)]
pub(crate) struct Queue {
    backend: Option<Backend>,
    items: Vec<QueuedPrompt>,
    stale: bool,
    busy: Option<Job>,
    saved_edit: Option<String>,
    copied: Option<(String, f64)>,
    error: Option<&'static str>,
    error_item: Option<String>,
    announce_error: Option<&'static str>,
    mutation_epoch: u64,
    pending_sync: Option<u64>,
    deferred_snapshot: Option<(Vec<QueuedPrompt>, InboxFence)>,
}

struct Job {
    owner: Backend,
    cancel: Sender<()>,
    returned: Receiver<codenomad_client::history::Result<Outcome>>,
    suspended: bool,
    draft_at_start: super::message_actions::DraftSnapshot,
}

enum Intent {
    UpdateDelivery { id: String, delivery: Delivery },
    Edit { id: String, text: String },
    Remove { id: String },
}

enum Outcome {
    UpdatedDelivery { id: String, delivery: Delivery },
    Edited { id: String, text: String },
    Removed { id: String },
}

fn same_conversation(a: &Backend, b: &Backend) -> bool {
    a.workspace == b.workspace
        && a.session == b.session
        && a.client.same_connection(&b.client)
        && a.session_directory == b.session_directory
}

impl Queue {
    pub(super) fn bind(&mut self, backend: Backend) {
        if !self
            .backend
            .as_ref()
            .is_some_and(|old| same_conversation(old, &backend))
        {
            if let Some(job) = self.busy.take() {
                job.cancel.close();
            }
            *self = Self {
                backend: Some(backend),
                ..Self::default()
            };
        } else {
            self.backend = Some(backend);
            self.stale = true;
            self.mutation_epoch = 0;
            self.pending_sync = None;
            self.deferred_snapshot = None;
        }
    }

    pub(super) fn suspend(&mut self) {
        self.stale = true;
        self.deferred_snapshot = None;
        if let Some(job) = self.busy.as_mut() {
            job.suspended = true;
        }
    }

    pub(super) fn offline(&mut self) {
        self.stale = true;
        self.deferred_snapshot = None;
        if let Some(job) = self.busy.as_mut() {
            job.suspended = true;
        }
    }

    pub(super) fn clear(&mut self) {
        if let Some(job) = self.busy.take() {
            job.cancel.close();
        }
        self.items.clear();
        self.stale = false;
        self.saved_edit = None;
        self.copied = None;
        self.error = None;
        self.error_item = None;
        self.announce_error = None;
        self.mutation_epoch = 0;
        self.pending_sync = None;
        self.deferred_snapshot = None;
    }

    pub(super) fn set_items(&mut self, items: Vec<QueuedPrompt>) -> bool {
        let was_stale = std::mem::replace(&mut self.stale, false);
        let cleared_read_error = self.error == Some("promptQueue.error.message");
        if cleared_read_error {
            self.error = None;
            self.error_item = None;
        }
        if self.items == items && !was_stale && !cleared_read_error {
            return false;
        }
        self.items = items;
        true
    }

    pub(super) fn preview_delta(&self, delta: &InboxDelta) -> Option<Vec<QueuedPrompt>> {
        let mut next = self.items.clone();
        match delta {
            InboxDelta::Upsert(item) => {
                if let Some(existing) = next.iter_mut().find(|row| row.id == item.id) {
                    if existing == item {
                        return None;
                    }
                    *existing = item.clone();
                } else if next.len() < codenomad_client::inbox::MAX_ITEMS {
                    next.push(item.clone());
                } else {
                    return None;
                }
            }
            InboxDelta::Delivery { id, delivery } => {
                let existing = next.iter_mut().find(|row| row.id == *id)?;
                if existing.delivery == *delivery {
                    return None;
                }
                existing.delivery = *delivery;
            }
            InboxDelta::Removed(id) => {
                let before = next.len();
                next.retain(|row| row.id != *id);
                if next.len() == before {
                    return None;
                }
            }
        }
        Some(next)
    }

    pub(super) fn apply_preview(&mut self, items: Vec<QueuedPrompt>) {
        self.items = items;
    }

    pub(super) fn failed(&mut self) {
        self.stale = true;
        self.deferred_snapshot = None;
        self.error = Some("promptQueue.error.message");
        self.error_item = None;
        self.announce_error = Some("promptQueue.error.message");
    }

    fn advance_mutation_epoch(&mut self) -> u64 {
        self.mutation_epoch = self.mutation_epoch.saturating_add(1);
        self.pending_sync = Some(self.mutation_epoch);
        if self
            .deferred_snapshot
            .as_ref()
            .is_some_and(|(_, fence)| fence.sync_epoch() < self.mutation_epoch)
        {
            self.deferred_snapshot = None;
        }
        self.mutation_epoch
    }

    pub(crate) fn items(&self) -> &[QueuedPrompt] {
        &self.items
    }

    #[cfg(test)]
    pub(super) fn has_error(&self) -> bool {
        self.error.is_some()
    }

    pub(super) fn has_saved_edit(&self) -> bool {
        self.saved_edit.is_some()
    }

    pub(crate) fn pending(&self) -> bool {
        self.busy.is_some()
    }

    #[cfg(test)]
    pub(crate) fn is_stale(&self) -> bool {
        self.stale
    }

    #[cfg(test)]
    pub(crate) fn saved_edit(&self) -> Option<&str> {
        self.saved_edit.as_deref()
    }

    #[cfg(test)]
    pub(crate) fn fixture_set(&mut self, backend: Option<Backend>, items: Vec<QueuedPrompt>) {
        self.backend = backend;
        self.items = items;
        self.stale = false;
        self.saved_edit = None;
        self.copied = None;
        self.error = None;
        self.error_item = None;
        self.announce_error = None;
        self.mutation_epoch = 0;
        self.pending_sync = None;
        self.deferred_snapshot = None;
    }

    #[cfg(test)]
    pub(super) fn fixture_settle_remove(&mut self, id: String) {
        let backend = self.backend.clone().unwrap_or_else(|| {
            platform::block_on(Backend::connect("http://127.0.0.1:1/", "")).unwrap()
        });
        self.backend = Some(backend.clone());
        let (cancel, _) = bounded(1);
        let (tx, returned) = bounded(1);
        let _ = tx.try_send(Ok(Outcome::Removed { id }));
        self.busy = Some(Job {
            owner: backend,
            cancel,
            returned,
            suspended: false,
            draft_at_start: Default::default(),
        });
    }
}

pub(super) fn available(s: &State) -> bool {
    matches!(s.phase, Phase::Ready | Phase::Streaming)
        && !s.screen.is_launcher()
        && !s.history_detached
        && !crate::git::placement_unconfirmed(s)
        && crate::workspace::input_ready(s)
        && s.reader.as_ref().is_none_or(|reader| !reader.blocks_send())
        && !s.transcript_display.queue.stale
        && !s.transcript_display.queue.pending()
        && s.transcript_display.queue.backend.is_some()
}

pub(super) fn can_edit(s: &State) -> bool {
    !s.composer.device.busy() && !s.transcript_display.queue.has_saved_edit()
}

pub(super) fn pending_row<'a>(s: &'a State, id: &str) -> Option<&'a QueuedPrompt> {
    if s.history_detached
        || s.transcript_display
            .messages
            .visible(&s.messages)
            .iter()
            .any(|row| row.id == id)
    {
        return None;
    }
    s.transcript_display
        .queue
        .items()
        .iter()
        .find(|item| item.id == id)
}

pub(super) fn can_copy(item: &QueuedPrompt) -> bool {
    !item.text.trim().is_empty()
}

pub(super) fn is_copied(s: &State, id: &str) -> bool {
    s.transcript_display
        .queue
        .copied
        .as_ref()
        .is_some_and(|(copied_id, _)| copied_id == id)
}

#[derive(Clone, Copy)]
pub(super) enum Action {
    Copy,
    Delivery(Delivery),
    Edit,
    Remove,
}

pub(super) fn invoke(s: &mut State, id: &str, action: Action, tx: &mut Tx) {
    let Some(item) = pending_row(s, id) else {
        return;
    };
    let intent = match action {
        Action::Copy => {
            if can_copy(item) {
                let source = item.text.clone();
                s.transcript_display.children.cancel_copy();
                tx.copy(source);
                let until = tx.clock() + COPY_FEEDBACK_SECONDS;
                s.transcript_display.queue.copied = Some((id.to_owned(), until));
                tx.wake_at(until);
                s.revision += 1;
            }
            return;
        }
        Action::Delivery(delivery) if delivery != item.delivery => Intent::UpdateDelivery {
            id: id.to_owned(),
            delivery,
        },
        Action::Delivery(_) => return,
        Action::Edit => Intent::Edit {
            id: id.to_owned(),
            text: item.text.clone(),
        },
        Action::Remove => Intent::Remove { id: id.to_owned() },
    };
    start(s, intent);
}

fn start(s: &mut State, intent: Inte
```

### Core Architecture Module: `packages/rune-app/src/chat/reader/lifecycle.rs`
```
//! Suspend, resume, reconnect, latest, retry and activity transitions.

use super::{ManualProbeWait, Reader, cancel_page, pages, settle_discarded_inbox};
use crate::{
    State,
    chat::reading::{Bookmark, Reading},
};
use codenomad_client::recovery::demand::Target;
use rune::Tx;

impl Reader {
    pub(in crate::chat) fn resume_from(
        &mut self,
        previous: &Self,
        reading: &Reading,
        current_width: f32,
        history_bounds: [f32; 4],
    ) {
        let (bookmark, manual_seq) = if previous.defers_scroll() {
            self.bookmark_width = previous.bookmark_width;
            self.width_grew_while_deferred = previous.width_grew_while_deferred
                || (previous.bookmark_width > 0.0
                    && current_width.is_finite()
                    && current_width > previous.bookmark_width + 0.5);
            (previous.bookmark.clone(), previous.resume_manual_seq)
        } else {
            self.bookmark_width = current_width;
            self.width_grew_while_deferred = false;
            (
                previous.bookmark_at(reading, history_bounds),
                Some(reading.manual_scroll_seq()),
            )
        };
        if previous.resuming_oldest() {
            self.resume_at(bookmark, Target::Oldest);
        } else {
            self.resume(bookmark);
        }
        self.resume_manual_seq = manual_seq;
    }

    pub(in crate::chat) fn resume(&mut self, current: Bookmark) {
        let target = match &current {
            Bookmark::Latest => Target::Latest,
            Bookmark::Message { id, .. } => Target::Around(id.clone()),
        };
        self.resume_at(current, target);
    }

    pub(super) fn resume_at(&mut self, current: Bookmark, target: Target) {
        self.hidden = false;
        self.parked = false;
        self.resume_pending = true;
        self.resume_oldest = matches!(target, Target::Oldest);
        self.resume_latest = matches!(target, Target::JumpLatest);
        self.awaiting_anchor = matches!(target, Target::AwaitAnchor);
        self.pending_scroll = false;
        self.last_taken = None;
        self.discard_deferred_sync();
        self.sync_undo = None;
        self.awaiting_manual_probe = ManualProbeWait::Idle;
        self.resume_manual_seq = None;
        self.reconciled_manual_scroll = false;
        self.bookmark = current;
        self.drain();
        self.generation = self.request.publish(Some(target));
    }

    pub(crate) fn resuming_latest(&self) -> bool {
        self.resume_pending && self.resume_latest
    }

    pub(in crate::chat) fn resuming_oldest(&self) -> bool {
        self.resume_pending && self.resume_oldest
    }

    pub(super) fn resume_oldest(&mut self, reading: &Reading) {
        let manual_seq = reading.manual_scroll_seq();
        self.resume_at(Bookmark::Latest, Target::Oldest);
        self.resume_manual_seq = Some(manual_seq);
    }

    pub(super) fn jump_latest(&mut self, reading: &Reading) {
        let manual_seq = reading.manual_scroll_seq();
        self.resume_at(Bookmark::Latest, Target::JumpLatest);
        self.resume_manual_seq = Some(manual_seq);
    }

    pub(in crate::chat) fn start_configured_history(&mut self) {
        self.resume_at(Bookmark::Latest, Target::JumpLatest);
    }

    pub(in crate::chat) fn restart_resume(&mut self) {
        let manual_seq = self.resume_manual_seq;
        if self.resuming_oldest() {
            self.resume_at(self.bookmark.clone(), Target::Oldest);
        } else if self.resuming_latest() {
            self.resume_at(self.bookmark.clone(), Target::JumpLatest);
        } else {
            self.resume(self.bookmark.clone());
        }
        self.resume_manual_seq = manual_seq;
    }

    pub(crate) fn release_pending_anchor(&mut self) {
        if self.resume_pending && self.awaiting_anchor {
            self.restart_resume();
        }
    }

    pub(super) fn resume_watching(&mut self, current: Bookmark, reading: &Reading) {
        let manual_seq = reading.manual_scroll_seq();
        self.resume(current);
        self.resume_manual_seq = Some(manual_seq);
    }

    pub(super) fn user_scrolled_while_resuming(&self, reading: &Reading) -> bool {
        self.resume_manual_seq
            .is_some_and(|seq| reading.manual_scroll_seq() != seq)
    }

    pub(crate) fn install(&mut self, gap: bool) {
        self.cached_context_avail = None;
        self.prefetched = None;
        self.fast_tail = None;
        self.fast_tail_preview = false;
        self.provisional = None;
        self.provisional_window = None;
        self.provisional_empty = false;
        self.cached_preview = false;
        self.unhydrated_preview = false;
        self.tail_fallback = None;
        self.installed = true;
        self.pending_placement = false;
        self.cold_initial = false;
        self.gap = gap;
        self.parked = false;
        self.pending_scroll |= self.resume_pending;
        self.resume_pending = false;
        self.offline_send = false;
        self.reconnect_sync_pending = false;
    }

    pub(crate) fn stream_reconnected(&mut self) {
        self.offline_send = false;
    }

    pub(super) fn clear_scroll_restore_state(&mut self) {
        self.bookmark_width = 0.0;
        self.width_grew_while_deferred = false;
        self.resume_manual_seq = None;
        self.reconciled_manual_scroll = false;
        self.awaiting_manual_probe = ManualProbeWait::Idle;
    }

    pub(crate) fn anchor_in_place(&mut self, bookmark: Bookmark) {
        self.bookmark = bookmark;
        self.clear_scroll_restore_state();
        self.pending_scroll = true;
    }

    pub(crate) fn failed(&mut self) {
        self.parked = true;
        self.settling = false;
        self.offline_send = false;
        if self.provisional_empty {
            self.revoke_prefetch();
        }
    }

    pub(crate) fn observed_running(&mut self, running: bool, version: u64, was_streaming: bool) {
        self.settling = !running
            && !self.independent_status()
            && (was_streaming || self.settling || self.running() == Some(true));
        self.activity = Some((running, version));
    }

    pub(crate) fn running(&self) -> Option<bool> {
        self.activity.map(|(running, _)| running)
    }

    pub(crate) fn is_settling(&self) -> bool {
        self.settling
    }

    pub(crate) fn activity_after(&self, version: u64) -> bool {
        self.activity
            .is_some_and(|(_, observed)| observed > version)
    }

    pub(crate) fn sync_activity(&mut self, stale: bool, page_running: bool) {
        self.settling = stale
            && !self.independent_status()
            && self.running() == Some(false)
            && (self.settling || page_running);
    }

    fn reconnecting(
        &mut self,
        reading: &Reading,
        paging: bool,
        history_bounds: [f32; 4],
        stream_lost: bool,
    ) {
        self.activity = None;
        // A settled historical window keeps its page and does not request a live sync.
        self.reconnect_sync_pending = !self.gap || self.resume_pending;
        self.settling = false;
        self.last_taken = None;
        self.discard_deferred_sync();
        self.sync_undo = None;
        if !self.hidden && (self.resume_pending || paging) {
            if self.resume_pending {
                self.restart_resume();
            } else {
                self.resume_watching(self.bookmark_at(reading, history_bounds), reading);
            }
        }
        if stream_lost {
            self.offline_send = true;
        }
    }
}

pub(crate) fn reconnecting(s: &mut State, stream_lost: bool) {
    let history_bounds = s.tool_diff_preferences.history_bounds.get();
    let preserve_historical_page =
        s.history_detached && s.transcript_display.timeline.paging.is_some();
    if let Some(reader) = &mut s.reader {
        reader.reconnecting(
            s.transcript_display.reading_mut(),
            s.paging && !preserve_historical_page,
            history_bounds,
            stream_lost,
        );
    }

    pages::fail_pending_page(s);
    s.paging = false;
}

pub(crate) fn invalidate(s: &mut State) {
    s.transcript_display
        .reading_mut()
        .reset_to_latest(s.revision);
    if let Some(reader) = &mut s.reader {
        reader.offline_send = false;
        reader.bookmark = Bookmark::Latest;
        if !reader.hidden {
            reader.resume(Bookmark::Latest);
        }
    }
}

pub(in crate::chat) fn refresh_after_message_action(s: &mut State) {
    cancel_page(s);
    s.history_error = false;
    if let Some(reader) = &mut s.reader {
        reader.resume(Bookmark::Latest);
        s.paging = false;
    } else if let Some(command) = &s.commands {
        let _ = command.try_send(crate::transport::Command::Latest);
    }
}

pub(crate) fn refresh_for_filter_change(s: &mut State) {
    let filter = crate::settings::window_filter_header(s);
    if let Some(reader) = &mut s.reader {
        reader.set_requested_filter(filter);
        reader.clear_prefetched();
    }
    if s.screen.is_launcher()
        || s.transcript_display.messages.backend().is_none()
        || !matches!(s.phase, crate::Phase::Ready | crate::Phase::Streaming)
    {
        return;
    }
    let history_bounds = s.tool_diff_preferences.history_bounds.get();
    let Some(reader) = &mut s.reader else {
        return;
    };
    if reader.hidden {
        return;
    }
    let visible = reader.has_visible_window();
    let bookmark = if visible {
        reader.bookmark_at(s.transcript_display.reading(), history_bounds)
    } else {
        reader.bookmark.clone()
    };
    cancel_page(s);
    s.history_error = false;
    if let Some(reader) = &mut s.reader {
        if visible {
            reader.resume_watching(bookmark, s.transcript_display.reading());
        } else {
            reader.resume(bookmark);
        }
        s.paging = false;
    }
}

pub(crate) fn suspend(s: &mut State) {
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2241** (2026-12-09): **[Bug]: v1.3.0 on Windows fails to start: AssertionError [ERR_ASSERTION]: Method 'QUERY' is not an http method**
  *Symptoms*: ### App Variant  Tauri  ### CodeNomad Version  1.3.0  ### OpenCode Version  2.4.6  ### Operating System & Version  Windows 11 x64  ### Issue Summary  CodeNomad v1.3.0 on Windows fails to start ("CLI exited early: exit code: 1") because the bundled Fastify server crashes on Node's QUERY HTTP method  ### Steps to Reproduce  1. Install CodeNomad 1.3.0 using the Windows .exe installer. 2. Launch CodeNomad. 3. The app fails with CLI exited early: exit code: 1  ### Expected Behavior  CodeNomad starts normally without crashing on Node's QUERY HTTP method, and all /api/* routes initialize properly.  ### Logs & Screenshots  2026-12-09T10:06:34.372Z [INFO] [app] Starting CodeNomad CLI server options={"host":"127.0.0.1","https":true,"http":true,"httpsPort":9898,"httpPort":9899,"rootDir":"C:\\Users\\User","configPath":"~/.config/codenomad/config.json","unrestrictedRoot":true,"uiStaticDir":"C:\\Users\\User\\AppData\\Local\\CodeNomad\\resources\\server\\public","uiAutoUpdate":true,"uiNoUpdate":false,"launch":false,"authUsername":"codenomad","authCookieName":"codenomad_session_11184_1796810768802","generateToken":true,"dangerouslySkipAuth":false,"hostLocked":false,"remoteControlDisabled":false} 2026-12-09T10:06:36.139Z [ERROR] [app] CLI server crashed err=AssertionError: Method 'QUERY' is not an http method. stack="AssertionError [ERR_ASSERTION]: Method 'QUERY' is not an http method.     at Router.on (C:\Users\User\AppData\Local\CodeNomad\resources\server\node_modules\fastify\node_modules\f

- **Issue #2086** (2026-12-11): **CodeNomad fails under load while the OpenCode TUI keeps working**
  *Symptoms*: ## Summary  When several subagents run at once (builds, tests, reviews), CodeNomad fails in many places at the same time, while the OpenCode TUI on the same service keeps working. The failures stop when the load stops. CodeNomad treats a slow or failed call to OpenCode as a real answer (send not confirmed, tools removed, memory conflict) instead of waiting or retrying.  ## Evidence (Windows, `codenomad-rs` desktop server, shared OpenCode service, 2026-12-08)  Errors in `server.log` per hour (UTC), against the work running at the time:  | Hour | Errors | Load (approximate, from the coordinating conversation) | |---|---|---| | 00 | 89 | 1–2 subagents | | 01 | 321 | 2 subagents | | 02 | 596 | 2–3 subagents (cargo builds and tests) | | 03 | 2,059 | 3–4 subagents (merges, cargo tests, reviews) | | 04 | 694 | 2–3 subagents | | 05 | 117 | 1–2 subagents | | 06–11 | 1–19 | 0–1 subagent |  Most frequent errors that day:  | Count | Status | Source | Message | |---|---|---|---| | 3,188 | 502 | `opencode/mod.rs` | Workspace instance proxy failed | | 138 | 502 | `opencode/proxy/active_sessions.rs` | Workspace instance proxy failed | | 227 | 502 | `worktrees/inventory.rs`, `worktrees/linked.rs` | Native worktree operation could not be verified | | 169 | 502 | `worktrees/inventory/cache/http.rs` | proxy failed / could not be verified | | 64 | 502 | `sessions/receipts/recovery.rs` | Workspace instance proxy failed | | 52 | 502 | `opencode/proxy/mutation.rs` | `opencode_unavailable_before_send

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

### Incident Patch 1: `f9346a25` (2026-12-12)
**Commit Message**: fix(client,server): handle closed flights, full bounded channels, calendar pagination and allowlist duplicate (#2370)

Fixes four client and server reliability issues in CodeNomad:

- **Bounded channel backpressure in the agent controller**: preserve
pending refreshes on `TrySendError::Full` instead of dropping them
silently across `permissions_sync`, `poll` (session reads and
`VerifyIdle` requeue via `Attention::requeue_verify_idle`),
`forms_sync`, and `session` catalog dispatch.
- **Closed async flights**: match `TryRecvError::Closed` explicitly
instead of ignoring it with `try_recv().ok()` across
`settings/integrations/state.rs` (read flight, detail flights, attach
probe, mutation flight), `settings/opencode/logs.rs`,
`settings/stats.rs`, `missions/calendars/coordinator.rs`,
`missions/reader/body_cache.rs`, and `files/document/editor.rs`, so a
dropped or panicked worker cannot leave spinners or busy locks stuck
indefinitely.
- **Mission calendar coordinator pagination**: append and deduplicate
rows when loading subsequent pages in `CoordinatorChoice::poll` instead
of overwriting `self.rows` with only the latest page.
- **Server proxy allowlist duplicate**: remove the redundant `

**File**: `packages/rune-app/src/agent/forms_sync.rs` (modified, +24/-12)
```diff
@@ -110,13 +110,19 @@ impl Ui {
             Some((_, owner)) => PendingJob::ReconcileFormOwner(owner.clone(), generation),
             None => PendingJob::Read(generation),
         };
-        if self.handle.forms.try_send(job).is_ok() {
-            self.forms_lane.reading = true;
-            if generation == self.forms_lane.generation {
-                self.forms_lane.trailing = false;
+        match self.handle.forms.try_send(job) {
+            Ok(()) => {
+                self.forms_lane.reading = true;
+                if generation == self.forms_lane.generation {
+                    self.forms_lane.trailing = false;
+                }
+                self.forms_lane.started = started;
+                self.forms_lane.hint_during_job = false;
+            }
+            Err(error) if error.is_full() => {
+                self.forms_lane.trailing = true;
             }
-            self.forms_lane.started = started;
-            self.forms_lane.hint_during_job = false;
+            Err(_) => {}
         }
     }
     pub(super) fn reset_forms_followup(&mut self) {
@@ -136,13 +142,19 @@ impl Ui {
             return;
         }
         let started = codenomad_client::stream::pending_observation();
-        if tx.try_send(generation).is_ok() {
-            self.session_forms_reading = true;
-            if generation == self.forms_lane.generation {
-                self.session_forms_trailing = false;
+        match tx.try_send(generation) {
+            Ok(()) => {
+                self.session_forms_reading = true;
+                if generation == self.forms_lane.generation {
+                    self.session_forms_trailing = false;
+                }
+                self.session_forms_started = started;
+                self.forms_lane.hint_during_job = false;
+            }
+            Err(error) if error.is_full() => {
+                self.session_forms_trailing = true;
             }
-            self.session_forms_started = started;
-            self.forms_lane.hint_during_job = false;
+            Err(_) => {}
         }
     }
 
```

**File**: `packages/rune-app/src/agent/permissions_sync.rs` (modified, +13/-4)
```diff
@@ -9,10 +9,19 @@ impl Ui {
             Some(target_session) => PendingJob::ReadSession(target_session.clone(), generation),
             None => PendingJob::Read(generation),
         };
-        if self.handle.permissions.try_send(job).is_ok() {
-            self.permissions_lane.reading = true;
-            self.permissions_lane.started = started;
-            self.permissions_lane.hint_during_job = false;
+        match self.handle.permissions.try_send(job) {
+            Ok(()) => {
+                self.permissions_lane.reading = true;
+                if generation == self.permissions_lane.generation {
+                    self.permissions_lane.trailing = false;
+                }
+                self.permissions_lane.started = started;
+                self.permissions_lane.hint_during_job = false;
+            }
+            Err(error) if error.is_full() => {
+                self.permissions_lane.trailing = true;
+            }
+            Err(_) => {}
         }
     }
 
```

**File**: `packages/rune-app/src/agent/poll.rs` (modified, +12/-4)
```diff
@@ -17,13 +17,16 @@ impl Ui {
             self.trailing = Some(self.trailing.unwrap_or(false) || catalog);
             return;
         }
-        if self
+        match self
             .handle
             .jobs
             .try_send(Job::Read(catalog, self.model_generation))
-            .is_ok()
         {
-            self.reading = true
+            Ok(()) => self.reading = true,
+            Err(error) if error.is_full() => {
+                self.trailing = Some(self.trailing.unwrap_or(false) || catalog);
+            }
+            Err(_) => {}
         }
     }
 
@@ -395,7 +398,12 @@ impl Ui {
                 if let Some(catalog) = self.trailing.take() {
                     self.refresh_session(catalog)
                 } else if let Some((id, directory)) = self.attention.verify_idle() {
-                    let _ = self.handle.jobs.try_send(Job::VerifyIdle(id, directory));
+                    if let Err(error) = self.handle.jobs.try_send(Job::VerifyIdle(id, directory))
+                        && error.is_full()
+                        && let Job::VerifyIdle(id, _) = error.into_inner()
+                    {
+                        self.attention.requeue_verify_idle(&id);
+                    }
                 }
             }
             if !self.permissions_lane.reading
```

**File**: `packages/rune-app/src/agent/session.rs` (modified, +8/-3)
```diff
@@ -512,13 +512,18 @@ impl Ui {
     }
 
     pub(super) fn dispatch_catalog_read(&mut self, directory: String, generation: u64) {
-        if self
+        match self
             .handle
             .catalog
             .try_send(CatalogJob::Models(directory, generation))
-            .is_ok()
         {
-            self.catalog_reading = true;
+            Ok(()) => self.catalog_reading = true,
+            Err(error) if error.is_full() => {
+                if let CatalogJob::Models(directory, _) = error.into_inner() {
+                    self.catalog_trailing = Some(directory);
+                }
+            }
+            Err(_) => {}
         }
     }
     pub(crate) fn request_agents_once(&mut self, now: f64, tx: &mut rune::Tx) {
```

**File**: `packages/rune-app/src/agent/tests.rs` (modified, +113/-0)
```diff
@@ -4825,3 +4825,116 @@ fn failed_own_permission_reply_invalidates_only_acted_loaded_detail() {
         "failed own permission reply must not disturb unrelated external permission diff"
     );
 }
+
+#[test]
+fn bounded_one_full_channels_preserve_trailing_refreshes_and_verify_idle() {
+    let (jobs, jobs_rx) = super::bounded(1);
+    let (permissions, perm_rx) = super::bounded(1);
+    let (forms, forms_rx) = super::bounded(1);
+    let (catalog, catalog_rx) = super::bounded(2);
+    let (stop, _stop_rx) = super::bounded(1);
+    let (_out, results) = super::bounded(8);
+    let mut ui = super::Ui::new(super::Handle {
+        connection: None,
+        workspace_id: None,
+        session_id: "ses_active".into(),
+        jobs,
+        permissions,
+        permission_mutations: None,
+        form_mutations: None,
+        session_forms: None,
+        forms,
+        catalog,
+        stop,
+        results,
+    });
+    ui.test_mark_ready();
+    ui.reading = false;
+    ui.permissions_lane.reading = false;
+    ui.forms_lane.reading = false;
+    ui.catalog_reading = false;
+    while jobs_rx.try_recv().is_ok() {}
+    while perm_rx.try_recv().is_ok() {}
+    while forms_rx.try_recv().is_ok() {}
+    while catalog_rx.try_recv().is_ok() {}
+
+    // Full `handle.permissions` (e.g. a queued PermissionDetail) marks trailing instead of dropping.
+    ui.handle
+        .permissions
+        .try_send(super::PendingJob::PermissionDetail(
+            None,
+            "perm_1".into(),
+            0,
+        ))
+        .unwrap();
+    ui.refresh_permissions();
+    assert!(!ui.permissions_lane.reading);
+    assert!(ui.permissions_lane.trailing);
+    assert!(matches!(
+        perm_rx.try_recv(),
+        Ok(super::PendingJob::PermissionDetail(..))
+    ));
+    ui.poll();
+    assert!(ui.permissions_lane.reading);
+    assert!(!ui.permissions_lane.trailing);
+    assert!(matches!(
+        perm_rx.try_recv(),
+        Ok(super::PendingJob::Read(generation)) if generation == ui.permissions_lane.generation
+    ));
+
+    // Full `handle.jobs` (e.g. a queued VerifyIdle) marks session trailing instead of dropping.
+    ui.handle
+        .jobs
+        .try_send(super::Job::VerifyIdle("idle_1".into(), "/repo".into()))
+        .unwrap();
+    ui.refresh_session(true);
+    assert!(!ui.reading);
+    assert_eq!(ui.trailing, Some(true));
+    assert!(matches!(jobs_rx.try_recv(), Ok(super::Job::VerifyIdle(..))));
+    ui.poll();
+    assert!(ui.reading);
+    assert!(ui.trailing.is_none());
+    assert!(matches!(jobs_rx.try_recv(), Ok(super::Job::Read(true, _))));
+
+    // Full `handle.jobs` while dispatching VerifyIdle requeues instead of losing the check.
+    ui.reading = false;
+    ui.busy = false;
+    ui.trailing = None;
+    ui.attention.observe_session(true, Some("/repo"));
+    ui.attention.execution(Some("exec_2".into()));
+    ui.handle
+        .jobs
+        .try_send(super::Job::VerifyIdle("exec_1".into(), "/repo".into()))
+        .unwrap();
+    ui.poll();
+    assert!(matches!(
+        jobs_rx.try_recv(),
+        Ok(super::Job::VerifyIdle(id, _)) if id == "exec_1"
+    ));
+    ui.poll();
+    assert!(matches!(
+        jobs_rx.try_recv(),
+        Ok(super::Job::VerifyIdle(id, dir)) if id == "exec_2" && dir == "/repo"
+    ));
+
+    // Full `handle.catalog` marks catalog_trailing instead of dropping model refresh.
+    ui.handle
+        .catalog
+        .try_send(super::CatalogJob::Agents("/repo".into(), 0))
+        .unwrap();
+    ui.handle
+        .catalog
+        .try_send(super::CatalogJob::Providers("/repo".into(), 0))
+        .unwrap();
+    ui.refresh_catalog("/repo".into());
+    assert!(!ui.catalog_reading);
+    assert_eq!(ui.catalog_trailing.as_deref(), Some("/repo"));
+    while catalog_rx.try_recv().is_ok() {}
+    ui.poll();
+    assert!(ui.catalog_reading);
+    assert!(ui.catalog_trailing.is_none());
+    assert!(matches!(
+        catalog_rx.try_recv(),
+        Ok(super::CatalogJob::Models(dir, _)) if dir == "/repo"
+    ));
+}
```

**File**: `packages/rune-app/src/files/document/editor.rs` (modified, +26/-16)
```diff
@@ -5,7 +5,7 @@ use super::{
     store::{Error, Key, Pending, SavedKey, Shared, Store, Writes, lock, version},
 };
 use crate::{files::reader::Reader, platform};
-use codenomad_client::{Receiver, Wake, backend::Backend, bounded, catalog::Project};
+use codenomad_client::{Receiver, TryRecvError, Wake, backend::Backend, bounded, catalog::Project};
 use rune::TextEdit;
 
 mod position;
@@ -702,34 +702,44 @@ impl Editor {
         }
     }
     pub fn poll(&mut self, reader: &mut Reader) -> bool {
-        if let Some(Ok(result)) = self.project_read.as_ref().map(Receiver::try_recv) {
-            self.project_read = None;
-            self.project_error = result.is_err();
-            if let Ok(project) = result {
-                self.native_project = Some(project);
-                if let Some(key) = self.key.clone() {
-                    let pending_target = self.pending_target;
-                    self.close();
-                    self.pending_target = pending_target;
-                    self.attach(key.directory, key.path);
+        let mut project_changed = false;
+        match self.project_read.as_ref().map(Receiver::try_recv) {
+            Some(Ok(result)) => {
+                self.project_read = None;
+                self.project_error = result.is_err();
+                project_changed = true;
+                if let Ok(project) = result {
+                    self.native_project = Some(project);
+                    if let Some(key) = self.key.clone() {
+                        let pending_target = self.pending_target;
+                        self.close();
+                        self.pending_target = pending_target;
+                        self.attach(key.directory, key.path);
+                    }
                 }
             }
+            Some(Err(TryRecvError::Closed)) => {
+                self.project_read = None;
+                self.project_error = true;
+                project_changed = true;
+            }
+            Some(Err(TryRecvError::Empty)) | None => {}
         }
         if !self.ready(reader) {
             if !self.active {
-                return false;
+                return project_changed;
             }
             let Some(shared) = self.draft.clone() else {
-                return false;
+                return project_changed;
             };
             let draft = lock(&shared);
-            return self.sync_edit_from_draft(&draft);
+            return project_changed | self.sync_edit_from_draft(&draft);
         }
         let Some(shared) = self.draft.clone() else {
-            return false;
+            return project_changed;
         };
         let receipt = reader.receipt();
-        let mut changed = false;
+        let mut changed = project_changed;
         if receipt.0 > self.receipt {
             self.receipt = receipt.0;
             changed = true;
```

**File**: `packages/rune-app/src/files/document/editor/tests.rs` (modified, +19/-0)
```diff
@@ -779,3 +779,22 @@ fn line_target_survives_when_preview_resolves_before_project_read() {
         http.quiet().await;
     });
 }
+
+#[test]
+fn poll_clears_project_read_and_sets_error_when_channel_closes() {
+    let backend = Backend::unauthenticated("http://127.0.0.1:9/").unwrap();
+    let wake: Wake = Arc::new(|| {});
+    let mut reader = Reader::new(backend.clone(), Reads::default(), wake.clone());
+    let mut editor = Editor::new(backend, Store::default(), "test".into(), wake);
+    let (out, rx) = bounded(1);
+    editor.project_read = Some(rx);
+
+    assert!(!editor.poll(&mut reader));
+    assert!(editor.project_read.is_some());
+    assert!(!editor.project_error());
+
+    drop(out);
+    assert!(editor.poll(&mut reader));
+    assert!(editor.project_read.is_none());
+    assert!(editor.project_error());
+}
```

**File**: `packages/rune-app/src/missions/calendars/coordinator.rs` (modified, +106/-7)
```diff
@@ -1,6 +1,6 @@
 use crate::{missions::detail::CancelToken, platform, platform::reads::Reads};
 use codenomad_client::{
-    Receiver, Wake,
+    Receiver, TryRecvError, Wake,
     backend::Backend,
     bounded,
     catalog::{Project, Session, Sessions},
@@ -106,19 +106,118 @@ impl CoordinatorChoice {
     }
 
     pub fn poll(&mut self) -> bool {
-        let Some(result) = self.flight.as_ref().and_then(|(_, rx)| rx.try_recv().ok()) else {
-            return false;
+        let result = match self.flight.as_ref().map(|(_, rx)| rx.try_recv()) {
+            Some(Ok(result)) => Ok(result),
+            Some(Err(TryRecvError::Closed)) => Err(()),
+            Some(Err(TryRecvError::Empty)) | None => return false,
         };
         self.flight = None;
         match result {
-            Ok((project, mut page)) => {
-                page.rows.retain(|row| !row.id.starts_with("ses_cn_goal_"));
-                self.rows = page.rows;
+            Ok(Ok((project, page))) => {
+                if self.cursor.is_none() {
+                    self.rows.clear();
+                }
+                for row in page.rows {
+                    if !row.id.starts_with("ses_cn_goal_")
+                        && !self.rows.iter().any(|existing| existing.id == row.id)
+                    {
+                        self.rows.push(row);
+                    }
+                }
                 self.cursor = page.next.filter(|next| Some(next) != self.cursor.as_ref());
                 self.project = Some(project);
             }
-            Err(_) => self.failed = true,
+            Ok(Err(_)) | Err(()) => self.failed = true,
         }
         true
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    fn project() -> Project {
+        Project {
+            id: "ws_1".into(),
+            path: "/repo".into(),
+            temporary: false,
+        }
+    }
+
+    fn session(id: &str, title: &str) -> Session {
+        Session {
+            id: id.into(),
+            title: title.into(),
+        }
+    }
+
+    #[test]
+    fn poll_appends_and_deduplicates_paginated_rows() {
+        let mut choice = CoordinatorChoice {
+            existing: true,
+            ..CoordinatorChoice::default()
+        };
+
+        let (cancel, _signal) = CancelToken::new();
+        let (out, rx) = bounded(1);
+        choice.flight = Some((cancel, rx));
+        out.try_send(Ok((
+            project(),
+            Sessions {
+                rows: vec![
+                    session("ses_1", "First"),
+                    session("ses_cn_goal_1", "Goal"),
+                    session("ses_2", "Second"),
+                ],
+                next: Some("cursor_2".into()),
+            },
+        )))
+        .unwrap();
+        assert!(choice.poll());
+        assert!(!choice.busy());
+        assert!(choice.has_more());
+        let ids: Vec<_> = choice.rows.iter().map(|row| row.id.as_str()).collect();
+        assert_eq!(ids, ["ses_1", "ses_2"]);
+
+        let (cancel, _signal) = CancelToken::new();
+        let (out, rx) = bounded(1);
+        choice.flight = Some((cancel, rx));
+        out.try_send(Ok((
+            project(),
+            Sessions {
+                rows: vec![
+                    session("ses_2", "Second"),
+                    session("ses_cn_goal_2", "Goal 2"),
+                    session("ses_3", "Third"),
+                ],
+                next: None,
+            },
+        )))
+        .unwrap();
+        assert!(choice.poll());
+        assert!(!choice.busy());
+        assert!(!choice.has_more());
+        let ids: Vec<_> = choice.rows.iter().map(|row| row.id.as_str()).collect();
+        assert_eq!(ids, ["ses_1", "ses_2", "ses_3"]);
+    }
+
+    #[test]
+    fn poll_clears_flight_and_marks_failed_when_channel_closes() {
+        let mut choice = CoordinatorChoice {
+            existing: true,
+            ..CoordinatorChoice::default()
+        };
+        let (cancel, _signal) = CancelToken::new();
+        let (out, rx) = bounded(1);
+        choice.flight = Some((cancel, rx));
+        assert!(!choice.poll());
+        assert!(choice.busy());
+        assert!(!choice.failed);
+
+        drop(out);
+        assert!(choice.poll());
+        assert!(!choice.busy());
+        assert!(choice.failed);
+    }
+}
```

---

### Incident Patch 2: `4a790bea` (2026-12-11)
**Commit Message**: fix(recovery,rune): close tail catch-up gaps across settlement, reconnect, anchors and poll budgets (#2350)

Closes five confirmed conversation tail catch-up gaps across client
recovery and Rune event/anchor admission so completed turns,
late-flushed tools and synthetics, compaction summaries, post-reconnect
windows, post-anchor updates, and >64-event bursts reconcile
automatically without manual intervention.

### Changes
- **Settlement backoff & mid-turn repair cooldown**
(\crates/codenomad-client/src/recovery/reader.rs\, \ ransport.rs\):
Replaced the 3-step settlement cap (~400-600 ms) for
\xecution_settlement\, \owed_tools\, and \owed_synthetics\ with bounded
exponential backoff (\[100, 200, 400, 800, 1600, 2500]\ ms, ~5.6 s
total) while preserving immediate attempt-1 settlement and taking the
earliest active delay across pending mechanisms. Replaced the hard
3-repair per-turn ceiling with a 750 ms cooldown (\last_repair_at\)
reset on idle, prompt, and reconnect. Updated \ equest_latest_resync\ so
single-row resident windows still schedule reconciliation without
trimming \ irst\, and checked fence validity at entry in \ ead_fenced\
to avoid launching already-stale fenced HTTP 

**File**: `crates/codenomad-client/src/recovery.rs` (modified, +2/-0)
```diff
@@ -3,6 +3,8 @@ mod authentication;
 pub mod demand;
 mod reader;
 pub(crate) mod receipts;
+#[cfg(all(test, not(target_arch = "wasm32")))]
+mod tail_catchup_tests;
 mod transport;
 #[cfg(all(test, not(target_arch = "wasm32")))]
 mod wake_tests;
```

**File**: `crates/codenomad-client/src/recovery/reader.rs` (modified, +80/-33)
```diff
@@ -20,6 +20,18 @@ use std::{
     time::Duration,
 };
 
+pub(super) const SETTLEMENT_BACKOFF_MS: [u64; 6] = [100, 200, 400, 800, 1600, 2500];
+pub(super) const EXECUTION_SETTLEMENT_ATTEMPTS: u8 = SETTLEMENT_BACKOFF_MS.len() as u8 + 1;
+const READ_RETRY_BACKOFF_MS: [u64; 4] = [150, 300, 600, 1200];
+pub(super) const REPAIR_COOLDOWN: Duration = Duration::from_millis(750);
+
+pub(super) fn settlement_delay(attempt: u8) -> Option<Duration> {
+    attempt
+        .checked_sub(1)
+        .and_then(|idx| SETTLEMENT_BACKOFF_MS.get(usize::from(idx)))
+        .map(|&ms| Duration::from_millis(ms))
+}
+
 pub(super) enum Turn {
     Process,
     Next,
@@ -44,14 +56,14 @@ pub(super) struct Reader {
     first: Option<String>,
     older: Option<Value>,
     newer: Option<Value>,
-    pub(super) repairs: u8,
+    pub(super) last_repair_at: Option<Instant>,
     pub(super) read_retries: u8,
     pub(super) settlement_reads: u8,
     pub(super) dirty: bool,
     pub(super) parked: bool,
     pub(super) quiet: Instant,
     pub(super) generation: u64,
-    initial: bool,
+    pub(super) initial: bool,
     pub(super) initial_window: Option<InitialWindow>,
     pub(super) cold_start: bool,
     cold_preview_sent: bool,
@@ -78,20 +90,33 @@ impl Reader {
         self.anchored == Some(demand::Target::JumpLatest)
     }
 
-    pub(super) fn request_latest_resync(&mut self) {
-        if self.resident.len() <= 1 || self.repairs >= 3 {
-            return;
+    pub(super) fn schedule_repair(&mut self) -> bool {
+        self.schedule_repair_at(Instant::now(), false)
+    }
+
+    pub(super) fn schedule_repair_at(&mut self, now: Instant, override_reconcile: bool) -> bool {
+        let was_reconcile = override_reconcile && std::mem::take(&mut self.streaming_reconcile);
+        if self.dirty && !was_reconcile {
+            return false;
         }
-        let soon = Instant::now() + Duration::from_millis(100);
-        let was_reconcile = std::mem::take(&mut self.streaming_reconcile);
-        self.first = None;
-        if !self.dirty || self.quiet > soon {
-            self.quiet = soon;
+        let soon = now + Duration::from_millis(100);
+        let target = match self.last_repair_at {
+            Some(last) => (last + REPAIR_COOLDOWN).max(soon),
+            None => soon,
+        };
+        self.last_repair_at = Some(target);
+        if !self.dirty || self.quiet > target {
+            self.quiet = target;
         }
-        if !self.dirty || was_reconcile {
-            self.repairs += 1;
-            self.dirty = true;
+        self.dirty = true;
+        true
+    }
+
+    pub(super) fn request_latest_resync(&mut self) {
+        if self.resident.len() > 1 {
+            self.first = None;
         }
+        self.schedule_repair_at(Instant::now(), true);
     }
 
     pub(super) fn replace_resident(&mut self, rows: Vec<history::Row>) {
@@ -135,7 +160,7 @@ impl Reader {
             first: None,
             older: None,
             newer: None,
-            repairs: 0,
+            last_repair_at: None,
             read_retries: 0,
             settlement_reads: 0,
             dirty: true,
@@ -169,11 +194,12 @@ impl Reader {
         self.inbox_flight.is_some()
     }
 
-    pub(super) fn stream_opened(&mut self, first_connection: bool) {
+    pub(super) fn stream_opened(&mut self, immediate: bool) {
         self.dirty = true;
         self.unpark();
+        self.last_repair_at = None;
         self.quiet = Instant::now()
-            + if first_connection && self.initial {
+            + if immediate {
                 Duration::ZERO
             } else {
                 Duration::from_millis(100)
@@ -240,7 +266,7 @@ impl Reader {
                 self.first = None;
                 self.older = None;
                 self.newer = None;
-                self.repairs = 0;
+                self.last_repair_at = None;
                 self.read_retries = 0;
                 self.settlement_reads = 0;
                 self.dirty = self.active_reader;
@@ -653,48 +679,61 @@ impl Reader {
                         self.owed_tools.retain(|(id, _), _| self.known.contains(id));
                         self.owed_synthetics.clear();
                     } else {
+                        let mut retry_delay: Option<Duration> = None;
+                        let mut schedule = |delay: Duration| {
+                            retry_delay = Some(retry_delay.map_or(delay, |best| best.min(delay)));
+                        };
                         if self.execution_settlement > 0 && page.running {
                             self.execution_settlement -= 1;
                             if self.execution_settlement > 0 {
-                                self.dirty = true;
-                                let attempt = u64::from(3 - self.execution_settlement);
-                                self.quiet = Instant::now() + Duration::from_millis(100 * attempt);
+                                let attempt = EXECUTION_SET
```

**File**: `crates/codenomad-client/src/recovery/tail_catchup_tests.rs` (added, +656/-0)
```diff
@@ -0,0 +1,656 @@
+use super::{
+    ReadingLane, demand,
+    reader::{
+        EXECUTION_SETTLEMENT_ATTEMPTS, Lane, REPAIR_COOLDOWN, Reader, SETTLEMENT_BACKOFF_MS,
+        settlement_delay,
+    },
+    run_with_reading,
+};
+use crate::{
+    backend::Backend,
+    bounded, history,
+    runtime::Instant,
+    stream,
+    transport::{Command, Event},
+};
+use serde_json::{Value, json};
+use std::{
+    sync::{
+        Arc, Mutex,
+        atomic::{AtomicUsize, Ordering::SeqCst},
+    },
+    time::Duration,
+};
+use tokio::{
+    io::{AsyncBufReadExt, AsyncReadExt, AsyncWriteExt, BufReader},
+    net::{TcpListener, TcpStream},
+};
+
+fn run(test: impl std::future::Future<Output = ()>) {
+    tokio::runtime::Builder::new_current_thread()
+        .enable_all()
+        .build()
+        .unwrap()
+        .block_on(test);
+}
+
+fn sse_frame(kind: &str, data: Value) -> Vec<u8> {
+    format!(
+        "data: {}\n\n",
+        json!({
+            "instanceId": "workspace",
+            "type": "instance.event",
+            "event": { "type": kind, "data": data }
+        })
+    )
+    .into_bytes()
+}
+
+fn status_frame(status: &str) -> Vec<u8> {
+    format!(
+        "data: {}\n\n",
+        json!({
+            "instanceId": "workspace",
+            "type": "instance.eventStatus",
+            "status": status
+        })
+    )
+    .into_bytes()
+}
+
+async fn read_http_request(socket: &mut TcpStream) -> (String, Value) {
+    let mut reader = BufReader::new(socket);
+    let mut request_line = String::new();
+    if reader.read_line(&mut request_line).await.unwrap_or(0) == 0 {
+        return (String::new(), Value::Null);
+    }
+    let mut content_length = 0usize;
+    loop {
+        let mut line = String::new();
+        if reader.read_line(&mut line).await.unwrap_or(0) == 0 || line == "\r\n" {
+            break;
+        }
+        if let Some((k, v)) = line.split_once(':')
+            && k.eq_ignore_ascii_case("content-length")
+        {
+            content_length = v.trim().parse().unwrap_or(0);
+        }
+    }
+    let mut body = vec![0u8; content_length];
+    if content_length > 0 {
+        let _ = reader.read_exact(&mut body).await;
+    }
+    let json_body = serde_json::from_slice(&body).unwrap_or(Value::Null);
+    (request_line, json_body)
+}
+
+async fn write_http_response(socket: &mut TcpStream, status: u16, body: &str) {
+    let reason = match status {
+        200 => "OK",
+        400 => "Bad Request",
+        503 => "Service Unavailable",
+        _ => "Error",
+    };
+    let response = format!(
+        "HTTP/1.1 {status} {reason}\r\nContent-Type: application/json\r\nContent-Length: {}\r\nConnection: close\r\n\r\n{body}",
+        body.len()
+    );
+    let _ = socket.write_all(response.as_bytes()).await;
+    let _ = socket.shutdown().await;
+}
+
+fn window_body(messages: Value, running: bool) -> String {
+    json!({
+        "status": "window",
+        "latest": true,
+        "running": running,
+        "older": null,
+        "newer": null,
+        "messages": messages,
+    })
+    .to_string()
+}
+
+#[test]
+fn settlement_backoff_spans_several_seconds_and_settles_late_running_tool_and_synthetic() {
+    assert_eq!(SETTLEMENT_BACKOFF_MS, [100, 200, 400, 800, 1600, 2500]);
+    let total_ms: u64 = SETTLEMENT_BACKOFF_MS.iter().sum();
+    assert!(total_ms >= 5_000, "backoff must span several seconds");
+    assert_eq!(settlement_delay(0), None);
+    for (idx, &ms) in SETTLEMENT_BACKOFF_MS.iter().enumerate() {
+        assert_eq!(
+            settlement_delay((idx + 1) as u8),
+            Some(Duration::from_millis(ms))
+        );
+    }
+    assert_eq!(
+        settlement_delay((SETTLEMENT_BACKOFF_MS.len() + 1) as u8),
+        None
+    );
+
+    run(async {
+        let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let addr = listener.local_addr().unwrap();
+        let window_calls = Arc::new(AtomicUsize::new(0));
+        let window_calls_srv = window_calls.clone();
+        let server = tokio::spawn(async move {
+            while let Ok((mut socket, _)) = listener.accept().await {
+                let window_calls_srv = window_calls_srv.clone();
+                tokio::spawn(async move {
+                    let (req, _) = read_http_request(&mut socket).await;
+                    if req.contains("/session-history/window") {
+                        let call = window_calls_srv.fetch_add(1, SeqCst) + 1;
+                        // Calls 1..=4 stay running with an unsettled tool and missing synthetic;
+                        // call 5 settles (beyond the old 3-retry cap).
+                        let body = if call < 5 {
+                            window_body(
+                                json!([
+                                    {"id": "u1", "type": "user", "text": "go"},
+                                    {
+                                        "id": "a1",
+                                        "type": 
```

**File**: `crates/codenomad-client/src/recovery/transport.rs` (modified, +53/-29)
```diff
@@ -544,7 +544,7 @@ pub(crate) async fn run_with_reading_fenced(
             reader.overlap_fence = None;
             reader.overlap_snapshot_ids.clear();
             reader.streaming_reconcile = false;
-            reader.repairs = 0;
+            reader.last_repair_at = None;
             reader.settlement_reads = 0;
             wire = make_wire();
             stream::start(backend.clone(), epoch, tx.clone(), wire.clone());
@@ -709,7 +709,9 @@ pub(crate) async fn run_with_reading_fenced(
                     return Err("session scope changed".into());
                 }
                 opened = true;
-                reader.stream_opened(!ever_opened && backend.client.supports("history-prefetch"));
+                reader.stream_opened(
+                    !ever_opened && backend.client.supports("history-prefetch") && reader.initial,
+                );
                 ever_opened = true;
                 publish(&out, &wake, Event::AgentHint(true)).await;
             }
@@ -802,7 +804,9 @@ pub(crate) async fn run_with_reading_fenced(
                 } else if !stream_gap && v > reader.fence && !reader.historical {
                     publish(&out, &wake, Event::Reconnecting).await;
                 }
-                if recovered_upstream || !backend.client.supports("history-prefetch") {
+                if recovered_upstream || connection_lost || reader.parked {
+                    reader.stream_opened(true);
+                } else if !backend.client.supports("history-prefetch") {
                     reader.stream_opened(false);
                 }
                 wire.inbox.advance_applied(mark);
@@ -824,6 +828,7 @@ pub(crate) async fn run_with_reading_fenced(
                 attempts = 0;
                 reader.dirty = true;
                 reader.unpark();
+                reader.last_repair_at = None;
                 reader.quiet = Instant::now();
                 reader.invalidate_inbox_flight();
                 wire.inbox.invalidate_published();
@@ -1172,7 +1177,7 @@ pub(crate) async fn run_with_reading_fenced(
                     && prompt.delivery != Some(crate::prompt::Delivery::Queue)
                 {
                     reader.busy = true;
-                    reader.repairs = 0;
+                    reader.last_repair_at = None;
                     reader.settlement_reads = 0;
                 }
                 if matches!(outcome, PromptOutcome::Unconfirmed) {
@@ -1553,9 +1558,11 @@ pub(crate) async fn run_with_reading_fenced(
                         "session.execution.succeeded"
                         | "session.execution.failed"
                         | "session.execution.interrupted" => {
-                            reader.execution_settlement = 3;
+                            reader.execution_settlement =
+                                super::reader::EXECUTION_SETTLEMENT_ATTEMPTS;
                             reader.execution_ended_at =
                                 native["created"].as_u64().filter(|&at| at > 0);
+                            reader.last_repair_at = None;
                             reader.busy = false;
                             if waiting_for_tail {
                                 reader.unpark();
@@ -1589,7 +1596,20 @@ pub(crate) async fn run_with_reading_fenced(
                                     .or_insert(0);
                             }
                         }
-                        "session.shell.started" | "session.shell.ended" if waiting_for_tail => {
+                        "session.shell.started"
+                        | "session.shell.ended"
+                        | "session.compaction.started"
+                            if waiting_for_tail =>
+                        {
+                            reader.dirty = true;
+                            reader.quiet = Instant::now() + Duration::from_millis(100);
+                        }
+                        "session.compaction.ended"
+                        | "session.compaction.failed"
+                        | "session.step.failed"
+                            if waiting_for_tail =>
+                        {
+                            reader.unpark();
                             reader.dirty = true;
                             reader.quiet = Instant::now() + Duration::from_millis(100);
                         }
@@ -1707,16 +1727,14 @@ pub(crate) async fn run_with_reading_fenced(
                             }
                             if let Some(prior) = reader.resident.iter().find(|row| row.id == id) {
                                 if !can_restart(prior) {
-                                    if !in_overlap && !reader.dirty && reader.repairs < 3 {
-                                        reader.repairs += 1;
-                                        reader.dirty = true;
-                                        reader.quiet = Instant::now() + Duration::from_millis(100);
+                                    if !in_overlap {
+             
```

**File**: `packages/rune-app/src/chat/document/streaming_perf_tests.rs` (modified, +6/-6)
```diff
@@ -150,7 +150,7 @@ fn throttled_streaming_deltas_skip_view_rebuilds_and_frozen_truncated_prose_stop
             .unwrap();
         let clock = 1.01 + (i as f64) * 0.005; // 1.01..1.155 < 1.2
         rt.update(|s, tx| {
-            let chat = events::poll_chat_for_window(s, 64, false, clock);
+            let chat = events::poll_chat_for_window(s, 64, false, clock).changed;
             let poll = Display::poll(s, chat, clock, tx);
             if chat || poll {
                 burst_changes += 1;
@@ -181,7 +181,7 @@ fn throttled_streaming_deltas_skip_view_rebuilds_and_frozen_truncated_prose_stop
         ))
         .unwrap();
     rt.update(|s, tx| {
-        let chat = events::poll_chat_for_window(s, 64, false, 1.5);
+        let chat = events::poll_chat_for_window(s, 64, false, 1.5).changed;
         Display::poll(s, chat, 1.5, tx);
     });
     rt.frame(0.016);
@@ -219,7 +219,7 @@ fn throttled_streaming_deltas_skip_view_rebuilds_and_frozen_truncated_prose_stop
             ))
             .unwrap();
         rt.update(|s, tx| {
-            let chat = events::poll_chat_for_window(s, 64, false, now);
+            let chat = events::poll_chat_for_window(s, 64, false, now).changed;
             let _ = Display::poll(s, chat, now, tx);
         });
         rt.frame(0.016);
@@ -270,7 +270,7 @@ fn throttled_streaming_deltas_skip_view_rebuilds_and_frozen_truncated_prose_stop
         .unwrap();
     rt.update(|s, _| {
         assert!(
-            events::poll_chat_for_window(s, 64, false, now - 0.15),
+            events::poll_chat_for_window(s, 64, false, now - 0.15).changed,
             "TextEvent::End must bypass throttle and trigger immediate rebuild"
         );
     });
@@ -331,7 +331,7 @@ fn truncated_streaming_reasoning_stops_body_rebuilds_while_updating_hidden_count
             .unwrap();
         let clock = 1.02 + (i as f64) * 0.01;
         rt.update(|s, tx| {
-            let chat = events::poll_chat_for_window(s, 64, false, clock);
+            let chat = events::poll_chat_for_window(s, 64, false, clock).changed;
             let poll = Display::poll(s, chat, clock, tx);
             if chat || poll {
                 burst_changes += 1;
@@ -358,7 +358,7 @@ fn truncated_streaming_reasoning_stops_body_rebuilds_while_updating_hidden_count
             ))
             .unwrap();
         rt.update(|s, tx| {
-            let chat = events::poll_chat_for_window(s, 64, false, now);
+            let chat = events::poll_chat_for_window(s, 64, false, now).changed;
             let _ = Display::poll(s, chat, now, tx);
         });
         rt.frame(0.016);
```

**File**: `packages/rune-app/src/chat/events/mod.rs` (modified, +98/-6)
```diff
@@ -64,8 +64,14 @@ pub(super) fn defer_prompt_receipt(
         }
 }
 
+#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
+pub(crate) struct ChatPoll {
+    pub(crate) changed: bool,
+    pub(crate) has_more: bool,
+}
+
 pub(crate) fn poll_chat(s: &mut State, limit: usize) -> bool {
-    let (changed, deleted) = drain_chat(s, limit, true, true, false, None);
+    let (changed, deleted, _) = drain_chat(s, limit, true, true, false, None);
     if deleted {
         app_workspace::note_session_deleted(s);
     }
@@ -77,20 +83,22 @@ pub(crate) fn poll_hidden_chat(
     limit: usize,
     active_has_stream: bool,
 ) -> (bool, bool) {
-    drain_chat(s, limit, false, !active_has_stream, false, None)
+    let (changed, deleted, _) = drain_chat(s, limit, false, !active_has_stream, false, None);
+    (changed, deleted)
 }
 
 pub(crate) fn poll_chat_for_window(
     s: &mut State,
     limit: usize,
     defer_reader_sync: bool,
     clock: f64,
-) -> bool {
-    let (changed, deleted) = drain_chat(s, limit, true, true, defer_reader_sync, Some(clock));
+) -> ChatPoll {
+    let (changed, deleted, has_more) =
+        drain_chat(s, limit, true, true, defer_reader_sync, Some(clock));
     if deleted {
         app_workspace::note_session_deleted(s);
     }
-    changed
+    ChatPoll { changed, has_more }
 }
 
 /// Applies all queued conversation events on the active tab during tab closure without discarding
@@ -250,7 +258,7 @@ fn drain_chat(
     affects_preferences: bool,
     defer_reader_sync: bool,
     clock: Option<f64>,
-) -> (bool, bool) {
+) -> (bool, bool, bool) {
     let mut changed = false;
     if !crate::launcher::selection_pending(s) {
         if let Some(reader) = &mut s.reader {
@@ -742,6 +750,7 @@ fn drain_chat(
     (
         changed | super::usage::family::Totals::poll(s),
         session_deleted,
+        !drained,
     )
 }
 
@@ -932,4 +941,87 @@ mod tests {
             server.abort();
         });
     }
+
+    #[test]
+    fn budget_exhausted_poll_schedules_immediate_wake_to_drain_remaining_tail() {
+        use codenomad_client::content::TextEvent;
+        use rune::{Env, Runtime};
+
+        let mut s = crate::init();
+        s.show_chat();
+        s.phase = crate::Phase::Streaming;
+        let row: crate::history::Row = crate::history::decode_message(&json!({
+            "id": "m_tail",
+            "type": "assistant",
+            "time": { "created": 1 },
+            "content": [{ "type": "text", "text": "" }]
+        }))
+        .unwrap()
+        .into();
+        s.messages = vec![row];
+        let (tx_in, rx_in) = codenomad_client::bounded(128);
+        s.incoming = Some(rx_in);
+
+        // Queue 70 text deltas so the first 64-event window poll hits its budget.
+        for i in 0..70 {
+            tx_in
+                .try_send(Event::Text(
+                    "m_tail".into(),
+                    TextEvent::Delta {
+                        ordinal: Some(0),
+                        text: format!("[{i}]"),
+                    },
+                ))
+                .unwrap();
+        }
+
+        // Direct poll_chat_for_window reports has_more == true on budget exhaustion.
+        let mut s_direct = crate::init();
+        s_direct.show_chat();
+        s_direct.phase = crate::Phase::Streaming;
+        s_direct.messages = s.messages.clone();
+        let (tx_direct, rx_direct) = codenomad_client::bounded(128);
+        s_direct.incoming = Some(rx_direct);
+        for i in 0..70 {
+            tx_direct
+                .try_send(Event::Text(
+                    "m_tail".into(),
+                    TextEvent::Delta {
+                        ordinal: Some(0),
+                        text: format!("[{i}]"),
+                    },
+                ))
+                .unwrap();
+        }
+        let first = super::poll_chat_for_window(&mut s_direct, 64, false, 1.0);
+        assert!(
+            first.has_more,
+            "hitting the 64-event budget must set has_more"
+        );
+        let second = super::poll_chat_for_window(&mut s_direct, 64, false, 1.5);
+        assert!(
+            !second.has_more,
+            "draining the remaining 6 events must clear has_more"
+        );
+        assert!(s_direct.messages[0].body.contains("[69]"));
+
+        // End-to-end via crate::poll: budget exhaustion schedules an immediate wake on Tx so
+        // the remaining 6 tail deltas are not stranded until the next user interaction.
+        let mut rt = Runtime::new(s, |_, _| rune::el(), (800.0, 600.0), Env::new(false, 1.0));
+        rt.poll = Some(crate::poll);
+        rt.frame(1.0);
+        assert!(
+            !rt.state.messages[0].body.contains("[69]"),
+            "first 64-event poll stops before event 69"
+        );
+        assert!(
+            rt.wake_deadline().is_some(),
+            "budget-exhausted poll must schedule an immediate wake via tx.wake_after(Duration::ZERO)"
+        );
+        rt.frame(0.02);
+        assert!(
+     
```

**File**: `packages/rune-app/src/chat/reader/pages.rs` (modified, +1/-1)
```diff
@@ -243,7 +243,7 @@ pub(crate) fn install_anchor(s: &mut State, page: crate::history::Page) {
     s.history_error = false;
     if let Some(reader) = &mut s.reader {
         reader.clear_sync_undo();
-        reader.drain();
+        reader.discard_deferred_sync();
         reader.clear_scroll_restore_state();
         reader.resume_pending = false;
         reader.pending_scroll = false;
```

**File**: `packages/rune-app/src/chat/reader/sync.rs` (modified, +1/-1)
```diff
@@ -80,7 +80,7 @@ impl Reader {
         }
     }
 
-    pub(super) fn drain(&mut self) {
+    pub(crate) fn drain(&mut self) {
         while let Ok((_, _, event)) = self.events.try_recv() {
             self.record_settled_inbox(&event);
         }
```

---

### Incident Patch 3: `d8d52ec8` (2026-12-11)
**Commit Message**: fix(launcher): keep recent folder writes per backend (#2353)

Closes #2032. I keep pending edits across tab switches and record
saved-server opens without blocking input. I reviewed the connection
fences and formatted the Rust changes.

**File**: `crates/codenomad-client/src/http/mod.rs` (modified, +5/-0)
```diff
@@ -189,6 +189,11 @@ impl Http {
     pub fn relayed(&self) -> bool {
         self.8.is_some()
     }
+
+    /// Reopening a saved destination can create a fresh client for the same live relay.
+    pub fn same_relay_generation(&self, other: &Self) -> bool {
+        matches!((&self.8, &other.8), (Some(a), Some(b)) if a.base == b.base && a.proof == b.proof)
+    }
 }
 
 pub(crate) fn filter_hides_tool(filter: Option<&str>, name: &str) -> bool {
```

**File**: `dev-docs/PROJECTS.md` (modified, +2/-1)
```diff
@@ -50,7 +50,8 @@ Instance launcher exclude registered temporary folders
 (`packages/rune-app/src/workspace/state/strip.rs`,
 `packages/rune-app/src/shell/new_instance_launcher/`).
 
-Eligible explicit local/direct opens update `ui.recentFolders` with timestamps;
+Explicit non-temporary opens update the selected server's `ui.recentFolders` with timestamps.
+Each connection serializes writes across tab switches without blocking input;
 the oldest access times are evicted above 200 entries. Restoring a saved tab
 preserves recency order. Saved-server Browse reads that server's recent folders.
 Keep history and live tab bindings scoped to the selected backend
```

**File**: `packages/rune-app/src/launcher/menus.rs` (modified, +263/-157)
```diff
@@ -166,10 +166,12 @@ pub(crate) fn dismiss_recent_menu(s: &mut State, tx: &mut Tx) {
 
 pub(crate) fn current_recent_rows(s: &State) -> Option<Vec<serde_json::Value>> {
     let l = s.screen.launcher()?;
-    l.last_patched_recents
-        .clone()
+    l.connection
+        .as_ref()
+        .and_then(|b| l.recent_writes.iter().find(|q| q.matches(b)))
+        .map(|q| q.rows.clone())
         .or_else(|| match &l.saved_server {
-            Some(server) => server.recent_folders.clone(),
+            Some(server) => server.recent_folders.lock().unwrap().clone(),
             None => crate::settings::recent_folders_raw(s),
         })
 }
@@ -209,6 +211,23 @@ fn merge_recent_folders_diff(
             .find(|row| row_path(row).is_some_and(|p| same_recent_path(p, next_path)));
         match prev {
             Some(old) => {
+                if next["lastAccessed"] != old["lastAccessed"]
+                    && let Some(time) = next["lastAccessed"].as_u64()
+                {
+                    let mut found = false;
+                    for target in current
+                        .iter_mut()
+                        .filter(|row| row_path(row).is_some_and(|p| same_recent_path(p, next_path)))
+                    {
+                        found = true;
+                        if time > target["lastAccessed"].as_u64().unwrap_or_default() {
+                            target["lastAccessed"] = time.into();
+                        }
+                    }
+                    if !found {
+                        additions.push(next.clone());
+                    }
+                }
                 if old.get("projectName") != next.get("projectName") {
                     for target in current
                         .iter_mut()
@@ -258,65 +277,121 @@ fn merge_recent_folders_diff(
     if !additions.is_empty() {
         current.splice(0..0, additions);
     }
-    current.truncate(MAX_RECENT_FOLDERS);
+    trim_recents(&mut current);
     current
 }
 
-fn spawn_recent_folders_patch(s: &mut State, next_rows: Vec<serde_json::Value>) {
-    let Some(l) = s.screen.launcher_mut() else {
-        return;
-    };
-    let Some(backend) = l.connection.clone() else {
-        return;
-    };
-    let generation = l.connection_generation;
-    let remote_rows = l
-        .saved_server
-        .as_ref()
-        .and_then(|server| server.recent_folders.clone());
-    let wake = l.wake.clone();
-    let (tx, rx) = bounded(1);
-    l.recent_save_job = Some((generation, rx));
-    let patch = serde_json::json!({ "recentFolders": next_rows });
-    crate::platform::spawn(async move {
-        let owner = codenomad_client::settings::Owner::State;
-        let outcome = if let Some(expected) = remote_rows {
-            match owner.read(&backend).await {
-                Ok(current) => {
-                    let current_rows = current["recentFolders"]
-                        .as_array()
-                        .cloned()
-                        .unwrap_or_default();
-                    if current_rows != expected {
-                        let merged = merge_recent_folders_diff(&expected, &next_rows, current_rows);
-                        let merged_patch = serde_json::json!({ "recentFolders": merged });
-                        owner.patch(&backend, &merged_patch, false).await
-                    } else {
-                        owner.patch(&backend, &patch, false).await
+type Rows = Vec<serde_json::Value>;
+use crate::backend::Backend;
+use codenomad_client::settings::PatchOutcome;
+
+pub(super) struct RecentWrite {
+    backend: Backend,
+    saved: Option<saved_server::RecentFolders>,
+    base: Rows,
+    sent: Rows,
+    rows: Rows,
+    rx: codenomad_client::Receiver<PatchOutcome>,
+}
+
+impl RecentWrite {
+    pub(super) fn saved_snapshot(&self, backend: &Backend) -> Option<saved_server::RecentFolders> {
+        self.saved
+            .as_ref()
+            .filter(|_| self.matches(backend))
+            .cloned()
+    }
+
+    fn matches(&self, backend: &Backend) -> bool {
+        self.backend.client.same_connection(&backend.client)
+            || self.backend.client.same_relay_generation(&backend.client)
+    }
+
+    fn start(
+        backend: Backend,
+        saved: Option<saved_server::RecentFolders>,
+        base: Rows,
+        rows: Rows,
+        wake: rune::Waker,
+    ) -> Self {
+        let (tx, rx) = bounded(1);
+        let remote = saved.is_some();
+        let job = Self {
+            backend: backend.clone(),
+            saved,
+            base: base.clone(),
+            sent: rows.clone(),
+            rows: rows.clone(),
+            rx,
+        };
+        crate::platform::spawn(async move {
+            let owner = codenomad_client::settings::Owner::State;
+            let next = if remote {
+                match owner.read(&backend).await {
+                    Ok(value) => {
+                        let current = value["recentFolders"]
+                        
```

**File**: `packages/rune-app/src/launcher/mod.rs` (modified, +4/-6)
```diff
@@ -195,9 +195,8 @@ pub struct Launcher {
     pub(crate) removed_sidecar_recents: HashSet<String>,
     /// Filters the Recent tabs card by name or path.
     pub(crate) recent_query: TextEdit,
-    recent_save_job: Option<(u64, Receiver<codenomad_client::settings::PatchOutcome>)>,
-    pending_recent_save: Option<Vec<serde_json::Value>>,
-    last_patched_recents: Option<Vec<serde_json::Value>>,
+    recent_writes: Vec<menus::RecentWrite>,
+    saved_histories: Vec<saved_server::SavedHistory>,
     sidecar_recent_save_job: Option<(
         String,
         bool,
@@ -524,9 +523,8 @@ impl Launcher {
             local_sidecar_recents: Vec::new(),
             removed_sidecar_recents: HashSet::new(),
             recent_query: TextEdit::new(""),
-            recent_save_job: None,
-            pending_recent_save: None,
-            last_patched_recents: None,
+            recent_writes: Vec::new(),
+            saved_histories: Vec::new(),
             sidecar_recent_save_job: None,
             pending_sidecar_recent_patch: serde_json::Map::new(),
             pending_sidecar_recent_notify: false,
```

**File**: `packages/rune-app/src/launcher/poll.rs` (modified, +0/-3)
```diff
@@ -300,9 +300,6 @@ pub(super) fn apply_connected(
     if connection_changed {
         l.custom_names.clear();
         l.removed_recents.clear();
-        l.recent_save_job = None;
-        l.pending_recent_save = None;
-        l.last_patched_recents = None;
         if l.saved_server.is_none() {
             l.local_sidecar_recents.clear();
             l.removed_sidecar_recents.clear();
```

**File**: `packages/rune-app/src/launcher/recent.rs` (modified, +2/-5)
```diff
@@ -289,11 +289,8 @@ pub(crate) fn collect_recent_entries(s: &State) -> Vec<RecentEntry> {
     let Some(l) = s.screen.launcher() else {
         return Vec::new();
     };
-    let settings_recents = if l.saved_server.is_some() {
-        crate::settings::decode_recent_folders(super::current_recent_rows(s).unwrap_or_default())
-    } else {
-        crate::settings::recent_folders(s)
-    };
+    let settings_recents =
+        crate::settings::decode_recent_folders(super::current_recent_rows(s).unwrap_or_default());
     let workspace_recents = crate::workspace::workspace_recent_folders(s);
 
     let removed_keys: std::collections::HashSet<(bool, String)> = l
```

**File**: `packages/rune-app/src/launcher/reply.rs` (modified, +5/-1)
```diff
@@ -69,7 +69,11 @@ pub(super) fn apply(s: &mut State, result: Result<Reply>, ctx: ReplyContext, tx:
         }
         Ok(Reply::SavedServerConnected(backend, projects, server_id, recents)) => {
             if !stale_connection && let Some(server) = &mut l.saved_server {
-                server.recent_folders = recents;
+                server.recent_folders = saved_server::SavedHistory::connected(
+                    &mut l.saved_histories,
+                    &backend,
+                    recents,
+                );
                 server.profile.tls_pin = backend.client.relay_tls_pin().cloned();
                 apply_connected(s, backend, Some(projects), server_id, selected, tx);
             }
```

**File**: `packages/rune-app/src/launcher/saved_server.rs` (modified, +58/-18)
```diff
@@ -9,12 +9,49 @@ pub(crate) struct Selection {
     connection: Option<Connection>,
     allow_secrets: bool,
     expected_server: Option<String>,
-    pub(super) recent_folders: Option<Vec<serde_json::Value>>,
+    pub(super) recent_folders: RecentFolders,
     pub(crate) username: TextEdit,
     pub(crate) pairing: TextEdit,
     pub(crate) info_open: bool,
 }
 
+// Tab captures of a connection share the result of writes completed while another tab is active.
+pub(super) type RecentFolders = std::sync::Arc<std::sync::Mutex<Option<Vec<serde_json::Value>>>>;
+
+pub(super) struct SavedHistory {
+    client: codenomad_client::http::Http,
+    rows: RecentFolders,
+    // A write overlapping a connect takes precedence over that connect's GET.
+    pub(super) written: bool,
+}
+
+impl SavedHistory {
+    pub(super) fn matches(&self, backend: &Backend) -> bool {
+        self.client.same_relay_generation(&backend.client)
+            || self.client.same_connection(&backend.client)
+    }
+
+    pub(super) fn connected(
+        histories: &mut Vec<Self>,
+        backend: &Backend,
+        recents: Option<Vec<serde_json::Value>>,
+    ) -> RecentFolders {
+        if let Some(history) = histories.iter().find(|h| h.matches(backend)) {
+            if !history.written && recents.is_some() {
+                *history.rows.lock().unwrap() = recents;
+            }
+            return history.rows.clone();
+        }
+        let rows = std::sync::Arc::new(std::sync::Mutex::new(recents));
+        histories.push(Self {
+            client: backend.client.clone(),
+            rows: rows.clone(),
+            written: false,
+        });
+        rows
+    }
+}
+
 #[cfg(test)]
 impl Selection {
     pub(crate) fn allows_secrets(&self) -> bool {
@@ -36,7 +73,7 @@ impl Selection {
             }),
             allow_secrets: false,
             expected_server: Some(server),
-            recent_folders: None,
+            recent_folders: Default::default(),
             username: TextEdit::default(),
             pairing: TextEdit::default(),
             info_open: false,
@@ -152,10 +189,6 @@ pub(crate) fn rebind_home_server(
     home.backend = verified;
     true
 }
-pub(crate) fn saving_recents(l: &Launcher) -> bool {
-    l.saved_server.is_some() && l.recent_save_job.is_some()
-}
-
 pub(crate) fn capture(l: &Launcher) -> Option<Selection> {
     let mut selected = l.saved_server.clone()?;
     selected.connection = Connection::capture(l);
@@ -198,11 +231,8 @@ pub(crate) fn activate(l: &mut Launcher, selected: Option<Selection>) -> bool {
             {
                 l.projects = conn.projects.clone();
             }
-            if next.recent_folders.is_none() {
-                next.recent_folders = l
-                    .saved_server
-                    .as_ref()
-                    .and_then(|current| current.recent_folders.clone());
+            if let Some(current) = &l.saved_server {
+                next.recent_folders = current.recent_folders.clone();
             }
             connection::watch_catalogue(l);
             next.connection = Connection::capture(l);
@@ -229,6 +259,14 @@ pub(crate) fn activate(l: &mut Launcher, selected: Option<Selection>) -> bool {
         l.access_request = Default::default();
     }
     l.connection = connection.as_ref().map(|c| c.backend.clone());
+    if let (Some(server), Some(backend)) = (&mut l.saved_server, &l.connection)
+        && let Some(snapshot) = l
+            .recent_writes
+            .iter()
+            .find_map(|q| q.saved_snapshot(backend))
+    {
+        server.recent_folders = snapshot;
+    }
     l.server_id = connection.as_ref().map(|c| c.server.clone());
     l.version_meta = connection.as_ref().and_then(|c| c.version_meta.clone());
     l.projects = connection.map_or_else(Vec::new, |c| c.projects);
@@ -250,9 +288,6 @@ pub(crate) fn activate(l: &mut Launcher, selected: Option<Selection>) -> bool {
     l.projects_stale = false;
     l.custom_names.clear();
     l.removed_recents.clear();
-    l.recent_save_job = None;
-    l.pending_recent_save = None;
-    l.last_patched_recents = None;
     l.clone.reset_for_connection_change();
     l.server_add.reset();
     l.disconnected.clear();
@@ -301,7 +336,7 @@ pub(crate) fn select(
         }
         cancel_connection(l, &intent);
     }
-    if l.pending || l.managed_renewal.is_some() || saving_recents(l) {
+    if l.pending || l.managed_renewal.is_some() {
         return false;
     }
     l.browse_sidecars = false;
@@ -313,7 +348,7 @@ pub(crate) fn select(
             connection: None,
             allow_secrets,
             expected_server: None,
-            recent_folders: None,
+            recent_folders: Default::default(),
             username: TextEdit::default(),
             pairing: TextEdit::default(),
             info_open: false,
@@ -348,7 +383,7 @@ pub(crate) fn back(s: &mut State, tx: &mut Tx) {
     if cancelled_approval || l.project.is_none() {
         cancel_
```

#### Recent Merged Pull Requests:
- **PR #2374** (2026-12-12): fix(missions): load large directories and task lists without manual paging (@pascalandr)
- **PR #2373** (2026-12-12): feat(rune): add zoom controls to image previews (@pascalandr)
- **PR #2372** (2026-12-12): refactor(rune): use Rune Kit controls and code layouts (@pascalandr)
- **PR #2371** (2026-12-12): fix(server-rs): widen config_watch module visibility and keep layout helpers private to inventory (@pascalandr)
- **PR #2370** (2026-12-12): fix(client,server): handle closed flights, full bounded channels, calendar pagination and allowlist duplicate (@pascalandr)
- **PR #2369** (2026-12-12): perf(client): parallelize boot handshakes, reactive fenced reads, and stabilize sidebar/composer caches (@pascalandr)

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

## X. client,server): handle closed flights, full bounded channels, calendar paginatio

**RULE**:
When implementing operations in `packages/rune-app/src/agent/forms_sync.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f9346a25`: client,server): handle closed flights, full bounded channels, calendar pagination and allowlist duplicate. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/rune-app/src/agent/forms_sync.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        match self.handle.forms.try_send(job) {
            Ok(()) => {
                self.forms_lane.reading = true;
                if generation == self.forms_lane.generation {
                    self.forms_lane.trailing = false;
                }
                self.forms_lane.started = started;
                self.forms_lane.hint_during_job = false;
            }
            Err(error) if error.is_full() => {
                self.forms_lane.trailing = true;
            Err(_) => {}
        match tx.try_send(generation) {
            Ok(()) => {
                self.session_forms_reading = true;
                if generation == self.forms_lane.generation {
                    self.session_forms_trailing = false;
                }
                self.session_forms_started = started;
                self.forms_lane.hint_during_job = false;
            }
            Err(error) if error.is_full() => {
                self.session_forms_trailing = true;
            Err(_) => {}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if self.handle.forms.try_send(job).is_ok() {
            self.forms_lane.reading = true;
            if generation == self.forms_lane.generation {
                self.forms_lane.trailing = false;
            self.forms_lane.started = started;
            self.forms_lane.hint_during_job = false;
        if tx.try_send(generation).is_ok() {
            self.session_forms_reading = true;
            if generation == self.forms_lane.generation {
                self.session_forms_trailing = false;
            self.session_forms_started = started;
            self.forms_lane.hint_during_job = false;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f9346a25` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
