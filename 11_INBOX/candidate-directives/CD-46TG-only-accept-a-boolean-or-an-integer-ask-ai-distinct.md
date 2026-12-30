# Candidate Directive: [CD-46TG] only accept a boolean or an integer Ask AI distinct

<!-- PROVENANCE_START
{
  "source_repository": "meta/docusaurus",
  "source_url": "https://github.com/facebook/docusaurus",
  "source_version": "b6e584a7",
  "license": "MIT",
  "timestamp": "2026-12-30T04:05:52.132Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meta-docusaurus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meta/docusaurus](https://github.com/facebook/docusaurus) (Revision: `b6e584a7`).  
> **License**: MIT | **Timestamp**: `2026-12-30T04:05:52.132Z`  
> **Learning ID**: `learn-github-meta-docusaurus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/docusaurus-theme-search-algolia/src/__tests__/validateThemeConfig.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meta/docusaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `880c98d2`: theme-search-algolia): only accept a boolean or an integer Ask AI distinct. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/docusaurus-theme-search-algolia/src/__tests__/validateThemeConfig.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
      it.each([true, 2] as const)(
        'accepts all search parameters with distinct %j',
        (distinct) => {
          const algolia = {
            appId: 'BH4D9OD16A',
            indices: ['index'],
            apiKey: 'apiKey',
            askAi: {
              agentId: '11111111-2222-4333-8444-555555555555',
              searchParameters: {
                'ai-index': {
                  facetFilters: ['language:en', 'version:current'],
                  filters: 'type:docs',
                  attributesToRetrieve: ['content', 'url'],
                  restrictSearchableAttributes: ['content'],
                  distinct,
                },
              },
            },
          } satisfies AlgoliaInput;

          expect(testValidateThemeConfig(algolia)).toEqual({
            algolia: {
              ...DEFAULT_CONFIG,
              ...algolia,
              askAi: {
                ...algolia.askAi,
                apiKey: algolia.apiKey,
                appId: algolia.appId,
              },
            },
          });
        },
      );

      it.each([
        [
          'url',
          '"algolia.askAi.searchParameters.ai-index.distinct" must be one of [b
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
      it('accepts all search parameters', () => {
        const algolia = {
            searchParameters: {
              'ai-index': {
                facetFilters: ['language:en', 'version:current'],
                filters: 'type:docs',
                attributesToRetrieve: ['content', 'url'],
                restrictSearchableAttributes: ['content'],
                distinct: true,
              },
            },
        } satisfies AlgoliaInput;
        expect(testValidateThemeConfig(algolia)).toEqual({
          algolia: {
            ...DEFAULT_CONFIG,
            ...algolia,
            askAi: {
              ...algolia.askAi,
              apiKey: algolia.apiKey,
              appId: algolia.appId,
            },
          },
        });
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `880c98d2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T04:05:52.130Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798603552130",
    "title": "only accept a boolean or an integer Ask AI distinct",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meta/docusaurus",
    "source_uri": "https://github.com/facebook/docusaurus",
    "source_version": "HEAD",
    "content_hash": "7eefbc4ecc6b049590f4ebaecc9cde7241e9415261d9e9802a31b110aacdb7fc"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T04:05:52.130Z"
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
  "auth_token": "2dcba03bdaacee88b63ecab9d078d09269f2aa129ff51138b641bbeb142e1064"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
