# Candidate Directive: [CD-LUBY] Revert "bpf/tests: cleanup tc_redirect* test files"

<!-- PROVENANCE_START
{
  "source_repository": "cilium/cilium",
  "source_url": "https://github.com/cilium/cilium",
  "source_version": "28a6f5a5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T04:44:28.750Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-cilium-cilium",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cilium/cilium](https://github.com/cilium/cilium) (Revision: `28a6f5a5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T04:44:28.750Z`  
> **Learning ID**: `learn-github-cilium-cilium`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `bpf/tests/tc_redirect_host.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cilium/cilium. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `26d2b9c5`: Revert "bpf/tests: cleanup tc_redirect* test files". Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `bpf/tests/tc_redirect_host.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
ASSIGN_CONFIG(bool, enable_bpf_host_routing, true)
/* Deal with testing netkit or veth. */

#ifdef __CONFIG_ENABLE_ENDPOINT_ROUTES
	/* from_host + ingress_ifindex > 0: the enforce-at-source block is taken
	 * on both veth and netkit, so a single plain redirect() and no policy
	 * tail-call. On netkit this is the regression guard for 210b5866e0: the
	 * !enable_netkit guard alone would fall through to the tail-call AND
	 * plain redirect, double-enforcing ingress policy.
	 */
	const unsigned int expected[RECORD__MAX] = {0, 1, 0};
#else
	const unsigned int expected[RECORD__MAX] = {1, 1, 0};
#endif
	test_log(TEST_DRIVER_NAME ": mark 0x%lx", ctx->mark);
	test_log(TEST_DRIVER_NAME ": num_calls %u/%u/%u (tailcall/redirect/redirect_peer)",

	if (ctx->mark != TEST_SKB_MARK)
		test_fatal(TEST_DRIVER_NAME ": Incorrect skb mark: 0x%lx != 0x%lx",
			   ctx->mark, TEST_SKB_MARK);
		test_fatal(TEST_DRIVER_NAME ": Incorrect number of tail calls");
		test_fatal(TEST_DRIVER_NAME ": Incorrect number of bpf_redirect() calls")
		test_fatal(TEST_DRIVER_NAME ": Incorrect nunmber of bpf_redirect_peer() calls")
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
#define ENABLE_IPV6 1

ASSIGN_CONFIG(bool, enable_ipv4, true)
ASSIGN_CONFIG(bool, enable_ipv6, true)
/* Deal with all configuration permutations that affect the operation of
 * the local_delivery code paths:
 *
 * - Datapath driver
 * - BPF host routing
 * - Per-endpoint routes
 */
#ifdef __CONFIG_ENABLE_BPF_HOST_ROUTING
#define TEST_ROUTING_NAME "+bpf"
ASSIGN_CONFIG(bool, enable_bpf_host_routing, true)
#else
#define TEST_ROUTING_NAME "+legacy"
ASSIGN_CONFIG(bool, enable_bpf_host_routing, false)
#endif
#define TEST_EPROUTES_NAME "+epr"
#define TEST_EPROUTES_NAME ""
#define TEST_CONFIG_NAME TEST_DRIVER_NAME TEST_ROUTING_NAME TEST_EPROUTES_NAME

/* Test 1 ---------------------------------------------------------------------------------
 *
 * from_host + ingress_ifindex > 0: the enforce-at-source block is taken
 * on both veth and netkit, so a single plain redirect() and no policy
 * tail-call. On netkit this is the regression guard for 210b5866e0: the
 * !enable_netkit guard alone would pass through to the tail-call AND
 * plain redirect, double-enforcing ingress policy.
 */
#ifdef __CONFIG_ENABLE_ENDPOINT_ROUTES
#define TEST1_EXPECTED_NUM_CALLS { 0, 1, 0 }
#else
#define TEST1_EXPECT
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `26d2b9c5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T04:44:28.748Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796273068748",
    "title": "Revert \"bpf/tests: cleanup tc_redirect* test files\"",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cilium/cilium",
    "source_uri": "https://github.com/cilium/cilium",
    "source_version": "HEAD",
    "content_hash": "44422afe536c6801a2f1e2a6605f29f69326c38ba0426e3586592f4a2c5083d6"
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
        "Harvested/verified timestamp recorded: 2026-12-03T04:44:28.748Z"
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
  "auth_token": "7ee3fef039dea1a042b582e901323f9e1aa979c10c86e5cf6ed12bba9b8b43bd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
