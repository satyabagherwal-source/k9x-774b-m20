# Domain G — Architecture Intelligence: Architecture Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T21:01:22.709Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T21:01:22.709Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `29104fd8`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T21:00:59.340Z  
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
> **Harvest Timestamp**: 2026-12-28T21:00:59.178Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: A fast, GPU-accelerated cross-platform terminal, SSH workspace, and native home for AI CLI workflows, written in Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4178 stars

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

### Core Architecture Module: `mobile/ios/PebrelCore/Package.swift`
```
// swift-tools-version: 5.9
import PackageDescription

let package = Package(
    name: "PebrelCore",
    platforms: [.iOS(.v17), .macOS(.v13)],
    products: [.library(name: "PebrelCore", targets: ["PebrelCore"])],
    targets: [.target(name: "PebrelCore"), .testTarget(name: "PebrelCoreTests", dependencies: ["PebrelCore"])]
)

```

### Core Architecture Module: `mobile/ios/PebrelCore/Sources/PebrelCore/DemoWorkspace.swift`
```
import Foundation

public struct DemoSessionFixture: Identifiable, Equatable, Sendable {
    public let id: String
    public let title: String
    public let subtitle: String
    public let cwd: String
    public let state: SessionConnectionState
    public let previewLines: [String]
    public let transcript: [String]

    public init(
        id: String,
        title: String,
        subtitle: String,
        cwd: String,
        state: SessionConnectionState,
        previewLines: [String],
        transcript: [String]
    ) {
        self.id = id
        self.title = title
        self.subtitle = subtitle
        self.cwd = cwd
        self.state = state
        self.previewLines = previewLines
        self.transcript = transcript
    }
}

public enum DemoWorkspace {
    public static func sampleWorkspace() -> PersistedWorkspace {
        let hosts = [
            HostProfile(
                id: UUID(uuidString: "11111111-2222-3333-4444-555555555551")!,
                name: "atlas",
                host: "10.0.4.18",
                port: 22,
                username: "dev",
                icon: "ubuntu",
                authMethod: .privateKey,
                fingerprint: "SHA256:9xK2pLm8QvR4nT1wY6bF3cH7jD5sA0eU2gV8zN4mP1q",
                sessionMode: .persistentTmux
            ),
            HostProfile(
                id: UUID(uuidString: "11111111-2222-3333-4444-555555555552")!,
                name: "build-arm64",
                host: "arm1.internal",
                port: 2222,
                username: "ops",
                icon: "debian",
                authMethod: .password,
                fingerprint: "SHA256:4mP1q9xK2pLm8QvR4nT1wY6bF3cH7jD5sA0eU2gV8zN",
                sessionMode: .standard
            )
        ]
        let computers = [
            PairedComputer(id: "mac-studio", name: "Mac Studio", address: "192.168.1.24", online: true, sessionCount: 2),
            PairedComputer(id: "dev-win", name: "Workstation", address: "Relay · Tokyo", online: false, sessionCount: 0)
        ]
        return PersistedWorkspace(hosts: hosts, computers: computers, settings: AppSettings(), connectionOnboardingCompleted: true)
    }

    public static func sampleSessions(defaultTranscript: [String]) -> [DemoSessionFixture] {
        [
            DemoSessionFixture(
                id: "demo-atlas",
                title: "atlas",
                subtitle: "dev@10.0.4.18",
                cwd: "~/pebrel",
                state: .connected,
                previewLines: [
                    "dev@atlas ~/pebrel $ ls -la",
                    "Cargo.toml  pebrel_app  mobile",
                    "dev@atlas ~/pebrel $ git status -sb",
                    "## main...origin/main"
                ],
                transcript: defaultTranscript
            ),
            DemoSessionFixture(
                id: "demo-build",
                title: "build-arm64",
                subtitle: "ops@arm1.internal:2222",
                cwd: "/srv/builds",
                state: .reconnecting,
                previewLines: [
                    "ops@build-arm64 /srv/builds $ cargo test",
                    "   Compiling pebrel_ssh v0.1.0",
                    "test result: ok. 24 passed; 0 failed",
                    "waiting for network..."
                ],
                transcript: [
                    "\u{1b}[32mops@build-arm64\u{1b}[0m \u{1b}[34m/srv/builds\u{1b}[0m $ cargo test\r\n",
                    "   Compiling pebrel_ssh v0.1.0\r\n",
                    "test result: \u{1b}[32mok\u{1b}[0m. 24 passed; 0 failed\r\n"
                ]
            )
        ]
    }
}

```

### Core Architecture Module: `mobile/ios/PebrelCore/Sources/PebrelCore/HostIcons.swift`
```
import Foundation

public struct HostIconSpec: Codable, Identifiable, Equatable, Hashable, Sendable {
    public let id: String
    public let glyph: String
    public let zh: String
    public let en: String
    public let inkEm: Double

    enum CodingKeys: String, CodingKey {
        case id
        case glyph
        case zh
        case en
        case inkEm = "ink_em"
    }

    public init(id: String, glyph: String, zh: String, en: String, inkEm: Double = 1.0) {
        self.id = id
        self.glyph = glyph
        self.zh = zh
        self.en = en
        self.inkEm = inkEm
    }

    public init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        id = try container.decode(String.self, forKey: .id)
        glyph = try container.decode(String.self, forKey: .glyph)
        zh = try container.decode(String.self, forKey: .zh)
        en = try container.decode(String.self, forKey: .en)
        inkEm = try container.decodeIfPresent(Double.self, forKey: .inkEm) ?? 1.0
    }

    public func label(chinese: Bool) -> String {
        chinese ? zh : en
    }
}

public struct HostIconCatalog: Sendable, Equatable {
    public static let defaultID = "term"
    public static let autoID = "auto"

    public static let linuxIconIDs: Set<String> = [
        "linux", "ubuntu", "debian", "centos", "rhel", "fedora", "rocky",
        "alpine", "arch", "suse", "nixos", "kali", "freebsd",
    ]

    public let icons: [HostIconSpec]

    public init(icons: [HostIconSpec]) {
        self.icons = icons.isEmpty ? Self.fallbackIcons : icons
    }

    public var linuxIcons: [HostIconSpec] {
        icons.filter { Self.linuxIconIDs.contains($0.id) }
    }

    public var platformIcons: [HostIconSpec] {
        icons.filter { !Self.linuxIconIDs.contains($0.id) }
    }

    public func resolve(_ id: String?) -> HostIconSpec {
        let trimmed = id?.trimmingCharacters(in: .whitespacesAndNewlines) ?? ""
        let effective = (trimmed.isEmpty || trimmed == Self.autoID) ? Self.defaultID : trimmed
        if let found = icons.first(where: { $0.id == effective }) {
            return found
        }
        return icons.first(where: { $0.id == Self.defaultID }) ?? Self.fallbackIcons.last!
    }

    public static func load(_ data: Data) throws -> HostIconCatalog {
        let decoded = try JSONDecoder().decode([HostIconSpec].self, from: data)
        guard decoded.contains(where: { $0.id == defaultID }) else {
            throw DecodingError.dataCorrupted(
                .init(codingPath: [], debugDescription: "Missing default host icon 'term'")
            )
        }
        return HostIconCatalog(icons: decoded)
    }

    public static let fallback = HostIconCatalog(icons: fallbackIcons)

    private static let fallbackIcons: [HostIconSpec] = [
        HostIconSpec(id: "linux", glyph: "\u{f17c}", zh: "通用 Linux", en: "Linux", inkEm: 0.76),
        HostIconSpec(id: "ubuntu", glyph: "\u{f31b}", zh: "Ubuntu", en: "Ubuntu", inkEm: 0.94),
        HostIconSpec(id: "debian", glyph: "\u{f306}", zh: "Debian", en: "Debian", inkEm: 0.80),
        HostIconSpec(id: "centos", glyph: "\u{f304}", zh: "CentOS", en: "CentOS", inkEm: 1.00),
        HostIconSpec(id: "rhel", glyph: "\u{f316}", zh: "Red Hat", en: "Red Hat", inkEm: 1.00),
        HostIconSpec(id: "fedora", glyph: "\u{f30a}", zh: "Fedora", en: "Fedora", inkEm: 1.00),
        HostIconSpec(id: "rocky", glyph: "\u{f32b}", zh: "Rocky", en: "Rocky", inkEm: 1.00),
        HostIconSpec(id: "alpine", glyph: "\u{f300}", zh: "Alpine", en: "Alpine", inkEm: 0.95),
        HostIconSpec(id: "arch", glyph: "\u{f303}", zh: "Arch", en: "Arch", inkEm: 1.00),
        HostIconSpec(id: "suse", glyph: "\u{f314}", zh: "openSUSE", en: "openSUSE", inkEm: 1.00),
        HostIconSpec(id: "nixos", glyph: "\u{f313}", zh: "NixOS", en: "NixOS", inkEm: 1.00),
        HostIconSpec(id: "kali", glyph: "\u{f327}", zh: "Kali", en: "Kali", inkEm: 1.20),
        HostIconSpec(id: "freebsd", glyph: "\u{f30c}", zh: "FreeBSD", en: "FreeBSD", inkEm: 0.88),
        HostIconSpec(id: "macos", glyph: "\u{f302}", zh: "macOS", en: "macOS", inkEm: 0.84),
        HostIconSpec(id: "windows", glyph: "\u{f17a}", zh: "Windows", en: "Windows", inkEm: 0.81),
        HostIconSpec(id: "rpi", glyph: "\u{f315}", zh: "树莓派", en: "Raspberry Pi", inkEm: 0.78),
        HostIconSpec(id: "docker", glyph: "\u{f308}", zh: "容器", en: "Container", inkEm: 0.99),
        HostIconSpec(id: "server", glyph: "\u{eb50}", zh: "机架 / 裸金属", en: "Rack", inkEm: 0.75),
        HostIconSpec(id: "cloud", glyph: "\u{f0163}", zh: "云主机", en: "Cloud", inkEm: 1.00),
        HostIconSpec(id: "term", glyph: "\u{f489}", zh: "通用终端", en: "Terminal", inkEm: 1.00),
    ]
}

```

