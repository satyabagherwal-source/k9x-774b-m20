# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T15:49:36.472Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T15:49:36.472Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `7058d76c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T15:49:16.194Z  
> **Learning ID**: `learn-github-xevrion-hatchzip`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): xevrion/hatchzip

> **Canonical Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T15:49:16.184Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 3716 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `android/app/src/debug/java/dev/hatchzip/app/DebugEngine.kt`
```
package dev.hatchzip.app

import android.app.Application
import android.content.Context
import android.content.Intent
import android.os.ParcelFileDescriptor
import dev.hatchzip.app.engine.Engine
import dev.hatchzip.app.engine.FakeEngine
import java.io.File

/**
 * The engine of debug builds, which the screenshot and emulator tests drive.
 * It lives in src/debug so no release build can ship it; release builds run
 * the real engine (src/release).
 */
internal fun createEngine(app: Application): Engine = FakeEngine(
    AndroidDescriptors,
    freeBytes = { freeBytesOverride ?: freeBytesAt(it) },
    // The records file stands in for the engine's runs/ folder, so a run
    // outlives the process as it will with the real engine.
    records = fakeRecords(app),
)

private fun fakeRecords(context: Context) = File(context.filesDir, "fake-runs.tsv")

/**
 * Whether FakeEngine's records name a run that is not finished; the last
 * field of each line is its state. Stands in for the engine's runs/ folder
 * in the boot receiver, as the records file does for the engine.
 */
internal fun hasPausedRun(context: Context): Boolean {
    val file = fakeRecords(context).takeIf { it.isFile } ?: return false
    return file.readLines().any { it.isNotBlank() && !it.endsWith("\tFinished") }
}

/**
 * The free space the fake reports, when a test set it: the emulator has far
 * more room than any test archive needs, so an archive that does not fit is
 * shown by launching with `--el dev.hatchzip.app.FAKE_FREE_BYTES <bytes>`.
 */
@Volatile
private var freeBytesOverride: Long? = null

/** Reads the debug build's test knobs from the intent that started the app. */
internal fun applyDebugIntent(intent: Intent?) {
    freeBytesOverride = if (intent?.hasExtra(FAKE_FREE_BYTES) == true) intent.getLongExtra(FAKE_FREE_BYTES, 0) else null
}

private const val FAKE_FREE_BYTES = "dev.hatchzip.app.FAKE_FREE_BYTES"

/** What the fake engine needs from a raw descriptor, through ParcelFileDescriptor. */
object AndroidDescriptors : FakeEngine.Descriptors {
    override fun size(fd: Int): Long {
        val pfd = ParcelFileDescriptor.adoptFd(fd)
        // statSize is -1 for anything but a regular file.
        return pfd.statSize.also { pfd.detachFd() }
    }

    override fun close(fd: Int) = ParcelFileDescriptor.adoptFd(fd).close()
}

```

### Core Architecture Module: `android/app/src/debug/java/dev/hatchzip/app/engine/FakeEngine.kt`
```
package dev.hatchzip.app.engine

import java.io.File
import java.net.URLDecoder
import java.net.URLEncoder

/**
 * A stand-in for the engine until the JNI bridge exists. It extracts nothing:
 * a run is a byte counter that advances with the clock. Its numbers (speed,
 * space needed) are invented and say nothing about the real engine.
 */
class FakeEngine(
    private val descriptors: Descriptors,
    private val freeBytes: (String) -> Long,
    private val clock: () -> Long = System::currentTimeMillis,
    private val bytesPerMilli: Long = 40_000,
    /** Archives whose runs fail halfway, to show the failed state. */
    private val failingNames: Set<String> = emptySet(),
    /**
     * Where the run records are kept, standing in for the engine's runs/
     * folder: a run outlives the process, as it will with the real engine.
     * Null keeps them in memory only.
     */
    private val records: File? = null,
    /** Archives that are encrypted, by name, with the password that opens each. */
    private val passwords: Map<String, String> = emptyMap(),
) : Engine {
    /** What the fake needs from a descriptor; the app passes Android's, tests a map. */
    interface Descriptors {
        /** The size of the file behind [fd], or a negative number if it is not a regular file. */
        fun size(fd: Int): Long

        fun close(fd: Int)
    }

    private class Archive(val fd: Int, val uri: String, val name: String, val size: Long)

    private class Run(
        val id: RunId,
        val uri: String,
        val name: String,
        val outputDir: String,
        val total: Long,
        val outputTreeUri: String? = null,
    ) {
        var state = RunState.Paused
        var base = 0L
        var startedAt = 0L
        var error: EngineError? = null
    }

    private val lock = Any()
    private val archives = mutableMapOf<Long, Archive>()
    private val runs = linkedMapOf<String, Run>()
    private var nextHandle = 1L
    private var nextRun = 1L
    private var savedAt: Long? = null

    init {
        load()
    }

    override fun open(
        fd: Int,
        documentUri: String,
        displayName: String,
        onPrimaryStorage: Boolean,
    ): EngineResult<OpenedArchive> {
        val size = descriptors.size(fd)
        if (size < 0) {
            descriptors.close(fd)
            return err(ErrorKind.NotInPlace, "Copy the archive to this phone first")
        }
        synchronized(lock) {
            val handle = ArchiveHandle(nextHandle++)
            archives[handle.id] = Archive(fd, documentUri, displayName, size)
            return EngineResult.Ok(OpenedArchive(handle, displayName, size))
        }
    }

    override fun plan(archive: ArchiveHandle, outputDir: String, password: String?, otherVolume: Boolean): EngineResult<SpacePlan> {
        val a = synchronized(lock) { archives[archive.id] } ?: return unknownArchive()
        passwordRefusal(a, password)?.let { return it }
        val done = synchronized(lock) { runFor(a.uri)?.let(::doneOf) } ?: 0L
        val remaining = a.size - done
        return EngineResult.Ok(
            SpacePlan(
                outputDir = outputDirFor(a, outputDir),
                // In place, the run needs room for about one batch plus the reserve.
                neededBytes = RESERVE + remaining / 8,
                freeBytes = freeBytes(outputDir),
                // Another extractor needs room for every file.
                normalNeedsBytes = RESERVE + remaining,
            ),
        )
    }

    override fun start(archive: ArchiveHandle, outputDir: String, password: String?, outputTreeUri: String?, otherVolume: Boolean): EngineResult<RunId> = synchronized(lock) {
        val a = archives[archive.id] ?: return unknownArchive()
        passwordRefusal(a, password)?.let { return it }
        val run = runFor(a.uri) ?: Run(RunId("run-${nextRun++}"), a.uri, a.name, outputDirFor(a, outputDir), a.size, outputTreeUri)
            .also { runs[it.id.id] = it }
        if (run.state == RunState.Running) return err(ErrorKind.Internal, "This run is already going")
        run.state = RunState.Running
        run.error = null
        run.startedAt = clock()
        save()
        EngineResult.Ok(run.id)
    }

    private fun passwordRefusal(a: Archive, password: String?): EngineResult.Err? {
        val expected = passwords[a.name] ?: return null
        return when (password) {
            null -> err(ErrorKind.PasswordNeeded, "this archive is password protected")
            expected -> null
            else -> err(ErrorKind.WrongPassword, "incorrect password")
        }
    }

    override fun progress(run: RunId): Progress = synchronized(lock) {
        val r = runs[run.id] ?: return Progress(
            RunState.Failed, 0, 0, 0, 0, 0,
            EngineError(ErrorKind.Internal, "No run ${run.id}"),
        )
        val done = doneOf(r)
        // What a killed process leaves behind: the run as of the last save.
        if (savedAt.let { it == null || clock() - it >= SAVE_EVERY_MILLIS }) save()
        val files = filesFor(r.total)
        Progress(
            state = r.state,
            bytesDone = done,
            bytesTotal = r.total,
            filesDone = if (r.total == 0L) files else files * done / r.total,
            filesTotal = files,
            bytesFreed = done,
            error = r.error,
        )
    }

    override fun cancel(run: RunId) {
        synchronized(lock) {
            val r = runs[run.id] ?: return
            // Settle first: a run that already ended stays finished or failed.
            r.base = doneOf(r)
            if (r.state == RunState.Running) r.state = RunState.Paused
            save()
        }
    }

    override fun finish(run: RunId): EngineResult<Unit> = synchronized(lock) {
        val r = runs[run.id] ?: return err(ErrorKind.Internal, "No run ${run.id}")
        doneOf(r)
        if (r.state != RunState.Finished) return err(ErrorKind.Internal, "The run has not finished")
        runs.remove(run.id)
        save()
        EngineResult.Ok(Unit)
    }

    override fun listRuns(): List<UnfinishedRun> = synchronized(lock) {
        runs.values.onEach { doneOf(it) }
            .filter { it.state != RunState.Finished }
            .map { UnfinishedRun(it.id, it.name, it.uri, it.outputDir, doneOf(it), it.total, outputTreeUri = it.outputTreeUri) }
    }

    override fun restore(run: RunId): EngineResult<Restored> = synchronized(lock) {
        val r = runs[run.id] ?: return err(ErrorKind.Internal, "No run ${run.id}")
        if (r.state == RunState.Running) return err(ErrorKind.Internal, "Pause the run before restoring it")
        runs.remove(run.id)
        save()
        EngineResult.Ok(Restored.Rebuilt)
    }

    override fun forget(run: RunId): EngineResult<Unit> = synchronized(lock) {
        val r = runs[run.id] ?: return err(ErrorKind.Internal, "No run ${run.id}")
        if (r.state == RunState.Running) return err(ErrorKind.Internal, "Pause the run before forgetting it")
        runs.remove(run.id)
        save()
        EngineResult.Ok(Unit)
    }

    override fun release(archive: ArchiveHandle) {
        val a = synchronized(lock) { archives.remove(archive.id) } ?: return
        descriptors.close(a.fd)
    }

    /** Moves a running run forward to now, settling it as finished or failed. */
    private fun doneOf(r: Run): Long {
        if (r.state != RunState.Running) return r.base
        val elapsed = (clock() - r.startedAt).coerceAtLeast(0)
        val done = (r.base + elapsed * bytesPerMilli).coerceAtMost(r.total)
        if (r.name in failingNames && done >= r.total / 2) {
            r.base = r.total / 2
            r.state = RunState.Failed
            r.error = EngineError(ErrorKind.Io, "Could not write to the output folder")
            return r.base
        }
        if (done >= r.total) {
            r.base = r.total
            r.state = RunState.Finished
        }
        return done
    }

    /** Writes every run, replacing the file whole so a kill mid-write leaves the old one. Called under [lock]. */
    private fun save() {
        val file = records ?: return
        savedAt = clock()
        val text = runs.values.joinToString("") { r ->
            listOf(r.id.id, r.uri, r.name, r.outputDir, r.total.toString(), doneOf(r).toString(), r.state.name, r.outputTreeUri.orEmpty())
                .joinToString("\t") { URLEncoder.encode(it, "UTF-8") } + "\n"
        }
        val tmp = File(file.path + ".tmp")
        tmp.writeText(text)
        check(tmp.renameTo(file)) { "Could not save the fake engine's run records" }
    }

    /** Reads the runs a previous process saved. One that was running when it died is paused where it was saved. */
    private fun load() {
        val file = records?.takeIf { it.exists() } ?: return
        for (line in file.readLines()) {
            val f = line.split("\t").map { URLDecoder.decode(it, "UTF-8") }
            if (f.size !in 7..8) continue
            val r = Run(RunId(f[0]), f[1], f[2], f[3], f[4].toLong(), f.getOrNull(7)?.ifEmpty { null })
            r.base = f[5].toLong()
            r.state = RunState.valueOf(f[6]).let { if (it == RunState.Running) RunState.Paused else it }
            runs[r.id.id] = r
            f[0].removePrefix("run-").toLongOrNull()?.let { nextRun = maxOf(nextRun, it + 1) }
        }
    }

    private fun runFor(uri: String): Run? = runs.values.firstOrNull { it.uri == uri && it.state != RunState.Finished }

    private fun outputDirFor(a: Archive, given: String) = runFor(a.uri)?.outputDir ?: given

    private fun filesFor(total: Long) = (total / (1 shl 20)).coerceAtLeast(1)

    private fun unknownArchive() = err(ErrorKind.Internal, "The archive is no longer open")

    private fun err(kind: ErrorKind, message: String) = EngineResult.Err(EngineError(kind, message))

    companion object {
        const val RESERVE = 64L shl 20

        private const val SAVE_EVERY_MILLIS = 1_000L
    }
}

```

