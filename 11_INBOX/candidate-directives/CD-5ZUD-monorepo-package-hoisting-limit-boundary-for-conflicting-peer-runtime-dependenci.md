# Candidate Directive: [CD-5ZUD] Monorepo Package Hoisting Limit Boundary for Conflicting Peer Runtime Dependencies

<!-- PROVENANCE_START
{
  "source_repository": "builderio-builder-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T09:26:29.346Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-builderio-builder-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [builderio-builder-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T09:26:29.346Z`  
> **Learning ID**: `LEARN-EVO-builderio-builder-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In monorepos running multiple major versions of a monolithic framework (e.g., Angular 17, 19, 21 or React 17, 18, 19) simultaneously for SSR/E2E matrix verification, workspace packages MUST define explicit dependency hoisting boundaries (e.g., `hoistingLimits: workspaces` in `.yarnrc.yml` or Yarn package manifests).

**WHY**:
Package managers (Yarn modern, pnpm, npm) aggressively hoist identical package names to the root `node_modules`. If an SSR test fixture imports framework version $N+2$ while another fixture imports version $N$, hoisting can lift $N+2$ to the workspace root. The shared SDK compiled against version $N$ will link against the hoisted root instance, causing dual-instance dependency injection crashes (e.g., Angular runtime error `NG0200`, React invalid hook call from dual React core imports) and silent test suite contamination.

**WHEN TO APPLY**:
Poly-version test suites, SDK test harnesses running cross-version matrix tests, and plugin ecosystems.

**VERIFIED IMPLEMENTATION PATTERN**:
```json
{
  "name": "@builder.io/angular-21-ssr",
  "private": true,
  "installConfig": {
    "hoistingLimits": "workspaces"
  },
  "dependencies": {
    "@angular/core": "^21.0.0",
    "@angular/platform-server": "^21.0.0"
  }
}
```
And in `.yarnrc.yml`:
```yaml
nmHoistingLimits: workspaces
```

**NEGATIVE CONSTRAINT**:
```json
// ANTI-PATTERN: Leaving hoisting unrestricted in multi-version framework monorepos
{
  "name": "@builder.io/angular-21-ssr",
  "private": true
  // Without hoistingLimits, yarn hoists @angular/core@21 to monorepo root.
  // angular-17 app will then resolve DI tokens from Angular 21, throwing NG0200!
}
```

**VERIFICATION METHOD**:
Automated build script checking resolved node module paths:
```bash
node -e "
  const a17 = require.resolve('@angular/core', { paths: ['./packages/sdks-tests/angular-17'] });
  const a21 = require.resolve('@angular/core', { paths: ['./packages/sdks-tests/angular-21-ssr'] });
  if (a17.includes('node_modules/@angular') && a17 === a21) {
    console.error('Hoisting leak detected: angular-17 and angular-21 resolved to identical root package!');
    process.exit(1);
  }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:26:29.557Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797758789557",
    "title": "Monorepo Package Hoisting Limit Boundary for Conflicting Peer Runtime Dependencies",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "builderio-builder-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c7df8ade1a24ed5a7f7dbe5d2255a30357b8d9719c3affa91766fa6425dd1807"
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:26:29.557Z"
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
  "auth_token": "8388df774c6546efc1ad7976ef14241a649a81bb99e4f982770629763c7c062c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
