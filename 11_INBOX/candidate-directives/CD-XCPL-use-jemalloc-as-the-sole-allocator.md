# Candidate Directive: [CD-XCPL] use jemalloc as the sole allocator

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow/infinity",
  "source_url": "https://github.com/infiniflow/infinity",
  "source_version": "8e8cb3ef",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T20:51:39.801Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-infiniflow-infinity",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow/infinity](https://github.com/infiniflow/infinity) (Revision: `8e8cb3ef`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T20:51:39.801Z`  
> **Learning ID**: `learn-github-infiniflow-infinity`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/rust_engine.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8e8cb3ef`: rust-engine): use jemalloc as the sole allocator. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/rust_engine.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
      - name: clippy (jemalloc profiling)
        run: cargo clippy -p alloc-jemalloc --features profiling --all-targets -- -D warnings
          # release v1.8.0 again on 2026-12-31; this is the new tla2tools.jar
          # digest reported by GitHub's release asset API.
          key: ${{ runner.os }}-tla2tools-v1.8.0-649f217632db06cd5ae2f6e4fc82a0ea0872e6471f7b6b59fe19a3e02db5abdf
          expected=649f217632db06cd5ae2f6e4fc82a0ea0872e6471f7b6b59fe19a3e02db5abdf
        # `--lib --bins --tests` skips the
        run: cargo test --workspace --lib --bins --tests
        run: cargo test --workspace --doc
        run: cargo build --workspace --all-targets
        run: cargo test --workspace --exclude analyzer --exclude executor
          #
          # `storage` links jemalloc as the global allocator through `common`,
          # so Rust heap allocations are not ASan-intercepted in this step;
          # stack, global, and direct libc allocations remain instrumented.
        run: cargo test --workspace --lib --bins --tests --no-fail-fast -- --ignored
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
      - name: clippy (alloc-jemalloc)
        # `alloc-jemalloc` is excluded from the workspace-wide clippy hook and
        # the workspace test commands: it only backs the cli's optional
        # `jemalloc-prof` feature and otherwise costs a 127 s jemalloc C build.
        # Lint it on its own so the profiling allocator still compiles and
        # keeps passing the workspace lint policy.
        run: cargo clippy -p alloc-jemalloc --all-targets -- -D warnings
          # release v1.8.0 ("The Clarke release", 2026-12-27); this is the new
          # tla2tools.jar digest reported by GitHub's release asset API.
          key: ${{ runner.os }}-tla2tools-v1.8.0-660e7b331afbf57249801377f8352d12d953c838bf94e1dedd6b4c42bc6766c8
          expected=660e7b331afbf57249801377f8352d12d953c838bf94e1dedd6b4c42bc6766c8
        # `--exclude alloc-jemalloc`: it only backs the cli's optional
        # `jemalloc-prof` feature and otherwise makes every workspace-wide build
        # compile jemalloc from source (127 s). `--lib --bins --tests` skips the
        run: cargo test --workspace --exclude alloc-jemalloc --lib --bins --tests
        run: cargo test --workspace --exclude alloc-jemalloc --doc

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8e8cb3ef` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T20:51:39.799Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798836699799",
    "title": "use jemalloc as the sole allocator",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "infiniflow/infinity",
    "source_uri": "https://github.com/infiniflow/infinity",
    "source_version": "HEAD",
    "content_hash": "169c1e9ea5c0d0c04c4800db8809037ed68f41150e86b7b9bf7253507f58ce88"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T20:51:39.799Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "50c3e43a8828c1af6146d307ad85f40f8b16e63a7507d257a53a4561f0105a83"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
