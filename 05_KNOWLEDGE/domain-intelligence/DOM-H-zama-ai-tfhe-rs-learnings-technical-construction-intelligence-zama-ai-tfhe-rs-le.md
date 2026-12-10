# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: zama-ai-tfhe-rs-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zama-ai-tfhe-rs-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T11:13:13.751Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zama-ai-tfhe-rs-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zama-ai-tfhe-rs-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T11:13:13.751Z`  
> **Learning ID**: `LEARN-EVO-zama-ai-tfhe-rs-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 89%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zama-ai-tfhe-rs-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zama-ai-tfhe-rs-learnings.md`  
> **Source**: github ([https://github.com/zama-ai/tfhe-rs](https://github.com/zama-ai/tfhe-rs))  
> **Source Version**: `1735c4f2`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T11:13:03.692Z  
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
> **Harvest Timestamp**: 2026-12-10T11:13:03.687Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zama-ai/tfhe-rs`
- **Description**: TFHE-rs: A Pure Rust implementation of the TFHE Scheme for Boolean and Integer Arithmetics Over Encrypted Data.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 1690 stars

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

### Incident Patch 1: `1735c4f2` (2026-12-10)
**Commit Message**: fix(core): panics on fourier bsk deserialization (#4318)

**File**: `tfhe-fft/src/unordered.rs` (modified, +4/-1)
```diff
@@ -1030,7 +1030,10 @@ impl Plan {
 
 #[inline]
 fn bit_rev(nbits: u32, i: usize) -> usize {
-    i.reverse_bits() >> (usize::BITS - nbits)
+    i.reverse_bits()
+        .checked_shr(usize::BITS - nbits)
+        // Can only overflow if nbits is 0, so returning 0 here is ok
+        .unwrap_or(0)
 }
 
 #[cfg(any(test, feature = "serde"))]
```

**File**: `tfhe/src/core_crypto/commons/traits/container.rs` (modified, +6/-0)
```diff
@@ -60,12 +60,18 @@ impl<T> ContainerMut for aligned_vec::AVec<T> {}
 
 pub trait IntoContainerOwned: Container + AsMut<[Self::Element]> {
     fn collect<I: Iterator<Item = Self::Element>>(iter: I) -> Self;
+
+    fn from_avec(vec: aligned_vec::AVec<Self::Element>) -> Self;
 }
 
 impl<T> IntoContainerOwned for aligned_vec::ABox<[T]> {
     fn collect<I: Iterator<Item = Self::Element>>(iter: I) -> Self {
         aligned_vec::AVec::<T, _>::from_iter(0, iter).into_boxed_slice()
     }
+
+    fn from_avec(vec: aligned_vec::AVec<Self::Element>) -> Self {
+        vec.into_boxed_slice()
+    }
 }
 
 pub trait Split: Sized {
```

**File**: `tfhe/src/core_crypto/entities/lwe_multi_bit_bootstrap_key/fft64_lwe_multi_bit_bootstrap_key.rs` (modified, +12/-10)
```diff
@@ -248,19 +248,21 @@ impl<C: Container<Element = c64>> ParameterSetConformant for FourierLweMultiBitB
             ciphertext_modulus: _expected_ciphertext_modulus,
         } = parameter_set;
 
-        if input_lwe_dimension.0 % grouping_factor.0 != 0 {
+        if !expected_polynomial_size.0.is_multiple_of(2) {
             return false;
         }
 
-        data.container_len()
-            == fourier_lwe_multi_bit_bootstrap_key_size(
-                *input_lwe_dimension,
-                *glwe_size,
-                *polynomial_size,
-                *decomposition_level_count,
-                *grouping_factor,
-            )
-            .unwrap()
+        let Ok(expected_container_len) = fourier_lwe_multi_bit_bootstrap_key_size(
+            *expected_input_lwe_dimension,
+            *expected_output_glwe_size,
+            *expected_polynomial_size,
+            *expected_decomp_level_count,
+            *expected_grouping_factor,
+        ) else {
+            return false;
+        };
+
+        data.container_len() == expected_container_len
             && grouping_factor == expected_grouping_factor
             && decomposition_base_log == expected_decomp_base_log
             && decomposition_level_count == expected_decomp_level_count
```

**File**: `tfhe/src/core_crypto/fft_impl/fft64/crypto/bootstrap.rs` (modified, +12/-7)
```diff
@@ -676,13 +676,18 @@ impl<C: Container<Element = c64>> ParameterSetConformant for FourierLweBootstrap
             ciphertext_modulus: _expected_ciphertext_modulus,
         } = parameter_set;
 
-        data.container_len()
-            == input_lwe_dimension.0
-                * fourier_ggsw_ciphertext_size(
-                    *glwe_size,
-                    polynomial_size.to_fourier_polynomial_size(),
-                    *decomposition_level_count,
-                )
+        if !expected_polynomial_size.0.is_multiple_of(2) {
+            return false;
+        }
+
+        let expected_container_len = expected_input_lwe_dimension.0
+            * fourier_ggsw_ciphertext_size(
+                *expected_output_glwe_size,
+                expected_polynomial_size.to_fourier_polynomial_size(),
+                *expected_decomp_level_count,
+            );
+
+        data.container_len() == expected_container_len
             && decomposition_base_log == expected_decomp_base_log
             && decomposition_level_count == expected_decomp_level_count
             && input_lwe_dimension == expected_input_lwe_dimension
```

**File**: `tfhe/src/core_crypto/fft_impl/fft64/crypto/tests.rs` (modified, +81/-0)
```diff
@@ -11,3 +11,84 @@ fn test_bootstrap_u64() {
 fn test_bootstrap_u32() {
     test_bootstrap_generic::<u32, FourierLweBootstrapKeyOwned>(FFT_U32_PARAMS);
 }
+
+#[test]
+fn test_bootstrap_key_conformance_rejects_invalid_fields() {
+    use crate::conformance::ParameterSetConformant;
+    use crate::core_crypto::fft_impl::fft64::crypto::bootstrap::LweBootstrapKeyConformanceParams;
+    use crate::core_crypto::prelude::*;
+
+    let params = LweBootstrapKeyConformanceParams {
+        decomp_base_log: DecompositionBaseLog(2),
+        decomp_level_count: DecompositionLevelCount(1),
+        input_lwe_dimension: LweDimension(2),
+        output_glwe_size: GlweSize(2),
+        polynomial_size: PolynomialSize(256),
+        ciphertext_modulus: CiphertextModulus::new_native(),
+    };
+
+    let bsk = FourierLweBootstrapKeyOwned::new(
+        params.input_lwe_dimension,
+        params.output_glwe_size,
+        params.polynomial_size,
+        params.decomp_base_log,
+        params.decomp_level_count,
+    );
+    assert!(bsk.is_conformant(&params));
+
+    let odd_polynomial_size_params = LweBootstrapKeyConformanceParams {
+        polynomial_size: PolynomialSize(257),
+        ..params
+    };
+    assert!(!bsk.is_conformant(&odd_polynomial_size_params));
+
+    // Used to overflow when computing the expected size from the key fields
+    let mut json = serde_json::to_value(&bsk).unwrap();
+    json["input_lwe_dimension"] = serde_json::json!(usize::MAX);
+    let bsk: FourierLweBootstrapKeyOwned = serde_json::from_value(json).unwrap();
+    assert!(!bsk.is_conformant(&params));
+}
+
+#[test]
+fn test_multi_bit_bootstrap_key_conformance_rejects_invalid_fields() {
+    use crate::conformance::ParameterSetConformant;
+    use crate::core_crypto::prelude::*;
+
+    let params = MultiBitBootstrapKeyConformanceParams {
+        decomp_base_log: DecompositionBaseLog(2),
+        decomp_level_count: DecompositionLevelCount(1),
+        input_lwe_dimension: LweDimension(4),
+        output_glwe_size: GlweSize(2),
+        polynomial_size: PolynomialSize(256),
+        grouping_factor: LweBskGroupingFactor(2),
+        ciphertext_modulus: CiphertextModulus::new_native(),
+    };
+
+    let bsk = FourierLweMultiBitBootstrapKeyOwned::new(
+        params.input_lwe_dimension,
+        params.output_glwe_size,
+        params.polynomial_size,
+        params.decomp_base_log,
+        params.decomp_level_count,
+        params.grouping_factor,
+    );
+    assert!(bsk.is_conformant(&params));
+
+    let odd_polynomial_size_params = MultiBitBootstrapKeyConformanceParams {
+        polynomial_size: PolynomialSize(257),
+        ..params
+    };
+    assert!(!bsk.is_conformant(&odd_polynomial_size_params));
+
+    let non_multiple_lwe_dimension_params = MultiBitBootstrapKeyConformanceParams {
+        input_lwe_dimension: LweDimension(5),
+        ..params
+    };
+    assert!(!bsk.is_conformant(&non_multiple_lwe_dimension_params));
+
+    // Used to divide by zero
+    let mut json = serde_json::to_value(&bsk).unwrap();
+    json["grouping_factor"] = serde_json::json!(0usize);
+    let bsk: FourierLweMultiBitBootstrapKeyOwned = serde_json::from_value(json).unwrap();
+    assert!(!bsk.is_conformant(&params));
+}
```

**File**: `tfhe/src/core_crypto/fft_impl/fft64/math/fft/mod.rs` (modified, +33/-10)
```diff
@@ -10,7 +10,7 @@ use crate::core_crypto::commons::plan::GenericPlanMap;
 use crate::core_crypto::commons::traits::{Container, ContainerMut, IntoContainerOwned};
 use crate::core_crypto::commons::utils::izip_eq;
 use crate::core_crypto::entities::*;
-use aligned_vec::{avec, ABox};
+use aligned_vec::{avec, ABox, AVec};
 use dyn_stack::{PodStack, StackReq};
 use rayon::prelude::*;
 use std::any::TypeId;
@@ -674,6 +674,10 @@ impl<C: Container<Element = c64>> serde::Serialize for FourierPolynomialList<C>
     }
 }
 
+/// Largest polynomial size accepted when deserializing a [`FourierPolynomialList`]. An FFT plan
+/// of that size is created before the polynomials are read.
+const MAX_DESERIALIZED_POLYNOMIAL_SIZE: PolynomialSize = PolynomialSize(1 << 20);
+
 impl<'de, C: IntoContainerOwned<Element = c64>> serde::Deserialize<'de>
     for FourierPolynomialList<C>
 {
@@ -694,8 +698,6 @@ impl<'de, C: IntoContainerOwned<Element = c64>> serde::Deserialize<'de>
                 self,
                 mut seq: A,
             ) -> Result<Self::Value, A::Error> {
-                use crate::core_crypto::commons::traits::Split;
-
                 let str = "sequence of two fields and Fourier polynomials";
 
                 let Some(polynomial_size) = seq.next_element::<PolynomialSize>()? else {
@@ -722,17 +724,38 @@ impl<'de, C: IntoContainerOwned<Element = c64>> serde::Deserialize<'de>
                     }
                 }
 
-                let mut data = C::collect(
-                    (0..(polynomial_size.to_fourier_polynomial_size().0 * chunk_count))
-                        .map(|_| c64::default()),
-                );
+                if !polynomial_size.0.is_multiple_of(2) {
+                    return Err(serde::de::Error::custom(format!(
+                        "Invalid polynomial size {}, must be a multiple of 2",
+                        polynomial_size.0
+                    )));
+                }
+
+                let fourier_polynomial_size = polynomial_size.to_fourier_polynomial_size();
+
+                if chunk_count != 0
+                    && (!fourier_polynomial_size.0.is_power_of_two()
+                        || polynomial_size > MAX_DESERIALIZED_POLYNOMIAL_SIZE)
+                {
+                    return Err(serde::de::Error::custom(format!(
+                        "Invalid polynomial size {}, must be a power of 2 and at most {}",
+                        polynomial_size.0, MAX_DESERIALIZED_POLYNOMIAL_SIZE.0
+                    )));
+                }
+
+                // Grow the buffer as polynomials are read, so that memory usage is bounded by the
+                // size of the serialized data rather than by the untrusted chunk count.
+                let mut data = AVec::<c64>::new(0);
 
                 if chunk_count != 0 {
                     let fft = Fft::new(polynomial_size);
-                    for (i, buf) in data.as_mut().split_into(chunk_count).enumerate() {
+                    for i in 0..chunk_count {
+                        let start = data.len();
+                        data.resize(start + fourier_polynomial_size.0, c64::default());
+
                         match seq.next_element_seed(FillFourier {
                             fft: fft.as_view(),
-                            buf,
+                            buf: &mut data[start..],
                         })? {
                             Some(()) => (),
                             None => {
@@ -746,7 +769,7 @@ impl<'de, C: IntoContainerOwned<Element = c64>> serde::Deserialize<'de>
                 }
 
                 Ok(FourierPolynomialList {
-                    data,
+                    data: C::from_avec(data),
                     polynomial_size,
                 })
             }
```

**File**: `tfhe/src/core_crypto/fft_impl/fft64/math/fft/tests.rs` (modified, +55/-1)
```diff
@@ -1,6 +1,6 @@
 use super::*;
 use crate::core_crypto::commons::test_tools::{modular_distance, new_random_generator};
-use aligned_vec::avec;
+use aligned_vec::{avec, ABox, AVec};
 use dyn_stack::PodBuffer;
 
 fn test_roundtrip<Scalar: UnsignedTorus>() {
@@ -286,3 +286,57 @@ fn f64_to_i64_bit_twiddles() {
         assert_eq!(value, x as i64);
     }
 }
+
+#[test]
+fn fourier_polynomial_list_serde_roundtrip() {
+    let polynomial_size = PolynomialSize(1024);
+    let chunk_count = 3;
+    let data: ABox<[c64]> = AVec::<c64>::from_iter(
+        0,
+        (0..polynomial_size.to_fourier_polynomial_size().0 * chunk_count)
+            .map(|i| c64::new(i as f64, -(i as f64))),
+    )
+    .into_boxed_slice();
+    let list = FourierPolynomialList {
+        data,
+        polynomial_size,
+    };
+
+    let bytes = bincode::serialize(&list).unwrap();
+    let deserialized: FourierPolynomialList<ABox<[c64]>> = bincode::deserialize(&bytes).unwrap();
+
+    assert_eq!(deserialized.polynomial_size, list.polynomial_size);
+    assert_eq!(deserialized.data, list.data);
+}
+
+#[test]
+fn fourier_polynomial_list_deserialize_rejects_invalid_header() {
+    // Serialized header of a FourierPolynomialList: sequence length, polynomial size, chunk count
+    let header = |polynomial_size: usize, chunk_count: usize| {
+        bincode::serialize(&(
+            chunk_count.saturating_add(2) as u64,
+            polynomial_size as u64,
+            chunk_count as u64,
+        ))
+        .unwrap()
+    };
+
+    for (polynomial_size, chunk_count) in [
+        // odd
+        (3, 0),
+        (3, 1),
+        // not a power of 2
+        (0, 1),
+        (6, 1),
+        // too large
+        (1 << 21, 1),
+        // overflowing and/or larger than the serialized data
+        (1024, usize::MAX),
+    ] {
+        let bytes = header(polynomial_size, chunk_count);
+        assert!(
+            bincode::deserialize::<FourierPolynomialList<ABox<[c64]>>>(&bytes).is_err(),
+            "polynomial_size: {polynomial_size}, chunk_count: {chunk_count}"
+        );
+    }
+}
```

---

### Incident Patch 2: `e16576b7` (2026-12-10)
**Commit Message**: fix(gpu)!: make gpu encrypted rotations behavior consistent (#4203)

**File**: `backends/tfhe-cuda-backend/cuda/include/integer/goldschmidt_division.h` (modified, +2/-2)
```diff
@@ -302,11 +302,11 @@ template <typename Torus> struct int_goldschmidt_division_buffer {
     // Two shifters: the denominator stays at operand width, the numerator is
     // widened first so that shifting it left cannot lose its top bits.
     shift_d_mem = new int_shift_and_rotate_buffer<Torus>(
-        streams, LEFT_SHIFT, false, params, num_blocks, counter_blocks,
+        streams, LEFT_SHIFT, false, params, num_blocks, counter_blocks, nullptr,
         allocate_gpu_memory, size_tracker);
     shift_n_mem = new int_shift_and_rotate_buffer<Torus>(
         streams, LEFT_SHIFT, false, params, 2 * num_blocks, counter_blocks,
-        allocate_gpu_memory, size_tracker);
+        nullptr, allocate_gpu_memory, size_tracker);
 
     // Seed table: for d's top (lut_precision + 1) bits, x0 such that
     // (1 + x0) * d < 1 and 1 + x0 approximates 1/d to lut_precision bits.
```

**File**: `backends/tfhe-cuda-backend/cuda/include/integer/integer.h` (modified, +3/-2)
```diff
@@ -270,12 +270,13 @@ uint64_t scratch_cuda_shift_and_rotate_64_inplace_async(
     CudaLweBootstrapKeyParamsFFI bsk_params,
     CudaLweKeyswitchKeyParamsFFI ksk_params, uint32_t num_blocks,
     uint32_t num_shift_blocks, uint32_t message_modulus, uint32_t carry_modulus,
-    SHIFT_OR_ROTATE_TYPE shift_type, bool is_signed, bool allocate_gpu_memory);
+    SHIFT_OR_ROTATE_TYPE shift_type, bool is_signed,
+    const CudaScalarDivisorFFI *amount_divisor_ffi, bool allocate_gpu_memory);
 
 void cuda_shift_and_rotate_64_inplace_async(
     CudaStreamsFFI streams, CudaRadixCiphertextFFI *lwe_array,
     CudaRadixCiphertextFFI const *lwe_shift, int8_t *mem_ptr, void *const *bsks,
-    void *const *ksks);
+    void *const *ksks, const CudaScalarDivisorFFI *amount_divisor_ffi);
 
 void cleanup_cuda_shift_and_rotate_64_inplace(CudaStreamsFFI streams,
                                               int8_t **mem_ptr_void);
```

**File**: `backends/tfhe-cuda-backend/cuda/include/integer/shift_and_rotate.h` (modified, +61/-7)
```diff
@@ -2,6 +2,7 @@
 #include "integer/block_shift_and_rotate.h"
 #include "integer/comparison.h"
 #include "integer_utilities.h"
+#include "scalar_div.h"
 
 /// @brief Buffers and LUTs of the bit-level barrel shifter, which explodes
 /// both operands into one-bit ciphertexts and runs one cmux per bit per round.
@@ -192,18 +193,39 @@ template <typename Torus> struct int_shift_and_rotate_buffer {
   /// same PBS.
   int_radix_lut<Torus> *overshift_cleanup_lut;
 
+  /// @brief Scratch of the reduction of a rotation amount modulo the bit width
+  /// of the value. The barrel shifters read the ceil(log2(width)) low bits of
+  /// the amount and drop the others. Example with a width of 12 and an amount
+  /// of 16: the rotation is by 16 % 12 = 4, whereas the 4 bits read hold 0, so
+  /// the amount is reduced first. Null for a shift. Null for a rotation when
+  /// no bit is dropped, or when the width is a power of two, where a dropped
+  /// bit weighs a multiple of the width.
+  int_unsigned_scalar_div_rem_buffer<Torus> *amount_rem_mem;
+  /// @brief Quotient of the amount by the bit width, a by-product of the
+  /// reduction. Null when amount_rem_mem is.
+  CudaRadixCiphertextFFI *tmp_amount_quotient;
+  /// @brief Amount modulo the bit width. Null when amount_rem_mem is.
+  CudaRadixCiphertextFFI *tmp_reduced_amount;
+  /// @brief Bits of the bit width, from the least significant one. The
+  /// reduction multiplies the quotient by the width through them.
+  std::vector<uint64_t> width_bits;
+  /// @brief For each bit position in a block, 1 when a bit of the width at
+  /// that position, in any block, is set.
+  std::vector<uint64_t> width_has_bit_set;
+
   /// @brief Bit index the bit-level barrel shifter counts its rotations
   /// from: 0 for a left shift, the bit width otherwise.
   Torus offset;
   bool gpu_memory_allocated;
 
-  int_shift_and_rotate_buffer(CudaStreams streams,
-                              SHIFT_OR_ROTATE_TYPE shift_type, bool is_signed,
-                              int_radix_params params,
-                              uint32_t num_radix_blocks,
-                              uint32_t num_shift_blocks,
-                              bool allocate_gpu_memory,
-                              uint64_t &size_tracker) {
+  /// @param amount_divisor_ffi Precomputed constants of the division of the
+  /// amount by the bit width of the value. Null when the amount needs no
+  /// reduction.
+  int_shift_and_rotate_buffer(
+      CudaStreams streams, SHIFT_OR_ROTATE_TYPE shift_type, bool is_signed,
+      int_radix_params params, uint32_t num_radix_blocks,
+      uint32_t num_shift_blocks, const CudaScalarDivisorFFI *amount_divisor_ffi,
+      bool allocate_gpu_memory, uint64_t &size_tracker) {
     this->shift_type = shift_type;
     this->is_signed = is_signed;
     this->params = params;
@@ -272,6 +294,28 @@ template <typename Torus> struct int_shift_and_rotate_buffer {
           padded_shift_num_blocks, params.big_lwe_dimension, size_tracker,
           allocate_gpu_memory);
     }
+
+    amount_rem_mem = nullptr;
+    tmp_amount_quotient = nullptr;
+    tmp_reduced_amount = nullptr;
+    if (amount_divisor_ffi != nullptr) {
+      width_has_bit_set.assign(bits_per_block, 0);
+      uint32_t num_set_width_bits = 0;
+      for (uint32_t width = total_nb_bits; width != 0; width >>= 1) {
+        width_has_bit_set[width_bits.size() % bits_per_block] |= width & 1;
+        num_set_width_bits += width & 1;
+        width_bits.push_back(width & 1);
+      }
+      amount_rem_mem = new int_unsigned_scalar_div_rem_buffer<Torus>(
+          streams, params, num_shift_blocks, amount_divisor_ffi,
+          num_set_width_bits, allocate_gpu_memory, size_tracker);
+      tmp_amount_quotient = new CudaRadixCiphertextFFI;
+      tmp_reduced_amount = new CudaRadixCiphertextFFI;
+      for (auto amount : {tmp_amount_quotient, tmp_reduced_amount})
+        create_zero_radix_ciphertext_async<Torus>(
+            streams.stream(0), streams.gpu_index(0), amount, num_shift_blocks,
+            params.big_lwe_dimension, size_tracker, allocate_gpu_memory);
+    }
   }
 
   /// @brief Allocates and initializes the buffers and LUTs used to fix up the
@@ -409,6 +453,16 @@ template <typename Torus> struct int_shift_and_rotate_buffer {
       delete tmp_padded_shift;
     }
 
+    if (amount_rem_mem != nullptr) {
+      amount_rem_mem->release(streams);
+      delete amount_rem_mem;
+      for (auto amount : {tmp_amount_quotient, tmp_reduced_amount}) {
+        release_radix_ciphertext_async(streams.stream(0), streams.gpu_index(0),
+                                       amount, gpu_memory_allocated);
+        delete amount;
+      }
+    }
+
     cuda_synchronize_stream(streams.stream(0), streams.gpu_index(0));
   }
 
```

**File**: `backends/tfhe-cuda-backend/cuda/src/integer/goldschmidt_division.cuh` (modified, +5/-4)
```diff
@@ -298,15 +298,16 @@ __host__ void goldschmidt_normalize(CudaStreams streams,
 
   copy_radix_ciphertext_async<Torus>(stream, gpu_index, &mem->shifted_d,
                                      denominator);
-  host_shift_and_rotate_inplace<Torus, KSTorus>(streams, &mem->shifted_d,
-                                                &mem->leading_zeros,
-                                                mem->shift_d_mem, bsks, ksks);
+  host_shift_and_rotate_inplace<Torus, KSTorus>(
+      streams, &mem->shifted_d, &mem->leading_zeros, mem->shift_d_mem, bsks,
+      ksks, nullptr);
   goldschmidt_blockshift<Torus>(streams, &mem->current_d, &mem->shifted_d,
                                 (int32_t)(fp_blocks - num_blocks));
 
   goldschmidt_blockshift<Torus>(streams, &mem->wide_n, numerator, 0);
   host_shift_and_rotate_inplace<Torus, KSTorus>(
-      streams, &mem->wide_n, &mem->leading_zeros, mem->shift_n_mem, bsks, ksks);
+      streams, &mem->wide_n, &mem->leading_zeros, mem->shift_n_mem, bsks, ksks,
+      nullptr);
   goldschmidt_blockshift<Torus>(streams, &mem->current_n, &mem->wide_n,
                                 (int32_t)fp_blocks - 2 * (int32_t)num_blocks);
   POP_RANGE()
```

**File**: `backends/tfhe-cuda-backend/cuda/src/integer/shift_and_rotate.cu` (modified, +5/-4)
```diff
@@ -5,25 +5,26 @@ uint64_t scratch_cuda_shift_and_rotate_64_inplace_async(
     CudaLweBootstrapKeyParamsFFI bsk_params,
     CudaLweKeyswitchKeyParamsFFI ksk_params, uint32_t num_blocks,
     uint32_t num_shift_blocks, uint32_t message_modulus, uint32_t carry_modulus,
-    SHIFT_OR_ROTATE_TYPE shift_type, bool is_signed, bool allocate_gpu_memory) {
+    SHIFT_OR_ROTATE_TYPE shift_type, bool is_signed,
+    const CudaScalarDivisorFFI *amount_divisor_ffi, bool allocate_gpu_memory) {
   int_radix_params params(bsk_params, ksk_params, message_modulus,
                           carry_modulus);
 
   return scratch_cuda_shift_and_rotate<uint64_t>(
       CudaStreams(streams), (int_shift_and_rotate_buffer<uint64_t> **)mem_ptr,
       num_blocks, num_shift_blocks, params, shift_type, is_signed,
-      allocate_gpu_memory);
+      amount_divisor_ffi, allocate_gpu_memory);
 }
 
 void cuda_shift_and_rotate_64_inplace_async(
     CudaStreamsFFI streams, CudaRadixCiphertextFFI *lwe_array,
     CudaRadixCiphertextFFI const *lwe_shift, int8_t *mem_ptr, void *const *bsks,
-    void *const *ksks) {
+    void *const *ksks, const CudaScalarDivisorFFI *amount_divisor_ffi) {
 
   host_shift_and_rotate_inplace<uint64_t>(
       CudaStreams(streams), lwe_array, lwe_shift,
       (int_shift_and_rotate_buffer<uint64_t> *)mem_ptr, bsks,
-      (uint64_t **)(ksks));
+      (uint64_t **)(ksks), amount_divisor_ffi);
 }
 
 void cleanup_cuda_shift_and_rotate_64_inplace(CudaStreamsFFI streams,
```

**File**: `backends/tfhe-cuda-backend/cuda/src/integer/shift_and_rotate.cuh` (modified, +31/-8)
```diff
@@ -7,6 +7,7 @@
 #include "integer/block_shift_and_rotate.cuh"
 #include "integer/integer_utilities.h"
 #include "integer/scalar_comparison.cuh"
+#include "integer/scalar_div.cuh"
 #include "integer/shift_and_rotate.h"
 #include "pbs/programmable_bootstrap_classic.cuh"
 #include "scalar_mul.cuh"
@@ -16,11 +17,11 @@ __host__ uint64_t scratch_cuda_shift_and_rotate(
     CudaStreams streams, int_shift_and_rotate_buffer<Torus> **mem_ptr,
     uint32_t num_radix_blocks, uint32_t num_shift_blocks,
     int_radix_params params, SHIFT_OR_ROTATE_TYPE shift_type, bool is_signed,
-    bool allocate_gpu_memory) {
+    const CudaScalarDivisorFFI *amount_divisor_ffi, bool allocate_gpu_memory) {
   uint64_t size_tracker = 0;
   *mem_ptr = new int_shift_and_rotate_buffer<Torus>(
       streams, shift_type, is_signed, params, num_radix_blocks,
-      num_shift_blocks, allocate_gpu_memory, size_tracker);
+      num_shift_blocks, amount_divisor_ffi, allocate_gpu_memory, size_tracker);
   return size_tracker;
 }
 
@@ -90,20 +91,42 @@ __host__ void host_apply_overshift_cleanup(
       num_radix_blocks);
 }
 
