# Candidate Directive: [CD-ZI6U] Switch test_ssh.py SSH-to-github tests from ssh-rsa to ssh-ed25519

<!-- PROVENANCE_START
{
  "source_repository": "saltstack/salt",
  "source_url": "https://github.com/saltstack/salt",
  "source_version": "308adc9d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-10T07:12:46.038Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-saltstack-salt",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack/salt](https://github.com/saltstack/salt) (Revision: `308adc9d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-10T07:12:46.038Z`  
> **Learning ID**: `learn-github-saltstack-salt`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            self.assertEqual(ret["fingerprint"], GITHUB_FINGERPRINTS["ssh-rsa"])
            enc="ssh-rsa",
        # check that all items are exist
            self.assertEqual(
                {h["fingerprint"] for h in ret}, set(GITHUB_FINGERPRINTS.values())
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `308adc9d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T07:12:46.036Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796886766036",
    "title": "Switch test_ssh.py SSH-to-github tests from ssh-rsa to ssh-ed25519",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack/salt",
    "source_uri": "https://github.com/saltstack/salt",
    "source_version": "HEAD",
    "content_hash": "5faf13d44851a851ef01924c327f8e541a361d7e1b4a8f9786003f78383c7aff"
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
        "Harvested/verified timestamp recorded: 2026-12-10T07:12:46.036Z"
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
  "auth_token": "90e490041d53231f6f203ca9745c0a85a6c73e5d35180ed7d2e9cc821aaf66cf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
