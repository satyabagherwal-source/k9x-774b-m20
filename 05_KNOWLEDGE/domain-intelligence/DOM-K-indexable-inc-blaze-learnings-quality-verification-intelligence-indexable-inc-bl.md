# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: indexable-inc-blaze-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc-blaze-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T12:32:19.103Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-indexable-inc-blaze-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc-blaze-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T12:32:19.103Z`  
> **Learning ID**: `LEARN-EVO-indexable-inc-blaze-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from indexable-inc-blaze-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source**: github ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Source Version**: `feca6104`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T12:32:08.267Z  
> **Learning ID**: `learn-github-indexable-inc-blaze`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): indexable-inc/blaze

> **Canonical Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T12:32:08.259Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `indexable-inc/blaze`
- **Description**: Incremental rust builds up to 92x faster than cargo/rustc. Backed by Y Combinator (F26).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3397 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/blaze-blake3/src/engine.rs`
```
//! The one seam every strategy of the crate is chosen at (rule 78), chosen by the caller once and
//! passed in (rule 75): how a lone block is compressed ([`Single`]), how many chunks, parents or
//! short inputs go side by side ([`Degree`]), how a batch of two runs ([`Pair`]), and which
//! vector instructions the wide code may use
//! ([`Isa`], a proof that the CPU has them). Every [`Engine`] computes the same bytes, BLAKE3's;
//! `tests/engines.rs` holds each one to the official crate at every length to five chunks and
//! one byte, one shot and streamed in drawn pieces, in every mode.
//!
//! The entries that take no engine (`hash`, `Hasher::new`, `hash_many`, ...) run
//! [`Engine::detected`]: the defaults below on this CPU.
//! On aarch64 that is a constant; on x86-64 it reads [`crate::cpu`]'s process-wide
//! cache of CPUID, the one ambient read left in the crate (D170 moves it to blaze-sys, which
//! will make the value once and hand it in).

/// How one block is compressed where only one is ready: a chunk hashed alone, a chunk's last
/// block, a lone parent, the root, every input of at most a chunk hashed by itself.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum Single {
    /// The sixteen state words in sixteen general registers, each half-round's four G
    /// functions side by side on the core's integer units (`crate::compress`). The default.
    Scalar,
    /// On AArch64 this requests the scalar kernel, as vector wrappers can remain calls.
    /// Elsewhere, the state as four rows of four `u32` lanes (`core::simd::u32x4`): a round is the column
    /// step on whole rows, the diagonal turned into columns by rotating rows 1 to 3 by one, two
    /// and three lanes, the diagonal step, and the turn undone (`crate::rows`). What the
    /// official crate runs on SSE4.1 and AVX-512; on NEON it has no such form.
    Rows,
}

/// How many independent compressions run side by side: whole chunks of one input, parents of
/// one tree level, or short inputs of `hash_many`. A batch narrower than the degree runs at the
/// narrowest power of two that holds it (three chunks at four lanes, the fourth lane idle).
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum Degree {
    /// One at a time, by [`Single`]: no lanes.
    One,
    /// Two lanes, half an SSE register per word on x86-64.
    Two,
    /// Four lanes, scalar on AArch64 or one SSE register per word.
    Four,
    /// Eight lanes, one AVX2 register per word.
    Eight,
    /// Sixteen lanes, one AVX-512 register per word.
    Sixteen,
}

impl Degree {
    /// Every degree, narrowest first: what the tests and the cost table run.
    pub const ALL: [Degree; 5] = [Degree::One, Degree::Two, Degree::Four, Degree::Eight, Degree::Sixteen];

    /// The lanes this degree runs.
    pub const fn lanes(self) -> usize {
        match self {
            Degree::One => 1,
            Degree::Two => 2,
            Degree::Four => 4,
            Degree::Eight => 8,
            Degree::Sixteen => 16,
        }
    }
}

/// How a batch exactly two wide runs, where the degree is two or more: two chunks of one input
/// (a 2 KiB input, or a subtree's last two), two parents of one level (the last level below a
/// root of four chunks). Wider batches always run in lanes.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum Pair {
    /// Two independent lanes, scalar on AArch64. The default on x86-64
    /// ([`Isa::default_pair`]).
    Lanes,
    /// Two scalar compressions in general registers, step for step (`crate::pair`): eight
    /// independent chains a half-round on the integer units, one `ror` a rotation.
    Interleaved,
}

impl Pair {
    /// Both forms: what the tests and the cost table run.
    pub const ALL: [Pair; 2] = [Pair::Lanes, Pair::Interleaved];
}

/// The vector instructions the wide code may use, and the proof that this CPU has them: a value
/// other than [`Isa::BASELINE`] is made only by an `unsafe` constructor whose caller promised
/// the feature, or by [`Isa::detected`] after CPUID said so.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub struct Isa {
    kind: IsaKind,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub(crate) enum IsaKind {
    /// The target's baseline, using scalar compression on AArch64 and SSE2 on x86-64.
    Baseline,
    /// x86-64's AVX2: the lanes compiled inside `#[target_feature(enable = "avx2")]` functions.
    #[cfg(target_arch = "x86_64")]
    Avx2,
    /// x86-64's AVX-512F: the lanes compiled inside `#[target_feature(enable = "avx512f")]`.
    #[cfg(target_arch = "x86_64")]
    Avx512,
}

impl Isa {
    /// The target's baseline vectors, on every CPU of the target.
    pub const BASELINE: Isa = Isa { kind: IsaKind::Baseline };

    // Dispatch may inspect the proof but cannot construct it from an IsaKind.
    #[cfg(target_arch = "x86_64")]
    pub(crate) const fn kind(self) -> IsaKind {
        self.kind
    }

    /// AVX2's 256-bit vectors.
    ///
    /// # Safety
    ///
    /// Every CPU that uses this value or its copies must support AVX2 and its
    /// prerequisites (including AVX and SSE4.2), with OS support for XMM/YMM state.
    #[cfg(target_arch = "x86_64")]
    #[expect(unsafe_code, reason = "a constructor whose contract is the CPU's AVX2")]
    pub const unsafe fn avx2_unchecked() -> Isa {
        Isa { kind: IsaKind::Avx2 }
    }

    /// AVX-512F's 512-bit vectors.
    ///
    /// # Safety
    ///
    /// Every CPU that uses this value or its copies must support AVX-512F and its
    /// prerequisites (including AVX2, FMA and F16C), with OS support for XMM,
    /// YMM, ZMM and opmask state.
    #[cfg(target_arch = "x86_64")]
    #[expect(unsafe_code, reason = "a constructor whose contract is the CPU's AVX-512F")]
    pub const unsafe fn avx512_unchecked() -> Isa {
        Isa { kind: IsaKind::Avx512 }
    }

    /// The widest this CPU has, by [`crate::cpu`]: AVX-512F, else AVX2, else the baseline. On
    /// aarch64 the baseline, a constant.
    pub fn detected() -> Isa {
        #[cfg(target_arch = "x86_64")]
        {
            use crate::cpu;
            // AVX-512F's CPUs all have AVX2 (every one Intel and AMD made), and the OS check of
            // `cpu` covers both register files.
            if cpu::has(cpu::Feature::Avx512f) && cpu::has(cpu::Feature::Avx2) {
                return Isa { kind: IsaKind::Avx512 };
            }
            if cpu::has(cpu::Feature::Avx2) {
                return Isa { kind: IsaKind::Avx2 };
            }
        }
        Isa::BASELINE
    }

    /// The instructions' name, for reports.
    pub const fn name(self) -> &'static str {
        match self.kind {
            IsaKind::Baseline => {
                if cfg!(target_arch = "aarch64") {
                    "scalar"
                } else if cfg!(target_arch = "x86_64") {
                    "sse2"
                } else {
                    "baseline"
                }
            }
            #[cfg(target_arch = "x86_64")]
            IsaKind::Avx2 => "avx2",
            #[cfg(target_arch = "x86_64")]
            IsaKind::Avx512 => "avx512f",
        }
    }

    /// Batch four scalar lanes on AArch64. The vector paths use eight lanes on
    /// AVX2 and SSE2 and sixteen on AVX-512F.
    pub const fn default_degree(self) -> Degree {
        match self.kind {
            IsaKind::Baseline => {
                if cfg!(target_arch = "aarch64") {
                    Degree::Four
                } else {
                    Degree::Eight
                }
            }
            #[cfg(target_arch = "x86_64")]
            IsaKind::Avx2 => Degree::Eight,
            #[cfg(target_arch = "x86_64")]
            IsaKind::Avx512 => Degree::Sixteen,
        }
    }

    /// AArch64 handles pairs in scalar registers. Other targets prefer vectors.
    pub const fn default_pair(self) -> Pair {
        match self.kind {
            IsaKind::Baseline => {
                if cfg!(target_arch = "aarch64") {
                    Pair::Interleaved
                } else {
                    Pair::Lanes
                }
            }
            #[cfg(target_arch = "x86_64")]
            IsaKind::Avx2 | IsaKind::Avx512 => Pair::Lanes,
        }
    }
}

/// What an [`Engine`] is made of: every choice named, none defaulted (rule 83).
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct EngineOpts {
    pub single: Single,
    pub degree: Degree,
    pub pair: Pair,
    pub isa: Isa,
}

/// The strategies a hash runs by: made once by the caller, passed to every `*_on` entry and
/// kept by a [`crate::Hasher`] for its life.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Engine {
    pub(crate) single: Single,
    pub(crate) degree: Degree,
    pub(crate) pair: Pair,
    pub(crate) isa: Isa,
}

impl Engine {
    /// One block at a time, by the scalar compression, on every target: the twin every other
    /// engine is tested against.
    pub const SCALAR: Engine =
        Engine { single: Single::Scalar, degree: Degree::One, pair: Pair::Lanes, isa: Isa::BASELINE };

    pub const fn new(opts: EngineOpts) -> Engine {
        Engine { single: opts.single, degree: opts.degree, pair: opts.pair, isa: opts.isa }
    }

    /// What the entries without an engine run: [`Single::Scalar`], and this CPU's widest
    /// [`Isa`] at its [`Isa::default_degree`] and [`Isa::default_pair`].
    #[inline]
    pub fn detected() -> Engine {
        let isa = Isa::detected();
        Engine { single: Single::Scalar, degree: isa.default_degree(), pair: isa.default_pair(), isa }
    }

    pub const fn single(self) -> Single {
        self.single
    }

    pub const fn degree(self) -> Degree {
        self.degree
    }

    pub const fn pair(self) -> Pair {
        self.pair
    }

    pub const fn isa(self) -> Isa {
        self.isa
    }
}

```

### Core Architecture Module: `crates/blaze-bootstrap/src/workers.rs`
```
//! Host-only scheduling. All workers return before the borrowed inputs change.

use blaze_bootstrap::codegen::EmitWorker;
use blaze_bootstrap::front::{BodyRunner, BodySlot, FrozenBodies, SerialRunner};
use blaze_bootstrap::guarded::Buffer;
use blaze_own::HeapArena;
use core::sync::atomic::{AtomicUsize, Ordering};

mod export;
mod outline;

pub use export::BootstrapExportRunner;
pub use outline::BootstrapPar;

pub fn jobs() -> usize {
    let n = cpu_count();
    // The serial shim reports one CPU and aborts on multi-slot dispatch.
    // A single online CPU is indistinguishable from that configuration.
    #[cfg(mblaze)]
    if n == 1 {
        return 1;
    }
    if let Ok(value) = std::env::var("BLAZE_BOOTSTRAP_JOBS") {
        if let Ok(n) = value.as_str().parse::<usize>() {
            return n.max(1);
        }
    }
    if n == 0 { 4 } else { n.min(12) }
}

#[cfg(mblaze)]
// SAFETY: mblaze_std_shim.c uses size_t for counts and strides and
// uint8_t * for the base and the C callback's sole argument.
unsafe extern "C" {
    fn mb_std_cpu_count() -> usize;
    fn mb_std_run_workers(base: *mut u8, count: usize, stride: usize, run: unsafe extern "C" fn(*mut u8));
}

#[cfg(mblaze)]
fn cpu_count() -> usize {
    // SAFETY: no arguments or caller preconditions. The shim returns one
    // without parallel support and zero if the CPU query fails.
    unsafe { mb_std_cpu_count() }
}

#[cfg(mblaze)]
struct Task<'s, T, F> {
    slot: &'s mut T,
    run: &'s F,
}

/// # Safety
/// `ptr` must point to an initialized, aligned Task<T, F> exclusively
/// borrowed for this invocation, with both referents live through return.
#[cfg(mblaze)]
unsafe extern "C" fn run_task<T: Send, F: Fn(&mut T) + Sync>(ptr: *mut u8) {
    // SAFETY: the callback contract permits this reborrow. Only the Send
    // slot and a shared reference to the Sync function cross threads.
    let task = unsafe { &mut *ptr.cast::<Task<'_, T, F>>() };
    (task.run)(task.slot);
}

#[cfg(mblaze)]
fn dispatch<T: Send, F: Fn(&mut T) + Sync>(slots: &mut [T], f: F) {
    if slots.len() <= 1 {
        for slot in slots {
            f(slot);
        }
        return;
    }
    // The C99 host's std Vec lacks drop glue. One right-sized arena block
    // owns the task descriptors until all callbacks have joined.
    let arena = HeapArena::with_chunk(0);
    let mut tasks: Buffer<'_, Task<'_, T, F>> = Buffer::with_capacity_in(slots.len(), arena.alloc());
    for slot in slots {
        tasks.push(Task { slot, run: &f });
    }
    let entries = tasks.as_mut_slice();
    // SAFETY: entries is a contiguous, initialized Task<T, F> slice. Each
    // descriptor contains two references, so even for ZST slots its stride
    // is nonzero and preserves alignment. The shim runs index 0 here and
    // each remaining index once in a new pthread. Creation publishes the
    // descriptors and every thread joins (or the process aborts) before
    // entries, slots, f or the arena can be reused or dropped.
    // mblaze panics abort, so no unwind crosses the C callback boundary.
    unsafe {
        mb_std_run_workers(
            entries.as_mut_ptr().cast::<u8>(), entries.len(),
            core::mem::size_of::<Task<'_, T, F>>(), run_task::<T, F>,
        );
    }
}

#[cfg(not(mblaze))]
fn cpu_count() -> usize {
    std::thread::available_parallelism().map_or(0, |n| n.get())
}

struct SharedBodies<'s, 'w, 'a>(&'s FrozenBodies<'w, 'a>);

// SAFETY: Batch::next freezes signatures outside the pending RefCell until
// dispatch joins. World, checked body and ground types use owned columns,
// so PortableTys::over never touches Stable's lease Cell or RefCell index.
// lower_slot reads cached environments (never SourceTexts), checked bodies,
// constants and known keys without allocating through their stored handles.
// Type overlays, callee maps, path and coroutine scratch are lane-local.
unsafe impl Sync for SharedBodies<'_, '_, '_> {}

impl SharedBodies<'_, '_, '_> {
    fn lower(&self, lane: &mut BodyLane<'_, '_>) {
        let mut arena = HeapArena::new();
        let mut edge = HeapArena::new();
        loop {
            // The counter only grants ownership. Dispatch publishes the input
            // before spawn and joins before the coordinator consumes output.
            let row = lane.next.fetch_add(1, Ordering::Relaxed);
            if row >= lane.len { break; }
            // SAFETY: one counter starts at zero. There are len valid
            // tickets and at most one terminal fetch per lane. Since
            // count <= len and BodySlot is nonzero-sized, the slice bounds
            // len <= isize::MAX, so len + count <= usize::MAX. No wrap
            // can reissue a row. The exclusive slice stays live until join.
            let slot = unsafe { &mut *lane.base.add(row) };
            self.0.lower_slot(slot, &mut arena, &mut edge);
        }
    }
}

struct BodyLane<'s, 'b> {
    base: *mut BodySlot<'b>,
    len: usize,
    next: &'s AtomicUsize,
}

// SAFETY: Batch::next assigns a distinct HeapArena by slot index. Only
// the winning lane uses its cursor cells and process-heap chunks. Built,
// Delta and the key buffer use slot.output, never scratch. No allocator
// handle escapes the private slot into another lane. The coordinator
// reads results and resets arenas only after dispatch joins.
unsafe impl Send for BodyLane<'_, '_> {}

impl BodyRunner for BootstrapPar<'_> {
    fn jobs(&self) -> usize {
        self.jobs
    }

    fn run<'a, 'b>(&self, input: &FrozenBodies<'_, 'a>, slots: &mut [BodySlot<'b>]) {
        let count = self.jobs.min(slots.len());
        if count <= 1 {
            SerialRunner.run(input, slots);
            return;
        }
        let shared = SharedBodies(input);
        let arena = HeapArena::with_chunk(0);
        let next = AtomicUsize::new(0);
        let mut lanes: Buffer<'_, BodyLane<'_, 'b>> = Buffer::with_capacity_in(count, arena.alloc());
        let len = slots.len();
        let base = slots.as_mut_ptr();
        for _ in 0..count {
            lanes.push(BodyLane { base, len, next: &next });
        }
        dispatch(lanes.as_mut_slice(), |lane| shared.lower(lane));
    }
}

struct ScopedWorker<'s, 'p, 'a>(&'s mut EmitWorker<'p, 'a>);

// SAFETY: EmitWorker::run reads preplanned shapes, world rows, source
// indexes, symbol maps and original LIR without using their arena handles.
// Inline trap cells and emission scratch are local. FnCodeCache is Sync
// and encode_function checks allocator identity on hits. Each stripe owns
// its heap-backed records and diagnostics until the caller drains them
// after join.
unsafe impl Send for ScopedWorker<'_, '_, '_> {}

pub fn run(workers: &mut [EmitWorker<'_, '_>]) {
    let arena = HeapArena::with_chunk(0);
    let mut slots: Buffer<'_, ScopedWorker<'_, '_, '_>> =
        Buffer::with_capacity_in(workers.len(), arena.alloc());
    for worker in workers {
        slots.push(ScopedWorker(worker));
    }
    dispatch(slots.as_mut_slice(), |worker| worker.0.run());
}

#[cfg(not(mblaze))]
fn dispatch<T: Send, F: Fn(&mut T) + Sync>(slots: &mut [T], f: F) {
    let Some((first, rest)) = slots.split_first_mut() else { return };
    // Claim work only after spawn succeeds. A failed spawn leaves its
    // slot in the queue for the caller, with no duplicate execution.
    let count = rest.len();
    let queue = std::sync::Mutex::new(rest.iter_mut());
    let next = || queue.lock().unwrap_or_else(|err| err.into_inner()).next();
    std::thread::scope(|scope| {
        let mut inline = 0;
        for index in 0..count {
            if let Err(err) = std::thread::Builder::new().stack_size(16 << 20)
                .spawn_scoped(scope, || {
                    if let Some(slot) = next() { f(slot); }
                })
            {
                inline = count - index;
                drop(super::write_err(&format!("blaze-bootstrap: spawning worker failed ({err}), finishing inline\n")));
                break;
            }
        }
        f(first);
        for _ in 0..inline {
            if let Some(slot) = next() { f(slot); }
        }
    });
}

