# Domain G — Architecture Intelligence: Architecture Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T01:35:05.428Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T01:35:05.428Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `b89e94af`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T01:34:33.561Z  
> **Learning ID**: `learn-github-crosspaste-crosspaste-desktop`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): CrossPaste/crosspaste-desktop

> **Canonical Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T01:34:33.549Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2824 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/linux/src/controllers/lifecycle.rs`
```
//! Off-UI-thread lifecycle controller for [`crosspaste_ui_core::AppHost`].
//!
//! Starts `AppHost` on a dedicated worker thread so the GTK main loop never blocks during
//! bootstrap, handles `AlreadyRunning` and fatal startup errors cleanly, and guarantees
//! synchronous shutdown on quit — including waiting for any in-flight startup to finish and
//! clean up — so `app.lock` and services always shut down cleanly before process exit.

use std::sync::{Arc, Mutex};
use std::thread::JoinHandle;

use crosspaste_ui_core::{AppHost, SyncStatus, UiError};
use tracing::{error, info, warn};

/// High-level host lifecycle state presented to the GTK shell.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum HostLifecycleState {
    Idle,
    Starting,
    Running {
        sync_status: SyncStatus,
        app_instance_id: String,
    },
    AlreadyRunning {
        running_pid: Option<String>,
    },
    Failed(String),
    Stopped,
}

/// Minimal host trait so [`AppLifecycleController`] can be unit-tested without touching disk.
pub trait LifecycleHost: Send + Sync + 'static {
    fn sync_status(&self) -> SyncStatus;
    fn app_instance_id(&self) -> String;
    fn is_running(&self) -> bool;
    fn shutdown(&self);
}

impl LifecycleHost for AppHost {
    fn sync_status(&self) -> SyncStatus {
        AppHost::sync_status(self)
    }

    fn app_instance_id(&self) -> String {
        AppHost::app_instance_id(self).to_owned()
    }

    fn is_running(&self) -> bool {
        AppHost::is_running(self)
    }

    fn shutdown(&self) {
        AppHost::shutdown(self);
    }
}

struct ControllerState<H> {
    host: Option<Arc<H>>,
    start_thread: Option<JoinHandle<()>>,
    is_starting: bool,
    did_shutdown: bool,
}

/// Coordinates startup and shutdown of the CrossPaste service host.
pub struct AppLifecycleController<H: LifecycleHost = AppHost> {
    state: Arc<Mutex<ControllerState<H>>>,
}

impl<H: LifecycleHost> Default for AppLifecycleController<H> {
    fn default() -> Self {
        Self::new()
    }
}

impl<H: LifecycleHost> AppLifecycleController<H> {
    pub fn new() -> Self {
        Self {
            state: Arc::new(Mutex::new(ControllerState {
                host: None,
                start_thread: None,
                is_starting: false,
                did_shutdown: false,
            })),
        }
    }

    pub fn active_host(&self) -> Option<Arc<H>> {
        self.state
            .lock()
            .unwrap_or_else(|poisoned| poisoned.into_inner())
            .host
            .clone()
    }

    pub fn is_host_running(&self) -> bool {
        self.active_host().is_some_and(|host| host.is_running())
    }

    /// Shuts down and discards any existing (including already-stopped) host instance and starts a
    /// fresh host on a background worker thread, unless the controller has already been permanently
    /// shut down for application exit. Used to recover cleanly after a failed storage migration
    /// stopped the previous `AppHost`.
    pub fn restart_with<F, C>(&self, host_factory: F, on_state: C)
    where
        F: FnOnce() -> Result<Arc<H>, UiError> + Send + 'static,
        C: Fn(HostLifecycleState) + Send + Sync + 'static,
    {
        let (old_host, old_thread) = {
            let mut guard = self
                .state
                .lock()
                .unwrap_or_else(|poisoned| poisoned.into_inner());
            if guard.did_shutdown || guard.is_starting {
                return;
            }
            (guard.host.take(), guard.start_thread.take())
        };

        if let Some(host) = old_host {
            host.shutdown();
        }
        if let Some(handle) = old_thread
            && handle.thread().id() != std::thread::current().id()
        {
            let _ = handle.join();
        }

        self.start_with(host_factory, on_state);
    }

    /// Starts the host on a background thread and reports state transitions via `on_state`.
    ///
    /// If [`Self::shutdown_synchronously`] is called while startup is still in flight, the newly
    /// started host is immediately shut down and discarded, and `shutdown_synchronously` waits for
    /// this worker to complete before returning.
    pub fn start_with<F, C>(&self, host_factory: F, on_state: C)
    where
        F: FnOnce() -> Result<Arc<H>, UiError> + Send + 'static,
        C: Fn(HostLifecycleState) + Send + Sync + 'static,
    {
        {
            let mut guard = self
                .state
                .lock()
                .unwrap_or_else(|poisoned| poisoned.into_inner());
            if guard.did_shutdown || guard.is_starting || guard.host.is_some() {
                return;
            }
            guard.is_starting = true;
        }

        on_state(HostLifecycleState::Starting);

        let state = self.state.clone();
        let handle = std::thread::Builder::new()
            .name("crosspaste-host-start".into())
            .spawn(move || match host_factory() {
                Ok(started) => {
                    let sync_status = started.sync_status();
                    let app_instance_id = started.app_instance_id();
                    let should_discard = {
                        let mut guard = state
                            .lock()
                            .unwrap_or_else(|poisoned| poisoned.into_inner());
                        guard.is_starting = false;
                        if guard.did_shutdown {
                            true
                        } else {
                            guard.host = Some(started.clone());
                            false
                        }
                    };

                    if should_discard {
                        info!(
                            "Discarding newly started host because shutdown was already requested"
                        );
                        started.shutdown();
                        on_state(HostLifecycleState::Stopped);
                    } else {
                        info!(
                            app_instance_id = %app_instance_id,
                            ?sync_status,
                            "Linux host lifecycle transitioned to Running"
                        );
                        on_state(HostLifecycleState::Running {
                            sync_status,
                            app_instance_id,
                        });
                    }
                }
                Err(UiError::AlreadyRunning { running_pid }) => {
                    warn!(
                        ?running_pid,
                        "Another CrossPaste instance is already running"
                    );
                    state
                        .lock()
                        .unwrap_or_else(|poisoned| poisoned.into_inner())
                        .is_starting = false;
                    on_state(HostLifecycleState::AlreadyRunning { running_pid });
                }
                Err(err) => {
                    error!(error = %err, "Linux host startup failed");
                    state
                        .lock()
                        .unwrap_or_else(|poisoned| poisoned.into_inner())
                        .is_starting = false;
                    on_state(HostLifecycleState::Failed(err.to_string()));
                }
            })
            .expect("failed to spawn CrossPaste host startup thread");

        let mut guard = self
            .state
            .lock()
            .unwrap_or_else(|poisoned| poisoned.into_inner());
        guard.start_thread = Some(handle);
    }

    /// Synchronously shuts down the active host (and waits for any in-flight startup worker to
    /// finish and clean up) so services and `app.lock` are always released before exit.
    /// Safe to call more than once.
    pub fn shutdown_synchronously(&self) {
        let (host_to_stop, start_thread) = {
            let mut guard = self
                .state
                .lock()
                .unwrap_or_else(|poisoned| poisoned.into_inner());
            guard.did_shutdown = true;
            (guard.host.take(), guard.start_thread.take())
        };

        if let Some(host) = host_to_stop {
            host.shutdown();
        }

        if let Some(handle) = start_thread
            && handle.thread().id() != std::thread::current().id()
        {
            let _ = handle.join();
        }

        // In case the startup worker stored a host right before seeing `did_shutdown`.
        let leftover = self
            .state
            .lock()
            .unwrap_or_else(|poisoned| poisoned.into_inner())
            .host
            .take();
        if let Some(host) = leftover {
            host.shutdown();
        }
    }
}

impl AppLifecycleController<AppHost> {
    pub fn start<C>(&self, on_state: C)
    where
        C: Fn(HostLifecycleState) + Send + Sync + 'static,
    {
        self.start_with(|| AppHost::start().map(Arc::new), on_state);
    }

    pub fn restart<C>(&self, on_state: C)
    where
        C: Fn(HostLifecycleState) + Send + Sync + 'static,
    {
        self.restart_with(|| AppHost::start().map(Arc::new), on_state);
    }
}

impl<H: LifecycleHost> Drop for AppLifecycleController<H> {
    fn drop(&mut self) {
        self.shutdown_synchronously();
    }
}

#[cfg(test)]
mod tests {
    use std::sync::atomic::{AtomicBool, Ordering};
    use std::sync::{Condvar, Mutex};
    use std::time::{Duration, Instant};

    use super::*;

    struct FakeHost {
        sync_status: SyncStatus,
        instance_id: String,
        shutdown_called: AtomicBool,
    }

    impl LifecycleHost for FakeHost {
        fn sync_status(&self) -> SyncStatus {
            self.sync_status.clone()
        }

        fn app_instance_id(&self) -> String {
            self.instance_id.clone()
        }

        fn is_running(&self) -> bool {
            !self.shutdown_called.load(Ordering::SeqCst)
        }

