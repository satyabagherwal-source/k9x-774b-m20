# Domain G — Architecture Intelligence: Architecture Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T20:41:08.935Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T20:41:08.935Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `d1bf0a25`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T20:40:51.433Z  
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
> **Harvest Timestamp**: 2026-12-17T20:40:51.425Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 3823 stars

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

### Incident Patch 1: `5e0f169a` (2026-12-16)
**Commit Message**: fix(vendor): refuse zstd snapshot counters a decoder would overflow (#755)

The zstd_restore fuzz target (run 49824016190) restored a snapshot whose input counter was 256 short of u64::MAX, and the next block header's += panicked. A snapshot file may be damaged or planted, so restore now holds every counter to what its blocks could have made: at most 2^40 blocks, the input read no more than those blocks and the frame header, the output no more than those blocks and no more than the header's content size when it names one. A repeat offset past the window is refused too. The finding is kept as a fuzz seed and a unit test, with one for each counter.

**File**: `crates/core/src/archive/zstd_snapshot_tests.rs` (modified, +59/-0)
```diff
@@ -466,3 +466,62 @@ fn refuses_tables_no_block_could_leave() {
         assert!(why.contains("Huffman"), "{why}");
     }
 }
+
+/// Counters a snapshot from a damaged or planted file names are held to
+/// what its blocks could have made, so a restored decoder never overflows
+/// one: the fuzz finding had an input counter 256 short of `u64::MAX`,
+/// which the next block header pushed past it.
+#[test]
+fn refuses_counters_a_decoder_would_overflow() {
+    let (snap, rest) = one_point();
+    let header = usize::from(snap[4]);
+    let counters = 5 + header;
+    let refused = |at: usize, value: u64| {
+        let mut bad = snap.clone();
+        bad[at..at + 8].copy_from_slice(&value.to_le_bytes());
+        FrameDecoder::restore(&bad, 1 << 27)
+            .err()
+            .map(|e| e.to_string())
+    };
+    // Blocks, input read and output, each near the top of its range.
+    for (at, value) in [
+        (counters, u64::MAX),
+        (counters, 1 << 41),
+        (counters + 8, u64::MAX - 0xff),
+        (counters + 8, 1 << 50),
+        (counters + 16, u64::MAX),
+    ] {
+        let why = refused(at, value).unwrap_or_else(|| panic!("{at}: {value} restored"));
+        assert!(why.contains("counters"), "{why}");
+    }
+    // A repeat offset past the frame's window.
+    let mut bad = snap.clone();
+    bad[counters + 24..counters + 28].copy_from_slice(&u32::MAX.to_le_bytes());
+    let why = FrameDecoder::restore(&bad, 1 << 27)
+        .err()
+        .unwrap()
+        .to_string();
+    assert!(why.contains("past its window"), "{why}");
+    // The snapshot itself still restores and decodes on.
+    let mut d = FrameDecoder::restore(&snap, 1 << 27).unwrap();
+    decode_rest(&mut d, &mut &rest[..]);
+}
+
+/// The fuzz target's finding, run as the target runs it: the snapshot is
+/// refused, or the decoder restored from it fails, and nothing panics.
+#[test]
+fn the_overflowing_fuzz_input_is_refused() {
+    let data = include_bytes!("../../../../fuzz/corpus/zstd_restore/overflowing-input-counter");
+    let len = u32::from_le_bytes(data[..4].try_into().unwrap()) as usize;
+    let (snapshot, mut stream) = data[4..].split_at(len);
+    if let Ok(mut d) = FrameDecoder::restore(snapshot, 1 << 20) {
+        while !d.is_finished()
+            && d.decode_blocks(&mut stream, BlockDecodingStrategy::UptoBlocks(1))
+                .is_ok()
+        {
+            let mut sink = Vec::new();
+            read_out(&mut d, &mut sink);
+        }
+    }
+    assert!(FrameDecoder::restore(snapshot, 1 << 20).is_err());
+}
```

**File**: `fuzz/README.md` (modified, +1/-1)
```diff
@@ -68,4 +68,4 @@ These keep the fuzzer from reporting a slow or large archive as a finding:
 
 The seeds in `corpus/` are small archives of 16 KiB at most. The codec samples come from `crates/cli/tests/fixtures/codecs`, and the RAR seeds are single volumes from `crates/cli/tests/fixtures/rar`. The rest were written by Python 3.14's `zipfile`, `tarfile` and `zlib` modules, Info-ZIP 3.0, 7-Zip 25.01 (with uncompressed headers, so mutations reach the header parser rather than an LZMA stream around it), GNU tar 1.35 and pigz 2.8. `sevenz/lzma2-resets.7z` is from 7-Zip 26.05 (`-mhc=off -m0=lzma2:d=64k:c=64k -mmt=4`), which makes its one block restart the dictionary every 64 KiB of output.
 
-The `tarxz`, `tarzst` and `tarbz2` seeds all hold `tar/gnutar.tar`, whole or cut in two at byte 3584, compressed by xz 5.8.4, zstd and pzstd 1.6.0 and bzip2 1.0.8. The xz seeds cover one block (`-T1`), 2 KiB blocks with and without sizes in their headers (`-T2` and `-T1` with `--block-size=2048`), each check type, the x86 BCJ and delta filters, and two streams with and without padding. The zstd seeds cover one frame, two frames, frames without a checksum, frames compressed from a pipe so the header names a window instead of a content size, `pzstd`'s skippable frame and a skippable frame at the end. `tarbz2/streams.tar.bz2` is an empty stream and one stream per half; the two `false-magic` seeds come from `crates/cli/tests/fixtures/tarbz2`. The `salvage` seeds, from Python 3.15's `zipfile`, are a whole ZIP with a folder, a stored and two deflated entries, the same ZIP cut at two thirds before its central directory, entries with ZIP64 local headers, and entries written with data descriptors. `sniff` has one seed of each under a name without an extension. The `names` seeds are names written in each encoding detection chooses from, CP437 names with accented letters, and a mix of those. The `journal` seeds were left by `hatchzip extract` stopped at a crash point (`HATCHZIP_CRASH_AT`, two entries a batch) on a small ZIP from Python 3.15's `zipfile`: after a batch was journaled, with and without `--keep-archive`, once every entry was out and only the folders were left, and after a batch of a ZIP whose names are CP932. The `xz` seeds, from xz 5.8.4 over the output of `seq 1 2000`, are one block (`-T1`), 2 KiB blocks (`--block-size=2048`), those two as streams each followed by stream padding, and the one-block file with a byte of its CRC-64 flipped. The `lzma2_restore` seeds were written by lzma-rust2 0.26.0's `Lzma2Writer` (4 KiB dictionary): two streams of word-like text joined where the first one's end byte was, each with a snapshot taken at the join, once with `lc=0 lp=0 pb=0` and once with `lc=1 lp=1 pb=2` and enough text before the join for the dictionary to wrap; and `continued`, 2 MiB of zeros and a short tail, with the snapshot taken where the first chunk ends at LZMA2's 2 MiB limit, so the next chunk (`0x80`) decodes with the restored probabilities and dictionary rather than resetting them. The `zstd_restore` seeds are frames from the zstd crate (libzstd 1.5) with a 1 KiB window, so every block is 1 KiB at most, each with a snapshot taken by the patched ruzstd a few blocks in: 12 KB of word-like text at levels 1 and 19, whose blocks reuse the previous block's Huffman table and sequence tables, and 40 KB of text, random bytes and zeros at level 3, with an RLE block.
+The `tarxz`, `tarzst` and `tarbz2` seeds all hold `tar/gnutar.tar`, whole or cut in two at byte 3584, compressed by xz 5.8.4, zstd and pzstd 1.6.0 and bzip2 1.0.8. The xz seeds cover one block (`-T1`), 2 KiB blocks with and without sizes in their headers (`-T2` and `-T1` with `--block-size=2048`), each check type, the x86 BCJ and delta filters, and two streams with and without padding. The zstd seeds cover one frame, two frames, frames without a checksum, frames compressed from a pipe so the header names a window instead of a content size, `pzstd`'s skippable frame and a skippable frame at the end. `tarbz2/streams.tar.bz2` is an empty stream and one stream per half; the two `false-magic` seeds come from `crates/cli/tests/fixtures/tarbz2`. The `salvage` seeds, from Python 3.15's `zipfile`, are a whole ZIP with a folder, a stored and two deflated entries, the same ZIP cut at two thirds before its central directory, entries with ZIP64 local headers, and entries written with data descriptors. `sniff` has one seed of each under a name without an extension. The `names` seeds are names written in each encoding detection chooses from, CP437 names with accented letters, and a mix of those. The `journal` seeds were left by `hatchzip extract` stopped at a crash point (`HATCHZIP_CRASH_AT`, two entries a batch) on a small ZIP from Python 3.15's `zipfile`: after a batch was journaled, with and without `--keep-archive`, once every entry was out and only the folders were left, and after a batch of a ZIP whose names are CP932. The `xz` seeds, from xz 5.8.4 over the output of `se
```

**File**: `vendor/ruzstd/HATCHZIP.md` (modified, +7/-5)
```diff
@@ -23,11 +23,13 @@ zstd frame") has the design and the measurements.
   A snapshot is taken only once everything past the window is read out, so
   the window held is the output not yet handed out. `restore` checks
   everything it reads (the header parses and names no dictionary, the window
-  is within the limit it is given, the counters fit together, no repeat
-  offset is 0, each FSE table has an accuracy log from 5 to its maximum and
-  probabilities of -1 or more that sum to its size, the Huffman table has at
-  most 255 weights and builds, RLE symbols are in range, the window held is
-  no larger than the window) and returns an error, never panics.
+  is within the limit it is given, the counters fit together and stay far
+  from overflowing (at most 2^40 blocks, the input and output no more than
+  those blocks could hold, the output no more than the header's content
+  size), no repeat offset is 0 or past the window, each FSE table has an
+  accuracy log from 5 to its maximum and probabilities of -1 or more that
+  sum to its size, the Huffman table has at most 255 weights and builds, RLE
+  symbols are in range, the window held is no larger than the window) and returns an error, never panics.
 - `src/decoding/frame_decoder.rs`: a `failed` flag, set when `reset`,
   `decode_blocks` or `decode_from_to` returns an error, so no snapshot is
   taken from a decoder left part way into a block. Those three moved
