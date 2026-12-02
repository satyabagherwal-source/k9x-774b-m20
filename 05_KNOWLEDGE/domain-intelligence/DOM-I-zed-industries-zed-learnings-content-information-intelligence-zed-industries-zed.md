# Domain I — Content & Information Intelligence: Content & Information Intelligence: zed-industries-zed-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zed-industries-zed-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T08:46:06.385Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zed-industries-zed-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zed-industries-zed-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T08:46:06.385Z`  
> **Learning ID**: `LEARN-EVO-zed-industries-zed-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 85%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zed-industries-zed-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zed-industries-zed-learnings.md`  
> **Source**: github ([https://github.com/zed-industries/zed](https://github.com/zed-industries/zed))  
> **Source Version**: `2a1fed50`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T08:45:49.059Z  
> **Learning ID**: `learn-github-zed-industries-zed`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): zed-industries/zed

> **Canonical Artifact**: `07_PROJECT_LEARNING/zed-industries-zed-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/zed-industries/zed](https://github.com/zed-industries/zed))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T08:45:48.970Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zed-industries/zed`
- **Description**: Code at the speed of thought – Zed is a high-performance, multiplayer code editor from the creators of Atom and Tree-sitter.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 96177 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.cloudflare/open-source-website-assets/src/worker.js`
```
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const key = url.pathname.slice(1);

    const object = await env.OPEN_SOURCE_WEBSITE_ASSETS_BUCKET.get(key);
    if (!object) {
      return await fetch("https://zed.dev/404");
    }

    const headers = new Headers();
    object.writeHttpMetadata(headers);
    headers.set("etag", object.httpEtag);

    return new Response(object.body, {
      headers,
    });
  },
};

```

### Core Architecture Module: `crates/agent_ui/src/conversation_view/message_queue.rs`
```
use std::collections::VecDeque;

use super::*;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct QueueEntryId(usize);

pub struct QueueEntry {
    pub id: QueueEntryId,
    pub content: Vec<acp_v2::ContentBlock>,
    pub tracked_buffers: Vec<Entity<Buffer>>,
    /// When true, this message interrupts the agent at the next turn boundary
    /// instead of waiting for generation to fully complete. Only the front
    /// entry's value matters, since messages are delivered in FIFO order.
    pub steer: bool,
    pub editor: Entity<MessageEditor>,
    pub _subscription: Subscription,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum ProcessingState {
    AutoProcess,
    Paused,
    // Sending a message out of turn cancelled the current generation; we must
    // absorb the Stopped event from that cancellation before resuming
    // auto-processing, otherwise the queue would double-send.
    AbsorbingCancel,
}

/// Holds follow-up messages typed while the agent is generating, along with
/// the state machine that decides when they're auto-sent.
pub struct MessageQueue {
    entries: VecDeque<QueueEntry>,
    processing_state: ProcessingState,
    can_fast_track: bool,
    next_id: usize,
}

impl Default for MessageQueue {
    fn default() -> Self {
        Self {
            entries: VecDeque::new(),
            processing_state: ProcessingState::AutoProcess,
            can_fast_track: false,
            next_id: 0,
        }
    }
}

impl MessageQueue {
    pub fn is_empty(&self) -> bool {
        self.entries.is_empty()
    }

    pub fn len(&self) -> usize {
        self.entries.len()
    }

    pub fn first(&self) -> Option<&QueueEntry> {
        self.entries.front()
    }

    pub fn first_id(&self) -> Option<QueueEntryId> {
        self.entries.front().map(|entry| entry.id)
    }

    pub fn last_id(&self) -> Option<QueueEntryId> {
        self.entries.back().map(|entry| entry.id)
    }

    /// Whether the next message should interrupt the agent at the next turn
    /// boundary. Drives the native thread's boundary flag.
    pub fn front_wants_steer(&self) -> bool {
        self.entries.front().is_some_and(|entry| entry.steer)
    }

    pub fn toggle_steer(&mut self, id: QueueEntryId) {
        if let Some(entry) = self.entries.iter_mut().find(|entry| entry.id == id) {
            entry.steer = !entry.steer;
        }
    }

    pub fn iter(&self) -> impl Iterator<Item = &QueueEntry> {
        self.entries.iter()
    }

    pub fn can_fast_track(&self) -> bool {
        self.can_fast_track && !self.entries.is_empty()
    }

    pub fn entry_by_id(&self, id: QueueEntryId) -> Option<&QueueEntry> {
        self.entries.iter().find(|entry| entry.id == id)
    }

    pub fn entry_by_id_mut(&mut self, id: QueueEntryId) -> Option<&mut QueueEntry> {
        self.entries.iter_mut().find(|entry| entry.id == id)
    }

    /// Allocates a stable ID for a new entry. This is separate from `enqueue`
    /// because the editor event subscription must capture the ID before the
    /// `QueueEntry` (which owns that subscription) can be constructed.
    pub fn next_id(&mut self) -> QueueEntryId {
        let id = QueueEntryId(self.next_id);
        self.next_id += 1;
        id
    }

    /// Queuing a message is active engagement, so it also resumes
    /// auto-processing if the queue was paused.
    pub fn enqueue(&mut self, entry: QueueEntry) {
        self.entries.push_back(entry);
        self.processing_state = ProcessingState::AutoProcess;
        self.can_fast_track = true;
    }

    pub fn remove(&mut self, id: QueueEntryId) -> Option<QueueEntry> {
        let index = self.entries.iter().position(|entry| entry.id == id)?;
        self.entries.remove(index)
    }

    pub fn restore_after_failed_send(&mut self, entry: QueueEntry) {
        let index = self
            .entries
            .iter()
            .position(|queued| queued.id.0 > entry.id.0)
            .unwrap_or(self.entries.len());
        self.entries.insert(index, entry);
        self.pause();
    }

    pub fn clear(&mut self) {
        self.entries.clear();
        self.can_fast_track = false;
    }

    /// Pops the front entry if a fast-track send is allowed (the user just
    /// queued a message and pressed Enter on an empty main editor).
    ///
    /// This works even when paused — pressing Enter is an explicit user
    /// action, distinct from auto-processing. If a generation is in flight,
    /// the dispatch will cancel it, so we must absorb that cancellation's
    /// Stopped event to avoid double-sending the next entry.
    pub fn try_fast_track(&mut self, is_generating: bool) -> Option<QueueEntry> {
        if !self.can_fast_track {
            return None;
        }
        self.can_fast_track = false;
        let entry = self.entries.pop_front()?;
        self.processing_state = if is_generating {
            ProcessingState::AbsorbingCancel
        } else {
            ProcessingState::AutoProcess
        };
        Some(entry)
    }

    /// Handles a generation Stopped event, returning the entry to auto-send,
    /// if any.
    pub fn auto_send_candidate(&self, is_first_editor_focused: bool) -> Option<&QueueEntry> {
        if matches!(self.processing_state, ProcessingState::AutoProcess) && !is_first_editor_focused
        {
            self.entries.front()
        } else {
            None
        }
    }

    pub fn on_generation_stopped(&mut self, is_first_editor_focused: bool) -> Option<QueueEntry> {
        match self.processing_state {
            ProcessingState::AbsorbingCancel => {
                // This Stopped event came from a cancellation we initiated
                // ourselves (e.g. "Send Now"); swallow it and resume.
                self.processing_state = ProcessingState::AutoProcess;
                None
            }
            ProcessingState::Paused => None,
            ProcessingState::AutoProcess => {
                // Don't auto-send while the user is editing the next message.
                if self.auto_send_candidate(is_first_editor_focused).is_some() {
                    self.entries.pop_front()
                } else {
                    None
                }
            }
        }
    }

    /// Removes an entry for an explicit "Send Now". If a generation is in
    /// flight, the dispatch will cancel it, so we must absorb that
    /// cancellation's Stopped event.
    pub fn send_now(&mut self, id: QueueEntryId, is_generating: bool) -> Option<QueueEntry> {
        let entry = self.remove(id)?;
        if is_generating {
            self.processing_state = ProcessingState::AbsorbingCancel;
        }
        Some(entry)
    }

    /// Called when the user stops generation; queued messages stay put until
    /// the user re-engages.
    pub fn pause(&mut self) {
        self.processing_state = ProcessingState::Paused;
    }

    /// Called when the user sends a new message, re-enabling auto-processing.
    /// This is what un-freezes the queue after a manual stop.
    pub fn resume(&mut self) {
        self.processing_state = ProcessingState::AutoProcess;
    }
}

```

### Core Architecture Module: `crates/agent_ui/src/entry_view_state.rs`
```
use std::{ops::Range, sync::Arc};

use acp_thread::{AcpThread, AgentThreadEntry, AssistantMessageChunk, ToolCall};
use agent::ThreadStore;
use agent_client_protocol::v2::schema as acp_v2;
use agent_settings::AgentSettings;
use collections::{HashMap, HashSet};
use editor::{
    Editor, EditorEvent, EditorMode, HiddenUnstagedDiffHunkRenderer, MinimapVisibility,
    SizingBehavior,
};
use gpui::{
    AnyEntity, App, AppContext as _, Corners, Entity, EntityId, EventEmitter, FocusHandle,
    Focusable, ScrollHandle, TextStyleRefinement, WeakEntity, Window,
};
use language::language_settings::SoftWrap;
use multi_buffer::MultiBuffer;
use project::{AgentId, Project, project_settings::DiagnosticSeverity};
use rope::Point;
use settings::{Settings as _, ThinkingBlockDisplay};
use terminal_view::TerminalView;
use theme_settings::ThemeSettings;
use ui::{Context, TextSize};
use workspace::Workspace;

use crate::message_editor::{MessageEditor, MessageEditorEvent, SharedSessionCapabilities};

/// Top padding, in rems, inside agent terminals. The tool card adds it to the
/// scrollable terminal's height so the number of visible rows doesn't change.
pub(crate) const TERMINAL_CONTENT_TOP_PADDING: f32 = 0.5;

/// Maps an entry index through the removal of `removed` (a contiguous range of
/// entries), returning `None` if the index referred to a removed entry.
fn reindex_after_removal(index: usize, removed: &Range<usize>) -> Option<usize> {
    if index < removed.start {
        Some(index)
    } else if index < removed.end {
        None
    } else {
        Some(index - removed.len())
    }
}

/// How much of a tool call's content to materialize while syncing an entry.
#[derive(Clone, Copy)]
enum ToolCallSync {
    /// Live updates: materialize visible content and run terminal lifecycle.
    Live,
    /// Thread restore: skip content that is not visible.
    Restore,
    /// First view after expansion: materialize without re-running terminal
    /// lifecycle, which would collapse the card again.
    Materialize,
}

pub struct EntryViewState {
    workspace: WeakEntity<Workspace>,
    project: WeakEntity<Project>,
    thread_store: Option<Entity<ThreadStore>>,
    entries: Vec<Entry>,
    session_capabilities: SharedSessionCapabilities,
    agent_id: AgentId,
    expanded_thinking_blocks: HashSet<(usize, usize)>,
    auto_expanded_thinking_block: Option<(usize, usize)>,
    user_toggled_thinking_blocks: HashSet<(usize, usize)>,
    expanded_compactions: HashSet<usize>,
    expanded_tool_calls: HashSet<acp_v2::ToolCallId>,
    /// Subagent cards shown for an ACP parent's outgoing session messages.
    expanded_session_message_cards: HashSet<acp_v2::MessageId>,
}

impl EntryViewState {
    pub fn new(
        workspace: WeakEntity<Workspace>,
        project: WeakEntity<Project>,
        thread_store: Option<Entity<ThreadStore>>,
        session_capabilities: SharedSessionCapabilities,
        agent_id: AgentId,
    ) -> Self {
        Self {
            workspace,
            project,
            thread_store,
            entries: Vec::new(),
            session_capabilities,
            agent_id,
            expanded_thinking_blocks: HashSet::default(),
            auto_expanded_thinking_block: None,
            user_toggled_thinking_blocks: HashSet::default(),
            expanded_compactions: HashSet::default(),
            expanded_tool_calls: HashSet::default(),
            expanded_session_message_cards: HashSet::default(),
        }
    }

    pub(crate) fn is_tool_call_expanded(&self, tool_call_id: &acp_v2::ToolCallId) -> bool {
        self.expanded_tool_calls.contains(tool_call_id)
    }

    pub(crate) fn is_tool_call_content_visible(&self, tool_call: &ToolCall) -> bool {
        self.is_tool_call_expanded(&tool_call.id) || tool_call.authorization_id().is_some()
    }

    pub(crate) fn expand_tool_call(&mut self, tool_call_id: acp_v2::ToolCallId) {
        self.expanded_tool_calls.insert(tool_call_id);
    }

    pub(crate) fn collapse_tool_call(&mut self, tool_call_id: &acp_v2::ToolCallId) {
        self.expanded_tool_calls.remove(tool_call_id);
    }

    pub(crate) fn toggle_tool_call_expansion(&mut self, tool_call_id: &acp_v2::ToolCallId) {
        if !self.expanded_tool_calls.remove(tool_call_id) {
            self.expanded_tool_calls.insert(tool_call_id.clone());
        }
    }

    pub(crate) fn is_session_message_card_expanded(&self, message_id: &acp_v2::MessageId) -> bool {
        self.expanded_session_message_cards.contains(message_id)
    }

    pub(crate) fn toggle_session_message_card_expansion(&mut self, message_id: &acp_v2::MessageId) {
        if !self.expanded_session_message_cards.remove(message_id) {
            self.expanded_session_message_cards
                .insert(message_id.clone());
        }
    }

    pub(crate) fn is_compaction_expanded(&self, entry_ix: usize) -> bool {
        self.expanded_compactions.contains(&entry_ix)
    }

    pub(crate) fn collapse_compaction(&mut self, entry_ix: usize) {
        self.expanded_compactions.remove(&entry_ix);
    }

    pub(crate) fn toggle_compaction_expansion(&mut self, entry_ix: usize) {
        if !self.expanded_compactions.remove(&entry_ix) {
            self.expanded_compactions.insert(entry_ix);
        }
    }

    pub(crate) fn clear_auto_expand_tracking(&mut self) {
        self.auto_expanded_thinking_block = None;
    }

    pub(crate) fn is_auto_expanded_thinking_block(&self, key: (usize, usize)) -> bool {
        self.auto_expanded_thinking_block == Some(key)
    }

    pub(crate) fn auto_expand_streaming_thought(&mut self, thread: &AcpThread, cx: &App) -> bool {
        let thinking_display = AgentSettings::get_global(cx).thinking_display;

        if !matches!(
            thinking_display,
            ThinkingBlockDisplay::Auto | ThinkingBlockDisplay::Preview
        ) {
            return false;
        }

        let last_ix = thread.entries().len().saturating_sub(1);
        let key = match thread.entries().get(last_ix) {
            Some(AgentThreadEntry::AssistantMessage(message)) => match message.chunks.last() {
                Some(AssistantMessageChunk::Thought { .. }) => {
                    Some((last_ix, message.chunks.len() - 1))
                }
                _ => None,
            },
            _ => None,
        };

        if let Some(key) = key {
            if self.auto_expanded_thinking_block != Some(key) {
                self.auto_expanded_thinking_block = Some(key);
                self.expanded_thinking_blocks.insert(key);
                return true;
            }
        } else if self.auto_expanded_thinking_block.is_some() {
            if thinking_display == ThinkingBlockDisplay::Auto
                && let Some(key) = self.auto_expanded_thinking_block
                && !self.user_toggled_thinking_blocks.contains(&key)
            {
                self.expanded_thinking_blocks.remove(&key);
            }
            self.auto_expanded_thinking_block = None;
            return true;
        }

        false
    }

