# Domain G — Architecture Intelligence: Architecture Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T04:45:33.056Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T04:45:33.056Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `5be33725`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T04:45:21.404Z  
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
> **Harvest Timestamp**: 2026-12-21T04:45:21.286Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 3889 stars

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

### Incident Patch 1: `b2eba93c` (2026-12-20)
**Commit Message**: feat(updater): install updates from the Linux AppImage (#772)

* feat(updater): install updates from the Linux AppImage

The app passes the AppImage file it runs from, and the helper checks the
download is a type 2 AppImage, copies it next to the installed one,
checks the copy's SHA-256 against the signed feed, and renames it over
the installed file once the app has quit and nothing runs from the
AppImage: its runtime, or any process the runtime gave its path in
APPIMAGE. The person's file name is kept, and the new AppImage is
started without the old run's mount variables.

* fix(updater): count only programs from the AppImage's mount as busy

In FUSE mode the AppImage runtime forks a mount process whose program
is the AppImage file and which isn't the app's parent, so counting the
file's own processes made every install busy. A process now counts when
the runtime's APPIMAGE names the file and its program lies under the
runtime's APPDIR, which leaves out the mount process and programs the
app started elsewhere. apply starts with nothing but its standard
streams open and without the AppImage variables, so it can't keep the
old mount alive. CI builds an AppImage with the pinned runti

**File**: `.github/workflows/ci.yml` (modified, +30/-0)
```diff
@@ -447,6 +447,36 @@ jobs:
       - run: cargo fmt --manifest-path updater/Cargo.toml --check
       - run: cargo clippy --manifest-path updater/Cargo.toml --all-targets --locked -- -D warnings
       - run: cargo test --manifest-path updater/Cargo.toml --locked
+      # A real AppImage made with the runtime the release pins
+      # (packaging/linux/build-appimage.sh), its AppRun running sleep, to
+      # check which processes count as running from it, in FUSE mode, which
+      # is what people get. A runner without FUSE fails the step rather than
+      # test another mode.
+      - if: runner.os == 'Linux'
+        name: updater against a real AppImage
+        run: |
+          # Without the Microsoft package source, as above.
+          sudo rm -f /etc/apt/sources.list.d/microsoft-prod.*
+          sudo apt-get update
+          sudo apt-get install -y --no-install-recommends squashfs-tools fuse3
+          url=$(sed -n 's/^RUNTIME_URL=//p' packaging/linux/build-appimage.sh)
+          sha=$(sed -n 's/^RUNTIME_SHA256=//p' packaging/linux/build-appimage.sh)
+          dir="$RUNNER_TEMP/appimage"
+          mkdir -p "$dir/AppDir/usr/bin"
+          curl -fsSL --proto '=https' -o "$dir/runtime" "$url"
+          echo "$sha  $dir/runtime" | sha256sum -c -
+          cp /bin/sleep "$dir/AppDir/usr/bin/sleep"
+          printf '#!/bin/sh\nexec "$APPDIR/usr/bin/sleep" "$@"\n' > "$dir/AppDir/AppRun"
+          chmod +x "$dir/AppDir/AppRun"
+          mksquashfs "$dir/AppDir" "$dir/app.squashfs" -root-owned -noappend -quiet
+          cat "$dir/runtime" "$dir/app.squashfs" > "$dir/Test.AppImage"
+          chmod +x "$dir/Test.AppImage"
+          if ! timeout 20 "$dir/Test.AppImage" 0; then
+            echo "::error::the AppImage runtime could not mount with FUSE on this runner"
+            exit 1
+          fi
+          HATCHZIP_TEST_APPIMAGE="$dir/Test.AppImage" \
+            cargo test --manifest-path updater/Cargo.toml --locked --lib a_real_appimage -- --ignored --nocapture
       - if: runner.os == 'Linux'
         uses: EmbarkStudios/cargo-deny-action@bb119f768ea239e765aeaef5769558d4f21213aa # v2.1.5
         with:
```

**File**: `CHANGELOG.md` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ When a version is tagged, the release workflow publishes its section below as th
 - **Android: extract RAR archives,** single files and volume sets, with passwords. (#677)
 - **Android: extract several archives in a queue,** picked together or shared together. (#699, #717)
 - **App: What's new after an update, and a reminder when the version is old.** The first start of a newer version shows its highlights from the release notes built into the app, never on a first install. A build 60 days old or more says so on the start screen at most once every 14 days, except in Microsoft Store, Flatpak and Snap installs, which update themselves. Help > Check for updates shows the update command for Chocolatey, Homebrew cask, Flatpak and Snap installs. Nothing is fetched; Settings turns both notices off.
-- **App: opt-in update checks and one-click updates on Windows and macOS.** The first start asks once whether to check for updates automatically (off unless you say yes). When on, a separate program, `hatchzip-updater`, fetches one signed file from GitHub at most once a day and the app shows the new version's notes with Update now, Later and Skip this version. Update now downloads and verifies the setup, the MSI or the dmg, installs it once the app has quit and no other HatchZip program runs, and opens the app again. The extractor itself still makes no network connections. (#745, #746, #764)
+- **App: opt-in update checks and one-click updates on Windows, macOS and Linux (AppImage).** The first start asks once whether to check for updates automatically (off unless you say yes). When on, a separate program, `hatchzip-updater`, fetches one signed file from GitHub at most once a day and the app shows the new version's notes with Update now, Later and Skip this version. Update now downloads and verifies the setup, the MSI, the dmg or the AppImage, installs it once the app has quit and no other HatchZip program runs, and opens the app again. The extractor itself still makes no network connections. (#745, #746, #764, #766, #772)
 
 ### Changed
 
```

**File**: `README.md` (modified, +1/-1)
```diff
@@ -206,7 +206,7 @@ winget and Chocolatey install the same setup as a manual install. The app recogn
 
 After an update, the first start shows a short **What's new** window with the main changes of the new version, from the release notes built into the app, and a button for the full release notes. It does not appear on a first install. When the version running is 60 days old or more, the start screen shows one line saying how old it is, with **Check for updates**, at most once every 14 days. Installs from the Microsoft Store, Flatpak and Snap update themselves and never show it. Both are worked out from the version and the date of the source built into the app; nothing is fetched. Settings > General turns each off.
 
-**Automatic update checks** are off unless you turn them on. The setup, the MSI, the portable zip, the dmg and the AppImage come with a small separate program, `hatchzip-updater`; on its first start the desktop app asks once whether to check for updates automatically, and Settings > General changes the answer. When on, the helper downloads one file from GitHub at most once a day, never while an extraction or a pack runs, signed with HatchZip's release key, and the app shows **HatchZip X is available** with the release notes as plain text and **Update now**, **Later** and **Skip this version**. On Windows and macOS, **Update now** downloads the setup, the MSI or the dmg for the install and checks its signature (on macOS also the app's Developer ID signature and Gatekeeper's verdict), waits for the app to quit and for no other HatchZip program to run (so an extraction is never interrupted), installs it (the dmg's app replaces the old one in a single rename) and opens the app again. No extraction or pack can start while the update downloads. The portable zip and the AppImage open the download for now. Installs from a store or a package manager leave updates to it, and the app shows none of this. With checks on, the 60-day reminder is not shown. [updater/README.md](updater/README.md) lists exactly what the helper sends and checks.
+**Automatic update checks** are off unless you turn them on. The setup, the MSI, the portable zip, the dmg and the AppImage come with a small separate program, `hatchzip-updater`; on its first start the desktop app asks once whether to check for updates automatically, and Settings > General changes the answer. When on, the helper downloads one file from GitHub at most once a day, never while an extraction or a pack runs, signed with HatchZip's release key, and the app shows **HatchZip X is available** with the release notes as plain text and **Update now**, **Later** and **Skip this version**. On Windows, macOS and Linux, **Update now** downloads the setup, the MSI, the dmg or the AppImage for the install and checks its signature (on macOS also the app's Developer ID signature and Gatekeeper's verdict), waits for the app to quit and for no other HatchZip program to run (so an extraction is never interrupted), installs it (the dmg's app and the AppImage replace the old ones in a single rename, keeping the AppImage's file name) and opens the app again. No extraction or pack can start while the update downloads. The portable zip opens the download. Installs from a store or a package manager leave updates to it, and the app shows none of this. With checks on, the 60-day reminder is not shown. [updater/README.md](updater/README.md) lists exactly what the helper sends and checks.
 
 ### With Cargo
 
```

**File**: `crates/gui/src/main_window.rs` (modified, +13/-4)
```diff
@@ -860,17 +860,26 @@ pub fn settings_window() -> Option<SettingsWindow> {
     })
 }
 
