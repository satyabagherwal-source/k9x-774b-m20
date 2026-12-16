# Domain G — Architecture Intelligence: Architecture Intelligence: beautifulrem-tdl-next-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T20:32:30.486Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T20:32:30.486Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), E (Creative Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence), B (Product Intelligence)
- **Confidence Rating**: 89%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from beautifulrem-tdl-next-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/beautifulrem-tdl-next-learnings.md`  
> **Source**: github ([https://github.com/beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next))  
> **Source Version**: `fdd37d1f`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T20:31:38.606Z  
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
> **Harvest Timestamp**: 2026-12-16T20:31:38.598Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `beautifulrem/tdl-next`
- **Description**: A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 3016 stars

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
            EngineEvent::TransferProgress(snap) => {
                let (snap, _) = self.record_progress(snap, true)?;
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

    /// Reject stale updates. For accepted ones return the normalized snapshot
    /// and whether it changed, so JSONL can skip duplicates without cloning it.
    pub(super) fn record_progress(
        &mut self,
        mut snap: TaskProgressSnapshot,
        progress_only: bool,
    ) -> Option<(&TaskProgressSnapshot, bool)> {
        use std::collections::btree_map::Entry;
        snap.normalize_for_state();
        match self.tasks.entry(snap.task_id) {
            Entry::Vacant(entry) => Some((entry.insert(snap), true)),
            Entry::Occupied(mut entry) => {
                let old = entry.get();
                if is_stale_transfer_update(
                    old.updated_at_ms,
                    old.state,
                    snap.updated_at_ms,
                    snap.state,
                    progress_only,
                ) {
                    return None;
                }
                let changed = old != &snap;
                if changed {
                    entry.insert(snap);
                }
                Some((entry.into_mut(), changed))
            }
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
            snap.normalize_for_state();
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

        let (words, _) = data.as_chunks::<8>();
        for &[start, end] in words.as_chunks::<2>().0 {
            let start = u64::from_le_bytes(start);
            let end = u64::from_le_bytes(end);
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
    fn compact_bitmap_requires_complete_ordered_non_adjacent_pairs() {
        for words in [
            &[0u64][..],
            &[1, 1],
            &[2, 1],
            &[0, 11],
            &[1, 3, 2, 5],
            &[1, 3, 3, 4],
            &[5, 6, 1, 2],
        ] {
     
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

        total_ns = scale_decimal_ns(num_str, unit_ns)
            .and_then(|segment| total_ns.checked_add(segment))
            .ok_or_else(|| CoreError::InvalidConfig(format!("duration overflow in '{raw}'")))?;
    }

    let secs = u64::try_from(total_ns / 1_000_000_000)
        .map_err(|_| CoreError::InvalidConfig(format!("duration too large: '{raw}'")))?;
    let nanos = (total_ns % 1_000_000_000) as u32;
    Ok(Duration::new(secs, nanos))
}

fn scale_decimal_ns(num_str: &str, unit_ns: u128) -> Option<u128> {
    let (int_part, frac_part) = num_str.split_once('.').unwrap_or((num_str, ""));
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
}

```

### Core Architecture Module: `crates/tdl-core/src/config/http.rs`
```
use std::io::Read as _;
use std::path::Path;

use super::{AppConfig, CoreError, ProxyConfig};

/// Maximum custom CA PEM bundle size accepted by config, update, and doctor probes.
pub(super) const MAX_CUSTOM_CA_PEM_BYTES: usize = 1024 * 1024;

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

pub(super) fn load_ca(path: &Path, source: &str) -> Result<Vec<u8>, CoreError> {
    read_bounded_ca_pem(path).map_err(|e| {
        CoreError::InvalidConfig(format!("failed to read {source} '{}': {e}", path.display()))
    })
}

impl AppConfig {
    /// Replaces the proxy only after CA loading and validation succeed.
    pub fn set_proxy(&mut self, proxy: ProxyConfig) -> Result<(), CoreError> {
        let mut next = Self {
            proxy,
            ..self.clone()
        };
        next.sync_proxy_ca()?;
        next.validate()?;
        *self = next;
        Ok(())
    }

    /// Propagates `custom_ca_pem_path` onto `ProxyConfig::HttpConnect` without altering `tls_verify`.
    pub fn sync_proxy_ca(&mut self) -> Result<(), CoreError> {
        if let ProxyConfig::HttpConnect { custom_ca_pem, .. } = &mut self.proxy {
            *custom_ca_pem = self
                .custom_ca_pem_path
                .as_deref()
                .map(|path| load_ca(path, "custom CA PEM"))
                .transpose()?;
        }
        Ok(())
    }
}

```

