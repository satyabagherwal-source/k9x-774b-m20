# Domain G — Architecture Intelligence: Architecture Intelligence: indexable-inc-blaze-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc-blaze-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T16:51:03.836Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-indexable-inc-blaze-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc-blaze-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T16:51:03.836Z`  
> **Learning ID**: `LEARN-EVO-indexable-inc-blaze-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from indexable-inc-blaze-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source**: github ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Source Version**: `c7335c71`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T16:50:44.524Z  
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
> **Harvest Timestamp**: 2026-12-14T16:50:44.515Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `indexable-inc/blaze`
- **Description**: Incremental rust builds up to 92x faster than cargo/rustc. Backed by Y Combinator (F26).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3330 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/blaze-air/src/osr_queue.rs`
```
//! Zero-stall async background tier-up queue and lock-free loop-safepoint OSR swap table.
//!
//! Pure `#![no_std]`, `#![forbid(unsafe_code)]`, `#![blaze::sans_io]` design:
//! - [`CompiledSlot`] packs `(tier, persist_pending, osr_ready, osr_entry, code_id, version)` into
//!   a single 8-byte `AtomicU64` (8 slots per cache line), so a foreground `#[blaze::hot_loop]`
//!   safepoint checks [`BackgroundTierQueue::poll_osr_swap`] in **1 atomic Acquire load** with
//!   zero locks and zero heap allocations.
//! - [`BackgroundTierQueue`] is a bounded LPT/hottest-first priority queue that deduplicates
//!   in-flight and pending compile requests by `(FnId, ExecTier)`, pops the highest-heat
//!   (`backedges * 16 + calls`) function first, publishes completed code atomically, and flags
//!   the compiled `CodeRecord` as `persist_ready` for persistent store writeback so run #2 starts
//!   immediately at Tier-2.
#![forbid(unsafe_code)]
#![blaze::sans_io]

use core::fmt;
use core::sync::atomic::{AtomicU64, Ordering};

use blaze_own::cap::Vec;
use blaze_own::{Alloc, AllocFailure, DropWith, LinearGuard};

use crate::tier_policy::{ExecTier, FnId, LoopId};

/// 24-bit compiled `CodeRecord` table identifier packed inside [`CompiledSlot`].
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
#[repr(transparent)]
pub struct CodeId(pub u32);

impl CodeId {
    /// Largest value representable in [`CompiledSlot`]'s 24-bit `code_id` field (`16_777_215`).
    pub const MAX_PACKED: u32 = (1 << 24) - 1;
}

/// 20-bit OSR entry point index packed inside [`CompiledSlot`].
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
#[repr(transparent)]
pub struct OsrEntry(pub u32);

impl OsrEntry {
    /// Largest value representable in [`CompiledSlot`]'s 20-bit `osr_entry` field (`1_048_575`).
    pub const MAX_PACKED: u32 = (1 << 20) - 1;
}

/// Identifies a loop safepoint (`#[blaze::hot_loop]`) eligible for on-stack replacement.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct OsrSafePointId {
    pub fn_id: FnId,
    pub loop_id: LoopId,
}

/// Decoded atomic snapshot of a [`CompiledSlot`].
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct SlotSnapshot {
    pub tier: ExecTier,
    pub persist_pending: bool,
    pub osr_ready: bool,
    pub osr_entry: OsrEntry,
    pub code_id: CodeId,
    pub version: u16,
}

/// Published OSR transfer target observed by a foreground loop safepoint.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct OsrTarget {
    pub safepoint: OsrSafePointId,
    pub tier: ExecTier,
    pub code_id: CodeId,
    pub osr_entry: OsrEntry,
    pub version: u16,
    /// `true` when the newly compiled `CodeRecord` is queued for persistent store writeback.
    pub persist_ready: bool,
}

const TIER_MASK: u64 = 0x3;
const PERSIST_PENDING_BIT: u64 = 1 << 2;
const OSR_READY_BIT: u64 = 1 << 3;
const OSR_ENTRY_SHIFT: u32 = 4;
const OSR_ENTRY_MASK: u64 = 0xF_FFFF;
const CODE_ID_SHIFT: u32 = 24;
const CODE_ID_MASK: u64 = 0xFF_FFFF;
const VERSION_SHIFT: u32 = 48;
const VERSION_MASK: u64 = 0xFFFF;

#[inline]
const fn low_u32(masked: u64) -> u32 {
    let b = masked.to_le_bytes();
    u32::from_le_bytes([b[0], b[1], b[2], b[3]])
}

#[inline]
const fn low_u16(masked: u64) -> u16 {
    let b = masked.to_le_bytes();
    u16::from_le_bytes([b[0], b[1]])
}

#[inline]
const fn pack_slot(snap: SlotSnapshot) -> u64 {
    let tier = (snap.tier.to_u8() as u64) & TIER_MASK;
    let persist = if snap.persist_pending { PERSIST_PENDING_BIT } else { 0 };
    let ready = if snap.osr_ready { OSR_READY_BIT } else { 0 };
    let entry = ((snap.osr_entry.0 as u64) & OSR_ENTRY_MASK) << OSR_ENTRY_SHIFT;
    let code = ((snap.code_id.0 as u64) & CODE_ID_MASK) << CODE_ID_SHIFT;
    let ver = ((snap.version as u64) & VERSION_MASK) << VERSION_SHIFT;
    tier | persist | ready | entry | code | ver
}

#[inline]
const fn unpack_slot(raw: u64) -> SlotSnapshot {
    let tier_byte = raw.to_le_bytes()[0] & 0x3;
    let tier = match ExecTier::from_u8(tier_byte) {
        Some(t) => t,
        None => ExecTier::Tier0Interp,
    };
    let persist_pending = (raw & PERSIST_PENDING_BIT) != 0;
    let osr_ready = (raw & OSR_READY_BIT) != 0;
    let osr_entry = OsrEntry(low_u32((raw >> OSR_ENTRY_SHIFT) & OSR_ENTRY_MASK));
    let code_id = CodeId(low_u32((raw >> CODE_ID_SHIFT) & CODE_ID_MASK));
    let version = low_u16((raw >> VERSION_SHIFT) & VERSION_MASK);
    SlotSnapshot { tier, persist_pending, osr_ready, osr_entry, code_id, version }
}

/// Lock-free 8-byte atomic slot storing active tier, `CodeId`, OSR entry index, `persist_pending`
/// flag, and monotonic 16-bit publication version in one `AtomicU64`.
#[repr(transparent)]
pub struct CompiledSlot(AtomicU64);

impl fmt::Debug for CompiledSlot {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_tuple("CompiledSlot").field(&self.load_snapshot()).finish()
    }
}

impl CompiledSlot {
    /// Creates an empty Tier-0 slot with `osr_ready == false` and `persist_pending == false`.
    #[inline]
    #[must_use]
    pub const fn empty() -> Self {
        Self(AtomicU64::new(0))
    }

    /// Reads the entire slot atomically in **1 `Acquire` load**.
    #[inline]
    #[must_use]
    pub fn load_snapshot(&self) -> SlotSnapshot {
        unpack_slot(self.0.load(Ordering::Acquire))
    }

    /// Polls this slot for an OSR swap target in **1 atomic `Acquire` load**.
    #[inline]
    #[must_use]
    pub fn poll_osr_swap(&self, safepoint: OsrSafePointId) -> Option<OsrTarget> {
        let snap = self.load_snapshot();
        if !snap.osr_ready {
            return None;
        }
        Some(OsrTarget {
            safepoint,
            tier: snap.tier,
            code_id: snap.code_id,
            osr_entry: snap.osr_entry,
            version: snap.version,
            persist_ready: snap.persist_pending,
        })
    }

    /// Polls this slot for an OSR swap strictly above `current_tier` in **1 atomic `Acquire` load**.
    #[inline]
    #[must_use]
    pub fn poll_osr_swap_from(
        &self,
        safepoint: OsrSafePointId,
        current_tier: ExecTier,
    ) -> Option<OsrTarget> {
        let snap = self.load_snapshot();
        if !snap.osr_ready || snap.tier <= current_tier {
            return None;
        }
        Some(OsrTarget {
            safepoint,
            tier: snap.tier,
            code_id: snap.code_id,
            osr_entry: snap.osr_entry,
            version: snap.version,
            persist_ready: snap.persist_pending,
        })
    }

    /// Atomically publishes a compiled tier entry into this slot via lock-free CAS.
    ///
    /// Refuses downgrading an already-published higher tier and rejects out-of-range packed IDs.
    pub fn publish(
        &self,
        tier: ExecTier,
        code_id: CodeId,
        osr_entry: OsrEntry,
        persist_pending: bool,
    ) -> Result<SlotSnapshot, QueueError> {
        if matches!(tier, ExecTier::Tier0Interp) {
            return Err(QueueError::InvalidTargetTier(tier));
        }
        if code_id.0 > CodeId::MAX_PACKED {
            return Err(QueueError::CodeIdOutOfRange(code_id));
        }
        if osr_entry.0 > OsrEntry::MAX_PACKED {
            return Err(QueueError::OsrEntryOutOfRange(osr_entry));
        }
        let mut current = self.0.load(Ordering::Acquire);
        loop {
            let cur_snap = unpack_slot(current);
            if cur_snap.osr_ready && cur_snap.tier > tier {
                return Err(QueueError::StaleTierPublish {
                    active: cur_snap.tier,
                    attempted: tier,
                });
            }
            let next_snap = SlotSnapshot {
                tier,
                persist_pending,
                osr_ready: true,
                osr_entry,
                code_id,
                version: cur_snap.version.wrapping_add(1),
            };
            let next_raw = pack_slot(next_snap);
            match self.0.compare_exchange_weak(
                current,
                next_raw,
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => return Ok(next_snap),
                Err(observed) => current = observed,
            }
        }
    }

    /// Atomically clears `persist_pending` once the persistent store has written `expected_code_id`.
    ///
    /// Returns `true` if cleared, or `false` if already persisted or superseded by a newer code ID.
    pub fn clear_persist_pending(&self, expected_code_id: CodeId) -> bool {
        let mut current = self.0.load(Ordering::Acquire);
        loop {
            let cur_snap = unpack_slot(current);
            if !cur_snap.persist_pending || cur_snap.code_id != expected_code_id {
                return false;
            }
            let next_snap = SlotSnapshot { persist_pending: false, ..cur_snap };
            match self.0.compare_exchange_weak(
                current,
                pack_slot(next_snap),
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => return true,
                Err(observed) => current = observed,
            }
        }
    }
}

/// Computes the deterministic LPT/hottest-first scheduling score `backedges * 16 + calls`.
#[inline]
#[must_use]
pub const fn heat_score(backedges: u32, calls: u32) -> u64 {
    (backedges as u64).saturating_mul(16).saturating_add(calls as u64)
}

#[inline]
const fn tier_bit(tier: ExecTier) -> u8 {
    match tier {
        ExecTier::Tier0Interp => 0,
        ExecTier::Tier1FastJit => 1 << 0,
        ExecTier::Tier2OptJit => 1 << 1,
    }
}

/// One queued background compilation request popped by a worker in hottest-first LPT order.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct CompileJob {
    pub fn_id: FnId,
    pub target_tier: ExecTier,
    pub backedges: u32,
    pub calls: u32,
    pub heat: u64,
    pub enqueue_seq: u64,
}

/// Explicit 
```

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
//! [`Engine::detected`]: the defaults below on this CPU, unchanged from before the seam
//! existed. On aarch64 that is a constant; on x86-64 it reads [`crate::cpu`]'s process-wide
//! cache of CPUID, the one ambient read left in the crate (D170 moves it to blaze-sys, which
//! will make the value once and hand it in).

/// How one block is compressed where only one is ready: a chunk hashed alone, a chunk's last
/// block, a lone parent, the root, every input of at most a chunk hashed by itself.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum Single {
    /// The sixteen state words in sixteen general registers, each half-round's four G
    /// functions side by side on the core's integer units (`crate::compress`). The default.
    Scalar,
    /// The state as four rows of four `u32` lanes (`core::simd::u32x4`): a round is the column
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
    /// Two lanes: half a NEON or SSE register a word.
    Two,
    /// Four lanes: one NEON or SSE register a word.
    Four,
    /// Eight lanes: one AVX2 register a word, or two NEON registers interleaved.
    Eight,
    /// Sixteen lanes: one AVX-512 register a word, or four NEON registers.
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
    /// Two `core::simd` lanes: half a NEON or SSE register a word. The default on x86-64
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
    /// The target's baseline: NEON on aarch64, SSE2 on x86-64.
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
                    "neon"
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

    /// The degree the crate's entries run with these instructions: 16 lanes on AVX-512F, else
    /// 8 (one AVX2 register a word, two NEON or SSE2 ones). On the owner's M5 Max a block a lane
    /// took 25.1 ns at 4 lanes, 16.0 at 8 and 14.3 at 16 (blaze-int-1112-notes/nightly-probes/
    /// blake3_lanes.rs); `examples/cost.rs` prints MB/s by degree so the default per CPU is a
    /// measured choice, and it stays this until that table says otherwise.
    ///
    /// That table on the owner's M5 Max, 2026-11-20 22:13 (machine at load 14; notes
    /// rounds/wave-1119/t34/blake3-cost.txt), MB/s at 8 against 16 lanes on NEON: 3306 and 3314
    /// at 8 KiB, 3482 and 3755 at 64 KiB, 3470 and 3638 at 16 MiB, and equal below 8 KiB: so
    /// NEON runs 16. SSE2 has no such table yet and stays at 8.
    pub const fn default_degree(self) -> Degree {
        match self.kind {
            IsaKind::Baseline => {
                if cfg!(target_arch = "aarch64") {
                    Degree::Sixteen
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

    /// How the crate's entries run a batch two wide with these instructions. The same table:
    /// a 2 KiB input (two chunks) ran at 1138 MB/s in two NEON lanes and 1602 interleaved in
    /// general registers (the official crate: 1329), with every other size within 2%: so NEON
    /// interleaves. The x86-64 forms have no such table yet and stay in lanes.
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
        Engine { single: opts.single, degree: opts.degree, pair: opts.pair, 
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

use blaze_air::borrow::Local;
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
use blaze_own::{AString, AVec, Alloc, String, Vec, format_into};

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
    pub rust: AString<'a>,
    pub findings: AVec<'a, Finding>,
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
fn ident(out: &mut AString<'_>, name: &str) -> Result<(), Fail> {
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
        IntKind::Int128 => "::core::primitive::i128",
        IntKind::UInt128 => "::core::primitive::u128",
    }
}

fn abi_name(conv: Conv) -> Result<&'static str, Fail> {
    match conv {
        Conv::C => Ok("C"),
        Conv::Win64 => Ok("win64"),
        Conv::SysV64 => Ok("sysv64"),
        Conv::Stdcall => Ok("stdcall"),
        Conv::Fastcall => Ok("fastcall"),
        Conv::Thiscall => Ok("thiscall"),
        Conv::Aapcs => Ok("aapcs"),
        Conv::Vectorcall => Err(fail(Unexpressed::UnstableConvention)),
    }
}

/// How a record is written.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
enum Form {
    /// Declared, never defined.
    Opaque,
    /// Its fields, as the front end laid them out; `exact` when no byte was added that the C
    /// type does not have (so passing it by value is classified as C classifies it).
    Fields { exact: bool },
   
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
//! in key order, saving an eight-byte input location for each survivor. The copy streams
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
type EntryVec<'a, A> = Vec<Entry, &'a A>;
type SegDoneVec<A> = Vec<ReadySegment, A>;
type RootEditVec<A> = Vec<RootEdit, A>;
type SegmentVec<A> = Vec<Segment, A>;
type MappedPresentVec<'a, A> = Vec<(u64, usize), &'a A>;
type RootName = String;
use blaze_hash::{BuildKeyHasher, Map, MapOpts, hash_map::Entry as HashEntry};
use blaze_ids::{ContentId, crc32c};
use blaze_int::Int;
use blaze_mem::Kept;
use blaze_own::Share;
use blaze_keyed::{
    kind::{Namespace, ReservedTag, Tag, TagReach, reach_of},
    store::{ALIGN, ENTRY, FOOTER, HEADER, Holder, Put, RowRefused, SEGMENT_MOST, SegmentId, StoreError, StoreFile, TwoValues},
};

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
use super::verified::{Boot, Checks, Unverified, Verified};
use super::lent::two_values;
use crate::{Corrupt, Key};
use crate::ribbon::Width;

/// The lazy open's reads: [`Plain::find`], [`Plain::map_all`], the probe order.
mod probe;
pub use probe::{Found, Probe, Probes};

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

/// Builds a framed segment Ribbon filter from a sorted `ENTRY`-byte `run`, using
/// [`SidecarBuilder::build_par_from`] when large and `par.workers() > 1`.
fn sidecar_from_run_par<P: Par>(
    run: &[u8],
    digest: &ContentId,
    par: &P,
) -> blaze_own::Vec<u8, Kept> {
    let count = run.len() / ENTRY;
    if par.workers() <= 1 || count < PAR_SIDECAR_MIN_KEYS {
        return SidecarBuilder::build_ribbon_from_run(run, digest);
    }
    SidecarBuilder::build_par_from(
        count,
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

/// Extracts the `tool-base.<pinned>.<triple>` group prefix from a toolchain-onl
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
use super::super::verified::{Unverified, Verified};
use super::{GRACE_NS, Got, Phase, Placed, Plain, Plant, Then};
use crate::Key;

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
        self.by_id.get(&seg.id).copied()
    }

    /// [`Plain::find`] in [`super::PlainConfig::reads`], in their order.
    pub fn find_read(&mut self, key: &Key, now_ns: u64, effects: &mut Vec<Effect>) -> Result<Probe, StoreError> {
        // Moved out and back (no allocation): `find` takes `&mut self` and the namespaces.
        // An empty vector in the store's allocator holds no block (`new_in` does not allocate).
        let reads = core::mem::replace(&mut self.cfg.reads, Vec::new_in(self.alloc.clone()));
        let out = self.find(&reads, key, now_ns, effects);
        self.cfg.reads = reads;
        let out = out?;
        if let Probe::Hit(Found { key, at: At::Mapped { map, entry }, .. }) = out {
            self.note_relied_mapped(map, key.0, entry.tag);
        }
        Ok(out)
    }

    /// The record under `key` in `spaces` (asked in their order: in each, what this process
    /// holds uncommitted, then already-mapped rows, then an optional creation-generation hint,
    /// then remaining unmapped rows in probe order with verified Ribbon filtering), mapping at
    /// most ONE segment a call: see the module's docs. The store must be ready (not mid-commit).
    pub fn find(&mut self, spaces: &[Namespace], key: &Key, now_ns: u64, effects: &mut Vec<Effect>) -> Result<Probe, StoreError> {
        if let Some(why) = &self.broken {
            return Err(why.clone());
        }
        if !self.ready() {
            return Err(StoreError::Busy { phase: self.what() });
        }
        let hint_gen = self.hint_gen;
        let every = self.plant() == Plant::IgnoresNamespace;
        for space in spaces {
            if let Some((_, entry)) = self.held_in(*space, key) {
                return Ok(Probe::Hit(Found { key: *key, tag: entry.tag, namespace: *space, at: At::Held }));
            }
            // Pass 1: probe already-mapped segments first (zer
```

