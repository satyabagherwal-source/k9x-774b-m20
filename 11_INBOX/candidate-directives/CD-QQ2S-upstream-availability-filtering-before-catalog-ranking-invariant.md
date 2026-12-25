# Candidate Directive: [CD-QQ2S] Upstream Availability Filtering Before Catalog Ranking Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang/jcode",
  "source_url": "https://github.com/1jehuang/jcode",
  "source_version": "4d44b6df",
  "license": "MIT",
  "timestamp": "2026-12-25T23:36:46.468Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-1jehuang-jcode",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang/jcode](https://github.com/1jehuang/jcode) (Revision: `4d44b6df`).  
> **License**: MIT | **Timestamp**: `2026-12-25T23:36:46.468Z`  
> **Learning ID**: `learn-github-1jehuang-jcode`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

fn extract_numeric_version(id: &str, prefix: &str) -> Option<u64> {
    id.strip_prefix(prefix)?.split('.').next()?.parse::<u64>().ok()
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Ranking before filtering.
// If the newest model is unavailable on the user's endpoint, candidate selection fails
// and the caller falls back to catalog[0] (which is typically legacy/deprecated).
pub fn broken_selection<'a>(catalog: &'a [ModelCatalogEntry], candidates: &[&str]) -> Option<&'a ModelCatalogEntry> {
    let top_ranked = catalog.iter().max_by_key(|m| (m.quality_tier, m.created_at))?;
    if candidates.contains(&top_ranked.id.as_str()) {
        Some(top_ranked)
    } else {
        None // Leads to invalid fallback cascades!
    }
}
```

**VERIFICATION METHOD**:
Compile-time unit test asserting that an offline cutting-edge release does not eclipse an online active release:
```rust
#[test]
fn test_unavailable_model_does_not_shadow_valid_sibling() {
    let catalog = vec![
        ModelCatalogEntry { id: "gpt-5-6".into(), created_at: Some(200), quality_tier: 1 },
        ModelCatalogEntry { id: "gpt-5-5".into(), created_at: Some(100), quality_tier: 1 },
    ];
    let mut available = HashSet::new();
    available.insert("gpt-5-5"); // 5-6 is offline

    let chosen = select_preferred_available_model(&catalog, Some(&available), "gpt-").unwrap();
    assert_eq!(chosen.id, "gpt-5-5");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T23:36:46.467Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798241806467",
    "title": "Upstream Availability Filtering Before Catalog Ranking Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang/jcode",
    "source_uri": "https://github.com/1jehuang/jcode",
    "source_version": "HEAD",
    "content_hash": "d2631882a541cf0dd0268b1eebdef7c5f068c6247e014d43596edecaf195d925"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T23:36:46.467Z"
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
  "auth_token": "be8cbf1b44e9cdb7655b2e19b657b8772a0a61c607793c26879b8a1cf382f429"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
