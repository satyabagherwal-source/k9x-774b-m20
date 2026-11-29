# Candidate Directive: [CD-WVAI] Sandbox Capability Interception Before Interactive Approval Trap

<!-- PROVENANCE_START
{
  "source_repository": "apache/maka",
  "source_url": "https://github.com/apache/maka",
  "source_version": "0c53b2a5",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:30:19.242Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-maka",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/maka](https://github.com/apache/maka) (Revision: `0c53b2a5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:30:19.242Z`  
> **Learning ID**: `learn-github-apache-maka`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Security boundaries MUST distinguish between an **execution-level sandbox floor** (what the child process is currently restricted to) and a **capability-request ceiling** (what the tool is permitted to ask the user to elevate). 
A security subsystem MUST NOT evaluate tool-level `additional_permissions` against the *current* process sandbox floor prior to triggering the interactive user consent prompt.

**WHY**:
If the runtime validates a requested permission (such as network access or broader filesystem write) against the live process sandbox floor before emitting an approval event to the user, every request from a securely sandboxed session will be immediately rejected with an access-violation error. This completely breaks interactive least-privilege workflows and forces users into disabling sandboxing entirely (running with full root/system access).

**WHEN TO APPLY**:
Any autonomous agent system that runs processes in a restricted jail (Capsicum, Landlock, seccomp, Windows Job Objects, macOS App Sandbox) while offering tools that allow the agent to prompt the human supervisor for temporary privilege elevation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Correct Architecture: Three-tier capability hierarchy
pub struct ExecutionPolicy {
    pub current_sandbox_floor: SandboxConstraints,
    pub maximum_allowed_ceiling: SandboxConstraints,
}

impl ExecutionPolicy {
    pub async fn evaluate_tool_request(
        &self,
        requested: &ResourceAccess,
        user_channel: &InteractiveConsentBridge,
    ) -> Result<ActiveGrant, PolicyError> {
        // Step 1: Check against hard administrative ceiling
        if !self.maximum_allowed_ceiling.can_contain(requested) {
            return Err(PolicyError::ExceedsSystemCeiling);
        }

        // Step 2: If current floor already contains it, proceed without asking
        if self.current_sandbox_floor.can_contain(requested) {
            return Ok(ActiveGrant::AlreadyApproved);
        }

        // Step 3: MUST NOT fail here! Request lies between floor and ceiling.
        // Route to the user approval channel BEFORE touching sandbox pipes.
        let approval_result = user_channel.prompt_user(requested).await?;
        if approval_result.is_granted() {
            Ok(ActiveGrant::ElevatedForTurn)
        } else {
            Err(PolicyError::UserDenied)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER reject requested permissions by intersecting directly with the current floor
pub fn evaluate_permissions_anti_pattern(floor: &SandboxFloor, req: &RequestedPerms) -> Result<(), Error> {
    // ANTI-PATTERN: If sandbox floor has network = Denied, this immediately fails,
    // completely preventing the approval prompt from ever rendering in the UI.
    if !floor.permits(req) {
        return Err(Error::AccessDenied("Requested access exceeds sandbox boundary"));
    }
    prompt_user_for_elevation(req)?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Integration test asserting that a sandboxed runner with zero network permissions successfully emits an `ApprovalRequest` event when a network tool request is scheduled, rather than exiting immediately with `AccessDenied`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:30:19.242Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941019242",
    "title": "Sandbox Capability Interception Before Interactive Approval Trap",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/maka",
    "source_uri": "https://github.com/apache/maka",
    "source_version": "HEAD",
    "content_hash": "d38930f5990753edec9367ef0a951808cdeb990441c042bb50f68ef0a2bb9f6e"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:30:19.242Z"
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
  "auth_token": "768b248d76e0c8f3bb9f07599fdf7bcec1928d5d1ca95f5a62d05514d2807c3b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
