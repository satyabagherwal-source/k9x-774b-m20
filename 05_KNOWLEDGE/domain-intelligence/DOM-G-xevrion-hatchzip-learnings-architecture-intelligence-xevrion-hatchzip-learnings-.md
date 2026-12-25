# Domain G — Architecture Intelligence: Architecture Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T08:00:02.825Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T08:00:02.825Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `bb2c0574`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T07:59:48.478Z  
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
> **Harvest Timestamp**: 2026-12-25T07:59:48.358Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 4066 stars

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
            .map { UnfinishedRun(it.id, it.name, it.uri, it.outputDir, doneOf(it), it.total, outputTreeUri = it.outputTreeUri, bytesFreed = doneOf(it)) }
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
  
```

### Core Architecture Module: `android/app/src/main/java/dev/hatchzip/app/Queue.kt`
```
package dev.hatchzip.app

import dev.hatchzip.app.engine.EngineError
import dev.hatchzip.app.engine.ErrorDetail
import dev.hatchzip.app.engine.ErrorKind
import org.json.JSONArray
import org.json.JSONObject
import java.io.File
import java.nio.channels.FileChannel
import java.nio.file.StandardOpenOption

/** Where an archive in a queue stands. */
enum class ItemState { Waiting, Going, Extracted, Skipped }

/** Why an archive in a queue was skipped. The queue goes on to the next one. */
enum class SkipReason {
    /** Not a zip, 7z, RAR or tar archive by its name. */
    NotArchive,

    /** One volume of a split set, which is extracted through its folder, picked on its own. */
    SplitPart,

    /** The document could not be opened (moved, deleted, its grant gone). */
    Unreadable,

    /** Encrypted: a queue asks for no passwords, so it is extracted on its own. */
    PasswordNeeded,

    /** Not enough free space for it when its turn came. */
    NoSpace,

    /** Names Android can't keep, as the Check screen lists them. */
    RefusedNames,

    /** The engine refused it before touching it: [Skip.error] says why. */
    Refused,

    /** Its run stopped with an error; it is listed on the Start screen to continue or restore. */
    Stopped,

    /** Its run was continued, restored or dropped from the Start screen while the queue was paused. */
    EndedElsewhere,
}

/** Why an item was skipped, with what the person needs to see. */
data class Skip(
    val why: SkipReason,
    val error: EngineError? = null,
    /** For [SkipReason.NoSpace], the bytes missing. */
    val bytes: Long = 0,
    /** English from the system, or the names refused, shown under the reason. */
    val detail: String? = null,
)

/** One archive in a queue. */
data class QueueItem(
    val uri: String,
    val displayName: String,
    /**
     * The app holds a persisted grant on [uri], so the item can be opened
     * again after the process dies. A document another app shared without
     * one is opened read only and its archive kept.
     */
    val persisted: Boolean,
    val state: ItemState = ItemState.Waiting,
    /** The run this item started, once it did, so a paused queue continues that run. */
    val run: String? = null,
    /** Why it was skipped; for an extracted item, the error recording its end, if any. */
    val skip: Skip? = null,
) {
    val ended: Boolean get() = state == ItemState.Extracted || state == ItemState.Skipped
}

/**
 * Archives extracted one after another, each as its own run: one at a time,
 * in the order picked, skipping one that can't be extracted. Kept in a file
 * so a queue outlives the process; after a kill it comes back paused.
 */
data class Queue(
    val items: List<QueueItem>,
    /** The person pressed Extract; before that the queue only lists what was picked. */
    val started: Boolean = false,
    val paused: Boolean = false,
    /** Archives picked but left out, to stay under Android's 512 persisted grants. */
    val leftOut: Int = 0,
) {
    val total: Int get() = items.size
    val finished: Boolean get() = items.all { it.ended }

    /** The item going, or the next to go; null once every item ended. */
    val current: QueueItem? get() = items.firstOrNull { !it.ended }

    /** Which archive is going, counted from 1, as "3 of 12" says it. */
    val position: Int get() = items.indexOfFirst { !it.ended }.let { if (it < 0) total else it + 1 }

    val extracted: Int get() = items.count { it.state == ItemState.Extracted }
    val skipped: Int get() = items.count { it.state == ItemState.Skipped }

    /** Archives are being extracted: the service stays and the next one starts when one ends. */
    val going: Boolean get() = started && !paused && !finished

    /** Started, not finished and not going: Continue goes on. */
    val waitingToContinue: Boolean get() = started && paused && !finished

    /** The persisted grants items that have not ended still need. */
    val grantUris: List<String> get() = items.filter { it.persisted && !it.ended }.map { it.uri }

    fun update(uri: String, change: (QueueItem) -> QueueItem): Queue =
        copy(items = items.map { if (it.uri == uri) change(it) else it })

    companion object {
        /**
         * Android keeps at most 512 persisted grants per app and drops the
         * oldest silently. A queue takes at most this many in all, counting
         * the ones the app holds already, which leaves room for an output
         * folder and a split set's folder.
         */
        const val MAX_GRANTS = 500
    }
}

/** The queue's file, written whole to a temporary file and renamed over it. Open for tests. */
open class QueueStore(private val file: File) {
    open fun load(): Queue? = try {
        if (file.isFile) decode(JSONObject(file.readText())) else null
    } catch (e: Exception) {
        // A file this build can't read: a queue can be picked again, and
        // the runs it started are on the Start screen.
        null
    }

    open fun save(queue: Queue?) {
        if (queue == null) {
            file.delete()
            return
        }
        file.parentFile?.mkdirs()
        val tmp = File(file.path + ".tmp")
        tmp.outputStream().use { out ->
            out.write(encode(queue).toString().toByteArray())
            out.fd.sync()
        }
        if (!tmp.renameTo(file)) error("could not write $file")
        // The rename is only durable once the folder is: without this a
        // power cut can bring back the queue as it was before.
        try {
            FileChannel.open(file.parentFile!!.toPath(), StandardOpenOption.READ).use { it.force(true) }
        } catch (_: Exception) {
            // Not every filesystem lets a folder be opened for this.
        }
    }

