# Candidate Directive: [CD-E83M] Single Source of Truth Markdown Generation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing/open-source-ios-apps",
  "source_url": "https://github.com/dkhamsing/open-source-ios-apps",
  "source_version": "87b8deaa",
  "license": "CC0-1.0",
  "timestamp": "2026-12-13T08:11:12.898Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dkhamsing-open-source-ios-apps",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps) (Revision: `87b8deaa`).  
> **License**: CC0-1.0 | **Timestamp**: `2026-12-13T08:11:12.898Z`  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
Software engineering documentation that indexes, categorizes, or aggregates high-cardinality metadata MUST maintain a structured, machine-validated format (JSON/YAML/TOML) as the sole mutable source of truth. Markdown, HTML, and other presentation artifacts MUST be generated downstream as read-only build targets. Direct manual edits to derived documents MUST be prevented via CI lint checks.

**WHY**:
Allowing manual edits to downstream presentation files causes multi-target drift, broken internal anchors, dangling category pointers, un-sanitized markdown injections, merge conflicts across multiple contributors, and silent desynchronization between categorized indexes (`README.md`), sub-indexes (`APPSTORE.md`), and chronological logs (`LATEST.md`).

**WHEN TO APPLY**:
Apply to any project catalog, API documentation generator, awesome-list, static-site builder, or developer portal tracking more than 50 discrete entities across multiple display configurations.

**VERIFIED IMPLEMENTATION PATTERN**:
```ruby
# frozen_string_literal: true
require 'json'
require 'json-schema'

class DocumentationCompiler
  SCHEMA_PATH = '.github/schema.json'
  DATA_PATH = 'contents.json'
  
  def self.compile!
    raw_data = File.read(DATA_PATH)
    data = JSON.parse(raw_data)
    
    # 1. Enforce strict JSON Schema compliance
    schema = JSON.parse(File.read(SCHEMA_PATH))
    errors = JSON::Validator.fully_validate(schema, data)
    unless errors.empty?
      raise "Schema validation failed:\n#{errors.join("\n")}"
    end
    
    # 2. Enforce Referential Integrity (category-ids must exist)
    valid_categories = data['categories'].map { |c| c['id'] }.to_set
    data['projects'].each do |project|
      project['category-ids'].each do |cat_id|
        unless valid_categories.include?(cat_id)
          raise "Referential Integrity Violation: Project '#{project['title']}' references non-existent category '#{cat_id}'"
        end
      end
    end
    
    # 3. Deterministic Compilation to Read-Only Artifacts
    write_target('README.md', render_readme(data))
    write_target('APPSTORE.md', render_appstore(data))
    write_target('LATEST.md', render_latest(data))
  end

  def self.write_target(path, content)
    header = "<!-- \n⚠️ AUTO-GENERATED: DO NOT EDIT DIRECTLY. MUTATE contents.json ONLY ⚠️\n-->\n\n"
    File.write(path, header + content)
  end
end
```

**NEGATIVE CONSTRAINT**:
```ruby
# ANTI-PATTERN: Parsing markdown via RegEx to append projects, causing structural corruption
def add_project_bad(project_name, url, category)
  readme = File.read("README.md")
  # Fragile regex prone to catastrophic backtracking or wrong insertion points
  updated = readme.sub(/(## #{category}\n)/, "\\1- [#{project_name}](#{url})\n")
  File.write("README.md", updated)
  # BUG: APPSTORE.md, ARCHIVE.md, and LATEST.md are now out-of-sync!
end
```

**VERIFICATION METHOD**:
Enforce a CI pull request check asserting that no presentation files were modified without a matching change to the canonical source, and verify that recompiling `contents.json` produces zero git diff:
```bash
#!/usr/bin/env bash
set -euo pipefail

# Fail if PR modifies generated markdown directly without altering contents.json
if git diff --name-only origin/master...HEAD | grep -E '\.md$' && ! git diff --name-only origin/master...HEAD | grep -q 'contents.json'; then
  echo "VIOLATION: Markdown files modified directly. Update contents.json instead."
  exit 1
fi

# Recompile and verify clean working tree
ruby .github/deploy.sh
git diff --exit-code || (echo "VIOLATION: Generated files do not match contents.json compilation output." && exit 1)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:11:12.896Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797149472896",
    "title": "Single Source of Truth Markdown Generation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing/open-source-ios-apps",
    "source_uri": "https://github.com/dkhamsing/open-source-ios-apps",
    "source_version": "HEAD",
    "content_hash": "e678abab3ffa49317646c5706062accf44433f80dda16e788c1f59c25dadd129"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:11:12.896Z"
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
  "auth_token": "e0d22d5fcd1579ab55beda975de4cb07e5b2ec6403566957395f67f45fd51861"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
