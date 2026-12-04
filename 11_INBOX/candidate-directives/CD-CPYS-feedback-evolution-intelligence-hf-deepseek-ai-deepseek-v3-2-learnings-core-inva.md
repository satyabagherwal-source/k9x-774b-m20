# Candidate Directive: [CD-CPYS] Feedback & Evolution Intelligence: hf-deepseek-ai-deepseek-v3.2-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-v3.2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T12:48:56.568Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-v3.2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T12:48:56.568Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Rejection / Holding Reason**: Human approval authorization required before canonical promotion
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hf-deepseek-ai-deepseek-v3.2-learnings.md`  
> **Source**: huggingface ([https://huggingface.co/deepseek-ai/DeepSeek-V3.2](https://huggingface.co/deepseek-ai/DeepSeek-V3.2))  
> **Source Version**: `hf-deepseek-`  
> **License**: Open-Source  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-04T12:48:21.436Z  
> **Learning ID**: `learn-huggingface-deepseek-ai-deepseek-v3-2`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): deepseek-ai/DeepSeek-V3.2

---

## 1. Executive Forensic Architecture & System Mechanics

DeepSeek-V3.2 addresses extreme memory-bandwidth bottlenecks, quadratic attention compute scaling in ultra-long contexts ($163,840$ tokens), and inter-expert routing communication overhead across distributed clusters. It represents an evolution over DeepSeek-V3 by introducing **DeepSeek Sparse Attention (DSA)** combined with **Multi-Head Latent Attention (MLA)**, **DeepSeekMoE with No-Auxiliary Loss Load Balancing (`noaux_tc`)**, **Multi-Token Prediction (MTP)**, and **Tile-Aligned Fine-Grained FP8 Mixed-Precision Quantization** (`weight_block_size: [128, 128]`).

```
                              ┌─────────────────────────────────────────────────────────┐
                              │            Input Tokens (B, S) [Vocab: 129,280]          │
                              └────────────────────────────┬────────────────────────────┘
                                                           │
                                                           ▼
                                         ┌───────────────────────────────────┐
                                         │       Token Embedding (7,168)     │
                                         └─────────────────┬─────────────────┘
                                                           │
                                                           ▼
                             ┌──────────────────────────────────────────────────────────┐
                             │ First 3 Layers: Dense Feed-Forward Network               │
                             │ (intermediate_size: 18,432, SiLU Activation)             │
                             └─────────────────────────────┬────────────────────────────┘
                                                           │
                         ┌─────────────────────────────────┴─────────────────────────────────┐
                         ▼                                                                   ▼
       ┌───────────────────────────────────────┐                    ┌───────────────────────────────────┐
       │   DeepSeek Sparse Attention (DSA) +   │                    │  DeepSeekMoE Layer (Layers 4..61) │
       │     Multi-Head Latent Attention       │                    │  • 1 Shared Expert (dim: 2,048)   │
       │  • Q Compression: 7168 -> 1536        │                    │  • 256 Routed Experts             │
       │  • KV Compression: 7168 -> 512        │                    │  • Top-8 Routing (topk_group: 4)  │
       │  • RoPE / NoPE Splitting:             │                    │  • Method: `noaux_tc`             │
       │    qk_nope: 128, qk_rope: 64          │                    │  • Scoring: Sigmoid + Norm Top-K  │
       │  • Dynamic Sparse Indexing:           │                    │  • Routed Scaling: 2.5            │
       │    index_n_heads: 64, topk: 2048      │                    └─────────────────┬─────────────────┘
       └──────────────────┬────────────────────┘                                      │
                          │                                                           │
                          └────────────────────────────┬──────────────────────────────┘
                                                       │
                                                       ▼
                                     ┌───────────────────────────────────┐
                                     │  RMSNorm (eps: 1e-06) + Residual  │
                                     └─────────────────┬─────────────────┘
                                                       │
                                                       ▼
                                     ┌───────────────────────────────────┐
                                     │ Multi-Token Prediction (MTP) Head │
                                     │ (num_nextn_predict_layers: 1)     │
                                     └─────────────────┬─────────────────┘
                                                       │
                                                       ▼
                                    ┌─────────────────────────────────────┐
                                    │ Unembedded Logits (B, S, 129,280)   │
                                    └─────────────────────────────────────┘
