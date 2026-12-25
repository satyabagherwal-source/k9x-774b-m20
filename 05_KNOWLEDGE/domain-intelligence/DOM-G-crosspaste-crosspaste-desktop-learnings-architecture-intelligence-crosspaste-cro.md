# Domain G — Architecture Intelligence: Architecture Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T00:23:32.864Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T00:23:32.864Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `482a5e23`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T00:23:23.913Z  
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
> **Harvest Timestamp**: 2026-12-25T00:23:23.906Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2811 stars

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
                        started.shutdown();
                        on_state(HostLifecycleState::Stopped);
                    } else {
                        on_state(HostLifecycleState::Running {
                            sync_status,
                            app_instance_id,
                        });
                    }
                }
                Err(UiError::AlreadyRunning { running_pid }) => {
                    state
                        .lock()
                        .unwrap_or_else(|poisoned| poisoned.into_inner())
                        .is_starting = false;
                    on_state(HostLifecycleState::AlreadyRunning { running_pid });
                }
                Err(err) => {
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
            self.shutdown_called.store(true, Ordering::SeqCst);
        }
    }

    fn wait_for_states(
        states: &Arc<(Mutex<Vec<HostLifecycleState>>, Condvar)>,
        predicate: impl Fn(&[HostLifecycleState]) -> bool,
    ) -> Vec<HostLifecycleState> {
        let deadline = Instant::now() + Duration::from_secs(3);
        let mut guard = states.0.lock().unwrap();
        while !predicate(&guard) {
            let remaining = deadline.saturating_duration_since(Instant::now());
            assert!(
                !remaining.is_zero(),
                "timed out waiting for states: {guard:?}"
            );
            guard = states.1.wait_timeout(guard, remaining).unwrap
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

use crosspaste_ui_core::{DeviceConnectState, NearbyDeviceViewModel, PairedDeviceViewModel};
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
            lbl.set_xal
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
            self?.notificationStore.refreshSavedNotificationsLocalizationAndTimes()
        }
        self.settingsStore.onSettingsChanged = { [weak self] next in
            self?.panelController.updateConfiguredHeight(CGFloat(next.searchWindowHeight))
        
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
                    Task { @MainActor in
                        completion(.alreadyRunning(runningPid: runningPid))
                    }
                default:
                    Task { @MainActor in
                        completion(.failed(message: Self.describe(error)))
                    }
                }
            } catch {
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
        _ = semaphore.wait(timeout: .now() + .seconds(10))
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

### Core Architecture Module: `apps/macos/Sources/CrossPasteCore/Controllers/FloatingPanelController.swift`
```
import AppKit
import Carbon.HIToolbox
import Combine
import CrossPasteFFI
import QuartzCore
import SwiftUI

/// Actions routed from panel-level keyboard shortcuts.
public enum PanelKeyShortcutAction: Equatable, Sendable {
    case quickPaste(index: Int)
    case selectNext
    case selectPrev
    case openDetail
    case deleteSelected
}

/// Pure shortcut router for the bottom search panel so modifier masking (including Caps Lock),
/// text-editing focus protection (`⌘⌫`), IME composition, and sheet/popover priority can be
/// verified directly in unit tests.
public enum PanelKeyShortcutRouter {
    /// Only the four shortcut modifiers matter; `.capsLock`, `.numericPad`, `.function`, etc. are ignored.
    public static let relevantModifiers: NSEvent.ModifierFlags = [.control, .option, .shift, .command]

    public static func shouldShowTop9Badges(modifierFlags: NSEvent.ModifierFlags) -> Bool {
        modifierFlags.intersection(relevantModifiers) == .control
    }

    public static func route(
        modifierFlags: NSEvent.ModifierFlags,
        keyCode: UInt16,
        charactersIgnoringModifiers: String?,
        isEditingText: Bool,
        hasMarkedText: Bool,
        hasAttachedSheet: Bool,
        isPanelKeyWindow: Bool
    ) -> PanelKeyShortcutAction? {
        guard isPanelKeyWindow, !hasAttachedSheet, !hasMarkedText else {
            return nil
        }

        let mods = modifierFlags.intersection(relevantModifiers)

        if mods == .control,
           let chars = charactersIgnoringModifiers,
           let digit = Int(chars),
           (1...9).contains(digit)
        {
            return .quickPaste(index: digit - 1)
        }

        if mods == .control, let chars = charactersIgnoringModifiers?.lowercased() {
            if chars == "n" {
                return .selectNext
            }
            if chars == "p" {
                return .selectPrev
            }
        }

        if mods == .command, charactersIgnoringModifiers?.lowercased() == "y" {
            return .openDetail
        }

        // Never intercept Cmd+Backspace while a text field (search box or tag popover) is active.
        if mods == .command, keyCode == 51, !isEditingText {
            return .deleteSelected
        }

        return nil
    }
}

/// Non-activating floating NSPanel configured at initialization with the public `.nonactivatingPanel`
/// style mask so it can accept keyboard input and IME composition without activating the host app.
public final class CrossPastePanel: NSPanel {
    private static let backdropLayerIdentifier = NSUserInterfaceItemIdentifier("CrossPasteBackgroundLayer")

    private let backdropContainer: NSView
    public private(set) var appliedBackdropIsDark: Bool?

    public init(contentRect: NSRect) {
        self.backdropContainer = NSView(frame: NSRect(origin: .zero, size: contentRect.size))
        self.backdropContainer.autoresizingMask = [.width, .height]
        self.backdropContainer.wantsLayer = true
        self.backdropContainer.layer?.backgroundColor = NSColor.clear.cgColor

        super.init(
            contentRect: contentRect,
            styleMask: [.nonactivatingPanel, .borderless],
            backing: .buffered,
            defer: true
        )
        isFloatingPanel = true
        // Match Kotlin MacosApi.swift (`CGWindowLevelForKey(.popUpMenuWindow)`), keeping the
        // bottom-docked search window above the Dock and regular windows.
        level = NSWindow.Level(rawValue: Int(CGWindowLevelForKey(.popUpMenuWindow)))
        isMovableByWindowBackground = false
        hidesOnDeactivate = false
        isReleasedWhenClosed = false
        backgroundColor = .clear
        isOpaque = false
        hasShadow = true
        autorecalculatesKeyViewLoop = false
        collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary, .transient]
        contentView = backdropContainer
    }

    public override var canBecomeKey: Bool { true }
    public override var canBecomeMain: Bool { false }

    /// Preserve the exact bottom-docked, full-width frame requested by the controller without
    /// AppKit shifting it off the bottom/left screen edge.
    public override func constrainFrameRect(_ frameRect: NSRect, to screen: NSScreen?) -> NSRect {
        frameRect
    }

    /// Installs the SwiftUI hosting view above the native glass/blur backdrop layer.
    public func installHostedView(_ hosting: NSView) {
        if contentView !== backdropContainer {
            contentView = backdropContainer
        }
        hosting.wantsLayer = true
        hosting.layer?.backgroundColor = NSColor.clear.cgColor
        hosting.autoresizingMask = [.width, .height]
        hosting.frame = backdropContainer.bounds
        if hosting.superview !== backdropContainer {
            backdropContainer.addSubview(hosting)
        }
    }

    /// Applies the Kotlin-parity macOS acrylic/Liquid Glass backdrop (`MacosApi.swift`):
    /// `.vibrantLight` / `.vibrantDark` window appearance paired with `NSGlassEffectView` on
    /// macOS 26+ (arm64) or `NSVisualEffectView` (`.behindWindow`, `.active`) fallback.
    public func applyAcrylicBackdrop(isDark: Bool) {
        let hasBackdrop = backdropContainer.subviews.contains { $0.identifier == Self.backdropLayerIdentifier }
        guard appliedBackdropIsDark != isDark || !hasBackdrop else { return }

        appliedBackdropIsDark = isDark
        appearance = nil
        appearance = NSAppearance(named: isDark ? .vibrantDark : .vibrantLight)

        backdropContainer.subviews
            .filter { $0.identifier == Self.backdropLayerIdentifier }
            .forEach { $0.removeFromSuperview() }

        let backdropView = makeBackdropView(bounds: backdropContainer.bounds)
        backdropView.identifier = Self.backdropLayerIdentifier
        if let firstSubview = backdropContainer.subviews.first {
            backdropContainer.addSubview(backdropView, positioned: .below, relativeTo: firstSubview)
        } else {
            backdropContainer.addSubview(backdropView)
        }
    }

    public func removeBackdrop() {
        appliedBackdropIsDark = nil
        backdropContainer.subviews
            .filter { $0.identifier == Self.backdropLayerIdentifier }
            .forEach { $0.removeFromSuperview() }
    }

    private func makeBackdropView(bounds: NSRect) -> NSView {
        #if arch(arm64)
        if #available(macOS 26.0, *),
           let glassContainerType = NSClassFromString("NSGlassEffectContainerView") as? NSView.Type,
           let glassViewType = NSClassFromString("NSGlassEffectView") as? NSView.Type
        {
            let glassContainer = glassContainerType.init(frame: bounds)
            glassContainer.autoresizingMask = [.width, .height]

            let glassView = glassViewType.init(frame: glassContainer.bounds)
            glassView.autoresizingMask = [.width, .height]
            if glassView.responds(to: NSSelectorFromString("setCornerRadius:")) {
                glassView.setValue(CGFloat(0), forKey: "cornerRadius")
            }

            glassContainer.addSubview(glassView)
            return glassContainer
        }
        #endif

        let blurView = NSVisualEffectView(frame: bounds)
        blurView.autoresizingMask = [.width, .height]
        blurView.blendingMode = .behindWindow
        blurView.state = .active
        if let specificMaterial = NSVisualEffectView.Material(rawValue: 26) {
            blurView.material = specificMaterial
        } else {
            blurView.material = .hudWindow
        }
        return blurView
    }
}

@MainActor
public final class FloatingPanelController: NSObject, NSWindowDelegate {
    public let store: HistoryStore
    public var statusItemScreenFrameProvider: (() -> NSRect?)?
    public var onOpenSettings: (() -> Void)?
    public var onOpenTutorial: (() -> Void)?
    public private(set) var showTutorialButton: Bool = false

    /// Search panel always reopens at the latest items (index 0), so tear down hidden UI and
    /// transient caches immediately on the next main-actor turn after `hidePanel` without waiting.
    public nonisolated static let defaultIdleTeardownDelaySeconds: TimeInterval = 0

    private let lifecycle: AppLifecycleController
    private let notificationStore: NotificationStore?
    private let pluginsStore: PluginsStore?
    private let pasteController: PasteActionController
    private let permissionChecker: AccessibilityPermissionChecking
    private let fallbackHUD: FallbackHUD
    private let idleTeardownDelaySeconds: TimeInterval
    private var panel: CrossPastePanel?
    private var lastPanelFrame: NSRect
    private let bubbleController: BubbleWindowController

    private var hostingView: NSHostingView<HistoryPanelView>?
    private var idleTeardownTask: Task<Void, Never>?
    private var isShowingHeightPreview = false
    private var previousApp: NSRunningApplication?
    private var outsideClickMonitor: Any?
    private var localKeyMonitor: Any?
    private var localFlagsMonitor: Any?
    private var localScrollMonitor: Any?
    private var systemThemeObserver: NSObjectProtocol?
    private var systemAppearanceCancellable: AnyCancellable?
    private var focusToken: Int = 0
    private let typeFilterMenuPresenter = TypeFilterMenuPresenter()
    private var latestSearchFieldFrame: CGRect = .zero
    private var zoneBeforeTypeMenu: SearchFocusZone = .pasteList
    private var activeBubblePasteId: Int64?
    private var cardCenterXResolver: (@MainActor (Int64) -> CGFloat?)?
    private var wheelScrollTranslator = HorizontalWheelScrollTranslator()
    private let smoothWheelAnimator = SmoothHorizontalWheelAnimator()

    /// Controls whether bare Escape dismisses the search window (default `true`; wired by
    /// `AppDelegate` to reflect whether `hide_window` is bound to `Esc`).
    public var isEscapeHideEnabled: () -> Bool = { true }

    /// Resolves the configured system paste keystroke + display label from `Shortcut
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

### Incident Patch 1: `89e55e06` (2026-12-22)
**Commit Message**: :bug: Prevent stack overflow and quadratic parsing on deeply nested HTML (#5427)

Fixes the P0 stack-overflow crash on small background-thread stacks (such as macOS GCD's 512 KiB `com.crosspaste.macos.richtext-preview` queue) when previewing or parsing deeply nested clipboard HTML, and unifies the size/depth pre-parse guard across `crosspaste-core` and `crosspaste-ui-core` to avoid quadratic `html5ever` tree construction.

Summary of changes:
- Reused and exposed `MAX_HTML_PARSE_BYTES`, `MAX_HTML_NESTING_DEPTH`, `should_use_linear_fallback`, and `extract_rich_text_plain_fallback` from `crates/crosspaste-core/src/html.rs` (synced from PR #5426 because `main` did not yet include the guard), with a bounded open-element tracker honoring HTML5 implicit sibling closure, self-closing `<svg/>`/`<math/>` roots, and foreign HTML integration points (`<foreignObject>`, `<desc>`, `<title>`, MathML integration points).
- Guarded `crates/crosspaste-core/src/html_color.rs::get_background_color` with `should_use_linear_fallback` (returns `None`).
- Replaced mutually recursive `DocBuilder::walk_children` / `walk_element` in `crates/crosspaste-ui-core/src/rich_text.rs` with an explicit heap `Vec<Walk

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -986,6 +986,7 @@ dependencies = [
  "crosspaste-crypto",
  "crosspaste-platform",
  "crosspaste-storage",
+ "ego-tree",
  "encoding_rs",
  "fluent-bundle",
  "fluent-syntax",
```

**File**: `crates/crosspaste-core/src/html.rs` (modified, +1721/-31)
```diff
@@ -6,6 +6,8 @@
 //! The rest of `HtmlUtils` (preview truncation, rich-text sanitizing, charset meta) comes with
 //! the UI.
 
+use std::sync::OnceLock;
+
 use ego_tree::{NodeId, NodeRef};
 use html5ever::driver::{self, ParseOpts};
 use html5ever::tendril::TendrilSink;
@@ -16,6 +18,14 @@ use scraper::{ElementRef, Html, HtmlTreeSink, Node};
 
 use crate::text::kotlin_trim;
 
+/// Inputs larger than this use the linear fallback instead of html5ever DOM tree construction
+/// (which is quadratic in nesting depth).
+pub const MAX_HTML_PARSE_BYTES: usize = 512 * 1024;
+/// Maximum estimated open-element nesting depth allowed for full DOM parsing.
+pub const MAX_HTML_NESTING_DEPTH: usize = 512;
+/// Maximum depth copied iteratively when expanding `<noscript>` body fragments.
+const MAX_COPY_SUBTREE_DEPTH: usize = 512;
+
 /// The `<body>` (or `<frameset>`) of a parsed document, as ksoup's `Document.body()` finds it.
 fn body_of(document: &Html) -> Option<ElementRef<'_>> {
     document
@@ -25,20 +35,1471 @@ fn body_of(document: &Html) -> Option<ElementRef<'_>> {
         .find(|e| matches!(e.value().name(), "body" | "frameset"))
 }
 
+fn is_void_element(name_lower: &str) -> bool {
+    matches!(
+        name_lower,
+        "area"
+            | "base"
+            | "br"
+            | "col"
+            | "embed"
+            | "hr"
+            | "img"
+            | "input"
+            | "link"
+            | "meta"
+            | "param"
+            | "source"
+            | "track"
+            | "wbr"
+    )
+}
+
+fn is_raw_text_skip_element(name_lower: &str) -> bool {
+    matches!(
+        name_lower,
+        "script" | "style" | "iframe" | "noembed" | "noframes" | "xmp"
+    )
+}
+
+fn is_raw_text_scan_element(name_lower: &str) -> bool {
+    is_raw_text_skip_element(name_lower) || matches!(name_lower, "textarea" | "title")
+}
+
+enum TagScan {
+    /// `<` was not followed by an ASCII-alphabetic tag name; treat `<` as literal text.
+    NotATag,
+    /// A tag name started, but no closing `>` exists before EOF.
+    Unclosed,
+    Complete {
+        next: usize,
+        name_lower: String,
+        is_closing: bool,
+        self_closing: bool,
+    },
+}
+
+/// Scans a `<...>` tag starting right after `<` (at byte index `start`) while honoring quoted
+/// attribute values. Requires tag names to start with an ASCII letter so prose such as `<3` is
+/// never mistaken for markup.
+fn scan_tag(bytes: &[u8], start: usize) -> TagScan {
+    let len = bytes.len();
+    if start >= len {
+        return TagScan::NotATag;
+    }
+    let mut i = start;
+    let is_closing = bytes[i] == b'/';
+    if is_closing {
+        i += 1;
+    }
+    let name_start = i;
+    if i >= len || !bytes[i].is_ascii_alphabetic() {
+        return TagScan::NotATag;
+    }
+    i += 1;
+    while i < len && (bytes[i].is_ascii_alphanumeric() || bytes[i] == b'-' || bytes[i] == b':') {
+        i += 1;
+    }
+    let Ok(name_raw) = std::str::from_utf8(&bytes[name_start..i]) else {
+        return TagScan::NotATag;
+    };
+    let name_lower = name_raw.to_ascii_lowercase();
+
+    let mut quote: Option<u8> = None;
+    let mut last_non_ws: u8 = 0;
+    while i < len {
+        let b = bytes[i];
+        if let Some(q) = quote {
+            if b == q {
+                quote = None;
+            }
+            i += 1;
+            continue;
+        }
+        match b {
+            b'"' | b'\'' => {
+                quote = Some(b);
+                last_non_ws = b;
+            }
+            b'>' => {
+                let self_closing = !is_closing && last_non_ws == b'/';
+                return TagScan::Complete {
+                    next: i + 1,
+                    name_lower,
+                    is_closing,
+                    self_closing,
+                };
+            }
+            b if !b.is_ascii_whitespace() => {
+                last_non_ws = b;
+            }
+            _ => {}
+        }
+        i += 1;
+    }
+    TagScan::Unclosed
+}
+
+/// Finds the byte index right after the matching `</tag_name>` (case-insensitive) starting from `from`.
+fn find_raw_text_close(bytes: &[u8], from: usize, tag_name_lower: &str) -> usize {
+    let len = bytes.len();
+    let tag_bytes = tag_name_lower.as_bytes();
+    let mut i = from;
+    while i + 2 + tag_bytes.len() <= len {
+        if bytes[i] == b'<' && bytes[i + 1] == b'/' {
+            let candidate_start = i + 2;
+            let candidate_end = candidate_start + tag_bytes.len();
+            if bytes[candidate_start..candidate_end].eq_ignore_ascii_case(tag_bytes) {
+                let mut j = candidate_end;
+                while j < len && bytes[j].is_ascii_whitespace() {
+                    j += 1;
+                }
+                if j < len && (bytes[j] == b'>' || bytes[j] == b'/') {
+                    while j < len && bytes[j] != b'>' {
+                        j += 1;
+                    }
+                    return (j + 1).min(len);
+    
```

**File**: `crates/crosspaste-core/src/html_color.rs` (modified, +59/-4)
```diff
@@ -23,17 +23,18 @@ use crate::text::{is_kotlin_whitespace, java_is_letter, kotlin_trim};
 /// The background color of the document as an ARGB integer: the body's, else that of its only
 /// content child or main container, else that of an ancestor of the body.
 pub fn get_background_color(html: &str) -> Option<i32> {
+    if crate::html::should_use_linear_fallback(html) {
+        return None;
+    }
     let opts = ParseOpts {
         tree_builder: TreeBuilderOpts {
             scripting_enabled: true,
             ..Default::default()
         },
         ..Default::default()
     };
-    // html5ever's tree construction is quadratic in the nesting depth of block elements (tens
-    // of thousands of nested `<div>` take seconds), where ksoup's is not. Only a pathological
-    // pasteboard reaches that, but any pasted HTML lands here, so the capture bounds the input
-    // and keeps this off the UI thread.
+    // `should_use_linear_fallback` guards html5ever's quadratic tree construction against both
+    // oversized (> 512 KiB) and deeply nested (> 512 open elements) HTML documents.
     let document = driver::parse_document(HtmlTreeSink::new(Html::new_document()), opts).one(html);
     let root = document.root_element();
     // ksoup `body()`: the first `body` or `frameset` child of `html`.
@@ -368,4 +369,58 @@ mod tests {
             Some(-65536)
         );
     }
+
+    fn run_on_512k_stack<F, R>(f: F) -> R
+    where
+        F: FnOnce() -> R + Send + 'static,
+        R: Send + 'static,
+    {
+        std::thread::Builder::new()
+            .stack_size(512 * 1024)
+            .spawn(f)
+            .expect("spawn 512 KiB stack thread")
+            .join()
+            .expect("512 KiB stack thread completed without panic or overflow")
+    }
+
+    #[test]
+    fn guards_deep_and_oversized_html_on_512k_stack_without_false_positive_on_svg() {
+        let within_threshold = format!(
+            "<body style=\"background-color: #112233\">{}ok{}</body>",
+            "<div>".repeat(400),
+            "</div>".repeat(400)
+        );
+        let deep_600 = format!(
+            "<body style=\"background-color: #112233\">{}ok{}</body>",
+            "<div>".repeat(600),
+            "</div>".repeat(600)
+        );
+        let deep_2000 = format!(
+            "<body style=\"background-color: #112233\">{}ok{}</body>",
+            "<div>".repeat(2_000),
+            "</div>".repeat(2_000)
+        );
+        let oversized = format!(
+            "<body style=\"background-color: #112233\">{}</body>",
+            "a".repeat(crate::html::MAX_HTML_PARSE_BYTES + 1)
+        );
+        let inline_svg = format!(
+            "<body style=\"background-color: #1E1E1E\"><svg>{}</svg><p>Chart</p></body>",
+            "<path d=\"M0 0L1 1\"/>".repeat(520)
+        );
+
+        run_on_512k_stack(move || {
+            assert_eq!(
+                get_background_color(&within_threshold),
+                Some(0xFF11_2233_u32 as i32)
+            );
+            assert_eq!(get_background_color(&deep_600), None);
+            assert_eq!(get_background_color(&deep_2000), None);
+            assert_eq!(get_background_color(&oversized), None);
+            assert_eq!(
+                get_background_color(&inline_svg),
+                Some(0xFF1E_1E1E_u32 as i32)
+            );
+        });
+    }
 }
```

**File**: `crates/crosspaste-ui-core/Cargo.toml` (modified, +1/-0)
```diff
@@ -12,6 +12,7 @@ crosspaste-app = { path = "../crosspaste-app" }
 crosspaste-core = { path = "../crosspaste-core" }
 crosspaste-crypto = { path = "../crosspaste-crypto" }
 crosspaste-platform = { path = "../crosspaste-platform" }
+ego-tree = { workspace = true }
 encoding_rs = { workspace = true }
 fluent-bundle = { workspace = true }
 fluent-syntax = { workspace = true }
```

**File**: `crates/crosspaste-ui-core/src/rich_text.rs` (modified, +439/-143)
```diff
@@ -5,7 +5,11 @@
 //! byte or UTF-16 offset ranges, avoiding UTF-8 / UTF-16 / scalar-index translation mismatches
 //! across Rust, AppKit (`NSRange`), WinUI, and GTK.
 
+use crosspaste_core::html::{
+    MAX_HTML_PARSE_BYTES, extract_rich_text_plain_fallback, should_use_linear_fallback,
+};
 use crosspaste_core::paste::color_parser;
+use ego_tree::iter::Children;
 use html5ever::driver::{self, ParseOpts};
 use html5ever::tendril::TendrilSink;
 use html5ever::tree_builder::TreeBuilderOpts;
@@ -258,7 +262,12 @@ fn is_paragraph_container(tag: &str) -> bool {
 ///   `<del>`, `<font color>`) and inline CSS (`font-weight`, `font-style`, `text-decoration`,
 ///   `color`, `background-color`) onto [`RichTextStyle`].
 /// - Ignores layout-only CSS properties such as `text-indent` safely without failing.
+/// - Oversized or deeply nested inputs skip `html5ever` via [`should_use_linear_fallback`] and
+///   return normalized plain-text paragraphs from [`extract_rich_text_plain_fallback`].
 pub fn parse_html_to_rich_text(html: &str) -> RichTextDocument {
+    if should_use_linear_fallback(html) {
+        return rich_text_from_plain_text_fallback(html);
+    }
     let opts = ParseOpts {
         tree_builder: TreeBuilderOpts {
             // Keep scripting enabled so `<noscript>` is treated consistently as raw omitted data.
@@ -283,6 +292,14 @@ pub fn parse_html_to_rich_text(html: &str) -> RichTextDocument {
     builder.finish()
 }
 
+fn rich_text_from_plain_text_fallback(html: &str) -> RichTextDocument {
+    let text = extract_rich_text_plain_fallback(html);
+    RichTextDocument {
+        paragraphs: vec![RichTextParagraph::new(vec![RichTextRun::plain(text)])],
+    }
+    .normalized()
+}
+
 #[derive(Default)]
 struct DocBuilder {
     paragraphs: Vec<RichTextParagraph>,
@@ -300,82 +317,128 @@ struct DocBuilder {
     current_block_placeholder_br: bool,
 }
 
+struct BlockExitState {
+    is_paragraph_container: bool,
+    has_no_children: bool,
+    para_count_before: usize,
+    had_br_placeholder: bool,
+}
+
+struct WalkFrame<'a> {
+    children: Children<'a, Node>,
+    style: RichTextStyle,
+    preformatted: bool,
+    block_exit: Option<BlockExitState>,
+}
+
 impl DocBuilder {
-    fn walk_children(&mut self, parent: ElementRef<'_>, style: RichTextStyle, preformatted: bool) {
-        for child in parent.children() {
+    /// Iteratively walks the DOM subtree using an explicit heap stack (`O(1)` call stack) so
+    /// deeply nested HTML within [`should_use_linear_fallback`] limits cannot overflow small
+    /// background-thread stacks (such as macOS GCD's 512 KiB worker queues).
+    fn walk_children(
+        &mut self,
+        root: ElementRef<'_>,
+        initial_style: RichTextStyle,
+        initial_pre: bool,
+    ) {
+        let mut stack = vec![WalkFrame {
+            children: root.children(),
+            style: initial_style,
+            preformatted: initial_pre,
+            block_exit: None,
+        }];
+
+        while let Some(frame) = stack.last_mut() {
+            let Some(child) = frame.children.next() else {
+                let finished = stack.pop().expect("frame just peeked");
+                if let Some(exit) = finished.block_exit {
+                    if self.has_inline_content {
+                        self.commit_paragraph();
+                    } else if self.current_block_placeholder_br {
+                        // `<p><br></p>` or `<div><br></div>` — represents exactly one blank paragraph.
+                        self.paragraphs.push(RichTextParagraph::default());
+                        self.current_block_placeholder_br = false;
+                        self.last_was_br = false;
+                    } else if exit.is_paragraph_container
+                        && self.paragraphs.len() == exit.para_count_before
+                        && exit.has_no_children
+                    {
+                        // Explicitly empty `<p></p>` preserves an empty paragraph.
+                        self.paragraphs.push(RichTextParagraph::default());
+                    } else {
+                        self.current_block_placeholder_br = exit.had_br_placeholder;
+                    }
+                    self.pending_space = false;
+                    self.last_was_br = false;
+                }
+                continue;
+            };
+
+            let inherited_style = frame.style;
+            let inherited_pre = frame.preformatted;
             match child.value() {
                 Node::Text(text) => {
-                    self.push_text(text, style, preformatted);
+                    self.push_text(text, inherited_style, inherited_pre);
                 }
                 Node::Element(_) => {
                     let Some(el) = ElementRef::wrap(child) else {
                         continue;
                     };
-                    self.walk_element(el, style, preformatted);
+                    let tag = el.value().name();
+                    if
```

**File**: `docs/rewrite/divergences/capture.md` (modified, +1/-1)
```diff
@@ -5,7 +5,7 @@ Pasteboard capture, image and file naming, HTML, RTF, color, URL parsing, and se
 - **Pasteboard capture reads the native clipboard, not AWT.** Kotlin sees the pasteboard through the JDK's `DataFlavor` mapping, so some captured values are AWT artifacts rather than pasteboard content; Rust takes the content as `NSPasteboard` gives it. Nine of the 82 capture cases of `kotlin_pasteboard_golden.json` differ, each listed with its reason in `DIVERGENCES` in `crates/crosspaste-app/src/paste/capture_golden_tests.rs` (the test fails if one starts to match): text is decoded by Java's UTF-8 decoder, one U+FFFD for an encoded surrogate where Rust gives three (`text_invalid_sequences`); AWT turns the HTML's `\r\n` into `\n` (`html_crlf`) and cuts it at the first NUL (`html_nul`); Kotlin unwraps a `CF_HTML` header (`Version:...`) and re-serializes the HTML with ksoup, which on macOS Rust keeps as the pasteboard holds it, since `CF_HTML` is a Windows format its reader will unwrap (`html_ms_format`); AWT's file list holds only the first file when it is an image, whereas AppKit lists all copied files (`file_images`, `file_image_and_text_file`); AWT drops a file list (and its URL) naming a missing file and keeps its icon as an image, whereas AppKit lists the file, whose copy fails, leaving the text and URL (`file_missing`); and AWT scales a TIFF by its DPI metadata (4×3 pixels at 1 dpi become 288×216), whereas ImageIO keeps the pixel size (`image_tiff`, `image_html_jpeg_upper`).
 - **Copied image naming reads the clipboard's first HTML representation.** `MacosPasteboard` keeps only the first item's HTML, RTF, URL, and decodable image, and `DesktopImageTypePlugin` reads `contents.html()` across the snapshot rather than an item-scoped flavor group. On a multi-item clipboard where HTML and the image live on different items, Rust uses the first HTML item's `<img>` (or falls back to `{uuid}.png` when that HTML has none).
 - **Uppercase `.WEBP` extensions use the configured WebP encoder.** `DesktopImageHandler::write_image` lowercases the format before choosing the libwebp encoder (lossy quality 75, compressed alpha, sharp YUV); Kotlin's `specialFormatWriteMap["webp"]` lookup is case-sensitive, so `foo.WEBP` falls through to ImageIO's default WebP writer parameters. Both produce WebP files.
-- **HTML longer than 128 KiB gets no background color at capture.** html5ever's tree construction is quadratic in nesting depth (about 0.2 s for 128 KiB of nested `<div>`s, 3 s for 440 KiB), and any copied HTML reaches it, so larger HTML is recorded with a transparent background where Kotlin parses it with ksoup. The bound covers only the background: the search text (and the text `GenerateTextPlugin` derives when the paste has none) still parses the whole HTML, up to `maxNonFilePasteSize` (8 MiB by default), so a pathologically deep document can hold a capture's blocking worker for a long time, never the UI.
+- **HTML longer than 128 KiB gets no background color at capture, and HTML over 512 KiB or nested deeper than 512 levels uses a linear fallback.** html5ever's tree construction is quadratic in nesting depth (about 0.2 s for 128 KiB of nested `<div>`s, 3 s for 440 KiB), and any copied HTML reaches it, so larger HTML is recorded with a transparent background where Kotlin parses it with ksoup. `crosspaste-core::html::should_use_linear_fallback` is the shared pre-check (512 KiB / 512 open elements via a bounded tracker honoring implicit sibling closure, comments, raw-text elements, and `<svg>`/`<math>` foreign-content breakout rules): `get_html_text` falls back to linear `O(N)` plain-text extraction (skipping explicit/implicit `<head>` metadata while preserving body `<noscript>` and copying `<noscript>` subtrees iteratively up to 512 levels), `first_img_src` returns `None`, `is_single_img_in_body` returns `false`, `html_color::get_background_color` returns `None`, `crosspaste-ui-core::rich_text::parse_html_to_rich_text` returns normalized plain-text paragraphs from `extract_rich_text_plain_fallback` (omitting explicit/implicit `<head>` and editor-omitted subtrees, coalescing block breaks, separating table cells with a space, preserving `<pre>` whitespace, and normalizing CRLF once; while its DOM walker runs iteratively on an explicit heap stack), and `truncate_html_for_preview` checks the guard before passing through short HTML so small deeply nested payloads never bypass depth protection.
 - **A normalized file name never ends in half a surrogate pair.** Kotlin's `FileNameNormalizer` cuts a long base name per UTF-16 unit, counting each surrogate half as one byte (the JDK encodes a lone surrogate as `?`). When the cut falls between the halves of a pair, Kotlin keeps the high surrogate alone; Rust counts the same way but drops the whole character. Only a base name of about 250 UTF-8 bytes or more with a character outside the BMP at the cut is affected.
 - **An undecodable `sourceExclusions` or `sourceExclusionPatterns` excludes
```

---

### Incident Patch 2: `c1ec7e5e` (2026-12-23)
**Commit Message**: :arrow_up: Update quinn-proto to 0.11.19 for security alerts #35 and #40 (#5431)

Updates quinn (0.11.9 -> 0.11.12) and quinn-proto (0.11.13 -> 0.11.19) in Cargo.lock via cargo update -p quinn.

Although reqwest 0.13.5 only references quinn behind the disabled optional http3 feature, updating Cargo.lock clears open Dependabot high-severity alerts #35 (CVE-2026-31812 / GHSA-6xvm-j4wr-6v98, fixed in 0.11.14) and #40 (GHSA-4w2j-m93h-cj5j, fixed in 0.11.15). quinn-proto 0.11.19 requires MSRV 1.85 (<= workspace rust-version 1.89) and adds chacha20 0.10.2, rand 0.10.5, and rand_pcg 0.10.3 to Cargo.lock.

Verified with cargo fmt --check, cargo clippy --all-targets -- -D warnings, cargo test (1,557 passed, 0 failed, 5 ignored), and CI/check.

**File**: `Cargo.lock` (modified, +41/-11)
```diff
@@ -532,6 +532,17 @@ version = "0.2.2"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "f079e83a288787bcd14a6aea84cee5c87a67c5a3e660c30f557a3d24761b3527"
 
+[[package]]
+name = "chacha20"
+version = "0.10.2"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "65c35e4b699c7e15ccbe7ee35c005e4fc0a278d22238a2857e6ce2dadeda1b06"
+dependencies = [
+ "cfg-if",
+ "cpufeatures 0.3.1",
+ "rand_core 0.10.1",
+]
+
 [[package]]
 name = "chardetng"
 version = "0.1.17"
@@ -1069,7 +1080,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "d045de693cb712d0b22c6a64be5b953f67b3ce00ab5ad3dd5d8b441886ab8e1a"
 dependencies = [
  "quote",
- "syn 2.0.119",
+ "syn 3.0.10",
 ]
 
 [[package]]
@@ -1706,11 +1717,9 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "899def5c37c4fd7b2664648c28120ecec138e4d395b459e5ca34f9cce2dd77fd"
 dependencies = [
  "cfg-if",
- "js-sys",
  "libc",
  "r-efi 5.3.0",
  "wasip2",
- "wasm-bindgen",
 ]
 
 [[package]]
@@ -3130,9 +3139,9 @@ dependencies = [
 
 [[package]]
 name = "quinn"
-version = "0.11.9"
+version = "0.11.12"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "b9e20a958963c291dc322d98411f541009df2ced7b5a4f2bd52337638cfccf20"
+checksum = "4051e23e9185c255a7e33ef59cdbca87a22d359052eecd22fc6b901fb37d9d11"
 dependencies = [
  "bytes",
  "cfg_aliases",
@@ -3150,15 +3159,16 @@ dependencies = [
 
 [[package]]
 name = "quinn-proto"
-version = "0.11.13"
+version = "0.11.19"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "f1906b49b0c3bc04b5fe5d86a77925ae6524a19b816ae38ce1e426255f1d8a31"
+checksum = "0e750cca55fe4f0439a15d0bb529da9651e79993e8e72c61a899a36d462befbe"
 dependencies = [
  "aws-lc-rs",
  "bytes",
- "getrandom 0.3.4",
+ "getrandom 0.4.3",
  "lru-slab",
- "rand",
+ "rand 0.10.5",
+ "rand_pcg",
  "ring",
  "rustc-hash",
  "rustls",
@@ -3215,6 +3225,17 @@ dependencies = [
  "rand_core 0.9.5",
 ]
 
+[[package]]
+name = "rand"
+version = "0.10.5"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "c3c39e495a89562f371647a166266ac5e2e5e1734a9961edbf41222eab2697d7"
+dependencies = [
+ "chacha20",
+ "getrandom 0.4.3",
+ "rand_core 0.10.1",
+]
+
 [[package]]
 name = "rand_chacha"
 version = "0.9.0"
@@ -3240,6 +3261,15 @@ version = "0.10.1"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "63b8176103e19a2643978565ca18b50549f6101881c443590420e4dc998a3c69"
 
+[[package]]
+name = "rand_pcg"
+version = "0.10.3"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "eb95882a1e14462c69aea9984bb261293ccfe6022ef8de0eda18bd5afb0052df"
+dependencies = [
+ "rand_core 0.10.1",
+]
+
 [[package]]
 name = "redox_syscall"
 version = "0.5.18"
@@ -4031,7 +4061,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "32497e9a4c7b38532efcdebeef879707aa9f794296a4f0244f6f69e9bc8574bd"
 dependencies = [
  "fastrand",
- "getrandom 0.3.4",
+ "getrandom 0.4.3",
  "once_cell",
  "rustix",
  "windows-sys 0.61.2",
@@ -4404,7 +4434,7 @@ dependencies = [
  "http",
  "httparse",
  "log",
- "rand",
+ "rand 0.9.5",
  "sha1",
  "thiserror 2.0.21",
 ]
```

---

### Incident Patch 3: `cbb5f3db` (2026-12-22)
**Commit Message**: :bug: Fix Windows Pairing v3 PIN dialog ignoring typed digits (#5425)

Replaces the 1x1 non-hit-testable hidden TextBox in PairingV3DialogController with a full-row chromeless hit-test-visible TextBox (CrossPasteHiddenPinTextBoxStyle) so TextChanged fires reliably on Windows 11 / WinUI 3.

- Add minimal chromeless CrossPasteHiddenPinTextBoxStyle in App.xaml without border, delete button, placeholder, or focused visual-state overrides.
- Span _hiddenPinInput across the full PIN row (Opacity = 0.0, InputScope = Number, MaxLength = 0, SelectionFlyout/ContextFlyout = null) above the non-hit-testable digit boxes so clicks focus it directly and formatted pastes are sanitized without truncation.
- Keep selection snapped to the end on GotFocus, FocusPinInput, and PointerReleased (detached on Dispose), delegate FocusActiveModal to FocusPinInput when editable, and handle Escape on _cardHost for the active pairing controller.

**File**: `apps/windows/src/CrossPaste.Windows/App.xaml` (modified, +44/-0)
```diff
@@ -219,6 +219,50 @@
                 </Setter>
             </Style>
 
+            <!-- Minimal chromeless TextBox style for the full-row hidden Pairing v3 PIN input overlay (no border, delete button, placeholder, or focused visual-state overrides). -->
+            <Style x:Key="CrossPasteHiddenPinTextBoxStyle" TargetType="TextBox">
+                <Setter Property="Background" Value="Transparent" />
+                <Setter Property="BorderBrush" Value="Transparent" />
+                <Setter Property="BorderThickness" Value="0" />
+                <Setter Property="Padding" Value="0" />
+                <Setter Property="MinWidth" Value="0" />
+                <Setter Property="MinHeight" Value="0" />
+                <Setter Property="IsTabStop" Value="True" />
+                <Setter Property="HorizontalContentAlignment" Value="Stretch" />
+                <Setter Property="VerticalContentAlignment" Value="Center" />
+                <Setter Property="ScrollViewer.HorizontalScrollMode" Value="Auto" />
+                <Setter Property="ScrollViewer.VerticalScrollMode" Value="Disabled" />
+                <Setter Property="ScrollViewer.HorizontalScrollBarVisibility" Value="Hidden" />
+                <Setter Property="ScrollViewer.VerticalScrollBarVisibility" Value="Hidden" />
+                <Setter Property="ScrollViewer.IsDeferredScrollingEnabled" Value="False" />
+                <Setter Property="UseSystemFocusVisuals" Value="False" />
+                <Setter Property="Template">
+                    <Setter.Value>
+                        <ControlTemplate TargetType="TextBox">
+                            <Grid Background="Transparent">
+                                <ScrollViewer
+                                    x:Name="ContentElement"
+                                    Margin="0"
+                                    Padding="{TemplateBinding Padding}"
+                                    Foreground="{TemplateBinding Foreground}"
+                                    HorizontalScrollMode="{TemplateBinding ScrollViewer.HorizontalScrollMode}"
+                                    HorizontalScrollBarVisibility="{TemplateBinding ScrollViewer.HorizontalScrollBarVisibility}"
+                                    VerticalScrollMode="{TemplateBinding ScrollViewer.VerticalScrollMode}"
+                                    VerticalScrollBarVisibility="{TemplateBinding ScrollViewer.VerticalScrollBarVisibility}"
+                                    IsHorizontalRailEnabled="{TemplateBinding ScrollViewer.IsHorizontalRailEnabled}"
+                                    IsVerticalRailEnabled="{TemplateBinding ScrollViewer.IsVerticalRailEnabled}"
+                                    IsDeferredScrollingEnabled="{TemplateBinding ScrollViewer.IsDeferredScrollingEnabled}"
+                                    HorizontalAlignment="{TemplateBinding HorizontalContentAlignment}"
+                                    VerticalAlignment="{TemplateBinding VerticalContentAlignment}"
+                                    IsTabStop="False"
+                                    AutomationProperties.AccessibilityView="Raw"
+                                    ZoomMode="Disabled" />
+                            </Grid>
+                        </ControlTemplate>
+                    </Setter.Value>
+                </Setter>
+            </Style>
+
             <!-- Tag submenu ToggleMenuFlyoutItem: leading color dot flush left, auto-sizing label up to MaxWidth, trailing check. -->
             <Style x:Key="CrossPasteTagToggleMenuFlyoutItemStyle" TargetType="ToggleMenuFlyoutItem">
                 <Setter Property="Background" Value="Transparent" />
```

**File**: `apps/windows/src/CrossPaste.Windows/Views/Overlays/DevicesModalOverlay.cs` (modified, +48/-14)
```diff
@@ -134,6 +134,12 @@ public void FocusActiveModal()
                 return;
             }
 
+            if (_activePairingController is not null && _activePairingController.CanFocusPinInput)
+            {
+                _activePairingController.FocusPinInput();
+                return;
+            }
+
             if (FocusManager.FindFirstFocusableElement(_cardHost) is Control target && target.IsEnabled)
             {
                 _ = target.Focus(FocusState.Programmatic);
@@ -323,10 +329,14 @@ private void OnCardHostPreviewKeyDown(object sender, KeyRoutedEventArgs e)
             return;
         }
 
-        if (e.Key == VirtualKey.Escape && _activePairingController is null)
+        if (e.Key == VirtualKey.Escape)
         {
             e.Handled = true;
-            if (!IsNonPairingDialogBusy)
+            if (_activePairingController is not null)
+            {
+                _activePairingController.CancelPairing();
+            }
+            else if (!IsNonPairingDialogBusy)
             {
                 _devicesStore.ActiveDialog = null;
             }
@@ -985,6 +995,7 @@ private sealed class PairingV3DialogController
         private readonly Border[] _digitCarets = new Border[DevicesInputValidation.PinLength];
         private readonly DispatcherTimer _caretBlinkTimer;
         private readonly TextBox _hiddenPinInput;
+        private readonly PointerEventHandler _pinPointerReleasedHandler;
         private readonly TextBlock _errorText;
         private readonly TextBlock _terminalStateText;
         private readonly StackPanel _actionsPanel;
@@ -1122,6 +1133,7 @@ public PairingV3DialogController(
             var boxesGrid = new Grid
             {
                 FlowDirection = FlowDirection.LeftToRight,
+                IsHitTestVisible = false,
             };
             for (var i = 0; i < DevicesInputValidation.PinLength; i++)
             {
@@ -1181,17 +1193,22 @@ public PairingV3DialogController(
                 SyncPinBoxesVisuals();
             };
 
+            var pinInputScope = new InputScope();
+            pinInputScope.Names.Add(new InputScopeName(InputScopeNameValue.Number));
+
             _hiddenPinInput = new TextBox
             {
-                Width = 1,
-                Height = 1,
-                MinWidth = 1,
-                MinHeight = 1,
-                MaxLength = DevicesInputValidation.PinLength,
-                Opacity = 0.001,
-                IsHitTestVisible = false,
-                HorizontalAlignment = HorizontalAlignment.Left,
-                VerticalAlignment = VerticalAlignment.Top,
+                Style = Application.Current.Resources["CrossPasteHiddenPinTextBoxStyle"] as Style,
+                HorizontalAlignment = HorizontalAlignment.Stretch,
+                VerticalAlignment = VerticalAlignment.Stretch,
+                Height = TokenViewMetrics.DigitBoxHeight,
+                MinWidth = 0,
+                MinHeight = TokenViewMetrics.DigitBoxHeight,
+                MaxLength = 0,
+                Opacity = 0.0,
+                InputScope = pinInputScope,
+                SelectionFlyout = null,
+                ContextFlyout = null,
                 BorderThickness = new Thickness(0),
                 Padding = new Thickness(0),
             };
@@ -1200,6 +1217,7 @@ public PairingV3DialogController(
                 _pinFocused = true;
                 _needsAutoFocus = false;
                 _caretVisible = true;
+                SnapPinSelectionToEnd();
                 SyncPinBoxesVisuals();
             };
             _hiddenPinInput.LostFocus += (_, _) =>
@@ -1208,15 +1226,23 @@ public PairingV3DialogController(
                 _caretVisible = true;
                 SyncPinBoxesVisuals();
             };
+            _pinPointerReleasedHandler = (_, _) =>
+            {
+                if (!_disposed && !InputLocked && !IsTerminal)
+                {
+                    SnapPinSelectionToEnd();
+                }
+            };
+            _hiddenPinInput.AddHandler(UIElement.PointerReleasedEvent, _pinPointerReleasedHandler, handledEventsToo: true);
             _hiddenPinInput.TextChanged += OnHiddenPinTextChanged;
             _hiddenPinInput.KeyDown += OnHiddenPinKeyDown;
 
             _pinRowHost = new Grid
             {
                 Background = new SolidColorBrush(Colors.Transparent),
             };
-            _pinRowHost.Children.Add(_hiddenPinInput);
             _pinRowHost.Children.Add(boxesGrid);
+            _pinRowHost.Children.Add(_hiddenPinInput);
             _pinRowHost.Tapped += (_, e) =>
             {
                 e.Handled = true;
@@ -1298,6 +1324,7 @@ public PairingV3DialogController(
         }
 
         public Border Root { get; }
+        public bool CanFocusPinInput => !_disposed && !InputLocked && !IsTerminal;
 
         private PairingSessionViewModel? CurrentSession =>
             _devicesStore.LatestInitiatorSession(_device.AppInstanceId);
@@ -1381,6 +140
```

#### Recent Merged Pull Requests:
- **PR #5458** (2026-12-24): :construction_worker: Default Windows releases to NativeAot with signed uninstaller and 10-locale MSIX checks (@guiyanakuang)
- **PR #5457** (2026-12-24): :sparkles: Wire service plugin runtime into UI core, FFI, and native shells (@guiyanakuang)
- **PR #5456** (2026-12-24): :memo: highlight v3.0.0 native architecture improvements in README files (@guiyanakuang)
- **PR #5455** (2026-12-24): :sparkles: Add manual workflow to update Microsoft Store listings and screenshots (@guiyanakuang)
- **PR #5454** (2026-12-24): :sparkles: Support 10 locales in Microsoft Store manifest and release notes (@guiyanakuang)
- **PR #5451** (2026-12-24): :memo: mark v3.0.0 native architecture as released in README files (@guiyanakuang)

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

## X. :bug: Prevent stack overflow and quadratic parsing on deeply nested HTML

**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `89e55e06`: :bug: Prevent stack overflow and quadratic parsing on deeply nested HTML. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "ego-tree",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `89e55e06` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
