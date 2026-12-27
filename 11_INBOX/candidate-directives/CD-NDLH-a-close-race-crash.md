# Candidate Directive: [CD-NDLH] a close race crash

<!-- PROVENANCE_START
{
  "source_repository": "datalevin/datalevin",
  "source_url": "https://github.com/datalevin/datalevin",
  "source_version": "f22d0824",
  "license": "EPL-2.0",
  "timestamp": "2026-12-27T22:41:31.541Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-datalevin-datalevin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [datalevin/datalevin](https://github.com/datalevin/datalevin) (Revision: `f22d0824`).  
> **License**: EPL-2.0 | **Timestamp**: `2026-12-27T22:41:31.541Z`  
> **Learning ID**: `learn-github-datalevin-datalevin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/datalevin/binding/cpp.clj`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in datalevin/datalevin. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3d84b443`: a close race crash. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Clojure data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/datalevin/binding/cpp.clj`.

**VERIFIED IMPLEMENTATION PATTERN**:
```clojure
// Verified production-grade fix pattern:
                    ;; Preserve the public closed-handle error after teardown.
                    `(~method ~args
                       (i/check-ready ~(first args))
                       (native-call ~'info ~@body)))
          :write-groups :catalog-lock :native-lifetime
      ;; The teardown owner may persist vector indexes after draining users.
      ;; It already has exclusive use until the native environment closes.
                    (when-not (lifetime/teardown-owner? guard)
                      (lifetime/enter! guard)))]
        ;; The KV wrapper drains its collector before closing the raw
        ;; environment. Calling the collector here would re-enter this close.
        (lifetime/close! guard (or (:wal-close-timeout-ms @info) 30000)
                         #(.close-kv this))
```

**NEGATIVE CONSTRAINT**:
```clojure
// Induced defect failure mode:
                    `(~method ~args (native-call ~'info ~@body)))
          :write-groups :catalog-lock :native-lifetime :close-independent!
                    (lifetime/enter! guard))]
        (if-let [close! (:close-independent! @info)]
          (close!)
          (lifetime/close! guard (or (:wal-close-timeout-ms @info) 30000)
                           #(.close-kv this)))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3d84b443` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T22:41:31.539Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798411291539",
    "title": "a close race crash",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "datalevin/datalevin",
    "source_uri": "https://github.com/datalevin/datalevin",
    "source_version": "HEAD",
    "content_hash": "a803b455b81d7f5ed8323b947c13df2ee8e5d2c34f37362004ab5550d6327e89"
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
        "Harvested/verified timestamp recorded: 2026-12-27T22:41:31.539Z"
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
  "auth_token": "50e18c8acec204100e99071032dced4228edf5326c169ee3b4830ded21373f0e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
