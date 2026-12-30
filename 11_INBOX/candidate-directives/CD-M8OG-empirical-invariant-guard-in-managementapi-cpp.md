# Candidate Directive: [CD-M8OG] Empirical Invariant Guard in ManagementAPI.cpp

<!-- PROVENANCE_START
{
  "source_repository": "apple/foundationdb",
  "source_url": "https://github.com/apple/foundationdb",
  "source_version": "189ad2c8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T11:47:48.208Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apple-foundationdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apple/foundationdb](https://github.com/apple/foundationdb) (Revision: `189ad2c8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T11:47:48.208Z`  
> **Learning ID**: `learn-github-apple-foundationdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `fdbclient/ManagementAPI.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apple/foundationdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `189ad2c8`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `fdbclient/ManagementAPI.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <set>
namespace {
// Reserve a slot for the job being archived, even when it reuses an ID. History is
// keyed by ID, so the oldest jobs may be on any page.
class BulkLoadHistoryRetention {
public:
	BulkLoadHistoryRetention(UID newId, int limit) : newId(newId), limit(limit) { ASSERT(limit > 0); }

	void consider(UID id, double submitTime) {
		if (id == newId) {
			return;
		}
		recent.emplace(submitTime, id);
		if (recent.size() == limit) {
			overfull = evicted.present();
			evicted = recent.begin()->second;
			recent.erase(recent.begin());
		}
	}

	std::vector<KeyRange> evictions() const {
		if (!evicted.present()) {
			return {};
		}
		if (!overfull) {
			return { singleKeyRange(bulkLoadJobHistoryKeyFor(evicted.get())) };
		}

		// Older versions could grow the history without bound. Clear the gaps between
		// retained keys so the number of mutations is bounded by the configured limit.
		std::set<Key> keep;
		for (const auto& [time, id] : recent) {
			keep.insert(bulkLoadJobHistoryKeyFor(id));
		}
		std::vector<KeyRange> ranges;
		Key begin = bulkLoadJobHistoryKeys.begin;
		for (const auto& key : keep) {
			ranges.emplace_back(KeyRangeRef(begin, key));
			begin = keyAf
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// This is the only place to update job history map. So, we check the number of job history entries here is sufficient
// to maintain that the number of jobs in the history is no more than BULKLOAD_JOB_HISTORY_COUNT_MAX.
	Key newJobKey = bulkLoadJobHistoryKeyFor(jobState.getJobId());
	RangeResult jobHistoryResult;
	Optional<BulkLoadJobState> oldestJobState; // Set to remove when the job history is full.
	Key beginKey = bulkLoadJobHistoryKeys.begin;
	Key endKey = bulkLoadJobHistoryKeys.end;
		jobHistoryResult.clear();
		jobHistoryResult =
		    co_await tr->getRange(KeyRangeRef(beginKey, endKey), CLIENT_KNOBS->BULKLOAD_JOB_HISTORY_COUNT_MAX * 2);
		// Set limit twice the max count to check the number of jobs in the history is no more than the max
		// count.
		for (int i = 0; i < jobHistoryResult.size(); i++) {
			ASSERT_WE_THINK(!jobHistoryResult[i].value.empty());
			if (jobHistoryResult[i].value.empty()) {
			BulkLoadJobState jobStateInHistory = decodeBulkLoadJobState(jobHistoryResult[i].value);
			ASSERT_WE_THINK(jobStateInHistory.isValid());
			if (!jobStateInHistory.isValid()) {
				    .detail("JobState", jobStateInHistory.toString());
			if (jobStateInHistory.getJobId() == j
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `189ad2c8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T11:47:48.206Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798631268206",
    "title": "Empirical Invariant Guard in ManagementAPI.cpp",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apple/foundationdb",
    "source_uri": "https://github.com/apple/foundationdb",
    "source_version": "HEAD",
    "content_hash": "6dfa54accc8e217ddf34b43fbbf4d744cd4cc93b723ae890f56145a13a876ac1"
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
        "Harvested/verified timestamp recorded: 2026-12-30T11:47:48.206Z"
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
  "auth_token": "a30ba74e9e5ed9cdc010fa31059ee968159e5a57b47d61ad7ce0d5a8f7e20bac"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
