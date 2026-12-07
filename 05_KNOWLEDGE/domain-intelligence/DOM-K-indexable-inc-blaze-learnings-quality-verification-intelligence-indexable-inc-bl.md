# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: indexable-inc-blaze-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc-blaze-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T15:38:24.087Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-indexable-inc-blaze-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc-blaze-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T15:38:24.087Z`  
> **Learning ID**: `LEARN-EVO-indexable-inc-blaze-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from indexable-inc-blaze-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source**: github ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Source Version**: `d43fac0b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T15:38:11.818Z  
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
> **Harvest Timestamp**: 2026-12-07T15:38:11.649Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `indexable-inc/blaze`
- **Description**: Incremental rust builds up to 92x faster than cargo/rustc. Backed by Y Combinator (F26).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3178 stars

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
//! the merge's ONE bound on memory, [`merge_holds_most`]`(k)`: whatever the tier and however
//! many records, a compaction's copy holds at most [`MERGE_BUFFER`] (8 MiB) of records in
//! flight, ONE [`INDEX_CHUNK`] (1 MiB) of its index, and [`CURSOR_BYTES`] for each of its `k`
//! inputs (a cursor over the input's mapped sorted run, and its place in the merge's heap),
//! `k` the slice's rows: at most [`MERGE_INPUTS_MOST`] (26) for a namespace that kept the
//! tier invariant, so 9 MiB and under 1.2 KiB. No merge's output passes the segment cap
//! ([`Tiers`], THE CAP), and no manifest names a row its open would refuse (`format::Row`). Nothing of it grows with the records: the copy is a
//! k-way merge of the inputs' runs, its records found in key order one at a time, its payloads
//! and then its index streamed into a temporary file, renamed to its digest's name before the
//! sync and the flip (`Plain::stream_segment`). The simulated driver checks the records and
//! the index in flight on every compaction's writes, and the core what it built at once.
//! Three walks of the merge (count, payloads, index) because the digest hashes the header
//! first; one walk needs format 3 (`H(payloads) ‖ H(run) ‖ header ‖ footer head`): decided
//! 2026-11-20 to take it with the per-worker writer (D159), so one format bump, not two. It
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

use super::bloom::{BLOOM_ALLOC, BloomBuilder, BloomIndex, BloomMapped, BloomRef, ROOT_BITS_PER_KEY, root_bloom_digest};
use super::format::{
    self, Entry, FORMAT, HEAD_LEN, HeadRead, Lease, LostKind, LostMark, Manifest, NEVER, OFFSET_MOST, Retired,
    Root, SLOT_AT, Segment, Slot, aligned, record_crc,
};
use super::par::{Par, Serial};
use super::verified::{Boot, Checks, Unverified, Verified};
use super::lent::two_values;
use crate::{Corrupt, Key};

/// The lazy open's reads: [`Plain::find`], [`Plain::map_all`], the probe order.
mod probe;
pub use probe::{Found, Probe, Probes};

/// Minimum unique candidate entries in one commit namespace before parallelizing `TwoValues`
/// verification probes against prior committed segments via [`Par::for_each_mut_chunks`].
const PAR_TWO_VALUES_MIN_KEYS: usize = 32;

/// Bits per key for segment Bloom filters (matches `bloom::BITS_PER_KEY`).
const SEGMENT_BLOOM_BITS_PER_KEY: u64 = 12;

/// Minimum keys in a Bloom filter before using parallel [`BloomBuilder::build_par_from`].
const PAR_BLOOM_MIN_KEYS: usize = 4096;

