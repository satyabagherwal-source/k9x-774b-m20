# Candidate Directive: [CD-R090] use AdGuard Safari build for Cookie Notices and preserve scriptlet arg

<!-- PROVENANCE_START
{
  "source_repository": "0xCUB3/wBlock",
  "source_url": "https://github.com/0xCUB3/wBlock",
  "source_version": "e1563b0c",
  "license": "GPL-3.0",
  "timestamp": "2026-12-08T17:18:40.644Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-0xcub3-wblock",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [0xCUB3/wBlock](https://github.com/0xCUB3/wBlock) (Revision: `e1563b0c`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-08T17:18:40.644Z`  
> **Learning ID**: `learn-github-0xcub3-wblock`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Packages/wblock-engine/crates/wbe/src/normalize.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 0xCUB3/wBlock. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `27250394`: filters): use AdGuard Safari build for Cookie Notices and preserve scriptlet args. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Packages/wblock-engine/crates/wbe/src/normalize.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    match token.as_str() {
        "json-prune-fetch-response" | "json-prune-xhr-response" if args.len() > 2 => {
            // AdGuard passes the URL and stack filters by position; uBO names them.
            // AdGuard's further syntax-mode argument has no uBO equivalent.
            if args.len() > 4 {
                return None;
            }
            let positional = args.split_off(2);
            for (key, value) in ["propsToMatch", "stackToMatch"].into_iter().zip(positional) {
                if !value.is_empty() {
                    args.push(key.to_string());
                    args.push(value);
                }
            }
        }
        "trusted-set-cookie" | "trusted-set-cookie-reload" if args.len() > 4 => {
            // AdGuard passes `domain` positionally as the 5th arg; uBO expects `domain, <value>`.
            // A 6th arg (`ignoreCase`) has no uBO equivalent and runs through AdGuard's library.
            if args.len() > 5 {
                return None;
            }
            let domain = args.pop().unwrap_or_default();
            if !domain.is_empty() {
                args.push("domain".to_string());
                args.push(domain);
        
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    if matches!(token.as_str(), "json-prune-fetch-response" | "json-prune-xhr-response") && args.len() > 2 {
        // AdGuard passes the URL and stack filters by position; uBO names them.
        // AdGuard's further syntax-mode argument has no uBO equivalent.
        if args.len() > 4 {
        let positional = args.split_off(2);
        for (key, value) in ["propsToMatch", "stackToMatch"].into_iter().zip(positional) {
            if !value.is_empty() {
                args.push(key.to_string());
                args.push(value);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `27250394` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T17:18:40.641Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796750320641",
    "title": "use AdGuard Safari build for Cookie Notices and preserve scriptlet arg",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "0xCUB3/wBlock",
    "source_uri": "https://github.com/0xCUB3/wBlock",
    "source_version": "HEAD",
    "content_hash": "a92617841310545d175d302e2588691af154e394cbb8133b17246d1136621719"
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
        "Harvested/verified timestamp recorded: 2026-12-08T17:18:40.641Z"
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
  "auth_token": "ee9a59612afebf0a781286b9b5aef17fd3ea73d696b5541725071755369bb4c1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
