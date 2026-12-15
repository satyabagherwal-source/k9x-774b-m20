# Domain G — Architecture Intelligence: Architecture Intelligence: beautifulrem-tdl-next-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T04:29:37.031Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T04:29:37.031Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from beautifulrem-tdl-next-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/beautifulrem-tdl-next-learnings.md`  
> **Source**: github ([https://github.com/beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next))  
> **Source Version**: `650ff2ee`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T04:29:16.604Z  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): beautifulrem/tdl-next

> **Canonical Artifact**: `07_PROJECT_LEARNING/beautifulrem-tdl-next-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T04:29:16.453Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `beautifulrem/tdl-next`
- **Description**: A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 3001 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/tdl-cli/src/progress/render.rs`
```
use tdl_core::brand;
use tdl_core::text::{
    display_width, format_duration_secs, format_rate, percent, truncate_to_width,
};
use tdl_core::{TransferState, format_binary_bytes};
use tdl_engine::TaskProgressSnapshot;

use super::InlineRenderOptions;
use super::state::InlineProgressState;
use super::sys::read_process_stats_line;
use crate::style::{Ink, Paint};

/// Bounded viewport dimensions for inline progress rendering (`width` cols x `height` rows).
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default)]
pub struct InlineArea {
    pub width: u16,
    pub height: u16,
}

impl InlineArea {
    pub const fn new(width: u16, height: u16) -> Self {
        Self { width, height }
    }
}

/// One rendered line: plain text, which all width math runs on, plus inked byte ranges.
#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub(super) struct Row {
    text: String,
    inks: Vec<(usize, usize, Ink)>,
}

impl Row {
    pub(super) fn push(&mut self, s: &str, ink: Option<Ink>) {
        let start = self.text.len();
        self.text.push_str(s);
        if let Some(ink) = ink {
            self.inks.push((start, self.text.len(), ink));
        }
    }

    pub(super) fn width(&self) -> usize {
        display_width(&self.text)
    }

    /// Truncates to `width` columns, clipping inks to the text that survives.
    pub(super) fn fit(mut self, width: usize) -> Self {
        let text = truncate_to_width(&self.text, width);
        if text != self.text {
            let keep = text
                .char_indices()
                .zip(self.text.chars())
                .find(|((_, a), b)| a != b)
                .map_or(text.len(), |((i, _), _)| i);
            self.inks.retain_mut(|(start, end, _)| {
                *end = (*end).min(keep);
                *start < *end
            });
            self.text = text;
        }
        self
    }

    /// The line with trailing blanks trimmed and inks applied through `paint`.
    pub(super) fn render(&self, paint: &Paint) -> String {
        let text = self.text.trim_end_matches(' ');
        if !paint.color {
            return text.to_string();
        }
        let mut out = String::new();
        let mut at = 0;
        for &(start, end, ink) in &self.inks {
            let end = end.min(text.len());
            if start < at || start >= end {
                continue;
            }
            out.push_str(&text[at..start]);
            out.push_str(&paint.ink(&text[start..end], ink));
            at = end;
        }
        out.push_str(&text[at..]);
        out
    }
}

/// Offscreen line buffer for inline progress rendering without any `ratatui` dependency.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct InlineBuffer {
    rows: Vec<Row>,
}

/// Computes bounded inline viewport height from terminal rows (`1..=8`, leaving headroom).
/// The last column stays free: a line that fills it leaves the cursor there, and the
/// erase that follows each frame would wipe its final character.
pub fn clamp_inline_area(cols: u16, rows: u16) -> InlineArea {
    let width = cols.saturating_sub(1).max(1);
    let height = rows.saturating_sub(2).clamp(1, 8);
    InlineArea::new(width, height)
}

/// Ink for a transfer state's glyph; tones come from [`brand::state_tone`] so the CLI
/// and the TUI agree on semantics and only differ in palette.
fn state_ink(state: TransferState) -> Ink {
    match brand::state_tone(state) {
        brand::StateTone::Active => Ink::Accent,
        brand::StateTone::Ok => Ink::Ok,
        brand::StateTone::Error => Ink::Err,
        brand::StateTone::Warn => Ink::Warn,
        brand::StateTone::Muted => Ink::Dim,
    }
}

/// Returns true once a task is no longer live in the inline viewport (completed, canceled,
/// or failed — all three are scrolled up into the permanent log by `on_task_state_changed`).
const fn is_done_state(state: TransferState) -> bool {
    state.is_terminal() || matches!(state, TransferState::Failed)
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum SettledStatus {
    Active,
    Ok,
    Failed,
    Paused,
    Canceled,
}

/// Aggregated progress over all tracked tasks; the header row and the finished-check
/// both read from this so they never disagree.
struct Totals {
    total_tasks: usize,
    done_tasks: usize,
    total_bytes: u64,
    done_bytes: u64,
    total_rate: u64,
    status: SettledStatus,
    all_logged: bool,
    pct: u64,
}

impl Totals {
    fn of(state: &InlineProgressState) -> Self {
        let tasks = || state.tasks.values();
        let total_tasks = state.tasks.len().max(state.total_added);
        let done_tasks = tasks()
            .filter(|t| t.state == TransferState::Completed)
            .count();
        let total_bytes: u64 = tasks()
            .map(|t| t.total_bytes)
            .fold(0u64, u64::saturating_add);
        let done_bytes: u64 = tasks()
            .map(|t| {
                if t.total_bytes > 0 {
                    t.bytes_done.min(t.total_bytes)
                } else {
                    t.bytes_done
                }
            })
            .fold(0u64, u64::saturating_add);
        let total_rate: u64 = tasks()
            .filter(|t| t.state == TransferState::Running)
            .map(|t| t.bytes_per_sec)
            .fold(0u64, u64::saturating_add);
        let all_logged = total_tasks > 0 && tasks().all(|t| is_done_state(t.state));
        let status = if state.settled && total_tasks > 0 {
            if tasks().any(|t| t.state == TransferState::Failed) {
                SettledStatus::Failed
            } else if tasks().any(|t| t.state == TransferState::Paused) {
                SettledStatus::Paused
            } else if tasks().any(|t| t.state == TransferState::Canceled) {
                SettledStatus::Canceled
            } else if tasks().all(|t| t.state == TransferState::Completed) {
                SettledStatus::Ok
            } else {
                SettledStatus::Canceled
            }
        } else {
            SettledStatus::Active
        };
        Self {
            total_tasks,
            done_tasks,
            total_bytes,
            done_bytes,
            total_rate,
            status,
            all_logged,
            pct: percent(
                done_bytes,
                total_bytes,
                total_tasks > 0 && done_tasks == total_tasks,
            ),
        }
    }
}

/// Footer lines below the task rows: the debug diagnostic and the process-stats line,
/// budgeted against the viewport height.
fn footer_lines(
    state: &InlineProgressState,
    opts: &InlineRenderOptions,
    height: usize,
) -> Vec<String> {
    let mut footer: Vec<String> = Vec::new();
    if opts.debug && height >= 2 {
        footer.push(state.last_diag.clone().unwrap_or_else(|| {
            format!(
                "debug: tasks={} lanes={} inflight={}",
                state.tasks.len(),
                state.pool.total_lanes,
                state.pool.total_in_flight,
            )
        }));
    }
    if !opts.disable_progress_ps
        && height >= 2 + footer.len()
        && let Some(ps) = read_process_stats_line()
    {
        footer.push(ps);
    }
    footer
}

/// Header: spinner, file count, overall bar, percent, speed, and time left.
fn header_row(state: &InlineProgressState, totals: &Totals, width: usize) -> Row {
    let finished = totals.status != SettledStatus::Active;
    let pct = totals.pct;
    let mut head = Row::default();
    let (glyph, ink) = match totals.status {
        SettledStatus::Ok => ("✓", Ink::Ok),
        SettledStatus::Failed => ("✗", Ink::Err),
        SettledStatus::Paused => ("‖", Ink::Warn),
        SettledStatus::Canceled => ("⊘", Ink::Dim),
        // The spinner drifts along the brand gradient while work is in flight.
        SettledStatus::Active => (
            brand::spinner(state.frame),
            Ink::grad(((state.frame % 40) as f32 / 20.0 - 1.0).abs()),
        ),
    };
    head.push(glyph, Some(ink));
    head.push(" ", None);
    head.push(
        &format!("{}/{}", totals.done_tasks, totals.total_tasks),
        Some(Ink::Key),
    );
    let rate = if finished {
        format_binary_bytes(totals.total_bytes)
    } else {
        format_rate(totals.total_rate)
    };
    let eta = (!finished && totals.total_rate > 0).then(|| {
        format_duration_secs(
            totals.total_bytes.saturating_sub(totals.done_bytes) / totals.total_rate,
        )
    });
    let tail = |head: &mut Row, full: bool| {
        head.push(&format!("  {pct:>3}%"), Some(Ink::Bold));
        if full || width >= 26 {
            head.push("  ", None);
            head.push(&rate, Some(Ink::Accent));
        }
        if full && let Some(eta) = &eta {
            head.push(&format!("  {eta} left"), Some(Ink::Dim));
        }
    };
    if width >= 50 {
        head.push(" files", Some(Ink::Dim));
        let mut probe = head.clone();
        tail(&mut probe, true);
        let bar = (width.saturating_sub(probe.width() + 2)).min(32);
        if bar >= 8 {
            head.push("  ", None);
            let ratio = pct as f64 / 100.0;
            let (full, half, rest) = brand::bar_cells(ratio, bar);
            let fill = brand::BAR_FULL.repeat(full) + if half { brand::BAR_HALF } else { "" };
            // A short band of light sweeps along the fill while transfers run.
            let glint = (state.frame % (full as u64 + 8)) as i64 - 4;
            for (i, g) in fill.chars().enumerate() {
                let ink = match Ink::fill(i, bar) {
                    Ink::Fill(t) if !finished && (i as i64 - glint).abs() <= 1 => Ink::Glint(t),
                    ink => ink,
                };
                head.push(&g.to_string(), Some(ink));
            }
            head.push(&brand::BAR_EMPTY.repeat(rest), Some(Ink::Dim));
        }
        tail(&mut head, true);
    } else {
        tail(&mut head, false);
    }
    head
}

/// Renders `InlineProgressState` into an offscreen [`InlineBuffer`] without
/// 
```

### Core Architecture Module: `crates/tdl-cli/src/progress/state.rs`
```
use std::collections::{BTreeMap, HashMap, HashSet};
use std::time::{Duration, Instant};

use tdl_core::text::{format_rate, sanitize_single_line};
use tdl_core::{TransferId, TransferState, format_binary_bytes};
use tdl_engine::{
    DcPoolTelemetry, EngineEvent, NoticeLevel, TaskProgressSnapshot, is_stale_transfer_update,
};

use super::render::Row;
use crate::style::Ink;

/// What a [`LogLine`] reports.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum LogKind {
    Done,
    Failed,
    Canceled,
    Wait,
    Warn,
    Error,
    Debug,
}

/// A finished transfer or notice, printed once above the live progress.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct LogLine {
    pub kind: LogKind,
    pub text: String,
    pub detail: Option<String>,
}

impl LogLine {
    pub(super) fn new(kind: LogKind, text: String, detail: Option<String>) -> Self {
        Self { kind, text, detail }
    }

    /// The line for logs and pipes, e.g. `done: a.mp4 (1.0 MiB)`.
    pub(super) fn plain(&self) -> String {
        let prefix = match self.kind {
            LogKind::Done => "done: ",
            LogKind::Failed => "failed: ",
            LogKind::Canceled => "canceled: ",
            LogKind::Wait => "",
            LogKind::Warn => "warn: ",
            LogKind::Error => "error: ",
            LogKind::Debug => "debug: ",
        };
        match (&self.detail, self.kind) {
            (Some(d), LogKind::Done) => format!("{prefix}{} ({d})", self.text),
            (Some(d), _) => format!("{prefix}{}: {d}", self.text),
            (None, _) => format!("{prefix}{}", self.text),
        }
    }

    /// The styled line printed above live progress, fitted to `width` columns.
    pub(super) fn row(&self, width: usize) -> Row {
        let (glyph, ink) = match self.kind {
            LogKind::Done => ("✓", Ink::Ok),
            LogKind::Failed | LogKind::Error => ("✗", Ink::Err),
            LogKind::Canceled => ("⊘", Ink::Dim),
            LogKind::Wait => ("◷", Ink::Warn),
            LogKind::Warn => ("!", Ink::Warn),
            LogKind::Debug => ("·", Ink::Dim),
        };
        let mut row = Row::default();
        row.push(glyph, Some(ink));
        row.push(" ", None);
        let text_ink = match self.kind {
            LogKind::Error | LogKind::Warn | LogKind::Wait => Some(ink),
            LogKind::Canceled | LogKind::Debug => Some(Ink::Dim),
            LogKind::Done | LogKind::Failed => None,
        };
        row.push(&self.text, text_ink);
        if let Some(d) = &self.detail {
            row.push("  ", None);
            let detail_ink = if self.kind == LogKind::Failed {
                Ink::Err
            } else {
                Ink::Dim
            };
            row.push(d, Some(detail_ink));
        }
        if self.kind == LogKind::Canceled {
            row.push("  canceled", Some(Ink::Dim));
        }
        row.fit(width)
    }
}

/// Coalesced in-memory state tracked by the inline progress renderer.
#[derive(Debug, Clone, Default)]
pub struct InlineProgressState {
    pub tasks: BTreeMap<TransferId, TaskProgressSnapshot>,
    pub labels: HashMap<TransferId, String>,
    pub pool: DcPoolTelemetry,
    pub last_diag: Option<String>,
    pub total_added: usize,
    /// Animation frame, advanced by the draw loop so spinners turn between events.
    pub frame: u64,
    /// Set by the draw loop once the command is done, so a pause between batches of
    /// transfers never reads as finished.
    pub settled: bool,
    rate_limit_last: HashMap<(Option<i32>, Option<i64>, tdl_engine::RateLimitKind), Instant>,
}

impl InlineProgressState {
    pub fn apply_event(&mut self, event: EngineEvent, debug: bool) -> Option<LogLine> {
        match event {
            EngineEvent::TaskAdded {
                task_id,
                destination,
                kind,
                total_bytes,
                namespace,
            } => self.on_task_added(
                task_id,
                destination.as_deref(),
                kind,
                total_bytes,
                namespace,
            ),
            EngineEvent::TaskStateChanged {
                task_id,
                to,
                reason,
                at_ms,
                ..
            } => self.on_task_state_changed(task_id, to, reason.as_deref(), at_ms),
            EngineEvent::TaskDestinationChanged {
                task_id,
                destination,
                ..
            } => {
                if let Some(label) = destination_label(destination.as_deref()) {
                    self.labels.insert(task_id, label);
                }
                None
            }
            EngineEvent::TransferProgress(mut snap) => {
                normalize_snapshot(&mut snap);
                if self.tasks.get(&snap.task_id).is_some_and(|existing| {
                    is_stale_transfer_update(
                        existing.updated_at_ms,
                        existing.state,
                        snap.updated_at_ms,
                        snap.state,
                        true,
                    )
                }) {
                    return None;
                }
                if debug {
                    self.last_diag = Some(format!(
                        "debug: chunk={}/{} workers={}/{} rate={}",
                        snap.chunks_done,
                        snap.total_chunks,
                        snap.active_workers,
                        snap.target_workers,
                        format_rate(snap.bytes_per_sec),
                    ));
                }
                self.tasks.insert(snap.task_id, snap);
                None
            }
            EngineEvent::RateLimitWait {
                dc_id,
                peer_id,
                wait_seconds,
                kind,
                ..
            } => self.on_rate_limit_wait(dc_id, peer_id, wait_seconds, kind, debug),
            EngineEvent::LogNotice { level, message, .. } => {
                let clean = sanitize_single_line(&message);
                if matches!(level, NoticeLevel::Warn) {
                    Some(LogLine::new(LogKind::Warn, clean, None))
                } else if debug {
                    self.last_diag = Some(format!("debug: {clean}"));
                    Some(LogLine::new(LogKind::Debug, clean, None))
                } else {
                    None
                }
            }
            EngineEvent::Error { message, .. } => Some(LogLine::new(
                LogKind::Error,
                sanitize_single_line(&message),
                None,
            )),
        }
    }

    fn on_task_added(
        &mut self,
        task_id: TransferId,
        destination: Option<&std::path::Path>,
        kind: tdl_core::TransferKind,
        total_bytes: u64,
        namespace: tdl_core::Namespace,
    ) -> Option<LogLine> {
        // A task can already be present after recovering a snapshot.
        if !self.tasks.contains_key(&task_id) {
            self.total_added += 1;
        }
        let label = destination_label(destination)
            .unwrap_or_else(|| format!("{kind:?} {}", &task_id.to_string()[..8]));
        self.labels.insert(task_id, label);
        self.tasks.entry(task_id).or_insert_with(|| {
            TaskProgressSnapshot::queued(task_id, namespace, kind, total_bytes, 0)
        });
        None
    }

    fn on_rate_limit_wait(
        &mut self,
        dc_id: Option<i32>,
        peer_id: Option<i64>,
        wait_seconds: u32,
        kind: tdl_engine::RateLimitKind,
        debug: bool,
    ) -> Option<LogLine> {
        let scope = match (dc_id, peer_id) {
            (_, Some(id)) => format!(" on chat {id}"),
            (Some(id), None) => format!(" on DC {id}"),
            (None, None) => String::new(),
        };
        let msg = format!("rate-limit {kind:?}{scope} ({wait_seconds}s)");
        if debug {
            self.last_diag = Some(format!("debug: {msg}"));
        }
        let key = (dc_id, peer_id, kind);
        let now = Instant::now();
        let recent = self
            .rate_limit_last
            .get(&key)
            .is_some_and(|at| now.duration_since(*at) < Duration::from_secs(5));
        if wait_seconds == 0 || recent {
            None
        } else {
            self.rate_limit_last.insert(key, now);
            Some(LogLine::new(LogKind::Wait, msg, None))
        }
    }

    fn on_task_state_changed(
        &mut self,
        task_id: TransferId,
        to: TransferState,
        reason: Option<&str>,
        at_ms: i64,
    ) -> Option<LogLine> {
        if let Some(snap) = self.tasks.get_mut(&task_id) {
            if is_stale_transfer_update(snap.updated_at_ms, snap.state, at_ms, to, false) {
                return None;
            }
            snap.state = to;
            snap.updated_at_ms = at_ms;
            normalize_snapshot(snap);
        }
        let name = self
            .labels
            .get(&task_id)
            .cloned()
            .unwrap_or_else(|| task_id.to_string());
        match to {
            TransferState::Completed => {
                let bytes = self
                    .tasks
                    .get(&task_id)
                    .map_or(0, |t| t.total_bytes.max(t.bytes_done));
                Some(LogLine::new(
                    LogKind::Done,
                    name,
                    Some(format_binary_bytes(bytes)),
                ))
            }
            TransferState::Failed => {
                let why = reason.unwrap_or("failed");
                Some(LogLine::new(
                    LogKind::Failed,
                    name,
                    Some(sanitize_single_line(why)),
                ))
            }
            TransferState::Canceled => Some(LogLine::new(LogKind::Canceled, name, None)),
            _ => None,
        }
    }

    pub fn reconcile_snapshot(&mut self, tasks: Vec<TaskProgressSnapshot>, pool: DcPoolTelemetry) {
        self.apply_
```

### Core Architecture Module: `crates/tdl-core/src/brand.rs`
```
//! The tdl-next look shared by the CLI and the TUI: the banner, the gradient, and status
//! glyphs. Plain data only; each front end maps it onto its own color type.

use crate::TransferState;

pub type Rgb = (u8, u8, u8);

const TELEGRAM_BLUE: Rgb = (0x2A, 0xAB, 0xEE);
const RUST_ORANGE: Rgb = (0xE5, 0x53, 0x3A);

/// The four named ANSI colors that stand in for the gradient without truecolor.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Named {
    Cyan,
    Blue,
    Magenta,
    Red,
}

/// Telegram blue to Rust orange along `t` in `0..=1`. The hue climbs through violet and
/// pink so the middle stays saturated instead of going gray.
pub fn gradient(t: f32) -> Rgb {
    let t = t.clamp(0.0, 1.0);
    let (h0, s0, v0) = to_hsv(TELEGRAM_BLUE);
    let (h1, s1, v1) = to_hsv(RUST_ORANGE);
    let h1 = if h1 < h0 { h1 + 360.0 } else { h1 };
    from_hsv(
        (h0 + (h1 - h0) * t) % 360.0,
        s0 + (s1 - s0) * t,
        v0 + (v1 - v0) * t,
    )
}

/// The named color nearest to [`gradient`] at `t`.
pub fn gradient_named(t: f32) -> Named {
    match t {
        t if t < 0.2 => Named::Cyan,
        t if t < 0.45 => Named::Blue,
        t if t < 0.75 => Named::Magenta,
        _ => Named::Red,
    }
}

/// Whether a `NO_COLOR` value disables color: any non-empty value does.
pub fn no_color(value: Option<&str>) -> bool {
    value.is_some_and(|v| !v.is_empty())
}

/// Whether a `COLORTERM` value promises 24-bit color.
pub fn truecolor(colorterm: Option<&str>) -> bool {
    colorterm
        .is_some_and(|v| v.eq_ignore_ascii_case("truecolor") || v.eq_ignore_ascii_case("24bit"))
}

fn to_hsv((r, g, b): Rgb) -> (f32, f32, f32) {
    let (r, g, b) = (
        f32::from(r) / 255.0,
        f32::from(g) / 255.0,
        f32::from(b) / 255.0,
    );
    let max = r.max(g).max(b);
    let d = max - r.min(g).min(b);
    let h = if d == 0.0 {
        0.0
    } else if max == r {
        60.0 * ((g - b) / d).rem_euclid(6.0)
    } else if max == g {
        60.0 * ((b - r) / d + 2.0)
    } else {
        60.0 * ((r - g) / d + 4.0)
    };
    (h, if max == 0.0 { 0.0 } else { d / max }, max)
}

fn from_hsv(h: f32, s: f32, v: f32) -> Rgb {
    let c = v * s;
    let x = c * (1.0 - ((h / 60.0).rem_euclid(2.0) - 1.0).abs());
    let (r, g, b) = match (h / 60.0) as u32 {
        0 => (c, x, 0.0),
        1 => (x, c, 0.0),
        2 => (0.0, c, x),
        3 => (0.0, x, c),
        4 => (x, 0.0, c),
        _ => (c, 0.0, x),
    };
    let byte = |f: f32| ((f + v - c) * 255.0).round().clamp(0.0, 255.0) as u8;
    (byte(r), byte(g), byte(b))
}

pub const SPINNER: [&str; 10] = ["⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"];
pub const BAR_FULL: &str = "━";
pub const BAR_HALF: &str = "╸";
pub const BAR_EMPTY: &str = "─";

/// Spinner frame for a tick counter.
pub fn spinner(frame: u64) -> &'static str {
    SPINNER[(frame % SPINNER.len() as u64) as usize]
}

/// Full cells, whether a half cell follows, and empty cells for a `width`-cell bar.
pub fn bar_cells(ratio: f64, width: usize) -> (usize, bool, usize) {
    let halves = (ratio.clamp(0.0, 1.0) * width as f64 * 2.0).round() as usize;
    let (full, half) = (halves / 2, halves % 2 == 1);
    (full, half, width.saturating_sub(full + usize::from(half)))
}

/// One-cell glyph for a transfer state; running states spin with `frame`.
pub fn state_glyph(state: TransferState, frame: u64) -> &'static str {
    match state {
        TransferState::Running | TransferState::Resolving => spinner(frame),
        TransferState::Queued => "○",
        TransferState::Paused => "‖",
        TransferState::WaitingRateLimit => "◷",
        TransferState::Failed => "✗",
        TransferState::Completed => "✓",
        TransferState::Canceled => "⊘",
    }
}

/// How strongly a transfer state should be emphasized. Front ends map these tones onto
/// their own color types so the CLI and the TUI never disagree about semantics.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum StateTone {
    Active,
    Ok,
    Error,
    Warn,
    Muted,
}

/// The tone of a transfer state: running states are active, completion is ok, failure is
/// an error, paused and rate-limited are warnings, and queued or canceled are muted.
pub fn state_tone(state: TransferState) -> StateTone {
    match state {
        TransferState::Running | TransferState::Resolving => StateTone::Active,
        TransferState::Completed => StateTone::Ok,
        TransferState::Failed => StateTone::Error,
        TransferState::Paused | TransferState::WaitingRateLimit => StateTone::Warn,
        TransferState::Queued | TransferState::Canceled => StateTone::Muted,
    }
}

/// Plain-language state name.
pub const fn state_label(state: TransferState) -> &'static str {
    match state {
        TransferState::Queued => "queued",
        TransferState::Resolving => "starting",
        TransferState::Running => "running",
        TransferState::Paused => "paused",
        TransferState::WaitingRateLimit => "rate limited",
        TransferState::Failed => "failed",
        TransferState::Completed => "done",
        TransferState::Canceled => "canceled",
    }
}

/// Six-pixel-tall letters; two pixel rows share one terminal row through half blocks.
const FONT: [(char, [&str; 6]); 7] = [
    (
        'T',
        ["######", "..##..", "..##..", "..##..", "..##..", "..##.."],
    ),
    (
        'D',
        ["#####.", "##..##", "##..##", "##..##", "##..##", "#####."],
    ),
    (
        'L',
        ["##....", "##....", "##....", "##....", "##....", "######"],
    ),
    ('-', ["....", "....", "####", "....", "....", "...."]),
    (
        'N',
        ["##..##", "###.##", "######", "##.###", "##..##", "##..##"],
    ),
    (
        'E',
        ["######", "##....", "#####.", "##....", "##....", "######"],
    ),
    (
        'X',
        ["##..##", "##..##", ".####.", ".####.", "##..##", "##..##"],
    ),
];
/// The block-letter wordmark spelled out by the banner font.
pub const WORDMARK: &str = "TDL-NEXT";
/// Brand label shown alongside the wordmark in CLI help, `tdln version`, and the TUI splash.
pub const LABEL: &str = "Telegram × Rust";
/// Short tagline shown under the banner in `tdln version` and the TUI splash.
pub const TAGLINE: &str = "Fast, resumable Telegram media transfers";
const HATCH_LEFT: u16 = 5;
const MARGIN: u16 = 2;

/// What a banner cell draws, so front ends can color and animate each part.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Ink {
    Word,
    Shadow,
    Hatch,
    Label,
    Version,
    Subtitle,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct BannerCell {
    pub x: u16,
    pub y: u16,
    pub ch: char,
    pub ink: Ink,
}

/// The startup banner: the block word with a dithered drop shadow, diagonal hatching on
/// both sides, a label and version above, and a subtitle below.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Banner {
    pub width: u16,
    pub height: u16,
    /// Columns covered by the word, for gradients that span only the letters.
    pub word: (u16, u16),
    pub cells: Vec<BannerCell>,
}

/// Word pixels plus a shadow one pixel right and one down: `#` ink, `s` shadow.
fn word_pixels() -> Vec<Vec<u8>> {
    let mut rows = vec![Vec::new(); 6];
    for ch in WORDMARK.chars() {
        let glyph = FONT
            .iter()
            .find(|(c, _)| *c == ch)
            .map_or(&FONT[3].1, |(_, g)| g);
        for (row, line) in rows.iter_mut().zip(glyph) {
            row.extend(line.bytes());
            row.push(b'.');
        }
    }
    let width = rows[0].len();
    let mut px = vec![vec![b'.'; width + 1]; 8];
    for (y, row) in rows.iter().enumerate() {
        for (x, &p) in row.iter().enumerate() {
            if p == b'#' {
                px[y][x] = b'#';
            }
        }
    }
    for y in (1..8).rev() {
        for x in (1..=width).rev() {
            if px[y][x] == b'.' && px[y - 1][x - 1] == b'#' {
                px[y][x] = b's';
            }
        }
    }
    px
}

impl Banner {
    #[cfg(test)]
    fn word_width() -> u16 {
        u16::try_from(word_pixels()[0].len()).unwrap_or(u16::MAX)
    }

    /// Lays the banner out across `width` columns, or `None` when the word does not fit.
    /// The left hatching is dropped first on narrow terminals.
    pub fn new(width: u16, label: &str, version: &str, subtitle: &str) -> Option<Self> {
        let px = word_pixels();
        let ww = u16::try_from(px[0].len()).unwrap_or(u16::MAX);
        let left = if width >= HATCH_LEFT + 2 * MARGIN + ww + 4 {
            HATCH_LEFT + MARGIN
        } else if width >= ww + 2 {
            1
        } else {
            return None;
        };
        let right = left + ww + MARGIN;
        let mut cells = Vec::new();
        let mut put = |x: u16, y: u16, ch: char, ink: Ink| {
            if x < width && ch != ' ' {
                cells.push(BannerCell { x, y, ch, ink });
            }
        };
        for y in 0..4u16 {
            for x in 0..ww {
                let (top, bottom) = (
                    px[usize::from(y) * 2][usize::from(x)],
                    px[usize::from(y) * 2 + 1][usize::from(x)],
                );
                let (ch, ink) = match (top, bottom) {
                    (b'#', b'#') => ('█', Ink::Word),
                    (b'#', _) => ('▀', Ink::Word),
                    (_, b'#') => ('▄', Ink::Word),
                    (b's', _) | (_, b's') => ('░', Ink::Shadow),
                    _ => continue,
                };
                put(left + x, y + 1, ch, ink);
            }
        }
        for y in 0..5u16 {
            if left > MARGIN {
                for x in 0..HATCH_LEFT {
                    put(x, y, '╱', Ink::Hatch);
                }
            }
            for x in right..width {
                put(x, y, '╱', Ink::Hatch);
            }
        }
        let room = usize::from(ww);
        let fits = label.chars().count() + version.chars().count() < room;
        for (i, ch) in lab
```

### Core Architecture Module: `crates/tdl-core/src/chunk.rs`
```
use serde::{Deserialize, Serialize};
use tdl_protocol::{ChunkSpec, MAX_PLANNED_CHUNKS, ONE_MIB, validate_download_chunk};

use crate::error::CoreError;

/// Alignment granularity for Telegram `upload.getFile` chunk scheduling.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum ChunkAlign {
    /// Standard 4 KiB alignment (`limit` must divide 1 MiB).
    Standard4KiB,
    /// Precise 1 KiB alignment (`precise = true`).
    Precise1KiB,
}

impl ChunkAlign {
    /// Returns true if this mode uses `precise = true` (1 KiB alignment).
    const fn is_precise(self) -> bool {
        matches!(self, Self::Precise1KiB)
    }

    /// Returns the alignment quantum in bytes (`4096` or `1024`).
    pub const fn bytes(self) -> u64 {
        match self {
            Self::Standard4KiB => 4096,
            Self::Precise1KiB => 1024,
        }
    }
}

/// Half-open byte interval `[start, end)` with `start < end`.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize, Deserialize)]
pub struct ByteRange {
    pub start: u64,
    pub end: u64,
}

impl ByteRange {
    /// Returns the number of bytes covered by `[start, end)`.
    pub const fn len(self) -> u64 {
        self.end.saturating_sub(self.start)
    }

    /// Returns true if the range covers zero bytes.
    pub const fn is_empty(self) -> bool {
        self.start >= self.end
    }
}

/// Interval-coalescing bitmap tracking completed byte ranges within `[0, total_size)`.
///
/// Invariant: `ranges` are strictly sorted, non-empty (`start < end <= total_size`),
/// disjoint, and non-adjacent (`ranges[i].end < ranges[i+1].start`).
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct ChunkBitmap {
    total_size: u64,
    ranges: Vec<ByteRange>,
}

impl ChunkBitmap {
    /// Creates an empty bitmap for a file of `total_size` bytes.
    pub fn new(total_size: u64) -> Self {
        Self {
            total_size,
            ranges: Vec::new(),
        }
    }

    /// Returns the total expected file size in bytes.
    pub const fn total_size(&self) -> u64 {
        self.total_size
    }

    /// Returns the sorted, disjoint, non-adjacent completed byte ranges.
    pub fn ranges(&self) -> &[ByteRange] {
        &self.ranges
    }

    /// Marks `[offset, offset + len)` (clamped to `total_size`) as completed and coalesces intervals.
    pub fn mark_range_done(&mut self, offset: u64, len: u64) {
        if len == 0 || offset >= self.total_size {
            return;
        }
        let end = offset.saturating_add(len).min(self.total_size);
        debug_assert!(end > offset);
        self.insert_coalesced(ByteRange { start: offset, end });
    }

    fn insert_coalesced(&mut self, mut new_range: ByteRange) {
        let pos = self.ranges.partition_point(|r| r.end < new_range.start);
        let mut merge_end = pos;
        while merge_end < self.ranges.len() && self.ranges[merge_end].start <= new_range.end {
            new_range.start = new_range.start.min(self.ranges[merge_end].start);
            new_range.end = new_range.end.max(self.ranges[merge_end].end);
            merge_end += 1;
        }
        if pos == merge_end {
            self.ranges.insert(pos, new_range);
        } else {
            self.ranges[pos] = new_range;
            if merge_end > pos + 1 {
                self.ranges.drain(pos + 1..merge_end);
            }
        }
    }

    /// Returns total completed bytes.
    pub fn completed_bytes(&self) -> u64 {
        self.ranges.iter().map(|r| r.len()).sum()
    }

    /// Returns true if the entire `[0, total_size)` range is completed (including `total_size == 0`).
    pub fn is_complete(&self) -> bool {
        self.total_size == 0
            || (self.ranges.len() == 1
                && self.ranges[0]
                    == ByteRange {
                        start: 0,
                        end: self.total_size,
                    })
    }

    /// Returns true if `[offset, offset + len)` (clamped to `total_size`) is completely covered.
    pub fn contains_range(&self, offset: u64, len: u64) -> bool {
        if len == 0 || offset >= self.total_size {
            return true;
        }
        let end = offset.saturating_add(len).min(self.total_size);
        let idx = self.ranges.partition_point(|r| r.start <= offset);
        if idx == 0 {
            return false;
        }
        let prev = self.ranges[idx - 1];
        prev.start <= offset && prev.end >= end
    }

    /// Returns exact missing complement intervals within `[0, total_size)`.
    pub fn missing_ranges(&self) -> Vec<ByteRange> {
        let mut missing = Vec::new();
        let mut cursor = 0u64;
        for &r in &self.ranges {
            if r.start > cursor {
                missing.push(ByteRange {
                    start: cursor,
                    end: r.start,
                });
            }
            cursor = cursor.max(r.end);
        }
        if cursor < self.total_size {
            missing.push(ByteRange {
                start: cursor,
                end: self.total_size,
            });
        }
        missing
    }

    /// Plans protocol-compliant aligned download chunks covering all missing ranges.
    pub fn missing_aligned_chunks(
        &self,
        chunk_size: i32,
        align: ChunkAlign,
    ) -> Result<Vec<ChunkSpec>, CoreError> {
        if self.is_complete() {
            return Ok(Vec::new());
        }
        if i64::try_from(self.total_size).is_err() {
            return Err(CoreError::InvalidChunkSpec(format!(
                "total_size {} exceeds i64::MAX",
                self.total_size
            )));
        }
        let precise = align.is_precise();
        validate_download_chunk(0, chunk_size, precise)?;
        let align_bytes = align.bytes();
        let step = chunk_size as u64;

        let mut planned: Vec<ChunkSpec> = Vec::new();
        let mut covered_up_to = 0u64;

        for gap in self.missing_ranges() {
            let gap_start = gap.start.max(covered_up_to);
            if gap_start >= gap.end {
                continue;
            }
            // Round down start to alignment boundary so protocol validation always passes.
            let mut offset = gap_start - (gap_start % align_bytes);
            debug_assert!(offset >= covered_up_to);

            while offset < gap.end {
                if planned.len() >= MAX_PLANNED_CHUNKS {
                    return Err(CoreError::InvalidChunkSpec(format!(
                        "missing_aligned_chunks exceeded planner cap {MAX_PLANNED_CHUNKS}"
                    )));
                }
                let cap = step.min(ONE_MIB - offset % ONE_MIB);
                let remaining = (gap.end - offset).min(cap);
                let limit = if precise {
                    remaining.div_ceil(align_bytes) * align_bytes
                } else if gap.end < self.total_size {
                    // Split interior gaps into legal powers of two without reading whole
                    // completed blocks. At EOF a larger limit costs no extra payload.
                    let aligned = remaining.next_multiple_of(align_bytes);
                    1u64 << aligned.ilog2()
                } else {
                    remaining
                        .next_power_of_two()
                        .min(1u64 << cap.ilog2())
                        .max(align_bytes)
                };
                let spec = validate_download_chunk(offset, limit as i32, precise)?;
                offset = offset.checked_add(spec.limit as u64).ok_or_else(|| {
                    CoreError::InvalidChunkSpec("chunk cursor overflow".to_string())
                })?;
                covered_up_to = covered_up_to.max(offset);
                planned.push(spec);
            }
        }

        Ok(planned)
    }

    /// Serializes ranges as packed little-endian `(start: u64, end: u64)` pairs.
    pub fn to_compact_bytes(&self) -> Vec<u8> {
        let mut out = Vec::with_capacity(self.ranges.len() * 16);
        for r in &self.ranges {
            out.extend_from_slice(&r.start.to_le_bytes());
            out.extend_from_slice(&r.end.to_le_bytes());
        }
        out
    }

    /// Decodes compact `(start: u64, end: u64)` pairs and validates strict sorted/disjoint invariants.
    pub fn from_compact_bytes(total_size: u64, data: &[u8]) -> Result<Self, CoreError> {
        if !data.len().is_multiple_of(16) {
            return Err(CoreError::InvalidChunkSpec(format!(
                "compact bitmap byte length {} is not a multiple of 16",
                data.len()
            )));
        }
        let mut ranges = Vec::with_capacity(data.len() / 16);
        let mut prev_end: Option<u64> = None;

        for pair in data.as_chunks::<16>().0 {
            let [s_buf, e_buf] = pair.as_chunks::<8>().0 else {
                unreachable!("16-byte chunk always contains two 8-byte halves");
            };
            let start = u64::from_le_bytes(*s_buf);
            let end = u64::from_le_bytes(*e_buf);
            if start >= end || end > total_size {
                return Err(CoreError::InvalidChunkSpec(format!(
                    "compact bitmap range [{start}, {end}) out of bounds for total_size {total_size}"
                )));
            }
            if let Some(pe) = prev_end
                && start <= pe
            {
                return Err(CoreError::InvalidChunkSpec(format!(
                    "compact bitmap ranges not strictly sorted/non-adjacent ({pe} vs {start})"
                )));
            }
            prev_end = Some(end);
            ranges.push(ByteRange { start, end });
        }

        Ok(Self { total_size, ranges })
    }
}

#[cfg(test)]
mod tests {
    use proptest::prelude::*;

    use super::*;

    #[test]
    fn coalesces_overlapping_and_adjacent_ranges() {
        let mut bm = ChunkBitmap::new(10_000);
        bm.mark_range_done(4096, 4096);
        bm.mark_range_done(0, 4096
```

### Core Architecture Module: `crates/tdl-core/src/config/duration.rs`
```
//! Go-style duration parsing (`5m`, `1h30m`, `200ms`, `1.5s`).

use std::time::Duration;

use crate::error::CoreError;

/// Parses a non-negative Go-style duration string (`"0"`, `"5m"`, `"1h30m"`, `"200ms"`, `"1.5s"`).
pub fn parse_go_duration(raw: &str) -> Result<Duration, CoreError> {
    let s = raw.trim();
    if s.is_empty() {
        return Err(CoreError::InvalidConfig(
            "empty duration string".to_string(),
        ));
    }
    let s = if let Some(rest) = s.strip_prefix('+') {
        rest
    } else if s.starts_with('-') {
        return Err(CoreError::InvalidConfig(format!(
            "duration cannot be negative: '{raw}'"
        )));
    } else {
        s
    };

    if s.is_empty() {
        return Err(CoreError::InvalidConfig(format!(
            "invalid duration '{raw}'"
        )));
    }

    if s == "0" {
        return Ok(Duration::ZERO);
    }

    let mut total_ns: u128 = 0;
    let mut rest = s;

    while !rest.is_empty() {
        // Parse integer or decimal magnitude
        let num_end = rest
            .find(|c: char| !(c.is_ascii_digit() || c == '.'))
            .ok_or_else(|| CoreError::InvalidConfig(format!("missing unit in duration '{raw}'")))?;
        if num_end == 0 {
            return Err(CoreError::InvalidConfig(format!(
                "invalid duration syntax '{raw}'"
            )));
        }
        let num_str = &rest[..num_end];
        if num_str == "." || num_str.bytes().filter(|&b| b == b'.').count() > 1 {
            return Err(CoreError::InvalidConfig(format!(
                "invalid numeric magnitude '{num_str}' in duration '{raw}'"
            )));
        }
        rest = &rest[num_end..];

        let unit_end = rest
            .find(|c: char| c.is_ascii_digit() || c == '.')
            .unwrap_or(rest.len());
        let unit = &rest[..unit_end];
        rest = &rest[unit_end..];

        let unit_ns: u128 = match unit {
            "ns" => 1,
            "us" | "µs" | "μs" => 1_000,
            "ms" => 1_000_000,
            "s" => 1_000_000_000,
            "m" => 60 * 1_000_000_000,
            "h" => 3_600 * 1_000_000_000,
            _ => {
                return Err(CoreError::InvalidConfig(format!(
                    "unknown unit '{unit}' in duration '{raw}'"
                )));
            }
        };

        let seg_ns = scale_decimal_ns(num_str, unit_ns)
            .ok_or_else(|| CoreError::InvalidConfig(format!("duration overflow in '{raw}'")))?;
        total_ns = total_ns
            .checked_add(seg_ns)
            .ok_or_else(|| CoreError::InvalidConfig(format!("duration overflow in '{raw}'")))?;
    }

    let secs = u64::try_from(total_ns / 1_000_000_000)
        .map_err(|_| CoreError::InvalidConfig(format!("duration too large: '{raw}'")))?;
    let nanos = (total_ns % 1_000_000_000) as u32;
    Ok(Duration::new(secs, nanos))
}

fn scale_decimal_ns(num_str: &str, unit_ns: u128) -> Option<u128> {
    if let Some((int_part, frac_part)) = num_str.split_once('.') {
        let whole: u128 = if int_part.is_empty() {
            0
        } else {
            int_part.parse().ok()?
        };
        // Fold right to left so fractional digits can contribute whole nanoseconds
        // even when the unit is not a power of ten.
        let frac_ns = frac_part.bytes().rev().fold(0, |ns, digit| {
            (ns + u128::from(digit - b'0') * unit_ns) / 10
        });
        whole.checked_mul(unit_ns)?.checked_add(frac_ns)
    } else {
        let whole: u128 = num_str.parse().ok()?;
        whole.checked_mul(unit_ns)
    }
}

```

### Core Architecture Module: `crates/tdl-core/src/config/mod.rs`
```
use std::fmt;
use std::io::Read as _;
use std::net::SocketAddr;
use std::path::{Path, PathBuf};
use std::str::FromStr;
use std::time::Duration;

use serde::{Deserialize, Deserializer, Serialize};
use tdl_protocol::{ProxyConfig, validate_download_chunk};
use zeroize::Zeroize as _;

use crate::error::CoreError;

mod duration;
#[cfg(test)]
mod tests;

pub use duration::parse_go_duration;

/// Default download filename template.
pub const DEFAULT_DL_TEMPLATE: &str = "{{ .DialogID }}_{{ .MessageID }}_{{ filenamify .FileName }}";

/// Maximum custom CA PEM bundle size accepted by config, update, and doctor probes.
const MAX_CUSTOM_CA_PEM_BYTES: usize = 1024 * 1024;

/// Reads a custom CA PEM bundle from a regular file, rejecting special files and oversized inputs.
pub fn read_bounded_ca_pem(path: &Path) -> std::io::Result<Vec<u8>> {
    let canonical = std::fs::canonicalize(path)?;
    let meta = std::fs::symlink_metadata(&canonical)?;
    if !meta.is_file() {
        return Err(std::io::Error::new(
            std::io::ErrorKind::InvalidInput,
            "custom CA PEM must be a regular file",
        ));
    }
    let mut options = std::fs::OpenOptions::new();
    options.read(true);
    #[cfg(unix)]
    {
        use std::os::unix::fs::OpenOptionsExt as _;
        #[cfg(target_os = "linux")]
        let flags = 0x0002_0000 | 0x0000_0800; // O_NOFOLLOW | O_NONBLOCK
        #[cfg(target_os = "macos")]
        let flags = 0x0000_0100 | 0x0000_0004; // O_NOFOLLOW | O_NONBLOCK
        #[cfg(not(any(target_os = "linux", target_os = "macos")))]
        let flags = 0;
        options.custom_flags(flags);
    }
    #[cfg(windows)]
    {
        use std::os::windows::fs::OpenOptionsExt as _;
        options.custom_flags(0x0020_0000); // FILE_FLAG_OPEN_REPARSE_POINT
    }
    let file = options.open(&canonical)?;
    let fd_meta = file.metadata()?;
    if !fd_meta.is_file() {
        return Err(std::io::Error::new(
            std::io::ErrorKind::InvalidInput,
            "custom CA PEM must be a regular file",
        ));
    }
    #[cfg(unix)]
    {
        use std::os::unix::fs::MetadataExt as _;
        if (meta.dev(), meta.ino()) != (fd_meta.dev(), fd_meta.ino()) {
            return Err(std::io::Error::new(
                std::io::ErrorKind::InvalidInput,
                "custom CA PEM changed while opening",
            ));
        }
    }
    #[cfg(windows)]
    {
        use std::os::windows::fs::MetadataExt as _;
        if fd_meta.file_attributes() & 0x0000_0400 != 0 {
            return Err(std::io::Error::new(
                std::io::ErrorKind::InvalidInput,
                "custom CA PEM must not be a reparse point",
            ));
        }
    }
    let mut buf = Vec::new();
    file.take((MAX_CUSTOM_CA_PEM_BYTES as u64) + 1)
        .read_to_end(&mut buf)?;
    if buf.len() > MAX_CUSTOM_CA_PEM_BYTES {
        return Err(std::io::Error::new(
            std::io::ErrorKind::InvalidData,
            format!("custom CA PEM exceeds {MAX_CUSTOM_CA_PEM_BYTES} byte limit"),
        ));
    }
    Ok(buf)
}

/// Strips any embedded `user:pass@` userinfo from a URL before logging or returning errors.
pub fn redact_url_credentials(raw: &str) -> String {
    match url::Url::parse(raw) {
        Ok(mut parsed) if !parsed.username().is_empty() || parsed.password().is_some() => {
            let _ = parsed.set_username("");
            let _ = parsed.set_password(None);
            parsed.to_string()
        }
        Ok(parsed) if parsed.host_str().is_some() => raw.to_string(),
        Ok(_) | Err(_) => {
            let trimmed = raw.trim_start_matches(|c: char| c <= '\u{0020}' || c.is_whitespace());
            let trimmed_offset = raw.len() - trimmed.len();
            if let Some(colon) = trimmed.find(':') {
                let norm_scheme: String = trimmed[..colon]
                    .bytes()
                    .filter(|&b| !matches!(b, b'\t' | b'\n' | b'\r'))
                    .map(|b| (b as char).to_ascii_lowercase())
                    .collect();
                let valid_scheme = norm_scheme
                    .as_bytes()
                    .first()
                    .is_some_and(u8::is_ascii_alphabetic)
                    && norm_scheme
                        .bytes()
                        .all(|b| b.is_ascii_alphanumeric() || matches!(b, b'+' | b'-' | b'.'));
                if valid_scheme && norm_scheme != "file" {
                    let is_special_non_file = matches!(
                        norm_scheme.as_str(),
                        "http" | "https" | "ws" | "wss" | "ftp"
                    );
                    let after_colon = &trimmed[colon + 1..];
                    let mut slash_len = 0;
                    let mut saw_slash = false;
                    for &b in after_colon.as_bytes() {
                        match b {
                            b'/' | b'\\' => {
                                saw_slash = true;
                                slash_len += 1;
                            }
                            b'\t' | b'\n' | b'\r' => slash_len += 1,
                            _ => break,
                        }
                    }
                    if saw_slash || is_special_non_file {
                        let auth_start = trimmed_offset + colon + 1 + slash_len;
                        let rest = &raw[auth_start..];
                        let auth_end = if is_special_non_file {
                            rest.find(['/', '\\', '?', '#'])
                        } else {
                            rest.find(['/', '?', '#'])
                        }
                        .unwrap_or(rest.len());
                        if let Some(at_pos) = rest[..auth_end].rfind('@') {
                            let mut out = String::with_capacity(raw.len() - at_pos - 1);
                            out.push_str(&raw[..auth_start]);
                            out.push_str(&rest[at_pos + 1..]);
                            return out;
                        }
                    }
                }
            }
            raw.to_string()
        }
    }
}

/// Built-in TDL Next API ID, registered by beautifulrem. Telegram shows the app title
/// registered for this ID in the active-sessions list.
const BUILTIN_APP_ID: i32 = 32_190_320;
/// Built-in TDL Next API hash.
///
/// Sessions created with an earlier built-in app (Go `tdl`'s 15055931) keep the credentials
/// stored with them, since an authorization stays bound to the app that created it.
const BUILTIN_APP_HASH: &str = "9ed80f256cff03113bf4055ef13fdd18";

/// Telegram Desktop API ID (`pkg/tclient/app.go`).
const DESKTOP_APP_ID: i32 = 2040;
/// Telegram Desktop API hash (`pkg/tclient/app.go`).
const DESKTOP_APP_HASH: &str = "b18441a1ff607e10a989891a5462e627";

/// Validated account/storage namespace (`-n` / `--ns`, `TDLN_NS`).
///
/// Must start with `[A-Za-z0-9]`, contain only `[A-Za-z0-9._-]`, be 1..=64 bytes,
/// and never contain `..`, `/`, `\`, NUL, or whitespace.
#[derive(Debug, Clone, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize)]
pub struct Namespace(String);

impl Namespace {
    /// Creates and validates a namespace string.
    pub fn new(raw: impl AsRef<str>) -> Result<Self, CoreError> {
        let s = raw.as_ref();
        if s.is_empty() || s.len() > 64 {
            return Err(CoreError::InvalidNamespace(format!(
                "namespace length must be 1..=64, got {}",
                s.len()
            )));
        }
        if s.contains("..") {
            return Err(CoreError::InvalidNamespace(
                "namespace must not contain '..'".to_string(),
            ));
        }
        let mut chars = s.chars();
        let Some(first) = chars.next() else {
            return Err(CoreError::InvalidNamespace(
                "namespace must not be empty".to_string(),
            ));
        };
        if !first.is_ascii_alphanumeric() {
            return Err(CoreError::InvalidNamespace(format!(
                "namespace must start with ASCII alphanumeric, got '{first}'"
            )));
        }
        for ch in chars {
            if !(ch.is_ascii_alphanumeric() || ch == '.' || ch == '_' || ch == '-') {
                return Err(CoreError::InvalidNamespace(format!(
                    "namespace contains invalid character '{ch}'"
                )));
            }
        }
        Ok(Self(s.to_string()))
    }

    /// Returns the validated namespace slice.
    pub fn as_str(&self) -> &str {
        &self.0
    }
}

impl Default for Namespace {
    fn default() -> Self {
        Self("default".to_string())
    }
}

impl fmt::Display for Namespace {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.0)
    }
}

impl FromStr for Namespace {
    type Err = CoreError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        Self::new(s)
    }
}

impl<'de> Deserialize<'de> for Namespace {
    fn deserialize<D>(deserializer: D) -> Result<Self, D::Error>
    where
        D: Deserializer<'de>,
    {
        let raw = String::deserialize(deserializer)?;
        Self::new(raw).map_err(serde::de::Error::custom)
    }
}

/// Telegram API application profile.
///
/// Custom `Debug` implementation redacts `api_hash`.
#[derive(Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum AppProfile {
    Builtin { api_id: i32, api_hash: String },
    Desktop { api_id: i32, api_hash: String },
    Custom { api_id: i32, api_hash: String },
}

impl AppProfile {
    /// Built-in default profile matching Go `AppBuiltin`.
    pub fn builtin() -> Self {
        Self::Builtin {
            api_id: BUILTIN_APP_ID,
            api_hash: BUILTIN_APP_HASH.to_string(),
        }
    }

    /// Telegram Desktop profile matching Go `AppDesktop`.
    pub fn desktop() -> Self {
        Self::Desktop {
            api_id: DESKTOP_APP_ID,
            api_hash: DESKTOP_APP_HASH.to_string(),
        }
    }

    /// Custom API credentials profile.
    pub fn custom(api_id: 
```

### Core Architecture Module: `crates/tdl-core/src/domain.rs`
```
use std::fmt;
use std::path::PathBuf;
use std::str::FromStr;

use serde::{Deserialize, Serialize};
use tdl_protocol::{FileLocation, MessageSummary, OriginRef};
use uuid::Uuid;

use crate::chunk::ChunkBitmap;
use crate::config::Namespace;
use crate::error::CoreError;

/// Globally unique identifier for a persistent transfer task.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize, Deserialize)]
pub struct TransferId(Uuid);

impl TransferId {
    /// Generates a random v4 [`TransferId`].
    pub fn new() -> Self {
        Self(Uuid::new_v4())
    }

    /// Constructs a [`TransferId`] directly from 16 raw UUID bytes.
    pub const fn from_bytes(bytes: [u8; 16]) -> Self {
        Self(Uuid::from_bytes(bytes))
    }

    /// Returns the underlying [`Uuid`].
    pub const fn as_uuid(self) -> Uuid {
        self.0
    }
}

impl Default for TransferId {
    fn default() -> Self {
        Self::new()
    }
}

impl fmt::Display for TransferId {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        self.0.fmt(f)
    }
}

impl FromStr for TransferId {
    type Err = CoreError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let id = Uuid::parse_str(s)
            .map_err(|e| CoreError::InvalidConfig(format!("invalid transfer ID '{s}': {e}")))?;
        Ok(Self(id))
    }
}

/// Kind of transfer operation managed by the engine.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum TransferKind {
    Download,
    Upload,
    Forward,
}