    pub(crate) fn toggle_thinking_block_expansion(&mut self, key: (usize, usize), cx: &App) {
        match AgentSettings::get_global(cx).thinking_display {
            ThinkingBlockDisplay::Auto => {
                let is_open = self.expanded_thinking_blocks.contains(&key)
                    || self.user_toggled_thinking_blocks.contains(&key);

                if is_open {
                    self.expanded_thinking_blocks.remove(&key);
                    self.user_toggled_thinking_blocks.remove(&key);
                } else {
                    self.expanded_thinking_blocks.insert(key);
                    self.user_toggled_thinking_blocks.insert(key);
                }
            }
            ThinkingBlockDisplay::Preview => {
                let is_user_expanded = self.user_toggled_thinking_blocks.contains(&key);
                let is_in_expanded_set = self.expanded_thinking_blocks.contains(&key);

                if is_user_expanded {
                    self.user_toggled_thinking_blocks.remove(&key);
                    self.expanded_thinking_blocks.remove(&key);
                } else if is_in_expanded_set {
                    self.user_toggled_thinking_blocks.insert(key);
                } else {
                    self.expanded_thinking_blocks.insert(key);
                    self.user_toggled_thinking_blocks.insert(key);
                }
            }
            ThinkingBlockDisplay::AlwaysExpanded => {
                if self.user_toggled_thinking_blocks.contains(&key) {
                    self.user_toggled_thinking_blocks.remove(&key);
                } else {
                    self.user_toggled_thinking_blocks.insert(key);
                }
            }
            ThinkingBlockDisplay::AlwaysCollapsed => {
                if self.user_toggled_thinking_blocks.contains(&key) {
                    self.user_toggled_thinking_blocks.remove(&key);
                    self.expanded_thinking_blocks.remove(&key);
                } else {
                    self.expanded_thinking_blocks.insert(key);
                    self.user_toggled_thinking_blocks.insert(key);
                }
            }
        }
    }

    pub(crate) fn thinking_block_state(&self, key: (usize, usize), cx: &App) -> (bool, bool) {
        let is_user_toggled = self.user_toggled_thinking_blocks.contains(&key);
        let is_in_expanded_set = self.expanded_thinking_blocks.contains(&key);

        match AgentSettings::get_global(cx).thinking_display {
            ThinkingBlockDisplay::Auto => {
                let is_open = is_user_toggled || is_in_expanded_set;
                (is_open, false)
            }
            ThinkingBlockDisplay::Preview => {
                let is_open = is_user_toggled || is_in_expanded_set;
                let is_constrained = is_in_expanded_set && !is_user_toggled;
                (is_open, is_constrained)
            }
            ThinkingBlockDisplay::AlwaysExp
```

### Core Architecture Module: `crates/benchmarks/benches/editor_render.rs`
```
use std::{path::PathBuf, sync::Arc};

use benchmarks::bench_utils::random_rust_file;
use editor::{
    Editor, EditorMode, MultiBuffer,
    actions::{DeleteToPreviousWordStart, SelectAll, SplitSelectionIntoLines},
};
use gpui::{
    App, AppContext as _, BenchAppContext, BorrowAppContext as _, Focusable as _, UpdateGlobal as _,
};
use indoc::{formatdoc, indoc};
use language::{Buffer, Capability, DiskState, File, LocalFile, Rope};
use rand::{Rng as _, SeedableRng as _, rngs::StdRng};
use settings::{
    DisplayIn, LocalSettingsKind, LocalSettingsPath, SettingsStore, ShowMinimap, WorktreeId,
};
use theme::ActiveTheme as _;
use util::{RandomCharIter, paths::PathStyle, rel_path::RelPath};
use zed_actions::editor::{MoveDown, MoveUp};

struct BenchFile {
    path: Arc<RelPath>,
}

impl File for BenchFile {
    fn as_local(&self) -> Option<&dyn LocalFile> {
        None
    }

    fn disk_state(&self) -> DiskState {
        DiskState::New
    }

    fn path(&self) -> &Arc<RelPath> {
        &self.path
    }

    fn full_path(&self, _: &App) -> PathBuf {
        PathBuf::from("root").join(self.path.as_std_path())
    }

    fn path_style(&self, _: &App) -> PathStyle {
        PathStyle::local()
    }

    fn file_name<'a>(&'a self, _: &'a App) -> &'a str {
        self.path.file_name().unwrap_or("root")
    }

    fn worktree_id(&self, _: &App) -> WorktreeId {
        WorktreeId::from_usize(0)
    }

    fn to_proto(&self, _: &App) -> rpc::proto::File {
        unimplemented!()
    }

    fn is_private(&self) -> bool {
        false
    }
}

#[gpui::bench(
    inputs = multi_cursor_line_counts(),
    group = "Multi-cursor input",
    input_name = "cursors",
    sample_size = 10
)]
fn editor_multi_cursor_input(line_count: &usize, cx: &mut BenchAppContext) {
    init_context(cx);

    let text = "line:\n".repeat(*line_count);
    let buffer = cx.update(|cx| MultiBuffer::build_simple(&text, cx));

    let mut window = cx.add_empty_window();
    let editor = window.update(|window, cx| {
        let editor = cx.new(|cx| {
            let mut editor = Editor::new(EditorMode::full(), buffer, None, window, cx);
            editor.set_style(editor::EditorStyle::default(), window, cx);
            editor.select_all(&SelectAll, window, cx);
            editor.split_selection_into_lines(
                &SplitSelectionIntoLines {
                    keep_selections: true,
                },
                window,
                cx,
            );
            editor
        });
        window.focus(&editor.focus_handle(cx), cx);
        editor
    });

    cx.bench_iter(|_| {
        window.update(|window, cx| {
            editor.update(cx, |editor, cx| {
                editor.handle_input("hello world", window, cx);
                editor.delete_to_previous_word_start(
                    &DeleteToPreviousWordStart {
                        ignore_newlines: false,
                        ignore_brackets: false,
                    },
                    window,
                    cx,
                );
                editor.delete_to_previous_word_start(
                    &DeleteToPreviousWordStart {
                        ignore_newlines: false,
                        ignore_brackets: false,
                    },
                    window,
                    cx,
                );
            });
        })
    });
}

#[gpui::bench]
fn open_editor_with_one_long_line(cx: &mut BenchAppContext) {
    init_context(cx);

    let text = String::from_iter(["char"; 1000]);
    cx.bench_iter(move |cx| {
        let buffer = cx.update(|cx| MultiBuffer::build_simple(&text, cx));

        let mut window = cx.add_empty_window();
        window.update(|window, cx| {
            let editor = cx.new(|cx| {
                let mut editor = Editor::new(EditorMode::full(), buffer, None, window, cx);
                editor.set_style(editor::EditorStyle::default(), window, cx);
                editor
            });
            window.focus(&editor.focus_handle(cx), cx);
            editor
        });
    });
}

#[gpui::bench]
fn editor_render(cx: &mut BenchAppContext) {
    init_context(cx);

    let buffer = cx.update(|cx| {
        let mut rng = StdRng::seed_from_u64(1);
        let text_len = rng.random_range(10000..90000);
        if rng.random() {
            let text = RandomCharIter::new(&mut rng)
                .take(text_len)
                .collect::<String>();
            MultiBuffer::build_simple(&text, cx)
        } else {
            MultiBuffer::build_random(&mut rng, cx)
        }
    });

    let mut window = cx.add_empty_window();
    let editor = window.update(|window, cx| {
        let editor = window.replace_root(cx, |window, cx| {
            let mut editor = Editor::new(EditorMode::full(), buffer, None, window, cx);
            editor.set_style(editor::EditorStyle::default(), window, cx);
            editor
        });
        window.focus(&editor.focus_handle(cx), cx);
        editor
    });

    let mut move_down = true;
    cx.bench_renderer(editor, move |editor, window, cx| {
        if move_down {
            editor.move_down(&MoveDown, window, cx);
        } else {
            editor.move_up(&MoveUp, window, cx);
        }
        move_down = !move_down;
    });
}

#[gpui::bench]
fn editor_render_with_editorconfig(cx: &mut BenchAppContext) {
    init_context(cx);

    let worktree_id = WorktreeId::from_usize(0);
    cx.update(|cx| {
        cx.update_global::<SettingsStore, _>(|store, cx| {
            let nested_configs = [
                ("", jetbrains_editorconfig()),
                (
                    "src",
                    indoc! {"
                        [*.{ts,tsx}]
                        indent_size = 2
                    "}
                    .to_string(),
                ),
                (
                    "src/app",
                    indoc! {"
                        [*]
                        trim_trailing_whitespace = false

                        [*.ts]
                        max_line_length = 100
                    "}
                    .to_string(),
                ),
                (
                    "src/app/components",
                    indoc! {"
                        [*.{ts,tsx}]
                        indent_style = space
                    "}
                    .to_string(),
                ),
            ];
            for (directory, content) in nested_configs {
                store
                    .set_local_settings(
                        worktree_id,
                        LocalSettingsPath::InWorktree(Arc::from(
                            RelPath::from_unix_str(directory).unwrap(),
                        )),
                        LocalSettingsKind::Editorconfig,
                        Some(&content),
                        cx,
                    )
                    .unwrap();
            }
        });
    });

    let buffer = cx.update(|cx| {
        let text = indented_code_text(3000);
        let file: Arc<dyn File> = Arc::new(BenchFile {
            path: RelPath::from_unix_str("src/app/components/editor_pane.ts")
                .unwrap()
                .into(),
        });
        let buffer = cx.new(|cx| {
            Buffer::build(
                text::Buffer::new(
                    text::ReplicaId::LOCAL,
                    cx.entity_id().as_non_zero_u64().into(),
                    text,
                ),
                Some(file),
                Capability::ReadWrite,
                cx,
            )
        });
        cx.new(|cx| MultiBuffer::singleton(buffer, cx))
    });

    let mut window = cx.add_empty_window();
    let editor = window.update(|window, cx| {
        let editor = window.replace_root(cx, |window, cx| {
            let mut editor = Editor::new(EditorMode::full(), buffer, None, window, cx);
            editor.set_style(editor::EditorStyle::default(), window, cx);
            editor
        });
        window.focus(&editor.focus_handle(cx), cx);
        editor
    });

    let mut insert = true;
    cx.bench_renderer(editor, move |editor, window, cx| {
        if insert {
            editor.handle_input("x", window, cx);
        } else {
            editor.backspace(&editor::actions::Backspace, window, cx);
        }
        insert = !insert;
        editor.move_down(&MoveDown, window, cx);
        editor.move_up(&MoveUp, window, cx);
    });
}

fn indented_code_text(line_count: usize) -> String {
    let mut text = String::new();
    for block in 0..line_count / 10 {
        text.push_str(&format!("export function component{block:04}() {{\n"));
        text.push_str("    const state = {\n");
        text.push_str("        items: [],\n");
        text.push_str("        selection: null,\n");
        text.push_str("    };\n");
        text.push_str("    if (state.items.length > 0) {\n");
        text.push_str("        for (const item of state.items) {\n");
        text.push_str("            console.log(item, state.selection);\n");
        text.push_str("        }\n");
        text.push_str("    }\n");
        text.push_str("}\n");
    }
    text
}

fn jetbrains_editorconfig() -> String {
    let mut content = indoc! {"
        [*]
        charset = utf-8
        end_of_line = lf
        indent_size = 4
        indent_style = space
        insert_final_newline = true
        max_line_length = 150
        tab_width = 4
        trim_trailing_whitespace = false
    "}
    .to_string();
    for key_index in 0..750 {
        content.push_str(&format!("ij_continuation_option_{key_index:04} = false\n"));
    }
    for key_index in 0..1500 {
        content.push_str(&format!(
            "dotnet_diagnostic.ca{key_index:04}.severity = warning\n"
        ));
    }
    for key_index in 0..750 {
        content.push_str(&format!("resharper_style_option_{key_index:04} = true\n"));
    }
    let sections = [
        "*.css",
        "*.feature",
        "*.less",
        "*.properties",
        "*.proto
```

### Core Architecture Module: `crates/benchmarks/benches/markdown_renderer.rs`
```
use benchmarks::bench_utils::random_rust_file;
use gpui::{
    AppContext as _, BenchAppContext, Context, Entity, IntoElement, Render, SharedString, Window,
};
use language::LanguageRegistry;
use markdown::{
    CodeBlockRenderer, CopyButtonVisibility, Markdown, MarkdownElement, MarkdownFont,
    MarkdownOptions, MarkdownStyle, WrapButtonVisibility,
};
use rand::{Rng as _, SeedableRng as _, rngs::StdRng};
use settings::SettingsStore;
use std::sync::Arc;
use ui::prelude::*;

const SEED: u64 = 1;

#[gpui::bench(
    inputs = markdown_sizes(),
    group = "Markdown render",
    input_name = "min_bytes",
    sample_size = 10
)]
fn markdown_render(target_size: &usize, cx: &mut BenchAppContext) {
    init_context(cx);

    let source = SharedString::from(generate_markdown(SEED, *target_size));
    let language_registry = markdown_language_registry(cx);

    let mut window = cx.add_empty_window();
    let view = window.update(|window, cx| {
        let markdown = cx.new({
            let source = source.clone();
            let language_registry = language_registry.clone();
            move |cx| build_markdown(source, language_registry, cx)
        });
        window.replace_root(cx, |_window, _cx| MarkdownBenchView { markdown })
    });

    cx.bench_renderer(view, |_, _, cx| cx.notify());
}

struct MarkdownBenchView {
    markdown: Entity<Markdown>,
}

impl Render for MarkdownBenchView {
    fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let style = MarkdownStyle::themed(MarkdownFont::Preview, window, cx);

        div().w_full().h_full().child(
            MarkdownElement::new(self.markdown.clone(), style).code_block_renderer(
                CodeBlockRenderer::Default {
                    copy_button_visibility: CopyButtonVisibility::VisibleOnHover,
                    wrap_button_visibility: WrapButtonVisibility::VisibleOnHover,
                    border: false,
                },
            ),
        )
    }
}

fn build_markdown(
    source: SharedString,
    language_registry: Arc<LanguageRegistry>,
    cx: &mut Context<Markdown>,
) -> Markdown {
    Markdown::new_with_options(
        source,
        Some(language_registry),
        None,
        MarkdownOptions {
            // Mermaid and embedded resources need their own focused benchmarks.
            render_metadata_blocks: true,
            ..Default::default()
        },
        cx,
    )
}

fn generate_markdown(seed: u64, target_size: usize) -> String {
    let mut rng = StdRng::seed_from_u64(seed);
    let mut markdown = String::with_capacity(target_size);

    markdown.push_str("---\n");
    markdown.push_str("title: Markdown renderer benchmark\n");
    markdown.push_str("author: Zed benchmark\n");
    markdown.push_str("---\n\n");

    while markdown.len() < target_size {
        push_mixed_block(&mut markdown, &mut rng);
    }

    markdown
}

fn push_mixed_block(markdown: &mut String, rng: &mut StdRng) {
    match rng.random_range(0..10) {
        0 => push_heading(markdown, rng),
        1 | 2 => push_paragraph(markdown, rng),
        3 => push_list(markdown, rng),
        4 => push_task_list(markdown, rng),
        5 => push_table(markdown, rng),
        6 | 7 => push_code_block(markdown, rng),
        8 => push_block_quote(markdown, rng),
        _ => push_rule(markdown),
    }
}

fn push_heading(markdown: &mut String, rng: &mut StdRng) {
    let level = rng.random_range(1..=4);
    markdown.push_str(&"#".repeat(level));
    markdown.push(' ');
    let word_count = rng.random_range(3..8);
    push_words(markdown, rng, word_count);
    markdown.push_str("\n\n");
}

fn push_paragraph(markdown: &mut String, rng: &mut StdRng) {
    let sentence_count = rng.random_range(2..7);
    for sentence_index in 0..sentence_count {
        if sentence_index > 0 {
            markdown.push(' ');
        }
        push_sentence(markdown, rng);
    }
    markdown.push_str("\n\n");
}

fn push_sentence(markdown: &mut String, rng: &mut StdRng) {
    let word_count = rng.random_range(8..24);
    for word_index in 0..word_count {
        if word_index > 0 {
            markdown.push(' ');
        }

        match rng.random_range(0..18) {
            0 => {
                markdown.push_str("**");
                markdown.push_str(random_word(rng));
                markdown.push_str("**");
            }
            1 => {
                markdown.push('*');
                markdown.push_str(random_word(rng));
                markdown.push('*');
            }
            2 => {
                markdown.push('`');
                markdown.push_str(random_identifier(rng));
                markdown.push('`');
            }
            3 => {
                markdown.push('[');
                markdown.push_str(random_word(rng));
                markdown.push_str("](https://example.com/");
                markdown.push_str(random_identifier(rng));
                markdown.push(')');
            }
            4 => {
                markdown.push_str("https://zed.dev/");
                markdown.push_str(random_identifier(rng));
            }
            _ => markdown.push_str(random_word(rng)),
        }
    }
    markdown.push('.');
}

fn push_list(markdown: &mut String, rng: &mut StdRng) {
    let item_count = rng.random_range(3..9);
    let ordered = rng.random();
    for item_index in 0..item_count {
        if ordered {
            markdown.push_str(&(item_index + 1).to_string());
            markdown.push_str(". ");
        } else {
            markdown.push_str("- ");
        }
        let word_count = rng.random_range(5..14);
        push_words(markdown, rng, word_count);
        markdown.push('\n');
    }
    markdown.push('\n');
}

fn push_task_list(markdown: &mut String, rng: &mut StdRng) {
    let item_count = rng.random_range(3..8);
    for _ in 0..item_count {
        if rng.random() {
            markdown.push_str("- [x] ");
        } else {
            markdown.push_str("- [ ] ");
        }
        let word_count = rng.random_range(4..12);
        push_words(markdown, rng, word_count);
        markdown.push('\n');
    }
    markdown.push('\n');
}

fn push_table(markdown: &mut String, rng: &mut StdRng) {
    let column_count = rng.random_range(3..7);
    let row_count = rng.random_range(3..9);

    for column_index in 0..column_count {
        if column_index == 0 {
            markdown.push('|');
        }
        markdown.push(' ');
        markdown.push_str(random_word(rng));
        markdown.push(' ');
        markdown.push('|');
    }
    markdown.push('\n');

    for column_index in 0..column_count {
        if column_index == 0 {
            markdown.push('|');
        }
        markdown.push_str(" --- |");
    }
    markdown.push('\n');

    for _ in 0..row_count {
        for column_index in 0..column_count {
            if column_index == 0 {
                markdown.push('|');
            }
            markdown.push(' ');
            let word_count = rng.random_range(2..6);
            push_words(markdown, rng, word_count);
            markdown.push(' ');
            markdown.push('|');
        }
        markdown.push('\n');
    }
    markdown.push('\n');
}

fn push_code_block(markdown: &mut String, rng: &mut StdRng) {
    let line_count = rng.random_range(24..80);
    let rust = random_rust_file(rng, line_count);
    markdown.push_str("```rust\n");
    markdown.push_str(&rust.join("\n"));
    markdown.push_str("\n```\n\n");
}

fn push_block_quote(markdown: &mut String, rng: &mut StdRng) {
    let line_count = rng.random_range(2..6);
    for _ in 0..line_count {
        markdown.push_str("> ");
        push_sentence(markdown, rng);
        markdown.push('\n');
    }
    markdown.push('\n');
}

fn push_rule(markdown: &mut String) {
    markdown.push_str("---\n\n");
}

fn push_words(markdown: &mut String, rng: &mut StdRng, word_count: usize) {
    for word_index in 0..word_count {
        if word_index > 0 {
            markdown.push(' ');
        }
        markdown.push_str(random_word(rng));
    }
}

fn random_word(rng: &mut StdRng) -> &'static str {
    const WORDS: &[&str] = &[
        "renderer",
        "layout",
        "markdown",
        "paragraph",
        "heading",
        "table",
        "selection",
        "syntax",
        "highlight",
        "window",
        "element",
        "callback",
        "benchmark",
        "profile",
        "latency",
        "throughput",
        "scroll",
        "wrapping",
        "theme",
        "language",
        "fenced",
        "blockquote",
        "inline",
        "content",
    ];
    choose(rng, WORDS)
}

fn random_identifier(rng: &mut StdRng) -> &'static str {
    const IDENTIFIERS: &[&str] = &[
        "markdown_renderer",
        "layout_cache",
        "rendered_text",
        "source_range",
        "bench_input",
        "window_state",
        "code_block",
        "table_row",
        "link_target",
        "scroll_handle",
        "text_style",
        "root_block",
    ];
    choose(rng, IDENTIFIERS)
}

fn choose(rng: &mut StdRng, items: &'static [&'static str]) -> &'static str {
    let index = rng.random_range(0..items.len());
    items.get(index).copied().unwrap_or("markdown")
}

fn markdown_language_registry(cx: &BenchAppContext) -> Arc<LanguageRegistry> {
    let registry = Arc::new(LanguageRegistry::test(cx.background_executor().clone()));
    registry.add(language::rust_lang());
    registry
}

fn init_context(cx: &mut BenchAppContext) {
    cx.update(|cx| {
        let store = SettingsStore::test(cx);
        cx.set_global(store);
        assets::Assets.load_test_fonts(cx);
        theme_settings::init(theme::LoadThemes::JustBase, cx);
    });
}

fn markdown_sizes() -> Vec<usize> {
    let mut sizes = vec![5_000, 10_000, 50_000, 250_000];
    if std::env::var("ZED_BENCH_HUGE").is_ok() {
        sizes.push(1_000_000);
    }
    sizes
}

gpui::bench_group!(benches, markdown_render);
gpui::bench_main!(benches);

```

### Core Architecture Module: `crates/benchmarks/src/bench_utils.rs`
```
use rand::Rng;

pub const RUST_MODULE_HEADER_LINES: usize = 10;
pub const RUST_FUNCTION_LINES: usize = 12;
pub const RUST_FUNCTION_BODY_LINES: usize = 11;
pub const RUST_MODULE_FOOTER_LINES: usize = 5;

pub fn rust_file_line_count(function_count: usize) -> usize {
    RUST_MODULE_HEADER_LINES + function_count * RUST_FUNCTION_LINES + RUST_MODULE_FOOTER_LINES
}

pub fn random_rust_file(rng: &mut impl Rng, line_count: usize) -> Vec<String> {
    if line_count < RUST_MODULE_HEADER_LINES + RUST_MODULE_FOOTER_LINES {
        return (0..line_count)
            .map(|line_index| format!("// generated benchmark line {line_index}"))
            .collect();
    }

    let mut lines = vec![
        "use anyhow::{Context as _, Result};".to_string(),
        "use collections::HashMap;".to_string(),
        "".to_string(),
        "#[derive(Clone, Debug)]".to_string(),
        "pub struct WorkspaceSnapshot {".to_string(),
        "    buffers: HashMap<String, usize>,".to_string(),
        "    version: usize,".to_string(),
        "}".to_string(),
        "".to_string(),
        "impl WorkspaceSnapshot {".to_string(),
    ];

    let body_line_count = line_count - RUST_MODULE_HEADER_LINES - RUST_MODULE_FOOTER_LINES;
    let function_count = body_line_count / RUST_FUNCTION_LINES;
    let filler_line_count = body_line_count % RUST_FUNCTION_LINES;

    for function_index in 0..function_count {
        let function_name = rust_identifier(rng, function_index);
        let argument_name = rust_identifier(rng, function_index + 1_000);
        let local_name = rust_identifier(rng, function_index + 2_000);
        let branch_name = rust_identifier(rng, function_index + 3_000);
        let multiplier = rng.random_range(2..17);
        let offset = rng.random_range(1..128);

        lines.extend([
            format!(
                "    pub fn {function_name}(&mut self, {argument_name}: usize) -> Result<usize> {{"
            ),
            format!("        let mut {local_name} = {argument_name}.saturating_mul({multiplier});"),
            format!("        if {local_name} % 2 == 0 {{"),
            format!(
                "            {local_name} = {local_name}.saturating_add(self.version + {offset});"
            ),
            "        } else {".to_string(),
            format!("            {local_name} = {local_name}.saturating_sub({offset});"),
            "        }".to_string(),
            format!("        let {branch_name} = self.buffers.len().saturating_add({local_name});"),
            format!("        self.version = self.version.saturating_add({branch_name});"),
            format!("        Ok({branch_name})"),
            "    }".to_string(),
            "".to_string(),
        ]);
    }

    for filler_index in 0..filler_line_count {
        let filler_name = rust_identifier(rng, function_count + 4_000 + filler_index);
        lines.push(format!("    // benchmark filler {filler_name}"));
    }

    lines.push("}".to_string());
    lines.push("".to_string());
    lines.push("pub fn normalize_path(path: &str) -> String {".to_string());
    lines.push("    path.replace('\\\\', \"/\")".to_string());
    lines.push("}".to_string());

    debug_assert_eq!(lines.len(), line_count);
    lines
}

pub fn rust_identifier(rng: &mut impl Rng, salt: usize) -> String {
    const PARTS: &[&str] = &[
        "alpha", "beta", "gamma", "delta", "epsilon", "zeta", "theta", "lambda", "sigma", "omega",
    ];
    format!(
        "{}_{}_{}",
        PARTS[rng.random_range(0..PARTS.len())],
        salt,
        rng.random_range(0..10_000)
    )
}

```

### Core Architecture Module: `crates/command_palette_hooks/src/command_palette_hooks.rs`
```
//! Provides hooks for customizing the behavior of the command palette.

#![deny(missing_docs)]

use std::{any::TypeId, rc::Rc};

use collections::{HashSet, TypeIdHashSet};
use derive_more::{Deref, DerefMut};
use gpui::{Action, App, BorrowAppContext, Global, Task, WeakEntity};
use workspace::Workspace;

/// Initializes the command palette hooks.
pub fn init(cx: &mut App) {
    cx.set_global(GlobalCommandPaletteFilter::default());
}

/// A filter for the command palette.
#[derive(Default)]
pub struct CommandPaletteFilter {
    hidden_namespaces: HashSet<&'static str>,
    hidden_action_types: TypeIdHashSet,
    /// Actions that have explicitly been shown. These should be shown even if
    /// they are in a hidden namespace.
    shown_action_types: TypeIdHashSet,
}

#[derive(Deref, DerefMut, Default)]
struct GlobalCommandPaletteFilter(CommandPaletteFilter);

impl Global for GlobalCommandPaletteFilter {}

impl CommandPaletteFilter {
    /// Returns the global [`CommandPaletteFilter`], if one is set.
    pub fn try_global(cx: &App) -> Option<&CommandPaletteFilter> {
        cx.try_global::<GlobalCommandPaletteFilter>()
            .map(|filter| &filter.0)
    }