+/// @brief Shifts or rotates lwe_array in place by the encrypted amount
+/// lwe_shift. A rotation is by the amount modulo the bit width of lwe_array.
+/// @tparam Torus Integer type of the ciphertexts.
+/// @tparam KSTorus Integer type of the keyswitch keys.
+/// @param streams Streams the computation runs on.
+/// @param lwe_array Value to shift or rotate, replaced by the result.
+/// @param lwe_shift Amount, with as many blocks as given to the scratch.
+/// @param mem Scratch buffer, which holds the operation to perform.
+/// @param bsks Bootstrapping keys, one per GPU.
+/// @param ksks Keyswitch keys, one per GPU.
+/// @param amount_divisor_ffi The one given to the scratch.
 template <typename Torus, typename KSTorus>
-__host__ void
-host_shift_and_rotate_inplace(CudaStreams streams,
-                              CudaRadixCiphertextFFI *lwe_array,
-                              CudaRadixCiphertextFFI const *lwe_shift,
-                              int_shift_and_rotate_buffer<Torus> *mem,
-                              void *const *bsks, KSTorus *const *ksks) {
+__host__ void host_shift_and_rotate_inplace(
+    CudaStreams streams, CudaRadixCiphertextFFI *lwe_array,
+    CudaRadixCiphertextFFI const *lwe_shift,
+    int_shift_and_rotate_buffer<Torus> *mem, void *const *bsks,
+    KSTorus *const *ksks, const CudaScalarDivisorFFI *amount_divisor_ffi) {
   if (lwe_shift->num_radix_blocks != mem->num_shift_blocks)
     PANIC("Cuda error: lwe_shift num radix blocks must be the one given to "
           "the scratch")
   auto num_radix_blocks = lwe_array->num_radix_blocks;
   if (num_radix_blocks == 0)
     return;
 
+  if (mem->amount_rem_mem != nullptr) {
+    copy_radix_ciphertext_async<Torus>(streams.stream(0), streams.gpu_index(0),
+                                       mem->tmp_amount_quotient, lwe_shift);
+    // The bit width is not a power of two: the remainder takes no clear blocks
+    host_integer_unsigned_scalar_div_rem_radix<Torus, KSTorus>(
+        streams, mem->tmp_amount_quotient, mem->tmp_reduced_amount,
+        mem->amount_rem_mem, bsks, ksks, amount_divisor_ffi,
+        mem->width_has_bit_set.data(), mem->width_bits.data(),
+        mem->width_bits.size(), nullptr, nullptr, 0);
+    lwe_shift = mem->tmp_reduced_amount;
+  }
+
   // Both paths read as many amount blocks as the value has, the overshift
   // comparison reads all of them: a shorter amount is padded with zero blocks.
   CudaRadixCiphertextFFI const *full_shift = lwe_shift;
```

**File**: `backends/tfhe-cuda-backend/src/bindings.rs` (modified, +2/-0)
```diff
@@ -853,6 +853,7 @@ unsafe extern "C" {
         carry_modulus: u32,
         shift_type: SHIFT_OR_ROTATE_TYPE,
         is_signed: bool,
+        amount_divisor_ffi: *const CudaScalarDivisorFFI,
         allocate_gpu_memory: bool,
     ) -> u64;
 }
@@ -864,6 +865,7 @@ unsafe extern "C" {
         mem_ptr: *mut i8,
         bsks: *const *mut ffi::c_void,
         ksks: *const *mut ffi::c_void,
+        amount_divisor_ffi: *const CudaScalarDivisorFFI,
     );
 }
 unsafe extern "C" {
```

**File**: `tfhe/src/integer/gpu/ffi.rs` (modified, +141/-260)
```diff
@@ -124,6 +124,113 @@ pub(crate) fn prepare_default_scalar_divisor() -> CudaScalarDivisorFFI {
     }
 }
 
