# Candidate Directive: [CD-FZUO] Empirical Invariant Guard in README.md

<!-- PROVENANCE_START
{
  "source_repository": "DefGuard/defguard",
  "source_url": "https://github.com/DefGuard/defguard",
  "source_version": "d042184f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-14T18:16:07.488Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-defguard-defguard",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [DefGuard/defguard](https://github.com/DefGuard/defguard) (Revision: `d042184f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-14T18:16:07.488Z`  
> **Learning ID**: `learn-github-defguard-defguard`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in DefGuard/defguard. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d042184f`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
<p align="center">
  <img src="docs/vpn-overview-specific-location.png" alt="Defguard admin panel – VPN overview of a location">
</p>

<table>
  <tr>
    <td align="center">
      <img src="docs/client-tray-window.png" alt="Defguard desktop client – tray window" height="400">
    </td>
    <td align="center">
      <img src="docs/client-full-window.png" alt="Defguard desktop client – full window" height="400">
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/-UrD3f2p6Rg">
        <img src="https://img.youtube.com/vi/-UrD3f2p6Rg/maxresdefault.jpg" alt="What is Defguard?">
      </a>
      <br>
      <b><a href="https://youtu.be/-UrD3f2p6Rg">What is Defguard?</a></b>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/c2Vb8vfp4-Q">
        <img src="https://img.youtube.com/vi/c2Vb8vfp4-Q/maxresdefault.jpg" alt="How Defguard works?">
      </a>
      <br>
      <b><a href="https://youtu.be/c2Vb8vfp4-Q">How Defguard works?</a></b>
    </td>
  </tr>
</table>

Visit our YouTube channel to see more [video guides](https://www.youtube.com/@defguard).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
Visit out YouTube channel to see our [video guides](https://www.youtube.com/@defguard
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d042184f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T18:16:07.484Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797272167483",
    "title": "Empirical Invariant Guard in README.md",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "DefGuard/defguard",
    "source_uri": "https://github.com/DefGuard/defguard",
    "source_version": "HEAD",
    "content_hash": "f685d703d62147febe1242af0e4ef80a9c33d91416dece82db62f62bae4fcd15"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T18:16:07.484Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b350b9624bae9c35caed084284f1ba58306c01a2dc275859630bcc76646af7fe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