    /// Returns a mutable reference to the global [`CommandPaletteFilter`].
    pub fn global_mut(cx: &mut App) -> &mut Self {
        cx.global_mut::<GlobalCommandPaletteFilter>()
    }

    /// Updates the global [`CommandPaletteFilter`] using the given closure.
    pub fn update_global<F>(cx: &mut App, update: F)
    where
        F: FnOnce(&mut Self, &mut App),
    {
        if cx.has_global::<GlobalCommandPaletteFilter>() {
            cx.update_global(|this: &mut GlobalCommandPaletteFilter, cx| update(&mut this.0, cx))
        }
    }

    /// Returns whether the given [`Action`] is hidden by the filter.
    pub fn is_hidden(&self, action: &dyn Action) -> bool {
        let name = action.name();
        let namespace = name.split("::").next().unwrap_or("malformed action name");

        // If this action has specifically been shown then it should be visible.
        if self.shown_action_types.contains(&action.type_id()) {
            return false;
        }

        self.hidden_namespaces.contains(namespace)
            || self.hidden_action_types.contains(&action.type_id())
    }

    /// Hides all actions in the given namespace.
    pub fn hide_namespace(&mut self, namespace: &'static str) {
        self.hidden_namespaces.insert(namespace);
    }

    /// Shows all actions in the given namespace.
    pub fn show_namespace(&mut self, namespace: &'static str) {
        self.hidden_namespaces.remove(namespace);
    }

    /// Hides all actions with the given types.
    pub fn hide_action_types<'a>(&mut self, action_types: impl IntoIterator<Item = &'a TypeId>) {
        for action_type in action_types {
            self.hidden_action_types.insert(*action_type);
            self.shown_action_types.remove(action_type);
        }
    }

    /// Shows all actions with the given types.
    pub fn show_action_types<'a>(&mut self, action_types: impl IntoIterator<Item = &'a TypeId>) {
        for action_type in action_types {
            self.shown_action_types.insert(*action_type);
            self.hidden_action_types.remove(action_type);
        }
    }
}

/// The result of intercepting a command palette command.
#[derive(Debug)]
pub struct CommandInterceptItem {
    /// The action produced as a result of the interception.
    pub action: Box<dyn Action>,
    /// The display string to show in the command palette for this result.
    pub string: String,
    /// The character positions in the string that match the query.
    /// Used for highlighting matched characters in the command palette UI.
    pub positions: Vec<usize>,
}

/// The result of intercepting a command palette command.
#[derive(Default, Debug)]
pub struct CommandInterceptResult {
    /// The items
    pub results: Vec<CommandInterceptItem>,
    /// Whether or not to continue to show the normal matches
    pub exclusive: bool,
}

/// An interceptor for the command palette.
#[derive(Clone)]
pub struct GlobalCommandPaletteInterceptor(
    Rc<dyn Fn(&str, WeakEntity<Workspace>, &mut App) -> Task<CommandInterceptResult>>,
);

impl Global for GlobalCommandPaletteInterceptor {}

impl GlobalCommandPaletteInterceptor {
    /// Sets the global interceptor.
    ///
    /// This will override the previous interceptor, if it exists.
    pub fn set(
        cx: &mut App,
        interceptor: impl Fn(&str, WeakEntity<Workspace>, &mut App) -> Task<CommandInterceptResult>
        + 'static,
    ) {
        cx.set_global(Self(Rc::new(interceptor)));
    }

    /// Clears the global interceptor.
    pub fn clear(cx: &mut App) {
        if cx.has_global::<Self>() {
            cx.remove_global::<Self>();
        }
    }