### Core Architecture Module: `crates/tdl-core/src/config/mod.rs`
```
use std::fmt;
use std::net::SocketAddr;
use std::path::PathBuf;
use std::str::FromStr;
use std::time::Duration;

use serde::{Deserialize, Deserializer, Serialize};
use tdl_protocol::{ProxyConfig, validate_download_chunk};
use zeroize::Zeroize as _;

use crate::error::CoreError;

mod duration;
mod http;
#[cfg(test)]
mod tests;

pub use duration::parse_go_duration;
pub use http::{read_bounded_ca_pem, redact_url_credentials};

/// Default download filename template.
pub const DEFAULT_DL_TEMPLATE: &str = "{{ .DialogID }}_{{ .MessageID }}_{{ filenamify .FileName }}";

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
    pub fn custom(api_id: i32, api_hash: impl Into<String>) -> Result<Self, CoreError> {
        let profile = Self::Custom {
            api_id,
            api_hash: api_hash.into(),
        };
        profile.validate()?;
        Ok(profile)
    }

    /// Reconstructs an [`AppProfile`] from persisted `(api_id, api_hash)` credentials.
    pub fn from_stored_credentials(api_id: i32, api_hash: &str) -> Option<Self> {
        if api_id <= 0 || api_hash.trim().is_empty() {
            return None;
        }
        if api_id == BUILTIN_APP_ID && api_hash == BUILTIN_APP_HASH {
            Some(Self::builtin())
        } else if api_id == DESKTOP_APP_ID && api_hash == DESKTOP_APP_HASH {
            Some(Self::desktop())
        } else {
            Self::custom(api_id, api_hash).ok()
        }
    }

    /// Returns the canonical lowercase profile kind (`"builtin"`, `"desktop"`, or `"custom"`).
    pub const fn kind_label(&self) -> &'static str {
        match self {
            Self::Builtin { .. } => "builtin",
            Self::Desktop { .. } => "desktop",
            Self::Custom { .. } => "custom",
        }
    }

    pub fn api_id(&self) -> i32 {
        match self {
            Self::Builtin { api_id, .. }
            | Self::Desktop { api_id, .. }
            | Self::Custom { api_id, .. } => *api_id,
        }
    }

    pub fn api_hash(&self) -> &str {
        match self {
            Self::Builtin { api_hash, .. }
            | Self::Desktop { api_hash, .. }
            | Self::Custom { api_hash, .. } => api_hash,
        }
    }

    pub fn validate(&self) -> Result<(), CoreError> {
        if self.api_id() <= 0 {
            return Err(CoreError::InvalidConfig(format!(
                "api_id must be positive, got {}",
                self.api_id()
            )));
        }
        if self.api_hash().trim().is_empty() {
            return Err(CoreError::InvalidConfig(
                "api_hash must not be empty".to_string(),
            ));
        }
        Ok(())
    }
}

impl Default for AppProfile {
    fn default() -> Self {
        Self::builtin()
    }
}

impl fmt::Debug for AppProfile {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let name = match self {
            Self::Builtin { .. } => "Builtin",
            Self::Desktop { .. } => "Desktop",
            Self::Custom { .. } => "Custom",
        };
        f.debug_struct(name)
            .field("api_id", &self.api_id())
            .field("api_hash", &"[REDACTED]")
            .finish()
    }
}

impl Drop for AppProfile {
    fn drop(&mut self) {
        match self {
            Self::Builtin { api_hash, .. }
            | Self::Desktop { api_hash, .. }
            | Self::Custom { api_hash, .. } => api_hash.zeroize(),
        }
    }
}

/// Storage backend kind (`--storage type=...`).
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum StorageKind {
    #[default]
    Sqlite,
}

/// Storage configuration parsed from `--storage` / `TDLN_STORAGE`.
#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize, Deserialize)]
pub struct StorageConfig {
    pub kind: StorageKind,
    /// `path=` from the spec, kept so old specs still parse. Storage never reads it: the
    /// database always lives in the data directory, and the CLI warns when it is set.
    pub path: Option<PathBuf>,
}

impl StorageConfig {
    /// Parses `--storage` driver strings like `"type=sqlite,path=/tmp/tdln.sqlite"` or `"sqlite"`.
    pub fn parse(raw: &str) -> Result<Self, CoreError> {
        let trimmed = raw.trim();
        if trimmed.is_empty() {
            return Ok(Self::default());
        }
        if !trimmed.contains('=') {
            let kind = parse_storage_kind(trimmed)?;
            return Ok(Self { kind, path: None });
        }

        let mut kind: Option<StorageKind> = None;
        let mut path: Option<PathBuf> = None;
        for part in trimmed.split(',') {
            let part = part.trim();
            if part.is_empty() {
                continue;
            }
            let (k, v) = part.split_once('=').ok_or_else(|| {
                CoreError::InvalidConfig(format!("invalid storage segment '{part}'"))
            })?;
            match k.trim().to_ascii_lowercase().as_str() {
                "type" => kind = Some(parse_storage_kind(v.trim())?),
                "path" => {
                    let p = v.trim();
                    if p.is_empty() {
                        return Err(CoreError::InvalidConfig(
                            "storage path must not be empty".to_string(),
                        ));
                    }
                    path = Some(PathBuf::from(p));
                }
                other => {
                    return Err(CoreError::InvalidConfig(format!(
                        "unknown storage option '{other}'"
                    )));
                }
            }
        }
        Ok(Self {
            kind: kind.unwrap_or(StorageKind::Sqlite),
            path,
        })
    }
}

fn parse_storage_kind(s: &str) -> Result<StorageKind, CoreError> {
    match s.to_ascii_lowercase().as_str() {
        "sqlite" => Ok(StorageKind::Sqlite),
        other => Err(CoreError::InvalidConfig(format!(
            "unsupported storage type '{other}' (only 'sqlite' is supported)"
        ))),
    }
}

/// Pure-domain application configuration with Go `tdl` flag/env defaults and strict TLS.
#[derive(Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct AppConfig {
    pub namespace: Namespace,
    pub data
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

/// Wall-clock time for persisted timestamps. Clocks before 1970 map to zero.
pub fn unix_time() -> std::time::Duration {
    std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .unwrap_or_default()
}

/// Unix timestamp in milliseconds, saturated to the range of a SQLite integer.
pub fn now_unix_ms() -> i64 {
    i64::try_from(unix_time().as_millis()).unwrap_or(i64::MAX)
}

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

const _: () = assert!(std::mem::size_of::<CoreError>() <= 128);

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6** (2026-12-15): **tdl login failed**
  *Symptoms*: ### What happened?   錯誤訊息如下 ``` Enter 2FA password: error: storage error: secret store unavailable: Couldn't access platform storage: SS error: result not returned from SS API ``` 不管用 qrcode , 還是 code 都會失敗，因為是VPS 主機，沒有裝桌面環境 ，只能用這兩種方式登入，但是都一樣的錯誤  ### Steps to reproduce  ```text tdl login -T code ```  ### Version and environment  ```text OS: ubuntu 26.04 x64 ```  ### How did you install tdl-next?  Built from source  ### Logs  ```text  ```
  **Post-Mortem & Fix Analysis**:
  > 可以暂时使用 `export TDLN_DISABLE_KEYRING=1`，下个版本将进行修复
  > 已修复问题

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

### Incident Patch 1: `7c71cc55` (2026-12-15)
**Commit Message**: test(tui): isolate account changes and transfer resume scenarios