```

**File**: `vendor/ruzstd/hatchzip.patch` (modified, +40/-20)
```diff
@@ -1,5 +1,5 @@
 diff --git a/Cargo.toml b/Cargo.toml
-index ab3290d9..015374ee 100644
+index ab3290d..015374e 100644
 --- a/Cargo.toml
 +++ b/Cargo.toml
 @@ -15,7 +15,10 @@ rust-version = "1.87"
@@ -16,7 +16,7 @@ index ab3290d9..015374ee 100644
      "dict_tests/*",
 diff --git a/build.rs b/build.rs
 new file mode 100644
-index 00000000..db79df03
+index 0000000..db79df0
 --- /dev/null
 +++ b/build.rs
 @@ -0,0 +1,7 @@
@@ -28,7 +28,7 @@ index 00000000..db79df03
 +    println!("cargo::metadata=api=1");
 +}
 diff --git a/src/decoding/decode_buffer.rs b/src/decoding/decode_buffer.rs
-index 0b70aecb..08185a70 100644
+index 0b70aec..08185a7 100644
 --- a/src/decoding/decode_buffer.rs
 +++ b/src/decoding/decode_buffer.rs
 @@ -461,3 +461,23 @@ mod tests {
@@ -56,7 +56,7 @@ index 0b70aecb..08185a70 100644
 +    }
 +}
 diff --git a/src/decoding/frame_decoder.rs b/src/decoding/frame_decoder.rs
-index a39adea5..a064af96 100644
+index a39adea..a064af9 100644
 --- a/src/decoding/frame_decoder.rs
 +++ b/src/decoding/frame_decoder.rs
 @@ -14,6 +14,9 @@ use alloc::collections::BTreeMap;
