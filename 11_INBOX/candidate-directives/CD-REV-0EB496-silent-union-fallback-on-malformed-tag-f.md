# Candidate Directive: Silent Union Fallback on Malformed Tag Filter Parameters (BUG-API-01)

- **Directive ID**: `CD-REV-0EB496`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `doobidoo-mcp-memory-service`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/doobidoo-mcp-memory-service-learnings.md`
- **Observed At**: 2026-12-06T09:06:38.100Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Do not use open string types for branch selectors. Use `typing.Literal` or `Enum` types to ensure validation failure at the HTTP transport boundary before execution continues.
```

## Identified Root Cause / Problem
The API query parameter was typed as an open string (`Optional[str] = Query("any")`). Case mismatches or invalid tokens were not caught at the boundary, triggering the fallback branch in the database adapter.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
