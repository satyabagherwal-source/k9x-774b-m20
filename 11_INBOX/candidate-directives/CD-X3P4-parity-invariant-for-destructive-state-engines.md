# Candidate Directive: [CD-X3P4] Parity Invariant for Destructive State Engines

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "7da2b84d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-13T08:25:53.657Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `7da2b84d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-13T08:25:53.657Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In any state-management engine offering both an aggregate inspection operation (`state get`) and an aggregate destruction operation (`state clear`), the inspection projection MUST be an exact superset of the mutation target space. An engineering subsystem MUST NOT delete, flush, un-track, or purge any state category during `clear` that is not visible and accounted for during `get`.

**WHY**:
Violating the `get` $\leftrightarrow$ `clear` symmetry breaks the observability contract. If an agent or human runs `state get`, concludes that no critical state exists, and executes `state clear`, silently wiped hidden state (such as detached audit logs, CI width ratchets, or unlisted workspace hints) is lost without recourse. Conversely, debugging phantom mutations becomes impossible if items cleared cannot be introspected.

**WHEN TO APPLY**:
State-store abstractions, database migrations, disk-based cache cleanups, CLI configurations, and memory cache managers where cleanup routines purge multiple distinct subsystems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};

pub struct StateCategory {
    pub name: &'static str,
    pub is_authoritative: bool, // True = requires user prompt before clearing
    pub inspect: fn(root: &Path) -> Result<CategoryReport, std::io::Error>,
    pub purge: fn(root: &Path) -> Result<ClearReport, std::io::Error>,
}

pub struct CategoryReport {
    pub entry_count: usize,
    pub bytes: u64,
}

pub struct ClearReport {
    pub cleared_count: usize,
}

/// CANONICAL REGISTRY: Both 'get' and 'clear' traverse the EXACT SAME table.
/// No category may be added to 'clear' without living in this slice.
pub const STATE_CATEGORIES: &[StateCategory] = &[
    StateCategory {
        name: "ci-status",
        is_authoritative: false,
        inspect: |p| inspect_dir(&p.join(".cache/ci")),
        purge: |p| remove_dir_entries(&p.join(".cache/ci")),
    },
    StateCategory {
        name: "switch-history",
        is_authoritative: false,
        inspect: |p| inspect_file(&p.join("history.json")),
        purge: |p| remove_file_path(&p.join("history.json")),
    },
    StateCategory {
        name: "branch-markers",
        is_authoritative: true,
        inspect: |p| inspect_markers(p),
        purge: |p| clear_markers(p),
    },
];

pub fn state_get_all(root: &Path) -> Vec<(&'static str, CategoryReport)> {
    STATE_CATEGORIES
        .iter()
        .map(|cat| (cat.name, (cat.inspect)(root).unwrap()))
        .collect()
}

pub fn state_clear_all(root: &Path, confirmed: bool) -> Result<(), String> {
    for cat in STATE_CATEGORIES {
        if cat.is_authoritative && !confirmed {
            return Err(format!("Action blocked: {} requires explicit confirmation", cat.name));
        }
    }
    for cat in STATE_CATEGORIES {
        (cat.purge)(root).map_err(|e| e.to_string())?;
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Ad-hoc clear functions with un-inspectable side effects
pub fn handle_clear_all(root: &Path) {
    clear_ci_status(root);
    clear_switch_history(root);
    // HIDDEN DESTRUCTION: Clears status explanations and trash sweeps
    // but handle_get_all() never reports them!
    std::fs::remove_dir_all(root.join(".git/wt/trash")).ok(); 
    std::fs::remove_file(root.join(".git/wt/explanations.json")).ok();
}
```

**VERIFICATION METHOD**:
Construct a state parity regression test iterating over all categories:
```rust
#[test]
fn test_state_get_clear_parity() {
    let temp_env = setup_dirty_state();
    let initial_get = state_get_all(&temp_env);
    
    // Verify that every single declared category found entries
    for (name, report) in &initial_get {
        assert!(report.entry_count > 0, "Category {name} was not populated");
    }
    
    state_clear_all(&temp_env, true).unwrap();
    let post_clear_get = state_get_all(&temp_env);
    
    // Everything must report 0
    for (name, report) in post_clear_get {
        assert_eq!(report.entry_count, 0, "Category {name} leaked state after clear!");
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:25:53.656Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150353656",
    "title": "Parity Invariant for Destructive State Engines",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "95b39733ab8c8c0632932ff8a967e07e5b6f2495bb422174b9510129f1a4c49b"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:25:53.656Z"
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
  "auth_token": "c8a3b263a13fc6bfc5c048941aac2dd26e0f185d7f2640a2edecf7c0e44de090"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
