# Candidate Directive: [CD-E83N] Upstream Resource Relocation & Redirect Canonicalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing/open-source-ios-apps",
  "source_url": "https://github.com/dkhamsing/open-source-ios-apps",
  "source_version": "87b8deaa",
  "license": "CC0-1.0",
  "timestamp": "2026-12-13T08:11:12.899Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dkhamsing-open-source-ios-apps",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps) (Revision: `87b8deaa`).  
> **License**: CC0-1.0 | **Timestamp**: `2026-12-13T08:11:12.899Z`  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    end
  end
end
```

**NEGATIVE CONSTRAINT**:
```ruby
# ANTI-PATTERN: Blindly trusting URLs without checking API canonical identity
def check_url_bad(url)
  # Simple ping masks renames and organization ownership transfers
  res = Net::HTTP.get_response(URI(url))
  # Follows redirect automatically or returns 301, leaving stale pointer in database
  return url if res.code.to_i == 200 || res.code.to_i == 301
  # Risk: Repository might now be owned by a squatter who claimed the abandoned handle!
end
```

**VERIFICATION METHOD**:
Run an automated nightly job that validates `source` URLs against the GitHub REST API and rejects any entries whose current `full_name` does not match the URL string:
```bash
bundle exec ruby .github/inspect.rb --verify-canonical-sources
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:11:12.898Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797149472898",
    "title": "Upstream Resource Relocation & Redirect Canonicalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing/open-source-ios-apps",
    "source_uri": "https://github.com/dkhamsing/open-source-ios-apps",
    "source_version": "HEAD",
    "content_hash": "041f32f19db4e6c6d9bd7a4eb90fb0cf2b1668f6203a6f9fd7bfff0dc67bff14"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:11:12.898Z"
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
  "auth_token": "f8805d17df1ee4c4dc4b66f6bde12eddea74906c722bdb13281741f3d2ec9323"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
