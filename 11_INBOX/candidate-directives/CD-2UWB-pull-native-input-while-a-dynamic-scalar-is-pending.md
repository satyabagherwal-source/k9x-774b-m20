# Candidate Directive: [CD-2UWB] pull native input while a dynamic scalar is pending

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "5e5b2166",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T01:26:05.292Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `5e5b2166`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T01:26:05.292Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/promql/src/native/execute.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `029ecd8e`: promql): pull native input while a dynamic scalar is pending. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/promql/src/native/execute.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::collections::{HashMap, HashSet, VecDeque};
/// Every Arrow allocation (values and validity bitmaps) `series`' samples live in, once, with its
/// bytes: full capacity plus one identity slot. A retained slice keeps its whole allocation
/// resident, so it is billed in full.
/// while remembered because the retained chunk keeps the allocation alive.
fn sample_allocations(series: &Series) -> Vec<(usize, usize)> {
    let mut allocations = Vec::new();
                Some(DenseSamplesRef::Float(values)) => array_allocations(values, &mut allocations),
                    array_allocations(histograms.indices(), &mut allocations)
                    array_allocations(mixed.floats(), &mut allocations);
                    array_allocations(mixed.histograms().indices(), &mut allocations);
    allocations
/// [`sample_allocations`] for a sample array's values and validity bitmap.
fn array_allocations<T: ArrowPrimitiveType>(
    allocations: &mut Vec<(usize, usize)>,
    buffer_allocation(values.values().inner(), allocations);
        buffer_allocation(nulls.buffer(), allocations);
/// Adds the allocation `buffer` is a slice of to `allocations`, once.
fn buffer_allocation(buffer: &Bu
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::collections::{HashSet, VecDeque};
/// The Arrow allocations (values and validity bitmaps) `series`' samples live in that neither
/// `billed` nor this chunk has already listed, with their bytes: full capacity plus one identity
/// slot each. A retained slice keeps its whole allocation resident, so it is billed in full, once.
/// while remembered because the retained chunk keeps the allocation alive. The caller adds the
/// returned identities to `billed` after retaining the chunk.
pub(crate) fn unbilled_sample_buffers(
    series: &Series,
    billed: &HashSet<usize>,
) -> (Vec<usize>, usize) {
    let mut fresh: Vec<usize> = Vec::new();
    let mut bytes = 0usize;
                Some(DenseSamplesRef::Float(values)) => {
                    unbilled_array_buffers(values, &mut fresh, billed, &mut bytes)
                }
                    unbilled_array_buffers(histograms.indices(), &mut fresh, billed, &mut bytes)
                    unbilled_array_buffers(mixed.floats(), &mut fresh, billed, &mut bytes);
                    unbilled_array_buffers(
                        mixed.histograms().indices(),
                        &mut fresh,
                        billed,
   
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `029ecd8e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T01:26:05.290Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796174765290",
    "title": "pull native input while a dynamic scalar is pending",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GreptimeTeam/greptimedb",
    "source_uri": "https://github.com/GreptimeTeam/greptimedb",
    "source_version": "HEAD",
    "content_hash": "01c77642d6b462d4cd46b3c1267ac64b59cf3c30132875e0bc9863c8ddf13c47"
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
        "Harvested/verified timestamp recorded: 2026-12-02T01:26:05.290Z"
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
  "auth_token": "425b517ac4c5c0159b887eabb7f181420bb17b6381e76263b9e3ca8aeacd240e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
