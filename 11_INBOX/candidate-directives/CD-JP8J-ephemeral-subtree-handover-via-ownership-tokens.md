# Candidate Directive: [CD-JP8J] Ephemeral Subtree Handover via Ownership Tokens

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form/react-hook-form",
  "source_url": "https://github.com/react-hook-form/react-hook-form",
  "source_version": "6b1712d6",
  "license": "MIT",
  "timestamp": "2026-12-26T10:43:09.571Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-hook-form-react-hook-form",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) (Revision: `6b1712d6`).  
> **License**: MIT | **Timestamp**: `2026-12-26T10:43:09.571Z`  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When an unmounting component's cleanup effect runs concurrently with or after a newly mounting replacement component on the same shared mutable resource path, the resource cleanup MUST verify ownership via a unique instance identity reference before deregistering or purging that path.

**WHY**:
In React concurrency (and StrictMode mount-unmount-mount cycles) or list reconciliations (e.g., field arrays), a new component registers its DOM node or hook ref before the old component executing on that same path unmounts. If the unmount effect cleans up solely based on the path string (`unregister(name)`), it purges the newly mounted component’s registration, severing the link to the core form engine and discarding fresh user mutations.

**WHEN TO APPLY**:
Any headless state store, form engine, or DOM ref registry where unmount teardown actions run against keyed paths that can be re-acquired by replacement components in the same render tick.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Shared registry data structure
type ResourceRecord = {
  ref: HTMLElement | null;
  mount: boolean;
  _owner?: object; // Unique token identifying the active hook instance
};

export function useResourceController(name: string, registry: Map<string, ResourceRecord>) {
  // 1. Stable unique instance identifier
  const instanceToken = React.useRef<{ id: symbol }>({ id: Symbol(name) });

  // 2. Synchronously claim ownership before passive cleanup effects fire
  useIsomorphicLayoutEffect(() => {
    const record = registry.get(name);
    if (record) {
      record._owner = instanceToken.current;
    }
  }, [name, registry]);

  // 3. Register resource
  React.useEffect(() => {
    let record = registry.get(name);
    if (!record) {
      record = { ref: null, mount: true };
      registry.set(name, record);
    }
    record._owner = instanceToken.current;

    // 4. Teardown with ownership verification
    return () => {
      const currentRecord = registry.get(name);
      // Abort cleanup if another instance has already taken over ownership
      if (currentRecord?._owner && currentRecord._owner !== instanceToken.current) {
        return;
      }
      // Safe to purge
      registry.delete(name);
    };
  }, [name, registry]);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blind teardown based purely on path string
React.useEffect(() => {
  register(path);
  return () => {
    // BUG: If another hook registered 'path' during re-render/re-order,
    // this unregister purges the NEW component's state and refs!
    unregister(path);
  };
}, [path]);
```

**VERIFICATION METHOD**:
Mount an array of inputs with auto-cleanup (`shouldUnregister: true`). Execute an atomic operation that replaces the array entries (e.g., replace row 0 with row 1). Assert that the input at index 0 remains registered and retains the replacement value:
```typescript
test('preserves replacement field registration during unmount handover', () => {
  const { result } = renderHook(() => useForm({ shouldUnregister: true }));
  // Mount component A at 'list.0', replace with component B at 'list.0'
  // Verify registry.get('list.0') is not undefined post-render
  expect(result.current.getValues('list.0.name')).toBe('new-value');
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:43:09.569Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281789569",
    "title": "Ephemeral Subtree Handover via Ownership Tokens",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form/react-hook-form",
    "source_uri": "https://github.com/react-hook-form/react-hook-form",
    "source_version": "HEAD",
    "content_hash": "e974ebc37101c7928d0c3a21aaf4ec1cb7a71ecd9d0a0e60ba20f671ac149f38"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:43:09.569Z"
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
  "auth_token": "90af8b4f49c847a090571e114d5bfadb13c0c974bd088e2f120898f09d0a7cf8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
