# Candidate Directive: [CD-NI33] reject userinfo authorities, enforce first-wins cookies, and harden TLS &

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs/salvo",
  "source_url": "https://github.com/salvo-rs/salvo",
  "source_version": "711cbac0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T10:40:28.239Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-salvo-rs-salvo",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs/salvo](https://github.com/salvo-rs/salvo) (Revision: `711cbac0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T10:40:28.239Z`  
> **Learning ID**: `learn-github-salvo-rs-salvo`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/conn/native_tls/config.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in salvo-rs/salvo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `54272568`: core): reject userinfo authorities, enforce first-wins cookies, and harden TLS & body limits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/conn/native_tls/config.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        self.pkcs12.clear();
        self.pkcs12_path = None;
    fn resolve_pkcs12(&mut self) -> IoResult<&[u8]> {
            let mut pkcs12 = Vec::new();
            file.read_to_end(&mut pkcs12)?;
            self.pkcs12 = pkcs12;
        Ok(&self.pkcs12)
    }

    /// Build identity
    pub fn build_identity(mut self) -> IoResult<Identity> {
        let password = self.password.clone();
        let pkcs12 = self.resolve_pkcs12()?;
        Identity::from_pkcs12(pkcs12, &password).map_err(IoError::other)

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn pkcs12_and_pkcs12_path_replace_each_other() {
        let dir = tempfile::tempdir().unwrap();
        let p12_path = dir.path().join("identity.p12");
        std::fs::write(&p12_path, b"path-p12").unwrap();

        let mut from_path = NativeTlsConfig::new()
            .pkcs12(b"stale-inline".to_vec())
            .pkcs12_path(&p12_path);
        assert_eq!(from_path.resolve_pkcs12().unwrap(), b"path-p12");

        let mut from_bytes = NativeTlsConfig::new()
            .pkcs12_path(&p12_path)
            .pkcs12(b"fresh-inline".to_vec());
        assert!(from_bytes.pkcs12_path.is_none());
        assert_eq!(from
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Build identity
    pub fn build_identity(mut self) -> IoResult<Identity> {
            file.read_to_end(&mut self.pkcs12)?;
        Identity::from_pkcs12(&self.pkcs12, &self.password).map_err(IoError::other)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `54272568` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:40:28.236Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798713628236",
    "title": "reject userinfo authorities, enforce first-wins cookies, and harden TLS &",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "salvo-rs/salvo",
    "source_uri": "https://github.com/salvo-rs/salvo",
    "source_version": "HEAD",
    "content_hash": "8e3a47ca2bab1641ba4bb42bfe40b3d9676cf21281f043354358a46c202deb35"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:40:28.237Z"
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
  "auth_token": "11d2e82c8578c6fcb658ad75a06f360abeb468a36605f82951c245b68b594a49"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
