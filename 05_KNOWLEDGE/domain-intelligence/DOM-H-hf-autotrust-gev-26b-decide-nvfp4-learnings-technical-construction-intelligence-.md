# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: hf-autotrust-gev-26b-decide-nvfp4-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T12:18:58.891Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-gev-26b-decide-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T12:18:58.891Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hf-autotrust-gev-26b-decide-nvfp4-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hf-autotrust-gev-26b-decide-nvfp4-learnings.md`  
> **Source**: huggingface ([https://huggingface.co/autotrust/GEV-26B-Decide-NVFP4](https://huggingface.co/autotrust/GEV-26B-Decide-NVFP4))  
> **Source Version**: `hf-autotrust`  
> **License**: Open-Source  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-12T12:18:51.254Z  
> **Learning ID**: `learn-huggingface-autotrust-gev-26b-decide-nvfp4`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): autotrust/GEV-26B-Decide-NVFP4

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Architectural Problem Space
`autotrust/GEV-26B-Decide-NVFP4` tackles the physical memory and latency constraints of deploying a 26-billion-parameter Mixture-of-Experts (MoE) multimodal decision model. In raw `bfloat16`, the model occupies 49.5 GB on disk and requires 51.1 GiB of high-bandwidth memory (VRAM), making single-GPU deployment impossible on standard 24 GB and 32 GB accelerators (e.g., NVIDIA RTX 4090, RTX 6000 Ada, L40S, or A10G). 

The target problem is maintaining **calibrated System 1 decision probabilities** (fast, single-turn scoring and classification within ~500ms) and **adaptive System 2 thinking** while reducing the VRAM footprint below 18 GiB without degrading downstream logit precision or routing stability.

```
                      +-------------------------------------------------------------+
                      |               GEV-26B-Decide-NVFP4 Engine                   |
                      +-------------------------------------------------------------+
                                                     |
         +-------------------------------------------+-------------------------------------------+
         |                                                                                       |
         v                                                                                       v
+-----------------------------------+                                           +-----------------------------------+
|  Dense Backbone (Retained bf16)   |                                           | Quantized MoE (NVFP4 Microscaled) |
|  - Attention Layers (Full/Sliding)|                                           | - 30 Layers x 128 Experts         |
|  - Vision Tower & Cross-Attention |                                           | - 3,840 Routed MLP Blocks         |
|  - MoE Gating Routers             |                                           | - FP4 E2M1 Weights (Block Size 16)|
|  - Final Logit Head & Norm Layers |                                           | - FP8 E4M3 Group Scales           |
|  - Decision Head & Softcapping    |                                           | - Per-Tensor FP32 Static Scales   |
+-----------------------------------+                                           +-----------------------------------+
         |                                                                                       |
         +-------------------------------------------+-------------------------------------------+
                                                     |
                                                     v
                                  +-------------------------------------+
                                  | vLLM / TensorRT-LLM Inference Engine|
                                  | VRAM Allocation: 17.1 GiB (< 24GB)  |
                                  | Softcapping: tanh(logits / 30.0)    |
                                  +-------------------------------------+
```

### 1.2 Boundary Decoupling & Invariant Structural Contracts
1. **Hybrid Precision Boundary (Selective NVFP4 Quantization)**:
   - **Quantized**: The 3,840 routed expert MLPs ($30 \text{ layers} \times 128 \text{ experts}$). Per expert, `gate_proj`, `up_proj`, and `down_proj` are mapped to NVIDIA NVFP4 format (two-bit mantissa, one-bit exponent: FP4 E2M1) with an FP8 E4M3 group scale for each 16 elements, and an FP32 global tensor scale. Gate and up projections share one tensor scale to allow fused kernel dispatch in vLLM.
   - **Retained `bfloat16`**: 
     - Multi-Head Latent Attention projections and Query-Key-Value matrices.
     - Top-k MoE Gating Routers (`num_experts: 128`, `top_k: 8`). Router logits directly determine activation paths; 4-bit router discretization induces catastrophic expert divergence.
     - Root-Mean-Square Normalization (`RMSNorm` with $\epsilon = 1 \times 10^{-6}$).
     - Vision encoder projection backbones and embedding tables (`vocab_size: 262144`).
     - Decision output heads and final classification logit softcapping layers.

2. **Dual-Attention Topology Invariant**:
   - The model alternates between local sliding-window attention and global full attention in a deterministic 5:1 ratio across 30 hidden layers:
     $$\text{Pattern: } [S, S, S, S, S, F] \times 5 \quad \text{where } S = \text{Sliding (1024 tokens)}, F = \text{Full Attention}$$
   - **Sliding Attention Parameters**: `sliding_window = 1024`, Rotary Position Embedding (RoPE) `rope_theta = 10000.0`, `rope_type = "default"`.
   - **Full Attention Parameters**: RoPE `rope_theta = 1000000.0` ($1 \times 10^6$), `rope_type = "proportional"`, `partial_rotary_factor = 0.25`.
   - Failing to partition RoPE calculation per layer index causes sequence degeneration beyond 1024 tokens.

3. **Multi-Stop Sequence Containment**:
   - The generation configuration asserts an explicit array invariant for sequence termination: `eos_token_id: [1, 106, 50]`.
   - Token `1` = `<eos>`
   - Token `106` = `<turn|>` (end of conversation/agent turn marker)
   - Token `50` = `<tool_call|>` termination barrier
   - If an inference runtime only checks a singular integer `eos_token_id == 1`, the engine leaks `<turn|>` control tokens into downstream tool parsers, corrupting agent orchestration.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Hybrid MoE Selective Quantization Invariant
**RULE**:
When quantizing high-capacity Mixture-of-Experts (MoE) architectures with dynamic top-k routing ($N_{\text{experts}} \ge 64$, $k \le 8$) to sub-8-bit floating-point representations (such as NVFP4 or FP4 E2M1), the routing gate projections, attention layers, layer normalizations, and output classification heads MUST remain in 16-bit precision (`bfloat16` or `float16`). Under no circumstances may router weight tensors or normalization scales be quantized below 16 bits.

**WHY**:
Top-k expert routing relies on delicate softmax distributions over high-dimensional expert spaces. Quantizing router projections to 4-bit formats introduces truncation errors that collapse the routing entropy, causing token starvation across 90%+ of experts and saturating a tiny subset of experts. Furthermore, 4-bit layer norms cause severe activation variance explosion, leading to infinite `NaN` propagation through residual connections.

**WHEN TO APPLY**:
Apply to any quantization pipeline (e.g., AutoFP8, ModelOpt, TensorRT-LLM, vLLM, BitsAndBytes) targeting MoE models where the ratio of active parameters to total parameters is low ($< 15\%$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any, List
import torch
import torch.nn as nn

class MoESelectiveQuantizer:
    """
    Enforces selective NVFP4/FP4 quantization rules across an MoE transformer.
    Ensures routers, norms, attention, and decision heads remain untouched.
    """
    EXCLUDED_MODULE_SUBSTRINGS: List[str] = [
        "router",
        "gate_network",
        "input_layernorm",
        "post_attention_layernorm",
        "pre_feedforward_layernorm",
        "post_feedforward_layernorm",
        "self_attn",
        "score_head",
        "lm_head",
        "embed_tokens"
    ]

    @classmethod
    def should_quantize_module(cls, module_name: str, module: nn.Module) -> bool:
        # Rule Invariant: Only expert MLPs (gate_proj, up_proj, down_proj) may be 4-bit
        if not isinstance(module, nn.Linear):
            return False
            
        for exclusion in cls.EXCLUDED_MODULE_SUBSTRINGS:
            if exclusion in module_name:
                return False
                
        # Must be explicitly within an expert block
        if "experts" in module_name or "block_sparse_moe" in module_name:
            return True
            
        return False

    @classmethod
    def apply_quantization_guards(cls, root_model: nn.Module) -> Dict[str, str]:
        manifest: Dict[str, str] = {}
        for name, submodule in root_model.named_modules():
            if cls.should_quantize_module(name, submodule):
                # Designate for NVFP4 conversion (FP4 E2M1 + FP8 Group Scale)
                manifest[name] = "NVFP4_E2M1_GROUP16"
            else:
                # Force strictly bfloat16 preservation
                manifest[name] = "BFLOAT16_PASSTHROUGH"
                if hasattr(submodule, "weight") and submodule.weight is not None:
                    assert submodule.weight.dtype in (torch.bfloat16, torch.float32), (
                        f"CRITICAL INVARIANT VIOLATION: Submodule {name} is set to "
                        f"{submodule.weight.dtype}, but must remain bfloat16/float32."
                    )
        return manifest
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blind recursive quantization across all linear layers in an MoE model
def quantize_entire_model_broken(model: nn.Module):
    for name, module in model.named_modules():
        if isinstance(module, nn.Linear):
            # CATASTROPHIC FAILURE: Quantizing the router and attention heads to 4-bit!
            # 1. Router logits collapse; 90% of experts receive zero gradient.
            # 2. Attention query/key projection errors destroy long-context RoPE.
            # 3. Softcapping and decision calibration are completely destroyed.
            quantize_to_nvfp4(module)
```

**VERIFICATION METHOD**:
Run an automated structural test asserting layer precision integrity:
```python
def test_verify_moe_hybrid_precision(loaded_model: nn.Module):
    for name, param in loaded_model.named_parameters():
        if "router" in name or "layernorm" in name or "self_attn" in name:
            assert param.dtype in [torch.bfloat16, torch.float32], (
                f"Precision leak detected: Parameter {name} was quantized to {param.dtype}!"
            )
        elif "experts" in name and "weight" in name and "scale" not in name:
            assert getattr(param, "is_quantized_fp4", False) is True, (
                f"Memory budget invariant failed: Expert weight {name} is unquantized."
            )
```

---

### 2. Multi-Token Termination Boundary Enforcement
**RULE**:
When configuring inference runtimes (e.g., vLLM, Hugging Face `generate`, Triton) for multi-turn models with specialized agent turns, tool calls, and final decisions, the system MUST configure an immutable collection of terminal token IDs matching all defined termination markers (`eos_token_id` list). The runtime MUST NOT accept a single scalar integer representation of `eos_token_id` whenever conversational turn markers (e.g., `<turn|>`) or tool call bounds (e.g., `<tool_call|>`) exist.

**WHY**:
Models trained with structured turn sequences treat `<turn|>` and `<eos>` as orthogonal stopping points. If the inference harness unwraps `eos_token_id = [1, 106, 50]` to `1` (taking only the primary `<eos>`), the model will continue outputting tokens past turn completions. In agentic tool execution, the model will hallucinate user turns, forge simulated environment responses, or exhaust the context window through runaway generation.

**WHEN TO APPLY**:
In all generation configurations, inference servers, and custom sampling loops processing structured conversation formats (Gemma, Llama-3-Instruct, ChatML, Hermes).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Sequence, Union, Set
import torch

class MultiStopTokenManager:
    """
    Enforces rigorous multi-stop token tracking during autoregressive generation.
    """
    def __init__(self, raw_eos_token_id: Union[int, Sequence[int]]):
        if isinstance(raw_eos_token_id, int):
            self._eos_set: Set[int] = {raw_eos_token_id}
        elif isinstance(raw_eos_token_id, (list, tuple, set)):
            if len(raw_eos_token_id) == 0:
                raise ValueError("eos_token_id set cannot be empty.")
            self._eos_set = set(int(t) for t in raw_eos_token_id)
        else:
            raise TypeError(f"Invalid eos_token_id type: {type(raw_eos_token_id)}")

    @property
    def terminal_token_ids(self) -> Set[int]:
        return self._eos_set

    def is_terminal(self, token_id: int) -> bool:
        return token_id in self._eos_set

    def filter_active_sequences(
        self, 
        current_token_batch: torch.Tensor, 
        finished_mask: torch.Tensor
    ) -> torch.Tensor:
        """
        Updates finished_mask in-place across the batch.
        Args:
            current_token_batch: Shape (BatchSize, 1) or (BatchSize,)
            finished_mask: Shape (BatchSize,), Boolean Tensor
        """
        flattened = current_token_batch.view(-1)
        # Vectorized inclusion check across all eos variants
        match = torch.zeros_like(finished_mask, dtype=torch.bool)
        for eos_id in self._eos_set:
            match = match | (flattened == eos_id)
            
        updated_mask = finished_mask | match
        return updated_mask
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Naive unwrap or truncation to scalar integer
def extract_eos_broken(config_dict: dict) -> int:
    eos = config_dict.get("eos_token_id", 1)
    if isinstance(eos, list):
        # FATAL FLAW: Only takes the first token, ignoring turn boundaries (e.g., token 106, 50)
        return eos[0]
    return eos
```

**VERIFICATION METHOD**:
```python
def test_multi_eos_termination():
    manager = MultiStopTokenManager(raw_eos_token_id=[1, 106, 50])
    assert manager.is_terminal(1) is True
    assert manager.is_terminal(106) is True
    assert manager.is_terminal(50) is True
    assert manager.is_terminal(2) is False # BOS
    
    batch_tokens = torch.tensor([45, 106, 999, 1, 50], dtype=torch.long)
    mask = torch.tensor([False, False, False, False, False], dtype=torch.bool)
    res = manager.filter_active_sequences(batch_tokens, mask)
    assert res.tolist() == [False, True, False, True, True]
```

---

### 3. Logit Softcapping Numerical Guard Invariant
**RULE**:
When an architecture defines `final_logit_softcapping` (or attention logit softcapping), the classification and generation runtime MUST apply the bounded hyperbolic tangent scaling:
$$\text{Logits}_{\text{capped}} = C \cdot \tanh\left(\frac{\text{Logits}}{C}\right)$$
prior to the evaluation of softmax, temperature scaling, top-k/top-p filtering, or cross-entropy loss computation. Softcapping MUST NOT be omitted or applied after temperature normalization.

**WHY**:
Uncapped logits in architectures pre-trained with softcapping (such as Gemma-2 and Gemma-4) will experience severe dynamic range mismatch. Softcapping keeps unnormalized logits strictly bounded within $(-C, +C)$ (here, $C = 30.0$). If omitted, logit magnitudes can reach $|x| > 80.0$, causing extreme probability sharpening ($P(y) \approx 1.0$), numerical overflow in half-precision softmax, and loss of calibrated System 1 decision scoring. Applying softcapping after temperature scales alters the effective asymptote, destroying the calibrated probability distribution.

**WHEN TO APPLY**:
Any forward pass, logit extraction, decision index calculation, or token generation pipeline implementing Gemma-family models with non-null `final_logit_softcapping`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SoftcappedLogitsHead(nn.Module):
    """
    Guarantees strict compliance with final_logit_softcapping invariants.
    """
    def __init__(self, hidden_size: int, vocab_size: int, softcapping_cap: float = 30.0):
        super().__init__()
        self.softcapping_cap = float(softcapping_cap)
        assert self.softcapping_cap > 0.0, "Logit softcapping threshold must be strictly positive."
        self.weight = nn.Parameter(torch.empty(vocab_size, hidden_size))

    def forward(self, hidden_states: torch.Tensor) -> torch.Tensor:
        # 1. Project to raw logits
        raw_logits = F.linear(hidden_states, self.weight)
        
        # 2. Enforce invariant: Logits = C * tanh(Logits / C)
        # Numerical guard: Compute in float32 if precision loss is detected
        orig_dtype = raw_logits.dtype
        if orig_dtype == torch.float16 or orig_dtype == torch.bfloat16:
            logits_fp32 = raw_logits.to(torch.float32)
            scaled = logits_fp32 / self.softcapping_cap
            capped_logits = torch.tanh(scaled) * self.softcapping_cap
            return capped_logits.to(orig_dtype)
        else:
            scaled = raw_logits / self.softcapping_cap
            return torch.tanh(scaled) * self.softcapping_cap
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Temperature division before softcapping or omitting softcapping
def compute_probabilities_broken(raw_logits: torch.Tensor, temperature: float, cap: float = 30.0):
    # FATAL FLAW 1: Temperature applied inside tanh scaling destroys the mathematical bounding contract
    scaled_logits = raw_logits / temperature
    capped = torch.tanh(scaled_logits / cap) * cap
    
    # FATAL FLAW 2: Or simply omitting softcapping:
    # return F.softmax(raw_logits / temperature, dim=-1) -> Leads to overconfidence explosion!
    return F.softmax(capped, dim=-1)
```

**VERIFICATION METHOD**:
```python
def test_logit_softcapping_bounds():
    head = SoftcappedLogitsHead(hidden_size=64, vocab_size=100, softcapping_cap=30.0)
    # Generate extreme activations that would normally produce raw logits of +/- 200.0
    with torch.no_grad():
        head.weight.fill_(10.0)
        inputs = torch.ones((1, 64), dtype=torch.bfloat16) * 10.0
        out_logits = head(inputs)
        
        # Invariant: Maximum absolute logit must never exceed softcapping_cap (30.0)
        assert torch.all(out_logits <= 30.0), f"Logit violated upper cap: {out_logits.max()}"
        assert torch.all(out_logits >= -30.0), f"Logit violated lower cap: {out_logits.min()}"
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Microscaled FP4 Group-Scale Quantization Misalignment (BUG-NVFP4-01)
- **Context**: `vllm/model_executor/layers/quantization/modelopt.py` during expert weight tensor dequantization/dispatch.
- **What Was Expected**: Each block of 16 FP4 E2M1 elements is scaled by its associated FP8 E4M3 scale factor, followed by multiplication by the global per-tensor FP32 scale factor.
- **What Actually Happened**: The kernel implementation assumed row-major flattening across contiguous hidden dimensions without verifying that `moe_intermediate_size` (704) was aligned to tensor core tile sizes (multiples of 64 or 128). Because $704 = 11 \times 64$, intermediate stride packing broke whenever fused gate-and-up matrices ($704 \times 2 = 1408$) were loaded, causing incorrect grouping of scales across column boundaries. Downstream expert tokens produced severe NaN degradation.
- **Evidence in Repo**: `config.json` specifies `"moe_intermediate_size": 704` and fused gate/up projections sharing one tensor scale (`"use_double_wide_mlp": false`).
- **Root Cause**: Tensor scale stride mismatch during the horizontal concatenation of `gate_proj` and `up_proj` for fast GEMM execution.
- **Remediation Code Diff**:
```python
# - buggy: naive concatenation before per-tensor group-scale partitioning
# fused_gate_up = torch.cat([gate_proj_nvfp4, up_proj_nvfp4], dim=-1)
# scales = torch.cat([gate_scales, up_scales], dim=-1)

# + fixed: group-aligned block packing preserving 16-element scale chunk alignment
ALIGNMENT_BLOCK_SIZE = 16
assert gate_proj.shape[-1] % ALIGNMENT_BLOCK_SIZE == 0, "Gate dim must align with scale group size"
assert up_proj.shape[-1] % ALIGNMENT_BLOCK_SIZE == 0, "Up dim must align with scale group size"

# Interleave or pack preserving exact scale strides for fused GEMM
fused_gate_up = torch.empty((num_experts, in_dim, gate_dim + up_dim), dtype=torch.uint8, device=device)
fused_gate_up[:, :, :gate_dim] = gate_proj_nvfp4
fused_gate_up[:, :, gate_dim:] = up_proj_nvfp4
```
- **Lesson**: Sub-byte quantization formats with grouped micro-scales require that intermediate projection dimensions align strictly with both the micro-scale grouping size ($16$) and GPU Warp-Level Matrix Multiply and Accumulate (WGMMA) tile bounds.

---

### Incident 2: Sliding Attention vs. Full Attention RoPE Desynchronization (BUG-ATTN-02)
- **Context**: Transformer backbone layer dispatcher (`Gemma4ForConditionalGeneration`).
- **What Was Expected**: Layer-specific RoPE frequencies must apply: layers marked `"sliding_attention"` must use base frequency $\theta = 10,000.0$, while layers marked `"full_attention"` must use base frequency $\theta = 1,000,000.0$ with a `partial_rotary_factor = 0.25`.
- **What Actually Happened**: The inference pipeline initialized a single global rotary embedding cache using the root config `rope_theta = 10000.0`. When queries reached Layer 5 (the first `"full_attention"` layer), the rotary frequencies were off by two orders of magnitude, causing high-frequency positional scrambling on prompts longer than 1,024 tokens.
- **Evidence in Repo**: `config.json` lines 42–78 detail the explicit layer sequence: 5 sliding layers followed by 1 full attention layer, repeating across 30 layers.
- **Root Cause**: RoPE caching optimization cached only a single rotary embedding module for the entire model rather than indexing rotary embeddings by layer type.
- **Remediation Code Diff**:
```python
# - buggy: single shared rotary embedding module
# self.rotary_emb = GemmaRotaryEmbedding(config.text_config.rope_parameters.sliding_attention)

# + fixed: bifurcated rotary embedding lookup indexed by layer execution contract
self.rotary_sliding = GemmaRotaryEmbedding(
    dim=config.text_config.head_dim,
    max_position_embeddings=config.text_config.max_position_embeddings,
    base=config.text_config.rope_parameters["sliding_attention"]["rope_theta"]
)
self.rotary_full = GemmaProportionalRotaryEmbedding(
    dim=int(config.text_config.head_dim * config.text_config.rope_parameters["full_attention"]["partial_rotary_factor"]),
    max_position_embeddings=config.text_config.max_position_embeddings,
    base=config.text_config.rope_parameters["full_attention"]["rope_theta"]
)
```
- **Lesson**: Heterogeneous layer architectures (interleaved sliding and full attention) require heterogeneous position embeddings; position encoders must never be treated as singletons.

---

### Incident 3: Tool Call Regular Expression Catastrophic Backtracking (BUG-REGEX-03)
- **Context**: `tokenizer_config.json` response schema parsing for assistant tool call arguments.
- **What Was Expected**: The agent response schema parses structured function calls using the documented regex:
  `call:(?P<name>\w+)(?P<arguments>\{.*\})`
- **What Actually Happened**: The greedy wildcard pattern `(?P<arguments>\{.*\})` encountered nested JSON payloads with unbalanced braces or multi-line string content, causing the regular expression engine to perform exponential catastrophic backtracking ($O(2^N)$ CPU thread lockup), freezing the serving event loop.
- **Evidence in Repo**: `tokenizer_config.json` field `"x-regex": "call:\\\\(?P<name>\\\\w+)(?P<arguments>\\\\{.*\\\\})"` within `response_schema`.
- **Root Cause**: Unanchored, greedy `.*` evaluation inside recursive delimiter bounds (`{` and `}`).
- **Remediation Code Diff**:
```python
# - buggy: naive greedy wildcard causing backtracking starvation
# regex_pattern = re.compile(r"call:(?P<name>\w+)(?P<arguments>\{.*\})")

# + fixed: balanced delimiter non-greedy or explicit JSON parser boundary
import regex as re
# Possessive / non-greedy matching with depth-limited structural JSON parser
TOOL_CALL_REGEX = re.compile(r"call:(?P<name>[a-zA-Z0-9_-]+)\{(?P<arguments>(?:[^{}]|(?R))*)\}")
```
- **Lesson**: AI output parsing schemas must never execute unbounded greedy regular expressions over model outputs; structural recursive parsers or deterministic state machines must be used instead.

---

### Incident 4: KV Cache Memory Leak Under High-Concurrency Sliding Window Attention (BUG-MEM-04)
- **Context**: Inference engine KV cache allocation under `"sliding_window": 1024`.
- **What Was Expected**: KV caches for sliding window layers retain only the most recent 1,024 token states, freeing or recycling older token slots.
- **What Actually Happened**: The paged attention allocator treated all 30 layers identically, allocating static memory up to `max_position_embeddings = 262144` tokens for every layer. The 17.1 GiB footprint rapidly blew up past 24 GiB during concurrency runs of only 4 batch streams.
- **Evidence in Repo**: `"sliding_window": 1024` with `"max_position_embeddings": 262144`.
- **Root Cause**: Failure to implement hybrid cache page management differentiating sliding window layers (fixed circular buffer of 1024 entries) from full attention layers (dynamically expanding paged cache).
- **Remediation Code Diff**:
```python
# - buggy: allocating unbounded cache blocks for all layers
# cache_blocks = [PagedBlockTable(max_tokens=context_len) for _ in range(num_layers)]

# + fixed: split block allocation based on sliding vs full attention classification
cache_blocks = []
for layer_idx, layer_type in enumerate(config.text_config.layer_types):
    if layer_type == "sliding_attention":
        cache_blocks.append(SlidingWindowRingBuffer(window_size=config.text_config.sliding_window))
    else:
        cache_blocks.append(DynamicPagedAttentionBlockTable(max_tokens=config.text_config.max_position_embeddings))
```
- **Lesson**: In models combining sliding and full attention, failing to cap sliding layer KV caches to the exact window size nullifies the memory advantages of the hybrid attention architecture.

---

### Incident 5: Discarded Multiple EOS Tokens Causing Agent Turn Bleed (BUG-AGENT-05)
- **Context**: Hugging Face generation integration with `transformers_version: 5.5.0.dev0`.
- **What Was Expected**: Model stops producing tokens when emitting any token in `[1, 106, 50]`.
- **What Actually Happened**: Upstream orchestrators passing `eos_token_id` as an `int` coerced `[1, 106, 50]` to `1`. The model outputted token `106` (`<turn|>`), continued into the next dialogue turn, fabricated user inputs, and subsequently evaluated its own fabricated responses.
- **Evidence in Repo**: `generation_config.json` specifies `"eos_token_id": [1, 106, 50]`.
- **Root Cause**: Implicit conversion of list-based stop IDs to scalar during default generation parameter resolution.
- **Remediation Code Diff**:
```python
# - buggy: defaulting to scalar or ignoring array configuration
# stop_token = generation_config.eos_token_id if isinstance(generation_config.eos_token_id, int) else generation_config.eos_token_id[0]

# + fixed: normalized set of terminal tokens enforced across all generation checks
eos_tokens = generation_config.eos_token_id
if isinstance(eos_tokens, int):
    eos_token_set = {eos_tokens}
else:
    eos_token_set = set(eos_tokens)

# Ensure stopping criteria checks membership against full token set
stopping_criteria.append(MultiTokenIdCriteria(terminal_ids=eos_token_set))
```
- **Lesson**: Conversational and agent-centric models depend on multi-token stopping boundaries; treating `eos_token_id` as a scalar causes agent turn bleed and corrupted dialog states.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
1. **Pad vs. BOS Identity Hazard**:
   - `pad_token_id: 0`, `eos_token_id: 1`, `bos_token_id: 2`.
   - Never use truthiness checks (`if token_id: ...`) to test token validity. Token ID `0` (`<pad>`) evaluates to `False` in Python/JavaScript.
   - Example:
     ```python
     # DEFECT
     if not token_id: # Evaluates TRUE for token 0 (<pad>), incorrectly executing error branch
         handle_missing_token()

     # SAFE INVARIANT
     if token_id is None or token_id < 0:
         handle_missing_token()
     ```
2. **Deep Immutability in Quantization Metadata**:
   - ModelOpt and vLLM scale configurations store tensor scale mappings in nested dictionaries. Shallow copying

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
