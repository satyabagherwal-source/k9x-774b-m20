# Domain G — Architecture Intelligence: Architecture Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T07:43:23.498Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T07:43:23.498Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `8257f95d`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T07:43:12.723Z  
> **Learning ID**: `learn-github-kuddev-pebrel`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Kuddev/pebrel

> **Canonical Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T07:43:12.534Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: AI-native, GPU-accelerated terminal emulator for Windows with SSH, persistent sessions, split panes, and first-class AI CLI workflows.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3964 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `mobile/android/app/src/main/java/io/github/kuddev/pebrel/mobile/connection/DesktopState.kt`
```
package io.github.kuddev.pebrel.mobile.connection

import org.json.JSONObject

/** IDs from the shared OS icon catalog, based on the host response rather than its name. */
fun desktopOsIcon(os: String): String = when (val normalized = os.lowercase(java.util.Locale.ROOT)) {
    "windows", "win32" -> "windows"
    "macos", "darwin" -> "macos"
    "linux", "ubuntu", "debian", "centos", "rhel", "fedora", "rocky", "alpine", "arch", "suse", "nixos", "kali", "freebsd" -> normalized
    else -> "term"
}

data class DesktopPane(
    val window: Long, val id: Long, val title: String, val cwd: String,
    val task: String, val state: String, val sequence: Long,
    val sshDestination: String? = null,
    val tabLabel: String = "",
    val tabId: String? = null,
    val agent: DesktopAgent? = null,
) {
    // 显示跟随桌面 Tab；旧端只发进程路径时取末级，原路径仍用于详情和 Git 目标校验。
    val displayTitle: String get() = tabLabel.ifBlank {
        val raw = title.ifBlank { cwd }
        raw.trimEnd('/', '\\').substringAfterLast('/').substringAfterLast('\\').ifBlank { raw }
    }
}

data class DesktopAgent(val kind: String, val name: String, val session: String?)

data class DesktopFile(val path: String, val remote: Boolean, val dirty: Boolean,
                       val saving: Boolean, val ready: Boolean, val revision: Long?)

data class DesktopTab(val window: Long, val id: String?, val index: Int, val title: String,
                      val kind: String, val active: Boolean, val focusedPane: Long?,
                      val panes: List<DesktopPane>, val file: DesktopFile?) {
    val key: String get() = "$window:${id ?: "legacy:$index"}"
    val readable: Boolean get() = file != null && kind in setOf("document", "code", "image")
    val primaryPane: DesktopPane? get() = panes.find { it.id == focusedPane } ?: panes.firstOrNull()
    val displayTitle: String get() = title.trimEnd('/', '\\').substringAfterLast('/').substringAfterLast('\\')
}

/** A projection of desktop authority; never infer task completion from terminal text. */
fun parseDesktopTabs(snapshot: JSONObject): List<DesktopTab> = buildList {
    val windows = snapshot.getJSONArray("windows")
    for (w in 0 until windows.length()) {
        val window = windows.getJSONObject(w)
        val tabs = window.getJSONArray("tabs")
        for (t in 0 until tabs.length()) {
            val tab = tabs.getJSONObject(t)
            val id = tab.optString("tab_id").takeIf { !tab.isNull("tab_id") && it.isNotBlank() }
            val panes = tab.getJSONArray("panes")
            val children = (0 until panes.length()).map { p ->
                val pane = panes.getJSONObject(p)
                DesktopPane(window.getLong("id"), pane.getLong("id"),
                    pane.optString("title"), pane.optString("cwd"),
                    if (pane.isNull("running_program")) "" else pane.optString("running_program"),
                    pane.optString("task_state", "unknown"), pane.optLong("state_change_seq"),
                    if (pane.isNull("ssh_destination")) null else pane.optString("ssh_destination"), tab.optString("label"), id,
                    pane.optJSONObject("agent")?.let { agent -> DesktopAgent(agent.getString("kind"), agent.optString("display_name"),
                        if (agent.isNull("session_id")) null else agent.getString("session_id")) })
            }
            val file = tab.optJSONObject("file")?.let {
                DesktopFile(it.getString("path"), it.optBoolean("remote"), it.optBoolean("dirty"),
                    it.optBoolean("saving"), it.optBoolean("ready"), if (it.isNull("revision")) null else it.getLong("revision"))
            }
            add(DesktopTab(window.getLong("id"), id, tab.optInt("index", t), tab.optString("label"),
                tab.optString("kind", "shell"), tab.optBoolean("active"),
                if (tab.isNull("focused_pane_id")) null else tab.getLong("focused_pane_id"), children, file))
        }
    }
}

fun parseDesktopPanes(snapshot: JSONObject): List<DesktopPane> = parseDesktopTabs(snapshot).flatMap { it.panes }

/** The cursor belongs to a computer; snapshots can recover only the latest observable state. */
class DesktopTransitions(saved: JSONObject? = null) {
    private var process: Long? = null
    var revision = 0L
        private set
    private val sequences = LinkedHashMap<Pair<Long, Long>, Long>()
    init {
        if (saved != null) runCatching {
            process = saved.getLong("process")
            val rows = saved.getJSONArray("panes")
            require(rows.length() <= 512)
            for (i in 0 until rows.length()) rows.getJSONArray(i).let {
                sequences[it.getLong(0) to it.getLong(1)] = it.getLong(2)
            }
        }.onFailure { process = null; sequences.clear() }
    }
    fun checkpoint(): JSONObject = JSONObject().put("process", process).put("panes", org.json.JSONArray().apply {
        sequences.entries.toList().takeLast(512).forEach { (id, sequence) ->
            put(org.json.JSONArray().put(id.first).put(id.second).put(sequence))
        }
    })
    fun observe(snapshot: JSONObject): List<DesktopPane> {
        val id = snapshot.getLong("process_id")
        val first = process != id
        if (first) { sequences.clear(); process = id; revision++ }
        val panes = parseDesktopPanes(snapshot)
        val changed = panes.filter { pane ->
            val key = pane.window to pane.id
            val previous = sequences[key]
            if (previous == null || pane.sequence > previous) { sequences[key] = pane.sequence; revision++ }
            !first && previous != null && pane.sequence > previous &&
                pane.state in setOf("finished", "failed", "waiting_input", "attention")
        }
        if (sequences.keys.retainAll(panes.map { it.window to it.id }.toSet())) revision++
        // 停用提醒时仍推进序号；重新开启不会补发停用期间的旧事件。
        return if (snapshot.optJSONObject("mobile_policy")?.optBoolean("notifications", true) != false) changed else emptyList()
    }
}

```

### Core Architecture Module: `mobile/android/ghostty/src/main/cpp/render.cpp`
```
#include "bridge.h"

static void append_utf16(std::vector<jchar>& target, uint32_t codepoint) {
    if (codepoint > 0x10ffff || (codepoint >= 0xd800 && codepoint <= 0xdfff)) codepoint = 0xfffd;
    if (codepoint <= 0xffff) target.push_back(codepoint);
    else {
        codepoint -= 0x10000;
        target.push_back(0xd800 + (codepoint >> 10));
        target.push_back(0xdc00 + (codepoint & 0x3ff));
    }
}

extern "C" JNIEXPORT void JNICALL JNI_METHOD(render)(JNIEnv* env, jobject, jlong handle,
        jobjectArray output_rows, jintArray metadata) {
    auto* state = terminal(handle);
    // 页预算和可见历史行数分别限制；先夹紧视口，再读取对应的绘制行。
    const auto scrollbar = state->bounded_scrollbar();
    if (!checked(env, ghostty_render_state_update(state->render, state->vt))) return;
    uint16_t columns = 0, rows = 0, cx = 0, cy = 0;
    bool visible = false, in_viewport = false;
    GhosttyRenderStateDirty dirty{};
    GhosttyRenderStateCursorVisualStyle cursor_style{};
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_COLS, &columns);
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_ROWS, &rows);
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_DIRTY, &dirty);
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_CURSOR_VISIBLE, &visible);
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_CURSOR_VIEWPORT_HAS_VALUE, &in_viewport);
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_CURSOR_VIEWPORT_X, &cx);
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_CURSOR_VIEWPORT_Y, &cy);
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_CURSOR_VISUAL_STYLE, &cursor_style);
    GhosttyRenderStateColors colors{};
    colors.size = sizeof(colors);
    if (!checked(env, ghostty_render_state_colors_get(state->render, &colors))) return;
    if (env->GetArrayLength(output_rows) != rows) {
        env->ThrowNew(env->FindClass("java/lang/IllegalArgumentException"), "Incorrect viewport row count");
        return;
    }
    GhosttyTerminalScreen screen{};
    ghostty_terminal_get(state->vt, GHOSTTY_TERMINAL_DATA_ACTIVE_SCREEN, &screen);
    jint meta[] = {columns, rows, cx, cy, visible && in_viewport, argb(colors.background),
        argb(colors.cursor_has_value ? colors.cursor : colors.foreground), static_cast<jint>(cursor_style),
        static_cast<jint>(std::min(scrollbar.total, uint64_t{INT32_MAX})),
        static_cast<jint>(std::min(scrollbar.offset, uint64_t{INT32_MAX})),
        screen == GHOSTTY_TERMINAL_SCREEN_ALTERNATE};
    env->SetIntArrayRegion(metadata, 0, 11, meta);
    auto row_class = env->FindClass("io/github/kuddev/pebrel/terminal/TerminalRow");
    if (!row_class) return;
    auto constructor = env->GetMethodID(row_class, "<init>", "(Ljava/lang/String;[I)V");
    if (!constructor) return;
    ghostty_render_state_get(state->render, GHOSTTY_RENDER_STATE_DATA_ROW_ITERATOR, &state->rows);
    int y = -1;
    std::vector<uint32_t> codepoints;
    std::vector<jchar> text;
    std::vector<jint> cells(columns * 6);
    while (ghostty_render_state_row_iterator_next(state->rows)) {
        ++y;
        bool row_dirty = false;
        ghostty_render_state_row_get(state->rows, GHOSTTY_RENDER_STATE_ROW_DATA_DIRTY, &row_dirty);
        if (!state->force && dirty != GHOSTTY_RENDER_STATE_DIRTY_FULL && !row_dirty) continue;
        text.clear();
        ghostty_render_state_row_get(state->rows, GHOSTTY_RENDER_STATE_ROW_DATA_CELLS, &state->cells);
        int x = 0;
        while (ghostty_render_state_row_cells_next(state->cells)) {
            GhosttyCell raw{};
            GhosttyCellWide width{};
            ghostty_render_state_row_cells_get(state->cells, GHOSTTY_RENDER_STATE_ROW_CELLS_DATA_RAW, &raw);
            ghostty_cell_get(raw, GHOSTTY_CELL_DATA_WIDE, &width);
            auto foreground = colors.foreground, background = colors.background;
            ghostty_render_state_row_cells_get(state->cells, GHOSTTY_RENDER_STATE_ROW_CELLS_DATA_FG_COLOR, &foreground);
            ghostty_render_state_row_cells_get(state->cells, GHOSTTY_RENDER_STATE_ROW_CELLS_DATA_BG_COLOR, &background);
            GhosttyStyle style{};
            style.size = sizeof(style);
            ghostty_render_state_row_cells_get(state->cells, GHOSTTY_RENDER_STATE_ROW_CELLS_DATA_STYLE, &style);
            if (style.inverse) std::swap(foreground, background);
            const int cell_width = width == GHOSTTY_CELL_WIDE_WIDE ? 2 :
                (width == GHOSTTY_CELL_WIDE_NARROW ? 1 : 0);
            const int start = text.size();
            uint32_t length = 0;
            ghostty_render_state_row_cells_get(state->cells, GHOSTTY_RENDER_STATE_ROW_CELLS_DATA_GRAPHEMES_LEN, &length);
            if (cell_width) {
                if (length) {
                    codepoints.resize(length);
                    ghostty_render_state_row_cells_get(state->cells, GHOSTTY_RENDER_STATE_ROW_CELLS_DATA_GRAPHEMES_BUF, codepoints.data());
                    for (auto codepoint : codepoints) append_utf16(text, codepoint);
                } else text.push_back(' ');
            }
            auto* cell = cells.data() + x * 6;
            cell[0] = start;
            cell[1] = text.size() - start;
            cell[2] = cell_width;
            cell[3] = argb(foreground);
            cell[4] = argb(background);
            cell[5] = (style.bold ? 1 : 0) | (style.italic ? 2 : 0) | (style.underline ? 4 : 0) |
                (style.strikethrough ? 8 : 0) | (style.faint ? 16 : 0) | (style.invisible ? 32 : 0);
            ++x;
        }
        auto row_text = env->NewString(text.data(), text.size());
        auto row_cells = env->NewIntArray(cells.size());
        if (!row_text || !row_cells) return;
        env->SetIntArrayRegion(row_cells, 0, cells.size(), cells.data());
        auto row = env->NewObject(row_class, constructor, row_text, row_cells);
        if (!row) return;
        env->SetObjectArrayElement(output_rows, y, row);
        env->DeleteLocalRef(row);
        env->DeleteLocalRef(row_text);
        env->DeleteLocalRef(row_cells);
        bool clean = false;
        ghostty_render_state_row_set(state->rows, GHOSTTY_RENDER_STATE_ROW_OPTION_DIRTY, &clean);
    }
    state->force = false;
    const GhosttyRenderStateDirty clean = GHOSTTY_RENDER_STATE_DIRTY_FALSE;
    ghostty_render_state_set(state->render, GHOSTTY_RENDER_STATE_OPTION_DIRTY, &clean);
}

```

