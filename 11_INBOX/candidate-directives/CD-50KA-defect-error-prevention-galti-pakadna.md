# Candidate Directive: [CD-50KA] Defect & Error Prevention ("Galti Pakadna")

<!-- PROVENANCE_START
{
  "source_repository": "crate/crate",
  "source_url": "https://github.com/crate/crate",
  "source_version": "d3dc826a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T09:58:06.106Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crate-crate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate/crate](https://github.com/crate/crate) (Revision: `d3dc826a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T09:58:06.106Z`  
> **Learning ID**: `learn-github-crate-crate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (VAGUE_APPLICABILITY_SCOPE: Lacks explicit applicability conditions (WHEN TO APPLY); WHY: Missing technical rationale and root-cause justification; WHEN TO APPLY: Missing explicit triggering conditions)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
- **Asymmetric Symbol Dispatch**:
  As seen in `OrderByWithAggregationValidator`, having distinct visit methods for `Reference` and `ScopedSymbol` introduces severe defect surfaces.
  - **Rule**: If two classes share identical semantic roles in relational projection matching, their validation MUST be delegated to a shared private static method (`validateColumn(Symbol, ValidatorContext)`), eliminating code drift between the two code paths.
- **Off-By-One in Pagination Without Limit**:
  Release note: `"Fixed an issue that caused queries with an OFFSET but without LIMIT to ignore the OFFSET or to miss rows if executed on multiple nodes."`
  - In distributed fetch operations, sending an `OFFSET` without a `LIMIT` to leaf shards requires the shards to emit all rows starting from index `OFFSET`. If the collector translates a missing `LIMIT` to `Integer.MAX_VALUE`, calculating `OFFSET + LIMIT` causes an integer overflow (`2147483647 + offset < 0`), leading the query planner to set a fetch size of `0` or negative, dropping rows silently.
  - **Fix**: Saturating arithmetic via `Math.min(Integer.MAX_VALUE, (long) offset + limit)` or checking for `LIMIT == NO_LIMIT` before adding offset.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:58:06.105Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (VAGUE_APPLICABILITY_SCOPE: Lacks explicit applicability conditions (WHEN TO APPLY); WHY: Missing technical rationale and root-cause justification; WHEN TO APPLY: Missing explicit triggering conditions)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.59,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 59%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=WARN, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798711086105",
    "title": "Defect & Error Prevention (\"Galti Pakadna\")",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate/crate",
    "source_uri": "https://github.com/crate/crate",
    "source_version": "HEAD",
    "content_hash": "bee7c34e93982856aec3a121b1a4d8b980967a0645c7ee4f23ccd25b61285a5e"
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
      "score": 0.7,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [
        "VAGUE_APPLICABILITY_SCOPE: Lacks explicit applicability conditions (WHEN TO APPLY)"
      ],
      "details": [
        "Free of local workstation path artifacts"
      ]
    },
    "completeness": {
      "status": "WARN",
      "score": 0.4,
      "has_rule": true,
      "has_why": false,
      "has_when": false,
      "missing_fields": [
        "WHY: Missing technical rationale and root-cause justification",
        "WHEN TO APPLY: Missing explicit triggering conditions"
      ],
      "details": [
        "Preserves normative RULE declaration"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-31T09:58:06.105Z"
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
    "WHY: Missing technical rationale and root-cause justification",
    "WHEN TO APPLY: Missing explicit triggering conditions",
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
  "auth_token": "22de207ca1d38c807b95b085db86e6435079a82e08dcadab2908e4d6e5f3f595"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