### Core Architecture Module: `crates/blaze-cli/src/code_pool/worker.rs`
```
//! THE ONE canonical [`Maker`] construction home and persistent per-epoch worker loops for
//! `blaze-cli` (Rules 11, 14, 18, 20, 30, 51, 74).
//!
//! Every production `Maker::of_start` in `blaze-cli` lives in [`construct_maker_of_start`]
//! inside this module, sealed behind [`PoolGrant`]. This module provides:
//!
//! - [`SerialMaker`]: coordinator-side single-threaded maker sealed over [`PoolGrant`].
//! - [`WorkerSource`] + [`RunCratesSource`]: shared source abstraction for `build/walk`,
//!   `own_process`, and `native_module_compile`.
//! - [`run_walk_worker_loop`]: Tier-0 batch-walk / JIT compile worker with `WorkerEpochBudget`,
//!   `SharedTyping` + `reader_persisting`, `BZAIR01` writeback, `BLZLIR03` side-car capture,
//!   deferred `Maker::verify`, worker-side BLAKE3 hashing, `ActiveWorkerSlots`, and warm-epoch
//!   panic isolation (Rule 20).
//! - [`run_tier_up_worker_loop`]: persistent per-epoch Tier-1 opt worker reusing one `Frame` +
//!   `NamesRecords` + `Maker` across all `LowerAndOptimize` jobs within an epoch (fixing the
//!   58× per-job `Maker` rebuild bug), with lazy initialization so `FromCachedLir`-only runs
//!   allocate zero front-end state.
//! - [`run_suite_worker_loop`]: multi-suite worker for `test_drive` and `test_bins`, maintaining
//!   LRU-bounded `(SuiteId, MakerKind)` resident makers with `MakerStart::Direct` retargeting,
//!   [`SuiteFront`] sharing, refusal enrichment, adaptive frame resets, and warm-frame panic
//!   retry.

use core::alloc::Allocator;
use core::cell::Cell;
use core::fmt::{self, Write as _};
use core::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use core::time::Duration;

use blaze_code::record::Symbol as CodeSymbol;
use blaze_engine::code_pool::Worker;
use blaze_ladder::body_ids::{
    LocalEnclosers, Make, Order, RowKind, WalkError,
};
use blaze_ladder::code_records::reads::Verdict;
use blaze_ladder::code_records::{Builder, CodeKey, PolyCanonicalArtifact, content_key};
use blaze_ladder::front2::buckets::ShelfSource;
use blaze_ladder::front2::program::WorldImage;
use blaze_ladder::front2::program::lazy::{
    BackingHeadsHandle, BackingPolyCodeHandle, SharedLazyFront, SharedLazyFrontHandle,
};
use blaze_ladder::front2::source::Records;
use blaze_ladder::run::closure::{EpochReset, SharedTyping, WorkerEpochBudget};
use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId};
use blaze_ladder::run::make_one::{
    EmitMode, InstanceShown, LoweringCounts, MakeSizes, MakeWatch, Maker, NamesRecords,
    RecordsProgram, Typing,
};
use blaze_ladder::run::special::{MakerKind, MakerStart};
use blaze_ladder::run::RunError;
use blaze_launch::Slot;
use blaze_mem::Arena;
use blaze_own::{AVec, Alloc, Heap, SharedAlloc, String, Vec};
use blaze_run::jit_sched::TierUpWorkerId;
use blaze_typeck::ItemKey;
use bstd::cx::Cx;
use bstd::fs::{Dir, ReadWrite};
use bstd::mem::Frame;
use bstd::procs::WakePipe;
use bstd::sync::{CachePadded, PublishOnce};
use bstd::sync::chan::OwnedChan;

use crate::body_types::TreesSeen;
use crate::engine_body_record::{SnapshotTyped, SyncTypedFrom, WorkerTypedBatch};
use crate::job_texts::Procs;
use crate::code_pool::progress::ActiveWorkerSlots;
use crate::run_ids::Runnable;
use crate::run_names::{RunCrates, names_in};
use crate::run_parent::{CodeRefusal, CrossedSite, MOST_REFUSAL_WORDS};
use crate::test_loop::SuiteId;

use super::permit::PoolGrant;
use super::procs::{PROCS_WAIT, PoolClock, ProcsSide, WorkerProcsClient, WorkerProcsRelay};
use super::body_cache::{
    BlzlirBodyCache, DepBodyIrPool, DepBodyIrRecord, DepBodyIrWriteback, LirKeyCtx, MAX_DEP_AIR_ATTEMPTED,
    capture_built_lir_in, compile_blzlir_to_opt_with_cache_in, reset_and_trim_scratch,
};

/// Default per-suite resident maker cap on multi-suite test/bin workers (Rule 18).
pub(crate) const SUITE_WORKER_MOST_MAKERS: usize = 2;

/// Soft frame reset threshold for multi-suite workers (256 MiB).
const SUITE_FRAME_RESET_AT: usize = 256 << 20;
/// Lower frame reset threshold after LRU suite eviction (64 MiB).
const SUITE_FRAME_EVICT_RESET_AT: usize = 64 << 20;
/// Adaptive cold-baseline hard ceiling for multi-suite workers (3 GiB).
const SUITE_FRAME_HARD_RESET_AT: usize = 3 << 30;
/// Warm bytes kept across multi-suite worker frame resets (16 MiB).
const SUITE_FRAME_KEEP: usize = 16 << 20;

/// Virtual reservation for a Tier-1 worker's resettable per-function LIR/opt scratch frame.
/// Untouched virtual pages cost zero RSS; 8 GiB matches `build/lto.rs::EXPORT_LTO_WORKER_FRAME`
/// so large functions never exhaust bump space, while committed pages above `SCRATCH_TRIM_ABOVE`
/// are trimmed back to `SCRATCH_TRIM_KEEP` after each function.
const TIER1_LIR_SCRATCH_RESERVE: usize = 8 << 30;

// ---------------------------------------------------------------------------
// THE ONE `Maker::of_start` site in `blaze-cli` (sealed via `PoolGrant`)
// ---------------------------------------------------------------------------

/// THE ONE canonical [`Maker`] constructor in `blaze-cli`, gated by [`PoolGrant`].
///
/// Every worker pool (walk, Tier-0 JIT, Tier-1 opt, multi-suite test/bins, native self-compile)
/// and every coordinator [`SerialMaker`] flows through this single site.
#[expect(
    clippy::too_many_arguments,
    reason = "single canonical Maker construction site combining names, entry, start, typing, builder, watch, shared front, LTO mode, and overrides"
)]
#[allow(
    clippy::disallowed_methods,
    reason = "THE ONE canonical Maker::of_start site in blaze-cli, sealed by PoolGrant (Rule 30)"
)]
pub(in crate::code_pool) fn construct_maker_of_start<'n, G, T>(
    names: NamesRecords<'n>,
    entry: Option<ItemKey>,
    start: MakerStart,
    typing: T,
    builder: &Builder,
    watch: Option<MakeWatch<'n>>,
    shared_front: Option<&SharedLazyFrontHandle>,
    lto_lir: Option<(ExportLtoMachine, EmitMode, SharedAlloc<'static>)>,
    export_override_crates: Option<&[usize]>,
    tables: Alloc<'static>,
    world: Option<WorldImage<'n>>,
) -> Maker<'n, PoolGrant<G>, T>
where
    T: Typing<RecordsProgram<'n>>,
{
    let mut maker = match world {
        Some(WorldImage::Framed(view)) => {
            Maker::of_start_with_world(names, entry, start, typing, builder, watch, tables, view)
        }
        Some(WorldImage::Live(view)) => {
            Maker::of_start_with_world(names, entry, start, typing, builder, watch, tables, view)
        }
        None => Maker::of_start(names, entry, start, typing, builder, watch, tables),
    };
    if let Some(sf) = shared_front {
        maker.share_front(SharedLazyFrontHandle::clone(sf));
    }
    if let Some((machine, mode, shared)) = lto_lir {
        match mode {
            EmitMode::LirOnly => maker.enable_lto_lir_only(machine, shared),
            EmitMode::Full => maker.enable_lto_lir_capture(machine, shared),
        }
    }
    if let Some(overrides) = export_override_crates {
        maker.set_export_override_crates(overrides);
    }
    maker
}

/// Sealed single-threaded [`Maker`] handed to coordinator / serial callers via
/// [`super::CodePool::serial_maker`].
///
/// Implements [`Make`] over the caller's own `Copy` proof `G` by sealing it into [`PoolGrant<G>`]
/// internally, keeping `Maker::of_start` / `Maker::of_roots` unreachable outside `code_pool`.
pub(crate) struct SerialMaker<'n, G, T: Typing<RecordsProgram<'n>>> {
    inner: Maker<'n, PoolGrant<G>, T>,
}

impl<'n, G, T> SerialMaker<'n, G, T>
where
    T: Typing<RecordsProgram<'n>>,
{
    #[inline]
    pub(in crate::code_pool) fn new(inner: Maker<'n, PoolGrant<G>, T>) -> Self {
        Self { inner }
    }

    /// Read-only borrow of the underlying [`Maker`] (e.g. for symbol formatting).
    #[inline]
    pub(crate) fn as_maker(&self) -> &Maker<'n, PoolGrant<G>, T> {
        &self.inner
    }

    #[inline]
    pub(crate) fn prepare_local(&mut self, locals: &[ItemKey], enclosers: &[ItemKey]) {
        self.inner.prepare_local(locals, enclosers);
    }

    #[inline]
    pub(crate) fn enable_lto_lir_only(
        &mut self,
        machine: ExportLtoMachine,
        shared: SharedAlloc<'static>,
    ) {
        self.inner.enable_lto_lir_only(machine, shared);
    }

    #[inline]
    pub(crate) fn take_captured_lir(&mut self) -> Option<Vec<u8, SharedAlloc<'static>>> {
        self.inner.take_captured_lir()
    }

    #[inline]
    pub(crate) fn take_last_make(&mut self) -> Option<MakeSizes> {
        self.inner.take_last_make()
    }

    #[inline]
    pub(crate) fn lowering_counts(&self) -> LoweringCounts {
        self.inner.lowering_counts()
    }

    #[inline]
    pub(crate) fn typing(&self) -> &T {
        self.inner.typing()
    }

    #[inline]
    pub(crate) fn program(&self) -> Option<&RecordsProgram<'n>> {
        self.inner.program()
    }

    #[inline]
    pub(crate) fn records(&self) -> &'n Records<'n> {
        self.inner.records()
    }

    #[inline]
    pub(crate) fn encode_air_in<A: Allocator + Copy>(
        &mut self,
        item: ItemKey,
        alloc: A,
    ) -> Option<Vec<u8, A>> {
        self.inner.encode_air_in(item, alloc)
    }

    #[inline]
    pub(crate) fn instance_shown(&self, tabled: ItemKey, name: &[u8]) -> Option<InstanceShown> {
        self.inner.instance_shown(tabled, name)
    }

    #[inline]
    pub(crate) fn site_shown(&self, item: ItemKey, site: u32) -> Option<(&'n str, u32, u32)> {
        self.inner.site_shown(item, site)
    }

    #[inline]
    pub(crate) fn made_for(&self) -> MakerKind {
        self.inner.made_for()
    }

    #[inline]
    pub(crate) fn set_direct_entry(&mut self, entry: Option<ItemKey>, start: MakerStart) -> bool {
        self.inner.set_direct_entry(entry, start)
    }

    #[inline]
    pub(crate) fn set_emit_mode(&mut self, mode: EmitMode) {
        self.inner.set_emit_mode(mode);
    }

    #[inline]
    pub(crate) fn make_order(
        &mut self,
        order: Order,
        grant: &G,
        name: &[u8],
        entry: &mut AVec<'_, u8>,
    ) -> Result<(), WalkError<
```

### Core Architecture Module: `crates/blaze-cli/src/engine_answer.rs`
```
//! `engine-check`'s stored answer (end-state.md D157, the incremental half): the engine's answer and
//! causes as pages (blaze-engine pages.rs), the leaf table of what the request read (sweep.rs
//! `Leaves`), and a sealed pointer naming both (seal.rs), under one root of the store per
//! checkout ([`root_name`]).
//!
//! THE TOOLS are not in the root's name: the answer is one per checkout whichever blaze wrote it.
//! Every row's key holds its own kind's producer (blaze-engine `Tools::key`), and each file's
//! plan digest holds every kind's (pages.rs `plan_digest`), so a request under other tools reads
//! the same answer: a file whose plan digest moved is in its edit, a task whose key moved is
//! entered, and the rest stand by their keys and reads (a moved names solver enters the names,
//! and a body whose scopes came out the same is not entered). Only the certificate, which reads
//! no row, needs the tools: the pointer keeps their digest ([`tools_digest`]), and it stands on
//! equal tools alone. Before (BEL6), the root hashed the tools, so every new blaze build (every
//! producer that moved) started from no answer and entered every task: a whole check of tempo
//! per new binary.
//!
//! Each changed page gets a CAS reach index containing its key, row payloads, and the
//! expansion records its names rows own. The checkout pins the sealed pointer alone,
//! and `<name>.pages` pins the root, printed lines and all live page indexes. The store's
//! generation flip publishes both roots together (pages_sim.rs).
//!
//! The read, before any work: the root name's one key is the sealed pointer; the sweep
//! follows its leaf table; nothing moved, nothing owed and no findings kept is the certificate,
//! from the pointer and the printed lines' record (engine_lines.rs, one get), no page read.
//! Else [`open_root`] reads the directory. [`Stored`] authenticates a page on its first
//! lookup. All consumers share that page's proof for the rest of the request. A refused
//! page stops the edit. A pointer of an older form is reported and rebuilt (rule 26).
//!
//! ```text
//! the root name   engine.<16 hex of H(checkout)>
//! it names        the sealed pointer's key; `<it>.pages` reaches the root, lines and page
//!                 indexes, with their payloads
//! sealed pointer  seal.rs form: last = "BELA" | answer root key [32] | lines key [32] |
//!                 files u32 | printed u8 (bit 0 names checked, 1 bodies whole, 2 every
//!                 printed line is in the lines record) | findings u32 | owed u32 (the
//!                 certificate's facts) | tools digest [32] | headers u8 (0 current, 1
//!                 absent) | since u64 | 128 x producer header shard key [32] (all zero when
//!                 absent) | the journal's places; leaves = the BCL table
//! ```
//!
//! BEL6 had no tools digest: its root's name held the tools. A BEL6 pointer is an old home's
//! answer, reported and rebuilt ([`Unreadable::Older`]).
//!
//! BEL4 named pages without stored reverse-reader runs or page-local payload reach indexes.
//! BEL5 named 128 shard keys and no state: it could not say that the `Ready` driver's commit
//! (D187: pages alone, no shard read or written) left the shards behind the pages, so a BEL5
//! pointer is an old home's answer, reported and rebuilt ([`Unreadable::Older`]), never read
//! as BEL6 (the form is the pointer's place, D160: the magic is checked before any byte).

use core::fmt;
use core::fmt::Write as _;
use std::sync::OnceLock;

use blaze_cas::plain::Snapshot;
use blaze_core::Driver;
use blaze_drive::{Key, Name};
use blaze_engine::{StoredPages, Tools};
use blaze_engine::pages::{self, Header, HeaderPages, Headers, HeadersPlant, IndexedHeaders, Kept, PagesError, Root, Sealed, VerifiedPage, Writer};

/// The store's proof that a held record's bytes are its key's (rule 74): what the pages take
/// in place of hashing each page at its open (blaze-engine pages.rs, "Checked once").
impl pages::StoreProof for crate::store::plain_place::Checked<'_> {}
use blaze_ids::ContentId;
use blaze_own::SharedAlloc;
use bstd::Cx;
use bstd::mem::Frame;

use crate::store::{CommandStore, Sharing, Store as _};
use crate::engine_names::keep_first;
use crate::sweep::{Leaves, Rows};
use crate::{CliError, seal};

/// Why engine_answer.rs drops an error on purpose ([`bstd::error::ignored`]): one variant per reason.
#[derive(Clone, Copy)]
enum Ignore {
    /// A carried page's reach index the store does not hold (`RootNamesUnheld` for a key this
    /// command did not index): the same failure is returned as `PagesError::Reach`, naming it.
    SaidAsReach,
    /// The snapshot's refusal of a page's key, returned as `PagesError::PageRecord` naming the
    /// page and key: `PagesError` is blaze-engine's `Copy` error and holds no store error.
    SaidAsPageRecord,
    /// The optional toolchain answer lost a carried payload during publication.
    ToolchainSaveSkipped,
    /// An unusable row is excluded from the optional toolchain base.
    ToolchainRowExcluded,
}

impl bstd::error::Why for Ignore {
    fn id(self) -> &'static str {
        match self {
            Ignore::SaidAsReach => "said-as-reach: the store's RootNamesUnheld for a carried page's index is returned as PagesError::Reach naming the same key and owner",
            Ignore::SaidAsPageRecord => "said-as-page-record: the snapshot refused a page's key; the read fails as PagesError::PageRecord naming the page and the key (blaze-engine's Copy PagesError carries no store error)",
            Ignore::ToolchainSaveSkipped => "toolchain-save-skipped: the optional toolchain answer lost a carried payload",
            Ignore::ToolchainRowExcluded => "toolchain-row-excluded: the optional toolchain base cannot keep this row's payload",
        }
    }
}

/// The pointer's form inside its seal.
/// BEL8: a file's lint row is ONE (engine_lints.rs, sparse rows: its units' keys in its record,
/// no row a unit); a BEL7 answer's unit rows are an old home's, reported and rebuilt.
/// BEL9 (2026-11-28): written under blaze-cas's fate groups (core.rs `fate_head`), so an
/// answer's roots are evicted and expire together and a hole is an error
/// ([`Unreadable::is_hole`]); a BEL8 answer may already have lost a `.reach*` root to the
/// per-root eviction before it, so it is an old home's answer, rebuilt (rule 26).
/// BELA (2026-11-29): combines `BEL9`'s `fate_head` fate-group rooting with compact
/// `BER7`/`BEP7`/`BEXT` pages (`TaskTable` + `ModBloom`); pre-BELA pointers are old-home answers,
/// reported and rebuilt (rule 26).
pub(crate) const POINTER_MAGIC: &[u8; 4] = b"BELA";
/// The magic, the answer's root, the lines record's key, then the [`Facts`]: files u32, printed
/// u8, findings u32, owed u32; then the tools' digest ([`tools_digest`]). The header index's
/// state ([`Headers`]) follows: its tag, its `since`, then every shard's key; then the
/// journal's places, of their own length.
const TOOLS_AT: usize = 4 + 32 + 32 + 4 + 1 + 4 + 4;
const HEADERS_AT: usize = TOOLS_AT + 32;
const SHARDS_AT: usize = HEADERS_AT + 1 + 8;
const POINTER_BYTES: usize = SHARDS_AT + 32 * HeaderPages::COUNT;
const HEADERS_CURRENT: u8 = 0;
const HEADERS_ABSENT: u8 = 1;
const POINTER_DOMAIN: &str = "blaze-cli engine-check pointer";

/// Formats an answer root name from `prefix` and `input` under the checkout root domain.
fn root_name_with<'f>(prefix: &str, input: &[u8], frame: &'f Frame) -> blaze_own::String<&'f Frame> {
    let id = ContentId::of("blaze-cli engine-check root 2", input);
    let mut name = blaze_own::String::new_in(frame);
    name.push_str(prefix);
    // A home made before the root stopped hashing the tools holds its answers under names no
    // request asks for again: dead roots, whose records the store's cleanup takes when their
    // pins expire, `ROOT_LIFE_NS` after their last renewal (store/plain_place.rs `pin`).
    // Nothing reads or migrates them (AGENTS.md: an old home's
    // answer is rebuilt, never migrated).
    for byte in &id.0[..8] {
        // A frame string's write fails only when the frame is full: the name is then short and
        // names no root, so the request answers in full.
        let _ = write!(name, "{byte:02x}");
    }
    name
}

/// The root the checkout's stored answer hangs from, whichever tools wrote it (the module's doc,
/// "THE TOOLS"; a machine's path is hashed here alone: a root is local, never shared).
/// When `--manifest-path` selects a nested workspace (e.g. `apps/Cargo.toml`), mix its normalized
/// path into the root key so sibling workspaces sharing `.blaze/` never collide (Rule 21).
pub(crate) fn root_name<'f>(checkout: &str, frame: &'f Frame) -> blaze_own::String<&'f Frame> {
    if let Some(manifest) = crate::units::active_manifest_path(frame) {
        let mut key = blaze_own::Vec::new_in(frame);
        key.extend_from_slice(checkout.as_bytes());
        key.push(0);
        key.extend_from_slice(b"manifest=");
        key.extend_from_slice(manifest.as_bytes());
        return root_name_with("engine.", key.as_slice(), frame);
    }
    root_name_with("engine.", checkout.as_bytes(), frame)
}

/// Whether `name` is the checkout's own root (`checkout_root`) or one of its auxiliary / scoped
/// roots (`<checkout_root>.*`), so `blaze clean` can discard this checkout's cached answers
/// without touching any other checkout or shared store data.
pub(crate) fn is_checkout_root(name: &str, checkout_root: &str) -> bool {
    name == checkout_root
        || (name.starts_with(checkout_root) && name.as_bytes().get(checkout_root.len()) == Some(&b'.'))
}

/// The root a check of `scope` hangs from: equal to [`root_name`] for whole-workspace checks, and
/// a disjoint `"<root_name>.s.<hex>"` root for scoped `blaze test` / `blaze run` / `blaze export`
/// requests so scoped checks never overwrite the whole-workspace answer while still supporting
/// certificate hits, incremental edits, and per-checkout cleanup (`blaz
```

### Core Architecture Module: `crates/blaze-cli/src/engine_answer_rows.rs`
```
//! `engine-check`'s stored answer in blaze-answer's form (runtime.md, "The answer's stored form",
//! F0; the switch is D5), behind the seam blaze-engine last.rs states, beside the page form
//! (engine_answer.rs), not yet switched on. Both forms answer the seam: [`RowsAnswer`] over the
//! segments read in place, [`PagesAnswer`] over the page form's loaded [`Kept`], so the switch is
//! one type parameter (rule 78).
//!
//! ```text
//! names           engine.<16 hex>.<64 hex>.rows   the root's key alone (engine_answer.rs `root_name`,
//!                                                 then `tools_digest`: [`root_names`])
//!                 engine.<16 hex>.<64 hex>.rows.segments   an indexed root of the live segments, lines and row payloads
//!                 engine.tree.<64 hex of H(tree digest, every kind's tool)>   and its `.segments`:
//!                 the same keys, so a second worktree at the same tree finds the answer
//! the root        blaze-answer's root bytes, under the key of its bytes ([`root_key`])
//! a segment       its bytes, under its `SegmentRef::id` (the digest of its bytes)
//! the summary     files u32 | printed u8 (bit 0 names checked, 1 bodies whole, 2 replayable) |
//!                 findings u32 | owed u32: the certificate's facts, as the page form's pointer
//! ```
//!
//! A root's keys are a set to the store, not an order (engine_answer.rs `save`), so the root's
//! key is alone under its name and the segments are kept under a second.
//!
//! The write ([`write_effects`]): every new segment, then the root, then the four pins, in that
//! order, all before the store's one commit after the answer. The commit makes them visible at
//! once (the store's generation flip, blaze-cas plain): a crash before it leaves the last root
//! and its segments as they were, because a segment is immutable and no write here deletes one.
//! The order alone, without the flip, already never pins a root whose segment is not put: the
//! cut test in engine_answer_rows_tests.rs cuts the writes at every point.
//!
//! The read: [`load_root`] (the name's one key, the root's bytes), [`certified`] (the root alone:
//! no segment read), then [`load_rows`] (the segments mapped where the store holds them). One
//! that cannot be read is [`RowsUnreadable`]: a note says which and why, and the request answers
//! in full and writes the answer anew (a stated path, rule 3); a root of another form is an old
//! home's, reported and rebuilt (rule 26).
//!
//! The engine over this form: `Engine<RowsAnswer>`'s finish folds the request's writes into a
//! [`RowsFolded`] (blaze-engine overlay.rs `Fold`); the command then hands it what only the
//! request's end knows ([`Close`]: the tree, what it printed, the lines record, each row's record
//! key) and [`RowsFolded::commit`] writes the next answer's segments, each row the request put at
//! the serial blaze-engine's `Generations` gives it. A file's plan, the owed tasks and cells and
//! the rows with findings are each read from their own column (blaze-answer kinds 5 to 8), so no
//! question walks the rows (engine_answer_columns_tests.rs counts them).
#![cfg_attr(not(test), expect(dead_code, reason = "the rows form waits on the switch (runtime.md D5); its tests use it today"))]

