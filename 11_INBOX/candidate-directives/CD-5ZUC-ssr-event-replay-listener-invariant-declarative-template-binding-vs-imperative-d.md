# Candidate Directive: [CD-5ZUC] SSR Event Replay Listener Invariant: Declarative Template Binding vs Imperative DOM Listeners

<!-- PROVENANCE_START
{
  "source_repository": "builderio-builder-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T09:26:29.346Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-builderio-builder-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [builderio-builder-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T09:26:29.346Z`  
> **Learning ID**: `LEARN-EVO-builderio-builder-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:26:29.553Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797758789552",
    "title": "SSR Event Replay Listener Invariant: Declarative Template Binding vs Imperative DOM Listeners",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "builderio-builder-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0e1bbac1f8a2c33709535c0b8d574596be2d0e7a22b0600dcd0f89976f56162e"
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:26:29.553Z"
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
  "auth_token": "2413a343bb2e9b063bdb8ef8cb77b3a30f05ce78a953b793080b6e00a1a0abc7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