### Core Architecture Module: `mobile/ios/PebrelCore/Sources/PebrelCore/HostStore.swift`
```
import Foundation

public final class WorkspaceStore {
    private let fileURL: URL
    private let encoder: JSONEncoder
    private let decoder: JSONDecoder

    public init(directory: URL) {
        self.fileURL = directory.appendingPathComponent("workspace.json", isDirectory: false)
        let enc = JSONEncoder()
        enc.outputFormatting = [.prettyPrinted, .sortedKeys]
        enc.dateEncodingStrategy = .iso8601
        self.encoder = enc
        let dec = JSONDecoder()
        dec.dateDecodingStrategy = .iso8601
        self.decoder = dec
    }

    public static func defaultDirectory() -> URL {
        let base = FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask).first
            ?? FileManager.default.temporaryDirectory
        return base.appendingPathComponent("Pebrel", isDirectory: true)
    }

    public func load() -> PersistedWorkspace {
        guard let data = try? Data(contentsOf: fileURL),
              let workspace = try? decoder.decode(PersistedWorkspace.self, from: data) else {
            return PersistedWorkspace()
        }
        return workspace
    }

    public func save(_ workspace: PersistedWorkspace) throws {
        let dir = fileURL.deletingLastPathComponent()
        try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
        let data = try encoder.encode(workspace)
        try data.write(to: fileURL, options: [.atomic])
    }
}

```

### Core Architecture Module: `mobile/ios/PebrelCore/Sources/PebrelCore/Models.swift`
```
import Foundation

public enum AuthMethod: String, Codable, CaseIterable, Sendable {
    case password
    case privateKey
}

public enum SshSessionMode: String, Codable, CaseIterable, Sendable {
    case standard
    case persistentTmux
}

public struct HostProfile: Codable, Identifiable, Equatable, Hashable, Sendable {
    public var id: UUID
    public var name: String
    public var host: String
    public var port: UInt16
    public var username: String
    public var icon: String
    public var authMethod: AuthMethod
    public var fingerprint: String?
    public var sessionMode: SshSessionMode
    public var saveCredential: Bool
    public var lastConnectedAt: Date?

    enum CodingKeys: String, CodingKey {
        case id, name, host, port, username, icon, authMethod, fingerprint, sessionMode, saveCredential, lastConnectedAt
    }

    public init(
        id: UUID = UUID(),
        name: String,
        host: String,
        port: UInt16 = 22,
        username: String,
        icon: String = HostIconCatalog.defaultID,
        authMethod: AuthMethod = .password,
        fingerprint: String? = nil,
        sessionMode: SshSessionMode = .persistentTmux,
        saveCredential: Bool = true,
        lastConnectedAt: Date? = nil
    ) {
        self.id = id
        self.name = name
        self.host = host
        self.port = port
        self.username = username
        self.icon = icon.isEmpty ? HostIconCatalog.defaultID : icon
        self.authMethod = authMethod
        self.fingerprint = fingerprint
        self.sessionMode = sessionMode
        self.saveCredential = saveCredential
        self.lastConnectedAt = lastConnectedAt
    }

    public init(from decoder: Decoder) throws {
        let c = try decoder.container(keyedBy: CodingKeys.self)
        id = try c.decode(UUID.self, forKey: .id)
        name = try c.decode(String.self, forKey: .name)
        host = try c.decode(String.self, forKey: .host)
        port = try c.decode(UInt16.self, forKey: .port)
        username = try c.decode(String.self, forKey: .username)
        let decodedIcon = try c.decodeIfPresent(String.self, forKey: .icon) ?? HostIconCatalog.defaultID
        icon = decodedIcon.isEmpty ? HostIconCatalog.defaultID : decodedIcon
        authMethod = try c.decode(AuthMethod.self, forKey: .authMethod)
        fingerprint = try c.decodeIfPresent(String.self, forKey: .fingerprint)
        sessionMode = try c.decode(SshSessionMode.self, forKey: .sessionMode)
        saveCredential = try c.decode(Bool.self, forKey: .saveCredential)
        lastConnectedAt = try c.decodeIfPresent(Date.self, forKey: .lastConnectedAt)
    }

    public var displayTitle: String {
        let trimmed = name.trimmingCharacters(in: .whitespacesAndNewlines)
        return trimmed.isEmpty ? host : trimmed
    }

    public var endpointLabel: String {
        port == 22 ? "\(username)@\(host)" : "\(username)@\(host):\(port)"
    }
}

public struct PairedComputer: Codable, Identifiable, Equatable, Hashable, Sendable {
    public var id: String
    public var name: String
    public var address: String
    public var online: Bool
    public var sessionCount: Int

    public init(id: String, name: String, address: String, online: Bool = false, sessionCount: Int = 0) {
        self.id = id
        self.name = name
        self.address = address
        self.online = online
        self.sessionCount = sessionCount
    }
}

public enum SessionConnectionState: String, Codable, Equatable, Sendable {
    case connecting
    case awaitingHostKey
    case connected
    case reconnecting
    case disconnected
}

public struct ShortcutKey: Codable, Identifiable, Equatable, Hashable, Sendable {
    public var id: String
    public var label: String
    public var hid: UInt16
    public var modifiers: UInt16
    public var text: String

    public init(id: String, label: String, hid: UInt16 = 0, modifiers: UInt16 = 0, text: String = "") {
        self.id = id
        self.label = label
        self.hid = hid
        self.modifiers = modifiers
        self.text = text
    }

    public static let defaultAccessoryKeys: [ShortcutKey] = [
        ShortcutKey(id: "esc", label: "Esc", hid: 0x29),
        ShortcutKey(id: "tab", label: "Tab", hid: 0x2B),
        ShortcutKey(id: "up", label: "↑", hid: 0x52),
        ShortcutKey(id: "down", label: "↓", hid: 0x51),
        ShortcutKey(id: "left", label: "←", hid: 0x50),
        ShortcutKey(id: "right", label: "→", hid: 0x4F),
        ShortcutKey(id: "pipe", label: "|", text: "|"),
        ShortcutKey(id: "slash", label: "/", text: "/"),
        ShortcutKey(id: "dash", label: "-", text: "-"),
        ShortcutKey(id: "tilde", label: "~", text: "~"),
        ShortcutKey(id: "ctrl-c", label: "^C", hid: 0x06, modifiers: 2),
        ShortcutKey(id: "ctrl-d", label: "^D", hid: 0x07, modifiers: 2),
        ShortcutKey(id: "ctrl-l", label: "^L", hid: 0x0F, modifiers: 2)
    ]
}

public enum TerminalFontChoice: String, Codable, CaseIterable, Sendable {
    case jetBrainsMono = "JetBrainsMono-Regular"
    case mapleMono = "MapleMono-NF-CN-Regular"

    public var displayName: String {
        switch self {
        case .jetBrainsMono: return "JetBrains Mono"
        case .mapleMono: return "Maple Mono NF CN"
        }
    }
}

public struct AppSettings: Codable, Equatable, Sendable {
    public var themeName: String
    public var followSystem: Bool
    public var font: TerminalFontChoice
    public var fontSize: Int
    public var scrollbackLines: Int
    public var useCommandComposer: Bool
    public var customShortcuts: [ShortcutKey]

    public static let minFontSize = 10
    public static let maxFontSize = 28
    public static let minScrollbackLines = 500
    public static let maxScrollbackLines = 5000

    public init(
        themeName: String = ThemeCatalog.defaultLight,
        followSystem: Bool = false,
        font: TerminalFontChoice = .jetBrainsMono,
        fontSize: Int = 14,
        scrollbackLines: Int = 2000,
        useCommandComposer: Bool = false,
        customShortcuts: [ShortcutKey] = []
    ) {
        self.themeName = themeName
        self.followSystem = followSystem
        self.font = font
        self.fontSize = Self.clampFontSize(fontSize)
        self.scrollbackLines = Self.clampScrollbackLines(scrollbackLines)
        self.useCommandComposer = useCommandComposer
        self.customShortcuts = customShortcuts
    }

    public static func clampFontSize(_ value: Int) -> Int {
        max(minFontSize, min(maxFontSize, value))
    }

    public static func clampScrollbackLines(_ value: Int) -> Int {
        max(minScrollbackLines, min(maxScrollbackLines, value))
    }
}

public struct PersistedWorkspace: Codable, Equatable, Sendable {
    public var hosts: [HostProfile]
    public var computers: [PairedComputer]
    public var settings: AppSettings
    public var connectionOnboardingCompleted: Bool

    enum CodingKeys: String, CodingKey {
        case hosts, computers, settings, connectionOnboardingCompleted
    }

    public init(
        hosts: [HostProfile] = [],
        computers: [PairedComputer] = [],
        settings: AppSettings = AppSettings(),
        connectionOnboardingCompleted: Bool = false
    ) {
        self.hosts = hosts
        self.computers = computers
        self.settings = settings
        self.connectionOnboardingCompleted = connectionOnboardingCompleted
    }

    public init(from decoder: Decoder) throws {
        let c = try decoder.container(keyedBy: CodingKeys.self)
        hosts = try c.decodeIfPresent([HostProfile].self, forKey: .hosts) ?? []
        computers = try c.decodeIfPresent([PairedComputer].self, forKey: .computers) ?? []
        settings = try c.decodeIfPresent(AppSettings.self, forKey: .settings) ?? AppSettings()
        connectionOnboardingCompleted = try c.decodeIfPresent(Bool.self, forKey: .connectionOnboardingCompleted) ?? false
    }
}

```