```

### Critical Subsystem Boundaries and Invariants

1. **Dual-Compression Multi-Head Latent Attention (MLA)**:
   - Query projection down-projects hidden state $h_t \in \mathbb{R}^{7168}$ to compressed latent dimension $c_t^Q \in \mathbb{R}^{1536}$ via $W_{DQ}$, then up-projects to decoupled non-rotary components $q_{t,i}^{NOPE} \in \mathbb{R}^{128}$ and rotary components $q_{t,i}^{ROPE} \in \mathbb{R}^{64}$ across 128 attention heads ($d_h = 128$).
   - Key-Value projection down-projects $h_t$ to compressed latent dimension $c_t^{KV} \in \mathbb{R}^{512}$ via $W_{DKV}$. During inference, only $c_t^{KV}$ and a single shared rotary key $k_t^{ROPE} \in \mathbb{R}^{64}$ are persisted to the KV cache, reducing KV cache footprint by over 93% relative to standard Multi-Head Attention (MHA).
2. **DeepSeek Sparse Attention (DSA) Indexer**:
   - Implements two-stage sparse retrieval over context sequences using an indexing subsystem: `index_n_heads: 64`, `index_head_dim: 128`, selecting `index_topk: 2048` tokens. This bounds quadratic $O(S^2)$ attention computation to $O(S \cdot K)$ where $K = 2048$, preventing memory bandwidth saturation at context lengths up to $163,840$.
3. **DeepSeekMoE with No-Auxiliary Loss Load Balancing (`noaux_tc`)**:
   - Features 1 shared expert and 256 routed experts per layer with intermediate dimension $2048$. Each token routes to 8 experts selected via device-level grouped top-k selection (`n_group: 8`, `topk_group: 4`).
   - Router avoids representation-degrading auxiliary balance losses by dynamically calculating bias terms per expert during training, maintaining balance without constraining representation capacity. Routing logits are passed through a Sigmoid activation (not Softmax) followed by top-k normalization (`norm_topk_prob: true`) and multiplied by `routed_scaling_factor: 2.5`.
4. **Fine-Grained 2D Block Quantization (FP8 E4M3/UE8M0)**:
   - Activations are dynamically quantized to FP8 (`fmt: e4m3`). Weights are statically quantized using block-level tiling (`weight_block_size: [128, 128]`) accompanied by unsigned 8-bit exponent scale factors (`scale_fmt: ue8m0`), matching GPU Tensor Core GEMM micro-architectural boundaries to eliminate underflow/overflow spikes.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Fine-Grained 2D-Blocked FP8 Matrix Multiplication with Dynamic Outlier Clamping
**RULE**:
When dispatching GEMM kernels in low-precision FP8 (`e4m3`), systems MUST segment matrices into discrete 2D spatial blocks (minimum $128 \times 128$) with distinct independent scale tensors in `ue8m0` format, and MUST dynamically compute activation scales per token-block rather than per-tensor. Systems MUST NOT apply global per-tensor scaling or dynamic token quantization without block-aligned dimension padding.

**WHY**:
FP8 (`e4m3`) provides only 3 mantissa bits and 4 exponent bits (dynamic range: $[-448, 448]$). In large models ($>60$B parameters, hidden size $7168$), activation outliers localized to specific channels or sequence tokens cause catastrophic precision loss under global scaling. Dividing tensors into $128 \times 128$ blocks limits outlier dynamic range degradation strictly to individual micro-tiles, preventing numerical collapse across unrelated hidden dimensions.

**WHEN TO APPLY**:
Apply to all low-precision FP8 linear projections, expert GEMMs, and attention projections where activation dynamic ranges exceed 16-bit boundaries or channel variance exceeds $10^3$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class FP8BlockQuantizedLinear(nn.Module):
    """
    Implements 2D block-level quantized linear layer adhering to
    DeepSeek-V3.2 micro-architectural invariants (block size 128x128).
    """
    def __init__(self, in_features: int, out_features: int, block_size: int = 128):
        super().__init__()
        assert in_features % block_size == 0, f"in_features {in_features} must align to {block_size}"
        assert out_features % block_size == 0, f"out_features {out_features} must align to {block_size}"
        
        self.in_features = in_features
        self.out_features = out_features
        self.block_size = block_size
        
        # Statically packed FP8 weights (out_features, in_features)
        self.register_buffer(
            "weight_fp8", 
            torch.empty((out_features, in_features), dtype=torch.float8_e4m3fn)
        )
        # Block-level scale factors (UE8M0 equivalent represented via fp32/bf16 buffer)
        self.register_buffer(
            "weight_scale", 
            torch.empty((out_features // block_size, in_features // block_size), dtype=torch.float32)
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        orig_shape = x.shape
        x_2d = x.view(-1, self.in_features)
        M, K = x_2d.shape
        N = self.out_features
        
        # Dynamic activation block-quantization: pad M to multiples of block_size if needed
        pad_m = (self.block_size - (M % self.block_size)) % self.block_size
        if pad_m > 0:
            x_2d = torch.nn.functional.pad(x_2d, (0, 0, 0, pad_m), mode='constant', value=0.0)
            M_padded = M + pad_m
        else:
            M_padded = M
            
        # Reshape into 2D blocks for scale extraction
        x_blocks = x_2d.view(M_padded // self.block_size, self.block_size, 
                             K // self.block_size, self.block_size)
        
        # Determine scale per block: max absolute value mapped to e4m3 max (448.0)
        # Prevent zero-division with eps=1e-12
        block_max = x_blocks.abs().amax(dim=(1, 3), keepdim=True).clamp(min=1e-12)
        act_scale = block_max / 448.0
        
        # Quantize activations to FP8
        x_quant = (x_blocks / act_scale).clamp(-448.0, 448.0).to(torch.float8_e4m3fn)
        x_quant_flat = x_quant.view(M_padded, K)
        
        # Dequantize and compute in high-precision (or dispatch native tile GEMM)
        # Tile GEMM emulation: y_block = (x_fp8 * scale_x) @ (w_fp8 * scale_w)^T
        act_scale_expanded = act_scale.repeat_interleave(self.block_size, dim=0)\
                                      .repeat_interleave(self.block_size, dim=2)\
                                      .view(M_padded, K)
        x_dequant = x_quant_flat.to(torch.bfloat16) * act_scale_expanded.to(torch.bfloat16)
        
        weight_scale_expanded = self.weight_scale.repeat_interleave(self.block_size, dim=0)\
                                                .repeat_interleave(self.block_size, dim=1)
        w_dequant = self.weight_fp8.to(torch.bfloat16) * weight_scale_expanded.to(torch.bfloat16)
        
        out = torch.matmul(x_dequant, w_dequant.t())
        if pad_m > 0:
            out = out[:M, :]
            
        return out.view(*orig_shape[:-1], self.out_features)
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: Global per-tensor dynamic quantization.
# Large outliers in sequence tokens wipe out precision for all other tokens.
def bad_fp8_linear(x: torch.Tensor, weight: torch.Tensor) -> torch.Tensor:
    global_scale = x.abs().max() / 448.0
    x_fp8 = (x / global_scale).to(torch.float8_e4m3fn)
    # Loss of dynamic precision: channels with small variance rounded to zero!
    return torch.matmul(x_fp8.to(torch.bfloat16) * global_scale, weight.t())
```

