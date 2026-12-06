# Candidate Directive: [CD-5T8Y] Zero-Allocation High-Frequency FFI Serialization

<!-- PROVENANCE_START
{
  "source_repository": "Kuddev/pebrel",
  "source_url": "https://github.com/Kuddev/pebrel",
  "source_version": "b7524360",
  "license": "GPL-3.0",
  "timestamp": "2026-12-06T09:30:57.490Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kuddev-pebrel",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kuddev/pebrel](https://github.com/Kuddev/pebrel) (Revision: `b7524360`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-06T09:30:57.490Z`  
> **Learning ID**: `learn-github-kuddev-pebrel`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

// Explicitly free local refs inside the loop to avoid local JNI reference table overflow
env->DeleteLocalRef(row);
env->DeleteLocalRef(row_text);
env->DeleteLocalRef(row_cells);
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Generating individual cell instances inside JNI/FFI
for (int y = 0; y < rows; y++) {
    for (int x = 0; x < cols; x++) {
        // Triggers thousands of micro-allocations per frame; causes Dalvik/ART GC thrashing!
        row.cells[x] = new Cell(nativeGetText(handle, x, y), 
                                nativeGetFg(handle, x, y), 
                                nativeGetBg(handle, x, y), 
                                nativeGetStyle(handle, x, y));
    }
}
```

**VERIFICATION METHOD**:
Profile via Android Studio Profiler or Valgrind Massif: verify JVM local heap allocation rate remains $<10\text{ KB/sec}$ during continuous terminal scrolling at 120 FPS. Run `grep -n "NewObject" render.cpp` to ensure no object creation exists within the column cell iteration loop.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:30:57.488Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796549457488",
    "title": "Zero-Allocation High-Frequency FFI Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kuddev/pebrel",
    "source_uri": "https://github.com/Kuddev/pebrel",
    "source_version": "HEAD",
    "content_hash": "376280e0ab185c17a63aed72f513dbce5bdc068a4e619bff342b1083afb70d17"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:30:57.488Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "0736726ecb1d2f4bc1d70f742e6191e526aaa3659e48c0a8b9b8ef25d4456cd7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
