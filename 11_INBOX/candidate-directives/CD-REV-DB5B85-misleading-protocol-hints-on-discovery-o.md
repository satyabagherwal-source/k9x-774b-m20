# Candidate Directive: Misleading Protocol Hints on Discovery-Only MCP Endpoints (BUG-MCP-02)

- **Directive ID**: `CD-REV-DB5B85`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `materializeinc-materialize`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/materializeinc-materialize-learnings.md`
- **Observed At**: 2026-12-21T08:24:11.489Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Protocol error responses guiding autonomous LLM agents must dynamically evaluate the entire state space of available actions to avoid steering models into repetitive failure paths.
```

## Identified Root Cause / Problem
Match arms in `handle_tools_call` handled single-tool disablement states without testing the logical conjunction `!read_data_product_tool_enabled && !query_tool_enabled`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
