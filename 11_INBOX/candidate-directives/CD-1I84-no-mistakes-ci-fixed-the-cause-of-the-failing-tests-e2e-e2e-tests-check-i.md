# Candidate Directive: [CD-1I84] no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. I

<!-- PROVENANCE_START
{
  "source_repository": "meshery/meshery",
  "source_url": "https://github.com/meshery/meshery",
  "source_version": "84205dbb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T09:11:56.548Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meshery-meshery",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery/meshery](https://github.com/meshery/meshery) (Revision: `84205dbb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T09:11:56.548Z`  
> **Learning ID**: `learn-github-meshery-meshery`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b29ec5c8` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:11:56.545Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796461916545",
    "title": "no-mistakes(ci): Fixed the cause of the failing `tests-e2e / E2E Tests` check. I",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery/meshery",
    "source_uri": "https://github.com/meshery/meshery",
    "source_version": "HEAD",
    "content_hash": "83bce8b633ecc38313b62ae02f4e67f9d0aaab03a5a37b186844c6acfed60c52"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:11:56.545Z"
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
  "auth_token": "85ae6ac873224d60acaf72d9aeeaefc46d37e9676d7cf16d1a873d96593555b8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
