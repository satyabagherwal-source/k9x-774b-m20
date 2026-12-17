# Candidate Directive: [CD-0PSD] Screen Synchronization and Terminal Output Buffer Inversion

<!-- PROVENANCE_START
{
  "source_repository": "restatedev-restate-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:07:23.326Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-restatedev-restate-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [restatedev-restate-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:07:23.326Z`  
> **Learning ID**: `LEARN-EVO-restatedev-restate-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Interactive CLI terminal renderers **MUST** trap standard library output streams (`stdout`/`stderr`) into an isolated thread-safe in-memory memory pipe during interactive alternate-screen updates, compute differential hashes of the fully composited view, and output the rendered content strictly between `BeginSynchronizedUpdate` and `EndSynchronizedUpdate` boundary fences.

**WHY**:
Interactive terminal emulators experience visual tearing, flickering, and cursor drift when asynchronous logs, panic hooks, or partial CLI prints bleed into standard file descriptors while alternate-screen rendering loops execute. Without synchronized update barriers (DCS/CSI 2026), terminal multiplexers render intermediate frames, causing cursor desynchronization and tearing.

**WHEN TO APPLY**:
Terminal user interfaces (TUIs), terminal live dashboards, long-lived dev tunnels, or monitoring CLIs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from cli/src/commands/cloud/tunnel/renderer.rs

use std::hash::Hasher;
use std::io::Write;
use std::sync::atomic::{AtomicU64, Ordering};
use crossterm::{
    execute, queue,
    cursor::{MoveTo, Hide, SavePosition},
    terminal::{
        BeginSynchronizedUpdate, EndSynchronizedUpdate, 
        Clear, ClearType, EnterAlternateScreen, DisableLineWrap
    },
};

pub struct TerminalRenderer {
    last_frame_hash: AtomicU64,
}

impl TerminalRenderer {
    pub fn init() -> std::io::Result<Self> {
        // Enforce alternate screen entry and disable line wrap to maintain rigid boundaries
        queue!(
            std::io::stdout(),
            SavePosition,
            EnterAlternateScreen,
            DisableLineWrap,
            Hide
        )?;
        Ok(Self {
            last_frame_hash: AtomicU64::new(0),
        })
    }

    pub fn render_frame(&self, frame_buffer: &str) -> std::io::Result<()> {
        // 1. Calculate structural hash across the entire target string
        let mut hasher = std::collections::hash_map::DefaultHasher::new();
        hasher.write(frame_buffer.as_bytes());
        hasher.write_u8(0xFF);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:07:23.532Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494843532",
    "title": "Screen Synchronization and Terminal Output Buffer Inversion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "restatedev-restate-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b22a26ed7cbb5e6418d76fb699010bc6a75d4ccdad74d14449cf005ec4071b28"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:07:23.532Z"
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
  "auth_token": "0739b27ae665e8fd4096a0a71b9ce3daa5a4993811f896347fa5eab83f8a48a3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