        fn shutdown(&self) {
            self.shutdown_cal
```

### Core Architecture Module: `apps/linux/src/ui/main_window/lifecycle.rs`
```
//! Main Window route navigation, visibility lifecycle, storage/notification timers,
//! search-height live preview, and Pairing v3 acceptance session timers.

use std::rc::Rc;
use std::time::Duration;

use crosspaste_ui_core::{NotificationCenterSnapshot, SettingsPatch, SettingsSnapshot};
use gtk4::glib;
use gtk4::prelude::*;

use super::*;

impl MainWindowController {
    // ========================================================================
    // Lifecycle & External Coordination
    // ========================================================================

    pub fn detach_subscriptions(&self) {
        self.on_window_hidden();
    }

    /// Shows the Main Window at `route` (clearing stack if `clear_stack`).
    pub fn show_route(
        self: &Rc<Self>,
        route: MainWindowRoute,
        trigger: MainWindowTrigger,
        activation_token: Option<String>,
    ) {
        let usable_h = active_monitor_usable_height(self.display_server);
        let (win_w, win_h) = MainWindowMetrics::clamped_logical_size(usable_h);
        self.window.set_default_size(win_w, win_h);
        self.window.set_size_request(win_w, win_h);

        let prev_route = self.router.borrow().current_route();
        self.router
            .borrow_mut()
            .navigate_and_clear_stack(route, None);
        self.on_route_changed(prev_route, route, trigger);

        if let Some(token) = activation_token {
            self.window.set_startup_id(&token);
        }
        self.window.set_visible(true);
        self.window.present();
        if self.always_on_top.get() {
            self.apply_x11_always_on_top();
        }
    }

    /// Brings the Main Window to the foreground on its current route without switching pages
    /// or re-arming local pairing acceptance (1:1 with macOS `show(route: nil, trigger: .system)`
    /// and Windows `OpenManagementWindow(route: null, trigger: MainWindowTrigger.System)`).
    pub fn present_current_route_for_system_wake(self: &Rc<Self>) {
        let was_visible = self.window.is_visible();
        if !was_visible {
            let usable_h = active_monitor_usable_height(self.display_server);
            let (win_w, win_h) = MainWindowMetrics::clamped_logical_size(usable_h);
            self.window.set_default_size(win_w, win_h);
            self.window.set_size_request(win_w, win_h);
        }

        if !was_visible && self.router.borrow().current_route() == MainWindowRoute::PairingCode {
            self.start_pairing_code_session(MainWindowTrigger::System);
        }

        if !self.has_rendered_ui.get() {
            self.render_all();
        }
        self.window.set_visible(true);
        self.window.present();
        if self.always_on_top.get() {
            self.apply_x11_always_on_top();
        }
    }

    pub fn navigate(self: &Rc<Self>, route: MainWindowRoute, parameter: Option<String>) {
        let prev = self.router.borrow().current_route();
        if self.router.borrow_mut().navigate(route, parameter) {
            self.on_route_changed(prev, route, MainWindowTrigger::User);
        }
    }

    pub fn navigate_and_clear_stack(
        self: &Rc<Self>,
        route: MainWindowRoute,
        parameter: Option<String>,
    ) {
        let prev = self.router.borrow().current_route();
        if self
            .router
            .borrow_mut()
            .navigate_and_clear_stack(route, parameter)
        {
            self.on_route_changed(prev, route, MainWindowTrigger::User);
        }
    }

    pub fn navigate_back(self: &Rc<Self>) {
        let prev = self.router.borrow().current_route();
        if self.router.borrow_mut().navigate_back() {
            let next = self.router.borrow().current_route();
            self.on_route_changed(prev, next, MainWindowTrigger::User);
        }
    }

    pub(super) fn on_route_changed(
        self: &Rc<Self>,
        prev: MainWindowRoute,
        next: MainWindowRoute,
        trigger: MainWindowTrigger,
    ) {
        // Leaving Appearance page cancels any active Search Window height preview.
        if prev == MainWindowRoute::AppearanceSettings
            && next != MainWindowRoute::AppearanceSettings
        {
            self.end_search_height_preview();
        }

        // Entering Devices refreshes all devices (1:1 Kotlin `DevicesContentView.kt`).
        if next == MainWindowRoute::Devices {
            self.spawn_refresh_all_devices();
        }

        // Entering/leaving PairingCode manages QR rotation & local Pairing v3 acceptance window.
        if prev == MainWindowRoute::PairingCode && next != MainWindowRoute::PairingCode {
            self.stop_pairing_code_session();
        }
        if next == MainWindowRoute::PairingCode {
            self.start_pairing_code_session(trigger);
        }

        // Entering/leaving StorageSettings manages 5s statistics refresh (matches Kotlin/macOS/Windows).
        if prev == MainWindowRoute::StorageSettings && next != MainWindowRoute::StorageSettings {
            self.stop_storage_stats_refresh();
        }
        if next == MainWindowRoute::StorageSettings {
            self.spawn_load_storage_stats();
            self.start_storage_stats_refresh();
        }

        // Entering SourceControl refreshes distinct paste sources.
        if next == MainWindowRoute::SourceControl {
            self.spawn_load_distinct_sources();
        }

        // Entering CliTool probes CLI availability off-thread.
        if next == MainWindowRoute::CliTool {
            self.spawn_inspect_cli_tool();
        }

        // Entering OcrSettings probes local Tesseract binary & language packs off-thread.
        if next == MainWindowRoute::OcrSettings {
            self.spawn_probe_ocr();
        }

        // Entering Plugins refreshes installed plugins off-thread (matches macOS/Windows parity).
        if next == MainWindowRoute::Plugins {
            self.spawn_reload_plugins();
        }

        // Entering ChangeLog clears the unread badge by recording current app version.
        if next == MainWindowRoute::ChangeLog {
            self.mark_changelog_seen();
        }

        // Entering ExportData seeds default max file size limit once from settings.
        if next == MainWindowRoute::ExportData
            && let Some(limit) = self
                .stores
                .settings
                .borrow()
                .snapshot()
                .map(|s| s.max_sync_file_size_mib)
        {
            self.stores
                .storage
                .borrow_mut()
                .export_state_mut()
                .sync_default_limit_if_unset(limit);
        }

        // Leaving McpSettings discards any queued copy-after-save action.
        if prev == MainWindowRoute::McpSettings && next != MainWindowRoute::McpSettings {
            self.stores
                .settings
                .borrow_mut()
                .set_pending_mcp_copy(false);
        }

        // Leaving Share cancels any pending delayed share action (1:1 macOS/Windows).
        if prev == MainWindowRoute::Share && next != MainWindowRoute::Share {
            self.cancel_pending_share_action();
        }

        // Entering/leaving NotificationCenter manages async load + relative-time timer.
        if prev == MainWindowRoute::NotificationCenter
            && next != MainWindowRoute::NotificationCenter
        {
            self.stop_notification_time_refresh();
        }
        if next == MainWindowRoute::NotificationCenter {
            self.spawn_load_saved_notifications();
            self.reschedule_notification_time_refresh();
        }

        self.render_all();
    }

    pub(super) fn on_window_hidden(&self) {
        self.stop_pairing_code_session();
        self.stop_storage_stats_refresh();
        self.stop_notification_time_refresh();
        self.stores
            .settings
            .borrow_mut()
            .set_pending_mcp_copy(false);
        self.cancel_pending_share_action();
        self.end_search_height_preview();
        if self.active_app_modal.borrow_mut().take().is_some() {
            self.run_app_modal_cleanup();
            self.active_set_shortcut_modal.borrow_mut().take();
            self.rendered_app_modal_seq.set(None);
            if self.active_pairing_modal.borrow().is_none()
                && self.active_devices_dialog.borrow().is_none()
            {
                clear_box(&self.devices_modal_host);
                self.devices_modal_open.set(false);
                self.devices_modal_host.set_visible(false);
                self.main_row.set_can_focus(true);
                self.main_row.set_can_target(true);
            }
        }
    }

    /// Returns true when the Main Window is hidden and has no mounted page UI, so background
    /// store events skip building GTK widget trees until the window is presented.
    pub(super) fn should_skip_background_render(&self) -> bool {
        !self.window.is_visible() && !self.has_rendered_ui.get()
    }

    /// Unmounts the rendered sidebar/content widget trees and reclaims freed allocator pages
    /// when the Main Window closes/hides so QR surfaces and settings pages do not stay resident.
    pub(super) fn teardown_hidden_ui(&self) {
        if let Some(src) = self.pairing_countdown_source.borrow_mut().take() {
            src.remove();
        }
        self.active_token_popup.borrow_mut().take();
        clear_box(&self.token_overlay_host);
        self.token_overlay_host.set_visible(false);
        self.active_storage_stats_table.borrow_mut().take();
        self.active_storage_counters.borrow_mut().take();
        self.active_network_counters.borrow_mut().take();
        self.active_mcp_page.borrow_mut().take();
        self.active_notification_center.borrow_mut().take();
        self.active_pairing_code_view.borrow_mut().take();
        self.active_transfer_bottom_bar.borrow_mut().take();
        self.active_export_chips.borrow_mut().take();
        clear_box(&self.conte
```

### Core Architecture Module: `apps/linux/src/ui/main_window/render.rs`
```
//! Main Window sidebar, top decoration bar, route content, modal dialogs, and token overlay rendering.

use std::rc::Rc;

use crosspaste_ui_core::{DeviceConnectState, DeviceUiModel, NearbyDeviceViewModel};
use gtk4::glib;
use gtk4::prelude::*;

use super::*;

impl MainWindowController {
    // ========================================================================
    // Rendering: Sidebar, Decoration Bar, Content, Devices Modal, Token Overlay
    // ========================================================================

    pub fn render_all(self: &Rc<Self>) {
        self.has_rendered_ui.set(true);
        let active_sidebar_btn = self.render_sidebar();
        self.render_decoration_bar();
        self.render_content();
        self.rebuild_devices_modal_for_appearance();
        self.render_token_overlay();
        if self
            .active_token_popup
            .borrow()
            .as_ref()
            .is_some_and(devices_pages::ActiveTokenPopupStack::has_any_active_pin)
        {
            self.ensure_pairing_countdown_timer();
        }
        // When entering/rendering Share without an open modal, keep initial window focus on the
        // active sidebar navigation button so GTK4 never auto-focuses and highlights the entire
        // selectable preview label on open, while keeping the label focusable for mouse drag + Ctrl+C.
        if self.router.borrow().current_route() == MainWindowRoute::Share
            && !self.devices_modal_open.get()
            && let Some(btn) = active_sidebar_btn
        {
            let current_focus = gtk4::prelude::GtkWindowExt::focus(&self.window);
            let focus_is_preview = current_focus
                .as_ref()
                .is_some_and(|w| w.has_css_class("cp-share-preview-text"));
            if current_focus.is_none() || focus_is_preview {
                gtk4::prelude::GtkWindowExt::set_focus(&self.window, Some(&btn));
            }
        }
    }

    pub(super) fn render_sidebar(self: &Rc<Self>) -> Option<gtk4::Button> {
        if self.should_skip_background_render() {
            return None;
        }
        clear_box(&self.sidebar_box);
        let mut active_sidebar_btn: Option<gtk4::Button> = None;

        let active_root = self.router.borrow().highlighted_sidebar_root();
        let (show_changelog_badge, show_tutorial) = {
            let store = self.stores.settings.borrow();
            let settings = store.snapshot();
            (
                settings.is_some_and(|s| s.show_changelog_badge),
                self.first_launch_completed.get() && settings.is_some_and(|s| s.show_tutorial),
            )
        };

        // Top primary group (Devices, PairingCode, Settings, Extension)
        let top_group = gtk4::Box::new(gtk4::Orientation::Vertical, 2);
        top_group.set_margin_start(8);
        top_group.set_margin_end(8);

        let primary_items = [
            ("devices", MainWindowRoute::Devices, CrossPasteIcon::Devices),
            (
                "pairing_code",
                MainWindowRoute::PairingCode,
                CrossPasteIcon::VpnKey,
            ),
            (
                "settings",
                MainWindowRoute::Settings,
                CrossPasteIcon::Settings,
            ),
            (
                "extension",
                MainWindowRoute::Extension,
                CrossPasteIcon::Extension,
            ),
        ];

        for (key, route, icon) in primary_items {
            let ctrl = self.clone();
            let btn = build_sidebar_button(
                &self.translate(key),
                icon,
                active_root == route,
                false,
                false,
                false,
                Box::new(move || ctrl.navigate_and_clear_stack(route, None)),
            );
            top_group.append(&btn);
        }

        // Expanding middle spacer (SpaceBetween parity)
        let spacer = gtk4::Box::new(gtk4::Orientation::Vertical, 0);
        spacer.set_vexpand(true);

        // Bottom secondary group
        let bottom_group = gtk4::Box::new(gtk4::Orientation::Vertical, 2);
        bottom_group.set_margin_start(8);
        bottom_group.set_margin_end(8);
        bottom_group.set_margin_bottom(16);

        let sep = gtk4::Box::new(gtk4::Orientation::Horizontal, 0);
        sep.add_css_class("cp-sidebar-divider");
        bottom_group.append(&sep);

        if show_tutorial {
            let tut_btn = gtk4::Button::new();
            tut_btn.add_css_class("cp-tutorial-btn");
            tut_btn.set_margin_top(4);
            tut_btn.set_margin_bottom(4);
            let inner = gtk4::Box::new(gtk4::Orientation::Horizontal, 6);
            inner.set_halign(gtk4::Align::Center);
            inner.append(&icon_image(CrossPasteIcon::School, 14));
            let lbl = gtk4::Label::new(Some(&self.translate("getting_started")));
            lbl.set_ellipsize(gtk4::pango::EllipsizeMode::End);
            inner.append(&lbl);
            tut_btn.set_child(Some(&inner));
            let ctrl = self.clone();
            tut_btn.connect_clicked(move |_| {
                let url = CrossPasteWebUrl::tutorial_url(ctrl.stores.locale.borrow().locale_code());
                (ctrl.callbacks.on_open_external)(&url);
                ctrl.update_settings_patch(SettingsPatch {
                    show_tutorial: Some(false),
                    ..Default::default()
                });
            });
            bottom_group.append(&tut_btn);
        }

        let secondary_items = [
            (
                "import",
                MainWindowRoute::ImportData,
                CrossPasteIcon::Download,
            ),
            (
                "export",
                MainWindowRoute::ExportData,
                CrossPasteIcon::Upload,
            ),
            (
                "shortcut_keys",
                MainWindowRoute::ShortcutKeys,
                CrossPasteIcon::Keyboard,
            ),
            ("share", MainWindowRoute::Share, CrossPasteIcon::Share),
            ("about", MainWindowRoute::About, CrossPasteIcon::Info),
        ];

        for (key, route, icon) in secondary_items {
            let ctrl = self.clone();
            let is_active = active_root == route;
            let btn = build_sidebar_button(
                &self.translate(key),
                icon,
                is_active,
                true,
                false,
                false,
                Box::new(move || ctrl.navigate_and_clear_stack(route, None)),
            );
            if is_active {
                active_sidebar_btn = Some(btn.clone());
            }
            bottom_group.append(&btn);
        }

        // Change log with unread badge dot
        {
            let ctrl = self.clone();
            let btn = build_sidebar_button(
                &self.translate("change_log"),
                CrossPasteIcon::AutoAwesome,
                active_root == MainWindowRoute::ChangeLog,
                true,
                show_changelog_badge,
                false,
                Box::new(move || ctrl.navigate_and_clear_stack(MainWindowRoute::ChangeLog, None)),
            );
            bottom_group.append(&btn);
        }

        // Check for updates (red badge dot when a newer release is known)
        {
            let show_update_badge = self
                .stores
                .update_check
                .borrow()
                .latest_update()
                .is_some_and(|e| e.has_update);
            let cb = self.callbacks.on_check_for_updates.clone();
            let btn = build_sidebar_button(
                &self.translate("check_for_updates"),
                CrossPasteIcon::Refresh,
                false,
                true,
                show_update_badge,
                false,
                Box::new(move || cb()),
            );
            bottom_group.append(&btn);
        }

        // Quit (error tint; disabled while storage migration is in progress)
        {
            let cb = self.callbacks.on_quit.clone();
            let btn = build_sidebar_button(
                &self.translate("quit"),
                CrossPasteIcon::ExitToApp,
                false,
                true,
                false,
                true,
                Box::new(move || cb()),
            );
            btn.set_sensitive(!self.stores.storage.borrow().is_migrating());
            bottom_group.append(&btn);
        }

        self.sidebar_box.append(&top_group);
        self.sidebar_box.append(&spacer);
        self.sidebar_box.append(&bottom_group);
        active_sidebar_btn
    }

    pub(super) fn render_decoration_bar(self: &Rc<Self>) {
        if self.should_skip_background_render() {
            return;
        }
        clear_box(&self.decoration_bar);

        let route = self.router.borrow().current_route();
        let can_back = self.router.borrow().can_navigate_back();
        let title_text = self.translate(route.title_key());

        if can_back {
            let back_btn = gtk4::Button::new();
            back_btn.add_css_class("cp-main-back-btn");
            back_btn.set_valign(gtk4::Align::Center);
            let row = gtk4::Box::new(gtk4::Orientation::Horizontal, 4);
            row.set_valign(gtk4::Align::Center);
            row.append(&icon_image(CrossPasteIcon::ChevronLeft, 22));
            let lbl = gtk4::Label::new(Some(&sanitize_for_gtk_label(&title_text)));
            lbl.add_css_class("cp-main-title");
            lbl.set_ellipsize(gtk4::pango::EllipsizeMode::End);
            row.append(&lbl);
            back_btn.set_child(Some(&row));
            let ctrl = self.clone();
            back_btn.connect_clicked(move |_| ctrl.navigate_back());
            self.decoration_bar.append(&back_btn);
        } else {
            let lbl = gtk4::Label::new(Some(&sanitize_for_gtk_label(&title_text)));
            lbl.add_css_class("cp-main-title");
            lbl.set_xalign(0.0)
```

### Core Architecture Module: `apps/linux/src/ui/search/lifecycle.rs`
```
//! Window visibility, focus-loss grace timer, X11/Wayland geometry and docking,
//! dialog/bubble window management, tray labels, update checks, and shutdown for [`ShellController`].

use super::*;

impl ShellController {
    fn begin_focus_session(&self) -> u64 {
        if let Some(src) = self.focus_grace_source.borrow_mut().take() {
            src.remove();
        }
        let next_id = self.focus_session_id.get().wrapping_add(1).max(1);
        self.focus_session_id.set(next_id);
        self.ignore_focus_loss.set(true);
        self.gained_focus_in_session.set(false);
        self.focus_loss_check_scheduled.set(false);
        self.last_focus_loss_hide_at.set(None);
        next_id
    }

    pub(super) fn reset_focus_session(&self) {
        if let Some(src) = self.focus_grace_source.borrow_mut().take() {
            src.remove();
        }
        let next_id = self.focus_session_id.get().wrapping_add(1).max(1);
        self.focus_session_id.set(next_id);
        self.ignore_focus_loss.set(false);
        self.gained_focus_in_session.set(false);
        self.focus_loss_check_scheduled.set(false);
        self.last_focus_loss_hide_at.set(None);
    }

    fn arm_focus_grace_timer(self: &Rc<Self>, session_id: u64) {
        if self.window.is_active() {
            self.on_search_window_focus_gained();
            return;
        }
        let shell_weak = Rc::downgrade(self);
        let src = glib::timeout_add_local_once(
            Duration::from_millis(SEARCH_FOCUS_STARTUP_GRACE_MS),
            move || {
                let Some(shell) = shell_weak.upgrade() else {
                    return;
                };
                if shell.focus_session_id.get() != session_id {
                    return;
                }
                shell.focus_grace_source.borrow_mut().take();
                shell.ignore_focus_loss.set(false);
                if shell.gained_focus_in_session.get() && !shell.window.is_active() {
                    shell.schedule_focus_loss_check(session_id);
                }
            },
        );
        *self.focus_grace_source.borrow_mut() = Some(src);
    }

    pub(super) fn on_search_window_focus_gained(&self) {
        if !self.window_visible.get() || self.height_preview_override.get().is_some() {
            return;
        }
        self.gained_focus_in_session.set(true);
        self.ignore_focus_loss.set(false);
        if let Some(src) = self.focus_grace_source.borrow_mut().take() {
            src.remove();
        }
    }

    pub(super) fn on_search_window_focus_lost(self: &Rc<Self>) {
        if !self.window_visible.get() || self.ignore_focus_loss.get() {
            return;
        }
        let session_id = self.focus_session_id.get();
        self.schedule_focus_loss_check(session_id);
    }

    fn schedule_focus_loss_check(self: &Rc<Self>, session_id: u64) {
        if self.focus_loss_check_scheduled.replace(true) {
            return;
        }
        let shell_weak = Rc::downgrade(self);
        // Defer one main-loop turn so queued GTK/GDK focus transitions (e.g. opening a child
        // dialog, popover, or transient WM focus bounce) settle before deciding to hide.
        glib::idle_add_local_once(move || {
            let Some(shell) = shell_weak.upgrade() else {
                return;
            };
            shell.focus_loss_check_scheduled.set(false);
            let ctx = SearchFocusLossContext {
                session_matches: shell.focus_session_id.get() == session_id,
                window_visible: shell.window_visible.get() && shell.window.is_visible(),
                window_is_active: shell.window.is_active(),
                ignore_focus_loss: shell.ignore_focus_loss.get(),
                is_height_preview: shell.height_preview_override.get().is_some(),
                keep_alive_when_hidden: shell.should_keep_alive_when_search_hides(),
                has_detail_dialog: shell.detail_dialog.borrow().is_some(),
                has_bubble_editor: shell.bubble_editor.borrow().is_some(),
                has_open_popover: shell.top_bar.has_open_popover()
                    || shell.card_strip.has_open_popover(),
                is_card_drag_active: shell.card_strip.is_drag_active(),
                is_tag_drag_active: shell.top_bar.is_tag_drag_active(),
            };
            let should_dismiss = should_dismiss_search_window_on_focus_loss(ctx);
            debug!(
                ?ctx,
                should_dismiss, "Evaluated Search Window focus-loss auto-hide"
            );
            if should_dismiss {
                shell.close_or_hide_window();
                shell.last_focus_loss_hide_at.set(Some(Instant::now()));
            }
        });
    }

    pub(super) fn restore_focus_after_child_dialog_closed(self: &Rc<Self>) {
        let shell_weak = Rc::downgrade(self);
        glib::idle_add_local_once(move || {
            let Some(shell) = shell_weak.upgrade() else {
                return;
            };
            if !shell.window_visible.get()
                || !shell.window.is_visible()
                || shell.height_preview_override.get().is_some()
                || shell.detail_dialog.borrow().is_some()
                || shell.bubble_editor.borrow().is_some()
            {
                return;
            }
            if !shell.window.is_active() {
                let session_id = shell.begin_focus_session();
                shell.window.present();
                if shell.capabilities.display_server == DisplayServer::X11 {
                    x11_window::raise_x11_window("CrossPaste Search", std::process::id(), true);
                }
                shell.arm_focus_grace_timer(session_id);
            }
        });
    }

    pub(super) fn set_window_visible(&self, visible: bool) {
        self.window_visible.set(visible);
        self.card_strip.set_window_visible(visible);
        if !visible && let Some(root) = self.window.child() {
            root.remove_css_class("cp-search-slide-in");
        }
    }

    pub(super) fn present(self: &Rc<Self>) {
        let was_visible = self.window.is_visible();
        let supports_transparent = bootstrap::sync_composited_window_class(&self.window);
        self.capture_prev_target_window();
        self.apply_window_size();
        self.set_window_visible(true);
        if let Some(root) = self.window.child() {
            root.remove_css_class("cp-search-slide-in");
            let enable_animation = self
                .stores
                .settings
                .borrow()
                .snapshot()
                .map_or(self.initial_enable_search_window_animation, |s| {
                    s.enable_search_window_animation
                });
            let system_animations =
                gtk4::Settings::default().is_none_or(|s| s.is_gtk_enable_animations());
            if !was_visible && supports_transparent && enable_animation && system_animations {
                root.add_css_class("cp-search-slide-in");
            }
        }
        self.render_epoch
            .set(self.render_epoch.get().wrapping_add(1));
        let focus_session_id = self.begin_focus_session();
        self.set_ctrl_held(false);

        // Kotlin parity: on window open, clear search query, reset scroll to index 0, select index 0.
        self.top_bar.reset_composing();
        self.top_bar.set_search_text_silently("");
        self.top_bar.close_popovers();
        self.card_strip.close_context_menu();
        self.top_bar.cancel_tag_editing();
        self.store.borrow_mut().reset_for_window_open();
        self.top_bar.set_active_kind(None);
        let tags = self.tags.borrow().clone();
        self.top_bar.set_tags(tags, None);
        self.card_strip.scroll_to_start();
        self.card_strip.reset_scrollbar_visibility();

        if wayland_layer_shell::is_layer_window(&self.window) {
            wayland_layer_shell::set_keyboard_mode(
                &self.window,
                wayland_layer_shell::interactive_keyboard_mode(),
            );
        }
        self.window.present();
        self.schedule_x11_bottom_dock();
        self.set_focus_zone(FocusZone::SearchInput, false);
        self.arm_focus_grace_timer(focus_session_id);

        if !self.capabilities.background_capture.is_available()
            && !self.shown_limited_capture_toast.replace(true)
        {
            self.show_toast(
                self.capabilities.background_capture.reason(),
                None,
                NotificationMessageType::Warning,
                5_000,
            );
        }

        // Refresh relative timestamps without republishing history.
        if !self.store.borrow().items().is_empty() {
            self.render_history();
        }
    }

    pub(super) fn apply_window_size(&self) {
        self.cached_search_geometry.set(None);
        let mon = active_monitor_geometry(self.capabilities.display_server);
        let bounds = self
            .metrics
            .get()
            .bottom_docked_bounds(mon.x, mon.y, mon.width, mon.height);
        if wayland_layer_shell::is_layer_window(&self.window) {
            // Left+Right anchors let the compositor stretch width across the active output;
            // setting default_height + min height controls the vertical dock height cleanly.
            self.window.set_default_size(0, bounds.height);
            self.window.set_size_request(-1, bounds.height);
        } else {
            self.window.set_default_size(bounds.width, bounds.height);
            self.window
                .set_size_request(bounds.width.min(840), bounds.height);
        }
        self.schedule_x11_bottom_dock();
    }

    pub(super) fn schedule_x11_bottom_dock(&self) {
        if self.capabilities.display_server != DisplayServer::X11 {
            return;
        }
        let mut mon = active_monitor_geometry(DisplayServer::X11);
        if let Some(workarea) = x11_window::query_x11_workarea() {
            mon =
```

### Core Architecture Module: `apps/linux/src/ui/search/render.rs`
```
//! Asynchronous media decoding/prefetching, virtualized card-strip rendering,
//! paste-card callbacks, and empty-state/filter visuals for [`ShellController`].

use super::*;

impl ShellController {
    pub(super) fn handle_media_result(self: &Rc<Self>, media: MediaResult) {
        if !self.window_visible.get() {
            return;
        }
        let palette = self.palette.get();
        match media {
            MediaResult::CardImage {
                path,
                target_w,
                target_h,
                decoded,
            } => {
                {
                    let mut cache = self.media_cache.borrow_mut();
                    cache.insert_decoded_image(path.clone(), target_w, target_h, decoded);
                }
                if self.window_visible.get() {
                    let metrics = self.metrics.get();
                    if self.matches_current_card_image_target(metrics, target_w, target_h) {
                        let cache_ref = self.media_cache.borrow();
                        if let Some(cached) = cache_ref.get_image_exact(&path, target_w, target_h) {
                            self.card_strip
                                .apply_card_image(&path, cached, &cache_ref, palette);
                        }
                    }
                }
            }
            MediaResult::SourceIcon {
                path,
                request_size_px,
                decoded,
            } => {
                {
                    let mut cache = self.media_cache.borrow_mut();
                    cache.insert_decoded_source_icon(path.clone(), request_size_px, decoded);
                }
                if self.window_visible.get() {
                    let cache_ref = self.media_cache.borrow();
                    if let Some(icon) = cache_ref.get_source_icon(&path, request_size_px) {
                        self.card_strip.apply_source_icon(&path, &icon, palette);
                    }
                }
            }
            MediaResult::FileMeta { paste_id, meta } => {
                let video_thumb = meta.video_thumb_path.clone();
                let needs_slow_video_thumb = meta.is_single_video && video_thumb.is_none();
                let metrics = self.metrics.get();
                let (vthumb_w, vthumb_h) = self.compact_card_image_target_px(metrics);
                {
                    let mut cache = self.media_cache.borrow_mut();
                    cache.insert_file_meta(paste_id, meta.clone());
                    if let Some(thumb_path) = video_thumb.as_ref()
                        && cache.mark_image_in_flight(thumb_path, vthumb_w, vthumb_h)
                    {
                        self.media_worker.request(MediaRequest::CardImage {
                            path: thumb_path.clone(),
                            target_w: vthumb_w,
                            target_h: vthumb_h,
                            allow_animation: false,
                        });
                    } else if needs_slow_video_thumb {
                        let primary_path = self
                            .store
                            .borrow()
                            .items()
                            .iter()
                            .find(|c| c.id == paste_id)
                            .and_then(|c| c.primary_file_path.clone());
                        if let Some(video_path) = primary_path
                            && cache.mark_video_thumb_in_flight(paste_id)
                        {
                            self.media_worker.request(MediaRequest::VideoThumb {
                                paste_id,
                                video_path,
                            });
                        }
                    }
                }
                if self.window_visible.get() {
                    let cache_ref = self.media_cache.borrow();
                    let cached_video_thumb = video_thumb
                        .as_deref()
                        .and_then(|p| cache_ref.get_image(p, vthumb_w, vthumb_h));
                    self.card_strip
                        .apply_file_meta(paste_id, &meta, cached_video_thumb, palette);
                }
            }
            MediaResult::VideoThumb {
                paste_id,
                video_thumb_path,
            } => {
                let metrics = self.metrics.get();
                let (vthumb_w, vthumb_h) = self.compact_card_image_target_px(metrics);
                {
                    let mut cache = self.media_cache.borrow_mut();
                    cache.insert_video_thumb(paste_id, video_thumb_path.clone());
                    if let Some(thumb_path) = video_thumb_path.as_ref()
                        && cache.mark_image_in_flight(thumb_path, vthumb_w, vthumb_h)
                    {
                        self.media_worker.request(MediaRequest::CardImage {
                            path: thumb_path.clone(),
                            target_w: vthumb_w,
                            target_h: vthumb_h,
                            allow_animation: false,
                        });
                    }
                }
                if self.window_visible.get() {
                    let cache_ref = self.media_cache.borrow();
                    if let Some(meta) = cache_ref.get_file_meta(paste_id) {
                        let cached_video_thumb = video_thumb_path
                            .as_deref()
                            .and_then(|p| cache_ref.get_image(p, vthumb_w, vthumb_h));
                        self.card_strip.apply_file_meta(
                            paste_id,
                            meta,
                            cached_video_thumb,
                            palette,
                        );
                    }
                }
            }
        }
    }

    fn card_image_target_px(&self, logical_w: i32, logical_h: i32) -> (u32, u32) {
        let scale = self.window.scale_factor().clamp(1, 3) as u32;
        (
            (logical_w.max(1) as u32).saturating_mul(scale),
            (logical_h.max(1) as u32).saturating_mul(scale),
        )
    }

    fn compact_card_image_target_px(&self, metrics: SearchWindowMetrics) -> (u32, u32) {
        self.card_image_target_px(
            metrics.card_size,
            (metrics.card_content_height - 60).max(64),
        )
    }

    fn card_image_target_for_kind(
        &self,
        metrics: SearchWindowMetrics,
        kind: PasteKind,
    ) -> (u32, u32) {
        if kind == PasteKind::Url {
            self.compact_card_image_target_px(metrics)
        } else {
            self.card_image_target_px(metrics.card_size, metrics.card_content_height)
        }
    }

    fn matches_current_card_image_target(
        &self,
        metrics: SearchWindowMetrics,
        target_w: u32,
        target_h: u32,
    ) -> bool {
        let full = self.card_image_target_px(metrics.card_size, metrics.card_content_height);
        let compact = self.compact_card_image_target_px(metrics);
        (target_w, target_h) == full || (target_w, target_h) == compact
    }

    /// Re-applies already-cached exact-target textures to visible cards after a display scale
    /// change (e.g. moving 2× → 1× → 2× where the 2× texture is already cached).
    pub(super) fn apply_cached_card_images_for_range(&self, start: usize, end: usize) {
        let items = self.store.borrow().items().to_vec();
        if items.is_empty() {
            return;
        }
        let metrics = self.metrics.get();
        let palette = self.palette.get();
        let win_start = start.min(items.len());
        let win_end = end.min(items.len());
        let compact_target = self.compact_card_image_target_px(metrics);
        let cache_ref = self.media_cache.borrow();
        for item in &items[win_start..win_end] {
            if let Some(path) = item.thumbnail_path.as_deref() {
                let (target_w, target_h) = self.card_image_target_for_kind(metrics, item.kind);
                if let Some(cached) = cache_ref.get_image_exact(path, target_w, target_h) {
                    self.card_strip
                        .apply_card_image(path, cached, &cache_ref, palette);
                }
            }
            if item.kind == PasteKind::File
                && let Some(meta) = cache_ref.get_file_meta(item.id)
                && let Some(vthumb) = meta.video_thumb_path.as_deref()
                && let Some(cached) =
                    cache_ref.get_image_exact(vthumb, compact_target.0, compact_target.1)
            {
                self.card_strip
                    .apply_card_image(vthumb, cached, &cache_ref, palette);
            }
        }
    }

    fn source_icon_request_px(&self, metrics: SearchWindowMetrics) -> u32 {
        let scale_factor = self.window.scale_factor().max(1) as u32;
        side_card_request_size(
            (metrics.card_title_height.max(1) as u32).saturating_mul(scale_factor),
        )
    }

    /// Updates active media sets strictly for cards inside the expanded viewport window
    /// `[start, end)` so off-screen textures and surfaces are eligible for byte-budgeted LRU
    /// eviction, while queuing off-thread decodes for newly entering cards.
    pub(super) fn prefetch_media_for_range(&self, start: usize, end: usize) {
        let items = self.store.borrow().items().to_vec();
        if items.is_empty() {
            let mut cache = self.media_cache.borrow_mut();
            cache.set_active_image_keys(HashSet::new());
            cache.set_active_source_icons(HashSet::new(), HashSet::new());
            return;
        }
        let metrics = self.metrics.get();
        let source_icon_request_px = self.source_icon_request_px(metrics);
        let compact_target = self.compact_card_image_target_px(metrics);
        let win_start = start.min(items.len());
        let win_end = end.min(items.len());
        let (mounted_start, mounted_end) = self.card
```

### Core Architecture Module: `apps/macos/Sources/CrossPasteCore/Controllers/AppDelegate.swift`
```
import AppKit
import Carbon.HIToolbox
import CrossPasteFFI
import Foundation
import ImageIO

/// Action triggered by clicking the macOS menu bar status item.
public enum StatusBarClickAction: Equatable, Sendable {
    case togglePanel
    case showMenu
}

/// Pure event router for status bar clicks: primary click toggles the search window,
/// secondary click (or Control-click) opens the context menu.
public enum StatusBarClickRouter {
    public static func action(
        for eventType: NSEvent.EventType?,
        modifierFlags: NSEvent.ModifierFlags
    ) -> StatusBarClickAction {
        switch eventType {
        case .rightMouseUp, .rightMouseDown:
            return .showMenu
        case .leftMouseUp where modifierFlags.contains(.control),
             .leftMouseDown where modifierFlags.contains(.control):
            return .showMenu
        default:
            return .togglePanel
        }
    }
}

/// Loads the CrossPaste full-color macOS application icon (`AppIcon.icns` from the `.app` bundle
/// or `crosspaste_mac.png` from the app / SwiftPM resource bundle) for the Dock, app switcher,
/// and system dialogs.
public enum AppIconLoader {
    /// Maximum pixel edge when decoding the runtime application icon for unbundled dev binaries.
    /// Keeps the Dock / switcher icon crisp at 2× Retina (`128 pt` = `256 px`) without triggering
    /// multi-megabyte full-size (`1024 px`) backing snapshots.
    public static let maxPixelSize: Int = 256

    /// True when executing from a packaged `.app` bundle where macOS already resolves the Dock
    /// and switcher icon from `Info.plist` (`CFBundleIconFile`).
    public static var isBundledApp: Bool {
        Bundle.main.bundleURL.pathExtension.caseInsensitiveCompare("app") == .orderedSame
    }

    public static func loadAppIcon() -> NSImage? {
        if let url = Bundle.main.url(forResource: "AppIcon", withExtension: "icns"),
           let image = makeAppIconImage(from: url)
        {
            return image
        }
        if let url = Bundle.main.url(forResource: "crosspaste_mac", withExtension: "png"),
           let image = makeAppIconImage(from: url)
        {
            return image
        }
        if let url = Bundle.module.url(forResource: "crosspaste_mac", withExtension: "png"),
           let image = makeAppIconImage(from: url)
        {
            return image
        }
        return nil
    }

    /// Applies the full-color application icon for unbundled SwiftPM executables.
    ///
    /// Bundled `.app` runs skip assigning `NSApp.applicationIconImage` because macOS already loads
    /// `AppIcon.icns` from `Info.plist`; overriding `applicationIconImage` on macOS 26+ forces
    /// `NSApplication._updateIconImageFromOriginal` to allocate a persistent 32 MB `CG Image`
    /// backing store and a ~340 MB transient graphics peak.
    @MainActor
    public static func applyApplicationIcon(to app: NSApplication? = nil) {
        guard !isBundledApp else { return }
        guard let targetApp = app ?? NSApp, let icon = loadAppIcon() else { return }
        targetApp.applicationIconImage = icon
    }

    private static func makeAppIconImage(from url: URL) -> NSImage? {
        if let source = CGImageSourceCreateWithURL(url as CFURL, nil) {
            let options: [CFString: Any] = [
                kCGImageSourceCreateThumbnailFromImageAlways: true,
                kCGImageSourceShouldCacheImmediately: false,
                kCGImageSourceCreateThumbnailWithTransform: true,
                kCGImageSourceThumbnailMaxPixelSize: maxPixelSize,
            ]
            if let cgImage = CGImageSourceCreateThumbnailAtIndex(source, 0, options as CFDictionary) {
                let pointEdge = CGFloat(max(cgImage.width, cgImage.height)) / 2.0
                let image = NSImage(
                    cgImage: cgImage,
                    size: NSSize(width: max(pointEdge, 1), height: max(pointEdge, 1))
                )
                image.isTemplate = false
                image.accessibilityDescription = "CrossPaste"
                return image
            }
        }
        guard let image = NSImage(contentsOf: url), image.isValid else {
            return nil
        }
        image.isTemplate = false
        image.accessibilityDescription = "CrossPaste"
        return image
    }
}

/// Loads the CrossPaste monochrome menu bar template icon from the app or SwiftPM resource bundle.
public enum TrayIconLoader {
    public static let iconPointSize = NSSize(width: 18, height: 18)
    /// Maximum decoded pixel edge (`4×` of `18 pt`) so a high-resolution source asset (e.g.
    /// `1602×1602` PNG) decodes to ~20 KB instead of ~10 MB in ImageIO.
    public static let maxPixelSize: Int = 72

    public static func loadMenuBarIcon() -> NSImage? {
        if let url = Bundle.main.url(forResource: "crosspaste_mac_tray", withExtension: "png"),
           let image = makeTemplateImage(from: url)
        {
            return image
        }
        if let url = Bundle.module.url(forResource: "crosspaste_mac_tray", withExtension: "png"),
           let image = makeTemplateImage(from: url)
        {
            return image
        }
        let fallback = NSImage(systemSymbolName: "doc.on.clipboard", accessibilityDescription: "CrossPaste")
        fallback?.isTemplate = true
        return fallback
    }

    private static func makeTemplateImage(from url: URL) -> NSImage? {
        if let source = CGImageSourceCreateWithURL(url as CFURL, nil) {
            let options: [CFString: Any] = [
                kCGImageSourceCreateThumbnailFromImageAlways: true,
                kCGImageSourceShouldCacheImmediately: true,
                kCGImageSourceCreateThumbnailWithTransform: true,
                kCGImageSourceThumbnailMaxPixelSize: maxPixelSize,
            ]
            if let cgImage = CGImageSourceCreateThumbnailAtIndex(source, 0, options as CFDictionary) {
                let image = NSImage(cgImage: cgImage, size: iconPointSize)
                image.isTemplate = true
                image.accessibilityDescription = "CrossPaste"
                return image
            }
        }
        guard let image = NSImage(contentsOf: url) else {
            return nil
        }
        image.size = iconPointSize
        image.isTemplate = true
        image.accessibilityDescription = "CrossPaste"
        return image
    }
}

@MainActor
public final class AppDelegate: NSObject, NSApplicationDelegate, NSMenuDelegate, NSMenuItemValidation {
    private let launchOptions: LaunchOptions
    private var launchedAsLoginItem = false
    private let lifecycle: AppLifecycleController
    private let localeStore: LocaleStore
    private let settingsStore: SettingsStore
    private let shortcutsStore: ShortcutsStore
    private let devicesStore: DevicesStore
    private let storageStore: StorageStore
    private let notificationStore: NotificationStore
    private let updateStore: UpdateCheckStore
    private let pluginsStore: PluginsStore
    private let store: HistoryStore
    private let panelController: FloatingPanelController
    private let mainWindowController: MainWindowController
    private let pastePanelController: PastePanelWindowController
    private let fallbackHUD: FallbackHUD
    private let networkMonitor = MacOSNetworkStateMonitor()
    private let accessibilityPermissionChecker: AccessibilityPermissionChecking = SystemAccessibilityChecker()
    private let pasteKeystrokeDispatcher: PasteKeystrokeDispatching = SystemPasteKeystrokeDispatcher()
    private let dropIngestQueue = DispatchQueue(
        label: "com.crosspaste.macos.drop-ingest",
        qos: .userInitiated
    )
    private var isShortcutPasteInFlight = false
    private var firstLaunchCompleted = false
    private var hotKeyManager: GlobalHotKeyManager?
    private var localHideWindowMonitor: Any?
    private var globalHideWindowMonitor: Any?
    private var mainMenuController: MainMenuController?
    private var statusItem: NSStatusItem?
    private var statusMenu: NSMenu?
    private var trayMenuItemsByEntry: [TrayMenuEntry: NSMenuItem] = [:]
    private var signalSources: [DispatchSourceSignal] = []
    private let perfRunner = PerfScenarioRunner.fromEnvironment()

    public init(launchOptions: LaunchOptions) {
        self.launchOptions = launchOptions
        self.lifecycle = AppLifecycleController()
        let localeStore = LocaleStore()
        self.localeStore = localeStore
        self.settingsStore = SettingsStore(localeStore: localeStore)
        self.shortcutsStore = ShortcutsStore(localeStore: localeStore)
        self.devicesStore = DevicesStore()
        self.storageStore = StorageStore()
        self.notificationStore = NotificationStore()
        self.updateStore = UpdateCheckStore()
        self.pluginsStore = PluginsStore()
        self.store = HistoryStore(localeStore: localeStore)
        self.panelController = FloatingPanelController(
            store: store,
            lifecycle: lifecycle,
            notificationStore: notificationStore,
            pluginsStore: pluginsStore
        )
        self.mainWindowController = MainWindowController(
            localeStore: localeStore,
            settingsStore: settingsStore,
            shortcutsStore: shortcutsStore,
            devicesStore: devicesStore,
            storageStore: storageStore,
            notificationStore: notificationStore,
            updateStore: updateStore,
            pluginsStore: pluginsStore,
            lifecycle: lifecycle
        )
        self.pastePanelController = PastePanelWindowController(
            lifecycle: lifecycle,
            localeStore: localeStore,
            notificationStore: notificationStore
        )
        self.fallbackHUD = FallbackHUD()
        super.init()
        self.localeStore.onLocaleChanged = { [weak self] _ in
            self?.refreshLocalizedMenuTitles()
            self?.store.refreshRelativeTimes()
            self?.notificationStore.refre
```

### Core Architecture Module: `apps/macos/Sources/CrossPasteCore/Controllers/AppLifecycleController.swift`
```
import CrossPasteFFI
import Foundation

public enum HostLifecycleState: Sendable {
    case idle
    case starting
    case running(syncStatus: SyncStatus, appInstanceId: String)
    case alreadyRunning(runningPid: String?)
    case failed(message: String)
    case stopped
}

/// Manages `AppHost` startup and shutdown off the main thread so AppKit never blocks during
/// bootstrap, while ensuring `shutdown()` runs synchronously to completion on quit so `app.lock`
/// is always released.
public final class AppLifecycleController: @unchecked Sendable {
    public typealias HostFactory = @Sendable () throws -> AppHostProtocol

    private let queue = DispatchQueue(label: "com.crosspaste.macos.host-lifecycle", qos: .userInitiated)
    private let lock = NSLock()
    private let hostFactory: HostFactory

    private var host: AppHostProtocol?
    private var didShutdown = false

    public init(hostFactory: @escaping HostFactory = { try AppHost.start() }) {
        self.hostFactory = hostFactory
    }

    public var activeHost: AppHostProtocol? {
        lock.lock()
        defer { lock.unlock() }
        return host
    }

    public func start(completion: @escaping @MainActor (HostLifecycleState) -> Void) {
        queue.async { [weak self] in
            guard let self else { return }
            do {
                let startedHost = try self.hostFactory()
                let status = startedHost.syncStatus()
                let instanceId = startedHost.appInstanceId()

                self.lock.lock()
                if self.didShutdown {
                    self.lock.unlock()
                    startedHost.shutdown()
                    Task { @MainActor in
                        completion(.stopped)
                    }
                    return
                }
                self.host = startedHost
                self.lock.unlock()

                Task { @MainActor in
                    completion(.running(syncStatus: status, appInstanceId: instanceId))
                }
            } catch let error as CrossPasteError {
                switch error {
                case let .AlreadyRunning(runningPid):
                    ShellLogger.info(
                        "AppLifecycleController",
                        "Another CrossPaste instance is already running (pid=\(runningPid ?? "unknown"))"
                    )
                    Task { @MainActor in
                        completion(.alreadyRunning(runningPid: runningPid))
                    }
                default:
                    let message = Self.describe(error)
                    ShellLogger.error("AppLifecycleController", "AppHost start failed: \(message)")
                    Task { @MainActor in
                        completion(.failed(message: message))
                    }
                }
            } catch {
                ShellLogger.error(
                    "AppLifecycleController",
                    "Unexpected AppHost start error: \(error.localizedDescription)"
                )
                Task { @MainActor in
                    completion(.failed(message: error.localizedDescription))
                }
            }
        }
    }

    /// Replaces a stopped host (for example, after a post-shutdown storage migration failure where
    /// the origin store was rolled back intact and `app.lock` was released) with a fresh host.
    public func restart(completion: @escaping @MainActor (HostLifecycleState) -> Void) {
        lock.lock()
        didShutdown = false
        host = nil
        lock.unlock()
        start(completion: completion)
    }

    /// Synchronously shuts down the host on the dedicated lifecycle queue so `app.lock` is released
    /// before the process exits. Safe to call multiple times.
    public func shutdownSynchronously() {
        let hostToStop: AppHostProtocol? = {
            lock.lock()
            defer { lock.unlock() }
            didShutdown = true
            let current = host
            host = nil
            return current
        }()

        guard let hostToStop else { return }

        let semaphore = DispatchSemaphore(value: 0)
        queue.async {
            hostToStop.shutdown()
            semaphore.signal()
        }
        let waitResult = semaphore.wait(timeout: .now() + .seconds(10))
        if waitResult == .timedOut {
            ShellLogger.warn("AppLifecycleController", "Timed out waiting 10s for AppHost shutdown")
        }
    }

    public static func describe(_ error: CrossPasteError) -> String {
        CrossPasteErrorFormatter.describe(error)
    }
}

```

### Core Architecture Module: `apps/macos/Sources/CrossPasteCore/Controllers/BubbleWindowController.swift`
```
import AppKit
import CrossPasteFFI
import SwiftUI

/// Transparent borderless non-activating `NSPanel` hosting the `CrossPaste Editor` speech bubble.
///
/// Positioned one window level above the Search Window (matching Kotlin `MacAcrylicEffect(levelOffset = 1)`)
/// so clicking the Search Window while the bubble is open can never stack the Search Window over it.
public final class CrossPasteBubblePanel: NSPanel {
    public var onEscape: (() -> Void)?

    public init(contentRect: NSRect) {
        super.init(
            contentRect: contentRect,
            styleMask: [.borderless, .nonactivatingPanel],
            backing: .buffered,
            defer: false
        )
        title = "CrossPaste Editor"
        isFloatingPanel = true
        isOpaque = false
        backgroundColor = .clear
        hasShadow = true
        isMovable = false
        hidesOnDeactivate = false
        collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary, .transient]
    }

    public override var canBecomeKey: Bool { true }
    public override var canBecomeMain: Bool { false }

    public override func cancelOperation(_ sender: Any?) {
        onEscape?()
    }

    public override func keyDown(with event: NSEvent) {
        if event.keyCode == 53 {
            onEscape?()
            return
        }
        super.keyDown(with: event)
    }
}

/// Manages the window lifecycle, positioning, and modal attention flash of the macOS Bubble Editor
/// (`CrossPaste Editor`), 1:1 with Kotlin `BubbleWindow.kt`, delegating edit session state and
/// persistence to `BubbleEditorStore`.
@MainActor
public final class BubbleWindowController: NSObject, NSWindowDelegate {
    public let store: BubbleEditorStore

    /// Invoked when the user closes the bubble via Esc / Close / Save so the Search Window
    /// reclaims keyboard focus (matching Kotlin `SearchWindow.kt` lines 553-564).
    public var onClosed: ((Bool) -> Void)?

    /// Invoked when focus leaves the bubble to an external application (neither Search Window nor
    /// Main Window), so both the bubble and Search Window dismiss together (matching Kotlin
    /// `BubbleWindow.kt` lines 316-322).
    public var onFocusLostToExternalApp: (() -> Void)?

    /// Invoked after a save attempt to display `save_successful` / `save_failed` toast feedback.
    public var onEditOutcome: ((Bool) -> Void)? {
        get { store.onEditOutcome }
        set { store.onEditOutcome = newValue }
    }

    private let localeStore: LocaleStore
    private var _panel: CrossPasteBubblePanel?
    private var hostingView: NSHostingView<BubbleEditorRootView>?
    private weak var searchPanel: NSPanel?
    private var attentionTask: Task<Void, Never>?
    private var gracePeriodTask: Task<Void, Never>?
    private var ignoreFocusLoss = false
    private var isClosing = false
    private var lastPanelFrame: NSRect = NSRect(origin: .zero, size: BubbleWindowMetrics.windowSize)

    public var isVisible: Bool { _panel?.isVisible ?? false }
    public var panelFrame: NSRect { _panel?.frame ?? lastPanelFrame }
    public var window: NSPanel { ensurePanel() }
    public var hasResidentWindow: Bool { _panel != nil || hostingView != nil }

    public init(localeStore: LocaleStore, store: BubbleEditorStore? = nil) {
        self.localeStore = localeStore
        self.store = store ?? BubbleEditorStore()
        super.init()
    }

    deinit {
        attentionTask?.cancel()
        gracePeriodTask?.cancel()
    }

    public func updateAppearance(themeMode: ThemeMode, fontFamily: String?) {
        store.updateAppearance(themeMode: themeMode, fontFamily: fontFamily)
        guard let panel = _panel else { return }
        let isDark = FloatingPanelController.resolveIsDark(themeMode: themeMode)
        panel.appearance = NSAppearance(named: isDark ? .darkAqua : .aqua)
    }

    /// Opens the bubble editor for `pasteId` anchored above `searchPanel` at `itemCenterX`.
    public func show(
        pasteId: Int64,
        itemCenterX: CGFloat?,
        searchPanel: NSPanel,
        host: AppHostProtocol,
        themeMode: ThemeMode,
        fontFamily: String?
    ) {
        let panel = ensurePanel()
        self.searchPanel = searchPanel
        isClosing = false
        attentionTask?.cancel()

        updateAppearance(themeMode: themeMode, fontFamily: fontFamily)
        panel.level = NSWindow.Level(rawValue: searchPanel.level.rawValue + 1)

        updateAnchor(searchFrame: searchPanel.frame, itemCenterX: itemCenterX)
        store.open(pasteId: pasteId, host: host)

        ignoreFocusLoss = true
        gracePeriodTask?.cancel()
        gracePeriodTask = Task { @MainActor [weak self] in
            try? await Task.sleep(nanoseconds: 350_000_000)
            guard !Task.isCancelled else { return }
            self?.ignoreFocusLoss = false
        }

        panel.orderFrontRegardless()
        panel.makeKey()
        panel.invalidateShadow()
    }

    /// Updates bubble screen position and tail alignment when the search panel resizes or the
    /// edited card's horizontal coordinate changes.
    public func updateAnchor(searchFrame: NSRect, itemCenterX: CGFloat?) {
        let screen = NSScreen.screens.first(where: { $0.frame.intersects(searchFrame) })
            ?? NSScreen.main
            ?? NSScreen.screens.first
        let placement = BubbleWindowMetrics.placement(
            searchFrame: searchFrame,
            itemCenterX: itemCenterX,
            visibleScreenFrame: screen?.visibleFrame
        )
        store.tailCenterFraction = Double(placement.tailCenterFraction)
        lastPanelFrame = placement.frame
        if let panel = _panel, panel.frame != placement.frame {
            panel.setFrame(placement.frame, display: true)
            panel.invalidateShadow()
        }
    }

    /// Closes the bubble window. When `restoreSearchFocus` is true, notifies the caller to hand
    /// keyboard focus back to the Search Window.
    public func hide(restoreSearchFocus: Bool) {
        guard (_panel?.isVisible ?? false) || store.isOpen || store.isLoading || store.session != nil else { return }
        isClosing = true
        attentionTask?.cancel()
        gracePeriodTask?.cancel()
        ignoreFocusLoss = false
        if let panel = _panel {
            lastPanelFrame = panel.frame
        }
        store.close()
        _panel?.orderOut(nil)
        teardownIdleWindow()
        isClosing = false
        onClosed?(restoreSearchFocus)
    }

    /// Releases the hidden bubble panel and its SwiftUI hosting tree so closed editor instances
    /// retain zero AppKit / CoreAnimation backing memory.
    public func teardownIdleWindow() {
        guard let panel = _panel, !panel.isVisible else { return }
        lastPanelFrame = panel.frame
        hostingView?.removeFromSuperview()
        hostingView = nil
        panel.delegate = nil
        panel.onEscape = nil
        panel.contentView = nil
        panel.orderOut(nil)
        panel.close()
        _panel = nil
    }

    /// Modal attention cue when the user clicks the blocked Search Window while the bubble is open:
    /// beeps, raises the bubble with focus, and pulses its outline twice (1:1 with Kotlin).
    public func requestAttention() {
        guard let panel = _panel, panel.isVisible else { return }
        NSSound.beep()
        panel.orderFrontRegardless()
        panel.makeKey()

        attentionTask?.cancel()
        attentionTask = Task { @MainActor [weak self] in
            guard let self else { return }
            let durationSec = Double(BubbleWindowMetrics.attentionFlashMs) / 1000.0
            let sleepNs = BubbleWindowMetrics.attentionFlashMs * 1_000_000
            for _ in 0..<2 {
                guard !Task.isCancelled, self.isVisible else { break }
                withAnimation(.linear(duration: durationSec)) {
                    self.store.attentionFlashAlpha = 1.0
                }
                try? await Task.sleep(nanoseconds: sleepNs)
                guard !Task.isCancelled, self.isVisible else { break }
                withAnimation(.linear(duration: durationSec)) {
                    self.store.attentionFlashAlpha = 0.0
                }
                try? await Task.sleep(nanoseconds: sleepNs)
            }
            self.store.attentionFlashAlpha = 0.0
        }
    }

    // MARK: - NSWindowDelegate

    public func windowDidResignKey(_ notification: Notification) {
        guard let panel = _panel, panel.isVisible, !isClosing, !ignoreFocusLoss else { return }

        // Defer one run-loop tick so AppKit finishes transferring `keyWindow` to the destination.
        DispatchQueue.main.async { [weak self] in
            guard let self, let panel = self._panel, panel.isVisible, !self.isClosing, !self.ignoreFocusLoss else { return }
            if panel.isKeyWindow {
                return
            }
            if let keyWin = NSApp.keyWindow,
               keyWin === self.searchPanel || keyWin.title == "CrossPaste"
            {
                return
            }
            self.onFocusLostToExternalApp?()
        }
    }

    // MARK: - Content View

    private func ensurePanel() -> CrossPasteBubblePanel {
        if let existing = _panel {
            if hostingView == nil {
                installContentView(into: existing)
            }
            return existing
        }
        let panel = CrossPasteBubblePanel(contentRect: lastPanelFrame)
        panel.delegate = self
        panel.onEscape = { [weak self] in
            self?.hide(restoreSearchFocus: true)
        }
        let isDark = FloatingPanelController.resolveIsDark(themeMode: store.themeMode)
        panel.appearance = NSAppearance(named: isDark ? .darkAqua : .aqua)
        installContentView(into: panel)
        _panel = panel
        return panel
    }

    private func installContentView(into panel: CrossPasteBubblePanel) {
        let rootView = BubbleEditorRootView(
            store: store,
            localeStor
```

### Core Architecture Module: `apps/macos/Sources/CrossPasteCore/Controllers/DirectCliRunner.swift`
```
import CrossPasteFFI
import Darwin
import Foundation

/// Dispatches direct CLI host modes (`--headless`, hidden `send-file`) before AppKit /
/// `NSApplication.shared` initialization so the thin macOS `crosspaste-cli` binary can `exec`
/// `CrossPaste` without bundling a duplicate copy of `crosspaste-app`.
public enum DirectCliRunner {
    public enum DirectCommand: Equatable, Sendable {
        case headless
        case sendFile(pasteId: Int64, peerId: String)
        case invalidSendFileUsage
    }

    /// Parses direct CLI modes from `CommandLine.arguments`, or returns `nil` for normal GUI launch.
    public static func parse(arguments: [String]) -> DirectCommand? {
        let args = Array(arguments.dropFirst())
        if args == ["--headless"] {
            return .headless
        }
        if args.first == "send-file" {
            guard args.count == 3,
                  let pasteId = Int64(args[1]),
                  pasteId > 0,
                  !args[2].trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
            else {
                return .invalidSendFileUsage
            }
            return .sendFile(pasteId: pasteId, peerId: args[2])
        }
        return nil
    }

    /// Runs a direct CLI mode and terminates the process if `arguments` match one; otherwise
    /// returns so the caller proceeds with normal GUI startup.
    public static func exitIfDirectCommand(arguments: [String]) {
        guard let command = parse(arguments: arguments) else {
            return
        }
        switch command {
        case .headless:
            Darwin.exit(CrossPasteFFI.cliRunHeadless())
        case let .sendFile(pasteId, peerId):
            Darwin.exit(CrossPasteFFI.cliRunSendFile(pasteId: pasteId, peerId: peerId))
        case .invalidSendFileUsage:
            fputs(
                "Error: usage: crosspaste send-file <paste-id> <peer-id>\n"
                    + "Run the headless service first and wait for the target device to connect.\n",
                stderr
            )
            Darwin.exit(2)
        }
    }
}

```

### Core Architecture Module: `apps/macos/Sources/CrossPasteCore/Controllers/FallbackHUD.swift`
```
import AppKit
import SwiftUI

/// Non-activating transient HUD toast used to notify the user when Accessibility permission is
/// unavailable and CrossPaste falls back to clipboard-only copy.
@MainActor
public final class FallbackHUD {
    private var panel: NSPanel?
    private var dismissTask: Task<Void, Never>?

    public init() {}

    public func show(message: String, duration: Duration = .seconds(2.8)) {
        dismissTask?.cancel()

        let hudView = HStack(spacing: 8) {
            Image(systemName: "doc.on.clipboard")
                .font(.system(size: 14, weight: .semibold))
                .foregroundStyle(.secondary)
            Text(message)
                .font(.system(size: 13, weight: .medium))
                .lineLimit(2)
        }
        .padding(.horizontal, 16)
        .padding(.vertical, 10)
        .background(.ultraThinMaterial, in: RoundedRectangle(cornerRadius: 10, style: .continuous))
        .overlay(
            RoundedRectangle(cornerRadius: 10, style: .continuous)
                .strokeBorder(Color.primary.opacity(0.12), lineWidth: 0.5)
        )

        let hosting = NSHostingView(rootView: hudView)
        hosting.layoutSubtreeIfNeeded()
        let size = hosting.fittingSize

        let hudPanel = panel ?? createPanel()
        hudPanel.contentView = hosting
        hudPanel.setContentSize(size)

        if let screen = NSScreen.main ?? NSScreen.screens.first {
            let frame = screen.visibleFrame
            let x = frame.midX - size.width / 2
            let y = frame.minY + 64
            hudPanel.setFrameOrigin(NSPoint(x: x, y: y))
        }

        hudPanel.alphaValue = 1.0
        hudPanel.orderFrontRegardless()
        panel = hudPanel

        dismissTask = Task { @MainActor [weak self] in
            try? await Task.sleep(for: duration)
            guard !Task.isCancelled else { return }
            self?.panel?.orderOut(nil)
        }
    }

    public func dismiss() {
        dismissTask?.cancel()
        panel?.orderOut(nil)
    }

    private func createPanel() -> NSPanel {
        let p = NSPanel(
            contentRect: NSRect(x: 0, y: 0, width: 300, height: 44),
            styleMask: [.nonactivatingPanel, .borderless],
            backing: .buffered,
            defer: false
        )
        p.isFloatingPanel = true
        p.level = .statusBar
        p.backgroundColor = .clear
        p.isOpaque = false
        p.hasShadow = true
        p.ignoresMouseEvents = true
        p.hidesOnDeactivate = false
        p.collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary, .transient]
        return p
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5279** (2026-10-26): **Double-click paste in the search window is ignored after reopening it**
  *Symptoms*: ## Steps  1. Open the search window and single-click an item. 2. Close it with Esc. 3. Reopen it with the shortcut (Shift+Cmd+Space by default) and double-click an item.  Nothing is pasted and the window stays open. Single clicks also toggle multi-selection as if Shift were held.  ## Cause  `SidePasteboardContentView` tracks Shift in a `isShiftPressed` state that is updated only from key events reaching the paste list. The open-search shortcut itself holds Shift, and the matching key-up is not always delivered to the list (the window is hidden or not yet focused), so the state stays `true`. The `LaunchedEffect(searchWindowInfo.show)` meant to reset it is unreliable because the window content's composition is paused while hidden (see the note on `PasteSelectionViewModel.resetToTop`). With the stale `true`, `onDoubleTap` skips `quickPasteFromSearchWindow`.

- **Issue #5277** (2026-10-26): **Double-clicking a search window item sometimes does nothing**
  *Symptoms*: ## Problem  Double-clicking an item in the search window occasionally does nothing: the window stays open and nothing is pasted. Retrying with a quicker double-click works.  ## Cause  Compose Desktop hard-codes the double-tap timeout to 300 ms (`PlatformContext.DefaultViewConfiguration`), while the OS lets the user pick the double-click speed (macOS defaults to 500 ms, read by AWT as `awt.multiClickInterval`). A double-click whose second press lands 300–500 ms after the first release is a double-click to the OS but reaches `detectTapGestures` as two single taps, so `onDoubleTap` never fires.  Reproduced with synthesized CGEvents: a ~390 ms gap leaves the window open with no paste; a 150 ms gap pastes.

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

### Incident Patch 1: `624a4bf0` (2026-12-31)
**Commit Message**: :bug: Harden v3.0.1 config recovery, SQLite pool, native formats sync, SMAppService UI, and Windows drag-drop (#5533)

Harden five high-complexity v3.0.1 regression surfaces identified during regression auditing:

- **Cross-process config locking & atomic recovery**: close the lock-gap when recovering or resetting corrupt/missing primary & backup JSON files (`AtomicJsonFile::load_or_recover_or_reset`), and offload blocking config mutations/reads in CLI routing and mDNS resolution onto `spawn_blocking`.
- **SQLite single-writer + read pool lifecycle**: set `busy_timeout` before `journal_mode=WAL`, guard against `rusqlite` `rollback_hook` use-after-free on drop with uncommitted transactions, cache negative peer key lookups in `SecureStore`, offload async pairing/sync DB work without splitting `complete_trust` on cancellation, drain exclusive `Database` handles via `Arc::try_unwrap` before storage migration, and guard `AppHost` synchronous DB paths with `storage_lifecycle_lock`.
- **Office / WPS / iWork native formats sync & playback**: reject/sanitize unsyncable mixed companion representations consistently across sync, pull, and archive import (and preserve live extension WS pulls du

**File**: `apps/macos/Sources/CrossPasteCore/Stores/SettingsStore.swift` (modified, +26/-0)
```diff
@@ -31,6 +31,7 @@ public final class SettingsStore: ObservableObject {
     private var appliedHostRevision: UInt64 = 0
     private var appliedNetworkInterfacesRevision: UInt64 = 0
     private var hasStartedCliStartupProbe: Bool = false
+    private var lastErrorWasLaunchAtLogin: Bool = false
 
     public init(
         initialSnapshot: SettingsSnapshot = SettingsStore.defaultSnapshot(),
@@ -129,6 +130,7 @@ public final class SettingsStore: ObservableObject {
         self.isAttached = true
         self.appliedHostRevision = 0
         self.lastErrorMessage = nil
+        self.lastErrorWasLaunchAtLogin = false
         if let initial = try? host.currentSettings() {
             applySnapshot(initial, enforceMonotonicRevision: true)
         }
@@ -242,16 +244,40 @@ public final class SettingsStore: ObservableObject {
         do {
             let next = try host.updateSettings(patch: patch)
             lastErrorMessage = nil
+            lastErrorWasLaunchAtLogin = false
             applySnapshot(next, enforceMonotonicRevision: true)
             return true
         } catch {
             let message = CrossPasteErrorFormatter.describe(error)
             ShellLogger.warn("SettingsStore", "Failed to update settings: \(message)")
             lastErrorMessage = message
+            lastErrorWasLaunchAtLogin = patch.enableAutoStartUp != nil
             return false
         }
     }
 
+    /// Reconciles `enableAutoStartUp` against live macOS `SMAppService.mainApp.status` off the
+    /// main thread so changes made in System Settings > General > Login Items & Extensions (such
+    /// as approving a `RequiresApproval` login item or manually toggling CrossPaste) reflect
+    /// immediately when Settings opens or the app returns to the foreground.
+    public func refreshLaunchAtLogin() {
+        guard let host else { return }
+        let previousEnabled = snapshot.enableAutoStartUp
+        DispatchQueue.global(qos: .utility).async { [weak self] in
+            guard let next = try? host.refreshLaunchAtLogin() else { return }
+            Task { @MainActor [weak self] in
+                guard let self else { return }
+                self.applySnapshot(next, enforceMonotonicRevision: true)
+                if self.lastErrorWasLaunchAtLogin
+                    && (next.enableAutoStartUp || next.enableAutoStartUp != previousEnabled)
+                {
+                    self.lastErrorMessage = nil
+                    self.lastErrorWasLaunchAtLogin = false
+                }
+            }
+        }
+    }
+
     /// Runs a settings update off the main thread (used for operations that perform socket bind/stop
     /// such as toggling or rebinding the local MCP server) and publishes the result on `@MainActor`.
     public func updateAsync(
```

**File**: `apps/macos/Sources/CrossPasteCore/Views/MainWindow/MainWindowView.swift` (modified, +1/-1)
```diff
@@ -314,7 +314,7 @@ public struct MainWindowView: View {
                     Text(errorMessage)
                         .font(theme.font(size: 12))
                         .foregroundStyle(theme.onErrorContainer)
-                        .lineLimit(2)
+                        .fixedSize(horizontal: false, vertical: true)
                     Spacer()
                     Button {
                         settingsStore.lastErrorMessage = nil
```

**File**: `apps/macos/Sources/CrossPasteCore/Views/MainWindow/Settings/SettingsRootView.swift` (modified, +6/-0)
```diff
@@ -101,6 +101,12 @@ struct SettingsRootView: View {
             .padding(.horizontal, CrossPasteUISize.medium)
             .padding(.bottom, CrossPasteUISize.medium)
         }
+        .onAppear {
+            settingsStore.refreshLaunchAtLogin()
+        }
+        .onReceive(NotificationCenter.default.publisher(for: NSApplication.didBecomeActiveNotification)) { _ in
+            settingsStore.refreshLaunchAtLogin()
+        }
     }
 
     /// 1:1 visual match with Kotlin `LanguageSettingItemView.kt`: a standard list row with
```

**File**: `apps/macos/Tests/CrossPasteTests/Phase4ParityTests.swift` (modified, +182/-1)
```diff
@@ -222,10 +222,191 @@ final class Phase4ParityTests: XCTestCase {
         XCTAssertNotNil(store.lastErrorMessage)
         XCTAssertFalse(store.isShowingInstallCliPrompt(hasBlockingModal: false))
     }
+
+    func testRefreshLaunchAtLoginReconcilesStateAndClearsLaunchAtLoginError() async {
+        let host = FailingSettingsProbeHost()
+        let initial = SettingsStore.defaultSnapshot()
+        let disabledSnap = SettingsSnapshot(
+            revision: 1,
+            appVersion: initial.appVersion,
+            languageCode: initial.languageCode,
+            font: initial.font,
+            themeMode: initial.themeMode,
+            enableAutoStartUp: false,
+            autoDownloadUpdate: initial.autoDownloadUpdate,
+            enableDebugMode: initial.enableDebugMode,
+            searchWindowHeight: initial.searchWindowHeight,
+            enableSearchWindowAnimation: initial.enableSearchWindowAnimation,
+            searchWindowCoverTaskbar: initial.searchWindowCoverTaskbar,
+            showDockIcon: initial.showDockIcon,
+            showPastePanelButton: initial.showPastePanelButton,
+            pastePanelButtonSize: initial.pastePanelButtonSize,
+            enablePasteboardListening: initial.enablePasteboardListening,
+            pastePrimaryTypeOnly: initial.pastePrimaryTypeOnly,
+            legacySoftwareCompatibility: initial.legacySoftwareCompatibility,
+            enableUrlPreview: initial.enableUrlPreview,
+            enableSoundEffect: initial.enableSoundEffect,
+            sourceExclusions: initial.sourceExclusions,
+            sourceExclusionPatterns: initial.sourceExclusionPatterns,
+            enableRecordText: initial.enableRecordText,
+            enableRecordUrl: initial.enableRecordUrl,
+            enableRecordHtml: initial.enableRecordHtml,
+            enableRecordRtf: initial.enableRecordRtf,
+            enableRecordImage: initial.enableRecordImage,
+            enableRecordFile: initial.enableRecordFile,
+            enableRecordColor: initial.enableRecordColor,
+            maxNonFilePasteSizeMib: initial.maxNonFilePasteSizeMib,
+            maxBackupFileSizeMib: initial.maxBackupFileSizeMib,
+            largeFileDestinationPath: initial.largeFileDestinationPath,
+            resolvedLargeFileDestinationPath: initial.resolvedLargeFileDestinationPath,
+            port: initial.port,
+            enableDiscovery: initial.enableDiscovery,
+            useNetworkInterfaces: initial.useNetworkInterfaces,
+            unresolvedLegacyNetworkInterfaces: initial.unresolvedLegacyNetworkInterfaces,
+            enableEncryptSync: initial.enableEncryptSync,
+            enableClipboardRelay: initial.enableClipboardRelay,
+            enableAutoPastePull: initial.enableAutoPastePull,
+            enableAutoPullWriteClipboard: initial.enableAutoPullWriteClipboard,
+            enableRemoteShowPairingCode: initial.enableRemoteShowPairingCode,
+            enableSyncText: initial.enableSyncText,
+            enableSyncUrl: initial.enableSyncUrl,
+            enableSyncHtml: initial.enableSyncHtml,
+            enableSyncRtf: initial.enableSyncRtf,
+            enableSyncImage: initial.enableSyncImage,
+            enableSyncFile: initial.enableSyncFile,
+            enableSyncColor: initial.enableSyncColor,
+            enabledSyncFileSizeLimit: initial.enabledSyncFileSizeLimit,
+            maxSyncFileSizeMib: initial.maxSyncFileSizeMib,
+            useDefaultStoragePath: initial.useDefaultStoragePath,
+            storagePath: initial.storagePath,
+            effectiveStoragePath: initial.effectiveStoragePath,
+            enableExpirationCleanup: initial.enableExpirationCleanup,
+            imageCleanTimeIndex: initial.imageCleanTimeIndex,
+            fileCleanTimeIndex: initial.fileCleanTimeIndex,
+            enableThresholdCleanup: initial.enableThresholdCleanup,
+            maxStorageMib: initial.maxStorageMib,
+            cleanupPercentage: initial.cleanupPercentage,
+            showTutorial: initial.showTutorial,
+            lastSeenChangelogVersion: initial.lastSeenChangelogVersion,
+            showChangelogBadge: initial.showChangelogBadge,
+            ocrLanguage: initial.ocrLanguage,
+            useManualProxy: initial.useManualProxy,
+            proxyType: initial.proxyType,
+            proxyHost: initial.proxyHost,
+            proxyPort: initial.proxyPort,
+            showGrantAccessibility: initial.showGrantAccessibility,
+            showInstallCliPrompt: initial.showInstallCliPrompt,
+            enableMcpServer: initial.enableMcpServer,
+            mcpServerPort: initial.mcpServerPort
+        )
+        let enabledSnap = SettingsSnapshot(
+            revision: 2,
+            appVersion: initial.appVersion,
+            languageCode: initial.languageCode,
+            font: initial.font,
+            themeMode: initial.themeMode,
+            enableAutoStartUp: true,
+            autoDownloadUpdate: initial.autoDownloadUpdate,
+     
```

**File**: `apps/macos/Tests/CrossPasteTests/TestHostDefaults.swift` (modified, +3/-0)
```diff
@@ -27,4 +27,7 @@ extension AppHostProtocol {
     public func dismissNetworkWarning() throws {}
     public func openNetworkSettings() throws {}
     public func releaseIdleMemory() {}
+    public func refreshLaunchAtLogin() throws -> SettingsSnapshot {
+        try currentSettings()
+    }
 }
```

**File**: `apps/windows/src/CrossPaste.Core/Bridges/ICrossPasteHost.cs` (modified, +3/-0)
```diff
@@ -53,6 +53,7 @@ public interface ICrossPasteHost : IDisposable
     ILocaleSubscriptionHandle SubscribeLocale(LocaleListener listener);
 
     SettingsSnapshot CurrentSettings();
+    SettingsSnapshot RefreshLaunchAtLogin();
     SettingsSnapshot UpdateSettings(SettingsPatch patch);
     ISettingsSubscriptionHandle SubscribeSettings(SettingsListener listener);
     NetworkInterfacesSnapshot CurrentNetworkInterfaces();
@@ -221,6 +222,8 @@ public ILocaleSubscriptionHandle SubscribeLocale(LocaleListener listener)
 
     public SettingsSnapshot CurrentSettings() => _inner.CurrentSettings();
 
+    public SettingsSnapshot RefreshLaunchAtLogin() => _inner.RefreshLaunchAtLogin();
+
     public SettingsSnapshot UpdateSettings(SettingsPatch patch) => _inner.UpdateSettings(patch);
 
     public ISettingsSubscriptionHandle SubscribeSettings(SettingsListener listener)
```

**File**: `apps/windows/src/CrossPaste.Windows/Controllers/AppShellCoordinator.cs` (modified, +2/-1)
```diff
@@ -1089,9 +1089,10 @@ private void HandleMainWindowDroppedPayload(DroppedPastePayload payload)
             {
                 _ = host.ConsumeDroppedContent(payload);
             }
-            catch
+            catch (Exception ex)
             {
                 // Ignore drop ingestion errors while host is transitioning or shutting down.
+                ShellLogger.Warn("AppShellCoordinator", $"Dropped content ingestion failed: {ex.Message}");
             }
         });
     }
```

**File**: `apps/windows/src/CrossPaste.Windows/Views/MainWindow/CrossPasteMainWindow.DragDrop.cs` (modified, +40/-20)
```diff
@@ -182,19 +182,21 @@ private UIElement BuildDragTargetOverlay(bool onImportPage)
 
     private async void RootGrid_Drop(object sender, DragEventArgs e)
     {
-        SetDragTargetOverlayVisible(false);
-
-        if (_storageStore.IsImporting || HasActiveModal || !SupportsAnyDropFormat(e.DataView))
-        {
-            return;
-        }
-
-        var onImportPage = _router.CurrentRoute == MainWindowRoute.ImportData;
-        var sourceAppName = ResolveDropSourceAppName();
-        var dataView = e.DataView;
-        var deferral = e.GetDeferral();
+        DragOperationDeferral? deferral = null;
         try
         {
+            SetDragTargetOverlayVisible(false);
+
+            if (_storageStore.IsImporting || HasActiveModal || !SupportsAnyDropFormat(e.DataView))
+            {
+                return;
+            }
+
+            var onImportPage = _router.CurrentRoute == MainWindowRoute.ImportData;
+            var sourceAppName = ResolveDropSourceAppName();
+            var dataView = e.DataView;
+            deferral = e.GetDeferral();
+
             var filePaths = new List<string>();
             if (dataView.Contains(StandardDataFormats.StorageItems))
             {
@@ -209,9 +211,10 @@ private async void RootGrid_Drop(object sender, DragEventArgs e)
                         }
                     }
                 }
-                catch
+                catch (Exception ex)
                 {
                     // Ignore inaccessible dropped storage items.
+                    ShellLogger.Debug("CrossPasteMainWindow", $"RootGrid_Drop storage items read failed: {ex.Message}");
                 }
             }
 
@@ -252,9 +255,10 @@ private async void RootGrid_Drop(object sender, DragEventArgs e)
                         }
                     }
                 }
-                catch
+                catch (Exception ex)
                 {
                     // Ignore unreadable bitmap streams.
+                    ShellLogger.Debug("CrossPasteMainWindow", $"RootGrid_Drop bitmap read failed: {ex.Message}");
                 }
             }
 
@@ -265,9 +269,10 @@ private async void RootGrid_Drop(object sender, DragEventArgs e)
                 {
                     html = MainWindowDropHelper.UnwrapCfHtml(await dataView.GetHtmlFormatAsync());
                 }
-                catch
+                catch (Exception ex)
                 {
                     // Ignore malformed HTML payloads.
+                    ShellLogger.Debug("CrossPasteMainWindow", $"RootGrid_Drop HTML read failed: {ex.Message}");
                 }
             }
 
@@ -282,9 +287,10 @@ private async void RootGrid_Drop(object sender, DragEventArgs e)
                         rtf = rawRtf;
                     }
                 }
-                catch
+                catch (Exception ex)
                 {
                     // Ignore malformed RTF payloads.
+                    ShellLogger.Debug("CrossPasteMainWindow", $"RootGrid_Drop RTF read failed: {ex.Message}");
                 }
             }
 
@@ -295,9 +301,10 @@ private async void RootGrid_Drop(object sender, DragEventArgs e)
                 {
                     url = MainWindowDropHelper.NormalizeDroppedUrl(await dataView.GetWebLinkAsync());
                 }
-                catch
+                catch (Exception ex)
                 {
                     // Ignore invalid web links.
+                    ShellLogger.Debug("CrossPasteMainWindow", $"RootGrid_Drop web link read failed: {ex.Message}");
                 }
             }
 
@@ -312,9 +319,10 @@ private async void RootGrid_Drop(object sender, DragEventArgs e)
                         text = rawText;
                     }
                 }
-                catch
+                catch (Exception ex)
                 {
                     // Ignore unreadable plain text.
+                    ShellLogger.Debug("CrossPasteMainWindow", $"RootGrid_Drop text read failed: {ex.Message}");
                 }
             }
 
@@ -345,13 +353,25 @@ private async void RootGrid_Drop(object sender, DragEventArgs e)
                     break;
             }
         }
-        catch
+        catch (Exception ex)
         {
-            // Ignore malformed or inaccessible drop payloads.
+            // Swallow transient teardown or malformed drop payload failures so an async void
+            // drop handler can never crash the WinUI process.
+            ShellLogger.Warn("CrossPasteMainWindow", $"RootGrid_Drop failed: {ex.Message}");
         }
         finally
         {
-            deferral.Complete();
+            if (deferral is not null)
+            {
+                try
+                {
+                    deferral.Complete();
+                }
+                catch (Exception ex)
+                {
+                    ShellLogger.Debug("CrossPasteMainWindow", $"RootGrid_Drop deferral completion failed: {ex.Message}");
+                }
+            }
         }
  
```

---

### Incident Patch 2: `5c9bc24a` (2026-12-31)
**Commit Message**: :bug: Harden crosspaste-plugin command path, env inheritance, manifest loading, and openUrl boundaries (#5532)

Harden local process-plugin runtime security boundaries in `crates/crosspaste-plugin` (with shared helpers in `crosspaste-core` and aligned validation in `crosspaste-ui-core`):

- Confine relative plugin executables strictly within non-symlink plugin directories via lexical and canonical checks (blocking `..` traversal, symlink escapes, UNC/device paths, and Windows rooted/drive-relative paths) while preserving Unix `argv[0]` for contained internal symlinks and Windows `PATHEXT` fallback.
- Filter inherited plugin subprocess environment variables through an explicit cross-platform allowlist (preserving `PATH`, `HOME`/`USERPROFILE`, locale/`LC_*`, proxy/CA, desktop/XDG, Windows runtime essentials, and `CROSSPASTE_USER_DATA_DIR`) instead of forwarding arbitrary host credentials or runtime-injection hooks.
- Enforce strict `http://`/`https://` `openUrl` validation (`crosspaste_core::net::url_validity::is_valid_http_url` and `crosspaste_plugin::validate_open_url`) directly at the `crosspaste-plugin` boundary and align `crosspaste_ui_core::plugins::normalize_open_url` onto the

**File**: `crates/crosspaste-core/src/file_utils.rs` (modified, +126/-4)
```diff
@@ -118,6 +118,80 @@ fn is_windows_device_namespace(path: &Path) -> bool {
     )
 }
 
+fn strip_trailing_path_separators(path: &Path) -> std::path::PathBuf {
+    match (path.parent(), path.file_name()) {
+        (Some(parent), Some(name)) => parent.join(name),
+        _ => path.to_path_buf(),
+    }
+}
+
+/// Reads a regular, non-symlink UTF-8 file up to `max_bytes`, rejecting symlinks, directories,
+/// FIFOs, device nodes, Windows device-namespace paths, and oversized files.
+pub fn read_regular_file_to_string_bounded(path: &Path, max_bytes: u64) -> io::Result<String> {
+    if is_windows_device_namespace(path) {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidInput,
+            format!("Special files are not supported: {}", path.display()),
+        ));
+    }
+    let clean_path = strip_trailing_path_separators(path);
+    let metadata = fs::symlink_metadata(&clean_path)?;
+    let file_type = metadata.file_type();
+    if file_type.is_symlink() {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidInput,
+            format!("Symbolic links are not supported: {}", path.display()),
+        ));
+    }
+    if !file_type.is_file() {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidInput,
+            format!("Special files are not supported: {}", path.display()),
+        ));
+    }
+    if metadata.len() > max_bytes {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidData,
+            format!(
+                "File '{}' ({} bytes) exceeds maximum allowed size ({max_bytes} bytes)",
+                path.display(),
+                metadata.len()
+            ),
+        ));
+    }
+    let file = open_regular_file_no_follow(&clean_path)?;
+    let open_meta = file.metadata()?;
+    if !open_meta.file_type().is_file() {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidInput,
+            format!("Special files are not supported: {}", path.display()),
+        ));
+    }
+    if open_meta.len() > max_bytes {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidData,
+            format!(
+                "File '{}' ({} bytes) exceeds maximum allowed size ({max_bytes} bytes)",
+                path.display(),
+                open_meta.len()
+            ),
+        ));
+    }
+    let mut buf = Vec::with_capacity((open_meta.len() as usize).min(64 * 1024));
+    let mut limited = io::Read::take(file, max_bytes.saturating_add(1));
+    io::Read::read_to_end(&mut limited, &mut buf)?;
+    if (buf.len() as u64) > max_bytes {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidData,
+            format!(
+                "File '{}' exceeds maximum allowed size ({max_bytes} bytes)",
+                path.display()
+            ),
+        ));
+    }
+    String::from_utf8(buf).map_err(|error| io::Error::new(io::ErrorKind::InvalidData, error))
+}
+
 /// Bounded, symlink-rejecting variant of [`get_file_info_tree`] for local-IPC/MCP inputs.
 ///
 /// Rejects symbolic links and special files (FIFOs, device nodes, sockets) both at the root and
@@ -136,10 +210,7 @@ pub fn get_file_info_tree_bounded(
     }
     // Strip trailing path separators so POSIX `lstat` does not dereference a trailing-slash
     // symlink (e.g. `/tmp/link_to_dir/`).
-    let root = match (path.parent(), path.file_name()) {
-        (Some(parent), Some(name)) => parent.join(name),
-        _ => path.to_path_buf(),
-    };
+    let root = strip_trailing_path_separators(path);
     let mut walk = BoundedTreeWalk {
         limits,
         entries: 0,
@@ -672,4 +743,55 @@ mod tests {
             assert!(!fifo_handle.metadata().unwrap().file_type().is_file());
         }
     }
+
+    #[test]
+    fn read_regular_file_to_string_bounded_enforces_size_and_file_type_limits() {
+        let dir = tempfile::tempdir().unwrap();
+        let file = dir.path().join("small.json");
+        fs::write(&file, "hello").unwrap();
+        assert_eq!(
+            read_regular_file_to_string_bounded(&file, 5).unwrap(),
+            "hello"
+        );
+        assert_eq!(
+            read_regular_file_to_string_bounded(&file, 4)
+                .unwrap_err()
+                .kind(),
+            io::ErrorKind::InvalidData
+        );
+
+        let subdir = dir.path().join("dir");
+        fs::create_dir(&subdir).unwrap();
+        assert_eq!(
+            read_regular_file_to_string_bounded(&subdir, 1024)
+                .unwrap_err()
+                .kind(),
+            io::ErrorKind::InvalidInput
+        );
+
+        #[cfg(unix)]
+        {
+            let link = dir.path().join("link.json");
+            std::os::unix::fs::symlink(&file, &link).unwrap();
+            assert_eq!(
+                read_regular_file_to_string_bounded(&link, 1024)
+                    .unwrap_err()
+                    .kind(),
+                io::ErrorKind::InvalidInput
+            );
+
+            let fifo = dir.pa
```

**File**: `crates/crosspaste-core/src/net/url_validity.rs` (modified, +92/-1)
```diff
@@ -58,9 +58,47 @@ pub fn is_valid_url(value: &str) -> bool {
     }
 }
 
+/// Strict `http://` / `https://` URL validator enforcing RFC 2396 character safety, explicit
+/// `http://` or `https://` scheme, non-empty authority (rejecting empty/backslash/dot hosts like
+/// `https:///etc/passwd` or `http://../x`), and valid host syntax.
+pub fn is_valid_http_url(value: &str) -> bool {
+    if value.is_empty() || !has_valid_syntax(value) {
+        return false;
+    }
+    let Some((scheme, rest)) = value.split_once("://") else {
+        return false;
+    };
+    if !scheme.eq_ignore_ascii_case("http") && !scheme.eq_ignore_ascii_case("https") {
+        return false;
+    }
+    // Reject empty authority (`https:///path`, `http://`, `https://?q`, `https://#frag`) that
+    // WHATWG URL parsing would otherwise normalize by turning the first path segment into a host.
+    if rest.is_empty() || rest.starts_with(['/', '\\', '?', '#']) {
+        return false;
+    }
+    let authority = rest.split(['/', '?', '#']).next().unwrap_or("");
+    if authority.is_empty() || authority.starts_with('@') || authority.starts_with(':') {
+        return false;
+    }
+    let Ok(parsed) = Url::parse(value) else {
+        return false;
+    };
+    if !matches!(parsed.scheme(), "http" | "https") {
+        return false;
+    }
+    match parsed.host() {
+        Some(url::Host::Domain(domain)) => {
+            let normalized = domain.strip_suffix('.').unwrap_or(domain);
+            !normalized.is_empty() && !normalized.split('.').any(str::is_empty)
+        }
+        Some(url::Host::Ipv4(_) | url::Host::Ipv6(_)) => true,
+        None => false,
+    }
+}
+
 #[cfg(test)]
 mod tests {
-    use super::is_valid_url;
+    use super::{is_valid_http_url, is_valid_url};
 
     /// The checks the `url` crate does not make: only the shipped protocols are URLs, and RFC
     /// 2396's character rules hold everywhere (the crate would percent-encode the offenders).
@@ -86,4 +124,57 @@ mod tests {
         assert!(is_valid_url("file:///tmp/a.txt"));
         assert!(is_valid_url("mailto:someone@example.com"));
     }
+
+    #[test]
+    fn strict_http_url_validator_accepts_only_well_formed_http_and_https_urls() {
+        for valid in [
+            "https://crosspaste.com",
+            "https://crosspaste.com/docs?q=a%20b#top",
+            "http://example.com",
+            "HTTP://example.com",
+            "http://localhost:3000/dashboard",
+            "http://127.0.0.1:8080/health",
+            "http://[::1]:8080/health",
+            "https://example.com./path",
+            "https://例子.中国/路径",
+            "https://en.wikipedia.org/wiki/Rust_(programming_language)",
+        ] {
+            assert!(is_valid_http_url(valid), "expected valid: {valid:?}");
+        }
+
+        for rejected in [
+            "",
+            "crosspaste.com",
+            "file:///etc/passwd",
+            "javascript:alert(1)",
+            "data:text/html,hi",
+            "ftp://example.com/a",
+            "mailto:a@b.com",
+            "smb://host/share",
+            "http:example.com",
+            "https://",
+            "https:///etc/passwd",
+            "https://?q=1",
+            "https://#frag",
+            "https://@example.com",
+            "https://:80/foo",
+            "https://../etc/passwd",
+            "https://./etc/passwd",
+            "https://a..b/path",
+            "https://.example.com/path",
+            "https://example.com/\nfoo",
+            "https://example.com/a\x00b",
+            "https://example.com/a\tb",
+            "https://example.com/a b",
+            "https://example.com\\..\\secret",
+            "https://example.com:65536/",
+            "https://example.com/%zz",
+            " https://example.com",
+        ] {
+            assert!(
+                !is_valid_http_url(rejected),
+                "expected rejected: {rejected:?}"
+            );
+        }
+    }
 }
```

**File**: `crates/crosspaste-plugin/src/bundled.rs` (modified, +26/-6)
```diff
@@ -5,6 +5,7 @@ use std::path::{Path, PathBuf};
 
 /// Lists the bundled plugin directories already copied once; the scanner ignores plain files.
 pub const INSTALLED_MARKER: &str = ".bundled";
+const MAX_BUNDLED_MARKER_BYTES: u64 = 64 * 1024;
 
 /// One file embedded inside a bundled sample plugin.
 pub struct BundledPluginFile {
@@ -60,15 +61,26 @@ impl BundledPluginInstaller {
 
     fn try_install(&self) -> std::io::Result<()> {
         let marker = self.plugins_dir.join(INSTALLED_MARKER);
-        let mut installed: BTreeSet<String> = if marker.exists() {
-            std::fs::read_to_string(&marker)?
+        let mut installed: BTreeSet<String> = match std::fs::symlink_metadata(&marker) {
+            Ok(meta) => {
+                if meta.file_type().is_symlink() {
+                    return Err(std::io::Error::new(
+                        std::io::ErrorKind::InvalidInput,
+                        "bundled plugin marker must not be a symbolic link",
+                    ));
+                }
+                crosspaste_core::file_utils::read_regular_file_to_string_bounded(
+                    &marker,
+                    MAX_BUNDLED_MARKER_BYTES,
+                )?
                 .lines()
                 .map(str::trim)
                 .filter(|line| !line.is_empty())
                 .map(str::to_owned)
                 .collect()
-        } else {
-            BTreeSet::new()
+            }
+            Err(error) if error.kind() == std::io::ErrorKind::NotFound => BTreeSet::new(),
+            Err(error) => return Err(error),
         };
 
         let pending: Vec<&BundledPlugin> = BUNDLED_PLUGINS
@@ -82,13 +94,21 @@ impl BundledPluginInstaller {
         std::fs::create_dir_all(&self.plugins_dir)?;
         for plugin in &pending {
             let target = self.plugins_dir.join(plugin.directory);
-            // A folder the user already has under this name is theirs; leave it alone.
-            if !target.exists() {
+            // A folder (or link) the user already has under this name is theirs; leave it alone.
+            if target.symlink_metadata().is_err() {
                 copy_plugin(plugin, &target)?;
             }
             installed.insert(plugin.directory.to_owned());
         }
 
+        if let Ok(meta) = std::fs::symlink_metadata(&marker)
+            && meta.file_type().is_symlink()
+        {
+            return Err(std::io::Error::new(
+                std::io::ErrorKind::InvalidInput,
+                "bundled plugin marker must not be a symbolic link",
+            ));
+        }
         let marker_contents = installed.into_iter().collect::<Vec<_>>().join("\n");
         std::fs::write(&marker, marker_contents)?;
         Ok(())
```

**File**: `crates/crosspaste-plugin/src/compatibility.rs` (modified, +70/-6)
```diff
@@ -5,6 +5,7 @@ use std::collections::HashSet;
 
 use crosspaste_core::platform::Platform;
 
+use super::executor::{CommandExecutableKind, classify_command_executable};
 use super::manifest::{PluginManifest, PluginOutput};
 
 pub const RUNTIME_PROCESS: &str = "process";
@@ -96,15 +97,33 @@ pub fn check_plugin_compatibility(
     {
         return Some(PluginProblem::UnsupportedArch(arch));
     }
-    if platform.command.is_empty()
-        || platform
-            .command
-            .first()
-            .is_some_and(|arg0| arg0.trim().is_empty())
-    {
+    let Some(arg0) = platform.command.first() else {
         return Some(PluginProblem::InvalidManifest(format!(
             "platforms.{platform_key}.command is empty"
         )));
+    };
+    match classify_command_executable(arg0) {
+        Ok(CommandExecutableKind::AbsoluteUnix) if platform_key == "windows" => {
+            return Some(PluginProblem::InvalidManifest(format!(
+                "platforms.{platform_key}.command has invalid executable: POSIX absolute path on Windows"
+            )));
+        }
+        Ok(CommandExecutableKind::AbsoluteWindows) if platform_key != "windows" => {
+            return Some(PluginProblem::InvalidManifest(format!(
+                "platforms.{platform_key}.command has invalid executable: Windows drive path on {platform_key}"
+            )));
+        }
+        Ok(_) => {}
+        Err(reason) => {
+            return Some(PluginProblem::InvalidManifest(format!(
+                "platforms.{platform_key}.command: {reason}"
+            )));
+        }
+    }
+    if platform.command[1..].iter().any(|arg| arg.contains('\0')) {
+        return Some(PluginProblem::InvalidManifest(format!(
+            "platforms.{platform_key}.command contains NUL byte"
+        )));
     }
     if let Some(min_app_version) = &manifest.min_app_version {
         let required = parse_lenient_semver(min_app_version);
@@ -524,6 +543,51 @@ mod tests {
                     },
                 )]);
             }),
+            make(|m| {
+                m.platforms = HashMap::from([(
+                    "macos".to_owned(),
+                    PluginPlatform {
+                        command: vec!["../escape/evil.sh".to_owned()],
+                        ..Default::default()
+                    },
+                )]);
+            }),
+            make(|m| {
+                m.platforms = HashMap::from([(
+                    "macos".to_owned(),
+                    PluginPlatform {
+                        command: vec!["bin/../../evil.sh".to_owned()],
+                        ..Default::default()
+                    },
+                )]);
+            }),
+            make(|m| {
+                m.platforms = HashMap::from([(
+                    "macos".to_owned(),
+                    PluginPlatform {
+                        command: vec![r"\\attacker\share\evil.exe".to_owned()],
+                        ..Default::default()
+                    },
+                )]);
+            }),
+            make(|m| {
+                m.platforms = HashMap::from([(
+                    "macos".to_owned(),
+                    PluginPlatform {
+                        command: vec![r"C:\Windows\System32\cmd.exe".to_owned()],
+                        ..Default::default()
+                    },
+                )]);
+            }),
+            make(|m| {
+                m.platforms = HashMap::from([(
+                    "macos".to_owned(),
+                    PluginPlatform {
+                        command: vec![".".to_owned()],
+                        ..Default::default()
+                    },
+                )]);
+            }),
             make(|m| {
                 m.actions = vec![PluginAction {
                     id: " ".to_owned(),
```

**File**: `crates/crosspaste-plugin/src/executor.rs` (modified, +817/-47)
```diff
@@ -1,7 +1,7 @@
 //! Port of Kotlin `com.crosspaste.plugin.ProcessPluginExecutor`.
 
 use std::collections::HashMap;
-use std::path::Path;
+use std::path::{Path, PathBuf};
 use std::process::Stdio;
 use std::sync::atomic::{AtomicBool, Ordering};
 use std::sync::{Arc, Mutex};
@@ -99,13 +99,8 @@ impl ProcessPluginExecutor {
             });
         }
 
-        let resolved = resolve_plugin_command(directory, command);
-        let Some((program, args)) = resolved.split_first() else {
-            return Err(std::io::Error::new(
-                std::io::ErrorKind::InvalidInput,
-                "plugin command is empty",
-            ));
-        };
+        require_real_plugin_directory(directory)?;
+        let resolved = resolve_plugin_command_spec(directory, command)?;
 
         let mut env: HashMap<String, String> = std::env::vars().collect();
         configure_plugin_environment(
@@ -116,8 +111,12 @@ impl ProcessPluginExecutor {
             &self.extra_path_dirs,
         );
 
-        let mut cmd = Command::new(program);
-        cmd.args(args)
+        let mut cmd = Command::new(&resolved.program);
+        #[cfg(unix)]
+        if let Some(arg0) = &resolved.invocation_arg0 {
+            cmd.arg0(arg0);
+        }
+        cmd.args(&resolved.args)
             .current_dir(directory)
             .env_clear()
             .envs(env)
@@ -355,39 +354,477 @@ impl PipeCapture {
     }
 }
 
-/// A relative executable containing a path separator (`./tool`, `bin\tool.exe`) resolves against the
-/// plugin directory; bare names (`powershell`) keep the PATH lookup, and arguments resolve through
-/// the working directory.
-pub fn resolve_plugin_command(directory: &Path, command: &[String]) -> Vec<String> {
+/// Lexical classification of a manifest's `command[0]` executable string.
+#[derive(Debug, Clone, PartialEq, Eq)]
+pub(crate) enum CommandExecutableKind {
+    /// Bare executable name resolved on `PATH` (e.g. `python3`, `powershell`).
+    Bare,
+    /// Absolute POSIX path (e.g. `/usr/bin/osascript`, `/bin/sh`).
+    AbsoluteUnix,
+    /// Absolute Windows drive path (e.g. `C:\Windows\System32\cmd.exe`).
+    AbsoluteWindows,
+    /// Normalized relative path segments under the plugin directory (e.g. `["bin", "tool"]`).
+    Relative(Vec<String>),
+}
+
+/// Validates and classifies `executable` (`command[0]`) lexically so both manifest validation and
+/// execution enforce the exact same boundary:
+/// - Rejects empty/blank strings, leading/trailing whitespace, control characters, `.`/`..`,
+///   any `..` traversal segment, UNC/device/double-slash paths (`\\...`, `//...`), Windows
+///   rooted-relative (`\...`) and drive-relative (`C:foo`) paths, trailing separators, and
+///   colons outside a Windows drive prefix.
+/// - Preserves bare `PATH` commands, local absolute paths, and clean relative paths inside the
+///   plugin directory.
+pub(crate) fn classify_command_executable(
+    executable: &str,
+) -> Result<CommandExecutableKind, String> {
+    if executable.is_empty() || executable.trim().is_empty() {
+        return Err("command executable is empty".to_owned());
+    }
+    if executable.trim() != executable {
+        return Err("command executable must not have leading or trailing whitespace".to_owned());
+    }
+    if executable.chars().any(char::is_control) {
+        return Err("command executable must not contain control characters".to_owned());
+    }
+    if executable.starts_with("\\\\") || executable.starts_with("//") {
+        return Err("UNC and device paths are not allowed as command executable".to_owned());
+    }
+
+    let bytes = executable.as_bytes();
+    let has_drive_prefix = bytes.len() >= 2 && bytes[0].is_ascii_alphabetic() && bytes[1] == b':';
+    if has_drive_prefix {
+        if !bytes.get(2).is_some_and(|b| *b == b'\\' || *b == b'/') {
+            return Err("drive-relative command paths are not allowed".to_owned());
+        }
+        if executable.ends_with(['/', '\\']) {
+            return Err("command executable must refer to a file, not a directory".to_owned());
+        }
+        let rest = &executable[3..];
+        let mut has_normal = false;
+        for segment in rest.split(['/', '\\']) {
+            if segment == ".." {
+                return Err("command executable must not contain '..' path segments".to_owned());
+            }
+            if segment.contains(':') {
+                return Err(
+                    "command executable must not contain ':' outside drive prefix".to_owned(),
+                );
+            }
+            if !segment.is_empty() && segment != "." {
+                has_normal = true;
+            }
+        }
+        if !has_normal {
+            return Err("command executable has no file component".to_owned());
+        }
+        return Ok(CommandExecutableKind::AbsoluteWindows);
+    }
+
+    if let Some(rest) = executable.strip_prefix('/') {
+        if executable.ends_with('/') {
+            return Er
```

**File**: `crates/crosspaste-plugin/src/lib.rs` (modified, +4/-2)
```diff
@@ -23,9 +23,11 @@ pub use executor::{
     resolve_plugin_command,
 };
 pub use manifest::{PluginAction, PluginManifest, PluginOutput, PluginPlatform};
-pub use repository::{LocalPlugin, MANIFEST_FILE_NAME, PluginEnableApproval, PluginRepository};
+pub use repository::{
+    LocalPlugin, MANIFEST_FILE_NAME, MAX_MANIFEST_BYTES, PluginEnableApproval, PluginRepository,
+};
 pub use requirements::{find_missing_executables, plugin_extra_path_dirs};
 pub use runner::{
     PluginExecutionOutcome, PluginFailureKind, PluginPasteInputDto, PluginPasteSink,
-    PluginRunContext, ProcessPluginRunner, build_paste_input_dto,
+    PluginRunContext, ProcessPluginRunner, build_paste_input_dto, validate_open_url,
 };
```

**File**: `crates/crosspaste-plugin/src/repository.rs` (modified, +159/-2)
```diff
@@ -10,10 +10,13 @@ use crosspaste_storage::plugin::{PluginState, PluginStateDao};
 use tokio::sync::{Mutex, watch};
 
 use super::compatibility::{PluginEnvironment, PluginProblem, check_plugin_compatibility};
+use super::executor::is_symlink_or_reparse_point;
 use super::manifest::{PluginManifest, PluginPlatform};
 use super::requirements::{find_missing_executables, plugin_extra_path_dirs};
 
 pub const MANIFEST_FILE_NAME: &str = "manifest.json";
+/// Hard byte cap for reading `manifest.json` during background repository scanning.
+pub const MAX_MANIFEST_BYTES: u64 = 1024 * 1024;
 
 /// Exact manifest properties the user reviewed and confirmed in the enable dialog.
 ///
@@ -266,7 +269,32 @@ fn scan_plugins(
         Ok(entries) => entries
             .filter_map(Result::ok)
             .map(|entry| entry.path())
-            .filter(|path| std::fs::metadata(path).is_ok_and(|meta| meta.is_dir()))
+            .filter(|path| {
+                let Some(file_name) = path.file_name() else {
+                    return false;
+                };
+                let Ok(meta) = std::fs::symlink_metadata(path) else {
+                    return false;
+                };
+                if is_symlink_or_reparse_point(&meta) {
+                    tracing::warn!(
+                        path = %path.display(),
+                        "Ignoring symbolic link or reparse point in plugins directory"
+                    );
+                    return false;
+                }
+                if !meta.is_dir() {
+                    return false;
+                }
+                if !is_valid_plugin_directory_name(file_name) {
+                    tracing::warn!(
+                        name = %file_name.to_string_lossy(),
+                        "Ignoring hidden or abnormal plugin directory"
+                    );
+                    return false;
+                }
+                true
+            })
             .collect(),
         Err(error) => {
             if error.kind() != std::io::ErrorKind::NotFound {
@@ -323,9 +351,18 @@ fn scan_plugins(
         .collect()
 }
 
+fn is_valid_plugin_directory_name(name: &std::ffi::OsStr) -> bool {
+    let Some(text) = name.to_str() else {
+        return false;
+    };
+    !text.is_empty() && !text.starts_with('.') && !text.chars().any(char::is_control)
+}
+
 fn read_manifest(directory: &Path) -> Result<PluginManifest, String> {
     let path = directory.join(MANIFEST_FILE_NAME);
-    let text = std::fs::read_to_string(&path).map_err(|error| error.to_string())?;
+    let text =
+        crosspaste_core::file_utils::read_regular_file_to_string_bounded(&path, MAX_MANIFEST_BYTES)
+            .map_err(|error| error.to_string())?;
     serde_json::from_str(&text).map_err(|error| error.to_string())
 }
 
@@ -658,4 +695,124 @@ mod tests {
         repo.reload().await;
         assert_eq!(repo.current_plugins()[0].missing_requirements, vec!["jq"]);
     }
+
+    #[tokio::test]
+    async fn oversized_manifest_is_rejected_without_loading_into_memory() {
+        let dir = tempfile::tempdir().unwrap();
+        let plugins_dir = dir.path().join("plugins");
+        let huge_dir = plugins_dir.join("huge");
+        std::fs::create_dir_all(&huge_dir).unwrap();
+        let oversized = " ".repeat((MAX_MANIFEST_BYTES as usize) + 16);
+        std::fs::write(huge_dir.join(MANIFEST_FILE_NAME), oversized).unwrap();
+
+        let dao = Arc::new(PluginStateDao::new(Arc::new(
+            Database::open_in_memory().unwrap(),
+        )));
+        let repo = make_repo(dir.path(), dao, Arc::new(|_| Vec::new()));
+        let plugins = repo.reload().await;
+        assert_eq!(plugins.len(), 1);
+        assert!(plugins[0].manifest.is_none());
+        assert!(matches!(
+            plugins[0].problem,
+            Some(PluginProblem::InvalidManifest(_))
+        ));
+    }
+
+    #[tokio::test]
+    async fn scanner_ignores_hidden_and_abnormal_directories() {
+        let dir = tempfile::tempdir().unwrap();
+        let plugins_dir = dir.path().join("plugins");
+        write_plugin(
+            &plugins_dir,
+            "good",
+            "com.example.good",
+            "1.0.0",
+            &[],
+            "macos",
+        );
+        write_plugin(
+            &plugins_dir,
+            ".git",
+            "com.example.git",
+            "1.0.0",
+            &[],
+            "macos",
+        );
+        #[cfg(unix)]
+        {
+            write_plugin(
+                &plugins_dir,
+                "bad\nname",
+                "com.example.ctrl",
+                "1.0.0",
+                &[],
+                "macos",
+            );
+        }
+
+        let dao = Arc::new(PluginStateDao::new(Arc::new(
+            Database::open_in_memory().unwrap(),
+        )));
+        let repo = make_repo(dir.path(), dao, Arc::new(|_| Vec::new()));
+        let plugins = repo.reload().await;
+        let names: Vec<String> = plugins.iter().map(LocalPlugin::directory_nam
```

**File**: `crates/crosspaste-plugin/src/requirements.rs` (modified, +74/-0)
```diff
@@ -71,6 +71,9 @@ pub fn find_missing_executables(
     requires
         .iter()
         .filter(|name| {
+            if !is_safe_requirement_entry(name) {
+                return true;
+            }
             let candidates: Vec<PathBuf> = if name.contains('/') || name.contains('\\') {
                 vec![PathBuf::from(name.as_str())]
             } else {
@@ -114,6 +117,45 @@ pub fn find_missing_executables(
         .collect()
 }
 
+/// Validates a `manifest.platforms.<os>.requires` entry before touching the filesystem so
+/// background scanning of disabled plugins cannot probe UNC/SMB shares, Win32 device paths,
+/// or CWD-relative traversal paths.
+fn is_safe_requirement_entry(name: &str) -> bool {
+    if name.is_empty()
+        || name.trim() != name
+        || name.chars().any(char::is_control)
+        || name == "."
+        || name == ".."
+        || name.starts_with("\\\\")
+        || name.starts_with("//")
+    {
+        return false;
+    }
+    if !name.contains('/') && !name.contains('\\') {
+        return !name.contains(':');
+    }
+    if name.ends_with(['/', '\\']) {
+        return false;
+    }
+    let path = Path::new(name);
+    if !path.is_absolute() {
+        return false;
+    }
+    for component in path.components() {
+        match component {
+            std::path::Component::ParentDir => return false,
+            std::path::Component::Prefix(prefix)
+                if !matches!(prefix.kind(), std::path::Prefix::Disk(_)) =>
+            {
+                return false;
+            }
+            _ => {}
+        }
+    }
+    // Reject `..` segments even across mixed separators on Unix.
+    !name.split(['/', '\\']).any(|segment| segment == "..")
+}
+
 fn is_executable_file(path: &Path, is_windows: bool) -> bool {
     let Ok(meta) = std::fs::metadata(path) else {
         return false;
@@ -248,4 +290,36 @@ mod tests {
             find_missing_executables(&["工具".to_owned(), "不存在".to_owned()], &env, true, &[]);
         assert_eq!(missing, vec!["不存在"]);
     }
+
+    #[test]
+    fn unsafe_requirement_entries_are_rejected_without_filesystem_probing() {
+        let dir = tempfile::tempdir().unwrap();
+        create_file(dir.path(), "tool", true);
+        let env = HashMap::from([("PATH".to_owned(), dir.path().to_string_lossy().into_owned())]);
+
+        let bad_entries: Vec<String> = [
+            "",
+            " ",
+            ".",
+            "..",
+            "../tool",
+            "./tool",
+            "bin/tool",
+            r"\\attacker.invalid\share\tool.exe",
+            "//attacker.invalid/share/tool",
+            r"\\.\pipe\crosspaste",
+            r"\\?\C:\Windows\System32\cmd.exe",
+            r"C:tool.exe",
+            r"\Windows\System32\cmd.exe",
+            "tool\0evil",
+            "tool\nevil",
+            "tool:ads",
+        ]
+        .into_iter()
+        .map(str::to_owned)
+        .collect();
+
+        let missing = find_missing_executables(&bad_entries, &env, cfg!(windows), &[]);
+        assert_eq!(missing, bad_entries);
+    }
 }
```

---

### Incident Patch 3: `8e94df97` (2026-12-30)
**Commit Message**: :bug: Harden QR-v3 slot revocation, disable undisplayed legacy tokens, and reject IPv4-mapped IPv6 hosts (#5508)

Harden three QR-v3 pairing security surfaces without altering frozen wire schemas or golden vectors:

- Close QR-v3 slot revocation TOCTOU windows across `qr/intent`, `proof`, and `commit`:
  - Track `QrTokenService` generation in `ActiveQrSecret` and `PairingSession.qr_generation`, and maintain bounded per-generation revocation (`BoundedTokenSet`) and proof-failure (`BoundedFailureMap`) maps cleared on `stop()`/`start()`, while allowing already-opened sessions to survive natural 30s+5s grace expiry.
  - Re-verify slot permission after inserting into `PairingSessionStore` (`create_acceptor_qr_session`), guard `PeerAlreadyActive` replacement with `cancel_pre_commit_if` under the existing session gate so `Committing` sessions are never aborted, check permission around `handle_proof_with_tls` / `complete_proof`, and atomically claim single-winner commit ownership via `begin_commit_if` + `try_claim_qr_commit` on `PeerConfirmed -> Committing` while preserving idempotent `Committing`/`Trusted` retries.
- Stop issuing or accepting undisplayed 6-digit `legacy_token` in `QrPaylo

**File**: `crates/crosspaste-app/src/pairing/protocol_service/acceptor.rs` (modified, +193/-22)
```diff
@@ -22,7 +22,7 @@ use super::{PairingProtocolV3Service, hex, short_id};
 use crate::net::sync_api::MAX_TRANSPORT_VERSION;
 use crate::pairing::DEFAULT_QR_SESSION_TTL_MILLIS;
 use crate::pairing::acceptance_window::ProofAttempt;
-use crate::pairing::qr_token_service::ActiveQrSecret;
+use crate::pairing::qr_token_service::{ActiveQrSecret, QrSessionDenial};
 use crate::pairing::rate_limiter::PairingAttemptSource;
 use crate::pairing::receipt_cache::{Lookup, Record};
 use crate::pairing::session::{PairingMode, PairingSession};
@@ -148,6 +148,7 @@ impl PairingProtocolV3Service {
                 role: PakeRole::Acceptor,
                 mode: PairingMode::ManualPin,
                 qr_token_id: None,
+                qr_generation: None,
                 request_id: hex(&intent.request_id),
                 peer_app_instance_id: intent.initiator_app_instance_id.clone(),
                 peer_display_name: intent.initiator_display_name.clone(),
@@ -319,6 +320,13 @@ impl PairingProtocolV3Service {
         ) && let Some(runtime) = self.runtime(&duplicate.session_id)
         {
             verify_session_tls_binding(duplicate.peer_tls_spki_sha256, observed_client_spki)?;
+            if duplicate.mode == PairingMode::Qr
+                && let Err(code) = self.check_qr_session_permit(&duplicate)
+            {
+                self.cancel_disallowed_qr_session(&duplicate.session_id)
+                    .await;
+                return Err(code);
+            }
             return Ok(runtime.current_offer.lock().await.clone());
         }
         // Key rate limiting by verified signing-key fingerprint + IP + global quota (never by a
@@ -341,7 +349,7 @@ impl PairingProtocolV3Service {
         .await
     }
 
-    async fn create_acceptor_qr_session(
+    pub(super) async fn create_acceptor_qr_session(
         self: &Arc<Self>,
         intent: &PairingQrIntentV3,
         intent_hash: &[u8; 32],
@@ -371,6 +379,7 @@ impl PairingProtocolV3Service {
         let mut replaced_peer_session = false;
         let mut session_id_collisions = 0;
         loop {
+            self.check_qr_slot_permit(&slot.qr_token_id, slot.generation)?;
             let session_id_bytes = random_bytes(SESSION_ID_SIZE);
             let session_id = hex(&session_id_bytes);
             let acceptor_nonce = random_bytes(NONCE_SIZE);
@@ -395,6 +404,7 @@ impl PairingProtocolV3Service {
                 role: PakeRole::Acceptor,
                 mode: PairingMode::Qr,
                 qr_token_id: Some(slot.qr_token_id),
+                qr_generation: Some(slot.generation),
                 request_id: hex(&intent.request_id),
                 peer_app_instance_id: intent.initiator_app_instance_id.clone(),
                 peer_display_name: intent.initiator_display_name.clone(),
@@ -430,6 +440,15 @@ impl PairingProtocolV3Service {
                 PairingSessionCreateResult::Created(_) => {
                     let offer = material.offer.clone();
                     self.register_qr_acceptor_runtime(&session_id, material.offer);
+                    // Post-insert re-check closes the TOCTOU window against concurrent
+                    // `consume_and_rotate`, proof-failure rotation, and `stop()`/`start()`.
+                    if let Err(code) = self.check_qr_slot_permit(&slot.qr_token_id, slot.generation)
+                    {
+                        self.session_store.cancel_pre_commit(&session_id).await;
+                        self.cleanup_runtime(&session_id);
+                        self.session_store.remove_terminal(&session_id);
+                        return Err(code);
+                    }
                     self.ensure_maintenance();
                     tracing::info!(
                         "pairing v3 QR session created session={} peerKey={} tlsBound={}",
@@ -441,6 +460,13 @@ impl PairingProtocolV3Service {
                 }
                 PairingSessionCreateResult::Duplicate(existing) => {
                     verify_session_tls_binding(existing.peer_tls_spki_sha256, bound_client_spki)?;
+                    if existing.mode == PairingMode::Qr
+                        && let Err(code) = self.check_qr_session_permit(&existing)
+                    {
+                        self.cancel_disallowed_qr_session(&existing.session_id)
+                            .await;
+                        return Err(code);
+                    }
                     return match self.runtime(&existing.session_id) {
                         Some(runtime) => Ok(runtime.current_offer.lock().await.clone()),
                         None => Err(PairingInvalidState),
@@ -450,13 +476,49 @@ impl PairingProtocolV3Service {
                     if replaced_peer_session {
                         return Err(PairingInvalidState);
                     }
-                    tracing::info!(
-                        "pairing v3 QR replacing stale session={}",
-                        short_id(&existing.session_id)
-                    );

```

**File**: `crates/crosspaste-app/src/pairing/protocol_service/initiator.rs` (modified, +2/-0)
```diff
@@ -119,6 +119,7 @@ impl PairingProtocolV3Service {
             role: PakeRole::Initiator,
             mode: PairingMode::ManualPin,
             qr_token_id: None,
+            qr_generation: None,
             request_id: hex(&intent.request_id),
             peer_app_instance_id: target_app_instance_id.to_owned(),
             peer_display_name: target_display_name.to_owned(),
@@ -315,6 +316,7 @@ impl PairingProtocolV3Service {
             role: PakeRole::Initiator,
             mode: PairingMode::Qr,
             qr_token_id: Some(uri.qr_token_id),
+            qr_generation: None,
             request_id: hex(&intent.request_id),
             peer_app_instance_id: uri.app_instance_id.clone(),
             peer_display_name: uri
```

**File**: `crates/crosspaste-app/src/pairing/protocol_service/mod.rs` (modified, +11/-0)
```diff
@@ -112,6 +112,13 @@ pub enum PairingV3RefreshResult {
     NetworkError(ClientApiError),
 }
 
+#[cfg(test)]
+pub(super) struct TestCommitPause {
+    pub(super) session_id: String,
+    pub(super) entered: Arc<tokio::sync::Notify>,
+    pub(super) release: Arc<tokio::sync::Notify>,
+}
+
 pub struct PairingProtocolV3Service {
     app_info: AppInfo,
     transport: Arc<dyn PairingV3Transport>,
@@ -133,6 +140,8 @@ pub struct PairingProtocolV3Service {
     acceptor_runtimes: Mutex<HashMap<String, Arc<AcceptorRuntime>>>,
     initiator_runtimes: Mutex<HashMap<String, Arc<InitiatorRuntime>>>,
     maintenance_task: Mutex<Option<JoinHandle<()>>>,
+    #[cfg(test)]
+    after_begin_commit_pause: Mutex<Option<TestCommitPause>>,
 }
 
 impl PairingProtocolV3Service {
@@ -169,6 +178,8 @@ impl PairingProtocolV3Service {
             acceptor_runtimes: Mutex::default(),
             initiator_runtimes: Mutex::default(),
             maintenance_task: Mutex::default(),
+            #[cfg(test)]
+            after_begin_commit_pause: Mutex::default(),
         }
     }
 
```

**File**: `crates/crosspaste-app/src/pairing/protocol_service/state_machine.rs` (modified, +1/-0)
```diff
@@ -837,6 +837,7 @@ mod tests {
             role: PakeRole::Acceptor,
             mode: crate::pairing::session::PairingMode::ManualPin,
             qr_token_id: None,
+            qr_generation: None,
             request_id: "req".into(),
             peer_app_instance_id: "initiator".into(),
             peer_display_name: "Phone".into(),
```

**File**: `crates/crosspaste-app/src/pairing/protocol_service/tests.rs` (modified, +941/-0)
```diff
@@ -1059,3 +1059,944 @@ async fn start_pairing_advertises_configured_local_display_name() {
     let acceptor_session = acceptor.session_store().get(&session_id).expect("session");
     assert_eq!(acceptor_session.peer_display_name, "DESKTOP-OFFICE");
 }
+
+struct QrAcceptorFixture {
+    acceptor: Arc<PairingProtocolV3Service>,
+    qr_service: Arc<QrTokenService>,
+    secure_io: Arc<crosspaste_storage::secure::SqlSecureDao>,
+}
+
+fn qr_acceptor_fixture(lifetime_millis: i64, grace_millis: i64) -> QrAcceptorFixture {
+    use crosspaste_core::platform::Platform;
+    use crosspaste_crypto::pairing::key_fingerprint;
+    use crosspaste_storage::Database;
+    use crosspaste_storage::secure::SqlSecureDao;
+
+    use crate::app_info_factory::create_app_info;
+    use crate::endpoint_info_factory::EndpointInfoFactory;
+    use crate::net::network_interface::{
+        DiscoverySelection, NetworkInterfaceInfo, NetworkInterfaceService,
+    };
+    use crate::net::sync_info_factory::SyncInfoFactory;
+    use crate::pairing::acceptance_window::WindowOpenSource;
+    use crate::pairing::qr_token_service::QrTokenService;
+
+    let clock = crate::pairing::system_clock();
+    let secure_io = Arc::new(SqlSecureDao::new(Arc::new(
+        Database::open_in_memory().unwrap(),
+    )));
+    let acceptor_keys = Arc::new(SecureKeyPair::generate());
+    let sign_fp = key_fingerprint::sha256(&acceptor_keys.sign_public_key_bytes());
+    let interfaces = Arc::new(NetworkInterfaceService::with_enumerate(
+        DiscoverySelection {
+            enable_discovery: true,
+            network_interfaces: Vec::new(),
+        },
+        Box::new(|| {
+            vec![NetworkInterfaceInfo {
+                name: "en0".into(),
+                host_address: "192.168.1.42".into(),
+                network_prefix_length: 24,
+                is_likely_virtual: false,
+                kind: Default::default(),
+            }]
+        }),
+    ));
+    let (_port_tx, port_rx) = tokio::sync::watch::channel(13129u16);
+    let endpoint = EndpointInfoFactory::new(
+        port_rx,
+        Platform {
+            name: Platform::MACOS.into(),
+            arch: "aarch64".into(),
+            bit_mode: 64,
+            version: "15.0".into(),
+        },
+    );
+    let sync_info_factory = Arc::new(SyncInfoFactory::new(
+        create_app_info(ACCEPTOR_ID.into()),
+        endpoint,
+    ));
+    let qr_service = Arc::new(
+        QrTokenService::with_lifetime(
+            interfaces,
+            sync_info_factory,
+            lifetime_millis,
+            clock.clone(),
+        )
+        .with_grace_millis(grace_millis)
+        .with_sign_key_fingerprint(sign_fp),
+    );
+    let window = Arc::new(PairingAcceptanceWindow::with_defaults(clock.clone()));
+    window.open(WindowOpenSource::Local, 60_000);
+    let acceptor = Arc::new(
+        PairingProtocolV3Service::new(
+            AppInfo {
+                app_instance_id: ACCEPTOR_ID.into(),
+                app_version: "3.0.0".into(),
+                app_revision: "Unknown".into(),
+                user_name: "Acceptor".into(),
+                pairing_version: Some(3),
+                max_transport_version: None,
+                tls_cert_spki_sha256: None,
+            },
+            Arc::new(PeerTransport::default()),
+            Arc::new(Spake2PakeProvider::new()),
+            Arc::new(PairingReceiptCache::with_defaults(clock.clone())),
+            Arc::new(PairingRateLimiter::with_defaults(clock.clone())),
+            Arc::new(SecureStore::new(acceptor_keys, secure_io.clone())),
+            Arc::new(PairingSessionStore::with_defaults(clock.clone())),
+            window,
+            Arc::new(|| true),
+            PairingV3Timings::default(),
+            clock,
+        )
+        .with_qr_token_service(qr_service.clone()),
+    );
+    QrAcceptorFixture {
+        acceptor,
+        qr_service,
+        secure_io,
+    }
+}
+
+async fn wait_for_next_qr_slot(
+    qr_service: &QrTokenService,
+    previous: Option<[u8; QR_TOKEN_ID_SIZE]>,
+) -> crate::pairing::qr_token_service::ActiveQrSecret {
+    let mut rx = qr_service.subscribe();
+    tokio::time::timeout(Duration::from_secs(2), async {
+        loop {
+            if let Some(slot) = qr_service.current_qr_slot_for_test()
+                && previous.is_none_or(|prev| slot.qr_token_id != prev)
+            {
+                return slot;
+            }
+            rx.changed().await.unwrap();
+        }
+    })
+    .await
+    .expect("active QR slot")
+}
+
+struct QrPeerHelper {
+    id: String,
+    keys: Arc<SecureKeyPair>,
+    pake_provider: Arc<Spake2PakeProvider>,
+}
+
+impl QrPeerHelper {
+    fn new(id: &str) -> Self {
+        Self {
+            id: id.into(),
+            keys: Arc::new(SecureKeyPair::generate()),
+            pake_provider: Arc::new(Spake2PakeProvider::new()),
+        }
+    }
+
+    fn signed_qr_intent(
+        &self,
+        qr_token_id: [u8; QR_TOKEN_ID_
```

**File**: `crates/crosspaste-app/src/pairing/qr_token_service.rs` (modified, +558/-68)
```diff
@@ -3,15 +3,19 @@
 //!
 //! While active (the Pairing Code page is visible), each 30-second rotation generates:
 //! - a 6-digit legacy bearer token (`0..1_000_000`) for backward-compatible `POST /sync/trust`
-//!   during Phase 1 / Phase 2;
+//!   only when rendering [`QrPayloadFormat::LegacyBase64`] (disabled in
+//!   [`QrPayloadFormat::PairingV3Uri`] mode so no undisplayed 6-digit token is accepted);
 //! - an 8-byte `qr_token_id` (`qid`) and a 128-bit CSPRNG `qr_secret` (`s`, 22-char Base64URL)
 //!   backing `POST /sync/pairing/v3/qr/intent` (SPAKE2/P-256 + optional TLS v4 SPKI pinning).
 //!
 //! Normal 30-second rotations move the outgoing slot into a short 5-second `grace_slot` so scans
 //! near the countdown boundary succeed without spurious failures. Completing a QR-v3 commit or
-//! exhausting a slot's proof-failure threshold immediately drops the slot without grace and
-//! rotates a fresh QR code. Stopping the service immediately clears and zeroizes all slots.
+//! exhausting a slot's proof-failure threshold immediately drops the slot without grace, records
+//! its `qr_token_id` in the bounded revocation set for the current generation, and rotates a fresh
+//! QR code. Stopping the service immediately clears and zeroizes all slots, bumps the generation,
+//! and clears the revocation set.
 
+use std::collections::{HashMap, HashSet, VecDeque};
 use std::sync::{Arc, Mutex};
 use std::time::Duration;
 
@@ -40,6 +44,11 @@ pub const QR_GRACE_MILLIS: i64 = 5 * 1000;
 /// Consecutive QR-v3 proof failures against one QR slot before it is rotated immediately.
 pub const MAX_QR_SLOT_PROOF_FAILURES: u32 = 3;
 
+/// Maximum number of explicitly revoked `qr_token_id` entries retained for the active
+/// `QrTokenService` generation (FIFO eviction prevents unbounded growth while covering every
+/// concurrent session within the 60-second QR session TTL).
+const MAX_REVOKED_QR_TOKENS: usize = 256;
+
 /// Environment variable allowing developers/testers to opt into `crosspaste://pair?v=1&...`
 /// QR output during Phase 1 (`CROSSPASTE_QR_FORMAT=uri`). Default stays `LegacyBase64`.
 pub const ENV_QR_FORMAT: &str = "CROSSPASTE_QR_FORMAT";
@@ -73,6 +82,16 @@ pub struct QrTokenState {
     pub expires_at: i64,
 }
 
+/// Why an active or in-flight QR-v3 session is no longer permitted to proceed.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum QrSessionDenial {
+    /// The local Pairing Code QR screen is currently closed.
+    Inactive,
+    /// The QR slot was explicitly revoked (commit consumption or repeated proof failures) or
+    /// belongs to an earlier `QrTokenService` generation.
+    SlotInvalidated,
+}
+
 /// Active QR-v3 secret snapshot returned to `PairingProtocolV3Service` when matching an inbound
 /// `POST /sync/pairing/v3/qr/intent`.
 #[derive(Clone)]
@@ -82,29 +101,99 @@ pub struct ActiveQrSecret {
     pub tls_spki_bound: bool,
     pub expires_at: i64,
     pub expires_at_mono: tokio::time::Instant,
+    pub generation: u64,
 }
 
 struct QrSlot {
-    legacy_token: i32,
+    legacy_token: Option<i32>,
     qr_token_id: [u8; QR_TOKEN_ID_LEN],
     qr_secret: Zeroizing<String>,
     tls_spki_bound: bool,
     expires_at: i64,
     expires_at_mono: tokio::time::Instant,
     grace_until_mono: Option<tokio::time::Instant>,
-    proof_failures: u32,
     qr_uri: Option<String>,
 }
 
 impl QrSlot {
-    fn to_active_secret(&self) -> ActiveQrSecret {
+    fn to_active_secret(&self, generation: u64) -> ActiveQrSecret {
         ActiveQrSecret {
             qr_token_id: self.qr_token_id,
             secret: self.qr_secret.clone(),
             tls_spki_bound: self.tls_spki_bound,
             expires_at: self.expires_at,
             expires_at_mono: self.expires_at_mono,
+            generation,
+        }
+    }
+}
+
+#[derive(Default)]
+struct BoundedTokenSet {
+    order: VecDeque<[u8; QR_TOKEN_ID_LEN]>,
+    set: HashSet<[u8; QR_TOKEN_ID_LEN]>,
+}
+
+impl BoundedTokenSet {
+    fn contains(&self, token_id: &[u8; QR_TOKEN_ID_LEN]) -> bool {
+        self.set.contains(token_id)
+    }
+
+    fn insert(&mut self, token_id: [u8; QR_TOKEN_ID_LEN]) {
+        if !self.set.insert(token_id) {
+            return;
+        }
+        if self.order.len() >= MAX_REVOKED_QR_TOKENS
+            && let Some(evicted) = self.order.pop_front()
+        {
+            self.set.remove(&evicted);
+        }
+        self.order.push_back(token_id);
+    }
+
+    fn clear(&mut self) {
+        self.order.clear();
+        self.set.clear();
+    }
+}
+
+#[derive(Default)]
+struct BoundedFailureMap {
+    order: VecDeque<[u8; QR_TOKEN_ID_LEN]>,
+    counts: HashMap<[u8; QR_TOKEN_ID_LEN], u32>,
+}
+
+impl BoundedFailureMap {
+    fn get(&self, token_id: &[u8; QR_TOKEN_ID_LEN]) -> u32 {
+        self.counts.get(token_id).copied().unwrap_or(0)
+    }
+
+    fn increment(&mut self, token_id: [u8; QR_TOKEN_ID_LEN]) -> u32 {
+        if let Some(count) = self.counts.get_mut(&token_id) {
+            *count = count.sa
```

**File**: `crates/crosspaste-app/src/pairing/session.rs` (modified, +3/-0)
```diff
@@ -36,6 +36,9 @@ pub struct PairingSession {
     pub mode: PairingMode,
     /// Present for [`PairingMode::Qr`] sessions: the 8-byte `qid` bound into `negotiated_capabilities`.
     pub qr_token_id: Option<[u8; QR_TOKEN_ID_SIZE]>,
+    /// Present for acceptor-role [`PairingMode::Qr`] sessions: the `QrTokenService` generation
+    /// that issued `qr_token_id`, used to reject sessions across stop/restart cycles.
+    pub qr_generation: Option<u64>,
     pub request_id: String,
     pub peer_app_instance_id: String,
     pub peer_display_name: String,
```

**File**: `crates/crosspaste-app/src/pairing/session_store/engine.rs` (modified, +1/-0)
```diff
@@ -373,6 +373,7 @@ mod tests {
             role: PakeRole::Acceptor,
             mode: crate::pairing::session::PairingMode::ManualPin,
             qr_token_id: None,
+            qr_generation: None,
             request_id: format!("req-{id}"),
             peer_app_instance_id: format!("peer-{id}"),
             peer_display_name: format!("Device {id}"),
```

#### Recent Merged Pull Requests:
- **PR #5537** (2027-01-01): :construction_worker: Trim unused Windows App SDK 1.8 AI/ML/Widgets/DWrite DLLs via modular packages (@guiyanakuang)
- **PR #5536** (2026-12-31): :hammer: Split large shell files across Linux, Windows, and macOS (@guiyanakuang)
- **PR #5535** (2026-12-31): :hammer: Backport sync target planner, remote paste ingest, and DeviceUiModel (#5486) (@guiyanakuang)
- **PR #5534** (2026-12-31): :bug: Exclude Store MSIX from GitHub Releases and fix Linux Bubble Editor initial focus (@guiyanakuang)
- **PR #5533** (2026-12-31): :bug: Harden v3.0.1 config recovery, SQLite pool isolation, Office native formats sync, SMAppService UI sync, and Windows drag-drop handlers (@guiyanakuang)
- **PR #5532** (2026-12-31): :bug: Harden crosspaste-plugin command path, env inheritance, manifest loading, and openUrl boundaries (@guiyanakuang)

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

## X. :bug: Harden v3.0.1 config recovery, SQLite pool, native formats sync, SMAppServ

**RULE**:
When implementing operations in `apps/macos/Sources/CrossPasteCore/Stores/SettingsStore.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `624a4bf0`: :bug: Harden v3.0.1 config recovery, SQLite pool, native formats sync, SMAppService UI, and Windows drag-drop. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/macos/Sources/CrossPasteCore/Stores/SettingsStore.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    private var lastErrorWasLaunchAtLogin: Bool = false
        self.lastErrorWasLaunchAtLogin = false
            lastErrorWasLaunchAtLogin = false
            lastErrorWasLaunchAtLogin = patch.enableAutoStartUp != nil
    /// Reconciles `enableAutoStartUp` against live macOS `SMAppService.mainApp.status` off the
    /// main thread so changes made in System Settings > General > Login Items & Extensions (such
    /// as approving a `RequiresApproval` login item or manually toggling CrossPaste) reflect
    /// immediately when Settings opens or the app returns to the foreground.
    public func refreshLaunchAtLogin() {
        guard let host else { return }
        let previousEnabled = snapshot.enableAutoStartUp
        DispatchQueue.global(qos: .utility).async { [weak self] in
            guard let next = try? host.refreshLaunchAtLogin() else { return }
            Task { @MainActor [weak self] in
                guard let self else { return }
                self.applySnapshot(next, enforceMonotonicRevision: true)
                if self.lastErrorWasLaunchAtLogin
                    && (next.enableAutoStartUp || next.enableAutoStartUp != previousEnabled)
                {
      
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `624a4bf0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
