# Candidate Directive: [CD-TLC8] Lattice-Bounded Non-Escalating Child Grant Invariant

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/Hmbown/Codewhale",
  "source_version": "5ebe5dbf",
  "license": "MIT",
  "timestamp": "2026-12-13T09:47:08.744Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/Hmbown/Codewhale) (Revision: `5ebe5dbf`).  
> **License**: MIT | **Timestamp**: `2026-12-13T09:47:08.744Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an autonomous process, subagent, or delegated subsystem requests execution permissions, process authority, or filesystem scopes, the runtime MUST compute the granted authority exclusively through a monotonic algebraic intersection (`parent_profile.intersect(requested_child_profile)`) and ordered enum minimum (`min_with`). A child authority component MUST NEVER evaluate to a state more permissive than its immediate parent's active grant.

**WHY**:
Without monotonic intersection, dynamically spawned subagents, MCP tool invocations, or recursive worker processes can inadvertently regain escalated privileges (such as raw shell execution, arbitrary network fetch, or mutating filesystem writes) if the prompt, an external tool configuration, or an untrusted agent profile requests default or elevated settings.

**WHEN TO APPLY**:
Apply in any multi-agent harness, container spawner, RPC sandbox, plugin runner, or hierarchical execution model where sub-tasks inherit or negotiate runtime capabilities.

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
    Inspect = 1, // Read-only commands verified by AST classifier
    Verify = 2,  // Hardcoded workspace test/check tooling
    Full = 3,    // Arbitrary shell grammar
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct PermissionSet {
    pub write: bool,
    pub network: bool,
}

impl PermissionSet {
    #[must_use]
    pub fn intersect(self, other: Self) -> Self {
        Self {
            write: self.write && other.write,
            network: self.network && other.network,
        }
    }
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ChildGrant {
    pub files: FileGrant,
    pub shell: ShellGrant,
    pub permissions: PermissionSet,
    pub spawn_depth_remaining: usize,
}

impl ChildGrant {
    /// Pure, non-escalating grant resolution:
    /// Guaranteed: result <= parent on every discrete capability axis.
    #[must_use]
    pub fn derive_child(&self, requested: &ChildGrant) -> Result<Self, &'static str> {
        if self.spawn_depth_remaining == 0 {
            return Err("Delegation depth ceiling reached; spawn rejected");
        }

        Ok(Self {
            files: self.files.min(requested.files),
            shell: self.shell.min(requested.shell),
            permissions: self.permissions.intersect(requested.permissions),
            spawn_depth_remaining: self.spawn_depth_remaining.saturating_sub(1),
        })
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Default fallback or union assignment allows child escalation
impl ChildGrant {
    pub fn derive_unsafe(&self, requested: &ChildGrant) -> Self {
        Self {
            // BUG: If child requests Full, it overrides parent's Inspect/None
            shell: requested.shell,
            // BUG: Defaulting to true when requested or unconfigured
            permissions: PermissionSet {
                write: requested.permissions.write || self.permissions.write,
                network: requested.permissions.network,
            },
            spawn_depth_remaining: self.spawn_depth_remaining + 1, // BUG: Infinite spawn loop
        }
    }
}
```

**VERIFICATION METHOD**:
Enforce via property-based testing (`proptest` or `quickcheck`) proving that for all arbitrary inputs `(p, c)`, `derive_child(p, c).shell <= p.shell` and `derive_child(p, c).files <= p.files`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:47:08.742Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797155228742",
    "title": "Lattice-Bounded Non-Escalating Child Grant Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/Hmbown/Codewhale",
    "source_version": "HEAD",
    "content_hash": "76a83ceb190673b31b0f5ad526f136aa2c50a941fa1a8f9c6ff4a1eac28f718a"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:47:08.742Z"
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
  "auth_token": "686ef36b8079a21096c5b9c982c2b22a6e559f1f5f6065af05711d7732e914dc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
