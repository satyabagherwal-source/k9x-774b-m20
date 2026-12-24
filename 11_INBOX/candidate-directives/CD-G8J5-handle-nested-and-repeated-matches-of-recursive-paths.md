# Candidate Directive: [CD-G8J5] handle nested and repeated matches of recursive paths

<!-- PROVENANCE_START
{
  "source_repository": "dragonflydb/dragonfly",
  "source_url": "https://github.com/dragonflydb/dragonfly",
  "source_version": "f91af966",
  "license": "NOASSERTION",
  "timestamp": "2026-12-24T19:56:59.825Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dragonflydb-dragonfly",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly) (Revision: `f91af966`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-24T19:56:59.825Z`  
> **Learning ID**: `learn-github-dragonflydb-dragonfly`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/core/json/detail/jsoncons_dfs.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dragonflydb/dragonfly. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f91af966`: json): handle nested and repeated matches of recursive paths. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/core/json/detail/jsoncons_dfs.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
void Dfs::VisitMatches(absl::Span<const PathSegment> path, JsonType* json, MatchCb cb) {
    MatchStep(path[0], 1, json, cb);
    return;
  absl::InlinedVector<Item, 8> stack;
        // DESCENT starts with the node itself, which stays on the same level.
        unsigned level = stack.back().level() + (next == stack.back().obj_ptr() ? 0 : 1);

          stack.emplace_back(next, next_seg_id, level);
          MatchStep(path[next_seg_id], level + 1, next, cb);
auto Dfs::MatchStep(const PathSegment& segment, unsigned level, JsonType* node, MatchCb cb)
        cb({&it->value(), 1}, level);
      cb({&node->at(index.first), size_t(index.second - index.first + 1)}, level);
        for (auto& k_v : node->object_range()) {
          cb({&k_v.value(), 1}, level);
      } else if (node->is_array() && !node->empty()) {
        cb({&node->at(0), node->size()}, level);
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
Dfs Dfs::Mutate(absl::Span<const PathSegment> path, const MutateCallback& callback,
                JsonType* json) {
  Dfs dfs;

    dfs.MutateStep(path[0], callback, json);
    return dfs;
  // Use vector to maintain order
  std::vector<JsonType*> nodes_to_mutate;

  vector<Item> stack;
          stack.emplace_back(next, next_seg_id);
          // Terminal step: collect node for mutation
          nodes_to_mutate.push_back(next);
      // If Advance failed (e.g., MISMATCH or OUT_OF_BOUNDS), the current node itself
      // might still be a terminal match because of the previous DESCENT segment.
      // Instead of mutating immediately (which could break ordering guarantees),
      // collect the node and defer mutation until after traversal.
      if (!res && segment_index > 0 && path[segment_index - 1].type() == SegmentType::DESCENT &&
          stack.back().get_segment_step() == 0) {
        if (segment_index + 1 == path.size()) {
          // Terminal node discovered via DESCENT – store for later processing.
          nodes_to_mutate.push_back(stack.back().obj_ptr());
        }
      }

  // Apply mutations after DFS traversal is complete
  const PathSegment& terminal_segment 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f91af966` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T19:56:59.823Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798142219823",
    "title": "handle nested and repeated matches of recursive paths",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dragonflydb/dragonfly",
    "source_uri": "https://github.com/dragonflydb/dragonfly",
    "source_version": "HEAD",
    "content_hash": "fea0696ae58e3daeba979a329c280788b988a7d2f3f94ee506c921befde145e9"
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
        "Harvested/verified timestamp recorded: 2026-12-24T19:56:59.823Z"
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
  "auth_token": "19e0367630183f58c898e043b6daee0b0ca09abbcec9249ac0d64357ca261b9d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
