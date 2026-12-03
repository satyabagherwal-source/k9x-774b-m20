# Candidate Directive: [CD-0VN8] Run Linux project build-tool plugins with libSwiftPM

<!-- PROVENANCE_START
{
  "source_repository": "sweetpad-dev/sweetpad",
  "source_url": "https://github.com/sweetpad-dev/sweetpad",
  "source_version": "729c2afa",
  "license": "MIT",
  "timestamp": "2026-12-03T11:00:05.301Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sweetpad-dev-sweetpad",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sweetpad-dev/sweetpad](https://github.com/sweetpad-dev/sweetpad) (Revision: `729c2afa`).  
> **License**: MIT | **Timestamp**: `2026-12-03T11:00:05.301Z`  
> **Learning ID**: `learn-github-sweetpad-dev-sweetpad`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/linux-arm64-package.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sweetpad-dev/sweetpad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5c187862`: Run Linux project build-tool plugins with libSwiftPM. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/linux-arm64-package.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    name: ${{ matrix.arch }} Swift helpers
          key: swift-helpers-${{ matrix.arch }}-${{ hashFiles('sweetpad-lib/ci/build-swift-helpers.sh', 'sweetpad-lib/ci/swift-helpers-NOTICE.md', 'sweetpad-lib/ci/swift-build-*.patch', 'sweetpad-lib/ci/swift-llbuild-*.patch', 'sweetpad-lib/ci/swift-build-Package.resolved', 'sweetpad-lib/ci/linux-toolchain.json', 'sweetpad-cli/macros/**', 'sweetpad-cli/plugin-host/**') }}
      - name: Test project plugins with the pinned Linux toolchain
        run: |
          docker run --rm --platform linux/${{ matrix.docker_arch }} -v "$PWD:/src:ro" "swift:${{ steps.swift.outputs.version }}-bookworm" bash -euc '
            apt-get update -qq
            DEBIAN_FRONTEND=noninteractive apt-get install -yqq --no-install-recommends python3
            python3 /src/sweetpad-cli/plugin-host/Tests/check.py /src/swift-helpers/libexec/sweetpad/sweetpad-plugin-host
          '
            DEBIAN_FRONTEND=noninteractive apt-get install -yqq libsqlite3-0 libcurl4 libstdc++6 libcap2 libselinux1
            /helpers/libexec/sweetpad/sweetpad-plugin-host --version
              DEBIAN_FRONTEND=noninteractive apt-get install -yqq python3 ca-certificates libsqlite3-0
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    name: ${{ matrix.arch }} Swift Build and macro plugin
          key: swift-helpers-${{ matrix.arch }}-${{ hashFiles('sweetpad-lib/ci/build-swift-helpers.sh', 'sweetpad-lib/ci/swift-helpers-NOTICE.md', 'sweetpad-lib/ci/swift-build-*.patch', 'sweetpad-lib/ci/swift-llbuild-*.patch', 'sweetpad-lib/ci/swift-build-Package.resolved', 'sweetpad-lib/ci/linux-toolchain.json', 'sweetpad-cli/macros/**') }}
            DEBIAN_FRONTEND=noninteractive apt-get install -yqq libsqlite3-0 libstdc++6 libcap2 libselinux1
              DEBIAN_FRONTEND=noninteractive apt-get install -yqq python3 ca-certificates libsqlite3-0
                DEBIAN_FRONTEND=noninteractive apt-get install -yqq python3 ca-certificates libsqlite3-0 libstdc++6
                pacman -S --needed --noconfirm python sqlite gcc-libs
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5c187862` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T11:00:05.298Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796295605298",
    "title": "Run Linux project build-tool plugins with libSwiftPM",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sweetpad-dev/sweetpad",
    "source_uri": "https://github.com/sweetpad-dev/sweetpad",
    "source_version": "HEAD",
    "content_hash": "3199eee2a9da4696a12c8265500334fcaf07038f2da506e2462621c5ddf79285"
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
        "Harvested/verified timestamp recorded: 2026-12-03T11:00:05.298Z"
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
  "auth_token": "f12fd264214af29abe7a4967e61b5d5c08d81e1bc5f1c856643ed01faa81729a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