```

### Core Architecture Module: `crates/blaze-bootstrap/src/workers/export.rs`
```
//! Partition exporter storage before dispatch so workers own disjoint ranges.

use blaze_bootstrap::guarded::Buffer;
use blaze_export::{ExportRunner, RunnerError, RunnerErrorKind, SequentialExportRunner};
use blaze_own::HeapArena;

pub struct BootstrapExportRunner {
    pub jobs: usize,
}

struct Chunk<'a, T> {
    start: usize,
    items: &'a mut [T],
}

struct Parts<'a, T, R> {
    first: usize,
    start: usize,
    ends: &'a [usize],
    items: &'a mut [T],
    results: &'a mut [Option<R>],
}

impl ExportRunner for BootstrapExportRunner {
    fn for_each_chunk_mut<T: Send, F>(&self, out: &mut [T], min_chunk: usize, f: F)
    where
        F: Fn(usize, &mut [T]) + Sync,
    {
        let count = self.jobs.min(out.len() / min_chunk.max(1));
        if count <= 1 {
            SequentialExportRunner.for_each_chunk_mut(out, min_chunk, f);
            return;
        }
        // mblaze's host Vec does not release its backing allocation. Keep the
        // descriptors on the caller's arena until dispatch joins every lane.
        let arena = HeapArena::with_chunk(0);
        let mut chunks: Buffer<'_, Chunk<'_, T>> = Buffer::with_capacity_in(count, arena.alloc());
        let mut rest = out;
        let mut start = 0usize;
        // Divide the remainder evenly to avoid a final chunk below the floor.
        for lane in 0..count {
            let len = rest.len() / (count - lane);
            let (items, tail) = rest.split_at_mut(len);
            chunks.push(Chunk { start, items });
            start += len;
            rest = tail;
        }
        super::dispatch(chunks.as_mut_slice(), |chunk| f(chunk.start, chunk.items));
    }

    fn map_splits_mut<T: Send, R: Send, F>(
        &self,
        buf: &mut [T],
        splits: &[usize],
        results: &mut [Option<R>],
        f: F,
    ) where
        F: Fn(usize, &mut [T]) -> R + Sync,
    {
        if let Err(err) = self.map_parts(buf, splits, results, f) {
            // This trait entry has no error channel. Leave output untouched.
            drop(super::super::write_err(&format!("blaze-bootstrap: invalid export splits ({err:?})\n")));
        }
    }

    fn try_map_splits_mut<T: Send, R: Send, F>(
        &self,
        buf: &mut [T],
        splits: &[usize],
        results: &mut [Option<R>],
        f: F,
    ) -> Result<(), RunnerError>
    where
        F: Fn(usize, &mut [T]) -> R + Sync,
    {
        // The fallible API requires an output slot for every part.
        if results.len() < splits.len().saturating_sub(1) {
            return Err(RunnerError {
                scope: "blaze-bootstrap", task: "export result slots", kind: RunnerErrorKind::Failed,
            });
        }
        self.map_parts(buf, splits, results, f)
    }
}

impl BootstrapExportRunner {
    fn map_parts<T: Send, R: Send, F>(
        &self,
        buf: &mut [T],
        splits: &[usize],
        results: &mut [Option<R>],
        f: F,
    ) -> Result<(), RunnerError>
    where
        F: Fn(usize, &mut [T]) -> R + Sync,
    {
        // Validate the partition before handing out any mutable slices.
        // Each group and each part then consumes at most the remaining tail.
        let invalid = RunnerError {
            scope: "blaze-bootstrap", task: "export split offsets", kind: RunnerErrorKind::Failed,
        };
        if splits.first().copied() != Some(0) || splits.last().copied() != Some(buf.len()) {
            return Err(invalid);
        }
        let mut previous = 0usize;
        for &offset in splits {
            if offset < previous { return Err(invalid); }
            previous = offset;
        }
        let parts = splits.len() - 1;
        let count = self.jobs.min(parts);
        if count <= 1 {
            SequentialExportRunner.map_splits_mut(buf, splits, results, f);
            return Ok(());
        }
        let arena = HeapArena::with_chunk(0);
        let mut groups: Buffer<'_, Parts<'_, T, R>> = Buffer::with_capacity_in(count, arena.alloc());
        let mut rest = buf;
        let mut slots = results;
        let mut first = 0usize;
        let mut start = 0usize;
        for lane in 0..count {
            let end = first + (parts - first) / (count - lane);
            let ends = splits.get(first + 1..end + 1).ok_or(invalid)?;
            let limit = *ends.last().ok_or(invalid)?;
            let (items, tail) = rest.split_at_mut(limit - start);
            let (results, next) = slots.split_at_mut(slots.len().min(end - first));
            groups.push(Parts { first, start, ends, items, results });
            rest = tail;
            slots = next;
            first = end;
            start = limit;
        }
        super::dispatch(groups.as_mut_slice(), |group| {
            // Drive iteration by part, including adjacent identical offsets.
            let mut remaining = &mut *group.items;
            let mut previous = group.start;
            for (offset, &end) in group.ends.iter().enumerate() {
                let (slice, tail) = remaining.split_at_mut(end - previous);
                // As in SequentialExportRunner, a short result buffer still
                // visits every part, including parts with no output slot.
                let value = f(group.first + offset, slice);
                if let Some(result) = group.results.get_mut(offset) {
                    *result = Some(value);
                }
                remaining = tail;
                previous = end;
            }
        });
        Ok(())
    }
}

#[cfg(test)]
mod tests {
    use super::{BootstrapExportRunner, ExportRunner};

    #[test]
    fn short_results_still_visit_the_entire_buffer() {
        for jobs in [1usize, 4, 8] {
            let runner = BootstrapExportRunner { jobs };
            let mut out = [0usize; 5];
            let mut results = [None; 2];
            runner.map_splits_mut(&mut out, &[0, 0, 2, 2, 2, 3, 5, 5], &mut results, |part, slice| {
                slice.fill(part);
                slice.len()
            });
            assert_eq!(out, [1, 1, 4, 5, 5]);
            assert_eq!(results, [Some(0), Some(2)]);
        }
    }

    #[test]
    fn chunks_cover_absolute_indices_once() {
        for jobs in [1usize, 4, 8] {
            let runner = BootstrapExportRunner { jobs };
            let mut out = [0usize; 23];
            runner.for_each_chunk_mut(&mut out, 4, |start, chunk| {
                assert!(chunk.len() >= 4);
                for (i, slot) in chunk.iter_mut().enumerate() {
                    *slot += start + i + 1;
                }
            });
            for (i, value) in out.iter().enumerate() {
                assert_eq!(*value, i + 1);
            }
            runner.for_each_chunk_mut(&mut out[..0], 1, |_, _| panic!("empty chunk"));
        }
    }

    #[test]
    fn empty_parts_keep_their_original_indices() {
        for jobs in [1usize, 4, 8] {
            let runner = BootstrapExportRunner { jobs };
            let mut out = [0usize; 5];
            let mut results = [None; 7];
            runner.map_splits_mut(&mut out, &[0, 0, 2, 2, 2, 3, 5, 5], &mut results, |part, slice| {
                slice.fill(part);
                (part, slice.len())
            });
            assert_eq!(out, [1, 1, 4, 5, 5]);
            for (part, len) in [0usize, 2, 0, 0, 1, 2, 0].into_iter().enumerate() {
                assert_eq!(results[part], Some((part, len)));
            }
        }
    }
}

```

### Core Architecture Module: `crates/blaze-bootstrap/src/workers/outline.rs`
```
//! Only immutable source texts and heap-backed outlines cross the thread boundary.

use blaze_bootstrap::guarded::Buffer;
use blaze_export::ExportRunner;
use blaze_own::{Alloc, Heap};
use blaze_scope::GuardedVec;
use blaze_scope::resolve::{NamesError, SharedOutline};
use blaze_scope::task::{Par, Serial};
use blaze_surface::Edition;
use blaze_zir::{Extensions, file_items::Outline};

use super::BootstrapExportRunner;

pub struct BootstrapPar<'h> {
    pub heap: &'h Heap,
    pub jobs: usize,
}

impl Par for BootstrapPar<'_> {
    // Both output buffers belong to the scope caller and must match Par's concrete types.
    fn map<T, F: Fn(usize) -> T>(&self, n: usize, f: F, out: &mut GuardedVec<'_, T>) {
        Serial.map(n, f, out);
    }

    fn outline_files<'a>(
        &self,
        krate: &'a str,
        files: &[(&'a str, &'a str)],
        edition: Edition,
        defaults: Extensions,
        alloc: Alloc<'a>,
        out: &mut GuardedVec<'a, Outline<'a>>,
    ) -> Result<(), NamesError<'a>> {
        if files.len() < 2 || self.jobs <= 1 {
            return Serial.outline_files(krate, files, edition, defaults, alloc, out);
        }
        let heap = self.heap.shared();
        let mut slots: Buffer<'_, Option<SharedOutline<'_>>> =
            Buffer::with_capacity_in(files.len(), self.heap.alloc());
        for _ in files {
            slots.push(None);
        }
        let runner = BootstrapExportRunner { jobs: self.jobs };
        runner.for_each_chunk_mut(slots.as_mut_slice(), 1, |start, chunk| {
            // A missing input leaves the corresponding slot empty, diagnosed below.
            let Some(inputs) = files.get(start..) else { return };
            for (slot, &(path, text)) in chunk.iter_mut().zip(inputs.iter()) {
                let file_defaults = edition::default_extensions_for_path(path, defaults);
                *slot = Some(SharedOutline::parse_with_defaults(text, edition, file_defaults, heap));
            }
        });
        // Only the caller touches the crate frame, in module discovery order.
        // Keep the buffer owner live through the loop. mblaze does not drop
        // the implicit owning iterator produced by a by-value for loop.
        for (slot, &(path, _)) in slots.iter_mut().zip(files.iter()) {
            let outline = slot.take().ok_or(NamesError::OutlineWorker {
                krate, path, why: "bootstrap worker skipped a file",
            })?;
            out.push(outline.into_frame(alloc));
        }
        Ok(())
    }
}

```

### Core Architecture Module: `crates/blaze-borrow/src/lower/state_recipe.rs`
```
//! What a coroutine's STATE holds past its upvars, as TYPES, from the block's flow (ASYNC.md
//! D-A8 as main decided it for P8, option (b), 2026-11-16): computed before any LIR, so a state
//! layout is a function of types and no build waits on another build.
//!
//! ONLY FLOW-LEVEL LOCALS CROSS A SUSPENSION, and this layer alone decides which (main's ruling,
//! 2026-11-16). A value evaluated before an `.await` and used after it is a temporary of the
//! program (it decides drop order and whether the future is `Send`: in `f(&guard(), x.await)`
//! the guard is held across the await), so the flow names it as a local with its type; a value
//! of the builder alone (an address into the state, a derived pointer) is never saved: the
//! builder makes it again after the resume. A flow that does not name such a temporary is a
//! gap of this layer, fixed here (and a wrong `Send` answer too).
//!
//! The rule (blaze-flow suspend.rs, D-A1): a local is saved when, at some `Suspend`, it is maybe
//! storage-live AND (live by use on its resume or cancel path, OR maybe borrowed or raw-addressed
//! since its `StorageLive`). The pinned state keeps those addresses stable even when only the
//! pointer is used on resume. rustc's is the same shape: rustc_mir_transform/src/coroutine/layout.rs
//! `locals_live_across_suspend_points` (line 82) unions `MaybeBorrowedLocals` into the liveness
//! at each suspension (lines 120-132) and intersects `MaybeRequiresStorage` (lines 141-144).
//! Ours intersects MAYBE STORAGE-LIVE, a superset of rustc's "requires storage" (which also
//! drops a local moved out before the point): never smaller than rustc's, so never unsound.
//!
//! The arguments of a block's flow (`1..=flow.args`) are its captures: they are the upvars, the
//! state's first bytes (`LayoutFacts::coroutine`'s `env`), and are not listed again. Local 0,
//! the return place, is never saved.
//!
//! DROP FLAGS (main's ruling (ii), first cut): each saved local whose type needs drop has one
//! `u8` flag in the state, after the saved locals. Whether a type needs drop is known only at
//! an instance (a parameter's type), so the recipe lists every saved local and the layout
//! (blaze-build coroutine_state.rs `lay_state`) counts the flags at the ground types. Owed: a
//! flag only for a local maybe-initialised across some suspension (not every needs-drop one),
//! reported with the flags saved on tempo's largest futures.
//!
//! FIRST CUT (stated, owed): one field per saved local for the whole body, no two sharing bytes
//! even when no suspension holds both. The follow-up: per suspension point its saved set
//! (rustc's `live_locals_at_suspension_points`) and locals of disjoint points overlapped as
//! rustc's layout.rs `compute_storage_conflicts` does, owed with a size comparison on tempo's
//! largest futures.

use blaze_flow::ScratchVec;
use blaze_own::Vec;
use core::alloc::Allocator;

use blaze_typeck::{BodyView, Mutbl, PTy};

use crate::lower::coroutine::LoweredAsync;
use crate::lower::identity::Identity;
use crate::lower::{Form, Refusal, range_of};

/// One saved local: its type in the body's record (`Checked::types`), `Some(m)` when the local
/// is a reference `&m` to that type the record does not name (`LoweredAsync::local_wrap`: an
/// `.await`'s pin, a capture's reference argument), and what it stands for (identity.rs: the
/// key the builder looks it up by, async-P8-4). No two saved locals of a recipe share one.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub struct SavedLocal {
    pub ty: PTy,
    pub wrap: Option<Mutbl>,
    pub identity: Identity,
}

/// The saved locals of one async block, as types: the state's fields past the upvars.
pub struct StateRecipe<A: Allocator> {
    /// Per saved local past the arguments, in local order.
    pub saved: Vec<SavedLocal, A>,
    /// Pairwise storage-conflict bit matrix over `saved` (`saved.len() * ceil(saved.len() / 64)`
    /// words): row `i` holds bit `j` when `saved[i]` and `saved[j]` may be storage-live
    /// simultaneously. Empty when `saved` is empty or exceeded the conflict matrix cap.
    pub conflicts: Vec<u64, A>,
    /// The number of suspensions (`.await`s) of the body: the tag holds `3 + points` values.
    pub points: u32,
}

/// The recipe of `lowered` (borrow lowering `lower_async`'s output over `body`), in `alloc`.
/// A refusal keeps the saved plan's bound (`LowerCause::SavedPlan`), identifies a missing
/// type or identity row (`Form::Malformed`), or reports two saved locals with the same
/// identity at the expression that produced them (`Form::IdentityTwice`).
pub fn state_recipe<A: Allocator + Copy, B: Allocator + Clone>(body: &BodyView<'_>, lowered: &LoweredAsync<A>, alloc: B) -> Result<StateRecipe<B>, Refusal> {
    let range = lowered.range;
    let flow = lowered.flow_for_suspension()?;
    let malformed = Refusal { form: Form::Malformed, range };
    if lowered.owner != body.owner || lowered.identity.len() != lowered.local_ty.len() {
        return Err(malformed);
    }
    // `saved_plan` takes the flow's own allocator `A` (its answer is read here and dropped).
    let plan = blaze_flow::saved_plan(flow, *flow.stmts.allocator()).map_err(|cause| {
        Refusal::failure(body.owner, range, crate::lower::LowerCause::SavedPlan(cause))
    })?;
    if usize::try_from(plan.saved.suspends) != Ok(lowered.point_of.len()) {
        return Err(malformed);
    }
    let mut out = Vec::with_capacity_in(plan.locals.len(), alloc);
    for &local in plan.locals.iter() {
        let row = local.index();
        let &ty = lowered.local_ty.get(row).ok_or(malformed)?;
        let &wrap = lowered.local_wrap.get(row).ok_or(malformed)?;
        let &identity = lowered.identity.get(row).ok_or(malformed)?;
        // Upvars and the return place never occupy saved-local slots. The
        // builder must be able to resolve every key in this owner's body.
        let valid = match identity {
            Identity::Binding(p) => body.pats.get(p.ix()).is_some(),
            Identity::Temp(e, _) => body.exprs.get(e.ix()).is_some(),
            Identity::Return | Identity::Arg(_) => false,
        };
        if !valid {
            return Err(malformed);
        }
        out.push(SavedLocal { ty, wrap, identity });
    }
    // One saved local per key (identity.rs): sorted keys, a neighbour equal is the second.
    let mut keys: ScratchVec<Identity, B> = ScratchVec::with_capacity_in(out.len(), out.allocator().clone());
    keys.extend(out.iter().map(|s| s.identity));
    keys.sort_unstable();
    if let Some(w) = keys.windows(2).find(|w| w[0] == w[1]) {
        let at = w[0].expr().map_or(range, |e| range_of(body, e));
        return Err(Refusal { form: Form::IdentityTwice, range: at });
    }
    let mut conflicts = Vec::with_capacity_in(plan.conflicts.len(), out.allocator().clone());
    conflicts.extend_from_slice(&plan.conflicts);
    Ok(StateRecipe { saved: out, conflicts, points: plan.saved.suspends })
}

