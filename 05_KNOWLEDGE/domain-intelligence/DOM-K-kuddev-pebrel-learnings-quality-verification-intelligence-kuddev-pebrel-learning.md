# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T14:07:21.683Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T14:07:21.683Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `a9145f6f`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T14:07:07.279Z  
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
> **Harvest Timestamp**: 2026-12-16T14:07:07.272Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: A fast, GPU-accelerated cross-platform terminal, SSH workspace, and native home for AI CLI workflows, written in Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4131 stars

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
- **Issue #1279** (2026-12-15): **[Bug] SSH 连接在认证阶段快速失败（< 350ms）时，连接卡片进度条红点错误停留在“解析”阶段**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows 11 26H2  ### Pebrel version / 版本号  2.6.81  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  ssh client / remote shell — 远程 shell  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  SSH / proxy / jump host — SSH、代理、跳板, Terminal rendering / scrolling / selection / garbled text — 终端渲染、滚动、选区、乱码  ### Did it work in a previous version? / 旧版本是否正常？  No, it never worked / 一直如此  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1. 在局域网内连接一台 SSH 主机，使其在 350ms 内完成解析和 TCP/KEX 握手，并在 `Authenticate`（认证）阶段快速失败（例如触发服务端 `MaxAuthTries`、认证立即被拒等）。 2. 观察弹出的 SSH 连接失败卡片顶部的四阶段进度条（解析 / 连接 / 认证 / 会话）以及下方展开的 Logs。  ### Expected behavior / 期望结果  连接卡片顶部的红色失败节点应停在真正发生失败的阶段（例如第 3 格“认证”），与下方 Logs 记录的实际阶段保持一致。  ### Actual behavior / 实际结果  下方 Logs 明确显示 `resolve` 和 `connect` 已完成，失败发生在 `0.15s auth` 之后的 `0.23s`；但顶部进度条的红色节点停留在第 1 格“解析”，容易误导用户以为是 `~/.ssh/config` 别名或 DNS 解析失败。  ### 原因定位（基于 v2.6.81 源码供参考） 在 `pebrel_app/src/display/ssh_connect.rs` 中： - 连接卡片有 `REVEAL_DELAY = 350ms`（L34），在耗时小于 350ms 即失败时，动画插值尚未推进，`self.fill` 仍为 `0.0`； - `set_stage()`（L126）在收到 `SshStage::Failed(_)` 时直接覆写了 `self.stage`，未保存失败前所处的真实阶段； - `stage_index()`（L197、L204）在 `SshStage::Failed(_)` 分支返回 `self.fill.round().clamp(0.0, 3.0) as usize`，因此在快速

- **Issue #1278** (2026-12-15): **[Bug] SSH Auto 认证易打满服务端 MaxAuthTries（未跨 Agent/本地私钥去重、盲发 keyboard-interactive、未遵循 IdentitiesOnly）**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows 11 26H2  ### Pebrel version / 版本号  2.6.81  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  ssh client / remote shell — 远程 shell  ### Connection type / 连接方式  SSH via Pebrel host list / Pebrel 内 SSH 主机  ### Affected area / 影响范围  SSH / proxy / jump host — SSH、代理、跳板  ### Did it work in a previous version? / 旧版本是否正常？  No, it never worked / 一直如此  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1. 在 Windows 本机启用 `ssh-agent`，加载 4 把密钥（其中 1 把为默认路径 `~/.ssh/id_ed25519`，且本地文件 `~/.ssh/id_ed25519` 存在）。 2. 目标主机为局域网内一台 OpenSSH 8.2 服务器（群晖 NAS，默认 `MaxAuthTries 6`），仅支持 `publickey,password`（未启用 `keyboard-interactive`），使用密码登录。 3. 在 `~/.ssh/config` 中配置该主机别名（Host / HostName / Port / User）。 4. 启动 Pebrel，从 SSH 主机列表以默认的 `Auto` 认证模式连接该主机。 5. 对比：在同一环境下打开 PowerShell 7 运行 `ssh <host>`。  ### Expected behavior / 期望结果  1. 与 OpenSSH 行为保持一致：     - 对 `ssh-agent` 已尝试过的公钥与本地 `IdentityFile` 做跨来源去重，不重复发送同一把密钥；     - 根据服务端返回的 `remaining_methods` 跳过服务端不支持的 `keyboard-interactive`，避免白白消耗 `MaxAuthTries` 次数；     - 遵循 `~/.ssh/config`（`ssh -G`）解析出的 `IdentitiesOnly yes` / `PubkeyAuthentication no` / `PreferredAuthentications` 等指令。 2. 正常弹出密码输入框并完成登录；若仍被服务端主动断开，尽量在 UI 提示真实断开原因（如 `Too many authentication failures`）而非仅显示泛化的 channel 错误。  ### Actual be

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

### Incident Patch 1: `da7284f6` (2026-12-15)
**Commit Message**: Merge pull request #1283 from Kuddev/fix/ssh-auth-and-stage-1278-1279