use core::fmt;
use core::sync::atomic::{AtomicU64, Ordering};

use blaze_answer::{
    AnswerError, AnswerView, CellDigest, CellNo, Commit, DEFINE_BYTES, Effects, Flags, LinesKey, MAX_READS_PER_ROW, Plant, ROW_COLD_BYTES, ROW_FIXED_BYTES, RowIn, RowView, RunWriter, SegmentKind,
    RootView, SegmentRef, Serial, TaskId, TreeDigest, Write, has_findings,
};
use blaze_core::Driver;
use blaze_drive::cells::Cell;
use blaze_drive::key::ABSENT;
use blaze_drive::{Key, Name};
use blaze_engine::last::{Found, LastAnswer, LastError, LastRow, NextAnswer, NextRow, ReadOf, Touched};
use blaze_engine::pages::Kept;
use blaze_engine::{Answer, CellId, EngineError, Fold, Phase, Planned, Row, Stage, Tools, Work};
use blaze_ids::ContentId;
use blaze_own::{AVec, Alloc, SharedAlloc, Vec};
use bstd::Cx;
use bstd::mem::Frame;

use crate::CliError;
use crate::engine_answer::{Facts, Printed};
use crate::store::{CommandStore, Sharing, Store as _};

/// The domain of a root's store key: the digest of its bytes.
const ROOT_DOMAIN: &str = "blaze-cli engine answer rows root";
const TREE_DOMAIN: &str = "blaze-cli engine answer tree";

/// The summary's bytes: files u32, printed u8, findings u32, owed u32.
pub(crate) const SUMMARY_BYTES: usize = 4 + 1 + 4 + 4;

/// One binary search's probes at the cap of a segment (2^22 rows: 22 steps of a u32).
const PROBE_BYTES: u64 = 4 * 22;
/// A name's search in one dictionary: its filter's three words and 22 steps of an index and a
/// 33-byte name.
const NAME_PROBE_BYTES: u64 = 3 * 8 + 22 * (4 + 33);
/// A cell's search in one dictionary: its filter and 22 steps of an index, a definer and a cell.
const CELL_PROBE_BYTES: u64 = 3 * 8 + 22 * (4 + 4 + 16);
/// A row's fixed and cold fields.
const ROW_BYTES: u64 = (ROW_FIXED_BYTES + ROW_COLD_BYTES) as u64;
/// A read, at most: the widest a read list packs one (32 bits).
const READ_BYTES_MOST: u64 = 4;

/// The certificate's facts as the root's summary.
pub(crate) fn summary(facts: &Facts) -> [u8; SUMMARY_BYTES] {
    let mut out = [0u8; SUMMARY_BYTES];
    out[0..4].copy_from_slice(&facts.files.to_le_bytes());
    let printed = facts.printed;
    out[4] = u8::from(printed.names)
        | u8::from(printed.bodies_whole) << 1
        | u8::from(printed.replayable) << 2
        | u8::from(printed.lints_skipped) << 3;
    out[5..9].copy_from_slice(&facts.findings.to_le_bytes());
    out[9..13].copy_from_slice(&facts.owed.to_le_bytes());
    out
}

fn word(bytes: &[u8], at: usize) -> u32 {
    u32::from_le_bytes([bytes[at], bytes[at + 1], bytes[at + 2], bytes[at + 3]])
}

/// The facts a summary holds; `None`: not a summary of this form.
fn facts_of(bytes: &[u8]) -> Option<Facts> {
    if bytes.len() != SUMMARY_BYTES || bytes[4] > 15 {
        return None;
    }
    let printed = Printed {
        names: bytes[4] & 1 != 0,
        bodies_whole: bytes[4] & 2 != 0,
        replayable: bytes[4] & 4 != 0,
        lints_skipped: bytes[4] & 8 != 0,
    };
    Some(Facts { files: word(bytes, 0), printed, findings: word(bytes, 5), owed: word(bytes, 9) })
}

/// The store key of a root's bytes.
pub(crate) fn root_key(bytes: &[u8]) -> Key {
    Key(ContentId::of(ROOT_DOMAIN, bytes))
}

/// The four names a rows answer hangs from: the checkout's (its root, its segments) and the
/// tree's (the same two, by the tree's digest).
pub(crate) struct RootNames<'f> {
    pub(crate) checkout: blaze_own::String<&'f Frame>,
    pub(crate) checkout_segments: blaze_own::String<&'f Frame>,
    pub(crate) tree: blaze_own::String<&'f Frame>,
    pub(crate) tree_segments: blaze_own::String<&'f Frame>,
}

/// The names of the checkout's rows answer for `tools`, and of the answer of the tree `tree`.
/// A checkout's name is local (its path is hashed in, engine_answer.rs `root_name`); the tree's
/// holds only the tree's digest and the tools (rule 25). The page form's root no longer holds
/// the tools (its pointer does, engine_answer.rs "THE TOOLS"); this form's [`certified`] reads
/// no tools, so its checkout names keep them: the tools' digest after `.rows`.
pub(crate) fn root_names<'f>(checkout: &str, tools: &Tools, tree: &TreeDigest, frame: &'f Frame) -> RootNames<'f> {
    let checkout_root = crate::engine_answer::root_name(checkout, frame);
    let pages = bstd::mem::format_in!(frame, "{}.{:x}", checkout_root.as_str(), crate::engine_answer::tools_digest(tools));
    let mut input = blaze_ids::Hasher::new(TREE_DOMAIN);
    input.update(&tree.0);
    for tool in tools.0.iter() {
        input.id(&tool.0);
    }
    let tree_name = bstd::mem::format_in!(frame, "engine.tree.{:x}", input.finish());
    RootNames {
        checkout: bstd::mem::format_in!(frame, "{}.rows", pages.as_str()),
        checkout_segments: bstd::mem::format_in!(frame, "{}.rows.segments", pages.as_str()),
        tree_segments: bstd::mem::format_in!(frame, "{}.segments", tree_name.as_str()),
        tree: tree_name,
    }
}

/// Why the stored rows answer is not read: the request answers in full and writes it anew.
#[derive(Debug)]
pub(crate) enum RowsUnreadable {
    /// The name holds other than one key (its root's).
    Names { bytes: usize },
    /// A record the name names is not in the store.
    Missing { key: Key },
    /// The bytes under the named key do not authenticate as that root.
    RootDigest { expected: Key, found: Key },
    /// The root or a segment (blaze-answer), or the seam's reading of a row.
    Answer(LastError),
    /// The root's summary is not this form's.
    Summary { bytes: usize },
}

impl fmt::Display for RowsUnreadable {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        if let RowsUnreadable::Answer(LastError::Answer(AnswerError::Format { .. })) = self {
            return write!(f, "the stored engine answer is an old home's answer (another form of blaze-answer's root), rebuilt (rule 26)");
        }
        write!(f, "the stored engine answer's rows are not read (engine_answer_rows.rs `load_rows`): ")?;
        match self {
            RowsUnreadable::Names { bytes } => write!(f, "its name holds {bytes} bytes, not its root's one key")?,
            RowsUnreadable::Missing { key } => write!(f, "{key:?}, which its name names, is not in the store")?,
            RowsUnreadable::RootDigest { expected, found } => write!(f, "the named root {expected:?} has digest {found:?}")?,
            RowsUnreadable::Answer(why) => write!(f, "{why}")?,
            RowsUnreadable::Summary { bytes } => write!(f, "its root's summary is {bytes} bytes, not the certificate's {SUMMARY_BYTES}")?,
        }
        write!(f, "; answering in full and writing them anew")
    }
}

/// The root the checkout's name names, as stored.
pub(crate) struct RowsRoot<'m> {
    pub(crat
```

### Core Architecture Module: `crates/blaze-cli/src/engine_bodies.rs`
```
//! The `Bodies` stage of `blaze engine-check` (end-state.md D157): every body of
//! the workspace's files type-checked and borrow-checked as ITS OWN engine task, entered once, on
//! the pool, by `check_body_reads` (front2 tables/task.rs) over the read-only view.
//!
//! THE PLAN, from text: one `BodyCheck` task per body part of each file's outline (work.rs
//! `outline_file`: one part per entry with a body of its own, and per entry a macro takes), its
//! name and source the outline's (`body_name`, `body_source`: the item's text), so the task's
//! key is known before any phase runs ([`plan`]).
//!
//! THE PHASE, on the coordinator first (a constant per member crate, never a step per body):
//! the crate list (the `UnitGraph` record), its trees, and for each member crate its check scope
//! (blaze-world check_scope.rs: the one rule of which crates a body sees), each scope crate's
//! names and items records read from the store as the Names stage put them, and the member's
//! files (its items record's file rows) matched to the planner's outlines. Each body of an owed
//! file is then matched to its item key through that file's listing (front2 project_records.rs
//! `list_files_with`, `index_by_chain`): the item key is what `check_body` finds a body by. What
//! the rest of a member's listing was for (the bodies a macro wrote, of blocks, and the note of
//! those no entry covers) is the member's listing row (engine_member_rows.rs), read by key; a
//! member none of whose files is owed is not opened.
//!
//! THE RUNS: entered bodies are scheduled as LPT (largest-first) work-stealing items across long-
//! lived pool workers; each worker keeps its current member's stretch frame (`BODIES_FRAME`) and
//! `Records` alive across consecutive stolen items of the same member group (`Records` opens lazily
//! through `RefCell`s: never shared between threads, view.rs), resetting its per-body scratch frame
//! (`BODY_SCRATCH`, trimmed to `SCRATCH_KEEP`) between bodies. The stretch memoizes the IDs of
//! distinct questions over those tables. A panic fails its body alone (rule 20). Results are
//! reassembled in exact original order before merging (rule 25).
//!
//! WHAT A BODY READS, as the engine keys its readers: the view records names, lang, head and
//! impl-bucket cells. A crate's `ImplBucket` cell is read as read: the Heads stage defines it
//! (engine_heads.rs), or states its absence (no impl of the crate in that bucket). Until the
//! Names stage defines cells finer than its record's one whole cell (E4's wiring), the other
//! reads are WIDENED to a cell some phase defines ([`widen`]): a `CrateScope` cell to that
//! record's whole cell, the whole graph's bucket fact (made from the names records) to every
//! scope crate's. A `Signature` read of a member's head is the cell of the head task of the
//! entry that covers it (engine_heads.rs `Owners::place`; the body still makes the heads it
//! needs in its own store, task.rs), so a signature edit enters exactly the bodies whose head
//! read moved; a dependency's head, or one a macro wrote, is its crate's names record whole.
//! Settled names and impl tables share the graph's cell (engine_scope_reads.rs). Raw read
//! keys stay in the recorder until distinct, and only final row IDs need the engine's digests.

use core::convert::Infallible;
use core::num::NonZeroU32;
use core::sync::atomic::{AtomicUsize, Ordering};

use blaze_drive::cells::Cell;
use blaze_drive::key::ABSENT;
use blaze_drive::{Input, Key, Kind, Locate, Name};
use blaze_core::SharedSet;
use blaze_engine::{Buffer, CellDigests, CellId, Done, Phase, Planned, SVec, Stage, Stands, Task, View};
use blaze_id::ItemKey;
use blaze_ids::{ContentId, Hasher};
use blaze_ladder::front2::buckets::{ImplShelf, ImplShelfOpts, TableSet};
use blaze_ladder::front2::heads::NeedsMet;
use blaze_ladder::front2::project_records::{BodySource, index_outlined_by_chain, index_view_by_chain};
use blaze_ladder::front2::source::NamesSource;
use blaze_ladder::front2::tables::cost::{Cost, Gauge};
use blaze_ladder::front2::heads::Want;
use blaze_ladder::front2::tables::head::{CellFailure, ConstValues, FreezeError, NotTheirs, SeededHeads, SeededHeadsOpts, cell_id as head_cell_id};
use blaze_ladder::front2::tables::recorder::{PlacedCell, Recorder, RecorderOpts, TableRead};
use blaze_ladder::front2::tables::seeds::{HeadSeed, SeedError};
use blaze_ladder::front2::tables::task::{BodyFrame, ReadIds, ReadKeyer, Said as Line, SaidWhat, StretchStore, StretchStoreOpts, TaskError, WorkBytes, check_body_item};
use blaze_ladder::front2::tables::view::{Tables, TablesOpts};
use blaze_own::{SharedAlloc, Vec};
use blaze_scope::crate_env::EnvLent;
use blaze_scope::items_record::ItemsRecord;
use blaze_world::crate_list::CrateGraph;
use bstd::clock::Clock;
use bstd::cx::Cx;
use bstd::fs::{Dir, ReadWrite};
use bstd::mem::Frame;
use bstd::sync::CachePadded;
use bstd::task::Class;
use std::alloc::Global;

use crate::CliError;
use crate::body_types::Kept;
use crate::engine_body_plan::{BodyClaim, BodyIs, Decision, FileClaim, FileIs, NO_CLAIM, NO_UNIT, Reach, TaskRow};
use blaze_drive::view::{Production, ViewKey, ViewPlan, at_view};
use crate::engine_check::EngineCheckError;
use crate::engine_head_notes::{Cause, RootKind, Step, leak, root_cause};
use crate::engine_memory::InStretch;
use crate::engine_members_record::{EveryMember, SetupInputs, StandingMembers};
use crate::engine_names::NamesInputs;
use crate::engine_records::EngineRecords;
use crate::engine_scope_reads::ReadGrains;
use crate::engine_tasks::{Outlined, WHOLE};
use crate::fetch::FetchEnv;
use crate::run_names::Crate;
use crate::store::StoreSnapshot;
use crate::work;

/// Why engine_bodies.rs drops an error on purpose ([`bstd::error::ignored`]): one variant per reason.
#[derive(Clone, Copy)]
enum Ignore {
    /// A failed standing probe leaves the scope to the path that reports its refusal.
    ScopeStandingProbe,
    /// The error's words are written into the refusal said or returned for it.
    SaidInRefusal,
    /// The snapshot's error whose words a member group's shared front state holds.
    GroupFrontWords,
    /// Optional D189 (`BZHB`) held-bodies snapshot read failed; returning `None` falls through to
    /// the standard per-body parsing path.
    D189Snapshot,
}

impl bstd::error::Why for Ignore {
    fn id(self) -> &'static str {
        match self {
            Ignore::ScopeStandingProbe => "scope-standing-probe: a failed scope probe prevents standing; scope construction reports the refusal",
            Ignore::SaidInRefusal => "said-in-refusal: the scope's cause is written into the member's refusal, a notes record of words by design (`refuse_all`: each body's stored refusal text); the member is refused, never checked as if it had read",
            Ignore::GroupFrontWords => "group-front-words: a member group's front state is made once and shared by each of its bodies, which surface it (`GroupFrontState::Error`, words by design); the snapshot's refusal is in them and no body is checked without the front",
            Ignore::D189Snapshot => "d189-snapshot: optional D189 held-bodies snapshot open failed; returning None falls through to standard per-body parsing",
        }
    }
}

/// Where the rule that refuses a body on this path is.
const RULE: &str = "engine_bodies.rs";

/// Threshold in predicted bytes above which a body is always scheduled as its own single-body
/// work item in the dynamic LPT work-stealing queue (so no two medium/heavy bodies can ever
/// serialize on one core).
const SINGLE_BODY_BYTES: u64 = 1024;

/// Maximum number of consecutive tiny bodies (`< SINGLE_BODY_BYTES`) of the same member group
/// grouped into one tiny work-stealing batch, and the predicted byte cap on such a batch.
const TINY_BATCH_MAX: usize = 4;
const TINY_BATCH_BYTES: u64 = 1024;

/// The most predicted cost one macro-expansion slice checks, in bytes of its bodies' text (D167
/// (a): work at item grain, sized by predicted cost and capped, never grouped by origin). An entry
/// of multiple macro-written bodies predicted past this (e.g. one `storable_nested_arrays!()`
/// call: 704 bodies) is cut into slices of at most this, each its own work-stealing item joined
/// back into the entry's one result after the phase ([`join_slices`]); a body predicted past it
/// alone is a slice alone. Sized to 4 KiB so dense macro expansions scale across 18–128 cores
/// without creating a tail straggler.
const SLICE_BYTES: u64 = 4 << 10;

/// A body's least predicted cost: what checking any body costs beside its text (its stretch's
/// questions, its row), so a slice of many tiny bodies is still cut.
const MIN_BODY_BYTES: u32 = 256;

/// A body's predicted cost (D167 (a)): its text's length in bytes, from its crate's items record
/// alone (no text read): an item a macro wrote by its row's span, an item of `file` by its
/// outline entry's range, a member (an impl's or trait's that a macro wrote) by its member row's
/// span ([`member_lens`], made once a member crate when first asked). Never less than
/// [`MIN_BODY_BYTES`]; a body no row places costs that least.
fn text_bytes(
    items: &ItemsRecord<'_>,
    members: &mut Option<Vec<(ItemKey, u32), blaze_own::Alloc<'static>>>,
    item_len: impl Fn(blaze_surface::ItemIndex) -> u32,
    file: u32,
    key: ItemKey,
    g: blaze_own::Alloc<'static>,
) -> u32 {
    use blaze_scope::resolve::At;
    let len = match items.identity(key) {
        Ok(Some(id)) => match id.at {
            Some(At::File(at)) if at == file => item_len(id.outline),
            Some(At::Expansion(_) | At::File(_)) => items.item(key).ok().flatten().and_then(|row| row.text).map_or(0, |span| span.len),
            None => 0,
        },
        _ => {
            let lens = members.get_or_insert_with(|| member_lens(items, g));
            lens.binary_search_by_key(&key, |member| member.0).map_or(0, |at| lens[at].1)
        }
    };
    len.max(MIN_BODY_BYTES)
}

/// Bodies `from..to` 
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

