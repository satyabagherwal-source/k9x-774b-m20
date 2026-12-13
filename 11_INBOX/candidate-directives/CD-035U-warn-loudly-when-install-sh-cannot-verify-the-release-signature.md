# Candidate Directive: [CD-035U] warn loudly when install.sh cannot verify the release signature

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "50ebd687",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T02:52:17.538Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `50ebd687`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T02:52:17.538Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `scripts/install.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `50ebd687`: warn loudly when install.sh cannot verify the release signature. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/install.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# versions reject `-Y` as an unknown option. If this guesses wrong (reports
# support that is not there), a working .sshsig fails verification, and that is
# fatal by design: it cannot be told apart from a bad signature.
        warn_unverified "OpenSSL >= 3.0 was not found, and SHA256SUMS.txt.sshsig is not published for this release, so ssh-keygen cannot verify it either."
# Where to get a verifier, by platform. Debian 10 and Ubuntu 18.04 ship
# neither OpenSSL 3 nor OpenSSH 8.1; they need a newer OS or a newer container.
VERIFIER_INSTALL_HINT="Install a verifier: OpenSSL 3 (macOS: 'brew install openssl@3'; RHEL/Rocky/Alma 8: 'dnf install openssl3' from EPEL, which provides the 'openssl3' binary; Amazon Linux 2 has no openssl3 package, so use OpenSSH >= 8.1 or Amazon Linux 2023; Debian 12+ and Ubuntu 22.04+: the 'openssl' package) or OpenSSH >= 8.1 for 'ssh-keygen -Y verify' (Debian 11+ and Ubuntu 20.04+: the 'openssh-client' package), then re-run. Debian 10 and Ubuntu 18.04 have neither; use a newer OS."

# The install continues, but the release signature was NOT checked. Say so
# plainly, and say how to get a verifier. $1 = why nothing could verify.
warn_unverified() {
    warn 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
# versions reject `-Y` as an unknown option. If this guesses wrong, the
# verification below fails with an error (it does not skip), so a wrong guess
# refuses the install rather than weakening it.
        warn "OpenSSL >= 3.0 not found, and SHA256SUMS.txt.sshsig is not published for this release; skipping signature verification of SHA256SUMS.txt."
        warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
#   1. OpenSSL >= 3.0 present: verify the raw Ed25519 SHA256SUMS.txt.sig. A
#      missing, malformed or wrong signature is fatal.
#      warn and continue with SHA256 checksum verification.
    if [ -n "$ossl" ]; then
    warn "Neither OpenSSL >= 3.0 nor ssh-keygen with '-Y verify' (OpenSSH >= 8.1) was found; skipping signature verification of SHA256SUMS.txt."
    warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `50ebd687` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T02:52:17.536Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797130337536",
    "title": "warn loudly when install.sh cannot verify the release signature",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "de7479da6b1df69f7e7380f8a0edc8d8b1f8c328fdc12e4c77eff278c7534af3"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T02:52:17.536Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "2f5832420a2f84b40db52ed43bc56ac06ff4ab8177b6fc1bedec6d33207fb39c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
