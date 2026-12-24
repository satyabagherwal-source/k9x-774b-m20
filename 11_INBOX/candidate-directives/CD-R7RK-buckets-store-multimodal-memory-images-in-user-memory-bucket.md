# Candidate Directive: [CD-R7RK] buckets): store multimodal memory images in user memory bucket

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T21:57:30.295Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T21:57:30.295Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/en/reference/api/system-and-ops.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in volcengine/OpenViking. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `887bc79b`: buckets): store multimodal memory images in user memory bucket. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/en/reference/api/system-and-ops.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
Creates a durable single-run `directory_expire` task for the authenticated caller. The task targets only the caller's own directory and accepts no target account or user parameter. Outside dev mode, ROOT API keys and trusted-mode requests without a tenant identity are rejected. `events` covers the caller's own and own peers' event-memory calendar directories (`YYYY/MM/DD`); only whole day directories strictly earlier than the cutoff date are deleted, while the cutoff day is retained. `sessions` covers whole caller-owned session directories, including archives, on a best-effort basis without an outer session tree lock. `temp` covers the caller's `viking://buckets/temp/{user_id}` day buckets; expired whole-day directories are removed, while days still referenced by active OVPack tasks are retained. The default temp TTL is 2 days; `older_than` remains at least 1 day. A successful shared temp upload also triggers the `temp` scope at most once per user per UTC day via a marker under the user temp directory; the marker prevents repeated scans within the day. `memory_bucket` covers the caller's `viking://buckets/user/{user_id}/memory` day buckets (multimodal memory images); only whole-day
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
Creates a durable single-run `directory_expire` task for the authenticated caller. The task targets only the caller's own directory and accepts no target account or user parameter. Outside dev mode, ROOT API keys and trusted-mode requests without a tenant identity are rejected. `events` covers the caller's own and own peers' event-memory calendar directories (`YYYY/MM/DD`); only whole day directories strictly earlier than the cutoff date are deleted, while the cutoff day is retained. `sessions` covers whole caller-owned session directories, including archives, on a best-effort basis without an outer session tree lock. `temp` covers the caller's `viking://buckets/temp/{user_id}` day buckets; expired whole-day directories are removed, while days still referenced by active OVPack tasks are retained. The default temp TTL is 2 days; `older_than` remains at least 1 day. A successful shared temp upload also triggers the `temp` scope at most once per user per UTC day via a marker under the user temp directory; the marker prevents repeated scans within the day. `all` expands to the implemented scopes.
| `scope` | string | No | `all` | Scope to clean: `events`, `sessions`, `temp`, or `all` |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `887bc79b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T21:57:30.509Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798149450508",
    "title": "buckets): store multimodal memory images in user memory bucket",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine-openviking-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a0fc84a8c6cd9c1e94421f3eba685fcd54c2560c4ab916612c9964699e511a81"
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
        "Harvested/verified timestamp recorded: 2026-12-24T21:57:30.509Z"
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
  "auth_token": "433d96da3f1cd1d242721aeed0a568e3fee0da8ca7227e050e58b0137857fa8e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
