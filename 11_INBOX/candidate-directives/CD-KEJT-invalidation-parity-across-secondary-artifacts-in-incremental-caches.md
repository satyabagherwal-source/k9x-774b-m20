# Candidate Directive: [CD-KEJT] Invalidation Parity Across Secondary Artifacts in Incremental Caches

<!-- PROVENANCE_START
{
  "source_repository": "rollup-rollup-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T21:51:10.284Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rollup-rollup-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rollup-rollup-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T21:51:10.284Z`  
> **Learning ID**: `LEARN-EVO-rollup-rollup-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When caching an expensive pure transformation $y = f(x, c)$ where $x$ is primary payload (source code) and $c$ is secondary context (sourcemap, compiler flags, plugin options), the cache key or equality check MUST test both $x$ and all utilized properties of $c$. If $f$ is lazily evaluated or conditionally reads $c$, the cache metadata MUST explicitly track whether $c$ was consumed (`read: boolean`). If $c$ was not consumed, the cached output MAY be reused with $c$ updated in place; if $c$ was consumed, any variance in $c$ MUST trigger invalidation.

**WHY**:
Comparing only the primary payload ($x$) causes silent stale-artifact propagation when external build tools (e.g., CSS preprocessors, transpilers, instrumenters) alter sourcemaps or metadata without altering output code characters. Downstream consumers receive binary output matching new code but sourcemaps pointing to obsolete offsets, breaking breakpoints, profiling, and legal/license compliance.

**WHEN TO APPLY**:
Build tools, compiler pipelines, LSP servers, and caching transpilers where multiple inputs (code, AST, sourcemap, environment tokens) produce bundled artifacts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern from src/utils/decodedSourcemap.ts and src/ModuleLoader.ts
export type TrackedLoadSourcemap = Pick<
  ExistingRawSourceMap,
  'mappings' | 'names' | 'sourceRoot' | 'sources' | 'sourcesContent'
>;

function areArraysEqual<T>(a: readonly T[] | undefined, b: readonly T[] | undefined): boolean {
  if (a === b) return true;
  if (!a || !b || a.length !== b.length) return false;
  for (let i = 0; i < a.length; i++) {
    // Treat JSON serialization artifacts (sparse holes/undefined) identically to null
    if ((a[i] ?? null) !== (b[i] ?? null)) return false;
  }
  return true;
}

export function areSourcemapsEqual(
  cachedMap: TrackedLoadSourcemap | null,
  loadMap: ExistingDecodedSourceMap | null
): boolean {
  if (cachedMap === loadMap) return true;
  if (!cachedMap || !loadMap) return false;
  return (
    (cachedMap.sourceRoot || '.') === (loadMap.sourceRoot || '.') &&
    cachedMap.mappings === getEncodedMappings(loadMap) &&
    areArraysEqual(cachedMap.sources, loadMap.sources) &&
    areArraysEqual(cachedMap.names, loadMap.names) &&
    areArraysEqual(cachedMap.sourcesContent, loadMap.sourcesContent)
  );
}

// In ModuleLoader cache resolution:
const canReuseTransform =
  cached &&
  loadSourcemap !== undefined &&
  (cached.loadSourcemap === false || // false indicates the transform hook never queried the map
    (cached.loadSourcemap === undefined
      ? cached.originalSourcemap == null && loadSourcemap === null

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T21:51:10.500Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797371470500",
    "title": "Invalidation Parity Across Secondary Artifacts in Incremental Caches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rollup-rollup-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "15b102e7e4f7d4c76e10e031bb0f73638fb81bf747345e98bd891aa1fca6b01b"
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
        "Harvested/verified timestamp recorded: 2026-12-15T21:51:10.501Z"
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
  "auth_token": "c7ffc56da21ede21be8a1cba822676fcb35dd3bbeeacc3473688900d43bb7c97"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
