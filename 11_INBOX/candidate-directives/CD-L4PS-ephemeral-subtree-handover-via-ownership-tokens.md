# Candidate Directive: [CD-L4PS] Ephemeral Subtree Handover via Ownership Tokens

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:44:16.285Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281856285",
    "title": "Ephemeral Subtree Handover via Ownership Tokens",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form-react-hook-form-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a99e3b3eca385fcd7e17ec88f492df83840a77c1d1366e61871f0b4ac7a61c9b"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-26T10:44:16.285Z"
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
  "auth_token": "689bb946b8be840debe780a87f71db83cb8d5a549d7aaf7fc7f34ee709688603"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