    companion object {
        /** Whether [file] holds a queue that started and has archives left, read without the engine (BootReceiver). */
        fun unfinishedIn(file: File): Boolean = QueueStore(file).load()?.let { it.started && !it.finished } == true

        internal fun encode(q: Queue): JSONObject = JSONObject()
            .put("version", 1)
            .put("started", q.started)
            .put("paused", q.paused)
            .put("leftOut", q.leftOut)
            .put("items", JSONArray(q.items.map(::encodeItem)))

        internal fun decode(o: JSONObject): Queue {
            val items = o.getJSONArray("items")
            return Queue(
                items = (0 until items.length()).map { decodeItem(items.getJSONObject(it)) },
                started = o.optBoolean("started"),
                paused = o.optBoolean("paused"),
                leftOut = o.optInt("leftOut"),
            )
        }

        private fun encodeItem(i: QueueItem): JSONObject = JSONObject()
            .put("uri", i.uri)
            .put("name", i.displayName)
            .put("persisted", i.persisted)
            .put("state", i.state.name)
            .putOpt("run", i.run)
            .putOpt("skip", i.skip?.let(::encodeSkip))

        private fun decodeItem(o: JSONObject) = QueueItem(
            uri = o.getString("uri"),
            displayName = o.getString("name"),
            persisted = o.optBoolean("persisted"),
            state = ItemState.valueOf(o.getString("state")),
            run = o.optString("run").ifEmpty { null },
            skip = o.optJSONObject("skip")?.let(::decodeSkip),
        )

        private fun encodeSkip(s: Skip): JSONObject = JSONObject()
            .put("why", s.why.name)
            .put("bytes", s.bytes)
            .putOpt("detail", s.detail)
            .putOpt("error", s.error?.let(::encodeError))

        private fun decodeSkip(o: JSONObject) = Skip(
            // A reason a later build added reads as a refusal, which shows the error's English.
            why = runCatching { SkipReason.valueOf(o.getString("why")) }.getOrDefault(SkipReason.Refused),
            error = o.optJSONObject("error")?.let(::decodeError),
            bytes = o.optLong("bytes"),
            detail = o.optString("detail").ifEmpty { null },
        )

        private fun encodeError(e: EngineError): JSONObject = JSONObject()
            .put("kind", e.kind.name)
            .put("message", e.message)
            .putOpt("detail", e.detail?.let(::encodeDetail))

        private fun decodeError(o: JSONObject) = EngineError(
            kind = runCatching { ErrorKind.valueOf(o.getString("kind")) }.getOrDefault(ErrorKind.Internal),
            message = o.optString("message"),
            detail = o.optJSONObject("detail")?.let(::decodeDetail),
        )

        // The bridge's own codes (NativeEngine), so one word means one thing.
        private fun encodeDetail(d: ErrorDetail): JSONObject = when (d) {
            is ErrorDetail.NoSpace -> JSONObject().put("code", "noSpace").putOpt("more", d.more)
            ErrorDetail.PasswordNeeded -> JSONObject().put("code", "passwordNeeded")
            ErrorDetail.WrongPassword -> JSONObject().put("code", "wrongPassword")
            is ErrorDetail.MissingPart -> JSONObject().put("code", "missingPart").put("name", d.name)
            is ErrorDetail.NextVolume -> JSONObject().put("code", "nextVolume").put("name", d.name)
            ErrorDetail.Damaged -> JSONObject().put("code", "damaged")
            ErrorDetail.RefusedName -> JSONObject().put("code", "refusedName")
            ErrorDetail.CaseClash -> JSONObject().put("code", "caseClash")
            ErrorDetail.Unsupported -> JSONObject().put("code", "unsupported")
            ErrorDetail.AllExtracted -> JSONObject().put("code", "allExtracted")
            ErrorDetail.UnknownKind -> JSONObject().put("code", "unknownKind")
        }

        private fun decodeDetail(o: JSONObject): ErrorDetail? = when (o.optString("code")) {
            "noSpace" -> ErrorDetail.NoSpace(if (o.has("more")) o.getLong("more") else null)
            "passwordNeeded" -> ErrorDetail.PasswordNeeded
            "wrongPassword" -> ErrorDetail.WrongPassword
            "mis
```

### Core Architecture Module: `android/app/src/main/java/dev/hatchzip/app/QueueController.kt`
```
package dev.hatchzip.app

import dev.hatchzip.app.engine.ArchiveHandle
import dev.hatchzip.app.engine.Engine
import dev.hatchzip.app.engine.RunId
import dev.hatchzip.app.engine.EngineResult
import dev.hatchzip.app.engine.ErrorKind
import dev.hatchzip.app.engine.RunState
import dev.hatchzip.app.ui.OpenFailed
import dev.hatchzip.app.ui.StartedRun
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.CoroutineDispatcher
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.NonCancellable
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.delay
import kotlinx.coroutines.withContext
import java.io.FileNotFoundException

/**
 * Runs a [Queue]: each archive is opened, planned and started as its own
 * run, which [RunController] watches and settles as it does any other, and
 * the next one starts once it has settled. One that can't be extracted is
 * skipped with the reason; a run that stops with an error is skipped too and
 * stays on the Start screen. A run that pauses (Pause, Android's 6 hour
 * limit, the service refused) pauses the queue, and Continue goes on with
 * that run. The queue asks nothing: an archive that needs a password, a
 * folder or more space than there is is skipped and extracted on its own.
 *
 * It lives as long as the process; ExtractionService stays while [Queue.going].
 */
class QueueController(
    private val engine: Engine,
    private val grants: Grants,
    private val documents: DocumentOpener,
    private val outputs: OutputFolder,
    private val runs: RunController,
    private val store: QueueStore,
    private val io: CoroutineDispatcher,
    private val scope: CoroutineScope,
    /** Starts the foreground service; false when Android refused (the app is not in front). */
    private val startService: () -> Boolean = { true },
    /** Told once when the last archive of a queue has ended, for the notification. */
    private val onFinished: (Queue) -> Unit = {},
) {
    private val _state = MutableStateFlow<Queue?>(null)

    /** The queue, null when there is none. A finished one stays until [clear], so its results can be read. */
    val state: StateFlow<Queue?> = _state.asStateFlow()

    private var loaded = false
    private val loadLock = Any()
    private var loop: Job? = null

    /**
     * Held while the queue's state changes in a way a run depends on: pause,
     * clear, and the check that the queue still goes right before a run starts.
     * Pause takes it on the main thread (the notification, Service.onTimeout),
     * so nothing slow, no engine call that reads the archive, runs under it.
     */
    private val gate = Any()

    private val _working = MutableStateFlow(false)

    /**
     * The queue's loop is running: opening or planning the next archive, or
     * waiting on its run. True for a moment after a pause too, until what is
     * in flight has stopped. The service stays and Stop waits while it is.
     */
    val working: StateFlow<Boolean> = _working.asStateFlow()

    /** Counts [start] calls, so a run seen pausing after Continue was pressed doesn't pause the queue again. */
    @Volatile private var continues = 0
    private val saveLock = Any()

    /** The run each started item waits on, completed by [settled]. */
    private val waiting = mutableMapOf<String, CompletableDeferred<ActiveRun>>()

    /**
     * Runs the queue cancelled that still went after [STOP_WAIT_MILLIS], by
     * item, with their archive handles kept open: one that ends before
     * Continue is settled then, its emptied document deleted while the
     * handle still pins the file. For this process only; after a kill the
     * engine lists the run and [begin] goes on from that.
     */
    private val outlived = mutableMapOf<String, StartedRun>()

    /**
     * Reads the saved queue, once per process, on an io thread. A queue that
     * was going when the process died comes back paused: nothing goes on
     * unseen, as for a single run (docs/android.md).
     */
    fun load(): Unit = synchronized(loadLock) {
        // Every caller waits for the file to be read: the startup sweep keeps
        // only what this returns, and would drop a queue read a moment later.
        if (loaded) return
        val q = store.load()?.let { if (it.started && !it.finished) it.copy(paused = true) else it }
        loaded = true
        if (q != null && _state.compareAndSet(null, q)) q.grantUris.forEach(GrantsInUse::hold)
    }

    /** The persisted grants the queue still needs; the startup sweep keeps them. */
    fun grantUris(): Set<String> {
        load()
        return _state.value?.grantUris.orEmpty().toSet()
    }

    /** Whether the run [run] belongs to the queue. */
    fun owns(run: String): Boolean = _state.value?.items?.any { it.run == run } == true

    /**
     * Makes a queue of [uris], taking a persisted grant on each, without
     * opening any. Not started: the Queue screen lists them first. Archives
     * past what Android's 512 persisted grants leave room for are left out
     * and counted. Replaces a queue that has finished or never started;
     * false when one is still unfinished. Runs on io.
     */
    suspend fun create(uris: List<String>): Boolean = withContext(io + NonCancellable) {
        load()
        val before = _state.value
        if (before != null && before.started && !before.finished) return@withContext false
        if (before != null) dropAll(before)
        val distinct = uris.distinct()
        val room = (Queue.MAX_GRANTS - grants.count()).coerceAtLeast(0)
        val items = distinct.take(room).map { uri ->
            try {
                val held = documents.hold(uri)
                QueueItem(uri, held.displayName, held.persisted)
            } catch (e: Exception) {
                QueueItem(
                    uri,
                    uri.substringAfterLast('/'),
                    persisted = false,
                    state = ItemState.Skipped,
                    skip = Skip(SkipReason.Unreadable, detail = (e.cause ?: e).message),
                )
            }
        }
        val q = Queue(items, leftOut = distinct.size - items.size)
        q.grantUris.forEach(GrantsInUse::hold)
        _state.value = q
        save()
        true
    }

    /** Starts the queue, or continues a paused one, with the service. From the app in front. */
    fun start(): Unit = synchronized(gate) {
        val q = _state.value ?: return
        // Not while a run still winds down to its pause: the queue would
        // go on and then see that run stop.
        if (q.finished || q.going || runs.going != null) return
        continues++
        _state.value = q.copy(started = true, paused = false)
        if (!startService()) {
            _state.update { it?.copy(paused = true) }
            saveLater()
            return
        }
        saveLater()
        // A loop still in flight from before the pause goes on by itself.
        if (!_working.value) {
            _working.value = true
            loop = scope.launch { runLoop() }
        }
    }

    /** Runs the queue until it stops going; ends [working] under [gate], so [start] never finds a loop about to end. */
    private suspend fun runLoop() {
        try {
            while (true) {
                runQueue()
                synchronized(gate) {
                    if (_state.value?.going != true) {
                        _working.value = false
                        return
                    }
                }
            }
        } finally {
            _working.value = false
        }
    }

    /**
     * Pauses the queue: the run going stops at its next batch boundary, after
     * the journal commit, and no other starts. Cheap enough for the main
     * thread, as Service.onTimeout needs.
     */
    fun pause(): Unit = synchronized(gate) {
        val q = _state.value ?: return
        if (!q.going) return
        _state.value = q.copy(paused = true)
        val going = runs.going?.run?.id
        if (going != null && q.items.any { it.run == going }) runs.pause()
        saveLater()
    }

    /**
     * Ends the queue: archives that never started are let go, with their
     * grants. A paused run it started stays on the Start screen with its
     * grant, to continue or restore there. Not while it is going, nor while
     * an archive it was opening when paused is still being let go.
     */
    fun clear(): Unit = synchronized(gate) {
        val q = _state.value ?: return
        if (q.going || _working.value) return
        _state.value = null
        val left = synchronized(outlived) { outlived.values.toList().also { outlived.clear() } }
        scope.launch(io + NonCancellable) {
            left.forEach { engine.release(it.archive) }
            dropAll(q)
            save()
        }
    }

    /**
     * A run has stopped and settled ([RunController]'s onSettled, on io).
     * True when it was the queue's, whose own end notification says how
     * the queue went instead.
     */
    fun settled(a: ActiveRun): Boolean {
        val waiter = synchronized(waiting) { waiting.remove(a.run.run.id) }
        // Written here, on the settling thread, before the loop hears of it:
        // the engine has dropped the run's record, and a process killed now
        // must not find the item still waiting on a run that is gone.
        if (waiter != null) {
            val ended = when (a.progress.state) {
                RunState.Finished -> ItemState.Extracted to null
                RunState.Failed -> ItemState.Skipped to Skip(SkipReason.Stopped, error = a.progress.error)
                RunState.Paused, RunState.Running -> null
            }
            ended?.let { (state, skip) ->
      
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
    /** [name]: the volume a single picked file says its set goes on in; a later volume opens the set. */
    data class NextVolume(val name: String) : ErrorDetail
    /** Damaged, or not an archive at all. */
    data object Damaged : ErrorDetail
    data object RefusedName : ErrorDetail
    /** Two names differ only in case and this phone can't keep both. */
    data object CaseClash : ErrorDetail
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

### Core Architecture Module: `android/app/src/main/java/dev/hatchzip/app/ui/QueueScreen.kt`
```
package dev.hatchzip.app.ui

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.itemsIndexed
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.StrokeCap
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.pluralStringResource
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import dev.hatchzip.app.ItemState
import dev.hatchzip.app.Queue
import dev.hatchzip.app.QueueItem
import dev.hatchzip.app.R
import dev.hatchzip.app.Skip
import dev.hatchzip.app.SkipReason
import dev.hatchzip.app.engine.Progress
import dev.hatchzip.app.engine.RunState

/** What the Queue screen shows: the queue, and the run its current archive is in, if one is. */
data class QueueScreenState(
    val queue: Queue,
    /** The progress of the queue's run being watched; null between two archives. */
    val progress: Progress? = null,
    /** The queue's run is winding down to its pause; Continue waits for it. */
    val pausing: Boolean = false,
)

/**
 * The lines that say why [skip] was skipped, in the app's language, then
 * any English from the core or the system under them.
 */
internal fun Skip.lines(text: (Message.Text) -> String, string: (Int) -> String): List<String> {
    val first = when (why) {
        SkipReason.NotArchive -> Message.Text(R.string.queue_skip_not_archive)
        SkipReason.SplitPart -> Message.Text(R.string.queue_skip_split)
        SkipReason.Unreadable -> Message.Text(R.string.queue_skip_unreadable)
        SkipReason.PasswordNeeded -> Message.Text(R.string.queue_skip_password)
        SkipReason.NoSpace -> Message.Text(R.string.queue_skip_no_space, listOf(Bytes(bytes)))
        SkipReason.RefusedNames -> Message.Text(R.string.queue_skip_names)
        SkipReason.Refused -> Message.Text(R.string.queue_skip_refused)
        SkipReason.Stopped -> Message.Text(R.string.queue_skip_stopped)
        SkipReason.EndedElsewhere -> Message.Text(R.string.queue_skip_ended)
    }
    return listOf(text(first)) + error?.let { Message.Failed(it).lines(text, string) }.orEmpty() + listOfNotNull(detail)
}

@Composable
fun QueueScreen(
    state: QueueScreenState,
    onStart: () -> Unit,
    onPause: () -> Unit,
    onStop: () -> Unit,
    onDone: () -> Unit,
    /** Back: leaves a queue going or paused as it is, and drops one never started. */
    onBack: () -> Unit,
) {
    val q = state.queue
    val title = when {
        !q.started -> pluralStringResource(R.plurals.queue_ready_title, q.total, q.total)
        q.finished -> stringResource(R.string.queue_finished_title)
        q.paused -> stringResource(R.string.queue_paused_title)
        else -> stringResource(R.string.queue_going_title, q.position, q.total)
    }
    Page(
        title = title,
        onBack = onBack,
        bottomBar = {
            BottomActions {
                when {
                    !q.started -> BigButton(
                        pluralStringResource(R.plurals.queue_extract, q.total, q.total),
                        onStart,
                        icon = R.drawable.ic_unarchive,
                        enabled = q.current != null,
                    )
                    q.finished -> BigButton(stringResource(R.string.action_done), onDone)
                    q.paused -> {
                        BigButton(
                            stringResource(R.string.action_continue),
                            onStart,
                            icon = R.drawable.ic_play_arrow,
                            enabled = !state.pausing,
                            busy = state.pausing,
                        )
                        BigButton(stringResource(R.string.queue_stop), onStop, emphasis = Emphasis.Outlined, enabled = !state.pausing)
                    }
                    else -> BigButton(
                        stringResource(if (state.pausing) R.string.action_pausing else R.string.action_pause),
                        onPause,
                        icon = R.drawable.ic_pause,
                        emphasis = Emphasis.Tonal,
                        enabled = !state.pausing,
                        busy = state.pausing,
                    )
                }
            }
        },
    ) { padding ->
        LazyColumn(
            modifier = Modifier.fillMaxSize(),
            contentPadding = PaddingValues(
                start = 16.dp,
                end = 16.dp,
                top = padding.calculateTopPadding() + 4.dp,
                bottom = padding.calculateBottomPadding() + 16.dp,
            ),
            verticalArrangement = Arrangement.spacedBy(12.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
        ) {
            val width = Modifier.widthIn(max = MaxContent).fillMaxWidth()
            item(key = "about") {
                Column(width, verticalArrangement = Arrangement.spacedBy(12.dp)) {
                    when {
                        !q.started -> InfoRow(R.drawable.ic_info, stringResource(R.string.queue_ready_text))
                        q.paused && !q.finished -> InfoRow(R.drawable.ic_pause, stringResource(R.string.queue_paused_text))
                        else -> Unit
                    }
                    if (q.leftOut > 0) {
                        InfoRow(
                            R.drawable.ic_error,
                            pluralStringResource(R.plurals.queue_left_out, q.leftOut, q.leftOut),
                            tint = MaterialTheme.colorScheme.error,
                        )
                    }
                    if (q.started) {
                        val colors = MaterialTheme.colorScheme
                        FlowRow(horizontalArrangement = Arrangement.spacedBy(8.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                            Pill(pluralStringResource(R.plurals.queue_count_extracted, q.extracted, q.extracted), colors.tertiaryContainer, colors.onTertiaryContainer)
                            if (q.skipped > 0) {
                                Pill(pluralStringResource(R.plurals.queue_count_skipped, q.skipped, q.skipped), colors.errorContainer, colors.onErrorContainer)
                            }
                        }
                    }
                }
            }
            itemsIndexed(q.items, key = { _, item -> item.uri }) { index, item ->
                ItemRow(index + 1, item, state.progress.takeIf { item.state == ItemState.Going && item.run != null }, q, width)
            }
        }
    }
}

@Composable
private fun ItemRow(number: Int, item: QueueItem, progress: Progress?, q: Queue, modifier: Modifier) {
    val colors = MaterialTheme.colorScheme
    val res = LocalContext.current.resources
    val going = item.state == ItemState.Going && q.going
    val (icon, container, content) = when (item.state) {
        ItemState.Waiting -> Triple(R.drawable.ic_history, colors.surfaceContainerHigh, colors.onSurfaceVariant)
        ItemState.Going -> if (going) {
            Triple(R.drawable.ic_unarchive, colors.primaryContainer, colors.onPrimaryContainer)
        } else {
            Triple(R.drawable.ic_pause, colors.secondaryContainer, colors.onSecondaryContainer)
        }
        ItemState.Extracted -> Triple(R.drawable.ic_check_circle, colors.tertiaryContainer, colors.onTertiaryContainer)
        ItemState.Skipped -> Triple(R.drawable.ic_error, colors.errorContainer, colors.onErrorContainer)
    }
    val lines = when (item.state) {
        ItemState.Waiting -> listOf(stringResource(R.string.queue_waiting))
        ItemState.Going -> listOf(
            when {
                !going -> stringResource(R.string.queue_item_paused)
                progress == null || progress.state != RunState.Running -> stringResource(R.string.queue_opening)
                else -> stringResource(R.string.queue_extracting, formatPercent(progress.fraction, appLocale()))
            },
        )
        // An error recording its end, if any, under it.
        ItemState.Extracted -> listOf(stringResource(R.string.queue_extracted)) +
            item.skip?.lines({ it.resolve(res) }, { res.getString(it) })?.drop(1).orEmpty()
        ItemState.Skipped -> item.skip?.lines({ it.resolve(res) }, { res.getString(it) }) ?: listOf(stringResource(R.string.queue_skip_refused))
    }
    Section(modifier, color = if (going) colors.surfaceContainerHigh else colors.surfaceContainerLow) {
        Row(Modifier.semantics(mergeDescendants = true) {}, verticalAlignment = Alignment.CenterVertically) {
            IconBadge(icon, container, content)
            Spacer(Modifier.width(14.dp))
            Column(Modifier.weight(1f)) {
                Text(
                    stringResource(R.string.queue_position, number, q.total),
                    style = MaterialTheme.typography.labelMedium.tabular(),
                    color = colors.onSurfaceVariant,
                )
                Text(item.displayName, style = MaterialTheme.typography.titleMedium, maxLines = 2, overflow = TextOverflow.Ellipsis)
        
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #715** (2026-12-15): **Tight-disk ZIP extraction can stop with the space plan short by tens of KB**
  *Symptoms*: On a nearly full disk, extracting the benchmark's `tree.zip` (many small files) in place on macOS (APFS disk image) sometimes stops partway with:  ``` 'tree/docs/d12/s21/f13852.txt' requires 222.2 KB and 196.3 KB is available ... 25.9 KB more is required ```  (exit 1, progress saved; resuming continues). The same setup finished 3 out of 3 times earlier the same day on another branch, so it is intermittent: the plan's estimate of the peak is short by tens of KB near the end of a tight run, when only one unit fits per batch.  Related to #603 (block allocation for many small files in the space plan, closed 2026-12-13), which made the estimate count allocation; this looks like a remaining gap of the same kind, possibly APFS metadata or allocation granularity that varies between runs.  No data is lost: the run stops before writing the file and the journal resumes it. Next step: reproduce with the benchmark scripts at a fixed free-space margin, log the planned vs actual allocation per batch, and find which part of the estimate is short.

- **Issue #712** (2026-12-15): **Some tars written by macOS bsdtar are refused with "malformed pax extension"**
  *Symptoms*: A plain `.tar` that macOS's own `tar` (bsdtar) made of a Cargo registry folder is refused by `hatchzip check` with "malformed pax extension". Found on main while testing large tars; it predates the current work.  The exact record that triggers it isn't pinned down yet. A file with one simple extended attribute (`xattr -w com.example.test hello`) is read fine (checked on 0.1.12), so it is something more specific: candidates are long or binary `LIBARCHIVE.xattr.*` values, `SCHILY.xattr.*` records, or a record length that spans a 512-byte block. Next step: bisect the registry tar down to the one member whose pax header is refused, and add it as a fixture.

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

### Incident Patch 1: `0670cf03` (2026-12-24)
**Commit Message**: fix(pack): flush the drive once before counting shared data (#852)

Flush the drive once before the plan asks which files share their blocks, instead of once per file. A file that still looks shared is flushed and asked again.

**File**: `crates/cli/tests/pack_remove.rs` (modified, +25/-0)
```diff
@@ -674,6 +674,31 @@ fn skipped(test: &str, why: &str, must_run: bool) {
     let _ = writeln!(std::io::stderr(), "SKIPPED {test}: {why}");
 }
 
+/// On APFS, btrfs and XFS, asking what a copy or a snapshot shares flushes a
+/// file that is not on disk yet. The plan flushes the whole file system
+/// first, once however many files there are, and nowhere else at all.
+#[test]
+fn the_plan_flushes_once_and_only_where_asking_needs_it() {
+    let t = tree();
+    let log = t.tmp.path().join("steps.log");
+    let run = pack(&t, &["--check"], &[("HATCHZIP_STEP_LOG", s(&log))]);
+    assert_ok(&run);
+    // Without a step to note there is no file.
+    let text = fs::read_to_string(&log).unwrap_or_default();
+    let flushes = text.lines().filter(|l| l.starts_with("flush-to-ask "));
+    let flushes = flushes.count();
+    match std::env::consts::OS {
+        "macos" => assert_eq!(flushes, 1, "{text}"),
+        // `TMPDIR` can be on btrfs or XFS; set, this says that it is.
+        "linux" if std::env::var_os("HATCHZIP_EXPECT_REFLINK").is_some() => {
+            assert_eq!(flushes, 1, "{text}")
+        }
+        "linux" => assert!(flushes <= 1, "{text}"),
+        _ => assert_eq!(flushes, 0, "{text}"),
+    }
+    assert_eq!(manifest(&t.src), t.before);
+}
+
 /// The folder that was packed has no entry in the archive, so its own
 /// permissions and time are in the journal, and a restore gives them back:
 /// whether the pack only took files out of it or removed it altogether.
```

**File**: `crates/core/src/pack/remove.rs` (modified, +7/-0)
```diff
@@ -944,6 +944,13 @@ fn planned(
             .map(|e| worst(e, method, encrypted))
     };
     let next = room(false).max().unwrap_or(0);
+    // Asking what is shared flushes a file written just before, and a hard
+    // disk seeks for each of those. One flush of the whole file system
+    // leaves them nothing to do. If it fails, each file is still flushed on
+    // its own, and a run stops at a file it cannot read back.
+    if files > 0 && platform::flush_to_ask(&source).unwrap_or(false) {
+        fsutil::log_step("flush-to-ask", &source);
+    }
     let shared = todo
         .iter()
         .filter(|e| e.keep.is_none() && matches!(e.kind, Kind::File(_)))
```

**File**: `crates/core/src/platform/android.rs` (modified, +6/-0)
```diff
@@ -194,6 +194,12 @@ pub fn sync_batch(_output: &Path) -> io::Result<()> {
     Ok(())
 }
 
+/// Never needed: ext4 and F2FS, which hold a phone's storage, answer
+/// `held_elsewhere` without a flush, and FUSE has no answer.
+pub fn flush_to_ask(_dir: &Path) -> io::Result<bool> {
+    Ok(false)
+}
+
 /// Four on the primary shared storage (`/storage/emulated`), a FUSE file
 /// system where every create and flush is a round trip: four threads each
 /// writing their own 1 MiB files were about twice as fast as one there on a
```

**File**: `crates/core/src/platform/linux.rs` (modified, +19/-0)
```diff
@@ -591,6 +591,23 @@ pub fn held_elsewhere(file: &File) -> io::Result<super::Held> {
     }
 }
 
+/// Writes out everything the file system of `dir` still has in memory, for
+/// a caller about to ask [`held_elsewhere`] about many files: on btrfs and
+/// XFS each answer waits for that file's own data to be written. Returns
+/// whether there was a reason to; the other file systems answer without.
+#[cfg(target_os = "linux")]
+pub fn flush_to_ask(dir: &Path) -> io::Result<bool> {
+    if !matches!(filesystem(dir), Some((BTRFS_MAGIC | XFS_MAGIC, _))) {
+        return Ok(false);
+    }
+    let dir = File::open(dir)?;
+    // SAFETY: a plain call on an open descriptor.
+    match unsafe { libc::syncfs(dir.as_raw_fd()) } {
+        0 => Ok(true),
+        _ => Err(io::Error::last_os_error()),
+    }
+}
+
 fn shared_extents(file: &File) -> io::Result<super::Held> {
     const FS_IOC_FIEMAP: u32 = 0xC020_660B;
     /// Flush first, so that every extent has its place on disk.
@@ -726,6 +743,8 @@ fn holders(file: &File) -> io::Result<Vec<String>> {
 const BTRFS_MAGIC: i64 = 0x9123_683E;
 const ZFS_MAGIC: i64 = 0x2FC1_2FC1;
 const NFS_MAGIC: i64 = 0x6969;
+#[cfg(target_os = "linux")]
+const XFS_MAGIC: i64 = 0x5846_5342;
 
 /// Nothing to give back: only APFS was seen to keep blocks it took ahead of a
 /// file (see `macos.rs`).
```

**File**: `crates/core/src/platform/macos.rs` (modified, +44/-0)
```diff
@@ -671,6 +671,28 @@ pub fn held_elsewhere(file: &File) -> io::Result<super::Held> {
     })
 }
 
+/// Writes out everything the volume of `dir` still has in memory and waits
+/// for it, for a caller about to ask [`held_elsewhere`] about many files: on
+/// APFS a file not on disk yet looks shared, and each of those would be
+/// flushed on its own. Returns whether there was a reason to; the other file
+/// systems answer without. The drive's own cache is left as it is.
+pub fn flush_to_ask(dir: &Path) -> io::Result<bool> {
+    // From unistd.h; the libc crate has neither.
+    const SYNC_VOLUME_WAIT: libc::c_int = 2;
+    unsafe extern "C" {
+        fn fsync_volume_np(fd: libc::c_int, flags: libc::c_int) -> libc::c_int;
+    }
+    let dir = File::open(dir)?;
+    if file_system_of(&dir)?.0 != "apfs" {
+        return Ok(false);
+    }
+    // SAFETY: a plain call on an open descriptor.
+    match unsafe { fsync_volume_np(dir.as_raw_fd(), SYNC_VOLUME_WAIT) } {
+        0 => Ok(true),
+        _ => Err(io::Error::last_os_error()),
+    }
+}
+
 /// The bytes allocated for the data of `file` that are not private to it, and
 /// whether the file was ever cloned, or `None` if the file system does not
 /// say how many.
@@ -1036,6 +1058,28 @@ mod tests {
         (0..len).map(step).collect()
     }
 
+    /// After one flush of the volume no file written just before looks
+    /// shared, so [`super::held_elsewhere`] flushes none of them on its own.
+    #[test]
+    fn one_flush_is_enough_to_ask_about_many_files() {
+        let dir = tempfile::tempdir().unwrap();
+        let files: Vec<_> = (0..200)
+            .map(|i| {
+                let path = dir.path().join(i.to_string());
+                std::fs::write(&path, [i as u8; 3000]).unwrap();
+                std::fs::File::open(path).unwrap()
+            })
+            .collect();
+        if !super::flush_to_ask(dir.path()).unwrap() {
+            assert_ne!(super::file_system(dir.path()).unwrap().0, "apfs");
+            return;
+        }
+        for file in &files {
+            let (shared, cloned) = super::shared_bytes(file).unwrap().unwrap();
+            assert_eq!((shared, cloned), (0, false));
+        }
+    }
+
     /// A file whose data reaches the disk while it grows ends up with blocks
     /// past its end, and gives them back without losing a byte.
     #[test]
```

**File**: `crates/core/src/platform/windows.rs` (modified, +5/-0)
```diff
@@ -1942,6 +1942,11 @@ pub fn held_elsewhere(file: &File) -> io::Result<super::Held> {
     })
 }
 
+/// Never needed: [`held_elsewhere`] answers by the file system alone.
+pub fn flush_to_ask(_dir: &Path) -> io::Result<bool> {
+    Ok(false)
+}
+
 /// Whether anything has the file at `path` open. This process counts too,
 /// so the caller must hold no handle to it. A program that closed the file
 /// and kept it mapped is not seen.
```

**File**: `docs/how-it-works.md` (modified, +2/-0)
```diff
@@ -573,6 +573,8 @@ A snapshot is told from a copy by `EF_MAY_SHARE_BLOCKS`, which is set on both fi
 
 `pack --remove-sources` follows the same rule for the files it removes: it counts what a copy or a btrfs or XFS snapshot shares, and only names what a macOS snapshot alone holds. It does not wait for that space. When the next file does not fit, it stops with everything packed so far kept, and the same command goes on from there.
 
+Asking about a file that is not on the disk yet flushes that file first (`FIEMAP_FLAG_SYNC` on btrfs and XFS, an `fsync` on APFS). For a folder written just before, that is one flush per file, each a seek on a hard disk. So before it asks, the plan flushes the whole file system once: `syncfs` on btrfs and XFS, `fsync_volume_np` on APFS. Other file systems answer without a flush and get none.
+
 For a RAR set with explicitly selected volumes, the in-place plan only credits bytes freed on the output filesystem. This mode frees space once a whole batch commits.
 
 ## Rejected before starting
```

---

### Incident Patch 2: `bc50753c` (2026-12-24)
**Commit Message**: fix(core): give back the blocks APFS keeps past a finished file (#854)

APFS keeps blocks allocated past the end of a file written slowly, so a run on a nearly full disk could come up short. Give them back once a file of 1 MiB or more is finished.

**File**: `crates/cli/tests/large_files_plan.rs` (modified, +19/-6)
```diff
@@ -6,8 +6,10 @@
 //! by 29 to 74 MB. The plan's own files beside the archive (journal, saved
 //! index) were left out too, which stopped every run by 8.1 KB, and a
 //! `.tar.gz` kept whole by 46.1 KB: each of its resume points holds the last
-//! 32 KiB of output, as 64 KiB of hex, in the journal. Only macOS makes the
-//! disk image; elsewhere the tests have nothing to run on.
+//! 32 KiB of output, as 64 KiB of hex, in the journal. On a slow disk APFS
+//! keeps such blocks past smaller files too, 12 to 13 MiB past one of 100 MiB,
+//! and the run gives those back. Only macOS makes the disk image; elsewhere
+//! the tests have nothing to run on.
 
 mod common;
 
@@ -195,7 +197,11 @@ const GZ_SIZE: u64 = 100 << 20;
 /// A `.tar.gz` kept whole is written with resume points, each of which
 /// puts the last 32 KiB of output in the journal; the plan counts the
 /// journal with room for one, and the run finishes on exactly the planned
-/// space.
+/// space. It does on a slow disk as well: there the files' data reaches the
+/// disk while they grow, and APFS takes blocks ahead of each. Before the run
+/// gave those back it stopped at the resume point, 11.2 or 25.2 MB short,
+/// whenever the runner's disk was busy enough. The second round is slow on
+/// purpose, so it does not take a busy runner to show that.
 #[test]
 fn a_kept_tar_gz_finishes_on_exactly_the_planned_space() {
     if std::env::consts::OS != "macos" {
@@ -219,10 +225,17 @@ fn a_kept_tar_gz_finishes_on_exactly_the_planned_space() {
         .unwrap();
     assert!(made.success());
     fs::remove_dir_all(&src).unwrap();
+    finishes_on_the_planned_space(&source, &[]);
+    finishes_on_the_planned_space(&source, &[("HATCHZIP_SLOW_DISK", "10")]);
+}
+
+/// Extracts a copy of `source` on a volume of its own, with `env` and
+/// exactly the space planned, and checks every byte.
+fn finishes_on_the_planned_space(source: &Path, env: &[(&str, &str)]) {
+    let tmp = tempfile::tempdir().unwrap();
     let volume = Volume::new(tmp.path());
     let archive = volume.mount.join("t.tar.gz");
-    fs::copy(&source, &archive).unwrap();
-    fs::remove_file(&source).unwrap();
+    fs::copy(source, &archive).unwrap();
 
     let out = hatchzip(
         &[
@@ -251,7 +264,7 @@ fn a_kept_tar_gz_finishes_on_exactly_the_planned_space() {
             "--keep-free",
             &(free - needed).to_string(),
         ],
-        &[],
+        env,
     );
     assert_ok(&run);
     assert!(archive.exists(), "the archive was kept");
```

**File**: `crates/cli/tests/raw.rs` (modified, +5/-3)
```diff
@@ -525,8 +525,9 @@ fn sparse_image_resumes_in_a_zero_run() {
         assert_eq!(Sha256::digest(fs::read(path).unwrap()), digest);
         if std::env::var_os("HATCHZIP_EXPECT_PUNCH").is_some() {
             let used = file.allocated_size().unwrap();
-            // As on main: with other tests writing, APFS has allocated about
-            // 1 MiB more here (see #715). The resume fix has its own test.
+            // More than the test below allows: with other tests writing,
+            // this was about 1 MiB over its data on APFS, before the run
+            // gave back what is past a file's end (see #715).
             assert!(
                 used < 4 * CHUNK as u64,
                 "{used} bytes allocated, kept={kept}, stderr:\n{}",
@@ -544,7 +545,8 @@ const SPARSE_SLACK: u64 = 8 * 65_536;
 /// At a point on a unit boundary the file ends in a hole the stopped run
 /// punched, and on APFS the next append backs all of it with blocks again.
 /// Unaligned points, including ones a later sync is cut back to, keep
-/// their partial unit as data.
+/// their partial unit as data. The last 87 bytes would take 1 MiB on APFS
+/// when the disk is busy, if the run did not give back what is past the end.
 #[test]
 fn sparse_image_resumes_without_backing_old_holes() {
     use fs4::FileExt;
```

**File**: `crates/core/src/engine.rs` (modified, +26/-5)
```diff
@@ -3785,6 +3785,7 @@ impl OpenFile {
         if self.written != self.item.size {
             bail!("it is smaller than the archive records");
         }
+        platform::give_back_ahead(&self.file)?;
         job.mark.give(&self.file, &self.part);
         if let Some(t) = self.item.mtime {
             self.file.set_modified(t)?;
@@ -4955,6 +4956,7 @@ impl Run<'_> {
             // is left out of what is saved.
             let fits = (item.size - written).min(n as u64) as usize;
             file.write_all(&buf[..fits])?;
+            slow_disk_for_test(fits);
             crc.update(&buf[..fits]);
             stretch.crc.update(&buf[..fits]);
             written += fits as u64;
@@ -5034,6 +5036,7 @@ impl Run<'_> {
                 "its data does not match its checksum (CRC mismatch)",
             ));
         }
+        platform::give_back_ahead(&file)?;
         self.job.mark.give(&file, part);
         if let Some(t) = item.mtime {
             file.set_modified(t)?;
@@ -5069,8 +5072,7 @@ impl Run<'_> {
         punching: Option<Punch>,
         stretch: Option<Written>,
     ) -> Result<Option<Punch>> {
-        file.sync_all()
-            .context("flushing the extracted file to disk")?;
+        flush_so_far(file).context("flushing the extracted file to disk")?;
         // The part file and the folders above it may be new; a point that
         // outlives its file would resume into nothing.
         let mut dir = part.parent();
@@ -5354,6 +5356,7 @@ impl Run<'_> {
                                 None => f.file.write_all(bytes),
                             }
                             .context(what)?;
+                            slow_disk_for_test(bytes.len());
                             on_bytes(n);
                             (&mut f.written, &mut f.unread)
                         }
@@ -5576,9 +5579,7 @@ impl Run<'_> {
         unit_end: u64,
     ) -> Result<Option<Punch>> {
         if let Some(f) = open {
-            f.file
-                .sync_all()
-                .context("flushing the extracted file to disk")?;
+            flush_so_far(&f.file).context("flushing the extracted file to disk")?;
             dirs.extend(f.part.parent().map(Path::to_path_buf));
         }
         self.job
@@ -7881,9 +7882,11 @@ impl DiskSink<'_> {
         let on_bytes = self.on_bytes;
         self.pump(item, data, tally, &mut |bytes| {
             dst.write_all(bytes)?;
+            slow_disk_for_test(bytes.len());
             on_bytes(bytes.len() as u64);
             Ok(())
         })?;
+        platform::give_back_ahead(&dst)?;
         self.watch.job.mark.give(&dst, part);
         if let Some(t) = item.mtime {
             dst.set_modified(t)?;
@@ -8406,6 +8409,14 @@ fn flush_created_folders(created: &[PathBuf]) -> Result<()> {
     Ok(())
 }
 
+/// Flushes a file that a resume point lies in. The room left is checked
+/// right after the point, so what the file system took ahead of the file is
+/// given back first, or a run on a slow disk would stop short of its plan.
+pub(crate) fn flush_so_far(file: &File) -> io::Result<()> {
+    platform::give_back_ahead(file)?;
+    file.sync_all()
+}
+
 /// Settings only the test suite uses. Release builds ignore them.
 pub(crate) fn test_knob(name: &str) -> Option<u32> {
     if !cfg!(debug_assertions) {
@@ -8414,6 +8425,16 @@ pub(crate) fn test_knob(name: &str) -> Option<u32> {
     std::env::var(name).ok()?.parse().ok()
 }
 
+/// Lets the test suite write as slowly as to a busy disk, so that a file's
+/// data reaches the disk while the file still grows:
+/// `HATCHZIP_SLOW_DISK=<milliseconds>` for each MiB written.
+pub(crate) fn slow_disk_for_test(written: usize) {
+    if let Some(ms) = test_knob("HATCHZIP_SLOW_DISK") {
+        let us = u64::from(ms) * 1000 * written as u64 / BUF_SIZE as u64;
+        std::thread::sleep(std::time::Duration::from_micros(us));
+    }
+}
+
 /// Lets the test suite remove a finished file before its batch or resume
 /// point is flushed, as antivirus software might:
 /// `HATCHZIP_REMOVE_BEFORE_FLUSH=<path>`, relative to the output folder.
```

**File**: `crates/core/src/fsutil.rs` (modified, +4/-3)
```diff
@@ -77,7 +77,8 @@ pub fn allocation_unit(path: &Path) -> u64 {
     plausible_unit(reported, platform::MAX_ALLOCATION_UNIT)
 }
 
-/// A file larger than this may take [`Alloc::large`] more than its blocks.
+/// A file larger than this may take [`Alloc::large`] more than its blocks
+/// while it is written.
 /// Measured on APFS: 72 of 72 files of 256 MiB written twelve at a time
 /// kept extra blocks, and none of 36 files of 160 MiB written six at a time.
 pub const LARGE_FILE: u64 = 128 << 20;
@@ -87,8 +88,8 @@ pub const LARGE_FILE: u64 = 128 << 20;
 pub struct Alloc {
     /// What every file is rounded up to ([`allocation_unit`]).
     pub block: u64,
-    /// What a file larger than [`LARGE_FILE`] may keep allocated past its
-    /// blocks until the run ends ([`platform::large_file_slack`]).
+    /// What a file larger than [`LARGE_FILE`] may hold past its blocks while
+    /// it is written ([`platform::large_file_slack`]).
     pub large: u64,
 }
 
```

**File**: `crates/core/src/platform/linux.rs` (modified, +6/-0)
```diff
@@ -727,6 +727,12 @@ const BTRFS_MAGIC: i64 = 0x9123_683E;
 const ZFS_MAGIC: i64 = 0x2FC1_2FC1;
 const NFS_MAGIC: i64 = 0x6969;
 
+/// Nothing to give back: only APFS was seen to keep blocks it took ahead of a
+/// file (see `macos.rs`).
+pub fn give_back_ahead(_file: &File) -> io::Result<bool> {
+    Ok(false)
+}
+
 /// Nothing: only APFS was seen to keep blocks past a large file's data
 /// (see `macos.rs`); the file systems here were not measured.
 pub fn large_file_slack(_dir: &Path) -> u64 {
```

**File**: `crates/core/src/platform/macos.rs` (modified, +82/-4)
```diff
@@ -241,19 +241,55 @@ fn file_system_of(f: &File) -> io::Result<(String, bool)> {
     ))
 }
 
-/// What APFS may keep allocated past the data of a file larger than
-/// [`crate::fsutil::LARGE_FILE`], for the rest of a run: files of 256 MiB
+/// What APFS may hold past the data of a file larger than
+/// [`crate::fsutil::LARGE_FILE`] while it is written: files of 256 MiB
 /// to 1 GiB written several at once kept up to 14.25 MiB each more than
 /// their size, in steps of 2 MiB, after `fsync`, `F_FULLFSYNC`, a rename and
-/// 20 s; files of 160 MiB or less never did. A file system that can't be
-/// asked is taken for APFS. HFS+ and the others were not measured.
+/// 20 s; files of 160 MiB or less only do on a slow disk. Finished files
+/// give it back ([`give_back_ahead`]); the files being written at once still
+/// hold it. A file system that can't be asked is taken for APFS. HFS+ and
+/// the others were not measured.
 pub fn large_file_slack(dir: &Path) -> u64 {
     match File::open(dir).and_then(|d| file_system_of(&d)) {
         Ok((kind, _)) if kind != "apfs" => 0,
         _ => 20 << 20,
     }
 }
 
+/// A file at least this long may have had blocks taken ahead of it; see
+/// [`give_back_ahead`]. Of files shorter than 8 MiB none was seen to.
+const AHEAD_FROM: u64 = 1 << 20;
+
+/// Gives back what APFS took ahead of `file`, whose data is all written.
+/// Returns whether there was anything to do.
+///
+/// When a file's data reaches the disk while the file still grows, as on a
+/// slow or busy disk, APFS takes blocks past its end for what may follow, 16
+/// MiB at a time for a large file, and the finished file keeps what it did
+/// not use. A file of 100 MiB written with a pause of 10 ms after each MiB
+/// kept 13 MiB, on macOS 15.8 and 26.7 alike; written at once, nothing. The
+/// flush of a finished file can take more. Closing the file, a full flush, a
+/// same-size `ftruncate` and punching past the end all leave it. Making the
+/// file longer and cutting it back gives it all back at once, and the flush
+/// after that takes nothing more, also where nothing was taken yet. So every
+/// file is treated, not only one that shows it. It mostly took 0.1 to 7 ms
+/// on GitHub's runners, up to 35 ms at times, and once 0.9 s on a disk image.
+///
+/// This moves the file's modification time, which is set after it.
+pub fn give_back_ahead(file: &File) -> io::Result<bool> {
+    let len = file.metadata()?.len();
+    // FAT and exFAT write zeros up to the longer length.
+    if len < AHEAD_FROM || file_system_of(file)?.0 != "apfs" {
+        return Ok(false);
+    }
+    // A file as long as any may be has nothing to grow by, and keeps it.
+    if file.set_len(len + AHEAD_FROM).is_err() {
+        return Ok(false);
+    }
+    file.set_len(len)?;
+    Ok(true)
+}
+
 /// Why pack does not remove files from the file system `dir` is on: one
 /// whose flush it cannot rely on, a network or FUSE mount, or one that
 /// cannot tell a changed file from an unchanged one, FAT and exFAT.
@@ -1000,6 +1036,48 @@ mod tests {
         (0..len).map(step).collect()
     }
 
+    /// A file whose data reaches the disk while it grows ends up with blocks
+    /// past its end, and gives them back without losing a byte.
+    #[test]
+    fn a_slowly_written_file_keeps_nothing_past_its_end() {
+        use std::io::Write;
+        use std::os::unix::fs::MetadataExt;
+
+        let dir = tempfile::tempdir().unwrap();
+        if super::file_system(dir.path()).unwrap().0 != "apfs" {
+            return;
+        }
+        let mib = noise(1 << 20);
+        let slowly = |name: &str| {
+            let path = dir.path().join(name);
+            let mut file = std::fs::File::create(path).unwrap();
+            for _ in 0..100 {
+                file.write_all(&mib).unwrap();
+                std::thread::sleep(std::time::Duration::from_millis(10));
+            }
+            file.write_all(&mib[..87]).unwrap();
+            file
+        };
+        let past_end = |file: &std::fs::File| {
+            let m = file.metadata().unwrap();
+            m.blocks() * 512 - m.len().next_multiple_of(4096)
+        };
+
+        let left = slowly("left");
+        left.sync_all().unwrap();
+        // Up to the system, and only what the rest is for.
+        eprintln!("left alone: {} bytes past the end", past_end(&left));
+
+        let file = slowly("given back");
+        assert!(super::give_back_ahead(&file).unwrap());
+        assert_eq!(past_end(&file), 0, "before the flush");
+        file.sync_all().unwrap();
+        assert_eq!(past_end(&file), 0, "after the flush");
+        let got = std::fs::read(dir.path().join("given back")).unwrap();
+        assert_eq!(got.len(), 100 * mib.len() + 87);
+        assert!(got.chunks(mib.len()).all(|c| *c == mib[..c.len()]));
+    }
+
     /// The reason [`super::held_elsewhere`] exists: neither the answer of a
     /// punch nor the allocated size tells that a clone kept the blocks.
 
```

**File**: `crates/core/src/platform/windows.rs` (modified, +6/-0)
```diff
@@ -2047,6 +2047,12 @@ fn holders(path: &Path) -> Vec<String> {
 /// exFAT, so nothing short of exFAT's largest is capped.
 pub const MAX_ALLOCATION_UNIT: u64 = 32 << 20;
 
+/// Nothing to give back: only APFS was seen to keep blocks it took ahead of a
+/// file (see `macos.rs`).
+pub fn give_back_ahead(_file: &File) -> io::Result<bool> {
+    Ok(false)
+}
+
 /// Nothing: only APFS was seen to keep blocks past a large file's data
 /// (see `macos.rs`); the file systems here were not measured.
 pub fn large_file_slack(_dir: &Path) -> u64 {
```

**File**: `crates/core/src/writers.rs` (modified, +3/-1)
```diff
@@ -557,6 +557,7 @@ fn write(task: &Task, unflushed: &Unflushed, on_bytes: &(dyn Fn(u64) + Sync)) ->
                     drop(file);
                     return Ended::Failed(lost(e.into()));
                 }
+                engine::slow_disk_for_test(len as usize);
                 on_bytes(len);
                 chunks += 1;
             }
@@ -565,7 +566,7 @@ fn write(task: &Task, unflushed: &Unflushed, on_bytes: &(dyn Fn(u64) + Sync)) ->
                 return Ended::Held;
             }
             Msg::Sync(reply) => {
-                let _ = reply.send(file.sync_all());
+                let _ = reply.send(engine::flush_so_far(&file));
             }
             Msg::Done => return Ended::Done(finish(file, task, unflushed).map_err(lost)),
         }
@@ -653,6 +654,7 @@ fn finish(file: File, task: &Task, unflushed: &Unflushed) -> Result<()> {
     engine::crash_point("writers-in-flight");
     // Once the decoder has handed over the whole file and gone on.
     panic_for_test(task);
+    platform::give_back_ahead(&file)?;
     task.mark.give(&file, &task.part);
     if let Some(t) = task.item.mtime {
         file.set_modified(t)?;
```

---

### Incident Patch 3: `efa1e856` (2026-12-23)
**Commit Message**: fix(core): keep RAR --skip-damaged working without stable file numbers (#841)

On FAT, exFAT and network drives a file's number can change between opens, so an unchanged volume looked replaced and a damaged file was never saved. Volumes there are now recognized by their content.

Closes #368

**File**: `.claude/skills/verify/SKILL.md` (modified, +1/-1)
```diff
@@ -58,7 +58,7 @@ Features (recipes in `features/`, index in `features/README.md`):
 | `gui-pack-resume` | The desktop app's Pack screen, removing files: killed after a batch is journaled, opened again, continued into a ZIP that `unzip -t` reads with every byte matching. Needs `launch --gui` |
 | `gui-split-parts` | The desktop app asks for the part of a `.7z.001` set and of a split ZIP kept on a second drive, uses the one picked, frees every part, counts space per drive; a cancelled dialog and a stray part leave every file untouched; a run killed partway resumes without asking. Needs `launch --gui` |
 | `gui-name-encoding` | The desktop app's contents view shows the encoding a ZIP's unflagged names were read in (CP932, CP437), a pick reads them again, the extraction writes those names byte for byte, and UTF-8 names show no list. Needs `launch --gui` |
-| `rar-skip-damaged` | `--skip-damaged` on a RAR 5 file and volume set the helper writes: the damaged file saved as `.damaged` and listed, the rest byte for byte, exit 6, a stopped run continued with the flag, and crashes before and at the damaged file's commit resumed. Needs `launch --features rar` |
+| `rar-skip-damaged` | `--skip-damaged` on a RAR 5 file and volume set the helper writes: the damaged file saved as `.damaged` and listed, the rest byte for byte, exit 6, a stopped run continued with the flag, crashes before and at the damaged file's commit resumed, and the same save with no stable file numbers (content-based volume identity). Needs `launch --features rar` |
 | `7z-solid-single-block` | A default `7zz -mmt4` archive of one LZMA2 block is streamed: killed after the first punched point, the journal, the freed space and the untouched rest are checked, then the same command resumes and every byte is compared |
 | `tar-links-and-stray-part` | A tar hard link made as a copy (`HATCHZIP_NO_HARD_LINKS=1`, the FAT32 and exFAT path) leaves a file already at its `.hatchzip-part` name as it was and stops; replaces an unfinished copy there and makes the link once that file is moved; a `.tar.001` set with an unrelated `.005` is refused untouched, then extracted without it |
 | `rar-extract` | A stored RAR 5 file and a set of 1 MB volumes the helper writes, extracted in place, every volume gone, output identical. Needs `launch --features rar` |
```

**File**: `.claude/skills/verify/bin/hatchzip-ctl` (modified, +7/-0)
```diff
@@ -1652,6 +1652,13 @@ def drive_rar_skip_damaged(r: Run) -> dict:
         run = r.run(f"{label}: resume, the same command", cmd + ["--skip-damaged"], env_extra=batch, expect=(6,))
         r.check(f"{label}: the summary names the damaged file", f"{damaged}: all " in run.stdout + run.stderr, (run.stdout + run.stderr)[-600:])
         results[label] = check_done(label, out, volumes)
+
+    # A set whose file system does not keep file numbers, as FAT and exFAT
+    # do not: the fallback recognizes each volume by its content.
+    volumes, out, cmd = fresh_set("set-without-file-numbers")
+    lost = dict(batch, HATCHZIP_HELD_FILE_NUMBERS="lost")
+    r.run("set without stable file numbers: extract --skip-damaged", cmd + ["--skip-damaged"], env_extra=lost, expect=(6,))
+    results["set-without-file-numbers"] = check_done("set-without-file-numbers", out, volumes)
     return {"batches": batches, "comparison": results}
 
 
```

**File**: `.claude/skills/verify/features/rar-skip-damaged.md` (modified, +2/-0)
```diff
@@ -7,6 +7,7 @@ With `--skip-damaged`, a RAR file whose data UnRAR reports as damaged is saved a
 - `rar-damaged-single` saves the damaged file of a one-volume RAR 5 whole, with its one wrong byte, and extracts the rest.
 - `rar-damaged-stopped` stops a set without the flag, then goes past the damage once the flag is given to the same extraction.
 - `rar-damaged-crash` resumes a set killed after an early journal write, and one killed at the damaged file's own batch before its commit, to the same result.
+- `rar-damaged-fallback` saves the same damaged file when the file system does not keep file numbers (forced with `HATCHZIP_HELD_FILE_NUMBERS=lost`), using volume content instead of file IDs.
 
 ## How to get to it (user POV)
 
@@ -24,6 +25,7 @@ Preconditions:
 - **One volume.** `hatchzip extract sample.rar -o out -y --keep-free 1MB --skip-damaged` exits 6. `out` holds every other file byte for byte, `data/random1.bin.damaged` with exactly the source bytes and the flipped one, and the list naming only that file. The volume and every `.hatchzip*` file are gone.
 - **Stopped, then the flag.** The set, one file to a batch, without the flag exits 1, names the file and offers `--skip-damaged`; nothing of it is on disk. The same command with the flag exits 6 with the same output as above.
 - **Crash.** Fresh sets run with `--skip-damaged` and `HATCHZIP_BATCH_ENTRIES=1`, killed at `after-journal` #1 and at `after-extract` #15 (the damaged file's batch). The journal and the first volume survive; the same command exits 6 with the same output.
+- **No stable file numbers.** Another fresh set runs with `HATCHZIP_BATCH_ENTRIES=1 HATCHZIP_HELD_FILE_NUMBERS=lost --skip-damaged`; it exits 6 and leaves the same output, exercising the content-based volume identity fallback used on FAT, exFAT and network mounts.
 
 ## Gotchas
 
```

**File**: `crates/cli/tests/rar.rs` (modified, +71/-0)
```diff
@@ -1365,6 +1365,77 @@ fn a_volume_replaced_while_the_set_is_opened_is_refused_untouched() {
     assert_eq!(snapshot_dir(tmp.path()), before);
 }
 
+/// On a filesystem that does not keep file numbers (FAT, exFAT, network, or
+/// the debug knob), the same volume copied over the name has another file
+/// ID but the same bytes, so it is still the set's volume.
+#[test]
+fn a_same_byte_replacement_is_not_refused_without_stable_file_numbers() {
+    for lost in ["lost", "unknown"] {
+        let tmp = TempDir::new().unwrap();
+        let archive = copy_set("rar5", tmp.path());
+        let before = snapshot_dir(tmp.path());
+        let out = tmp.path().join("out");
+        let (a, o) = (archive.to_str().unwrap(), out.to_str().unwrap());
+        let args = ["extract", a, "-o", o, "--keep-free", "0", "--yes"];
+        let run = hatchzip(
+            &args,
+            &[
+                ("HATCHZIP_RAR_SWAP", "set.part2.rar"),
+                ("HATCHZIP_HELD_FILE_NUMBERS", lost),
+            ],
+        );
+        assert_ok(&run);
+        assert_ne!(snapshot_dir(tmp.path()), before, "{lost}");
+        assert_tree(&out, &sample());
+        assert_consumed(&archive);
+        assert!(volumes(tmp.path()).is_empty(), "{lost}");
+    }
+}
+
+/// A damaged file is saved and listed with `--skip-damaged` when file
+/// numbers are not kept, as on FAT and exFAT.
+#[test]
+fn a_damaged_file_is_saved_without_stable_file_numbers() {
+    for lost in ["lost", "unknown"] {
+        let build = damaged_set("rar5", "set.part3.rar", "game/c.pak", 500);
+        let tmp = TempDir::new().unwrap();
+        let archive = build(tmp.path());
+        let out = tmp.path().join("out");
+        let run = skip_with(&archive, &out, &[], &[("HATCHZIP_HELD_FILE_NUMBERS", lost)]);
+        assert_skipped(&run, &archive, &out, &sample(), "game/c.pak", None);
+    }
+}
+
+/// A changed end header of a damaged file's volume is still never damage
+/// when file numbers are not kept: the header bytes are compared.
+#[test]
+fn a_changed_end_header_is_never_damage_without_stable_file_numbers() {
+    let tmp = TempDir::new().unwrap();
+    let mut files = Files::new();
+    files.insert("a.bin".into(), noise(3_000, 1));
+    files.insert("b.bin".into(), noise(20_000, 2));
+    let entries: Vec<Entry> = files.iter().map(|(n, d)| entry(n, d.clone())).collect();
+    let archive = write_rar(tmp.path(), Version::Five, &entries, None, Naming::Old);
+    damage_stored(tmp.path(), &files["b.bin"], 10_000);
+    let vol = fs::read(&archive).unwrap();
+    let end = vol.len() - 8;
+    let out = tmp.path().join("out");
+    let knob = format!("set.rar:{}:{end}", vol.len() - 1);
+    let flip = [
+        ("HATCHZIP_BATCH_ENTRIES", "1"),
+        ("HATCHZIP_RAR_FLIP", knob.as_str()),
+        ("HATCHZIP_HELD_FILE_NUMBERS", "lost"),
+    ];
+    let run = skip_with(&archive, &out, &[], &flip);
+    assert_stopped_not_damaged(&run, &archive, &out);
+    assert_ne!(fs::read(&archive).unwrap(), vol, "the knob changed nothing");
+    assert_eq!(
+        fs::read(&archive).unwrap().len(),
+        vol.len(),
+        "the archive was cut"
+    );
+}
+
 /// Commands that only read the archive take it through a link: the name
 /// leads to the file the run holds open, so it is not taken for a volume
 /// that was replaced.
```

**File**: `crates/core/src/archive/rar.rs` (modified, +86/-13)
```diff
@@ -49,6 +49,7 @@ use sha2::{Digest, Sha256};
 use unrar_ng_sys as native;
 
 use super::accounted::Accounted;
+use super::bound_volume::VolumeBinding;
 use super::storage::{Part, Reader, Storage, volume_path};
 use super::{
     Codec, Damaged, Format, Item, Kind, MissingVolume, Opened, PasswordCheck, PasswordNeeded,
@@ -455,9 +456,20 @@ struct Rar {
     others: Vec<(u64, Vec<u8>)>,
     /// See [`Parsed::spans`].
     spans: Vec<Range<u64>>,
-    /// Which file each volume's name named when the archive was opened,
-    /// by file ID and volume: see [`Rar::file_holds`].
-    ids: Vec<Option<(u64, u64)>>,
+    /// Which file each volume's name named when the archive was opened:
+    /// see [`VolumeId`].
+    ids: Vec<Option<VolumeId>>,
+}
+
+/// How a volume is known again during a run. Where the file system keeps
+/// a file's number, by the number and its volume. Elsewhere (FAT, exFAT,
+/// network shares, FUSE, unknown file systems), a number can change between
+/// opens, so the volume is recognized by its first bytes and fingerprints,
+/// as a selected volume is ([`VolumeBinding`]).
+#[derive(Clone)]
+enum VolumeId {
+    Number { file: u64, volume: u64 },
+    Content(Arc<VolumeBinding>),
 }
 
 /// Which file is at `path` now, by file ID and volume. Size and times are
@@ -480,27 +492,86 @@ fn volume_at(storage: &Storage, v: usize) -> Option<(u64, u64)> {
     }
 }
 
-/// [`file_at`] for every volume of the set, refused if the first volume's
+/// Which file volume `v` is, by a number where the file system keeps them
+/// and by its content where it does not.
+fn volume_id(storage: &Storage, v: usize) -> Option<VolumeId> {
+    let keeps = storage.keeps_file_numbers().ok().flatten() == Some(true);
+    if keeps {
+        let (file, volume) = volume_at(storage, v)?;
+        return Some(VolumeId::Number { file, volume });
+    }
+    let file = match storage.held_volume(v) {
+        Some(file) => file.ok()?,
+        None if storage.is_held() => return None,
+        None if v == 0 => storage.first_file().ok()?,
+        None => std::fs::File::open(&storage.parts().get(v)?.path).ok()?,
+    };
+    Some(VolumeId::Content(Arc::new(
+        VolumeBinding::capture(&file).ok()?,
+    )))
+}
+
+/// Whether volume `v` still holds what `id` recorded: the same number and
+/// volume where those are kept, or content that matches the recorded start
+/// where file numbers can change.
+fn volume_matches(storage: &Storage, v: usize, id: &VolumeId) -> bool {
+    match id {
+        VolumeId::Number { file, volume } => volume_at(storage, v) == Some((*file, *volume)),
+        VolumeId::Content(binding) => {
+            let file = match storage.held_volume(v) {
+                Some(file) => file.ok(),
+                None if storage.is_held() => None,
+                None => storage
+                    .parts()
+                    .get(v)
+                    .and_then(|p| std::fs::File::open(&p.path).ok()),
+            };
+            file.is_some_and(|file| binding.matches(&file, u64::MAX).unwrap_or(false))
+        }
+    }
+}
+
+/// [`volume_id`] for every volume of the set, refused if the first volume's
 /// name no longer leads to the file the run holds open. Followed through a
 /// link, which a command that only reads the archive may be given. An
 /// archive handed over open is read by UnRAR through its descriptors, so
 /// its names lead nowhere and are not asked.
-fn volume_ids(storage: &Storage) -> Result<Vec<Option<(u64, u64)>>> {
+fn volume_ids(storage: &Storage) -> Result<Vec<Option<VolumeId>>> {
     let parts = storage.parts();
-    let ids = (0..parts.len()).map(|v| volume_at(storage, v)).collect();
+    let ids: Vec<_> = (0..parts.len()).map(|v| volume_id(storage, v)).collect();
     if storage.is_held() {
         return Ok(ids);
     }
     // A system that can't say which file a handle is says nothing here.
-    if let Ok(held) = storage.first_identity() {
-        let named = std::fs::File::open(&parts[0].path).and_then(|f| platform::file_identity(&f));
-        if !named.is_ok_and(|n| (n.file, n.volume) == (held.file, held.volume)) {
-            bail!(replaced(storage.primary()));
+    let named = std::fs::File::open(&parts[0].path);
+    match ids.first() {
+        Some(Some(VolumeId::Content(binding))) => {
+            if !named.is_ok_and(|f| binding.matches(&f, u64::MAX).unwrap_or(false)) {
+                bail!(replaced(storage.primary()));
+            }
+        }
+        _ => {
+            if let Ok(held) = storage.first_identity() {
+                let named = named.and_then(|f| platform::file_identity(&f));
+                if !named.is_ok_and(|n| (n.file, n.volume) == (held.file, held.volume)) {
+                    bail!(replaced(storage.primary()));
+                }
+            }
         }
     }
     Ok(ids)
 }
 
+/// Whether every volume still has the identity recorded before the set was
+/// read.
+fn volumes_same(storage: &Storage, ids: &[Option<VolumeId
```

**File**: `crates/core/src/archive/storage.rs` (modified, +7/-0)
```diff
@@ -1080,6 +1080,13 @@ impl Storage {
         platform::file_identity(&self.first())
     }
 
+    /// A second handle on the first volume, for reading its start through
+    /// the same file the run holds.
+    #[cfg(feature = "rar")]
+    pub(super) fn first_file(&self) -> io::Result<File> {
+        self.first().try_clone()
+    }
+
     /// Whether `len` bytes at `at` read the same through the system's cache
     /// as past it, and every read meant to go past it did. A decoder that
     /// opens the volumes itself, as UnRAR does, reads through the cache, so
```

**File**: `docs/formats.md` (modified, +1/-1)
```diff
@@ -59,7 +59,7 @@ What `--skip-damaged` does for each format ([How it works](how-it-works.md#damag
 | 7z blocks in Zstandard, Brotli or LZ4 | Never taken for damaged | The run stops at the block, as without the flag, for the same reason as the ZIP methods above |
 | tar | Accepted, never acts | A tar has no checksums for file data, so damage in it is not detected, with or without the flag: the file is extracted as stored. A damaged header or a tar cut short is refused when it is opened |
 | `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst` | Refused | The stream is checked whole before anything is extracted, so damage stops the run with the archive untouched. What follows damage in one stream cannot be decoded, and its entries cannot even be listed |
-| RAR 5 and RAR 4, not solid, single files and volume sets | Supported, each file on its own | UnRAR decodes and checks each file itself. Only its error for damaged data (`ERAR_BAD_DATA`) while decoding the file counts as damage, and only once HatchZip has read every byte of the file's pieces from its volumes itself and parsed the headers UnRAR reads to find the file and its continuations, field for field the same as when the archive was checked: UnRAR reports a read the system failed, and a continuation header it could not find or that now says something else, with the same code, so a volume that is gone, shorter, fails a read or no longer holds those headers stops the run as before, as does any other error. A file any of whose headers records no CRC-32 (a RAR 5 file with a BLAKE2 hash, `rar -htb`, or none) is never taken for damaged, and neither is a file that UnRAR ends shorter than its recorded size without an error: UnRAR checks no checksum it does not have. Saved: the bytes UnRAR handed out before it reported the damage. It checks a file's checksum once the file is decoded, so a file that only fails its checksum is saved whole, with some bytes wrong. Every other file is extracted whole, and every volume is freed and removed as usual, also those of a damaged file that spans several |
+| RAR 5 and RAR 4, not solid, single files and volume sets | Supported, each file on its own | UnRAR decodes and checks each file itself. Only its error for damaged data (`ERAR_BAD_DATA`) while decoding the file counts as damage, and only once HatchZip has read every byte of the file's pieces from its volumes itself and parsed the headers UnRAR reads to find the file and its continuations, field for field the same as when the archive was checked: UnRAR reports a read the system failed, and a continuation header it could not find or that now says something else, with the same code, so a volume that is gone, shorter, fails a read or no longer holds those headers stops the run as before, as does any other error. Where the file system does not keep file numbers (FAT, exFAT, network shares, FUSE), each volume is recognized by its first bytes and fingerprints up to 64 KiB instead of its file ID. A file any of whose headers records no CRC-32 (a RAR 5 file with a BLAKE2 hash, `rar -htb`, or none) is never taken for damaged, and neither is a file that UnRAR ends shorter than its recorded size without an error: UnRAR checks no checksum it does not have. Saved: the bytes UnRAR handed out before it reported the damage. It checks a file's checksum once the file is decoded, so a file that only fails its checksum is saved whole, with some bytes wrong. Every other file is extracted whole, and every volume is freed and removed as usual, also those of a damaged file that spans several |
 | RAR 5 with encrypted files (`rar -p`, `rar -hp`) | Supported, as above | RAR 5 keeps a check value for the password with each encrypted file, which UnRAR compares before it decodes the file, so data that fails with a proven password is damage. A wrong password is refused as before, with nothing changed. An archive with an encrypted file that has no check value is refused |
 | RAR 4 with encrypted files | Refused | RAR 4 records no check value for the password, so in an encrypted file a wrong password fails exactly as damage does |
 | Solid RAR | Refused | Each file is decoded together with the files before it, so there is no file after a damaged one to go on to. A solid RAR is extracted only with `--keep-archive` in any case |
```

**File**: `docs/how-it-works.md` (modified, +1/-1)
```diff
@@ -471,7 +471,7 @@ Once the journal is removed at the end, nothing would record an entry of which n
 
 `session::check_skip_damaged` refuses, before anything changes: a compressed tar, which is checked whole before anything is extracted, so damage in it stops the run with the archive untouched and there is never an entry to save; what the format refuses itself (`Format::skip_refusal`), which for RAR is a solid archive and one with encrypted files whose password the headers do not prove for each file, as in every encrypted RAR 4; an archive with encrypted entries, unless its headers prove the password for every one of them (`PasswordCheck::Headers`, encrypted RAR 5); and an extraction that replaces existing files, where a replaced file would be deleted with only a damaged one in its place. On the command line, `--skip-damaged` cannot be given together with `--replace`, `--skip-existing` or `--keep-both` at all. The journal refuses an extraction that replaces files, or whose volumes are in several folders, when it is loaded and when the flag is recorded.
 
-RAR damage comes from UnRAR, which decodes each file and checks its checksum itself. Its `ERAR_BAD_DATA` from decoding the file (`RAR_TEST`) reaches the sink as `archive::UnitDamaged`, which `read_fault` takes for `Fault::UnitChecksum`: what UnRAR handed out before that is saved, and the unit, one file, ends there. The same code from a header UnRAR could not read on the way to the file is an ordinary error, as is every other UnRAR error, a volume it could not open among them. UnRAR built as a library is silent, so a read the system fails inside a file's data does not come back as `ERAR_EREAD`: UnRAR ignores it, the data ends there, and the file fails its checksum with `ERAR_BAD_DATA`. Its reads are not counted in `Reads::gaps` either. So before `ERAR_BAD_DATA` is taken for damage, HatchZip opens every volume the file spans and reads all of the file's pieces itself (`volumes_hold`); a volume that is gone, is not a file, is shorter, or fails a read turns it into an ordinary error that stops the run with nothing cut. The second decoding that confirms the damage opens the set again and decodes the file from its header. UnRAR opens the volumes by name and reads them through the system's cache, so `Reads::from_disk` does not reach its reads: before that second decoding, every piece of the file is read once through the cache and once past it (`Storage::cache_agrees`). Where the two differ, or a read cannot go past the cache, the pass is counted in `Reads::cache_answered` and proves nothing. The headers HatchZip parses again for the check read past the cache themselves. Since UnRAR finds the volumes by name, each name must still name the file it named when the set was opened. Those identities are taken before any header is read, the first volume's from the handle the run holds, and the open is refused with nothing changed if any of them differs once UnRAR has checked the set. A tar is accepted, but it has no checksums, so nothing in it is ever found damaged. [The format notes](formats.md#damaged-entries) have the table.
+RAR damage comes from UnRAR, which decodes each file and checks its checksum itself. Its `ERAR_BAD_DATA` from decoding the file (`RAR_TEST`) reaches the sink as `archive::UnitDamaged`, which `read_fault` takes for `Fault::UnitChecksum`: what UnRAR handed out before that is saved, and the unit, one file, ends there. The same code from a header UnRAR could not read on the way to the file is an ordinary error, as is every other UnRAR error, a volume it could not open among them. UnRAR built as a library is silent, so a read the system fails inside a file's data does not come back as `ERAR_EREAD`: UnRAR ignores it, the data ends there, and the file fails its checksum with `ERAR_BAD_DATA`. Its reads are not counted in `Reads::gaps` either. So before `ERAR_BAD_DATA` is taken for damage, HatchZip opens every volume the file spans and reads all of the file's pieces itself (`volumes_hold`); a volume that is gone, is not a file, is shorter, or fails a read turns it into an ordinary error that stops the run with nothing cut. The second decoding that confirms the damage opens the set again and decodes the file from its header. UnRAR opens the volumes by name and reads them through the system's cache, so `Reads::from_disk` does not reach its reads: before that second decoding, every piece of the file is read once through the cache and once past it (`Storage::cache_agrees`). Where the two differ, or a read cannot go past the cache, the pass is counted in `Reads::cache_answered` and proves nothing. The headers HatchZip parses again for the check read past the cache themselves. Since UnRAR finds the volumes by name, each name must still name the file it named when the set was opened. Those identities are taken before any header is read, the first volume's from the handle the run holds, and the open is refused with nothing changed if any of them differs once UnRA
```

#### Recent Merged Pull Requests:
- **PR #859** (2026-12-24): feat(salvage): recover bzip2 ZIP entries (@utkarsh777-wins)
- **PR #856** (2026-12-24): test(fuzz): cover every archive format, split sets and the records a run reads (@xevrion)
- **PR #854** (2026-12-24): fix(core): give back the blocks APFS keeps past a finished file (@xevrion)
- **PR #853** (2026-12-24): fix(ar): skip a symbol table with a BSD long name (@xfurqan0)
- **PR #852** (2026-12-24): fix(pack): flush the drive once before counting shared data (@xevrion)
- **PR #850** (2026-12-24): docs: get the changelog and docs ready for 0.2.1 (@xevrion)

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

## X. pack): flush the drive once before counting shared data

**RULE**:
When implementing operations in `crates/cli/tests/pack_remove.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0670cf03`: pack): flush the drive once before counting shared data. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/cli/tests/pack_remove.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// On APFS, btrfs and XFS, asking what a copy or a snapshot shares flushes a
/// file that is not on disk yet. The plan flushes the whole file system
/// first, once however many files there are, and nowhere else at all.
#[test]
fn the_plan_flushes_once_and_only_where_asking_needs_it() {
    let t = tree();
    let log = t.tmp.path().join("steps.log");
    let run = pack(&t, &["--check"], &[("HATCHZIP_STEP_LOG", s(&log))]);
    assert_ok(&run);
    // Without a step to note there is no file.
    let text = fs::read_to_string(&log).unwrap_or_default();
    let flushes = text.lines().filter(|l| l.starts_with("flush-to-ask "));
    let flushes = flushes.count();
    match std::env::consts::OS {
        "macos" => assert_eq!(flushes, 1, "{text}"),
        // `TMPDIR` can be on btrfs or XFS; set, this says that it is.
        "linux" if std::env::var_os("HATCHZIP_EXPECT_REFLINK").is_some() => {
            assert_eq!(flushes, 1, "{text}")
        }
        "linux" => assert!(flushes <= 1, "{text}"),
        _ => assert_eq!(flushes, 0, "{text}"),
    }
    assert_eq!(manifest(&t.src), t.before);
}

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0670cf03` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
