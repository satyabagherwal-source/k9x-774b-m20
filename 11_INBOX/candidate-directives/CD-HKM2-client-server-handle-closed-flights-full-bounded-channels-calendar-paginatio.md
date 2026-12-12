# Candidate Directive: [CD-HKM2] client,server): handle closed flights, full bounded channels, calendar paginatio

<!-- PROVENANCE_START
{
  "source_repository": "NeuralNomadsAI/CodeNomad",
  "source_url": "https://github.com/NeuralNomadsAI/CodeNomad",
  "source_version": "6ef5e1fb",
  "license": "MIT",
  "timestamp": "2026-12-12T20:33:58.683Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-neuralnomadsai-codenomad",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) (Revision: `6ef5e1fb`).  
> **License**: MIT | **Timestamp**: `2026-12-12T20:33:58.683Z`  
> **Learning ID**: `learn-github-neuralnomadsai-codenomad`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/rune-app/src/agent/forms_sync.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f9346a25`: client,server): handle closed flights, full bounded channels, calendar pagination and allowlist duplicate. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/rune-app/src/agent/forms_sync.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        match self.handle.forms.try_send(job) {
            Ok(()) => {
                self.forms_lane.reading = true;
                if generation == self.forms_lane.generation {
                    self.forms_lane.trailing = false;
                }
                self.forms_lane.started = started;
                self.forms_lane.hint_during_job = false;
            }
            Err(error) if error.is_full() => {
                self.forms_lane.trailing = true;
            Err(_) => {}
        match tx.try_send(generation) {
            Ok(()) => {
                self.session_forms_reading = true;
                if generation == self.forms_lane.generation {
                    self.session_forms_trailing = false;
                }
                self.session_forms_started = started;
                self.forms_lane.hint_during_job = false;
            }
            Err(error) if error.is_full() => {
                self.session_forms_trailing = true;
            Err(_) => {}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if self.handle.forms.try_send(job).is_ok() {
            self.forms_lane.reading = true;
            if generation == self.forms_lane.generation {
                self.forms_lane.trailing = false;
            self.forms_lane.started = started;
            self.forms_lane.hint_during_job = false;
        if tx.try_send(generation).is_ok() {
            self.session_forms_reading = true;
            if generation == self.forms_lane.generation {
                self.session_forms_trailing = false;
            self.session_forms_started = started;
            self.forms_lane.hint_during_job = false;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f9346a25` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T20:33:58.681Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797107638681",
    "title": "client,server): handle closed flights, full bounded channels, calendar paginatio",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NeuralNomadsAI/CodeNomad",
    "source_uri": "https://github.com/NeuralNomadsAI/CodeNomad",
    "source_version": "HEAD",
    "content_hash": "d645e8fed59720e1acfb322c30986d18614dd18d837b4eae98c545bf51f4824f"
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
        "Harvested/verified timestamp recorded: 2026-12-12T20:33:58.681Z"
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
  "auth_token": "eb5eb1bd205d64a26da0888e6de25ab6bfaaaa6ae53567dce2cd1451995eb225"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