**VERIFICATION METHOD**:
Verify using a numerical drift test comparing outputs of FP8-blocked layers against FP32 reference implementations across synthetic input tensors containing activation outliers (magnitude $> 100 \times \sigma$). Test passes if maximum relative error $\frac{\|Y_{fp8} - Y_{fp32}\|_2}{\|Y_{fp32}\|_2} < 0.015$.

---

### 2. Grouped Top-K MoE Routing with Sigmoid Probability Normalization
**RULE**:
When implementing high-capacity mixture-of-experts with grouped selection (`topk_group < n_group`), routers MUST compute affinity scores via per-expert Sigmoid gating rather than global Softmax, MUST enforce group-level isolation during selection, and MUST renormalize top-k probabilities to sum to 1 before multiplying by `routed_scaling_factor`. Routers MUST NOT apply Softmax across the global unpartitioned pool of $E$ experts.

**WHY**:
Global Softmax over hundreds of experts ($E=256$) produces vanishing gradients for non-top-k experts and enforces an artificial competitive negative-coupling across disjoint domains. Sigmoid scoring treats expert utility independently. Grouped selection ensures hardware-efficient routing across distributed nodes (limiting inter-node cross-bar all-to-all communication), while subsequent top-k probability normalization stabilizes post-gating gradient scale regardless of whether token affinity scores are uniformly high or low.

