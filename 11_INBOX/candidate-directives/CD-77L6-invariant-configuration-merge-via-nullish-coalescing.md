# Candidate Directive: [CD-77L6] Invariant Configuration Merge via Nullish Coalescing

<!-- PROVENANCE_START
{
  "source_repository": "nativewind/nativewind",
  "source_url": "https://github.com/nativewind/nativewind",
  "source_version": "e2446dc5",
  "license": "MIT",
  "timestamp": "2026-12-06T22:35:51.978Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nativewind-nativewind",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nativewind/nativewind](https://github.com/nativewind/nativewind) (Revision: `e2446dc5`).  
> **License**: MIT | **Timestamp**: `2026-12-06T22:35:51.978Z`  
> **Learning ID**: `learn-github-nativewind-nativewind`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When composing configuration objects where a higher-tier wrapper overrides a lower-tier engine's defaults, you MUST NOT use the standard object spread operator (`{ ...defaults, ...options }`) without explicitly resolving default values for nullable keys (`options?.key ?? default`). Every configurable property MUST be assigned explicitly after the spread operation or sanitized via an explicit key-preserving stripping utility.

**WHY**:
In ECMAScript, `{ defaultVal: true, ...{ defaultVal: undefined } }` yields `{ defaultVal: undefined }`. The key `defaultVal` remains present in the object with an explicit value of `undefined`. Downstream configuration parsers evaluating `Reflect.has(opts, 'key')`, `'key' in opts`, or providing fallback defaults via destructuring assignment (`const { key = true } = opts`) will treat an explicit `undefined` as overriding the target engine's default, causing silent fallback cascades, broken polyfills, or unexpected compiler warnings.

**WHEN TO APPLY**:
Apply in all Metro, Webpack, Vite, Babel, Rollup, and framework plugins where developer options are forwarded to underlying toolchains.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Complete, working, production-grade pattern (from src/metro.tsx)
import type { MetroConfig } from "metro-config";
import { withReactNativeCSS, type WithReactNativeCSSOptions } from "react-native-css/metro";

export function withNativewind<
  T extends MetroConfig | (() => Promise<MetroConfig>),
>(config: T, options?: WithReactNativeCSSOptions): T {
  return withReactNativeCSS(config, {
    // 1. Spread user options first to capture unknown/extended passthrough flags
    ...options,
    // 2. Explicitly re-assert invariant defaults over explicit undefined values
    globalClassNamePolyfill: options?.globalClassNamePolyfill ?? true,
    typescriptEnvPath: options?.typescriptEnvPath ?? "nativewind-env.d.ts",
    warnings: options?.warnings ?? "none",
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// Concrete anti-pattern to NEVER write
export function withBrokenConfigMerge<T>(config: T, options?: ConfigOptions): T {
  return underlyingToolchain(config, {
    // BUG: If options is `{ warnings: undefined, globalClassNamePolyfill: undefined }`,
    // the defaults below are completely obliterated by the subsequent spread!
    globalClassNamePolyfill: true,
    warnings: "none",
    typescriptEnvPath: "nativewind-env.d.ts",
    ...options, // Overwrites above keys with explicit `undefined`!
  });
}
```

**VERIFICATION METHOD**:
Implement a Jest suite passing explicit `undefined` values for every optional key and asserting against downstream mock arguments:
```typescript
it("preserves defaults when options are explicitly passed as undefined", () => {
  const mockEngine = jest.fn();
  withNativewind({}, { globalClassNamePolyfill: undefined, warnings: undefined, typescriptEnvPath: undefined });
  expect(mockEngine).toHaveBeenCalledWith(
    {},
    expect.objectContaining({
      globalClassNamePolyfill: true,
      warnings: "none",
      typescriptEnvPath: "nativewind-env.d.ts",
    }),
  );
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T22:35:51.976Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796596551976",
    "title": "Invariant Configuration Merge via Nullish Coalescing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nativewind/nativewind",
    "source_uri": "https://github.com/nativewind/nativewind",
    "source_version": "HEAD",
    "content_hash": "084cc1c508e8ff50467b96b56f9588c96646b40b03a9c484d07cf8cbc90aa907"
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
        "Harvested/verified timestamp recorded: 2026-12-06T22:35:51.976Z"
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
  "auth_token": "a9ff393a4bf00879f40ca71d4b2e392c3889b5bad0dc88b8a6aa86cfc48cb23a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
