# Candidate Directive: [CD-102V] bpf: nat: reduce IPv4 SNAT stack usage with auxvars

<!-- PROVENANCE_START
{
  "source_repository": "cilium-cilium-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T14:46:12.200Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cilium-cilium-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cilium-cilium-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T14:46:12.200Z`  
> **Learning ID**: `LEARN-EVO-cilium-cilium-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `bpf/lib/nat.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cilium/cilium. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8cc4bd4f`: bpf: nat: reduce IPv4 SNAT stack usage with auxvars. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `bpf/lib/nat.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
DEFINE_AUX(struct ipv4_nat_entry, snat_v4_nhm_nat_entry);
DEFINE_AUX(struct ipv4_ct_tuple, snat_v4_nhm_tuple);

		struct ipv4_ct_tuple *tuple_snat = AUX_REUSE(snat_v4_nhm_tuple);
		memcpy(tuple_snat, tuple, sizeof(*tuple_snat));
		ipv4_ct_tuple_swap_addrs(tuple_snat);
		ret = ct_lazy_lookup4(get_ct_map4(tuple_snat), tuple_snat, ctx,
			ret = ct_create4(get_ct_map4(tuple_snat), NULL,
					 tuple_snat, ctx, CT_EGRESS,
		struct ipv4_ct_tuple *rtuple = AUX(snat_v4_nhm_tuple);
		set_v4_rtuple(tuple, *state, rtuple);
			struct ipv4_nat_entry *rstate = AUX(snat_v4_nhm_nat_entry);
			lookup_result = __snat_lookup(map, rtuple);
				rstate->to_daddr = tuple->saddr;
				rstate->to_dport = tuple->sport;
				rstate->common.needs_ct = needs_ct;
				rstate->common.created = bpf_mono_now();
				ret = __snat_create(map, rtuple, rstate, false);
		*state = __snat_lookup(map, rtuple);
			__snat_delete(map, rtuple);
	*state = AUX_REUSE(snat_v4_nhm_nat_entry);
	return snat_v4_new_mapping(ctx, map, tuple, *state, target, needs_ct, ext_err);
		ret = snat_v4_nat_handle_mapping(ctx, tuple, fraginfo, &state,
		struct ipv6_ct_tuple *tuple_snat = AUX_REUSE(snat_v6_nhm_tuple);
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			   struct ipv4_nat_entry *tmp,
		struct ipv4_ct_tuple tuple_snat;
		memcpy(&tuple_snat, tuple, sizeof(tuple_snat));
		ipv4_ct_tuple_swap_addrs(&tuple_snat);
		ret = ct_lazy_lookup4(get_ct_map4(&tuple_snat), &tuple_snat, ctx,
			ret = ct_create4(get_ct_map4(&tuple_snat), NULL,
					 &tuple_snat, ctx, CT_EGRESS,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T14:46:12.390Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797864372390",
    "title": "bpf: nat: reduce IPv4 SNAT stack usage with auxvars",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cilium-cilium-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "67dc87db13d94568ffef2b617789931ecab8eef993262e3386c8533e65ec1e05"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-21T14:46:12.390Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "411135935f42a5a46c90631e41a33971dfd2fed100c3cfd1e5bb440634658258"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
