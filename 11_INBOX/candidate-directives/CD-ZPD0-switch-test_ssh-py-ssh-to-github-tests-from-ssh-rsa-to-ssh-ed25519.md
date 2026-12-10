# Candidate Directive: [CD-ZPD0] Switch test_ssh.py SSH-to-github tests from ssh-rsa to ssh-ed25519

<!-- PROVENANCE_START
{
  "source_repository": "saltstack-salt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T07:12:55.157Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-saltstack-salt-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack-salt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T07:12:55.157Z`  
> **Learning ID**: `LEARN-EVO-saltstack-salt-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/integration/modules/test_ssh.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in saltstack/salt. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `308adc9d`: Switch test_ssh.py SSH-to-github tests from ssh-rsa to ssh-ed25519. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/integration/modules/test_ssh.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
GITHUB_ED25519_KEY = (
    "AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl"
)

        Check that known host information is returned from remote host.

        Uses the ed25519 host key because github.com no longer offers the
        legacy "ssh-rsa" host-key algorithm to clients that cannot negotiate
        rsa-sha2-256/512 (OpenSSH < 7.8, e.g. Amazon Linux 2).
            "ssh.recv_known_host_entries", ["github.com"], enc="ssh-ed25519"
            self.assertEqual(ret[0]["enc"], "ssh-ed25519")
            self.assertEqual(ret[0]["key"], GITHUB_ED25519_KEY)
            self.assertEqual(ret[0]["fingerprint"], GITHUB_FINGERPRINTS["ssh-ed25519"])

        Uses the ed25519 host key because github.com no longer offers the
        legacy "ssh-rsa" host-key algorithm to clients that cannot negotiate
        rsa-sha2-256/512 (OpenSSH < 7.8, e.g. Amazon Linux 2).
        # add ssh-ed25519 item
            enc="ssh-ed25519",
                ret["new"][0]["fingerprint"], GITHUB_FINGERPRINTS["ssh-ed25519"]
            self.assertEqual(ret["fingerprint"], GITHUB_FINGERPRINTS["ssh-ed25519"])
            enc="ssh-ed25519",
        # check that the two host keys we can alwa
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        Check that known host information is returned from remote host
            "ssh.recv_known_host_entries", ["github.com"], enc="ssh-rsa"
            self.assertEqual(ret[0]["enc"], "ssh-rsa")
            self.assertEqual(ret[0]["key"], self.key)
            self.assertEqual(ret[0]["fingerprint"], GITHUB_FINGERPRINTS["ssh-rsa"])
        # add ssh-rsa item
            enc="ssh-rsa",
                ret["new"][0]["fingerprint"], GITHUB_FINGERPRINTS["ssh-rsa"]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T07:12:55.330Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796886775330",
    "title": "Switch test_ssh.py SSH-to-github tests from ssh-rsa to ssh-ed25519",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack-salt-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "41c3cc13414d6ffcd3440513863704c113d27c8bdc6e3074ed07aee041177fa5"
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
        "Harvested/verified timestamp recorded: 2026-12-10T07:12:55.331Z"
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
  "auth_token": "596d6cbdca41d51ce0086e5f3898eb7328da107975aa29b1c19bd906a7f65629"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
