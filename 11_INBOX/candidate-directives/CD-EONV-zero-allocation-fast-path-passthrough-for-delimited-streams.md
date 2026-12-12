# Candidate Directive: [CD-EONV] Zero-Allocation Fast-Path Passthrough for Delimited Streams

<!-- PROVENANCE_START
{
  "source_repository": "medialab-xan-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T10:15:52.135Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-medialab-xan-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [medialab-xan-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T10:15:52.135Z`  
> **Learning ID**: `LEARN-EVO-medialab-xan-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an operation on a delimited stream (CSV/TSV/JSON-lines) projects fields without altering field encoding, unescaping quotes, or mutating delimiters, the system MUST NOT deserialize bytes into structured record types. It MUST either configure writer delimiters to match reader delimiters or pass through raw slices directly via `io::copy`.

**WHY**:
Deserializing delimited rows into record abstractions (e.g., allocating vectors of slice indices, validating UTF-8 boundaries, and re-escaping delimiters during serialization) introduces severe throughput penalties (often dropping performance from ~1.8 GB/s to ~150 MB/s per core) and saturates memory allocator arenas. By propagating delimiter metadata from the reader configuration (`rconfig.delimiter`) directly into the output writer configuration (`wconfig.delimiter`) and selecting raw byte slices without re-escaping, the system bypasses record serialization loops entirely.

**WHEN TO APPLY**:
Apply to any tabular, streaming, or delimited transform command (e.g., `select`, `drop`, `cut`, `cat`) whenever user input flags confirm that no mathematical evaluations, functional mapping, row filtering, or schema expansions (such as `--add-missing`) are active.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In CLI command runner (e.g., cmd/select.rs, cmd/drop.rs)
pub fn run_projection(args: &Args, rconfig: Config, mut wconfig: Config) -> Result<(), Box<dyn std::error::Error>> {
    // Invariant guard: verify no mutative operations are requested
    let can_fast_path = args.flag_raw && !args.flag_evaluate && !args.flag_add_missing;

    if can_fast_path {
        // Enforce delimiter identity: prevent writer from rewriting commas to tabs or vice-versa
        wconfig.delimiter = rconfig.delimiter;
    }

    let mut rdr = rconfig.simd_zero_copy_reader()?;
    let mut wtr = wconfig.simd_writer()?;

    if can_fast_path {
        let sel = rdr.select(&args.arg_selection)?;
        let mut raw_record = simd_csv::ByteRecord::new();
        
        while rdr.read_byte_record(&mut raw_record)? {
            // Forward projected slices directly without string parsing or escaping checks
            wtr.write_record(sel.select(&raw_record))?;
        }
    } else {
        // Standard slow-path: full parsing, evaluation, and schema normalization
        execute_eval_pipeline(&mut rdr, &mut wtr, args)?;
    }

    wtr.flush()?;
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Forcing all records through full string conversion and re-serialization
// regardless of whether modifications are needed.
while rdr.read_record(&mut string_record)? {
    let mut out = Vec::new();
    for idx in &selected_indices {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T10:15:52.385Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797070552384",
    "title": "Zero-Allocation Fast-Path Passthrough for Delimited Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "medialab-xan-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "734d89fe782c82218a08fefff039630200db0ba96268860e6d6f0273d3e6afed"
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
        "Harvested/verified timestamp recorded: 2026-12-12T10:15:52.386Z"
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
  "auth_token": "8bc9e12345834fa7b60a792a089ffc585f9889292a9907d37fedb512833b050f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
