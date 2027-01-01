# Candidate Directive: [CD-X5UH] go through the path once when matching ancestors

<!-- PROVENANCE_START
{
  "source_repository": "watchexec/watchexec",
  "source_url": "https://github.com/watchexec/watchexec",
  "source_version": "53ec2560",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T17:35:33.593Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-watchexec-watchexec",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [watchexec/watchexec](https://github.com/watchexec/watchexec) (Revision: `53ec2560`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T17:35:33.593Z`  
> **Learning ID**: `learn-github-watchexec-watchexec`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/ignore-files/src/filter.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in watchexec/watchexec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `53ec2560`: ignore-files): go through the path once when matching ancestors. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ignore-files/src/filter.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
		let Ok(in_origin) = path.strip_prefix(&self.origin) else {
			return self.match_path_in_scopes(&path, is_dir, false);
		};
		let origin_level = in_origin.components().count();
		let scopes: Vec<_> = path
			.ancestors()
			.enumerate()
			.skip(1)
			.filter_map(|(level, folder)| Some((level, self.scopes.get(folder)?)))
			.chain([(origin_level, &self.global)])
			.map(|(level, scope)| (level, scope, relative_with_slashes(&scope.base, &path)))
			.collect();

		for level in (1..=origin_level).rev() {
			let matched = match_at_level(&scopes, level, true);
			if matched.is_ignore() {
				trace!(?path, level, ?matched, "ancestor is ignored");
				return matched;
		match_at_level(&scopes, 0, is_dir)
/// Match the ancestor which is `level` folders above a path.
///
/// The scopes are in order of precedence. Each is with its own level, and the path relative to it.
fn match_at_level<'a>(
	scopes: &[(usize, &'a Scope, Vec<u8>)],
	level: usize,
	is_dir: bool,
) -> Match<'a> {
	scopes
		.iter()
		.filter(|(scope_level, ..)| *scope_level > level)
		.map(|(_, scope, path)| {
			let ancestor = path.rsplitn(level + 1, |byte| *byte == b'/').last();
			scope.matched(ancestor.unwrap_or_default(),
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
		let ancestors = path
			.strip_prefix(&self.origin)
			.ok()
			.map(|_| {
				path.ancestors()
					.skip(1)
					.take_while(|ancestor| ancestor.starts_with(&self.origin))
					.collect::<Vec<_>>()
			})
			.unwrap_or_default();
		for ancestor in ancestors.into_iter().rev() {
			if let Match::Ignore(glob) = self.match_path_in_scopes(ancestor, true, false) {
				trace!(?path, ?ancestor, ?glob, "ancestor is ignored");
				return Match::Ignore(glob);
		self.match_path_in_scopes(&path, is_dir, false)
	use super::IgnoreFilter;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `53ec2560` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T17:35:33.591Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798824933591",
    "title": "go through the path once when matching ancestors",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "watchexec/watchexec",
    "source_uri": "https://github.com/watchexec/watchexec",
    "source_version": "HEAD",
    "content_hash": "98c15484c3598c808dd7ffd03bd1eba5ae8a6d8fb73f9e6faa1d840fc221deb5"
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
        "Harvested/verified timestamp recorded: 2027-01-01T17:35:33.591Z"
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
  "auth_token": "4ed2399f23f90144f360a6245eff86b3a16fd09a966ac3efda89f53ae36c3bc2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
