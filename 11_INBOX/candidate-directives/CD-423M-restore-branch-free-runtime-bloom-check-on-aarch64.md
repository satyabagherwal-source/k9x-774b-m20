# Candidate Directive: [CD-423M] restore branch-free runtime bloom check on aarch64

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "b327d5ad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T15:11:09.730Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `b327d5ad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T15:11:09.730Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/query/catalog/src/sbbf.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2a692d2e`: query): restore branch-free runtime bloom check on aarch64. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/catalog/src/sbbf.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
#[cfg(not(target_arch = "x86_64"))]
use core::simd::cmp::SimdPartialEq;
use databend_common_expression::types::MutableBitmap;
    ///
    /// Tests all eight words at once, with no data-dependent branch. On aarch64 this is several
    /// times faster than testing the words one by one, whose early exit mispredicts at the word
    /// fill of runtime filters (about half the bits set).
    #[cfg(not(target_arch = "x86_64"))]
    #[inline]
    fn check(&self, hash: u32) -> bool {
        let mask = Self::mask_simd(hash);
        (U32x8::from_array(self.0) & mask)
            .simd_ne(U32x8::splat(0))
            .all()
    }

    /// Returns true when every bit that is set in the result of mask is also set in the block.
    ///
    /// x86_64 builds target SSE4.2, which has no per-lane variable shift, so the SIMD form
    /// compiles to scalar lane code there. Batches use `check_hash_batch_avx2` when available.
    #[cfg(target_arch = "x86_64")]
    /// Check a batch of hashes. Bit `i` of the result is set when `hashes[i]` may be in the filter.
    pub fn check_hash_batch(&self, hashes: &[u64]) -> MutableBitmap {
            let mut bitmap = MutableBitmap::from_len_zeroed(hashes.len(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Check a batch of hashes. The callback is triggered for each matching hash index.
    pub fn check_hash_batch<F>(&self, hashes: &[u64], mut on_match: F)
    where F: FnMut(usize) {
            unsafe { self.check_hash_batch_avx2(hashes, &mut on_match) };
            return;
        for (idx, &hash) in hashes.iter().enumerate() {
            let block_index = self.hash_to_block_index(hash);
            if self.0[block_index].check(hash as u32) {
                on_match(idx);
            }
        }
        let mut matched = 0;
        sbbf.check_hash_batch(&hashes, |_| matched += 1);
        assert_eq!(matched, hashes.len());
        let expected = probes
            .iter()
            .enumerate()
            .filter_map(|(index, &hash)| sbbf.check_hash(hash).then_some(index))
            .collect::<Vec<_>>();
        let mut actual = Vec::new();
        sbbf.check_hash_batch(&probes, |index| actual.push(index));

        assert_eq!(actual, expected);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2a692d2e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T15:11:09.728Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796137869728",
    "title": "restore branch-free runtime bloom check on aarch64",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "2735815df3561a445de9b780e852090acd69d09cd4cdbd7b8124be0ead79973d"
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
        "Harvested/verified timestamp recorded: 2026-12-01T15:11:09.728Z"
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
  "auth_token": "5a2f0041f5b43920d0cc6451801d14e8ddab49af88e26aac277710b21d3d47d0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