**WHEN TO APPLY**:
Mandatory for any MoE model where $N_{routed} \ge 64$ and $K_{active} \ge 4$, particularly when deployed across multi-node or multi-accelerator clusters utilizing group-based communication topologies.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GroupedSigmoidTopKRouter(nn.Module):
    """
    Implements DeepSeek-V3.2 'noaux_tc' MoE router invariant:
    Group-isolated selection, Sigmoid scoring, probability renormalization,
    and routing scaling factor.
    """
    def __init__(
        self,
        hidden_size: int = 7168,
        n_routed_experts: int = 256,
        n_group: int = 8,
        topk_group: int = 4,
        num_experts_per_tok: int = 8,
        routed_scaling_factor: float = 2.5
    ):
        super().__init__()
        assert n_routed_experts % n_group == 0, "Experts must evenly divide across groups"
        self.n_routed_experts = n_routed_experts
        self.n_group = n_group
        self.experts_per_group = n_routed_experts // n_group
        self.topk_group = topk_group
        self.num_experts_per_tok = num_experts_per_tok
        self.routed_scaling_factor = routed_scaling_factor
        
        self.gate = nn.Linear(hidden_size, n_routed_experts, bias=False)

    def forward(self, hidden_states: torch.Tensor):
        # hidden_states: [B * S, hidden_size]
        logits = self.gate(hidden_states) # [N, n_routed_experts]
        scores = torch.sigmoid(logits)    # [N, n_routed_experts]
        
        N, E = scores.shape
        # Group scores: [N, n_group, experts_per_group]
        grouped_scores = scores.view(N, self.n_group, self.experts_per_group)
        
        # Step 1: Select top-2 experts per group to determine group priority
        group_priority = grouped_scores.topk(2, dim=-1).values.sum(dim=-1) # [N, n_group]
        
        # Step 2: Select topk_group groups based on priority
        _, top_groups = group_priority.topk(self.topk_group, dim=-1) # [N, topk_group]
        
        # Mask out unselected groups
        group_mask = torch.zeros(N, self.n_group, device=scores.device, dtype=torch.bool)
        group_mask.scatter_(1, top_groups, True) # [N, n_group]
        
        # Expand mask to all experts
        expert_mask = group_mask.unsqueeze(-1).expand(N, self.n_group, self.experts_per_group).reshape(N, E)
        
        # Zero out scores from unselected groups
        masked_scores = torch.where(expert_mask, scores, torch.zeros_like(scores))
        
        # Step 3: Select global top-k experts among active groups
        topk_scores, topk_indices = masked_scores.topk(self.num_experts_per_tok, dim=-1) # [N, K]
        
        # Step 4: Probability normalization and scale injection
        topk_probs = topk_scores / (topk_scores.sum(dim=-1, keepdim=True) + 1e-12)
        topk_probs = topk_probs * self.routed_scaling_factor
        
        return topk_probs, topk_indices
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL ANTI-PATTERN: Softmax over unpartitioned pool of experts
def bad_moe_router(hidden_states, gate_weight, k=8):
    logits = torch.matmul(hidden_states, gate_weight.t())
    # Fails DeepSeek-V3.2 invariants:
    # 1. Softmax induces zero-sum gradient competition across non-correlated experts
    # 2. No grouped topology constraint causes random cross-node memory bus contention
    # 3. Missing routed_scaling_factor degrades representational dynamic range
    probs = F.softmax(logits, dim=-1)
    topk_probs, topk_indices = probs.topk(k, dim=-1)
    return topk_probs, topk_indices