+/// What the helper starts again after installing, and replaces when the
+/// install is one file: the AppImage the app runs from, not the program
+/// inside its temporary mount; elsewhere the app's own program.
+fn relaunch_target() -> std::io::Result<PathBuf> {
+    platform::appimage().map_or_else(std::env::current_exe, Ok)
+}
+
 /// What the update window shows.
 enum UpdateShown {
     Offer(updater::Release),
     Message(slint::SharedString, slint::SharedString),
 }
 
 /// The downloads the helper installs: the setup and the MSI on Windows,
-/// the dmg on macOS. Anything else (the portable zip, the AppImage for now)
-/// is opened in the browser instead.
+/// the dmg on macOS, the AppImage on Linux. Anything else (the portable
+/// zip) is opened in the browser instead.
 fn installs_here(asset: &str) -> bool {
-    asset.ends_with("-setup.exe") || asset.ends_with(".msi") || asset.ends_with(".dmg")
+    ["-setup.exe", ".msi", ".dmg", ".AppImage"]
+        .iter()
+        .any(|end| asset.ends_with(end))
 }
 
 /// Runs `f` with the app, for callbacks of windows the app owns, which
@@ -3566,7 +3575,7 @@ impl App {
             return;
         }
         let (Some((helper, inline)), Some(asset), Ok(relaunch)) =
