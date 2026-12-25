# Candidate Directive: [CD-OL03] bloom pruning casts `date = <TIMESTAMP>` constants in the session time z

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "79c75085",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T06:19:20.787Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `79c75085`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T06:19:20.787Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/query/storages/common/index/src/bloom_index.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `79c75085`: query): bloom pruning casts `date = <TIMESTAMP>` constants in the session time zone. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/storages/common/index/src/bloom_index.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            &first.func_ctx,
            &self.func_ctx,
        func_ctx: &FunctionContext,
            func_ctx,
        func_ctx: &FunctionContext,
            func_ctx,
    /// The session's context, so that the inverse cast of a constant agrees with the
    /// cast the filter applies to the column (`DATE` to `TIMESTAMP` depends on the time zone).
    func_ctx: &'a FunctionContext,
            self.func_ctx,
        let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
struct ShortListVisitor<'a> {
    /// See `RewriteVisitor::func_ctx`.
    func_ctx: &'a FunctionContext,
impl ShortListVisitor<'_> {
impl EqVisitor for ShortListVisitor<'_> {
            let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
            let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
            let found = BloomIndex::filter_index_field(
                &FunctionContext::default(),
                &e,
                schema.fields().clone(),
                vec![],
            )
  
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            &FunctionContext::default(),
        let Some(s) = cast_const(
            &FunctionContext::default(),
            src_type.to_owned(),
            constant.clone(),
        ) else {
struct ShortListVisitor {
impl ShortListVisitor {
impl EqVisitor for ShortListVisitor {
            let Some(s) = cast_const(
                &FunctionContext::default(),
                src_type.to_owned(),
                constant.clone(),
            ) else {
            let Some(s) = cast_const(
                &FunctionContext::default(),
                src_type.to_owned(),
                constant.clone(),
            ) else {
            let found =
                BloomIndex::filter_index_field(&e, schema.fields().clone(), vec![]).unwrap();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `79c75085` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T06:19:20.785Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798179560785",
    "title": "bloom pruning casts `date = <TIMESTAMP>` constants in the session time z",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "c0b111992768cc6f9c650d926dc998793098d82b14af4f4ea6e52df330562bbe"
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
        "Harvested/verified timestamp recorded: 2026-12-25T06:19:20.785Z"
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
  "auth_token": "eaa42d7132883c654bb2033eb7a46e9eff36f764d5b3c25aa76537ad17f6eadd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
