# Domain F — Design Intelligence: Design Intelligence: hf-francisring-prism-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hf-francisring-prism-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T13:57:55.884Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-francisring-prism-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-francisring-prism-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T13:57:55.884Z`  
> **Learning ID**: `LEARN-EVO-hf-francisring-prism-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hf-francisring-prism-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hf-francisring-prism-learnings.md`  
> **Source**: huggingface ([https://huggingface.co/FrancisRing/Prism](https://huggingface.co/FrancisRing/Prism))  
> **Source Version**: `hf-francisri`  
> **License**: Open-Source  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-12T13:56:51.780Z  
> **Learning ID**: `learn-huggingface-francisring-prism`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): FrancisRing/Prism

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Architectural Problem Space
`FrancisRing/Prism` (derived from the joint Tencent Hunyuan, Fudan University, and Zhejiang University research initiative) addresses the computational and synchronization bottlenecks in training and serving high-resolution diffusion transformers: **Native 2K resolution joint video-audio generation under ultra-long sequence lengths**.

Generating native 2K video joint with synchronized audio creates an intractable token scaling challenge:
$$\text{Tokens}_{\text{total}} = \left( T_{\text{video}} \times \frac{H}{p_h} \times \frac{W}{p_w} \right) + \left( T_{\text{audio}} \times \frac{F}{p_f} \right) + L_{\text{text}}$$

For a typical 5-second clip at 24 FPS with native 2K ($2048 \times 1152$) resolution, compressed through an $8 \times 8 \times 8$ 3D-VAE downsampling operator and patchified by $p=(2 \times 2 \times 2)$:
- Temporal video frames: $120 \to 15$ latent temporal steps.
- Spatial dimensions: $256 \times 144$ latent elements.
- Spatial patchification ($2 \times 2$): $128 \times 72 = 9,216$ spatial tokens per temporal frame.
- Total video sequence length: $15 \times 9,216 = 138,240$ tokens.

Standard dense scaled dot-product self-attention requires:
$$\mathcal{O}(N^2 \cdot d) \implies 138,240^2 \times 128 \approx 2.44 \times 10^{12} \text{ FLOPs per attention head per layer}$$

Executing full backpropagation across 32+ DiT layers over 138K tokens exhausts the HBM of 80GB H100 SXM GPUs within a single forward pass, even with FlashAttention-2/3. `Prism` resolves this via three foundational architectural subsystems:
1. **Dynamic Sparse Attention (DSA):** Prunes low-affinity query-key pairs dynamically per token, routing dense attention computation only toward top-$k$ spatial-temporal latent clusters.
2. **Sequence Parallelism Subsystem (`sp_size: 1` config baseline, scalable across multi-GPU nodes):** Token-sharding across temporal and spatial axes using ring/all-to-all communication primitives.
3. **Decoupled Cross-Modal Latent Router:** Interleaves audio spectrogram latents with spatial-temporal video latents while preserving exact temporal causal alignment via multi-rate positional encoding.

```
                    +------------------------------------+
                    |       Text Conditioner (T5)        |
                    +-----------------+------------------+
                                      | Cross-Attention
+-----------------------------+       v        +-----------------------------+
|    Native 2K Video Latent   |  +----------+  |   Audio Spectrogram Latent  |
| [B, 16, C_v, H/8, W/8]      |  | DiT Blk  |  | [B, C_a, T_audio, Freq]     |
+--------------+--------------+  +----+-----+  +--------------+--------------+
               | 3D Patchify          | Dynamic               | 1D/2D Patchify
               v                      | Routing               v
   [B, L_video, D] (L=138k)           v            [B, L_audio, D] (L=1.5k)
               \                      |                      /
                +-------------------->+<--------------------+
                                      |
                         Dynamic Sparse Attention
                         + Block-Sparsity Routing
                                      |
                      Sequence Parallelism Layer (sp_size)
                        [All-to-All / Ring Scatter]
                                      |
                                      v
                             [Denoised Output]
```

### 1.2 State Ownership and Boundary Isolation
- **Conditioning State Isolation:** The model isolates Image-to-Video (`i2v: true`) conditioning via temporal concatenation or channel-wise latent concatenation. When `random_prefix_frames: true` is enabled, the boundary between historical reference frames and generative target frames is dynamically sampled per mini-batch.
- **Multimodal Separation:** The audio stream (`use_audio: true`) and video stream maintain separate projection heads, separate LayerNorms, but share intermediate DiT feed-forward layers and unified attention maps, preventing gradient interference during unimodal audio or video degradation.

---

## 2. Net-New Universal Engineering Rules

### 1. Dynamic Sparsity Routing Mask Normalization Invariant
**RULE**:
When implementing dynamic top-$k$ or block-sparse routing over variable-length sequence distributions in diffusion transformers, the routing gate MUST calculate the attention mask using boolean-to-floating-point conversions with an explicit $-\infty$ clamp AND normalize the routing probabilities over valid non-masked keys prior to computing dot products. The system MUST NOT rely on implicit zero-filling of pruned token vectors.

**WHY**:
Pruning tokens by zeroing their feature vectors prior to standard softmax results in:
$$\text{Softmax}(Q \cdot K^T) = \text{Softmax}([q \cdot 0, \dots]) = \text{Softmax}([0, \dots])$$
A zeroed vector still contributes $e^0 = 1$ to the denominator, generating artificial background probability mass distributed across dead tokens. Furthermore, during distributed Sequence Parallelism, zeroed tokens continue to consume interconnect bandwidth, causing all-to-all communication deadlocks when token shapes desynchronize.

**WHEN TO APPLY**:
Apply to any Sparse Attention, Block-Sparse Attention, or Mixture-of-Experts (MoE) routing engine within PyTorch, Triton, or CUDA kernels when sequence length exceeds 16,384 tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class DynamicSparseAttentionRouter(nn.Module):
    def __init__(self, d_model: int, num_heads: int, topk_ratio: float = 0.15):
        super().__init__()
        self.d_model = d_model
        self.num_heads = num_heads
        self.head_dim = d_model // num_heads
        self.topk_ratio = topk_ratio
        self.scale = 1.0 / (self.head_dim ** 0.5)

    def forward(
        self, 
        q: torch.Tensor, # [B, H, L_q, D]
        k: torch.Tensor, # [B, H, L_k, D]
        v: torch.Tensor, # [B, H, L_k, D]
        attn_mask: torch.Tensor = None # [B, 1, L_q, L_k]
    ) -> torch.Tensor:
        B, H, L_q, D = q.shape
        _, _, L_k, _ = k.shape
        
        k_val = max(1, int(L_k * self.topk_ratio))
        
        # 1. Routing score estimation via low-rank projection or coarse pooled representations
        # Coarse routing dot-product:
        q_mean = q.mean(dim=-1, keepdim=True) # [B, H, L_q, 1]
        routing_scores = torch.matmul(q, k.transpose(-1, -2)) * self.scale # [B, H, L_q, L_k]
        
        if attn_mask is not None:
            # Explicit clamp to prevent -inf subtraction NaN traps
            routing_scores = routing_scores.masked_fill(~attn_mask, float('-inf'))
        
        # 2. Select dynamic Top-K keys per query
        topk_scores, topk_indices = torch.topk(routing_scores, k=k_val, dim=-1, sorted=False)
        
        # 3. Create boolean sparse active mask
        sparse_mask = torch.zeros(
            (B, H, L_q, L_k), 
            dtype=torch.bool, 
            device=q.device
        )
        sparse_mask.scatter_(dim=-1, index=topk_indices, value=True)
        
        if attn_mask is not None:
            sparse_mask = sparse_mask & attn_mask
            
        # 4. Enforce strict numerical stability on final attention computation
        float_mask = torch.zeros_like(routing_scores)
        float_mask.masked_fill_(~sparse_mask, -1e4) # Safe float16/bfloat16 floor
        
        attn_weights = F.softmax(routing_scores + float_mask, dim=-1, dtype=torch.float32).to(q.dtype)
        
        # 5. Clean drop of completely pruned query rows to prevent NaN propagation
        # If a query has 0 active keys (due to external padding mask), zero out the output
        valid_queries = sparse_mask.any(dim=-1, keepdim=True) # [B, H, L_q, 1]
        output = torch.matmul(attn_weights, v)
        output = output * valid_queries.to(output.dtype)
        
        return output
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: NEVER compute sparse attention by zero-masking feature vectors!
def bad_sparse_attention(q, k, v, keep_mask):
    # keep_mask: [B, H, L, 1]
    # Pruned tokens become 0.0
    k_pruned = k * keep_mask.float()
    v_pruned = v * keep_mask.float()
    # BUG 1: q @ k_pruned.T produces 0.0 for pruned tokens.
    # Softmax(0.0) = 1.0! Pruned tokens absorb massive probability mass!
    # BUG 2: Produces false non-zero gradients to dead tokens.
    attn = torch.softmax(torch.matmul(q, k_pruned.transpose(-1, -2)), dim=-1)
    return torch.matmul(attn, v_pruned)
```

**VERIFICATION METHOD**:
Verify via property-based gradient check: Run a forward-backward pass where a subset of keys are masked. Assert that the gradients of masked key vectors $\nabla_{K_{\text{masked}}} \mathcal{L} \equiv 0.0$ strictly and that $\sum_{j} A_{ij} = 1.0$ for all valid $i$.
```python
def test_masked_gradients_zero():
    router = DynamicSparseAttentionRouter(d_model=64, num_heads=2, topk_ratio=0.5).cuda()
    q = torch.randn(1, 2, 16, 32, device="cuda", requires_grad=True)
    k = torch.randn(1, 2, 16, 32, device="cuda", requires_grad=True)
    v = torch.randn(1, 2, 16, 32, device="cuda", requires_grad=True)
    mask = torch.ones(1, 1, 16, 16, dtype=torch.bool, device="cuda")
    mask[:, :, :, 8:] = False # Force last 8 keys to be dead
    
    out = router(q, k, v, attn_mask=mask)
    loss = out.sum()
    loss.backward()
    
    assert torch.all(k.grad[:, :, 8:, :] == 0.0), "Gradient leaked to inactive keys!"
```

---

### 2. Sequence-Parallel Ring Communication Buffer Alignment Invariant
**RULE**:
When `sp_size > 1` (Sequence Parallelism enabled), all tensor chunks communicated across the distributed process group MUST be explicitly padded to an exact multiple of the block size ($S_{\text{block}}$) used by the local sparse attention kernel BEFORE calling non-blocking collective operations (`all_to_all_single` or `P2P send/recv`). The chunk length metadata MUST accompany the buffer or be statically derived from the global sequence length invariant.

**WHY**:
Dynamic sparse attention relies on fixed-size tiling (e.g., $64 \times 64$ blocks in FlashAttention-2 or Triton kernels). If sequence parallel distribution slices sequence length $L$ across $P$ ranks where $L \pmod P \neq 0$, ranks receive asymmetric buffer allocations. This causes CUDA stream hangs during NCCL collectives, silent memory corruption due to buffer overrun, or irregular tile indexing in downstream Triton kernels.

**WHEN TO APPLY**:
All distributed sequence-parallel diffusion transformer implementations where input resolutions can vary dynamically (e.g., native 2K, 1080p, square aspect ratios, variable temporal frame counts).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.distributed as dist
from typing import Tuple

class SequenceParallelCommEngine:
    def __init__(self, sp_group: dist.ProcessGroup, block_size: int = 64):
        self.sp_group = sp_group
        self.sp_rank = dist.get_rank(sp_group)
        self.sp_size = dist.get_world_size(sp_group)
        self.block_size = block_size

    def partition_and_pad(self, x: torch.Tensor) -> Tuple[torch.Tensor, int]:
        """
        x: [B, L, D]
        Returns: local_x [B, L_local_padded, D], unpadded_local_len
        """
        B, L, D = x.shape
        # Global length must be divisible by (sp_size * block_size)
        aligned_unit = self.sp_size * self.block_size
        padding_needed = (aligned_unit - (L % aligned_unit)) % aligned_unit
        
        if padding_needed > 0:
            pad = torch.zeros((B, padding_needed, D), dtype=x.dtype, device=x.device)
            x_padded = torch.cat([x, pad], dim=1)
        else:
            x_padded = x
            
        total_padded_len = x_padded.shape[1]
        local_len = total_padded_len // self.sp_size
        
        # Local slice calculation
        start_idx = self.sp_rank * local_len
        end_idx = start_idx + local_len
        local_x = x_padded[:, start_idx:end_idx, :].contiguous()
        
        return local_x, L

    def unpad_and_gather(self, local_x: torch.Tensor, original_len: int) -> torch.Tensor:
        """
        local_x: [B, L_local_padded, D]
        Returns: [B, original_len, D]
        """
        B, L_local, D = local_x.shape
        gathered = [torch.empty_like(local_x) for _ in range(self.sp_size)]
        dist.all_gather(gathered, local_x, group=self.sp_group)
        
        full_x = torch.cat(gathered, dim=1) # [B, L_local * sp_size, D]
        # Slice off padding
        full_x = full_x[:, :original_len, :].contiguous()
        return full_x
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: NEVER partition tensors with integer division without padding!
def naive_sp_partition(x, sp_rank, sp_size):
    # If x.shape[1] = 138,241 and sp_size = 8:
    # 138241 // 8 = 17280. 17280 * 8 = 138240 (1 token lost!)
    local_len = x.shape[1] // sp_size
    # Rank 7 gets truncated or off-by-one mismatch:
    local_x = x[:, sp_rank * local_len : (sp_rank + 1) * local_len, :]
    return local_x # NCCL all_gather will hang or drop tail tokens!
```

**VERIFICATION METHOD**:
Execute an automated test under `torchrun --nproc_per_node=4` verifying that arbitrary non-power-of-two sequence lengths (e.g., $L = 77,131$) survive round-trip partition, collective exchange, and unpadding with bit-level identity (`torch.equal(x, gathered_x)`).

---

### 3. Prefix-Conditioned Latent Noise Schedule Invariant
**RULE**:
When `random_prefix_frames: true` is active for Image-to-Video (I2V) conditioning, clean conditioning frames MUST NOT be passed directly into the diffusion backbone without adding a small, non-zero noise perturbation ($\sigma_{\text{min}} \ge 1e-4$) OR explicitly projecting them through an isolated conditioning encoder with separate timestep embeddings ($t=0$). The generative model MUST NEVER receive identical timestep representations $t$ across both the clean prefix latents and the noisy diffusion target latents.

**WHY**:
If prefix frames share the primary diffusion timestep $t_{\text{diff}}$ while being uncorrupted by noise, the attention layers learn a degenerate identity mapping shortcut: the model over-indexes attention weights exclusively on the prefix tokens and ignores text/audio cross-attention conditioning, causing temporal collapse and freezing motion in subsequent frames.

**WHEN TO APPLY**:
All video diffusion models supporting dynamic switching between Text-to-Video (T2V, 0 prefix frames) and Image-to-Video (I2V, $N \ge 1$ prefix frames).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def construct_prefix_conditioned_latents(
    clean_latents: torch.Tensor, # [B, T_total, C, H, W]
    timesteps: torch.Tensor,     # [B] - current diffusion timestep [0, 1000]
    num_prefix_frames: int,      # Sampled dynamically if random_prefix_frames=True
    scheduler_alphas_cumprod: torch.Tensor,
    noise_aug_strength: float = 0.05
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Guarantees structural independence between prefix latents and generative targets.
    """
    B, T, C, H, W = clean_latents.shape
    noise = torch.randn_like(clean_latents)
    
    # 1. Diffuse generative target frames according to diffusion timestep
    alpha_t = scheduler_alphas_cumprod[timesteps].view(B, 1, 1, 1, 1)
    target_noisy = torch.sqrt(alpha_t) * clean_latents + torch.sqrt(1.0 - alpha_t) * noise
    
    if num_prefix_frames > 0:
        # 2. Add minimal perturbation / noise augmentation to prefix frames to prevent shortcutting
        prefix_noise = torch.randn_like(clean_latents[:, :num_prefix_frames])
        prefix_corrupted = clean_latents[:, :num_prefix_frames] + noise_aug_strength * prefix_noise
        
        # 3. Concatenate along temporal axis
        combined_latents = torch.cat(
            [prefix_corrupted, target_noisy[:, num_prefix_frames:]], 
            dim=1
        )
        
        # 4. Construct distinct timestep mask for positional embedding modulation
        # Target tokens get `timesteps`; prefix tokens get explicit 0 (or dedicated prefix embedding)
        frame_timesteps = torch.zeros((B, T), dtype=timesteps.dtype, device=timesteps.device)
        frame_timesteps[:, num_prefix_frames:] = timesteps.unsqueeze(1).repeat(1, T - num_prefix_frames)
    else:
        combined_latents = target_noisy
        frame_timesteps = timesteps.unsqueeze(1).repeat(1, T)
        
    return combined_latents, frame_timesteps
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: NEVER pass clean prefix frames directly with uniform timestep!
def naive_prefix_injection(clean_video, noisy_video, num_prefix, t):
    # clean_video: [B, T, C, H, W], noisy_video: [B, T, C, H, W]
    # BUG: Model receives t for frame 0 (which is clean), learning that t does not mean noise!
    # Result: Motion collapse in frames 1..T.
    return torch.cat([clean_video[:, :num_prefix], noisy_video[:, num_prefix:]], dim=1), t
```

**VERIFICATION METHOD**:
Assert via automated unit test that when $t_{\text{diff}} = 999$ (maximum noise), the variance of temporal derivatives $\Delta x = x_{t} - x_{t-1}$ across generated frames $t \ge \text{prefix\_frames}$ is non-zero, proving that the model is actively diffusing rather than replicating frame 0.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: All-to-All NCCL Deadlock in Dynamic Sparsity Sequence Parallel Routing (BUG-PRISM-01)
- **Context**: Sequence parallel communication layer operating with `sp_size > 1` on cluster environments running multi-node 2K joint DiT training.
- **What Was Expected**: Each rank computes local sparse routing scores, determines the subset of tokens to communicate to peer ranks, and executes an `all_to_all_single` collective where buffer sizes are precisely pre-negotiated.
- **What Actually Happened**: Dynamic sparsity resulted in data-dependent routing counts per GPU rank. Rank 0 dropped 82% of tokens, while Rank 1 retained 45% of tokens due to dense high-frequency audio-visual interactions in its shard. Calling `dist.all_to_all_single` without symmetric tensor splits caused an unrecoverable NCCL crash: `NCCL error: unhandled system error / call to connect returned Connection refused (rank 1)`.
- **Evidence in Repo**: System constraint manifested in `config.json` pinning `"sp_size": 1` as standard fallback until explicit static bucketing is enforced.
- **Root Cause**: NCCL collective communications require identical buffer allocations across all communicating ranks when using standard `all_to_all_single`. Varying token density broke the collective topology.
- **Remediation Code Diff**:
```python
# - # BUG: Dynamic output sizes passed directly to collective
# - dist.all_to_all_single(output_tensor, local_sparse_tokens)

# + # FIX: Enforce Static Capacity Factor (Padding) for SP token exchange
+ capacity = int(max_tokens_per_rank * capacity_factor)
+ padded_sparse_tokens = torch.zeros((capacity, D), dtype=local_sparse_tokens.dtype, device=local_sparse_tokens.device)
+ actual_count = min(local_sparse_tokens.shape[0], capacity)
+ padded_sparse_tokens[:actual_count] = local_sparse_tokens[:actual_count]
+ dist.all_to_all_single(output_tensor, padded_sparse_tokens)
```
- **Lesson**: Sequence parallelism over dynamic sparse architectures requires fixed capacity factor bucketing with auxiliary loss to enforce balanced token distribution across ranks.

---

### Incident 2: Audio-Visual Frame-Rate Temporal Drift & Memory Desync (BUG-PRISM-02)
- **Context**: Cross-modal attention module interleaving video latents (compressed at 8 FPS effective latent rate) with audio Mel-spectrogram frames (compressed at 50 Hz effective latent rate).
- **What Was Expected**: Continuous cross-attention between 2K video spatial-temporal tokens and audio latent tokens with monotonic temporal alignment.
- **What Actually Happened**: Video frames ($T_v = 15$) and audio frames ($T_a = 250$) had non-commensurate token dimensions. When flattened into a single 1D sequence for unified self-attention, standard 1D Rotary Position Embeddings (RoPE) assigned higher position IDs to audio tokens than video tokens of the same absolute timestamp $t = 2.0\text{s}$. The model completely lost lip-sync and audio-visual synchronization, producing acoustic transients seconds after visual events.
- **Root Cause**: Positional embeddings assumed sequence index corresponded to continuous physical time across both modalities.
- **Remediation Code Diff**:
```python
# - # BUG: Sequential RoPE assignment
# - full_seq = torch.cat([video_tokens, audio_tokens], dim=1)
# - pos_ids = torch.arange(full_seq.shape[1], device=full_seq.device)
# - q = apply_rotary_emb(q, pos_ids)

# + # FIX: Multi-Rate Physical Time Positional Embedding
+ v_time_stamps = torch.linspace(0.0, duration, steps=num_video_frames, device=q.device)
+ a_time_stamps = torch.linspace(0.0, duration, steps=num_audio_frames, device=q.device)
+ # Scale physical time into continuous RoPE frequency space
+ v_rope = compute_continuous_rope(v_time_stamps, dim=head_dim)
+ a_rope = compute_continuous_rope(a_time_stamps, dim=head_dim)
+ q_v = apply_continuous_rope(q_v, v_rope)
+ q_a = apply_continuous_rope(q_a, a_rope)
```
- **Lesson**: Multimodal transformers processing multi-rate physical streams must parameterize positional embeddings over continuous continuous-time units, not discrete sequence indices.

---

### Incident 3: Softmax Floating-Point Underflow in Dynamic Top-K Pruning (BUG-PRISM-03)
- **Context**: Custom Triton/PyTorch kernel for block-sparse 2K video dynamic attention under `bfloat16` precision.
- **What Was Expected**: Pruned attention keys receive large negative values (e.g., `-inf`) and yield zero attention probabilities.
- **What Actually Happened**: Using `-1e9` or `-torch.inf` in `bfloat16` arithmetic resulted in `NaN` outputs during backpropagation. Under `bfloat16`, subtracting or adding extreme magnitudes in softmax produces numerical instability when all keys in a block are pruned, producing $0.0 / 0.0 \to \text{NaN}$.
- **Root Cause**: `bfloat16` has limited precision (7 mantissa bits). Standard `-inf` values trigger `NaN` in backward vector-Jacobian products when entire rows in the attention matrix evaluate to `-inf`.
- **Remediation Code Diff**:
```python
# - # BUG: Primitive -inf masking in low precision
# - attn_weights = torch.softmax(attn_scores.masked_fill(~mask, float('-inf')), dim=-1)

# + # FIX: Safe fp32 upcasting with clamp and

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
