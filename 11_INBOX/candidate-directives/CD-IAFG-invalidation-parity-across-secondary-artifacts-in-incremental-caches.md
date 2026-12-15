# Candidate Directive: [CD-IAFG] Invalidation Parity Across Secondary Artifacts in Incremental Caches

<!-- PROVENANCE_START
{
  "source_repository": "rollup/rollup",
  "source_url": "https://github.com/rollup/rollup",
  "source_version": "d9deae0e",
  "license": "NOASSERTION",
  "timestamp": "2026-12-15T21:49:31.852Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rollup-rollup",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rollup/rollup](https://github.com/rollup/rollup) (Revision: `d9deae0e`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-15T21:49:31.852Z`  
> **Learning ID**: `learn-github-rollup-rollup`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
      : areSourcemapsEqual(cached.loadSourcemap, loadSourcemap)));

if (canReuseTransform) {
  // Safe reuse: replace map without rerunning transform
  await module.setSource(
    cached.loadSourcemap === false ? { ...cached, originalSourcemap: loadSourcemap } : cached
  );
} else {
  // Invalidate and execute transform pipeline
  await module.setSource(await transform(sourceDescription, loadSourcemap, module, pluginDriver, options));
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Primary-payload-only cache check
if (cachedModule && cachedModule.originalCode === sourceDescription.code) {
  // BUG: If sourceDescription.map changed (e.g. source maps updated by external watcher),
  // cached AST and transforms are reused with stale sourcemap mappings!
  await module.setSource(cachedModule);
  return;
}
```

**VERIFICATION METHOD**:
Run an incremental compilation harness that updates input comments or whitespace trimmed by an external pre-processor that preserves final code text but shifts sourcemap line indices. Assert that `bundle.generate({ sourcemap: true })` matches the fresh build output without cache:
```typescript
assert.notStrictEqual(updatedMap.mappings, initialMap.mappings);
assert.strictEqual(updatedMap.sourcesContent[0], UPDATED_CONTENT);
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T21:49:31.849Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797371371849",
    "title": "Invalidation Parity Across Secondary Artifacts in Incremental Caches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rollup/rollup",
    "source_uri": "https://github.com/rollup/rollup",
    "source_version": "HEAD",
    "content_hash": "5866a5e3a95d21f98b652fc17defa841136d071af2a3b9558607a1db86bc0ca0"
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
        "Harvested/verified timestamp recorded: 2026-12-15T21:49:31.849Z"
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
  "auth_token": "24137baa0c51c4ba80b85ae65200b5aabc340031f87a6ed1e3cd26fe0953ca1c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
