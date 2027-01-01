# Candidate Directive: [CD-9EGE] brand): rename project from Universal Throat to UniThroat across UI, workflows,

<!-- PROVENANCE_START
{
  "source_repository": "babysor-unithroat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T11:41:09.361Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-babysor-unithroat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [babysor-unithroat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T11:41:09.361Z`  
> **Learning ID**: `LEARN-EVO-babysor-unithroat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain E

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/CONTRIBUTING.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in babysor/UniThroat. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `80866b8c`: brand): rename project from Universal Throat to UniThroat across UI, workflows, docs, SEO, and tools. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/CONTRIBUTING.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Contributing to UniThroat v2
Welcome! UniThroat is a first-principles physical vocal tract synthesizer written in **Rust, WASM SIMD128, and WebGPU** — running 100% offline with zero recorded samples.
> v1 is archived read-only on the [`v1-legacy`](https://github.com/babysor/UniThroat/tree/v1-legacy) branch. All active development happens on **v2 (`main`)**.
1. **Test on Your Phone or Headphones (`#1037`):** Open [babysor.github.io/UniThroat](https://babysor.github.io/UniThroat/) and report iOS Safari / Android / Bluetooth audio stability.
Browse all beginner-friendly issues here: **[`good first issue`](https://github.com/babysor/UniThroat/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)**
Or try the zero-Rust prebuilt CLI from **[Releases (`v2.0.1`)](https://github.com/babysor/UniThroat/releases/latest)**:
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
# Contributing to Universal Throat v2
Welcome! Universal Throat is a first-principles physical vocal tract synthesizer written in **Rust, WASM SIMD128, and WebGPU** — running 100% offline with zero recorded samples.
> v1 is archived read-only on the [`v1-legacy`](https://github.com/babysor/UniversalThroat/tree/v1-legacy) branch. All active development happens on **v2 (`main`)**.
1. **Test on Your Phone or Headphones (`#1037`):** Open [babysor.github.io/UniversalThroat](https://babysor.github.io/UniversalThroat/) and report iOS Safari / Android / Bluetooth audio stability.
Browse all beginner-friendly issues here: **[`good first issue`](https://github.com/babysor/UniversalThroat/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)**
Or try the zero-Rust prebuilt CLI from **[Releases (`v2.0.1`)](https://github.com/babysor/UniversalThroat/releases/latest)**:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `80866b8c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T11:41:09.608Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798803669608",
    "title": "brand): rename project from Universal Throat to UniThroat across UI, workflows,",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "babysor-unithroat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "36998ec6e16f14d6f3d8706f530af42a0f6d178868c6c208ab6c08c3eeb2c3f2"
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
        "Harvested/verified timestamp recorded: 2027-01-01T11:41:09.609Z"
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
  "auth_token": "854b9ddbebfec3fdc8fc8e6e8b0ace747d90fd566ce70f0b3b0f65fc8be23dcf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
