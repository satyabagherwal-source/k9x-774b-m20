# Candidate Directive: [CD-YXVG] In-Flight Reconciled Cache Invalidation for Client-Side Delta Sync

<!-- PROVENANCE_START
{
  "source_repository": "mattermost/mattermost",
  "source_url": "https://github.com/mattermost/mattermost",
  "source_version": "eafd89bc",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T08:55:19.036Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mattermost-mattermost",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost/mattermost](https://github.com/mattermost/mattermost) (Revision: `eafd89bc`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T08:55:19.036Z`  
> **Learning ID**: `learn-github-mattermost-mattermost`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: When fetching differential server-side delta updates (`since=timestamp`), the client cache update MUST NOT overwrite mutations or insertions received out-of-band (e.g., via WebSocket events) while the HTTP fetch request was in flight. For initial full syncs (`since == undefined`), missing entities MUST be pruned if and only if they were already present before the fetch was initiated AND were not modified during transit.

**WHY**: If a client initiates a full/delta fetch, receives a WebSocket push for a new entity `E2` during the network roundtrip, and then replaces its local cache with the HTTP payload `[E1]`, entity `E2` is blown away. This causes visual phantom deletes, broken counters, and permanent state de-synchronization until a hard page reload.

**WHEN TO APPLY**: High-concurrency client state stores (Redux, Zustand, Pinia) combining real-time push streams (WebSocket/SSE) with HTTP-based bulk or delta synchronization.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// TypeScript / Redux: In-Flight Reconciled State Sync Action
export function fetchEntitiesDelta(containerId: string): ActionFuncAsync<Entity[]> {
    return async (dispatch, getState) => {
        const syncedAt = getState().entities.syncTimestamps[containerId];
        const snapshotBeforeFetch = getEntitiesMap(getState(), containerId);
        
        // Pass timestamp + 1 millisecond to prevent re-fetching the exact boundary entity
        const querySince = syncedAt ? syncedAt + 1 : undefined;
        const incoming = await ApiClient.getEntities(containerId, querySince);

        const snapshotAfterFetch = getEntitiesMap(getState(), containerId);
        const incomingIdSet = new Set(incoming.map((e) => e.id));

        // Detect items deleted on the server: only prune if item was present before fetch
        // AND was NOT updated or inserted by an out-of-band event while the fetch was in-flight
        const removedIds = syncedAt 
            ? [] 
            : Object.keys(snapshotAfterFetch).filter((id) => 
                !incomingIdSet.has(id) && snapshotAfterFetch[id] === snapshotBeforeFetch[id]
              );

        dispatch({
            type: RECEIVED_ENTITIES_DELTA,
            data: { containerId, incoming, removedIds }
        });
    };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Naive full replacement wiping in-flight WebSocket mutations
export function fetchEntitiesNaive(containerId: string) {
    return async (dispatch) => {
        const incoming = await ApiClient.getEntities(containerId);
        // BUG: Any entity received via WebSocket between API request start
        // and response return is completely wiped out of local Redux store!
        dispatch({
            type: SET_ENTITIES_OVERWRITE,
            data: { containerId, entities: keyById(incoming) }
        });
    };
}
```

**VERIFICATION METHOD**: Unit test dispatching a synthetic WebSocket `RECEIVED_ENTITY` event inside an interceptor mock (e.g., Nock/MSW) while `ApiClient.getEntities` is pending. Assert that after the fetch completes, the store retains both the fetched payload and the in-flight entity.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:19.036Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152119036",
    "title": "In-Flight Reconciled Cache Invalidation for Client-Side Delta Sync",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mattermost/mattermost",
    "source_uri": "https://github.com/mattermost/mattermost",
    "source_version": "HEAD",
    "content_hash": "b8acf7dccb4f9ab795b7e3f302d48668c0e4231fd179cdf3502da6d6c2f4bc19"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:19.036Z"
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
  "auth_token": "ba50487afb6c961a5415a1bebd0ad65126c88f5399bd66f6d0639a751798e15f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
