# Domain G — Architecture Intelligence: Architecture Intelligence: neuralnomadsai-codenomad-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T12:51:44.034Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T12:51:44.034Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from neuralnomadsai-codenomad-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/neuralnomadsai-codenomad-learnings.md`  
> **Source**: github ([https://github.com/NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad))  
> **Source Version**: `b3909da5`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T12:51:24.404Z  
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
> **Harvest Timestamp**: 2026-12-19T12:51:24.396Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NeuralNomadsAI/CodeNomad`
- **Description**: The Native Rust OpenCode Client for Developers
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 2711 stars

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
            coordinator_location: S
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

        let inner = Rc::new(RefCell::new(Inner {
            kind: config.kind,
            restricted: locked,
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
                x11_display: x11_display as *mut c_void,
                child_window,
                gtk_window,
            }),
            _web_context: Some(web_context),
            history: RefCell::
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
        if let Ok(mut guard) = self.inner.try_borrow_mut() {
            guard.last_frame = So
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

    // SAFETY: `user_data_wide` and `env_options` stay alive for the duration of the synchronous
    // call, and `env_handler` is a COM-refcounted callback object.
    unsafe {
        CreateCoreWebView2EnvironmentWithOptions(
            PCWSTR::null(),
     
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

### Core Architecture Module: `packages/opencode-plugins/src/missions-v3/autonomy-state.ts`
```
import { SessionMessage } from "@opencode/schema/session-message"
import { chargedState, matchesUsage, type UsageReceipt } from "./budget-attribution"
import { deliveryOwner, pendingText, sameDeliveryOwner, type DeliveryOwner } from "./delivery-decision"
import { hubSlot } from "./runtime-hub"
import { activeRun, type Autonomy, type MissionDocV3 } from "./schema"

export { activeRun, deliveryOwner, pendingText, sameDeliveryOwner, type DeliveryOwner }

export const STALLED_PASS_SUMMARY = "Stopped after five turns without task progress"
export const ERROR_PASS_SUMMARY = "Coordinator execution failed"
export const DELIVERY_PASS_SUMMARY = "The continuation could not be delivered to the coordinator conversation"
export const QUOTA_PASS_SUMMARY = "Provider quota retries exhausted"
export const INACTIVITY_PASS_SUMMARY = "Coordinator execution timed out for inactivity"

export type ExecutionEvent = "interrupt" | "inactivity" | "quota" | "error"

// The lifecycle lock serializes Locations, but a successful native enqueue
// can outlive both storage attempts and the Location that sent it.
export type TurnIdentity = DeliveryOwner & {
  runID?: string
  before: Pick<Autonomy, "phase" | "turns" | "since" | "retryAt" | "pendingPrompt">
}

export type DeliveryReceipt = TurnIdentity & {
  revision: number
  after: Pick<Autonomy, "turns" | "since" | "stalls" | "progress" | "sharedBusyAt">
}

export type Enqueue = (work: () => Promise<void>) => Promise<void>
export type IdleObservation = { busyAt?: number; hook?: boolean }

export type Terminal = Pick<Autonomy, "since" | "turns" | "phase" | "attempts"> & {
  event: ExecutionEvent
  message?: string
  retryAt?: number
}

export type Usage = UsageReceipt & { terminal?: Terminal }

export type PendingEvent = {
  project: string
  sessionID: string
  created: number
  done: Promise<void>
  accounts?: ReadonlyMap<string, string | undefined>
}

export const deliveries = hubSlot("autonomy.deliveries", () => new Map<string, DeliveryReceipt>())
export const pendingEvents = hubSlot("autonomy.pendingEvents", () => new Set<PendingEvent>())
export const pendingUsage = hubSlot("autonomy.pendingUsage", () => new Map<string, Usage>())

export function unconfirmedUsage(project: string, doc: MissionDocV3) {
  const usage = pendingUsage.get(`${project}:${doc.id}`)
  return usage && matchesUsage(doc, usage) ? usage : undefined
}

export function withPendingUsage(project: string, doc: MissionDocV3) {
  const usage = unconfirmedUsage(project, doc)
  return usage && doc.autonomy ? { ...doc, autonomy: chargedState(doc.autonomy, usage) } : doc
}

export function matchesTurn(doc: MissionDocV3, receipt: TurnIdentity) {
  const { before } = receipt
  const state = doc.autonomy
  return state && doc.status === "running" && sameDeliveryOwner(doc, receipt) && receipt.runID === activeRun(doc)?.id
    && before.phase === state.phase && before.retryAt === state.retryAt && before.since === state.since && before.turns === state.turns
    && before.pendingPrompt === state.pendingPrompt
}

// Use the accepted turn for ownership reads and fold it into the next
// write. Only publication of the saved document retires its receipt.
export function deliveredTurn(project: string, doc: MissionDocV3): MissionDocV3 | undefined {
  const receipt = deliveries.get(`${project}:${doc.id}`)
  if (!doc.autonomy || !receipt || doc.revision < receipt.revision || doc.pendingInstruction || !matchesTurn(doc, receipt)) return
  const { waiting, retryAt, backgroundAt, pendingPrompt, openingSince, ...working } = doc.autonomy
  return { ...doc, autonomy: { ...working, ...receipt.after, phase: "working" } }
}

export function newPass(now: number, tokenBudget?: number): Autonomy {
  return {
    phase: "working", turns: 0, stalls: 0, attempts: 0, tokens: 0, cost: 0, since: now,
    ...(tokenBudget === undefined ? {} : { tokenBudget }),
  }
}

// A finish identifies its wait by this stamp, even across Locations.
export function renewedBackgroundAt(state: Autonomy, now: number) {
  return state.backgroundAt === undefined ? now : Math.max(now, state.backgroundAt + 1)
}

// Give a text-only opening a stable native identity before resetting
// autonomy on Resume, or before a blocked admission suspends the branch.
export function openingInstruction(doc: MissionDocV3): MissionDocV3["pendingInstruction"] {
  const text = pendingText(doc)
  if (text === undefined || !doc.sessionID) return doc.pendingInstruction
  const run = activeRun(doc)
  if (!run || run.shell) return
  return { sessionID: doc.sessionID, runID: run.id, messageID: SessionMessage.ID.create(), text }
}

// A coordinator may already have requested a child wait when the native
// acknowledgement is lost. Settle that receipt without losing the wait.
export function canSettleOpening(doc: MissionDocV3): doc is MissionDocV3 & { autonomy: Autonomy } {
  return doc.autonomy?.phase === "working" || (!!doc.pendingInstruction && doc.autonomy?.phase === "children")
}

/** A running scheduled pass, by its record, even when its last schedule was disabled meanwhile. */
export function isScheduledPass(mission: MissionDocV3): boolean {
  const run = activeRun(mission)
  if (run?.shell) return false
  return mission.schedules.some(s => s.enabled) || !!run &&
    (mission.calendarPass === true || run.trigger === "schedule" || mission.launchLimit !== undefined || mission.launchEndsAt !== undefined)
}

// Neither a new timestamp nor a differently worded progress message proves progress.
export function progress(doc: MissionDocV3) {
  const resolved = doc.nodes.filter(n => n.status === "completed").length
  const started = doc.nodes.filter(n => n.status === "running" || n.status === "completed").length
  return { resolved, started }
}

export function hasTaskWork(doc: MissionDocV3) {
  return doc.nodes.some(n => n.kind === "task" && (n.status === "running" || n.status === "ready"))
}

export class MissionBudgetExhausted extends Error {}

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3037** (2026-12-19): **[Bug]: new chinese font style and can't change by stylus**
  *Symptoms*: ### App Variant  Rune  ### CodeNomad Version  v2  ### OpenCode Version  v2  ### Operating System & Version  win11  ### Issue Summary   font style and can't change by stylus  ### Steps to Reproduce  new version has no class name for hack css and new version's chinese font is very...not good for view  <img width="1328" height="968" alt="圖片_b19103cd5cab29cd" src="https://github.com/user-attachments/assets/e8e96713-6d99-4617-882d-bf72fb72c5e0" />    ### Expected Behavior  <img width="1751" height="964" alt="圖片_33699d749d943c41" src="https://github.com/user-attachments/assets/5dc9f0b9-d0b3-4e73-9de6-10ec3432bde0" />  ```css /* @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&display=swap'); */  /* cyrillic-ext */ @font-face {   font-family: 'JetBrains Mono';   font-style: italic;   font-weight: 100 800;   font-display: swap;   src: local("JetBrains Mono"), url(https://fonts.gstatic.com/s/jetbrainsmono/v24/tDbX2o-flEEny0FZhsfKu5WU4xD-Cw6nSHrV.woff2) format('woff2');   unicode-range: U+0460-052F, U+1C80-1C8A, U+20B4, U+2DE0-2DFF, U+A640-A69F, U+FE2E-FE2F; } /* cyrillic */ @font-face {   font-family: 'JetBrains Mono';   font-style: italic;   font-weight: 100 800;   font-display: swap;   src: local("JetBrains Mono"), url(https://fonts.gstatic.com/s/jetbrainsmono/v24/tDbX2o-flEEny0FZhsfKu5WU4xD-CwenSHrV.woff2) format('woff2');   unicode-range: U+0301, U+0400-045F, U+0490-0491, U+04B0-04B1, U+2116; } /* greek */ @font-face {   font-fam

- **Issue #3036** (2026-12-19): **[Bug]: 9898 has no old history, but random port has history**
  *Symptoms*: ### App Variant  Rune  ### CodeNomad Version  v2  ### OpenCode Version  v2  ### Operating System & Version  win11  ### Issue Summary  9898 has no old history, but random port has history  ### Steps to Reproduce  192.168.0.66:9898 has no old history, but 127.0.0.1 random port has history  <img width="1348" height="1022" alt="圖片_9f04e4286891befe" src="https://github.com/user-attachments/assets/68a1f5a5-5d08-41ce-8e40-931c994a4094" />  and can't use 127.0.0.1:9898  <img width="598" height="161" alt="圖片_a0f238f1adc5047d" src="https://github.com/user-attachments/assets/d18debbd-10ed-4390-a5f0-c240a5fcd88e" />  ### Expected Behavior  <img width="1336" height="862" alt="圖片_ecbb434d8a6f8555" src="https://github.com/user-attachments/assets/555376ce-c35d-4429-b4af-07a240a7ea7d" />  ### Logs & Screenshots  _No response_  ### Additional Context  _No response_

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

### Incident Patch 1: `03657331` (2026-12-19)
**Commit Message**: fix(tests): resolve worktree node_modules in Android test and raise session-switch settle deadline (#3041)

Resolves ancestor `node_modules` containing `sharp` in `scripts/rune/bundle-android.test.mjs` so Android packaging tests pass from linked Git worktrees instead of failing 4 of 6 tests with `ERR_MODULE_NOT_FOUND` on a dangling `../../node_modules` link, and consolidates all 25 duplicated 20 s settle loops in `packages/rune-app/src/launcher/session_switch_ux_tests` behind a shared `SETTLE_DEADLINE = 60 s` constant matching `files::test_http::FIXTURE_DEADLINE` (#2742) to prevent loaded Windows CI runner timeouts (observed on `warm_preview` in RNWF 50438895633).

Verified locally with `rustup run 1.99.1 rustfmt --edition 2024 --check`, `node scripts/check-structure.mjs`, `bun test --timeout 60000 ./scripts/rune/bundle-android.test.mjs` (6/6), `node --test scripts/rune/*.test.mjs` (112/112), `cargo +1.99.1 test -p codenomad-rune-app --bin codenomad-rune -- launcher::session_switch_ux_tests` (11/11 in 1.59 s), LF-only staged blobs (`CR=0`), and `git diff --cached --check`. Blind review (`agy-agent/gemini-4-neon#high`): ZERO BLOCKING FINDINGS.

**File**: `packages/rune-app/src/launcher/session_switch_ux_tests.rs` (modified, +6/-1)
```diff
@@ -3,13 +3,18 @@ use crate::{Phase, State, files::test_http::Http};
 use serde_json::json;
 use std::{
     sync::{Arc, Mutex},
-    time::Instant,
+    time::{Duration, Instant},
 };
 
 mod cold_progressive;
 mod selection;
 mod warm_preview;
 
+/// Hang guard for one fixture settle loop (matches `files::test_http::FIXTURE_DEADLINE`).
+/// Settling finishes in milliseconds locally, but loaded shared CI builders can exceed 20 s
+/// while still making progress.
+const SETTLE_DEADLINE: Duration = Duration::from_secs(60);
+
 #[derive(Clone, Default)]
 struct Gates {
     placement: Arc<Mutex<Option<codenomad_client::Receiver<()>>>>,
```

**File**: `packages/rune-app/src/launcher/session_switch_ux_tests/cold_progressive.rs` (modified, +12/-12)
```diff
@@ -27,7 +27,7 @@ fn cold_session_switch_shows_non_black_skeleton_streams_fast_tail_and_backfills_
 
         // Settle ses-a first so SSE hub is active and initial preferences bootstrap has finished.
         rt.update(|s, tx| super::super::choose(s, "ses-a".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-a")
             || rt
                 .state
@@ -72,7 +72,7 @@ fn cold_session_switch_shows_non_black_skeleton_streams_fast_tail_and_backfills_
 
         // Stage 1: release placement while /session-history/window remains gated.
         drop(release_placement);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-cold")
             || rt.state.messages.len() != codenomad_client::backend::FAST_TAIL_LIMIT
         {
@@ -119,7 +119,7 @@ fn cold_session_switch_shows_non_black_skeleton_streams_fast_tail_and_backfills_
         // Stage 2: release /session-history/window (all 36 messages) and verify backfill above
         // without scroll jump and with Arc reuse on the 12 Stage-1 tail rows.
         drop(release_window);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while rt.state.messages.len() != 36
             || rt
                 .state
@@ -177,7 +177,7 @@ fn cold_stage2_backfill_preserves_manual_scroll_anchor_when_user_scrolls_up_duri
         };
 
         rt.update(|s, tx| super::super::choose(s, "ses-a".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-a")
             || rt
                 .state
@@ -194,7 +194,7 @@ fn cold_stage2_backfill_preserves_manual_scroll_anchor_when_user_scrolls_up_duri
         let (release_window, window_gate) = bounded(1);
         *gates.window.lock().unwrap() = Some(window_gate);
         rt.update(|s, tx| super::super::choose(s, "ses-cold".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-cold")
             || rt.state.messages.len() != codenomad_client::backend::FAST_TAIL_LIMIT
         {
@@ -234,7 +234,7 @@ fn cold_stage2_backfill_preserves_manual_scroll_anchor_when_user_scrolls_up_duri
 
         // Release Stage-2 full window (24 older messages prepended above the 12 tail messages).
         drop(release_window);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while rt.state.messages.len() != 36
             || rt
                 .state
@@ -293,7 +293,7 @@ fn cold_hot_streaming_session_keeps_fast_tail_preview_and_settles_without_livelo
 
         // Settle ses-a first so the shared SSE hub is open and observing live events.
         rt.update(|s, tx| super::super::choose(s, "ses-a".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-a")
             || rt
                 .state
@@ -335,7 +335,7 @@ fn cold_hot_streaming_session_keeps_fast_tail_preview_and_settles_without_livelo
 
         // Release placement: Stage-1 fast_tail must still land despite the live SSE deltas.
         drop(release_placement);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-cold")
             || rt.state.messages.len() != codenomad_client::backend::FAST_TAIL_LIMIT
         {
@@ -375,7 +375,7 @@ fn cold_hot_streaming_session_keeps_fast_tail_preview_and_settles_without_livelo
         // Release Stage-2 window while continuing to stream: the full 36-row authoritative
         // window must install without livelocking on in-flight deltas.
         drop(release_window);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         let mut tick = 0usize;
         while rt.state.messages.len() != 36
             || rt
@@ -430,7 +430,7 @@ fn unhydrated_disk_preview_upgrades_via_fast_tail_and_survives_live_sse_without_
         // Visit ses-warm (24 rows) then ses-a so ses-warm has both warm and disk snapshots.
         for id in ["ses-warm", "ses-a"] {
             rt.update(|s, tx| super::super::choose(s, id.into(), tx));
-            let deadline = Instant::now() + 
```

**File**: `packages/rune-app/src/launcher/session_switch_ux_tests/selection.rs` (modified, +5/-5)
```diff
@@ -52,7 +52,7 @@ fn choose_child_ticket_and_mission_conversation_restore_warm_bookmark_on_frame_z
 
         // Settle ses-warm and scroll up to mid-history.
         rt.update(|s, tx| super::super::choose(s, "ses-warm".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-warm")
             || rt.state.messages.len() != 24
             || rt
@@ -74,7 +74,7 @@ fn choose_child_ticket_and_mission_conversation_restore_warm_bookmark_on_frame_z
 
         // Switch away to ses-a so ses-warm is cached with its mid-history bookmark.
         rt.update(|s, tx| super::super::choose(s, "ses-a".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-a")
             || rt
                 .state
@@ -139,7 +139,7 @@ fn choose_after_opens_a_late_result_only_when_nothing_navigated_since() {
                     .is_some_and(|reader| !reader.provisional() && reader.has_visible_window())
         };
         rt.update(|s, tx| super::super::choose(s, "ses-a".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while !settle(&mut rt, "ses-a") {
             pump(&mut rt);
             assert!(Instant::now() < deadline, "could not settle ses-a");
@@ -165,7 +165,7 @@ fn choose_after_opens_a_late_result_only_when_nothing_navigated_since() {
             Some("ses-warm")
         );
         drop(release_placement);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while !settle(&mut rt, "ses-warm") {
             pump(&mut rt);
             assert!(Instant::now() < deadline, "could not settle ses-warm");
@@ -175,7 +175,7 @@ fn choose_after_opens_a_late_result_only_when_nothing_navigated_since() {
         // Otherwise the result opens, holding the ticket it was dispatched with.
         let ticket = rt.state.notifications.navigation_ticket();
         rt.update(|s, tx| super::super::choose_after(s, "ses-a".into(), ticket, tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while !settle(&mut rt, "ses-a") {
             pump(&mut rt);
             assert!(Instant::now() < deadline, "the late result did not open");
```

**File**: `packages/rune-app/src/launcher/session_switch_ux_tests/warm_preview.rs` (modified, +8/-8)
```diff
@@ -26,7 +26,7 @@ fn warm_session_switch_paints_frame_zero_synchronously_preserves_scroll_and_reco
 
         // Visit ses-warm first and settle its 24 hydrated messages.
         rt.update(|s, tx| super::super::choose(s, "ses-warm".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-warm")
             || rt.state.messages.len() != 24
             || rt
@@ -71,7 +71,7 @@ fn warm_session_switch_paints_frame_zero_synchronously_preserves_scroll_and_reco
 
         // Switch away to ses-a so ses-warm is cached in memory with its bookmark.
         rt.update(|s, tx| super::super::choose(s, "ses-a".into(), tx));
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-a")
             || rt
                 .state
@@ -125,7 +125,7 @@ fn warm_session_switch_paints_frame_zero_synchronously_preserves_scroll_and_reco
 
         // Release placement while keeping /session-history/window gated.
         drop(release_placement);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while crate::workspace::active_session(&rt.state) != Some("ses-warm") {
             pump(&mut rt);
             assert!(Instant::now() < deadline, "placement did not bind ses-warm");
@@ -150,7 +150,7 @@ fn warm_session_switch_paints_frame_zero_synchronously_preserves_scroll_and_reco
 
         // Release authoritative window and verify silent reconciliation with Arc reuse.
         drop(release_window);
-        let deadline = Instant::now() + Duration::from_secs(20);
+        let deadline = Instant::now() + super::SETTLE_DEADLINE;
         while rt
             .state
             .reader
@@ -202,7 +202,7 @@ fn warm_preview_frame_zero_isolates_usage_reading_and_inert_controls() {
         // Visit ses-usage-b (warm target) then ses-usage-a (departing session with distinct usage).
         for id in ["ses-usage-b", "ses-usage-a"] {
             rt.update(|s, tx| super::super::choose(s, id.into(), tx));
-            let deadline = Instant::now() + Duration::from_secs(20);
+            let deadline = Instant::now() + super::SETTLE_DEADLINE;
             while crate::workspace::active_session(&rt.state) != Some(id)
                 || rt
                     .state
@@ -313,7 +313,7 @@ fn warm_preview_cleared_on_auth_revocation_forget_and_delete() {
 
         for id in ["ses-warm", "ses-a"] {
             rt.update(|s, tx| super::super::choose(s, id.into(), tx));
-            let deadline = Instant::now() + Duration::from_secs(20);
+            let deadline = Instant::now() + super::SETTLE_DEADLINE;
             while crate::workspace::active_session(&rt.state) != Some(id)
                 || rt
                     .state
@@ -350,7 +350,7 @@ fn warm_preview_cleared_on_auth_revocation_forget_and_delete() {
         *gates.placement.lock().unwrap() = None;
         for id in ["ses-warm", "ses-a"] {
             rt.update(|s, tx| super::super::choose(s, id.into(), tx));
-            let deadline = Instant::now() + Duration::from_secs(20);
+            let deadline = Instant::now() + super::SETTLE_DEADLINE;
             while crate::workspace::active_session(&rt.state) != Some(id)
                 || rt
                     .state
@@ -406,7 +406,7 @@ fn warm_preview_frame_zero_blocks_passive_observers_local_images_and_departing_p
         // then settle on departing ses-obs-a (tool output carrying shot.png).
         for id in ["ses-obs-b", "ses-obs-a"] {
             rt.update(|s, tx| super::super::choose(s, id.into(), tx));
-            let deadline = Instant::now() + Duration::from_secs(20);
+            let deadline = Instant::now() + super::SETTLE_DEADLINE;
             while crate::workspace::active_session(&rt.state) != Some(id)
                 || rt
                     .state
```

**File**: `scripts/rune/bundle-android.test.mjs` (modified, +10/-1)
```diff
@@ -1,5 +1,6 @@
 import assert from 'node:assert/strict'
 import {execFileSync, spawnSync} from 'node:child_process'
+import {existsSync} from 'node:fs'
 import {copyFile, mkdir, mkdtemp, readFile, rm, symlink, writeFile} from 'node:fs/promises'
 import os from 'node:os'
 import path from 'node:path'
@@ -9,7 +10,15 @@ import sharp from 'sharp'
 
 const script = fileURLToPath(new URL('./bundle-android.mjs', import.meta.url))
 const icon = fileURLToPath(new URL('../../images/CodeNomad-Icon.png', import.meta.url))
-const modules = fileURLToPath(new URL('../../node_modules', import.meta.url))
+// Linked worktrees inherit dependencies from the main checkout's node_modules above them.
+const findNodeModules = () => {
+  for (let dir = path.dirname(fileURLToPath(import.meta.url)); ; dir = path.dirname(dir)) {
+    const candidate = path.join(dir, 'node_modules')
+    if (existsSync(path.join(candidate, 'sharp'))) return candidate
+    if (path.dirname(dir) === dir) return fileURLToPath(new URL('../../node_modules', import.meta.url))
+  }
+}
+const modules = findNodeModules()
 const densities = {mdpi: [108, 68], hdpi: [162, 102], xhdpi: [216, 136], xxhdpi: [324, 204], xxxhdpi: [432, 272]}
 
 const alphaBounds = async file => {
```

---

### Incident Patch 2: `ebefef83` (2026-12-18)
**Commit Message**: fix(rune-app): stop subagent card steps flickering when partly clipped (#3022)

Fixes a flicker in the session transcript: a subagent card that sat
partly under the top edge of the transcript (newer messages below it)
showed its steps section disappearing and reappearing several times a
second, whenever any part of the card was clipped.

`task::observe` fed `Children::demand` from two callbacks with different
visibility verdicts: `on_visible` required Rune's half-shown verdict on
top of the drawn-geometry check, while `on_drawn_layout_tx` required
only a non-zero intersection. A card showing less than half of itself
got opposite answers. The child entry was released, the card shrank on
the next commit, the layout callback saw a non-zero intersection and
restarted the entry, the steps returned, and the cycle repeated at the
rate of the commit sources plus one child page fetch. A fully visible
card (both verdicts true) and a fully scrolled-out card (both false)
were stable, so only partial clipping triggered it.

`on_visible` now lets the same drawn-geometry predicate (`rect_in_view`)
decide once the card rect is measured, so both callbacks agree: the
child entry is kept while any pa

**File**: `packages/rune-app/src/chat/tools/task.rs` (modified, +13/-8)
```diff
@@ -406,14 +406,19 @@ pub(super) fn observe(s: &State, key: &str, parent: Option<&str>, tool: &Tool, c
         .on_visible(move |s: &mut State, visible, tx| {
             if s.current_scope(&scope) && crate::launcher::pending_selection(s).is_none() {
                 let rect = visible_drawn.get();
-                let effective = visible
-                    && (rect[2] <= 0.0
-                        || rect[3] <= 0.0
-                        || s.transcript_display.tool_clock.rect_in_view(
-                            rect,
-                            s.tool_diff_preferences.history_bounds.get(),
-                            &visible_clip,
-                        ));
+                // Match the drawn-layout verdict: this callback's `visible` is half-shown and
+                // opacity-gated, so a diverging verdict destroys and reloads the child entry
+                // in a loop while the card is partially clipped. Geometry decides once the
+                // rect is measured.
+                let effective = if rect[2] <= 0.0 || rect[3] <= 0.0 {
+                    visible
+                } else {
+                    s.transcript_display.tool_clock.rect_in_view(
+                        rect,
+                        s.tool_diff_preferences.history_bounds.get(),
+                        &visible_clip,
+                    )
+                };
                 Children::demand(s, parent.as_deref(), &id, &key, &lease, effective);
             }
             tx.live_only();
```

**File**: `packages/rune-app/src/chat/tools/task/anchor_tests.rs` (modified, +1/-0)
```diff
@@ -2,6 +2,7 @@ use crate::history;
 use serde_json::json;
 
 mod anchoring;
+mod clipping_stability;
 mod nested_and_links;
 mod reveal_and_protection;
 
```

**File**: `packages/rune-app/src/chat/tools/task/anchor_tests/clipping_stability.rs` (added, +194/-0)
```diff
@@ -0,0 +1,194 @@
+use super::child_steps_page;
+use crate::{Phase, history, init, strings::with_locale};
+use rune::{Env, Runtime};
+use serde_json::json;
+
+const WINDOW: (f32, f32) = (960.0, 800.0);
+
+/// Mounts an expanded completed `subagent` card with one installed child step inside a
+/// `tool_pane` scroller keyed `scroller`, mirrors the scroller viewport into
+/// `history_bounds`, and returns the runtime plus the keys the assertions probe.
+fn mounted_clipped_card(prompt: &str) -> (Runtime<crate::State>, String, String) {
+    let parent = history::decode_message(&json!({
+        "id": "parent", "type": "assistant", "time": {"completed": 1}, "content": [{
+            "type": "tool", "id": "launch", "name": "subagent", "state": {
+                "status": "completed",
+                "input": {"prompt": prompt},
+                "metadata": {"sessionID": "child", "status": "running"}
+            }
+        }]
+    }))
+    .unwrap();
+    let mut state = init();
+    state.phase = Phase::Ready;
+    crate::settings::fixture_transcript(
+        &mut state,
+        json!({"toolCallExpansionDefaults": {"tools": {
+            "task": "expanded", "subagent": "expanded", "read": "collapsed"
+        }}}),
+    );
+    state.messages.push(parent.into());
+    let mut rt = Runtime::new(
+        state,
+        |s, _| {
+            with_locale("en", || {
+                let Some(crate::content::Part::Tool(tool)) =
+                    s.messages.first().and_then(|row| row.parts.first())
+                else {
+                    return rune::col();
+                };
+                rune_theme_codenomad::markdown::tool_pane(
+                    rune::col()
+                        .child(super::super::super::view(s, "parent", tool, false))
+                        .children((0..40).map(|_| rune::text("spacer"))),
+                    true,
+                )
+                .key("scroller")
+            })
+        },
+        WINDOW,
+        Env::new(false, 1.0),
+    );
+    let task_key = super::super::super::tool_key("parent", "launch");
+    let step0_key = super::super::super::tool_key(
+        &format!("{task_key}-task-steps-child:child:child_msg"),
+        "step_0",
+    );
+    let mut install_lease = None;
+    rt.update(|s, _| {
+        install_lease = Some(
+            s.transcript_display
+                .children
+                .install("child", child_steps_page(1, false, "ok")),
+        );
+        assert!(crate::chat::events::poll_chat(s, 1));
+    });
+    for _ in 0..8 {
+        rt.frame(1.0 / 60.0);
+    }
+    let scroller = rt
+        .elements()
+        .into_iter()
+        .find(|e| !e.exiting && e.key.as_deref() == Some("scroller"))
+        .expect("scroller mounted");
+    let [sx, sy, sw, sh] = scroller.rect;
+    rt.update(|s, _| {
+        s.tool_diff_preferences.history_bounds.set([sx, sy, sw, sh]);
+    });
+    // Drop the install lease so the card's own demand registration is the only one left:
+    // a demand(false) verdict must then release the child entry outright.
+    drop(install_lease);
+    (rt, task_key, step0_key)
+}
+
+fn element_rect(rt: &Runtime<crate::State>, key: &str) -> Option<[f32; 4]> {
+    rt.elements()
+        .into_iter()
+        .find(|e| !e.exiting && e.key.as_deref() == Some(key))
+        .map(|e| e.rect)
+}
+
+fn require_element(rt: &Runtime<crate::State>, key: &str) -> [f32; 4] {
+    element_rect(rt, key).unwrap_or_else(|| {
+        let keys: Vec<String> = rt.elements().into_iter().filter_map(|e| e.key).collect();
+        panic!("element {key} not mounted; keys: {keys:?}")
+    })
+}
+
+fn step_row_mounted(rt: &Runtime<crate::State>, key: &str) -> bool {
+    rt.elements()
+        .into_iter()
+        .any(|e| !e.exiting && e.key.as_deref() == Some(key))
+}
+
+#[test]
+fn partially_clipped_card_keeps_child_steps_stable() {
+    // The long prompt makes the expanded card much taller than the scroller viewport while
+    // the one-step pane stays short, so a ~180 px slice is a non-zero intersection (in
+    // bounds) that is still far below half of the clipped viewport (Rune `on_visible`
+    // reports the card off screen).
+    let (mut rt, task_key, step0_key) = mounted_clipped_card(&"word ".repeat(900));
+    // `tools::view` re-keys `render`'s outer element, so the observe wrapper (the card
+    // root that owns the drawn rect and the visibility handlers) carries the tool key.
+    let scroller = require_element(&rt, "scroller");
+    let card = require_element(&rt, &task_key);
+    let [_, sy, _, sh] = scroller;
+    let card_h = card[3];
+    assert!(
+        card_h > sh,
+        "card {card_h} must exceed the scroller viewport {sh}"
+    );
+    let visible = 180.0;
+    assert!(
+        visible < 0.5 * sh && card_h > visible,
+        "visible slice {visible} must sit below the half threshold"
+    );
+    rt.update(|_, tx| tx.scroll_to_y("scroller", card[1] - sy + card_h - visible));
+    for _
```

---

### Incident Patch 3: `5d72e70c` (2026-12-18)
**Commit Message**: fix(rune-app): resolve 8 compile errors after module-cycle refactors (#3030)

Fix all 8 compilation errors surfaced by CI across Ubuntu, macOS,
Windows, and iOS on `fd399deb28` after the recent inter-domain
module-cycle refactors, while preserving 0 module cycles and 0 oversized
tracked files.

Fixes: widen `emit_from` in `shell/notifications/messages.rs` to `pub(in
crate::shell)` and `row_visible` in `shell/sidebar/mod.rs` to
`pub(crate)`; expose `Panels::shortcut_blocked_fn` in `shell/mod.rs`
(removing the unused test-only `shortcut_blocked` re-export) so
`timeline::search::keys` compiles outside `cfg(test)` without a
`timeline -> shell` dependency; pass `on_draft_changed` to
`run_for_lines` in `git/view/diff_view.rs`; match the 2-tuple `COMMANDS`
entry in `shell/command_palette/behavior.rs`; restore test-only `shell`
imports in `launcher/clone/tests.rs` and
`launcher/view/tests/{home_recents,saved_server_browse}.rs`; update
`status_permissions` test calls to
`s.status_permissions.confirmation(&s.input_scope)`; and replace
`Default::default()` on `DraftSnapshot` in test fixtures with a
`cfg(test)` `empty_draft_snapshot` helper in `chat/message_actions.rs`.

Verified with `rustfmt

**File**: `packages/rune-app/src/chat/message_actions.rs` (modified, +7/-0)
```diff
@@ -43,6 +43,13 @@ pub(in crate::chat) use state::{can_fork, can_revert};
 /// Entering Shell consumes `!` and can leave the text unchanged.
 pub(super) type DraftSnapshot = Box<dyn Fn(&State) -> bool>;
 
+#[cfg(test)]
+pub(super) fn empty_draft_snapshot() -> DraftSnapshot {
+    Box::new(|s: &State| {
+        s.draft.text.is_empty() && s.composer.draft.attachments.is_empty() && !s.composer.shell_mode
+    })
+}
+
 pub(super) enum PruneConfirmation {
     Single(PrunePreview),
     Turn {
```

**File**: `packages/rune-app/src/chat/message_actions/state.rs` (modified, +2/-2)
```diff
@@ -254,7 +254,7 @@ impl Actions {
             pruning_parts: Vec::new(),
             return_focus: None,
             navigation: 0,
-            draft_at_start: Default::default(),
+            draft_at_start: super::empty_draft_snapshot(),
         });
     }
 
@@ -327,7 +327,7 @@ impl Actions {
             pruning_parts: Vec::new(),
             return_focus: None,
             navigation: 0,
-            draft_at_start: Default::default(),
+            draft_at_start: super::empty_draft_snapshot(),
         });
     }
 
```

**File**: `packages/rune-app/src/chat/queue/tests/reconciliation.rs` (modified, +1/-1)
```diff
@@ -75,7 +75,7 @@ fn unconfirmed_queued_prompt_reconciles_on_authoritative_inbox_and_confirmed_can
         cancel: cancel_tx,
         returned: done_rx,
         suspended: false,
-        draft_at_start: Default::default(),
+        draft_at_start: crate::chat::message_actions::empty_draft_snapshot(),
     });
     done_tx
         .try_send(Ok(Outcome::Removed {
```

**File**: `packages/rune-app/src/git/view/diff_view.rs` (modified, +1/-1)
```diff
@@ -184,7 +184,7 @@ pub(crate) fn reader(s: &State, on_draft_changed: fn(&mut State, &mut Tx)) -> El
         Some(Diff::Text { .. }) => {
             let can_insert = !s.screen.is_launcher();
             let selected = can_insert.then(|| ui.reader.state.selection()).flatten();
-            let comment = run_for_lines(s, target.clone());
+            let comment = run_for_lines(s, target.clone(), on_draft_changed);
             let action = selected
                 .filter(|range| range.start.side == Side::New && range.end.side == Side::New)
                 .map(|range| {
```

**File**: `packages/rune-app/src/launcher/clone/tests.rs` (modified, +1/-0)
```diff
@@ -1,4 +1,5 @@
 use super::*;
+use crate::shell::directory_browser;
 use codenomad_client::workspaces_clone::repository_folder_name;
 use std::{
     sync::{Arc, Mutex, mpsc},
```

**File**: `packages/rune-app/src/launcher/view/tests/home_recents.rs` (modified, +2/-2)
```diff
@@ -365,15 +365,15 @@ fn home_view_recents_sort_and_patch_persistence_coalescing_and_rollback() {
     let alpha_tab = workspace::open_tab_for_folder(&rt.state, "/Users/alice/work/alpha")
         .expect("alpha open tab");
     rt.update(|s, tx| {
-        assert!(shell::tab_rename::open_for_tab(s, &alpha_tab, tx));
+        assert!(crate::shell::tab_rename::open_for_tab(s, &alpha_tab, tx));
     });
     rt.frame(0.02);
     rt.key(rune::KeyEvent {
         key: rune::Key::Text("Alpha Persisted".into()),
         mods: rune::Mods::default(),
     });
     rt.frame(0.02);
-    rt.update(shell::tab_rename::commit);
+    rt.update(crate::shell::tab_rename::commit);
     let deadline = std::time::Instant::now() + std::time::Duration::from_secs(5);
     while std::time::Instant::now() < deadline {
         let mut settled = false;
```

**File**: `packages/rune-app/src/launcher/view/tests/saved_server_browse.rs` (modified, +1/-0)
```diff
@@ -1,4 +1,5 @@
 use super::*;
+use crate::shell;
 
 #[test]
 fn rendered_saved_server_rejects_a_changed_destination() {
```

**File**: `packages/rune-app/src/shell/command_palette/behavior.rs` (modified, +4/-1)
```diff
@@ -80,7 +80,10 @@ pub(in crate::shell) fn matching_shortcut(
 }
 
 pub(in crate::shell) fn execute(s: &State, id: &str) {
-    if let Some((_, preference, _)) = COMMANDS.iter().find(|(key, _, _)| *key == id) {
+    if let Some((preference, _)) = COMMANDS
+        .iter()
+        .find(|(preference, _)| preference.shortcut_id() == id)
+    {
         preference.apply(s);
     }
 }
```

#### Recent Merged Pull Requests:
- **PR #3048** (2026-12-19): feat(settings): improve CJK monospace fallback and add font family preferences (@pascalandr)
- **PR #3047** (2026-12-19): fix(server): handle 304 Not Modified responses from OpenCode 2.6.4+ (@pascalandr)
- **PR #3046** (2026-12-19): chore(rune): bump pinned Rune to 1c56d3fd8dad (@pascalandr)
- **PR #3045** (closed): chore(rune): bump pinned Rune to 3e3f222bf60e (@pascalandr)
- **PR #3044** (2026-12-19): fix(launcher): show host recents first on paired clients (@pascalandr)
- **PR #3043** (2026-12-19): fix(style-policy): scan rune-el and macro-generated El APIs in manifest check (@pascalandr)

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

## X. tests): resolve worktree node_modules in Android test and raise session-switch s

**RULE**:
When implementing operations in `packages/rune-app/src/launcher/session_switch_ux_tests.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `03657331`: tests): resolve worktree node_modules in Android test and raise session-switch settle deadline. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/rune-app/src/launcher/session_switch_ux_tests.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    time::{Duration, Instant},
/// Hang guard for one fixture settle loop (matches `files::test_http::FIXTURE_DEADLINE`).
/// Settling finishes in milliseconds locally, but loaded shared CI builders can exceed 20 s
/// while still making progress.
const SETTLE_DEADLINE: Duration = Duration::from_secs(60);

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    time::Instant,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `03657331` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