```

### Core Architecture Module: `crates/blaze-c/src/render.rs`
```
//! A declaration record to Rust text: the form the expansion pipeline takes (it lexes the text,
//! `blaze_expand::tokens::lex`), deterministic (the record's order, nothing else), with every
//! declaration it leaves out, or renders only in part, as a [`Finding`].
//!
//! The choices, and why:
//! - `pub mod NAME { .. }` with the lints of C's naming allowed inside it: C names are kept as
//!   written, so a reader searches the header and the Rust for one name.
//! - Functions and data in `unsafe extern "ABI" { .. }` blocks, one a calling convention, each
//!   item `pub unsafe fn` / `pub unsafe static`: a call into C is unsafe, and the block says so.
//!   `#[link_name]` where the symbol is not the name; `"\u{1}"` before a literal symbol (an asm
//!   label), which no platform prefix is added to. `#[link(name = ..)]` from `link`.
//! - Every C scalar by its `::core::ffi` name (`c_long`, not `i64`), and every Rust primitive by
//!   `::core::primitive` (a header's `typedef int bool;` would otherwise shadow `bool`); a
//!   static assert per scalar kind that `core`'s size is the record's, so a record for one target
//!   cannot compile silently for another.
//! - A struct or union as `#[repr(C)]` (with `packed(N)` or `align(N)` where the front end's
//!   layout needs them), its fields at the front end's offsets (explicit `__pad_N` bytes where
//!   `repr(C)` alone would place a field earlier), and a static assert of its size, its alignment
//!   and each field's offset. A layout `repr(C)` cannot reproduce is the record's bytes,
//!   `__bytes: [u8; SIZE]` at its alignment, and a finding.
//! - A bitfield as its storage unit (`__bitfield_N`, the unsigned integer of the unit's size)
//!   and two accessors (`x()`, `set_x()`), with the target's bit order.
//! - An enum as `#[repr(transparent)] pub struct E(pub UNDERLYING)` with an associated const a
//!   constant: C's enums are integers (any value is a valid `E`), which a Rust `enum` is not.
//!   An anonymous enum's constants are module constants of its underlying type.
//! - An opaque (declared, never defined) struct as a zero-sized struct with a private field
//!   and a `PhantomData<(*mut u8, PhantomPinned)>`: it cannot be built, moved out of a pointer,
//!   sent or shared, only pointed at.
//! - A pointer to a function as `Option<unsafe extern "ABI" fn(..) -> R>`: C's function
//!   pointers are nullable, and `Option` of a fn pointer is a pointer.
//! - A keyword as a raw identifier (`r#type`); a name not even a raw identifier can spell is a
//!   finding ([`Unexpressed::ReservedName`]): a declaration is dropped, a field renamed
//!   `__field_N` and a parameter written `_`.
//! - C++ parts of the record (namespaces, overloads, methods, bases, a relocation fact other
//!   than trivially copyable, references, may-throw) are not rendered yet: each a finding of
//!   its own cause (`Cpp*`), never a silent skip.
//! - What the import's own unit holds ([`UnitKey`]) in `unsafe extern` blocks of their own, with
//!   no `#[link]` (the unit is the import's, not the library's), each item bound to the unit's
//!   symbol for it by `#[link_name]`: a function the headers define with internal or inline
//!   linkage as a normal `pub unsafe fn` (its thunk); a header-local variable as
//!   `pub safe fn NAME() -> *mut T`, its address (no `static mut`: the variable's one
//!   instance is the unit's, and a raw pointer is the one honest handle on data that C code
//!   writes behind Rust's back); a `macro_fn` as a `pub unsafe fn` (its wrapper).
//! - A macro naming a variable's address (`#define Py_None (&_Py_NoneStruct)`) as a safe
//!   `pub fn NAME() -> *mut T`: a raw pointer to a static is safe to make, and a function, not
//!   a `const`, because a static's address is not a constant on every target (an extern
//!   static's is a relocation, and Rust refuses a `const` that reads one).
//! - A macro naming a table's slot (`#define PyArray_Type (*(PyTypeObject *)PyArray_API[2])`)
//!   becomes a `pub unsafe fn`. Data slots return the macro's pointer type or a null
//!   pointer if the table is missing. Callable slots return `Some(result)` or `None`
//!   if the table or entry is missing. Only the header vouches for each entry's type.

use blaze_hash::cap::Set;
use blaze_own::{Alloc, DropWith, LinearGuard, replace_linear};
use blaze_own::cap::{String, Vec};

use crate::finding::Finding;
use crate::grammar::{MacroType, Request};
use crate::key::UnitKey;
use crate::model::{
    Conv, DeclKind, FloatKind, FnAttrs, FnRow, IntKind, Linkage, MOST_DEPTH, MacroRow, MethodKind, Quals,
    RecordKind, Relocation, TypeRow, Unexpressed, VarAttrs, VarRow, join, tag, value,
};
use crate::view::{DeclsView, ViewError};
use crate::{NONE, at, narrow};

/// Why a record cannot be rendered at all (a declaration that cannot is a finding instead).
#[derive(Clone, PartialEq, Eq, Debug)]
pub enum RenderError {
    View(ViewError),
    MissingRow { table: &'static str, index: usize },
    /// More declarations than a row index holds.
    TooLarge,
    /// A declaration that rendered when its dependencies settled failed on the final pass: a
    /// bug of this module, named by its table and row.
    Unsettled { kind: DeclKind, row: u32, cause: Unexpressed },
    /// A `macro_fn` of the request that cannot be what it asks for, by its index in the
    /// request's (sorted) `macro_fns`: the program asked for it by name, so it is refused, not
    /// left out as a finding.
    MacroFn { index: u32, fault: MacroFnFault },
}

/// Why a `macro_fn` is refused.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum MacroFnFault {
    /// A manually constructed request refers outside its parameter column.
    InvalidParameters,
    /// The headers have no function-like macro of the name.
    NoSuchMacro,
    /// The macro is one no function has the meaning of ([`Unexpressed::MacroIsFragment`],
    /// [`Unexpressed::MacroPastesOrAssigns`]), by the front end's cause.
    NotAFunction(Unexpressed),
    /// The headers declare a function of the name: it is the macro's meaning, and it renders.
    IsAFunction,
    /// The named type is not a `core::ffi` scalar or a type the module renders (by value, one
    /// whose layout is exact): `part` is the parameter's index, [`NONE`] for the result.
    UnknownType { part: u32 },
    InvalidSpelling { part: u32, cause: Unexpressed },
    /// The rendering has no unit to ask for the wrapper in (see [`UnitKey`]).
    NoUnit,
    /// Another rendered declaration has the name.
    NameClash,
}

/// A rendered module and its findings.
pub struct Rendered<'a> {
    alloc: Alloc<'a>,
    pub rust: String,
    pub findings: Vec<Finding>,
}

impl Drop for Rendered<'_> {
    fn drop(&mut self) {
        replace_linear(&mut self.rust, String::new()).drop_with(self.alloc);
        with alloc = self.alloc {
            self.findings.clear_and_free();
        }
    }
}

// The formatter calls fmt::Write without an allocation capability. Lend it
// the capability only for the duration of this write.
fn append(out: &mut String, args: core::fmt::Arguments<'_>) using alloc: Alloc<'_> {
    struct Sink<'s, 'a>(&'s mut String, Alloc<'a>);

    impl core::fmt::Write for Sink<'_, '_> {
        fn write_str(&mut self, text: &str) -> core::fmt::Result {
            with alloc = self.1 { self.0.push_str(text); }
            Ok(())
        }
    }

    blaze_own::text::format_into(&mut Sink(out, alloc), args);
}

#[derive(Clone, Copy, PartialEq, Eq, Debug)]
enum Status {
    Keep,
    Drop(Unexpressed),
}

/// A rendering failure inside a declaration: the cause, and the part (field or parameter)
/// it is at, [`NONE`] for the whole.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
struct Fail {
    cause: Unexpressed,
    part: u32,
}

fn fail(cause: Unexpressed) -> Fail {
    Fail { cause, part: NONE }
}

const STRICT: &[&str] = &[
    "as", "break", "const", "continue", "else", "enum", "extern", "false", "fn", "for", "if", "impl", "in", "let",
    "loop", "match", "mod", "move", "mut", "pub", "ref", "return", "static", "struct", "trait", "true", "type",
    "unsafe", "use", "where", "while", "async", "await", "dyn", "abstract", "become", "box", "do", "final", "macro",
    "override", "priv", "typeof", "unsized", "virtual", "yield", "try", "gen",
];

const UNSPELLABLE: &[&str] = &["self", "Self", "super", "crate", "_"];

fn unspellable(name: &str) -> bool {
    // GNU C permits '$' in names. It can occur in a link_name string, never a Rust identifier.
    UNSPELLABLE.contains(&name) || name.contains('$')
}

/// `name` as a Rust identifier into `out`: raw for a keyword, refused for a name no identifier
/// spells.
fn ident(out: &mut String, name: &str) -> Result<(), Fail> using alloc: Alloc<'_> {
    if unspellable(name) {
        return Err(fail(Unexpressed::ReservedName));
    }
    if STRICT.contains(&name) {
        out.push_str("r#");
    }
    out.push_str(name);
    Ok(())
}

/// The unsigned primitive of a storage unit's size.
fn unsigned_of(size: u32, offset: u32, pack: u32) -> Option<(&'static str, &'static str, u32)> {
    let align = if pack == 0 { size } else { size.min(pack) };
    if align == 0 || offset % align != 0 {
        return None;
    }
    match size {
        1 => Some(("u8", "i8", 8)),
        2 => Some(("u16", "i16", 16)),
        4 => Some(("u32", "i32", 32)),
        8 => Some(("u64", "i64", 64)),
        16 => Some(("u128", "i128", 128)),
        _ => None,
    }
}

fn c_int_name(kind: IntKind) -> &'static str {
    match kind {
        IntKind::Char => "::core::ffi::c_char",
        IntKind::SChar => "::core::ffi::c_schar",
        IntKind::UChar => "::core::ffi::c_uchar",
        IntKind::Short => "::core::ffi::c_short",
        IntKind::UShort => "::core::ffi::c_ushort",
        IntKind::Int => "::core::ffi::c_int",
        IntKind::UInt => "::core::ffi::c_uint",
        IntKind::Long => "::core::ffi::c_long",
        IntKind::ULong => "::core::ffi::c_ulong",
   
```

### Core Architecture Module: `crates/blaze-cas/src/plain/core.rs`
```
//! The plain store's state machine ([`super`] has the layout and the costs): opening (the
//! head and the manifest; a segment mapped at its first probe, an unsealed segment of another
//! boot checked whole at its first hit: `probe.rs`),
//! reads in place with no lock and no shared write, puts into per-worker [`Batch`]es, the
//! commit (one segment written without a lock, then the flip under the one lock), and
//! compaction: pruning and sweeping in bounded slices, and the size-tiered merge whose one
//! invariant ([`Tiers`]: no tier over `K` segments after a cleanup, so a namespace of `S` bytes
//! names at most [`segments_most`]`(S)`) the simulation checks after every cleanup. Beside it
//! the byte windows of the copy ([`merge_holds_most`]): at most [`MERGE_BUFFER`] of payload
//! bytes and one [`INDEX_CHUNK`] of index bytes in flight. One k-way merge selects survivors
//! in key order, saving an eight-byte input location for each survivor plus the
//! directory edits for surviving extents. The copy streams
//! payloads and index in order into a temporary file, hashing as it goes, then appends the
//! EOF footer. The sync and rename give the flip the canonical segment. It
//! owns no IO: it hands back [`Effect`]s and takes their
//! [`Completion`]s, so the simulation runs this very code (`super::tests`), and
//! [`super::Driven`] carries the effects out on a real driver.

#![blaze::sans_io]
#![deny(blaze::discarded_error)]
#![deny(blaze::sans_io_core)]

// The process heap only where bytes cross into blaze-core's effects, which own process-heap
// vectors (`Effect::Append { bytes: Vec<u8> }`): a batch's payloads, a segment's pieces, a
// manifest's encoding. Everything else the store keeps is in the caller's `A` (rule 75).
use core::{alloc::Allocator, time::Duration};
use std::{
    alloc::Global,
    collections::{BTreeMap, BTreeSet},
};

use blaze_core::{Completion, Done, DoneKind, Effect, Extent, FileName, LockMode, Tag as EffectTag};
/// Effect queue passed into `Plain` state transitions.
pub(super) type EffectList = Vec<Effect>;
type EffectBuf<E> = Vec<Effect, E>;
type LaidVec<A> = Vec<Laid<A>, A>;
type PieceVec<A> = Vec<(u64, Vec<u8>), A>;
type SegDoneVec<A> = Vec<ReadySegment, A>;
type RootEditVec<A> = Vec<RootEdit, A>;
type RootName = String;
use blaze_hash::{BuildKeyHasher, FixedState, Map, MapOpts, hash_map::Entry as HashEntry};
use blaze_ids::{ContentId, crc32c};
use blaze_ids::extent::STORE_EXTENT_ALIGNMENT;
use blaze_int::Int;
use blaze_mem::Kept;
use blaze_own::{DropWith, Erased, LenIdx, Share, cap::Vec as CapVec, replace_linear};
use blaze_keyed::{
    kind::{Namespace, ReservedTag, Tag, TagReach, reach_of},
    store::{ALIGN, ENTRY, FOOTER, Generation, HEADER, Holder, Put, RowRefused, SEGMENT_MOST, StoreError, StoreFile, TwoValues},
};

use super::extent::{EXTENT_ENVELOPE_HEAD_LEN, EXTENT_TAG, ExtentLoc, checked_record, record_len};
use super::extent_directory::ExtentDirectory;
use super::format::{
    self, Chain, DELTA_CHAIN_MAX, Entry, FORMAT, HEAD_LEN, HeadRead, Lease, LostKind, LostMark,
    Manifest, ManifestDelta, NEVER, OFFSET_MOST, Retired,
    Root, RootFifo, SLOT_AT, Segment, Slot, aligned, record_crc,
};
use super::par::{Par, Serial};
use super::sidecar::{
    SIDECAR_OWNER, SidecarRecord,
    Coverage, PAR_MIN_KEYS as PAR_SIDECAR_MIN_KEYS, PendingRoots, SIDECAR_ALLOC, SidecarBuilder, SidecarDelta,
    SidecarIndex, SidecarMapped, SnapshotSidecar,
};
use super::verified::{Boot, Checks, ProofKind, Unverified, Verified};
use super::lent::two_values;
use crate::{Corrupt, Key};
use crate::ribbon::Width;

mod extent_write;
/// The lazy open's reads and probe order.
mod probe;
const EXTENT_FILE: &str = "extents";
pub use probe::{Found, Probe, Probes};
pub(super) use probe::ExtentProbe;

/// Minimum unique candidate entries in one commit namespace before parallelizing `TwoValues`
/// verification probes against prior committed segments via [`Par::for_each_mut_chunks`].
const PAR_TWO_VALUES_MIN_KEYS: usize = 32;

/// Outcome of checking one unique candidate commit entry against prior committed segments.
#[derive(Clone, Copy)]
enum CommittedCheck {
    Missing,
    /// Not yet committed (or a replaceable pointer); lay out into the new segment.
    Keep,
    /// Already committed at `map_idx` with identical tag and bytes; omit from the new segment.
    SkipSame(usize),
    /// Clashes with a committed record at `(map_idx, kept_entry)`.
    Conflict(usize, Entry),
}

/// Outcome of one parallel read-namespace probe in [`Plain::probe_reads_batch_par`].
#[derive(Clone, Copy)]
pub(super) enum ReadProbeHit {
    /// Matched an uncommitted record in `Plain::held`/`Plain::sealed` of this namespace.
    Held(Namespace),
    /// Matched a committed record in `Plain::maps[map_idx]`.
    Mapped(usize, Entry),
}

/// Builds a framed segment Ribbon filter from a sorted run of `ENTRY`-byte records.
fn sidecar_from_run_par<P: Par>(
    run: &[u8],
    digest: &ContentId,
    par: &P,
) -> SidecarRecord {
    SidecarBuilder::build_par_from(
        run.len() / ENTRY,
        |i| format::key_at(run, i).0,
        Width::Eight,
        digest,
        par,
    )
}

// The store's own tags are blaze-keyed's reservations ([`ReservedTag`], the one registry):
// - a root's record ([`ReservedTag::Root`]): a root's sorted keys, always under
//   [`Namespace::LOCAL`];
// - a POINTER ([`ReservedTag::Pointer`]): a record whose key is a name and whose payload is the
//   32-byte key of another record, its target ([`super::Lent::point`]). The one record a newer
//   commit may REPLACE: two values under one name are the old and the new, never refused, and
//   the value in the newest row of the manifest holding the name is the pointer's
//   ([`Plain::find_newest`]). Every other tag keeps the two-values refusal (rule 21). A pointer
//   lives in [`Namespace::LOCAL`] only; compaction keeps only its newest value;
// - an INDEX ([`ReservedTag::Index`], [`Plain::index`]): sorted 32-byte keys under
//   [`Namespace::LOCAL`], keyed by its bytes. It keeps nothing by itself; reached through an
//   indexed root, it and every key it holds are live. One level: an index naming an index
//   keeps the inner index's record, not what that holds;
// - an indexed root's record ([`ReservedTag::IndexedRoot`], [`Plain::root_through`]): sorted
//   keys, each an index. A slice reads a root's record anyway; what its tag is to reach
//   ([`reach_of`]) says whether to follow it, and a record followed must be an index by tag.

/// A pointer's payload: its target's key.
pub const POINTER_LEN: usize = 32;

/// The most keys one index holds (128 MiB of keys): a program reaching more is refused by
/// name ([`StoreError::IndexOver`]), never cut.
pub const INDEX_KEYS_MOST: usize = 1 << 22;

/// The most indexes one indexed root names.
pub const ROOT_INDEXES_MOST: usize = 1 << 16;

/// The most records one plain root names directly (as many as an indexed root names indexes):
/// each is looked for when the root is set (super::driven `Driven::root_names_held`, D200), so
/// a set past it goes through an index ([`Plain::root_through`]). Over it is refused by name
/// ([`StoreError::IndexOver`]), never cut.
pub const ROOT_KEYS_MOST: usize = ROOT_INDEXES_MOST;

/// The tags a store asks with: `tags .. tags + TAGS`.
pub const TAGS: u64 = 1 << 40;

/// A file no generation names is unlinked this long after it left the last manifest that
/// named it (or was found named by none): the bound on how long a process may take from
/// reading the head to mapping what it names, and on a commit from starting its segment to
/// its flip (half of it: [`Plain::commit`]). Mappings outlive an unlink, so a process that
/// mapped a file keeps reading it whatever happens after.
pub const GRACE_NS: u64 = 60 * 1_000_000_000;

/// Records no root names are kept for this many generations after the one that put them
/// (under both [`Liveness::Everything`] and under-budget [`Liveness::Reached`], protecting
/// brand-new segments from being pruned out from under concurrent writers).
pub const WINDOW: u64 = 16;

/// Maximum rounds an atomic indexed-root union commit (`Plain::root_through_union`) refreshes and
/// re-unions against concurrent writers updating the same root before failing loudly (rule 18).
pub const UNION_ROUNDS: u32 = 4;

/// How long a checkout's root keeps what it names after it was last set
/// ([`Plain::root_for`]): a checkout not built for this long lets go of its records, and the
/// slices after reclaim them.
pub const ROOT_LIFE_NS: u64 = 14 * DAY_NS;

/// A root set again with the same key is written again (one flip) only when less than its
/// life less this is left: a checkout built a hundred times a day touches its root once.
pub const TOUCH_NS: u64 = DAY_NS;

const DAY_NS: u64 = 24 * 60 * 60 * 1_000_000_000;

/// Default maximum byte budget for a developer's global store (12 GiB).
pub const DEFAULT_MAX_STORE_BYTES: u64 = 12 << 30;

/// Minimum segment file length (64 MiB) above which under-budget compaction sweeps once >25%
/// dead (`live * 4 < file_len * 3`), so multi-GiB segments with hundreds of MiB of dead records
/// compact instead of waiting for >50% dead.
const LARGE_SEGMENT_SWEEP_MIN_BYTES: u64 = 64 << 20;

/// Under-budget dead-segment sweep threshold: large segments (`>= 64 MiB`) sweep once >25% dead
/// (`live * 4 < file_len * 3`), while smaller segments sweep once >50% dead (`live * 2 < file_len`).
#[inline]
fn should_sweep_under_budget(live_bytes: u64, file_len: u64) -> bool {
    if file_len >= LARGE_SEGMENT_SWEEP_MIN_BYTES {
        live_bytes.saturating_mul(4) < file_len.saturating_mul(3)
    } else {
        live_bytes.saturating_mul(2) < file_len
    }
}

/// Maximum number of newest `tool-base.<pinned>.<triple>.*` roots retained per
/// `(pinned, triple)` prefix; older unprotected roots under the same prefix are pruned
/// proactively during compaction.
pub const TOOL_BASE_KEEP_MOST: usize = 2;

/// Extracts the `tool-base
```

### Core Architecture Module: `crates/blaze-cas/src/plain/core/extent_write.rs`
```
//! Feed a producer's ordered, private BLPS file through the normal payload flip.
#![blaze::sans_io]
#![deny(blaze::sans_io_core)]

use core::alloc::Allocator;

use blaze_core::FileName;
use blaze_int::Int;
use blaze_keyed::{kind::Namespace, store::StoreError};

use super::{Change, CommitScope, EffectList, Liveness, Plain, PutError, ReadySegment, RootEdit, Segment, Serial, SidecarBuilder, Width};
use crate::{Key, plain::extent::{EXTENT_TAG, ExtentError, ExtentLoc}};

impl<A: Allocator + Clone> Plain<A> {
    pub(in crate::plain) fn reserve_extent(&mut self, namespace: Namespace, len: u64) -> Result<FileName, ExtentError> {
        self.check_ready_for_map()?;
        // A payload flip consumes staged segments. Never publish a different transaction.
        if !self.staged_segments.is_empty() {
            return Err(ExtentError::Conflict);
        }
        if !self.cfg.writes.contains(&namespace) {
            return Err(StoreError::NotWritable { namespace }.into());
        }
        if len > self.cfg.cap_bytes {
            return Err(StoreError::OverCap { request_bytes: len, cap_bytes: self.cfg.cap_bytes }.into());
        }
        Ok(self.private_segment_file()?)
    }

    pub(in crate::plain) fn check_extent_write(
        &self, seg: &Segment, key: Key, prefix: &[u8], payload: &[u8],
    ) -> Result<(), ExtentError> {
        if self.dropped.contains(&seg.id)
            || self.by_id.get(&seg.id).is_some_and(|&i| self.maps.get(i).map(|m| m.seg().digest) != Some(seg.digest))
        {
            return Err(ExtentError::Conflict);
        }
        if seg.namespace != Namespace::LOCAL {
            // Scan across the split too, even for a spelling containing NULs.
            let overlap = self.needles().iter().map(<[u8]>::len).max().unwrap_or(0).saturating_sub(1);
            let start = prefix.len().saturating_sub(overlap);
            let mut boundary = self.alloc_vec();
            boundary.extend_from_slice(prefix.get(start..).ok_or(ExtentError::LengthOverflow)?);
            boundary.extend_from_slice(payload.get(..payload.len().min(overlap)).ok_or(ExtentError::LengthOverflow)?);
            let parts = [(0, prefix), (start, boundary.as_slice()), (prefix.len(), payload)];
            let first = parts.into_iter().filter_map(|(base, part)| {
                self.machine_at(part).map(|(at, needle)| (base.widen_to::<u64>() + at, needle))
            }).min();
            if let Some((at, needle)) = first {
                return Err(PutError::Machine { key, namespace: seg.namespace, at, needle }.into_store(EXTENT_TAG).into());
            }
        }
        Ok(())
    }

    /// Only the locked flip may install the private inode. As with a payload flush,
    /// the lease covers this generation until the caller roots or releases it.
    pub(in crate::plain) fn publish_extent(
        &mut self, mut seg: Segment, key: Key, loc: ExtentLoc, temp: FileName, started_ns: u64, effects: &mut EffectList,
    ) {
        seg.boot = self.cfg.boot;
        self.put_path.segments_written += 1;
        self.put_path.syncs += 1;
        self.put_path.digested_bytes += seg.len - 32;
        let ribbon = SidecarBuilder::build_par_from(1, |_| key.0.0, Width::Eight, &seg.digest, &Serial);
        self.record_pending_sidecar(seg.digest, ribbon);

        self.reset_commit();
        self.direct_extent = Some((key, loc));
        let owner = blaze_own::Erased::new(&self.alloc);
        with alloc = owner.handle() {
            if self.cfg.reads.contains(&seg.namespace) {
                self.committed_in_commit.push((seg.namespace, key.0));
            }
            self.pending_extents.push((key, loc));
        }

        let mut roots = self.alloc_vec();
        if self.cfg.liveness == Liveness::Reached {
            roots.push(RootEdit::Lease { since: self.opened_generation.saturating_add(1), opened_ns: self.opened_ns });
        }
        let mut segs = self.alloc_vec();
        segs.push(ReadySegment { seg, file: self.segment_file(seg.id), written: true, staged: Some(temp) });
        self.start_flip(Change::Commit { scope: CommitScope::PayloadsOnly, segs, started_ns, roots }, effects);
    }
}

```

### Core Architecture Module: `crates/blaze-cas/src/plain/core/probe.rs`
```
//! The lazy open's reads (drive.md, "The store under the command", point 7; D114 piece 3, with
//! the coordinator's three answers of 2026-11-16).
//!
//! The open reads the head and its manifest and maps NO segment. A segment is mapped at the
//! first probe that reaches it ([`Plain::find`]): one `Effect::Map` for that one row, its proof
//! made as the eager open made it (this boot's row or a sealed row gets index bounds checks), except an
//! unsealed segment of an earlier boot (the crash tail). That one is mapped and its length
//! compared with its row, then PARKED: its index is searched before the proof, only to decide
//! whether the one full check (`Verified::check`) is due, and the check runs whole at its FIRST
//! HIT, once a boot (recorded for the boot by the next flip, as the open's check was). A miss
//! in a parked run is a miss: its records count as lost until checked, and a key that matches
//! out of torn bytes is a 2^-256 event, never served unchecked.
//!
//! WHO CALLS WHAT. The main thread's gets go through [`Plain::find`] (in the command:
//! `Driven::get`): the nothing-changed command maps the one or two segments its certificate and
//! leaf table lie in, and no more. Pool tasks read through the lock-free handle (handle.rs),
//! which cannot map, so [`Plain::map_all`] is asked once, when the request's first pool task
//! is about to start (the certificate missed): every row mapped, every parked row checked
//! (a pool miss would recompute what the segment holds, which costs more than hashing it).
//! From then on the store is WHOLE (`eager`): every later generation is mapped as the eager open
//! mapped it, and the `&self` reads ([`Plain::get`], [`Plain::locate`]) answer for every row.
//! Foreground compaction maps its reachability dependencies and candidate rows in the
//! compaction state machine. A scrub asks [`Plain::map_all`].
//!
//! PROBE ORDER (answer Q1): one order, largest segment (by records) first, ties newest first.
//! A root is a NAME in the newest manifest, never a segment probe, and records are keyed by
//! content (two values under one key are refused), so the order cannot change an answer, only
//! how many probes a get makes. Computed once a generation ([`Plain::order_view`]).
//!
//! THE GRACE. A file retired by another process's compaction is unlinked [`GRACE_NS`] after
//! its retirement, and a generation read at the open names rows retired after it; a mapping
//! outlives an unlink, a map asked after it does not. So a map is asked within [`GRACE_NS`] of
//! the open or refused by name ([`StoreError::Lost`]): never a lost row taken for a power cut's.
//! A short command cannot reach it. A long-lived holder (the `blaze run` parent, any helper)
//! calls [`Plain::map_all`] once its child has started, off the path to `main`, and re-opens
//! the head whenever it needs a record committed after its own open.

#![blaze::sans_io]
#![deny(blaze::sans_io_core)]

use core::alloc::Allocator;

use blaze_core::Effect;
use blaze_ids::ContentId;
use blaze_int::Int;
use blaze_own::{Erased, Share};
use blaze_keyed::{
    kind::{Namespace, ReservedTag, Tag},
    store::StoreError,
};

use super::super::format::{Entry, LostKind, Segment};
use super::super::par::{Par, Serial};
use super::super::verified::{ProofKind, Unverified, Verified};
use super::{GRACE_NS, Got, Phase, Placed, Plain, Plant, Then};
use crate::Key;
use super::super::extent::{EXTENT_TAG, ExtentError, ExtentLoc};

pub(in crate::plain) enum ExtentProbe {
    Map,
    Search,
    Hit(usize, ExtentLoc),
}

/// What one call of [`Plain::find`] came to.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum Probe {
    /// Found: its bytes are [`Plain::got`]'s.
    Hit(Found),
    /// No namespace asked holds the key: every row of theirs was probed (mapped, or parked and
    /// missed) and nothing held uncommitted answers.
    Absent,
    /// The next row in probe order is not mapped: one `Effect::Map` was pushed for it alone.
    /// Run the effects, hand the completion to [`Plain::complete`], and ask again.
    Map,
}

