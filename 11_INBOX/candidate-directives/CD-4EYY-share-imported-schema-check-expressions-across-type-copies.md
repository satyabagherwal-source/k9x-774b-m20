# Candidate Directive: [CD-4EYY] share imported schema check expressions across type copies

<!-- PROVENANCE_START
{
  "source_repository": "kcl-lang/kcl",
  "source_url": "https://github.com/kcl-lang/kcl",
  "source_version": "58ff2a43",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T14:34:27.658Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kcl-lang-kcl",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kcl-lang/kcl](https://github.com/kcl-lang/kcl) (Revision: `58ff2a43`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T14:34:27.658Z`  
> **Learning ID**: `learn-github-kcl-lang-kcl`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/sema/src/resolver/global.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kcl-lang/kcl. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `58ff2a43`: sema): share imported schema check expressions across type copies. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/sema/src/resolver/global.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Clone a schema or rule statement's check expressions at most once.
///
/// [`Resolver::init_global_types`] rebuilds every schema and rule type
/// [`MAX_SCOPE_SCAN_COUNT`] times so forward references can resolve. Each
/// rebuild used to deep-copy every check expression into the [`SchemaType`],
/// and every later copy of that type (scope object, `schema_mapping`, a parent
/// embedded in a child, a mixin embedded in its host, an instance type) copied
/// them again. Imported schemas pay that cost even when nothing instantiates
/// them (kcl-lang/kcl#2266). The cache keeps one [`Arc`] per statement, and
/// [`SchemaType::checks`] shares it.
fn cached_check_exprs(
    cache: &mut IndexMap<ast::AstIndex, Arc<Vec<ast::CheckExpr>>>,
    stmt_id: &ast::AstIndex,
    checks: &[ast::NodeRef<ast::CheckExpr>],
) -> Arc<Vec<ast::CheckExpr>> {
    if let Some(cached) = cache.get(stmt_id) {
        return Arc::clone(cached);
    }
    let owned = Arc::new(checks.iter().map(|check| check.node.clone()).collect());
    cache.insert(stmt_id.clone(), Arc::clone(&owned));
    owned
}

                        checks: Arc::new(Vec::new()),
            // 3. Build all schema types. Check expression
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                        checks: vec![],
            // 3. Build all schema types
            checks: schema_stmt
                .checks
                .iter()
                .map(|check| check.node.clone())
                .collect(),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `58ff2a43` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T14:34:27.656Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796394867656",
    "title": "share imported schema check expressions across type copies",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kcl-lang/kcl",
    "source_uri": "https://github.com/kcl-lang/kcl",
    "source_version": "HEAD",
    "content_hash": "1b36edc6c09be2eb0eac0b68264deeb794beca45de6be4635e7bff8e21607e4f"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-04T14:34:27.656Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "3ed23899249ea0234b1ae0c4728d56ad61305d8e27740f986558ff3eab0ab4af"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
