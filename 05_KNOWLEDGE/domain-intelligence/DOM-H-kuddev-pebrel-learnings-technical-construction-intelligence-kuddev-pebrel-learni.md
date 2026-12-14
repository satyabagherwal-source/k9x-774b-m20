# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T23:57:57.227Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T23:57:57.227Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `2e07a827`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T23:57:36.206Z  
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
> **Harvest Timestamp**: 2026-12-14T23:57:36.033Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: A fast, GPU-accelerated cross-platform terminal, SSH workspace, and native home for AI CLI workflows, written in Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4119 stars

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
- **Issue #1250** (2026-12-14): **[Bug] 终端文字乱码**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  25H2  ### Pebrel version / 版本号  2.6.6  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  Gemini CLI / other AI agent — 其他 AI agent  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  Terminal rendering / scrolling / selection / garbled text — 终端渲染、滚动、选区、乱码  ### Did it work in a previous version? / 旧版本是否正常？  Not sure / 不确定  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1.打开Pebrel 2.输入agy进入agy cli 3.输入指令,查看结果  ### Expected behavior / 期望结果  文字正常显示  ### Actual behavior / 实际结果  文字乱码:  <img width="1615" height="907" alt="image" src="https://github.com/user-attachments/assets/99308981-5f9f-4dca-a0dd-1e15763824c0" />  同一会话,部分文字正常显示,部分文字异常:  <img width="1622" height="668" alt="image" src="https://github.com/user-attachments/assets/d37f1896-4da7-4c81-b055-2cd7d4aff6ba" />  ### Logs / screenshots / 日志或截图  <img width="1622" height="668" alt="image" src="https://github.com/user-attachments/assets/e4c6abfe-56d1-4f58-a7fb-652ac2147be2" />  ### Non-default settings / 改过的设置  _No response_  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 - [x] I removed passwords, private keys, tokens and other

- **Issue #1231** (2026-12-14): **[Bug] 设置页左侧分类布局样式对齐**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows 11 26H2   ### Pebrel version / 版本号  2.6.7  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  Settings / theme / layout / blur — 设置页、主题、布局、模糊背景  ### Did it work in a previous version? / 旧版本是否正常？  Not sure / 不确定  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1. 启动 Pebrel 2. 打开设置页，即可看到布局错误问题  ### Expected behavior / 期望结果  左侧分类保持对齐  ### Actual behavior / 实际结果  <img width="269" height="771" alt="image" src="https://github.com/user-attachments/assets/8663dca0-a748-44f2-969e-0747b43eceb5" />  ### Logs / screenshots / 日志或截图  <img width="269" height="771" alt="image" src="https://github.com/user-attachments/assets/62cf73b7-620d-4a15-9993-8a93e77358f1" />  ### Non-default settings / 改过的设置  _No response_  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 - [x] I removed passwords, private keys, tokens and other secrets / 已删除敏感信息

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

### Incident Patch 1: `663521cf` (2026-12-14)
**Commit Message**: Merge pull request #1280 from Kuddev/integrate/issue-bugfixes-20261215

fix: resolve verified reflow, selection contrast, agent session cleanup, and shell mouse-reset bugs

**File**: `pebrel_app/res/shell/bashrc` (modified, +1/-1)
```diff
@@ -59,7 +59,7 @@ _nebula_preexec() {
 _nebula_capture_status() {
     _nebula_last_status=${1:-$?}
     # A killed TUI cannot turn mouse reporting off before Readline takes input again.
-    if [[ $_nebula_last_status == 137 && -t 1 ]]; then
+    if (( _nebula_last_status > 128 && _nebula_last_status <= 192 )) && [[ -t 1 ]]; then
         printf '\e[?1000l\e[?1002l\e[?1003l\e[?1006l'
     fi
     if [[ ${_nebula_native_preexec:-0} == 1 ]]; then
```

**File**: `pebrel_app/res/shell/powershell.ps1` (modified, +3/-0)
```diff
@@ -14,6 +14,9 @@ if (-not $ExecutionContext.SessionState.PSVariable.GetValue('global:PebrelUnixRe
     function global:Write-PebrelUnixPrompt {
         param($Succeeded, $ExitCode, $Rendered)
         $code = if ($Succeeded) { 0 } elseif ($ExitCode) { $ExitCode } else { 1 }
+        if ($code -lt 0 -or ($code -gt 128 -and $code -le 192)) {
+            [Console]::Write("$([char]27)[?1000l$([char]27)[?1002l$([char]27)[?1003l$([char]27)[?1006l")
+        }
         [Console]::Write("$([char]27)]133;D;$code$([char]7)")
         [Console]::Write("$([char]27)]1337;SetUserVar=pebrel_shell=$global:PebrelShellToken$([char]7)")
         if ($global:PebrelCompletionInputReady) {
```

