# Candidate Directive: America Timezone Stripping Corrupting 12-Hour Reset Boundary (BUG-ST-01)

- **Directive ID**: `CD-REV-047257`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `erkamyaman-sleepytoken`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/erkamyaman-sleepytoken-learnings.md`
- **Observed At**: 2027-01-02T08:28:13.223Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Substring matchers for civil calendar abbreviations must explicitly guard against boundary bleed into adjacent geographic names and natural language tokens.
```

## Identified Root Cause / Problem
The regex lacked word boundaries and lookahead constraints on the meridian marker `[ap]\.?m\.?`, allowing partial token matching across word boundaries into following identifiers.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
