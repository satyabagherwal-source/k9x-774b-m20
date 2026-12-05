# Candidate Directive: [CD-4CTT] no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. I

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:14:09.350Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:14:09.350Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `ui/components/dashboard/LayoutActionButton.a11y.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshery/meshery. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b29ec5c8`: no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. It was not a flake. It was an accessibility bug in the dashboard's edit-mode buttons. **Invariant:** a `LayoutActionButton`'s accessible name must stay its visible label, even while its tooltip is open. Before the fix, Sistent's `CustomTooltip` passed MUI a non-string title, so an open tooltip set `aria-labelledby` on the child. That renamed the "Cancel" button to "Stop editing and discard any unsaved changes". The E2E click on `{ name: 'Cancel' }` then never matched and timed out after 180 s. The same invariant applies to both `CustomTooltip` uses in `LayoutActionButton`: the icon-only branch and the labelled branch. Both are fixed. **Changes** (the patch from the driver instructions, applied exactly): - `ui/components/dashboard/components.tsx`: added `describeChild` to both `CustomTooltip` usages, with a short comment explaining why. The tooltip now describes the button instead of naming it. - New `ui/components/dashboard/LayoutActionButton.a11y.test.tsx`: renders the real Sistent tooltip inside `SistentThemeProvider` and hovers "Cancel". It waits for the tooltip, then checks that the button is still n. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `ui/components/dashboard/LayoutActionButton.a11y.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// Renders LayoutActionButton with the real Sistent CustomTooltip (components.test.tsx
// stubs it), because the behaviour under test lives in MUI's Tooltip: whether an
// open tooltip labels or describes the element it wraps.
import React from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { configureStore } from '@reduxjs/toolkit';
import { Provider } from 'react-redux';
import { SistentThemeProvider } from '@sistent/sistent';
import { describe, expect, it, vi } from 'vitest';
import { LayoutActionButton } from './components';

vi.mock('css/icons.styles', () => ({ iconMedium: {} }));

const FakeIcon = () => <svg data-testid="fake-icon" />;

const renderButton = () =>
  render(
    <Provider
      store={configureStore({ reducer: { ui: (state = { isDrawerCollapsed: false }) => state } })}
    >
      <SistentThemeProvider>
        <LayoutActionButton
          Icon={FakeIcon}
          label="Cancel"
          action={vi.fn()}
          description="Stop editing and discard any unsaved changes"
          isShown
        />
      </SistentThemeProvider>
    </Provider>,
  );

describe('LayoutActionButton
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:14:09.519Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796462049519",
    "title": "no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. I",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery-meshery-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "eb05fe4ee9a44a0dc2eaf95225baef4ac6672030354c567b0f303701492b88e8"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-05T09:14:09.520Z"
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
  "auth_token": "1d8ea08ec9801a8e66f8a740d835ef53a8d6af65f5856fd46a52f497eed44784"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