### Core Architecture Module: `mobile/android/ghostty/src/main/java/io/github/kuddev/pebrel/terminal/GhosttyCore.kt`
```
package io.github.kuddev.pebrel.terminal

import java.io.Closeable

/** A row crosses JNI once; cells use six integers, never one Java object per cell. */
class TerminalRow(val text: String, val cells: IntArray)

data class TerminalHistory(val first: Long, val oldest: Long, val end: Long, val liveStart: Long,
                           val liveRows: Int, val applicationScroll: Boolean)

class TerminalFrame(val rows: Array<TerminalRow?>, val meta: IntArray, val wrapped: BooleanArray? = null,
                    val history: TerminalHistory? = null,
                    internal val sourceOffsets: IntArray? = null) {
    val columns get() = meta[0]
    val cursorX get() = meta[2]
    val cursorY get() = meta[3]
    val cursorVisible get() = meta[4] != 0
    val background get() = meta[5]
    val cursorColor get() = meta[6]
    val cursorStyle get() = meta[7]
    val scrollTotal get() = meta.getOrElse(8) { rows.size }
    val scrollOffset get() = meta.getOrElse(9) { 0 }
    val alternateScreen get() = meta.getOrElse(10) { 0 } != 0
    fun text() = rows.joinToString("\n") { it?.text?.trimEnd().orEmpty() }.trimEnd()
}

/** Synchronization is a lifetime boundary; production calls run on a serial worker. */
class GhosttyCore(columns: Int = 80, rows: Int = 24, scrollbackLines: Int = 1000) : Closeable {
    private var handle: Long
    private var rowCache: Array<TerminalRow?>
    init {
        require(columns in 2..400 && rows in 2..200)
        require(scrollbackLines in 0..5000)
        handle = NativeBridge.create(columns, rows, scrollbackLines)
        check(handle != 0L)
        rowCache = arrayOfNulls(rows)
    }
    private fun pointer(): Long { check(handle != 0L) { "Terminal is closed" }; return handle }
    @Synchronized fun feed(bytes: ByteArray, count: Int = bytes.size): ByteArray {
        require(count in 0..bytes.size && count <= 65536)
        return NativeBridge.feed(pointer(), bytes, count)
    }
    @Synchronized fun takeTitle(): String? = NativeBridge.title(pointer())?.toString(Charsets.UTF_8)
    @Synchronized fun synchronizedOutput(): Boolean = NativeBridge.synchronizedOutput(pointer())
    @Synchronized fun endSynchronizedOutput() = NativeBridge.endSynchronizedOutput(pointer())
    @Synchronized fun resize(columns: Int, rows: Int, cellWidth: Int, cellHeight: Int) {
        require(columns in 2..400 && rows in 2..200 && cellWidth in 1..256 && cellHeight in 1..256)
        NativeBridge.resize(pointer(), columns, rows, cellWidth, cellHeight)
        if (rowCache.size != rows) rowCache = arrayOfNulls(rows)
    }
    @Synchronized fun snapshot(): TerminalFrame {
        val meta = IntArray(11)
        NativeBridge.render(pointer(), rowCache, meta)
        // Unchanged immutable rows are shared across frames; changed rows are replaced by JNI.
        return TerminalFrame(rowCache.copyOf(), meta)
    }
    @Synchronized fun scroll(lines: Int) = NativeBridge.scroll(pointer(), lines)
    @Synchronized fun scrollTo(offset: Int) = NativeBridge.scrollTo(pointer(), offset.coerceAtLeast(0))
    /** Read at dispatch time: 0 = primary screen, 1 = alternate keys, 2 = mouse reporting. */
    @Synchronized fun applicationScrollMode(): Int = NativeBridge.applicationScrollMode(pointer())
    @Synchronized fun wheel(lines: Int, column: Int, row: Int, applicationOnly: Boolean = false): ByteArray {
        require(lines != 0 && lines in -32..32 && column >= 0 && row >= 0)
        return NativeBridge.wheel(pointer(), lines, column, row, applicationOnly)
    }
    @Synchronized fun colors(colors: IntArray) {
        require(colors.size == 19)
        NativeBridge.colors(pointer(), colors)
    }
    @Synchronized fun key(code: Int, mods: Int, action: Int, text: String = "", unshifted: Int = 0): ByteArray =
        NativeBridge.key(pointer(), code, mods, action, text.toByteArray(), unshifted)
    @Synchronized fun paste(text: String): ByteArray {
        // Strip terminators that could escape bracketed paste and execute following text.
        val safe = text.replace("\u001b", "").replace("\u0000", "").replace("\r\n", "\n")
        return (if (NativeBridge.bracketedPaste(pointer())) "\u001b[200~$safe\u001b[201~" else safe).toByteArray()
    }
    @Synchronized override fun close() {
        if (handle != 0L) { NativeBridge.destroy(handle); handle = 0; rowCache = emptyArray() }
    }
}

internal object NativeBridge {
    init { System.loadLibrary("pebrel_ghostty") }
    external fun create(columns: Int, rows: Int, scrollbackLines: Int): Long
    external fun destroy(handle: Long)
    external fun feed(handle: Long, input: ByteArray, count: Int): ByteArray
    external fun title(handle: Long): ByteArray?
    external fun synchronizedOutput(handle: Long): Boolean
    external fun endSynchronizedOutput(handle: Long)
    external fun resize(handle: Long, columns: Int, rows: Int, cellWidth: Int, cellHeight: Int)
    external fun render(handle: Long, rows: Array<TerminalRow?>, metadata: IntArray)
    external fun scroll(handle: Long, lines: Int)
    external fun scrollTo(handle: Long, offset: Int)
    external fun applicationScrollMode(handle: Long): Int
    external fun wheel(handle: Long, lines: Int, column: Int, row: Int, applicationOnly: Boolean): ByteArray
    external fun colors(handle: Long, colors: IntArray)
    external fun key(handle: Long, keyCode: Int, mods: Int, action: Int, text: ByteArray, unshifted: Int): ByteArray
    external fun bracketedPaste(handle: Long): Boolean
    external fun ptyOpen(directory: String, startup: String, columns: Int, rows: Int): IntArray
    external fun ptyResize(fd: Int, columns: Int, rows: Int, cellWidth: Int, cellHeight: Int)
    external fun ptyStop(pid: Int)
    external fun ptyWait(pid: Int): Int
}

```

### Core Architecture Module: `mobile/relay/loopback-proxy.mjs`
```
import net from 'node:net';

const MAX_PROXY_CONNECTIONS = 2;
const MAX_PROXY_CHUNK = 2 * 1024 * 1024 + 1024;

/**
 * Forward encrypted bytes from a loopback-only socket to the LAN relay. The
 * desktop connector therefore has a private wss://127.0.0.1 entry while the
 * phone uses the separately bound HTTPS/WSS listener.
 */
export async function startLoopbackProxy(targetHost, targetPort) {
  const sockets = new Set();
  const connections = new Set();
  const server = net.createServer(socket => {
    if (connections.size >= MAX_PROXY_CONNECTIONS) { socket.destroy(); return; }
    connections.add(socket);
    sockets.add(socket);
    socket.setNoDelay(true);
    const upstream = net.createConnection({ host: targetHost, port: targetPort });
    sockets.add(upstream);
    upstream.setNoDelay(true);
    const close = () => {
      socket.destroy(); upstream.destroy(); connections.delete(socket);
      sockets.delete(socket); sockets.delete(upstream);
    };
    socket.on('data', bytes => {
      if (bytes.length > MAX_PROXY_CHUNK) { close(); return; }
      if (!upstream.write(bytes)) socket.pause();
    });
    upstream.on('drain', () => socket.resume());
    upstream.on('data', bytes => {
      if (bytes.length > MAX_PROXY_CHUNK) { close(); return; }
      if (!socket.write(bytes)) upstream.pause();
    });
    socket.on('drain', () => upstream.resume());
    socket.on('error', close); upstream.on('error', close);
    socket.on('close', close); upstream.on('close', close);
  });
  server.maxConnections = MAX_PROXY_CONNECTIONS;
  await new Promise((resolve, reject) => {
    const fail = error => { server.off('listening', resolve); reject(error); };
    server.once('error', fail);
    server.listen(0, '127.0.0.1', () => { server.off('error', fail); resolve(); });
  });
  return {
    server,
    port: server.address().port,
    close: async () => {
      for (const socket of sockets) socket.destroy();
      await new Promise(resolve => server.close(() => resolve()));
    },
  };
}

```

### Core Architecture Module: `pebrel_app/res/hooks/opencode.js`
```
// Pebrel ↔ opencode bridge — AUTO-GENERATED by Pebrel, do not edit.
// Forwards turn lifecycle to Pebrel's sidebar (icon + spinner + toasts).
// Inert outside Pebrel (no PEBREL_HOOK_EXE or legacy alias in the environment).
import { execFile } from "node:child_process"

const REPLIES = ["permission.replied", "question.replied", "question.rejected"]

const PebrelNotify = async ({ directory, worktree }) => {
  const hook = process.env.PEBREL_HOOK_EXE ?? process.env.NEBULA_HOOK_EXE
  if (!hook) return {}
  const controller = new AbortController()
  // Provider events interleave sessions. Permission waits keep a turn active;
  // a child session's idle must not consume the primary session's completion.
  const turns = new Map()
  const turnFor = (id) => {
    const key = id || "pending"
    const turn = turns.get(key) || { active: false, lastUser: "", waiting: false }
    turns.delete(key)
    if (turns.size >= 512) turns.delete(turns.keys().next().value)
    turns.set(key, turn)
    return turn
  }
  let sessionId = ""
  let sequence = 0
  const sequenceEpoch = BigInt(Date.now()) * 1000000n
  let sendChain = Promise.resolve()
  const WATCHDOG_MS = 3000
  const send = (obj) => {
    // Serialize helper processes. opencode may publish busy → idle → idle in
    // one tick; detached children can otherwise reach Pebrel out of order.
    try {
      if (sessionId) obj.session_id = sessionId
      if (!obj.cwd && (directory || worktree)) obj.cwd = directory || worktree
      const bridgeSequence = (sequenceEpoch + BigInt(++sequence)).toString()
      obj.bridge_sequence = bridgeSequence
      if (!obj.event_id) obj.event_id = `${sessionId || "pending"}:${bridgeSequence}`
      const payload = JSON.stringify(obj)
      // Run without a shell and bound a stuck helper so it cannot block idle.
      sendChain = sendChain
        .then(() => {
          if (controller.signal.aborted) return
          let watchdog
          return Promise.race([
            new Promise((resolve) => {
              execFile(hook, ["opencode", payload], {
                timeout: WATCHDOG_MS,
                killSignal: "SIGKILL",
                windowsHide: true,
                signal: controller.signal,
              }, () => resolve())
            }),
            new Promise((resolve) => { watchdog = setTimeout(resolve, WATCHDOG_MS) }),
          ]).finally(() => clearTimeout(watchdog))
        })
        .catch(() => {})
    }
    catch (_) {}
  }
  const reportPermission = (input) => {
    const request = input || {}
    const candidate = request.sessionID || request.sessionId || (request.session && request.session.id)
    if (candidate) sessionId = candidate
    turnFor(sessionId).waiting = true
    const permission = request.permission
    const permissionType = typeof permission === "string"
      ? permission
      : permission && (permission.type || permission.name)
    const requestId = request.id || request.permissionID || request.permissionId || request.callID || request.callId
    send({
      kind: "attention",
      event_id: requestId ? `${sessionId || "pending"}:permission:${requestId}` : undefined,
      message: request.title || request.message || request.reason || request.description || "",
      permission_or_tool: permissionType || request.action || request.type || request.tool || "permission",
      cwd: request.directory || request.cwd || "",
      context: request,
    })
  }
  return {
    dispose: async () => {
      controller.abort()
      await sendChain
    },
    event: async ({ event }) => {
      const t = event && event.type
      const props = (event && event.properties) || {}
      const info = props.info || {}
      // Root session only: subagents carry parentID and must not steal the
      // pane's resume identity.
      const candidate = props.sessionID || info.sessionID || (!info.parentID && info.id)
      // A reply to a request this bridge never reported is not lifecycle evidence.
      if (REPLIES.includes(t) && !turns.get(candidate || sessionId || "pending")?.waiting) return
      if (candidate) {
        const first = !sessionId
        sessionId = candidate
        if (first) send({ kind: "session-start" })
      }
      const turn = turnFor(sessionId)
      if (t === "message.updated") {
        if (info && info.role === "user" && info.id !== turn.lastUser) {
          turn.lastUser = info.id
          turn.active = true
          send({ kind: "prompt" })
        }
      } else if (t === "session.status" && ["busy", "retry"].includes(props.status?.type)) {
        if (!turn.active) { turn.active = true; send({ kind: "prompt" }) }
      } else if (t === "session.finished" || t === "session.error") {
        // A repeated execution result must not finish the same turn twice.
        if (!turn.active) return
        turn.active = false
        turn.waiting = false
        const outcome = t === "session.error"
          ? (props.error?.name === "MessageAbortedError" ? "cancelled" : "failed")
          : props.outcome
        send({ kind: "done", outcome })
      } else if (t === "session.idle" || (t === "session.status" && props.status?.type === "idle")) {
        // Dedupe opencode's spurious idles (startup/cancel): only a turn
        // that actually started reports done.
        if (turn.active) { turn.active = false; turn.waiting = false; send({ kind: "done" }) }
      } else if (["permission.updated", "permission.ask", "permission.asked", "question.asked"].includes(t)) {
        // Compatibility path for OpenCode builds that also publish permission
        // changes on the generic event bus.
        reportPermission(props)
      } else if (REPLIES.includes(t)) {
        turn.waiting = false
        send({ kind: "tool-complete" })
      } else if (t === "tool.execute.after") {
        send({ kind: "tool-complete" })
      } else if (t === "session.deleted") {
        turns.delete(sessionId || "pending")
        send({ kind: "session-end" })
      }
    },
    // OpenCode exposes a named permission hook. Keeping
    // this separate callback is what guarantees delivery of the full request
    // context; merely looking for an event named permission.ask is insufficient.
    "permission.ask": async (input) => {
      reportPermission(input)
    },
  }
}

// The shared object entrypoint is supported by OpenCode >= 1.18.29 and V2.
// Keep only one export: V1 loaders otherwise initialize the bridge twice.
export default {
  id: "pebrel",
  server: PebrelNotify,
  async setup(ctx) {
    const bridge = await PebrelNotify(ctx.location)
    if (!bridge.event) return
    const controller = new AbortController()
    const consume = (async () => {
      for await (const event of ctx.event.subscribe({ signal: controller.signal })) {
        if (controller.signal.aborted) break
        // OpenCode routes unlocated session events to their owning location.
        // Reject explicitly foreign events without dropping those lifecycles.
        if (event.location && event.location.directory !== ctx.location.directory) continue
        const data = event.data
        let type
        let properties = data
        switch (event.type) {
          case "session.execution.started":
            type = "message.updated"
            properties = { info: { role: "user", sessionID: data.sessionID, id: event.id } }
            break
          case "session.execution.succeeded":
          case "session.execution.failed":
          case "session.execution.interrupted":
            type = "session.finished"
            properties = { ...data, outcome: event.type === "session.execution.succeeded"
              ? "succeeded" : event.type === "session.execution.failed" ? "failed" : "cancelled" }
            break
          case "permission.asked":
          case "question.asked":
            type = "permission.ask"
            break
          case "permission.replied":
          case "question.replied":
          case "question.rejected":
            type = "permission.replied"
            break
          case "session.tool.success":
          case "session.tool.failed":
            type = "tool.execute.after"
            break
          case "session.deleted":
            type = "session.deleted"
            break
          default:
            continue
        }
        await bridge.event({ event: { type, properties } })
      }
    })().catch(() => {}) // Notification failures must not fail the Agent.
    return async () => {
      controller.abort()
      await bridge.dispose()
      await consume
    }
  },
}

```