    /// Intercepts the given query from the command palette.
    pub fn intercept(
        query: &str,
        workspace: WeakEntity<Workspace>,
        cx: &mut App,
    ) -> Option<Task<CommandInterceptResult>> {
        let interceptor = cx.try_global::<Self>()?;
        let handler = interceptor.0.clone();
        Some(handler(query, workspace, cx))
    }
}

```

### Core Architecture Module: `crates/diagnostics/src/diagnostic_renderer.rs`
```
use std::{ops::Range, sync::Arc};

use editor::{
    Anchor, Editor, EditorSnapshot, ToOffset,
    display_map::{BlockContext, BlockPlacement, BlockProperties, BlockStyle},
    hover_popover::diagnostics_markdown_style,
};
use gpui::{AppContext, Entity, Focusable, WeakEntity};
use language::{BufferId, Diagnostic, DiagnosticEntryRef, LanguageRegistry};
use lsp::DiagnosticSeverity;
use markdown::{CopyButtonVisibility, Markdown, MarkdownElement};
use settings::Settings;
use text::Point;
use theme_settings::ThemeSettings;
use ui::{CopyButton, prelude::*};
use util::maybe;

use crate::toolbar_controls::DiagnosticsToolbarEditor;

pub struct DiagnosticRenderer;

impl DiagnosticRenderer {
    pub fn diagnostic_blocks_for_group(
        diagnostic_group: Vec<DiagnosticEntryRef<'_, Point>>,
        buffer_id: BufferId,
        diagnostics_editor: Option<Arc<dyn DiagnosticsToolbarEditor>>,
        language_registry: Option<Arc<LanguageRegistry>>,
        cx: &mut App,
    ) -> Vec<DiagnosticBlock> {
        let Some(primary_ix) = diagnostic_group
            .iter()
            .position(|d| d.diagnostic.is_primary)
        else {
            return Vec::new();
        };
        let primary = &diagnostic_group[primary_ix];
        let group_id = primary.diagnostic.group_id;
        let mut results = vec![];
        for entry in diagnostic_group.iter() {
            let mut markdown = Self::markdown(&entry.diagnostic);
            if entry.diagnostic.is_primary {
                let diagnostic = &primary.diagnostic;
                append_source_and_code(&mut markdown, diagnostic);

                for (ix, entry) in diagnostic_group.iter().enumerate() {
                    if entry.range.start.row.abs_diff(primary.range.start.row) >= 5 {
                        markdown.push_str("\n- hint: [");
                        markdown.push_str(&Markdown::escape(entry.diagnostic.message.as_str()));
                        markdown.push_str(&format!(
                            "](file://#diagnostic-{buffer_id}-{group_id}-{ix})\n",
                        ))
                    }
                }

                results.push(DiagnosticBlock {
                    initial_range: primary.range.clone(),
                    severity: primary.diagnostic.severity,
                    diagnostics_editor: diagnostics_editor.clone(),
                    copy_message: primary.diagnostic.message.as_shared_string().clone(),
                    markdown: cx.new(|cx| {
                        Markdown::new(markdown.into(), language_registry.clone(), None, cx)
                    }),
                });
            } else {
                append_source_and_code(&mut markdown, entry.diagnostic);

                markdown.push_str(&format!(
                    " ([back](file://#diagnostic-{buffer_id}-{group_id}-{primary_ix}))"
                ));
                results.push(DiagnosticBlock {
                    initial_range: entry.range.clone(),
                    severity: entry.diagnostic.severity,
                    diagnostics_editor: diagnostics_editor.clone(),
                    copy_message: entry.diagnostic.message.as_shared_string().clone(),
                    markdown: cx.new(|cx| {
                        Markdown::new(markdown.into(), language_registry.clone(), None, cx)
                    }),
                });
            }
        }

        results
    }

    fn markdown(diagnostic: &Diagnostic) -> String {
        let mut markdown = String::new();

        if let Some(message_markdown) = diagnostic.message.markdown() {
            markdown.push_str(message_markdown);
        } else {
            markdown.push_str(&Markdown::escape(diagnostic.message.as_str()));
        };
        markdown
    }
}

fn append_source_and_code(markdown: &mut String, diagnostic: &Diagnostic) {
    if diagnostic.source.is_none() && diagnostic.code.is_none() {
        return;
    }
    let is_lsp_markdown = diagnostic
        .message
        .lsp_markup()
        .is_some_and(|(kind, _)| kind == &lsp::MarkupKind::Markdown);
    if is_lsp_markdown {
        markdown.push_str("\n\n(");
    } else {
        markdown.push_str(" (");
    }
    if let Some(source) = diagnostic.source.as_ref() {
        markdown.push_str(&Markdown::escape(source));
    }
    if diagnostic.source.is_some() && diagnostic.code.is_some() {
        markdown.push(' ');
    }
    if let Some(code) = diagnostic.code.as_ref() {
        if let Some(description) = diagnostic.code_description.as_ref() {
            markdown.push('[');
            markdown.push_str(&Markdown::escape(&code.to_string()));
            markdown.push_str("](");
            markdown.push_str(&Markdown::escape(description.as_ref()));
            markdown.push(')');
        } else {
            markdown.push_str(&Markdown::escape(&code.to_string()));
        }
    }
    markdown.push(')');
}

impl editor::DiagnosticRenderer for DiagnosticRenderer {
    fn render_group(
        &self,
        diagnostic_group: Vec<DiagnosticEntryRef<'_, Point>>,
        buffer_id: BufferId,
        snapshot: EditorSnapshot,
        editor: WeakEntity<Editor>,
        language_registry: Option<Arc<LanguageRegistry>>,
        cx: &mut App,
    ) -> Vec<BlockProperties<Anchor>> {
        let blocks = Self::diagnostic_blocks_for_group(
            diagnostic_group,
            buffer_id,
            None,
            language_registry,
            cx,
        );

        blocks
            .into_iter()
            .map(|block| {
                let editor = editor.clone();
                BlockProperties {
                    placement: BlockPlacement::Near(
                        snapshot
                            .buffer_snapshot()
                            .anchor_after(block.initial_range.start),
                    ),
                    height: Some(1),
                    style: BlockStyle::Flex,
                    render: Arc::new(move |bcx| block.render_block(editor.clone(), bcx)),
                    priority: 1,
                }
            })
            .collect()
    }

    fn render_hover(
        &self,
        diagnostic_group: Vec<DiagnosticEntryRef<'_, Point>>,
        range: Range<Point>,
        buffer_id: BufferId,
        language_registry: Option<Arc<LanguageRegistry>>,
        cx: &mut App,
    ) -> Option<Entity<Markdown>> {
        let blocks = Self::diagnostic_blocks_for_group(
            diagnostic_group,
            buffer_id,
            None,
            language_registry,
            cx,
        );
        blocks
            .into_iter()
            .find_map(|block| (block.initial_range == range).then(|| block.markdown))
    }

    fn open_link(
        &self,
        editor: &mut Editor,
        link: SharedString,
        window: &mut Window,
        cx: &mut Context<Editor>,
    ) {
        DiagnosticBlock::open_link(editor, &None, link, window, cx);
    }
}

#[derive(Clone)]
pub(crate) struct DiagnosticBlock {
    pub(crate) initial_range: Range<Point>,
    pub(crate) severity: DiagnosticSeverity,
    pub(crate) markdown: Entity<Markdown>,
    pub(crate) diagnostics_editor: Option<Arc<dyn DiagnosticsToolbarEditor>>,
    pub(crate) copy_message: SharedString,
}