**File**: `crates/tdl-tui/tests/integration/engine_tui_tests.rs` (modified, +2/-1049)
```diff
@@ -664,571 +664,6 @@ async fn offline_closed_endpoint_degrades_gracefully_across_all_views() {
     let _ = worker.join_handle.await;
 }
 
-#[tokio::test]
-async fn logout_confirmation_cannot_revoke_a_replaced_inactive_session() {
-    use crossterm::event::{KeyCode, KeyEvent, KeyModifiers};
-
-    let cluster = MockTelegramCluster::start().await;
-    let (tmp, engine, backend, storage) = setup_test_engine_with_backend(Some(&cluster)).await;
-    let ns = Namespace::new("work").expect("namespace");
-    let profile = tdl_core::AppProfile::builtin();
-    storage
-        .save_session_split_with_proxy(
-            engine.secrets(),
-            &ns,
-            &profile,
-            (Some(9001), None),
-            &cluster.build_client_session().export_snapshot(),
-            100,
-        )
-        .await
-        .expect("original account");
-    let cfg = TuiConfig {
-        initial_view: TuiView::Accounts,
-        ..Default::default()
-    };
-    let cancel = CancelToken::new();
-    let mut worker = spawn_worker_with_backend(
-        Arc::clone(&engine),
-        Some(backend),
-        None,
-        storage.clone(),
-        cfg.clone(),
-        cancel.clone(),
-    );
-    let mut app = TuiApp::new(cfg, TuiTheme::from_mode(TuiColorMode::Mono));
-    tokio::time::timeout(Duration::from_secs(5), async {
-        while !app.accounts.entries.iter().any(|a| a.user_id == Some(9001)) {
-            app.apply_worker_update(worker.update_rx.recv().await.expect("accounts"));
-        }
-    })
-    .await
-    .expect("load accounts");
-    app.accounts.selected = app
-        .accounts
-        .entries
-        .iter()
-        .position(|a| a.namespace == ns)
-        .expect("work");
-    let key = |ch| KeyEvent::new(KeyCode::Char(ch), KeyModifiers::NONE);
-    assert!(app.handle_key(key('L')).is_none());
-    assert!(
-        matches!(&app.auth.modal, Some(tdl_tui::AuthModal::ConfirmLogout {namespace, ..}) if namespace == &ns)
-    );
-
-    let other = StorageHandle::open_in_dir(&tmp.path().join("state"))
-        .await
-        .expect("second process");
-    other
-        .save_session_split_with_proxy(
-            engine.secrets(),
-            &ns,
-            &profile,
-            (Some(9002), None),
-            &cluster.build_client_session().export_snapshot(),
-            101,
-        )
-        .await
-        .expect("replace inactive account");
-    let revision = other
-        .session_revision(&ns)
-        .await
-        .expect("replacement revision");
-    cluster.clear_audit_log().await;
-    worker
-        .cmd_tx
-        .send(app.handle_key(key('y')).expect("confirmation"))
-        .await
-        .expect("logout");
-    tokio::time::timeout(Duration::from_secs(5), async {
-        loop {
-            match worker.update_rx.recv().await.expect("logout result") {
-                WorkerUpdate::LoggedOut(_) => panic!("logged out the replacement"),
-                WorkerUpdate::StatusBanner {
-                    is_error: true,
-                    message,
-                    ..
-                } => {
-                    assert!(message.contains("changed"), "{message}");
-                    break;
-                }
-                _ => {}
-            }
-        }
-    })
-    .await
-    .expect("reject stale confirmation");
-    assert_eq!(
-        other.session_revision(&ns).await.expect("revision"),
-        revision
-    );
-    assert_eq!(
-        engine
-            .secrets()
-            .load_account(&ns)
-            .expect("credentials")
-            .user_id,
-        Some(9002)
-    );
-    assert!(
-        cluster
-            .audit_log()
-            .await
-            .iter()
-            .all(|e| e.rpc_name != "auth.logOut")
-    );
-    // A fresh confirmation of the newly displayed session still works.
-    tokio::time::timeout(Duration::from_secs(5), async {
-        while !app.accounts.entries.iter().any(|a| a.user_id == Some(9002)) {
-            app.apply_worker_update(worker.update_rx.recv().await.expect("refresh accounts"));
-        }
-        app.accounts.selected = app
-            .accounts
-            .entries
-            .iter()
-            .position(|a| a.namespace == ns)
-            .expect("work");
-        assert!(app.handle_key(key('L')).is_none());
-        worker
-            .cmd_tx
-            .send(app.handle_key(key('y')).expect("confirm again"))
-            .await
-            .expect("logout");
-        loop {
-            if let WorkerUpdate::LoggedOut(summary) = worker.update_rx.recv().await.expect("result")
-            {
-                assert_eq!(summary.namespace, ns);
-                assert!(summary.remote_logged_out && summary.local_purged);
-                break;
-            }
-        }
-    })
-    .await
-    .expect("logout after refresh");
-    assert!(engine.secrets().load_account(&ns).is_err());
-    cancel.cancel();
-    worker.join_handle.await.expect("worker exit");
-    ot
```

**File**: `crates/tdl-tui/tests/integration/engine_tui_tests/accounts.rs` (added, +566/-0)
```diff
@@ -0,0 +1,566 @@
+use super::*;
+
+#[tokio::test]
+async fn logout_confirmation_cannot_revoke_a_replaced_inactive_session() {
+    use crossterm::event::{KeyCode, KeyEvent, KeyModifiers};
+
+    let cluster = MockTelegramCluster::start().await;
+    let (tmp, engine, backend, storage) = setup_test_engine_with_backend(Some(&cluster)).await;
+    let ns = Namespace::new("work").expect("namespace");
+    let profile = tdl_core::AppProfile::builtin();
+    storage
+        .save_session_split_with_proxy(
+            engine.secrets(),
+            &ns,
+            &profile,
+            (Some(9001), None),
+            &cluster.build_client_session().export_snapshot(),
+            100,
+        )
+        .await
+        .expect("original account");
+    let cfg = TuiConfig {
+        initial_view: TuiView::Accounts,
+        ..Default::default()
+    };
+    let cancel = CancelToken::new();
+    let mut worker = spawn_worker_with_backend(
+        Arc::clone(&engine),
+        Some(backend),
+        None,
+        storage.clone(),
+        cfg.clone(),
+        cancel.clone(),
+    );
+    let mut app = TuiApp::new(cfg, TuiTheme::from_mode(TuiColorMode::Mono));
+    tokio::time::timeout(Duration::from_secs(5), async {
+        while !app.accounts.entries.iter().any(|a| a.user_id == Some(9001)) {
+            app.apply_worker_update(worker.update_rx.recv().await.expect("accounts"));
+        }
+    })
+    .await
+    .expect("load accounts");
+    app.accounts.selected = app
+        .accounts
+        .entries
+        .iter()
+        .position(|a| a.namespace == ns)
+        .expect("work");
+    let key = |ch| KeyEvent::new(KeyCode::Char(ch), KeyModifiers::NONE);
+    assert!(app.handle_key(key('L')).is_none());
+    assert!(
+        matches!(&app.auth.modal, Some(tdl_tui::AuthModal::ConfirmLogout {namespace, ..}) if namespace == &ns)
+    );
+
+    let other = StorageHandle::open_in_dir(&tmp.path().join("state"))
+        .await
+        .expect("second process");
+    other
+        .save_session_split_with_proxy(
+            engine.secrets(),
+            &ns,
+            &profile,
+            (Some(9002), None),
+            &cluster.build_client_session().export_snapshot(),
+            101,
+        )
+        .await
+        .expect("replace inactive account");
+    let revision = other
+        .session_revision(&ns)
+        .await
+        .expect("replacement revision");
+    cluster.clear_audit_log().await;
+    worker
+        .cmd_tx
+        .send(app.handle_key(key('y')).expect("confirmation"))
+        .await
+        .expect("logout");
+    tokio::time::timeout(Duration::from_secs(5), async {
+        loop {
+            match worker.update_rx.recv().await.expect("logout result") {
+                WorkerUpdate::LoggedOut(_) => panic!("logged out the replacement"),
+                WorkerUpdate::StatusBanner {
+                    is_error: true,
+                    message,
+                    ..
+                } => {
+                    assert!(message.contains("changed"), "{message}");
+                    break;
+                }
+                _ => {}
+            }
+        }
+    })
+    .await
+    .expect("reject stale confirmation");
+    assert_eq!(
+        other.session_revision(&ns).await.expect("revision"),
+        revision
+    );
+    assert_eq!(
+        engine
+            .secrets()
+            .load_account(&ns)
+            .expect("credentials")
+            .user_id,
+        Some(9002)
+    );
+    assert!(
+        cluster
+            .audit_log()
+            .await
+            .iter()
+            .all(|e| e.rpc_name != "auth.logOut")
+    );
+    // A fresh confirmation of the newly displayed session still works.
+    tokio::time::timeout(Duration::from_secs(5), async {
+        while !app.accounts.entries.iter().any(|a| a.user_id == Some(9002)) {
+            app.apply_worker_update(worker.update_rx.recv().await.expect("refresh accounts"));
+        }
+        app.accounts.selected = app
+            .accounts
+            .entries
+            .iter()
+            .position(|a| a.namespace == ns)
+            .expect("work");
+        assert!(app.handle_key(key('L')).is_none());
+        worker
+            .cmd_tx
+            .send(app.handle_key(key('y')).expect("confirm again"))
+            .await
+            .expect("logout");
+        loop {
+            if let WorkerUpdate::LoggedOut(summary) = worker.update_rx.recv().await.expect("result")
+            {
+                assert_eq!(summary.namespace, ns);
+                assert!(summary.remote_logged_out && summary.local_purged);
+                break;
+            }
+        }
+    })
+    .await
+    .expect("logout after refresh");
+    assert!(engine.secrets().load_account(&ns).is_err());
+    cancel.cancel();
+    worker.join_handle.await.expect("worker exit");
+    other.shutdown().await.expect("second process exit");
+}
+
+#[tokio::test]
+async fn external_session_repla
```

