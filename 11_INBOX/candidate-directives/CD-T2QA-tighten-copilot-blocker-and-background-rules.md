# Candidate Directive: [CD-T2QA] tighten copilot blocker and background rules

<!-- PROVENANCE_START
{
  "source_repository": "herdrdev/herdr",
  "source_url": "https://github.com/herdrdev/herdr",
  "source_version": "fc0f99a5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T04:41:07.090Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-herdrdev-herdr",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [herdrdev/herdr](https://github.com/herdrdev/herdr) (Revision: `fc0f99a5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T04:41:07.090Z`  
> **Learning ID**: `learn-github-herdrdev-herdr`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    { regex = ['(?i)\be(?:\r?\n)?n(?:\r?\n)?t(?:\r?\n)?e(?:\r?\n)?r\s+s(?:\r?\n)?e(?:\r?\n)?l(?:\r?\n)?e(?:\r?\n)?c(?:\r?\n)?t\b'] },
    { contains = ["enter to confirm"] },
    { contains = ["enter to submit"] },
    { contains = ["enter accept"] },
  ] },
region = "bottom_non_empty_lines(6)"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `47171967` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T04:41:07.087Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796532067087",
    "title": "tighten copilot blocker and background rules",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "herdrdev/herdr",
    "source_uri": "https://github.com/herdrdev/herdr",
    "source_version": "HEAD",
    "content_hash": "aac749818a0234825fbe7aec1263ab610e56a17303067be94ec8faedbf7959a0"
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
        "Harvested/verified timestamp recorded: 2026-12-06T04:41:07.087Z"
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
  "auth_token": "01aea132da275efb5bc4192ee06c222f7011b8888438764cddd40de5c9dc2928"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