impl TransferKind {
    /// Returns the canonical lowercase storage/display label.
    pub const fn as_str(self) -> &'static str {
        match self {
            Self::Download => "download",
            Self::Upload => "upload",
            Self::Forward => "forward",
        }
    }
}

impl fmt::Display for TransferKind {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(self.as_str())
    }
}

/// Lifecycle state of a transfer task.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum TransferState {
    Queued,
    Resolving,
    Running,
    Paused,
    WaitingRateLimit,
    Completed,
    Failed,
    Canceled,
}

impl TransferState {
    /// Returns true if the state is strictly terminal (`Completed` or `Canceled`).
    pub const fn is_terminal(self) -> bool {
        matches!(self, Self::Completed | Self::Canceled)
    }

    /// Returns true if the task is currently in-flight (`Resolving`, `Running`, or `WaitingRateLimit`).
    pub const fn is_active(self) -> bool {
        matches!(
            self,
            Self::Resolving | Self::Running | Self::WaitingRateLimit
        )
    }

    /// Returns the canonical lowercase storage/display label.
    pub const fn as_str(self) -> &'static str {
        match self {
            Self::Queued => "queued",
            Self::Resolving => "resolving",
            Self::Running => "running",
            Self::Paused => "paused",
            Self::WaitingRateLimit => "waiting_rate_limit",
            Self::Completed => "completed",
            Self::Failed => "failed",
            Self::Canceled => "canceled",
        }
    }

    /// Validated state transition matrix (rejects self-transitions).
    const fn can_transition(from: Self, to: Self) -> bool {
        match (from, to) {
            (
                Self::Queued,
                Self::Resolving | Self::Running | Self::Paused | Self::Failed | Self::Canceled,
            ) => true,
            (
                Self::Resolving,
                Self::Queued
                | Self::Running
                | Self::Paused
                | Self::WaitingRateLimit
                | Self::Failed
                | Self::Canceled,
            ) => true,
            (
                Self::Running,
                Self::Queued
                | Self::Resolving
                | Self::Paused
                | Self::WaitingRateLimit
                | Self::Completed
                | Self::Failed
                | Self::Canceled,
            ) => true,
            (Self::Paused, Self::Queued | Self::Resolving | Self::Running | Self::Canceled) => true,
            (
                Self::WaitingRateLimit,
                Self::Queued
                | Self::Resolving
                | Self::Running
                | Self::Paused
                | Self::Failed
                | Self::Canceled,
            ) => true,
            (Self::Failed, Self::Queued) => true,
            (Self::Completed, _) | (Self::Canceled, _) => false,
            _ => false,
        }
    }
}

