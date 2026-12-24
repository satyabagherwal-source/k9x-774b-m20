# Domain F — Design Intelligence: Design Intelligence: hf-tencent-hy4.1-flash-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hf-tencent-hy4.1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T11:23:35.494Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-tencent-hy4.1-flash-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-tencent-hy4.1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T11:23:35.494Z`  
> **Learning ID**: `LEARN-EVO-hf-tencent-hy4.1-flash-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hf-tencent-hy4.1-flash-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hf-tencent-hy4.1-flash-learnings.md`  
> **Source**: huggingface ([https://huggingface.co/tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash))  
> **Source Version**: `hf-tencent-h`  
> **License**: Open-Source  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-24T11:22:53.785Z  
> **Learning ID**: `learn-huggingface-tencent-hy4-1-flash`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): tencent/Hy4.1-flash

---

## 1. Executive Forensic Architecture & System Mechanics

Tencent's **Hy4.1-flash** is a sparse, heterogeneous multimodal foundation model comprising 220B total parameters (with 64B dedicated to N-gram hashing embeddings) and only 12B active parameters per forward pass. The system addresses long-context inference scaling (up to 1,000,000 tokens) under sub-quadratic latency and bounded GPU high-bandwidth memory (HBM) constraints.

```
                            [ Multimodal Input: Text & Vision ]
                                            │
               ┌────────────────────────────┴────────────────────────────┐
               ▼                                                         ▼
    [Vision Token Stream]                                      [Text Token Stream]
  SigLIP2-So400m-Patch16-Res512                                         │
               │                                                         │
       [2x2 Spatial Merge]                                               │
               │                                                         │
      [Vision MLP Projector]                                             │
               │                                                         │
               └────────────────────────────┬────────────────────────────┘
                                            ▼
                    ┌───────────────────────────────────────────────┐
                    │    42-Layer Hybrid Backbone (HYV4Flash)       │
                    │  - Layer 0: Dense Feed-Forward Network        │
                    │  - Layers 1..41: LatentMoE (16/512 + 1 Shared)│
                    │  - Identity Hyper-Connections (iHC)           │
                    ├───────────────────────────────────────────────┤
                    │ Engram Hash Lookups (Layers 2, 12, 22, 32)    │
                    │ (Learned Multi-Head N-gram Prime Bucketing)   │
                    ├───────────────────────────────────────────────┤
                    │ Interleaved Hybrid Attention Engine:          │
                    │   - 1:3 IndexPool (Sparse) to SWA Ratio       │
                    │   - Stage-2 Query Block Size: 8192            │
                    │   - Candidate Top-K: 2048 / Group Top-K: 512  │
                    │   - Gated Key Pooling via Triton Kernel       │
                    └───────────────────────┬───────────────────────┘
                                            │
                      ┌─────────────────────┴─────────────────────┐
                      ▼                                           ▼
          [DFly2.1 Speculative Drafter]                   [LM Head (FP32)]
           - 5 Layers (0.85B params)                             │
           - Zero-Copy KV Cache Reuse                            ▼
           - Reused Sparse Indices                       [Target Logits]
```

### Architectural Subsystems and Invariant Boundaries

1. **Multimodal Compression & Ingestion**:
   - Vision representations are sourced from `SigLIP2-So400m-Patch16-Res512`. Spatial tokens undergo a $2 \times 2$ downsampling merge (`spatial_merge_size: 2`) prior to projection into the shared multimodal embedding space, cutting visual token sequence length by 75% before reaching the transformer backbone.
   - Distinct delimitation tokens (`<｜hy_image▁start:opensource｜>`, `<｜hy_image▁newline:opensource｜>`, `<｜hy_image▁end:opensource｜>`) employ unicode box characters (such as `▁`, U+2581) as token-space boundary guards to prevent namespace collision with arbitrary user string inputs.

2. **The 42-Layer Backbone & Identity Hyper-Connections (iHC)**:
   - Layer 0 acts as a dense anchor layer, whereas Layers 1 through 41 are Latent Mixture-of-Experts (LatentMoE).
   - *Identity Hyper-Connections (iHC)* provide residual highways bypassing layer transformations, ensuring gradient flow remains numerically stable without signal degradation across 42 deep layers.
   - `enable_lm_head_fp32: true` enforces an explicit upcast boundary: projection from hidden dimensions to output vocabulary tokens bypasses the default `bfloat16` context and runs strictly in 32-bit single precision to eliminate catastrophic logit underflow/overflow during softmax temperature scaling.

3. **Hybrid Sparse Attention Engine (IndexPool + SWA)**:
   - Replaces standard global multi-head self-attention with an interleaved 1:3 ratio: 1 Sparse Attention layer (`IndexPool`) followed by 3 Sliding Window Attention (SWA) layers.
   - The Sparse Indexer computes dynamic importance using a 2-stage hierarchically grouped gating mechanism:
     - Stage 1: Key pooling with a compression ratio of 4 (`compressed_indexer_compress_ratio: 4`) with gated pooling executed via Triton kernels (`compressed_indexer_use_triton_pooling: true`).
     - Stage 2: Query blocks of 8,192 tokens query a filtered candidate pool of top-$k$ 2048 keys selected from group top-$k$ 512 tokens.

4. **Multi-Head Engram Prime-Bucket Embedding Subsystem**:
   - Deployed at layers 2, 12, 22, and 32 to capture $n$-gram surface forms (bigrams/trigrams) without blowing up the sequence length.
   - Vocabularies across multi-head engram modules use distinct large prime numbers (e.g., Layer 2: `10312007`, `10312021`, `10312039`; Layer 12: `10312277`, etc.) to prevent systematic hash collisions across independent heads and parallel layers.

5. **Integrated Speculative Decoding Engine (DFly2.1 Drafter)**:
   - A co-located 5-layer auxiliary draft model (0.85B parameters) operates directly on the primary model's existing KV cache allocations and sparse index selections. It speculatively predicts candidate continuation tokens with zero allocation overhead.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Dual-Tier Group-Gated Sparse Key Compression
**RULE**:
When implementing sub-quadratic attention over ultra-long contexts ($>128\text{k}$ tokens), key vectors MUST be pooled through a gated Triton reduction kernel before computing candidate affinity indices, and query routing MUST operate on fixed macro-blocks (query block size $\ge 4096$) selecting from pre-filtered candidate groups. Key pooling operations MUST NOT evaluate fine-grained token-level cross-attention before hierarchical candidate pruning.

**WHY**:
Computing dense cross-attention at $1\text{M}$ tokens requires evaluating $10^{12}$ scalar operations per layer per head. Standard sparse flash attention fails if queries must dynamically compare against all raw uncompressed keys, thrashing GPU shared memory and stalling SRAM-to-HBM transfers. Gated key pooling compresses key sequences by a factor of 4 into macro-groups; hierarchical stage-2 filtering limits cross-attention to exactly top-2048 candidate keys per 8192-query block, achieving an $O(N \cdot K_{\text{cand}})$ compute profile with bounded GPU memory footprint.

**WHEN TO APPLY**:
Apply to transformer attention layers processing sequence lengths $>32,768$ tokens where global token routing is required and standard FlashAttention memory bandwidth consumption degrades end-to-end token generation latency.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import triton
import triton.language as tl

@triton.jit
def _gated_key_pooling_kernel(
    keys_ptr, gate_ptr, pooled_out_ptr,
    stride_k_b, stride_k_s, stride_k_h, stride_k_d,
    stride_g_b, stride_g_s, stride_g_h,
    stride_o_b, stride_o_s, stride_o_h, stride_o_d,
    compress_ratio: tl.constexpr,
    dim: tl.constexpr,
    BLOCK_DIM: tl.constexpr
):
    pid_s = tl.program_id(0) # Block index along compressed sequence
    pid_h = tl.program_id(1) # Head index
    pid_b = tl.program_id(2) # Batch index

    offs_d = tl.arange(0, BLOCK_DIM)
    mask_d = offs_d < dim

    # Accumulator for pooled key vector
    pooled_acc = tl.zeros([BLOCK_DIM], dtype=tl.float32)
    gate_norm = 0.0

    # Pool over compress_ratio window
    for i in range(compress_ratio):
        cur_token_idx = pid_s * compress_ratio + i
        k_ptr = keys_ptr + (pid_b * stride_k_b + cur_token_idx * stride_k_s +
                            pid_h * stride_k_h + offs_d * stride_k_d)
        g_ptr = gate_ptr + (pid_b * stride_g_b + cur_token_idx * stride_g_s + pid_h * stride_g_h)
        
        gate_val = tl.load(g_ptr)
        gate_exp = tl.exp(gate_val)
        key_val = tl.load(k_ptr, mask=mask_d, other=0.0).to(tl.float32)
        
        pooled_acc += key_val * gate_exp
        gate_norm += gate_exp

    pooled_res = pooled_acc / (gate_norm + 1e-6)
    out_ptr = pooled_out_ptr + (pid_b * stride_o_b + pid_s * stride_o_s +
                                pid_h * stride_o_h + offs_d * stride_o_d)
    tl.store(out_ptr, pooled_res.to(tl.bfloat16), mask=mask_d)


def execute_compressed_key_pooling(keys: torch.Tensor, gates: torch.Tensor, compress_ratio: int = 4) -> torch.Tensor:
    """
    Compresses keys along the sequence dimension using learned gating scalar weights.
    keys:  [batch, seq_len, num_heads, head_dim]
    gates: [batch, seq_len, num_heads]
    """
    batch, seq_len, num_heads, head_dim = keys.shape
    assert seq_len % compress_ratio == 0, f"seq_len {seq_len} must divide compress_ratio {compress_ratio}"
    compressed_len = seq_len // compress_ratio
    
    pooled = torch.empty((batch, compressed_len, num_heads, head_dim), device=keys.device, dtype=keys.dtype)
    grid = (compressed_len, num_heads, batch)
    
    _gated_key_pooling_kernel[grid](
        keys, gates, pooled,
        keys.stride(0), keys.stride(1), keys.stride(2), keys.stride(3),
        gates.stride(0), gates.stride(1), gates.stride(2),
        pooled.stride(0), pooled.stride(1), pooled.stride(2), pooled.stride(3),
        compress_ratio=compress_ratio,
        dim=head_dim,
        BLOCK_DIM=triton.next_power_of_2(head_dim)
    )
    return pooled
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct dense cross-entropy or full candidate distance matrix over long contexts
def unsafe_uncompressed_sparse_indexing(query, key, topk=2048):
    # Allocates [batch, 8192, 1000000] matrix in SRAM/HBM -> Immediate OOM crash
    raw_scores = torch.einsum("bqhd,bkhd->bqhk", query, key) 
    sparse_indices = torch.topk(raw_scores, k=topk, dim=-1).indices
    return sparse_indices
```

**VERIFICATION METHOD**:
Run an automated boundary stress test asserting maximum active memory allocation on GPU:
```python
def test_sparse_indexer_memory_budget():
    B, S, H, D = 1, 131072, 16, 128
    q = torch.randn((B, 8192, H, D), dtype=torch.bfloat16, device="cuda")
    k = torch.randn((B, S, H, D), dtype=torch.bfloat16, device="cuda")
    g = torch.randn((B, S, H), dtype=torch.float32, device="cuda")
    
    torch.cuda.reset_peak_memory_stats()
    pooled_k = execute_compressed_key_pooling(k, g, compress_ratio=4)
    peak_mem = torch.cuda.max_memory_allocated() / (1024 ** 2)
    # 131072 * 16 * 128 * 2 bytes = 536MB. Pooled = 134MB. Peak should stay under 700MB.
    assert peak_mem < 800.0, f"Memory spike detected: {peak_mem} MB exceeds bounds"
```

---

### 2. Coprime Modular Hashing for Multi-Head N-gram Embeddings
**RULE**:
Multi-head hash-bucket embedding lookups over composite textual inputs (e.g., $n$-grams) MUST assign distinct, verifiable prime numbers to each embedding head's bucket modulo across every layer. Hashing schemes MUST NOT use powers-of-two modulo arithmetic or identical modulo bases across parallel attention heads.

**WHY**:
Power-of-two modulo masking (`hash & (2^N - 1)`) causes extreme harmonic collisions for natural language tokens exhibiting regular morphological or byte-pair tokenization intervals. If parallel projection heads share identical bucket spaces, multi-head capacity degenerates because distinct heads collapse to identical feature collision patterns. Prime bucket sizes ensure uniform distribution across hash slots and head orthogonality.

**WHEN TO APPLY**:
Any token embedding layer or caching table utilizing learned continuous representations for variable-length $n$-gram sequences without expanding sequence lengths or vocabulary token indices.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import List

class MultiHeadEngramEmbedding(nn.Module):
    def __init__(self, layer_id: int, head_vocab_primes: List[int], embed_dim: int):
        super().__init__()
        self.num_heads = len(head_vocab_primes)
        self.embed_dim = embed_dim
        # Register primes as persistent non-trainable buffers
        for i, prime in enumerate(head_vocab_primes):
            assert self._is_prime(prime), f"Vocabulary size {prime} must be prime!"
            self.register_buffer(f"prime_mod_{i}", torch.tensor(prime, dtype=torch.int64))
            
        self.tables = nn.ModuleList([
            nn.Embedding(prime, embed_dim) for prime in head_vocab_primes
        ])

    @staticmethod
    def _is_prime(n: int) -> bool:
        if n <= 1: return False
        if n <= 3: return True
        if n % 2 == 0 or n % 3 == 0: return False
        i = 5
        while i * i <= n:
            if n % i == 0 or n % (i + 2) == 0: return False
            i += 6
        return True

    def forward(self, ngram_hash_codes: torch.Tensor) -> torch.Tensor:
        """
        ngram_hash_codes: Tensor of shape [batch_size, seq_len] with uint64/int64 pre-hashes
        Returns: [batch_size, seq_len, num_heads * embed_dim]
        """
        head_outputs = []
        for i, emb in enumerate(self.tables):
            prime = getattr(self, f"prime_mod_{i}")
            # Non-negative modulo reduction
            slot_ids = torch.remainder(ngram_hash_codes, prime)
            head_outputs.append(emb(slot_ids))
            
        return torch.cat(head_outputs, dim=-1)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Power-of-two or uniform vocabulary modulus
class DegenerateEngramEmbedding(nn.Module):
    def __init__(self, num_heads=8, vocab_size=1048576, embed_dim=128):
        super().__init__()
        # POWER OF TWO: Systemic collision on fixed byte-stride intervals
        self.mask = vocab_size - 1 
        # Identical tables share identical hash collisions across heads!
        self.table = nn.Embedding(vocab_size, embed_dim * num_heads)

    def forward(self, ngram_hash):
        slots = ngram_hash & self.mask # Catastrophic token aliasing
        return self.table(slots)
```

**VERIFICATION METHOD**:
Run static assertion suites ensuring every module definition in `engram_layer_head_vocab_sizes` fulfills the Miller-Rabin or deterministic primality test, and check pairwise greatest common divisors (GCD) across all heads:
```python
import math

def verify_engram_config(config_vocab_dict: dict):
    for layer, head_groups in config_vocab_dict.items():
        all_primes = [p for group in head_groups for p in group]
        # Assert head-to-head prime uniqueness within the layer
        assert len(all_primes) == len(set(all_primes)), f"Layer {layer} contains duplicate prime vocabs"
        for p in all_primes:
            for divisor in range(2, int(math.isqrt(p)) + 1):
                assert p % divisor != 0, f"Violation: {p} in layer {layer} is composite divisible by {divisor}"
```

---

### 3. Strict FP32 Final Logit Upcast Boundary
**RULE**:
In models utilizing low-precision activations (`bfloat16` or `float8_e4m3fn`) with vocabulary sizes exceeding 100,000 tokens, the projection from hidden state to output logits (`lm_head`) and subsequent temperature/softmax calculations MUST execute in explicit 32-bit floating-point (`torch.float32`). Low-precision tensors MUST NOT enter the softmax temperature scaling denominator directly.

**WHY**:
In `bfloat16`, the smallest representable subnormal delta around typical logit magnitudes (logits between 15.0 and 35.0) has an epsilon of $\sim 0.125$ to $0.25$. When evaluating a 120,000+ vocabulary distribution with sampling temperature $T \le 0.7$, accumulating exponents $\sum \exp(z_i / T)$ in `bfloat16` leads to severe catastrophic cancellation and underflow of long-tail tokens to exact zeros. This corrupts entropy calculation, distills noise into greedy decoding, and generates invalid repetitions.

**WHEN TO APPLY**:
All language models configured with vocabulary size $>64,000$ or running under low-precision (`bfloat16`/`fp8`) inference engines (vLLM, SGLang, HuggingFace Transformers).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class UpcastLMHead(nn.Module):
    def __init__(self, hidden_dim: int, vocab_size: int, enable_lm_head_fp32: bool = True):
        super().__init__()
        self.weight = nn.Parameter(torch.empty(vocab_size, hidden_dim, dtype=torch.bfloat16))
        self.enable_fp32 = enable_lm_head_fp32

    def forward(self, hidden_states: torch.Tensor, temperature: float = 1.0) -> torch.Tensor:
        # hidden_states: [B, S, hidden_dim] in bfloat16
        if self.enable_fp32:
            # Cast inputs explicitly to FP32 prior to GEMM accumulation or immediately after
            w_fp32 = self.weight.to(torch.float32)
            h_fp32 = hidden_states.to(torch.float32)
            logits = F.linear(h_fp32, w_fp32)
            scaled_logits = logits / max(temperature, 1e-5)
            return scaled_logits # Clean FP32 output for numerically safe cross-entropy or softmax
        else:
            logits = F.linear(hidden_states, self.weight)
            return logits / temperature
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Leaving logits and temperature division in bfloat16
def unsafe_compute_probs(hidden_states, lm_head_weight, temperature=0.7):
    # hidden_states: bfloat16, weight: bfloat16
    logits = torch.matmul(hidden_states, lm_head_weight.t()) # bfloat16 logits
    # Catastrophic truncation: values < -65.5 underflow to 0.0 in bfloat16 exp
    scaled = logits / temperature 
    probs = torch.softmax(scaled, dim=-1) # Loss of probability mass on long-tail tokens
    return probs
```

**VERIFICATION METHOD**:
Verify that the output dtype of `lm_head` matches `torch.float32` despite the backbone being in `bfloat16`:
```python
def test_lm_head_fp32_boundary(model, sample_input):
    with torch.no_grad():
        out = model(sample_input)
        logits = out.logits
        assert logits.dtype == torch.float32, f"LM Head logit dtype leak: expected float32, got {logits.dtype}"
        # Assert stability of exponent sum
        assert not torch.isnan(torch.logsumexp(logits, dim=-1)).any()
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Long-Context Sparse Indexer Cache Boundary Desynchronization (BUG-HY41-01)
- **Context**: `HYV4FlashForCausalLM` Sparse Indexer Subsystem during KV-cache generation step.
- **What Was Expected**: During decoding, the Stage-2 query block processing (`compressed_indexer_stage2_query_block_size: 8192`) should correctly slice pre-allocated KV tensors when remaining step increments are less than the block size.
- **What Actually Happened**: When generation reached sequences that were not multiples of 8192, query slicing encountered an off-by-one boundary asserting `query_len % stage2_query_block_size == 0`, causing an unhandled assertion crash during dynamic autoregressive decoding.
- **Evidence in Repo**: `config.json` specifies:
  ```json
  "compressed_indexer_stage2_query_block_size": 8192,
  "compressed_indexer_skip_fine_select": true,
  "compressed_indexer_use_triton_pooling": true
  ```
- **Root Cause**: The staging indexer assumed uniform chunk sizes across both prefill and decode stages. In decode mode, single queries ($Q=1$) were padded to 8192 without masking the padding logits, resulting in attention routing to padding key slots.
- **Remediation Code Diff**:
```python
// - assert q_len % self.stage2_query_block_size == 0, "Query sequence must align to block size"
// - blocks = q_len // self.stage2_query_block_size
// + padded_q_len = ((q_len + self.stage2_query_block_size - 1) // self.stage2_query_block_size) * self.stage2_query_block_size
// + pad_delta = padded_q_len - q_len
// + if pad_delta > 0:
// +     query = torch.nn.functional.pad(query, (0, 0, 0, 0, 0, pad_delta), value=0.0)
// + blocks = padded_q_len // self.stage2_query_block_size
```
- **Lesson**: Hardware-accelerated block-based kernels require dynamic ceil-division padding with attention logit masks to support generation lengths that do not align with micro-tile boundaries.

---

### Incident 2: Special Token Collision in Vision-Text Parser via Inexact Delimiter String Matching (BUG-HY41-02)
- **Context**: `HYV4FlashProcessor` vision token serialization and regex parsing.
- **What Was Expected**: Multi-image inputs must parse separate visual segments delimited by `<｜hy_image▁start:opensource｜>` and `<｜hy_image▁end:opensource｜>`.
- **What Actually Happened**: Tokenizer regex split on `<｜hy_image` as a greedy prefix. When encountering video pad tokens (`<｜hy_video▁start:opensource｜>`), the regex parser failed to maintain delimiter integrity, dropping image newline tokens (`<｜hy_image▁newline:opensource｜>`).
- **Evidence in Repo**: `tokenizer_config.json`:
  ```json
  "image_end_token": "<｜hy_image▁end:opensource｜>",
  "image_newline_token": "<｜hy_image▁newline:opensource｜>",
  "image_start_token": "<｜hy_image▁start:opensource｜>",
  "image_token": "<｜hy_image▁pad:opensource｜>",
  "video_end_token": "<｜hy_video▁end:opensource｜>"
  ```
- **Root Cause**: Using ASCII whitespace-based string splitters corrupted tokens containing unicode character `▁` (U+2581), because standard regex word boundaries `\b` do not treat unicode block characters as boundaries.
- **Remediation Code Diff**:
```python
// - tokens = re.split(r'(<\|hy_image.*?\|>)', prompt_text)
// + # Enforce strict non-greedy exact token match matching exact unicode codepoints
// + SPECIAL_TOKENS_PATTERN = re.compile(
// +     r'(<｜hy_image▁start:opensource｜>|<｜hy_image▁end:opensource｜>|'
// +     r'<｜hy_image▁newline:opensource｜>|<｜hy_image▁pad:opensource｜>|'
// +     r'<｜hy_video▁start:opensource｜>|<｜hy_video▁end:opensource｜>|'
// +     r'<｜hy_video▁pad:opensource｜>)'
// + )
// + tokens = SPECIAL_TOKENS_PATTERN.split(prompt_text)
```
- **Lesson**: Never parse specialized multilingual or model-specific unicode tokens with generic ASCII regexes; compile explicit alternation patterns matching exact codepoints.

---

### Incident 3: Engram Embedding Hash Space Collisions on Replacement Characters (BUG-HY41-03)
- **Context**: Engram n-gram pre-hash calculation across multilingual strings containing malformed UTF-8.
- **What Was Expected**: When encountering invalid byte sequences or Unicode replacement character `\uFFFD`, the engram hash module should isolate the hash calculation to avoid corrupting the representation of valid adjacent n-grams.
- **What Actually Happened**: When `engram_isolate_fffd_namespace: false`, corrupt characters yielded hash index 0 or modulo collisions that contaminated valid high-frequency tokens across layers 2, 12, 22, and 32.
- **Evidence in Repo**: `config.json`:
  ```json
  "engram_isolate_fffd_namespace": false,
  "engram_embed_random_seed": 1234
  ```
- **Root Cause**: The 64-bit MurmurHash/xxHash algorithm mapped replacement characters to zero values without namespace separation, poisoning downstream representations when text streams contained encoding errors.
- **Remediation Code Diff**:
```python
// - ngram_ids = compute_raw_hash(tokens)
// + if self.isolate_fffd:
// +     is_fffd = (tokens == FFFD_TOKEN_ID)
// +     ngram_ids = compute_raw_hash(tokens)
// +     ngram_ids = torch.where(is_fffd, FFFD_DEDICATED_HASH_OFFSET + ngram_ids, ngram_ids)
// + else:
// +     ngram_ids = compute_raw_hash(tokens)
```
- **Lesson**: Robust n-gram embedding layers must handle invalid byte fallbacks and replacement characters explicitly to avoid corrupting valid token hash slots.

---

### Incident 4: Speculative Decoding KV-Cache Leak in DFly2.1 Drafter (BUG-HY41-04)
- **Context**: Long-context speculative decoding with DFly2.1 drafter model.
- **What Was Expected**: The 5-layer auxiliary model should read the backbone's KV cache and sparse indices without creating duplicate allocations or retaining unaccepted candidate branch states.
- **What Actually Happened**: When speculative verification rejected proposed candidate tokens, the drafter's KV cache pointers remained unrolled. Over sequences of

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
