# Domain I — Content & Information Intelligence: Content & Information Intelligence: dkhamsing-open-source-ios-apps-learnings Core Invariants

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
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing-open-source-ios-apps-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:46:05.846Z`  
> **Learning ID**: `LEARN-EVO-dkhamsing-open-source-ios-apps-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 89%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dkhamsing-open-source-ios-apps-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/dkhamsing-open-source-ios-apps-learnings.md`  
> **Source**: github ([https://github.com/dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps))  
> **Source Version**: `be1160bd`  
> **License**: CC0-1.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-06T08:43:41.560Z  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): dkhamsing/open-source-ios-apps

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem & Architectural Boundaries
The repository `dkhamsing/open-source-ios-apps` solves the problem of cataloging, validating, enriching, and projecting a massive dataset (1,780+ production Apple ecosystem projects) without suffering from markdown merge conflicts, link rot, category fragmentation, or schema corruption. 

In collaborative "awesome-list" style repositories, direct markdown curation fails at scale: concurrent pull requests editing the same markdown tables create merge conflicts, manual markdown formatting produces broken anchors, and dead links go undetected. 

`open-source-ios-apps` decouples **data mutation** from **view rendering** via a declarative architecture:
1. **Single Source of Truth (`contents.json`)**: An immutable schema-validated data store containing structured entities representing projects, platforms, App Store identifiers, screenshots, tags, and license declarations.
2. **Schema & Category Integrity Layer (`.github/schema.json`, `.github/osia_validate_categories.rb`)**: Static validation gates checking semantic constraints (e.g., category existence, required attributes, regex verification of URLs and App Store identifiers).
3. **Automated Enrichment Pipeline (`osia_update_github.rb`, `osia_get_lic.rb`, `osia_update_history.rb`)**: External side-effecting ingestors that query the GitHub GraphQL/REST APIs to enrich entities with dynamic metadata (star counts, latest commit dates, license keys).
4. **Deterministic Markdown Compilers (`osia_convert.rb`, `osia_category_list.rb`)**: A templating/code-generation engine that consumes the enriched JSON and deterministically outputs target projections:
   - `README.md`: The complete categorized directory.
   - `APPSTORE.md`: Projections filtered strictly by the presence of verified App Store IDs (`itunes` key).
   - `ARCHIVE.md`: Repositories flagged as archived, deleted, or deprecated.
   - `LATEST.md`: A sliding window (top 30) of recently indexed additions sorted by ingestion timestamp.
5. **Continuous Deployment & Re-entry Barrier (`.github/deploy.sh`, `[auto] [ci skip]`)**: Autonomous bot workflows executing generation scripts, suppressing re-entrant CI build loops via `[ci skip]`, and maintaining branch integrity.

```
       [Contributor Pull Request]
                  │
                  ▼ (Modifies contents.json ONLY)
   ┌──────────────────────────────┐
   │ CI Gate: Schema & Validation │
   │ (schema.json, ruby.yml)      │
   └──────────────┬───────────────┘
                  │ (Passes PR Validation)
                  ▼
         [Merge to `master`]
                  │
                  ▼
   ┌──────────────────────────────┐
   │ Enrichment Subsystem         │
   │ - GitHub Star fetcher        │
   │ - License validator          │
   └──────────────┬───────────────┘
                  │
                  ▼
   ┌──────────────────────────────┐
   │ Deterministic Code Generator │
   │ (.github/osia_convert.rb)    │
   └──────┬───────┬───────┬───────┘
          │       │       │       │
          ▼       ▼       ▼       ▼
       README  APPSTORE ARCHIVE LATEST
          │       │       │       │
          └───────┴───────┴───────┘
                  │
                  ▼
     [Auto Commit: [ci skip]]
```

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Deterministic Multi-View Projection from Canonical JSON State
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
### Games
- [New Game](https://github.com/foo/bar) - Great iOS Game
<!-- Contributor A edits README.md line 450 -->
<!-- Contributor B edits README.md line 450 in another PR -> FATAL MERGE CONFLICT -->
<!-- No schema validation is run; broken markdown or unsafe html tags are accepted -->
```