impl fmt::Display for TransferState {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(self.as_str())
    }
}

/// Media descriptor with origin context for `FILE_REFERENCE_EXPIRED` refresh.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct MediaDescriptor {
    pub file_name: Option<String>,
    pub mime_type: Option<String>,
    pub size: Option<u64>,
    pub location: FileLocation,
    pub origin: OriginRef,
}

impl TryFrom<MessageSummary> for MediaDescriptor {
    type Error = CoreError;

    fn try_from(msg: MessageSummary) -> Result<Self, Self::Error> {
        let media = msg.media.ok_or_else(|| {
            CoreError::InvalidConfig(format!("message {} has no media attachment", msg.id))
        })?;
        Ok(Self {
            file_name: media.file_name,
            mime_type: media.mime_type,
            size: media.size,
            location: media.location,
            origin: media.origin,
        })
    }
}

/// Persistent transfer task record shared across `tdl-core`, `tdl-storage`, and `tdl-engine`.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct TransferTask {
    pub id: TransferId,
    pub namespace: Namespace,
    pub kind: TransferKind,
    pub state: TransferState,
    pub media: Option<MediaDescriptor>,
    pub destination: Option<PathBuf>,
    pub staging_path: Option<PathBuf>,
    pub bitmap: ChunkBitmap,
    pub created_at_ms: i64,
    pub updated_at_ms: i64,
    pub rate_limit_until_ms: Option<i64>,
    pub attempt: u32,
    pub last_error: Option<String>,
}

