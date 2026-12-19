# Candidate Directive: [CD-2RXI] Display Rollover Rounding Invariant

<!-- PROVENANCE_START
{
  "source_repository": "clipy-recorder/clipy",
  "source_url": "https://github.com/clipy-recorder/clipy",
  "source_version": "db7cee28",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T11:28:17.382Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clipy-recorder-clipy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) (Revision: `db7cee28`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T11:28:17.382Z`  
> **Learning ID**: `learn-github-clipy-recorder-clipy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When formatting quantities into human-readable units (e.g., bytes, percentages, durations) with fixed decimal points or integer rounding, the threshold condition for upgrading to the next higher unit MUST evaluate the value **after rounding** rather than the raw numeric value. A unit progression boundary MUST NOT permit the formatted output to render as `1024 KB`, `1000 MB`, or `60.0 s`.

**WHY**:
Raw numeric checks (`bytes >= 1024 * 1024`) cause display rollover defects. A value such as `1,048,575` bytes is less than $1024^2$, but formatted to 1 decimal place (`(bytes / 1024).toFixed(1)`) yields `"1024.0 KB"`. Users see invalid representations like `1024.0 KB` instead of `1.0 MB`.

**WHEN TO APPLY**:
Any telemetry, UI display, terminal progress bar, or byte formatting routine across all languages (TypeScript, Rust, Python, Go).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Rust pattern from desktop/src-tauri/src/recording.rs
pub fn format_bytes(bytes: u64) -> String {
    const GIB: f64 = 1024.0 * 1024.0 * 1024.0;
    const MIB: f64 = 1024.0 * 1024.0;
    
    // Check both absolute cutoff AND rounded value rollover
    if bytes >= 1024 * 1024 * 1024 || (bytes as f64 / MIB).round() >= 1024.0 {
        format!("{:.1} GB", bytes as f64 / GIB)
    } else {
        format!("{:.0} MB", bytes as f64 / MIB)
    }
}
```

```typescript
// Verified TypeScript pattern from desktop/src/lib/byteSize.ts
export function formatRecordingBytes(bytes: number | null): string {
  if (bytes === null || bytes <= 0) return "0 B";
  const units = ["B", "KB", "MB", "GB"];
  let unit = 0;
  let value = bytes;
  
  while (value >= 1024 && unit < units.length - 1) {
    value /= 1024;
    unit++;
  }
  // Detect if rounding tie yields "1024.0" and roll forward one additional tier
  if (unit > 0 && value.toFixed(1) === "1024.0" && unit < units.length - 1) {
    value /= 1024;
    unit++;
  }
  return `${value.toFixed(unit === 0 ? 0 : 1)} ${units[unit]}`;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Comparing raw bytes prior to floating-point rounding
function badFormat(bytes: number): string {
  // 1,048,575 bytes passes the else branch and formats as "1024.0 KB"
  if (bytes >= 1024 * 1024 * 1024) {
    return `${(bytes / (1024 * 1024 * 1024)).toFixed(1)} GB`;
  } else if (bytes >= 1024 * 1024) {
    return `${(bytes / (1024 * 1024)).toFixed(1)} MB`;
  } else {
    return `${(bytes / 1024).toFixed(1)} KB`;
  }
}
```

**VERIFICATION METHOD**:
Unit testing edge values immediately below threshold boundaries ($2^{20}-1$, $2^{30}-1$):
```typescript
import assert from "node:assert/strict";
assert.equal(formatRecordingBytes(1024 * 1024 - 1), "1.0 MB");
assert.equal(formatRecordingBytes(1024 * 1024 * 1024 - 1), "1.0 GB");
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T11:28:17.379Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797679697379",
    "title": "Display Rollover Rounding Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "clipy-recorder/clipy",
    "source_uri": "https://github.com/clipy-recorder/clipy",
    "source_version": "HEAD",
    "content_hash": "f7f468901416ca305dcb56fe16eb5956d13f43b751236cfe5b25a454a8ac56f0"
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
        "Harvested/verified timestamp recorded: 2026-12-19T11:28:17.379Z"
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
  "auth_token": "0784331a206d90ff86628ce77a0a10d3911ead40aca1824e4bb403da08d8d097"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
