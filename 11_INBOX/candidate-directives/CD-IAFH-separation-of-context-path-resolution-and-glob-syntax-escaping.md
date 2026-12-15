# Candidate Directive: [CD-IAFH] Separation of Context Path Resolution and Glob Syntax Escaping

<!-- PROVENANCE_START
{
  "source_repository": "rollup/rollup",
  "source_url": "https://github.com/rollup/rollup",
  "source_version": "d9deae0e",
  "license": "NOASSERTION",
  "timestamp": "2026-12-15T21:49:31.853Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rollup-rollup",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rollup/rollup](https://github.com/rollup/rollup) (Revision: `d9deae0e`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-15T21:49:31.853Z`  
> **Learning ID**: `learn-github-rollup-rollup`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When resolving user-supplied glob expressions against runtime filesystem roots (e.g., `process.cwd()`), path normalization and base directory anchoring MUST execute BEFORE escaping characters that have semantic meaning in the glob engine (`*`, `?`, `[`, `]`, `(`, `)`, `{`, `}`, `+`, `^`, `$`). Only segments inherited from the physical environment path MUST be escaped; user-defined glob pattern tokens MUST be preserved.

**WHY**:
Escaping filesystem path characters prior to resolution destroys native path operations (such as Windows drive letters, UNC shares, and relative traversals `../`). Conversely, passing unescaped physical path segments directly into glob compilers (e.g., `picomatch`) causes directories containing characters like `(` or `[` (common in CI agents, enterprise directories, or build roots) to be misinterpreted as pattern groups or character classes, preventing hook and filter matching.

**WHEN TO APPLY**:
Any tool accepting glob patterns that resolve against arbitrary runtime working directories (CLI argument parsers, plugin filters, file watchers).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern from src/utils/pluginFilter.ts
const DRIVE_PREFIX_REGEX = /^[A-Za-z]:/;
const GLOB_CHARACTERS_REGEX = /[-^$*+?.()|[\\]{}]/g;

function countWrittenSegments(normalizedGlob: string): number {
  let count = 0;
  for (const segment of normalizedGlob.replace(DRIVE_PREFIX_REGEX, '').split('/')) {
    if (segment === '..') {
      count = Math.max(count - 1, 0);
    } else if (segment !== '.' && segment !== '') {
      count++;
    }
  }
  return count;
}

function escapeGlobCharacters(pathSegment: string): string {
  return pathSegment.replace(GLOB_CHARACTERS_REGEX, '\\$&');
}

export function getMatcherString(glob: string, cwd: string): string {
  if (glob.startsWith('**') || isAbsolute(glob)) {
    return normalize(glob);
  }
  const normalizedGlob = normalize(glob);
  // 1. Resolve against native cwd FIRST to preserve OS path semantics
  const resolvedPath = normalize(resolve(cwd, normalizedGlob));
  const matcherSegments = resolvedPath.split('/');
  
  // 2. Determine boundary between base directory segments and pattern segments
  const writtenCount = countWrittenSegments(normalizedGlob);
  const inheritedSegmentCount = matcherSegments.length - writtenCount;
  
  // 3. Escape ONLY inherited base segments; keep user pattern unescaped
  return matcherSegments
    .map((segment, index) =>
      index < inheritedSegmentCount ? escapeGlobCharacters(segment) : segment
    )
    .join('/');
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Resolving raw string concatenation or escaping before resolve
const glob = path.resolve(cwd, userGlob);
const matcher = picomatch(glob); 
// BUG: If cwd is "/projects/(build)/app", "(" and ")" are parsed as capture groups!
```

**VERIFICATION METHOD**:
Execute path filter matching within a working directory containing reserved glob characters:
```javascript
const cwd = '/workspace/test-(alpha)/packages';
const pattern = 'src/*.ts';
const matcher = picomatch(getMatcherString(pattern, cwd), { dot: true });
assert.strictEqual(matcher('/workspace/test-(alpha)/packages/src/index.ts'), true);
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T21:49:31.853Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797371371853",
    "title": "Separation of Context Path Resolution and Glob Syntax Escaping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rollup/rollup",
    "source_uri": "https://github.com/rollup/rollup",
    "source_version": "HEAD",
    "content_hash": "09c6cc3c524a0e92de78c227f2c8aa3244d41115f06512ddeec02c8521760be2"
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
        "Harvested/verified timestamp recorded: 2026-12-15T21:49:31.853Z"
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
  "auth_token": "1f24ca84bf5e26adc759e32ba479fda9be61ff6511c922313f3f05d8e4dab577"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
