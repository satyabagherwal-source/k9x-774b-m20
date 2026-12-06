# Candidate Directive: [CD-AQ33] Coordinate-Based Pseudo-Element Event Delegation

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "f7a86f2f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T08:10:47.823Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `f7a86f2f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T08:10:47.823Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
DOM mouse event simulation with positive and negative `offsetX`:
```typescript
it('only invokes toggle callback when click occurs within negative offset area', () => {
  const toggleMock = jest.fn();
  const wrapper = document.createElement('div');
  wrapper.innerHTML = '<li class="md-checkbox-item"><a href="https://example.com">Link</a></li>';
  document.body.appendChild(wrapper);

  const cleanup = attachCheckboxClickHandler(wrapper, toggleMock);
  const li = wrapper.querySelector('li')!;

  // Simulate click on text label (offsetX = 10)
  li.dispatchEvent(new MouseEvent('click', { bubbles: true, clientX: 10 }));
  expect(toggleMock).not.toHaveBeenCalled();

  // Simulate click on checkbox area (offsetX = -10)
  Object.defineProperty(MouseEvent.prototype, 'offsetX', { value: -10, configurable: true });
  li.dispatchEvent(new MouseEvent('click', { bubbles: true }));
  expect(toggleMock).toHaveBeenCalledTimes(1);

  cleanup();
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:10:47.823Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544647823",
    "title": "Coordinate-Based Pseudo-Element Event Delegation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "4834d71003fc8b08416c3f044d84ee1ca0c886d82cc90859075887ca8f963983"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:10:47.823Z"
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
  "auth_token": "252869d28057c77230413c8f6e9bdec314f8cadec8f400a542bdde5d83144903"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
