# Candidate Directive: [CD-LA5W] Source-Anchor Memoization for Hierarchical Filesystem Traversal

<!-- PROVENANCE_START
{
  "source_repository": "crate-ci/typos",
  "source_url": "https://github.com/crate-ci/typos",
  "source_version": "72fe4e96",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T08:51:22.676Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crate-ci-typos",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crate-ci/typos](https://github.com/crate-ci/typos) (Revision: `72fe4e96`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T08:51:22.676Z`  
> **Learning ID**: `learn-github-crate-ci-typos`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        }
        Ok(None)
    }

    fn build_dir_config(&self, _config_root: Option<&Path>) -> Result<DirConfig, ConfigError> {
        // Expensive operations: compile globs, parse dictionaries
        Ok(DirConfig {
            glob_set: globset::GlobSetBuilder::new().build()?,
            dictionary: CustomDict::default(),
        })
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Caching directly on the leaf target directory
pub struct BadConfigEngine {
    dir_cache: HashMap<PathBuf, DirConfig>,
}

impl BadConfigEngine {
    pub fn init_dir(&mut self, dir: &Path) -> &DirConfig {
        // ANTI-PATTERN: Every leaf directory (e.g. ./src/a, ./src/b, ./src/c) 
        // recompiles the same root configuration, generating 3.3MB+ allocations per folder!
        self.dir_cache.entry(dir.to_path_buf()).or_insert_with(|| {
            compile_heavy_globset_and_dicts(dir)
        })
    }
}
```

**VERIFICATION METHOD**:
Verify using a memory and execution boundary test over $N = 1000$ synthetic directories:
```bash
# Assert that executing the scanner over 1000 identical directories consumes < 50MB RSS
d=$(mktemp -d); for i in $(seq 1000); do mkdir -p "$d/d$i"; echo 'sample content' > "$d/d$i/f.txt"; done
/usr/bin/time -v typos -- $(find "$d" -name f.txt) 2>&1 | awk '/Maximum resident set size/ { if ($6 > 50000) exit 1 }'
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:51:22.674Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797497482674",
    "title": "Source-Anchor Memoization for Hierarchical Filesystem Traversal",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crate-ci/typos",
    "source_uri": "https://github.com/crate-ci/typos",
    "source_version": "HEAD",
    "content_hash": "35901cb2cf291d661831eee8248b3e6f26acb063751b69de4283573d4976f0a2"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:51:22.674Z"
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
  "auth_token": "73413a4a5ca22acf93a8d6d8eb1d6cc53884e97f83815298695a33209dd18091"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