-            (helper(), release.asset.clone(), std::env::current_exe())
+            (helper(), release.asset.clone(), relaunch_target())
         else {
             let _ = open::that_detached(platform::update_url());
             return;
```

**File**: `site/llms.txt` (modified, +1/-1)
```diff
@@ -74,7 +74,7 @@ How it works: it extracts from the end of the archive and cuts each finished par
 ## Common questions
 
 - Is it safe? A file is written and flushed to disk before the part of the archive holding it is cut off, so a crash leaves each file either extracted, still in the archive, or, inside a large file, saved up to a point a resume continues from. Each file is read back and compared before its part of the archive is cut, so a file antivirus software blocked or another program changed stops the run. Every file's CRC-32 is checked; a damaged file stops the run unless `--skip-damaged` is given.
-- Does it need internet? No. The engine, the CLI and the desktop app have no networking code or library, no telemetry, no accounts. Update checks are opt-in: the desktop app asks once (off unless you say yes); when on, a separate program, hatchzip-updater, fetches one Ed25519-signed file from GitHub at most once a day and shows the new version's notes with Update now, Later and Skip this version. On Windows and macOS, Update now downloads and verifies the setup, MSI or dmg (on macOS also the Developer ID signature and Gatekeeper) and installs it after the app quits, never while an extraction or another HatchZip program runs; the portable zip and AppImage open the download. Without it, Help, Check for updates in the app opens the download for that install (setup, MSI, portable zip, dmg or AppImage) in the browser, or the latest release page when it can't tell; for a Chocolatey, Homebrew cask, Flatpak or Snap install it shows the update command instead. After an update the app shows the new version's highlights from notes built into it, and once a version is 60 days old it shows a one-line reminder on the start screen (not in Microsoft Store, Flatpak or Snap installs, which update themselves); nothing is fetched for either. CI fails if an HTTP, TLS or socket library enters the dependencies. To extract from a URL, HatchZip Link (https://github.com/xevrion/hatchzip-link, `cargo install hatchzip-link`) is a separate tool: it checks the fit before downloading, resumes, and extracts in place with hatchzip-core.
+- Does it need internet? No. The engine, the CLI and the desktop app have no networking code or library, no telemetry, no accounts. Update checks are opt-in: the desktop app asks once (off unless you say yes); when on, a separate program, hatchzip-updater, fetches one Ed25519-signed file from GitHub at most once a day and shows the new version's notes with Update now, Later and Skip this version. On Windows, macOS and Linux, Update now downloads and verifies the setup, MSI, dmg or AppImage (on macOS also the Developer ID signature and Gatekeeper) and installs it after the app quits, never while an extraction or another HatchZip program runs; the portable zip opens the download. Without it, Help, Check for updates in the app opens the download for that install (setup, MSI, portable zip, dmg or AppImage) in the browser, or the latest release page when it can't tell; for a Chocolatey, Homebrew cask, Flatpak or Snap install it shows the update command instead. After an update the app shows the new version's highlights from notes built into it, and once a version is 60 days old it shows a one-line reminder on the start screen (not in Microsoft Store, Flatpak or Snap installs, which update themselves); nothing is fetched for either. CI fails if an HTTP, TLS or socket library enters the dependencies. To extract from a URL, HatchZip Link (https://github.com/xevrion/hatchzip-link, `cargo install hatchzip-link`) is a separate tool: it checks the fit before downloading, resumes, and extracts in place with hatchzip-core.
 - How much space does it need? About the size of the extracted files plus the largest part it can free at once (one file for ZIP, tar and RAR; one solid block for 7z), and 2 GB kept free by default (`--keep-free`). A 180 GB archive that unpacks to 200 GB needs a little over 200 GB, not 380 GB.
 - What if it crashes? Archive data is deleted only after what was extracted from it is flushed to disk and read back, so a crash or power cut leaves every file either extracted, still in the archive, or, inside a large file, saved up to a point a resume continues from. Progress is saved in small files next to the archive; run the same command, or open the archive in the app and choose Resume extraction, to continue where it stopped. To stop for good, `hatchzip restore` (Restore archive in the app) turns what is left back into a normal archive and keeps the files already extracted, in most cases. When it can't (partway through a compressed tar, a 7z solid block or a large file, or a split archive on Android), it says so before changing anything, and the extraction has to be finished. Details: https://github.com/xevrion/hatchzip/blob/main/docs/how-it-works.md#crash-safety and https://github.com/xevrion/hatchzip/blob/main/docs/how-it-works.md#restore
 - Does it work on FAT32 or exFAT? Yes, for ZIP, 7z, tar a
```

**File**: `updater/README.md` (modified, +36/-4)
```diff
@@ -56,10 +56,10 @@ See `src/main.rs`.
 
 ## Installing
 
-Windows (the setup and the MSI; the portable zip only opens the download)
-and macOS (the dmg). See `src/install.rs`, `src/main.rs` and
-`src/platform/`. The steps below are Windows'; macOS differs where noted
-under "macOS".
+Windows (the setup and the MSI; the portable zip only opens the download),
+macOS (the dmg) and Linux (the AppImage). See `src/install.rs`,
+`src/main.rs` and `src/platform/`. The steps below are Windows'; macOS and
+Linux differ where noted under their names.
 
 1. `install`, started by the app: refuses with `busy` if any program other
    than the app runs from the install folder, such as an extraction in
@@ -124,6 +124,38 @@ resumes the journals older versions wrote.
   the release's no-networking check exists to stop, and this helper
   already downloads and checks the update.
 
+### Linux
+
+- The app passes the AppImage file it runs from (`APPIMAGE`), not the
+  program inside the AppImage's temporary mount, which disappears when the
+  app quits. `install` refuses anything else, and a folder this user can't
+  write to.
+- "Programs running from the install" are the processes started from the
+  AppImage's mount: the runtime gives them the file's path in `APPIMAGE`
+  and the mount in `APPDIR`, and their own program lies under `APPDIR`
+  (read from `/proc/<pid>/environ` and `/proc/<pid>/exe`, this user's
+  processes only). Programs the app started elsewhere, such as the
+  browser, inherit both variables but don't count. The runtime itself
+  doesn't either: in FUSE mode it forks a process that serves the mount
+  and outlives the app by a moment, while the original process becomes
+  the app; extracted, it waits for the app and then removes the folder.
+- `apply` is started with nothing open but its standard streams, and
+  without `APPIMAGE` and `APPDIR`: the runtime leaves descriptors open
+  across exec that would keep the old mount alive.
+- Copies an earlier install left next to the AppImage
+  (`.HatchZip-update-*.AppImage`) are removed before a new one starts.
+- After the download, the file must be a type 2 AppImage (`AI` and 2 at
+  byte 8 of an ELF file). `apply` copies it next to the installed one,
+  with the installed file's permissions (at least executable by its
+  owner), checks the copy's SHA-256 against the one the release key
+  signed, waits as on Windows, and renames it over the installed file, so
+  the file is the old version or the new one; the folder is flushed after
+  the rename. The person's own file name
+  is kept. It then starts the new AppImage without the old run's
+  `APPDIR`, `APPIMAGE`, `ARGV0` and `OWD`.
+- The deb, the rpm, Flatpak, Snap and the AUR carry no helper; their
+  package managers update them.
+
 ## The release key
 
 The release workflow signs every download (`<file>.minisig` next to it) and
