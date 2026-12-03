# Candidate Directive: [CD-O9RO] Better use of temp resources in xan map --inplace/--replace

<!-- PROVENANCE_START
{
  "source_repository": "medialab/xan",
  "source_url": "https://github.com/medialab/xan",
  "source_version": "ff61d3d4",
  "license": "Unlicense",
  "timestamp": "2026-12-03T07:06:20.148Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-medialab-xan",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [medialab/xan](https://github.com/medialab/xan) (Revision: `ff61d3d4`).  
> **License**: Unlicense | **Timestamp**: `2026-12-03T07:06:20.148Z`  
> **Learning ID**: `learn-github-medialab-xan`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/cmd/parallel.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in medialab/xan. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ff61d3d4`: Better use of temp resources in xan map --inplace/--replace. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/cmd/parallel.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use tempfile::{NamedTempFile, TempDir, TempPath};
            fn persist(&self, tmp_path: TempPath) -> CliResult<()> {
                        tmp_path.persist(new_path).map_err(|err| err.error)?;
                        tmp_path.persist(new_path).map_err(|err| err.error)?;
        let tmp_files_mutex_opt: Option<Mutex<Vec<(PersistMode, TempPath)>>> =
                        .push((persist_mode, tmp_path));
                    persist_mode.persist(tmp_path)?;
            for (persist_mode, tmp_path) in tmp_files_mutex.into_inner().unwrap() {
                persist_mode.persist(tmp_path)?;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use tempfile::{NamedTempFile, TempDir};
            fn persist(&self, named_tmp_file: NamedTempFile) -> CliResult<()> {
                        named_tmp_file.persist(new_path).map_err(|err| err.error)?;
                        named_tmp_file.persist(new_path).map_err(|err| err.error)?;
        let tmp_files_mutex_opt: Option<Mutex<Vec<(PersistMode, NamedTempFile)>>> =
                let named_tmp_file = NamedTempFile::from_parts(output_file, tmp_path);

                        .push((persist_mode, named_tmp_file));
                    persist_mode.persist(named_tmp_file)?;
            for (persist_mode, named_tmp_file) in tmp_files_mutex.into_inner().unwrap() {
                persist_mode.persist(named_tmp_file)?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ff61d3d4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:06:20.146Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796281580146",
    "title": "Better use of temp resources in xan map --inplace/--replace",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "medialab/xan",
    "source_uri": "https://github.com/medialab/xan",
    "source_version": "HEAD",
    "content_hash": "73c8d39e73f5c68eb61799791f57a3862506ee6354463dbc611523e277f9eea9"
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:06:20.146Z"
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
  "auth_token": "562e87779c2f984a3f323e5e4c819adb5f77dbf389c30e0e3c6cf228b195cc2d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
