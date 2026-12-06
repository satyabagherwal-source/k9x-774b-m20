# Candidate Directive: [CD-7SCP] Invariant Configuration Merge via Nullish Coalescing

<!-- PROVENANCE_START
{
  "source_repository": "nativewind-nativewind-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T22:36:18.763Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nativewind-nativewind-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nativewind-nativewind-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T22:36:18.763Z`  
> **Learning ID**: `LEARN-EVO-nativewind-nativewind-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T22:36:18.886Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796596578886",
    "title": "Invariant Configuration Merge via Nullish Coalescing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nativewind-nativewind-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0e3c450a91bd20f3054fdfe8accfbf7c866fa3757c2b321ef4ec411115ec0027"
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
        "Harvested/verified timestamp recorded: 2026-12-06T22:36:18.887Z"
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
  "auth_token": "4505cc74ed2b9d9c594c88e45b80d98379d9772e440adf254cc1f26df25c8c55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
