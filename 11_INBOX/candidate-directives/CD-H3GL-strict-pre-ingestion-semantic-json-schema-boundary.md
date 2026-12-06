# Candidate Directive: [CD-H3GL] Strict Pre-Ingestion Semantic JSON Schema Boundary

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing/open-source-ios-apps",
  "source_url": "https://github.com/dkhamsing/open-source-ios-apps",
  "source_version": "be1160bd",
  "license": "CC0-1.0",
  "timestamp": "2026-12-06T08:43:44.709Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dkhamsing-open-source-ios-apps",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps) (Revision: `be1160bd`).  
> **License**: CC0-1.0 | **Timestamp**: `2026-12-06T08:43:44.709Z`  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Before any serialized record is accepted into an open directory database, the payload MUST be validated against a formal JSON schema defining:
1. Complete list of allowed keys (disallowing extraneous attributes via `additionalProperties: false`).
2. Exact string patterns for HTTP/HTTPS URI references.
3. Enum-constrained vocabulary for taxonomies/categories.
4. Mandatory descriptive string boundaries (minimum and maximum character lengths).

**WHY**:
Community-driven pull requests frequently introduce typos in category identifiers (`"productvity"` instead of `"productivity"`), invalid App Store URLs containing tracking parameters or malformed IDs, or descriptions with redundant tokens (such as "An iOS app that..."). Unrestricted schemas permit arbitrary field injections that break downstream code generators via `NoMethodError` or unescaped HTML characters.

**WHEN TO APPLY**:
Every system ingesting external, crowdsourced, or user-submitted structured JSON.

**VERIFIED IMPLEMENTATION PATTERN**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["projects", "categories"],
  "additionalProperties": false,
  "properties": {
    "categories": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "title"],
        "additionalProperties": false,
        "properties": {
          "id": { "type": "string", "pattern": "^[a-z0-9-]+$" },
          "title": { "type": "string", "minLength": 2, "maxLength": 50 }
        }
      }
    },
    "projects": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["title", "category-ids", "description", "source"],
        "additionalProperties": false,
        "properties": {
          "title": { "type": "string", "minLength": 1, "maxLength": 100 },
          "category-ids": {
            "type": "array",
            "items": { "type": "string", "pattern": "^[a-z0-9-]+$" },
            "minItems": 1
          },
          "tags": {
            "type": "array",
            "items": { "type": "string", "pattern": "^[a-z0-9#+.-]+$" }
          },
          "description": {
            "type": "string",
            "minLength": 10,
            "maxLength": 280,
            "pattern": "^(?!.*(?i:ios|open[- ]source)).*$"
          },
          "source": {
            "type": "string",
            "format": "uri",
            "pattern": "^https://github\\.com/[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+"
          },
          "homepage": { "type": "string", "format": "uri" },
          "itunes": {
            "type": "string",
            "pattern": "^https://apps\\.apple\\.com/([a-z]{2}/)?app/.*id[0-9]+"
          },
          "license": { "type": "string", "pattern": "^[a-z0-9_.-]+$" },
          "screenshots": {
            "type": "array",
            "items": { "type": "string", "format": "uri" }
          },
          "date_added": { "type": "string" },
          "suggested_by": { "type": "string" }
        }
      }
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```ruby
# ANTI-PATTERN: Ad-hoc parsing without strict schema verification
data = JSON.parse(File.read('contents.json'))
data['projects'].each do |p|
  # Silent assumptions: crash on nil, crash if source is not a URI, crash if category missing
  puts p['title'].upcase + " - " + p['category-ids'].first
end
```

**VERIFICATION METHOD**:
Enforce via automated Ruby test using `json-schema`:
```ruby
# .github/inspect.rb
require 'json'
require 'json-schema'

schema = JSON.parse(File.read('.github/schema.json'))
data = JSON.parse(File.read('contents.json'))

errors = JSON::Validator.fully_validate(schema, data)
unless errors.empty?
  puts "SCHEMA VALIDATION FAILED:"
  errors.each { |err| puts " - #{err}" }
  exit 1
end
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:43:44.708Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796546624708",
    "title": "Strict Pre-Ingestion Semantic JSON Schema Boundary",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing/open-source-ios-apps",
    "source_uri": "https://github.com/dkhamsing/open-source-ios-apps",
    "source_version": "HEAD",
    "content_hash": "40727ac25d760ec7fe9ecc4223dac63651402121d7f67e66f50a8b36f82f4961"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:43:44.708Z"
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
  "auth_token": "e0544e7c976c42e67b7904bb59c8016f1d1803d6850f4d6204a7057b76b4232d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
