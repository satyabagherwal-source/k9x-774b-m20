# Candidate Directive: [CD-M287] Model Repository Manifest Invariant Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T04:22:04.004Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T04:22:04.004Z`  
> **Learning ID**: `LEARN-EVO-hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Before attempting tensor weight deserialization or downstream pipeline initialization from any remote model hub, the consumer MUST validate the manifest schema existence, verify commit hash finality (avoiding `main` branch floating pointer drift), and verify the presence of mandatory structural descriptors (`config.json`, `model.safetensors`). The loader MUST NOT fall back to legacy unpickling pipelines if modern serialization formats are absent.

**WHY**:
Consuming an empty or stub repository (as observed in uninitialized Hugging Face stubs) causes downstream frameworks (`transformers`, `timm`, `vllm`) to raise fatal unhandled exceptions (`EntryNotFoundError`, `OSError: Can't load config for ...`, or uninformative generic `HTTPError` codes). In autonomous agents, this triggers unbounded retry loops, context exhaustion, or corrupts local model cache directories with empty pointer artifacts.

**WHEN TO APPLY**:
Apply in all model ingestion systems, automated inference servers, worker bootstrap scripts, and autonomous AI pipelines interacting with Hugging Face Hub, S3, OCI model registries, or custom artifact stores.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import json
import logging
from dataclasses import dataclass
from pathlib import Path
from typing import Dict, Any, Optional
import requests

logger = logging.getLogger("model_guard")

class ModelRepositoryManifestError(RuntimeError):
    """Raised when a remote model repository violates manifest integrity."""
    pass

@dataclass(frozen=True)
class HubRepositoryDescriptor:
    repo_id: str
    revision: str
    has_safetensors: bool
    config_payload: Dict[str, Any]

def verify_and_hydrate_model_manifest(
    repo_id: str,
    revision: str = "main",
    timeout_sec: float = 10.0,
    hf_token: Optional[str] = None
) -> HubRepositoryDescriptor:
    """
    Validates that a Hugging Face repository exists, is fully populated,
    and contains valid architectural descriptors prior to downloading weights.
    """
    headers = {"User-Agent": "AI-Builder-Brain-Ingestion/1.0"}
    if hf_token:
        headers["Authorization"] = f"Bearer {hf_token}"

    base_api = f"https://huggingface.co/api/models/{repo_id}/revision/{revision}"
    
    try:
        response = requests.get(base_api, headers=headers, timeout=timeout_sec)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T04:22:04.226Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797999724225",
    "title": "Model Repository Manifest Invariant Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ef9af4dc2c561848074d0f98c4430b8b81a327aecce6f4baf18db9954377cd38"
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
        "Harvested/verified timestamp recorded: 2026-12-23T04:22:04.226Z"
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
  "auth_token": "23d5d8a00020f3f900db90a78dd44db32aeafc48da998a4b28105cd06ce9199d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
