# Candidate Directive: [CD-5S91] Static Native C-Runtime Dependency Isolation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T02:35:24.412Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T02:35:24.412Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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
  "validated_at": "2026-12-17T02:35:24.612Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797474924612",
    "title": "Static Native C-Runtime Dependency Isolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai-zvec-grep-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "375870cc075cf8b08550d0466dfb0c35c918c80a9900c3f4a71cc450e326a96d"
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
        "Harvested/verified timestamp recorded: 2026-12-17T02:35:24.612Z"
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
  "auth_token": "724142b3a9d65a06f9b700d00062611c554de33cbade6cfa4b56f33b474cca6a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