### Core Architecture Module: `mobile/ios/PebrelCore/Sources/PebrelCore/Palette.swift`
```
import Foundation

public struct RGB: Decodable, Equatable, Hashable, Sendable {
    public let packed: UInt32

    public init(packed: UInt32) {
        self.packed = packed & 0x00FF_FFFF
    }

    public init(red: UInt8, green: UInt8, blue: UInt8) {
        self.packed = UInt32(red) << 16 | UInt32(green) << 8 | UInt32(blue)
    }

    public init(from decoder: Decoder) throws {
        var components = try decoder.unkeyedContainer()
        let red = try components.decode(UInt8.self)
        let green = try components.decode(UInt8.self)
        let blue = try components.decode(UInt8.self)
        packed = UInt32(red) << 16 | UInt32(green) << 8 | UInt32(blue)
    }

    public var red: Double { Double((packed >> 16) & 0xFF) / 255.0 }
    public var green: Double { Double((packed >> 8) & 0xFF) / 255.0 }
    public var blue: Double { Double(packed & 0xFF) / 255.0 }

    public var isDark: Bool {
        (0.2126 * red + 0.7152 * green + 0.0722 * blue) < 0.5
    }
}

public struct Palette: Decodable, Equatable, Sendable {
    public let shell: RGB?
    public let background, foreground, muted, accent, selected, line, red: RGB
    public let green, yellow, blue, purple, cyan: RGB?
    public let ansi: [RGB]

    public init(
        shell: RGB? = nil,
        background: RGB,
        foreground: RGB,
        muted: RGB,
        accent: RGB,
        selected: RGB,
        line: RGB,
        red: RGB,
        green: RGB? = nil,
        yellow: RGB? = nil,
        blue: RGB? = nil,
        purple: RGB? = nil,
        cyan: RGB? = nil,
        ansi: [RGB]
    ) {
        self.shell = shell
        self.background = background
        self.foreground = foreground
        self.muted = muted
        self.accent = accent
        self.selected = selected
        self.line = line
        self.red = red
        self.green = green
        self.yellow = yellow
        self.blue = blue
        self.purple = purple
        self.cyan = cyan
        self.ansi = ansi
    }

    public var pageBackground: RGB { shell ?? background }
    public var isDark: Bool { background.isDark }
    public var statusGreen: RGB { green ?? accent }
    public var statusYellow: RGB { yellow ?? accent }

    public static func load(_ data: Data) throws -> [String: Palette] {
        let catalog = try JSONDecoder().decode([String: Palette].self, from: data)
        guard catalog["MintLight"] != nil, catalog.values.allSatisfy({ $0.ansi.count == 16 }) else {
            throw CocoaError(.fileReadCorruptFile)
        }
        return catalog
    }
}

public struct ThemeCatalog: Sendable {
    public static let defaultLight = "MintLight"
    public static let defaultDark = "MintDark"

    public let palettes: [String: Palette]

    public init(palettes: [String: Palette]) {
        self.palettes = palettes
    }

    public var orderedNames: [String] {
        let preferred = [
            "MintLight", "MintDark", "GlassLight", "GlassDark",
            "BreezeLight", "BreezeDark", "Paper", "Nord", "NordLight",
            "CatppuccinLatte", "CatppuccinFrappe", "CatppuccinMacchiato", "CatppuccinMocha",
            "LimestoneLight", "LinenLight", "SilverLight"
        ]
        let existing = preferred.filter { palettes[$0] != nil }
        let rest = palettes.keys.filter { !existing.contains($0) }.sorted()
        return existing + rest
    }

    public func resolve(themeName: String, followSystem: Bool, systemIsDark: Bool) -> (name: String, palette: Palette) {
        if followSystem {
            let preferred = systemIsDark ? Self.defaultDark : Self.defaultLight
            if let palette = palettes[preferred] {
                return (preferred, palette)
            }
            if let fallback = orderedNames.first(where: { palettes[$0]?.isDark == systemIsDark }),
               let palette = palettes[fallback] {
                return (fallback, palette)
            }
        }
        if let palette = palettes[themeName] {
            return (themeName, palette)
        }
        if let fallback = palettes[Self.defaultLight] {
            return (Self.defaultLight, fallback)
        }
        let first = orderedNames[0]
        return (first, palettes[first]!)
    }

    public static func displayName(for key: String) -> String {
        switch key {
        case "MintLight": return "Mint Light"
        case "MintDark": return "Mint Dark"
        case "GlassLight": return "Glass Light"
        case "GlassDark": return "Glass Dark"
        case "BreezeLight": return "Breeze Light"
        case "BreezeDark": return "Breeze Dark"
        case "NordLight": return "Nord Light"
        case "CatppuccinLatte": return "Catppuccin Latte"
        case "CatppuccinFrappe": return "Catppuccin Frappe"
        case "CatppuccinMacchiato": return "Catppuccin Macchiato"
        case "CatppuccinMocha": return "Catppuccin Mocha"
        case "LimestoneLight": return "Limestone Light"
        case "LinenLight": return "Linen Light"
        case "SilverLight": return "Silver Light"
        default: return key
        }
    }
}

```

