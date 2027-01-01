# Domain G — Architecture Intelligence: Architecture Intelligence: kuddev-pebrel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T20:36:58.202Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T20:36:58.202Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuddev-pebrel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuddev-pebrel-learnings.md`  
> **Source**: github ([https://github.com/Kuddev/pebrel](https://github.com/Kuddev/pebrel))  
> **Source Version**: `5328c6bb`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T20:36:32.456Z  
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
> **Harvest Timestamp**: 2027-01-01T20:36:32.450Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kuddev/pebrel`
- **Description**: A fast, GPU-accelerated cross-platform terminal, SSH workspace, and native home for AI CLI workflows, written in Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4248 stars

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

### Incident Patch 1: `f8e20678` (2026-12-31)
**Commit Message**: Merge pull request #1437 from Kuddev/fix/terminal-wrapped-link-20261231

fix(terminal): open wrapped links from either row and exclude shell quotes

**File**: `architecture/notes/pebrel_app/display/hint/2026-12-31-terminal-link-margins.md` (added, +66/-0)
```diff
@@ -0,0 +1,66 @@
+# Clickable cells across terminal layout margins
+
+## Status
+
+Proposed for shared desktop terminal hints.
+
+## Context
+
+An application can print one path through an automatic terminal wrap or paint
+it in separate, padded rows. The latter lacks a WRAPLINE flag. The existing
+table logic relies on borders that plain command output does not have. Shell
+quotes next to unmatched closing parentheses can also leak into an open target.
+
+## Evidence
+
+The old matcher returned `E:/'` for `disk_usage('E:/').free`, including the
+quote in the dashed range. After stepping over an unmatched closing bracket,
+postprocessing inspected the discarded bracket instead of the preceding cell.
+The original default path pattern also required a character after the separator
+inside quotes. Real terminal fixtures reproduce both that suffix and the missing
+second-row dash on an independently painted continuation.
+
+## Decision
+
+Use the same mouse match traversal for persistent dashes and pointer hits. The
+built-in grammar may continue HTTP(S), file URIs and already recognized local
+paths only at the physical right edge (allowing two padding cells), with
+consistent left padding, a matching closing quote or path/query evidence. A
+regular adjacent line is not evidence on its own. Do not extend an unquoted web
+origin with a sibling name. Bound hard-row discovery to 32 fragments and 64 KiB;
+exclude incomplete over-budget targets. Keep the visible ranges separate from
+the target text, including for a prefix just above the visible viewport. Check
+membership in the actual fragments on release and revalidate against the current
+grid before activation. The terminal core, PTY bytes, normal text selection,
+custom regex grammar and OSC 8 targets do not change.
+
+## Rejected alternatives
+
+Trimming the final launch argument leaves incorrect dashes and clickable quotes.
+Joining hard newlines globally merges unrelated output and changes ordinary
+search. Inserting a slash or following the shortest preview invents a target.
+
+## Consequences
+
+There is no infallible way to infer arbitrary hard wraps from plain text. A
+short ambiguous word may remain separate. Explicit OSC 8 links and native soft
+wraps remain preferable. The added scan inspects a bounded margin before doing
+continuation work and does not touch the filesystem.
+
+## Validation
+
+[Grid cases](../../../../../pebrel_app/src/display/hint/wrapped_tests.rs) check
+quoted roots, punctuation, visible suffixes, independent targets, budgets and
+redraw. [Pointer tests](../../../../../pebrel_app/src/gpui_shell/terminal/view/pointer/tests.rs)
+exercise the real gesture with a deterministic copy action instead of launching
+an external handler.
+
+## Supersedes
+
+None. Extends the [table decision](2026-10-15-table-link-continuations.md)
+without relaxing ordinary hard-line boundaries for generic search.
+
+## Revisit when
+
+New producer recordings identify a different layout boundary or native link
+identity becomes available.
```

**File**: `pebrel_app/src/config/ui_config.rs` (modified, +14/-2)
```diff
@@ -39,8 +39,8 @@ use crate::config::window::WindowConfig;
 #[rustfmt::skip]
 pub const DEFAULT_HINT_REGEX: &str = "(?:\
     (?m:^[a-z0-9_.-]+@[a-z0-9_.-]+:/[^\u{0000}-\u{001F}\u{007F}-\u{009F}<>\"\\s`]*[$#])|\
-    \"(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}\"\\r\\n]+\"|\
-    '(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}'\\r\\n]+'|\
+    \"(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}\"\\r\\n]*\"|\
+    '(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}'\\r\\n]*'|\
     \\[[^\u{0000}-\u{001F}\u{007F}-\u{009F}\r\n\\]]+\\]\\((?:[^\u{0000}-\u{001F}\u{007F}-\u{009F}\r\n()]|\\([^\u{0000}-\u{001F}\u{007F}-\u{009F}\r\n()]*\\))+\\)|\
     (ipfs:|ipns:|magnet:|mailto:|gemini://|gopher://|https://|http://|news:|file:|git://|ssh:|ftp://)[^\u{0000}-\u{001F}\u{007F}-\u{009F}<>\"\\s{-}\\^⟨⟩`，。；：！？、\\\\]+|\
     (?:(?-u:\\b)[a-z]:[/\\\\]|\\\\\\\\)[^\u{0000}-\u{001F}\u{007F}-\u{009F}<>\"\\s{-}\\^⟨⟩`*?:，。；：！？、]+|\
@@ -544,6 +544,18 @@ pub struct HintMouse {
 pub struct LazyRegex(Arc<Mutex<LazyRegexVariant>>);
 
 impl LazyRegex {
+    /// Compile and identify the grammar under one lock. Continuations are an
+    /// extension of the built-in mouse hints, never of user-provided regexes.
+    pub(crate) fn with_hint_pattern<T>(
+        &self,
+        f: impl FnOnce(&mut RegexSearch, bool) -> T,
+    ) -> Option<T> {
+        let mut variant = self.0.lock().unwrap_or_else(|lock| lock.into_inner());
+        let builtin = matches!(&*variant,
+            LazyRegexVariant::Pattern(s) | LazyRegexVariant::Compiled(s, _) if s == DEFAULT_HINT_REGEX);
+        variant.compiled().map(|regex| f(regex, builtin))
+    }
+
     /// Execute a function with the compiled regex DFAs as parameter.
     pub fn with_compiled<T, F>(&self, f: F) -> Option<T>
     where
```

**File**: `pebrel_app/src/display/hint.rs` (modified, +139/-80)
```diff
@@ -19,6 +19,13 @@ use crate::config::ui_config::{Hint, HintAction};
 #[path = "hint/table.rs"]
 mod table;
 
+#[path = "hint/wrapped.rs"]
+mod wrapped;
+
+#[cfg(test)]
+#[path = "hint/wrapped_tests.rs"]
+mod wrapped_tests;
+
 /// Maximum number of linewraps followed outside of the viewport during search highlighting.
 pub const MAX_SEARCH_LINES: usize = 100;
 
@@ -170,7 +177,7 @@ impl HintState {
                 .as_ref()
                 .and_then(|link| repair_hyperlink_uri_in_term(term, &bounds, link))
                 .map(Arc::from);
-            Some(HintMatch { bounds, hyperlink, repaired_uri, table_link: None, hint })
+            Some(HintMatch { bounds, hyperlink, repaired_uri, fragmented: None, hint })
         } else {
             // Store character to preserve the selection.
             self.keys.push(c);
@@ -198,6 +205,20 @@ impl HintState {
     }
 }
 
+/// Layout padding and table borders are not clickable and do not belong in the target.
+#[derive(Clone, Debug, PartialEq, Eq)]
+struct FragmentedLink {
+    fragments: Vec<Match>,
+    target: String,
+    complete: bool,
+}
+
+impl FragmentedLink {
+    fn contains(&self, point: Point) -> bool {
+        self.fragments.iter().any(|range| range.contains(&point))
+    }
+}
+
 /// Hint match which was selected by the user.
 #[derive(PartialEq, Eq, Debug, Clone)]
 pub struct HintMatch {
@@ -210,7 +231,7 @@ pub struct HintMatch {
     /// Repaired URI when an OSC 8 local `file:` link contains UTF-8 replacement corruption.
     repaired_uri: Option<Arc<str>>,
 
-    table_link: Option<table::TableLink>,
+    fragmented: Option<FragmentedLink>,
 
     /// Hint which triggered this match.
     hint: Arc<Hint>,
@@ -220,11 +241,13 @@ impl HintMatch {
     #[inline]
     pub fn should_highlight(&self, point: Point, pointed_hyperlink: Option<&Hyperlink>) -> bool {
         self.hyperlink.as_ref() == pointed_hyperlink
-            && (self.hyperlink.is_some()
-                || self.table_link.as_ref().map_or_else(
-                    || self.bounds.contains(&point),
-                    |link| link.fragments.iter().any(|range| range.contains(&point)),
-                ))
+            && (self.hyperlink.is_some() || self.contains(point))
+    }
+
+    pub fn contains(&self, point: Point) -> bool {
+        self.fragmented
+            .as_ref()
+            .map_or_else(|| self.bounds.contains(&point), |link| link.contains(point))
     }
 
     #[inline]
@@ -274,18 +297,12 @@ impl HintMatch {
         }
 
         // Revalidate regex match.
-        let regex = self.hint.content.regex.as_ref()?;
-        if let Some(link) = &self.table_link {
-            let current = table::at(term, *link.fragments.first()?.start())?;
-            if !current.complete || current.fragments != link.fragments {
-                return None;
-            }
-            let first = current.fragments.first()?;
-            let validated = regex.with_compiled(|regex| {
-                regex_match_at(term, *first.start(), regex, self.hint.post_processing)
-            })??;
-            return (validated == *first).then(|| current.target.into());
+        if let Some(link) = &self.fragmented {
+            let (_, current) = mouse_regex_at(term, &self.hint, *self.bounds.start())?;
+            let current = current?;
+            return (current.complete && &current == link).then(|| current.target.into());
         }
+        let regex = self.hint.content.regex.as_ref()?;
         let bounds = regex.with_compiled(|regex| {
             regex_match_at(term, *self.bounds.start(), regex, self.hint.post_processing)
         })??;
@@ -363,18 +380,28 @@ impl HintLabels {
 pub fn visible_regex_match_iter<'a, T>(
     term: &'a Term<T>,
     regex: &'a mut RegexSearch,
+) -> impl Iterator<Item = Match> + 'a {
+    regex_match_iter(term, regex, false)
+}
+
+fn regex_match_iter<'a, T>(
+    term: &'a Term<T>,
+    regex: &'a mut RegexSearch,
+    with_margins: bool,
 ) -> impl Iterator<Item = Match> + 'a {
     let viewport_start = Line(-(term.grid().display_offset() as i32));
     let viewport_end = viewport_start + term.bottommost_line();
-    let mut start = term.line_search_left(Point::new(viewport_start, Column(0)));
+    let first =
+        if with_margins { wrapped::context_start(term, viewport_start) } else { viewport_start };
+    let mut start = term.line_search_left(Point::new(first, Column(0)));
     let mut end = term.line_search_right(Point::new(viewport_end, Column(0)));
     let logical_start = start;
     let logical_end = end;
     start.line = start.line.max(viewport_start - MAX_SEARCH_LINES);
     end.line = end.line.min(viewport_end + MAX_SEARCH_LINES);
 
     RegexIter::new(start, end, Direction::Right, term, regex)
-        .skip_while(move |rm| rm.end().line < viewport_start)
+        .skip_while(move |rm| rm.end().line < first)
         .take_while(move |rm| rm.start().line <= viewport_end)
         // 人工搜索限额不是 URL 的真实终点，不接受碰到限额的残缺匹配。
         .filter(mo
```

**File**: `pebrel_app/src/display/hint/table.rs` (modified, +9/-13)
```diff
@@ -3,14 +3,7 @@
 use super::*;
 use pebrel_terminal::term::cell::Flags;
 
-const MAX_TABLE_ROWS: usize = 32;
-
-#[derive(Clone, Debug, PartialEq, Eq)]
-pub(super) struct TableLink {
-    pub fragments: Vec<Match>,
-    pub target: String,
-    pub complete: bool,
-}
+use super::wrapped::MAX_ROWS;
 
 struct CellText {
     bounds: Match,
@@ -78,7 +71,7 @@ fn continuation<T>(term: &Term<T>, line: Line, left: usize) -> bool {
     })
 }
 
-pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
+pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<FragmentedLink> {
     // Like `hyperlink_at`: a hover point can lead the grid by a column/row during a resize.
     let grid = term.grid();
     if point.column.0 >= grid.columns() || point.line.0 >= grid.screen_lines() as i32 {
@@ -93,7 +86,7 @@ pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
     if anchor.0 > left + 2 {
         return None;
     }
-    for _ in 0..MAX_TABLE_ROWS {
+    for _ in 0..MAX_ROWS {
         if web_url(&first.text) {
             break;
         }
@@ -110,8 +103,11 @@ pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
     if !web_url(&first.text) {
         return None;
     }
-    let mut link =
-        TableLink { fragments: vec![first.bounds.clone()], target: first.text, complete: true };
+    let mut link = FragmentedLink {
+        fragments: vec![first.bounds.clone()],
+        target: first.text,
+        complete: true,
+    };
     let mut last = first.bounds;
     loop {
         let next_line = last.end().line + 1;
@@ -126,7 +122,7 @@ pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
             break;
         }
         // 到限额仍有续行就放弃重建，不能把一个看似合法的前缀当作完整目标。
-        if link.fragments.len() == MAX_TABLE_ROWS || link.target.len() + next.text.len() > 65_536 {
+        if link.fragments.len() == MAX_ROWS || link.target.len() + next.text.len() > 65_536 {
             link.complete = false;
             break;
         }
```

**File**: `pebrel_app/src/display/hint/wrapped.rs` (added, +209/-0)
```diff
@@ -0,0 +1,209 @@
+//! Some TUIs paint each row separately, so the terminal has no WRAPLINE flag.
+//! Require an edge plus a closing delimiter or a path-shaped continuation. Never
+//! add a guessed separator, or include either margin in the clickable ranges.
+use super::*;
+
+pub(super) const MAX_ROWS: usize = 32;
+const MAX_BYTES: usize = 64 * 1024;
+const MAX_INDENT: usize = 8;
+const RIGHT_MARGIN: usize = 2;
+
+fn supported(s: &str) -> bool {
+    ["https://", "http://", "file:"]
+        .iter()
+        .any(|prefix| s.get(..prefix.len()).is_some_and(|head| head.eq_ignore_ascii_case(prefix)))
+        || s.starts_with("~/")
+        || s.starts_with("~\\")
+        || s.starts_with("\\\\")
+        || matches!(s.as_bytes(), [drive, b':', b'/' | b'\\', ..] if drive.is_ascii_alphabetic())
+}
+
+fn at_edge<T>(term: &Term<T>, point: Point) -> bool {
+    point.column.0 + RIGHT_MARGIN >= term.last_column().0
+}
+
+fn edge<T>(term: &Term<T>, line: Line) -> Option<Point> {
+    let last = term.last_column().0;
+    (last.saturating_sub(RIGHT_MARGIN)..=last).rev().find_map(|col| {
+        let point = Point::new(line, Column(col));
+        let cell = &term.grid()[point];
+        (cell.c != ' ' || cell.flags.contains(Flags::WIDE_CHAR_SPACER)).then_some(point)
+    })
+}
+
+/// A visible suffix may have its scheme just above the viewport. Do not scan
+/// unrelated history when the preceding row has an ordinary short ending.
+pub(super) fn context_start<T>(term: &Term<T>, mut line: Line) -> Line {
+    for _ in 1..MAX_ROWS {
+        if line <= term.topmost_line() || edge(term, line - 1).is_none() {
+            break;
+        }
+        line -= 1i32;
+    }
+    line
+}
+
+fn plain_text<T>(term: &Term<T>, range: &Match) -> Option<String> {
+    let mut iter = term.grid().iter_from(*range.start());
+    loop {
+        let cell = iter.cell();
+        if cell.flags.contains(Flags::HIDDEN)
+            || cell.hyperlink().is_some()
+            || cell.c.is_control()
+            || matches!(cell.c, '│' | '┃' | '║' | '─' | '┼' | '┬' | '┴')
+        {
+            return None;
+        }
+        if iter.point() >= *range.end() {
+            break;
+        }
+        iter.next()?;
+    }
+    let text = term.bounds_to_string(*range.start(), *range.end());
+    (!text.is_empty() && !text.contains('\n')).then_some(text)
+}
+
+fn continues(prefix: &str, part: &str, standalone: bool, indented: bool) -> bool {
+    // A hard break after a host name is ambiguous. Never change the origin
+    // just because the next row begins with something like a file name.
+    if let Some((_, rest)) = prefix.split_once("://")
+        && !rest.contains(['/', '?', '#'])
+        && !part.starts_with(['/', '?', '#'])
+    {
+        return false;
+    }
+    if part.starts_with('%')
+        && !part.as_bytes().get(1..3).is_some_and(|s| s.iter().all(u8::is_ascii_hexdigit))
+    {
+        return false;
+    }
+    if part.starts_with(['/', '\\']) && prefix.ends_with(['/', '\\']) {
+        return false;
+    }
+    if part.contains('=') && !prefix.contains('?') && !part.contains('?') {
+        return false;
+    }
+    part.contains(['/', '\\', '?', '&', '#', '%'])
+        || part.rsplit_once('.').is_some_and(|(_, ext)| ext.starts_with(char::is_alphanumeric))
+        || (part.contains('=') && prefix.contains('?'))
+        || (standalone
+            && indented
+            && (prefix.ends_with(['/', '\\', '=', '&', '?', '-', '_', '.'])
+                || (part.bytes().any(|b| b.is_ascii_digit())
+                    && part.bytes().any(|b| b.is_ascii_alphabetic())))
+            && part.chars().all(|c| c.is_ascii_alphanumeric() || matches!(c, '-' | '_')))
+}
+
+fn next_fragment<T>(term: &Term<T>, line: Line, quote: Option<char>) -> Option<(Match, bool)> {
+    let left =
+        (0..term.columns().min(MAX_INDENT + 1)).find(|&i| term.grid()[line][Column(i)].c != ' ')?;
+    let mut right = None;
+    let mut closed = false;
+    for i in left..term.columns() {
+        let cell = &term.grid()[line][Column(i)];
+        if Some(cell.c) == quote {
+            closed = true;
+            break;
+        }
+        if quote.is_none()
+            && !cell.flags.contains(Flags::WIDE_CHAR_SPACER)
+            && (cell.c.is_whitespace()
+                || matches!(
+                    cell.c,
+                    '"' | '`' | '<' | '>' | '，' | '。' | '；' | '：' | '！' | '？' | '、'
+                ))
+        {
+            break;
+        }
+        if cell.c != ' ' || cell.flags.contains(Flags::WIDE_CHAR_SPACER) {
+            right = Some(i);
+        }
+    }
+    Some((Point::new(line, Column(left))..=Point::new(line, Column(right?)), closed))
+}
+
+pub(super) fn extend<T>(term: &Term<T>, matched: &Match) -> Option<FragmentedLink> {
+    let start = *matched.start();
+    let end = *matched.end();
+    if end.line >= term.bottommost_line() {
+        return None;
+    }
+    let before = start.sub(term, Boundary::Grid, 1);
+ 
```

**File**: `pebrel_app/src/display/hint/wrapped_tests.rs` (added, +186/-0)
```diff
@@ -0,0 +1,186 @@
+use super::*;
+use pebrel_terminal::event::VoidListener;
+use pebrel_terminal::term::{Config, test::TermSize};
+use pebrel_terminal::vte::ansi::{Processor, StdSyncHandler};
+
+fn grid(columns: usize, text: &str) -> Term<VoidListener> {
+    let mut term = Term::new(Config::default(), &TermSize::new(columns, 6), VoidListener);
+    Processor::<StdSyncHandler>::default().advance(&mut term, text.as_bytes());
+    term
+}
+
+fn at(row: i32, col: usize) -> Point {
+    Point::new(Line(row), Column(col))
+}
+
+fn check(term: &Term<VoidListener>, expected: &str, fragments: &[Match]) {
+    let config = UiConfig::default();
+    let ranges = visible_clickable_matches(term, &config);
+    for row in 0..term.screen_lines() as i32 {
+        for column in 0..term.columns() {
+            let point = at(row, column);
+            let linked = fragments.iter().any(|r| r.contains(&point));
+            assert_eq!(
+                ranges.iter().any(|r| r.contains(&point)),
+                linked,
+                "dash: {point:?} {expected}"
+            );
+        }
+    }
+    for fragment in fragments {
+        for point in [*fragment.start(), *fragment.end()] {
+            let hit = highlighted_at_with_mouse_override(
+                term,
+                &config,
+                point,
+                ModifiersState::CONTROL,
+                true,
+            )
+            .unwrap();
+            assert_eq!(hit.text(term).as_deref(), Some(expected), "click: {point:?}");
+            for span in fragments {
+                assert!(hit.should_highlight(*span.start(), None));
+                assert!(hit.should_highlight(*span.end(), None));
+            }
+            for gap in [
+                fragment.start().sub(term, Boundary::Grid, 1),
+                fragment.end().add(term, Boundary::Grid, 1),
+            ] {
+                if !fragments.iter().any(|r| r.contains(&gap)) {
+                    assert!(!hit.should_highlight(gap, None));
+                    assert!(
+                        highlighted_at(term, &config, gap, ModifiersState::CONTROL).is_none(),
+                        "gap: {gap:?}"
+                    );
+                }
+            }
+        }
+    }
+}
+
+#[test]
+fn shell_wrappers_are_not_part_of_the_target() {
+    for (text, expected) in [
+        ("disk_usage('E:/').free)", "E:/"),
+        (r#"disk_usage("E:\").free"#, r"E:\"),
+        ("links['https://example.org/doc?q=1']", "https://example.org/doc?q=1"),
+        ("open('https://example.org/it's_(ok)').read()", "https://example.org/it's_(ok)"),
+        (r#"read("D:/O'Brien/with space (1).txt")"#, "D:/O'Brien/with space (1).txt"),
+        ("open(D:/dir/file.txt,)", "D:/dir/file.txt"),
+    ] {
+        let start = text.find(expected).unwrap();
+        check(&grid(64, text), expected, &[at(0, start)..=at(0, start + expected.len() - 1)]);
+    }
+}
+
+#[test]
+fn soft_wrapped_urls_keep_internal_punctuation_and_exclude_the_closing_quote() {
+    let url = "https://example.org/a(b)/file?t=x&y=2";
+    let text = format!("get('{url}').read");
+    for width in [11, 16, 21, 28, 42] {
+        let end = 5 + url.len() - 1;
+        check(&grid(width, &text), url, &[at(0, 5)..=at((end / width) as i32, end % width)]);
+    }
+}
+
+#[test]
+fn padded_tui_rows_activate_only_the_text_of_each_fragment() {
+    let first = "  https://example.org/src/";
+    let second = "  very/long/path/to/file";
+    let last = "  .rs?x=1&y=2。说明";
+    let term = grid(first.len(), &format!("{first}\r\n{second}\r\n{last}"));
+    check(
+        &term,
+        "https://example.org/src/very/long/path/to/file.rs?x=1&y=2",
+        &[
+            at(0, 2)..=at(0, first.len() - 1),
+            at(1, 2)..=at(1, second.len() - 1),
+            at(2, 2)..=at(2, 12),
+        ],
+    );
+}
+
+#[test]
+fn quoted_hard_wrapped_path_retains_spaces_and_revalidates_after_redraw() {
+    let first = "  open('D:/My Project/pebrel/sr";
+    let text = format!("{first}\r\n  c/long path/file (1).rs').read");
+    let mut term = grid(first.len(), &text);
+    check(
+        &term,
+        "D:/My Project/pebrel/src/long path/file (1).rs",
+        &[at(0, 8)..=at(0, first.len() - 1), at(1, 2)..=at(1, 24)],
+    );
+    let hit =
+        highlighted_at(&term, &UiConfig::default(), at(1, 4), ModifiersState::CONTROL).unwrap();
+    term.grid_mut()[at(1, 2)].c = 'X';
+    assert!(hit.text(&term).is_none());
+}
+
+#[test]
+fn a_visible_continuation_keeps_its_scrolled_out_prefix_and_ignores_padding() {
+    let first = "  https://example.org/docs/";
+    let mut term = Term::new(Config::default(), &TermSize::new(first.len(), 2), VoidListener);
+    let source = format!("{first}\r\n  manual/install.html\r\nnext");
+    Processor::<StdSyncHandler>::default().advance(&mut term, source.as_bytes());
+    assert_eq!(term.history_size(), 1);
+    check(&term, "https://example.org/docs/manual/install.html", &[at(0, 2)..=at(0, 20)]);
+}
+
+#[test]
+
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer.rs` (modified, +1/-1)
```diff
@@ -795,7 +795,7 @@ impl TerminalView {
             && self
                 .link_grid_point(event.position)
                 .zip(self.link_hover.as_ref())
-                .is_some_and(|(point, hover)| hover.hint.bounds().contains(&point));
+                .is_some_and(|(point, hover)| hover.hint.contains(point));
         if open_link {
             self.try_open_hovered_link(window, cx);
         } else if self.copy_on_select {
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer/tests.rs` (modified, +45/-0)
```diff
@@ -477,6 +477,51 @@ fn link_gesture_opens_regex_files_and_osc8_with_or_without_mouse_reporting(
     }
 }
 
+#[gpui::test]
+fn wrapped_link_clicks_and_dashes_exclude_code_quotes_and_layout_spaces(cx: &mut TestAppContext) {
+    use pebrel_terminal::grid::Dimensions as _;
+    let (view, mut window, receiver) = link_fixture(cx, b"");
+    let first = view.update(&mut window, |view, cx| {
+        let columns = view.session.as_ref().unwrap().term.lock().columns();
+        let prefix = "https://example.org/";
+        let first = format!("{prefix}{}", "a".repeat(columns - prefix.len() - 2));
+        let wire =
+            format!("\x1b[?1003h\x1b[?1006h  {first}\r\n  /src/main.rs\r\ndisk_usage('E:/').free");
+        super::super::startup_tests::feed(view, wire.as_bytes());
+        cx.notify();
+        first
+    });
+    draw(&mut window);
+    let line_height = view.read_with(&window, |view, _| {
+        let term = view.session.as_ref().unwrap().term.lock();
+        let dashes = crate::gpui_shell::terminal::osc_links::dashed_cells(
+            &term,
+            &view.hint_config,
+            term.screen_lines(),
+            term.columns(),
+        );
+        assert!((2..14).all(|col| dashes.contains_key(&(1, col))));
+        assert!((12..15).all(|col| dashes.contains_key(&(2, col))));
+        for point in [(1, 0), (1, 1), (1, 14), (2, 11), (2, 15)] {
+            assert!(!dashes.contains_key(&point), "unexpected dash at {point:?}");
+        }
+        view.line_height
+    });
+    let full = format!("{first}/src/main.rs");
+    for (row, col, target) in [(0, 4, full.as_str()), (1, 5, full.as_str()), (2, 12, "E:/")] {
+        let mut position = cell(&view, &window, col);
+        position.y += line_height * row as f32;
+        window.update(|_, cx| {
+            cx.write_to_clipboard(gpui::ClipboardItem::new_string("before".into()))
+        });
+        window.simulate_mouse_move(position, None, link_modifiers());
+        window.simulate_mouse_down(position, MouseButton::Left, link_modifiers());
+        window.simulate_mouse_up(position, MouseButton::Left, Modifiers::default());
+        assert_eq!(clipboard(&mut window).as_deref(), Some(target));
+    }
+    assert_eq!(input_bytes(&receiver), b"");
+}
+
 #[gpui::test]
 fn plain_click_and_wrong_modifier_do_not_open_links(cx: &mut TestAppContext) {
     let (view, mut window, _) = link_fixture(cx, b"https://example.com");
```

---

### Incident Patch 2: `dbebdac4` (2026-12-31)
**Commit Message**: fix(terminal): share wrapped link targets across rows and leave shell quotes outside

**File**: `architecture/notes/pebrel_app/display/hint/2026-12-31-terminal-link-margins.md` (added, +66/-0)
```diff
@@ -0,0 +1,66 @@
+# Clickable cells across terminal layout margins
+
+## Status
+
+Proposed for shared desktop terminal hints.
+
+## Context
+
+An application can print one path through an automatic terminal wrap or paint
+it in separate, padded rows. The latter lacks a WRAPLINE flag. The existing
+table logic relies on borders that plain command output does not have. Shell
+quotes next to unmatched closing parentheses can also leak into an open target.
+
+## Evidence
+
+The old matcher returned `E:/'` for `disk_usage('E:/').free`, including the
+quote in the dashed range. After stepping over an unmatched closing bracket,
+postprocessing inspected the discarded bracket instead of the preceding cell.
+The original default path pattern also required a character after the separator
+inside quotes. Real terminal fixtures reproduce both that suffix and the missing
+second-row dash on an independently painted continuation.
+
+## Decision
+
+Use the same mouse match traversal for persistent dashes and pointer hits. The
+built-in grammar may continue HTTP(S), file URIs and already recognized local
+paths only at the physical right edge (allowing two padding cells), with
+consistent left padding, a matching closing quote or path/query evidence. A
+regular adjacent line is not evidence on its own. Do not extend an unquoted web
+origin with a sibling name. Bound hard-row discovery to 32 fragments and 64 KiB;
+exclude incomplete over-budget targets. Keep the visible ranges separate from
+the target text, including for a prefix just above the visible viewport. Check
+membership in the actual fragments on release and revalidate against the current
+grid before activation. The terminal core, PTY bytes, normal text selection,
+custom regex grammar and OSC 8 targets do not change.
+
+## Rejected alternatives
+
+Trimming the final launch argument leaves incorrect dashes and clickable quotes.
+Joining hard newlines globally merges unrelated output and changes ordinary
+search. Inserting a slash or following the shortest preview invents a target.
+
+## Consequences
+
+There is no infallible way to infer arbitrary hard wraps from plain text. A
+short ambiguous word may remain separate. Explicit OSC 8 links and native soft
+wraps remain preferable. The added scan inspects a bounded margin before doing
+continuation work and does not touch the filesystem.
+
+## Validation
+
+[Grid cases](../../../../../pebrel_app/src/display/hint/wrapped_tests.rs) check
+quoted roots, punctuation, visible suffixes, independent targets, budgets and
+redraw. [Pointer tests](../../../../../pebrel_app/src/gpui_shell/terminal/view/pointer/tests.rs)
+exercise the real gesture with a deterministic copy action instead of launching
+an external handler.
+
+## Supersedes
+
+None. Extends the [table decision](2026-10-15-table-link-continuations.md)
+without relaxing ordinary hard-line boundaries for generic search.
+
+## Revisit when
+
+New producer recordings identify a different layout boundary or native link
+identity becomes available.
```

**File**: `pebrel_app/src/config/ui_config.rs` (modified, +14/-2)
```diff
@@ -39,8 +39,8 @@ use crate::config::window::WindowConfig;
 #[rustfmt::skip]
 pub const DEFAULT_HINT_REGEX: &str = "(?:\
     (?m:^[a-z0-9_.-]+@[a-z0-9_.-]+:/[^\u{0000}-\u{001F}\u{007F}-\u{009F}<>\"\\s`]*[$#])|\
-    \"(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}\"\\r\\n]+\"|\
-    '(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}'\\r\\n]+'|\
+    \"(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}\"\\r\\n]*\"|\
+    '(?:[a-z]:[/\\\\]|\\\\\\\\|~[/\\\\])[^\u{0000}-\u{001F}\u{007F}-\u{009F}'\\r\\n]*'|\
     \\[[^\u{0000}-\u{001F}\u{007F}-\u{009F}\r\n\\]]+\\]\\((?:[^\u{0000}-\u{001F}\u{007F}-\u{009F}\r\n()]|\\([^\u{0000}-\u{001F}\u{007F}-\u{009F}\r\n()]*\\))+\\)|\
     (ipfs:|ipns:|magnet:|mailto:|gemini://|gopher://|https://|http://|news:|file:|git://|ssh:|ftp://)[^\u{0000}-\u{001F}\u{007F}-\u{009F}<>\"\\s{-}\\^⟨⟩`，。；：！？、\\\\]+|\
     (?:(?-u:\\b)[a-z]:[/\\\\]|\\\\\\\\)[^\u{0000}-\u{001F}\u{007F}-\u{009F}<>\"\\s{-}\\^⟨⟩`*?:，。；：！？、]+|\
@@ -544,6 +544,18 @@ pub struct HintMouse {
 pub struct LazyRegex(Arc<Mutex<LazyRegexVariant>>);
 
 impl LazyRegex {
+    /// Compile and identify the grammar under one lock. Continuations are an
+    /// extension of the built-in mouse hints, never of user-provided regexes.
+    pub(crate) fn with_hint_pattern<T>(
+        &self,
+        f: impl FnOnce(&mut RegexSearch, bool) -> T,
+    ) -> Option<T> {
+        let mut variant = self.0.lock().unwrap_or_else(|lock| lock.into_inner());
+        let builtin = matches!(&*variant,
+            LazyRegexVariant::Pattern(s) | LazyRegexVariant::Compiled(s, _) if s == DEFAULT_HINT_REGEX);
+        variant.compiled().map(|regex| f(regex, builtin))
+    }
+
     /// Execute a function with the compiled regex DFAs as parameter.
     pub fn with_compiled<T, F>(&self, f: F) -> Option<T>
     where
```

**File**: `pebrel_app/src/display/hint.rs` (modified, +139/-80)
```diff
@@ -19,6 +19,13 @@ use crate::config::ui_config::{Hint, HintAction};
 #[path = "hint/table.rs"]
 mod table;
 
+#[path = "hint/wrapped.rs"]
+mod wrapped;
+
+#[cfg(test)]
+#[path = "hint/wrapped_tests.rs"]
+mod wrapped_tests;
+
 /// Maximum number of linewraps followed outside of the viewport during search highlighting.
 pub const MAX_SEARCH_LINES: usize = 100;
 
@@ -170,7 +177,7 @@ impl HintState {
                 .as_ref()
                 .and_then(|link| repair_hyperlink_uri_in_term(term, &bounds, link))
                 .map(Arc::from);
-            Some(HintMatch { bounds, hyperlink, repaired_uri, table_link: None, hint })
+            Some(HintMatch { bounds, hyperlink, repaired_uri, fragmented: None, hint })
         } else {
             // Store character to preserve the selection.
             self.keys.push(c);
@@ -198,6 +205,20 @@ impl HintState {
     }
 }
 
+/// Layout padding and table borders are not clickable and do not belong in the target.
+#[derive(Clone, Debug, PartialEq, Eq)]
+struct FragmentedLink {
+    fragments: Vec<Match>,
+    target: String,
+    complete: bool,
+}
+
+impl FragmentedLink {
+    fn contains(&self, point: Point) -> bool {
+        self.fragments.iter().any(|range| range.contains(&point))
+    }
+}
+
 /// Hint match which was selected by the user.
 #[derive(PartialEq, Eq, Debug, Clone)]
 pub struct HintMatch {
@@ -210,7 +231,7 @@ pub struct HintMatch {
     /// Repaired URI when an OSC 8 local `file:` link contains UTF-8 replacement corruption.
     repaired_uri: Option<Arc<str>>,
 
-    table_link: Option<table::TableLink>,
+    fragmented: Option<FragmentedLink>,
 
     /// Hint which triggered this match.
     hint: Arc<Hint>,
@@ -220,11 +241,13 @@ impl HintMatch {
     #[inline]
     pub fn should_highlight(&self, point: Point, pointed_hyperlink: Option<&Hyperlink>) -> bool {
         self.hyperlink.as_ref() == pointed_hyperlink
-            && (self.hyperlink.is_some()
-                || self.table_link.as_ref().map_or_else(
-                    || self.bounds.contains(&point),
-                    |link| link.fragments.iter().any(|range| range.contains(&point)),
-                ))
+            && (self.hyperlink.is_some() || self.contains(point))
+    }
+
+    pub fn contains(&self, point: Point) -> bool {
+        self.fragmented
+            .as_ref()
+            .map_or_else(|| self.bounds.contains(&point), |link| link.contains(point))
     }
 
     #[inline]
@@ -274,18 +297,12 @@ impl HintMatch {
         }
 
         // Revalidate regex match.
-        let regex = self.hint.content.regex.as_ref()?;
-        if let Some(link) = &self.table_link {
-            let current = table::at(term, *link.fragments.first()?.start())?;
-            if !current.complete || current.fragments != link.fragments {
-                return None;
-            }
-            let first = current.fragments.first()?;
-            let validated = regex.with_compiled(|regex| {
-                regex_match_at(term, *first.start(), regex, self.hint.post_processing)
-            })??;
-            return (validated == *first).then(|| current.target.into());
+        if let Some(link) = &self.fragmented {
+            let (_, current) = mouse_regex_at(term, &self.hint, *self.bounds.start())?;
+            let current = current?;
+            return (current.complete && &current == link).then(|| current.target.into());
         }
+        let regex = self.hint.content.regex.as_ref()?;
         let bounds = regex.with_compiled(|regex| {
             regex_match_at(term, *self.bounds.start(), regex, self.hint.post_processing)
         })??;
@@ -363,18 +380,28 @@ impl HintLabels {
 pub fn visible_regex_match_iter<'a, T>(
     term: &'a Term<T>,
     regex: &'a mut RegexSearch,
+) -> impl Iterator<Item = Match> + 'a {
+    regex_match_iter(term, regex, false)
+}
+
+fn regex_match_iter<'a, T>(
+    term: &'a Term<T>,
+    regex: &'a mut RegexSearch,
+    with_margins: bool,
 ) -> impl Iterator<Item = Match> + 'a {
     let viewport_start = Line(-(term.grid().display_offset() as i32));
     let viewport_end = viewport_start + term.bottommost_line();
-    let mut start = term.line_search_left(Point::new(viewport_start, Column(0)));
+    let first =
+        if with_margins { wrapped::context_start(term, viewport_start) } else { viewport_start };
+    let mut start = term.line_search_left(Point::new(first, Column(0)));
     let mut end = term.line_search_right(Point::new(viewport_end, Column(0)));
     let logical_start = start;
     let logical_end = end;
     start.line = start.line.max(viewport_start - MAX_SEARCH_LINES);
     end.line = end.line.min(viewport_end + MAX_SEARCH_LINES);
 
     RegexIter::new(start, end, Direction::Right, term, regex)
-        .skip_while(move |rm| rm.end().line < viewport_start)
+        .skip_while(move |rm| rm.end().line < first)
         .take_while(move |rm| rm.start().line <= viewport_end)
         // 人工搜索限额不是 URL 的真实终点，不接受碰到限额的残缺匹配。
         .filter(mo
```

**File**: `pebrel_app/src/display/hint/table.rs` (modified, +9/-13)
```diff
@@ -3,14 +3,7 @@
 use super::*;
 use pebrel_terminal::term::cell::Flags;
 
-const MAX_TABLE_ROWS: usize = 32;
-
-#[derive(Clone, Debug, PartialEq, Eq)]
-pub(super) struct TableLink {
-    pub fragments: Vec<Match>,
-    pub target: String,
-    pub complete: bool,
-}
+use super::wrapped::MAX_ROWS;
 
 struct CellText {
     bounds: Match,
@@ -78,7 +71,7 @@ fn continuation<T>(term: &Term<T>, line: Line, left: usize) -> bool {
     })
 }
 
-pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
+pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<FragmentedLink> {
     // Like `hyperlink_at`: a hover point can lead the grid by a column/row during a resize.
     let grid = term.grid();
     if point.column.0 >= grid.columns() || point.line.0 >= grid.screen_lines() as i32 {
@@ -93,7 +86,7 @@ pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
     if anchor.0 > left + 2 {
         return None;
     }
-    for _ in 0..MAX_TABLE_ROWS {
+    for _ in 0..MAX_ROWS {
         if web_url(&first.text) {
             break;
         }
@@ -110,8 +103,11 @@ pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
     if !web_url(&first.text) {
         return None;
     }
-    let mut link =
-        TableLink { fragments: vec![first.bounds.clone()], target: first.text, complete: true };
+    let mut link = FragmentedLink {
+        fragments: vec![first.bounds.clone()],
+        target: first.text,
+        complete: true,
+    };
     let mut last = first.bounds;
     loop {
         let next_line = last.end().line + 1;
@@ -126,7 +122,7 @@ pub(super) fn at<T>(term: &Term<T>, point: Point) -> Option<TableLink> {
             break;
         }
         // 到限额仍有续行就放弃重建，不能把一个看似合法的前缀当作完整目标。
-        if link.fragments.len() == MAX_TABLE_ROWS || link.target.len() + next.text.len() > 65_536 {
+        if link.fragments.len() == MAX_ROWS || link.target.len() + next.text.len() > 65_536 {
             link.complete = false;
             break;
         }
```

**File**: `pebrel_app/src/display/hint/wrapped.rs` (added, +209/-0)
```diff
@@ -0,0 +1,209 @@
+//! Some TUIs paint each row separately, so the terminal has no WRAPLINE flag.
+//! Require an edge plus a closing delimiter or a path-shaped continuation. Never
+//! add a guessed separator, or include either margin in the clickable ranges.
+use super::*;
+
+pub(super) const MAX_ROWS: usize = 32;
+const MAX_BYTES: usize = 64 * 1024;
+const MAX_INDENT: usize = 8;
+const RIGHT_MARGIN: usize = 2;
+
+fn supported(s: &str) -> bool {
+    ["https://", "http://", "file:"]
+        .iter()
+        .any(|prefix| s.get(..prefix.len()).is_some_and(|head| head.eq_ignore_ascii_case(prefix)))
+        || s.starts_with("~/")
+        || s.starts_with("~\\")
+        || s.starts_with("\\\\")
+        || matches!(s.as_bytes(), [drive, b':', b'/' | b'\\', ..] if drive.is_ascii_alphabetic())
+}
+
+fn at_edge<T>(term: &Term<T>, point: Point) -> bool {
+    point.column.0 + RIGHT_MARGIN >= term.last_column().0
+}
+
+fn edge<T>(term: &Term<T>, line: Line) -> Option<Point> {
+    let last = term.last_column().0;
+    (last.saturating_sub(RIGHT_MARGIN)..=last).rev().find_map(|col| {
+        let point = Point::new(line, Column(col));
+        let cell = &term.grid()[point];
+        (cell.c != ' ' || cell.flags.contains(Flags::WIDE_CHAR_SPACER)).then_some(point)
+    })
+}
+
+/// A visible suffix may have its scheme just above the viewport. Do not scan
+/// unrelated history when the preceding row has an ordinary short ending.
+pub(super) fn context_start<T>(term: &Term<T>, mut line: Line) -> Line {
+    for _ in 1..MAX_ROWS {
+        if line <= term.topmost_line() || edge(term, line - 1).is_none() {
+            break;
+        }
+        line -= 1i32;
+    }
+    line
+}
+
+fn plain_text<T>(term: &Term<T>, range: &Match) -> Option<String> {
+    let mut iter = term.grid().iter_from(*range.start());
+    loop {
+        let cell = iter.cell();
+        if cell.flags.contains(Flags::HIDDEN)
+            || cell.hyperlink().is_some()
+            || cell.c.is_control()
+            || matches!(cell.c, '│' | '┃' | '║' | '─' | '┼' | '┬' | '┴')
+        {
+            return None;
+        }
+        if iter.point() >= *range.end() {
+            break;
+        }
+        iter.next()?;
+    }
+    let text = term.bounds_to_string(*range.start(), *range.end());
+    (!text.is_empty() && !text.contains('\n')).then_some(text)
+}
+
+fn continues(prefix: &str, part: &str, standalone: bool, indented: bool) -> bool {
+    // A hard break after a host name is ambiguous. Never change the origin
+    // just because the next row begins with something like a file name.
+    if let Some((_, rest)) = prefix.split_once("://")
+        && !rest.contains(['/', '?', '#'])
+        && !part.starts_with(['/', '?', '#'])
+    {
+        return false;
+    }
+    if part.starts_with('%')
+        && !part.as_bytes().get(1..3).is_some_and(|s| s.iter().all(u8::is_ascii_hexdigit))
+    {
+        return false;
+    }
+    if part.starts_with(['/', '\\']) && prefix.ends_with(['/', '\\']) {
+        return false;
+    }
+    if part.contains('=') && !prefix.contains('?') && !part.contains('?') {
+        return false;
+    }
+    part.contains(['/', '\\', '?', '&', '#', '%'])
+        || part.rsplit_once('.').is_some_and(|(_, ext)| ext.starts_with(char::is_alphanumeric))
+        || (part.contains('=') && prefix.contains('?'))
+        || (standalone
+            && indented
+            && (prefix.ends_with(['/', '\\', '=', '&', '?', '-', '_', '.'])
+                || (part.bytes().any(|b| b.is_ascii_digit())
+                    && part.bytes().any(|b| b.is_ascii_alphabetic())))
+            && part.chars().all(|c| c.is_ascii_alphanumeric() || matches!(c, '-' | '_')))
+}
+
+fn next_fragment<T>(term: &Term<T>, line: Line, quote: Option<char>) -> Option<(Match, bool)> {
+    let left =
+        (0..term.columns().min(MAX_INDENT + 1)).find(|&i| term.grid()[line][Column(i)].c != ' ')?;
+    let mut right = None;
+    let mut closed = false;
+    for i in left..term.columns() {
+        let cell = &term.grid()[line][Column(i)];
+        if Some(cell.c) == quote {
+            closed = true;
+            break;
+        }
+        if quote.is_none()
+            && !cell.flags.contains(Flags::WIDE_CHAR_SPACER)
+            && (cell.c.is_whitespace()
+                || matches!(
+                    cell.c,
+                    '"' | '`' | '<' | '>' | '，' | '。' | '；' | '：' | '！' | '？' | '、'
+                ))
+        {
+            break;
+        }
+        if cell.c != ' ' || cell.flags.contains(Flags::WIDE_CHAR_SPACER) {
+            right = Some(i);
+        }
+    }
+    Some((Point::new(line, Column(left))..=Point::new(line, Column(right?)), closed))
+}
+
+pub(super) fn extend<T>(term: &Term<T>, matched: &Match) -> Option<FragmentedLink> {
+    let start = *matched.start();
+    let end = *matched.end();
+    if end.line >= term.bottommost_line() {
+        return None;
+    }
+    let before = start.sub(term, Boundary::Grid, 1);
+ 
```

**File**: `pebrel_app/src/display/hint/wrapped_tests.rs` (added, +186/-0)
```diff
@@ -0,0 +1,186 @@
+use super::*;
+use pebrel_terminal::event::VoidListener;
+use pebrel_terminal::term::{Config, test::TermSize};
+use pebrel_terminal::vte::ansi::{Processor, StdSyncHandler};
+
+fn grid(columns: usize, text: &str) -> Term<VoidListener> {
+    let mut term = Term::new(Config::default(), &TermSize::new(columns, 6), VoidListener);
+    Processor::<StdSyncHandler>::default().advance(&mut term, text.as_bytes());
+    term
+}
+
+fn at(row: i32, col: usize) -> Point {
+    Point::new(Line(row), Column(col))
+}
+
+fn check(term: &Term<VoidListener>, expected: &str, fragments: &[Match]) {
+    let config = UiConfig::default();
+    let ranges = visible_clickable_matches(term, &config);
+    for row in 0..term.screen_lines() as i32 {
+        for column in 0..term.columns() {
+            let point = at(row, column);
+            let linked = fragments.iter().any(|r| r.contains(&point));
+            assert_eq!(
+                ranges.iter().any(|r| r.contains(&point)),
+                linked,
+                "dash: {point:?} {expected}"
+            );
+        }
+    }
+    for fragment in fragments {
+        for point in [*fragment.start(), *fragment.end()] {
+            let hit = highlighted_at_with_mouse_override(
+                term,
+                &config,
+                point,
+                ModifiersState::CONTROL,
+                true,
+            )
+            .unwrap();
+            assert_eq!(hit.text(term).as_deref(), Some(expected), "click: {point:?}");
+            for span in fragments {
+                assert!(hit.should_highlight(*span.start(), None));
+                assert!(hit.should_highlight(*span.end(), None));
+            }
+            for gap in [
+                fragment.start().sub(term, Boundary::Grid, 1),
+                fragment.end().add(term, Boundary::Grid, 1),
+            ] {
+                if !fragments.iter().any(|r| r.contains(&gap)) {
+                    assert!(!hit.should_highlight(gap, None));
+                    assert!(
+                        highlighted_at(term, &config, gap, ModifiersState::CONTROL).is_none(),
+                        "gap: {gap:?}"
+                    );
+                }
+            }
+        }
+    }
+}
+
+#[test]
+fn shell_wrappers_are_not_part_of_the_target() {
+    for (text, expected) in [
+        ("disk_usage('E:/').free)", "E:/"),
+        (r#"disk_usage("E:\").free"#, r"E:\"),
+        ("links['https://example.org/doc?q=1']", "https://example.org/doc?q=1"),
+        ("open('https://example.org/it's_(ok)').read()", "https://example.org/it's_(ok)"),
+        (r#"read("D:/O'Brien/with space (1).txt")"#, "D:/O'Brien/with space (1).txt"),
+        ("open(D:/dir/file.txt,)", "D:/dir/file.txt"),
+    ] {
+        let start = text.find(expected).unwrap();
+        check(&grid(64, text), expected, &[at(0, start)..=at(0, start + expected.len() - 1)]);
+    }
+}
+
+#[test]
+fn soft_wrapped_urls_keep_internal_punctuation_and_exclude_the_closing_quote() {
+    let url = "https://example.org/a(b)/file?t=x&y=2";
+    let text = format!("get('{url}').read");
+    for width in [11, 16, 21, 28, 42] {
+        let end = 5 + url.len() - 1;
+        check(&grid(width, &text), url, &[at(0, 5)..=at((end / width) as i32, end % width)]);
+    }
+}
+
+#[test]
+fn padded_tui_rows_activate_only_the_text_of_each_fragment() {
+    let first = "  https://example.org/src/";
+    let second = "  very/long/path/to/file";
+    let last = "  .rs?x=1&y=2。说明";
+    let term = grid(first.len(), &format!("{first}\r\n{second}\r\n{last}"));
+    check(
+        &term,
+        "https://example.org/src/very/long/path/to/file.rs?x=1&y=2",
+        &[
+            at(0, 2)..=at(0, first.len() - 1),
+            at(1, 2)..=at(1, second.len() - 1),
+            at(2, 2)..=at(2, 12),
+        ],
+    );
+}
+
+#[test]
+fn quoted_hard_wrapped_path_retains_spaces_and_revalidates_after_redraw() {
+    let first = "  open('D:/My Project/pebrel/sr";
+    let text = format!("{first}\r\n  c/long path/file (1).rs').read");
+    let mut term = grid(first.len(), &text);
+    check(
+        &term,
+        "D:/My Project/pebrel/src/long path/file (1).rs",
+        &[at(0, 8)..=at(0, first.len() - 1), at(1, 2)..=at(1, 24)],
+    );
+    let hit =
+        highlighted_at(&term, &UiConfig::default(), at(1, 4), ModifiersState::CONTROL).unwrap();
+    term.grid_mut()[at(1, 2)].c = 'X';
+    assert!(hit.text(&term).is_none());
+}
+
+#[test]
+fn a_visible_continuation_keeps_its_scrolled_out_prefix_and_ignores_padding() {
+    let first = "  https://example.org/docs/";
+    let mut term = Term::new(Config::default(), &TermSize::new(first.len(), 2), VoidListener);
+    let source = format!("{first}\r\n  manual/install.html\r\nnext");
+    Processor::<StdSyncHandler>::default().advance(&mut term, source.as_bytes());
+    assert_eq!(term.history_size(), 1);
+    check(&term, "https://example.org/docs/manual/install.html", &[at(0, 2)..=at(0, 20)]);
+}
+
+#[test]
+
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer.rs` (modified, +1/-1)
```diff
@@ -795,7 +795,7 @@ impl TerminalView {
             && self
                 .link_grid_point(event.position)
                 .zip(self.link_hover.as_ref())
-                .is_some_and(|(point, hover)| hover.hint.bounds().contains(&point));
+                .is_some_and(|(point, hover)| hover.hint.contains(point));
         if open_link {
             self.try_open_hovered_link(window, cx);
         } else if self.copy_on_select {
```

**File**: `pebrel_app/src/gpui_shell/terminal/view/pointer/tests.rs` (modified, +45/-0)
```diff
@@ -477,6 +477,51 @@ fn link_gesture_opens_regex_files_and_osc8_with_or_without_mouse_reporting(
     }
 }
 
+#[gpui::test]
+fn wrapped_link_clicks_and_dashes_exclude_code_quotes_and_layout_spaces(cx: &mut TestAppContext) {
+    use pebrel_terminal::grid::Dimensions as _;
+    let (view, mut window, receiver) = link_fixture(cx, b"");
+    let first = view.update(&mut window, |view, cx| {
+        let columns = view.session.as_ref().unwrap().term.lock().columns();
+        let prefix = "https://example.org/";
+        let first = format!("{prefix}{}", "a".repeat(columns - prefix.len() - 2));
+        let wire =
+            format!("\x1b[?1003h\x1b[?1006h  {first}\r\n  /src/main.rs\r\ndisk_usage('E:/').free");
+        super::super::startup_tests::feed(view, wire.as_bytes());
+        cx.notify();
+        first
+    });
+    draw(&mut window);
+    let line_height = view.read_with(&window, |view, _| {
+        let term = view.session.as_ref().unwrap().term.lock();
+        let dashes = crate::gpui_shell::terminal::osc_links::dashed_cells(
+            &term,
+            &view.hint_config,
+            term.screen_lines(),
+            term.columns(),
+        );
+        assert!((2..14).all(|col| dashes.contains_key(&(1, col))));
+        assert!((12..15).all(|col| dashes.contains_key(&(2, col))));
+        for point in [(1, 0), (1, 1), (1, 14), (2, 11), (2, 15)] {
+            assert!(!dashes.contains_key(&point), "unexpected dash at {point:?}");
+        }
+        view.line_height
+    });
+    let full = format!("{first}/src/main.rs");
+    for (row, col, target) in [(0, 4, full.as_str()), (1, 5, full.as_str()), (2, 12, "E:/")] {
+        let mut position = cell(&view, &window, col);
+        position.y += line_height * row as f32;
+        window.update(|_, cx| {
+            cx.write_to_clipboard(gpui::ClipboardItem::new_string("before".into()))
+        });
+        window.simulate_mouse_move(position, None, link_modifiers());
+        window.simulate_mouse_down(position, MouseButton::Left, link_modifiers());
+        window.simulate_mouse_up(position, MouseButton::Left, Modifiers::default());
+        assert_eq!(clipboard(&mut window).as_deref(), Some(target));
+    }
+    assert_eq!(input_bytes(&receiver), b"");
+}
+
 #[gpui::test]
 fn plain_click_and_wrong_modifier_do_not_open_links(cx: &mut TestAppContext) {
     let (view, mut window, _) = link_fixture(cx, b"https://example.com");
```

---

### Incident Patch 3: `f6a5f231` (2026-12-31)
**Commit Message**: Merge pull request #1435 from Kuddev/fix/android-mirror-scroll-20261231

fix(android): prevent scroll jumps when a desktop TUI toggles its cursor

**File**: `mobile/android/app/src/test/java/io/github/kuddev/pebrel/mobile/ui/DesktopCursorFollowTest.kt` (added, +149/-0)
```diff
@@ -0,0 +1,149 @@
+package io.github.kuddev.pebrel.mobile.ui
+
+import android.graphics.Color
+import android.graphics.Typeface
+import android.os.SystemClock
+import android.view.MotionEvent
+import io.github.kuddev.pebrel.terminal.TerminalFrame
+import io.github.kuddev.pebrel.terminal.TerminalHistory
+import io.github.kuddev.pebrel.terminal.TerminalInputTarget
+import io.github.kuddev.pebrel.terminal.TerminalRow
+import io.github.kuddev.pebrel.terminal.TerminalSnapshotView
+import org.junit.Assert.*
+import org.junit.Test
+import org.junit.runner.RunWith
+import org.robolectric.RobolectricTestRunner
+import org.robolectric.RuntimeEnvironment
+import org.robolectric.annotation.Config
+import org.robolectric.annotation.GraphicsMode
+
+@RunWith(RobolectricTestRunner::class)
+@Config(sdk = [28], manifest = Config.NONE)
+@GraphicsMode(GraphicsMode.Mode.NATIVE)
+class DesktopCursorFollowTest {
+    private fun view(wrap: Boolean = false) = TerminalSnapshotView(RuntimeEnvironment.getApplication()).apply {
+        setFont(Typeface.MONOSPACE, 20)
+        wrapLines = wrap
+        layout(0, 0, if (wrap) 65 else 600, 150)
+    }
+
+    private fun frame(visible: Boolean, x: Int = 1, y: Int = 12, first: Long = 0,
+                      application: Boolean = false, marker: Char = 'a') = TerminalFrame(
+        Array(40) { n ->
+            val text = "$marker$n".padEnd(20)
+            val cells = IntArray(text.length * 6)
+            for (i in text.indices) {
+                cells[i * 6] = i
+                cells[i * 6 + 1] = 1
+                cells[i * 6 + 2] = 1
+                cells[i * 6 + 3] = Color.WHITE
+                cells[i * 6 + 4] = Color.BLACK
+            }
+            TerminalRow(text, cells)
+        },
+        intArrayOf(20, 40, x, y, if (visible) 1 else 0, Color.BLACK, Color.WHITE, 2),
+        history = TerminalHistory(first, 0, first + 40, first, 40, application),
+    )
+
+    private fun TerminalSnapshotView.field(name: String) = TerminalSnapshotView::class.java
+        .getDeclaredField(name).apply { isAccessible = true }.get(this)
+    private val TerminalSnapshotView.offset get() = field("offsetY") as Float
+    private val TerminalSnapshotView.rowHeight get() = field("cellHeight") as Float
+    private val TerminalSnapshotView.projection get() = field("renderedFrame") as TerminalFrame
+
+    @Test fun hidingAndShowingTheStationaryCursorNeverMovesEitherDesktopScreen() {
+        for (application in listOf(false, true)) for (wrap in listOf(false, true)) {
+            val view = view(wrap)
+            view.frame = frame(true, application = application)
+            val y = view.offset
+            assertTrue(y > 0f)
+            for (visible in listOf(false, false, true, true, false, true)) {
+                view.frame = frame(visible, application = application, marker = 'b')
+                assertEquals("application=$application wrap=$wrap visible=$visible", y, view.offset, .01f)
+                assertEquals(visible, view.projection.cursorVisible)
+                assertTrue(view.projection.rows.first()!!.text.startsWith('b'))
+            }
+        }
+    }
+
+    @Test fun aHiddenCursorOnWrappedPaddingDoesNotCollapseItsVisualRows() {
+        val view = view(wrap = true)
+        view.frame = frame(true, x = 18)
+        val rows = view.projection.rows.size
+        val y = view.offset
+        assertTrue(rows > 40)
+        repeat(2) {
+            view.frame = frame(false, x = 18)
+            assertFalse(view.projection.cursorVisible)
+            assertEquals(rows, view.projection.rows.size)
+            assertEquals(y, view.offset, .01f)
+        }
+        view.frame = frame(true, x = 18)
+        assertEquals(y, view.offset, .01f)
+    }
+
+    @Test fun nearTailSwipeStaysPutUntilTheUserRequestsInput() {
+        val view = view()
+        view.frame = frame(true)
+        val distance = 39 * view.rowHeight - view.height - view.offset
+        val down = SystemClock.uptimeMillis()
+        fun touch(action: Int, time: Long, y: Float) {
+            val e = MotionEvent.obtain(down, down + time, action, 16f, y, 0)
+            view.dispatchTouchEvent(e)
+            e.recycle()
+        }
+        touch(MotionEvent.ACTION_DOWN, 0, 100f)
+        touch(MotionEvent.ACTION_MOVE, 30, 100f - distance)
+        touch(MotionEvent.ACTION_CANCEL, 60, 100f - distance)
+        val anchor = view.offset
+        assertEquals(39 * view.rowHeight - view.height, anchor, .01f)
+        assertTrue(view.field("followOutput") as Boolean)
+        for (visible in listOf(false, true, true)) {
+            view.frame = frame(visible)
+            assertEquals(anchor, view.offset, .01f)
+        }
+        view.inputTarget = object : TerminalInputTarget {
+            override fun text(text: String) = true
+            override fun key(code: Int, modifiers: Int, action: Int, text: String, unshifted: Int) = true
+        }
+        view.showKeyboard()
+        assertTrue(view.offset <= 12 * v
```

**File**: `mobile/android/ghostty/src/main/java/io/github/kuddev/pebrel/terminal/TerminalReflow.kt` (modified, +5/-3)
```diff
@@ -1,7 +1,7 @@
 package io.github.kuddev.pebrel.terminal
 
 /** 手机阅读投影：仅重排不可变单元格，不回写桌面 PTY，不重新解释 ANSI。 */
-internal fun reflowTerminal(source: TerminalFrame, columns: Int): TerminalFrame {
+internal fun reflowTerminal(source: TerminalFrame, columns: Int, cursorAnchored: Boolean): TerminalFrame {
     require(columns >= 2)
     if (columns >= source.columns) return source
     val result = ArrayList<TerminalRow?>()
@@ -40,15 +40,17 @@ internal fun reflowTerminal(source: TerminalFrame, columns: Int): TerminalFrame
                 column += width
             }
         }
-        if (source.cursorVisible && y == source.cursorY) extent = maxOf(extent, source.cursorX + 1)
+        // Keep wrapped trailing spaces through hide/show; meta[4] alone controls cursor paint.
+        val cursorRow = cursorAnchored && y == source.cursorY
+        if (cursorRow) extent = maxOf(extent, source.cursorX + 1)
         var column = 0
         while (column < extent) {
             val offset = column * 6
             val width = row?.cells?.get(offset + 2) ?: 0
             if (width == 0) { column++; continue }
             if (x + width > columns) finish(wrapped = true)
             if (x == 0) rowSourceOffset = y * source.columns + column
-            if (source.cursorVisible && y == source.cursorY && source.cursorX in column until column + width) {
+            if (cursorRow && source.cursorX in column until column + width) {
                 cursorX = x + source.cursorX - column
                 cursorY = result.size
             }
```

**File**: `mobile/android/ghostty/src/main/java/io/github/kuddev/pebrel/terminal/TerminalSnapshotView.kt` (modified, +19/-11)
```diff
@@ -53,6 +53,8 @@ class TerminalSnapshotView(context: Context) : View(context) {
     private var composingText = ""
     private var followInputCursor = false
     private var followOutput = true
+    // A known cursor cell still occupies its place in the grid while a TUI hides it to repaint.
+    private var cursorAnchored = false
     private var renderedFrame: TerminalFrame? = null
     private var projectedSource: TerminalFrame? = null
     private var projectedColumns = 0
@@ -126,9 +128,13 @@ class TerminalSnapshotView(context: Context) : View(context) {
     var frame: TerminalFrame? = null
         set(value) {
             if (field === value) return
-            val follow = field == null || followOutput
+            val prior = field
+            val follow = prior == null || followOutput
             val previous = renderedFrame
-            val previousSourceColumns = field?.columns
+            val sameCursorCell = cursorAnchored && prior != null && value != null &&
+                prior.columns == value.columns && prior.rows.size == value.rows.size &&
+                prior.history == value.history && prior.cursorX == value.cursorX && prior.cursorY == value.cursorY
+            cursorAnchored = value?.cursorVisible == true || sameCursorCell
             field = value
             // 选择固定在用户看到的投影帧上；退出选择后才恢复到最新输出。
             if (selection.active && value != null) { invalidate(); return }
@@ -145,7 +151,7 @@ class TerminalSnapshotView(context: Context) : View(context) {
             val history = renderedFrame?.history
             if (!follow && oldHistory != null && history != null &&
                 !oldHistory.applicationScroll && !history.applicationScroll &&
-                previousSourceColumns == value?.columns) {
+                prior?.columns == value?.columns) {
                 // 用原网格坐标保住阅读锚点，手机换行后不能把投影行当成桌面行。
                 val oldRow = (offsetY / cellHeight).toInt().coerceIn(0, previous.rows.lastIndex)
                 val columns = value!!.columns
@@ -157,10 +163,11 @@ class TerminalSnapshotView(context: Context) : View(context) {
                     ?: (relative / columns).toInt()
                 offsetY = row.coerceAtLeast(0) * cellHeight + offsetY % cellHeight
             }
-            // 桌面网格包含光标下方的空白；从网格底部回跳会把真实输出顶出屏幕。
-            // 首帧从顶部开始，只在当前视口装不下光标时滚动，不修改任何终端行。
-            if (follow && value?.cursorVisible != true) offsetY = maxY()
-            if (height > 0 && (follow || followInputCursor)) revealCursor(followInputCursor)
+            // A cursor visibility change is not a request to scroll. A real move,
+            // phone reflow above the cursor, or explicit input can still reveal it.
+            val moved = !sameCursorCell || previous?.cursorY != renderedFrame?.cursorY
+            if (follow && !cursorAnchored) offsetY = maxY()
+            if (height > 0 && (followInputCursor || (follow && moved))) revealCursor(followInputCursor)
             constrainOffsets()
             invalidate()
         }
@@ -207,12 +214,13 @@ class TerminalSnapshotView(context: Context) : View(context) {
         if (projectedSource === source && projectedColumns == columns) return
         projectedSource = source
         projectedColumns = columns
-        renderedFrame = if (source != null && columns > 0) reflowTerminal(source, columns) else source
+        renderedFrame = if (source != null && columns > 0) reflowTerminal(source, columns, cursorAnchored) else source
     }
 
     private fun maxY() = max(0f, ((selection.frame ?: renderedFrame)?.rows?.size ?: 0) * cellHeight - visibleHeight)
     private fun revealCursor(horizontal: Boolean) {
-        val frame = renderedFrame?.takeIf { it.cursorVisible } ?: return
+        if (!cursorAnchored) return
+        val frame = renderedFrame ?: return
         val y = frame.cursorY * cellHeight
         if (y < offsetY) offsetY = y
         else if (y + cellHeight > offsetY + visibleHeight) offsetY = y + cellHeight - visibleHeight
@@ -268,7 +276,7 @@ class TerminalSnapshotView(context: Context) : View(context) {
         selection.clear()
         metrics()
         reproject()
-        if (followOutput && frame?.cursorVisible != true) offsetY = maxY()
+        if (followOutput && !cursorAnchored) offsetY = maxY()
         if (followOutput || followInputCursor) revealCursor(followInputCursor)
         constrainOffsets()
     }
@@ -549,7 +557,7 @@ class TerminalSnapshotView(context: Context) : View(context) {
         metrics(); reproject()
         offsetX = 0f; offsetY = 0f
         followOutput = true
-        if (frame?.cursorVisible != true) offsetY = maxY()
+        if (!cursorAnchored) offsetY = maxY()
         revealCursor(false)
         invalidate(); reportZoom(false)
     }
```

#### Recent Merged Pull Requests:
- **PR #1438** (2026-12-31): Record Pebrel 2.7.3 and verified public asset checksums (@Kuddev)
- **PR #1437** (2026-12-31): fix(terminal): open wrapped links from either row and exclude shell quotes (@Kuddev)
- **PR #1435** (2026-12-31): fix(android): prevent scroll jumps when a desktop TUI toggles its cursor (@Kuddev)
- **PR #1427** (closed): feat(session): 2/3 own local PTYs in an independent Session Host (@Kuddev)
- **PR #1425** (2026-12-29): Keep running tabs smooth without rerendering the workspace (@Kuddev)
- **PR #1424** (2026-12-29): integration: verify desktop terminal input and graphics against current main (@Kuddev)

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

## X. Empirical Invariant Guard in 2026-12-31-terminal-link-margins.md

**RULE**:
When implementing operations in `architecture/notes/pebrel_app/display/hint/2026-12-31-terminal-link-margins.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kuddev/pebrel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f8e20678`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `architecture/notes/pebrel_app/display/hint/2026-12-31-terminal-link-margins.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Clickable cells across terminal layout margins

## Status

Proposed for shared desktop terminal hints.

## Context

An application can print one path through an automatic terminal wrap or paint
it in separate, padded rows. The latter lacks a WRAPLINE flag. The existing
table logic relies on borders that plain command output does not have. Shell
quotes next to unmatched closing parentheses can also leak into an open target.

## Evidence

The old matcher returned `E:/'` for `disk_usage('E:/').free`, including the
quote in the dashed range. After stepping over an unmatched closing bracket,
postprocessing inspected the discarded bracket instead of the preceding cell.
The original default path pattern also required a character after the separator
inside quotes. Real terminal fixtures reproduce both that suffix and the missing
second-row dash on an independently painted continuation.

## Decision

Use the same mouse match traversal for persistent dashes and pointer hits. The
built-in grammar may continue HTTP(S), file URIs and already recognized local
paths only at the physical right edge (allowing two padding cells), with
consistent left padding, a matching closing quote or path/query
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f8e20678` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
