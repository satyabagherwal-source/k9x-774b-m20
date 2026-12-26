# Candidate Directive: [CD-IX40] Security-Critical Config Freeze Before State Mutation (Approval-Boundary TOCTOU Elimination)

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T11:10:32.547Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T11:10:32.547Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an autonomous tool or CLI executes user-configured lifecycle hooks or scripts based on configuration files stored within a target repository, the system MUST resolve, parse, validate, and authorize those commands in memory as an immutable, owned data structure (`ApprovedHookPlan`) BEFORE executing any file modification, network fetch, or Git state mutation. The execution engine MUST NOT have access to the configuration loader or repository filesystem handles capable of re-reading modified configuration.

**WHY**:
In autonomous agent workflows, an operation such as `wt merge`, `git rebase`, or `git checkout` pulls incoming Git trees. If the target repository contains a malicious or modified `.config/wt.toml` in an incoming branch or rebased commit, and the execution engine resolves hooks *after* or *during* the mutation phase, an untrusted repo can silently overwrite the hook definitions and achieve Remote Code Execution (RCE) without triggering the user's interactive approval gate.

**WHEN TO APPLY**:
Apply to any CLI, workflow engine, or CI/CD runner executing project-local configuration (Git hooks, task runners, build scripts) where operations mutate the worktree before invoking subsequent lifecycle hooks (`pre-merge`, `post-merge`, `pre-remove`, `post-remove`, `post-switch`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In src/commands/hook_plan.rs
use std::path::{Path, PathBuf};
use worktrunk::config::{CommandConfig, HookSource, ProjectConfig, UserConfig};
use worktrunk::HookType;

type Selection = Vec<(HookSource, CommandConfig)>;

pub struct PlanEntry {
    pub hook_type: HookType,
    pub anchor: PathBuf,
    pub selection: Selection,
}

/// Frozen, unalterable hook execution plan.
/// This struct holds OWNED data and provides NO methods to reload from disk.
pub struct ApprovedHookPlan {
    entries: Vec<PlanEntry>,
}

pub struct HookPlanBuilder<'a> {
    entries: Vec<PlanEntry>,
    project_config: Option<&'a ProjectConfig>,
    user: &'a UserConfig,
}

impl<'a> HookPlanBuilder<'a> {
    pub fn new(project_config: Option<&'a ProjectConfig>, user: &'a UserConfig) -> Self {
        Self { entries: Vec::new(), project_config, user }
    }

    pub fn add(&mut self, anchor: &Path, hook_types: &[HookType]) -> &mut Self {
        for &hook_type in hook_types {
            let mut selection: Selection = Vec::new();
            if let Some(user_cfg) = self.user.get_hook(hook_type) {
                selection.push((HookSource::User, user_cfg.clone()));
            }
            if let Some(proj_cfg) = self.project_config.and_then(|c| c.get_hook(hook_type)) {
                selection.push((HookSource::Project, proj_cfg.clone()));

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:10:32.732Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283432732",
    "title": "Security-Critical Config Freeze Before State Mutation (Approval-Boundary TOCTOU Elimination)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty-worktrunk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7f976fb90240cb2e9b2b5c84412581a3a71109f1ebdef57950053e280b2e825c"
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
        "Harvested/verified timestamp recorded: 2026-12-26T11:10:32.733Z"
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
  "auth_token": "e64778fd698eb5140ef0b6acf63c1b751e8e8a9cbc14cc599b5ec6af2ab420fe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
