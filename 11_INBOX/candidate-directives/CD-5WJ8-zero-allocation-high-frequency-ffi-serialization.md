# Candidate Directive: [CD-5WJ8] Zero-Allocation High-Frequency FFI Serialization

<!-- PROVENANCE_START
{
  "source_repository": "kuddev-pebrel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:31:01.619Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuddev-pebrel-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuddev-pebrel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:31:01.619Z`  
> **Learning ID**: `LEARN-EVO-kuddev-pebrel-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When crossing a high-frequency FFI boundary (e.g., JNI, WASM, Native C ABI) to transfer structured tabular or grid data (e.g., terminal cells, frame metadata, dirty rects), the implementation **MUST NOT** instantiate managed objects per unit cell. The runtime **MUST** pack cell metrics, formatting styles, and coordinates into a flat, pre-allocated contiguous primitive array (`int32_t[]`), with associated text passed as a single bulk UTF-16 string and cell index offsets.

**WHY**:
Instantiating managed runtime objects (e.g., JVM `Cell`, Lua `table`, Python `tuple`) for every terminal cell in an 80x24 to 400x200 grid at 60–120 FPS causes catastrophic garbage collection pressure, thread suspension (Stop-The-World GC pauses), and severe cache locality degradation across the native boundary.

**WHEN TO APPLY**:
Apply to all cross-language bridges (Rust-to-Node, C++-to-JVM, Go-to-C) delivering terminal grids, vector canvas data, time-series arrays, or network packet frames.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// mobile/android/ghostty/src/main/cpp/render.cpp
// Flatten 6 metadata properties per cell into a single contiguous int array:
// cell[0] = text_offset_start
// cell[1] = text_length
// cell[2] = cell_width (0 = zero-width/trail, 1 = narrow, 2 = wide)
// cell[3] = argb foreground color
// cell[4] = argb background color
// cell[5] = style bitmask (bold | italic | underline | strikethrough | faint | invisible)

std::vector<jchar> text;
std::vector<jint> cells(columns * 6);
int x = 0;

while (ghostty_render_state_row_cells_next(state->cells)) {
    // ... calculate styles and graphemes ...
    const int start = text.size();
    for (auto codepoint : codepoints) {
        append_utf16(text, codepoint);
    }
    
    auto* cell = cells.data() + x * 6;
    cell[0] = start;
    cell[1] = text.size() - start;
    cell[2] = cell_width;
    cell[3] = argb(foreground);
    cell[4] = argb(background);
    cell[5] = (style.bold ? 1 : 0) | (style.italic ? 2 : 0) | (style.underline ? 4 : 0) |
              (style.strikethrough ? 8 : 0) | (style.faint ? 16 : 0) | (style.invisible ? 32 : 0);
    ++x;
}

// Single bulk JNI allocation per row rather than N allocations per cell
auto row_text = env->NewString(text.data(), text.size());
auto row_cells = env->NewIntArray(cells.size());
env->SetIntArrayRegion(row_cells, 0, cells.size(), cells.data());
auto row = env->NewObject(row_class, constructor, row_text, row_cells);
env->SetObjectArrayElement(output_rows, y, row);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:31:01.732Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796549461732",
    "title": "Zero-Allocation High-Frequency FFI Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kuddev-pebrel-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a35c840bb57fc357ed4b083f7d7eb70250d7acd25698099c3d18f601b5c8b446"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-06T09:31:01.733Z"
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
  "auth_token": "7102a816cda2558ecf08622bfd8a4acd64d86ef4fdf425d229d6abc359277b23"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
