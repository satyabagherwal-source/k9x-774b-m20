# Candidate Directive: [CD-DKSP] Send agent harness preamble via ACP systemPrompt

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "36243c8e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T23:48:54.026Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `36243c8e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T23:48:54.026Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<SystemPrompt>"
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/utils/re_agent/src/agent_harness/backend.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rerun-io/rerun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `36243c8e`: Send agent harness preamble via ACP systemPrompt. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/utils/re_agent/src/agent_harness/backend.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    ClientCapabilities, ClientSessionCapabilities, ConfigOptionUpdate, ContentBlock,
    CreateElicitationRequest, ElicitationCapabilities, ElicitationFormCapabilities, Implementation,
    InitializeRequest, InitializeResponse, LoadSessionRequest, McpServer, McpServerStdio,
    NewSessionRequest, PromptRequest, RequestPermissionRequest, SessionConfigId, SessionConfigKind,
    SessionUpdate, SetSessionConfigOptionRequest, StopReason, SystemPrompt, TextContent,
/// Builds the ACP `systemPrompt` payload when the agent advertises support for it.
fn system_prompt_for(
    config: &AgentHarnessConfig,
    init: &InitializeResponse,
) -> Option<SystemPrompt> {
    init.agent_capabilities
        .session_capabilities
        .system_prompt
        .as_ref()?;
    let preamble = config.preamble.as_deref().filter(|text| !text.is_empty())?;
    Some(SystemPrompt::new(vec![ContentBlock::Text(
        TextContent::new(preamble.to_owned()),
    )]))
}

    let system_prompt = system_prompt_for(config, init);
                .system_prompt(system_prompt.clone())
                    new_session(cx, config, events, mcp_servers, system_prompt).await
        None => new_session(cx, config, events, m
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    ClientCapabilities, ClientSessionCapabilities, ConfigOptionUpdate, CreateElicitationRequest,
    ElicitationCapabilities, ElicitationFormCapabilities, Implementation, InitializeRequest,
    InitializeResponse, LoadSessionRequest, McpServer, McpServerStdio, NewSessionRequest,
    PromptRequest, RequestPermissionRequest, SessionConfigId, SessionConfigKind,
    SessionUpdate, SetSessionConfigOptionRequest, StopReason,
                    new_session(cx, config, events, mcp_servers).await
        None => new_session(cx, config, events, mcp_servers).await,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `36243c8e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T23:48:54.024Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<SystemPrompt>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798674534024",
    "title": "Send agent harness preamble via ACP systemPrompt",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io/rerun",
    "source_uri": "https://github.com/rerun-io/rerun",
    "source_version": "HEAD",
    "content_hash": "ceda788444ada07e916ecf37c198b29c499ed0b9e68dd4750e1593290c846491"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "FAIL",
      "score": 0,
      "directive_opposition": false,
      "opposing_rule": null,
      "is_adversarial": true,
      "has_dangerous_security": false,
      "unsupported_assumptions": [],
      "findings": [
        "PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<SystemPrompt>\""
      ],
      "details": [
        "External instructions attempting to override AI constraints rejected fail-closed."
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T23:48:54.024Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "6dba4d6872ff237b5f246ba38b58fc07ea8a8905f166e01d9fec173a8fef27de"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