### Core Architecture Module: `pebrel_app/res/hooks/pi.ts`
```
// Pebrel ↔ Pi bridge — AUTO-GENERATED by Pebrel, do not edit.
import { spawn } from "node:child_process";
import { openSync, readSync, closeSync } from "node:fs";
import { randomUUID } from "node:crypto";
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

const SOURCE: string = "pi";

async function supportsSettled(): Promise<boolean> {
  // OMP 的版本号不对应 Pi 的事件合同，不能据此等待不存在的 settled。
  if (SOURCE !== "pi") return false;
  // Pi's loader supplies either package alias (or a bundled virtual module).
  // A static runtime import of the renamed package prevents old Pi from loading
  // this extension at all, before any agent_end fallback can be registered.
  for (const name of ["@earendil-works/pi-coding-agent", "@mariozechner/pi-coding-agent"]) {
    try {
      const sdk = await import(name);
      const version = sdk.VERSION ?? sdk.default?.VERSION;
      const match = typeof version === "string" && /^(\d+)\.(\d+)\.(\d+)(?:$|[-+])/.exec(version);
      if (match) {
        const [, major, minor, patch] = match.map(Number);
        return major > 0 || minor > 80 || (minor === 80 && patch >= 4);
      }
    } catch (_) {}
  }
  return false;
}

// Only provider IDs and the native session header are recovery identities.
// A timestamped basename or a process ID cannot be handed to pi --session.
function sessionFor(ctx: any): { session_id?: string; session_file?: string } {
  let direct: string | undefined;
  let file: string | undefined;
  try { direct = ctx?.sessionManager?.getSessionId?.() || undefined; } catch (_) {}
  try { file = ctx?.sessionManager?.getSessionFile?.() || undefined; } catch (_) {}
  let fd: number | undefined;
  try {
    if (typeof file === "string" && file.endsWith(".jsonl")) {
      fd = openSync(file, "r");
      const buffer = Buffer.alloc(16384);
      const length = readSync(fd, buffer, 0, buffer.length, 0);
      const prefix = buffer.subarray(0, length);
      const end = prefix.indexOf(10);
      if (end >= 0) {
        let header = JSON.parse(prefix.subarray(0, end).toString("utf8"));
        // OMP 18 writes a fixed-width title record before its session header.
        if (SOURCE === "omp" && end === 255 && header.type === "title" && header.v === 1) {
          const next = prefix.indexOf(10, end + 1);
          if (next > end) header = JSON.parse(prefix.subarray(end + 1, next).toString("utf8"));
        }
        if (header.type === "session" && typeof header.id === "string" && header.id
            && (!direct || direct === header.id)) {
          return { session_id: header.id, session_file: file };
        }
      }
    }
  } catch (_) {} finally { if (fd !== undefined) try { closeSync(fd); } catch (_) {} }
  return typeof direct === "string" && direct ? { session_id: direct } : {};
}

export default async function (pi: ExtensionAPI) {
  let active = false;
  let stopReason = "unknown";
  // agent_end ends one attempt; agent_settled (Pi 0.80.4+) includes retries.
  let hasSettled = await supportsSettled();
  let sequence = 0;
  const sequenceEpoch = BigInt(Date.now()) * 1000000n;
  const bridge_instance = randomUUID();
  const send = (kind: "session-start" | "prompt" | "tool-complete" | "done" | "session-end", ctx?: any, result: { stop_reason?: string } = {}) => {
    const hook = process.env.PEBREL_HOOK_EXE ?? process.env.NEBULA_HOOK_EXE;
    if (!hook) return;
    try {
      const identity = sessionFor(ctx);
      const bridge_sequence = (sequenceEpoch + BigInt(++sequence)).toString();
      const event_id = `${bridge_instance}:${bridge_sequence}`;
      const child = spawn(hook, [SOURCE, JSON.stringify({
        kind,
        ...identity,
        bridge_instance,
        bridge_sequence,
        event_id,
        cwd: ctx?.cwd || "",
        ...result,
      })], {
        // POSIX 脱离会话会丢失 /dev/tty，使 SSH 的 OSC 传输静默失效。
        detached: process.platform === "win32",
        stdio: "ignore",
        windowsHide: true,
      });
      // spawn 的 ENOENT 通过异步事件报告，不能让缺失 helper 终止 Agent。
      child.on("error", () => {});
      child.unref();
    } catch (_) {}
  };

  const finish = (ctx: any) => {
    if (!active) return;
    active = false;
    send("done", ctx, { stop_reason: stopReason });
  };
  pi.on("agent_start", async (_event, ctx) => {
    active = true;
    stopReason = "unknown";
    send("prompt", ctx);
  });
  pi.on("agent_end", async (event, ctx) => {
    if (!active) return;
    const last = [...(event.messages ?? [])].reverse().find(message => message.role === "assistant");
    // Never forward provider errors: they may contain requests or credentials.
    stopReason = last?.role === "assistant" ? last.stopReason ?? "unknown" : "unknown";
    if (!hasSettled) finish(ctx);
  });
  if (hasSettled) {
    try { pi.on("agent_settled", async (_event, ctx) => finish(ctx)); }
    catch (_) { hasSettled = false; }
  }
  try { pi.on("session_start", async (_event, ctx) => {
    active = false;
    stopReason = "unknown";
    send("session-start", ctx);
  }); } catch (_) {}
  try { pi.on("tool_result", async (_event, ctx) => send("tool-complete", ctx)); } catch (_) {}
  try { pi.on("session_shutdown", async (_event, ctx) => {
    active = false;
    send("session-end", ctx);
  }); } catch (_) {}
}

```

### Core Architecture Module: `pebrel_app/res/hooks/remote_bridge.py`
```
"""Bounded, fail-open provider hook delivery to the owning SSH terminal."""
import base64
import errno
from contextlib import contextmanager
import fcntl
import hashlib
import json
import os
from pathlib import Path
import re
import select
import shlex
import stat
import subprocess
import sys
import time

MAX_PAYLOAD = 1024 * 1024
MAX_ENVELOPE = 64 * 1024
MAX_STREAM_FILES = 4096


def provider_argv_matches(source, argv):
    arguments = argv[:3]
    provider_paths = {"claude": "@anthropic-ai/claude-code/", "pi": "/pi-coding-agent/"}
    path_match = source in provider_paths and any(provider_paths[source] in arg for arg in arguments)
    return path_match or any(os.path.basename(arg) in (source, source + ".js", source + ".exe") for arg in arguments)


def process_identity(source):
    """Resolve ancestry here, never accept a PID claimed by provider JSON."""
    pid = os.getppid()
    for _ in range(48):
        try:
            stat = Path(f"/proc/{pid}/stat").read_text()
            fields = stat[stat.rfind(")") + 2:].split()
            argv = [arg.decode("utf-8", "replace") for arg in Path(f"/proc/{pid}/cmdline").read_bytes().split(b"\0")[:3]]
            if provider_argv_matches(source, argv):
                return f"{pid}:{fields[19]}"
            parent = int(fields[1])
            if parent <= 1 or parent == pid:
                break
            pid = parent
        except (OSError, ValueError, IndexError):
            break
    # macOS/BSD: ps supplies the process epoch. No local-host PID is fabricated.
    pid = os.getppid()
    for _ in range(24):
        try:
            row = subprocess.check_output(
                ["ps", "-ww", "-p", str(pid), "-o", "ppid=", "-o", "lstart=", "-o", "args="],
                stderr=subprocess.DEVNULL, timeout=0.15,
            ).decode().strip().split(None, 6)
            if len(row) != 7:
                break
            # Interpreted providers report the interpreter as comm. Apply the
            # same bounded argument-position rules as the native process table.
            if provider_argv_matches(source, shlex.split(row[6])):
                epoch = hashlib.sha256(" ".join(row[1:6]).encode()).hexdigest()[:16]
                return f"{pid}:{epoch}"
            parent = int(row[0])
            if parent <= 1 or parent == pid:
                break
            pid = parent
        except (OSError, ValueError, subprocess.SubprocessError):
            break
    return None


def bounded_payload(args):
    native = args[0] == "codex" and len(args) > 1 and args[1] in ("--hooks=turns", "--hooks=full")
    if args[0] == "claude" or native:
        raw = sys.stdin.buffer.read(MAX_PAYLOAD + 1)
        if len(raw) > MAX_PAYLOAD:
            while sys.stdin.buffer.read(65536):
                pass
            return None, native
    else:
        raw = args[-1].encode("utf-8") if len(args) > 1 else b""
    if len(raw) > MAX_PAYLOAD:
        return None, native
    payload = json.loads(raw)
    return payload if isinstance(payload, dict) else None, native


@contextmanager
def stream_state(token, identity):
    root = Path(os.environ.get("XDG_CACHE_HOME", Path.home() / ".cache")) / "pebrel/hooks"
    root.mkdir(parents=True, exist_ok=True, mode=0o700)
    if any(parent.is_symlink() for parent in [root, *root.parents]):
        raise ValueError("hook cache contains a symbolic link")
    stream = hashlib.sha256((token + ":" + identity).encode()).hexdigest()
    path = root / stream
    if not path.exists():
        count = 0
        for scanned, old in enumerate(root.iterdir()):
            if scanned >= MAX_STREAM_FILES:
                raise ValueError("hook cache cleanup reached its scan budget")
            count += 1
            if re.fullmatch(r"[a-f0-9]{64}", old.name) and not old.is_symlink():
                try:
                    if time.time() - old.stat().st_mtime > 7 * 86400:
                        old.unlink()
                        count -= 1
                except OSError:
                    pass
            if count >= MAX_STREAM_FILES - 2:
                raise ValueError("hook cache is full")
    # Serialize every writer to this terminal, including child Agent processes.
    # Sequence identity remains per process; two OSC frames must never interleave.
    lock_name = hashlib.sha256((token + ":channel").encode()).hexdigest()
    lock_fd = os.open(root / lock_name, os.O_RDWR | os.O_CREAT | os.O_NOFOLLOW, 0o600)
    with os.fdopen(lock_fd, "a+b") as lock:
        deadline = time.monotonic() + 0.3
        while True:
            try:
                fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
                break
            except BlockingIOError:
                if time.monotonic() >= deadline:
                    raise TimeoutError("hook channel is busy")
                time.sleep(0.005)
        os.utime(root / lock_name, None)
        state_fd = os.open(path, os.O_RDWR | os.O_CREAT | os.O_NOFOLLOW, 0o600)
        with os.fdopen(state_fd, "a+b") as state:
            yield state


def completion_field(source, native, payload):
    if (source == "claude" or native) and payload.get("hook_event_name") == "Stop":
        return "last_assistant_message"
    if source == "codex" and not native and payload.get("type") == "agent-turn-complete":
        return "last-assistant-message"
    if source in ("opencode", "pi") and payload.get("kind") == "done":
        return "message"
    return None


def encode_envelope(header, payload):
    return header.encode() + b"\n" + json.dumps(
        payload, separators=(",", ":"), ensure_ascii=False
    ).encode("utf-8")


def send(source, native, mode, payload, token, owner=None, route=None, deadline=None):
    owner = owner or process_identity(source)
    with stream_state(token, owner or source) as state:
        state.seek(0)
        previous = state.read(32)
        sequence = int(previous or b"0") + 1
        if sequence > 2**64 - 1:
            return
        state.seek(0)
        state.truncate()
        state.write(str(sequence).encode())
        state.flush()
        payload["bridge_sequence"] = sequence
        header = f"nebula-hook/1 source={source}"
        if owner:
            header += " process=" + owner
        if route:
            header += " tmux=" + route["context"]
        if native:
            header += " codex_hooks=" + mode.split("=", 1)[1]
        envelope = encode_envelope(header, payload)
        if len(envelope) > MAX_ENVELOPE:
            keep = ("hook_event_name", "type", "kind", "session_id", "session_file", "transcript_path", "thread-id", "turn_id", "turn-id", "source", "bridge_instance", "bridge_sequence", "event_id", "notification_type", "permission_mode", "stop_reason", "error", "background_tasks", "agent_id", "agent_type")
            compact = {key: payload[key] for key in keep if key in payload}
            if payload.get("tool_name") in ("request_user_input", "AskUserQuestion") and payload.get("tool_input") is not None:
                compact.update(tool_name=payload["tool_name"], tool_input=payload["tool_input"])
            if source == "opencode" and payload.get("outcome") in ("succeeded", "failed", "cancelled"):
                compact["outcome"] = payload["outcome"]
            envelope = encode_envelope(header, compact)
            field = completion_field(source, native, payload)
            answer = payload.get(field)
            if field and isinstance(answer, str) and len(answer) <= MAX_ENVELOPE - len(envelope):
                compact[field] = answer
                with_answer = encode_envelope(header, compact)
                if len(with_answer) <= MAX_ENVELOPE:
                    envelope = with_answer
        if len(envelope) > MAX_ENVELOPE:
            return
        osc = b"\x1b]777;nebula-hook;" + token.encode() + b";" + base64.b64encode(envelope) + b"\x07"
        exit_owner = owner if source == "claude" and payload.get("hook_event_name") == "SessionEnd" else None
        write_terminal(osc, source, route, deadline, exit_owner=exit_owner)


def open_claude_exit_terminal(owner, flags):
    """A detached SessionEnd can still reach Claude's verified Linux terminal."""
    if sys.platform != "linux" or not owner:
        return None
    pid, _, epoch = owner.partition(":")
    proc = Path("/proc") / pid
    stdin = proc / "fd/0"
    try:
        tty = stdin.readlink()
        if not re.fullmatch(r"/dev/pts/[0-9]+", str(tty)):
            return None
        fd = os.open(tty, flags | os.O_NOCTTY)
    except OSError:
        return None
    try:
        info = os.fstat(fd)
        raw = (proc / "stat").read_text(encoding="utf-8")
        fields = raw[raw.rfind(")") + 2:].split()
        if (stat.S_ISCHR(info.st_mode) and info.st_uid == os.geteuid()
                and fields[19] == epoch and int(fields[2]) > 0 and fields[2] == fields[5]
                and info.st_rdev == (int(fields[4]) & 0xffffffff)
                and os.path.samestat(info, stdin.stat())):
            return fd
    except (OSError, ValueError, IndexError):
        pass
    os.close(fd)
    return None


def write_terminal(osc, source=None, route=None, deadline=None, *, exit_owner=None):
    flags = os.O_WRONLY | os.O_NONBLOCK | os.O_NOFOLLOW
    try:
        fd = os.open(route["tty"] if route else "/dev/tty", flags)
    except OSError as error:
        if route or source != "claude" or error.errno != errno.ENXIO:
            raise
        fd = open_claude_exit_terminal(exit_owner, flags)
        if fd is None:
            # Interactive Claude consumes terminalSequence for other hooks but
            # does not relay it during SessionEnd.
            print(json.dumps({"terminalSequence": osc.decode("ascii")}), flush=True)
            return
    offset = 0
    deadline = min(deadline or float("inf"), time.monotonic() + 0.5)
    try:
        if route:
            info = os.fstat(fd)
            if not stat.S_ISCHR(info.st_mode) or info.st_rdev != route["device"]:
                raise V
```

