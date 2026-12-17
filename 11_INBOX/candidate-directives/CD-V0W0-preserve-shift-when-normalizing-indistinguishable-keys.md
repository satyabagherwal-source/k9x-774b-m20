# Candidate Directive: [CD-V0W0] preserve Shift when normalizing indistinguishable keys

<!-- PROVENANCE_START
{
  "source_repository": "sxyazi-yazi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T22:30:45.902Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sxyazi-yazi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sxyazi-yazi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T22:30:45.902Z`  
> **Learning ID**: `LEARN-EVO-sxyazi-yazi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `yazi-config/src/keymap/key.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sxyazi/yazi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f481e9e8`: preserve Shift when normalizing indistinguishable keys. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `yazi-config/src/keymap/key.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
	type Error = anyhow::Error;
			bail!("unsupported modifiers: Hyper or Meta");
		let use_text = value.modifiers.is_literal() && !value.text.is_empty();
		let code = if use_text { value.text.parse()? } else { value.shifted_code() };
		let shift = value.modifiers.contains(Modifiers::SHIFT);
		let shift = match code {
			KeyCode::Null => bail!("unsupported key: {value:?}"),
			// Keep the reported Shift even when `text` or `shifted` is a space.
			KeyCode::Char(' ') => shift,
			_ if use_text || shift && value.shifted.is_some() => code.implies_shift(),
			_ => shift,
		};
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
	type Error = ();
			return Err(());
		let mut code = value.shifted_code();
		let mut shift = value.modifiers.contains(Modifiers::SHIFT);
		if value.modifiers.is_literal() && !value.text.is_empty() {
			// `a` -> `text = "a"`; `Shift+A` -> `text = "A"`.
			// Kitty's associated text is the char actually produced, so prefer it over `code`.
			code = KeyCode::Char(value.text.parse().map_err(|_| ())?);
			shift = code.implies_shift();
		} else if shift && value.shifted.is_some() {
			// `Shift+1` -> `shifted = Some('!')`, so `shifted_code()` already returns `!`.
			// Recompute `shift` from the resolved shifted code, otherwise `Shift+1` would become `<S-!>` instead of `!`.
			shift = code.implies_shift();
		}
		if code == KeyCode::Null {
			return Err(());
		}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T22:30:46.076Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797546646076",
    "title": "preserve Shift when normalizing indistinguishable keys",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sxyazi-yazi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8bcefb9cacd60d2f63d0f6e121b22841b1bf5eb17182f0c27afa41e514b869e1"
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
        "Harvested/verified timestamp recorded: 2026-12-17T22:30:46.077Z"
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
  "auth_token": "7a621bc76d903351e29710aa18b077c9eaa02cb441d24cf0dbd0ec9b0dd21d94"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
