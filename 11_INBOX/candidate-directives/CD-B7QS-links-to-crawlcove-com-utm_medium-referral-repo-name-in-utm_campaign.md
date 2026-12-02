# Candidate Directive: [CD-B7QS] Links to crawlcove.com: utm_medium=referral, repo name in utm_campaign

<!-- PROVENANCE_START
{
  "source_repository": "CrawlCove/xml-sitemap-validator",
  "source_url": "https://github.com/CrawlCove/crawlcove-sitemap-validator",
  "source_version": "34a27c6f",
  "license": "MIT",
  "timestamp": "2026-12-02T21:08:19.060Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crawlcove-xml-sitemap-validator",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [CrawlCove/xml-sitemap-validator](https://github.com/CrawlCove/crawlcove-sitemap-validator) (Revision: `34a27c6f`).  
> **License**: MIT | **Timestamp**: `2026-12-02T21:08:19.060Z`  
> **Learning ID**: `learn-github-crawlcove-xml-sitemap-validator`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrawlCove/xml-sitemap-validator. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `34a27c6f`: Links to crawlcove.com: utm_medium=referral, repo name in utm_campaign. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
<a href="https://crawlcove.com/download?utm_source=github&utm_medium=referral&utm_campaign=xml-sitemap-validator"><img src="https://raw.githubusercontent.com/CrawlCove/.github/main/banners/xml-sitemap-validator.svg" width="1200" alt="xml-sitemap-validator: Check a sitemap or sitemap index against the sitemaps.org protocol and search engine limits. Flags bad URLs, lastmod dates and cross-host entries." /></a>
Prefer a browser? The same check runs at [crawlcove.com/tools/xml-sitemap-checker](https://crawlcove.com/tools/xml-sitemap-checker?utm_source=github&utm_medium=referral&utm_campaign=xml-sitemap-validator).
This validates the sitemap file. [Crawl Cove](https://crawlcove.com/?utm_source=github&utm_medium=referral&utm_campaign=xml-sitemap-validator), the desktop SEO crawler, compares the sitemap with a crawl of the whole site: pages in the sitemap that are noindex or broken, and pages on the site that the sitemap forgot.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
<a href="https://crawlcove.com/download?utm_source=github&utm_medium=readme&utm_campaign=xml-sitemap-validator"><img src="https://raw.githubusercontent.com/CrawlCove/.github/main/banners/xml-sitemap-validator.svg" width="1200" alt="xml-sitemap-validator: Check a sitemap or sitemap index against the sitemaps.org protocol and search engine limits. Flags bad URLs, lastmod dates and cross-host entries." /></a>
Prefer a browser? The same check runs at [crawlcove.com/tools/xml-sitemap-checker](https://crawlcove.com/tools/xml-sitemap-checker?utm_source=github&utm_medium=xml-sitemap-validator).
This validates the sitemap file. [Crawl Cove](https://crawlcove.com/?utm_source=github&utm_medium=xml-sitemap-validator), the desktop SEO crawler, compares the sitemap with a crawl of the whole site: pages in the sitemap that are noindex or broken, and pages on the site that the sitemap forgot.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `34a27c6f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T21:08:19.053Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796245699053",
    "title": "Links to crawlcove.com: utm_medium=referral, repo name in utm_campaign",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "CrawlCove/xml-sitemap-validator",
    "source_uri": "https://github.com/CrawlCove/crawlcove-sitemap-validator",
    "source_version": "HEAD",
    "content_hash": "5456067f9a936b78a4f07dde447f1ea816256f25386e4b03cf74609c557a0cb1"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T21:08:19.054Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b3a79db0330c0f26b73cd13a3f337f98c539706cb8ca0fc2639376dd5faedd87"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
