# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: indexable-inc-blaze-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc-blaze-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T13:24:32.258Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-indexable-inc-blaze-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc-blaze-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T13:24:32.258Z`  
> **Learning ID**: `LEARN-EVO-indexable-inc-blaze-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from indexable-inc-blaze-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source**: github ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Source Version**: `6e984161`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T13:24:21.030Z  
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
> **Harvest Timestamp**: 2026-12-02T13:24:20.928Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `indexable-inc/blaze`
- **Description**: Incremental rust builds up to 92x faster than cargo/rustc. Backed by Y Combinator (F26).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 3092 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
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
type SegDoneVec<A> = Vec<(Segment, FileName), A>;
type RootEditVec<A> = Vec<RootEdit, A>;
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

const DAY_NS: u64 = 24 * 60 * 60 * 1_000_000_000;

/// Default maximum byte budget for a developer's global store (12 GiB).
pub const DEFAULT_M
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
                && let Some(seg) = self.manifest.segments.get(last_row).copied()
                && seg.local
                && (every || seg.namespace == *space)
                && 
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
//! - [`run_tier_up_worker_loop`]: persistent per-epoch Tier-1 SOTA worker reusing one `Frame` +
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
use core::sync::atomic::{AtomicU64, Ordering};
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
use blaze_ladder::run::make_one::export_lto::{ExportLtoMachine, built_lir_cache_key};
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
    DepBodyIrPool, DepBodyIrRecord, MAX_DEP_BZIR_ATTEMPTED, UnifiedMakeOutcome, UnifiedScratch,
    capture_built_lir_in, compile_blzlir_to_sota_in, maybe_encode_dep_body_ir,
    reset_and_trim_scratch, try_make_unified,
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

/// Virtual reservation for a Tier-1 worker's resettable per-function LIR/SOTA scratch frame.
/// Untouched virtual pages cost zero RSS; 2 GiB matches `build/lto.rs::EXPORT_LTO_WORKER_FRAME`
/// so large functions never exhaust bump space, while committed pages above `SCRATCH_TRIM_ABOVE`
/// are trimmed back to `SCRATCH_TRIM_KEEP` after each function.
const TIER1_LIR_SCRATCH_RESERVE: usize = 2 << 30;

// ---------------------------------------------------------------------------
// THE ONE `Maker::of_start` site in `blaze-cli` (sealed via `PoolGrant`)
// ---------------------------------------------------------------------------

/// THE ONE canonical [`Maker`] constructor in `blaze-cli`, gated by [`PoolGrant`].
///
/// Every worker pool (walk, Tier-0 JIT, Tier-1 SOTA, multi-suite test/bins, native self-compile)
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
        tabled: ItemKey,
        name: &[u8],
        declared: Option<&mut DeclaredList<'r>>,
        alloc: A,
  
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
    out[4] = u8::from(printed.names) | u8::from(printed.bodies_whole) << 1 | u8::from(printed.replayable) << 2;
    out[5..9].copy_from_slice(&facts.findings.to_le_bytes());
    out[9..13].copy_from_slice(&facts.owed.to_le_bytes());
    out
}

fn word(bytes: &[u8], at: usize) -> u32 {
    u32::from_le_bytes([bytes[at], bytes[at + 1], bytes[at + 2], bytes[at + 3]])
}

/// The facts a summary holds; `None`: not a summary of this form.
fn facts_of(bytes: &[u8]) -> Option<Facts> {
    if bytes.len() != SUMMARY_BYTES || bytes[4] > 7 {
        return None;
    }
    let printed = Printed { names: bytes[4] & 1 != 0, bodies_whole: bytes[4] & 2 != 0, replayable: bytes[4] & 4 != 0 };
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
    pub(crate) key: Key,
    directory: RootView<'m>,
    facts: Facts,
}

impl<'m> RowsRoot<'m> {
    pub(crate) fn open(key: Key, bytes: &'m [u8]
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
use crate::engine_body_plan::{BodyClaim, BodyIs, FileClaim, FileIs, Reach, TaskRow};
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

/// Bodies `from..to` of an entry predicted, summed ([`text_bytes`]); a body with no cost listed
/// (none should be: `groups` makes one a key) is predicted at the least.
fn predicted(costs: &[u32], from: usize, to: usize) -> u64 {
    (from..to).map(|at| u64::from(costs.get(at).copied().unwrap_or(MIN_BODY_BYTES))).sum()
}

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
//! ```text
//! payload  "BRF2" | form u16 = 4 | tag u8 | 0 u8 | errors u32 | rule u16 | 0 u16 | count u32 | count * key [16] | typed | body_ir
//! tag      0 clean (errors 0, rule 0) | 1 errors (errors >= 1, rule: the first error's rule)
//!          | 2 untyped (errors 0, rule: the not-typed rule) | 3 typed (errors 0, rule: the
//!          borrow-not-checked rule)
//! key      a covered item's checker key, `blaze_typeck::ItemKey` as 16 big-endian bytes, as
//!          `work::body_payload` holds them; sorted, strictly ascending (one each)
//! typed    0 u8 (no typed record) | 1 u8, then the typed record's store key [32]
//! body_ir  0 u8 (no BZIR01 record) | 1 u8, then the BZIR01 record's CAS key [32]
//! ```
//!
//! Little-endian numbers, every unused byte zero: the bytes are a function of (class, covered
//! set, typed key, body_ir key) alone (rule 25), so two builders of one answer write equal bytes.

use core::alloc::Allocator;

use blaze_own::Vec;

/// The payload's first four bytes: another form's are refused.
const MAGIC: [u8; 4] = *b"BRF2";

/// The form number after the magic.
/// Form 3: the typed record's key after the covered keys.
/// Form 4: the unified `BZIR01` body IR CAS key after the typed record key.
const FORM: u16 = 4;

/// The mark after the covered keys: no typed record, or its 32-byte store key after it.
const NO_TYPED: u8 = 0;
const TYPED_AT: u8 = 1;

/// The mark after the typed slot: no `BZIR01` record, or its 32-byte CAS key after it.
const NO_BODY_IR: u8 = 0;
const BODY_IR_AT: u8 = 1;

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
/// and unified `BZIR01` body IR CAS key in place.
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
}

impl<'a> BodyFacts<'a> {
    /// Constructs a [`BodyFacts`] value explicitly naming all four fields.
    #[allow(dead_code, reason = "constructor helper for Form 4 BodyFacts callers")]
    pub(crate) const fn new(
        class: Class,
        covers: &'a [[u8; KEY]],
        typed: Option<blaze_drive::Key>,
        body_ir: Option<blaze_cas::Key>,
    ) -> BodyFacts<'a> {
        BodyFacts { class, covers, typed, body_ir }
    }

    /// Constructs a [`BodyFacts`] with `body_ir: None`.
    #[allow(dead_code, reason = "constructor helper for callers without a BZIR01 key")]
    pub(crate) const fn without_body_ir(
        class: Class,
        covers: &'a [[u8; KEY]],
        typed: Option<blaze_drive::Key>,
    ) -> BodyFacts<'a> {
        BodyFacts { class, covers, typed, body_ir: None }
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
            BodyFactsError::Size { count, len } => write!(f, "a body's run facts naming {count} covered keys in {len} bytes (engine_body_facts.rs `read`)"),
            BodyFactsError::Unsorted { at } => write!(f, "a body's run facts whose covered keys are not sorted one each at key {at} (engine_body_facts.rs)"),
            BodyFactsError::TooMany { count } => write!(f, "a body covering {count} items, more than a record's 32-bit count holds (engine_body_facts.rs `write`)"),
            BodyFactsError::TypedMark { mark } => write!(f, "a body's run facts whose typed-record mark is {mark}, neither {NO_TYPED} (none) nor {TYPED_AT} (its key follows) (engine_body_facts.rs `read`)"),
            BodyFactsError::BodyIrMark { mark } => write!(f, "a body's run facts whose BZIR01 body-ir mark is {mark}, neither {NO_BODY_IR} (none) nor {BODY_IR_AT} (its key follows) (engine_body_facts.rs `read`)"),
        }
    }
}

