# Domain G — Architecture Intelligence: Architecture Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T06:55:50.267Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T06:55:50.267Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `b65cdd0e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T06:55:34.270Z  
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
> **Harvest Timestamp**: 2027-01-01T06:55:34.260Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 4472 stars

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
            session::clear_uncommitted(&job, &journal.output, None)?;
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
- **Issue #920** (2026-12-29): **extract - leaves folder modes and times unset under umask 0002 on Linux**
  *Symptoms*: On Linux with umask 0002, `extract -` leaves the mode and time of every folder below the output's top level unset. It also prints "Did not set the mode and time of N folders, since another user can rename entries above them", which isn't true here. Ubuntu, Debian and Fedora give ordinary users umask 0002 by default (user private groups, via pam_umask).  Repro on Ubuntu 24.04, current main:  ```sh umask 0002 mkdir -p src/a/b && echo hi > src/a/b/f && chmod 750 src/a && touch -d 2000-01-01 src/a tar -C src -cf a.tar a hatchzip extract - -o out --yes < a.tar stat -c '%a %y' out/a    # 775, the current time; expected 750 2000-01-01 ```  Why: the PipeTree path records a folder it creates as owned only when `protects(parent)` holds (`crates/core/src/platform/linux.rs`). Under umask 0002 the folders HatchZip makes itself, starting with `out`, are group-writable, so none of their children qualify, and `set_folder` returns `NotOwned` for each one. The fallback path (`HATCHZIP_PIPE_UNSUPPORTED=1`, `folders::apply`) sets the same folders correctly, so the two paths disagree.  Five tests in `crates/cli/tests/stdin.rs` fail under umask 0002 for the same reason: `a_new_folder_gets_its_header_under_an_existing_parent`, `folders_created_for_a_file_take_their_last_header`, `folder_modes_are_set_under_a_strict_umask`, `modes_and_times_are_set_and_special_bits_dropped` and `streams_without_files_extract_on_either_path`. CI runners use umask 0022, so CI doesn't see it. Found on the ARM64 VM from

- **Issue #715** (2026-12-15): **Tight-disk ZIP extraction can stop with the space plan short by tens of KB**
  *Symptoms*: On a nearly full disk, extracting the benchmark's `tree.zip` (many small files) in place on macOS (APFS disk image) sometimes stops partway with:  ``` 'tree/docs/d12/s21/f13852.txt' requires 222.2 KB and 196.3 KB is available ... 25.9 KB more is required ```  (exit 1, progress saved; resuming continues). The same setup finished 3 out of 3 times earlier the same day on another branch, so it is intermittent: the plan's estimate of the peak is short by tens of KB near the end of a tight run, when only one unit fits per batch.  Related to #603 (block allocation for many small files in the space plan, closed 2026-12-13), which made the estimate count allocation; this looks like a remaining gap of the same kind, possibly APFS metadata or allocation granularity that varies between runs.  No data is lost: the run stops before writing the file and the journal resumes it. Next step: reproduce with the benchmark scripts at a fixed free-space margin, log the planned vs actual allocation per batch, and find which part of the estimate is short.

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

