# Candidate Directive: [CD-PLX6] Monotonic Non-Escalation Authority Derivation via Bounded Lattices

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/codewhale-hq/Codewhale",
  "source_version": "dd8238db",
  "license": "MIT",
  "timestamp": "2026-12-14T09:03:43.674Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) (Revision: `dd8238db`).  
> **License**: MIT | **Timestamp**: `2026-12-14T09:03:43.674Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When spawning child tasks, sub-agents, or subprocess workers, child authority **MUST** be computed strictly as the mathematical intersection ($\cap$) of the caller's active authority, the role preset, and the explicit scope parameter. A derived child capability envelope **MUST NOT** exceed any single authority axis of its immediate parent under any parameter configuration.

**WHY**:
Allowing workers to instantiate child agents with default "full" or unconstrained profiles enables privilege escalation attacks: a read-only scout agent could delegate to a general builder agent, thereby executing arbitrary mutating commands or reaching out across network channels. By constraining permission types to ordered enums (e.g., `None < Inspect < Verify < Full`) and applying `Ord::min`, escalation becomes mathematically impossible at the type level.

**WHEN TO APPLY**:
Apply in any multi-agent orchestrator, container execution runtime, plugin system, or subprocess manager where delegated execution units run autonomously.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, serde::Serialize, serde::Deserialize)]
pub enum FileGrant {
    None,
    Read,
    Write,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, serde::Serialize, serde::Deserialize)]
pub enum ShellGrant {
    None,
    Inspect,
    Verify,
    Full,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ChildGrant {
    pub files: FileGrant,
    pub shell: ShellGrant,
    pub network: bool,
    pub spawn: bool,
}

impl ChildGrant {
    #[must_use]
    pub fn intersect_with_parent(&self, parent: &ChildGrant) -> Self {
        Self {
            // Ord::min enforces that the narrower authority strictly dominates
            files: self.files.min(parent.files),
            shell: self.shell.min(parent.shell),
            network: self.network && parent.network,
            // Spawning cannot be escalated: child must have parent permission AND remaining depth
            spawn: self.spawn && parent.spawn,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use opt-out or default-grant construction for delegated sub-agents
impl ChildGrant {
    pub fn create_child_vulnerable(role: &str, requested_shell: Option<ShellGrant>) -> Self {
        Self {
            // ANTI-PATTERN: Child grants override or default to full if not specified,
            // completely ignoring what the parent process is permitted to do!
            shell: requested_shell.unwrap_or(ShellGrant::Full),
            files: FileGrant::Write,
            network: true,
            spawn: true,
        }
    }
}
```

**VERIFICATION METHOD**:
Implement property-based tests (using `proptest` or `quickcheck`) asserting that for all random pairs of `(parent, requested_child)`, `child.intersect_with_parent(&parent) <= parent` holds true across every individual grant axis.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:03:43.672Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239023672",
    "title": "Monotonic Non-Escalation Authority Derivation via Bounded Lattices",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/codewhale-hq/Codewhale",
    "source_version": "HEAD",
    "content_hash": "c1fd0becf1c871a935180b1680a20e7693320281dd5087db7c1dbf6e61bd373e"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:03:43.672Z"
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
  "auth_token": "5e8fe63734622a211dfbb1ecbcf7447416f3878aa4b584aab82dc6dd2075a3b1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
