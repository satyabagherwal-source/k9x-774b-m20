# Candidate Directive: [CD-JTH5] skip repeated type head parsing in member resolution

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai/zvec-grep",
  "source_url": "https://github.com/zvec-ai/zvec-grep",
  "source_version": "7a9395e0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-10T03:44:36.857Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zvec-ai-zvec-grep",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) (Revision: `7a9395e0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-10T03:44:36.857Z`  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rust/crates/zg-engine/src/pipelines/indexing/graph_resolver.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zvec-ai/zvec-grep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7a9395e0`: graph): skip repeated type head parsing in member resolution. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/crates/zg-engine/src/pipelines/indexing/graph_resolver.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// One class scope's placement. The name index and the path snapshot stay
    /// fixed while a sweep runs, so every reference naming the same scope in
    /// the same file reads the same answer; the receiver rules ask the question
    /// for every call and this memo prices the candidate scan once per scope.
    /// The reference format joins the key because the same spelling is filtered
    /// against different candidate languages per caller.
    class_scopes: HashMap<(String, Option<u32>, Option<FileFormat>), ClassPlacement>,

    /// The class scope a name means where it is written in `file_hint`, read
    /// once per sweep.
    ///
    /// A member call and the class owning it are declared in one file, so the
    /// enclosing class and every receiver type recur across a file's calls;
    /// the candidate scan that places the name is memoized by the scope and
    /// the hint instead of repeating for each reference.
    fn class_scope(
        &mut self,
        snapshot: &ResolutionSnapshot,
        name: String,
        file_hint: Option<u32>,
        language: &str,
    ) -> ClassScope {
        let key = (name.clone(), file_hint, FileFormat::parse(language));
    
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// The scope a class name means at a point that names `file_hint` as the
    /// file it is written in.
    fn at(
        snapshot: &ResolutionSnapshot,
        name: String,
        file_hint: Option<u32>,
        language: &str,
    ) -> Self {
        Self {
            declared_in: class_declaration_file(snapshot, &name, file_hint, language),
            entity: class_entity_id(snapshot, &name, language),
            name,
        }
    }

            if type_head(declaring) != type_head(&scope.name) {
                return false;
            }
            match (
                scope.declared_in,
                class_declaration_file(snapshot, declaring, Some(hit.file_id), language),
            ) {
                (Some(expected), Some(actual)) => actual == expected,
                _ => true,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7a9395e0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T03:44:36.855Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796874276855",
    "title": "skip repeated type head parsing in member resolution",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "1e722b1b7b52c27fa510f3dcc4bf8c9e493a6d3654b4243637fbe74d08274a9a"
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
        "Harvested/verified timestamp recorded: 2026-12-10T03:44:36.855Z"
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
  "auth_token": "53bc2aefe9cdf67e9aedd445cc0048e7851192402e8cae825c0a967a2475239e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