### Incident Patch 1: `3ee80e02` (2026-12-31)
**Commit Message**: fix(fuzz): add xattr to fuzz/Cargo.lock and check it on pull requests (#978)

#953 added xattr to the core, and fuzz.yml now refuses a fuzz/Cargo.lock
that no longer matches, so every fuzz job on main failed. ci.yml's fuzz
build check now passes --locked, and also runs when the root Cargo.toml
changes, so a stale lockfile is caught before it reaches main.

**File**: `.github/workflows/ci.yml` (modified, +4/-2)
```diff
@@ -116,7 +116,7 @@ jobs:
             fi
             has '^crates/android/' && bridge=true
             has '^deny\.toml$' && deny=true
-            has '^(crates/core/|fuzz/|vendor/)' && fuzz=true
+            has '^(crates/core/|fuzz/|vendor/|Cargo\.toml$)' && fuzz=true
             has '^(crates/core/|vendor/|Cargo\.(toml|lock)$|rust-toolchain\.toml$)' && core=true
             has '^(crates/(core|cli|shell|explorer)/|vendor/|crates/gui/src/platform/|crates/gui/(build\.rs|Cargo\.toml|src/main\.rs)$|Cargo\.(toml|lock)$|rust-toolchain\.toml$|\.cargo/)' && windows=true
             has '^(vendor/.*|crates/core/src/platform/(macos|unix|mod)\.rs|crates/(shell|gui)/src/platform/(macos|mod)\.rs|crates/shell/src/platform/macos-quick-action\.wflow|crates/shell/tests/register\.rs|crates/gui/(build\.rs|Cargo\.toml)|Cargo\.lock|rust-toolchain\.toml)$' && macos=true
@@ -413,7 +413,9 @@ jobs:
           workspaces: fuzz
           save-if: ${{ github.ref == 'refs/heads/main' }}
       - run: rustup toolchain install nightly --profile minimal
-      - run: cargo +nightly check --manifest-path fuzz/Cargo.toml --bins --features rar
+      # --locked: fuzz.yml refuses a fuzz/Cargo.lock that no longer matches
+      # the core's dependencies, so catch that here, before main.
+      - run: cargo +nightly check --manifest-path fuzz/Cargo.toml --bins --features rar --locked
 
   # The sponsor pages must list what site/support.json says, the same check
   # pages.yml runs before a deploy. Python only, a few seconds.
```

**File**: `fuzz/Cargo.lock` (modified, +1/-0)
```diff
@@ -422,6 +422,7 @@ dependencies = [
  "unicode-normalization",
  "unrar-ng-sys",
  "windows-sys 0.61.2",
+ "xattr",
  "zeroize",
  "zip",
  "zstd",
```

---

### Incident Patch 2: `83e1e85d` (2026-12-30)
**Commit Message**: fix(watch): reject vanished later volumes, match wrapped DownloadChanged, and handle Windows meta_identity errors (#959)

**File**: `crates/cli/src/watch.rs` (modified, +40/-8)
```diff
@@ -143,8 +143,10 @@ impl Scan {
                 scan.blocked.insert(key.to_ascii_lowercase());
                 continue;
             }
-            let mut id = hatchzip_core::meta_identity(&path, &meta)
-                .with_context(|| format!("identifying {}", path.display()))?;
+            let Ok(mut id) = hatchzip_core::meta_identity(&path, &meta) else {
+                scan.blocked.insert(key.to_ascii_lowercase());
+                continue;
+            };
             // Attribute-only changes do not make a failed download new.
             id.ctime = (0, 0);
             scan.sets.entry(key).or_default().insert(name, id);
@@ -404,11 +406,7 @@ impl Watcher {
         self.flush()?;
         let result =
             totals.and_then(|_| extract(&self.args, &archive, output, &self.secret, watch));
-        if resume.is_none()
-            && result
-                .as_ref()
-                .is_err_and(|e| e.is::<storage::DownloadChanged>())
-        {
+        if resume.is_none() && result.as_ref().is_err_and(download_changed) {
             self.records.remove(&name);
             self.dirty = true;
             return Ok(false);
@@ -498,7 +496,7 @@ fn inspect(
             Ok(Some((files, job.remaining_size())))
         }
         Ok(_) => Ok(None),
-        Err(e) if e.is::<storage::DownloadChanged>() => Err(e),
+        Err(e) if download_changed(&e) => Err(e),
         Err(e) if e.is::<archive::MissingVolume>() => Ok(None),
         Err(e)
             if storage::names_a_volume(archive)
@@ -555,3 +553,37 @@ fn receipt(
     log.sync_all()?;
     Ok(())
 }
+
+fn download_changed(e: &anyhow::Error) -> bool {
+    e.chain().any(|c| {
+        c.is::<storage::DownloadChanged>()
+            || c.downcast_ref::<std::io::Error>()
+                .and_then(|io| io.get_ref())
+                .is_some_and(|inner| inner.is::<storage::DownloadChanged>())
+            || c.downcast_ref::<archive::Damaged>()
+                .is_some_and(|d| download_changed(&d.0))
+    })
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn download_changed_matches_io_and_damaged_wrappers() {
+        let direct = anyhow::Error::from(storage::DownloadChanged);
+        assert!(download_changed(&direct));
+
+        let io_err = anyhow::Error::from(std::io::Error::other(storage::DownloadChanged));
+        assert!(download_changed(&io_err));
+
+        let wrapped = io_err.context("reading volume");
+        assert!(download_changed(&wrapped));
+
+        let damaged = anyhow::Error::from(archive::Damaged(wrapped));
+        assert!(download_changed(&damaged));
+
+        let other = anyhow::anyhow!("unrelated");
+        assert!(!download_changed(&other));
+    }
+}
```

**File**: `crates/core/src/archive/storage.rs` (modified, +49/-6)
```diff
@@ -2320,13 +2320,21 @@ impl Reader {
             read_at(&first, &mut buf[..room], at)?
         } else {
             if self.open.as_ref().is_none_or(|(j, _)| *j != i) {
-                let file = match self.later.get(i - 1) {
-                    Some(held) => held.as_ref().and_then(|f| f.try_clone().ok()),
-                    None => File::open(&part.path).ok(),
+                let file = if let Some(watch) = &self.reads.watch {
+                    let f = match self.later.get(i - 1) {
+                        Some(Some(held)) => held.try_clone()?,
+                        Some(None) => return Err(io::Error::other(DownloadChanged)),
+                        None => platform::open_read_no_follow(&part.path)
+                            .map_err(|_| io::Error::other(DownloadChanged))?,
+                    };
+                    watch.check_file(&part.path, &f)?;
+                    Some(f)
+                } else {
+                    match self.later.get(i - 1) {
+                        Some(held) => held.as_ref().and_then(|f| f.try_clone().ok()),
+                        None => File::open(&part.path).ok(),
+                    }
                 };
-                if let (Some(watch), Some(f)) = (&self.reads.watch, &file) {
-                    watch.check_file(&part.path, f)?;
-                }
                 self.open = file.map(|f| (i, f));
             }
             match &self.open {
@@ -2335,6 +2343,9 @@ impl Reader {
             }
         };
         let n = if n == 0 {
+            if self.reads.watch.is_some() {
+                return Err(io::Error::other(DownloadChanged));
+            }
             self.reads.gaps.fetch_add(1, Ordering::Relaxed);
             buf[..room].fill(0);
             room
@@ -3127,4 +3138,36 @@ mod tests {
             Some(Path::new("game.z02"))
         );
     }
+
+    #[test]
+    fn watched_reader_rejects_vanished_later_volume_instead_of_zero_filling() {
+        let dir = tempfile::tempdir().unwrap();
+        let p1 = dir.path().join("set.zip.001");
+        let p2 = dir.path().join("set.zip.002");
+        fs::write(&p1, b"first").unwrap();
+        fs::write(&p2, b"second").unwrap();
+
+        let mut parts = std::collections::BTreeMap::new();
+        parts.insert(p1.clone(), platform::path_identity(&p1).unwrap());
+        parts.insert(p2.clone(), platform::path_identity(&p2).unwrap());
+        let watch = Arc::new(Watch {
+            id: "test".into(),
+            resume: false,
+            parts,
+        });
+
+        let mut storage = Storage::open(&p1, false).unwrap();
+        storage.reads = Arc::new(Reads::watching(watch));
+        storage.check_download().unwrap();
+        fs::remove_file(&p2).unwrap();
+
+        let mut reader = storage.reader(None);
+        reader.seek(SeekFrom::Start(5)).unwrap();
+        let mut buf = [0u8; 6];
+        let err = reader.read(&mut buf).unwrap_err();
+        assert!(
+            err.get_ref().is_some_and(|e| e.is::<DownloadChanged>()),
+            "expected DownloadChanged, got {err:?}"
+        );
+    }
 }
```

---

### Incident Patch 3: `b65cdd0e` (2026-12-31)
**Commit Message**: fix(extract): finish a --keep-both run interrupted while putting files back (#958)

* fix(extract): finish a --keep-both run interrupted while putting files back

* fix(extract): journal completed links before restoring existing files

* fix(extract): distinguish published links from missing backups on resume

* fix(extract): record link identities and final names before settlement

* fix(extract): retire durable links before putting originals back

* fix(extract): distinguish pending links from legacy settlement on resume

* fix(extract): preserve unknown backups and guard pending links across upgrades

* fix(extract): verify finished link targets and budget for backup identities

* fix(extract): finish legacy replacements and keep recovery files outside the output

* fix(extract): restrict legacy backup deletion to plain replacement

* fix(journal): keep merge runs at version 21

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -24,6 +24,10 @@ When a version is tagged, the release workflow publishes its section below as th
 
 - The same HatchZip icon on Windows, Linux, Android and the website as on macOS.
 
+### Fixed
+
+- An extraction with `--keep-both` or `--skip-existing` can now resume after putting an existing file back at the target of a hard link.
+
 ## [0.2.1] - 2026-12-30
 
 ### Added
```

**File**: `crates/cli/tests/rar.rs` (modified, +67/-0)
```diff
@@ -3971,6 +3971,73 @@ fn rar5_picked_reference_volumes_stay_bound_on_resume() {
     }
 }
 
+#[test]
+fn rar5_keep_both_resumes_after_settling_a_reference_target() {
+    let v = Version::Five;
+    let data = noise(6000, 3);
+    let entries = [
+        entry("source", data.clone()),
+        link_entry(v, "hard", 4, b"source"),
+        link_entry(v, "copy", 5, b"source"),
+    ];
+    for (keep, base) in [(false, 13), (true, 12)] {
+        let tmp = TempDir::new().unwrap();
+        let other = TempDir::new().unwrap();
+        let first = write_rar(tmp.path(), v, &entries, Some(2048), Naming::Part);
+        let second = other.path().join("set.part2.rar");
+        fs::rename(tmp.path().join("set.part2.rar"), &second).unwrap();
+        let out = tmp.path().join("out");
+        fs::create_dir(&out).unwrap();
+        fs::write(out.join("source"), b"mine").unwrap();
+        let mut args = vec![
+            "extract",
+            "--parts",
+            "--keep-both",
+            "--keep-free",
+            "0",
+            "--yes",
+            "-o",
+            out.to_str().unwrap(),
+        ];
+        if keep {
+            args.push("--keep-archive");
+        }
+        args.extend([first.to_str().unwrap(), second.to_str().unwrap()]);
+        let crash = hatchzip(
+            &args,
+            &[
+                ("HATCHZIP_BATCH_ENTRIES", "100"),
+                ("HATCHZIP_CRASH_AT", "after-journal"),
+            ],
+        );
+        assert!(aborted(&crash), "{}", text(&crash));
+        let journal = || {
+            serde_json::from_slice::<serde_json::Value>(&fs::read(&side_files(&first)[0]).unwrap())
+                .unwrap()
+        };
+        let pending = journal();
+        assert_eq!(pending["version"], 23);
+        assert_eq!(pending["base_version"], 22);
+        assert_eq!(pending["pending_base_version"], base);
+        let crash = extract(&first, &out, &[("HATCHZIP_CRASH_AT", "settle")]);
+        assert!(aborted(&crash), "{}", text(&crash));
+        assert_eq!(journal()["version"], base);
+        assert_eq!(fs::read(out.join("source")).unwrap(), b"mine");
+        assert_ok(&extract(&first, &out, &[]));
+        assert_eq!(fs::read(out.join("source")).unwrap(), b"mine");
+        for name in ["source (2)", "hard", "copy"] {
+            assert_eq!(fs::read(out.join(name)).unwrap(), data);
+        }
+        fs::write(out.join("hard"), b"edited").unwrap();
+        assert_eq!(fs::read(out.join("source (2)")).unwrap(), b"edited");
+        assert_eq!(fs::read(out.join("copy")).unwrap(), data);
+        assert_eq!(first.exists(), keep);
+        assert_eq!(second.exists(), keep);
+        assert!(!out.join(".hatchzip-replaced").exists());
+        assert!(!side_files(&first)[0].exists());
+    }
+}
+
 #[test]
 fn rar5_references_resume_across_volumes_and_after_the_last_commit() {
     let v = Version::Five;
```

**File**: `crates/cli/tests/replace.rs` (modified, +770/-0)
```diff
@@ -794,6 +794,776 @@ fn a_skipped_file_at_a_link_path_resumes() {
     assert_consumed(&archive);
 }
 
+fn linked_tar() -> (TempDir, PathBuf, PathBuf) {
+    linked_tar_with_extra(false)
+}
+
+fn linked_tar_with_extra(extra: bool) -> (TempDir, PathBuf, PathBuf) {
+    let tmp = TempDir::new().unwrap();
+    let archive = tmp.path().join("links.tar");
+    let mut tar = tar::Builder::new(Vec::new());
+    let mut file = tar::Header::new_gnu();
+    file.set_size(7);
+    file.set_mode(0o644);
+    if extra {
+        tar.append_data(&mut file, "extra", &b"another"[..])
+            .unwrap();
+    }
+    tar.append_data(&mut file, "a", &b"archive"[..]).unwrap();
+    let mut link = tar::Header::new_gnu();
+    link.set_entry_type(tar::EntryType::Link);
+    link.set_size(0);
+    link.set_mode(0o644);
+    tar.append_link(&mut link, "b", "a").unwrap();
+    fs::write(&archive, tar.into_inner().unwrap()).unwrap();
+    let out = tmp.path().join("out");
+    fs::create_dir(&out).unwrap();
+    fs::write(out.join("a"), b"mine").unwrap();
+
+    (tmp, archive, out)
+}
+
+// Keep the real archive offsets and tail checksum, but write the policy and
+// progress fields as 0.2.1 did, without backup identities or a link marker.
+fn legacy_replace_fixture(archive: &Path, out: &Path, mixed: bool) {
+    let first = replace(
+        archive,
+        out,
+        &[
+            ("HATCHZIP_BATCH_ENTRIES", "1"),
+            ("HATCHZIP_CRASH_AT", "after-extract"),
+        ],
+    );
+    assert!(!first.status.success());
+    let path = &side_files(archive)[0];
+    let current: serde_json::Value = serde_json::from_slice(&fs::read(path).unwrap()).unwrap();
+    assert_eq!(current["replace"]["moved"], true);
+    let mut legacy = serde_json::json!({
+        "version": 5, "format": "tar", "parts": current["parts"],
+        "tail_start": current["tail_start"], "tail_crc": current["tail_crc"],
+        "output": current["output"], "total_size": current["total_size"],
+        "committed_len": current["committed_len"], "links": [], "resume": null,
+        "replace": {"moved": true}
+    });
+    if mixed {
+        legacy["version"] = 6.into();
+        legacy["replace"]["both"] = serde_json::json!(["a"]);
+    }
+    fs::write(path, serde_json::to_vec(&legacy).unwrap()).unwrap();
+}
+
+fn unlinked_tar() -> (TempDir, PathBuf, PathBuf) {
+    let tmp = TempDir::new().unwrap();
+    let archive = tmp.path().join("x.tar");
+    let out = tmp.path().join("out");
+    fs::create_dir(&out).unwrap();
+    let mut tar = tar::Builder::new(Vec::new());
+    for (name, bytes) in [("extra", b"another"), ("a", b"archive")] {
+        let mut header = tar::Header::new_gnu();
+        header.set_size(7);
+        header.set_mode(0o644);
+        tar.append_data(&mut header, name, &bytes[..]).unwrap();
+    }
+    fs::write(&archive, tar.into_inner().unwrap()).unwrap();
+    fs::write(out.join("extra"), b"my extra").unwrap();
+    (tmp, archive, out)
+}
+
+#[test]
+fn legacy_choices_preserve_unlisted_backups() {
+    for choice in ["--keep-both", "--skip-existing"] {
+        for renamed in [true, false] {
+            let (tmp, archive, out) = unlinked_tar();
+            let extract = |env: &[(&str, &str)]| {
+                run(
+                    &["extract", choice, "--keep-free", "0", "--yes"],
+                    &archive,
+                    &out,
+                    env,
+                )
+            };
+            let stopped = extract(&[
+                ("HATCHZIP_BATCH_ENTRIES", "1"),
+                ("HATCHZIP_CRASH_AT", "after-extract"),
+                ("HATCHZIP_CRASH_AFTER", "1"),
+            ]);
+            assert!(!stopped.status.success());
+            let path = &side_files(&archive)[0];
+            let mut journal: serde_json::Value =
+                serde_json::from_slice(&fs::read(path).unwrap()).unwrap();
+            assert_eq!(journal["version"], 6);
+            journal
+                .as_object_mut()
+                .unwrap()
+                .remove("links_retired_before_settle");
+            fs::write(path, serde_json::to_vec(&journal).unwrap()).unwrap();
+            let backup = out.join(ASIDE).join("a");
+            if renamed {
+                fs::rename(out.join(ASIDE).join("extra"), &backup).unwrap();
+            } else {
+                fs::write(&backup, b"my extra").unwrap();
+            }
+            let resumed = extract(&[]);
+            assert!(!resumed.status.success(), "{choice}, renamed={renamed}");
+            assert!(
+                stderr(&resumed).contains("still holds files"),
+                "{}",
+                stderr(&resumed)
+            );
+            assert_eq!(fs::read(&backup).unwrap(), b"my extra");
+            fs::rename(&backup, tmp.path().join("safe")).unwrap();
+            assert_ok(&extract(&[]));
+            assert_eq!(fs::read(out.join("a")).unwrap(), b"archive");
+            assert_eq!(
+                fs::read(out.join("extra
```

**File**: `crates/core/src/engine.rs` (modified, +154/-26)
```diff
@@ -180,6 +180,11 @@ pub(crate) fn json_len<T: serde::Serialize + ?Sized + AsRef<std::ffi::OsStr>>(va
 /// bytes of state at most.
 const POINT_BOUND: u64 = 2 * 32 * 1024 + 1024;
 
+/// Besides its path key, a backup identity takes at most 173 JSON bytes
+/// (three u64s, two timestamp pairs, field names and punctuation). A
+/// finished hard link target with its checkpoint and mtime takes less.
+const IDENTITY_BOUND: u64 = 176;
+
 /// What the journal of a run over `units` holds at most, besides what
 /// depends on the output folder ([`journal_bound_in`]) and on the archive's
 /// volumes: its fixed fields, every link with its path and target, a resume
@@ -201,8 +206,10 @@ pub(crate) fn journal_bound_of(
             // The target is the link's data, `size` bytes, any of which
             // JSON may have to escape.
             Kind::Symlink => i.size.saturating_mul(6),
-            // A target digest as a JSON byte array and copy metadata.
-            Kind::HardLink(to) | Kind::FileCopy(to) => json_len(to).saturating_add(256),
+            // A RAR digest and copy metadata, plus the pending target identity.
+            Kind::HardLink(to) | Kind::FileCopy(to) => json_len(to)
+                .saturating_mul(2)
+                .saturating_add(256 + IDENTITY_BOUND),
             _ => continue,
         };
         bytes = bytes
@@ -241,7 +248,11 @@ pub(crate) fn journal_bound_in(units: &[Unit], out: &Path, case_folders: u64) ->
     let mut folders: BTreeSet<&Path> = BTreeSet::new();
     for i in units.iter().flat_map(|u| &u.items) {
         if fs::symlink_metadata(out.join(&i.path)).is_ok() && i.kind != Kind::Dir {
-            bytes = bytes.saturating_add(json_len(&i.path)).saturating_add(8);
+            // The choice may be Replace, which records the original's
+            // identity under this path instead of just listing its name.
+            bytes = bytes
+                .saturating_add(json_len(&i.path))
+                .saturating_add(IDENTITY_BOUND);
         }
         let own = (i.kind == Kind::Dir).then_some(i.path.as_path());
         folders.extend(own.into_iter().chain(i.path.ancestors().skip(1)));
@@ -1486,7 +1497,16 @@ impl Job {
         job.owned.clone_from(&journal.owned);
         job.staging.clone_from(&journal.staging);
         job.skipped = journal.skip_damaged;
-        job.journal_len = serde_json::to_vec(journal).ok().map(|b| b.len() as u64);
+        job.journal_len = serde_json::to_vec(journal).ok().map(|b| {
+            journal
+                .links
+                .iter()
+                .filter(|l| l.kind != LinkKind::Symbolic)
+                .fold(b.len() as u64, |len, link| {
+                    len.saturating_add(json_len(&link.target))
+                        .saturating_add(IDENTITY_BOUND)
+                })
+        });
         job.pending_links = journal.links.iter().map(|l| l.path.clone()).collect();
         job.case_clashes.recorded.clone_from(&journal.case_folders);
         job.case_clashes.recorded_beyond_ascii = journal.case_beyond_ascii;
@@ -4418,6 +4438,7 @@ impl Finished {
         warning: Option<String>,
         out: &Path,
         beside: Vec<replace::Beside>,
+        renamed_symlinks: Vec<RenamedSymlink>,
     ) -> Self {
         let (list, failed) = match write_damaged_list(journal, out) {
             Ok(list) => (list, None),
@@ -4438,7 +4459,7 @@ impl Finished {
             damaged: journal.damaged.clone(),
             list,
             beside,
-            renamed_symlinks: renamed_symlinks(journal),
+            renamed_symlinks,
         }
     }
 
@@ -4569,6 +4590,9 @@ impl Run<'_> {
         if let Some(r) = self.journal.replace.as_mut()
             && !r.moved
         {
+            // Cache the temporary journal reservation while the collisions
+            // are still visible, even when the caller skipped the space plan.
+            self.job.journal_bound(&out);
             replace::set_aside(&self.job, &out, flush_names, r.merge.then_some(&r.both))?;
             r.moved = true;
             self.journal.save(&self.paths)?;
@@ -5111,6 +5135,23 @@ impl Run<'_> {
         // both change in the same atomic write.
         self.journal.resume = None;
         self.journal.done = end == self.job.units.len();
+        // The marker rules out a restored original, but the person can
+        // still replace a target between the final commit and link creation.
+        let pending = self.journal.done && puts_files_back(&self.journal);
+        if pending {
+            self.journal.links_retired_before_settle = true;
+            for link in as_made(&self.journal.links)
+                .into_iter()
+                .filter(|l| l.kind != LinkKind::Symbolic)
+            {
+                let path = out.join(&link.target);
+                let id = platform::path_identity(&path)
+                    .with_context(|| format!("checking hard link target {}", path.display()))?;
+                self.journal
+         
```

**File**: `crates/core/src/journal.rs` (modified, +103/-11)
```diff
@@ -123,10 +123,12 @@ const RENAMED_VERSION: u32 = 20;
 // Older readers can move a file that appeared after the journal was
 // written without recording it among the copies to put back.
 const MERGE_VERSION: u32 = 21;
+// Older builds could replay pending links onto originals restored between runs.
+const PENDING_TARGETS_VERSION: u32 = 22;
 // Older readers can link to a changed target and discard a skipped
 // reference's original file when settling replacements.
 const RAR_REFERENCE_VERSION: u32 = 23;
-const READABLE: [u32; 21] = [
+const READABLE: [u32; 22] = [
     2,
     3,
     4,
@@ -147,6 +149,7 @@ const READABLE: [u32; 21] = [
     EXPLICIT_NAMES_VERSION,
     RENAMED_VERSION,
     MERGE_VERSION,
+    PENDING_TARGETS_VERSION,
     RAR_REFERENCE_VERSION,
 ];
 /// What an extraction of a native split ZIP keeps at `<stem>.zip.hatchzip`
@@ -357,6 +360,13 @@ pub struct Journal {
     /// Links are made last, so nothing extracted can be written through one
     /// and every hard link's target already exists.
     pub links: Vec<Link>,
+    /// This writer clears durable links before putting back any originals.
+    /// An older writer could leave those links listed during settlement.
+    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
+    pub links_retired_before_settle: bool,
+    /// Only these originals were chosen for deletion after extraction.
+    #[serde(default, skip_serializing_if = "std::collections::BTreeMap::is_empty")]
+    pub(crate) discard_backups: std::collections::BTreeMap<PathBuf, crate::platform::Identity>,
     /// The large file being extracted while its archive bytes are freed, if
     /// one is in progress. It always belongs to the highest uncommitted unit.
     #[serde(default)]
@@ -1256,6 +1266,7 @@ fn remove_one(p: &Path) -> Result<()> {
 }
 
 pub struct Plan {
+    pub(crate) discard_backups: std::collections::BTreeMap<PathBuf, crate::platform::Identity>,
     pub format: &'static str,
     pub tail_start: u64,
     pub output: PathBuf,
@@ -1655,6 +1666,8 @@ impl Journal {
             total_size: plan.total_size,
             committed_len: storage.original_len(),
             links: Vec::new(),
+            links_retired_before_settle: true,
+            discard_backups: plan.discard_backups,
             resume: None,
             done: false,
             restoring: None,
@@ -1714,12 +1727,11 @@ impl Journal {
         struct Versioned {
             version: u32,
             base_version: Option<u32>,
+            pending_base_version: Option<u32>,
         }
-        let Versioned {
-            version,
-            base_version,
-        } = serde_json::from_slice(&bytes)
+        let header = serde_json::from_slice::<Versioned>(&bytes)
             .with_context(|| format!("{} is damaged", paths.journal.display()))?;
+        let version = header.version;
         if version == STUB_VERSION {
             bail!(
                 "{} marks {} as the last part of a split ZIP being extracted from its .z01 part. \
@@ -1753,7 +1765,7 @@ impl Journal {
             if !journal.needs_reference_reader() {
                 bail!("{} is damaged", paths.journal.display());
             }
-            journal.version = match base_version {
+            journal.version = match header.base_version {
                 Some(v) if READABLE.contains(&v) && v != RAR_REFERENCE_VERSION => v,
                 Some(_) => bail!("{} is damaged", paths.journal.display()),
                 None if journal.chosen_volumes(&paths.archive) => {
@@ -1768,9 +1780,19 @@ impl Journal {
                     journal.disk_version()
                 }
             };
-        } else if base_version.is_some() {
+        } else if header.base_version.is_some() {
             bail!("{} is damaged", paths.journal.display());
         }
+        // Unwrap the temporary version before checking the normal format,
+        // including selected volumes and archives left to the front end.
+        if journal.version == PENDING_TARGETS_VERSION {
+            let base = header
+                .pending_base_version
+                .filter(|v| READABLE.contains(v) && *v < PENDING_TARGETS_VERSION)
+                .filter(|_| journal.pending_targets())
+                .with_context(|| format!("{} is damaged", paths.journal.display()))?;
+            journal.version = base;
+        }
         // The 7z point version says nothing about the other fields, which
         // are checked against the version they would be written as without
         // the point.
@@ -1916,7 +1938,12 @@ impl Journal {
         // Each is joined to the output folder and renamed, so each must stay
         // inside it.
         if let Some(r) = &journal.replace
-            && !r.keep.iter().chain(&r.both).all(inside)
+            && !r
+                .keep
+                .iter()
+                .chain(&r.both)
+                .chain(journal.discard_backups.keys())
+                .all(inside)
         {
          
```

**File**: `crates/core/src/ownership.rs` (modified, +25/-0)
```diff
@@ -39,6 +39,8 @@ pub(crate) struct Created {
     file: u64,
     size: u64,
     checkpoint: u64,
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    mtime: Option<(i64, u32)>,
 }
 
 impl Created {
@@ -48,9 +50,32 @@ impl Created {
             file: id.file,
             size,
             checkpoint: 0,
+            mtime: None,
         }
     }
 
+    pub(crate) fn finished(id: platform::Identity) -> Self {
+        Self {
+            checkpoint: id.size,
+            mtime: Some(id.mtime),
+            ..Self::new(id, id.size)
+        }
+    }
+
+    pub(crate) fn check_finished(mut self, path: &Path) -> Result<()> {
+        // Early version 22 journals recorded a zero checkpoint even for a
+        // finished target. A partial file can never serve as a link target.
+        self.checkpoint = self.size;
+        let id = self.at(path)?;
+        if self.mtime.is_some_and(|mtime| mtime != id.mtime) {
+            bail!(
+                "{} changed since extraction. Restore the extracted file before resuming",
+                path.display()
+            );
+        }
+        Ok(())
+    }
+
     pub(crate) fn complete(self, id: &platform::Identity) -> bool {
         (self.volume, self.file, self.size) == (id.volume, id.file, id.size)
     }
```

**File**: `crates/core/src/replace.rs` (modified, +64/-11)
```diff
@@ -452,7 +452,7 @@ fn beside_of(out: &Path, rel: &Path, beside: &Path) -> Beside {
     }
 }
 
-/// Shared runs and merges may find files the run never put aside.
+/// A run may find files it never put aside.
 /// Remove only folders that end empty and report anything left.
 pub(crate) fn remove_emptied(out: &Path) -> Result<()> {
     fn prune(dir: &Path) -> io::Result<bool> {
@@ -477,8 +477,8 @@ pub(crate) fn remove_emptied(out: &Path) -> Result<()> {
     }
     if !prune(&aside).with_context(|| format!("removing {}", platform::shown_path(&aside)))? {
         bail!(
-            "{} still holds files that were in the folder and could not be put back. Move them \
-             where they belong, then run the same command again",
+            "{} still holds files. Move them somewhere safe outside the output folder \
+             without overwriting any extracted files, then run the same command again",
             platform::shown_path(&aside)
         );
     }
@@ -544,7 +544,7 @@ pub(crate) fn put_back(out: &Path, over: Option<&dyn Fn(&Path) -> bool>) -> Resu
     let rels: Vec<&Path> = files.iter().map(PathBuf::as_path).collect();
     flush(out, &rels)?;
     if stay == 0 {
-        remove(out)?;
+        remove_emptied(out)?;
     }
     Ok(stay)
 }
@@ -1032,16 +1032,69 @@ pub(crate) fn set_aside_holds(out: &Path, rel: &Path) -> bool {
     fs::symlink_metadata(folder(out).join(rel)).is_ok()
 }
 
-/// Deletes the files set aside, once the extraction is complete.
-pub(crate) fn remove(out: &Path) -> Result<()> {
+/// Plain legacy Replace had no backup identities. Leave hard link endpoints
+/// for inspection. Compare file IDs so a difference in
+/// spelling on a case-insensitive volume cannot hide a protected backup.
+pub(crate) fn remove_legacy_backups(out: &Path, links: &[crate::journal::Link]) -> Result<()> {
     let aside = folder(out);
-    // Never follows a link: one in the folder is removed, not its target.
-    match fs::remove_dir_all(&aside) {
-        Err(e) if e.kind() != io::ErrorKind::NotFound => {
-            Err(e).with_context(|| format!("removing {}", platform::shown_path(&aside)))
+    if !fs::symlink_metadata(&aside).is_ok_and(|m| m.is_dir()) {
+        return Ok(());
+    }
+    let endpoints = links
+        .iter()
+        .filter(|l| l.kind != crate::journal::LinkKind::Symbolic)
+        .flat_map(|l| [&l.path, &l.target]);
+    let mut protected = HashSet::new();
+    for rel in endpoints {
+        let path = aside.join(rel);
+        match platform::path_identity(&path) {
+            Ok(id) => {
+                protected.insert((id.volume, id.file));
+            }
+            Err(e) if e.kind() == io::ErrorKind::NotFound => {}
+            Err(e) => {
+                return Err(e).with_context(|| format!("checking {}", platform::shown_path(&path)));
+            }
         }
-        _ => Ok(()),
     }
+    let mut files = Vec::new();
+    walk(&aside, &aside, &mut files)?;
+    for rel in files {
+        let path = aside.join(&rel);
+        if engine::link_on_the_way(out, &rel).is_none()
+            && fs::symlink_metadata(out.join(&rel)).is_ok_and(|m| !m.is_dir())
+            && let Ok(id) = platform::path_identity(&path)
+            && !protected.contains(&(id.volume, id.file))
+        {
+            fs::remove_file(&path)
+                .with_context(|| format!("removing {}", platform::shown_path(&path)))?;
+        }
+    }
+    Ok(())
+}
+
+/// A renamed backup or a file added between runs must survive cleanup.
+pub(crate) fn remove_recorded(
+    out: &Path,
+    records: &std::collections::BTreeMap<PathBuf, platform::Identity>,
+) -> Result<()> {
+    let aside = folder(out);
+    if !fs::symlink_metadata(&aside).is_ok_and(|m| m.is_dir()) {
+        return Ok(());
+    }
+    for (rel, record) in records {
+        let path = aside.join(rel);
+        // A rename changes ctime, but leaves the file number, size and mtime.
+        if engine::link_on_the_way(&aside, rel).is_none()
+            && let Ok(id) = platform::path_identity(&path)
+            && (id.volume, id.file, id.size, id.mtime)
+                == (record.volume, record.file, record.size, record.mtime)
+        {
+            fs::remove_file(&path)
+                .with_context(|| format!("removing {}", platform::shown_path(&path)))?;
+        }
+    }
+    Ok(())
 }
 
 /// The files and links under `dir`, relative to `root`.
```

**File**: `crates/core/src/restore.rs` (modified, +1/-0)
```diff
@@ -261,6 +261,7 @@ fn restore_loaded(
     // archive only waits to be removed. Truncating it back would leave a
     // file that is no longer the original and no longer an archive.
     if journal.done {
+        engine::check_pending_replacements(&journal, paths)?;
         if !journal.links.is_empty() {
             return Err(AllExtracted(
                 "every entry is already extracted, so there is nothing to restore; only the \
```

#### Recent Merged Pull Requests:
- **PR #981** (2026-12-31): fix(extract): say a folder or link is one when -o is given (@AbhikRao)
- **PR #980** (2026-12-31): fix(convert): name the ZIP of game.img.xz game.img.zip (@AbhikRao)
- **PR #979** (2026-12-31): fix(watch): wait for a download that aria2 or axel is still writing (@AbhikRao)
- **PR #978** (2026-12-31): fix(fuzz): add xattr to fuzz/Cargo.lock and check it on pull requests (@xevrion)
- **PR #974** (2026-12-31): fix(edit): add and rename names that hold "=" (@AbhikRao)
- **PR #968** (2026-12-30): ci: align OSV accepted risks and run osv-scanner (@011010)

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

## X. fuzz): add xattr to fuzz/Cargo.lock and check it on pull requests

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3ee80e02`: fuzz): add xattr to fuzz/Cargo.lock and check it on pull requests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            has '^(crates/core/|fuzz/|vendor/|Cargo\.toml$)' && fuzz=true
      # --locked: fuzz.yml refuses a fuzz/Cargo.lock that no longer matches
      # the core's dependencies, so catch that here, before main.
      - run: cargo +nightly check --manifest-path fuzz/Cargo.toml --bins --features rar --locked
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            has '^(crates/core/|fuzz/|vendor/)' && fuzz=true
      - run: cargo +nightly check --manifest-path fuzz/Cargo.toml --bins --features rar
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3ee80e02` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