impl Probe {
    /// Shared by live probes and lazy snapshots that missed the unlink grace period.
    pub(in crate::plain) const LATE_MAP: &'static str = "named by the generation this process opened, and its first probe came more than the grace period after the open: another process's compaction may have unlinked it since; a command maps every segment (Driven::map_all) before its first pool task";
}

/// A record found by [`Plain::find`]: read it with [`Plain::got`]. A mapped segment's place is
/// valid for the life of the store (maps are never removed); a record held uncommitted is found
/// again by its key, held or (after a commit) in the segment the commit wrote.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub struct Found {
    key: Key,
    tag: Tag,
    namespace: Namespace,
    at: At,
}

#[derive(Clone, Copy, PartialEq, Eq, Debug)]
enum At {
    Held,
    Mapped { map: usize, entry: Entry, digest: ContentId },
}

impl Found {
    pub fn key(&self) -> Key {
        self.key
    }

    pub fn tag(&self) -> Tag {
        self.tag
    }

    pub fn namespace(&self) -> Namespace {
        self.namespace
    }
}

/// What the gets of one process probed, for `--stats` ("probes per get: mean, most").
#[derive(Clone, Copy, PartialEq, Eq, Debug, Default)]
pub struct Probes {
    /// Gets asked through [`Plain::find`] to an answer ([`Plain::count_get`]).
    pub gets: u64,
    /// Runs probed by them, mapped or parked.
    pub probes: u64,
    /// The most runs one get probed.
    pub most: u32,
}

impl<A: Allocator + Clone> Plain<A> {
    pub(crate) fn session_pinned(&self) -> bool {
        self.session_pinned
    }

    pub(crate) fn opened_ns(&self) -> u64 {
        self.opened_ns
    }

    /// The open, for a process that reads through the lock-free handle from its start (the
    /// handle's own open, a push of whole segments, the eager DST): every segment the
    /// generation names mapped at the open, an earlier boot's unsealed segment checked there,
    /// and every later generation mapped whole. The command's open is [`Plain::open`] (lazy).
    pub fn open_whole(&mut self, effects: &mut Vec<Effect>) {
        if !matches!(self.phase, Phase::New) {
            return;
        }
        self.eager = true;
        self.open(effects);
    }

    /// Whether every row is mapped (and every parked row checked) from now on: after
    /// [`Plain::map_all`] or [`Plain::open_whole`].
    pub fn whole(&self) -> bool {
        self.eager
    }

    /// `(segments mapped, segments named)` of this generation's local rows, for `--stats`
    /// ("segments mapped N of M named"). A parked row counts as mapped; a lost one as neither.
    pub fn mapped_of_named(&self) -> (u32, u32) {
        let mut mapped = 0u32;
        let mut named = 0u32;
        for seg in self.manifest.segments.iter().filter(|it| it.local && !self.dropped.contains(&it.id)) {
            named += 1;
            if self.by_id.contains_key(&seg.id) || self.unchecked.contains_key(&seg.id) {
                mapped += 1;
            }
        }
        (mapped, named)
    }

    /// What this process's gets probed.
    pub fn probes(&self) -> Probes {
        self.probes
    }

    /// One get ended (an answer, hit or absent): `before` is [`Probes::probes`] as it began.
    pub fn count_get(&mut self, before: u64) {
        let this = self.probes.probes.saturating_sub(before);
        self.probes.gets += 1;
        self.probes.most = self.probes.most.max(this.saturate::<u32>());
    }

    fn same_incarnation(live: &super::super::format::Segment, parked: &super::super::format::Segment) -> bool {
        live.local
            && live.id == parked.id
            && live.digest == parked.digest
            && live.generation == parked.generation
            && live.boot == parked.boot
            && live.sealed == parked.sealed
    }

    fn is_live_unmapped_segment(&self, parked: &super::super::format::Segment) -> bool {
        if self.by_id.contains_key(&parked.id) || self.dropped.contains(&parked.id) {
            return false;
        }
        if let Some(row) = self.extents.local_row(&self.manifest, parked.id, parked.digest) {
            return self.manifest.segments.get(row).is_some_and(|live| Self::same_incarnation(live, parked));
        }
        if self.extents.covers(&self.manifest) {
            return false;
        }
        self.manifest.segments.iter().any(|s| Self::same_incarnation(s, parked))
    }

    pub(super) fn prune_unchecked(&mut self) {
        if self.unchecked.is_empty() {
            return;
        }
        // Batch the live-unmapped test in manifest order to avoid a full scan per parked map.
        let mut parked = core::mem::take(&mut self.unchecked);
        for seg in &self.manifest.segments {
            if seg.local && !self.by_id.contains_key(&seg.id) && !self.dropped.contains(&seg.id) {
                if let std::collections::btree_map::Entry::Occupied(entry) = parked.entry(seg.id) {
                    if Self::same_incarnation(seg, entry.get().seg()) {
                        self.unchecked.insert(seg.id, entry.remove());
                    }
                }
            }
        }
    }