**File**: `pebrel_app/res/shell/zshrc` (modified, +4/-0)
```diff
@@ -57,6 +57,10 @@ _nebula_preexec() {
 
 _nebula_precmd() {
     local status_code=$?
+    # A killed TUI cannot turn mouse reporting off before ZLE takes input again.
+    if (( status_code > 128 && status_code <= 192 )) && [[ -t 1 ]]; then
+        printf '\e[?1000l\e[?1002l\e[?1003l\e[?1006l'
+    fi
     printf '\e]1337;SetUserVar=pebrel_shell=%s\a' "$__pebrel_shell_token"
     if typeset -f __pebrel_editor_ready_report >/dev/null; then __pebrel_editor_ready_report; fi
     if [[ ${_nebula_command_running:-0} == 1 ]]; then
```

**File**: `pebrel_app/src/display/ui/tokens.rs` (modified, +2/-2)
```diff
@@ -156,8 +156,8 @@ pub mod terminal_feedback {
     pub const APPLICATION_CURSOR_MIN_CONTRAST: f64 = 3.0;
     pub const STROKE_CURSOR_ALPHA_LIGHT: f32 = 0.72;
     pub const STROKE_CURSOR_ALPHA_DARK: f32 = 0.82;
-    pub const SELECTION_ALPHA_LIGHT: f32 = 0.15;
-    pub const SELECTION_ALPHA_DARK: f32 = 0.22;
+    pub const SELECTION_ALPHA_LIGHT: f32 = 0.26;
+    pub const SELECTION_ALPHA_DARK: f32 = 0.30;
     /// WCAG AA normal-text floor for application-owned terminal RGB colors.
     pub const FIXED_TEXT_MIN_CONTRAST: f64 = 4.5;
 }
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/activity_tests.rs` (modified, +58/-0)
```diff
@@ -48,6 +48,64 @@ fn wsl_claude_session_end_without_shell_markers_clears_the_saved_agent(cx: &mut
     });
 }
 
+#[gpui::test]
+fn exiting_foreground_agent_emits_session_identity_changed_for_checkpoint(cx: &mut TestAppContext) {
+    use std::cell::Cell;
+    use std::rc::Rc;
+
+    let (view, window, _) = open(cx);
+    let identity_events = Rc::new(Cell::new(0usize));
+    let observed = identity_events.clone();
+    let _subscription = view.update(window, |_, cx| {
+        cx.subscribe(&view, move |_, _, event, _| {
+            if matches!(event, TerminalViewEvent::SessionIdentityChanged) {
+                observed.set(observed.get() + 1);
+            }
+        })
+    });
+
+    view.update(window, |view, cx| {
+        view.suggest.suggest_env =
+            crate::display::SuggestEnv::Wsl { distro: "session-end-434".into() };
+        assert!(view.handle_ai_hook(&remote_hook("exited", "SessionStart", "434:2", 1), cx));
+        assert!(view.session_agent().is_some());
+    });
+    window.run_until_parked();
+    let after_start = identity_events.get();
+    assert!(after_start >= 1, "starting an agent must checkpoint its session identity");
+
+    view.update(window, |view, cx| {
+        assert!(view.handle_ai_hook(&remote_hook("exited", "SessionEnd", "434:2", 2), cx));
+        assert!(view.session_agent().is_none());
+    });
+    window.run_until_parked();
+    assert!(
+        identity_events.get() > after_start,
+        "SessionEnd must emit SessionIdentityChanged so session.json clears the exited agent"
+    );
+
+    let before_command_done = identity_events.get();
+    view.update(window, |view, cx| {
+        assert!(view.handle_ai_hook(&remote_hook("cmd-done", "SessionStart", "434:3", 1), cx));
+    });
+    window.run_until_parked();
+    let after_second_start = identity_events.get();
+    assert!(after_second_start > before_command_done);
+
+    view.update(window, |view, cx| {
+        view.process_event(
+            TermEvent::CommandDone { exit_code: Some(0), empty_prompt_zone: false },
+            cx,
+        );
+        assert!(view.session_agent().is_none());
+    });
+    window.run_until_parked();
+    assert!(
+        identity_events.get() > after_second_start,
+        "CommandDone clearing an agent must emit SessionIdentityChanged"
+    );
+}
+
 #[gpui::test]
 fn runtime_attention_details_track_hook_requests_and_disappear_after_resolution(
     cx: &mut TestAppContext,
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/agent_activity.rs` (modified, +3/-1)
```diff
@@ -119,7 +119,9 @@ impl TerminalView {
                 event.source == "pi" && event.kind != AiHookKind::SessionEnd,
             );
         }
-        if let Some(target) = target {
+        if event.kind != AiHookKind::SessionEnd
+            && let Some(target) = target
+        {
             let previous = self.recovery.target.clone();
             self.recovery.confirm(target);
             if previous != self.recovery.target {
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/runtime.rs` (modified, +4/-0)
```diff
@@ -170,6 +170,7 @@ impl TerminalView {
     /// the primary edge; the cached-prompt path calls the same reset so the two
     /// lifecycle routes cannot drift apart.
     pub(super) fn clear_foreground_agent_state(&mut self, cx: &mut Context<Self>) -> bool {
+        let previous_identity = self.session_agent();
         if let Some(session) = &self.session {
             session.term.lock().set_redraw_anchor_enabled(false);
         }
@@ -208,6 +209,9 @@ impl TerminalView {
         self.suggest.pending_command_prompt = None;
         self.awaiting_input = false;
         self.sync_program_progress(cx);
+        if self.session_agent() != previous_identity {
+            cx.emit(TerminalViewEvent::SessionIdentityChanged);
+        }
         title_changed
     }
 
```

