# Candidate Directive: [CD-STM8] Client-Side Race-Condition Invalidation Guard for Async Streams

<!-- PROVENANCE_START
{
  "source_repository": "oracle-devrel/oracle-ai-developer-hub",
  "source_url": "https://github.com/oracle-devrel/oracle-ai-developer-hub",
  "source_version": "5ea8ccdc",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-09T08:15:53.072Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oracle-devrel-oracle-ai-developer-hub",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub) (Revision: `5ea8ccdc`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-09T08:15:53.072Z`  
> **Learning ID**: `learn-github-oracle-devrel-oracle-ai-developer-hub`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an asynchronous web client (React/Vue/Svelte) issues fetch or stream requests driven by user input (search input, filters, tabs, or selections), the component **MUST** maintain an incremental reference counter (`useRef(0)`) or `AbortController`. The local state **MUST NOT** be updated if the request's captured tick counter does not match the active mutable ref pointer upon completion.

**WHY**:
Network latency is non-deterministic. If a user types "A", triggering request #1 (taking 800ms), and then quickly types "AB", triggering request #2 (taking 200ms), request #2 finishes first and renders "AB" results. When request #1 finally completes at 800ms, it clobbers the state with stale results for "A", leaving the UI out-of-sync with the input box.

**WHEN TO APPLY**:
All async search bars, filter panels, recommendation cards, and tab-switched queries where new network dispatches supersede earlier pending queries.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { useState, useRef } from 'react';

export function useGuardedSearch<T>(fetchFn: (query: string) => Promise<T[]>) {
  const [data, setData] = useState<T[]>([]);
  const [isLoading, setIsLoading] = useState<boolean>(false);
  const [error, setError] = useState<string | null>(null);
  const requestId = useRef<number>(0);

  const executeSearch = async (query: string): Promise<void> => {
    // Increment reference monotonically on every new invocation
    const currentRequest = ++requestId.current;
    setIsLoading(true);
    setError(null);

    try {
      const results = await fetchFn(query);
      // Hard Boundary: Drop payload if a newer request was dispatched in the interim
      if (currentRequest === requestId.current) {
        setData(results);
      }
    } catch (err: unknown) {
      if (currentRequest === requestId.current) {
        setData([]);
        setError(err instanceof Error ? err.message : 'Unknown communication failure');
      }
    } finally {
      if (currentRequest === requestId.current) {
        setIsLoading(false);
      }
    }
  };

  return { data, isLoading, error, executeSearch };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blind async resolution.
// Race conditions will arbitrarily overwrite recent queries with slow, stale responses.
const handleSearch = async (query: string) => {
  setIsLoading(true);
  const res = await api.search(query);
  setData(res.data); // CRITICAL RACE: Zero check whether 'query' is still current!
  setIsLoading(false);
};
```

**VERIFICATION METHOD**:
Implement a Playwright or Vitest mock test introducing an artificial 50ms delay for request #1 and a 10ms delay for request #2. Assert that after both promises resolve, `data` exclusively contains the payload of request #2.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:15:53.071Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804153071",
    "title": "Client-Side Race-Condition Invalidation Guard for Async Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oracle-devrel/oracle-ai-developer-hub",
    "source_uri": "https://github.com/oracle-devrel/oracle-ai-developer-hub",
    "source_version": "HEAD",
    "content_hash": "eb18a01ec95736c11717585e83776f7e68ae728ac2b6418d5bbe16bb5829a4da"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:15:53.071Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "425fdd31e1417d0d0916321828c27adfe50c7c3ae2a99bf97ef3483f7f2a6c32"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