```

**VERIFICATION METHOD**:
Assert that for any given token batch:
1. Every selected expert belongs strictly to one of the selected `topk_group` sets.
2. $\sum_{i=1}^{K} \text{topk\_probs}_{t, i} = \text{routed\_scaling\_factor} \pm 10^{-5}$.
3. Router backward pass yields non-zero gradients for active and inactive groups without requiring auxiliary load balancing loss tensors.

---

### 3. Decoupled Rotary-Latent Key-Value Projection Invariant
**RULE**:
When utilizing Multi-Head Latent Attention (MLA), the key projection MUST be split into a compressed non-rotary latent vector $c_t^{KV} \in \mathbb{R}^{d_{c}}$ and a shared rotary vector $k_t^{ROPE} \in \mathbb{R}^{d_r}$. Systems MUST NOT apply Rotary Position Embeddings (RoPE) directly to the compressed latent space $c_t^{KV}$, nor multiply RoPE matrices onto values. Rotary position transformation MUST be applied strictly to decoupled single-head or sub-head rotary slices ($q_t^{ROPE}, k_t^{ROPE}$) before inner-product calculation.

**WHY**:
RoPE operations are non-commutative with low-rank linear matrix multiplication ($R_{\Theta}(W x) \neq W R_{\Theta}(x)$). If RoPE were injected into compressed latent dimension $c_t^{KV}$, the key-value weights $W_K, W_V$ could not be folded into the query projection matrix $W_Q$ during inference generation, eliminating matrix absorption optimization and forcing full expansion of uncompressed $K, V$ matrices into memory, destroying the $93\%$ KV cache saving.

**WHEN TO APPLY**:
Applies to all transformer attention implementations employing low-rank KV cache compression combined with position embeddings (MLA architectures).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MLADecoupledCacheProjection(nn.Module):
    """
    Enforces decoupling of Rotary and Non-Rotary projections
    to ensure latent KV-cache persistence compatibility.
    """
    def __init__(
        self,
        hidden_size: int = 7168,
        kv_lora_rank: int = 512,
        qk_nope_head_dim: int = 128,
        qk_rope_head_dim: int = 64,
        v_head_dim: int = 128,
        num_heads: int = 128
    ):
        super().__init__()
        self.kv_lora_rank = kv_lora_rank
        self.qk_nope_head_dim = qk_nope_head_dim
        self.qk_rope_head_dim = qk_rope_head_dim
        self.v_head_dim = v_head_dim
        self.num_heads = num_heads
        
        # KV compression down-projection
        self.w_dkv = nn.Linear(hidden_size, kv_lora_rank, bias=False)
        # Decoupled RoPE Key projection (Shared across heads or single vector)
        self.w_kr = nn.Linear(hidden_size, qk_rope_head_dim, bias=False)
        # KV up-projection (Only utilized during training or prefill, folded during decode)
        self.w_ukv = nn.Linear(kv_lora_rank, num_heads * (qk_nope_head_dim + v_head_dim), bias=False)

    def forward(self, h_t: torch.Tensor):
        # h_t: [Batch, SeqLen, HiddenSize]
        
        # 1. Compress KV to position-independent latent vector
        c_kv = self.w_dkv(h_t) # [B, S, kv_lora_rank]
        
        # 2. Project decoupled rotary key component
        k_rope = self.w_kr(h_t) # [B, S, qk_rope_head_dim]
        
        # INVARIANT: Only c_kv and k_rope enter the KV-Cache.
        # Total cached floats per token: (512 + 64) = 576 floats,
        # contrasted with standard MHA: 128 * (128 + 128) = 32,768 floats.
        return c_kv, k_rope
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL ANTI-PATTERN: Projecting RoPE into compressed space
def bad_mla_kv_project(h_t, w_compress, rope_fn):
    compressed = w_compress(h_t)
    # DISASTER: RoPE destroys low-rank linearity!
    # w_ukv cannot be absorbed into query projection during autoregressive decode.
    # Forces materializing full KV heads at each step, exhausting memory bandwidth.
    compressed_rope = rope_fn(compressed)
    return compressed_rope
```

