# Candidate Directive: [CD-AJXT] harden live simulator CLI timeouts, open-ui Xcode lookup, and optimize reporting

<!-- PROVENANCE_START
{
  "source_repository": "anshpay/simbox",
  "source_url": "https://github.com/anshpay/simbox",
  "source_version": "deb97480",
  "license": "MIT",
  "timestamp": "2026-12-12T04:36:44.273Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-anshpay-simbox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anshpay/simbox](https://github.com/anshpay/simbox) (Revision: `deb97480`).  
> **License**: MIT | **Timestamp**: `2026-12-12T04:36:44.273Z`  
> **Learning ID**: `learn-github-anshpay-simbox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/simbox/cli.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anshpay/simbox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4c3c9a3b`: harden live simulator CLI timeouts, open-ui Xcode lookup, and optimize reporting. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/simbox/cli.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    iphone_list.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl list timeout in seconds (default: 90).",
    )
    iphone_boot.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl boot timeout in seconds (default: 180).",
    )
    iphone_shutdown.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl shutdown timeout in seconds (default: 60).",
    )
    iphone_install.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl install timeout in seconds (default: 300).",
    )
    iphone_open_url.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl openurl timeout in seconds (default: 60).",
    )
        help="Screenshot timeout in seconds per guest command (default: 60).",
    iphone_displays.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl display enumeration timeout in seconds (default: 60).",
    )
    iphone_display.add_argument(
        "--timeout",
        type=float,
   
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        help="Screenshot timeout in seconds (default: 60).",
        devices = bridge.list_devices()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4c3c9a3b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T04:36:44.270Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797050204270",
    "title": "harden live simulator CLI timeouts, open-ui Xcode lookup, and optimize reporting",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anshpay/simbox",
    "source_uri": "https://github.com/anshpay/simbox",
    "source_version": "HEAD",
    "content_hash": "5eb9302ba472a0227afbaad2813699e7ab1d4605efc3e4355bdaf3691fc26e93"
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
        "Harvested/verified timestamp recorded: 2026-12-12T04:36:44.270Z"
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
  "auth_token": "bace9b715de946027774b7e14469e37f05ce525a3da3a20b97a8632740adcb20"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
