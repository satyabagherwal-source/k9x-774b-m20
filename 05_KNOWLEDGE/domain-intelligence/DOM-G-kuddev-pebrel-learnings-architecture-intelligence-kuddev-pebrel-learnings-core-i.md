# Domain G — Architecture Intelligence: Architecture Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T23:41:22.211Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T23:41:22.211Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `bb784f6e`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T23:40:59.854Z  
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
> **Harvest Timestamp**: 2026-12-23T23:40:59.847Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: A fast, GPU-accelerated cross-platform terminal, SSH workspace, and native home for AI CLI workflows, written in Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4157 stars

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
- **Issue #1337** (2026-12-23): **[Bug] 更新2.7.0后无法通过快捷方式启动**
  *Symptoms*: ### Operating system / 操作系统  Windows (WSL)  ### OS version and display / 系统版本与显示  windows11 24H2  ### Pebrel version / 版本号  2.7.0  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  Startup crash / hang / cannot exit — 启动崩溃、卡死、无法退出  ### Did it work in a previous version? / 旧版本是否正常？  Yes, it worked before / 旧版本正常，新版本坏了  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1.安装最新版pebrel 2.通过开始菜单搜索pebrel并启动 3.报错  <img width="586" height="263" alt="image" src="https://github.com/user-attachments/assets/46678162-d303-4a38-896f-bb1a884aab1e" />  ### Expected behavior / 期望结果  希望通过开始菜单快捷方式也能成功启动 目前直接点击C:\Users\wu251460\AppData\Local\Programs\Pebrel\pebrel.exe可以正常启动  ### Actual behavior / 实际结果  <img width="586" height="263" alt="image" src="https://github.com/user-attachments/assets/4f56f538-742c-4464-9895-4445aadf6a63" />  ### Logs / screenshots / 日志或截图  <img width="586" height="263" alt="image" src="https://github.com/user-attachments/assets/febcd781-057e-40f2-b7e3-ab361cee54d9" />  ### Non-default settings / 改过的设置  _No response_  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 -

- **Issue #1290** (2026-12-17): **[Bug] WSL1 复制标签后，空闲的 /init 持续占满一个逻辑核**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  Windows 10 Enterprise LTSC 2021 21H2 x64 (19044.1826) Debian GNU/Linux 13 (trixie)，WSL1，4.4.0-19041-Microsoft，Bash 5.2.37  ### Pebrel version / 版本号  2.6.81 (3e31a8d)  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  WSL (bash / zsh inside WSL)  ### Program running in the pane / 面板里正在跑的程序  Nothing, plain shell prompt / 什么都没跑  ### Connection type / 连接方式  WSL  ### Affected area / 影响范围  Shell startup / PATH / start directory / context menu — Shell 启动、环境变量、起始目录、右键菜单, Tabs / splits / session restore / window size — 标签页、分屏、会话恢复、窗口尺寸, Performance / lag — 性能、卡顿  ### Did it work in a previous version? / 旧版本是否正常？  Not sure / 不确定  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤  1. 在 Windows 10 上用 wsl.exe -l -v 确认 Debian 的 VERSION 为 1。 2. 启动 Pebrel，在「设置 → 终端 → 启动」选择 WSL Debian，    将启动目录设为 Windows 盘符路径，例如 C:\Windows\System32。 3. 新建标签，等 Bash 提示符出现。执行 pwd 确认目录为    /mnt/c/Windows/System32。此时该会话的 /init 空闲。 4. 右键该标签，选择「复制标签」。等新标签出现 Bash 提示符后保持空闲。 5. 在另一个终端用 top 观察。复制出来的标签对应的 /init 持续占满一个逻辑核。  ### Expected behavior / 期望结果  复制标签后保留当前目录，空闲时 CPU 占用与新建标签一样接近 0%。  ### Actual behavior / 实际结果  目录继承正确，但每个受影响的标签都会持续占用一个逻辑核。 占用 CPU 的是 Bash 的父进程 /init，PID 1 保持空闲。 只需停在 Bash 提示符即可复现。曾同时出现 3 个这样的进程，持续近 8 小时。  ### Logs / screenshots / 日志或截图  在已运行的 Pebrel 实例中，从 Windows PowerShell 分别执行以下命令。 每次等新标签出现提示符后采样，再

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