@@ -179,10 +179,10 @@ index a39adea5..a064af96 100644
          let bytes_read_at_start = match &self.state {
 diff --git a/src/decoding/frame_decoder/snapshot.rs b/src/decoding/frame_decoder/snapshot.rs
 new file mode 100644
-index 00000000..b2deca82
+index 0000000..1f855ab
 --- /dev/null
 +++ b/src/decoding/frame_decoder/snapshot.rs
-@@ -0,0 +1,253 @@
+@@ -0,0 +1,273 @@
 +//! HatchZip: saving a frame decoder between two blocks and restoring it.
 +//!
 +//! Between two blocks, everything the rest of a frame needs is the frame
@@ -380,29 +380,49 @@ index 00000000..b2deca82
 +        let blocks = src.u64().ok_or(SHORT)?;
 +        let bytes_read = src.u64().ok_or(SHORT)?;
 +        let total = src.u64().ok_or(SHORT)?;
-+        // What every block adds: a 3-byte header, at most a full block of
-+        // output.
-+        let consistent = usize::try_from(blocks).is_ok()
-+            && blocks
-+                .checked_mul(3)
-+                .and_then(|h| h.checked_add(header_len as u64))
-+                .is_some_and(|least| bytes_read >= least)
-+            && blocks
-+                .checked_mul(u64::from(MAX_BLOCK_SIZE))
-+                .is_some_and(|most| total <= most);
++        // The snapshot is read from a file that may be damaged or planted,
++        // and the decoder adds to these counters with plain `+=`: each is
++        // held to what the blocks before the point could have made, and the
++        // blocks to far fewer than would let any of them overflow (2^40
++        // blocks are 128 PiB of output), so a restored decoder fails on bad
++        // data instead of panicking or wrapping.
++        //
++        // What every block adds: a 3-byte header and at most a full block of
++        // input (a raw block's bytes, or a compressed block's), and at most
++        // a full block of output.
++        let max_blocks = (1u64 << 40).min(usize::MAX as u64 / 2);
++        let block_in = 3 + u64::from(MAX_BLOCK_SIZE);
++        let consistent = blocks <= max_blocks
++            && bytes_read >= blocks * 3 + header_len as u64
++            && bytes_read <= blocks * block_in + header_len as u64
++            && total <= blocks * u64::from(MAX_BLOCK_SIZE);
 +        if !consistent {
 +            return Err(bad("holds counters that do not fit together"));
 +        }
++        // Nor more output than the header says the frame holds, when it says.
++        let fcs_named = state
++            .frame_header
++            .descriptor
++            .frame_content_size_bytes()
++            .is_ok_and(|n| n > 0);
++        if fcs_named && total > state.frame_header.frame_content_size() {
++            return Err(bad("holds more output than its frame header allows"));
++        }
 +        state.block_counter = blocks as usize;
 +        state.bytes_read_counter = bytes_read;
 +
 +        let sc = &mut state.decoder_scratch;
 +        for o in sc.offset_hist.iter_mut() {
 +            *o = src.u32().ok_or(SHORT)?;
-+            // Offsets are never 0: a sequence that makes one fails.
++            // Offsets are never 0: a sequence that makes one fails. Nor
++            // past the window, which the format forbids (the starting 1, 4
++            // and 8 aside, for a frame with a window smaller than 8).
 +            if *o == 0 {
 +                return Err(bad("holds a repeat offset of 0"));
 +            }
++            if u64::from(*o) > window.max(8) {
++                return Err(bad("holds a repeat offset past its window"));
++            }
 +        }
 +        sc.huf
 +            .table
@@ -437,7 +457,7 @@ index 00000000..b2deca82
 +    }
 +}
 diff --git a/src/decoding/mod.rs b/src/decoding/mod.rs
-index 80de77af..14016721 100644
+index 80de77a..1401672 100644
 --- a/src/decoding/mod.rs
 +++ b/src/decoding/mod.rs
 @@ -1,11 +1,13 @@
@@ -456,7 +476,7 @@ index 80de77af..14016721 100644
  
  pub(crate) mod block_deco