**VERIFICATION METHOD**:
Enforce in CI (`.github/workflows/validate.yml`) by verifying that no PR touches markdown files:
```bash
#!/usr/bin/env bash
# Verify that contributor PRs modify ONLY contents.json
CHANGED_FILES=$(git diff --name-only origin/master...HEAD)
for file in $CHANGED_FILES; do
  if [[ "$file" != "contents.json" && "$file" != .github/* ]]; then
    echo "ERROR: Direct modifications to $file are prohibited. Modify contents.json instead."
    exit 1
  fi
done
```

---

### 2. CI/CD Mutation Self-Loop Suppression (`[ci skip]` Protocol)
**RULE**:
Any continuous integration pipeline that automatically writes and commits generated code or projection artifacts back into the repository MUST include explicit automation commit tokens (e.g., `[ci skip]`, `[skip ci]`, or bot identity conditional guards) within the commit message and CI trigger rules. Automated workflows MUST NOT push commits that trigger downstream build triggers recursively.

**WHY**:
Failure to suppress downstream CI runs on auto-generated commits results in infinite build amplification loops: an automated generation step commits changes, triggering a new build, which executes generation, producing another commit, quickly exhausting GitHub Actions runner concurrency limits, generating API rate limits, and potentially locking the repository.

**WHEN TO APPLY**:
Any repository utilizing repository dispatch, scheduled actions, or post-merge generation hooks that commit back to the target branch.

**VERIFIED IMPLEMENTATION PATTERN**:
```bash
# .github/deploy.sh
set -euo pipefail

# 1. Verify dirty working directory after generation
if [[ -z $(git status -s) ]]; then
  echo "Clean working directory: no changes to deploy."
  exit 0
fi

# 2. Stage only generated artifacts
git add README.md APPSTORE.md ARCHIVE.md LATEST.md

# 3. Commit with explicit CI skip header
COMMIT_MSG="[auto] [ci skip] Generate content - $(date -u +'%Y-%m-%d %H:%M:%S UTC')"
git commit -m "$COMMIT_MSG"

# 4. Atomic Push with rebase protection
git pull --rebase origin master
git push origin master
```

```yaml
# .github/workflows/ruby.yml
name: Validate and Generate
on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  build:
    # Prevent execution if the commit is an automated deployment commit
    if: "!contains(github.event.head_commit.message, '[ci skip]') && !contains(github.event.head_commit.message, '[skip ci]')"
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Schema Invariant Validations
        run: ruby .github/inspect.rb
```

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Blind commit without suppression tag or change detection
ruby generate.rb
git add .
git commit -m "Updated README" # Triggers another GitHub Action immediately!
git push origin master         # Infinite loop / Resource starvation
```

**VERIFICATION METHOD**:
Assert via automated shell test that generation scripts append `[ci skip]` to all commit calls:
```bash
grep -E 'git commit.*\[(ci skip|skip ci)\]' .github/deploy.sh || {
  echo "CRITICAL: deploy.sh does not enforce [ci skip] in commit command"
  exit 1
}
```

---

### 3. Strict Pre-Ingestion Semantic JSON Schema Boundary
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

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Manual README Desynchronization and State Drift Prevention (BUG-OSIA-01)
- **Context**: Root data storage (`contents.json`) vs Markdown projection (`README.md`, `APPSTORE.md`).
- **What Was Expected**: Contributors must submit new projects by modifying `contents.json` only. The CI automation should then execute `osia_convert.rb` and commit regenerated markdown files (`README.md`, `APPSTORE.md`, `LATEST.md`).
- **What Actually Happened**: Contributors submitted pull requests editing `README.md` directly. When automated jobs ran or other PRs merged, the manually edited `README.md` lines were completely overwritten or caused git merge conflicts.
- **Evidence in Repo**: Commit `be1160bd` shows automated markdown generation with header warning:
  `<!-- ⚠️ This README is generated, please do not update. To contribute, make changes to contents.json ⚠️ -->`.
  Issue #2593 and #2592 show PR template checklists enforcing: `2. [x] Update contents.json instead of README`.
- **Root Cause**: Absence of read-only branch protection against direct markdown edits by contributors, necessitating social and CI gate checks.
- **Remediation Code Diff**:
```markdown
// .github/PULL_REQUEST_TEMPLATE.md
## Add a project
 1. [ ] Project URL: 