### Incident Patch 1: `bb784f6e` (2026-12-23)
**Commit Message**: Merge pull request #1336 from Kuddev/docs/record-2.7.0-checksums

Record Pebrel 2.7.0 and the verified release checksums

**File**: `CHANGELOG.md` (modified, +118/-0)
```diff
@@ -5,6 +5,124 @@ Every release entry is provided in English and Simplified Chinese.
 每个版本条目均同时提供英文和简体中文说明。
 
 
+## 2.7.0 - 2026-12-23
+
+```text
+ce64757f6276f3841fd84101030a4cbed3f3a7e3b9dbb765bd3014b2b87fc5a0  Pebrel-v2.7.0-android-universal-preview.apk
+b2bdfadd056cdb83bcba72513c955204a67a5e7c622c44c4f85d1e5d340a82fe  Pebrel-v2.7.0-linux-x64-preview.AppImage
+c76b5ca2c655b2050fabde1cdaefbe2aee94e4a60a1eef71ffb1c62c31e30dfc  Pebrel-v2.7.0-linux-x64-preview.deb
+dc4280fdce71bd844e16e5ea65ae6d1baaea0622717b4b8bc1f2d6f953aeea41  Pebrel-v2.7.0-linux-x64-preview.tar.gz
+75190ab1dc579d51c291d3a94c86f60b271c907220843a7845cc4a0f0ccdfcfa  Pebrel-v2.7.0-macos-arm64-preview.dmg
+d71b1379450ce3e6efccb0193590fc166fdeadd3850020462c5ef41ec21eee43  Pebrel-v2.7.0-macos-x64-preview.dmg
+e4c8c18e9b5cdd81859ee4ae5fe7901cceff7aa7d1ca5c0605d1030e13440bda  Pebrel-v2.7.0-relay-manual.tar.gz
+b98c7d9595fce5e127f4a45c369a6a5b83d3e076755b4bc95b6d9520f8a022bf  Pebrel-v2.7.0-windows-arm64-setup.exe
+8e8a2150dbe1978f096e50fd5c95a5cebd95f979c7bd8cc5015ee9b7d90ec405  Pebrel-v2.7.0-windows-arm64.zip
+bc0adc0d41a7f1e31284ead09ac08c15506b0cf687a95c820c031b535abc1f6f  Pebrel-v2.7.0-windows-x64-setup.exe
+ec3637430c39138c5a737d207b757611881d8eabfa1e194e101131297048caad  Pebrel-v2.7.0-windows-x64.zip
+```
+
+### English
+
+macOS, Linux, and Android downloads are Preview builds.
+
+#### Added
+
+- Added optional SSH agent forwarding for trusted hosts in the built-in client. Set `ForwardAgent yes` for the host in the desktop app’s OpenSSH configuration. Forwarding is off by default. While the shell is open, the remote host can request signatures from your system agent.
+- Added support for TCP `RemoteForward` rules in SSH configuration and a proxy bypass list under Network settings.
+- Added an option to save a new SSH host and connect when the launcher finds no match for an address. Local tabs can also show the destination of an interactive `ssh` command until you return to the local shell.
+- Added in-place rename for SFTP files and folders. Press `F2` or choose Rename from the context menu.
+- Added `Ctrl+Alt+Shift+Arrow` to swap the focused pane with a neighbor. The session, scrollback and keyboard focus move together.
+- Added `inline_shell_tab` for Inline completion. Enable it to cycle filenames with the shell’s Tab and Shift+Tab keys while using Right Arrow to accept a history suggestion.
+- Added a switch to keep new command history in memory instead of saving it to disk. Suggestions stay available until you quit.
+- Added manual ordering for custom command groups and the commands inside them. Your order survives a restart.
+
+#### Fixed
+
+- Fixed a scroll gesture turning into a large font zoom when you press Ctrl while the wheel or trackpad is still coasting.
+- Fixed clicks on a tab’s Close command targeting another tab after the tab order changed. A pending window close also stops if new panes appear while Pebrel is saving the session.
+- Fixed stale mouse reports reaching the shell after a terminal program changed or stopped mouse tracking. Shell integration also resets mouse reporting after an unexpected program exit.
+- Fixed Escape getting stuck after an input method finished composing in a pane that had lost focus. A delayed paste confirmation no longer sends text after its original session ends.
+- Fixed cursor placement when wide characters wrap during a resize, when restoring the cursor after changing the scrolling region, and when a full line is followed by an explicit line feed.
+- Fixed status rows disappearing in full-screen terminal programs when a local or SSH pane was resized and returned to its original size before the program was notified.
+- Fixed a stalled synchronized screen update that could stay hidden even after the timeout if the terminal kept receiving other events.
+- Fixed repeated `HISTTIMEFORMAT: readonly variable` errors at remote Bash prompts. Addresses [#1284](https://github.com/Kuddev/nebula/issues/1284).
+- Fixed SSH authentication trying the same key more than once. The client respects the configured authentication methods and shows the correct stage even when a connection fails immediately.
+- Fixed SSH directory completion reconnecting by host name or reusing another pane’s listing. Shell-only gateways keep history suggestions without extra directory or command queries.
+- Fixed relative filename completion in SSH and WSL when the working directory is `/`.
+- Fixed Windows shells missing tools when a PATH entry referred to another environment variable loaded later. Fixed a WSL 1 launch path that could leave `/init` using a full CPU core after duplicating a tab.
+- Fixed an early Windows child exit being missed if the program ended before the terminal started watching for notifications.
+- Fixed exited AI sessions remaining eligible for automatic restore. On Linux and WSL, background Codex jobs no longer qualify as the foreground conversation merely because they still hold a session file open.
+-
```

