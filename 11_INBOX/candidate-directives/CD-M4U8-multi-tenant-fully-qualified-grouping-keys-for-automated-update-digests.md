# Candidate Directive: [CD-M4U8] Multi-Tenant Fully Qualified Grouping Keys for Automated Update Digests

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs-sheprd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T11:16:22.955Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sheprd-labs-sheprd-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs-sheprd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T11:16:22.955Z`  
> **Learning ID**: `LEARN-EVO-sheprd-labs-sheprd-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T11:16:23.168Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798456583168",
    "title": "Multi-Tenant Fully Qualified Grouping Keys for Automated Update Digests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sheprd-labs-sheprd-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0c7004a72e8a444cfb7da3b4bb528fefc9b676b7460067aaba61e721b274883d"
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
        "Harvested/verified timestamp recorded: 2026-12-28T11:16:23.168Z"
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
  "auth_token": "864e06e759a721aa5329b1ea985825fca5823e0d88399e3a0940e07c67df5c18"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