### Core Architecture Module: `android/app/src/main/java/dev/hatchzip/app/engine/Engine.kt`
```
package dev.hatchzip.app.engine

/**
 * What the app asks of the extraction engine.
 *
 * Each function maps to one JNI call of the bridge in docs/android.md (open,
 * plan, start, progress, cancel, finish, list runs, release, plus restore), so
 * the bridge only has to implement this interface. Every call blocks and none
 * is called in a tight loop: the app calls them off the main thread and polls
 * [progress] every 250 ms.
 */
interface Engine {
    /**
     * Takes ownership of [fd], a descriptor opened read and write on a picked
     * document, and checks it can be extracted in place. The descriptor is the
     * engine's from here on, whether this succeeds or not. [documentUri] goes
     * into the run's record, so the run can be reopened after a restart.
     * [onPrimaryStorage]: the document is on the phone's own shared storage
     * (StorageVolume.isPrimary), the only place a new run extracts in place;
     * anywhere else it keeps the archive.
     */
    fun open(
        fd: Int,
        documentUri: String,
        displayName: String,
        onPrimaryStorage: Boolean = false,
    ): EngineResult<OpenedArchive>

    /**
     * The space plan for extracting [archive] into [outputDir]. The app
     * chooses the folder (OutputFolder); the engine checks it, as session
     * checks a folder the desktop was given.
     *
     * An encrypted archive answers [ErrorKind.PasswordNeeded] without a
     * [password] and [ErrorKind.WrongPassword] with one that doesn't open it;
     * the plan proves the password, so a wrong one is caught here.
     * [otherVolume]: the person chose a folder on another storage volume
     * than the archive's (StorageVolume), where the archive is kept.
     */
    fun plan(
        archive: ArchiveHandle,
        outputDir: String,
        password: String? = null,
        otherVolume: Boolean = false,
    ): EngineResult<SpacePlan>

    /**
     * Starts extracting in place into [outputDir] on the engine's own thread,
     * or continues an unfinished run, which keeps the folder it started in.
     * [password] is proved again before anything is written. The engine
     * never writes it down, so continuing a run after the app was killed
     * needs it again. [outputTreeUri] is the grant on a folder the person
     * chose for the output, recorded with the run until it ends; null for
     * the default folder in Download. [otherVolume] as for [plan].
     */
    fun start(
        archive: ArchiveHandle,
        outputDir: String,
        password: String? = null,
        outputTreeUri: String? = null,
        otherVolume: Boolean = false,
    ): EngineResult<RunId>

    /** A snapshot of the run. Cheap; never blocks on the extraction. */
    fun progress(run: RunId): Progress

    /** Asks the run to stop at the next batch boundary, after the journal commit. */
    fun cancel(run: RunId)

    /** Ends a finished run: forgets its journal and records. */
    fun finish(run: RunId): EngineResult<Unit>

    /** Runs with a journal on disk, which the app offers to continue or restore. */
    fun listRuns(): List<UnfinishedRun>

    /** Turns an unfinished run's archive back into a normal one with what is left in it. */
    fun restore(run: RunId): EngineResult<Restored>

    /**
     * [restore] with the archive's [password], and the files it left as they
     * are. The engine asks for the password of an encrypted archive
     * ([ErrorKind.PasswordNeeded], [ErrorKind.WrongPassword]) only when it
     * needs it to check a file before removing it, with nothing changed.
     */
    fun restoreWith(run: RunId, password: String?): EngineResult<RestoreResult> =
        when (val r = restore(run)) {
            is EngineResult.Ok -> EngineResult.Ok(RestoreResult(r.value))
            is EngineResult.Err -> r
        }

    /**
     * Drops a run's progress without its archive. Only for an archive the
     * person confirmed is gone: what was left of an archive extracted in
     * place can't be given back after this.
     */
    fun forget(run: RunId): EngineResult<Unit>

    /** Closes the archive's descriptor and frees what the engine holds for it. */
    fun release(archive: ArchiveHandle)

    /**
     * The volumes of the split set [picked] belongs to, first to last, among
     * [names], the files in its folder; null for a whole archive. A missing
     * volume is refused with a message naming it.
     */
    fun volumeNames(picked: String, names: List<String>): EngineResult<List<String>?> = EngineResult.Ok(null)

    /**
     * [open] for a split set found through the folder grant [treeUri]: every
     * volume, first to last, each descriptor owned by the engine from here on.
     * A volume found gone has fd -1, which only a run that already emptied it
     * accepts.
     */
    fun openSet(parts: List<SetPart>, treeUri: String, onPrimaryStorage: Boolean = false): EngineResult<OpenedArchive> =
        EngineResult.Err(EngineError(ErrorKind.Internal, "split archives are not supported by this engine"))
}

/** A volume of a split set: its descriptor (-1 when gone), document and name. */
data class SetPart(val fd: Int, val uri: String, val name: String)

/** A volume after the first that a run emptied, deleted by the app while it is still that file. */
data class EmptiedPart(val uri: String, val inode: Long)

@JvmInline
value class ArchiveHandle(val id: Long)

@JvmInline
value class RunId(val id: String)

sealed interface EngineResult<out T> {
    data class Ok<T>(val value: T) : EngineResult<T>

    data class Err(val error: EngineError) : EngineResult<Nothing>
}

/**
 * The core's English message, with a kind the app can act on without reading
 * it, and for some errors a [detail] the app says in its own language.
 */
data class EngineError(val kind: ErrorKind, val message: String, val detail: ErrorDetail? = null)

/** The bridge's typed detail codes (`Detail` in crates/android). */
sealed interface ErrorDetail {
    /** [more]: the bytes missing, when known. */
    data class NoSpace(val more: Long?) : ErrorDetail
    data object PasswordNeeded : ErrorDetail
    data object WrongPassword : ErrorDetail
    /** [name]: the file name of the part that is not there. */
    data class MissingPart(val name: String) : ErrorDetail
    /** Damaged, or not an archive at all. */
    data object Damaged : ErrorDetail
    data object RefusedName : ErrorDetail
    data object Unsupported : ErrorDetail
    /** Restore refused: every entry is already out, and Continue finishes the run. */
    data object AllExtracted : ErrorDetail
    /** The bridge sent a kind this app doesn't know: its English is shown alone. */
    data object UnknownKind : ErrorDetail
}

enum class ErrorKind {
    /** A pipe, a cached copy or a read-only document: "Copy the archive to this phone first". */
    NotInPlace,
    /** Names Android refuses, links, or anything else refused before the archive is touched. */
    Refused,
    NotEnoughSpace,
    /** The archive no longer matches the run's journal. */
    Mismatch,
    Io,
    Internal,
    /** The archive is encrypted and no password was given. */
    PasswordNeeded,
    /** The password given doesn't open the archive. */
    WrongPassword,
}

data class OpenedArchive(
    val handle: ArchiveHandle,
    val displayName: String,
    val sizeBytes: Long,
)

data class SpacePlan(
    /** Where the files go, for example /storage/emulated/0/Download/HatchZip/photos. */
    val outputDir: String,
    /** What the run needs free, the engine's reserve included. */
    val neededBytes: Long,
    val freeBytes: Long,
    /** One large solid block can only be freed once it is fully out. */
    val solidBlockBound: Boolean = false,
    /** A compressed stream on storage that cannot punch holes stays whole until the end. */
    val archiveKeptWhole: Boolean = false,
    /** The first names Android refuses; when not empty, nothing can be extracted. */
    val refusedNames: List<String> = emptyList(),
    /**
     * The output folder is on another volume than the archive (an SD card),
     * where cutting the archive frees nothing: it is kept, and the space
     * needed is for every file.
     */
    val keptForOtherVolume: Boolean = false,
    /**
     * The archive can't be extracted in place, as a .tar.xz in one xz block
     * can't: it is kept, and the space needed is for every file.
     */
    val keptNotInPlace: Boolean = false,
    /** How many names shared storage refuses and the run changes to ones it takes. */
    val renamedCount: Int = 0,
    /** The first of those, as the archive names them and as they come out. */
    val renamedNames: List<RenamedName> = emptyList(),
    /**
     * What another extractor would need free: room for every file, with the
     * archive kept. 0 when the engine doesn't say (a run only finishing).
     */
    val normalNeedsBytes: Long = 0,
    /**
     * One file that frees none of its archive space until all of it is out,
     * such as a RAR file running across every part, and is why the run does
     * not fit: its size, 0 when none, and the parts it runs across.
     */
    val fileBoundBytes: Long = 0,
    val fileBoundParts: Int = 0,
) {
    val fits: Boolean get() = refusedNames.isEmpty() && neededBytes <= freeBytes

    val shortBy: Long get() = (neededBytes - freeBytes).coerceAtLeast(0)
}

/** A path as the archive names it, and the path it is extracted at. */
data class RenamedName(val from: String, val to: String)

enum class RunState { Running, Paused, Finished, Failed }

data class Progress(
    val state: RunState,
    val bytesDone: Long,
    val bytesTotal: Long,
    val filesDone: Long,
    val filesTotal: Long,
    val bytesFreed: Long,
    val error: EngineError? = null,
    /**
     * The run finished in place and the archive is empty. The app deletes
     * the document, then calls [Engine.finish].
     */
    val archiveEmptied: Boolean = false,
    /** The emptied archive's file number, which the docume
```

### Core Architecture Module: `android/app/src/main/java/dev/hatchzip/app/engine/Native.kt`
```
package dev.hatchzip.app.engine

/**
 * The external functions of libhatchzip_android.so (crates/android). Each
 * returns JSON, `{"ok": value}` or `{"err": {"kind", "message"}}`, which
 * [NativeEngine] reads; nothing else calls these.
 */
internal object Native {
    init {
        System.loadLibrary("hatchzip_android")
    }

    /** Names the folder for run records. Only the first call counts. */
    @JvmStatic external fun init(stateDir: String): String

    /** Takes ownership of [fd], also when it refuses it. */
    @JvmStatic external fun open(fd: Int, documentUri: String, displayName: String, onPrimaryStorage: Boolean): String

    /** [password] is "" for none. */
    @JvmStatic external fun plan(handle: Long, outputDir: String, password: String, otherVolume: Boolean): String

    /** [password] and [outputTree] are "" for none. */
    @JvmStatic external fun start(handle: Long, outputDir: String, password: String, outputTree: String, otherVolume: Boolean): String

    @JvmStatic external fun progress(run: String): String

    @JvmStatic external fun cancel(run: String): String

    @JvmStatic external fun finish(run: String): String

    @JvmStatic external fun listRuns(): String

    @JvmStatic external fun restore(run: String): String

    /** [restore] with the archive's password ("" for none), answering the files it left too. */
    @JvmStatic external fun restoreWith(run: String, password: String): String

    @JvmStatic external fun forget(run: String): String

    @JvmStatic external fun release(handle: Long): String

    /** Takes ownership of every descriptor in [parts], a JSON list of `{"fd", "uri", "name"}`. */
    @JvmStatic external fun openSet(parts: String, treeUri: String, onPrimaryStorage: Boolean): String

    /** [names] is a JSON list of the file names in the picked document's folder. */
    @JvmStatic external fun volumeNames(picked: String, names: String): String
}

```

