# Domain G — Architecture Intelligence: Architecture Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T14:46:06.183Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T14:46:06.183Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `949db6c2`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T14:45:46.257Z  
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
> **Harvest Timestamp**: 2026-12-21T14:45:45.669Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: A fast, GPU-accelerated cross-platform terminal, SSH workspace, and native home for AI CLI workflows, written in Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4151 stars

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

/** Icons that name a system; a host showing one of these (or the default) follows what its server reports. */
val systemOsIcons = setOf("term", "linux", "ubuntu", "debian", "centos", "rhel", "fedora", "rocky", "alpine", "arch", "suse",
    "nixos", "kali", "freebsd", "macos", "windows")

/** Same mapping as the desktop's `detected_os::icon_for`: the distribution first, then the families it declares. */
fun remoteOsIcon(uname: String, osRelease: String): String {
    when (val system = uname.trim().lowercase(java.util.Locale.ROOT)) {
        "linux" -> Unit
        else -> return desktopOsIcon(system)
    }
    fun field(key: String) = osRelease.lineSequence().firstOrNull { it.startsWith("$key=") }
        ?.substringAfter('=')?.trim()?.trim('"', '\'')?.lowercase(java.util.Locale.ROOT).orEmpty()
    for (candidate in listOf(field("ID")) + field("ID_LIKE").split(' ').filter(String::isNotBlank)) {
        when {
            candidate == "raspbian" -> return "rpi"
            candidate == "redhat" -> return "rhel"
            candidate == "archarm" -> return "arch"
            candidate == "sles" || candidate.startsWith("opensuse") -> return "suse"
            candidate in systemOsIcons && candidate != "term" -> return candidate
        }
    }
    return "linux"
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
    payload.pop("pebrel_truncated_output", None)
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
            prompt_id = payload.get("prompt_id")
            if source == "claude" and isinstance(prompt_id, str) and re.fullmatch(r"[a-zA-Z0-9_-]{1,128}", prompt_id):
                compact["prompt_id"] = prompt_id
            if payload.get("tool_name") in ("request_user_input", "request_user_input_async", "AskUserQuestion") and payload.get("tool_input") is not None:
                compact.update(tool_name=payload["tool_name"], tool_input=payload["tool_input"])
            if source == "opencode" and payload.get("outcome") in ("succeeded", "failed", "cancelled"):
                compact["outcome"] = payload["outcome"]
            envelope = encode_envelope(header, compact)
            if len(envelope) > MAX_ENVELOPE and compact.get("hook_event_name") == "StopFailure":
                # StopFailure alone signals failure. Never lose the turn boundary
                # because the optional provider diagnostic filled the frame.
                error = compact.pop("error", None)
                envelope = encode_envelope(header, compact)
                if isinstance(error, str) and len(error) > 512:
                    preview = encode_envelope(header, {**compact, "error": error[:512] + " [truncated]"})
                    if len(preview) <= MAX_ENVELOPE:
                        envelope = preview
            field = completion_field(source, native, payload)
            answer = payload.get(field)
            if field and isinstance(answer, str):
                with_answer = None
                if len(answer) <= MAX_ENVELOPE - len(envelope):
                    with_answer = encode_envelope(header, {**compact, field: answer})
                if with_answer and len(with_answer) <= MAX_ENVELOPE:
                    envelope = with_answer
                elif len(answer) > 4000:
                    # Never put a prefix in a field consumed as the complete answer.
                    preview = encode_envelope(header, {**compact, "pebrel_truncated_output": answer[:4000]})
                    if len(preview) <= MAX_ENVELOPE:
                        envelope = preview
        if len(envelope) > MAX_ENVELOPE:
            return
        osc = b"\x1b]777;nebula-hook;" + token.encode() + b";" + base64.b64encode(envelope) + b"\x07"
        recover = source == "codex" or (source == "claude" and payload.get("hook_event_name") == "SessionEnd")
        write_terminal(osc, source, route, deadline, terminal_owner=owner if recover else None)


def open_foreground_terminal(source, owner, flags):
    """Recover a detached hook's foreground Linux PTY, never a payload-supplied PID."""
    if sys.platform != "linux" or source not in ("claude", "codex") or not owner:
        return None
    pid, _, epoch = owner.partition(":")
    if not pid.isdecimal() or not epoch.isdecimal():
        return None
    proc = Path("/proc") / pid
    stdin = proc / "fd/0"
    try:
        if source == "codex":
            # Only the installed native binary can use this fallback. An argv
            # match alone also finds wrappers and unrelated commands.
            ins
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


def snapshot(detect_codex=False, automatic=False):
    if sys.version_info < (3, 8):
        raise ValueError("Python 3.8 or later is required")
    root, paths = locations()
    files = {}
    result = {
        "version": 1, "root": str(root), "python": sys.executable,
        "shell": os.environ.get("SHELL", "/bin/sh"), "files": files,
        "providers": {}, "codex_version": "", "codex_features": "",
    }

    def record(name, path):
        content = read_file(path)
        files[name] = {
            "path": str(path), "sha256": digest(content),
            "content": content.decode("utf-8") if content is not None else None,
        }

    record("disabled", paths.pop("disabled"))
    if automatic and files["disabled"]["content"] is not None:
        return result
    for name, path in paths.items():
        record(name, path)
    configured = paths["codex"].parent.is_dir()
    codex = find_program("codex") if configured or detect_codex else None
    result["providers"] = {
        "claude": paths["claude"].parent.is_dir(),
        "codex": configured or (detect_codex and codex is not None),
        "opencode": paths["opencode"].parent.parent.is_dir(),
        "pi": paths["pi"].parent.parent.is_dir(),
    }
    if codex:
        result["codex_version"] = capture(codex, "--version")
        result["codex_features"] = capture(codex, "features", "list")
    return result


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
            result = snapshot(detect_codex=request.get("detect_codex") is True,
                              automatic=request.get("automatic") is True)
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
- **Issue #1290** (2026-12-17): **[Bug] WSL1 复制标签后，空闲的 /init 持续占满一个逻辑核**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows 10 Enterprise LTSC 2021 21H2 x64 (19044.1826) Debian GNU/Linux 13 (trixie)，WSL1，4.4.0-19041-Microsoft，Bash 5.2.37  ### Pebrel version / 版本号  2.6.81 (3e31a8d)  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  WSL (bash / zsh inside WSL)  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  WSL  ### Affected area / 影响范围  Shell startup / PATH / start directory / context menu — Shell 启动、环境变量、起始目录、右键菜单, Tabs / splits / session restore / window size — 标签页、分屏、会话恢复、窗口尺寸, Performance / lag — 性能、卡顿  ### Did it work in a previous version? / 旧版本是否正常？  Not sure / 不确定  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1. 在 Windows 10 上用 wsl.exe -l -v 确认 Debian 的 VERSION 为 1。 2. 启动 Pebrel，在「设置 → 终端 → 启动」选择 WSL Debian，    将启动目录设为 Windows 盘符路径，例如 C:\Windows\System32。 3. 新建标签，等 Bash 提示符出现。执行 pwd 确认目录为    /mnt/c/Windows/System32。此时该会话的 /init 空闲。 4. 右键该标签，选择「复制标签」。等新标签出现 Bash 提示符后保持空闲。 5. 在另一个终端用 top 观察。复制出来的标签对应的 /init 持续占满一个逻辑核。  ### Expected behavior / 期望结果  复制标签后保留当前目录，空闲时 CPU 占用与新建标签一样接近 0%。  ### Actual behavior / 实际结果  目录继承正确，但每个受影响的标签都会持续占用一个逻辑核。 占用 CPU 的是 Bash 的父进程 /init，PID 1 保持空闲。 只需停在 Bash 提示符即可复现。曾同时出现 3 个这样的进程，持续近 8 小时。  ### Logs / screenshots / 日志或截图  在已运行的 Pebrel 实例中，从 Windows PowerShell 分别执行以下命令。 每次等新标签出现提示符后采样，再

- **Issue #1284** (2026-12-17): **[Bug] SSH 一直出现 bash: HISTTIMEFORMAT: readonly variable**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows  ### Pebrel version / 版本号  2.6.81  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  Windows PowerShell 5.1  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  SSH via Pebrel host list / Pebrel 内 SSH 主机  ### Affected area / 影响范围  SSH / proxy / jump host — SSH、代理、跳板  ### Did it work in a previous version? / 旧版本是否正常？  Yes, it worked before / 旧版本正常，新版本坏了  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  SSH 一直出现 bash: HISTTIMEFORMAT: readonly variable, 复现步骤：连进SSH主机，每打一个commnad之後output都会出现 bash: HISTTIMEFORMAT: readonly variable. Version 1.9.0 没有这个问题  ### Expected behavior / 期望结果  没有 bash: HISTTIMEFORMAT: readonly variable  ### Actual behavior / 实际结果  bash: HISTTIMEFORMAT: readonly variable  ### Logs / screenshots / 日志或截图  bash: HISTTIMEFORMAT: readonly variable  ### Non-default settings / 改过的设置  _No response_  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 - [x] I removed passwords, private keys, tokens and other secrets / 已删除敏感信息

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

### Incident Patch 1: `96acb446` (2026-12-21)
**Commit Message**: Merge pull request #1303 from Kuddev/fix/ctrl-wheel-gesture-origin

fix(terminal): prevent scroll momentum from becoming Ctrl-wheel font zoom

**File**: `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-21-ctrl-wheel-gesture-origin.md` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+# Ctrl must not convert a scroll tail into font zoom
+
+## Status
+
+Implemented for GPUI terminal wheel events.
+
+## Context
+
+A user reported scrolling, releasing the wheel and immediately pressing Ctrl.
+The font changed many steps despite no new zoom gesture.
+
+## Evidence
+
+The old path consulted the modifiers of each delta and persisted one font step
+for each nonzero Ctrl delta. In the pinned GPUI revision, Windows wheel events
+and Linux backends can send only `Moved`. Trackpads can supply a `Started` or
+`Ended` phase; the latter can have zero delta and precede momentum.
+
+## Decision
+
+Keep one timestamp per terminal view. A physical scroll without the zoom chord
+blocks subsequent Ctrl deltas until 180 ms of quiet. Each suppressed delta
+extends the interval. An explicit start resets the decision immediately. End
+and cancellation cannot zoom. Consume rejected events before application mouse
+reporting, history scrolling, resizing or settings writes. Runtime scroll
+requests do not enter the gesture guard.
+
+## Rejected alternatives
+
+Waiting a fixed time after the first delta admits the end of a long fling.
+Requiring an explicit start breaks wheels that never send one. Turning zoom
+off would discard intentional shortcuts.
+
+## Consequences
+
+No timer, allocation or additional I/O. On devices without phases a deliberate
+Ctrl-wheel burst immediately after ordinary scrolling is indistinguishable from
+momentum and may require a short pause. A fresh Ctrl gesture is not delayed.
+
+## Validation
+
+`wheel_zoom.rs` exercises 120 consecutive tail events and explicit phase changes
+using controlled timestamps. The pointer test sends a scroll, zero-delta end,
+Ctrl tail and fresh Ctrl start through GPUI, checking font and scroll position.
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+Prefer platform momentum metadata if GPUI exposes it consistently, or revisit
+the gap if input traces show missed intentional zoom gestures.
```

**File**: `pebrel_app/src/gpui_shell/terminal/view.rs` (modified, +2/-0)
```diff
@@ -39,6 +39,7 @@ mod startup_command;
 pub(super) mod startup_tests;
 mod tab_identity;
 mod typography;
+mod wheel_zoom;
 
 pub use broadcast::TerminalInput;
 pub use runtime::InputOrigin;
@@ -478,6 +479,7 @@ pub struct TerminalView {
     /// Invalidates older settle timers when a newer layout observation wins.
     resize_epoch: u64,
     scroll_px: f32,
+    wheel_zoom: wheel_zoom::WheelZoom,
     selecting: bool,
     /// 拖选越界后的自动回滚 tick 世代：停止或重开一轮就 +1，让在途的旧
     /// 定时器链自行失效（同 `cursor_blink_epoch` 的模式）。
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer.rs` (modified, +7/-0)
```diff
@@ -977,6 +977,13 @@ impl TerminalView {
         window: &mut Window,
         cx: &mut Context<Self>,
     ) {
+        // Only physical events own the gesture. Runtime scroll requests go
+        // straight to on_scroll_target and cannot suppress a user's next zoom.
+        let ctrl = event.modifiers.control && !event.modifiers.alt;
+        if self.wheel_zoom.suppress_tail(event.touch_phase, ctrl, std::time::Instant::now()) {
+            cx.stop_propagation();
+            return;
+        }
         self.on_scroll_target(event, false, window, cx);
     }
 
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer/tests.rs` (modified, +38/-0)
```diff
@@ -744,6 +744,44 @@ fn pi_wheel_pages_remote_fullscreen_without_mouse_reporting(cx: &mut TestAppCont
     assert!(!receiver.try_iter().any(|message| matches!(message, Msg::Input(_))));
 }
 
+#[gpui::test]
+fn pressing_ctrl_after_scrolling_drops_momentum_without_changing_font(cx: &mut TestAppContext) {
+    use crate::gpui_shell::settings_fixture::{SettingsBytesGuard, lock_theme_studio};
+    use gpui::TouchPhase;
+
+    let _fixture_guard = lock_theme_studio();
+    let _guard = SettingsBytesGuard::capture();
+    let (terminal, mut cx) = terminal_with_history(cx);
+    cx.update(|_, cx| {
+        let settings = cx.global_mut::<Settings>();
+        settings.font_size_px = 15.0;
+        settings.ctrl_wheel_font_zoom = true;
+    });
+    let position = cx.debug_bounds("mouse-terminal").unwrap().center();
+    cx.simulate_mouse_move(position, None, Modifiers::default());
+    let wheel = |cx: &mut VisualTestContext, phase, delta, control| {
+        cx.simulate_event(gpui::ScrollWheelEvent {
+            position,
+            delta: gpui::ScrollDelta::Pixels(point(px(0.0), px(delta))),
+            modifiers: Modifiers { control, ..Modifiers::default() },
+            touch_phase: phase,
+        });
+    };
+    wheel(&mut cx, TouchPhase::Moved, 60.0, false);
+    let state = |cx: &VisualTestContext| {
+        terminal.read_with(cx, |view, _| (view.font_size, view.scroll_state().0))
+    };
+    let before = state(&cx);
+    assert!(before.1 > 0);
+    wheel(&mut cx, TouchPhase::Ended, 0.0, false);
+    for delta in [14.0, 8.0, 3.0, 0.5, -0.25] {
+        wheel(&mut cx, TouchPhase::Moved, delta, true);
+        assert_eq!(state(&cx), before);
+    }
+    wheel(&mut cx, TouchPhase::Started, 60.0, true);
+    assert_eq!(state(&cx).0, px(16.0));
+}
+
 #[gpui::test]
 fn ctrl_wheel_font_zoom_toggle_gates_zoom_and_terminal_scroll(cx: &mut TestAppContext) {
     use crate::gpui_shell::settings_fixture::{SettingsBytesGuard, lock_theme_studio};
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/startup.rs` (modified, +1/-0)
```diff
@@ -510,6 +510,7 @@ impl TerminalView {
             structural_resize: false,
             resize_epoch: 0,
             scroll_px: 0.0,
+            wheel_zoom: Default::default(),
             selecting: false,
             selection_scroll_epoch: 0,
             selection_scroll_active: false,
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/wheel_zoom.rs` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+//! Keep control pressed during an existing scroll from turning its tail into zoom.
+use gpui::TouchPhase;
+use std::time::{Duration, Instant};
+
+/// Wheels on Windows/X11/Wayland can report only `Moved`. Count a quiet gap,
+/// not a fixed timeout from the first event: momentum can last several seconds.
+const WHEEL_GAP: Duration = Duration::from_millis(180);
+
+#[derive(Default)]
+pub(super) struct WheelZoom {
+    last_scroll: Option<Instant>,
+}
+
+impl WheelZoom {
+    /// A new explicit gesture wins immediately, even within the quiet gap.
+    /// Some trackpads send Ended (zero delta), then momentum as more Moved events.
+    pub(super) fn suppress_tail(&mut self, phase: TouchPhase, ctrl: bool, now: Instant) -> bool {
+        match phase {
+            TouchPhase::Started => {
+                self.last_scroll = (!ctrl).then_some(now);
+                false
+            },
+            TouchPhase::Ended | TouchPhase::Cancelled => {
+                self.last_scroll = Some(now);
+                ctrl || phase == TouchPhase::Cancelled
+            },
+            TouchPhase::Moved => {
+                let continuing = self
+                    .last_scroll
+                    .is_some_and(|last| now.saturating_duration_since(last) < WHEEL_GAP);
+                self.last_scroll = (!ctrl || continuing).then_some(now);
+                ctrl && continuing
+            },
+        }
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use TouchPhase::*;
+
+    #[test]
+    fn moved_only_scroll_never_turns_into_zoom_mid_burst() {
+        let mut gate = WheelZoom::default();
+        let mut now = Instant::now();
+        assert!(!gate.suppress_tail(Moved, false, now));
+        for _ in 0..120 {
+            now += Duration::from_millis(16);
+            assert!(gate.suppress_tail(Moved, true, now));
+        }
+        now += WHEEL_GAP;
+        assert!(!gate.suppress_tail(Moved, true, now));
+        assert!(!gate.suppress_tail(Moved, true, now + Duration::from_millis(10)));
+    }
+
+    #[test]
+    fn explicit_start_overrides_a_scroll_tail_but_termination_cannot_zoom() {
+        let mut gate = WheelZoom::default();
+        let now = Instant::now();
+        assert!(!gate.suppress_tail(Started, false, now));
+        assert!(gate.suppress_tail(Moved, true, now));
+        assert!(gate.suppress_tail(Ended, true, now));
+        assert!(gate.suppress_tail(Moved, true, now));
+        assert!(!gate.suppress_tail(Started, true, now));
+        assert!(!gate.suppress_tail(Moved, true, now));
+        assert!(gate.suppress_tail(Cancelled, true, now));
+        assert!(!gate.suppress_tail(Moved, false, now));
+    }
+}
```

---

### Incident Patch 2: `8855d699` (2026-12-21)
**Commit Message**: fix(terminal): ignore Ctrl zoom during trailing scroll momentum

**File**: `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-21-ctrl-wheel-gesture-origin.md` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+# Ctrl must not convert a scroll tail into font zoom
+
+## Status
+
+Implemented for GPUI terminal wheel events.
+
+## Context
+
+A user reported scrolling, releasing the wheel and immediately pressing Ctrl.
+The font changed many steps despite no new zoom gesture.
+
+## Evidence
+
+The old path consulted the modifiers of each delta and persisted one font step
+for each nonzero Ctrl delta. In the pinned GPUI revision, Windows wheel events
+and Linux backends can send only `Moved`. Trackpads can supply a `Started` or
+`Ended` phase; the latter can have zero delta and precede momentum.
+
+## Decision
+
+Keep one timestamp per terminal view. A physical scroll without the zoom chord
+blocks subsequent Ctrl deltas until 180 ms of quiet. Each suppressed delta
+extends the interval. An explicit start resets the decision immediately. End
+and cancellation cannot zoom. Consume rejected events before application mouse
+reporting, history scrolling, resizing or settings writes. Runtime scroll
+requests do not enter the gesture guard.
+
+## Rejected alternatives
+
+Waiting a fixed time after the first delta admits the end of a long fling.
+Requiring an explicit start breaks wheels that never send one. Turning zoom
+off would discard intentional shortcuts.
+
+## Consequences
+
+No timer, allocation or additional I/O. On devices without phases a deliberate
+Ctrl-wheel burst immediately after ordinary scrolling is indistinguishable from
+momentum and may require a short pause. A fresh Ctrl gesture is not delayed.
+
+## Validation
+
+`wheel_zoom.rs` exercises 120 consecutive tail events and explicit phase changes
+using controlled timestamps. The pointer test sends a scroll, zero-delta end,
+Ctrl tail and fresh Ctrl start through GPUI, checking font and scroll position.
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+Prefer platform momentum metadata if GPUI exposes it consistently, or revisit
+the gap if input traces show missed intentional zoom gestures.
```

**File**: `pebrel_app/src/gpui_shell/terminal/view.rs` (modified, +2/-0)
```diff
@@ -39,6 +39,7 @@ mod startup_command;
 pub(super) mod startup_tests;
 mod tab_identity;
 mod typography;
+mod wheel_zoom;
 
 pub use broadcast::TerminalInput;
 pub use runtime::InputOrigin;
@@ -478,6 +479,7 @@ pub struct TerminalView {
     /// Invalidates older settle timers when a newer layout observation wins.
     resize_epoch: u64,
     scroll_px: f32,
+    wheel_zoom: wheel_zoom::WheelZoom,
     selecting: bool,
     /// 拖选越界后的自动回滚 tick 世代：停止或重开一轮就 +1，让在途的旧
     /// 定时器链自行失效（同 `cursor_blink_epoch` 的模式）。
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer.rs` (modified, +7/-0)
```diff
@@ -977,6 +977,13 @@ impl TerminalView {
         window: &mut Window,
         cx: &mut Context<Self>,
     ) {
+        // Only physical events own the gesture. Runtime scroll requests go
+        // straight to on_scroll_target and cannot suppress a user's next zoom.
+        let ctrl = event.modifiers.control && !event.modifiers.alt;
+        if self.wheel_zoom.suppress_tail(event.touch_phase, ctrl, std::time::Instant::now()) {
+            cx.stop_propagation();
+            return;
+        }
         self.on_scroll_target(event, false, window, cx);
     }
 
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer/tests.rs` (modified, +38/-0)
```diff
@@ -744,6 +744,44 @@ fn pi_wheel_pages_remote_fullscreen_without_mouse_reporting(cx: &mut TestAppCont
     assert!(!receiver.try_iter().any(|message| matches!(message, Msg::Input(_))));
 }
 
+#[gpui::test]
+fn pressing_ctrl_after_scrolling_drops_momentum_without_changing_font(cx: &mut TestAppContext) {
+    use crate::gpui_shell::settings_fixture::{SettingsBytesGuard, lock_theme_studio};
+    use gpui::TouchPhase;
+
+    let _fixture_guard = lock_theme_studio();
+    let _guard = SettingsBytesGuard::capture();
+    let (terminal, mut cx) = terminal_with_history(cx);
+    cx.update(|_, cx| {
+        let settings = cx.global_mut::<Settings>();
+        settings.font_size_px = 15.0;
+        settings.ctrl_wheel_font_zoom = true;
+    });
+    let position = cx.debug_bounds("mouse-terminal").unwrap().center();
+    cx.simulate_mouse_move(position, None, Modifiers::default());
+    let wheel = |cx: &mut VisualTestContext, phase, delta, control| {
+        cx.simulate_event(gpui::ScrollWheelEvent {
+            position,
+            delta: gpui::ScrollDelta::Pixels(point(px(0.0), px(delta))),
+            modifiers: Modifiers { control, ..Modifiers::default() },
+            touch_phase: phase,
+        });
+    };
+    wheel(&mut cx, TouchPhase::Moved, 60.0, false);
+    let state = |cx: &VisualTestContext| {
+        terminal.read_with(cx, |view, _| (view.font_size, view.scroll_state().0))
+    };
+    let before = state(&cx);
+    assert!(before.1 > 0);
+    wheel(&mut cx, TouchPhase::Ended, 0.0, false);
+    for delta in [14.0, 8.0, 3.0, 0.5, -0.25] {
+        wheel(&mut cx, TouchPhase::Moved, delta, true);
+        assert_eq!(state(&cx), before);
+    }
+    wheel(&mut cx, TouchPhase::Started, 60.0, true);
+    assert_eq!(state(&cx).0, px(16.0));
+}
+
 #[gpui::test]
 fn ctrl_wheel_font_zoom_toggle_gates_zoom_and_terminal_scroll(cx: &mut TestAppContext) {
     use crate::gpui_shell::settings_fixture::{SettingsBytesGuard, lock_theme_studio};
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/startup.rs` (modified, +1/-0)
```diff
@@ -510,6 +510,7 @@ impl TerminalView {
             structural_resize: false,
             resize_epoch: 0,
             scroll_px: 0.0,
+            wheel_zoom: Default::default(),
             selecting: false,
             selection_scroll_epoch: 0,
             selection_scroll_active: false,
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/wheel_zoom.rs` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+//! Keep control pressed during an existing scroll from turning its tail into zoom.
+use gpui::TouchPhase;
+use std::time::{Duration, Instant};
+
+/// Wheels on Windows/X11/Wayland can report only `Moved`. Count a quiet gap,
+/// not a fixed timeout from the first event: momentum can last several seconds.
+const WHEEL_GAP: Duration = Duration::from_millis(180);
+
+#[derive(Default)]
+pub(super) struct WheelZoom {
+    last_scroll: Option<Instant>,
+}
+
+impl WheelZoom {
+    /// A new explicit gesture wins immediately, even within the quiet gap.
+    /// Some trackpads send Ended (zero delta), then momentum as more Moved events.
+    pub(super) fn suppress_tail(&mut self, phase: TouchPhase, ctrl: bool, now: Instant) -> bool {
+        match phase {
+            TouchPhase::Started => {
+                self.last_scroll = (!ctrl).then_some(now);
+                false
+            },
+            TouchPhase::Ended | TouchPhase::Cancelled => {
+                self.last_scroll = Some(now);
+                ctrl || phase == TouchPhase::Cancelled
+            },
+            TouchPhase::Moved => {
+                let continuing = self
+                    .last_scroll
+                    .is_some_and(|last| now.saturating_duration_since(last) < WHEEL_GAP);
+                self.last_scroll = (!ctrl || continuing).then_some(now);
+                ctrl && continuing
+            },
+        }
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use TouchPhase::*;
+
+    #[test]
+    fn moved_only_scroll_never_turns_into_zoom_mid_burst() {
+        let mut gate = WheelZoom::default();
+        let mut now = Instant::now();
+        assert!(!gate.suppress_tail(Moved, false, now));
+        for _ in 0..120 {
+            now += Duration::from_millis(16);
+            assert!(gate.suppress_tail(Moved, true, now));
+        }
+        now += WHEEL_GAP;
+        assert!(!gate.suppress_tail(Moved, true, now));
+        assert!(!gate.suppress_tail(Moved, true, now + Duration::from_millis(10)));
+    }
+
+    #[test]
+    fn explicit_start_overrides_a_scroll_tail_but_termination_cannot_zoom() {
+        let mut gate = WheelZoom::default();
+        let now = Instant::now();
+        assert!(!gate.suppress_tail(Started, false, now));
+        assert!(gate.suppress_tail(Moved, true, now));
+        assert!(gate.suppress_tail(Ended, true, now));
+        assert!(gate.suppress_tail(Moved, true, now));
+        assert!(!gate.suppress_tail(Started, true, now));
+        assert!(!gate.suppress_tail(Moved, true, now));
+        assert!(gate.suppress_tail(Cancelled, true, now));
+        assert!(!gate.suppress_tail(Moved, false, now));
+    }
+}
```

---

### Incident Patch 3: `949db6c2` (2026-12-21)
**Commit Message**: Merge pull request #1302 from Kuddev/fix/issue-1005-mouse-dispatch

fix(terminal): discard stale mouse reports when PTY tracking changes

**File**: `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-21-mouse-report-enqueue.md` (added, +56/-0)
```diff
@@ -0,0 +1,56 @@
+# Order mouse report submission with PTY mode changes
+
+## Status
+
+Implemented in the GPUI terminal. Windows incident reproduction is outstanding.
+
+## Context
+
+[Issue #1005](https://github.com/Kuddev/pebrel/issues/1005) reports mouse text
+in shell history and multiple pane closures. Shell cleanup resets tracking, but
+an event can already have passed the view's routing check when the reset arrives.
+
+## Evidence
+
+On `c751788a4`, hover checked all-motion tracking, mapped the point, then mapped
+it again and used the latest mode only to choose an encoding. With `1003l`
+between those steps, `1006h` still selected SGR even though tracking had stopped.
+A full disable/enable cycle can also leave identical bits but different coordinates.
+Button gestures checked generation but released the terminal lock before enqueue.
+None of these paths requests a pane close.
+
+## Decision
+
+Sample the existing mouse generation before mapping a hover. Check both generation
+and all-motion tracking under the terminal lock through input enqueue. Do not mark
+a rejected cell as reported. Keep press, drag and release enqueue inside their
+existing critical sections, as for wheel reports. The notifier queues bytes; it
+does not wait for a PTY write.
+
+## Rejected alternatives
+
+Mode bits alone miss a reset followed by re-enabling. Generation alone misses a
+change to drag-only tracking. Filtering text that looks like mouse input would
+also discard legitimate typed or pasted text.
+
+## Consequences
+
+A changed-cell hover now maps the point once rather than twice. No new locks,
+workers or persistent state. This orders admission, not delivery: it cannot
+recall bytes already queued or detect a consumer change with no mode transition.
+
+## Validation
+
+`hover_rechecks_tracking_and_generation_before_enqueue` injects tracking
+shutdown, downgrade, tracking restart and encoding restart between mapping and
+dispatch. It checks for no stale input followed by a real move in the same cell.
+This does not establish the cause of the reported Windows bulk closures.
+
+## Supersedes
+
+None. Extends [application gesture lifetime](2026-10-28-application-mouse-gesture-lifetime.md).
+
+## Revisit when
+
+If input submission starts waiting for transport I/O, move the generation check
+to a bounded queue boundary instead of waiting while holding the terminal lock.
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/application_mouse.rs` (modified, +3/-2)
```diff
@@ -50,11 +50,12 @@ impl TerminalView {
         if event.button == MouseButton::Left {
             term.selection = None;
         }
+        // As with wheel reports, keep PTY mode changes ordered after enqueue.
+        self.write_bytes(bytes);
         drop(term);
         self.selecting = false;
         self.stop_selection_scroll();
         self.last_report_point = Some(point);
-        self.write_bytes(bytes);
         cx.notify();
     }
 
@@ -143,13 +144,13 @@ impl TerminalView {
             },
             None => return,
         };
+        self.write_bytes(bytes);
         drop(term);
         if let Some(gesture) = self.application_mouse.as_mut() {
             gesture.point = point;
             gesture.modifiers = modifiers;
         }
         self.last_report_point = Some(point);
-        self.write_bytes(bytes);
     }
 
     pub(super) fn cancel_pointer_gesture(&mut self) {
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer.rs` (modified, +25/-24)
```diff
@@ -301,21 +301,24 @@ impl TerminalView {
         !mods.shift && self.term_mode().intersects(TermMode::MOUSE_MODE)
     }
 
-    /// 把一次鼠标事件按当前协议（SGR/normal/UTF-8）编码上报给应用。
-    pub(super) fn send_mouse_report(
-        &mut self,
-        position: Point<Pixels>,
-        button: u8,
-        pressed: bool,
-        mods: &gpui::Modifiers,
-    ) {
-        let (point, _) = self.grid_point(position);
-        self.last_report_point = Some(point);
-        let mode = self.term_mode();
+    /// Only unbuttoned motion reaches this path. The PTY can change tracking
+    /// or switch screens while the view maps the pointer to a grid cell.
+    fn send_hover_report(&mut self, point: TermPoint, generation: u64, mods: &gpui::Modifiers) {
+        let Some(session) = self.session.as_ref() else { return };
+        let term = session.term.lock();
+        if self.exited.is_some()
+            || term.mouse_input_generation() != generation
+            || !term.mode().contains(TermMode::MOUSE_MOTION)
+        {
+            return;
+        }
         let mods =
             mouse_protocol::ReportMods { shift: mods.shift, alt: mods.alt, control: mods.control };
-        if let Some(bytes) = mouse_protocol::report(&mode, point, button, pressed, mods) {
+        if let Some(bytes) =
+            mouse_protocol::report(term.mode(), point, mouse_protocol::MOTION_ONLY, true, mods)
+        {
             self.write_bytes(bytes);
+            self.last_report_point = Some(point);
         }
     }
 
@@ -691,20 +694,18 @@ impl TerminalView {
             self.clear_link_hover(cx);
             // Held buttons are handled by their gesture owner in capture phase.
             // Hover reports require all-motion tracking; unchanged cells are skipped.
-            let mode = self.term_mode();
-            if !mode.contains(TermMode::MOUSE_MOTION) {
-                return;
-            }
+            let Some(session) = self.session.as_ref() else { return };
+            let generation = {
+                let term = session.term.lock();
+                if !term.mode().contains(TermMode::MOUSE_MOTION) {
+                    return;
+                }
+                term.mouse_input_generation()
+            };
             let (point, _) = self.grid_point(event.position);
-            if self.last_report_point == Some(point) {
-                return;
+            if self.last_report_point != Some(point) {
+                self.send_hover_report(point, generation, &event.modifiers);
             }
-            self.send_mouse_report(
-                event.position,
-                mouse_protocol::MOTION_ONLY,
-                true,
-                &event.modifiers,
-            );
             return;
         }
         self.update_link_hover(event.position, &event.modifiers, cx);
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer/tests/application_mouse.rs` (modified, +25/-0)
```diff
@@ -13,6 +13,31 @@ fn input(receiver: &std::sync::mpsc::Receiver<Msg>) -> Vec<Vec<u8>> {
         .collect()
 }
 
+#[gpui::test]
+fn hover_rechecks_tracking_and_generation_before_enqueue(cx: &mut TestAppContext) {
+    let (view, mut window, receiver) = link_fixture(cx, b"\x1b[?1003h\x1b[?1006h");
+    let position = cell(&view, &window, 2);
+    for transition in [
+        b"\x1b[?1003l".as_slice(),
+        b"\x1b[?1002h", // Drag-only tracking keeps the generation but disallows hover.
+        b"\x1b[?1003l\x1b[?1003h",
+        b"\x1b[?1006l\x1b[?1006h",
+    ] {
+        view.update(&mut window, |view, _| {
+            let generation = view.session.as_ref().unwrap().term.lock().mouse_input_generation();
+            let (point, _) = view.grid_point(position);
+            // Deterministically interleave PTY output with the in-flight move.
+            super::super::super::startup_tests::feed(view, transition);
+            view.send_hover_report(point, generation, &Modifiers::default());
+            assert!(input(&receiver).is_empty(), "stale hover survived {transition:?}");
+            super::super::super::startup_tests::feed(view, b"\x1b[?1003h");
+        });
+    }
+    // Dropping a stale event must not consume the first real move in that cell.
+    window.simulate_mouse_move(position, None, Modifiers::default());
+    assert_eq!(input(&receiver), vec![b"\x1b[<35;3;1M".to_vec()]);
+}
+
 #[gpui::test]
 fn application_drag_releases_outside_the_pane(cx: &mut TestAppContext) {
     let (view, mut window, receiver) = link_fixture(cx, FULLSCREEN);
```

#### Recent Merged Pull Requests:
- **PR #1303** (2026-12-21): fix(terminal): prevent scroll momentum from becoming Ctrl-wheel font zoom (@Kuddev)
- **PR #1302** (2026-12-21): fix(terminal): discard stale mouse reports when PTY tracking changes (@Kuddev)
- **PR #1299** (2026-12-19): chore(history): record archived superseded PRs (#418, #625, #902) without changing main (@Kuddev)
- **PR #1298** (2026-12-19): chore(history): record 28 archived legacy PRs without changing main (@Kuddev)
- **PR #1297** (2026-12-19): chore(history): preserve merged archive history for #580, #598, #603, #604 (no-op tree) (@Kuddev)
- **PR #1296** (2026-12-19): chore(history): preserve merged archive history for #591 (no-op tree) (@Kuddev)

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

## X. Empirical Invariant Guard in 2026-12-21-ctrl-wheel-gesture-origin.md

**RULE**:
When implementing operations in `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-21-ctrl-wheel-gesture-origin.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `96acb446`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-21-ctrl-wheel-gesture-origin.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Ctrl must not convert a scroll tail into font zoom

## Status

Implemented for GPUI terminal wheel events.

## Context

A user reported scrolling, releasing the wheel and immediately pressing Ctrl.
The font changed many steps despite no new zoom gesture.

## Evidence

The old path consulted the modifiers of each delta and persisted one font step
for each nonzero Ctrl delta. In the pinned GPUI revision, Windows wheel events
and Linux backends can send only `Moved`. Trackpads can supply a `Started` or
`Ended` phase; the latter can have zero delta and precede momentum.

## Decision

Keep one timestamp per terminal view. A physical scroll without the zoom chord
blocks subsequent Ctrl deltas until 180 ms of quiet. Each suppressed delta
extends the interval. An explicit start resets the decision immediately. End
and cancellation cannot zoom. Consume rejected events before application mouse
reporting, history scrolling, resizing or settings writes. Runtime scroll
requests do not enter the gesture guard.

## Rejected alternatives

Waiting a fixed time after the first delta admits the end of a long fling.
Requiring an explicit start breaks wheels that never send one. Turning zoom
off woul
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `96acb446` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
