# Candidate Directive: [CD-42LR] Generation-Locked Asynchronous Race Isolation

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage/SQLPage",
  "source_url": "https://github.com/sqlpage/SQLPage",
  "source_version": "49c24ae3",
  "license": "MIT",
  "timestamp": "2026-12-16T08:50:19.311Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sqlpage-sqlpage",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage/SQLPage](https://github.com/sqlpage/SQLPage) (Revision: `49c24ae3`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:50:19.311Z`  
> **Learning ID**: `learn-github-sqlpage-sqlpage`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Stateful UI components and front-end service managers that bind external asynchronous dynamic imports, WebGL contexts, or network fetches to DOM nodes MUST maintain a monotonically increasing generation counter. Every asynchronous resolution phase MUST check that the invocation's generation counter matches the current live instance generation and verify that the instance is not disposed. If mismatched, the result MUST be discarded and any created peripheral objects disposed immediately.

**WHY**:
In Single Page Applications (SPAs) and dynamic Web components, users can rapidly toggle tabs, filters, or navigation targets while asynchronous modules (such as WebGL canvases, heavy WASM packages, or 3D engines) are loading. If an earlier asynchronous import resolves after a newer one has started or after the component has unmounted, the older bundle will attempt to mount onto the DOM or overwrite instance state, creating memory leaks, ghost input listeners, broken WebGL contexts, and UI corruption.

**WHEN TO APPLY**:
Front-end components loading asynchronous external scripts, CDN assets, WebGL/Three.js/Monaco Editor contexts, or multi-step aborted network pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
export function initAsyncEngine(container) {
  let generation = 0;
  let disposed = false;
  let activeInstance = null;

  function cleanup() {
    activeInstance?.dispose();
    activeInstance = null;
  }

  async function mount() {
    // Monotonically increment local generation token
    const currentAttempt = ++generation;
    cleanup();

    try {
      // Dynamic asynchronous boundary
      const { createRenderer } = await import("./heavy-engine.js");

      // INVARIANT: Invalidation Guard
      // If disposed OR a newer mount() call was dispatched while waiting, terminate immediately
      if (disposed || currentAttempt !== generation) {
        return;
      }

      activeInstance = createRenderer({
        container,
        onError() {
          if (disposed || currentAttempt !== generation) return;
          // Defer cleanup to escape synchronous constructor call stack
          queueMicrotask(() => {
            if (!disposed && currentAttempt === generation) cleanup();
          });
        }
      });
    } catch (err) {
      if (disposed || currentAttempt !== generation) return;
      cleanup();
      console.error("Engine failed to initialize", err);
    }
  }

  void mount();

  // Teardown contract
  return () => {
    disposed = true;
    generation++;
    cleanup();
  };
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Naive dynamic import without lifecycle ownership or generation fences
export function initNaive(container) {
  import("./heavy-engine.js").then(({ createRenderer }) => {
    // BUG: If unmounted or re-triggered before import resolves, 
    // this mounts orphaned WebGL contexts that leak GPU RAM and crash the tab!
    createRenderer({ container });
  });
}
```

**VERIFICATION METHOD**:
Execute an automated Playwright or Puppeteer test that rapidly mounts and unmounts the host component 100 times in 100ms intervals over a throttled network connection (3G). Assert that the total number of canvas elements and active WebGL contexts remaining in the DOM is exactly 1 (or 0 if unmounted), with zero uncaught runtime exceptions in the console.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:50:19.311Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411019311",
    "title": "Generation-Locked Asynchronous Race Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage/SQLPage",
    "source_uri": "https://github.com/sqlpage/SQLPage",
    "source_version": "HEAD",
    "content_hash": "7b71f4f4d5bf9e911f9074747ecfda69da4c57a16b1d0746be0629828d82f3fa"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:50:19.311Z"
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
  "auth_token": "a379797b6ecd8084be5e742e0fb0ec897b46172fc3e04690674bec9695b00410"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