### Core Architecture Module: `mobile/ios/PebrelCore/Sources/PebrelCore/TerminalInput.swift`
```
import Foundation

public enum ModifierLatch: Equatable, Sendable {
    case off
    case once
    case locked

    public var isActive: Bool { self != .off }

    public mutating func tap() {
        switch self {
        case .off: self = .once
        case .once, .locked: self = .off
        }
    }

    public mutating func doubleTap() {
        self = (self == .locked) ? .off : .locked
    }

    public mutating func consumeIfOnce() {
        if self == .once {
            self = .off
        }
    }
}

public struct TerminalModifierState: Equatable, Sendable {
    public var ctrl: ModifierLatch = .off
    public var alt: ModifierLatch = .off

    public init(ctrl: ModifierLatch = .off, alt: ModifierLatch = .off) {
        self.ctrl = ctrl
        self.alt = alt
    }

    public var mask: UInt16 {
        var value: UInt16 = 0
        if ctrl.isActive { value |= 2 }
        if alt.isActive { value |= 4 }
        return value
    }

    public mutating func consumeOnce() {
        ctrl.consumeIfOnce()
        alt.consumeIfOnce()
    }
}

public enum HostValidationError: Error, Equatable, Sendable {
    case emptyHost
    case invalidPort
    case emptyUsername
}

public enum InputValidation {
    public static func validateHost(host: String, portText: String, username: String) -> Result<UInt16, HostValidationError> {
        let trimmedHost = host.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmedHost.isEmpty, !trimmedHost.contains(where: \.isWhitespace) else {
            return .failure(.emptyHost)
        }
        let trimmedPort = portText.trimmingCharacters(in: .whitespacesAndNewlines)
        let portNumber: UInt16
        if trimmedPort.isEmpty {
            portNumber = 22
        } else if let parsed = UInt16(trimmedPort), parsed > 0 {
            portNumber = parsed
        } else {
            return .failure(.invalidPort)
        }
        guard !username.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty else {
            return .failure(.emptyUsername)
        }
        return .success(portNumber)
    }

    /// Strips non-digits, truncates to 8 digits, and formats as `1234-5678`.
    public static func formatPairingCode(_ raw: String) -> String {
        let digits = String(raw.filter(\.isASCII).filter(\.isNumber).prefix(8))
        if digits.count <= 4 {
            return digits
        }
        let split = digits.index(digits.startIndex, offsetBy: 4)
        return "\(digits[..<split])-\(digits[split...])"
    }

    public static func pairingDigits(_ raw: String) -> String {
        String(raw.filter(\.isASCII).filter(\.isNumber).prefix(8))
    }

    /// Maps an ASCII character to its USB HID keyboard usage ID and unshifted codepoint
    /// (for Ctrl/Alt encoding via `pebrel_vt_key` / `ghostty_key_event_set_utf8`).
    public static func hidUsage(for scalar: UnicodeScalar) -> (hid: UInt16, shifted: Bool, unshifted: UInt32)? {
        let value = scalar.value
        if value >= 0x61 && value <= 0x7A { // a-z
            return (UInt16(0x04 + (value - 0x61)), false, value)
        }
        if value >= 0x41 && value <= 0x5A { // A-Z -> unshifted lowercase
            return (UInt16(0x04 + (value - 0x41)), true, value + 0x20)
        }
        switch value {
        case 0x0D, 0x0A: return (0x28, false, 0)     // Return
        case 0x1B: return (0x29, false, 0)           // Escape
        case 0x08, 0x7F: return (0x2A, false, 0)     // Backspace
        case 0x09: return (0x2B, false, 0)           // Tab
        case 0x20: return (0x2C, false, 0x20)        // Space
        case 0x31...0x39: return (UInt16(0x1E + (value - 0x31)), false, value) // 1-9
        case 0x30: return (0x27, false, 0x30)        // 0
        case 0x2D: return (0x2D, false, 0x2D)        // -
        case 0x5F: return (0x2D, true, 0x2D)         // _
        case 0x3D: return (0x2E, false, 0x3D)        // =
        case 0x2B: return (0x2E, true, 0x3D)         // +
        case 0x5B: return (0x2F, false, 0x5B)        // [
        case 0x7B: return (0x2F, true, 0x5B)         // {
        case 0x5D: return (0x30, false, 0x5D)        // ]
        case 0x7D: return (0x30, true, 0x5D)         // }
        case 0x5C: return (0x31, false, 0x5C)        // \
        case 0x7C: return (0x31, true, 0x5C)         // |
        case 0x3B: return (0x33, false, 0x3B)        // ;
        case 0x3A: return (0x33, true, 0x3B)         // :
        case 0x27: return (0x34, false, 0x27)        // '
        case 0x22: return (0x34, true, 0x27)         // "
        case 0x60: return (0x35, false, 0x60)        // `
        case 0x7E: return (0x35, true, 0x60)         // ~
        case 0x2C: return (0x36, false, 0x2C)        // ,
        case 0x3C: return (0x36, true, 0x2C)         // <
        case 0x2E: return (0x37, false, 0x2E)        // .
        case 0x3E: return (0x37, true, 0x2E)         // >
        case 0x2F: return (0x38, false, 0x2F)        // /
        case 0x3F: return (0x38, true, 0x2F)         // ?
        case 0x5E: return (0x23, true, 0x36)         // ^ (Shift+6)
        case 0x40: return (0x1F, true, 0x32)         // @ (Shift+2)
        default: return nil
        }
    }

    /// Returns true if a string is safe to pass to `ghostty_key_event_set_utf8`:
    /// non-empty, not a UIKit symbolic key name ("UIKeyInput..."), and contains
    /// no C0/DEL control codes or Apple PUA function-key scalars (U+F700..U+F8FF).
    public static func isPrintableKeyText(_ text: String) -> Bool {
        guard !text.isEmpty, !text.hasPrefix("UIKeyInput") else { return false }
        return text.unicodeScalars.allSatisfy { s in
            s.value >= 0x20 && s.value != 0x7F && !(s.value >= 0xF700 && s.value <= 0xF8FF)
        }
    }

    public static func sshErrorSummary(_ code: String, chinese: Bool) -> String {
        switch code {
        case "AUTH":
            return chinese ? "认证失败，请检查用户名、密码或私钥" : "Authentication failed. Check username, password, or private key."
        case "KEY":
            return chinese ? "私钥格式无效或需要解密" : "Private key is invalid or unsupported."
        case "HOST_KEY_CHANGED":
            return chinese ? "主机指纹已变更，已阻止连接" : "Host fingerprint changed; connection blocked."
        case "TRUST_REJECTED":
            return chinese ? "已拒绝未知主机指纹" : "Host fingerprint rejected."
        case "UNKNOWN_HOST":
            return chinese ? "无法解析主机地址" : "Could not resolve host address."
        case "NETWORK":
            return chinese ? "网络连接中断或无法到达主机" : "Network error or host unreachable."
        case "TIMEOUT":
            return chinese ? "连接超时" : "Connection timed out."
        case "CHANNEL":
            return chinese ? "远端终端通道已关闭" : "Remote terminal channel closed."
        case "CLOSED":
            return chinese ? "SSH 连接已断开" : "SSH connection closed."
        case "INVALID_INPUT":
            return chinese ? "主机或凭据参数无效" : "Invalid host or credential parameters."
        default:
            return code
        }
    }

    /// Returns false for authentication, key, host-trust, or parameter errors
    /// that require explicit user action instead of silent foreground reconnect.
    public static func allowsAutoReconnect(forSshError code: String) -> Bool {
        switch code {
        case "AUTH", "KEY", "HOST_KEY_CHANGED", "TRUST_REJECTED", "INVALID_INPUT":
            return false
        default:
            return true
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1353** (2026-12-26): **[Bug] tab键无法补全 用的行内补齐 其他补齐方式一卡一卡的 不好用**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows10  ### Pebrel version / 版本号  2.7.0  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  bash  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  SSH via Pebrel host list / Pebrel 内 SSH 主机  ### Affected area / 影响范围  Other / 其他  ### Did it work in a previous version? / 旧版本是否正常？  No, it never worked / 一直如此  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  root@iZj6caifjouj5t6suphn7lZ:~/123# cp /root/admin/ 然后我想通过tab键来将admin目录下其他文件复制到123 但是tab键我按下 无法查看admin目录下的内容 我按下tab键不应该是出现这样的内容吗 <img width="670" height="237" alt="image" src="https://github.com/user-attachments/assets/01ede619-3fe5-404c-b424-8ccdb840c038" />  ### Expected behavior / 期望结果  希望显示这样的效果 <img width="670" height="237" alt="image" src="https://github.com/user-attachments/assets/01ede619-3fe5-404c-b424-8ccdb840c038" />  ### Actual behavior / 实际结果  root@iZj6caifjouj5t6suphn7lZ:~/123# cp /root/admin/  按下tab键显示不出来  ### Logs / screenshots / 日志或截图  root@iZj6caifjouj5t6suphn7lZ:~/123# cp /root/admin/  按下tab键显示不出来  ### Non-default settings / 改过的设置  _No response_  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 - [x] I removed passwords, private keys, token

- **Issue #1337** (2026-12-23): **[Bug] 更新2.7.0后无法通过快捷方式启动**
  *Symptoms*: ### Operating system / 操作系统  Windows (WSL)  ### OS version and display / 系统版本与显示  windows11 24H2  ### Pebrel version / 版本号  2.7.0  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  Startup crash / hang / cannot exit — 启动崩溃、卡死、无法退出  ### Did it work in a previous version? / 旧版本是否正常？  Yes, it worked before / 旧版本正常，新版本坏了  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1.安装最新版pebrel 2.通过开始菜单搜索pebrel并启动 3.报错  <img width="586" height="263" alt="image" src="https://github.com/user-attachments/assets/46678162-d303-4a38-896f-bb1a884aab1e" />  ### Expected behavior / 期望结果  希望通过开始菜单快捷方式也能成功启动 目前直接点击C:\Users\wu251460\AppData\Local\Programs\Pebrel\pebrel.exe可以正常启动  ### Actual behavior / 实际结果  <img width="586" height="263" alt="image" src="https://github.com/user-attachments/assets/4f56f538-742c-4464-9895-4445aadf6a63" />  ### Logs / screenshots / 日志或截图  <img width="586" height="263" alt="image" src="https://github.com/user-attachments/assets/febcd781-057e-40f2-b7e3-ab361cee54d9" />  ### Non-default settings / 改过的设置  _No response_  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 -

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

### Incident Patch 1: `da579af2` (2026-12-28)
**Commit Message**: fix(pty): preserve normal Linux hangup during preview drain and check slave size

**File**: `pebrel_terminal/src/event_loop.rs` (modified, +9/-0)
```diff
@@ -868,6 +868,15 @@ where
                             },
                             Ok(_) if child_ready => continue,
                             Ok(_) => break None,
+                            // The slave can close between a PTY commit and
+                            // its queued preview. Wait for the normal exit
+                            // event, just like the ordinary readable path.
+                            #[cfg(target_os = "linux")]
+                            Err(err) if err.raw_os_error() == Some(libc::EIO) => {
+                                state.pending_resize = None;
+                                resume_mouse = false;
+                                break None;
+                            },
                             Err(err) => {
                                 error!("PTY read before resize failed: {err}");
                                 failure = Some(format!("PTY read before resize failed: {err}"));
```

**File**: `pebrel_terminal/src/event_loop/sync_tests.rs` (modified, +32/-1)
```diff
@@ -44,7 +44,12 @@ impl tty::EventedPty for Pty {
     }
 }
 impl OnResize for Pty {
-    fn on_resize(&mut self, _: WindowSize) {}
+    fn on_resize(&mut self, size: WindowSize) {
+        use rustix_openpty::rustix::termios::{Winsize, tcsetwinsize};
+        let win =
+            Winsize { ws_row: size.num_lines, ws_col: size.num_cols, ws_xpixel: 0, ws_ypixel: 0 };
+        tcsetwinsize(&self.0, win).unwrap();
+    }
 }
 fn image() -> &'static str {
     "\x1b]1337;File=inline=1;width=1;height=1:iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVQIHWP4z8DwHwAFgAI/ScLttAAAAABJRU5ErkJggg==\x07"
@@ -254,6 +259,30 @@ fn grid_previews_preserve_alternate_screen_cells_and_scroll_region() {
     assert_eq!(controller.terminal.lock().grid()[Line(7)][Column(18)].c, 'S');
 }
 
+#[cfg(target_os = "linux")]
+#[test]
+fn queued_preview_on_slave_hangup_does_not_report_a_resize_failure() {
+    let (mut controller, _, listener, child) = setup();
+    let (attempt, reads) = mpsc::channel();
+    controller.pty.2 = Some(attempt);
+    let sender = controller.channel();
+    drop(child);
+    sender
+        .send(Msg::ResizeGrid(WindowSize {
+            num_cols: 10,
+            num_lines: 4,
+            cell_width: 8,
+            cell_height: 16,
+        }))
+        .unwrap();
+    let worker = controller.spawn();
+    reads.recv_timeout(Duration::from_secs(2)).unwrap();
+    let _ = sender.send(Msg::Shutdown);
+    let (_, state) = worker.join().unwrap();
+    assert!(state.pending_resize.is_none());
+    assert!(!listener.0.lock().unwrap().iter().any(|e| matches!(e, Event::PtyFailure(_))));
+}
+
 #[test]
 fn queued_preview_does_not_replace_a_full_resize_or_change_alternate_coordinates() {
     let (controller, state, listener, mut child) = setup();
@@ -272,11 +301,13 @@ fn queued_preview_does_not_replace_a_full_resize_or_change_alternate_coordinates
         std::thread::sleep(Duration::from_millis(2));
     }
     let preview_columns = terminal.lock().columns();
+    let child_size = rustix_openpty::rustix::termios::tcgetwinsize(&child).unwrap();
     child.write_all(b"\x1b[?1049h\x1b[6;15HS\x1b[5n").unwrap();
     wait_for_frame(&sender, &listener, true);
     sender.send(Msg::Shutdown).unwrap();
     let (_, state) = worker.join().unwrap();
     assert_eq!(preview_columns, 10);
+    assert_eq!((child_size.ws_col, child_size.ws_row), (16, 6));
     assert_eq!(state.stream.window_size.unwrap().num_cols, 16);
     let term = terminal.lock();
     assert_eq!((term.columns(), term.screen_lines()), (16, 6));
```

---

### Incident Patch 2: `339256b1` (2026-12-28)
**Commit Message**: Merge pull request #1413 from Kuddev/fix/mobile-lan-recovery-core-20261228

fix(mobile): recover cached automatic LAN ports without changing fixed preferences

**File**: `architecture/notes/pebrel_app/mobile_connection/2026-12-26-cached-lan-port.md` (added, +69/-0)
```diff
@@ -0,0 +1,69 @@
+# Recover a cached automatic LAN port
+
+## Status
+
+Proposed.
+
+## Context
+
+The phone remembers the desktop endpoint. Reusing its last port helps reconnects,
+but the OS can reserve that port or another process can take it. This can also
+happen between stopping a listener for a settings change and rolling it back.
+
+## Evidence
+
+The [LAN endpoint](../../../../mobile/link/src/endpoint/lan.rs) learns the
+assigned port from the bound socket. The [connection manager](../../../../pebrel_app/src/mobile_connection.rs)
+previously restored a displaced listener using a temporary configuration and
+discarded the updated credentials. A replacement port could therefore differ
+from both the manager's cached port and the saved endpoint. The endpoint also
+started discovery and accepted connections before the configuration write.
+
+## Decision
+
+Only a current port preference of zero permits fallback. Try the cached port
+first, retaining the release grace period for a busy socket. On `AddrInUse`
+or `PermissionDenied` for a nonzero automatic candidate, bind port zero once
+on the same address. Keep fixed ports and unavailable addresses explicit.
+Classify permission denial during LAN startup as a port failure.
+
+Prepare the socket and invitation together. Hold the socket through the write
+so another process cannot claim its port. Defer discovery and the accept loop
+until the manager publishes the saved configuration and handle under one lock.
+Rollback prepares only displaced routes. Save the restored configuration if the
+forward write succeeded or the restored LAN credentials changed.
+
+## Rejected alternatives
+
+Always choosing a new port makes saved endpoints needlessly unstable. Falling
+back for fixed ports breaks firewall expectations. Mapping permission errors
+globally would misclassify authentication failures. Saving the old configuration
+before rebinding cannot account for a newly assigned port.
+
+## Consequences
+
+The [credentials](../../../../mobile/link/src/preview/lan.rs) retain the actual
+port and existing identity. The automatic preference stays zero. A phone using
+an old port may need to rediscover the endpoint.
+
+If saving a replacement fails, drop the prepared listener. After cancellation
+of a completed write, try to restore the original configuration if the changed
+endpoint could not be saved. If compensation fails, keep the last successful
+write in memory and stop incompatible routes. Recovery can retry a missing LAN
+listener using the saved preferences.
+
+## Validation
+
+The [endpoint tests](../../../../mobile/link/src/endpoint/tests.rs) exercise
+occupied fixed and automatic ports, invitation addresses, identity preservation
+and restart reuse. The [recovery tests](../../../../pebrel_app/src/mobile_connection/recovery.rs)
+check the active and saved endpoints after displacement, failed writes,
+cancellation and selected-interface recovery.
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+The desktop changes how it advertises or persists LAN endpoints.
```

**File**: `mobile/link/src/endpoint/lan.rs` (modified, +180/-120)
```diff
@@ -27,6 +27,12 @@ use tokio_tungstenite::{
     },
 };
 
+fn can_retry_automatic_port(credentials: &LanCredentials, kind: io::ErrorKind) -> bool {
+    credentials.automatic_port
+        && credentials.port != 0
+        && matches!(kind, io::ErrorKind::AddrInUse | io::ErrorKind::PermissionDenied)
+}
+
 pub async fn start_lan(
     credentials: &mut LanCredentials,
     host: Arc<Mutex<HostState>>,
@@ -35,130 +41,184 @@ pub async fn start_lan(
     allow_input: bool,
     factory: AuthorizedFactory,
 ) -> io::Result<Handle> {
-    let acceptor = credentials.acceptor()?;
-    let address = SocketAddr::new(credentials.address, credentials.port);
-    let mut attempts = 0;
-    let listener = loop {
-        match TcpListener::bind(address).await {
-            Ok(listener) => break listener,
-            Err(error) if error.kind() == io::ErrorKind::AddrInUse && attempts < 20 => {
-                attempts += 1;
-                time::sleep(Duration::from_millis(25)).await;
-            },
-            Err(error) => return Err(error),
-        }
-    };
-    credentials.port = listener.local_addr()?.port();
-    let access = credentials.access()?;
-    let pin = access.tls_pin.clone();
-    let path = format!("/v2/link?device={}&role=mobile", access.room);
-    let hash = Secret::decode(&access.mobile_token).map_err(io::Error::other)?.hash();
-    let mut handle = Handle::new(access, host.clone(), name, Route::Lan, allow_input)?;
-    let host_id = host.lock().map_err(|_| super::invalid())?.id();
-    handle.discovery = super::discovery::Advertisement::register(
-        credentials.address,
-        credentials.port,
-        &host_id,
-        name,
-        &pin,
-    );
-    let pairing_code = handle.pairing_code.clone();
-    let (shutdown, status, invitation) =
-        (handle.shutdown.clone(), handle.status.clone(), handle.invitation.clone());
-    tokio::spawn(async move {
-        let admission = Arc::new(Semaphore::new(8));
-        let online = Arc::new(AtomicUsize::new(0));
-        let mut connections = tokio::task::JoinSet::new();
-        loop {
-            tokio::select! {
-                _ = shutdown.cancelled() => break,
-                _ = connections.join_next(), if !connections.is_empty() => {},
-                accepted = listener.accept() => {
-                    let Ok((stream, peer)) = accepted else { transport::status(&status, Status::Failed); break };
-                    if stream.set_nodelay(true).is_err() { continue; }
-                    let Ok(permit) = admission.clone().try_acquire_owned() else { continue };
-                    let (acceptor, host, persist, factory, shutdown, status, invitation, path, hash, online, pairing_code) =
-                        (acceptor.clone(), host.clone(), persist.clone(), factory.clone(), shutdown.clone(), status.clone(), invitation.clone(), path.clone(), hash.clone(), online.clone(), pairing_code.clone());
-                    connections.spawn(async move {
-                        let _permit = permit;
-                        let connect = async {
-                            let stream = acceptor.accept(stream).await.map_err(io::Error::other)?;
-                            let mut manual = false;
-                            let callback = |request: &Request, response: Response| {
-                                if request.uri().path_and_query().map(|v| v.as_str()) == Some("/v2/pair") && !request.headers().contains_key("origin") {
-                                    manual = true;
-                                    return Ok(response);
-                                }
-                                let token = request.headers().get("authorization").and_then(|v| v.to_str().ok()).and_then(|v| v.strip_prefix("Bearer "));
-                                if request.uri().path_and_query().map(|v| v.as_str()) != Some(path.as_str())
-                                    || request.headers().contains_key("origin")
-                                    || !token.and_then(|v| Secret::decode(v).ok()).is_some_and(|s| s.matches_hash(&hash)) {
-                                    let mut denied = ErrorResponse::new(None);
-                                    *denied.status_mut() = StatusCode::UNAUTHORIZED;
-                                    return Err(denied);
-                                }
-                                Ok(response)
+    let activate =
+        Handle::prepare_lan(credentials, host, persist, name, allow_input, factory).await?;
+    Ok(activate())
+}
+
+impl Handle {
+    /// Bind and prepare the invitation without advertising or accepting connections.
+    /// Activate after saving the bound port, or drop the closure to release the socket.
+    pub async fn prepare_lan(
+        credentials: &mut LanCredentials,
+        host: Arc<Mutex<HostState>>,
+        persist: PersistHost,
+        name: &str,
+        allow_input: bool,
+        factory: AuthorizedFactory,
+    ) -> io::Result<impl FnOnce() -> Self + use<>>
```

**File**: `mobile/link/src/endpoint/tests.rs` (modified, +79/-0)
```diff
@@ -181,6 +181,85 @@ async fn wrong_server_pin_and_route_credential_are_rejected() {
     f.close().await;
 }
 
+#[cfg(feature = "preview")]
+#[tokio::test]
+async fn lan_rejects_a_busy_fixed_port_without_switching_ports() {
+    let occupied = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let address = occupied.local_addr().unwrap();
+    let mut credentials = crate::preview::LanCredentials::generate(address.ip(), 0).unwrap();
+    credentials.relocate(address.ip(), address.port()).unwrap();
+    let result = start_lan(
+        &mut credentials,
+        Arc::new(Mutex::new(HostState::generate().unwrap())),
+        Arc::new(|_| Ok(())),
+        "PC",
+        false,
+        runtime(Arc::new(AtomicUsize::new(0)), false),
+    )
+    .await;
+    assert!(
+        matches!(result, Err(e) if matches!(e.kind(), io::ErrorKind::AddrInUse | io::ErrorKind::PermissionDenied))
+    );
+    assert_eq!(credentials.port, address.port());
+}
+
+#[cfg(feature = "preview")]
+#[tokio::test]
+async fn lan_recovers_a_busy_automatic_port_without_changing_identity() {
+    let occupied = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let address = occupied.local_addr().unwrap();
+    let saved = crate::preview::LanCredentials::generate(address.ip(), address.port())
+        .unwrap()
+        .encode()
+        .unwrap();
+    let mut credentials = crate::preview::LanCredentials::parse(&saved).unwrap();
+    credentials.relocate(address.ip(), 0).unwrap();
+    let host = Arc::new(Mutex::new(HostState::generate().unwrap()));
+    let handle = start_lan(
+        &mut credentials,
+        host.clone(),
+        Arc::new(|_| Ok(())),
+        "PC",
+        false,
+        runtime(Arc::new(AtomicUsize::new(0)), false),
+    )
+    .await
+    .unwrap();
+    assert_ne!(credentials.port, 0);
+    assert_ne!(credentials.port, address.port());
+    let replacement = credentials.encode().unwrap();
+    let url = format!("wss://{}:{}", address.ip(), credentials.port);
+    assert_eq!(handle.address(), url);
+    let invitation: Value = serde_json::from_str(&handle.invitation().unwrap()).unwrap();
+    assert_eq!(invitation["url"], url);
+    credentials.port = address.port();
+    assert!(credentials.encode().unwrap() == saved, "only the port should change");
+
+    let status = handle.status.clone();
+    drop(handle);
+    tokio::time::timeout(Duration::from_secs(3), async {
+        while *status.lock().unwrap() != runtime::Status::Stopped {
+            tokio::task::yield_now().await;
+        }
+    })
+    .await
+    .unwrap();
+    let mut restored = crate::preview::LanCredentials::parse(&replacement).unwrap();
+    restored.relocate(address.ip(), 0).unwrap();
+    let restarted = start_lan(
+        &mut restored,
+        host,
+        Arc::new(|_| Ok(())),
+        "PC",
+        false,
+        runtime(Arc::new(AtomicUsize::new(0)), false),
+    )
+    .await
+    .unwrap();
+    assert_eq!(restarted.address(), url);
+    assert!(restored.encode().unwrap() == replacement);
+}
+
 #[cfg(feature = "preview")]
 #[tokio::test]
 async fn lan_pairing_waits_for_approval_refreshes_and_pauses_without_losing_devices() {
```

**File**: `mobile/link/src/preview/lan.rs` (modified, +6/-1)
```diff
@@ -27,6 +27,9 @@ use tokio_util::sync::CancellationToken;
 pub struct LanCredentials {
     pub address: IpAddr,
     pub port: u16,
+    // The saved port is the last endpoint. Only the current preferences can allow fallback.
+    #[serde(skip)]
+    pub(crate) automatic_port: bool,
     device: String,
     token: String,
     key: String,
@@ -42,6 +45,7 @@ impl LanCredentials {
         Ok(Self {
             address,
             port,
+            automatic_port: port == 0,
             device: Secret::generate().map_err(io::Error::other)?.hash(),
             token: Secret::generate().map_err(io::Error::other)?.expose_encoded().to_string(),
             key: signing_key.serialize_pem(),
@@ -69,7 +73,8 @@ impl LanCredentials {
             self.address = address;
         }
         // 自动端口重启时仍优先沿用上次端口，避免每次恢复都改变手机保存的端点。
-        if port != 0 {
+        self.automatic_port = port == 0;
+        if !self.automatic_port {
             self.port = port;
         }
         Ok(())
```

**File**: `pebrel_app/src/mobile_connection.rs` (modified, +171/-108)
```diff
@@ -18,6 +18,7 @@ mod preferences;
 mod recovery;
 pub(crate) use endpoint::runtime::Status;
 pub(crate) use endpoint::{DeviceSummary, PairingRequest, Route as Mode};
+use preferences::Configuration;
 pub(crate) use preferences::Preferences;
 pub(crate) use preview::network::{LanAddress, addresses};
 pub(crate) use recovery::available_address;
@@ -32,6 +33,13 @@ pub(crate) enum Failure {
     Cancelled,
 }
 
+fn classify_lan_start(error: io::Error) -> Failure {
+    match error.kind() {
+        io::ErrorKind::PermissionDenied => Failure::Port,
+        _ => classify(error),
+    }
+}
+
 fn classify(error: io::Error) -> Failure {
     match error.kind() {
         io::ErrorKind::AddrInUse => Failure::Port,
@@ -74,6 +82,11 @@ struct Active {
     enabled: Arc<AtomicBool>,
 }
 
+struct Candidate {
+    activate: Box<dyn FnOnce() -> endpoint::Handle>,
+    enabled: Arc<AtomicBool>,
+}
+
 impl Drop for Active {
     fn drop(&mut self) {
         self.enabled.store(false, Ordering::Release);
@@ -84,11 +97,48 @@ impl Drop for Active {
 #[derive(Default)]
 struct Manager {
     initialized: bool,
-    configuration: preferences::Configuration,
+    configuration: Configuration,
     lan: Option<Active>,
     relay: Option<Active>,
 }
 
+impl Manager {
+    fn slot(&mut self, mode: Mode) -> &mut Option<Active> {
+        match mode {
+            Mode::Lan => &mut self.lan,
+            Mode::Relay => &mut self.relay,
+        }
+    }
+
+    fn publish(
+        &mut self,
+        configuration: Configuration,
+        candidates: Vec<(Mode, Candidate)>,
+        lan_available: bool,
+    ) {
+        for mode in [Mode::Lan, Mode::Relay] {
+            let slot = self.slot(mode);
+            if !route_enabled(&configuration.preferences, mode)
+                || (mode == Mode::Lan && !lan_available)
+                || slot.as_ref().is_some_and(|a| a.identity != route_identity(&configuration, mode))
+            {
+                slot.take();
+            }
+        }
+        NOTIFICATIONS.store(configuration.preferences.notifications, Ordering::Release);
+        self.configuration = configuration;
+        for (mode, candidate) in candidates {
+            let active = Active {
+                handle: Arc::new((candidate.activate)()),
+                identity: route_identity(&self.configuration, mode),
+                enabled: candidate.enabled,
+            };
+            active.enabled.store(true, Ordering::Release);
+            *self.slot(mode) = Some(active);
+        }
+    }
+}
+
 fn manager() -> &'static Mutex<Manager> {
     static MANAGER: OnceLock<Mutex<Manager>> = OnceLock::new();
     MANAGER.get_or_init(|| Mutex::new(Manager::default()))
@@ -144,7 +194,7 @@ fn initialize() -> Result<(), Failure> {
     if manager().lock().map_err(|_| Failure::Connection)?.initialized {
         return Ok(());
     }
-    let configuration = preferences::Configuration::load()?;
+    let configuration = Configuration::load()?;
     let mut manager = manager().lock().map_err(|_| Failure::Connection)?;
     if !manager.initialized {
         NOTIFICATIONS.store(configuration.preferences.notifications, Ordering::Release);
@@ -258,7 +308,7 @@ fn route_enabled(preferences: &Preferences, mode: Mode) -> bool {
         }
 }
 
-fn route_identity(configuration: &preferences::Configuration, mode: Mode) -> String {
+fn route_identity(configuration: &Configuration, mode: Mode) -> String {
     match mode {
         Mode::Lan => {
             format!("{:?}:{}", configuration.preferences.address, configuration.preferences.port)
@@ -273,69 +323,62 @@ fn route_identity(configuration: &preferences::Configuration, mode: Mode) -> Str
     }
 }
 
-fn start_route(
-    mode: Mode,
-    configuration: &mut preferences::Configuration,
-) -> Result<Active, Failure> {
+fn prepare_lan(
+    configuration: &mut Configuration,
+    address: IpAddr,
+    host: Arc<Mutex<HostState>>,
+    persist: endpoint::PersistHost,
+) -> Result<Candidate, Failure> {
     let preferences = &configuration.preferences;
-    let host = host()?;
-    let scope = Arc::new(AtomicBool::new(false));
-    let runtime = runtime()?;
-    let handle = match mode {
-        Mode::Lan => {
-            let address = preferences
-                .address
-                .filter(|v| preview::network::usable(*v))
-                .ok_or(Failure::Address)?;
-            let stored = configuration
-                .lan
-                .as_ref()
-                .map(|bytes| {
-                    LanCredentials::parse(bytes.as_bytes()).map_err(|_| Failure::Credentials)
-                })
-                .transpose()?;
-            let mut credentials = match stored {
-                Some(mut credentials) => {
-                    credentials.relocate(address, preferences.port).map_err(classify)?;
-                    credentials
-                },
-                None => LanCredentials::generate(address, preferences.port).map_err(classify)?,
-            };
-   
```

**File**: `pebrel_app/src/mobile_connection/recovery.rs` (modified, +159/-0)
```diff
@@ -108,11 +108,170 @@ pub(super) fn start() {
 #[cfg(test)]
 mod tests {
     use super::*;
+    use std::{cell::Cell, net::TcpListener};
 
     fn address(value: &str) -> LanAddress {
         LanAddress { address: value.parse().unwrap(), name: "fixture".into(), preferred: true }
     }
 
+    fn loopback_lan(
+        configuration: &mut Configuration,
+        host: &Arc<Mutex<HostState>>,
+    ) -> Result<Candidate, Failure> {
+        let address = configuration.preferences.address.unwrap();
+        assert!(address.is_loopback());
+        prepare_lan(configuration, address, host.clone(), Arc::new(|_| Ok(())))
+    }
+
+    fn active_lan() -> (Mutex<Manager>, Arc<Mutex<HostState>>) {
+        let host = Arc::new(Mutex::new(HostState::generate().unwrap()));
+        let mut configuration = Configuration::default();
+        configuration.preferences.enabled = true;
+        configuration.preferences.address = Some("127.0.0.1".parse().unwrap());
+        let candidate = loopback_lan(&mut configuration, &host).unwrap();
+        let mut state = Manager::default();
+        state.publish(configuration, vec![(Mode::Lan, candidate)], true);
+        (Mutex::new(state), host)
+    }
+
+    fn credentials(configuration: &Configuration) -> LanCredentials {
+        LanCredentials::parse(configuration.lan.as_ref().unwrap().as_bytes()).unwrap()
+    }
+
+    fn occupy_after_shutdown(status: &Mutex<Status>, original: &LanCredentials) -> TcpListener {
+        runtime().unwrap().block_on(async {
+            tokio::time::timeout(Duration::from_secs(3), async {
+                while *status.lock().unwrap() != Status::Stopped {
+                    tokio::task::yield_now().await;
+                }
+            })
+            .await
+            .unwrap();
+        });
+        TcpListener::bind((original.address, original.port)).unwrap()
+    }
+
+    #[test]
+    fn failed_fixed_port_edit_saves_the_actual_automatic_rollback_endpoint() {
+        let (manager, host) = active_lan();
+        let previous = manager.lock().unwrap().configuration.clone();
+        let original = credentials(&previous);
+        let status = manager.lock().unwrap().lan.as_ref().unwrap().handle.status.clone();
+        let mut edit = previous.clone();
+        edit.preferences.port = original.port;
+        let mut occupied = None;
+        let mut saved = Vec::new();
+        let result = transact(
+            &manager,
+            edit,
+            Some(Mode::Lan),
+            true,
+            || Ok(()),
+            |mode, configuration| {
+                assert_eq!(mode, Mode::Lan);
+                if occupied.is_none() {
+                    // Take the port between displacement and the attempted fixed bind.
+                    occupied = Some(occupy_after_shutdown(&status, &original));
+                }
+                loopback_lan(configuration, &host)
+            },
+            |configuration| {
+                assert!(manager.lock().unwrap().lan.is_none());
+                saved.push(serde_json::to_vec(configuration).unwrap());
+                Ok(())
+            },
+        );
+        assert_eq!(result, Err(Failure::Port));
+        assert_eq!(saved.len(), 1);
+        let persisted: Configuration = serde_json::from_slice(&saved[0]).unwrap();
+        let mut restored = credentials(&persisted);
+        assert_eq!(persisted.preferences, previous.preferences);
+        assert_eq!(persisted.preferences.port, 0);
+        assert_ne!(restored.port, original.port);
+        assert_ne!(restored.port, 0);
+        let state = manager.lock().unwrap();
+        assert!(serde_json::to_vec(&state.configuration).unwrap() == saved[0]);
+        let active = state.lan.as_ref().unwrap();
+        assert!(active.enabled.load(Ordering::Acquire));
+        assert_eq!(
+            active.handle.address(),
+            format!("wss://{}:{}", original.address, restored.port)
+        );
+        restored.port = original.port;
+        assert!(restored.encode().unwrap() == original.encode().unwrap());
+    }
+
+    #[test]
+    fn failed_writes_drop_unsaved_lan_candidates_and_keep_the_saved_configuration() {
+        let (manager, host) = active_lan();
+        let previous = manager.lock().unwrap().configuration.clone();
+        let original = credentials(&previous);
+        let handle = manager.lock().unwrap().lan.as_ref().unwrap().handle.clone();
+        handle.shutdown.cancel();
+        let _occupied = occupy_after_shutdown(&handle.status, &original);
+        let mut edit = previous.clone();
+        edit.preferences.default_input = true;
+        let mut writes = 0;
+        let result = transact(
+            &manager,
+            edit,
+            Some(Mode::Lan),
+            true,
+            || Ok(()),
+            |_, configuration| loopback_lan(configuration, &host),
+            |configuration| {
+                assert_eq!(configuration.preferences.default_input, writes == 0);
+                assert_ne!(cr
```

---

### Incident Patch 3: `a623d1b2` (2026-12-28)
**Commit Message**: Merge pull request #1332 from Kuddev/fix/legacy-partial-split-restore

fix(legacy): preserve focus and conversation ownership when a split fails to reopen

**File**: `architecture/notes/pebrel_app/window_context/2026-12-22-partial-split-restore.md` (added, +54/-0)
```diff
@@ -0,0 +1,54 @@
+# Keep saved leaf identity when a legacy split fails to reopen
+
+## Status
+
+Implemented for review in the legacy window adapter, not the GPUI startup path.
+
+## Context
+
+A saved tab names its focused pane by depth-first leaf index. Each leaf may
+also own an independent conversation. A failed secondary shell launch collapses
+its parent split, so surviving live leaves no longer have the saved indices.
+
+## Evidence
+
+For saved leaves A, B and C, failing to start B yielded live leaves A and C.
+Zipping the two traversals sent B's resume command to C, even if C had no ID.
+Looking up saved index 2 in the live tree also focused A instead of C.
+
+## Decision
+
+The [legacy snapshot adapter](../../../../pebrel_app/src/window_context/session_snapshot.rs)
+records one slot at each spawn attempt, before collapsing the tree. Use that
+same slot for focus and for the optional conversation. A failed target gets no
+command. Missing pane focus falls back to the first pane. Record the selected
+tab at append time too: a skipped tab must not shift focus onto a later one.
+SSH owns the first pane's input, while a profile command can own every split
+through `spawn_pane_for_profile`. Never submit a resume command to those panes.
+
+## Rejected alternatives
+
+A working directory is not an identity: sibling panes may intentionally share
+one. Inserting dummy terminals to preserve indices would add unwanted panes.
+
+## Consequences
+
+The mapping borrows the snapshot only during restoration. It neither persists
+new data nor changes the default GPUI adapter or command construction.
+
+## Validation
+
+The adapter tests cover a failed middle split, identical directories, missing
+conversation IDs, plain panes, inherited profile commands, SSH seed exclusion,
+and missing or out-of-range focus. A synthetic
+four-leaf replay varied spawn failures, agent presence, focus and resume mode.
+This does not establish the cause of a shared-background identity mismatch.
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+The legacy adapter is retired or snapshots acquire stable, independently
+restorable pane identifiers.
```

**File**: `pebrel_app/src/display/mod.rs` (modified, +1/-1)
```diff
@@ -5625,7 +5625,7 @@ impl Display {
         self.nebula_window_opacity = 1.0;
         self.nebula_background = None;
         self.nebula_background_image = None;
-        self.nebula_background_image_opacity = nebula_settings::DEFAULT_BACKGROUND_IMAGE_OPACITY;
+        self.nebula_background_image_opacity = pebrel_settings::DEFAULT_BACKGROUND_IMAGE_OPACITY;
         self.nebula_background_image_fit = BackgroundImageFit::default();
         self.nebula_background_image_alignment = BackgroundImageAlignment::default();
         self.nebula_background_image_cover_chrome = false;
```

**File**: `pebrel_app/src/display/settings.rs` (modified, +1/-1)
```diff
@@ -861,7 +861,7 @@ pub(super) fn nebula_settings_load(config: &UiConfig) -> NebulaRuntimeSettings {
         opacity: config.window_opacity(),
         background: None,
         background_image: None,
-        background_image_opacity: nebula_settings::DEFAULT_BACKGROUND_IMAGE_OPACITY,
+        background_image_opacity: pebrel_settings::DEFAULT_BACKGROUND_IMAGE_OPACITY,
         background_image_fit: BackgroundImageFit::default(),
         background_image_alignment: BackgroundImageAlignment::default(),
         background_image_cover_chrome: false,
```

**File**: `pebrel_app/src/event.rs` (modified, +13/-14)
```diff
@@ -2807,26 +2807,16 @@ impl input::Processor<EventProxy, ActionContext<'_, Notifier, EventProxy>> {
                     *self.ctx.dirty = true;
                 },
                 EventType::Terminal(event) => match event {
-                    // OSC 9;4：程序自报任务进度。旧壳一个窗口只投一次，不像
-                    // GPUI 壳那样先判「这个 pane 是不是正被看着」——旧壳的多
-                    // pane 场景里最后一次更新赢，读数不完美但不会互相打断。
+                    // Legacy has a single taskbar indicator shared by all panes.
                     TerminalEvent::Progress { state, value } => {
                         let progress = crate::taskbar::TaskProgress::from_osc(state, value);
                         if let Some(hwnd) = self.ctx.display.window.native_window_handle_id() {
                             crate::taskbar::apply(hwnd as isize, progress);
                         }
                     },
                     TerminalEvent::Title(title) => {
-                        // Nebula encodes cwd/branch in a `NEBULA|cwd|branch` title
-                        // for the glass powerline instead of the window title. A
-                        // remote `nebula ssh` shell appends a 4th `program` field
-                        // (`NEBULA|cwd|branch|program`): the local screen-scrape
-                        // that normally feeds `running_program` can't see through
-                        // the SSH pipe, so the remote reports the program identity
-                        // here instead — empty at the prompt, the command name
-                        // while one runs. A local shell sends only 3 fields, so
-                        // the 4th is absent and `running_program` is left to the
-                        // existing OSC-133;C/last_committed path untouched.
+                        // A remote shell's optional fourth field reports its foreground
+                        // program. A local title leaves OSC 133 in charge instead.
                         if let Some(rest) = pebrel_terminal::event::shell_title_payload(&title) {
                             let mut parts = rest.splitn(3, '|');
                             let cwd = parts.next().unwrap_or("").to_owned();
@@ -3033,7 +3023,16 @@ impl input::Processor<EventProxy, ActionContext<'_, Notifier, EventProxy>> {
                             );
                         }
                     },
-                    TerminalEvent::AiHookEnvelope(_) | TerminalEvent::ProgramStatusChanged => (),
+                    TerminalEvent::ZmodemCancelled(_) => {
+                        let language = self.ctx.display.ui_language();
+                        let text = language.text(crate::i18n::Message::TerminalZmodemCancelled);
+                        self.ctx.display.push_toast(text, ToastKind::Warning);
+                        *self.ctx.dirty = true;
+                    },
+                    // Only the GPUI renderer manages weak graphics resources.
+                    TerminalEvent::KittyImage { .. }
+                    | TerminalEvent::AiHookEnvelope(_)
+                    | TerminalEvent::ProgramStatusChanged => (),
                     TerminalEvent::Bell => {
                         if self.ctx.nebula_state.agent_activity.hook_seen() {
                             return;
```

**File**: `pebrel_app/src/input/keyboard.rs` (modified, +5/-4)
```diff
@@ -1213,11 +1213,12 @@ impl<T: EventListener, A: ActionContext<T>> Processor<T, A> {
         let build_key_sequence = Self::should_build_sequence(&key, text, mode, mods);
         let is_modifier_key = Self::is_modifier_key(&key);
 
-        let newline = key.logical_key == Key::Named(NamedKey::Enter)
+        let bytes = if key.logical_key == Key::Named(NamedKey::Enter)
             && mods == ModifiersState::SHIFT
-            && terminal_input::shift_enter_as_lf(self.ctx.nebula_running_program(), mode);
-        let bytes = if newline {
-            b"\n".to_vec()
+            && let Some(sequence) =
+                terminal_input::shift_enter_compatibility(self.ctx.nebula_running_program(), mode)
+        {
+            sequence.to_vec()
         } else if build_key_sequence {
             terminal_input::build_sequence(&terminal_input::KeyInput::from(&key), mods, mode)
         } else {
```

**File**: `pebrel_app/src/session.rs` (modified, +2/-2)
```diff
@@ -251,8 +251,8 @@ impl LayoutSession {
         }
     }
 
-    /// Depth-first leaves — the SAME order `rebuild_layout` spawns panes in,
-    /// so index i here pairs with the i-th live leaf after a restore.
+    /// Saved depth-first order, including leaves that might fail to spawn.
+    /// A partially restored live tree can have different leaf indices.
     pub fn leaves(&self) -> Vec<&LayoutSession> {
         fn walk<'tree>(node: &'tree LayoutSession, out: &mut Vec<&'tree LayoutSession>) {
             match node {
```

**File**: `pebrel_app/src/window_context.rs` (modified, +34/-54)
```diff
@@ -1500,17 +1500,19 @@ impl WindowContext {
     /// the seed is dismantled unless the CLI pinned its working directory.
     fn restore_session_tabs(&mut self, session: &session::Session, keep_seed: bool) {
         let first_new = self.tabs.len();
-        for tab in &session.tabs {
-            self.append_session_tab(tab);
+        let mut focused = None;
+        for (saved_index, tab) in session.tabs.iter().enumerate() {
+            if self.append_session_tab(tab) && saved_index == session.active_tab {
+                // Record the actual tab before any later successful append takes focus.
+                focused = Some(self.active_tab);
+            }
         }
-        let restored = self.tabs.len() - first_new;
-        if restored == 0 {
+        if self.tabs.len() == first_new {
             // Every spawn failed: keep the seed rather than an empty window.
             return;
         }
-        // Guarded: a failed spawn above leaves fewer tabs than were saved.
-        if session.active_tab < restored {
-            self.active_tab = first_new + session.active_tab;
+        if let Some(index) = focused {
+            self.active_tab = index;
         }
         if !keep_seed {
             // The seed is a plain single-pane tab at index 0 that never saw
@@ -1532,40 +1534,23 @@ impl WindowContext {
         self.dirty = true;
     }
 
-    /// 冷恢复接续 AI 对话（T1-2）：把保存的叶子与重建后的活动布局按同一
-    /// DFS 序配对，给记录了前台对话的 pane 敲入 resume 命令。
+    /// 冷恢复接续 AI 对话（T1-2）：只给成功重建的叶子发送自己的恢复命令。
     ///
-    /// 注入走 ConPTY 输入队列（fastfetch intro 同款机制）：字节安静排队，
-    /// shell 就绪后读到第一行输入才执行，不需要等提示符出现。首叶继承 tab
-    /// 的 launch 身份，只有确定它是裸 shell（Default / Shell）才注入——
-    /// Profile 可能直接启动任意程序（甚至就是 claude，命令会变成发给新
-    /// 对话的假消息），SSH 连接期还有密码/口令交互，字节会落进错误的
-    /// 输入框；其余叶子由 `rebuild_layout` 统一以默认 shell 重建，安全。
-    fn resume_agent_sessions(&mut self, tab: &session::TabSession) {
+    /// 恢复命令经 PTY 输入队列发往已经确认是普通 shell 的窗格。Profile
+    /// 命令可以接管所有分屏的输入，SSH 首窗格则可能仍在等待认证。
+    fn resume_agent_sessions(
+        &self,
+        launch: &session::LaunchSession,
+        seed: PaneId,
+        targets: session_snapshot::RestoredPanes<'_>,
+    ) {
         if !self.display.nebula_resume_ai {
             return;
         }
-        let Some(saved) = tab.layout.as_ref() else { return };
-        let mut live = Vec::new();
-        self.tabs[self.active_tab].layout.leaves(&mut live);
-        let launch = tab.launch.as_ref().unwrap_or(&session::LaunchSession::Default);
-        let seed_is_plain_shell = matches!(
-            launch,
-            session::LaunchSession::Default | session::LaunchSession::Shell { .. }
-        );
-        // 某个叶子 spawn 失败时 rebuild_layout 会折叠父节点，后续配对右移
-        // 错位——zip 在较短一侧截止。错位注入最多把 resume 敲进错的兄弟
-        // pane，claude/codex 自己会报「找不到会话」，不会破坏任何数据。
-        for (index, (leaf, pane_id)) in saved.leaves().iter().zip(live).enumerate() {
-            let session::LayoutSession::Pane { agent: Some(agent), .. } = leaf else {
-                continue;
-            };
-            if index == 0 && !seed_is_plain_shell {
-                continue;
-            }
+        let restored = &self.tabs[self.active_tab].launch;
+        for (pane_id, agent) in targets.into_agents(launch, restored, seed) {
             let Some(command) = agent.resume_command() else { continue };
-            let Some(i) = self.pane_index(pane_id) else { continue };
-            let pane = &mut self.panes[i];
+            let Some(pane) = self.pane(pane_id) else { continue };
             pane.notifier.notify(command.into_bytes());
             pane.notifier.notify(vec![b'\r']);
         }
@@ -1602,28 +1587,23 @@ impl WindowContext {
         true
     }
 
-    /// Materialize a saved split tree. `seed` is the already-spawned first
-    /// pane, adopted by the depth-first first leaf; every other leaf spawns a
-    /// default shell in its saved cwd — matching live behaviour, where only a
-    /// tab's first pane carries the launch identity. A leaf whose spawn fails
-    /// collapses its parent to the surviving side, so a partially failed
-    /// restore still yields a working tab.
-    fn rebuild_layout(
-        &mut self,
-        node: &session::LayoutSession,
-        seed: &mut Option<PaneId>,
+    /// Materialize a saved split tree. The caller adopts the already-spawned
+    /// first pane and starts each remaining pane in its saved cwd.
+    /// A failed spawn collapses the split, but not its saved focus slot.
+    fn rebuild_layout<'a>(
+        node: &'a session::LayoutSession,
+        targets: &mut session_snapshot::RestoredPanes<'a>,
+        spawn: &mut impl FnMut(&str) -> Option<PaneId>,
     ) -> Option<Layout> {
         match node {
-            session::LayoutSession::Pane { cwd, .. } => {
-                if let Some(id) = seed.take() {
-                    return Some(Layout::Leaf(id));
-                }
-                let cwd = session::valid_dir(cwd).or_else(|| self.display.startup_directory());

```

**File**: `pebrel_app/src/window_context/session_snapshot.rs` (modified, +235/-7)
```diff
@@ -2,6 +2,65 @@
 
 use super::*;
 
+/// Keep one slot per saved leaf, including failed spawns and panes without an agent.
+/// A collapsed split must not renumber either saved focus or conversation ownership.
+#[derive(Default)]
+pub(super) struct RestoredPanes<'a> {
+    slots: Vec<RestoredPane<'a>>,
+}
+
+struct RestoredPane<'a> {
+    id: Option<PaneId>,
+    agent: Option<&'a session::AgentSession>,
+    launch: Option<&'a session::LaunchSession>,
+}
+
+impl<'a> RestoredPanes<'a> {
+    pub(super) fn record(
+        &mut self,
+        id: Option<PaneId>,
+        agent: Option<&'a session::AgentSession>,
+        launch: Option<&'a session::LaunchSession>,
+    ) {
+        self.slots.push(RestoredPane { id, agent, launch });
+    }
+
+    fn focused(&self, index: usize, fallback: PaneId) -> PaneId {
+        self.slots.get(index).and_then(|slot| slot.id).unwrap_or(fallback)
+    }
+
+    pub(super) fn into_agents(
+        self,
+        saved_tab: &session::LaunchSession,
+        restored: &TabLaunch,
+        seed: PaneId,
+    ) -> impl Iterator<Item = (PaneId, &'a session::AgentSession)> {
+        use session::LaunchSession;
+
+        self.slots.into_iter().filter_map(move |slot| {
+            let (id, agent) = slot.id.zip(slot.agent)?;
+            let default_shell = matches!(slot.launch, None | Some(LaunchSession::Default));
+            let compatible = match (id == seed, restored) {
+                // spawn_pane_for_profile uses a default shell for these secondary panes.
+                (false, TabLaunch::Default | TabLaunch::Shell { .. } | TabLaunch::Ssh(_)) => {
+                    default_shell
+                },
+                // A failed profile or explicit shell leaves the seed in a different environment.
+                (true, TabLaunch::Default) => {
+                    matches!(saved_tab, LaunchSession::Default) && default_shell
+                },
+                (true, TabLaunch::Shell { shell, .. }) => matches!(
+                    slot.launch.unwrap_or(saved_tab),
+                    LaunchSession::Shell { program, args, .. }
+                        if shell.program() == program.as_str() && shell.args() == args.as_slice()
+                ),
+                _ => false,
+            };
+            compatible.then_some((id, agent))
+        })
+    }
+}
+
 impl WindowContext {
     /// Append one saved tab: spawn its first pane per launch identity, rebuild
     /// its split tree, and re-apply name/color/focus. Returns `false` when the
@@ -51,15 +110,21 @@ impl WindowContext {
         // The new tab is active now. Grow the saved split tree around its
         // first pane, then re-apply the saved presentation.
         let first_pane = self.tabs[self.active_tab].active_pane;
-        if let Some(saved) = tab.layout.as_ref().filter(|layout| layout.pane_count() > 1) {
+        let mut targets = RestoredPanes::default();
+        if let Some(saved) = &tab.layout {
             let mut seed = Some(first_pane);
-            if let Some(built) = self.rebuild_layout(saved, &mut seed) {
+            let mut spawn = |cwd: &str| {
+                seed.take().or_else(|| {
+                    let cwd = session::valid_dir(cwd).or_else(|| self.display.startup_directory());
+                    self.spawn_pane_for_profile(cwd, self.display.size_info)
+                })
+            };
+            if let Some(built) = Self::rebuild_layout(saved, &mut targets, &mut spawn)
+                && matches!(saved, session::LayoutSession::Split { .. })
+            {
                 let entry = &mut self.tabs[self.active_tab];
                 entry.layout = built;
-                let mut leaves = Vec::new();
-                entry.layout.leaves(&mut leaves);
-                entry.active_pane =
-                    leaves.get(tab.active_pane).or(leaves.first()).copied().unwrap_or(first_pane);
+                entry.active_pane = targets.focused(tab.active_pane, first_pane);
                 self.resize_active_layout();
             }
         }
@@ -70,7 +135,7 @@ impl WindowContext {
             entry.custom_name = tab.custom_name.clone();
         }
         entry.custom_color = tab.color;
-        self.resume_agent_sessions(tab);
+        self.resume_agent_sessions(launch, first_pane, targets);
         true
     }
 
@@ -210,3 +275,166 @@ impl WindowContext {
         }
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use session::LaunchSession;
+
+    fn codex(id: Option<&str>) -> session::AgentSession {
+        session::AgentSession {
+            source: "codex".into(),
+            session_id: id.map(str::to_owned),
+            session_file: None,
+            launch_options: None,
+            codex_profile: None,
+            permission_mode: None,
+        }
+    }
+
+    fn split(
+        first: session::LayoutSession,
+        second: session::LayoutSession,
+    ) -> session::LayoutSession {
+        session::LayoutSession::Split {
+            axi
```

#### Recent Merged Pull Requests:
- **PR #1414** (2026-12-28): feat(packaging): provide a verified x86_64 Fedora RPM alongside the Linux packages (@Kuddev)
- **PR #1413** (2026-12-28): fix(mobile): recover cached automatic LAN ports without changing fixed preferences (@Kuddev)
- **PR #1412** (2026-12-28): Integrate #1398: isolate one-shot tab launches and preserve the local spawner (@Kuddev)
- **PR #1411** (2026-12-28): fix(workspace): keep viewed agent completions cleared across tab switches (#1347) (@Kuddev)
- **PR #1410** (2026-12-28): fix(workspace): stop terminal scroll tails moving sidebar tabs and reduce wheel sensitivity (@Kuddev)
- **PR #1408** (2026-12-28): Record Pebrel 2.7.2 and verified public asset checksums (@Kuddev)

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

## X. pty): preserve normal Linux hangup during preview drain and check slave size

**RULE**:
When implementing operations in `pebrel_terminal/src/event_loop.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `da579af2`: pty): preserve normal Linux hangup during preview drain and check slave size. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `pebrel_terminal/src/event_loop.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                            // The slave can close between a PTY commit and
                            // its queued preview. Wait for the normal exit
                            // event, just like the ordinary readable path.
                            #[cfg(target_os = "linux")]
                            Err(err) if err.raw_os_error() == Some(libc::EIO) => {
                                state.pending_resize = None;
                                resume_mouse = false;
                                break None;
                            },
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `da579af2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