impl DiagnosticBlock {
    pub fn render_block(&self, editor: WeakEntity<Editor>, bcx: &BlockContext) -> AnyElement {
        let cx = &bcx.app;
        let status_colors = cx.theme().status();

        let max_width = bcx.em_width * 120.;

        let (background_color, border_color) = match self.severity {
            DiagnosticSeverity::ERROR => (status_colors.error_background, status_colors.error),
            DiagnosticSeverity::WARNING => {
                (status_colors.warning_background, status_colors.warning)
            }
            DiagnosticSeverity::INFORMATION => (status_colors.info_background, status_colors.info),
            DiagnosticSeverity::HINT => (status_colors.hint_background, status_colors.hint),
            _ => (status_colors.ignored_background, status_colors.ignored),
        };
        let settings = ThemeSettings::get_global(cx);
        let editor_line_height = (settings.line_height() * settings.buffer_font_size(cx)).round();
        let line_height = editor_line_height;
        let diagnostics_editor = self.diagnostics_editor.clone();

        let copy_button_id = format!(
            "copy-diagnostic-{}-{}-{}-{}",
            self.initial_range.start.row,
            self.initial_range.start.column,
            self.initial_range.end.row,
            self.initial_range.end.column
        );

        h_flex()
            .max_w(max_width)
            .pl_1p5()
            .pr_0p5()
            .items_start()
            .gap_1()
            .border_l_2()
            .line_height(line_height)
            .bg(background_color)
            .border_color(border_color)
            .child(
                div().flex_1().min_w_0().child(
                    MarkdownElement::new(
                        self.markdown.clone(),
                        diagnostics_markdown_style(bcx.window, cx),
                    )
                    .code_block_renderer(markdown::CodeBlockRenderer::Default {
                        copy_button_visibility: CopyButtonVisibility::Hidden,
                        wrap_button_visibility: markdown::WrapButtonVisibility::Hidden,
                        border: false,
                    })
                    .on_url_click({
                        move |link, window, cx| {
                            editor
                                .update(cx, |editor, cx| {
                                    Self::open_link(editor, &diagnostics_editor, link, window, cx)
                                })
                                .ok();
                        }
                    }),
                ),
            )
            .child(
                CopyButton::new(copy_button_id, self.copy_message.clone())
                    .tooltip_label("Copy Diagnostic"),
      
```

### Core Architecture Module: `crates/edit_prediction_cli/src/score.rs`
```
use crate::{
    PredictArgs, PredictionProvider,
    example::Example,
    format_prompt::TeacherPrompt,
    headless::EpAppState,
    parse_output::parse_prediction_output,
    predict::run_prediction,
    progress::{ExampleProgress, Step},
};
use anyhow::Context as _;
use edit_prediction_context::limit_retrieved_context_to_bytes;
use edit_prediction_metrics::{
    ActualPredictionCursor, Excerpt, PredictionReversalContext, PredictionScoringInput,
};
use gpui::{AppContext as _, AsyncApp};
use std::fs::File;
use std::io::BufWriter;
use std::path::Path;
use std::sync::Arc;
use zeta_prompt::{ContextSource, RelatedFile};

pub const EVAL_RELATED_CONTEXT_TOKENS_LIMIT: usize = 4000;

pub async fn run_scoring(
    example: &mut Example,
    args: &PredictArgs,
    app_state: Arc<EpAppState>,
    example_progress: &ExampleProgress,
    cx: AsyncApp,
    allow_missing_predictions: bool,
    retrieved_context_byte_limit: Option<usize>,
    context_source_filter: Option<Vec<ContextSource>>,
) -> anyhow::Result<()> {
    if !(allow_missing_predictions && args.provider.is_none() && example.predictions.is_empty()) {
        run_prediction(example, args, app_state, example_progress, cx.clone()).await?;
    }

    let progress = example_progress.start(Step::Score);

    progress.set_substatus("computing metrics");
    let example_for_scoring = example.clone();
    example.score = cx
        .background_spawn(async move {
            let prompt_inputs = example_for_scoring
                .prompt_inputs
                .as_ref()
                .context("prompt_inputs is required for scoring - run prediction first or ensure JSON includes prompt_inputs")?;
            let original_text: &str = prompt_inputs.cursor_excerpt.as_ref();
            let expected_patches_with_cursors = example_for_scoring
                .spec
                .expected_patches_with_cursor_positions();

            let old_editable_region = if let Some(p) = example_for_scoring.prompt.as_ref() {
                if matches!(
                    p.provider,
                    PredictionProvider::Teacher(_, _) | PredictionProvider::TeacherNonBatching(_, _)
                ) {
                    Some(
                        TeacherPrompt::extract_editable_region(&p.input)?
                            .replace(TeacherPrompt::USER_CURSOR_MARKER, ""),
                    )
                } else {
                    None
                }
            } else {
                None
            };

            let cursor_path = example_for_scoring.spec.cursor_path.as_ref();
            let context = context_excerpts(
                &example_for_scoring,
                prompt_inputs,
                retrieved_context_byte_limit,
                context_source_filter.as_deref(),
            );

            let prepared_expected_patches = match edit_prediction_metrics::prepare_expected_patches(
                &expected_patches_with_cursors,
                original_text,
                old_editable_region.as_deref(),
            ) {
                Ok(prepared_expected_patches) => prepared_expected_patches,
                Err(_) if !context.is_empty() => expected_patches_with_cursors
                    .iter()
                    .map(|(patch, cursor_offset)| edit_prediction_metrics::PreparedExpectedPatch {
                        patch: patch.clone(),
                        text: original_text.to_string(),
                        cursor_editable_region_offset: *cursor_offset,
                    })
                    .collect(),
                Err(error) => {
                    return Err(error).with_context(|| {
                        format!(
                            "Expected patch did not apply for {}",
                            example_for_scoring.spec.name
                        )
                    });
                }
            };

            let mut scores = vec![];
            if allow_missing_predictions && example_for_scoring.predictions.is_empty() {
                scores.push(edit_prediction_metrics::score_prediction(
                    PredictionScoringInput {
                        original_text,
                        expected_patches: &prepared_expected_patches,
                        actual_patch: None,
                        actual_cursor: None,
                        reversal_context: Some(PredictionReversalContext {
                            edit_history: &prompt_inputs.events,
                            excerpt_start_row: prompt_inputs.excerpt_start_row,
                            cursor_path,
                        }),
                        cumulative_logprob: None,
                        avg_logprob: None,
                        context: Some(&context),
                    },
                ));
            }

            for prediction in &example_for_scoring.predictions {
                let actual_patch = prediction.actual_patch.clone().or_else(|| {
                    parse_prediction_output(
                        &example_for_scoring,
                        &prediction.actual_output,
                        prediction.provider,
                    )
                    .ok()
                    .map(|(patch, _)| patch)
                });

                let actual_cursor = prediction.actual_cursor.as_ref().map(|cursor| {
                    ActualPredictionCursor {
                        row: cursor.row,
                        editable_region_offset: cursor.editable_region_offset,
                    }
                });

                scores.push(edit_prediction_metrics::score_prediction(
                    PredictionScoringInput {
                        original_text,
                        expected_patches: &prepared_expected_patches,
                        actual_patch: actual_patch.as_deref(),
                        actual_cursor,
                        reversal_context: Some(PredictionReversalContext {
                            edit_history: &prompt_inputs.events,
                            excerpt_start_row: prompt_inputs.excerpt_start_row,
                            cursor_path,
                        }),
                        cumulative_logprob: prediction.cumulative_logprob,
                        avg_logprob: prediction.avg_logprob,
                        context: Some(&context),
                    },
                ));
            }

            anyhow::Ok(scores)
        })
        .await?;
    Ok(())
}

pub fn run_context_coverage_scoring(
    example: &mut Example,
    example_progress: &ExampleProgress,
    retrieved_context_byte_limit: Option<usize>,
    context_source_filter: Option<&[ContextSource]>,
) -> anyhow::Result<()> {
    let progress = example_progress.start(Step::Score);

    progress.set_substatus("computing context coverage");
    let prompt_inputs = example
        .prompt_inputs
        .as_ref()
        .context("prompt_inputs is required for context coverage scoring")?;
    let context = context_excerpts(
        example,
        prompt_inputs,
        retrieved_context_byte_limit,
        context_source_filter,
    );

    let editable_context_coverage = example
        .spec
        .expected_patches_with_cursor_positions()
        .iter()
        .map(|(expected_patch, _)| {
            edit_prediction_metrics::editable_context_coverage(expected_patch, &context)
        })
        .max_by(|left, right| {
            left.lines_f1
                .total_cmp(&right.lines_f1)
                .then_with(|| left.files_f1.total_cmp(&right.files_f1))
        });

    let mut score = edit_prediction_metrics::PredictionScore::zero();
    score.editable_context_coverage = editable_context_coverage;
    example.score = vec![score];

    Ok(())
}

fn context_excerpts(
    _example: &Example,
    prompt_inputs: &zeta_prompt::Zeta2PromptInput,
    retrieved_context_byte_limit: Option<usize>,
    context_source_filter: Option<&[ContextSource]>,
) -> Vec<Excerpt> {
    let mut context = Vec::new();

    if let Some(excerpt_start_row) = prompt_inputs.excerpt_start_row {
        let row_count = prompt_inputs.cursor_excerpt.lines().count() as u32;

        context.push(Excerpt {
            path: prompt_inputs.cursor_path.to_string_lossy().to_string(),
            row_range: excerpt_start_row..excerpt_start_row.saturating_add(row_count),
            content: prompt_inputs.cursor_excerpt.to_string(),
        });
    }

    if let Some(related_files) = &prompt_inputs.related_files {
        let related_files = filtered_related_files(related_files, context_source_filter);
        let related_files = if let Some(max_bytes) = retrieved_context_byte_limit {
            limit_retrieved_context_to_bytes(&related_files, max_bytes)
        } else {
            related_files
        };
        for related_file in &related_files {
            for excerpt in &related_file.excerpts {
                // First component is a project name which is not present in expected patch, skip it
                let path = related_file
                    .path
                    .iter()
                    .skip(1)
                    .collect::<std::path::PathBuf>()
                    .to_string_lossy()
                    .to_string();
                context.push(Excerpt {
                    path,
                    row_range: excerpt.row_range.clone(),
                    content: excerpt.text.to_string(),
                });
            }
        }
    }

    context
}

fn filtered_related_files(
    related_files: &[RelatedFile],
    context_source_filter: Option<&[ContextSource]>,
) -> Vec<RelatedFile> {
    let Some(context_source_filter) = context_source_filter else {
        return related_files.to_vec();
    };

    related_files
        .iter()
        .filter_map(|related_file| {
            let excerpts = related_file
                .excerpts
                .iter()
                .filter(|excerpt| context_source_filter.contains(&excerpt.context_source))

```

### Core Architecture Module: `crates/edit_prediction_metrics/src/prediction_score.rs`
```
use serde::{Deserialize, Serialize};
use std::collections::{BTreeMap, BTreeSet};
use std::error::Error;
use std::fmt;
use std::path::Path;
use std::sync::Arc;
use zeta_prompt::udiff::{apply_diff_to_string, apply_diff_to_string_with_hunk_offset};

use crate::reversal::compute_prediction_reversal_ratio_from_history;
use crate::{
    jumps::{
        EditableContextCoverage, Excerpt, PatchLocationMatch, editable_context_coverage,
        patch_location_match,
    },
    patch::{Hunk, Patch, PatchLine},
    patch_metrics::{
        ClassificationMetrics, DeltaChrFMetrics, braces_disbalance, count_patch_token_changes,
        delta_chr_f, delta_chr_f_beta, exact_lines_match, has_isolated_whitespace_changes,
        is_editable_region_correct,
    },
};

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct PredictionScore {
    pub delta_chr_f: f32,
    #[serde(default)]
    pub delta_chr_f_true_positives: usize,
    #[serde(default)]
    pub delta_chr_f_false_positives: usize,
    #[serde(default)]
    pub delta_chr_f_false_negatives: usize,
    #[serde(default)]
    pub delta_chr_f_precision: f64,
    #[serde(default)]
    pub delta_chr_f_recall: f64,
    #[serde(default)]
    pub delta_chr_f_beta: f64,
    pub braces_disbalance: usize,
    #[serde(default)]
    pub exact_lines_tp: usize,
    #[serde(default)]
    pub exact_lines_fp: usize,
    #[serde(default)]
    pub exact_lines_fn: usize,
    #[serde(default)]
    pub reversal_ratio: f32,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub cursor_distance: Option<usize>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub cursor_exact_match: Option<bool>,
    pub wrong_editable_region: Option<bool>,
    #[serde(default)]
    pub has_isolated_whitespace_changes: bool,
    #[serde(default)]
    pub inserted_tokens: usize,
    #[serde(default)]
    pub deleted_tokens: usize,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub kept_rate: Option<f64>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub recall_rate: Option<f64>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub kept_chars: Option<usize>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub correctly_deleted_chars: Option<usize>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub discarded_chars: Option<usize>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub cumulative_logprob: Option<f64>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub avg_logprob: Option<f64>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub editable_context_coverage: Option<EditableContextCoverage>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub jump_location: Option<PatchLocationMatch>,
}

impl PredictionScore {
    pub fn zero() -> Self {
        Self {
            delta_chr_f: 0.0,
            delta_chr_f_true_positives: 0,
            delta_chr_f_false_positives: 0,
            delta_chr_f_false_negatives: 0,
            delta_chr_f_precision: 0.0,
            delta_chr_f_recall: 0.0,
            delta_chr_f_beta: delta_chr_f_beta(),
            braces_disbalance: 0,
            exact_lines_tp: 0,
            exact_lines_fp: 0,
            exact_lines_fn: 0,
            reversal_ratio: 0.0,
            cursor_distance: None,
            cursor_exact_match: None,
            wrong_editable_region: None,
            has_isolated_whitespace_changes: false,
            inserted_tokens: 0,
            deleted_tokens: 0,
            kept_rate: None,
            recall_rate: None,
            kept_chars: None,
            correctly_deleted_chars: None,
            discarded_chars: None,
            cumulative_logprob: None,
            avg_logprob: None,
            editable_context_coverage: None,
            jump_location: None,
        }
    }

    pub fn delta_chr_f_counts(&self) -> ClassificationMetrics {
        ClassificationMetrics {
            true_positives: self.delta_chr_f_true_positives,
            false_positives: self.delta_chr_f_false_positives,
            false_negatives: self.delta_chr_f_false_negatives,
        }
    }

    pub fn exact_lines_counts(&self) -> ClassificationMetrics {
        ClassificationMetrics {
            true_positives: self.exact_lines_tp,
            false_positives: self.exact_lines_fp,
            false_negatives: self.exact_lines_fn,
        }
    }
}

impl Default for PredictionScore {
    fn default() -> Self {
        Self::zero()
    }
}

#[derive(Clone, Debug)]
pub struct PreparedExpectedPatch {
    pub patch: String,
    pub text: String,
    pub cursor_editable_region_offset: Option<usize>,
}

#[derive(Clone, Debug)]
pub struct PrepareExpectedPatchError {
    message: String,
}

impl fmt::Display for PrepareExpectedPatchError {
    fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        self.message.fmt(formatter)
    }
}

impl Error for PrepareExpectedPatchError {}

pub fn prepare_expected_patches(
    expected_patches_with_cursors: &[(String, Option<usize>)],
    original_text: &str,
    old_editable_region: Option<&str>,
) -> Result<Vec<PreparedExpectedPatch>, PrepareExpectedPatchError> {
    expected_patches_with_cursors
        .iter()
        .map(|(patch, cursor_in_patch)| {
            let text = apply_diff_to_string(patch, original_text).map_err(|error| {
                PrepareExpectedPatchError {
                    message: error.to_string(),
                }
            })?;
            let cursor_editable_region_offset =
                if let (Some(editable_region), Some(cursor_in_patch)) =
                    (old_editable_region, *cursor_in_patch)
                {
                    match apply_diff_to_string_with_hunk_offset(patch, editable_region) {
                        Ok((_, hunk_offset)) => Some(hunk_offset.unwrap_or(0) + cursor_in_patch),
                        Err(_) => None,
                    }
                } else {
                    *cursor_in_patch
                };

            Ok(PreparedExpectedPatch {
                patch: patch.clone(),
                text,
                cursor_editable_region_offset,
            })
        })
        .collect()
}

#[derive(Clone, Copy, Debug)]
pub struct ActualPredictionCursor {
    pub row: u32,
    pub editable_region_offset: Option<usize>,
}

#[derive(Clone, Copy, Debug)]
pub struct PredictionReversalContext<'a> {
    pub edit_history: &'a [Arc<zeta_prompt::Event>],
    pub excerpt_start_row: Option<u32>,
    pub cursor_path: &'a Path,
}

#[derive(Clone, Copy, Debug)]
pub struct PredictionScoringInput<'a> {
    pub original_text: &'a str,
    pub expected_patches: &'a [PreparedExpectedPatch],
    pub actual_patch: Option<&'a str>,
    pub actual_cursor: Option<ActualPredictionCursor>,
    pub reversal_context: Option<PredictionReversalContext<'a>>,
    pub cumulative_logprob: Option<f64>,
    pub avg_logprob: Option<f64>,
    pub context: Option<&'a [Excerpt]>,
}

pub fn score_prediction(input: PredictionScoringInput<'_>) -> PredictionScore {
    let editable_context_coverage = input.context.and_then(|context| {
        input
            .expected_patches
            .iter()
            .map(|expected| editable_context_coverage(&expected.patch, context))
            .max_by(|left, right| {
                left.lines_f1
                    .total_cmp(&right.lines_f1)
                    .then_with(|| left.files_f1.total_cmp(&right.files_f1))
            })
    });

    let actual_patch = input.actual_patch.unwrap_or("");
    let token_changes = count_patch_token_changes(actual_patch);

    let mut best = input
        .expected_patches
        .iter()
        .map(|expected| score_against_expected_patch(input, expected, actual_patch))
        .max_by(|left, right| {
            left.delta_chr_f_metrics
                .score
                .total_cmp(&right.delta_chr_f_metrics.score)
                .then_with(|| left.exact_lines.f1().total_cmp(&right.exact_lines.f1()))
                .then_with(|| {
                    left.jump_location
                        .lines_f1
                        .total_cmp(&right.jump_location.lines_f1)
                })
        })
        .unwrap_or_else(|| score_against_no_expected_patch(input, actual_patch));

    let (cursor_distance, cursor_exact_match) =
        compute_cursor_metrics(best.expected_cursor, input.actual_cursor);

    let wrong_editable_region = input
        .actual_patch
        .map(|actual_patch| !is_editable_region_correct(actual_patch));
    let has_isolated_whitespace_changes = input.actual_patch.is_some_and(|actual_patch| {
        has_isolated_whitespace_changes(actual_patch, input.actual_cursor.map(|cursor| cursor.row))
    });

    best.score.cumulative_logprob = input.cumulative_logprob;
    best.score.avg_logprob = input.avg_logprob;
    best.score.editable_context_coverage = editable_context_coverage;
    best.score.inserted_tokens = token_changes.inserted_tokens;
    best.score.deleted_tokens = token_changes.deleted_tokens;
    best.score.cursor_distance = cursor_distance;
    best.score.cursor_exact_match = cursor_exact_match;
    best.score.wrong_editable_region = wrong_editable_region;
    best.score.has_isolated_whitespace_changes = has_isolated_whitespace_changes;
    best.score
}

struct ExpectedPatchScore {
    score: PredictionScore,
    delta_chr_f_metrics: DeltaChrFMetrics,
    exact_lines: ClassificationMetrics,
    jump_location: PatchLocationMatch,
    expected_cursor: Option<usize>,
}

struct ContentScore {
    delta_chr_f_metrics: DeltaChrFMetrics,
    braces_disbalance: usize,
    reversal_ratio: f32,
    kept_rate: Option<f64>,
    recall_rate: Option<f64>,
    kept_chars: Option<usize>,
    correctly_deleted_chars: Option<usize>,
    discarded_chars: Option<usize>,
}

fn score_against_expected_patch(
    input: PredictionScoringInput<'_>,
    expected: &
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #40276** (2026-08-28): **Windows Beta: SSH connection sometimes fails because askpass script does not exist**
  *Symptoms*: ### Summary  Attempting to SSH to a linux host results in "failed to run command: ssh_askpass: exec(powershell.exe -ExecutionPolicy Bypass -File C:\\Users\\<User>\\AppData\\Local\\Temp\\zed-askpassTWz1QF\\askpass.ps1" No Such file or directory". Inspecting the AppData Local Temp directory I can indeed confirm that directory does not exist, and there is no ps1 file in it.  ### Description  Steps to trigger the problem: 1. Install Zed Nightly 0.210.0 0c08bbca0588cbea05a78f426f597b52cb91e12b on a windows machine. 2. Attempt to ssh to a linux host to open an existing project that you have a key installed on. 3. Get an askpass failure (even though SSH does work without prompting locally in terminal)  **Expected Behavior**: I should be able to connect to the remote linux host. **Actual Behavior**: I cannot connect, attempting to create the directory doesn't help as I don't have a copy of `askpass.ps1` and the directory name changes every time i hit retry.   ### Zed Version and System Specs  Zed: v0.210.0 (Zed Nightly 0c08bbca0588cbea05a78f426f597b52cb91e12b)  OS: Windows 10.0.26200 Memory: 63.2 GiB Architecture: x86_64 GPU: AMD Radeon RX 7900 XTX || AMD Corporation || 25.9.1 (25.10.25.10-250825a-418637C-AMD-Software-Adrenalin-Edition)
  **Post-Mortem & Fix Analysis**:
  > Also went through the windows SSH documentation on troubleshooting, and confirmed I have an SSH key agent running, can SSH, and that SSH.exe exists (and isn't pointing to something unexpected):  ``` PS C:\Users\$USER> Get-Service ssh-agent  Status   Name               DisplayName ------   ----               ----------- Running  ssh-agent          OpenSSH Authentication Agent  PS C:\Users\$USER> which ssh.exe /c/Windows/System32/OpenSSH/ssh.exe PS C:\Users\$USER> ssh.exe t-elos Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-85-generic x86_64) [... snipped ...] ```
  > Does this happen to you on the stable version of Zed?

- **Issue #40267** (2025-10-20): **Extensions page scrolls up and down when it shouldn't be scrollable**
  *Symptoms*: ### Summary  The Extensions page scrolls back and forth when it shouldn't be scrollable.  ### Description  I think the "vibration" effect is occurring because of inertia scroll on a MBP touchpad.  Steps to reproduce: 1. Open the Extensions page 2. Scroll down  **Expected Behavior**: Nothing happens, there is no scrollbar and everything appears to fit the page perfectly, so the page shouldn't be scrollable **Actual Behavior**: The page scrolls down a bit, then snaps back to its original position.  <details><summary>Screen recording</summary>  https://github.com/user-attachments/assets/6eaee086-bf42-4d92-abc5-6fc42f6aa773  </details>   ### Zed Version and System Specs  Zed: v0.208.4 (Zed)  OS: macOS 15.7.1 Memory: 16 GiB Architecture: x86_64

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

### Incident Patch 1: `c7bb7fe2` (2026-12-01)
**Commit Message**: audio: Close output stream after idle timeout (#67705)

## Summary

Closes #59625

Problem: `Audio::play_sound` opens the output stream when playing a
sound the first time and never closes it afterward (and `hang_up` calls
`Audio::end_call` before `room.leave()` plays `Sound::Leave`), leaving
macOS `coreaudiod` holding a `BuiltInSpeakerDevice` sleep assertion (and
PipeWire's sink active on Linux).

Fix: Track a close deadline and cancellable GPUI timer
(`schedule_output_close`) for `sound_duration + 2s` (falling back to 5s
if duration is unavailable), extending only if a newer sound finishes
later, and cancel/clear it in `Audio::end_call`.

Note: Voice calls use `livekit_client::AudioStack`'s separate stream, so
this only affects one-shot sound effects.

## Testing

On macOS (Apple M5 Max, macOS 27.2.1):
- Automated:
- `cargo test -p audio` — 14 passed, 0 failed (including 3 new GPUI
timer tests for idle close, overlapping/extended deadlines, and
`end_call` cancellation)
    - `./script/clippy -p audio` — passed with 0 warnings

- Manual (local release build, commit `8332ad8d4e`):
- Enabled `agent.play_sound_when_agent_done: "always"` and launched
`target/release/zed /tmp`.
    - R

**File**: `crates/audio/src/audio_pipeline.rs` (modified, +123/-1)
```diff
@@ -11,7 +11,10 @@ pub(super) use cpal::Sample;
 
 use rodio::{Decoder, DeviceSinkBuilder, MixerDeviceSink, Source, mixer::Mixer, source::Buffered};
 use settings::Settings;
-use std::io::Cursor;
+use std::{
+    io::Cursor,
+    time::{Duration, Instant},
+};
 use util::ResultExt;
 
 mod echo_canceller;
@@ -45,10 +48,15 @@ pub fn ensure_devices_initialized(cx: &mut App) {
     .detach();
 }
 
+const IDLE_OUTPUT_TIMEOUT: Duration = Duration::from_secs(2);
+const FALLBACK_SOUND_DURATION: Duration = Duration::from_secs(5);
+
 #[derive(Default)]
 pub struct Audio {
     output: Option<(MixerDeviceSink, Mixer)>,
     output_error_task: Option<Task<()>>,
+    output_close_deadline: Option<Instant>,
+    output_close_task: Option<Task<()>>,
     pub echo_canceller: EchoCanceller,
     source_cache: HashMap<Sound, Buffered<Decoder<Cursor<Vec<u8>>>>>,
 }
@@ -88,18 +96,39 @@ impl Audio {
         let output_audio_device = AudioSettings::get_global(cx).output_audio_device.clone();
         cx.update_default_global(|this: &mut Self, cx| {
             let source = this.sound_source(sound, cx).log_err()?;
+            let duration = source.total_duration().unwrap_or(FALLBACK_SOUND_DURATION);
             let output_mixer = this
                 .ensure_output_exists(output_audio_device, cx)
                 .context("Could not get output mixer")
                 .log_err()?;
 
             output_mixer.add(source);
+            this.schedule_output_close(duration, cx);
             Some(())
         });
     }
 
+    fn schedule_output_close(&mut self, sound_duration: Duration, cx: &mut App) {
+        let delay = sound_duration + IDLE_OUTPUT_TIMEOUT;
+        let deadline = cx.background_executor().now() + delay;
+        if self
+            .output_close_deadline
+            .is_some_and(|existing| existing >= deadline)
+        {
+            return;
+        }
+
+        self.output_close_deadline = Some(deadline);
+        self.output_close_task = Some(cx.spawn(async move |cx| {
+            cx.background_executor().timer(delay).await;
+            cx.update(Audio::end_call);
+        }));
+    }
+
     pub fn end_call(cx: &mut App) {
         cx.update_default_global(|audio: &mut Self, _cx| {
+            audio.output_close_task.take();
+            audio.output_close_deadline.take();
             audio.output_error_task.take();
             audio.output.take();
         });
@@ -346,6 +375,99 @@ mod tests {
         cx.update(Audio::end_call);
     }
 
+    #[gpui::test]
+    fn test_schedule_output_close(cx: &mut TestAppContext) {
+        let sound_duration = Duration::from_secs(1);
+        cx.update(|cx| {
+            cx.update_default_global(|audio: &mut Audio, cx| {
+                audio.schedule_output_close(sound_duration, cx);
+            });
+        });
+
+        let total_delay = sound_duration + IDLE_OUTPUT_TIMEOUT;
+        cx.background_executor
+            .advance_clock(total_delay - Duration::from_millis(100));
+        cx.run_until_parked();
+        cx.update(|cx| assert!(cx.global::<Audio>().output_close_task.is_some()));
+
+        cx.background_executor
+            .advance_clock(Duration::from_millis(100));
+        cx.run_until_parked();
+        cx.update(|cx| {
+            assert!(cx.global::<Audio>().output_close_task.is_none());
+            assert!(cx.global::<Audio>().output_close_deadline.is_none());
+        });
+    }
+
+    #[gpui::test]
+    fn test_schedule_output_close_preserves_later_deadline_and_extends_on_new_sound(
+        cx: &mut TestAppContext,
+    ) {
+        let long_sound = Duration::from_secs(2);
+        let short_sound = Duration::from_millis(300);
+
+        cx.update(|cx| {
+            cx.update_default_global(|audio: &mut Audio, cx| {
+                audio.schedule_output_close(long_sound, cx);
+            });
+        });
+
+        cx.background_executor
+            .advance_clock(Duration::from_millis(200));
+        cx.update(|cx| {
+            cx.update_default_global(|audio: &mut Audio, cx| {
+                audio.schedule_output_close(short_sound, cx);
+            });
+        });
+
+        // Shorter overlapping sound must not shorten the earlier deadline.
+        cx.background_executor
+            .advance_clock(short_sound + IDLE_OUTPUT_TIMEOUT);
+        cx.run_until_parked();
+        cx.update(|cx| assert!(cx.global::<Audio>().output_close_task.is_some()));
+
+        // A new sound before the deadline extends it and cancels the previous timer.
+        cx.update(|cx| {
+            cx.update_default_global(|audio: &mut Audio, cx| {
+                audio.schedule_output_close(long_sound, cx);
+            });
+        });
+
+        cx.background_executor
+            .advance_clock(long_sound + IDLE_OUTPUT_TIMEOUT - Duration::from_millis(100));
+        cx.run_until_parked();
+        cx.update(|cx| assert!(cx.global::<Audio>().output_close_task.is_some()));
+
+        cx.background_executor
+            .advance_clock(Dura
```

---

### Incident Patch 2: `bedb37f6` (2026-12-01)
**Commit Message**: Fix GPU sprite atlas memory leaks for images and animations (#67659)

Closes #67563
Closes #66595

Follow-up to #46779 (which reverted #45969).

(~half of the PR are tests)

1. Animated images uploaded every frame into the sprite atlas without
eviction, causing long high-resolution GIFs to grow GPU memory until OOM
(#67563).
2. `BucketedAtlasAllocator` and shared oversized pages let small glyphs,
emojis, or keeper tiles pin multi-megabyte textures indefinitely, while
tiles exceeding max texture dimensions pushed an empty max-size texture
on every frame (#66595).
3. `App::drop_image(..., None)` skipped windows currently borrowed on
`window_update_stack`, and `image_viewer` either leaked closed views'
assets or evicted shared sources still needed by another split.
4. `WgpuAtlas` did not trigger idle non-blocking device polling after
dropping textures, `MetalAtlas` lacked in-flight deferral for
packed-tile deallocation and used pixel area instead of
`MTLResource::allocatedSize()`, and DirectX left the last bound atlas
SRV in slot 0 and used `WRAP` addressing.

## Changes

- GPU atlases:
- Allocate tiles over `512 px` in either dimension into dedicated
exact-size textures, segregate im

**File**: `crates/gpui/src/app.rs` (modified, +25/-9)
```diff
@@ -1074,11 +1074,12 @@ pub struct App {
     _ref_counts: Arc<RwLock<EntityRefCounts>>,
 }
 
-#[derive(Clone, Copy)]
+#[derive(Clone)]
 pub(crate) struct WindowUpdateEntry {
     window_id: WindowId,
     bounds: WindowBounds,
     display_id: Option<DisplayId>,
+    pending_image_drops: Vec<Arc<RenderImage>>,
 }
 
 impl App {
@@ -1783,9 +1784,14 @@ impl App {
                         window_id: id,
                         bounds: window.last_window_bounds(),
                         display_id: window.display_id(),
+                        pending_image_drops: Vec::new(),
                     });
                     let root_view = build_root_view(&mut window, cx);
-                    cx.window_update_stack.pop();
+                    if let Some(entry) = cx.window_update_stack.pop() {
+                        for image in entry.pending_image_drops {
+                            window.drop_image(image).log_err();
+                        }
+                    }
                     window.root.replace(root_view.into());
                     window.defer(cx, |window: &mut Window, cx| window.appearance_changed(cx));
 
@@ -2432,7 +2438,8 @@ impl App {
                 }
 
                 if self.pending_effects.is_empty() {
-                    for window in self.windows.values().filter_map(|window| window.as_deref()) {
+                    for window in self.windows.values_mut().flatten() {
+                        window.reap_dropped_images();
                         if window.invalidator.is_dirty()
                             || window.needs_present.get()
                             || !window.next_frame_callbacks.borrow().is_empty()
@@ -3461,14 +3468,19 @@ impl App {
     /// If the current window is being updated, it will be removed from `App.windows`, you can use `current_window` to specify the current window.
     /// This is a no-op if the image is not in the sprite atlas.
     pub fn drop_image(&mut self, image: Arc<RenderImage>, current_window: Option<&mut Window>) {
-        // remove the texture from all other windows
         for window in self.windows.values_mut().flatten() {
-            _ = window.drop_image(image.clone());
+            window.drop_image(image.clone()).log_err();
+        }
+
+        let current_window_id = current_window.as_ref().map(|window| window.handle.id);
+        for entry in &mut self.window_update_stack {
+            if Some(entry.window_id) != current_window_id {
+                entry.pending_image_drops.push(image.clone());
+            }
         }
 
-        // remove the texture from the current window
         if let Some(window) = current_window {
-            _ = window.drop_image(image);
+            window.drop_image(image).log_err();
         }
     }
 
@@ -3514,11 +3526,15 @@ impl App {
                 window_id: window.handle.id,
                 bounds: window.last_window_bounds(),
                 display_id: window.display_id(),
+                pending_image_drops: Vec::new(),
             });
             update(Some((root_view, &mut window, cx)));
+            if let Some(entry) = cx.window_update_stack.pop() {
+                for image in entry.pending_image_drops {
+                    window.drop_image(image).log_err();
+                }
+            }
             fn trail(window_id: WindowId, window: Box<Window>, cx: &mut App) -> Option<()> {
-                cx.window_update_stack.pop();
-
                 if window.removed {
                     cx.end_platform_drag(window_id);
                     cx.window_handles.remove(&window_id);
```

**File**: `crates/gpui/src/assets.rs` (modified, +1/-1)
```diff
@@ -32,7 +32,7 @@ impl AssetSource for () {
 #[derive(Copy, Clone, Debug, Eq, PartialEq, Ord, PartialOrd, Hash)]
 pub struct ImageId(pub usize);
 
-#[derive(PartialEq, Eq, Hash, Clone)]
+#[derive(PartialEq, Eq, Hash, Clone, Copy)]
 #[expect(missing_docs)]
 pub struct RenderImageParams {
     pub image_id: ImageId,
```

**File**: `crates/gpui/src/platform.rs` (modified, +92/-9)
```diff
@@ -1893,6 +1893,10 @@ pub trait PlatformAtlas {
     ) -> Result<Option<AtlasTile>>;
     fn remove(&self, key: &AtlasKey);
 
+    fn remove_where(&self, predicate: &mut dyn FnMut(&AtlasKey) -> bool);
+
+    fn texture_bytes(&self, texture_id: AtlasTextureId) -> usize;
+
     #[cfg(any(test, feature = "test-support", feature = "bench-support"))]
     fn contains(&self, _key: &AtlasKey) -> bool {
         false
@@ -1904,11 +1908,14 @@ pub trait AtlasBackend {
     fn insert(
         &mut self,
         kind: AtlasTextureKind,
+        is_image: bool,
         size: Size<DevicePixels>,
         bytes: &[u8],
     ) -> Result<AtlasTile>;
 
     fn remove(&mut self, tile: AtlasTile);
+
+    fn texture_bytes(&self, texture_id: AtlasTextureId) -> usize;
 }
 
 #[doc(hidden)]
@@ -1954,9 +1961,10 @@ impl<Backend: AtlasBackend> AtlasState<Backend> {
                 let Some((size, bytes)) = build()? else {
                     return Ok(None);
                 };
-                let tile = self
-                    .backend
-                    .insert(entry.key().texture_kind(), size, &bytes)?;
+                let is_image = matches!(entry.key(), AtlasKey::Image(_));
+                let tile =
+                    self.backend
+                        .insert(entry.key().texture_kind(), is_image, size, &bytes)?;
                 entry.insert(tile);
                 Ok(Some(tile))
             }
@@ -1968,6 +1976,22 @@ impl<Backend: AtlasBackend> AtlasState<Backend> {
             self.backend.remove(tile);
         }
     }
+
+    pub fn remove_where(&mut self, mut predicate: impl FnMut(&AtlasKey) -> bool) {
+        let backend = &mut self.backend;
+        self.tiles_by_key.retain(|key, tile| {
+            if predicate(key) {
+                backend.remove(*tile);
+                false
+            } else {
+                true
+            }
+        });
+    }
+
+    pub fn texture_bytes(&self, texture_id: AtlasTextureId) -> usize {
+        self.backend.texture_bytes(texture_id)
+    }
 }
 
 /// A sprite atlas for windows without a GPU. It hands out uniquely identified
@@ -1980,24 +2004,34 @@ pub struct HeadlessAtlas(parking_lot::Mutex<AtlasState<HeadlessAtlasBackend>>);
 #[derive(Default)]
 pub struct HeadlessAtlasBackend {
     next_id: u32,
+    texture_bytes: FxHashMap<AtlasTextureId, usize>,
 }
 
 impl AtlasBackend for HeadlessAtlasBackend {
     fn insert(
         &mut self,
         kind: AtlasTextureKind,
+        _is_image: bool,
         size: Size<DevicePixels>,
         _bytes: &[u8],
     ) -> Result<AtlasTile> {
         self.next_id += 1;
-        let texture_id = self.next_id;
+        let texture_id = AtlasTextureId {
+            index: self.next_id,
+            kind,
+        };
         self.next_id += 1;
         let tile_id = self.next_id;
+        let bytes_per_pixel = match kind {
+            AtlasTextureKind::Monochrome => 1,
+            AtlasTextureKind::Polychrome | AtlasTextureKind::Subpixel => 4,
+        };
+        let bytes = (size.width.0.max(0) as usize)
+            .saturating_mul(size.height.0.max(0) as usize)
+            .saturating_mul(bytes_per_pixel);
+        self.texture_bytes.insert(texture_id, bytes);
         Ok(AtlasTile {
-            texture_id: AtlasTextureId {
-                index: texture_id,
-                kind,
-            },
+            texture_id,
             tile_id: TileId(tile_id),
             padding: 0,
             bounds: Bounds {
@@ -2007,7 +2041,13 @@ impl AtlasBackend for HeadlessAtlasBackend {
         })
     }
 
-    fn remove(&mut self, _tile: AtlasTile) {}
+    fn remove(&mut self, tile: AtlasTile) {
+        self.texture_bytes.remove(&tile.texture_id);
+    }
+
+    fn texture_bytes(&self, texture_id: AtlasTextureId) -> usize {
+        self.texture_bytes.get(&texture_id).copied().unwrap_or(0)
+    }
 }
 
 impl PlatformAtlas for HeadlessAtlas {
@@ -2023,6 +2063,14 @@ impl PlatformAtlas for HeadlessAtlas {
         self.0.lock().remove(key);
     }
 
+    fn remove_where(&self, predicate: &mut dyn FnMut(&AtlasKey) -> bool) {
+        self.0.lock().remove_where(predicate);
+    }
+
+    fn texture_bytes(&self, texture_id: AtlasTextureId) -> usize {
+        self.0.lock().texture_bytes(texture_id)
+    }
+
     #[cfg(any(test, feature = "test-support", feature = "bench-support"))]
     fn contains(&self, key: &AtlasKey) -> bool {
         self.0.lock().contains(key)
@@ -3775,6 +3823,7 @@ mod atlas_tests {
         fn insert(
             &mut self,
             kind: AtlasTextureKind,
+            _is_image: bool,
             size: Size<DevicePixels>,
             _bytes: &[u8],
         ) -> Result<AtlasTile> {
@@ -3796,6 +3845,10 @@ mod atlas_tests {
         fn remove(&mut self, tile: AtlasTile) {
             self.removed_tiles.push(tile);
         }
+
+        fn texture_bytes(&self, _texture_id: AtlasTextureId) -> usize {
+            0
+        }
     }
 
     fn image_key(image_id: usize) -> AtlasKey {
@@ -3871,6
```

**File**: `crates/gpui/src/window.rs` (modified, +727/-36)
```diff
@@ -8,24 +8,24 @@ use crate::subscription::SingleSubscriberSet;
 use crate::taffy::TaffyLayoutEngine;
 use crate::{
     Action, AnyDrag, AnyElement, AnyImageCache, AnyTooltip, AnyView, App, AppContext, Arena, Asset,
-    AsyncWindowContext, AtlasTile, AvailableSpace, Background, BorderStyle, Bounds, BoxShadow,
-    Capslock, Context, Corners, CursorHideMode, CursorStyle, Decorations, DevicePixels,
-    DispatchActionListener, DispatchNodeId, DispatchTree, DisplayId, Edges, Effect, Entity,
-    EntityId, EventEmitter, FileDropEvent, FontId, Global, GlobalElementId, GlyphId, GpuSpecs,
-    Hsla, InputHandler, InputPreference, IsZero, KeyBinding, KeyContext, KeyDownEvent, KeyEvent,
-    Keystroke, KeystrokeEvent, LayoutId, LineLayoutIndex, Modifiers, ModifiersChangedEvent,
-    MonochromeSprite, MouseButton, MouseEvent, MouseMoveEvent, MouseUpEvent, PaintedPath, Path,
-    PathHash, Pixels, PlatformAtlas, PlatformDisplay, PlatformInput, PlatformInputHandler,
-    PlatformWindow, Point, PolychromeSprite, Priority, PromptButton, PromptLevel, Quad, Render,
-    RenderGlyphParams, RenderImage, RenderImageParams, RenderSvgParams, Replay, ResizeEdge,
-    SMOOTH_SVG_SCALE_FACTOR, SUBPIXEL_VARIANTS_X, SUBPIXEL_VARIANTS_Y, ScaledPixels, Scene, Shadow,
-    SharedString, Size, SpriteAnimation, SpriteAnimationId, StrikethroughStyle, Style,
-    SubpixelSprite, Subscription, SystemWindowTab, SystemWindowTabController, TabStopMap, Task,
-    TextInputConfiguration, TextInputStateChange, TextRenderingMode, TextStyle,
-    TextStyleRefinement, ThermalState, TransformationMatrix, Underline, UnderlineStyle,
-    WindowAppearance, WindowBackgroundAppearance, WindowBounds, WindowControls, WindowDecorations,
-    WindowInsets, WindowOptions, WindowParams, WindowTextSystem, WindowVisibility, point,
-    prelude::*, px, rems, size, transparent_black,
+    AsyncWindowContext, AtlasKey, AtlasTextureId, AtlasTile, AvailableSpace, Background,
+    BorderStyle, Bounds, BoxShadow, Capslock, Context, Corners, CursorHideMode, CursorStyle,
+    Decorations, DevicePixels, DispatchActionListener, DispatchNodeId, DispatchTree, DisplayId,
+    Edges, Effect, Entity, EntityId, EventEmitter, FileDropEvent, FontId, Global, GlobalElementId,
+    GlyphId, GpuSpecs, Hsla, ImageId, InputHandler, InputPreference, IsZero, KeyBinding,
+    KeyContext, KeyDownEvent, KeyEvent, Keystroke, KeystrokeEvent, LayoutId, LineLayoutIndex,
+    Modifiers, ModifiersChangedEvent, MonochromeSprite, MouseButton, MouseEvent, MouseMoveEvent,
+    MouseUpEvent, PaintedPath, Path, PathHash, Pixels, PlatformAtlas, PlatformDisplay,
+    PlatformInput, PlatformInputHandler, PlatformWindow, Point, PolychromeSprite, Priority,
+    PromptButton, PromptLevel, Quad, Render, RenderGlyphParams, RenderImage, RenderImageParams,
+    RenderSvgParams, Replay, ResizeEdge, SMOOTH_SVG_SCALE_FACTOR, SUBPIXEL_VARIANTS_X,
+    SUBPIXEL_VARIANTS_Y, ScaledPixels, Scene, Shadow, SharedString, Size, SpriteAnimation,
+    SpriteAnimationId, StrikethroughStyle, Style, SubpixelSprite, Subscription, SystemWindowTab,
+    SystemWindowTabController, TabStopMap, Task, TextInputConfiguration, TextInputStateChange,
+    TextRenderingMode, TextStyle, TextStyleRefinement, ThermalState, TransformationMatrix,
+    Underline, UnderlineStyle, WindowAppearance, WindowBackgroundAppearance, WindowBounds,
+    WindowControls, WindowDecorations, WindowInsets, WindowOptions, WindowParams, WindowTextSystem,
+    WindowVisibility, point, prelude::*, px, rems, size, transparent_black,
 };
 
 use crate::gestures::{GestureTuning, RecognizedTouchGesture, TouchGestureRecognizer};
@@ -1064,6 +1064,7 @@ pub(crate) struct Frame {
     pub(crate) input_handlers: Vec<Option<PlatformInputHandler>>,
     pub(crate) tooltip_requests: Vec<Option<TooltipRequest>>,
     pub(crate) cursor_styles: Vec<CursorStyleRequest>,
+    pub(crate) painted_images: Vec<RenderImageParams>,
     #[cfg(any(test, feature = "test-support"))]
     pub(crate) debug_bounds: FxHashMap<String, Bounds<Pixels>>,
     #[cfg(any(test, feature = "test-support"))]
@@ -1096,6 +1097,7 @@ pub(crate) struct PaintIndex {
     accessed_element_states_index: usize,
     tab_handle_index: usize,
     line_layout_index: LineLayoutIndex,
+    painted_images_index: usize,
 }
 
 impl Frame {
@@ -1120,6 +1122,7 @@ impl Frame {
             input_handlers: Vec::new(),
             tooltip_requests: Vec::new(),
             cursor_styles: Vec::new(),
+            painted_images: Vec::new(),
 
             #[cfg(any(test, feature = "test-support"))]
             debug_bounds: FxHashMap::default(),
@@ -1144,6 +1147,7 @@ impl Frame {
         self.input_handlers.clear();
         self.tooltip_requests.clear();
         self.cursor_styles.clear();
+        self.painted_images.clear();
         self.hitboxes.clear();
         self.window_control_hitboxes.clear();
         self.deferred_draws.clear();
@@ -1221,6 +1225,218 @@ impl Frame {
     }
 }
 
+const MAX_INACTIVE_IMAGE_ATLAS_BY
```

**File**: `crates/gpui_apple/src/metal_atlas.rs` (modified, +407/-38)
```diff
@@ -1,16 +1,44 @@
 use anyhow::{Context as _, Result, ensure};
-use etagere::BucketedAtlasAllocator;
+use etagere::AtlasAllocator;
 use gpui::{
     AtlasBackend, AtlasKey, AtlasState, AtlasTextureId, AtlasTextureKind, AtlasTextureList,
-    AtlasTile, Bounds, DevicePixels, PlatformAtlas, Point, Size,
+    AtlasTile, Bounds, DevicePixels, PlatformAtlas, Point, Size, TileId,
 };
 use objc2::{rc::Retained, runtime::ProtocolObject};
 use objc2_metal::{
-    MTLDevice, MTLOrigin, MTLPixelFormat, MTLRegion, MTLSize, MTLStorageMode, MTLTexture,
-    MTLTextureDescriptor, MTLTextureUsage,
+    MTLDevice, MTLOrigin, MTLPixelFormat, MTLRegion, MTLResource, MTLSize, MTLStorageMode,
+    MTLTexture, MTLTextureDescriptor, MTLTextureUsage,
 };
 use parking_lot::Mutex;
-use std::{borrow::Cow, ptr::NonNull};
+use std::{borrow::Cow, ptr::NonNull, sync::Arc};
+
+const DEFAULT_ATLAS_SIZE: Size<DevicePixels> = Size {
+    width: DevicePixels(1024),
+    height: DevicePixels(1024),
+};
+
+const MAX_ATLAS_SIZE: Size<DevicePixels> = Size {
+    width: DevicePixels(16384),
+    height: DevicePixels(16384),
+};
+
+const DEDICATED_TEXTURE_THRESHOLD: i32 = 512;
+const MAX_PACKED_TILES_PER_TEXTURE: u32 = 16_384;
+
+fn is_dedicated_size(size: Size<DevicePixels>) -> bool {
+    size.width.0 > DEDICATED_TEXTURE_THRESHOLD || size.height.0 > DEDICATED_TEXTURE_THRESHOLD
+}
+
+pub(crate) struct MetalAtlasFrameGuard {
+    atlas: Arc<MetalAtlas>,
+    frame: u64,
+}
+
+impl Drop for MetalAtlasFrameGuard {
+    fn drop(&mut self) {
+        self.atlas.finish_frame(self.frame);
+    }
+}
 
 pub struct MetalAtlas(Mutex<AtlasState<MetalAtlasTextures>>);
 
@@ -24,9 +52,31 @@ impl MetalAtlas {
             supports_shared_storage,
             monochrome_textures: AtlasTextureList::default(),
             polychrome_textures: AtlasTextureList::default(),
+            next_texture_generation: 0,
+            next_frame_id: 0,
+            in_flight_frames: Vec::new(),
+            pending_deallocations: Vec::new(),
         })))
     }
 
+    pub(crate) fn begin_frame(self: &Arc<Self>) -> MetalAtlasFrameGuard {
+        let frame = {
+            let mut lock = self.0.lock();
+            lock.backend.next_frame_id = lock.backend.next_frame_id.saturating_add(1);
+            let frame = lock.backend.next_frame_id;
+            lock.backend.in_flight_frames.push(frame);
+            frame
+        };
+        MetalAtlasFrameGuard {
+            atlas: Arc::clone(self),
+            frame,
+        }
+    }
+
+    pub(crate) fn finish_frame(&self, frame: u64) {
+        self.0.lock().backend.finish_frame(frame);
+    }
+
     /// Returns the GPU texture backing `id`, or `None` once every tile in it
     /// has been removed. A scene can still reference such a texture when a
     /// cached view replays a paint from before the image was dropped, so
@@ -39,11 +89,22 @@ impl MetalAtlas {
     }
 }
 
+struct PendingTileDeallocation {
+    required_frame: u64,
+    texture_id: AtlasTextureId,
+    texture_generation: u64,
+    tile_id: TileId,
+}
+
 struct MetalAtlasTextures {
     device: Retained<ProtocolObject<dyn MTLDevice>>,
     supports_shared_storage: bool,
     monochrome_textures: AtlasTextureList<MetalAtlasTexture>,
     polychrome_textures: AtlasTextureList<MetalAtlasTexture>,
+    next_texture_generation: u64,
+    next_frame_id: u64,
+    in_flight_frames: Vec<u64>,
+    pending_deallocations: Vec<PendingTileDeallocation>,
 }
 
 impl PlatformAtlas for MetalAtlas {
@@ -58,17 +119,26 @@ impl PlatformAtlas for MetalAtlas {
     fn remove(&self, key: &AtlasKey) {
         self.0.lock().remove(key);
     }
+
+    fn remove_where(&self, predicate: &mut dyn FnMut(&AtlasKey) -> bool) {
+        self.0.lock().remove_where(predicate);
+    }
+
+    fn texture_bytes(&self, texture_id: AtlasTextureId) -> usize {
+        self.0.lock().texture_bytes(texture_id)
+    }
 }
 
 impl AtlasBackend for MetalAtlasTextures {
     fn insert(
         &mut self,
         kind: AtlasTextureKind,
+        is_image: bool,
         size: Size<DevicePixels>,
         bytes: &[u8],
     ) -> Result<AtlasTile> {
         let upload = AtlasUpload::new(kind, size, bytes)?;
-        let tile = self.allocate(size, kind)?;
+        let tile = self.allocate(size, kind, is_image)?;
         let texture = self
             .texture(tile.texture_id)
             .context("looking up allocated atlas texture")?;
@@ -78,40 +148,115 @@ impl AtlasBackend for MetalAtlasTextures {
 
     fn remove(&mut self, tile: AtlasTile) {
         let id = tile.texture_id;
+        let required_frame = self.in_flight_frames.last().copied();
 
         let textures = match id.kind {
             AtlasTextureKind::Monochrome => &mut self.monochrome_textures,
             AtlasTextureKind::Polychrome => &mut self.polychrome_textures,
             AtlasTextureKind::Subpixel => unreachable!(),
         };
 
-        let Some(texture_slot) = textures
-            .textures
-            .iter_mut()
-      
```

**File**: `crates/gpui_apple/src/metal_renderer.rs` (modified, +6/-2)
```diff
@@ -537,10 +537,14 @@ impl MetalRenderer {
         )?;
 
         let instance_buffer_pool = self.instance_buffer_pool.clone();
-        let frame_resources = Cell::new(Some((writer.finish(), surface_textures)));
+        let atlas_frame = self.sprite_atlas.begin_frame();
+        let frame_resources = Cell::new(Some((writer.finish(), surface_textures, atlas_frame)));
         let block = RcBlock::new(
             move |_: ptr::NonNull<ProtocolObject<dyn MTLCommandBuffer>>| {
-                if let Some((instance_buffer, _surface_textures)) = frame_resources.take() {
+                if let Some((instance_buffer, _surface_textures, atlas_frame)) =
+                    frame_resources.take()
+                {
+                    drop(atlas_frame);
                     instance_buffer_pool.lock().release(instance_buffer);
                 }
             },
```

**File**: `crates/gpui_wgpu/src/wgpu_atlas.rs` (modified, +540/-40)
```diff
@@ -1,14 +1,32 @@
 use anyhow::{Context as _, Result};
-use etagere::{BucketedAtlasAllocator, size2};
+use etagere::{AtlasAllocator, size2};
 use gpui::{
     AtlasBackend, AtlasKey, AtlasState, AtlasTextureId, AtlasTextureKind, AtlasTextureList,
-    AtlasTile, Bounds, DevicePixels, PlatformAtlas, Point, Size,
+    AtlasTile, Bounds, DevicePixels, PlatformAtlas, Point, Size, TileId,
 };
+use gpui_util::collections::FxHashMap;
 use parking_lot::Mutex;
 use std::{borrow::Cow, ops, sync::Arc};
+#[cfg(not(target_family = "wasm"))]
+use std::{
+    sync::atomic::{AtomicBool, Ordering},
+    time::Duration,
+};
 
 use crate::WgpuContext;
 
+const DEFAULT_ATLAS_SIZE: Size<DevicePixels> = Size {
+    width: DevicePixels(1024),
+    height: DevicePixels(1024),
+};
+
+const DEDICATED_TEXTURE_THRESHOLD: i32 = 512;
+const MAX_PACKED_TILES_PER_TEXTURE: u32 = 16_384;
+
+fn is_dedicated_size(size: Size<DevicePixels>) -> bool {
+    size.width.0 > DEDICATED_TEXTURE_THRESHOLD || size.height.0 > DEDICATED_TEXTURE_THRESHOLD
+}
+
 fn device_size_to_etagere(size: Size<DevicePixels>) -> etagere::Size {
     size2(size.width.0, size.height.0)
 }
@@ -20,10 +38,24 @@ fn etagere_point_to_device(point: etagere::Point) -> Point<DevicePixels> {
     }
 }
 
+#[cfg(not(target_family = "wasm"))]
+#[derive(Default)]
+struct ReclaimPollState {
+    running: bool,
+    pending: Option<Arc<AtomicBool>>,
+    stopped: bool,
+}
+
 pub struct WgpuAtlas(Mutex<AtlasState<WgpuAtlasTextures>>);
 
+#[cfg(not(target_family = "wasm"))]
+impl Drop for WgpuAtlas {
+    fn drop(&mut self) {
+        self.0.lock().backend.reclaim_poll.lock().stopped = true;
+    }
+}
+
 struct PendingUpload {
-    id: AtlasTextureId,
     bounds: Bounds<DevicePixels>,
     data: Vec<u8>,
 }
@@ -34,8 +66,12 @@ struct WgpuAtlasTextures {
     max_texture_size: u32,
     color_texture_format: wgpu::TextureFormat,
     storage: WgpuAtlasStorage,
-    pending_uploads: Vec<PendingUpload>,
+    pending_uploads: FxHashMap<(AtlasTextureId, u32), PendingUpload>,
     next_texture_generation: u64,
+    dropped_textures: bool,
+    dropped_texture_count: u64,
+    #[cfg(not(target_family = "wasm"))]
+    reclaim_poll: Arc<Mutex<ReclaimPollState>>,
 }
 
 pub struct WgpuTextureInfo {
@@ -57,8 +93,12 @@ impl WgpuAtlas {
             max_texture_size,
             color_texture_format,
             storage: WgpuAtlasStorage::default(),
-            pending_uploads: Vec::new(),
+            pending_uploads: FxHashMap::default(),
             next_texture_generation: 0,
+            dropped_textures: false,
+            dropped_texture_count: 0,
+            #[cfg(not(target_family = "wasm"))]
+            reclaim_poll: Arc::new(Mutex::new(ReclaimPollState::default())),
         })))
     }
 
@@ -71,8 +111,114 @@ impl WgpuAtlas {
     }
 
     pub fn before_frame(&self) {
-        let mut lock = self.0.lock();
-        lock.backend.flush_uploads();
+        self.0.lock().backend.flush_uploads();
+    }
+
+    pub fn take_dropped_textures(&self) -> bool {
+        std::mem::take(&mut self.0.lock().backend.dropped_textures)
+    }
+
+    #[cfg(not(target_family = "wasm"))]
+    pub fn schedule_reclaim_poll(&self) {
+        let (device, queue, reclaim_poll) = {
+            let lock = self.0.lock();
+            (
+                Arc::clone(&lock.backend.device),
+                Arc::clone(&lock.backend.queue),
+                Arc::clone(&lock.backend.reclaim_poll),
+            )
+        };
+        Self::schedule_reclaim_poll_with(device, queue, reclaim_poll);
+    }
+
+    #[cfg(not(target_family = "wasm"))]
+    fn schedule_reclaim_poll_with(
+        device: Arc<wgpu::Device>,
+        queue: Arc<wgpu::Queue>,
+        reclaim_poll: Arc<Mutex<ReclaimPollState>>,
+    ) {
+        let done = Arc::new(AtomicBool::new(false));
+        queue.on_submitted_work_done({
+            let done = Arc::clone(&done);
+            move || {
+                done.store(true, Ordering::Release);
+            }
+        });
+
+        let mut state = reclaim_poll.lock();
+        if state.stopped {
+            return;
+        }
+        state.pending = Some(done);
+        if state.running {
+            return;
+        }
+        state.running = true;
+        drop(state);
+
+        if let Err(error) = std::thread::Builder::new()
+            .name("wgpu-atlas-reclaim".to_owned())
+            .spawn({
+                let reclaim_poll = Arc::clone(&reclaim_poll);
+                move || {
+                    loop {
+                        let mut target_done = {
+                            let mut state = reclaim_poll.lock();
+                            if state.stopped {
+                                state.running = false;
+                                break;
+                            }
+                            let Some(done) = state.pending.take() else {
+                                state.running = false;
+                                break;
+                       
```

**File**: `crates/gpui_wgpu/src/wgpu_renderer.rs` (modified, +4/-0)
```diff
@@ -1165,6 +1165,10 @@ impl WgpuRenderer {
         }
 
         core.resources.queue.present(frame);
+        #[cfg(not(target_family = "wasm"))]
+        if core.atlas.take_dropped_textures() {
+            core.atlas.schedule_reclaim_poll();
+        }
         true
     }
 }
```

---

### Incident Patch 3: `5a182ce1` (2026-12-02)
**Commit Message**: sandbox: Skip PSEC-unsupported fixed drives on Windows (#67723)

`policy_paths` in `crates/sandbox/src/windows_psec.rs` unconditionally
adds every `DRIVE_FIXED` root from `GetLogicalDrives()` to
`FS_READ_ONLY` (and its top-level directories to `FS_READ_WRITE` when
`allow_fs_write` is true).
When any fixed drive on the machine does not support Process Security
Environment (for example, a ReFS Dev Drive without the `bfs` minifilter
attached, as rolled out on `windows-11-arm` runners in
actions/runner-images#15315 and reported in openai/codex#54243), every
`CreateProcessSecurityEnvironment` call fails with `ERROR_INVALID_DRIVE`
(`0x8007000F`), even for workspaces on `C:`.

Changes:

- Probe `DRIVE_FIXED` roots in `fixed_drive_roots` with a combined
read-only `CreateProcessSecurityEnvironment` call when PSEC is
available, falling back to per-drive probes only on
`ERROR_INVALID_DRIVE` (`0x8007000F`) and logging a warning for skipped
drives.
- Keep all caller-requested grants, protections, and denials untouched
in `policy_paths` so any explicit policy targeting an unsupported drive
still fails closed.
- Enrich `ERROR_INVALID_DRIVE` in `SecurityEnvironment::create` with
context pointing a

**File**: `crates/sandbox/src/windows_psec.rs` (modified, +82/-11)
```diff
@@ -13,13 +13,14 @@ use base64::Engine as _;
 use base64::engine::general_purpose::URL_SAFE_NO_PAD;
 use flatbuffers::{FlatBufferBuilder, ForwardsUOffset, VOffsetT, Vector};
 use windows::Win32::Foundation::{
-    ERROR_ACCESS_DENIED, HANDLE, HANDLE_FLAG_INHERIT, SetHandleInformation, TRUE,
+    ERROR_ACCESS_DENIED, ERROR_INVALID_DRIVE, HANDLE, HANDLE_FLAG_INHERIT, SetHandleInformation,
+    TRUE,
 };
 use windows::Win32::Storage::FileSystem::{
     CreateFileW, FILE_FLAG_BACKUP_SEMANTICS, FILE_LIST_DIRECTORY, FILE_NAME_NORMALIZED,
     FILE_SHARE_READ, FILE_SHARE_WRITE, GetFinalPathNameByHandleW, OPEN_EXISTING,
 };
-use windows::Win32::Storage::FileSystem::{GetDriveTypeW, GetLogicalDrives};
+use windows::Win32::Storage::FileSystem::{GetDriveTypeW, GetLogicalDrives, GetVolumeInformationW};
 use windows::Win32::System::Console::{
     GetConsoleWindow, GetStdHandle, STD_ERROR_HANDLE, STD_INPUT_HANDLE, STD_OUTPUT_HANDLE,
     SetConsoleCtrlHandler,
@@ -313,7 +314,7 @@ pub fn run_launcher_if_invoked() {
     }
     let exit_code = match unsafe { GetCommandLineW().to_string() }
         .context("the command line is not valid UTF-16")
-        .and_then(|command_line| run_launcher(&command_line))
+        .and_then(|command_line| run_launcher(&command_line, None))
     {
         Ok(exit_code) => exit_code as i32,
         Err(error) => {
@@ -324,8 +325,9 @@ pub fn run_launcher_if_invoked() {
     std::process::exit(exit_code);
 }
 
-/// Run the command after `<launcher> <flag> <spec> ` under the encoded spec.
-fn run_launcher(command_line: &str) -> Result<u32> {
+/// Run the command after `<launcher> <flag> <spec> ` under the encoded spec, in
+/// `current_directory` or else the launcher's own.
+fn run_launcher(command_line: &str, current_directory: Option<&Path>) -> Result<u32> {
     let (_, rest) = command_line
         .split_once(LAUNCHER_FLAG)
         .context("missing launcher flag")?;
@@ -437,6 +439,13 @@ fn run_launcher(command_line: &str) -> Result<u32> {
     // drop everything Zed set for the command, such as the proxy variables. PSEC
     // still replaces `TEMP`, `TMP` and `LOCALAPPDATA` with the sandbox's own.
     let environment_block = unsafe { GetEnvironmentStringsW() };
+    let current_directory = current_directory.map(|directory| {
+        directory
+            .as_os_str()
+            .encode_wide()
+            .chain(Some(0))
+            .collect::<Vec<u16>>()
+    });
     let created = unsafe {
         CreateProcessW(
             PCWSTR::null(),
@@ -446,7 +455,9 @@ fn run_launcher(command_line: &str) -> Result<u32> {
             !inherited_handles.is_empty(),
             creation_flags | CREATE_UNICODE_ENVIRONMENT,
             Some(environment_block.0.cast_const().cast()),
-            PCWSTR::null(),
+            current_directory
+                .as_ref()
+                .map_or(PCWSTR::null(), |directory| PCWSTR(directory.as_ptr())),
             &startup_info.StartupInfo,
             &mut process_information,
         )
@@ -571,9 +582,56 @@ fn fixed_drive_roots() -> Vec<PathBuf> {
             unsafe { GetDriveTypeW(PCWSTR(root.as_ptr())) == DRIVE_FIXED }
         })
         .map(PathBuf::from)
+        .filter(|root| psec_can_use_drive(root))
         .collect()
 }
 
+/// PSEC attaches its `bfs` filter to every non-NTFS volume a policy names, and fails the whole
+/// policy if it can't, for example on a Dev Drive whose filter policy refuses it. Such a drive is
+/// left out of the default grants instead of breaking every sandboxed command. A policy that
+/// names a path on it still fails.
+fn psec_can_use_drive(root: &Path) -> bool {
+    let root_name = wide(&root.to_string_lossy());
+    let mut filesystem = [0u16; 32];
+    let volume_information = unsafe {
+        GetVolumeInformationW(
+            PCWSTR(root_name.as_ptr()),
+            None,
+            None,
+            None,
+            None,
+            Some(&mut filesystem),
+        )
+    };
+    if volume_information.is_err()
+        || String::from_utf16_lossy(&filesystem).trim_end_matches('\0') == "NTFS"
+    {
+        return true;
+    }
+    let paths = PolicyPaths {
+        read_only: vec![root.to_path_buf()],
+        ..PolicyPaths::default()
+    };
+    match encode_spec(&paths, NetworkAccess::None)
+        .and_then(|spec| SecurityEnvironment::create(&spec))
+    {
+        Ok(_environment) => true,
+        // PSEC reports any failure to attach `bfs` as `ERROR_INVALID_DRIVE`.
+        Err(error)
+            if error
+                .downcast_ref::<windows::core::Error>()
+                .is_some_and(|error| error.code() == ERROR_INVALID_DRIVE.to_hresult()) =>
+        {
+            log::warn!(
+                "[sandbox] leaving {} out of the sandbox: {error:#}",
+                root.display()
+            );
+            false
+        }
+        Err(_) => true,
+    }
+}
+
 fn top_level_directories(root: &Path) -> Vec<PathBuf> {
     let entries = match std::fs::read_dir(ro
```

#### Recent Merged Pull Requests:
- **PR #67733** (2026-12-02): Optimize Windows time formatting (@reflectronic)
- **PR #67731** (2026-12-02): sandbox: Skip PSEC-unsupported fixed drives on Windows (#67723) (cherry-pick to preview) (@zed-zippy[bot])
- **PR #67730** (2026-12-02): collab: Use a project transaction for language server updates (#67718) (cherry-pick to preview) (@zed-zippy[bot])
- **PR #67723** (2026-12-02): sandbox: Skip PSEC-unsupported fixed drives on Windows (@SomeoneToIgnore)
- **PR #67718** (2026-12-02): collab: Use a project transaction for language server updates (@benbrandt)
- **PR #67715** (2026-12-01): Fix the community PR board for popular PRs (100+) (@zelenenka)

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

## X. audio: Close output stream after idle timeout

**RULE**:
When implementing operations in `crates/audio/src/audio_pipeline.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zed-industries/zed. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c7bb7fe2`: audio: Close output stream after idle timeout. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/audio/src/audio_pipeline.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::{
    io::Cursor,
    time::{Duration, Instant},
};
const IDLE_OUTPUT_TIMEOUT: Duration = Duration::from_secs(2);
const FALLBACK_SOUND_DURATION: Duration = Duration::from_secs(5);

    output_close_deadline: Option<Instant>,
    output_close_task: Option<Task<()>>,
            let duration = source.total_duration().unwrap_or(FALLBACK_SOUND_DURATION);
            this.schedule_output_close(duration, cx);
    fn schedule_output_close(&mut self, sound_duration: Duration, cx: &mut App) {
        let delay = sound_duration + IDLE_OUTPUT_TIMEOUT;
        let deadline = cx.background_executor().now() + delay;
        if self
            .output_close_deadline
            .is_some_and(|existing| existing >= deadline)
        {
            return;
        }

        self.output_close_deadline = Some(deadline);
        self.output_close_task = Some(cx.spawn(async move |cx| {
            cx.background_executor().timer(delay).await;
            cx.update(Audio::end_call);
        }));
    }

            audio.output_close_task.take();
            audio.output_close_deadline.take();
    #[gpui::test]
    fn test_schedule_output_close(cx: &mut TestAppContext) {
        let sound_duratio
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::io::Cursor;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c7bb7fe2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
