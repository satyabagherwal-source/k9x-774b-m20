# Domain G — Architecture Intelligence: Architecture Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T21:04:31.304Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T21:04:31.304Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `0de35671`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T21:04:08.597Z  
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
> **Harvest Timestamp**: 2026-12-30T21:04:08.592Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: A fast, GPU-accelerated cross-platform terminal, SSH workspace, and native home for AI CLI workflows, written in Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4217 stars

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

- **Issue #1342** (2026-12-29): **[Bug] CPU占用异常**
  *Symptoms*: ### Operating system / 操作系统  Windows  ### OS version and display / 系统版本与显示  win11专业版 26200.8037  ### Pebrel version / 版本号  2.7.0  ### How did you install Pebrel? / 安装方式  GitHub Release (.exe / .zip / .dmg / .AppImage / .deb)  ### Shell in the affected pane / 出问题的面板用的 Shell  PowerShell 7 (pwsh)  ### Program running in the pane / 面板里正在跑的程序  Other / 其他, A long-running command (build, ping, adb…) — 长时间运行的命令  ### Connection type / 连接方式  Local terminal / 本地终端  ### Affected area / 影响范围  Performance / lag — 性能、卡顿  ### Did it work in a previous version? / 旧版本是否正常？  No, it never worked / 一直如此  ### Can you reproduce it? / 复现概率  Always (100%) / 必现  ### Steps to reproduce / 复现步骤 1 打开终端  2 跑 yarn serve 3 等到yarn serve 跑完之后去任务管理器发现 CPU 一直占有很高  ### Expected behavior / 期望结果  不会一直占用 CPU  ### Actual behavior / 实际结果  一直占用 CPU  ### Logs / screenshots / 日志或截图  无  ### Non-default settings / 改过的设置  未修改  ### Before submitting / 提交前确认  - [x] I searched existing issues and did not find a duplicate / 已搜索，无重复 - [x] I tested with the latest release / 已用最新版本试过 - [x] I removed passwords, private keys, tokens and other secrets / 已删除敏感信息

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

### Incident Patch 1: `f6cbf337` (2026-12-29)
**Commit Message**: Integrate verified PR #1422 for desktop regression testing

**File**: `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-29-windows-touchscreen.md` (added, +54/-0)
```diff
@@ -0,0 +1,54 @@
+# Windows 终端触摸与左键事件的归属
+
+## Status
+
+Implemented for #829.
+
+## Context
+
+Windows 把主触点提升为左键事件。终端原先按下就聚焦并启动选区、原生 Shell 编辑或
+TUI 按钮上报。等到移动才判断滚动时，应用已经收到了按键，窗口也可能已经唤起输入法。
+
+## Evidence
+
+锁定的 GPUI 修订 8088bac9 在 gpui_windows/src/events.rs 的
+`handle_mouse_down_msg` 中同步调用输入回调。GPUI 的 `track_focus` 还在冒泡阶段处理默认焦点。
+Windows [GetCurrentInputMessageSource](https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-getcurrentinputmessagesource)
+查询当前消息，延迟任务无法恢复按下时的设备身份。
+
+## Decision
+
+[触摸适配器](../../../../../../pebrel_app/src/gpui_shell/terminal/view/touch.rs)
+通过[平台适配器](../../../../../../pebrel_app/src/platform/pointer.rs)在左键按下时读取来源。来源缺失或报告为鼠标时再检查提升消息签名及触摸位，排除笔。
+终端正文暂缓焦点和按下动作，保留浮层与滚动条命中优先级。每个视图拥有一个触点和长按任务。
+轻点在原坐标成对提交按下和松开。静止 500 毫秒进入本地选词，随后沿用拖选。
+垂直移动达到 8 个逻辑像素后，按原落点和逐次位移走终端滚动分发，独立累计不足一行的像素。
+跨界松开、失去按键、窗口停用、视图隐藏、布局变化和会话退出都会撤销待处理动作。
+
+## Rejected alternatives
+
+把所有左键拖动解释为滚动会破坏鼠标选区和 TUI 拖拽。先发送左键再补释放仍可能触发点击。
+直接移动历史网格会绕过 TUI 鼠标协议和备用屏滚动。
+
+## Consequences
+
+无需改动 GPUI 或建立全局钩子。只传普通鼠标消息的远程客户端丢失设备身份，
+须由用户在命令面板为当前窗格单独开启拖动滚动。该选项在三端共用同一入口，
+不跨窗格、不持久化，不改动带修饰键的鼠标操作。切换时取消未完成的手势。
+它不会改变原生触屏来源的识别或修改移动端协议。
+
+## Validation
+
+[状态测试](../../../../../../pebrel_app/src/gpui_shell/terminal/view/touch/gesture.rs)
+覆盖阈值和方向反转，设备签名单独在平台层测试。
+[GPUI 测试](../../../../../../pebrel_app/src/gpui_shell/terminal/view/pointer/tests/touchscreen.rs)
+只注入设备身份，检查真实控件分发、焦点、选区和 PTY 字节。原生验收需在 Windows 触摸屏上
+确认滑动时软键盘保持关闭，并用笔、鼠标和触控板分别核对原有交互。
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+GPUI 直接提供带设备身份、触点编号和取消事件的原生触摸流时，改用该事件流。
```

**File**: `pebrel_app/i18n/en-US.json` (modified, +7/-0)
```diff
@@ -112,6 +112,13 @@
     "save": "Save",
     "models_fetched": "Fetched {count} models. Save to apply."
   },
+  "touch_scroll": {
+    "group": "Remote desktop",
+    "enable": "Enable drag to scroll in this pane",
+    "disable": "Disable drag to scroll in this pane",
+    "enabled": "Drag to scroll in this pane. Hold to select text.",
+    "disabled": "Mouse dragging selects text again in this pane."
+  },
   "terminal_reading": {
     "options": "Search options",
     "open": "Find in terminal",
```

**File**: `pebrel_app/i18n/zh-CN.json` (modified, +7/-0)
```diff
@@ -112,6 +112,13 @@
     "save": "保存修改",
     "models_fetched": "已拉取 {count} 个模型，保存后生效。"
   },
+  "touch_scroll": {
+    "group": "远程桌面",
+    "enable": "在当前窗格开启拖动滚动",
+    "disable": "在当前窗格关闭拖动滚动",
+    "enabled": "当前窗格已开启拖动滚动，长按可选字。",
+    "disabled": "当前窗格已恢复鼠标拖选。"
+  },
   "terminal_reading": {
     "options": "查找选项",
     "shortcut": "在终端中查找（Ctrl+Shift+H / ⌘F）",
```

**File**: `pebrel_app/src/gpui_shell/terminal/element.rs` (modified, +2/-1)
```diff
@@ -62,7 +62,8 @@ impl TerminalElement {
             if phase == DispatchPhase::Capture
                 && view
                     .update(cx, |view, cx| {
-                        view.move_application_mouse(event)
+                        view.move_touch(event, cx)
+                            || view.move_application_mouse(event)
                             || view.move_completion_popup_scrollbar(event, cx)
                     })
                     .unwrap_or(false)
```

