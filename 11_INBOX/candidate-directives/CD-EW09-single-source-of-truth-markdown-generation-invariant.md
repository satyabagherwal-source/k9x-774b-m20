# Candidate Directive: [CD-EW09] Single Source of Truth Markdown Generation Invariant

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:11:43.879Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797149503879",
    "title": "Single Source of Truth Markdown Generation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing-open-source-ios-apps-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a1864a414e981dcc2c1fe5fd51719606ffd6be3a5e0d471efd7f3af4c95dbb14"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:11:43.879Z"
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
  "auth_token": "3abf7045de7f9ec0e99cd57d0f6c6eba1b0ce6a827805eba76818b6ed591b10a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
