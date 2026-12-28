# Candidate Directive: [CD-6HQN] Asymmetric State Restoration Invariant for Transient UI Dialogs

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage/SQLPage",
  "source_url": "https://github.com/sqlpage/SQLPage",
  "source_version": "32e79de6",
  "license": "MIT",
  "timestamp": "2026-12-28T23:12:03.407Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sqlpage-sqlpage",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage/SQLPage](https://github.com/sqlpage/SQLPage) (Revision: `32e79de6`).  
> **License**: MIT | **Timestamp**: `2026-12-28T23:12:03.407Z`  
> **Learning ID**: `learn-github-sqlpage-sqlpage`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an interactive web component implements a server-driven initial display flag (e.g., `modal` component with `visible = true`), the client-side state machine MUST consume and clear that parameter from transient state upon initial mount. Subsequent layout renders, tab changes, or server data refreshes MUST NOT re-trigger the open transition.

**WHY**:
Declarative SQL pages re-evaluate on query parameter changes. If a modal derives its visibility purely from a returned row attribute without an ephemeral single-execution latch, closing the modal via the DOM does not clear the database condition. Navigating pagination controls, sorting tables, or refreshing an iframe causes the modal to violently pop open again, breaking user flow.

**WHEN TO APPLY**:
All declarative data-to-UI engines, server-driven UI (SDUI) platforms, and state hydration layers managing modals, alerts, and toasts.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
export function initModal(dialogElement) {
    const isInitiallyVisible = dialogElement.dataset.visible === "true";
    const modalId = dialogElement.id;
    const sessionKey = `modal_dismissed_${modalId}`;

    if (isInitiallyVisible && !sessionStorage.getItem(sessionKey)) {
        dialogElement.showModal();
    }

    dialogElement.addEventListener("close", () => {
        // Latch dismissal in transient storage so subsequent server re-renders
        // cannot resurrect the dialog during this browsing session
        sessionStorage.setItem(sessionKey, "1");
        dialogElement.dataset.visible = "false";
    });
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Blindly binding DOM visibility to server-rendered attribute
export function initModalBad(dialogElement) {
    // If the server keeps returning visible=true, every hydration forces the dialog open
    if (dialogElement.getAttribute("data-visible") === "true") {
        dialogElement.showModal();
    }
    // No dismissal tracking: client close button is undone on next AJAX update
}
```

**VERIFICATION METHOD**:
Write an end-to-end Playwright test:
1. Load a page returning `SELECT 'modal' AS component, true AS visible;`.
2. Assert modal is visible (`dialogElement.open === true`).
3. Click modal close button; assert `dialogElement.open === false`.
4. Trigger a dynamic client update (e.g., fire a table sort or tab switch that updates URL parameters).
5. Verify modal remains closed.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T23:12:03.406Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798499523406",
    "title": "Asymmetric State Restoration Invariant for Transient UI Dialogs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage/SQLPage",
    "source_uri": "https://github.com/sqlpage/SQLPage",
    "source_version": "HEAD",
    "content_hash": "143bedc55f14932e3cb2e8d10a0652637451ae506e83684e91131f1270b19c6b"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-28T23:12:03.406Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b01cad4d3b90007432be58aed35fc341aaf62dd2ef2cd4ebfd91222d8bc28134"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