**File**: `pebrel_settings/src/custom_theme.rs` (modified, +5/-1)
```diff
@@ -55,7 +55,11 @@ impl ThemeDefinition {
                     cursor_text: Some(term.background),
                     cursor_stroke: Some(palette.accent),
                     selection_foreground: Some(palette.foreground),
-                    selection_background: Some(palette.shell),
+                    selection_background: Some(crate::themes::selection_background(
+                        term.background,
+                        palette.accent,
+                        term.is_light,
+                    )),
                 }
             }
         });
```

---

### Incident Patch 2: `fb7a975f` (2026-12-14)
**Commit Message**: fix(shell): reset stale mouse reporting after abnormal TUI exits across shells

Previously only bash cleared mouse reporting modes (?1000l/?1002l/?1003l/?1006l)
and only for exit status 137 (SIGKILL). Extend the same reset to all fatal
POSIX signal exits (129..=192) in bash, zsh, and Windows Git Bash, and to
negative NTSTATUS or fatal signal exits in Unix and Windows PowerShell prompts
so a crashed or killed fullscreen TUI cannot leak SGR mouse reports into the
shell prompt. Also extract the Windows TTY unit tests into tty/windows/test/mod.rs
to keep tty/windows/mod.rs within the line budget.

Refs #1005

**File**: `pebrel_app/res/shell/bashrc` (modified, +1/-1)
```diff
@@ -59,7 +59,7 @@ _nebula_preexec() {
 _nebula_capture_status() {
     _nebula_last_status=${1:-$?}
     # A killed TUI cannot turn mouse reporting off before Readline takes input again.
-    if [[ $_nebula_last_status == 137 && -t 1 ]]; then
+    if (( _nebula_last_status > 128 && _nebula_last_status <= 192 )) && [[ -t 1 ]]; then
         printf '\e[?1000l\e[?1002l\e[?1003l\e[?1006l'
     fi
     if [[ ${_nebula_native_preexec:-0} == 1 ]]; then
```

**File**: `pebrel_app/res/shell/powershell.ps1` (modified, +3/-0)
```diff
@@ -14,6 +14,9 @@ if (-not $ExecutionContext.SessionState.PSVariable.GetValue('global:PebrelUnixRe
     function global:Write-PebrelUnixPrompt {
         param($Succeeded, $ExitCode, $Rendered)
         $code = if ($Succeeded) { 0 } elseif ($ExitCode) { $ExitCode } else { 1 }
+        if ($code -lt 0 -or ($code -gt 128 -and $code -le 192)) {
+            [Console]::Write("$([char]27)[?1000l$([char]27)[?1002l$([char]27)[?1003l$([char]27)[?1006l")
+        }
         [Console]::Write("$([char]27)]133;D;$code$([char]7)")
         [Console]::Write("$([char]27)]1337;SetUserVar=pebrel_shell=$global:PebrelShellToken$([char]7)")
         if ($global:PebrelCompletionInputReady) {
```

