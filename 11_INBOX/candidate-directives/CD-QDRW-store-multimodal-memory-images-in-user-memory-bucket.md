# Candidate Directive: [CD-QDRW] store multimodal memory images in user memory bucket

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "f0b6cdcd",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-24T21:56:51.644Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `f0b6cdcd`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-24T21:56:51.644Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-24T21:56:51.642Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798149411642",
    "title": "store multimodal memory images in user memory bucket",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine/OpenViking",
    "source_uri": "https://github.com/volcengine/OpenViking",
    "source_version": "HEAD",
    "content_hash": "dac9cf53f4bdc37a6e090f0d0a470e9172737476e70491804f02e0458f9f4daf"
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
        "Harvested/verified timestamp recorded: 2026-12-24T21:56:51.642Z"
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
  "auth_token": "c1a0cc896f16e06f2a0af86b7e8531acc34fc1b1c56e74e54e3be0e30935aace"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
