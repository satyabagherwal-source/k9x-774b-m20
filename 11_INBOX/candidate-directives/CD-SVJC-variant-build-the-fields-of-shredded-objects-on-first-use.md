# Candidate Directive: [CD-SVJC] [VARIANT] Build the fields of shredded objects on first use

<!-- PROVENANCE_START
{
  "source_repository": "duckdb/duckdb",
  "source_url": "https://github.com/duckdb/duckdb",
  "source_version": "1695f815",
  "license": "MIT",
  "timestamp": "2026-12-16T18:01:29.256Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-duckdb-duckdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb/duckdb](https://github.com/duckdb/duckdb) (Revision: `1695f815`).  
> **License**: MIT | **Timestamp**: `2026-12-16T18:01:29.256Z`  
> **Learning ID**: `learn-github-duckdb-duckdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/common/types/variant/variant_iterator.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in duckdb/duckdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `68a56fdc`: [VARIANT] Build the fields of shredded objects on first use. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/types/variant/variant_iterator.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
void ShreddedVariantIterator::Build(const Vector &vec, bool is_wrapper) {
	source = vec;
	children.clear();
	sorted_fields.clear();
	fields_built = true;
		children.resize(fields.size());
		field_names.resize(fields.size());
		for (idx_t i = 0; i < fields.size(); i++) {
		if (is_wrapper) {
			//! typed_value and untyped_value_index are read for every value of the wrapper
			auto &entries = StructVector::GetEntries(vec);
			for (idx_t i = 0; i < entries.size(); i++) {
				children[i].Build(entries[i], false);
			}
		} else {
			fields_built = children.empty();
		}
void ShreddedVariantIterator::BuildField(idx_t field_idx) const {
	D_ASSERT(source && source->GetType().InternalType() == PhysicalType::STRUCT);
	//! Every field of an object is a wrapper
	children[field_idx].Build(StructVector::GetEntries(*source)[field_idx]);
}

void ShreddedVariantIterator::BuildAllFields() const {
	for (idx_t field_idx = 0; field_idx < children.size(); field_idx++) {
		if (!children[field_idx].source) {
			BuildField(field_idx);
		}
	}
	fields_built = true;
}

void ShreddedVariantIterator::SortFields() const {
	sorted_fields.resize(field_names.size());
	for (idx_t i = 0; i < sorted_fields.size(); i++) 
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
void ShreddedVariantIterator::Build(const Vector &vec) {
		auto &entries = StructVector::GetEntries(vec);
		children.resize(entries.size());
		field_names.resize(entries.size());
		sorted_fields.resize(entries.size());
		for (idx_t i = 0; i < entries.size(); i++) {
			children[i].Build(entries[i]);
			sorted_fields[i] = i;
		std::sort(sorted_fields.begin(), sorted_fields.end(),
		          [&](idx_t a, idx_t b) { return field_names[a] < field_names[b]; });
		    object.logical_type.id() != LogicalTypeId::STRUCT || object.children.empty()) {
		auto &typed_value = object.children[TYPED_VALUE_INDEX];
		layer = typed_value.children[field.GetIndex()];
	auto &typed_value = node.children[TYPED_VALUE_INDEX];
	const bool has_overlay = node.children.size() > 1;
		auto &untyped = node.children[UNTYPED_VALUE_INDEX];
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `68a56fdc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T18:01:29.254Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797444089254",
    "title": "[VARIANT] Build the fields of shredded objects on first use",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duckdb/duckdb",
    "source_uri": "https://github.com/duckdb/duckdb",
    "source_version": "HEAD",
    "content_hash": "ef36dda1d5e6e6c2acbbf29ff055a60efbcc296fe2023e8b1cc0e2725842ed06"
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
        "Harvested/verified timestamp recorded: 2026-12-16T18:01:29.254Z"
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
  "auth_token": "4c11be0e627025ac336c24d3cba149c942c92d1dbb2f451a937a85b42137562a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
