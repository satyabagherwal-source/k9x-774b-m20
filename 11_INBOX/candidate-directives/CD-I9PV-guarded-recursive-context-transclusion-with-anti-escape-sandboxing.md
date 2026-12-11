# Candidate Directive: [CD-I9PV] Guarded Recursive Context Transclusion with Anti-Escape Sandboxing

<!-- PROVENANCE_START
{
  "source_repository": "Kuberwastaken/claurst",
  "source_url": "https://github.com/Kuberwastaken/claurst",
  "source_version": "30f41829",
  "license": "GPL-3.0",
  "timestamp": "2026-12-11T10:02:59.635Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kuberwastaken-claurst",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) (Revision: `30f41829`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-11T10:02:59.635Z`  
> **Learning ID**: `learn-github-kuberwastaken-claurst`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                continue;
            };
            home.join(stripped)
        } else if Path::new(target_str).is_absolute() {
            PathBuf::from(target_str)
        } else {
            base_dir.join(target_str)
        };

        // Resolve all symlinks, relative segments (..), and aliases
        let canonical_target = match raw_target_path.canonicalize() {
            Ok(p) => p,
            Err(_) => {
                output.push_str(&format!("<!-- [Include Error: File '{}' not found] -->\n", target_str));
                continue;
            }
        };

        // Invariant 1: Root Boundary Containment Check
        if !canonical_target.starts_with(&canonical_root) {
            output.push_str(&format!(
                "<!-- [Security Violation: '{}' escapes boundary root '{}'] -->\n",
                target_str,
                boundary_root.display()
            ));
            continue;
        }

        // Invariant 2: Circular Dependency Protection via Canonical Set
        if visited_canonical_paths.contains(&canonical_target) {
            output.push_str(&format!("<!-- [Recursion Guard: Cycle on '{}'] -->\n", target_str));
            continue;
        }

        // Invariant 3: Single-File Byte Quota Check
        match std::fs::metadata(&canonical_target) {
            Ok(meta) => {
                if meta.len() > MAX_INCLUDE_BYTES {
                    output.push_str(&format!(
                        "<!-- [Quota Exceeded: '{}' is {} bytes (max {})] -->\n",
                        target_str, meta.len(), MAX_INCLUDE_BYTES
                    ));
                    continue;
                }
            }
            Err(_) => {
                output.push_str(&format!("<!-- [Include Error: Cannot read metadata for '{}'] -->\n", target_str));
                continue;
            }
        }

        let raw_data = match std::fs::read_to_string(&canonical_target) {
            Ok(s) => s,
            Err(_) => {
                output.push_str(&format!("<!-- [Include Error: Unreadable file '{}'] -->\n", target_str));
                continue;
            }
        };

        let next_base_dir = canonical_target.parent().unwrap_or(boundary_root).to_path_buf();
        visited_canonical_paths.insert(canonical_target.clone());

        let recursive_expansion = safe_expand_includes(
            &raw_data,
            &next_base_dir,
            boundary_root,
            visited_canonical_paths,
            current_depth + 1,
        )?;

        output.push_str(&recursive_expansion);
        output.push('\n');
    }

    Ok(output)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: String-based path handling and unconstrained recursion.
// Allows symlink exfiltration of /etc/shadow, /root/.ssh, and causes memory exhaustion.
pub fn bad_transclude(content: &str, dir: &Path, seen: &mut Vec<String>) -> String {
    let mut out = String::new();
    for line in content.lines() {
        if line.starts_with("@include ") {
            let rel = line.replace("@include ", "").trim().to_string();
            if seen.contains(&rel) { continue; } // FAILS: "a/../b.md" != "b.md"
            seen.push(rel.clone());
            // DANGER: Never checks canonical root containment!
            let path = dir.join(rel);
            let sub = std::fs::read_to_string(path).unwrap_or_default();
            out.push_str(&bad_transclude(&sub, dir, seen)); // DANGER: Unbounded recursion depth
        }
    }
    out
}
```

**VERIFICATION METHOD**:
Construct unit and fuzzing tests:
1. Symlink escape test: Create a symlink pointing to an isolated directory outside the root; verify it emits a security violation comment.
2. Direct cyclic recursion: Create `A.md` including `B.md`, and `B.md` including `A.md`; assert termination within $O(V+E)$ steps without stack overflow.
3. Exhaustive depth test: Chain 15 nested includes; assert execution cuts off at depth 10.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T10:02:59.634Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796983379634",
    "title": "Guarded Recursive Context Transclusion with Anti-Escape Sandboxing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kuberwastaken/claurst",
    "source_uri": "https://github.com/Kuberwastaken/claurst",
    "source_version": "HEAD",
    "content_hash": "acfb63f7df4aa64c8d814c50113b8ef903ead8c52ce8aee0ead66af09759cc60"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T10:02:59.634Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ff7eb3f5ca8643defd9996eaaabbe8cbf096c4cb9943d34571d9968206607526"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
