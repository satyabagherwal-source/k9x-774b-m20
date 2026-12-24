# Candidate Directive: [CD-B05K] Restart RYWDisable regression scenario on transient errors

<!-- PROVENANCE_START
{
  "source_repository": "apple/foundationdb",
  "source_url": "https://github.com/apple/foundationdb",
  "source_version": "68018f47",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T13:49:00.680Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apple-foundationdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apple/foundationdb](https://github.com/apple/foundationdb) (Revision: `68018f47`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T13:49:00.680Z`  
> **Learning ID**: `learn-github-apple-foundationdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `fdbserver/workloads/RYWDisable.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apple/foundationdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `307f42a0`: Restart RYWDisable regression scenario on transient errors. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `fdbserver/workloads/RYWDisable.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
		// Every attempt needs a clean user keyspace, so any error other than the conflict under test makes the
		// attempt inconclusive. Restart the whole scenario with fresh transactions instead; this also covers the
		// reader failing with transaction_too_old or commit_unknown_result.
		while (true) {
			try {
				{
					while (true) {
						Error err;
						try {
							clearTr.clear(normalKeys);
							co_await clearTr.commit();
							break;
						} catch (Error& e) {
							err = e;
						}
						co_await clearTr.onError(err);
					ReadYourWritesTransaction reader(cx);
					reader.setOption(FDBTransactionOptions::READ_YOUR_WRITES_DISABLE);
					Key key = co_await reader.getKey(firstGreaterOrEqual(""_sr));
					ASSERT(key == normalKeys.end);
					reader.set("rywdisable/test-key"_sr, ""_sr);

					ReadYourWritesTransaction systemWriter(cx);
					while (true) {
						Error err;
						try {
							// ACCESS_SYSTEM_KEYS is not a persistent option, so onError drops it.
							systemWriter.setOption(FDBTransactionOptions::ACCESS_SYSTEM_KEYS);
							systemWriter.set("\xff\x02/rywdisable-test"_sr, ""_sr);
							co_await systemWriter.commit();
							break;
						} catch (Error& e) {
		
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
		{
			// Restart the scenario if the reader's commit outcome is unknown, since every attempt needs a clean user
			// keyspace. A definite conflict means the regression is back, so it is not retried.
			while (true) {
				while (true) {
					Error err;
					try {
						clearTr.clear(normalKeys);
						co_await clearTr.commit();
						break;
					} catch (Error& e) {
						err = e;
					co_await clearTr.onError(err);
				}

				ReadYourWritesTransaction reader(cx);
				reader.setOption(FDBTransactionOptions::READ_YOUR_WRITES_DISABLE);
				Key key = co_await reader.getKey(firstGreaterOrEqual(""_sr));
				ASSERT(key == normalKeys.end);
				reader.set("rywdisable/test-key"_sr, ""_sr);
				ReadYourWritesTransaction systemWriter(cx);
				while (true) {
					Error err;
					try {
						// ACCESS_SYSTEM_KEYS is not a persistent option, so onError drops it.
						systemWriter.setOption(FDBTransactionOptions::ACCESS_SYSTEM_KEYS);
						systemWriter.set("\xff\x02/rywdisable-test"_sr, ""_sr);
						co_await systemWriter.commit();
						break;
					} catch (Error& e) {
						err = e;
					co_await systemWriter.onError(err);
				}
				try {
					break;
				} catch (Error& e) {
					if (e.code()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `307f42a0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T13:49:00.678Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798120140678",
    "title": "Restart RYWDisable regression scenario on transient errors",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apple/foundationdb",
    "source_uri": "https://github.com/apple/foundationdb",
    "source_version": "HEAD",
    "content_hash": "7b29fa902a9860521003cdf2912aba8dbfb1a438ad6afe7c02025768b1e3487c"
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
        "Harvested/verified timestamp recorded: 2026-12-24T13:49:00.678Z"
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
  "auth_token": "23cd077eb1fe90e038c7b71037c57773d71b25f28c815932ef495f65c19e21c6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
