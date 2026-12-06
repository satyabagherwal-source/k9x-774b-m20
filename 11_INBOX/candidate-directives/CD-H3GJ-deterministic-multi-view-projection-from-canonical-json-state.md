# Candidate Directive: [CD-H3GJ] Deterministic Multi-View Projection from Canonical JSON State

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing/open-source-ios-apps",
  "source_url": "https://github.com/dkhamsing/open-source-ios-apps",
  "source_version": "be1160bd",
  "license": "CC0-1.0",
  "timestamp": "2026-12-06T08:43:44.707Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dkhamsing-open-source-ios-apps",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps) (Revision: `be1160bd`).  
> **License**: CC0-1.0 | **Timestamp**: `2026-12-06T08:43:44.707Z`  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        cat_projects = projects.select { |p| p['category-ids'].include?(cat) }
        cat_projects.each do |proj|
          f.puts render_project_entry(proj)
        end
      end
    end
  end

  def write_appstore(projects)
    appstore_projects = projects.select { |p| p['itunes'] && !p['itunes'].strip.empty? }
    File.open('APPSTORE.md', 'w') do |f|
      f.puts "<!-- Generated from contents.json. Do not edit directly -->\n"
      f.puts "List of **#{appstore_projects.count}** open-source apps published on the App Store.\n\n"
      appstore_projects.each { |p| f.puts render_project_entry(p) }
    end
  end

  def render_project_entry(proj)
    buf = "- [#{proj['title']}](#{proj['source']}): #{proj['description']}\n"
    buf << "  - [` App Store`](#{proj['itunes']})\n" if proj['itunes']
    tags = (proj['tags'] || []).map { |t| "`#{t}`" }.join(' ')
    buf << "  - #{tags}\n" unless tags.empty?
    buf
  end
end
```

**NEGATIVE CONSTRAINT**:
```markdown
<!-- ANTI-PATTERN: Allowing direct PRs to markdown files that duplicate data -->
<!-- File: README.md -->

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:43:44.704Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796546624704",
    "title": "Deterministic Multi-View Projection from Canonical JSON State",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing/open-source-ios-apps",
    "source_uri": "https://github.com/dkhamsing/open-source-ios-apps",
    "source_version": "HEAD",
    "content_hash": "525045d4538c974c53d4738d1a4d720dc06196cfdcbda8fbc290df28c3f818d9"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:43:44.704Z"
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
  "auth_token": "efeda3a1b05df355e9603e3a58c76e815ccff54d14943075fd3b02d637b63b4c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