**File**: `pebrel_app/res/shell/zshrc` (modified, +4/-0)
```diff
@@ -57,6 +57,10 @@ _nebula_preexec() {
 
 _nebula_precmd() {
     local status_code=$?
+    # A killed TUI cannot turn mouse reporting off before ZLE takes input again.
+    if (( status_code > 128 && status_code <= 192 )) && [[ -t 1 ]]; then
+        printf '\e[?1000l\e[?1002l\e[?1003l\e[?1006l'
+    fi
     printf '\e]1337;SetUserVar=pebrel_shell=%s\a' "$__pebrel_shell_token"
     if typeset -f __pebrel_editor_ready_report >/dev/null; then __pebrel_editor_ready_report; fi
     if [[ ${_nebula_command_running:-0} == 1 ]]; then
```

**File**: `pebrel_terminal/src/tty/windows/mod.rs` (modified, +10/-790)
```diff
@@ -463,7 +463,12 @@ $global:NebulaPromptTemplate = {
         if (-not $originalDollarQuestion) {
             $nebExit = if ($null -ne $originalLastExitCode -and $originalLastExitCode -ne 0) { $originalLastExitCode } else { 1 }
         }
-        if ($outermost) { [Console]::Write("$e]133;D;$nebExit$([char]7)") }
+        if ($outermost) {
+            if ($nebExit -lt 0 -or ($nebExit -gt 128 -and $nebExit -le 192)) {
+                [Console]::Write("$e[?1000l$e[?1002l$e[?1003l$e[?1006l")
+            }
+            [Console]::Write("$e]133;D;$nebExit$([char]7)")
+        }
         $useShellPrompt = -not (Get-NebulaBoolSetting 'powerline' $true)
         if ($useShellPrompt -and $outermost) {
             # Host output from the original function (including Write-Host) belongs inside the prompt.
@@ -999,6 +1004,9 @@ __nebula_precmd() {
     # PIPESTATUS 只剩下 local/assignment 的结果，而不是用户的管道结果。
     NEBULA_CMD_STATUS=$? NEBULA_PIPE_STATUS=("${PIPESTATUS[@]}")
     local cmd_status="$NEBULA_CMD_STATUS" end_ms=""
+    if (( cmd_status > 128 && cmd_status <= 192 )) && [[ -t 1 ]]; then
+        printf '\033[?1000l\033[?1002l\033[?1003l\033[?1006l'
+    fi
     printf '\033]1337;SetUserVar=pebrel_shell=%s\007' "$__pebrel_shell_token"
     if typeset -f __pebrel_editor_ready_report >/dev/null; then __pebrel_editor_ready_report; fi
 
@@ -1206,792 +1214,4 @@ pub fn win32_string<S: AsRef<OsStr> + ?Sized>(value: &S) -> Vec<u16> {
 }
 
 #[cfg(test)]
-mod test {
-    mod bash_input;
-    mod git_branch_encoding;
-    mod provider_listing;
-    use std::io::Write;
-    use std::process::{Command, Stdio};
-
-    use crate::tty::windows::{
-        NEBULA_BASH_RC, NEBULA_PROMPT_PS1, NebulaRuntimeSettings, NebulaShellExecutor,
-        explicit_bash_integration_args, nebula_default_shell, nebula_find_bash,
-        powershell_integration_args,
-    };
-    use crate::tty::{Options, Shell};
-
-    #[test]
-    fn powershell_cat_defaults_to_utf8() {
-        assert!(NEBULA_PROMPT_PS1.contains("PSDefaultParameterValues['Get-Content:Encoding']"));
-    }
-
-    #[test]
-    fn powershell_startup_uses_the_rust_http_proxy_marker() {
-        assert!(NEBULA_PROMPT_PS1.contains("$env:PEBREL_HTTP_PROXY"));
-        assert!(NEBULA_PROMPT_PS1.contains("$PSVersionTable.PSEdition"));
-        assert!(NEBULA_PROMPT_PS1.contains("[System.Net.WebRequest]::DefaultWebProxy"));
-        assert!(NEBULA_PROMPT_PS1.contains("Invoke-WebRequest"));
-        assert!(NEBULA_PROMPT_PS1.contains("${command}:Proxy"));
-        assert!(!NEBULA_PROMPT_PS1.contains("ssh_proxy_mode"));
-        assert!(!NEBULA_PROMPT_PS1.contains("ssh_proxy_url"));
-    }
-
-    /// gpui keymap 在传统 VT 路径把 Ctrl+Backspace 编成 \x17（Ctrl+W）；
-    /// 托管 PowerShell 必须把它绑到 BackwardKillWord，否则仍是单字符退格。
-    #[test]
-    fn powershell_ctrl_backspace_binds_backward_kill_word_in_the_managed_prompt() {
-        assert!(
-            NEBULA_PROMPT_PS1
-                .contains("Set-PSReadLineKeyHandler -Key Ctrl+w -Function BackwardKillWord")
-        );
-    }
-
-    #[test]
-    fn powershell_prompt_preserves_previous_hooks_and_both_status_channels() {
-        assert!(NEBULA_PROMPT_PS1.contains("NebulaPreviousPrompt"));
-        assert!(NEBULA_PROMPT_PS1.contains("NebulaPreviousPSConsoleHostReadLine"));
-        assert!(NEBULA_PROMPT_PS1.contains("$originalDollarQuestion = $global:?"));
-        assert!(NEBULA_PROMPT_PS1.contains("$global:LASTEXITCODE = $originalLastExitCode"));
-        assert!(NEBULA_PROMPT_PS1.contains("Write-Error '' -ErrorAction Ignore"));
-        assert!(
-            !NEBULA_PROMPT_PS1.contains("return $output"),
-            "an early return would skip common $? restoration"
-        );
-    }
-
-    #[test]
-    fn disabling_powerline_restores_the_shell_prompt_and_keeps_command_boundaries() {
-        let prelude = format!("{PS_PRELUDE}\n$expected = (prompt) -join ''");
-        for shell in ["powershell", "pwsh"] {
-            run_powershell_case(shell, &prelude, include_str!("test/native_prompt.ps1"));
-        }
-    }
-
-    #[test]
-    fn powershell_prompt_detects_a_user_prompt_by_its_body() {
-        assert!(NEBULA_PROMPT_PS1.contains("function global:Test-NebulaUserPrompt"));
-        assert!(
-            NEBULA_PROMPT_PS1
-                .contains("$body.Contains('$executionContext.SessionState.Path.CurrentLocation')"),
-            "内置提示符的判据只能是函数体"
-        );
-        assert!(NEBULA_PROMPT_PS1.contains("$global:NebulaUserOwnsPrompt"));
-        assert!(
-            NEBULA_PROMPT_PS1.contains("Set-Item -Path function:global:prompt"),
-            "prompt 被会话中途替换后必须能重新包回来"
-        );
-    }
-
-    #[test]
-    fn powershell_reports_absolute_cwd_while_displaying_home_as_tilde() {
-        assert!(NEBULA_PROMPT_PS1.contains("$cwd = (Get-Location).Path"));
-        assert!(NEBULA_PROMPT_PS1.contains("$loc = $cwd"));
-        assert!(NEBULA_PROMPT_PS1.contains("$loc = '~' + $loc.Substring($hp.Length)"));
-        assert!(NEBULA_PROMPT_PS1.conta
```