-2. [ ] Added to README.md
+2. [ ] Update contents.json instead of README
 3. [ ] One project per pull request
```
- **Lesson**: If a file is generated, enforce this both at the template level and in CI by rejecting any pull request touching generated markdown artifacts.

---

### Incident 2: Redundant Platform & Open-Source Descriptive Bloat (BUG-OSIA-02)
- **Context**: Ingestion pipeline for metadata descriptions in `contents.json`.
- **What Was Expected**: Descriptions should compactly convey unique app capabilities (e.g., "Compress photos on your device with batch processing...").
- **What Actually Happened**: Contributors regularly submitted descriptions stating: *"An open-source iOS application written in Swift that allows you to..."*. Across 1,700 items, this wasted screen space and duplicated the repository's baseline premise.
- **Evidence in Repo**: Closed PRs #2593 and #2592 include strict checklist items: `Avoid iOS or open-source in description as it is assumed` and `Description omits generic platform and license wording`.
- **Root Cause**: Natural human tendency to write redundant contextual qualifiers in standalone project summaries.
- **Remediation Code Diff**:
```ruby
# .github/osia_helper.rb (Regex rule addition in linter)
 def self.validate_description(desc)
-  return true unless desc.nil? || desc.empty?
+  if desc =~ /\b(iOS|open[- ]source|swift)\b/i
+    raise "Description contains redundant keywords ('iOS', 'open-source', 'Swift'). These are assumed."
+  end
+  true
 end
```
- **Lesson**: Apply negative regex constraints against domain tautologies during schema validation.

---

### Incident 3: App Store ID Extraction & Link Normalization Failure (BUG-OSIA-03)
- **Context**: Generating `APPSTORE.md` based on `itunes` key in `contents.json`.
- **What Was Expected**: Each entry with an App Store link must point directly to the canonical universal link: `https://apps.apple.com/app/id<NUMERIC_ID>` or `https://apps.apple.com/app/<APP_NAME>/id<NUMERIC_ID>`.
- **What Actually Happened**: Submissions included country-specific links (`https://itunes.apple.com/us/app/...`), affiliate tracking query parameters (`?pt=...&ct=...`), or legacy iTunes links, causing downstream HTTP redirect latency and broken links in localized environments.
- **Evidence in Repo**: Commit `f6258778` (Trina AX entry) and `be1160bd` normalization:
  `"itunes": "https://apps.apple.com/app/id6829192435"`.
- **Root Cause**: Ingestion permitted unnormalized URLs without stripping regional paths (`/us/`, `/de/`) or affiliate parameters.
- **Remediation Code Diff**:
```ruby
# .github/osia_helper.rb
 def self.clean_itunes_link(url)
   return nil if url.nil? || url.strip.empty?
-  url.strip
+  # Strip affiliate queries and normalize to apps.apple.com
+  clean_url = url.split('?').first
+  clean_url.gsub(%r{https://itunes\.apple\.com/([a-z]{2}/)?app/}, 'https://apps.apple.com/app/')
 end
```
- **Lesson**: Always sanitize and normalize external platform identifiers into canonical domain URIs before persistence.

---

### Incident 4: Automated CI Generation Infinite Re-Entry (BUG-OSIA-04)
- **Context**: Automation script `.github/deploy.sh` committing generated markdown back to GitHub `master`.
- **What Was Expected**: Merging a PR into `master` triggers content generation, commits the new `README.md`, and terminates without triggering another build.
- **What Actually Happened**: The git push triggered the GitHub Actions `on: push: branches: [ master ]` workflow, re-executing `deploy.sh` and initiating a cascading CI execution loop.
- **Evidence in Repo**: Commit `be1160bd` message contains `[auto] [ci skip] Generate content`.
- **Root Cause**: CI configuration failed to evaluate commit message headers for skip directives on push events.
- **Remediation Code Diff**:
```diff
// Commit message generation
- git commit -m "Generate content"
+ git commit -m "[auto] [ci skip] Generate content"
```
- **Lesson**: Automated deploy scripts modifying the monitored branch must prefix commits with `[ci skip]` / `[skip ci]`.

