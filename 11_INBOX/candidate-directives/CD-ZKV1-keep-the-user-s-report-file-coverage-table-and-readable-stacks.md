# Candidate Directive: [CD-ZKV1] keep the user's report file, coverage table and readable stacks

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai/rtk",
  "source_url": "https://github.com/rtk-ai/rtk",
  "source_version": "15861050",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T18:03:21.565Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rtk-ai-rtk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai/rtk](https://github.com/rtk-ai/rtk) (Revision: `15861050`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T18:03:21.565Z`  
> **Learning ID**: `learn-github-rtk-ai-rtk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/cmds/js/vitest_cmd.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rtk-ai/rtk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `130a0344`: vitest): keep the user's report file, coverage table and readable stacks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/cmds/js/vitest_cmd.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                let error_message = test
                    .failure_messages
                    .iter()
                    .map(|message| without_dependency_frames(message))
                    .collect::<Vec<_>>()
                    .join("\n");
                error_message: without_dependency_frames(message),
fn without_dependency_frames(message: &str) -> String {
    let is_frame =
        |line: &str| line.starts_with(char::is_whitespace) && line.trim_start().starts_with("at ");
    let from_dependency = |line: &str| {
        line.contains("node_modules")
            || line.contains("node:internal")
            || line.trim_end().ends_with("(<anonymous>)")
    };
    if !message
        .lines()
        .any(|line| is_frame(line) && from_dependency(line))
    {
        return message.to_string();
    }
    let mut keep_one_dependency_frame = !message
        .lines()
        .any(|line| is_frame(line) && !from_dependency(line));
    message
        .lines()
        .filter(|line| {
            if !(is_frame(line) && from_dependency(line)) {
                return true;
            }
            std::mem::take(&mut keep_one_dependency_frame)
        })
        .collect::
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use crate::core::arg_tokenizer;
                let error_message = test.failure_messages.join("\n");
                error_message: message.to_string(),
    let report_file = if asks_vitest_for_usage(args) {
        None
    } else {
        tempfile::Builder::new()
            .prefix("rtk_vitest_")
            .suffix(".json")
            .tempfile()
            .map(tempfile::NamedTempFile::into_temp_path)
            .ok()
    };
    run_framework_test(
        vitest_invocation(args, report_file.as_deref()),
        report_file.as_deref(),
        verbose,
    )
}

fn asks_vitest_for_usage(args: &[String]) -> bool {
    let mut cmd = package_manager_exec("vitest");
    cmd.args(vitest_invocation(args, None).args);
    crate::core::runner::requests_help(&cmd)
    run_framework_test(jest_invocation(args), None, verbose)
fn vitest_invocation(args: &[String], report_path: Option<&Path>) -> TestInvocation {
        if let Some(path) = report_path.filter(|_| !has_explicit_vitest_output_file(args)) {
            effective.push(format!("--outputFile.json={}", path.display()));
        }
fn run_framework_test(
    invocation: TestInvocation,
    report_path: Option<&Path>,
    verbose
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `130a0344` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T18:03:21.563Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797271401563",
    "title": "keep the user's report file, coverage table and readable stacks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai/rtk",
    "source_uri": "https://github.com/rtk-ai/rtk",
    "source_version": "HEAD",
    "content_hash": "b247a6b0b514935053b3dbbde5530a4dd71f4be112a7dc7976f5d3dea82992cb"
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
        "Harvested/verified timestamp recorded: 2026-12-14T18:03:21.563Z"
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
  "auth_token": "630036f46cb560b853227b5616e49e68c0be684bf4cf627e48e03a99da5334d8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