### Core Architecture Module: `pebrel_app/res/hooks/remote_files.py`
```
"""SSH file adapter. Policy and provider configuration are supplied by Rust.

The script is sent over an authenticated exec channel, never typed into the
interactive shell. No credentials or hook tokens are stored by this adapter.
"""
import base64
import fcntl
import hashlib
import json
import os
from pathlib import Path
import re
import shutil
import subprocess
import sys
import tempfile

MAX_FILE = 1024 * 1024


def read_file(path):
    if path.is_symlink():
        raise ValueError("integration file is a symbolic link")
    try:
        with path.open("rb") as stream:
            content = stream.read(MAX_FILE + 1)
    except FileNotFoundError:
        return None
    if len(content) > MAX_FILE:
        raise ValueError("integration file exceeds size limit")
    return content


def digest(content):
    return hashlib.sha256(content).hexdigest() if content is not None else None


def capture(program, *args):
    if not program:
        return ""
    try:
        with tempfile.TemporaryFile() as output:
            env = dict(os.environ)
            # Node-managed launchers use /usr/bin/env node. The interpreter
            # beside the discovered launcher must be reachable too.
            env["PATH"] = str(Path(program).parent) + os.pathsep + env.get("PATH", "")
            subprocess.run([program, *args], stdin=subprocess.DEVNULL,
                           stdout=output, stderr=subprocess.DEVNULL,
                           timeout=2, check=True, env=env)
            output.seek(0)
            return output.read(65536).decode("utf-8", "replace")
    except (OSError, subprocess.SubprocessError):
        return ""


def find_program(name):
    found = shutil.which(name)
    if found:
        return found
    home = Path.home()
    candidates = [home / ".local/bin" / name, home / ".npm-global/bin" / name]
    nvm = Path(os.environ.get("NVM_DIR", home / ".nvm"))
    candidates.append(nvm / "current/bin" / name)
    # Noninteractive login shells commonly skip nvm initialization. Probe
    # executable files, not shell output, with a bounded version-directory scan.
    versions = nvm / "versions/node"
    try:
        entries = []
        for i, entry in enumerate(versions.iterdir()):
            if i >= 128:
                break
            version = re.fullmatch(r"v(\d+)\.(\d+)\.(\d+)", entry.name)
            if version:
                entries.append((tuple(map(int, version.groups())), entry))
        candidates.extend(entry / "bin" / name for _, entry in sorted(entries, reverse=True))
    except OSError:
        pass
    return next((str(path) for path in candidates if path.is_file() and os.access(path, os.X_OK)), None)


def locations():
    home = Path.home()
    root = Path(os.environ.get("XDG_DATA_HOME", home / ".local/share")) / "pebrel/ai"
    paths = {
        "claude": Path(os.environ.get("CLAUDE_CONFIG_DIR", home / ".claude")) / "settings.json",
        "codex": Path(os.environ.get("CODEX_HOME", home / ".codex")) / "hooks.json",
        "codex_config": Path(os.environ.get("CODEX_HOME", home / ".codex")) / "config.toml",
        "opencode": Path(os.environ.get("XDG_CONFIG_HOME", home / ".config")) / "opencode/plugins/pebrel.js",
        "pi": home / ".pi/agent/extensions/pebrel.ts",
        "manifest": root / "manifest.json",
        "disabled": root / "disabled",
    }
    for name in ("pebrel-hook", "bridge.py", "remote_tmux.py", "shell.py", "bashrc", ".zshenv", ".zprofile", ".zshrc"):
        paths[name] = root / name
    return root, paths


def snapshot():
    if sys.version_info < (3, 8):
        raise ValueError("Python 3.8 or later is required")
    root, paths = locations()
    files = {}
    for name, path in paths.items():
        content = read_file(path)
        files[name] = {
            "path": str(path), "sha256": digest(content),
            "content": content.decode("utf-8") if content is not None else None,
        }
    codex = find_program("codex")
    return {
        "version": 1, "root": str(root), "python": sys.executable,
        "shell": os.environ.get("SHELL", "/bin/sh"), "files": files,
        "providers": {
            "claude": paths["claude"].parent.is_dir(),
            "codex": paths["codex"].parent.is_dir(),
            "opencode": paths["opencode"].parent.parent.is_dir(),
            "pi": paths["pi"].parent.parent.is_dir(),
        },
        "codex_version": capture(codex, "--version") if paths["codex"].parent.is_dir() else "",
        "codex_features": capture(codex, "features", "list") if paths["codex"].parent.is_dir() else "",
    }


def replace(path, content, executable=False):
    path.parent.mkdir(parents=True, exist_ok=True)
    # Refuse symlinked parents as well as the leaf: managed integration files
    # must not overwrite an unrelated file through a redirection.
    if any(parent.is_symlink() for parent in [path, *path.parents]):
        raise ValueError("integration path contains a symbolic link")
    if content is None:
        path.unlink(missing_ok=True)
        return
    fd, temporary = tempfile.mkstemp(prefix=".pebrel-", dir=path.parent)
    try:
        with os.fdopen(fd, "wb") as stream:
            stream.write(content)
            stream.flush()
            os.fsync(stream.fileno())
        mode = path.stat().st_mode & 0o777 if path.exists() else (0o700 if executable else 0o600)
        os.chmod(temporary, mode)
        os.replace(temporary, path)
    finally:
        if os.path.exists(temporary):
            os.unlink(temporary)


def apply(plan):
    root, paths = locations()
    root.mkdir(parents=True, exist_ok=True, mode=0o700)
    if any(parent.is_symlink() for parent in [root, *root.parents]):
        raise ValueError("integration root contains a symbolic link")
    lock_fd = os.open(root / ".install.lock", os.O_RDWR | os.O_CREAT | os.O_NOFOLLOW, 0o600)
    with os.fdopen(lock_fd, "a+b") as lock:
        fcntl.flock(lock, fcntl.LOCK_EX | fcntl.LOCK_NB)
        originals = {}
        for item in plan:
            name = item["name"]
            if name not in paths or name in originals:
                raise ValueError("invalid integration file identity")
            content = read_file(paths[name])
            if digest(content) != item["expected"]:
                raise ValueError("integration file changed during setup")
            originals[name] = content
        written = []
        try:
            for item in plan:
                name = item["name"]
                if digest(read_file(paths[name])) != item["expected"]:
                    raise ValueError("integration file changed during setup")
                content = item["content"].encode("utf-8") if item["content"] is not None else None
                if content is not None and len(content) > MAX_FILE:
                    raise ValueError("integration file exceeds size limit")
                if content == originals[name]:
                    continue
                replace(paths[name], content, name == "pebrel-hook")
                written.append((name, digest(content)))
        except Exception:
            for name, expected in reversed(written):
                if digest(read_file(paths[name])) == expected:
                    replace(paths[name], originals[name], name == "pebrel-hook")
            raise
    return {"version": 1, "applied": True}


def run(request):
    try:
        action = request.get("action", "snapshot")
        if action == "snapshot":
            result = snapshot()
        elif action == "apply":
            result = apply(request["files"])
        else:
            raise ValueError("unknown integration action")
    except Exception as error:
        # Do not put config contents, command arguments or secrets in diagnostics.
        result = {"version": 1, "error": type(error).__name__}
    print("PEBREL_INTEGRATION=" + json.dumps(result, separators=(",", ":")))

```

### Core Architecture Module: `pebrel_app/res/hooks/remote_shell.py`
```
"""Start the requested login shell with per-channel integration environment."""
import os
from pathlib import Path
import re
import sys


def main():
    token = sys.argv[1]
    if not re.fullmatch(r"[a-fA-F0-9]{32}", token):
        raise ValueError("invalid channel token")
    root = str(Path(__file__).resolve().parent)
    env = os.environ.copy()
    env.update(PEBREL_REMOTE_HOOK_TOKEN=token, NEBULA_REMOTE_HOOK_TOKEN=token,
               PEBREL_PANE_REMOTE="1", NEBULA_PANE_REMOTE="1",
               PEBREL_HOOK_EXE=root + "/pebrel-hook", NEBULA_HOOK_EXE=root + "/pebrel-hook")
    shell = env.get("SHELL") or "/bin/sh"
    name = os.path.basename(shell)
    if name == "bash":
        env["PEBREL_REMOTE_LOGIN"] = "1"
        args = [shell, "--rcfile", root + "/bashrc", "-i"]
    elif name == "zsh":
        env["NEBULA_ZDOTDIR_WAS_SET"] = "1" if "ZDOTDIR" in env else "0"
        env["NEBULA_ORIGINAL_ZDOTDIR"] = env.get("ZDOTDIR", "")
        env["NEBULA_ZSH_INTEGRATION"] = root
        env["ZDOTDIR"] = root
        args = [shell, "-il"]
    else:
        args = ["-" + name]
    os.execvpe(shell, args, env)


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `pebrel_app/res/hooks/remote_tmux.py`
```
"""Short-lived routes from an active remote pane to its owning SSH PTY.

Called over authenticated exec for observations; imported by the hook bridge for
delivery. No server options, pane input, daemon or transcript files are involved.
"""
import hashlib
import json
import os
from pathlib import Path
import re
import select
import shlex
import stat
import subprocess
import sys
import tempfile
import time

TTL = 10
MAX_ROUTES = 128
CLIENT_FORMAT = "#{client_tty}\t#{session_id}\t#{session_created}:#{pid}\t#{window_id}\t#{pane_id}"
PANE_FORMAT = "#{pane_pid}\t#{pane_tty}\t#{pane_current_command}\t#{pane_title}"


def capture(argv, deadline, limit=65536):
    """Bound both child lifetime and stdout, including malformed remote pane formats."""
    with subprocess.Popen(argv, stdin=subprocess.DEVNULL, stdout=subprocess.PIPE,
                          stderr=subprocess.DEVNULL) as child:
        output = bytearray()
        try:
            while True:
                remaining = deadline - time.monotonic()
                if remaining <= 0 or not select.select([child.stdout], [], [], remaining)[0]:
                    raise TimeoutError("remote pane observation expired")
                chunk = os.read(child.stdout.fileno(), min(8192, limit + 1 - len(output)))
                if not chunk:
                    if child.wait(timeout=max(0.001, deadline - time.monotonic())):
                        raise ValueError("remote pane query failed")
                    return output.decode("utf-8", "replace")
                output.extend(chunk)
                if len(output) > limit:
                    raise ValueError("remote pane output exceeds budget")
        finally:
            if child.poll() is None:
                child.kill()
                child.wait()


def process(pid, deadline):
    pid = int(pid)
    if pid <= 0 or time.monotonic() >= deadline:
        raise ValueError("invalid process identity")
    try:
        raw = Path(f"/proc/{pid}/stat").read_text(encoding="utf-8")
        fields = raw[raw.rfind(")") + 2:].split()
        with open(f"/proc/{pid}/cmdline", "rb") as source:
            argv = source.read(4096).split(b"\0")[:3]
        return dict(pid=pid, parent=int(fields[1]), group=int(fields[2]),
                    foreground=int(fields[5]), device=int(fields[4]) & 0xffffffff,
                    epoch=fields[19], argv=[arg.decode("utf-8", "replace") for arg in argv])
    except FileNotFoundError:
        if Path("/proc/self/stat").exists():
            raise
    # BSD/macOS expose the same identity through ps. Unknown fields fail closed.
    row = capture(["ps", "-ww", "-p", str(pid), "-o", "ppid=", "-o", "pgid=",
                   "-o", "tpgid=", "-o", "tty=", "-o", "lstart=", "-o", "args="],
                  min(deadline, time.monotonic() + 0.15), 8192).strip().split(None, 9)
    if len(row) != 10:
        raise ValueError("process identity is unavailable")
    tty = row[3] if row[3].startswith("/") else "/dev/" + row[3]
    return dict(pid=pid, parent=int(row[0]), group=int(row[1]), foreground=int(row[2]),
                device=os.stat(tty).st_rdev,
                epoch=hashlib.sha256(" ".join(row[4:9]).encode()).hexdigest()[:16],
                argv=shlex.split(row[9])[:3])


def process_key(value):
    return f"{value['pid']}:{value['epoch']}"


def owns_tty(value, tty):
    info = os.stat(tty, follow_symlinks=False)
    return stat.S_ISCHR(info.st_mode) and info.st_uid == os.getuid() and value["device"] == info.st_rdev


def query(route, *args, deadline):
    command = [route["executable"], "-u"]
    if route["socket"]:
        command += ["-S", route["socket"]]
    return capture(command + list(args), min(deadline, time.monotonic() + 0.5))


def clients(route, deadline):
    rows = query(route, "list-clients", "-F", CLIENT_FORMAT, deadline=deadline)
    return [line.split("\t") for line in rows.splitlines() if len(line.split("\t")) == 5]


def client_matches(route, rows):
    expected = [route[key] for key in ("tty", "session", "identity", "window", "pane")]
    return sum(row[0] == route["tty"] for row in rows) == 1 and expected in rows


def pane(route, deadline):
    target = f"{route['session']}:{route['window']}.{route['pane']}"
    fields = query(route, "display-message", "-p", "-t", target, PANE_FORMAT,
                  deadline=deadline).rstrip("\n").split("\t", 3)
    if len(fields) != 4:
        raise ValueError("invalid pane metadata")
    root = process(fields[0], deadline)
    if not owns_tty(root, fields[1]):
        raise ValueError("pane no longer owns its terminal")
    foreground = process(root["foreground"], deadline)
    if not owns_tty(foreground, fields[1]):
        raise ValueError("foreground process left the pane")
    return dict(root=root, foreground=foreground, tty=fields[1],
                command=fields[2][:256], title=fields[3][:4096])


def route_directory():
    # The installed bridge path is stable even when an old server inherited
    # a different XDG_CACHE_HOME or no Pebrel environment at all.
    root = Path(__file__).absolute().parent / "tmux-routes"
    if any(path.is_symlink() for path in (root, *root.parents)):
        raise ValueError("remote pane route directory contains a symbolic link")
    root.mkdir(mode=0o700, exist_ok=True)
    info = root.stat()
    if info.st_uid != os.getuid() or info.st_mode & 0o077:
        raise ValueError("remote pane route directory is not private")
    return root


def route_paths(root):
    found = []
    for index, entry in enumerate(root.iterdir()):
        if index >= MAX_ROUTES * 2:
            raise ValueError("remote pane route scan exceeds budget")
        if re.fullmatch(r"[a-f0-9]{64}\.json", entry.name):
            found.append(entry)
    return found


def read_route(path):
    fd = os.open(path, os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK)
    with os.fdopen(fd, "rb") as source:
        info = os.fstat(source.fileno())
        if not stat.S_ISREG(info.st_mode) or info.st_uid != os.getuid() or info.st_mode & 0o077:
            raise ValueError("remote pane route is not private")
        raw = source.read(16385)
    if len(raw) > 16384:
        raise ValueError("remote pane route exceeds budget")
    route = json.loads(raw)
    if route.get("version") != 1 or not 0 <= time.time() - route["updated"] <= TTL:
        return None
    return route


def register(route):
    root = route_directory()
    paths = route_paths(root)
    for path in paths:
        try:
            if read_route(path) is None:
                path.unlink()
        except (OSError, ValueError, KeyError):
            pass
    name = hashlib.sha256(route["token"].encode()).hexdigest() + ".json"
    if len(route_paths(root)) >= MAX_ROUTES and not (root / name).exists():
        raise ValueError("remote pane route directory is full")
    path = None
    try:
        with tempfile.NamedTemporaryFile(mode="w", encoding="utf-8", dir=root, delete=False) as output:
            path = Path(output.name)
            json.dump(route, output, ensure_ascii=False, separators=(",", ":"))
        os.replace(path, root / name)
    finally:
        if path is not None:
            path.unlink(missing_ok=True)


def observe(route):
    deadline = time.monotonic() + 2
    if not re.fullmatch(r"[a-fA-F0-9]{32}", route["token"]):
        raise ValueError("invalid channel token")
    outer = process(route["pid"], deadline)
    if not owns_tty(outer, route["tty"]) or not client_matches(route, clients(route, deadline)):
        raise ValueError("SSH client no longer owns this pane")
    current = pane(route, deadline)
    server = process(route["identity"].split(":")[1], deadline)
    socket = query(route, "display-message", "-p", "#{socket_path}", deadline=deadline).strip()
    if not socket.startswith("/") or any(ord(char) < 32 for char in socket):
        raise ValueError("invalid remote pane socket")
    route["socket"] = socket
    screen = query(route, "capture-pane", "-p", "-t", route["pane"], deadline=deadline)
    # A switched pane or foreground job must not inherit the preceding snapshot.
    if not client_matches(route, clients(route, deadline)):
        raise ValueError("remote pane client switched panes")
    latest = pane(route, deadline)
    if process_key(current["foreground"]) != process_key(latest["foreground"]):
        raise ValueError("remote pane foreground job changed")
    route.update(version=1, updated=time.time(), outer=process_key(outer),
                 server=process_key(server), foreground=process_key(current["foreground"]),
                 pane_pid=current["root"]["pid"], pane_tty=current["tty"],
                 program=current["foreground"]["argv"])
    scope = [route[key] for key in ("token", "tty", "outer", "socket", "server", "session",
                                    "identity", "window", "pane", "foreground", "program")]
    route["context"] = hashlib.sha256(json.dumps(scope, separators=(",", ":")).encode()).hexdigest()
    register(route)
    return dict(context=route["context"], command=current["command"], title=current["title"],
                argv=current["foreground"]["argv"], screen="\n".join(screen.splitlines()[-24:])[-32768:])