**File**: `crates/tdl-tui/tests/integration/engine_tui_tests/resume.rs` (added, +486/-0)
```diff
@@ -0,0 +1,486 @@
+use super::*;
+
+#[tokio::test]
+async fn worker_rejects_upload_and_forward_resume_without_mutating_task() {
+    let (_tmp, engine, storage) = setup_test_engine(None).await;
+    let cancel = CancelToken::new();
+    let mut worker = spawn_worker(
+        Arc::clone(&engine),
+        storage.clone(),
+        TuiConfig::default(),
+        cancel.clone(),
+    );
+
+    for kind in [TransferKind::Upload, TransferKind::Forward] {
+        let mut task = TransferTask::new(Namespace::default(), kind, 100, 1_700_000_010);
+        task.state = TransferState::Paused;
+        task.destination = Some(PathBuf::from("source.bin"));
+        storage.upsert_task(&task).await.expect("upsert task");
+        worker
+            .cmd_tx
+            .send(UiCommand::ResumeTask(task.id))
+            .await
+            .expect("send resume");
+
+        let deadline = tokio::time::Instant::now() + Duration::from_secs(4);
+        let mut saw_rejection = false;
+        while !saw_rejection && tokio::time::Instant::now() < deadline {
+            if let Ok(Some(WorkerUpdate::StatusBanner {
+                is_error, message, ..
+            })) = tokio::time::timeout(Duration::from_millis(200), worker.update_rx.recv()).await
+            {
+                saw_rejection = is_error && message.contains("isn't supported");
+            }
+        }
+        assert!(
+            saw_rejection,
+            "missing unsupported-resume banner for {kind:?}"
+        );
+        let after = storage.get_task(task.id).await.expect("get").expect("task");
+        assert_eq!(after.state, TransferState::Paused);
+    }
+
+    cancel.cancel();
+    let _ = worker.join_handle.await;
+}
+
+#[tokio::test]
+async fn worker_resume_serializes_with_pause_cancel_and_duplicate_resume() {
+    let cluster = MockTelegramCluster::start().await;
+    let payload = vec![0x3d; 64 * 1024];
+    let loc = cluster.seed_file(9101, payload.clone()).await;
+    let (tmp, engine, backend, storage) = setup_test_engine_with_backend(Some(&cluster)).await;
+    let cancel = CancelToken::new();
+    let mut worker = spawn_worker(
+        Arc::clone(&engine),
+        storage.clone(),
+        TuiConfig {
+            download_dir: tmp.path().to_path_buf(),
+            ..TuiConfig::default()
+        },
+        cancel.clone(),
+    );
+
+    let seed_paused = |name: &str| {
+        let mut task = TransferTask::new(
+            Namespace::default(),
+            TransferKind::Download,
+            payload.len() as u64,
+            1_700_000_020,
+        );
+        let paths = tdl_engine::resolve_download_paths(
+            tmp.path(),
+            std::path::Path::new(name),
+            task.id,
+            false,
+        )
+        .expect("download paths");
+        let dest = paths.final_path.as_path().to_owned();
+        let part = paths.part_path.as_path().to_owned();
+        std::fs::write(&part, b"partial").expect("write .part");
+        task.state = TransferState::Paused;
+        task.destination = Some(dest.clone());
+        task.staging_path = Some(part.clone());
+        task.media = Some(MediaDescriptor {
+            file_name: Some(name.to_string()),
+            mime_type: Some("application/octet-stream".into()),
+            size: Some(payload.len() as u64),
+            location: loc.clone(),
+            origin: OriginRef::Message {
+                peer: PeerRefData {
+                    kind: PeerIdKind::Channel,
+                    id: 1,
+                    access_hash: Some(1),
+                },
+                message_id: 1,
+            },
+        });
+        (task, dest, part)
+    };
+
+    // 0) Resume of a paused download whose destination is occupied must surface the conflict
+    //    and leave the task Paused with its .part untouched (never stuck Queued).
+    let (blocked, dest, part) = seed_paused("occupied.bin");
+    storage.upsert_task(&blocked).await.expect("seed");
+    std::fs::write(&dest, b"existing").expect("occupy");
+    worker
+        .cmd_tx
+        .send(UiCommand::ResumeTask(blocked.id))
+        .await
+        .expect("resume");
+    tokio::time::timeout(Duration::from_secs(4), async {
+        while let Some(msg) = worker.update_rx.recv().await {
+            if matches!(msg, WorkerUpdate::StatusBanner {
+                is_error: true,
+                ref message,
+                ..
+            } if message.contains("already exists"))
+            {
+                return;
+            }
+        }
+        panic!("updates closed");
+    })
+    .await
+    .expect("error banner");
+    assert_eq!(
+        storage
+            .get_task(blocked.id)
+            .await
+            .expect("get")
+            .expect("task")
+            .state,
+        TransferState::Paused
+    );
+    assert_eq!(std::fs::read(dest).expect("file"), b"existing");
+    assert!(part.exists());
+
+    // 1) Duplicate ResumeTask back-to-back must complete cleanly with zero e
```

---

### Incident Patch 2: `31080307` (2026-12-16)
**Commit Message**: fix(npm): clean up failed staging and publish the launcher last