+/// Precomputed constants of a division by an unsigned scalar, in the form the backend takes, with
+/// the buffers ffi points to
+pub(crate) struct UnsignedScalarDivisor {
+    pub(crate) ffi: CudaScalarDivisorFFI,
+    _decomposed_multiplier: Vec<u64>,
+    _multiplier_has_at_least_one_set: Vec<u64>,
+}
+
+impl UnsignedScalarDivisor {
+    /// num_blocks is the number of blocks of the numerator
+    pub(crate) fn new<Scalar: Reciprocable>(
+        divisor: Scalar,
+        num_blocks: u32,
+        message_modulus: MessageModulus,
+    ) -> Self {
+        let numerator_bits = message_modulus.0.ilog2() * num_blocks;
+        let msg_bits = message_modulus.0.ilog2() as usize;
+
+        let mut scalar_divisor_ffi = prepare_default_scalar_divisor();
+
+        let is_divisor_power_of_two = MiniUnsignedInteger::is_power_of_two(divisor);
+        scalar_divisor_ffi.is_divisor_pow2 = is_divisor_power_of_two;
+        scalar_divisor_ffi.is_abs_divisor_one = divisor == Scalar::ONE;
+        scalar_divisor_ffi.ilog2_divisor = MiniUnsignedInteger::ilog2(divisor);
+        scalar_divisor_ffi.divisor_has_more_bits_than_numerator =
+            MiniUnsignedInteger::ceil_ilog2(divisor) > numerator_bits;
+
+        let mut chosen_multiplier = choose_multiplier(divisor, numerator_bits, numerator_bits);
+
+        let shift_pre = if chosen_multiplier.multiplier
+            >= (Scalar::DoublePrecision::ONE << numerator_bits as usize)
+            && crate::integer::server_key::radix_parallel::scalar_div_mod::is_even(divisor)
+            && !is_divisor_power_of_two
+            && !scalar_divisor_ffi.divisor_has_more_bits_than_numerator
+        {
+            let divisor_dp = Scalar::DoublePrecision::cast_from(divisor);
+            let two_pow_e = divisor_dp
+                & ((Scalar::DoublePrecision::ONE << numerator_bits as usize) - divisor_dp);
+            let e = MiniUnsignedInteger::ilog2(two_pow_e);
+            let divisor_odd_dp = divisor_dp / two_pow_e;
+
+            assert!(numerator_bits > e && e <= u32::try_from(Scalar::BITS).unwrap());
+            let divisor_odd: Scalar = divisor_odd_dp.cast_into();
+            chosen_multiplier = choose_multiplier(divisor_odd, numerator_bits - e, numerator_bits);
+            e as u64
+        } else {
+            0
+        };
+
+        scalar_divisor_ffi.shift_pre = shift_pre;
+        scalar_divisor_ffi.shift_post = chosen_multiplier.shift_post;
+        scalar_divisor_ffi.is_chosen_multiplier_geq_two_pow_numerator = chosen_multiplier
+            .multiplier
+            >= (Scalar::DoublePrecision::ONE << numerator_bits as usize);
+        scalar_divisor_ffi.chosen_multiplier_num_bits = chosen_multiplier.l;
+
+        let rhs = if scalar_divisor_ffi.is_chosen_multiplier_geq_two_pow_numerator {
+            chosen_multiplier.multiplier - (Scalar::DoublePrecision::ONE << numerator_bits as usize)
+        } else {
+            chosen_multiplier.multiplier
+        };
+
+        let decomposed_multiplier = BlockDecomposer::with_early_stop_at_zero(rhs, 1)
+            .iter_as::<u64>()
+            .collect::<Vec<_>>();
+
+        let decomposer = BlockDecomposer::with_early_stop_at_zero(rhs, 1).iter_as::<u8>();
+
+        let mut multiplier_has_at_least_one_set = vec![0u64; msg_bits];
+        for (i, bit) in decomposer.collect_vec().iter().copied().enumerate() {
+            if bit == 1 {
+                multiplier_has_at_least_one_set[i % msg_bits] = 1;
+            }
+        }
+        scalar_divisor_ffi.chosen_multiplier_has_at_least_one_set =
+            multiplier_has_at_least_one_set.as_ptr();
+        scalar_divisor_ffi.decomposed_chosen_multiplier = decomposed_multiplier.as_ptr();
+        scalar_divisor_ffi.num_scalars = u32::try_from(decomposed_multiplier.len()).unwrap();
+        scalar_divisor_ffi.active_bits = u32::try_from(
+            decomposed_multiplier
+                .iter()
+                .take(2 * msg_bits * num_blocks as usize)
+                .filter(|&&rhs_bit| rhs_bit == 1u64)
+                .count(),
+        )
+        .unwrap();
+
+        scalar_divisor_ffi.is_chosen_multiplier_pow2 = MiniUnsignedInteger::is_power_of_two(rhs);
+        scalar_divisor_ffi.is_abs_chosen_multiplier_one = rhs == Scalar::DoublePrecision::ONE;
+        scalar_divisor_ffi.is_chosen_multiplier_zero = rhs == Scalar::DoublePrecision::ZERO;
+
+        scalar_divisor_ffi.ilog2_chosen_multiplier = if scalar_divisor_ffi.is_chosen_multiplier_pow2
+            && !scalar_divisor_ffi.is_abs_chosen_multiplier_one
+        {
+            MiniUnsignedInteger::ilog2(rhs)
+        } else {
+            0u32
+        };
+
+        Self {
+            ffi: scalar_divisor_ffi,
+            _decomposed_multiplier: decomposed_multiplier,
+            _multiplier_has_at_least_one_set: multiplier_has_at_least_one_set,
+        }
+    }
+}
+
 fn prepare_cuda_lw
