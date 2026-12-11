# Candidate Directive: [CD-J0E6] Guarded Recursive Context Transclusion with Anti-Escape Sandboxing

<!-- PROVENANCE_START
{
  "source_repository": "kuberwastaken-claurst-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T10:03:34.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuberwastaken-claurst-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuberwastaken-claurst-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T10:03:34.043Z`  
> **Learning ID**: `LEARN-EVO-kuberwastaken-claurst-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
File transclusion engines (e.g., `@include`, markdown imports, template references) resolving recursive content MUST enforce three absolute bounds:
1. Path canonicalization MUST reject any symlink or relative path that resolves outside the designated root directory boundary.
2. Cycle detection MUST be tracked using canonical filesystem paths (`HashSet<PathBuf>`), NOT unparsed input strings.
3. Recursion depth MUST be capped by an explicit threshold (e.g., $\le 10$), and individual file payloads MUST be bounded by an explicit byte ceiling before parsing (e.g., $\le 40\text{ KB}$).

**WHY**:
Without canonical path verification, malicious repositories can drop symlinks (`@include link.md` where `link.md -> ~/.ssh/id_rsa` or `/etc/passwd`) or directory traversal tokens (`@include ../../../etc/shadow`), causing local file inclusion (LFI) during agent prompt generation. String-based cycle detection fails against alternate path aliases, hard links, or varying relative paths leading to the same file, resulting in stack overflow through infinite recursion.

**WHEN TO APPLY**:
Any compiler, static analyzer, agent prompt assembler, or dynamic documentation generator processing file transclusions or markdown expansions from workspace directories.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashSet;
use std::path::{Path, PathBuf};

pub const MAX_INCLUDE_DEPTH: usize = 10;
pub const MAX_INCLUDE_BYTES: u64 = 40 * 1024; // 40 KiB

pub fn safe_expand_includes(
    content: &str,
    base_dir: &Path,
    boundary_root: &Path,
    visited_canonical_paths: &mut HashSet<PathBuf>,
    current_depth: usize,
) -> Result<String, String> {
    if current_depth >= MAX_INCLUDE_DEPTH {
        return Ok("<!-- [Error: Max transclusion depth exceeded] -->\n".to_string());
    }

    let canonical_root = boundary_root
        .canonicalize()
        .map_err(|e| format!("Failed to canonicalize root: {}", e))?;

    let mut output = String::with_capacity(content.len());

    for line in content.lines() {
        let trimmed = line.trim();
        let Some(path_literal) = trimmed.strip_prefix("@include ") else {
            output.push_str(line);
            output.push('\n');
            continue;
        };

        let target_str = path_literal.trim();
        let raw_target_path = if let Some(stripped) = target_str.strip_prefix("~/") {
            let Some(home) = dirs::home_dir() else {
                output.push_str("<!-- [Include Error: Home directory not found] -->\n");

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T10:03:34.205Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796983414205",
    "title": "Guarded Recursive Context Transclusion with Anti-Escape Sandboxing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kuberwastaken-claurst-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "81044c3554162bb062792ef9bcbcb0db3ef2130c840ee71dfec77e8eb262c7ff"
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
        "Harvested/verified timestamp recorded: 2026-12-11T10:03:34.205Z"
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
  "auth_token": "06a1751cd1a4b086c783fb7f188a8a6fb2a357dda6115335cc0acb877e56127c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