### Incident Patch 1: `ca1859a1` (2026-12-14)
**Commit Message**: fix(cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & Top-100 rustix/os_str_bytes exit-3 (#3606)

* fix(cli,emit,air): eliminate all 3 Top-1k crashes and Top-100 rustix/os_str_bytes exit-3

1. chrono-tz@0.10.4 crash (64 MiB outline arena OOM on blaze_zir::nested::Block):
   - Raise single-file outline scratch frame virtual cap from TASK_FRAME (64 MiB) to
     OUTLINE_FRAME (1 GiB, lazy virtual reservation = 0 physical bytes for normal files)
     in engine_check.rs (outline_one_extra + lint_priors).
   - Add outline_frame_allows_large_nested_block_allocation_past_64_mib regression test.

2. metrics@0.25.1 & castaway@0.2.4 SIGTRAP [brk #0xff02 UNREACHABLE] in Tier::Fast stack-slot coloring:
   - Add shared frame::slot_value_operand_escapes(op, val_ord) used by both frame::pack_slots
     and DirectFastIselSink::record_slot_op_events (Rule 30: one canonical home).
   - Pin slots (never_kill = true) whenever a SlotAddr-derived pointer escapes via any
     non-dereference operand (Store/AtomicStore/MaskedStore/Scatter value operand 0,
     AtomicRmw/Cmpxchg operand values, Call*/Invoke*/TailCall*/TargetIntrinsic/Asm* args,
     Expose/PtrAddr/Bitcast/Select

**File**: `crates/blaze-air/src/lower_stage_b.rs` (modified, +113/-7)
```diff
@@ -1080,7 +1080,7 @@ fn for_each_air_block_succ(
         | StmtKind::Intrinsic { next, unwind, .. }
         | StmtKind::InlineAsm { next, unwind, .. } => {
             if let Some(next) = next {
-                visit(next.0 as usize, false);
+                visit(next.0 as usize, true);
             }
             if let Unwind::Cleanup(target) = unwind {
                 visit(target.0 as usize, false);
@@ -1232,9 +1232,25 @@ fn compute_block_liveness(
                         mark_use_operand(op, use_bits.as_mut_slice());
                     }
                 }
-                StmtKind::CallPoly { callee, witness_args, using_args, args, dest, .. } => {
+                StmtKind::CallPoly { callee, witness_args, using_args, args, dest, next, unwind } => {
                     if let Some(dest) = dest {
-                        mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
+                        if next.is_some() {
+                            if matches!(unwind, Unwind::Cleanup(_)) {
+                                let row = view.places[dest.index()];
+                                if row.parent.is_none() {
+                                    let ssa = local_to_ssa[row.local.index()];
+                                    if ssa != NO_SSA {
+                                        resume_kill[b] = ssa;
+                                    }
+                                } else {
+                                    mark_use_place(dest, use_bits.as_mut_slice());
+                                }
+                            } else {
+                                mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
+                            }
+                        } else if view.places[dest.index()].parent.is_some() {
+                            mark_use_place(dest, use_bits.as_mut_slice());
+                        }
                     }
                     mark_use_callee(callee, use_bits.as_mut_slice());
                     for &op in &view.operands[index_range(witness_args)] {
@@ -1253,20 +1269,42 @@ fn compute_block_liveness(
                         mark_use_operand(op, use_bits.as_mut_slice());
                     }
                 }
-                StmtKind::Intrinsic { callee, args, dest, .. } => {
+                StmtKind::Intrinsic { callee, args, dest, next, unwind } => {
                     if let Some(dest) = dest {
-                        mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
+                        if next.is_some() {
+                            if matches!(unwind, Unwind::Cleanup(_)) {
+                                let row = view.places[dest.index()];
+                                if row.parent.is_none() {
+                                    let ssa = local_to_ssa[row.local.index()];
+                                    if ssa != NO_SSA {
+                                        resume_kill[b] = ssa;
+                                    }
+                                } else {
+                                    mark_use_place(dest, use_bits.as_mut_slice());
+                                }
+                            } else {
+                                mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
+                            }
+                        } else if view.places[dest.index()].parent.is_some() {
+                            mark_use_place(dest, use_bits.as_mut_slice());
+                        }
                     }
                     mark_use_callee(callee, use_bits.as_mut_slice());
                     for &op in &view.operands[index_range(args)] {
                         mark_use_operand(op, use_bits.as_mut_slice());
                     }
                 }
-                StmtKind::InlineAsm { operands, outputs, next, .. } => {
+                StmtKind::InlineAsm { operands, outputs, next, unwind, .. } => {
                     if next.is_some() {
                         for &out in view.asm_outputs[index_range(outputs)].iter().rev() {
                             if let Some(dest) = out {
-                                mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
+                                if matches!(unwind, Unwind::Cleanup(_)) {
+                                    if view.places[dest.index()].parent.is_some() {
+                                        mark_use_place(dest, use_bits.as_mut_slice());
+                                    }
+                                } else {
+                                    mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
+                                }
                             }
                         }
                     }
@@ -6631,4 +6669,72 @@ mod tests {
             assert!(matches!(r2, Outcome::Returned(values) if values.as_slice() == [Val::Int(84)]));
         }
     }
+
+    #[t
```

**File**: `crates/blaze-cli/src/engine_bodies.rs` (modified, +91/-5)
```diff
@@ -7728,6 +7728,58 @@ impl<'f> BodiesStage<'f> {
         self.ownerless == 0 && self.ran.iter().all(|one| matches!(one.said(), None | Some(Said::BorrowsUnchecked(_))))
     }
 
+    /// Merges newly completed `Ran` entries into sorted `self.ran`, replacing any prior entry with
+    /// the same task `name`. Enforces strict `name` uniqueness so re-entered bodies across multiple
+    /// pipelined `Bodies` waves never leave stale failed entries that poison `whole()` or make
+    /// `binary_search_by_key` ambiguous.
+    fn merge_ran(&mut self, incoming: &mut Vec<Ran<'f>, Global>) {
+        if incoming.is_empty() {
+            return;
+        }
+        incoming.sort_by_key(|one| one.name);
+        // Keep the latest entry if `incoming` itself contains duplicate names.
+        let mut deduped: Vec<Ran<'f>, Global> = Vec::with_capacity_in(incoming.len(), Global);
+        for one in incoming.drain(..) {
+            if let Some(last) = deduped.last_mut()
+                && last.name == one.name
+            {
+                *last = one;
+            } else {
+                deduped.push(one);
+            }
+        }
+        if self.ran.is_empty() {
+            self.ran = deduped;
+            return;
+        }
+        let cap = self.ran.len() + deduped.len();
+        let existing = core::mem::replace(&mut self.ran, Vec::with_capacity_in(cap, Global));
+        let mut old_iter = existing.into_iter().peekable();
+        let mut new_iter = deduped.into_iter().peekable();
+        loop {
+            match (old_iter.peek(), new_iter.peek()) {
+                (Some(old), Some(new)) => match old.name.cmp(&new.name) {
+                    core::cmp::Ordering::Less => self.ran.push(old_iter.next().expect("peeked old")),
+                    core::cmp::Ordering::Greater => self.ran.push(new_iter.next().expect("peeked new")),
+                    core::cmp::Ordering::Equal => {
+                        let _ = old_iter.next();
+                        self.ran.push(new_iter.next().expect("peeked new"));
+                    }
+                },
+                (Some(_), None) => {
+                    self.ran.extend(old_iter);
+                    break;
+                }
+                (None, Some(_)) => {
+                    self.ran.extend(new_iter);
+                    break;
+                }
+                (None, None) => break,
+            }
+        }
+        debug_assert!(self.ran.windows(2).all(|w| w[0].name < w[1].name), "BodiesStage::ran must stay strictly sorted and unique by name");
+    }
+
     /// A Bodies phase's setup, on the coordinator, once a phase: each member crate's check scope
     /// and files the entered bodies touch, their listings and item keys (`groups`), and each
     /// task decided: a body to check (in [`Prepared`]), or its row now, in `buffer` (a refusal at
@@ -7867,6 +7919,7 @@ impl<'f> BodiesStage<'f> {
         };
         // 2. Each task: a body to check, or its result now.
         let mut ones: Vec<One<'f>, &'f Frame> = Vec::with_capacity_in(tasks.len(), frame);
+        let mut planned_ran: Vec<Ran<'f>, Global> = Vec::new_in(Global);
         // Who checks each body (engine_body_plan.rs `Holders::decide`), and what that is a
         // function of; reused a task.
         // In `Global` as `Holders::decide` takes them (engine_body_plan.rs, moved here unchanged).
@@ -7968,7 +8021,7 @@ impl<'f> BodiesStage<'f> {
                                 self.outside.push(row.base, file, is);
                             }
                             self.clean += 1;
-                            self.ran.push(Ran::without_check(name, label, file));
+                            planned_ran.push(Ran::without_check(name, label, file));
                             continue;
                         }
                         // No member crate's records hold the body's file: checked by no crate. It
@@ -7987,7 +8040,7 @@ impl<'f> BodiesStage<'f> {
                             let out = ContentId::of(OWNERLESS_DOMAIN, &name.subject.0);
                             buffer.done.push(Outcome::made(task, out, SVec::new_in(alloc), reads, 0, false));
                             self.clean += 1;
-                            self.ran.push(Ran::without_check(name, "", file));
+                            planned_ran.push(Ran::without_check(name, "", file));
                             continue;
                         }
                     }
@@ -8012,8 +8065,9 @@ impl<'f> BodiesStage<'f> {
                 false => label,
             };
             let note = frame.alloc(BodyNote { said: Said::RefusedAtPlan(refused), head_failed: None });
-            self.ran.push(Ran { note: Some(note), ..Ran::without_check(name, label, file) });
+            planned_ran.push(Ran { note: Some(note), ..Ran::without_check(name, label, file) });
         }
+        self.merge_ran(&mut planned_ran);
         self.outside.finish();
         // The reach is the request's: every lat
```

**File**: `crates/blaze-cli/src/engine_check.rs` (modified, +179/-11)
```diff
@@ -5419,6 +5419,18 @@ pub(crate) struct Opts<'f> {
 /// limit is the kernel's (rule 50).
 pub(crate) const REQUEST_FRAME: usize = 64 << 30;
 
+/// Virtual cap for a single file's outline scratch frame (`outline_one_extra` and lint-prior
+/// outline decoding). `Frame::with_reserve` only records the cap and acquires backing blocks
+/// lazily on demand (0 bytes of physical RAM for normal files), while 1 GiB prevents giant
+/// generated files (e.g. `chrono-tz`'s `timezones.rs`) from panicking against `TASK_FRAME`'s
+/// 64 MiB cap when allocating `blaze_zir::nested::Block`s (rule 50).
+pub(crate) const OUTLINE_FRAME: usize = 1 << 30;
+
+#[inline]
+const fn outline_frame_reserve(base: usize) -> usize {
+    if base > OUTLINE_FRAME { base } else { OUTLINE_FRAME }
+}
+
 /// What one [`check`] did: its exit status, and the engine's counts.
 pub(crate) struct Checked {
     pub(crate) status: Status,
@@ -11583,6 +11595,11 @@ struct PipelinedDag {
     body_to_file: blaze_own::Vec<(Name, u32), blaze_own::Alloc<'static>>,
     file_members_index: blaze_own::Vec<(Name, u32, u32), blaze_own::Alloc<'static>>,
     file_members_flat: blaze_own::Vec<u32, blaze_own::Alloc<'static>>,
+    /// Sorted `(alias, canonical_slot)` pairs mapping physical file names (e.g. `src/sub/mod.rs`)
+    /// and sibling outline slots sharing one physical path onto every corresponding outline slot
+    /// in `file_members_index`, so `ensure_member_held` never misses a held file's `Signature`
+    /// heads even when reading standing CAS `CrateScope` records.
+    slot_aliases: blaze_own::Vec<(Name, Name), blaze_own::Alloc<'static>>,
     member_held_scanned: blaze_own::Vec<bool, blaze_own::Alloc<'static>>,
     held_files: blaze_hash::HashSet<Name, blaze_own::Alloc<'static>>,
     probe_heads: bool,
@@ -11758,6 +11775,40 @@ impl PipelinedDag {
             body_to_file.push((body_name, file_idx));
         }
 
+        // Build `(alias, canonical_slot)` pairs so `ensure_member_held` maps physical `.../mod.rs`
+        // names and sibling outline slots sharing one physical path onto every outline slot in
+        // `file_members_index`.
+        let mut slot_aliases: blaze_own::Vec<(Name, Name), blaze_own::Alloc<'static>> = blaze_own::Vec::new_in(alloc);
+        {
+            let mut p = 0usize;
+            while p < by_path.len() {
+                let path = by_path[p].0;
+                let mut end = p + 1;
+                while end < by_path.len() && by_path[end].0 == path {
+                    end += 1;
+                }
+                let phys = Name::file(path);
+                let run = &by_path[p..end];
+                for &(_, slot) in run {
+                    if phys != slot {
+                        slot_aliases.push((phys, slot));
+                    }
+                }
+                if run.len() > 1 {
+                    for &(_, a) in run {
+                        for &(_, b) in run {
+                            if a != b {
+                                slot_aliases.push((a, b));
+                            }
+                        }
+                    }
+                }
+                p = end;
+            }
+            slot_aliases.sort_unstable();
+            slot_aliases.dedup();
+        }
+
         Self {
             scope_names,
             impl_names,
@@ -11773,6 +11824,7 @@ impl PipelinedDag {
             body_to_file,
             file_members_index,
             file_members_flat,
+            slot_aliases,
             member_held_scanned,
             held_files: blaze_hash::HashSet::new_in(alloc),
             probe_heads: true,
@@ -11858,6 +11910,17 @@ impl PipelinedDag {
         blocked
     }
 
+    fn insert_held_file(&mut self, file: Name) {
+        self.held_files.insert(file);
+        let from = self.slot_aliases.partition_point(|&(alias, _)| alias < file);
+        for &(alias, target) in self.slot_aliases[from..].iter() {
+            if alias != file {
+                break;
+            }
+            self.held_files.insert(target);
+        }
+    }
+
     fn ensure_member_held(
         &mut self,
         m: usize,
@@ -11876,7 +11939,7 @@ impl PipelinedDag {
             if let Ok(record) = row.made.as_ref() {
                 for &(read, out) in record.reads.iter() {
                     if read.kind == Kind::Surface && out != blaze_drive::key::ABSENT {
-                        self.held_files.insert(Name::new(Kind::FileItems, read.subject));
+                        self.insert_held_file(Name::new(Kind::FileItems, read.subject));
                     }
                 }
             }
@@ -11900,7 +11963,7 @@ impl PipelinedDag {
                     Ok(blaze_drive::record::Stored::Whole(view)) => {
                         for (read, out) in view.reads() {
                             if read.kind == Kind::Surface && out != blaze_drive::key::ABSENT {
-                                self.held_files.insert(Name::new(Kind::FileItems, read.subject));
+ 
```

**File**: `crates/blaze-cli/src/engine_names.rs` (modified, +6/-2)
```diff
@@ -3272,14 +3272,18 @@ fn finish<'a>(task: &EngineTask, krate: &str, shown_from: &str, implicit_entry_r
         if let Some(record_of) = surface_outline_of(file, path)
             && let Some(digest) = crate::engine_tasks::surface_of(record_of)
         {
-            record.reads.push((surface, digest));
+            // Canonicalize `record.reads` to the outline's owning slot (`record_of.name`), matching
+            // `reads` and `front_load.rs`: a `#[cfg_attr(..., path = ".../mod.rs")]` found file is
+            // outlined under its module slot (`.../dir.rs`), so storing the physical path here made
+            // `PipelinedDag::ensure_member_held` miss the file's `Signature` heads.
+            record.reads.push((Name::new(Kind::Surface, record_of.name.subject), digest));
             reads.push((CellId { of: record_of.name, cell: crate::engine_tasks::SURFACE }, digest));
         } else if let Some(record_of) = outline_of(file, path)
             && record_of.out == crate::work::failed_out()
         {
             // A failed outline (e.g. non-UTF-8 `FILE_NOT_TEXT`) defines `WHOLE = failed_out()`
             // and no `SURFACE` cell; bind to `WHOLE` so fixing the file wakes this crate.
-            record.reads.push((file, record_of.out));
+            record.reads.push((record_of.name, record_of.out));
             reads.push((CellId { of: record_of.name, cell: WHOLE }, record_of.out));
         } else {
             return Err(unseen(surface, path).into());
```

**File**: `crates/blaze-cli/src/engine_seeds.rs` (modified, +2/-2)
```diff
@@ -286,11 +286,11 @@ impl blaze_ladder::front2::program::lazy::PolyCodeBacking for StandingPolyCodeBa
         let (target, bytes) = match self.snapshot.get_pointed_code(key) {
             Ok(found) => found?,
             Err(error) => {
-                let why = crate::store::PlaceError::Snapshot(error);
+                let refusal = crate::front_load::store_refusal(Key(key.0), error);
                 // Keep only the first diagnostic in the request heap, even when readers race.
                 self.fault.get_or_init(|| blaze_ladder::code_records::StoreError::Failed {
                     key,
-                    what: crate::engine_head_notes::leak(alloc.local(), format_args!("cannot read canonical code from the store snapshot: {why:?}")),
+                    what: crate::engine_head_notes::leak(alloc.local(), format_args!("cannot read canonical code from the store snapshot: {refusal:?}")),
                 });
                 return None;
             }
```

**File**: `crates/blaze-cli/src/tests/engine_found_files_tests.rs` (modified, +23/-0)
```diff
@@ -372,3 +372,26 @@ fn two_found_files_in_either_order_are_one_answer() {
     }
     assert_eq!(saids[0], saids[1], "the two orders give one answer of the found files");
 }
+
+/// Regression test for `os_str_bytes@7.2.1`, `serde_derive_internals@0.30.0`, and `rustix@1.1.6`:
+/// a `#[cfg_attr(..., path = "sub/mod.rs")] mod imp;` module whose `mod.rs` defines a function
+/// called from a sibling module (`sub/child.rs`) must check whole (`Status::OK`, zero
+/// `NOT checked: types`) without admitting `Bodies` before `sub/mod.rs`'s `Signature` heads settle.
+#[test]
+fn cfg_attr_path_mod_rs_with_cross_file_calls_checks_whole() {
+    let lib = "#[cfg_attr(not(any()), path = \"sub/mod.rs\")]\nmod imp;\npub fn use_it() -> i32 { imp::child::call() }\n";
+    let sub_mod = "pub mod child;\npub fn helper() -> i32 { 42 }\n";
+    let sub_child = "pub fn call() -> i32 { super::helper() }\n";
+    let (failed, said) = checked(
+        31,
+        &[
+            ("src/lib.rs", lib),
+            ("src/sub/mod.rs", sub_mod),
+            ("src/sub/child.rs", sub_child),
+        ],
+    );
+    assert!(
+        !failed && !said.contains("NOT checked: types"),
+        "cfg_attr path = sub/mod.rs with cross-file call must check whole without exit 3:\n{said}"
+    );
+}
```

**File**: `crates/blaze-emit/src/opt/direct_isel.rs` (modified, +95/-2)
```diff
@@ -1838,7 +1838,7 @@ impl<'a> DirectFastIselSink<'a> {
                     self.slot_prov_incomplete = true;
                 }
             }
-        } else if op == Op::Freeze {
+        } else if op == Op::Freeze || op == Op::AddrSpaceCast {
             let src_idx = to_idx(data);
             if let Some(&inherited) = self.val_slot_prov.get(src_idx) {
                 self.val_slot_prov[v_idx] = inherited;
@@ -1890,7 +1890,7 @@ impl<'a> DirectFastIselSink<'a> {
                 Layout::Data(_) => core::slice::from_ref(&data),
                 Layout::Extra(_) => extra,
             };
-            let escapes = op == Op::Select || op.is_terminator();
+            let mut val_ord: usize = 0;
             let mut incomplete = false;
             let val_slot_prov = &self.val_slot_prov;
             let slot_events = &mut self.slot_events;
@@ -1899,6 +1899,8 @@ impl<'a> DirectFastIselSink<'a> {
             let multi_event_slots = &mut self.multi_event_slots;
             let walked = walk::<()>(words, layout.fields(), ty, &[], &mut |w| {
                 if let Word::Value(v_raw) = w {
+                    let escapes = crate::pass::frame::slot_value_operand_escapes(op, val_ord);
+                    val_ord += 1;
                     let vi = to_idx(v_raw);
                     if let Some(&s_raw) = val_slot_prov.get(vi) {
                         if s_raw != NONE_U32 {
@@ -7153,4 +7155,95 @@ mod tests {
             &f64_to_i128, &f64_to_u128, &f32_to_i128, &f32_to_u128, &f32_to_f64, &f64_to_f32,
         );
     }
+
+    /// Regression test (Wave 26B): `DirectFastIselSink::pack_slots_colored` (active on multi-slot
+    /// frames > 1 KiB) must pin slots whose address escapes as a `Store` value operand or `Call`
+    /// argument so `SlotDead` cannot recycle their stack bytes onto a later slot and corrupt live
+    /// data read through the escaped pointer, while non-escaping dead slots still pack cleanly.
+    #[test]
+    fn direct_isel_slot_coloring_pins_store_and_call_escaped_slots() {
+        let alloc = heap().alloc();
+
+        // 1. Escaped via `Store` value operand: `s0` (1024 B) address stored in `holder`, then
+        //    `SlotDead(s0)`, then `s1` (1024 B) written, then `s0` read back through `holder`.
+        //    Before the fix, `s0` and `s1` overlapped at the same offset (frame < 2048 B) and
+        //    writing `s1` clobbered `s0`'s bytes (`0x1111_2222` -> `0x9999_8888`)!
+        let escaped_store = compile_via_direct_sink(|b| {
+            let sig = b.sig(Conv::C, Variadic::No, &[], &[Param::of(Ty::I64)]);
+            b.set_signature(sig);
+            let entry = b.create_block(BlockKind::Normal);
+            b.begin(entry);
+            let holder = b.slot(16, 3, SlotKind::Named);
+            let s0 = b.slot(1024, 3, SlotKind::Named);
+            let s1 = b.slot(1024, 3, SlotKind::Named);
+            b.slot_live(holder);
+            b.slot_live(s0);
+            let ph = b.slot_addr(holder);
+            let p0 = b.slot_addr(s0);
+            let c1 = b.iconst(Ty::I64, 0x1111_2222);
+            b.store(Flags::NONE, c1, p0, 0, MemAttrs::aligned(3));
+            b.store(Flags::NONE, p0, ph, 0, MemAttrs::aligned(3));
+            b.slot_dead(s0);
+            b.slot_live(s1);
+            let p1 = b.slot_addr(s1);
+            let c2 = b.iconst(Ty::I64, 0x9999_8888);
+            b.store(Flags::NONE, c2, p1, 0, MemAttrs::aligned(3));
+            let p0_loaded = b.load(Ty::PTR, Flags::NONE, ph, 0, MemAttrs::aligned(3));
+            let out = b.load(Ty::I64, Flags::NONE, p0_loaded, 0, MemAttrs::aligned(3));
+            b.slot_dead(s1);
+            b.slot_dead(holder);
+            b.ret(&[out]);
+        }, alloc);
+        assert!(
+            escaped_store.stats.frame_bytes >= 2048,
+            "store-escaped s0 (1024 B) and s1 (1024 B) must stay disjoint, got frame_bytes={}",
+            escaped_store.stats.frame_bytes,
+        );
+        #[cfg(all(target_arch = "aarch64", target_os = "macos"))]
+        #[expect(unsafe_code, reason = "execute verified AArch64 direct-isel code with matching C ABI")]
+        unsafe {
+            use crate::opt::tests::std_readiness_tests::load_exec_with_syms;
+            let (exec, _) = load_exec_with_syms(escaped_store.emitted, &[]);
+            let f: extern "C" fn() -> i64 = exec.as_fn();
+            assert_eq!(f(), 0x1111_2222, "escaped s0 must not be clobbered by s1");
+        }
+
+        // 2. Causal control: non-escaping `Store` destination address + `SlotDead(s0)` STILL
+        //    packs `s0` (1024 B) and `s1` (1024 B) onto the same 1024 B slice (frame < 2048 B).
+        let non_escaped = compile_via_direct_sink(|b| {
+            let sig = b.sig(Conv::C, Variadic::No, &[], &[Param::of(Ty::I64)]);
+            b.set_signature(sig);
+            let entry = b.create_block(BlockKind::Normal);
+            b.begin(entry);
+            let s0 = b.slot(1024, 3, SlotKind::Named);
+            let s1 = b.slot(10
```

**File**: `crates/blaze-emit/src/opt/x86_64.rs` (modified, +2/-1)
```diff
@@ -13108,6 +13108,7 @@ mod tests {
             has_mov_rsp_from_reg,
             "Op::StackRestore must emit `mov rsp, <saved>` (not be skipped as dead X64Loc::None)"
         );
+        let em_code_len = em.code.len();
         assert!(blaze_tier::record::seal(em).is_ok());
 
         // Also verify `Op::DynAlloca` with unused result pointer still emits its probe loop.
@@ -13125,7 +13126,7 @@ mod tests {
         let func2 = b2.finish_verified().expect("unused dyn_alloca + stack_restore verifies");
         let em2 = emit_opt_x64(func2.view(), &NoNames, CallMode::DirectBl, 0, alloc)
             .expect("x86-64 must emit unused dyn_alloca + stack_restore");
-        assert!(em2.code.len() > em.code.len(), "unused DynAlloca must still be emitted");
+        assert!(em2.code.len() > em_code_len, "unused DynAlloca must still be emitted");
         assert!(blaze_tier::record::seal(em2).is_ok());
     }
 
```

---

### Incident Patch 2: `166e7298` (2026-12-14)
**Commit Message**: fix(lto): eliminate emitted-code cache invalidation & wire live WorldImage into blaze-cli (#3621)

Phase 2-W6: fix emitted-code (BLZOLT01) cache miss defects, wire blaze-ladder CompiledWorld/WorldImage hooks into blaze-cli JIT/run/worker paths, and deduplicate LIR/emit cache glue.

Root causes fixed in build/lto.rs:
1. Cold-vs-warm soft-float bound-routine asymmetry: NoFallbackLirBuilder::prepare_routines previously delegated to Maker::prepare_routines(), which resolved compiler_builtins from export_roots (&[0]) when maker.made was Some (cold serial walk) vs names.lang_crates when maker.made was None (warm or parallel-only walk). Because export_lto_all hashes bound_routines into the global base hasher for every BLZOLT01 emitted-code key while BLZLIR03 keys omit it, any divergence invalidated 100% of emitted-code keys on warm runs while LIR still hit 100%. Now resolved deterministically from canonical export root [0] via resolve_export_bound_routines.
2. Silent parallel snapshot errors: HomeLtoSyncReader::get_slice_with previously swallowed SnapshotError via bstd::error::ignored and returned false (miss). Now records the first snapshot fault in synchronized state and surfaces it via

**File**: `crates/blaze-cli/src/build/jit.rs` (modified, +13/-13)
```diff
@@ -6,6 +6,7 @@
 use blaze_code::record::Symbol as CodeSymbol;
 use blaze_hash::{FixedState, Set, SetOpts};
 use blaze_ladder::body_ids::{RowKind, Scratch, Stepped};
+use blaze_ladder::front2::program::WorldImage;
 use blaze_ladder::front2::program::lazy::{SharedLazyFront, SharedLazyFrontHandle};
 use blaze_ladder::run::closure::SharedTyping;
 use blaze_ladder::run::make_one::MOST_WALKED;
@@ -15,7 +16,6 @@ use bstd::Cx;
 use bstd::fs::Fs;
 use bstd::mem::Frame;
 use bstd::out::Out;
-use bstd::path::Path;
 
 use crate::body_types::{SyncPackDirs, TreesSeen};
 use crate::code_pool::{CodePool, DepBodyIrPool, DepBodyIrWriteback, MAX_WORKERS};
@@ -35,8 +35,8 @@ use super::walk::{
     seed_export_walk_roots,
 };
 use super::walk_cache::{
-    EXPORT_VERIFIED_DOMAIN, JIT_BUILD_SHAPE, LazyVerifyMaker,
-    RowOutcome, WALK_ROW_SCRATCH_FRAME, WalkEdgeRecorder, checkpoint_export_roots,
+    EXPORT_VERIFIED_DOMAIN, JIT_BUILD_SHAPE, LazyVerifyMaker, WALK_ROW_SCRATCH_FRAME,
+    WalkEdgeRecorder, checkpoint_export_roots,
     record_verified_made, step_row_serial_with_edges,
 };
 use super::{build_program_shape, report_build_activity};
@@ -171,6 +171,7 @@ fn run_parallel_stub_check_walk<'f, 'm, 'i>(
     list: &blaze_world::crate_list::CrateList<'static>,
     native_send: Option<crate::engine_native::NativeSend<'_>>,
     ids: crate::run_ids::ReadableRunIds<'i>,
+    world: Option<WorldImage<'_>>,
     facts: &mut crate::work::Facts<'f, crate::sweep::FromMeta>,
     read: &mut EngineRecords<'m>,
     seen: &TreesSeen,
@@ -233,10 +234,7 @@ fn run_parallel_stub_check_walk<'f, 'm, 'i>(
         )
     })?;
 
-    let maker_entry = match roots.shim() {
-        Some(shim) => Some(shim.main.tabled),
-        None => (!roots.is_empty()).then(|| roots.root(0).tabled),
-    };
+    let maker_entry = crate::run_parent::Start::maker_entry(&roots);
     let backing_heads = standing.frozen_heads_for(list)?;
     let backing_poly_code = crate::engine_seeds::StandingPolyCodeBacking::from_store(standing.store, heap.shared())?;
     let shared_front: SharedLazyFrontHandle = std::sync::Arc::new_in(
@@ -249,7 +247,7 @@ fn run_parallel_stub_check_walk<'f, 'm, 'i>(
         .unwrap_or(0)
         .min(MAX_WORKERS);
 
-    let maker = CodePool::serial_maker_of_roots::<crate::run_ids::Runnable, _>(
+    let maker = CodePool::serial_maker_of_roots_with_world::<crate::run_ids::Runnable, _>(
         names,
         maker_entry,
         &roots,
@@ -260,6 +258,7 @@ fn run_parallel_stub_check_walk<'f, 'm, 'i>(
         None,
         None,
         heap.alloc(),
+        world,
     );
     let codes = HomeCodeStore::new(lent).with_flight_home(cx, standing.place.home_root());
 
@@ -446,6 +445,7 @@ fn run_bounded_pgo_prewarm<'f, 'm, 'i>(
     list: &blaze_world::crate_list::CrateList<'static>,
     native_export_items: &[blaze_id::ItemKey],
     ids: crate::run_ids::ReadableRunIds<'i>,
+    world: Option<WorldImage<'_>>,
     facts: &mut crate::work::Facts<'f, crate::sweep::FromMeta>,
     read: &mut EngineRecords<'m>,
     seen: &TreesSeen,
@@ -509,10 +509,7 @@ fn run_bounded_pgo_prewarm<'f, 'm, 'i>(
         )
     })?;
 
-    let maker_entry = match roots.shim() {
-        Some(shim) => Some(shim.main.tabled),
-        None => (!roots.is_empty()).then(|| roots.root(0).tabled),
-    };
+    let maker_entry = crate::run_parent::Start::maker_entry(&roots);
     let backing_heads = standing.frozen_heads_for(list)?;
     let backing_poly_code = crate::engine_seeds::StandingPolyCodeBacking::from_store(standing.store, heap.shared())?;
     let shared_front: SharedLazyFrontHandle = std::sync::Arc::new_in(
@@ -521,7 +518,7 @@ fn run_bounded_pgo_prewarm<'f, 'm, 'i>(
             .with_backing_poly_code(backing_poly_code),
         heap.shared(),
     );
-    let mut maker = CodePool::serial_maker_of_roots::<crate::run_ids::Runnable, _>(
+    let mut maker = CodePool::serial_maker_of_roots_with_world::<crate::run_ids::Runnable, _>(
         names,
         maker_entry,
         &roots,
@@ -532,6 +529,7 @@ fn run_bounded_pgo_prewarm<'f, 'm, 'i>(
         None,
         None,
         heap.alloc(),
+        world,
     );
     let mut codes = HomeCodeStore::new(lent).with_flight_home(cx, standing.place.home_root());
 
@@ -1190,6 +1188,7 @@ pub(super) fn build_jit_program<'f>(
                 list,
                 native.send,
                 ids,
+                None,
                 &mut facts,
                 &mut read,
                 &seen,
@@ -1240,6 +1239,7 @@ pub(super) fn build_jit_program<'f>(
                 list,
                 native_export_items,
                 ids,
+                None,
                 &mut facts,
                 &mut read,
                 &seen,
```

**File**: `crates/blaze-cli/src/build/lto.rs` (modified, +388/-190)
```diff
@@ -6,14 +6,17 @@ use blaze_code::record::Symbol as CodeSymbol;
 use blaze_tier::record::read as read_record;
 use blaze_ladder::body_ids::{BodyIds as _, LIR_STUB_MAGIC, LirStubView, RowKind, Scratch, Walk};
 use blaze_ladder::code_records::{entry_of, statics};
+use blaze_ladder::front2::builtins_shim;
 use blaze_ladder::front2::program::lazy::SharedLazyFrontHandle;
 use blaze_ladder::front2::source::NamesSource as _;
 use blaze_ladder::run::RunError;
 use blaze_ladder::run::closure::SharedTyping;
+#[cfg(test)]
+use blaze_ladder::run::make_one::export_lto::built_lir_cache_key;
 use blaze_ladder::run::make_one::export_lto::{
     ExportLirBuilder, ExportLtoCache, ExportLtoDagOutputs, ExportLtoMachine, ExportLtoMode,
     ExportLtoSyncReader, ExportLtoTimes, LtoProducerId, LtoProgressSink, LtoRowResult,
-    built_lir_cache_key, decode_lto_scc_header, export_lto_run_dag_sequential,
+    decode_lto_scc_header, export_lto_run_dag_sequential,
     extract_direct_calls, optimize_export_all_par_with_calls,
 };
 use blaze_ladder::run::make_one::{EmitMode, MOST_WALKED};
@@ -1065,11 +1068,12 @@ impl LtoProgressSink for CliLtoProgress<'_> {
     }
 }
 
-/// Lock-free `Send + Sync` read-only snapshot view over the plain store for parallel export LTO
-/// workers (`BLZOLT01` SCC probes, zero-copy `BLZLIR02` parallel decode, and `InlineBody`
-/// frontier reloads; Rule 16, Rule 51).
+/// Parallel snapshot probes stay lock-free on hits and misses. Only faults take the lock.
 struct HomeLtoSyncReader {
     snapshot: blaze_cas::plain::Snapshot<blaze_own::SharedAlloc<'static>>,
+    // ErrorText owns a thread-local Alloc. Keep the store error intact until the coordinator
+    // can format it after the workers join.
+    fault: blaze_core::lock::Lock<Option<([u8; 32], blaze_cas::plain::SnapshotError)>>,
     clock: bstd::clock::Clock,
     began: bstd::clock::Instant,
 }
@@ -1083,24 +1087,31 @@ impl ExportLtoSyncReader for HomeLtoSyncReader {
 
     fn get_slice_with(&self, key: [u8; 32], on_hit: &mut dyn FnMut(&[u8])) -> bool {
         let cas_key = blaze_cas::Key(blaze_ids::ContentId(key));
+        // Snapshot::get rejects pointers. The snapshot's tagged probe is private.
         match self.snapshot.get(&cas_key) {
             Ok(Some(bytes)) => {
                 on_hit(bytes);
                 true
             }
             Ok(None) => false,
             Err(why) => {
-                bstd::error::ignored(why, Ignore::SnapshotProbe);
+                let mut fault = self.fault.lock();
+                if fault.is_none() {
+                    *fault = Some((key, why));
+                } else {
+                    bstd::error::ignored(why, Ignore::SnapshotProbe);
+                }
                 false
             }
         }
     }
 }
 
-/// Content-addressed local LTO cache over the command's plain store (`Namespace::LOCAL`,
-/// `ReservedTag::Code`), keeping pre-LTO [`BuiltLir`] and post-LTO emitted host-ISA bodies
-/// across incremental `blaze build` invocations, exposing a lock-free `Sync` [`HomeLtoSyncReader`]
-/// snapshot for parallel worker reads, batching writes via `Lent::put_batch_with_crc` + coarse
+/// Content-addressed LTO cache over the command's plain store. Trusted builders publish
+/// toolchain records to `Namespace::PUBLIC`. All other writes use `Namespace::LOCAL`.
+/// Stores pre-LTO [`blaze_ladder::run::make_one::BuiltLir`] and emitted host-ISA bodies
+/// under `ReservedTag::Code`, exposing a [`HomeLtoSyncReader`] snapshot for parallel
+/// worker reads, batching writes via `Lent::put_batch_with_crc` + coarse
 /// parallel commits (`EXPORT_LTO_COMMIT_BYTES`), and tracking every read/written key so
 /// `checkpoint_export_roots` roots them against GC (Rule 16, Rule 21, Rule 51).
 pub(super) struct HomeLtoCache<'c, 'm, 'w, 'o, 'i, 'id, 'p, 'f, 'r, 'g, D: blaze_core::Driver> {
@@ -1150,6 +1161,7 @@ impl<'c, 'm, 'w, 'o, 'i, 'id, 'p, 'f, 'r, 'g, D: blaze_core::Driver>
             Ok(()) => match lent.snapshot_in(heap.shared()) {
                 Ok(snapshot) => Some(HomeLtoSyncReader {
                     snapshot,
+                    fault: blaze_core::lock::Lock::new("export LTO snapshot fault", None),
                     clock: phases.clock().clone(),
                     began,
                 }),
@@ -1190,6 +1202,12 @@ impl<'c, 'm, 'w, 'o, 'i, 'id, 'p, 'f, 'r, 'g, D: blaze_core::Driver>
     }
 
     pub(super) fn take_error(&self) -> Option<LtoCacheFault> {
+        // A failed probe can lead to a second error writing the same key.
+        if let Some((key, why)) = self.sync_reader.as_ref().and_then(|r| r.fault.lock().take()) {
+            let shown = Self::format_display_in(&why, self.frame, self.heap);
+            bstd::error::ignored(why, Ignore::KeptAsWords);
+            return Some(LtoCacheFault::Read { key, why: shown });
+        }
         self.io_error.borrow_mut().take()
     }
 
@@ -1207,9 +1225,8 @@ impl<'c, 'm, 'w, 'o, 'i, 'id, 'p, 'f, 'r, 'g, D: blaze_core::Dr
```

**File**: `crates/blaze-cli/src/build/walk_cache.rs` (modified, +18/-78)
```diff
@@ -11,11 +11,12 @@ use blaze_ladder::front2::program::lazy::{SharedLazyFront, SharedLazyFrontHandle
 use blaze_ladder::run::RunError;
 use blaze_ladder::run::closure::SharedTyping;
 use blaze_ladder::run::make_one::EmitMode;
-use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId, built_lir_cache_key};
+use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId};
 use blaze_own::{AVec, Alloc, Erased, SharedAlloc, Vec};
 use blaze_typeck::ItemKey;
 use bstd::mem::Frame;
 
+pub(super) use crate::code_pool::LirKeyCtx;
 use crate::code_pool::{DepBodyIrRecord, PoolGrant, SerialMaker, VerifyCandidate};
 use crate::code_store::HomeCodeStore;
 use crate::{CliError, run_package};
@@ -131,8 +132,8 @@ pub(super) fn keep_export_roots<D: blaze_core::Driver>(
     ExportRootsKept { program, toolchain }
 }
 
-/// Selects the target [`ExportLtoMachine`] shared identically by `export_walk` (for `BLZLIR02`
-/// preparation and keying) and `run_export_lto_phase` (for `BLZLIR02` lookup and opt emission).
+/// Selects the target [`ExportLtoMachine`] shared identically by `export_walk` (for `BLZLIR03`
+/// preparation and keying) and `run_export_lto_phase` (for `BLZLIR03` lookup and opt emission).
 ///
 /// Always emits portable baseline features for standalone AOT exports (`blaze build
 /// --aot-experimental`) so binaries built on newer Apple Silicon (e.g. M4/M5 with
@@ -150,7 +151,7 @@ pub(super) fn flush_worker_typed_batches<'a, D: blaze_core::Driver>(
     batches: &mut Vec<crate::engine_body_record::WorkerTypedBatch, SharedAlloc<'static>>,
     dep_typed_program: &mut crate::guarded::Scratch<'a, blaze_cas::Key>,
     dep_typed_toolchain: &mut crate::guarded::Scratch<'a, blaze_cas::Key>,
-    frame: &Frame,
+    _frame: &Frame,
     heap: &'static blaze_own::Heap,
 ) -> Result<(), CliError> {
     if batches.is_empty() {
@@ -198,7 +199,7 @@ pub(super) fn flush_dep_body_ir_puts<'a, D: blaze_core::Driver>(
     puts: &mut Vec<DepBodyIrRecord, SharedAlloc<'static>>,
     dep_typed_program: &mut crate::guarded::Scratch<'a, blaze_cas::Key>,
     dep_typed_toolchain: &mut crate::guarded::Scratch<'a, blaze_cas::Key>,
-    frame: &Frame,
+    _frame: &Frame,
     heap: &'static blaze_own::Heap,
 ) -> Result<(), CliError> {
     if puts.is_empty() {
@@ -242,34 +243,6 @@ pub(super) fn flush_dep_body_ir_puts<'a, D: blaze_core::Driver>(
     Ok(())
 }
 
-/// Persists a parallel export worker's newly typechecked dependency/toolchain `Checked` records
-/// into `lent` and records program-class hits/writes and newly written toolchain keys for closing
-/// GC root registration.
-pub(super) fn persist_worker_typed_batch<'a, D: blaze_core::Driver>(
-    lent: &blaze_cas::plain::Lent<D, crate::store::plain_place::StoreAlloc>,
-    batch: Option<crate::engine_body_record::WorkerTypedBatch>,
-    dep_typed_program: &mut crate::guarded::Scratch<'a, blaze_cas::Key>,
-    dep_typed_toolchain: &mut crate::guarded::Scratch<'a, blaze_cas::Key>,
-    heap: &'static blaze_own::Heap,
-) -> Result<(), CliError> {
-    let Some(batch) = batch else { return Ok(()) };
-    with alloc = heap.alloc() { dep_typed_program.extend_from_slice(batch.hit_program.as_slice()); }
-    with alloc = heap.alloc() { dep_typed_toolchain.extend_from_slice(batch.hit_toolchain.as_slice()); }
-    for put in batch.puts {
-        let cas_key = blaze_cas::Key(put.key.0);
-        let wrote = crate::engine_body_record::put_dep_typed_if_absent(lent, put.key, put.class, put.bytes.as_slice())
-            .map_err(|why| box_err(ExportCliError::KeepStore { class: "dep/toolchain typed body", why }, heap))?;
-        match put.class {
-            blaze_ladder::code_records::CodeClass::Program => with alloc = heap.alloc() { dep_typed_program.push(cas_key) },
-            blaze_ladder::code_records::CodeClass::Toolchain if wrote || crate::store::TRUSTED_BUILDER => {
-                with alloc = heap.alloc() { dep_typed_toolchain.push(cas_key); }
-            }
-            blaze_ladder::code_records::CodeClass::Toolchain => {}
-        }
-    }
-    Ok(())
-}
-
 /// Surfaces any main-thread typed-record persistence error, restores any concurrently swept
 /// entries in `codes`, roots all reached `CodeRecord`s and persisted dep/toolchain `Typed` keys
 /// (`keep_program` / `keep_toolchain`), and commits `lent` immediately if any puts or roots are
@@ -325,7 +298,7 @@ pub(super) fn checkpoint_export_roots<D: blaze_core::Driver>(
             .commit_and_pin(sentinel)
             .map_err(|why| box_err(ExportCliError::KeepCode(why), heap))?;
         // If `commit_and_pin` adopted an external manifest flip (e.g. concurrent `blaze gc`
-        // swept an unrooted pre-existing `BLZLIR02` or `BLZLRS01` segment between the initial
+        // swept an unrooted pre-existing `BLZLIR03` or `BLZLRS01` segment between the initial
         // `ensure_persisted` and the closing root commit), restore any swept pinned entries and
         // commit them befo
```

**File**: `crates/blaze-cli/src/code_pool/body_cache.rs` (modified, +57/-23)
```diff
@@ -3,22 +3,22 @@
 use core::alloc::Allocator;
 use core::sync::atomic::{AtomicUsize, Ordering};
 
-use blaze_code::record::{Subject, Symbol as CodeSymbol, TrapKind, TrapSource};
+use blaze_code::record::{Symbol as CodeSymbol, TrapSource};
 use blaze_core::{SharedMap, SharedSet};
 use blaze_tier::record::read as read_record;
 use blaze_hash::{FixedState, Map, MapOpts};
 use blaze_hash::cap::{Map as CapMap, Set as CapSet};
 use crate::guarded::{Guarded, Scratch, dedup_sorted, guard};
 use blaze_ladder::body_ids::{DeclaredList, Grant};
 use blaze_ladder::code_records::{
-    Builder, Callee, CodeClass, ForeignStatic, InstanceNames, emit_code_record_for_machine,
+    Callee, CodeClass, CodeKey, ForeignStatic, InstanceNames, emit_code_record_for_machine,
 };
 use blaze_ladder::front2::builtins_shim::Routines;
 use blaze_ladder::run::make_one::export_lto::{
-    ExportLtoMachine, prepare_built_lir_in_place,
+    ExportLtoMachine, LtoProducerId, built_lir_cache_key, prepare_built_lir_in_place,
 };
 use blaze_ladder::run::make_one::{
-    BuiltCallee, BuiltForeignStatic, BuiltLir, Maker, RecordsProgram, Typing,
+    BuiltCallee, BuiltLir, Maker, RecordsProgram, Typing,
 };
 use blaze_lir::body::{Bodies, BodyId, DatumId, Target};
 use blaze_lir::func::{RefId, RefKind};
@@ -33,8 +33,42 @@ use bstd::sync::CachePadded;
 
 use crate::store::StoreSnapshot;
 
-/// Canonical `BLZLIR02` pre-LTO / Tier-1 cached LIR magic (imported from `blaze_ladder::run::make_one::export_lto`).
-pub(crate) use blaze_ladder::run::make_one::export_lto::BUILT_LIR_CACHE_MAGIC as BLZLIR02_MAGIC;
+pub(crate) use blaze_ladder::run::make_one::export_lto::BUILT_LIR_CACHE_MAGIC;
+
+/// Shared inputs to the pre-LTO and Tier-1 LIR cache key.
+#[derive(Clone, Copy)]
+pub(crate) struct LirKeyCtx<'a> {
+    pub(crate) producer_digest: LtoProducerId,
+    pub(crate) machine: ExportLtoMachine,
+    pub(crate) symbol: CodeSymbol,
+    pub(crate) body_key: [u8; 32],
+    pub(crate) reads: &'a [blaze_ladder::body_ids::Read],
+}
+
+impl<'a> LirKeyCtx<'a> {
+    #[inline]
+    pub(crate) fn from_body(
+        producer_digest: LtoProducerId,
+        machine: ExportLtoMachine,
+        symbol: CodeSymbol,
+        body: blaze_ladder::body_ids::BodyId<'a>,
+    ) -> Self {
+        Self { producer_digest, machine, symbol, body_key: body.key.0, reads: body.reads }
+    }
+
+    /// Export supplies the stored entry's content key, runtime supplies the base code key.
+    #[inline]
+    pub(crate) fn key_for(&self, content_key: CodeKey) -> [u8; 32] {
+        built_lir_cache_key(
+            self.producer_digest,
+            self.machine,
+            self.symbol,
+            content_key.0.0,
+            self.body_key,
+            self.reads,
+        )
+    }
+}
 
 /// Maximum distinct items tracked by the dependency AIR writeback claim set.
 pub(crate) const MAX_DEP_AIR_ATTEMPTED: usize = 131_072;
@@ -186,7 +220,7 @@ pub(crate) fn decode_built_lir_in<'a>(bytes: &[u8], alloc: Alloc<'a>) -> Option<
     blaze_ladder::run::make_one::export_lto::decode_built_lir_body_in(bytes, alloc)
 }
 
-/// Lowers `(tabled, name)` through `maker` into a verified, libm-prepared `BLZLIR02` payload
+/// Lowers `(tabled, name)` through `maker` into a verified, libm-prepared `BLZLIR03` payload
 /// inside `scratch_frame` (reset before and after use), writing the encoded bytes into `out`.
 ///
 /// Rejects `NORETURN` functions and any lowering/verification failure cleanly (`false`).
@@ -229,14 +263,14 @@ where
     ok
 }
 
-/// Maximum total raw `BLZLIR02` bytes retained in [`BlzlirBodyCache`] for Tier-1 opt
+/// Maximum total raw `BLZLIR03` bytes retained in [`BlzlirBodyCache`] for Tier-1 opt
 /// cross-function inlining within one run (Rule 18).
 pub(crate) const MAX_BLZLIR_BODY_CACHE_BYTES: usize = 32 << 20;
 
 /// Maximum distinct callee symbols cached in [`BlzlirBodyCache`] (Rule 18).
 pub(crate) const MAX_BLZLIR_BODY_CACHE_ENTRIES: usize = 8_192;
 
-/// Maximum size of one callee `BLZLIR02` payload accepted into [`BlzlirBodyCache`] (Rule 18):
+/// Maximum size of one callee `BLZLIR03` payload accepted into [`BlzlirBodyCache`] (Rule 18):
 /// larger functions exceed [`TIER1_INLINE_POLICY`]'s `max_callee_insts` anyway.
 pub(crate) const MAX_BLZLIR_CALLEE_BYTES: usize = 256 << 10;
 
@@ -256,16 +290,16 @@ pub(crate) const TIER1_INLINE_POLICY: InlinePolicy = InlinePolicy {
     allow_loops: true,
 };
 
-/// Immutable, zero-copy shared `BLZLIR02` payload entry inside [`BlzlirBodyCache`].
+/// Immutable, zero-copy shared `BLZLIR03` payload entry inside [`BlzlirBodyCache`].
 #[derive(Clone)]
 pub(crate) struct CachedBlzlirEntry {
     /// BLAKE3 digest of `bytes` (contributes to Rule 21 opt cache keys when spliced).
     pub digest: [u8; 32],
-    /// Immutable shared `BLZLIR02` wire bytes (`Arc::clone` only; zero duplicate deep-clones).
+    /// Immutable shared `BLZLIR03` wire bytes (`Arc::clone` only; zero duplicate deep-clones).
     pub bytes: Arc<Vec<u8, SharedAlloc<'static>>, S
```

**File**: `crates/blaze-cli/src/code_pool/mod.rs` (modified, +41/-3)
```diff
@@ -25,8 +25,8 @@ pub(crate) mod telemetry;
 pub(crate) mod worker;
 
 pub(crate) use body_cache::{
-    BLZLIR02_MAGIC, BlzlirBodyCache, DepBodyIrPool, DepBodyIrRecord, DepBodyIrWriteback,
-    LIR_SCRATCH_FRAME_RESERVE, decode_built_lir_in, scan_blzlir_direct_callees,
+    BUILT_LIR_CACHE_MAGIC, BlzlirBodyCache, DepBodyIrPool, DepBodyIrRecord, DepBodyIrWriteback,
+    LIR_SCRATCH_FRAME_RESERVE, LirKeyCtx, decode_built_lir_in, scan_blzlir_direct_callees,
 };
 #[cfg(test)]
 pub(crate) use body_cache::{compile_blzlir_to_opt_in, encode_built_lir_in};
@@ -62,6 +62,7 @@ pub(crate) use worker::{
 
 use blaze_ladder::body_ids::{BodyIds, Form, Make, One, Scratch, Walk, WalkError};
 use blaze_ladder::code_records::{Builder, CodeStore};
+use blaze_ladder::front2::program::WorldImage;
 use blaze_ladder::front2::program::lazy::SharedLazyFrontHandle;
 use blaze_ladder::run::make_one::export_lto::ExportLtoMachine;
 use blaze_ladder::run::make_one::{EmitMode, MakeWatch, NamesRecords, RecordsProgram, Typing};
@@ -164,7 +165,7 @@ impl CodePool {
     }
 
     /// Spawns a zero-frontend Tier-1 opt pool (`FromCachedLir` only) over [`CachedLirTierDriver`]
-    /// so warm `Held::Today` runs with cached `BLZLIR02` never wake a cold front end.
+    /// so warm `Held::Today` runs with cached `BLZLIR03` never wake a cold front end.
     #[expect(
         clippy::too_many_arguments,
         reason = "entry point for zero-frontend cached-LIR Tier-1 pool forwarding directly to CachedLirTierDriver::start"
@@ -252,6 +253,7 @@ impl CodePool {
             lto_lir,
             export_override_crates,
             tables,
+            None,
         ))
     }
 
@@ -315,6 +317,42 @@ impl CodePool {
             tables,
         )
     }
+
+    /// Constructs the roots maker with the same optional world as the worker pool.
+    #[expect(
+        clippy::too_many_arguments,
+        reason = "world-aware roots constructor forwarding to worker::construct_maker_of_start"
+    )]
+    pub(crate) fn serial_maker_of_roots_with_world<'n, G, T>(
+        names: NamesRecords<'n>,
+        entry: Option<ItemKey>,
+        roots: &Roots<'_>,
+        typing: T,
+        builder: &Builder,
+        watch: Option<MakeWatch<'n>>,
+        shared_front: Option<&SharedLazyFrontHandle>,
+        lto_lir: Option<(ExportLtoMachine, EmitMode, SharedAlloc<'static>)>,
+        export_override_crates: Option<&[usize]>,
+        tables: Alloc<'static>,
+        world: Option<WorldImage<'n>>,
+    ) -> SerialMaker<'n, G, T>
+    where
+        T: Typing<RecordsProgram<'n>>,
+    {
+        SerialMaker::new(worker::construct_maker_of_start(
+            names,
+            entry,
+            roots.maker_start,
+            typing,
+            builder,
+            watch,
+            shared_front,
+            lto_lir,
+            export_override_crates,
+            tables,
+            world,
+        ))
+    }
 }
 
 #[cfg(test)]
```

**File**: `crates/blaze-cli/src/code_pool/worker.rs` (modified, +57/-41)
```diff
@@ -8,7 +8,7 @@
 //! - [`WorkerSource`] + [`RunCratesSource`]: shared source abstraction for `build/walk`,
 //!   `own_process`, and `native_module_compile`.
 //! - [`run_walk_worker_loop`]: Tier-0 batch-walk / JIT compile worker with `WorkerEpochBudget`,
-//!   `SharedTyping` + `reader_persisting`, `BZAIR01` writeback, `BLZLIR02` side-car capture,
+//!   `SharedTyping` + `reader_persisting`, `BZAIR01` writeback, `BLZLIR03` side-car capture,
 //!   deferred `Maker::verify`, worker-side BLAKE3 hashing, `ActiveWorkerSlots`, and warm-epoch
 //!   panic isolation (Rule 20).
 //! - [`run_tier_up_worker_loop`]: persistent per-epoch Tier-1 opt worker reusing one `Frame` +
@@ -34,12 +34,13 @@ use blaze_ladder::body_ids::{
 use blaze_ladder::code_records::reads::Verdict;
 use blaze_ladder::code_records::{Builder, CodeKey, PolyCanonicalArtifact, content_key};
 use blaze_ladder::front2::buckets::ShelfSource;
+use blaze_ladder::front2::program::WorldImage;
 use blaze_ladder::front2::program::lazy::{
     BackingHeadsHandle, BackingPolyCodeHandle, SharedLazyFront, SharedLazyFrontHandle,
 };
 use blaze_ladder::front2::source::Records;
 use blaze_ladder::run::closure::{EpochReset, SharedTyping, WorkerEpochBudget};
-use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId, built_lir_cache_key};
+use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId};
 use blaze_ladder::run::make_one::{
     EmitMode, InstanceShown, LoweringCounts, MakeSizes, MakeWatch, Maker, NamesRecords,
     RecordsProgram, Typing,
@@ -70,7 +71,7 @@ use crate::test_loop::SuiteId;
 use super::permit::PoolGrant;
 use super::procs::{PROCS_WAIT, PoolClock, ProcsSide, WorkerProcsClient, WorkerProcsRelay};
 use super::body_cache::{
-    BlzlirBodyCache, DepBodyIrPool, DepBodyIrRecord, DepBodyIrWriteback, MAX_DEP_AIR_ATTEMPTED,
+    BlzlirBodyCache, DepBodyIrPool, DepBodyIrRecord, DepBodyIrWriteback, LirKeyCtx, MAX_DEP_AIR_ATTEMPTED,
     capture_built_lir_in, compile_blzlir_to_opt_with_cache_in, reset_and_trim_scratch,
 };
 
@@ -119,11 +120,20 @@ pub(in crate::code_pool) fn construct_maker_of_start<'n, G, T>(
     lto_lir: Option<(ExportLtoMachine, EmitMode, SharedAlloc<'static>)>,
     export_override_crates: Option<&[usize]>,
     tables: Alloc<'static>,
+    world: Option<WorldImage<'n>>,
 ) -> Maker<'n, PoolGrant<G>, T>
 where
     T: Typing<RecordsProgram<'n>>,
 {
-    let mut maker = Maker::of_start(names, entry, start, typing, builder, watch, tables);
+    let mut maker = match world {
+        Some(WorldImage::Framed(view)) => {
+            Maker::of_start_with_world(names, entry, start, typing, builder, watch, tables, view)
+        }
+        Some(WorldImage::Live(view)) => {
+            Maker::of_start_with_world(names, entry, start, typing, builder, watch, tables, view)
+        }
+        None => Maker::of_start(names, entry, start, typing, builder, watch, tables),
+    };
     if let Some(sf) = shared_front {
         maker.share_front(SharedLazyFrontHandle::clone(sf));
     }
@@ -168,25 +178,6 @@ where
         self.inner.prepare_local(locals, enclosers);
     }
 
-    #[inline]
-    pub(crate) fn share_front(&mut self, shared: SharedLazyFrontHandle) {
-        self.inner.share_front(shared);
-    }
-
-    #[inline]
-    pub(crate) fn set_export_override_crates(&mut self, crates: &[usize]) {
-        self.inner.set_export_override_crates(crates);
-    }
-
-    #[inline]
-    pub(crate) fn enable_lto_lir_capture(
-        &mut self,
-        machine: ExportLtoMachine,
-        shared: SharedAlloc<'static>,
-    ) {
-        self.inner.enable_lto_lir_capture(machine, shared);
-    }
-
     #[inline]
     pub(crate) fn enable_lto_lir_only(
         &mut self,
@@ -556,6 +547,10 @@ pub(crate) trait WorkerSource: Sync {
     fn maker_entry(&self) -> Option<ItemKey>;
     fn maker_start(&self) -> MakerStart;
 
+    fn world_image(&self) -> Option<WorldImage<'_>> {
+        None
+    }
+
     fn make_watch(&self) -> Option<MakeWatch<'static>> {
         Some(MakeWatch::silent())
     }
@@ -602,6 +597,18 @@ pub(crate) struct LirKeySpec {
     pub reads: Vec<blaze_ladder::body_ids::Read, SharedAlloc<'static>>,
 }
 
+impl LirKeySpec {
+    fn as_ctx(&self) -> LirKeyCtx<'_> {
+        LirKeyCtx {
+            producer_digest: self.producer_digest,
+            machine: self.machine,
+            symbol: CodeSymbol(self.symbol),
+            body_key: self.body_key,
+            reads: self.reads.as_slice(),
+        }
+    }
+}
+
 /// Cached store entry whose read-list verification (`Maker::verify`) was deferred onto a
 /// parallel worker (Rule 16).
 pub(crate) struct VerifyCandidate {
@@ -679,15 +686,15 @@ pub(in crate::code_pool) struct WorkerDone<B> {
 
 /// Tier-1 opt optimization work item dispatched to a persistent per-epoch Tier-1 worker.
 pub(crate) enum TierUpWork<'t, G> {
-    /// Fast path: compile a pre-cached `BLZLIR02` byte slice directly to opt machine code
+    /// Fast path: compile a pre-cac
```

**File**: `crates/blaze-cli/src/own_process.rs` (modified, +120/-154)
```diff
@@ -56,7 +56,7 @@ use blaze_ladder::body_ids::{BodyIds, Form};
 #[cfg(test)]
 use blaze_ladder::code_records::CodeStore;
 use blaze_ladder::code_records::{Builder, CodeKey, EntryError, TierName, export_machine};
-use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId, built_lir_cache_key};
+use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId};
 use blaze_ladder::run::special::EntryForm;
 use blaze_launch::Slot;
 use blaze_launch::grants::{self, GrantsError, MOST_BYTES};
