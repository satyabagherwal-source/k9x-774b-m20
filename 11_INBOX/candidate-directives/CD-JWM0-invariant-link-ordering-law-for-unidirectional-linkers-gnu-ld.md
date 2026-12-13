# Candidate Directive: [CD-JWM0] Invariant Link-Ordering Law for Unidirectional Linkers (GNU ld)

<!-- PROVENANCE_START
{
  "source_repository": "FalkorDB/FalkorDB",
  "source_url": "https://github.com/FalkorDB/FalkorDB",
  "source_version": "7eef1589",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T11:03:35.640Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-falkordb-falkordb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB) (Revision: `7eef1589`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T11:03:35.640Z`  
> **Learning ID**: `learn-github-falkordb-falkordb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    println!("cargo:rustc-link-lib=stdc++");
    println!("cargo:rustc-link-lib=ssl");

    let mut archives = find_archives(deps_dir).unwrap();
    // BUG 2: Alphabetical sort puts "_deps/fmt.a" BEFORE "src/libcoordinator.a"
    archives.sort(); 
    for archive in archives {
        println!("cargo:rustc-link-lib=static={}", archive.file_stem().unwrap().to_str().unwrap());
    }
}
```

**VERIFICATION METHOD**:
Enforce cross-compilation linking tests in CI specifically on Debian/Ubuntu `aarch64` with GNU `ld` (e.g., `GNU ld 2.44` or earlier) verifying clean test binary artifact emission:
```bash
cargo test --target aarch64-unknown-linux-gnu -p graph --no-run
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T11:03:35.638Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797159815638",
    "title": "Invariant Link-Ordering Law for Unidirectional Linkers (GNU ld)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "FalkorDB/FalkorDB",
    "source_uri": "https://github.com/FalkorDB/FalkorDB",
    "source_version": "HEAD",
    "content_hash": "a6da395e670363b14c749387c1484ab82b7f2622bd763510ac4059859744091c"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T11:03:35.638Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "f450bee6088f333900ba0c75b0db49ae11b7e9a1d43e924fc9ef99d622d3daec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
