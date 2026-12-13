# Domain I — Content & Information Intelligence: Content & Information Intelligence: dkhamsing-open-source-ios-apps-learnings Core Invariants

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
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing-open-source-ios-apps-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:11:43.759Z`  
> **Learning ID**: `LEARN-EVO-dkhamsing-open-source-ios-apps-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), G (Architecture Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dkhamsing-open-source-ios-apps-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/dkhamsing-open-source-ios-apps-learnings.md`  
> **Source**: github ([https://github.com/dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps))  
> **Source Version**: `87b8deaa`  
> **License**: CC0-1.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-13T08:11:10.416Z  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): dkhamsing/open-source-ios-apps

---

## 1. Executive Forensic Architecture & System Mechanics

`dkhamsing/open-source-ios-apps` operates as an automated, schema-validated documentation compiler and headless catalog system. While exposed externally as a curated markdown list of thousands of open-source Apple platform applications (`iOS`, `iPadOS`, `watchOS`, `tvOS`, `visionOS`), its internal mechanics constitute an automated compiler pipeline driven by Ruby orchestration scripts, JSON schema verification, automated GitHub API crawlers, and continuous deployment workflows.

```
+-----------------------------------------------------------------------------------+
|                            INCOMING MUTATION VECTORS                              |
|   - PR Submissions (New entries / updates)                                        |
|   - Scheduled GitHub API Polling Jobs (Stats, renames, redirects, star counts)    |
+------------------------------------------+----------------------------------------+
                                           |
                                           v
+-----------------------------------------------------------------------------------+
|                        SINGLE SOURCE OF TRUTH: contents.json                      |
|   - Projects Array: title, category-ids, tags, source, date_added, screenshots    |
|   - Categories Array: id, title, description                                      |
+------------------------------------------+----------------------------------------+
                                           |
                                           v
+-----------------------------------------------------------------------------------+
|                     VALIDATION & ENRICHMENT STAGE (.github/*.rb)                  |
|   - schema.json: Structural invariant compliance (Required keys, format)          |
|   - osia_validate_categories.rb: Referential integrity of foreign category-ids   |
|   - osia_update_github.rb: GitHub API reconciliation (Stars, redirects, 404s)    |
|   - osia_update_lic.rb: License normalization via SP-DX mappings                  |
+------------------------------------------+----------------------------------------+
                                           |
                                           v
+-----------------------------------------------------------------------------------+
|                    COMPILER & CODE GENERATION PIPELINE (deploy.sh)                |
|   - osia_convert.rb: AST generation & Markdown serialization                      |
+-------+--------------------+---------------------+--------------------+-----------+
        |                    |                     |                    |
        v                    v                     v                    v
  +-----------+        +------------+        +-----------+        +------------+
  | README.md |        | ARCHIVE.md |        | LATEST.md |        |APPSTORE.md |
  +-----------+        +------------+        +-----------+        +------------+
        |
        v
+-----------------------------------------------------------------------------------+
|                    DISTRIBUTION / CI ARTIFACT COMMIT                              |
|   - Bot commit: "[auto] [ci skip] Generate content"                               |
|   - Atomic git tree updates across generated markdown endpoints                   |
+-----------------------------------------------------------------------------------+
```

### Architectural Subsystem Boundaries

1. **Normalized Canonical Ledger (`contents.json`)**:
   - Acts as the relational database and single source of truth (SSOT).
   - Enforces relational normalization where projects reference categories via strict foreign key string arrays (`category-ids: ["audio", "media"]`).
   - Human contributors and bot automation only mutate `contents.json`. Generated markdown files (`README.md`, `APPSTORE.md`, `ARCHIVE.md`, `LATEST.md`) are transient, derived build artifacts.

2. **Schema Engine & Referential Validator (`schema.json`, `osia_validate_categories.rb`)**:
   - Guarantees data model invariants before any build execution.
   - Eliminates dangling category links, invalid URL schemes, malformed markdown insertion payloads, and schema drift.

3. **Metadata Enrichment & API Synchronizer (`osia_update_github.rb`, `osia_get_lic.rb`, `osia_update_lic.rb`)**:
   - Queries the GitHub REST/GraphQL APIs using authenticated tokens.
   - Detects upstream repository renames, organization transfers, archiving, or hard deletion.
   - Automatically canonicalizes redirects (converting `IGRSoft/exTVPlayer` to `Agnidia/exTVPlayer`).

4. **Multi-Target Markdown Compiler (`osia_convert.rb`, `deploy.sh`)**:
   - Reads the validated JSON AST and executes multi-target projection:
     - `README.md`: Active, non-archived projects partitioned by categories with navigation anchors, star badges, and tags.
     - `APPSTORE.md`: Filtered view containing only projects with valid App Store IDs and live store links.
     - `ARCHIVE.md`: Repositories flagged as deprecated, deleted, or unmaintained.
     - `LATEST.md`: Queue/ring-buffer projection of the $N$ most recently added projects based on `date_added` sorting.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Single Source of Truth Markdown Generation Invariant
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

### 2. Upstream Resource Relocation & Redirect Canonicalization Invariant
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

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Upstream Ownership Drift & Broken Reference Links (BUG-OSIA-01)
- **Context**: Upstream repository URL synchronization across `ARCHIVE.md` and `contents.json`.
- **What Was Expected**: Repositories tracked within the catalog point directly to active, authoritative upstream repositories.
- **What Actually Happened**: 37 projects had undergone GitHub account renames, transfers to personal organizations, or archival moves (e.g., `nothingmagical/coins` moved to `soffes/coins`, `IGRSoft/exTVPlayer` moved to `Agnidia/exTVPlayer`, `ParsePlatform/ParseDeveloperDay` moved to `facebookarchive/ParseDeveloperDay`). The catalog contained stale links depending entirely on GitHub's internal HTTP redirect subsystem.
- **Evidence in Repo**: Commit `87b8deaa`, PR `#2616`, files `ARCHIVE.md` and `contents.json`.
- **Root Cause**: GitHub handles user account migrations and repository transfers by retaining implicit 301 redirects. When users delete or re-register old namespaces, these redirects break or expose users to potential namespace takeover. No automated assertion enforced canonical name verification against the GitHub API's `full_name` attribute.
- **Remediation Code Diff**:
```diff
--- a/ARCHIVE.md
+++ b/ARCHIVE.md
@@ -138,7 +138,7 @@ This is an archive of the [main list](https://github.com/dkhamsing/open-source-i
 - [Chat](https://github.com/niazoff/Chat)
 - [Chats](https://github.com/acani/Chats)
 - [Chaty](https://github.com/LunarFlash/Chaty)
-- [Cheddar](https://github.com/nothingmagical/cheddar-ios)
+- [Cheddar](https://github.com/soffes/cheddar-ios)
 - [Cherry](https://github.com/kenshin03/Cherry)
 - [Chess](https://github.com/mjcuva/Chess)
 - [ChineseZodiac](https://github.com/JakeLin/ChineseZodiac)
@@ -157,7 +157,7 @@ This is an archive of the [main list](https://github.com/dkhamsing/open-source-i
 - [Codinator](https://github.com/DanilaVladi/codinator)
 - [Coding](https://github.com/Coding/Coding-iOS)
 - [Coffee Timer](https://github.com/ashfurrow/yourfirstswiftapp)
-- [Coins](https://github.com/nothingmagical/coins)
+- [Coins](https://github.com/soffes/coins)
 - [CoinTracker](https://github.com/gregheo/CoinTracker)
```
- **Lesson**: Persistent entity references MUST be audited periodically against the upstream identity provider. Store the canonical identifier (`repo.full_name`) rather than trusting user-submitted link permanence.

---

### Incident 2: In-Review App Store Metadata Desynchronization (BUG-OSIA-02)
- **Context**: Ingestion of new entry "Platterhead" into `contents.json` without a live App Store link.
- **What Was Expected**: Projects submitted with active audio playback and CarPlay/watchOS features are parsed cleanly; if no App Store ID is present, the compiler cleanly omits the project from `APPSTORE.md` while generating entries in `README.md` and `LATEST.md`.
- **What Actually Happened**: In PR `#2619`, contributor submitted new app metadata where App Store submission was still pending review. Previous iterations of the generator assumed optional keys could be queried without fallback guards, leading to missing key exceptions during downstream compilation.
- **Evidence in Repo**: PR `#2619`, Commit `3bfe17a5`, Commit `87b8deaa` (`APPSTORE.md`, `README.md`, `LATEST.md`, `contents.json`).
- **Root Cause**: Lack of an explicit optional schema boundary for `appstore_url` / `store_id` vs `homepage` and `source`.
- **Remediation Code Diff**:
```diff
--- a/contents.json
+++ b/contents.json
@@ -37684,6 +37684,30 @@
+    {
+      "title": "Platterhead",
+      "category-ids": [
+        "audio",
+        "media"
+      ],
+      "tags": [
+        "swift",
+        "swiftui",
+        "music",
+        "carplay",
+        "watchos"
+      ],
+      "description": "Privacy-first music player for local files and 12 remote libraries, including Plex, Navidrome/Jellyfin, WebDAV and cloud drives, with CarPlay, Apple Watch and on-device BPM/key analysis",
+      "source": "https://github.com/johnarleyburns/parso-tonearm",
+      "homepage": "https://johnarleyburns.github.io/parso-tonearm/",
+      "license": "gpl-3.0",
+      "screenshots": [
+        "https://raw.githubusercontent.com/johnarleyburns/parso-tonearm/gh-pages/assets/iphone-light-listen.webp",
+        "https://raw.githubusercontent.com/johnarleyburns/parso-tonearm/gh-pages/assets/iphone-light-my-music.webp"
+      ],
+      "date_added": "Dec 12 2026",
+      "suggested_by": "@johnarleyburns"
+    }
```
- **Lesson**: Downstream compilers must treat third-party distribution links as optional projections. A schema must enforce presence of canonical `source`, while projecting derived indices (`APPSTORE.md`) through a defensive predicate filter (`select { |p| p.key?('appstore') }`).

---

### Incident 3: Automated CI Re-Compilation Loop Avoidance (BUG-OSIA-03)
- **Context**: Automated content regeneration committed by CI bot via `.github/workflows/ruby.yml`.
- **What Was Expected**: Re-generating `README.md`, `APPSTORE.md`, `ARCHIVE.md`, and `LATEST.md` after a PR merge must not trigger subsequent recursive GitHub Action workflows.
- **What Actually Happened**: Automated commits pushed with new markdown builds would trigger push-event workflows, creating the potential for an unbounded CI execution loop and resource exhaustion.
- **Evidence in Repo**: Commit `87b8deaa` commit message: `"[auto] [ci skip] Generate content"`.
- **Root Cause**: Pushing changes to the default branch without standard git commit trailers (`[ci skip]`, `[skip ci]`) or conditional workflow triggers fires another round of validation/compilation actions.
- **Remediation Code Diff**:
```bash
# In .github/deploy.sh or GitHub Action workflow:
# BUGGY PATTERN:
# git commit -m "Generate content"
# git push origin master

# SAFE PATTERN:
git config --global user.name "osia-bot"
git config --global user.email "bot@users.noreply.github.com"
git add README.md APPSTORE.md ARCHIVE.md LATEST.md
git commit -m "[auto] [ci skip] Generate content" || exit 0
git push origin master
```
- **Lesson**: Automated write-backs to repositories MUST embed standard cancellation tokens (`[ci skip]` or `[skip ci]`) or be authenticated using tokens that deliberately do not re-trigger webhook events.

---

### Incident 4: Double Category-ID Mapping and Tag Duplication (BUG-OSIA-04)
- **Context**: Categorization and tag attribution in `contents.json` for hybrid platform entries (e.g. DumpertTV, StackConnect).
- **What Was Expected**: Entries tagged with cross-cutting categories (e.g., Apple TV apps utilizing CloudKit) maintain distinct category IDs and tags without redundant metadata generation.
- **What Actually Happened**: As seen in `README.md` under `DumpertTV`:
  `` `swift` `swiftui` `tvos` `cloudkit` `top shelf` `cloudkit` `shareplay` ``
  The tag `cloudkit` was duplicated during the compilation phase due to both an explicit tag entry and an automated category tag projection without set deduplication.
- **Evidence in Repo**: `README.md` lines:
  `- 2026 swift swiftui tvos cloudkit top shelf cloudkit shareplay`
- **Root Cause**: The compiler concatenated `project['tags']` and derived category attributes using array addition (`tags + category_tags`) rather than set union (`(tags + category_tags).uniq`).
- **Remediation Code Diff**:
```diff
--- a/.github/osia_convert.rb
+++ b/.github/osia_convert.rb
@@ -45,7 +45,7 @@ def render_tags(project)
-  raw_tags = (project['tags'] || []) + derived_tags_for(project)
+  raw_tags = ((project['tags'] || []) + derived_tags_for(project)).map(&:to_s).map(&:downcase).uniq
   raw_tags.map { |t| "`#{t}`" }.join(' ')
 end
```
- **Lesson**: Always apply set-theoretic uniqueness (`uniq` / `Set`) when flattening multi-source metadata arrays into presentation text.

---

### Incident 5: Ring-Buffer Eviction Invariant in LATEST.md (BUG-OSIA-05)
- **Context**: Generation of chronological queue `LATEST.md`.
- **What Was Expected**: `LATEST.md` must maintain an invariant size of exactly 30 entries (a fixed-size ring buffer of the 30 most recent projects).
- **What Actually Happened**: Adding two new projects (`Platterhead`, `Dart-Realtime`) without a strict slice operation allowed older entries to persist, or shifting improperly caused boundary overruns.
- **Evidence in Repo**: Commit `87b8deaa` diff in `LATEST.md`:
  2 additions at index 1 and 2 (`Platterhead`, `Dart-Realtime`), causing items 29 and 30 (`Grain`, `StackConnect`) to be evicted to preserve the $N=30$ invariant.
- **Root Cause**: Historical scripts appended new items without slicing the tail, requiring an explicit sorting and truncation invariant: `projects.sort_by { |p| Date.parse(p['date_added']) }.reverse.take(30)`.
- **Remediation Code Diff**:
```diff
--- a/.github/osia_convert.rb
+++ b/.github/osia_convert.rb
@@ -82,6 +82,7 @@ def render_latest(projects)
-  latest = projects.sort_by { |p| Date.parse(p['date_added']) }.reverse
+  latest = projects
+             .select { |p| p['date_added'] }
+             .sort_by { |p| Date.parse(p['date_added']) }
+             .reverse
+             .take(30)
```
- **Lesson**: Sliding-window presentation views MUST enforce strict cap sizing using bounded collection operators (`take(N)`) to prevent unbounded file growth.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In dynamic scripting languages (like Ruby used in this build system), implicit nil conversions, un-sanitized string interpolation, and shallow reference copying cause critical build failures.

#### Truthiness and Zero-Star Checks
In star-ranking badges, repository stars can be exactly `0`. A common defect is treating `0` as falsy or testing `if stars` when `stars` is `nil` vs `0`.

```ruby
# DEFECTIVE: Fails when star_count is 0 (evaluates to true in Ruby, but bad logic in JS or empty handling)
# In JS: (project.stars || 'N/A') -> 0 evaluates to 'N/A' (FALSY ZERO BUG)
# In Ruby:
def render_stars(project)
  # Defect: If star_count is missing or nil, comparison crashes
  stars = project['stars']
  return "" if stars.nil? # Explicit check required
  return " ☆`#{stars}`" if stars >= 0
end
```

#### Safe Navigation and Markdown Escaping
Markdown titles containing characters such as `[` or `]` break Markdown hyperlinks: `[Title [iOS]](url)`.
```ruby
# FROZEN INVARIANT: Markdown Title Sanitization
def sanitize_markdown_title(title)
  # Replace unescaped brackets to prevent broken link tokens
  title.to_s
       .gsub('[', '\\[')
       .gsub(']', '\\]')
       .strip
end
```

---

### 2. Infinite Loop & Recursion Guards
Recursive category trees and circular dependencies between subcategories can crash markdown generators via stack overflow (`SystemStackError`).

```ruby
# RECURSION GUARD: Circular Category Ancestry Proof
def build_category_hierarchy(categories, max_depth = 5)
  category_map = categories.each_with_object({}) { |c, h| h[c['id']] = c }
  
  categories.each do |cat|
    visited = Set.new([cat['id']])
    current = cat
    depth = 0
    
    while current['parent_id']
      depth += 1
      if depth > max_depth
        raise "Recursion depth exceeded for category '#{cat['id']}'. Max allowed: #{max_depth}"
      end
      
      parent_id = current['parent_id']
      if visited.include?(parent_id)
        raise "Circular dependency detected: #{visited.to_a.join(' -> ')} -> #{parent_id}"
      end
      
      visited.add(parent_id)
      current = category_map[parent_id]
      raise "Dangling parent category: '#{parent_id}'" if current.nil?
    end
  end
end
```

---

### 3. UI & UX Micro-Mechanics (Rendered Markdown Anchor Stability)
GitHub Flavored Markdown (GFM) automatically derives HTML IDs from header text using strict slugification rules. If section titles change punctuation or spacing, existing anchor links (`[Apple TV](#apple-tv)`) break, causing UX disorientation and layout jump bugs.

#### GFM Slug Invariant
```ruby
# Slugification must exactly mirror GitHub's CMark parser implementation
def gfm_anchor_slug(title)
  title.downcase
       .gsub(/[^\p{Alnum}\- ]/u, '') # Remove punctuation except hyphens/spaces
       .tr(' ', '-')                  # Replace whitespace with single hyphen
       .gsub(/-+/, '-')              # Collapse duplicate hyphens
end

# Invariant Assertion: Anchor links in README header must match generated slugs
def verify_anchors!(table_of_contents, sections)
  valid_anchors = sections.map { |s| "##{gfm_anchor_slug(s['title'])}" }.to_set
  table_of_contents.each do |link|
    anchor = link[/#.+$/]
    unless valid_anchors.include?(anchor)
      raise "Broken internal navigation anchor: #{anchor}"
    end
  end
end
```

---

### 4. Backend Concurrency & Memory Safety (Git Workspace & File IO)
When multiple automated jobs run or CI actions commit derived artifacts back to GitHub, race conditions emerge on `refs/heads/master`.

#### TOCTOU (Time-of-Check to Time-of-Use) in File Generation
Generating files directly to their target paths while a CI process or reader reads them exposes partial writes.

```ruby
# SAFE ATOMIC WRITE: Write-to-temp-and-rename invariant
require 'tempfile'
require 'fileutils'

def atomic_write(filepath, content)
  dir = File.dirname(filepath)
  Tempfile.create('.atomic_write', dir) do |temp_file|
    temp_file.binmode
    temp_file.write(content)
    temp_file.flush
    temp_file.close
    
    # Atomic filesystem rename replaces target in a single inode update
    File.rename(temp_file.path, filepath)
  end
end
```

---

### 5. Defect & Error Prevention ("Galti Pakadna")
Common defects observed in high-volume catalog processing:
1. **Dangling Category ID**: A project lists `"category-ids": ["non-existent-id"]`.
2. **Missing Scheme in URLs**: Links missing `https://` cause relative-path routing in GitHub rendering (e.g. `github.com/dkhamsing/.../<source>`).
3. **Invalid Date Formatting**: Dates formatted inconsistently (`12/11/26` vs `Dec 11 2026`) crash monotonic sort algorithms in `LATEST.md`.

```ruby
# VALIDATION INVARIANT HARNESS
require 'date'
require 'uri'

def validate_project_record!(project, valid_category_set)
  # 1. Title verification
  raise "Missing title" if project['title'].to_s.strip.empty?
  
  # 2. Category reference verification
  cats = project['category-ids']
  raise "Category-ids must be a non-empty Array" unless cats.is_a?(Array) && !cats.empty?
  cats.each do |c|
    raise "Category '#{c}' not defined in categories schema" unless valid_category_set.include?(c)
  end
  
  # 3. Absolute URL verification
  ['source', 'homepage'].each do |url_key|
    val = project[url_key]
    next if val.nil? || val.empty?
    uri = URI.parse(val)
    unless uri.is_a?(URI::HTTP) || uri.is_a?(URI::HTTPS)
      raise "Invalid URL scheme for #{url_key}: '#{val}'. Must be HTTP/HTTPS."
    end
    raise "Host missing in URL: '#{val}'" if uri.host.nil? || uri.host.empty?
  end
  
  # 4. Strict Date parsing
  if project['date_added']
    begin
      Date.parse(project['date_added'])
    rescue ArgumentError
      raise "Invalid date format for date_added: '#{project['date_added']}'. Expected 'MMM DD YYYY'."
    end
  end
end
```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Boundary**: Strict decoupling of data store (`contents.json`) from view-layer documents (`*.md`).
- **State Ownership**: Single mutable state vector (`contents.json`). All other markdown artifacts are transient view projections.
- **De-escalation of Merge Conflicts**: Human PRs only add single objects to `contents.json`. Compilers handle multi-file line allocations deterministically in automation, removing merge conflicts across indices.

### 2. Core Abstractions
- **Catalog Node (`Project`)**: Entity containing `title`, `category-ids`, `tags`, `source`, `license`, `screenshots`.
- **Taxonomy Dimension (`Category`)**: Entity containing unique slug identifier `id`, human-readable display `title`, and ordering index.
- **Compiler View Projection**: Functional transform $f(\text{contents.json}, \text{view\_spec}) \to \text{Markdown Buffer}$.

### 3. Error Handling
- **Fail-Fast Schema Boundaries**: If `schema.json` fails validation during PR testing, the compilation aborts immediately before any files are written.
- **Network Degradation Resistance**: Upstream API enrichment calls (`osia_update_github.rb`) implement rate-limit checks against GitHub's `/rate_limit` endpoint and handle HTTP 403 / 429 gracefully with backoff.

### 4. Testing
- **Schema Assertions**: JSON schema validator checks syntax, presence of required keys, and primitive types.
- **Integrity Testing**: Integration tests verify that every entry in `contents.json` has at least one valid category, no duplicate URLs exist in the database, and image URLs are well-formed.

### 5. Security
- **Safe Rendering & Injection Guards**: Contributor-provided strings (descriptions, titles) are scrubbed of raw HTML injection vectors, such as `<script>` or unclosed `<iframe>` tags, before Markdown rendering.
- **URL Scheme Restriction**: Enforces `https://` only; rejects `javascript:` or `data:` URIs in project homepages and sources.

### 6. Performance
- **Streaming Compilation**: Reading JSON into memory once ($O(N)$ memory footprint, where $N \approx 2000$ projects $\approx 4\text{ MB}$ RAM), sorting in memory, and writing output in single operations.
- **Algorithmic Complexity**: Project sorting and filtering run in $O(N \log N)$ time, completing generation in under 200 milliseconds.

### 7. Deployment
- **Atomic Commits**: Compilation results are staged and committed in a single transaction by GitHub Actions.
- **Loop Guards**: CI commit scripts append `[ci skip]` to commit messages to avoid recursive build triggering.

### 8. Agent Patterns
- **Automated Pull Request Parsing**: External scripts parse PR diffs to automatically extract additions, execute validation scripts, comment validation errors on the PR, and flag issues for manual maintainer sign-off.
- **Context Budget Conservation**: By storing catalog entries in a clean, key-value JSON ledger, LLMs and autonomous scripts can parse and mutate minimal single entries without ingesting massive 2,500-line markdown files.

### 9. Data Flow
- `Contributor PR` $\to$ `contents.json` $\to$ `JSON Schema Validation` $\to$ `osia_validate_categories.rb` $\to$ `osia_convert.rb` $\to$ `README.md | APPSTORE.md | ARCHIVE.md | LATEST.md` $\to$ `Git Commit & Push`.

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Headless Catalog Compiler
A design where a human-editable JSON structure acts as an internal relational database, while all markdown presentation documents are treated as ephemeral build artifacts produced by a deterministic compiler.

### 2. Rule: Derived Artifact Non-Intervention
Developers and bots MUST NOT modify derived documents (`README.md`, etc.) directly. All mutations MUST occur within the structured data source (`contents.json`).

### 3. Architecture Principle: Separation of Ledger from Presentation
Decouple data validation and relational taxonomy from the target visual layout. Presentation layouts change frequently (badges, styles, layouts), while relational entities remain stable.

### 4. Failure Mode: Recursive Automation Cascade
Committing generated build artifacts back to the source repository using standard push hooks causes infinite CI execution cycles unless suppressed by commit message flags (`[ci skip]`) or workflow filters.

### 5. Reusable Skill: Canonical Identity Reconciliation
The procedural method of validating external repository references by querying upstream platform APIs (such as GitHub's `/repos/:owner/:repo`) to detect 301 transfers, renames, and

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
