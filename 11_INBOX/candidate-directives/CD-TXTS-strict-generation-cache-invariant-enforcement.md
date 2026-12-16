# Candidate Directive: [CD-TXTS] Strict Generation Cache Invariant Enforcement

<!-- PROVENANCE_START
{
  "source_repository": "hf-nanbeige-nanbeige4.3-33b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T12:26:23.298Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nanbeige-nanbeige4.3-33b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nanbeige-nanbeige4.3-33b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T12:26:23.298Z`  
> **Learning ID**: `LEARN-EVO-hf-nanbeige-nanbeige4.3-33b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Production serving architectures and agent inference loops MUST explicitly pass `use_cache=True` during token-by-token iterative decode loops, regardless of whether the model checkpoint's static `config.json` specifies `"use_cache": false`.

**WHY**:
Pretraining and reinforcement tuning checkpoints set `"use_cache": false` to conserve device memory by disabling Past-Key-Value (KV) cache allocation during gradient backpropagation via PyTorch's checkpointing API. If an agent deployment harness instantiates a model via `AutoModelForCausalLM.from_pretrained()` and calls `.generate()` without an explicit `generation_config` override, inference falls back to quadratic re-computation: for each generated token at position $T$, the entire context from $0 \dots T-1$ is re-computed through all 52 layers. In a $512\text{k}$ context window, step generation latency spikes from $O(1)$ amortized memory lookups to $O(T^2)$ matrix multiplications, degrading inference speed by $>1,000\times$ and precipitating complete gateway timeouts.

**WHEN TO APPLY**:
All agent orchestration harnesses, vLLM / SGLang custom forward passes, and Transformers generation loops deploying checkpoint weights directly from training configurations.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from transformers import AutoModelForCausalLM, AutoConfig

def configure_agent_model(model_name_or_path: str, device: str = "cuda") -> AutoModelForCausalLM:
    config = AutoConfig.from_pretrained(model_name_or_path)
    
    # Static configuration defense: Force generation cache capability
    config.use_cache = True
    
    model = AutoModelForCausalLM.from_pretrained(
        model_name_or_path,
        config=config,
        torch_dtype=torch.bfloat16,
        device_map=device
    )
    
    # Overwrite default generation config to guarantee cache allocation during agent steps
    model.generation_config.use_cache = True
    return model
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Relying on model config default for agent execution loops
model = AutoModelForCausalLM.from_pretrained("Nanbeige/Nanbeige4.3-33B")
# config.json contains: "use_cache": false
# Loop causes full re-forward of all prior tokens on every tool step iteration!
outputs = model.generate(input_ids, max_new_tokens=1024) 
```

**VERIFICATION METHOD**:
Automated integration test verifying that `past_key_values` are present and growing linearly in the forward pass output:
```python
def verify_kv_cache_active(model, tokenizer):
    test_input = tokenizer("Agent test prompt", return_tensors="pt").to(model.device)
    with torch.no_grad():
        out = model(**test_input, use_cache=True)
    assert out.past_key_values is not None, "KV Cache failed to materialize"
    assert len(out.past_key_values) == 52, f"Expected 52 layer KV states, got {len(out.past_key_values)}"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T12:26:23.488Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797423983488",
    "title": "Strict Generation Cache Invariant Enforcement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nanbeige-nanbeige4.3-33b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "447c0aef2ea9ce3550ed20fe4c458648404be628008d154af1c3dbe91b221521"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-16T12:26:23.488Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "bbdca225cb143bad90c2140945aea7f7c99b98486629375e16fd9286734f124e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
