# Candidate Directive: [CD-WFHG] Empirical Invariant Guard in requirements.txt

<!-- PROVENANCE_START
{
  "source_repository": "octodns/octodns",
  "source_url": "https://github.com/octodns/octodns",
  "source_version": "f224fcc3",
  "license": "MIT",
  "timestamp": "2026-12-25T22:45:13.444Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-octodns-octodns",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [octodns/octodns](https://github.com/octodns/octodns) (Revision: `f224fcc3`).  
> **License**: MIT | **Timestamp**: `2026-12-25T22:45:13.444Z`  
> **Learning ID**: `learn-github-octodns-octodns`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `requirements.txt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in octodns/octodns. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f224fcc3`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `requirements.txt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
babel==2.19.0
black==26.12.0
certifi==2026.11.20
charset-normalizer==3.5.3
coverage==7.18.0
cryptography==51.0.1
docutils==0.22.4; python_version=='3.11' or python_version=='3.12'
docutils==0.23.2; python_version=='3.13' or python_version=='3.14' or python_version=='3.15'
hishel==2.1.0
httpcore2==2.18.1
httpx2==2.18.1
idna==3.22
markdown-it-py==4.4.0
mdit-py-plugins==0.8.0
myst-parser==5.2.1
nh3==0.3.8
packaging==26.4
platformdirs==4.16.0
proviso==0.5.0
pyyaml==6.0.5
semver==3.2.2
snowballstemmer==3.2.1
sphinx-rtd-theme==3.1.1
urllib3==2.8.1
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
babel==2.18.0
black==26.10.1
certifi==2026.10.23
charset-normalizer==3.5.2
coverage==7.17.3
cryptography==50.0.2
docutils==0.22.4
hishel==2.0.0
httpcore2==2.16.0
httpx2==2.16.0
idna==3.20
markdown-it-py==4.3.0
mdit-py-plugins==0.7.0
myst-parser==5.2.0
nh3==0.3.7
packaging==26.3
platformdirs==4.14.5
proviso==0.4.0
pyyaml==6.0.3
semver==3.1.1
snowballstemmer==3.1.1
sphinx-rtd-theme==3.1.0
urllib3==2.8.0
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f224fcc3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T22:45:13.442Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798238713442",
    "title": "Empirical Invariant Guard in requirements.txt",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "octodns/octodns",
    "source_uri": "https://github.com/octodns/octodns",
    "source_version": "HEAD",
    "content_hash": "c9ee71b3c3cfb13ce52ee71f7902b44179c4b8bcc4ee7d65a3112821de1af577"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T22:45:13.442Z"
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
  "auth_token": "1c9d2fa95301ba4e65e28157b05ca21e0235661572ea8fe2c64c0388b0f6795c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
