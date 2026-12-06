# Candidate Directive: [CD-K4I8] Deterministic Multi-View Projection from Canonical JSON State

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing-open-source-ios-apps-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:46:05.846Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-dkhamsing-open-source-ios-apps-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing-open-source-ios-apps-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:46:05.846Z`  
> **Learning ID**: `LEARN-EVO-dkhamsing-open-source-ios-apps-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Software systems providing human-readable markdown indexes or multi-view reports MUST designate a machine-readable data file (`contents.json` / YAML / SQLite) as the sole mutable source of truth. Humans and automated agents MUST NOT manually edit generated projection files (`README.md`, `APPSTORE.md`, `LATEST.md`). Code generation MUST be deterministic, idempotent, and executed via automated workflows that enforce single-source mutations.

**WHY**:
Allowing human contributors to edit generated markdown files directly results in merge conflicts across divergent pull requests, syntax degradation (unclosed HTML tags, broken links), inconsistent badge counts (e.g., project counts drifting between `README.md` and `APPSTORE.md`), and impossible automated validation. Centralizing mutations into structured JSON allows rigid JSON-Schema validation prior to acceptance.

**WHEN TO APPLY**:
Apply to any knowledge graph, curated directory, documentation-as-code project, API catalog, or configuration matrix where data is consumed across multiple target views or summaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```ruby
# .github/osia_convert.rb
# Deterministic projection engine: reads single canonical JSON, writes derived outputs
require 'json'
require 'date'

class ProjectionEngine
  def initialize(json_path)
    @data = JSON.parse(File.read(json_path))
    validate_invariants!
  end

  def validate_invariants!
    raise "Corrupted state: Root projects array missing" unless @data['projects'].is_a?(Array)
  end

  def generate_projections!
    projects = @data['projects']
    
    # Sort deterministically by title downcase to avoid non-deterministic file diffs
    sorted_projects = projects.sort_by { |p| p['title'].to_s.downcase }

    write_readme(sorted_projects)
    write_appstore(sorted_projects)
    write_latest(projects) # preserved by chronological ingestion
  end

  private

  def write_readme(projects)
    File.open('README.md', 'w') do |f|
      f.puts "<!-- \n⚠️ This README is generated, please do not update. To contribute, make changes to contents.json ⚠️ \n-->\n"
      f.puts "# Open-Source iOS Apps\n\n"
      f.puts "![](https://img.shields.io/badge/Projects-#{projects.count}-green.svg)\n\n"
      
      # Group by category deterministically
      categories = projects.flat_map { |p| p['category-ids'] }.uniq.sort
      categories.each do |cat|
        f.puts "## #{cat.capitalize}\n\n"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:46:06.030Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796546766030",
    "title": "Deterministic Multi-View Projection from Canonical JSON State",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing-open-source-ios-apps-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "289bfa5e1e971396d036221e8585e4a1b951f1d9632433a03d727c9ae6c18203"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:46:06.031Z"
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
  "auth_token": "63bd4711a5f60a42772a37280a21b0f552edd3ec525d1e5c6758b0340c291ce2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
