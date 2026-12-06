# Candidate Directive: [CD-6FMW] Asynchronous Model Patcher Mutex Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:31:26.392Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux-3-image-klein-comfy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:31:26.392Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-comfy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In node-based execution DAGs (e.g., ComfyUI pipelines), model parameter patches (LoRAs, reference hooks, quantized weight substitutions) MUST NOT mutate the underlying model parameter tensor buffers in-place unless protected by an atomic state rollback guard. Patches MUST be injected as dynamic forward-hook interceptors or clone-on-write proxy layers.

**WHY**:
ComfyUI caches loaded base models across graph execution turns. When a user runs a graph with a specific 3-image reference injection or LoRA weight, an in-place `param.data += patch` permanently corrupts the base model in memory. Subsequent graph executions without that patch inherit contaminated weights, producing silent drift, degraded outputs, and non-reproducible generation runs that require a full restart of the server.

**WHEN TO APPLY**:
All ComfyUI custom node implementations, dynamic model patching utilities, and inference parameter adaptation systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Callable, Any
import torch
import torch.nn as nn

class SafeWeightPatchGuard:
    def __init__(self, module: nn.Module, param_name: str, patch_delta: torch.Tensor):
        self.module = module
        self.param_name = param_name
        self.patch_delta = patch_delta
        self.hook_handle = None

    def __enter__(self):
        # Intercept parameter forward pass without mutating base storage
        orig_weight = getattr(self.module, self.param_name)
        
        def forward_hook(mod, inputs):
            # Dynamic ephemeral addition in memory during forward execution only
            mod._temp_weight = orig_weight + self.patch_delta.to(orig_weight.device)
            
        self.hook_handle = self.module.register_forward_pre_hook(forward_hook)
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.hook_handle:
            self.hook_handle.remove()
        if hasattr(self.module, "_temp_weight"):
            del self.module._temp_weight
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Mutates cached base model in place; contaminates future graph executions
def apply_lora_bad(comfy_model, lora_weights):
    for name, weight in lora_weights.items():
        base_param = comfy_model.get_parameter(name)
        base_param.data.add_(weight) # Irreversible in-place pollution!
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:31:26.504Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796549486504",
    "title": "Asynchronous Model Patcher Mutex Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "23e519860346de62dc2aecc5d1d4224b8f92fd8bd0aab77f2a36fb5c33956d8a"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:31:26.504Z"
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
  "auth_token": "44d00024abf4290b11443319bd58cdba44ac01a159a7d0d0da4c57bed5db9978"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
