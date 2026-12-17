# Candidate Directive: [CD-UNN9] preserve Shift when normalizing indistinguishable keys

<!-- PROVENANCE_START
{
  "source_repository": "sxyazi/yazi",
  "source_url": "https://github.com/sxyazi/yazi",
  "source_version": "2e93ed7c",
  "license": "MIT",
  "timestamp": "2026-12-17T22:30:28.917Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sxyazi-yazi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sxyazi/yazi](https://github.com/sxyazi/yazi) (Revision: `2e93ed7c`).  
> **License**: MIT | **Timestamp**: `2026-12-17T22:30:28.917Z`  
> **Learning ID**: `learn-github-sxyazi-yazi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f481e9e8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T22:30:28.915Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797546628915",
    "title": "preserve Shift when normalizing indistinguishable keys",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sxyazi/yazi",
    "source_uri": "https://github.com/sxyazi/yazi",
    "source_version": "HEAD",
    "content_hash": "042b65170afc38a0c8cb26439097a63942f43ab98c9c86ed8f6745529f1b4296"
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
        "Harvested/verified timestamp recorded: 2026-12-17T22:30:28.915Z"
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
  "auth_token": "a551595c6e3bf0bf383d9a9de08eb46e32c1a24701ccfd4ae2cf50327b6df106"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