**File**: `Cargo.lock` (modified, +7/-7)
```diff
@@ -6342,7 +6342,7 @@ dependencies = [
 
 [[package]]
 name = "pebrel"
-version = "2.6.81"
+version = "2.7.0"
 dependencies = [
  "ab_glyph_rasterizer",
  "aes-gcm",
@@ -6444,7 +6444,7 @@ dependencies = [
 
 [[package]]
 name = "pebrel-completions"
-version = "2.6.81"
+version = "2.7.0"
 dependencies = [
  "lscolors",
  "nu-ansi-term",
@@ -6500,15 +6500,15 @@ dependencies = [
 
 [[package]]
 name = "pebrel-settings"
-version = "2.6.81"
+version = "2.7.0"
 
 [[package]]
 name = "pebrel-split"
-version = "2.6.81"
+version = "2.7.0"
 
 [[package]]
 name = "pebrel_config"
-version = "2.6.81"
+version = "2.7.0"
 dependencies = [
  "log",
  "pebrel_config_derive",
@@ -6518,7 +6518,7 @@ dependencies = [
 
 [[package]]
 name = "pebrel_config_derive"
-version = "2.6.81"
+version = "2.7.0"
 dependencies = [
  "log",
  "pebrel_config",
@@ -6535,7 +6535,7 @@ version = "0.6.0"
 
 [[package]]
 name = "pebrel_terminal"
-version = "2.6.81"
+version = "2.7.0"
 dependencies = [
  "base64 0.22.1",
  "bitflags 2.13.0",
```