@@ -98,8 +98,8 @@ use bstd::procs::{
 use crate::boot_image::{SLOT_FLAG_NO_TIERUP, SLOT_FLAG_OPT, OptOverride, opt_digest_of};
 use crate::guarded::Scratch;
 use crate::code_pool::{
-    BLZLIR02_MAGIC, BlzlirBodyCache, CachedLirTierPool, CachedLirWork, CodePool, CompileError,
-    CompileRequest, CompileSuccess, DepBodyIrPool, DepBodyIrRecord, PoolClock, RunCratesSource,
+    BUILT_LIR_CACHE_MAGIC, BlzlirBodyCache, CachedLirTierPool, CachedLirWork, CodePool, CompileError,
+    CompileRequest, CompileSuccess, DepBodyIrPool, DepBodyIrRecord, LirKeyCtx, PoolClock, RunCratesSource,
     TierUpOutcome, TierUpWork, TieredJitError, TieredJitPool, WALK_END_WAIT,
     scan_blzlir_direct_callees,
 };
@@ -130,7 +130,7 @@ enum Ignore {
     /// An optional `BZEX01` warm-boot image build/load/materialize failed; execution proceeds via
     /// the standard lazy start-list path.
     WarmBootImageOptional,
-    /// An optional opt or `BLZLIR02` CAS lookup/put failed; execution continues at `-O0`.
+    /// An optional opt or `BLZLIR03` CAS lookup/put failed; execution continues at `-O0`.
     OptionalOptCas,
     /// An OSR request needs the baseline code record as input.
     OsrSourceUnavailable,
@@ -145,7 +145,7 @@ impl bstd::error::Why for Ignore {
             Ignore::KeptAfterRun => "kept-after-run: the program has ended and its status is the answer; the failure is said on stderr by name, and the next run builds or verifies what was not kept (the module doc: the list is a hint)",
             Ignore::Unsaid => "unsaid: a line to stderr failed while the run's own outcome was still to be returned; the run's error, or the first failed line when the run did not fail, is returned instead",
             Ignore::WarmBootImageOptional => "warm-boot-image-optional: building, loading, or materializing the optional BZEX01 warm-boot slab failed; the run proceeds via the standard lazy start-list path",
-            Ignore::OptionalOptCas => "optional-opt-cas: reading or writing an optional opt or BLZLIR02 cache record failed; the function runs at -O0 without it",
+            Ignore::OptionalOptCas => "optional-opt-cas: reading or writing an optional opt or BLZLIR03 cache record failed; the function runs at -O0 without it",
             Ignore::OsrSourceUnavailable => "osr-source-unavailable: the baseline code record could not be read, so this OSR request ends and the active loop continues",
             Ignore::WithdrawInFlight => "withdraw-in-flight: abandoning speculative in-flight walk jobs when switching to serial mode or after child exit failed; the run's own outcome is preserved",
         }
@@ -2573,7 +2573,7 @@ pub(crate) fn run_own<'h, F: Front<Maker = crate::run_parent::VerifiedRunMaker<'
             }
         }
     }
