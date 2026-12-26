# Candidate Directive: [CD-SWZW] Subpixel Native Control Alignment Without Hardware-Rasterization Traps

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T09:26:20.468Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T09:26:20.468Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When fine-tuning the vertical alignment or baseline positioning of native form inputs (such as `<input type="checkbox">` or `<input type="radio">`) inside rich-text or CodeMirror rendering widgets, you **MUST NOT** use CSS transform properties (e.g., `transform: translateY(...)`). Instead, you **MUST** use relative offset positioning (`position: relative; top: <offset>;`) or flexbox baseline constraints.

**WHY**:
Applying `transform: translateY(...)` to native interactive controls forces the browser (especially Chromium on Windows with ClearType/DirectWrite antialiasing) to rasterize the element into an isolated subpixel compositing layer. On Windows displays with fractional scaling (125%, 150%, 175%), this causes the outer borders and anti-aliased edge pixels of the native control to disappear or render partially clipped during continuous typing, only repainting when explicitly dirtied by hover or window scroll.

**WHEN TO APPLY**:
In any web or hybrid desktop application (Electron, Tauri, WebView2) rendering native interactive inputs inline with dynamic typographic content.

**VERIFIED IMPLEMENTATION PATTERN**:
```css
/* CORRECT: Safe subpixel positioning avoiding compositing raster clipping */
.cm-rendered-checkbox {
  margin: 4px;
  vertical-align: middle;
  position: relative;
  top: calc(-0.1em - 1px);
}

/* Enclosing markdown checklist item flex containment */
li.md-checkbox > .checkbox-wrapper {
  display: flex;
  align-items: baseline;
}

li.md-checkbox > .checkbox-wrapper > input[type="checkbox"] {
  flex-shrink: 0;
  position: relative;
  top: 0.12em; /* Micro-adjustment without transform raster artifact */
}

li.md-checkbox > .checkbox-wrapper > label {
  flex: 1;
  min-width: 0; /* Prevents overflow blowout in flex items */
}
```

**NEGATIVE CONSTRAINT**:
```css
/* ANTI-PATTERN: Forces layer creation and produces DirectWrite fractional clipping */
.cm-rendered-checkbox {
  vertical-align: middle;
  transform: translateY(calc(-0.1em - 1px)); /* NEVER USE ON NATIVE INPUTS IN WINDOWS ELECTRON */
}
```

**VERIFICATION METHOD**:
Execute an automated Puppeteer/Playwright visual regression test in an Electron Windows CI container running at 125% DPI scaling. Insert text rapidly into the text node adjacent to the rendered checkbox. Verify via pixelmatch that border pixel alpha values around the checkbox remain > 0 and no visual edge tearing occurs.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:26:20.684Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798277180684",
    "title": "Subpixel Native Control Alignment Without Hardware-Rasterization Traps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a6aab133908dedd8cfd6ef8dcfc310bb3938f7bf28a2825051acc21b1a82b49a"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:26:20.684Z"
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
  "auth_token": "27d0989d99689431e2a6919d1950aba9342cb46dac7a4d22bd36974d6c9a52b2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
