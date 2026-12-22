# Candidate Directive: [CD-7NAA] Fail-Closed CRD Multi-Version Schema Coherence and Single-Storage Pinning

<!-- PROVENANCE_START
{
  "source_repository": "kube-rs-kube-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T09:59:06.444Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kube-rs-kube-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kube-rs-kube-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T09:59:06.444Z`  
> **Learning ID**: `LEARN-EVO-kube-rs-kube-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When merging multiple API versions of CustomResourceDefinitions (CRDs) into a single multiversioned manifest, the merge algorithm **MUST** assert that exactly one version is marked as the storage version (`storage: true`), that all version schemas share identical structural identifiers (`group`, `scope`, and `names.kind`), and that every secondary version is strictly demoted to `storage: false`. If any version definition contains zero versions or more than one version before the merge, the operation **MUST** abort immediately with a typed error.

**WHY**:
Kubernetes custom resource storage is immutable per CRD kind. If two versions are marked with `storage: true`, or if the merge algorithm allows conflicting kinds/groups/scopes to coalesce into a single manifest, the API server will either reject the CRD upon application or permanently corrupt the etcd storage routing layer, causing split-brain schema deserialization errors when retrieving stored resources.

**WHEN TO APPLY**:
Apply to any build tooling, controllers, CLI tools, or Kubernetes SDK code generation merging multiple version definitions (e.g., `v1alpha1`, `v1beta1`, `v1`) of Custom Resources.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use k8s_openapi::apiextensions_apiserver::pkg::apis::apiextensions::v1::CustomResourceDefinition as Crd;

#[derive(Debug, thiserror::Error)]
pub enum MergeError {
    #[error("empty list of CRDs cannot be merged")]
    MissingCrds,
    #[error("root api version {0} not found")]
    MissingRootVersion(String),
    #[error("given CRD must have versions")]
    MissingVersions,
    #[error("mergeable CRDs cannot have multiple versions")]
    MultiVersionCrd,
    #[error("mismatching {0} property from given CRDs")]
    PropertyMismatch(String),
}

pub fn merge_crds(mut crds: Vec<Crd>, stored_apiversion: &str) -> Result<Crd, MergeError> {
    if crds.is_empty() {
        return Err(MergeError::MissingCrds);
    }
    
    // Invariant check: Each source CRD must encapsulate exactly one version
    for crd in &crds {
        if crd.spec.versions.is_empty() {
            return Err(MergeError::MissingVersions);
        }
        if crd.spec.versions.len() != 1 {
            return Err(MergeError::MultiVersionCrd);
        }
    }

    let found_idx = crds
        .iter()
        .position(|c| c.spec.versions[0].name == stored_apiversion)
        .ok_or_else(|| MergeError::MissingRootVersion(stored_apiversion.to_string()))?;

    let mut root = crds.remove(found_idx);
    root.spec.versions[0].storage = true; // Pin the single chosen storage version

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T09:59:06.657Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797933546657",
    "title": "Fail-Closed CRD Multi-Version Schema Coherence and Single-Storage Pinning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kube-rs-kube-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8c0f8ee6efb5de5d962fcd69e65c6c098d9deba1b5d3c187ded2a36a1d211a67"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T09:59:06.657Z"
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
  "auth_token": "f8e385170ccfbfc8b81130c079b9025cc60b078f06b5c908c6a54d62b6123f2f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
