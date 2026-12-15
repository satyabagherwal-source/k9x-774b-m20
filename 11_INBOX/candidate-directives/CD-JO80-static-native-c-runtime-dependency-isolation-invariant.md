# Candidate Directive: [CD-JO80] Static Native C-Runtime Dependency Isolation Invariant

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When combining multiple native C/C++ library bindings (e.g., ONNX Runtime, llama.cpp, C++ tokenizers) into a single Rust binary crate on Windows (MSVC), dependencies MUST NOT transitively link conflicting static C++ runtime trainers or conflicting versions of the same low-level regex/unigram C++ libraries. Native embedding wrappers MUST decouple tokenization runtimes from model training backends and MUST pin feature flags to disable static MSVC C++ training runtimes.

**WHY**:
Static C++ runtime conflicts on MSVC cause symbol collision errors at link time (`LNK2005`, `LNK1169`), runtime access violations during static initialization, or silent memory corruption when two independent crates attempt to initialize different versions of C++ allocators or regex engines inside the same process space.

**WHEN TO APPLY**:
Apply to any Rust codebase compiling multi-backend machine learning engines (e.g., mixing ONNX Runtime, GGML/llama.cpp, HuggingFace `tokenizers`, and custom safetensors loaders) targeting multi-platform builds including Windows MSVC.

**VERIFIED IMPLEMENTATION PATTERN**:
```toml
# In Cargo.toml: Isolate conflicting C++ tokenizers by aliasing crates and disabling training features
[dependencies]
# Native llama.cpp bindings requiring specific MSVC C++ flags
llama-cpp-2 = { version = "0.1", optional = true }

# High-performance inference-only model2vec runtime
model2vec-rs = { version = "=0.6.0", default-features = false, features = ["local-only", "guarded-wordpiece"] }

# Explicitly isolate the tokenizer used by model2vec to prevent pulling in the C++ Unigram trainer
model2vec-tokenizers = { package = "tokenizers", version = "0.21", default-features = false, features = ["fancy-regex"] }

# Main tokenizers dependency pinned to a compatible release
tokenizers = { version = "0.23.1", default-features = false, features = ["fancy-regex"] }
```

**NEGATIVE CONSTRAINT**:
```toml
# ANTI-PATTERN: Enabling default-features on tokenizers and model2vec simultaneously
[dependencies]
llama-cpp-2 = { version = "0.1" }
# Triggers MSVC static runtime conflict by linking both llama.cpp static runtime
# and HuggingFace C++ tokenizers trainer static runtime into the same binary
model2vec-rs = { version = "0.6.0", features = ["all"] }
tokenizers = { version = "0.23.1", features = ["http", "train"] }
```

**VERIFICATION METHOD**:
Automate a CI compilation matrix step using `cargo check --target x86_64-pc-windows-msvc --all-targets --all-features`. Run static symbol inspection using `dumpbin /DIRECTIVES` or `llvm-nm` on the resulting compilation units to ensure no duplicate CRT symbols (`LIBCMT`, `MSVCRT`) are linked.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T20:54:37.151Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797368077151",
    "title": "Static Native C-Runtime Dependency Isolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "375870cc075cf8b08550d0466dfb0c35c918c80a9900c3f4a71cc450e326a96d"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T20:54:37.151Z"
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
  "auth_token": "9e7135bfe9191f6bb0c345f5e70a635516bb6bcf1aa05c82cd6fdcc5994930fb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
