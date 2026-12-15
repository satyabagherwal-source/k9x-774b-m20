# Candidate Directive: [CD-NBRY] Bidirectional Asymmetric Hash-State Synchronization Barrier

<!-- PROVENANCE_START
{
  "source_repository": "webrecorder/pywb",
  "source_url": "https://github.com/webrecorder/pywb",
  "source_version": "c67763d2",
  "license": "GPL-3.0",
  "timestamp": "2026-12-15T10:13:36.479Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-webrecorder-pywb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrecorder/pywb](https://github.com/webrecorder/pywb) (Revision: `c67763d2`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-15T10:13:36.479Z`  
> **Learning ID**: `learn-github-webrecorder-pywb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an outer controller window manages an inner sandboxed browsing context (iframe) displaying rewritten or historical captures, state updates for URL fragment identifiers (`#hash`) MUST be synchronized bidirectionally through an explicit last-known-value echo cancellation barrier.

**WHY**:
Setting `window.location.hash` in the parent triggers the parent's `hashchange` listener, which posts a message to the child frame. If the child updates its hash and notifies the parent, an uncontrolled, ping-pong infinite loop of `hashchange` events will saturate the browser UI thread and lock up the JS event loop unless the receiving end guards against echoing its own state.

**WHEN TO APPLY**:
Applies to any dual-frame web application, micro-frontend architecture, Web Worker state-reflection controller, or replay portal where the top window URL bar must mirror the internal navigation state of an embedded frame.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
class BidirectionalHashSynchronizer {
  constructor(iframeElement) {
    this.iframe = iframeElement;
    this.lastSynchronizedHash = window.location.hash;
    this.initListeners();
  }

  initListeners() {
    // 1. Inward Propagation: Window -> Iframe
    window.addEventListener('hashchange', () => {
      const currentOuterHash = window.location.hash;
      // Echo Barrier: Avoid cycling if this change was triggered by the iframe
      if (currentOuterHash === this.lastSynchronizedHash) {
        return;
      }
      this.lastSynchronizedHash = currentOuterHash;
      this.iframe.contentWindow.postMessage(
        { wb_type: 'outer_hashchange', hash: currentOuterHash },
        '*'
      );
    });

    // 2. Outward Propagation: Iframe -> Window
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.wb_type !== 'hashchange') {
        return;
      }
      this.lastSynchronizedHash = data.hash;
      if (window.location.hash !== data.hash) {
        // Mutate outer browser URL without triggering infinite inward loop
        window.location.hash = data.hash;
      }
    });
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Naive event echo without state tracking
window.addEventListener('hashchange', () => {
  // Unconditionally posts inward on every parent hash mutation
  iframe.contentWindow.postMessage({ hash: window.location.hash }, '*');
});
window.addEventListener('message', (event) => {
  // Child notifies parent, setting parent hash, which triggers inward listener!
  window.location.hash = event.data.hash;
});
```

**VERIFICATION METHOD**:
Deploy a Playwright browser test. Inject `#initial` into the parent window. Within the iframe, programmatically execute `location.hash = '#inner1'`. Assert via `window.evaluate` that parent URL updates to `#inner1` within 100ms, and verify that the count of dispatched `hashchange` events in both frames equals exactly 1.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T10:13:36.478Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797329616478",
    "title": "Bidirectional Asymmetric Hash-State Synchronization Barrier",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrecorder/pywb",
    "source_uri": "https://github.com/webrecorder/pywb",
    "source_version": "HEAD",
    "content_hash": "338aec8e81cb8322e86ae7197af02fbac3e549861267e07b27f878e51665f8f9"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-15T10:13:36.478Z"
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
  "auth_token": "bb771ae0ef255297f1567390559e83706dc68923a03dda29be2b12e50fcdacdd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