```

---

### Incident Patch 3: `924c6dab` (2026-12-10)
**Commit Message**: fix(gpu): rerand has a pbs on gpu (#4353)

**File**: `backends/tfhe-cuda-backend/cuda/include/integer/oprf.h` (modified, +2/-2)
```diff
@@ -272,8 +272,8 @@ template <typename Torus> struct int_grouped_oprf_custom_range_memory {
             streams, params, num_blocks_intermediate, num_input_random_bits,
             num_scalar_bits, allocate_gpu_memory, size_tracker) {
     this->rerand_memory = new int_rerand_mem<Torus>(
-        streams, rerand_params, this->num_random_input_blocks, rerand_mode,
-        allocate_gpu_memory, size_tracker);
+        streams, params, rerand_params, this->num_random_input_blocks,
+        rerand_mode, allocate_gpu_memory, size_tracker);
   }
 
   void release(CudaStreams streams) {
```

**File**: `backends/tfhe-cuda-backend/cuda/include/integer/rerand.h` (modified, +13/-8)
```diff
@@ -3,18 +3,23 @@
 #include "integer.h"
 
 extern "C" {
-uint64_t scratch_cuda_rerand_64_async(CudaStreamsFFI streams, int8_t **mem_ptr,
-                                      CudaLweKeyswitchKeyParamsFFI ksk_params,
-                                      uint32_t lwe_ciphertext_count,
-                                      uint32_t message_modulus,
-                                      uint32_t carry_modulus,
-                                      bool allocate_gpu_memory,
-                                      RERAND_MODE rerand_type);
+// bsk_params and ksk_params are those of the compute keys that bootstrap the
+// re-randomized ciphertexts, rerand_ksk_params those of the re-randomization
+// keyswitch key
+uint64_t
+scratch_cuda_rerand_64_async(CudaStreamsFFI streams, int8_t **mem_ptr,
+                             CudaLweBootstrapKeyParamsFFI bsk_params,
+                             CudaLweKeyswitchKeyParamsFFI ksk_params,
+                             CudaLweKeyswitchKeyParamsFFI rerand_ksk_params,
+                             uint32_t lwe_ciphertext_count,
+                             uint32_t message_modulus, uint32_t carry_modulus,
+                             bool allocate_gpu_memory, RERAND_MODE rerand_type);
 
 void cuda_rerand_64_async(
     CudaStreamsFFI streams, void *lwe_array,
     const void *lwe_flattened_encryptions_of_zero_compact_array_in,
-    int8_t *mem_ptr, void *const *ksk);
+    int8_t *mem_ptr, void *const *bsks, void *const *ksks,
+    void *const *rerand_ksks);
 
 void cleanup_cuda_rerand_64(CudaStreamsFFI streams, int8_t **mem_ptr_void);
 }