**File**: `.github/workflows/npm-publish.yml` (modified, +7/-10)
```diff
@@ -40,6 +40,11 @@ jobs:
   publish:
     name: Publish npm packages (${{ inputs.tag }})
     runs-on: ubuntu-24.04
+    env:
+      # Publish platform packages before the launcher that depends on them.
+      PUBLISH_PACKAGES: >-
+        tdl-next-darwin-arm64 tdl-next-darwin-x64 tdl-next-linux-x64-gnu
+        tdl-next-linux-arm64-gnu tdl-next-windows-x64 tdl-next
     steps:
       - name: Setup Node.js
         uses: actions/setup-node@v7
@@ -124,14 +129,7 @@ jobs:
           DRY_RUN: ${{ inputs.dry_run }}
         run: |
           set -euo pipefail
-          # Platform packages first so the launcher's optionalDependencies resolve on install.
-          for pkg in \
-            tdl-next-darwin-arm64 \
-            tdl-next-darwin-x64 \
-            tdl-next-linux-x64-gnu \
-            tdl-next-linux-arm64-gnu \
-            tdl-next-windows-x64 \
-            tdl-next; do
+          for pkg in $PUBLISH_PACKAGES; do
             if [[ "$(npm view "$pkg@$VERSION" version --prefer-online 2>/dev/null || true)" == "$VERSION" ]]; then
               echo "$pkg@$VERSION is already published; skipping."
               continue
@@ -175,8 +173,7 @@ jobs:
           # New versions can take several minutes to appear ("Your package is being
           # processed"), so poll with one shared 10-minute budget for all packages.
           deadline=$(( $(date +%s) + 600 ))
-          for pkg in tdl-next-darwin-arm64 tdl-next-darwin-x64 tdl-next-linux-x64-gnu \
-                     tdl-next-linux-arm64-gnu tdl-next-windows-x64 tdl-next; do
+          for pkg in $PUBLISH_PACKAGES; do
             until [[ "$(npm view "$pkg@$VERSION" version 2>/dev/null || true)" == "$VERSION" ]]; do
               if (( $(date +%s) >= deadline )); then
                 echo "::error::$pkg@$VERSION not visible on the registry after 10 minutes"
```

**File**: `npm/tdl-next/bin/tdln.js` (modified, +4/-11)
```diff
@@ -79,21 +79,14 @@ const child = spawn(binPath, process.argv.slice(2), {
 // Terminal Ctrl+C is delivered to the foreground process group; ignore SIGINT in this
 // launcher on a TTY so tdln finishes restoring raw mode, alternate screen, WAL, and takeout
 // leases. When non-interactive (e.g. `kill -INT <wrapper_pid>`), forward SIGINT to child.
-process.on("SIGINT", () => {
-  if (!process.stdin.isTTY) {
-    try {
-      child.kill("SIGINT");
-    } catch {
-      // Child already exited.
-    }
-  }
-});
-for (const sig of ["SIGTERM", "SIGHUP"]) {
+for (const sig of ["SIGINT", "SIGTERM", "SIGHUP"]) {
   process.on(sig, () => {
+    if (sig === "SIGINT" && process.stdin.isTTY) return;
+    if (child.exitCode !== null || child.signalCode !== null) return;
     try {
       child.kill(sig);
     } catch {
-      // Child already exited.
+      // The child exited while the signal was being delivered.
     }
   });
 }
```

**File**: `scripts/stage-npm.py` (modified, +113/-170)
```diff
@@ -164,24 +164,23 @@ def extract_binary(
 
 def stage_packages(version: str, artifacts_dir: Path, out_dir: Path) -> list[Path]:
     ver = normalize_version(version)
-    if out_dir.exists():
-        raise ValueError(
-            f"output directory already exists; choose a new --out-dir: {out_dir}"
-        )
-    out_dir.parent.mkdir(parents=True, exist_ok=True)
-    tmp_stage = Path(
-        tempfile.mkdtemp(prefix=f".{out_dir.name}.staging.", dir=out_dir.parent)
-    )
-    try:
-        _populate_stage_dir(ver, artifacts_dir, tmp_stage)
-        if out_dir.exists():
+
+    def require_new_output() -> None:
+        if out_dir.exists() or out_dir.is_symlink():
             raise ValueError(
                 f"output directory already exists; choose a new --out-dir: {out_dir}"
             )
+
+    require_new_output()
+    out_dir.parent.mkdir(parents=True, exist_ok=True)
+    with tempfile.TemporaryDirectory(
+        prefix=f".{out_dir.name}.staging.", dir=out_dir.parent
+    ) as work:
+        tmp_stage = Path(work) / "packages"
+        tmp_stage.mkdir(mode=0o700)
+        _populate_stage_dir(ver, artifacts_dir, tmp_stage)
+        require_new_output()
         tmp_stage.rename(out_dir)
-    except Exception:
-        shutil.rmtree(tmp_stage, ignore_errors=True)
-        raise
     return [*(out_dir / spec.pkg_name for spec in PLATFORMS), out_dir / "tdl-next"]
 
 
@@ -295,16 +294,22 @@ def check_platform_tables() -> None:
 
     bootstrap = (REPO_ROOT / "scripts" / "npm-bootstrap.sh").read_text(encoding="utf-8")
     listed = bootstrap.split("PACKAGES=(", 1)[1].split(")", 1)[0].split()
-    expected_pkgs = {spec.pkg_name for spec in PLATFORMS} | {"tdl-next"}
-    assert set(listed) == expected_pkgs, (
-        f"npm-bootstrap.sh PACKAGES {sorted(listed)} != {sorted(expected_pkgs)}"
+    publish = (REPO_ROOT / ".github/workflows/npm-publish.yml").read_text(
+        encoding="utf-8"
+    )
+    published = (
+        publish.split("PUBLISH_PACKAGES: >-", 1)[1].split("steps:", 1)[0].split()
+    )
+    expected = [spec.pkg_name for spec in PLATFORMS]
+    assert listed == published == [*expected, "tdl-next"], (
+        f"npm package order differs: bootstrap={listed}, publish={published}, stage={expected}"
     )
 
     committed = json.loads(
         (REPO_ROOT / "npm" / "tdl-next" / "package.json").read_text(encoding="utf-8")
     )
     optional = set(committed.get("optionalDependencies", {}))
-    assert optional == expected_pkgs - {"tdl-next"}, (
+    assert optional == set(expected), (
         f"package.json optionalDependencies {sorted(optional)}"
     )
 
@@ -335,27 +340,87 @@ def check_platform_tables() -> None:
     )
 
 
+def _check_node_launcher(out_dir: Path, stub_sh: bytes) -> None:
+    if platform.system().lower() not in ("darwin", "linux") or not shutil.which("node"):
+        return
+
+    # Let require.resolve find the staged platform packages.
+    root = out_dir / "tdl-next"
+    modules = root / "node_modules"
+    modules.mkdir()
+    for spec in PLATFORMS:
+        shutil.copytree(out_dir / spec.pkg_name, modules / spec.pkg_name)
+    launcher = root / "bin" / "tdln.js"
+    env = os.environ.copy()
+    env.pop("TDLN_BINARY_PATH", None)
+
+    def launch(*args: str, **extra_env: str) -> subprocess.CompletedProcess[str]:
+        return subprocess.run(
+            ["node", launcher, *args],
+            cwd=out_dir.parent,
+            env={**env, **extra_env},
+            capture_output=True,
+            text=True,
+            timeout=10,
+            check=False,
+        )
+
+    version = launch("version", "--json")
+    version.check_returncode()
+    assert json.loads(version.stdout)["name"] == "tdln"
+    for marker, expected in (
+        ("", "node"),
+        ("npm", "npm"),
+        (" pnPM ", "pnpm"),
+        ("bun", "bun"),
+        ("yarn", "yarn"),
+        ("standalone", "node"),
+    ):
+        proc = launch("channel", TDLN_INSTALL_CHANNEL=marker)
+        proc.check_returncode()
+        assert proc.stdout.strip() == expected, (marker, proc)
+
+    proc = launch("-c", "kill -HUP $$", TDLN_BINARY_PATH="/bin/sh")
+    assert proc.returncode == 128 + signal.SIGHUP, proc
+
+    override = out_dir.parent / "local-tdln-override"
+    override.write_bytes(stub_sh.replace(b'"tdln"', b'"override"'))
+    override.chmod(0o755)
+    proc = launch(
+        "channel", TDLN_BINARY_PATH=str(override), TDLN_INSTALL_CHANNEL="source"
+    )
+    proc.check_returncode()
+    assert proc.stdout.strip() == "source"
+    proc = launch("version", "--json", TDLN_BINARY_PATH=override.name)
+    proc.check_returncode()
+    assert json.loads(proc.stdout)["name"] == "override"
+
+    proc = launch("version", TDLN_BINARY_PATH=str(out_dir.parent / "does-not-exist"))
+    assert (
+        proc.returncode != 0 and "does not point to an existing file" in proc.stderr
+    ), proc
+
+
 def run_self_test() -> None:
+    from unittest import TestCase
+    from unittest.mock import p
```

