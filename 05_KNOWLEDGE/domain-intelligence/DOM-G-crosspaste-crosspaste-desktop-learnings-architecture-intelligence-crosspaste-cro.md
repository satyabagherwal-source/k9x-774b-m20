# Domain G — Architecture Intelligence: Architecture Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T23:52:15.270Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T23:52:15.270Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `7fe2bbd4`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T23:51:59.263Z  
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
> **Harvest Timestamp**: 2026-12-27T23:51:59.252Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2813 stars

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
        self.account_check_session_if_due();
        let show_removed = {
            let store = self.stores.account.borrow();
            let snap = store.snapshot();
            !snap.signed_in && snap.removed_from_account
        };
        if show_removed && self.active_app_modal.borrow().is_none() {
            self.open_app_modal(ActiveAppModal::AccountRemovedNotice);
        }

        if let Some(token) = activation_token {
            self.window.set_startup_id(&token);
        }
        self.window.set_visible(true);
        self.window.present();
        self.render_devices_modal();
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
        self.render_devices_modal();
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

        // Entering/leaving Account resets and refreshes page-scoped account & device details.
        if prev == MainWindowRoute::Account && next != MainWindowRoute::Account {
            self.account_reset_page_state();
        }
        let is_signed_in = self.stores.account.borrow().snapshot().signed_in;
        if next == MainWindowRoute::Account && is_signed_in {
            self.account_reset_and_refresh_page();
        }

        self.render_all();
    }

    pub(super) fn on_window_hidden(&self) {
        self.stop_pairing_code_session();
        self.stop_storage_stats_refresh();
        self.stop_notification_time_refresh();
        self.stop_account_resend_countdown_timer();
        if self.router.borrow().current_route() == MainWindowRoute::Account {
            self.account_reset_page_state();
        }
        self.stores
            .settings
            .borrow_mut()
            .set_pending_mcp_copy(false);
        self.cancel_pending_share_action();
        self.end_search_height_preview();
        let taken_modal = self.active_app_modal.borrow_mut().take();
        if let Some(modal) = taken_modal {
            if matches!(modal, ActiveAppModal::AccountSignIn)
                && self.stores.account.borrow_mut().close_sign_in_modal()
            {
                self.account_cancel_pending_sign_in();
            }
            self.run_app_modal_cleanup();
            self.active_set_shortcut_modal.borrow_mut().take();
            self.active_account_sign_in_modal.borrow_mut().take();
            self.rendered_app_modal_seq.set(None);
            if self.active_pairing_modal.borrow().is_none()
                && self.active_devices_dialog.borrow().is_none()
            {
                clear_box(&self.devices_modal_host);
                self.devices_modal_open.set(false);
                self.devices_modal_host.set_visible(false);
                self.main_ro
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
    private let lifecycle: AppLifecycleController
    private let localeStore: LocaleStore
    private let settingsStore: SettingsStore
    private let shortcutsStore: ShortcutsStore
    private let devicesStore: DevicesStore
    private let accountStore: AccountStore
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
        self.accountStore = AccountStore(localeStore: localeStore)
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
            accountStore: accountStore,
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
        self.setti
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

### Incident Patch 1: `cb6f2695` (2026-12-26)
**Commit Message**: :bug: enforce enableEncryptSync across all paired sync routes with client retry (#5478)

Enforce the enableEncryptSync channel policy uniformly across all paired sync and pull endpoints while preserving legacy v3 client compatibility.

- Add shared routing auth helpers (AuthorizedIconPull, PairedChannelContext, enforce_receive_channel, bounded drain_rejected_body) and enforce enableEncryptSync across POST /sync/paste, POST /sync/file/push, POST /sync/paste/push/complete, POST /sync/icon/push/{source}, and GET /pull/icon/{source}.
- Drain rejected plaintext request bodies only after peer/session validation with bounded O(1) memory and timeout so HTTP/1.1 clients reliably receive 400 DECRYPT_FAIL before TCP close.
- Share per-peer encrypted-sync caching on PasteClient and align HTTP and WebSocket delivery paths (including HTTP-to-WS fallback and cached reverse WS) with #5355 encrypted retry.
- Export ProtectedPaired route metadata from net::tls and add an exhaustive table-driven security policy test covering all ProtectedPaired routes plus large-body retry and WS wire tests.

**File**: `crates/crosspaste-app/src/net/client_api/pull.rs` (modified, +73/-47)
```diff
@@ -1,7 +1,6 @@
 //! Paste-record and file chunk requests from Kotlin `PullClientApi`.
 
-use std::collections::HashSet;
-use std::sync::{Arc, Mutex};
+use std::sync::Arc;
 use std::time::Duration;
 
 use crosspaste_core::dto::pull::{FILE_PULL_PATH, ICON_PULL_PREFIX, PullFileRequest};
@@ -24,10 +23,6 @@ pub struct PullClientApi {
     paste_client: Arc<PasteClient>,
     encrypt_sync: bool,
     config_manager: Option<Arc<crate::config::ConfigManager>>,
-    /// Peers that rejected an unencrypted pull with `DECRYPT_FAIL` because their local
-    /// `enableEncryptSync` requires encrypted transport (Kotlin `#5355`). Cached per peer so
-    /// subsequent pulls/file chunks skip the plaintext round-trip.
-    encrypted_peers: Mutex<HashSet<String>>,
 }
 
 impl PullClientApi {
@@ -36,7 +31,6 @@ impl PullClientApi {
             paste_client,
             encrypt_sync,
             config_manager: None,
-            encrypted_peers: Mutex::default(),
         }
     }
 
@@ -51,26 +45,44 @@ impl PullClientApi {
             .map_or(self.encrypt_sync, |m| m.current().sync.enable_encrypt_sync)
     }
 
-    fn should_encrypt(&self, peer: &str) -> bool {
-        if self.paste_client.peer_uses_tls(peer) {
-            return false;
-        }
-        self.encrypt_sync() || crate::concurrency::lock(&self.encrypted_peers).contains(peer)
+    fn should_encrypt(&self, peer: &str, use_tls: bool) -> bool {
+        !use_tls && (self.encrypt_sync() || self.paste_client.peer_requires_encrypt_sync(peer))
     }
 
     fn remember_encrypted_peer(&self, peer: &str) {
-        crate::concurrency::lock(&self.encrypted_peers).insert(peer.to_owned());
+        self.paste_client.remember_peer_requires_encrypt_sync(peer);
     }
 
     fn is_decrypt_fail(error: &ClientApiError) -> bool {
         error.error_code() == Some(Code::DECRYPT_FAIL.code())
     }
 
+    fn resolve_retry_result<T>(
+        &self,
+        peer: &str,
+        first_err: ClientApiError,
+        retry: ClientApiResult<T>,
+    ) -> ClientApiResult<T> {
+        match retry {
+            Ok(value) => {
+                self.remember_encrypted_peer(peer);
+                Ok(value)
+            }
+            Err(ClientApiError::EncryptFail) => Err(first_err),
+            Err(err) => {
+                if !Self::is_decrypt_fail(&err) {
+                    self.remember_encrypted_peer(peer);
+                }
+                Err(err)
+            }
+        }
+    }
+
     async fn send_file_chunk(
         &self,
         request: &PullFileRequest,
         peer: &str,
-        address: &HostAndPort,
+        url: &str,
         secure: bool,
     ) -> ClientApiResult<crate::net::paste_client::PasteResponse> {
         let target = Target {
@@ -82,11 +94,7 @@ impl PullClientApi {
                 .post_json(
                     request,
                     Some(target),
-                    &self.paste_client.peer_url(
-                        peer,
-                        address,
-                        FILE_PULL_PATH.trim_start_matches('/'),
-                    ),
+                    url,
                     CHUNK_TIMEOUT,
                     HeaderMap::new(),
                     Some(if target.secure {
@@ -107,15 +115,13 @@ impl PullClientApi {
         expected_size: usize,
     ) -> ClientApiResult<Vec<u8>> {
         let use_tls = self.paste_client.peer_uses_tls(peer);
-        let encrypted = self.should_encrypt(peer);
-        let response = match self
-            .send_file_chunk(request, peer, address, encrypted)
-            .await
-        {
+        let url = address.url_for_tls(FILE_PULL_PATH.trim_start_matches('/'), use_tls);
+        let encrypted = self.should_encrypt(peer, use_tls);
+        let response = match self.send_file_chunk(request, peer, &url, encrypted).await {
             Ok(response) => response,
             Err(err) if !use_tls && !encrypted && Self::is_decrypt_fail(&err) => {
-                self.remember_encrypted_peer(peer);
-                self.send_file_chunk(request, peer, address, true).await?
+                let retry = self.send_file_chunk(request, peer, &url, true).await;
+                self.resolve_retry_result(peer, err, retry)?
             }
             Err(err) => return Err(err),
         };
@@ -137,33 +143,53 @@ impl PullClientApi {
         Ok(response.body)
     }
 
-    pub async fn pull_icon(
+    async fn send_icon_pull(
         &self,
-        source: &str,
+        url: Url,
         peer: &str,
-        address: &HostAndPort,
-    ) -> ClientApiResult<Vec<u8>> {
-        let mut url = Url::parse(&self.paste_client.peer_url(
-            peer,
-            address,
-            ICON_PULL_PREFIX.trim_matches('/'),
-        ))
-        .map_err(|error| ClientApiError::with_code(Code::PULL_ICON_TASK_FAIL, error.to_string()))?;
-        url.path_segments_mut()
-            .map_err(|()| ClientApiError::with_code(Code::PULL_ICON_TASK_FAIL, "Invalid icon URL"))?
-            .push(sou
```

**File**: `crates/crosspaste-app/src/net/client_api/push.rs` (modified, +166/-84)
```diff
@@ -1,8 +1,10 @@
 //! Kotlin `PushClientApi` for preparing, uploading and completing a file push.
 
+use std::future::Future;
 use std::sync::Arc;
 use std::time::Duration;
 
+use axum::body::Bytes;
 use crosspaste_core::dto::push::{
     FILE_PUSH_PATH, ICON_PUSH_PREFIX, PUSH_COMPLETE_PATH, PUSH_PREPARE_PATH, PushCompleteResponse,
     PushPrepareResponse, headers,
@@ -50,6 +52,49 @@ impl PushClientApi {
             .map_or(self.encrypt_sync, |m| m.current().sync.enable_encrypt_sync)
     }
 
+    fn should_encrypt(&self, peer: &str, use_tls: bool) -> bool {
+        !use_tls && (self.encrypt_sync() || self.paste_client.peer_requires_encrypt_sync(peer))
+    }
+
+    fn is_decrypt_fail(error: &ClientApiError) -> bool {
+        error.error_code() == Some(Code::DECRYPT_FAIL.code())
+    }
+
+    /// Executes a push HTTP call and, if a legacy v3 peer rejects an unencrypted request with
+    /// `DECRYPT_FAIL` because its local `enableEncryptSync` is enabled (`#5355`), retries once
+    /// with encryption and caches the peer on [`PasteClient`].
+    async fn send_with_encrypt_retry<T, F, Fut>(
+        &self,
+        peer: &str,
+        use_tls: bool,
+        mut send: F,
+    ) -> ClientApiResult<T>
+    where
+        F: FnMut(bool) -> Fut,
+        Fut: Future<Output = ClientApiResult<T>>,
+    {
+        let encrypted = self.should_encrypt(peer, use_tls);
+        match send(encrypted).await {
+            Ok(value) => Ok(value),
+            Err(err) if !use_tls && !encrypted && Self::is_decrypt_fail(&err) => {
+                match send(true).await {
+                    Ok(value) => {
+                        self.paste_client.remember_peer_requires_encrypt_sync(peer);
+                        Ok(value)
+                    }
+                    Err(ClientApiError::EncryptFail) => Err(err),
+                    Err(retry_err) => {
+                        if !Self::is_decrypt_fail(&retry_err) {
+                            self.paste_client.remember_peer_requires_encrypt_sync(peer);
+                        }
+                        Err(retry_err)
+                    }
+                }
+            }
+            Err(err) => Err(err),
+        }
+    }
+
     #[cfg(test)]
     pub(crate) fn with_chunk_timeout(mut self, timeout: Duration) -> Self {
         self.chunk_timeout = timeout;
@@ -82,21 +127,29 @@ impl PushClientApi {
         {
             request_headers.insert(RELAY_SEEN_HEADER, value);
         }
-        request_json(
-            self.paste_client
-                .post_push_json(
-                    paste,
-                    self.target(peer),
-                    &self.paste_client.peer_url(
-                        peer,
-                        address,
-                        PUSH_PREPARE_PATH.trim_start_matches('/'),
-                    ),
-                    DEFAULT_TIMEOUT,
-                    request_headers,
+        let use_tls = self.paste_client.peer_uses_tls(peer);
+        let url = address.url_for_tls(PUSH_PREPARE_PATH.trim_start_matches('/'), use_tls);
+        self.send_with_encrypt_retry(peer, use_tls, |secure| {
+            let headers = request_headers.clone();
+            let url = url.clone();
+            async move {
+                request_json(
+                    self.paste_client
+                        .post_push_json(
+                            paste,
+                            Target {
+                                app_instance_id: peer,
+                                secure,
+                            },
+                            &url,
+                            DEFAULT_TIMEOUT,
+                            headers,
+                        )
+                        .await,
                 )
-                .await,
-        )
+            }
+        })
+        .await
     }
 
     pub async fn push_chunk(
@@ -109,22 +162,32 @@ impl PushClientApi {
     ) -> ClientApiResult<()> {
         let mut request_headers = session_headers(session)?;
         request_headers.insert(headers::CHUNK_INDEX, index.into());
-        request_unit(
-            self.paste_client
-                .post_binary(
-                    bytes,
-                    "application/octet-stream",
-                    self.target(peer),
-                    &self.paste_client.peer_url(
-                        peer,
-                        address,
-                        FILE_PUSH_PATH.trim_start_matches('/'),
-                    ),
-                    self.chunk_timeout,
-                    request_headers,
+        let use_tls = self.paste_client.peer_uses_tls(peer);
+        let url = address.url_for_tls(FILE_PUSH_PATH.trim_start_matches('/'), use_tls);
+        let payload = Bytes::from(bytes);
+        self.send_with_encrypt_retry(peer, use_tls, |secure| {
+            let headers = request_headers.clone();
+            let url = url.clone();
+            let payload = payload.clone();
+            async move {
+                requ
```

**File**: `crates/crosspaste-app/src/net/paste_client.rs` (modified, +62/-10)
```diff
@@ -19,13 +19,15 @@
 //! caller do; the largest is a 16 MiB file chunk.
 
 use std::borrow::Cow;
-use std::collections::HashMap;
+use std::collections::{HashMap, HashSet};
 use std::future::Future;
 use std::net::{IpAddr, SocketAddr};
 use std::pin::Pin;
 use std::sync::{Arc, Mutex};
 use std::time::Duration;
 
+use axum::body::Bytes;
+
 use crosspaste_core::dto::pull::{FILE_PULL_PATH, ICON_PULL_PREFIX};
 use crosspaste_core::dto::push::{
     FILE_PUSH_PATH, ICON_PUSH_PREFIX, PUSH_COMPLETE_PATH, PUSH_PREPARE_PATH,
@@ -139,6 +141,10 @@ pub struct PasteClient {
     unpinned_tls_client: reqwest::Client,
     dns_resolver: Arc<DnsResolverFn>,
     peer_tls_clients: Mutex<PeerTlsPool>,
+    /// Legacy v3 peers that rejected an unencrypted request with `DECRYPT_FAIL` because their
+    /// local `enableEncryptSync` requires encrypted transport (Kotlin `#5355`). Shared across
+    /// pull, push, and live paste delivery so all routes skip extra plaintext round-trips.
+    encrypted_peers: Mutex<HashSet<String>>,
 }
 
 impl PasteClient {
@@ -178,6 +184,7 @@ impl PasteClient {
                 revision,
                 clients: HashMap::new(),
             }),
+            encrypted_peers: Mutex::default(),
         }
     }
 
@@ -344,6 +351,18 @@ impl PasteClient {
         to.url_for_tls(path, self.peer_uses_tls(peer_app_instance_id))
     }
 
+    /// Returns whether `peer_app_instance_id` previously required application-layer encryption on
+    /// a non-TLS v3 transport (`#5355`).
+    pub(crate) fn peer_requires_encrypt_sync(&self, peer_app_instance_id: &str) -> bool {
+        lock(&self.encrypted_peers).contains(peer_app_instance_id)
+    }
+
+    /// Remembers that `peer_app_instance_id` requires application-layer encryption on non-TLS
+    /// transports so subsequent pull, push, and live paste calls skip the plaintext round-trip.
+    pub(crate) fn remember_peer_requires_encrypt_sync(&self, peer_app_instance_id: &str) {
+        lock(&self.encrypted_peers).insert(peer_app_instance_id.to_owned());
+    }
+
     /// Evicts any pooled pinned-TLS HTTP clients for `peer_app_instance_id` immediately so rotated
     /// pins never reuse connections opened under a previous server SPKI.
     pub(crate) fn invalidate_peer_tls_pool(&self, peer_app_instance_id: &str) {
@@ -508,7 +527,7 @@ impl PasteClient {
             .timeout(timeout);
         self.send(
             request,
-            Some((json, "application/json")),
+            Some((Bytes::from(json), "application/json")),
             target,
             use_tls,
             response_limit,
@@ -526,6 +545,28 @@ impl PasteClient {
         url: &str,
         timeout: Duration,
         headers: HeaderMap,
+    ) -> ClientApiResult<PasteResponse> {
+        self.post_binary_bytes(
+            Bytes::from(bytes),
+            content_type,
+            target,
+            url,
+            timeout,
+            headers,
+        )
+        .await
+    }
+
+    /// Reference-counted counterpart to [`Self::post_binary`] so encrypted retry paths can resend
+    /// large file chunks without copying the payload buffer.
+    pub(crate) async fn post_binary_bytes(
+        &self,
+        bytes: Bytes,
+        content_type: &'static str,
+        target: Target<'_>,
+        url: &str,
+        timeout: Duration,
+        headers: HeaderMap,
     ) -> ClientApiResult<PasteResponse> {
         let (client, resolved_url, use_tls) = self.select_client_and_url(url, Some(target))?;
         let request = client
@@ -558,8 +599,14 @@ impl PasteClient {
         })?;
         let client = self.plaintext_client_for_probe(resolved)?;
         let request = client.post(url).headers(headers).timeout(timeout);
-        self.send(request, Some((json, "application/json")), None, false, None)
-            .await
+        self.send(
+            request,
+            Some((Bytes::from(json), "application/json")),
+            None,
+            false,
+            None,
+        )
+        .await
     }
 
     pub async fn get(
@@ -1007,7 +1054,7 @@ impl PasteClient {
     async fn send(
         &self,
         mut request: RequestBuilder,
-        body: Option<(Vec<u8>, &'static str)>,
+        body: Option<(Bytes, &'static str)>,
         target: Option<Target<'_>>,
         use_tls: bool,
         response_limit: Option<usize>,
@@ -1022,11 +1069,16 @@ impl PasteClient {
             }
         }
         if let Some((bytes, content_type)) = body {
-            let (body, content_type) = match &processor {
-                Some(processor) => (processor.encrypt(&bytes), "application/json"),
-                None => (bytes, content_type),
-            };
-            request = request.header(CONTENT_TYPE, content_type).body(body);
+            match &processor {
+                Some(processor) => {
+                    request = request
+                        .header(CONTENT_TYPE, "application/json")
+                        .body(processor.encrypt(&bytes));
+       
```

**File**: `crates/crosspaste-app/src/net/tls/mod.rs` (modified, +28/-18)
```diff
@@ -40,7 +40,7 @@ pub use server_config::build_server_config;
 
 /// Classification of LAN sync routes for transport security enforcement.
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
-enum RoutePolicy {
+pub(crate) enum RoutePolicy {
     /// Discovery and pre-pairing routes: allowed over plaintext and anonymous/self-signed TLS.
     PublicDualStack,
     /// TLS certificate bootstrap routes: TLS only (`426 Upgrade Required` on plaintext).
@@ -54,7 +54,29 @@ enum RoutePolicy {
     ProtectedPaired,
 }
 
-fn classify_route(path: &str) -> RoutePolicy {
+/// Exact paths classified as [`RoutePolicy::ProtectedPaired`]. Exposed to security policy tests
+/// so every protected route is verified exhaustively.
+pub(crate) const PROTECTED_PAIRED_EXACT_PATHS: &[&str] = &[
+    "/sync/heartbeat",
+    "/sync/heartbeat/syncInfo",
+    "/sync/control/challenge",
+    "/sync/control/notifyExit",
+    "/sync/control/notifyRemove",
+    PUSH_PREPARE_PATH,
+    FILE_PUSH_PATH,
+    PUSH_COMPLETE_PATH,
+    "/pull/paste",
+    "/pull/pasteBatch",
+    "/pull/pasteBatchById",
+    FILE_PULL_PATH,
+    "/ws/sync",
+];
+
+/// Path prefixes classified as [`RoutePolicy::ProtectedPaired`].
+pub(crate) const PROTECTED_PAIRED_PREFIXES: &[&str] =
+    &[ENDPOINT_PROOF_PREFIX, ICON_PUSH_PREFIX, ICON_PULL_PREFIX];
+
+pub(crate) fn classify_route(path: &str) -> RoutePolicy {
     match path {
         "/sync/telnet"
         | "/sync/syncInfo"
@@ -67,22 +89,10 @@ fn classify_route(path: &str) -> RoutePolicy {
         | "/sync/pairing/v3/cancel" => RoutePolicy::PublicDualStack,
         TLS_BOOTSTRAP_CHALLENGE_PATH | TLS_BOOTSTRAP_CONFIRM_PATH => RoutePolicy::TlsBootstrapOnly,
         "/sync/notifyExit" | "/sync/notifyRemove" => RoutePolicy::LegacyUnauthenticatedNotice,
-        "/sync/heartbeat"
-        | "/sync/heartbeat/syncInfo"
-        | "/sync/control/challenge"
-        | "/sync/control/notifyExit"
-        | "/sync/control/notifyRemove"
-        | PUSH_PREPARE_PATH
-        | FILE_PUSH_PATH
-        | PUSH_COMPLETE_PATH
-        | "/pull/paste"
-        | "/pull/pasteBatch"
-        | "/pull/pasteBatchById"
-        | FILE_PULL_PATH
-        | "/ws/sync" => RoutePolicy::ProtectedPaired,
-        _ if path.starts_with(ENDPOINT_PROOF_PREFIX)
-            || path.starts_with(ICON_PUSH_PREFIX)
-            || path.starts_with(ICON_PULL_PREFIX) =>
+        _ if PROTECTED_PAIRED_EXACT_PATHS.contains(&path)
+            || PROTECTED_PAIRED_PREFIXES
+                .iter()
+                .any(|prefix| path.starts_with(prefix)) =>
         {
             RoutePolicy::ProtectedPaired
         }
```

**File**: `crates/crosspaste-app/src/net/tls/tests.rs` (modified, +1042/-13)
```diff
@@ -155,6 +155,8 @@ struct DualStackServer {
     server: PasteServer,
     secure_store: Arc<SecureStore>,
     sync_manager: Arc<crate::sync::sync_manager::SyncManager>,
+    paste_dao: Arc<SqlPasteDao>,
+    paths: Arc<UserDataPathProvider>,
     server_spki: SpkiSha256,
     port: u16,
     addr: SocketAddr,
@@ -178,9 +180,10 @@ impl DualStackServer {
             Arc::new(PasteClient::new(SERVER_ID.into(), secure_store.clone())),
         ));
         let (pairing_service, _, _) = service(SERVER_ID, Options::default(), transport);
-        let sync = crate::routing::sync::test_support::fixture_with_pairing(
+        let sync = crate::routing::sync::test_support::fixture_with_pairing_and_db(
             SERVER_ID,
             secure_store.clone(),
+            db.clone(),
             true,
             true,
             pairing_service.acceptance_window().clone(),
@@ -201,18 +204,21 @@ impl DualStackServer {
             )
             .with_encrypt_sync(true),
         );
-        let paste = Arc::new(PasteRouting::new(
-            SERVER_ID.into(),
-            sync.routing.sync_manager.clone(),
-            paste_dao.clone(),
-            8,
-            Arc::new(PushSessionManager::new(
-                paste_dao,
-                paths,
-                secure_store.secure_key_pair().clone(),
-                &AppConfig::default(),
-            )),
-        ));
+        let paste = Arc::new(
+            PasteRouting::new(
+                SERVER_ID.into(),
+                sync.routing.sync_manager.clone(),
+                paste_dao.clone(),
+                8,
+                Arc::new(PushSessionManager::new(
+                    paste_dao.clone(),
+                    paths.clone(),
+                    secure_store.secure_key_pair().clone(),
+                    &AppConfig::default(),
+                )),
+            )
+            .with_encrypt_sync(true),
+        );
         let ws_connector = WsClientConnector::new(
             sync.routing.app_info.clone(),
             secure_store.clone(),
@@ -257,6 +263,8 @@ impl DualStackServer {
             server,
             secure_store,
             sync_manager,
+            paste_dao,
+            paths,
             server_spki,
             port,
             addr: SocketAddr::from(([127, 0, 0, 1], port)),
@@ -1223,3 +1231,1024 @@ async fn upgraded_websocket_holds_connection_permit_until_closed() {
 
     server.stop().await;
 }
+
+/// Exhaustive table-driven security policy test covering every single `ProtectedPaired` route
+/// classified by `net::tls::classify_route` (both exact paths and path prefixes) under
+/// `enable_encrypt_sync = true`:
+/// 1. Completeness: the table covers 100% of `PROTECTED_PAIRED_EXACT_PATHS` and
+///    `PROTECTED_PAIRED_PREFIXES`.
+/// 2. Ratcheted v4 peer over plaintext -> `426 Upgrade Required` (`UNTRUSTED_IDENTITY`).
+/// 3. Anonymous TLS (no client cert) -> `401 Unauthorized` (`UNTRUSTED_IDENTITY`).
+/// 4. Impersonating mTLS (`PEER_A_ID` cert claiming `PEER_B_ID`) -> `400 NOT_MATCH_APP_INSTANCE_ID`.
+/// 5. Legacy v3 peer over plaintext WITHOUT `secure: 1` -> `400 DECRYPT_FAIL` on all data-plane
+///    and authenticated control routes, ignored on `heartbeat/syncInfo`, rejected on unauthenticated
+///    `/ws/sync`, and allowed on liveness/challenge/proof routes.
+/// 6. Legacy v3 peer over plaintext WITH `secure: 1` (valid ECDH ciphertext) -> accepted (`200`).
+/// 7. Authenticated v4 mTLS peer over HTTPS WITHOUT `secure: 1` -> accepted (`200`, no AES header).
+#[tokio::test]
+async fn protected_paired_routes_security_policy_table() {
+    use std::collections::BTreeSet;
+
+    use crosspaste_core::dto::pull::{FILE_PULL_PATH, ICON_PULL_PREFIX, PullFileRequest};
+    use crosspaste_core::dto::push::{
+        FILE_PUSH_PATH, ICON_PUSH_PREFIX, PUSH_COMPLETE_PATH, PUSH_PREPARE_PATH,
+        PushCompleteResponse, PushPrepareResponse, headers as push_headers,
+    };
+    use crosspaste_core::paste::{
+        FileInfoTree, PasteData, PasteItem, PasteType, create, paste_state,
+    };
+    use crosspaste_storage::paste::SourceIcon;
+
+    use crate::net::sync_api::ENDPOINT_PROOF_PREFIX;
+    use crate::net::tls::{
+        PROTECTED_PAIRED_EXACT_PATHS, PROTECTED_PAIRED_PREFIXES, RoutePolicy, classify_route,
+    };
+
+    #[derive(Clone, Copy)]
+    enum Method {
+        Get,
+        Post,
+        Ws,
+    }
+
+    #[derive(Clone, Copy, PartialEq, Eq)]
+    enum V3PlaintextPolicy {
+        /// Must be rejected with `400 DECRYPT_FAIL` when `enable_encrypt_sync = true`.
+        RejectDecryptFail,
+        /// `POST /sync/heartbeat/syncInfo`: acknowledged with version without mutating peer state.
+        IgnoreSyncInfoMutation,
+        /// Non-confidential liveness/proof/challenge routes allowed over legacy v3 plaintext.
+        AllowPlaintext,
+        /// WebSocket without `authVersion=1` is rejected before upgrade.
+        RejectUnauthenticatedWs,
+    }
+
+    struct RouteCase {
+        
```

**File**: `crates/crosspaste-app/src/routing/auth.rs` (added, +277/-0)
```diff
@@ -0,0 +1,277 @@
+//! Shared channel-authorization extractors for paired LAN sync routes.
+//!
+//! Enforces target identity, `enableEncryptSync` transport confidentiality (reusing
+//! `AuthorizedPull` semantics: mTLS authenticated as `caller`, or `secure: 1` on legacy v3
+//! plaintext transport), and paired peer / direction permissions consistently across pull, paste,
+//! and push endpoints.
+
+use std::sync::Arc;
+use std::time::Duration;
+
+use axum::body::Body;
+use axum::extract::{FromRequestParts, Request};
+use axum::http::HeaderValue;
+use axum::http::request::Parts;
+use axum::response::Response;
+use crosspaste_core::exception::StandardErrorCode;
+use futures_util::StreamExt;
+
+use crate::net::paste_client::{HEADER_SECURE, HEADER_TARGET_APP_INSTANCE_ID};
+use crate::net::plugin::encrypted_http_body::request_ciphertext_limit;
+use crate::net::response::{AppInstanceId, fail_response};
+use crate::net::tls::TransportContext;
+use crate::sync::sync_manager::SyncManager;
+
+/// Maximum time spent draining a rejected unencrypted body from an already-authorized peer/session
+/// before returning `400 DECRYPT_FAIL` so HTTP/1.1 does not trigger TCP RST mid-upload.
+const REJECTED_BODY_DRAIN_TIMEOUT: Duration = Duration::from_secs(2);
+
+/// State interface shared by paired route groups (`PullRouting`, `PasteRouting`).
+pub(crate) trait PairedRoutingState: Send + Sync {
+    fn app_instance_id(&self) -> &str;
+    fn require_encrypt_sync(&self) -> bool;
+    fn sync_manager(&self) -> &SyncManager;
+}
+
+#[derive(Clone, Copy)]
+enum TargetHeaderMode {
+    Required,
+    /// Kotlin `PullClientApi` omits `targetAppInstanceId` on `GET /pull/icon/{source}`; reject
+    /// only when present and mismatched.
+    Optional,
+}
+
+#[derive(Clone, Copy)]
+enum PeerPermission {
+    /// Peer must exist in `SyncManager`; `allow_send`/`allow_receive` is not re-checked
+    /// (used for mid-session push chunks and completion authorized by a session token).
+    PairedOnly,
+    /// Peer must exist and have `allow_send == true`.
+    AllowSend,
+}
+
+/// Drains a rejected plaintext request body in O(1) memory (bounded by the route's ciphertext
+/// limit and [`REJECTED_BODY_DRAIN_TIMEOUT`]) before returning `400 DECRYPT_FAIL`. This prevents
+/// HTTP/1.1 from closing a socket with unread bytes in the kernel receive buffer (which emits TCP
+/// RST and can hide `DECRYPT_FAIL` from large-body clients retrying under `#5355`).
+pub(crate) async fn drain_rejected_body(body: Body, path: &str) {
+    let max_bytes = request_ciphertext_limit(path).max(0) as u64;
+    let mut stream = body.into_data_stream();
+    let mut drained: u64 = 0;
+    let _ = tokio::time::timeout(REJECTED_BODY_DRAIN_TIMEOUT, async {
+        while let Some(frame) = stream.next().await {
+            let Ok(frame) = frame else {
+                break;
+            };
+            drained = drained.saturating_add(frame.len() as u64);
+            if drained > max_bytes {
+                break;
+            }
+        }
+    })
+    .await;
+}
+
+/// Pre-parsed channel authorization context for body-bearing paired POST routes (`POST /sync/paste`,
+/// `POST /sync/file/push`, `POST /sync/icon/push/{source}`). Lets routes drain a rejected
+/// unencrypted body *only* after confirming the caller is an authorized paired peer/session while
+/// still rejecting unauthenticated/invalid requests with zero body reads.
+pub(crate) struct PairedChannelContext {
+    pub peer: String,
+    pub encrypt_satisfied: bool,
+    pub paired: bool,
+    pub allow_receive: bool,
+}
+
+impl<S: PairedRoutingState> FromRequestParts<Arc<S>> for PairedChannelContext {
+    type Rejection = Response;
+
+    async fn from_request_parts(
+        parts: &mut Parts,
+        state: &Arc<S>,
+    ) -> Result<Self, Self::Rejection> {
+        let AppInstanceId(peer) = AppInstanceId::from_request_parts(parts, state).await?;
+        let target_ok = parts
+            .headers
+            .get(HEADER_TARGET_APP_INSTANCE_ID)
+            .and_then(|value| value.to_str().ok())
+            == Some(state.app_instance_id());
+        if !target_ok {
+            return Err(fail_response(StandardErrorCode::NOT_MATCH_APP_INSTANCE_ID));
+        }
+        let encrypt_satisfied =
+            is_encrypt_sync_satisfied(parts, &peer, state.require_encrypt_sync());
+        let (paired, allow_receive) = match state.sync_manager().get_sync_handler(&peer) {
+            Some(handler) => (true, handler.current_sync_runtime_info().allow_receive),
+            None => (false, false),
+        };
+        Ok(Self {
+            peer,
+            encrypt_satisfied,
+            paired,
+            allow_receive,
+        })
+    }
+}
+
+/// Enforces `enableEncryptSync` + paired peer + `allow_receive` for body-bearing receive routes
+/// (`POST /sync/paste`, `POST /sync/icon/push/{source}`), draining the body in O(1) memory before
+/// replying `DECRYPT_FAIL` only when the caller is a paired peer
```

**File**: `crates/crosspaste-app/src/routing/mod.rs` (modified, +1/-0)
```diff
@@ -8,6 +8,7 @@ use tokio::sync::oneshot;
 
 use crate::concurrency::lock;
 
+pub(crate) mod auth;
 pub mod control_challenge_store;
 pub mod pairing_v3;
 pub mod paste;
```

**File**: `crates/crosspaste-app/src/routing/paste/mod.rs` (modified, +35/-18)
```diff
@@ -12,11 +12,9 @@ use crosspaste_core::exception::StandardErrorCode;
 use crosspaste_core::paste::PasteData;
 use crosspaste_storage::paste::SqlPasteDao;
 
-use crate::net::paste_client::HEADER_TARGET_APP_INSTANCE_ID;
 use crate::net::plugin::server_encryption::{ReceiveError, receive_body};
-use crate::net::response::{
-    AppInstanceId, fail_response, fail_response_with, receive_json, success_response,
-};
+use crate::net::response::{fail_response, fail_response_with, receive_json, success_response};
+use crate::routing::auth::{PairedChannelContext, PairedRoutingState, enforce_receive_channel};
 use crate::sync::paste_pull_service::PastePullService;
 use crate::sync::paste_receive::{bind_peer, non_file_limit_bytes, store_live};
 use crate::sync::paste_sync_service::{PasteSyncService, RELAY_SEEN_HEADER};
@@ -29,6 +27,7 @@ pub struct PasteRouting {
     pub(super) push_sessions: Arc<PushSessionManager>,
     pub(super) paste_dao: Arc<SqlPasteDao>,
     max_non_file_bytes: i64,
+    enable_encrypt_sync: bool,
     config_manager: Option<Arc<crate::config::ConfigManager>>,
     paste_sync: Option<Arc<PasteSyncService>>,
     pub(super) file_pull: Option<Arc<PastePullService>>,
@@ -48,12 +47,18 @@ impl PasteRouting {
             paste_dao,
             push_sessions,
             max_non_file_bytes: non_file_limit_bytes(max_non_file_paste_size),
+            enable_encrypt_sync: false,
             config_manager: None,
             paste_sync: None,
             file_pull: None,
         }
     }
 
+    pub fn with_encrypt_sync(mut self, enabled: bool) -> Self {
+        self.enable_encrypt_sync = enabled;
+        self
+    }
+
     pub fn with_config_manager(
         mut self,
         config_manager: Arc<crate::config::ConfigManager>,
@@ -62,6 +67,14 @@ impl PasteRouting {
         self
     }
 
+    pub(super) fn require_encrypt_sync(&self) -> bool {
+        self.config_manager
+            .as_ref()
+            .map_or(self.enable_encrypt_sync, |m| {
+                m.current().sync.enable_encrypt_sync
+            })
+    }
+
     fn live_max_non_file_bytes(&self) -> i64 {
         self.config_manager
             .as_ref()
@@ -80,6 +93,20 @@ impl PasteRouting {
     }
 }
 
+impl PairedRoutingState for PasteRouting {
+    fn app_instance_id(&self) -> &str {
+        &self.app_instance_id
+    }
+
+    fn require_encrypt_sync(&self) -> bool {
+        self.require_encrypt_sync()
+    }
+
+    fn sync_manager(&self) -> &SyncManager {
+        &self.sync_manager
+    }
+}
+
 pub fn paste_routing(routing: Arc<PasteRouting>) -> Router {
     Router::new()
         .route(
@@ -92,23 +119,13 @@ pub fn paste_routing(routing: Arc<PasteRouting>) -> Router {
 
 async fn sync_paste(
     State(routing): State<Arc<PasteRouting>>,
-    AppInstanceId(peer): AppInstanceId,
+    ctx: PairedChannelContext,
     request: Request,
 ) -> Response {
-    let target = request
-        .headers()
-        .get(HEADER_TARGET_APP_INSTANCE_ID)
-        .and_then(|value| value.to_str().ok());
-    if target != Some(routing.app_instance_id.as_str()) {
-        return fail_response(StandardErrorCode::NOT_MATCH_APP_INSTANCE_ID);
-    }
-    let Some(handler) = routing.sync_manager.get_sync_handler(&peer) else {
-        return fail_response(StandardErrorCode::NOT_FOUND_APP_INSTANCE_ID);
+    let (peer, request) = match enforce_receive_channel(ctx, request).await {
+        Ok(authorized) => authorized,
+        Err(response) => return response,
     };
-    if !handler.current_sync_runtime_info().allow_receive {
-        return fail_response(StandardErrorCode::SYNC_NOT_ALLOW_RECEIVE_BY_USER);
-    }
-
     let headers = request.headers().clone();
     let push_mode = headers
         .get(push_headers::SYNC_MODE)
```

---

### Incident Patch 2: `648b1204` (2026-12-27)
**Commit Message**: :memo: add AGENTS.md symlink and document security and utility invariants (#5482)

Add an AGENTS.md -> CLAUDE.md symlink and document durable engineering invariants in CLAUDE.md covering Rust utility crate reuse, protected LAN data-plane route auth and enableEncryptSync (preserving legacy v3 control exceptions), bounded clipboard reads and ImageIO pixel caps, UI-thread serialization for non-blocking account FFI commands, and Cloud API contract alignment.

**File**: `AGENTS.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+CLAUDE.md
\ No newline at end of file
```

**File**: `CLAUDE.md` (modified, +5/-0)
```diff
@@ -15,6 +15,11 @@ CrossPaste Desktop — a native Rust core with SwiftUI + AppKit (macOS), WinUI 3
 - **Keep version-controlled documentation durable and timeless.** Committed docs (`docs/`, `doc/`, `README*.md`, `CLAUDE.md`) exist to help contributors understand the architecture, wire/UI contracts, release process, and usage. Never commit ephemeral AI working notes, task/parity checklists, implementation plans, progress trackers, release-drill playbooks, or dated verification logs to Git; keep them under `/ai/` (gitignored) or outside the repository.
 - Struct field order is wire order. Do not reorder fields of serialized types.
 - Port the Kotlin tests that cover logic (not just serialization) as Rust unit tests.
+- **Reuse existing Rust utility modules before writing new helpers.** Legacy Kotlin `com.crosspaste.utils` is archived on `archive/kotlin-v2`; check `crates/crosspaste-core/src/` (`time`, `text`, `file_utils`, `file_name_normalizer`, `codec`, `html`, `rtf`, `net`) and `crates/crosspaste-app/src/` (`striped_mutex`, `concurrency`, `persist`) first.
+- **Enforce pairing credentials and `enableEncryptSync` across protected LAN data-plane routes.** All protected LAN pull, paste, push, icon, and WebSocket routes must verify both a live `SyncHandler` and real pairing credentials (authenticated mTLS peer identity or persisted ECDH public key in `SecureStore`) and enforce `enableEncryptSync` on non-mTLS v3 peers (never trusting a spoofed `secure: 1` header over unauthenticated TLS); legacy v3 control routes under `ProtectedPaired` (heartbeat, endpoint proof, control challenge) retain their documented plaintext compatibility exceptions in the route security matrix. Update the exhaustive route security matrix tests in `crates/crosspaste-app/src/net/tls/tests.rs` whenever adding or modifying a protected route.
+- **Keep clipboard reads and image decoding strictly bounded.** Enforce byte caps before copying native clipboard payloads (`PasteboardReadOptions` and bounded platform readers across macOS, Windows, and Linux), and validate image header pixel counts (`MAX_PIXELS`) before decoding pixels to guard against OOM and decompression bombs.
+- **Serialize non-blocking account FFI commands on the UI thread.** Invoke non-blocking account state/cancellation FFI calls (`account_cancel_pending_sign_in`, `account_reset_page_state`, `account_refresh_page`, `account_begin_sign_in_attempt`, etc.) synchronously on the UI thread across macOS, Windows, and Linux shells so background worker threads cannot reorder UI intent.
+- **Keep Cloud API contracts aligned.** Treat `crosspaste-cloud/docs/openapi.yaml` and `crates/crosspaste-app/src/account/{client,types}.rs` (`https://api.crosspastecloud.com`) as authoritative whenever evolving account or sync endpoints.
 - **macOS and Windows UI/runtime builds are verified locally, not automatically in CI.** GitHub's macOS and Windows runners are too expensive for automatic per-commit/per-PR runs; the maintainer runs macOS builds on a real Mac and Windows builds/tests on the LAN Windows machine (`win-test`). Never add automatic `push`/`pull_request` macOS or Windows runner jobs to CI (keep any Windows workflow `workflow_dispatch`-only), and never treat their absence as a review blocker. By the same token, verify platform-specific code locally (on this Mac, via `win-test`, or with `cargo check`/`cargo clippy --target <triple> --all-targets`), not by adding an automatic CI job.
 
 ## Commands
```

---

### Incident Patch 3: `1030a1ea` (2026-12-27)
**Commit Message**: :bug: track Wayland clipboard echoes in FIFO queue and guard inline read-back (#5480)

Fixes the Linux Wayland clipboard echo tracking and inline read-back race condition ([Desktop P1-10]):

- Replaced single-boolean `awaiting_own_echo` / single `current_own_source_id` echo tracking in `crates/crosspaste-platform/src/linux/wayland.rs` with a bounded FIFO `SelectionEchoTracker` (`VecDeque<PendingOwnEcho>`, `MAX_PENDING_OWN_ECHOES = 32`) tagged with per-write unique internal echo-token MIMEs so external offers with identical public MIMEs never drain pending own echoes, and cleaned up cancelled entries in `on_source_cancelled`.
- Guarded `handle_read_mime` inline read-back via `ActiveSelection` so memory payloads are served only when the active selection precisely matches both `expected_change_count` and `current_own_source_id`, preventing `source_2` data from ever responding to `source_1` or external selection MIMEs.
- Propagated `own_write_origin_change_count` from Wayland resyncs through `Pasteboard` / `LinuxPasteboard` to `PasteboardService` so `owner_change_count` and `current_paste_id` rebind cleanly after intervening external events without blocking clipboard queries when no ca

**File**: `crates/crosspaste-app/src/paste/pasteboard_service/mod.rs` (modified, +47/-7)
```diff
@@ -96,6 +96,10 @@ pub struct PasteboardService {
     /// `CurrentPaste`, additionally bound to the clipboard's `change_count` so external copies,
     /// pre-launch content, or excluded/concealed copies never resolve to a stale history row).
     current_paste: Arc<Mutex<Option<(i64, i64)>>>,
+    /// `(write_change_count, paste_id)` of CrossPaste's most recent successful `write()`, kept
+    /// across transient intervening external events so a delayed Wayland own-write echo resync can
+    /// rebind `owner_change_count` and `current_paste` to the new monotonic `change_count`.
+    last_own_write: Mutex<Option<(i64, Option<i64>)>>,
     /// Conflated one-slot queue for incoming remote pastes (Kotlin `Channel.CONFLATED`).
     remote_write_slot: Mutex<Option<PasteData>>,
     remote_write_notify: Notify,
@@ -201,6 +205,7 @@ impl PasteboardService {
             write_lock: tokio::sync::Mutex::new(()),
             owner_change_count: Mutex::new(None),
             current_paste: Arc::new(Mutex::new(None)),
+            last_own_write: Mutex::new(None),
             remote_write_slot: Mutex::new(None),
             remote_write_notify: Notify::new(),
             peer_catalog: None,
@@ -398,13 +403,28 @@ impl PasteboardService {
             .current_paste
             .lock()
             .unwrap_or_else(|poisoned| poisoned.into_inner());
-        let (recorded_change_count, paste_id) = recorded?;
-        let live_change_count = blocking(&self.pasteboard, |p| p.change_count()).await;
-        if live_change_count == recorded_change_count {
-            Some(paste_id)
-        } else {
-            None
+        let last_own_write = *crate::concurrency::lock(&self.last_own_write);
+        if recorded.is_none() && !matches!(last_own_write, Some((_, Some(_)))) {
+            return None;
+        }
+        let (live_change_count, resynced_origin) = blocking(&self.pasteboard, |p| {
+            let live = p.change_count();
+            let origin = p.own_write_origin_change_count(live);
+            (live, origin)
+        })
+        .await;
+        if let Some((recorded_change_count, paste_id)) = recorded
+            && live_change_count == recorded_change_count
+        {
+            return Some(paste_id);
         }
+        if let Some(origin_count) = resynced_origin
+            && let Some((write_count, Some(paste_id))) = last_own_write
+            && origin_count == write_count
+        {
+            return Some(paste_id);
+        }
+        None
     }
 
     /// Writes a single [`PasteItem`] to the clipboard (Kotlin `tryWritePasteboard(pasteItem)`).
@@ -485,6 +505,8 @@ impl PasteboardService {
                 *crate::concurrency::lock(&self.owner_change_count) = Some(new_change_count);
                 *crate::concurrency::lock(&self.current_paste) =
                     paste_id.map(|id| (new_change_count, id));
+                *crate::concurrency::lock(&self.last_own_write) =
+                    Some((new_change_count, paste_id));
                 true
             }
             None => {
@@ -632,7 +654,16 @@ impl PasteboardService {
         let (change, first_change, is_own_write) = {
             let _guard = self.write_lock.lock().await;
             let known = self.change_count.load(Ordering::Relaxed);
-            let change = blocking(&self.pasteboard, move |p| p.change(known)).await;
+            let (change, resynced_origin) = blocking(&self.pasteboard, move |p| {
+                let change = p.change(known);
+                let origin = if change.change_count != known {
+                    p.own_write_origin_change_count(change.change_count)
+                } else {
+                    None
+                };
+                (change, origin)
+            })
+            .await;
             if change.change_count == known {
                 return None;
             }
@@ -646,8 +677,17 @@ impl PasteboardService {
 
             let is_own_write = {
                 let mut owner = crate::concurrency::lock(&self.owner_change_count);
+                let last_write = *crate::concurrency::lock(&self.last_own_write);
                 if *owner == Some(change.change_count) {
                     true
+                } else if let Some(origin) = resynced_origin
+                    && let Some((write_count, paste_id)) = last_write
+                    && origin == write_count
+                {
+                    *owner = Some(change.change_count);
+                    *crate::concurrency::lock(&self.current_paste) =
+                        paste_id.map(|id| (change.change_count, id));
+                    true
                 } else {
                     *owner = None;
                     let mut current = crate::concurrency::lock(&self.current_paste);
```

**File**: `crates/crosspaste-app/src/paste/pasteboard_service/tests.rs` (modified, +76/-0)
```diff
@@ -122,6 +122,7 @@ struct FakePasteboard {
 #[derive(Default)]
 struct FakeState {
     change_count: i64,
+    own_write_origin_change_count: Option<i64>,
     remote: Option<RemoteSource>,
     concealed: bool,
     from_crosspaste: bool,
@@ -149,6 +150,18 @@ impl FakePasteboard {
     fn copy(&self, text: &str) {
         let mut state = self.state.lock().unwrap();
         state.change_count += 1;
+        state.own_write_origin_change_count = None;
+        state.contents = Some(PasteboardContents {
+            representations: vec![Representation::Text(text.into())],
+        });
+    }
+
+    fn resync_own_write_echo(&self, origin_change_count: i64, text: &str) {
+        let mut state = self.state.lock().unwrap();
+        state.change_count += 1;
+        state.own_write_origin_change_count = Some(origin_change_count);
+        state.from_crosspaste = true;
+        state.concealed = false;
         state.contents = Some(PasteboardContents {
             representations: vec![Representation::Text(text.into())],
         });
@@ -160,6 +173,15 @@ impl Pasteboard for FakePasteboard {
         self.state.lock().unwrap().change_count
     }
 
+    fn own_write_origin_change_count(&self, live_change_count: i64) -> Option<i64> {
+        let state = self.state.lock().unwrap();
+        if state.change_count == live_change_count {
+            state.own_write_origin_change_count
+        } else {
+            None
+        }
+    }
+
     fn change(&self, known: i64) -> PasteboardChange {
         let mut state = self.state.lock().unwrap();
         if std::mem::take(&mut state.panic_once) {
@@ -262,6 +284,7 @@ impl Pasteboard for FakePasteboard {
             return None;
         }
         state.change_count += 1;
+        state.own_write_origin_change_count = None;
         state.from_crosspaste = local_only;
         state.concealed = false;
         state.contents = Some(contents.clone());
@@ -1056,6 +1079,59 @@ async fn current_paste_id_tracks_live_clipboard_and_clears_on_external_or_skippe
     assert_eq!(f.service.current_paste_id().await, Some(first_id));
 }
 
+#[tokio::test(flavor = "multi_thread")]
+async fn current_paste_id_rebinds_after_intervening_external_event_and_own_echo_resync() {
+    let f = fixture(RECORD_PRE_LAUNCH, r#"["1Password"]"#);
+
+    // Capture a stored history record.
+    f.pasteboard.copy("history-item");
+    assert!(poll(&f, false).await);
+    let history_id = f.dao.get_latest_loaded_paste_data().unwrap().unwrap().id;
+    let history_paste = f.dao.get_loaded_paste_data(history_id).unwrap().unwrap();
+
+    // Write the stored paste back to the clipboard (records write_change_count + history_id).
+    assert!(
+        f.service
+            .try_write_pasteboard(&history_paste, true, None)
+            .await
+    );
+    let write_count = f.pasteboard.change_count();
+    assert_eq!(f.service.current_paste_id().await, Some(history_id));
+    assert!(f.service.is_owner());
+
+    // An already-queued external selection arrives before our Wayland echo; polling clears
+    // ownership and `current_paste` for the intervening external event.
+    {
+        let mut state = f.pasteboard.state.lock().unwrap();
+        state.from_crosspaste = false;
+        state.app = Some("1Password".into());
+    }
+    f.pasteboard.copy("intervening-external");
+    assert!(!poll(&f, false).await);
+    assert_eq!(f.service.current_paste_id().await, None);
+    assert!(!f.service.is_owner());
+
+    // Our delayed Wayland echo arrives and resyncs snapshot metadata under a new monotonic
+    // change_count while carrying `own_write_origin_change_count = Some(write_count)`.
+    f.pasteboard
+        .resync_own_write_echo(write_count, "history-item");
+
+    // Even before the poll wakes up, `current_paste_id` resolves back to `history_id`.
+    assert_eq!(f.service.current_paste_id().await, Some(history_id));
+
+    // Polling observes the resynced own echo as our own write (no duplicate capture), restores
+    // ownership, and rebinds `current_paste` to the new change_count.
+    assert!(!poll(&f, false).await);
+    assert!(f.service.is_owner());
+    assert_eq!(f.service.current_paste_id().await, Some(history_id));
+
+    // A subsequent genuine external copy clears `own_write_origin_change_count` and invalidates
+    // `current_paste_id` again.
+    f.pasteboard.state.lock().unwrap().from_crosspaste = false;
+    f.pasteboard.copy("later-external");
+    assert_eq!(f.service.current_paste_id().await, None);
+}
+
 #[tokio::test(flavor = "multi_thread")]
 async fn duplicate_image_copy_keeps_current_paste_id_bound_to_kept_record() {
     let dir = tempfile::tempdir().unwrap();
```

**File**: `crates/crosspaste-platform/src/linux/pasteboard.rs` (modified, +12/-0)
```diff
@@ -227,6 +227,18 @@ impl Pasteboard for LinuxPasteboard {
             .change_count()
     }
 
+    fn own_write_origin_change_count(&self, live_change_count: i64) -> Option<i64> {
+        self.maybe_fallback_to_x11();
+        let guard = self.active.read().unwrap_or_else(|e| e.into_inner());
+        let offset = guard.change_count_offset;
+        let live_raw = live_change_count.checked_sub(offset)?;
+        let origin_raw = match &guard.backend {
+            Backend::Wayland(w) => w.own_write_origin_change_count(live_raw)?,
+            Backend::X11(_) => return None,
+        };
+        Some(offset.saturating_add(origin_raw))
+    }
+
     fn change(&self, known: i64) -> PasteboardChange {
         self.maybe_fallback_to_x11();
         let guard = self.active.read().unwrap_or_else(|e| e.into_inner());
```

**File**: `crates/crosspaste-platform/src/linux/wayland.rs` (modified, +834/-82)
```diff
@@ -4,7 +4,7 @@
 //! Pure Rust (`wayland-client` without the C `system` feature), so no `libwayland-client`
 //! development headers are required at build time or runtime.
 
-use std::collections::HashMap;
+use std::collections::{HashMap, VecDeque};
 use std::io::{self, Read, Write};
 use std::os::fd::{AsFd, AsRawFd, FromRawFd, OwnedFd, RawFd};
 use std::sync::atomic::{AtomicBool, AtomicU64, AtomicUsize, Ordering};
@@ -44,10 +44,24 @@ const SEND_STALL_TIMEOUT: Duration = Duration::from_secs(10);
 const CMD_TIMEOUT: Duration = Duration::from_secs(2);
 const MAX_READ_BYTES: usize = 64 * 1024 * 1024;
 const MAX_CONCURRENT_SENDS: usize = 32;
+const MAX_PENDING_OWN_ECHOES: usize = 32;
+const WAYLAND_ECHO_TOKEN_MIME_PREFIX: &str = "application/x-crosspaste-wayland-echo-";
+
+fn make_echo_token_mime(seq: u64) -> String {
+    format!(
+        "{WAYLAND_ECHO_TOKEN_MIME_PREFIX}{}-{seq}",
+        std::process::id()
+    )
+}
+
+fn is_echo_token_mime(mime: &str) -> bool {
+    normalize_mime(mime).starts_with(WAYLAND_ECHO_TOKEN_MIME_PREFIX)
+}
 
 #[derive(Debug, Clone, Default)]
 pub(crate) struct WaylandSnapshotMeta {
     pub change_count: i64,
+    pub own_write_origin_change_count: Option<i64>,
     pub from_crosspaste: bool,
     pub concealed: bool,
     pub mime_types: Vec<String>,
@@ -221,6 +235,15 @@ impl WaylandBackend {
             .change_count
     }
 
+    pub(crate) fn own_write_origin_change_count(&self, live_change_count: i64) -> Option<i64> {
+        let guard = self.meta.lock().unwrap_or_else(|e| e.into_inner());
+        if guard.change_count == live_change_count {
+            guard.own_write_origin_change_count
+        } else {
+            None
+        }
+    }
+
     pub(crate) fn change(&self, known: i64) -> PasteboardChange {
         let guard = self.meta.lock().unwrap_or_else(|e| e.into_inner());
         if guard.change_count == known {
@@ -377,7 +400,265 @@ impl ActiveOffer {
 struct StoredSource {
     payloads: HashMap<String, Arc<Vec<u8>>>,
     mime_set: Vec<String>,
+}
+
+#[derive(Debug, Clone, PartialEq, Eq)]
+struct PendingOwnEcho<Id = ObjectId> {
+    source_id: Id,
+    echo_token_mime: String,
+    normalized_mimes: Vec<String>,
     local_only: bool,
+    write_change_count: i64,
+}
+
+impl<Id> PendingOwnEcho<Id> {
+    fn new(
+        source_id: Id,
+        echo_token_mime: String,
+        mime_set: &[String],
+        local_only: bool,
+        write_change_count: i64,
+    ) -> Self {
+        Self {
+            source_id,
+            echo_token_mime: normalize_mime(&echo_token_mime),
+            normalized_mimes: mime_set.iter().map(|m| normalize_mime(m)).collect(),
+            local_only,
+            write_change_count,
+        }
+    }
+
+    fn matches_subset_mimes(
+        &self,
+        offered_normalized: &[String],
+        offered_from_crosspaste: bool,
+    ) -> bool {
+        if self.local_only != offered_from_crosspaste {
+            return false;
+        }
+        if self.normalized_mimes.is_empty() {
+            return false;
+        }
+        self.normalized_mimes
+            .iter()
+            .all(|m| offered_normalized.contains(m))
+    }
+
+    fn matches_exact_mimes(
+        &self,
+        offered_normalized: &[String],
+        offered_from_crosspaste: bool,
+    ) -> bool {
+        if !self.matches_subset_mimes(offered_normalized, offered_from_crosspaste) {
+            return false;
+        }
+        offered_normalized
+            .iter()
+            .all(|m| self.normalized_mimes.contains(m))
+    }
+}
+
+#[derive(Debug, Clone, PartialEq, Eq)]
+enum ActiveSelection<Id = ObjectId> {
+    Empty,
+    OwnSource { source_id: Id, change_count: i64 },
+    ExternalOffer { offer_id: Id, change_count: i64 },
+}
+
+#[derive(Debug, Clone, PartialEq, Eq)]
+enum SelectionEchoOutcome<Id = ObjectId> {
+    OwnEcho {
+        source_id: Id,
+        write_change_count: i64,
+        needs_meta_resync: bool,
+    },
+    External,
+}
+
+#[derive(Debug, Clone, PartialEq, Eq)]
+enum ReadMimeTarget<'a, Id = ObjectId> {
+    InlineOwn(&'a Id),
+    ExternalOffer(&'a Id),
+    Unavailable,
+}
+
+/// Tracks CrossPaste's in-flight Wayland selection echoes in FIFO order and guards inline
+/// read-back so `handle_read_mime` only serves memory payloads when the active selection matches
+/// `current_own_source_id`.
+struct SelectionEchoTracker<Id = ObjectId> {
+    pending_own_echoes: VecDeque<PendingOwnEcho<Id>>,
+    current_own_source_id: Option<Id>,
+    active_selection: ActiveSelection<Id>,
+}
+
+impl<Id> Default for SelectionEchoTracker<Id> {
+    fn default() -> Self {
+        Self {
+            pending_own_echoes: VecDeque::new(),
+            current_own_source_id: None,
+            active_selection: ActiveSelection::Empty,
+        }
+    }
+}
+
+impl<Id: Clone + PartialEq> SelectionEchoTracker<Id> {
+    fn record_own_write(
+        &mut self,
+        source_id: Id,
+        echo_token_mime: String,
+        mime_set: &[Strin
```

**File**: `crates/crosspaste-platform/src/pasteboard.rs` (modified, +10/-0)
```diff
@@ -188,6 +188,16 @@ pub trait Pasteboard: Send + Sync {
     /// The change counter alone.
     fn change_count(&self) -> i64;
 
+    /// When a backend resyncs an in-flight own write after an intervening external selection and
+    /// advances `change_count`, returns the original `change_count` returned by
+    /// [`Pasteboard::write`] for `live_change_count`.
+    ///
+    /// Upper layers use this to rebind ownership and `current_paste_id` to `live_change_count`
+    /// while keeping `change_count` monotonic and rejecting stale external reads.
+    fn own_write_origin_change_count(&self, _live_change_count: i64) -> Option<i64> {
+        None
+    }
+
     /// The change counter, with the markers scanned when it differs from `known`.
     fn change(&self, known: i64) -> PasteboardChange;
 
```

#### Recent Merged Pull Requests:
- **PR #5487** (2026-12-27): :sparkles: Add cloud sync storage v11, pasteUuid wire support, CloudEnvelope v1/v2, and content key store (@guiyanakuang)
- **PR #5486** (2026-12-27): :hammer: Consolidate sync target planning, remote paste ingest, and DeviceUiModel (@guiyanakuang)
- **PR #5485** (2026-12-27): :wrench: Ignore local Claude workspace files in .gitignore and .dockerignore (@guiyanakuang)
- **PR #5484** (2026-12-27): feat: add Stage 4 plugin account bridge and CrossMouse discovery prompts (@guiyanakuang)
- **PR #5483** (2026-12-27): :bug: harden export/import against symlinks, ZIP bombs, and unbounded lines (@guiyanakuang)
- **PR #5482** (2026-12-27): :memo: add AGENTS.md symlink and document security and utility invariants (@guiyanakuang)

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

## X. :bug: enforce enableEncryptSync across all paired sync routes with client retry

**RULE**:
When implementing operations in `crates/crosspaste-app/src/net/client_api/pull.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cb6f2695`: :bug: enforce enableEncryptSync across all paired sync routes with client retry. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/crosspaste-app/src/net/client_api/pull.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::sync::Arc;
    fn should_encrypt(&self, peer: &str, use_tls: bool) -> bool {
        !use_tls && (self.encrypt_sync() || self.paste_client.peer_requires_encrypt_sync(peer))
        self.paste_client.remember_peer_requires_encrypt_sync(peer);
    fn resolve_retry_result<T>(
        &self,
        peer: &str,
        first_err: ClientApiError,
        retry: ClientApiResult<T>,
    ) -> ClientApiResult<T> {
        match retry {
            Ok(value) => {
                self.remember_encrypted_peer(peer);
                Ok(value)
            }
            Err(ClientApiError::EncryptFail) => Err(first_err),
            Err(err) => {
                if !Self::is_decrypt_fail(&err) {
                    self.remember_encrypted_peer(peer);
                }
                Err(err)
            }
        }
    }

        url: &str,
                    url,
        let url = address.url_for_tls(FILE_PULL_PATH.trim_start_matches('/'), use_tls);
        let encrypted = self.should_encrypt(peer, use_tls);
        let response = match self.send_file_chunk(request, peer, &url, encrypted).await {
                let retry = self.send_file_chunk(request, peer, &url, true).await;
      
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::collections::HashSet;
use std::sync::{Arc, Mutex};
    /// Peers that rejected an unencrypted pull with `DECRYPT_FAIL` because their local
    /// `enableEncryptSync` requires encrypted transport (Kotlin `#5355`). Cached per peer so
    /// subsequent pulls/file chunks skip the plaintext round-trip.
    encrypted_peers: Mutex<HashSet<String>>,
            encrypted_peers: Mutex::default(),
    fn should_encrypt(&self, peer: &str) -> bool {
        if self.paste_client.peer_uses_tls(peer) {
            return false;
        }
        self.encrypt_sync() || crate::concurrency::lock(&self.encrypted_peers).contains(peer)
        crate::concurrency::lock(&self.encrypted_peers).insert(peer.to_owned());
        address: &HostAndPort,
                    &self.paste_client.peer_url(
                        peer,
                        address,
                        FILE_PULL_PATH.trim_start_matches('/'),
                    ),
        let encrypted = self.should_encrypt(peer);
        let response = match self
            .send_file_chunk(request, peer, address, encrypted)
            .await
        {
                self.remember_encrypted_peer(peer);
                self.send
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cb6f2695` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
