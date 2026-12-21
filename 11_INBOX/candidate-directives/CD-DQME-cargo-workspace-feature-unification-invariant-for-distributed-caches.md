# Candidate Directive: [CD-DQME] Cargo Workspace Feature Unification Invariant for Distributed Caches

<!-- PROVENANCE_START
{
  "source_repository": "materializeinc-materialize-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T08:24:11.862Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-materializeinc-materialize-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [materializeinc-materialize-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T08:24:11.862Z`  
> **Learning ID**: `LEARN-EVO-materializeinc-materialize-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
In multi-crate Rust workspaces sharing transitive dependencies across disparate binary images, CI/CD build scripts utilizing distributed compilation caches (`sccache`, `ccache`) MUST pass all crate workspace packages containing the target binaries to `cargo build --package=<...>`, ensuring identical Cargo feature unification keys regardless of which subsets of images are being built.

**WHY**:
Cargo unifies dependency features across all packages selected on the command line. When building image A alone, crate `X` is compiled with features `[F1]`. When building images A and B together, crate `X` is compiled with features `[F1, F2]`. This shifts crate X’s compiler flags, leading to complete cache key misses in `sccache` across different CI matrix jobs, destroying build cache efficacy and triggering redundant recompilations across hundreds of crates.

**WHEN TO APPLY**:
Multi-crate Rust mono-repos building multiple independent Docker images or deployment targets via remote compilation caching.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production pattern extracted from misc/python/materialize/mzbuild.py
def generate_cargo_build_command(rd: RepositoryDetails, sccache: bool, bins: list[str], examples: list[str]) -> list[str]:
    packages: set[str] = set()
    for bin in bins:
        packages.add(rd.cargo_workspace.crate_for_bin(bin).name)
    for example in examples:
        packages.add(rd.cargo_workspace.crate_for_example(example).name)

    if sccache:
        # Cargo unifies features over the selected packages. Selecting
        # those of ALL images gives shared crates the same features, and
        # cache keys, whichever images are built.
        for build in rd.cargo_builds:
            for bin in build.bins:
                packages.add(rd.cargo_workspace.crate_for_bin(bin).name)
            for example in build.examples:
                packages.add(rd.cargo_workspace.crate_for_example(example).name)

    cargo_build = ["cargo", "build"]
    cargo_build.extend(f"--package={p}" for p in sorted(packages))
    return cargo_build
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Selecting only the immediately requested image crates
def generate_cargo_build_command_bad(rd, bins):
    packages = {rd.cargo_workspace.crate_for_bin(b).name for b in bins}
    # When binary A is built on agent 1, and binary B on agent 2,
    # their shared crates compile with different active features.
    # Remote cache keys diverge, causing 100% cache misses.
    return ["cargo", "build"] + [f"--package={p}" for p in packages]
```

**VERIFICATION METHOD**:
Implement a CI validation script verifying `sccache --show-stats`:
```bash
# Verify that running build A then build B yields zero new compiles for shared crates

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T08:24:12.037Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797841452037",
    "title": "Cargo Workspace Feature Unification Invariant for Distributed Caches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "materializeinc-materialize-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "36626c1f458b20bbe963854472716366e34710f8d72aa2887503c7c5892404b0"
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
        "Harvested/verified timestamp recorded: 2026-12-21T08:24:12.037Z"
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
  "auth_token": "ddf89a633fe8b088879e468d5c10d443988f9e6af864667e91a9a017ef97fc9f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