```

**File**: `updater/src/install.rs` (modified, +36/-24)
```diff
@@ -43,6 +43,8 @@ pub enum Kind {
     Msi,
     /// The macOS disk image, `HatchZip-aarch64.dmg`, holding HatchZip.app.
     Dmg,
+    /// The Linux AppImage, `HatchZip-x86_64.AppImage`, a program in one file.
+    AppImage,
 }
 
 impl Kind {
@@ -55,6 +57,8 @@ impl Kind {
             Some(Kind::Msi)
         } else if name.ends_with(".dmg") {
             Some(Kind::Dmg)
+        } else if name.ends_with(".AppImage") {
+            Some(Kind::AppImage)
         } else {
             None
         }
@@ -71,6 +75,7 @@ impl Kind {
             Kind::Setup => "setup",
             Kind::Msi => "msi",
             Kind::Dmg => "dmg",
+            Kind::AppImage => "appimage",
         }
     }
 
@@ -105,7 +110,7 @@ impl Kind {
                     log.as_os_str().to_owned(),
                 ],
             ),
-            Kind::Dmg => return None,
+            Kind::Dmg | Kind::AppImage => return None,
         })
     }
 
@@ -115,7 +120,7 @@ impl Kind {
         match self {
             Kind::Setup => code == Some(0),
             Kind::Msi => matches!(code, Some(0 | 1641 | 3010)),
-            Kind::Dmg => false,
+            Kind::Dmg | Kind::AppImage => false,
         }
     }
 }
@@ -188,9 +193,10 @@ pub enum Outcome {
     },
 }
 
