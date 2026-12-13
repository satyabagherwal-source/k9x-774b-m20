# Candidate Directive: [CD-XLDA] The Immutable Selection-Plan Pattern for Mutation-Separated Security Gates

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:26:16.395Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:26:16.395Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an operational pipeline executes user-defined or repo-controlled scripts across a state mutation boundary (e.g., checkout, merge, rebase, directory swap), the system MUST select, authorize, and snapshot the exact executable payload into an immutable data structure (`ApprovedPlan`) PRIOR to executing the mutation. The execution engine MUST NOT hold a handle to the configuration resolver and MUST NOT re-read configuration from disk post-mutation.

**WHY**:
On Git branch switches, merges, or auto-rebases, the working-tree configuration file (`.config/wt.toml`) is rewritten on disk. If an engine checks approvals at time $T_0$, applies an upstream Git merge at $T_1$, and reads the configuration file again to execute post-hooks at $T_2$, a malicious pull request or branch can silently overwrite `.config/wt.toml` with arbitrary executable commands during $T_1$. Re-reading disk state at $T_2$ results in arbitrary Remote Code Execution (RCE) that completely bypasses the security prompt at $T_0$.

**WHEN TO APPLY**:
Apply to any CLI, agent runtime, task runner, or CI/CD workflow tool that enforces user approval prompts before running scripts configured inside repository checkouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use std::sync::Arc;

#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord)]
pub enum StepSource {
    User,    // Globally trusted (~/.config)
    Project, // Untrusted repository-level (.config/wt.toml)
}

#[derive(Clone, Debug)]
pub struct FrozenCommand {
    pub name: Option<String>,
    pub template: String,
}

#[derive(Clone, Debug)]
pub struct PlannedAnchorEntry {
    pub anchor: PathBuf,
    pub source: StepSource,
    pub command: FrozenCommand,
}

/// The immutable token. Once created, no new commands can be added,
/// and no disk reads can alter the contained commands.
pub struct ApprovedHookPlan {
    entries: Arc<[PlannedAnchorEntry]>,
}

impl ApprovedHookPlan {
    pub fn empty() -> Self {
        Self { entries: Arc::new([]) }
    }

    /// Read-only iterator over frozen commands.
    pub fn planned_commands(&self) -> &[PlannedAnchorEntry] {
        &self.entries
    }
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:26:16.553Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150376553",
    "title": "The Immutable Selection-Plan Pattern for Mutation-Separated Security Gates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty-worktrunk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fdc39dc89db81e3dfcf2fb0e5c75119980e39b57e2c142ed99c56478f6d2d5f5"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:26:16.554Z"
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
  "auth_token": "694724dec5f3d357d308375838994af3e0eec897edf4a54eb717263d301164d4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