/// Outcome of checking one unique candidate commit entry against prior committed segments.
#[derive(Clone, Copy)]
enum CommittedCheck {
    /// Not yet committed (or a replaceable pointer); lay out into the new segment.
    Keep,
    /// Already committed with identical tag, length, and CRC; omit from the new segment.
    SkipSame,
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

/// Builds a framed segment Bloom filter from a sorted `ENTRY`-byte `run`, using
/// [`BloomBuilder::build_par_from`] when large and `par.workers() > 1`.
fn bloom_from_run_par<P: Par, B: Allocator + Copy>(
    run: &[u8],
    digest: &ContentId,
    par: &P,
    alloc: B,
) -> blaze_own::Vec<u8, Kept> {
    let count = run.len() / ENTRY;
    if par.workers() <= 1 || count < PAR_BLOOM_MIN_KEYS {
        return BloomBuilder::from_run(run, digest);
    }
    BloomBuilder::build_par_from(
        count,
        |i| {
            let at = i.saturating_mul(ENTRY);
            run.get(at..at.saturating_add(32))
                .and_then(|slice| slice.first_chunk::<32>().copied())
                .unwrap_or([0u8; 32])
        },
        SEGMENT_BLOOM_BITS_PER_KEY,
        digest,
        par,
        alloc,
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

const DAY_NS: u64 = 24 * 60 * 6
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
//! A commit, a compaction slice and a scrub need a whole store; `Driven` asks [`Plain::map_all`]
//! before each.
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
        out
    }

    /// The record under `key` in `spaces` (asked in their order: in each, what this process
    /// holds uncommitted, then already-mapped rows, then an optional creation-generation hint,
    /// then remaining unmapped rows in probe order with verified Bloom filtering), mapping at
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
            // Pass 1: probe already-mapped segments first (zero syscalls / zero mmaps), starting
            // with the most recently hit segment for intra-commit locality (root -> pointer -> lines).
            let mut tried_last: Option<usize> = None;
            if let Some(last_row) = self.last_hit
                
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
//!   `SharedTyping` + `reader_persisting`, `BZIR01` fast path, `BLZLIR02` side-car capture,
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
use core::sync::atomic::{AtomicBool, AtomicU64, AtomicUsize, Ordering};
use core::time::Duration;

use blaze_code::record::Symbol as CodeSymbol;
use blaze_engine::code_pool::Worker;
use blaze_ladder::body_ids::{
    DeclaredList, LocalEnclosers, Make, Order, RowKind, WalkError,
};
use blaze_ladder::code_records::reads::Verdict;
use blaze_ladder::code_records::{Builder, CodeKey, content_key};
use blaze_ladder::front2::buckets::ShelfSource;
use blaze_ladder::front2::program::lazy::{
    BackingHeadsHandle, SharedLazyFront, SharedLazyFrontHandle,
};
use blaze_ladder::front2::source::Records;
use blaze_ladder::run::closure::{EpochReset, SharedTyping, WorkerEpochBudget};
use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, LtoProducerId, built_lir_cache_key};
use blaze_ladder::run::make_one::{
    BuiltLir, EmitMode, InstanceShown, LoweringCounts, MakeSizes, MakeWatch, Maker, NamesRecords,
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
use crate::run_parent::{
    CodeRefusal, CrossedSite, MOST_REFUSAL_WORDS, UnifiedFastPathStats,
};
use crate::test_loop::SuiteId;

use super::permit::PoolGrant;
use super::procs::{PROCS_WAIT, PoolClock, ProcsSide, WorkerProcsClient, WorkerProcsRelay};
use super::unified::{
    BlzlirBodyCache, DepBodyIrPool, DepBodyIrRecord, MAX_DEP_BZIR_ATTEMPTED, UnifiedMakeOutcome,
    UnifiedScratch, capture_built_lir_in, compile_blzlir_to_opt_with_cache_in,
    maybe_encode_dep_body_ir, reset_and_trim_scratch, try_make_unified,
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
) -> Maker<'n, PoolGrant<G>, T>
where
    T: Typing<RecordsProgram<'n>>,
{
    let mut maker = Maker::of_start(names, entry, start, typing, builder, watch, tables);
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
    pub(crate) fn share_front(&mut self, shared: SharedLazyFrontHandle) {
        self.inner.share_front(shared);
    }

    #[inline]
    pub(crate) fn set_export_override_crates(&mut self, crates: &[usize]) {
        self.inner.set_export_override_crates(crates);
    }

    #[inline]
    pub(crate) fn enable_lto_lir_capture(
        &mut self,
        machine: ExportLtoMachine,
        shared: SharedAlloc<'static>,
    ) {
        self.inner.enable_lto_lir_capture(machine, shared);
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
    pub(crate) fn encode_bzir01_in<A: Allocator + Copy>(
        &mut self,
        item: ItemKey,
        alloc: A,
    ) -> Option<Vec<u8, A>> {
        self.inner.encode_bzir01_in(item, alloc)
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
    pub(crate) fn build_lir_with_reach_in<'r, A: Allocator + Copy>(
        &mut self,
        grant: &G,
       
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
}

impl bstd::error::Why for Ignore {
    fn id(self) -> &'static str {
        match self {
            Ignore::SaidAsReach => "said-as-reach: the store's RootNamesUnheld for a carried page's index is returned as PagesError::Reach naming the same key and owner",
            Ignore::SaidAsPageRecord => "said-as-page-record: the snapshot refused a page's key; the read fails as PagesError::PageRecord naming the page and the key (blaze-engine's Copy PagesError carries no store error)",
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
/// certificate hits, incremental edits, and per-checkout cleanup (`blaze clean`).
pub(crate) fn scoped_root_name<'f>(checkout: &str, scope: crate::engine_check::CheckScope<'_>, frame: &'f Frame) -> blaze_own::String<&'f Frame> {
    match scope {
        crate::engine_check::CheckScope::Whole => root_name(checkout, frame),
        crate::engine_check::CheckScope::Test { packages, bin, bin_roots } => {
            let mut key = blaze_own::Vec::new_in(frame);
            let push_part = |buf: &mut blaze_own::Vec<u8, &'f Fram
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
            Some(At::Expansion(_)) => items.item(key).ok().flatten().and_then(|row| row.text).map_or(0, |span| span.len),
            _ => 0,
        },
        _ => {
            let lens = members.get_or_insert_with(|| member_lens(items, g));
            lens.binary_search_by_key(&key, |member| member.0).map_or(0, |at| lens[at].1)
        }
    };
    len.max(MIN_BODY_BYTES)
}

/// Bodies `from..to` of an entry predi
```

### Core Architecture Module: `crates/blaze-cli/src/engine_body_facts.rs`
```
//! A BODY'S RUN FACTS, kept as a record (run.md, "Run and test read the engine's answer", E1).
//!
//! The Bodies stage keeps nothing of a body but its row (a key, reads, the verdict digest), and
//! `run` and `test` need three more facts of each body: whether it is clean (its class), and
//! which items its check covers (what `work::body_payload` holds for the old request). They are
//! one small record a `BodyCheck` task, put beside its row (engine_check.rs, the Bodies put), and
//! this file is the one home of its bytes (rule 30): [`write`], the one reader [`read`] that
//! checks every length and order once (rule 74), and the one rule that gives a class from a
//! task's findings' rules ([`class_of`]), which `run_ids.rs` `verdict` asks too.
//!
//! The record holds a body's CLASS, never its findings' text: the findings are in the lines
//! record alone (rule 30). Its out is the row's verdict digest, so it moves with the row and
//! invalidates nothing of its own.
//!
//! Form 3 adds THE TYPED RECORD'S KEY (engine_body_record.rs `typed_key`, the key of that
//! record's bytes): how `run` finds a clean body's checked columns. The typed record is keyed by
//! its bytes because a clean body's verdict digest does not move with every column it holds
//! (engine_body_record.rs, THE KEY); this record, keyed by its own bytes too (engine_check.rs,
//! the Bodies put), moves with it.
//!
//! Form 4 adds THE UNIFIED `BZIR01` BODY IR KEY (`body_ir: Option<blaze_cas::Key>`), persisted
//! beside the body's run facts (Pillar #1).
//!
//! Form 5 adds THE CONTENT-ADDRESSED `BSD1` SEMANTIC-DEPS KEY (`semantic_deps: Option<blaze_drive::Key>`),
//! persisted beside the body's run facts (Rule 21: a clean body's verdict digest does not move when
//! its referenced dependencies change, so `BSD1` is keyed by its own bytes and referenced here).
//!
//! ```text
//! payload        "BRF2" | form u16 = 5 | tag u8 | 0 u8 | errors u32 | rule u16 | 0 u16 | count u32 | count * key [16] | typed | body_ir | semantic_deps
//! tag            0 clean (errors 0, rule 0) | 1 errors (errors >= 1, rule: the first error's rule)
//!                | 2 untyped (errors 0, rule: the not-typed rule) | 3 typed (errors 0, rule: the
//!                borrow-not-checked rule)
//! key            a covered item's checker key, `blaze_typeck::ItemKey` as 16 big-endian bytes, as
//!                `work::body_payload` holds them; sorted, strictly ascending (one each)
//! typed          0 u8 (no typed record) | 1 u8, then the typed record's store key [32]
//! body_ir        0 u8 (no BZIR01 record) | 1 u8, then the BZIR01 record's CAS key [32]
//! semantic_deps  0 u8 (not checked / no BSD1 record) | 1 u8, then the BSD1 record's store key [32]
//! ```
//!
//! Little-endian numbers, every unused byte zero: the bytes are a function of (class, covered
//! set, typed key, body_ir key, semantic_deps key) alone (rule 25), so two builders of one answer
//! write equal bytes.

use core::alloc::Allocator;

use blaze_own::Vec;

/// The payload's first four bytes: another form's are refused.
const MAGIC: [u8; 4] = *b"BRF2";

/// The form number after the magic.
/// Form 3: the typed record's key after the covered keys.
/// Form 4: the unified `BZIR01` body IR CAS key after the typed record key.
/// Form 5: the content-addressed `BSD1` semantic-deps store key after the body IR key.
const FORM: u16 = 5;

/// The mark after the covered keys: no typed record, or its 32-byte store key after it.
const NO_TYPED: u8 = 0;
const TYPED_AT: u8 = 1;

/// The mark after the typed slot: no `BZIR01` record, or its 32-byte CAS key after it.
const NO_BODY_IR: u8 = 0;
const BODY_IR_AT: u8 = 1;

/// The mark after the body-IR slot: no `BSD1` record, or its 32-byte store key after it.
const NO_SEMANTIC_DEPS: u8 = 0;
const SEMANTIC_DEPS_AT: u8 = 1;

/// A store key's bytes.
const STORE_KEY: usize = 32;

/// The head's bytes: everything before the keys.
const HEAD: usize = 20;

/// One covered key's bytes.
const KEY: usize = 16;

const CLEAN: u8 = 0;
const ERRORS: u8 = 1;
const UNTYPED: u8 = 2;
const TYPED: u8 = 3;

/// What a body's check came to, as `run` needs it: the only class a program may call into is
/// `Clean`.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) enum Class {
    /// Checked whole, no error.
    Clean,
    /// Checked, `errors` findings that are errors (at least one, by its type: a record saying
    /// none is refused by [`read`] as [`BodyFactsError::NoErrors`]); the rule of the first.
    Errors { errors: core::num::NonZeroU32, first: u16 },
    /// Types checked whole, no error; the borrow check refused or not run: the rule of the note
    /// that says so (`BORROWS_NOT_CHECKED`). Borrows never change what a body does.
    Typed { rule: u16 },
    /// Refused, panicked, or its types not checked to the end: the rule that says so
    /// (`TYPES_NOT_CHECKED`, or `NOT_RUN` for a refusal, a panic or a body no check ran).
    Untyped { rule: u16 },
}

/// A body's run facts as [`read`] gives them: the class, covered items' keys, typed record key,
/// unified `BZIR01` body IR CAS key, and content-addressed `BSD1` semantic-deps key in place.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) struct BodyFacts<'a> {
    pub(crate) class: Class,
    /// The checker keys of the items the task covers (16 big-endian bytes each, the form
    /// `work::body_payload` holds), sorted, one each.
    pub(crate) covers: &'a [[u8; KEY]],
    /// The store key of the body's typed record (engine_body_record.rs `typed_key`): `None`
    /// when its check kept none (findings, stalled goals, not checked whole).
    pub(crate) typed: Option<blaze_drive::Key>,
    /// The CAS key of the body's unified `BZIR01` record (Form 4, Pillar #1): `None` when no
    /// unified IR record was persisted for this body.
    pub(crate) body_ir: Option<blaze_cas::Key>,
    /// The content-addressed CAS key of this checked body's `BSD1` semantic dependency-prefix
    /// record (Form 5, Rule 21): `None` when the body was not checked whole.
    pub(crate) semantic_deps: Option<blaze_drive::Key>,
}

impl<'a> BodyFacts<'a> {
    /// Constructs a [`BodyFacts`] value explicitly naming all fields.
    #[allow(dead_code, reason = "constructor helper for Form 5 BodyFacts callers")]
    pub(crate) const fn new(
        class: Class,
        covers: &'a [[u8; KEY]],
        typed: Option<blaze_drive::Key>,
        body_ir: Option<blaze_cas::Key>,
        semantic_deps: Option<blaze_drive::Key>,
    ) -> BodyFacts<'a> {
        BodyFacts { class, covers, typed, body_ir, semantic_deps }
    }

    /// Constructs a [`BodyFacts`] with `body_ir: None` and `semantic_deps: None`.
    #[allow(dead_code, reason = "constructor helper for callers without a BZIR01 or BSD1 key")]
    pub(crate) const fn without_body_ir(
        class: Class,
        covers: &'a [[u8; KEY]],
        typed: Option<blaze_drive::Key>,
    ) -> BodyFacts<'a> {
        BodyFacts { class, covers, typed, body_ir: None, semantic_deps: None }
    }

    /// The covered checker keys as the old request's payload gives them (`BodyPayload::covered`).
    pub(crate) fn covered(&self) -> impl ExactSizeIterator<Item = blaze_typeck::ItemKey> + '_ {
        self.covers.iter().map(|key| blaze_typeck::ItemKey(u128::from_be_bytes(*key)))
    }
}

/// Why bytes are not a facts record, or why a record cannot be written: each names what.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) enum BodyFactsError {
    /// Shorter than the head.
    Short { len: usize },
    /// Another form's magic.
    Magic { found: [u8; 4] },
    /// Another form number.
    Form { found: u16 },
    /// A class tag that is none of the three.
    Tag { tag: u8 },
    /// A field the class does not use is not zero.
    Fields { tag: u8 },
    /// An errors class whose error count is zero: no verdict (finding 13).
    NoErrors,
    /// A byte that must be zero is not, at this offset.
    Reserved { at: usize },
    /// The head's key count and the bytes disagree.
    Size { count: u32, len: usize },
    /// The keys are not sorted one each, at this key (the later of the two).
    Unsorted { at: usize },
    /// More keys than the count's 32 bits hold (a write).
    TooMany { count: usize },
    /// The mark after the covered keys is neither "no typed record" nor "its key follows".
    TypedMark { mark: u8 },
    /// The mark after the typed slot is neither "no BZIR01 record" nor "its key follows".
    BodyIrMark { mark: u8 },
    /// The mark after the body-IR slot is neither "no BSD1 record" nor "its key follows".
    SemanticDepsMark { mark: u8 },
}