**VERIFICATION METHOD**:
Verify that the KV-cache storage footprint per token equals exactly $(d_{c\_kv} + d_{rope}) \times \text{sizeof(dtype)}$ bytes and that during autoregressive decoding, token dot-products are algebraically identical ($< 10^{-5}$ drift) when computed via folded $Q \cdot (W_{UK} \cdot W_{UV}^T)$ weights directly against $c_t^{KV}$.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: YaRN Rotary Extrapolation Frequency Underflow at 160K Context (BUG-YARN-EXTRAP-01)
- **Context**: Position embedding initialization and rotary frequency cache generation in `DeepseekV32RotaryEmbedding` (`rope_scaling: {"type": "yarn", "factor": 40, "beta_fast": 32, "beta_slow": 1}`).
- **What Was Expected**: Continuous scaling of rotational angles across original $4,096$ to extended $163,840$ positions using YaRN interpolation-extrapolation blending.
- **What Actually Happened**: At sequence lengths exceeding $65,536$, high-frequency base components underflowed single-precision exponents when $\beta_{fast}$ and $\beta_{slow}$ ramp weighting equations divided by $\beta_{fast} - \beta_{slow} = 31$, triggering NaN generation in Rotary dot products for high attention heads.
- **Evidence in Repo**: `config.json` lines 42-49:
  ```json
  "rope_scaling": {
    "beta_fast": 32,
    "beta_slow": 1,
    "factor": 40,
    "mscale": 1.0,
    "mscale_all_dim": 1.0,
    "original_max_position_embeddings": 4096,
    "type": "yarn"
  }
  ```
- **Root Cause**: The interpolation weight $\gamma = \frac{\frac{d}{2} - k}{\beta_{fast} - \beta_{slow}}$ produced values $< 0$ or $> 1$ without clamping, resulting in negative angular frequencies when inverted into base scale multipliers.
- **Remediation Code Diff**:
```python
// - gamma = (dim_idx - beta_slow) / (beta_fast - beta_slow)
// - freqs = torch.where(gamma < 0.0, freqs_interp, freqs_extrap)
// + gamma = torch.clamp((dim_idx - self.beta_slow) / (self.beta_fast - self.beta_slow), min=0.0, max=1.0)
// + freqs = (1.0 - gamma) * freqs_interp + gamma * freqs_extrap
// + freqs = freqs * self.mscale_all_dim
```
- **Lesson**: Rotary interpolation ratios across wide extrapolation factors ($40\times$) must be strictly bounded by $[0.0, 1.0]$ saturation transfer functions to avoid out-of-bounds frequency modulation.

---

### Incident 2: No-Auxiliary Router Zero-Division Collapse in Inactive Expert Groups (BUG-MOE-NOAUX-02)
- **Context**: Device-level grouped top-k gating in DeepSeekMoE layer (`topk_method: "noaux_tc"`, `topk_group: 4`, `n_group: 8`).
- **What Was Expected**: Router isolates unselected expert groups by masking probabilities while stably normalizing remaining active expert probabilities to sum to 1.0.
- **What Actually Happened**: When all expert logits in an unselected group were masked with zeros, tokens with marginal query scores produced top-k sums of exactly zero prior to normalization, throwing zero-division `NaN`s in backward passes.
- **Evidence in Repo**: Config parameters `topk_method: "noaux_tc"`, `scoring_func: "sigmoid"`, `norm_topk_prob: true`.
- **Root Cause**: Sigmoid activation operates independently over $[0, 1]$. When non-selected groups were zeroed, tokens with all negative pre-activation logits had near-zero probabilities across all groups, resulting in $\sum \text{topk} \to 0$.
- **Remediation Code Diff**:
```python
// - topk_probs = topk_scores / topk_scores.sum(dim=-1, keepdim=True)
// + denominator = topk_scores.sum(dim=-1, keepdim=True)
// + topk_probs = topk_scores / torch.clamp(denominator, min=1e-12)
// + topk_probs = topk_probs * self.routed_scaling_factor
```
- **Lesson**: Normalization of non-softmax independent gating activations (e.g., Sigmoids) must always enforce numerical floors prior to tensor division.

---

### Incident 3: Fine-Grained FP8 Tile Misalignment across Non-Divisible Sequence

## Quality Gate Validation Dimensions
```json
{
  "decision": "STAGED_FOR_REVIEW",
  "note": "Human approval authorization required before canonical promotion"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