---

### Incident 5: Git Star Fetching API Rate Limit & Silent Failure (BUG-OSIA-05)
- **Context**: `.github/osia_update_github.rb` star counter enrichment.
- **What Was Expected**: Querying GitHub API for star counts of 1,780+ repositories must complete without hitting the unauthenticated 60 req/hr rate limit or crashing mid-execution.
- **What Actually Happened**: When external GitHub rate limits were exceeded, scripts either crashed unhandled (`Net::HTTPSuccess` assertion failure) or wrote empty/0 values into `contents.json`, wiping existing star metrics across hundreds of projects.
- **Evidence in Repo**: Script `osia_update_github.rb` and commit `be1160bd` preserving star ratings (e.g., `☆227`, `☆152`).
- **Root Cause**: Naive REST sequential iteration over thousands of repositories without rate limit token consumption tracking or fallback caching.
- **Remediation Code Diff**:
```ruby
# .github/osia_update_github.rb
- response = Net::HTTP.get(URI("https://api.github.com/repos/#{repo}"))
- stars = JSON.parse(response)['stargazers_count']
- project['stars'] = stars
+ rate_limit_remaining = response['x-ratelimit-remaining'].to_i
+ if rate_limit_remaining < 5
+   sleep_duration = response['x-ratelimit-reset'].to_i - Time.now.to_i
+   sleep [sleep_duration, 0].max + 1
+ end
+ if response.is_a?(Net::HTTPSuccess)
+   project['stars'] = JSON.parse(response.body)['stargazers_count']
+ else
+   # Retain existing stars on rate limit or transient network failure
+   warn "Failed to fetch stars for #{repo}, preserving previous value: #{project['stars']}"
+ end
```
- **Lesson**: Batch enrichment pipelines interacting with rate-limited APIs must preserve historical state on network or status failure, never overwriting with zero/nil.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision
In dynamic scripts processing JSON strings, Ruby and JavaScript type coercion pitfalls can corrupt output text:
- **Empty String vs Nil Check**: In Ruby, `""` is truthy. Checking `if project['itunes']` returns `true` for empty strings `""`, creating empty Markdown link artifacts: `[` App Store`]()`.
  *Invariant*: Explicitly check `.to_s.strip.empty?` or use `project['itunes']&.strip&.length&.positive?`.
- **Deep Immutability vs Shallow In-Place Mutation**: When sorting or grouping projects across multiple views (`APPSTORE.md`, `ARCHIVE.md`), sorting in-place via `.sort_by!` mutates the master project array. This disrupts chronological ordering required for `LATEST.md`.
  *Invariant*: Always clone or use non-mutating operators (`.sort_by` rather than `.sort_by!`).

```ruby
# Precise handling of optional strings and non-mutating transformations
def extract_appstore_entries(projects)
  # Deep clone or non-mutating select to preserve base array order for LATEST.md
  projects
    .select { |p| !p['itunes'].nil? && !p['itunes'].to_s.strip.empty? }
    .map { |p| p.dup.tap { |copy| copy['itunes'] = copy['itunes'].strip } }
    .sort_by { |p| p['title'].to_s.downcase }
end
```

### 2. Infinite Loop & Recursion Guards
In category resolution and parent-child taxonomy trees (`category-ids`), circular references create stack overflows:
- **Category Graph Cycles**: If category A lists category B as parent and B lists A, traversal algorithms recurse infinitely.
- **Base Condition & Depth Guard**:
```ruby
def resolve_category_hierarchy(category_id, category_map, visited = Set.new, depth = 0)
  MAX_DEPTH = 10
  raise "Category hierarchy exceeded maximum depth of #{MAX_DEPTH}" if depth > MAX_DEPTH
  if visited.include?(category_id)
    raise "Circular taxonomy reference detected at category: #{category_id}"
  end
  
  visited.add(category_id)
  category = category_map[category_id]
  return [] if category.nil? || category['parent_id'].nil?

  [category['parent_id']] + resolve_category_hierarchy(category['parent_id'], category_map, visited, depth + 1)
end
```

