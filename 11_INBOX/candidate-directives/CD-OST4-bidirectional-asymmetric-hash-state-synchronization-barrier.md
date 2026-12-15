# Candidate Directive: [CD-OST4] Bidirectional Asymmetric Hash-State Synchronization Barrier

<!-- PROVENANCE_START
{
  "source_repository": "webrecorder-pywb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T10:14:45.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-webrecorder-pywb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrecorder-pywb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T10:14:45.051Z`  
> **Learning ID**: `LEARN-EVO-webrecorder-pywb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T10:14:45.208Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797329685208",
    "title": "Bidirectional Asymmetric Hash-State Synchronization Barrier",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrecorder-pywb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a5af6c4806f47b6b0fba6faa20426da9502dabbdb01fbf01161fe2c19e211a41"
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
        "Harvested/verified timestamp recorded: 2026-12-15T10:14:45.208Z"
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
  "auth_token": "d99d57ed0cbbebded00563c4fc7a137d45262e2bdd7ff915ed6d4229dd8b3d92"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
