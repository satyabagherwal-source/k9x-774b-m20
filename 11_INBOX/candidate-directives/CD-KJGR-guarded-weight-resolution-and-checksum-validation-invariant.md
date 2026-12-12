# Candidate Directive: [CD-KJGR] Guarded Weight Resolution and Checksum Validation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-bingsu-adetailer-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:28:26.927Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-bingsu-adetailer-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-bingsu-adetailer-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:28:26.927Z`  
> **Learning ID**: `LEARN-EVO-hf-bingsu-adetailer-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Weight retrieval from remote model hubs (Hugging Face Hub / ModelScope) MUST enforce atomic multi-tiered resolution: (1) local disk path verification, (2) explicit repository revision pinning (commit hash, never bare `"main"`), and (3) atomic cache eviction on corrupted/zero-byte files. The loader MUST NOT execute `torch.load` or `YOLO()` on unverified local paths without catching specific file corruption and deserialization exceptions.

**WHY**:
Remote hub operations frequently terminate mid-stream due to network dropouts, HTTP 504 timeouts, or disk-quota limits. `huggingface_hub` or standard downloads can leave zero-byte or partially written `.pt` checkpoints on disk. `torch.load` (used by `ultralytics.YOLO`) relies on Python's unpickler/zipfile unpacker. Executing unpickling on incomplete weights produces `UnpicklingError`, `EOFError`, or `BadZipFile: File is not a zip file`, permanently locking the pipeline in a crashing loop until the cached blob is manually discovered and deleted from the file system.

**WHEN TO APPLY**:
In all autonomous ML pipelines, web workers, and inference nodes consuming weights dynamically from remote registries.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import os
import zipfile
from pathlib import Path
from huggingface_hub import hf_hub_download
from huggingface_hub.utils import HfHubHTTPError
from ultralytics import YOLO

def safe_load_yolo_model(
    repo_id: str, 
    filename: str, 
    revision: str = "main",
    local_dir: Path | None = None
) -> YOLO:
    """Atomically resolves, downloads, validates, and loads YOLO checkpoints."""
    cached_path = None
    try:
        cached_path = hf_hub_download(
            repo_id=repo_id,
            filename=filename,
            revision=revision,
            local_dir=str(local_dir) if local_dir else None,
            resume_download=True
        )
    except HfHubHTTPError as e:
        raise ConnectionError(f"Failed to fetch model {filename} from {repo_id}: {e}") from e

    path_obj = Path(cached_path)
    if not path_obj.exists() or path_obj.stat().st_size == 0:
        if path_obj.exists():
            path_obj.unlink()  # Purge zero-byte corrupt entry
        raise IOError(f"Model file {cached_path} is empty or missing after download.")

    # Validate ZIP container integrity (PyTorch .pt files are zipped serialization archives)
    if not zipfile.is_zipfile(path_obj):
        path_obj.unlink()  # Purge corrupted archive to force clean re-download on retry
        raise ValueError(f"Downloaded file {cached_path} is not a valid zip archive (corrupt weight). Purged.")

    try:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:28:27.146Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064107146",
    "title": "Guarded Weight Resolution and Checksum Validation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-bingsu-adetailer-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5eb3966727fa94e7efd0ce8829194c31200c684eafb7acfb35c940396154458f"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:28:27.146Z"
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
  "auth_token": "6f5f8131831d9ff6a4a63b475d3106c7a9ad99d0dd94ac1ed5f8ff18c7cbad77"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
