# Candidate Directive: [CD-DMMT] Cargo Workspace Feature Unification Invariant for Distributed Caches

<!-- PROVENANCE_START
{
  "source_repository": "MaterializeInc/materialize",
  "source_url": "https://github.com/MaterializeInc/materialize",
  "source_version": "b60d5c5e",
  "license": "NOASSERTION",
  "timestamp": "2026-12-21T08:24:06.869Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-materializeinc-materialize",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MaterializeInc/materialize](https://github.com/MaterializeInc/materialize) (Revision: `b60d5c5e`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-21T08:24:06.869Z`  
> **Learning ID**: `learn-github-materializeinc-materialize`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
sccache --zero-stats
python3 misc/python/materialize/mzbuild.py build-image mz
python3 misc/python/materialize/mzbuild.py build-image clusterd
python3 -c "
import subprocess, json
stats = json.loads(subprocess.check_output(['sccache', '--show-stats', '--stats-format=json']))
recompiles = stats['stats']['compile_requests'] - stats['stats']['cache_hits']
assert recompiles <= 5, f'Too many cache misses due to feature divergence: {recompiles}'
"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T08:24:06.868Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797841446868",
    "title": "Cargo Workspace Feature Unification Invariant for Distributed Caches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MaterializeInc/materialize",
    "source_uri": "https://github.com/MaterializeInc/materialize",
    "source_version": "HEAD",
    "content_hash": "1dd89102216d3a323fa9224c19a98d7cce20767eefbf2adc84dd2d3bcec13d41"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-21T08:24:06.868Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "484f662ca079ec71ac640c9ed415dc4117afe02803c956d476d32a2f19bed02f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
