# Candidate Directive: [CD-XMMQ] Sandbox Capability Interception Before Interactive Approval Trap

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:30:54.528Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:30:54.528Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:30:54.674Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941054674",
    "title": "Sandbox Capability Interception Before Interactive Approval Trap",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-maka-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "70a34b576f969b8c4795b8f55926c21608f9bca1510193b33817dfae35e62f9b"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:30:54.674Z"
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
  "auth_token": "44c2cb70705a719879d43211e53b18cece066a28bc91f32474cc1fa459bf5ab2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