impl core::fmt::Display for BodyFactsError {
    fn fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        match self {
            BodyFactsError::Short { len } => write!(f, "a body's run facts of {len} bytes, shorter than their {HEAD}-byte head (engine_body_facts.rs `read`)"),
            BodyFactsError::Magic { found } => write!(f, "a body's run facts of form {found:?}, not {MAGIC:?} (engine_body_facts.rs `read`)"),
            BodyFactsError::Form { found } => write!(f, "a body's run facts of form number {found}, not {FORM} (engine_body_facts.rs `read`)"),
            BodyFactsError::Tag { tag } => write!(f, "a body's run facts of class tag {tag}, none of 0 (clean), 1 (errors), 2 (untyped), 3 (typed) (engine_body_facts.rs `read`)"),
            BodyFactsError::Fields { tag } => write!(f, "a body's run facts of class tag {tag} whose error count or rule is not what the class holds (engine_body_facts.rs `read`)"),
            BodyFactsError::NoErrors => f.write_str("a body's run facts of class tag 1 (errors) with an error count of zero (engine_body_facts.rs `read`)"),
            BodyFactsError::Reserved { at } => write!(f, "a body's run facts whose byte {at} is not zero (engine_body_facts.rs `read`)"),
            BodyFactsError::Size { count, len } => write!(f, "a body's run facts naming {count} covered keys in
```

### Core Architecture Module: `crates/blaze-cli/src/engine_body_plan.rs`
```
//! Which unit of a crate checks each body: decided from the units' records alone (lane RP1).
//!
//! A package's units are crates of their own (the crate list's rows: the lib, each bin, the lib's
//! test harness, each integration test), each with its cfg set (blaze-unit-graph resolve.rs
//! `unit_cfg`: `test` on a test harness, `feature = ".."` for each feature on). Which files and
//! items a unit holds is its names task's decision, recorded in its items record (its file rows,
//! and its items under the unit's cfg). The planner outlines files forward from text, cfg-blind
//! (engine_check.rs `plan`): `#[cfg(test)] mod tests;` names `src/tests.rs` for every unit of the
//! crate. Which units REACH a file, and which hold a ROW of a body, is read against what plan time
//! knows of each unit's cfg (engine_plan_cfg.rs, D191's cfg-aware holders: a unit's `test`, in
//! three values): the lib unit with no build script does not reach `src/tests.rs`
//! ([`reached_under`]), and has no row of a `#[cfg(test)]` entry; a test build has none of a
//! `#[cfg(not(test))]` one. What plan time cannot decide keeps every reacher's row, counted.
//!
//! THE RULE (D191: every unit that holds a body checks it). A body's rows are planned from text,
//! one for each member unit whose module tree reaches its file ([`Reach`]) and whose `test` does
//! not cut the body's entry (engine_plan_cfg.rs [`Cut`]), in rank
//! (non-test units first, then the crate list's order): the first keeps the body's plain name
//! (the BASE row, the name a body one unit reaches has always had), each other's row is the name
//! at its view (blaze-drive view.rs `at_view`, the one spelling; [`ViewPlan`] the strategy). Each
//! row is its own unit's alone ([`Holders::decide`]): checked in that unit's world when its
//! records hold the body, else said the way that unit's records say it. A unit's refusal (its
//! records could not be read) refuses its own row; another unit's row of the body is checked.
//! What no unit holds is no unit's body, never a refusal:
//! - a file no unit's items record lists (a `cfg` on its `mod` cut it in every unit): its rows
//!   are no unit's, each with no finding; ONE note for the file, a block of the lines record
//!   under the file's own name with no engine row (so a certificate replays it and no finding
//!   stops one), counted ([`Outside::lines`]);
//! - an entry of a held file no holding unit's records hold (a `cfg` inside the file, or a macro
//!   that replaced it): no unit's body; counted in the plan's line, no note each.
//!
//! A row whose unit does not hold the body (its file's `mod` cut by the unit's cfg, its entry
//! left out: `#[cfg(test)] fn only_in_tests` in the lib's row) is done with no finding and no
//! check: nothing of it is called checked.
//!
//! WHAT A ROW READS (rule 21). A row that is not its unit's body reads its unit's items section's
//! cell (`NameCell::Whole { section: Items }`, which moves when its file rows or items move: a
//! `#[cfg(test)]` taken off `mod tests;` adds the file to the lib unit's rows), or its names
//! record whole when its crate has no cell table ([`Holders::cells`]): the unit that comes to hold
//! the body enters its row again. A checked row reads its own unit's records through the checker,
//! so its unit's losing the body moves those reads. Which units reach a file is the plan's (each
//! row's NAME): a `mod` that moves a reach moves the reached file's plan.

use core::fmt;

use blaze_drive::cells::Cell;
use blaze_drive::key::ABSENT;
use blaze_drive::view::{MemberView, UnitView, ViewKey, ViewPlan, at_view};
use blaze_drive::{Kind, Locate, Name};
use blaze_engine::{CellId, Task, View};
use blaze_ids::ContentId;
use blaze_own::{AVec, Vec};
use blaze_scope::names_cells::{NameCell, Section};
use blaze_world::crate_list::{CrateGraph, CrateList};
use bstd::mem::Frame;
use std::alloc::Global;

use crate::engine_plan_cfg::{Cut, PlanCuts, file_cuts, part_cut};
use crate::engine_tasks::{CELLS, Outlined, WHOLE};
use blaze_expand::Tri;

/// Where the rule is (rule 19).
const RULE: &str = "engine_body_plan.rs";

/// The words of an entry a unit holds the file of, but whose records hold no body at the entry
/// (engine_bodies.rs `groups`): not that unit's body ([`BodyIs::Absent`]), never a refusal.
pub(crate) const ENTRY_ABSENT: &str = "no body of its crate's records is at this entry (a `cfg` left it out, or a macro replaced it)";

/// The refusal of a planned body whose file a unit holds, but whose records' walk of the file
/// listed no entry at its name: a fault of the plan or the records, named (rule 3).
pub(crate) const NO_ENTRY: &str = "its crate's records list no entry with a body at this name, though they hold its file (engine_body_plan.rs `decide`)";

/// The refusal of a row whose unit the plan's reach gives the file, and which made no claim on
/// it while others did: the setup did not visit the unit whose row was entered (engine_bodies.rs
/// `groups`), a fault named (rule 3), read nothing, so owed and entered again.
pub(crate) const NO_CLAIM: &str = "its unit made no claim on its file though the plan's reach gives the unit this file (engine_bodies.rs `groups` did not visit the unit whose row was entered)";

/// The domain of the out of a body no unit holds.
const OUTSIDE_DOMAIN: &str = "blaze-cli engine bodies no unit's 1";

/// The domain of a plan note's block name ([`note_name`]).
const NOTE_DOMAIN: &str = "blaze-cli engine body plan file note 1";

/// The domain of a shared body's row source ([`source_at_views`]).
const VIEWS_DOMAIN: &str = "blaze-cli engine body rows at views 1";

/// The domain of a body's row source folded with its cumulative cfg-attribute chain
/// ([`source_with_cfg`]).
const CFG_SOURCE_DOMAIN: &str = "blaze-cli engine body row cfg 1";

/// Folds the cumulative cfg-attribute chain hash (file `#![cfg]`s + enclosing ancestors' `#[cfg]`s
/// + entry's own `#[cfg]`s) into a body's `source` so editing any enclosing `#[cfg]` moves the
/// body's task key directly without needing `Decision::Absent` to read `Section::Items` (rule 21).
pub(crate) fn source_with_cfg(source: ContentId, cfg: ContentId) -> ContentId {
    let mut h = blaze_ids::Hasher::new(CFG_SOURCE_DOMAIN);
    h.update(&source.0);
    h.update(&cfg.0);
    h.finish()
}

/// The source of each row of a body two units or more reach (D191): its text's source and every
/// such unit's view, in rank. A row's block names the units its body's rows are at
/// (engine_lines.rs `VIEW`, how a finding only some rows hold is printed), so they are inputs of
/// its key (rule 21): a unit that comes to reach the file, or leaves it, enters every row of its
/// bodies again, and a standing row's block never names a stale set. A body one unit reaches
/// keeps its text's source: its row and its output are as before D191.
pub(crate) fn source_at_views(source: ContentId, views: &[ViewKey]) -> ContentId {
    let mut h = blaze_ids::Hasher::new(VIEWS_DOMAIN);
    h.update(&source.0);
    for view in views.iter() {
        h.update(&view.0.0);
    }
    h.finish()
}

/// One unit of the crate list, as a decision reads it.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) struct Unit {
    /// Its `CrateScope` task's name.
    pub(crate) name: Name,
    /// The first 8 bytes of its crate key: whose cells a `NameCell` names.
    pub(crate) prefix: [u8; 8],
    /// Its cfg holds `test` (a test harness): ranked after every unit without.
    pub(crate) test: bool,
}

/// What one unit's records say of one file its module tree reaches.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) enum FileIs {
    /// Its items record lists the file, and the file's entries were read through its records.
    Held,
    /// Its items record lists no file at the path: a `cfg` on the `mod` cut it in this unit.
    NotHeld,
    /// The unit's records could not say (they did not open, its scope was cut, its file's text
    /// did not read): refused by name.
    Refused(&'static str),
}

/// One unit's word on one file, by the file's name: a claim is made without the file's outline
/// (a standing member's claims are its members record's, engine_members_record.rs), and a
/// decision asks the claims of its task's file by name ([`Holders::decide`]).
#[derive(Clone, Copy, Debug)]
pub(crate) struct FileClaim<'f> {
    /// The file's `FileItems` name.
    pub(crate) file: Name,
    pub(crate) unit: u32,
    pub(crate) is: FileIs,
    /// The cells its refusal is a function of (plan row A8), or, for a held file, those a body
    /// the records do not list is refused on.
    pub(crate) reads: &'f [CellId],
}

/// What one unit's records say of one body (an outline entry) of a file it holds.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) enum BodyIs {
    /// The records hold it: the unit can check it.
    Held,
    /// The records hold no body at the entry ([`ENTRY_ABSENT`]): not this unit's body.
    Absent,
    /// The records hold it but cannot give it a check, and why.
    Refused(&'static str),
}

impl BodyIs {
    /// A body's word from a refusal's words: [`ENTRY_ABSENT`] is no refusal.
    pub(crate) fn of_refusal(why: &'static str) -> BodyIs {
        if why == ENTRY_ABSENT { BodyIs::Absent } else { BodyIs::Refused(why) }
    }
}

/// One unit's word on one body; `took` is the caller's index of what it found for it.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) struct BodyClaim {
    pub(crate) name: Name,
    pub(crate) unit: u32,
    pub(crate) is: BodyIs,
    pub(crate) took: u32,
}

