# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: indexable-inc-blaze-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc-blaze-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T04:53:49.192Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-indexable-inc-blaze-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc-blaze-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T04:53:49.192Z`  
> **Learning ID**: `LEARN-EVO-indexable-inc-blaze-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from indexable-inc-blaze-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source**: github ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Source Version**: `7e63f4ed`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T04:53:38.252Z  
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
> **Harvest Timestamp**: 2026-12-16T04:53:38.106Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `indexable-inc/blaze`
- **Description**: Incremental rust builds up to 92x faster than cargo/rustc. Backed by Y Combinator (F26).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3361 stars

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
    pub(crate) kind: IsaKind,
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

    /// AVX2's 256-bit vectors.
    ///
    /// # Safety
    ///
    /// The CPU this value is used on has AVX2 and the OS saves its registers (for example,
    /// `is_x86_feature_detected!("avx2")` said so): every function given this value may run
    /// AVX2 instructions.
    #[cfg(target_arch = "x86_64")]
    #[allow(unsafe_code, reason = "a constructor whose contract is the CPU's AVX2")]
    pub const unsafe fn avx2_unchecked() -> Isa {
        Isa { kind: IsaKind::Avx2 }
    }

    /// AVX-512F's 512-bit vectors.
    ///
    /// # Safety
    ///
    /// The CPU this value is used on has AVX-512F and AVX2 and the OS saves their registers:
    /// every function given this value may run AVX-512F and AVX2 instructions.
    #[cfg(target_arch = "x86_64")]
    #[allow(unsafe_code, reason = "a constructor whose contract is the CPU's AVX-512F")]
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
    if let Ok(value) = std::env::var("BLAZE_BOOTSTRAP_JOBS") {
        if let Ok(n) = value.as_str().parse::<usize>() {
            return n.max(1);
        }
    }
    let n = cpu_count();
    if n == 0 { 4 } else { n.min(12) }
}

#[cfg(mblaze)]
unsafe extern "C" {
    fn mb_std_cpu_count() -> usize;
    fn mb_std_run_workers(base: *mut u8, count: usize, stride: usize, run: extern "C" fn(*mut u8));
}

#[cfg(mblaze)]
fn cpu_count() -> usize {
    // SAFETY: sysconf takes no borrowed data and returns zero here on failure.
    unsafe { mb_std_cpu_count() }
}

#[cfg(mblaze)]
struct Task<'s, T, F> {
    slot: &'s mut T,
    run: &'s F,
}

#[cfg(mblaze)]
extern "C" fn run_task<T: Send, F: Fn(&mut T) + Sync>(ptr: *mut u8) {
    // SAFETY: dispatch pairs this specialization with a live, aligned Task<T, F>
    // array. The shim invokes the callback exactly once per distinct element.
    let task = unsafe { &mut *(ptr as *mut Task<'_, T, F>) };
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
    // SAFETY: the shim strides by Task size and joins before tasks or f drop.
    // Each task owns a disjoint mutable borrow and shares only the Sync function.
    unsafe {
        mb_std_run_workers(
            entries.as_mut_ptr() as *mut u8, entries.len(),
            core::mem::size_of::<Task<'_, T, F>>(), run_task::<T, F>,
        );
    }
}

#[cfg(not(mblaze))]
fn cpu_count() -> usize {
    std::thread::available_parallelism().map_or(0, |n| n.get())
}

struct SharedBodies<'s, 'w, 'a>(&'s FrozenBodies<'w, 'a>);

// SAFETY: FrozenBodies is constructed only around owned, immutable type
// columns and a world with the signature map moved out of its RefCell.
// Its sole operation reads cached environments, never the source provider,
// and uses local scratch even on path lookup and coroutine misses. No arena
// handle from the world is used. The dispatcher joins before thawing.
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
            // SAFETY: all lanes share one counter, each claims at most one
            // out-of-bounds ticket, and both lane and slot counts are bounded
            // by the batch window. No wrap or overlapping mutable slices.
            // The original slice is exclusively lent until dispatch joins.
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

// SAFETY: The batch privately constructs each slot over a distinct HeapArena.
// Its cursor cells have no thread affinity and its chunks use the process
// heap. A runner cannot duplicate slots or extract their allocator handles.
// Each lane touches only its claimed rows, and dispatch joins before the
// coordinator reads results or touches those arenas again.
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

// SAFETY: the only operation in the scope is EmitWorker::run. Its declaration
// maps and original LIR are frozen, including their non-Sync arena handles,
// which are never used to allocate. Only the process heap backs the exclusive
// result vector and its contents. Scratch is constructed on the worker.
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
    let run = &f;
    std::thread::scope(|scope| {
        for slot in rest {
            std::thread::Builder::new().stack_size(16 << 20)
                .spawn_scoped(scope, move || run(slot))
                .expect("blaze-bootstrap: spawning worker");
        }
        run(first);
    });
}

```

### Core Architecture Module: `crates/blaze-bootstrap/src/workers/export.rs`
```
//! Partition exporter storage before dispatch so workers own disjoint ranges.

use blaze_bootstrap::guarded::Buffer;
use blaze_export::{ExportRunner, SequentialExportRunner};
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
    end: usize,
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
        let parts = splits.len().saturating_sub(1);
        let count = self.jobs.min(parts);
        if count <= 1 {
            SequentialExportRunner.map_splits_mut(buf, splits, results, f);
            return;
        }
        let arena = HeapArena::with_chunk(0);
        let mut groups: Buffer<'_, Parts<'_, T, R>> = Buffer::with_capacity_in(count, arena.alloc());
        let mut rest = buf;
        let mut slots = results;
        let mut first = 0usize;
        for lane in 0..count {
            let end = first + (parts - first) / (count - lane);
            let (items, tail) = rest.split_at_mut(splits[end] - splits[first]);
            let (results, next) = slots.split_at_mut(slots.len().min(end - first));
            groups.push(Parts { first, end, items, results });
            rest = tail;
            slots = next;
            first = end;
        }
        super::dispatch(groups.as_mut_slice(), |group| {
            // Drive iteration by part, including adjacent identical offsets.
            let mut remaining = &mut *group.items;
            for part in group.first..group.end {
                let (slice, tail) = remaining.split_at_mut(splits[part + 1] - splits[part]);
                // As in SequentialExportRunner, a short result buffer still
                // visits every part, including parts with no output slot.
                let value = f(part, slice);
                if let Some(result) = group.results.get_mut(part - group.first) {
                    *result = Some(value);
                }
                remaining = tail;
            }
        });
    }
}

#[cfg(test)]
mod tests {
    use super::*;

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
            for (offset, slot) in chunk.iter_mut().enumerate() {
                let (path, text) = files[start + offset];
                let file_defaults = edition::default_extensions_for_path(path, defaults);
                *slot = Some(SharedOutline::parse_with_defaults(text, edition, file_defaults, heap));
            }
        });
        // Only the caller touches the crate frame, in module discovery order.
        // Keep the buffer owner live through the loop. mblaze does not drop
        // the implicit owning iterator produced by a by-value for loop.
        for slot in slots.as_mut_slice() {
            out.push(slot.take().expect("bootstrap worker skipped a file").into_frame(alloc));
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
//! storage-live AND (live by use on its resume or cancel path, OR maybe borrowed since its
//! `StorageLive`). rustc's is the same shape: rustc_mir_transform/src/coroutine/layout.rs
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

use blaze_own::Vec;
use core::alloc::Allocator;

use blaze_flow::flow::Local;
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
    /// Pairwise storage-conflict bit matrix over `saved` (`saved.len() * saved.len().div_ceil(64)`
    /// words): row `i` holds bit `j` when `saved[i]` and `saved[j]` may be storage-live
    /// simultaneously. Empty when `saved` is empty or exceeded the conflict matrix cap.
    pub conflicts: Vec<u64, A>,
    /// The number of suspensions (`.await`s) of the body: the tag holds `3 + points` values.
    pub points: u32,
}

/// The recipe of `lowered` (borrow lowering `lower_async`'s output over `body`), in `alloc`.
/// Refused by name: the saved set past its bound (`Form::Bound`), a local with no type or
/// identity row (`Form::Malformed`), two saved locals of one identity (`Form::IdentityTwice`,
/// at the expression: the builder could not tell which one a slot holds).
pub fn state_recipe<A: Allocator + Copy, B: Allocator + Clone>(body: &BodyView<'_>, lowered: &LoweredAsync<A>, alloc: B) -> Result<StateRecipe<B>, Refusal> {
    let range = lowered.range;
    let flow = &lowered.flow;
    // `saved_plan` takes the flow's own allocator `A` (its answer is read here and dropped).
    let plan = blaze_flow::saved_plan(flow, *flow.stmts.allocator()).map_err(|_| Refusal { form: Form::Bound, range })?;
    let mut out = Vec::with_capacity_in(plan.locals.len(), alloc);
    for &Local(l) in plan.locals.iter() {
        let ty = *lowered.local_ty.get(l as usize).ok_or(Refusal { form: Form::Malformed, range })?;
        let wrap = lowered.local_wrap.get(l as usize).copied().ok_or(Refusal { form: Form::Malformed, range })?;
        let identity = lowered.identity.get(l as usize).copied().ok_or(Refusal { form: Form::Malformed, range })?;
        out.push(SavedLocal { ty, wrap, identity });
    }
    // One saved local per key (identity.rs): sorted keys, a neighbour equal is the second.
    let mut keys: Vec<Identity, B> = Vec::with_capacity_in(out.len(), out.allocator().clone());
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
//!   as a `pub unsafe fn` that loads the table, checks it is not null (naming the table) and
//!   returns the entry as the macro's pointer type; a function slot as a `pub unsafe fn` of the
//!   function's own parameters that calls the entry, so C's `PyArray_GetNDArrayCVersion()` is
//!   Rust's too. Unsafe, never safe: the table is null until the library's import call has
//!   filled it (numpy's `import_array()`), and only the header vouches for the entry's type.
//!   Its doc says so under `# Safety`.

use blaze_hash::{FixedState, Map, MapOpts};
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

/// `name` as a Rust identifier into `out`: raw for a keyword, refused for a name no identifier
/// spells.
fn ident(out: &mut String, name: &str) -> Result<(), Fail> using alloc: Alloc<'_> {
    if UNSPELLABLE.contains(&name) {
        return Err(fail(Unexpressed::ReservedName));
    }
    if STRICT.contains(&name) {
        out.push_str("r#");
    }
    out.push_str(name);
    Ok(())
}

fn round_up(n: u64, align: u64) -> u64 {
    match align {
        0 | 1 => n,
        a => n.div_ceil(a) * a,
    }
}