### Core Architecture Module: `android/app/src/main/java/dev/hatchzip/app/engine/NativeEngine.kt`
```
package dev.hatchzip.app.engine

import android.os.ParcelFileDescriptor
import org.json.JSONArray
import org.json.JSONObject

/**
 * The real engine, through the JNI bridge (crates/android). Every call
 * blocks: the app makes them off the main thread, as [Engine] says.
 *
 * [calls] is the native library; tests give it canned answers.
 */
class NativeEngine internal constructor(private val calls: Calls) : Engine {
    /**
     * Run records go in [stateDir], a folder of the app's own. Throws
     * IllegalStateException when the library can't be loaded or set up.
     */
    constructor(stateDir: String) : this(LibraryCalls) {
        call({ calls.init(stateDir) }) { }.let { if (it is EngineResult.Err) error(it.error.message) }
    }

    /** The functions of [Native], as an interface tests can stand in for. */
    internal interface Calls {
        fun init(stateDir: String): String
        fun open(fd: Int, documentUri: String, displayName: String, onPrimaryStorage: Boolean): String
        fun plan(handle: Long, outputDir: String, password: String, otherVolume: Boolean): String
        fun start(handle: Long, outputDir: String, password: String, outputTree: String, otherVolume: Boolean): String
        fun progress(run: String): String
        fun cancel(run: String): String
        fun finish(run: String): String
        fun listRuns(): String
        fun restore(run: String): String
        fun restoreWith(run: String, password: String): String = error("unused")
        fun forget(run: String): String
        fun release(handle: Long): String
        fun openSet(parts: String, treeUri: String, onPrimaryStorage: Boolean): String = error("unused")
        fun volumeNames(picked: String, names: String): String = error("unused")

        /** Closes a descriptor the library never received. */
        fun closeUnopened(fd: Int)
    }

    private object LibraryCalls : Calls {
        override fun init(stateDir: String) = Native.init(stateDir)
        override fun open(fd: Int, documentUri: String, displayName: String, onPrimaryStorage: Boolean) =
            Native.open(fd, documentUri, displayName, onPrimaryStorage)
        override fun plan(handle: Long, outputDir: String, password: String, otherVolume: Boolean) = Native.plan(handle, outputDir, password, otherVolume)
        override fun start(handle: Long, outputDir: String, password: String, outputTree: String, otherVolume: Boolean) =
            Native.start(handle, outputDir, password, outputTree, otherVolume)
        override fun progress(run: String) = Native.progress(run)
        override fun cancel(run: String) = Native.cancel(run)
        override fun finish(run: String) = Native.finish(run)
        override fun listRuns() = Native.listRuns()
        override fun restore(run: String) = Native.restore(run)
        override fun restoreWith(run: String, password: String) = Native.restoreWith(run, password)
        override fun forget(run: String) = Native.forget(run)
        override fun release(handle: Long) = Native.release(handle)
        override fun openSet(parts: String, treeUri: String, onPrimaryStorage: Boolean) =
            Native.openSet(parts, treeUri, onPrimaryStorage)
        override fun volumeNames(picked: String, names: String) = Native.volumeNames(picked, names)
        override fun closeUnopened(fd: Int) = ParcelFileDescriptor.adoptFd(fd).close()
    }

    override fun open(
        fd: Int,
        documentUri: String,
        displayName: String,
        onPrimaryStorage: Boolean,
    ): EngineResult<OpenedArchive> =
        call({
            try {
                calls.open(fd, documentUri, displayName, onPrimaryStorage)
            } catch (e: LinkageError) {
                // The library never ran, so the descriptor is still ours to close.
                calls.closeUnopened(fd)
                throw e
            }
        }) { ok ->
            val o = ok as JSONObject
            OpenedArchive(ArchiveHandle(o.getLong("handle")), displayName, o.getLong("size"))
        }

    override fun openSet(parts: List<SetPart>, treeUri: String, onPrimaryStorage: Boolean): EngineResult<OpenedArchive> {
        val json = JSONArray(parts.map { JSONObject().put("fd", it.fd).put("uri", it.uri).put("name", it.name) }).toString()
        return call({
            try {
                calls.openSet(json, treeUri, onPrimaryStorage)
            } catch (e: LinkageError) {
                parts.filter { it.fd >= 0 }.forEach { calls.closeUnopened(it.fd) }
                throw e
            }
        }) { ok ->
            val o = ok as JSONObject
            OpenedArchive(ArchiveHandle(o.getLong("handle")), parts.first().name, o.getLong("size"))
        }
    }

    override fun volumeNames(picked: String, names: List<String>): EngineResult<List<String>?> =
        call({ calls.volumeNames(picked, JSONArray(names).toString()) }) { ok ->
            if (ok == JSONObject.NULL) null else (ok as JSONArray).strings()
        }

    override fun plan(archive: ArchiveHandle, outputDir: String, password: String?, otherVolume: Boolean): EngineResult<SpacePlan> =
        call({ calls.plan(archive.id, outputDir, password.orEmpty(), otherVolume) }) { ok ->
            val o = ok as JSONObject
            SpacePlan(
                outputDir = o.getString("outputDir"),
                neededBytes = o.getLong("needed"),
                normalNeedsBytes = o.optLong("normalNeeds", 0),
                freeBytes = o.getLong("free"),
                solidBlockBound = o.getBoolean("solidBlockBound"),
                archiveKeptWhole = o.getBoolean("archiveKeptWhole"),
                fileBoundBytes = o.optLong("fileBoundSize", 0),
                fileBoundParts = o.optInt("fileBoundParts", 0),
                refusedNames = o.getJSONArray("refusedNames").strings(),
                keptForOtherVolume = o.optBoolean("keptForOtherVolume", false),
                keptNotInPlace = o.optBoolean("keptNotInPlace", false),
                renamedCount = o.getInt("renamedCount"),
                renamedNames = o.getJSONArray("renamedNames").objects().map {
                    RenamedName(it.getString("from"), it.getString("to"))
                },
            )
        }

    override fun start(archive: ArchiveHandle, outputDir: String, password: String?, outputTreeUri: String?, otherVolume: Boolean): EngineResult<RunId> =
        call({ calls.start(archive.id, outputDir, password.orEmpty(), outputTreeUri.orEmpty(), otherVolume) }) { ok -> RunId(ok as String) }

    override fun progress(run: RunId): Progress =
        when (val r = call({ calls.progress(run.id) }) { ok -> progressOf(ok as JSONObject) }) {
            is EngineResult.Ok -> r.value
            is EngineResult.Err -> Progress(RunState.Failed, 0, 0, 0, 0, 0, r.error)
        }

    override fun cancel(run: RunId) {
        call({ calls.cancel(run.id) }) { }
    }

    override fun finish(run: RunId): EngineResult<Unit> = call({ calls.finish(run.id) }) { }

    override fun listRuns(): List<UnfinishedRun> =
        when (val r = call({ calls.listRuns() }) { ok -> (ok as JSONArray).objects().map(::unfinishedOf) }) {
            is EngineResult.Ok -> r.value
            is EngineResult.Err -> emptyList()
        }

    override fun restore(run: RunId): EngineResult<Restored> =
        call({ calls.restore(run.id) }) { ok -> Restored.valueOf(ok as String) }

    override fun restoreWith(run: RunId, password: String?): EngineResult<RestoreResult> =
        call({ calls.restoreWith(run.id, password.orEmpty()) }) { ok -> restoreOf(ok as JSONObject) }

    private fun restoreOf(o: JSONObject): RestoreResult {
        fun names(key: String): List<String> = o.getJSONArray(key).let { a -> (0 until a.length()).map(a::getString) }
        return RestoreResult(
            how = Restored.valueOf(o.getString("how")),
            changed = o.getInt("changed"),
            unchecked = o.getInt("unchecked"),
            changedNames = names("changedNames"),
            uncheckedNames = names("uncheckedNames"),
        )
    }

    override fun forget(run: RunId): EngineResult<Unit> = call({ calls.forget(run.id) }) { }

    override fun release(archive: ArchiveHandle) {
        call({ calls.release(archive.id) }) { }
    }

    /**
     * Makes a native call and reads its answer. A malformed answer, an
     * exception thrown from the library (a panic caught on the Rust side) or
     * a library that failed to load becomes an internal error instead of
     * crashing the app.
     */
    private fun <T> call(native: () -> String?, read: (Any) -> T): EngineResult<T> {
        val text = try {
            native()
        } catch (e: RuntimeException) {
            return internal(e.message ?: e.toString())
        } catch (e: LinkageError) {
            return internal("The engine could not be loaded: ${e.message ?: e}")
        } ?: return internal("The engine gave no answer")
        return try {
            val o = JSONObject(text)
            if (o.has("err")) {
                EngineResult.Err(errorOf(o.getJSONObject("err")))
            } else {
                EngineResult.Ok(read(o.get("ok")))
            }
        } catch (e: RuntimeException) {
            // JSONException, or a value of an unexpected type.
            internal("The engine's answer could not be read: ${e.message ?: e}")
        }
    }

    private fun internal(message: String) = EngineResult.Err(EngineError(ErrorKind.Internal, message))

    private fun kindOf(name: String) = ErrorKind.entries.firstOrNull { it.name == name } ?: ErrorKind.Internal

    private fun errorOf(o: JSONObject) =
        o.getString("kind").let { kind ->
            val known = ErrorKind.entries.any { it.name == kind }
            val detail = if (known) o.optJSONObject("detail")?.let(::detailOf) else ErrorDetail.UnknownKind
            EngineError(kindOf(kind), o.getString("message"), detail)
        }

    /** A code this app doesn't know gives no detail: the English messa
```

### Core Architecture Module: `android/app/src/release/java/dev/hatchzip/app/ReleaseEngine.kt`
```
package dev.hatchzip.app

import android.app.Application
import android.content.Context
import android.content.Intent
import dev.hatchzip.app.engine.Engine
import dev.hatchzip.app.engine.NativeEngine
import java.io.File

/**
 * The engine of release builds: the real one, through the JNI bridge. Run
 * records go in the app's no-backup folder, since a journal restored onto
 * another phone would describe files that are not there.
 */
internal fun createEngine(app: Application): Engine =
    NativeEngine(stateDir(app).path)

private fun stateDir(context: Context) = File(context.noBackupFilesDir, "state")

/** Whether a run is waiting to be continued or restored, without loading the engine. */
internal fun hasPausedRun(context: Context): Boolean = PausedRuns.anyIn(File(stateDir(context), "runs"))

/** Release builds have no test knobs; debug builds read them here (src/debug). */
@Suppress("UNUSED_PARAMETER")
internal fun applyDebugIntent(intent: Intent?) = Unit

```

### Core Architecture Module: `crates/core/examples/held_drive.rs`
```
//! Extracts an archive the way a front end that is handed an open file does
//! (Android's picked documents): it opens `<archive>`, renames it to
//! `<moved-to>` at once, and extracts it through `session::open_held`, so no
//! step can reach it by its old name. Its progress files go in
//! `<progress folder>`, where no extraction by path looks. Run again, it
//! opens `<moved-to>` and goes on with the extraction in the progress folder,
//! which takes it up only if `<moved-to>` is the file it began on.
//!
//! The archive is kept unless `--in-place` is given; a run taken up goes on
//! as it began, whatever is given.
//!
//! For `.claude/skills/verify/bin/hatchzip-ctl`, on archives it generated.
//! Prints one JSON line saying how it went: `"state"` is `fresh`, `resumed`
//! or `finished` (the run had got past its last commit).
//!
//! ```sh
//! held_drive <archive> <moved-to> <progress folder> <output folder> [--in-place]
//! ```

use std::fs::{self, OpenOptions};
use std::path::PathBuf;
use std::sync::Arc;
use std::sync::atomic::AtomicBool;

use anyhow::{Context, Result, bail, ensure};
use hatchzip_core::archive::storage::Reads;
use hatchzip_core::engine::{Outcome, Progress, Run};
use hatchzip_core::journal::Paths;
use hatchzip_core::session::{self, Output, State};

fn main() {
    match drive() {
        Ok(state) => println!("{{\"ok\":true,\"state\":\"{state}\"}}"),
        Err(e) => {
            let error = format!("{e:#}").replace('\\', "\\\\").replace('"', "\\\"");
            println!("{{\"ok\":false,\"error\":\"{error}\"}}");
            std::process::exit(1);
        }
    }
}

fn drive() -> Result<&'static str> {
    let mut args: Vec<PathBuf> = std::env::args_os().skip(1).map(PathBuf::from).collect();
    let in_place = args.last().is_some_and(|a| a.as_os_str() == "--in-place");
    if in_place {
        args.pop();
    }
    let [name, moved, progress, out] = args.as_slice() else {
        bail!(
            "usage: held_drive <archive> <moved-to> <progress folder> <output folder> [--in-place]"
        );
    };
    let open = |p: &PathBuf| {
        OpenOptions::new()
            .read(true)
            .write(true)
            .open(p)
            .with_context(|| format!("opening {}", p.display()))
    };
    let file = if moved.exists() {
        open(moved)?
    } else {
        let file = open(name)?;
        fs::rename(name, moved).context("renaming the open archive away")?;
        file
    };
    fs::create_dir_all(progress).context("creating the progress folder")?;
    let paths = Paths::held(name, progress);
    let reads = Arc::new(Reads::default());
    let state = session::open_held(
        &file,
        name,
        &paths,
        Output::Named(out.clone()),
        None,
        true,
        None,
        &reads,
    )?;
    let (job, journal, how) = match state {
        State::Fresh(job, out) => {
            let keep = !in_place;
            ensure!(session::plan(&job, &out, false, 0, keep)?.fits, "no room");
            let journal = session::begin(&job, &paths, out, keep, None)?;
            (job, journal, "fresh")
        }
        State::Resume(job, journal) => {
            session::clear_uncommitted(&job, &journal.output)?;
            (job, journal, "resumed")
        }
        State::Orphan(mut journal) => {
            hatchzip_core::engine::finish_orphaned(&mut journal, &paths)?;
            return Ok("finished");
        }
    };
    let stop = AtomicBool::new(false);
    let run = Run {
        job,
        journal,
        paths,
        stop: &stop,
        progress: Progress {
            on_bytes: Box::new(|_| {}),
            on_commit: Box::new(|_| {}),
        },
        keep_free: 0,
    };
    match run.execute()? {
        Outcome::Finished(_) => Ok(how),
        Outcome::Paused => bail!("paused"),
    }
}

```

### Core Architecture Module: `crates/core/src/archive/bound_volume.rs`
```
use std::fs::File;
use std::io;
use std::sync::OnceLock;

use serde::{Deserialize, Serialize};
use sha2::{Digest, Sha256};

use crate::platform;

const PREFIX_LEN: usize = 64;
const SAMPLE_LEN: usize = 64 * 1024;

#[derive(Clone, PartialEq, Eq, Serialize, Deserialize)]
struct Fingerprint {
    len: usize,
    sha256: [u8; 32],
}

/// The prefix survives truncation. Longer fingerprints also let a new run
/// recognize that prefix after the filesystem gives the volume a new ID.
#[derive(Clone, Serialize, Deserialize)]
pub(crate) struct VolumeBinding {
    id: platform::FileId,
    prefix: Vec<u8>,
    fingerprints: Vec<Fingerprint>,
    #[serde(skip)]
    checked_id: OnceLock<platform::FileId>,
}

impl PartialEq for VolumeBinding {
    fn eq(&self, other: &Self) -> bool {
        self.id == other.id
            && self.prefix == other.prefix
            && self.fingerprints == other.fingerprints
    }
}

impl Eq for VolumeBinding {}

impl VolumeBinding {
    pub(crate) fn capture(file: &File) -> io::Result<Self> {
        let len = file.metadata()?.len();
        if len == 0 {
            return Err(io::Error::other("the original volume is empty"));
        }
        check_link_count(file)?;
        let mut sample = vec![0; len.min(SAMPLE_LEN as u64) as usize];
        read_into(file, &mut sample)?;
        let prefix = sample[..sample.len().min(PREFIX_LEN)].to_vec();
        let mut fingerprints = Vec::new();
        let mut sha = Sha256::new();
        let mut covered = 0;
        for end in std::iter::successors(Some(PREFIX_LEN * 2), |n| Some(n * 2))
            .take_while(|&n| n < sample.len())
            .chain(std::iter::once(sample.len()))
        {
            sha.update(&sample[covered..end]);
            fingerprints.push(Fingerprint {
                len: end,
                sha256: sha.clone().finalize().into(),
            });
            covered = end;
        }
        Ok(Self {
            id: platform::file_id(file)?,
            prefix,
            fingerprints,
            checked_id: OnceLock::new(),
        })
    }