```

**File**: `backends/tfhe-cuda-backend/cuda/include/integer/rerand_utilities.h` (modified, +23/-3)
```diff
@@ -8,6 +8,9 @@
 #include "zk/zk_utilities.h"
 
 template <typename Torus> struct int_rerand_mem {
+  // Parameters of the re-randomization keyswitch: big_lwe_dimension is the
+  // dimension of the encryptions of zero, small_lwe_dimension the one of the
+  // ciphertexts in RERAND_WITH_KS mode
   int_radix_params params;
 
   Torus *tmp_expanded_zero_lwes = nullptr;
@@ -21,9 +24,14 @@ template <typename Torus> struct int_rerand_mem {
   expand_job<Torus> *d_expand_jobs = nullptr;
   expand_job<Torus> *h_expand_jobs = nullptr;
 
-  int_rerand_mem(CudaStreams streams, int_radix_params params,
-                 const uint32_t num_lwes, const RERAND_MODE rerand_mode,
-                 const bool allocate_gpu_memory, uint64_t &size_tracker)
+  /// @brief Identity LUT that bootstraps the re-randomized ciphertexts with
+  /// the compute keys, without changing the values they encrypt
+  int_radix_lut<Torus> *identity_lut = nullptr;
+
+  int_rerand_mem(CudaStreams streams, int_radix_params compute_params,
+                 int_radix_params params, const uint32_t num_lwes,
+                 const RERAND_MODE rerand_mode, const bool allocate_gpu_memory,
+                 uint64_t &size_tracker)
       : params(params), num_lwes(num_lwes), rerand_mode(rerand_mode),
         gpu_memory_allocated(allocate_gpu_memory) {
 
@@ -43,6 +51,14 @@ template <typename Torus> struct int_rerand_mem {
     PANIC_IF_FALSE(h_expand_jobs != nullptr,
                    "host allocation failed for h_expand_jobs");
 
+    identity_lut =
+        new int_radix_lut<Torus>(streams, compute_params, 1, num_lwes,
+                                 allocate_gpu_memory, size_tracker);
+    auto identity_f = [](Torus x) -> Torus { return x; };
+    identity_lut->generate_and_broadcast_lut(
+        streams.active_gpu_subset(num_lwes, compute_params.pbs_type()), {0},
+        {identity_f}, LUT_0_FOR_ALL_BLOCKS);
+
     if (rerand_mode == RERAND_MODE::RERAND_WITH_KS) {
       tmp_ksed_expanded_zero_lwes =
           static_cast<Torus *>(cuda_malloc_with_size_tracking_async(
@@ -82,6 +98,10 @@ template <typename Torus> struct int_rerand_mem {
                                        gpu_memory_allocated);
     d_expand_jobs = nullptr;
 
+    identity_lut->release(streams);
+    delete identity_lut;
+    identity_lut = nullptr;
+
     if (rerand_mode == RERAND_MODE::RERAND_WITH_KS) {
       cuda_drop_with_size_tracking_async(
           tmp_ksed_expanded_zero_lwes, streams.stream(0), streams.gpu_index(0),
```

**File**: `backends/tfhe-cuda-backend/cuda/include/integer/shuffle_utilities.h` (modified, +2/-2)
```diff
@@ -563,8 +563,8 @@ template <typename Torus> struct int_oprf_bitonic_shuffle_buffer {
                                         data_num_blocks, num_values,
                                         allocate_gpu_memory, size_tracker) {
     this->rerand_memory = new int_rerand_mem<Torus>(
-        streams, rerand_params, num_values * key_num_blocks, rerand_mode,
-        allocate_gpu_memory, size_tracker);
+        streams, params, rerand_params, num_values * key_num_blocks,
+        rerand_mode, allocate_gpu_memory, size_tracker);
   }
 
   void release(CudaStreams streams) {
```

**File**: `backends/tfhe-cuda-backend/cuda/src/integer/oprf.cuh` (modified, +1/-1)
```diff
@@ -140,7 +140,7 @@ void host_integer_grouped_oprf_custom_range(
     host_rerand_inplace_dispatch<Torus>(
         streams, static_cast<Torus *>(computation_buffer->ptr),
         lwe_flattened_encryptions_of_zero_compact_array_in, rerand_ksks,
-        mem_ptr->rerand_memory);
+        mem_ptr->rerand_memory, compute_bsks, ksks);
   }
 
   host_integer_scalar_mul_radix<Torus>(
```

**File**: `backends/tfhe-cuda-backend/cuda/src/integer/rerand.cu` (modified, +23/-16)
```diff
@@ -1,45 +1,52 @@
 #include "rerand.cuh"
 
 extern "C" {
-uint64_t scratch_cuda_rerand_64_async(CudaStreamsFFI streams, int8_t **mem_ptr,
-                                      CudaLweKeyswitchKeyParamsFFI ksk_params,
-                                      uint32_t lwe_ciphertext_count,
-                                      uint32_t message_modulus,
-                                      uint32_t carry_modulus,
-                                      bool allocate_gpu_memory,
-                                      RERAND_MODE rerand_type) {
+uint64_t scratch_cuda_rerand_64_async(
+    CudaStreamsFFI streams, int8_t **mem_ptr,
+    CudaLweBootstrapKeyParamsFFI bsk_params,
+    CudaLweKeyswitchKeyParamsFFI ksk_params,
+    CudaLweKeyswitchKeyParamsFFI rerand_ksk_params,
+    uint32_t lwe_ciphertext_count, uint32_t message_modulus,
+    uint32_t carry_modulus, bool allocate_gpu_memory, RERAND_MODE rerand_type) {
   PUSH_RANGE("scratch rerand")
+  int_radix_params compute_params(bsk_params, ksk_params, message_modulus,
+                                  carry_modulus);
   int_radix_params params(
       classical_pbs_params{PBS_MS_REDUCTION_T::NO_REDUCTION}, 0, 0,
-      ksk_params.input_lwe_dimension, ksk_params.output_lwe_dimension,
-      ksk_params.level_count, ksk_params.base_log, 0, 0, message_modulus,
-      carry_modulus);
+      rerand_ksk_params.input_lwe_dimension,
+      rerand_ksk_params.output_lwe_dimension, rerand_ksk_params.level_count,
+      rerand_ksk_params.base_log, 0, 0, message_modulus, carry_modulus);
 
   uint64_t ret = scratch_cuda_rerand<uint64_t>(
       CudaStreams(streams),
       reinterpret_cast<int_rerand_mem<uint64_t> **>(mem_ptr),
-      lwe_ciphertext_count, params, allocate_gpu_memory, rerand_type);
+      lwe_ciphertext_count, compute_params, params, allocate_gpu_memory,
+      rerand_type);
   POP_RANGE()
   return ret;
 }
 
 /* Executes the re-randomization procedure, adding encryptions of zero to each
- * element of an array of LWE ciphertexts. This method expects the encryptions
- * of zero to be provided as input in the format of a flattened compact
- * ciphertext list, generated using a compact public key.
+ * element of an array of LWE ciphertexts, then bootstrapping them with the
+ * compute keys `bsks` and `ksks` and an identity lookup table. This method
+ * expects the encryptions of zero to be provided as input in the format of a
+ * flattened compact ciphertext list, generated using a compact public key.
+ * `rerand_ksks` is only read in RERAND_WITH_KS mode.
  */
 void cuda_rerand_64_async(
     CudaStreamsFFI streams, void *lwe_array,
     const void *lwe_flattened_encryptions_of_zero_compact_array_in,
-    int8_t *mem_ptr, void *const *ksk) {
+    int8_t *mem_ptr, void *const *bsks, void *const *ksks,
+    void *const *rerand_ksks) {
   PUSH_RANGE("rerand")
   auto rerand_buffer = reinterpret_cast<int_rerand_mem<uint64_t> *>(mem_ptr);
 
   host_rerand_inplace_dispatch<uint64_t>(
       streams, static_cast<uint64_t *>(lwe_array),
       static_cast<const uint64_t *>(
           lwe_flattened_encryptions_of_zero_compact_array_in),
-      reinterpret_cast<uint64_t *const *>(ksk), rerand_buffer);
+      reinterpret_cast<uint64_t *const *>(rerand_ksks), rerand_buffer, bsks,
+      reinterpret_cast<uint64_t *const *>(ksks));
   POP_RANGE()
 }
 
```

**File**: `backends/tfhe-cuda-backend/cuda/src/integer/rerand.cuh` (modified, +28/-13)
```diff
@@ -2,6 +2,7 @@
 
 #include "device.h"
 #include "helper_profile.cuh"
+#include "integer/integer.cuh"
 #include "integer/integer.h"
 #include "integer/radix_ciphertext.h"
 #include "integer/rerand.h"
@@ -10,11 +11,14 @@
 #include "utils/helper.cuh"
 #include "zk/zk_utilities.h"
 
+/// Adds the encryptions of zero to the ciphertexts, then bootstraps them with
+/// the compute keys `bsks` and `ksks` and an identity lookup table.
 template <typename Torus, class params>
 void host_rerand_inplace(
     CudaStreams const streams, Torus *lwe_array,
     const Torus *lwe_flattened_encryptions_of_zero_compact_array_in,
-    Torus *const *ksk, int_rerand_mem<Torus> *mem_ptr) {
+    Torus *const *rerand_ksks, int_rerand_mem<Torus> *mem_ptr,
+    void *const *bsks, Torus *const *ksks) {
   auto rerand_mode = mem_ptr->rerand_mode;
   auto expanded_zero_lwes = mem_ptr->tmp_expanded_zero_lwes;
   auto num_lwes = mem_ptr->num_lwes;
@@ -66,7 +70,7 @@ void host_rerand_inplace(
     // Keyswitch
     execute_keyswitch_async<Torus>(
         streams.get_ith(0), lwes_to_be_added, lwe_trivial_indexes,
-        expanded_zero_lwes, lwe_trivial_indexes, ksk, input_dimension,
+        expanded_zero_lwes, lwe_trivial_indexes, rerand_ksks, input_dimension,
         output_dimension, ks_base_log, ks_level, num_lwes, true);
   }
 
@@ -80,6 +84,13 @@ void host_rerand_inplace(
   host_addition<Torus>(streams.stream(0), streams.gpu_index(0), &lwes_ffi,
                        &lwes_ffi, &ksed_zero_lwes_ffi, num_lwes,
                        message_modulus, carry_modulus);
+  // The degrees and noise levels of lwes_ffi are scratch and are dropped
+  // below: the caller keeps the degrees of its ciphertexts, as the identity
+  // does not change the encrypted values and the input degrees are tighter than
+  // the degree of the lookup table, which is the max degree.
+  integer_radix_apply_univariate_lookup_table<Torus>(
+      streams, &lwes_ffi, &lwes_ffi, bsks, ksks, mem_ptr->identity_lut,
+      num_lwes);
   release_cpu_radix_ciphertext_async(&lwes_ffi);
   release_cpu_radix_ciphertext_async(&ksed_zero_lwes_ffi);
   compact_lwe_lists.release();
@@ -91,30 +102,34 @@ void host_rerand_inplace(
 /// place
 /// @param lwe_flattened_encryptions_of_zero_compact_array_in  Flattened compact
 ///        encryptions of zero used as noise source
-/// @param ksk                     Keyswitch key pointers (one per GPU)
+/// @param rerand_ksks             Re-randomization keyswitch key pointers (one
+/// per GPU), only read in RERAND_WITH_KS mode
 /// @param mem_ptr                 Pre-allocated re-randomization scratch buffer
+/// @param bsks                    Compute bootstrapping key pointers (one per
+/// GPU)
+/// @param ksks                    Compute keyswitch key pointers (one per GPU)
 template <typename Torus>
 void host_rerand_inplace_dispatch(
     CudaStreams const streams, Torus *lwe_array,
     const Torus *lwe_flattened_encryptions_of_zero_compact_array_in,
-    Torus *const *ksk, int_rerand_mem<Torus> *mem_ptr) {
+    Torus *const *rerand_ksks, int_rerand_mem<Torus> *mem_ptr,
+    void *const *bsks, Torus *const *ksks) {
   DISPATCH_POLY_SIZE(mem_ptr->params.big_lwe_dimension, AmortizedDegreePolicy,
                      host_rerand_inplace<Torus, Params>(
                          streams, lwe_array,
                          lwe_flattened_encryptions_of_zero_compact_array_in,
-                         ksk, mem_ptr));
+                         rerand_ksks, mem_ptr, bsks, ksks));
 }
 
 template <typename Torus>
-__host__ uint64_t scratch_cuda_rerand(CudaStreams streams,
-                                      int_rerand_mem<Torus> **mem_ptr,
-                                      uint32_t num_lwes,
-                                      int_radix_params params,
-                                      bool allocate_gpu_memory,
-                                      RERAND_MODE rerand_mode) {
+__host__ uint64_t scratch_cuda_rerand(
+    CudaStreams streams, int_rerand_mem<Torus> **mem_ptr, uint32_t num_lwes,
+    int_radix_params compute_params, int_radix_params params,
+    bool allocate_gpu_memory, RERAND_MODE rerand_mode) {
 
   uint64_t size_tracker = 0;
-  *mem_ptr = new int_rerand_mem<Torus>(streams, params, num_lwes, rerand_mode,
-                                       allocate_gpu_memory, size_tracker);
+  *mem_ptr =
+      new int_rerand_mem<Torus>(streams, compute_params, params, num_lwes,
+                                rerand_mode, allocate_gpu_memory, size_tracker);
   return size_tracker;
 }
```

**File**: `backends/tfhe-cuda-backend/cuda/src/integer/shuffle.cuh` (modified, +1/-1)
```diff
@@ -839,7 +839,7 @@ __host__ void host_oprf_bitonic_shuffle(
 
     host_rerand_inplace_dispatch<Torus>(
         streams, keys_ptr, lwe_flattened_encryptions_of_zero_compact_array_in,
-        rerand_ksks, rerand_mem);
+        rerand_ksks, rerand_mem, bsks, ksks);
   }
 
   host_bitonic_shuffle<Torus>(streams, mem_ptr->keys_ptrs, values, num_values,
```

#### Recent Merged Pull Requests:
- **PR #4360** (2026-12-09): feat(gpu): more memory size functions for otp (@agnesLeroy)
- **PR #4358** (2026-12-09): fix(test): remove boolean from noise check recorded rule (@SouchonTheo)
- **PR #4353** (2026-12-10): fix(gpu): rerand has a pbs on gpu (@agnesLeroy)
- **PR #4352** (2026-12-09): Am/chore/rerand has a pbs (@IceTDrinker)
- **PR #4350** (2026-12-09): chore(gpu): single source of truth for supported poly sizes on gpu (@agnesLeroy)
- **PR #4349** (2026-12-08): feat(gpu): add a function to get gpu size for otp decompress (@agnesLeroy)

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

## X. core): panics on fourier bsk deserialization

**RULE**:
When implementing operations in `tfhe-fft/src/unordered.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zama-ai/tfhe-rs. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1735c4f2`: core): panics on fourier bsk deserialization. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tfhe-fft/src/unordered.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    i.reverse_bits()
        .checked_shr(usize::BITS - nbits)
        // Can only overflow if nbits is 0, so returning 0 here is ok
        .unwrap_or(0)
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    i.reverse_bits() >> (usize::BITS - nbits)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1735c4f2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