/// The unsigned primitive of a storage unit's size.
fn unsigned_of(size: u32) -> Option<(&'static str, &'static str, u32)> {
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
        IntKind::LongLong => "::core::ffi::c_longlong",
        IntKind::ULongLong => "::core::ffi::c_ulonglong",
        IntKind::Int128 => "::core::primiti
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
#![deny(blaze::sans_io_core)]

// The process heap only where bytes cross into blaze-core's effects, which own process-heap
// vectors (`Effect::Append { bytes: Vec<u8> }`): a batch's payloads, a segment's pieces, a
// manifest's encoding. Everything else the store keeps is in the caller's `A` (rule 75).
use core::{alloc::Allocator, time::Duration};
use std::{
    alloc::Global,
    collections::{BTreeMap, BTreeSet},
};

use blaze_core::{Completion, Done, Effect, Extent, FileName, LockMode, Tag as EffectTag};
/// Effect queue passed into `Plain` state transitions.
pub(super) type EffectList = Vec<Effect>;
type EffectBuf<E> = Vec<Effect, E>;
type LaidVec<A> = Vec<Laid<A>, A>;
type PieceVec<A> = Vec<(u64, Vec<u8>), A>;
type ReusedVec<A> = Vec<(u64, ContentId), A>;
type SegDoneVec<A> = Vec<ReadySegment, A>;
type RootEditVec<A> = Vec<RootEdit, A>;
type SegmentVec<A> = Vec<Segment, A>;
type MappedPresentVec<'a, A> = Vec<(u64, usize), &'a A>;
type RootName = String;
use blaze_hash::{BuildKeyHasher, Map, MapOpts, hash_map::Entry as HashEntry};
use blaze_ids::{ContentId, crc32c};
use blaze_ids::extent::STORE_EXTENT_ALIGNMENT;
use blaze_int::Int;
use blaze_mem::Kept;
use blaze_own::Share;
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
    PAR_MIN_KEYS as PAR_SIDECAR_MIN_KEYS, PendingRoots, SIDECAR_ALLOC, SidecarBuilder, SidecarDelta,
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
    /// Not yet committed (or a replaceable pointer); lay out into the new segment.
    Keep,
    /// Already committed at `map_idx` with identical tag, length, and CRC; omit from the new segment.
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
) -> blaze_own::Vec<u8, Kept> {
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

/// Extracts the `tool-base.<pinned>.<triple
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
        Ok(self.private_segment_file())
    }

    pub(in crate::plain) fn check_extent_write(
        &self, seg: &Segment, key: Key, prefix: &[u8], payload: &[u8],
    ) -> Result<(), ExtentError> {
        if self.dropped.contains(&seg.id)
            || self.by_id.get(&seg.id).is_some_and(|&i| self.maps[i].seg().digest != seg.digest)
        {
            return Err(ExtentError::Conflict);
        }
        if seg.namespace != Namespace::LOCAL {
            // Scan across the split too, even for a spelling containing NULs.
            let overlap = self.needles().iter().map(<[u8]>::len).max().unwrap_or(0).saturating_sub(1);
            let start = prefix.len().saturating_sub(overlap);
            let mut boundary = self.alloc_vec();
            boundary.extend_from_slice(&prefix[start..]);
            boundary.extend_from_slice(&payload[..payload.len().min(overlap)]);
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
        if self.cfg.reads.contains(&seg.namespace) {
            self.committed_in_commit.push(key.0);
        }

        let mut roots = self.alloc_vec();
        if self.cfg.liveness == Liveness::Reached {
            roots.push(RootEdit::Lease { since: self.opened_generation.saturating_add(1), opened_ns: self.opened_ns });
        }
        let mut segs = self.alloc_vec();
        segs.push(ReadySegment { seg, file: self.segment_file(seg.id), written: true, staged: Some(temp) });
        self.pending_extents.push((key, loc));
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
//! made as the eager open made it (this boot's row, or a sealed row: no byte read), except an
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
use blaze_int::Int;
use blaze_own::Share;
use blaze_keyed::{
    kind::{Namespace, ReservedTag, Tag},
    store::StoreError,
};

use super::super::format::{Entry, LostKind};
use super::super::par::{Par, Serial};
use super::super::verified::{ProofKind, Unverified};
use super::{GRACE_NS, Got, Phase, Placed, Plain, Plant, Then};
use crate::Key;
use super::super::extent::{EXTENT_TAG, ExtentError, ExtentLoc};

pub(in crate::plain) enum ExtentProbe {
    Map,
    Search,
    Hit(usize, ExtentLoc),
}

/// Why a map asked late is refused ([`StoreError::Lost`]'s words).
const LATE_MAP: &str = "named by the generation this process opened, and its first probe came more than the grace period after the open: another process's compaction may have unlinked it since; a command maps every segment (Driven::map_all) before its first pool task";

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
    Mapped { map: usize, entry: Entry },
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
    /// The open, for a process that reads through the lock-free handle from its start (the
    /// handle's own open, a push of whole segments, the eager DST): every segment the
    /// generation names mapped at the open, an earlier boot's unsealed segment checked there,
    /// and every later generation mapped whole. The command's open is [`Plain::open`] (lazy).
    pub fn open_whole(&mut self, effects: &mut Vec<Effect>) {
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

    /// The probe order of this generation: its local rows not lost, largest (records) first,
    /// ties newest (a later row) first. Called whenever a generation is adopted.
    #[blaze::max_complexity(O(N log N))]
    pub(super) fn order_view(&mut self) {
        let segs = &self.manifest.segments;
        let dropped = &self.dropped;
        for segment in segs {
            if let Some(&at) = self.by_id.get(&segment.id) {
                self.maps[at].update_seal(segment);
            }
        }
        self.view.clear();
        self.view.extend((0..segs.len()).filter(|&row| segs[row].local && !dropped.contains(&segs[row].id)));
        self.view.sort_unstable_by(|&a, &b| segs[b].count.cmp(&segs[a].count).then(b.cmp(&a)));
        self.last_hit = None;
    }

    /// The mapped segment of `row`, when it is mapped, proved and not lost.
    pub(crate) fn mapped_row(&self, row: usize) -> Option<usize> {
        let seg = &self.manifest.segments[row];
        if self.dropped.contains(&seg.id) {
            return None;
        }
        self.by_id.get(&seg.id).copied().filter(|&map| self.maps[map].seg().digest == seg.digest)
    }

    /// A directory hint can select a mapping, never create its proof.
    pub(in crate::plain) fn probe_extent(&mut self, key: Key, now_ns: u64, effects: &mut Vec<Effect>) -> Result<ExtentProbe, ExtentError> {
        self.check_ready_for_map()?;
        let Some((row, hit)) = self.extents.lookup(&self.manifest, key) else {
            return Ok(ExtentProbe::Search);
        };
        let seg = self.manifest.segments[row];
        if self.dropped.contains(&seg.id) || !self.cfg.reads.contains(&seg.namespace) {
            return Ok(ExtentProbe::Search);
        }
        if self.unchecked.contains_key(&seg.id) {
            self.check_parked(seg.id);
            if self.dropped.contains(&seg.id) {
                return Ok(ExtentProbe::Search);
            }
        }
        let Some(map) = self.by_id.get(&seg.id).copied() else {
            self.ask_map(row, now_ns, effects)?;
            return Ok(ExtentProbe::Map);
        };
        if self.maps[map].seg().digest != seg.digest {
            return Err(ExtentError::Conflict);
        }
        if !hit.checked {
            let Some((_, entry)) = self.probe_counted(map, &key) else {
                return Ok(ExtentProbe::Search);
            };
            if self.maps[map].extent_location(entry)? != hit.loc {
                return Ok(ExtentProbe::Search);
            }
            self.extents.insert(key, hit.loc, true);
        }
        self.note_relied_mapped(map, key.0, EXTENT_TAG);
        Ok(ExtentProbe::Hit(map, hit.loc))
    }

    /// A canonical lookup after a missing or torn directory has no proof of
    /// admission. Check the payload once 
```

### Core Architecture Module: `crates/blaze-cli/src/code_pool/tile_worker.rs`
```
//! A worker owns its slab and its backlog across maker epochs. Only sealed,
//! independently owned records leave the worker on the completion channel.

use blaze_build::compiled_world::CompiledWorldView;
use blaze_build::l1_tile::L1TileArena;
use blaze_ladder::front2::program::WorldBridge;
use blaze_ladder::front2::source::NamesSource;
use blaze_own::{Alloc, FixedVec};
use blaze_scope::items_record::ItemPrefix;
use blaze_scope::resolve::At;

use super::{
    CompileRequest, EntryBuffer, ItemKey, Make, Maker, NamesRecords, Order, PoolGrant, RecordsProgram,
    RecvError, RowKind, RunError, SharedLazyFront, Typing, WalkError, WalkInbox, WorldImage,
};

const CLUSTER_MAX: usize = 16;
pub(super) type Batch<J> = FixedVec<J, CLUSTER_MAX>;

#[derive(Clone, Copy, Eq, Ord, PartialEq, PartialOrd)]
struct Location {
    module: Option<u128>,
    file: u32,
    start: u32,
    ordinal: u32,
}

// Only consult immutable resident columns. Reading a missing names record
// speculatively can charge its failure to the current function.
fn location<Image>(view: &CompiledWorldView<'_, Image>, key: ItemKey) -> Option<Location> {
    let id = view.lookup_item(key)?;
    let row = view.outline(id)?;
    Some(Location {
        module: view.name(id).map(|name| u128::from(name.module_id)),
        file: row.file_id,
        start: row.span_start,
        ordinal: id.0,
    })
}

// A run without a world still has the owner and language crates' item
// columns. identity_at reads their declaration order without asking for
// current source text, expanding macros or adding observations to a body.
fn declaration(names: NamesRecords<'_>, item: ItemKey) -> Option<Location> {
    names.records.incoherent_crates()?;
    let prefix = item.0.to_be_bytes();
    let krate = blaze_ladder::front2::program::lazy::key_crate(names.records, item)?;
    if !names.lang_crates.contains(&krate) {
        return None;
    }
    let record = names.records.items_record(krate)?;
    let ItemPrefix::One(index) = record.find_item_prefix(&prefix) else { return None };
    let row = record.identity_at(index).expect("invalid verified tile item identity")?;
    let file = match row.at {
        Some(At::File(file)) => file,
        Some(At::Expansion(_)) | None => u32::MAX,
    };
    Some(Location {
        module: Some(blaze_ladder::front2::keys::checker_of(row.module).0),
        file,
        start: row.outline.0,
        ordinal: u32::try_from(index).expect("item column exceeds u32"),
    })
}

fn locality(world: Option<&WorldImage<'_>>, names: NamesRecords<'_>, item: ItemKey) -> Option<Location> {
    let home = match world {
        Some(WorldImage::Framed(view)) => location(view, item),
        Some(WorldImage::Live(view)) => location(view, item),
        None => None,
    };
    home.or_else(|| declaration(names, item))
}

/// Keep instances of an item together within its module. Order the small
/// keys first, then permute the much larger requests in place. Pop from the
/// end, retaining FIFO order among equal items. Unknown rows stay in
/// dispatch order within their crate.
fn cluster<J>(batch: &mut Batch<J>, locality: impl Fn(&J) -> (ItemKey, Option<Location>)) {
    if batch.len() < 2 {
        return;
    }
    let mut keys = Batch::new();
    for (index, job) in batch.as_slice().iter().enumerate() {
        let (item, location) = locality(job);
        let key = (item.0 >> 64, location, index);
        assert!(keys.push(key).is_ok());
    }
    // keys[target].2 is the source index of the job wanted at target.
    let keys = keys.as_mut_slice();
    keys.sort_unstable_by(|a, b| b.cmp(a));
    let rows = batch.as_mut_slice();
    for target in 0..keys.len() {
        let mut at = target;
        while keys[at].2 != target {
            let source = keys[at].2;
            rows.swap(at, source);
            keys[at].2 = at;
            at = source;
        }
        keys[at].2 = at;
    }
}

impl<G, B> WalkInbox<'_, G, B> {
    /// Block only for the first job. A soft epoch boundary passes None and
    /// can take an already-buffered job without waiting for another dispatch.
    pub(super) fn next_tile_job(
        &mut self,
        wait: Option<&bstd::cx::Cx>,
        world: Option<&WorldImage<'_>>,
        names: NamesRecords<'_>,
    ) -> Result<CompileRequest<G>, RecvError> {
        if self.batch.is_empty() {
            let first = match wait {
                Some(cx) => self.jobs.recv(cx)?,
                None => self.jobs.try_recv()?,
            };
            assert!(self.batch.push(first).is_ok());
            while !self.batch.is_full() {
                let Ok(job) = self.jobs.try_recv() else { break };
                assert!(self.batch.push(job).is_ok());
            }
            cluster(&mut self.batch, |job| {
                let item = job.order.tabled;
                (item, locality(world, names, item))
            });
        }
        let job = self.batch.pop().expect("batch contains the first request");
        Ok(self.accept(job))
    }

    /// Only extend a soft epoch through jobs already in this bounded batch.
    pub(super) fn continues_cluster(
        &self, current: ItemKey, world: Option<&WorldImage<'_>>, names: NamesRecords<'_>,
    ) -> bool {
        let Some(next) = self.batch.as_slice().last() else { return false };
        let next = next.order.tabled;
        if current.0 >> 64 != next.0 >> 64 {
            return false;
        }
        let module = |item| locality(world, names, item).and_then(|row| row.module);
        module(current).is_some_and(|id| module(next) == Some(id))
    }

    // Called after selecting the current job, including on epoch carry and
    // retry. Do not dequeue the successor or open any records on its behalf.
    pub(super) fn prefetch_next(&self, world: Option<&WorldBridge<'_>>, shared: &SharedLazyFront) {
        let Some(next) = self.batch.as_slice().last() else { return };
        let key = next.order.tabled;
        if let Some(world) = world {
            if let Some(view) = world.fn_emit_view(key) {
                probe(view.air_bytes);
                if !view.body_bytes.is_empty() {
                    probe(view.body_bytes);
                    return;
                }
            } else if let Some(body) = world.checked_bytes(key).filter(|bytes| !bytes.is_empty()) {
                // A checked function need not have AIR yet.
                probe(body);
                return;
            }
            if let Some(head) = world.head_bytes(key) {
                probe(head);
            }
        }
        shared.prefetch_checked(key);
    }
}

// Read actual bytes from at most two cache lines worth of payload.
fn probe(bytes: &[u8]) {
    for line in bytes.chunks(64).take(2) {
        core::hint::black_box(line[0]);
    }
}

/// Preserve Order::make's digest handoff and sealed proof. The instance path
/// borrows the tile only through lowering, emission and record sealing.
pub(super) fn make<'n, G, T: Typing<RecordsProgram<'n>>>(
    tile: &L1TileArena,
    order: Order,
    maker: &mut Maker<'n, PoolGrant<G>, T>,
    grant: &PoolGrant<G>,
    name: &[u8],
    entry: &mut EntryBuffer<'_>,
) -> Result<(), WalkError<RunError>> {
    match order.kind {
        RowKind::Instance => {
            maker.set_checked_body_digest(order.checked_body_digest);
            maker.make_instance_in(grant, order.tabled, name, entry, Alloc::of(tile))
                .map_err(|why| WalkError::Make { tabled: order.tabled, why })
        }
        RowKind::Static | RowKind::ThreadLocal => order.make(maker, grant, name, entry),
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    use blaze_build::compiled_world::{CompiledWorldBuilder, NameRow, OutlineRow};

    #[test]
    fn drains_each_crate_module_in_source_order_once() {
        let mut builder = CompiledWorldBuilder::new_in(blaze_own::testing::heap().alloc());
        let mut jobs = Batch::new();
        for ticket in 0..CLUSTER_MAX {
            let krate = (ticket % 2) as u128;
            let module = (ticket / 2 % 2) as u32;
            let item = ItemKey((krate << 64) | ticket as u128);
            // Both the item key and the insertion ordinal oppose source order.
            let id = builder.push_outline(OutlineRow {
                item_key: item.0,
                parent_item: u32::MAX,
                file_id: (ticket / 8) as u32,
                span_start: (CLUSTER_MAX - ticket) as u32,
                span_len: 1,
                ..Default::default()
            }).expect("outline");
            builder.push_name(NameRow { item_id: id.0, module_id: module, ..Default::default() })
                .expect("module");
            jobs.push((item, ticket)).expect("within cap");
        }
        let view = builder.view().expect("valid live world");
        cluster(&mut jobs, |&(item, _)| (item, location(&view, item)));
        for expected in [4, 0, 12, 8, 6, 2, 14, 10, 5, 1, 13, 9, 7, 3, 15, 11] {
            assert_eq!(jobs.pop().expect("missing ticket").1, expected);
        }
        assert!(jobs.is_empty());
    }

    #[test]
    fn full_cluster_keeps_equal_instances_fifo_and_rejects_excess() {
        assert!((16..=32).contains(&CLUSTER_MAX));
        let mut jobs = Batch::new();
        for ticket in 0..CLUSTER_MAX {
            jobs.push(ticket).expect("within cap");
        }
        assert!(jobs.push(CLUSTER_MAX).is_err());
        cluster(&mut jobs, |_| (ItemKey(7), None));
        for expected in 0..CLUSTER_MAX {
            assert_eq!(jobs.pop(), Some(expected));
        }
        assert!(jobs.is_empty());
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

### Incident Patch 1: `611ac6fa` (2026-12-16)
**Commit Message**: fix(lir,mem,unit-graph): unroll/bce/resolve/thp bugfixes, pure intrinsics, and float piece forwarding (#3778)

Six verified bugfixes and optimizer improvements:

1. `blaze-lir/simplify/unroll.rs`: Emit all reductions' `Op::Param`
   instructions before combining 4-accumulator lanes in `u_red`, fixing
   the LIR verifier/miscompile violation when `plan.reductions.len() >= 2`.
2. `blaze-lir/simplify/bce_hoist.rs`: Reject loop versioning whenever
   any unprovable trap-exiting branch survives inside the versioned body.
3. `blaze-unit-graph/resolve.rs`: Allow registry crates with sibling
   `path = "../..."` + version (e.g. `serial 0.4.0`) to resolve through
   the locked registry source while preserving `PathOutsideAnchor` checks
   for local packages.
4. `blaze-mem/host.rs`: Gate Linux THP `MADV_HUGEPAGE` on
   `/sys/kernel/mm/transparent_hugepage/defrag` being `[never]` or
   `[defer]`, avoiding synchronous direct compaction stalls under
   `always`, `madvise`, and `defer+madvise`.
5. `blaze-lir/{op,fuel,simplify/{licm,memssa,aegraph}}.rs`: Add a
   conservative, sorted-table `is_pure_target_intrinsic` allowlist for
   pure register-only SIMD/FP/CRC/crypto/bitmanip intrinsics (keepi

**File**: `crates/blaze-lir/src/fuel.rs` (modified, +136/-4)
```diff
@@ -59,11 +59,13 @@ impl OpCost {
     pub const MEM: u64 = 3;
     /// Integer/float multiplication, division, remainder, sqrt, and FMA operations.
     pub const MUL_DIV: u64 = 4;
-    /// Function calls, invokes, tail calls, and target intrinsics.
+    /// Calls, invokes, tail calls, opaque target intrinsics, and inline assembly.
     pub const CALL: u64 = 5;
 }
 
 /// Returns the deterministic static fuel weight ([`OpCost`]) of a single LIR instruction `(op, ty)`.
+/// Without the intrinsic identity, this conservatively charges the full call cost.
+/// [`block_weighted_cost`] resolves names to charge register-only intrinsics less.
 pub fn op_cost(op: Op, ty: Ty) -> u64 {
     match op {
         Op::Param | Op::SlotLive | Op::SlotDead | Op::Assume => OpCost::ZERO,
@@ -74,6 +76,8 @@ pub fn op_cost(op: Op, ty: Ty) -> u64 {
         | Op::InvokeIndirect
         | Op::TailCall
         | Op::TailCallIndirect
+        | Op::Asm
+        | Op::AsmBr
         | Op::TargetIntrinsic => OpCost::CALL,
 
         Op::Mul
@@ -128,7 +132,103 @@ pub fn op_cost(op: Op, ty: Ty) -> u64 {
         | Op::ReduceFmax
         | Op::Bitmask => OpCost::SIMD,
 
-        _ => {
+        Op::Iconst
+        | Op::IconstWide
+        | Op::Fconst
+        | Op::FconstWide
+        | Op::Vconst
+        | Op::Null
+        | Op::Uninit
+        | Op::Add
+        | Op::Sub
+        | Op::Neg
+        | Op::And
+        | Op::Or
+        | Op::Xor
+        | Op::Not
+        | Op::Shl
+        | Op::Lshr
+        | Op::Ashr
+        | Op::Rotl
+        | Op::Rotr
+        | Op::UaddSat
+        | Op::SaddSat
+        | Op::UsubSat
+        | Op::SsubSat
+        | Op::Umin
+        | Op::Umax
+        | Op::Smin
+        | Op::Smax
+        | Op::UaddOverflow
+        | Op::SaddOverflow
+        | Op::UsubOverflow
+        | Op::SsubOverflow
+        | Op::Clz
+        | Op::Ctz
+        | Op::Popcnt
+        | Op::Bswap
+        | Op::Bitrev
+        | Op::Icmp
+        | Op::Fcmp
+        | Op::Select
+        | Op::Zext
+        | Op::Sext
+        | Op::Trunc
+        | Op::Fpext
+        | Op::Fptrunc
+        | Op::FptoUi
+        | Op::FptoSi
+        | Op::UitoFp
+        | Op::SitoFp
+        | Op::Bitcast
+        | Op::Fadd
+        | Op::Fsub
+        | Op::FminNum
+        | Op::FmaxNum
+        | Op::Fminimum
+        | Op::Fmaximum
+        | Op::Fcopysign
+        | Op::Fneg
+        | Op::Fabs
+        | Op::Floor
+        | Op::Ceil
+        | Op::Ftrunc
+        | Op::Nearest
+        | Op::Fround
+        | Op::Freeze
+        | Op::PtrAdd
+        | Op::PtrAddr
+        | Op::Expose
+        | Op::FromExposed
+        | Op::PtrWithAddr
+        | Op::FuncAddr
+        | Op::DataAddr
+        | Op::TlsAddr
+        | Op::SlotAddr
+        | Op::Project
+        | Op::FrameAddress
+        | Op::ReturnAddress
+        | Op::StackPointer
+        | Op::Jump
+        | Op::Br
+        | Op::Switch
+        | Op::Return
+        | Op::Unreachable
+        | Op::Trap
+        | Op::Resume
+        | Op::Suspend
+        | Op::Cancelled
+        | Op::AddrSpaceCast
+        | Op::GpuBarrier
+        | Op::SubgroupOp
+        | Op::GpuBuiltin
+        | Op::GpuDiscard
+        | Op::GpuDeriv
+        | Op::TexSample
+        | Op::RayQuery
+        | Op::DynAlloca
+        | Op::StackSave
+        | Op::StackRestore => {
             if ty.lanes() > 1 {
                 OpCost::SIMD
             } else {
@@ -144,8 +244,12 @@ pub fn block_weighted_cost(view: &View<'_>, block: u32) -> u64 {
     let mut total = 0u64;
     for inst in view.block(Block(block)) {
         let op = view.op(inst);
-        let ty = Ty(view.tys[inst]);
-        total = total.saturating_add(op_cost(op, ty));
+        let cost = if op == Op::TargetIntrinsic && view.is_pure_target_intrinsic(inst) {
+            OpCost::SIMD
+        } else {
+            op_cost(op, Ty(view.tys[inst]))
+        };
+        total = total.saturating_add(cost);
     }
     total.max(1)
 }
@@ -1758,6 +1862,34 @@ mod tests {
         verify::verify_in(v, alloc).expect("verified hidden param + hook");
     }
 
+    #[test]
+    fn weighted_cost_distinguishes_register_intrinsics_from_opaque_operations() {
+        assert_eq!(op_cost(Op::TargetIntrinsic, Ty::I32), OpCost::CALL);
+        assert_eq!(op_cost(Op::Asm, Ty::NONE), OpCost::CALL);
+        for (name, expected) in [
+            ("blaze.a64.crc32b", OpCost::SIMD),
+            ("unknown.intrinsic", OpCost::CALL),
+        ] {
+            let mut b = Builder::<TestHeap, Full>::new_in(64, TestHeap);
+            let sig = b.sig(
+                Conv::C,
+                Variadic::No,
+                &[Param::of(Ty::I32), Param::of(Ty::I32)],
+                &[Param::of(Ty::I32)],
+            );
+            let intrinsic = b.intrinsic(name, sig);
+            b.set_signature(sig);
+            let entry = b.create_block(BlockKind::Normal);
+            b.begin(entry);
+            let crc = b.param(Ty::I32);

```

**File**: `crates/blaze-lir/src/op.rs` (modified, +315/-1)
```diff
@@ -491,6 +491,270 @@ ops! {
     StackRestore = "stack_restore": V, None, None, None, No;
 }
 
+const PURE_BLAZE_INTRINSICS: &[&str] = &[
+    "a64.crc32b",
+    "a64.crc32cb",
+    "a64.crc32ch",
+    "a64.crc32cw",
+    "a64.crc32cx",
+    "a64.crc32h",
+    "a64.crc32w",
+    "a64.crc32x",
+    "a64.sha256h",
+    "a64.sha256h2",
+    "a64.sha256su0",
+    "a64.sha256su1",
+    "neon.bf16.widen.hi",
+    "neon.bf16.widen.lo",
+    "neon.bfcvtn.4s",
+    "neon.fcvtl.4h",
+    "neon.fcvtl2.8h",
+    "neon.fcvtn.4s",
+    "neon.sdot",
+    "neon.tbl16",
+    "neon.tbl64",
+    "neon.udot",
+    "neon.unpack.i4.hi",
+    "neon.unpack.i4.lo",
+    "neon.unpack.u4.hi",
+    "neon.unpack.u4.lo",
+];
+
+const PURE_AARCH64_EXACT: &[&str] = &[
+    "crc32b",
+    "crc32cb",
+    "crc32ch",
+    "crc32cw",
+    "crc32cx",
+    "crc32h",
+    "crc32w",
+    "crc32x",
+    "crypto.aesd",
+    "crypto.aese",
+    "crypto.aesimc",
+    "crypto.aesmc",
+    "crypto.rax1",
+    "crypto.sha1c",
+    "crypto.sha1h",
+    "crypto.sha1m",
+    "crypto.sha1p",
+    "crypto.sha1su0",
+    "crypto.sha1su1",
+    "crypto.sha256h",
+    "crypto.sha256h2",
+    "crypto.sha256su0",
+    "crypto.sha256su1",
+    "crypto.sha512h",
+    "crypto.sha512h2",
+    "crypto.sha512su0",
+    "crypto.sha512su1",
+    "crypto.xar",
+    "neon.pmull.v8i16",
+    "neon.pmull64",
+    "neon.sdot.v2i32.v8i8",
+    "neon.sdot.v4i32.v16i8",
+    "neon.udot.v2i32.v8i8",
+    "neon.udot.v4i32.v16i8",
+];
+
+const PURE_X86_EXACT: &[&str] = &[
+    "aesni.aesimc",
+    "aesni.aeskeygenassist",
+    "avx.vpermilvar.pd",
+    "avx.vpermilvar.pd.256",
+    "avx.vpermilvar.ps",
+    "avx.vpermilvar.ps.256",
+    "avx2.mpsadbw",
+    "avx2.packssdw",
+    "avx2.packsswb",
+    "avx2.packusdw",
+    "avx2.packuswb",
+    "avx2.permd",
+    "avx2.permps",
+    "avx2.pmadd.ub.sw",
+    "avx2.pmul.hr.sw",
+    "avx2.pshuf.b",
+    "avx2.psign.b",
+    "avx2.psign.d",
+    "avx2.psign.w",
+    "avx2.psllv.d",
+    "avx2.psllv.d.256",
+    "avx2.psllv.q",
+    "avx2.psllv.q.256",
+    "avx2.psrav.d",
+    "avx2.psrav.d.256",
+    "avx2.psrlv.d",
+    "avx2.psrlv.d.256",
+    "avx2.psrlv.q",
+    "avx2.psrlv.q.256",
+    "pclmulqdq",
+    "pclmulqdq.256",
+    "pclmulqdq.512",
+    "sha1msg1",
+    "sha1msg2",
+    "sha1nexte",
+    "sha1rnds4",
+    "sha256msg1",
+    "sha256msg2",
+    "sha256rnds2",
+    "sse2.packssdw.128",
+    "sse2.packsswb.128",
+    "sse2.packuswb.128",
+    "sse41.insertps",
+    "sse41.mpsadbw",
+    "sse41.packusdw",
+    "sse41.phminposuw",
+    "sse41.ptestnzc",
+    "sse42.crc32.32.16",
+    "sse42.crc32.32.32",
+    "sse42.crc32.32.8",
+    "sse42.crc32.64.64",
+    "ssse3.pmadd.ub.sw.128",
+    "ssse3.pmul.hr.sw.128",
+    "ssse3.pshuf.b.128",
+    "ssse3.psign.b.128",
+    "ssse3.psign.d.128",
+    "ssse3.psign.w.128",
+];
+
+const PURE_X86_BMI: &[&str] = &[
+    "bextr.32", "bextr.64", "bzhi.32", "bzhi.64", "pdep.32", "pdep.64", "pext.32", "pext.64",
+];
+
+const PURE_X86_AESNI: &[&str] = &[
+    "aesdec",
+    "aesdec.256",
+    "aesdec.512",
+    "aesdeclast",
+    "aesdeclast.256",
+    "aesdeclast.512",
+    "aesenc",
+    "aesenc.256",
+    "aesenc.512",
+    "aesenclast",
+    "aesenclast.256",
+    "aesenclast.512",
+];
+
+const PURE_X86_SSE2_AVX2: &[&str] = &[
+    "pavg.b", "pavg.w", "pmadd.wd", "pmulh.w", "pmulhu.w", "psad.bw", "psll.d", "psll.q", "psll.w",
+    "psra.d", "psra.w", "psrl.d", "psrl.q", "psrl.w",
+];
+
+const PURE_LLVM_FP_STEMS: &[&str] = &[
+    "llvm.ceil",
+    "llvm.copysign",
+    "llvm.fabs",
+    "llvm.floor",
+    "llvm.fma",
+    "llvm.maximum",
+    "llvm.maxnum",
+    "llvm.minimum",
+    "llvm.minnum",
+    "llvm.round",
+    "llvm.roundeven",
+    "llvm.sqrt",
+    "llvm.trunc",
+];
+
+const PURE_LLVM_FP_SUFFIXES: &[&str] = &["f32", "f64", "v1f64", "v2f32", "v2f64", "v4f32"];
+
+const PURE_AARCH64_V8_V16_V4_V2_I: &[&str] = &["v16i8", "v2i32", "v4i16", "v4i32", "v8i16", "v8i8"];
+const PURE_AARCH64_SHIFT_I: &[&str] = &[
+    "v16i8", "v1i64", "v2i32", "v2i64", "v4i16", "v4i32", "v8i16", "v8i8",
+];
+const PURE_AARCH64_VEC_ALL: &[&str] = &["v16i8", "v2i64", "v4i32", "v8i16"];
+const PURE_AARCH64_NARROW_V: &[&str] = &["v2i32", "v4i16", "v8i8"];
+const PURE_AARCH64_MULH_V: &[&str] = &["v2i32", "v4i16", "v4i32", "v8i16"];
+
+#[inline]
+fn has_sorted(table: &[&str], key: &str) -> bool {
+    table.binary_search(&key).is_ok()
+}
+
+/// Whether a target operation can be speculated and reused solely by its inputs.
+/// Match whole link names, including overloads. SIMD families include memory
+/// accesses, and Blaze kernels can write through pointer arguments.
+pub fn is_pure_target_intrinsic(name: &str) -> bool {
+    if let Some(op) = name.strip_prefix("blaze.") {
+        return has_sorted(PURE_BLAZE_INTRINSICS, op);
+    }
+    if let Some(op) = name.strip_prefix("llvm.aarch64.") {
+        if has_sorted(PURE_AARCH64_EXACT, op) {
+            return true;
+        }
+        let Some((stem, suffi
```

**File**: `crates/blaze-lir/src/simplify/aegraph.rs` (modified, +89/-11)
```diff
@@ -1481,7 +1481,10 @@ fn extra_triple(view: &View<'_>, at: usize) -> Option<(u32, u32, u32)> {
     Some((a, b, c))
 }
 
-fn is_pure_non_sret_call(view: &View<'_>, inst: usize) -> bool {
+fn is_pure_call_or_intrinsic(view: &View<'_>, inst: usize) -> bool {
+    if view.op(inst) == Op::TargetIntrinsic {
+        return view.is_pure_target_intrinsic(inst);
+    }
     if view.op(inst) != Op::Call {
         return false;
     }
@@ -1511,18 +1514,26 @@ fn pure_call_key(
     inst: usize,
     prefixes: &mut OrderSet<(u32, u32), FixedState, Alloc<'_>>,
 ) -> Option<GvnKey> {
-    // The caller has already established a pure, direct non-sret call.
+    // Intrinsic IDs bind both name and signature. Keep the opcode in the key
+    // so an intrinsic can never alias a direct call with the same numeric ID.
     let ty = *view.tys.get(inst)?;
     if Ty(ty) == Ty::NONE {
         return None;
     }
+    let op = view.op(inst);
     let at = u32_ix(*view.data.get(inst)?);
-    let (callee, sig, count) = extra_triple(view, at)?;
-    let args = view.extra.get(at + 3..at + 3 + u32_ix(count))?;
+    let (callee, sig, count, start) = if op == Op::TargetIntrinsic {
+        let (id, count) = extra_pair(view, at)?;
+        (id, NONE, count, at + 2)
+    } else {
+        let (callee, sig, count) = extra_triple(view, at)?;
+        (callee, sig, count, at + 3)
+    };
+    let args = view.extra.get(start..start.checked_add(u32_ix(count))?)?;
     let mut prefix = NONE;
     for &arg in args {
         let arg_ty = Ty(*view.tys.get(u32_ix(arg))?);
-        if !arg_ty.is_scalar() || arg_ty.is_ptr() {
+        if op == Op::Call && (!arg_ty.is_scalar() || arg_ty.is_ptr()) {
             return None;
         }
         let class = *inst_class.get(u32_ix(arg))?;
@@ -1535,7 +1546,7 @@ fn pure_call_key(
         assert!(prefix != NONE, "aegraph call prefix index exhausted");
     }
     Some(GvnKey {
-        op: Op::Call.to_byte(),
+        op: op.to_byte(),
         cond: 0,
         ty,
         a: callee,
@@ -1564,7 +1575,7 @@ fn compute_can_inherit_idom_mem<'a>(
             let op = view.op(inst);
             let flags = Flags(view.flags.get(inst).copied().unwrap_or(0));
             let is_writer = match op {
-                Op::Call if is_pure_non_sret_call(view, inst) => false,
+                Op::Call | Op::TargetIntrinsic if is_pure_call_or_intrinsic(view, inst) => false,
                 Op::Load => flags.contains(Flags::VOLATILE),
                 Op::Store
                 | Op::Call
@@ -1835,8 +1846,11 @@ pub fn aegraph_optimize<'a>(
                             }
                             continue;
                         }
-                        Op::Call if is_pure_non_sret_call(&view, inst) => {
-                            // Verified pure calls never clobber `mem_known`.
+                        Op::Call | Op::TargetIntrinsic if is_pure_call_or_intrinsic(&view, inst) => {
+                            // Register-only intrinsics are also safe to discard when unused.
+                            if op == Op::TargetIntrinsic {
+                                inst_kept[inst] = false;
+                            }
                             let key = pure_call_key(&view, &eg, &inst_class, inst, &mut prefixes);
                             if let Some(prev) = key.and_then(|key| gvn.lookup(key)) {
                                 let prev_cls = eg.find(prev);
@@ -4185,8 +4199,7 @@ fn elaborate<'a>(
                 || op.info().result == Res::None
                 || op.info().flags.meanings_only(flags).0 != 0
                 || match op {
-                    Op::Load => inst_kept.get(inst).copied().unwrap_or(true),
-                    Op::Call => inst_kept.get(inst).copied().unwrap_or(true),
+                    Op::Load | Op::Call | Op::TargetIntrinsic => inst_kept.get(inst).copied().unwrap_or(true),
                     Op::Udiv | Op::Sdiv | Op::Urem | Op::Srem => {
                         !trap_free.get(inst).copied().unwrap_or(false)
                     }
@@ -4834,6 +4847,71 @@ mod tests {
         verify::{verify, verify_in},
     };
 
+    #[test]
+    fn intrinsic_cse_preserves_identity_and_ordered_vector_operands() {
+        let heap = blaze_own::testing::heap();
+        let alloc = heap.alloc();
+        let mut b: Builder<_, Full> = Builder::new_in(64, alloc);
+        let ty = Ty::vector(crate::Scalar::I32, 4).unwrap();
+        let p = Param::of(ty);
+        let sig = b.sig(Conv::C, Variadic::No, &[p, p, p], &[p]);
+        let h = b.intrinsic("llvm.aarch64.crypto.sha256h", sig);
+        let h2 = b.intrinsic("llvm.aarch64.crypto.sha256h2", sig);
+        b.set_signature(sig);
+        let entry = b.create_block(BlockKind::Normal);
+        b.begin(entry);
+        let x = b.param(ty);
+        let y = b.param(ty);
+        let z = b.param(ty);
+        let a = b.target_intrinsic(h, &[x, y, z]);
+        let duplicate = b.target_intrinsic(h, &[x, y, z]);
+        let other_arg = b.
```

**File**: `crates/blaze-lir/src/simplify/bce_hoist.rs` (modified, +71/-1)
```diff
@@ -1579,7 +1579,7 @@ fn find_version_plan<A: Allocator + Copy>(
         bb.cmp(&ba).then_with(|| ha.cmp(&hb))
     });
 
-    for &cand_idx in order.iter() {
+    'candidates: for &cand_idx in order.iter() {
         let Some(outer) = counted.get(cand_idx) else {
             continue;
         };
@@ -1782,6 +1782,7 @@ fn find_version_plan<A: Allocator + Copy>(
         for &bb in &outer.loop_blocks {
             let term = view.terminator(Block(bb));
             let folded = folded_checks.get(&term).copied();
+            let mut remaining_trap = false;
             each(view, term, |item| {
                 if let Item::Edge(edge) = item {
                     if at(&outer.in_loop, to_idx(edge.block)) {
@@ -1793,9 +1794,17 @@ fn find_version_plan<A: Allocator + Copy>(
                     });
                     if !is_folded_trap {
                         set_at(&mut fast_reaches_outside, to_idx(edge.block), true);
+                        if is_panic_sink_block(view, edge.block, &outer.in_loop) {
+                            remaining_trap = true;
+                        }
                     }
                 }
             });
+            // A surviving panic branch still blocks vectorization. Inspect actual fast
+            // edges so unsupported conditions and checks past max_checks count too.
+            if remaining_trap {
+                continue 'candidates;
+            }
         }
 
         let mut slow_only_sinks = filled(blocks, false, &alloc);
@@ -2576,6 +2585,67 @@ mod tests {
         }
     }
 
+    #[test]
+    fn versioning_requires_every_trap_branch_to_be_eliminated() {
+        // Both checks share a sink. Eliminating the first edge must not hide the second.
+        for (pred, varying_len, budget, versioned) in [
+            (Some(IntCond::Ult), true, 2, false),
+            (Some(IntCond::Ne), false, 2, false),
+            (None, false, 2, false),
+            (Some(IntCond::Ult), false, 1, false),
+            (Some(IntCond::Ult), false, 2, true),
+        ] {
+            let mut b = Builder::<TestHeap, Full>::new_in(64, TestHeap);
+            let sig = b.sig(
+                Conv::C, Variadic::No,
+                &[Param::of(Ty::I64), Param::of(Ty::I64), Param::of(Ty::I64)], &[],
+            );
+            b.set_signature(sig);
+            let [entry, header, first, second, latch, trap, exit] = [(); 7].map(|_| b.create_block(BlockKind::Normal));
+            b.begin(entry);
+            let n = b.param(Ty::I64);
+            let a = b.param(Ty::I64);
+            let b_len = b.param(Ty::I64);
+            let zero = b.iconst(Ty::I64, 0);
+            let one = b.iconst(Ty::I64, 1);
+            b.jump((header, &[zero]));
+            b.begin(header);
+            let i = b.param(Ty::I64);
+            let stay = b.icmp(IntCond::Ult, i, n);
+            b.br(Flags::NONE, stay, (first, &[]), (exit, &[]));
+            b.begin(first);
+            let ok_a = b.icmp(IntCond::Ult, i, a);
+            b.br(Flags::NONE, ok_a, (second, &[]), (trap, &[]));
+            b.begin(second);
+            if let Some(cond) = pred {
+                let len = if varying_len { b.binary(Op::Xor, Flags::NONE, b_len, i) } else { b_len };
+                let ok_b = b.icmp(cond, i, len);
+                b.br(Flags::NONE, ok_b, (latch, &[]), (trap, &[]));
+            } else {
+                b.switch(i, (latch, &[]), &[(2, (trap, &[]))]);
+            }
+            b.begin(latch);
+            let next = b.binary(Op::Add, Flags::NONE, i, one);
+            b.jump((header, &[next]));
+            b.begin(trap);
+            b.trap(42);
+            b.begin(exit);
+            b.ret(&[]);
+            let orig = b.finish_checked().unwrap();
+            let opts = BceHoistOpts { max_checks: budget, ..BceHoistOpts::default_opt() };
+            let out = hoist_loop_bounds_checks(orig.view(), opts, TestHeap).unwrap();
+            verify::verify_in(out.func.view(), TestHeap).unwrap();
+            assert_eq!(out.stats.loops_versioned, u32::from(versioned));
+            assert_eq!(out.stats.checks_hoisted, if versioned { 2 } else { 0 });
+            for (n, a, len) in [(0, 0, 0), (4, 4, 4), (4, 3, 4), (4, 4, 3)] {
+                let args = [Val::Int(n), Val::Int(a), Val::Int(len)];
+                let expected = eval::run_in(orig.view(), &args, 1000, TestHeap).unwrap();
+                let actual = eval::run_in(out.func.view(), &args, 1000, TestHeap).unwrap();
+                assert_eq!(actual, expected);
+            }
+        }
+    }
+
     #[test]
     fn bounded_i32_index_in_i64_loop_keeps_guard_operands_same_width() {
         let mut b = Builder::<TestHeap, Full>::new_in(64, TestHeap);
```

**File**: `crates/blaze-lir/src/simplify/licm.rs` (modified, +53/-6)
```diff
@@ -486,10 +486,10 @@ pub fn hoist_loop_invariants<A: Allocator + Copy>(
                     continue;
                 }
                 let op = view.op(inst);
-                let pure_call = is_value_only_pure_call(&view, inst);
-                if !pure_call
-                    && (op == Op::Param || !inst_flags_zero(&view, inst) || !LoopPass::Licm.is_pure(op))
-                {
+                // Intrinsic purity depends on the declaration, unlike opcode-only loop transforms.
+                let pure = LoopPass::Licm.is_pure(op)
+                    || (op == Op::TargetIntrinsic && view.is_pure_target_intrinsic(inst));
+                if !is_value_only_pure_call(&view, inst) && (!pure || !inst_flags_zero(&view, inst)) {
                     continue;
                 }
                 // Step 2 already hoisted expensive 3-4-chunk 64-bit `IconstWide` constants out of
@@ -508,8 +508,7 @@ pub fn hoist_loop_invariants<A: Allocator + Copy>(
                     continue;
                 }
                 let mut all_ok = true;
-                // "Are all operands invariant": `LoopPass::Licm.is_pure` admits no terminator, so
-                // `inst` has no edge args.
+                // Check every operand, including the full argument list of calls and intrinsics.
                 for_each_operand_use(&view, inst, |v| {
                     let vi = u32_ix(v);
                     let def_b = get_u32(&inst_block, vi).unwrap_or(NONE);
@@ -600,6 +599,54 @@ mod tests {
         verify,
     };
 
+    #[test]
+    fn licm_hoists_only_invariant_pure_intrinsics() {
+        let mut b = Builder::<TestHeap, Full>::new_in(64, TestHeap);
+        let word = Param::of(Ty::I64);
+        let sig = b.sig(Conv::C, Variadic::No, &[word, word], &[word]);
+        b.set_signature(sig);
+        let crc = b.intrinsic("llvm.x86.sse42.crc32.64.64", sig);
+        let timer_sig = b.sig(Conv::C, Variadic::No, &[], &[word]);
+        let timer = b.intrinsic("llvm.x86.rdtsc", timer_sig);
+        let entry = b.create_block(BlockKind::Normal);
+        let header = b.create_block(BlockKind::Normal);
+        let exit = b.create_block(BlockKind::Normal);
+
+        b.begin(entry);
+        let seed = b.param(Ty::I64);
+        let limit = b.param(Ty::I64);
+        let zero = b.iconst(Ty::I64, 0);
+        let one = b.iconst(Ty::I64, 1);
+        b.jump((header, &[zero]));
+
+        b.begin(header);
+        let i = b.param(Ty::I64);
+        let fixed = b.target_intrinsic(crc, &[seed, limit]);
+        let varying = b.target_intrinsic(crc, &[fixed, i]);
+        let ticks = b.target_intrinsic(timer, &[]);
+        let result = b.binary(Op::Xor, Flags::NONE, varying, ticks);
+        let next = b.binary(Op::Add, Flags::NONE, i, one);
+        let again = b.icmp(IntCond::Ult, next, limit);
+        b.br(Flags::NONE, again, (header, &[next]), (exit, &[result]));
+
+        b.begin(exit);
+        let out = b.param(Ty::I64);
+        b.ret(&[out]);
+        let func = b.finish_checked().expect("intrinsic loop");
+        let (hoisted, count) = hoist_loop_invariants(func.view(), TestHeap).expect("LICM");
+        let view = hoisted.view();
+        verify::verify_in(view, TestHeap).expect("valid hoisted loop");
+        assert_eq!(count, 1);
+        let occurrences = |block, id| {
+            view.block(block)
+                .filter(|&inst| view.op(inst) == Op::TargetIntrinsic && view.operands(inst).intrinsic() == id)
+                .count()
+        };
+        assert_eq!(occurrences(entry, crc), 1);
+        assert_eq!(occurrences(header, crc), 1);
+        assert_eq!(occurrences(header, timer), 1);
+    }
+
     #[test]
     fn licm_hoists_uitofp_out_of_loop() {
         let alloc = TestHeap;
```

**File**: `crates/blaze-lir/src/simplify/memssa.rs` (modified, +201/-69)
```diff
@@ -266,7 +266,19 @@ fn access_bytes(ty: Ty, ptr_bits: u32) -> Option<i64> {
 }
 
 #[inline]
-fn scalar_int_bytes(ty: Ty) -> Option<i64> {
+fn piece_int_ty(ty: Ty) -> Ty {
+    if ty == Ty::F32 {
+        Ty::I32
+    } else if ty == Ty::F64 {
+        Ty::I64
+    } else {
+        ty
+    }
+}
+
+#[inline]
+fn scalar_piece_bytes(ty: Ty) -> Option<i64> {
+    let ty = piece_int_ty(ty);
     if ty == Ty::I8 {
         Some(1)
     } else if ty == Ty::I16 {
@@ -422,7 +434,11 @@ fn param_speculatively_loadable(
 }
 
 #[inline]
-fn op_may_trap_or_diverge(op: Op) -> bool {
+fn op_may_trap_or_diverge(view: &View<'_>, inst: usize) -> bool {
+    let op = view.op(inst);
+    if op == Op::TargetIntrinsic {
+        return !view.is_pure_target_intrinsic(inst);
+    }
     matches!(
         op,
         Op::Udiv
@@ -437,7 +453,6 @@ fn op_may_trap_or_diverge(op: Op) -> bool {
             | Op::TailCallIndirect
             | Op::Asm
             | Op::AsmBr
-            | Op::TargetIntrinsic
             | Op::Suspend
             | Op::Trap
             | Op::Unreachable
@@ -1362,14 +1377,14 @@ enum LoadRewrite {
     ForwardVal(u32),
     /// Replace `Load` with uniform constant integer `value` of type `ty` (`Iconst` / `IconstWide`).
     ConstInt { ty: Ty, value: u128 },
-    /// Little-endian narrow scalar-int load extracted from an enclosing wider scalar-int store.
+    /// Extract scalar bits from a covering store, including equal-width reinterpretations.
     NarrowFromWide {
         store_val: u32,
         store_ty: Ty,
         load_ty: Ty,
         shift_bits: u32,
     },
-    /// Little-endian wide scalar-int load assembled from disjoint covering narrower stores.
+    /// Little-endian scalar load assembled from disjoint covering narrower stores.
     WideFromPieces {
         load_ty: Ty,
         pieces: [Piece; 8],
@@ -1469,24 +1484,23 @@ fn piece_byte_mask(byte_off: u8, byte_width: u8) -> Option<u8> {
 }
 
 #[inline]
-fn rewrite_inst_count(rw: LoadRewrite) -> usize {
+fn rewrite_inst_count(view: &View<'_>, rw: LoadRewrite) -> usize {
     match rw {
         LoadRewrite::ForwardVal(_) => 0,
         LoadRewrite::Keep | LoadRewrite::ConstInt { .. } => 1,
-        LoadRewrite::NarrowFromWide { shift_bits, .. } => {
-            if shift_bits == 0 {
-                1
-            } else {
-                3
-            }
+        LoadRewrite::NarrowFromWide { store_ty, load_ty, shift_bits, .. } => {
+            usize::from(store_ty.is_float())
+                + 2 * usize::from(shift_bits != 0)
+                + usize::from(piece_int_ty(store_ty) != piece_int_ty(load_ty))
+                + usize::from(load_ty.is_float())
         }
-        LoadRewrite::WideFromPieces { count, .. } => {
+        LoadRewrite::WideFromPieces { load_ty, pieces, count } => {
             let k = usize::from(count);
-            if k <= 1 {
-                1
-            } else {
-                1usize.saturating_add(4usize.saturating_mul(k.saturating_sub(1)))
-            }
+            let casts = pieces.iter().take(k)
+                .filter(|p| Ty(at_u16(view.tys, to_idx(p.val))).is_float())
+                .count();
+            // One initial zext, then zext + shift constant + shl + or for each later piece.
+            1 + 4 * k.saturating_sub(1) + casts + usize::from(load_ty.is_float())
         }
     }
 }
@@ -1750,7 +1764,7 @@ struct LoopModSummary {
     /// `TailCallIndirect`) executes in the loop. Under Tree Borrows (PLDI '25), protected
     /// non-escaping `NOALIAS` parameters survive opaque calls.
     opaque_call: bool,
-    /// `true` if a hard opaque memory barrier (`Atomic*`, `Fence`, `Asm`, `TargetIntrinsic`,
+    /// `true` if a hard opaque memory barrier (`Atomic*`, `Fence`, `Asm`, impure `TargetIntrinsic`,
     /// `MaskedStore`, `Scatter`, `Suspend`, or volatile write) executes in the loop.
     hard_opaque_heap: bool,
 }
@@ -1861,6 +1875,7 @@ fn scan_loop_modifications<A: Allocator + Copy>(
                     summary.mod_heap = true;
                     summary.opaque_call = true;
                 }
+                Op::TargetIntrinsic if view.is_pure_target_intrinsic(inst) => {}
                 Op::AtomicLoad
                 | Op::AtomicStore
                 | Op::AtomicRmw
@@ -2601,44 +2616,50 @@ fn forward_loads_memssa<A: Allocator + Copy>(
                     // `WideFromPieces` forwarding on proven non-escaping stack slots.
                     // Blaze LIR targets (aarch64, x86-64, wasm32/64) are little-endian.
                     let mut subword_matched = false;
-                    if matches!(partition, Partition::NonEscapingSlot(_))
-                        && let Some(load_bytes) = scalar_int_bytes(load_ty)
+                    if let Some(load_bytes) = scalar_piece_bytes(load_ty)
+                        .filter(|_| matches!(partition, Partition::NonEscapingSlot(_)))
                     {
-                        // Case 2a: Narrow scalar-int load completely inside a
```

**File**: `crates/blaze-lir/src/simplify/unroll.rs` (modified, +54/-19)
```diff
@@ -86,6 +86,17 @@ impl ScalarReduction {
     fn is_single_acc(self) -> bool {
         matches!(self.kind, RedKind::StrictFadd | RedKind::Serial)
     }
+
+    /// The unrolled loop and its reduction block receive the same accumulator layout.
+    fn emit_params<A: Allocator>(self, func: &mut Func<A>) -> [u32; UNROLL_FACTOR] {
+        let mut lanes = [push_raw_inst(func, Op::Param, Flags::NONE, self.ty, 0); UNROLL_FACTOR];
+        if !self.is_single_acc() {
+            for lane in lanes.iter_mut().skip(1) {
+                *lane = push_raw_inst(func, Op::Param, Flags::NONE, self.ty, 0);
+            }
+        }
+        lanes
+    }
 }
 
 #[derive(Clone, Copy)]
@@ -949,20 +960,9 @@ pub fn unroll_scalar_loops<A: Allocator + Copy>(
             } else {
                 push_raw_inst(&mut func, Op::Param, Flags::NONE, plan.iv_ty, 0)
             };
-            let mut acc_params = blaze_own::LinearGuard::new(
-                with alloc = wave_alloc { blaze_own::cap::Vec::with_capacity(plan.reductions.len()) },
-                move |v: blaze_own::cap::Vec<[u32; UNROLL_FACTOR]>| with alloc = wave_alloc { v.free() },
-            );
+            let mut acc_params = Vec::with_capacity_in(plan.reductions.len(), alloc);
             for red in &plan.reductions {
-                let a0 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
-                if red.is_single_acc() {
-                    with alloc = wave_alloc { acc_params.push([a0, a0, a0, a0]) };
-                } else {
-                    let a1 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
-                    let a2 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
-                    let a3 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
-                    with alloc = wave_alloc { acc_params.push([a0, a1, a2, a3]) };
-                }
+                acc_params.push(red.emit_params(&mut func));
             }
 
             let mut u_next_accs = blaze_own::LinearGuard::new(
@@ -1243,15 +1243,14 @@ pub fn unroll_scalar_loops<A: Allocator + Copy>(
                 with alloc = wave_alloc { blaze_own::cap::Vec::with_capacity(plan.reductions.len()) },
                 move |v: blaze_own::cap::Vec<u32>| with alloc = wave_alloc { v.free() },
             );
-            for red in &plan.reductions {
+            // Reuse the loop's lane table. Every Param must precede the first combine.
+            for (red, row) in plan.reductions.iter().zip(acc_params.iter_mut()) {
+                *row = red.emit_params(&mut func);
+            }
+            for (red, &[d0, d1, d2, d3]) in plan.reductions.iter().zip(acc_params.iter()) {
                 if red.is_single_acc() {
-                    let d0 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
                     with alloc = wave_alloc { reduced_vals.push(d0) };
                 } else {
-                    let d0 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
-                    let d1 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
-                    let d2 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
-                    let d3 = push_raw_inst(&mut func, Op::Param, Flags::NONE, red.ty, 0);
                     let c01 = push_bin(&mut func, red.op, Flags::NONE, red.ty, d0, d1);
                     let c23 = push_bin(&mut func, red.op, Flags::NONE, red.ty, d2, d3);
                     with alloc = wave_alloc { reduced_vals.push(push_bin(&mut func, red.op, Flags::NONE, red.ty, c01, c23)) };
@@ -2249,6 +2248,42 @@ mod tests {
         func::{Conv, SlotKind},
     };
 
+    #[test]
+    fn scalar_unroll_emits_all_reduction_params_before_combining_lanes() {
+        let mut b = Builder::<TestHeap, Full>::new_in(64, TestHeap);
+        let sig = b.sig(Conv::C, Variadic::No, &[Param::of(Ty::I64)], &[Param::of(Ty::I64)]);
+        b.set_signature(sig);
+        let [entry, body, exit] = [(); 3].map(|_| b.create_block(BlockKind::Normal));
+        b.begin(entry);
+        let n = b.param(Ty::I64);
+        let zero = b.iconst(Ty::I64, 0);
+        let one = b.iconst(Ty::I64, 1);
+        b.jump((body, &[zero, zero, one]));
+        b.begin(body);
+        let i = b.param(Ty::I64);
+        let sum = b.param(Ty::I64);
+        let bits = b.param(Ty::I64);
+        let square = b.binary(Op::Mul, Flags::NONE, i, i);
+        let sum_next = b.binary(Op::Add, Flags::NONE, sum, square);
+        let bits_next = b.binary(Op::Xor, Flags::NONE, bits, i);
+        let next = b.binary(Op::Add, Flags::NONE, i, one);
+        let keep = b.icmp(IntCond::Ult, next, n);
+        b.br(Flags::NONE, keep, (body, &[next, sum_next, bits_next]), (exit, &[sum_next, bits_next]));
+        b.begin(exit);
+        let total = b.param(Ty::I64);
+        let mask = b.param(Ty::I64);
+        let result = b.binary(Op::Sub, Flags::NONE, total, mask);
+        b.ret(&[result]);
+        let func = 
```

**File**: `crates/blaze-mem/src/host.rs` (modified, +111/-25)
```diff
@@ -1,16 +1,12 @@
 //! What the host's memory offers, as one plain value: the process's huge-page choice
-//! (`BLAZE_HUGE_PAGES`) and the three Linux settings blaze-mem used to read itself (the
-//! overcommit mode, the transparent huge page setting and the 2 MiB hugetlb pool's size).
+//! (`BLAZE_HUGE_PAGES`) and Linux's overcommit mode, transparent huge page policy and
+//! 2 MiB hugetlb pool size.
 //!
-//! blaze-mem sits below the effect layer, so it reads none of them: blaze-core reads them once
-//! at boot (the variable from the environment it is given, the files through its `Dir`), parses
-//! the TEXT with the functions here, and passes the [`HostMemory`] in
-//! ([`huge::chosen_in`](crate::huge::chosen_in) at the program's start; every later
-//! [`Region::reserve_huge`](crate::Region::reserve_huge) takes the choice made then). Until
-//! every caller does, the old entry points ([`huge::chosen`](crate::huge::chosen)) read them
-//! themselves and call the new ones.
-//!
-//! No `std` here: plain values and text parsers only.
+//! A caller with both THP settings can use [`ThpSetting::from_settings`] at boot
+//! and pass [`HostMemory`] to [`huge::chosen_in`](crate::huge::chosen_in).
+//! [`huge::chosen`](crate::huge::chosen) reads `enabled` through the OS layer and
+//! picks up `defrag` in [`ThpSetting::parse`]. Each later
+//! [`Region::reserve_huge`](crate::Region::reserve_huge) takes the choice made then.
 
 /// Which pages a region that asks for huge pages is made of, as the process chose it
 /// (`BLAZE_HUGE_PAGES`; huge.rs's table says what each costs).
@@ -77,35 +73,79 @@ impl Overcommit {
     }
 }
 
-/// Linux's transparent huge page setting (`/sys/kernel/mm/transparent_hugepage/enabled`).
+/// Linux's transparent huge page policy for advised mappings.
 #[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
 pub enum ThpSetting {
-    /// `[always]`.
+    /// `[always]` with no direct compaction on advised faults.
     Always,
-    /// `[madvise]`: huge pages where a region is advised `MADV_HUGEPAGE`, as ours are.
+    /// `[madvise]` with no direct compaction on advised faults.
     Madvise,
     /// `[never]`.
     Never,
+    /// Enabled, but the defrag policy may stall faults for synchronous compaction.
+    DefragBlocked,
     /// No setting: not Linux, a kernel without transparent huge pages, or a file not read.
     Missing,
 }
 
+/// A sysfs mode list marks exactly one complete token with brackets.
+fn active_mode(text: &str) -> Option<&str> {
+    let mut active = None;
+    for token in text.split_ascii_whitespace() {
+        if token.contains('[') || token.contains(']') {
+            let mode = token.strip_prefix('[')?.strip_suffix(']')?;
+            if active.is_some() || mode.is_empty() || mode.contains('[') || mode.contains(']') {
+                return None;
+            }
+            active = Some(mode);
+        }
+    }
+    active
+}
+
+#[cfg(target_os = "linux")]
+fn read_defrag(buffer: &mut [u8]) -> Option<&str> {
+    use blaze_sys::posix::io::{OpenFlags, open, read};
+
+    let path = blaze_sys::Path::new(c"/sys/kernel/mm/transparent_hugepage/defrag");
+    let file = open(path, OpenFlags::READ | OpenFlags::CLOSE_ON_EXEC, 0).ok()?;
+    let len = read(file.fd(), buffer).ok()?;
+    if len == buffer.len() {
+        return None;
+    }
+    core::str::from_utf8(&buffer[..len]).ok()
+}
+
 impl ThpSetting {
-    /// The setting the file's `text` marks with brackets (`always [madvise] never`); `None`
-    /// when it marks none of the three.
+    /// Capture the host policy when the OS reader supplies `transparent_hugepage/enabled`.
     pub fn parse(text: &str) -> Option<ThpSetting> {
-        if text.contains("[never]") {
-            Some(ThpSetting::Never)
-        } else if text.contains("[madvise]") {
-            Some(ThpSetting::Madvise)
-        } else if text.contains("[always]") {
-            Some(ThpSetting::Always)
+        #[cfg(target_os = "linux")]
+        {
+            Self::from_settings(text, read_defrag(&mut [0; 128]))
+        }
+        #[cfg(not(target_os = "linux"))]
+        {
+            Self::from_settings(text, None)
+        }
+    }
+
+    /// Decide from the two sysfs files. Even `defer+madvise` compacts synchronously
+    /// for advised mappings. An unreadable or unfamiliar policy cannot rule out a stall.
+    pub fn from_settings(enabled: &str, defrag: Option<&str>) -> Option<ThpSetting> {
+        let setting = match active_mode(enabled)? {
+            "always" => Self::Always,
+            "madvise" => Self::Madvise,
+            "never" => return Some(Self::Never),
+            _ => return None,
+        };
+        if matches!(defrag.and_then(active_mode), Some("never" | "defer")) {
+            Some(setting)
         } else {
-            None
+            Some(Self::DefragBlocked)
         }
     }
 
-    /// Whether Linux makes transparent huge pages for a region advised `MADV_HUGEPAGE`.
+    /// Whether Linux offers THP w
```

---

### Incident Patch 2: `3d083b33` (2026-12-16)
**Commit Message**: fix(cli,typeck): pin toolchain pointer targets across GC, heal broken warm-toolchain roots, and fix FactCache dyn_compat supertrait read replay (#3785)

**File**: `crates/blaze-cli/src/engine_check.rs` (modified, +40/-3)
```diff
@@ -904,10 +904,47 @@ pub(crate) fn warm_toolchain(
         let Edge { root, opts, mut shown, err, frame, lazy_sdk, unsafe_policy, .. } = edge;
         configure_warm_toolchain_shown(&mut shown);
         let mut check_opts = opts();
-        check_opts.fresh = fresh;
-        let checked = check_live(cx, fs, host, rng, Some(args), net, root, check_opts, unsafe_policy, &mut shown, phases, out, err, None, Some(&lazy_sdk), None, None, crate::store::StoreTeardown::Drop)?;
+        let toolchain = check_opts.toolchain;
+        let place = check_opts.place;
+        let opened = crate::store::open_for_command(
+            cx, fs, host, rng, place.home_root(), place.max_store_bytes, root, place.checkout, phases.clock(), err, heap,
+        )?;
+        phases.mark_cx(cx, "store open", frame);
+        // A certified probe only renews the toolchain lease. Even --fresh must
+        // repair a broken index before the save unions it with newly made keys.
+        let rebuild = match crate::sysroot_stream::prepare_warm_toolchain(&opened.lent, toolchain, target, cx, err, heap) {
+            Ok(rebuild) => rebuild,
+            Err(error) => {
+                drop(opened.lent);
+                opened.home.release_session_lease(cx);
+                return Err(error);
+            }
+        };
+        check_opts.fresh = fresh || rebuild;
+        let mut reused = Some(opened);
+        let checked = match check_live(
+            cx, fs, host, rng, Some(args), net, root, check_opts, unsafe_policy, &mut shown, phases, out, err,
+            None, Some(&lazy_sdk), None, Some(&mut reused), crate::store::StoreTeardown::Drop,
+        ) {
+            Ok(checked) => checked,
+            Err(error) => {
+                if let Some(opened) = reused {
+                    drop(opened.lent);
+                    opened.home.release_session_lease(cx);
+                }
+                return Err(error);
+            }
+        };
+        let opened = reused.ok_or(CliError::Text { what: "warm-toolchain check did not return its committed store" })?;
+        let verified = if checked.status == Status::OK {
+            crate::sysroot_stream::verify_warm_toolchain(&opened.lent, toolchain, target, heap)
+        } else {
+            Ok(())
+        };
+        crate::store::after_answer_printed(cx, opened.lent, &opened.home, false, phases.clock(), err)?;
+        verified?;
         crate::check_cancelled()?;
-        let tc_hex = blaze_toolchain::PINNED.hex();
+        let tc_hex = toolchain.hex();
         let line = format_warm_toolchain_line(
             &tc_hex.as_str()[..16],
             target.as_str(),
```

**File**: `crates/blaze-cli/src/gc.rs` (modified, +7/-0)
```diff
@@ -666,6 +666,7 @@ pub(crate) fn run_with_probe(
         }
         let mut retries = 0;
         let mut totals = Sliced::default();
+        let mut register_targets = true;
         // Open the store ONCE: on a compaction conflict (`slice.aborted`), `Plain` refreshes its
         // manifest in-place and maps only delta segments from the concurrent writer so all
         // existing segment `mmap`s and `ReachCache` survive across conflict retries.
@@ -689,6 +690,11 @@ pub(crate) fn run_with_probe(
         while summary.slices < GC_SLICES_MOST {
             crate::check_cancelled()?;
             refresh_sessions();
+            if register_targets {
+                crate::store::roots::register_toolchain_targets(&lent)
+                    .map_err(|why| CliError::Store(StoreFailure::Root(why)))?;
+                register_targets = false;
+            }
             let par = crate::store::CxPar::new(cx);
             let ran = if opts.background {
                 lent.compact_par(1, &par)
@@ -702,6 +708,7 @@ pub(crate) fn run_with_probe(
                     break;
                 }
                 retries += 1;
+                register_targets = true;
                 // `Plain` already adopted the newer manifest and mapped delta segments in-place;
                 // re-probe any newly discovered same-boot leases and retry compaction directly.
                 let _ = lent.reclaim_dead_leases(pid_check);
```

**File**: `crates/blaze-cli/src/store/roots.rs` (modified, +194/-14)
```diff
@@ -344,8 +344,9 @@ pub(crate) fn collect_code_keys_with_targets<D: Driver, A: core::alloc::Allocato
         out.push(key);
         match lent.pointed(ReservedTag::Code.tag(), &key) {
             Ok(Some(target)) => out.push(target),
-            // Direct content key (`ReservedTag::Code`) or already-evicted entry: no target to add.
-            Err(LentError::PointerTag { .. } | LentError::TargetGone { .. }) | Ok(None) => {}
+            // Direct records have no edge. A pointer whose target is gone must fail publication.
+            Err(LentError::PointerTag { key: direct }) if direct == key => {}
+            Ok(None) => {}
             Err(why) => return Err(why),
         }
     }
@@ -407,6 +408,107 @@ pub(crate) const TOOLCHAIN_LIFE_NS: u64 = 2 * ROOT_LIFE_NS;
 /// that makes toolchain code adds one, so the root stays one record of at most this many keys.
 pub(crate) const TOOLCHAIN_INDEXES_FOLD: usize = 64;
 
+/// One decoder for the root and its indexes. Missing records are distinct
+/// from malformed records so only the former can trigger a rebuild.
+pub(crate) fn toolchain_keys<D: Driver>(
+    lent: &Lent<D, StoreAlloc>,
+    root: RootName,
+    key: CasKey,
+    reach: TagReach,
+) -> Result<Option<&[[u8; 32]]>, RootError> {
+    let class = Toolchain::WHAT;
+    let Some(record) = lent.get(&key).map_err(|why| RootError::Store { class, root, why })? else {
+        return Ok(None);
+    };
+    let (keys, tail) = record.bytes.as_chunks::<32>();
+    if reach_of(record.tag) != reach || !tail.is_empty() {
+        return Err(RootError::NotIndexed { class, root, key, tag: record.tag });
+    }
+    Ok(Some(keys))
+}
+
+/// Only pointers require a newest-first probe. Ordinary leaves use the
+/// indexed lookup, including for records outside the local namespace.
+fn toolchain_target<D: Driver>(
+    lent: &Lent<D, StoreAlloc>,
+    root: RootName,
+    key: CasKey,
+) -> Result<Option<CasKey>, RootError> {
+    let class = Toolchain::WHAT;
+    let missing = RootError::MissingIndexRecord { class, root, key };
+    match lent.tag_of(&key) {
+        Ok(Some(_)) => Ok(None),
+        Ok(None) => Err(missing),
+        Err(LentError::PointerTag { .. }) => lent.pointed(ReservedTag::Code.tag(), &key)
+            .map_err(|why| RootError::Store { class, root, why })?
+            .map(Some).ok_or(missing),
+        Err(why) => Err(RootError::Store { class, root, why }),
+    }
+}
+
+/// A pointer is mutable across roots. Register its current target with every
+/// live toolchain that names it before GC can evict the writer's own root.
+/// Use the sorted index slices in place, retaining only the missing targets.
+/// Already-missing leaves or dangling pointers from pre-fix roots are skipped
+/// here so GC still preserves every remaining live target; `warm-toolchain` and
+/// `sysroot` detect and repair broken roots loudly.
+pub(crate) fn register_toolchain_targets<D: Driver>(lent: &Lent<D, StoreAlloc>) -> Result<(), RootError> {
+    for (name, base, expires) in lent.roots_expiring() {
+        let Some(id) = name.strip_prefix("tool.") else { continue };
+        let Ok(id) = blaze_hex::decode_lower_array::<32>(id.as_bytes()) else { continue };
+        let root = RootName::toolchain(ToolchainId(id));
+        if expires <= lent.wall_ns() {
+            continue;
+        }
+        let store = |why| RootError::Store { class: Toolchain::WHAT, root, why };
+        let Some(root_indexes) = toolchain_keys(lent, root, base, TagReach::Indexes)? else {
+            continue;
+        };
+        let mut indexes = std::vec::Vec::new_in(*lent.alloc());
+        let mut lists = std::vec::Vec::new_in(*lent.alloc());
+        for &raw in root_indexes {
+            let index = CasKey(blaze_ids::ContentId(raw));
+            indexes.push(index);
+            let Some(keys) = toolchain_keys(lent, root, index, TagReach::IndexKeys)? else {
+                continue;
+            };
+            lists.push(keys);
+        }
+        let mut targets = std::vec::Vec::new_in(*lent.alloc());
+        for list in &lists {
+            for &raw in *list {
+                let key = CasKey(blaze_ids::ContentId(raw));
+                let target = match toolchain_target(lent, root, key) {
+                    Ok(Some(target)) => target,
+                    Ok(None) => continue,
+                    Err(RootError::MissingIndexRecord { .. })
+                    | Err(RootError::Store { why: LentError::TargetGone { .. }, .. }) => continue,
+                    Err(why) => return Err(why),
+                };
+                if !lists.iter().any(|keys| keys.binary_search(&target.0.0).is_ok()) {
+                    targets.push(target);
+                }
+            }
+        }
+        targets.sort_unstable();
+        targets.dedup();
+        let life = expires.saturating_sub(lent.wall_ns());
+        if !targets.is_empty() && life > 0 {
+            let mut added = std::vec::Vec::new_in(*lent.alloc());
+           
```

**File**: `crates/blaze-cli/src/sysroot_stream.rs` (modified, +175/-97)
```diff
@@ -30,7 +30,7 @@ use blaze_core::chan;
 use blaze_ids::ContentId;
 use blaze_ids::extent::ExtentId;
 use blaze_keyed::exec::RecordRef;
-use blaze_keyed::kind::{ReservedTag, Tag, TagReach, reach_of};
+use blaze_keyed::kind::{ReservedTag, Tag, TagReach};
 use blaze_keyed::store::StoreError;
 use blaze_own::{Alloc, Heap, SharedAlloc, Vec as OwnVec};
 use blaze_remote::store_bundle::{
@@ -61,7 +61,7 @@ use crate::CliError;
 use crate::engine_check::global;
 use crate::graph::TargetTriple;
 use crate::store::plain_place::StoreAlloc;
-use crate::store::roots::{RootError, RootName, keep_toolchain};
+use crate::store::roots::{RootError, RootName, keep_toolchain, toolchain_keys};
 use crate::store::{HomeRoot, open_for_command};
 
 /// Default public R2 base URL serving `sysroot/<pin>/sysroot-<target>.bzex01` bundles.
@@ -167,7 +167,6 @@ pub enum SysrootError {
     EmptyBundle,
     WalkStore { root: RootName, why: LentError },
     WalkMissing { root: RootName, key: CasKey },
-    WalkNotIndexed { root: RootName, key: CasKey },
     GlobalShard(&'static str),
     RemoteShard(blaze_fetch::shard_cas::RemoteShardError),
     ReadExtent(blaze_cas::plain::ExtentError),
@@ -212,12 +211,6 @@ impl fmt::Display for SysrootError {
                 root.as_str(),
                 blaze_hex::Hex(&key.0.0)
             ),
-            Self::WalkNotIndexed { root, key } => write!(
-                f,
-                "sysroot root `{}` points at non-index record {}",
-                root.as_str(),
-                blaze_hex::Hex(&key.0.0)
-            ),
             Self::GlobalShard(what) => write!(f, "sysroot global shard: {what}"),
             Self::RemoteShard(why) => write!(f, "signed shard CAS: {why:?}"),
             Self::ReadExtent(why) => write!(f, "reading sysroot shard extent: {why}"),
@@ -443,11 +436,15 @@ fn local_segment_cached_keys<D: Driver>(
         .ok_or(SysrootError::GlobalShard("malformed segment receipt"))?;
     for key in &cas_keys {
         if lent.tag_of(key).map_err(read_error)?.is_none() {
-            return Err(SysrootError::WalkMissing { root, key: *key });
+            return Ok(None);
         }
     }
     for (ptr_key, tgt_key) in &pointers {
-        let pointed = lent.pointed(ReservedTag::Code.tag(), ptr_key).map_err(read_error)?;
+        let pointed = match lent.pointed(ReservedTag::Code.tag(), ptr_key) {
+            Ok(pointed) => pointed,
+            Err(LentError::TargetGone { .. }) => return Ok(None),
+            Err(why) => return Err(read_error(why)),
+        };
         // A subsequent install can legitimately retarget a mutable code pointer.
         if pointed != Some(*tgt_key) {
             return Ok(None);
@@ -816,6 +813,129 @@ pub(crate) struct FetchReport {
     pub segments_cached: u32,
 }
 
+/// Pack and warm must agree on the whole graph. A pointer's newest target
+/// can differ from the code key originally filed beside it in the index.
+fn walk_toolchain<'a, D: Driver>(
+    lent: &'a Lent<D, StoreAlloc>,
+    toolchain: ToolchainId,
+    target: TargetTriple,
+    mut missing: impl FnMut(SysrootError) -> Result<(), SysrootError>,
+    mut visit: impl FnMut(CasKey, CasKey, blaze_cas::plain::Lend<'a>) -> Result<(), SysrootError>,
+) -> Result<(), SysrootError> {
+    let root = RootName::toolchain(toolchain);
+    let Some(at) = lent.root_named(root.as_str()) else {
+        return Err(SysrootError::NoToolchainRecords { root, target: target.as_str() });
+    };
+    let Some(indexes) = toolchain_keys(lent, root, at, TagReach::Indexes).map_err(SysrootError::StoreRoot)? else {
+        return missing(SysrootError::WalkMissing { root, key: at });
+    };
+    if indexes.is_empty() {
+        return Err(SysrootError::NoToolchainRecords { root, target: target.as_str() });
+    }
+    for &raw in indexes {
+        let index = CasKey(ContentId(raw));
+        let Some(keys) = toolchain_keys(lent, root, index, TagReach::IndexKeys).map_err(SysrootError::StoreRoot)? else {
+            missing(SysrootError::WalkMissing { root, key: index })?;
+            continue;
+        };
+        for &raw in keys {
+            let key = CasKey(ContentId(raw));
+            let store = |why| SysrootError::WalkStore { root, why };
+            let (resolved, record) = match lent.get(&key) {
+                Ok(Some(record)) => (key, record),
+                Ok(None) => {
+                    missing(SysrootError::WalkMissing { root, key })?;
+                    continue;
+                }
+                Err(LentError::PointerTag { .. }) => {
+                    let code = match lent.pointed(ReservedTag::Code.tag(), &key) {
+                        Ok(Some(code)) => code,
+                        Ok(None) => {
+                            missing(SysrootError::WalkMissing { root, key })?;
+                            continue;
+                        }
+                        Err(why @ LentError::TargetGone { .. }) => {
+                            missing(store(why))?;
+   
```

**File**: `crates/blaze-typeck/src/dyn_compat.rs` (modified, +25/-2)
```diff
@@ -321,14 +321,34 @@ pub enum Verdict {
 /// [`MAX_SUPERTRAITS`] traits (a supertrait is a `PClause::Trait` on `Param(0)`); a supertrait
 /// that is the `Sized` lang item is [`DynRule::SizedSupertrait`].
 pub(crate) fn verdict<W: World>(reads: &mut Reads<'_, '_, W>, trait_: ItemKey) -> Result<Verdict, Stop> {
-    verdict_planted(reads, trait_, NoPlant)
+    verdict_planted_recording(reads, trait_, NoPlant, |_| {})
+}
+
+/// [`verdict`] reporting every `TraitDef` key read during the BFS walk so callers caching
+/// the verdict (such as `FactCache::fill_trait`) replay the exact read set without duplicating
+/// the traversal or drifting on early exits.
+pub(crate) fn verdict_recording<W: World>(
+    reads: &mut Reads<'_, '_, W>,
+    trait_: ItemKey,
+    on_trait_read: impl FnMut(ItemKey),
+) -> Result<Verdict, Stop> {
+    verdict_planted_recording(reads, trait_, NoPlant, on_trait_read)
 }
 
 /// [`verdict`] with its plant taken through the seam (the machine's `Plant::DynAllCompatible`).
 pub(crate) fn verdict_planted<W: World>(
     reads: &mut Reads<'_, '_, W>,
     trait_: ItemKey,
     plant: impl Planted<DynPlant>,
+) -> Result<Verdict, Stop> {
+    verdict_planted_recording(reads, trait_, plant, |_| {})
+}
+
+fn verdict_planted_recording<W: World>(
+    reads: &mut Reads<'_, '_, W>,
+    trait_: ItemKey,
+    plant: impl Planted<DynPlant>,
+    mut on_trait_read: impl FnMut(ItemKey),
 ) -> Result<Verdict, Stop> {
     let alloc = reads.alloc();
     const { assert!(MAX_SUPERTRAITS <= 64); }
@@ -342,6 +362,7 @@ pub(crate) fn verdict_planted<W: World>(
         let Some(def) = reads.trait_def(t)? else {
             return Err(CheckError::Malformed(Malformed::NoRecord(Question::TraitDef(t))).into());
         };
+        on_trait_read(t);
         // `dyn Sized`: the trait is its own supertrait (rustc's `trait_has_sized_self` walks the
         // elaborated bounds, the trait's own `Self: Sized` first).
         if def.lang == Some(LangItem::Sized) {
@@ -358,7 +379,9 @@ pub(crate) fn verdict_planted<W: World>(
             if names_self(def.types, rest, alloc)? {
                 return Ok(Verdict::Gap { trait_, by: t, why: GapWhy::SelfInSupertraitArgs });
             }
-            if reads.trait_def(st)?.is_some_and(|d| d.lang == Some(LangItem::Sized)) {
+            let st_def = reads.trait_def(st)?;
+            on_trait_read(st);
+            if st_def.is_some_and(|d| d.lang == Some(LangItem::Sized)) {
                 sized = true;
                 continue;
             }
```

**File**: `crates/blaze-typeck/src/infer/facts.rs` (modified, +90/-51)
```diff
@@ -2334,7 +2334,17 @@ impl<'a> FactCache<'a> {
         // a gap the world could not decide. A gap is no "not": it sets `DYN_UNDECIDED`, and a
         // solver goal that needs the verdict stops naming the trait (blaze-solve builtin.rs
         // `dyn_compatible`, rule 3) instead of answering No for every `dyn Tr + Send: Send`.
-        let dyn_verdict = crate::dyn_compat::verdict(reads, k)?;
+        // Record every `TraitDef` read directly from `dyn_compat::verdict_recording` so cached
+        // replay can never drift from the verdict's BFS walk (for example, a trait with both
+        // `Sized` and `Copy` supertraits like `core::sync::atomic::AtomicPrimitive` reads both
+        // supertraits before returning `Not { member: None, rule: SizedSupertrait }`).
+        let mut dyn_reads: Vec<ItemKey, Alloc<'_>> = Vec::new_in(reads.alloc());
+        let record_dyn = self.reuse_mode;
+        let dyn_verdict = crate::dyn_compat::verdict_recording(reads, k, |tr| {
+            if record_dyn && tr != k && !dyn_reads.contains(&tr) {
+                dyn_reads.push(tr);
+            }
+        })?;
         // Only lang traits whose builtin proof descends through the
         // structural input. Never promote provisional trait information.
         if reads.structural_reads.is_some()
@@ -2353,56 +2363,8 @@ impl<'a> FactCache<'a> {
             crate::dyn_compat::Verdict::Not { .. } => {}
         }
         if self.reuse_mode && reusable {
-            // Replay-capture the exact supertrait `TraitDef` reads that `dyn_compat::verdict`
-            // performed in the same BFS order and stopping at the same `by` trait.
-            let mut list = [ItemKey(0); crate::dyn_compat::MAX_SUPERTRAITS];
-            list[0] = k;
-            let mut len = 1usize;
-            let mut at = 0usize;
-            while at < len {
-                let Some(&cur) = list.get(at) else {
-                    reusable = false;
-                    break;
-                };
-                at += 1;
-                if cur != k {
-                    self.push_read(reads, Question::TraitDef(cur), &mut reusable);
-                }
-                if matches!(dyn_verdict, crate::dyn_compat::Verdict::Not { by, member: None, .. } if by == cur) {
-                    break;
-                }
-                if let Some(def) = reads.trait_def(cur)? {
-                    for clause in def.supertraits {
-                        let PClause::Trait { trait_: st, args } = *clause else { continue };
-                        let Ok(list_args) = def.types.list(args) else {
-                            reusable = false;
-                            break;
-                        };
-                        let Some((&first, _)) = list_args.split_first() else { continue };
-                        if def.types.node(first).ok() != Some(PNode::Param(0)) {
-                            continue;
-                        }
-                        self.push_read(reads, Question::TraitDef(st), &mut reusable);
-                        if reads.trait_def(st)?.is_some_and(|d| d.lang == Some(LangItem::Sized)) {
-                            continue;
-                        }
-                        if list.get(..len).is_some_and(|s| s.contains(&st)) {
-                            continue;
-                        }
-                        if let Some(slot) = list.get_mut(len) {
-                            *slot = st;
-                            len += 1;
-                        } else {
-                            reusable = false;
-                            break;
-                        }
-                    }
-                } else {
-                    reusable = false;
-                }
-                if matches!(dyn_verdict, crate::dyn_compat::Verdict::Not { by, .. } if by == cur) {
-                    break;
-                }
+            for tr in dyn_reads {
+                self.push_read(reads, Question::TraitDef(tr), &mut reusable);
             }
         }
         let lang = match t.lang.and_then(solver_lang) {
@@ -3559,6 +3521,83 @@ mod fingerprint_tests {
         Ok(())
     }
 
+    /// Regression test for `ReadsDiffer { second_only: [TraitDef(core::marker::Copy)] }` on
+    /// `core::sync::atomic::AtomicPtr<T>::new`: `trait AtomicPrimitive: Sized + Copy` has
+    /// `Sized` as a supertrait, so `dyn_compat::verdict` returns `Verdict::Not { by, member: None,
+    /// rule: SizedSupertrait }` AFTER iterating all supertraits (reading both `Sized` and `Copy`).
+    /// A warm `FactCache` hit on `TraitDef(AtomicPrimitive)` must replay the exact same `TraitDef`
+    /// read set (including `TraitDef(Copy)`) as a fresh check.
+    #[test]
+    fn trait_reuse_replays_all_dyn_compat_supertrait_reads_past_sized() -> Result<(), super::Stop> {
+        use super::{LangItem, PClause, Reads, SDef, SQ};
+
+        let alloc = blaze_own::testing::heap().alloc();
+        let mut world = crate::fixture::Fx::new();
+      
```

---

### Incident Patch 3: `f27a5f9c` (2026-12-16)
**Commit Message**: fix(cli): clear remaining linear and must-handle error diagnostics in sysroot_stream (#3786)

**File**: `crates/blaze-cli/src/sysroot_stream.rs` (modified, +116/-85)
```diff
@@ -137,6 +137,9 @@ enum SysrootIgnore {
     CleanupPartFile,
     #[cfg(feature = "fetch")]
     ProgressLine,
+    #[cfg(feature = "fetch")]
+    SupersededStreamError,
+    RepairingRoot,
     CancelWakeup,
     #[cfg(unix)]
     SymlinkExists,
@@ -150,6 +153,9 @@ impl bstd::error::Why for SysrootIgnore {
             SysrootIgnore::CleanupPartFile => "best-effort removal of a temporary `.part` file after a write error",
             #[cfg(feature = "fetch")]
             SysrootIgnore::ProgressLine => "progress lines on stderr are informational and must not abort a verified fetch",
+            #[cfg(feature = "fetch")]
+            SysrootIgnore::SupersededStreamError => "superseded-stream-error: the signed shard failure takes precedence over the concurrent sysroot stream failure",
+            SysrootIgnore::RepairingRoot => "repairing-root: the missing toolchain edge triggers a rebuild of the root from intact pins",
             SysrootIgnore::CancelWakeup => "worker channel already closed after an earlier decode failure",
             #[cfg(unix)]
             SysrootIgnore::SymlinkExists => "v2/toolchain compatibility symlink already exists",
@@ -320,7 +326,7 @@ fn encode_segment_membership(
         .and_then(|n| n.checked_mul(32))
         .and_then(|n| n.checked_add(44))
         .filter(|&n| isize::try_from(n).is_ok())
-        .ok_or(SysrootError::GlobalShard("segment membership length overflow"))?;
+        .ok_or_else(|| SysrootError::GlobalShard("segment membership length overflow"))?;
     let mut buf = Vec::with_capacity(total_bytes);
     buf.extend_from_slice(&seg_digest.0);
     for count in [cas_keys.len(), pointers.len(), shelf_ids.len()] {
@@ -433,7 +439,7 @@ fn local_segment_cached_keys<D: Driver>(
         return Err(SysrootError::GlobalShard("wrong segment receipt tag"));
     }
     let (mut cas_keys, pointers, shelf_ids) = decode_segment_membership(seg_digest, rec.bytes)
-        .ok_or(SysrootError::GlobalShard("malformed segment receipt"))?;
+        .ok_or_else(|| SysrootError::GlobalShard("malformed segment receipt"))?;
     for key in &cas_keys {
         if lent.tag_of(key).map_err(read_error)?.is_none() {
             return Ok(None);
@@ -604,9 +610,10 @@ impl StdPaths {
             action: "locating bundled std shards", path: "current_exe".into(), why,
         })?;
         let mut paths = Self::new(home.as_deref(), &exe, triple, compiler)?;
-        paths.pins = std::env::var_os("BLAZE_SHARD_PUBLIC_KEYS")
-            .map(|keys| keys.into_string().map_err(|_| SysrootError::GlobalShard("invalid BLAZE_SHARD_PUBLIC_KEYS")))
-            .transpose()?;
+        paths.pins = match std::env::var_os("BLAZE_SHARD_PUBLIC_KEYS") {
+            Some(keys) => Some(keys.into_string().map_err(|_| SysrootError::GlobalShard("invalid BLAZE_SHARD_PUBLIC_KEYS"))?),
+            None => None,
+        };
         Ok(paths)
     }
 
@@ -663,7 +670,7 @@ impl StdPaths {
                 return Err(SysrootError::GlobalShard("oversized std shard signature"));
             }
             let keys = self.pins.as_deref()
-                .ok_or(SysrootError::GlobalShard("signed std requires BLAZE_SHARD_PUBLIC_KEYS"))?;
+                .ok_or_else(|| SysrootError::GlobalShard("signed std requires BLAZE_SHARD_PUBLIC_KEYS"))?;
             let expiry = &envelope[..8];
             let signature = envelope[8..72].try_into().expect("64 signature bytes");
             let mut valid = false;
@@ -719,7 +726,7 @@ impl StdPaths {
     }
 
     pub(crate) fn persist(&self, rows: &[(ContentId, ContentId, &[u8])]) -> Result<(), SysrootError> {
-        let path = self.local.as_deref().ok_or(SysrootError::GlobalShard("missing home for std shard"))?;
+        let path = self.local.as_deref().ok_or_else(|| SysrootError::GlobalShard("missing home for std shard"))?;
         if self.read(path, false)?.is_some() {
             return Ok(());
         }
@@ -773,8 +780,10 @@ fn std_publication_ignores_interrupted_writes_and_preserves_the_winner() {
     let mut corrupt = std::fs::read(path).unwrap();
     *corrupt.last_mut().unwrap() ^= 1;
     write_atomic_exclusive(path, &corrupt).unwrap();
-    assert!(paths.load().is_err());
-    assert!(paths.persist(&[(id, id, b"replacement")]).is_err());
+    let Err(error) = paths.load() else { panic!("loaded corrupt std shard") };
+    bstd::error::ignored(error, crate::Ignore::AssertedFailure);
+    let Err(error) = paths.persist(&[(id, id, b"replacement")]) else { panic!("replaced corrupt std shard") };
+    bstd::error::ignored(error, crate::Ignore::AssertedFailure);
     std::fs::remove_dir_all(dir).unwrap();
 }
 
@@ -885,26 +894,29 @@ pub(crate) fn prepare_warm_toolchain<D: Driver>(
     let fail = |why| CliError::Sysroot(blaze_own::Box::new_in(why, heap.alloc()));
     let root = RootName::toolchain(toolchain);
     let expected_base = lent.root_named(root.as_str());
-    let Err(why) = walk_toolchain(lent, toolchain, target, Err, |_, _, _| Ok(())) else {
-       
```

#### Recent Merged Pull Requests:
- **PR #3789** (2026-12-16): feat(pl,abi): checked #[blaze::covariant(...)] on ADTs and #[cold] enum variant SplitColdVariantAbi (@andrewgazelka)
- **PR #3788** (2026-12-16): perf(lir): packed i64/i128 SLP seeds, AVX2 widening sums, pointer-chain prefetch, and aegraph GVN/IDF fast paths (@andrewgazelka)
- **PR #3787** (2026-12-16): perf(emit): preserve hot GPRs across cold calls and lower AArch64 NEON widening/dot ops (@andrewgazelka)
- **PR #3786** (2026-12-16): fix(cli): clear remaining linear and must-handle error diagnostics in sysroot_stream (@andrewgazelka)
- **PR #3785** (2026-12-16): fix(cli,typeck): pin toolchain pointer targets across GC, heal broken warm-toolchain roots, and fix FactCache dyn_compat supertrait read replay (@andrewgazelka)
- **PR #3784** (2026-12-16): fix(daemon,ladder,cli): semantic blazed env digest, lower_made rule 20, and 4 CLI errors (@andrewgazelka)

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

## X. lir,mem,unit-graph): unroll/bce/resolve/thp bugfixes, pure intrinsics, and float

**RULE**:
When implementing operations in `crates/blaze-lir/src/fuel.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `611ac6fa`: lir,mem,unit-graph): unroll/bce/resolve/thp bugfixes, pure intrinsics, and float piece forwarding. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/blaze-lir/src/fuel.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Calls, invokes, tail calls, opaque target intrinsics, and inline assembly.
/// Without the intrinsic identity, this conservatively charges the full call cost.
/// [`block_weighted_cost`] resolves names to charge register-only intrinsics less.
        | Op::Asm
        | Op::AsmBr
        Op::Iconst
        | Op::IconstWide
        | Op::Fconst
        | Op::FconstWide
        | Op::Vconst
        | Op::Null
        | Op::Uninit
        | Op::Add
        | Op::Sub
        | Op::Neg
        | Op::And
        | Op::Or
        | Op::Xor
        | Op::Not
        | Op::Shl
        | Op::Lshr
        | Op::Ashr
        | Op::Rotl
        | Op::Rotr
        | Op::UaddSat
        | Op::SaddSat
        | Op::UsubSat
        | Op::SsubSat
        | Op::Umin
        | Op::Umax
        | Op::Smin
        | Op::Smax
        | Op::UaddOverflow
        | Op::SaddOverflow
        | Op::UsubOverflow
        | Op::SsubOverflow
        | Op::Clz
        | Op::Ctz
        | Op::Popcnt
        | Op::Bswap
        | Op::Bitrev
        | Op::Icmp
        | Op::Fcmp
        | Op::Select
        | Op::Zext
        | Op::Sext
        | Op::Trunc
        | Op::Fpext
        | Op::Fptrunc
        | Op
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Function calls, invokes, tail calls, and target intrinsics.
        _ => {
        let ty = Ty(view.tys[inst]);
        total = total.saturating_add(op_cost(op, ty));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `611ac6fa` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