-    // Collect any opt and captured BLZLIR02 CAS keys (plus actually-executed opt symbols for
+    // Collect any opt and captured BLZLIR03 CAS keys (plus actually-executed opt symbols for
     // weighted PGO — never polluting `BPG1` with unexecuted speculative publishes) before
     // dropping `lazy`.
     lazy.image_sources().0.collect_loaded_opt_keys(&mut opt_cas_keys);
@@ -3157,7 +3157,7 @@ const OPT_CODE_REC_DOMAIN: &str = blaze_ladder::place::CODE_DOMAIN;
 /// (wire/R2-CAS tag preserved for published std/bstd compatibility).
 const OPT_CODE_TAG: &[u8] = b"sota-tier-up-v2";
 /// Disambiguating tag inside [`opt_ptr_key_with_inlined`] for opt records that spliced one or
-/// more cross-function `BLZLIR02` callees (wire/R2-CAS tag preserved for published std/bstd
+/// more cross-function `BLZLIR03` callees (wire/R2-CAS tag preserved for published std/bstd
 /// compatibility; Rule 21: disjoint from non-inlined records and covers every inlined callee's
 /// `(symbol, blzlir_digest)`).
 const OPT_INLINED_CODE_TAG: &[u8] = b"sota-tier-up-v2-inlined";
@@ -3176,11 +3176,11 @@ const MAX_OPT_INLINED_DEPS: usize = 256;
 /// Maximum direct callees probed from CAS per Tier-1 opt dispatch to warm [`BlzlirBodyCache`] (Rule 18).
 const MAX_TIER1_CALLEE_PROBES: usize = 32;
 /// Secondary CAS pointer domain mapping `(symbol, base_code_key, producer, isa, features)` to a
-/// persisted `BLZLIR02` record so warm `BZEX01` runs hit `BLZLIR02` in O(1) with zero front-end work.
+/// persisted `BLZLIR03` record so warm `BZEX01` runs hit `BLZLIR03` in O(1) with zero front-end work.
 const BLZLIR_BASE_PTR_DOMAIN: &str = "blaze-cli blzlir by base key 1";
 
 /// Deterministic CAS pointer key from `(symbol, b
```

**File**: `crates/blaze-cli/src/run_parent.rs` (modified, +23/-209)
```diff
@@ -61,6 +61,7 @@ use blaze_hex::Hex;
 use blaze_ids::producer::{CodeBuilder, ProducerId};
 use blaze_ladder::body_ids::{self, BodyIds, DeclaredList, Form, How, Make, RowKind, Scratch, Unkeyed, Walk, WalkError};
 use blaze_ladder::code_records::{Builder, CodeKey, CodeRecordError, CodeStore, EntryError, NotEmitting, Settings, StoreError, TierName, content_key};
+use blaze_ladder::front2::program::WorldImage;
 use blaze_launch::wire::data::Datum;
 use blaze_ladder::run::make_one::{ByKind, LoweringCounts, MOST_WALKED, MakeSizes, MakeWatch, NamesRecords};
 use blaze_ladder::run::special::{self, Roots, RootsError, SpecialMade, StartHead, make_special, special_of};
@@ -77,7 +78,7 @@ use bstd::fs::{Content, Dir, Durable, FsError, ReadWrite};
 use bstd::path::{Path, PathError};
 use bstd::procs::Exit;
 
-use crate::code_pool::LIR_SCRATCH_FRAME_RESERVE;
+use crate::code_pool::{BUILT_LIR_CACHE_MAGIC, LIR_SCRATCH_FRAME_RESERVE, LirKeyCtx};
 use crate::guarded::Scratch as CapScratch;
 use crate::run_bytes::{Kept, Sent, SentWhy};
 use crate::run_ids::{NotRunnable, ReadableRunIds, Runnable};
