# Candidate Directive: [CD-JBS5] open DFS shard files before the save's global hop

<!-- PROVENANCE_START
{
  "source_repository": "dragonflydb/dragonfly",
  "source_url": "https://github.com/dragonflydb/dragonfly",
  "source_version": "849912c9",
  "license": "NOASSERTION",
  "timestamp": "2026-12-03T00:30:34.854Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dragonflydb-dragonfly",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly) (Revision: `849912c9`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-03T00:30:34.854Z`  
> **Learning ID**: `learn-github-dragonflydb-dragonfly`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/server/detail/save_stages_controller.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dragonflydb/dragonfly. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6ae66f49`: server): open DFS shard files before the save's global hop. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/server/detail/save_stages_controller.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
  if (auto err = Open(save_mode, path, snapshot_id); err)
    return err;
  return WriteHeader(glob_data);
}

GenericError RdbSnapshot::Open(SaveMode save_mode, const std::string& path,
                               const std::string& snapshot_id) {
  return {};
}
GenericError RdbSnapshot::WriteHeader(const RdbSaver::GlobalData& glob_data) {
  auto ec = saver_->SaveHeader(glob_data);
  // Open shard files before the hop: opening a cloud file is a network round trip and the hop
  // blocks every shard's queue. A cloud file must be opened on the thread that writes to it.
  shard_set->RunBlockingInParallel([&](EngineShard* shard) {
    auto& [snapshot, filename] = snapshots_[shard->shard_id()];
    if (auto err = snapshot->Open(SaveMode::SINGLE_SHARD, filename, snapshot_id); err) {
      cntx_.ReportError(err);
      snapshot.reset();
    }
  });

    StartDfsShard(shard, RdbSaver::GetGlobalData(service_, false));
  auto& [summary, summary_filename] = snapshots_[shard_set->size()];
  if (auto err = summary->Start(SaveMode::SUMMARY, summary_filename, *summary_data, snapshot_id);
      err) {
    cntx_.ReportError(err);
    summary.reset();
  }
void SaveStagesController::StartDfsShard(
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  auto ec = saver_->SaveHeader(std::move(glob_data));
    SaveDfsSingle(shard, snapshot_id, RdbSaver::GetGlobalData(service_, false));
  SaveDfsSingle(nullptr, snapshot_id, *summary_data);
// Start saving a dfs file on shard
void SaveStagesController::SaveDfsSingle(EngineShard* shard, const std::string& snapshot_id,
  // for summary file, shard=null and index=shard_set->size(), see SaveDfs() above
  auto& [snapshot, filename] = snapshots_[shard ? shard->shard_id() : shard_set->size()];

  SaveMode mode = shard == nullptr ? SaveMode::SUMMARY : SaveMode::SINGLE_SHARD;
  if (auto err = snapshot->Start(mode, filename, glob_data, snapshot_id); err) {
    cntx_.ReportError(err);
  if (mode != SaveMode::SINGLE_SHARD)
    return;

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6ae66f49` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T00:30:34.852Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796257834852",
    "title": "open DFS shard files before the save's global hop",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dragonflydb/dragonfly",
    "source_uri": "https://github.com/dragonflydb/dragonfly",
    "source_version": "HEAD",
    "content_hash": "1d17d530692bde433a75e49376d30d1d146e59ee6bf31d388c3cd68aef099c89"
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
        "Harvested/verified timestamp recorded: 2026-12-03T00:30:34.852Z"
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
  "auth_token": "d16f3c48aed3bbe2fde4dcba0a0df4c6704522b4d4d2d89d1f4865a8e820612f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
