# Candidate Directive: [CD-ILWR] Surgical Tensor Splice Verification Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-blackfrost-ai-cyber-frost-35b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T12:48:54.713Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-blackfrost-ai-cyber-frost-35b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T12:48:54.713Z`  
> **Learning ID**: `LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When performing weight surgery, post-training domain weight modification (DWM), LoRA merging, or speculative decoding module updates (such as updating Multi-Token Prediction `mtp.*` weights) on an existing foundation checkpoint, the mutation engine MUST compute cryptographic SHA-256 hashes of all untouched base tensors before and after the modification. Any deviation in non-target tensors MUST abort the pipeline immediately.

**WHY**:
In large MoE architectures with hundreds of shards (e.g., 33 BF16 shards, 310 LoRAs, 31 MTP tensors, 137 PLE tensors, 333 vision tensors), state dict serialization scripts often apply accidental state-dict key renaming, implicit casting (e.g., converting `torch.bfloat16` to `torch.float32` or `float16`), or silent truncation during sharding. An unchecked mutation in base linear layers corrupts mathematical representations, causes catastrophic forgetting, destroys cross-attention alignments in multi-modal resamplers, or invalidates model parallelism boundaries (TP=4).

**WHEN TO APPLY**:
Check-in, weight updates, speculative decoding draft-head swaps, LoRA merges, and quantizations for distributed foundation models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import hashlib
from typing import Dict, Set
import torch
from safetensors.torch import load_file, save_file

def verify_and_splice_tensors(
    target_shard_path: str,
    new_tensors: Dict[str, torch.Tensor],
    allowed_mutation_prefixes: Set[str]
) -> None:
    """
    Surgically injects new tensors into a Safetensors shard while verifying
    that all non-target tensors retain identical byte signatures.
    """
    existing_tensors = load_file(target_shard_path)
    baseline_hashes: Dict[str, str] = {}
    
    # 1. Record hashes of protected baseline tensors
    for name, tensor in existing_tensors.items():
        is_target = any(name.startswith(prefix) for prefix in allowed_mutation_prefixes)
        if not is_target:
            # Deterministic byte buffer hash
            baseline_hashes[name] = hashlib.sha256(
                tensor.contiguous().cpu().numpy().tobytes()
            ).hexdigest()

    # 2. Perform surgical splice
    mutated_dict = dict(existing_tensors)
    for name, tensor in new_tensors.items():
        if not any(name.startswith(prefix) for prefix in allowed_mutation_prefixes):
            raise SecurityException(f"Unsanctioned mutation target attempted: {name}")
        mutated_dict[name] = tensor

    # 3. Verify non-target invariants prior to disk serialization
    for name, original_hash in baseline_hashes.items():
        current_hash = hashlib.sha256(
            mutated_dict[name].contiguous().cpu().numpy().tobytes()
        ).hexdigest()

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T12:48:54.890Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797598134890",
    "title": "Surgical Tensor Splice Verification Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-blackfrost-ai-cyber-frost-35b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2458b163d6f88b611233cd81db6f8f66f130f383a0dd682641832ca2e416cf84"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-18T12:48:54.890Z"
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
  "auth_token": "1a295a4b1de189ea6274bbed9d59a5e5800576c66c73499ae9506acc757f3ed9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
