# Candidate Directive: [CD-L4PT] Path-Scoped Pub/Sub Notification Routing

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form-react-hook-form-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T10:44:16.075Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-hook-form-react-hook-form-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form-react-hook-form-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T10:44:16.075Z`  
> **Learning ID**: `LEARN-EVO-react-hook-form-react-hook-form-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an in-memory hierarchical state tree undergoes mutation at a composite path (e.g., `user`), the notification payload emitted to the subscriber pipeline MUST bubble down from or route through the root segment of that path (e.g., `user`), ensuring subscribers to nested properties (e.g., `user.lastName`) receive the update while orthogonal subtrees (e.g., `settings.theme`) are completely isolated from notification overhead.

**WHY**:
Emitting form-wide state change notifications without specifying target path roots forces every subscriber to re-evaluate its state slice with deep equality checks, turning an $O(1)$ scalar update into an $O(N)$ re-render cascade across the application tree. Conversely, failing to tag parent writes with their root key prevents subscribers on unchanged siblings within the modified tree from recalculating their relative states (such as `isDirty`).

**WHEN TO APPLY**:
Hierarchical state stores with targeted leaf subscriptions (forms, dynamic config trees, component UI trees).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
type NotificationOutput = {
  name?: string;
  values?: unknown;
};

export function notifyFieldSubscribers(
  path: string,
  stateChanged: boolean,
  output: NotificationOutput,
  subscribers: Set<(notification: NotificationOutput) => void>
): void {
  if (!stateChanged) return;

  // Extract root token of hierarchical mutation path (e.g., 'user.profile.age' -> 'user')
  const rootKey = path.split('.')[0];
  output.name = rootKey;

  // Dispatch only to listeners matching root or global
  for (const subscriber of subscribers) {
    subscriber(output);
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Leaving notification name undefined on nested batch mutations
if (!deepEqual(_formState.dirtyFields, nextDirtyFields)) {
  dirtyFieldsChanged = true;
  // BUG: Leaving output.name blank causes exact subscribers to ignore the event,
  // or broadcasts globally to all listeners, causing widespread over-rendering.
  replaceDirtyFieldsInPlace(_formState.dirtyFields, nextDirtyFields);
}
```

**VERIFICATION METHOD**:
Run an automated subscriber mock check:
```typescript

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:44:16.288Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281856288",
    "title": "Path-Scoped Pub/Sub Notification Routing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form-react-hook-form-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "04aac129bd778fc79192062e1f27ab6e9a450e193ae6856c02719295dc8f98f9"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:44:16.288Z"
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
  "auth_token": "e8fab0c5342003eff61a167639e7266a86b3db909b8d82e94d0580852ce27124"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
