# Candidate Directive: [CD-K0NJ] let accounts set up ready Macs per repository and build snapshots on de

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "967648c6",
  "license": "NOASSERTION",
  "timestamp": "2026-12-02T11:55:17.455Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `967648c6`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-02T11:55:17.455Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-02T11:55:17.453Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796212517453",
    "title": "let accounts set up ready Macs per repository and build snapshots on de",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "97704b0c88634b6b61fa06f8113b5d5aa3133b3272415ea45877e1adb9b89845"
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
        "Harvested/verified timestamp recorded: 2026-12-02T11:55:17.453Z"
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
  "auth_token": "e0bc7784bf7e71b838f3336ddd4f3bcd401c9501687d5c92fa50abfbe5b4205e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
