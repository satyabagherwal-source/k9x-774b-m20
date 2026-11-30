# Candidate Directive: [CD-VIF4] bound WS slow readers and add dashboard framing headers

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "6c2d033c",
  "license": "NOASSERTION",
  "timestamp": "2026-11-30T13:24:52.096Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `6c2d033c`).  
> **License**: NOASSERTION | **Timestamp**: `2026-11-30T13:24:52.096Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/client_events.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9e3e9e8c`: server): bound WS slow readers and add dashboard framing headers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/client_events.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            // `Authenticate` can still reach this dispatch from legacy/stdlib
            // clients (unlike `Disconnect`, which the websocket layer
            // intercepts and returns early on). Connection `auth_token` and
            // `origin_contract` are bound once at WebSocket upgrade (never
            // overwritten by an unverified in-band `Authenticate` frame), and
            // no dispatch response is expected or awaited by the client. An
            // earlier version of this catch-all folded `Authenticate` into the
            // "unsupported" error path below, which broke stdlib clients older
            // than freenet-stdlib#94 (any `Err` response rejects all in-flight
            // requests on that connection). Keep this arm silent.
    /// through without mutating connection identity; see the comment on the
    /// that connection's in-flight requests -- so this one arm being wrong
            "in-band Authenticate is a compatibility no-op (connection identity \
             is bound at WebSocket upgrade); process_open_request must return \
             Ok(None), not an error. Got: {result:?}"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            // `Authenticate` DOES reach this dispatch in production (unlike
            // `Disconnect`, which the websocket layer intercepts and returns
            // early on) — `websocket.rs` captures the token into
            // `auth_token` at the connection level and then forwards the
            // request through to here (see `websocket.rs` around the
            // `if let ClientRequest::Authenticate { token } = &req` check,
            // just before `request_sender.send(...)`). Its effect already
            // happened; no dispatch response is expected or awaited by the
            // client. An earlier version of this catch-all folded
            // `Authenticate` into the "unsupported" error path below,
            // which meant every authentication returned an error to the
            // client — and against a stdlib client older than the fix in
            // freenet-stdlib#94, any `Err` response rejects ALL of that
            // connection's in-flight requests. Keep this arm silent.
    /// through after capturing the token — see the comment on the
    /// that connection's in-flight requests — so this one arm being wrong
            "Authenticate's effect alr
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9e3e9e8c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T13:24:52.094Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796045092094",
    "title": "bound WS slow readers and add dashboard framing headers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "b3dc23564247dfd39f304680c12fecb1f5dd87e5e6bcc28f86ebf61962be9cb1"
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
        "Harvested/verified timestamp recorded: 2026-11-30T13:24:52.094Z"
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
  "auth_token": "b155fdbcd19a23c15eb53a64dd25c849fb7bb4e0eedaed3149bcf61c3a966960"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