    /// The probe order of this generation: its local rows not lost, largest (records) first,
    /// ties newest (a later row) first. Called whenever a generation is adopted.
    #[blaze::max_complexity(O(N log N))]
    pub(super) fn order_view(&mut self) {
        self.prune_unchecked();
        let segs = &self.manifest.segments;
        let dropped = &self.dropped;
        for segment in segs {
            if let Some(mapped) = self.by_id.get(&segment.id).and_then(|&at| self.maps.get_mut(at)) {
                mapped.update_seal(segment);
            }
        }
        self.view.clear();
        let storage = Erased::new(&self.alloc);
        with (alloc = storage.handle()) {
            self.view.extend_f
```

### Core Architecture Module: `crates/blaze-cli-cmd/src/parse_util.rs`
```
//! Command routing and workspace selection before command-specific flag parsing.

use blaze_tool_rt::guarded;
use bstd::args::Args;
use bstd::mem::Frame;

/// Returns whether a sibling tool can own this command name.
pub fn external_candidate(name: &str) -> bool {
    use blaze_cli_spec::blaze_app::{BLAZE_APP, find_subcommand};
    blaze_tool_rt::sibling::valid_subcommand(name)
        && !matches!(name, "help" | "daemon" | "status")
        && find_subcommand(name).is_none()
        && !BLAZE_APP.renamed.iter().any(|renamed| renamed.old == name)
}

/// Transport options never reach the command parser or consume guest arguments.
pub fn transport_args(args: Args, alloc: blaze_own::SharedAlloc<'static>) -> (Args, bool) {
    // An external tool owns all words after its name, including `--no-daemon`.
    if args.get(1).map_or(false, external_candidate) {
        return (args, true);
    }
    if args.get(1) == Some("status") {
        let words = with alloc = alloc.local() {
            let mut words = guarded::Scratch::new();
            words.push("blaze");
            words.push("daemon");
            words.extend_from_iter(args.each().skip(1));
            words
        };
        return (Args::from_list(bstd::args::ArgList::from_slices_in(words.as_slice(), alloc)), true);
    }
    if !args.each().skip(1).take_while(|word| *word != "--").any(|word| word == "--no-daemon") {
        return (args, false);
    }
    let words = with alloc = alloc.local() {
        let mut words = guarded::Scratch::with_capacity(args.len());
        let mut guest = false;
        for (index, word) in args.each().enumerate() {
            if index != 0 && !guest && word == "--no-daemon" {
                continue;
            }
            guest |= index != 0 && word == "--";
            words.push(word);
        }
        words
    };
    (Args::from_list(bstd::args::ArgList::from_slices_in(words.as_slice(), alloc)), true)
}

/// Extracts `--manifest-path <PATH>` or `--manifest-path=<PATH>` from `args` before any `--`
/// passthrough separator so child program arguments are never misinterpreted.
pub fn extract_manifest_path(args: &Args) -> Result<Option<&str>, &'static str> {
    let mut iter = args.each().skip(2).take_while(|a| *a != "--");
    let mut found = None;
    while let Some(arg) = iter.next() {
        if arg == "--manifest-path" {
            let val = iter.next().ok_or("--manifest-path requires a path to a `Cargo.toml` file")?;
            found = Some(val);
        } else if let Some(val) = arg.strip_prefix("--manifest-path=") {
            found = Some(val);
        }
    }
    Ok(found)
}

/// Extracts explicit `-p` / `--package` values from `args` before any `--` passthrough
/// separator so `units::lay` and `Graph::new` prune unreachable workspace proc-macros and
/// external crate fetches. Returns empty when `--workspace` / `--all` is present.
pub fn extract_packages<'a, 'f>(args: &'a Args, frame: &'f Frame) -> guarded::Scratch<'f, &'a str> {
    with alloc = frame.arena().alloc() {
        let mut out = guarded::Scratch::new();
        let mut iter = args.each().skip(2).take_while(|a| *a != "--");
        while let Some(arg) = iter.next() {
            if arg == blaze_cli_spec::FLAG_WORKSPACE || arg == "--all" {
                out.clear();
                return out;
            }
            if matches!(arg, "-p" | "--package") {
                if let Some(val) = iter.next().filter(|val| !val.is_empty()).filter(|val| !val.starts_with('-')) {
                    out.push(val);
                }
            } else if let Some(val) = arg.strip_prefix("--package=").or_else(|| arg.strip_prefix("-p=")) {
                if !val.is_empty() {
                    out.push(val);
                }
            }
        }
        out
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3077** (2026-12-06): **ix.dev/blaze serves a stale installer: site deploy failing since 2026-12-03 (stock rustc can't parse `using`)**
  *Symptoms*: ### What happened  The installer served at `https://ix.dev/blaze` is behind `site/install.sh` on `main`. It still unpacks the release's toolchain shelf into `$blaze_home/v2/toolchain`, while blaze reads `~/.blaze/toolchain`, so the first `blaze run` after a fresh install fails with the "toolchain manifest … not there; run `blaze-toolchain` from its tree or reinstall" error (#2465, and the side note in #3043). `site/install.sh` on `main` installs into `$blaze_home/toolchain` and works.  Cause: the `site` workflow, which deploys the installer, has failed on every push to `main` since its last success on 2026-12-03 05:34 UTC. Its renderer wasm build parses blaze-only syntax with stock rustc:  ``` [site-wasm] error: expected one of `!`, `+`, `::`, `where`, or `{`, found `using` [site-wasm] 173 |     pub fn try_with_capacity(capacity: usize) -> Result<Self, AllocFailure> using alloc: Alloc<'_> { ```  ### Expected  The `site` deploy builds again, so `ix.dev/blaze` serves the current installer. Possibly the installer shouldn't depend on the renderer build succeeding, since a broken renderer then silently freezes the install script.  ### Workaround  Copy the release archive's `toolchain/*` into `~/.blaze/toolchain/`. 

- **Issue #3076** (2026-12-05): **HomeLtoCache: two values under one key when two trees build the same binary in one home**
  *Symptoms*: ### What happened  `blaze build --aot-experimental -p blaze-launcher` (blaze 0.20261202.1) failed with:  ``` error: blaze build: writing local LTO cache key 05474ffe9d55…: two values under one key 05474ffe9d55 (rule 21: the key misses an input of its value): a committed record of kind 65532 and 26780 bytes, and a put of kind 65532 and 27653 bytes, first differing at byte 17 (engine_export.rs `HomeLtoCache`) ```  The same happened for `blaze-fact-shim` (key `16d51b49c04a`). It appeared after another checkout of the repository (a different tree, branched from the same base) built the same binaries in the same `~/.blaze`.  ### Expected  The `HomeLtoCache` key covers every input of the LTO output, so two trees never put different values under one key. The check that caught it is right; the key is what's missing an input (likely the source tree or the module set's identity).  ### How to reproduce  Two worktrees of blaze at different commits sharing one `~/.blaze`; in each, `blaze build --aot-experimental -p blaze-launcher --bin blaze-launcher -o <out>` with the release's `--allow-unsafe-script` set. The second fails as above.  ### blaze version  blaze 0.20261202.1 (src-c3c8603f, nightly-2026-10-27). macOS, Apple silicon. 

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

### Incident Patch 1: `395a1227` (2026-12-17)
**Commit Message**: security(launcher,vt,spawn,unwind,record,fact-shim): harden sandbox, FD/symlink, VT DoS, and unwind bounds (H474) (#4484)

**File**: `crates/blaze-fact-shim/src/lib.rs` (modified, +19/-2)
```diff
@@ -361,7 +361,9 @@ pub fn rpc_ask_rustc_probe<'a>(
         let candidate = format!("{pid}-{seq}");
         let path = rpc_dir.join(format!("q-{candidate}.req"));
         let mut options = std::fs::OpenOptions::new();
-        options.custom_flags(core::ffi::c_int::from_ne_bytes(OpenFlags::CLOSE_ON_EXEC.bits().to_ne_bytes()));
+        options
+            .mode(0o600)
+            .custom_flags(core::ffi::c_int::from_ne_bytes(OpenFlags::CLOSE_ON_EXEC.bits().to_ne_bytes()));
         match options.write(true).create_new(true).open(&path) {
             Ok(mut f) => {
                 if let Err(e) = f.write_all(req_bytes.as_slice()) {
@@ -427,7 +429,13 @@ pub fn rpc_ask_rustc_probe<'a>(
         }
         let mut fds = [PollFd::new(Fd::new(reply_fifo.as_raw_fd()), PollEvents::IN)];
         match readable("blaze-fact-shim waiting for parent probe RPC reply", &mut fds, Some(deadline), &clock) {
-            Ok(Waited::Ready(_)) => continue,
+            Ok(Waited::Ready(_)) => {
+                let found = fds[0].found();
+                if found.contains(PollEvents::ERR) || found.contains(PollEvents::NVAL) {
+                    return fail_pending("reply FIFO reported poll error");
+                }
+                continue;
+            }
             Ok(Waited::Deadline) => {
                 return fail_pending(&format!("timed out after {} ms waiting for parent ProbeChecker", timeout.as_millis()));
             }
@@ -752,4 +760,13 @@ mod tests {
         assert!(!refused.answered);
         assert_eq!(refused.code, REFUSED_CODE);
     }
+
+    #[test]
+    fn open_regular_refuses_directories() {
+        let err = open_regular(&std::env::temp_dir()).expect_err("directory is not a regular file");
+        #[cfg(unix)]
+        assert_eq!(err.kind(), io::ErrorKind::InvalidInput);
+        #[cfg(not(unix))]
+        assert!(matches!(err.kind(), io::ErrorKind::InvalidInput | io::ErrorKind::PermissionDenied));
+    }
 }
```

**File**: `crates/blaze-launcher/src/bootstrap.rs` (modified, +113/-33)
```diff
@@ -78,22 +78,85 @@ impl fmt::Display for DriverError {
 
 impl core::error::Error for DriverError {}
 
+/// Normalizes trailing separators and `.` components off `home` (preserving root `/` and
+/// Windows drive roots like `C:\`) so `fs::symlink_metadata` inspects a symlinked home directory
+/// itself instead of dereferencing it via trailing `/` or `/.`.
+fn home_for_lstat(home: &Path) -> PathBuf {
+    let mut normalized = PathBuf::new();
+    for component in home.components() {
+        if matches!(component, std::path::Component::CurDir) && !normalized.as_os_str().is_empty() {
+            continue;
+        }
+        normalized.push(component.as_os_str());
+    }
+    if normalized.as_os_str().is_empty() {
+        return home.to_path_buf();
+    }
+    normalized
+}
+
+/// Opens a regular file without following leaf symlinks/reparse points or blocking on FIFOs, then
+/// reads strictly `expected_len` bytes (failing if the file grew or is shorter/non-regular).
+fn read_regular_exact_len(path: &Path, expected_len: u64) -> io::Result<std::vec::Vec<u8>> {
+    let mut options = OpenOptions::new();
+    options.read(true);
+    #[cfg(unix)]
+    {
+        use std::os::unix::fs::OpenOptionsExt as _;
+        use blaze_sys::posix::io::OpenFlags;
+        let flags = OpenFlags::NO_FOLLOW
+            .with(OpenFlags::NONBLOCK)
+            .with(OpenFlags::CLOSE_ON_EXEC);
+        options.custom_flags(core::ffi::c_int::from_ne_bytes(flags.bits().to_ne_bytes()));
+    }
+    #[cfg(windows)]
+    {
+        use std::os::windows::fs::OpenOptionsExt as _;
+        const FILE_FLAG_OPEN_REPARSE_POINT: u32 = 0x0020_0000;
+        options.custom_flags(FILE_FLAG_OPEN_REPARSE_POINT);
+    }
+    let file = options.open(path)?;
+    let meta = file.metadata()?;
+    #[cfg(windows)]
+    {
+        use std::os::windows::fs::MetadataExt as _;
+        const FILE_ATTRIBUTE_REPARSE_POINT: u32 = 0x0400;
+        if (meta.file_attributes() & FILE_ATTRIBUTE_REPARSE_POINT) != 0 {
+            return Err(io::Error::from(io::ErrorKind::InvalidData));
+        }
+    }
+    if !meta.is_file() || meta.len() != expected_len {
+        return Err(io::Error::from(io::ErrorKind::InvalidData));
+    }
+    let cap = usize::try_from(expected_len).map_err(|_| io::Error::from(io::ErrorKind::InvalidData))?;
+    let mut bytes = std::vec::Vec::new();
+    bytes
+        .try_reserve_exact(cap)
+        .map_err(|_| io::Error::from(io::ErrorKind::OutOfMemory))?;
+    file.take(expected_len.saturating_add(1)).read_to_end(&mut bytes)?;
+    if bytes.len() != cap {
+        return Err(io::Error::from(io::ErrorKind::InvalidData));
+    }
+    Ok(bytes)
+}
+
 /// Rejects any symlink along `rel` under `home` (every existing ancestor component and leaf) so
 /// pre-planted symlinks inside `$BLAZE_HOME` can never redirect bootstrap writes or cleanup.
 fn ensure_no_symlink_components(
     home: &Path,
     rel: &str,
     action: &'static str,
 ) -> Result<PathBuf, DriverError> {
-    match fs::symlink_metadata(home) {
+    let lstat_home = home_for_lstat(home);
+    match fs::symlink_metadata(&lstat_home) {
         Ok(meta) if meta.file_type().is_symlink() => {
             return Err(DriverError::SymlinkRefused { action });
         }
         Ok(_) => {}
         Err(err) if err.kind() == io::ErrorKind::NotFound => {}
         Err(detail) => return Err(DriverError::Io { action, detail }),
     }
-    let mut current = home.to_path_buf();
+    let mut current = lstat_home;
     for segment in rel.split('/') {
         current.push(segment);
         match fs::symlink_metadata(&current) {
@@ -120,13 +183,7 @@ impl LocalStoreView for OsLocalStoreView<'_> {
         else {
             return false;
         };
-        let Ok(meta) = fs::symlink_metadata(&full) else {
-            return false;
-        };
-        if !meta.is_file() || meta.len() != seg_meta.extent.len {
-            return false;
-        }
-        let Ok(bytes) = fs::read(&full) else {
+        let Ok(bytes) = read_regular_exact_len(&full, seg_meta.extent.len) else {
             return false;
         };
         seg_meta.verify_raw(&bytes).is_ok()
@@ -201,18 +258,18 @@ fn verify_existing_release_matches(src_dir: &Path, dst_dir: &Path) -> Result<(),
             action: "checking existing release manifest length",
         });
     }
-    let existing = File::open(&dst_manifest_path).map_err(|detail| DriverError::Io {
-        action: "opening existing release manifest for comparison",
-        detail,
+    let dst_manifest = read_regular_exact_len(&dst_manifest_path, expected_len).map_err(|detail| {
+        if detail.kind() == io::ErrorKind::InvalidData {
+            DriverError::ExistingReleaseMismatch {
+                action: "reading existing release manifest for comparison",
+            }
+        } else {
+            DriverError::Io {
+                action: "reading existing release manifest for comparison",
+                detail,
+            }
+        }

```

**File**: `crates/blaze-launcher/src/unix.rs` (modified, +140/-12)
```diff
@@ -16,6 +16,7 @@ use std::os::unix::ffi::{OsStrExt, OsStringExt};
 use std::os::unix::net::UnixStream;
 use std::path::{Path, PathBuf};
 use std::sync::OnceLock;
+use std::time::{Duration, Instant};
 
 use blaze_launch::wire::run::{COMPLETION_FRAME_MAX, COMPLETION_PREFIX, PANIC_PAYLOAD_MAX, PanicPayload, TestCompletion};
 use blaze_launch_rt::run_mode::{Bind, BindError, Dlsym, End, STOPPED};
@@ -154,10 +155,56 @@ enum Sidecar {
 
 /// Decodes an even-length hex string into a `PathBuf` using a stack buffer (used for `store_hex=`
 /// so arbitrary Unix paths containing newlines or non-UTF-8 bytes survive line-oriented sidecars).
+/// Refuses empty paths or paths containing embedded NUL bytes.
 fn hex_path(hex: &str) -> Option<PathBuf> {
     let mut buf = [0u8; 4096];
     let len = blaze_hex::decode_into(hex.as_bytes(), &mut buf).ok()?;
-    Some(PathBuf::from(OsStr::from_bytes(buf.get(..len)?)))
+    let bytes = buf.get(..len)?;
+    if bytes.is_empty() || bytes.contains(&0) {
+        return None;
+    }
+    Some(PathBuf::from(OsStr::from_bytes(bytes)))
+}
+
+/// Strips control delimiters (`\n`, `\r`, `\0`) so `argv[0]` cannot inject extra key=value lines
+/// into the line-oriented telemetry `.meta` file.
+fn sanitize_meta_value(raw: &str) -> String {
+    raw.chars()
+        .map(|c| if matches!(c, '\n' | '\r' | '\0') { ' ' } else { c })
+        .collect()
+}
+
+fn write_meta_file_nofollow(path: &Path, content: &[u8]) -> std::io::Result<()> {
+    use blaze_sys::posix::io::{OpenFlags, ftruncate, open};
+    use blaze_sys::posix::proc;
+    use std::os::fd::FromRawFd as _;
+
+    let name = CString::new(path.as_os_str().as_bytes())
+        .map_err(|why| std::io::Error::new(std::io::ErrorKind::InvalidInput, why))?;
+    let cpath = blaze_sys::Path::new(&name);
+    let flags = OpenFlags::WRITE
+        | OpenFlags::CLOSE_ON_EXEC
+        | OpenFlags::NO_FOLLOW
+        | OpenFlags::NONBLOCK
+        | OpenFlags::NO_CONTROLLING_TTY;
+    let error = |why: Errno| std::io::Error::from_raw_os_error(i32::from(why.raw()));
+    // Validate an existing inode (regular file, single link) before truncating it.
+    let fd = match retry_intr(|| open(cpath, flags | OpenFlags::CREATE | OpenFlags::EXCLUSIVE, 0o600)) {
+        Ok(fd) => fd,
+        Err(Errno::Exist) => {
+            let fd = retry_intr(|| open(cpath, flags, 0)).map_err(error)?;
+            let status = retry_intr(|| proc::stat_fd(fd.fd())).map_err(error)?;
+            if status.st_mode & proc::S_IFMT != proc::S_IFREG || status.st_nlink != 1 {
+                return Err(std::io::ErrorKind::InvalidData.into());
+            }
+            retry_intr(|| ftruncate(fd.fd(), 0)).map_err(error)?;
+            fd
+        }
+        Err(why) => return Err(error(why)),
+    };
+    // SAFETY: `into_raw` transfers ownership of the newly opened descriptor to `File`.
+    let mut file = unsafe { std::fs::File::from_raw_fd(fd.into_raw()) };
+    file.write_all(content)
 }
 
 /// Capacity and tags of the in-binary stub configuration slot patched by `blaze test` when creating
@@ -1154,7 +1201,9 @@ fn run_mode(
                 Err(why) => stop(CANNOT_RUN, &format!("{}: the wall clock does not read: {why}", telemetry::VAR)),
             };
             let pid = blaze_sys::posix::thread::getpid();
-            if let Err(why) = std::fs::write(&meta_path, format!("pid={pid}\npackage={pkg}\nstarted_ms={now_ms}\n")) {
+            let safe_pkg = sanitize_meta_value(&pkg);
+            let meta_text = format!("pid={pid}\npackage={safe_pkg}\nstarted_ms={now_ms}\n");
+            if let Err(why) = write_meta_file_nofollow(&meta_path, meta_text.as_bytes()) {
                 stop(CANNOT_RUN, &format!("{}: the run's meta file {} could not be written: {why}", telemetry::VAR, meta_path.display()));
             }
             let Ok(cpath) = CString::new(path.into_vec()) else {
@@ -1422,14 +1471,76 @@ fn run_viewer_daemon(shared: blaze_own::SharedAlloc<'static>) -> ! {
     }
 }
 
+fn wait_for_viewer_poll(
+    mut elapsed: impl FnMut() -> Duration,
+    mut sleep: impl FnMut(Timespec) -> Result<(), Errno>,
+) -> Result<(), Errno> {
+    retry_intr(|| {
+        let remaining = Duration::from_millis(25).saturating_sub(elapsed());
+        if remaining.is_zero() {
+            return Ok(());
+        }
+        sleep(Timespec::from_duration(remaining))
+    })
+}
+
+#[cfg(test)]
+mod viewer_tests {
+    use super::{Duration, Errno, wait_for_viewer_poll};
+
+    #[test]
+    fn interrupted_viewer_poll_sleeps_only_the_remaining_interval() {
+        let elapsed = std::cell::Cell::new(Duration::ZERO);
+        let mut requests = Vec::new();
+        let result = wait_for_viewer_poll(
+            || elapsed.get(),
+            |delay| {
+                requests.push(delay.nsec);
+                if requests.len() == 1 {
+                    elapsed.set(Duration::from_millis(9));
+                    return Err(Errno::Intr);
+                }
+                Ok(())
+  
```

**File**: `crates/blaze-record/src/chain.rs` (modified, +9/-4)
```diff
@@ -628,10 +628,15 @@ pub fn keep_answer<S: Store>(
     match get(store, Kind::Answer, Doing::ReadingAnswer, &key)? {
         Some(held) if S::bytes(&held) == answer => Ok(Kept::Held),
         Some(_) => Err(Error::TwoAnswers { key }),
-        None => store
-            .put(Kind::Answer, key, answer)
-            .map(|()| Kept::Written)
-            .map_err(|error| Error::Store { doing: Doing::KeepingAnswer, key, error }),
+        None => match store.put(Kind::Answer, key, answer) {
+            Ok(()) => Ok(Kept::Written),
+            // Another writer may have kept an answer between the read and the put.
+            Err(error) => match get(store, Kind::Answer, Doing::ReadingAnswer, &key)? {
+                Some(held) if S::bytes(&held) == answer => Ok(Kept::Held),
+                Some(_) => Err(Error::TwoAnswers { key }),
+                None => Err(Error::Store { doing: Doing::KeepingAnswer, key, error }),
+            },
+        },
     }
 }
 
```

**File**: `crates/blaze-record/src/tests.rs` (modified, +16/-0)
```diff
@@ -41,6 +41,7 @@ struct Memory {
     /// Every put that landed, in order.
     log: RefCell<Vec<(Kind, ContentId, Vec<u8>)>>,
     clashes: Cell<u32>,
+    competing_put: Cell<Option<&'static [u8]>>,
     tally: Tally,
 }
 
@@ -53,6 +54,10 @@ impl Store for Memory {
     }
 
     fn put(&self, kind: Kind, key: ContentId, bytes: &[u8]) -> Result<(), &'static str> {
+        if let Some(winner) = self.competing_put.take() {
+            self.put(kind, key, winner)?;
+            return Err("key already occupied");
+        }
         let mut kept = self.kept.borrow_mut();
         match kept.get(&(kind, key)) {
             Some(held) if held == bytes => Ok(()),
@@ -77,6 +82,17 @@ impl Store for Memory {
     }
 }
 
+#[test]
+fn a_refused_answer_put_recognizes_the_winning_writer() {
+    let store = Memory::default();
+    let key = base_key(0);
+    store.competing_put.set(Some(b"first"));
+    assert_eq!(keep_answer(&store, key, b"second"), Err(Error::TwoAnswers { key }));
+    let same = base_key(1);
+    store.competing_put.set(Some(b"same"));
+    assert_eq!(keep_answer(&store, same, b"same"), Ok(Kept::Held));
+}
+
 /// One run of the work: what it read (sorted by name, each once) and its answer.
 struct Ran {
     reads: Vec<(u8, Option<u8>)>,
```

**File**: `crates/blaze-spawn/src/linux_sentry.rs` (modified, +20/-12)
```diff
@@ -2766,7 +2766,7 @@ impl<'a> LinuxSentry<'a> {
             let desc = self.open_files.get(&desc_id).ok_or(EBADF)?;
             return self.stat_for_desc(desc);
         }
-        let base_dir = self.dir_for_at(pid, dirfd)?;
+        let base_dir = self.dir_for_path(pid, dirfd, raw_path.as_str())?;
         let follow = (flags & crate::linux_abi::AT_SYMLINK_NOFOLLOW) == 0;
         let resolved = self.vfs.resolve_path(base_dir.as_str(), raw_path.as_str(), follow)?;
         let path_str = resolved.as_str();
@@ -2976,7 +2976,7 @@ impl<'a> LinuxSentry<'a> {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let base = match self.dir_for_at(pid, dirfd) {
+        let base = match self.dir_for_path(pid, dirfd, raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
@@ -2998,7 +2998,7 @@ impl<'a> LinuxSentry<'a> {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let base = match self.dir_for_at(pid, dirfd) {
+        let base = match self.dir_for_path(pid, dirfd, raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
@@ -3029,11 +3029,11 @@ impl<'a> LinuxSentry<'a> {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let old_base = match self.dir_for_at(pid, old_dirfd) {
+        let old_base = match self.dir_for_path(pid, old_dirfd, old_raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let new_base = match self.dir_for_at(pid, new_dirfd) {
+        let new_base = match self.dir_for_path(pid, new_dirfd, new_raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
@@ -3060,7 +3060,7 @@ impl<'a> LinuxSentry<'a> {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let base = match self.dir_for_at(pid, dirfd) {
+        let base = match self.dir_for_path(pid, dirfd, link_raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
@@ -3087,7 +3087,7 @@ impl<'a> LinuxSentry<'a> {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let base = match self.dir_for_at(pid, dirfd) {
+        let base = match self.dir_for_path(pid, dirfd, raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
@@ -3228,7 +3228,7 @@ impl<'a> LinuxSentry<'a> {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let base = match self.dir_for_at(pid, dirfd) {
+        let base = match self.dir_for_path(pid, dirfd, raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
@@ -3596,7 +3596,7 @@ impl<'a> LinuxSentry<'a> {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
-        let base = match self.dir_for_at(pid, dirfd) {
+        let base = match self.dir_for_path(pid, dirfd, raw.as_str()) {
             Ok(value) => value,
             Err(e) => return neg_errno(e),
         };
@@ -4544,10 +4544,10 @@ impl<'a> LinuxSentry<'a> {
                     true
                 }
             });
-            // Explicit SIG_IGN requests automatic reaping. The default
-            // disposition also suppresses delivery but retains wait status.
+            // Default SIGCHLD retains wait status unless SA_NOCLDWAIT is set.
+            const SA_NOCLDWAIT: u64 = 2;
             let auto_reap = ppid == 1 || self.signal_action(ppid, crate::linux_abi::SIGCHLD)
-                .is_some_and(|action| action.sa_handler == SIG_IGN);
+                .is_some_and(|action| action.sa_handler == SIG_IGN || action.sa_flags & SA_NOCLDWAIT != 0);
             if auto_reap && self.processes.remove(&pid).is_none() {
                 return SentryEffect::Fault { tid, signal: SIGSEGV, addr: 0, reason: "missing zombie" };
             }
@@ -6649,6 +6649,14 @@ impl<'a> LinuxSentry<'a> {
         }
     }
 
+    fn dir_for_path(&self, pid: u32, dirfd: i32, raw_path: &str) -> Result<GuardedString<'a>, u16> {
+        if raw_path.starts_with('/') {
+            Ok(GuardedString::from_str_in("/", self.alloc))
+        } else {
+            self.dir_for_at(pid, dirfd)
+        }
+    }
+
     fn dir_for_at(&self, pid: u32, dirfd: i32) -> Result<GuardedString<'a>, u16> {
         if dirfd == crate::linux_abi::AT_FDCWD {
             return self.processes.get(&pid).map(|p| p.cwd.clone()).ok_or(EBADF);
```

**File**: `crates/blaze-spawn/src/linux_sentry_tests.rs` (modified, +53/-0)
```diff
@@ -1051,6 +1051,32 @@ fn failed_pipe_read_preserves_bytes_and_close_range_can_defer_close() {
     assert_eq!(u64::from(guest.sentry.active_address_space().expect("space").read_u32(buf + 8).expect("data")), reader);
 }
 
+#[test]
+fn sigchld_no_cldwait_wakes_parent_without_wait_status() {
+    use crate::linux_abi::{ECHILD, SIG_DFL, SIGCHLD};
+
+    let alloc = heap();
+    let elf = with alloc = alloc { build_test_elf64(ET_EXEC, 0x40_1000, 0x40_1000, None) };
+    let mut guest = SimGuest::new(LinuxSentry::hermetic(cid(99), "/tmp", alloc));
+    let _ = guest.load_root("/bin/app", elf.as_slice(), &["/bin/app"], &[], "/tmp").expect("load");
+    let _ = guest.syscall(SYS_BRK, [0; 6]);
+    let buf = guest.regs.x[0];
+    let _ = guest.syscall(SYS_BRK, [buf + 4096, 0, 0, 0, 0, 0]);
+    let act = LinuxSigAction { sa_handler: SIG_DFL, sa_flags: 2, sa_restorer: 0, sa_mask: 0 };
+    guest.sentry.active_address_space_mut().expect("parent").write_bytes(buf, &act.to_le_bytes(), true).expect("action");
+    let _ = guest.syscall(SYS_RT_SIGACTION, [u64::from(SIGCHLD), buf, 0, 8, 0, 0]);
+    assert_eq!(guest.ret_i64(), 0);
+    let _ = guest.syscall(SYS_CLONE, [u64::from(SIGCHLD), 0, 0, 0, 0, 0]);
+    let child = u64::try_from(guest.ret_i64()).expect("child pid");
+    let wait = guest.syscall(SYS_WAIT4, [child, 0, 0, 0, 0, 0]);
+    assert!(matches!(wait, SentryEffect::SwitchThread { to_tid: 1001, .. }));
+    let exit = guest.syscall(SYS_EXIT_GROUP, [23, 0, 0, 0, 0, 0]);
+    assert!(matches!(exit, SentryEffect::SwitchThread { to_tid: 1000, .. }));
+    assert_eq!(guest.ret_i64(), -i64::from(ECHILD));
+    let _ = guest.syscall(SYS_WAIT4, [child, 0, 0, 0, 0, 0]);
+    assert_eq!(guest.ret_i64(), -i64::from(ECHILD));
+}
+
 #[test]
 fn child_exit_closes_pipe_before_wait_status_retry() {
     let alloc = heap();
@@ -1322,3 +1348,30 @@ fn sparse_mremap_preserves_protected_pages_and_rejects_invalid_moves_atomically(
     assert_eq!(space.read_u32(moved + len), Ok(0));
     assert_eq!(space.resident_pages(), pages + 1);
 }
+
+#[test]
+fn absolute_at_syscalls_ignore_invalid_dirfd_while_relative_refuse() {
+    use crate::linux_abi::{AT_REMOVEDIR, EBADF, SYS_MKDIRAT, SYS_NEWFSTATAT, SYS_UNLINKAT};
+
+    let alloc = heap();
+    let elf = with alloc = alloc { build_test_elf64(ET_EXEC, 0x40_1000, 0x40_1000, None) };
+    let mut guest = SimGuest::new(LinuxSentry::hermetic(cid(101), "/tmp", alloc));
+    let _ = guest.load_root("/bin/app", elf.as_slice(), &["/bin/app"], &[], "/tmp").expect("load");
+    let _ = guest.syscall(SYS_BRK, [0; 6]);
+    let buf = guest.regs.x[0];
+    let _ = guest.syscall(SYS_BRK, [buf + 4096, 0, 0, 0, 0, 0]);
+    let abs = b"/tmp/absdir\0";
+    let rel = b"reldir\0";
+    let space = guest.sentry.active_address_space_mut().expect("space");
+    space.write_bytes(buf, abs, true).expect("abs");
+    space.write_bytes(buf + 64, rel, true).expect("rel");
+    let bad_fd = u64::from(99u32);
+    let _ = guest.syscall(SYS_MKDIRAT, [bad_fd, buf, 0o755, 0, 0, 0]);
+    assert_eq!(guest.ret_i64(), 0);
+    let _ = guest.syscall(SYS_NEWFSTATAT, [bad_fd, buf, buf + 128, 0, 0, 0]);
+    assert_eq!(guest.ret_i64(), 0);
+    let _ = guest.syscall(SYS_UNLINKAT, [bad_fd, buf, u64::from(AT_REMOVEDIR), 0, 0, 0]);
+    assert_eq!(guest.ret_i64(), 0);
+    let _ = guest.syscall(SYS_MKDIRAT, [bad_fd, buf + 64, 0o755, 0, 0, 0]);
+    assert_eq!(guest.ret_i64(), -i64::from(EBADF));
+}
```

**File**: `crates/blaze-unwind/src/lib.rs` (modified, +66/-12)
```diff
@@ -502,6 +502,11 @@ fn each_fde(eh_frame: &[u8], eh_frame_at: u64, mut fde: impl FnMut(usize, u64) -
     eh_frame_at.checked_add(eh_frame.len().widen_to::<u64>()).ok_or(bad(eh_frame_at, 0))?;
     let mut at = 0usize;
     let mut cached = None;
+    let mut known_cies: [Option<(usize, Result<Cie, ()>)>; 16] = [None; 16];
+    let mut known_count = 0usize;
+    let mut all_cies_cached = true;
+    let mut last_older: [Option<(usize, Cie)>; 4] = [None; 4];
+    let mut last_older_next = 0usize;
     let mut invalid_cie = None;
     while at < eh_frame.len() {
         let length = read32(eh_frame, at).ok_or(bad(eh_frame_at, at))?;
@@ -529,6 +534,12 @@ fn each_fde(eh_frame: &[u8], eh_frame_at: u64, mut fde: impl FnMut(usize, u64) -
             if cie.is_err() && invalid_cie.is_none() {
                 invalid_cie = Some(at);
             }
+            if let Some(slot) = known_cies.get_mut(known_count) {
+                *slot = Some((at, cie.map_err(|_| ())));
+                known_count += 1;
+            } else {
+                all_cies_cached = false;
+            }
             cached = Some((at, cie));
         } else {
             let error = bad(eh_frame_at, at);
@@ -538,21 +549,46 @@ fn each_fde(eh_frame: &[u8], eh_frame_at: u64, mut fde: impl FnMut(usize, u64) -
                 Some((pos, Ok(info))) if pos == offset => Ok(info),
                 Some((pos, Err(_))) if pos == offset => Err(error),
                 Some((pos, _)) if offset < pos => {
-                    // An older CIE must start a record, even if an FDE body
-                    // contains bytes that would parse as a CIE.
-                    let mut cur = 0usize;
-                    while cur < offset {
-                        let len = read32(eh_frame, cur).ok_or(error)?;
-                        if len < 4 || len == u32::MAX {
+                    if let Some(&(_, info)) = last_older
+                        .iter()
+                        .flatten()
+                        .find(|&&(old_pos, _)| old_pos == offset)
+                    {
+                        Ok(info)
+                    } else if let Some((_, found)) = known_cies
+                        .get(..known_count)
+                        .unwrap_or_default()
+                        .iter()
+                        .flatten()
+                        .find(|&&(cie_pos, _)| cie_pos == offset)
+                    {
+                        found.map_err(|()| error)
+                    } else if all_cies_cached {
+                        // Every genuine prior CIE record fit in `known_cies`, so `offset`
+                        // cannot start a real CIE record.
+                        Err(error)
+                    } else {
+                        // An older CIE must start a record, even if an FDE body
+                        // contains bytes that would parse as a CIE.
+                        let mut cur = 0usize;
+                        while cur < offset {
+                            let len = read32(eh_frame, cur).ok_or(error)?;
+                            if len < 4 || len == u32::MAX {
+                                return Err(error);
+                            }
+                            let len = idx(len);
+                            cur = (cur + 4).checked_add(len).ok_or(error)?;
+                        }
+                        if cur != offset {
                             return Err(error);
                         }
-                        let len = idx(len);
-                        cur = (cur + 4).checked_add(len).ok_or(error)?;
-                    }
-                    if cur != offset {
-                        return Err(error);
+                        let info = read_cie(eh_frame.get(..pos).ok_or(error)?, offset, error)?;
+                        if let Some(slot) = last_older.get_mut(last_older_next) {
+                            *slot = Some((offset, info));
+                            last_older_next = (last_older_next + 1) % last_older.len();
+                        }
+                        Ok(info)
                     }
-                    read_cie(eh_frame.get(..pos).ok_or(error)?, offset, error)
                 }
                 Some(_) | None => return Err(error),
             }?;
@@ -866,4 +902,22 @@ mod tests {
             out.free();
         }
     }
+
+    #[test]
+    fn extended_dwarf64_and_repeated_older_cie_references_are_bounded() {
+        // 64-bit DWARF extended length marker (0xffff_ffff) is rejected.
+        assert_eq!(
+            eh_frame_hdr_len(&[0xff, 0xff, 0xff, 0xff, 0, 0, 0, 0], 0),
+            Err(UnwindInfoError::BadFde { at: 0 })
+        );
+        // Multiple FDEs after a later CIE referencing CIE #0 resolve from the CIE table.
+        let mut frame = [0u8; 17 + 17 + 20 + 20 + 4];
+        frame[..17].copy_from_slice(&FRAME[..17]); // CIE 0 at 0
+        frame[17..34].copy_from_slice(&FRAME[..17]); // CIE 1 at 17
+        frame[34..54].copy_from_slice(&FRA
```

---

### Incident Patch 2: `79c374cc` (2026-12-18)
**Commit Message**: fix(own,consteval): add sound may_dangle Owner/OwnedVec and cfg!/cfg_attr predicate isolation in code_id (H596) (#4490)

**File**: `crates/blaze-consteval/src/code_id.rs` (modified, +533/-77)
```diff
@@ -49,62 +49,269 @@ impl Drop for MacroInputs<'_> {
     }
 }
 
-/// Skip documentation attributes whose Markdown includes need not be in a
-/// source pack. Return the first token of any other attribute to the caller.
-/// `Some(None)` means EOF. An unterminated doc attribute returns `None`.
-fn next_code_token<'t>(tokens: &mut impl Iterator<Item = &'t str>) -> Option<Option<&'t str>> {
-    let mut word = tokens.next();
-    while word == Some("#") {
-        word = tokens.next();
-        if word == Some("!") {
-            word = tokens.next();
-        }
-        if word == Some("[") {
-            word = tokens.next();
-            if word != Some("doc") {
-                continue;
-            }
-            let mut depth = 1usize;
-            while depth != 0 {
-                let token = tokens.next()?;
-                if token == "[" {
-                    depth = depth.checked_add(1)?;
-                } else if token == "]" {
-                    depth -= 1;
-                }
-            }
-            word = tokens.next();
-        }
+/// Only a matcher can turn an arbitrary identifier into a call. Once inside
+/// one, even apparent builtins and attributes are tokens it can recapture.
+#[derive(Clone, Copy, PartialEq, Eq)]
+enum Context {
+    Code,
+    Matcher,
+    Ignore,
+    Predicate,
+    Attribute,
+    Conditional,
+    AttributeTail,
+    Doc,
+    Derive,
+}
+
+fn arguments(name: &str) -> Context {
+    // assert_eq!, debug_assert! and friends are library macro_rules!
+    // definitions. They retain matcher semantics like other templates.
+    match name.strip_prefix("r#").unwrap_or(name) {
+        "stringify" => Context::Ignore,
+        "cfg" | "include" | "include_str" | "include_bytes" | "env" | "option_env" | "concat"
+        | "compile_error" | "file" | "line" | "column" | "module_path" | "format_args"
+        | "format_args_nl" | "assert" => Context::Code,
+        _ => Context::Matcher,
     }
-    Some(word)
 }
 
-/// A matcher sees every token, including attributes and nested invocations.
-/// Only an adjacent identifier, bang and opening delimiter start a token tree.
-#[derive(Default)]
+// The lexer already split the tokens. Keep non-ASCII starts such as ℘
+// (XID_Start but not alphabetic) even without a Unicode identifier table.
+fn possible_ident_start(c: char) -> bool {
+    !c.is_ascii() || c == '_' || c.is_ascii_alphabetic()
+}
+
+fn macro_name(word: &str) -> bool {
+    word.starts_with("r#")
+        || (word != "_" && word.starts_with(possible_ident_start)
+            && (!blaze_comptime::is_rust_keyword(word)
+                || matches!(word, "async" | "await" | "dyn" | "try" | "gen" | "abstract" | "final"
+                    | "macro" | "override" | "priv" | "typeof" | "unsized" | "virtual")))
+}
+
+fn host_read_name(name: &str) -> bool {
+    matches!(name, "include" | "include_str" | "include_bytes" | "env" | "option_env")
+}
+
+#[derive(Clone, Copy)]
+enum Path {
+    Bare,
+    Root,
+    Standard,
+    Relative,
+    Other,
+}
+
+#[derive(Clone, Copy)]
+struct Frame {
+    context: Context,
+    depth: usize,
+    close: u8,
+}
+
+/// One frame per change of interpretation. Uniform groups only need a
+/// counter. For mixed delimiters, remember exceptions to the frame's
+/// default closer in two bits per nesting level, clearing them on pop.
 struct MacroNesting {
-    arguments: usize,
-    identifier: bool,
-    bang: bool,
+    parents: [Frame; 512],
+    level: usize,
+    current: Frame,
+    exceptions: [u64; 512],
+    first_mixed: Option<usize>,
+    depth: usize,
+    segment: Path,
+    path: Path,
+    dollar: bool,
+}
+
+struct Word<'t> {
+    text: &'t str,
+    call: bool,
+    dynamic: bool,
+    forwarded: bool,
+    attribute: bool,
 }
 
 impl MacroNesting {
-    fn next<'t>(&mut self, tokens: &mut impl Iterator<Item = &'t str>) -> Option<Option<&'t str>> {
-        let word = if self.arguments == 0 { next_code_token(tokens)? } else { tokens.next() };
-        let Some(word) = word else { return Some(None) };
-        if matches!(word, "(" | "[" | "{") && (self.bang || self.arguments != 0) {
-            self.arguments = self.arguments.checked_add(1)?;
-        } else if matches!(word, ")" | "]" | "}") {
-            self.arguments = self.arguments.saturating_sub(1);
-        }
-        self.bang = self.identifier && word == "!";
-        // Keep possible macro names conservative across editions, including
-        // `gen` before 2024 and reserved words the scanner has always tracked.
-        self.identifier = word.starts_with("r#")
-            || (word != "_" && word.starts_with(|c: char| c == '_' || c.is_alphabetic())
-                && (!blaze_comptime::is_rust_keyword(word)
-                    || matches!(word, "gen" | "abstract" | "final" | "macro" | "override" | "priv" | "typeof" | "unsized" | "virtual")));
-        Some(Some(word))
+    fn new() -> Self {
+        let root = Frame { context: Context::Code, depth
```

**File**: `crates/blaze-own/src/brand.rs` (modified, +24/-0)
```diff
@@ -186,6 +186,29 @@ pub trait DropWith<C>: Sized {
     fn drop_with(self, cx: C);
 }
 
+/// Contextual teardown suitable for a `#[may_dangle]` owner.
+///
+/// # Safety
+/// Given a live matching context, moving `Self` into `drop_with` and executing
+/// it (including unwind paths) must be valid even after borrowed payloads
+/// expire. Only access live storage metadata, release storage through the
+/// context and run ordinary drop glue on owned values. Never inspect payloads,
+/// invoke their methods or dispatch to arbitrary contextual destructors.
+/// Every value receiving drop glue must be visible to dropck through owning
+/// fields or `PhantomData`, including values behind pointers or in partial buffers.
+/// A safe `DropWith` alone can read a borrowed field and gives no such guarantee.
+///
+/// ```compile_fail,E0277
+/// use blaze_own::{Alloc, DropWith, MayDangleDropWith};
+/// struct Reader<'n>(&'n str);
+/// impl DropWith<Alloc<'_>> for Reader<'_> {
+///     fn drop_with(self, _: Alloc<'_>) { assert!(!self.0.is_empty()); }
+/// }
+/// fn eligible<T: for<'a> MayDangleDropWith<Alloc<'a>>>() {}
+/// eligible::<Reader<'static>>();
+/// ```
+pub unsafe trait MayDangleDropWith<C>: DropWith<C> {}
+
 impl<T: DropWith<C>, C> DropWith<C> for Option<T> {
     #[inline]
     fn drop_with(self, cx: C) {
@@ -271,6 +294,7 @@ impl<T, F: FnOnce(T)> DerefMut for LinearGuard<T, F> {
     }
 }
 
+// Neither parameter may dangle. The arbitrary closure can inspect T and its captures.
 impl<T, F: FnOnce(T)> Drop for LinearGuard<T, F> {
     #[inline]
     fn drop(&mut self) {
```

**File**: `crates/blaze-own/src/cap.rs` (modified, +11/-5)
```diff
@@ -1,7 +1,7 @@
 //! Capability-threaded (`using alloc: Alloc<'_>`) zero-stored-allocator containers
 //! (`docs/plan/design/using-alloc-unification.md`, Option A Wave 1).
 //!
-//! Every container here stores **zero allocator bytes**. Vectors and strings share the
+//! The linear containers store **zero allocator bytes**. Vectors and strings share the
 //! indexed buffer implementation in `crate::indexed_vec::RawParts`.
 //!
 //! | type | `I` | size (64-bit) | `Option<Self>` | notes |
@@ -64,6 +64,10 @@ use core::{
     },
 };
 
+mod owned;
+pub use owned::{Owned, OwnedBox, OwnedSoa, OwnedString, OwnedVec, Owner, OwnerAlloc, SharedOwned};
+pub use crate::MayDangleDropWith;
+
 use crate::{
     Alloc, Arena, Brand, BrandedAlloc, Bump, DropWith, Heap4Plant, LenIdx, Pack,
     blaze_int::Cast,
@@ -4491,6 +4495,8 @@ impl_field_drop!([T, const K: usize] Buckets<T, K>, items);
 #[blaze::holds]
 pub struct BucketWriter<T, const K: usize> {
     slots: CompactVec<MaybeUninit<T>>,
+    // Initialized prefixes own T even though MaybeUninit suppresses drop glue.
+    _owns: PhantomData<T>,
     write_at: [u32; K],
     ends: [u32; K],
 }
@@ -4511,7 +4517,7 @@ impl<T, const K: usize> BucketWriter<T, K> {
             *end = total;
         }
         let slots = CompactVec::try_with_uninit_len(Cast::<u32, usize>::widen(total))?;
-        Ok(Self { slots, write_at, ends })
+        Ok(Self { slots, write_at, ends, _owns: PhantomData })
     }
 
     #[track_caller]
@@ -4602,7 +4608,7 @@ impl<'a, T, const K: usize> DropWith<Alloc<'a>> for BucketWriter<T, K> {
     #[inline]
     #[blaze::consumes]
     fn drop_with(self, cx: Alloc<'a>) {
-        let Self { slots: VecIdx { mut raw }, write_at, ends } = self;
+        let Self { slots: VecIdx { mut raw }, write_at, ends, .. } = self;
         let _dealloc = DeallocGuard {
             ptr: raw.ptr_non_null().cast(),
             layout: raw.current_layout(),
@@ -4618,7 +4624,7 @@ impl<'a, T, const K: usize> DropWith<Bump<'a>> for BucketWriter<T, K> {
     #[inline]
     #[blaze::consumes]
     fn drop_with(self, _cx: Bump<'a>) {
-        let Self { slots: VecIdx { mut raw }, write_at, ends } = self;
+        let Self { slots: VecIdx { mut raw }, write_at, ends, .. } = self;
         // SAFETY: Consuming the writer yields its exclusive slots and matching cursors.
         unsafe { Self::drop_written(raw.as_mut_ptr(), &write_at, &ends) };
     }
@@ -4628,7 +4634,7 @@ impl<'a, T, const K: usize> DropWith<Arena<'a>> for BucketWriter<T, K> {
     #[inline]
     #[blaze::consumes]
     fn drop_with(self, _cx: Arena<'a>) {
-        let Self { slots: VecIdx { mut raw }, write_at, ends } = self;
+        let Self { slots: VecIdx { mut raw }, write_at, ends, .. } = self;
         // SAFETY: Consuming the writer yields its exclusive slots and matching cursors.
         unsafe { Self::drop_written(raw.as_mut_ptr(), &write_at, &ends) };
     }
```

**File**: `crates/blaze-own/src/cap/owned.rs` (added, +443/-0)
```diff
@@ -0,0 +1,443 @@
+//! RAII for capability containers. The linear representation stays allocator-free.
+
+use core::{
+    borrow::Borrow,
+    fmt,
+    hash::{Hash, Hasher},
+    marker::PhantomData,
+    mem::ManuallyDrop,
+    ops::{Deref, DerefMut},
+};
+
+use super::{
+    Arc, BTreeMap, BTreeSet, BitCol, Box, BucketWriter, Buckets, FlatMap, FlatSet, Heap4,
+    Lists, Packed, RawBuf, Rc, SharedSegs, SmallTagCol, Soa, String, StringIdx, ThinArc,
+    ThinStr, Vec, VecDeque, VecIdx,
+};
+use crate::{
+    Alloc, DropWith, LenIdx, MayDangleDropWith, Pack, SharedAlloc,
+    soa::{CloneColumns, ColumnAt, Columns},
+};
+
+// SAFETY: RawParts owns T via PhantomData<T>. Its sealed length and pointer
+// representations contain only metadata. free_in drops the initialized slice.
+unsafe impl<T, I: LenIdx> MayDangleDropWith<Alloc<'_>> for VecIdx<T, I> {}
+// SAFETY: Box witnesses T directly and drops it in place under a deallocation guard.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for Box<T> {}
+// SAFETY: RawSoa witnesses C, the actual row tuple. Sealed Columns drops
+// initialized runs of its fields with slice glue before the slab is released.
+unsafe impl<C: Columns> MayDangleDropWith<Alloc<'_>> for Soa<C> {}
+// SAFETY: RawBuf witnesses T but only deallocates storage, with no element access.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for RawBuf<T> {}
+// SAFETY: PhantomData<T> covers both initialized runs. Ring metadata alone
+// determines the two slices to drop and the block to release.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for VecDeque<T> {}
+// SAFETY: RawBTree witnesses (K, V). IntoIter tears down nodes and entries
+// by structural position without comparing keys or inspecting values.
+unsafe impl<K, V> MayDangleDropWith<Alloc<'_>> for BTreeMap<K, V> {}
+// SAFETY: The sole map owns (T, ()) and receives the context unchanged.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for BTreeSet<T> {}
+
+// SAFETY: The owned vector witnesses (K, V) and drops entries without sorting.
+unsafe impl<K, V> MayDangleDropWith<Alloc<'_>> for FlatMap<K, V> {}
+// SAFETY: The owned vector witnesses K and drops keys without comparing them.
+unsafe impl<K> MayDangleDropWith<Alloc<'_>> for FlatSet<K> {}
+// SAFETY: The data vector owns T. Teardown delegates without invoking Ord.
+unsafe impl<T: Ord> MayDangleDropWith<Alloc<'_>> for Heap4<T> {}
+// SAFETY: Only the items vector owns elements and receives contextual teardown.
+unsafe impl<T, const K: usize> MayDangleDropWith<Alloc<'_>> for Buckets<T, K> {}
+// SAFETY: PhantomData<T> covers the initialized prefixes selected by the
+// cursors. drop_written runs slice glue, including on the unwind path.
+unsafe impl<T, const K: usize> MayDangleDropWith<Alloc<'_>> for BucketWriter<T, K> {}
+// SAFETY: The two vectors own T and u32. Both use ordinary vector teardown.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for Lists<T> {}
+// SAFETY: Only bytes and indices are owned. No T is materialized or decoded.
+unsafe impl<T: Pack, const K: usize> MayDangleDropWith<Alloc<'_>> for Packed<T, K> {}
+// SAFETY: PhantomData<T> covers the published prefix. Exclusive teardown
+// uses segment pointers and length to run drop glue and release each block.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for SharedSegs<T> {}
+
+// SAFETY: ArcInner owns T through the handle's PhantomData. Release touches
+// only the count until the last handle runs drop glue and frees the block.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for Arc<T> {}
+// SAFETY: RcInner likewise witnesses T. Only the count is read before final drop.
+unsafe impl<T> MayDangleDropWith<Alloc<'_>> for Rc<T> {}
+// SAFETY: PhantomData<(H, T)> covers header and tail. Only the count and
+// length are inspected before final slice and header drop glue.
+unsafe impl<H, T> MayDangleDropWith<Alloc<'_>> for ThinArc<H, T> {}
+// SAFETY: Delegates to the owning ThinArc with no borrowed payload.
+unsafe impl MayDangleDropWith<Alloc<'_>> for ThinStr {}
+// SAFETY: Only the byte vector is released. LenIdx is sealed to integers.
+unsafe impl<I: LenIdx> MayDangleDropWith<Alloc<'_>> for StringIdx<I> {}
+// SAFETY: Delegates to the owned tag column without interpreting bits.
+unsafe impl MayDangleDropWith<Alloc<'_>> for BitCol {}
+// SAFETY: The words vector owns only integers and receives the context unchanged.
+unsafe impl<const BITS: u32> MayDangleDropWith<Alloc<'_>> for SmallTagCol<BITS> {}
+
+mod private {
+    pub trait Sealed {}
+    impl Sealed for crate::Alloc<'_> {}
+    impl Sealed for crate::SharedAlloc<'_> {}
+}
+
+/// A retained handle whose copies always identify the same allocator.
+pub trait OwnerAlloc: private::Sealed + Copy {
+    fn handle(&self) -> Alloc<'_>;
+}
+
+impl OwnerAlloc for Alloc<'_> {
+    fn handle(&self) -> Alloc<'_> {
+        *self
+    }
+}
+
+impl OwnerAlloc for SharedAlloc<'_> {
+    fn handle(&self) -> Alloc<'_> {
+        self.local()
+    }
+}
+
+/// An owner that retains the live allocator through
```

**File**: `crates/blaze-own/src/lib.rs` (modified, +2/-1)
```diff
@@ -210,10 +210,11 @@ pub use arena_ptr::{ArenaBase, ArenaVec, ArenaVecIdx, Ref32};
 pub use buckets::{BucketBuilder, BucketCounts, BucketsIter};
 pub use boxed::{Box, CallOnce};
 pub use brand::{
-    Arena, Brand, BrandedAlloc, BrandedBump, DropWith, LinearGuard, replace_linear, swap_linear,
+    Arena, Brand, BrandedAlloc, BrandedBump, DropWith, LinearGuard, MayDangleDropWith, replace_linear, swap_linear,
     take_option, with_brand,
 };
 pub use btree::{BTreeMap, BTreeSet};
+pub use cap::{Owned, OwnedBox, OwnedSoa, OwnedString, OwnedVec, SharedOwned};
 pub use byte_cursor::{
     ByteCursor, PatchSlot, RevBitCursor, ScratchBuf, ScratchFull, SeqExecCtx, SeqLeafResult,
     SeqOp, SliceWriter, common_prefix_len,
```

**File**: `crates/blaze-own/src/tests.rs` (modified, +1/-0)
```diff
@@ -81,6 +81,7 @@ mod arena;
 // `cap::BitCol`, `cap::SmallTagCol`, branded indexing,
 // and ergonomics helpers) with zero-leak `Counting::assert_empty()` and `blaze-sim` property tests.
 mod unmanaged_dod;
+mod cap_owned;
 mod cap_soundness;
 
 // ---------------------------------------------------------------------------------------------
```

**File**: `crates/blaze-own/src/tests/cap_owned.rs` (added, +171/-0)
```diff
@@ -0,0 +1,171 @@
+//! Drop order for capability owners retaining their allocator.
+
+use core::{
+    cell::RefCell,
+    sync::atomic::{AtomicUsize, Ordering::SeqCst},
+};
+
+use super::Counted;
+use crate::{
+    Erased,
+    cap::{OwnedBox, OwnedSoa, OwnedVec},
+    testing::{Counting, TestHeap},
+};
+
+#[test]
+fn references_can_expire_before_the_owners_drop() {
+    let counting = Counting::new(TestHeap);
+    let erased = Erased::new(&counting);
+    let alloc = erased.handle();
+    {
+        let mut values = OwnedVec::new_in(alloc);
+        let boxed;
+        let mut rows = OwnedSoa::new_in(alloc);
+        {
+            let value = 42u32;
+            values.push_in(&value);
+            boxed = OwnedBox::new_in(&value, alloc);
+            rows.push_in((&value, 7u8));
+            assert_eq!(values.as_slice(), &[&value]);
+            assert_eq!(*boxed, &value);
+            assert_eq!(rows.column::<0>(), &[&value]);
+        }
+        // All three buffers still exist after the referent goes out of scope.
+        assert_eq!(counting.live(), 3);
+    }
+    counting.assert_empty();
+}
+
+#[test]
+fn frozen_cache_borrow_can_end_before_teardown() {
+    struct Cache<'n, 'a> {
+        members: RefCell<OwnedVec<'a, &'n str>>,
+    }
+
+    // RefCell makes 'n invariant. The cache itself must be borrowable for 'n.
+    fn record<'n>(cache: &'n Cache<'n, '_>, name: &'n str) {
+        cache.members.borrow_mut().push_in(name);
+        assert_eq!(cache.members.borrow().as_slice(), &[name]);
+    }
+
+    let counting = Counting::new(TestHeap);
+    let erased = Erased::new(&counting);
+    {
+        let cache = Cache { members: RefCell::new(OwnedVec::new_in(erased.handle())) };
+        {
+            let text = std::string::String::from("member");
+            record(&cache, text.as_str());
+        }
+        assert_eq!(counting.live(), 1);
+    }
+    counting.assert_empty();
+}
+
+#[test]
+fn owners_drop_each_payload_once_and_release_their_blocks() {
+    let counting = Counting::new(TestHeap);
+    let erased = Erased::new(&counting);
+    let alloc = erased.handle();
+    let drops = AtomicUsize::new(0);
+    {
+        let mut values = OwnedVec::new_in(alloc);
+        values.push_in(Counted(&drops));
+        values.push_in(Counted(&drops));
+        {
+            let _boxed = OwnedBox::new_in(Counted(&drops), alloc);
+            {
+                let mut rows = OwnedSoa::new_in(alloc);
+                rows.push_in((Counted(&drops), Counted(&drops)));
+                assert_eq!(counting.live(), 3);
+                assert_eq!(drops.load(SeqCst), 0);
+            }
+            assert_eq!(drops.load(SeqCst), 2);
+            assert_eq!(counting.live(), 2);
+        }
+        assert_eq!(drops.load(SeqCst), 3);
+        assert_eq!(counting.live(), 1);
+    }
+    assert_eq!(drops.load(SeqCst), 5);
+    counting.assert_empty();
+}
+
+#[test]
+fn dropping_owned_vec_releases_each_owned_box() {
+    let counting = Counting::new(TestHeap);
+    let erased = Erased::new(&counting);
+    let alloc = erased.handle();
+    {
+        let mut boxes: OwnedVec<'_, OwnedBox<'_, u32>> = OwnedVec::with_capacity_in(2, alloc);
+        boxes.push_in(OwnedBox::new_in(3, alloc));
+        boxes.push_in(OwnedBox::new_in(7, alloc));
+        assert_eq!(counting.live(), 3);
+    }
+    counting.assert_empty();
+}
+
+#[test]
+fn retained_allocators_follow_clones_and_linear_extraction() {
+    use crate::{DropWith, OwnedString, SharedOwned, cap::Vec};
+    use core::{borrow::Borrow, fmt::Debug, hash::Hash};
+
+    fn shared_key<T: Send + Sync + Borrow<[u32]> + Eq + Hash + Debug>() {}
+    shared_key::<SharedOwned<'static, Vec<u32>>>();
+
+    let counting = Counting::new(TestHeap);
+    let erased = Erased::new(&counting);
+    let alloc = erased.handle();
+    {
+        let mut values = OwnedVec::with_capacity_in(2, alloc);
+        values.extend_from_slice_in(&[3u32, 1]);
+        values.sort_unstable();
+        let copy = values.clone();
+        assert_eq!(copy, OwnedVec::from_slice_in(&[1, 3], alloc));
+        assert_eq!(counting.live(), 2);
+        // SAFETY: The clone uses this same live allocator. We tear it down
+        // with that handle on this thread before the allocator goes away.
+        let raw = unsafe { copy.into_inner() };
+        assert_eq!(raw.as_slice(), &[1, 3]);
+        raw.drop_with(alloc);
+        assert_eq!(counting.live(), 1);
+        let mut text = OwnedString::from_str_in("row", alloc);
+        text.push_str_in("s");
+        assert_eq!(text.clone().as_str(), "rows");
+    }
+    counting.assert_empty();
+}
+
+#[test]
+fn owned_payload_lifetimes_can_shorten_together() {
+    type Owners<'a, 'n> = (
+        OwnedVec<'a, &'n u32>,
+        OwnedBox<'a, &'n u32>,
+        OwnedSoa<'a, (&'n u32, u8)>,
+    );
+
+    fn shorten<'a, 'long: 'short, 'short>(
+        owners: Owners<'a, 'long>,
+        value: &'short u32,
+    ) -> Owners<'a, 'short> {
+        let (mut value
```

**File**: `tools/dejank/crates/blaze-consteval.json` (modified, +1/-0)
```diff
@@ -247,6 +247,7 @@
     "notes": "Constant evaluation, memory and validity remain together. H170 guards the evaluator boundary while retaining blaze-build as the owner of layout and drop facts. No known open in-crate P0/P1 findings after Wave 4. code_id.rs MacroInputs and MacroText Deref support requests.is_empty(), requests.iter(), host.env(name) and host.include(path, ...) in crates/blaze-ladder/src/front2/code_id.rs:241–265 and iteration and path.as_str() in crates/blaze-bootstrap/src/front.rs:1798–1801. LossyMapErr remains on ground interning and record errors in machine.rs and machine/code.rs, children_of in machine/portable.rs, literal parsing in lit.rs and fixture conversions in fixture.rs. examples/census.rs matches Skip::Open and Skip::Convert. Explicit Rust 2024 derives on all-public records including Limits and mem::Pointer conflict with RedundantAutoDerive after migration. H464 edition readiness is false by static inspection."
   },
   "conclusions": [
+    "H596 Root Fix B. The shared scanner follows conditional doc reads and calls inside cfg!, distinguishes rooted stringify! from relative paths and metavariables, and rejects shadowed built-ins including grouped self renames. Mode frames count repeated delimiters. Regression cases cover 10,000 mixed delimiters and transition exhaustion. Static review only. No builds or tests ran.",
     "H576b HORDE migration closed 1/3 open items. C01 (ConstRecord) and C02 (Refusal and ConstError) remain blocked by blaze-bootstrap callers. Static review only. No builds or tests ran.",
     "H516 Step 2A calls AIR's eval_comptime_type_only directly in the resolver's arena so a returned string literal always reports a type mismatch. AIR validates cached result keys in the caller's arena. The cache regression test checks identity, costs and body digest through public getters. Both evaluators charge computed struct fields once. BuildEnum checks the representation's discriminant range before insertion and reports the offending argument index and value. The existing constant interpreter retains blaze-build. Static review only. No builds or tests ran.",
     "H496 removed 510 calls from 17 test source files (254 unwrap, 175 expect and 81 expect_err). All were test-only, including the fixture cases. No production signatures changed. Static review only. No compilation or tests ran.",
```

---

### Incident Patch 3: `cf13f7ff` (2026-12-18)
**Commit Message**: feat(mux,fmt,ctx): add zero-dep Git-style blaze-mux, standalone blaze-fmt bin, and CLI split plan (H594) (#4486)

**File**: `Cargo.lock` (modified, +4/-0)
```diff
@@ -1954,6 +1954,10 @@ dependencies = [
  "blaze-sys",
 ]
 
+[[package]]
+name = "blaze-mux"
+version = "0.0.0"
+
 [[package]]
 name = "blaze-native"
 version = "0.0.0"
```

**File**: `Cargo.toml` (modified, +3/-0)
```diff
@@ -111,6 +111,8 @@ std-allow-rust = [
     "blaze-lir",
     "blaze-manifest",
     "blaze-mem",
+    # Tiny Git-style mux binary: zero-dep std OS exec dispatcher (must not depend on bstd/blaze-std/compiler).
+    "blaze-mux",
     "blaze-new",
     "blaze-own",
     "blaze-pqc",
@@ -490,6 +492,7 @@ blaze-mcp = { path = "crates/blaze-mcp" }
 blaze-mem = { path = "crates/blaze-mem" }
 blaze-memchr = { path = "crates/blaze-memchr" }
 blaze-meter = { path = "crates/blaze-meter" }
+blaze-mux = { path = "crates/blaze-mux" }
 blaze-native = { path = "crates/blaze-native" }
 blaze-native-object = { path = "crates/blaze-native-object" }
 blaze-new = { path = "crates/blaze-new" }
```

**File**: `crates/blaze-ctx/src/bin/blaze-ctx.rs` (modified, +13/-3)
```diff
@@ -84,6 +84,7 @@ struct Run<'w> {
 /// Why a command failed, naming what and where. `'r` is the command line's.
 enum CtxError<'r> {
     UnknownCommand(&'r str),
+    GrantAfterSubcommand,
     FlagWantsValue { flag: &'static str, wants: &'static str },
     UnknownFormat(&'r str),
     BadBudget(&'r str, core::num::ParseIntError),
@@ -118,6 +119,9 @@ impl fmt::Display for CtxError<'_> {
             CtxError::UnknownCommand(other) => {
                 write!(f, "unknown subcommand {other:?} (expected index|query|outline|area|map)")
             }
+            CtxError::GrantAfterSubcommand => f.write_str(
+                "--grant must appear before the subcommand: `blaze-ctx --grant root=<dir> <subcommand> ..`",
+            ),
             CtxError::FlagWantsValue { flag, wants } => write!(f, "{flag} requires {wants}"),
             CtxError::UnknownFormat(val) => write!(f, "unsupported format {val:?} (expected 'tab' or 'json')"),
             CtxError::BadBudget(val, error) => write!(f, "invalid --budget {val:?}: expected positive integer ({error})"),
@@ -193,11 +197,17 @@ struct OwnedRepo<'f> {
 }
 
 impl Run<'_> {
+    /// The mux forwards `ctx` before the subcommand. Direct calls omit it.
+    fn command_index(args: &Args) -> usize {
+        if args.get(1) == Some("ctx") { 2 } else { 1 }
+    }
+
     fn command<'r>(&self, args: &'r Args) -> Result<(), CtxError<'r>> using alloc: Alloc<'static> {
-        let Some(cmd) = args.get(1) else {
+        let Some(cmd) = args.get(Self::command_index(args)) else {
             return self.print_usage();
         };
         match cmd {
+            "--grant" => Err(CtxError::GrantAfterSubcommand),
             "-h" | "--help" | "help" => self.print_usage(),
             "index" => self.cmd_index(args),
             "query" => self.cmd_query(args),
@@ -224,7 +234,7 @@ impl Run<'_> {
             .map_err(CtxError::Out)
     }
 
-    /// The flags and positional arguments after the subcommand (argument 1).
+    /// The flags and positional arguments after the subcommand.
     fn parse_flags<'r>(&self, args: &'r Args, allow_budget: bool, allow_stale: bool) -> Result<Flags<'r>, CtxError<'r>>
         using alloc: Alloc<'static>
     {
@@ -235,7 +245,7 @@ impl Run<'_> {
             expand_hops: true,
             include_stale: false,
         };
-        let mut i = 2usize;
+        let mut i = Self::command_index(args) + 1;
         while let Some(arg) = args.get(i) {
             match arg {
                 "--" => {
```

**File**: `crates/blaze-fmt/Cargo.toml` (modified, +6/-1)
```diff
@@ -14,8 +14,13 @@ repository.workspace = true
 [lib]
 doctest = false
 
+[[bin]]
+name = "blaze-fmt"
+path = "src/bin/blaze-fmt.rs"
+doctest = false
+
 [dependencies]
-blaze-own.workspace = true
+blaze-own = { workspace = true, features = ["std"] }
 # Config values, `--file-lines` and `--json` through blaze-data; `std` for the impls of std's
 # `String`, `Vec` and `PathBuf`, which the crate still holds.
 blaze-data = { workspace = true, features = ["std"] }
```

**File**: `crates/blaze-fmt/src/bin/blaze-fmt.rs` (added, +76/-0)
```diff
@@ -0,0 +1,76 @@
+//! Standalone formatter and sibling entry point for `blaze fmt`.
+
+#![forbid(unsafe_code)]
+
+use std::ffi::{OsStr, OsString};
+use std::io::Write;
+
+fn normalize_fmt_args(raw: impl Iterator<Item = OsString>) -> Result<Vec<String>, OsString> {
+    let mut args = raw.skip(1).peekable();
+    drop(args.next_if_eq(OsStr::new("fmt")));
+    args.map(OsString::into_string).collect()
+}
+
+fn main() {
+    let args = match normalize_fmt_args(std::env::args_os()) {
+        Ok(args) => args,
+        Err(bad) => {
+            writeln!(std::io::stderr(), "blaze-fmt: non-UTF-8 argument {bad:?}")
+                .unwrap_or_default();
+            std::process::exit(2);
+        }
+    };
+    let code = blaze_fmt::command::main(args, blaze_own::Heap::process().alloc());
+    std::process::exit(code);
+}
+
+#[cfg(test)]
+mod tests {
+    use std::ffi::OsString;
+
+    use super::normalize_fmt_args;
+
+    fn normalize(args: &[&str]) -> Result<Vec<String>, OsString> {
+        normalize_fmt_args(args.iter().copied().map(OsString::from))
+    }
+
+    #[test]
+    fn direct_and_forwarded_args_agree() -> Result<(), OsString> {
+        let expected = ["--check", "src/lib.rs"];
+        assert_eq!(
+            normalize(&["blaze-fmt", "--check", "src/lib.rs"])?,
+            expected
+        );
+        assert_eq!(
+            normalize(&["blaze-fmt", "fmt", "--check", "src/lib.rs"])?,
+            expected
+        );
+        assert!(normalize(&["blaze-fmt"])?.is_empty());
+        assert!(normalize(&["blaze-fmt", "fmt"])?.is_empty());
+        Ok(())
+    }
+
+    #[test]
+    fn only_one_leading_fmt_is_consumed() -> Result<(), OsString> {
+        assert_eq!(normalize(&["blaze-fmt", "fmt", "fmt"])?, ["fmt"]);
+        assert_eq!(
+            normalize(&["blaze-fmt", "-p", "fmt", "--", "fmt"])?,
+            ["-p", "fmt", "--", "fmt"]
+        );
+        Ok(())
+    }
+
+    #[cfg(unix)]
+    #[test]
+    fn non_utf8_argument_returns_original_bytes() {
+        use std::os::unix::ffi::OsStringExt;
+
+        let bad = OsString::from_vec(vec![0xff]);
+        let args = [
+            OsString::from("blaze-fmt"),
+            OsString::from("fmt"),
+            bad.clone(),
+        ];
+        assert_eq!(normalize_fmt_args(args.into_iter()), Err(bad));
+    }
+}
```

**File**: `crates/blaze-mux/Cargo.toml` (added, +24/-0)
```diff
@@ -0,0 +1,24 @@
+[package]
+name = "blaze-mux"
+description = "Tiny zero-dependency Git-style subcommand mux that dispatches to sibling Blaze binaries"
+publish = false
+
+version.workspace = true
+authors.workspace = true
+edition.workspace = true
+license.workspace = true
+rust-version.workspace = true
+repository.workspace = true
+
+[lib]
+doctest = false
+
+[[bin]]
+name = "blaze-mux"
+path = "src/main.rs"
+doctest = false
+
+[dependencies]
+
+[lints]
+workspace = true
```

**File**: `crates/blaze-mux/src/lib.rs` (added, +400/-0)
```diff
@@ -0,0 +1,400 @@
+#![forbid(unsafe_code)]
+
+//! Dispatch to known executables installed beside the mux. Only the first argument
+//! selects the route. The sibling receives the entire original argument slice.
+
+use std::ffi::OsString;
+use std::io::{self, Write};
+use std::path::{Path, PathBuf};
+use std::process::Command;
+use std::{env, fmt};
+
+#[derive(Clone, Copy, Debug, Eq, PartialEq)]
+pub enum CoreCommand {
+    Check,
+    Build,
+    Run,
+    Test,
+    Eval,
+    Clean,
+    Store,
+    Bootstrap,
+    Why,
+    Explain,
+    WarmToolchain,
+    Version,
+    Help,
+    LeadingFlag,
+}
+
+#[derive(Clone, Copy, Debug, Eq, PartialEq)]
+pub enum SubcommandBin {
+    Repl,
+    Mcp,
+    Fmt,
+    Ctx,
+    Lint,
+    Net,
+    Tui,
+    Bench,
+}
+
+#[derive(Clone, Copy, Debug, Eq, PartialEq)]
+pub enum Route {
+    Core(CoreCommand),
+    Subcommand(SubcommandBin),
+}
+
+#[derive(Debug)]
+pub enum MuxError {
+    InvalidSubcommand { token: String },
+    UnknownSubcommand { command: String },
+    NoExecutableDir { reason: String },
+    MissingSibling { command: String, tried: Vec<PathBuf> },
+    ExecFailed { binary: PathBuf, error: io::Error },
+}
+
+impl fmt::Display for MuxError {
+    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
+        match self {
+            Self::InvalidSubcommand { token } => write!(f, "invalid subcommand {token:?}"),
+            Self::UnknownSubcommand { command } => write!(f, "unknown subcommand {command:?}"),
+            Self::NoExecutableDir { reason } => write!(f, "cannot locate mux directory: {reason}"),
+            Self::MissingSibling { command, tried } => {
+                write!(f, "no executable for {command:?}, tried")?;
+                for path in tried {
+                    write!(f, " {}", path.display())?;
+                }
+                Ok(())
+            }
+            Self::ExecFailed { binary, error } => {
+                write!(f, "cannot execute {}: {error}", binary.display())
+            }
+        }
+    }
+}
+
+impl std::error::Error for MuxError {
+    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
+        match self {
+            Self::ExecFailed { error, .. } => Some(error),
+            Self::InvalidSubcommand { .. }
+            | Self::UnknownSubcommand { .. }
+            | Self::NoExecutableDir { .. }
+            | Self::MissingSibling { .. } => None,
+        }
+    }
+}
+
+impl MuxError {
+    fn exit_code(&self) -> i32 {
+        match self {
+            Self::InvalidSubcommand { .. } | Self::UnknownSubcommand { .. } => 2,
+            Self::NoExecutableDir { .. } | Self::ExecFailed { .. } => 126,
+            Self::MissingSibling { .. } => 127,
+        }
+    }
+}
+
+pub fn is_valid_subcommand_token(token: &str) -> bool {
+    (1..=240).contains(&token.len())
+        && !token.starts_with('-')
+        && token.bytes().all(|b| b.is_ascii_alphanumeric() || matches!(b, b'-' | b'_'))
+}
+
+/// Classify arguments after the program name. Flags belong to the core parser.
+pub fn classify_argv(argv: &[OsString]) -> Result<Route, MuxError> {
+    use CoreCommand as Core;
+    use SubcommandBin as Bin;
+
+    let Some(first) = argv.first() else {
+        return Ok(Route::Core(Core::Help));
+    };
+    let word = first.to_str().ok_or_else(|| MuxError::InvalidSubcommand {
+        token: first.to_string_lossy().into_owned(),
+    })?;
+    Ok(match word {
+        "check" => Route::Core(Core::Check),
+        "build" => Route::Core(Core::Build),
+        "run" => Route::Core(Core::Run),
+        "test" => Route::Core(Core::Test),
+        "eval" => Route::Core(Core::Eval),
+        "clean" => Route::Core(Core::Clean),
+        "store" => Route::Core(Core::Store),
+        "bootstrap" => Route::Core(Core::Bootstrap),
+        "why" => Route::Core(Core::Why),
+        "explain" => Route::Core(Core::Explain),
+        "warm-toolchain" => Route::Core(Core::WarmToolchain),
+        "--version" | "-V" => Route::Core(Core::Version),
+        "--help" | "-h" | "help" => Route::Core(Core::Help),
+        "repl" => Route::Subcommand(Bin::Repl),
+        "mcp" => Route::Subcommand(Bin::Mcp),
+        "fmt" => Route::Subcommand(Bin::Fmt),
+        "ctx" => Route::Subcommand(Bin::Ctx),
+        "lint" => Route::Subcommand(Bin::Lint),
+        "fetch" | "publish" | "login" => Route::Subcommand(Bin::Net),
+        "tui" | "watch" => Route::Subcommand(Bin::Tui),
+        "bench" => Route::Subcommand(Bin::Bench),
+        flag if flag.starts_with('-') && !flag.contains('\0') => Route::Core(Core::LeadingFlag),
+        other if is_valid_subcommand_token(other) => {
+            return Err(MuxError::UnknownSubcommand { command: other.to_owned() });
+        }
+        invalid => return Err(MuxError::InvalidSubcommand { token: invalid.to_owned() }),
+    })
+}
+
+impl Route {
+    fn candidates(self) -> &'static [&'static str] {
+        use CoreCommand as Core;
+        use SubcommandBin as Bin;
+
+       
```

**File**: `crates/blaze-mux/src/main.rs` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+#![forbid(unsafe_code)]
+
+fn main() {
+    std::process::exit(blaze_mux::run_from_env());
+}
```

#### Recent Merged Pull Requests:
- **PR #4496** (2026-12-18): feat(cas): linear durability state machine and inverted reachability index (H603) (@andrewgazelka)
- **PR #4495** (2026-12-18): perf(scope,cli): dirty-only persistent radix scope cell publication (H600) (@andrewgazelka)
- **PR #4494** (2026-12-18): perf(jit): single-pass SSA OSR liveness in blaze-lir and misel (H602) (@andrewgazelka)
- **PR #4493** (2026-12-18): refactor(cli): delete unused segmented-rows persistence (Lane #9 / H604) (@andrewgazelka)
- **PR #4492** (2026-12-18): feat(store-ops,bootstrap): store-tagged bootstrap registry & --from/--from-scratch modes (H593) (@andrewgazelka)
- **PR #4491** (2026-12-18): docs(roadmap): add Codex Top-10 highest-ROI unfinished wins roadmap (H595) (@andrewgazelka)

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

## X. security(launcher,vt,spawn,unwind,record,fact-shim): harden sandbox, FD/symlink,

**RULE**:
When implementing operations in `crates/blaze-fact-shim/src/lib.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `395a1227`: security(launcher,vt,spawn,unwind,record,fact-shim): harden sandbox, FD/symlink, VT DoS, and unwind bounds (H474). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/blaze-fact-shim/src/lib.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        options
            .mode(0o600)
            .custom_flags(core::ffi::c_int::from_ne_bytes(OpenFlags::CLOSE_ON_EXEC.bits().to_ne_bytes()));
            Ok(Waited::Ready(_)) => {
                let found = fds[0].found();
                if found.contains(PollEvents::ERR) || found.contains(PollEvents::NVAL) {
                    return fail_pending("reply FIFO reported poll error");
                }
                continue;
            }

    #[test]
    fn open_regular_refuses_directories() {
        let err = open_regular(&std::env::temp_dir()).expect_err("directory is not a regular file");
        #[cfg(unix)]
        assert_eq!(err.kind(), io::ErrorKind::InvalidInput);
        #[cfg(not(unix))]
        assert!(matches!(err.kind(), io::ErrorKind::InvalidInput | io::ErrorKind::PermissionDenied));
    }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        options.custom_flags(core::ffi::c_int::from_ne_bytes(OpenFlags::CLOSE_ON_EXEC.bits().to_ne_bytes()));
            Ok(Waited::Ready(_)) => continue,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `395a1227` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
