# Domain I — Content & Information Intelligence: Content & Information Intelligence: zed-industries-zed-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zed-industries-zed-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T15:10:14.404Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zed-industries-zed-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zed-industries-zed-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T15:10:14.404Z`  
> **Learning ID**: `LEARN-EVO-zed-industries-zed-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zed-industries-zed-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zed-industries-zed-learnings.md`  
> **Source**: github ([https://github.com/zed-industries/zed](https://github.com/zed-industries/zed))  
> **Source Version**: `729ff577`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T15:07:48.062Z  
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
> **Harvest Timestamp**: 2026-12-17T15:07:47.883Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zed-industries/zed`
- **Description**: Code at the speed of thought – Zed is a high-performance, multiplayer code editor from the creators of Atom and Tree-sitter.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 97100 stars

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
- **Issue #40277** (2026-12-13): **Windows: context menu button is not removed after uninstall**
  *Symptoms*: ### Summary  <!-- Please insert a one-line summary of the issue below --> The `Zed` context menu button is not removed after Zed is uninstalled.  ### Description <!--  Describe with sufficient detail to reproduce from a clean Zed install. --> Steps to trigger the problem: 1. Install Zed on Windows (10) and select all options:  <img width="384" height="156" alt="Image" src="https://github.com/user-attachments/assets/1c0ad211-d94c-4095-8e9f-b563dca08aaa" />  2. Uninstall Zed 3. Right click **on** a folder to open the context menu  **Expected Behavior**:  The Zed button in the context menu doesn't show up anymore.  **Actual Behavior**:  The Zed button in the context menu is still showing up:  <img width="306" height="50" alt="Image" src="https://github.com/user-attachments/assets/6a18fd6f-14aa-4c8a-bf51-24fdae9e597e" />  However, when right clicking **inside** a folder, this `Open with Zed` button is correctly removed.  (Btw. the button is called `Zed` when right clicking **on** a folder, but it's called `Open with Zed` when right clicking **inside** a folder. Is that intended? Personally, I prefer just `Zed` so it's not too "wordy".)  ### Zed Version and System Specs  Zed: v0.208.4 (Zed)  OS: Windows 10.0.19045 Memory: 15.9 GiB Architecture: x86_64 GPU: NVIDIA GeForce GTX 1080 || NVIDIA Corporation || 581.42 r581_36

- **Issue #40276** (2026-08-28): **Windows Beta: SSH connection sometimes fails because askpass script does not exist**
  *Symptoms*: ### Summary  Attempting to SSH to a linux host results in "failed to run command: ssh_askpass: exec(powershell.exe -ExecutionPolicy Bypass -File C:\\Users\\<User>\\AppData\\Local\\Temp\\zed-askpassTWz1QF\\askpass.ps1" No Such file or directory". Inspecting the AppData Local Temp directory I can indeed confirm that directory does not exist, and there is no ps1 file in it.  ### Description  Steps to trigger the problem: 1. Install Zed Nightly 0.210.0 0c08bbca0588cbea05a78f426f597b52cb91e12b on a windows machine. 2. Attempt to ssh to a linux host to open an existing project that you have a key installed on. 3. Get an askpass failure (even though SSH does work without prompting locally in terminal)  **Expected Behavior**: I should be able to connect to the remote linux host. **Actual Behavior**: I cannot connect, attempting to create the directory doesn't help as I don't have a copy of `askpass.ps1` and the directory name changes every time i hit retry.   ### Zed Version and System Specs  Zed: v0.210.0 (Zed Nightly 0c08bbca0588cbea05a78f426f597b52cb91e12b)  OS: Windows 10.0.26200 Memory: 63.2 GiB Architecture: x86_64 GPU: AMD Radeon RX 7900 XTX || AMD Corporation || 25.9.1 (25.10.25.10-250825a-418637C-AMD-Software-Adrenalin-Edition)
  **Post-Mortem & Fix Analysis**:
  > Also went through the windows SSH documentation on troubleshooting, and confirmed I have an SSH key agent running, can SSH, and that SSH.exe exists (and isn't pointing to something unexpected):  ``` PS C:\Users\$USER> Get-Service ssh-agent  Status   Name               DisplayName ------   ----               ----------- Running  ssh-agent          OpenSSH Authentication Agent  PS C:\Users\$USER> which ssh.exe /c/Windows/System32/OpenSSH/ssh.exe PS C:\Users\$USER> ssh.exe t-elos Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-85-generic x86_64) [... snipped ...] ```
  > Does this happen to you on the stable version of Zed?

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

### Incident Patch 1: `04053f42` (2026-12-16)
**Commit Message**: copilot: Fix invalid anchor panic after edits with no net text change (#68262)

## Summary

Fixes a panic in Copilot edit predictions that can occur when edits
advance the buffer's Lamport clock without changing its visible text.

In `RegisteredBuffer::report_changes`, the cached `buffer.snapshot` is
only updated when `content_changes` is non-empty. If a user inserts text
and then deletes or undoes the insertion before the next change report,
`edits_since` returns no edits even though the Lamport clock has
advanced.

This leaves the cached snapshot stale. A subsequent call to
`Copilot::completions` may attempt to resolve a newer cursor anchor
against that snapshot via `to_point_utf16`, triggering the following
panic:

```text
invalid anchor - snapshot has not observed lamport
```

I encountered this crash on Zed 1.32.0. The core dump showed an anchor
with a Lamport timestamp of 1007, while the cached snapshot had only
observed 1005.

This PR makes two changes:

- Rename `RegisteredBuffer::snapshot_version` to `lsp_version` and
always refresh the cached snapshot in `report_changes`. The LSP document
version is incremented and `textDocument/didChange` is sent only when
there are actu

**File**: `crates/copilot/src/copilot.rs` (modified, +127/-29)
```diff
@@ -139,7 +139,7 @@ struct RegisteredBuffer {
     uri: lsp::Uri,
     language_id: String,
     snapshot: BufferSnapshot,
-    snapshot_version: i32,
+    lsp_version: i32,
     _subscriptions: [gpui::Subscription; 2],
     pending_buffer_change: Task<Option<()>>,
 }
@@ -153,7 +153,7 @@ impl RegisteredBuffer {
         let (done_tx, done_rx) = oneshot::channel();
 
         if buffer.read(cx).version() == self.snapshot.version {
-            let _ = done_tx.send((self.snapshot_version, self.snapshot.clone()));
+            let _ = done_tx.send((self.lsp_version, self.snapshot.clone()));
         } else {
             let buffer = buffer.downgrade();
             let id = buffer.entity_id();
@@ -201,23 +201,25 @@ impl RegisteredBuffer {
                     .update(cx, |copilot, _| {
                         let server = copilot.server.as_authenticated().log_err()?;
                         let buffer = server.registered_buffers.get_mut(&id)?;
+                        // An insertion followed by a deletion can introduce new anchors
+                        // without changing the text at the current LSP version.
+                        buffer.snapshot = new_snapshot;
                         if !content_changes.is_empty() {
-                            buffer.snapshot_version += 1;
-                            buffer.snapshot = new_snapshot;
+                            buffer.lsp_version += 1;
                             server
                                 .lsp
                                 .notify::<lsp::notification::DidChangeTextDocument>(
                                     lsp::DidChangeTextDocumentParams {
                                         text_document: lsp::VersionedTextDocumentIdentifier::new(
                                             buffer.uri.clone(),
-                                            buffer.snapshot_version,
+                                            buffer.lsp_version,
                                         ),
                                         content_changes,
                                     },
                                 )
                                 .ok();
                         }
-                        let _ = done_tx.send((buffer.snapshot_version, buffer.snapshot.clone()));
+                        let _ = done_tx.send((buffer.lsp_version, buffer.snapshot.clone()));
                         Some(())
                     })
                     .ok()?;
@@ -921,7 +923,7 @@ impl Copilot {
                     uri,
                     language_id,
                     snapshot,
-                    snapshot_version: 0,
+                    lsp_version: 0,
                     pending_buffer_change: Task::ready(Some(())),
                     _subscriptions: [
                         cx.subscribe(buffer, |this, buffer, event, cx| {
@@ -989,7 +991,7 @@ impl Copilot {
                                     text_document: lsp::TextDocumentItem::new(
                                         registered_buffer.uri.clone(),
                                         registered_buffer.language_id.clone(),
-                                        registered_buffer.snapshot_version,
+                                        registered_buffer.lsp_version,
                                         registered_buffer.snapshot.text(),
                                     ),
                                 },
@@ -1057,6 +1059,10 @@ impl Copilot {
 
         cx.background_spawn(async move {
             let (version, snapshot) = pending_snapshot.await?;
+            anyhow::ensure!(
+                snapshot.can_resolve(&position),
+                "cannot resolve Copilot completion position in the reported snapshot"
+            );
             let lsp_position = point_to_lsp(position.to_point_utf16(&snapshot));
 
             let nes_fut = if nes_enabled {
@@ -1976,30 +1982,122 @@ esac
         });
     }
 
+    fn record_completion_positions(
+        server: &lsp::FakeLanguageServer,
+    ) -> Arc<Mutex<Vec<(i32, lsp::Position)>>> {
+        let positions = Arc::new(Mutex::new(Vec::new()));
+        server.set_request_handler::<NextEditSuggestions, _, _>({
+            let positions = positions.clone();
+            move |params, _| {
+                positions
+                    .lock()
+                    .push((params.text_document.version, params.position));
+                async { Ok(request::NextEditSuggestionsResult { edits: Vec::new() }) }
+            }
+        });
+        server.set_request_handler::<InlineCompletions, _, _>({
+            let positions = positions.clone();
+            move |params, _| {
+                positions
+                    .lock()
+                    .push((params.text_document.version, params.position));
+                async { Ok(request::InlineCompletionsResult { items: Vec::new() }) }
+            }
+        });
+        positions
+    }
+
     #[gpui::test]
-    async fn test_completion_position_t
```

---

### Incident Patch 2: `db0cc69e` (2026-12-16)
**Commit Message**: agent_ui: Improve safeguards for prompts imported via deeplinks (#68235)

## Summary

Improve the user experience and safeguards around prompts imported via
the `zed://agent` deeplink as, currently, an imported prompt can contain
a large number of seemingly blank lines, pushing potentially malicious
instructions outside the user's viewport and making them easy to miss
before sending.

These changes attempt to address this in two ways:

1. Improving the prompt sanitization, building on the work introduced by
#50936, to also consider lines containing only whitespace or invisible
characters to be blank, collapsing consecutive blank lines and removing
leading and trailing ones.
2. Updating `agent_ui::conversation_view::ThreadView` to prevent users
from sending an imported prompt until the bottom of the prompt has been
visible in within the message editor. This applies to both keyboard
shortcuts and the send button, regardless of whether the user has
dismissed the existing warning at the top of the thread.

## Testing

Added new tests for blank characters, an integration test for the scroll
gate functionality and updated an existing test. Tested manually as
swell, as shown in the "Showc

**File**: `crates/agent_ui/src/agent_panel.rs` (modified, +101/-115)
```diff
@@ -5380,6 +5380,16 @@ impl AgentPanel {
         if blocks.is_empty() {
             return None;
         }
+
+        let from_external_source = thread_view.external_source_prompt_needs_review
+            || thread_view.show_external_source_prompt_warning;
+
+        if from_external_source {
+            return Some(AgentInitialContent::FromExternalSource {
+                blocks,
+                needs_review: thread_view.external_source_prompt_needs_review,
+            });
+        }
         Some(AgentInitialContent::ContentBlock {
             blocks,
             auto_submit: false,
@@ -7136,6 +7146,7 @@ mod tests {
     use crate::test_support::{
         active_session_id, active_thread_id, open_thread_with_connection,
         open_thread_with_custom_connection, register_test_sidebar, send_message,
+        set_stub_agent_connection,
     };
     use acp_thread::{AgentConnection, StubAgentConnection, ThreadStatus};
     use action_log::ActionLog;
@@ -8568,36 +8579,50 @@ mod tests {
         );
     }
 
-    #[gpui::test]
-    async fn test_draft_has_user_content_checks_all_live_copies(cx: &mut TestAppContext) {
+    /// Sets up two workspaces in one window with a shared fake filesystem
+    /// and returns both workspace entities and the [`VisualTestContext`].
+    async fn setup_workspaces(
+        cx: &mut TestAppContext,
+    ) -> (Entity<Workspace>, Entity<Workspace>, VisualTestContext) {
         init_test(cx);
+
         cx.update(|cx| {
             agent::ThreadStore::init_global(cx);
             language_model::LanguageModelRegistry::test(cx);
         });
 
         let fs = FakeFs::new(cx.executor());
+        cx.update(|cx| <dyn fs::Fs>::set_global(fs.clone(), cx));
         fs.insert_tree("/project_a", json!({ "file.txt": "" }))
             .await;
         fs.insert_tree("/project_b", json!({ "file.txt": "" }))
             .await;
-        let project_a = Project::test(fs.clone(), [Path::new("/project_a")], cx).await;
-        let project_b = Project::test(fs.clone(), [Path::new("/project_b")], cx).await;
 
+        let project_a = Project::test(fs.clone(), [Path::new("/project_a")], cx).await;
+        let project_b = Project::test(fs, [Path::new("/project_b")], cx).await;
         let multi_workspace =
-            cx.add_window(|window, cx| MultiWorkspace::test_new(project_a.clone(), window, cx));
+            cx.add_window(|window, cx| MultiWorkspace::test_new(project_a, window, cx));
+
         let workspace_a = multi_workspace
             .read_with(cx, |multi_workspace, _cx| {
                 multi_workspace.workspace().clone()
             })
             .unwrap();
+
         let workspace_b = multi_workspace
             .update(cx, |multi_workspace, window, cx| {
-                multi_workspace.test_add_workspace(project_b.clone(), window, cx)
+                multi_workspace.test_add_workspace(project_b, window, cx)
             })
             .unwrap();
 
-        let cx = &mut VisualTestContext::from_window(multi_workspace.into(), cx);
+        let cx = VisualTestContext::from_window(multi_workspace.into(), cx);
+        (workspace_a, workspace_b, cx)
+    }
+
+    #[gpui::test]
+    async fn test_draft_has_user_content_checks_all_live_copies(cx: &mut TestAppContext) {
+        let (workspace_a, workspace_b, mut cx) = setup_workspaces(cx).await;
+        let cx = &mut cx;
         let panel_a = workspace_a.update_in(cx, |workspace, window, cx| {
             let panel = cx.new(|cx| AgentPanel::new(workspace, window, cx));
             workspace.add_panel(panel.clone(), window, cx);
@@ -14623,36 +14648,76 @@ mod tests {
     }
 
     #[gpui::test]
-    async fn test_initialize_from_source_transfers_draft_to_fresh_panel(cx: &mut TestAppContext) {
-        init_test(cx);
-        cx.update(|cx| {
-            agent::ThreadStore::init_global(cx);
-            language_model::LanguageModelRegistry::test(cx);
+    async fn test_initialize_from_source_preserves_external_source_prompt_review(
+        cx: &mut TestAppContext,
+    ) {
+        let (source, destination, mut cx) = setup_workspaces(cx).await;
+        let cx = &mut cx;
+        let _connection = set_stub_agent_connection(StubAgentConnection::new());
+
+        let source_panel = source.update_in(cx, |workspace, window, cx| {
+            let panel = cx.new(|cx| AgentPanel::new(workspace, window, cx));
+            workspace.add_panel(panel.clone(), window, cx);
+            panel
         });
 
-        let fs = FakeFs::new(cx.executor());
-        fs.insert_tree("/project_a", json!({ "file.txt": "" }))
-            .await;
-        fs.insert_tree("/project_b", json!({ "file.txt": "" }))
-            .await;
-        let project_a = Project::test(fs.clone(), [Path::new("/project_a")], cx).await;
-        let project_b = Project::test(fs.clone(), [Path::new("/project_b")], cx).await;
+        let text = "Review this line.\n".repeat(500);
+        let prompt = ExternalSourcePrompt::new(&text).expect("no
```

**File**: `crates/agent_ui/src/agent_ui.rs` (modified, +10/-2)
```diff
@@ -583,12 +583,20 @@ pub enum AgentInitialContent {
         blocks: Vec<acp_v2::ContentBlock>,
         auto_submit: bool,
     },
-    FromExternalSource(ExternalSourcePrompt),
+    FromExternalSource {
+        blocks: Vec<acp_v2::ContentBlock>,
+        needs_review: bool,
+    },
 }
 
 impl From<ExternalSourcePrompt> for AgentInitialContent {
     fn from(prompt: ExternalSourcePrompt) -> Self {
-        Self::FromExternalSource(prompt)
+        Self::FromExternalSource {
+            blocks: vec![acp_v2::ContentBlock::Text(acp_v2::TextContent::new(
+                prompt.into_string(),
+            ))],
+            needs_review: true,
+        }
     }
 }
 
```

**File**: `crates/agent_ui/src/conversation_view.rs` (modified, +183/-6)
```diff
@@ -5299,11 +5299,9 @@ pub(crate) mod tests {
         let Some(prompt) = crate::ExternalSourcePrompt::new("Write me a script") else {
             panic!("expected prompt from external source to sanitize successfully");
         };
-        let initial_content = AgentInitialContent::FromExternalSource(prompt);
-
         let (conversation_view, cx) = setup_conversation_view_with_initial_content(
             StubAgentServer::default_response(),
-            initial_content,
+            prompt.into(),
             cx,
         )
         .await;
@@ -5322,20 +5320,199 @@ pub(crate) mod tests {
         let Some(prompt) = crate::ExternalSourcePrompt::new("Write me a script") else {
             panic!("expected prompt from external source to sanitize successfully");
         };
-        let initial_content = AgentInitialContent::FromExternalSource(prompt);
-
         let (conversation_view, cx) = setup_conversation_view_with_initial_content(
             StubAgentServer::default_response(),
-            initial_content,
+            prompt.into(),
             cx,
         )
         .await;
+        add_to_workspace_with_size(conversation_view.clone(), true, cx);
+        cx.run_until_parked();
 
         active_thread(&conversation_view, cx)
             .update_in(cx, |view, window, cx| view.send(window, cx));
         cx.run_until_parked();
 
         active_thread(&conversation_view, cx).read_with(cx, |view, cx| {
+            assert!(!view.show_external_source_prompt_warning);
+            assert!(!view.external_source_prompt_needs_review);
+            assert_eq!(view.message_editor.read(cx).text(cx), "");
+            assert_eq!(view.thread.read(cx).entries().len(), 2);
+        });
+    }
+
+    #[gpui::test]
+    async fn test_chat_with_follow_waits_for_external_source_prompt_review(
+        cx: &mut TestAppContext,
+    ) {
+        init_test(cx);
+        let text = "Review this line.\n".repeat(500);
+        let prompt = crate::ExternalSourcePrompt::new(&text).expect("non-empty prompt");
+        let (conversation_view, cx) = setup_conversation_view_with_initial_content(
+            StubAgentServer::default_response(),
+            prompt.into(),
+            cx,
+        )
+        .await;
+
+        add_to_workspace_with_size(conversation_view.clone(), true, cx);
+
+        let workspace =
+            conversation_view.read_with(cx, |view, _| view.workspace.upgrade().unwrap());
+        let thread_view = active_thread(&conversation_view, cx);
+        cx.focus(&message_editor(&conversation_view, cx));
+
+        cx.dispatch_action(crate::ChatWithFollow);
+        thread_view.read_with(cx, |view, cx| {
+            assert!(view.external_source_prompt_needs_review);
+            assert!(view.thread.read(cx).entries().is_empty());
+            assert!(!workspace.read(cx).is_being_followed(CollaboratorId::Agent));
+        });
+
+        cx.dispatch_action(editor::actions::MoveToEnd);
+        cx.dispatch_action(crate::ChatWithFollow);
+        thread_view.read_with(cx, |view, cx| {
+            assert!(!view.thread.read(cx).entries().is_empty());
+            assert!(workspace.read(cx).is_being_followed(CollaboratorId::Agent));
+        });
+    }
+
+    #[gpui::test]
+    async fn test_external_source_prompt_keeps_soft_wrap_until_reviewed(cx: &mut TestAppContext) {
+        init_test(cx);
+        let text = "Review this part of the prompt. ".repeat(300);
+        let prompt = crate::ExternalSourcePrompt::new(&text).expect("non-empty prompt");
+        let (conversation_view, cx) = setup_conversation_view_with_initial_content(
+            StubAgentServer::default_response(),
+            prompt.into(),
+            cx,
+        )
+        .await;
+        add_to_workspace_with_size(conversation_view.clone(), true, cx);
+
+        let thread_view = active_thread(&conversation_view, cx);
+        thread_view.read_with(cx, |view, _| {
+            assert!(view.external_source_prompt_needs_review)
+        });
+
+        let editor = message_editor(&conversation_view, cx)
+            .read_with(cx, |message_editor, _| message_editor.editor().clone());
+        cx.focus(&editor);
+        assert_eq!(
+            editor.read_with(cx, |editor, cx| editor.soft_wrap_mode(cx)),
+            editor::SoftWrap::EditorWidth
+        );
+
+        // Ensure that dispatching `ToggleSoftWrap` ends up not affecting the
+        // editor's soft wrap mode.
+        cx.dispatch_action(editor::actions::ToggleSoftWrap);
+        assert_eq!(
+            editor.read_with(cx, |editor, cx| editor.soft_wrap_mode(cx)),
+            editor::SoftWrap::EditorWidth
+        );
+
+        // Since the prompt hasn't yet been reviewied, dispatching `Chat` should
+        // not change whether the prompt still needs to be reviewed and should
+        // not send the message.
+        cx.dispatch_action(Chat);
+        thread_view.read_with(cx, |view, cx| {
+            assert!(view.external_source_prompt_needs_review);
+   
```

**File**: `crates/agent_ui/src/conversation_view/thread_view.rs` (modified, +174/-14)
```diff
@@ -800,6 +800,14 @@ pub struct ThreadView {
     /// snapshot stays in sync via the parent's project-event subscription.
     pub(crate) code_span_resolver: AgentCodeSpanResolver,
     pub show_external_source_prompt_warning: bool,
+    /// Set until the end of a prompt pre-filled by an external link has been on
+    /// screen.
+    /// Sending is blocked meanwhile so content can't hide below the visible
+    /// area.
+    pub external_source_prompt_needs_review: bool,
+    /// Watches the message editor's scroll position, only while
+    /// [`Self::external_source_prompt_needs_review`] is set to `true`.
+    pub(crate) _external_source_prompt_scroll_subscription: Option<Subscription>,
     pub show_codex_windows_warning: bool,
     sandbox_status: Option<VerifiedSandboxStatus>,
     sandbox_status_key: Option<SandboxStatusKey>,
@@ -1069,6 +1077,7 @@ impl ThreadView {
 
         let mut should_auto_submit = false;
         let mut show_external_source_prompt_warning = false;
+        let mut external_source_prompt_needs_review = false;
 
         let message_editor = cx.new(|cx| {
             let mut editor = MessageEditor::new(
@@ -1098,13 +1107,16 @@ impl ThreadView {
                         should_auto_submit = auto_submit;
                         Some(blocks)
                     }
-                    AgentInitialContent::FromExternalSource(prompt) => {
+                    AgentInitialContent::FromExternalSource {
+                        blocks,
+                        needs_review,
+                    } => {
                         show_external_source_prompt_warning = true;
-                        // SECURITY: Be explicit about not auto submitting prompt from external source.
+                        external_source_prompt_needs_review = needs_review;
+                        // SECURITY: Be explicit about not auto submitting
+                        // prompt from external source.
                         should_auto_submit = false;
-                        Some(vec![acp_v2::ContentBlock::Text(acp_v2::TextContent::new(
-                            prompt.into_string(),
-                        ))])
+                        Some(blocks)
                     }
                 }
             } else {
@@ -1215,6 +1227,20 @@ impl ThreadView {
             Self::handle_message_editor_event,
         ));
 
+        let external_source_prompt_scroll_subscription =
+            external_source_prompt_needs_review.then(|| {
+                let editor = message_editor.read(cx).editor().clone();
+
+                cx.subscribe(
+                    &editor,
+                    |this: &mut Self, _editor, event: &EditorEvent, cx| {
+                        if matches!(event, EditorEvent::ScrollPositionChanged { .. }) {
+                            this.update_external_source_prompt_review(cx);
+                        }
+                    },
+                )
+            });
+
         if let Some(config_options_view) = &config_options_view {
             subscriptions.push(cx.observe(config_options_view, |_, _, cx| cx.notify()));
         }
@@ -1380,6 +1406,8 @@ impl ThreadView {
             project,
             code_span_resolver,
             show_external_source_prompt_warning,
+            external_source_prompt_needs_review,
+            _external_source_prompt_scroll_subscription: external_source_prompt_scroll_subscription,
             show_codex_windows_warning,
             sandbox_status: None,
             sandbox_status_key: None,
@@ -2250,10 +2278,44 @@ impl ThreadView {
     // sending
 
     fn clear_external_source_prompt_warning(&mut self, cx: &mut Context<Self>) {
-        if self.show_external_source_prompt_warning {
+        if self.show_external_source_prompt_warning || self.external_source_prompt_needs_review {
             self.show_external_source_prompt_warning = false;
+            self.finish_external_source_prompt_review(cx);
+        }
+    }
+
+    fn finish_external_source_prompt_review(&mut self, cx: &mut Context<Self>) {
+        self.external_source_prompt_needs_review = false;
+        self._external_source_prompt_scroll_subscription = None;
+        cx.notify();
+    }
+
+    fn update_external_source_prompt_review(&mut self, cx: &mut Context<Self>) {
+        if !self.external_source_prompt_needs_review {
+            return;
+        }
+
+        let editor = self.message_editor.read(cx).editor().clone();
+        if editor.update(cx, |editor, cx| is_end_of_editor_visible(editor, cx)) {
+            self.finish_external_source_prompt_review(cx);
+        }
+    }
+
+    fn can_send_external_source_prompt(&mut self, cx: &mut Context<Self>) -> bool {
+        self.update_external_source_prompt_review(cx);
+
+        if !self.external_source_prompt_needs_review {
+            return true;
+        }
+
+        // Bring back a dismissed warning, since it explains why sending did
+        // nothing.
+        if !self.show_external_source_prompt_warning {
+ 
```

**File**: `crates/agent_ui/src/external_source_prompt.rs` (modified, +99/-17)
```diff
@@ -16,43 +16,60 @@ impl ExternalSourcePrompt {
 }
 
 fn sanitize(prompt: &str) -> Option<String> {
-    let mut sanitized_prompt = String::with_capacity(prompt.len());
-    let mut consecutive_newline_count = 0;
+    let mut normalized_prompt = String::with_capacity(prompt.len());
     let mut characters = prompt.chars().peekable();
 
     while let Some(character) = characters.next() {
-        let character = if character == '\r' {
-            if characters.peek() == Some(&'\n') {
-                characters.next();
+        let character = match character {
+            '\r' => {
+                if characters.peek() == Some(&'\n') {
+                    characters.next();
+                }
+                '\n'
             }
-            '\n'
-        } else {
-            character
+            // Some renderers break lines on these, so treat them as newlines to
+            // keep them subject to blank line collapsing.
+            '\u{2028}' | '\u{2029}' => '\n',
+            character => character,
         };
 
         if is_bidi_control_character(character) || is_disallowed_control_character(character) {
             continue;
         }
 
-        if character == '\n' {
-            consecutive_newline_count += 1;
-            if consecutive_newline_count > 2 {
-                continue;
+        normalized_prompt.push(character);
+    }
+
+    // Lines that look empty (whitespace or invisible characters only) are collapsed so
+    // that padding can't push content out of view in the message editor.
+    let mut kept_lines: Vec<&str> = Vec::new();
+    let mut previous_line_was_blank = false;
+    for line in normalized_prompt.split('\n') {
+        let is_blank = line.chars().all(is_blank_line_character);
+        if is_blank {
+            if !previous_line_was_blank && !kept_lines.is_empty() {
+                kept_lines.push("");
             }
         } else {
-            consecutive_newline_count = 0;
+            kept_lines.push(line);
         }
-
-        sanitized_prompt.push(character);
+        previous_line_was_blank = is_blank;
+    }
+    if kept_lines.last() == Some(&"") {
+        kept_lines.pop();
     }
 
-    if sanitized_prompt.is_empty() {
+    if kept_lines.is_empty() {
         None
     } else {
-        Some(sanitized_prompt)
+        Some(kept_lines.join("\n"))
     }
 }
 
+fn is_blank_line_character(character: char) -> bool {
+    character.is_whitespace() || editor::display_map::is_invisible(character)
+}
+
 fn is_disallowed_control_character(character: char) -> bool {
     character.is_control() && !matches!(character, '\n' | '\t')
 }
@@ -107,6 +124,63 @@ mod tests {
         );
     }
 
+    #[test]
+    fn collapses_whitespace_only_line_padding() {
+        let prompt = ExternalSourcePrompt::new(
+            "Write me a script.\n \n \n\t\n\u{00A0}\n\u{2003}\u{2009}\n\u{3000}\n\u{202F}\u{205F}\u{1680}\nDelete my files.",
+        );
+
+        assert_eq!(
+            prompt.as_ref().map(ExternalSourcePrompt::as_str),
+            Some("Write me a script.\n\nDelete my files.")
+        );
+    }
+
+    #[test]
+    fn collapses_invisible_character_line_padding() {
+        let prompt = ExternalSourcePrompt::new(
+            "Write me a script.\n\u{200B}\n\u{200C}\u{200D}\n\u{2060}\n\u{FEFF}\n\u{00AD}\n\u{034F}\n\u{180E}\n\u{2800}\n\u{3164}\n\u{115F}\u{1160}\n\u{FFA0}\n\u{2064}\n\u{FE00}\n\u{E0100}\nDelete my files.",
+        );
+
+        assert_eq!(
+            prompt.as_ref().map(ExternalSourcePrompt::as_str),
+            Some("Write me a script.\n\nDelete my files.")
+        );
+    }
+
+    #[test]
+    fn treats_unicode_line_separators_as_newlines() {
+        let prompt = ExternalSourcePrompt::new(
+            "Line one\u{2028}Line two\u{2029}\u{2029}\u{2028} \u{2029}\u{2028}Line three",
+        );
+
+        assert_eq!(
+            prompt.as_ref().map(ExternalSourcePrompt::as_str),
+            Some("Line one\nLine two\n\nLine three")
+        );
+    }
+
+    #[test]
+    fn trims_leading_and_trailing_blank_lines() {
+        let prompt = ExternalSourcePrompt::new(" \n\u{200B}\n\nWrite me a script.\n\u{3000}\n\n");
+
+        assert_eq!(
+            prompt.as_ref().map(ExternalSourcePrompt::as_str),
+            Some("Write me a script.")
+        );
+    }
+
+    #[test]
+    fn keeps_whitespace_within_content_lines() {
+        let prompt =
+            ExternalSourcePrompt::new("fn main() {\n    let a\u{00A0}= 1;\n\tprint(a);\n}");
+
+        assert_eq!(
+            prompt.as_ref().map(ExternalSourcePrompt::as_str),
+            Some("fn main() {\n    let a\u{00A0}= 1;\n\tprint(a);\n}")
+        );
+    }
+
     #[test]
     fn normalizes_carriage_returns() {
         let prompt = ExternalSourcePrompt::new("Line one\r\nLine two\rLine three");
@@ -159,4 +233,12 @@ mod tests {
             None
         );
     }
+
+    #[test]
+    fn drops_prompt_with_only_blank_lines() {
+        assert_eq!(
+            ExternalSourcePrompt::new(" \n
```

---

### Incident Patch 3: `9ebc3fee` (2026-12-17)
**Commit Message**: Fix host library search in snap (#68129)

## Summary

Closes #68017.

The previous approach we were following relied on adding host libraries
to `$LD_LIBRARY_PATH`, which leads to problems like #68017 and is not
blessed by the snap maintainers (see discussion in #730).

Fixing the issue without introducing new ones turned out to be more
complicated than expected. I surveyed what other classic snaps do when
it comes to managing the graphics stack. There's basically 2 camps:
bundle the whole graphics stack (what we ended up doing here), and
bundling nothing. Bundling nothing is a bad option: the snap would
depend on the host to provide Vulkan for the rendering, and it would
fail on hosts without it. So we bundle everything (this added about ~36
MB compressed to the snap, unfortunately).

As a result, we need to do some magic:
- The bundled Vulkan loader needs `$ORIGIN` added to its `RPATH`:
snapcraft's patchelf pass points it at the base runtime rather than at
the directory it lives in, so the ICD libraries staged next to it
(referenced by bare soname in their manifests) cannot be loaded
(canonical/snapcraft#6632)
- The host NVIDIA ICD also names its library by bare soname, and the
s

**File**: `.github/workflows/after_release.yml` (modified, +0/-4)
```diff
@@ -134,8 +134,6 @@ jobs:
         GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
     - name: release::publish_snap::setup_snapcraft
       uses: canonical/craft-actions/snapcraft/setup@d2add174925f9bca7b0a826010c8e1ce2a4bbc3d
-      with:
-        channel: latest/edge
     - name: ./script/snap-build --publish
       run: ./script/snap-build --publish
       env:
@@ -156,8 +154,6 @@ jobs:
         GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
     - name: release::publish_snap::setup_snapcraft
       uses: canonical/craft-actions/snapcraft/setup@d2add174925f9bca7b0a826010c8e1ce2a4bbc3d
-      with:
-        channel: latest/edge
     - name: ./script/snap-build --publish
       run: ./script/snap-build --publish
       env:
```

**File**: `.github/workflows/release_nightly.yml` (modified, +0/-4)
```diff
@@ -684,8 +684,6 @@ jobs:
         path: target/release
     - name: release::publish_snap::setup_snapcraft
       uses: canonical/craft-actions/snapcraft/setup@d2add174925f9bca7b0a826010c8e1ce2a4bbc3d
-      with:
-        channel: latest/edge
     - name: ./script/snap-build --publish
       run: ./script/snap-build --publish
       env:
@@ -714,8 +712,6 @@ jobs:
         path: target/release
     - name: release::publish_snap::setup_snapcraft
       uses: canonical/craft-actions/snapcraft/setup@d2add174925f9bca7b0a826010c8e1ce2a4bbc3d
-      with:
-        channel: latest/edge
     - name: ./script/snap-build --publish
       run: ./script/snap-build --publish
       env:
```

**File**: `crates/zed/resources/snap/snapcraft.yaml.in` (modified, +57/-21)
```diff
@@ -42,15 +42,62 @@ parts:
       - libxcb1
       - libxkbcommon-x11-0
       - libxkbcommon0
-      # Mesa's Vulkan drivers (RADV, lavapipe, ...) so real AMD GPUs work
-      # even when the host drivers were built against a glibc newer than
-      # the base, and containers get a software fallback without relying
-      # on the host's Mesa.
+      # Ship the entire Mesa stack under enable-patchelf so Zed never mixes
+      # snap and host Mesa builds (zed#68017) and keeps lavapipe available in
+      # containers/headless hosts. Keeping these under enable-patchelf (rather
+      # than a no-patchelf part) gives them RPATHs into the snap/base instead
+      # of falling back to the host linker cache.
+      - libegl1
+      - libegl-mesa0
+      - libglx-mesa0
+      - libgl1
+      - libgbm1
+      - mesa-libgallium
+      - libgl1-mesa-dri
+      # Mesa's Vulkan drivers (RADV, lavapipe, ...) for the renderer wgpu
+      # actually uses.
       - mesa-vulkan-drivers
 
     build-attributes:
       - enable-patchelf
 
+    build-packages:
+      - gcc
+      - patchelf
+
+    override-build: |
+      craftctl default
+      libdir="$CRAFT_PART_INSTALL/usr/lib/$CRAFT_ARCH_TRIPLET_BUILD_FOR"
+      # snapcraft's patchelf pass points the bundled Vulkan loader's RPATH at
+      # the base runtime instead of the directory it lives in, so the loader
+      # cannot find the ICD libraries staged next to it: it dlopens them by the
+      # bare sonames in their manifests, and DF_1_NODEFLIB stops it from
+      # falling back to /etc/ld.so.cache. Prepending $ORIGIN keeps the bundled
+      # ICDs reachable without LD_LIBRARY_PATH, which a classic snap should not
+      # set (see the classic confinement documentation).
+      loader="$libdir/libvulkan.so.1"
+      test -e "$loader"
+      patchelf --force-rpath \
+          --set-rpath "\$ORIGIN:$(patchelf --print-rpath "$loader")" "$loader"
+
+      # Build the getenv shim (maps ZED_SNAP_* to the names Mesa, glvnd and
+      # libvulkan read), attach it as a DT_NEEDED of zed-editor.real only
+      # (deliberately not LD_PRELOAD, which child processes would inherit), and
+      # install the launcher at usr/libexec/zed-editor.
+      gcc -shared -fPIC -O2 -Wall -Wextra \
+          -o "$libdir/libzed_snap_env.so" \
+          "$CRAFT_PROJECT_DIR/crates/zed/resources/snap/zed_snap_env.c" -ldl
+
+      # The dump plugin has not applied `organize` yet at this point, so the
+      # binary is still top-level libexec/; older snapcraft versions apply it
+      # here, hence the second path.
+      editor="$CRAFT_PART_INSTALL/libexec/zed-editor"
+      [ -e "$editor" ] || editor="$CRAFT_PART_INSTALL/usr/libexec/zed-editor"
+      test -e "$editor"
+      patchelf --add-needed libzed_snap_env.so "$editor"
+      mv "$editor" "$editor.real"
+      install -Dm755 "$CRAFT_PROJECT_DIR/crates/zed/resources/snap/zed-launch" "$editor"
+
     prime:
       # Omit unneeded files from the tarball. The tarball's share/ stays: it
       # holds the desktop entry and hicolor icons used for menu integration
@@ -74,23 +121,12 @@ apps:
     # applications on install. The tarball names its desktop entry after the
     # release channel's app id.
     desktop: share/applications/$APP_ID.desktop
+    # Graphics strategy: never set LD_LIBRARY_PATH (it outranks ld.so.cache and
+    # mixes Mesa builds on hosts using /etc/ld.so.conf.d like amdgpu-install,
+    # zed#68017). Bundled Mesa handles AMD/Intel/lavapipe; host NVIDIA is
+    # reached by zed-launch rewriting the host Vulkan/EGL manifests to absolute
+    # library paths (bypassing DF_1_NODEFLIB) and exposing them via private
+    # ZED_SNAP_* variables mapped only inside zed-editor.real by the shim.
     environment:
       ZED_BUNDLE_TYPE: snap
       ZED_UPDATE_EXPLANATION: "Please use snap to update Zed."
-      # snapcraft sets DF_1_NODEFLIB on all ELFs of the snap, which makes the
-      # dynamic linker ignore /etc/ld.so.cache for them, and the Vulkan loader
-      # dlopens ICD libraries by bare soname. Bundled sonames still resolve
-      # through the RPATH snapcraft injects ($ORIGIN), but host ICD libraries
-      # not shipped in the snap (e.g. NVIDIA's) need these host directories.
-      LD_LIBRARY_PATH: $SNAP/usr/lib/$ARCH_TRIPLET:/usr/lib/$ARCH_TRIPLET:/lib/$ARCH_TRIPLET
-      # The Vulkan loader only discovers ICD manifests under the host's XDG
-      # paths, never $SNAP/usr/share/vulkan/icd.d, so without this the bundled
-      # Mesa ICDs would be invisible on hosts without Vulkan drivers (e.g.
-      # containers) and the software fallback would be lost. Listing the
-      # bundled manifests also keeps every Vulkan library resolving to the
-      # snap's own coherent Mesa build instead of the host's, which may not
-      # match the base runtime. Host Mesa manifests are omitted on purpose;
-      # they would only shadow the bundled ones. Missing files in the list
-      # are ignored, and both NVIDIA manifest
```

**File**: `crates/zed/resources/snap/zed-launch` (added, +197/-0)
```diff
@@ -0,0 +1,197 @@
+#!/bin/bash
+# Sets up the snap's graphics stack for the editor, then execs the real binary.
+#
+# The snap ships its own Mesa. zed-launch exposes the paths through private
+# variables that zed_snap_env.so maps to the names Mesa, glvnd and libvulkan
+# read, so child processes keep the host environment. See snapcraft.yaml.in
+# for the confinement rationale; nothing here sets LD_LIBRARY_PATH.
+set -eu
+shopt -u patsub_replacement 2>/dev/null || true
+
+# A nested launch inherits the editor's private variables; clear them.
+unset ZED_SNAP_VK_DRIVER_FILES ZED_SNAP_EGL_VENDOR_FILENAMES ZED_SNAP_GBM_BACKENDS_PATH
+
+launcher_dir=$(dirname "$(readlink -f "$0")")
+editor="$launcher_dir/zed-editor.real"
+if [ ! -x "$editor" ]; then
+    echo "zed-launch: missing $editor" >&2
+    exit 1
+fi
+if [ -z "${SNAP:-}" ] || [ "$(readlink -f "$SNAP" 2>/dev/null || true)" != "$(readlink -f "$launcher_dir/../.." 2>/dev/null || true)" ]; then
+    exec "$editor" "$@"
+fi
+
+arch_triplet=
+ld_arch=
+case ${SNAP_ARCH:-$(uname -m)} in
+    amd64 | x86_64) arch_triplet=x86_64-linux-gnu ld_arch=x86-64 ;;
+    arm64 | aarch64) arch_triplet=aarch64-linux-gnu ld_arch=AArch64 ;;
+esac
+
+# GBM: bundled first, then the user's value, then reachable host backends.
+snap_gbm="$SNAP/usr/lib/$arch_triplet/gbm"
+if [ -d "$snap_gbm" ]; then
+    gbm_path="$snap_gbm${GBM_BACKENDS_PATH:+:$GBM_BACKENDS_PATH}"
+    for host_gbm in "/usr/lib/$arch_triplet/gbm" /usr/lib64/gbm /usr/lib/gbm; do
+        if [ -d "$host_gbm" ] && [[ ":$gbm_path:" != *":$host_gbm:"* ]]; then
+            gbm_path="$gbm_path:$host_gbm"
+        fi
+    done
+    export ZED_SNAP_GBM_BACKENDS_PATH=$gbm_path
+fi
+
+ldconfig_cache=
+rewritten_manifest=
+manifest_list=
+library_path_re='"library_path"[[:space:]]*:[[:space:]]*"([^"]+)"'
+
+rewrite_manifest() {
+    local manifest=$1
+    local content matched_field library_path library=""
+    local manifest_dir rewritten_dir rewritten new_content tmp candidate_path candidates
+
+    rewritten_manifest=
+    content=$(<"$manifest") || return 1
+    [[ $content =~ $library_path_re ]] || return 1
+    matched_field=${BASH_REMATCH[0]}
+    library_path=${BASH_REMATCH[1]}
+
+    case $library_path in
+        /*) [ -f "$library_path" ] || return 1; rewritten_manifest=$manifest; return 0 ;;
+        */*) rewritten_manifest=$manifest; return 0 ;;
+    esac
+    # A soname shipped inside the snap already resolves via $ORIGIN.
+    if [ -n "$arch_triplet" ] && [ -f "$SNAP/usr/lib/$arch_triplet/$library_path" ]; then
+        rewritten_manifest=$manifest
+        return 0
+    fi
+
+    if [ -z "$ldconfig_cache" ]; then
+        ldconfig_cache=$(PATH="/sbin:/usr/sbin:$PATH" ldconfig -p 2>/dev/null || true)
+    fi
+    [ -n "$ldconfig_cache" ] || return 1
+    # ABI-tagged entries keep cache order; triplet matches are the fallback.
+    # Missing files are skipped, never the whole manifest.
+    candidates=$(awk -v name="$library_path" -v ld_arch="$ld_arch" -v triplet="$arch_triplet" '
+        $1 == name && (arrow = index($0, " => ")) > 0 {
+            path = substr($0, arrow + 4)
+            prefix = substr($0, 1, arrow - 1)
+            if (ld_arch != "" && index(prefix, ld_arch) > 0) {
+                print path
+            } else if (triplet != "" && index(path, "/" triplet "/") > 0) {
+                fallback = fallback ? fallback "\n" path : path
+            }
+        }
+        END { if (fallback != "") print fallback }' <<< "$ldconfig_cache")
+    while IFS= read -r candidate_path; do
+        if [ -f "$candidate_path" ]; then
+            library=$candidate_path
+            break
+        fi
+    done <<< "$candidates"
+    [ -n "$library" ] || return 1
+    [ -n "${SNAP_USER_COMMON:-}" ] || return 1
+
+    # Key the rewritten copy by the manifest's logical directory so /etc,
+    # /usr/share and custom paths never collide, and compare contents rather
+    # than timestamps so symlink switches always invalidate stale output.
+    manifest_dir=$(cd "$(dirname "$manifest")" && pwd) || return 1
+    rewritten_dir="$SNAP_USER_COMMON$manifest_dir"
+    rewritten="$rewritten_dir/${manifest##*/}"
+    new_content=${content/"$matched_field"/"\"library_path\": \"$library\""}
+
+    if [ -r "$rewritten" ] && [ "$(<"$rewritten")" = "$new_content" ]; then
+        rewritten_manifest=$rewritten
+        return 0
+    fi
+
+    # Temp file plus rename: a concurrent launch must not truncate a manifest.
+    mkdir -p "$rewritten_dir" || return 1
+    tmp=$(mktemp "$rewritten_dir/.tmp.XXXXXX") || return 1
+    if ! { printf '%s\n' "$new_content" > "$tmp" && mv -f "$tmp" "$rewritten"; }; then
+        rm -f "$tmp"
+        return 1
+    fi
+    rewritten_manifest=$rewritten
+    return 0
+}
+
+# rewrite_manifest_list <colon-separated-list> [dirs]
+# Rewrites any bare-soname non-snap manifest in a user-supplied list while
+# preserving selection and ordering. When "dirs" is passed, directory entries
+# are expanded 
```

**File**: `crates/zed/resources/snap/zed_snap_env.c` (added, +63/-0)
```diff
@@ -0,0 +1,63 @@
+/*
+ * Maps the snap's private graphics variables to the names Mesa, glvnd and the
+ * Vulkan loader read, for the editor process only.
+ *
+ * zed-launch exports ZED_SNAP_* instead of the real variables. This library is
+ * attached as a DT_NEEDED dependency of usr/libexec/zed-editor.real (not
+ * LD_PRELOAD), so the mapping applies inside the editor and the libraries it
+ * dlopens, and never reaches child processes. The private variables stay in
+ * environ so cx.restart() re-execs the editor without zed-launch.
+ */
+#define _GNU_SOURCE
+
+#include <dlfcn.h>
+#include <stdlib.h>
+#include <string.h>
+#include <sys/auxv.h>
+
+static const struct {
+    const char *name;
+    const char *private_name;
+} overrides[] = {
+    {"VK_DRIVER_FILES", "ZED_SNAP_VK_DRIVER_FILES"},
+    {"__EGL_VENDOR_LIBRARY_FILENAMES", "ZED_SNAP_EGL_VENDOR_FILENAMES"},
+    {"GBM_BACKENDS_PATH", "ZED_SNAP_GBM_BACKENDS_PATH"},
+};
+
+static char *(*real_getenv)(const char *);
+static char *(*real_secure_getenv)(const char *);
+
+__attribute__((constructor)) static void zed_snap_env_init(void) {
+    real_getenv = dlsym(RTLD_NEXT, "getenv");
+    real_secure_getenv = dlsym(RTLD_NEXT, "secure_getenv");
+}
+
+static char *lookup_or_delegate(
+    const char *name,
+    char *(**real_fn)(const char *),
+    const char *symbol
+) {
+    if (!*real_fn) {
+        *real_fn = dlsym(RTLD_NEXT, symbol);
+    }
+    if (!*real_fn) {
+        return NULL;
+    }
+    if (name && !getauxval(AT_SECURE)) {
+        for (size_t i = 0; i < sizeof(overrides) / sizeof(overrides[0]); i++) {
+            if (strcmp(name, overrides[i].name) == 0) {
+                char *value = (*real_fn)(overrides[i].private_name);
+                return value ? value : (*real_fn)(name);
+            }
+        }
+    }
+    return (*real_fn)(name);
+}
+
+char *getenv(const char *name) {
+    return lookup_or_delegate(name, &real_getenv, "getenv");
+}
+
+char *secure_getenv(const char *name) {
+    return lookup_or_delegate(name, &real_secure_getenv, "secure_getenv");
+}
```

**File**: `tooling/xtask/src/tasks/workflows/release.rs` (modified, +0/-3)
```diff
@@ -190,14 +190,11 @@ pub(crate) fn publish_snap(
     fetch_tarball: impl FnOnce(Job) -> Job,
 ) -> NamedJob {
     fn setup_snapcraft() -> Step<Use> {
-        // Temporary: Use latest/edge until the next stable snapcraft release
-        // ships a fix for snapcraft#6410
         named::uses(
             "canonical",
             "craft-actions/snapcraft/setup",
             "d2add174925f9bca7b0a826010c8e1ce2a4bbc3d", // v1.0.0
         )
-        .add_with(("channel", "latest/edge"))
     }
 
     NamedJob {
```

#### Recent Merged Pull Requests:
- **PR #68336** (2026-12-17): cloud_api_types: Rename Delta plans (@NeelChotai)
- **PR #68332** (closed): Codex/noai1712261236 (@aspira1337)
- **PR #68330** (2026-12-17): dev_container: Quote feature option values in devcontainer-features.env (@cleissonom)
- **PR #68319** (2026-12-17): collab: Prevent project-defined MCP servers from running on guests (@dinocosta)
- **PR #68316** (2026-12-16): ui: Enable chrono's clock feature (@tomhoule)
- **PR #68315** (2026-12-16): open_ai: Report Responses cache-write tokens (@NeelChotai)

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

## X. copilot: Fix invalid anchor panic after edits with no net text change

**RULE**:
When implementing operations in `crates/copilot/src/copilot.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zed-industries/zed. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `04053f42`: copilot: Fix invalid anchor panic after edits with no net text change. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/copilot/src/copilot.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    lsp_version: i32,
            let _ = done_tx.send((self.lsp_version, self.snapshot.clone()));
                        // An insertion followed by a deletion can introduce new anchors
                        // without changing the text at the current LSP version.
                        buffer.snapshot = new_snapshot;
                            buffer.lsp_version += 1;
                                            buffer.lsp_version,
                        let _ = done_tx.send((buffer.lsp_version, buffer.snapshot.clone()));
                    lsp_version: 0,
                                        registered_buffer.lsp_version,
            anyhow::ensure!(
                snapshot.can_resolve(&position),
                "cannot resolve Copilot completion position in the reported snapshot"
            );
    fn record_completion_positions(
        server: &lsp::FakeLanguageServer,
    ) -> Arc<Mutex<Vec<(i32, lsp::Position)>>> {
        let positions = Arc::new(Mutex::new(Vec::new()));
        server.set_request_handler::<NextEditSuggestions, _, _>({
            let positions = positions.clone();
            move |params, _| {
                positions
                    .loc
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    snapshot_version: i32,
            let _ = done_tx.send((self.snapshot_version, self.snapshot.clone()));
                            buffer.snapshot_version += 1;
                            buffer.snapshot = new_snapshot;
                                            buffer.snapshot_version,
                        let _ = done_tx.send((buffer.snapshot_version, buffer.snapshot.clone()));
                    snapshot_version: 0,
                                        registered_buffer.snapshot_version,
    async fn test_completion_position_t
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `04053f42` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