**File**: `pebrel_terminal/src/tty/windows/test/mod.rs` (added, +779/-0)
```diff
@@ -0,0 +1,779 @@
+mod bash_input;
+mod git_branch_encoding;
+mod provider_listing;
+use std::io::Write;
+use std::process::{Command, Stdio};
+
+use crate::tty::windows::{
+    NEBULA_BASH_RC, NEBULA_PROMPT_PS1, NebulaRuntimeSettings, NebulaShellExecutor,
+    explicit_bash_integration_args, nebula_default_shell, nebula_find_bash,
+    powershell_integration_args,
+};
+use crate::tty::{Options, Shell};
+
+#[test]
+fn powershell_cat_defaults_to_utf8() {
+    assert!(NEBULA_PROMPT_PS1.contains("PSDefaultParameterValues['Get-Content:Encoding']"));
+}
+
+#[test]
+fn powershell_startup_uses_the_rust_http_proxy_marker() {
+    assert!(NEBULA_PROMPT_PS1.contains("$env:PEBREL_HTTP_PROXY"));
+    assert!(NEBULA_PROMPT_PS1.contains("$PSVersionTable.PSEdition"));
+    assert!(NEBULA_PROMPT_PS1.contains("[System.Net.WebRequest]::DefaultWebProxy"));
+    assert!(NEBULA_PROMPT_PS1.contains("Invoke-WebRequest"));
+    assert!(NEBULA_PROMPT_PS1.contains("${command}:Proxy"));
+    assert!(!NEBULA_PROMPT_PS1.contains("ssh_proxy_mode"));
+    assert!(!NEBULA_PROMPT_PS1.contains("ssh_proxy_url"));
+}
+
+/// gpui keymap 在传统 VT 路径把 Ctrl+Backspace 编成 \x17（Ctrl+W）；
+/// 托管 PowerShell 必须把它绑到 BackwardKillWord，否则仍是单字符退格。
+#[test]
+fn powershell_ctrl_backspace_binds_backward_kill_word_in_the_managed_prompt() {
+    assert!(
+        NEBULA_PROMPT_PS1
+            .contains("Set-PSReadLineKeyHandler -Key Ctrl+w -Function BackwardKillWord")
+    );
+}
+
+#[test]
+fn powershell_prompt_preserves_previous_hooks_and_both_status_channels() {
+    assert!(NEBULA_PROMPT_PS1.contains("NebulaPreviousPrompt"));
+    assert!(NEBULA_PROMPT_PS1.contains("NebulaPreviousPSConsoleHostReadLine"));
+    assert!(NEBULA_PROMPT_PS1.contains("$originalDollarQuestion = $global:?"));
+    assert!(NEBULA_PROMPT_PS1.contains("$global:LASTEXITCODE = $originalLastExitCode"));
+    assert!(NEBULA_PROMPT_PS1.contains("Write-Error '' -ErrorAction Ignore"));
+    assert!(
+        !NEBULA_PROMPT_PS1.contains("return $output"),
+        "an early return would skip common $? restoration"
+    );
+}
+
+#[test]
+fn disabling_powerline_restores_the_shell_prompt_and_keeps_command_boundaries() {
+    let prelude = format!("{PS_PRELUDE}\n$expected = (prompt) -join ''");
+    for shell in ["powershell", "pwsh"] {
+        run_powershell_case(shell, &prelude, include_str!("native_prompt.ps1"));
+    }
+}
+
+#[test]
+fn powershell_prompt_detects_a_user_prompt_by_its_body() {
+    assert!(NEBULA_PROMPT_PS1.contains("function global:Test-NebulaUserPrompt"));
+    assert!(
+        NEBULA_PROMPT_PS1
+            .contains("$body.Contains('$executionContext.SessionState.Path.CurrentLocation')"),
+        "内置提示符的判据只能是函数体"
+    );
+    assert!(NEBULA_PROMPT_PS1.contains("$global:NebulaUserOwnsPrompt"));
+    assert!(
+        NEBULA_PROMPT_PS1.contains("Set-Item -Path function:global:prompt"),
+        "prompt 被会话中途替换后必须能重新包回来"
+    );
+}
+
+#[test]
+fn powershell_reports_absolute_cwd_while_displaying_home_as_tilde() {
+    assert!(NEBULA_PROMPT_PS1.contains("$cwd = (Get-Location).Path"));
+    assert!(NEBULA_PROMPT_PS1.contains("$loc = $cwd"));
+    assert!(NEBULA_PROMPT_PS1.contains("$loc = '~' + $loc.Substring($hp.Length)"));
+    assert!(NEBULA_PROMPT_PS1.contains("NEBULA|$cwd|$branch"));
+    assert!(
+        !NEBULA_PROMPT_PS1.contains("NEBULA|$loc|$branch"),
+        "the display-only tilde path must not leak into cwd consumers"
+    );
+}
+
+#[test]
+fn disabling_powerline_keeps_the_complete_osc_lifecycle() {
+    let toggle = NEBULA_PROMPT_PS1
+        .find("Get-NebulaBoolSetting 'powerline'")
+        .expect("powerline visual branch");
+    let done = NEBULA_PROMPT_PS1.find("]133;D;").expect("OSC command done");
+    let prompt = NEBULA_PROMPT_PS1.find("]133;A").expect("prompt boundary");
+    let start = NEBULA_PROMPT_PS1[toggle..].find("]133;C").expect("OSC command start");
+
+    assert!(done < toggle, "command completion must not depend on the visual branch");
+    assert!(
+        prompt < toggle + start,
+        "the powerline-off prompt and ReadLine wrapper must both stay"
+    );
+}
+
+#[test]
+fn shell_integrations_share_the_portable_settings_override() {
+    for script in [NEBULA_PROMPT_PS1, NEBULA_BASH_RC] {
+        assert!(script.contains("PEBREL_CONFIG_DIR"));
+        assert!(script.contains("NEBULA_CONFIG_DIR"));
+        assert!(script.contains("pebrel_settings.txt"));
+        assert!(script.find("PEBREL_CONFIG_DIR") < script.find("NEBULA_CONFIG_DIR"));
+    }
+}
+
+#[test]
+fn shell_integrations_clear_stale_mouse_reporting_after_abnormal_exit() {
+    assert!(NEBULA_PROMPT_PS1.contains("$e[?1000l$e[?1002l$e[?1003l$e[?1006l"));
+    assert!(NEBULA_BASH_RC.contains(r"\033[?1000l\033[?1002l\033[?1003l\033[?1006l"));
+}
+
+#[test]
+fn explicit_powershell_keeps_existing_args_and_adds_only_integration() {
+    let script = std::path::Path::new(r"C:\Temp Folder\nebula_prompt.ps1");
+    let args = powershell_integration_args(vec!["-NoLogo".to_owned()], scri
```