impl TransferTask {
    /// Creates a new `Queued` transfer task.
    pub fn new(namespace: Namespace, kind: TransferKind, total_size: u64, now_ms: i64) -> Self {
        Self {
            id: TransferId::new(),
            namespace,
            kind,
            state: TransferState::Queued,
            media: None,
            destination: None,
            staging_path: None,
            bitmap: ChunkBitmap::new(total_size),
            created_at_ms: now_ms,
            updated_at_ms: now_ms,
            rate_limit_until_ms: None,
            attempt: 0,
            last_error: None,
        }
    }

    /// Returns true if transitioning from the current state to `next` is permitted.
    pub const fn can_transition_to(&self, next: TransferState) -> bool {
        TransferState::can_transition(self.state, next)
    }

    /// Transitions the task to `next`, returning the previous state or [`CoreError::InvalidStateTransition`].
    pub fn transition_to(
        &mut self,
        next: TransferState,
        now_ms: i64,
    ) -> Result<TransferState, CoreError> {
        if !self.can_transition_to(next) {
            return Err(CoreError::InvalidStateTransition {
                from: self.state.to_string(),
                to: next.to_string(),
            });
        }
        let prev = self.state;
        if prev == TransferState::WaitingRateLimit && next != TransferState::WaitingRateLimit {
            self.rate_limit_until_ms = None;
        }
        if next == TransferState::Running {
            self.attempt = self.attempt.saturating_add(1);
        }
        self.state = next;
        self.updated_at_ms = now_ms;
        Ok(prev)
    }
}