---

### Incident Patch 3: `910d94b5` (2026-12-16)
**Commit Message**: fix(serve): share pending reads and propagate failures to waiters

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -3526,6 +3526,7 @@ name = "tdl-serve"
 version = "0.2.1"
 dependencies = [
  "bytes",
+ "hashlink",
  "http",
  "httpdate",
  "hyper",
```

**File**: `Cargo.toml` (modified, +1/-0)
```diff
@@ -45,6 +45,7 @@ tdl-serve = { path = "crates/tdl-serve" }
 tdl-tui = { path = "crates/tdl-tui" }
 tdl-testkit = { path = "crates/tdl-testkit" }
 bytes = "1"
+hashlink = "0.12"
 lofty = { version = "0.26", default-features = false }
 
 # Filesystem capability safety
```

**File**: `benches/rust_baseline/Cargo.lock` (modified, +1/-0)
```diff
@@ -3267,6 +3267,7 @@ name = "tdl-serve"
 version = "0.2.1"
 dependencies = [
  "bytes",
+ "hashlink",
  "http",
  "httpdate",
  "hyper",
```

**File**: `crates/tdl-serve/Cargo.toml` (modified, +1/-0)
```diff
@@ -18,6 +18,7 @@ tdl-protocol.workspace = true
 tdl-storage.workspace = true
 
 bytes.workspace = true
+hashlink.workspace = true
 http.workspace = true
 httpdate.workspace = true
 hyper.workspace = true
```

**File**: `crates/tdl-serve/src/cache.rs` (modified, +90/-159)
```diff
@@ -2,6 +2,7 @@ use std::collections::HashMap;
 use std::sync::{Arc, Mutex as StdMutex, PoisonError};
 
 use bytes::Bytes;
+use hashlink::LinkedHashMap;
 use tdl_engine::{EngineHandle, ServeMediaEntry, ServeMediaRangeReader};
 use tdl_protocol::TakeoutSessionId;
 use tokio::sync::watch;
@@ -20,78 +21,38 @@ pub(crate) enum BlockFetchOutcome {
 
 const MAX_CACHE_ENTRIES: usize = 4096;
 
-#[derive(Debug)]
-struct CacheEntry {
-    data: Bytes,
-    last_used: u64,
-}
-
 #[derive(Debug, Default)]
-struct CacheInner {
-    map: HashMap<BlockKey, CacheEntry>,
+struct CacheState {
+    blocks: LinkedHashMap<BlockKey, Bytes>,
     total_bytes: usize,
     cap_bytes: usize,
-    clock: u64,
+    in_flight: HashMap<BlockKey, InFlightReceiver>,
 }
 
-impl CacheInner {
-    fn new(cap_bytes: usize) -> Self {
-        Self {
-            map: HashMap::new(),
-            total_bytes: 0,
-            cap_bytes,
-            clock: 0,
-        }
-    }
-
+impl CacheState {
     fn get(&mut self, key: BlockKey) -> Option<Bytes> {
-        self.clock = self.clock.wrapping_add(1);
-        let entry = self.map.get_mut(&key)?;
-        entry.last_used = self.clock;
-        Some(entry.data.clone())
+        self.blocks.to_back(&key).cloned()
     }
 
     fn insert(&mut self, key: BlockKey, data: Bytes) {
-        if self.cap_bytes == 0 || data.is_empty() || data.len() > self.cap_bytes {
+        if data.is_empty() || data.len() > self.cap_bytes {
             return;
         }
-        if let Some(old) = self.map.remove(&key) {
-            self.total_bytes = self.total_bytes.saturating_sub(old.data.len());
+        if let Some(old) = self.blocks.remove(&key) {
+            self.total_bytes -= old.len();
         }
-        while !self.map.is_empty()
-            && (self.map.len() >= MAX_CACHE_ENTRIES
-                || self.total_bytes.saturating_add(data.len()) > self.cap_bytes)
-        {
-            let oldest = self
-                .map
-                .iter()
-                .min_by_key(|(_, entry)| entry.last_used)
-                .map(|(&key, _)| key);
-            let Some(oldest) = oldest else {
+        let remaining = self.cap_bytes - data.len();
+        while self.blocks.len() >= MAX_CACHE_ENTRIES || self.total_bytes > remaining {
+            let Some((_, evicted)) = self.blocks.pop_front() else {
                 break;
             };
-            if let Some(evicted) = self.map.remove(&oldest) {
-                self.total_bytes = self.total_bytes.saturating_sub(evicted.data.len());
-            }
+            self.total_bytes -= evicted.len();
         }
-        self.clock = self.clock.wrapping_add(1);
-        self.total_bytes = self.total_bytes.saturating_add(data.len());
-        self.map.insert(
-            key,
-            CacheEntry {
-                data,
-                last_used: self.clock,
-            },
-        );
+        self.total_bytes += data.len();
+        self.blocks.insert(key, data);
     }
 }
 
-#[derive(Debug)]
-struct CacheState {
-    lru: CacheInner,
-    in_flight: HashMap<BlockKey, InFlightReceiver>,
-}
-
 pub(crate) enum BlockFetchSlot {
     Cached(Bytes),
     Leader(InFlightLeaderGuard),
@@ -118,7 +79,7 @@ impl InFlightLeaderGuard {
         {
             let mut st = self.state.lock().unwrap_or_else(|e| e.into_inner());
             if let BlockFetchOutcome::Ready(data) = &outcome {
-                st.lru.insert(self.key, data.clone());
+                st.insert(self.key, data.clone());
             }
             st.in_flight.remove(&self.key);
             self.completed = true;
@@ -147,22 +108,15 @@ impl ServerChunkCache {
     pub(crate) fn new(cap_bytes: usize) -> Self {
         Self {
             state: Arc::new(StdMutex::new(CacheState {
-                lru: CacheInner::new(cap_bytes),
-                in_flight: HashMap::new(),
+                cap_bytes,
+                ..Default::default()
             })),
         }
     }
 
-    pub(crate) fn acquire_block_slot(
-        &self,
-        dialog_id: i64,
-        message_id: i32,
-        block_start: u64,
-        expected_len: usize,
-    ) -> BlockFetchSlot {
-        let key = (dialog_id, message_id, block_start);
+    pub(crate) fn acquire_block_slot(&self, key: BlockKey, expected_len: usize) -> BlockFetchSlot {
         let mut st = self.state.lock().unwrap_or_else(|e| e.into_inner());
-        if let Some(cached) = st.lru.get(key)
+        if let Some(cached) = st.get(key)
             && cached.len() == expected_len
         {
             return BlockFetchSlot::Cached(cached);
@@ -179,36 +133,6 @@ impl ServerChunkCache {
             completed: false,
         })
     }
-
-    /// Looks up a cached aligned block for `(dialog_id, message_id, block_start)`.
-    #[cfg(test)]
-    fn get(&self, dialog_id: i64, message_id: i32, block_start: u64) -> Option<Bytes> {
-        self.state
-            .lock()
-            .unwrap_or_else(|e| e.into_inner())
-            .lru
-            .g
```

**File**: `crates/tdl-serve/src/config.rs` (modified, +63/-50)
```diff
@@ -156,20 +156,17 @@ impl ServeConfig {
                 )));
             }
         }
-        if self.limits.max_header_bytes < 512 {
-            return Err(ServeError::InvalidConfig(
-                "max_header_bytes must be >= 512".into(),
-            ));
-        }
-        if self.limits.stream_chunk_bytes < 1024 {
-            return Err(ServeError::InvalidConfig(
-                "stream_chunk_bytes must be >= 1024".into(),
-            ));
-        }
-        if self.limits.max_ranges_per_request == 0 {
-            return Err(ServeError::InvalidConfig(
-                "max_ranges_per_request must be >= 1".into(),
-            ));
+        let limits = &self.limits;
+        for (name, value, min) in [
+            ("max_header_bytes", limits.max_header_bytes, 512),
+            ("stream_chunk_bytes", limits.stream_chunk_bytes, 1024),
+            ("max_ranges_per_request", limits.max_ranges_per_request, 1),
+        ] {
+            if value < min {
+                return Err(ServeError::InvalidConfig(format!(
+                    "{name} must be >= {min}"
+                )));
+            }
         }
         Ok(())
     }
@@ -180,45 +177,52 @@ mod tests {
     use super::*;
 
     #[test]
-    fn config_rejects_oversized_tokio_capacities() {
+    fn config_checks_the_limits_before_starting_the_server() {
         let max = Semaphore::MAX_PERMITS;
-        let mut cfg = ServeConfig::default();
-        for (name, limits) in [
-            (
-                "max_concurrent_connections",
-                ServeLimits {
-                    max_concurrent_connections: max + 1,
-                    ..ServeLimits::default()
-                },
-            ),
-            (
-                "max_in_flight_requests",
-                ServeLimits {
-                    max_in_flight_requests: max + 1,
-                    ..ServeLimits::default()
-                },
-            ),
-            (
-                "stream_channel_chunks",
-                ServeLimits {
-                    stream_channel_chunks: max + 1,
-                    ..ServeLimits::default()
-                },
-            ),
-        ] {
-            cfg.limits = limits;
-            assert!(matches!(
-                cfg.validate(),
-                Err(ServeError::InvalidConfig(message)) if message.contains(name)
-            ));
+        for value in [0, max + 1] {
+            assert_invalid("max_concurrent_connections", |cfg| {
+                cfg.limits.max_concurrent_connections = value
+            });
+            assert_invalid("max_in_flight_requests", |cfg| {
+                cfg.limits.max_in_flight_requests = value
+            });
+            assert_invalid("stream_channel_chunks", |cfg| {
+                cfg.limits.stream_channel_chunks = value
+            });
         }
-        cfg.limits = ServeLimits {
+        assert_invalid("max_ranges_per_request", |cfg| {
+            cfg.limits.max_ranges_per_request = 0
+        });
+        assert_invalid("stream_chunk_bytes", |cfg| {
+            cfg.limits.stream_chunk_bytes = 1023
+        });
+        assert_invalid("max_header_bytes", |cfg| cfg.limits.max_header_bytes = 511);
+
+        let limits = ServeLimits {
             max_concurrent_connections: max,
             max_in_flight_requests: max,
             stream_channel_chunks: max,
-            ..ServeLimits::default()
+            max_cache_bytes: 0,
+            max_header_bytes: 512,
+            stream_chunk_bytes: 1024,
+            max_ranges_per_request: 1,
         };
-        cfg.validate().expect("capacity at Tokio's limit is valid");
+        ServeConfig {
+            limits,
+            ..ServeConfig::default()
+        }
+        .validate()
+        .expect("boundary limits including disabled cache");
+    }
+
+    fn assert_invalid(name: &str, change: impl FnOnce(&mut ServeConfig)) {
+        let mut cfg = ServeConfig::default();
+        change(&mut cfg);
+        let err = cfg.validate().expect_err(name);
+        assert!(
+            matches!(&err, ServeError::InvalidConfig(msg) if msg.contains(name)),
+            "{name}: {err}"
+        );
     }
 
     #[test]
@@ -240,8 +244,17 @@ mod tests {
 
     #[test]
     fn config_timeouts_reject_zero_durations() {
-        let mut cfg = ServeConfig::default();
-        cfg.timeouts.header_read_timeout = Duration::ZERO;
-        assert!(matches!(cfg.validate(), Err(ServeError::InvalidConfig(_))));
+        assert_invalid("header_read_timeout", |cfg| {
+            cfg.timeouts.header_read_timeout = Duration::ZERO
+        });
+        assert_invalid("chunk_fetch_timeout", |cfg| {
+            cfg.timeouts.chunk_fetch_timeout = Duration::ZERO
+        });
+        assert_invalid("idle_connection_timeout", |cfg| {
+            cfg.timeouts.idle_connection_timeout = Duration::ZERO
+        });
+        assert_invalid("shutdown_grace_timeout", |cfg| {
+            cfg.timeouts.shutdown_grace_timeout = Duration::ZERO
+        });
 
```

**File**: `crates/tdl-serve/src/idle_io.rs` (modified, +29/-33)
```diff
@@ -34,6 +34,10 @@ impl ConnActivity {
         }
     }
 
+    fn is_idle(&self) -> bool {
+        self.active_requests.load(Ordering::Acquire) == 0
+    }
+
     fn end_request(&self) {
         self.idle_epoch.fetch_add(1, Ordering::Release);
         if self.active_requests.fetch_sub(1, Ordering::AcqRel) == 1
@@ -190,47 +194,39 @@ impl<S: AsyncRead + Unpin> AsyncRead for IdleTimeoutStream<S> {
         cx: &mut Context<'_>,
         buf: &mut ReadBuf<'_>,
     ) -> Poll<io::Result<()>> {
-        if self.activity.active_requests.load(Ordering::Acquire) > 0 {
+        let mut idle = self.activity.is_idle();
+        if !idle {
             self.was_active = true;
             self.observed_request_seq = self.activity.request_seq.load(Ordering::Acquire);
             self.header_sleep = None;
             if let Ok(mut guard) = self.activity.read_waker.lock() {
                 *guard = Some(cx.waker().clone());
             }
-            if self.activity.active_requests.load(Ordering::Acquire) > 0 {
-                let before = buf.filled().len();
-                let res = Pin::new(&mut self.inner).poll_read(cx, buf);
-                if let Poll::Ready(Ok(())) = &res
-                    && buf.filled().len() > before
-                {
-                    self.feed_read_bytes(&buf.filled()[before..]);
-                    self.reset_timer();
-                }
-                return res;
-            }
+            // The last request may have ended before its waker was registered.
+            idle = self.activity.is_idle();
         }
 
-        if self.sync_completed_request() {
-            self.reset_timer();
-        }
+        if idle {
+            if self.sync_completed_request() {
+                self.reset_timer();
+            }
 
-        if let Some(header_sleep) = self.header_sleep.as_mut()
-            && header_sleep.as_mut().poll(cx).is_ready()
-            && self.activity.active_requests.load(Ordering::Acquire) == 0
-        {
-            return Poll::Ready(Err(io::Error::new(
-                io::ErrorKind::TimedOut,
-                "header read timeout",
-            )));
-        }
+            if let Some(header_sleep) = self.header_sleep.as_mut()
+                && header_sleep.as_mut().poll(cx).is_ready()
+                && self.activity.is_idle()
+            {
+                return Poll::Ready(Err(io::Error::new(
+                    io::ErrorKind::TimedOut,
+                    "header read timeout",
+                )));
+            }
 
-        if self.sleep.as_mut().poll(cx).is_ready()
-            && self.activity.active_requests.load(Ordering::Acquire) == 0
-        {
-            return Poll::Ready(Err(io::Error::new(
-                io::ErrorKind::TimedOut,
-                "idle connection timeout",
-            )));
+            if self.sleep.as_mut().poll(cx).is_ready() && self.activity.is_idle() {
+                return Poll::Ready(Err(io::Error::new(
+                    io::ErrorKind::TimedOut,
+                    "idle connection timeout",
+                )));
+            }
         }
 
         let before = buf.filled().len();
@@ -240,7 +236,7 @@ impl<S: AsyncRead + Unpin> AsyncRead for IdleTimeoutStream<S> {
         {
             self.feed_read_bytes(&buf.filled()[before..]);
             self.reset_timer();
-            if self.activity.active_requests.load(Ordering::Acquire) == 0 {
+            if idle && self.activity.is_idle() {
                 let header_timeout = self.header_timeout;
                 self.header_sleep
                     .get_or_insert_with(|| Box::pin(tokio::time::sleep(header_timeout)));
@@ -264,7 +260,7 @@ impl<S: AsyncWrite + Unpin> AsyncWrite for IdleTimeoutStream<S> {
                 // Keep timers synchronized and registered when idle so hyper's `is_read_blocked()`
                 // fast-path after response flush wakes at 1x timeout rather than re-arming.
                 // Start pipelined Request 2's header timeout from the final write of Response 1.
-                if self.activity.active_requests.load(Ordering::Acquire) == 0 {
+                if self.activity.is_idle() {
                     if !self.sync_completed_request() && self.header_sleep.is_some() {
                         self.reset_header_timer();
                     }
```

**File**: `crates/tdl-serve/src/range.rs` (modified, +21/-54)
```diff
@@ -271,51 +271,27 @@ mod tests {
             RangeOutcome::Full
         );
 
-        // Single closed, clamped, open-ended, suffix
-        assert_eq!(
-            parse_range_header(Some("bytes=0-0"), 1000, 16),
-            RangeOutcome::Single(ByteRange {
-                start: 0,
-                end_inclusive: 0
-            })
-        );
-        assert_eq!(
-            parse_range_header(Some("bytes=900-5000"), 1000, 16),
-            RangeOutcome::Single(ByteRange {
-                start: 900,
-                end_inclusive: 999
-            })
-        );
-        assert_eq!(
-            parse_range_header(Some("bytes=900-"), 1000, 16),
-            RangeOutcome::Single(ByteRange {
-                start: 900,
-                end_inclusive: 999
-            })
-        );
-        assert_eq!(
-            parse_range_header(Some("bytes=-64"), 1000, 16),
-            RangeOutcome::Single(ByteRange {
-                start: 936,
-                end_inclusive: 999
-            })
-        );
-        assert_eq!(
-            parse_range_header(Some("bytes=-999999"), 1000, 16),
-            RangeOutcome::Single(ByteRange {
-                start: 0,
-                end_inclusive: 999
-            })
-        );
-
-        // Maximum permitted configured limit.
-        assert_eq!(
-            parse_range_header(Some("bytes=0-0"), 1000, usize::MAX),
-            RangeOutcome::Single(ByteRange {
-                start: 0,
-                end_inclusive: 0
-            })
-        );
+        // The expected endpoints are inclusive, including when one of the
+        // requested ranges is unsatisfiable and must be discarded.
+        for (header, max_ranges, start, end_inclusive) in [
+            ("bytes=0-0", 16, 0, 0),
+            ("bytes=900-5000", 16, 900, 999),
+            ("bytes=900-", 16, 900, 999),
+            ("bytes=-64", 16, 936, 999),
+            ("bytes=-999999", 16, 0, 999),
+            ("bytes=0-0", usize::MAX, 0, 0),
+            ("bytes=-0, 0-10", 16, 0, 10),
+            ("bytes=12-17, 1000-", 16, 12, 17),
+        ] {
+            assert_eq!(
+                parse_range_header(Some(header), 1000, max_ranges),
+                RangeOutcome::Single(ByteRange {
+                    start,
+                    end_inclusive
+                }),
+                "{header}"
+            );
+        }
 
         // Multi-range and cap enforcement
         assert_eq!(
@@ -336,15 +312,6 @@ mod tests {
             RangeOutcome::Unsatisfiable
         );
 
-        // Multi-range where one range is unsatisfiable (-0 or past EOF) returns remaining satisfiable range.
-        assert_eq!(
-            parse_range_header(Some("bytes=-0, 0-10"), 1000, 16),
-            RangeOutcome::Single(ByteRange {
-                start: 0,
-                end_inclusive: 10
-            })
-        );
-
         // Unsatisfiable and malformed
         for bad in [
             "bytes=1000-",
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


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
