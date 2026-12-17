# Candidate Directive: [CD-MX1I] Source-Anchor Memoization for Hierarchical Filesystem Traversal

<!-- PROVENANCE_START
{
  "source_repository": "crate-ci-typos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:52:38.804Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crate-ci-typos-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate-ci-typos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:52:38.804Z`  
> **Learning ID**: `LEARN-EVO-crate-ci-typos-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: When resolving runtime configurations across an arbitrary sequence of explicit file paths, the caching key MUST be anchored to the identifying root source (the resolved configuration file path or `None` if fallback/isolated) rather than the target file's immediate parent directory.

**WHY**:
In monorepos or multi-directory filesystems, running tools via explicit file lists (e.g., `git diff --name-only`, `pre-commit`, `find`) often yields files distributed across hundreds or thousands of leaf directories. Caching configurations by directory path causes distinct cache entries for every leaf folder. When directory configuration construction involves non-trivial allocations or compilations (such as compiling hundreds of regexes in a `GlobSet`, building custom tokenizers, or initializing dictionaries), per-directory caching causes extreme memory leaks and latency regressions (e.g., 1,000 directories inflating RSS by >3 GB and slowing execution by 60x).

**WHEN TO APPLY**:
- CLI tools, linters, formatters, and static analyzers that support per-directory configuration overrides.
- Systems that accept batched file paths and compute context by walking up the filesystem tree.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashMap;
use std::path::{Path, PathBuf};
use std::sync::Arc;

pub struct ConfigEngine {
    // Cache keyed on the ancestor directory containing the config file
    // None represents the default/isolated root configuration.
    shared_configs: HashMap<Option<PathBuf>, Arc<DirConfig>>,
    isolated: bool,
}

pub struct DirConfig {
    pub glob_set: globset::GlobSet,
    pub dictionary: CustomDict,
}

impl ConfigEngine {
    pub fn get_or_init_dir(&mut self, dir_path: &Path) -> Result<Arc<DirConfig>, ConfigError> {
        let source_key = if self.isolated {
            None
        } else {
            self.locate_ancestor_config_dir(dir_path)?
        };

        if let Some(config) = self.shared_configs.get(&source_key) {
            return Ok(Arc::clone(config));
        }

        let new_config = Arc::new(self.build_dir_config(source_key.as_deref())?);
        self.shared_configs.insert(source_key, Arc::clone(&new_config));
        Ok(new_config)
    }

    fn locate_ancestor_config_dir(&self, start: &Path) -> Result<Option<PathBuf>, ConfigError> {
        for current in start.ancestors() {
            if current.join("_typos.toml").is_file() {
                return Ok(Some(current.to_path_buf()));
            }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:52:38.978Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797497558978",
    "title": "Source-Anchor Memoization for Hierarchical Filesystem Traversal",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate-ci-typos-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "11313072d360728b9db8249d8ee944f55122f2bb9cb2a9dc48ac09390e4941be"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:52:38.978Z"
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
  "auth_token": "07489fa2f2ea3e1b6f715217461a7c4daa26bcd3c887db1c35bd211815a4562b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