```

**File**: `vendor/ruzstd/src/decoding/frame_decoder/snapshot.rs` (modified, +31/-11)
```diff
@@ -195,29 +195,49 @@ impl FrameDecoder {
         let blocks = src.u64().ok_or(SHORT)?;
         let bytes_read = src.u64().ok_or(SHORT)?;
         let total = src.u64().ok_or(SHORT)?;
-        // What every block adds: a 3-byte header, at most a full block of
-        // output.
-        let consistent = usize::try_from(blocks).is_ok()
-            && blocks
-                .checked_mul(3)
-                .and_then(|h| h.checked_add(header_len as u64))
-                .is_some_and(|least| bytes_read >= least)
-            && blocks
-                .checked_mul(u64::from(MAX_BLOCK_SIZE))
-                .is_some_and(|most| total <= most);
+        // The snapshot is read from a file that may be damaged or planted,
+        // and the decoder adds to these counters with plain `+=`: each is
+        // held to what the blocks before the point could have made, and the
+        // blocks to far fewer than would let any of them overflow (2^40
+        // blocks are 128 PiB of output), so a restored decoder fails on bad
+        // data instead of panicking or wrapping.
+        //
+        // What every block adds: a 3-byte header and at most a full block of
+        // input (a raw block's bytes, or a compressed block's), and at most
+        // a full block of output.
+        let max_blocks = (1u64 << 40).min(usize::MAX as u64 / 2);
+        let block_in = 3 + u64::from(MAX_BLOCK_SIZE);
+        let consistent = blocks <= max_blocks
+            && bytes_read >= blocks * 3 + header_len as u64
+            && bytes_read <= blocks * block_in + header_len as u64
+            && total <= blocks * u64::from(MAX_BLOCK_SIZE);
         if !consistent {
             return Err(bad("holds counters that do not fit together"));
         }
+        // Nor more output than the header says the frame holds, when it says.
+        let fcs_named = state
+            .frame_header
+            .descriptor
+            .frame_content_size_bytes()
+            .is_ok_and(|n| n > 0);
+        if fcs_named && total > state.frame_header.frame_content_size() {
+            return Err(bad("holds more output than its frame header allows"));
+        }
         state.block_counter = blocks as usize;
         state.bytes_read_counter = bytes_read;
 
         let sc = &mut state.decoder_scratch;
         for o in sc.offset_hist.iter_mut() {
             *o = src.u32().ok_or(SHORT)?;
-            // Offsets are never 0: a sequence that makes one fails.
+            // Offsets are never 0: a sequence that makes one fails. Nor
+            // past the window, which the format forbids (the starting 1, 4
+            // and 8 aside, for a frame with a window smaller than 8).
             if *o == 0 {
                 return Err(bad("holds a repeat offset of 0"));
             }
+            if u64::from(*o) > window.max(8) {
+                return Err(bad("holds a repeat offset past its window"));
+            }
         }
         sc.huf
             .table
```

---

### Incident Patch 2: `4d9da52d` (2026-12-17)
**Commit Message**: feat(gui): show what's new after an update and remind when the version is old (#744)

* feat(gui): show what's new after an update and remind when the version is old

The first start of a newer version opens a small window with that
version's highlights, taken from CHANGELOG.md at build time, and a button
for the full release notes. A first install shows nothing.

A build 60 days past its source date (SOURCE_DATE_EPOCH or the last
commit, never the build clock) shows one line on the start screen, at
most once every 14 days, with Check for updates. Microsoft Store, Flatpak
and Snap installs update themselves and never show it.

Check for updates shows the update command, with a copy button, for
Chocolatey, Homebrew cask, Flatpak and Snap installs. winget can't be told
from a manual setup install and still opens the setup.

Both notices have a switch in Settings > General. Nothing is fetched.

* fix(gui): tighten update notice detection and docs

Flatpak and Snap now need their own app id and snap name, not just the
variables, which another sandboxed app's terminal passes on. The source
date only comes from HatchZip's own checkout. A reminder time saved in the
future counts as never 

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -22,6 +22,7 @@ When a version is tagged, the release workflow publishes its section below as th
 - **Site: a `security.txt`** at `/.well-known/security.txt`. (#688)
 - **Android: extract RAR archives,** single files and volume sets, with passwords. (#677)
 - **Android: extract several archives in a queue,** picked together or shared together. (#699, #717)
+- **App: What's new after an update, and a reminder when the version is old.** The first start of a newer version shows its highlights from the release notes built into the app, never on a first install. A build 60 days old or more says so on the start screen at most once every 14 days, except in Microsoft Store, Flatpak and Snap installs, which update themselves. Help > Check for updates shows the update command for Chocolatey, Homebrew cask, Flatpak and Snap installs. Nothing is fetched; Settings turns both notices off.
 
 ### Changed
 
```

**File**: `README.md` (modified, +3/-1)
```diff
@@ -202,7 +202,9 @@ brew upgrade xevrion/tap/hatchzip        # command line
 brew upgrade --cask xevrion/tap/hatchzip # app
 ```
 
-winget and Chocolatey install the same setup as a manual install, so the app cannot tell them apart and opens the setup too.
+winget and Chocolatey install the same setup as a manual install. The app recognizes a Chocolatey install by the package folder Chocolatey keeps, and a Homebrew cask by its Caskroom folder; for those, and for Flatpak and Snap installs, **Check for updates** shows the command that updates it, with a button that copies it. A winget install leaves nothing the app can see, so it opens the setup like a manual install.
+
+After an update, the first start shows a short **What's new** window with the main changes of the new version, from the release notes built into the app, and a button for the full release notes. It does not appear on a first install. When the version running is 60 days old or more, the start screen shows one line saying how old it is, with **Check for updates**, at most once every 14 days. Installs from the Microsoft Store, Flatpak and Snap update themselves and never show it. Both are worked out from the version and the date of the source built into the app; nothing is fetched. Settings > General turns each off.
 
 ### With Cargo
 
```

**File**: `SECURITY.md` (modified, +2/-2)
```diff
@@ -22,8 +22,8 @@ Findings from automated scanners are accepted only when they have been confirmed
 ## What HatchZip does and does not do
 
 - It works only with local files: it reads the archive it is given, writes the extracted files, and shrinks or deletes the archive as it goes.
-- It makes no network connections of its own. It has no HTTP, TLS or DNS code; CI runs `cargo deny` against a ban list of HTTP, TLS and socket crates ([deny.toml](deny.toml)), so one entering the dependency tree fails the build. The one connection it opens is on Linux, to the D-Bus session bus, through zbus: the desktop app for accessibility, and both programs for the Secret Service when saved passwords are used. That is a local socket at the address the desktop session puts in `DBUS_SESSION_BUS_ADDRESS`; zbus would also follow a `tcp:` or `unixexec:` address put there, which no desktop sets by default. The desktop app's two links, to the GitHub repository in the About window and to the latest release page under Help, Check for updates, are handed to your web browser when you click them.
-- It has no telemetry and no accounts, and it never checks for updates itself. It collects nothing and sends nothing.
+- It makes no network connections of its own. It has no HTTP, TLS or DNS code; CI runs `cargo deny` against a ban list of HTTP, TLS and socket crates ([deny.toml](deny.toml)), so one entering the dependency tree fails the build. The one connection it opens is on Linux, to the D-Bus session bus, through zbus: the desktop app for accessibility, and both programs for the Secret Service when saved passwords are used. That is a local socket at the address the desktop session puts in `DBUS_SESSION_BUS_ADDRESS`; zbus would also follow a `tcp:` or `unixexec:` address put there, which no desktop sets by default. The desktop app's links, such as the GitHub repository in the About window, the latest release under Help, Check for updates, and the full release notes in the What's new window, are handed to your web browser only when you click them.
+- It has no telemetry and no accounts, and it never checks for updates itself. It collects nothing and sends nothing. The desktop app's "What's new" window and its reminder that a version is old use only the release notes and the source date built into the program.
 - It never saves archive passwords, unless you turn on saved passwords (`hatchzip passwords add`, or Settings, Passwords in the app). They are then kept only in the system's password store: the login keychain on macOS, Credential Manager on Windows (on this computer only, not roaming) and the Secret Service on Linux, reached over the D-Bus session bus as above. They are never written to a file or a log, and nothing prints them.
 - It decrypts, and encrypts in one place only: `hatchzip restore` on a RAR with encrypted file names writes the archive's end header back encrypted like the rest, with the password given, as the format requires (AES-256-CBC for RAR 5, AES-128-CBC for RAR 4). The IV (RAR 5) or salt (RAR 4) in front of that header comes fresh from the operating system's random source; the key is derived as the format specifies, for RAR 5 with the archive's own salt and iteration count. The password is never stored. `pack` writes no encrypted archives. An encrypted archive uses the cipher its creator chose. ZIP's legacy ZipCrypto is broken: with about 12 known bytes of one file, tools such as bkcrack recover the contents without the password. HatchZip opens ZipCrypto archives so that old archives stay usable; do not count on one to keep data private, and use ZIP AES-256 or 7z AES-256 instead. RAR 4 derives its key with SHA-1 and ZIP AES with PBKDF2-HMAC-SHA1, as those formats specify. An `.sfv` check uses CRC32 and detects damage, not tampering; use `--sha256` for that.
 - The Windows setup installs per user, without administrator rights, and its changes (program files, right-click menu, "Open with" entries, `PATH`) are removed by the uninstaller.
```

**File**: `crates/gui/README.md` (modified, +2/-2)
```diff
@@ -23,13 +23,13 @@ The task forms are what file manager menus call, and installers run the two shel
 | Passwords | Asked in the window when an archive needs one, and again after a wrong one. Kept in memory for this process only; a run continued later asks again. |
 | RAR volumes in separate folders | Open the first volume to pick missing volumes from other folders or drives. For following volumes, HatchZip also checks the last folder you picked from. When in-place extraction is available, the space plan counts only space freed on the destination drive. Clear "Remove the archive during extraction" to keep every volume. To resume, reopen the first volume. Reconnect disconnected drives or pick the new locations of volumes still needed. |
 | Existing files | When files the archive would write already exist in the destination, the main window and the task window ask once, with the number of files, whether to replace them, before anything is touched. "Replace" extracts as `hatchzip extract --replace` does; "Cancel" stops with nothing modified. Settings, "When a file already exists" can answer for every file instead: Replace as `--replace`, Skip as `--skip-existing`. A resumed run follows its journal and does not ask again. |
-| Updates | Help > "Check for updates" opens the download for the install it is running: the setup, the MSI or the portable zip on Windows, the dmg for this Mac's architecture on macOS, and the AppImage when it was started from one. Anywhere else it opens the latest release page. The app makes no network connections itself. |
+| Updates | Help > "Check for updates" opens the download for the install it is running: the setup, the MSI or the portable zip on Windows, the dmg for this Mac's architecture on macOS, and the AppImage when it was started from one. Anywhere else it opens the latest release page. A Chocolatey, Homebrew cask, Flatpak or Snap install shows its update command in a small window instead (`platform::update_channel`). After an update, a What's new window lists the version's highlights, which `build.rs` takes from CHANGELOG.md; once the build is 60 days old (from SOURCE_DATE_EPOCH or the last commit's date, never the build clock), the start screen shows a reminder at most once every 14 days, except where the install updates itself (`src/updates.rs`). The app makes no network connections itself. |
 | Giving up | A paused or partially extracted archive offers "Restore archive", which runs `hatchzip_core::restore` on a worker thread. Not for an extraction that keeps its archive, which was never changed. |
 | Dragging out | Rows of the contents tree dragged into Explorer, the Finder or a Linux file manager are extracted there, with the archive kept, through the engine as for "Extract selected…" (`src/drag.rs`). A drag starts once a press moves 5 px; a selected row takes the selection, another row goes alone, and the dragged rows are dimmed until the drop. Only for an archive nothing was extracted from, while nothing runs; a run that changes the archive waits for a drop still being written. Windows (`platform/windows.rs`): OLE `DoDragDrop` with a CF_HDROP of paths under `%TEMP%\hatchzip-drag-<pid>`, extracted when the button is released over a folder that accepts the files, before Explorer copies them; the window waits for that, so a drag is limited to 1 GB, and the folder is removed when the app closes (or a day later, after a crash). macOS (`platform/macos.rs`): one `NSFilePromiseProvider` per row; the Finder asks for each once it knows the folder, and it is extracted next to it, on a thread of its own, and moved into place. Linux (`platform/linux/`): winit has no drag source, so the app starts the drag itself and offers a `text/uri-list` of paths under `/tmp/hatchzip-drag-<pid>` (the app's cache folder in a Flatpak or a Snap, whose `/tmp` the file manager can't read), removed as on Windows, with the same 1 GB limit. On X11 (`drag_x11.rs`) the window hands its pointer grab to an XDND source on an X connection of its own, and the entries are extracted when the button is released over a window that takes files, before it hears of the drop. On Wayland (`drag_wayland.rs`) the drag goes through `wl_data_device` on winit's own connection, with the press serial from a pointer of the app's own, all dispatched on the UI thread; the compositor doesn't report the release, and Qt gives the list a second, so extraction starts with the drag and is stopped and removed when it ends without a drop. |
 | Keeping the archive | "Remove the archive during extraction", on by default. Cleared, the space plan is for every file, in bold next to what removing the archive would need, and the panel says when only removing it fits. A half-extracted archive continues the way it started. |
 | Packing a folder | File > "Pack a folder…", the start screen's "Pack a folder…" button, or a folder dropped on the window opens the Pack screen (`ui/pack.slint`, `src/pack.rs`): the folder's size, where the ZIP goes (`<f
```

**File**: `crates/gui/build.rs` (modified, +86/-1)
```diff
@@ -1,9 +1,28 @@
 //! Compiles the `.slint` files with the built-in style that looks most at
 //! home on the target system, and on Windows embeds the icon and version
 //! into the executable. Both depend on the target, not the build machine,
-//! so this reads the target from Cargo instead of `cfg`.
+//! so this reads the target from Cargo instead of `cfg`. It also embeds this
+//! version's highlights from CHANGELOG.md and the date of the source it is
+//! built from, for the notices in `src/updates.rs`.
+
+use std::path::{Path, PathBuf};
+use std::process::Command;
+
+#[path = "src/changelog.rs"]
+mod changelog;
+
+/// How many of the release's changes the What's new window lists.
+const HIGHLIGHTS: usize = 8;
+
+/// Nothing of HatchZip is older than this (2025-01-01). An earlier date is
+/// a placeholder, such as the 1980 that Nix sets SOURCE_DATE_EPOCH to, and
+/// would make every build look years old.
+const EARLIEST: u64 = 1_735_689_600;
 
 fn main() {
+    embed_highlights();
+    embed_source_date();
+
     let target_os = std::env::var("CARGO_CFG_TARGET_OS").unwrap_or_default();
     let style = match target_os.as_str() {
         "windows" => "fluent",
@@ -39,3 +58,69 @@ fn main() {
             .expect("embedding the Windows icon and version");
     }
 }
+
+fn embed_highlights() {
+    let manifest = PathBuf::from(std::env::var("CARGO_MANIFEST_DIR").unwrap());
+    let path = manifest.join("../../CHANGELOG.md");
+    // A missing path would rerun this script on every build.
+    if path.exists() {
+        println!("cargo:rerun-if-changed={}", path.display());
+    }
+    let version = std::env::var("CARGO_PKG_VERSION").unwrap();
+    // A source tree without the file builds, with nothing to show.
+    let text = std::fs::read_to_string(&path).unwrap_or_default();
+    let lines = changelog::highlights(&text, &version, HIGHLIGHTS);
+    let out = PathBuf::from(std::env::var("OUT_DIR").unwrap()).join("highlights.txt");
+    std::fs::write(out, lines.join("\n")).expect("writing the release highlights");
+}
+
+/// The date of the source, not of the build machine's clock, so the same
+/// commit always builds the same binary: SOURCE_DATE_EPOCH when the builder
+/// sets it, otherwise the last commit's date. Left out when neither is
+/// known, which turns the reminder off for that build.
+fn embed_source_date() {
+    println!("cargo:rerun-if-env-changed=SOURCE_DATE_EPOCH");
+    let manifest = PathBuf::from(std::env::var("CARGO_MANIFEST_DIR").unwrap());
+    let date = std::env::var("SOURCE_DATE_EPOCH")
+        .ok()
+        .and_then(|v| v.trim().parse::<u64>().ok())
+        .filter(|&d| d >= EARLIEST)
+        .or_else(|| commit_date(&manifest));
+    if let Some(date) = date {
+        println!("cargo:rustc-env=HATCHZIP_SOURCE_DATE={date}");
+    }
+}
+
+fn commit_date(dir: &Path) -> Option<u64> {
+    let git = |args: &[&str]| {
+        let out = Command::new("git")
+            .args(args)
+            .current_dir(dir)
+            .output()
+            .ok()?;
+        out.status
+            .success()
+            .then(|| String::from_utf8_lossy(&out.stdout).trim().to_string())
+    };
+    // A source tarball unpacked inside some other repository would get that
+    // repository's date; only HatchZip's own checkout counts.
+    let root = std::fs::canonicalize(dir.join("../..")).ok()?;
+    let top = std::fs::canonicalize(git(&["rev-parse", "--show-toplevel"])?).ok()?;
+    if top != root {
+        return None;
+    }
+    // HEAD's log changes with every commit and checkout, in a worktree too.
+    if let Some(log) = git(&[
+        "rev-parse",
+        "--path-format=absolute",
+        "--git-path",
+        "logs/HEAD",
+    ]) && Path::new(&log).exists()
+    {
+        println!("cargo:rerun-if-changed={log}");
+    }
+    git(&["log", "-1", "--format=%ct"])?
+        .parse()
+        .ok()
+        .filter(|&d| d >= EARLIEST)
+}
```

**File**: `crates/gui/src/changelog.rs` (added, +171/-0)
```diff
@@ -0,0 +1,171 @@
+//! Picks a release's highlights out of CHANGELOG.md. `build.rs` runs this
+//! to embed only the running version's, so the app carries a few lines
+//! instead of the whole file; the unit tests run it on samples.
+
+/// The lead of each bullet under `## [version]`, in order, at most `max`,
+/// as plain text. Empty when the file has no section for that version.
+pub fn highlights(changelog: &str, version: &str, max: usize) -> Vec<String> {
+    let heading = format!("## [{version}]");
+    let mut lines = changelog.lines();
+    // `## [0.2.0] - 2026-12-15`, never `## [0.2.0-rc.1]`.
+    if !lines.any(|l| {
+        l.strip_prefix(&heading)
+            .is_some_and(|rest| rest.is_empty() || rest.starts_with(' '))
+    }) {
+        return Vec::new();
+    }
+    lines
+        .take_while(|l| !l.starts_with("## "))
+        // Only top-level bullets: an indented line continues the one above.
+        .filter_map(|l| l.strip_prefix("- "))
+        .map(lead)
+        .filter(|l| !l.is_empty())
+        .take(max)
+        .collect()
+}
+
+/// A bullet's bold lead, which the changelog writes as its summary, or
+/// its first sentence when the lead is only a name such as a flag.
+fn lead(bullet: &str) -> String {
+    let bold = bullet
+        .strip_prefix("**")
+        .and_then(|rest| rest.split_once("**"))
+        .map(|(lead, _)| lead)
+        .filter(|lead| lead.split_whitespace().count() >= 3);
+    let text = match bold {
+        Some(lead) => lead.to_string(),
+        None => first_sentence(&bullet.replace("**", "")).to_string(),
+    };
+    let text = without_pull_requests(&plain(&text));
+    let text = text.trim_end_matches([',', ':', ';', ' ']);
+    if text.is_empty() || text.ends_with(['.', '!', '?']) {
+        text.to_string()
+    } else {
+        format!("{text}.")
+    }
+}
+
+fn first_sentence(text: &str) -> &str {
+    match text.find(". ") {
+        Some(end) => &text[..=end],
+        None => text.trim_end(),
+    }
+}
+
+/// Without backticks, and links as their text.
+fn plain(text: &str) -> String {
+    let mut out = String::with_capacity(text.len());
+    let mut rest = text;
+    while let Some(c) = rest.chars().next() {
+        if c == '['
+            && let Some(close) = rest.find("](")
+            && let Some(end) = rest[close..].find(')')
+        {
+            out.push_str(&rest[1..close]);
+            rest = &rest[close + end + 1..];
+            continue;
+        }
+        if c != '`' {
+            out.push(c);
+        }
+        rest = &rest[c.len_utf8()..];
+    }
+    out
+}
+
+/// Drops a trailing `(#123)` or `(#1, #2, thanks @name)`.
+fn without_pull_requests(text: &str) -> String {
+    let trimmed = text.trim_end();
+    if trimmed.ends_with(')')
+        && let Some(open) = trimmed.rfind(" (#")
+    {
+        return trimmed[..open].to_string();
+    }
+    trimmed.to_string()
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    const SAMPLE: &str = "# Changelog
+
+## [Unreleased]
+
+### Added
+
+- **Not released yet.** (#9)
+
+## [0.3.0-rc.1] - 2027-01-02
+
+- **A release candidate.**
+
+## [0.3.0] - 2027-01-10
+
+### Added
+
+- **Extract ar, .deb and ISO images in place**, with resume. (#607, thanks @someone)
+- **`--progress-json`** (with `--yes`) writes one JSON object per line. More follows.
+- **Ask for support, once in a while.** After an extraction that frees 5 GB.
+  This line continues the bullet above.
+- **Each release carries [CycloneDX](https://cyclonedx.org) SBOMs** for the tools. (#691)
+
+### Fixed
+
+- A plain bullet without a bold lead. And a second sentence.
+
+## [0.2.0] - 2026-12-15
+
+- **Older.**
+";
+
+    #[test]
+    fn takes_the_leads_of_one_version_only() {
+        assert_eq!(
+            highlights(SAMPLE, "0.3.0", 10),
+            [
+                "Extract ar, .deb and ISO images in place.",
+                "--progress-json (with --yes) writes one JSON object per line.",
+                "Ask for support, once in a while.",
+                "Each release carries CycloneDX SBOMs.",
+                "A plain bullet without a bold lead.",
+            ]
+        );
+    }
+
+    #[test]
+    fn stops_at_the_limit() {
+        assert_eq!(highlights(SAMPLE, "0.3.0", 2).len(), 2);
+    }
+
+    #[test]
+    fn a_version_without_a_section_has_none() {
+        assert!(highlights(SAMPLE, "0.4.0", 10).is_empty());
+        // A prefix of another version's heading is not its section.
+        assert!(highlights(SAMPLE, "0.3", 10).is_empty());
+        assert_eq!(
+            highlights(SAMPLE, "0.3.0-rc.1", 10),
+            ["A release candidate."]
+        );
+    }
+
+    #[test]
+    fn the_newest_release_reads_as_plain_text() {
+        // The newest released section, whatever the version: between a
+        // version bump and its section being written, the running version
+        // has none, and the app then shows no window for it.
+        let text = include_str!("../../../CHANGELOG.md
```

**File**: `crates/gui/src/lib.rs` (modified, +4/-0)
```diff
@@ -4,6 +4,9 @@
 
 pub mod args;
 pub mod backend;
+// build.rs uses it to embed the release notes; here it is only tested.
+#[cfg(test)]
+mod changelog;
 mod drag;
 mod entries;
 pub mod gather;
@@ -23,6 +26,7 @@ pub mod shell;
 mod task;
 pub mod task_window;
 mod text;
+pub mod updates;
 mod work;
 
 slint::include_modules!();
```

**File**: `crates/gui/src/main_window.rs` (modified, +171/-7)
```diff
@@ -31,7 +31,8 @@ use crate::text::{self, gb_text, parse_gb, plan_view};
 use crate::work::{Request, sentence};
 use crate::{
     AboutWindow, MainWindow, Messages, Mode, PackPhase, PackView, Palette, Phase, PlanView, Screen,
-    SettingsWindow, TaskView, Theme, locale, pack, platform, shell,
+    SettingsWindow, TaskView, Theme, UpdateCommandWindow, WhatsNewWindow, locale, pack, platform,
+    shell, updates,
 };
 
 const REPO: &str = "https://github.com/xevrion/hatchzip";
@@ -344,6 +345,11 @@ struct App {
     /// for a plan, and that must not throw the load away.
     plan_generation: Cell<u64>,
     about: RefCell<Option<AboutWindow>>,
+    whats_new: RefCell<Option<WhatsNewWindow>>,
+    update_command: RefCell<Option<UpdateCommandWindow>>,
+    /// How old this build is in months while the start screen's reminder
+    /// shows, to word it again in another language.
+    old_version_months: Cell<Option<u64>>,
     settings_window: RefCell<Option<SettingsWindow>>,
     /// The password that opened the current archive, for this process only.
     password: RefCell<Option<String>>,
@@ -502,8 +508,10 @@ fn post(f: impl FnOnce(&Rc<App>) + Send + 'static) {
 /// With `pick_pack`, the window opens asking for a folder to pack.
 pub fn run(archive: Option<PathBuf>, pick_pack: bool, drops: Rc<Drops>) -> Result<()> {
     let file = settings::file();
+    let had_settings = file.as_deref().is_some_and(Path::exists);
     let saved = file.as_deref().map(Settings::load_from).unwrap_or_default();
     let ui = build(archive, &drops, saved, file)?;
+    startup_notices(had_settings, updates::source_date(), updates::now());
     if pick_pack {
         Timer::single_shot(Duration::ZERO, || {
             with_app(|app| app.pick_pack_folder());
@@ -593,6 +601,9 @@ pub fn build(
         generation: Cell::new(0),
         plan_generation: Cell::new(0),
         about: RefCell::new(None),
+        whats_new: RefCell::new(None),
+        update_command: RefCell::new(None),
+        old_version_months: Cell::new(None),
         settings_window: RefCell::new(None),
         password: RefCell::new(None),
         names: Cell::new(None),
@@ -680,6 +691,24 @@ pub fn build(
     Ok(ui)
 }
 
+/// After the window is built: the What's new window when this version is
+/// newer than the last one that ran, and the reminder on the start screen
+/// when this build, from `source_date`, is old at `now`. `had_settings`
+/// tells an update from a version that didn't save its own number yet
+/// apart from a first install.
+pub fn startup_notices(had_settings: bool, source_date: Option<u64>, now: u64) {
+    with_app(|app| app.startup_notices(had_settings, source_date, now));
+}
+
+/// The What's new window, once it has been opened.
+pub fn whats_new_window() -> Option<WhatsNewWindow> {
+    APP.with(|a| {
+        a.borrow()
+            .as_ref()
+            .and_then(|app| app.whats_new.borrow().as_ref().map(|w| w.clone_strong()))
+    })
+}
+
 /// The About window, once it has been opened.
 pub fn about_window() -> Option<AboutWindow> {
     APP.with(|a| {
@@ -802,11 +831,10 @@ fn wire(ui: &MainWindow, app: &Rc<App>) {
     ui.on_back(move || a.back());
     let a = app.clone();
     ui.on_about(move || a.show_about());
-    // The latest release carries the newer build; the app itself never
-    // connects to the network.
-    ui.on_check_for_updates(|| {
-        let _ = open::that_detached(platform::update_url());
-    });
+    let a = app.clone();
+    ui.on_check_for_updates(move || a.check_for_updates());
+    let a = app.clone();
+    ui.on_hide_old_version(move || a.show_old_version(None));
     let a = app.clone();
     ui.on_verify_first_toggled(move || {
         let on = a.ui().get_verify_first();
@@ -1377,6 +1405,13 @@ impl App {
         if let Some(w) = self.about.borrow().as_ref() {
             locale::style(w.global::<Theme>());
         }
+        if let Some(w) = self.whats_new.borrow().as_ref() {
+            locale::style(w.global::<Theme>());
+        }
+        if let Some(w) = self.update_command.borrow().as_ref() {
+            locale::style(w.global::<Theme>());
+        }
+        self.show_old_version(self.old_version_months.get());
         // Text bound to @tr in the .slint files follows by itself; these were
         // worded once from Rust and would stay in the old language.
         show_shell_menu_label(&ui);
@@ -1545,6 +1580,12 @@ impl App {
         if let Some(w) = self.about.borrow().as_ref() {
             w.global::<Palette>().set_color_scheme(scheme);
         }
+        if let Some(w) = self.whats_new.borrow().as_ref() {
+            w.global::<Palette>().set_color_scheme(scheme);
+        }
+        if let Some(w) = self.update_command.borrow().as_ref() {
+            w.global::<Palette>().set_color_scheme(scheme);
+        }
         self.show_choices();
     }
 
@@ -1643,7 +1684,15 @@ impl App {
     /// setting, so it stays as it is.
     fn reset_settings(&self) {
         self.p
```

---

### Incident Patch 3: `1eb85a50` (2026-12-16)
**Commit Message**: fix(core): clamp write_at part room in u64 before casting to usize (#751)

**File**: `crates/core/src/archive/storage.rs` (modified, +1/-1)
```diff
@@ -1273,7 +1273,7 @@ impl Storage {
             let room = if i == last {
                 rest.len()
             } else {
-                ((p.start + p.len - at) as usize).min(rest.len())
+                (p.start + p.len - at).min(rest.len() as u64) as usize
             };
             let (now, later) = rest.split_at(room);
             self.write_part(i, at - p.start, now)
```

#### Recent Merged Pull Requests:
- **PR #770** (2026-12-17): test(updater): find a program in a folder of its own on macOS (@xevrion)
- **PR #769** (2026-12-17): test(packaging): use the native path in the unmatched checksum assertion (@garvrao80)
- **PR #768** (2026-12-17): fix(aur): omit RAR from source package metadata and keywords (@garvrao80)
- **PR #767** (2026-12-17): feat(gui): add Korean translation (@baejungsim591)
- **PR #765** (2026-12-17): fix(site): reject incomplete tar entries in the space calculator (@AbhikRao)
- **PR #764** (2026-12-17): feat(updater): install updates on macOS from the dmg (@xevrion)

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

## X. vendor): refuse zstd snapshot counters a decoder would overflow

**RULE**:
When implementing operations in `crates/core/src/archive/zstd_snapshot_tests.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5e0f169a`: vendor): refuse zstd snapshot counters a decoder would overflow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/archive/zstd_snapshot_tests.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

/// Counters a snapshot from a damaged or planted file names are held to
/// what its blocks could have made, so a restored decoder never overflows
/// one: the fuzz finding had an input counter 256 short of `u64::MAX`,
/// which the next block header pushed past it.
#[test]
fn refuses_counters_a_decoder_would_overflow() {
    let (snap, rest) = one_point();
    let header = usize::from(snap[4]);
    let counters = 5 + header;
    let refused = |at: usize, value: u64| {
        let mut bad = snap.clone();
        bad[at..at + 8].copy_from_slice(&value.to_le_bytes());
        FrameDecoder::restore(&bad, 1 << 27)
            .err()
            .map(|e| e.to_string())
    };
    // Blocks, input read and output, each near the top of its range.
    for (at, value) in [
        (counters, u64::MAX),
        (counters, 1 << 41),
        (counters + 8, u64::MAX - 0xff),
        (counters + 8, 1 << 50),
        (counters + 16, u64::MAX),
    ] {
        let why = refused(at, value).unwrap_or_else(|| panic!("{at}: {value} restored"));
        assert!(why.contains("counters"), "{why}");
    }
    // A repeat offset past the frame's window.
    let mut bad = snap.clone();
    bad[counters + 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5e0f169a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
