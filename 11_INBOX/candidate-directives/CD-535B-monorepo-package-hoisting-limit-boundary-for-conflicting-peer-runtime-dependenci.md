# Candidate Directive: [CD-535B] Monorepo Package Hoisting Limit Boundary for Conflicting Peer Runtime Dependencies

<!-- PROVENANCE_START
{
  "source_repository": "BuilderIO/builder",
  "source_url": "https://github.com/BuilderIO/builder",
  "source_version": "9a827f61",
  "license": "MIT",
  "timestamp": "2026-12-20T09:25:47.183Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-builderio-builder",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [BuilderIO/builder](https://github.com/BuilderIO/builder) (Revision: `9a827f61`).  
> **License**: MIT | **Timestamp**: `2026-12-20T09:25:47.183Z`  
> **Learning ID**: `learn-github-builderio-builder`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:25:47.183Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797758747183",
    "title": "Monorepo Package Hoisting Limit Boundary for Conflicting Peer Runtime Dependencies",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "BuilderIO/builder",
    "source_uri": "https://github.com/BuilderIO/builder",
    "source_version": "HEAD",
    "content_hash": "2b36917bddddfd14a0b86f731a021a5fef866ca1c0857ec8bc4c1d32fa4f34af"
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:25:47.183Z"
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
  "auth_token": "b11805384b16983e5ed0824f627e49aefc82f476a6b17c86255c7c2cb22965f6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