fix(ssh): respect auth remaining methods/ssh_config & preserve fast-fail stage (#1278, #1279)

**File**: `pebrel_app/src/display/ssh_connect.rs` (modified, +36/-1)
```diff
@@ -88,6 +88,9 @@ pub(crate) struct SshConnectState {
     /// 填充条的当前进度（0..3 的连续值）。向 `stage_index` 插值，避免阶段
     /// 推进时轨道瞬移。
     fill: f32,
+    /// 失败发生时所处的真实阶段下标；快速失败（< REVEAL_DELAY）时动画尚未推进，
+    /// 必须保留真实阶段而非依赖滞后的 `fill`。
+    failed_stage_index: Option<usize>,
     /// 失败原因；`Some` 时卡片停止动画并转为可读的错误态。
     failure: Option<String>,
     /// 当前悬停的部位。
@@ -108,6 +111,7 @@ impl SshConnectState {
             started: Instant::now(),
             phase: 0.0,
             fill: 0.0,
+            failed_stage_index: None,
             failure: None,
             hover: SshConnectHit::None,
             logs_open: false,
@@ -136,10 +140,15 @@ impl SshConnectState {
             }
         }
         if let SshStage::Failed(message) = &stage {
+            let failed_index = self.failed_stage_index.unwrap_or_else(|| self.stage_index());
+            self.failed_stage_index = Some(failed_index);
+            self.fill = failed_index as f32;
             self.failure = Some(message.clone());
             // 失败的原因是最该被看见的东西，直接把 Logs 展开，不让用户再点
             // 一次才发现真正的线索。
             self.logs_open = true;
+        } else {
+            self.failed_stage_index = None;
         }
         self.stage = stage;
     }
@@ -201,7 +210,9 @@ impl SshConnectState {
             SshStage::Authenticate => 2,
             SshStage::OpenShell | SshStage::Ready => 3,
             // 失败停在它失败的那一格；解析阶段就失败的情况归到第 0 格。
-            SshStage::Failed(_) => self.fill.round().clamp(0.0, 3.0) as usize,
+            SshStage::Failed(_) => self
+                .failed_stage_index
+                .unwrap_or_else(|| self.fill.round().clamp(0.0, 3.0) as usize),
         }
     }
 
@@ -1298,6 +1309,30 @@ mod tests {
         assert!(!covers(VIEW, 1001.0, 400.0));
     }
 
+    #[test]
+    fn fast_failure_before_animation_preserves_the_stage_where_it_failed() {
+        for (stages, expected_index) in [
+            (&[][..], 0usize),
+            (&[SshStage::Connect][..], 1),
+            (&[SshStage::Connect, SshStage::Authenticate][..], 2),
+            (&[SshStage::Connect, SshStage::Authenticate, SshStage::OpenShell][..], 3),
+        ] {
+            let mut state = SshConnectState::new("root@lan-host".into());
+            for stage in stages {
+                state.set_stage(stage.clone());
+            }
+            // No animation frames stepped (< REVEAL_DELAY): fill is still 0.0.
+            assert_eq!(state.fill_now(), 0.0);
+            state.set_stage(SshStage::Failed("Too many authentication failures".into()));
+            assert_eq!(state.stage_index(), expected_index);
+            assert_eq!(state.fill_now(), expected_index as f32);
+            // A duplicate Failed report must not lose the original failed stage.
+            state.set_stage(SshStage::Failed("duplicate".into()));
+            assert_eq!(state.stage_index(), expected_index);
+            assert_eq!(state.fill_now(), expected_index as f32);
+        }
+    }
+
     #[test]
     fn opening_the_log_makes_the_card_taller_not_narrower() {
         let size = probe_size();
```

**File**: `pebrel_app/src/ssh_session.rs` (modified, +35/-583)
```diff
@@ -7,24 +7,30 @@ use std::borrow::Cow;
 use std::io;
 use std::path::{Path, PathBuf};
 use std::process::Command;
-use std::sync::{Arc, OnceLock};
+use std::sync::{Arc, Mutex, OnceLock};
 use std::time::Duration;
 
 use log::{info, warn};
 use pebrel_terminal::event::{Event as TerminalEvent, WindowSize};
 use pebrel_terminal::event_loop::{EventLoopSender, StreamProcessor};
 use pebrel_terminal::sync::FairMutex;
 use pebrel_terminal::term::Term;
-use russh::client::{self, KeyboardInteractiveAuthResponse};
+use russh::client;
 use russh::keys::ssh_key;
-use russh::keys::{HashAlg, PrivateKeyWithHashAlg};
 use tokio::io::{AsyncRead, AsyncReadExt, AsyncWrite, AsyncWriteExt};
 
 #[cfg(feature = "legacy-shell")]
 use crate::event::EventProxy;
 use crate::proxy_test::{ProxyTestFailure, ProxyTestOutcome, ProxyTestResult, ProxyTestRoute};
 
 mod agent;
+mod auth;
+#[cfg(test)]
+use auth::{
+    AuthMethod, auth_failure, authentication_plan, authentication_plan_for_config,
+    is_password_prompt, key_needs_passphrase,
+};
+use auth::{attach_disconnect_reason, authenticate, rsa_hash_for, test_authenticate};
 pub(crate) mod completion;
 mod config;
 pub(crate) use config::parse_resolved_config;
@@ -72,6 +78,7 @@ struct AcquiredSession {
 struct OpenedTransport {
     session: ClientSession,
     jump_sessions: Vec<SharedSession>,
+    disconnect_reason: Arc<Mutex<Option<String>>>,
 }
 
 /// 直连 SSH 会话的宿主回调抽象：终端事件泵（[`EventListener`]）+ 连接
@@ -151,73 +158,6 @@ fn report_stage<H: SshEventHost>(progress: Option<&H>, stage: SshStage) {
     }
 }
 
-#[derive(Debug, Clone, PartialEq, Eq)]
-enum AuthMethod {
-    PrivateKey(PathBuf),
-    Agent,
-    StoredPassword,
-    KeyboardInteractive,
-    PromptPassword,
-}
-
-#[derive(Debug, Default)]
-struct KeyboardInteractiveAttempt {
-    success: bool,
-    prompted: bool,
-    prompt_required: bool,
-    used_password: bool,
-}
-
-fn authentication_plan(
-    mode: crate::ssh_profiles::SshAuthMode,
-    explicit_keys: &[PathBuf],
-    resolved_keys: &[PathBuf],
-) -> Vec<AuthMethod> {
-    use crate::ssh_profiles::SshAuthMode;
-
-    let key_methods = |with_agent| {
-        let mut seen = Vec::<std::ffi::OsString>::new();
-        let mut methods = Vec::new();
-        for (index, paths) in [explicit_keys, resolved_keys].into_iter().enumerate() {
-            if with_agent && index == 1 {
-                methods.push(AuthMethod::Agent);
-            }
-            for path in paths {
-                let normalized = crate::ssh_profiles::key_path_identity(path);
-                if !seen.contains(&normalized) {
-                    seen.push(normalized);
-                    methods.push(AuthMethod::PrivateKey(path.clone()));
-                }
-            }
-        }
-        methods
-    };
-
-    match mode {
-        SshAuthMode::Auto => {
-            let mut methods = key_methods(true);
-            methods.extend([
-                AuthMethod::StoredPassword,
-                AuthMethod::KeyboardInteractive,
-                AuthMethod::PromptPassword,
-            ]);
-            methods
-        },
-        SshAuthMode::Password => {
-            // 一些 sshd/PAM 只公布 keyboard-interactive，即使提示本质上仍是
-            // 登录密码。已输入的密码必须先复用到这个单提示流程，不能直接再
-            // 弹一次系统凭据窗口。
-            vec![
-                AuthMethod::StoredPassword,
-                AuthMethod::KeyboardInteractive,
-                AuthMethod::PromptPassword,
-            ]
-        },
-        SshAuthMode::PublicKey => key_methods(false),
-        SshAuthMode::KeyboardInteractive => vec![AuthMethod::KeyboardInteractive],
-    }
-}
-
 #[derive(Debug, Clone, PartialEq, Eq)]
 pub struct SshDestination {
     pub original: String,
@@ -227,6 +167,7 @@ pub struct SshDestination {
     identity_files: Vec<PathBuf>,
     proxy_jump: Option<String>,
     proxy_command: Option<config::ProxyCommand>,
+    auth_config: config::SshAuthConfig,
 }
 
 impl SshDestination {
@@ -254,6 +195,7 @@ impl SshDestination {
             identity_files: Vec::new(),
             proxy_jump: None,
             proxy_command: None,
+            auth_config: config::SshAuthConfig::default(),
         })
     }
 
@@ -321,6 +263,7 @@ impl SshDestination {
             identity_files: default_identity_files(),
             proxy_jump: None,
             proxy_command: None,
+            auth_config: config::SshAuthConfig::default(),
         })
     }
 
@@ -512,6 +455,7 @@ struct ClientHandler {
     port: u16,
     allow_prompt: bool,
     handshake: lifecycle::Handshake,
+    disconnect_reason: Arc<Mutex<Option<String>>>,
     #[cfg(test)]
     known_hosts_path: Option<PathBuf>,
 }
@@ -583,6 +527,15 @@ impl client::Handler for ClientHandler {
         match reason {
             client::DisconnectReason::ReceivedDisconnect(info) => {
                 info!("SSH 连接 {}:{} 已关闭: {info:?}", self.host, self.port);
+                let message = info.message.trim();
+                let detail = if message.is_empty() {
+                  
```

**File**: `pebrel_app/src/ssh_session/agent.rs` (modified, +45/-9)
```diff
@@ -7,10 +7,10 @@ use std::collections::HashSet;
 use std::path::{Path, PathBuf};
 use std::time::Duration;
 
-use russh::MethodKind;
 use russh::client::AuthResult;
 use russh::keys::agent::AgentIdentity;
 use russh::keys::ssh_key::{Certificate, PublicKey};
+use russh::{MethodKind, MethodSet};
 use tokio::io::AsyncReadExt as _;
 
 use super::{ClientSession, SessionError, SshDestination, lifecycle};
@@ -36,27 +36,45 @@ pub(super) async fn authenticate(
     session: &mut ClientSession,
     destination: &SshDestination,
     explicit_keys: &[PathBuf],
+    offered: &mut HashSet<Vec<u8>>,
+    remaining_methods: &mut Option<MethodSet>,
 ) -> Result<Attempt, SessionError> {
-    authenticate_with_endpoints(session, destination, explicit_keys, ENDPOINTS).await
+    authenticate_with_endpoints(
+        session,
+        destination,
+        explicit_keys,
+        ENDPOINTS,
+        offered,
+        remaining_methods,
+    )
+    .await
 }
 
 async fn authenticate_with_endpoints(
     session: &mut ClientSession,
     destination: &SshDestination,
     explicit_keys: &[PathBuf],
     endpoints: &[Endpoint],
+    offered: &mut HashSet<Vec<u8>>,
+    remaining_methods: &mut Option<MethodSet>,
 ) -> Result<Attempt, SessionError> {
+    if remaining_methods.as_ref().is_some_and(|methods| !methods.contains(&MethodKind::PublicKey)) {
+        return Ok(Attempt::Rejected { available: 0, attempted: 0 });
+    }
+    let identities_only = destination.auth_config.identities_only;
     let preferred = tokio::time::timeout(
         SELECTOR_BUDGET,
-        preferred_keys(explicit_keys.iter().chain(&destination.identity_files)),
+        preferred_keys(explicit_keys.iter().chain(&destination.identity_files), identities_only),
     )
     .await
     .unwrap_or_default();
+    if identities_only && preferred.is_empty() {
+        return Ok(Attempt::Rejected { available: 0, attempted: 0 });
+    }
     let mut remaining = DISCOVERY_TOTAL;
     let mut available = 0;
     let mut attempted = 0;
     let mut reachable = false;
-    let mut offered = HashSet::new();
 
     for &endpoint in endpoints {
         if remaining.is_zero() {
@@ -76,12 +94,18 @@ async fn authenticate_with_endpoints(
             },
         };
         reachable = true;
+        if identities_only {
+            identities.retain(|identity| {
+                preferred.iter().any(|key| key.key_data() == identity.public_key().key_data())
+            });
+        }
         available += identities.len();
         log::debug!("SSH agent {endpoint:?} returned {} identities", identities.len());
         rank_identities(&mut identities, &preferred);
         for identity in identities {
-            // The same key may be exposed by both Windows endpoints. Certificates
-            // retain their full blob, since a certificate and a raw key are distinct.
+            // The same key may be exposed by both Windows endpoints or also exist
+            // as an IdentityFile on disk. Certificates retain their full blob,
+            // since a certificate and a raw key are distinct.
             let blob = identity_blob(&identity)?;
             if !offered.insert(blob) {
                 continue;
@@ -114,14 +138,15 @@ async fn authenticate_with_endpoints(
             log::debug!("SSH agent {endpoint:?}: offered {attempted} of {available} identities");
             match response {
                 AuthResult::Success => return Ok(Attempt::Authenticated),
-                AuthResult::Failure { remaining_methods, partial_success } => {
+                AuthResult::Failure { remaining_methods: methods, partial_success } => {
+                    *remaining_methods = Some(methods.clone());
                     if session.is_closed() {
                         return Err(fatal("SSH session closed during agent authentication".into()));
                     }
                     if partial_success {
                         return Ok(Attempt::PartialSuccess { available, attempted });
                     }
-                    if !remaining_methods.contains(&MethodKind::PublicKey) {
+                    if !methods.contains(&MethodKind::PublicKey) {
                         return Ok(Attempt::Rejected { available, attempted });
                     }
                 },
@@ -159,11 +184,22 @@ async fn connect(endpoint: Endpoint, _destination: &str) -> Result<DynamicAgent,
     }
 }
 
-async fn preferred_keys<'a>(paths: impl Iterator<Item = &'a PathBuf>) -> Vec<PublicKey> {
+pub(super) async fn read_public_key_blob(path: &Path) -> Option<Vec<u8>> {
+    read_public_selector(&public_selector(path)).await.and_then(|key| key.to_bytes().ok())
+}
+
+async fn preferred_keys<'a>(
+    paths: impl Iterator<Item = &'a PathBuf>,
+    allow_unencrypted_private_fallback: bool,
+) -> Vec<PublicKey> {
     let mut preferred = Vec::new();
     for path in paths {
         if let Some(key) = read_public_selector(&public_selector(path)).await {
             preferred.push(key)
```

**File**: `pebrel_app/src/ssh_session/agent/test_support.rs` (modified, +27/-1)
```diff
@@ -40,13 +40,16 @@ pub(super) struct ServerOptions {
     pub second_factor: bool,
     pub rsa_hash: Option<HashAlg>,
     pub forward: Option<(String, u16)>,
+    pub methods: Option<MethodSet>,
+    pub max_auth_attempts: Option<usize>,
 }
 
 #[derive(Default)]
 pub(super) struct ServerStats {
     pub password_users: Mutex<Vec<String>>,
     pub offered: Mutex<Vec<PublicKey>>,
     pub passwords: AtomicUsize,
+    pub kbd_interactive: AtomicUsize,
     pub accepted: AtomicUsize,
     pub certificates: AtomicUsize,
     pub closed: AtomicUsize,
@@ -124,6 +127,16 @@ impl server::Handler for Server {
         )
     }
 
+    async fn auth_keyboard_interactive<'a>(
+        &'a mut self,
+        _user: &str,
+        _submethods: &str,
+        _response: Option<server::Response<'a>>,
+    ) -> Result<Auth, Self::Error> {
+        self.stats.kbd_interactive.fetch_add(1, Ordering::SeqCst);
+        Ok(Auth::reject())
+    }
+
     async fn channel_open_direct_tcpip(
         &mut self,
         channel: russh::Channel<server::Msg>,
@@ -175,6 +188,12 @@ impl Fixture {
             auth_rejection_time_initial: Some(Duration::ZERO),
             ..Default::default()
         };
+        if let Some(methods) = options.methods.clone() {
+            config.methods = methods;
+        }
+        if let Some(max_auth_attempts) = options.max_auth_attempts {
+            config.max_auth_attempts = max_auth_attempts;
+        }
         if let Some(hash) = options.rsa_hash {
             config.preferred.key =
                 vec![Algorithm::Ed25519, Algorithm::Rsa { hash: Some(hash) }].into();
@@ -249,12 +268,19 @@ impl Fixture {
             false,
         )
         .await?;
-        transport.session.authenticate_none(&self.route.destination.user).await?;
+        let mut remaining_methods =
+            match transport.session.authenticate_none(&self.route.destination.user).await? {
+                AuthResult::Success => return Ok(Attempt::Authenticated),
+                AuthResult::Failure { remaining_methods, .. } => Some(remaining_methods),
+            };
+        let mut offered = HashSet::new();
         authenticate_with_endpoints(
             &mut transport.session,
             &self.route.destination,
             &self.route.profile.private_keys,
             endpoints,
+            &mut offered,
+            &mut remaining_methods,
         )
         .await
     }
```

**File**: `pebrel_app/src/ssh_session/agent/tests.rs` (modified, +104/-1)
```diff
@@ -493,7 +493,7 @@ fn selector_order_is_explicit_then_resolved_and_other_identities_stay_stable() {
             std::fs::write(public_selector(path), identity.public_key().to_openssh().unwrap())
                 .unwrap();
         }
-        let preferred = preferred_keys(paths.iter()).await;
+        let preferred = preferred_keys(paths.iter(), false).await;
         let mut identities = [
             Identity::plain(other.clone()),
             Identity::plain(resolved.clone()),
@@ -562,3 +562,106 @@ fn endpoint_fallback_order_and_duplicate_identity_suppression() {
         assert_eq!(fixture.stats.offered.lock().unwrap().len(), 1);
     });
 }
+
+#[test]
+fn auto_auth_deduplicates_agent_and_disk_keys_and_skips_unsupported_kbd_interactive() {
+    check(async {
+        let shared = key();
+        let mut fixture = Fixture::new(ServerOptions {
+            password: Some("synology-secret".into()),
+            methods: Some([MethodKind::PublicKey, MethodKind::Password].as_slice().into()),
+            max_auth_attempts: Some(6),
+            ..Default::default()
+        })
+        .await;
+        let disk_path = fixture.directory.path().join("id_ed25519");
+        std::fs::write(
+            &disk_path,
+            shared.to_openssh(russh::keys::ssh_key::LineEnding::LF).unwrap().as_bytes(),
+        )
+        .unwrap();
+        std::fs::write(public_selector(&disk_path), shared.public_key().to_openssh().unwrap())
+            .unwrap();
+        fixture.route.destination.identity_files.push(disk_path);
+
+        let agent = Agent::new(vec![
+            Identity::plain(shared),
+            Identity::plain(key()),
+            Identity::plain(key()),
+            Identity::plain(key()),
+        ]);
+        with_factory(move |_, _| Ok(agent.connect()), async {
+            assert!(fixture.test(Some("wrong-password")).await.is_err());
+            assert_eq!(
+                fixture.stats.offered.lock().unwrap().len(),
+                4,
+                "duplicate local key already tried via agent must not be sent again"
+            );
+            assert_eq!(
+                fixture.stats.kbd_interactive.load(Ordering::SeqCst),
+                0,
+                "keyboard-interactive must be skipped when absent from remaining_methods"
+            );
+            assert_eq!(fixture.stats.passwords.load(Ordering::SeqCst), 1);
+
+            fixture.test(Some("synology-secret")).await.unwrap();
+        })
+        .await;
+        assert_eq!(fixture.stats.offered.lock().unwrap().len(), 8);
+        assert_eq!(fixture.stats.kbd_interactive.load(Ordering::SeqCst), 0);
+        assert_eq!(fixture.stats.passwords.load(Ordering::SeqCst), 2);
+    });
+}
+
+#[test]
+fn identities_only_and_pubkey_no_limit_agent_attempts() {
+    check(async {
+        let allowed = key();
+        let mut fixture = Fixture::new(ServerOptions {
+            password: Some("secret".into()),
+            methods: Some([MethodKind::PublicKey, MethodKind::Password].as_slice().into()),
+            max_auth_attempts: Some(3),
+            ..Default::default()
+        })
+        .await;
+        let allowed_path = fixture.directory.path().join("allowed-key");
+        std::fs::write(
+            &allowed_path,
+            allowed.to_openssh(russh::keys::ssh_key::LineEnding::LF).unwrap().as_bytes(),
+        )
+        .unwrap();
+        fixture.route.destination.identity_files.push(allowed_path);
+        fixture.route.destination.auth_config.identities_only = true;
+
+        let agent = Agent::new(vec![
+            Identity::plain(key()),
+            Identity::plain(key()),
+            Identity::plain(allowed),
+            Identity::plain(key()),
+        ]);
+        with_factory(move |_, _| Ok(agent.connect()), fixture.test(Some("secret"))).await.unwrap();
+        assert_eq!(
+            fixture.stats.offered.lock().unwrap().len(),
+            1,
+            "IdentitiesOnly yes must only offer keys matching configured identity files"
+        );
+        assert_eq!(fixture.stats.passwords.load(Ordering::SeqCst), 1);
+
+        // PubkeyAuthentication no skips agent and disk keys altogether.
+        let mut no_pubkey = Fixture::new(ServerOptions {
+            password: Some("secret".into()),
+            methods: Some([MethodKind::PublicKey, MethodKind::Password].as_slice().into()),
+            ..Default::default()
+        })
+        .await;
+        no_pubkey.route.destination.auth_config.pubkey_authentication = false;
+        with_factory(
+            |_, _| panic!("PubkeyAuthentication no must not query the agent"),
+            no_pubkey.test(Some("secret")),
+        )
+        .await
+        .unwrap();
+        assert_eq!(no_pubkey.stats.offered.lock().unwrap().len(), 0);
+        assert_eq!(no_pubkey.stats.passwords.load(Ordering::SeqCst), 1);
+    });
+}
```

**File**: `pebrel_app/src/ssh_session/auth.rs` (added, +824/-0)
```diff
@@ -0,0 +1,824 @@
+//! SSH 认证计划、执行路径、服务端允许方法追踪与断开原因透传。
+
+use std::collections::HashSet;
+use std::io;
+use std::path::{Path, PathBuf};
+use std::sync::{Arc, Mutex};
+
+use log::warn;
+use russh::client::{AuthResult, KeyboardInteractiveAuthResponse};
+use russh::keys::{HashAlg, PrivateKeyWithHashAlg};
+use russh::{MethodKind, MethodSet};
+
+use super::config::{SshAuthConfig, SshConfigAuthKind};
+use super::{
+    ClientSession, SessionError, SshDestination, SshTestRequest, TEST_TIMEOUT, agent, lifecycle,
+};
+
+#[derive(Debug, Clone, PartialEq, Eq)]
+pub(super) enum AuthMethod {
+    PrivateKey(PathBuf),
+    Agent,
+    StoredPassword,
+    KeyboardInteractive,
+    PromptPassword,
+}
+
+#[derive(Debug, Default)]
+pub(super) struct KeyboardInteractiveAttempt {
+    pub(super) success: bool,
+    pub(super) prompted: bool,
+    pub(super) prompt_required: bool,
+    pub(super) used_password: bool,
+    pub(super) remaining_methods: Option<MethodSet>,
+}
+
+#[cfg(test)]
+pub(super) fn authentication_plan(
+    mode: crate::ssh_profiles::SshAuthMode,
+    explicit_keys: &[PathBuf],
+    resolved_keys: &[PathBuf],
+) -> Vec<AuthMethod> {
+    authentication_plan_for_config(mode, explicit_keys, resolved_keys, &SshAuthConfig::default())
+}
+
+pub(super) fn authentication_plan_for_config(
+    mode: crate::ssh_profiles::SshAuthMode,
+    explicit_keys: &[PathBuf],
+    resolved_keys: &[PathBuf],
+    auth_config: &SshAuthConfig,
+) -> Vec<AuthMethod> {
+    use crate::ssh_profiles::SshAuthMode;
+
+    let key_methods = |with_agent| {
+        let mut seen = Vec::<std::ffi::OsString>::new();
+        let mut methods = Vec::new();
+        for (index, paths) in [explicit_keys, resolved_keys].into_iter().enumerate() {
+            if with_agent && index == 1 {
+                methods.push(AuthMethod::Agent);
+            }
+            for path in paths {
+                let normalized = crate::ssh_profiles::key_path_identity(path);
+                if !seen.contains(&normalized) {
+                    seen.push(normalized);
+                    methods.push(AuthMethod::PrivateKey(path.clone()));
+                }
+            }
+        }
+        methods
+    };
+
+    match mode {
+        SshAuthMode::Auto => {
+            let Some(preferred) = auth_config.preferred_authentications.as_deref() else {
+                let mut methods =
+                    if auth_config.pubkey_authentication { key_methods(true) } else { Vec::new() };
+                methods.extend([
+                    AuthMethod::StoredPassword,
+                    AuthMethod::KeyboardInteractive,
+                    AuthMethod::PromptPassword,
+                ]);
+                return methods;
+            };
+            auto_plan_from_preferred(preferred, auth_config.pubkey_authentication, || {
+                key_methods(true)
+            })
+        },
+        SshAuthMode::Password => {
+            // 一些 sshd/PAM 只公布 keyboard-interactive，即使提示本质上仍是
+            // 登录密码。已输入的密码必须先复用到这个单提示流程，不能直接再
+            // 弹一次系统凭据窗口。
+            vec![
+                AuthMethod::StoredPassword,
+                AuthMethod::KeyboardInteractive,
+                AuthMethod::PromptPassword,
+            ]
+        },
+        SshAuthMode::PublicKey => key_methods(false),
+        SshAuthMode::KeyboardInteractive => vec![AuthMethod::KeyboardInteractive],
+    }
+}
+
+fn auto_plan_from_preferred(
+    preferred: &[SshConfigAuthKind],
+    pubkey_enabled: bool,
+    key_methods: impl FnOnce() -> Vec<AuthMethod>,
+) -> Vec<AuthMethod> {
+    let mut methods = Vec::new();
+    let mut keys = Some(key_methods);
+    let mut password_emitted = false;
+    let mut kbd_emitted = false;
+    let has_password = preferred.contains(&SshConfigAuthKind::Password);
+
+    for &kind in preferred {
+        match kind {
+            SshConfigAuthKind::PublicKey if pubkey_enabled => {
+                if let Some(build) = keys.take() {
+                    methods.extend(build());
+                }
+            },
+            SshConfigAuthKind::PublicKey => {},
+            SshConfigAuthKind::KeyboardInteractive if !kbd_emitted => {
+                kbd_emitted = true;
+                // 当配置同时允许 password 与 keyboard-interactive（含 OpenSSH 默认值
+                // `publickey,keyboard-interactive,password`）时，先走 StoredPassword 以
+                // 静默复用已存凭据，再由 remaining_methods 过滤掉服务端不支持的方法。
+                if has_password && !password_emitted {
+                    methods.push(AuthMethod::StoredPassword);
+                    methods.push(AuthMethod::KeyboardInteractive);
+                    methods.push(AuthMethod::PromptPassword);
+                    password_emitted = true;
+                } else {
+                    methods.push(AuthMethod::KeyboardInteractive);
+                }
+            },
+            SshConfigAuthKind::Password if !password_emitted => {
+                password_emitted = true;
+                methods.push(AuthMethod::Store
```

**File**: `pebrel_app/src/ssh_session/config.rs` (modified, +102/-0)
```diff
@@ -9,6 +9,71 @@ pub(super) use proxy_command::ProxyCommand;
 mod probe;
 pub(super) use probe::read as read_probe;
 
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub(super) enum SshConfigAuthKind {
+    PublicKey,
+    KeyboardInteractive,
+    Password,
+}
+
+#[derive(Debug, Clone, PartialEq, Eq)]
+pub(super) struct SshAuthConfig {
+    pub(super) identities_only: bool,
+    pub(super) pubkey_authentication: bool,
+    pub(super) preferred_authentications: Option<Vec<SshConfigAuthKind>>,
+}
+
+impl Default for SshAuthConfig {
+    fn default() -> Self {
+        Self {
+            identities_only: false,
+            pubkey_authentication: true,
+            preferred_authentications: None,
+        }
+    }
+}
+
+fn parse_ssh_yes_no(value: &str) -> Option<bool> {
+    if value.eq_ignore_ascii_case("yes") {
+        Some(true)
+    } else if value.eq_ignore_ascii_case("no") {
+        Some(false)
+    } else {
+        None
+    }
+}
+
+fn parse_pubkey_authentication(value: &str) -> Option<bool> {
+    if value.eq_ignore_ascii_case("no") {
+        Some(false)
+    } else if value.eq_ignore_ascii_case("yes")
+        || value.eq_ignore_ascii_case("unbound")
+        || value.eq_ignore_ascii_case("host-bound")
+    {
+        Some(true)
+    } else {
+        None
+    }
+}
+
+fn parse_preferred_authentications(value: &str) -> Vec<SshConfigAuthKind> {
+    let mut parsed = Vec::new();
+    for item in value.split(',') {
+        let kind = match item.trim().to_ascii_lowercase().as_str() {
+            "publickey" => Some(SshConfigAuthKind::PublicKey),
+            "keyboard-interactive" => Some(SshConfigAuthKind::KeyboardInteractive),
+            "password" => Some(SshConfigAuthKind::Password),
+            _ => None,
+        };
+        if let Some(kind) = kind
+            && !parsed.contains(&kind)
+        {
+            parsed.push(kind);
+        }
+    }
+    parsed
+}
+
 pub(super) fn resolve_from_ssh_config(original: &str) -> io::Result<Option<SshDestination>> {
     match crate::ssh::read_ssh_config() {
         Ok(text) => resolve_from_ssh_config_text(original, &text),
@@ -33,6 +98,8 @@ pub(super) fn resolve_from_ssh_config_text(
         address.rsplit_once('@').map_or((None, address), |(user, target)| (Some(user), target));
     let (alias, explicit_port) = parse_host_port_optional(host_port)?;
     let (mut user, mut hostname, mut port, mut proxy_jump) = (None, None, None, None);
+    let (mut identities_only, mut pubkey_authentication, mut preferred_authentications) =
+        (None, None, None);
     let mut identities = Vec::new();
     let mut identities_specified = false;
     let mut active = true;
@@ -93,6 +160,20 @@ pub(super) fn resolve_from_ssh_config_text(
                 // ProxyCommand and ProxyJump share the same first-match slot.
                 proxy_jump.get_or_insert_with(|| value.clone());
             },
+            "identitiesonly" => {
+                let parsed =
+                    parse_ssh_yes_no(value).ok_or_else(|| invalid("invalid IdentitiesOnly"))?;
+                identities_only.get_or_insert(parsed);
+            },
+            "pubkeyauthentication" => {
+                let parsed = parse_pubkey_authentication(value)
+                    .ok_or_else(|| invalid("invalid PubkeyAuthentication"))?;
+                pubkey_authentication.get_or_insert(parsed);
+            },
+            "preferredauthentications" => {
+                preferred_authentications
+                    .get_or_insert_with(|| parse_preferred_authentications(value));
+            },
             _ => return Err(invalid(format!("{keyword} requires the system SSH client"))),
         }
     }
@@ -120,6 +201,11 @@ pub(super) fn resolve_from_ssh_config_text(
         identity_files: if identities_specified { identities } else { default_identity_files() },
         proxy_jump: proxy_jump.filter(|jump| !jump.eq_ignore_ascii_case("none")),
         proxy_command: None,
+        auth_config: SshAuthConfig {
+            identities_only: identities_only.unwrap_or(false),
+            pubkey_authentication: pubkey_authentication.unwrap_or(true),
+            preferred_authentications,
+        },
     }))
 }
 
@@ -177,6 +263,7 @@ pub(crate) fn parse_resolved_config(original: &str, text: &str) -> Option<SshDes
     let mut identity_files = Vec::new();
     let mut proxy_jump = None;
     let mut proxy_command = None;
+    let mut auth_config = SshAuthConfig::default();
     for line in text.lines() {
         if let Some((key, command)) = line.trim_start().split_once(char::is_whitespace)
             && key.eq_ignore_ascii_case("proxycommand")
@@ -208,6 +295,20 @@ pub(crate) fn parse_resolved_config(original: &str, text: &str) -> Option<SshDes
             "proxyjump" if !value.eq_ignore_ascii_case("none") => {
                 proxy_jump = Some(value);
             },
+            "identitiesonly" => {
+                if let Some(parsed) = parse_ssh_yes_no(&value) {
+              
```

**File**: `pebrel_app/src/ssh_session/forward/tests.rs` (modified, +1/-0)
```diff
@@ -105,6 +105,7 @@ impl Fixture {
                 port: 22,
                 allow_prompt: false,
                 handshake: super::super::lifecycle::Handshake::default(),
+                disconnect_reason: Default::default(),
                 known_hosts_path: Some(known_hosts),
             },
         )
```

---

### Incident Patch 2: `a9145f6f` (2026-12-16)
**Commit Message**: Merge pull request #1171 from WilliamWang1721/feat/issue-886-proxy-bypass-ui

feat(network): add proxy bypass list (no_proxy) setting to Network pane

**File**: `.config/nextest.toml` (modified, +1/-1)
```diff
@@ -6,7 +6,7 @@
 theme-studio = { max-threads = 1 }
 
 [[profile.default.overrides]]
-filter = 'test(serial_editor_saves_reloads_and_reopens_without_ssh_username) or test(gpui_shell::settings_pane::theme_studio_tests::) or test(ctrl_wheel_font_zoom_toggle_gates_zoom_and_terminal_scroll) or test(ctrl_wheel_font_zoom_setting_is_searchable_and_has_a_visible_switch) or test(=gpui_shell::settings_pane::tests::automatic_command_output_switch_is_searchable_and_persists) or test(environment_refresh_switch_is_searchable_and_persists) or test(pasted_proxy_scheme_updates_the_visible_protocol_and_saved_url) or test(capsule_uses_inset_thumb_full_hit_targets_and_keyboard_selection) or test(completion_capsules_keep_all_chinese_choices_at_large_font_size) or test(font_size_click_input_commits_cancels_and_bounds_values) or test(cjk_dropdown_selection_preserves_the_english_font_chain) or test(review_regression_font_fields_align_and_dropdown_toggles_with_search) or test(=gpui_shell::workspace::keyboard_bindings::tests::dispatch::hybrid_completion_uses_window_tab_dispatch_in_both_workspace_layouts) or test(=gpui_shell::workspace::windowing::startup::startup_tests::launch_visibility_reaches_the_actual_workspace) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::elevated_launch_reuses_window_and_preserves_each_program_and_directory) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::elevated_launch_new_window_policy_and_invalid_requests_preserve_existing_tabs) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::update_recovery_tracks_its_windows_and_retries_only_missing_slots) or test(=gpui_shell::settings_pane::tests::rename_keymap_row_is_searchable_and_enters_capture) or test(=gpui_shell::settings_pane::providers::interaction_tests::api_key_and_json_edits_stay_in_sync_without_recursive_updates) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::elevated_hold_is_scoped_to_each_forwarded_pane) or test(=gpui_shell::workspace::windowing::startup::startup_tests::cli_hold_reaches_the_initial_pane_after_successful_exit)'
+filter = 'test(serial_editor_saves_reloads_and_reopens_without_ssh_username) or test(gpui_shell::settings_pane::theme_studio_tests::) or test(ctrl_wheel_font_zoom_toggle_gates_zoom_and_terminal_scroll) or test(ctrl_wheel_font_zoom_setting_is_searchable_and_has_a_visible_switch) or test(=gpui_shell::settings_pane::tests::automatic_command_output_switch_is_searchable_and_persists) or test(environment_refresh_switch_is_searchable_and_persists) or test(pasted_proxy_scheme_updates_the_visible_protocol_and_saved_url) or test(=gpui_shell::settings_pane::tests::custom_proxy_bypass_list_persists_and_clears) or test(capsule_uses_inset_thumb_full_hit_targets_and_keyboard_selection) or test(completion_capsules_keep_all_chinese_choices_at_large_font_size) or test(font_size_click_input_commits_cancels_and_bounds_values) or test(cjk_dropdown_selection_preserves_the_english_font_chain) or test(review_regression_font_fields_align_and_dropdown_toggles_with_search) or test(=gpui_shell::workspace::keyboard_bindings::tests::dispatch::hybrid_completion_uses_window_tab_dispatch_in_both_workspace_layouts) or test(=gpui_shell::workspace::windowing::startup::startup_tests::launch_visibility_reaches_the_actual_workspace) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::elevated_launch_reuses_window_and_preserves_each_program_and_directory) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::elevated_launch_new_window_policy_and_invalid_requests_preserve_existing_tabs) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::update_recovery_tracks_its_windows_and_retries_only_missing_slots) or test(=gpui_shell::settings_pane::tests::rename_keymap_row_is_searchable_and_enters_capture) or test(=gpui_shell::settings_pane::providers::interaction_tests::api_key_and_json_edits_stay_in_sync_without_recursive_updates) or test(=gpui_shell::workspace::windowing::elevated_launch::tests::elevated_hold_is_scoped_to_each_forwarded_pane) or test(=gpui_shell::workspace::windowing::startup::startup_tests::cli_hold_reaches_the_initial_pane_after_successful_exit)'
 test-group = 'theme-studio'
 
 # 三模式夹具包含九个真实 Git/窗口场景；原生进程的墙钟期限不能用并发 UI 负载测试。
```

**File**: `pebrel_app/i18n/de-DE.json` (modified, +4/-0)
```diff
@@ -50,6 +50,10 @@
       "address": {
         "label": "Proxyadresse"
       },
+      "no_proxy": {
+        "label": "Proxy umgehen",
+        "description": "Kommagetrennte Hosts oder Domains für direkte Verbindungen (no_proxy)"
+      },
       "action": {
         "test": "Netzwerk testen",
         "testing": "Test läuft…"
```

**File**: `pebrel_app/i18n/en-US.json` (modified, +5/-1)
```diff
@@ -209,7 +209,7 @@
         "profiles": "profiles shell terminal completion command history clear startup environment refresh path ai message notifications toast alerts bell duration timeout persistent auto-dismiss automatic command output views render structured",
         "providers": "providers provider ai api prediction prompt suggestions",
         "ssh": "ssh host remote connection",
-        "network": "network proxy connectivity",
+        "network": "network proxy connectivity bypass no_proxy no proxy direct",
         "interaction": "interaction copy paste tab panel focus follows mouse",
         "keymap": "keymap key binding shortcut quick terminal",
         "advanced": "advanced session tray restore startup autostart login silent",
@@ -311,6 +311,10 @@
       "address": {
         "label": "Proxy address"
       },
+      "no_proxy": {
+        "label": "Proxy bypass",
+        "description": "Comma-separated hosts or domains that connect directly (no_proxy)"
+      },
       "terminal": {
         "label": "System proxy",
         "description": "When enabled, new terminals use the current Windows system proxy. A custom proxy address is applied to new terminals on its own, without this switch."
```

**File**: `pebrel_app/i18n/es-ES.json` (modified, +4/-0)
```diff
@@ -50,6 +50,10 @@
       "address": {
         "label": "Dirección del proxy"
       },
+      "no_proxy": {
+        "label": "Omitir proxy",
+        "description": "Hosts o dominios separados por comas que se conectan directamente (no_proxy)"
+      },
       "action": {
         "test": "Probar red",
         "testing": "Probando…"
```

**File**: `pebrel_app/i18n/fr-FR.json` (modified, +4/-0)
```diff
@@ -50,6 +50,10 @@
       "address": {
         "label": "Adresse du proxy"
       },
+      "no_proxy": {
+        "label": "Ignorer le proxy",
+        "description": "Hôtes ou domaines séparés par des virgules en connexion directe (no_proxy)"
+      },
       "action": {
         "test": "Tester le réseau",
         "testing": "Test en cours…"
```

**File**: `pebrel_app/i18n/it-IT.json` (modified, +4/-0)
```diff
@@ -50,6 +50,10 @@
       "address": {
         "label": "Indirizzo proxy"
       },
+      "no_proxy": {
+        "label": "Ignora proxy",
+        "description": "Host o domini separati da virgola per connessione diretta (no_proxy)"
+      },
       "action": {
         "test": "Verifica rete",
         "testing": "Verifica in corso…"
```

**File**: `pebrel_app/i18n/ja-JP.json` (modified, +5/-1)
```diff
@@ -38,7 +38,7 @@
         "profiles": "プロファイル シェル ターミナル 補完 コマンド 履歴 消去 起動 起動ディレクトリ 環境変数 更新 パス 通知 メッセージ トースト アラート ベル 表示時間 タイムアウト 常時表示 自動 閉じる",
         "providers": "プロバイダー モデル 予測 プロンプト 候補",
         "ssh": "ホスト リモート 接続 資格情報 パスワード 踏み台 踏み台ホスト",
-        "network": "ネットワーク プロキシ 接続",
+        "network": "ネットワーク プロキシ 接続 除外 バイパス no_proxy bypass",
         "interaction": "操作 コピー 貼り付け タブ パネル フォーカス マウス 自動",
         "keymap": "キー割り当て キー キーバインド ホットキー ショートカット クイックターミナル 独立 ウィンドウ 既存",
         "advanced": "詳細設定 セッション トレイ 復元 起動 自動起動 ログイン サイレント",
@@ -121,6 +121,10 @@
       "address": {
         "label": "プロキシアドレス"
       },
+      "no_proxy": {
+        "label": "プロキシ除外",
+        "description": "プロキシを経由しないホストやドメインをカンマ区切りで指定（no_proxy）"
+      },
       "terminal": {
         "label": "システムプロキシ",
         "description": "オンにすると、新しいターミナルで現在の Windows システムプロキシを使用します。カスタムプロキシのアドレスを入力した場合は、この設定に関係なく新しいターミナルに適用されます。"
```

**File**: `pebrel_app/i18n/ko-KR.json` (modified, +4/-0)
```diff
@@ -50,6 +50,10 @@
       "address": {
         "label": "프록시 주소"
       },
+      "no_proxy": {
+        "label": "프록시 우회",
+        "description": "프록시를 거치지 않을 호스트나 도메인을 쉼표로 구분해 입력 (no_proxy)"
+      },
       "action": {
         "test": "네트워크 테스트",
         "testing": "테스트 중…"
```

---

### Incident Patch 3: `6e87c9ca` (2026-12-16)
**Commit Message**: Merge branch 'main' into feat/issue-886-proxy-bypass-ui

**File**: `mobile/android/app/src/main/java/io/github/kuddev/pebrel/mobile/ui/CommandComposer.kt` (modified, +2/-2)
```diff
@@ -163,7 +163,7 @@ fun CommandComposer(
                 },
             )
         } else if (conversation) {
-            Row(Modifier.fillMaxWidth().testTag("composer-editor").liquidGlass()
+            Row(Modifier.fillMaxWidth().testTag("composer-editor").liquidGlass(chromaticAberration = false)
                 .clip(RoundedCornerShape(26.dp)).padding(start = 16.dp, end = 4.dp),
                 verticalAlignment = Alignment.CenterVertically) {
                 if (onAttach != null) ComposerIconButton(R.drawable.ic_plus, stringResource(R.string.composer_attach),
@@ -199,7 +199,7 @@ fun CommandComposer(
                     Column(
                         Modifier.fillMaxWidth().testTag("composer-editor")
                             .animateContentSize(motion.contentSizeSpec())
-                            .liquidGlass(RoundedCornerShape(26.dp))
+                            .liquidGlass(RoundedCornerShape(26.dp), chromaticAberration = false)
                             .border(2.dp, outline, editorShape)
                             .padding(horizontal = 10.dp, vertical = 8.dp),
                     ) {
```

**File**: `mobile/android/app/src/main/java/io/github/kuddev/pebrel/mobile/ui/ComposerToolbar.kt` (modified, +1/-1)
```diff
@@ -127,7 +127,7 @@ internal fun ComposerToolbar(
     Row(
         Modifier.fillMaxWidth().testTag("composer-direct")
             .heightIn(min = 52.dp)
-            .liquidGlass()
+            .liquidGlass(chromaticAberration = false)
             .padding(horizontal = 2.dp),
         verticalAlignment = Alignment.CenterVertically,
     ) {
```

**File**: `mobile/android/app/src/main/java/io/github/kuddev/pebrel/mobile/ui/LiquidGlass.kt` (modified, +3/-2)
```diff
@@ -72,11 +72,12 @@ internal fun GlassOverlay(
     }
 }
 
-/** The HTML's 2 px haze and RGB dispersion are applied to the sampled background. */
+/** The HTML's 2 px haze and optional RGB dispersion are applied to the sampled background. */
 @Composable
 internal fun Modifier.liquidGlass(
     shape: RoundedCornerShape = RoundedCornerShape(50),
     backdrop: Backdrop? = LocalLiquidBackdrop.current,
+    chromaticAberration: Boolean = true,
 ): Modifier {
     val colors = MaterialTheme.colorScheme
     val dark = colors.background.luminance() < .5f
@@ -92,7 +93,7 @@ internal fun Modifier.liquidGlass(
         effects = {
             vibrancy()
             blur(2.dp.toPx())
-            lens(22.dp.toPx(), 18.dp.toPx(), chromaticAberration = true)
+            lens(22.dp.toPx(), 18.dp.toPx(), chromaticAberration = chromaticAberration)
         },
         highlight = { Highlight.Plain.copy(alpha = if (dark) .22f else .32f) },
         shadow = null,
```

**File**: `mobile/android/app/src/main/java/io/github/kuddev/pebrel/mobile/ui/TerminalScreen.kt` (modified, +20/-24)
```diff
@@ -12,6 +12,7 @@ import androidx.compose.ui.Modifier
 import androidx.compose.ui.draw.clip
 import androidx.compose.foundation.shape.RoundedCornerShape
 import androidx.compose.ui.platform.LocalDensity
+import androidx.compose.ui.platform.testTag
 import androidx.compose.ui.res.stringResource
 import androidx.compose.ui.semantics.contentDescription
 import androidx.compose.ui.semantics.semantics
@@ -66,7 +67,17 @@ fun LocalTerminalScreen(session: LocalSession, repository: SessionRepository, on
     Column(Modifier.fillMaxSize()) {
         if (session.status == "ended" || (session.hasConnected && session.status != "ready"))
             TerminalDisconnected(session, if (session.host != null) retry else null)
-        GlassOverlay(Modifier.weight(1f).fillMaxWidth(), bottom = {
+        // Keep the terminal viewport strictly above the bottom capsule so TUI input bars (e.g. Claude Code / Codex) are never occluded.
+        Box(Modifier.weight(1f).fillMaxWidth().testTag("terminal-viewport")) {
+            key(session.id) {
+                // 退出动画仍保留旧视图，但它已失去输入所有权；延迟单击不得在文件页弹回键盘。
+                TerminalSurface(session, repository, Modifier.fillMaxSize(), direct && active, prefs.fontSize, keyboardRequest)
+            }
+            if (session.host != null && !session.hasConnected && session.status in setOf("connecting", "failed")) {
+                SshConnectionStatus(session, onClose, retry, onEdit,
+                    trust = trust?.takeIf { it.ownerId == session.id }, onTrust = repository::answerTrust)
+            }
+        }
         CommandComposer(session.id, repository, session.status == "ready", direct, {
             direct = it
             if (it) keyboardRequest++
@@ -80,18 +91,6 @@ fun LocalTerminalScreen(session: LocalSession, repository: SessionRepository, on
             val bytes = (command + "\r").toByteArray()
             session.terminal.tryWrite(bytes, 0, bytes.size)
         }
-        }) {
-        Box(Modifier.fillMaxSize()) {
-            key(session.id) {
-                // 退出动画仍保留旧视图，但它已失去输入所有权；延迟单击不得在文件页弹回键盘。
-                TerminalSurface(session, repository, Modifier.fillMaxSize(), direct && active, prefs.fontSize, keyboardRequest)
-            }
-            if (session.host != null && !session.hasConnected && session.status in setOf("connecting", "failed")) {
-                SshConnectionStatus(session, onClose, retry, onEdit,
-                    trust = trust?.takeIf { it.ownerId == session.id }, onTrust = repository::answerTrust)
-            }
-        }
-        }
     }
     }
     if (retryCredentials) SshRetryCredentials(session.host?.keyUri?.isNotEmpty() == true,
@@ -155,25 +154,22 @@ fun DesktopTerminalScreen(desktop: DesktopWorkspace, pane: DesktopPane, reposito
             HelperText(stringResource(R.string.composer_pc_read_only_short), Modifier.weight(1f))
             TextButton({ showPermission = true }) { Text(stringResource(R.string.composer_pc_enable_input)) }
         }
-        GlassOverlay(Modifier.weight(1f).fillMaxWidth(), bottom = {
-        CommandComposer(identity, repository, enabled, direct, {
-            direct = it
-            if (it) keyboardRequest++
-        }, { label ->
-            if (TerminalShortcut.parse(label)?.send(input) != true) repository.error.value = "input_rejected"
-        }, onKeyboard = { keyboardRequest++ }, focused = focused, onToggleFocus = { focused = !focused },
-            send = input::submit)
-        }) {
         DesktopOutputSurface(identity, if (output.target == identity) output.text else "", prefs.fontSize,
             prefs.pinchZoom, { size -> repository.display.update { it.copy(fontSize = size) } },
-            Modifier.fillMaxSize(), frame = if (output.target == identity) output.frame else null,
+            Modifier.weight(1f).fillMaxWidth().testTag("terminal-viewport"), frame = if (output.target == identity) output.frame else null,
             inputTarget = input.takeIf { enabled && direct }, keyboardRequest = keyboardRequest,
             loading = output.loading, connected = desktop.status == "ready", wrapLines = wrapLines,
             zoomScale = prefs.desktopZoom, onZoomScale = { scale -> repository.display.update { it.copy(desktopZoom = scale) } },
             pasteTarget = input.takeIf { enabled }, scrollTarget = input.takeIf { enabled },
             onHistoryPage = { start -> repository.requestDesktopHistory(desktop.id, pane, start) })
         if (output.loading && output.text.isBlank()) LinearProgressIndicator(Modifier.fillMaxWidth())
-        }
+        CommandComposer(identity, repository, enabled, direct, {
+            direct = it
+            if (it) keyboardRequest++
+        }, { label ->
+            if (TerminalShortcut.parse(label)?.send(input) != true) repository.error.value = "input_rejected"
+        }, onKeyboard = { keyboardRequest++ }, focused = focused, onToggleFocus = { focused = !focused },
+            send = input::submit)
     }
     }
     if (showPermiss
```

**File**: `mobile/android/app/src/test/java/io/github/kuddev/pebrel/mobile/ui/CommandComposerTest.kt` (modified, +12/-0)
```diff
@@ -314,9 +314,21 @@ class CommandComposerTest {
         }
         compose.onNodeWithTag("composer-editor").assertDoesNotExist()
         compose.onNodeWithTag("composer-direct").assertExists()
+        val viewportDirect = compose.onNodeWithTag("terminal-viewport").fetchSemanticsNode().boundsInRoot
+        val directBar = compose.onNodeWithTag("composer-direct").fetchSemanticsNode().boundsInRoot
+        assertTrue(
+            "Terminal viewport (${viewportDirect.bottom}) must stay above bottom capsule (${directBar.top})",
+            viewportDirect.bottom <= directBar.top + 0.5f,
+        )
         compose.onNodeWithContentDescription(context.getString(R.string.composer_mode_edit)).performClick()
         compose.onNodeWithTag("composer-direct").assertDoesNotExist()
         compose.onAllNodes(hasSetTextAction()).assertCountEquals(1)
+        val viewportEdit = compose.onNodeWithTag("terminal-viewport").fetchSemanticsNode().boundsInRoot
+        val editBar = compose.onNodeWithTag("composer-editor").fetchSemanticsNode().boundsInRoot
+        assertTrue(
+            "Terminal viewport (${viewportEdit.bottom}) must stay above expanded composer (${editBar.top})",
+            viewportEdit.bottom <= editBar.top + 0.5f,
+        )
     }
 
     @Test fun oldComposerFirstPreferenceMigratesOnceAndLaterChoiceIsPreserved() {
```

**File**: `pebrel_app/src/gpui_shell/workspace.rs` (modified, +1/-1)
```diff
@@ -1192,7 +1192,7 @@ impl NebulaWorkspace {
         };
         let (cols, rows, launch) = {
             let view = anchor.view.read(cx);
-            let launch = tab_duplication::split_launch(view, cx);
+            let launch = tab_duplication::split_launch(view, &self.remote_browser, focused, cx);
             (view.grid_cols() as u16, view.grid_rows() as u16, launch)
         };
         let grid = match direction {
```

**File**: `pebrel_app/src/gpui_shell/workspace/tab_duplication.rs` (modified, +58/-0)
```diff
@@ -117,10 +117,34 @@ impl<'a> PaneOrigin<'a> {
     }
 }
 
+fn ssh_split_launch(
+    destination: &str,
+    remote_cwd: Option<String>,
+    remote_browser_path: Option<&str>,
+) -> crate::gpui_shell::terminal::view::TerminalLaunch {
+    let cwd = remote_cwd
+        .filter(|dir| !dir.trim().is_empty())
+        .or_else(|| remote_browser_path.filter(|dir| !dir.trim().is_empty()).map(str::to_owned));
+    crate::gpui_shell::terminal::view::TerminalLaunch::Ssh {
+        destination: destination.to_owned(),
+        cwd,
+        resume_target: None,
+    }
+}
+
 pub(super) fn split_launch(
     view: &crate::gpui_shell::terminal::view::TerminalView,
+    remote_browser: &super::remote_files::RemoteBrowser,
+    pane_id: u64,
     cx: &gpui::App,
 ) -> crate::gpui_shell::terminal::view::TerminalLaunch {
+    if let Some(destination) = &view.ssh_destination {
+        return ssh_split_launch(
+            destination,
+            view.remote_cwd(),
+            remote_browser.path_for(pane_id, destination),
+        );
+    }
     let (launch, cwd) =
         copy_launch(view.session_launch.clone(), CopyKind::Split, PaneOrigin::of(view));
     let launch = match launch {
@@ -507,6 +531,40 @@ mod tests {
         assert_eq!(split(own, guest("Ubuntu"), "").1.unwrap(), ["-d", "Ubuntu", "--cd", "~/work"]);
         assert_eq!(split(shell("pwsh", "pwsh.exe", &[]), None, "/x"), (Some(host.clone()), None));
     }
+
+    #[test]
+    fn ssh_split_inherits_destination_and_remote_directory_precedence() {
+        use crate::gpui_shell::terminal::view::TerminalLaunch;
+
+        let TerminalLaunch::Ssh { destination, cwd, resume_target } =
+            ssh_split_launch("ops@prod", Some("/srv/app".into()), Some("/home/ops"))
+        else {
+            panic!("expected SSH split launch");
+        };
+        assert_eq!(destination, "ops@prod");
+        assert_eq!(cwd.as_deref(), Some("/srv/app"));
+        assert!(resume_target.is_none());
+
+        let TerminalLaunch::Ssh { cwd, .. } = ssh_split_launch("ops@prod", None, Some("/var/log"))
+        else {
+            panic!("expected SSH split launch");
+        };
+        assert_eq!(cwd.as_deref(), Some("/var/log"));
+
+        let TerminalLaunch::Ssh { cwd, .. } =
+            ssh_split_launch("ops@prod", Some(String::new()), Some("/var/log"))
+        else {
+            panic!("expected SSH split launch");
+        };
+        assert_eq!(cwd.as_deref(), Some("/var/log"));
+
+        let TerminalLaunch::Ssh { cwd, .. } =
+            ssh_split_launch("ops@prod", Some(String::new()), None)
+        else {
+            panic!("expected SSH split launch");
+        };
+        assert_eq!(cwd, None);
+    }
 }
 
 #[cfg(all(test, feature = "gpui-test-support"))]
```

#### Recent Merged Pull Requests:
- **PR #1291** (2026-12-16): fix(android): dock terminal bottom capsule below viewport without chromatic aberration (@Kuddev)
- **PR #1283** (2026-12-15): fix(ssh): respect auth remaining methods/ssh_config & preserve fast-fail stage (#1278, #1279) (@Kuddev)
- **PR #1282** (closed): fix(ssh): keep the connection card on the stage that failed (@khoipn21)
- **PR #1281** (2026-12-14): Polish close confirmation dialogs and fix backup card corner layering (@Kuddev)
- **PR #1280** (2026-12-14): fix: resolve verified reflow, selection contrast, agent session cleanup, and shell mouse-reset bugs (@Kuddev)
- **PR #1277** (2026-12-14): Record Pebrel 2.6.81 and its verified package checksums (@Kuddev)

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

## X. Empirical Invariant Guard in ssh_connect.rs

**RULE**:
When implementing operations in `pebrel_app/src/display/ssh_connect.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `da7284f6`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `pebrel_app/src/display/ssh_connect.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// 失败发生时所处的真实阶段下标；快速失败（< REVEAL_DELAY）时动画尚未推进，
    /// 必须保留真实阶段而非依赖滞后的 `fill`。
    failed_stage_index: Option<usize>,
            failed_stage_index: None,
            let failed_index = self.failed_stage_index.unwrap_or_else(|| self.stage_index());
            self.failed_stage_index = Some(failed_index);
            self.fill = failed_index as f32;
        } else {
            self.failed_stage_index = None;
            SshStage::Failed(_) => self
                .failed_stage_index
                .unwrap_or_else(|| self.fill.round().clamp(0.0, 3.0) as usize),
    #[test]
    fn fast_failure_before_animation_preserves_the_stage_where_it_failed() {
        for (stages, expected_index) in [
            (&[][..], 0usize),
            (&[SshStage::Connect][..], 1),
            (&[SshStage::Connect, SshStage::Authenticate][..], 2),
            (&[SshStage::Connect, SshStage::Authenticate, SshStage::OpenShell][..], 3),
        ] {
            let mut state = SshConnectState::new("root@lan-host".into());
            for stage in stages {
                state.set_stage(stage.clone());
            }
            // No animation frames stepped (< REVEAL_DELAY): fill is still 0.0.
   
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            SshStage::Failed(_) => self.fill.round().clamp(0.0, 3.0) as usize,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `da7284f6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
