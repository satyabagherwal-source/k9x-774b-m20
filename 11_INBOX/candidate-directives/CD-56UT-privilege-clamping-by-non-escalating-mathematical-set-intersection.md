# Candidate Directive: [CD-56UT] Privilege Clamping by Non-Escalating Mathematical Set Intersection

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/Hmbown/Codewhale",
  "source_version": "0ce734e6",
  "license": "MIT",
  "timestamp": "2026-12-16T08:51:11.477Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/Hmbown/Codewhale) (Revision: `0ce734e6`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:51:11.477Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When spawning child agents, sub-processes, or sandboxed tasks, runtime capabilities MUST be evaluated through a monotonic narrowing operator ($\text{Child} = \text{Parent} \cap \text{Preset} \cap \text{Scope}$). The granted permission profile MUST NOT exceed the parent authority along any capability axis, regardless of caller requests or role declarations.

**WHY**:
Sub-agent configuration parameters provided by LLMs or external inputs can declare arbitrary roles (such as `Builder` or `FullAccess`). If authority is derived solely from the requested role or explicit allowlist without computing the intersection against the active parent frame, an unprivileged parent (such as a read-only `Reviewer`) can escalate permissions by spawning a privileged child.

**WHEN TO APPLY**:
Apply to all hierarchical authorization models, sub-agent spawning loops, worker profiles, and container or plugin sandboxes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum FileGrant {
    None = 0,
    Read = 1,
    Write = 2,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum ShellGrant {
    None = 0,
    Inspect = 1,
    Verify = 2,
    Full = 3,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ChildGrant {
    pub files: FileGrant,
    pub shell: ShellGrant,
    pub network: bool,
    pub tools: Vec<String>,
}

impl ChildGrant {
    #[must_use]
    pub fn derive_clamped(
        parent: &ChildGrant,
        role_preset: &ChildGrant,
        explicit_tools: Option<&[String]>,
    ) -> Self {
        // Enforce monotonic non-escalation across ordered capability lattices
        let files = std::cmp::min(parent.files, role_preset.files);
        let shell = std::cmp::min(parent.shell, role_preset.shell);
        let network = parent.network && role_preset.network;

        // Tool allowlist: intersection between parent tools and role/explicit tools
        let mut tools: Vec<String> = role_preset
            .tools
            .iter()
            .filter(|t| parent.tools.contains(t))
            .cloned()
            .collect();

        if let Some(explicit) = explicit_tools {
            tools.retain(|t| explicit.contains(t));
        }

        Self {
            files,
            shell,
            network,
            tools,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Resolving permissions purely from requested role
pub fn derive_dangerous(role_preset: &ChildGrant, user_scope: Option<Vec<String>>) -> ChildGrant {
    // CRITICAL SECURITY FLAW: Ignores parent constraints entirely.
    // A read-only parent spawning a "Builder" role gets full Write/Shell access!
    ChildGrant {
        files: role_preset.files,
        shell: role_preset.shell,
        network: role_preset.network,
        tools: user_scope.unwrap_or_else(|| role_preset.tools.clone()),
    }
}
```

**VERIFICATION METHOD**:
Property-based fuzzing with `proptest`: For any arbitrary `ParentGrant` and `ChildRequest`, assert that:
$$\forall c \in \text{DerivedCapabilities}: c_{\text{child}} \le c_{\text{parent}}$$

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:51:11.476Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411071476",
    "title": "Privilege Clamping by Non-Escalating Mathematical Set Intersection",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/Hmbown/Codewhale",
    "source_version": "HEAD",
    "content_hash": "d9b3a3ef133d04601888f5087896b64e30a6cb1fca4241544209ed48808318b3"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:51:11.476Z"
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
  "auth_token": "fedf055c2488e264a291f580390317ecf210d057b932b700e254e61ba97bce20"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