/// Why the Bodies put could not make a task's facts: each names the body in the caller's error.
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub(crate) enum MakeError {
    /// The task was entered and the Bodies stage holds no result for it.
    NotRan,
    /// The merged answer holds no row for it.
    NoRow,
    /// Its bytes cannot be written.
    Bytes(BodyFactsError),
}

impl core::fmt::Display for MakeError {
    fn fmt(&self, f: &mut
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
- **Issue #1637** (2026-11-04): **Image key names a source-root file outside the package directory by its absolute path, the image by a relative one**
  *Symptoms*: A dependency image's key and the image disagree on how they name a file of the crate's own source root that lies outside its package directory, so moving the package can break the build.  **Where** - `crates/hir-def/src/deps/key.rs`, `files`: hashes each file of the crate's source root by `Base::portable(path)`. A path under no `Base` marker (package directory, `OUT_DIR`, another absolute path a variable holds) is hashed as the absolute path it is. - `crates/hir-def/src/nameres/frozen.rs`, `Enc::file_name`: names the same file relative to its owner's directory, and `Dec::files` joins that name onto the directory of wherever the package is now.  **How it fails** - It needs a file in the crate's own source root outside its package directory (`Files::include_source` can put one there), and a package that moves while that file keeps its absolute path. - The key does not move (the file's absolute path and content are the same), so the image is served. `Dec::files` then joins the relative name onto the new directory and finds nothing: "not loaded", a hard error that fails the build. - It is loud, never a wrong program (rule 18 holds), so it was deferred from lane keypath (re-review finding K3, 2026-11-02).  **Fix** - One rule for both (rule 26): in `key::files`, hash a path that is under no `Base` marker the way `Enc::file_name` names it (relative to the package directory), or refuse such a file at store (`serve::refusal`) with a typed refusal naming the crate and the file (rule 16

- **Issue #1610** (2026-11-05): **crate key: cover the build-script runs a crate reads (release build-override splits a build.rs package reached from a build script and normal code)**
  *Symptoms*: **What:** a crate's key (`blaze_items::key::crate_key`, crates/blaze-items/src/key.rs) does not cover which build-script runs the crate reads. A release build can then stop on `CrateKeyClash` for a package that is reached both from a build script and from normal code.  **How it happens** (from reading the code, not reproduced yet): - Take a package with a `build.rs` that is used by a build script and by normal code, with the same features. Likely real cases: `libc` reached through `cc[parallel]` -> `jobserver`, or `serde` used by a build script. - Under `--release`, `blaze-manifest/src/profiles.rs:406-409` gives the for-host unit `opt-level = 0`. That is cargo's build-override default. - So there are two units, both `platform: None, macro_wasm: false`, each with its own `RunCustomBuild`. Their `env` (`OUT_DIR`) and their runs differ. - The lowering's dedupe (crates/blaze-lower/src/lib.rs, the `made` lookup: `it.env == env && it.runs == runs`) keeps them as two `Crate`s. - `crate_key` hashes neither the profile, the env nor the runs. `cfg` is equal: opt-level is not a cfg, and `debug_assertions`/`overflow_checks` are the same in release. `built_for` is the same too. - Two crates, one key: `check_crate_keys` refuses the build.  This is a loud refusal, not a silent misbuild, so rule 18 holds. It is still a build blaze cannot do, and cargo can.  **Fix:** make the key cover exactly what makes the lowering keep two crates apart. - Don't add the profile or more `BuiltFor` fields. Un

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

### Incident Patch 1: `b5d6d3de` (2026-12-02)
**Commit Message**: fix(cas,cli): prevent concurrent compaction & stale-root-RMW dangling pointers + DST (#2954)

Fixes the 4 root causes behind the f929ac3c (gen=0x1873..0x1877) store corruption:
1. apply_slice (Change::Compact & folded slices): abort cleanly when m.roots gained or
   changed reachability (including clock-boundary fate-group revivals) since ReachCache
   planned a pruned slice, so compaction never retires segments re-referenced concurrently.
2. reused_par / Change::Commit validation: recheck committed roots against the on-disk
   manifest whenever any root trusted by reused_par changed key, expired, or disappeared;
   bump touched on still-present segments and carry forward records from already-retired
   segments (mapping unmapped segments first if lazy).
3. Liveness::Reached + Keep::Reached: honor the young (WINDOW=16) protection window on
   under-budget plan_tiered merges so brand-new 1-2 gen segments are not pruned out from
   under concurrent writers.
4. keep_toolchain (roots.rs): split RootError::MissingIndexRecord (Ok(None)) from
   RootError::NotIndexed (wrong tag) and commit via monotonic Plain::root_through_union
   (bounded RetryUnion under the flip lock) so stale concurr

**File**: `crates/blaze-cas/src/plain.rs` (modified, +4/-2)
```diff
@@ -204,6 +204,8 @@ mod arena_tests;
 #[cfg(test)]
 mod cleanup_tests;
 #[cfg(test)]
+mod concurrent_compact_tests;
+#[cfg(test)]
 mod index_tests;
 #[cfg(test)]
 mod beside_tests;
@@ -287,9 +289,9 @@ pub(crate) fn utf8(bytes: &[u8]) -> Option<&str> {
 }
 
 pub use self::core::{
-    Batch, CACHEDIR_SIGNATURE, CACHEDIR_TAG, CARRY_ROUNDS, CommitDurability, Committed, DEFAULT_MAX_STORE_BYTES, Found, GRACE_NS, GcPlan, Got, INDEX_KEYS_MOST, LEASE_NS, LentRecord, Liveness,
+    Batch, CACHEDIR_SIGNATURE, CACHEDIR_TAG, CARRY_ROUNDS, CommitDurability, Committed, DEFAULT_MAX_STORE_BYTES, Found, GRACE_NS, GcPlan, Got, INDEX_KEYS_MOST, IndexedRootUnion, LEASE_NS, LentRecord, Liveness,
     LockStep, LockWaited, Lost, MIN_MAX_STORE_BYTES, Named, NoPidCheck, POINTER_LEN, PidCheck, PidLiveness, Placed, Plain, PlainConfig, Probe, Probes, PutError, PutPath, ROOT_INDEXES_MOST,
-    ROOT_LIFE_NS, Renewed, Report, SEGMENTS_MOST, SLICE_BYTES, SWEEP_BYTES, Scrubbed, Sliced, TAGS, TOUCH_NS, WATERMARK_HIGH_PCT, WATERMARK_LOW_PCT, WINDOW, beside_key, store_leaf,
+    ROOT_LIFE_NS, Renewed, Report, SEGMENTS_MOST, SLICE_BYTES, SWEEP_BYTES, Scrubbed, Sliced, TAGS, TOUCH_NS, UNION_ROUNDS, WATERMARK_HIGH_PCT, WATERMARK_LOW_PCT, WINDOW, beside_key, store_leaf,
     watermark_bytes,
 };
 pub use self::arena::Visibility;
```

**File**: `crates/blaze-cas/src/plain/concurrent_compact_tests.rs` (added, +885/-0)
```diff
@@ -0,0 +1,885 @@
+//! Rule-43 deterministic simulation tests and forensic reproduction for concurrent compaction,
+//! stale-root commit re-attachment, `WINDOW` young-segment protection, and atomic monotonic
+//! indexed-root union commits (`f929ac3c`: `gen=0x1873 → 0x1874 → 0x1875 → 0x1876 → 0x1877`).
+//!
+//! The invariant: after EVERY manifest commit, compaction slice, and crash/recovery across
+//! concurrent writers and compactors:
+//! - every key transitively reachable from every unexpired root in the active manifest (the
+//!   root record itself, every index record an indexed root lists, and every payload key each
+//!   root or index names) reads back byte-for-byte intact from an active non-retired segment
+//!   (0 dangling root/index/record pointers ever);
+//! - an under-budget `plan_tiered` merge never prunes records from brand-new segments younger
+//!   than [`WINDOW`] (`seg.generation + WINDOW > current`);
+//! - concurrent [`Plain::root_through_union`] writers on the same root never silently drop
+//!   each other's indexes.
+//!
+//! Planted-bug controls (`CasPlant`, caught independently by the oracle via `blaze_sim::controls`):
+//! - [`CasPlant::CompactSkipsRootsCheck`]: skips checking `m.roots` reachability changes in
+//!   `apply_slice` under `Compact` / folded slices (caught via concurrent fate-group rescue /
+//!   root re-attachment while GC is streaming);
+//! - [`CasPlant::StalePriorRootsInReused`]: trusts stale open-time `prior_roots` in commit
+//!   validation instead of re-checking against current on-disk `m.roots` (caught when an aged
+//!   segment is swept after a same-name root update before a stale opener flips);
+//! - [`CasPlant::ReachedIgnoresYoung`]: forces `prune = true` on `plan_tiered` merges and skips
+//!   `young` (`WINDOW = 16`) protection (caught when an under-budget tier-0 merge prunes
+//!   brand-new 1-2 gen old segments).
+
+use core::{fmt, time::Duration};
+use std::alloc::Global;
+
+use blaze_core::{
+    Completion, Driver, Effect, FileName,
+    sim::{Faults, Sim},
+    wait::Deadline,
+};
+use blaze_ids::ContentId;
+use blaze_keyed::{
+    kind::{Namespace, Tag, TagReach, reach_of},
+    store::StoreError,
+};
+use blaze_mem::Frame;
+use blaze_sim::{Broken, Config as SimConfig, Tape};
+
+use super::{
+    core::{
+        IndexedRootUnion, Liveness, LockStep, Plain, PlainConfig, Plant, ROOT_LIFE_NS, TAGS,
+        TIER_SEGMENTS_MOST, WINDOW,
+    },
+    test_root,
+};
+use crate::Key;
+
+const TAG: Tag = Tag(1);
+const MINUTE: Duration = Duration::from_secs(60);
+const REACH: &[&str] = &[
+    "order1_reattach_before_compact",
+    "order2_compact_before_stale_commit",
+    "fate_rescue_during_compact",
+    "young_tier_merge",
+    "union_root_concurrent",
+    "crash_recovered",
+];
+
+fn dir() -> FileName {
+    match FileName::new("plain-concurrent") {
+        Some(it) => it,
+        None => unreachable!("static valid filename"),
+    }
+}
+
+fn key_of(id: u32) -> Key {
+    Key(ContentId::of("cas concurrent compact dst key", &id.to_le_bytes()))
+}
+
+/// Deterministic payload for record `id` (48..303 bytes, non-empty and unique per `id`).
+fn payload_of(id: u32) -> std::vec::Vec<u8> {
+    let len = 48 + ((id as usize).wrapping_mul(29) % 256);
+    let mut out = std::vec::Vec::with_capacity(len);
+    for i in 0..len {
+        out.push(((id as usize).wrapping_mul(37).wrapping_add(i).wrapping_mul(13) & 0xff) as u8);
+    }
+    out
+}
+
+fn cfg<'f>(n: u64, boot: u64, durable: bool, root: &'f Frame) -> PlainConfig<&'f Frame> {
+    let mut writes = Vec::new_in(root);
+    writes.push(Namespace::LOCAL);
+    let mut reads = Vec::new_in(root);
+    reads.push(Namespace::LOCAL);
+    PlainConfig {
+        dir: dir(),
+        tags: (n + 1) * TAGS,
+        cap_bytes: u64::MAX,
+        boot,
+        nonce: 12_000 + n,
+        durable,
+        machine: Vec::new_in(root),
+        writes,
+        reads,
+        liveness: Liveness::Reached,
+        lock_step: LockStep::Backoff,
+    }
+}
+
+blaze_sim::plants! {
+    /// Planted-bug controls for concurrent compaction, stale-root commits, and `young` protection.
+    enum CasPlant breaks CasBroken {
+        None,
+        /// (a) Skips checking `m.roots` reachability changes in `apply_slice` under `Compact`.
+        CompactSkipsRootsCheck => CasBroken::DanglingRoot { .. }
+            | CasBroken::DanglingIndex { .. }
+            | CasBroken::DanglingRecord { .. }
+            | CasBroken::Store { why: StoreError::RootGone { .. } | StoreError::IndexGone { .. }, .. },
+        /// (b) Trusts stale open-time `prior_roots` in commit validation instead of on-disk `m.roots`.
+        StalePriorRootsInReused => CasBroken::DanglingRoot { .. }
+            | CasBroken::DanglingIndex { .. }
+            | CasBroken::DanglingRecord { .. }
+            | CasBroken::Store { why: StoreError::RootGone { .. } | StoreError::IndexGone { .. }, .. },
+        /// (c) Forces `prune = true` on `plan_tiered` m
```

**File**: `crates/blaze-cas/src/plain/core.rs` (modified, +449/-69)
```diff
@@ -44,6 +44,8 @@ type LaidVec<A> = Vec<Laid<A>, A>;
 type PieceVec<A> = Vec<(u64, Vec<u8>), A>;
 type ReusedVec<A> = Vec<(u64, ContentId), A>;
 type EntryVec<'a, A> = Vec<Entry, &'a A>;
+type SegDoneVec<A> = Vec<(Segment, FileName), A>;
+type RootEditVec<A> = Vec<RootEdit, A>;
 use blaze_hash::{BuildKeyHasher, Map, MapOpts, hash_map::Entry as HashEntry};
 use blaze_ids::{ContentId, crc32c};
 use blaze_int::Int;
@@ -169,9 +171,14 @@ pub const TAGS: u64 = 1 << 40;
 pub const GRACE_NS: u64 = 60 * 1_000_000_000;
 
 /// Records no root names are kept for this many generations after the one that put them
-/// ([`Liveness::Everything`]; a [`Liveness::Reached`] store keeps what a lease keeps instead).
+/// (under both [`Liveness::Everything`] and under-budget [`Liveness::Reached`], protecting
+/// brand-new segments from being pruned out from under concurrent writers).
 pub const WINDOW: u64 = 16;
 
+/// Maximum rounds an atomic indexed-root union commit (`Plain::root_through_union`) refreshes and
+/// re-unions against concurrent writers updating the same root before failing loudly (rule 18).
+pub const UNION_ROUNDS: u32 = 4;
+
 /// How long a checkout's root keeps what it names after it was last set
 /// ([`Plain::root_for`]): a checkout not built for this long lets go of its records, and the
 /// slices after reclaim them.
@@ -1337,6 +1344,16 @@ pub(crate) enum Plant {
     /// unleased commit's segment was retired and unlinked by concurrent compaction (unsoundness
     /// control in phase_commit_tests DST).
     CommitSkipsUnlinkGuard,
+    /// Planted bug: `apply_slice` under `Compact` / folded slices skips checking whether `m.roots`
+    /// changed since the slice computed reachability (reproducing the `f929ac3c` concurrent-GC
+    /// root-re-reference corruption).
+    CompactSkipsRootsCheck,
+    /// Planted bug: commit flip trusts stale open-time `prior_roots` from `reused_par` and only
+    /// checks removed root names, blind to a concurrent same-name root key update dropping records.
+    StalePriorRootsInReused,
+    /// Planted bug: `Liveness::Reached` forces `prune = true` on `plan_tiered` merges and ignores
+    /// `young` (`WINDOW = 16`) protection on brand-new 1-2 gen segments.
+    ReachedIgnoresYoung,
 }
 
 /// What one slice of the background pass did ([`Plain::scrub_next`]).
@@ -1517,12 +1534,45 @@ impl Renewed {
     }
 }
 
+/// Arguments for [`Plain::root_through_union`]: monotonically adds `added` index keys onto an
+/// indexed root (with candidate pre-merged `indexes` built against `expected_base`) without
+/// dropping indexes added by concurrent writers under the flip lock.
+pub struct IndexedRootUnion<'a> {
+    /// Pre-merged candidate index list (existing + `added`, optionally folded) written on the
+    /// uncontended fast path when the on-disk root still holds `expected_base`.
+    pub indexes: &'a [Key],
+    /// Monotonic delta of index keys that MUST be present in the root even if another process
+    /// updated the root concurrently before this commit acquires the flip lock.
+    pub added: &'a [Key],
+    /// Prior unexpired root record key observed in this process's manifest before this edit
+    /// (`None` when the root was absent or expired).
+    pub expected_base: Option<Key>,
+}
+
+/// Pending monotonic union metadata attached to an indexed-root [`RootEdit::Set`].
+struct PendingUnion {
+    added: blaze_own::Vec<Key, Kept>,
+    expected_base: Option<Key>,
+}
+
+/// Whether a compaction slice dropped records based on a root reachability snapshot, and if so the
+/// wall clock `plan_now_ns` at which `ReachCache` evaluated root expiry.
+#[derive(Clone, Copy, PartialEq, Eq)]
+enum SliceMode {
+    /// Lossless copy (`Keep::All` or empty candidate set): no live record was omitted.
+    Lossless,
+    /// Pruning / sweeping copy computed against `self.manifest.roots` at `plan_now_ns`.
+    Pruned { plan_now_ns: u64 },
+}
+
 /// What a commit changes of what keeps records: roots, and this process's lease.
 enum RootEdit {
     /// `name` names `key`, for `life_ns` from the flip ([`NEVER`]: until unset). When
     /// `renew_only` is true, extends an already-live root still naming `key` at the flip without
-    /// rewriting its record or scanning its held keys.
-    Set { name: String, key: Key, life_ns: u64, renew_only: bool },
+    /// rewriting its record or scanning its held keys. When `union` is `Some`, a concurrent flip
+    /// that updated `name` triggers a bounded refresh + union-merge before flipping so no index is
+    /// silently dropped.
+    Set { name: String, key: Key, life_ns: u64, renew_only: bool, union: Option<PendingUnion> },
     Unset(String),
     /// This process's lease set or renewed: segments of generation `since` on are kept whole
     /// until [`LEASE_NS`] from the flip.
@@ -1589,6 +1639,7 @@ struct Folded<A: Allocator + Clone> {
     candidates: Vec<u64, A>,
     orphans: Vec<(u64, bool), A>,
     evict: Option<EvictPlan<A>>,
+    mode
```

**File**: `crates/blaze-cas/src/plain/driven.rs` (modified, +15/-0)
```diff
@@ -692,6 +692,21 @@ impl<D: Driver, A: Allocator + Clone> Driven<D, A> {
         self.core.root_through(name, indexes, life_ns)
     }
 
+    /// Monotonic union twin of [`Driven::root_through_owned`]: validates all indexes are held,
+    /// then queues an atomic union-merge update so concurrent writers updating `name` never drop
+    /// each other's indexes under the flip lock.
+    pub(crate) fn root_through_union_owned(
+        &mut self,
+        name: &str,
+        union: super::core::IndexedRootUnion<'_>,
+        life_ns: u64,
+        own: &dyn Fn(&Key) -> bool,
+    ) -> Result<Key, StoreError> {
+        self.root_names_held(name, union.indexes, own)?;
+        self.root_names_held(name, union.added, own)?;
+        self.core.root_through_union(name, union, life_ns)
+    }
+
     pub fn unroot(&mut self, name: &str) {
         self.core.unroot(name)
     }
```

**File**: `crates/blaze-cas/src/plain/lent.rs` (modified, +10/-0)
```diff
@@ -1359,6 +1359,16 @@ impl<D: Driver, A: Allocator + Clone> Lent<D, A> {
         store.root_through_owned(name, indexes, life_ns, &|key| puts.get(&key.0.0).is_some()).map_err(stopped("setting an indexed root"))
     }
 
+    /// Monotonic union twin of [`Lent::root_through`] (`Plain::root_through_union`): atomically
+    /// preserves indexes added concurrently to `name` by other processes before this commit flips.
+    pub fn root_through_union(&self, name: &str, union: super::core::IndexedRootUnion<'_>, life_ns: u64) -> Result<Key, LentError> {
+        let mut inner = self.inner.borrow_mut();
+        let Inner { store, puts, .. } = &mut *inner;
+        store
+            .root_through_union_owned(name, union, life_ns, &|key| puts.get(&key.0.0).is_some())
+            .map_err(stopped("setting an indexed root union"))
+    }
+
     /// Provides optional probe-order hints to `Plain::reused` (`Plain::hint_replaced_indexes`).
     pub fn hint_replaced_indexes(&self, indexes: &[Key]) {
         self.inner.borrow_mut().store.hint_replaced_indexes(indexes);
```

**File**: `crates/blaze-cli/src/code_store_tests.rs` (modified, +1/-1)
```diff
@@ -428,8 +428,8 @@ fn dst_lease_rearm_manifest_adoption_and_gc_protocol() {
         // Randomized interleaving loop: PutNew (program & toolchain), MidCommit, ConcurrentGc.
         for step in 0..10u32 {
             let choice = next_u64(&mut rng) % 10;
+            let force_gc = step == 1 && gc_runs == 0;
             let force_commit = step == 3 && mid_commits == 0;
-            let force_gc = step == 5 && gc_runs == 0;
             let force_second_commit = step == 8 && mid_commits < 2;
             if force_gc || (!force_commit && !force_second_commit && choice < 3) {
                 next_nonce += 1;
```

**File**: `crates/blaze-cli/src/store/roots.rs` (modified, +269/-14)
```diff
@@ -53,8 +53,8 @@ use core::fmt;
 use core::marker::PhantomData;
 
 use blaze_cas::Key as CasKey;
-use blaze_cas::plain::{Lent, LentError, ROOT_LIFE_NS, Sliced, beside_key};
-use blaze_keyed::kind::{ReservedTag, TagReach, reach_of};
+use blaze_cas::plain::{IndexedRootUnion, Lent, LentError, ROOT_LIFE_NS, Sliced, beside_key};
+use blaze_keyed::kind::{ReservedTag, Tag, TagReach, reach_of};
 use blaze_core::Driver;
 use blaze_toolchain::ToolchainId;
 
@@ -197,18 +197,40 @@ pub enum RootError {
     Store { class: &'static str, root: RootName, why: LentError },
     /// The start list's keys could not be read back.
     List(start_list::ListError),
+    /// The root named `root` (or one of the index records it names) is absent from the store
+    /// (`Lent::get` returned `Ok(None)`): never masked as a wrong-tag error (rule 3).
+    MissingIndexRecord { class: &'static str, root: RootName, key: CasKey },
     /// The root named `root` holds a record that is not an indexed root's, or names an index
     /// record of another tag: its keys cannot be carried into the renewed root.
-    NotIndexed { class: &'static str, root: RootName, key: CasKey },
+    NotIndexed { class: &'static str, root: RootName, key: CasKey, tag: Tag },
 }
 
 impl fmt::Display for RootError {
     fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
         match self {
             RootError::Store { class, root, why } => write!(f, "the root `{}` of {class} was not set: {why}", root.as_str()),
             RootError::List(why) => write!(f, "the program's root: {why}"),
-            RootError::NotIndexed { class, root, key } => {
-                write!(f, "the root `{}` of {class} names {:?}, which is not an indexed root or an index record (blaze-keyed `ReservedTag::IndexedRoot`, `ReservedTag::Index`)", root.as_str(), key.0)
+            RootError::MissingIndexRecord { class, root, key } => {
+                f.write_str("the root `")?;
+                f.write_str(root.as_str())?;
+                f.write_str("` of ")?;
+                f.write_str(class)?;
+                f.write_str(" names missing record ")?;
+                const HEX: [u8; 16] = *b"0123456789abcdef";
+                let mut hex = [0u8; 16];
+                for (pair, &b) in hex.chunks_exact_mut(2).zip(key.0.0.iter()) {
+                    if let [hi, lo] = pair {
+                        *hi = HEX.get(usize::from(b >> 4)).copied().unwrap_or(b'?');
+                        *lo = HEX.get(usize::from(b & 0x0f)).copied().unwrap_or(b'?');
+                    }
+                }
+                if let Ok(s) = core::str::from_utf8(&hex) {
+                    f.write_str(s)?;
+                }
+                f.write_str(" (absent from the store)")
+            }
+            RootError::NotIndexed { class, root, key, tag } => {
+                write!(f, "the root `{}` of {class} names {:?} with tag {}, which is not an indexed root or an index record (blaze-keyed `ReservedTag::IndexedRoot`, `ReservedTag::Index`)", root.as_str(), key.0, tag.0)
             }
         }
     }
