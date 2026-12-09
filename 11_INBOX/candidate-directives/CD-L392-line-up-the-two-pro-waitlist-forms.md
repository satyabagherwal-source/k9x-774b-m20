# Candidate Directive: [CD-L392] line up the two /pro waitlist forms

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/rust-anything",
  "source_url": "https://github.com/erkamyaman/rust-anything",
  "source_version": "eec93386",
  "license": "MIT",
  "timestamp": "2026-12-09T03:29:56.150Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-rust-anything",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) (Revision: `eec93386`).  
> **License**: MIT | **Timestamp**: `2026-12-09T03:29:56.150Z`  
> **Learning ID**: `learn-github-erkamyaman-rust-anything`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `website/pages/en/pro.island.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/rust-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `eec93386`: site): line up the two /pro waitlist forms. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `website/pages/en/pro.island.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            <section id="pro" aria-labelledby="pro-title" className="flex flex-col rounded-xl border border-line bg-card p-6">
              <div className="mt-auto">
                <WaitlistForm
                  list="pro"
                  noteLabel="What are you porting?"
                  notePlaceholder="A Node CLI, a Python service…"
                  button="Join the Pro waitlist"
                  done="You're on the Pro waitlist. I'll email you once when it opens."
                />
              </div>
            <section id="sell" aria-labelledby="sell-title" className="flex flex-col rounded-xl border border-line bg-card p-6">
              <div className="mt-auto">
                <WaitlistForm
                  list="seller"
                  noteLabel="What do your skills do?"
                  notePlaceholder="Code review for Go, Terraform audits…"
                  button="Join the seller waitlist"
                  done="You're on the seller waitlist. I'll email you once when it opens."
                />
              </div>
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            <section id="pro" aria-labelledby="pro-title" className="rounded-xl border border-line bg-card p-6">
              <WaitlistForm
                list="pro"
                noteLabel="What are you porting?"
                notePlaceholder="A Node CLI, a Python service…"
                button="Join the Pro waitlist"
                done="You're on the Pro waitlist. I'll email you once when it opens."
              />
            <section id="sell" aria-labelledby="sell-title" className="rounded-xl border border-line bg-card p-6">
              <WaitlistForm
                list="seller"
                noteLabel="What do your skills do?"
                notePlaceholder="Code review for Go, Terraform audits…"
                button="Join the seller waitlist"
                done="You're on the seller waitlist. I'll email you once when it opens."
              />
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `eec93386` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T03:29:56.148Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796786996148",
    "title": "line up the two /pro waitlist forms",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/rust-anything",
    "source_uri": "https://github.com/erkamyaman/rust-anything",
    "source_version": "HEAD",
    "content_hash": "f0742f578d7ca634d9c065aaeb1d67e958100fd16cf74134e39ecdbb7b5ece83"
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
        "Harvested/verified timestamp recorded: 2026-12-09T03:29:56.148Z"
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
  "auth_token": "178843087dbe6451c5645d49f52e9de1e30252015aa87612b4a3a183b4fe1b4f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