**File**: `scripts/tests/test_shell_integration.py` (modified, +25/-5)
```diff
@@ -311,14 +311,34 @@ def test_bash_startup_can_replace_the_login_prompt_hook(self) -> None:
 
     def test_bash_clears_mouse_reporting_after_a_killed_foreground_command(self) -> None:
         session = self.start("bash", "PROMPT_COMMAND='printf \"STATUS=%s_END\" \"$?\"'\n")
-        output = session.command(r"""sh -c 'printf "\033[?1000h\033[?1006h"; kill -KILL $$'""",
-                                 b"\x1b]133;D;137\x07")
         reset = b"\x1b[?1000l\x1b[?1002l\x1b[?1003l\x1b[?1006l"
-        self.assertIn(b"\x1b[?1000h\x1b[?1006h", output)
-        self.assertIn(reset, output)
-        self.assertLess(output.index(reset), output.index(b"STATUS=137_END"))
+        for sig, code in (("KILL", 137), ("TERM", 143)):
+            output = session.command(
+                rf"""sh -c 'printf "\033[?1000h\033[?1006h"; kill -{sig} $$'""",
+                f"\x1b]133;D;{code}\x07".encode(),
+            )
+            self.assertIn(b"\x1b[?1000h\x1b[?1006h", output)
+            self.assertIn(reset, output)
+            self.assertLess(output.index(reset), output.index(f"STATUS={code}_END".encode()))
         self.assertNotIn(reset, session.command("false", b"\x1b]133;D;1\x07"))
 
+    def test_zsh_clears_mouse_reporting_after_a_killed_foreground_command(self) -> None:
+        session = self.start(
+            "zsh",
+            "autoload -Uz add-zsh-hook\n_user_precmd() { printf 'STATUS=%s_END' \"$?\"; }\n"
+            "add-zsh-hook precmd _user_precmd\n",
+        )
+        reset = b"\x1b[?1000l\x1b[?1002l\x1b[?1003l\x1b[?1006l"
+        for sig, code in (("KILL", 137), ("TERM", 143)):
+            output = session.command(
+                rf"""sh -c 'printf "\033[?1000h\033[?1006h"; kill -{sig} $$'""",
+                f"STATUS={code}_END".encode(),
+            )
+            self.assertIn(b"\x1b[?1000h\x1b[?1006h", output)
+            self.assertIn(reset, output)
+            self.assertLess(output.index(reset), output.index(f"STATUS={code}_END".encode()))
+        self.assertNotIn(reset, session.command("false", b"STATUS=1_END"))
+
     def test_bash_does_not_replace_user_debug_trap(self) -> None:
         session = self.start("bash", "trap 'printf USER_DEBUG' DEBUG\n")
         session.command("trap -p DEBUG", b"trap -- 'printf USER_DEBUG' DEBUG")
```

