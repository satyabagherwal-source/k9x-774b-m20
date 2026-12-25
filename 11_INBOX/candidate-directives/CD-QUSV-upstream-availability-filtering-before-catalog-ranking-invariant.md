# Candidate Directive: [CD-QUSV] Upstream Availability Filtering Before Catalog Ranking Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T23:36:52.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T23:36:52.406Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When ranking heterogeneous capability items (e.g., LLM model releases, routing gateways, fallback endpoints), dynamic availability, credential eligibility, and geographic boundaries MUST be filtered *before* executing ordering heuristics or quality ranking. Sibling ranking algorithms MUST NOT operate on the raw catalog if unavailable entities can shadow lower-ranked eligible items.

**WHY**:
If catalog ranking runs across an unfiltered set, a higher-version model that is offline, decommissioned, or geographically restricted (e.g., Bedrock cross-region inference profiles) will win the ranking evaluation. Subsequent validation will reject this top candidate, causing failovers to abort or fall back to an arbitrary default (often the oldest legacy entry), skipping newer valid available releases.

**WHEN TO APPLY**:
Model routing engines, multi-cloud API dispatchers, connection-pool failover electors, and dynamic feature flag resolutions.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashSet;

#[derive(Clone, Debug)]
pub struct ModelCatalogEntry {
    pub id: String,
    pub created_at: Option<u64>,
    pub quality_tier: u32,
}

pub fn select_preferred_available_model<'a>(
    catalog: &'a [ModelCatalogEntry],
    available_candidate_ids: Option<&HashSet<&str>>,
    anchor_prefix: &str,
) -> Option<&'a ModelCatalogEntry> {
    // INVARIANT: Intersect and retain ONLY eligible routes before ranking
    let eligible = catalog.iter().filter(|entry| {
        let id = entry.id.trim();
        if id.is_empty() {
            return false;
        }
        match available_candidate_ids {
            Some(candidates) => candidates.contains(id),
            None => true,
        }
    });

    // Rank strictly over the eligible set: highest tier, newest release, stable tie-break
    eligible.max_by(|a, b| {
        a.quality_tier
            .cmp(&b.quality_tier)
            .then_with(|| a.created_at.cmp(&b.created_at))
            .then_with(|| {
                // Version-aware numeric sibling fallback if dates are tied/missing
                extract_numeric_version(&a.id, anchor_prefix)
                    .cmp(&extract_numeric_version(&b.id, anchor_prefix))
            })
    })
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T23:36:52.591Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798241812591",
    "title": "Upstream Availability Filtering Before Catalog Ranking Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang-jcode-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bf57db472ea42516bd65e88fa629721f55bdbd721dc86a036baa4b5027147a9b"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-25T23:36:52.591Z"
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
  "auth_token": "7357255e5e3fcf787fa4e377af560b9b24b111765791900c0e68f65288cfbdca"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