    /// During restore only bytes below the append point are original.
    pub(crate) fn matches(&self, file: &File, unchanged: u64) -> io::Result<bool> {
        let available = file.metadata()?.len().min(unchanged);
        if available == 0 || !(1..=PREFIX_LEN).contains(&self.prefix.len()) {
            return Ok(false);
        }
        let mut prefix = [0; PREFIX_LEN];
        let count = available.min(self.prefix.len() as u64) as usize;
        read_into(file, &mut prefix[..count])?;
        if !self.prefix.starts_with(&prefix[..count]) {
            return Ok(false);
        }
        if self.fingerprints.is_empty() || !self.check_fingerprint(file, available)? {
            return Ok(false);
        }
        check_link_count(file)?;
        Ok(true)
    }

    /// Whether `file` is the volume itself, cut to nothing by the run.
    /// Nothing is left to compare, so it is known by its identity, and
    /// removing an empty file loses no data.
    /// A file whose identity can't be read is not taken for the volume.
    pub(crate) fn emptied(&self, file: &File) -> io::Result<bool> {
        Ok(file.metadata()?.len() == 0
            && platform::file_id(file).is_ok_and(|id| id == self.id)
            && platform::file_link_count(file)? == 1)
    }

    /// The most of a file's start a binding looks at.
    pub(crate) const SAMPLED: usize = SAMPLE_LEN;

    /// [`Self::matches`] on the first bytes of a file, read already: those
    /// still as they were when this was captured, up to [`Self::SAMPLED`].
    /// Links are not looked at.
    pub(crate) fn matches_start(&self, start: &[u8]) -> bool {
        if start.is_empty() || !(1..=PREFIX_LEN).contains(&self.prefix.len()) {
            return false;
        }
        let count = start.len().min(self.prefix.len());
        if !self.prefix.starts_with(&start[..count]) {
            return false;
        }
        match self
            .fingerprints
            .iter()
            .rev()
            .find(|f| f.len <= start.len())
        {
            Some(f) => <[u8; 32]>::from(Sha256::digest(&start[..f.len])) == f.sha256,
            None => !self.fingerprints.is_empty(),
        }
    }

    fn check_fingerprint(&self, file: &File, available: u64) -> io::Result<bool> {
        let id = platform::file_id(file)?;
        if self.checked_id.get() == Some(&id) {
            return Ok(true);
        }
        // Truncation can leave a shorter prefix than the original sample.
        // Check the longest fingerprint that still fits. Smaller prefixes
        // than the first checkpoint are checked against their recorded bytes.
        if let Some(sample) = self
            .fingerprints
            .iter()
            .rev()
            .find(|sample| sample.len as u64 <= available)
        {
            let mut bytes = vec![0; sample.len];
            read_into(file, &mut bytes)?;
            if <[u8; 32]>::from(Sha256::digest(&bytes)) != sample.sha256 {
                return Ok(false);
            }
            let _ = self.checked_id.set(id);
        }
        Ok(true)
    }
}

/// A kept volume never shrinks, so both ends remain available. Small
/// volumes are hashed in full and large ones require only bounded reads.
pub(crate) fn kept_sample(file: &File, len: u64) -> io::Result<[u8; 32]> {
    if file.metadata()?.len() != len {
        return Err(io::Error::other("the original volume length changed"));
    }
    let prefix = len.min(SAMPLE_LEN as u64) as usize;
    let suffix = (len - prefix as u64).min(SAMPLE_LEN as u64) as usize;
    let mut bytes = vec![0; prefix];
    read_into(file, &mut bytes)?;
    let mut digest = Sha256::new();
    digest.update(&bytes);
    platform::read_exact_at(file, &mut bytes[..suffix], len - suffix as u64)?;
    digest.update(&bytes[..suffix]);
    Ok(digest.finalize().into())
}

fn check_link_count(file: &File) -> io::Result<()> {
    if platform::file_link_count(file)? != 1 {
        return Err(io::Error::other("the archive volume has another hard link"));
    }
    Ok(())
}

