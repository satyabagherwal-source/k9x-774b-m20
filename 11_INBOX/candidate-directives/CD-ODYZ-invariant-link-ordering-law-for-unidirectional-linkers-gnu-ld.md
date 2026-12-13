# Candidate Directive: [CD-ODYZ] Invariant Link-Ordering Law for Unidirectional Linkers (GNU ld)

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T11:07:04.601Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T11:07:04.601Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring build-scripts (`build.rs`) or linker scripts that emit both dynamic/runtime libraries (`-lstdc++`, `-lcrypto`) and statically compiled archives (`.a`), runtime shared libraries MUST be positioned strictly AFTER all static archives that consume them, and static archives MUST be ordered topologically from consumers to dependencies. Alphabetical or glob-based archive linking MUST NOT be used.

**WHY**:
GNU `ld` processes link arguments strictly left-to-right in a single pass without back-tracking or automatic rescanning unless explicitly enclosed in `--start-group`/`--end-group`. When `rustc` invokes GNU `ld` with the default `--as-needed` flag, if a shared library (such as `libstdc++.so` or `libssl.so`) appears before an archive that requires its symbols, the linker determines that no current unresolved symbols demand that library and drops it from the dynamic dependency table (DT_NEEDED). Subsequent static archives referencing `std::` or `SSL_` symbols then fail with thousands of undefined reference errors. Similarly, sub-dependencies (e.g., `_deps/fmt` or `deps/libuv`) placed before the caller archive (e.g., `VecSim`) trigger missing symbol failures on architectures using GNU `ld` (such as Linux `aarch64`).

**WHEN TO APPLY**:
Apply in any multi-language build system (Cargo `build.rs`, CMake, Meson) compiling C/C++ static archives into Rust binaries on Linux platforms (especially non-x86_64 architectures using GNU `ld` rather than LLVM `lld`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// graph/build.rs
fn link_dependencies(redisearch: &Resolved) {
    let deps_dir = redisearch.lib().join("deps");
    let mut archives = find_archives(&deps_dir).expect("native-deps traversal failed");

    // Enforce strict topological dependency layering:
    // Consumer (src) -> Middlewares (hiredis) -> Vendored dependencies -> Third-party core (_deps)
    archives.sort_by_key(|a| {
        let top = a
            .strip_prefix(&deps_dir)
            .ok()
            .and_then(|r| r.components().next());
        let layer = match top.and_then(|c| c.as_os_str().to_str()) {
            Some("src") => 0,      // Top-level consumer archives
            Some("hiredis") => 1,  // Client protocol middleware
            Some("deps") => 2,     // Vendored runtime wrappers
            Some("_deps") => 4,    // Low-level base utilities (fmt, spdlog, cpu_features)
            _ => 3,
        };
        (layer, a.clone())
    });

    // 1. Emit all static archives in topological order
    for archive in archives {
        link_static(&archive);
    }

    // 2. Dynamic platform runtimes and OpenSSL MUST be linked LAST
    // Ensures GNU ld keeps symbols demanded by preceding .a objects
    link_cxx_and_openssl();
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Alphabetical directory traversal and linking C++ runtime upfront
fn link_dependencies_broken(deps_dir: &Path) {
    // BUG 1: Shared C++ runtime linked before static archives; dropped by --as-needed

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T11:07:04.759Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797160024759",
    "title": "Invariant Link-Ordering Law for Unidirectional Linkers (GNU ld)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "falkordb-falkordb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ce2c466121498ec245442d0d5484264bb934bc3718f1925bbe5dba5f09cc12a9"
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
        "Harvested/verified timestamp recorded: 2026-12-13T11:07:04.760Z"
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
  "auth_token": "708d75f1fa38ba9ea76ad969796f2829d9d3c7917eeeab9c9332f9cd5cc5d0ae"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