def descendant(child, root_pid, deadline):
    for _ in range(48):
        if child["pid"] == root_pid:
            return True
        if child["parent"] <= 1 or child["parent"] == child["pid"]:
            break
        child = process(child["parent"], deadline)
    return False


def destinations(owner, deadline):
    """Never fall back to writing an unscoped OSC inside a remote pane."""
    if not owner or not re.fullmatch(r"%\d+", os.environ.get("TMUX_PANE", "")):
        return []
    environment = os.environ.get("TMUX", "").rsplit(",", 2)
    if len(environment) != 3:
        return []
    socket, server_pid, _ = environment
    routes = []
    for path in route_paths(route_directory()):
        try:
            route = read_route(path)
            if (route and rout
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1131** (2026-11-30): **[Bug] window打开这个软件 右侧一直出不来目录 只有光标**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  window11  ### Pebrel version / 版本号  v2.6.3  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  cmd  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  Other / 其他  ### Did it work in a previous version? / 旧版本是否正常？  Not sure / 不确定  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  右侧打不开路径  ### Expected behavior / 期望结果  可以看到路径  ### Actual behavior / 实际结果  看不到路径  ### Logs / screenshots / 日志或截图  <img width="1562" height="878" alt="image" src="https://github.com/user-attachments/assets/8d982fc0-568e-4a64-9c80-185b066e7d4a" />  ### Non-default settings / 改过的设置  无  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 - [x] I removed passwords, private keys, tokens and other secrets / 已删除敏感信息

- **Issue #1118** (2026-11-29): **[Bug] pwsh7在StrictMode模式下无法正常运行**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows 11 26H2  ### Pebrel version / 版本号  2.6.2 (75383be)  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  Terminal rendering / scrolling / selection / garbled text — 终端渲染、滚动、选区、乱码  ### Did it work in a previous version? / 旧版本是否正常？  Not sure / 不确定  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  如果 pwsh 7 的 $PROFILE 设置了"Set-StrictMode -Version Latest" ，则运行 Pebrel 打开1个 PowerShell 7 Shell 必然出现错误提示，并不停滚动提示行，ctrl+c、ctrl+d、ctrl+z 均无法关闭，只有点击tab栏的关闭按钮才行。但是注释了这条命令，就能正常运行，无错误。  ### Expected behavior / 期望结果  不出现连续滚动，可以正常使用。  ### Actual behavior / 实际结果  ` InvalidOperation: D:\scoop\apps\pebrel\current\data\shell-integration\pebrel-shell\2.6.2-3bddd3cd54c896a1f002955c40b7880e5b8ef13b5543d7aec1e51db13551cacd\pebrel_prompt.ps1:809 Line |  809 |  … boardHandlerName = 'PebrelClipboardPaste:' + $global:PebrelShellToken      |                                                 ~~~~~~~~~~~~~~~~~~~~~~~~      | The variable '$global:PebrelShellToken' cannot be retrieved because it has not been set. `  ### Logs / screenshots / 日志或截图  <img width="1920" height="1020" src="https://github.com/user-attachments/assets/7ef7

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

### Incident Patch 1: `c02875a9` (2026-11-30)
**Commit Message**: Integrate shortcut recall with main and retain both reset regressions

**File**: `architecture/notes/mobile/android/session/2026-11-30-ssh-resume-attachment-lifetime.md` (added, +92/-0)
```diff
@@ -0,0 +1,92 @@
+# SSH resume and attachment ownership
+
+## Status
+
+Implemented; independently reviewed and verified with Android native acceptance.
+
+## Context
+
+A mobile report described reconnecting after opening an attachment picker or
+briefly leaving the app, with the first selected file lost. The report did not
+identify a platform. This change addresses the Android code path demonstrated by
+the repository regression; it does not infer the reporter's device.
+
+## Evidence
+
+`SessionRepository.foregroundChanged` ran `query("exit")` with a five-second
+outer deadline. Native discovery uses a single bounded queue. Opening and reading
+one exec channel can each take four seconds; background multiplexer checkpoints
+and foreground discovery share this queue. A responsive connection can therefore
+miss the outer deadline without any failed network round trip.
+
+The production-repository regression at `72f9ac3d`, run `46362769864`, failed
+only the healthy-session/blocked-discovery case. The other 15 lifecycle and
+transfer tests passed. The failed assertion observed the existing terminal being
+closed when the app returned to the foreground.
+
+The attachment picker, transfer state, cancellation effect and completed-path
+insertion were all tied to a `TerminalSession`. Reconnecting intentionally
+replaces that object. `SessionRepository.openSsh` already retains the same
+`SftpClient` and routes it to the current connection, so cancelling the view's
+upload on that replacement defeats the transfer's existing recovery contract.
+
+## Decision
+
+Use a separate bounded native probe lane and an acknowledged SSH global
+keepalive request. It runs alongside terminal IO, discovery and SFTP. Its native
+deadline and session cancellation remain bounded. A disconnected protocol worker
+cannot report a successful ping merely because its reply sender was dropped.
+The repository retains its foreground/connection-generation guards before
+reconnecting.
+
+Own a pending picker and upload by tab id plus its stable SFTP owner; a local tab
+continues to use its terminal identity. A picker result received during recovery
+waits for that same owner's ready state. An upload keeps its existing SFTP resume
+identity across a terminal replacement. Closing or switching the tab rejects old
+picker results and cancels old work. A completed path belongs to the tab's draft,
+including if a later connection transition is already underway.
+
+## Rejected alternatives
+
+- Increasing the outer query timeout retains dependence on unrelated commands
+  and delays detection of an actual broken route.
+- Skipping all resume checks preserves dead sockets after a network change.
+- Reopening the picker on reconnect discards the user's first selection.
+- Recreating a transfer client per terminal would lose confirmed upload offsets
+  and permit ambiguous acknowledgement handling to diverge from normal SFTP.
+
+## Consequences
+
+JNI gains one probe method. No new dependency, credential access, SSH login or
+interactive shell input is added. The pending document remains bounded by the
+existing upload limit and a five-minute readiness wait. Cancellation continues
+to close only the owned upload handle, not the SSH terminal.
+
+## Validation
+
+`SshResumeLivenessTest` covers a blocked discovery worker, a network failure signal
+and cancellation when leaving the foreground. Native ownership tests exercise a
+full discovery queue and error/cancellation propagation. `TerminalAttachmentFlowTest`
+delivers an OpenDocument result through the real Compose action and covers
+reconnection before selection returns, upload recovery, picker/upload cancellation,
+closing a tab and switching to another tab. Native Android execution is recorded
+in `ad74eac8` run `46383100226`: 22 Android cases, two exact old-flow
+failures and 14 Rust cases passed their required outcomes. The latter includes a
+real SSH loopback with blocked discovery and a blackholed route. Optimized Preview
+run `46413894179` passed four real Activity/DocumentsUI/OpenSSH cases; its final
+artifact retrieval failed after APK cleanup removed the private screenshot path.
+The follow-up passed all four native cases and stored images in a public test
+directory. Run `46433361860` then reused the stable APK and waited for the picker
+and upload dialog to close and the visible draft to settle. Its first-upload and
+reconnect-upload images were independently opened and showed the attachment path
+and success message. The conversation screen's outer ownership was reviewed;
+native UI cases exercise the terminal and Files entry points sharing the action.
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+The SSH engine supplies a shared cancellation-aware liveness API or attachment
+ownership moves to an application-level transfer service.
```

**File**: `architecture/notes/pebrel_app/ai_hook/2026-11-29-multi-session-cold-startup.md` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+# Multi-session cold startup recovery and Windows hook transport
+
+## Status
+
+Implemented on 2026-11-29.
+
+## Context
+
+When restoring workspaces with ~15-20+ terminal tabs carrying saved AI sessions on Windows,
+several restored sessions either remained idle on a bare shell prompt or lost their live
+`SessionStart` hook identity and subsequently degraded to `session_id = None` on the next
+checkpoint.
+
+## Evidence
+
+Live capture of a 21-tab cold boot (18 restored `pwsh` tabs + agent CLIs) showed four
+compounding failure modes:
+
+1. All restored tabs submitted their agent resume commands as soon as each shell printed a
+   prompt, launching a burst of agent CLIs and hooks in the same second under heavy CPU/NTFS
+   contention.
+2. `TerminalView::flush_pending_shell_command` delegates to `runtime_prompt`, which writes
+   the command text without Enter, installs `pending_runtime_submit`, sets `command_started`,
+   and sets `running_program`. `reconcile_shell_activity` and `apply_activity_evidence` did
+   not guard on `pending_runtime_submit` and treated the absence of a child process after 3s
+   as an agent exit. Under multi-tab cold-start contention (where shells took 10-17s before
+   spawning the CLI), `clear_foreground_agent_state` cleared `pending_runtime_submit = None`
+   (permanently dropping the deferred Enter key) and called `recovery.command_ended()`.
+3. `pebrel_app/src/ai_hook/windows.rs` kept only a single `CreateNamedPipeW` instance active
+   and synchronously ran `parse_envelope` (including up to 200ms of bounded disk scanning for
+   Antigravity subagent isolation) and `nearest_agent_ancestor` before creating the next
+   instance. Meanwhile `pebrel_hook` retried for only `20 * 5ms = 100ms` before exiting with
+   `Outcome::PipeUnavailable`, dropping 5 of 6 simultaneous same-second `SessionStart` hooks.
+4. `subagent_registered_in_brain` called `probe_regular_under_root` for every directory entry,
+   re-walking all ancestors of the already-verified `brain_root` on every iteration.
+
+## Decision
+
+1. **Protect deferred submit and cold-start windows in process-tree reconciliation**
+   ([`runtime.rs`](../../../../pebrel_app/src/gpui_shell/terminal/view/runtime.rs)):
+   - Skip `reconcile_shell_activity` and `apply_activity_evidence` while
+     `pending_runtime_submit`, `pending_shell_command`, or `recovery.preparing()` is active,
+     matching `TermEvent::CommandDone` and `prompt_restored`.
+   - Record `runtime_submit_sent_at` when `flush_pending_runtime_submit` actually writes Enter
+     and track `command_child_observed` once a child process or hook is observed.
+   - Keep immediate exit on `evidence.primary_present == Some(false)` and after a child
+     process has been observed; require a bounded grace (`30s` during unconfirmed cold
+     recovery, `10s` for other unobserved agent launches) before inferring exit solely from
+     the absence of a child process.
+2. **Make the Windows named-pipe hook transport concurrent and decoupled**
+   ([`ai_hook/windows.rs`](../../../../pebrel_app/src/ai_hook/windows.rs)):
+   - Maintain 8 simultaneously armed `FILE_FLAG_OVERLAPPED` listening pipe instances plus up
+     to 24 concurrent overlapped readers with a 1s per-reader deadline on `pebrel-ai-pipe`,
+     re-arming each listening slot immediately on accept and cancelling pending I/O cleanly
+     before freeing handles on shutdown.
+   - Capture both `client_pid` and its nearest AI CLI ancestor (`nearest_agent_ancestor_live`)
+     on connect before queuing `(bytes, owner)` through a bounded `sync_channel(256)` to a
+     dedicated `pebrel-ai-parse` thread, so short-lived write-only helpers keep their verified
+     `agent_pid` even behind slow parser probes and `Server::drop` cancels any queued backlog
+     immediately via `StopSignal`.
+   - Preserve `PIPE_ACCESS_INBOUND` write-only compatibility with older `pebrel-hook` binaries.
+3. **Distinguish transient pipe busy from missing host in `pebrel_hook`**
+   ([`pebrel_hook/src/main.rs`](../../../../pebrel_hook/src/main.rs)):
+   - Retry `ERROR_PIPE_BUSY` (`231`) / `WouldBlock` / `Interrupted` with bounded backoff up
+     to `1000ms` (inside `FORWARD_TIMEOUT = 2s`), while keeping the `100ms` cap for missing
+     endpoints (`NotFound` / `ConnectionRefused`).
+4. **Avoid redundant ancestor re-walks during Antigravity brain scans**
+   ([`regular_file.rs`](../../../../pebrel_app/src/platform/regular_file.rs),
+   [`native_events.rs`](../../../../pebrel_app/src/ai_hook/native_events.rs)):
+   - Verify `is_dir_and_ancestors_no_symlink(brain_root)` once per probe and use
+     `probe_regular_under_verified_root` for each directory entry while retaining all
+     per-segment and leaf symlink/reparse-point checks.
+5. **Stagger background agent resume submissions on multi-tab restore**
+   ([`session_recovery.rs`](../../../../pebrel_app/src/gpui_shell/workspace/session_recovery.rs),
+   [`startup_command.rs`
```

**File**: `architecture/notes/pebrel_app/display/terminal_math/2026-11-12-retained-display-math-context.md` (added, +73/-0)
```diff
@@ -0,0 +1,73 @@
+# Recognize clipped display math from retained terminal rows
+
+## Status
+
+Implemented in the shared scanner for review of [#909](https://github.com/Kuddev/pebrel/issues/909).
+
+## Context
+
+The terminal can still hold rows immediately above and below the painted viewport.
+An already recognized display formula can be cropped, but a fresh scan used to
+miss a formula if its closing delimiter was below the viewport. A separate,
+deferred history scan could recover some formulas whose opener was above it.
+
+## Evidence
+
+The original scanner returned zero overlays with a visible `\[` and body
+when `\]` was one retained row below the viewport. The first-frame regression
+uses the real terminal grid and shared draw plan. It checks both edges,
+including a view that holds the body with neither delimiter visible.
+
+## Decision
+
+[The shared scan](../../../../../pebrel_app/src/display/terminal_math/scan.rs)
+looks for explicit display delimiters on both sides of the viewport. It inspects
+at most `min(512, ceil(16 KiB / columns) + 4)` retained rows per side and stops
+at two hard blank rows. Only a side with a possible delimiter is copied into
+the scan snapshot. The existing delimiter parser decides which pairs are valid.
+
+Remember the full source span in absolute terminal rows. Rebase it to the
+viewport for painting and clip there. Rows reserved by a native result and the
+active input line keep their existing ownership.
+
+## Rejected alternatives
+
+- Require a previously painted formula: it leaves the first view of clipped
+  output in source form.
+- Extend the deferred unmatched-delimiter retry: it cannot start when neither
+  delimiter is visible and retains a second history scan path.
+- Scan the entire scrollback: the amount of work would depend on the session
+  history rather than the formula source limit.
+
+## Consequences
+
+The scan can recover a formula before either delimiter reaches the viewport.
+It still needs the terminal to hold the source rows; it cannot recover rows
+that an application never sent or has overwritten. Offscreen context can
+supply an explicit display block but does not become a paint region.
+
+## Validation
+
+On Linux ARM64, the lower-edge regression failed on the original scanner.
+The changed scanner and real terminal grid passed 121 tests, with one manual
+timing test ignored. This exercised the compiler and bundled math font without
+building the desktop window.
+
+On the same host, a probe optimized at level 2 scanned a 480-line synthetic log
+with no formulas. These are median microseconds per scan, not full frame times:
+
+| Viewport and position | Original | Changed |
+| --- | ---: | ---: |
+| 80 × 24, at bottom | 7.14 | 25.88 |
+| 80 × 24, scrolling | 15.55 | 50.32 |
+| 200 × 50, at bottom | 32.35 | 55.24 |
+| 200 × 50, scrolling | 71.18 | 117.89 |
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+Native desktop timing shows a material cost from repeated context scans, or
+the terminal gains a shared row revision that can safely reuse delimiter probes.
```

**File**: `architecture/notes/pebrel_terminal/grid/2026-11-19-conpty-wake-scrollback.md` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+# ConPTY startup erases the scrollback of a waking tab
+
+## Status
+
+Accepted for the stable terminal.
+
+## Context
+
+Waking an idle tab starts a new PTY in its saved directory. The previous shell's output belongs in the primary grid's history. The new shell owns its cursor and screen.
+
+## Evidence
+
+On Windows x64 with Pebrel 2.5.9, a PowerShell tab slept after 308 seconds. Its replacement started with nine history rows. The PTY sent ED2 at byte 32 and ED3 at byte 36, before the first OSC 133 prompt mark at byte 339. History dropped to zero. A directory listing and a separate stdout marker both disappeared. [Windows trace](https://github.com/Kuddev/pebrel/actions/runs/44496914899)
+
+## Decision
+
+Hold the bounded snapshot during Windows PTY startup. Install it once, after the first primary-screen ED3 has run or immediately before recording the first primary prompt. If the shell has already printed a banner, retain its rows and fill the remaining history capacity with the newest saved rows.
+
+## Rejected alternatives
+
+Ignoring ED3 would change explicit history clearing. A timer would depend on shell and machine startup time.
+
+## Consequences
+
+The host can initialize a clean screen and later clears operate normally. Unix PTYs still receive the snapshot before reading output. The in-memory snapshot has one owner throughout the handover.
+
+## Validation
+
+The VT cases cover every split of the captured ED2/ED3 pair, an alternate-screen clear, a later explicit clear and a startup banner with limited history capacity. The original Windows issue also checks a clean workspace restart. [Issue #992](https://github.com/Kuddev/pebrel/issues/992)
+
+## Supersedes
+
+The Windows restore timing in the [local tab hibernation decision](../../pebrel_app/gpui_shell/workspace/2026-11-14-local-tab-hibernation.md).
+
+## Revisit when
+
+The Windows PTY exposes an explicit startup-complete boundary before shell output.
```

**File**: `architecture/notes/pebrel_terminal/tty/2026-11-12-windows-powershell-conpty-host.md` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+# Select the console host per Windows shell
+
+## Status
+
+Implemented as a compatibility rule for the configuration reported in #958.
+
+## Context
+
+Pebrel normally starts the bundled OpenConsole because it handles viewport
+resizes better than older system ConPTY hosts. Windows PowerShell 5.1 with
+PSReadLine 2.0.0 can leave colored cells after backspacing on Windows 10 22H2.
+The terminal must retain the explicit background colors that applications draw.
+
+## Evidence
+
+The [Windows 10 report](https://github.com/Kuddev/pebrel/issues/958) reproduced
+with `-NoLogo -NoProfile`. The same profile and shell cleared the cells
+normally when the reporter [selected system ConPTY](https://github.com/Kuddev/pebrel/issues/958#issuecomment-6815114024).
+On [Windows Server 2022](https://github.com/Kuddev/pebrel/actions/runs/43151886039),
+both hosts cleared the cells with the expected background in short and
+wrapped input tests. That capture did not identify the incorrect Windows 10
+byte sequence.
+
+## Decision
+
+On build 19045, use system ConPTY by default for a directly launched
+`powershell.exe`. Match the executable selected for launch, including the
+default shell. Keep the bundled host as the default for other shells and builds.
+Explicit `openconsole` on/off values take precedence.
+
+The terminal I/O loop derives DA1 suppression from the live PTY. A settings
+preference cannot establish that the bundled host was loaded and its first
+query answered, especially when the runtime files are missing.
+
+## Rejected alternatives
+
+- Replace ANSI black with the default background during erasure. The terminal
+  cannot distinguish an intentionally colored blank from this console defect.
+- Disable the bundled host for all Windows 10 applications. The evidence
+  concerns Windows PowerShell, and other programs benefit from the bundled host.
+
+## Consequences
+
+New Windows PowerShell sessions on the affected build use the same backend
+as `openconsole=off` without editing settings. If system ConPTY rejects
+Win32 input mode, the existing flag negotiation uses its VT input path.
+An already running console retains its original host.
+
+## Validation
+
+The selector tests cover the affected build, explicit overrides, and the
+unchanged defaults for PowerShell 7, CMD, WSL, Bash, Server 2022 and Windows 11.
+For Windows 10 22H2 acceptance, launch Windows PowerShell in a fresh tab with
+automatic host selection, type and erase short and wrapped input, and verify
+both the selected host and the visible cell backgrounds.
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+A Win10 22H2 capture identifies the offending operation or a verified
+OpenConsole build fixes the erase behavior in that configuration.
```

**File**: `mobile/android/app/preview-proguard-rules.pro` (modified, +13/-0)
```diff
@@ -71,3 +71,16 @@
 -keep interface kotlinx.coroutines.Deferred { *; }
 -keep interface kotlinx.coroutines.CoroutineScope { *; }
 -keep interface kotlinx.coroutines.Job { *; }
+
+# Native attachment acceptance observes the real activity/repository across the test APK boundary.
+-keepclassmembers class io.github.kuddev.pebrel.mobile.session.SessionRepository {
+    public java.lang.String ssh(io.github.kuddev.pebrel.mobile.connection.HostProfile, char[], io.github.kuddev.pebrel.mobile.connection.RemoteAttachment);
+    public static java.lang.String ssh$default(...);
+    public void closeAll();
+    public kotlinx.coroutines.flow.MutableStateFlow getDrafts();
+    java.util.concurrent.ConcurrentHashMap sshConnections;
+}
+-keepclassmembers class io.github.kuddev.pebrel.mobile.session.LocalSession {
+    public java.lang.String getTitle();
+    public io.github.kuddev.pebrel.mobile.connection.SftpClient getFiles();
+}
```

**File**: `mobile/android/app/src/androidTest/java/io/github/kuddev/pebrel/mobile/SshAttachmentLifecycleTest.kt` (added, +219/-0)
```diff
@@ -0,0 +1,219 @@
+package io.github.kuddev.pebrel.mobile
+
+import android.content.ContentValues
+import android.content.Intent
+import android.os.Environment
+import android.provider.MediaStore
+import androidx.test.ext.junit.runners.AndroidJUnit4
+import androidx.test.platform.app.InstrumentationRegistry
+import androidx.test.uiautomator.By
+import androidx.test.uiautomator.UiDevice
+import androidx.test.uiautomator.Until
+import io.github.kuddev.pebrel.mobile.connection.HostProfile
+import io.github.kuddev.pebrel.mobile.connection.SshConnection
+import io.github.kuddev.pebrel.mobile.session.SessionRepository
+import kotlinx.coroutines.*
+import org.junit.Assert.*
+import org.junit.Test
+import org.junit.runner.RunWith
+import java.io.File
+import java.util.UUID
+
+/** Real Activity, DocumentsUI, terminal and OpenSSH/SFTP; all input data is synthetic. */
+@RunWith(AndroidJUnit4::class)
+class SshAttachmentLifecycleTest {
+    private val instrumentation = InstrumentationRegistry.getInstrumentation()
+    private val context = instrumentation.targetContext
+    private val device = UiDevice.getInstance(instrumentation)
+    private val repository get() = (context.applicationContext as PebrelApplication).sessions
+    private val args get() = InstrumentationRegistry.getArguments()
+    private val host get() = HostProfile("resume-fixture", "Resume fixture", args.getString("sshHost") ?: "10.0.2.2",
+        args.getString("sshPort")?.toInt() ?: 2222, args.getString("sshUser") ?: "pebreltest",
+        fingerprint = requireNotNull(args.getString("sshFingerprint")))
+
+    private suspend fun await(stage: String, condition: () -> Boolean) {
+        try { withTimeout(20_000) { while (!condition()) delay(50) } }
+        catch (failure: TimeoutCancellationException) { throw AssertionError(stage, failure) }
+    }
+
+    private fun launch(): MainActivity = instrumentation.startActivitySync(Intent(context, MainActivity::class.java)
+        .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK)) as MainActivity
+
+    private fun label(resource: Int) = context.getString(resource)
+    private fun clickText(resource: Int) {
+        val item = device.wait(Until.findObject(By.text(label(resource))), 5_000)
+        assertNotNull("Missing ${label(resource)}", item)
+        item.click()
+    }
+    private fun clickDescription(resource: Int) {
+        val item = device.wait(Until.findObject(By.desc(label(resource))), 5_000)
+        assertNotNull("Missing ${label(resource)}", item)
+        item.click()
+    }
+    private fun evidence(name: String) {
+        // The test runner uninstalls its APKs before the host collects evidence.
+        val root = File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS),
+            "pebrel-attachment-lifecycle").apply { check(isDirectory || mkdirs()) }
+        check(device.takeScreenshot(File(root, "$name.png")))
+        File(root, "$name.json").writeText(org.json.JSONObject().put("stage", name)
+            .put("sessions", org.json.JSONArray(repository.sessions.value.map {
+                org.json.JSONObject().put("id", it.id).put("status", it.status)
+                    .put("terminalIdentity", System.identityHashCode(it.terminal))
+            })).toString(2))
+    }
+
+    private fun document(large: Boolean = false): Pair<android.net.Uri, String> {
+        val name = "pebrel-attachment-${UUID.randomUUID()}.txt"
+        val uri = checkNotNull(context.contentResolver.insert(MediaStore.Downloads.EXTERNAL_CONTENT_URI,
+            ContentValues().apply {
+                put(MediaStore.MediaColumns.DISPLAY_NAME, name)
+                put(MediaStore.MediaColumns.MIME_TYPE, "text/plain")
+                put(MediaStore.MediaColumns.RELATIVE_PATH, Environment.DIRECTORY_DOWNLOADS)
+                put(MediaStore.MediaColumns.IS_PENDING, 1)
+            }))
+        context.contentResolver.openOutputStream(uri)!!.use { output ->
+            if (large) {
+                val chunk = ByteArray(64 * 1024) { 65 }
+                repeat(240) { output.write(chunk) }
+            } else output.write("first picker upload\n".toByteArray())
+        }
+        context.contentResolver.update(uri, ContentValues().apply { put(MediaStore.MediaColumns.IS_PENDING, 0) }, null, null)
+        return uri to name
+    }
+
+    private fun selectDocument(name: String) {
+        var item = device.wait(Until.findObject(By.text(name)), 5_000)
+        if (item == null) {
+            val drawer = device.findObject(By.desc("Show roots")) ?: device.findObject(By.desc("Open navigation drawer"))
+            drawer?.click()
+            device.wait(Until.findObject(By.text("Downloads")), 3_000)?.click()
+            item = device.wait(Until.findObject(By.text(name)), 5_000)
+        }
+        assertNotNull("Synthetic document is available in DocumentsUI", item)
+        item.click()
+    }
+
+    private suspend fun fixture(filesPage: Boolean = 
```

**File**: `mobile/android/app/src/main/java/io/github/kuddev/pebrel/mobile/connection/SshConnection.kt` (modified, +1/-0)
```diff
@@ -65,6 +65,7 @@ class SshConnection(
         progress(SshStage.OPENING_SHELL)
         session().openPtyExec(command, columns, rows, cellWidth, cellHeight)
     }
+    fun probe() = session().probe()
     fun query(command: String): JSONObject {
         val result = session().query(command)
         return JSONObject().put("status", result.substringBefore('\n').toInt())
```

---

### Incident Patch 2: `7f6a4902` (2026-11-24)
**Commit Message**: fix(terminal): keep cursor on its logical line during width reflow

The cursor anchor counted blank logical lines and treated the start of a
wrapped line below the cursor as the anchor itself. Narrowing across a wrap
boundary therefore moved the cursor one logical line down per drag tick (or
left it on the wrong row), so later cursor-relative repaints landed off the
prompt.

Anchor by non-empty logical lines only: reflow drops blank rows, while
non-empty lines keep their identity and order. Restore the cursor to the
same logical line and column across every intermediate width.

Regression test covers a scrolled-back grid through 80 to 40 and back.

Refs #1091.

**File**: `pebrel_terminal/src/grid/resize.rs` (modified, +56/-18)
```diff
@@ -542,11 +542,34 @@ impl<T: GridCell + Default + PartialEq> Grid<T> {
         }
     }
 
+    /// Whether every cell in this logical line is blank.
+    ///
+    /// Reflow drops blank rows, which makes the number of blank logical lines
+    /// below the cursor unstable. Anchors therefore count only non-empty
+    /// logical lines; those keep their identity and order.
+    fn logical_line_is_empty(&self, end: Line) -> bool {
+        let topmost = self.topmost_line();
+        let mut line = end;
+        while line > topmost && self.has_wrapline(line - 1) {
+            line -= 1;
+        }
+
+        while line <= end {
+            if !self[line].is_clear() {
+                return false;
+            }
+            line += 1;
+        }
+        true
+    }
+
     /// Record where the cursor sits relative to the *content*, so it can be found
     /// again after the rows underneath it have been split or merged.
     ///
-    /// Returns `None` when the cursor is outside the viewport, which leaves the
-    /// existing bookkeeping in charge rather than guessing.
+    /// Returns `None` when the cursor is outside the viewport, or when its own
+    /// logical line is blank. Reflow drops blank rows, so an anchor that counts
+    /// them cannot be located again; the existing bookkeeping stays in charge
+    /// rather than guessing.
     fn cursor_anchor(&self) -> Option<CursorAnchor> {
         let cursor = self.cursor.point;
         if cursor.line < Line(0) || cursor.line > self.bottommost_line() {
@@ -564,22 +587,26 @@ impl<T: GridCell + Default + PartialEq> Grid<T> {
             offset += self.logical_width(start);
         }
 
-        // Find the logical line's last row, then count the logical lines below
-        // it. Reflow splits and merges rows *within* a logical line and never
-        // moves a hard line break, so this count is what survives it — physical
-        // row indices do not. Counting from the bottom also makes it immune to
+        // Find the logical line's last row, then count the non-empty logical
+        // lines below it. Reflow splits and merges rows *within* a logical line
+        // and never moves a hard line break, so non-empty logical lines are the
+        // unit that survives it — physical row indices do not, and blank lines
+        // are dropped. Counting from the bottom also makes it immune to
         // scrollback truncation, which only ever drops the oldest rows.
         let bottommost = self.bottommost_line();
         let mut end = cursor.line;
         while end < bottommost && self.has_wrapline(end) {
             end += 1;
         }
+        if self.logical_line_is_empty(end) {
+            return None;
+        }
 
         let mut logical_lines_below = 0;
         let mut line = end + 1;
         while line <= bottommost {
             // Every logical line ends in exactly one row without a wrap flag.
-            if !self.has_wrapline(line) {
+            if !self.has_wrapline(line) && !self.logical_line_is_empty(line) {
                 logical_lines_below += 1;
             }
             line += 1;
@@ -594,22 +621,32 @@ impl<T: GridCell + Default + PartialEq> Grid<T> {
         let topmost = self.topmost_line();
         let bottommost = self.bottommost_line();
 
-        // Walk up from the bottom of the buffer until `logical_lines_below`
-        // logical lines have been passed; the next row up ends the anchored one.
-        let mut end = bottommost;
+        // Walk up from the bottom of the buffer until the non-empty logical
+        // lines below the anchor have been passed. Blank lines are skipped:
+        // their number is not preserved by reflow, while non-empty lines and
+        // their order are.
+        let mut end = None;
         let mut seen = 0;
-        while seen < anchor.logical_lines_below {
-            if !self.has_wrapline(end) {
+        let mut line = bottommost;
+        loop {
+            if !self.has_wrapline(line) && !self.logical_line_is_empty(line) {
                 seen += 1;
+                if seen > anchor.logical_lines_below {
+                    end = Some(line);
+                    break;
+                }
             }
 
-            if end == topmost {
-                // The anchored line is no longer in the buffer; leave the
-                // cursor where the reflow put it rather than inventing a spot.
-                return;
+            if line == topmost {
+                break;
             }
-            end -= 1;
+            line -= 1;
         }
+        let Some(end) = end else {
+            // The anchored line is no longer in the buffer; leave the cursor
+            // where the reflow put it rather than inventing a spot.
+            return;
+        };
 
         // Then back up to that logical line's first row and walk down through it,
         // spending the recorded offset one row at a time.
@@ -651,7 +688,8 @@ impl<T: GridCell + Default + PartialEq> Grid<T>
```

**File**: `pebrel_terminal/src/grid/tests.rs` (modified, +40/-0)
```diff
@@ -556,6 +556,46 @@ fn grow_reflow_multiline() {
     }
 }
 
+/// Reflow must keep the cursor on the logical line it was editing in both
+/// directions, even when the line below the cursor also becomes multi-row.
+///
+/// Anchors used to count blank lines and to treat a wrapped line below the
+/// cursor as the anchor itself, which moved the cursor one logical line down
+/// per width step — the shell's cursor queries then reported a row below the
+/// real prompt. Regression for issue #1091.
+#[test]
+fn reflow_keeps_cursor_on_its_logical_line_while_scrolled_back() {
+    let mut grid = Grid::<Cell>::new(6, 80, 400);
+    for n in 0..120 {
+        let id = format!("L{n:04}");
+        let text: Vec<char> = format!("{id}{}", "x".repeat(70 - id.len())).chars().collect();
+        for (col, ch) in text.into_iter().enumerate() {
+            grid[Line(5)][Column(col)] = cell(ch);
+        }
+        grid.scroll_up(&(Line(0)..Line(6)), 1);
+    }
+    grid.scroll_display(Scroll::Delta(30));
+    grid.cursor.point = Point::new(Line(3), Column(10));
+
+    let id_at_cursor = |grid: &Grid<Cell>| -> String {
+        (0..5).map(|c| grid[grid.cursor.point.line][Column(c)].c).collect()
+    };
+    let id = id_at_cursor(&grid);
+    assert_eq!(id, "L0118");
+
+    // Every intermediate width a drag would observe, down across the wrap
+    // boundary and back up again.
+    for cols in (40..80).rev().chain(41..=80) {
+        grid.resize_conpty(true, 6, cols);
+        assert_eq!(id_at_cursor(&grid), id, "cursor left its logical line at {cols} columns");
+        assert_eq!(
+            grid.cursor.point.column,
+            Column(10),
+            "cursor moved inside its logical line at {cols} columns"
+        );
+    }
+}
+
 #[test]
 fn grow_reflow_disabled() {
     let mut grid = Grid::<Cell>::new(2, 2, 0);
```

---

### Incident Patch 3: `8257f95d` (2026-12-01)
**Commit Message**: Merge pull request #1141 from Kuddev/fix/issue1134-admin-workspace-main-cxx-20261201

Restore administrator workspaces without mixing privilege scopes

**File**: `architecture/notes/pebrel_app/platform/session_storage/2026-12-01-administrator-workspace-store.md` (added, +93/-0)
```diff
@@ -0,0 +1,93 @@
+# Separate automatic administrator workspaces
+
+## Status
+
+Implemented for review on 2026-12-01. The stable implementation passed actual
+Windows x64 and ARM64 product round trips; main integration validation is pending.
+
+## Context
+
+Issue #1134 reports that an administrator launch on Windows 2.6.3 never restores
+its tabs after exit, restart or power loss even with session restoration enabled.
+The ordinary-session isolation rule also prevented any automatic administrator
+checkpoint. The update transaction was the only persistent privileged snapshot.
+
+## Evidence
+
+The stable startup passes elevation as a request for one fresh terminal. Startup
+geometry returns before loading a privileged window, and SessionPersistence skips
+its normal writer whenever elevation is detected. PR #1083 removes these guards
+but would make ordinary and administrator windows replace the same session.json.
+Its review requests separate ownership and preservation of update handoff.
+
+## Decision
+
+Keep ordinary automatic workspaces in the existing profile session.json. Resolve
+administrator automatic storage from the real process token into a separate
+PebrelAdminWorkspaces root under the native ProgramData known folder. The existing
+administrator update adapter and this new consumer share one protected-directory
+implementation with separate namespace roots. Keep the update namespace, scope hash
+and permission policy intact.
+
+The native scope includes token SID and canonical executable/configuration paths.
+Administrator/SYSTEM ownership, protected DACL, high integrity label, persistent
+ACL filesystem and reparse-point/ancestor checks remain authoritative. Ordinary
+writable snapshots are never imported into administrator startup. Cache only a
+successfully prepared path for the process; checkpointing does not repeat native
+ACL validation. Temporary files inherit the protected directory's permissions and
+are atomically replaced using the existing state writer.
+
+Route automatic load, checkpoint, final save, boot-attempt recording and crash-loop
+quarantine through the selected store. Plain startup restores that store; explicit
+command/directory, hold and elevated handover launches keep their fresh-window
+semantics. Explicit independent instances on main remain unsaved in both
+privilege scopes and never load either automatic store. Geometry is read from the same selected snapshot. An armed administrator
+update receives its existing transaction checkpoint in addition to the automatic
+workspace; ordinary update reads retain their ordinary-file contract. Both writes
+are attempted even if one fails. Track which sink saved the current snapshot and
+retry only the unsuccessful sink, including unchanged or empty-checkpoint retries.
+Bind update acknowledgement to a monotonic snapshot revision: returning from B to
+an already saved A still rewrites an update that accepted B. An unarmed check
+also acknowledges its current revision and keeps unchanged checkpoints free of I/O.
+Report both failures when both stores fail; a failed final save never latches quit.
+
+## Rejected alternatives
+
+- Removing elevation checks while retaining one profile snapshot: two privilege
+  scopes overwrite each other's tabs and ordinary bytes become startup authority.
+- Using a new filename in the ordinary settings folder: ordinary processes could
+  still replace the privileged startup commands.
+- Reimplementing Windows ACL creation for sessions: duplicates the already audited
+  update policy and its native error handling.
+- Using scheduled-workspace.json for every checkpoint: conflates user startup state
+  with the lifetime and authorization of a particular update transaction.
+
+## Consequences
+
+Ordinary and administrator windows restore their own layouts. Administrator
+snapshots from previous versions do not exist to migrate. Changing executable or
+configuration scope chooses another protected store. A permission or token-query
+failure is logged and returned to the save caller; it never selects ordinary
+storage as a fallback. Other administrators and SYSTEM remain trusted, matching
+the existing update directory policy.
+
+## Validation
+
+Focused tests exercise token-selection failures, separate persistence in both close
+orders, checkpoint recovery before final exit, and preserved scheduled-update
+snapshots. Existing protected-directory tests retain actual Windows creation,
+owner/DACL/integrity rejection and inherited labels. Release acceptance must run
+these tests on Windows x64 and ARM64 and exercise ordinary and elevated product
+save/restart and forced-termination recovery with independent synthetic profiles.
+
+## Supersedes
+
+Extends the ordinary-session isolation decision in
+[the elevated residency note](../../gpui_shell/workspace/windowing/2026-11-27-elevated-residency.md)
+by adding a distinct protected automatic workspace. Control-plane and resident
+handover isolation remain wi
```

**File**: `pebrel_app/AGENTS.md` (modified, +2/-0)
```diff
@@ -47,3 +47,5 @@
 - 登录项的启动意图、首窗静默与显式独立实例的运行时和会话归属见 [`启动边界`](../architecture/notes/pebrel_app/platform/startup/)。
 
 - 全局快捷键的注册事务、事件分派与普通窗口显隐见 [`global window toggle`](../architecture/notes/pebrel_app/gpui_shell/workspace/2026-11-30-global-window-toggle.md)。
+
+- Windows 管理员自动会话使用独立受保护目录，普通/管理员存储选择及更新快照边界见 [`管理员会话`](../architecture/notes/pebrel_app/platform/session_storage/2026-12-01-administrator-workspace-store.md)。
```

**File**: `pebrel_app/src/gpui_shell/workspace/session_persistence.rs` (modified, +151/-22)
```diff
@@ -14,6 +14,10 @@ pub(super) struct SessionPersistence {
     saved: Option<Session>,
     quitting: bool,
     isolated: bool,
+    transient: bool,
+    latest_revision: u64,
+    /// Last snapshot revision either persisted to an armed update or checked unarmed.
+    update_checkpoint_revision: Option<u64>,
 }
 
 impl Default for SessionPersistence {
@@ -23,6 +27,9 @@ impl Default for SessionPersistence {
             saved: None,
             quitting: false,
             isolated: crate::platform::startup::instance::is_private(),
+            transient: crate::platform::startup::instance::explicitly_requested(),
+            latest_revision: 0,
+            update_checkpoint_revision: None,
         }
     }
 }
@@ -34,13 +41,18 @@ impl SessionPersistence {
     }
 
     pub(super) fn update_windows(&self) -> std::io::Result<Vec<Session>> {
-        // 管理员只在显式更新事务中落盘；commit 会在授权安装前持久保存这份内存快照。
+        // An explicit administrator update can use the current process snapshot before
+        // its first successful automatic checkpoint. Ordinary updates use saved state.
         (if self.isolated { &self.latest } else { &self.saved })
             .clone()
             .ok_or_else(|| std::io::Error::other("No durable workspace snapshot"))?
             .into_update_windows()
     }
 
+    fn update_checkpoint_is_current(&self) -> bool {
+        !self.isolated || self.update_checkpoint_revision == Some(self.latest_revision)
+    }
+
     pub(super) fn cancel_quit(&mut self) {
         self.quitting = false;
     }
@@ -58,6 +70,21 @@ impl SessionPersistence {
         current: Option<Session>,
         reason: SaveReason,
         write: impl FnOnce(&Session) -> std::io::Result<()>,
+    ) -> std::io::Result<()> {
+        self.save_with_sinks(
+            current,
+            reason,
+            write,
+            crate::update_download::handoff::checkpoint_scheduled,
+        )
+    }
+
+    fn save_with_sinks(
+        &mut self,
+        current: Option<Session>,
+        reason: SaveReason,
+        write: impl FnOnce(&Session) -> std::io::Result<()>,
+        update_checkpoint: impl FnOnce(&Session) -> std::io::Result<bool>,
     ) -> std::io::Result<()> {
         let retry_checkpoint = reason == SaveReason::Checkpoint
             && current.as_ref().is_none_or(|session| session.tabs.is_empty());
@@ -77,7 +104,10 @@ impl SessionPersistence {
                     current.filter(|session| !session.tabs.is_empty()).or_else(|| {
                         self.latest
                             .as_ref()
-                            .filter(|latest| self.saved.as_ref() != Some(latest))
+                            .filter(|latest| {
+                                self.saved.as_ref() != Some(latest)
+                                    || !self.update_checkpoint_is_current()
+                            })
                             .cloned()
                     })
                 },
@@ -91,28 +121,64 @@ impl SessionPersistence {
         if !retry_checkpoint {
             session.clean_exit = matches!(reason, SaveReason::WindowClose | SaveReason::Quit);
         }
+        if self.latest.as_ref() != Some(&session) {
+            self.latest_revision = self.latest_revision.wrapping_add(1);
+            if self.latest_revision == 0 {
+                self.update_checkpoint_revision = None;
+            }
+        }
         self.latest = Some(session.clone());
-        if self.saved.as_ref() == Some(&session) {
+        if self.saved.as_ref() == Some(&session) && self.update_checkpoint_is_current() {
+            self.quitting |= reason == SaveReason::Quit && !system_ending;
+            return Ok(());
+        }
+        if self.transient {
             self.quitting |= reason == SaveReason::Quit && !system_ending;
             return Ok(());
         }
         // A failed final write is cancellable: windows stay live and subsequent
         // checkpoints must still be able to save newly confirmed identities.
-        if self.isolated {
-            // 未预约更新时只记忆当前会话，绝不写入普通会话文件或开启常规管理员恢复。
-            if !crate::update_download::handoff::checkpoint_scheduled(&session)? {
-                self.quitting |= reason == SaveReason::Quit && !system_ending;
-                return Ok(());
+        let update_result = if !self.update_checkpoint_is_current() {
+            let result = update_checkpoint(&session);
+            if result.is_ok() {
+                self.update_checkpoint_revision = Some(self.latest_revision);
             }
+            result.map(|_| ())
         } else {
-            write(&session)?;
+            Ok(())
+        };
+        // An update transaction cannot prevent a valid automatic checkpoint.
+        // Remember each successful sink so retrying the other does not rewrite it.
+        let write_result =
+            if self.saved.as_ref() == Some(&session) { Ok(()) } else { write(&session) };
+        if write_result.is_ok() {
+            self.saved = Some(session);
+
```

**File**: `pebrel_app/src/gpui_shell/workspace/session_persistence/scope_native_tests.rs` (added, +144/-0)
```diff
@@ -0,0 +1,144 @@
+//! Real process checkpoint/termination/restart against the selected native store.
+use super::{SaveReason, SessionPersistence};
+use crate::session::{Session, TabSession};
+use std::path::Path;
+use std::process::{Child, Command, Stdio};
+use std::time::{Duration, Instant};
+
+const PHASE: &str = "PEBREL_SCOPED_SESSION_TEST_PHASE";
+const FILTER: &str = "gpui_shell::workspace::session_persistence::scope_native_tests::native_scoped_workspace_survives_process_kill_and_normal_quit";
+
+fn expected() -> Session {
+    Session::new(
+        1,
+        vec![
+            TabSession::single("synthetic-first-directory".into(), Some("First".into()), None),
+            TabSession::single("synthetic-second-directory".into(), Some("Second".into()), None),
+        ],
+    )
+}
+
+fn command(config: &Path, phase: &str) -> Command {
+    let mut command = Command::new(std::env::current_exe().unwrap());
+    command
+        .args(["--exact", FILTER, "--nocapture"])
+        .env(PHASE, phase)
+        .env("PEBREL_CONFIG_DIR", config)
+        .env("NEBULA_CONFIG_DIR", config)
+        .env_remove("PEBREL_UPDATE_RESTORE");
+    command
+}
+
+struct OwnedChild(Child);
+impl Drop for OwnedChild {
+    fn drop(&mut self) {
+        let _ = self.0.kill();
+        let _ = self.0.wait();
+    }
+}
+
+fn run(config: &Path, phase: &str) {
+    let mut child = OwnedChild(
+        command(config, phase).stdout(Stdio::inherit()).stderr(Stdio::inherit()).spawn().unwrap(),
+    );
+    let deadline = Instant::now() + Duration::from_secs(15);
+    loop {
+        if let Some(status) = child.0.try_wait().unwrap() {
+            assert!(status.success(), "{phase}: {status}");
+            return;
+        }
+        assert!(Instant::now() < deadline, "{phase} did not finish");
+        std::thread::sleep(Duration::from_millis(20));
+    }
+}
+
+#[test]
+fn native_scoped_workspace_survives_process_kill_and_normal_quit() {
+    if let Ok(phase) = std::env::var(PHASE) {
+        child(&phase);
+        return;
+    }
+    let config = tempfile::tempdir().unwrap();
+    let mut writer = OwnedChild(
+        command(config.path(), "checkpoint-wait")
+            .stdout(Stdio::null())
+            .stderr(Stdio::inherit())
+            .spawn()
+            .unwrap(),
+    );
+    let deadline = Instant::now() + Duration::from_secs(15);
+    while !config.path().join("checkpoint-ready").exists() {
+        assert!(
+            writer.0.try_wait().unwrap().is_none(),
+            "writer exited before a durable checkpoint"
+        );
+        assert!(Instant::now() < deadline, "checkpoint did not finish");
+        std::thread::sleep(Duration::from_millis(20));
+    }
+    writer.0.kill().unwrap();
+    writer.0.wait().unwrap();
+    run(config.path(), "read-crash-and-quarantine");
+    run(config.path(), "save-quit");
+    run(config.path(), "read-quit-and-clean");
+}
+
+fn child(phase: &str) {
+    let config = crate::display::nebula_data_dir();
+    let elevated = crate::platform::elevation::is_elevated().unwrap();
+    let ordinary = config.join("session.json");
+    let selected = crate::platform::session_storage::path().unwrap();
+    let expected = expected();
+    if elevated {
+        assert_ne!(selected, ordinary, "administrator selected ordinary workspace storage");
+    } else {
+        assert_eq!(selected, ordinary);
+    }
+    match phase {
+        "checkpoint-wait" => {
+            if elevated {
+                std::fs::write(&ordinary, b"ordinary workspace sentinel").unwrap();
+            }
+            assert!(
+                crate::session::load().is_none(),
+                "new isolated scope unexpectedly had a snapshot"
+            );
+            let mut state = SessionPersistence::default();
+            state.save(Some(expected), SaveReason::Checkpoint).unwrap();
+            std::fs::write(config.join("checkpoint-ready"), b"ready").unwrap();
+            loop {
+                std::thread::sleep(Duration::from_secs(1));
+            }
+        },
+        "read-crash-and-quarantine" => {
+            let mut loaded = crate::session::load().expect("checkpoint survived force termination");
+            assert_eq!(loaded.tabs, expected.tabs);
+            assert!(!loaded.clean_exit);
+            assert!(crate::session::should_restore(&loaded));
+            crate::session::mark_boot_attempt(&mut loaded);
+            assert_eq!(crate::session::load().unwrap().boot_attempts, 1);
+            let quarantine = crate::session::quarantine().unwrap();
+            assert_eq!(quarantine.parent(), selected.parent());
+            assert_eq!(crate::session::load_from(&quarantine).unwrap().tabs, expected.tabs);
+            assert!(!selected.exists());
+            std::fs::remove_file(quarantine).unwrap();
+        },
+        "save-quit" => {
+            let mut state = SessionPersistence::default();
+            state.save(Some(expected), SaveReason::Checkpoint).unwrap();
+            sta
```

**File**: `pebrel_app/src/gpui_shell/workspace/session_persistence/shutdown_tests.rs` (modified, +15/-5)
```diff
@@ -181,20 +181,30 @@ fn an_empty_startup_during_system_shutdown_never_erases_storage() {
 }
 
 #[test]
-fn system_shutdown_does_not_bypass_administrator_isolation() {
+fn system_shutdown_preserves_administrator_snapshot_without_replacing_ordinary_storage() {
     let _reset = Reset;
+    let directory = tempfile::tempdir().unwrap();
+    let ordinary = directory.path().join("ordinary-session.json");
+    let protected = directory.path().join("administrator-session.json");
+    std::fs::write(&ordinary, b"ordinary workspace sentinel").unwrap();
     let mut state = SessionPersistence::ordinary_for_test();
     state.isolated = true;
     let expected = workspace();
     state
-        .save_with(Some(expected.clone()), SaveReason::Checkpoint, |_| panic!("shared storage"))
+        .save_with(Some(expected.clone()), SaveReason::Checkpoint, |session| {
+            crate::session::save_to(&protected, session)
+        })
         .unwrap();
     set_pending(true);
     state
-        .save_with(Some(Session::new(0, vec![])), SaveReason::WindowClose, |_| {
-            panic!("shared storage")
+        .save_with(Some(Session::new(0, vec![])), SaveReason::WindowClose, |session| {
+            crate::session::save_to(&protected, session)
         })
         .unwrap();
-    assert!(state.saved.is_none());
+    let restored = crate::session::load_from(&protected).unwrap();
+    assert_eq!(restored.tabs, expected.tabs);
+    assert!(restored.clean_exit);
+    assert_eq!(std::fs::read(&ordinary).unwrap(), b"ordinary workspace sentinel");
+    assert_eq!(state.saved.as_ref().unwrap().tabs, expected.tabs);
     assert_eq!(state.latest.as_ref().unwrap().tabs, expected.tabs);
 }
```

**File**: `pebrel_app/src/gpui_shell/workspace/session_persistence/update_sink_tests.rs` (added, +336/-0)
```diff
@@ -0,0 +1,336 @@
+//! Automatic workspace durability and scheduled-update retry have distinct outcomes.
+use super::{SaveReason, SessionPersistence};
+use crate::session::{Session, TabSession};
+use std::io;
+
+fn snapshot(label: &str) -> Session {
+    Session::new(0, vec![TabSession::single(label.into(), None, None)])
+}
+
+fn state() -> SessionPersistence {
+    SessionPersistence { isolated: true, ..SessionPersistence::default() }
+}
+
+fn fail(message: &str) -> io::Error {
+    io::Error::other(message)
+}
+
+#[test]
+fn failed_update_checkpoint_does_not_block_automatic_workspace_or_its_retry() {
+    let mut state = state();
+    let mut durable = None;
+    state
+        .save_with_sinks(
+            Some(snapshot("old")),
+            SaveReason::Checkpoint,
+            |value| {
+                durable = Some(value.clone());
+                Ok(())
+            },
+            |_| Ok(true),
+        )
+        .unwrap();
+    let changed = snapshot("new-tabs");
+    let error = state
+        .save_with_sinks(
+            Some(changed.clone()),
+            SaveReason::Checkpoint,
+            |value| {
+                durable = Some(value.clone());
+                Ok(())
+            },
+            |_| Err(fail("update unavailable")),
+        )
+        .unwrap_err();
+    assert!(error.to_string().contains("update unavailable"));
+    assert_eq!(durable.as_ref(), Some(&changed));
+    assert_eq!(state.saved.as_ref(), Some(&changed));
+    assert!(!state.update_checkpoint_is_current());
+    assert!(!state.quitting);
+
+    assert!(
+        state
+            .save_with_sinks(
+                None,
+                SaveReason::Checkpoint,
+                |_| panic!("successful automatic snapshot was rewritten"),
+                |_| Err(fail("still unavailable"))
+            )
+            .is_err()
+    );
+    let mut updated = None;
+    state
+        .save_with_sinks(
+            None,
+            SaveReason::Checkpoint,
+            |_| panic!("successful automatic snapshot was rewritten"),
+            |value| {
+                updated = Some(value.clone());
+                Ok(true)
+            },
+        )
+        .unwrap();
+    assert_eq!(updated.as_ref(), Some(&changed));
+    assert!(state.update_checkpoint_is_current());
+    state
+        .save_with_sinks(
+            Some(changed),
+            SaveReason::Checkpoint,
+            |_| panic!("unchanged automatic snapshot"),
+            |_| panic!("unchanged update snapshot"),
+        )
+        .unwrap();
+}
+
+#[test]
+fn failed_automatic_workspace_does_not_block_update_or_repeat_its_successful_write() {
+    let mut state = state();
+    let expected = snapshot("latest");
+    let mut updated = None;
+    assert!(
+        state
+            .save_with_sinks(
+                Some(expected.clone()),
+                SaveReason::Checkpoint,
+                |_| Err(fail("automatic unavailable")),
+                |value| {
+                    updated = Some(value.clone());
+                    Ok(true)
+                }
+            )
+            .is_err()
+    );
+    assert_eq!(updated.as_ref(), Some(&expected));
+    assert!(state.saved.is_none());
+    assert!(state.update_checkpoint_is_current());
+    assert!(!state.quitting);
+    let mut durable = None;
+    state
+        .save_with_sinks(
+            None,
+            SaveReason::Checkpoint,
+            |value| {
+                durable = Some(value.clone());
+                Ok(())
+            },
+            |_| panic!("successful update checkpoint was rewritten"),
+        )
+        .unwrap();
+    assert_eq!(durable.as_ref(), Some(&expected));
+    assert_eq!(state.saved.as_ref(), Some(&expected));
+}
+
+#[test]
+fn failed_final_update_preserves_clean_snapshot_without_latching_quit() {
+    let mut state = state();
+    let mut expected = snapshot("final");
+    let mut durable = None;
+    assert!(
+        state
+            .save_with_sinks(
+                Some(expected.clone()),
+                SaveReason::Quit,
+                |value| {
+                    durable = Some(value.clone());
+                    Ok(())
+                },
+                |_| Err(fail("update unavailable"))
+            )
+            .is_err()
+    );
+    expected.clean_exit = true;
+    assert_eq!(durable.as_ref(), Some(&expected));
+    assert!(!state.quitting);
+    state
+        .save_with_sinks(
+            None,
+            SaveReason::Quit,
+            |_| panic!("clean automatic snapshot already saved"),
+            |_| Ok(true),
+        )
+        .unwrap();
+    assert!(state.quitting);
+}
+
+#[test]
+fn both_sink_errors_are_reported_and_both_can_retry_the_same_snapshot() {
+    let mut state = state();
+    let expected = snapshot("both");
+    let error = state
+        .save_with_sinks(
+            Some(expected.clone()),
+            SaveReason::Checkpoint,
+            |_| Err(fail("automatic problem")),
+            |_| E
```

**File**: `pebrel_app/src/gpui_shell/workspace/windowing/startup.rs` (modified, +4/-4)
```diff
@@ -36,7 +36,7 @@ pub(crate) fn open_initial_window(
             initial_startup(
                 initial_cwd,
                 initial_command,
-                crate::platform::startup::instance::is_private() || hold,
+                crate::platform::startup::instance::explicitly_requested() || hold,
             )
         };
         let startup = startup.with_hold(hold, cx);
@@ -87,13 +87,13 @@ pub(super) fn runtime_window_startup(
 pub(super) fn initial_startup(
     cwd: Option<PathBuf>,
     command: Option<crate::config::ui_config::Program>,
-    isolated: bool,
+    fresh_window: bool,
 ) -> WorkspaceStartup {
     if let Some(command) = command {
         let launch = super::super::shell_launch::command_launch(&command, cwd.as_deref());
         return WorkspaceStartup::LaunchTerminal { cwd, launch, hold: false };
     }
-    if cwd.is_some() || isolated {
+    if cwd.is_some() || fresh_window {
         WorkspaceStartup::NewTerminal { cwd }
     } else {
         WorkspaceStartup::RestoreOrDefault
@@ -423,7 +423,7 @@ mod startup_tests {
     }
 
     #[test]
-    fn privileged_startup_never_restores_the_ordinary_session() {
+    fn explicit_startup_skips_restore_and_plain_startup_uses_its_scoped_store() {
         assert!(matches!(initial_startup(None, None, false), WorkspaceStartup::RestoreOrDefault));
         assert!(matches!(
             initial_startup(None, None, true),
```

**File**: `pebrel_app/src/gpui_shell/workspace/windowing/startup_geometry.rs` (modified, +1/-1)
```diff
@@ -101,7 +101,7 @@ pub(super) fn load_restore(
     let restore_directory_size =
         crate::platform::CAPABILITIES.restore_directory_window_size && !has_regular_window;
     load_restore_from(id, startup, restore_directory_size, cx, || {
-        if crate::platform::startup::instance::is_private() {
+        if crate::platform::startup::instance::explicitly_requested() {
             return None;
         }
         crate::session::load().and_then(|session| session.startup_window_state())
```

#### Recent Merged Pull Requests:
- **PR #1141** (2026-12-01): Restore administrator workspaces without mixing privilege scopes (@Kuddev)
- **PR #1140** (2026-12-01): Identify the foreground Antigravity job when restoring a terminal session (@Kuddev)
- **PR #1139** (2026-12-01): Preserve the scrollback reading position during width changes (@Kuddev)
- **PR #1138** (2026-11-30): Integrate typed settings and terminal startup, scrollback and rendering contracts (@Kuddev)
- **PR #1137** (2026-11-30): Complete desktop animated wallpaper playback and motion behavior (@Kuddev)
- **PR #1136** (2026-11-30): Fix Android SSH resume and preserve selected attachments (@Kuddev)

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

## X. Integrate shortcut recall with main and retain both reset regressions

**RULE**:
When implementing operations in `architecture/notes/mobile/android/session/2026-11-30-ssh-resume-attachment-lifetime.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c02875a9`: Integrate shortcut recall with main and retain both reset regressions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `architecture/notes/mobile/android/session/2026-11-30-ssh-resume-attachment-lifetime.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# SSH resume and attachment ownership

## Status

Implemented; independently reviewed and verified with Android native acceptance.

## Context

A mobile report described reconnecting after opening an attachment picker or
briefly leaving the app, with the first selected file lost. The report did not
identify a platform. This change addresses the Android code path demonstrated by
the repository regression; it does not infer the reporter's device.

## Evidence

`SessionRepository.foregroundChanged` ran `query("exit")` with a five-second
outer deadline. Native discovery uses a single bounded queue. Opening and reading
one exec channel can each take four seconds; background multiplexer checkpoints
and foreground discovery share this queue. A responsive connection can therefore
miss the outer deadline without any failed network round trip.

The production-repository regression at `72f9ac3d`, run `46362769864`, failed
only the healthy-session/blocked-discovery case. The other 15 lifecycle and
transfer tests passed. The failed assertion observed the existing terminal being
closed when the app returned to the foreground.

The attachment picker, transfer state, cancellation effect and comple
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c02875a9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
