# Candidate Directive: [CD-TAPQ] tighten copilot blocker and background rules

<!-- PROVENANCE_START
{
  "source_repository": "herdrdev-herdr-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T04:41:17.243Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-herdrdev-herdr-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [herdrdev-herdr-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T04:41:17.243Z`  
> **Learning ID**: `LEARN-EVO-herdrdev-herdr-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `distribution/agent-detection/github-copilot.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in herdrdev/herdr. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `47171967`: tighten copilot blocker and background rules. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `distribution/agent-detection/github-copilot.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
version = "2026.12.05.2"
# Pair hints on one footer, including narrow wraps and adjacent bordered footer rows.
any = [
  { regex = ['''
(?imx)^[\x20\t│║|]*(?:[^│║|·•,\r\n]+[·•,|][\x20\t]*)*
 \be\r?\n?n\r?\n?t\r?\n?e\r?\n?r (?:[\x20\t]+|[\x20\t]*\r?\n[\x20\t]*)(?:(?:to[\x20\t]+)?s\r?\n?e\r?\n?l\r?\n?e\r?\n?c\r?\n?t|to[\x20\t]+(?:confirm|submit)|accept)\b
 [\x20\t]*(?:[·•,|][^│║|·•,\r\n]+)*[\x20\t]*
 (?:[·•,|][\x20\t]*|[\x20\t]+|[\x20\t│║|·•,]*\r?\n[\x20\t│║|·•,]*(?:[^│║|·•,\r\n]+[·•,|][\x20\t]*)*)
 \be\r?\n?s\r?\n?c (?:[\x20\t]+|[\x20\t]*\r?\n[\x20\t]*)(?:to[\x20\t]+)?c\r?\n?a\r?\n?n\r?\n?c\r?\n?e\r?\n?l\b
 [\x20\t]*(?:[·•,│║|]|$)
  '''] },
  { regex = ['''
(?imx)^[\x20\t│║|]*(?:[^│║|·•,\r\n]+[·•,|][\x20\t]*)*
 \be\r?\n?s\r?\n?c (?:[\x20\t]+|[\x20\t]*\r?\n[\x20\t]*)(?:to[\x20\t]+)?c\r?\n?a\r?\n?n\r?\n?c\r?\n?e\r?\n?l\b
 [\x20\t]*(?:[·•,|][^│║|·•,\r\n]+)*[\x20\t]*
 (?:[·•,|][\x20\t]*|[\x20\t]+|[\x20\t│║|·•,]*\r?\n[\x20\t│║|·•,]*(?:[^│║|·•,\r\n]+[·•,|][\x20\t]*)*)
 \be\r?\n?n\r?\n?t\r?\n?e\r?\n?r (?:[\x20\t]+|[\x20\t]*\r?\n[\x20\t]*)(?:(?:to[\x20\t]+)?s\r?\n?e\r?\n?l\r?\n?e\r?\n?c\r?\n?t|to[\x20\t]+(?:confirm|submit)|accept)\b
 [\x20\t]*(?:[·•,│║|]|$)
  '''] },
region = "bottom_non_em
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
version = "2026.12.05.1"
# Copilot's hints can wrap even in the middle of a word.
all = [
  { any = [
    { contains = ["esc to cancel"] },
    { contains = ["esc cancel"] },
    { regex = ['(?i)\be(?:\r?\n)?s(?:\r?\n)?c\s+c(?:\r?\n)?a(?:\r?\n)?n(?:\r?\n)?c(?:\r?\n)?e(?:\r?\n)?l\b'] },
  ] },
  { any = [
    { contains = ["enter to select"] },
    { contains = ["enter select"] },

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T04:41:17.433Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796532077433",
    "title": "tighten copilot blocker and background rules",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "herdrdev-herdr-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ebba2887b01597af413cfd11ae7ce8cca3c973c5d1823a4a4d399b8163fd1cc2"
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
        "Harvested/verified timestamp recorded: 2026-12-06T04:41:17.434Z"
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
  "auth_token": "c410ea17682baadb1d34615c7f1353ed18568427997c86018d96220b500a54da"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
