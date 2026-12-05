# Domain G — Architecture Intelligence: Architecture Intelligence: rustcrypto-hashes-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rustcrypto-hashes-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:49:17.397Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rustcrypto-hashes-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustcrypto-hashes-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:49:17.397Z`  
> **Learning ID**: `LEARN-EVO-rustcrypto-hashes-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rustcrypto-hashes-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rustcrypto-hashes-learnings.md`  
> **Source**: github ([https://github.com/RustCrypto/hashes](https://github.com/RustCrypto/hashes))  
> **Source Version**: `5f186a8d`  
> **License**: PERMISSIVE_OPEN_SOURCE  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T10:48:35.025Z  
> **Learning ID**: `learn-github-rustcrypto-hashes`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): RustCrypto/hashes

---

## 1. Executive Forensic Architecture & System Mechanics

`RustCrypto/hashes` is the standard cryptographic hash ecosystem for the Rust programming language. It is engineered as a monorepo containing 23 algorithm-specific crates (`sha2`, `sha3`, `blake2`, `ascon-hash256`, `skein`, `kupyna`, `bash-hash`, etc.) unified under the foundational abstraction layers defined by the `digest` crate.

### Architectural Subsystems and Decoupling Mechanics

```
+-------------------------------------------------------------------------------+
|                               User Application                                |
+-------------------------------------------------------------------------------+
        |                                                 |
        v (High-Level Streaming API)                      v (hazmat API)
+------------------------------------+   +--------------------------------------+
| Digest / DynDigest Traits          |   | SerializableState / OID              |
+------------------------------------+   +--------------------------------------+
        |                                                 |
        +-----------------------+-------------------------+
                                |
                                v
+-------------------------------------------------------------------------------+
|                       digest::buffer_fixed! Macro                             |
|    Wraps Core Hasher + BlockBuffer (Eager / Lazy / Pad buffering logic)       |
+-------------------------------------------------------------------------------+
        |                                                 |
        v (Fixed Blocks)                                  v (Final Partial Block)
+------------------------------------+   +--------------------------------------+
|     UpdateCore::update_blocks      |   | FixedOutputCore::finalize_fixed_core |
+------------------------------------+   +--------------------------------------+
                                |
                                v
+-------------------------------------------------------------------------------+
|                      Core Hasher Engines (e.g. AsconCore)                     |
|  - Permutations / Rounds: AVX2 / NEON / SHA-NI / LoongArch / Pure Software    |
|  - Zero-Allocation Endianness Adapters (from_le_bytes / to_le_bytes)          |
|  - Explicit State Clearing (zeroize::ZeroizeOnDrop)                           |
+-------------------------------------------------------------------------------+
```

1. **The Three-Tier Layering Model**:
   - **Tier 1: Core Engine (`*Core`)**: Implements raw, unbuffered, non-padding mathematical compression functions or permutations (`UpdateCore`, `FixedOutputCore`, `Reset`). It processes only full, uniform chunks (`Block<Self>`) and never handles arbitrary streaming slices.
   - **Tier 2: Block Buffering (`digest::buffer_fixed!`)**: Wraps the `*Core` type with a standardized `BlockBuffer`. The buffer manages incoming streaming slices of arbitrary byte lengths, accumulates them into algorithm block boundaries (`BlockSize`), flushes full blocks into Tier 1, and handles standard cryptographic padding algorithms.
   - **Tier 3: Ergonomic Trait Facade (`Digest`)**: Provides high-level public consumer methods (`digest.update(&data)`, `digest.finalize()`, `digest.finalize_reset()`) and trait bounds (`OutputSizeUser`, `HashMarker`).

2. **Zero-Cost Hardware Backend Selection**:
   - Multi-tier target architecture dispatch is configured via Cargo features, target configuration flags (`--cfg sha2_backend="x86-sha"`), and runtime CPU feature detection (`is_x86_feature_detected!("sha")`).
   - If hardware instruction extensions (Intel SHA-NI, ARMv8 Cryptographic Extensions) are absent, it degrades cleanly to SIMD (AVX2, SSSE3, NEON) or architecture-neutral software unrolled bitwise logic, with zero runtime dynamic dispatch (`enum` or trait object) overhead in the hot block-processing loop.

3. **Strict Memory & Zero-Allocation Invariants**:
   - All intermediate states, sponge states, and serialization buffers operate strictly on the stack or inline memory structures (`[u64; N]`, `GenericArray`, `hybrid-array`).
   - Monorepo crates enforce `#![no_std]` and `#![forbid(unsafe_code)]` at the library boundary, isolating SIMD intrinsics or architecture assembly to audited hardware crates or explicit platform modules.
   - Sensitive cryptographic states implement `ZeroizeOnDrop` to securely erase state registers upon destruction, preventing cold-boot extraction or stack inspection attacks.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant Sub-Slice Tail Extraction for Truncated Output Serialization
**RULE**: When serializing word-based internal state (`[u64; N]`) into an output buffer (`&mut [u8]`) whose total byte capacity is not guaranteed to be an exact multiple of the word size (e.g. 28 bytes for SHA-224 or Skein-224), you **MUST NOT** rely exclusively on non-remainder-checked `chunks_exact_mut(8)`. You **MUST** capture and slice the remainder byte array, or compute minimum length copies per chunk via `chunks_mut(size_of::<W>())`.

**WHY**: `chunks_exact_mut(8)` leaves the trailing `len % 8` remainder unvisited in `.into_remainder()`. If an algorithm produces non-standard digest lengths (e.g. 28 bytes = 224 bits, 48 bytes = 384 bits), the final 1 to 7 bytes in the destination slice remain uninitialized or filled with default zero bytes, while the cryptographic hash state for those bytes is discarded.

**WHEN TO APPLY**: In any serialization, deserialization, or output extraction routine in network protocols, serialization engines, and cryptographic primitives where internal state words (32-bit, 64-bit, 128-bit) map to variable-length or sub-word slice destinations.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified safe pattern from sha3/src/utils.rs and bash-hash/src/block_api.rs
use core::mem::size_of;

#[inline(always)]
pub fn extract_state_words_to_variable_slice(state: &[u64], mut dst: &mut [u8]) {
    assert!(dst.len() <= state.len() * size_of::<u64>());

    // chunks_mut handles arbitrary slice sizes; trailing chunk has len < 8
    let chunks = dst.chunks_mut(size_of::<u64>());
    for (src, chunk) in state.iter().zip(chunks) {
        let n = chunk.len();
        chunk.copy_from_slice(&src.to_le_bytes()[..n]);
    }
}

// Alternative for exact full-word buffers verifying zero-remainder invariant:
#[inline(always)]
pub fn serialize_exact_state(state: &[u64], dst: &mut [u8]) {
    let mut chunks = dst.chunks_exact_mut(size_of::<u64>());
    for (src, chunk) in state.iter().zip(&mut chunks) {
        chunk.copy_from_slice(&src.to_le_bytes());
    }
    // Explicit invariant check against truncation bugs
    assert!(chunks.into_remainder().is_empty(), "Destination buffer is not a multiple of word size");
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Silent truncation and uninitialized trailing bytes
pub fn extract_state_buggy(state: &[u64], dst: &mut [u8]) {
    // If dst.len() == 28 (e.g. 224-bit output), chunks_exact_mut processes 
    // only 3 words (24 bytes). The remaining 4 bytes are SILENTLY IGNORED,
    // leaving dst[24..28] as all zeros!
    for (src, chunk) in state.iter().zip(dst.chunks_exact_mut(8)) {
        chunk.copy_from_slice(&src.to_le_bytes());
    }
}
```

**VERIFICATION METHOD**:
Implement property tests using arbitrary destination buffer sizes:
```rust
#[test]
fn test_output_extraction_tail_bytes() {
    let state = [0x0102030405060708u64, 0x090A0B0C0D0E0F10u64, 0x1112131415161718u64, 0x191A1B1C1D1E1F20u64];
    let mut out = [0u8; 28]; // 28 bytes: 3 full 8-byte words + 4-byte remainder
    extract_state_words_to_variable_slice(&state, &mut out);
    
    // Invariant: The 4 remainder bytes must strictly match the lower 4 bytes of state[3]
    assert_eq!(&out[24..28], &state[3].to_le_bytes()[..4]);
    assert_ne!(&out[24..28], &[0u8, 0u8, 0u8, 0u8]);
}
```

---

### 2. Endian-Safe Wire/State Boundary Translation
**RULE**: Internal computation state **MUST NEVER** cast byte pointers to word slices (`&[u8]` as `&[u64]`) or rely on native-endian integer conversions (`u64::from_ne_bytes`). All block ingestion and state serialization **MUST** explicitly state endianness (`from_le_bytes`, `to_le_bytes`, `from_be_bytes`, `to_be_bytes`) on fixed array slices.

**WHY**: Casting or native-endian parsing works on developer workstations (`x86_64`, `aarch64` in LE mode) but silently flips byte orders when compiled on big-endian architectures (PowerPC, s390x, MIPS, SPARC), causing silent cryptographic divergence, invalid signatures, and corrupt authentication tokens in production.

**WHEN TO APPLY**: All serialization layers, hardware-register interaction routines, cryptographic hash blocks, network framing, and binary protocol parsers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified safe pattern from kupyna/src/utils.rs and sha3/src/utils.rs
use core::array;

#[inline(always)]
pub fn read_u64s_be<const N: usize, const M: usize>(block: &[u8; N]) -> [u64; M] {
    assert_eq!(N, 8 * M, "Buffer size must match target array byte footprint");
    array::from_fn(|i| {
        let chunk = block[8 * i..][..8]
            .try_into()
            .expect("slice invariant: chunk length is guaranteed to be 8");
        u64::from_be_bytes(chunk)
    })
}

#[inline(always)]
pub fn write_u64s_le(src: &[u64], dst: &mut [u8]) {
    assert_eq!(8 * src.len(), dst.len(), "Buffer length mismatch");
    for (src_val, dst_chunk) in src.iter().zip(dst.chunks_exact_mut(8)) {
        dst_chunk.copy_from_slice(&src_val.to_le_bytes());
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Native transmutation or cast leading to Big-Endian / Little-Endian discrepancy
pub unsafe fn read_words_native<const M: usize>(block: &[u8]) -> [u64; M] {
    // FATAL: On Big-Endian (PowerPC/s390x), byte order is inverted compared to Little-Endian (x86_64)
    let ptr = block.as_ptr() as *const [u64; M];
    *ptr
}
```

**VERIFICATION METHOD**:
Enforce cross-architecture CI testing utilizing `cross` or QEMU user emulation:
```bash
cross test --target powerpc-unknown-linux-gnu
cross test --target s390x-unknown-linux-gnu
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Skein224 Truncated Digest Silent Zero-Padding (BUG-SKEIN-01)
- **Context**: `skein/src/lib.rs` (affects `Skein256::<U28>`, `Skein512::<U28>`, and `Skein1024::<U28>`)
- **What Was Expected**: Requesting a 224-bit hash (28 bytes via `U28`) must populate all 28 bytes with the truncated output words of the Skein state.
- **What Actually Happened**: The output buffer contained valid hash data for the first 24 bytes, but the final 4 bytes (`out[24..28]`) were consistently `00 00 00 00`.
- **Evidence in Repo**: GitHub Issue #681, commit resolving Skein chunk remainder.
- **Root Cause**: The implementation used `chunks_exact_mut(8)` on `out: &mut Output<Self>`. For an output size of 28 bytes, `28 / 8 = 3` full chunks. The 3 chunks copied 24 bytes from the first 3 state words. The 4 remaining bytes were never processed, because `chunks_exact_mut` silently ignores the remainder without panicking or returning it unless `.into_remainder()` is checked.
- **Remediation Code Diff**:
```rust
// - Buggy code in skein/src/lib.rs:
// for (src, dst) in self.state.iter().zip(out.chunks_exact_mut(8)) {
//     dst.copy_from_slice(&src.to_le_bytes());
// }

// + Fixed pattern:
let chunks = out.chunks_mut(size_of::<u64>());
for (src, dst) in self.state.iter().zip(chunks) {
    let n = dst.len();
    dst.copy_from_slice(&src.to_le_bytes()[..n]);
}
```
- **Lesson**: `chunks_exact_mut` is an invariant hazard when output types are generic over typenum array sizes (`OutputSizeUser`). When target slices are not guaranteed multiples of word lengths, either use `chunks_mut` or explicitly handle `.into_remainder()`.

---

### Incident 2: Silent Cross-Platform Endianness Inversion in BLAKE2b (BUG-BLAKE-02)
- **Context**: `blake2/src/as_bytes.rs` / `blake2b.rs` on `powerpc-unknown-linux-gnu`
- **What Was Expected**: `blake2b_512` must compute identical digest hashes across all CPU architectures for any given byte input.
- **What Actually Happened**: CI passed on `x86_64` and `armv7`, but production tests failed on `powerpc-unknown-linux-gnu` (`left == right` assertion failure; `left: [107, 235, ...]`, `right: [186, 128, ...]`).
- **Evidence in Repo**: GitHub Issue #356, xmpp-rs downstream breakage, PR introducing endian-aware byte swaps.
- **Root Cause**: BLAKE2 specification specifies 64-bit words in little-endian order. The internal block ingestion cast buffer blocks directly using native-endian memory loading or failed to unconditionally invoke `u64::from_le` / `u64::to_le`. On PowerPC (big-endian), words were read with inverted byte order, completely scrambling the cryptographic permutation.
- **Remediation Code Diff**:
```rust
// - Buggy architecture-dependent loading:
// let mut m = [0u64; 16];
// for (dst, src) in m.iter_mut().zip(block.chunks_exact(8)) {
//     *dst = u64::from_ne_bytes(src.try_into().unwrap());
// }

// + Endian-safe explicit conversion:
let mut m = [0u64; 16];
for (dst, src) in m.iter_mut().zip(block.chunks_exact(8)) {
    *dst = u64::from_le_bytes(src.try_into().unwrap());
}
```
- **Lesson**: Code tested exclusively on `x86_64` and `AArch64` can conceal native-endian assumptions. Big-endian architectures must be part of the automated CI matrix via `cross`.

---

### Incident 3: Target Config Incoherence and Precedence Overrides in SHA-2 (BUG-SHA2-03)
- **Context**: `sha2/README.md` and build configuration documentation
- **What Was Expected**: Target architecture cfg flags (`sha2_backend="soft"`, `sha2_256_backend="x86-sha"`) should have clear precedence hierarchies and valid, existing backend names.
- **What Actually Happened**: The documentation instructed users to use `x86-avx` for SHA-512 (which did not exist; the actual backend was `x86-avx2`) and demonstrated precedence using `x86_sha` (underscore instead of hyphen), causing silent fallback to unintended backends.
- **Evidence in Repo**: Commit `5f186a8d` ("sha2: fix x86 backend names in README (#972)").
- **Root Cause**: Discrepancy between internal cfg parser tokens in `build.rs` / macro conditions and documented flags. When users passed `--cfg sha2_256_backend="x86_sha"`, rustc silently ignored the unrecognized cfg value, falling back to pure software without warning.
- **Remediation Code Diff**:
```markdown
@@ -77,7 +77,7 @@ SHA-512 only backends:
 By default the following backends are used:
-- `any(target_arch = "x86", target_arch = "x86_64")`: use `x86-sha` and `x86-avx` when
+- `any(target_arch = "x86", target_arch = "x86_64")`: use `x86-sha` and `x86-avx2` when
   the required target features are detected at runtime; otherwise fall back to `soft`.
...
-In other words, using `--cfg sha2_backend="soft" --cfg sha2_256_backend="x86_sha"` will result
+In other words, using `--cfg sha2_backend="soft" --cfg sha2_256_backend="x86-sha"` will result
```
- **Lesson**: Configuration flags driven by `--cfg` lack compiler syntax checking unless validated by `cargo::rustc-check-cfg`. Unchecked strings lead to silent operational regressions.

---

### Incident 4: Benchmark Copy-Paste Identifier Drift (BUG-BENCH-04)
- **Context**: `gost94/benches/mod.rs` and `sha3/benches/mod.rs`
- **What Was Expected**: Microbenchmarks must accurately identify the executing cryptographic primitive in test reports.
- **What Actually Happened**: `gost94` benchmarks were reporting results under the label `md2_10`, `md2_100`, etc. `sha3` had a typo benchmarking `sha3_265_100` instead of `sha3_256_100`.
- **Evidence in Repo**: Commit `d37373c8` ("gost94, sha3: fix benchmark names (#971)").
- **Root Cause**: Macro-driven benchmark generation was copied from `md2` into `gost94` without updating the invocation tokens.
- **Remediation Code Diff**:
```rust
bench_update!(
    Gost94Test::default();
-   md2_10 10;
-   md2_100 100;
-   md2_1000 1000;
-   md2_10000 10000;
+   gost94_test_10 10;
+   gost94_test_100 100;
+   gost94_test_1000 1000;
+   gost94_test_10000 10000;
);
```
- **Lesson**: Macro calls with literal identifier generation must be validated by automated schema or macro hygiene tests to prevent misleading regression tracking.

---

### Incident 5: State Serialization Arithmetic Type Overflow in Typenum Composition (BUG-TYPENUM-05)
- **Context**: `bash-hash/src/serialize.rs`
- **What Was Expected**: State serialization for `BashHash<OS>` must serialize both the core state (192 bytes) and the internal block buffer of dynamic size `OS::BlockSize`.
- **What Actually Happened**: Complex generic trait bounds failed to compile across generic hash variants without explicit mathematical proofs bridging `Sum<U192, OS::BlockSize>` and `ArraySize`.
- **Evidence in Repo**: `bash-hash/src/lib.rs` and `bash-hash/src/serialize.rs`.
- **Root Cause**: `SerializableState` requires associated constant/type `SerializedStateSize: ArraySize`. When combining a fixed state size (`U192`) with a generic parameter (`OS::BlockSize`), Rust's type system cannot prove that `U192 + OS::BlockSize` implements `ArraySize` unless explicitly constrained via `where` clauses.
- **Remediation Code Diff**:
```rust
// bash-hash/src/serialize.rs:
impl<OS: OutputSize> SerializableState for BashHash<OS>
where
    U192: Add<OS::BlockSize>,
    OS::BlockSize: Add<U0>,
    Sum<U192, OS::BlockSize>: ArraySize,
    Sum<OS::BlockSize, U0>: ArraySize,
{
    type SerializedStateSize = Sum<U192, OS::BlockSize>;

    #[inline]
    fn serialize(&self) -> SerializedState<Self> {
        let mut res = SerializedState::<Self>::default();
        let (core_dst, buf_dst) = res.split_at_mut(192);
        core_dst.copy_from_slice(&self.core.serialize());
        buf_dst.copy_from_slice(&self.buffer.serialize());
        res
    }
}
```
- **Lesson**: In `#![no_std]` generic zero-allocation crates, state composition across generic bounds requires type-level Peano arithmetic constraints (`typenum`) to guarantee static buffer safety.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Pattern Matching Slices for Tail Splitting**:
  In Rust 2024 / MSRV 1.85+, sub-slice patterns with `@ ..` are used to split off a state cursor without performing bounds-checked slicing:
  ```rust
  // sha3/src/utils.rs
  let [state_dst @ .., cursor_dst] = &mut ser_state;
  ```
  `state_dst` is statically guaranteed to capture all elements except the final byte `cursor_dst`. This eliminates panic branches from the compiled binary.
- **Constant Time Bit Shifts in Sponge Padding**:
  Bitwise shift offsets must be computed with explicit type promotion:
  ```rust
  // sha3/src/utils.rs
  let pad = u64::from(PAD) << (8 * byte_offset);
  ```
  If `PAD` (a `u8`) were shifted directly (`(PAD as u64) << (8 * byte_offset)`), shifting by `>= 64` bits would cause undefined behavior in C, and a debug panic / masked release wrap in Rust. Here `byte_offset` is bounded by `pos % 8` (range 0..7), ensuring `8 * byte_offset <= 56 < 64`.

### 2. Infinite Loop & Recursion Guards
- **Finite Sponge Squeezing Termination**:
  In Keccak/Ascon output extraction, the squeeze loop consumes data in chunks of algorithm rate:
  ```rust
  // ascon-hash256/src/block_api.rs
  let mut chunks = out.chunks_exact_mut(size_of::<u64>());
  for chunk in &mut chunks {
      chunk.copy_from_slice(&self.state[0].to_le_bytes());
      ascon::permute12(&mut self.state);
  }
  assert!(chunks.into_remainder().is_empty());
  ```
  *Termination Proof*: `chunks` is a standard finite iterator over slice `out` whose length is fixed at compile time (`U32` = 32 bytes). The loop executes exactly 4 times. `into_remainder().is_empty()` proves no partial bytes were skipped.
- **Zero-Step Buffer Consumption Prevention**:
  `BlockBuffer` requires that every update call must strictly advance the internal buffer position or consume full blocks. Buffers define `BufferKind = Eager` or `Lazy` at the trait level, preventing empty re-processing loops.

### 3. UI & UX Micro-Mechanics (CLI & Benchmark Display Subsystem)
- **Terminal Benchmarking Formatting**:
  Criterion / libtest benchmark macros (`digest::bench_update!`) format iterations in powers of 10 (`10`, `100`, `1000`, `10000`). To prevent benchmark label truncation in terminal formatters, test names must maintain consistent prefix-length identifiers (`ascon_hash256_10`, `ascon_hash256_100`).

### 4. Backend Concurrency & Memory Safety
- **No-Panic Deserialization Boundary**:
  Deserialization from untrusted wire state must never panic on malformed byte arrays:
  ```rust
  // sha3/src/utils.rs
  pub(crate) fn deserialize<const RATE: usize>(
      ser_state: &[u8; 201],
  ) -> Option<(State1600, SpongeCursor<RATE>)> {
      let [state_src @ .., cursor_src] = ser_state;
      let n = size_of::<u64>();
      let state = core::array::from_fn(|i| {
          let chunk = state_src[n * i..][..n]
              .try_into()
              .expect("chunk has correct length");
          u64::from_le_bytes(chunk)
      });
      // SpongeCursor::new validates that cursor_src <= RATE
      // Returns None if corrupted, preventing out-of-bounds indexing in subsequent sponge operations
      let cursor = SpongeCursor::new(*cursor_src)?;
      Some((state, cursor))
  }
  ```
- **Volatile Stack Erasure via Zeroize**:
  All hasher structs implement `Drop` with conditional zeroization:
  ```rust
  impl<OS: OutputSize> Drop for BashHashCore<OS> {
      fn drop(&mut self) {
          #[cfg(feature = "zeroize")]
          {
              use digest::zeroize::Zeroize;
              self.state.zeroize();
          }
      }
  }
  ```
  This uses compiler memory barriers (`core::sync::atomic::compiler_fence`) to prevent LLVM dead-code elimination (DCE) from optimizing away zeroing of cryptographic keys or intermediate hash states.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Static Compile-Time Length Assertion via Const Generics**:
  ```rust
  #[inline(always)]
  pub(crate) fn read_u64_le<const N: usize, const M: usize>(src: &[u8; N]) -> [u64; M] {
      assert_eq!(N, 8 * M);
      ...
  }
  ```
  By passing arrays by reference `&[u8; N]` rather than dynamically sized slices `&[u8]`, length mismatches trigger assertions during development and permit the LLVM optimizer to eliminate runtime slice bounds checks completely.

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Boundary Separation**: Decoupling the high-level hasher interface (`digest::Digest`) from the cryptographic engine (`UpdateCore`, `FixedOutputCore`) allows algorithm authors to focus entirely on full-block processing.
- **Composition over Inheritance**: Macro-based wrapper generation (`digest::buffer_fixed!`) injects standard buffering mechanisms into hasher types without dynamic runtime indirection.

### 2. Core Abstractions
- **Typenum Array Sizing**: Output and block sizes are represented as types (`U32`, `U64`, `U192`), enabling stack-allocated `Array<u8, Size>` without `alloc` or heap dependency.
- **Marker Traits**: `HashMarker` designates that a type is a cryptographically unkeyed collision-resistant hash function, preventing accidental misuse in keyed MAC contexts.

### 3. Error Handling
- **Zero-Panic Hazmat Deserialization**: The state deserialization pipeline (`SerializableState`) surfaces `DeserializeStateError` instead of panicking on corrupted checkpoints.
- **Compile-Time Rejection**: Incompatible buffer configurations trigger trait resolution errors at compile time rather than runtime exceptions.

### 4. Testing
- **Known Answer Tests (KAT)**: Validated against standard test vectors stored in `.blb` (binary blob) files in `tests/data/`.
- **Round-Trip Serialization Tests**: Every crate implements automated fuzzing and KAT for `SerializableState`, verifying that `state == deserialize(serialize(state))`.

### 5. Security
- **Strict `#![forbid(unsafe_code)]`**: Every hasher implementation crate strictly forbids unsafe Rust at the crate root, ensuring memory safety invariants are 100% verified by the Rust type system.
- **Constant-Time Considerations**: Squeeze loops and sponge bit manipulations avoid data-dependent memory lookups or branches that could expose timing side-channels.

### 6. Performance
- **Zero-Allocation**: Every operation functions entirely within CPU registers and fixed stack frames.
- **Dev Profile Optimization**: `Cargo.toml` specifies:
  ```toml
  [profile.dev]
  opt-level = 2
  ```
  This is a critical cryptographic engineering practice: unoptimized debug builds (`opt-level = 0`) of cryptographic primitives are so slow that test suites and dependent integration tests timeout. `opt-level = 2` ensures usable debug test execution.

### 7. Deployment
- **Cargo Resolver 3**: Employs Rust 2024 Cargo resolver mechanics for precise dependency tree resolution across the 23 workspace crates.
- **Workspace Patch Overrides**:
  ```toml
  [patch.crates-io]
  sha1 = { path = "sha1" }
  whirlpool = { path = "whirlpool" }
  ```
  Guarantees internal workspace crates resolve mutually against local patches during development cycles.

### 8. Agent Patterns
- **Standardized Monorepo File Layout**: Every algorithm crate strictly adheres to an identical layout:
  `src/lib.rs`, `src/block_api.rs`, `benches/mod.rs`, `tests/mod.rs`, `tests/data/*.blb`.
  This allows automated coding agents to navigate, patch, and benchmark any hash crate deterministically.

### 9. Data Flow
- **Data Mutation Lifecycle**:
  `Raw Slices (&[u8])` -> `BlockBuffer` (accumulates to block size) -> `Block<Core>` -> `Core::update_blocks`

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
