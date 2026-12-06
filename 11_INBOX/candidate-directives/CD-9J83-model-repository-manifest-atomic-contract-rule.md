# Candidate Directive: [CD-9J83] Model Repository Manifest Atomic Contract Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-models-muse-spark-open-816b-a42b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:05:51.323Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-models-muse-spark-open-816b-a42b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-models-muse-spark-open-816b-a42b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:05:51.323Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-models-muse-spark-open-816b-a42b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Every distributed model registry and runtime artifact loader MUST enforce strict schema pre-flight validation against standard manifest primitives (`config.json`, `model.safetensors.index.json`, `tokenizer.json`) BEFORE acquiring cluster hardware allocations, allocating virtual memory, or spawning multi-node MPI/NCCL ranks. If any mandatory manifest file is missing, zero-byte, or syntactically invalid JSON, the loader MUST immediately fail fast with an invariant validation error and terminate all distributed worker processes before initializing CUDA contexts.

**WHY**:
Spawning distributed inference clusters (e.g., 64x H100 GPUs across 8 nodes) to load an unverified repository causes GPU memory pre-reservation, NCCL ring construction, and worker hang states. Workers block indefinitely on non-existent shards or throw asymmetric `EntryNotFound` exceptions across ranks, resulting in split-brain worker deadlocks, cluster resource starvation, and thousands of dollars per hour in wasted GPU allocation time.

**WHEN TO APPLY**:
Apply to all model artifact downloaders, LLM orchestrator engines (`vLLM`, `TGI`, `Ollama`, custom model servers), CI/CD validation pipelines, and weight synchronizer daemons in Python, Rust, Go, or C++.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Production-grade Model Manifest Pre-flight Validator (Rust)
use std::collections::HashSet;
use std::path::Path;
use serde::Deserialize;

#[derive(Debug, thiserror::Error)]
pub enum ManifestValidationError {
    #[error("Missing mandatory artifact file: {0}")]
    MissingArtifact(String),
    #[error("File is empty (0 bytes): {0}")]
    EmptyArtifact(String),
    #[error("Invalid JSON syntax in {path}: {source}")]
    JsonParseFailure {
        path: String,
        source: serde_json::Error,
    },
    #[error("Weight index references missing shard: {0}")]
    DanglingWeightShard(String),
}

#[derive(Deserialize)]
struct SafetensorsIndex {
    metadata: Option<serde_json::Value>,
    weight_map: std::collections::HashMap<String, String>,
}

pub fn validate_model_manifest_atomic(model_dir: &Path) -> Result<(), ManifestValidationError> {
    const MANDATORY_FILES: &[&str] = &[
        "config.json",
        "tokenizer.json",
        "tokenizer_config.json",
    ];

    // 1. Verify existence and non-zero byte size for critical manifests
    for filename in MANDATORY_FILES {
        let file_path = model_dir.join(filename);
        if !file_path.exists() || !file_path.is_file() {
            return Err(ManifestValidationError::MissingArtifact(filename.to_string()));

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:05:51.502Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547951502",
    "title": "Model Repository Manifest Atomic Contract Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-models-muse-spark-open-816b-a42b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e314605c3d03708defa9a7fffbb5cab605a6d5b3e86ce9ebada6059f1cad79cb"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:05:51.503Z"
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
  "auth_token": "269c04c2c5387de71ce210dced3bcabb0d5edfa777a808e2b2125dd473372a6b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
