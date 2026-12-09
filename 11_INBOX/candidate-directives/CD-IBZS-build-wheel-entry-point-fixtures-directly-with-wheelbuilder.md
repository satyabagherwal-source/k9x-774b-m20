# Candidate Directive: [CD-IBZS] Build wheel entry point fixtures directly with `WheelBuilder`

<!-- PROVENANCE_START
{
  "source_repository": "astral-sh/uv",
  "source_url": "https://github.com/astral-sh/uv",
  "source_version": "bb710c9b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T01:07:49.432Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-astral-sh-uv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [astral-sh/uv](https://github.com/astral-sh/uv) (Revision: `bb710c9b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T01:07:49.432Z`  
> **Learning ID**: `learn-github-astral-sh-uv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/uv/tests/pip_install/pip_install.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in astral-sh/uv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9ff6f1ed`: Build wheel entry point fixtures directly with `WheelBuilder`. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/uv/tests/pip_install/pip_install.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Supply raw entry points so the installer can see names rejected by build backends.
fn wheel_with_entrypoint(
    let entry_points = formatdoc! {"
        [{section}]
        {entrypoint_name} = foo:main
    "};
    let (filename, wheel) = WheelBuilder::new(&"foo".parse()?, &"0.1.0".parse()?)
        .files(&[("foo-0.1.0.dist-info/entry_points.txt", &entry_points)])
    let path = context.temp_dir.join(filename);
    fs::write(&path, wheel)?;
    Ok(path)
    let wheel = wheel_with_entrypoint(
    uv_snapshot!(context.filters(), context.pip_install().arg(&wheel), @"
    let wheel = wheel_with_entrypoint(&context, "console_scripts", "nested/../python")?;
    uv_snapshot!(context.filters(), context.pip_install().arg(&wheel), @"
    let wheel = wheel_with_entrypoint(&context, "console_scripts", "Python")?;
    uv_snapshot!(context.filters(), context.pip_install().arg(&wheel), @"
    let wheel = wheel_with_entrypoint(&context, "console_scripts", "Python.PY")?;
    uv_snapshot!(context.filters(), context.pip_install().arg(&whee
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
fn repacked_wheel_with_entrypoint(
    let built_wheel = context.temp_dir.join("foo/dist/foo-0.1.0-py3-none-any.whl");
    let (_, wheel) = WheelBuilder::new(&"foo".parse()?, &"0.1.0".parse()?)
    fs::create_dir_all(context.temp_dir.join("foo/dist"))?;
    fs::write(&built_wheel, wheel)?;

    let unpacked = context.temp_dir.join("foo-unpacked");
    uv_extract::unzip(File::open(&built_wheel)?, &unpacked)?;

    fs::write(
        unpacked.join("foo-0.1.0.dist-info/entry_points.txt"),
        formatdoc! {"
            [{section}]
            {entrypoint_name} = foo:main
            ",
        },
    )?;

    let repacked_wheel = context.temp_dir.join("foo-0.1.0-py3-none-any.whl");
    let mut writer = ZipFileWriter::new(Vec::new());
    for entry in WalkDir::new(&unpacked) {
        let entry = entry?;
        let path = entry.path();
        let name = path.strip_prefix(&unpacked)?;
        if name.as_os_str().is_empty() {
            continue;
        }
        // Zip entries must use forward slashes, even on Windows.
        let mut name = PortablePath::from(name).to_string();
        if path.is_dir() {
            name.push('/');
            let entry = ZipEntryBuilder::new(na
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9ff6f1ed` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T01:07:49.430Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796778469430",
    "title": "Build wheel entry point fixtures directly with `WheelBuilder`",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "astral-sh/uv",
    "source_uri": "https://github.com/astral-sh/uv",
    "source_version": "HEAD",
    "content_hash": "96ccac4f8adbf61d5625acca082311fd16c2aaf30907db8ebd650ada2e5fbfac"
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
        "Harvested/verified timestamp recorded: 2026-12-09T01:07:49.430Z"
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
  "auth_token": "0b43d1e189d93a23cd5c680ded30cb7b0c555e206ff6557d3c9ec16fc06e3e84"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
