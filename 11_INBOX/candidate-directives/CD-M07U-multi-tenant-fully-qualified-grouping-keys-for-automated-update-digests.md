# Candidate Directive: [CD-M07U] Multi-Tenant Fully Qualified Grouping Keys for Automated Update Digests

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs/sheprd",
  "source_url": "https://github.com/sheprd-labs/sheprd",
  "source_version": "d9e6f1d9",
  "license": "Apache-2.0",
  "timestamp": "2026-12-28T11:16:17.178Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sheprd-labs-sheprd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs/sheprd](https://github.com/sheprd-labs/sheprd) (Revision: `d9e6f1d9`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-28T11:16:17.178Z`  
> **Learning ID**: `learn-github-sheprd-labs-sheprd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When folding, collapsing, or deduplicating continuous automated stream items (e.g., CI test runners, pull request status checks, health monitors) across projects or repositories, the collapsing discriminator key **MUST NOT** rely on naked entities or local identifiers (such as `#7` or `build-123`). The aggregation key **MUST** be fully qualified by tenant and repository namespace (e.g., `acme/app#7`), falling back to the raw subject only when namespace data is provably absent.

**WHY**:
In multi-repository and multi-agent systems, agents simultaneously monitor different repositories (e.g., frontend and backend microservices) that share overlapping monotonic pull request numbers (`#7`). Folding digests purely on subject strings leads to cross-repository state collision, where checks passing on `other/lib#7` overwrite and hide failing checks or active tasks on `acme/app#7`.

**WHEN TO APPLY**:
Event feed aggregators, chat timeline reducers, notification engines, and mobile push aggregators aggregating events across multiple workspaces or VCS repositories.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Clone, Debug, serde::Deserialize, serde::Serialize, PartialEq, Eq)]
pub struct Passing {
    /// Human-readable subject for UI display (e.g., "#7")
    pub subject: String,
    /// Fully qualified repository identifier (e.g., "acme/app#7")
    #[serde(default)]
    pub about: String,
    pub count: usize,
}

impl Passing {
    /// Canonical deduplication key ensuring cross-repo isolation
    pub fn aggregation_key(&self) -> &str {
        if self.about.is_empty() {
            &self.subject
        } else {
            &self.about
        }
    }
}

pub fn fold_passing_runs(mut runs: Vec<Passing>) -> Vec<Passing> {
    let mut grouped: std::collections::BTreeMap<String, Passing> = std::collections::BTreeMap::new();
    for item in runs {
        let key = item.aggregation_key().to_string();
        grouped.entry(key)
            .and_modify(|existing| existing.count += item.count)
            .or_insert(item);
    }
    grouped.into_values().collect()
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Grouping runs by naked UI label
if (run.subject == nextPassing.subject) {
    // BUG: Both acme/app#7 and other/lib#7 match and fold together,
    // corrupting independent repository build telemetry!
    run.count += nextPassing.count
}
```

**VERIFICATION METHOD**:
Property-based or unit test providing two identical PR numbers across two different repo namespaces (`acme/app#7` and `other/lib#7`) asserting that the aggregation engine produces two distinct summary lines instead of one collapsed line.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T11:16:17.177Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798456577177",
    "title": "Multi-Tenant Fully Qualified Grouping Keys for Automated Update Digests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sheprd-labs/sheprd",
    "source_uri": "https://github.com/sheprd-labs/sheprd",
    "source_version": "HEAD",
    "content_hash": "570d2fb12e568e3e1ba17a7d8d7dbcb2107670e3fdcdf69e600ffc8411f0a4a6"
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
        "Harvested/verified timestamp recorded: 2026-12-28T11:16:17.177Z"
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
  "auth_token": "8d09511d0ef89ef3b1e3be8b541311247a05cfae4fef77a7732f14ee1f107a84"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
