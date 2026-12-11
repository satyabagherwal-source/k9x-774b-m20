# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: zama-ai-tfhe-rs-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zama-ai-tfhe-rs-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T04:54:21.330Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zama-ai-tfhe-rs-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zama-ai-tfhe-rs-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T04:54:21.330Z`  
> **Learning ID**: `LEARN-EVO-zama-ai-tfhe-rs-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 89%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zama-ai-tfhe-rs-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zama-ai-tfhe-rs-learnings.md`  
> **Source**: github ([https://github.com/zama-ai/tfhe-rs](https://github.com/zama-ai/tfhe-rs))  
> **Source Version**: `5a723981`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T04:54:12.465Z  
> **Learning ID**: `learn-github-zama-ai-tfhe-rs`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): zama-ai/tfhe-rs

> **Canonical Artifact**: `07_PROJECT_LEARNING/zama-ai-tfhe-rs-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/zama-ai/tfhe-rs](https://github.com/zama-ai/tfhe-rs))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T04:54:12.458Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zama-ai/tfhe-rs`
- **Description**: TFHE-rs: A Pure Rust implementation of the TFHE Scheme for Boolean and Integer Arithmetics Over Encrypted Data.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 1691 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/aes/aes_utilities.h`
```
#ifndef AES_UTILITIES
#define AES_UTILITIES
#include "../integer/integer_utilities.h"

// AES state dimensions

/// @brief Bits per state byte
static constexpr uint32_t AES_BITS_PER_BYTE = 8;
/// @brief State bytes
static constexpr uint32_t AES_STATE_BYTES = 16;
/// @brief State bits, one radix block each once bitsliced
static constexpr uint32_t AES_STATE_BITS = AES_STATE_BYTES * AES_BITS_PER_BYTE;

/// @brief S-box wires (22 a, 68 b, 18 c), sizes the S-box workspace. Kept in
/// sync with the circuit by a static_assert in the S-box
static constexpr uint32_t AES_SBOX_WIRE_SLOTS = 108;

/// @brief ANDs in the widest S-box layer (the c wires), sizes and_lut and the
/// batch staging buffer. Also checked by a static_assert in the S-box
static constexpr uint32_t AES_SBOX_AND_GATES = 18;

/// @brief What an int_aes_encrypt_buffer is for. FULL_ENCRYPTION for the CTR
/// loop, SBOX_ONLY for the key schedule which only needs the S-box
enum class aes_buffer_scope { FULL_ENCRYPTION, SBOX_ONLY };

// state_lut slots. Slot 0 is the resting one, whoever picks another must put
// AES_LUT_FLUSH back before returning

/// @brief Flush, x & 1, resting slot
static constexpr uint32_t AES_LUT_FLUSH = 0;
/// @brief Carry combine of the CTR adder on kill 0, propagate 1, generate 2.
/// With that encoding the symbol is just a + b, no PBS needed to build it
static constexpr uint32_t AES_LUT_CTR_SELECT = 1;
/// @brief Sum bit of the CTR adder, propagate xor carry
static constexpr uint32_t AES_LUT_CTR_SUM = 2;
/// @brief state_lut slots under FULL_ENCRYPTION
static constexpr uint32_t AES_NUM_STATE_LUTS = 3;

// and_lut slots, same resting slot rule

/// @brief AND on a levelled sum, x == 2, resting slot
static constexpr uint32_t AES_ANDLUT_AND = 0;
/// @brief Flush, for batches too wide for state_lut
static constexpr uint32_t AES_ANDLUT_FLUSH = 1;
/// @brief and_lut slots
static constexpr uint32_t AES_NUM_ANDLUT_SLOTS = 2;

/// @brief The two multi slot LUTs every PBS of the encryption goes through.
/// and_lut for the S-box ANDs and wide flushes, state_lut for state wide
/// flushes and the CTR adder.
template <typename Torus> struct int_aes_lut_buffers {
  /// @brief Sized for the widest AND layer, AES_SBOX_AND_GATES *
  /// num_aes_inputs * sbox_parallelism blocks
  int_radix_lut<Torus> *and_lut;
  /// @brief One state worth of blocks, AES_STATE_BITS * num_aes_inputs. Only
  /// the flush slot under SBOX_ONLY
  int_radix_lut<Torus> *state_lut;

  int_aes_lut_buffers(CudaStreams streams, const int_radix_params &params,
                      bool allocate_gpu_memory, uint32_t num_aes_inputs,
                      uint32_t sbox_parallelism, uint64_t &size_tracker,
                      aes_buffer_scope scope) {

    this->and_lut = new int_radix_lut<Torus>(
        streams, params, AES_NUM_ANDLUT_SLOTS,
        AES_SBOX_AND_GATES * num_aes_inputs * sbox_parallelism,
        allocate_gpu_memory, size_tracker);

    std::function<Torus(Torus)> and_lambda = [](Torus x) -> Torus {
      return x == 2 ? 1 : 0;
    };
    std::function<Torus(Torus)> flush_lambda = [](Torus x) -> Torus {
      return x & 1;
    };

    auto active_streams_and_lut = streams.active_gpu_subset(
        AES_SBOX_AND_GATES * num_aes_inputs * sbox_parallelism,
        params.pbs_type());
    this->and_lut->generate_and_broadcast_lut(
        active_streams_and_lut, {AES_ANDLUT_AND, AES_ANDLUT_FLUSH},
        {and_lambda, flush_lambda}, LUT_0_FOR_ALL_BLOCKS);

    const bool needs_ctr_luts = (scope == aes_buffer_scope::FULL_ENCRYPTION);
    this->state_lut = new int_radix_lut<Torus>(
        streams, params, needs_ctr_luts ? AES_NUM_STATE_LUTS : 1,
        AES_STATE_BITS * num_aes_inputs, allocate_gpu_memory, size_tracker);

    auto active_streams_state_lut = streams.active_gpu_subset(
        AES_STATE_BITS * num_aes_inputs, params.pbs_type());
    this->state_lut->generate_and_broadcast_lut(active_streams_state_lut,
                                                {AES_LUT_FLUSH}, {flush_lambda},
                                                LUT_0_FOR_ALL_BLOCKS);

    if (needs_ctr_luts) {
      std::function<Torus(Torus, Torus)> select_lambda =
          [](Torus hi, Torus lo) -> Torus { return hi == 1 ? lo : hi; };

      std::function<Torus(Torus, Torus)> sum_lambda = [](Torus p,
                                                         Torus c) -> Torus {
        return (p == 1 ? 1 : 0) ^ (c == 2 ? 1 : 0);
      };

      this->state_lut->generate_and_broadcast_bivariate_lut(
          active_streams_state_lut, {AES_LUT_CTR_SELECT, AES_LUT_CTR_SUM},
          {select_lambda, sum_lambda}, LUT_0_FOR_ALL_BLOCKS);
    }
  }

  void release(CudaStreams streams) {
    this->and_lut->release(streams);
    delete this->and_lut;
    this->and_lut = nullptr;

    this->state_lut->release(streams);
    delete this->state_lut;
    this->state_lut = nullptr;
    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

/// @brief The fixed GF(2) maps of AES as index tables, each one a single
/// levelled launch through host_radix_gather_sum.
///
/// A permutation or a 5 term sum costs the same, one launch and no PBS.
/// Written in bit positions, the table repeats them for every input, so they
/// don't grow with num_aes_inputs.
struct int_aes_linear_tables {
  /// @brief Where the xtime half starts in the MixColumns workspace, i +
  /// XTIME_BASE is bit i doubled
  static constexpr uint32_t XTIME_BASE = AES_STATE_BITS;
  /// @brief Terms per xtime output bit, the shifted bit plus bit 0 where the
  /// modulus folds back
  static constexpr uint32_t XTIME_TERMS = 2;
  /// @brief Terms per MixColumns output bit, 3a = 2a + a expanded
  static constexpr uint32_t MIX_COLUMNS_TERMS = 5;

  /// @brief Owner of the maps below
  radix_index_tables<uint32_t> maps;

  /// @brief ShiftRows, a permutation of the state bits. Round tables only
  radix_index_table<uint32_t> shift_rows;
  /// @brief xtime of every state byte. Round tables only
  radix_index_table<uint32_t> xtime;
  /// @brief MixColumns over [shifted | xtime of shifted], the four columns at
  /// once. Round tables only
  radix_index_table<uint32_t> mix_columns;
  /// @brief Byte major to bit major, so the S-box sees one contiguous run per
  /// bit
  radix_index_table<uint32_t> sbox_gather;
  /// @brief Back from bit major once the S-box is done
  radix_index_table<uint32_t> sbox_scatter;
  /// @brief Copies the IV to every input. Round tables only
  radix_index_table<uint32_t> iv_broadcast;
  /// @brief Bitsliced back to the block order callers expect. Round tables
  /// only
  radix_index_table<uint32_t> to_blocks;

  /// @brief Rows of sbox_gather and sbox_scatter, 8 * sbox_parallelism
  uint32_t sbox_reorder_len;

  /// @brief Whether the round tables were built (FULL_ENCRYPTION)
  bool has_round_tables;

  int_aes_linear_tables(CudaStreams streams, bool allocate_gpu_memory,
                        uint32_t num_aes_inputs, uint32_t sbox_parallelism,
                        uint64_t &size_tracker, aes_buffer_scope scope) {

    const uint32_t N = num_aes_inputs;
    this->sbox_reorder_len = AES_BITS_PER_BYTE * sbox_parallelism;
    this->has_round_tables = (scope == aes_buffer_scope::FULL_ENCRYPTION);

    auto build = [&](radix_index_table<uint32_t> &map, uint32_t num_out_bits,
                     uint32_t num_terms,
                     const std::function<uint32_t(uint32_t, uint32_t)> &src) {
      maps.create(streams, allocate_gpu_memory, size_tracker, map, num_out_bits,
                  num_terms, N, N, src);
    };

    if (has_round_tables) {
      // ShiftRows rotates row r left by r bytes
      //
      //      c=0  c=1  c=2  c=3            c=0  c=1  c=2  c=3
      // r=0 |  0 |  4 |  8 | 12 |     r=0 |  0 |  4 |  8 | 12 |
      // r=1 |  1 |  5 |  9 | 13 |  -> r=1 |  5 |  9 | 13 |  1 |
      // r=2 |  2 |  6 | 10 | 14 |     r=2 | 10 | 14 |  2 |  6 |
      // r=3 |  3 |  7 | 11 | 15 |     r=3 | 15 |  3 |  7 | 11 |
      //
      // Reading the right side column major gives the table below
      //
      build(shift_rows, AES_STATE_BITS, 1, [](uint32_t bit, uint32_t) {
        constexpr uint32_t shift_rows_map[AES_STATE_BYTES] = {
            0, 5, 10, 15, 4, 9, 14, 3, 8, 13, 2, 7, 12, 1, 6, 11};
        return shift_rows_map[bit / AES_BITS_PER_BYTE] * AES_BITS_PER_BYTE +
               bit % AES_BITS_PER_BYTE;
      });

      // xtime multiplies by x in GF(2^8). Bits are MSB first and the modulus
      // x^8 + x^4 + x^3 + x + 1 folds bit 0 back onto j = 3, 4, 6, 7
      //
      //   out[j] = a[j + 1]     j < 7
      //   out[j] += a[0]        j = 3, 4, 6, 7
      //
      build(xtime, AES_STATE_BITS, XTIME_TERMS,
            [](uint32_t bit, uint32_t term) {
              uint32_t j = bit % AES_BITS_PER_BYTE, base = bit - j;
              if (term == 0)
                return (j == AES_BITS_PER_BYTE - 1) ? base : base + j + 1;
              const bool reduced = (j == 3 || j == 4 || j == 6);
              return reduced ? base : RADIX_INDEX_NO_TERM;
            });

      // MixColumns multiplies each column by a fixed matrix over GF(2^8)
      //
      //   | b0 |   | 2 3 1 1 |   | a0 |
      //   | b1 | = | 1 2 3 1 | * | a1 |
      //   | b2 |   | 1 1 2 3 |   | a2 |
      //   | b3 |   | 3 1 1 2 |   | a3 |
      //
      // With 3a = 2a + a that's 5 terms per output. The workspace holds
      // [shifted | xtime of it], so a doubled term is just index + XTIME_BASE
      build(mix_columns, AES_STATE_BITS, MIX_COLUMNS_TERMS,
            [](uint32_t bit, uint32_t term) {
              uint32_t byte = bit / AES_BITS_PER_BYTE;
              uint32_t t = bit % AES_BITS_PER_BYTE;
              uint32_t c = byte & ~3u, b = byte & 3u;
              auto orig = [c, t](uint32_t i) {
                return (c + i) * AES_BITS_PER_BYTE + t;
              };
              auto mul2 = [&orig](uint32_t i) { return XTIME_BASE + orig(i); };
              const uint32_t rows[4][MIX_COLUMNS_TERMS] = {
   
```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/integer/compression/compression_utilities.h`
```
#ifndef CUDA_INTEGER_COMPRESSION_UTILITIES_H
#define CUDA_INTEGER_COMPRESSION_UTILITIES_H

#include "../integer_utilities.h"

template <typename Torus> struct int_compression {
  int_radix_params compression_params;
  // Compression
  int8_t *fp_ks_buffer;
  /// @brief Input LWEs multiplied by the message modulus, only for 64-bit.
  Torus *tmp_lwe = nullptr;
  Torus *tmp_glwe_array_out;
  bool gpu_memory_allocated;
  uint32_t num_lwes_stored_per_glwe;
  uint32_t max_num_glwes;

  // num_radix_blocks: total number of LWE ciphertexts (radix blocks) to
  // compress num_lwes_stored_per_glwe: max LWEs packed per GLWE (<=
  // polynomial_size), defined by the chosen parameter set
  int_compression(CudaStreams streams, int_radix_params compression_params,
                  uint32_t num_radix_blocks, uint32_t num_lwes_stored_per_glwe,
                  bool allocate_gpu_memory, uint64_t &size_tracker) {
    gpu_memory_allocated = allocate_gpu_memory;
    this->compression_params = compression_params;
    this->num_lwes_stored_per_glwe = num_lwes_stored_per_glwe;

    uint64_t glwe_accumulator_size = (compression_params.glwe_dimension + 1) *
                                     compression_params.polynomial_size;

    // Calculate the actual number of GLWEs needed based on total radix blocks.
    // This ensures we allocate enough memory when num_radix_blocks >
    // num_lwes_stored_per_glwe.
    max_num_glwes = CEIL_DIV(num_radix_blocks, num_lwes_stored_per_glwe);

    if constexpr (std::is_same_v<Torus, uint64_t>) {
      tmp_lwe = static_cast<Torus *>(cuda_malloc_with_size_tracking_async(
          safe_mul_sizeof<Torus>(
              (size_t)num_radix_blocks,
              (size_t)(compression_params.small_lwe_dimension + 1)),
          streams.stream(0), streams.gpu_index(0), size_tracker,
          allocate_gpu_memory));
    }
    tmp_glwe_array_out =
        static_cast<Torus *>(cuda_malloc_with_size_tracking_async(
            safe_mul_sizeof<Torus>((size_t)max_num_glwes,
                                   glwe_accumulator_size),
            streams.stream(0), streams.gpu_index(0), size_tracker,
            allocate_gpu_memory));

    size_tracker += scratch_packing_keyswitch_lwe_list_to_glwe<Torus>(
        streams.stream(0), streams.gpu_index(0), &fp_ks_buffer,
        compression_params.small_lwe_dimension,
        compression_params.glwe_dimension, compression_params.polynomial_size,
        num_radix_blocks, allocate_gpu_memory);
  }
  void release(CudaStreams streams) {
    if (tmp_lwe != nullptr) {
      cuda_drop_with_size_tracking_async(tmp_lwe, streams.stream(0),
                                         streams.gpu_index(0),
                                         gpu_memory_allocated);
      tmp_lwe = nullptr;
    }

    cuda_drop_with_size_tracking_async(tmp_glwe_array_out, streams.stream(0),
                                       streams.gpu_index(0),
                                       gpu_memory_allocated);
    tmp_glwe_array_out = nullptr;

    if constexpr (sizeof(Torus) == 8)
      cleanup_cuda_packing_keyswitch_lwe_list_to_glwe_64(
          streams.stream(0), streams.gpu_index(0), &fp_ks_buffer,
          gpu_memory_allocated);
    else
      cleanup_cuda_packing_keyswitch_lwe_list_to_glwe_128(
          streams.stream(0), streams.gpu_index(0), &fp_ks_buffer,
          gpu_memory_allocated);
    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

template <typename Torus> struct int_decompression {
  int_radix_params encryption_params;
  int_radix_params compression_params;
  uint32_t num_blocks_to_decompress;

  Torus *tmp_extracted_glwe;
  Torus *tmp_extracted_lwe;
  uint32_t *tmp_indexes_array;

  int_radix_lut<Torus> *decompression_rescale_lut;
  bool gpu_memory_allocated;

  int_decompression(CudaStreams streams, int_radix_params encryption_params,
                    int_radix_params compression_params,
                    uint32_t num_blocks_to_decompress, bool allocate_gpu_memory,
                    uint64_t &size_tracker) {
    gpu_memory_allocated = allocate_gpu_memory;
    this->encryption_params = encryption_params;
    this->compression_params = compression_params;
    this->num_blocks_to_decompress = num_blocks_to_decompress;

    uint64_t glwe_accumulator_size = (compression_params.glwe_dimension + 1) *
                                     compression_params.polynomial_size;
    uint64_t lwe_accumulator_size = (compression_params.glwe_dimension *
                                         compression_params.polynomial_size +
                                     1);

    tmp_extracted_glwe = (Torus *)cuda_malloc_with_size_tracking_async(
        safe_mul_sizeof<Torus>((size_t)num_blocks_to_decompress,
                               glwe_accumulator_size),
        streams.stream(0), streams.gpu_index(0), size_tracker,
        allocate_gpu_memory);
    tmp_indexes_array = (uint32_t *)cuda_malloc_with_size_tracking_async(
        safe_mul_sizeof<uint32_t>((size_t)num_blocks_to_decompress),
        streams.stream(0), streams.gpu_index(0), size_tracker,
        allocate_gpu_memory);
    tmp_extracted_lwe = (Torus *)cuda_malloc_with_size_tracking_async(
        safe_mul_sizeof<Torus>((size_t)num_blocks_to_decompress,
                               lwe_accumulator_size),
        streams.stream(0), streams.gpu_index(0), size_tracker,
        allocate_gpu_memory);

    // rescale is only needed on 64-bit decompression
    if constexpr (std::is_same_v<Torus, uint64_t>) {
      // Rescale is done using an identity LUT
      // Here we do not divide by message_modulus
      // Example: in the 2_2 case we are mapping a 2-bit message onto a 4-bit
      // space, we want to keep the original 2-bit value in the 4-bit space,
      // so we apply the identity and the encoding will rescale it for us.
      decompression_rescale_lut = new int_radix_lut<Torus>(
          streams, encryption_params, 1, num_blocks_to_decompress,
          allocate_gpu_memory, size_tracker);
      auto decompression_rescale_f = [](Torus x) -> Torus { return x; };

      auto effective_compression_message_modulus =
          encryption_params.carry_modulus;
      auto effective_compression_carry_modulus = 1;

      auto active_streams = streams.active_gpu_subset(
          num_blocks_to_decompress,
          decompression_rescale_lut->params.pbs_type());
      decompression_rescale_lut->generate_and_broadcast_lut_with_encoding(
          active_streams, {0}, {decompression_rescale_f},
          effective_compression_message_modulus,
          effective_compression_carry_modulus,
          encryption_params.message_modulus, encryption_params.carry_modulus);
    }
  }
  void release(CudaStreams streams) {
    cuda_drop_with_size_tracking_async(tmp_extracted_glwe, streams.stream(0),
                                       streams.gpu_index(0),
                                       gpu_memory_allocated);

    tmp_extracted_glwe = nullptr;
    cuda_drop_with_size_tracking_async(tmp_extracted_lwe, streams.stream(0),
                                       streams.gpu_index(0),
                                       gpu_memory_allocated);
    tmp_extracted_lwe = nullptr;
    cuda_drop_with_size_tracking_async(tmp_indexes_array, streams.stream(0),
                                       streams.gpu_index(0),
                                       gpu_memory_allocated);
    tmp_indexes_array = nullptr;

    if constexpr (std::is_same_v<Torus, uint64_t>) {
      decompression_rescale_lut->release(streams);
      delete decompression_rescale_lut;
      decompression_rescale_lut = nullptr;
    }
    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};
#endif

```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/integer/integer_utilities.h`
```
#ifndef CUDA_INTEGER_UTILITIES_H
#define CUDA_INTEGER_UTILITIES_H

#include "integer.h"
#include "integer/radix_ciphertext.cuh"
#include "integer/radix_ciphertext.h"
#include "keyswitch/keyswitch.h"
#include "pbs/pbs_utilities.h"
#ifdef TFHE_CUDA_EXPERIMENTAL_PBS
#include "pbs/pbs_multibit_utilities.h"
#endif
#include "pbs/programmable_bootstrap.cuh"
#include "utils/helper_multi_gpu.cuh"
#include <algorithm>
#include <cmath>
#include <functional>
#include <optional>
#include <type_traits>

#include <stdio.h>

#include "checked_arithmetic.h"
#include "crypto/keyswitch.cuh"

/// Constant to indicate that all blocks should use LUT index 0
/// (no custom index generation needed).
/// Use this as the index_generator argument to generate_and_broadcast_lut
/// when all blocks should use the same LUT.
constexpr std::nullptr_t LUT_0_FOR_ALL_BLOCKS = nullptr;

/// @brief Computes the survivor count after one reserve-tail-and-absorb PBS
/// round of the kv_store one-hot sum (host_binary_tree_fold_sum).
///
/// Shared by scratch allocation and the host loop so the two cannot drift.
///
/// max_noise M = (message_modulus*carry_modulus-1)/(message_modulus-1) is the
/// max factor of degree-1 inputs summable before a PBS. Each fold level doubles
/// noise, so plain folding allows only L = floor(log2(M)) levels (factor
/// 2^L<M). Reserving a tail of floor(R/M)*(M-2^L) entries at noise 1 and
/// absorbing them one-per-survivor after the L levels lifts each survivor from
/// 2^L to M, reaching the full factor-M reduction. The survivor count equals
/// the front survivors after L levels (absorb does not change their count).
/// When R<M the reservation is skipped and folding stops at one entry.
///
/// @param num_entries      Number of one-hot entries entering this round
inline uint32_t kv_sum_pbs_round_survivors(uint32_t num_entries,
                                           uint32_t message_modulus,
                                           uint32_t carry_modulus) {
  if (num_entries <= 1)
    return num_entries;

  uint32_t max_noise =
      (message_modulus * carry_modulus - 1) / (message_modulus - 1);
  uint32_t fold_levels = log2_int(max_noise);

  uint32_t group_size = num_entries / max_noise;
  uint32_t reserved_tail = group_size * (max_noise - (1u << fold_levels));
  uint32_t remaining = num_entries - reserved_tail;

  for (uint32_t level = 0; level < fold_levels && remaining > 1; level++) {
    uint32_t half = remaining / 2;
    remaining = remaining - half;
  }
  return remaining;
}

/// Generate LUT indexes with a generator, validate them, and copy to any GPU
/// buffer.
///
/// @tparam Torus          Integer type for indexes
/// @tparam IndexGenerator Callable with signature: void(Torus* indexes,
/// uint32_t count)
/// @param streams              CUDA streams for async operations
/// @param generator            Function/lambda that fills the index buffer
/// @param d_lut_indexes        Destination GPU buffer for indexes
/// @param num_indexes          Number of indexes to generate
/// @param num_luts             Number of LUTs (for validation)
/// @param h_buffer             CPU buffer to use for staging. The caller that
/// created this buffer must sync before freeing)
template <typename Torus, typename IndexGenerator>
void generate_lut_indexes(CudaStreams streams, IndexGenerator generator,
                          Torus *d_lut_indexes, uint32_t num_indexes,
                          uint32_t num_luts, Torus *h_buffer,
                          bool gpu_memory_allocated) {
  GPU_ASSERT(h_buffer != nullptr, "h_buffer must be provided");

  // Initialize with sentinel value to detect uninitialized entries
  constexpr Torus sentinel = std::numeric_limits<Torus>::max();
  for (uint32_t i = 0; i < num_indexes; i++) {
    h_buffer[i] = sentinel;
  }

  generator(h_buffer, num_indexes);

  // Validate all indexes were initialized and are within bounds
  for (uint32_t i = 0; i < num_indexes; i++) {
    GPU_ASSERT(h_buffer[i] != sentinel,
               "LUT index not initialized: h_buffer[%u] was not set by "
               "generator",
               i);
    GPU_ASSERT(h_buffer[i] < num_luts,
               "LUT index out of bounds: h_buffer[%u] = %llu >= num_luts (%u)",
               i, (unsigned long long)h_buffer[i], num_luts);
  }

  cuda_memcpy_with_size_tracking_async_to_gpu(
      d_lut_indexes, h_buffer, safe_mul_sizeof<Torus>(num_indexes),
      streams.stream(0), streams.gpu_index(0), gpu_memory_allocated);
}

class NoiseLevel {
public:
  // Constants equivalent to the Rust code
  static const uint64_t NOMINAL = 1;
  static const uint64_t ZERO = 0;
  static const uint64_t UNKNOWN = std::numeric_limits<uint64_t>::max();
};

#if defined(DEBUG) || defined(DEBUG_FAKE_MULTI_GPU)
#define CHECK_NOISE_LEVEL(noise_level_expr, msg_mod, carry_mod)                \
  do {                                                                         \
    if ((msg_mod) == 2 && (carry_mod) == 2) {                                  \
      constexpr int max_noise_level = 3;                                       \
      if ((noise_level_expr) > max_noise_level)                                \
        PANIC("Cuda error: noise exceeds maximum authorized value for 1_1 "    \
              "parameters");                                                   \
    } else if ((msg_mod) == 2 && (carry_mod) == 1) {                           \
      /* Kreyvium Z_4 bit-extraction parameter set */                          \
      constexpr int max_noise_level = 14;                                      \
      const uint64_t nl = (noise_level_expr);                                  \
      if (nl > max_noise_level)                                                \
        PANIC("Cuda error: noise %lu exceeds maximum authorized value 14 "     \
              "for 2_1 parameters",                                            \
              (unsigned long)nl);                                              \
    } else if ((msg_mod) == 4 && (carry_mod) == 4) {                           \
      constexpr int max_noise_level = 5;                                       \
      if ((noise_level_expr) > max_noise_level)                                \
        PANIC(                                                                 \
            "Cuda error: noise %lu exceeds maximum authorized value 5 for 2_2" \
            " parameters",                                                     \
            (unsigned long)(noise_level_expr));                                \
    } else if ((msg_mod) == 8 && (carry_mod) == 8) {                           \
      constexpr int max_noise_level = 9;                                       \
      if ((noise_level_expr) > max_noise_level)                                \
        PANIC("Cuda error: noise exceeds maximum authorized value for 3_3 "    \
              "parameters");                                                   \
    } else if ((msg_mod) == 0 && (carry_mod) == 0) {                           \
      break;                                                                   \
    } else if ((msg_mod) == 4 && (carry_mod) == 32) {                          \
      break;                                                                   \
    } else {                                                                   \
      PANIC("Invalid message modulus or carry modulus")                        \
    }                                                                          \
  } while (0)
#else
#define CHECK_NOISE_LEVEL(noise_level_expr, message_modulus, carry_modulus)    \
  do {                                                                         \
  } while (0)
#endif

/*
 *  generate bivariate accumulator (lut) for device pointer
 *    stream - cuda stream
 *    acc_bivariate - device pointer for bivariate accumulator
 *    ...
 *    f - wrapping function with two Torus inputs
 */
template <typename Torus>
void generate_device_accumulator_bivariate(
    cudaStream_t stream, uint32_t gpu_index, Torus *acc_bivariate,
    uint64_t *degree, uint64_t *max_degree, uint32_t glwe_dimension,
    uint32_t polynomial_size, uint32_t message_modulus, uint32_t carry_modulus,
    std::function<Torus(Torus, Torus)> f, bool gpu_memory_allocated);

template <typename Torus>
void generate_device_accumulator_bivariate_with_factor(
    cudaStream_t stream, uint32_t gpu_index, Torus *acc_bivariate,
    uint64_t *degree, uint64_t *max_degree, uint32_t glwe_dimension,
    uint32_t polynomial_size, uint32_t message_modulus, uint32_t carry_modulus,
    std::function<Torus(Torus, Torus)> f, int factor,
    bool gpu_memory_allocated);

template <typename Torus>
void generate_device_accumulator_with_encoding(
    cudaStream_t stream, uint32_t gpu_index, Torus *acc, uint64_t *degree,
    uint64_t *max_degree, uint32_t glwe_dimension, uint32_t polynomial_size,
    uint32_t input_message_modulus, uint32_t input_carry_modulus,
    uint32_t output_message_modulus, uint32_t output_carry_modulus,
    std::function<Torus(Torus)> f, bool gpu_memory_allocated);

template <typename Torus>
void generate_device_accumulator_no_encoding(
    cudaStream_t stream, uint32_t gpu_index, Torus *acc, uint64_t *degree,
    uint32_t message_modulus, uint32_t carry_modulus, uint32_t glwe_dimension,
    uint32_t polynomial_size, std::function<Torus(Torus)> f,
    bool gpu_memory_allocated);

/*
 *  generate univariate accumulator (lut) for device pointer
 *    stream - cuda stream
 *    acc - device pointer for univariate accumulator
 *    ...
 *    f - evaluating function with one Torus input
 */
template <typename Torus>
void generate_device_accumulator(
    cudaStream_t stream, uint32_t gpu_index, Torus *acc, uint64_t *degree,
    uint64_t *max_degree, uint32_t glwe_dimension, uint32_t polynomial_size,
    uint32_t message_modulus, uint32_t carry_modulus,
    std::function<Torus(Torus)> f, bool gpu_memory_allocated);

template <typename Torus>
void g
```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/integer/kv_store/kv_store_utilities.h`
```
#ifndef CUDA_INTEGER_KV_STORE_UTILITIES_H
#define CUDA_INTEGER_KV_STORE_UTILITIES_H

#include "../comparison.h"
#include "../vector_find.h"
#include "integer/cmux.cuh"
#include "integer/radix_ciphertext.cuh"

/// Entry-count threshold for the equality-selector algorithm
constexpr uint32_t KV_STORE_EQ_SELECTORS_SMALL_MAP_MAX_ENTRIES = 256;

/// @brief GPU scratch buffer for the few-entries equality-selector algorithm.
///
/// Given one encrypted radix key and num_possible_values block-decomposed
/// clear keys, computes one encrypted boolean per clear key via a grid PBS
/// followed by a batched tree AND-reduction.
///
/// @tparam Torus  Unsigned integer type representing a ciphertext torus element
template <typename Torus> struct int_kv_store_eq_selectors_small_map_buffer {
  int_radix_params params;
  bool allocate_gpu_memory;
  /// PBS LUT stride in torus elements, derived from ciphertext modulus
  uint32_t lut_stride;

  /// Number of cleartext key candidates (entries in the map)
  uint32_t num_possible_values;

  // Grid PBS
  /// Per-digit equality LUTs (one per message_modulus value)
  int_radix_lut<Torus> *comparison_luts;
  /// Grid PBS output: message_modulus x num_blocks equality indicators
  CudaRadixCiphertextFFI tmp_many_luts_output;

  /// Gathered per-candidate comparison blocks
  CudaRadixCiphertextFFI tmp_batched_comparisons;
  /// Device gather-index buffer for align_with_indexes
  Torus *d_map;
  /// Host gather-index buffer, copied to d_map before each use
  Torus *h_map;

  // Tree reduction
  /// Accumulator for tree-level block sums (null for single-block keys)
  CudaRadixCiphertextFFI *tree_accumulator;
  /// PBS output at each tree level (null for single-block keys)
  CudaRadixCiphertextFFI *tree_pbs_output;
  /// LUTs for the is-max-value check at each tree level
  int_radix_lut<Torus> *is_max_value_lut;
  /// Maximum sum before a PBS round: (msg*carry - 1) / (msg - 1)
  uint32_t max_value;
  /// Number of chunks per entry at the first tree level
  uint32_t max_chunks;

  // Per-level precomputed LUT-index buffers for the tree reduction.
  /// Depth of the AND-reduction tree (0 for single-block keys)
  uint32_t num_tree_levels;
  /// Device LUT-index arrays, one per tree level
  Torus **d_level_lut_indexes;

  /// @brief Allocates GPU buffers for the small-map equality-selector
  /// algorithm.
  ///
  /// @param num_possible_values  Number of cleartext key candidates
  /// @param num_blocks           Number of radix blocks per key
  int_kv_store_eq_selectors_small_map_buffer(CudaStreams streams,
                                             int_radix_params params,
                                             uint32_t num_possible_values,
                                             uint32_t num_blocks,
                                             bool allocate_gpu_memory,
                                             uint64_t &size_tracker) {
    this->params = params;
    this->allocate_gpu_memory = allocate_gpu_memory;
    this->num_possible_values = num_possible_values;

    uint32_t ciphertext_modulus = params.message_modulus * params.carry_modulus;
    uint32_t box_size = params.polynomial_size / ciphertext_modulus;
    lut_stride = (ciphertext_modulus / params.message_modulus) * box_size;

    // Grid PBS LUTs: one per possible block value
    this->comparison_luts = new int_radix_lut<Torus>(
        streams, params, 1, num_blocks, params.message_modulus,
        allocate_gpu_memory, size_tracker);

    std::vector<std::function<Torus(Torus)>> fs;
    fs.reserve(params.message_modulus);
    for (uint32_t i = 0; i < params.message_modulus; i++) {
      fs.push_back([i](Torus x) -> Torus { return (x == i); });
    }

    this->comparison_luts->generate_and_broadcast_many_lut(
        streams.active_gpu_subset(num_blocks, params.pbs_type()), {0}, {fs},
        LUT_0_FOR_ALL_BLOCKS);
    fs.clear();

    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), &this->tmp_many_luts_output,
        params.message_modulus * num_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);

    // Gather buffer: row-major layout [entry_0_blk_0, entry_0_blk_1, ...]
    uint64_t total_blocks64 = (uint64_t)num_possible_values * num_blocks;
    GPU_ASSERT(total_blocks64 <= UINT32_MAX,
               "num_possible_values * num_blocks must fit in uint32_t");
    uint32_t total_blocks = (uint32_t)total_blocks64;

    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), &this->tmp_batched_comparisons,
        total_blocks, params.big_lwe_dimension, size_tracker,
        allocate_gpu_memory);

    this->h_map = new Torus[total_blocks];
    this->d_map = (Torus *)cuda_malloc_with_size_tracking_async(
        safe_mul_sizeof<Torus>(total_blocks), streams.stream(0),
        streams.gpu_index(0), size_tracker, allocate_gpu_memory);

    // Tree reduction
    uint32_t total_modulus = params.message_modulus * params.carry_modulus;
    this->max_value = (total_modulus - 1) / (params.message_modulus - 1);
    this->max_chunks =
        (num_blocks > 1) ? CEIL_DIV(num_blocks, this->max_value) : 1;

    // A single-block key needs no AND-reduction: each candidate's one
    // comparison block already is its selector. Leave the tree resources null
    // and skip their allocation.
    if (num_blocks == 1) {
      this->tree_accumulator = nullptr;
      this->tree_pbs_output = nullptr;
      this->is_max_value_lut = nullptr;
      this->num_tree_levels = 0;
      this->d_level_lut_indexes = nullptr;
    } else {
      uint32_t acc_blocks = num_possible_values * this->max_chunks;
      uint32_t max_value = this->max_value;

      this->tree_accumulator = new CudaRadixCiphertextFFI;
      create_zero_radix_ciphertext_async<Torus>(
          streams.stream(0), streams.gpu_index(0), this->tree_accumulator,
          acc_blocks, params.big_lwe_dimension, size_tracker,
          allocate_gpu_memory);

      this->tree_pbs_output = new CudaRadixCiphertextFFI;
      create_zero_radix_ciphertext_async<Torus>(
          streams.stream(0), streams.gpu_index(0), this->tree_pbs_output,
          acc_blocks, params.big_lwe_dimension, size_tracker,
          allocate_gpu_memory);

      std::vector<uint32_t> level_num_chunks;
      std::vector<uint32_t> level_last_chunk_length;
      {
        uint32_t blocks_per_entry = num_blocks;
        while (blocks_per_entry > 1) {
          uint32_t num_chunks = CEIL_DIV(blocks_per_entry, max_value);
          uint32_t last_chunk_length =
              blocks_per_entry - (num_chunks - 1) * max_value;
          level_num_chunks.push_back(num_chunks);
          level_last_chunk_length.push_back(last_chunk_length);
          blocks_per_entry = num_chunks;
        }
      }
      this->num_tree_levels = static_cast<uint32_t>(level_num_chunks.size());

      uint32_t num_luts = 1 + this->num_tree_levels;
      this->is_max_value_lut =
          new int_radix_lut<Torus>(streams, params, num_luts, acc_blocks,
                                   allocate_gpu_memory, size_tracker);

      std::vector<uint32_t> lut_ids;
      std::vector<std::function<Torus(Torus)>> lut_fns;
      lut_ids.reserve(num_luts);
      lut_fns.reserve(num_luts);
      lut_ids.push_back(0);
      lut_fns.push_back(
          [max_value](Torus x) -> Torus { return x == max_value; });
      for (uint32_t L = 0; L < this->num_tree_levels; L++) {
        uint32_t lcl = level_last_chunk_length[L];
        lut_ids.push_back(L + 1);
        lut_fns.push_back([lcl](Torus x) -> Torus { return x == lcl; });
      }

      auto lut_active =
          streams.active_gpu_subset(acc_blocks, params.pbs_type());
      this->is_max_value_lut->generate_and_broadcast_lut(
          lut_active, lut_ids, lut_fns, LUT_0_FOR_ALL_BLOCKS);

      // Precompute one device LUT-index buffer per level. The last chunk of
      // each entry uses the level-specific slot when its length differs from
      // max_value; all other blocks use slot 0.
      this->d_level_lut_indexes = new Torus *[this->num_tree_levels];
      Torus *h_level_indexes = new Torus[acc_blocks];
      for (uint32_t L = 0; L < this->num_tree_levels; L++) {
        uint32_t num_chunks = level_num_chunks[L];
        uint32_t total_chunks = num_possible_values * num_chunks;
        bool special = (level_last_chunk_length[L] != max_value);
        for (uint32_t idx = 0; idx < acc_blocks; idx++) {
          if (special && idx < total_chunks &&
              (idx % num_chunks) == num_chunks - 1) {
            h_level_indexes[idx] = static_cast<Torus>(L + 1);
          } else {
            h_level_indexes[idx] = 0;
          }
        }
        this->d_level_lut_indexes[L] =
            (Torus *)cuda_malloc_with_size_tracking_async(
                safe_mul_sizeof<Torus>(acc_blocks), streams.stream(0),
                streams.gpu_index(0), size_tracker, allocate_gpu_memory);
        if (allocate_gpu_memory) {
          cuda_memcpy_async_to_gpu(this->d_level_lut_indexes[L],
                                   h_level_indexes,
                                   safe_mul_sizeof<Torus>(acc_blocks),
                                   streams.stream(0), streams.gpu_index(0));
        }
      }
      cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
      delete[] h_level_indexes;
    }
  }

  void release(CudaStreams streams) {
    this->comparison_luts->release(streams);
    delete this->comparison_luts;

    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   &this->tmp_many_luts_output,
                                   this->allocate_gpu_memory);

    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   &this->tmp_batched_comparisons,
                                   this->allocate_gpu_memory);

    if (this->tree_accumulator != nullptr) {
      release_radix_ciphertext
```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/integer/rerand_utilities.h`
```
#pragma once

#include "checked_arithmetic.h"
#include "integer_utilities.h"
#include "keyswitch/ks_enums.h"
#include "rerand.h"
#include "zk/expand.cuh"
#include "zk/zk_utilities.h"

template <typename Torus> struct int_rerand_mem {
  // Parameters of the re-randomization keyswitch: big_lwe_dimension is the
  // dimension of the encryptions of zero, small_lwe_dimension the one of the
  // ciphertexts in RERAND_WITH_KS mode
  int_radix_params params;

  Torus *tmp_expanded_zero_lwes = nullptr;
  Torus *tmp_ksed_expanded_zero_lwes = nullptr;
  Torus *lwe_trivial_indexes = nullptr;
  uint32_t num_lwes;
  RERAND_MODE rerand_mode;

  bool gpu_memory_allocated;

  expand_job<Torus> *d_expand_jobs = nullptr;
  expand_job<Torus> *h_expand_jobs = nullptr;

  /// @brief Identity LUT that bootstraps the re-randomized ciphertexts with
  /// the compute keys, without changing the values they encrypt
  int_radix_lut<Torus> *identity_lut = nullptr;

  int_rerand_mem(CudaStreams streams, int_radix_params compute_params,
                 int_radix_params params, const uint32_t num_lwes,
                 const RERAND_MODE rerand_mode, const bool allocate_gpu_memory,
                 uint64_t &size_tracker)
      : params(params), num_lwes(num_lwes), rerand_mode(rerand_mode),
        gpu_memory_allocated(allocate_gpu_memory) {

    tmp_expanded_zero_lwes =
        static_cast<Torus *>(cuda_malloc_with_size_tracking_async(
            safe_mul_sizeof<Torus>(num_lwes, params.big_lwe_dimension + 1),
            streams.stream(0), streams.gpu_index(0), size_tracker,
            allocate_gpu_memory));

    d_expand_jobs =
        static_cast<expand_job<Torus> *>(cuda_malloc_with_size_tracking_async(
            safe_mul_sizeof<expand_job<Torus>>(num_lwes), streams.stream(0),
            streams.gpu_index(0), size_tracker, allocate_gpu_memory));

    h_expand_jobs = static_cast<expand_job<Torus> *>(
        malloc(safe_mul_sizeof<expand_job<Torus>>(num_lwes)));
    PANIC_IF_FALSE(h_expand_jobs != nullptr,
                   "host allocation failed for h_expand_jobs");

    identity_lut =
        new int_radix_lut<Torus>(streams, compute_params, 1, num_lwes,
                                 allocate_gpu_memory, size_tracker);
    auto identity_f = [](Torus x) -> Torus { return x; };
    identity_lut->generate_and_broadcast_lut(
        streams.active_gpu_subset(num_lwes, compute_params.pbs_type()), {0},
        {identity_f}, LUT_0_FOR_ALL_BLOCKS);

    if (rerand_mode == RERAND_MODE::RERAND_WITH_KS) {
      tmp_ksed_expanded_zero_lwes =
          static_cast<Torus *>(cuda_malloc_with_size_tracking_async(
              safe_mul_sizeof<Torus>(num_lwes, params.small_lwe_dimension + 1),
              streams.stream(0), streams.gpu_index(0), size_tracker,
              allocate_gpu_memory));

      auto h_lwe_trivial_indexes =
          static_cast<Torus *>(malloc(safe_mul_sizeof<Torus>(num_lwes)));
      PANIC_IF_FALSE(h_lwe_trivial_indexes != nullptr,
                     "host allocation failed for h_lwe_trivial_indexes");
      for (uint32_t i = 0; i < num_lwes; ++i) {
        h_lwe_trivial_indexes[i] = i;
      }
      lwe_trivial_indexes =
          static_cast<Torus *>(cuda_malloc_with_size_tracking_async(
              safe_mul_sizeof<Torus>(num_lwes), streams.stream(0),
              streams.gpu_index(0), size_tracker, allocate_gpu_memory));
      cuda_memcpy_with_size_tracking_async_to_gpu(
          lwe_trivial_indexes, h_lwe_trivial_indexes,
          safe_mul_sizeof<Torus>(num_lwes), streams.stream(0),
          streams.gpu_index(0), allocate_gpu_memory);
      cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
      free(h_lwe_trivial_indexes);
    } else {
      cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
    }
  }

  void release(CudaStreams streams) {
    cuda_drop_with_size_tracking_async(tmp_expanded_zero_lwes,
                                       streams.stream(0), streams.gpu_index(0),
                                       gpu_memory_allocated);
    tmp_expanded_zero_lwes = nullptr;
    cuda_drop_with_size_tracking_async(d_expand_jobs, streams.stream(0),
                                       streams.gpu_index(0),
                                       gpu_memory_allocated);
    d_expand_jobs = nullptr;

    identity_lut->release(streams);
    delete identity_lut;
    identity_lut = nullptr;

    if (rerand_mode == RERAND_MODE::RERAND_WITH_KS) {
      cuda_drop_with_size_tracking_async(
          tmp_ksed_expanded_zero_lwes, streams.stream(0), streams.gpu_index(0),
          gpu_memory_allocated);
      tmp_ksed_expanded_zero_lwes = nullptr;
      cuda_drop_with_size_tracking_async(lwe_trivial_indexes, streams.stream(0),
                                         streams.gpu_index(0),
                                         gpu_memory_allocated);
      lwe_trivial_indexes = nullptr;
    }

    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
    free(h_expand_jobs);
    h_expand_jobs = nullptr;
  }
};

```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/integer/shuffle_utilities.h`
```
#pragma once
#include "checked_arithmetic.h"
#include "comparison.h"
#include "integer_utilities.h"
#include "oprf.h"

/// @brief Forward declaration of the re-randomization scratch buffer.
template <typename Torus> struct int_rerand_mem;

/**
 * @brief Scratch buffer for batched encrypted key comparisons. Holds
 * contiguous lhs/rhs key blocks for all pairs, intermediate packing and
 * tree-reduction buffers, and the precomputed LUTs needed by
 * bitonic_sort_compare_phase_batched.
 */
template <typename Torus> struct int_batched_compare_buffer {
  int_radix_params params;
  /// @brief Number of radix blocks per key; must be >= 3.
  uint32_t key_num_blocks;
  /// @brief Number of packed blocks per key after pair-packing:
  /// ceil(key_num_blocks/2).
  uint32_t packed_per_pair;
  bool gpu_memory_allocated;

  /// @brief Contiguous buffer of all K lhs keys (keys[i], the lower-index
  /// element
  ///        of each pair): K * key_num_blocks blocks.
  CudaRadixCiphertextFFI *lhs_data;
  /// @brief Contiguous buffer of all K rhs keys (keys[i ^
  /// bitonic_subsequence_stride],
  ///        the higher-index element of each pair): K * key_num_blocks blocks.
  CudaRadixCiphertextFFI *rhs_data;

  /// @brief Temporary buffer for pair-packed lhs and rhs blocks: 2 * K *
  /// packed_per_pair blocks.
  CudaRadixCiphertextFFI *tmp_packed;
  /// @brief Per-block comparison verdicts after is_non_zero PBS: K *
  /// packed_per_pair blocks.
  CudaRadixCiphertextFFI *comparisons;
  /// @brief Tree reduction working buffer, current level.
  CudaRadixCiphertextFFI *tree_x;
  /// @brief Tree reduction working buffer, next level.
  CudaRadixCiphertextFFI *tree_y;
  /// @brief Final EQ or IS_SUPERIOR verdict per pair: K blocks.
  CudaRadixCiphertextFFI *comparison_results;

  /// @brief Identity LUT used to refresh noise on packed blocks before
  /// subtraction.
  int_radix_lut<Torus> *identity_lut;
  /// @brief Univariate LUT mapping any non-zero value to 1, zero to 0.
  int_radix_lut<Torus> *is_non_zero_lut;
  /// @brief Bivariate LUT implementing block_selector for inner tree levels:
  ///        returns IS_SUPERIOR if either packed verdict is not EQ.
  int_radix_lut<Torus> *is_any_not_equal_lut;
  /// @brief Univariate variant of is_any_not_equal_lut operating on a
  /// pre-packed
  ///        value; used at the final tree step to save one PBS.
  int_radix_lut<Torus> *is_any_not_equal_packed_lut;

  int_batched_compare_buffer(CudaStreams streams, int_radix_params params,
                             uint32_t max_num_pairs, uint32_t key_num_blocks,
                             bool allocate_gpu_memory, uint64_t &size_tracker) {
    this->params = params;
    this->key_num_blocks = key_num_blocks;
    this->gpu_memory_allocated = allocate_gpu_memory;

    if (params.carry_modulus < params.message_modulus || key_num_blocks < 3 ||
        max_num_pairs == 0)
      PANIC("Cuda error: int_batched_compare_buffer invariant violated "
            "(carry >= message, key_num_blocks >= 3, max_num_pairs > 0)");

    uint32_t M = (key_num_blocks + 1u) / 2u;
    this->packed_per_pair = M;
    uint32_t K = max_num_pairs;
    uint32_t tree_first_blocks = K * ((M + 1u) / 2u);

    lhs_data = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), lhs_data, K * key_num_blocks,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
    rhs_data = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), rhs_data, K * key_num_blocks,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);

    tmp_packed = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), tmp_packed, 2 * K * M,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);

    comparisons = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), comparisons, K * M,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
    tree_x = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), tree_x, K * M,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
    tree_y = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), tree_y, K * M,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
    comparison_results = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), comparison_results, K,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);

    uint32_t total_modulus = params.message_modulus * params.carry_modulus;
    auto identity_f = [](Torus x) -> Torus { return x; };
    auto is_non_zero_f = [total_modulus](Torus x) -> Torus {
      return (x % total_modulus) != 0;
    };
    auto num_bits_in_message =
        static_cast<Torus>(log2_int(params.message_modulus));
    auto msg_mod = static_cast<Torus>(params.message_modulus);
    auto block_selector_f = [](Torus msb, Torus lsb) -> Torus {
      return (msb == IS_EQUAL) ? lsb : msb;
    };
    auto last_leaf_f = [block_selector_f, num_bits_in_message,
                        msg_mod](Torus x) -> Torus {
      Torus msb = (x >> num_bits_in_message) & (msg_mod - 1);
      Torus lsb = x & (msg_mod - 1);
      return block_selector_f(msb, lsb);
    };

    identity_lut = new int_radix_lut<Torus>(streams, params, 1, 2 * K * M,
                                            allocate_gpu_memory, size_tracker);
    auto active_id = streams.active_gpu_subset(2 * K * M, params.pbs_type());
    identity_lut->generate_and_broadcast_lut(active_id, {0}, {identity_f},
                                             LUT_0_FOR_ALL_BLOCKS);

    is_non_zero_lut = new int_radix_lut<Torus>(
        streams, params, 1, K * M, allocate_gpu_memory, size_tracker);
    auto active_nz = streams.active_gpu_subset(K * M, params.pbs_type());
    is_non_zero_lut->generate_and_broadcast_lut(active_nz, {0}, {is_non_zero_f},
                                                LUT_0_FOR_ALL_BLOCKS);

    uint32_t tree_inner_blocks = tree_first_blocks > 0 ? tree_first_blocks : K;
    is_any_not_equal_lut =
        new int_radix_lut<Torus>(streams, params, 1, tree_inner_blocks,
                                 allocate_gpu_memory, size_tracker);
    auto active_inner =
        streams.active_gpu_subset(tree_inner_blocks, params.pbs_type());
    is_any_not_equal_lut->generate_and_broadcast_bivariate_lut(
        active_inner, {0}, {block_selector_f}, LUT_0_FOR_ALL_BLOCKS);

    is_any_not_equal_packed_lut = new int_radix_lut<Torus>(
        streams, params, 1, K, allocate_gpu_memory, size_tracker);
    auto active_last = streams.active_gpu_subset(K, params.pbs_type());
    is_any_not_equal_packed_lut->generate_and_broadcast_lut(
        active_last, {0}, {last_leaf_f}, LUT_0_FOR_ALL_BLOCKS);
  }

  void release(CudaStreams streams) {
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   lhs_data, gpu_memory_allocated);
    delete lhs_data;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   rhs_data, gpu_memory_allocated);
    delete rhs_data;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   tmp_packed, gpu_memory_allocated);
    delete tmp_packed;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   comparisons, gpu_memory_allocated);
    delete comparisons;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   tree_x, gpu_memory_allocated);
    delete tree_x;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   tree_y, gpu_memory_allocated);
    delete tree_y;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   comparison_results, gpu_memory_allocated);
    delete comparison_results;
    identity_lut->release(streams);
    delete identity_lut;
    is_non_zero_lut->release(streams);
    delete is_non_zero_lut;
    is_any_not_equal_lut->release(streams);
    delete is_any_not_equal_lut;
    is_any_not_equal_packed_lut->release(streams);
    delete is_any_not_equal_packed_lut;
    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

/**
 * @brief Scratch buffer to conditionally swap both keys and data
 * simultaneously.
 */
template <typename Torus> struct int_fused_cmux_buffer {
  int_radix_params params;
  /// @brief Number of radix blocks per key.
  uint32_t key_num_blocks;
  /// @brief Number of radix blocks per data element.
  uint32_t data_num_blocks;
  bool gpu_memory_allocated;

  /// @brief Input buffer holding both branches in layout
  ///        [ keys_is_superior | data_is_superior | keys_is_equal |
  ///        data_is_equal ].
  CudaRadixCiphertextFFI *batch_buffer_in;
  /// @brief Output buffer after the bivariate predicate PBS; same layout as
  /// batch_buffer_in.
  CudaRadixCiphertextFFI *batch_buffer_out;
  /// @brief Comparison result (EQ or IS_SUPERIOR) broadcast across all blocks
  /// of each pair.
  CudaRadixCiphertextFFI *batch_condition;

  /// @brief Bivariate LUT that zeros the losing branch per block: passes b if
  ///        cond == IS_SUPERIOR (is_superior half) or cond != IS_SUPERIOR
  ///        (is_equal half).
  int_radix_lut<Torus> *predicate_lut;
  /// @brief Univariate LUT for message extraction (x -> x % message_modulus)
  /// applied
  ///        after adding the two halves to re-bootstrap before the next
  ///        substep.
  int
```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/kreyvium/fast_kreyvium_utilities.h`
```
#ifndef FAST_KREYVIUM_UTILITIES_H
#define FAST_KREYVIUM_UTILITIES_H
#include "../integer/integer_utilities.h"

// FastKreyvium specific constants
// The batch size is set to 64 to allow efficient parallel processing of 64
// steps at once.
constexpr uint32_t FAST_KREYVIUM_BATCH_SIZE = 64;

// In each Kreyvium step there are 3 register-feedback bits to compute. The
// 1152-cycle warm-up emits no keystream, so it only needs these 3 paths:
// 1. New bit for Register A
// 2. New bit for Register B
// 3. New bit for Register C
// Unlike the standard Kreyvium loop, FastKreyvium fuses each register's
// non-linear AND into a single ZZ_4 bit-extraction PBS, so there is no longer
// a separate AND-gate count: the 3 feedback paths are the 3 PBS per warm-up
// batch.
constexpr uint32_t FAST_KREYVIUM_NUM_FEEDBACK_PATHS = 3;

// In each Kreyvium step there are 4 paths that require a bit-extraction
// to noise-cancel and extract the bit. The keystream phase uses all 4:
// 1. New bit for Register A
// 2. New bit for Register B
// 3. New bit for Register C
// 4. The Output Keystream bit
// Sizing the packed accumulator for all 4 paths covers both phases (the
// warm-up populates only the first 3).
constexpr uint32_t FAST_KREYVIUM_NUM_OUTPUT_PATHS = 4;

constexpr uint32_t FAST_KREYVIUM_REGISTER_A_BITS = 93;
constexpr uint32_t FAST_KREYVIUM_REGISTER_B_BITS = 84;
constexpr uint32_t FAST_KREYVIUM_REGISTER_C_BITS = 111;
constexpr uint32_t FAST_KREYVIUM_KEY_BITS = 128;
constexpr uint32_t FAST_KREYVIUM_IV_BITS = 128;

// Standard Kreyvium warm-up: 1152 cycles before the first keystream bit is
// emitted, processed in batches of FAST_KREYVIUM_BATCH_SIZE.
constexpr uint32_t FAST_KREYVIUM_WARMUP_CYCLES = 1152;
constexpr uint32_t FAST_KREYVIUM_WARMUP_BATCHES =
    FAST_KREYVIUM_WARMUP_CYCLES / FAST_KREYVIUM_BATCH_SIZE;

// During init, c[1..67] are set to 1 per the Kreyvium spec: 66 bits starting
// at offset 1 in the 111-bit C register.
constexpr uint32_t FAST_KREYVIUM_C_ONES_OFFSET = 1;
constexpr uint32_t FAST_KREYVIUM_C_ONES_COUNT = 66;

/// @brief LUT buffer holding the single bit-extraction accumulator used by the
/// ZZ_4 FastKreyvium loop.
///
/// The FastKreyvium algorithm represents every state bit as a ZZ_4-scaled
/// {0,1} ciphertext (body value 0 or Delta, with Delta = q/4). Each round's
/// boolean "XOR-of-many XOR (AND-of-two)" is built as a single linear
/// combination over ZZ_4 whose most significant (padding) bit equals the
/// boolean. That bit is read off with one univariate bit-extraction PBS, so a
/// single LUT replaces the old bivariate AND LUT plus the univariate flush LUT.
///
/// @tparam Torus  Unsigned integer type representing a ciphertext torus element
template <typename Torus> struct int_fast_kreyvium_lut_buffers {
  /// Univariate bit-extraction LUT shared by all 3-or-4 accumulator paths
  int_radix_lut<Torus> *bitext_lut;

  Torus delta;

  /// @brief Builds the raw bit-extraction LUT for the ZZ_4 FastKreyvium loop.
  ///
  /// @param num_inputs  Number of independent keystreams processed in parallel
  int_fast_kreyvium_lut_buffers(CudaStreams streams,
                                const int_radix_params &params,
                                bool allocate_gpu_memory, uint32_t num_inputs,
                                uint64_t &size_tracker) {

    constexpr uint32_t nbits = sizeof(Torus) * 8;
    // Delta = q / (message_modulus * carry_modulus * 2). The extra factor of 2
    // is the padding bit, so the plaintext space below the padding bit holds
    // message_modulus * carry_modulus values. For (2,1) this is Delta = q/4.
    this->delta = (static_cast<Torus>(1) << (nbits - 1)) /
                  (params.message_modulus * params.carry_modulus);

    // The bit-extraction PBS is applied once per accumulator path; the packed
    // launch covers up to FAST_KREYVIUM_NUM_OUTPUT_PATHS paths.
    uint32_t bitext_ops =
        num_inputs * FAST_KREYVIUM_BATCH_SIZE * FAST_KREYVIUM_NUM_OUTPUT_PATHS;

    this->bitext_lut = new int_radix_lut<Torus>(
        streams, params, 1, bitext_ops, allocate_gpu_memory, size_tracker);

    // Raw MSB/padding-bit test polynomial: constant term 0, all other body
    // coefficients -Delta/2. This is NOT a message-space x&1 LUT, so it is
    // generated with use_encoding=false to write the body coefficients
    // verbatim instead of going through the boxed message encoding.
    const Torus neg_half_delta = -(this->delta / 2);
    std::function<Torus(Torus)> bitext_lambda =
        [neg_half_delta](Torus i) -> Torus {
      return (i == 0) ? static_cast<Torus>(0) : neg_half_delta;
    };

    auto active_streams =
        streams.active_gpu_subset(bitext_ops, params.pbs_type());
    this->bitext_lut->generate_and_broadcast_lut(
        active_streams, {0}, {bitext_lambda}, LUT_0_FOR_ALL_BLOCKS,
        /*use_encoding=*/false);

    // The BitExt PBS always outputs a clean
    // {0,Delta} bit. Writes the true degree (1) so the accumulator's degree
    // stays accurate.
    *this->bitext_lut->get_degree(0) = 1;
  }

  void release(CudaStreams streams) {
    this->bitext_lut->release(streams);
    delete this->bitext_lut;
    this->bitext_lut = nullptr;

    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

/// @brief GPU scratch buffers for one ZZ_4 FastKreyvium 64-step batch.
///
/// Registers a/b/c/k/iv are owned by the state and are
/// passed into each call. The packed accumulator holds the 3-or-4 linear
/// combinations side by side so a single bit-extraction PBS covers all of them.
///
/// @tparam Torus  Unsigned integer type representing a ciphertext torus element
template <typename Torus> struct int_fast_kreyvium_workspaces {
  /// Scratch used by shift-and-insert and by Key/IV bit reversal
  CudaRadixCiphertextFFI *shift_workspace;
  /// Packed accumulator input to the bit-extraction PBS (4 paths)
  CudaRadixCiphertextFFI *packed_acc;
  /// Packed bit-extraction PBS output (4 paths)
  CudaRadixCiphertextFFI *packed_out;

  /// @brief Allocates the scratch buffers for the ZZ_4 FastKreyvium loop.
  ///
  /// @param num_inputs  Number of independent keystreams processed in parallel
  int_fast_kreyvium_workspaces(CudaStreams streams,
                               const int_radix_params &params,
                               bool allocate_gpu_memory, uint32_t num_inputs,
                               uint64_t &size_tracker) {
    uint32_t batch_blocks = FAST_KREYVIUM_BATCH_SIZE * num_inputs;
    this->shift_workspace = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->shift_workspace,
        FAST_KREYVIUM_KEY_BITS * num_inputs, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
    this->packed_acc = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->packed_acc,
        FAST_KREYVIUM_NUM_OUTPUT_PATHS * batch_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
    this->packed_out = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->packed_out,
        FAST_KREYVIUM_NUM_OUTPUT_PATHS * batch_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
  }

  void release(CudaStreams streams, bool allocate_gpu_memory) {
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->shift_workspace, allocate_gpu_memory);
    delete this->shift_workspace;
    this->shift_workspace = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->packed_acc, allocate_gpu_memory);
    delete this->packed_acc;
    this->packed_acc = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->packed_out, allocate_gpu_memory);
    delete this->packed_out;
    this->packed_out = nullptr;
    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

/// @brief GPU buffer for the ZZ_4 FastKreyvium stream cipher.
///
/// @tparam Torus  Unsigned integer type representing a ciphertext torus element
template <typename Torus> struct int_fast_kreyvium_buffer {
  int_radix_params params;
  bool allocate_gpu_memory;
  uint32_t num_inputs; ///< Number of independent keystreams in parallel
  int_fast_kreyvium_lut_buffers<Torus> *luts; ///< Bit-extraction LUT
  int_fast_kreyvium_workspaces<Torus> *ws;    ///< Per-batch scratch buffers

  /// @brief Allocates the LUT and scratch buffers for the FastKreyvium loop.
  ///
  /// @param num_inputs  Number of independent keystreams processed in parallel
  int_fast_kreyvium_buffer(CudaStreams streams, const int_radix_params &params,
                           bool allocate_gpu_memory, uint32_t num_inputs,
                           uint64_t &size_tracker) {
    this->params = params;
    this->allocate_gpu_memory = allocate_gpu_memory;
    this->num_inputs = num_inputs;
    this->luts = new int_fast_kreyvium_lut_buffers<Torus>(
        streams, params, allocate_gpu_memory, num_inputs, size_tracker);
    this->ws = new int_fast_kreyvium_workspaces<Torus>(
        streams, params, allocate_gpu_memory, num_inputs, size_tracker);
  }

  void release(CudaStreams streams) {
    luts->release(streams);
    delete luts;
    luts = nullptr;
    ws->release(streams, allocate_gpu_memory);
    delete ws;
    ws = nullptr;
    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

#endif

```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/kreyvium/kreyvium_utilities.h`
```
#ifndef KREYVIUM_UTILITIES_H
#define KREYVIUM_UTILITIES_H
#include "../integer/integer_utilities.h"

// Kreyvium specific constants
// The batch size is set to 64 to allow efficient parallel processing of 64
// steps at once.
constexpr uint32_t KREYVIUM_BATCH_SIZE = 64;

// In each Kreyvium step, there are exactly 3 non-linear AND operations:
// 1. (c109 & c108)
// 2. (a91 & a90)
// 3. (b82 & b81)
constexpr uint32_t KREYVIUM_NUM_AND_GATES = 3;

// In each Kreyvium step, there are 4 paths that require a "flush"
// to noise-cancel and extract the bit:
// 1. New bit for Register A
// 2. New bit for Register B
// 3. New bit for Register C
// 4. The Output Keystream bit
constexpr uint32_t KREYVIUM_NUM_FLUSH_PATHS = 4;
constexpr uint32_t KREYVIUM_REGISTER_A_BITS = 93;
constexpr uint32_t KREYVIUM_REGISTER_B_BITS = 84;
constexpr uint32_t KREYVIUM_REGISTER_C_BITS = 111;
constexpr uint32_t KREYVIUM_KEY_BITS = 128;
constexpr uint32_t KREYVIUM_IV_BITS = 128;

// Standard Kreyvium warm-up: 1152 cycles before the first keystream bit is
// emitted, processed in batches of KREYVIUM_BATCH_SIZE.
constexpr uint32_t KREYVIUM_WARMUP_CYCLES = 1152;
constexpr uint32_t KREYVIUM_WARMUP_BATCHES =
    KREYVIUM_WARMUP_CYCLES / KREYVIUM_BATCH_SIZE;

// During init, c[1..67] are set to 1 per the Kreyvium spec: 66 bits starting
// at offset 1 in the 111-bit C register.
constexpr uint32_t KREYVIUM_C_ONES_OFFSET = 1;
constexpr uint32_t KREYVIUM_C_ONES_COUNT = 66;

/// Struct to hold the LUTs.
template <typename Torus> struct int_kreyvium_lut_buffers {
  // Bivariate AND Gate LUT:
  // AND operation: f(a, b) = (a & 1) & (b & 1).
  // This is a Bivariate PBS used for the non-linear parts of Kreyvium.
  int_radix_lut<Torus> *and_lut;

  // Univariate Flush/Identity LUT:
  // MESSAGE EXTRACTION operation: f(x) = x & 1.
  // This is a Univariate PBS used to "flush" the state (reset noise/carries).
  int_radix_lut<Torus> *flush_lut;

  int_kreyvium_lut_buffers(CudaStreams streams, const int_radix_params &params,
                           bool allocate_gpu_memory, uint32_t num_inputs,
                           uint64_t &size_tracker) {

    uint32_t and_ops =
        num_inputs * KREYVIUM_BATCH_SIZE * KREYVIUM_NUM_AND_GATES;
    uint32_t flush_ops =
        num_inputs * KREYVIUM_BATCH_SIZE * KREYVIUM_NUM_FLUSH_PATHS;

    // BIVARIATE AND LUT
    //
    this->and_lut = new int_radix_lut<Torus>(streams, params, 1, and_ops,
                                             allocate_gpu_memory, size_tracker);

    std::function<Torus(Torus, Torus)> and_lambda =
        [](Torus lhs, Torus rhs) -> Torus { return (lhs & 1) & (rhs & 1); };

    auto active_streams_and =
        streams.active_gpu_subset(and_ops, params.pbs_type());

    this->and_lut->generate_and_broadcast_bivariate_lut(
        active_streams_and, {0}, {and_lambda}, LUT_0_FOR_ALL_BLOCKS);

    // UNIVARIATE FLUSH LUTS
    //
    std::function<Torus(Torus)> flush_lambda = [](Torus x) -> Torus {
      return x & 1;
    };
    this->flush_lut = new int_radix_lut<Torus>(
        streams, params, 1, flush_ops, allocate_gpu_memory, size_tracker);
    auto active_streams_flush =
        streams.active_gpu_subset(flush_ops, params.pbs_type());

    this->flush_lut->generate_and_broadcast_lut(
        active_streams_flush, {0}, {flush_lambda}, LUT_0_FOR_ALL_BLOCKS);
  }

  void release(CudaStreams streams) {
    this->and_lut->release(streams);
    delete this->and_lut;
    this->and_lut = nullptr;

    this->flush_lut->release(streams);
    delete this->flush_lut;
    this->flush_lut = nullptr;

    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

// Holds the temporary GPU buffers and workspaces required during the
// execution of the Kreyvium cipher. Registers a/b/c/k/iv are owned by the
// caller (the persistent state) and passed in to each call.
//
template <typename Torus> struct int_kreyvium_workspaces {
  CudaRadixCiphertextFFI *shift_workspace;
  CudaRadixCiphertextFFI *temp_a;
  CudaRadixCiphertextFFI *temp_b;
  CudaRadixCiphertextFFI *temp_c;
  CudaRadixCiphertextFFI *packed_and_lhs;
  CudaRadixCiphertextFFI *packed_and_rhs;
  CudaRadixCiphertextFFI *packed_and_out;
  CudaRadixCiphertextFFI *packed_flush_in;
  CudaRadixCiphertextFFI *packed_flush_out;

  int_kreyvium_workspaces(CudaStreams streams, const int_radix_params &params,
                          bool allocate_gpu_memory, uint32_t num_inputs,
                          uint64_t &size_tracker) {
    uint32_t batch_blocks = KREYVIUM_BATCH_SIZE * num_inputs;
    this->shift_workspace = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->shift_workspace,
        KREYVIUM_KEY_BITS * num_inputs, params.big_lwe_dimension, size_tracker,
        allocate_gpu_memory);
    this->temp_a = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->temp_a, batch_blocks,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
    this->temp_b = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->temp_b, batch_blocks,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
    this->temp_c = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->temp_c, batch_blocks,
        params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
    this->packed_and_lhs = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->packed_and_lhs,
        KREYVIUM_NUM_AND_GATES * batch_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
    this->packed_and_rhs = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->packed_and_rhs,
        KREYVIUM_NUM_AND_GATES * batch_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
    this->packed_and_out = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->packed_and_out,
        KREYVIUM_NUM_AND_GATES * batch_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
    this->packed_flush_in = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->packed_flush_in,
        KREYVIUM_NUM_FLUSH_PATHS * batch_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
    this->packed_flush_out = new CudaRadixCiphertextFFI;
    create_zero_radix_ciphertext_async<Torus>(
        streams.stream(0), streams.gpu_index(0), this->packed_flush_out,
        KREYVIUM_NUM_FLUSH_PATHS * batch_blocks, params.big_lwe_dimension,
        size_tracker, allocate_gpu_memory);
  }

  void release(CudaStreams streams, bool allocate_gpu_memory) {
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->shift_workspace, allocate_gpu_memory);
    delete this->shift_workspace;
    this->shift_workspace = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->temp_a, allocate_gpu_memory);
    delete this->temp_a;
    this->temp_a = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->temp_b, allocate_gpu_memory);
    delete this->temp_b;
    this->temp_b = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->temp_c, allocate_gpu_memory);
    delete this->temp_c;
    this->temp_c = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->packed_and_lhs, allocate_gpu_memory);
    delete this->packed_and_lhs;
    this->packed_and_lhs = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->packed_and_rhs, allocate_gpu_memory);
    delete this->packed_and_rhs;
    this->packed_and_rhs = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->packed_and_out, allocate_gpu_memory);
    delete this->packed_and_out;
    this->packed_and_out = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->packed_flush_in, allocate_gpu_memory);
    delete this->packed_flush_in;
    this->packed_flush_in = nullptr;
    release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
                                   this->packed_flush_out, allocate_gpu_memory);
    delete this->packed_flush_out;
    this->packed_flush_out = nullptr;
    cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
  }
};

template <typename Torus> struct int_kreyvium_buffer {
  int_radix_params params;
  bool allocate_gpu_memory;
  uint32_t num_inputs;
  int_kreyvium_lut_buffers<Torus> *luts;
  int_kreyvium_workspaces<Torus> *ws;

  int_kreyvium_buffer(CudaStreams streams, const int_radix_params &params,
                      bool allocate_gpu_memory, uint32_t num_inputs,
                      uint64_t &size_tracker) {
    this->params = params;
    this->allocate_gpu_memory = allocate_gpu_memory;
    this->num_inputs = num_inputs;
    this->luts = new int_kreyvium_lut_buffers<Torus>(
        streams, params, allocate_gpu_memory, num_inputs, size_tracker);
    this->ws = new int_kreyvium_workspaces<Torus>(
        streams, params, allocate_gpu_memory, num_inputs, size_tracker);
  }

  void release(CudaStreams streams) {
    luts->release(streams);
    delete luts;
    luts = nullptr;
    w
```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/pbs/pbs_128_utilities.h`
```
#ifndef CUDA_BOOTSTRAP_128_H
#define CUDA_BOOTSTRAP_128_H

#include "bootstrap_key_params.h"
#include "pbs_enums.h"
#include <stdint.h>

uint64_t scratch_cuda_programmable_bootstrap_128_vector_64(
    void *stream, uint32_t gpu_index, int8_t **pbs_buffer,
    const CudaLweBootstrapKeyParamsFFI &bsk_params,
    uint32_t input_lwe_ciphertext_count, bool allocate_gpu_memory);

#endif // CUDA_BOOTSTRAP_128_H

```

### Core Architecture Module: `backends/tfhe-cuda-backend/cuda/include/pbs/pbs_utilities.h`
```
#ifndef CUDA_BOOTSTRAP_UTILITIES_H
#define CUDA_BOOTSTRAP_UTILITIES_H

#include "bootstrap_key_params.h"
#include "checked_arithmetic.h"
#include "device.h"
#include "pbs_enums.h"
#include "vector_types.h"
#include <stdint.h>
#include <variant>

struct classical_pbs_params {
  PBS_MS_REDUCTION_T noise_reduction_type;
};

struct multi_bit_pbs_params {
  uint32_t grouping_factor;
};

using pbs_type_params =
    std::variant<classical_pbs_params, multi_bit_pbs_params>;

template <typename... PbsTypeFns> struct pbs_type_visitor : PbsTypeFns... {
  using PbsTypeFns::operator()...;
};
template <typename... PbsTypeFns>
pbs_type_visitor(PbsTypeFns...) -> pbs_type_visitor<PbsTypeFns...>;

/// @brief Builds the FFI bootstrap key parameters of a classical or a
/// multi-bit key. The variant selects pbs_type and the union member.
inline CudaLweBootstrapKeyParamsFFI
make_bsk_params_ffi(uint32_t input_lwe_dimension, uint32_t glwe_dimension,
                    uint32_t polynomial_size, uint32_t base_log,
                    uint32_t level_count, const pbs_type_params &pbs_params) {
  CudaLweBootstrapKeyParamsFFI bsk_params{};
  bsk_params.input_lwe_dimension = input_lwe_dimension;
  bsk_params.glwe_dimension = glwe_dimension;
  bsk_params.polynomial_size = polynomial_size;
  bsk_params.base_log = base_log;
  bsk_params.level_count = level_count;
  bsk_params.big_lwe_dimension = glwe_dimension * polynomial_size;
  std::visit(
      pbs_type_visitor{[&](classical_pbs_params classical) {
                         bsk_params.pbs_type = PBS_TYPE::CLASSICAL;
                         bsk_params.pbs_params.classical.noise_reduction_type =
                             classical.noise_reduction_type;
                       },
                       [&](multi_bit_pbs_params multi_bit) {
                         bsk_params.pbs_type = PBS_TYPE::MULTI_BIT;
                         bsk_params.pbs_params.multi_bit.grouping_factor =
                             multi_bit.grouping_factor;
                       }},
      pbs_params);
  return bsk_params;
}

// The 128-bit FFT stores one complex coefficient as four doubles
// (re_hi, re_lo, im_hi, im_lo), the f128x2 type in fft128/f128.cuh. That
// header is not visible from include/, so the count is named here and tied to
// the type by a static_assert in programmable_bootstrap_classic_128.cuh.
constexpr size_t PBS128_DOUBLES_PER_FOURIER_COEFFICIENT = 4;

// How a pbs_buffer stores Fourier-domain data for a given torus width.
// element_type is what the buffer pointers point to; coefficient_bytes is the
// size of one complex coefficient, used to size those buffers. The 64-bit PBS
// keeps one coefficient per double2. The 128-bit PBS keeps the four doubles of
// a coefficient in separate planes, so its buffers are addressed as double.
template <typename Torus> struct pbs_fft_traits {
  using element_type = double2;
  static constexpr size_t coefficient_bytes = sizeof(double2);
};

template <> struct pbs_fft_traits<__uint128_t> {
  using element_type = double;
  static constexpr size_t coefficient_bytes =
      PBS128_DOUBLES_PER_FOURIER_COEFFICIENT * sizeof(double);
};

// Selects a pbs_buffer constructor at compile time. Every scratch function
// knows its variant statically, so no runtime switch is needed to build the
// buffer. The runtime pbs_variant field is still stored because the FFI layer
// type-erases the buffer and dispatches on it.
template <PBS_VARIANT variant> struct pbs_variant_tag {};

template <typename Torus>
uint64_t get_buffer_size_full_sm_programmable_bootstrap_step_one(
    uint32_t polynomial_size) {
  size_t double_count = (sizeof(Torus) == 16) ? 2 : 1;
  return safe_mul_sizeof<Torus>(polynomial_size) + // accumulator_rotated
         safe_mul_sizeof<double>(double_count,
                                 (size_t)polynomial_size); // accumulator fft
}
template <typename Torus>
uint64_t get_buffer_size_full_sm_programmable_bootstrap_step_two(
    uint32_t polynomial_size) {
  size_t double_count = (sizeof(Torus) == 16) ? 2 : 1;
  return safe_mul_sizeof<Torus>(polynomial_size) + // accumulator
         safe_mul_sizeof<double>(double_count,
                                 (size_t)polynomial_size); // accumulator fft
}

template <typename Torus>
uint64_t
get_buffer_size_partial_sm_programmable_bootstrap(uint32_t polynomial_size) {
  size_t double_count = (sizeof(Torus) == 16) ? 2 : 1;
  return safe_mul_sizeof<double>(double_count,
                                 (size_t)polynomial_size); // accumulator fft
}

template <typename Torus>
uint64_t
get_buffer_size_full_sm_programmable_bootstrap_tbc(uint32_t polynomial_size) {
  return safe_mul_sizeof<Torus>(polynomial_size) + // accumulator_rotated
         safe_mul_sizeof<Torus>(polynomial_size) + // accumulator
         safe_mul(pbs_fft_traits<Torus>::coefficient_bytes,
                  (size_t)(polynomial_size / 2)); // accumulator fft
}

template <typename Torus>
uint64_t get_buffer_size_partial_sm_programmable_bootstrap_tbc(
    uint32_t polynomial_size) {
  return safe_mul_sizeof<double2>(polynomial_size /
                                  2); // accumulator fft mask & body
}

template <typename Torus>
uint64_t get_buffer_size_sm_dsm_plus_tbc_classic_programmable_bootstrap(
    uint32_t polynomial_size) {
  return safe_mul_sizeof<double2>(polynomial_size / 2); // tbc
}

template <typename Torus>
uint64_t
get_buffer_size_full_sm_programmable_bootstrap_cg(uint32_t polynomial_size) {
  size_t double_count = (sizeof(Torus) == 16) ? 2 : 1;
  return safe_mul_sizeof<Torus>(polynomial_size) + // accumulator_rotated
         safe_mul_sizeof<Torus>(polynomial_size) + // accumulator
         safe_mul_sizeof<double>((size_t)polynomial_size,
                                 double_count); // accumulator fft
}

template <typename Torus>
uint64_t
get_buffer_size_partial_sm_programmable_bootstrap_cg(uint32_t polynomial_size) {
  size_t double_count = (sizeof(Torus) == 16) ? 2 : 1;
  return safe_mul_sizeof<double>((size_t)polynomial_size,
                                 double_count); // accumulator fft mask & body
}
// Used by the TBC pbs_buffer constructor below, which only the 128-bit
// classical PBS builds (the 64-bit classical PBS keeps just the DEFAULT and
// SPECIALIZED_2_2 variants). Same threshold as the launch-side decision
// (supports_distributed_shared_memory_on_classic_programmable_bootstrap_128),
// so the buffer sizing and the kernel configuration always agree.
template <typename Torus>
inline bool
supports_distributed_shared_memory_on_classic_programmable_bootstrap(
    uint32_t polynomial_size, uint32_t max_shared_memory) {
  uint64_t minimum_sm =
      get_buffer_size_full_sm_programmable_bootstrap_tbc<Torus>(
          polynomial_size);

  if (max_shared_memory < minimum_sm) {
    // If we cannot allocate all the necessary memory for the TBC implementation
    // in shared memory we cannot use it.
    return false;
  } else {
    return cuda_check_support_thread_block_clusters();
  }
}

struct pbs_buffer_base {
  /// Null if the buffer is not shared: no stream check. Otherwise, the only
  /// stream that can use the buffer.
  cudaStream_t shared_stream = nullptr;

  virtual void release(cudaStream_t stream, uint32_t gpu_index) = 0;
  /// Number of inputs the buffer was allocated for: a PBS on this buffer
  /// can process at most this many inputs.
  virtual uint32_t max_num_inputs() const = 0;
  virtual ~pbs_buffer_base() = default;
};

template <typename Torus, PBS_TYPE pbs_type> struct pbs_buffer;

template <typename Torus>
struct pbs_buffer<Torus, PBS_TYPE::CLASSICAL> : public pbs_buffer_base {
  using fft_element_type = typename pbs_fft_traits<Torus>::element_type;

  int8_t *d_mem = nullptr;

  Torus *global_accumulator = nullptr;
  fft_element_type *global_join_buffer = nullptr;

  PBS_VARIANT pbs_variant;
  PBS_MS_REDUCTION_T noise_reduction_type;
  bool gpu_memory_allocated;

  // The parameters the buffer was scratched with. The 64-bit classical launch
  // compares them against its own parameters: the variant selection and the
  // bootstrapping key layout are both functions of these, so equality
  // guarantees the kernel and the key layout agree.
  uint32_t lwe_dimension;
  uint32_t glwe_dimension;
  uint32_t polynomial_size;
  uint32_t level_count;
  uint32_t input_lwe_ciphertext_count;
  uint32_t max_shared_memory;
  uint32_t max_num_inputs() const override {
    return input_lwe_ciphertext_count;
  }
  // Set by every 64-bit classical scratch path for the launch-time guard;
  // stays 0 for 128-bit buffers, whose launch paths do not run it.
  uint32_t pbs_base_log = 0;

private:
  // Variant-free part. Every public constructor delegates here first, then
  // sets pbs_variant and allocates what its own kernel needs.
  pbs_buffer(uint32_t gpu_index, const CudaLweBootstrapKeyParamsFFI &bsk_params,
             uint32_t input_lwe_ciphertext_count, bool allocate_gpu_memory)
      : gpu_memory_allocated(allocate_gpu_memory),
        lwe_dimension(bsk_params.input_lwe_dimension),
        glwe_dimension(bsk_params.glwe_dimension),
        polynomial_size(bsk_params.polynomial_size),
        level_count(bsk_params.level_count),
        input_lwe_ciphertext_count(input_lwe_ciphertext_count) {
    if (bsk_params.pbs_type != PBS_TYPE::CLASSICAL)
      PANIC("Cuda error (classical PBS): the bootstrap key parameters are not "
            "classical (pbs_type %u).",
            bsk_params.pbs_type)
    noise_reduction_type = static_cast<PBS_MS_REDUCTION_T>(
        bsk_params.pbs_params.classical.noise_reduction_type);
    cuda_set_device(gpu_index);
    max_shared_memory = cuda_get_max_shared_memory(gpu_index);
  }

  // Device scratch each block needs when the kernel cannot keep everything in
  // shared memory. Below partial_sm the kernel runs in NOSM mode and needs
  // full_sm bytes of device memory; between partial_sm and full_sm it runs in
  // PARTIALSM mode and needs the remainder; above full_sm nothing.
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2083** (2025-02-22): **Signed Division Support on CUDA**
  *Symptoms*: **Describe the bug** In the [GPU acceleration](https://docs.zama.ai/tfhe-rs/guides/run_on_gpu) tutorial, the list of supported operations indicates that signed division is available.  However, when executing a signed division operation on a CUDA device, the operation results in a panic with the message "Division '/' is not yet supported by Cuda devices" in `tfhe/src/high_level_api/integers/signed/ops.rs`.   **To Reproduce** Since I used the C API when working with TFHE-rs, I reproduced this issue through the C API. You can reproduce it with the following code. ```c++     Config* config = nullptr;     ConfigBuilder* config_builder = nullptr;      config_builder_default(&config_builder);     config_builder_build(config_builder, &config);     ClientKey* client_key = nullptr;     client_key_generate(config, &client_key);     CompressedServerKey* compressed_server_key = nullptr;     compressed_server_key_new(client_key, &compressed_server_key);     CudaServerKey* cuda_server_key = nullptr;     compressed_server_key_decompress_to_gpu(compressed_server_key, &cuda_server_key);     set_cuda_server_key(cuda_server_key);     PublicKey* public_key;     public_key_new(client_key, &public_key);      FheInt32* a = nullptr;     FheInt32* b = nullptr;     fhe_int32_try_encrypt_with_public_key_i32(10, public_key, &a);     fhe_int32_try_encrypt_with_public_key_i32(2, public_key, &b);     FheInt32* result = nullptr;     fhe_int32_div(a, b, &result);     fhe_int32_destroy(a);     fhe_int32_destro

- **Issue #2037** (2025-09-18): **Range of Barrett intermediate result**
  *Symptoms*: I have found that the implementation of Barrett reduction can give incorrect results in some cases. Here is an example:  ```rust use concrete_ntt::prime32::Plan;  fn main() {     let p: u32 = 0x7fe0_1001;     let polynomial_size = 1024;     let plan = Plan::try_new(polynomial_size, p).unwrap();      let value = 0x6e63593a;     let mut acc = [0u32; 8];     let input = [value, 0, 0, 0, 0, 0, 0, 0];      plan.mul_accumulate(&mut acc, &input, &input);      let expected = (u64::from(value) * u64::from(value) % u64::from(p)) as u32;     println!("acc[0] = {}", acc[0]);     assert_eq!(acc[0], expected); } ```  The output is: ``` acc[0] = 360086499 thread 'main' panicked at examples/reduction.rs:16:5: assertion `left == right` failed   left: 360086499  right: 364272609 ```  Note that 364272609 - 360086499 = 4186110 = 2 * (0x8000_0000 - 0x7fe0_1001). Performing two conditional subtractions at the conclusion of the algorithm, rather than one, would have given the correct result. (Unfortunately, there are not enough bits in the intermediate result to see that two conditional subtractions are necessary.)  The possible need for two conditional subtractions was noted in Barrett's paper ("Our calculations show that the result x so obtained will always be in the range 0 to 3M - 1") and is also captured in https://eprint.iacr.org/2015/785 ("approximates the result $c = d \bmod n$ by a quasi-reduced number $c + \epsilon n$ where $0 \le \epsilon \le 2$"), but is omitted by the presentation in h
  **Post-Mortem & Fix Analysis**:
  > transferring to the repo where this will be maintained
  > thanks for the report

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

### Incident Patch 1: `4b601762` (2026-12-10)
**Commit Message**: fix(gpu): check the PBS order and the expander metadata and key in GPU compact list expansion (#4312)

* fix(gpu): refuse the bootstrap-keyswitch PBS order for GPU server keys

The conversion of an expanded server key to a CUDA server key returns an
error when the PBS order is not keyswitch then PBS, as CudaServerKey::new
does with an assertion. The GPU expansion of a compact list with a casting
key returns an error for a server key with this order, as the expansion
without a casting key does.

* fix(gpu): give each block its item info in the GPU to CPU expander

* fix(gpu): read a GPU expander when no CUDA server key is set

**File**: `tfhe/src/high_level_api/compact_list.rs` (modified, +97/-8)
```diff
@@ -952,10 +952,12 @@ impl CiphertextList for CompactCiphertextListExpander {
         let mut expanded = match &self.inner {
             InnerCompactCiphertextListExpander::Cpu(inner) => inner.get::<T>(index),
             #[cfg(feature = "gpu")]
-            InnerCompactCiphertextListExpander::Cuda(inner) => with_cuda_internal_keys(|keys| {
-                let streams = &keys.streams;
-                inner.get::<T>(index, streams)
-            }),
+            InnerCompactCiphertextListExpander::Cuda(inner) => {
+                with_thread_local_cuda_streams_for_gpu_indexes(
+                    inner.expanded_blocks.gpu_indexes(),
+                    |streams| inner.get::<T>(index, streams),
+                )
+            }
         };
 
         if let Ok(Some(inner)) = &mut expanded {
@@ -969,10 +971,10 @@ impl CiphertextList for CompactCiphertextListExpander {
             match &self.inner {
                 InnerCompactCiphertextListExpander::Cpu(_) => Ok(Some(0)),
                 InnerCompactCiphertextListExpander::Cuda(inner) => {
-                    with_cuda_internal_keys(|keys| {
-                        let streams = &keys.streams;
-                        inner.get_decompression_size_on_gpu(index, streams)
-                    })
+                    with_thread_local_cuda_streams_for_gpu_indexes(
+                        inner.expanded_blocks.gpu_indexes(),
+                        |streams| inner.get_decompression_size_on_gpu(index, streams),
+                    )
                 }
             }
         }
@@ -1725,6 +1727,93 @@ mod tests {
         );
     }
 
+    /// A GPU expander can be read when the thread has no server key or a CPU server key: the items
+    /// stay on the GPU of the expander, and the next operation moves them to the device of the key.
+    #[test]
+    #[cfg(feature = "gpu")]
+    fn test_gpu_compact_list_expander_read_without_a_cuda_server_key() {
+        let config = crate::ConfigBuilder::with_custom_parameters(
+            PARAM_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
+        )
+        .use_dedicated_compact_public_key_parameters((
+            PARAM_PKE_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
+            PARAM_KEYSWITCH_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
+        ))
+        .build();
+
+        let ck = crate::ClientKey::generate(config);
+        let compressed_sk = CompressedServerKey::new(&ck);
+        let gpu_sk = compressed_sk.decompress_to_gpu();
+        let cpu_sk = compressed_sk.decompress();
+        let pk = crate::CompactPublicKey::new(&ck);
+
+        let clear_integer = rand::random::<u32>();
+        let clear_booleans = [false, rand::random::<bool>()];
+        println!("clear_integer: {clear_integer}, clear_booleans: {clear_booleans:?}");
+
+        let compact_list = CompactCiphertextList::builder(&pk)
+            .push(clear_integer)
+            .push(clear_booleans[0])
+            .push(clear_booleans[1])
+            .build_packed();
+
+        let check_read = |expander: &CompactCiphertextListExpander| {
+            assert!(matches!(
+                expander.inner,
+                InnerCompactCiphertextListExpander::Cuda(_)
+            ));
+            let a: FheUint32 = expander.get(0).unwrap().unwrap();
+            let clear_a: u32 = a.decrypt(&ck);
+            assert_eq!(clear_a, clear_integer);
+            let booleans = [1, 2].map(|index| {
+                let boolean: FheBool = expander.get(index).unwrap().unwrap();
+                boolean
+            });
+            for (boolean, expected) in booleans.iter().zip(clear_booleans) {
+                assert_eq!(boolean.decrypt(&ck), expected);
+            }
+            assert!(expander.get_decompression_size_on_gpu(0).unwrap().is_some());
+            (a, booleans)
+        };
+
+        set_server_key(gpu_sk.clone());
+        let expander = compact_list.expand().unwrap();
+
+        // CPU key on the thread: the items are usable in a CPU operation
+        set_server_key(cpu_sk);
+        let (a, booleans) = check_read(&expander);
+        let c: u32 = (a + 3u32).decrypt(&ck);
+        assert_eq!(c, clear_integer.wrapping_add(3));
+        for (boolean, expected) in booleans.into_iter().zip(clear_booleans) {
+            let not_boolean = !boolean;
+            assert_eq!(not_boolean.decrypt(&ck), !expected);
+        }
+
+        // No key on the thread
+        crate::unset_server_key();
+        check_read(&expander);
+
+        // Expander read on another thread, which has no key
+        set_server_key(gpu_sk.clone());
+        std::thread::scope(|scope| {
+            scope
+                .spawn(|| {
+                    check_read(&expander);
+                })
+                .join()
+                .unwrap();
+        });
+
+        // Expansion with an explicit key, on a thread with no key
+        crate::unset_server_key();
+        let expander = compact_list.expand_with_key(&gpu_sk).unwrap();
+        check_read(&expander);
+
```

**File**: `tfhe/src/high_level_api/keys/server.rs` (modified, +12/-0)
```diff
@@ -563,11 +563,23 @@ impl CompressedServerKey {
         }
     }
 
+    /// Decompresses the key to the default GPU
+    ///
+    /// # Panics
+    ///
+    /// Panics if the GPU does not support the configuration of the key, for example if its PBS
+    /// order is not keyswitch then PBS.
     #[cfg(feature = "gpu")]
     pub fn decompress_to_gpu(&self) -> CudaServerKey {
         self.decompress_to_specific_gpu(crate::CudaGpuChoice::default())
     }
 
+    /// Decompresses the key to the GPUs of `gpu_choice`
+    ///
+    /// # Panics
+    ///
+    /// Panics if the GPU does not support the configuration of the key, for example if its PBS
+    /// order is not keyswitch then PBS.
     #[cfg(feature = "gpu")]
     pub fn decompress_to_specific_gpu(
         &self,
```

**File**: `tfhe/src/high_level_api/tests/gpu.rs` (modified, +19/-0)
```diff
@@ -725,3 +725,22 @@ fn test_server_key_moved_to_another_gpu_ops() {
         assert_eq!(decrypted, clear_i);
     }
 }
+
+/// GPU server keys support only the keyswitch then PBS order
+#[test]
+fn test_gpu_server_key_rejects_pbs_ks_order() {
+    use crate::core_crypto::gpu::CudaStreams;
+    use crate::shortint::parameters::test_params::TEST_PARAM_MESSAGE_2_CARRY_2_PBS_KS_GAUSSIAN_2M128;
+
+    let config =
+        ConfigBuilder::with_custom_parameters(TEST_PARAM_MESSAGE_2_CARRY_2_PBS_KS_GAUSSIAN_2M128)
+            .build();
+    let cks = ClientKey::generate(config);
+    let compressed_sks = CompressedServerKey::new(&cks);
+
+    let streams = CudaStreams::new_single_gpu(GpuIndex::new(0));
+    let Err(err) = compressed_sks.integer_key.expand().convert_to_gpu(&streams) else {
+        panic!("a server key with the PBS then keyswitch order must not be moved to the GPU");
+    };
+    assert!(err.to_string().contains("PBS order"), "{err}");
+}
```

**File**: `tfhe/src/integer/ciphertext/compact_list.rs` (modified, +1/-1)
```diff
@@ -320,7 +320,7 @@ impl CompactCiphertextListBuilder {
 }
 
 pub struct CompactCiphertextListExpander {
-    expanded_blocks: Vec<Ciphertext>,
+    pub(crate) expanded_blocks: Vec<Ciphertext>,
     info: Vec<DataKind>,
 }
 
```

**File**: `tfhe/src/integer/gpu/ciphertext/compact_list.rs` (modified, +63/-34)
```diff
@@ -13,7 +13,9 @@ use crate::integer::gpu::ciphertext::info::{CudaBlockInfo, CudaRadixCiphertextIn
 use crate::integer::gpu::ciphertext::{CudaRadixCiphertext, CudaVec, KsType, LweDimension};
 use crate::integer::gpu::cuda_backend_expand;
 use crate::integer::gpu::key_switching_key::CudaKeySwitchingKey;
-use crate::integer::gpu::server_key::{CudaDynamicKeyswitchingKey, CudaServerKey};
+use crate::integer::gpu::server_key::{
+    check_pbs_order_is_keyswitch_bootstrap, CudaDynamicKeyswitchingKey, CudaServerKey,
+};
 use crate::shortint::ciphertext::CompactCiphertextList;
 use crate::shortint::parameters::{CompactCiphertextListExpansionKind, Degree, NoiseLevel};
 use crate::shortint::{AtomicPatternKind, CarryModulus, Ciphertext, MessageModulus, PBSOrder};
@@ -135,19 +137,7 @@ impl CudaCompactCiphertextListExpander {
         let blocks = CudaRadixCiphertext {
             d_blocks: self.expanded_blocks.get(streams, block_range),
             info: CudaRadixCiphertextInfo {
-                blocks: vec![
-                    CudaBlockInfo {
-                        degree: match current_info.data_kind {
-                            DataKind::Boolean => Degree(1),
-                            _ => current_info.info.degree,
-                        },
-                        message_modulus: current_info.info.message_modulus,
-                        carry_modulus: current_info.info.carry_modulus,
-                        atomic_pattern: current_info.info.atomic_pattern,
-                        noise_level: current_info.info.noise_level,
-                    };
-                    block_count
-                ],
+                blocks: vec![current_info.info; block_count],
             },
         };
         Ok(Some((blocks, current_info.data_kind)))
@@ -187,25 +177,44 @@ impl CudaCompactCiphertextListExpander {
         self.get_blocks_of_size_on_gpu(index, streams)
     }
 
+    /// Copies the expanded blocks to the CPU and returns a CPU expander that holds the blocks of
+    /// every item, each with the info of its item.
+    ///
+    /// The GPU expansion checks that the metadata of the items matches the blocks of the list.
+    /// `CompactCiphertextListExpander::new` does not check it again. If an item describes blocks
+    /// that are not in the list, the `get` of the CPU expander returns an error for that item.
     pub fn to_compact_ciphertext_list_expander(
         &self,
         streams: &CudaStreams,
     ) -> CompactCiphertextListExpander {
+        // `blocks_info` has one entry per item, which is repeated for each block of the item. The
+        // iterator is lazy, so the block counts of the items cannot cause a large allocation. The
+        // `zip` below stops at the last described block, so the unused block of an odd packed
+        // list is dropped, as on the CPU.
+        let info_of_each_block = self
+            .blocks_info
+            .iter()
+            .map_while(|item| {
+                let block_count = item.data_kind.num_blocks(item.info.message_modulus).ok()?;
+                Some(std::iter::repeat_n(item.info, block_count))
+            })
+            .flatten();
+
         let lwe_ciphertext_list = self.expanded_blocks.to_lwe_ciphertext_list(streams);
         let ciphertext_modulus = self.expanded_blocks.ciphertext_modulus();
 
         let expanded_blocks = lwe_ciphertext_list
             .iter()
-            .zip(self.blocks_info.clone())
+            .zip(info_of_each_block)
             .map(|(ct, info)| {
                 let lwe = LweCiphertext::from_container(ct.as_ref().to_vec(), ciphertext_modulus);
                 Ciphertext::new(
                     lwe,
-                    info.info.degree,
-                    info.info.noise_level,
-                    info.info.message_modulus,
-                    info.info.carry_modulus,
-                    info.info.atomic_pattern,
+                    info.degree,
+                    info.noise_level,
+                    info.message_modulus,
+                    info.carry_modulus,
+                    info.atomic_pattern,
                 )
             })
             .collect_vec();
@@ -281,9 +290,10 @@ pub(crate) fn has_expected_container_length(lwe_list: &LweCompactCiphertextListO
         == Some(lwe_list.as_ref().len())
 }
 
-/// Returns the computing keyswitch key of `sks`, the GPU expansion only supports the standard
-/// atomic pattern
+/// Returns the computing keyswitch key of `sks`. The GPU expansion only supports server keys with
+/// the standard atomic pattern and the keyswitch-then-PBS order.
 fn standard_computing_ks_key(sks: &CudaServerKey) -> crate::Result<&CudaLweKeyswitchKey<u64>> {
+    check_pbs_order_is_keyswitch_bootstrap(sks.pbs_order)?;
     match &sks.key_switching_key {
         CudaDynamicKeyswitchingKey::Standard(computing_ks_key) => Ok(computing_ks_key),
         CudaDynamicKeyswitchingKey::KeySwitch32(_) => Err(crate::error!(
@@ -297,8 +307,8 @@ impl CudaFlattenedVecCom
```

**File**: `tfhe/src/integer/gpu/ciphertext/re_randomization.rs` (modified, +7/-15)
```diff
@@ -9,7 +9,9 @@ use crate::integer::gpu::ciphertext::{
     CudaUnsignedRadixCiphertext,
 };
 use crate::integer::gpu::key_switching_key::CudaKeySwitchingKeyMaterial;
-use crate::integer::gpu::server_key::CudaDynamicKeyswitchingKey;
+use crate::integer::gpu::server_key::{
+    check_pbs_order_is_keyswitch_bootstrap, CudaDynamicKeyswitchingKey,
+};
 use crate::integer::gpu::{
     cuda_backend_get_rerand_size_on_gpu, cuda_backend_rerand_assign, CudaServerKey,
 };
@@ -56,13 +58,7 @@ impl<'key> CudaReRandomizationKey<'key> {
                         and the re-randomization keyswitch key input."
                     ));
                 }
-                if ksk.destination_key.into_pbs_order() != PBSOrder::KeyswitchBootstrap {
-                    return Err(crate::error!(
-                        "Tried to re-randomize with a re-randomization keyswitch key \
-                        whose destination key uses an unsupported PBSOrder. Required \
-                        PBSOrder::KeyswitchBootstrap."
-                    ));
-                }
+                check_pbs_order_is_keyswitch_bootstrap(ksk.destination_key.into_pbs_order())?;
                 if ksk.cast_rshift != 0 {
                     return Err(crate::error!(
                         "Tried to re-randomize with a re-randomization keyswitch key that \
@@ -311,13 +307,9 @@ impl CudaRadixCiphertext {
             return Err(crate::error!("{}", msg));
         }
 
-        if ksk_pbs_order != PBSOrder::KeyswitchBootstrap {
-            // message is ok since we know that ksk order == cts order
-            return Err(crate::error!(
-                "Tried to re-randomize a Ciphertext with unsupported PBSOrder. \
-                Required PBSOrder::KeyswitchBootstrap.",
-            ));
-        }
+        // The loop above checked that the order of each Ciphertext is the ksk order, thus this
+        // check also applies to the Ciphertexts.
+        check_pbs_order_is_keyswitch_bootstrap(ksk_pbs_order)?;
 
         if key_switching_key_material.cast_rshift != 0 {
             return Err(crate::error!(
```

**File**: `tfhe/src/integer/gpu/server_key/mod.rs` (modified, +20/-0)
```diff
@@ -189,6 +189,19 @@ pub struct CudaServerKey {
     pub pbs_order: PBSOrder,
 }
 
+/// Returns an error if `pbs_order` is not [`PBSOrder::KeyswitchBootstrap`], the only order that
+/// the GPU backend supports.
+pub(crate) fn check_pbs_order_is_keyswitch_bootstrap(pbs_order: PBSOrder) -> crate::Result<()> {
+    if pbs_order != PBSOrder::KeyswitchBootstrap {
+        return Err(crate::error!(
+            "The GPU backend requires PBS order {:?}, got {:?}",
+            PBSOrder::KeyswitchBootstrap,
+            pbs_order,
+        ));
+    }
+    Ok(())
+}
+
 impl CudaServerKey {
     /// Generates a server key that stores keys in the device memory.
     ///
@@ -328,6 +341,11 @@ impl CudaServerKey {
     /// CPU & GPU computations. When using trivial encryption it is then possible to track
     /// intermediate and final result values easily between CPU and GPU.
     ///
+    /// # Panics
+    ///
+    /// Panics if the GPU does not support the configuration of the key, for example if its PBS
+    /// order is not keyswitch then PBS.
+    ///
     /// # Example
     ///
     /// ```rust
@@ -404,6 +422,8 @@ impl CudaServerKey {
                     pbs_order,
                 } = std_key;
 
+                check_pbs_order_is_keyswitch_bootstrap(*pbs_order)?;
+
                 let ciphertext_modulus = key_switching_key.ciphertext_modulus();
 
                 let cuda_key_switching_key =
```

**File**: `tfhe/src/integer/gpu/zk/mod.rs` (modified, +171/-14)
```diff
@@ -249,16 +249,18 @@ mod tests {
         CompactCiphertextList, DataKind, IntegerProvenCompactCiphertextListConformanceParams,
     };
     use crate::integer::gpu::ciphertext::boolean_value::CudaBooleanBlock;
+    use crate::integer::gpu::ciphertext::compact_list::CudaCompactCiphertextListInfo;
     use crate::integer::gpu::ciphertext::CudaUnsignedRadixCiphertext;
     use crate::integer::gpu::key_switching_key::{
         CudaKeySwitchingKey, CudaKeySwitchingKeyMaterial,
     };
     use crate::integer::gpu::zk::CudaProvenCompactCiphertextList;
     use crate::integer::gpu::CudaServerKey;
     use crate::integer::key_switching_key::KeySwitchingKey;
+    use crate::integer::parameters::IntegerCompactCiphertextListExpansionMode;
     use crate::integer::{
-        ClientKey, CompactPrivateKey, CompactPublicKey, CompressedServerKey,
-        ProvenCompactCiphertextList,
+        BooleanBlock, ClientKey, CompactPrivateKey, CompactPublicKey, CompressedServerKey,
+        ProvenCompactCiphertextList, RadixCiphertext,
     };
     use crate::shortint::parameters::test_params::TEST_PARAM_PKE_TO_BIG_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128_ZKV2;
     #[cfg(feature = "gpu-experimental-pbs")]
@@ -270,7 +272,7 @@ mod tests {
         PARAM_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
         PARAM_PKE_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
     };
-    use crate::shortint::PBSParameters;
+    use crate::shortint::{PBSOrder, PBSParameters};
     use crate::zk::{CompactPkeCrs, ZkComputeLoad};
     use rand::random;
     use std::num::NonZero;
@@ -1149,17 +1151,24 @@ mod tests {
         }
     }
 
-    /// Metadata describing another number of blocks than the list holds is not conformant.
-    /// Rejecting it is conformance's job, but the GPU must still handle it gracefully: no
-    /// panic, no out of bounds read of the boolean flags in the backend, and no allocation
-    /// sized after the metadata.
+    /// Metadata describing another number of blocks than the list holds is not conformant. As on
+    /// the CPU, the GPU expansion returns an error for it. An expander built with
+    /// `CudaCompactCiphertextListExpander::new` and such metadata can still be converted to a CPU
+    /// expander, with no panic and no allocation sized after the metadata.
     #[test]
     fn test_proven_list_with_inconsistent_metadata_on_gpu() {
         let ctx = MalformedListTestContext::new();
         let mut proven_ct = ctx.proven_list();
         let block_count = ctx.block_count(&proven_ct);
         let unsigned = |count: usize| DataKind::Unsigned(NonZero::new(count).unwrap());
 
+        let mut gpu_expander = ctx
+            .move_to_gpu(&proven_ct)
+            .unwrap()
+            .expand_without_verification(&ctx.cuda_ksk(), &ctx.streams)
+            .unwrap();
+        let valid_item_info = gpu_expander.blocks_info[0].clone();
+
         let inconsistent_infos = [
             // Fewer blocks than the list holds
             vec![unsigned(block_count / 2)],
@@ -1180,21 +1189,169 @@ mod tests {
             assert!(!proven_ct.is_conformant(&ctx.conformance_params()));
 
             let gpu_proven_ct = ctx.move_to_gpu(&proven_ct).unwrap();
-            let expander = gpu_proven_ct
+            let err = gpu_proven_ct
                 .expand_without_verification(&ctx.cuda_ksk(), &ctx.streams)
-                .unwrap();
+                .err()
+                .expect("a list with inconsistent metadata must not be expanded");
+            assert!(
+                err.to_string().contains("its metadata describes"),
+                "unexpected error: {err}"
+            );
 
-            // Items may come out as errors or meaningless values, what matters is not panicking
+            gpu_expander.blocks_info = infos
+                .iter()
+                .map(|&data_kind| CudaCompactCiphertextListInfo {
+                    data_kind,
+                    ..valid_item_info.clone()
+                })
+                .collect();
+            let cpu_expander = gpu_expander.to_compact_ciphertext_list_expander(&ctx.streams);
+            assert_eq!(cpu_expander.len(), infos.len());
+            // An item whose blocks are not all in the list must give an error. The other items
+            // can give meaningless values, but no panic.
+            let expanded_block_count = gpu_expander.expanded_blocks.lwe_ciphertext_count().0;
             for (index, kind) in infos.iter().enumerate() {
-                if *kind == DataKind::Boolean {
-                    let _ = expander.get::<CudaBooleanBlock>(index, &ctx.streams);
+                let is_out_of_range =
+                    DataKind::total_block_count(&infos[..=index], ctx.pke_params.message_modulus)
+                        .map_or(true, |end| end > expanded_block_count);
+                let is_err = if *kind == DataKind::Boolean {
+                    cpu_expander.get::<BooleanBlock>(index).is_err()
                 } else {
-                    let _ = expan
```

#### Recent Merged Pull Requests:
- **PR #4363** (2026-12-10): chore(deps): bump serde to 1.0.230 (@nsarlin-zama)
- **PR #4361** (2026-12-10): Ns/chore/remove custom seeders (@nsarlin-zama)
- **PR #4360** (2026-12-09): feat(gpu): more memory size functions for otp (@agnesLeroy)
- **PR #4358** (2026-12-09): fix(test): remove boolean from noise check recorded rule (@SouchonTheo)
- **PR #4353** (2026-12-10): fix(gpu): rerand has a pbs on gpu (@agnesLeroy)
- **PR #4352** (2026-12-09): Am/chore/rerand has a pbs (@IceTDrinker)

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

## X. gpu): check the PBS order and the expander metadata and key in GPU compact list 

**RULE**:
When implementing operations in `tfhe/src/high_level_api/compact_list.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zama-ai/tfhe-rs. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4b601762`: gpu): check the PBS order and the expander metadata and key in GPU compact list expansion. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tfhe/src/high_level_api/compact_list.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            InnerCompactCiphertextListExpander::Cuda(inner) => {
                with_thread_local_cuda_streams_for_gpu_indexes(
                    inner.expanded_blocks.gpu_indexes(),
                    |streams| inner.get::<T>(index, streams),
                )
            }
                    with_thread_local_cuda_streams_for_gpu_indexes(
                        inner.expanded_blocks.gpu_indexes(),
                        |streams| inner.get_decompression_size_on_gpu(index, streams),
                    )
    /// A GPU expander can be read when the thread has no server key or a CPU server key: the items
    /// stay on the GPU of the expander, and the next operation moves them to the device of the key.
    #[test]
    #[cfg(feature = "gpu")]
    fn test_gpu_compact_list_expander_read_without_a_cuda_server_key() {
        let config = crate::ConfigBuilder::with_custom_parameters(
            PARAM_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
        )
        .use_dedicated_compact_public_key_parameters((
            PARAM_PKE_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
            PARAM_KEYSWITCH_MESSAGE_2_CARRY_2_KS_PBS_TUNIFORM_2M128,
        ))
        .build();

        let ck 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            InnerCompactCiphertextListExpander::Cuda(inner) => with_cuda_internal_keys(|keys| {
                let streams = &keys.streams;
                inner.get::<T>(index, streams)
            }),
                    with_cuda_internal_keys(|keys| {
                        let streams = &keys.streams;
                        inner.get_decompression_size_on_gpu(index, streams)
                    })
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4b601762` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
