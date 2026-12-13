# Candidate Directive: [CD-JWM7] Binary Mutation Isolation Rule for Foreign Toolchains

<!-- PROVENANCE_START
{
  "source_repository": "FalkorDB/FalkorDB",
  "source_url": "https://github.com/FalkorDB/FalkorDB",
  "source_version": "7eef1589",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T11:03:35.647Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-falkordb-falkordb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB) (Revision: `7eef1589`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T11:03:35.647Z`  
> **Learning ID**: `learn-github-falkordb-falkordb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When invoking external build tools (CMake, Make, Clang, Meson) inside a Rust build script (`build.rs`), the parent environment variables set by Cargo (`CARGO_*`, `RUSTFLAGS`, `OUT_DIR`, `TARGET`) MUST be stripped from the child process invocation, EXCEPT for explicit package-registry credentials.

**WHY**:
Rust Cargo injects internal flags (such as `CARGO_ENCODED_RUSTFLAGS`, `TARGET`, `HOST`, `OUT_DIR`) into the runtime environment of `build.rs`. If a vendored C/Rust project (e.g., RediSearch, libgraphblas) is built as a child process via `Command::new`, it inherits these variables. If the outer build is being analyzed by sanitizers (ASAN/TSAN) or coverage profilers, the child build's internal Cargo invocation will inherit conflicting flags without updating its cache manifests. This causes cache contamination, undefined target compilation errors, or silently compiles corrupted binaries that poison the production artifact cache.

**WHEN TO APPLY**:
Any Rust project that uses a build script (`build.rs`) to compile nested native C/C++ projects or nested sub-crates via CLI commands.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// native-deps/src/util.rs
pub fn run_isolated(
    program: &str,
    args: &[&OsStr],
    cwd: &Path,
    env: &BTreeMap<String, String>,
) -> Result<()> {
    let mut cmd = Command::new(program);
    cmd.args(args).current_dir(cwd);

    // Explicitly scrub Cargo and rustc environment pollution
    for (name, _) in std::env::vars_os() {
        if name.to_str().is_some_and(is_cargo_build_var) {
            cmd.env_remove(&name);
        }
    }
    // Re-apply explicitly targeted environment keys
    for (k, v) in env {
        cmd.env(k, v);
    }

    // Divert stdout to stderr so Cargo doesn't interpret child stdout as cargo: directives
    if let Ok(stderr) = std::io::stderr().as_fd().try_clone_to_owned() {
        cmd.stdout(std::process::Stdio::from(stderr));
    }

    let status = cmd.status().map_err(|e| err!("Failed execution: {e}"))?;
    if !status.success() {
        bail!("Process {program} failed with status: {status}");
    }
    Ok(())
}

pub fn is_cargo_build_var(name: &str) -> bool {
    const KEEP: [&str; 5] = [
        "CARGO_HOME", "CARGO_NET_", "CARGO_HTTP_", "CARGO_REGISTRIES_", "CARGO_REGISTRY_"
    ];
    const EXACT: [&str; 13] = [
        "CARGO", "RUSTFLAGS", "RUSTDOCFLAGS", "RUSTC", "RUSTDOC", "RUSTC_WRAPPER",
        "RUSTC_WORKSPACE_WRAPPER", "RUSTC_LINKER", "TARGET", "HOST", "OUT_DIR",
        "NUM_JOBS", "OPT_LEVEL"
    ];
    if KEEP.iter().any(|k| name.starts_with(k)) {
        return false;
    }
    name.starts_with("CARGO_") || name.starts_with("DEP_") || EXACT.contains(&name)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inheriting outer Cargo environment verbatim
fn build_vendored_c_module(dir: &Path) {
    // BUG: Child process receives CARGO_ENCODED_RUSTFLAGS, target overrides,
    // and standard out pollution that emit invalid `cargo:` instructions to rustc.
    std::process::Command::new("cmake")
        .arg("--build")
        .arg(dir)
        .status()
        .unwrap();
}
```

**VERIFICATION METHOD**:
Unit testing the environment filter:
```rust
#[test]
fn test_cargo_env_isolation() {
    assert!(is_cargo_build_var("CARGO_ENCODED_RUSTFLAGS"));
    assert!(is_cargo_build_var("RUSTFLAGS"));
    assert!(!is_cargo_build_var("CARGO_HOME"));
    assert!(!is_cargo_build_var("PATH"));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T11:03:35.647Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797159815647",
    "title": "Binary Mutation Isolation Rule for Foreign Toolchains",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "FalkorDB/FalkorDB",
    "source_uri": "https://github.com/FalkorDB/FalkorDB",
    "source_version": "HEAD",
    "content_hash": "7b0f7b13a21c187e6640182a4ed8b37e3de1176e0832e8eea563cd01df00596c"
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
        "Harvested/verified timestamp recorded: 2026-12-13T11:03:35.647Z"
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
  "auth_token": "d5d7efd30c6d3b2d70debece916e4ae871eab05fc0a0f77ffa343fd2d221c6a8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