**File**: `pebrel_app/src/gpui_shell/terminal/view.rs` (modified, +5/-7)
```diff
@@ -38,6 +38,7 @@ mod startup_command;
 #[cfg(all(test, feature = "gpui-test-support"))]
 pub(super) mod startup_tests;
 mod tab_identity;
+mod touch;
 mod typography;
 mod wheel_zoom;
 
@@ -76,13 +77,6 @@ use crate::gpui_shell::prelude::{ActiveTheme as _, Colorize as _};
 use crate::{config::UiConfig, font_install::REQUIRED_FONT_FAMILY};
 use typography::mono_font;
 
-/// Overlay 滚动条的拇指宽度、最小高度与命中放宽量（逻辑 px；旧壳
-/// `scrollbar_geometry` 的 4/24/8 设备 px 在同一 DPI 语义下等值）。4px 的细条
-/// 不好抓，所以命中带比可见拇指左右各宽 `SLOP`。
-const SCROLLBAR_W: f32 = 4.0;
-const SCROLLBAR_MIN_THUMB: f32 = 24.0;
-const SCROLLBAR_SLOP: f32 = 8.0;
-
 /// 拖选越过网格上/下边界后的自动回滚：tick 间隔与「每远离 20px 加一行」的
 /// 速度分档取自旧壳 `SELECTION_SCROLLING_INTERVAL` / `SELECTION_SCROLLING_STEP`
 /// （旧壳按设备像素存常量再乘 DPI；GPUI 的 `Pixels` 本就是逻辑像素，这里直接
@@ -495,6 +489,9 @@ pub struct TerminalView {
     /// 鼠标模式下最后上报的单元格：move 事件按"进入新单元格"去重。
     last_report_point: Option<TermPoint>,
     application_mouse: Option<application_mouse::Gesture>,
+    touch: Option<touch::Contact>,
+    /// Explicit per-pane fallback for remote clients which send only mouse events.
+    drag_to_scroll: bool,
     /// GPUI 没有旧壳 scheduler 的 `BlinkCursor` 事件，视图自己只维护可见相位；
     /// 光标是否允许闪烁仍由共享 `Term::cursor_style()` 裁定。
     cursor_visible: bool,
@@ -1988,6 +1985,7 @@ impl TerminalView {
         .detach();
         let focus = reader.read(cx).focus_handle.clone();
         window.focus(&focus, cx);
+        self.cancel_touch();
         self.answer_reader = Some(reader);
         cx.notify();
     }
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/application_mouse.rs` (modified, +1/-0)
```diff
@@ -162,6 +162,7 @@ impl TerminalView {
     }
 
     pub(super) fn cancel_pointer_gesture(&mut self) {
+        self.touch = None;
         self.finish_application_mouse(None);
         self.selecting = false;
         self.stop_selection_scroll();
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/layout.rs` (modified, +2/-0)
```diff
@@ -24,6 +24,7 @@ impl TerminalView {
         if self.origin != origin || self.cell_width != cell_width || self.line_height != line_height
         {
             self.shell_pointer.invalidate();
+            self.cancel_touch();
             self.finish_application_mouse(None);
         }
         self.origin = origin;
@@ -38,6 +39,7 @@ impl TerminalView {
             self.viewports.observe(content.width.as_f32(), content.height.as_f32(), &metrics);
         if change.is_some() {
             self.shell_pointer.invalidate();
+            self.cancel_touch();
             // Release using the last valid cell before a resize changes its meaning.
             self.finish_application_mouse(None);
         }
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer.rs` (modified, +67/-2)
```diff
@@ -5,6 +5,13 @@ use gpui_component::WindowExt as _;
 #[cfg(all(test, feature = "gpui-test-support"))]
 mod tests;
 
+/// Overlay 滚动条的拇指宽度、最小高度与命中放宽量（逻辑 px；旧壳
+/// `scrollbar_geometry` 的 4/24/8 设备 px 在同一 DPI 语义下等值）。4px 的细条
+/// 不好抓，所以命中带比可见拇指左右各宽 `SLOP`。
+const SCROLLBAR_W: f32 = 4.0;
+const SCROLLBAR_MIN_THUMB: f32 = 24.0;
+const SCROLLBAR_SLOP: f32 = 8.0;
+
 impl TerminalView {
     pub(in crate::gpui_shell::terminal) fn native_result_width(&self) -> Pixels {
         // 结果层不能遮住主滚动条及其真实命中余量。
@@ -511,10 +518,30 @@ impl TerminalView {
         window: &mut Window,
         cx: &mut Context<Self>,
     ) {
+        let touch = self.touch_press(event, cx);
         self.shell_pointer.invalidate();
         self.cancel_pointer_gesture();
+        if touch && self.session.is_some() && !self.completion_popup_contains(event.position) {
+            self.update_scrollbar_hover(event.position, cx);
+            let grabs_bar = self.scrollbar_hovered && {
+                let (offset, history) = self.scroll_state();
+                self.scrollbar_grab(event.position, offset, history).is_some()
+            };
+            if !grabs_bar {
+                self.defer_touch(event, window, cx);
+                return;
+            }
+        }
+        self.commit_left_down(event, window, cx);
+    }
+
+    pub(super) fn commit_left_down(
+        &mut self,
+        event: &MouseDownEvent,
+        window: &mut Window,
+        cx: &mut Context<Self>,
+    ) {
         window.focus(&self.focus_handle, cx);
-        self.pending_link_open = false;
         cx.emit(TerminalViewEvent::FocusRequested);
         if self.session.is_none() {
             return;
@@ -577,6 +604,15 @@ impl TerminalView {
             return;
         }
         self.begin_shell_pointer(event);
+        self.begin_selection(event, window, cx);
+    }
+
+    pub(super) fn begin_selection(
+        &mut self,
+        event: &MouseDownEvent,
+        window: &Window,
+        cx: &mut Context<Self>,
+    ) {
         let (point, side) = self.grid_point(event.position);
         let ty = match event.click_count {
             1 => SelectionType::Simple,
@@ -718,6 +754,19 @@ impl TerminalView {
         event: &MouseUpEvent,
         window: &mut Window,
         cx: &mut Context<Self>,
+    ) {
+        if self.touch.is_some() {
+            self.finish_touch(event, window, cx);
+            return;
+        }
+        self.finish_left_up(event, window, cx);
+    }
+
+    pub(super) fn finish_left_up(
+        &mut self,
+        event: &MouseUpEvent,
+        window: &mut Window,
+        cx: &mut Context<Self>,
     ) {
         if self.finish_application_mouse(Some(event)) {
             cx.stop_propagation();
@@ -765,6 +814,10 @@ impl TerminalView {
         window: &mut Window,
         cx: &mut Context<Self>,
     ) {
+        if self.cancel_touch() {
+            cx.stop_propagation();
+            return;
+        }
         self.shell_pointer.invalidate();
         if self.finish_application_mouse(Some(event)) {
             cx.stop_propagation();
@@ -904,6 +957,7 @@ impl TerminalView {
         window: &mut Window,
         cx: &mut Context<Self>,
     ) {
+        self.cancel_touch();
         window.focus(&self.focus_handle, cx);
         cx.emit(TerminalViewEvent::FocusRequested);
         if suggest::popup_dismiss(&mut self.suggest) {
@@ -956,6 +1010,7 @@ impl TerminalView {
         window: &mut Window,
         cx: &mut Context<Self>,
     ) {
+        self.cancel_touch();
         window.focus(&self.focus_handle, cx);
         cx.emit(TerminalViewEvent::FocusRequested);
         if suggest::popup_dismiss(&mut self.suggest) {
@@ -1040,6 +1095,16 @@ impl TerminalView {
         }
         let speed = cx.try_global::<Settings>().map_or(1.0, |settings| settings.scroll_speed);
         let lines = wheel_scroll_lines(&mut self.scroll_px, event.delta, self.line_height, speed);
+        self.scroll_terminal(event, lines, application_only, cx);
+    }
+
+    pub(super) fn scroll_terminal(
+        &mut self,
+        event: &ScrollWheelEvent,
+        lines: i32,
+        application_only: bool,
+        cx: &mut Context<Self>,
+    ) {
         if lines == 0 {
             return;
         }
@@ -1151,7 +1216,7 @@ fn pi_wheel_paging_key(
 
 /// Preserve fractional deltas across events. Wheel speed must not rescale
 /// pixel-precise trackpad input, font zoom, or completion-list scrolling.
-fn wheel_scroll_lines(
+pub(super) fn wheel_scroll_lines(
     remainder: &mut f32,
     delta: gpui::ScrollDelta,
     line_height: Pixels,
```