#[cfg(test)]
mod tests {
    use proptest::prelude::*;
    use tdl_protocol::{PeerIdKind, PeerRefData};

    use super::*;

    const ALL_STATES: [TransferState; 8] = [
        TransferState::Queued,
        TransferState::Resolving,
        TransferState::Running,
        TransferState::Paused,
        TransferState::WaitingRateLimit,
        TransferState::Completed,
        TransferState::Failed,
        TransferState::Canceled,
    ];

    fn arb_state() -> impl Strategy<Value = TransferState> {
        (0..8usize).prop_map(|i| ALL_STATES[i])
    }

    #[test]
    fn media_descriptor_and_transfer_id_roundtrip() {
        let id = TransferId::new();
        let parsed = TransferId::from_str(&id.to_string()).expect("parse uuid");
        assert_eq!(id, parsed);

        let msg = MessageSummary {
            id: 42,
            peer: PeerRefData {
                id: 100,
                kind: PeerIdKind::Channel,
                access_hash: Some(999),
            },
            from_id: None,
            reply_to_msg_id: None,
            reply_to_top_id: None,
            grouped_id: Some(77),
            date: 1_700_000_000,
            text: "caption".into(),
            media: Some(tdl_protocol::MediaSummary {
                file_name: Some("video.mp4".into()),
                mime_type: Some("video/mp4".into()),
                size: Some(4096),
                location: FileLocation::Document {
                    dc_id: 5,
                    id: 10,
                    access_hash: 20,
                    file_reference: vec![1, 2, 3],
                    thumb_size: None,
                },
                origin: OriginRef::Message {
                    peer: PeerRefData {
                        id: 100,
                        kind: PeerIdKind::Channel,
                        access_hash: Some(999),
                    },
                    message_id: 42,
                },
                video_meta: None,
                audio_meta: None,
            }),
            views: None,
            forwards: None,
            mentioned: false,
   
```

### Core Architecture Module: `crates/tdl-core/src/error.rs`
```
use thiserror::Error;

/// Unified error type for `tdl-core` pure-domain operations.
#[derive(Debug, Clone, PartialEq, Eq, Error)]
pub enum CoreError {
    #[error("invalid transfer state transition from {from} to {to}")]
    InvalidStateTransition { from: String, to: String },

    #[error("invalid chunk specification: {0}")]
    InvalidChunkSpec(String),

    #[error("unsafe path: {0}")]
    UnsafePath(String),

    #[error("invalid filename: {0}")]
    InvalidFilename(String),

    #[error("invalid export payload: {0}")]
    InvalidExport(String),

    #[error("invalid Telegram link: {0}")]
    InvalidLink(String),

    #[error("invalid configuration: {0}")]
    InvalidConfig(String),

    #[error("invalid namespace: {0}")]
    InvalidNamespace(String),

    #[error("template error: {0}")]
    TemplateError(String),

    #[error("tdata error: {0}")]
    TdataError(String),

    #[error("I/O error: {0}")]
    Io(String),
}

impl From<std::io::Error> for CoreError {
    fn from(err: std::io::Error) -> Self {
        Self::Io(err.to_string())
    }
}

impl From<tdl_protocol::ProtocolError> for CoreError {
    fn from(err: tdl_protocol::ProtocolError) -> Self {
        match err {
            tdl_protocol::ProtocolError::InvalidChunkSpec(msg) => Self::InvalidChunkSpec(msg),
            tdl_protocol::ProtocolError::InvalidLink(msg) => Self::InvalidLink(msg),
            tdl_protocol::ProtocolError::ProxyError(msg) => Self::InvalidConfig(msg),
            other => Self::InvalidConfig(other.to_string()),
        }
    }
}

#[cfg(test)]
mod tests {
    use super::CoreError;

    #[test]
    fn core_error_fits_clippy_result_large_err_limit() {
        assert!(std::mem::size_of::<CoreError>() <= 128);
    }
}

```

### Core Architecture Module: `crates/tdl-core/src/export.rs`
```
use std::fmt;
use std::io::{BufReader, Read};

use serde::de::{self, DeserializeSeed, IgnoredAny, MapAccess, SeqAccess, Visitor};
use tdl_protocol::PeerIdKind;

use crate::error::CoreError;

/// Single-pass O(1)-per-message streaming parser for Telegram Desktop `result.json`
/// and `tdln chat export` `tdln-export.json`.
#[derive(Debug, Clone, Copy, Default)]
pub struct ExportStreamParser;

impl ExportStreamParser {
    /// Streams the export JSON from `reader` and returns its chat id with the ids of its
    /// `"message"` entries (only those with a file or photo when `only_media`), without
    /// buffering the message array or allocating a `serde_json::Value` tree for `"raw"` fields.
    pub fn collect_message_ids<R: Read>(
        reader: R,
        only_media: bool,
    ) -> Result<(i64, Vec<i32>), CoreError> {
        let (id, _, ids) = Self::collect_typed_message_ids(reader, only_media)?;
        Ok((id, ids))
    }

    /// Like [`Self::collect_message_ids`] but also maps a recognized root `"type"`
    /// (Telegram Desktop `saved_messages`/`personal_chat`/`private_group`/`private_channel`/
    /// ... and `tdln chat export` `user`/`chat`/`channel`) to its [`PeerIdKind`].
    /// Untyped exports and unrecognized kinds return `None`, keeping the legacy resolution.
    /// A typed chat kind must be honored because peer-id sequences overlap between kinds.
    pub fn collect_typed_message_ids<R: Read>(
        reader: R,
        only_media: bool,
    ) -> Result<(i64, Option<PeerIdKind>, Vec<i32>), CoreError> {
        let mut de = serde_json::Deserializer::from_reader(BufReader::new(reader));
        let mut state = StreamState {
            chat_id: None,
            kind: None,
            saw_messages: false,
            only_media,
            ids: Vec::new(),
        };

        RootSeed { state: &mut state }
            .deserialize(&mut de)
            .map_err(|e| CoreError::InvalidExport(format!("failed to parse export JSON: {e}")))?;

        de.end()
            .map_err(|e| CoreError::InvalidExport(format!("trailing or truncated JSON: {e}")))?;

        let chat_id = state
            .chat_id
            .filter(|&id| id != 0)
            .ok_or_else(|| CoreError::InvalidExport("missing or zero chat id".to_string()))?;

        if !state.saw_messages {
            return Err(CoreError::InvalidExport(
                "missing 'messages' array in export JSON".to_string(),
            ));
        }

        Ok((chat_id, state.kind, state.ids))
    }
}

struct StreamState {
    chat_id: Option<i64>,
    kind: Option<PeerIdKind>,
    saw_messages: bool,
    only_media: bool,
    ids: Vec<i32>,
}

struct RootSeed<'s> {
    state: &'s mut StreamState,
}

impl<'de> DeserializeSeed<'de> for RootSeed<'_> {
    type Value = ();

    fn deserialize<D>(self, deserializer: D) -> Result<(), D::Error>
    where
        D: serde::Deserializer<'de>,
    {
        deserializer.deserialize_map(RootVisitor { state: self.state })
    }
}

#[derive(serde::Deserialize)]
#[serde(rename_all = "snake_case")]
enum RootFieldKey {
    Id,
    Name,
    Type,
    Messages,
    #[serde(other)]
    Ignore,
}

#[derive(serde::Deserialize)]
#[serde(rename_all = "snake_case")]
enum MessageFieldKey {
    Id,
    Type,
    File,
    Photo,
    Date,
    DateUnixtime,
    #[serde(other)]
    Ignore,
}

struct RootVisitor<'s> {
    state: &'s mut StreamState,
}

impl<'de> Visitor<'de> for RootVisitor<'_> {
    type Value = ();

    fn expecting(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        formatter.write_str("a Telegram export JSON object")
    }

    fn visit_map<M>(self, mut map: M) -> Result<(), M::Error>
    where
        M: MapAccess<'de>,
    {
        while let Some(key) = map.next_key::<RootFieldKey>()? {
            match key {
                RootFieldKey::Id => {
                    let id = map.next_value::<Option<i64>>()?;
                    if let Some(v) = id {
                        self.state.chat_id = Some(v);
                    }
                }
                // Read but unused: a chat name that is not a string still rejects the export.
                RootFieldKey::Name => {
                    map.next_value::<Option<StrCheck<false>>>()?;
                }
                RootFieldKey::Type => {
                    self.state.kind = match map.next_value::<Option<String>>()?.as_deref() {
                        Some(
                            "saved_messages" | "replies" | "personal_chat" | "bot_chat" | "user",
                        ) => Some(PeerIdKind::User),
                        Some("private_group" | "chat") => Some(PeerIdKind::Chat),
                        Some(
                            "private_supergroup" | "public_supergroup" | "private_channel"
                            | "public_channel" | "channel",
                        ) => Some(PeerIdKind::Channel),
                        _ => None,
                    };
                }
                RootFieldKey::Messages => {
                    self.state.saw_messages = true;
                    map.next_value_seed(MessagesSeqSeed {
                        state: &mut *self.state,
                    })?;
                }
                RootFieldKey::Ignore => {
                    map.next_value::<IgnoredAny>()?;
                }
            }
        }
        Ok(())
    }
}

struct MessagesSeqSeed<'s> {
    state: &'s mut StreamState,
}

impl<'de> DeserializeSeed<'de> for MessagesSeqSeed<'_> {
    type Value = ();

    fn deserialize<D>(self, deserializer: D) -> Result<(), D::Error>
    where
        D: serde::Deserializer<'de>,
    {
        deserializer.deserialize_seq(MessagesSeqVisitor { state: self.state })
    }
}

struct MessagesSeqVisitor<'s> {
    state: &'s mut StreamState,
}

impl<'de> Visitor<'de> for MessagesSeqVisitor<'_> {
    type Value = ();

    fn expecting(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        formatter.write_str("a messages JSON array")
    }

    fn visit_seq<A>(self, mut seq: A) -> Result<(), A::Error>
    where
        A: SeqAccess<'de>,
    {
        while let Some(maybe_msg) = seq.next_element_seed(MessageSeed)? {
            let Some(msg) = maybe_msg else {
                continue;
            };
            if self.state.only_media && !msg.has_media {
                continue;
            }
            self.state.ids.push(msg.id);
        }
        Ok(())
    }
}

struct ParsedMessage {
    id: i32,
    has_media: bool,
}

struct MessageSeed;

impl<'de> DeserializeSeed<'de> for MessageSeed {
    type Value = Option<ParsedMessage>;

    fn deserialize<D>(self, deserializer: D) -> Result<Self::Value, D::Error>
    where
        D: serde::Deserializer<'de>,
    {
        deserializer.deserialize_any(MessageVisitor)
    }
}

struct MessageVisitor;

impl<'de> Visitor<'de> for MessageVisitor {
    type Value = Option<ParsedMessage>;

    fn expecting(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        formatter.write_str("a message JSON object or ignored non-object item")
    }

    fn visit_map<M>(self, mut map: M) -> Result<Self::Value, M::Error>
    where
        M: MapAccess<'de>,
    {
        let mut id: Option<i64> = None;
        let mut is_message = false;
        let mut has_file = false;
        let mut has_photo = false;

        while let Some(key) = map.next_key::<MessageFieldKey>()? {
            match key {
                MessageFieldKey::Id => {
                    id = map.next_value::<Option<i64>>()?;
                }
                MessageFieldKey::Type => {
                    is_message = map
                        .next_value::<Option<StrCheck<true>>>()?
                        .is_some_and(|v| v.0);
                }
                MessageFieldKey::File => {
                    has_file = map
                        .next_value::<Option<StrCheck<false>>>()?
                        .is_some_and(|v| v.0);
                }
                MessageFieldKey::Photo => {
                    has_photo = map
                        .next_value::<Option<StrCheck<false>>>()?
                        .is_some_and(|v| v.0);
                }
                // Dates are not used, but a date of the wrong type still rejects the export.
                MessageFieldKey::Date => {
                    map.next_value::<Option<FlexTimestamp<true>>>()?;
                }
                MessageFieldKey::DateUnixtime => {
                    map.next_value::<Option<FlexTimestamp<false>>>()?;
                }
                MessageFieldKey::Ignore => {
                    // Zero-allocation skip for `"raw"`, `"text"`, `"text_entities"`, `"reactions"`, etc.
                    map.next_value::<IgnoredAny>()?;
                }
            }
        }

        let Some(raw_id) = id else {
            return Ok(None);
        };
        if raw_id <= 0 {
            return Ok(None);
        }
        let Ok(msg_id) = i32::try_from(raw_id) else {
            return Ok(None);
        };
        if !is_message {
            return Ok(None);
        }

        Ok(Some(ParsedMessage {
            id: msg_id,
            has_media: has_file || has_photo,
        }))
    }

