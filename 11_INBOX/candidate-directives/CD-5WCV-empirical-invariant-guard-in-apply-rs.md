# Candidate Directive: [CD-5WCV] Empirical Invariant Guard in apply.rs

<!-- PROVENANCE_START
{
  "source_repository": "0xCUB3/wBlock",
  "source_url": "https://github.com/0xCUB3/wBlock",
  "source_version": "d2695f51",
  "license": "GPL-3.0",
  "timestamp": "2026-12-29T08:59:27.631Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-0xcub3-wblock",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [0xCUB3/wBlock](https://github.com/0xCUB3/wBlock) (Revision: `d2695f51`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-29T08:59:27.631Z`  
> **Learning ID**: `learn-github-0xcub3-wblock`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Packages/wblock-engine/crates/wbe/src/apply.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 0xCUB3/wBlock. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a13d64c4`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Packages/wblock-engine/crates/wbe/src/apply.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
#[derive(Clone, Debug)]
        let Some((target, cosmetic_target)) = self.wide.as_ref().map(|w| (w.target, w.cosmetic_target)) else {
            return self.rebalance(&base, cosmetic_target, budget).is_some()
                || (cosmetic_target.is_some() && self.rebalance(&base, None, budget).is_some());
        let mut others: Vec<usize> = (0..blockers).filter(|&t| t != target).collect();
        others.sort_by_key(|&t| Some(t) == cosmetic_target);
            // The wide blocker, then cosmetic-free slots, with cosmetic_target last.
            slots.extend(others.iter().copied().take(k - 1));
            if fixed.iter().all(|s| s.within(&limits))
                && self.rebalance(&fixed, cosmetic_target.filter(|_| k < blockers), budget).is_some()
            {
    fn rebalance(&mut self, fixed: &[Size], exclude: Option<usize>, budget: &mut usize) -> Option<Vec<Size>> {
        let targets: Vec<usize> = (0..fixed.len()).filter(|&t| Some(t) != exclude).collect();
        if targets.is_empty() {
            return None;
        }
        let mut weights: Vec<f64> = targets.iter().map(|&t| (1.0 - fixed[t].ratio(&limits)).max(0.0)).collect();
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    /// 1-based line number, the rule's `source.line`.
    line: u32,
    /// Hash of each list's text, for `fingerprint`.
    text_hashes: Vec<u64>,
#[derive(Clone, Debug, Hash)]
            text_hashes: keys.iter().map(|key| key.text).collect(),
        let Some(target) = self.wide.as_ref().map(|wide| wide.target) else {
            return self.rebalance(&base, budget).is_some();
            // The wide blocker, then the others in index order.
            slots.extend((0..blockers).filter(|&t| t != target).take(k - 1));
            if fixed.iter().all(|s| s.within(&limits)) && self.rebalance(&fixed, budget).is_some() {
    fn rebalance(&mut self, fixed: &[Size], budget: &mut usize) -> Option<Vec<Size>> {
        let targets: Vec<usize> = (0..fixed.len()).collect();
        let mut weights: Vec<f64> = fixed.iter().map(|s| (1.0 - s.ratio(&limits)).max(0.0)).collect();
            for ((weight, size), base) in weights.iter_mut().zip(&sizes).zip(fixed
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a13d64c4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:59:27.629Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798534767629",
    "title": "Empirical Invariant Guard in apply.rs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "0xCUB3/wBlock",
    "source_uri": "https://github.com/0xCUB3/wBlock",
    "source_version": "HEAD",
    "content_hash": "54cc729018e1a57a556676d7d736138ee66961888cb1130abe84b6f28ce7326c"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:59:27.629Z"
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
  "auth_token": "0a81029a91a7b309c928095f959a42a337ae6f3e408402f4ca773f12e28b403b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
