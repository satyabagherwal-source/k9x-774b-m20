# Candidate Directive: [CD-535A] SSR Event Replay Listener Invariant: Declarative Template Binding vs Imperative DOM Listeners

<!-- PROVENANCE_START
{
  "source_repository": "BuilderIO/builder",
  "source_url": "https://github.com/BuilderIO/builder",
  "source_version": "9a827f61",
  "license": "MIT",
  "timestamp": "2026-12-20T09:25:47.182Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-builderio-builder",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [BuilderIO/builder](https://github.com/BuilderIO/builder) (Revision: `9a827f61`).  
> **License**: MIT | **Timestamp**: `2026-12-20T09:25:47.182Z`  
> **Learning ID**: `learn-github-builderio-builder`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When building SSR frameworks with event-replay hydration (e.g., Angular Hydration, React Selective Hydration, Qwik QRLs), components that execute user actions MUST bind event listeners declaratively in the template rather than via imperative runtime attachment (`Renderer2.listen`, `addEventListener`, or post-mount lifecycle hooks).

**WHY**:
SSR event replay mechanisms record user interactions (clicks, keyboard focus) that occur *before* client-side JavaScript finishes downloading and executing. These recording engines attach passive capture listeners to root elements and rely on the compiler-generated declarative hydration map. Imperative runtime attachments (`renderer.listen`) execute only *after* client hydration completes. Any events dispatched while JavaScript is loading will have no target listener recorded in the hydration manifest, resulting in permanent drop of user clicks during slow network scenarios.

**WHEN TO APPLY**:
Apply in any isomorphic component library or headless CMS SDK rendering across SSR boundaries into hydration runtimes (Angular 18+, React 18+, Qwik, Astro).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Angular SSR hydration-safe block wrapper
@Component({
  selector: 'dynamic-div',
  template: `
    <div
      [attr.builder-id]="block?.id"
      [style]="blockStyles"
      (click)="onClick($event)"
    >
      <ng-container *ngTemplateOutlet="builderChildren"></ng-container>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class DynamicDivHydrationTwinComponent {
  @Input() block!: BuilderBlock;
  @Input() builderChildren!: TemplateRef<any>;

  onClick(event: MouseEvent): void {
    if (this.block?.actions?.click) {
      evalBuilderAction(this.block.actions.click, event);
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Attaching listeners in lifecycle hooks breaks pre-hydration event replay!
@Component({
  selector: 'dynamic-div',
  template: `<div [attr.builder-id]="block?.id"><ng-content></ng-content></div>`
})
export class BrokenDivComponent implements OnInit {
  @Input() block!: BuilderBlock;
  constructor(private renderer: Renderer2, private el: ElementRef) {}

  ngOnInit() {
    // BUG: Clicks fired before ngOnInit finishes downloading/executing are dropped forever
    this.renderer.listen(this.el.nativeElement, 'click', (event) => {
      evalBuilderAction(this.block?.actions?.click, event);
    });
  }
}
```

**VERIFICATION METHOD**:
Intercept all `.js` network requests via Playwright/Puppeteer routes, issue a click event to the SSR DOM node, release the `.js` network requests to allow hydration, and assert that the action handler was invoked exactly once:
```typescript
test('replays clicks fired before client script hydration', async ({ page }) => {
  let releaseScripts!: () => void;
  const scriptPromise = new Promise<void>(res => (releaseScripts = res));
  await page.route(/\.m?js(\?.*)?$/, async route => {
    await scriptPromise;
    await route.continue();
  });
  await page.goto('/target-page', { waitUntil: 'commit' });
  await page.locator('[builder-id="target-id"]').click();
  releaseScripts();
  await expect.poll(() => getRecordedEventCount()).toBe(1);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:25:47.180Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797758747180",
    "title": "SSR Event Replay Listener Invariant: Declarative Template Binding vs Imperative DOM Listeners",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "BuilderIO/builder",
    "source_uri": "https://github.com/BuilderIO/builder",
    "source_version": "HEAD",
    "content_hash": "f43185de0cbe1378f32242e052dda4a72e4bc987f75d3cecb98b9767a48bbead"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:25:47.180Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "fb5b2b9a3c4f74598bd8c402947c1dc2ccf78b3058d950855537f75ee49be30d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