    // Match Go `if mv.ValueType != jstream.Object { continue }`
    fn visit_bool<E: de::Error>(self, _v: bool) -> Result<Self::Value, E> {
        Ok(None)
    }
    fn visit_i64<E: de::Error>(self, _v: i64) -> Result<Self::Value, E> {
        Ok(None)
    }
    fn visit_u64<E: de::Error>(self, _v: u64) -> Result<Self::Value, E> {
        Ok(None)
    }
    fn visit_f64<E: de::Error>(self, _v: f64) -> Result<Self::Value, E> {
        Ok(None)
    }
    fn visit_str<E: de::Error>(self, _v: &str) -> Result<Self::Value, E> {
        Ok(None)
    }
    fn visit_unit<E: de::Error>(self) -> Result<Self::Value, E> {
        Ok(None)
    }
    fn visit_seq<A: SeqAccess<'de>>(self, mut seq: A) -> Result<Self::Value, A::Error> {
        while seq.next_element::<IgnoredAny>()?.is_s
```

### Core Architecture Module: `crates/tdl-core/src/lib.rs`
```
//! Pure-domain core library for TDL Next.
//!
//! Contains zero UI (`clap`, `ratatui`, `crossterm`), HTTP (`axum`, `hyper`, `reqwest`),
//! or SQLite dependencies. Wire-level value types are re-exported from `tdl-protocol`
//! (so this crate links the protocol stack), while `grammers-*` backend types stay
//! private to `tdl-protocol`.

pub mod brand;
mod chunk;
mod config;
mod domain;
mod error;
mod export;
mod links;
mod path;
pub mod tdata;
mod template;
pub mod text;

// Wire-level value types from `tdl-protocol` that other crates import through `tdl-core`
// (no `grammers-*` or backend traits).
pub use tdl_protocol::{
    BIG_FILE_THRESHOLD, ChunkSpec, ONE_MIB, OriginRef, PeerIdKind, PeerRefData, ProxyConfig,
    TakeoutSessionId, validate_download_chunk, validate_upload_part,
};

pub use chunk::{ByteRange, ChunkAlign, ChunkBitmap};
pub use config::{
    AppConfig, AppProfile, DEFAULT_DL_TEMPLATE, Namespace, StorageConfig, StorageKind,
    parse_env_bool, parse_go_duration, read_bounded_ca_pem, redact_url_credentials,
};
pub use domain::{MediaDescriptor, TransferId, TransferKind, TransferState, TransferTask};
pub use error::CoreError;
pub use export::ExportStreamParser;
pub use links::{LinkTarget, MessageSourceInput, parse_message_source, parse_peer_url};
pub use path::{SafePath, sanitize_filename_component, validate_path_segment};
pub use tdata::{
    DBI_MTP_AUTHORIZATION, LOCAL_ENCRYPT_SALT_SIZE, TdataAccount, TdataReader, account_data_prefix,
    create_local_key, discover_tdata_paths, encode_tdf_file, encrypt_local, open_tdf_file,
    parse_key_data, tdesktop_file_key,
};
pub use template::{
    CompiledTemplate, FileTemplateContext, TemplateRenderer, format_binary_bytes, tpl_filenamify,
};
pub use text::is_bidi_control;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5** (2026-12-08): **https://github.com/beautifulrem/tdl-next**
  *Symptoms*: 

- **Issue #4** (2026-12-04): **Harden tdl-next and simplify repository internals**
  *Symptoms*: ## Changes - Replace the yanked `pin-project-lite` release in the workspace and benchmark lockfiles. - Release the transfer permit when a task is canceled while waiting for another task to load Telegram app configuration.  ## Verification - Reproduced the cancellation failure with a deterministic regression test, then confirmed it passes with the fix. - Ran the engine pool tests, targeted Clippy, workspace formatting, and `cargo deny check`. - Ran the verified 50-file offline download benchmark for three iterations. 
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated comment: summarize by coderabbit.ai --> <!-- This is an auto-generated comment: skip review by coderabbit.ai -->  > [!IMPORTANT] > ## Draft PR not reviewed >  > Draft PRs are not automatically reviewed by default. >  > - [ ] <!-- {"checkboxId":"e9bb8d72-00e8-4f67-9cb2-caf3b22574fe"} --> Trigger a manual review >  > To automatically review draft PRs, update your CodeRabbit configuration: >  > ```yaml > reviews: >   auto_review: >     drafts: true > ```  <!-- end of auto-generated comment: skip review by coderabbit.ai -->  <!-- autopilot:start --> - [ ] <!-- {"checkboxId":"2708ad07-9f24-4260-9c11-7dc76a49f2e3"} --> <strong title="Keep fixing CodeRabbit findings and required CI, and resolving merge conflicts">Autofix</strong> · Keep fixing CodeRabbit findings and required CI, and resolving merge conflicts <!-- autopilot:end --> <!-- tips_start -->    Thanks for using [CodeRabbit](https://coderabbit.ai?utm_source=oss&utm_m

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

### Incident Patch 1: `6d3faac8` (2026-12-13)
**Commit Message**: fix(storage): interrupt SQLite lock waits on command cancellation

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -16,6 +16,7 @@ The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
 
