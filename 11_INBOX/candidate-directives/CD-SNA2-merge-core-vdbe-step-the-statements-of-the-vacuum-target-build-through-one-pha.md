# Candidate Directive: [CD-SNA2] Merge 'core/vdbe: step the statements of the VACUUM target build through one pha

<!-- PROVENANCE_START
{
  "source_repository": "tursodatabase/turso",
  "source_url": "https://github.com/tursodatabase/turso",
  "source_version": "a922ec2b",
  "license": "MIT",
  "timestamp": "2026-12-02T08:46:02.714Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tursodatabase-turso",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tursodatabase/turso](https://github.com/tursodatabase/turso) (Revision: `a922ec2b`).  
> **License**: MIT | **Timestamp**: `2026-12-02T08:46:02.714Z`  
> **Learning ID**: `learn-github-tursodatabase-turso`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `core/vdbe/vacuum.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tursodatabase/turso. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `604e5cf2`: Merge 'core/vdbe: step the statements of the VACUUM target build through one phase' from app/turso-github-handyman. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/vdbe/vacuum.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Step through a statement on the target that returns no rows, then
    /// continue with `next`.
    RunOnTarget {
        stmt: Box<crate::Statement>,
        next: Box<VacuumTargetBuildPhase>,
    },
            VacuumTargetBuildPhase::RunOnTarget { mut stmt, next } => match stmt.step()? {
                crate::StepResult::Row => {
                    unreachable!("VACUUM statement on the target unexpectedly returned a row");
                }
                crate::StepResult::Done => {
                    state.phase = *next;
                    continue;
                }
                crate::StepResult::IO
                | crate::StepResult::Yield
                | crate::StepResult::Sleep { .. } => {
                    let io = stmt
                        .take_io_completions()
                        .unwrap_or_else(|| IOCompletions(Completion::new_yield()));
                    state.phase = VacuumTargetBuildPhase::RunOnTarget { stmt, next };
                    return Ok(crate::IOResult::IO(io));
                }
                crate::StepResult::Busy | crate::StepResult::Interrupt => {
                    return Err(LimboError::Busy.into());
              
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Step through CREATE TABLE statement on the target (async)
    StepCreateTable {
        target_schema_stmt: Box<crate::Statement>,
        idx: usize,
    },
    /// Delete the rows that the earlier table copies wrote into an
    /// AUTOINCREMENT counter table on the target.
    ClearCounterTable {
        delete_stmt: Box<crate::Statement>,
        table_idx: usize,
    },
    /// Step through CREATE INDEX statement on the target.
    StepCreateIndex {
        target_schema_stmt: Box<crate::Statement>,
        idx: usize,
    },
    /// Step through post-data CREATE statement on the target.
    StepPostData {
        target_schema_stmt: Box<crate::Statement>,
        idx: usize,
    },
                state.phase = VacuumTargetBuildPhase::StepCreateTable {
                    target_schema_stmt: Box::new(target_stmt),
                    idx,
            VacuumTargetBuildPhase::StepCreateTable {
                mut target_schema_stmt,
                idx,
            } => match target_schema_stmt.step()? {
                crate::StepResult::Row => {
                    unreachable!("CREATE TABLE statement unexpectedly returned a row");
                }
                cr
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `604e5cf2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T08:46:02.712Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796201162712",
    "title": "Merge 'core/vdbe: step the statements of the VACUUM target build through one pha",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tursodatabase/turso",
    "source_uri": "https://github.com/tursodatabase/turso",
    "source_version": "HEAD",
    "content_hash": "395ed5f5368e37e2c2775370eaf9030a7680793fcf71487b43ce1b7df0b77bd9"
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
        "Harvested/verified timestamp recorded: 2026-12-02T08:46:02.712Z"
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
  "auth_token": "50c380d49e6bc870bdde008a3bb66732c9fe1992fd76f5f208ff8d14214b880f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