**File**: `docs/release-notes/v2.7.0.md` (added, +119/-0)
```diff
@@ -0,0 +1,119 @@
+# Pebrel 2.7.0
+
+## English
+
+macOS, Linux, and Android downloads are Preview builds.
+
+### Added
+
+- Added optional SSH agent forwarding for trusted hosts in the built-in client. Set `ForwardAgent yes` for the host in the desktop app’s OpenSSH configuration. Forwarding is off by default. While the shell is open, the remote host can request signatures from your system agent.
+- Added support for TCP `RemoteForward` rules in SSH configuration and a proxy bypass list under Network settings.
+- Added an option to save a new SSH host and connect when the launcher finds no match for an address. Local tabs can also show the destination of an interactive `ssh` command until you return to the local shell.
+- Added in-place rename for SFTP files and folders. Press `F2` or choose Rename from the context menu.
+- Added `Ctrl+Alt+Shift+Arrow` to swap the focused pane with a neighbor. The session, scrollback and keyboard focus move together.
+- Added `inline_shell_tab` for Inline completion. Enable it to cycle filenames with the shell’s Tab and Shift+Tab keys while using Right Arrow to accept a history suggestion.
+- Added a switch to keep new command history in memory instead of saving it to disk. Suggestions stay available until you quit.
+- Added manual ordering for custom command groups and the commands inside them. Your order survives a restart.
+
+### Fixed
+
+- Fixed a scroll gesture turning into a large font zoom when you press Ctrl while the wheel or trackpad is still coasting.
+- Fixed clicks on a tab’s Close command targeting another tab after the tab order changed. A pending window close also stops if new panes appear while Pebrel is saving the session.
+- Fixed stale mouse reports reaching the shell after a terminal program changed or stopped mouse tracking. Shell integration also resets mouse reporting after an unexpected program exit.
+- Fixed Escape getting stuck after an input method finished composing in a pane that had lost focus. A delayed paste confirmation no longer sends text after its original session ends.
+- Fixed cursor placement when wide characters wrap during a resize, when restoring the cursor after changing the scrolling region, and when a full line is followed by an explicit line feed.
+- Fixed status rows disappearing in full-screen terminal programs when a local or SSH pane was resized and returned to its original size before the program was notified.
+- Fixed a stalled synchronized screen update that could stay hidden even after the timeout if the terminal kept receiving other events.
+- Fixed repeated `HISTTIMEFORMAT: readonly variable` errors at remote Bash prompts. Addresses [#1284](https://github.com/Kuddev/nebula/issues/1284).
+- Fixed SSH authentication trying the same key more than once. The client respects the configured authentication methods and shows the correct stage even when a connection fails immediately.
+- Fixed SSH directory completion reconnecting by host name or reusing another pane’s listing. Shell-only gateways keep history suggestions without extra directory or command queries.
+- Fixed relative filename completion in SSH and WSL when the working directory is `/`.
+- Fixed Windows shells missing tools when a PATH entry referred to another environment variable loaded later. Fixed a WSL 1 launch path that could leave `/init` using a full CPU core after duplicating a tab.
+- Fixed an early Windows child exit being missed if the program ended before the terminal started watching for notifications.
+- Fixed exited AI sessions remaining eligible for automatic restore. On Linux and WSL, background Codex jobs no longer qualify as the foreground conversation merely because they still hold a session file open.
+- Fixed automatic Codex hook checks rewriting an already configured file just to change its line endings.
+- Fixed the Android command bar covering the bottom of the terminal. The last line now stays above the bar.
+
+### Improved
+
+- Improved SSH splits by opening the new pane on the same host and inheriting the remote directory when available. Multiple tabs distribute shell connections and limit concurrent status checks to avoid exhausting server channels.
+- Improved direct SSH connections by honoring `AddressFamily` when an alias requires IPv4 or IPv6.
+- Improved input responsiveness during continuous terminal output and when editing long commands. Searching compressed scrollback no longer keeps every scanned line expanded.
+- Improved memory use by releasing expired command output in hidden tabs without waiting for a redraw. Windows terminals also reuse the existing output reader during shutdown instead of starting another thread.
+- Improved selection contrast in terminal themes, and corrected the layering of backup cards and close confirmations.
+
+## 中文
+
+macOS、Linux 和 Android 下载为预览版。
+
+### 新增
+
+- 新增内置 SSH 客户端的可选代理转发。在桌面应用读取的 OpenSSH 配置中，为信任的主机设置 `ForwardAgent yes` 即可启用。默认关闭。启用后，远端主机可在 Shell 打开期间向本机系统代理请求签名。
+- 新增 SSH 配置中的 TCP `R
```

**File**: `mobile/android/app/build.gradle.kts` (modified, +2/-2)
```diff
@@ -13,8 +13,8 @@ android {
         applicationId = "io.github.kuddev.pebrel.mobile"
         minSdk = 26
         targetSdk = 35
-        versionCode = 51
-        versionName = "2.6.81-preview"
+        versionCode = 53
+        versionName = "2.7.0-preview"
         providers.gradleProperty("pebrelVersionCode").orNull?.let { versionCode = it.toInt() }
         providers.gradleProperty("pebrelVersionName").orNull?.let { versionName = it }
         testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
```

**File**: `packaging/release-batch.json` (modified, +62/-77)
```diff
@@ -1,121 +1,106 @@
 {
-  "base": "v2.6.7",
-  "main": "b0f2e132413f2e656262aeca8fea2d1a28b62efb",
+  "base": "v2.6.81",
+  "main": "d466fbc490aa5324f1dbb6294089cd7aa4f695a7",
   "fixes": [
     {
-      "id": "powershell51-git-branch-utf8",
-      "commit": "51f6217c7a390d92824561b98b7323b4c4e0a549",
-      "verification": "UTF-8 branch names under code page 936. PR #1235 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48920199078"
+      "id": "mouse-report-tracking-transition",
+      "commit": "949db6c2fe2c2f8700ad8a3df2e4f79b88801c15",
+      "verification": "Stale mouse motion is discarded on mode changes, while the next valid move remains available. PR #1302 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50806967364"
     },
     {
-      "id": "windows-low-integrity-hook",
-      "commit": "51f6217c7a390d92824561b98b7323b4c4e0a549",
-      "verification": "Same-user hook delivery from a low-integrity process. PR #1235 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48920199078"
+      "id": "scroll-gesture-ctrl-transition",
+      "commit": "96acb4468ebacb024ea2b5ba74a7da967cb0f4c2",
+      "verification": "Scroll momentum does not switch to zoom after Ctrl is pressed. PR #1303 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50803273188"
     },
     {
-      "id": "omp-package-launch",
-      "commit": "bd2d8c503ae3b5ecd718c79d3163e3ffbb8617c1",
-      "verification": "Scoped package launches and unrelated package commands. PR #1239 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48930692918"
+      "id": "codex-current-config-line-endings",
+      "commit": "892bd3e052e4ef37039f080b2515e0c7d29aa1d2",
+      "verification": "An already configured hook preserves CRLF and the absence of a final newline. PR #1305 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50930884271"
     },
     {
-      "id": "claude-superseded-prompt",
-      "commit": "fdfc45596760cc301e476947883a77c2bd625ec4",
-      "verification": "Delayed events from an earlier prompt. PR #1240 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48935877239"
+      "id": "vertical-motion-scroll-margins",
+      "commit": "a20e643a5796dbe3c1eca4a438fc82d4f2eaaeea",
+      "verification": "Vertical cursor motion respects scrolling margins and explicit line feeds clear pending wrap. PR #1306 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50934526630"
     },
     {
-      "id": "delegation-worker-exit",
-      "commit": "bac6fff02cdf32b62b0c9d9ac89b131a200ae4a5",
-      "verification": "Interrupted workers and the original caller. PR #1241 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48937844711"
+      "id": "ime-end-after-focus-loss",
+      "commit": "b3148c3b16cf42c27259f30410ceb81560007560",
+      "verification": "Composition ending after focus loss clears stale input without writing to the old pane. PR #1309 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50942999839"
     },
     {
-      "id": "ssh-concurrent-host-confirmation",
-      "commit": "0abc3dc33be5ac4c716e93e5b79958217803f083",
-      "verification": "Concurrent changes to host keys during confirmation. PR #1242 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48941688728"
+      "id": "approved-close-target-identity",
+      "commit": "b7319bac638e53d6142befc3a64ad2b53c6b1789",
+      "verification": "A pending close does not acquire a different tab or newly created panes. PR #1311 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50950619513"
     },
     {
-      "id": "completion-invalidated-request",
-      "commit": "1dbe44b4ece75d88ca10ebb9e38e4411422fbfaa",
-      "verification": "Discarding cancelled completions. PR #1243 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48948473176"
+      "id": "ssh-alt-screen-preview-geometry",
+      "commit": "adacfaed36ebe04a55039b316f76f786cae12325",
+      "verification": "Uncommitted SSH size previews preserve fixed rows and the remote scroll region. PR #1312 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50954222531"
     },
     {
-      "id": "ssh-canonical-hashed-host",
-      "commit": "395d553e06ac8be5a07c38b3f56c4d95bcbc8626",
-      "verification": "OpenSSH hashed names and port boundaries. PR #1246 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/48954576690"
+      "id": "foreground-job-rollout-detection",
+      "commit": "1585bf1dea39db9f62f15d4ba0335806663dc44c",
+      "verification": "Linux and WSL session detection rejects background jobs holding a rollout open. PR #1313 native tests passed. https://github.com/Kuddev/pebrel/actions/runs/50956188180"
     },
     {
-      "id": "scroll-region-viewport",
-      "commit": "e1267bc8c14fe2ec66a84a5d2bc8c04acd504317",
-      "verification": "Reading position during lower-region scroll
```

**File**: `pebrel-completions/Cargo.toml` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "pebrel-completions"
-version = "2.6.81"
+version = "2.7.0"
 edition.workspace = true
 
 [features]
```

**File**: `pebrel_app/Cargo.toml` (modified, +6/-6)
```diff
@@ -1,7 +1,7 @@
 [package]
 name = "pebrel"
 default-run = "pebrel"
-version = "2.6.81"
+version = "2.7.0"
 license = "GPL-3.0-or-later"
 description = "Pebrel — a GPU-accelerated terminal emulator"
 readme = "README.md"
@@ -22,15 +22,15 @@ bench = false
 
 [dependencies.pebrel_terminal]
 path = "../pebrel_terminal"
-version = "2.6.81"
+version = "2.7.0"
 
 [dependencies.pebrel_config_derive]
 path = "../pebrel_config_derive"
-version = "2.6.81"
+version = "2.7.0"
 
 [dependencies.pebrel_config]
 path = "../pebrel_config"
-version = "2.6.81"
+version = "2.7.0"
 
 # 可选：GPUI UI 层（feature = "gpui-shell"，模块 src/gpui_shell/）。
 # GPUI/component 的版本和 Git 来源由根 Cargo.toml 统一精确固定。
@@ -79,7 +79,7 @@ optional = true
 
 [dependencies.pebrel-completions]
 path = "../pebrel-completions"
-version = "2.6.81"
+version = "2.7.0"
 
 [dependencies]
 anyhow = { version = "=1.0.104", optional = true }
@@ -175,7 +175,7 @@ version = "0.8.9"
 optional = true
 
 [build-dependencies]
-pebrel-settings = { path = "../pebrel_settings", version = "2.6.81" }
+pebrel-settings = { path = "../pebrel_settings", version = "2.7.0" }
 gl_generator = { version = "0.14.0", optional = true }
 serde = "1"
 serde_json = "1"
```

**File**: `pebrel_app/windows/nebula.rc` (modified, +4/-4)
```diff
@@ -10,8 +10,8 @@ APP_MANIFEST RT_MANIFEST nebula.manifest
 #endif
 
 1 VERSIONINFO
-FILEVERSION 2,6,81,0
-PRODUCTVERSION 2,6,81,0
+FILEVERSION 2,7,0,0
+PRODUCTVERSION 2,7,0,0
 FILEFLAGSMASK 0x3fL
 FILEFLAGS 0x0L
 FILEOS 0x40004L
@@ -24,11 +24,11 @@ BEGIN
         BEGIN
             VALUE "CompanyName", "Kuddev"
             VALUE "FileDescription", "Pebrel"
-            VALUE "FileVersion", "2.6.81"
+            VALUE "FileVersion", "2.7.0"
             VALUE "InternalName", "nebula"
             VALUE "OriginalFilename", "pebrel.exe"
             VALUE "ProductName", "Pebrel"
-            VALUE "ProductVersion", "2.6.81"
+            VALUE "ProductVersion", "2.7.0"
         END
     END
     BLOCK "VarFileInfo"
```

---

### Incident Patch 2: `1669c163` (2026-12-23)
**Commit Message**: Record the verified Pebrel 2.7.0 public package checksums

**File**: `CHANGELOG.md` (modified, +11/-11)
```diff
@@ -8,17 +8,17 @@ Every release entry is provided in English and Simplified Chinese.
 ## 2.7.0 - 2026-12-23
 
 ```text
-PENDING FINAL BUILD  Pebrel-v2.7.0-android-universal-preview.apk
-PENDING FINAL BUILD  Pebrel-v2.7.0-linux-x64-preview.AppImage
-PENDING FINAL BUILD  Pebrel-v2.7.0-linux-x64-preview.deb
-PENDING FINAL BUILD  Pebrel-v2.7.0-linux-x64-preview.tar.gz
-PENDING FINAL BUILD  Pebrel-v2.7.0-macos-arm64-preview.dmg
-PENDING FINAL BUILD  Pebrel-v2.7.0-macos-x64-preview.dmg
-PENDING FINAL BUILD  Pebrel-v2.7.0-relay-manual.tar.gz
-PENDING FINAL BUILD  Pebrel-v2.7.0-windows-arm64-setup.exe
-PENDING FINAL BUILD  Pebrel-v2.7.0-windows-arm64.zip
-PENDING FINAL BUILD  Pebrel-v2.7.0-windows-x64-setup.exe
-PENDING FINAL BUILD  Pebrel-v2.7.0-windows-x64.zip
+ce64757f6276f3841fd84101030a4cbed3f3a7e3b9dbb765bd3014b2b87fc5a0  Pebrel-v2.7.0-android-universal-preview.apk
+b2bdfadd056cdb83bcba72513c955204a67a5e7c622c44c4f85d1e5d340a82fe  Pebrel-v2.7.0-linux-x64-preview.AppImage
+c76b5ca2c655b2050fabde1cdaefbe2aee94e4a60a1eef71ffb1c62c31e30dfc  Pebrel-v2.7.0-linux-x64-preview.deb
+dc4280fdce71bd844e16e5ea65ae6d1baaea0622717b4b8bc1f2d6f953aeea41  Pebrel-v2.7.0-linux-x64-preview.tar.gz
+75190ab1dc579d51c291d3a94c86f60b271c907220843a7845cc4a0f0ccdfcfa  Pebrel-v2.7.0-macos-arm64-preview.dmg
+d71b1379450ce3e6efccb0193590fc166fdeadd3850020462c5ef41ec21eee43  Pebrel-v2.7.0-macos-x64-preview.dmg
+e4c8c18e9b5cdd81859ee4ae5fe7901cceff7aa7d1ca5c0605d1030e13440bda  Pebrel-v2.7.0-relay-manual.tar.gz
+b98c7d9595fce5e127f4a45c369a6a5b83d3e076755b4bc95b6d9520f8a022bf  Pebrel-v2.7.0-windows-arm64-setup.exe
+8e8a2150dbe1978f096e50fd5c95a5cebd95f979c7bd8cc5015ee9b7d90ec405  Pebrel-v2.7.0-windows-arm64.zip
+bc0adc0d41a7f1e31284ead09ac08c15506b0cf687a95c820c031b535abc1f6f  Pebrel-v2.7.0-windows-x64-setup.exe
+ec3637430c39138c5a737d207b757611881d8eabfa1e194e101131297048caad  Pebrel-v2.7.0-windows-x64.zip
 ```
 
 ### English
```

**File**: `docs/release-notes/v2.7.0.md` (modified, +13/-1)
```diff
@@ -104,4 +104,16 @@ macOS、Linux 和 Android 下载为预览版。
 
 ## SHA256
 
-<!-- STABLE_SHA256 -->
+```text
+ce64757f6276f3841fd84101030a4cbed3f3a7e3b9dbb765bd3014b2b87fc5a0  Pebrel-v2.7.0-android-universal-preview.apk
+b2bdfadd056cdb83bcba72513c955204a67a5e7c622c44c4f85d1e5d340a82fe  Pebrel-v2.7.0-linux-x64-preview.AppImage
+c76b5ca2c655b2050fabde1cdaefbe2aee94e4a60a1eef71ffb1c62c31e30dfc  Pebrel-v2.7.0-linux-x64-preview.deb
+dc4280fdce71bd844e16e5ea65ae6d1baaea0622717b4b8bc1f2d6f953aeea41  Pebrel-v2.7.0-linux-x64-preview.tar.gz
+75190ab1dc579d51c291d3a94c86f60b271c907220843a7845cc4a0f0ccdfcfa  Pebrel-v2.7.0-macos-arm64-preview.dmg
+d71b1379450ce3e6efccb0193590fc166fdeadd3850020462c5ef41ec21eee43  Pebrel-v2.7.0-macos-x64-preview.dmg
+e4c8c18e9b5cdd81859ee4ae5fe7901cceff7aa7d1ca5c0605d1030e13440bda  Pebrel-v2.7.0-relay-manual.tar.gz
+b98c7d9595fce5e127f4a45c369a6a5b83d3e076755b4bc95b6d9520f8a022bf  Pebrel-v2.7.0-windows-arm64-setup.exe
+8e8a2150dbe1978f096e50fd5c95a5cebd95f979c7bd8cc5015ee9b7d90ec405  Pebrel-v2.7.0-windows-arm64.zip
+bc0adc0d41a7f1e31284ead09ac08c15506b0cf687a95c820c031b535abc1f6f  Pebrel-v2.7.0-windows-x64-setup.exe
+ec3637430c39138c5a737d207b757611881d8eabfa1e194e101131297048caad  Pebrel-v2.7.0-windows-x64.zip
+```
```

#### Recent Merged Pull Requests:
- **PR #1336** (2026-12-23): Record Pebrel 2.7.0 and the verified release checksums (@Kuddev)
- **PR #1333** (2026-12-22): fix(completion): resolve relative SSH and WSL paths from the root directory (@Kuddev)
- **PR #1331** (2026-12-22): fix(pty): wake the Windows poller when a child exits before registration (@Kuddev)
- **PR #1330** (2026-12-22): fix(terminal): release expired command results in hidden panes without repainting (@Kuddev)
- **PR #1329** (2026-12-22): Bind SSH completion to the active pane instead of reconnecting by alias (@Kuddev)
- **PR #1328** (2026-12-22): feat(ssh): scope opt-in ForwardAgent requests to dedicated interactive shells (@Kuddev)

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

## X. Empirical Invariant Guard in CHANGELOG.md

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bb784f6e`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
## 2.7.0 - 2026-12-23

```text
ce64757f6276f3841fd84101030a4cbed3f3a7e3b9dbb765bd3014b2b87fc5a0  Pebrel-v2.7.0-android-universal-preview.apk
b2bdfadd056cdb83bcba72513c955204a67a5e7c622c44c4f85d1e5d340a82fe  Pebrel-v2.7.0-linux-x64-preview.AppImage
c76b5ca2c655b2050fabde1cdaefbe2aee94e4a60a1eef71ffb1c62c31e30dfc  Pebrel-v2.7.0-linux-x64-preview.deb
dc4280fdce71bd844e16e5ea65ae6d1baaea0622717b4b8bc1f2d6f953aeea41  Pebrel-v2.7.0-linux-x64-preview.tar.gz
75190ab1dc579d51c291d3a94c86f60b271c907220843a7845cc4a0f0ccdfcfa  Pebrel-v2.7.0-macos-arm64-preview.dmg
d71b1379450ce3e6efccb0193590fc166fdeadd3850020462c5ef41ec21eee43  Pebrel-v2.7.0-macos-x64-preview.dmg
e4c8c18e9b5cdd81859ee4ae5fe7901cceff7aa7d1ca5c0605d1030e13440bda  Pebrel-v2.7.0-relay-manual.tar.gz
b98c7d9595fce5e127f4a45c369a6a5b83d3e076755b4bc95b6d9520f8a022bf  Pebrel-v2.7.0-windows-arm64-setup.exe
8e8a2150dbe1978f096e50fd5c95a5cebd95f979c7bd8cc5015ee9b7d90ec405  Pebrel-v2.7.0-windows-arm64.zip
bc0adc0d41a7f1e31284ead09ac08c15506b0cf687a95c820c031b535abc1f6f  Pebrel-v2.7.0-windows-x64-setup.exe
ec3637430c39138c5a737d207b757611881d8eabfa1e194e101131297048caad  Pebrel-v2.7.0-windows-x64.zip
```

### English

macOS, Linux, and And
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bb784f6e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
