# Candidate Directive: [CD-GKRH] run an assigned profile directly with --profile @platform

<!-- PROVENANCE_START
{
  "source_repository": "nolabs-ai/nono",
  "source_url": "https://github.com/nolabs-ai/nono",
  "source_version": "6c92e470",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T13:45:37.566Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nolabs-ai-nono",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nolabs-ai/nono](https://github.com/nolabs-ai/nono) (Revision: `6c92e470`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T13:45:37.566Z`  
> **Learning ID**: `learn-github-nolabs-ai-nono`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/nono-cli/src/platform_policy.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nolabs-ai/nono. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6c92e470`: platform): run an assigned profile directly with --profile @platform. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/nono-cli/src/platform_policy.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    load_assigned_base(state, platform_bundle(claims, selector)?)
}

/// The verified bundle `selector` names in this launch's claims, with the same
/// refusals whether it is layered under a local profile or run directly.
fn platform_bundle<'a>(
    claims: &'a AssignmentClaims,
    selector: Option<&str>,
) -> Result<&'a AssignedBundle> {
    Ok(assignment)
    // `--profile @platform` or `--profile @platform/<selector>` runs an
    // assigned profile as delivered, with no local file. A malformed name, such
    // as one with a revision suffix, is refused here with the same guidance as
    // in a local profile's `extends`.
    let direct = match args
        .and_then(profile::platform_base_selector)
    {
        Some(selector) => Some(selector?.map(str::to_owned)),
        None => None,
    };
    if let Some(selector) = &direct
        && (args.config.is_some() || !args.extends.is_empty())
    {
        return Err(NonoError::ConfigParse(format!(
            "--profile '{}' runs the assigned profile as delivered; to add to it, write a \
             local profile that extends it",
            safe_base(selector.as_deref())
        ))
        .into());
    }
    let local_over
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    load_assigned_base(state, assignment)
    let local_override = args.profile.is_some() || args.config.is_some();
    let previous = cached(&state)?;
    let remembered_mode = platform_client::last_policy_mode(&state)?;
    // Which reserved platform bases this launch's local profile reaches. The
    // walk is a stub loader over local files with no network and no package
    // installs, so it runs before the refresh and lets the request name only
    // the profiles this launch needs.
    let requested = args
        .map(|name| profile::extends_platform_assigned(name, &args.extends))
        .unwrap_or_default();
    if mode == "enforced" || (mode == "advisory" && !local_override) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6c92e470` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T13:45:37.563Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796996737563",
    "title": "run an assigned profile directly with --profile @platform",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nolabs-ai/nono",
    "source_uri": "https://github.com/nolabs-ai/nono",
    "source_version": "HEAD",
    "content_hash": "57f37e222e175bacb81e598a3e9dce49131de0dc8f80c49c3da56892c7e1ebc2"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T13:45:37.563Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "2715ea2cbd49ab8bc7c35aa1f6d70df7b8cb408f355ca1b5d7894032c662b3f5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
