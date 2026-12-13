# Candidate Directive: [CD-EW0A] Upstream Resource Relocation & Redirect Canonicalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing-open-source-ios-apps-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:11:43.759Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-dkhamsing-open-source-ios-apps-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing-open-source-ios-apps-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:11:43.759Z`  
> **Learning ID**: `LEARN-EVO-dkhamsing-open-source-ios-apps-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When maintaining indexes of external network assets or third-party Git repositories, the ingest pipeline MUST actively monitor HTTP 301/308 redirects and API transfer headers, canonicalizing upstream `owner/repo` changes into the source ledger. The system MUST NOT rely indefinitely on platform redirects.

**WHY**:
Upstream repositories that are renamed or transferred leave stale namespace references. Over time:
1. Former usernames or repository slugs can be re-registered by malicious third parties (repo squatting / dependency confusion / namespace hijacking), serving malicious code to users who clone from the catalog.
2. Incomplete or deprecated redirects cause secondary HTTP round-trips, breaking automated tools or failing when platform redirect limits are reached.

**WHEN TO APPLY**:
Apply to all distributed resource scrapers, package managers, catalog engines, and dependency managers storing external GitHub/GitLab repository URLs.

**VERIFIED IMPLEMENTATION PATTERN**:
```ruby
# frozen_string_literal: true
require 'net/http'
require 'uri'
require 'json'

module CanonicalUrlResolver
  GITHUB_API_PATTERN = %r{https?://github\.com/(?<owner>[^/]+)/(?<repo>[^/]+?)(?:\.git|/)?$}

  def self.resolve_canonical_repo(url, github_token)
    match = url.match(GITHUB_API_PATTERN)
    return url unless match

    owner, repo = match[:owner], match[:repo]
    uri = URI("https://api.github.com/repos/#{owner}/#{repo}")
    
    req = Net::HTTP::Get.new(uri)
    req['Authorization'] = "Bearer #{github_token}"
    req['Accept'] = 'application/vnd.github.v3+json'
    req['User-Agent'] = 'Catalog-Canonical-Audit/1.0'

    res = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) { |http| http.request(req) }

    case res.code.to_i
    when 200
      body = JSON.parse(res.body)
      # Return canonical nameWithOwner (resolves transfers and renames)
      canonical_slug = body['full_name']
      "https://github.com/#{canonical_slug}"
    when 301, 302, 307, 308
      # Follow and canonicalize
      redirect_uri = URI(res['Location'])
      redirect_uri.to_s
    when 404, 410
      :tombstoned
    else
      raise "Unexpected upstream status code: #{res.code}"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:11:43.881Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797149503881",
    "title": "Upstream Resource Relocation & Redirect Canonicalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing-open-source-ios-apps-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "006c542aba2a062243eaa16e84ce72e7e5b49271444eba98b804bb493a56db5e"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:11:43.881Z"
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
  "auth_token": "e5bedea9cfb23c982d6038981eff10ccf15aea0456e769bd0792fd190496e751"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