---

### Incident Patch 3: `d573672c` (2026-12-14)
**Commit Message**: fix(agents): emit SessionIdentityChanged when clearing exited foreground agents

Previously handle_ai_hook confirmed recovery.target even on AiHookKind::SessionEnd
before calling clear_foreground_agent_state, and clear_foreground_agent_state
never emitted TerminalViewEvent::SessionIdentityChanged. As a result, neither
SessionEnd hooks nor OSC 133;D command completion triggered a session.json
checkpoint to clear the exited agent identity.

Skip recovery.confirm on SessionEnd and emit SessionIdentityChanged whenever
clear_foreground_agent_state changes session_agent().

Refs #434

**File**: `pebrel_app/src/gpui_shell/terminal/view/activity_tests.rs` (modified, +58/-0)
```diff
@@ -48,6 +48,64 @@ fn wsl_claude_session_end_without_shell_markers_clears_the_saved_agent(cx: &mut
     });
 }
 
+#[gpui::test]
+fn exiting_foreground_agent_emits_session_identity_changed_for_checkpoint(cx: &mut TestAppContext) {
+    use std::cell::Cell;
+    use std::rc::Rc;
+
+    let (view, window, _) = open(cx);
+    let identity_events = Rc::new(Cell::new(0usize));
+    let observed = identity_events.clone();
+    let _subscription = view.update(window, |_, cx| {
+        cx.subscribe(&view, move |_, _, event, _| {
+            if matches!(event, TerminalViewEvent::SessionIdentityChanged) {
+                observed.set(observed.get() + 1);
+            }
+        })
+    });
+
+    view.update(window, |view, cx| {
+        view.suggest.suggest_env =
+            crate::display::SuggestEnv::Wsl { distro: "session-end-434".into() };
+        assert!(view.handle_ai_hook(&remote_hook("exited", "SessionStart", "434:2", 1), cx));
+        assert!(view.session_agent().is_some());
+    });
+    cx.run_until_parked();
+    let after_start = identity_events.get();
+    assert!(after_start >= 1, "starting an agent must checkpoint its session identity");
+
+    view.update(window, |view, cx| {
+        assert!(view.handle_ai_hook(&remote_hook("exited", "SessionEnd", "434:2", 2), cx));
+        assert!(view.session_agent().is_none());
+    });
+    cx.run_until_parked();
+    assert!(
+        identity_events.get() > after_start,
+        "SessionEnd must emit SessionIdentityChanged so session.json clears the exited agent"
+    );
+
+    let before_command_done = identity_events.get();
+    view.update(window, |view, cx| {
+        assert!(view.handle_ai_hook(&remote_hook("cmd-done", "SessionStart", "434:3", 1), cx));
+    });
+    cx.run_until_parked();
+    let after_second_start = identity_events.get();
+    assert!(after_second_start > before_command_done);
+
+    view.update(window, |view, cx| {
+        view.process_event(
+            TermEvent::CommandDone { exit_code: Some(0), empty_prompt_zone: false },
+            cx,
+        );
+        assert!(view.session_agent().is_none());
+    });
+    cx.run_until_parked();
+    assert!(
+        identity_events.get() > after_second_start,
+        "CommandDone clearing an agent must emit SessionIdentityChanged"
+    );
+}
+
 #[gpui::test]
 fn runtime_attention_details_track_hook_requests_and_disappear_after_resolution(
     cx: &mut TestAppContext,
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/agent_activity.rs` (modified, +3/-1)
```diff
@@ -119,7 +119,9 @@ impl TerminalView {
                 event.source == "pi" && event.kind != AiHookKind::SessionEnd,
             );
         }
-        if let Some(target) = target {
+        if event.kind != AiHookKind::SessionEnd
+            && let Some(target) = target
+        {
             let previous = self.recovery.target.clone();
             self.recovery.confirm(target);
             if previous != self.recovery.target {
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/runtime.rs` (modified, +4/-0)
```diff
@@ -170,6 +170,7 @@ impl TerminalView {
     /// the primary edge; the cached-prompt path calls the same reset so the two
     /// lifecycle routes cannot drift apart.
     pub(super) fn clear_foreground_agent_state(&mut self, cx: &mut Context<Self>) -> bool {
+        let previous_identity = self.session_agent();
         if let Some(session) = &self.session {
             session.term.lock().set_redraw_anchor_enabled(false);
         }
@@ -208,6 +209,9 @@ impl TerminalView {
         self.suggest.pending_command_prompt = None;
         self.awaiting_input = false;
         self.sync_program_progress(cx);
+        if self.session_agent() != previous_identity {
+            cx.emit(TerminalViewEvent::SessionIdentityChanged);
+        }
         title_changed
     }
 
```

#### Recent Merged Pull Requests:
- **PR #1281** (2026-12-14): Polish close confirmation dialogs and fix backup card corner layering (@Kuddev)
- **PR #1280** (2026-12-14): fix: resolve verified reflow, selection contrast, agent session cleanup, and shell mouse-reset bugs (@Kuddev)
- **PR #1277** (2026-12-14): Record Pebrel 2.6.81 and its verified package checksums (@Kuddev)
- **PR #1276** (2026-12-14): Check the installed macOS app locale independently of login profiles (@Kuddev)
- **PR #1275** (2026-12-14): Fix light settings opacity, macOS tab spacing and stale shell selection (@Kuddev)
- **PR #1274** (2026-12-14): 恢复侧栏选中样式、分组菜单、标签图标和居中标题栏 (@Kuddev)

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

## X. Empirical Invariant Guard in bashrc

**RULE**:
When implementing operations in `pebrel_app/res/shell/bashrc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `663521cf`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `pebrel_app/res/shell/bashrc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    if (( _nebula_last_status > 128 && _nebula_last_status <= 192 )) && [[ -t 1 ]]; then
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    if [[ $_nebula_last_status == 137 && -t 1 ]]; then
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `663521cf` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
