# Candidate Directive: [CD-LYJS] Yazi as the default desktop file manager on Linux/macOS/Windows

<!-- PROVENANCE_START
{
  "source_repository": "sxyazi/yazi",
  "source_url": "https://github.com/sxyazi/yazi",
  "source_version": "adeca345",
  "license": "MIT",
  "timestamp": "2026-12-30T11:47:35.080Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sxyazi-yazi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sxyazi/yazi](https://github.com/sxyazi/yazi) (Revision: `adeca345`).  
> **License**: MIT | **Timestamp**: `2026-12-30T11:47:35.080Z`  
> **Learning ID**: `learn-github-sxyazi-yazi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `AGENTS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sxyazi/yazi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `adeca345`: Yazi as the default desktop file manager on Linux/macOS/Windows. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `AGENTS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Use kebab-case for project-defined configuration values, including enum values, and snake_case for configuration keys. Keep serde and strum naming consistent; preserve external names, paths, commands, and user-provided strings as required by their own contracts.
- Choose simple, elegant, expressive, and creative names for variables, modules, functions, and other symbols that describe their purpose and follow established terminology and idiom. Prefer code that explains itself through its names and structure. Where possible, use contrasting names on a consistent semantic axis (for example, `ours` and `theirs`, `old` and `new`, or `source` and `target`), especially for complex state transitions, so related roles are immediately distinguishable without tracing their history. Avoid forced or ambiguous opposites. If a function is difficult to name accurately, consider splitting its responsibilities. When equivalent names are available, align the name's natural default with the type's default; for booleans, prefer a name whose `false` value represents the common state (for example, `seekless` when handles normally support seeking), so `Default` and `unwrap_or_default()` do not need spec
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Choose simple, elegant, expressive, and creative names for variables, modules, functions, and other symbols that describe their purpose and follow established terminology and idiom. Prefer code that explains itself through its names and structure. If a function is difficult to name accurately, consider splitting its responsibilities. When equivalent names are available, align the name's natural default with the type's default; for booleans, prefer a name whose `false` value represents the common state (for example, `seekless` when handles normally support seeking), so `Default` and `unwrap_or_default()` do not need special initialization.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `adeca345` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T11:47:35.078Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798631255078",
    "title": "Yazi as the default desktop file manager on Linux/macOS/Windows",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sxyazi/yazi",
    "source_uri": "https://github.com/sxyazi/yazi",
    "source_version": "HEAD",
    "content_hash": "9bc522f05459ca2f01f30e186337654bb29bdfe358b5427c0361f337032b8f06"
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
        "Harvested/verified timestamp recorded: 2026-12-30T11:47:35.078Z"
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
  "auth_token": "caf7efbd85c5865dfc74a66614202854b8426a46c38957d36b55ab5d29a64a85"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