/// What one unit's row of one body is ([`Holders::decide`]).
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) enum Decision {
    /// No member unit claimed its file (no unit's module tree reaches it).
    Unreached,
    /// The unit's records hold it: the unit checks it (`took`: its claim's index).
    Taken { took: u32, unit: u32 },
    /// The unit's records refused it, or refused its file.
    Refused { 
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

### Incident Patch 1: `19140785` (2026-12-07)
**Commit Message**: site: fix hashed piano.js 404, share AudioContext across bundles, and guard /_/ JS imports (#3302)

Fixes silent ambient felt piano on https://ix.dev/blaze/:

1. Pass content-hashed piano.js via data-piano (opening("/js/piano.js")) in gen/home.ts and read it in client/home.ts instead of new URL("./piano.js", import.meta.url), which resolved to /blaze/_/piano.js (404) under hashed /_/<hash>.js assets; also clear cached pianoPromise on failure.
2. Store SharedAudioWorld singleton on globalThis[Symbol.for("blaze.sharedAudioWorld")] in audio-world.ts so separate Bun bundles (hero.js and piano.js) share one AudioContext and dark wooden hall, letting an early hero unlock play the piano at 10s without autoplay blocking.
3. Bump ambient piano MASTER_LEVEL from 0.42 to 0.62 for clear laptop-speaker audibility alongside hero SFX.
4. Prevent-by-construction: fail bun run build loudly if any immutable /_/<hash>.js asset contains import.meta.url or relative imports, and add a headless Chrome browser:home check in preview-check.ts verifying 0 404s, 0 pageerrors, and working lazy hashed piano.js loading.

**File**: `site/client/home.ts` (modified, +39/-29)
```diff
@@ -259,42 +259,52 @@ window.addEventListener(
 // `home.js` stays lean on slow mobile networks without changing the ~10 s delayed start or click behavior.
 const pianoButtons = [...document.querySelectorAll<HTMLButtonElement>('button.piano-toggle')];
 const pianoTipTpl = document.querySelector<HTMLTemplateElement>('template[data-tip-key="piano"]');
-const pianoUrl = new URL('./piano.js', import.meta.url).href;
+const pianoAttr = document.querySelector<HTMLElement>('[data-piano]')?.dataset.piano;
+const pianoUrl = pianoAttr ? new URL(pianoAttr, location.href).href : null;
 let pianoInst: AmbientPiano | null = null;
 let pianoPaused = false;
-let pianoPromise: Promise<AmbientPiano> | null = null;
-const loadPiano = (): Promise<AmbientPiano> =>
-	(pianoPromise ??= (import(pianoUrl) as Promise<{ mountAmbientPiano(opts: MountOptions): AmbientPiano }>).then(({ mountAmbientPiano }) => {
-		const inst = mountAmbientPiano({
-			buttons: pianoButtons,
-			delayMs: Math.max(0, 10_000 - performance.now()),
-			onState: (state) => {
-				const label =
-					state === 'playing'
-						? 'Ambient felt piano · Click to mute'
-						: state === 'muted'
-							? 'Ambient felt piano (muted) · Click to play'
-							: 'Ambient felt piano · Click to play';
-				for (const b of pianoButtons) b.setAttribute('aria-label', label);
-				if (pianoTipTpl) {
-					const div = pianoTipTpl.content.firstElementChild;
-					if (div) div.textContent = label;
-				}
-				if (activeTip && pianoButtons.includes(activeTip as HTMLButtonElement) && pop && !pop.hidden) {
-					showTip(activeTip);
-				}
-			},
-		});
-		pianoInst = inst;
-		if (pianoPaused) inst.setExternalPause(true);
-		return inst;
-	}));
+let pianoPromise: Promise<AmbientPiano | null> | null = null;
 let pianoClicked = false;
+const loadPiano = (): Promise<AmbientPiano | null> => {
+	if (!pianoUrl) return Promise.resolve(null);
+	return (pianoPromise ??= (import(pianoUrl) as Promise<{ mountAmbientPiano(opts: MountOptions): AmbientPiano }>)
+		.then(({ mountAmbientPiano }) => {
+			const inst = mountAmbientPiano({
+				buttons: pianoButtons,
+				delayMs: Math.max(0, 10_000 - performance.now()),
+				onState: (state) => {
+					const label =
+						state === 'playing'
+							? 'Ambient felt piano · Click to mute'
+							: state === 'muted'
+								? 'Ambient felt piano (muted) · Click to play'
+								: 'Ambient felt piano · Click to play';
+					for (const b of pianoButtons) b.setAttribute('aria-label', label);
+					if (pianoTipTpl) {
+						const div = pianoTipTpl.content.firstElementChild;
+						if (div) div.textContent = label;
+					}
+					if (activeTip && pianoButtons.includes(activeTip as HTMLButtonElement) && pop && !pop.hidden) {
+						showTip(activeTip);
+					}
+				},
+			});
+			pianoInst = inst;
+			if (pianoPaused) inst.setExternalPause(true);
+			return inst;
+		})
+		.catch((e: unknown) => {
+			pianoPromise = null;
+			pianoClicked = false;
+			console.warn('blaze: ambient piano failed to load:', e);
+			return null;
+		}));
+};
 for (const b of pianoButtons) {
 	b.addEventListener('click', () => {
 		if (!pianoInst && !pianoClicked) {
 			pianoClicked = true;
-			void loadPiano().then((p) => p.toggle());
+			void loadPiano().then((p) => p?.toggle());
 		}
 	});
 }
```

**File**: `site/client/lib/ambient-piano.ts` (modified, +2/-2)
```diff
@@ -44,8 +44,8 @@ export type MountOptions = {
 
 const STORAGE_KEY = 'bz.piano.mute';
 const DEFAULT_DELAY_MS = 10_000;
-/** Tasteful background reading level (~6 dB gentler than a foreground instrument). */
-const MASTER_LEVEL = 0.42;
+/** Warm background reading level clearly audible on laptop speakers alongside hero SFX. */
+const MASTER_LEVEL = 0.62;
 /** Lush hall distance and warm wool-felt damping (matching Nuance's sweet spot). */
 const DISTANCE = 0.74;
 const FELT = 0.7;
```

**File**: `site/client/lib/audio-world.ts` (modified, +10/-4)
```diff
@@ -257,10 +257,15 @@ export function playHarmonicTone(
 	);
 }
 
-let singleton: SharedAudioWorld | null = null;
+const SHARED_AUDIO_WORLD_KEY = Symbol.for('blaze.sharedAudioWorld');
+
+type GlobalWithAudioWorld = typeof globalThis & {
+	[SHARED_AUDIO_WORLD_KEY]?: SharedAudioWorld;
+};
 
 export function getSharedAudioWorld(): SharedAudioWorld {
-	if (singleton) return singleton;
+	const g = globalThis as GlobalWithAudioWorld;
+	if (g[SHARED_AUDIO_WORLD_KEY]) return g[SHARED_AUDIO_WORLD_KEY];
 
 	let ctx: AudioContext | null = null;
 	let graph: SharedAudioGraph | null = null;
@@ -372,7 +377,7 @@ export function getSharedAudioWorld(): SharedAudioWorld {
 		return graph;
 	};
 
-	singleton = {
+	const world: SharedAudioWorld = {
 		get ctx() {
 			return ctx;
 		},
@@ -384,5 +389,6 @@ export function getSharedAudioWorld(): SharedAudioWorld {
 			return () => listeners.delete(fn);
 		},
 	};
-	return singleton;
+	g[SHARED_AUDIO_WORLD_KEY] = world;
+	return world;
 }
```

**File**: `site/gen/build.ts` (modified, +11/-0)
```diff
@@ -136,6 +136,17 @@ const xmlEsc = (s: string) => s.replace(/&/g, '&amp;').replace(/</g, '&lt;').rep
 function immutable(p: string): string {
 	const built = path.join(dist, p);
 	const bytes = readFileSync(existsSync(built) ? built : path.join(root, 'static', p));
+	if (path.extname(p) === '.js') {
+		const text = bytes.toString('utf8');
+		const badRelative = /\bimport\.meta\.url\b/.test(text)
+			? 'import.meta.url'
+			: /\bimport\(\s*["']\.\.?\//.exec(text)?.[0] ?? /\bfrom\s*["']\.\.?\//.exec(text)?.[0];
+		if (badRelative) {
+			throw new Error(
+				`${p}: hashed immutable JS assets are served under /_/<hash>.js, so relative reference \`${badRelative}\` will 404 in production; pass sibling asset URLs via data-* attributes using opening(...) instead.`,
+			);
+		}
+	}
 	const named = `/_/${createHash('sha256').update(bytes).digest('hex').slice(0, 16)}${path.extname(p)}`;
 	write(path.join(dist, named), bytes);
 	return named;