@@ -347,39 +369,55 @@ pub(crate) fn keep_toolchain<D: Driver>(lent: &Lent<D, StoreAlloc>, toolchain: T
         });
     }
     let store = |why| RootError::Store { class: Toolchain::WHAT, root, why };
-    let not_indexed = |key| RootError::NotIndexed { class: Toolchain::WHAT, root, key };
+    let missing_record = |key| RootError::MissingIndexRecord { class: Toolchain::WHAT, root, key };
+    let not_indexed = |key, tag| RootError::NotIndexed { class: Toolchain::WHAT, root, key, tag };
     let mut indexes: std::vec::Vec<CasKey, StoreAlloc> = std::vec::Vec::new_in(*lent.alloc());
-    if let Some(key) = lent.root_named(root.as_str()) {
-        let Some(held) = lent.get(&key).map_err(store)? else { return Err(not_indexed(key)) };
+    let expected_base = lent.root_named(root.as_str());
+    if let Some(key) = expected_base {
+        let Some(held) = lent.get(&key).map_err(store)? else { return Err(missing_record(key)) };
         if reach_of(held.tag) != TagReach::Indexes {
-            return Err(not_indexed(key));
+            return Err(not_indexed(key, held.tag));
         }
         indexes.extend(held.bytes.chunks_exact(32).map(|it| CasKey(blaze_ids::ContentId(it.try_into().expect("32 bytes")))));
     }
+    let mut added = blaze_own::Vec::with_capacity_in(usize::from(!made.is_empty()).saturating_add(beside.len()), *lent.alloc());
     if !made.is_empty() {
-        indexes.push(lent.index(made).map_err(store)?);
+        let idx = lent.index(made).map_err(store)?;
+        indexes.push(idx);
+        added.push(idx);
     }
     indexes.extend_from_slice(beside);
+    added.extend_from_slice(beside);
     // An equal index made again (the same keys, the same key) is one index (rule 25).
     indexes.sort_unstable();
     indexes.dedup();
+    added.sort_unstable();
+    added.dedup();
     if indexes.is_empty() {
         return Ok(None);
     }
     if indexes.len() > TOOLCH
```

---

### Incident Patch 2: `e9f028b4` (2026-12-02)
**Commit Message**: fix(code_pool): raise worker scratch Frame reserves to 2 GiB and trim on reset (#2929)

Fixes the Wave-3 code_pool worker Frame OOM panic (`blaze_own: the allocator refused ... bytes aligned to 4 for u32`) and sweeps sibling scratch reserves (Rule 54):

- Raise `TIER1_LIR_SCRATCH_RESERVE`, `UNIFIED_MONO_FRAME_RESERVE`, and `UNIFIED_SCRATCH_FRAME_RESERVE` to 2 GiB virtual reserve (matching `build/lto.rs::EXPORT_LTO_WORKER_FRAME`, zero RSS for untouched virtual pages), and `UNIFIED_CATALOG_FRAME_RESERVE` to 64 MiB.
- Share `UNIFIED_CATALOG_FRAME_RESERVE`, `UNIFIED_MONO_FRAME_RESERVE`, and `reset_and_trim_scratch` from `code_pool::unified` so `run_parent.rs` carries no duplicate reserve constants (Rule 30).
- Reset and trim scratch frames (>32 MiB back to 4 MiB) across every normal, early-None, panic, and epoch-reset path in `code_pool/worker.rs`, `code_pool/unified.rs`, and `run_parent.rs`.
- Track `makes` in `run_suite_worker_epoch` for `was_warm = allow_retry && makes > 0` (matching Loops 1 & 2, since `worker_procs` makes `worker_frame.used() > 0` always true).
- Add regression test `worker_scratch_reserves_exceed_trim_and_handle_large_bump_alloc`.

**File**: `crates/blaze-cli/src/code_pool/unified.rs` (modified, +49/-41)
```diff
@@ -46,18 +46,31 @@ const MAX_INMEM_DEP_BZIR_BYTES: usize = 64 << 20;
 /// Maximum distinct `ItemKey`s tracked in [`DepBodyIrPool`]'s single-attempt dedup set (Rule 18).
 pub(crate) const MAX_DEP_BZIR_ATTEMPTED: usize = 131_072;
 
-/// Virtual reservation for a transient `UnifiedCatalog` assembly frame.
-const UNIFIED_CATALOG_FRAME_RESERVE: usize = 1 << 20;
+/// Virtual reservation for a transient `UnifiedCatalog` assembly frame (64 MiB virtual; untouched
+/// pages cost zero RSS).
+pub(crate) const UNIFIED_CATALOG_FRAME_RESERVE: usize = 64 << 20;
 
-/// Virtual reservation for a reusable per-worker `MonoWorker` bump frame.
-const UNIFIED_MONO_FRAME_RESERVE: usize = 16 << 20;
+/// Virtual reservation for a reusable per-worker `MonoWorker` bump frame (2 GiB virtual, matching
+/// `build/lto.rs::EXPORT_LTO_WORKER_FRAME`; untouched pages cost zero RSS).
+pub(crate) const UNIFIED_MONO_FRAME_RESERVE: usize = 2 << 30;
 
-/// Virtual reservation for a reusable per-worker `prepare_built_lir_in_place` scratch frame.
-const UNIFIED_SCRATCH_FRAME_RESERVE: usize = 4 << 20;
+/// Virtual reservation for a reusable per-worker `prepare_built_lir_in_place` scratch frame
+/// (2 GiB virtual; untouched pages cost zero RSS).
+pub(crate) const UNIFIED_SCRATCH_FRAME_RESERVE: usize = 2 << 30;
 
 /// Committed-byte trim threshold for worker scratch frames reused across functions (Rule 18).
-const SCRATCH_TRIM_ABOVE: usize = 32 << 20;
-const SCRATCH_TRIM_KEEP: usize = 4 << 20;
+pub(crate) const SCRATCH_TRIM_ABOVE: usize = 32 << 20;
+pub(crate) const SCRATCH_TRIM_KEEP: usize = 4 << 20;
+
+/// Resets `frame` and trims committed backing pages above [`SCRATCH_TRIM_ABOVE`] back to
+/// [`SCRATCH_TRIM_KEEP`] so transient peak allocations never linger across jobs (Rule 18).
+#[inline]
+pub(crate) fn reset_and_trim_scratch(frame: &mut Frame) {
+    frame.reset();
+    if frame.committed() > SCRATCH_TRIM_ABOVE {
+        frame.trim(SCRATCH_TRIM_KEEP);
+    }
+}
 
 /// Why `unified.rs` intentionally ignores a non-fatal fast-path probe error.
 #[derive(Clone, Copy)]
@@ -195,16 +208,10 @@ impl UnifiedScratch {
     #[inline]
     pub(crate) fn reset_and_trim(&mut self) {
         if let Some(f) = self.fn_frame.as_mut() {
-            f.reset();
-            if f.committed() > SCRATCH_TRIM_ABOVE {
-                f.trim(SCRATCH_TRIM_KEEP);
-            }
+            reset_and_trim_scratch(f);
         }
         if let Some(f) = self.scratch_frame.as_mut() {
-            f.reset();
-            if f.committed() > SCRATCH_TRIM_ABOVE {
-                f.trim(SCRATCH_TRIM_KEEP);
-            }
+            reset_and_trim_scratch(f);
         }
     }
 }
@@ -327,8 +334,10 @@ pub(crate) fn try_make_unified_with_cas<'m, 'n>(
 
     match emit_mode {
         EmitMode::Full => {
-            if try_lower_unified_code_entry(&catalog, builder, fn_frame, tabled, name, entry, stats)
-            {
+            let made =
+                try_lower_unified_code_entry(&catalog, builder, fn_frame, tabled, name, entry, stats);
+            reset_and_trim_scratch(fn_frame);
+            if made {
                 UnifiedMakeOutcome::Made { captured_lir: None }
             } else {
                 UnifiedMakeOutcome::Fallback
@@ -339,15 +348,17 @@ pub(crate) fn try_make_unified_with_cas<'m, 'n>(
                 stats.record_fallback();
                 return UnifiedMakeOutcome::Fallback;
             };
-            let Some(mut built) = try_lower_unified_built_lir(
+            let built = try_lower_unified_built_lir(
                 &catalog,
                 builder.settings,
                 fn_frame,
                 tabled,
                 name,
                 shared,
                 stats,
-            ) else {
+            );
+            reset_and_trim_scratch(fn_frame);
+            let Some(mut built) = built else {
                 return UnifiedMakeOutcome::Fallback;
             };
             let sf = match scratch.scratch_frame.as_mut() {
@@ -361,8 +372,12 @@ pub(crate) fn try_make_unified_with_cas<'m, 'n>(
                 },
             };
             sf.reset();
-            let sc_erased = Erased::new(&*sf);
-            if prepare_built_lir_in_place(&mut built, machine, sc_erased.handle()).is_err() {
+            let prep_res = {
+                let sc_erased = Erased::new(&*sf);
+                prepare_built_lir_in_place(&mut built, machine, sc_erased.handle())
+            };
+            reset_and_trim_scratch(sf);
+            if prep_res.is_err() {
                 stats.record_fallback();
                 return UnifiedMakeOutcome::Fallback;
             }
@@ -840,10 +855,7 @@ where
             Err(_) => false,
         }
     };
-    scratch_frame.reset();
-    if scratch_frame.committed() > SCRATCH_TRIM_ABOVE {
-        scratch_frame.trim(SCRATCH_TRIM_KEEP);
-    }
+    reset_and_trim_scratch(scratch_frame);
     ok
 }
 
@@ -918,14 +930,12 @@ pub(crate) fn compile_blzlir_to_sota_in<'t>(
     worker_frame.reset();
 
```

**File**: `crates/blaze-cli/src/code_pool/worker.rs` (modified, +52/-7)
```diff
@@ -71,7 +71,8 @@ use super::permit::PoolGrant;
 use super::procs::{PROCS_WAIT, PoolClock, ProcsSide, WorkerProcsClient, WorkerProcsRelay};
 use super::unified::{
     DepBodyIrPool, DepBodyIrRecord, MAX_DEP_BZIR_ATTEMPTED, UnifiedMakeOutcome, UnifiedScratch,
-    capture_built_lir_in, compile_blzlir_to_sota_in, maybe_encode_dep_body_ir, try_make_unified,
+    capture_built_lir_in, compile_blzlir_to_sota_in, maybe_encode_dep_body_ir,
+    reset_and_trim_scratch, try_make_unified,
 };
 
 /// Default per-suite resident maker cap on multi-suite test/bin workers (Rule 18).
@@ -87,7 +88,10 @@ const SUITE_FRAME_HARD_RESET_AT: usize = 3 << 30;
 const SUITE_FRAME_KEEP: usize = 16 << 20;
 
 /// Virtual reservation for a Tier-1 worker's resettable per-function LIR/SOTA scratch frame.
-const TIER1_LIR_SCRATCH_RESERVE: usize = 16 << 20;
+/// Untouched virtual pages cost zero RSS; 2 GiB matches `build/lto.rs::EXPORT_LTO_WORKER_FRAME`
+/// so large functions never exhaust bump space, while committed pages above `SCRATCH_TRIM_ABOVE`
+/// are trimmed back to `SCRATCH_TRIM_KEEP` after each function.
+const TIER1_LIR_SCRATCH_RESERVE: usize = 2 << 30;
 
 // ---------------------------------------------------------------------------
 // THE ONE `Maker::of_start` site in `blaze-cli` (sealed via `PoolGrant`)
@@ -1192,8 +1196,8 @@ fn run_walk_worker_epoch<'w, S: WorkerSource>(
                 }
             }
             Err(_panicked) => {
+                unified_scratch.reset_and_trim();
                 if was_warm {
-                    unified_scratch.reset_and_trim();
                     return EpochEnd::Reset(Some(job));
                 }
                 let msg = shared_fmt(
@@ -1388,7 +1392,7 @@ fn run_tier_up_epoch<'w, 't, S: WorkerSource>(
                 .ok()
                 .flatten();
                 if compiled.is_none() {
-                    lir_scratch_frame.reset();
+                    reset_and_trim_scratch(lir_scratch_frame);
                 }
                 if done_ch
                     .send(
@@ -1555,7 +1559,7 @@ fn run_tier_up_epoch<'w, 't, S: WorkerSource>(
                         }
                     }
                     Err(_panicked) => {
-                        lir_scratch_frame.reset();
+                        reset_and_trim_scratch(lir_scratch_frame);
                         if was_warm {
                             return EpochEnd::Reset(Some(job));
                         }
@@ -1618,7 +1622,7 @@ pub(in crate::code_pool) fn run_tier_up_worker_loop<'t, S: WorkerSource>(
     loop {
         names_frame.reset();
         names_frame.trim(budget.frame_keep);
-        lir_scratch_frame.reset();
+        reset_and_trim_scratch(&mut lir_scratch_frame);
         match run_tier_up_epoch(
             worker,
             relay_slot,
@@ -1875,6 +1879,7 @@ fn run_suite_worker_epoch<'w, 't: 'w>(
     let mut makers: SuiteMakersCache<SuiteWorkerMaker<'w>> =
         SuiteMakersCache::new(tables, SUITE_WORKER_MOST_MAKERS);
     let mut scratch: AVec<'static, u8> = Vec::new_in(tables);
+    let mut makes = 0usize;
     let mut reset_needed = false;
     let mut reset_at = SUITE_FRAME_RESET_AT;
 
@@ -1887,7 +1892,7 @@ fn run_suite_worker_epoch<'w, 't: 'w>(
             },
         };
         scratch.clear();
-        let was_warm = allow_retry && worker_frame.used() > 0;
+        let was_warm = allow_retry && makes > 0;
         let outcome = {
             let _span = wcx.span("blaze code_pool: suite worker compiles one entry");
             crate::work::unwinding(|| -> Result<(), WalkError<RunError>> {
@@ -1960,11 +1965,13 @@ fn run_suite_worker_epoch<'w, 't: 'w>(
 
         let reply = match outcome {
             Ok(Ok(())) => {
+                makes = makes.saturating_add(1);
                 let mut bytes = Vec::with_capacity_in(scratch.len(), shared);
                 bytes.extend_from_slice(scratch.as_slice());
                 Ok(bytes)
             }
             Ok(Err(why)) => {
+                makes = makes.saturating_add(1);
                 let mut refusal = cross_walk_error(why, shared);
                 let enrich_panicked = makers
                     .kept(job.suite, job.entry, job.start)
@@ -2202,4 +2209,42 @@ mod tests {
         assert_eq!(crossed_suite.scope(), blaze_ladder::scope::Scope::Suite);
         assert_eq!(crossed_suite.at, None);
     }
+
+    #[test]
+    fn worker_scratch_reserves_exceed_trim_and_handle_large_bump_alloc() {
+        use super::super::unified::{
+            SCRATCH_TRIM_ABOVE, SCRATCH_TRIM_KEEP, UNIFIED_MONO_FRAME_RESERVE,
+            UNIFIED_SCRATCH_FRAME_RESERVE,
+        };
+
+        assert!(TIER1_LIR_SCRATCH_RESERVE >= (512 << 20));
+        assert!(UNIFIED_MONO_FRAME_RESERVE >= (512 << 20));
+        assert!(UNIFIED_SCRATCH_FRAME_RESERVE >= (512 << 20));
+        assert!(TIER1_LIR_SCRATCH_RESERVE > SCRATCH_TRIM_ABOVE);
+        assert!(UNIFIED_MONO_FRAME_RESERVE > SCRATCH_TRIM_ABOVE);
+        assert!(UNIFIED_SCRATCH_FRAME_R
```

**File**: `crates/blaze-cli/src/run_parent.rs` (modified, +7/-8)
```diff
@@ -1102,12 +1102,9 @@ impl UnifiedFastPathStats {
     }
 }
 
-/// Virtual reservation for a thread-local `MonoWorker` per-function bump frame (reset in O(1)
-/// before every function; untouched pages cost zero RSS).
-const UNIFIED_MONO_FRAME_RESERVE: usize = 16 << 20;
-
-/// Virtual reservation for a transient `UnifiedCatalog` assembly frame.
-const UNIFIED_CATALOG_FRAME_RESERVE: usize = 1 << 20;
+use crate::code_pool::unified::{
+    UNIFIED_CATALOG_FRAME_RESERVE, UNIFIED_MONO_FRAME_RESERVE, reset_and_trim_scratch,
+};
 
 /// Zero-copy CAS lookup for a reachable item's persisted `BZIR01` unified body IR record:
 /// - `Grain::Workspace`: reads `BodyFacts::body_ir` from the body's `BodyCheck` facts record and
@@ -1592,7 +1589,9 @@ fn try_make_unified_with<'m>(
             fn_frame.insert(frame)
         }
     };
-    try_lower_unified_code_entry(&catalog, builder, frame, tabled, name, entry, stats)
+    let ok = try_lower_unified_code_entry(&catalog, builder, frame, tabled, name, entry, stats);
+    reset_and_trim_scratch(frame);
+    ok
 }
 
 /// Wraps [`RunMaker`] with persisted `BZTV` [`crate::test_cache::VerifiedCache`] O(1) verification
@@ -1738,7 +1737,7 @@ impl<'h> VerifiedRunMaker<'h> {
                 Err(_) => false,
             }
         };
-        fn_frame.reset();
+        reset_and_trim_scratch(fn_frame);
         ok
     }
 }
```

---

### Incident Patch 3: `8f0e7123` (2026-12-02)
**Commit Message**: fix(engine_bodies): validate owner build script and check-scope deps in stands_as (#2939)

Prevent MemberState::Held members from standing (whole via stands() or
below heads via stands_below()) when a check-scope dependency or the
member's own build.rs fails on the phase path with an unchanged graph_out.

Previously stands_as only verified the member's own CrateScope names_out,
causing Piece A to push affected members into below/needed and crash in
BodiesStage::groups with EngineCheckError::ReadyHost ('the record stood a
member its records do not read'), or carry stale Held entries into
subsequent BLZMEMB records.

Shared via StandContext (0 ns overhead on the ready path where zero
Names/Scripts entries ran, single O(C) scan on healthy phase runs, and
per-member check_scope_in only when a crate in the graph lacks a
CrateScope input).

Adds regression test held_member_does_not_stand_when_dep_scope_or_script_fails
in engine_ready_edit_tests.rs covering both stands_below (Piece A) and
whole-stand (stands) transitions from Held to CutScope.

**File**: `crates/blaze-cli/src/engine_bodies.rs` (modified, +86/-21)
```diff
@@ -1738,37 +1738,98 @@ fn scope_inputs_whole(names: NamesInputs<'_, '_>, list: &blaze_world::crate_list
     checked.crates().all(|one| names.input_of(blaze_drive::key::crate_scope_name(&list.key(one))).is_some())
 }
 
+/// Shared inputs for [`stands`], [`stands_below`], and [`stands_as`], constructed once per
+/// [`BodiesStage::groups`] / [`BodiesStage::ready_reads`] call so both paths apply the exact same
+/// standing rule (rule 30) with zero per-member scan when every crate's `CrateScope` is present
+/// (or on the ready path where zero `Names`/`Scripts` entries ran).
+struct StandContext<'a, 'h, 'n> {
+    list: &'a blaze_world::crate_list::CrateList<'static>,
+    names: NamesInputs<'h, 'n>,
+    all_scopes_present: bool,
+    alloc: blaze_own::Alloc<'static>,
+}
+
+impl<'a, 'h, 'n> StandContext<'a, 'h, 'n> {
+    fn new(list: &'a blaze_world::crate_list::CrateList<'static>, names: NamesInputs<'h, 'n>, alloc: blaze_own::Alloc<'static>) -> Self {
+        let all_scopes_present = (names.stood_on().is_some() && !names.has_entries())
+            || (0..CrateGraph::len(list))
+                .all(|at| names.input_of(blaze_drive::key::crate_scope_name(&list.key(at))).is_some());
+        Self { list, names, all_scopes_present, alloc }
+    }
+}
+
 /// THE STANDING DECISION, made one way for the setup that takes it ([`BodiesStage::groups`]
 /// under `S::STANDING`) and the ready setup that reads back what the members it does not take
-/// need ([`BodiesStage::ready_reads`]): member `place` stands from the members record when the
+/// need ([`BodiesStage::ready_reads`]): member `member` stands from the members record when the
 /// record was made over `today`, no outline it holds or reaches is in `moved` (sorted), and its
-/// unit and its names input (name and out) are today's. `None`: it is visited.
+/// unit, its names input (name and out), its owner build script, and every crate in its check
+/// scope are today's. `None`: it is visited.
 ///
 /// The member's names input today (`unit.name`'s): entered this command, its entry (failed: it
 /// visits); not entered, on the phase path none (it visits); not entered on the ready driver,
 /// the row the stored answer it stands on holds, which IS the record's own, never read (piece
 /// C: no page per member): the record is taken only over that answer (`View::standing` checks
 /// `Header::made_at`), and every member in it was written with that answer's names input,
 /// entered there or standing there (a member whose names failed is never written).
-fn stands<'v, 'r>(view: &'v crate::engine_members_record::View<'r>, place: u32, today: &crate::engine_members_record::Header, moved: &[Name], unit: &crate::engine_body_plan::Unit, names: NamesInputs<'_, '_>) -> Option<&'v crate::engine_members_record::Member<'r>> {
-    view.standing(place, today, moved).filter(|kept| stands_as(kept, unit, names))
+fn stands<'v, 'r>(
+    view: &'v crate::engine_members_record::View<'r>,
+    member: usize,
+    today: &crate::engine_members_record::Header,
+    moved: &[Name],
+    unit: &crate::engine_body_plan::Unit,
+    ctx: &StandContext<'_, '_, '_>,
+) -> Option<&'v crate::engine_members_record::Member<'r>> {
+    let place = u32::try_from(member).unwrap_or(u32::MAX);
+    view.standing(place, today, moved).filter(|kept| stands_as(kept, member, unit, ctx))
 }
 
-/// Whether the member `kept` of a members record is today's `unit` with today's names input
-/// (or refusal state for a standing refused member; the half of [`stands`] past the record's own
-/// read list; [`stands_below`] shares it).
-fn stands_as(kept: &crate::engine_members_record::Member<'_>, unit: &crate::engine_body_plan::Unit, names: NamesInputs<'_, '_>) -> bool {
+/// Whether the member `kept` of a members record is today's `unit` with today's names input,
+/// owner build script, and check-scope dependency availability (or refusal state for a standing
+/// refused member; the half of [`stands`] past the record's own read list; [`stands_below`]
+/// shares it).
+fn stands_as(kept: &crate::engine_members_record::Member<'_>, member: usize, unit: &crate::engine_body_plan::Unit, ctx: &StandContext<'_, '_, '_>) -> bool {
     if kept.unit != *unit {
         return false;
     }
+    let names = ctx.names;
     match &kept.state {
         crate::engine_members_record::MemberState::Held(held) => {
             let today = match names.entry(unit.name) {
                 Some(entered) => entered.map(|own| (own.name, own.out)),
                 None => names.stood_on().map(|_| (unit.name, held.names_out)),
             };
             let Some((own_name, own_out)) = today else { return false };
-            held.names == own_name && held.names_out == own_out && own_out != work::failed_out()
+            if held.names != own_name || held.names_out != own_out || own_out == work::failed_out() {
+                return false;
+            }
+            // Owner's build script (`owner_env_by`, `body_types.rs:985`)
```

**File**: `crates/blaze-cli/src/engine_names.rs` (modified, +5/-0)
```diff
@@ -1277,6 +1277,11 @@ impl<'h, 'n> NamesInputs<'h, 'n> {
         }
     }
 
+    /// Whether any `Names` or `Scripts` entry was marked into the stage this command.
+    pub(crate) fn has_entries(&self) -> bool {
+        !self.stage.made.is_empty()
+    }
+
     /// `name`'s input this command: entered, or standing ([`NamesFrom`]).
     pub(crate) fn input_of(&self, name: Name) -> Option<Input> {
         match self.entered(name) {
```

**File**: `crates/blaze-cli/src/tests/engine_ready_edit_tests.rs` (modified, +185/-0)
```diff
@@ -1505,6 +1505,191 @@ fn cut_scope_member_stands_on_ready_edit_and_invalidates_when_dep_fixed() {
     assert_eq!(r4_lines, p4_lines, "step 4: stdout lines equal Phases");
 }
 
+/// Test runner for [`held_member_does_not_stand_when_dep_scope_or_script_fails`]: reads
+/// `p/data/ok.txt` through the checkout-read cells; returns an empty `Outputs` record when the
+/// file is `"ok\n"`, and fails the `Script` task cleanly otherwise.
+struct ToggleFailScriptRunner;
+
+impl crate::engine_scripts::ScriptRunner for ToggleFailScriptRunner {
+    fn run(
+        &self,
+        cx: &bstd::Cx,
+        root: &bstd::fs::Dir<bstd::fs::ReadWrite>,
+        name: blaze_drive::Name,
+        kept: Option<crate::engine_scripts::KeptReads>,
+        _: &[(blaze_drive::Input, &[u8])],
+    ) -> crate::scripts::PooledScript {
+        use crate::engine_script_reads::{self as reads, ReadKind};
+        let frame = cx.frame();
+        let (_, _, answer) = reads::now(cx, root, &ReadyTestNoStamps, crate::sweep::Plant::None, ReadKind::File, "p/data/ok.txt", None, frame)
+            .expect("script read answered");
+        let (stage_plant, _) = kept.expect("script runner has kept reads");
+        let subject = "file:p/data/ok.txt";
+        let digest = (answer != reads::NONE).then_some(answer);
+        let cells = reads::cells_of(core::iter::once((subject, digest)), stage_plant).expect("cell made");
+        if answer != blaze_proc_macro::script_sandbox::file_answer(b"ok\n") {
+            return crate::scripts::PooledScript {
+                did: Ok(crate::scripts::Ran::Failed {
+                    what: "simulated build script failure",
+                    words: blaze_own::Vec::new_in(std::alloc::Global),
+                    hole: false,
+                }),
+                used: 0,
+                ns: 0,
+                checkout: cells,
+                unkept: None,
+            };
+        }
+        let read_rows: std::vec::Vec<_> = cells.iter().map(|read| (read.name(), read.answer)).collect();
+        let erased = blaze_own::Erased::new(blaze_own::testing::heap().alloc());
+        let outputs = blaze_build_script::outputs::Outputs::read(b"", "/out", blaze_build_script::instr::OutputLimits::DEFAULT, erased.handle())
+            .expect("script output reads");
+        match crate::scripts::outputs_record(name, &read_rows[..], crate::scripts::RanAs::Native, &outputs, "p") {
+            made @ crate::scripts::Ran::Made(_) => crate::scripts::PooledScript { did: Ok(made), used: 0, ns: 0, checkout: cells, unkept: None },
+            failed => crate::scripts::PooledScript { did: Ok(failed), used: 0, ns: 0, checkout: reads::ReadList::new_in(blaze_own::testing::heap().shared()), unkept: None },
+        }
+    }
+}
+
+static TOGGLE_FAIL_SCRIPT_RUNNER: ToggleFailScriptRunner = ToggleFailScriptRunner;
+
+/// Regression test for the `engine_bodies.rs` Piece A `ReadyHost` crash (`the record stood a
+/// member its records do not read`): reverse transition `Held -> CutScope` (and owner `build.rs`
+/// failure) with unchanged `graph_out`.
+///
+/// 1. Cold check with `p` (`build = "build.rs"`, passing) + `b` (depends on `p`, body does not
+///    reference `p` at item level) + `w` (independent): all members are recorded `MemberState::Held`.
+/// 2. Break `p`'s build script without touching `Cargo.toml` (`graph_out` unchanged): `p`'s
+///    `Script` and `CrateScope` fail, `b`'s own `CrateScope` still succeeds with identical
+///    `names_out`, and `b/src/lib.rs` enters `owed` / `moved` with unchanged `entries_of`.
+///    - `b` MUST NOT stand (`stands_as` checks check-scope deps and owner `build.rs`): incremental
+///      check succeeds with zero `EngineCheckError::ReadyHost`, `w` still stands, `b` transitions
+///      cleanly to `CutScope` with normal refusal naming `p`, and `root` / `pages` / stdout match
+///      a fresh `Phases` check byte-for-byte.
+/// 3. Subsequent 1-line edit to `w/src/lib.rs`: stays on `driver: ready` with `p` (`ScopeFailed`)
+///    and `b` (`CutScope`) standing unvisited (0 outlines read back), matching `Phases`.
+#[test]
+fn held_member_does_not_stand_when_dep_scope_or_script_fails() {
+    let write_workspace = |io: &Io, ok: &str| {
+        write(io, "Cargo.toml", "[workspace]\nmembers = [\"p\", \"b\", \"b_idle\", \"w\"]\nresolver = \"2\"\n");
+        write(io, "p/Cargo.toml", "[package]\nname = \"p\"\nversion = \"0.1.0\"\nedition = \"2024\"\nbuild = \"build.rs\"\n");
+        write(io, "p/build.rs", "fn main() {}\n");
+        write(io, "p/data/ok.txt", ok);
+        write(io, "p/src/lib.rs", "pub fn from_p() -> u8 {\n    1\n}\n");
+        // `b` depends on `p` and calls `p::from_p()` in a body: when `p` fails, `b/src/lib.rs`
+        // enters `owed`/`moved` with unchanged `entries_of` (the `stands_below` / Piece A path).
+        write(io, "b/Cargo.toml", "[package]\nname = \"b\"\nversion = \"0.1.0\"\nedition = \"2024\"\n\n[dependencies]\np = { path = \"../p\" }\n");
+        w
```

#### Recent Merged Pull Requests:
- **PR #2955** (2026-12-02): perf(jit): kill speculative snowball, add WakePipe, drop cold BLZLIR02, SoA SymbolTierTable, fix BuildSink::Lir poly mismatch (@andrewgazelka)
- **PR #2954** (2026-12-02): fix(cas,cli): prevent concurrent compaction & stale-root-RMW dangling pointers + DST (@andrewgazelka)
- **PR #2953** (2026-12-02): docs: flatten docs/v2/* to docs/* and codify functional-first 85/15 + <T> vs using/&dyn rules (@andrewgazelka)
- **PR #2952** (2026-12-02): perf: crush cold check (preflight safety, t=0 sysroot singleflight, fast native scripts + wave compile gate) (@andrewgazelka)
- **PR #2951** (2026-12-02): feat(lint): add parallel_same_key_maps, parallel_buckets, and no_expect_too_many_args (@andrewgazelka)
- **PR #2950** (2026-12-02): docs(skills): add design-ux skill for CLI, TUI, and web standards (@andrewgazelka)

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

## X. cas,cli): prevent concurrent compaction & stale-root-RMW dangling pointers + DST

**RULE**:
When implementing operations in `crates/blaze-cas/src/plain.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b5d6d3de`: cas,cli): prevent concurrent compaction & stale-root-RMW dangling pointers + DST. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/blaze-cas/src/plain.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
mod concurrent_compact_tests;
#[cfg(test)]
    Batch, CACHEDIR_SIGNATURE, CACHEDIR_TAG, CARRY_ROUNDS, CommitDurability, Committed, DEFAULT_MAX_STORE_BYTES, Found, GRACE_NS, GcPlan, Got, INDEX_KEYS_MOST, IndexedRootUnion, LEASE_NS, LentRecord, Liveness,
    ROOT_LIFE_NS, Renewed, Report, SEGMENTS_MOST, SLICE_BYTES, SWEEP_BYTES, Scrubbed, Sliced, TAGS, TOUCH_NS, UNION_ROUNDS, WATERMARK_HIGH_PCT, WATERMARK_LOW_PCT, WINDOW, beside_key, store_leaf,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    Batch, CACHEDIR_SIGNATURE, CACHEDIR_TAG, CARRY_ROUNDS, CommitDurability, Committed, DEFAULT_MAX_STORE_BYTES, Found, GRACE_NS, GcPlan, Got, INDEX_KEYS_MOST, LEASE_NS, LentRecord, Liveness,
    ROOT_LIFE_NS, Renewed, Report, SEGMENTS_MOST, SLICE_BYTES, SWEEP_BYTES, Scrubbed, Sliced, TAGS, TOUCH_NS, WATERMARK_HIGH_PCT, WATERMARK_LOW_PCT, WINDOW, beside_key, store_leaf,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b5d6d3de` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