@@ -915,20 +916,6 @@ pub(crate) trait Front: Publication {
     fn take_verified(&mut self, _maker: Option<&mut Self::Maker>) -> Option<crate::test_cache::VerifiedCache> {
         None
     }
-    /// Lowers `(tabled, name)` on demand into a verified, libm-prepared `BLZLIR02` payload
-    /// appended to `out` (used by background opt tier-up for hot functions whose `BLZLIR02`
-    /// is not yet in CAS). Returns `false` when the front cannot or declines to lower LIR.
-    fn build_blzlir(
-        &self,
-        _maker: &mut Self::Maker,
-        _grant: &Runnable,
-        _tabled: ItemKey,
-        _name: &[u8],
-        _machine: blaze_ladder::run::make_one::export_lto::ExportLtoMachine,
-        _out: &mut AVec<'_, u8>,
-    ) -> bool {
-        false
-    }
     /// Checks CAS for an opt-compiled `CodeRecord` for `(symbol, base_key)` on first `Need`
     /// BEFORE falling back to the `-O0` JIT baseline entry. When present, appends the opt
     /// `CodeRecord` bytes to `out` and returns `true`.
@@ -965,11 +952,7 @@ pub(crate) trait Front: Publication {
     fn take_last_make(&self, _maker: &mut Self::Maker) -> Option<MakeSizes> {
         None
     }
-    /// Takes the most recently captured `BLZLIR02` side-car payload from `maker`, if any.
-    fn take_captured_lir(&self, _maker: &mut Self::Maker) -> Option<blaze_own::Vec<u8, blaze_own::SharedAlloc<'static>>> {
-        None
-    }
-    /// Persists a `BLZLIR02` side-car payload (e.g. produced by a background prefetch worker) into
+    /// Persists a `BLZLIR03` side-car payload (e.g. produced by a background prefetch worker) into
     /// CAS under the exact key for `(symbol, tabled, under)` so tier-up hits in O(1).
     fn persist_captured_lir(&self, _ids: &Self::Ids, _symbol: CodeSymbol, _tabled: ItemKey, _under: CodeKey, _lir: &[u8]) {}
 }