```

**File**: `site/gen/home.ts` (modified, +1/-1)
```diff
@@ -884,7 +884,7 @@ ${headAssets(href, true)}
 </head>
 <body class="home">
 ${renderDefs()}
-<main class="page-home" data-events="${esc(href('/e'))}">
+<main class="page-home" data-events="${esc(href('/e'))}" data-piano="${esc(opening('/js/piano.js'))}">
   <nav class="rail-toc" aria-label="On this page">${rail}</nav>
 
   <section class="hero machine" id="top">
```

**File**: `site/scripts/preview-check.ts` (modified, +47/-0)
```diff
@@ -27,6 +27,7 @@ import { createHash } from 'node:crypto';
 import { cpSync, existsSync, mkdirSync, mkdtempSync, readFileSync, rmSync, symlinkSync, writeFileSync } from 'node:fs';
 import { tmpdir } from 'node:os';
 import path from 'node:path';
+import { chromium } from 'playwright-core';
 
 const SITE = path.join(import.meta.dir, '..');
 const DIST = path.join(SITE, 'dist');
@@ -205,6 +206,51 @@ async function checks(base: string): Promise<Result[]> {
 	return out;
 }
 
+/**
+ * Loads the served production-hashed home page in headless Chrome against `wrangler dev`, clicks `.piano-toggle`
+ * to exercise the lazy-loaded hashed `piano.js` bundle, and fails on any HTTP >= 400 or uncaught pageerror.
+ */
+async function checkBrowserHome(base: string): Promise<Result> {
+	const browser = await chromium.launch({
+		executablePath: '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome',
+		headless: true,
+	});
+	try {
+		const page = await browser.newPage({ viewport: { width: 1280, height: 800 } });
+		const failures: string[] = [];
+		const pianoHits: string[] = [];
+		page.on('pageerror', (e) => failures.push(`pageerror: ${e.message}`));
+		page.on('response', (r) => {
+			if (r.url().startsWith(base) && r.status() >= 400) failures.push(`HTTP ${r.status()} ${r.url()}`);
+		});
+		await page.goto(`${base}/`, { waitUntil: 'domcontentloaded', timeout: 20_000 });
+		const pianoUrl = await page.$eval('[data-piano]', (el) => el.getAttribute('data-piano')).catch(() => null);
+		if (!pianoUrl || !pianoUrl.includes('/_/')) {
+			failures.push(`missing hashed [data-piano] attribute (got ${JSON.stringify(pianoUrl)})`);
+		} else {
+			page.on('response', (r) => {
+				if (r.url().endsWith(pianoUrl) && r.status() === 200) pianoHits.push(pianoUrl);
+			});
+		}
+		await page.click('button.piano-toggle', { force: true });
+		const playing = await page
+			.waitForSelector('button.piano-toggle[data-piano-state="playing"][aria-pressed="true"]', { timeout: 6_000 })
+			.then(
+				() => true,
+				() => false,
+			);
+		if (!playing) failures.push('button.piano-toggle never transitioned to data-piano-state="playing" after click');
+		if (pianoUrl && pianoHits.length === 0) failures.push(`hashed piano module ${pianoUrl} was never fetched with HTTP 200`);
+		return {
+			name: 'browser:home',
+			ok: failures.length === 0,
+			detail: failures.length ? failures.join('; ') : `0 404s, 0 pageerrors, lazy ${pianoUrl} loaded and playing`,
+		};
+	} finally {
+		await browser.close();
+	}
+}
+
 const failures: string[] = [];
 const report: Record<string, unknown> = { mp4: { bytes: mp4.length, v } };
 try {
@@ -214,6 +260,7 @@ try {
 		let results: Result[];
 		try {
 			results = await checks(site.base);
+			if (!control) results.push(await checkBrowserHome(site.base));
 		} finally {
 			await site.stop();
 		}
```

---

### Incident Patch 2: `ed7c6a4c` (2026-12-07)
**Commit Message**: fix(cli): fix run_own block-local use and unsaid fleet PGO error handling (#3282)

**File**: `crates/blaze-cli/src/own_process.rs` (modified, +5/-3)
```diff
@@ -1154,8 +1154,10 @@ pub(crate) fn run_own<'h, F: Front<Maker = crate::run_parent::VerifiedRunMaker<'
                     digest.id(&context.type_arg_shape_digest);
                 }
                 let digest = digest.finish();
-                use blaze_ids::producer::{Producers, Row};
-                builder.producer = Producers::of_code(&[], &[(Row::CodeBuilder, digest.0)]).get();
+                builder.producer = blaze_ids::producer::Producers::of_code(
+                    &[],
+                    &[(blaze_ids::producer::Row::CodeBuilder, digest.0)],
+                ).get();
                 let mut start = blaze_ids::Hasher::new("blaze witness specialization start list 1");
                 start.id(&today.name.id());
                 start.id(&digest);
@@ -2608,7 +2610,7 @@ pub(crate) fn run_own<'h, F: Front<Maker = crate::run_parent::VerifiedRunMaker<'
     }
     if fleet_stats.pgo_hits != 0 {
         fleet_stats.count_used(&fleet_warmed, &pre_opt_cas_keys, &opt_cas_keys);
-        err.line(cx, format_args!("blaze run fleet PGO: {fleet_stats}")).map_err(OwnError::Out)?;
+        keep_unsaid(&mut unsaid, err.line(cx, format_args!("blaze run fleet PGO: {fleet_stats}")));
     }
     for &key in blzlir_cas_keys.iter() {
         walked.push(key);
```

---

### Incident Patch 3: `d43fac0b` (2026-12-07)
**Commit Message**: fix(cas,cli): eliminate PtrHash 100k eviction-cycle hang, cap Verified::find index build, and add coordinator stall diagnostics (#3306)

**File**: `crates/blaze-cas/src/frontier_tests.rs` (modified, +37/-0)
```diff
@@ -80,6 +80,43 @@ fn ribbon_size_and_false_positive_rate() {
     }
 }
 