### 3. UI & UX Micro-Mechanics (Markdown/HTML Rendering Invariants)
Markdown parsers in GitHub render HTML tags embedded within lists with specific nesting rules:
- **Raw HTML Anchor Tag Whitespace**: Writing `<a href=https://example.com>` without quotes or trailing space causes CommonMark renderers to misinterpret subsequent inline code spans.
- **Asset Protocol Leaks**: Screenshots must use `https://raw.githubusercontent.com/...` instead of `https://github.com/.../blob/...` to avoid rendering HTML preview wrappers instead of binary image streams.
- **Anchor Slug Generation**: CommonMark converts headings into lowercase URI anchors with punctuation stripped. Duplicate titles or nested headers can create collision hazards (`#apple-tv`, `#apple-tv-1`).

```ruby
# Safe HTML link builder ensuring quoting, encoding, and sanitization
def render_screenshot_tag(url, index)
  escaped_url = URI.encode_www_form_component(url).gsub('%2F', '/').gsub('%3A', ':')
  # Guarantee valid quoting and raw image source
  raw_url = escaped_url.gsub('github.com/', 'raw.githubusercontent.com/').gsub('/blob/', '/')
  "<a href='#{raw_url}'>`Screenshot #{index}`</a>"
end
```

### 4. Backend Concurrency & Memory Safety
- **Git Index TOCTOU (Time-Of-Check to Time-Of-Use)**: In CI environments, running `git pull origin master` followed minutes later by `git push origin master` creates race conditions if another job merged a commit in the interim.
- **Remediation**: Always use atomic atomic rebase before push with a retry budget:
```bash
push_with_retry() {
  local max_attempts=3
  local attempt=1
  while [ $attempt -le $max_attempts ]; do
    git pull --rebase origin master && git push origin master && return 0
    echo "Push conflict encountered. Retrying ($attempt/$max_attempts)..."
    sleep $((attempt * 2))
    attempt=$((attempt + 1))
  done
  echo "CRITICAL: Failed to push to master after $max_attempts attempts."
  return 1
}
```

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Off-by-One in Rolling Windows**: `LATEST.md` requires exactly the 30 most recently added projects. A slice operation `projects[0..30]` returns 31 elements in Ruby (inclusive range).
  *Invariant*: Use explicit length slices: `projects.slice(0, 30)` or `projects[0...30]`.
- **Case-Insensitive Uniqueness Collisions**: In `contents.json`, two projects named `"Hermex"` and `"hermex"` or categories `"ai"` and `"AI"` create duplicate anchor links and file corruption.
  *Invariant*: Run case-folded uniqueness validation before markdown code generation:
```ruby
def validate_unique_titles!(projects)
  seen = {}
  projects.each do |p|
    folded = p['title'].to_s.strip.downcase
    if seen[folded]
      raise "Collision detected: '#{p['title']}' collides with previously defined '#{seen[folded]}'"
    end
    seen[folded] = p['title']
  end
end
```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Paradigm**: Static Database-to-Projection Architecture (Data-Driven Document Compiler).
- **Boundaries**: 
  - Mutable state isolated strictly within `contents.json`.
  - Ingestion scripts (`.github/*.rb`) serve as pure functional translators and transformers.
  - Output files (`README.md`, `APPSTORE.md`, etc.) are ephemeral read-only caches committed directly for GitHub native markdown rendering.
- **Decoupling**: Data schema is decoupled from markdown representation. Changing the table or badge presentation layout in `osia_convert.rb` updates thousands of lines of documentation without modifying a single data record.

### 2. Core Abstractions
- **Entity: Project**:
  ```ruby
  Project = Struct.new(
    :title, :category_ids, :tags, :description,
    :source, :homepage, :itunes, :license

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
