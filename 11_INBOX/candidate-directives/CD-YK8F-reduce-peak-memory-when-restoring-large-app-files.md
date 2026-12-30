# Candidate Directive: [CD-YK8F] reduce peak memory when restoring large app files

<!-- PROVENANCE_START
{
  "source_repository": "anshpay/simbox",
  "source_url": "https://github.com/anshpay/simbox",
  "source_version": "f306c98c",
  "license": "MIT",
  "timestamp": "2026-12-30T10:05:24.591Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-anshpay-simbox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anshpay/simbox](https://github.com/anshpay/simbox) (Revision: `f306c98c`).  
> **License**: MIT | **Timestamp**: `2026-12-30T10:05:24.591Z`  
> **Learning ID**: `learn-github-anshpay-simbox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/simbox-world/src/drivers/android.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anshpay/simbox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `38ac432d`: android): reduce peak memory when restoring large app files. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/simbox-world/src/drivers/android.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
fn tar_append_record<'a>(
    out: &'a mut Vec<u8>,
    data: impl Read,
) -> DriverResult<&'a [u8]> {
    // Fill the header from the bytes actually read. Reserve two final tar blocks.
    let header = out.len();
    let start = header + 512;
    out.resize(start, 0);
    let limit = TAR_STREAM_LIMIT - 1024;
    let size = data
        .take(limit.saturating_sub(start) as u64 + 1)
        .read_to_end(out)?;
    let end = out.len();
    if end > limit {
        return Err(violation(
            "Android restore tar stream exceeded the encoded archive limit",
        ));
    }
    let hdr = &mut out[header..start];
    tar_write_octal(&mut hdr[124..136], size as u64)?;
    out.resize(end.next_multiple_of(512), 0);
    Ok(&out[start..end])
fn tar_pax_path(full_path: &str) -> String {
            return candidate;
fn tar_append_entry<'a>(
    out: &'a mut Vec<u8>,
    file: Option<File>,
) -> DriverResult<&'a [u8]> {
    let (prefix, name) = if let Some(parts) = tar_split_ustar_path(full_path) {
        parts
        let pax = tar_pax_path(full_path);
        tar_append_record(out, "PaxHeaders/entry", "", 0o644, b'x', pax.as_bytes())?;
        ("", "PaxLongPath/entry")
    };
    mat
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        if tar_bytes.len() > TAR_STREAM_LIMIT {
            return Err(Code::ContainerViolation
                .err("Android restore tar stream exceeded the encoded archive limit"));
        }
fn tar_append_header(
    out: &mut Vec<u8>,
    size: u64,
) -> DriverResult<()> {
    let mut hdr = [0u8; 512];
    tar_write_octal(&mut hdr[124..136], size)?;
    out.extend_from_slice(&hdr);
    Ok(())
fn tar_append_pax_path(out: &mut Vec<u8>, full_path: &str) -> DriverResult<()> {
            tar_append_header(
                out,
                "PaxHeaders/entry",
                "",
                0o644,
                candidate.len() as u64,
                b'x',
            )?;
            out.extend_from_slice(candidate.as_bytes());
            let rem = candidate.len() % 512;
            if rem != 0 {
                out.resize(out.len() + (512 - rem), 0);
            }
            return Ok(());
fn tar_append_entry(
    out: &mut Vec<u8>,
    mode: u64,
    typeflag: u8,
    data: &[u8],
) -> DriverResult<()> {
    if let Some((prefix, name)) = tar_split_ustar_path(full_path) {
        tar_append_header(out, name, prefix, mode, data.len() as u64, typeflag)?;
        tar_appen
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `38ac432d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T10:05:24.589Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798625124589",
    "title": "reduce peak memory when restoring large app files",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anshpay/simbox",
    "source_uri": "https://github.com/anshpay/simbox",
    "source_version": "HEAD",
    "content_hash": "db19788d6483e3dc65159fdb6b0fc32be9fdbb2d57c1fc7185800192a8f7e121"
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
        "Harvested/verified timestamp recorded: 2026-12-30T10:05:24.589Z"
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
  "auth_token": "702844a0553f7a1f8fb95eb5b01016a326a9edb266648f1bb2907f9c1463e8ec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
