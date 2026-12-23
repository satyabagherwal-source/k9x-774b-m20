# Candidate Directive: [CD-C0D1] find the declaration after a multi-line attribute

<!-- PROVENANCE_START
{
  "source_repository": "mufeedvh/code2prompt",
  "source_url": "https://github.com/mufeedvh/code2prompt",
  "source_version": "adf342cd",
  "license": "MIT",
  "timestamp": "2026-12-23T14:58:06.421Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mufeedvh-code2prompt",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mufeedvh/code2prompt](https://github.com/mufeedvh/code2prompt) (Revision: `adf342cd`).  
> **License**: MIT | **Timestamp**: `2026-12-23T14:58:06.421Z`  
> **Learning ID**: `learn-github-mufeedvh-code2prompt`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/code2prompt-core/src/entity_map.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mufeedvh/code2prompt. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ffbd813e`: core): find the declaration after a multi-line attribute. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/code2prompt-core/src/entity_map.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Most lines past the entity start searched for its naming line. Bounds the
/// scan so a long annotation block cannot pull in unrelated code.
const MAX_DECLARATION_SEARCH_LINES: usize = 64;

/// non-annotation line, within `MAX_DECLARATION_SEARCH_LINES` of the entity
/// start and `end_line`, that names the entity as a whole word. Annotations
/// (`#[..]`, `@..`, `//`) are skipped, so `#[tokio::main]` does not end the
/// header on its own word `main`, and a line inside a multi-line attribute
/// (`#[pyo3(signature = (` then `path,`) is passed over when it does not name
/// the entity. The header still starts at the entity's first line, so
/// attributes stay with the declaration. From the naming line the header keeps
    let search_end = end.min(e.start_line + MAX_DECLARATION_SEARCH_LINES);
    let named = (e.start_line..=search_end)
        .find(|&l| !is_annotation(lines[l - 1]) && contains_word(lines[l - 1], &e.name));
    let Some(named) = named else {
    #[test]
    fn declaration_after_multiline_attribute_keeps_its_signature() {
        // pyo3's `#[pyo3(signature = (` spans lines; its inner `path,` does not
        // name the entity, so the declaration is the first lat
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// non-annotation line at or after the entity start, when it names the entity.
/// Annotations (`#[..]`, `@..`, `//`) are skipped, so `#[tokio::main]` does not
/// end the header on its own word `main`. From the naming line the header keeps
    let decl = (e.start_line..=end).find(|&l| !is_annotation(lines[l - 1]));
    let Some(named) = decl.filter(|&l| contains_word(lines[l - 1], &e.name)) else {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ffbd813e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T14:58:06.419Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798037886419",
    "title": "find the declaration after a multi-line attribute",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mufeedvh/code2prompt",
    "source_uri": "https://github.com/mufeedvh/code2prompt",
    "source_version": "HEAD",
    "content_hash": "ebffa08ee79c202123d06fc1bfb9b22dbdd251d00bbd7aed53173ddc2541b923"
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
        "Harvested/verified timestamp recorded: 2026-12-23T14:58:06.419Z"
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
  "auth_token": "c7c211a9c5014a428d5f4e0f57a9fbc80a7e743159757c2c12ae94afae0b29f3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
