# Candidate Directive: [CD-WRKE] replace unwritable auto-update lockout files instead of failing

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "a8a74779",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T23:23:43.886Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `a8a74779`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T23:23:43.886Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/bin/commands/auto_update.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `aa0edc7e`: replace unwritable auto-update lockout files instead of failing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/bin/commands/auto_update.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
pub(crate) const LOCKOUT_RETRY_FILE: &str = "update_lockout_retry";

/// The install-failure lockout counter (#3934).
pub(crate) const UPDATE_FAILURES_FILE: &str = "update_failures";
/// * Writing `1` bounds the damage. The counter used to be written in place
///   (`fs::write`, not atomic), so a power cut during an older binary's
///   record could leave a truncated, hence unparseable, counter, and a manual
///   edit can still produce one. Persisting `MAX + 1` for that would turn one
    match fs::read_to_string(dir.join(UPDATE_FAILURES_FILE)) {
    let path = dir.join(UPDATE_FAILURES_FILE);
        let raw = count.to_string();
        // Replaced through a temporary and a rename, so a read-only or
        // foreign-owned counter in a writable directory still counts (#5763).
        // If that fails, the in-place write is still tried: it is all that
        // was tried before, so this never records less than it used to.
        //
        // The in-place fallback serves a directory the temporary cannot be
        // created in (read-only or not ours) that still holds a counter this
        // process may write, which is all the old code could record. A
        // foreign-owned 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
const LOCKOUT_RETRY_FILE: &str = "update_lockout_retry";
/// * Writing `1` bounds the damage. `fs::write` is not atomic, so a power cut
///   during [`record_update_failure_at`] can leave a truncated — hence
///   unparseable — counter. Persisting `MAX + 1` for that would turn one
    match fs::read_to_string(dir.join("update_failures")) {
    let path = dir.join("update_failures");
        let _write = fs::write(&path, count.to_string());
    let _rm = fs::remove_file(dir.join("update_failures"));
    let counter = dir.join("update_failures");
    match fs::read_to_string(dir.join("update_failures")) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `aa0edc7e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T23:23:43.884Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796599423884",
    "title": "replace unwritable auto-update lockout files instead of failing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "bae1459d42b8f2d0f21c1079f7a9e876688630690a766e354d19a7185b01c2c7"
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
        "Harvested/verified timestamp recorded: 2026-12-06T23:23:43.884Z"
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
  "auth_token": "e916d5c57b4040efba15b0fb2817f98b37afa1d196ec4a5826a90f5b2deb3832"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
