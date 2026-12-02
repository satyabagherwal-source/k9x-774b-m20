# Candidate Directive: [CD-4NEL] overflow flag of overflowing scalar add/sub for out-of-range scalars

<!-- PROVENANCE_START
{
  "source_repository": "zama-ai/tfhe-rs",
  "source_url": "https://github.com/zama-ai/tfhe-rs",
  "source_version": "f602a968",
  "license": "NOASSERTION",
  "timestamp": "2026-12-02T14:03:18.525Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zama-ai-tfhe-rs",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zama-ai/tfhe-rs](https://github.com/zama-ai/tfhe-rs) (Revision: `f602a968`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-02T14:03:18.525Z`  
> **Learning ID**: `learn-github-zama-ai-tfhe-rs`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tfhe/src/integer/gpu/server_key/radix/scalar_add.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zama-ai/tfhe-rs. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f602a968`: gpu): overflow flag of overflowing scalar add/sub for out-of-range scalars. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tfhe/src/integer/gpu/server_key/radix/scalar_add.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::integer::server_key::radix_parallel::scalar_add::ScalarOverflowFlagSource;
    /// Turns the overflow flag computed by an overflowing scalar addition or subtraction, on the
    /// scalar truncated to the radix width, into the final one (see [`ScalarOverflowFlagSource`]).
    pub(crate) fn scalar_overflow_flag(
        &self,
        flag_source: ScalarOverflowFlagSource,
        fhe_flag: CudaBooleanBlock,
        streams: &CudaStreams,
    ) -> CudaBooleanBlock {
        match flag_source {
            ScalarOverflowFlagSource::TriviallyTrue => {
                let trivial_one: CudaUnsignedRadixCiphertext =
                    self.create_trivial_radix(1, 1, streams);
                CudaBooleanBlock::from_cuda_radix_ciphertext(trivial_one.ciphertext)
            }
            ScalarOverflowFlagSource::InvertedFhe => {
                let mut flag = fhe_flag;
                self.boolean_bitnot_assign(&mut flag, streams);
                flag
            }
            ScalarOverflowFlagSource::Fhe => fhe_flag,
        }
    }

                BlockDecomposer::with_early_stop_at_zero(scalar, self.message_modulus.0.ilog2())
                    .take(ct.as_ref().d_blocks
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            let bits_in_message = self.message_modulus.0.ilog2();
            let mut d_decomposed_scalar = unsafe {
                CudaVec::<u64>::new_async(ct.as_ref().d_blocks.lwe_ciphertext_count().0, streams, 0)
            };
                BlockDecomposer::with_early_stop_at_zero(scalar, bits_in_message)
                    .take(d_decomposed_scalar.len())
            unsafe {
                d_decomposed_scalar.copy_from_cpu_async(decomposed_scalar.as_slice(), streams, 0);
            }
            unsafe {
                cuda_backend_scalar_addition_assign(
                    streams,
                    ct.as_mut(),
                    &d_decomposed_scalar,
                    &decomposed_scalar,
                    decomposed_scalar.len() as u32,
                    self.message_modulus.0 as u32,
                    self.carry_modulus.0 as u32,
                );
            }
        // FIXME(gpu): CPU default ops clean their inputs with `is_clean` (carries and noise level)
        if !ct_left.block_carries_are_empty() {
        self.unchecked_scalar_add_assign(ct_left, scalar, stream);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f602a968` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T14:03:18.523Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796220198523",
    "title": "overflow flag of overflowing scalar add/sub for out-of-range scalars",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zama-ai/tfhe-rs",
    "source_uri": "https://github.com/zama-ai/tfhe-rs",
    "source_version": "HEAD",
    "content_hash": "84f0ce78e18c78aa6a81093212c27d0eef79a8173e4272279abdbac104b03dd6"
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
        "Harvested/verified timestamp recorded: 2026-12-02T14:03:18.523Z"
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
  "auth_token": "d92b535444a5ff5428d5a789566e21be622f40155d468fd23c566c8d150cac0a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
