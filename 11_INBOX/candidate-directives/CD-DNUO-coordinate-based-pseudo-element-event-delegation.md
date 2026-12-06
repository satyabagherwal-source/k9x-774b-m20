# Candidate Directive: [CD-DNUO] Coordinate-Based Pseudo-Element Event Delegation

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:13:04.746Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:13:04.746Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When interactive controls (such as togglable checkboxes, icons, or drag handles) are rendered using negative margins, CSS pseudo-elements (`::before`), or non-DOM stylistic overlays within clickable parent labels, event handlers MUST determine intent using element-relative coordinates (`event.offsetX`) rather than disabling pointer events on the parent wrapper.

**WHY**:
A common shortcut to intercept clicks on styled list checkboxes is setting `pointer-events: none` on the text/label container. However, this disables text selection, context menus, and click navigation on hyperlinks embedded within the task item. Evaluating whether the pointer click landed in the negative margin coordinate space (`event.offsetX < 0`) cleanly isolates the checkbox toggle action while leaving all inline DOM interactions intact.

**WHEN TO APPLY**:
UI implementations rendering custom markdown checkboxes, tree view toggles, or expandable list decorators without native `<input type="checkbox">` elements.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export function attachCheckboxClickHandler(
  rootElement: HTMLElement,
  toggleCallback: (targetLi: HTMLElement) => void
): () => void {
  const clickListener = (event: MouseEvent) => {
    const target = event.target as HTMLElement | null;
    if (!target) return;

    const li = target.closest<HTMLElement>('li.md-checkbox-item');
    if (!li) return;

    // In Joplin's styling, checkboxes live in the negative margin (e.g. -20px to 0px).
    // Clicking the text/content yields offsetX >= 0.
    // Clicking the checkbox box yields offsetX < 0.
    if (event.offsetX < 0) {
      event.preventDefault();
      event.stopPropagation();
      toggleCallback(li);
    }
  };

  rootElement.addEventListener('click', clickListener);
  return () => rootElement.removeEventListener('click', clickListener);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Completely disables pointer events on content to force checkbox click
// Breaks hyperlinks, copy-paste, and sub-element selection!
const badCheckboxCss = `
  li.md-checkbox-item > span.content-wrap {
    pointer-events: none; /* FORBIDDEN: User cannot click links inside the checkbox */
  }
`;
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:13:04.896Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544784896",
    "title": "Coordinate-Based Pseudo-Element Event Delegation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7ef65cc7288c99c251125dcfc67317b899472db68171bf2cca0dc36567e0b8ad"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:13:04.896Z"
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
  "auth_token": "3cd0dfcf08e9f93b6eaa93db6f4d1917a5798b7514edb0abca509de0b111ae1a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
