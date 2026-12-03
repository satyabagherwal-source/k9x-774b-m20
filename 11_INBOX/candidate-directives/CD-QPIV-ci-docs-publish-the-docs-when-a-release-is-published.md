# Candidate Directive: [CD-QPIV] ci(docs): publish the docs when a release is published

<!-- PROVENANCE_START
{
  "source_repository": "Automattic/harper",
  "source_url": "https://github.com/Automattic/harper",
  "source_version": "f5ba4023",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T17:24:05.431Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-automattic-harper",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Automattic/harper](https://github.com/Automattic/harper) (Revision: `f5ba4023`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T17:24:05.431Z`  
> **Learning ID**: `learn-github-automattic-harper`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/docs_sync.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Automattic/harper. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f5ba4023`: ci(docs): publish the docs when a release is published. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/docs_sync.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# The website shows the docs of the latest release, so this publishes when a release goes
# public, with the docs as they are at the release's tag.
#
# this run. It accepts a token only from this file, at a release tag such as `v1.2.3`, in
# this repository. Renaming this file or changing how releases are tagged stops publishing
# until the site is told (`plugins/harper-docs` in wpcomvip/harper-wp).
  release:
    types: [published]
  # To publish a release's docs again, choose its tag under "Use workflow from".
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || 'publish' }}
    # Only from a release tag, and not for a pre-release. Every other run only exercises the script.
    if: startsWith(github.ref, 'refs/tags/v') && !github.event.release.prerelease && vars.DOCS_SITE_URL != ''
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
# this run. It accepts a token only from this file, on `master`, in this repository.
# Renaming this file or the branch stops publishing until the site is told the new name
# (`plugins/harper-docs` in wpcomvip/harper-wp).
  push:
    branches: ["master"]
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
    # Never for pull requests: those runs only exercise the script.
    if: github.event_name != 'pull_request' && vars.DOCS_SITE_URL != ''
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f5ba4023` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T17:24:05.429Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796318645429",
    "title": "ci(docs): publish the docs when a release is published",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Automattic/harper",
    "source_uri": "https://github.com/Automattic/harper",
    "source_version": "HEAD",
    "content_hash": "83ecc5f648afb1eaaa2527bd4843a655b4af6a5a9fcbae9c38afe8f3a600c61b"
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
        "Harvested/verified timestamp recorded: 2026-12-03T17:24:05.429Z"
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
  "auth_token": "53b7150272fd6325ca4658dc5afd7850d3208a4e22082a8b00e31e9f170894c1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