+#[test]
+fn ptrhash_builds_100k_bounded() {
+    let alloc = crate::plain::test_root();
+    let keys: Vec<_> = (0..100_000).map(key).collect();
+    let start = std::time::Instant::now();
+    let hash = PtrHash::build(&keys, &alloc).expect("build PtrHash at 100k");
+    let elapsed = start.elapsed();
+    let view = PtrHashRef::from_bytes(hash.as_bytes()).expect("valid PtrHash");
+    let mut occupied = vec![false; keys.len()];
+    for key in &keys {
+        let at = view.index(key);
+        assert!(!occupied[at]);
+        occupied[at] = true;
+    }
+    assert!(occupied.iter().all(|&used| used));
+    let bits = (hash.as_bytes().len() * 8) as f64 / keys.len() as f64;
+    println!("PtrHash n=100000 build={elapsed:?} bits/key={bits:.4}");
+    assert!(bits <= 3.0);
+}
+
+#[test]
+fn ptrhash_remap_decodes_across_u16_boundary() {
+    for (count, width) in [(65_536u32, 2), (65_537, 3)] {
+        let buckets = (count as usize * 4).div_ceil(13);
+        let remap = 8 + buckets;
+        let mut bytes = vec![0; remap + count as usize / 50 * width];
+        bytes[..4].copy_from_slice(&count.to_le_bytes());
+        bytes[remap..remap + width].copy_from_slice(&(count - 1).to_le_bytes()[..width]);
+        assert!(PtrHashRef::from_bytes(&bytes).is_some());
+        assert!(PtrHashRef::from_bytes(&bytes[..bytes.len() - 1]).is_none());
+        if width == 3 {
+            bytes[remap..remap + width].copy_from_slice(&count.to_le_bytes()[..width]);
+            assert!(PtrHashRef::from_bytes(&bytes).is_none());
+        }
+    }
+}
+
 #[test]
 fn ptrhash_round_trip_is_bijective() {
     let alloc = crate::plain::test_root();
```

**File**: `crates/blaze-cas/src/plain/frontier_tests.rs` (modified, +24/-0)
```diff
@@ -51,6 +51,30 @@ fn re_pgm_serves_sealed_sorted_segment_lookups() {
     assert_eq!(reader.core().sealed_index_probes().re_pgm_hits, 128);
 }
 
+#[test]
+fn large_sealed_segment_skips_ptrhash() {
+    let alloc = Kept(MemTag::Store);
+    let mut store = Driven::with(Sim::new(37, Faults::default()), Path::new("/sim"), config(0, 1, alloc), alloc).expect("open writer");
+    let count = 16_500u32;
+    for n in 0..count {
+        store.put(key(n), Namespace::LOCAL, Tag(1), &n.to_le_bytes()).expect("put record");
+    }
+    let committed = store.commit_with(&[]).expect("commit records");
+    assert_eq!(committed.segments.len(), 1);
+    assert!(store.seal_foreground().expect("seal segment"));
+    let mut reader = Driven::with(store.into_driver(), Path::new("/sim"), config(1, 2, alloc), alloc).expect("reopen sealed segment");
+    for n in [0, count / 2, count - 1] {
+        let found = reader.get(&key(n)).expect("read committed key").expect("present");
+        assert_eq!(reader.got(found).bytes, &n.to_le_bytes());
+        let mut absent = key(n);
+        absent.0.0[31] ^= 1;
+        assert!(reader.get(&absent).expect("probe matching prefix").is_none());
+    }
+    let probes = reader.core().sealed_index_probes();
+    assert_eq!(probes.ptrhash_hits, 0);
+    assert_eq!(probes.re_pgm_hits, 3);
+}
+
 #[test]
 fn lthash_ribbon_ptrhash_track_and_probe_a_sealed_segment() {
     let alloc = Kept(MemTag::Store);
```

**File**: `crates/blaze-cas/src/plain/verified.rs` (modified, +8/-4)
```diff
@@ -146,6 +146,7 @@ impl SealedIndex {
     // Interpolation search is cheap for short runs, and building a hash for
     // every short-lived compaction run costs much more than probing it.
     const MIN_ENTRIES: usize = 256;
+    const MAX_ENTRIES: usize = 16_384;
 
     fn build(run: &[u8]) -> Option<Self> {
         let count = run.len() / ENTRY;
@@ -166,6 +167,8 @@ impl SealedIndex {
     }
 }
 
+const RE_PGM_MAX_ENTRIES: usize = 65_536;
+
 /// How many full checks one process made: one per segment of an earlier boot at most.
 #[derive(Clone, Copy, PartialEq, Eq, Debug, Default)]
 pub struct Checks {
@@ -292,7 +295,8 @@ impl Verified {
     pub(crate) fn find(&self, key: &Key) -> IndexProbe {
         let run = self.run();
         let count = run.len() / ENTRY;
-        if self.seg.sealed && count >= SealedIndex::MIN_ENTRIES
+        // Keep first-read construction bounded. Large sealed runs use the sorted index.
+        if self.seg.sealed && (SealedIndex::MIN_ENTRIES..=SealedIndex::MAX_ENTRIES).contains(&count)
             && let Some(index) = self.index.get_or_init(|| SealedIndex::build(run))
         {
             if !index.filter.as_ref().may_contain(&key.0.0) {
@@ -301,9 +305,9 @@ impl Verified {
             let row = index.rows[index.hash.as_ref().index(&key.0.0)] as usize;
             return IndexProbe::Perfect((format::key_at(run, row) == key.0).then_some(row));
         }
-        // A short sealed run can use the learned directory without paying to
-        // build a hash table. Equal prefixes stay on the digest-sorted path.
-        if self.seg.sealed && count >= 64
+        // A bounded sealed run can use the learned directory without a hash table.
+        // Larger runs and runs with equal prefixes stay on the digest-sorted path.
+        if self.seg.sealed && (64..=RE_PGM_MAX_ENTRIES).contains(&count)
             && let Some(index) = self.learned.get_or_init(|| {
                 RePgm::build_by(count, |i| digest_prefix(&format::key_at(run, i).0), 8, BLOOM_ALLOC).ok()
             })
```

**File**: `crates/blaze-cas/src/ptrhash.rs` (modified, +23/-5)
```diff
@@ -8,6 +8,8 @@ use core::alloc::Allocator;
 
 const HEADER: usize = 8;
 const EMPTY: usize = usize::MAX;
+const SEEDS: u32 = 8;
+const MAX_BUCKET_MEMBERS: usize = 64;
 
 pub struct PtrHash<A: Allocator> {
     bytes: Vec<u8, A>,
@@ -24,12 +26,12 @@ pub struct PtrHashRef<'a> {
 
 fn sizes(n: u32) -> Option<(usize, usize, usize)> {
     let buckets = (u64::from(n) * 4).div_ceil(13) as usize;
-    let slots = (n as usize).checked_add(n as usize / 99)?;
+    let slots = (n as usize).checked_add((n as usize / 50).max(usize::from(n > 0)))?;
     Some((buckets, slots, remap_width(n as usize)))
 }
 
 fn remap_width(n: usize) -> usize {
-    if n <= 65536 { 2 } else { 4 }
+    if n <= 1 << 16 { 2 } else if n <= 1 << 24 { 3 } else { 4 }
 }
 
 fn reduce(hash: u64, size: usize) -> usize {
@@ -91,7 +93,7 @@ impl<A: Allocator + Clone> PtrHash<A> {
         // A displaced bucket is either queued or placed, never both.
         let mut pending = Vec::try_with_capacity_in(buckets, alloc).ok()?;
         let salts: [u64; 256] = core::array::from_fn(|i| mix(i as u64));
-        for seed in 0u32..32 {
+        for seed in 0..SEEDS {
             let pilots = &mut bytes[HEADER..HEADER + buckets];
             pilots.fill(0);
             owner.fill(EMPTY);
@@ -110,11 +112,18 @@ impl<A: Allocator + Clone> PtrHash<A> {
             }
             let members_of = |b: usize| &members[offsets[b]..offsets[b + 1]];
             order.sort_unstable_by_key(|&b| members_of(b).len());
+            // Bound the work per pilot and per eviction, even for skewed inputs.
+            if order.last().is_some_and(|&b| members_of(b).len() > MAX_BUCKET_MEMBERS) {
+                continue;
+            }
             pending.extend(order.iter().copied().filter(|&b| !members_of(b).is_empty()));
             let mut steps = 0usize;
+            // Protect recently placed and evicted buckets from short eviction cycles.
+            let mut recent: [usize; 16] = [EMPTY; 16];
+            let mut recent_at = 0usize;
             while let Some(b) = pending.pop() {
                 steps += 1;
-                if steps > buckets * 16 {
+                if steps > (buckets * 4).max(256) {
                     break;
                 }
                 let group = members_of(b);
@@ -134,6 +143,10 @@ impl<A: Allocator + Clone> PtrHash<A> {
                         }
                         let displaced = owner[at];
                         if displaced != EMPTY {
+                            if recent.contains(&displaced) {
+                                cost = usize::MAX;
+                                break;
+                            }
                             let size = members_of(displaced).len();
                             cost = cost.saturating_add(size.saturating_mul(size));
                             if cost >= cost_most {
@@ -162,11 +175,15 @@ impl<A: Allocator + Clone> PtrHash<A> {
                             owner[slot(old, old_salt, slots)] = EMPTY;
                         }
                         pending.push(displaced);
+                        recent[recent_at] = displaced;
+                        recent_at = (recent_at + 1) % recent.len();
                     }
                 }
                 for &(_, h) in group {
                     owner[slot(h, salt, slots)] = b;
                 }
+                recent[recent_at] = b;
+                recent_at = (recent_at + 1) % recent.len();
                 pilots[b] = pilot;
             }
             if owner.iter().filter(|&&b| b != EMPTY).count() != keys.len() {
@@ -198,13 +215,14 @@ impl<'a> PtrHashRef<'a> {
         let seed = u32::from_le_bytes(bytes.get(4..8)?.try_into().ok()?);
         let (buckets, slots, width) = sizes(count)?;
         let n = count as usize;
-        if seed >= 32 || bytes.len() != HEADER + buckets + (slots - n) * width {
+        if seed >= SEEDS || bytes.len() != HEADER + buckets + (slots - n) * width {
             return None;
         }
         let (pilots, remap) = bytes[HEADER..].split_at(buckets);
         Some(Self { n, slots, seed, pilots, remap })
     }
 
+    /// Validates the layout and remap bounds. Bijectivity depends on the original keys.
     pub fn from_bytes(bytes: &'a [u8]) -> Option<Self> {
         let view = Self::view(bytes)?;
         let width = remap_width(view.n);
```

**File**: `crates/blaze-cli/src/engine_check.rs` (modified, +114/-90)
```diff
@@ -26,9 +26,13 @@ use core::fmt::{self, Write as _};
 use core::num::NonZeroU32;
 
 use blaze_drive::{Kind, Locate, Name, Why};
+use blaze_engine::pages::FilePlace;
 use blaze_engine::{Answer, Buffer, CellId, Done, Edit, Engine, EngineError, Everything, Phase, Planned, Pool, SMap, SSet, SVec, Stage, StoredPages, Task};
 use blaze_own::{SharedAlloc, Vec};
-use blaze_world::crate_list::CrateGraph as _;
+use blaze_manifest::layout::{Entry, ExtraKind, Layout, Need, Pass};
+use blaze_report::query::{Counts, Outcome, outcome};
+use blaze_unit_graph::record::ScannedKind;
+use blaze_world::crate_list::CrateGraph;
 use bstd::entry::Status;
 use bstd::fs::{Dir, ReadWrite};
 use bstd::Cx;
@@ -38,15 +42,19 @@ use bstd::path::Path;
 use bstd::task::Class;
 
 use crate::engine_names::{Handles, NamesStage, keep_first};
-use crate::engine_ready_edit::ReadyRefused;
-use crate::engine_scripts::ScriptsStage;
 use crate::engine_pool::{Workers, WorkersOpts};
+use crate::engine_ready_edit::{READY_KINDS, ReadyRefused};
+use crate::engine_scripts::ScriptsStage;
+use crate::engine_status::CoordinatorOp;
 use crate::engine_store::Put;
 use crate::engine_tasks::{Outlined, Tasks, WHOLE};
+use crate::engine_times::{Coordinator, ns};
 use crate::fetch::FetchEnv;
 use crate::journal_sweep::ChangedSince as _;
 use crate::phases::Phases;
-use crate::sweep::{self, FromMeta, Rows};
+use crate::run_package::FastTestSelection;
+use crate::store::Store as _;
+use crate::sweep::{self, FromMeta, Rows, Stamps as _};
 use crate::work::{self, Job, Unread};
 use crate::{CliError, print};
 
@@ -184,9 +192,8 @@ pub enum EngineCheckError {
     Unoutlined(crate::engine_body_plan::Unoutlined),
     /// Writing or reading `.blaze/causal.parquet` failed (`blaze-causal`).
     Causal(blaze_causal::CausalParquetError),
-    /// A stage stopped making forward progress with zero workers running while tasks remain queued
-    /// (rule 18 bounded-progress watchdog, engine_scripts.rs `Pipeline::collect`).
-    Stalled { stage: Stage, done: u64, known: u64, why: &'static str },
+    /// Admission or dispatch left a stage with work but no producer that could make progress.
+    Stalled { stage: Stage, pending: usize, first: Option<Name> },
 }
 
 /// The request's tables a stage looks an entry up in, each named where it lives
@@ -367,8 +374,12 @@ impl fmt::Display for EngineCheckError {
             EngineCheckError::Lines(why) => write!(f, "{why} (engine_check.rs `lines_of`, `ready_setup`)"),
             EngineCheckError::Unoutlined(why) => write!(f, "{why}"),
             EngineCheckError::Causal(why) => write!(f, "causal provenance ({CAUSAL}): {why}"),
-            EngineCheckError::Stalled { stage, done, known, why } => {
-                write!(f, "stage {stage:?} stalled at {done}/{known} tasks: {why}")
+            EngineCheckError::Stalled { stage, pending, first } => {
+                write!(f, "stage {stage:?} stalled with {pending} pending task(s) and no runnable producer")?;
+                if let Some(first) = first {
+                    write!(f, ". First stuck task {first:?}")?;
+                }
+                Ok(())
             }
         }
     }
@@ -1145,7 +1156,6 @@ impl<'f> LazySdk<'f> {
                 Ok(blaze_build_script::facts::sdk_id_digest(""))
             }
             Err(refused) => {
-                use core::fmt::Write as _;
                 let mut msg = blaze_own::String::new_in(self.heap.shared());
                 let _ = write!(
                     msg,
@@ -1835,7 +1845,6 @@ pub(crate) struct ScopedUnits {
 
 impl ScopedUnits {
     pub(crate) fn of(scope: CheckScope<'_>, list: &blaze_world::crate_list::CrateList<'_>, alloc: blaze_own::Alloc<'static>) -> Option<ScopedUnits> {
-        use blaze_world::crate_list::CrateGraph as _;
         if scope.is_whole() {
             return None;
         }
@@ -1931,7 +1940,6 @@ impl ScopedUnits {
         scoped: Option<&ScopedUnits>,
         alloc: blaze_own::Alloc<'static>,
     ) -> Option<ScopedUnits> {
-        use blaze_world::crate_list::CrateGraph as _;
         let package = match scope {
             CheckScope::Bin { package, .. } => package,
             CheckScope::Export { .. } => return Some(Self { allowed: blaze_own::Vec::new_in(alloc) }),
@@ -2080,38 +2088,36 @@ fn filter_whole_lines_for_scope<'a, 'm, D: blaze_core::Driver, S: crate::store::
     alloc: SharedAlloc<'a>,
     heap_alloc: blaze_own::Alloc<'static>,
 ) -> Result<ScopedWholeLines<'a>, CliError> {
-    use blaze_world::crate_list::CrateGraph as _;
-    use ScopedWholeLines::{Filtered, Skipped};
     if !pointer.facts.printed.names {
-        return Ok(Skipped("whole-lines cert skipped: names not printed"));
+        return Ok(ScopedWholeLines::Skipped("whole-lines cert skipped: names not printed"));
     }
     let Ok(whole_dir) = crate::engine_answer::open_root(cx, store, pointer.root, alloc)? else {
-        return Ok(Skipped("whole-lines cert skipped: root unreadable"));
+        return Ok(S
```

**File**: `crates/blaze-cli/src/engine_scripts.rs` (modified, +57/-106)
```diff
@@ -20,17 +20,23 @@
 //!   names/scope.rs `prepare` by its key (the store holds it after the phase's put).
 
 use blaze_drive::{Input, Key, Kind, Locate, Name, TaskFailure, Why};
-use blaze_engine::{Buffer, CellId, Done, Phase, Planned, SVec, Stage, Task as EngineTask, Tools};
+use blaze_engine::{Buffer, CellId, Done, Phase, Planned, SVec, Stage, StoredPages as _, Task as EngineTask, Tools};
 use blaze_ids::ContentId;
 use blaze_own::{Arena, BTreeMap, FrameSoa, SharedAlloc, Vec};
+use blaze_text::PutDisplay as _;
 use blaze_unit_graph::UnitId;
 use blaze_world::Side;
+use blaze_world::crate_list::CrateGraph as _;
 use bstd::cx::Cx;
 use bstd::mem::Frame;
+use core::fmt::Write as _;
+use core::num::NonZeroUsize;
 
 use crate::CliError;
 use crate::engine_check::{EngineCheckError, Table};
 use crate::engine_names::{Handles, NamesStage};
+use crate::engine_script_reads::ReadKind;
+use crate::engine_status::CoordinatorOp;
 use crate::engine_tasks::WHOLE;
 use crate::engine_units::{Discovered, Failure, Published, drive_task, published};
 use crate::fetch::FetchEnv;
@@ -265,17 +271,24 @@ pub(crate) fn wait_finished(
     let cancel_slice = core::time::Duration::from_millis(25);
     while !ready() {
         crate::check_cancelled()?;
+        if running == 0 {
+            return Err(CliError::Text { what: "worker completion wait has no running producer (engine_scripts.rs `wait_finished`)" });
+        }
         let now = blaze_core::wait::Clock::now(&wait_clock);
         let overall = cx.deadline().finite();
         let slice_end = blaze_core::wait::Deadline::after(now, cancel_slice);
         let bounded = match overall {
             Some(limit) if limit < slice_end => Some(limit),
             _ => Some(slice_end),
         };
+        // Parker retains an unpark token if completion arrives before park.
         let why = match waiter.park(task, bounded, &wait_clock) {
             Ok(blaze_core::wait::Waited::Ready(())) => continue,
             Ok(blaze_core::wait::Waited::Deadline) => {
                 crate::check_cancelled()?;
+                if ready() {
+                    return Ok(());
+                }
                 if overall.is_none_or(|limit| !limit.passed(blaze_core::wait::Clock::now(&wait_clock))) {
                     continue;
                 }
@@ -746,7 +759,6 @@ fn scoped_module_sets<'f>(
     scoped: &crate::engine_check::ScopedUnits,
     frame: &'f Frame,
 ) -> ScopedModuleSets<'f> {
-    use blaze_world::crate_list::CrateGraph as _;
     let list = world.list();
     let mut allowed_scripts: Vec<Name, &'f Frame> = Vec::new_in(frame);
     let mut stack: Vec<Name, &'f Frame> = Vec::new_in(frame);
@@ -907,7 +919,6 @@ pub(crate) fn plan_dep_probe_tags_at<'f>(
     let has_proc_macros = match &scoped_sets {
         Some(sets) => !sets.macro_modules.is_empty(),
         None => {
-            use blaze_world::crate_list::CrateGraph as _;
             let list = world.list();
             (0..list.len()).any(|at| list.proc_macro(at))
         }
@@ -1047,7 +1058,6 @@ pub(crate) fn ready_dep_probe_mismatch(
     graph_source: ContentId,
     planned: &PlannedDepProbes<'_>,
 ) -> Result<Option<Name>, CliError> {
-    use blaze_engine::StoredPages as _;
     for (subject, _) in planned.script_modules.iter() {
         let name = crate::script_modules::name(*subject);
         let closure_source = match script_source(*subject) {
@@ -1181,8 +1191,6 @@ impl<'f> ScriptsStage<'f> {
     /// The profile's line of the scripts' reads of the checkout: the cells this request planned
     /// or made, by kind; the runs kept; the holes, and the first one's words.
     pub(crate) fn profile(&self, text: &mut blaze_own::String<&Frame>) {
-        use core::fmt::Write as _;
-        use crate::engine_script_reads::ReadKind;
         let mut cells = blaze_own::BTreeMap::new_in(*text.allocator());
         for (name, _, kind) in self.given.iter() {
             cells.insert(*name, *kind);
@@ -1325,7 +1333,6 @@ impl<'f> ScriptsStage<'f> {
             reads
         };
         let scoped_sets = scoped.map(|scoped| {
-            use blaze_world::crate_list::CrateGraph as _;
             let list = names.list();
             let mut allowed_scripts: blaze_engine::SSet<'h, Name> = blaze_engine::SSet::new_in(alloc);
             let mut stack: Vec<Name, &'f Frame> = Vec::new_in(frame);
@@ -1584,7 +1591,6 @@ impl<'f> ScriptsStage<'f> {
 
     /// Human-readable task label and [`blaze_screen::WorkKind`] for the live inline status UI.
     fn status_info(&self, name: Name, job: Option<&ScriptWork<'_>>) -> (blaze_screen::WorkKind, crate::engine_status::Label) {
-        use core::fmt::Write as _;
         match name.kind {
             Kind::Given => (blaze_screen::WorkKind::BuildScript, crate::engine_status::Label::of("script inputs")),
             Kind::Script => {
@@ -1810,10 +1816,7 @@ impl<'f> ScriptsStage<'f> {
                 && let Some(Ok(scripts)) = &self.scripts
                 && let Err(why
```

**File**: `crates/blaze-cli/src/engine_status.rs` (modified, +162/-48)
```diff
@@ -260,20 +260,56 @@ pub(crate) enum Claim {
     Watcher = 2,
 }
 
+/// Work on the coordinator thread, including gaps between worker phases.
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+#[repr(u8)]
+pub(crate) enum CoordinatorOp {
+    Idle = 0,
+    Planning,
+    AdmitPipeline,
+    Dispatch,
+    CollectWait,
+    Merge,
+    PutPhase,
+    FlushStore,
+    ServeFound,
+    NextPhase,
+    PhaseArena,
+}
+
+impl CoordinatorOp {
+    /// Four low bits hold the operation; the remaining bits hold exact nanoseconds for
+    /// commands lasting up to ~36 years. Saturate rather than wrap beyond that range.
+    fn pack(self, now_ns: u64) -> u64 {
+        (now_ns.min(u64::MAX >> 4) << 4) | u64::from(self as u8)
+    }
+
+    fn unpack(packed: u64) -> (Self, u64) {
+        let op = match packed & 15 {
+            0 => Self::Idle,
+            1 => Self::Planning,
+            2 => Self::AdmitPipeline,
+            3 => Self::Dispatch,
+            4 => Self::CollectWait,
+            5 => Self::Merge,
+            6 => Self::PutPhase,
+            7 => Self::FlushStore,
+            8 => Self::ServeFound,
+            9 => Self::NextPhase,
+            10 => Self::PhaseArena,
+            _ => Self::Idle,
+        };
+        (op, packed >> 4)
+    }
+}
+
 /// Stage-end memory and phase-arena recordings kept under one lock on [`Board`].
 #[derive(Clone, Copy)]
 struct StageStats {
     at_end: [AtEnd; STAGES],
     phase_mem: [crate::engine_phase_mem::StageMem; STAGES],
 }
 
-/// Snapshot of a stage's `done` and `known` task counts on [`Board`].
-#[derive(Clone, Copy, Debug, PartialEq, Eq)]
-pub(crate) struct StageProgress {
-    pub(crate) done: u64,
-    pub(crate) known: u64,
-}
-
 /// Cold-path sliding-window worker-slot duty cycle state held on [`Board`].
 #[derive(Clone, Copy)]
 struct WorkerDutyState {
@@ -327,6 +363,8 @@ pub(crate) struct Board<'r> {
     unslotted: CachePadded<AtomicU64>,
     /// The stage whose phase began last, plus 1 (0: none yet).
     stage: AtomicU8,
+    /// Coordinator start time and operation in one atomic word (see `CoordinatorOp::pack`).
+    coordinator: AtomicU64,
     claimed: AtomicU8,
     /// The work is over: the watcher ends.
     over: AtomicBool,
@@ -400,6 +438,20 @@ pub(crate) struct ActivityGuard<'b> {
     ticket: usize,
 }
 
+/// A lexically nested operation on the single coordinator thread. Restores both the outer
+/// operation and its original start time, so inner work does not reset its elapsed time.
+#[must_use = "keep the guard alive while the coordinator operation runs"]
+pub(crate) struct CoordinatorGuard<'b> {
+    state: &'b AtomicU64,
+    previous: u64,
+}
+
+impl Drop for CoordinatorGuard<'_> {
+    fn drop(&mut self) {
+        self.state.store(self.previous, Ordering::Release);
+    }
+}
+
 impl<'b> ActivityGuard<'b> {
     /// Handle for updating this live sub-activity's label in place while it runs.
     #[inline]
@@ -462,6 +514,7 @@ impl<'r> Board<'r> {
             cursor: CachePadded::new(AtomicUsize::new(0)),
             unslotted: CachePadded::new(AtomicU64::new(0)),
             stage: AtomicU8::new(0),
+            coordinator: AtomicU64::new(0),
             claimed: AtomicU8::new(0),
             over: AtomicBool::new(false),
         }
@@ -477,6 +530,18 @@ impl<'r> Board<'r> {
         self.workers.load(Ordering::Relaxed)
     }
 
+    /// Enters an operation on the single coordinator thread; drop guards in nesting order.
+    pub(crate) fn enter_coordinator(&self, op: CoordinatorOp, now_ns: u64) -> CoordinatorGuard<'_> {
+        let previous = self.coordinator.swap(op.pack(now_ns), Ordering::AcqRel);
+        CoordinatorGuard { state: &self.coordinator, previous }
+    }
+
+    /// One bounded atomic load: a watcher cannot see a mixed operation and timestamp or
+    /// spin waiting for a stalled coordinator to finish publishing its status.
+    fn coordinator(&self) -> (CoordinatorOp, u64) {
+        CoordinatorOp::unpack(self.coordinator.load(Ordering::Acquire))
+    }
+
     /// Records `count` completed items satisfied from cache/store for `stage`.
     #[cfg_attr(not(test), expect(dead_code, reason = "wired by engine stages in follow-up lane; read by fill_dashboard_snapshot"))]
     pub(crate) fn record_cached(&self, stage: Stage, count: u64) {
@@ -527,15 +592,6 @@ impl<'r> Board<'r> {
         Stage::ALL.get(usize::from(self.stage.load(Ordering::Acquire)).checked_sub(1)?).copied()
     }
 
-    /// Snapshot of `done` and `known` task counts for `stage` (rule 18 watchdog reporting).
-    pub(crate) fn stage_progress(&self, stage: Stage) -> StageProgress {
-        self.counts.get(stage.index()).map_or(StageProgress { done: 0, known: 0 }, |c| {
-            let done = c.done.load(Ordering::Acquire);
-            let known = c.known.load(Ordering::Acquire).max(done);
-            StageProgress { done, known }
-        })
-    }
-
     /// `who` writes the stopped status, unless the other claimed it first.
     pub(crate
```

#### Recent Merged Pull Requests:
- **PR #3306** (2026-12-07): fix(cas,cli): eliminate PtrHash 100k eviction-cycle hang, cap Verified::find index build, and add coordinator stall diagnostics (@andrewgazelka)
- **PR #3304** (2026-12-07): feat(two-ir): Rung 2 systems coverage, zero-alloc AirToSink, and real-corpus DST (@andrewgazelka)
- **PR #3303** (2026-12-07): docs(paper): update Blaze monograph for v0.20261206.0 SOTA systems and verified metrics (@andrewgazelka)
- **PR #3302** (2026-12-07): site: fix hashed piano.js 404, share AudioContext across bundles, and guard /_/ JS imports (@andrewgazelka)
- **PR #3301** (2026-12-07): feat(lint): Wave 2 O(1) single-pass Clippy/rustc lints (+156 lints, 100% Rust-source correctness) (@andrewgazelka)
- **PR #3300** (2026-12-07): site(hero): ambient felt piano, unified audio world, Cup Spinner, Squirrel Baffle, Thorn & collision/perf wins (@andrewgazelka)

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

## X. site: fix hashed piano.js 404, share AudioContext across bundles, and guard /_/ 

**RULE**:
When implementing operations in `site/client/home.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `19140785`: site: fix hashed piano.js 404, share AudioContext across bundles, and guard /_/ JS imports. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `site/client/home.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
const pianoAttr = document.querySelector<HTMLElement>('[data-piano]')?.dataset.piano;
const pianoUrl = pianoAttr ? new URL(pianoAttr, location.href).href : null;
let pianoPromise: Promise<AmbientPiano | null> | null = null;
const loadPiano = (): Promise<AmbientPiano | null> => {
	if (!pianoUrl) return Promise.resolve(null);
	return (pianoPromise ??= (import(pianoUrl) as Promise<{ mountAmbientPiano(opts: MountOptions): AmbientPiano }>)
		.then(({ mountAmbientPiano }) => {
			const inst = mountAmbientPiano({
				buttons: pianoButtons,
				delayMs: Math.max(0, 10_000 - performance.now()),
				onState: (state) => {
					const label =
						state === 'playing'
							? 'Ambient felt piano · Click to mute'
							: state === 'muted'
								? 'Ambient felt piano (muted) · Click to play'
								: 'Ambient felt piano · Click to play';
					for (const b of pianoButtons) b.setAttribute('aria-label', label);
					if (pianoTipTpl) {
						const div = pianoTipTpl.content.firstElementChild;
						if (div) div.textContent = label;
					}
					if (activeTip && pianoButtons.includes(activeTip as HTMLButtonElement) && pop && !pop.hidden) {
						showTip(activeTip);
					}
				},
			});
			pianoInst
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
const pianoUrl = new URL('./piano.js', import.meta.url).href;
let pianoPromise: Promise<AmbientPiano> | null = null;
const loadPiano = (): Promise<AmbientPiano> =>
	(pianoPromise ??= (import(pianoUrl) as Promise<{ mountAmbientPiano(opts: MountOptions): AmbientPiano }>).then(({ mountAmbientPiano }) => {
		const inst = mountAmbientPiano({
			buttons: pianoButtons,
			delayMs: Math.max(0, 10_000 - performance.now()),
			onState: (state) => {
				const label =
					state === 'playing'
						? 'Ambient felt piano · Click to mute'
						: state === 'muted'
							? 'Ambient felt piano (muted) · Click to play'
							: 'Ambient felt piano · Click to play';
				for (const b of pianoButtons) b.setAttribute('aria-label', label);
				if (pianoTipTpl) {
					const div = pianoTipTpl.content.firstElementChild;
					if (div) div.textContent = label;
				}
				if (activeTip && pianoButtons.includes(activeTip as HTMLButtonElement) && pop && !pop.hidden) {
					showTip(activeTip);
				}
			},
		});
		pianoInst = inst;
		if (pianoPaused) inst.setExternalPause(true);
		return inst;
	}));
			void loadPiano().then((p) => p.toggle());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `19140785` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
