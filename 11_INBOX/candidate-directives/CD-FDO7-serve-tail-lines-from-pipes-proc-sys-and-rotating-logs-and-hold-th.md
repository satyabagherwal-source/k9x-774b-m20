# Candidate Directive: [CD-FDO7] serve --tail-lines from pipes, /proc, /sys and rotating logs, and hold th

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai/rtk",
  "source_url": "https://github.com/rtk-ai/rtk",
  "source_version": "33b7d8bb",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T10:49:49.303Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rtk-ai-rtk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai/rtk](https://github.com/rtk-ai/rtk) (Revision: `33b7d8bb`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T10:49:49.303Z`  
> **Learning ID**: `learn-github-rtk-ai-rtk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/cmds/system/read.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rtk-ai/rtk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e9ce3ddb`: read): serve --tail-lines from pipes, /proc, /sys and rotating logs, and hold the tail once. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/cmds/system/read.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// The last `n` lines of `file`. A regular file is read backward from the end in
/// [`READ_CHUNK`] pieces until the `n`th newline from the end has been seen, so memory is
/// bounded by the tail content plus one chunk instead of the file size. Returns bytes, matching
/// [`tail_window`] byte-for-byte on every shape -- CRLF endings and an unterminated final line
/// included.
    let context = || format!("Failed to read file: {}", file.display());
    let mut handle = fs::File::open(file).with_context(context)?;
    let metadata = handle.metadata().with_context(context)?;
    // The reported length can be wrong (`/proc` says 0, `/sys` says a full page) or go stale
    // while a log is being rotated, and a pipe has none. So the backward read is only an
    // attempt: whatever it cannot serve is read through and windowed in memory.
    if metadata.is_file() && metadata.len() > 0 {
        if let Ok(tail) = read_tail_lines_from(&mut handle, metadata.len(), n) {
            return Ok(tail);
        }
        handle.rewind().with_context(context)?;
    }
    let mut bytes = Vec::new();
    handle.read_to_end(&mut bytes).with_context(context)?;
    Ok(tail_window(&bytes, n).to_vec())

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// The last `n` lines of `file`, read backward from the end in [`READ_CHUNK`] pieces and
/// stopped once the `n`th newline from the end has been seen, so memory is bounded by the tail
/// content plus one chunk instead of the file size. Returns bytes, matching [`tail_window`]
/// byte-for-byte on every shape -- CRLF endings and an unterminated final line included.
    let mut handle =
        fs::File::open(file).with_context(|| format!("Failed to read file: {}", file.display()))?;
    let metadata = handle
        .metadata()
        .with_context(|| format!("Failed to read file: {}", file.display()))?;
    // A regular file is seekable and has a meaningful length. Anything else (a FIFO, a
    // character device) is not, and the whole-file read this replaces still had to work
    // there, so read it through and window it in memory.
    if !metadata.is_file() {
        let mut bytes = Vec::new();
        handle
            .read_to_end(&mut bytes)
            .with_context(|| format!("Failed to read file: {}", file.display()))?;
        return Ok(tail_window(&bytes, n).to_vec());
    }
    read_tail_lines_from(&mut handle, metadata.len(), n)
        .with_context(|| format!("Fa
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e9ce3ddb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T10:49:49.302Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798800589302",
    "title": "serve --tail-lines from pipes, /proc, /sys and rotating logs, and hold th",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rtk-ai/rtk",
    "source_uri": "https://github.com/rtk-ai/rtk",
    "source_version": "HEAD",
    "content_hash": "152948037711dd9519046e277d30a02f55887ba5b5548108c4260ceb6987880f"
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
        "Harvested/verified timestamp recorded: 2027-01-01T10:49:49.302Z"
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
  "auth_token": "bfaedf3a297ebbb005eae33af77c8fc912e94990ed28e6ff8730afc30138ff21"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