/// Positional, because the first volume's handle is shared with the
/// archive's readers.
fn read_into(file: &File, bytes: &mut [u8]) -> io::Result<()> {
    platform::read_exact_at(file, bytes, 0)
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::io::{Seek, SeekFrom, Write};

    #[test]
    fn checks_only_the_recorded_bytes_that_survived_a_cut() {
        let named = tempfile::NamedTempFile::new().unwrap();
        let mut file = named.as_file();
        file.write_all(&[1; 80]).unwrap();
        let binding = VolumeBinding::capture(file).unwrap();
        file.set_len(17).unwrap();
        assert!(binding.matches(file, u64::MAX).unwrap());

        file.seek(SeekFrom::End(0)).unwrap();
        file.write_all(&[2; 70]).unwrap();
        assert!(binding.matches(file, 17).unwrap());
        let reopened: VolumeBinding =
            serde_json::from_slice(&serde_json::to_vec(&binding).unwrap()).unwrap();
        assert!(!reopened.matches(file, u64::MAX).unwrap());

        file.seek(SeekFrom::Start(0)).unwrap();
        file.write_all(&[3]).unwrap();
        assert!(!binding.matches(file, 17).unwrap());
    }

    #[test]
    fn verifies_a_copied_volume_and_checks_beyond_the_small_prefix() {
        let original = tempfile::NamedTempFile::new().unwrap();
        let mut source = original.as_file();
        let mut data = vec![b'a'; SAMPLE_LEN];
        source.write_all(&data).unwrap();
        let binding = VolumeBinding::capture(source).unwrap();

        let copy = tempfile::NamedTempFile::new().unwrap();
        let mut destination = copy.as_file();
        assert_ne!(
            platform::file_id(source).unwrap(),
            platform::file_id(destination).unwrap()
        );
        data[4096] = b'b';
        destination.write_all(&data).unwrap();
        assert!(!binding.matches(destination, u64::MAX).unwrap());

        data[4096] = b'a';
        destination.seek(SeekFrom::Start(0)).unwrap();
        destination.write_all(&data).unwrap();
        destination.set_len(20 * 1024).unwrap();
        assert!(binding.matches(destination, u64::MAX).unwrap());
    }

    /// Bytes that differ at every offset, so a change anywhere shows.
    fn varied(len: usize) -> Vec<u8> {
        (0..len).map(|i| (i * 31 % 251) as u8).collect()
    }

    fn file_with(bytes: &[u8]) -> tempfile::NamedTempFile {
        let named = tempfile::NamedTempFile::new().unwrap();
        named.as_file().write_all(bytes).unwrap();
        named
    }

    /// A new run reads the binding back from the journal, without what an
    /// earlier run learned about the file.
    fn reloaded(binding: &VolumeBinding) -> VolumeBinding {
        serde_json::from_slice(&serde_json::to_vec(binding).unwrap()).unwrap()
    }

    #[test]
    fn a_truncated_volume_matches_on_the_fingerprints_that_still_fit() {
        let data = varied(SAMPLE_LEN);
        let original = file_with(&data);
        let file = original.as_file();
        let binding = VolumeBinding::capture(file).unwrap();
        assert!(binding.fingerprints.len() > 2);

        // Between two checkpoints, and below the first one, which leaves
        // only the recorded prefix to compare.
        for cut in [SAMPLE_LEN as u64 - 1, 1000, 129, 100, PREFIX_LEN as u64, 1] {
            file.set_len(cut).unwrap();
            assert!(binding.matches(file, u64::MAX).unwrap(), "cut to {cut}");
            assert!(reloaded(&binding).matches(file, u64::MAX).unwrap());
        }
    }

    #[test]
    fn a_volume_with_a_new_id_is_recognized_by_its_bytes() {
        let data = varied(SAMPLE_LEN * 2);
        let original = file_with(&data);
        let binding = reloaded(&VolumeBinding::capture(original.as_file()).unwrap());

        // As a filesystem that renumbers files on remount would show it: the
        // same bytes, already cut by the run, under another ID.
        for cut in
```

### Core Architecture Module: `crates/core/src/archive/dmg.rs`
```
//! A spike of a reader for UDIF disk images (`.dmg`), step 1 of the plan in
//! docs/dmg.md: the koly trailer, the `blkx` tables in the property list,
//! and a `Read + Seek` view of the disk that decodes one chunk at a time.
//!
//! Not wired into format detection yet. It is compiled only by
//! `crates/core/tests/dmg.rs`, which includes this file by path.
//!
//! Every number in the image is checked before anything is allocated from
//! it: the chunks must tile the disk exactly, each compressed chunk decodes
//! to at most `MAX_CHUNK_SECTORS` sectors, and every byte range lies inside
//! the data fork.

use std::io::{self, Read, Seek, SeekFrom};

use anyhow::{Context, Result, bail, ensure};
use flate2::read::ZlibDecoder;

const SECTOR: u64 = 512;
const KOLY_LEN: u64 = 512;
/// The property lists measured in docs/dmg.md are about 10 KiB. Each chunk
/// takes about 54 bytes of base64, so 16 MiB still lists some 300,000
/// chunks, 300 GiB of disk at the 1 MiB `hdiutil` writes.
const MAX_PLIST: u64 = 16 << 20;
/// `hdiutil` writes chunks of at most 2048 sectors (1 MiB); this leaves room
/// for other writers while keeping one decoded chunk at 16 MiB.
const MAX_CHUNK_SECTORS: u64 = 1 << 15;
const MAX_CHUNK_BYTES: u64 = MAX_CHUNK_SECTORS * SECTOR;
/// A compressed chunk may come out slightly larger than its sectors.
const MAX_STORED_BYTES: u64 = MAX_CHUNK_BYTES + (64 << 10);

const MISH_HEADER: usize = 204;
const MISH_ENTRY: usize = 40;

const CHUNK_ZERO: u32 = 0;
const CHUNK_RAW: u32 = 1;
const CHUNK_IGNORED: u32 = 2;
const CHUNK_ADC: u32 = 0x8000_0004;
const CHUNK_ZLIB: u32 = 0x8000_0005;
const CHUNK_BZIP2: u32 = 0x8000_0006;
const CHUNK_LZFSE: u32 = 0x8000_0007;
const CHUNK_LZMA: u32 = 0x8000_0008;
const CHUNK_COMMENT: u32 = 0x7fff_fffe;
const CHUNK_END: u32 = 0xffff_ffff;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(crate) enum Kind {
    /// Zero-filled, or a range the image marks as ignored: no stored bytes.
    Zero,
    Raw,
    Zlib,
}

/// One chunk, in disk sectors and file bytes.
#[derive(Debug, Clone, PartialEq, Eq)]
pub(crate) struct Chunk {
    pub(crate) kind: Kind,
    pub(crate) first_sector: u64,
    pub(crate) sector_count: u64,
    /// Offset of the stored bytes in the image file.
    pub(crate) offset: u64,
    pub(crate) length: u64,
}

impl Chunk {
    fn end_sector(&self) -> u64 {
        self.first_sector + self.sector_count
    }
}

struct Koly {
    data_fork_offset: u64,
    data_fork_length: u64,
    xml_offset: u64,
    xml_length: u64,
    sector_count: u64,
}

/// The decoded disk of a UDIF image, read on demand.
pub(crate) struct Disk<R> {
    inner: R,
    chunks: Vec<Chunk>,
    size: u64,
    pos: u64,
    /// The last chunk decoded, so reads in small pieces decode it once.
    cached: Option<(usize, Vec<u8>)>,
}

impl<R: Read + Seek> Disk<R> {
    /// Reads the trailer and the chunk tables and checks them. Refuses
    /// chunks compressed with a codec this reader doesn't decode, so nothing
    /// fails halfway through a read.
    pub(crate) fn open(mut inner: R) -> Result<Self> {
        let file_len = inner
            .seek(SeekFrom::End(0))
            .context("can't seek the disk image")?;
        let koly = read_koly(&mut inner, file_len)?;
        let mut xml = vec![0; koly.xml_length as usize];
        inner
            .seek(SeekFrom::Start(koly.xml_offset))
            .and_then(|_| inner.read_exact(&mut xml))
            .context("can't read the disk image's property list")?;
        let mut chunks = Vec::new();
        for table in blkx_tables(&xml)? {
            chunks.extend(parse_mish(&table, &koly)?);
        }
        chunks.sort_by_key(|c| c.first_sector);
        let mut next = 0;
        for c in &chunks {
            ensure!(
                c.first_sector >= next,
                "the disk image's chunks overlap at sector {}; the image is damaged",
                c.first_sector
            );
            ensure!(
                c.first_sector == next,
                "the disk image's chunks leave sectors {next} to {} undefined; the image is damaged",
                c.first_sector
            );
            next = c.end_sector();
        }
        ensure!(
            next == koly.sector_count,
            "the disk image's chunks cover {next} sectors, but its trailer says {}; the image is damaged",
            koly.sector_count
        );
        let size = koly
            .sector_count
            .checked_mul(SECTOR)
            .context("the disk image's sector count is too large; the image is damaged")?;
        Ok(Self {
            inner,
            chunks,
            size,
            pos: 0,
            cached: None,
        })
    }

    pub(crate) fn chunks(&self) -> &[Chunk] {
        &self.chunks
    }

    pub(crate) fn len(&self) -> u64 {
        self.size
    }

    fn decoded(&mut self, index: usize) -> io::Result<&[u8]> {
        if self.cached.as_ref().is_none_or(|(i, _)| *i != index) {
            self.cached = None;
            let c = &self.chunks[index];
            let mut stored = vec![0; c.length as usize];
            self.inner.seek(SeekFrom::Start(c.offset))?;
            self.inner.read_exact(&mut stored)?;
            let expected = c.sector_count * SECTOR;
            let data = match c.kind {
                Kind::Raw => stored,
                Kind::Zlib => {
                    let mut out = Vec::with_capacity(expected as usize);
                    ZlibDecoder::new(&stored[..])
                        .take(expected + 1)
                        .read_to_end(&mut out)?;
                    out
                }
                Kind::Zero => unreachable!("zero chunks are never decoded"),
            };
            if data.len() as u64 != expected {
                return Err(io::Error::new(
                    io::ErrorKind::InvalidData,
                    format!(
                        "chunk at sector {} decodes to {} bytes instead of {expected}; the image is damaged",
                        c.first_sector,
                        data.len()
                    ),
                ));
            }
            self.cached = Some((index, data));
        }
        Ok(&self.cached.as_ref().expect("filled above").1)
    }
}

impl<R: Read + Seek> Read for Disk<R> {
    fn read(&mut self, buf: &mut [u8]) -> io::Result<usize> {
        if buf.is_empty() || self.pos >= self.size {
            return Ok(0);
        }
        let sector = self.pos / SECTOR;
        let index = self.chunks.partition_point(|c| c.end_sector() <= sector);
        let c = &self.chunks[index];
        let start = c.first_sector * SECTOR;
        let end = c.end_sector() * SECTOR;
        let n = (buf.len() as u64).min(end - self.pos) as usize;
        let within = (self.pos - start) as usize;
        if c.kind == Kind::Zero {
            buf[..n].fill(0);
        } else {
            let data = self.decoded(index)?;
            buf[..n].copy_from_slice(&data[within..within + n]);
        }
        self.pos += n as u64;
        Ok(n)
    }
}

impl<R> Seek for Disk<R> {
    fn seek(&mut self, pos: SeekFrom) -> io::Result<u64> {
        let target = match pos {
            SeekFrom::Start(p) => Some(p),
            SeekFrom::End(d) => self.size.checked_add_signed(d),
            SeekFrom::Current(d) => self.pos.checked_add_signed(d),
        };
        let target = target.ok_or_else(|| {
            io::Error::new(
                io::ErrorKind::InvalidInput,
                "seek before the start of the disk",
            )
        })?;
        self.pos = target;
        Ok(target)
    }
}

fn be32(b: &[u8], at: usize) -> u32 {
    u32::from_be_bytes(b[at..at + 4].try_into().expect("4 bytes"))
}

fn be64(b: &[u8], at: usize) -> u64 {
    u64::from_be_bytes(b[at..at + 8].try_into().expect("8 bytes"))
}

fn read_koly<R: Read + Seek>(r: &mut R, file_len: u64) -> Result<Koly> {
    ensure!(
        file_len >= KOLY_LEN,
        "the file is too short to be a disk image"
    );
    let mut k = [0; KOLY_LEN as usize];
    r.seek(SeekFrom::Start(file_len - KOLY_LEN))
        .and_then(|_| r.read_exact(&mut k))
        .context("can't read the disk image's trailer")?;
    ensure!(
        &k[0..4] == b"koly",
        "no UDIF trailer at the end of the file; it is not a .dmg disk image"
    );
    ensure!(
        be32(&k, 4) == 4 && be32(&k, 8) == KOLY_LEN as u32,
        "the disk image's trailer has version {} and size {}, which this reader doesn't know",
        be32(&k, 4),
        be32(&k, 8)
    );
    let koly = Koly {
        data_fork_offset: be64(&k, 24),
        data_fork_length: be64(&k, 32),
        xml_offset: be64(&k, 216),
        xml_length: be64(&k, 224),
        sector_count: be64(&k, 492),
    };
    let body = file_len - KOLY_LEN;
    let within =
        |offset: u64, length: u64| offset.checked_add(length).is_some_and(|end| end <= body);
    ensure!(
        within(koly.data_fork_offset, koly.data_fork_length),
        "the disk image's data fork runs past the end of the file; the image is damaged or cut short"
    );
    ensure!(
        koly.xml_length > 0 && within(koly.xml_offset, koly.xml_length),
        "the disk image's property list runs past the end of the file; the image is damaged or cut short"
    );
    ensure!(
        koly.xml_length <= MAX_PLIST,
        "the disk image's property list is {} bytes, more than this reader accepts",
        koly.xml_length
    );
    Ok(koly)
}

/// The decoded `Data` of every entry in `resource-fork/blkx`. A minimal
/// scan, not a plist parser: in the images `hdiutil` writes, `blkx` is an
/// array of dicts whose only `<data>` element is the `mish` table.
fn blkx_tables(xml: &[u8]) -> Result<Vec<Vec<u8>>> {
    let xml = std::str::from_utf8(xml).context("the disk image's property list is not UTF-8")?;
    let missing = || {
        anyhow::anyhow!("the disk image's property list has no blkx table; the image is damaged")
    };
    let after_key = xml.find("<key>blkx</key
```

### Core Architecture Module: `crates/core/src/archive/fixtures/7z/generate.py`
```
"""Regenerate the 7z fixtures with Python 3 and 7-Zip (`7zz`, or set SEVENZIP)."""

import os
from pathlib import Path
import shutil
import subprocess
import tempfile

HERE = Path(__file__).resolve().parent
SEVENZIP = os.environ.get("SEVENZIP", "7zz")


def noise(length, seed):
    x = seed
    out = bytearray()
    for _ in range(length):
        x = (x * 1103515245 + 12345) & 0x7FFFFFFF
        out.append((x >> 16) & 0xFF)
    return bytes(out)


def text(length, seed):
    words = [noise(2 + i % 5, 1000 + i).hex() for i in range(32)]
    x = seed
    out = bytearray()
    line = 0
    while len(out) < length:
        picked = []
        for _ in range(3):
            x = (x * 1103515245 + 12345) & 0x7FFFFFFF
            picked.append(words[(x >> 16) % len(words)])
        out += f"{line:06} {' '.join(picked)} loads the level and its textures\n".encode()
        line += 1
    return bytes(out[:length])


# The larger tree: enough output for 7-Zip's own block size at -mx=1, 1 MiB.
LARGE = {
    "game/data/a.txt": text(600_000, 1),
    "game/data/b.txt": text(900_000, 2),
    "game/data/noise.bin": noise(40_000, 3),
    "game/data/c.txt": text(700_000, 4),
    "game/readme.txt": b"7z restart point fixture\n",
}

# The smaller tree. 7-Zip sorts a solid block by extension, so the random
# file comes last, from 450,000 on: it lies across the 524,288 mark, and the
# 128 KiB block that starts there cannot be compressed.
SMALL = {
    "game/a.txt": text(200_000, 5),
    "game/noise.bin": noise(90_000, 6),
    "game/b.txt": text(250_000, 7),
    "game/readme.txt": b"7z restart point fixture\n",
}

# Text alone, for the archive written on one thread.
PLAIN = {
    "game/a.txt": text(200_000, 5),
    "game/b.txt": text(250_000, 7),
    "game/readme.txt": b"7z restart point fixture\n",
}

# Six files for one solid block, in the order 7-Zip packs them: random
# files, which a compressor can only store, between text files. Their output
# lies at 0, 3,000, 15,000, 25,000, 39,000 and 41,000 of the block.
SOLID = {
    "game/a.bin": noise(3_000, 11),
    "game/b.bin": noise(12_000, 12),
    "game/c.txt": text(10_000, 13),
    "game/d.txt": text(14_000, 14),
    "game/e.bin": noise(2_000, 15),
    "game/f.txt": text(8_000, 16),
}

# One text file, for a block of one file.
ALONE = {
    "game/a.txt": text(30_000, 17),
}

# What the method fixtures hold, a few KiB.
TINY = {
    "game/text.txt": text(20_000, 8),
    "game/tool.exe": b"MZ" + bytes(range(256)) * 20,
}


def make(name, files, *switches):
    target = HERE / name
    target.unlink(missing_ok=True)
    with tempfile.TemporaryDirectory() as tmp:
        for path, data in files.items():
            file = Path(tmp) / path
            file.parent.mkdir(parents=True, exist_ok=True)
            file.write_bytes(data)
            # A fixed time, so a rebuilt fixture has the same header.
            os.utime(file, (1_700_000_000, 1_700_000_000))
        for folder in sorted(Path(tmp).rglob("*")):
            if folder.is_dir():
                os.utime(folder, (1_700_000_000, 1_700_000_000))
        subprocess.run(
            [SEVENZIP, "a", "-bso0", "-bsp0", str(target), "game", *switches],
            cwd=tmp,
            check=True,
        )


if shutil.which(SEVENZIP) is None:
    raise SystemExit(f"{SEVENZIP} is not on PATH")

make("resets.7z", LARGE, "-mx=1", "-mmt=4")
make("dense.7z", SMALL, "-m0=lzma2:d=64k:c=128k", "-mmt=4")
make("one-piece.7z", PLAIN, "-m0=lzma2:d=64k", "-mmt=1")
make("lzma.7z", TINY, "-m0=lzma")
make("ppmd.7z", TINY, "-m0=ppmd")
make("filter.7z", TINY, "-m0=bcj", "-m1=lzma2")
make("bcj2.7z", TINY, "-m0=bcj2", "-m1=lzma2", "-m2=lzma", "-m3=lzma", "-mb0:1", "-mb0s1:2", "-mb0s2:3")
make("encrypted.7z", TINY, "-mx=1", "-pfixture")
# 4 KiB LZMA2 blocks, so the random files lie in chunks of their own. Without
# `-ms=100f1g`, 7-Zip gives every stored file a block to itself.
make("solid-lzma2.7z", SOLID, "-m0=lzma2:d=4k:c=4k", "-mmt=2", "-ms=on")
make("solid-copy.7z", SOLID, "-m0=copy", "-ms=100f1g")
make("solid-deflate.7z", SOLID, "-m0=deflate", "-ms=on")
make("one-file.7z", ALONE, "-m0=lzma2:d=64k", "-mmt=1")
# 256 MiB of zeros, more than a block may hold in memory while it is decoded
# on several threads (crates/core/tests/sevenz_memory.rs).
ZEROS = {"game/zeros.bin": bytes(256 << 20)}
make("zeros-one-piece.7z", ZEROS, "-m0=lzma2:d=1m", "-mmt=1")
make("zeros-blocks.7z", ZEROS, "-m0=lzma2:d=1m:c=4m", "-mmt=4")

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #649** (2026-12-14): **can't extract**
  *Symptoms*: ### Description  If we have enough empty size, so why we download hatchzip? <img width="972" height="468" alt="image" src="https://github.com/user-attachments/assets/a40319ac-1cee-4c68-9994-bd665e91774a" />  ### Which app  Desktop app  ### HatchZip version  0.1.14  ### Operating system and version  win11  ### Filesystem of the disk the archive is on  NTFS  ### Archive format  rar  ### Approximate archive size and file count  102Gb - 21parts  ### The exact command or steps  extract  ### Full output  ```text . ```  ### Was the run interrupted or resumed?  It was interrupted (crash, Ctrl+C, power loss, disk full) and not resumed yet  ### Additional context  _No response_
  **Post-Mortem & Fix Analysis**:
  > This happens because the entire 104.9 GB archive is **one single file** (`****.iso`) split across all 21 RAR parts.  HatchZip normally saves disk space by extracting and verifying files one batch at a time and deleting finished archive parts as it goes. That works well on archives with many files (or a single huge stored/deflated file in a ZIP/tar, or a single-volume stored RAR).  For RAR archives right now, HatchZip cannot free space mid-file when one file is split across multiple volumes (and for compressed RAR entries, UnRAR cannot save/resume decoder state partway through a file). Because all 21 parts belong to that single 104.9 GB file, none of the parts can be deleted until the entire `.iso` finishes extracting and passes verification, which is why the space check says it needs ~104.8 GB free up front.  If this archive has many separate files instead of one giant `.iso`, HatchZip would delete parts as it goes and need far less free space. For this specific archive (one 104.9 GB f
  > Shipped in #660: when a single file runs across every part of a split archive, HatchZip now says that's why it needs room for the whole file, and suggests extracting somewhere else. This will be in 0.2.0.

- **Issue #237** (2026-12-06): **GUI: the space panel stays stale after a run stops with no space**
  *Symptoms*: The main window's runner callback does not set the plan from the task, and the panel marks itself stale only for done or failed phases. After `Update::NoSpace` the panel still shows the old plan, typically "Sufficient disk space", next to the footer's "Insufficient disk space". Direction: set the plan in the callback like the task window does, and mark the panel stale for `no_space` too. Pointers: `crates/gui/src/main_window.rs` (the Runner install callback), `crates/gui/ui/main-window.slint` (`SpacePanel stale`). 
  **Post-Mortem & Fix Analysis**:
  > Working on this. The fix will come in its own pull request with a regression test, and that pull request will close this.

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

### Incident Patch 1: `785f83ef` (2026-12-14)
**Commit Message**: fix(core): wait out a stalled free-space rewrite, and read in-flight bytes once the writer is done (#656)

The test free-space file is read again while a rewrite leaves it empty,
for at most 1000 tries of 1 ms. On a loaded ubuntu-24.04 runner a
rewrite kept it empty longer than that and the read failed with "no
free space". The limit is now 30 seconds of wall time. A new test
stalls a rewrite for 2 seconds; it failed with the old limit.

a_failed_writer_leaves_nothing_in_flight read the in-flight count right
after a send or done failed. That failure only means the writer's
channel closed: the chunks queued in it can still be dropping on the
writer's thread (2 MiB were still counted on CI). The test now waits
for the writer to be done with the file on every path. The engine's
room check never runs after a send failed, so callers can't see it.

**File**: `crates/core/src/fsutil.rs` (modified, +25/-5)
```diff
@@ -1,7 +1,7 @@
 use std::fs;
 use std::io::Write;
 use std::path::{Path, PathBuf};
-use std::time::{Duration, SystemTime, UNIX_EPOCH};
+use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};
 
 use anyhow::{Context, Result};
 
@@ -33,18 +33,20 @@ pub fn available_space(path: &Path) -> Result<u64> {
 /// waits, and a look that lands between the truncate and the write finds it
 /// empty. Taking the real disk's free space then let a waiting run go on,
 /// or a plan fit, at a random moment, so it reads again until the file
-/// holds a number.
+/// holds a number. The limit is time, not tries: on a loaded Linux CI
+/// runner a rewrite kept the file empty through a second's worth of tries.
+/// Only a file left empty or holding something else for half a minute is
+/// an error.
 fn free_file(file: &Path) -> Result<u64> {
-    let mut tries = 0;
+    let start = Instant::now();
     loop {
         if let Some(free) = fs::read_to_string(file)
             .ok()
             .and_then(|v| v.trim().parse().ok())
         {
             return Ok(free);
         }
-        tries += 1;
-        if tries == 1000 {
+        if start.elapsed() > Duration::from_secs(30) {
             anyhow::bail!("no free space in {}", file.display());
         }
         std::thread::sleep(Duration::from_millis(1));
@@ -810,4 +812,22 @@ mod tests {
         done.store(true, std::sync::atomic::Ordering::Relaxed);
         writer.join().unwrap();
     }
+
+    /// A rewrite that stalls between its truncate and its write for longer
+    /// than a second, as one did on a loaded CI runner, is waited out.
+    #[test]
+    fn a_rewrite_that_stalls_is_waited_out() {
+        let tmp = tempfile::tempdir().unwrap();
+        let file = tmp.path().join("free");
+        fs::write(&file, "").unwrap();
+        let writer = {
+            let file = file.clone();
+            std::thread::spawn(move || {
+                std::thread::sleep(Duration::from_secs(2));
+                fs::write(&file, "7").unwrap();
+            })
+        };
+        assert_eq!(free_file(&file).unwrap(), 7);
+        writer.join().unwrap();
+    }
 }
```

**File**: `crates/core/src/writers.rs` (modified, +8/-3)
```diff
@@ -700,6 +700,11 @@ mod tests {
         let seen = AtomicU64::new(u64::MAX);
         let ran = run(2, Unflushed::default(), Arc::default(), &|_| {}, |pool| {
             let mut file = pool.start(&item, &dest, &part, dir.path(), false, false, false)?;
+            // A send or `done` that fails says only that the writer let go
+            // of the file's channel; the chunks queued in it may still be
+            // dropping on the writer's thread. So the count is read once the
+            // writer is done with the file, whichever way the file ended.
+            let finished = std::mem::replace(&mut file.finished, mpsc::sync_channel(1).1);
             // A send after the writer failed returns its failure.
             let mut met = false;
             for _ in 0..3 {
@@ -708,10 +713,10 @@ mod tests {
                     break;
                 }
             }
-            match file.done() {
-                Ok(finished) => finished.wait(),
-                Err(_) => met = true,
+            if file.done().is_err() {
+                met = true;
             }
+            Finished(finished).wait();
             seen.store(pool.in_flight(), Ordering::Relaxed);
             Ok(met)
         });
```

---

### Incident Patch 2: `1b4e56e9` (2026-12-13)
**Commit Message**: fix(core): count blocks, file records and folders in the space plan (#610)

* fix(core): count blocks, file records and folders in the space plan

The plan rounded every file up to 4 KiB and stopped there. On APFS each
small file also takes about 400 bytes of metadata, and on ext4 every
folder takes a block of its own, so archives of many small files ran out
of space near the end of a run the check said would fit.

Files are now rounded up to the destination's allocation unit (statvfs
f_frsize, or the NTFS cluster size), never below 4 KiB, with 1 KiB more
per file and link for its record, and one unit for every folder the run
creates, the output folder included. The replay, the plan for selected
volumes, both streaming costs and the run's own room checks use the
same count.

On a 64 MB APFS image with free space set to exactly the plan, a ZIP of
5,000 one-byte files stopped after 4,490 of them and one of 3,000 such
files each in its own folder after 2,549; both now finish with every
file identical.

* fix(core): keep the allocation unit to what a small file takes

ZFS reports its record size as f_frsize, 128 KiB by default and often
1 MiB, and NFS its transfer size, so every small 

**File**: `crates/cli/tests/only.rs` (modified, +8/-1)
```diff
@@ -10,6 +10,7 @@ use std::path::{Path, PathBuf};
 use std::process::Output;
 
 use common::*;
+use hatchzip_core::engine::ENTRY_RECORD;
 use hatchzip_core::session::{self, State};
 use tempfile::TempDir;
 
@@ -183,7 +184,13 @@ fn the_space_plan_counts_only_the_selection() {
     let plan = session::plan(&job, &out, false, 0, true).unwrap();
     let tail = job.storage.original_len() - job.tail_start;
     let config = files["game/config/settings.ini"].len() as u64;
-    assert_eq!(plan.needed, config.next_multiple_of(4096) + tail);
+    // The file in whole blocks with its record, and a block each for the
+    // output folder, `game` and `game/config`.
+    let block = hatchzip_core::allocation_unit(&out);
+    assert_eq!(
+        plan.needed,
+        config.next_multiple_of(block) + ENTRY_RECORD + 3 * block + tail
+    );
     assert_eq!(job.item_count(), 1);
     assert_eq!(job.remaining_size(), config);
 }
```

**File**: `crates/core/src/engine.rs` (modified, +139/-36)
```diff
@@ -109,11 +109,52 @@ pub(crate) fn max_tail() -> u64 {
     test_knob("HATCHZIP_MAX_TAIL").map_or(1_000_000_000, u64::from)
 }
 
-fn on_disk(u: &Unit) -> u64 {
-    u.items.iter().fold(0u64, |sum, i| {
-        let size = i.size.checked_next_multiple_of(4096).unwrap_or(u64::MAX);
-        sum.saturating_add(size)
-    })
+/// What every file and link a run creates takes besides its data: its own
+/// record in the file system's metadata. On a 64 MB APFS disk image, 3,000
+/// files of one byte each took 418 bytes more than their 4 KiB blocks, and
+/// an NTFS file record is 1 KiB. Counting only the blocks, a ZIP of 5,000
+/// such files stopped after 4,490 on a disk with exactly the planned space.
+pub const ENTRY_RECORD: u64 = 1024;
+
+/// What a unit's files and links take on a disk that allocates `block`
+/// bytes at a time: each one's data rounded up to whole blocks, so a file of
+/// one byte takes a block and one of exactly two blocks takes two, plus its
+/// record. Folders are counted once for the whole run, by [`new_folders`].
+fn on_disk(u: &Unit, block: u64) -> u64 {
+    u.items
+        .iter()
+        .filter(|i| i.kind != Kind::Dir)
+        .fold(0u64, |sum, i| {
+            let size = i.size.checked_next_multiple_of(block).unwrap_or(u64::MAX);
+            sum.saturating_add(size).saturating_add(ENTRY_RECORD)
+        })
+}
+
+/// How many folders each of `units` is the first to need, taken in the
+/// order they are extracted: its own folder entries and every folder above
+/// its items. Each takes at least a block, which on ext4 is a whole block
+/// per folder and on APFS covers its records. A folder that is there
+/// already is counted too, which errs on the safe side.
+fn new_folders(units: &[Unit]) -> Vec<u64> {
+    let mut seen: HashSet<&Path> = HashSet::new();
+    units
+        .iter()
+        .map(|u| {
+            let mut n = 0;
+            for item in &u.items {
+                let own = (item.kind == Kind::Dir).then_some(item.path.as_path());
+                // Every folder in `seen` has its parents there too, so the
+                // walk up stops at the first one already counted.
+                for folder in own.into_iter().chain(item.path.ancestors().skip(1)) {
+                    if folder.as_os_str().is_empty() || !seen.insert(folder) {
+                        break;
+                    }
+                    n += 1;
+                }
+            }
+            n
+        })
+        .collect()
 }
 
 pub struct Job {
@@ -711,29 +752,36 @@ pub(crate) fn check_layout(units: &[Unit]) -> Result<CaseClashes> {
 /// offset first, in an archive that ends at `top` with a saved tail of `tail`
 /// bytes. `streamed` gives `(rise, net)` for a unit that frees its own bytes
 /// while it is extracted, from its index and span; every other unit holds
-/// all of its files until it commits.
+/// all of its files until it commits. Files are counted as the output's
+/// disk allocates them, in `block`s ([`on_disk`]), and every folder a unit
+/// is the first to need takes a block from the moment the unit starts.
 pub(crate) fn replay(
     units: &[Unit],
     top: u64,
     tail: u64,
     fresh: bool,
     reclaims: bool,
+    block: u64,
     streamed: impl Fn(usize, i128) -> Option<(i128, i128)>,
 ) -> (u64, i128) {
     let tail = tail as i128;
-    let mut extra: i128 = if fresh { tail } else { 0 };
+    let block_i = i128::from(block);
+    // A fresh run also creates the output folder.
+    let mut extra: i128 = if fresh { tail + block_i } else { 0 };
     let mut peak = extra;
+    let folders = new_folders(units);
     for (i, u) in units.iter().enumerate() {
         let end = if i == 0 { top } else { units[i - 1].start };
         // Freed once the unit commits: everything from its start up to
         // whatever came after it.
         let span = (end - u.start) as i128;
+        extra += i128::from(folders[i]) * block_i;
         if let Some((rise, net)) = streamed(i, span) {
             peak = peak.max(extra + rise);
             extra += net;
             continue;
         }
-        let on_disk = on_disk(u) as i128;
+        let on_disk = on_disk(u, block) as i128;
         peak = peak.max(extra + on_disk);
         extra += on_disk;
         if reclaims {
@@ -1799,15 +1847,25 @@ impl Job {
     /// much it consumes once finished. `fresh` means the tail hasn't been
     /// saved yet; `reclaims` that freed archive space lands on the output's
     /// disk.
-    pub fn space_needed(&self, fresh: bool, reclaims: bool) -> (u64, i128) {
+    /// `block` is the unit the output's disk allocates files in
+    /// ([`fsutil::allocation_unit`]).
+    pub fn space_needed(&self, fresh: bool, reclaims: bool, block: u64) -> (u64, i128) {
         let streamed = |i: usize, span: i128| match self.streams_solid(i, reclaims) {
-            Some(solid) => Some(self.solid_cost(i, solid.profile(), span, reclaims)),
+            Some(solid) => Some(self.solid_cost(i, sol
```

**File**: `crates/core/src/fsutil.rs` (modified, +32/-0)
```diff
@@ -63,6 +63,23 @@ pub fn total_space(path: &Path) -> u64 {
     fs4::total_space(existing_ancestor(path)).unwrap_or(0)
 }
 
+/// The unit the disk holding `path` allocates files in, which the space
+/// plan rounds every file up to. See [`plausible_unit`] for the range kept.
+pub fn allocation_unit(path: &Path) -> u64 {
+    plausible_unit(platform::allocation_unit(&existing_ancestor(path)).ok())
+}
+
+/// What the space plan takes for an allocation unit the system reported.
+/// Never below 4 KiB, what the plan assumed before it asked: a smaller unit
+/// is rare, and a file system that can't say, or says zero, is better
+/// counted too high than too low. Never above 1 MiB: exFAT's 128 KiB
+/// clusters on drives from 32 GB up are real, but a larger figure is more
+/// likely a transfer or record size than what a small file takes, and
+/// would plan every small file at that size and refuse runs that fit.
+fn plausible_unit(reported: Option<u64>) -> u64 {
+    reported.map_or(4096, |unit| unit.clamp(4096, 1 << 20))
+}
+
 pub fn same_filesystem(a: &Path, b: &Path) -> bool {
     platform::same_filesystem(&existing_ancestor(a), &existing_ancestor(b))
 }
@@ -431,6 +448,21 @@ pub fn from_filetime(ticks: u64) -> Option<SystemTime> {
 
 #[cfg(test)]
 mod tests {
+    #[test]
+    fn allocation_units_are_kept_between_4_kib_and_1_mib() {
+        use super::plausible_unit;
+        assert_eq!(plausible_unit(None), 4096);
+        assert_eq!(plausible_unit(Some(0)), 4096);
+        assert_eq!(plausible_unit(Some(512)), 4096);
+        assert_eq!(plausible_unit(Some(4096)), 4096);
+        // exFAT's default cluster on large drives.
+        assert_eq!(plausible_unit(Some(128 << 10)), 128 << 10);
+        assert_eq!(plausible_unit(Some(1 << 20)), 1 << 20);
+        // A record or transfer size, such as 16 MiB from a ZFS dataset.
+        assert_eq!(plausible_unit(Some(16 << 20)), 1 << 20);
+        assert_eq!(plausible_unit(Some(u64::MAX)), 1 << 20);
+    }
+
     use super::*;
 
     #[test]
```

**File**: `crates/core/src/lib.rs` (modified, +3/-0)
```diff
@@ -36,6 +36,9 @@ pub mod support;
 pub mod writers;
 
 pub use engine::human;
+/// The unit the disk holding a path allocates files in, which the space
+/// plan rounds every file up to.
+pub use fsutil::allocation_unit;
 /// A path as people should read it: without the `\\?\` prefix Windows paths
 /// carry inside the engine.
 pub use platform::shown_path;
```

**File**: `crates/core/src/listing.rs` (modified, +125/-15)
```diff
@@ -164,10 +164,19 @@ impl Listing {
     /// while it streams needs its data offsets, which a listing doesn't
     /// have. So `peak` is never below what `hatchzip check` asks for the
     /// same archive, and can be above it for one large stored or deflated
-    /// entry on a filesystem that punches holes.
-    pub fn space_needed(&self, reclaims: bool) -> (u64, i128) {
+    /// entry on a filesystem that punches holes. `block` is the unit the
+    /// output's disk allocates files in ([`fsutil::allocation_unit`]).
+    pub fn space_needed(&self, reclaims: bool, block: u64) -> (u64, i128) {
         let tail = self.len - self.tail_start;
-        engine::replay(&self.units, self.len, tail, true, reclaims, |_, _| None)
+        engine::replay(
+            &self.units,
+            self.len,
+            tail,
+            true,
+            reclaims,
+            block,
+            |_, _| None,
+        )
     }
 
     /// The space plan for extracting into `out` an archive that sits, or
@@ -185,8 +194,9 @@ impl Listing {
         self.check_destination(&out)?;
         let reclaims = fsutil::same_filesystem(archive_dir, &out);
         let free = fsutil::available_space(&out)?;
-        let (normal_needs, normal_end) = self.space_needed(false);
-        let (in_place_needs, in_place_end) = self.space_needed(reclaims);
+        let block = fsutil::allocation_unit(&out);
+        let (normal_needs, normal_end) = self.space_needed(false, block);
+        let (in_place_needs, in_place_end) = self.space_needed(reclaims, block);
         // The saved index is deleted at the end, when the archive is kept too.
         let tail = (self.len - self.tail_start) as i128;
         let normal_end = normal_end - if reclaims { tail } else { 0 };
@@ -307,6 +317,7 @@ pub fn check_names<'a>(names: impl IntoIterator<Item = &'a str>) -> Result<()> {
 #[cfg(test)]
 mod tests {
     use super::*;
+    use crate::engine::ENTRY_RECORD;
     use std::path::PathBuf;
 
     fn file(name: &str, size: u64) -> Entry {
@@ -483,7 +494,12 @@ mod tests {
     fn hard_links_count_at_their_targets_size() {
         let link = entry("link", EntryKind::HardLink("./data.bin".into()));
         let listing = zip_like(vec![link, file("data.bin", 10_240)]).unwrap();
-        assert_eq!(listing.space_needed(false).0, 50 + 2 * 12_288);
+        // The index, the output folder, and two files of 12 KiB each with
+        // their records.
+        assert_eq!(
+            listing.space_needed(false, 4096).0,
+            50 + 4096 + 2 * (12_288 + ENTRY_RECORD)
+        );
         let total: u64 = listing
             .units()
             .iter()
@@ -588,20 +604,114 @@ mod tests {
         assert!(err.to_string().contains("not a folder"), "{err}");
     }
 
-    /// Three 10 KiB files, each rounded up to 12 KiB of 4 KiB blocks, in
-    /// units of 150, 100 and 100 bytes with a 50 byte index: kept, every
-    /// file and the saved index; in place, the last unit done peaks with
-    /// every file out and only its own 100 bytes of archive left.
+    /// Three 10 KiB files, each rounded up to 12 KiB of 4 KiB blocks plus
+    /// its record, in units of 150, 100 and 100 bytes with a 50 byte index,
+    /// and a block for the output folder: kept, every file and the saved
+    /// index; in place, the last unit done peaks with every file out and
+    /// only its own 100 bytes of archive left.
     #[test]
     fn the_replay_counts_files_and_frees_units() {
         let listing = zip_like((0..3).map(|i| file(&format!("f{i}"), 10_240)).collect()).unwrap();
+        let files = 4096 + 3 * (12_288 + ENTRY_RECORD);
         assert_eq!(
-            listing.space_needed(false),
-            (50 + 3 * 12_288, 50 + 3 * 12_288)
+            listing.space_needed(false, 4096),
+            (50 + files, 50 + files as i128)
+        );
+        let (peak, end) = listing.space_needed(true, 4096);
+        assert_eq!(peak, 50 + files - 250);
+        assert_eq!(end, files as i128 - 350);
+    }
+
+    /// Issue 603: a file of one byte takes a whole block of the output's
+    /// disk, whatever the block, and one of exactly two blocks takes two.
+    #[test]
+    fn every_file_takes_whole_blocks_of_the_disk() {
+        let tiny = zip_like((0..2_000).map(|i| file(&format!("f{i}"), 1)).collect()).unwrap();
+        for block in [4096, 65_536] {
+            let (peak, _) = tiny.space_needed(false, block);
+            assert!(peak >= 2_000 * block, "{block}: {peak}");
+            let exact = zip_like(vec![file("f", 2 * block)]).unwrap();
+            // The index, the output folder, and the file with its record.
+            assert_eq!(
+                exact.space_needed(false, block).0,
+                50 + block + 2 * block + ENTRY_RECORD
+            );
+        }
+    }
+
+    /// Issue 603: each folder the run creates takes a block of its own, as
+    /// a folder does on ext4, once however many files are in it.
+    #[test]
+    fn every_folder_takes_a_bl
```

**File**: `crates/core/src/platform/linux.rs` (modified, +15/-0)
```diff
@@ -491,6 +491,21 @@ pub fn punch_hole(file: &File, offset: u64, len: u64) -> io::Result<bool> {
 
 const BTRFS_MAGIC: i64 = 0x9123_683E;
 const ZFS_MAGIC: i64 = 0x2FC1_2FC1;
+const NFS_MAGIC: i64 = 0x6969;
+
+/// The unit files take space in where `dir` lives, from `statvfs`, except
+/// where that figure is not one. ZFS reports its record size, 128 KiB by
+/// default and often 1 MiB, which is only the largest block a file gets: a
+/// small file takes one block of its own size, rounded to the pool's
+/// sector, 4 KiB at most in practice. NFS reports the size it transfers in,
+/// and the server's own file system decides what a file takes. Both are
+/// counted in 4 KiB, what the plan assumed before it asked.
+pub fn allocation_unit(dir: &Path) -> io::Result<u64> {
+    match filesystem(dir) {
+        Some((ZFS_MAGIC | NFS_MAGIC, _)) => Ok(4096),
+        _ => super::unix::allocation_unit(dir),
+    }
+}
 
 /// The most of a punched range the filesystem may keep allocated at each end.
 /// btrfs only frees an extent once nothing references any of it, and its
```

**File**: `crates/core/src/platform/macos.rs` (modified, +2/-2)
```diff
@@ -9,8 +9,8 @@ pub(crate) use super::unix::file_id;
 pub(crate) use super::unix::file_link_count;
 
 pub use super::unix::{
-    LINKS_COME_BACK, SYMLINKS, Uncached, allocated_bytes, apply_mode, create_new_no_follow,
-    create_symlink, create_symlink_new, device, download_mark, file_identity,
+    LINKS_COME_BACK, SYMLINKS, Uncached, allocated_bytes, allocation_unit, apply_mode,
+    create_new_no_follow, create_symlink, create_symlink_new, device, download_mark, file_identity,
     file_on_filesystem_of, flush_open, flush_renamed, foreign_owner, hard_link_beneath,
     hold_exclusive, is_locked, journal_save_orders_renames, link_count, local_parts, local_time,
     mark_download, meta_identity, mode_hides, name_len, name_problem, names, no_hard_links,
```

**File**: `crates/core/src/platform/unix.rs` (modified, +17/-0)
```diff
@@ -387,6 +387,23 @@ pub fn allocated_bytes(path: &Path) -> io::Result<u64> {
     Ok(fs::metadata(path)?.blocks() * 512)
 }
 
+/// The unit the file system holding `dir` allocates file data in: a file of
+/// one byte takes this much. `statvfs` reports it as `f_frsize`; some file
+/// systems leave that zero and give `f_bsize` alone.
+pub fn allocation_unit(dir: &Path) -> io::Result<u64> {
+    let path = c_path(dir)?;
+    // SAFETY: all zeros is a valid `statvfs`, which the call fills, and the
+    // path outlives the call.
+    let mut st: libc::statvfs = unsafe { std::mem::zeroed() };
+    if unsafe { libc::statvfs(path.as_ptr(), &mut st) } != 0 {
+        return Err(io::Error::last_os_error());
+    }
+    // Both are `c_ulong`, which is 32 bits on 32-bit Android.
+    #[allow(clippy::unnecessary_cast)]
+    let (frsize, bsize) = (st.f_frsize as u64, st.f_bsize as u64);
+    Ok(if frsize == 0 { bsize } else { frsize })
+}
+
 /// `ftruncate` gives the space back before it returns on the filesystems
 /// HatchZip runs on.
 pub fn set_len_now(file: &File, len: u64) -> io::Result<()> {
```

---

### Incident Patch 3: `49ee070f` (2026-12-14)
**Commit Message**: fix(core): decode a 7z LZMA2 block on one thread when it would not fit in memory (#653)

* fix(core): decode a 7z LZMA2 block on one thread when it would not fit in memory

lzma-rust2's multithreaded LZMA2 decoder reads on and decodes ahead of
what it hands out, keeping every decoded piece until it is handed out,
and decodes a run between two dictionary resets whole into one buffer.
Extracting a 256 MiB block of zeros took 336 MB (written on one thread)
and 420 MB (a reset every 4 MiB); memory grows with the block's output.

A block now gets several threads only when its packed and decoded bytes,
times the blocks decoded at once, fit in platform::DECODE_AHEAD_BYTES;
otherwise it is decoded on one thread, which holds its dictionary.

* fix(core): charge a 7z block once when the only other unit holds no data

A 7z with a folder or empty file has a unit of its own for them, which
the engine counts when sharing out cores. A one-block archive then got
half the cores, and the block was charged as if two blocks decoded at
once, so a block that fits lost its threads. The blocks decoded at once
are now also capped by the blocks that hold data.

**File**: `crates/core/src/archive/fixtures/7z/README.md` (modified, +12/-0)
```diff
@@ -37,6 +37,18 @@ the bytes from that point on, and compare. If a fixture is regenerated with
 another 7-Zip version, the offsets the tests assert may move; the table is
 what 26.05 wrote.
 
+## Blocks too large to decode ahead
+
+`crates/core/tests/sevenz_memory.rs` decodes these two with a worker given
+four threads and counts the memory taken. Each holds `game/zeros.bin`,
+268,435,456 zero bytes, in one LZMA2 block with a 1 MiB dictionary. They
+were made with `7zz` 26.06 (arm64).
+
+| File | 7-Zip switches | Size | Restart points |
+|---|---|---|---|
+| `zeros-one-piece.7z` | `-m0=lzma2:d=1m -mmt=1` | 39,329 B | None |
+| `zeros-blocks.7z` | `-m0=lzma2:d=1m:c=4m -mmt=4` | 44,143 B | One every 4 MiB of output |
+
 ## Blocks to damage
 
 `solid-lzma2.7z`, `solid-copy.7z` and `solid-deflate.7z` hold the same six
```

**File**: `crates/core/src/archive/fixtures/7z/generate.py` (modified, +5/-0)
```diff
@@ -121,3 +121,8 @@ def make(name, files, *switches):
 make("solid-copy.7z", SOLID, "-m0=copy", "-ms=100f1g")
 make("solid-deflate.7z", SOLID, "-m0=deflate", "-ms=on")
 make("one-file.7z", ALONE, "-m0=lzma2:d=64k", "-mmt=1")
+# 256 MiB of zeros, more than a block may hold in memory while it is decoded
+# on several threads (crates/core/tests/sevenz_memory.rs).
+ZEROS = {"game/zeros.bin": bytes(256 << 20)}
+make("zeros-one-piece.7z", ZEROS, "-m0=lzma2:d=1m", "-mmt=1")
+make("zeros-blocks.7z", ZEROS, "-m0=lzma2:d=1m:c=4m", "-mmt=4")
```

**File**: `crates/core/src/archive/sevenz.rs` (modified, +80/-14)
```diff
@@ -961,18 +961,7 @@ impl Format for SevenZ {
 
     fn restarts(&self, unit: &Unit, budget: &mut lzma2::Budget) -> Option<BlockRestarts> {
         let block = self.archive.blocks.get(unit.key)?;
-        let index = *self
-            .archive
-            .stream_map
-            .block_first_pack_stream_index()
-            .get(unit.key)?;
-        let packed = self
-            .archive
-            .pack_sizes()
-            .iter()
-            .skip(index)
-            .take(packed_streams(block))
-            .fold(0u64, |sum, &size| sum.saturating_add(size));
+        let packed = self.packed_len(unit.key)?;
         // A block a run is half way through may have lost its start, so it
         // is followed from where the run stopped, and that point counts as
         // one of its restart points.
@@ -1019,6 +1008,24 @@ impl Format for SevenZ {
 }
 
 impl SevenZ {
+    /// The packed bytes of block `key`, all its packed streams together.
+    fn packed_len(&self, key: usize) -> Option<u64> {
+        let block = self.archive.blocks.get(key)?;
+        let index = *self
+            .archive
+            .stream_map
+            .block_first_pack_stream_index()
+            .get(key)?;
+        Some(
+            self.archive
+                .pack_sizes()
+                .iter()
+                .skip(index)
+                .take(packed_streams(block))
+                .fold(0u64, |sum, &size| sum.saturating_add(size)),
+        )
+    }
+
     /// Where in `s`, the LZMA2 data of `unit`'s block, a resumed run stopped
     /// (`Some(None)` if it did not stop in this block), or `None` if the
     /// journal's point does not lie in it.
@@ -1122,12 +1129,55 @@ struct SevenZWorker<'a> {
     threads: u32,
 }
 
+impl SevenZWorker<'_> {
+    /// The threads `unit`'s block is decoded on: see [`decode_threads`].
+    fn threads_for(&self, unit: &Unit) -> u32 {
+        let held = unit
+            .size()
+            .saturating_add(self.fmt.packed_len(unit.key).unwrap_or(u64::MAX));
+        decode_threads(
+            self.threads,
+            crate::engine::cores(),
+            self.fmt.archive.blocks.len(),
+            held,
+            crate::platform::DECODE_AHEAD_BYTES,
+        )
+    }
+}
+
+/// How many of `threads` a block whose packed and decoded bytes add up to
+/// `held` is decoded on. lzma-rust2's LZMA2 decoder on several threads reads
+/// on and decodes ahead of what it hands out for as long as its threads keep
+/// up, and holds all of it: a block of 256 MiB of zeros, written by 7-Zip on
+/// 4 threads with a dictionary reset every 4 MiB, took 420 MB, and a run of
+/// output between two resets, all of a block written on one thread, is
+/// decoded whole into memory before any of it is handed out. So only a block
+/// that fits in `budget` together with the others decoded at the same time
+/// gets several; a larger one is decoded on one thread, which holds its
+/// dictionary and a buffer.
+///
+/// A run that gives each unit `threads` of `cores` decodes at most
+/// `cores / threads` units at once, and at most `blocks` of them hold data:
+/// the unit of folders and empty files the engine also counts decodes
+/// nothing.
+fn decode_threads(threads: u32, cores: usize, blocks: usize, held: u64, budget: u64) -> u32 {
+    if threads < 2 {
+        return threads;
+    }
+    let at_once = (cores / threads as usize).clamp(1, blocks.max(1)) as u64;
+    if held.saturating_mul(at_once) <= budget {
+        threads
+    } else {
+        1
+    }
+}
+
 impl Worker for SevenZWorker<'_> {
     /// sevenz-rust2 decodes LZMA2 on several threads when it is given more
     /// than one, and lzma-rust2 then reads the chunk headers ahead of the
     /// output, failing as soon as it meets one that is not valid.
     fn decodes_ahead(&self, unit: &Unit) -> bool {
-        self.threads >= 2
+        self.threads_for(unit) >= 2
             && self.fmt.archive.blocks.get(unit.key).is_some_and(|b| {
                 b.coders
                     .iter()
@@ -1146,7 +1196,7 @@ impl Worker for SevenZWorker<'_> {
             return Err(PasswordNeeded.into());
         }
         let decoder = BlockDecoder::new(
-            self.threads,
+            self.threads_for(unit),
             unit.key,
             &self.fmt.archive,
             &self.fmt.password,
@@ -1348,6 +1398,22 @@ mod tests {
     use super::super::sevenz_walk;
     use super::*;
 
+    /// A one-block archive with a folder entry is two units to the engine,
+    /// so its block gets half the cores; it is still the only block decoded
+    /// at a time and is charged once, as it is without the folder entry.
+    #[test]
+    fn the_unit_without_data_does_not_count_against_the_budget() {
+        const MIB: u64 = 1 << 20;
+        let held = 132 * MIB + 40 * MIB;
+        assert_eq!(decode_threads(12, 12, 1, held, 192 * MIB), 12);
+        assert_eq!(decode_threads(6, 12, 1, held, 192 * MIB), 6);
+        // Two blocks with dat
```

**File**: `crates/core/src/engine.rs` (modified, +8/-3)
```diff
@@ -2361,13 +2361,18 @@ impl Job {
 }
 
 fn threads_per_unit(units: usize) -> u32 {
+    (cores() / units.max(1)).max(1) as u32
+}
+
+/// The cores units are shared out over: a run given `threads` per unit
+/// decodes at most `cores() / threads` units at once.
+pub(crate) fn cores() -> usize {
     // The test suite sets the core count of the machines CI runs on, where
     // a block's decoder threads report a failure differently.
-    let cores = test_knob("HATCHZIP_CORES").map_or_else(
+    test_knob("HATCHZIP_CORES").map_or_else(
         || std::thread::available_parallelism().map_or(1, |n| n.get()),
         |n| n as usize,
-    );
-    (cores / units.max(1)).max(1) as u32
+    )
 }
 
 /// Added to a file's name while it is written.
```

**File**: `crates/core/tests/sevenz_memory.rs` (added, +86/-0)
```diff
@@ -0,0 +1,86 @@
+//! How much memory decoding a large LZMA2 7z block takes. Its own test
+//! binary, since it counts every allocation the process makes.
+
+use std::alloc::{GlobalAlloc, Layout, System};
+use std::fs;
+use std::io::Read;
+use std::sync::Arc;
+use std::sync::atomic::{AtomicUsize, Ordering};
+
+use hatchzip_core::archive::storage::Storage;
+use hatchzip_core::archive::{self, Item, Sink};
+
+struct Counting;
+
+static NOW: AtomicUsize = AtomicUsize::new(0);
+static PEAK: AtomicUsize = AtomicUsize::new(0);
+
+unsafe impl GlobalAlloc for Counting {
+    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
+        let p = unsafe { System.alloc(layout) };
+        if !p.is_null() {
+            let now = NOW.fetch_add(layout.size(), Ordering::Relaxed) + layout.size();
+            PEAK.fetch_max(now, Ordering::Relaxed);
+        }
+        p
+    }
+
+    unsafe fn dealloc(&self, p: *mut u8, layout: Layout) {
+        unsafe { System.dealloc(p, layout) };
+        NOW.fetch_sub(layout.size(), Ordering::Relaxed);
+    }
+}
+
+#[global_allocator]
+static ALLOC: Counting = Counting;
+
+/// Reads every file to its end, a megabyte at a time, and keeps nothing.
+struct Discard(u64);
+
+impl Sink for Discard {
+    fn item(&mut self, _item: &Item, data: &mut dyn Read) -> anyhow::Result<()> {
+        let mut buf = vec![0; 1 << 20];
+        loop {
+            match data.read(&mut buf)? {
+                0 => return Ok(()),
+                n => self.0 += n as u64,
+            }
+        }
+    }
+}
+
+/// 256 MiB of zeros in one LZMA2 block, written by 7-Zip on one thread (no
+/// restart point) and on four (a dictionary reset every 4 MiB), each
+/// decoded by a worker given four threads: more memory than
+/// `platform::DECODE_AHEAD_BYTES` allows, so the block is decoded on one
+/// thread and takes little more than its 1 MiB dictionary. Decoded on
+/// four, lzma-rust2 held most of the block's output at once.
+#[test]
+fn a_large_lzma2_block_is_decoded_in_bounded_memory() {
+    for (name, bytes) in [
+        (
+            "zeros-one-piece",
+            &include_bytes!("../src/archive/fixtures/7z/zeros-one-piece.7z")[..],
+        ),
+        (
+            "zeros-blocks",
+            &include_bytes!("../src/archive/fixtures/7z/zeros-blocks.7z")[..],
+        ),
+    ] {
+        let dir = tempfile::TempDir::new().unwrap();
+        let path = dir.path().join("a.7z");
+        fs::write(&path, bytes).unwrap();
+        let storage = Arc::new(Storage::open(&path, false).unwrap());
+        let opened = archive::open(&storage, None, None, None).unwrap();
+        let mut worker = opened.format.worker(4).unwrap();
+        let mut sink = Discard(0);
+        let before = NOW.load(Ordering::Relaxed);
+        PEAK.store(before, Ordering::Relaxed);
+        for unit in opened.units.iter().rev() {
+            worker.extract(unit, &mut sink).unwrap();
+        }
+        let peak = PEAK.load(Ordering::Relaxed) - before;
+        assert_eq!(sink.0, 256 << 20, "{name}");
+        assert!(peak < 32 << 20, "{name}: {peak} bytes at once");
+    }
+}
```

**File**: `docs/how-it-works.md` (modified, +1/-1)
```diff
@@ -181,7 +181,7 @@ The rule: **the archive is never punched past the last durable resume point**, a
 
 ### 7z solid blocks
 
-A 7z block that is LZMA2 and nothing else can restart at every chunk that resets the dictionary, with nothing saved ([format notes](formats.md#7z-solid-blocks)). 7-Zip writes one every 4 x dictionary of output (128 MiB at its default level) when it compresses on 4 or more threads, and none with fewer. A block of 512 MiB of output or more that has such chunks is streamed, alone, when its output does not fit whole in the space free at that moment, the run frees space on the output's disk, extracts every entry and the filesystem can punch. Blocks are still taken from the last to the first, and every other block, a smaller one or one that fits, is decoded whole by sevenz-rust2 on several threads as before.
+A 7z block that is LZMA2 and nothing else can restart at every chunk that resets the dictionary, with nothing saved ([format notes](formats.md#7z-solid-blocks)). 7-Zip writes one every 4 x dictionary of output (128 MiB at its default level) when it compresses on 4 or more threads, and none with fewer. A block of 512 MiB of output or more that has such chunks is streamed, alone, when its output does not fit whole in the space free at that moment, the run frees space on the output's disk, extracts every entry and the filesystem can punch. Blocks are still taken from the last to the first, and every other block, a smaller one or one that fits, is decoded whole by sevenz-rust2. lzma-rust2's LZMA2 decoder on several threads reads on and decodes ahead of what it hands out, keeps everything it has decoded until it is handed out, and decodes a run of output between two dictionary resets whole into memory, so a block gets several threads only when its packed and decoded bytes, times the blocks with data decoded at once, fit in about the same 192 MiB (96 MiB on Android and in 32-bit builds) that a compressed tar's blocks decoded ahead get ([Compressed tar](#compressed-tar)); a larger block is decoded on one thread, which holds its dictionary and a buffer. The limit counts those bytes and not the decoder's own buffers, so the process can peak above it: a block of 120 MiB of output and 63 MiB packed, 183 MiB counted, peaked at 194 to 199 MB. A 256 MiB block of zeros written by 7-Zip on one thread took 336 MB of memory to extract with a release build on 12 cores before this limit and 12 MB after it, and one written on 4 threads with a reset every 4 MiB 420 MB and 13 MB.
 
 - **The profile comes from the header.** The block's output is fixed by its files' sizes, and its chunk headers give where each restart point lies in the packed data and in the output, so the space check's figures for the block (`lead`, `gap`) are worked out without decoding. Finding the chunk headers reads the block's packed data once. A unit test checks the figures against what a walk of the block measures, from the start and from every restart point, on real 7-Zip archives.
 - **Verify, then free.** LZMA2 has no checksum; a 7z block's only check is each file's CRC-32 at its end (for a block of one file, the block's own CRC-32). A block is streamed only when every file with data in it has one; any other block is decoded whole, as before. Before the first byte of a streamed block is freed, the block is decoded once to its end, writing nothing, with every CRC-32 checked and every link target checked as the extraction would. A damaged block stops the run there, with nothing of it freed (the blocks after it in the archive are already extracted and cut, as in any 7z run). A resumed run does the same from its point before it continues. Going past damage with `--skip-damaged` does not cover a streamed block: damage there stops the run, and the error says so.
```

#### Recent Merged Pull Requests:
- **PR #666** (2026-12-14): fix(pack): show paths in pack --remove-sources messages as other messages do (@xevrion)
- **PR #665** (2026-12-14): fix(core): keep all case variants per folded path in stream Seen (@samyyy2311)
- **PR #664** (2026-12-14): fix(core): point to restore when an interrupted restore removed the output folder (@xevrion)
- **PR #663** (2026-12-14): fix(core): flush new Windows text links before naming them (@garvrao80)
- **PR #661** (2026-12-14): docs(play): privacy policy page, store graphics and Yash's steps for Google Play (@xevrion)
- **PR #660** (2026-12-14): fix(gui,cli): say why one file split across parts needs room for all of it (@xevrion)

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

## X. core): wait out a stalled free-space rewrite, and read in-flight bytes once the 

**RULE**:
When implementing operations in `crates/core/src/fsutil.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `785f83ef`: core): wait out a stalled free-space rewrite, and read in-flight bytes once the writer is done. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/fsutil.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};
/// holds a number. The limit is time, not tries: on a loaded Linux CI
/// runner a rewrite kept the file empty through a second's worth of tries.
/// Only a file left empty or holding something else for half a minute is
/// an error.
    let start = Instant::now();
        if start.elapsed() > Duration::from_secs(30) {

    /// A rewrite that stalls between its truncate and its write for longer
    /// than a second, as one did on a loaded CI runner, is waited out.
    #[test]
    fn a_rewrite_that_stalls_is_waited_out() {
        let tmp = tempfile::tempdir().unwrap();
        let file = tmp.path().join("free");
        fs::write(&file, "").unwrap();
        let writer = {
            let file = file.clone();
            std::thread::spawn(move || {
                std::thread::sleep(Duration::from_secs(2));
                fs::write(&file, "7").unwrap();
            })
        };
        assert_eq!(free_file(&file).unwrap(), 7);
        writer.join().unwrap();
    }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::time::{Duration, SystemTime, UNIX_EPOCH};
/// holds a number.
    let mut tries = 0;
        tries += 1;
        if tries == 1000 {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `785f83ef` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
