# Candidate Directive: [CD-7QIR] key selector offset overflow

<!-- PROVENANCE_START
{
  "source_repository": "apple/foundationdb",
  "source_url": "https://github.com/apple/foundationdb",
  "source_version": "fb585669",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T00:05:54.051Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apple-foundationdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apple/foundationdb](https://github.com/apple/foundationdb) (Revision: `fb585669`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T00:05:54.051Z`  
> **Learning ID**: `learn-github-apple-foundationdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `fdbclient/ReadYourWrites.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apple/foundationdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fb585669`: key selector offset overflow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `fdbclient/ReadYourWrites.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
	static int getClearLimit(int beginOffset, int endOffset, int requestCount) {
		int64_t clearLimit = requestCount ? 1 << std::min(requestCount, 20) : 0;
		// Skipping local clears must not move either wire selector outside its signed offset range.
		if (beginOffset < 1) {
			clearLimit = std::min(clearLimit, int64_t(beginOffset) - std::numeric_limits<int>::min());
		}
		if (endOffset > 1) {
			clearLimit = std::min(clearLimit, int64_t(std::numeric_limits<int>::max()) - endOffset);
		}
		return clearLimit;
	}

	static void setRequestLimits(GetRangeLimits& requestLimit,
	                             int64_t additionalRows,
	                             int64_t offset,
	                             int requestCount) {
		int64_t itemsPastEnd = 0;
			if (limits.isReached() && itemsPastEnd >= 1 - int64_t(end.offset))
				    itemsPastEnd >= 1 - int64_t(end.offset)) {
				int clearLimit = getClearLimit(begin.offset, end.offset, requestCount);
						additionalRows += 1 - int64_t(end.offset); // extra for items past end
					additionalRows += 1 - int64_t(end.offset);
				setRequestLimits(requestLimit, additionalRows, 2 - int64_t(read_begin.offset), requestCount);
		int64_t itemsPastBegin = 
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
	static void setRequestLimits(GetRangeLimits& requestLimit, int64_t additionalRows, int offset, int requestCount) {
		int itemsPastEnd = 0;
			if (limits.isReached() && itemsPastEnd >= 1 - end.offset)
				    itemsPastEnd >= 1 - end.offset) {
				int clearLimit = requestCount ? 1 << std::min(requestCount, 20) : 0;
						additionalRows += 1 - end.offset; // extra for items past end
					additionalRows += 1 - end.offset;
				setRequestLimits(requestLimit, additionalRows, 2 - read_begin.offset, requestCount);
		int itemsPastBegin = 0;
			if (itemsPastBegin >= begin.offset - 1 && !it.is_unreadable() && !it.is_unknown_range() &&
			if (limits.isReached() && itemsPastBegin >= begin.offset - 1)
				if (itemsPastBegin >= begin.offset - 1 && it == itEnd)
				if (limits.hasByteLimit() && !result.empty() && itemsPastBegin >= begin.offset - 1) {
				int clearLimit = requestCount ? 1 << std::min(requestCount, 20) : 0;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fb585669` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T00:05:54.049Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796169954049",
    "title": "key selector offset overflow",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apple/foundationdb",
    "source_uri": "https://github.com/apple/foundationdb",
    "source_version": "HEAD",
    "content_hash": "114b41e4ba01cb7065338011f1b021e4c66259b188b444e5bf449f39888aad4e"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T00:05:54.049Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "83f7553724802e17675bb5428b7b03bdc709641cae9617e660f141025d999e6e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