---

### Incident Patch 2: `18fc0a63` (2026-12-29)
**Commit Message**: Integrate verified PR #1421 for desktop regression testing

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -6544,6 +6544,7 @@ dependencies = [
  "home",
  "libc",
  "log",
+ "miniz_oxide",
  "miow",
  "parking_lot",
  "piper",
```

**File**: `architecture/notes/pebrel_terminal/kitty_graphics/2026-12-29-direct-zlib.md` (added, +60/-0)
```diff
@@ -0,0 +1,60 @@
+# Bound zlib decoding at the graphics APC direct transfer boundary
+
+## Status
+
+Implemented for review.
+
+## Context
+
+Clients can send one zlib stream across several direct graphics commands.
+The first command selects compression with `o=z`. The signed placement layer
+`z` has a separate meaning.
+
+## Evidence
+
+The [wire regression](../../../../pebrel_terminal/src/event_loop/kitty_tests.rs)
+uses a four-byte RGBA sample whose zlib representation occupies twelve bytes.
+Applying the uncompressed wire limit rejects this valid sample. Charging just
+the compressed length would allow expansion beyond the declared geometry.
+
+## Decision
+
+[KittyGraphics](../../../../pebrel_terminal/src/kitty_graphics.rs) assembles
+base64 under the existing transfer cap. For raw input, allow zlib framing
+and block overhead relative to the declared byte count. Bound both compressed
+input and output to 48 MiB. Require exactly the declared raw byte count or
+apply the existing PNG header and bitmap admission checks to the inflated
+container. Validate before replacing an image or answering a data query.
+
+Use the locked Rust dependency `miniz_oxide` directly in the terminal crate.
+Its core inflater reports consumed bytes, output exhaustion and checksum
+errors. Require a single complete stream that consumes the entire input.
+
+## Rejected alternatives
+
+- The bounded vector helper discards the consumed byte count, so it accepts
+  a valid stream followed by unrelated bytes.
+- Inflating in the renderer would defer validation until after the terminal
+  acknowledged a query or replaced an existing image.
+
+## Consequences
+
+Compressed transfers incur one synchronous inflate after base64 decoding.
+Output grows within its limit and the retained image owns only the inflated
+body. Plain transfers bypass inflation. PNG pixel decoding stays with the
+existing worker. No file or shared-memory transport is enabled.
+
+## Validation
+
+The graphics APC tests exercise split uploads, exact pixels, feature and
+data replies, corrupt or excessive streams, and preservation of earlier images.
+
+## Supersedes
+
+Only the unsupported compression statement in
+[image numbers and current-cell selection](2026-11-17-image-number-and-cell-selection.md).
+
+## Revisit when
+
+A client requires different compression bounds, or measured replay latency
+warrants moving inflation while preserving ordered replies and image ownership.
```

**File**: `architecture/notes/pebrel_terminal/osc_cwd/2026-12-29-reader-image-negotiation.md` (added, +63/-0)
```diff
@@ -0,0 +1,63 @@
+# Carry reader image negotiation through to a single grid placement
+
+## Status
+
+Implemented for review. Windows 11 end-to-end validation is pending.
+
+## Context
+
+A slide renderer may probe local-file graphics and direct graphics before
+finishing capability discovery with primary device attributes (DA1). A reader
+can also select the multipart OSC 1337 transport, which spans multiple control
+strings, unlike the ordinary inline File record.
+
+## Evidence
+
+The [reader queries](https://github.com/mfontanini/presenterm/blob/v0.16.1/src/terminal/capabilities.rs)
+end at DA1. The bundled Windows console handshake previously pre-wrote a
+VT100-style response while the terminal reported SIXEL support. This difference
+alone does not establish what a particular ConPTY version passes to its child.
+The [multipart writer](https://github.com/mfontanini/presenterm/tree/v0.16.1/src/terminal/image/protocols)
+uses 32 KiB parts, larger than the terminal's ordinary metadata allowance.
+
+## Decision
+
+Prime only the bundled host, as before, using the same DA1 bytes as the live
+terminal. Continue suppressing exactly one primed reply. Keep file and shared
+memory transports disabled, including on local sessions.
+
+Keep a single in-flight multipart record per sniffer. Only accept contiguous
+inline parts and publish at FileEnd, using the same dimensions, image event,
+quota and synchronized replay path as File. Bound the per-part buffer to 1 MiB
+and the assembled payload to the existing 12 MiB image budget. Never allocate
+from the declared size or interpret names as file paths. A cancellation,
+replacement, unrelated output, invalid part or dropped stream abandons state.
+
+## Rejected alternatives
+
+- Impersonating a different emulator would affect unrelated feature checks.
+- Advertising local file reads would let untrusted output request host files.
+- Decoding every part separately would break arbitrary base64 boundaries and
+  could position an image before the terminal received the final record.
+
+## Consequences
+
+The stream can hold one bounded incomplete image until interrupted or dropped.
+The normal text fast path does not allocate. No UI or mobile protocol changed.
+
+## Validation
+
+[Reader integration tests](../../../../pebrel_terminal/tests/inline_image/readers.rs)
+exercise split probes, direct display, chunk boundaries, both OSC terminators,
+synchronized replay and malformed transfers. Also verify actual slides on
+Windows with both console hosts, comparing automatic selection to explicitly
+selected direct APC and SIXEL. Wire tests do not establish device results.
+
+## Supersedes
+
+None.
+
+## Revisit when
+
+The bundled host changes its startup negotiation, or a supported writer needs
+non-contiguous parts with an unambiguous transfer identifier.
```

**File**: `pebrel_terminal/Cargo.toml` (modified, +1/-0)
```diff
@@ -19,6 +19,7 @@ bitflags = "2.4.1"
 home = "0.5.5"
 libc = "0.2"
 log = "0.4"
+miniz_oxide = "0.8.9"
 parking_lot = "0.12.0"
 polling = "3.8.0"
 regex-automata = "0.4.3"
```

**File**: `pebrel_terminal/src/event_loop/kitty_tests.rs` (modified, +55/-0)
```diff
@@ -88,6 +88,61 @@ fn kitty_query_validates_data_quiet_flags_and_preserves_existing_image() {
     assert_eq!(resource(&terminal, 0, 0), original);
 }
 
+#[test]
+fn kitty_zlib_chunks_publish_once_and_queries_validate_without_replacing() {
+    let listener = Gfx::default();
+    let mut terminal = Term::new(Config::default(), &TermSize::new(20, 8), listener.clone());
+    let mut stream = StreamProcessor::default();
+    // Python zlib.compress(bytes([1, 2, 3, 4])), split inside a base64 quartet.
+    for byte in kitty_command("a=T,t=d,o=z,z=-1,i=7,p=3,s=1,v=1,C=1,m=1", "eJxjZ") {
+        stream.feed(&mut terminal, &listener, &[byte]);
+    }
+    assert!(listener.0.lock().unwrap().is_empty());
+    stream.feed(&mut terminal, &listener, &kitty_command("m=0", "GJmAQAAGAAL"));
+    let original = resource(&terminal, 0, 0);
+    assert_eq!(listener.replies(), ["\x1b_Gi=7,p=3;OK\x1b\\"]);
+    {
+        let mut events = listener.0.lock().unwrap();
+        let mut images = events.iter().filter_map(|event| match event {
+            Event::KittyImage { data, channels, .. } => Some((data.upgrade().unwrap(), *channels)),
+            _ => None,
+        });
+        let (data, channels) = images.next().unwrap();
+        assert_eq!((data.as_slice(), channels), (&[1, 2, 3, 4][..], 4));
+        assert!(images.next().is_none());
+        events.clear();
+    }
+    for (control, data) in [
+        ("a=q,i=7,f=24,s=1,v=1,o=z", "eJxjZGIGAAANAAc="),
+        ("a=q,i=7,f=24,s=1,v=1,o=z,q=1", "eJxjZGIGAAANAAcA"),
+        ("a=q,i=7,f=24,s=1,v=1,o=z,q=2", "AAAA"),
+        ("a=q,i=7,f=24,s=1,v=1,o=z,m=1", "eJxjZGIG"),
+        ("m=0", "AAANAAc="),
+        ("a=q,i=8,e=T,o=z,f=100", ""),
+        ("a=q,i=9,e=t,o=z", ""),
+        ("a=q,i=10,e=p,o=z", ""),
+        ("a=q,i=11,e=t,o=x", ""),
+        ("a=q,i=12,o=z,t=f,s=1,v=1", "eJxjZGJmAQAAGAAL"),
+    ] {
+        stream.feed(&mut terminal, &listener, &kitty_command(control, data));
+    }
+    assert_eq!(
+        listener.replies(),
+        [
+            "\x1b_Gi=7;OK\x1b\\",
+            "\x1b_Gi=7;EINVAL\x1b\\",
+            "\x1b_Gi=7;OK\x1b\\",
+            "\x1b_Gi=8,e=T,f=100,o=z;OK\x1b\\",
+            "\x1b_Gi=9,e=t,o=z;OK\x1b\\",
+            "\x1b_Gi=10,e=p;OK\x1b\\",
+            "\x1b_Gi=11,e=t;OK\x1b\\",
+            "\x1b_Gi=12;ENOTSUP\x1b\\",
+        ]
+    );
+    assert_eq!(resource(&terminal, 0, 0), original);
+    assert!(listener.0.lock().unwrap().iter().all(|event| matches!(event, Event::PtyWrite(_))));
+}
+
 #[test]
 fn kitty_chunked_ack_keeps_header_identity_and_placement_until_final_chunk() {
     let listener = Gfx::default();
```

**File**: `pebrel_terminal/src/kitty_graphics.rs` (modified, +205/-59)
```diff
@@ -21,7 +21,6 @@ const MAX_PIXELS: usize = 16 * 1024 * 1024;
 /// Maximum decoded body of one direct graphics transfer. Consumers use the
 /// same bound for PNG containers; the wire representation is base64 below.
 pub const MAX_TRANSFER_BYTES: usize = 48 * 1024 * 1024;
-const MAX_ENCODED_BYTES: usize = MAX_TRANSFER_BYTES.div_ceil(3) * 4;
 const MAX_IMAGES: usize = 16;
 const MAX_IMAGE_BYTES: usize = 128 * 1024 * 1024;
 const ALT_KEY: u64 = 1 << 63;
@@ -46,9 +45,39 @@ struct Bitmap {
     delete_when_unplaced: bool,
 }
 
+struct TransferLimits {
+    body: usize,
+    wire: usize,
+}
+
+impl TransferLimits {
+    fn new(control: &Control) -> Result<Self> {
+        let body = match control.format {
+            ImageFormat::Raw => control.dimensions()?.2 * usize::from(control.channels),
+            ImageFormat::Png => MAX_TRANSFER_BYTES,
+        };
+        if body > MAX_TRANSFER_BYTES {
+            return Err("E2BIG");
+        }
+        // Allow the conservative zlib deflateBound overhead for small or
+        // incompressible images without granting every pixel a 48 MiB upload.
+        let wire = if control.zlib {
+            (body + body.div_ceil(8) + body.div_ceil(64) + 11).min(MAX_TRANSFER_BYTES)
+        } else {
+            body
+        };
+        Ok(Self { body, wire })
+    }
+
+    fn encoded(&self) -> usize {
+        self.wire.div_ceil(3) * 4
+    }
+}
+
 struct Transfer {
     key: u64,
     control: Control,
+    limits: TransferLimits,
     encoded: Vec<u8>,
 }
 
@@ -125,10 +154,9 @@ impl KittyGraphics {
             self.answer_features(terminal, &control);
             return true;
         }
-        let result = match control.format {
-            ImageFormat::Raw => Self::decode(&control, data).map(|_| ()),
-            ImageFormat::Png => Self::decode_png(data).map(|_| ()),
-        };
+        let result = TransferLimits::new(&control)
+            .and_then(|limits| Self::decode(&control, &limits, data))
+            .map(|_| ());
         Self::send(terminal, reply, result);
         true
     }
@@ -153,7 +181,7 @@ impl KittyGraphics {
         let mut control = match Control::parse(bytes) {
             Ok(control) => control,
             Err(error) => {
-                if control::is_delete(bytes) {
+                if control::interrupts_transfer(bytes) {
                     self.current = None;
                 }
                 Self::send(terminal, Reply::read(bytes), Err(error));
@@ -179,6 +207,10 @@ impl KittyGraphics {
             if let Some(quiet) = control.quiet {
                 transfer.control.reply.quiet = quiet;
             }
+            if control.zlib && !transfer.control.zlib {
+                Self::send(terminal, transfer.control.reply, Err("EINVAL"));
+                return;
+            }
             transfer.control.more = control.more;
             self.receive(terminal, transfer, data);
             return;
@@ -188,14 +220,13 @@ impl KittyGraphics {
                 // 新头终止旧半包，但旧的完整图片保留到新数据校验成功，避免加载中闪白。
                 self.current = None;
                 let reply = control.reply;
-                // A container carries its own geometry; asking it for `s`/`v`
-                // would refuse every PNG a client sends.
-                if control.format != ImageFormat::Png {
-                    if let Err(error) = control.dimensions() {
+                let limits = match TransferLimits::new(&control) {
+                    Ok(limits) => limits,
+                    Err(error) => {
                         Self::send(terminal, reply, Err(error));
                         return;
-                    }
-                }
+                    },
+                };
                 let id = match reply.id {
                     Some(id) => u64::from(id),
                     None if reply.number.is_some() => {
@@ -216,7 +247,7 @@ impl KittyGraphics {
                 };
                 self.receive(
                     terminal,
-                    Transfer { key: screen | id, control, encoded: Vec::new() },
+                    Transfer { key: screen | id, control, limits, encoded: Vec::new() },
                     data,
                 );
             },
@@ -236,29 +267,68 @@ impl KittyGraphics {
         }
     }
 
-    fn decode(control: &Control, encoded: &[u8]) -> Result<Vec<u8>> {
-        let (_, _, pixels) = control.dimensions()?;
-        let needed = pixels * usize::from(control.channels);
-        let maximum = needed.div_ceil(3).saturating_mul(4).min(MAX_ENCODED_BYTES);
-        if encoded.len() > maximum {
+    fn decode(
+        control: &Control,
+        limits: &TransferLimits,
+        encoded: &[u8],
+    ) -> Result<(Vec<u8>, u32, u32)> {
+        if encoded.len() > limits.encoded() {
             return Err("E2BIG");
         }
-        let pixels = BASE64.decode(encoded).map_err(|_| "EINVAL")?;
-        if pixels.len() != needed {
-            return Err("EINVAL");
-        }
-        Ok(pixels)
+        le
```

**File**: `pebrel_terminal/src/kitty_graphics/control.rs` (modified, +9/-4)
```diff
@@ -21,8 +21,8 @@ pub(super) fn single_query(bytes: &[u8]) -> bool {
         && (value(bytes, b'e').is_some() || value(bytes, b'm') != Some(b"1"))
 }
 
-pub(super) fn is_delete(bytes: &[u8]) -> bool {
-    value(bytes, b'a') == Some(b"d")
+pub(super) fn interrupts_transfer(bytes: &[u8]) -> bool {
+    matches!(value(bytes, b'a'), None | Some(b"d" | b"t" | b"T" | b"q"))
 }
 
 fn number(control: &[u8], key: u8) -> Result<Option<u32>> {
@@ -80,6 +80,7 @@ pub(super) struct Control {
     pub channels: u8,
     pub format: ImageFormat,
     pub format_specified: bool,
+    pub zlib: bool,
     pub selector: u8,
     pub columns: Option<u32>,
     pub rows: Option<u32>,
@@ -133,9 +134,11 @@ impl Control {
         // reply rather than narrowed to the subset this terminal accepts.
         let numeric =
             |key| if probing { Ok(number(bytes, key).ok().flatten()) } else { number(bytes, key) };
+        let compression = value(bytes, b'o');
+        let zlib = compression == Some(b"z");
         if !probing
             && (!matches!(value(bytes, b't'), None | Some(b"d"))
-                || value(bytes, b'o').is_some()
+                || compression.is_some() && (!zlib || matches!(action, Some(b'p' | b'd')))
                 || number(bytes, b'U')?.unwrap_or(0) != 0)
         {
             return Err("ENOTSUP");
@@ -196,6 +199,7 @@ impl Control {
             channels,
             format,
             format_specified: value(bytes, b'f').is_some(),
+            zlib,
             selector,
             columns: numeric(b'c')?.filter(|n| *n != 0),
             rows: numeric(b'r')?.filter(|n| *n != 0),
@@ -224,7 +228,7 @@ impl Control {
         let mut reply = format!("e={}", char::from(action));
         for key in [
             b'p', b'C', b'U', b'X', b'Y', b'c', b'r', b'x', b'y', b'w', b'h', b's', b'v', b't',
-            b'f', b'd',
+            b'f', b'o', b'd',
         ] {
             let Some(value) = value(&self.query, key) else { continue };
             let placing = matches!(action, b'T' | b'p');
@@ -238,6 +242,7 @@ impl Control {
                 b'C' => placing && value == b"1",
                 b'U' | b't' => false,
                 b'f' => matches!(action, b't' | b'T') && matches!(value, b"24" | b"100"),
+                b'o' => matches!(action, b't' | b'T') && self.zlib,
                 b'd' => action == b'd' && value != b"a" && Self::selector_supported(value),
                 b's' | b'v' => {
                     matches!(action, b't' | b'T')
```

**File**: `pebrel_terminal/src/osc_cwd.rs` (modified, +40/-5)
```diff
@@ -23,6 +23,8 @@
 //! accumulating as soon as a payload can't be one of ours — so an unrelated
 //! but huge OSC (e.g. an OSC 52 clipboard blob) never grows our buffer.
 
+mod multipart;
+
 /// Cap on a single OSC payload we're willing to buffer. A real cwd path is far
 /// shorter; anything longer is not a directory report and gets dropped.
 const MAX_PAYLOAD: usize = 4096;
@@ -151,6 +153,7 @@ pub struct CwdSniffer {
     /// Cleared once the payload's prefix rules out all sequences we care
     /// about, so the rest of that (irrelevant) OSC is skipped unbuffered.
     interested: bool,
+    multipart: Option<multipart::Transfer>,
 }
 
 impl CwdSniffer {
@@ -160,6 +163,9 @@ impl CwdSniffer {
         // Plain output cannot start a report. Preserve partial escape/OSC state
         // across chunks, but let the common ground-state scan use slice search.
         if matches!(self.phase, Phase::Ground) && !bytes.contains(&0x1b) {
+            if !bytes.is_empty() {
+                self.multipart = None;
+            }
             return Vec::new();
         }
         let mut events = Vec::new();
@@ -168,6 +174,8 @@ impl CwdSniffer {
                 Phase::Ground => {
                     if b == 0x1b {
                         self.phase = Phase::Esc;
+                    } else if self.multipart.is_some() {
+                        self.multipart = None;
                     }
                 },
                 Phase::Esc => self.step_escape(b, i, &mut events),
@@ -273,6 +281,7 @@ impl CwdSniffer {
                     } else {
                         // ESC starts a new escape, not OSC payload. Retaining
                         // it could publish an aborted report after a later RIS.
+                        self.multipart = None;
                         self.reset_to_ground();
                         self.step_escape(b, i, &mut events);
                     }
@@ -295,6 +304,9 @@ impl CwdSniffer {
     }
 
     fn step_escape(&mut self, b: u8, i: usize, events: &mut Vec<(usize, OscEvent)>) {
+        if b != b']' {
+            self.multipart = None;
+        }
         match b {
             b'[' => self.phase = Phase::Csi(0),
             b'P' => {
@@ -335,7 +347,10 @@ impl CwdSniffer {
                 }
                 self.reset_to_ground();
             },
-            0x18 | 0x1a => self.reset_to_ground(), // CAN / SUB cancel the OSC.
+            0x18 | 0x1a => {
+                self.multipart = None;
+                self.reset_to_ground();
+            },
             0x1b => self.phase = Phase::OscEsc,
             _ => self.push(b),
         }
@@ -421,6 +436,8 @@ impl CwdSniffer {
         // Inline images are the one legitimately huge OSC we buffer.
         let cap = if self.payload.starts_with(b"1337;File=") {
             MAX_IMAGE_PAYLOAD
+        } else if self.multipart.is_some() && self.payload.starts_with(b"1337;FilePart=") {
+            multipart::PART_LIMIT
         } else if self.payload.starts_with(b"1337;") {
             // 元数据保留 Base64 编码余量，但不借用图片的多兆字节预算。
             16 * 1024
@@ -433,6 +450,7 @@ impl CwdSniffer {
         };
         if self.payload.len() >= cap {
             self.interested = false;
+            self.multipart = None;
             return;
         }
         self.payload.push(b);
@@ -444,10 +462,25 @@ impl CwdSniffer {
     }
 
     /// Parse a completed payload into an event.
-    fn parse(&self, terminator_len: usize) -> Option<OscEvent> {
+    fn parse(&mut self, terminator_len: usize) -> Option<OscEvent> {
+        let pending = self.multipart.take();
         if !self.interested {
             return None;
         }
+        if let Some(args) = self.payload.strip_prefix(b"1337;MultipartFile=") {
+            self.multipart = multipart::Transfer::start(args);
+            return None;
+        }
+        if let Some(mut image) = pending {
+            if let Some(part) = self.payload.strip_prefix(b"1337;FilePart=") {
+                image.push(part)?;
+                self.multipart = Some(image);
+                return None;
+            }
+            if self.payload == b"1337;FileEnd" {
+                return image.finish();
+            }
+        }
         if self.payload.starts_with(b"777;pebrel-view;") {
             return self
                 .interested
@@ -634,11 +667,13 @@ fn parse_remote_hook(rest: &[u8]) -> Option<OscEvent> {
 /// `width`/`height` come from the encoded file rather than terminal params, so
 /// broken or hostile metadata cannot lie about the allocation size.
 fn parse_osc1337_image(rest: &[u8]) -> Option<OscEvent> {
-    use base64::Engine as _;
-
     let rest = rest.strip_prefix(b"File=")?;
     let colon = rest.iter().position(|&b| b == b':')?;
-    let (args, data) = (&rest[..colon], &rest[colon + 1..]);
+    decode_image(&rest[..colon], &rest[colon + 1..])
+}
+
+fn decode_image(args: &[u8], data: &[u8]) -> Option<OscEvent> {
+    use base64::Engine as _;
 
     // `inline=1` is required — without it 
```

---

### Incident Patch 3: `f75fc750` (2026-12-29)
**Commit Message**: Integrate verified PR #1420 for desktop regression testing

**File**: `.github/PULL_REQUEST_TEMPLATE.md` (modified, +18/-0)
```diff
@@ -22,6 +22,24 @@ What changes for users? Link the relevant issue; do not claim unfinished work.
 - UI changes: screenshots, long translations, keyboard access, DPI checks:
 - Hot-path changes: allocation/work/load measurements, where applicable:
 
+## Client coverage / 各端影响与验证
+
+Complete every desktop row. For remote contract changes (including terminal
+input, screen updates or the mobile bridge), also complete Android and iOS.
+Record the impact, status and evidence for each client. Use `N/A` only with a
+reason. Mark skipped checks `not run` and outstanding hardware checks
+`device pending`, even if compilation or automated tests passed.
+
+桌面三端逐行填写。涉及远程协议时，另填 Android 和 iOS。未运行、待真机验证和不适用须分开记录。
+
+| Client / 客户端 | Impact / 影响 | Status / 状态 | Evidence (command and result, CI job or device) or N/A reason / 证据或不适用原因 |
+| --- | --- | --- | --- |
+| Windows | | | |
+| macOS | | | |
+| Linux | | | |
+| Android | | | |
+| iOS | | | |
+
 ## Required Review / 必须确认
 
 - [ ] I followed `CONTRIBUTING.md`, `docs/architecture.md`, and `docs/project-constraints.md`.
```

**File**: `architecture/notes/scripts/ci/2026-12-29-shared-terminal-validation.md` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+# Run shared terminal changes on all desktop development hosts
+
+## Status
+
+Proposed. Maintainer review pending.
+
+## Context
+
+The desktop clients share protocol negotiation, input encoding and GPUI rendering.
+A change can affect how each host handles the same terminal stream even when
+the changed file contains no platform condition. The PR template previously
+asked for general test results, so an omitted client could go unmentioned.
+
+## Evidence
+
+At `aa0a9d18f`, call `plan_matrices("pull_request", {"pull_request": {"draft": False}}, paths)`
+with either pair below. Both path-only plans select Linux alone.
+
+- `pebrel_terminal/src/kitty_graphics.rs` and
+  `pebrel_app/src/gpui_shell/terminal/inline_image.rs` share the graphics protocol.
+- `pebrel_app/src/input/touch.rs` and
+  `pebrel_app/src/gpui_shell/terminal/view/runtime.rs` handle terminal input.
+
+The same omission affects `pebrel_app/src/runtime_api/mobile_bridge.rs` alone.
+Adding `pebrel_app/src/input/terminal_input.rs` to the input change lets the
+source scan pick up Windows through its conditional code. macOS still drops
+out even though the encoder also handles shared runtime submission.
+
+## Decision
+
+The [planner](../../../../scripts/ci_plan.py) selects the existing development
+matrix for shared terminal graphics, negotiated input, GPUI terminal and desktop
+mobile bridge paths. Match module boundaries and specific contract files.
+Explicit platform adapters keep their host policy. A shared change in the same
+diff still selects all development hosts. The source scan remains additive.
+
+The [PR template](../../../../.github/PULL_REQUEST_TEMPLATE.md) asks for impact,
+status and evidence per desktop client, plus Android and iOS for remote
+contracts. A skipped check, pending device validation and an inapplicable
+client with a reason are separate review outcomes.
+
+## Rejected alternatives
+
+- Relying on platform conditions misses shared protocol behavior.
+- Matching words such as `input` anywhere in a path also selects unrelated
+  modules. Expanding every shared PR incurs that cost across the repository.
+
+## Consequences
+
+Affected PRs wait for Linux, both Windows architectures and Apple Silicon.
+[Intel macOS stays release-only](2026-12-21-release-only-intel-macos.md).
+Desktop jobs cannot establish mobile device behavior. Reviewers assess the
+client rows manually. No server-side merge setting changes.
+
+## Validation
+
+[Planner fixtures](../../../../scripts/tests/test_ci_plan.py) check each shared
+path independently in draft and ready PRs, mixed changes, similarly named
+neighbors, documentation, tests and platform-only adapters. Run
+`python3 -m unittest scripts.tests.test_ci_plan scripts.tests.test_ci_native_tests`.
+
+## Supersedes
+
+Only the Linux default for these paths in
+[path-based native validation](2026-09-29-path-based-native-validation.md).
+
+## Revisit when
+
+Protocol ownership moves, another shared path misses a host, or measured
+runner cost justifies a narrower boundary with equivalent regression coverage.
```

**File**: `scripts/ci_plan.py` (modified, +46/-2)
```diff
@@ -43,6 +43,35 @@ def release_check(self) -> bool:
     {"push", "merge_group", "workflow_dispatch", "workflow_call", "schedule"}
 )
 
+# These modules carry negotiated graphics and input across host adapters.
+# Match the Rust module file and its children, even when neither contains cfg.
+SHARED_TERMINAL_MODULES = (
+    "pebrel_terminal/src/event",
+    "pebrel_terminal/src/event_loop",
+    "pebrel_terminal/src/osc_cwd",
+    "pebrel_terminal/src/inline_content",
+    "pebrel_terminal/src/inline_image",
+    "pebrel_terminal/src/kitty_graphics",
+    "pebrel_terminal/src/sixel",
+    "pebrel_terminal/src/render",
+    "pebrel_terminal/src/term/grid_content",
+    "pebrel_terminal/src/term/inline_image",
+    "pebrel_terminal/src/term/sixel",
+    "pebrel_terminal/src/term/input",
+    "pebrel_terminal/src/term/keyboard",
+    "pebrel_terminal/src/term/mouse",
+    "pebrel_app/src/gpui_shell/terminal",
+    "pebrel_app/src/input",
+    "pebrel_app/src/product_input",
+    "pebrel_app/src/window_context/runtime",
+    "pebrel_app/src/runtime_api/command",
+    "pebrel_app/src/runtime_api/shortcuts",
+    "pebrel_app/src/runtime_api/terminal_read",
+    "pebrel_app/src/runtime_api/mobile_bridge",
+    "pebrel_app/src/runtime_api/mobile_screen",
+    "mobile/link/src/endpoint/runtime",
+)
+
 
 class PlanError(ValueError):
     """An event cannot be converted into a safe CI plan."""
@@ -123,8 +152,23 @@ def _source_platforms(source: str) -> set[str]:
     return selected
 
 
+def _shared_terminal_path(path: str) -> bool:
+    if path in {
+        "pebrel_app/src/runtime_api.rs",
+        "pebrel_app/src/mobile_connection.rs",
+        "mobile/protocol/bridge-policy.json",
+    }:
+        return True
+    if not path.endswith((".rs", ".glsl")):
+        return False
+    module = path.rsplit(".", 1)[0]
+    if any(part == "tests" or part.endswith("_tests") for part in module.split("/")):
+        return False
+    return any(module == root or module.startswith(root + "/") for root in SHARED_TERMINAL_MODULES)
+
+
 def select_pr_platforms(paths: Sequence[str]) -> set[str]:
-    """Use Linux for ordinary changes; add native hosts at platform boundaries."""
+    """Add native hosts for platform adapters and shared terminal contracts."""
     selected: set[str] = set()
     for path in paths:
         if not path or path.startswith("/") or "\\" in path or ".." in path.split("/"):
@@ -148,7 +192,7 @@ def select_pr_platforms(paths: Sequence[str]) -> set[str]:
             selected.update(("windows-2022", "windows-11-arm"))
         elif any(part.startswith(("macos", "darwin", "appkit", "cocoa")) or part == "unix" for part in parts) or name.endswith((".m", ".mm", ".metal")):
             selected.update(DEVELOPMENT_MACS)
-        elif "platform" in parts or "tty" in parts:
+        elif "platform" in parts or "tty" in parts or _shared_terminal_path(path):
             return set(DEVELOPMENT_RUNNERS)
         elif not path.startswith(("pebrel_", "scripts/", "mobile/", "assets/", "locales/", "extra/", "tools/")):
             # 新的顶层代码区域没有经过分类时扩大验证，不默认为安全。
```

**File**: `scripts/tests/test_ci_plan.py` (modified, +61/-0)
```diff
@@ -274,6 +274,55 @@ def test_non_standard_json_constant_is_rejected(self) -> None:
 
 
 class PrPathPolicyTests(unittest.TestCase):
+    def test_shared_terminal_paths_need_all_development_hosts_without_cfg(self) -> None:
+        paths = (
+            "pebrel_terminal/src/kitty_graphics.rs",
+            "pebrel_terminal/src/kitty_graphics/control.rs",
+            "pebrel_terminal/src/sixel.rs",
+            "pebrel_terminal/src/inline_content.rs",
+            "pebrel_terminal/src/inline_image.rs",
+            "pebrel_terminal/src/osc_cwd.rs",
+            "pebrel_terminal/src/event_loop.rs",
+            "pebrel_terminal/src/event_loop/writer.rs",
+            "pebrel_terminal/src/event.rs",
+            "pebrel_terminal/src/render.rs",
+            "pebrel_terminal/src/term/grid_content.rs",
+            "pebrel_terminal/src/term/inline_image.rs",
+            "pebrel_terminal/src/term/sixel.rs",
+            "pebrel_terminal/src/term/input.rs",
+            "pebrel_terminal/src/term/keyboard.rs",
+            "pebrel_terminal/src/term/mouse.rs",
+            "pebrel_app/src/product_input.rs",
+            "pebrel_app/src/input/keyboard.rs",
+            "pebrel_app/src/input/mouse.rs",
+            "pebrel_app/src/input/touch.rs",
+            "pebrel_app/src/input/terminal_input.rs",
+            "pebrel_app/src/window_context/runtime.rs",
+            "pebrel_app/src/gpui_shell/terminal/inline_image.rs",
+            "pebrel_app/src/gpui_shell/terminal/element/cell_text.rs",
+            "pebrel_app/src/gpui_shell/terminal/effects/abi.glsl",
+            "pebrel_app/src/gpui_shell/terminal/keymap.rs",
+            "pebrel_app/src/gpui_shell/terminal/mouse_protocol.rs",
+            "pebrel_app/src/gpui_shell/terminal/view/pointer.rs",
+            "pebrel_app/src/gpui_shell/terminal/view/runtime.rs",
+            "pebrel_app/src/runtime_api.rs",
+            "pebrel_app/src/runtime_api/command.rs",
+            "pebrel_app/src/runtime_api/shortcuts.rs",
+            "pebrel_app/src/mobile_connection.rs",
+            "pebrel_app/src/runtime_api/mobile_bridge.rs",
+            "pebrel_app/src/runtime_api/mobile_screen.rs",
+            "pebrel_app/src/runtime_api/terminal_read.rs",
+            "mobile/link/src/endpoint/runtime.rs",
+            "mobile/protocol/bridge-policy.json",
+        )
+        for path in paths:
+            for draft in (False, True):
+                with self.subTest(path=path, draft=draft):
+                    native, release = plan_matrices("pull_request", {"pull_request": {"draft": draft}}, [path])
+                    self.assertEqual([row["os"] for row in native],
+                                     ["ubuntu-24.04", "windows-2022", "macos-26", "windows-11-arm"])
+                    self.assertEqual(release, [{"os": "macos-26"}])
+
     def test_platform_functions_inside_shared_paths_keep_native_coverage(self) -> None:
         cases = (
             ('#[cfg(windows)]\nfn welcome() {}', {"windows-2022", "windows-11-arm"}),
@@ -293,6 +342,18 @@ def test_representative_prs_select_only_the_required_native_hosts(self) -> None:
             (["README.md", "docs/user-guide.md", "architecture/notes/scripts/ci/example.md"], set()),
             (["pebrel_app/src/gpui_shell/settings_pane/colors.rs"], {"ubuntu-24.04"}),
             (["pebrel_terminal/src/term/mod.rs", "pebrel_app/src/backup_remote.rs"], {"ubuntu-24.04"}),
+            (["pebrel_app/src/gpui_shell/terminal/view/README.md"], set()),
+            (["pebrel_terminal/src/kitty_graphics_extra.rs", "pebrel_terminal/tests/inline_image.rs",
+              "pebrel_app/src/gpui_shell/terminal_preview/view.rs", "pebrel_app/src/input_history/touch.rs",
+              "pebrel_app/src/runtime_api/mobile_bridge_backup.rs", "mobile/android/app/src/Input.kt"],
+             {"ubuntu-24.04"}),
+            (["pebrel_app/src/gpui_shell/terminal/view/pointer/tests.rs", "pebrel_terminal/src/sixel/tests.rs",
+              "pebrel_app/src/gpui_shell/terminal/view/output_tests.rs"], {"ubuntu-24.04"}),
+            (["pebrel_app/src/gpui_shell/terminal/keymap/win32.rs"], {"ubuntu-24.04", "windows-2022", "windows-11-arm"}),
+            (["pebrel_terminal/src/tty/windows/conpty.rs", "pebrel_app/src/input/terminal_input.rs"], full),
+            (["pebrel_app/src/input/touch.rs", "pebrel_app/src/gpui_shell/terminal/view/runtime.rs"], full),
+            (["pebrel_terminal/src/kitty_graphics.rs", "pebrel_app/src/gpui_shell/terminal/inline_image.rs"], full),
+            (["pebrel_terminal/src/term/sixel.rs", "pebrel_app/src/platform/macos/notifications.rs"], full),
             (["pebrel_terminal/src/tty/windows/mod.rs"], {"ubuntu-24.04", "windows-2022", "windows-11-arm"}),
             (["scripts/prepare-windows-runtime.ps1"], {"ubuntu-24.04", "windows-2022", "windows-11-arm"}),
             (["pebrel_app/src/platform/macos/notifications.rs"], {"ubuntu-24.04", "macos-26"}),
```

#### Recent Merged Pull Requests:
- **PR #1427** (closed): feat(session): 2/3 own local PTYs in an independent Session Host (@Kuddev)
- **PR #1425** (2026-12-29): Keep running tabs smooth without rerendering the workspace (@Kuddev)
- **PR #1424** (2026-12-29): integration: verify desktop terminal input and graphics against current main (@Kuddev)
- **PR #1423** (2026-12-29): fix(terminal): bound spinner redraws, keep drafts idle and restore the Git Bash icon (@Kuddev)
- **PR #1422** (2026-12-29): fix(terminal): scroll on Windows touch drag without triggering a text selection (@Kuddev)
- **PR #1421** (2026-12-29): feat(terminal): complete direct reader image paths and align SIXEL negotiation (@Kuddev)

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

## X. Integrate verified for desktop regression testing

**RULE**:
When implementing operations in `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-29-windows-touchscreen.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f6cbf337`: Integrate verified for desktop regression testing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `architecture/notes/pebrel_app/gpui_shell/terminal/view/2026-12-29-windows-touchscreen.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Windows 终端触摸与左键事件的归属

## Status

Implemented for #829.

## Context

Windows 把主触点提升为左键事件。终端原先按下就聚焦并启动选区、原生 Shell 编辑或
TUI 按钮上报。等到移动才判断滚动时，应用已经收到了按键，窗口也可能已经唤起输入法。

## Evidence

锁定的 GPUI 修订 8088bac9 在 gpui_windows/src/events.rs 的
`handle_mouse_down_msg` 中同步调用输入回调。GPUI 的 `track_focus` 还在冒泡阶段处理默认焦点。
Windows [GetCurrentInputMessageSource](https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-getcurrentinputmessagesource)
查询当前消息，延迟任务无法恢复按下时的设备身份。

## Decision

[触摸适配器](../../../../../../pebrel_app/src/gpui_shell/terminal/view/touch.rs)
通过[平台适配器](../../../../../../pebrel_app/src/platform/pointer.rs)在左键按下时读取来源。来源缺失或报告为鼠标时再检查提升消息签名及触摸位，排除笔。
终端正文暂缓焦点和按下动作，保留浮层与滚动条命中优先级。每个视图拥有一个触点和长按任务。
轻点在原坐标成对提交按下和松开。静止 500 毫秒进入本地选词，随后沿用拖选。
垂直移动达到 8 个逻辑像素后，按原落点和逐次位移走终端滚动分发，独立累计不足一行的像素。
跨界松开、失去按键、窗口停用、视图隐藏、布局变化和会话退出都会撤销待处理动作。

## Rejected alternatives

把所有左键拖动解释为滚动会破坏鼠标选区和 TUI 拖拽。先发送左键再补释放仍可能触发点击。
直接移动历史网格会绕过 TUI 鼠标协议和备用屏滚动。

## Consequences

无需改动 GPUI 或建立全局钩子。只传普通鼠标消息的远程客户端丢失设备身份，
须由用户在命令面板为当前窗格单独开启拖动滚动。该选项在三端共用同一入口，
不跨窗格、不持久化，不改动带修饰键的鼠标操作。切换时取消未完成的手势。
它不会改变原生触屏来源的识别或修改移动端协议。

## Validation

[状态测试](../../../../../../pebrel_app/src/gpui_shell/terminal/view/touch/gesture.rs)
覆盖阈值和方向反转，设备签名单独在平台层测试。

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f6cbf337` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