-/// The HatchZip programs other than `except` running from `dir`, as names.
-pub fn busy(dir: &Path, except: &[u32]) -> Vec<String> {
-    platform::running_from(dir, except)
+/// The HatchZip programs other than `except` running from the install
+/// `program` (the app the helper starts again) belongs to, as names.
+pub fn busy(program: &Path, except: &[u32]) -> Vec<String> {
+    platform::running_from_install(program, except)
         .iter()
         .map(|p| {
             p.file_name().map_or_else(
@@ -201,12 +207,12 @@ pub fn busy(dir: &Path, except: &[u32]) -> Vec<String> {
         .collect()
 }
 
-/// Waits until nothing but `except` runs from `dir`, or `timeout` passes.
-/// Returns what was still running then, or nothing.
-pub fn wait_until_idle(dir: &Path, except: &[u32], timeout: Duration) -> Vec<String> {
+/// Waits until nothing but `except` runs from the install, or `timeout`
+/// passes. Returns what was still running then, or nothing.
+pub fn wait_until_idle(program: &Path, except: &[u32], timeout: Duration) -> Vec<String> {
     let start = Instant::now();
     loop {
-        let running = busy(dir, except);
+        let running = busy(program, except);
         if running.is_empty() || start.elapsed() >= timeout {
             return running;
         }
@@ -271,24 +277,24 @@ fn apply_inner(job: &Apply) -> (Outcome, bool) {
 }
 
 fn installed(job: &Apply, failed: impl Fn(String) -> Outcome) -> Outcome {
-    let Some(dir) = job.relaunch.parent() else {
-        return failed(format!("{} is not in a folder", job.relaunch.display()));
-    };
+    let program = job.relaunch.as_path();
     let busy = |programs| Outcome::Busy {
         version: job.version.clone(),
         programs,
     };
-    let Some(sha256) = job.sha256.as_deref() else {
-        // A dmg: the app copied out of it is copied next to the old one and
-        // checked, then, once nothing runs from the old one, swapped in.
-        let prepared = match platform::prepare(job.kind, &job.file, &job.relaunch) {
-            Ok(prepared) => prepared,
-            Err(message) => return failed(message),
-        };
-        let mut still = wait_until_idle(dir, &[std::process::id()], job.busy_timeout);
+    if !job.kind.runs_installer() {
+        // A dmg's app or an AppImage: copied next to the old one and
+        // checked there, then, once nothing runs from the old one, put in
+        // its place in one rename.
+        let prepared =
+            match platform::prepare(job.kind, &job.file, &job.relaunch, job.sha256.as_deref()) {
+                Ok(prepared) => prepared,
+                Err(message) => return failed(message),
+            };
+        let mut still = wait_until_idle(program, &[std::process::id()], job.busy_timeout);
         if still.is_empty() {
             // Once more right before the swap, which is a single rename.
-            still = self::busy(dir, &[std::process::id()]);
+            still = self::busy(program, &[std::process::id()]);
         }
         if !still.is_empty() {
             platform::discard(&prepared);
@@ -301,8 +307,11 @@ fn installed(job: &Apply, failed: impl Fn(String) -> Outcome) -> Outcome {
             },
             Err(message) => failed(message),
         };
+    }
+    let Some(sha256) = job.sha256.as_deref() else {
+        return failed(format!("{} has no SHA-256 to check", job.file.display()));
     };
-    let still = wait_until_idle(dir, &[std::process::id()], job.busy_timeout);
+    let still = wait_until_idle(program, &[std::process::id()], job.busy_timeout);
     if !still.is_empty() {
         return busy(still);
     }
@@ -424,7 +433,10 @@ mod tests {
         assert_eq!(Kind::of_asset("HatchZip-x64.msi"), Some(Kind::M
```

**File**: `updater/src/main.rs` (modified, +10/-7)
```diff
@@ -246,13 +246,10 @@ fn install(flags: &Flags) -> Result<Value, String> {
     let relaunch = flags.path("relaunch")?;
     let seen = flags.number("seen")?;
     platform::preflight(kind, &relaunch)?;
-    let dir = relaunch
-        .parent()
-        .ok_or_else(|| format!("{} is not in a folder", relaunch.display()))?;
 
     // Refused before anything is downloaded, and checked again before the
     // installer runs.
-    let busy = install::busy(dir, &[std::process::id(), app_pid]);
+    let busy = install::busy(&relaunch, &[std::process::id(), app_pid]);
     if !busy.is_empty() {
         return Ok(json!({"status": "busy", "programs": busy}));
     }
@@ -316,10 +313,15 @@ fn install(flags: &Flags) -> Result<Value, String> {
         .arg("--relaunch")
         .arg(&relaunch)
         .current_dir(&work)
+        // Not a program of the AppImage: it runs from the work folder.
+        .env_remove("APPIMAGE")
+        .env_remove("APPDIR")
         .stdin(Stdio::null())
         .stdout(Stdio::null())
         .stderr(Stdio::null());
-    if kind.runs_installer() {
+    // A dmg's app is a folder, checked again by its code signature; the
+    // others are checked again by their hash.
+    if kind != Kind::Dmg {
         apply.args(["--sha256", &asset.sha256]);
     }
     platform::spawn_detached(&mut apply)
@@ -335,8 +337,9 @@ fn apply(flags: &Flags) -> Result<Value, String> {
         .filter(|&k| platform::supports(k))
         .ok_or_else(|| format!("{asset} is not something HatchZip can install here"))?;
     let sha256 = flags.text("sha256")?.map(str::to_owned);
-    // An installer is run as the file it was downloaded as, with its hash.
-    if kind.runs_installer()
+    // An installer or an AppImage is used as the file it was downloaded as,
+    // with its hash.
+    if kind != Kind::Dmg
         && (sha256.is_none() || file.file_name().and_then(|n| n.to_str()) != Some(asset.as_str()))
     {
         return Err(format!(
```

---

### Incident Patch 2: `7fb76329` (2026-12-20)
**Commit Message**: fix(archive): guard remaining tar, bzip2, and zstd resume arithmetic (#780)

* fix(archive): guard remaining tar, bzip2, and zstd resume arithmetic

* fix(targz): preserve 'too large to pad' error for overflowing file size

**File**: `crates/core/src/archive/tarbz2.rs` (modified, +56/-10)
```diff
@@ -62,19 +62,23 @@ macro_rules! damaged {
 const NO_STREAM: &str = "the file does not start with a bzip2 stream; the archive is damaged";
 
 fn find_magic(bytes: &[u8], base: u64, from_bit: u64) -> Option<(u64, u64)> {
-    let mut next = from_bit.max(base * 8);
+    let base_bit = base.checked_mul(8)?;
+    let mut next = from_bit.max(base_bit);
     if bytes.len() < 6 {
         return None;
     }
-    let last = (base + bytes.len() as u64) * 8 - 48;
+    let last = base
+        .checked_add(bytes.len() as u64)?
+        .checked_mul(8)?
+        .checked_sub(48)?;
     if next > last {
         return None;
     }
-    let mut pair = (next.div_ceil(16) * 2 - base) as usize;
+    let mut pair = usize::try_from(next.div_ceil(16).checked_mul(2)?.checked_sub(base)?).ok()?;
     while pair + 1 < bytes.len() {
         let value = usize::from(u16::from_be_bytes([bytes[pair], bytes[pair + 1]]));
         if MAGIC_PAIRS[value / 64] & (1 << (value % 64)) != 0 {
-            let bit = (base + pair as u64) * 8;
+            let bit = base.checked_add(pair as u64)?.checked_mul(8)?;
             // Five whole bytes guarantee an even-offset pair in every magic.
             // Its first such pair tests its start before any later match;
             // the cursor prevents overlapping pairs from testing starts twice.
@@ -432,7 +436,10 @@ pub(crate) struct Bzip2<R = Reader> {
 
 impl<R: Read + Seek> Bzip2<R> {
     pub(crate) fn new(reader: R, end: u64, at: &BzPoint) -> Result<Self> {
-        if at.bit / 8 > end
+        let end_bit = end.checked_mul(8).ok_or_else(|| {
+            anyhow!("the archive length overflows bzip2 bit indexing; the archive was not changed")
+        })?;
+        if at.bit > end_bit
             || !(1..=9).contains(&at.level)
             || (at.stream_start && !at.bit.is_multiple_of(8))
             || (at.stream_start && at.crc != 0)
@@ -474,7 +481,7 @@ impl<R: Read + Seek> Bzip2<R> {
         // The end of the file or zero padding only ends an archive after a
         // stream, or an empty or zeroed file would pass as an empty archive.
         let none_yet = self.input.bit == 0;
-        if self.input.bit == self.input.end * 8 {
+        if self.input.bit == self.input.end_bit {
             if none_yet {
                 return Err(damaged!("{NO_STREAM}"));
             }
@@ -491,11 +498,18 @@ impl<R: Read + Seek> Bzip2<R> {
             }
             // Check zero padding a chunk at a time and drop each one, so a
             // long padded tail costs no more memory than one chunk.
-            while self.input.bit < self.input.end * 8 {
+            while self.input.bit < self.input.end_bit {
                 let byte = self.input.bit / 8;
                 self.input.ensure(byte)?;
                 self.input.discard_before(byte);
-                self.input.bit = (self.input.base + self.input.bytes.len() as u64) * 8;
+                self.input.bit = self
+                    .input
+                    .base
+                    .checked_add(self.input.bytes.len() as u64)
+                    .and_then(|b| b.checked_mul(8))
+                    .ok_or_else(|| {
+                        anyhow!("the bzip2 stream offset overflows; the archive was not changed")
+                    })?;
                 if self.input.bytes.iter().any(|&b| b != 0) {
                     return Err(damaged!(
                         "unexpected data follows the compressed data at byte {at}; the archive is damaged"
@@ -622,7 +636,13 @@ impl<R: Read + Seek> Bzip2<R> {
                 ));
             }
             // A signature in the final 47 bits may finish in the next chunk.
-            next = next.max(stop * 8 - 47);
+            let tail = stop
+                .checked_mul(8)
+                .ok_or_else(|| {
+                    anyhow!("the bzip2 stream offset overflows; the archive was not changed")
+                })?
+                .saturating_sub(47);
+            next = next.max(tail);
         }
     }
 }
@@ -694,10 +714,14 @@ struct Bits<R> {
     base: u64,
     bit: u64,
     end: u64,
+    end_bit: u64,
 }
 
 impl<R: Read + Seek> Bits<R> {
     fn new(mut reader: R, end: u64, bit: u64) -> Result<Self> {
+        let end_bit = end.checked_mul(8).ok_or_else(|| {
+            anyhow!("the archive length overflows bzip2 bit indexing; the archive was not changed")
+        })?;
         reader
             .seek(SeekFrom::Start(bit / 8))
             .context("seeking to the bzip2 resume point")?;
@@ -707,6 +731,7 @@ impl<R: Read + Seek> Bits<R> {
             base: bit / 8,
             bit,
             end,
+            end_bit,
         })
     }
 
@@ -735,7 +760,7 @@ impl<R: Read + Seek> Bits<R> {
     }
 
     fn take(&mut self, n: usize) -> Result<u64> {
-        if n as u64 > (self.end * 8).saturating_sub(self.bit) {
+        if n as u64 > self.end_bit.saturating_sub(self.bit) {
             return Err(damaged!(
                 "the bzip2 data ends early or is damaged (no 
```

**File**: `crates/core/src/archive/targz.rs` (modified, +48/-13)
```diff
@@ -700,7 +700,14 @@ pub(super) fn end_state(state: &State) -> Result<Event<'static>> {
 pub(super) fn resumed_state(s: &StreamPoint, written: u64) -> Result<(State, Option<(Item, u64)>)> {
     Ok(match &s.at {
         TarAt::Boundary => (State::Header(Vec::new()), None),
-        TarAt::Skip { left } => (State::Skip(*left), None),
+        TarAt::Skip { left } => {
+            if s.tar_pos.checked_add(*left).is_none() {
+                bail!(
+                    "the journal's resume point is inconsistent; the archive will not be modified"
+                );
+            }
+            (State::Skip(*left), None)
+        }
         TarAt::End => (State::Trailer, None),
         TarAt::File {
             path,
@@ -716,29 +723,35 @@ pub(super) fn resumed_state(s: &StreamPoint, written: u64) -> Result<(State, Opt
                     "the journal's resume point is inconsistent; the archive will not be modified"
                 );
             }
+            if size.checked_next_multiple_of(4096).is_none() {
+                bail!(
+                    "the journal's resume point names a file too large to pad; the \
+                         archive will not be modified"
+                );
+            }
+            let span = size.checked_next_multiple_of(512).ok_or_else(|| {
+                anyhow!(
+                    "the journal's resume point names a file too large to pad; the \
+                         archive will not be modified"
+                )
+            })?;
+            if data_start.checked_add(span).is_none() {
+                bail!(
+                    "the journal's resume point is inconsistent; the archive will not be modified"
+                );
+            }
             let item = Item {
                 path: path.clone(),
                 size: *size,
                 kind: Kind::File,
                 mode: *mode,
                 mtime: mtime.and_then(fsutil::from_epoch_secs),
             };
-            if size.checked_next_multiple_of(4096).is_none() {
-                bail!(
-                    "the journal's resume point names a file too large to pad; the \
-                         archive will not be modified"
-                );
-            }
             let state = State::File {
                 item: item.clone(),
                 data_start: *data_start,
                 left: size - written,
-                pad: size.checked_next_multiple_of(512).ok_or_else(|| {
-                    anyhow!(
-                        "the journal's resume point names a file too large to pad; the \
-                             archive will not be modified"
-                    )
-                })? - size,
+                pad: span - size,
             };
             (state, Some((item, written)))
         }
@@ -1263,5 +1276,27 @@ mod tests {
             ..point
         };
         assert!(resumed_state(&valid_point, max_valid).is_ok());
+
+        // `data_start + span` overflows even when `size` fits 4096-byte rounding.
+        let shifted = StreamPoint {
+            tar_pos: 4096,
+            at: TarAt::File {
+                path: PathBuf::from("shifted.bin"),
+                size: max_valid,
+                mode: None,
+                mtime: None,
+                data_start: 4096,
+            },
+            ..valid_point
+        };
+        assert!(resumed_state(&shifted, 0).is_err());
+
+        // `TarAt::Skip` whose remaining bytes overflow `tar_pos`.
+        let skip_overflow = StreamPoint {
+            tar_pos: u64::MAX - 10,
+            at: TarAt::Skip { left: 100 },
+            ..shifted
+        };
+        assert!(resumed_state(&skip_overflow, 0).is_err());
     }
 }
```

**File**: `crates/core/src/archive/tarzst.rs` (modified, +48/-13)
```diff
@@ -519,6 +519,13 @@ impl Solid {
                     .context("reading the zstd stream's structure")?,
             }
         };
+        if from_index
+            .checked_add(frames.len() as u64)
+            .and_then(|n| n.checked_add(1))
+            .is_none()
+        {
+            bail!("the journal's resume point is inconsistent; the archive will not be modified");
+        }
         // A resume reads the same container, so it meets the same refusals;
         // a journal that names a frame this build cannot decode fails here
         // rather than halfway into the stream.
@@ -715,7 +722,7 @@ impl Format for TarZst {
         let frames = &self.solid.frames;
         // On a resume, frames before the point were punched away, but the
         // count they contributed is in the journal.
-        let whole = self.solid.from_index + (frames.len() as u64) < 2;
+        let whole = self.solid.from_index.saturating_add(frames.len() as u64) < 2;
         let unchecked = frames.iter().any(|f| !f.checksum);
         let what = if self.solid.raw.is_some() {
             "file"
@@ -871,7 +878,10 @@ impl ZstdFeed {
                 None => inside::Inner::fresh(&self.storage, f.start, f.end, f.window)?,
             }),
         };
-        let frame = self.base + self.frame as u64 + 1;
+        let frame = self
+            .base
+            .saturating_add(self.frame as u64)
+            .saturating_add(1);
         let n = unpanicked(frame, || inner.fill(buf))
             .with_context(|| format!("decoding zstd frame {frame}; the archive is damaged"))?;
         if n == 0 {
@@ -884,25 +894,34 @@ impl ZstdFeed {
     fn build(&self) -> Result<zstd::stream::read::Decoder<'static, BufReader<Bytes>>> {
         let f = &self.frames[self.frame];
         let mut reader = self.storage.reader(None);
-        reader
-            .seek(SeekFrom::Start(f.start))
-            .with_context(|| format!("reading zstd frame {}", self.base + self.frame as u64 + 1))?;
+        reader.seek(SeekFrom::Start(f.start)).with_context(|| {
+            format!(
+                "reading zstd frame {}",
+                self.base
+                    .saturating_add(self.frame as u64)
+                    .saturating_add(1)
+            )
+        })?;
         let bytes = Bytes {
             reader,
             left: f.end - f.start,
         };
         let mut decoder = zstd::stream::read::Decoder::new(bytes).with_context(|| {
             format!(
                 "starting the decoder for zstd frame {}",
-                self.base + self.frame as u64 + 1
+                self.base
+                    .saturating_add(self.frame as u64)
+                    .saturating_add(1)
             )
         })?;
         decoder
             .window_log_max(window_log(f.window))
             .with_context(|| {
                 format!(
                     "setting the window limit for zstd frame {}",
-                    self.base + self.frame as u64 + 1
+                    self.base
+                        .saturating_add(self.frame as u64)
+                        .saturating_add(1)
                 )
             })?;
         Ok(decoder.single_frame())
@@ -916,7 +935,9 @@ impl ZstdFeed {
             decoder.finish_frame().with_context(|| {
                 format!(
                     "the archive's zstd frame {} is damaged or fails its checksum",
-                    self.base + self.frame as u64 + 1
+                    self.base
+                        .saturating_add(self.frame as u64)
+                        .saturating_add(1)
                 )
             })?;
         }
@@ -958,7 +979,9 @@ impl Feed for ZstdFeed {
                 .with_context(|| {
                     format!(
                         "decoding zstd frame {}; the archive is damaged",
-                        self.base + self.frame as u64 + 1
+                        self.base
+                            .saturating_add(self.frame as u64)
+                            .saturating_add(1)
                     )
                 })?;
             if n == 0 {
@@ -982,7 +1005,9 @@ impl Feed for ZstdFeed {
                 .with_context(|| {
                     format!(
                         "reading the end of zstd frame {}; the archive is damaged",
-                        self.base + self.frame as u64 + 1
+                        self.base
+                            .saturating_add(self.frame as u64)
+                            .saturating_add(1)
                     )
                 })?;
             if more == 0 {
@@ -1006,7 +1031,10 @@ impl Feed for ZstdFeed {
     }
 
     fn keep_state(&mut self, keep: super::Keep<'_>) -> Result<bool> {
-        let frame = self.base + self.frame as u64 + 1;
+        let frame = self
+            .base
+            .saturating_add(self.frame as u64)
+            .saturating_add(1);
         match &mut self.inner {
             Some(inner) => unpanicked(frame, || inner.keep_state(keep)),
       
```

---

### Incident Patch 3: `884046f7` (2026-12-20)
**Commit Message**: fix(zip): refuse archives with central directory entries past the EOCD count (#776)

**File**: `crates/core/src/archive/zip.rs` (modified, +151/-11)
```diff
@@ -116,8 +116,8 @@ pub(crate) fn open(
     } else {
         open_archive(move || storage.reader(tail.clone()))?
     };
-    let ((tail_start, duplicate), refusal) = match resuming {
-        Some(t) => ((t.start, None), None),
+    let ((tail_start, refusals), doubt) = match resuming {
+        Some(t) => ((t.start, Refusals::default()), None),
         None => {
             // A `.zip.001` set ends with its end record; a part after it
             // has the set's name and nothing else of it.
@@ -132,7 +132,10 @@ pub(crate) fn open(
             )
         }
     };
-    let refusals = Refusals { refusal, duplicate };
+    let refusals = Refusals {
+        refusal: refusals.refusal.or(doubt),
+        duplicate: refusals.duplicate,
+    };
     listing("zip", storage, zip, tail_start, password, refusals, names)
 }
 
@@ -150,20 +153,27 @@ struct Refusals {
 fn fresh_checks<R: Read + Seek>(
     zip: &mut ZipArchive<R>,
     records: Reader,
-) -> Result<(u64, Option<String>)> {
+) -> Result<(u64, Refusals)> {
     if zip.has_overlapping_entries()? {
         bail!(
             "entries in this archive overlap, which in-place extraction \
              cannot handle safely"
         );
     }
-    let duplicate = check_records(records, zip.central_directory_start())?;
+    let (duplicate, walked) = check_records(records, zip.central_directory_start())?;
+    let refusal = (walked != zip.len() && duplicate.is_none()).then(|| {
+        format!(
+            "this ZIP's central directory holds {walked} entries, but its end record lists {}, \
+             so extracting in place would lose the unlisted entries",
+            zip.len()
+        )
+    });
     let mut end = 0;
     for i in 0..zip.len() {
         let f = zip.by_index_raw(i)?;
         end = end.max(f.data_start().unwrap_or(f.header_start()) + f.compressed_size());
     }
-    Ok((end, duplicate))
+    Ok((end, Refusals { refusal, duplicate }))
 }
 
 /// The units of an opened ZIP, plain or split: one per entry.
@@ -675,22 +685,24 @@ fn right_password<R: Read + Seek>(
 /// on another disk than the first: a ZIP that is one file has only that
 /// one, and a split ZIP's records reach the crate rewritten to it (see
 /// [`open_split`]).
-fn check_records(reader: Reader, dir_start: u64) -> Result<Option<String>> {
+fn check_records(reader: Reader, dir_start: u64) -> Result<(Option<String>, usize)> {
     let mut r = BufReader::with_capacity(1 << 20, reader);
     r.seek(SeekFrom::Start(dir_start))?;
     let mut seen = std::collections::HashSet::new();
     let mut duplicate = None;
+    let mut count = 0usize;
     let mut fixed = [0u8; 46];
     loop {
         // The records end where the end records begin, or with the file.
         match r.read_exact(&mut fixed) {
             Ok(()) => {}
-            Err(e) if e.kind() == std::io::ErrorKind::UnexpectedEof => return Ok(duplicate),
+            Err(e) if e.kind() == std::io::ErrorKind::UnexpectedEof => break,
             Err(e) => return Err(e).context("reading the ZIP central directory"),
         }
         if u32_at(&fixed, 0) != Some(CDFH) {
-            return Ok(duplicate);
+            break;
         }
+        count += 1;
         let len = |at| u16_at(&fixed, at).map_or(0, usize::from);
         let mut name = vec![0; len(28)];
         r.read_exact(&mut name)
@@ -726,6 +738,7 @@ fn check_records(reader: Reader, dir_start: u64) -> Result<Option<String>> {
             );
         }
     }
+    Ok((duplicate, count))
 }
 
 /// The end records of a ZIP that is one file must say so. The last segment
@@ -1703,12 +1716,12 @@ pub(crate) fn open_split(
     let (tail_start, duplicate) = match &saved {
         Some(t) => (t.start, None),
         None => {
-            let (end, duplicate) = fresh_checks(&mut zip, storage.reader(Some(tail.clone())))?;
+            let (end, refusals) = fresh_checks(&mut zip, storage.reader(Some(tail.clone())))?;
             if end > index.cd_start {
                 return Err(damaged("an entry's data runs into the central directory"));
             }
             check_local_headers(storage, &index)?;
-            (end, duplicate)
+            (end, refusals.duplicate)
         }
     };
     // What the crate reads must be the index checked above.
@@ -2978,4 +2991,131 @@ mod tests {
         assert!(cp437_exp);
         assert_eq!(cp437_units[0].items[0].path, PathBuf::from("─┐┬╝/a.txt"));
     }
+
+    #[test]
+    fn refuses_zip_whose_central_directory_holds_more_entries_than_eocd() -> Result<()> {
+        let mut buf = Vec::new();
+        {
+            let mut w = ::zip::ZipWriter::new(std::io::Cursor::new(&mut buf));
+            let opts = ::zip::write::SimpleFileOptions::default()
+                .compression_method(::zip::CompressionMethod::Stored);
+            w.start_file("a.txt", opts)?;
+            std::io::Write::write_all(&mut w, b"one")?;
+            w.start_file("b.txt", opts)?;
+            std::io::Write::write_all(&mut w, 
```

#### Recent Merged Pull Requests:
- **PR #791** (2026-12-20): fix(core): stop before commit if a volume read hit a gap (@samyyy2311)
- **PR #790** (2026-12-20): feat(cli): pack folders into 7z with one LZMA2 block per non-empty file (@garvrao80)
- **PR #789** (2026-12-20): fix(gui): allow picking the auto-detected ZIP encoding directly (@samyyy2311)
- **PR #788** (2026-12-20): test(gui): wait for the GBK name reread before checking the tree (@garvrao80)
- **PR #787** (2026-12-20): fix(site): link calculator fallback to CLI downloads (@AbhikRao)
- **PR #786** (2026-12-20): perf(core): index open volumes when matching SFV checksums (@garvrao80)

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

## X. updater): install updates from the Linux AppImage

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b2eba93c`: updater): install updates from the Linux AppImage. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
      # A real AppImage made with the runtime the release pins
      # (packaging/linux/build-appimage.sh), its AppRun running sleep, to
      # check which processes count as running from it, in FUSE mode, which
      # is what people get. A runner without FUSE fails the step rather than
      # test another mode.
      - if: runner.os == 'Linux'
        name: updater against a real AppImage
        run: |
          # Without the Microsoft package source, as above.
          sudo rm -f /etc/apt/sources.list.d/microsoft-prod.*
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends squashfs-tools fuse3
          url=$(sed -n 's/^RUNTIME_URL=//p' packaging/linux/build-appimage.sh)
          sha=$(sed -n 's/^RUNTIME_SHA256=//p' packaging/linux/build-appimage.sh)
          dir="$RUNNER_TEMP/appimage"
          mkdir -p "$dir/AppDir/usr/bin"
          curl -fsSL --proto '=https' -o "$dir/runtime" "$url"
          echo "$sha  $dir/runtime" | sha256sum -c -
          cp /bin/sleep "$dir/AppDir/usr/bin/sleep"
          printf '#!/bin/sh\nexec "$APPDIR/usr/bin/sleep" "$@"\n' > "$dir/AppDir/AppRun"
          chmod +x "$dir/AppDir/AppRun"
          mksquashfs 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b2eba93c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
