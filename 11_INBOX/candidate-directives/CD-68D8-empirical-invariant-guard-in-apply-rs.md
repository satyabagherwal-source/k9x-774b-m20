# Candidate Directive: [CD-68D8] Empirical Invariant Guard in apply.rs

<!-- PROVENANCE_START
{
  "source_repository": "0xcub3-wblock-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T08:59:42.958Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-0xcub3-wblock-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [0xcub3-wblock-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T08:59:42.958Z`  
> **Learning ID**: `LEARN-EVO-0xcub3-wblock-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:59:43.194Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798534783194",
    "title": "Empirical Invariant Guard in apply.rs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "0xcub3-wblock-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "765a6cbefd05e19edfe76ab23983d47f939a026f0f40a4b8d9856a747f0dd12f"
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:59:43.194Z"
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
  "auth_token": "f24220961ce84912757d97beb7b3a436e438b67ba4edc66ca487bb48687f87e9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
