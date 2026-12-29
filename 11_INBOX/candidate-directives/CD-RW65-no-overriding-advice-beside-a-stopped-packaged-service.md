# Candidate Directive: [CD-RW65] no overriding advice beside a stopped packaged service

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "1b5d9793",
  "license": "NOASSERTION",
  "timestamp": "2026-12-29T15:48:28.445Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `1b5d9793`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-29T15:48:28.445Z`  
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
Prevents defects observed in production commit `1b5d9793`: installer): no overriding advice beside a stopped packaged service. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/install.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# skips the `service install` commands, for callers where they cannot work. Nor
# are they printed beside a stopped system service from elsewhere.
    if ! has_system_unit; then
        idle_unit=$(other_system_unit)
        if [ -n "$idle_unit" ]; then
            explain_other_system_unit "$idle_unit" 0
            return 0
        fi
    fi
# Say that the systemd system service with the unit file $1, which this installer
# did not set up (see other_system_unit), was left alone, and how to replace it.
#   $2 = was_active ("1"/"0")
# `service install --system` would write a unit that overrides that one, for the
# current user: the node would change user and data directory. A user service
# would be a second node beside it.
explain_other_system_unit() {
    warn "Freenet already has a system service that this installer did not set up:"
    warn "  $1"
    warn "It was left as it is, and this run set up no other service. If it came from"
    warn "a package, your package manager updates it."
    if [ "$2" = "1" ]; then
        warn "It still runs the version it was started with. To restart it:"
        warn "  sudo systemctl restart freenet"
    else
        warn "It is not running.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
# skips the `service install` commands, for callers where they cannot work.
            # `service install --system` would write a unit that overrides this
            # one, for the current user: the node would change user and data
            # directory. A user service would be a second node beside it.
            warn "Freenet already has a system service that this installer did not set up:"
            warn "  $(other_system_unit)"
            warn "It was left as it is, and no other service was set up. If it came from a"
            warn "package, your package manager updates it."
            if [ "$system_was_active" = "1" ]; then
                warn "It still runs the version it was started with. To restart it:"
                warn "  sudo systemctl restart freenet"
            else
                warn "It is not running. To start it:"
                warn "  sudo systemctl start freenet"
            fi
            # No `service install --system` command here: it would skip the checks
            # of the system) branch above. A re-run goes through them.
            warn "To run '$bin' as the service instead, first stop and"
            warn "remove that one (uninstall i
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1b5d9793` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T15:48:28.443Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798559308443",
    "title": "no overriding advice beside a stopped packaged service",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "447a5c1e2fa9916e42feed3d5e058f46d8f2b416e1a0fefadcba09f15e5f3f0e"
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
        "Harvested/verified timestamp recorded: 2026-12-29T15:48:28.443Z"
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
  "auth_token": "ab60f7abedab71bf5d7f66d4493c79ed415be70682b669f626ec3c3cd3f6164e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
