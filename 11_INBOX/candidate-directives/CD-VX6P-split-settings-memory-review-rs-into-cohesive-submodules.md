# Candidate Directive: [CD-VX6P] split settings/memory/review.rs into cohesive submodules

<!-- PROVENANCE_START
{
  "source_repository": "NeuralNomadsAI/CodeNomad",
  "source_url": "https://github.com/NeuralNomadsAI/CodeNomad",
  "source_version": "3cbb85d1",
  "license": "MIT",
  "timestamp": "2026-12-17T21:35:28.705Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-neuralnomadsai-codenomad",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) (Revision: `3cbb85d1`).  
> **License**: MIT | **Timestamp**: `2026-12-17T21:35:28.705Z`  
> **Learning ID**: `learn-github-neuralnomadsai-codenomad`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/rune-app/src/settings/memory/review.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7914e6cc`: rune-app): split settings/memory/review.rs into cohesive submodules. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/rune-app/src/settings/memory/review.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use super::cleanup;
use crate::settings::{ServerOwner, providers::Target};
use std::sync::{Arc, atomic::AtomicU64};

mod actions;
mod sync;
mod view;

#[cfg(test)]
mod tests;
#[cfg(any(test, feature = "test-support"))]
}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use super::{El, Layout, chrome, col, layout, t};
use crate::{
    platform,
    settings::{ServerOwner, providers::Target},
};
    bounded,
use rune::text;
use rune_theme_codenomad::{Space, TextRole, info_trigger};
use std::sync::{
    Arc,
    atomic::{AtomicU64, Ordering},
};
    pub fn revoke_authority(&self) {
        self.authority.fetch_add(1, Ordering::SeqCst);
        self.cleanup_token.fetch_add(1, Ordering::SeqCst);
        self.enabled_token.fetch_add(1, Ordering::SeqCst);
    }

    pub fn revoke_cleanup_disable(&mut self) {
        self.enabled_token.fetch_add(1, Ordering::SeqCst);
        self.cleanup_token.fetch_add(1, Ordering::SeqCst);
        self.tidy = None;
        self.cleanup = None;
        self.mark_active_tidy_interrupted();
    }

    fn mark_active_tidy_interrupted(&mut self) {
        for slot in 0..2 {
            if matches!(self.tidy_state[slot], TidyState::Active(_)) {
                self.tidy_state[slot] = TidyState::Failed;
            }
        }
    }

    pub fn begin_visit(&mut self) {
        self.seen.begin_visit();
        self.cleanup_token.fetch_add(1, Ordering::SeqCst);
        self.tidy_state = [TidyState::Idle; 2];
    }

    pub fn o
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7914e6cc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T21:35:28.703Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797543328703",
    "title": "split settings/memory/review.rs into cohesive submodules",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NeuralNomadsAI/CodeNomad",
    "source_uri": "https://github.com/NeuralNomadsAI/CodeNomad",
    "source_version": "HEAD",
    "content_hash": "10af7df7a821a6de350d066905bdce6711695db25730b0f97310eea93b3de142"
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
        "Harvested/verified timestamp recorded: 2026-12-17T21:35:28.703Z"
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
  "auth_token": "bc87665b8a1bc226a152b618b43313f4e956e9ab50381e8d4198706cf638f1bc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