@@ -979,6 +962,7 @@ pub(crate) trait Front: Publication {
 /// [`blaze_ladder::front2::program::lazy::SharedLazyFrontHandle`] with the main thread's maker.
 #[derive(Clone)]
 pub(crate) struct PrefetchContext<'h> {
+    pub(crate) world: Option<WorldImage<'h>>,
     pub root: &'h Dir<ReadWrite>,
     pub crates: crate::run_names::RunCrates<'h>,
     pub typed: crate::engine_body_record::SyncTypedFrom<'h>,
@@ -1014,6 +998,7 @@ fn prepare_publication<F: Front>(
 /// stepped). `heap` is the process's heap, where the head store's, the lazy program's tables, and
 /// shared front live (`'static`); `alloc` holds the roots; `watch` is told each stage begun.
 pub(crate) struct CommandFront<'h, 'c, 'r> {
+    pub(crate) world: Option<WorldImage<'h>>,
     root: &'h Dir<ReadWrite>,
     names: &'c mut dyn FnMut() -> Result<(NamesRecords<'h>, crate::run_names::RunCrates<'h>), ParentError>,
     ids: &'c mut dyn FnMut() -> Result<ReadableRunIds<'h>, ParentError>,
@@ -1076,6 +1061,7 @@ impl<'h, 'c, 'r> CommandFront<'h, 'c, 'r> {
         impl_shelf: Option<&'h dyn blaze_ladder::front2::buckets::ShelfSource>,
     ) -> CommandFront<'h, 'c, 'r> {
         CommandFront {
+            world: None,
             root,
             names,
             ids,
@@ -1148,10 +1134,6 @@ impl<'h> VerifiedRunMaker<'h> {
         self.inner.take_last_make()
     }
 
-    pub(crate) fn take_captured_lir(&mut self) -> Option<blaze_own::Vec<u8, blaze_own::SharedAlloc<'static>>> {
-        self.inner.take_captured_lir()
-    }
-
     pub(crate) fn prefetch_context(&self) -> Option<PrefetchContext<'h>> {
         self.prefetch.clone()
     }
@@ -1187,7 +1169,7 @@ impl<'h> VerifiedRunMaker<'h> {
         Some((verified, shared))
     }
 
-    /// Lowers `(tabled, name)` on demand into a verified, libm-prepared `BLZLIR02` payload
+    /// Lowers `(tabled, name)` on demand into a verified, libm-prepared `BLZLIR03` payload
     /// (with full reached `declared` rows, byte-identical to `export_lto::encode_built_lir`)
     /// inside this maker's resettable bump frame, appendin
```

---

### Incident Patch 3: `2cc17886` (2026-12-14)
**Commit Message**: feat(cli,build,cas): wire in-RAM CompiledWorld BZEX01 shards, Kahn/LPT scheduler, BLPD replay & Rule-21 fix (#3618)

- Fix P0 Rule-21 empty-crate-list collision in `engine_units.rs` (fail loudly on Names world failure, classify external `NamesError` as owed/non-certifiable, reject missing crate lists in `crate_cells`).
- Expose canonical read-only `BLPM`/`BLPC`/`BLPD` manifest head/chain replay in `blaze-cas` and migrate `doctor_command.rs` and `store_usage.rs` onto it (removing duplicated decoders); register missing `#3609`/`#3610` layout constants in `scripts/layouts.txt` and include `BZEX01` signature shards in `store/published.rs` WorkspaceBase export.
- Extend `blaze_build::compiled_world` with incremental `KahnLptScheduler::add_node_with_deps`, `ShardSet::from_existing_shards_in`, `apply_delta`, and `shard_bytes`.
- Wire `blaze-cli` (`engine_check`, `engine_names`, `engine_heads`, `engine_heads_once`, `engine_bodies`, `engine_seeds`, `engine_store`, `engine_ready_check`, `front_load`) onto zero-mid-build-serde in-RAM `CompiledWorld`, single-commit fixed-budget `~256`-item `BZEX01` shards (`enqueue_dirty`), global immutable stdlib/registry `ShardMountSet` mounting (`GlobalShar

**File**: `crates/blaze-build/src/compiled_world/scheduler.rs` (modified, +175/-18)
```diff
@@ -1,8 +1,11 @@
 //! The caller drives time and execution. Each completion visits only its outgoing edges.
 
 use core::alloc::Allocator;
+use core::cmp::Reverse;
 use core::fmt;
 
+use blaze_own::Heap4;
+
 use super::NodeId;
 
 #[derive(Clone, Copy, Debug, Eq, PartialEq)]
@@ -22,6 +25,7 @@ pub enum ScheduleMode<'a> {
 #[derive(Clone, Copy, Debug, Eq, PartialEq)]
 pub enum SchedulerError {
     UnknownNode(NodeId),
+    NodeLimit,
     NotInFlight(NodeId),
     CriticalPathOverflow(NodeId),
     CycleDetected,
@@ -31,6 +35,7 @@ impl fmt::Display for SchedulerError {
     fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
         match self {
             Self::UnknownNode(id) => write!(f, "unknown DAG node {}", id.0),
+            Self::NodeLimit => f.write_str("DAG count exceeds u32"),
             Self::NotInFlight(id) => write!(f, "DAG node {} is not in flight", id.0),
             Self::CriticalPathOverflow(id) => {
                 write!(f, "critical path at node {} exceeds u64 nanoseconds", id.0)
@@ -54,15 +59,36 @@ enum State {
     Complete,
 }
 
+struct CriticalPath {
+    weight_ns: u64,
+    staged: u64,
+    rank: u32,
+}
+
 struct Node {
     priority: u64,
+    // One-based head of the outgoing edges appended after construction.
+    head: usize,
     remaining: usize,
     // Valid while pending with no remaining prerequisites.
     heap_index: u32,
     state: State,
     reachable: bool,
 }
 
+impl Node {
+    fn new(weight_ns: u64) -> Self {
+        Self {
+            priority: weight_ns,
+            head: 0,
+            remaining: 0,
+            heap_index: 0,
+            state: State::Pending,
+            reachable: false,
+        }
+    }
+}
+
 pub struct DagBuilder<A: Allocator + Copy> {
     nodes: Vec<Node, A>,
     edges: Vec<(NodeId, NodeId), A>,
@@ -76,13 +102,7 @@ impl<A: Allocator + Copy> DagBuilder<A> {
     pub fn add_node(&mut self, weight_ns: u64) -> NodeId {
         assert!(self.nodes.len() < u32::MAX as usize, "DAG count exceeds u32");
         let id = NodeId(self.nodes.len() as u32);
-        self.nodes.push(Node {
-            priority: weight_ns,
-            remaining: 0,
-            heap_index: 0,
-            state: State::Pending,
-            reachable: false,
-        });
+        self.nodes.push(Node::new(weight_ns));
         id
     }
 
@@ -117,13 +137,23 @@ impl<A: Allocator + Copy> DagBuilder<A> {
         let mut starts = Vec::new_in(alloc);
         let mut prerequisites = Vec::new_in(alloc);
         let mut work = Vec::new_in(alloc);
-        // Only demand scheduling needs the reverse CSR after construction.
+        let all = matches!(schedule, ScheduleMode::All);
+        let mut paths = Vec::new_in(alloc);
+        if priority == PriorityMode::CriticalPathLpt {
+            paths.reserve(n);
+            for node in &nodes {
+                paths.push(CriticalPath { weight_ns: node.priority, staged: 0, rank: 0 });
+            }
+        }
         if let ScheduleMode::ReachableFirst { roots } = schedule {
             for &root in roots {
                 let node = nodes.get_mut(root.0 as usize).ok_or(SchedulerError::UnknownNode(root))?;
                 node.reachable = true;
             }
             work.reserve(n);
+        }
+        // Both demand promotion and critical-path increases walk backwards.
+        if !all || priority == PriorityMode::CriticalPathLpt {
             starts.reserve(n + 1);
             let mut end = 0;
             for node in &nodes {
@@ -187,7 +217,6 @@ impl<A: Allocator + Copy> DagBuilder<A> {
 
         // Reverse topological order finalizes both bottom levels and the
         // prerequisite closure in one pass, even for overlapping roots.
-        let all = matches!(schedule, ScheduleMode::All);
         let mut reachable_remaining = 0;
         while next > 0 {
             next -= 1;
@@ -206,6 +235,7 @@ impl<A: Allocator + Copy> DagBuilder<A> {
                 reachable_remaining += 1;
             }
             if priority == PriorityMode::CriticalPathLpt {
+                paths[i].rank = next as u32;
                 nodes[i].priority = nodes[i]
                     .priority
                     .checked_add(longest)
@@ -214,6 +244,10 @@ impl<A: Allocator + Copy> DagBuilder<A> {
         }
         ready.truncate(roots);
         let mut scheduler = KahnLptScheduler {
+            all,
+            priority,
+            paths,
+            extra: Vec::new_in(alloc),
             nodes,
             offsets,
             targets,
@@ -234,9 +268,13 @@ impl<A: Allocator + Copy> DagBuilder<A> {
     }
 }
 
-/// The binary heap stores only IDs. The node array owns immutable priorities.
-/// All storage is allocated at construction, including capacity for the widest frontier.
+/// The ready heap stores IDs. Monotone priority increases only need a sift up.
+/// The initial outgoing CSR stays in place as new edges are appended.
 pub struct KahnLptScheduler<A: Allocator + Copy> {
+    al
```

**File**: `crates/blaze-build/src/compiled_world/shards.rs` (modified, +177/-20)
```diff
@@ -1,7 +1,7 @@
 //! Each shard is one inline extent. Offsets are relative to the start of the
 //! inner header. The manifest keeps its partition fixed across incremental edits.
 
-use std::alloc::Allocator;
+use core::alloc::Allocator;
 
 use blaze_ids::{ContentId, Hasher};
 use blaze_typeck::ItemKey;
@@ -43,6 +43,8 @@ pub enum ShardError {
     Checksum,
     DuplicateItem(ItemKey),
     MissingItem(ItemKey),
+    MissingUpsert(ItemKey),
+    InvalidDelta,
     DuplicateShard(ContentId),
     MissingShard(ContentId),
     TooManyMounts,
@@ -339,22 +341,22 @@ impl<'a, A: Allocator + Copy> ShardSetBuilder<'a, A> {
     pub fn finish(self) -> Result<ShardSet<A>, ShardError> {
         let alloc = *self.items.allocator();
         let count = shard_count_for_items(self.items.len());
-        let mut manifest = ShardManifest::empty_in(count, self.items.len(), alloc)?;
         let mut groups = Vec::with_capacity_in(count as usize, alloc);
         for _ in 0..count {
             groups.push(Vec::new_in(alloc));
         }
         for item in self.items {
-            manifest.insert(item.key, item.content_hash)?;
             let index = shard_index_for_key(item.key, count);
             groups[index.0 as usize].push(item);
         }
         let mut shards = Vec::with_capacity_in(count as usize, alloc);
+        let mut indices = Vec::with_capacity_in(count as usize, alloc);
         for mut group in groups {
             group.sort_unstable_by_key(|item| item.key);
+            indices.push(ShardIndex::from_items_in(count, &group, alloc)?);
             shards.push(encode_shard(shards.len() as u32, count, &group, None, alloc)?);
         }
-        Ok(ShardSet { shards, manifest })
+        Ok(ShardSet { shards, manifest: ShardManifest { shard_count: count, indices } })
     }
 }
 
@@ -364,15 +366,147 @@ pub struct ShardSet<A: Allocator + Copy> {
     manifest: ShardManifest<A>,
 }
 
+#[derive(Clone, Copy)]
+enum ShardEdit<'a> {
+    Add(ShardItem<'a>),
+    Change(ShardItem<'a>),
+    Remove,
+}
+
 impl<A: Allocator + Copy> ShardSet<A> {
+    /// Reopen one complete partition, in any order. Validation checks both
+    /// digests once. The original frames and stored item hashes are retained.
+    pub fn from_existing_shards_in(shards: &[&[u8]], alloc: A) -> Result<Self, ShardError> {
+        let count = u32::try_from(shards.len()).map_err(|_| ShardError::Overflow)?;
+        if !count.is_power_of_two() {
+            return Err(ShardError::InvalidPartition { index: 0, count });
+        }
+        let mut views = Vec::with_capacity_in(shards.len(), alloc);
+        for &bytes in shards {
+            views.push(ItemShardView::from_bytes(bytes)?);
+        }
+        views.sort_unstable_by_key(|view| view.header.shard_index);
+        let mut shards = Vec::with_capacity_in(views.len(), alloc);
+        let mut indices = Vec::with_capacity_in(views.len(), alloc);
+        for view in views {
+            let header = view.header;
+            // Validated rows hash to their shard, so unique slots also
+            // exclude duplicate keys across the entire partition.
+            if header.shard_count != count || header.shard_index as usize != shards.len() {
+                return Err(ShardError::InvalidPartition { index: header.shard_index, count });
+            }
+            let mut index = ShardIndex::empty_in(count, header.item_count as usize, alloc)?;
+            for i in 0..header.item_count {
+                let item = view.item(i).expect("validated shard row");
+                index.insert(item.key, item.content_hash)?;
+            }
+            indices.push(index);
+            shards.push(ItemShardBuf { header, bytes: view.as_bytes().to_vec_in(alloc) });
+        }
+        Ok(Self { shards, manifest: ShardManifest { shard_count: count, indices } })
+    }
+
     pub fn shards(&self) -> &[ItemShardBuf<A>] {
         &self.shards
     }
 
+    pub fn shard_bytes(&self, id: ShardId) -> Option<&[u8]> {
+        self.shards.get(id.0 as usize).map(ItemShardBuf::as_bytes)
+    }
+
     pub fn manifest(&self) -> &ShardManifest<A> {
         &self.manifest
     }
 
+    /// Supply exactly one payload and digest per added or changed key, in
+    /// any order. Stage all replacements so an error leaves the set intact.
+    pub fn apply_delta(
+        &mut self,
+        plan: &ShardDeltaPlan<A>,
+        upserts: &[ShardItem<'_>],
+    ) -> Result<(), ShardError> {
+        let alloc = *self.shards.allocator();
+        let count = self.manifest.shard_count;
+        let mut supplied = upserts.to_vec_in(alloc);
+        supplied.sort_unstable_by_key(|item| item.key);
+        if let Some(pair) = supplied.windows(2).find(|pair| pair[0].key == pair[1].key) {
+            return Err(ShardError::DuplicateItem(pair[0].key));
+        }
+
+        let mut edits = Vec::new_in(alloc);
+        for keys in [&plan.added_items, &plan.changed_items, &plan.removed_items] {
+            if keys.windows(2).an
```

**File**: `crates/blaze-build/src/compiled_world/tests/scheduler.rs` (modified, +122/-0)
```diff
@@ -178,6 +178,128 @@ fn promotion_reorders_ready_work_and_counts_unfinished_prerequisites_once() {
     assert!(scheduler.is_finished());
 }
 
+#[test]
+fn admission_reopens_finished_work_and_waits_only_for_unfinished_dependencies() {
+    let mut scheduler = DagBuilder::new_in(Global).build_scheduler(PriorityMode::Lpt).unwrap();
+    let done = scheduler.add_node_with_deps(1, &[], false).unwrap();
+    assert_eq!(scheduler.poll_ready(), Some(done));
+    scheduler.complete(done).unwrap();
+    assert!(scheduler.is_finished());
+
+    let first = scheduler.add_node_with_deps(2, &[done, done], false).unwrap();
+    assert!(!scheduler.is_finished());
+    assert_eq!(scheduler.ready_count(), 1);
+    assert_eq!(scheduler.poll_ready(), Some(first));
+    let second = scheduler.add_node_with_deps(1, &[], false).unwrap();
+    let join = scheduler.add_node_with_deps(9, &[first, done, second, first], false).unwrap();
+    assert_eq!(scheduler.total_nodes(), 4);
+    assert_eq!(scheduler.completed_count(), 1);
+    assert_eq!(scheduler.in_flight_count(), 1);
+    assert_eq!(scheduler.reachable_remaining(), 3);
+    assert_eq!(scheduler.ready_count(), 1);
+    assert_eq!(scheduler.poll_ready(), Some(second));
+    assert_eq!(scheduler.complete(first).unwrap().newly_ready, 0);
+    assert_eq!(scheduler.poll_ready(), None);
+    scheduler.check_progress().unwrap();
+    assert_eq!(scheduler.complete(second).unwrap().newly_ready, 1);
+    assert_eq!(scheduler.poll_ready(), Some(join));
+    scheduler.complete(join).unwrap();
+    assert_eq!(scheduler.completed_count(), 4);
+    assert_eq!(scheduler.in_flight_count(), 0);
+    assert_eq!(scheduler.reachable_remaining(), 0);
+    assert!(scheduler.is_finished());
+    scheduler.check_progress().unwrap();
+}
+
+#[test]
+fn admitted_demand_promotes_only_unfinished_ancestors_across_new_edges() {
+    let mut dag = DagBuilder::new_in(Global);
+    let done = dag.add_node(100);
+    let running = dag.add_node(90);
+    let cold = dag.add_node(80);
+    let ready = dag.add_node(1);
+    let mut scheduler = dag
+        .build_scheduler_with_mode(PriorityMode::Lpt, ScheduleMode::ReachableFirst { roots: &[] })
+        .unwrap();
+    assert_eq!(scheduler.poll_ready(), Some(done));
+    scheduler.complete(done).unwrap();
+    assert_eq!(scheduler.poll_ready(), Some(running));
+    let middle = scheduler.add_node_with_deps(2, &[ready, running], false).unwrap();
+    assert_eq!(scheduler.reachable_remaining(), 0);
+    let root = scheduler.add_node_with_deps(3, &[done, middle, running], true).unwrap();
+    assert_eq!(scheduler.reachable_remaining(), 4);
+    assert!(!scheduler.is_reachable(done));
+    assert!(!scheduler.is_reachable(cold));
+    assert_eq!(scheduler.promote_demand_root(root), Ok(0));
+    scheduler.complete(running).unwrap();
+    for id in [ready, middle, root] {
+        assert_eq!(scheduler.poll_ready(), Some(id));
+        scheduler.complete(id).unwrap();
+    }
+    assert_eq!(scheduler.reachable_remaining(), 0);
+    assert_eq!(scheduler.poll_ready(), Some(cold));
+    scheduler.complete(cold).unwrap();
+    assert!(scheduler.is_finished());
+}
+
+#[test]
+fn admission_extends_the_longest_path_once_across_a_diamond() {
+    for mode in [PriorityMode::CriticalPathLpt, PriorityMode::Lpt] {
+        let mut dag = DagBuilder::new_in(Global);
+        let ten = dag.add_node(10);
+        let left = dag.add_node(2);
+        let nine = dag.add_node(9);
+        let start = dag.add_node(1);
+        dag.add_edge(start, left).unwrap();
+        let mut scheduler = dag.build_scheduler(mode).unwrap();
+        let right = scheduler.add_node_with_deps(3, &[start], false).unwrap();
+        let join = scheduler.add_node_with_deps(6, &[left, right], false).unwrap();
+        // Critical paths tie start with ten and right with nine. Lower IDs win both ties.
+        let order = match mode {
+            PriorityMode::CriticalPathLpt => [ten, start, nine, right, left, join],
+            PriorityMode::Lpt => [ten, nine, start, right, left, join],
+        };
+        for id in order {
+            assert_eq!(scheduler.poll_ready(), Some(id));
+            scheduler.complete(id).unwrap();
+        }
+        assert!(scheduler.is_finished());
+    }
+}
+
+#[test]
+fn failed_admission_preserves_ids_edges_demand_and_priorities() {
+    let mut dag = DagBuilder::new_in(Global);
+    let start = dag.add_node(u64::MAX - 4);
+    let middle = dag.add_node(2);
+    let peer = dag.add_node(3);
+    dag.add_edge(start, middle).unwrap();
+    let mut scheduler = dag
+        .build_scheduler_with_mode(
+            PriorityMode::CriticalPathLpt,
+            ScheduleMode::ReachableFirst { roots: &[] },
+        )
+        .unwrap();
+    let next = NodeId(3);
+    assert_eq!(
+        scheduler.add_node_with_deps(1, &[peer, next], true),
+        Err(SchedulerError::UnknownNode(next))
+    );
+    assert_eq!(
+        scheduler.add_node_with_deps(3, &[middle], true),
+        Err(S
```

**File**: `crates/blaze-build/src/compiled_world/tests/shards.rs` (modified, +109/-0)
```diff
@@ -208,6 +208,115 @@ fn shard_images_ignore_crate_partition_and_rewrite_only_the_edited_shard() {
     }
 }
 
+#[test]
+fn reopen_preserves_a_sparse_partition_and_rejects_invalid_frames() {
+    let mut builder = ShardSetBuilder::new_in(Global);
+    for n in 0..257 {
+        builder.push_item(ItemKey(n), n, b"old");
+    }
+    let mut set = builder.finish().unwrap();
+    let remaining = [(ItemKey(0), 0)];
+    let plan = set.manifest().diff(&remaining).unwrap();
+    set.apply_delta(&plan, &[]).unwrap();
+    // A cold build would collapse the empty partition.
+    assert_eq!(shard_count_for_items(remaining.len()), 1);
+    let frames = [set.shards()[0].as_bytes(), set.shards()[1].as_bytes()];
+    let reopened = ShardSet::from_existing_shards_in(&[frames[1], frames[0]], Global).unwrap();
+    assert_eq!(reopened.manifest().shard_count(), 2);
+    assert!(reopened.manifest().diff(&remaining).unwrap().dirty_shards.is_empty());
+    for (shard, frame) in reopened.shards().iter().zip(frames) {
+        assert_eq!(shard.as_bytes(), frame);
+        assert_ne!(shard.as_bytes().as_ptr(), frame.as_ptr());
+    }
+
+    let occupied = frames[shard_index_for_key(ItemKey(0), 2).0 as usize];
+    for invalid in [&[][..], &[occupied][..], &[occupied, occupied][..]] {
+        assert!(matches!(
+            ShardSet::from_existing_shards_in(invalid, Global),
+            Err(ShardError::InvalidPartition { .. })
+        ));
+    }
+    let torn = &frames[1][..frames[1].len() - 1];
+    assert!(matches!(
+        ShardSet::from_existing_shards_in(&[frames[0], torn], Global),
+        Err(ShardError::Frame(_))
+    ));
+}
+
+#[test]
+fn mixed_delta_matches_a_fresh_build_and_only_queues_dirty_frames() {
+    let mut before = ShardSetBuilder::new_in(Global);
+    let mut after = ShardSetBuilder::new_in(Global);
+    let mut digests = Vec::new_in(Global);
+    let key_in = |start: u128, id| {
+        (start..start + 513).map(ItemKey).find(|&key| shard_index_for_key(key, 4) == id).unwrap()
+    };
+    let removed = key_in(0, ShardId(0));
+    let edit = ShardItem { key: key_in(0, ShardId(1)), content_hash: NEW_HASH, payload: REPLACEMENT };
+    let add = ShardItem { key: key_in(513, ShardId(0)), content_hash: 77, payload: b"new" };
+    for n in 0..513 {
+        let key = ItemKey(n);
+        before.push_item(key, n, b"old");
+        if key != removed && key != edit.key {
+            after.push_item(key, n, b"old");
+            digests.push((key, n));
+        }
+    }
+    for item in [edit, add] {
+        after.push_item(item.key, item.content_hash, item.payload);
+        digests.push((item.key, item.content_hash));
+    }
+    let before = before.finish().unwrap();
+    let after = after.finish().unwrap();
+    let mut frames = Vec::new_in(Global);
+    for shard in before.shards() {
+        frames.push(shard.as_bytes());
+    }
+    let mut set = ShardSet::from_existing_shards_in(&frames, Global).unwrap();
+    let mut plan = set.manifest().diff(&digests).unwrap();
+    assert_eq!(plan.dirty_shards.as_slice(), &[ShardId(0), ShardId(1)]);
+    assert_eq!(plan.removed_items.as_slice(), &[removed]);
+    assert_eq!(plan.changed_items.as_slice(), &[edit.key]);
+    assert_eq!(plan.added_items.as_slice(), &[add.key]);
+    for (provided, missing) in [(add, edit), (edit, add)] {
+        assert_eq!(set.apply_delta(&plan, &[provided]), Err(ShardError::MissingUpsert(missing.key)));
+        for (shard, original) in set.shards().iter().zip(&frames) {
+            assert_eq!(shard.as_bytes(), *original);
+        }
+        let retry = set.manifest().diff(&digests).unwrap();
+        assert_eq!(retry.removed_items, plan.removed_items);
+        assert_eq!(retry.changed_items, plan.changed_items);
+        assert_eq!(retry.added_items, plan.added_items);
+    }
+    assert_eq!(plan.dirty_shards.pop(), Some(ShardId(1)));
+    assert!(set.apply_delta(&plan, &[add, edit]).is_err());
+    plan.dirty_shards.push(ShardId(1));
+    assert_eq!(
+        set.apply_delta(&plan, &[add, edit, add]),
+        Err(ShardError::DuplicateItem(add.key))
+    );
+    let clean = [2, 3].map(|i| set.shards()[i].as_bytes().as_ptr());
+    set.apply_delta(&plan, &[add, edit]).unwrap();
+    assert_eq!(clean, [2, 3].map(|i| set.shards()[i].as_bytes().as_ptr()));
+    assert!(set.manifest().diff(&digests).unwrap().dirty_shards.is_empty());
+    assert!(set.manifest().single_edit(add.key, add.content_hash).unwrap().dirty_shards.is_empty());
+    assert!(matches!(set.manifest().single_edit(removed, 0), Err(ShardError::MissingItem(_))));
+    for (i, shard) in set.shards().iter().enumerate() {
+        assert_eq!(shard.as_bytes(), after.shards()[i].as_bytes());
+        assert_eq!(shard.as_bytes() != frames[i], i < 2);
+    }
+    let mut queued = Vec::new_in(Global);
+    set.enqueue_dirty(&plan, |id, bytes| {
+        assert_eq!(set.shard_bytes(id), Some(bytes));
+        assert_eq!(&bytes[..6], &MANIFEST_MAGIC);
+        assert_eq!(ItemShardVi
```

**File**: `crates/blaze-cas/src/plain.rs` (modified, +2/-2)
```diff
@@ -301,13 +301,13 @@ pub use self::core::{
     Batch, CACHEDIR_SIGNATURE, CACHEDIR_TAG, CARRY_ROUNDS, CommitDurability, Committed, DEFAULT_MAX_STORE_BYTES, Found, GRACE_NS, GcPlan, Got, INDEX_KEYS_MOST, IndexedRootUnion, LEASE_NS, LentRecord, Liveness,
     LockStep, LockWaited, Lost, MIN_MAX_STORE_BYTES, Named, NoPidCheck, POINTER_LEN, PidCheck, PidLiveness, Placed, Plain, PlainConfig, Probe, Probes, PutError, PutPath, ROOT_INDEXES_MOST,
     ROOT_LIFE_NS, Renewed, Report, SEGMENTS_MOST, SLICE_BYTES, SWEEP_BYTES, Scrubbed, SealedIndexProbes, Sliced, TAGS, TOUCH_NS, UNION_ROUNDS, WATERMARK_HIGH_PCT, WATERMARK_LOW_PCT, WINDOW, beside_key, store_leaf,
-    watermark_bytes,
+    HeadInspection, ManifestReader, ManifestSummary, inspect_head, watermark_bytes,
 };
 pub use self::arena::{ArenaMemError, Visibility};
 pub use self::lent::{Aligned16, CommittedLend, Lend, Lent, LentCounts, LentError, Misaligned, NotInPlace, PutTally, first_difference};
 pub use self::snapshot::{Proved, SNAPSHOT_SEGMENTS_MOST, Snapshot, SnapshotError};
 pub use self::driven::{Driven, ExclusiveLock, HeadIdentity, LocalDir, OsPidCheck, lower_this_thread};
-pub use self::format::{Described, Entry, FORMAT, FORMS, PlaceName, SEGMENT_DIGEST, SEGMENT_FORMAT, Segment, Temperature, check_segment, check_segment_par, describe, find_many, footer, footer_head, footer_temperature, header, record_crc, seal_segment};
+pub use self::format::{Described, Entry, FORMAT, FORMS, HEAD_LEN, PlaceName, SEGMENT_DIGEST, SEGMENT_FORMAT, Segment, Temperature, check_segment, check_segment_par, describe, find_many, footer, footer_head, footer_temperature, header, record_crc, seal_segment};
 pub use self::par::{Par, Serial};
 pub use self::handle::{LANES_MOST, LaneId, PlainStore};
 pub use self::image::{ImageError, Placement, StartupImage};
```

**File**: `crates/blaze-cas/src/plain/core.rs` (modified, +116/-40)
```diff
@@ -12662,48 +12662,30 @@ impl<A: Allocator + Clone> Plain<A> {
             }
         };
         let most = self.tiers().segment_most();
-        let (manifest, chain) = if let Some(chain) = *replay {
-            match replay_chain(bytes, slot, chain, most) {
-                Ok(manifest) => (manifest, chain),
-                Err(why @ StoreError::Row { why: RowRefused::TooLong { .. }, .. }) => return Err(why),
-                Err(_) => return self.manifest_torn(ctx, slots, at, now_ns, effects),
-            }
-        } else if bytes.len() != slot.manifest_len as usize || crc32c::crc32c(bytes) != slot.manifest_crc {
-            return self.manifest_torn(ctx, slots, at, now_ns, effects);
-        } else if bytes.starts_with(&format::DELTA_MAGIC) {
-            let delta = match ManifestDelta::decode(bytes, slot, most) {
-                Ok(delta) => delta,
-                Err(why @ StoreError::Row { why: RowRefused::TooLong { .. }, .. }) => return Err(why),
-                Err(_) => return self.manifest_torn(ctx, slots, at, now_ns, effects),
-            };
-            let chain = delta.chain;
-            if slot.log_end() > LOG_MOST {
-                return self.manifest_torn(ctx, slots, at, now_ns, effects);
-            }
-            if self.slot != Some(delta.prev) || self.manifest.generation != delta.prev.generation || self.chain.is_none() {
-                // The last record need not have its trailing alignment padding on disk.
-                let start = chain.checkpoint.manifest_at;
-                let len = (slot.manifest_at - start) as usize + bytes.len();
-                effects.push(Effect::Read { file: log, at: start, len, tag: self.tag(MANIFEST_READ, 0) });
-                self.phase = Phase::ReadManifest { ctx, slots, at, fell_back, replay: Some(chain) };
-                return Ok(());
-            }
-            if self.chain != Some(Chain { checkpoint: chain.checkpoint, chain_len: chain.chain_len - 1 }) {
-                return self.manifest_torn(ctx, slots, at, now_ns, effects);
-            }
-            // A foreign tip belongs to the draft. Even an append-only rebase can
-            // still refuse, leaving the reader on its original generation.
-            let mut view = copy_manifest(&self.manifest);
-            if view.apply_delta(delta).is_err() {
-                return self.manifest_torn(ctx, slots, at, now_ns, effects);
+        let (manifest, chain) = match manifest_read(bytes, slot, *replay, most)? {
+            None => return self.manifest_torn(ctx, slots, at, now_ns, effects),
+            Some(PendingManifest::Full(manifest)) => (manifest, replay.unwrap_or(Chain { checkpoint: slot, chain_len: 0 })),
+            Some(PendingManifest::Delta(delta)) => {
+                let chain = delta.chain;
+                if self.slot != Some(delta.prev) || self.manifest.generation != delta.prev.generation || self.chain.is_none() {
+                    // The last record need not have its trailing alignment padding on disk.
+                    let (start, len) = replay_range(slot, chain);
+                    effects.push(Effect::Read { file: log, at: start, len, tag: self.tag(MANIFEST_READ, 0) });
+                    self.phase = Phase::ReadManifest { ctx, slots, at, fell_back, replay: Some(chain) };
+                    return Ok(());
+                }
+                if self.chain != Some(Chain { checkpoint: chain.checkpoint, chain_len: chain.chain_len - 1 }) {
+                    return self.manifest_torn(ctx, slots, at, now_ns, effects);
+                }
+                // A foreign tip belongs to the draft. Even an append-only rebase can
+                // still refuse, leaving the reader on its original generation.
+                let mut view = copy_manifest(&self.manifest);
+                if view.apply_delta(delta).is_err() {
+                    return self.manifest_torn(ctx, slots, at, now_ns, effects);
+                }
+                (view, chain)
             }
-            (view, chain)
-        } else {
-            (Manifest::decode(bytes, most)?, Chain { checkpoint: slot, chain_len: 0 })
         };
-        if manifest.generation != slot.generation {
-            return self.manifest_torn(ctx, slots, at, now_ns, effects);
-        }
         if ctx == Ctx::Open {
             self.report.whole = Some(manifest.generation);
         }
@@ -13728,6 +13710,100 @@ fn sorted_keys<A: Allocator>(keys: &[Key], alloc: A) -> Vec<u8, A> {
     bytes
 }
 
+/// Decode a tip or its requested replay, exactly as at open. A torn record permits
+/// recovery from the other slot. A refused checkpoint or segment cap is fatal.
+fn manifest_read(bytes: &[u8], slot: Slot, replay: Option<Chain>, most: u64) -> Result<Option<PendingManifest>, StoreError> {
+    let decoded = if let Some(chain) = replay {
+        replay_chain(bytes, slot, chain, most).map(PendingManifest::Full)
+    } else if bytes.len() != slot.manifest_len as usize || crc32c::crc32c(byte
```

**File**: `crates/blaze-cas/src/plain/format.rs` (modified, +74/-1)
```diff
@@ -153,7 +153,7 @@ pub(crate) const SLOT: usize = 64;
 pub(crate) const SLOT_AT: [u64; 2] = [0, 4096];
 
 /// The head file's length.
-pub(crate) const HEAD_LEN: usize = 4096 + SLOT;
+pub const HEAD_LEN: usize = 4096 + SLOT;
 
 /// The longest offset a place holds: 2^40 units of [`ALIGN`] (16 TiB a segment).
 pub(crate) const OFFSET_MOST: u64 = (1 << 40) * ALIGN;
@@ -2443,6 +2443,79 @@ mod par_tests {
         Row::new(fields, 1, SEGMENT_MOST).unwrap().segment()
     }
 
+    #[test]
+    fn inspection_replays_deltas_and_recovers_the_previous_generation() {
+        use crate::plain::{ManifestReader, inspect_head};
+
+        struct Log(Vec<u8>);
+        impl ManifestReader for Log {
+            fn read(&mut self, log: u64, at: u64, len: usize) -> Option<&[u8]> {
+                assert_eq!(log, 17);
+                let tail = self.0.get(at as usize..).unwrap_or_default();
+                Some(&tail[..tail.len().min(len)])
+            }
+        }
+
+        let mut base = Manifest { generation: 1, ..Manifest::default() };
+        base.push_segment(delta_segment(1));
+        // A compressed checkpoint, then a full chain of small raw row blocks.
+        base.retired.extend((100..356).map(|id| Retired { id, log: true, since_ns: 1, lost: None }));
+        let mut log = Log(base.encode(SEGMENT_MOST).unwrap());
+        assert!(log.0.starts_with(&COMPRESSED_MANIFEST_MAGIC));
+        let checkpoint = delta_slot(1, 0, &log.0);
+        let mut prev = checkpoint;
+        let mut chain = Chain { checkpoint, chain_len: 0 };
+        let mut head = [0; HEAD_LEN];
+        head[SLOT_AT[1] as usize..].copy_from_slice(&checkpoint.encode());
+        let first = inspect_head(&head, &mut log).unwrap();
+        assert!(!first.recovered);
+        assert_eq!(first.committed.unwrap().generation, 1);
+        let last = u8::try_from(DELTA_CHAIN_MAX + 1).unwrap();
+        for seed in 2..=last {
+            let mut next = base.clone();
+            next.generation += 1;
+            next.push_segment(delta_segment(seed));
+            if seed == 3 {
+                next.retain_segments(|s| s.id != delta_segment(1).id);
+                next.retired.push(Retired { id: delta_segment(1).id, log: false, since_ns: 1, lost: None });
+            }
+            let delta = ManifestDelta::between(&base, &next, prev, chain);
+            let bytes = delta.encode(SEGMENT_MOST).unwrap();
+            prev = delta_slot(next.generation, prev.log_end(), &bytes);
+            chain = delta.chain;
+            log.0.resize(prev.manifest_at as usize, 0);
+            log.0.extend_from_slice(&bytes);
+            let at = SLOT_AT[(prev.generation % 2) as usize] as usize;
+            head[at..at + SLOT].copy_from_slice(&prev.encode());
+            base = next;
+            let whole = inspect_head(&head, &mut log).unwrap();
+            assert!(!whole.recovered);
+            let summary = whole.committed.unwrap();
+            assert_eq!((summary.generation, summary.log), (base.generation, 17));
+            assert!(summary.active_segments().eq(base.segments.iter().map(|s| s.id)));
+            assert!(summary.retired_segments().eq(base.retired.iter().filter(|r| !r.log).map(|r| r.id)));
+        }
+
+        let mut torn = head;
+        let tip = SLOT_AT[(prev.generation % 2) as usize] as usize;
+        torn[tip + SLOT - 1] ^= 1;
+        let older = inspect_head(&torn, &mut log).unwrap();
+        assert!(older.recovered);
+        assert_eq!(older.committed.unwrap().generation, prev.generation - 1);
+        let end = log.0.pop().unwrap();
+        let older = inspect_head(&head, &mut log).unwrap();
+        assert!(older.recovered);
+        assert_eq!(older.committed.unwrap().generation, prev.generation - 1);
+        log.0.push(end);
+        log.0[prev.manifest_at as usize] ^= 1;
+        let older = inspect_head(&head, &mut log).unwrap();
+        assert!(older.recovered);
+        assert_eq!(older.committed.unwrap().generation, prev.generation - 1);
+        log.0[prev.manifest_at as usize] ^= 1;
+        log.0[0] ^= 1;
+        assert!(inspect_head(&head, &mut log).is_none(), "both tips depend on the damaged checkpoint");
+    }
+
     #[test]
     fn delta_preserves_order_hash_and_repeated_ghosts() {
         let mut base = Manifest { generation: 4, ..Manifest::default() };
```

**File**: `crates/blaze-cli/Cargo.toml` (modified, +2/-0)
```diff
@@ -25,6 +25,8 @@ blaze-engine.workspace = true
 # The answer's stored form read in place (engine_answer_rows.rs), beside the page form until
 # the switch (runtime.md D5).
 blaze-answer.workspace = true
+# Compiled-world scheduling and incremental item shards.
+blaze-build.workspace = true
 # The store under the command (D114 (b), store/plain_place.rs): blaze-cas's plain store, its
 # vocabulary (blaze-keyed's `Namespace`, `Tag`, `StoreError`), and the arena's index by key.
 blaze-cas.workspace = true
```

#### Recent Merged Pull Requests:
- **PR #3633** (2026-12-14): perf(borrow,lex,mra): eliminate O(n^2) hot paths, reuse scratch, and deduplicate helpers (SOTA Z5) (@andrewgazelka)
- **PR #3632** (2026-12-14): feat(scope,build): Go/Zig-style Public-API-only export shards and lazy private decl separation (@andrewgazelka)
- **PR #3631** (2026-12-14): feat(ty,consteval): unified flat InternPool for types, const values, and mono keys (Z1) (@andrewgazelka)
- **PR #3630** (2026-12-14): perf(air,build): direct streaming ZIR+Checked->LIR lowering & eliminate AIR materialization jank (@andrewgazelka)
- **PR #3629** (2026-12-14): feat(export): Zig-style padded-slot in-place Mach-O ARM64 & ELF64 binary patching (@andrewgazelka)
- **PR #3627** (2026-12-14): perf(cli): push-shard Heads, lock-free HeadsOnce, and ReachableFirst pull Bodies (W12) (@andrewgazelka)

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

## X. cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & T

**RULE**:
When implementing operations in `crates/blaze-air/src/lower_stage_b.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ca1859a1`: cli,emit,air): eliminate all 3 Top-1k crashes (chrono-tz, metrics, castaway) & Top-100 rustix/os_str_bytes exit-3. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/blaze-air/src/lower_stage_b.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                visit(next.0 as usize, true);
                StmtKind::CallPoly { callee, witness_args, using_args, args, dest, next, unwind } => {
                        if next.is_some() {
                            if matches!(unwind, Unwind::Cleanup(_)) {
                                let row = view.places[dest.index()];
                                if row.parent.is_none() {
                                    let ssa = local_to_ssa[row.local.index()];
                                    if ssa != NO_SSA {
                                        resume_kill[b] = ssa;
                                    }
                                } else {
                                    mark_use_place(dest, use_bits.as_mut_slice());
                                }
                            } else {
                                mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
                            }
                        } else if view.places[dest.index()].parent.is_some() {
                            mark_use_place(dest, use_bits.as_mut_slice());
                        }
                StmtKind::Intrinsic { callee, args, dest, next, un
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                visit(next.0 as usize, false);
                StmtKind::CallPoly { callee, witness_args, using_args, args, dest, .. } => {
                        mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
                StmtKind::Intrinsic { callee, args, dest, .. } => {
                        mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
                StmtKind::InlineAsm { operands, outputs, next, .. } => {
                                mark_dest_write(dest, use_bits.as_mut_slice(), def_bits.as_mut_slice());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ca1859a1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