 ### Fixed
 
+- Interrupt SQLite lock retries during CLI shutdown, including peer-cache writes and WAL checkpoints blocked by other processes.
 - Honor shutdown signals received while closing a command, including backup and recovery, and keep the original command error when one already occurred.
 - Expand albums by neighboring messages so gaps in message IDs do not drop downloads or split a forward into separate posts.
 - Pin release builds to the event commit and reject manual preview labels that disagree with the selected workspace version.
```

**File**: `crates/tdl-cli/src/config.rs` (modified, +3/-1)
```diff
@@ -270,7 +270,9 @@ pub(crate) async fn open_local_stores(
     let storage = tokio::select! {
         biased;
         () = cancel.cancelled() => return Err(CliError::Engine(EngineError::Canceled)),
-        res = StorageHandle::open(StorageOptions::in_data_dir(&app.data_dir)) => res?,
+        res = StorageHandle::open_with_lock_cancellation(
+            StorageOptions::in_data_dir(&app.data_dir), cancel.clone()
+        ) => res?,
     };
     let result: Result<SecretStore, CliError> = async {
         let data_dir_secrets = app.data_dir.clone();
```

**File**: `crates/tdl-storage/src/fs_sec.rs` (modified, +1/-1)
```diff
@@ -770,7 +770,7 @@ mod tests {
         ));
         let bad_db = PathBuf::from(format!("{}/", missing_parent.join("app.sqlite").display()));
         assert!(matches!(
-            crate::migrations::open_writer_connection(&bad_db, 0),
+            crate::migrations::open_writer_connection(&bad_db, 0, None),
             Err(StorageError::UnsafePath(_))
         ));
         assert!(
```

**File**: `crates/tdl-storage/src/handle/mod.rs` (modified, +19/-2)
```diff
@@ -10,6 +10,7 @@ use std::sync::{Arc, RwLock};
 
 use tdl_core::{Namespace, TransferId};
 use tokio::sync::{Semaphore, mpsc, oneshot};
+use tokio_util::sync::CancellationToken;
 
 use crate::error::StorageError;
 use crate::migrations::{open_writer_connection, verify_integrity};
@@ -73,6 +74,22 @@ impl StorageHandle {
     /// Opens (or creates) the SQLite WAL database using `options`, runs quick integrity check and
     /// schema migrations, enforces `0o700`/`0o600` permissions, and starts the single-writer actor.
     pub async fn open(options: StorageOptions) -> Result<Self, StorageError> {
+        Self::open_inner(options, None).await
+    }
+
+    /// Open storage with interruptible SQLite lock waits for the lifetime of
+    /// this handle and its clones. Cancellation only stops retries on contention.
+    pub async fn open_with_lock_cancellation(
+        options: StorageOptions,
+        cancel: CancellationToken,
+    ) -> Result<Self, StorageError> {
+        Self::open_inner(options, Some(cancel)).await
+    }
+
+    async fn open_inner(
+        options: StorageOptions,
+        cancel: Option<CancellationToken>,
+    ) -> Result<Self, StorageError> {
         let writer_queue_capacity = options.writer_queue_capacity.max(16);
         if writer_queue_capacity > Semaphore::MAX_PERMITS {
             return Err(tdl_core::CoreError::InvalidConfig(format!(
@@ -87,8 +104,8 @@ impl StorageHandle {
         let read_pool_size = options.read_pool_size;
 
         let (writer_conn, read_pool) = tokio::task::spawn_blocking(move || {
-            let writer = open_writer_connection(&db_path_open, now_ms)?;
-            let pool = WalReadPool::new(db_path_open, read_pool_size)?;
+            let writer = open_writer_connection(&db_path_open, now_ms, cancel.as_ref())?;
+            let pool = WalReadPool::new(db_path_open, read_pool_size, cancel)?;
             Ok::<_, StorageError>((writer, pool))
         })
         .await
```

**File**: `crates/tdl-storage/src/migrations.rs` (modified, +46/-10)
```diff
@@ -1,7 +1,8 @@
 use std::path::Path;
-use std::time::Duration;
+use std::time::{Duration, Instant};
 
 use rusqlite::{Connection, ErrorCode, OpenFlags, params};
+use tokio_util::sync::CancellationToken;
 
 use crate::error::StorageError;
 use crate::fs_sec::{
@@ -86,6 +87,7 @@ fn busy_backoff(attempt: u32) -> Duration {
 pub(crate) fn open_writer_connection(
     db_path: &Path,
     now_ms: i64,
+    cancel: Option<&CancellationToken>,
 ) -> Result<Connection, StorageError> {
     validate_file_target_path(db_path)?;
     ensure_secure_dir(crate::fs_sec::parent_dir_or_dot(db_path)?)?;
@@ -95,7 +97,7 @@ pub(crate) fn open_writer_connection(
         | OpenFlags::SQLITE_OPEN_CREATE
         | OpenFlags::SQLITE_OPEN_NO_MUTEX;
 
-    open_with_busy_retry(db_path, flags, |conn| {
+    open_with_busy_retry(db_path, flags, cancel, |conn| {
         configure_writer_pragmas(conn)?;
         verify_quick_check(conn)?;
         run_migrations(conn, now_ms)?;
@@ -104,16 +106,46 @@ pub(crate) fn open_writer_connection(
     })
 }
 
+/// Keep the normal five-second busy budget. Dropping the async caller does
+/// not stop a blocking SQLite thread, so check for shutdown between retries.
+fn configure_busy_wait(
+    conn: &mut Connection,
+    cancel: Option<&CancellationToken>,
+) -> Result<(), StorageError> {
+    const BUDGET: Duration = Duration::from_secs(5);
+    let Some(cancel) = cancel.cloned() else {
+        return Ok(conn.busy_timeout(BUDGET)?);
+    };
+    let mut start = Instant::now();
+    conn.busy_handler(Some(move |count: i32| {
+        if count == 0 {
+            start = Instant::now();
+        }
+        let remaining = BUDGET.saturating_sub(start.elapsed());
+        if remaining.is_zero() || cancel.is_cancelled() {
+            return false;
+        }
+        let delay = Duration::from_millis(1 << count.clamp(0, 4));
+        std::thread::sleep(remaining.min(delay));
+        !cancel.is_cancelled()
+    }))?;
+    Ok(())
+}
+
 /// Opens a connection with `flags`, retrying both the open and `init` while SQLite
 /// reports busy/locked (WAL checkpoint or schema contention) with jittered backoff.
 fn open_with_busy_retry(
     db_path: &Path,
     flags: OpenFlags,
+    cancel: Option<&CancellationToken>,
     init: impl Fn(&mut Connection) -> Result<(), StorageError>,
 ) -> Result<Connection, StorageError> {
     const MAX_ATTEMPTS: u32 = 40;
     let mut attempt = 0u32;
     loop {
+        if attempt > 0 && cancel.is_some_and(CancellationToken::is_cancelled) {
+            return Err(StorageError::Io("database lock wait canceled".into()));
+        }
         let mut conn = match Connection::open_with_flags(db_path, flags) {
             Ok(c) => c,
             Err(e) if is_rusqlite_busy(&e) && attempt < MAX_ATTEMPTS => {
@@ -124,6 +156,7 @@ fn open_with_busy_retry(
             Err(e) => return Err(e.into()),
         };
 
+        configure_busy_wait(&mut conn, cancel)?;
         match init(&mut conn) {
             Ok(()) => return Ok(conn),
             Err(e) if is_storage_busy(&e) && attempt < MAX_ATTEMPTS => {
@@ -137,18 +170,22 @@ fn open_with_busy_retry(
 }
 
 /// Opens a read-only WAL SQLite connection (`SQLITE_OPEN_READ_ONLY | SQLITE_OPEN_NO_MUTEX`).
-pub(crate) fn open_reader_connection(db_path: &Path) -> Result<Connection, StorageError> {
+pub(crate) fn open_reader_connection(
+    db_path: &Path,
+    cancel: Option<&CancellationToken>,
+) -> Result<Connection, StorageError> {
     validate_db_paths(db_path)?;
     let flags = OpenFlags::SQLITE_OPEN_READ_ONLY | OpenFlags::SQLITE_OPEN_NO_MUTEX;
 
-    open_with_busy_retry(db_path, flags, |conn| configure_reader_pragmas(conn))
+    open_with_busy_retry(db_path, flags, cancel, |conn| {
+        configure_reader_pragmas(conn)
+    })
 }
 
-/// Applies required WAL, foreign-key, synchronous, and busy-timeout PRAGMAs to a writer connection.
+/// Applies required WAL, foreign-key and synchronous PRAGMAs to a writer connection.
 fn configure_writer_pragmas(conn: &Connection) -> Result<(), StorageError> {
     conn.execute_batch(
-        "PRAGMA busy_timeout = 5000;
-         PRAGMA journal_mode = WAL;
+        "PRAGMA journal_mode = WAL;
          PRAGMA synchronous = NORMAL;
          PRAGMA foreign_keys = ON;
          PRAGMA wal_autocheckpoint = 1000;
@@ -163,11 +200,10 @@ fn configure_writer_pragmas(conn: &Connection) -> Result<(), StorageError> {
     Ok(())
 }
 
-/// Applies required WAL, foreign-key, busy-timeout, and `query_only = ON` PRAGMAs to a reader connection.
+/// Applies required WAL, foreign-key and `query_only = ON` PRAGMAs to a reader connection.
 fn configure_reader_pragmas(conn: &Connection) -> Result<(), StorageError> {
     conn.execute_batch(
-        "PRAGMA busy_timeout = 5000;
-         PRAGMA synchronous = NORMAL;
+        "PRAGMA synchronous = NORMAL;
          PRAGMA foreign_keys = ON;
          PRAGMA query_only = ON;",
     )?;
```

**File**: `crates/tdl-storage/src/pool.rs` (modified, +30/-7)
```diff
@@ -3,6 +3,7 @@ use std::sync::{Arc, Mutex};
 
 use rusqlite::Connection;
 use tokio::sync::{Notify, Semaphore};
+use tokio_util::sync::CancellationToken;
 
 use crate::error::StorageError;
 use crate::migrations::open_reader_connection;
@@ -36,6 +37,7 @@ impl Drop for ActiveReaderGuard<'_> {
 #[derive(Debug)]
 pub(crate) struct WalReadPool {
     db_path: PathBuf,
+    lock_cancel: Option<CancellationToken>,
     max_conns: usize,
     /// Bounds concurrent async `query()` tasks before `spawn_blocking`. Never acquired by
     /// `query_blocking()` so synchronous blocking-thread callers cannot AB-BA deadlock with
@@ -46,13 +48,18 @@ pub(crate) struct WalReadPool {
 }
 
 impl WalReadPool {
-    pub(crate) fn new(db_path: PathBuf, size: usize) -> Result<Self, StorageError> {
+    pub(crate) fn new(
+        db_path: PathBuf,
+        size: usize,
+        lock_cancel: Option<CancellationToken>,
+    ) -> Result<Self, StorageError> {
         let max_conns = size.clamp(1, 16);
         let mut conns = Vec::with_capacity(max_conns);
         // Eagerly open one reader connection to validate WAL reader PRAGMAs upfront.
-        conns.push(open_reader_connection(&db_path)?);
+        conns.push(open_reader_connection(&db_path, lock_cancel.as_ref())?);
         Ok(Self {
             db_path,
+            lock_cancel,
             max_conns,
             query_semaphore: Arc::new(Semaphore::new(max_conns)),
             state: Arc::new(Mutex::new(PoolState {
@@ -66,6 +73,7 @@ impl WalReadPool {
 
     fn run_reader_sync<F, T>(
         db_path: &Path,
+        lock_cancel: Option<&CancellationToken>,
         state: &Mutex<PoolState>,
         drained: &Notify,
         max_conns: usize,
@@ -85,7 +93,7 @@ impl WalReadPool {
         let _active = ActiveReaderGuard { state, drained };
         let conn = match conn_opt {
             Some(c) => c,
-            None => open_reader_connection(db_path)?,
+            None => open_reader_connection(db_path, lock_cancel)?,
         };
 
         let res = f(&conn);
@@ -124,13 +132,21 @@ impl WalReadPool {
             .await
             .map_err(|_| StorageError::ActorClosed)?;
         let db_path = self.db_path.clone();
+        let lock_cancel = self.lock_cancel.clone();
         let state = Arc::clone(&self.state);
         let drained = Arc::clone(&self.drained);
         let max_conns = self.max_conns;
 
         tokio::task::spawn_blocking(move || {
             let _permit = permit;
-            Self::run_reader_sync(&db_path, &state, &drained, max_conns, f)
+            Self::run_reader_sync(
+                &db_path,
+                lock_cancel.as_ref(),
+                &state,
+                &drained,
+                max_conns,
+                f,
+            )
         })
         .await
         .map_err(|e| StorageError::Sqlite(format!("read task panicked: {e}")))?
@@ -142,7 +158,14 @@ impl WalReadPool {
     where
         F: FnOnce(&Connection) -> Result<T, StorageError>,
     {
-        Self::run_reader_sync(&self.db_path, &self.state, &self.drained, self.max_conns, f)
+        Self::run_reader_sync(
+            &self.db_path,
+            self.lock_cancel.as_ref(),
+            &self.state,
+            &self.drained,
+            self.max_conns,
+            f,
+        )
     }
 
     /// Drains all in-flight queries and synchronously closes every pooled reader connection so no
@@ -181,8 +204,8 @@ mod tests {
     async fn reader_pool_rolls_back_dangling_transaction_before_reuse() {
         let tmp = tempfile::tempdir().expect("tempdir");
         let db_path = tmp.path().join("tdln.sqlite");
-        let writer = open_writer_connection(&db_path, 100).expect("open writer");
-        let pool = WalReadPool::new(db_path, 1).expect("open pool");
+        let writer = open_writer_connection(&db_path, 100, None).expect("open writer");
+        let pool = WalReadPool::new(db_path, 1, None).expect("open pool");
 
         pool.query(|conn| {
             conn.execute_batch("BEGIN DEFERRED; SELECT COUNT(*) FROM namespaces;")?;
```

**File**: `crates/tdl-storage/src/writer/actor.rs` (modified, +7/-4)
```diff
@@ -489,11 +489,13 @@ mod tests {
     fn checkpoint_truncate_skips_success_metrics_when_busy() {
         let tmp = tempfile::tempdir().expect("tempdir");
         let db_path = tmp.path().join("tdln.sqlite");
-        let writer = crate::migrations::open_writer_connection(&db_path, 100).expect("open writer");
+        let writer =
+            crate::migrations::open_writer_connection(&db_path, 100, None).expect("open writer");
         writer
             .execute_batch("CREATE TABLE sample(value INTEGER); INSERT INTO sample VALUES (1);")
             .expect("seed");
-        let reader = crate::migrations::open_reader_connection(&db_path).expect("open reader");
+        let reader =
+            crate::migrations::open_reader_connection(&db_path, None).expect("open reader");
         reader
             .execute_batch("BEGIN; SELECT * FROM sample;")
             .expect("pin read snapshot");
@@ -521,14 +523,15 @@ mod tests {
     async fn writer_actor_stages_overlay_progress_over_corrupt_sqlite_bitmap() {
         let tmp = tempfile::tempdir().expect("tempdir");
         let db_path = tmp.path().join("tdln.sqlite");
-        let conn = crate::migrations::open_writer_connection(&db_path, 100).expect("open");
+        let conn = crate::migrations::open_writer_connection(&db_path, 100, None).expect("open");
         let task = TransferTask::new(Namespace::default(), TransferKind::Download, 8192, 100);
         let overlay: OverlayMap = Arc::new(RwLock::new(HashMap::new()));
         let flush_seq = Arc::new(AtomicU64::new(0));
         let metrics = Arc::new(AtomicMetrics::default());
         upsert_task_tx(&mut { conn }, &task, None, &overlay, &flush_seq).expect("seed task");
 
-        let writer_conn = crate::migrations::open_writer_connection(&db_path, 101).expect("reopen");
+        let writer_conn =
+            crate::migrations::open_writer_connection(&db_path, 101, None).expect("reopen");
         writer_conn
             .execute(
                 "UPDATE chunk_bitmaps SET compact_ranges = X'FF' WHERE task_id = ?1;",
```

**File**: `crates/tdl-storage/tests/integration/writer_regression_tests.rs` (modified, +60/-0)
```diff
@@ -5,6 +5,66 @@ use tdl_core::{Namespace, TransferKind, TransferTask};
 use tdl_storage::{SecretBackendMode, SecretStore, StorageHandle, StorageOptions};
 use tempfile::tempdir;
 
+#[tokio::test]
+async fn canceling_sqlite_lock_waits_preserves_committed_state_and_uncontended_writes() {
+    let tmp = tempdir().expect("tempdir");
+    let cancel = tokio_util::sync::CancellationToken::new();
+    let storage = StorageHandle::open_with_lock_cancellation(
+        StorageOptions::in_data_dir(tmp.path()),
+        cancel.clone(),
+    )
+    .await
+    .expect("open");
+    storage
+        .save_app_metadata("test", "1", 1)
+        .await
+        .expect("first write");
+    let writer = rusqlite::Connection::open(storage.db_path()).expect("other writer");
+    writer.execute_batch("BEGIN IMMEDIATE").expect("lock");
+    let mut write = Box::pin(storage.save_app_metadata("test", "2", 2));
+    assert!(
+        tokio::time::timeout(Duration::from_millis(60), &mut write)
+            .await
+            .is_err()
+    );
+    cancel.cancel();
+    let err = tokio::time::timeout(Duration::from_secs(2), write)
+        .await
+        .expect("lock wait did not stop")
+        .expect_err("busy");
+    assert!(
+        matches!(err, tdl_storage::StorageError::Sqlite(_)),
+        "{err:?}"
+    );
+    writer.execute_batch("ROLLBACK").expect("unlock");
+    drop(writer);
+    assert_eq!(
+        storage
+            .get_app_metadata("test")
+            .await
+            .expect("read")
+            .as_deref(),
+        Some("1")
+    );
+    storage
+        .save_app_metadata("test", "3", 3)
+        .await
+        .expect("uncontended write");
+    storage.shutdown().await.expect("shutdown");
+    let reopened = StorageHandle::open(StorageOptions::in_data_dir(tmp.path()))
+        .await
+        .expect("reopen");
+    assert_eq!(
+        reopened
+            .get_app_metadata("test")
+            .await
+            .expect("last write")
+            .as_deref(),
+        Some("3")
+    );
+    reopened.shutdown().await.expect("shutdown");
+}
+
 #[tokio::test]
 async fn oversized_writer_queue_is_rejected_before_opening_sqlite() {
     let tmp = tempdir().expect("tempdir");
```

---

### Incident Patch 2: `b21dc33c` (2026-12-13)
**Commit Message**: fix(upload): share delivery receipts and locks for General posts

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -16,6 +16,7 @@ The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
 
 ### Fixed
 
+- Share upload locks and receipts between General and the default destination, including receipts saved with an explicit topic ID of 1.
 - Clamp arbitrarily large byte-range endpoints and suffixes to the file and retain valid ranges alongside out-of-bounds positions.
 - Filter the focused media pane by filename or message ID without changing the selected chat, and download the visible row.
 - Send uploads and cloned posts to the forum topic root without duplicating the reply ID. Route General posts as ordinary group messages.
```

**File**: `crates/tdl-engine/src/services/up/mod.rs` (modified, +53/-16)
```diff
@@ -88,6 +88,21 @@ struct UploadIdemRecord {
 }
 
 impl UploadIdemRecord {
+    fn matching(
+        receipts: [Option<String>; 2],
+        batch: &[PreparedUploadItem],
+    ) -> Result<Option<Self>, EngineError> {
+        // A new attempt (including --restart) supersedes the old General
+        // receipt for these bytes, even while the new send is pending.
+        for raw in receipts.into_iter().flatten() {
+            let record = Self::decode(&raw, batch)?;
+            if record.matches_content(batch) {
+                return Ok(Some(record));
+            }
+        }
+        Ok(None)
+    }
+
     fn decode(raw: &str, batch: &[PreparedUploadItem]) -> Result<Self, EngineError> {
         let invalid = || {
             EngineError::Storage(
@@ -212,23 +227,26 @@ pub(crate) async fn submit_upload(
         if cancel.is_cancelled() {
             return Err(EngineError::Canceled);
         }
-        let idem_key =
-            compute_upload_idem_key(&opts.namespace, &target_peer, topic_id, raw_caption, &batch);
+        // General is an ordinary group post. Use the same batch lock,
+        // transfer IDs and receipt regardless of how it was selected.
+        let key_for = |topic| {
+            compute_upload_idem_key(&opts.namespace, &target_peer, topic, raw_caption, &batch)
+        };
+        let effective_topic = topic_id.filter(|&id| id > 1);
+        let idem_key = key_for(effective_topic);
         let _idem_lock = if preview.is_none() {
             acquire_upload_idem_lock(engine, &idem_key, &cancel).await?
         } else {
             None
         };
-        let prior = if opts.restart {
-            None
-        } else {
-            engine
-                .storage()
-                .get_app_metadata(&idem_key)
-                .await?
-                .map(|raw| UploadIdemRecord::decode(&raw, &batch))
-                .transpose()?
-        };
+        let mut receipts = [None, None];
+        if !opts.restart {
+            receipts[0] = engine.storage().get_app_metadata(&idem_key).await?;
+            if effective_topic.is_none() {
+                // Older versions stored explicit --topic 1 under its own key.
+                receipts[1] = engine.storage().get_app_metadata(&key_for(Some(1))).await?;
+            }
+        }
         // Hash sources once per batch so idempotent skips, post-send removals, and wire
         // payloads all bind the inspected bytes, not just metadata. Real runs also record
         // per-part digests in the same pass; fresh previews stay hash-free.
@@ -239,7 +257,8 @@ pub(crate) async fn submit_upload(
             && batch
                 .iter()
                 .any(|item| pending.contains_key(&item.file.canon_path));
-        let mut batch = if preview.is_none() || prior.is_some() || has_pending {
+        let mut batch = if preview.is_none() || receipts.iter().any(Option::is_some) || has_pending
+        {
             let cancel = cancel.clone();
             tokio::task::spawn_blocking(move || {
                 let mut batch = batch;
@@ -277,9 +296,7 @@ pub(crate) async fn submit_upload(
                 "a previous upload was delivered but source cleanup is pending. Resolve the cleanup error or use --restart to resend".into()
             ));
         }
-        if let Some(rec) = prior
-            && rec.matches_content(&batch)
-        {
+        if let Some(rec) = UploadIdemRecord::matching(receipts, &batch)? {
             if !rec.completed || super::verify_delivery(&rec.sent_message_ids, batch.len()).is_err()
             {
                 return Err(EngineError::InvalidResponse(
@@ -739,6 +756,26 @@ async fn resolve_upload_task_id(
 mod tests {
     use super::*;
 
+    #[test]
+    fn general_receipt_fallback_respects_the_latest_attempt() {
+        let complete = r#"{"completed":true,"sent_message_ids":[17]}"#;
+        let pending = r#"{"completed":false,"sent_message_ids":[]}"#;
+        for (current, old, completed) in [
+            (None, complete, true),
+            (None, pending, false),
+            (Some(pending), complete, false),
+            (Some(complete), pending, true),
+            (Some(complete), "{", true),
+        ] {
+            let record =
+                UploadIdemRecord::matching([current.map(String::from), Some(old.into())], &[])
+                    .expect("valid receipt")
+                    .expect("matching receipt");
+            assert_eq!(record.completed, completed);
+        }
+        assert!(UploadIdemRecord::matching([None, Some("{".into())], &[]).is_err());
+    }
+
     /// Receipts written before content fingerprints existed keep suppressing duplicate sends
     /// but must never authorize `--rm` on bytes that were never hashed.
     #[test]
```

**File**: `crates/tdl-engine/tests/integration/services_up.rs` (modified, +16/-7)
```diff
@@ -380,7 +380,7 @@ async fn up_concurrent_identical_submissions_send_once() {
             username: Some("upchan2".into()),
             broadcast: false,
             megagroup: true,
-            forum: false,
+            forum: true,
             noforwards: false,
             photo_id: None,
         })
@@ -389,20 +389,29 @@ async fn up_concurrent_identical_submissions_send_once() {
     let (tmp, engine, backend) = setup_engine(&cluster, AppConfig::default()).await;
     let path = tmp.path().join("concurrent.bin");
     std::fs::write(&path, b"payload").expect("write");
-    let opts = || UploadOptions {
+    let opts = |topic_id| UploadOptions {
         paths: vec![path.clone()],
         chat: Some("upchan2".into()),
+        topic_id,
         ..Default::default()
     };
 
-    let (first, second) = tokio::join!(
-        engine.submit_upload(opts(), engine.cancel_token()),
-        engine.submit_upload(opts(), engine.cancel_token())
+    let (first, second, general) = tokio::join!(
+        engine.submit_upload(opts(None), engine.cancel_token()),
+        engine.submit_upload(opts(None), engine.cancel_token()),
+        engine.submit_upload(opts(Some(1)), engine.cancel_token())
     );
     let first = first.expect("first upload");
     let second = second.expect("second upload");
-    assert_eq!(first.uploaded.len() + second.uploaded.len(), 1);
-    assert_eq!(first.skipped_idempotent + second.skipped_idempotent, 1);
+    let general = general.expect("explicit General upload");
+    assert_eq!(
+        first.uploaded.len() + second.uploaded.len() + general.uploaded.len(),
+        1
+    );
+    assert_eq!(
+        first.skipped_idempotent + second.skipped_idempotent + general.skipped_idempotent,
+        2
+    );
     assert_eq!(cluster.sent_records().await.len(), 1);
     let state = engine
         .storage()
```

**File**: `docs/filtering-and-templates.md` (modified, +1/-1)
```diff
@@ -45,7 +45,7 @@ tdln up -p ./mixed_dir -c me --include jpg,jpeg,png --photo --group
 
 ## Forum topics and HTML captions
 
-For uploads and forwards, `--topic 1` selects General and sends an ordinary group post. Larger IDs select the corresponding forum topic. See the [Telegram forum rules](https://core.telegram.org/api/forum).
+For uploads and forwards, `--topic 1` selects General and sends an ordinary group post. Uploads to General share a delivery receipt with uploads that omit `--topic`. Larger IDs select the corresponding forum topic. See the [Telegram forum rules](https://core.telegram.org/api/forum).
 
 `tdln up` and `tdln fwd` accept literal peer identifiers (`me`/`self`, `@username`, numeric ID, or link), optional forum `--topic <ID>`, and Telegram HTML strings:
 
```

**File**: `docs/zh/filtering-and-templates.md` (modified, +1/-1)
```diff
@@ -47,7 +47,7 @@ tdln up -p ./mixed_dir -c me --include jpg,jpeg,png --photo --group
 
 ## 论坛话题与 HTML 说明文字
 
-上传和转发时，`--topic 1` 表示 General 话题，按普通群消息发送。大于 1 的 ID 指向对应论坛话题。详见 [Telegram 论坛规则](https://core.telegram.org/api/forum)。
+上传和转发时，`--topic 1` 表示 General 话题，按普通群消息发送。上传到 General 与省略 `--topic` 时共用同一份发送回执。大于 1 的 ID 指向对应论坛话题。详见 [Telegram 论坛规则](https://core.telegram.org/api/forum)。
 
 `tdln up` 和 `tdln fwd` 接受原样的 peer 标识（`me`/`self`、`@username`、数字 ID 或链接）、可选的论坛 `--topic <ID>`，以及 Telegram HTML 字符串：
 
```

**File**: `tests/e2e/tier2/test_f20_t2_upload.py` (modified, +26/-0)
```diff
@@ -68,6 +68,30 @@ def test_same_numbered_recipients_require_a_typed_target(
         assert plan["dry_run_items"][0]["to_peer_kind"] == "channel"
 
 
+@pytest.mark.parametrize("explicit_first", [True, False])
+def test_general_topic_upload_shares_receipt_with_default(
+    runner: TdlRunner, sandbox: Sandbox, explicit_first: bool
+) -> None:
+    source, _ = write_media_file(sandbox.workdir / "general.bin", 4096, seed=25)
+    args = ["up", "-p", str(source), "-c", "testchannel", "--json"]
+    explicit = [*args, "--topic", "1"]
+    first, retry = (explicit, args) if explicit_first else (args, explicit)
+    with MultiDcMockCluster() as cluster:
+        cluster.state.channels[2001].forum = True
+        env = bootstrap_authenticated_cluster(runner, cluster)
+        runner.run(first, env=env, check=True)
+        for extra in (["--dry-run"], []):
+            result = runner.run([*retry, *extra], env=env, check=True).json()
+            assert result["skipped_idempotent"] == 1
+            assert len(cluster.state.sent_media) == 1
+        runner.run([*args, "--topic", "12"], env=env, check=True)
+        assert len(cluster.state.sent_media) == 2
+        runner.run([*retry, "--restart"], env=env, check=True)
+        assert len(cluster.state.sent_media) == 3
+        runner.run([*first, "--rm"], env=env, check=True)
+        assert not source.exists() and len(cluster.state.sent_media) == 3
+
+
 @pytest.mark.parametrize(
     "receipt", ["truncated", "missing_fields", "missing_digests", "legacy"]
 )
@@ -149,6 +173,8 @@ def test_upload_receipt_write_failure_does_not_repeat_delivery(
             assert not source.exists()
         else:
             assert retry.returncode != 0 and "--restart" in retry.stderr
+            general = runner.run([*args, "--topic", "1"], env=env)
+            assert general.returncode != 0 and "--restart" in general.stderr
             assert source.exists()
         assert len(cluster.state.sent_media) == 1
 
```

---

### Incident Patch 3: `0c42e437` (2026-12-13)
**Commit Message**: docs(tui): show media paging and search controls in help and guides

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -6,6 +6,10 @@ The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
 
 ## [Unreleased]
 
+### Added
+
+- Browse older files in Chats by scrolling to the bottom of the media pane. Use `PageUp` and `PageDown` to move one screen at a time. Press `/`, type a filename or message ID and press `Enter` to search older pages. The pane shows loading progress, retries and the end of history.
+
 ## [0.2.0] - 2026-12-13
 
 ### Highlights
```

**File**: `crates/tdl-tui/src/ui/help.rs` (modified, +7/-2)
```diff
@@ -41,7 +41,12 @@ const HELP_RIGHT: [HelpSection; 3] = [
     ),
     (
         "Chats",
-        &[("h l ← →", "chats / media pane"), ("d", "download file")],
+        &[
+            ("h l ← →", "chats / media pane"),
+            ("PgUp PgDn", "move one screen"),
+            ("/ Enter", "search older media"),
+            ("d", "download file"),
+        ],
     ),
     (
         "Accounts",
@@ -63,7 +68,7 @@ fn help_lines(app: &TuiApp, sections: &[HelpSection]) -> Vec<Line<'static>> {
         lines.push(Line::styled(*title, app.theme.title));
         for (key, label) in *keys {
             lines.push(Line::from(vec![
-                Span::styled(format!("  {key:<9}"), app.theme.key),
+                Span::styled(format!("  {key:<8} "), app.theme.key),
                 Span::styled(*label, app.theme.base),
             ]));
         }
```

**File**: `crates/tdl-tui/src/ui/mod.rs` (modified, +14/-3)
```diff
@@ -300,8 +300,19 @@ fn view_actions(app: &TuiApp) -> Vec<(&'static str, &'static str)> {
         ],
         TuiView::History => vec![("Enter", "details")],
         TuiView::Chats => match app.chats_focus {
-            ChatsPaneFocus::ChatsList => vec![("Enter", "open"), ("l", "media"), ("R", "reload")],
-            ChatsPaneFocus::MediaList => vec![("d", "download"), ("h", "chats"), ("R", "reload")],
+            ChatsPaneFocus::ChatsList => vec![
+                ("Enter", "open"),
+                ("l", "media"),
+                ("PgUp/PgDn", "page"),
+                ("R", "reload"),
+            ],
+            ChatsPaneFocus::MediaList => vec![
+                ("d", "download"),
+                ("/", "search"),
+                ("PgUp/PgDn", "page"),
+                ("h", "chats"),
+                ("R", "reload"),
+            ],
         },
         TuiView::Network => vec![("R", "refresh")],
         TuiView::Accounts => vec![
@@ -315,7 +326,7 @@ fn view_actions(app: &TuiApp) -> Vec<(&'static str, &'static str)> {
     if app.active_view != TuiView::Accounts && !app.active_account_authenticated() {
         actions.insert(0, ("c", "sign in"));
     }
-    if app.active_view != TuiView::Network {
+    if app.active_view != TuiView::Network && !app.media_focused() {
         actions.push(("/", "filter"));
     }
     actions.push(("Tab", "next view"));
```

**File**: `crates/tdl-tui/tests/integration/snapshot_tests.rs` (modified, +6/-6)
```diff
@@ -1664,32 +1664,32 @@ const GOLDEN: &[&str] = &[
     "mono/Transfers=7342fe36945f11c1",
     "mono/Queue=2830a74bf11883e1",
     "mono/History=bd6612111e4efad1",
-    "mono/Chats=dd525b41ee6d29e0",
+    "mono/Chats=60a31c3b847207e6",
     "mono/Network=630fa54b1fb13e38",
     "mono/Accounts=342ea2a61a02bda3",
-    "mono/overlays=3a58769c4a3e5079",
+    "mono/overlays=58c3ae5610d9e8ee",
     "mono/update=7a64d3e0d8e4c998",
     "mono/splash=10e4513f4fde28f3",
     "mono/plasma=1e9704fc69805698",
     "mono/transition-toast-fireworks=db5bcb946e40b7b7",
     "color/Transfers=c180f7faf968e971",
     "color/Queue=c5b78af9459f5569",
     "color/History=feef4251dabfcfe1",
-    "color/Chats=2d315074622caf3a",
+    "color/Chats=ca1158830350c0aa",
     "color/Network=446866ad5b0c7fa2",
     "color/Accounts=75bc33bc9239134d",
-    "color/overlays=f1ff85dbbf94d961",
+    "color/overlays=ffedc7efdb716816",
     "color/update=4ceb8d58b8dc5a4a",
     "color/splash=4f3518d331347201",
     "color/plasma=f4a7832ea7050970",
     "color/transition-toast-fireworks=cb73b45721646a14",
     "truecolor/Transfers=715263bd882e6225",
     "truecolor/Queue=ac09b0c0fc3f98c8",
     "truecolor/History=d522148fc08180de",
-    "truecolor/Chats=e5173ad9ce33dd41",
+    "truecolor/Chats=f65927182e23703c",
     "truecolor/Network=7e993112978140b3",
     "truecolor/Accounts=01911315627ff76a",
-    "truecolor/overlays=9a6b087da02ca6a7",
+    "truecolor/overlays=0e58a31cd88a1833",
     "truecolor/update=f5d4ed03accdf013",
     "truecolor/splash=f0113e3f40674345",
     "truecolor/plasma=1e8ae5775817d37c",
```

**File**: `docs/tui.md` (modified, +6/-1)
```diff
@@ -66,6 +66,10 @@ Press `1`–`6` or `Tab` / `Shift+Tab` (or click the header tabs) to switch view
 1. Select a dialog with `j`/`k` and press `Enter` to load its media list.
 2. Press `l` (or `Right`) to focus the media pane, select a message, and press `d` or `Enter` to start the download. Files land in `downloads/` under the working directory, the same default as `tdln dl`; pick another folder with `--dir` or `TDLN_DOWNLOAD_DIR`.
 
+**Browse older files.** In either pane, `PageUp` and `PageDown` move one screen at a time. In the media pane, scroll down with the wheel, `j` or `↓` to load older messages automatically. Each request reads up to 50 messages. The status line shows how many messages were checked, including those without files. The list stays usable while loading. If a request fails, press `↓` at the bottom to retry. `R` reloads from the newest messages.
+
+**Search across pages.** Press `/` in the media pane and type a filename fragment or message ID such as `#1234`. Typing filters loaded files. Press `Enter` to continue through older history until there are enough matches for a screen or the history ends. Scroll down for more matches. `Esc` clears the search and stops requesting pages. A page already in flight can still arrive.
+
 ### Managing accounts (`6`)
 
 `c`, `Q` and `i` work from every view: they open the Accounts view with the sign-in flow ready.
@@ -104,7 +108,8 @@ Terminals shorter than 14 rows skip the banner row; `u` still opens the dialog.
 |---|---|
 | `1`–`6`, `Tab` / `Shift+Tab` | Jump or cycle between views. |
 | `j` / `Down`, `k` / `Up` | Move selection (mouse wheel also scrolls). |
-| `g` / `Home`, `G` / `End` | Jump to top / bottom row. |
+| `g` / `Home`, `G` / `End` | Jump to the first or last loaded row. |
+| `PageUp` / `PageDown` | Move one screen in the focused Chats pane. |
 | `/` | Filter the active list as you type. In Chats, the dialog list and media list have separate filters. Search media by filename or message ID. `Enter` keeps the active filter, `Esc` clears it, and switching views clears both. |
 | `p` / `x` | Pause or cancel the selected task in Transfers or Queue. Canceling a download removes its `.part` file. Control a task running in another process from that process. |
 | `r` | Resume a download from Queue. For uploads and forwards, rerun the original `tdln up` or `tdln fwd` command. |
```

**File**: `docs/zh/tui.md` (modified, +6/-1)
```diff
@@ -68,6 +68,10 @@ tdln -n work tui --view chats --color mono
 1. 用 `j`/`k` 选择会话，按 `Enter` 加载其媒体列表。
 2. 按 `l`（或 `Right`）把焦点移到媒体窗格，选中一条消息，按 `d` 或 `Enter` 开始下载。文件保存在工作目录下的 `downloads/` 中，与 `tdln dl` 的默认位置相同；可用 `--dir` 或 `TDLN_DOWNLOAD_DIR` 改到别的目录。
 
+**浏览更早的文件**　左右窗格都可以用 `PageUp` 和 `PageDown` 上下翻一屏。聚焦媒体栏后，用滚轮、`j` 或 `↓` 滚到底会自动加载更早的消息。每次最多读取 50 条消息，遇到纯文字页会继续查找。底部显示已检查的消息数，加载时仍可浏览和下载已有文件。若加载失败，在列表底部按 `↓` 重试。按 `R` 从最新消息重新加载。
+
+**跨页搜索**　在媒体栏按 `/`，输入文件名片段或消息编号（如 `#1234`）。输入时先筛选已加载的文件，按 `Enter` 后继续搜索更早的消息，直到匹配结果够显示一屏或已查到历史末尾。向下滚动可继续查找。按 `Esc` 清除搜索并停止请求新页面，已发出的请求仍可能返回。
+
 ### 管理账号（`6`）
 
 在某个命名空间上按 `Enter`，后台传输引擎会重新绑定到该账号，并干净地刷新所有视图，不会残留上一个命名空间的会话。
@@ -106,7 +110,8 @@ TUI 启动时会在后台查找更新的稳定版，与 CLI 的[新版本提示]
 |---|---|
 | `1`–`6`、`Tab` / `Shift+Tab` | 直接跳转或循环切换视图。 |
 | `j` / `Down`、`k` / `Up` | 移动选中行（也可用鼠标滚轮滚动）。 |
-| `g` / `Home`、`G` / `End` | 跳到第一行 / 最后一行。 |
+| `g` / `Home`、`G` / `End` | 跳到已加载的第一行 / 最后一行。 |
+| `PageUp` / `PageDown` | 在 Chats 当前聚焦的窗格中向上或向下翻一屏。 |
 | `/` | 随输入筛选当前列表。Chats 的会话列表和媒体列表分别保留筛选条件。媒体可按文件名或消息 ID 搜索。`Enter` 保留当前条件，`Esc` 清除当前条件，切换视图会清除两栏的条件。 |
 | `p` / `x` | 暂停或取消 Transfers 或 Queue 中选中的任务。取消下载会删除对应的 `.part` 文件。在其他进程中运行的任务需在该进程中操作。 |
 | `r` | 在 Queue 中恢复下载。上传和转发请重新运行原来的 `tdln up` 或 `tdln fwd` 命令。 |
```

#### Recent Merged Pull Requests:
- **PR #4** (closed): Harden tdl-next and simplify repository internals (@beautifulrem)
- **PR #3** (closed): Harden release installation and transfer finalization (@devin-ai-integration[bot])
- **PR #2** (2026-12-05): docs: add an agent skill for coding assistants (@zxbdzh)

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

## X. storage): interrupt SQLite lock waits on command cancellation

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in beautifulrem/tdl-next. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6d3faac8`: storage): interrupt SQLite lock waits on command cancellation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Interrupt SQLite lock retries during CLI shutdown, including peer-cache writes and WAL checkpoints blocked by other processes.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6d3faac8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
