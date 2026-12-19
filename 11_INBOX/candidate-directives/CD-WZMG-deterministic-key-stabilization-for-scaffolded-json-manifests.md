# Candidate Directive: [CD-WZMG] Deterministic Key Stabilization for Scaffolded JSON Manifests

<!-- PROVENANCE_START
{
  "source_repository": "callstack/react-native-builder-bob",
  "source_url": "https://github.com/callstack/react-native-builder-bob",
  "source_version": "ac4eae08",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-19T09:59:48.568Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-callstack-react-native-builder-bob",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack/react-native-builder-bob](https://github.com/callstack/react-native-builder-bob) (Revision: `ac4eae08`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-19T09:59:48.568Z`  
> **Learning ID**: `learn-github-callstack-react-native-builder-bob`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When mutating or synthesizing `package.json` files or serialized AST structures during scaffolding or tool configuration, dependency dictionaries (`dependencies`, `devDependencies`, `peerDependencies`) and root manifest keys MUST be lexicographically sorted before writing to disk.

**WHY**:
Non-deterministic object key ordering produces noisy git diffs, breaks reproducible builds, causes merge conflicts across branches, and invalidates build cache keys (such as Turborepo, Nx, or GitHub Actions cache hashes) that hash `package.json` bytes without semantic parsing.

**WHEN TO APPLY**:
All template generators, AST transform codemods, package configuration injectors, and lockfile mutators.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export function sortObjectKeys<T extends Record<string, unknown>>(obj: T): T {
  const sortedKeys = Object.keys(obj).sort() as (keyof T)[];
  
  return sortedKeys.reduce<T>((accumulator, key) => {
    accumulator[key] = obj[key];
    return accumulator;
  }, {} as T);
}

export function stabilizePackageJson<T extends Record<string, any>>(manifest: T): T {
  const dependencySections = ['dependencies', 'devDependencies', 'peerDependencies', 'optionalDependencies'];
  const stabilized = { ...manifest };

  for (const section of dependencySections) {
    if (stabilized[section] && typeof stabilized[section] === 'object' && !Array.isArray(stabilized[section])) {
      stabilized[section] = sortObjectKeys(stabilized[section]);
    }
  }

  return stabilized;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Object spread without sorting appends new keys at arbitrary engine-dependent
// positions, creating oscillating git diffs on subsequent generator runs.
examplePackageJson.dependencies = {
  ...examplePackageJson.dependencies,
  'react-dom': reactVersion,
};
await fs.writeJson(examplePkgPath, examplePackageJson, { spaces: 2 });
```

**VERIFICATION METHOD**:
Enforce alphabetical key invariant via snapshot and assertion:
```typescript
import { test, expect } from 'vitest';
import { sortObjectKeys } from './sortObjectKeys.ts';

test('sortObjectKeys strictly enforces lexicographical order', () => {
  const input = { zebra: '1.0.0', alpha: '2.0.0', beta: '3.0.0' };
  const sorted = sortObjectKeys(input);
  expect(Object.keys(sorted)).toEqual(['alpha', 'beta', 'zebra']);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:59:48.567Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674388567",
    "title": "Deterministic Key Stabilization for Scaffolded JSON Manifests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "callstack/react-native-builder-bob",
    "source_uri": "https://github.com/callstack/react-native-builder-bob",
    "source_version": "HEAD",
    "content_hash": "7b5385b8232aa2d85fa6a6b9ea5bc86176c44047f2892e6837303139f1282bb7"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:59:48.567Z"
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
  "auth_token": "a97ed903fdf99c49c84ddb26dbcc2fc567b4b0a9513b29a47abb800ee334ce3e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
