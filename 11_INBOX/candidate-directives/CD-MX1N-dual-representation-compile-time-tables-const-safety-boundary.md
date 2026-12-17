# Candidate Directive: [CD-MX1N] Dual-Representation Compile-Time Tables (Const-Safety Boundary)

<!-- PROVENANCE_START
{
  "source_repository": "crate-ci-typos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:52:38.804Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crate-ci-typos-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate-ci-typos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:52:38.804Z`  
> **Learning ID**: `LEARN-EVO-crate-ci-typos-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: Large static read-only lookup tables intended for compile-time embedding MUST separate storage tokens (`&'static str` / lightweight wrappers) from evaluation constructs, and MUST NOT rely on expensive recursive `const fn` evaluations that force rustc/LLVM to evaluate operations within const-eval memory ceilings.

**WHY**:
Attempting to evaluate complex case-folding or case-insensitivity traits (such as `unicase::UniCase::new`) inside a `const fn` on static tables with tens of thousands of entries causes the Rust compiler to exhaust memory or trigger the compile-time step evaluation limit (`const_eval_limit`). Decoupling the data table into a plain data enum (`InsensitiveStr::Ascii(&'static str)`) with runtime conversion to specialized wrapper types preserves zero-cost runtime efficiency while ensuring compile times remain sub-second and compiler RSS remains minimal.

**WHEN TO APPLY**:
- Codegen producing embedded dictionaries, routing tables, AST token dispatchers, or protocol signature maps with $>1,000$ entries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Storage type: No const-fn allocations, minimal layout footprint
#[derive(Copy, Clone, Debug, Eq, PartialEq, Ord, PartialOrd, Hash)]
pub enum InsensitiveStr<'s> {
    Unicode(&'s str),
    Ascii(&'s str),
}

impl<'s> InsensitiveStr<'s> {
    // Transformation deferred to runtime or explicit lookup invocation
    #[inline(always)]
    pub fn convert(self) -> unicase::UniCase<&'s str> {
        match self {
            InsensitiveStr::Unicode(s) => unicase::UniCase::unicode(s),
            InsensitiveStr::Ascii(s) => unicase::UniCase::ascii(s),
        }
    }
}

// Runtime lookup struct using sorted static slices
pub struct OrderedMap<K: 'static, V: 'static> {
    pub keys: &'static [K],
    pub values: &'static [V],
}

impl<V: 'static> OrderedMap<InsensitiveStr<'static>, V> {
    pub fn find(&self, word: &unicase::UniCase<&str>) -> Option<&'static V> {
        self.keys
            .binary_search_by(|k| k.convert().cmp(word))
            .ok()
            .map(|idx| &self.values[idx])
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Forcing compiler evaluation via deep const-fn structures
pub struct BadStaticMap {
    // Compiling a 50,000 entry array of UniCase directly forces const evaluator memory bloat

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:52:38.982Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797497558982",
    "title": "Dual-Representation Compile-Time Tables (Const-Safety Boundary)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate-ci-typos-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "34e4891731b183ed40fdcedbeeb81af7f2b2f9eed4efb69a6cd444706f78a981"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:52:38.982Z"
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
  "auth_token": "7aed93b39d643bb62b6d12c045d4322aa8323c2d8cf831419197107ac69d0f7f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
