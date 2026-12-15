# Candidate Directive: [CD-JO80] Immediate Deserialization Buffer Release Invariant

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai/zvec-grep",
  "source_url": "https://github.com/zvec-ai/zvec-grep",
  "source_version": "b750627e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T20:54:37.152Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zvec-ai-zvec-grep",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) (Revision: `b750627e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T20:54:37.152Z`  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When loading large static weight matrices or dense embedding lookup tables from disk (e.g., SafeTensors, GGUF, or raw binary float arrays), the raw serialized file byte buffer MUST be explicitly released (via `drop(bytes)` or scoped block exit) immediately after parsing the raw pointers/vectors into their dense typed representations, and BEFORE instantiating downstream data structures (such as tokenizers or vocabulary maps).

**WHY**:
In memory-constrained agent environments, loading 100MB–500MB of static model weights while concurrently allocating high-cardinality WordPiece/BPE tokenizer data structures causes memory fragmentation and spikes peak RSS to 2x–3x the minimum working set size. This triggers OOM kills in containerized agent sandboxes (e.g., Harbor, Docker).

**WHEN TO APPLY**:
Apply in any inference engine, vector search indexing service, or model runtime initialization routine processing binary weight files.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs;
use std::path::Path;

pub fn load_dense_model(weights_path: &Path, tokenizer_path: &Path) -> Result<StaticModel, ModelError> {
    let (tokenizer_bytes, raw_weights) = (
        fs::read(tokenizer_path).map_err(ModelError::io)?,
        fs::read(weights_path).map_err(ModelError::io)?,
    );

    // 1. Decode dense embedding matrix from raw bytes
    let table = dense_embedding_table(&raw_weights, "embeddings", 256)?;

    // 2. CRITICAL: Immediately release the large raw weights buffer before tokenizer parsing
    drop(raw_weights);

    // 3. Construct the tokenizer only after weights allocation memory footprint drops
    let tokenizer = Tokenizer::from_bytes(tokenizer_bytes).map_err(ModelError::tokenizer)?;
    
    // 4. Build the immutable static inference runtime
    StaticModel::from_owned(tokenizer, table.values, table.rows, table.dimension)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Retaining raw buffers in scope throughout entire initialization pipeline
pub fn bad_load_dense_model(weights_path: &Path, tokenizer_path: &Path) -> Result<StaticModel, ModelError> {
    let tokenizer_bytes = fs::read(tokenizer_path)?;
    let raw_weights = fs::read(weights_path)?; // Kept alive across downstream allocations

    let tokenizer = Tokenizer::from_bytes(tokenizer_bytes)?; // High-allocation step
    let table = dense_embedding_table(&raw_weights, "embeddings", 256)?; // Peak RSS hits 2x

    StaticModel::new(tokenizer, table, raw_weights) // Retains raw buffer needlessly
}
```

**VERIFICATION METHOD**:
Run memory profiling via `valgrind --tool=massif` or `heaptrack` during embedding initialization tests. Verify that heap allocation graphs do not show a cumulative plateau where `raw_weights` and `Tokenizer` data structures coexist simultaneously.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T20:54:37.152Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797368077152",
    "title": "Immediate Deserialization Buffer Release Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "86832f99801e71581027031becc9efab2fe58234174824a7c634bfd2916e67e0"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/3)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-15T20:54:37.152Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b3a562e4702bbfe022f20c79202092848e0a0fe650bc4f6c121c143e4aad77c4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
