# Candidate Directive: [CD-6CIR] Fail-Closed CRD Multi-Version Schema Coherence and Single-Storage Pinning

<!-- PROVENANCE_START
{
  "source_repository": "kube-rs/kube",
  "source_url": "https://github.com/kube-rs/kube",
  "source_version": "3dfbbd50",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T09:58:06.051Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kube-rs-kube",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kube-rs/kube](https://github.com/kube-rs/kube) (Revision: `3dfbbd50`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T09:58:06.051Z`  
> **Learning ID**: `learn-github-kube-rs-kube`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    let group = &root.spec.group;
    let kind = &root.spec.names.kind;
    let scope = &root.spec.scope;

    // Structural identity assertion
    for crd in &crds {
        if &crd.spec.group != group {
            return Err(MergeError::PropertyMismatch("group".into()));
        }
        if &crd.spec.names.kind != kind {
            return Err(MergeError::PropertyMismatch("kind".into()));
        }
        if &crd.spec.scope != scope {
            return Err(MergeError::PropertyMismatch("scope".into()));
        }
    }

    // Secondary versions strictly set storage = false
    let versions = &mut root.spec.versions;
    while let Some(mut crd) = crds.pop() {
        while let Some(mut v) = crd.spec.versions.pop() {
            v.storage = false;
            versions.push(v);
        }
    }

    Ok(root)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naively concatenating versions without structural property checks or storage normalization
pub fn unsafe_merge(mut crds: Vec<Crd>) -> Crd {
    let mut base = crds.remove(0);
    for other in crds {
        base.spec.versions.extend(other.spec.versions); // BUG: May result in multiple storage: true or mismatched groups!
    }
    base
}
```

**VERIFICATION METHOD**:
Implement property-based tests verifying that across all merged permutations, exactly one version has `storage == true` and all metadata identities match:
```rust
#[test]
fn test_crd_merge_enforces_single_storage() {
    let merged = merge_crds(vec![crd_v1(), crd_v2()], "v2").expect("Merge failed");
    let storage_count = merged.spec.versions.iter().filter(|v| v.storage).count();
    assert_eq!(storage_count, 1);
    assert_eq!(merged.spec.versions.iter().find(|v| v.storage).unwrap().name, "v2");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T09:58:06.050Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797933486050",
    "title": "Fail-Closed CRD Multi-Version Schema Coherence and Single-Storage Pinning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kube-rs/kube",
    "source_uri": "https://github.com/kube-rs/kube",
    "source_version": "HEAD",
    "content_hash": "16a57c8b8a44693e7b64e3b3251b615ef89125641e05cd0310d37e0e90b70859"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T09:58:06.050Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a38032a41e2fbe0c1319045c51bf65f097140400781af8d99020fc5ecfcd2e55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
