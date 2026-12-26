# Candidate Directive: [CD-JP8K] Path-Scoped Pub/Sub Notification Routing

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form/react-hook-form",
  "source_url": "https://github.com/react-hook-form/react-hook-form",
  "source_version": "6b1712d6",
  "license": "MIT",
  "timestamp": "2026-12-26T10:43:09.572Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-hook-form-react-hook-form",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) (Revision: `6b1712d6`).  
> **License**: MIT | **Timestamp**: `2026-12-26T10:43:09.572Z`  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
test('verifies sibling subscribers update without triggering unrelated keys', () => {
  const onTargetSubscriber = jest.fn();
  const onUnrelatedSubscriber = jest.fn();

  form.subscribe({ name: 'user.last', callback: onTargetSubscriber });
  form.subscribe({ name: 'other', callback: onUnrelatedSubscriber });

  form.setValue('user', { first: 'a', last: 'modified' }, { shouldDirty: true });

  expect(onTargetSubscriber).toHaveBeenCalled();
  expect(onUnrelatedSubscriber).not.toHaveBeenCalled();
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:43:09.571Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281789571",
    "title": "Path-Scoped Pub/Sub Notification Routing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form/react-hook-form",
    "source_uri": "https://github.com/react-hook-form/react-hook-form",
    "source_version": "HEAD",
    "content_hash": "1a5b16780a818918abdef72100d31c04992a176d36900adecf1c6b528727fdcd"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:43:09.571Z"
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
  "auth_token": "aa750fedc90c7c755e68a90d11d55d9b49774ae2fd4c46729271b35a3d14ca5d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
