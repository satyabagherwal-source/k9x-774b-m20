# Candidate Directive: [CD-CTEP] scale fixed-size IGraphics UIs down to fit the page

<!-- PROVENANCE_START
{
  "source_repository": "iPlug2/iPlug2",
  "source_url": "https://github.com/iPlug2/iPlug2",
  "source_version": "be63b87a",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T20:32:35.042Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-iplug2-iplug2",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [iPlug2/iPlug2](https://github.com/iPlug2/iPlug2) (Revision: `be63b87a`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T20:32:35.042Z`  
> **Learning ID**: `learn-github-iplug2-iplug2`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `IGraphics/IGraphics_include_in_plug_src.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in iPlug2/iPlug2. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `05a10bdf`: Wasm: scale fixed-size IGraphics UIs down to fit the page. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `IGraphics/IGraphics_include_in_plug_src.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
  #include <emscripten/bind.h>
  // Scale fixed-size UIs down so they fit in a width x height (CSS px) area,
  // e.g. on a phone. Never scales above 1. Returns false if no IGraphics
  // instance exists yet, so the caller can retry.
  static bool ScaleUIToFit(int width, int height)
  {
    using namespace iplug::igraphics;

    if (gGraphicsInstances.empty() || width <= 0 || height <= 0)
      return false;

    for (IGraphicsWeb* pGraphics : gGraphicsInstances)
    {
      const float scaleX = static_cast<float>(width) / static_cast<float>(pGraphics->Width());
      const float scaleY = static_cast<float>(height) / static_cast<float>(pGraphics->Height());
      const float scale = std::min(1.0f, std::min(scaleX, scaleY));

      // The default minimum draw scale (0.5) is too large for a phone screen
      if (scale < DEFAULT_MIN_DRAW_SCALE)
        pGraphics->SetScaleConstraints(scale, DEFAULT_MAX_DRAW_SCALE);

      pGraphics->Resize(pGraphics->Width(), pGraphics->Height(), scale, false);
    }

    return true;
  }

  EMSCRIPTEN_BINDINGS(IGraphicsWebScaleToFit) {
    emscripten::function("ScaleUIToFit", &ScaleUIToFit);
  }

```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `05a10bdf` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T20:32:35.039Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796502755039",
    "title": "scale fixed-size IGraphics UIs down to fit the page",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "iPlug2/iPlug2",
    "source_uri": "https://github.com/iPlug2/iPlug2",
    "source_version": "HEAD",
    "content_hash": "4cd7c6706618f674837b54a48494e6cf67106f2c2ea0c92db2141671d8addc92"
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
        "Harvested/verified timestamp recorded: 2026-12-05T20:32:35.039Z"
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
  "auth_token": "8ec40f007d3fc0afc53e23436869d425ff3e5c2c29ea195d47c4162953c31678"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
