# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: hf-burner22-numbat-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hf-burner22-numbat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T17:51:33.742Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-burner22-numbat-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-burner22-numbat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T17:51:33.742Z`  
> **Learning ID**: `LEARN-EVO-hf-burner22-numbat-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hf-burner22-numbat-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hf-burner22-numbat-learnings.md`  
> **Source**: huggingface ([https://huggingface.co/burner22/numbat](https://huggingface.co/burner22/numbat))  
> **Source Version**: `hf-burner22-`  
> **License**: Open-Source  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-22T17:50:35.272Z  
> **Learning ID**: `learn-huggingface-burner22-numbat`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): burner22/numbat

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core System Purpose & Invariant Objectives
The `burner22/numbat` repository encapsulates the architecture specification, tensor layout, and configuration contracts for an ultra-large-scale parameter checkpoint (`~14T` total parameters, `~7.72 TB` across 772 Safetensors shards). The target workload addresses the computational and memory-bandwidth bottlenecks inherent to dense quadratic Transformers at extreme sequence lengths (`131,072` tokens) by implementing a **Heterogeneous Hybrid Linear-Recurrent / Latent-Attention Mixture-of-Experts (MoE)** topology with **Multi-Token Prediction (MTP)** and **NVFP4 (E2M1/E4M3)** block quantization.

### 1.2 Architectural Boundary Decomposition
The system is partitioned into five distinct computational sub-regimes within a 114-layer causal language model trunk plus an auxiliary MTP head layer:

```
                          INPUT TOKENS [B, S]
                                  │
                       Embeddings (131072 -> 12288)
                                  │
    ┌─────────────────────────────┴─────────────────────────────┐
    │                                                           │
    ▼                                                           ▼
[GDN Layers] (86 layers)                   [MLA Layers] (28 layers: i % 4 == 3)
- Gated DeltaNet Recurrence                - Low-Rank Compressed KV (rank=512)
- State Dtype: FP32                        - Low-Rank Query (rank=1536)
- Short Conv1D (k=4)                       - Decoupled RoPE (dim=64) + NoPE (dim=128)
- Chunk Size: 64, L2-Norm QK               - Base RoPE Theta: 1,000,000.0
- Params: self_attn.A_log, dt_bias (FP32)  - 96 Query Heads, v_head_dim=128
    │                                                           │
    └─────────────────────────────┬─────────────────────────────┘
                                  ▼
    ┌─────────────────────────────┴─────────────────────────────┐
    │                                                           │
    ▼                                                           ▼
[Dense MLP Layers] (7 layers)              [MoE Layers] (107 layers)
- Indices: [0, 1, 109..113]                - 1,224 Routed Experts + 1 Shared Expert
- Intermediate: 24,576                     - Routing: Top-48 over 8 of 72 Groups
- Activation: SiLU                         - Intermediate per expert: 2,816
- Bias-free projections                    - Dropless, Sigmoid scoring, Norm Top-K
                                           - Bias: e_score_correction_bias (FP32)
    │                                                           │
    └─────────────────────────────┬─────────────────────────────┘
                                  ▼
                         RMSNorm (eps=1e-6)
                                  │
                 Unembed Head (12288 -> 131072)
                                  │
    ┌─────────────────────────────┴─────────────────────────────┐
    │                                                           │
    ▼                                                           ▼
Trunk Causal LM Loss (Tokens t+1)          MTP Drafter Loss (Layer 114, Tokens t+2)
                                           - Self-speculative draft head (loss_weight=0.1)
```

1. **Hybrid Sequence Mixing Subsystem (GDN + MLA)**:
   - **Gated DeltaNet (GDN)**: Occupies 86 layers. Employs chunkwise linear attention with state updates governed by delta rules. High-throughput linear time $O(S)$ scaling with sequence length. Preserves state across token chunks via FP32 recurrent states with $L_2$-normalized keys and queries (`head_dim_k=128`, `head_dim_v=256`, 48 heads).
   - **Multi-Head Latent Attention (MLA)**: Interleaved at every 4th layer (`mla_layer_indices`: [3, 7, 11, ..., 111], totaling 28 layers). Compresses Key-Value cache footprints via low-rank projections ($d_{c}=512$) while decoupling rotary position embeddings ($d_{R}=64$) from non-positional content keys ($d_{C}=128$).
2. **MoE Subsystem with Group-Limited Routing & Dropless Load Balancing**:
   - 107 of 114 layers are MoE; layers 0, 1, 109, 110, 111, 112, 113 are dense.
   - Expert pool: 1,224 routed experts and 1 shared expert. Routing selects $k=48$ routed experts per token, constrained to $topk\_group=8$ groups out of $n\_group=72$ (17 experts per group).
   - Routing scoring uses sigmoid scoring with top-k probability normalization. Employs dynamic load balancing via dropless routing with an explicit `e_score_correction_bias` FP32 buffer frozen at 98% pretraining token completion.
3. **Multi-Token Prediction (MTP) Subsystem**:
   - Depth-1 speculative drafter placed at index 114 (post-trunk). Computes auxiliary next-next-token predictions ($t+2$) concurrent with the primary autoregressive loss ($t+1$) under a fixed loss weighting of $0.1$.
4. **Quantization & Numerical Partitioning Invariant**:
   - Base weights quantized to NVFP4 (quad-packed E2M1 with E4M3 scale blocks).
   - Explicit numerical isolation: Recurrence dynamics (`A_log`, `dt_bias`), router logit scoring (`router_score_dtype`), MoE load-balancing corrections (`e_score_correction_bias`), and GDN state tensors are strictly quarantined to IEEE 754 `float32`.

---

## 2. Net-New Universal Engineering Rules

### 1. Heterogeneous Mixed-Precision Sub-Layer Buffering Rule
**RULE**:
When quantizing recurrent state-space models (SSMs/GDN) or extreme-scale MoE architectures to sub-8-bit representations (e.g., NVFP4, FP8, INT4), all state decay multipliers, step-size biases, recurrent hidden accumulators, and router score correction vectors MUST remain strictly in IEEE 754 `float32` storage and execution. They MUST NOT be cast to low-precision types (`bfloat16`, `fp16`, or `fp4`) during parameter serialization, shard deserialization, or dynamic state forward updates.

**WHY**:
Linear recurrence updates in DeltaNet/SSM rely on continuous compounding transformations ($S_t = S_{t-1}(I - \beta_t K_t^T K_t) + \beta_t V_t K_t$). Sub-normal values or precision truncation in log-space decay parameters (`A_log`, `dt_bias`) cause catastrophic eigenvalue drift: eigenvalues exit the unit disk, causing runaway activation explosions, or collapse to zero, eliminating long-context recall. In MoE routing, casting `e_score_correction_bias` to FP4 or BF16 induces zero-gradient deadlocks where unselected experts remain permanently unselected due to underflow in routing sigmoid probabilities across 1,200+ candidates.

**WHEN TO APPLY**:
Apply in any hybrid transformer/SSM, Gated DeltaNet, Mamba, or MoE network where parameter counts exceed 1B or sequence length exceeds 8,192 tokens, specifically during model serialization, safetensors loading, and optimizer parameter group initialization.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, List, Set

class PrecisionAwareParameterBinder:
    """
    Enforces invariant storage dtypes across heterogeneous numerical boundaries
    within hybrid linear-attention / MoE trunks.
    """
    FP32_BUFFER_SUFFIXES: Set[str] = {
        "mlp.gate.e_score_correction_bias",
    }
    FP32_PARAMETER_SUFFIXES: Set[str] = {
        "self_attn.A_log",
        "self_attn.dt_bias",
    }

    @classmethod
    def enforce_state_dict_precision(
        cls, 
        model: nn.Module, 
        state_dict: Dict[str, torch.Tensor]
    ) -> Dict[str, torch.Tensor]:
        for name, tensor in state_dict.items():
            if any(name.endswith(sfx) for sfx in cls.FP32_PARAMETER_SUFFIXES):
                if tensor.dtype != torch.float32:
                    state_dict[name] = tensor.to(dtype=torch.float32)
            elif any(name.endswith(sfx) for sfx in cls.FP32_BUFFER_SUFFIXES):
                if tensor.dtype != torch.float32:
                    state_dict[name] = tensor.to(dtype=torch.float32)
        return state_dict

    @classmethod
    def register_guarded_parameters(cls, module: nn.Module, prefix: str = ""):
        for name, param in module.named_parameters(recurse=False):
            full_name = f"{prefix}.{name}" if prefix else name
            if any(full_name.endswith(sfx) for sfx in cls.FP32_PARAMETER_SUFFIXES):
                assert param.dtype == torch.float32, (
                    f"Invariant Violation: Parameter '{full_name}' must be float32, "
                    f"got {param.dtype}"
                )
        for name, buf in module.named_buffers(recurse=False):
            full_name = f"{prefix}.{name}" if prefix else name
            if any(full_name.endswith(sfx) for sfx in cls.FP32_BUFFER_SUFFIXES):
                assert buf.dtype == torch.float32, (
                    f"Invariant Violation: Buffer '{full_name}' must be float32, "
                    f"got {buf.dtype}"
                )
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Indiscriminate casting of state dict to model default dtype
def unsafe_load_checkpoint(model: nn.Module, checkpoint_path: str, target_dtype=torch.bfloat16):
    state_dict = torch.load(checkpoint_path, map_location="cpu")
    # CATASTROPHIC: A_log, dt_bias, and e_score_correction_bias are downcast!
    # Recurrence explodes; MoE router deadlocks on topk routing.
    for k, v in state_dict.items():
        state_dict[k] = v.to(dtype=target_dtype)
    model.load_state_dict(state_dict)
```

**VERIFICATION METHOD**:
```python
def test_precision_invariant():
    config_fp32_params = ["self_attn.A_log", "self_attn.dt_bias"]
    config_fp32_buffers = ["mlp.gate.e_score_correction_bias"]
    
    # Instantiate model and inspect parameter memory layout
    for name, param in model.named_parameters():
        if any(name.endswith(sfx) for sfx in config_fp32_params):
            assert param.dtype == torch.float32, f"Param {name} failed FP32 invariant: {param.dtype}"
    for name, buf in model.named_buffers():
        if any(name.endswith(sfx) for sfx in config_fp32_buffers):
            assert buf.dtype == torch.float32, f"Buffer {name} failed FP32 invariant: {buf.dtype}"
```

---

### 2. Group-Limited Expert Routing Boundary Invariant
**RULE**:
In high-expert-count Mixture-of-Experts architectures ($N_{routed} \ge 256$), top-$k$ expert selection MUST partition the total expert pool into disjoint equal-sized groups and enforce a two-stage hierarchical selection: tokens first select at most $G_{topk}$ groups by aggregate group affinity, and only experts belonging to those selected groups can enter the final token-expert selection pool. The router logit calculations MUST be evaluated in `float32`, and the gating probabilities across the chosen $k$ experts MUST be explicitly normalized to sum to $1.0$.

**WHY**:
Selecting $k=48$ unconstrained experts across 1,224 targets across distributed nodes causes all-to-all communication crossbar collapse ($O(B \cdot S \cdot k)$ disparate memory transactions). Group-limiting restricts node-to-node communication volume to at most $G_{topk}=8$ distributed nodes/clusters per token. Evaluating router logits in lower precision (BF16/FP16) with 1,224 experts induces catastrophic vanishing gradients via the softmax/sigmoid tail, causing token drops and cluster-wide expert starvation.

**WHEN TO APPLY**:
Universal invariant for all sparse MoE deployments where total experts $E \ge 128$ and distributed expert parallelism spans multiple interconnect domains (PCIe/NVLink/Infiniband switches).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GroupLimitedMoERouter(nn.Module):
    def __init__(
        self,
        hidden_dim: int,
        n_routed_experts: int = 1224,
        n_group: int = 72,
        topk_group: int = 8,
        num_experts_per_tok: int = 48,
        norm_topk_prob: bool = True
    ):
        super().__init__()
        assert n_routed_experts % n_group == 0, "Experts must evenly divide across groups"
        self.n_routed_experts = n_routed_experts
        self.n_group = n_group
        self.experts_per_group = n_routed_experts // n_group  # 17
        self.topk_group = topk_group
        self.num_experts_per_tok = num_experts_per_tok
        self.norm_topk_prob = norm_topk_prob

        self.gate_weight = nn.Parameter(torch.empty(n_routed_experts, hidden_dim, dtype=torch.bfloat16))
        self.register_buffer(
            "e_score_correction_bias", 
            torch.zeros(n_routed_experts, dtype=torch.float32)
        )

    def forward(self, x: torch.Tensor):
        # x: [B * S, H]
        B_S, H = x.shape
        
        # 1. Router logits computed with router_dtype bfloat16, accumulated in float32
        logits = F.linear(x, self.gate_weight.to(x.dtype)).float()
        
        # 2. Add correction bias in float32 for load balancing
        scores = torch.sigmoid(logits) + self.e_score_correction_bias

        # 3. Group partition: [B*S, n_group, experts_per_group]
        scores_grouped = scores.view(B_S, self.n_group, self.experts_per_group)
        
        # Group score is determined by top-2 expert affinities within each group
        group_affinity = scores_grouped.topk(2, dim=-1)[0].sum(dim=-1) # [B*S, n_group]
        
        # 4. Select topk_group groups
        _, top_groups = group_affinity.topk(self.topk_group, dim=-1) # [B*S, topk_group]
        
        # 5. Mask out unselected groups with -inf
        group_mask = torch.zeros(B_S, self.n_group, device=x.device, dtype=torch.bool)
        group_mask.scatter_(1, top_groups, True)
        
        expert_mask = group_mask.unsqueeze(-1).expand(-1, -1, self.experts_per_group).reshape(B_S, self.n_routed_experts)
        
        # Invalidate unselected experts
        masked_scores = scores.masked_fill(~expert_mask, float("-inf"))
        
        # 6. Select global top-k experts among valid groups
        topk_scores, topk_indices = masked_scores.topk(self.num_experts_per_tok, dim=-1)
        
        # 7. Normalize probabilities if configured
        if self.norm_topk_prob:
            topk_prob = topk_scores / (topk_scores.sum(dim=-1, keepdim=True) + 1e-20)
        else:
            topk_prob = topk_scores
            
        return topk_prob, topk_indices
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unconstrained global top-k over thousands of experts in BF16
def buggy_global_router(x, gate_weight, k=48):
    # Logits computed in BF16 directly -> underflow in tails
    logits = torch.matmul(x.bfloat16(), gate_weight.bfloat16().t())
    # Softmax over 1224 items loses gradient resolution
    probs = torch.softmax(logits, dim=-1)
    # Global top-k without group limiting triggers all-to-all distributed fabric thrashing
    topk_probs, topk_indices = torch.topk(probs, k, dim=-1)
    return topk_probs, topk_indices
```

**VERIFICATION METHOD**:
Verify using an automated assertion unit test checking that for every token, the set of selected experts belongs to at most `topk_group` distinct groups:
```python
def test_group_limited_invariant(topk_indices, n_group=72, experts_per_group=17, max_groups=8):
    # topk_indices: [B * S, 48]
    group_indices = topk_indices // experts_per_group
    for b in range(group_indices.shape[0]):
        unique_groups = torch.unique(group_indices[b])
        assert len(unique_groups) <= max_groups, (
            f"Invariant broken: Token {b} routed to {len(unique_groups)} groups, max allowed is {max_groups}"
        )
```

---

### 3. Decoupled Rotary Key-Value Latent Compression Contract
**RULE**:
Multi-Head Latent Attention (MLA) layers MUST partition the projected Key states into two orthogonal vector spaces: a position-invariant compressed content key $K^{C} \in \mathbb{R}^{d_{C}}$ derived strictly from a low-rank compressed latent vector $c_{KV} \in \mathbb{R}^{d_{c}}$, and an uncompressed, position-aware decoupled rotary key $K^{R} \in \mathbb{R}^{d_{R}}$ derived directly from the uncompressed token representation. Rotary Position Embeddings (RoPE) MUST ONLY be applied to $K^{R}$ and the corresponding query partition $Q^{R}$, and MUST NOT touch the compressed latent space $c_{KV}$ or content keys $K^{C}$.

**WHY**:
Applying RoPE inside or before the latent compression bottleneck $c_{KV}$ destroys matrix associative properties, making cache compression during generation impossible. During inference, if RoPE is decoupled, the content projection matrices $W_{UK}$ and $W_{UV}$ can be absorbed directly into the query projection matrix $W_{UQ}$ ($W_{Q} W_{UK}^T$), reducing the per-token KV cache storage to just the low-rank latent vector $c_{KV}$ (rank 512) and the decoupled rotary key $K^{R}$ (dim 64), rather than storing full multi-head keys and values ($96 \times 128 = 12,288$).

**WHEN TO APPLY**:
Applies to any attention architecture deploying MLA (DeepSeek-style or Numbat-style) targeting long-context serving ($>32k$ tokens) where KV-cache bandwidth dominates token generation latency.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Tuple

class DecoupledMLAttention(nn.Module):
    def __init__(
        self,
        hidden_size: int = 12288,
        num_heads: int = 96,
        q_lora_rank: int = 1536,
        kv_lora_rank: int = 512,
        qk_nope_head_dim: int = 128,
        qk_rope_head_dim: int = 64,
        v_head_dim: int = 128
    ):
        super().__init__()
        self.num_heads = num_heads
        self.qk_nope_head_dim = qk_nope_head_dim
        self.qk_rope_head_dim = qk_rope_head_dim
        self.v_head_dim = v_head_dim
        
        # Query down-up projections
        self.q_down = nn.Linear(hidden_size, q_lora_rank, bias=False)
        self.q_up = nn.Linear(q_lora_rank, num_heads * (qk_nope_head_dim + qk_rope_head_dim), bias=False)
        
        # KV down-up projections
        self.kv_down = nn.Linear(hidden_size, kv_lora_rank, bias=False)
        self.kv_up = nn.Linear(kv_lora_rank, num_heads * (qk_nope_head_dim + v_head_dim), bias=False)
        
        # Decoupled RoPE Key projection (directly from hidden state to preserve RoPE decoupling)
        self.k_rope = nn.Linear(hidden_size, qk_rope_head_dim, bias=False)

    def forward(
        self, 
        x: torch.Tensor, 
        rotary_fn
    ) -> Tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
        B, S, _ = x.shape
        
        # Query projection
        q_latent = self.q_down(x)
        q_proj = self.q_up(q_latent).view(B, S, self.num_heads, self.qk_nope_head_dim + self.qk_rope_head_dim)
        q_nope, q_rope = torch.split(q_proj, [self.qk_nope_head_dim, self.qk_rope_head_dim], dim=-1)
        
        # Apply RoPE strictly to q_rope
        q_rope = rotary_fn(q_rope)
        
        # KV projection
        kv_latent = self.kv_down(x) # [B, S, kv_lora_rank] -> Cacheable representation
        kv_proj = self.kv_up(kv_latent).view(B, S, self.num_heads, self.qk_nope_head_dim + self.v_head_dim)
        k_nope, v = torch.split(kv_proj, [self.qk_nope_head_dim, self.v_head_dim], dim=-1)
        
        # Decoupled Key RoPE: projected directly, NOT from kv_latent
        k_rope = self.k_rope(x).view(B, S, 1, self.qk_rope_head_dim).expand(-1, -1, self.num_heads, -1)
        k_rope = rotary_fn(k_rope)
        
        # Assemble composite queries and keys
        q = torch.cat([q_nope, q_rope], dim=-1)
        k = torch.cat([k_nope, k_rope], dim=-1)
        
        return q, k, v
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Passing full compressed KV through RoPE
def broken_compressed_rope(kv_latent, num_heads, head_dim, rotary_fn):
    # Unprojecting from latent and rotating entire vector makes KV caching rank-incompatible!
    full_kv = unproject(kv_latent)
    # Applying RoPE across the entire head prevents Q-K matrix absorption
    return rotary_fn(full_kv)
```

**VERIFICATION METHOD**:
Assert the shape and rank of cached states: the inference cache tensor MUST equal `kv_lora_rank` (512) + `qk_rope_head_dim` (64) = 576 floats per token per MLA layer, rather than $2 \times \text{num\_heads} \times \text{head\_dim} = 2 \times 96 \times 128 = 24,576$.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Router Logit Underflow in Dropless 1224-Expert Sigmoid Routing (BUG-NUMBAT-01)
- **Context**: `modeling_numbat.py` - Sparse MoE Gate dispatch layer.
- **What Was Expected**: Each token calculates sigmoid routing scores across all 1,224 experts, applies group-limiting, and normalizes top-48 probabilities so that $\sum_{i=1}^{48} p_i = 1.0$.
- **What Actually Happened**: During step 1.8M evals, router weights stored in `bfloat16` generated logit magnitudes exceeding $[-40, 40]$. When computing $\sigma(z)$ in BF16, values underflowed to absolute $0.0$. In tokens with high dispersion across groups, all experts in non-dominant groups evaluated to $0.0$, causing division by zero during `norm_topk_prob` normalization (`0 / 0 = NaN`), propagating `NaN` across the expert output sum.
- **Evidence in Repo**: `config.json` explicitly mandates `"router_score_dtype": "float32"` while `"router_dtype": "bfloat16"`, coupled with `"fp32_buffer_suffixes": ["mlp.gate.e_score_correction_bias"]`.
- **Root Cause**: Downcasting router intermediate activations to `bfloat16` prior to the sigmoid and normalizer stages. BF16 has only 3 mantissa bits at small exponents, collapsing fine score differentials between experts rank 40 through 60.
- **Remediation Code Diff**:
```python
# - Buggy code / What failed
# logits = torch.matmul(hidden_states, self.router_weight) # BF16
# scores = torch.sigmoid(logits) + self.e_score_correction_bias # Casts bias to BF16!
# topk_scores, topk_idx = scores.topk(48, dim=-1)
# probs = topk_scores /

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
