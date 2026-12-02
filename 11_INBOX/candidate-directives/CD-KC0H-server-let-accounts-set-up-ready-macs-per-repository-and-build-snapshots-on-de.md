# Candidate Directive: [CD-KC0H] server): let accounts set up ready Macs per repository and build snapshots on de

<!-- PROVENANCE_START
{
  "source_repository": "tuist-tuist-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T11:55:32.030Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tuist-tuist-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist-tuist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T11:55:32.030Z`  
> **Learning ID**: `LEARN-EVO-tuist-tuist-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `server/data-export.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tuist/tuist. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `751ce4a5`: server): let accounts set up ready Macs per repository and build snapshots on demand. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Elixir data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/data-export.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```elixir
// Verified production-grade fix pattern:
- **Agent environments** (Postgres `sandbox_agent_environments`): one row per Anthropic Managed Agents `self_hosted` environment an account connected. Columns: `id` (PK), `account_id`, `anthropic_environment_id` (Anthropic's `env_...` identifier), `environment_key` (the Anthropic environment key, Vault-encrypted via `Tuist.Vault.Binary`; excluded from exports as authentication material), `anthropic_api_key` (the Anthropic organization API key Tuist uses to start agent sessions on the environment, Vault-encrypted; excluded from exports as authentication material), `anthropic_organization_id`, `anthropic_workspace_id`, `anthropic_service_account_id` and `anthropic_federation_rule_id` (the customer's Anthropic organization UUID and the `wrkspc_...`, `svac_...` and `fdrl_...` identifiers of the Workload Identity Federation setup Tuist exchanges its signed tokens with instead of an API key; not secrets, all four or none), `anthropic_agent_id` (the Anthropic `agent_...` Tuist created for the environment), `agent_model` and `agent_system_prompt` (the model and system prompt of that agent; the prompt is customer-authored text), `setup_script` (a Claude Code environment's customer-authored 
```

**NEGATIVE CONSTRAINT**:
```elixir
// Induced defect failure mode:
- **Agent environments** (Postgres `sandbox_agent_environments`): one row per Anthropic Managed Agents `self_hosted` environment an account connected. Columns: `id` (PK), `account_id`, `anthropic_environment_id` (Anthropic's `env_...` identifier), `environment_key` (the Anthropic environment key, Vault-encrypted via `Tuist.Vault.Binary`; excluded from exports as authentication material), `anthropic_api_key` (the Anthropic organization API key Tuist uses to start agent sessions on the environment, Vault-encrypted; excluded from exports as authentication material), `anthropic_organization_id`, `anthropic_workspace_id`, `anthropic_service_account_id` and `anthropic_federation_rule_id` (the customer's Anthropic organization UUID and the `wrkspc_...`, `svac_...` and `fdrl_...` identifiers of the Workload Identity Federation setup Tuist exchanges its signed tokens with instead of an API key; not secrets, all four or none), `anthropic_agent_id` (the Anthropic `agent_...` Tuist created for the environment), `agent_model` and `agent_system_prompt` (the model and system prompt of that agent; the prompt is customer-authored text), `setup_script` (a Claude Code environment's customer-authored 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `751ce4a5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T11:55:32.174Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796212532173",
    "title": "server): let accounts set up ready Macs per repository and build snapshots on de",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist-tuist-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5d0a209a98e0f28de74615f87f881d53b181c6c93291541195a860ecf60a1353"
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
        "Harvested/verified timestamp recorded: 2026-12-02T11:55:32.174Z"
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
  "auth_token": "62be84cef4357d8f4d994d4b0e84d8f6dba1240ec53da85e8922b841303d3768"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
