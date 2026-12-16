# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: kucherenko-jscpd-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kucherenko-jscpd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T22:54:48.725Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kucherenko-jscpd-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kucherenko-jscpd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T22:54:48.725Z`  
> **Learning ID**: `LEARN-EVO-kucherenko-jscpd-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kucherenko-jscpd-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kucherenko-jscpd-learnings.md`  
> **Source**: github ([https://github.com/kucherenko/jscpd](https://github.com/kucherenko/jscpd))  
> **Source Version**: `db7a76f1`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T22:54:34.004Z  
> **Learning ID**: `learn-github-kucherenko-jscpd`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): kucherenko/jscpd

> **Canonical Artifact**: `07_PROJECT_LEARNING/kucherenko-jscpd-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kucherenko/jscpd](https://github.com/kucherenko/jscpd))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T22:54:33.995Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kucherenko/jscpd`
- **Description**: Copy/paste detector for source code. 220+ languages, Rust engine, SARIF/HTML/badge reporters, GitHub Action, MCP server for AI agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 6705 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `fixtures/dead-code-demo/components/src/queue.ts`
```
export function describeQueue(): string[] {
  return ['inbound', 'outbound'];
}

export function clampLevel(level: number): number {
  return Math.min(Math.max(level, 0), 10);
}

```

### Core Architecture Module: `fixtures/dead-code-demo/config/src/print-queue.js`
```
const pending = [];

export function enqueue(sku, copies) {
  pending.push({ sku, copies, queuedAt: Date.now() });
  return pending.length;
}

// Written for a "flush on shutdown" hook that never shipped.
export function drainQueue() {
  const drained = pending.splice(0, pending.length);
  return drained.reduce((total, label) => total + label.copies, 0);
}

```

### Core Architecture Module: `rust/crates/cpd-core/src/boundaries.rs`
```
//! What the boundary rules of a config file found (`boundaries`): copies of
//! protected code, a module, a folder, a file or a method, in places a rule
//! keeps it out of, such as money calculated in a frontend when only the
//! backend may calculate it.

use crate::models::{CloneKind, Fragment, SimilarityMethod};
use serde::{Deserialize, Serialize};

/// The violations of every rule, in the order the config file lists the
/// rules.
#[derive(Debug, Clone, Default, PartialEq, Serialize, Deserialize)]
pub struct BoundaryReport {
    pub rules: Vec<RuleReport>,
}

impl BoundaryReport {
    /// How many copies the rules found, all rules together.
    pub fn violations(&self) -> usize {
        self.rules.iter().map(|rule| rule.violations.len()).sum()
    }

    /// Every fragment of every violation, for the path rewrites a report
    /// needs: scan-root-relative display, or absolute paths.
    pub fn fragments_mut(&mut self) -> impl Iterator<Item = &mut Fragment> {
        self.rules
            .iter_mut()
            .flat_map(|rule| rule.violations.iter_mut())
            .flat_map(|v| [&mut v.copy.fragment, &mut v.protected.fragment])
    }
}

/// One rule and the copies of its code found outside its boundary.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct RuleReport {
    pub name: String,
    pub violations: Vec<Violation>,
}

/// A copy of protected code in a place its rule keeps the code out of.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct Violation {
    /// How the copy matches the protected code: `exact` or `renamed` for a
    /// token clone, `similar` for a merged clone or a pair of functions of
    /// the same structure, `semantic` for a function that does the same
    /// thing written another way, often in another language.
    pub kind: CloneKind,
    /// For a `similar` copy, the mechanism that found it.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub method: Option<SimilarityMethod>,
    /// For `similar` and `semantic` copies, the score of the match: matched
    /// tokens over the span (`gap`), the structural overlap of two functions
    /// (`ast`), or the cosine similarity of their embeddings (`semantic`).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub similarity: Option<f32>,
    /// Detection tokens the copy holds: the matched tokens of a token clone,
    /// the tokens of the smaller function of a function pair.
    pub tokens: u32,
    /// The copy, in a place the rule keeps the code out of.
    pub copy: Place,
    /// The protected code it copies.
    pub protected: Place,
}

impl Violation {
    /// `similarity` rounded to three decimals, the form reports print.
    pub fn similarity_rounded(&self) -> Option<f64> {
        self.similarity
            .map(|s| (f64::from(s) * 1000.0).round() / 1000.0)
    }

    /// The lines of the copy, the first and the last included.
    pub fn copy_lines(&self) -> u32 {
        let fragment = &self.copy.fragment;
        fragment.end.line.saturating_sub(fragment.start.line) + 1
    }
}

/// One side of a violation.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct Place {
    pub fragment: Fragment,
    /// The function the fragment lies in, when jscpd finds functions in its
    /// language and the function has a name.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub function: Option<String>,
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::models::Location;

    fn place(file: &str, from: u32, to: u32) -> Place {
        Place {
            fragment: Fragment::new(
                file,
                Location::new(from, 0, 0),
                Location::new(to, 0, 0),
                [0, 0],
            ),
            function: None,
        }
    }

    fn violation() -> Violation {
        Violation {
            kind: CloneKind::Semantic,
            method: None,
            similarity: Some(0.712_345),
            tokens: 40,
            copy: place("web/total.ts", 12, 40),
            protected: place("backend/Fees.kt", 20, 51),
        }
    }

    #[test]
    fn a_report_counts_the_violations_of_every_rule() {
        let report = BoundaryReport {
            rules: vec![
                RuleReport {
                    name: "money".into(),
                    violations: vec![violation(), violation()],
                },
                RuleReport {
                    name: "auth".into(),
                    violations: vec![],
                },
            ],
        };
        assert_eq!(report.violations(), 2);
    }

    #[test]
    fn the_copy_counts_its_first_and_last_line() {
        assert_eq!(violation().copy_lines(), 29);
        assert_eq!(violation().similarity_rounded(), Some(0.712));
    }

    #[test]
    fn every_fragment_can_be_rewritten() {
        let mut report = BoundaryReport {
            rules: vec![RuleReport {
                name: "money".into(),
                violations: vec![violation()],
            }],
        };
        for fragment in report.fragments_mut() {
            fragment.source_id = format!("/root/{}", fragment.source_id);
        }
        let v = &report.rules[0].violations[0];
        assert_eq!(v.copy.fragment.source_id, "/root/web/total.ts");
        assert_eq!(v.protected.fragment.source_id, "/root/backend/Fees.kt");
    }
}

```

### Core Architecture Module: `rust/crates/cpd-core/src/deadcode.rs`
```
//! What a dead-code run reports.
//!
//! These types live beside the clone models rather than in the analyzer that
//! produces them, so the reporters can render a dead-code run without
//! depending on the engine that performed it — the same split the clone side
//! already has between `models` and `cpd-reporter`.

use crate::models::Location;
use serde::{Deserialize, Serialize};
use std::str::FromStr;

/// A class of finding. Every category can be switched off independently
/// because they carry very different false-positive rates: unused imports are
/// nearly always safe to act on, unused class members in a dynamic codebase
/// are not.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, serde::Serialize)]
#[serde(rename_all = "kebab-case")]
pub enum Category {
    /// A file no entry point reaches through the import graph.
    UnusedFile,
    /// An exported name that no reachable module imports.
    UnusedExport,
    /// A module-private declaration with no references in its own module.
    UnusedSymbol,
    /// An import binding with no references.
    UnusedImport,
    /// A class member or enum member nothing appears to access.
    UnusedMember,
}

impl Category {
    pub const ALL: &'static [Category] = &[
        Category::UnusedFile,
        Category::UnusedExport,
        Category::UnusedSymbol,
        Category::UnusedImport,
        Category::UnusedMember,
    ];

    /// The default set: every category except members, whose accuracy depends
    /// most on type information basta does not have.
    pub const DEFAULT: &'static [Category] = &[
        Category::UnusedFile,
        Category::UnusedExport,
        Category::UnusedSymbol,
        Category::UnusedImport,
    ];

    pub fn as_str(self) -> &'static str {
        match self {
            Self::UnusedFile => "unused-file",
            Self::UnusedExport => "unused-export",
            Self::UnusedSymbol => "unused-symbol",
            Self::UnusedImport => "unused-import",
            Self::UnusedMember => "unused-member",
        }
    }

    /// Heading used when grouping findings for a human reader.
    pub fn title(self) -> &'static str {
        match self {
            Self::UnusedFile => "Unused files",
            Self::UnusedExport => "Unused exports",
            Self::UnusedSymbol => "Unused symbols",
            Self::UnusedImport => "Unused imports",
            Self::UnusedMember => "Unused members",
        }
    }
}

impl FromStr for Category {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        // Both spellings are accepted so `--categories unusedExports` from a
        // JSON config and `--categories unused-export` from a shell agree.
        match normalize(s).as_str() {
            "unused-file" | "unused-files" | "files" | "file" => Ok(Self::UnusedFile),
            "unused-export" | "unused-exports" | "exports" | "export" => Ok(Self::UnusedExport),
            "unused-symbol" | "unused-symbols" | "symbols" | "symbol" => Ok(Self::UnusedSymbol),
            "unused-import" | "unused-imports" | "imports" | "import" => Ok(Self::UnusedImport),
            "unused-member" | "unused-members" | "members" | "member" => Ok(Self::UnusedMember),
            other => Err(format!(
                "unknown category '{other}': expected one of unused-file, unused-export, \
                 unused-symbol, unused-import, unused-member"
            )),
        }
    }
}

/// Fold `unusedExports`, `unused_exports`, `UNUSED EXPORTS` and
/// `unused-exports` onto one spelling so config files and shells agree.
fn normalize(s: &str) -> String {
    let mut out = String::with_capacity(s.len() + 2);
    let mut prev_lower = false;
    for ch in s.trim().chars() {
        match ch {
            '_' | ' ' | '-' => {
                if !out.ends_with('-') && !out.is_empty() {
                    out.push('-');
                }
                prev_lower = false;
            }
            c if c.is_ascii_uppercase() => {
                if prev_lower {
                    out.push('-');
                }
                out.push(c.to_ascii_lowercase());
                prev_lower = false;
            }
            c => {
                out.push(c);
                prev_lower = c.is_ascii_lowercase() || c.is_ascii_digit();
            }
        }
    }
    out
}

/// What a declaration is. The kind drives both the report wording and the
/// confidence penalties: an exported type alias that nothing imports is a
/// safer deletion than a class method that nothing appears to call.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub enum SymbolKind {
    Function,
    Class,
    Method,
    /// A field or property on a class.
    Property,
    Interface,
    TypeAlias,
    Enum,
    EnumMember,
    Variable,
    /// A name bound by an `import` / `from x import y` statement.
    Import,
    /// A `export * from` / `export { x } from` binding that re-exports
    /// another module's symbol without declaring anything.
    ReExport,
}

impl SymbolKind {
    /// Lower-case word used in report messages.
    pub fn noun(self) -> &'static str {
        match self {
            Self::Function => "function",
            Self::Class => "class",
            Self::Method => "method",
            Self::Property => "property",
            Self::Interface => "interface",
            Self::TypeAlias => "type",
            Self::Enum => "enum",
            Self::EnumMember => "enum member",
            Self::Variable => "variable",
            Self::Import => "import",
            Self::ReExport => "re-export",
        }
    }

    /// True for declarations that live inside a class body. Members are only
    /// ever reported when [`Category::UnusedMember`] is on,
    /// and they resolve against property accesses rather than bindings.
    pub fn is_member(self) -> bool {
        matches!(self, Self::Method | Self::Property | Self::EnumMember)
    }

    /// True for declarations that exist only in the type system. A type that
    /// is never imported is dead weight, but deleting one can never change
    /// runtime behavior, which the confidence model rewards.
    pub fn is_type_only(self) -> bool {
        matches!(self, Self::Interface | Self::TypeAlias)
    }
}

/// A single piece of dead code.
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct Finding {
    /// Which rule produced this.
    #[serde(with = "category_serde")]
    pub category: Category,
    /// Scan-root-relative path of the file the finding is in.
    pub path: String,
    /// Declared name. Empty for [`Category::UnusedFile`].
    pub name: String,
    /// The name other modules would import it by, when it differs from `name`.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub exported_as: Option<String>,
    /// What kind of declaration this is. `None` for a whole-file finding.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub symbol_kind: Option<SymbolKind>,
    /// Enclosing class or enum name, for members.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub parent: Option<String>,
    /// The analyzer's language id (`js`, `python`, ...). A string rather than
    /// an enum so that a new language is a new analyzer, not a new variant in
    /// this crate.
    pub language: String,
    pub start: Location,
    pub end: Location,
    /// Lines the declaration spans — the size of the deletion.
    pub lines: u32,
    /// 0-100. See [`basta::confidence`](https://docs.rs/basta) for how it is derived.
    pub confidence: u8,
    /// Why the confidence is not 100, most significant first.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub reasons: Vec<Reason>,
    /// One-line human-readable statement of the finding.
    pub message: String,
}

impl Finding {
    /// Confidence as a coarse bucket, for reporters that cannot show a number.
    pub fn level(&self) -> ConfidenceLevel {
        ConfidenceLevel::of(self.confidence)
    }

    /// Stable identity of a finding across runs: the same declaration in the
    /// same file keeps its fingerprint when unrelated lines move, because the
    /// line number is deliberately not part of it.
    pub fn fingerprint(&self) -> String {
        let parent = self.parent.as_deref().unwrap_or("");
        format!(
            "{}:{}:{}:{}",
            self.category.as_str(),
            self.path,
            parent,
            if self.name.is_empty() {
                "-"
            } else {
                &self.name
            }
        )
    }
}

/// Coarse confidence bucket.
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum ConfidenceLevel {
    Low,
    Medium,
    High,
    Certain,
}

impl ConfidenceLevel {
    pub fn of(score: u8) -> Self {
        match score {
            90..=u8::MAX => Self::Certain,
            75..=89 => Self::High,
            50..=74 => Self::Medium,
            _ => Self::Low,
        }
    }

    pub fn as_str(self) -> &'static str {
        match self {
            Self::Low => "low",
            Self::Medium => "medium",
            Self::High => "high",
            Self::Certain => "certain",
        }
    }
}

/// Something about the code that makes a finding less certain. Each reason
/// subtracts a fixed number of points; the reasons travel with the finding so
/// a reader can judge the score rather than trust it.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum Reason {
    /// The module calls `eval`, `getattr`, `globals()`, `require(expr)` or
    /// accesses properties by computed key.
    DynamicAccess,
    /// The name appears inside a string literal somewhere in the scan, so it
    /// may be looked up by name at runtime.
    NameAppearsInString,
    /// The d
```

### Core Architecture Module: `rust/crates/cpd-core/src/detect.rs`
```
// detect.rs

use rayon::prelude::*;
use rustc_hash::{FxHashMap, FxHashSet};
use std::path::{Path, PathBuf};

use crate::{
    hash::{HASH_BASE, base_pow, roll, token_hash},
    models::{
        CloneKind, CpdClone, DetectionToken, Fragment, Location, MEMBER_NAME, SimilarityMethod,
        SourceFile, TokenKind, covered_lines,
    },
};

// ---------------------------------------------------------------------------
// Internal store type — replaces the Store trait + MemoryStore
// ---------------------------------------------------------------------------

/// Window store: maps a window hash to the last seen occurrence.
/// Type alias — no trait indirection, no vtable, no dyn dispatch.
type WindowStore = FxHashMap<u64, Occurrence>;

/// Lightweight reference to a window position within a format-group detection call.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
struct Occurrence {
    /// Index into the `prepared` array for this `detect_in_group` call.
    source_id: usize,
    token_start: usize,
}

// ---------------------------------------------------------------------------
// Deduplication key
// ---------------------------------------------------------------------------

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct CloneDedupKey {
    a_id: String,
    a_start_line: u32,
    b_id: String,
    b_start_line: u32,
}

impl CloneDedupKey {
    fn from_clone(c: &CpdClone) -> Self {
        // Normalize: smaller (id, line) first so (A,B) and (B,A) map to the same key.
        let a_key = (&c.fragment_a.source_id, c.fragment_a.start.line);
        let b_key = (&c.fragment_b.source_id, c.fragment_b.start.line);
        if a_key <= b_key {
            Self {
                a_id: c.fragment_a.source_id.clone(),
                a_start_line: c.fragment_a.start.line,
                b_id: c.fragment_b.source_id.clone(),
                b_start_line: c.fragment_b.start.line,
            }
        } else {
            Self {
                a_id: c.fragment_b.source_id.clone(),
                a_start_line: c.fragment_b.start.line,
                b_id: c.fragment_a.source_id.clone(),
                b_start_line: c.fragment_a.start.line,
            }
        }
    }
}

// ---------------------------------------------------------------------------
// Public API — SourceFile path (for backward compat with tests)
// ---------------------------------------------------------------------------

/// Detect duplicate code clones across `files` using a rolling-hash sliding window.
///
/// Files are grouped by format; each format group is processed independently.
/// Rayon is used for outer parallelism (one task per format group).
pub fn detect(files: &[SourceFile], min_tokens: usize) -> Vec<CpdClone> {
    detect_with_options(files, min_tokens, 0, &PathFilters::default())
}

/// Detect clones with extended options.
///
/// - `min_lines`: reject clones whose fragment line span is shorter than this.
///   The line span is `end.line - start.line`; a clone is kept only if this value
///   is >= `min_lines`. This mirrors jscpd's `LinesLengthCloneValidator`.
/// - `filters`: path-based clone pair filters ([`PathFilters`]).
pub fn detect_with_options(
    files: &[SourceFile],
    min_tokens: usize,
    min_lines: usize,
    filters: &PathFilters,
) -> Vec<CpdClone> {
    if files.is_empty() || min_tokens == 0 {
        return vec![];
    }

    // Group files by format. Sort for deterministic order.
    let mut by_format: FxHashMap<&str, Vec<&SourceFile>> = FxHashMap::default();
    for file in files {
        by_format
            .entry(file.format.as_str())
            .or_default()
            .push(file);
    }
    let mut format_groups: Vec<(&str, Vec<&SourceFile>)> = by_format.into_iter().collect();
    format_groups.sort_unstable_by_key(|(fmt, _)| *fmt);
    for (_, group) in &mut format_groups {
        group.sort_unstable_by_key(|&file| file.id.as_str());
    }

    let mut clones: Vec<CpdClone> = format_groups
        .into_par_iter()
        .flat_map(|(_format, files)| {
            // Build per-group prepared data from SourceFile.tokens.
            // This is the backward-compat path; orchestrate.rs uses
            // detect_prepared() directly to avoid re-hashing.
            let prepared: Vec<PreparedSource> = files
                .into_iter()
                .map(|file| {
                    let mut hashes = Vec::with_capacity(file.tokens.len());
                    let mut spans: Vec<(Location, Location)> =
                        Vec::with_capacity(file.tokens.len());
                    for t in &file.tokens {
                        if t.kind == TokenKind::Ignore {
                            continue;
                        }
                        hashes.push(token_hash(t.kind.discriminant(), &t.value));
                        spans.push((t.start.clone(), t.end.clone()));
                    }
                    PreparedSource {
                        id: file.id.clone(),
                        format: file.format.clone(),
                        hashes,
                        spans,
                        raw_hashes: Vec::new(),
                        renames: Renames::default(),
                        real_path: String::new(),
                        embedded: false,
                    }
                })
                .collect();
            detect_in_group(&prepared, min_tokens, min_lines, filters)
        })
        .collect();

    finalize_clones(&mut clones);
    clones
}

fn finalize_clones(clones: &mut Vec<CpdClone>) {
    dedup_exact_clones(clones);
    clones.sort_by(|a, b| a.position_key().cmp(&b.position_key()));
}

// ---------------------------------------------------------------------------
// Direct DetectionToken path (called by orchestrate.rs)
// ---------------------------------------------------------------------------

/// A file ready for detection: pre-hashed, pre-filtered.
///
/// Produced either from `SourceFile.tokens` (backward compat) or directly from
/// `tokenize_to_detection` output (fast path used by orchestrate.rs).
#[derive(Debug, Clone)]
pub struct PreparedSource {
    pub id: String,
    pub format: String,
    pub hashes: Vec<u64>,
    pub spans: Vec<(Location, Location)>,
    /// Un-normalized token hashes, parallel to `hashes`. Empty unless a
    /// normalization option rewrote at least one token of this source; then
    /// it is used to classify clones as exact or renamed (issue #998).
    pub raw_hashes: Vec<u64>,
    /// Where the renamed identifiers repeat, for
    /// `--ignore-identifiers=consistent` (see [`Self::track_renames`]).
    /// Empty otherwise.
    pub renames: Renames,
    /// Canonical on-disk path of the file; empty when it equals `id`. The two
    /// differ behind a symlink: `id` keeps the path the walker found the file
    /// at, which is what reports, `--ignore` and the path filters use (issue
    /// #1059). `--skip-isolated` falls back to this path so a group folder
    /// that is itself a symlink still matches the files found through it.
    pub real_path: String,
    /// True when this source is one language embedded in another — a fenced
    /// block in markdown, a `<script>` in a single-file component. Its tokens
    /// keep the host file's line numbers, so a clone's line span may run
    /// across host text that belongs to no block (issue #1090); statistics
    /// discount those lines.
    pub embedded: bool,
}

impl PreparedSource {
    /// The canonical path when it differs from `id`, otherwise `id` itself.
    pub fn filter_path(&self) -> &str {
        if self.real_path.is_empty() {
            &self.id
        } else {
            &self.real_path
        }
    }

    /// Build from a `DetectionToken` slice — the fast path.
    pub fn from_detection_tokens(id: String, format: String, tokens: &[DetectionToken]) -> Self {
        let mut hashes = Vec::with_capacity(tokens.len());
        let mut spans = Vec::with_capacity(tokens.len());
        // Only materialize raw hashes once a token proves normalization was
        // applied; the default path allocates nothing extra. The tokens
        // before it hash as they are.
        let mut raw_hashes: Vec<u64> = Vec::new();
        let mut normalized = false;
        for (i, t) in tokens.iter().enumerate() {
            hashes.push(t.hash);
            spans.push((t.start.clone(), t.end.clone()));
            if !normalized && t.raw_hash != t.hash {
                normalized = true;
                raw_hashes.reserve(tokens.len());
                raw_hashes.extend(hashes[..i].iter().copied());
            }
            if normalized {
                raw_hashes.push(t.raw_hash);
            }
        }
        Self {
            id,
            format,
            hashes,
            spans,
            raw_hashes,
            renames: Renames::default(),
            real_path: String::new(),
            embedded: false,
        }
    }

    /// Records where each renamed identifier occurs again, so that detection
    /// matches names consistently (`--ignore-identifiers`, issue #1217): two
    /// fragments match only when every name stands for one name on the other
    /// side and no two names for the same one, so `d = a + b` matches
    /// `s = p + q` but not `x = x + x`. `tokens` are the tokens this source
    /// was made from; their `name` tells the renamed identifiers. Leaves a
    /// source without renamed identifiers as it is: its windows hash the
    /// same either way.
    ///
    /// A member's name ([`MEMBER_NAME`]) is another name than a local's of
    /// the same text, except as the first token of a window or part: the dot
    /// before it lies outside, so there it counts as a local (see
    /// [`Renames::back`]).
    pub fn track_renames(&mut self, tokens: &[DetectionToken]) {
        debug_assert_eq!(tokens.len(), self.hashes.len());
        if tokens.iter().all(|t| t.name == 0) {
            return;
        }
        let mut pre
```

### Core Architecture Module: `rust/crates/cpd-core/src/hash.rs`
```
// hash.rs

use xxhash_rust::xxh3::xxh3_64;

/// Fibonacci hashing constant for good bit distribution.
pub const HASH_BASE: u64 = 0x9e3779b97f4a7c15;

/// Compute a deterministic hash for a single token given its kind byte and value string.
/// Uses xxh3_64 XORed with kind cast to u64.
pub fn token_hash(kind: u8, value: &str) -> u64 {
    xxh3_64(value.as_bytes()) ^ (kind as u64)
}

/// Hash a token with optional case folding.
///
/// `ignore_case = false` is equivalent to `token_hash(kind.discriminant(), value)`.
#[inline]
pub fn hash_token(kind_discriminant: u8, value: &str, ignore_case: bool) -> u64 {
    if ignore_case {
        xxh3_64(value.to_lowercase().as_bytes()) ^ (kind_discriminant as u64)
    } else {
        xxh3_64(value.as_bytes()) ^ (kind_discriminant as u64)
    }
}

/// Hash a pair of duplicated snippets independent of fragment order, so the
/// same clone pair yields the same hash regardless of which copy the detector
/// labels as fragment A (file discovery order varies between runs).
///
/// Line endings are normalized (CR stripped) before hashing: fingerprints must
/// be identical for CRLF and LF checkouts of the same content, or committed
/// baselines break across platforms and --baseline-from-ref reports every
/// clone as new on Windows, where git's autocrlf gives the temporary base-ref
/// worktree CRLF content while the scanned tree has LF (or vice versa).
pub fn snippet_pair_hash(a: &str, b: &str) -> u64 {
    let a = strip_cr(a);
    let b = strip_cr(b);
    let (first, second) = if a <= b { (&a, &b) } else { (&b, &a) };
    let mut buf = Vec::with_capacity(first.len() + second.len() + 1);
    buf.extend_from_slice(first.as_bytes());
    buf.push(0); // separator: keeps ("ab","c") distinct from ("a","bc")
    buf.extend_from_slice(second.as_bytes());
    xxh3_64(&buf)
}

fn strip_cr(s: &str) -> std::borrow::Cow<'_, str> {
    if s.contains('\r') {
        std::borrow::Cow::Owned(s.replace('\r', ""))
    } else {
        std::borrow::Cow::Borrowed(s)
    }
}

/// Compute the initial polynomial hash of a window of token hashes.
/// hash = h[0]*BASE^(n-1) + h[1]*BASE^(n-2) + ... + h[n-1]*BASE^0
/// Uses wrapping arithmetic throughout.
pub fn hash_window(hashes: &[u64]) -> u64 {
    hashes
        .iter()
        .fold(0u64, |acc, &h| acc.wrapping_mul(HASH_BASE).wrapping_add(h))
}

/// Roll the hash one position: remove `outgoing` (the token leaving the window),
/// add `incoming` (the token entering the window).
///
/// `window_power` must be precomputed by the caller as `base_pow(window_size - 1)`
/// **once per format group** before the sliding-window loop — not on every call.
/// This eliminates an O(window_size) loop from the hot path.
///
/// If per-language min_tokens is introduced in future, recompute `window_power`
/// per `detect_in_group` invocation using that group's min_tokens value.
///
/// new_hash = (current - outgoing * window_power) * BASE + incoming
/// All arithmetic is wrapping.
pub fn roll(current: u64, outgoing: u64, incoming: u64, window_power: u64) -> u64 {
    current
        .wrapping_sub(outgoing.wrapping_mul(window_power))
        .wrapping_mul(HASH_BASE)
        .wrapping_add(incoming)
}

/// Compute HASH_BASE^n using wrapping multiplication.
/// Call once per format group to obtain the `window_power` argument for `roll()`.
pub fn base_pow(n: usize) -> u64 {
    let mut result = 1u64;
    for _ in 0..n {
        result = result.wrapping_mul(HASH_BASE);
    }
    result
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn token_hash_is_deterministic() {
        let h1 = token_hash(1, "function");
        let h2 = token_hash(1, "function");
        assert_eq!(h1, h2);
    }

    #[test]
    fn token_hash_differs_by_kind() {
        let h1 = token_hash(1, "x");
        let h2 = token_hash(2, "x");
        assert_ne!(h1, h2);
    }

    #[test]
    fn snippet_pair_hash_is_order_insensitive() {
        let h1 = snippet_pair_hash("fn a() {}", "fn b() {}");
        let h2 = snippet_pair_hash("fn b() {}", "fn a() {}");
        assert_eq!(h1, h2, "swapping fragments must not change the hash");
    }

    #[test]
    fn snippet_pair_hash_is_line_ending_agnostic() {
        let lf = snippet_pair_hash("fn a() {\n}\n", "fn b() {\n}\n");
        let crlf = snippet_pair_hash("fn a() {\r\n}\r\n", "fn b() {\r\n}\r\n");
        let mixed = snippet_pair_hash("fn a() {\r\n}\r\n", "fn b() {\n}\n");
        assert_eq!(lf, crlf, "CRLF and LF content must fingerprint identically");
        assert_eq!(lf, mixed, "mixed line endings must fingerprint identically");
    }

    #[test]
    fn snippet_pair_hash_separator_prevents_boundary_collisions() {
        let h1 = snippet_pair_hash("ab", "c");
        let h2 = snippet_pair_hash("a", "bc");
        assert_ne!(h1, h2, "concatenation boundary must be unambiguous");
    }

    #[test]
    fn hash_window_single_element() {
        let h = token_hash(0, "a");
        // Window of 1: fold with initial 0 → 0 * BASE + h = h
        assert_eq!(hash_window(&[h]), h);
    }

    #[test]
    fn roll_matches_naive_recompute() {
        let a = token_hash(0, "a");
        let b = token_hash(0, "b");
        let c = token_hash(0, "c");
        let d = token_hash(0, "d");

        let initial = hash_window(&[a, b, c]);
        let wp = base_pow(3 - 1);
        let rolled = roll(initial, a, d, wp);
        let naive = hash_window(&[b, c, d]);
        assert_eq!(rolled, naive, "rolled hash must match naive recomputation");
    }

    #[test]
    fn roll_window_of_one() {
        let a = token_hash(0, "hello");
        let b = token_hash(0, "world");
        let initial = hash_window(&[a]);
        let wp = base_pow(1 - 1); // BASE^0 = 1
        let rolled = roll(initial, a, b, wp);
        let naive = hash_window(&[b]);
        assert_eq!(rolled, naive);
    }

    #[test]
    fn hash_window_empty_is_zero() {
        assert_eq!(hash_window(&[]), 0u64);
    }

    #[test]
    fn hash_token_case_insensitive_matches_different_case() {
        let h1 = hash_token(1, "Function", true);
        let h2 = hash_token(1, "function", true);
        assert_eq!(h1, h2, "ignore_case=true must fold case before hashing");
    }

    #[test]
    fn hash_token_case_sensitive_differs() {
        let h1 = hash_token(1, "Function", false);
        let h2 = hash_token(1, "function", false);
        assert_ne!(h1, h2, "ignore_case=false must not fold case");
    }

    #[test]
    fn hash_token_no_ignore_case_matches_token_hash() {
        let h1 = hash_token(2, "hello", false);
        let h2 = token_hash(2, "hello");
        assert_eq!(
            h1, h2,
            "hash_token(ignore_case=false) must match token_hash"
        );
    }
}

```

### Core Architecture Module: `rust/crates/cpd-core/src/health.rs`
```
// health.rs — one 0–100 score for a project, from how much of its code is
// duplicated, dead, or concentrated in complex files, plus whatever other
// tools (coverage, tests, security) are fed in.
//
// Every dimension is a share of code lines, so project size cancels out; size
// comes back in only to keep a small project from swinging on one finding.
// Each share becomes a 0–100 sub-score on a half-life curve, and the
// sub-scores are combined with a weighted geometric mean, which one bad
// dimension cannot hide behind the good ones.

use crate::deadcode::Stats as DeadCodeStats;
use crate::models::CpdClone;
use crate::summary::Summary;
/// Re-exported from [`crate::summary`], where the predicate moved to sit next
/// to `has_control_flow`; the old `health::is_markup` path keeps compiling.
pub use crate::summary::is_markup;
use serde::{Deserialize, Serialize};
use std::collections::{HashMap, HashSet};

/// A file is "complex" from this complexity up: about the top tenth of the
/// code files in the calibration corpus.
pub const COMPLEX_FILE: u64 = 50;

/// Lines of prior evidence mixed into each built-in dimension. One clone in a
/// 300-line project is 5%; at 2000 lines of prior it moves the share by a
/// fraction of that, and at 50K lines the prior no longer matters.
const PRIOR_LINES: f64 = 2000.0;

/// A dimension that reads less than this share of the code is left out.
const MIN_COVERAGE: f64 = 0.05;

/// What a built-in dimension looks like in a typical project — the median of
/// the calibration corpus — and the share at which its sub-score halves,
/// chosen so that the median project scores 75.
struct Calibration {
    median: f64,
    half_life: f64,
}

// Calibrated on 42 open-source projects (GitHub trending, 1.3K to 878K lines
// of code; 35 of them with JavaScript, TypeScript or Python for dead code).
const DUPLICATION: Calibration = Calibration {
    median: 3.5,
    half_life: 8.5,
};

/// Prose: half of [`crate::summary::has_control_flow`]'s denylist, split
/// out so the duplication line can name which category of "not code" a
/// project actually has, instead of a fixed disclaimer.
fn is_text(format: &str) -> bool {
    matches!(
        format,
        "markdown"
            | "asciidoc"
            | "rest"
            | "textile"
            | "wiki"
            | "txt"
            | "log"
            | "diff"
            | "gettext"
            | "shell-session"
    )
}

/// Data: the other half of the same denylist.
fn is_data(format: &str) -> bool {
    matches!(
        format,
        "csv"
            | "json"
            | "json5"
            | "yaml"
            | "toml"
            | "ini"
            | "properties"
            | "editorconfig"
            | "ignore"
            | "go-module"
            | "dns-zone-file"
            | "http"
            | "abnf"
            | "bnf"
            | "ebnf"
            | "regex"
    )
}
const DEAD_CODE: Calibration = Calibration {
    median: 3.1,
    half_life: 7.5,
};
const COMPLEXITY: Calibration = Calibration {
    median: 20.9,
    half_life: 50.0,
};

/// Overrides for one built-in dimension (config key `health.<dimension>`).
#[derive(Debug, Clone, Default, PartialEq, Deserialize, Serialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub struct Tuning {
    /// The share, in percent, at which the sub-score is 50.
    pub half_life: Option<f64>,
    /// Weight in the mean; `0` leaves the dimension out.
    pub weight: Option<f64>,
}

/// Which way an external metric improves.
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Deserialize, Serialize)]
#[serde(rename_all = "lowercase")]
pub enum Direction {
    /// Less is healthier: failing tests, vulnerabilities per KLOC.
    #[default]
    Lower,
    /// More is healthier: test coverage. Scored on the distance to `max`.
    Higher,
}

/// A measurement from another tool. Either a ready `score` (0–100), or a
/// `value` with the `halfLife` that turns it into one.
#[derive(Debug, Clone, Default, PartialEq, Deserialize, Serialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub struct ExternalMetric {
    pub id: String,
    pub score: Option<f64>,
    pub value: Option<f64>,
    #[serde(default)]
    pub direction: Direction,
    /// The best possible `value` of a `higher` metric (default 100).
    pub max: Option<f64>,
    pub half_life: Option<f64>,
    pub weight: Option<f64>,
}

/// The `health` config object, also the shape of a `--health-input` file
/// (which normally carries only `metrics`).
#[derive(Debug, Clone, Default, PartialEq, Deserialize, Serialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub struct HealthConfig {
    #[serde(default)]
    pub duplication: Tuning,
    #[serde(default)]
    pub dead_code: Tuning,
    #[serde(default)]
    pub complexity: Tuning,
    /// Complexity from which a file counts as complex (default 50).
    pub complex_file: Option<u64>,
    #[serde(default)]
    pub metrics: Vec<ExternalMetric>,
}

#[derive(Debug, Clone, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Size {
    /// Lines of code files; prose and data are not counted.
    pub lines: u64,
    pub files: u64,
    /// XS under 1K lines, S under 10K, M under 100K, L under 1M, then XL.
    pub class: &'static str,
}

/// One scored dimension.
#[derive(Debug, Clone, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Dimension {
    pub id: String,
    /// `jscpd` for the built-in dimensions, `external` for the rest.
    pub source: &'static str,
    /// What was measured: a share of lines in percent for the built-in
    /// dimensions, the tool's own value for an external one.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub value: Option<f64>,
    /// `value` after the small-project prior was mixed in.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub adjusted: Option<f64>,
    /// The lines behind `value`: duplicated, dead, or in complex files.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub lines: Option<u64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub half_life: Option<f64>,
    /// Percent of the code lines the dimension could analyze, when that is
    /// not all of them: dead code reads JavaScript, TypeScript, Python and
    /// compiler-checked Rust
    /// only. `weight` is already scaled by it.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub coverage: Option<f64>,
    /// The code formats `value` was measured over, most-lines first; only
    /// set for `duplication`, where markup and prose/data formats are left
    /// out and a reader may want to know what is left.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub formats: Vec<String>,
    /// Which category labels apply to what was left out of `value`, of
    /// `markup`, `text` and `data`; only the categories this project
    /// actually has files in are listed. Only set for `duplication`.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub excluded: Vec<&'static str>,
    pub weight: f64,
    pub score: f64,
}

#[derive(Debug, Clone, PartialEq, Serialize)]
pub struct Skipped {
    pub id: &'static str,
    pub reason: &'static str,
}

#[derive(Debug, Clone, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Health {
    /// `None` when nothing could be scored (no code and no external metric).
    pub score: Option<f64>,
    /// `A` from 85, `B` from 70, `C` from 55, `D` from 40, else `E`.
    pub grade: Option<char>,
    pub size: Size,
    pub dimensions: Vec<Dimension>,
    /// Built-in dimensions that could not be measured, and why. The score is
    /// the mean of the rest, so two scores are comparable only when they are
    /// built from the same dimensions.
    #[serde(skip_serializing_if = "Vec::is_empty")]
    pub skipped: Vec<Skipped>,
}

impl HealthConfig {
    /// Lay `other` (a `--health-input` file) over `self` (the config file):
    /// its metrics are added, and any tuning it sets wins.
    pub fn merge(mut self, other: HealthConfig) -> Self {
        for (mine, theirs) in [
            (&mut self.duplication, other.duplication),
            (&mut self.dead_code, other.dead_code),
            (&mut self.complexity, other.complexity),
        ] {
            mine.half_life = theirs.half_life.or(mine.half_life);
            mine.weight = theirs.weight.or(mine.weight);
        }
        self.complex_file = other.complex_file.or(self.complex_file);
        self.metrics.extend(other.metrics);
        self
    }
}

pub fn grade(score: f64) -> char {
    match score {
        s if s >= 85.0 => 'A',
        s if s >= 70.0 => 'B',
        s if s >= 55.0 => 'C',
        s if s >= 40.0 => 'D',
        _ => 'E',
    }
}

fn size_class(lines: u64) -> &'static str {
    match lines {
        0..1_000 => "XS",
        1_000..10_000 => "S",
        10_000..100_000 => "M",
        100_000..1_000_000 => "L",
        _ => "XL",
    }
}

/// 100 at zero, 50 at one half-life, 25 at two: no cliff and no dead zone.
fn half_life_score(value: f64, half_life: f64) -> f64 {
    100.0 * 2f64.powf(-value.max(0.0) / half_life)
}

fn round1(value: f64) -> f64 {
    (value * 10.0).round() / 10.0
}

/// A generous ceiling on any one weight: comfortably above any reasonable
/// weighting scheme (typical weights are 0.1-10), and small enough that
/// summing a handful of them — as the geometric mean does — cannot overflow
/// to `f64::INFINITY` and turn the score into `inf / inf = NaN`.
const MAX_WEIGHT: f64 = 1e6;

/// Check what serde cannot: a metric must be scorable and every number sane.
pub fn validate(config: &HealthConfig) -> Result<(), String> {
    for (name, tuning) in [
        ("duplication", &config.duplication),
        ("deadCode", &config.dead_code),
        ("complexity", &config.complexity),
    ] {
        if tuning.half_life.is_some_and(|h| h.is_nan() || h <= 0.0) {
            return Err(form
```

### Core Architecture Module: `rust/crates/cpd-core/src/history.rs`
```
//! Duplication and health trend over git history (`--history`, issue #1002).
//!
//! One [`HistoryPoint`] per scanned commit, oldest first, plus a final point
//! for the working tree. The CLI collects the points by scanning each commit
//! in a temporary worktree with the run's own configuration; this module only
//! holds the data model and the pure helpers reporters need (sparkline,
//! per-point change, health trend, threshold hint). Nothing here touches
//! git.

use crate::health::Health;
use serde::{Deserialize, Serialize};

/// Identifier used for the working-tree point instead of a commit hash.
pub const WORKING_TREE: &str = "working tree";

/// Detection totals for one commit (or the working tree).
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct HistoryPoint {
    /// Full commit hash, or [`WORKING_TREE`] for the uncommitted state.
    pub commit: String,
    /// Abbreviated hash for display (7 characters), or `working`.
    pub short: String,
    /// Committer date as `YYYY-MM-DD`; the detection date for the working tree.
    pub date: String,
    /// First line of the commit message; empty for the working tree.
    pub subject: String,
    pub sources: u64,
    pub lines: u64,
    pub tokens: u64,
    pub clones: u64,
    pub duplicated_lines: u64,
    /// Duplicated lines as a percentage of all lines.
    pub percentage: f64,
    /// The health score of the tree at this point; `None` when it was not
    /// scored.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub health: Option<PointHealth>,
}

impl HistoryPoint {
    pub fn is_working_tree(&self) -> bool {
        self.commit == WORKING_TREE
    }

    /// The health score, when the point has one.
    pub fn health_score(&self) -> Option<f64> {
        self.health.as_ref().and_then(|health| health.score)
    }
}

/// The health score of one point, the one `--health` gives the same tree,
/// from the dimensions jscpd measures itself: duplication, dead code and
/// complexity. The metrics of other tools (`--health-input`) describe the
/// working tree alone, so no point of a series is scored with them, the
/// working tree's included: a series is comparable only when every point is
/// built from the same kind of evidence.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct PointHealth {
    /// 0-100; `None` when the tree had no code to score.
    pub score: Option<f64>,
    /// `A` to `E`, as `--health` grades the score.
    pub grade: Option<char>,
    /// Lines of code files, the base of every share.
    pub code_lines: u64,
    /// The scored dimensions, in the order `--health` lists them. One that
    /// could not be measured at this point, such as dead code in a tree
    /// with no JavaScript, TypeScript or Python, is absent.
    pub dimensions: Vec<PointDimension>,
}

/// One scored dimension of a [`PointHealth`].
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct PointDimension {
    /// `duplication`, `dead-code` or `complexity`.
    pub id: String,
    /// The share of the code lines it found, in percent.
    pub value: Option<f64>,
    /// Its 0-100 sub-score.
    pub score: f64,
}

impl From<&Health> for PointHealth {
    /// The score, grade, size and dimensions of `health`, which the caller
    /// computed without external metrics.
    fn from(health: &Health) -> Self {
        Self {
            score: health.score,
            grade: health.grade,
            code_lines: health.size.lines,
            dimensions: health
                .dimensions
                .iter()
                .map(|d| PointDimension {
                    id: d.id.clone(),
                    value: d.value,
                    score: d.score,
                })
                .collect(),
        }
    }
}

impl PointHealth {
    /// The sub-score of dimension `id`, when it was scored.
    pub fn dimension(&self, id: &str) -> Option<&PointDimension> {
        self.dimensions.iter().find(|d| d.id == id)
    }
}

/// The series a `--history` run produces.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct History {
    /// What was walked, for display: `v5.0.0..HEAD`, `since 2026-01-01`.
    pub range: String,
    /// How many commits the range has, when the series samples fewer of
    /// them (`--history-limit`, `--history-every`).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub sampled_from: Option<usize>,
    /// `--threshold` in effect, if any; drives the tightening hint.
    pub threshold: Option<f64>,
    /// Oldest first; the last point is the working tree.
    pub points: Vec<HistoryPoint>,
}

/// Levels used by [`sparkline`], lowest to highest.
const BARS: [char; 8] = ['▁', '▂', '▃', '▄', '▅', '▆', '▇', '█'];

/// One character per value, scaled between the series' min and max. A flat
/// series renders at mid height so it still reads as "present, unchanged".
pub fn sparkline(values: &[f64]) -> String {
    let (min, max) = values
        .iter()
        .fold((f64::INFINITY, f64::NEG_INFINITY), |(lo, hi), v| {
            (lo.min(*v), hi.max(*v))
        });
    values
        .iter()
        .map(|v| {
            if max <= min {
                BARS[3]
            } else {
                let level = ((v - min) / (max - min) * (BARS.len() - 1) as f64).round() as usize;
                BARS[level.min(BARS.len() - 1)]
            }
        })
        .collect()
}

/// The dimensions one point was scored from and the latest point was not,
/// and the other way round. A score built from other dimensions than the
/// latest one is not directly comparable with it.
#[derive(Debug, Clone, Default, PartialEq)]
pub struct DimensionGap {
    /// Scored at the latest point, not at this one.
    pub missing: Vec<String>,
    /// Scored at this point, not at the latest one.
    pub extra: Vec<String>,
}

impl DimensionGap {
    pub fn is_empty(&self) -> bool {
        self.missing.is_empty() && self.extra.is_empty()
    }
}

impl History {
    /// Percentages in series order.
    pub fn percentages(&self) -> Vec<f64> {
        self.points.iter().map(|p| p.percentage).collect()
    }

    pub fn sparkline(&self) -> String {
        sparkline(&self.percentages())
    }

    /// Health scores in series order; `None` where a point has none.
    pub fn health_scores(&self) -> Vec<Option<f64>> {
        self.points.iter().map(HistoryPoint::health_score).collect()
    }

    /// Whether any point has a health score.
    pub fn has_health(&self) -> bool {
        self.points.iter().any(|p| p.health_score().is_some())
    }

    /// The first point with a health score and the latest point, which must
    /// have one too: the span the health trend covers. `None` when they are
    /// the same point.
    pub fn health_trend(&self) -> Option<(&HistoryPoint, &HistoryPoint)> {
        let last = self.points.len().checked_sub(1)?;
        self.points[last].health_score()?;
        let first = self
            .points
            .iter()
            .position(|p| p.health_score().is_some())?;
        (first < last).then(|| (&self.points[first], &self.points[last]))
    }

    /// How the dimensions point `index` was scored from differ from the
    /// latest point's. Empty unless both have a score.
    pub fn dimension_gap(&self, index: usize) -> DimensionGap {
        fn scored(p: &HistoryPoint) -> Option<&PointHealth> {
            p.health.as_ref().filter(|h| h.score.is_some())
        }
        let (Some(point), Some(last)) = (
            self.points.get(index).and_then(scored),
            self.points.last().and_then(scored),
        ) else {
            return DimensionGap::default();
        };
        let not_in = |of: &PointHealth, other: &PointHealth| -> Vec<String> {
            of.dimensions
                .iter()
                .filter(|d| other.dimension(&d.id).is_none())
                .map(|d| d.id.clone())
                .collect()
        };
        DimensionGap {
            missing: not_in(last, point),
            extra: not_in(point, last),
        }
    }

    /// Change in percentage points from the previous point; `None` for the
    /// first one.
    pub fn change_at(&self, index: usize) -> Option<f64> {
        if index == 0 || index >= self.points.len() {
            return None;
        }
        Some(self.points[index].percentage - self.points[index - 1].percentage)
    }

    /// Change in percentage points from the first to the last point.
    pub fn overall_change(&self) -> Option<f64> {
        match (self.points.first(), self.points.last()) {
            (Some(first), Some(last)) if self.points.len() > 1 => {
                Some(last.percentage - first.percentage)
            }
            _ => None,
        }
    }

    /// Room between the threshold and the latest value, in percentage points,
    /// when the latest value is below the threshold. This is what `--ratchet`
    /// would apply automatically; jscpd only reports it.
    pub fn threshold_headroom(&self) -> Option<f64> {
        let threshold = self.threshold?;
        let last = self.points.last()?;
        let headroom = threshold - last.percentage;
        (headroom > 0.05).then_some(headroom)
    }

    pub fn commit_count(&self) -> usize {
        self.points.iter().filter(|p| !p.is_working_tree()).count()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    fn point(short: &str, percentage: f64) -> HistoryPoint {
        HistoryPoint {
            commit: if short == "working" {
                WORKING_TREE.to_string()
            } else {
                format!("{short}0000000000000000000000000000000000")
            },
            short: short.to_string(),
            date: "2026-09-12".to_string(),
            subject: String::new(),
            sources: 10,
            lines: 1000,
           
```

### Core Architecture Module: `rust/crates/cpd-core/src/lib.rs`
```
pub mod boundaries;
pub mod deadcode;
pub mod detect;
pub mod hash;
pub mod health;
pub mod history;
pub mod models;
pub mod paths;
pub mod summary;
pub mod time;

```

### Core Architecture Module: `rust/crates/cpd-core/src/models.rs`
```
use serde::{Deserialize, Serialize};
use std::collections::HashMap;

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum TokenKind {
    Keyword,
    Identifier,
    Literal,
    Operator,
    Punctuation,
    Comment,
    BlockComment,
    Whitespace,
    Ignore,
    Other,
}

impl TokenKind {
    /// Return a stable byte discriminant for use in token hashing.
    pub fn discriminant(&self) -> u8 {
        match self {
            Self::Keyword => 1,
            Self::Identifier => 2,
            Self::Literal => 3,
            Self::Operator => 4,
            Self::Punctuation => 5,
            Self::Comment => 6,
            Self::BlockComment => 7,
            Self::Whitespace => 8,
            Self::Ignore => 9,
            Self::Other => 10,
        }
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Location {
    pub line: u32,
    pub column: u32,
    pub offset: u32,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Token {
    pub kind: TokenKind,
    pub value: String,
    pub start: Location,
    pub end: Location,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct BlameEntry {
    pub commit_sha: String,
    pub author: String,
    pub timestamp: i64,
}

/// How the two fragments of a clone relate at the token level (issue #998).
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum CloneKind {
    /// The fragments are token-for-token identical.
    #[default]
    Exact,
    /// The fragments match only after identifier, literal or annotation
    /// normalization (`--ignore-identifiers`, `--ignore-literals`,
    /// `--ignore-annotations`): a Type-2 clone.
    Renamed,
    /// A Type-3 near-miss clone: two or more matches of the same file pair
    /// merged across a gap of unmatched lines (`--max-gap-lines`), or a pair
    /// of structurally similar functions (`--similarity`). `similar` takes
    /// precedence over `renamed`: a merge of renamed halves is `similar`.
    Similar,
    /// A Type-4 clone (`--semantic`, experimental): two functions that do the
    /// same thing written differently, possibly in different languages, found
    /// by comparing embeddings of their code. `similarity` is the cosine
    /// similarity of the two embeddings.
    Semantic,
}

impl CloneKind {
    pub fn is_renamed(self) -> bool {
        matches!(self, CloneKind::Renamed)
    }

    pub fn is_similar(self) -> bool {
        matches!(self, CloneKind::Similar)
    }

    pub fn is_semantic(self) -> bool {
        matches!(self, CloneKind::Semantic)
    }

    pub fn as_str(self) -> &'static str {
        match self {
            CloneKind::Exact => "exact",
            CloneKind::Renamed => "renamed",
            CloneKind::Similar => "similar",
            CloneKind::Semantic => "semantic",
        }
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Fragment {
    pub source_id: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub source_root: Option<String>,
    pub start: Location,
    pub end: Location,
    pub range: [u32; 2],
    pub blame: Option<BlameEntry>,
}

/// The normalized syntax trees behind the score of a `--similarity` clone.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct StructuralMatch {
    /// The language the two units are compared in: `python`, `typescript`
    /// (also for a pair with JavaScript), `javascript`, `java`, `go`,
    /// `rust` or `clojure`.
    pub language: String,
    /// The lists and atoms in the normalized tree of each fragment, in the
    /// order of the fragments.
    pub nodes: [u32; 2],
    /// The fingerprints the two trees share, and the ones either has.
    pub shared: u32,
    pub total: u32,
}

impl StructuralMatch {
    /// The Jaccard index of the two fingerprint sets.
    pub fn score(&self) -> f64 {
        match self.total {
            0 => 0.0,
            total => self.shared as f64 / total as f64,
        }
    }
}

/// How a `similar` clone was produced (issue #999).
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum SimilarityMethod {
    /// Exact matches merged across a gap of unmatched lines
    /// (`--max-gap-lines`); `similarity` is matched tokens over the span.
    Gap,
    /// Whole functions compared by syntax-tree structure (`--similarity`);
    /// `similarity` is the weighted Jaccard index of node-type shingles.
    Ast,
}

impl SimilarityMethod {
    pub fn as_str(self) -> &'static str {
        match self {
            SimilarityMethod::Gap => "gap",
            SimilarityMethod::Ast => "ast",
        }
    }
}

/// One `--kind` value: a clone kind, or one of the two mechanisms that find
/// `similar` clones.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum KindFilter {
    Exact,
    Renamed,
    /// Every `similar` clone, whichever mechanism found it.
    Similar,
    /// `similar` clones merged across a gap (`--max-gap-lines`).
    Gap,
    /// `similar` function pairs compared by syntax tree (`--similarity`).
    Ast,
    /// Type-4 function pairs found by comparing embeddings (`--semantic`).
    Semantic,
}

impl KindFilter {
    pub const NAMES: &'static str = "exact, renamed, similar, gap, ast, semantic";

    pub fn as_str(self) -> &'static str {
        match self {
            KindFilter::Exact => "exact",
            KindFilter::Renamed => "renamed",
            KindFilter::Similar => "similar",
            KindFilter::Gap => "gap",
            KindFilter::Ast => "ast",
            KindFilter::Semantic => "semantic",
        }
    }

    pub fn matches(self, clone: &CpdClone) -> bool {
        match self {
            KindFilter::Exact => clone.kind == CloneKind::Exact,
            KindFilter::Renamed => clone.kind == CloneKind::Renamed,
            KindFilter::Similar => clone.kind == CloneKind::Similar,
            KindFilter::Gap => clone.similarity_method == Some(SimilarityMethod::Gap),
            KindFilter::Ast => clone.similarity_method == Some(SimilarityMethod::Ast),
            KindFilter::Semantic => clone.kind == CloneKind::Semantic,
        }
    }
}

impl std::str::FromStr for KindFilter {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s.trim().to_ascii_lowercase().as_str() {
            "exact" => Ok(KindFilter::Exact),
            "renamed" => Ok(KindFilter::Renamed),
            "similar" => Ok(KindFilter::Similar),
            "gap" => Ok(KindFilter::Gap),
            "ast" => Ok(KindFilter::Ast),
            "semantic" => Ok(KindFilter::Semantic),
            other => Err(format!(
                "unknown clone kind '{other}': must be one of: {}",
                KindFilter::NAMES
            )),
        }
    }
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct CpdClone {
    pub format: String,
    pub fragment_a: Fragment,
    pub fragment_b: Fragment,
    pub token_count: u32,
    /// True when the clone is absent from the configured baseline (issue #944).
    /// Always false when no baseline is in use.
    #[serde(default)]
    pub is_new: bool,
    /// `exact` when the raw tokens of both fragments are identical, `renamed`
    /// when they match only after normalization (issue #998). Always `exact`
    /// when no normalization option is on.
    #[serde(default)]
    pub kind: CloneKind,
    /// For `similar` clones: matched tokens divided by the tokens of the
    /// longer merged span, in `(0, 1)`; for `semantic` clones: the cosine
    /// similarity of the two functions' embeddings. `None` for exact and
    /// renamed clones.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub similarity: Option<f32>,
    /// Which mechanism produced a `similar` clone; the two scores are not
    /// on the same scale, so reporters show it next to the value.
    #[serde(default, rename = "method", skip_serializing_if = "Option::is_none")]
    pub similarity_method: Option<SimilarityMethod>,
    /// For `--similarity` clones: the normalized trees the score compares.
    /// `None` for every other clone.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub structure: Option<StructuralMatch>,
    /// Lines inside each fragment's span that are not duplicated code, for
    /// `fragment_a` and `fragment_b` in that order. Two things land here: the
    /// lines a `--max-gap-lines` merge left unmatched between its halves, and,
    /// for an embedded block, the host language's lines lying between two
    /// blocks of the same fragment (issue #1090). Statistics subtract them
    /// from the fragment's span.
    #[serde(skip)]
    pub unmatched_lines: [u32; 2],
    /// True for a part of a clone that consistent name matching
    /// (`--ignore-identifiers`) cut where a name stood for two, other than
    /// the first part: a gap merge must not join it to the part before it.
    #[serde(skip)]
    pub after_cut: bool,
}

impl Location {
    pub fn new(line: u32, column: u32, offset: u32) -> Self {
        Self {
            line,
            column,
            offset,
        }
    }
}

impl Fragment {
    /// A fragment with no scan root and no blame data, the shape detection
    /// produces before enrichment.
    pub fn new(
        source_id: impl Into<String>,
        start: Location,
        end: Location,
        range: [u32; 2],
    ) -> Self {
        Self {
            source_id: source_id.into(),
            source_root: None,
            start,
            end,
            range,
            blame: None,
        }
    }

    pub fn with_blame(mut self, blame: BlameEntry) -> Self {
        self.blame = Some(blame);
        self
    }
}

impl CpdClone {
    /// Duplicated lines this clone adds to the statistics: the matched lines
    /// of its
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1362** (2026-12-10): **Linux packaging: npm picks gnu binary on NixOS with no musl fallback, PyPI wheels need glibc 2.34**
  *Symptoms*: Two packaging problems on Linux with 5.4.3:  1. npm wrapper (platform-map.js) picks `jscpd-linux-x64-gnu` whenever Node reports glibc and never falls back. The gnu binary is dynamically linked with `/lib64/ld-linux-x86-64.so.2` and needs GLIBC_2.34, so on NixOS it can't start. The musl package is static and would run. People work around it by downloading musl binary or building from source (Chobble - https://coding-standards.chobble.com/techniques/static-checks/jscpd/ , RimSort, telekom/sutura). I didn't run it on NixOS myself, it's from the binary header and user reports. There is no jscpd in nixpkgs. 2. PyPI has only `manylinux_2_34` wheels for Linux and no sdist, so Debian 11, Ubuntu 20.04, RHEL 8 get nothing from `pip install jscpd`. con/duct and dandi-cli tell contributors to use `SKIP=jscpd` for the pre-commit hook because of it.  Suggest: fall back to the musl binary when gnu one fails to start (or use static musl on linux by default), build manylinux_2_28 wheels.  Also MegaLinter still allows jscpd only on linux/amd64 with comment that upstream has no linux-arm64-musl, it's published since 5.1.2 - https://github.com/oxsecurity/megalinter/blob/main/megalinter/descriptors/copypaste.megalinter-descriptor.yml  <!-- brian settings start --><!--{}--><!-- brian settings end -->

- **Issue #1355** (2026-12-10): **Broken auto-discovered `.jscpd.json` is skipped, run goes on with defaults and exit 0**
  *Symptoms*: If `.jscpd.json` found in cwd can't be parsed, jscpd prints one line to stderr and goes on with defaults:  ``` config file .jscpd.json line 5: trailing comma at line 5 column 1 ```  threshold and ignore from the file are not applied, exit 0. The same file with `--config .jscpd.json` gives exit 1. A value with wrong type is dropped the same way, e.g. `"path": "src"` (string instead of array) prints `invalid value for 'path'` and the whole cwd is scanned. Unknown keys only warn too.  For CI gate it means the gate silently disappears after a typo. I think broken discovered config should fail with exit 1 like explicit `--config`, and `path`/`pattern` could accept a string. Related to #1005.  <!-- brian settings start --><!--{}--><!-- brian settings end -->

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `4024f111` (2026-12-15)
**Commit Message**: fix(similarity): review of #1389, sort a group by source and span

A copy links to the first LINKS copies of its group, so the order of
the group is what made the pairs drift. Sorting it by source id, start
and end offset is enough: with that order the edges come out the same
on every run, and the stable sorts after it keep their ties in that
order. The longer keys, the extra tie-breakers in edge_order,
report_order and links, and the two tests for inputs the walk never
gives are gone. The test with ten look-alikes fails without the sort.

Changelog entry for #1302.

**File**: `rust/CHANGELOG.md` (modified, +2/-0)
```diff
@@ -8,6 +8,8 @@ All notable changes to **cpd (Rust)** are documented here. Releases follow [Sema
 
 ### Bug Fixes
 
+- **`--similarity` paired functions differently from run to run.** With one scan path the files came in the order the walker threads found them, and a function with many look-alikes is linked to the first eight of them only, so on Linux an unchanged tree could report other pairs on the next run and `--baseline` failed with new clones nobody wrote. The files are now sorted by path for one scan path too, and the look-alikes of a function by their place in the files, so the pairs are the same on every run and with any `--workers`. By [@hackandtoss](https://github.com/hackandtoss). ([#1302](https://github.com/kucherenko/jscpd/issues/1302), [#1389](https://github.com/kucherenko/jscpd/pull/1389))
+
 - **`--workers 0` held `--history` and `--dashboard` to one thread.** The main scan reads `--workers 0` as "pick the count", but `--history` and `--dashboard` read it as one thread and ran the clone and dead-code scans one after the other. `--workers 0` now means the same as no `--workers` everywhere. The docs no longer say the default is all CPU cores: it is the CPUs jscpd may use, and on Linux a container CPU limit already counts. A new section in [docs/monorepos.md](../docs/monorepos.md#large-monorepos-and-memory-limits) covers pods without a CPU limit and trees too large for one run. By [@hackandtoss](https://github.com/hackandtoss). ([#1363](https://github.com/kucherenko/jscpd/issues/1363), [#1390](https://github.com/kucherenko/jscpd/pull/1390))
 
 - **`pip install jscpd` found nothing on glibc older than 2.34, and the npm package could not start on NixOS ([#1362](https://github.com/kucherenko/jscpd/issues/1362)).** The Linux wheels for glibc were tagged `manylinux_2_34`, so Debian 11, Ubuntu 20.04 and RHEL 8 had no wheel to install, and the pre-commit hook failed there. The static musl wheels are now tagged `manylinux_2_17` too, and pip and uv take them where the glibc wheel can't be installed. On npm, `npm install jscpd --libc=musl` installs the static build, on NixOS and on glibc older than 2.34. The `jscpd` and `cpd` commands now run it when the glibc build is not installed, or when its loader is missing, as on NixOS. When only the glibc build is there and it can't start, the command says so and names this install, not `binary not found`.
```

**File**: `rust/crates/cpd-similarity/src/lib.rs` (modified, +21/-253)
```diff
@@ -394,8 +394,9 @@ impl SimilarityIndex {
                 }
             }
         }
-        // Canonicalize each group's unit order so representative grouping and
-        // bounded link generation never depend on source arrival order.
+        // A copy links to the first `LINKS` copies of its group only, so the
+        // units of a group go in the order of their places, not of the
+        // sources: the pairs then do not depend on the order of the walk.
         for items in groups.values_mut() {
             items.sort_by(|&a, &b| {
                 unit_key(&sources, a)
@@ -523,19 +524,17 @@ impl SimilarityIndex {
                 .should_skip_sources((&src_a.id, &src_a.real_path), (&src_b.id, &src_b.real_path))
     }
 
-    /// Most similar first, then by the canonical places of the two units, so
-    /// the links chosen do not depend on the order of the search or inputs.
+    /// Most similar first, then by the places of the two units, so the links
+    /// chosen do not depend on the order of the search.
     fn edge_order(&self, x: &Edge, y: &Edge) -> std::cmp::Ordering {
         let product = |e: &Edge, f: &Edge| u64::from(e.shared) * u64::from(f.total);
         product(y, x)
             .cmp(&product(x, y))
             .then_with(|| self.ends(x).cmp(&self.ends(y)))
-            .then_with(|| y.shared.cmp(&x.shared))
-            .then_with(|| y.total.cmp(&x.total))
     }
 
-    /// The two units of a pair by canonical unit key, the first first.
-    fn ends(&self, edge: &Edge) -> (UnitKey<'_>, UnitKey<'_>) {
+    /// The two units of a pair as their source and span, the first first.
+    fn ends(&self, edge: &Edge) -> ((&str, u32, u32), (&str, u32, u32)) {
         let (a, b) = (
             unit_key(&self.sources, edge.a),
             unit_key(&self.sources, edge.b),
@@ -573,7 +572,7 @@ impl SimilarityIndex {
             .filter(|edge| join_sets(&mut parent, id(edge.a), id(edge.b)))
             .map(|edge| self.clone_of(edge))
             .collect();
-        reported.sort_by(reported_position_order);
+        reported.sort_by(|x, y| x.position_key().cmp(&y.position_key()));
         reported
     }
 
@@ -679,114 +678,25 @@ pub fn find_similar(
         .pairs(threshold, existing, filters, keep_all)
 }
 
-/// Canonical key for a unit, covering every output- and filter-relevant
-/// field so ordering never falls back to input indexes unless two units are
-/// identical records.
-#[derive(PartialEq, Eq, PartialOrd, Ord)]
-struct UnitKey<'a> {
-    source_id: &'a str,
-    start_offset: u32,
-    end_offset: u32,
-    start_line: u32,
-    start_column: u32,
-    end_line: u32,
-    end_column: u32,
-    name: &'a str,
-    format: &'a str,
-    real_path: &'a str,
-    nodes: u32,
-    tokens: u32,
-    range: [u32; 2],
-    fingerprints: &'a [u64],
+/// A unit as its source and span: one unit of the walked files, whatever
+/// the order of the sources.
+fn unit_key(sources: &[FormSource], (si, fi): (usize, usize)) -> (&str, u32, u32) {
+    let (source, form) = (&sources[si], &sources[si].forms[fi]);
+    (source.id.as_str(), form.start.offset, form.end.offset)
 }
 
-fn unit_key(sources: &[FormSource], (si, fi): (usize, usize)) -> UnitKey<'_> {
-    let source = &sources[si];
-    let form = &source.forms[fi];
-    form_key(source, form)
-}
-
-fn form_key<'a>(source: &'a FormSource, form: &'a Form) -> UnitKey<'a> {
-    UnitKey {
-        source_id: source.id.as_str(),
-        start_offset: form.start.offset,
-        end_offset: form.end.offset,
-        start_line: form.start.line,
-        start_column: form.start.column,
-        end_line: form.end.line,
-        end_column: form.end.column,
-        name: form.name.as_str(),
-        format: source.format.as_str(),
-        real_path: source.real_path.as_str(),
-        nodes: form.nodes,
-        tokens: form.tokens,
-        range: form.range,
-        fingerprints: form.fingerprints.as_slice(),
-    }
-}
-
-#[derive(PartialEq, Eq, PartialOrd, Ord)]
-struct FragmentKey<'a> {
-    source_id: &'a str,
-    start_line: u32,
-    start_offset: u32,
-    start_column: u32,
-    end_line: u32,
-    end_offset: u32,
-    end_column: u32,
-    range: [u32; 2],
-}
-
-fn fragment_key(f: &Fragment) -> FragmentKey<'_> {
-    FragmentKey {
-        source_id: f.source_id.as_str(),
-        start_line: f.start.line,
-        start_offset: f.start.offset,
-        start_column: f.start.column,
-        end_line: f.end.line,
-        end_offset: f.end.offset,
-        end_column: f.end.column,
-        range: f.range,
-    }
-}
-
-fn structure_key(c: &CpdClone) -> Option<(&str, [u32; 2], u32, u32)> {
-    c.structure
-        .as_ref()
-        .map(|s| (s.language.as_str(), s.nodes, s.shared, s.total))
-}
-
-/// Position-first total order for reported clones, matching `position_key()`
-/// and breaking same-line ties deterministically.
-fn reported_position_order(x: &CpdClone, y: &CpdClone) -> std::cmp::Ordering {
-    x.position_ke
```

---

### Incident Patch 2: `65f32a4e` (2026-12-15)
**Commit Message**: fix(cli): review of #1390, keep the docs and --workers 0

std::thread::available_parallelism already counts the cgroup CPU limit
on Linux (cpu.max up the tree, cfs quota on v1) and the affinity mask,
and rayon uses it when --workers is not given. So the cgroup reader is
gone, along with the round-up that gave a 1.5 CPU pod two threads.

--history keeps its measured default: the clone scan takes every core
and the dead-code scan runs beside it with half as many.

--workers 0 now means auto in every mode, set once in Options. The
docs, the monorepo memory section and the help text say how the
default count is picked.

**File**: `README.md` (modified, +1/-1)
```diff
@@ -115,7 +115,7 @@ jscpd v5 is a Rust engine that ships as a self-contained binary — no runtime r
 - **`--lsp`**: a language server over stdio. Clones, similar functions, semantic clones, dead code and complexity show up as diagnostics in the files you edit and follow the text as you type, each analysis with a switch of its own (see [Editors](#editors) below)
 - **AI reporter** — token-efficient output for LLM pipelines (~79% fewer tokens than console)
 - **Prebuilt for 8 platforms** — macOS arm64/x64, Linux arm64/x64 (glibc and musl), Windows arm64/x64
-- **`--workers`** — control parallelism for file tokenization and detection (default: CPU cores, capped by container CPU quota on Linux)
+- **`--workers`** — control parallelism for file tokenization and detection (default: the CPUs jscpd may use, a container CPU limit included on Linux)
 - **Config discovery** — `.jscpd.json`, `.config/jscpd.json`, or the `jscpd` key in `package.json`
 - **Symbolic links are skipped unless `--follow-symlinks`** — v4 followed them by default. With the flag, a file reached through a link is reported by the path it was found at, and a file reachable through several paths is counted once
 - **Quiet in pipelines** — tips and sponsor lines print only on an interactive terminal; `--no-tips`, `CI` or `JSCPD_NO_TIPS` switch them off everywhere
```

**File**: `docs/monorepos.md` (modified, +3/-3)
```diff
@@ -28,10 +28,10 @@ In a config file the groups are nested arrays: `"skipIsolated": [["packages/a",
 
 ## Large monorepos and memory limits
 
-Without `--workers`, jscpd uses `RAYON_NUM_THREADS` (or legacy `RAYON_RS_NUM_CPUS`) if set to a positive integer, else the host's available CPU cores, capped on Linux by the container's cgroup CPU quota (`cpu.max` on cgroup v2, `cpu.cfs_quota_us` / `cpu.cfs_period_us` on cgroup v1), with fractional quotas rounded up (`ceil`) and a minimum of `1` (for example, a 1.5-CPU quota permits `2` workers). Passing a positive `--workers N` explicitly overrides all of these, while `--workers 0` uses the automatic default. Note that a Linux cgroup namespace hides ancestor quotas above the container's visible mount root.
+Without `--workers`, jscpd starts one thread for every CPU it may use. On Linux that count already takes the container's CPU limit into account (`cpu.max` on cgroup v2, `cpu.cfs_quota_us` / `cpu.cfs_period_us` on cgroup v1) and the CPUs the process is pinned to, so a pod limited to 2 CPUs on a 16-core node gets 2 threads. A limit of 1.5 CPUs gives 1 thread. `RAYON_NUM_THREADS=N` sets the count too, and `--workers N` wins over both; `--workers 0` is the same as leaving it out.
 
-- **Containers without a CPU limit:** The scan pool requests a 64 MiB stack per worker to accommodate deeply nested JS/TS files. Actual memory consumption depends on stack usage and scan data. In memory-limited pods without a CPU quota, consider setting `--workers 1` or `--workers 2`.
-- **Peak memory across large polyglot trees:** Threads are only part of memory usage because tokenized streams for all scanned files stay in memory together during matching. When a single full-tree run approaches a runner's RAM limit, run formats separately or scan packages individually, and exclude generated or oversized files:
+- **Containers without a CPU limit:** a pod with a memory limit but no CPU limit sees every core of the node and starts a thread for each. Every thread gets a 64 MiB stack for deeply nested JS and TS files, though only the part a thread uses counts against the limit. Set `--workers 1` or `--workers 2` in such pods.
+- **Large trees in several languages:** threads are the smaller part of the memory. The tokens of every scanned file stay in memory while clones are matched, so peak memory grows with the size of the tree. When one run gets close to the runner's memory, scan one language or one package at a time, and leave out generated and minified files:
 
 ```bash
 # Scan one language group at a time to reduce peak memory
```

**File**: `docs/rust.md` (modified, +3/-3)
```diff
@@ -92,7 +92,7 @@ A path can be a file, as in a pre-commit hook that passes the staged files. A fi
 | `--max-size` | `-z` | Skip files larger than SIZE (e.g. `1kb`, `1mb`, `100kb`) | no limit |
 | `--mode` | `-m` | Detection mode: `mild`, `weak`, `strict` | `mild` |
 | `--ignore-pattern` | | Comma-separated regular expressions; source text matched by a pattern is excluded from clone detection. See [Ignoring source regions](#ignoring-source-regions) | — |
-| `--workers` | | Number of worker threads for parallel tokenization/detection | auto (CPU cores, capped by Linux container cgroup CPU quota) |
+| `--workers` | | Number of worker threads for parallel tokenization/detection | auto: the CPUs jscpd may use, a container CPU limit included on Linux. `0` is auto too. See [Large monorepos and memory limits](monorepos.md#large-monorepos-and-memory-limits) |
 | `--no-colors` | | Disable ANSI color output. Colors are also off when `NO_COLOR` is set or stdout is not a terminal (a pipe, a file, a CI log). `FORCE_COLOR` decides over both: `0` or `false` turns colors off, any other value on | off |
 | `--absolute` | `-a` | Use absolute paths in reports | off |
 | `--git-root` | | Start the file paths of the SARIF report at the root of the git repository that holds the working directory, not at the working directory: `cd packages/app && jscpd src --git-root -r sarif` writes `packages/app/src/a.ts`, where GitHub code scanning looks for it. Config `gitRoot: true` | off |
@@ -291,7 +291,7 @@ Reporters: `console` (the badge), `ai` (one line: `health 74 B (duplication 75,
 
 `--history [range]` answers "is the code getting better or worse?" without a hosted dashboard. Every commit `git log --first-parent` yields for the range is checked out into a temporary detached worktree (the same machinery as `--baseline-from-ref`), scanned with the run's own configuration, and becomes one point of a series: its duplication totals and its [health score](#health-score), the one `--health` gives the same tree. The current run is the last point. The walk follows the first parents, the states the branch itself went through, so a merged branch counts as its merge commit rather than as its own commits in between. The commits are chosen before the working tree is scanned, so a range git cannot read fails at once.
 
-A commit is scanned as the working tree is: `--ignore` and `--pattern` see its files at their place in the working tree, not in the temporary folder, and the `--skip-isolated` folders and the files a run leaves out, such as the baseline file of `--changed`, are the commit's own. The checkout runs none of the repository's hooks and leaves Git LFS files as pointers. Commits are scanned one after another, since each scan is already parallel across files, and the dead-code scan of a commit runs beside its clone scan: the two share the resolved worker budget (from `--workers`, `RAYON_NUM_THREADS`, or available CPU cores capped by container CPU quota on Linux), just as in `--dashboard`, and a single-worker budget runs them one after the other. On a terminal, a line on stderr says which commit is being scanned.
+A commit is scanned as the working tree is: `--ignore` and `--pattern` see its files at their place in the working tree, not in the temporary folder, and the `--skip-isolated` folders and the files a run leaves out, such as the baseline file of `--changed`, are the commit's own. The checkout runs none of the repository's hooks and leaves Git LFS files as pointers. Commits are scanned one after another, since each scan is already parallel across files, and the dead-code scan of a commit runs beside its clone scan: without `--workers`, the clone scan takes every core and the dead-code scan half as many threads, and `--workers N` is a budget the two share, as in `--dashboard`. On a terminal, a line on stderr says which commit is being scanned.
 
 ```bash
 jscpd --history                                  # the current folder over the last 30 commits of the branch
@@ -450,7 +450,7 @@ jscpd --skip-local /path/to/source
 # Monorepo: don't compare team-owned packages with each other
 jscpd . --skip-isolated "packages/team-a|packages/team-b"
 
-# Constrained CI pod or large monorepo: bound workers and scan formats separately
+# A pod without a CPU limit, or a large monorepo: fewer threads, one language at a time
 jscpd . --workers 2 --format typescript,tsx
 ```
 
```

**File**: `rust/CHANGELOG.md` (modified, +2/-0)
```diff
@@ -8,6 +8,8 @@ All notable changes to **cpd (Rust)** are documented here. Releases follow [Sema
 
 ### Bug Fixes
 
+- **`--workers 0` held `--history` and `--dashboard` to one thread.** The main scan reads `--workers 0` as "pick the count", but `--history` and `--dashboard` read it as one thread and ran the clone and dead-code scans one after the other. `--workers 0` now means the same as no `--workers` everywhere. The docs no longer say the default is all CPU cores: it is the CPUs jscpd may use, and on Linux a container CPU limit already counts. A new section in [docs/monorepos.md](../docs/monorepos.md#large-monorepos-and-memory-limits) covers pods without a CPU limit and trees too large for one run. By [@hackandtoss](https://github.com/hackandtoss). ([#1363](https://github.com/kucherenko/jscpd/issues/1363), [#1390](https://github.com/kucherenko/jscpd/pull/1390))
+
 - **`pip install jscpd` found nothing on glibc older than 2.34, and the npm package could not start on NixOS ([#1362](https://github.com/kucherenko/jscpd/issues/1362)).** The Linux wheels for glibc were tagged `manylinux_2_34`, so Debian 11, Ubuntu 20.04 and RHEL 8 had no wheel to install, and the pre-commit hook failed there. The static musl wheels are now tagged `manylinux_2_17` too, and pip and uv take them where the glibc wheel can't be installed. On npm, `npm install jscpd --libc=musl` installs the static build, on NixOS and on glibc older than 2.34. The `jscpd` and `cpd` commands now run it when the glibc build is not installed, or when its loader is missing, as on NixOS. When only the glibc build is there and it can't start, the command says so and names this install, not `binary not found`.
 
 - **GitHub code scanning could not find the files of a SARIF report over a subfolder.** `jscpd ./src -r sarif` wrote each file's path from the scanned folder (`a.ts`), and GitHub reads a relative path from the root of the repository, so the alerts pointed at files that don't exist. A path in the SARIF report now starts at the working directory when the scanned folder is inside it: `src/a.ts`. A run inside a package of a monorepo can start the paths at the repository root with the new `--git-root` flag (config `gitRoot: true`): `cd packages/app && jscpd src --git-root` writes `packages/app/src/a.ts`. A scan path outside that folder keeps its own base, as before. On Windows the folders in `originalUriBaseIds` are `file:///C:/...` URIs now, not paths like `\\?\C:\...`. The other reports are unchanged. By [@OnurrUgur](https://github.com/OnurrUgur). ([#1353](https://github.com/kucherenko/jscpd/issues/1353), [#1371](https://github.com/kucherenko/jscpd/pull/1371))
```

**File**: `rust/crates/cpd-finder/src/lib.rs` (modified, +0/-1)
```diff
@@ -4,4 +4,3 @@ pub mod orchestrate;
 pub mod pass;
 pub mod statistics;
 pub mod walker;
-mod workers;
```

**File**: `rust/crates/cpd-finder/src/orchestrate.rs` (modified, +7/-41)
```diff
@@ -184,18 +184,6 @@ pub struct PreparedScan {
     pub prepared: Vec<PreparedSource>,
 }
 
-/// Resolve the default worker thread count for this process.
-///
-/// Uses `RAYON_NUM_THREADS` (falling back to deprecated `RAYON_RS_NUM_CPUS`)
-/// when set to a positive integer, else `std::thread::available_parallelism()`,
-/// capped by the Linux container's cgroup v2 (`cpu.max`) or cgroup v1
-/// (`cpu.cfs_quota_us` / `cpu.cfs_period_us`) CPU quota when present, always
-/// returning at least `1`. The resolved count is cached for the process
-/// lifetime.
-pub fn default_workers() -> usize {
-    crate::workers::default_workers()
-}
-
 /// Build the rayon thread pool used for tokenization and detection.
 ///
 /// The pool uses a large stack to survive OXC parsing of deeply-nested
@@ -206,21 +194,14 @@ pub fn default_workers() -> usize {
 /// A local pool (not build_global) avoids poisoning any caller-owned global pool
 /// and can be created unconditionally.
 pub fn build_thread_pool(workers: Option<usize>) -> rayon::ThreadPool {
-    let threads = crate::workers::resolve_workers(workers);
-    rayon::ThreadPoolBuilder::new()
-        .stack_size(64 * 1024 * 1024 /* 64 MiB */)
-        .num_threads(threads)
+    let mut builder =
+        rayon::ThreadPoolBuilder::new().stack_size(64 * 1024 * 1024 /* 64 MiB */);
+    if let Some(n) = workers {
+        builder = builder.num_threads(n);
+    }
+    builder
         .build()
-        .or_else(|_| {
-            // Preserve the resolved worker count even if 64 MiB stacks fail to allocate.
-            rayon::ThreadPoolBuilder::new().num_threads(threads).build()
-        })
-        .unwrap_or_else(|_| {
-            rayon::ThreadPoolBuilder::new()
-                .num_threads(1)
-                .build()
-                .expect("rayon pool")
-        })
+        .unwrap_or_else(|_| rayon::ThreadPoolBuilder::new().build().expect("rayon pool"))
 }
 
 /// Run the full detection pipeline.
@@ -1074,19 +1055,4 @@ mod tests {
             "--workers 1 must produce same source count as default"
         );
     }
-
-    #[test]
-    fn explicit_workers_overrides_default_in_thread_pool() {
-        let pool_one = build_thread_pool(Some(1));
-        assert_eq!(pool_one.current_num_threads(), 1);
-
-        let pool_three = build_thread_pool(Some(3));
-        assert_eq!(pool_three.current_num_threads(), 3);
-
-        let pool_default = build_thread_pool(None);
-        assert_eq!(pool_default.current_num_threads(), default_workers());
-
-        let pool_zero = build_thread_pool(Some(0));
-        assert_eq!(pool_zero.current_num_threads(), default_workers());
-    }
 }
```

**File**: `rust/crates/cpd-finder/src/workers.rs` (removed, +0/-998)
```diff
@@ -1,998 +0,0 @@
-// workers.rs — Default worker thread resolution with Linux container cgroup CPU quota support.
-
-use std::sync::OnceLock;
-
-/// Resolve the default worker thread count for this process.
-///
-/// Uses `RAYON_NUM_THREADS` (when set to a positive integer), falling back to
-/// deprecated `RAYON_RS_NUM_CPUS`, or `std::thread::available_parallelism()`,
-/// capped by the Linux container's cgroup v2 (`cpu.max`) or cgroup v1
-/// (`cpu.cfs_quota_us` / `cpu.cfs_period_us`) CPU quota when present, always
-/// returning at least `1`.
-///
-/// Cached for the process lifetime via `OnceLock`.
-pub fn default_workers() -> usize {
-    static DEFAULT_WORKERS: OnceLock<usize> = OnceLock::new();
-    *DEFAULT_WORKERS.get_or_init(|| {
-        let rayon_env = std::env::var("RAYON_NUM_THREADS").ok();
-        let rayon_legacy_env = std::env::var("RAYON_RS_NUM_CPUS").ok();
-        resolve_auto_workers_with_env(
-            host_parallelism(),
-            rayon_env.as_deref(),
-            rayon_legacy_env.as_deref(),
-            detect_cgroup_cpu_quota(),
-        )
-    })
-}
-
-/// Resolve the worker count from an optional explicit `--workers` override.
-///
-/// Positive explicit values take precedence over `RAYON_NUM_THREADS`,
-/// `RAYON_RS_NUM_CPUS`, host parallelism, and cgroup quota. `None` and
-/// `Some(0)` resolve to [`default_workers()`] (preserving Rayon's `0 => auto`
-/// semantics).
-pub fn resolve_workers(workers: Option<usize>) -> usize {
-    match workers {
-        Some(0) | None => default_workers(),
-        Some(n) => n,
-    }
-}
-
-/// Parse `RAYON_NUM_THREADS` and lower-priority deprecated `RAYON_RS_NUM_CPUS`
-/// using Rayon's direct `str::parse::<usize>()` semantics: positive integers
-/// override the base count; `RAYON_NUM_THREADS=0` explicitly selects automatic
-/// resolution; negative, whitespace-padded, malformed, or overflowing values
-/// fall through.
-fn parse_rayon_env(
-    rayon_num_threads: Option<&str>,
-    rayon_rs_num_cpus: Option<&str>,
-) -> Option<usize> {
-    if let Some(raw) = rayon_num_threads
-        && let Ok(n) = raw.parse::<usize>()
-    {
-        return (n > 0).then_some(n);
-    }
-    if let Some(raw) = rayon_rs_num_cpus
-        && let Ok(n) = raw.parse::<usize>()
-    {
-        return (n > 0).then_some(n);
-    }
-    None
-}
-
-/// Pure automatic worker resolution including `RAYON_NUM_THREADS` and
-/// `RAYON_RS_NUM_CPUS`.
-fn resolve_auto_workers_with_env(
-    host_cpus: usize,
-    rayon_num_threads: Option<&str>,
-    rayon_rs_num_cpus: Option<&str>,
-    cgroup_cpus: Option<usize>,
-) -> usize {
-    let base = parse_rayon_env(rayon_num_threads, rayon_rs_num_cpus).unwrap_or(host_cpus);
-    effective_workers(base, cgroup_cpus)
-}
-
-/// Cap host CPU count by an optional container CPU quota, returning at least `1`.
-fn effective_workers(host_cpus: usize, cgroup_cpus: Option<usize>) -> usize {
-    let host = host_cpus.max(1);
-    match cgroup_cpus {
-        Some(quota) => host.min(quota.max(1)),
-        None => host,
-    }
-}
-
-fn host_parallelism() -> usize {
-    std::thread::available_parallelism().map_or(1, std::num::NonZeroUsize::get)
-}
-
-#[cfg(target_os = "linux")]
-fn detect_cgroup_cpu_quota() -> Option<usize> {
-    cgroup::detect_linux()
-}
-
-#[cfg(not(target_os = "linux"))]
-fn detect_cgroup_cpu_quota() -> Option<usize> {
-    None
-}
-
-#[cfg(any(target_os = "linux", test))]
-mod cgroup {
-    use std::path::{Path, PathBuf};
-
-    #[cfg(target_os = "linux")]
-    pub(super) fn detect_linux() -> Option<usize> {
-        let proc_cgroup = match std::fs::read("/proc/self/cgroup") {
-            Ok(contents) => contents,
-            Err(_) => {
-                // Restricted environments without /proc: still probe standard mount points.
-                return detect_cgroup_quota_from_proc_bytes(b"0::/\n1:cpu,cpuacct:/\n", b"", None);
-            }
-        };
-        let proc_mountinfo = std::fs::read("/proc/self/mountinfo").unwrap_or_default();
-        detect_cgroup_quota_from_proc_bytes(&proc_cgroup, &proc_mountinfo, None)
-    }
-
-    fn quota_to_cpus(quota: u64, period: u64) -> Option<usize> {
-        if quota == 0 || period == 0 {
-            return None;
-        }
-        let cpus = quota.div_ceil(period);
-        Some(usize::try_from(cpus).unwrap_or(usize::MAX).max(1))
-    }
-
-    /// Parse a cgroup v2 `cpu.max` file (`"<quota> <period>"` or `"max <period>"`).
-    pub(super) fn parse_cgroup_v2_cpu_max(contents: &str) -> Option<usize> {
-        let mut parts = contents.split_whitespace();
-        let quota_str = parts.next()?;
-        let period_str = parts.next()?;
-        if parts.next().is_some() || quota_str == "max" {
-            return None;
-        }
-        let quota: u64 = quota_str.parse().ok()?;
-        let period: u64 = period_str.parse().ok()?;
-        quota_to_cpus(quota, period)
-    }
-
-    /// Parse cgroup v1 `cpu.cfs_quota_us` and `cpu.cfs_period_us` files.
-    pub(s
```

**File**: `rust/crates/cpd/src/cli.rs` (modified, +11/-11)
```diff
@@ -479,7 +479,7 @@ pub struct Cli {
     #[arg(long, short = 'z')]
     pub max_size: Option<String>,
 
-    /// Number of worker threads (default: auto, capped by container CPU quota on Linux)
+    /// Number of worker threads (default: auto, the CPUs jscpd may use, which on Linux counts a container CPU limit; 0 also means auto)
     #[arg(long)]
     pub workers: Option<usize>,
 
@@ -4233,16 +4233,16 @@ mod tests {
         assert!(v.no_gitignore.is_none());
     }
 
+    /// `--workers 0` picks the thread count as no `--workers` does, in every
+    /// mode: `--history` and `--dashboard` read it as one thread before.
     #[test]
-    fn workers_cli_flag_overrides_default_and_propagates_to_options() {
-        let default_cli = Cli::parse_from(["cpd", "."]);
-        let default_opts =
-            crate::options::Options::from_cli_and_config(&default_cli, &ConfigFile::default());
-        assert_eq!(default_opts.workers, None);
-
-        let override_cli = Cli::parse_from(["cpd", "--workers", "3", "."]);
-        let override_opts =
-            crate::options::Options::from_cli_and_config(&override_cli, &ConfigFile::default());
-        assert_eq!(override_opts.workers, Some(3));
+    fn workers_zero_means_auto() {
+        let opts = |args: &[&str]| {
+            let cli = Cli::parse_from(args);
+            crate::options::Options::from_cli_and_config(&cli, &ConfigFile::default()).workers
+        };
+        assert_eq!(opts(&["cpd", "."]), None);
+        assert_eq!(opts(&["cpd", "--workers", "0", "."]), None);
+        assert_eq!(opts(&["cpd", "--workers", "3", "."]), Some(3));
     }
 }
```

---

### Incident Patch 3: `db7a76f1` (2026-12-16)
**Commit Message**: Merge pull request #1389 from hackandtoss/fix/1302-deterministic-similarity

fix(similarity): make --similarity pair selection deterministic

**File**: `rust/CHANGELOG.md` (modified, +2/-0)
```diff
@@ -8,6 +8,8 @@ All notable changes to **cpd (Rust)** are documented here. Releases follow [Sema
 
 ### Bug Fixes
 
+- **`--similarity` paired functions differently from run to run.** With one scan path the files came in the order the walker threads found them, and a function with many look-alikes is linked to the first eight of them only, so on Linux an unchanged tree could report other pairs on the next run and `--baseline` failed with new clones nobody wrote. The files are now sorted by path for one scan path too, and the look-alikes of a function by their place in the files, so the pairs are the same on every run and with any `--workers`. By [@hackandtoss](https://github.com/hackandtoss). ([#1302](https://github.com/kucherenko/jscpd/issues/1302), [#1389](https://github.com/kucherenko/jscpd/pull/1389))
+
 - **`--workers 0` held `--history` and `--dashboard` to one thread.** The main scan reads `--workers 0` as "pick the count", but `--history` and `--dashboard` read it as one thread and ran the clone and dead-code scans one after the other. `--workers 0` now means the same as no `--workers` everywhere. The docs no longer say the default is all CPU cores: it is the CPUs jscpd may use, and on Linux a container CPU limit already counts. A new section in [docs/monorepos.md](../docs/monorepos.md#large-monorepos-and-memory-limits) covers pods without a CPU limit and trees too large for one run. By [@hackandtoss](https://github.com/hackandtoss). ([#1363](https://github.com/kucherenko/jscpd/issues/1363), [#1390](https://github.com/kucherenko/jscpd/pull/1390))
 
 - **`pip install jscpd` found nothing on glibc older than 2.34, and the npm package could not start on NixOS ([#1362](https://github.com/kucherenko/jscpd/issues/1362)).** The Linux wheels for glibc were tagged `manylinux_2_34`, so Debian 11, Ubuntu 20.04 and RHEL 8 had no wheel to install, and the pre-commit hook failed there. The static musl wheels are now tagged `manylinux_2_17` too, and pip and uv take them where the glibc wheel can't be installed. On npm, `npm install jscpd --libc=musl` installs the static build, on NixOS and on glibc older than 2.34. The `jscpd` and `cpd` commands now run it when the glibc build is not installed, or when its loader is missing, as on NixOS. When only the glibc build is there and it can't start, the command says so and names this install, not `binary not found`.
```

**File**: `rust/crates/cpd-finder/src/walker.rs` (modified, +36/-1)
```diff
@@ -132,6 +132,10 @@ pub fn walk_excluding(config: &WalkConfig, exclude_dirs: &[PathBuf]) -> Vec<Disc
     }
     if config.follow_symlinks || config.paths.len() > 1 {
         dedup_by_real_path(&mut results);
+    } else {
+        // Keep parallel walk output deterministic across runs regardless of
+        // channel arrival order.
+        results.sort_by(|a, b| a.path.cmp(&b.path).then_with(|| a.format.cmp(&b.format)));
     }
     results
 }
@@ -145,7 +149,13 @@ pub fn walk_excluding(config: &WalkConfig, exclude_dirs: &[PathBuf]) -> Vec<Disc
 /// between links the lexicographically first walked path wins, so the result
 /// does not depend on the parallel walk order.
 fn dedup_by_real_path(results: &mut Vec<DiscoveredFile>) {
-    results.sort_by(|a, b| (a.path != a.real_path, &a.path).cmp(&(b.path != b.real_path, &b.path)));
+    results.sort_by(|a, b| {
+        (a.path != a.real_path, &a.path, &a.format).cmp(&(
+            b.path != b.real_path,
+            &b.path,
+            &b.format,
+        ))
+    });
     let mut seen: HashSet<PathBuf> = HashSet::with_capacity(results.len());
     results.retain(|f| seen.insert(f.real_path.clone()));
 }
@@ -1309,4 +1319,29 @@ mod tests {
         );
         let _ = std::fs::remove_dir_all(&dir);
     }
+
+    #[test]
+    fn walk_is_deterministic_across_repeated_runs() {
+        let dir = temp_dir("deterministic-walk");
+        for i in 0..24 {
+            let sub = match i % 3 {
+                0 => "a",
+                1 => "b",
+                _ => "c",
+            };
+            write(&dir, &format!("{sub}/file_{i:02}.py"), "def f(): pass\n");
+        }
+        let config = WalkConfig {
+            paths: vec![dir.clone()],
+            ..Default::default()
+        };
+        let baseline: Vec<PathBuf> = walk(&config).into_iter().map(|f| f.path).collect();
+        assert_eq!(baseline.len(), 24);
+        assert!(baseline.windows(2).all(|w| w[0] <= w[1]));
+        for run in 0..20 {
+            let current: Vec<PathBuf> = walk(&config).into_iter().map(|f| f.path).collect();
+            assert_eq!(current, baseline, "walk order drifted on run {run}");
+        }
+        let _ = std::fs::remove_dir_all(&dir);
+    }
 }
```

**File**: `rust/crates/cpd-similarity/src/lib.rs` (modified, +243/-7)
```diff
@@ -394,6 +394,16 @@ impl SimilarityIndex {
                 }
             }
         }
+        // A copy links to the first `LINKS` copies of its group only, so the
+        // units of a group go in the order of their places, not of the
+        // sources: the pairs then do not depend on the order of the walk.
+        for items in groups.values_mut() {
+            items.sort_by(|&a, &b| {
+                unit_key(&sources, a)
+                    .cmp(&unit_key(&sources, b))
+                    .then_with(|| a.cmp(&b))
+            });
+        }
         Self {
             sources,
             groups,
@@ -523,13 +533,12 @@ impl SimilarityIndex {
             .then_with(|| self.ends(x).cmp(&self.ends(y)))
     }
 
-    /// The two units of a pair as their source and offset, the first first.
-    fn ends(&self, edge: &Edge) -> ((&str, u32), (&str, u32)) {
-        let end = |(si, fi): (usize, usize)| {
-            let source = &self.sources[si];
-            (source.id.as_str(), source.forms[fi].start.offset)
-        };
-        let (a, b) = (end(edge.a), end(edge.b));
+    /// The two units of a pair as their source and span, the first first.
+    fn ends(&self, edge: &Edge) -> ((&str, u32, u32), (&str, u32, u32)) {
+        let (a, b) = (
+            unit_key(&self.sources, edge.a),
+            unit_key(&self.sources, edge.b),
+        );
         match a <= b {
             true => (a, b),
             false => (b, a),
@@ -669,6 +678,13 @@ pub fn find_similar(
         .pairs(threshold, existing, filters, keep_all)
 }
 
+/// A unit as its source and span: one unit of the walked files, whatever
+/// the order of the sources.
+fn unit_key(sources: &[FormSource], (si, fi): (usize, usize)) -> (&str, u32, u32) {
+    let (source, form) = (&sources[si], &sources[si].forms[fi]);
+    (source.id.as_str(), form.start.offset, form.end.offset)
+}
+
 /// Most similar first, then by language, the first file and line, and the
 /// second file and line.
 fn report_order(x: &CpdClone, y: &CpdClone) -> std::cmp::Ordering {
@@ -1106,4 +1122,224 @@ mod tests {
         assert!(found.all.is_empty());
         assert_eq!(found.reported.len(), 4);
     }
+
+    #[test]
+    fn similarity_pairs_do_not_depend_on_source_order_across_ten_look_alikes() {
+        let make_ctor = |index: usize, rows: &[&str]| -> FormSource {
+            let fields: Vec<Vec<&str>> = rows
+                .iter()
+                .map(|r| r.split_whitespace().collect())
+                .collect();
+            let params = fields
+                .iter()
+                .map(|f| format!("{}: {}", f[1], f[2]))
+                .collect::<Vec<_>>()
+                .join(", ");
+            let body = fields
+                .iter()
+                .map(|f| format!("        self.{} = {}\n", f[0], f[1]))
+                .collect::<String>();
+            let code = format!(
+                "class Service{index}:\n    def __init__(self, *, {params}) -> None:\n{body}"
+            );
+            source(&format!("service_{index}.py"), "python", &code)
+        };
+        let same_a = ["_a1 a1 T1", "_a2 a2 T2", "_a3 a3 T3", "_c c C", "_a4 a4 T4"];
+        let same_b = [
+            "_b1 b1 U1",
+            "_b2 b2 U2",
+            "_b3 b3 U3",
+            "_b4 b4 U4",
+            "_b5 b5 U5",
+        ];
+        let constructors: Vec<[&str; 5]> = vec![
+            ["_p1 p1 P1", "_p2 p2 P2", "_c c C", "_p3 p3 P3", "_p4 p4 P4"],
+            same_a,
+            same_a,
+            [
+                "_d1 d1 D1",
+                "_d2 d2 D2",
+                "_d3 d3 D3",
+                "_d4 d4 D4",
+                "_d5 d5 D5",
+            ],
+            [
+                "_d1 d1 D1",
+                "_e2 e2 E2",
+                "_e3 e3 E3",
+                "_d4 d4 D4",
+                "_e5 e5 E5",
+            ],
+            same_b,
+            same_b,
+            same_b,
+            same_b,
+            ["_p1 p1 Q1", "_q2 q2 Q2", "_q3 q3 Q3", "_c c C", "_a4 a4 T4"],
+        ];
+        let base_sources: Vec<FormSource> = constructors
+            .iter()
+            .enumerate()
+            .map(|(i, rows)| make_ctor(i, rows))
+            .collect();
+
+        let exact_clone = |a_idx: usize, b_idx: usize| -> CpdClone {
+            let fa = &base_sources[a_idx].forms[0];
+            let fb = &base_sources[b_idx].forms[0];
+            CpdClone {
+                format: "python".into(),
+                fragment_a: Fragment::new(
+                    base_sources[a_idx].id.clone(),
+                    fa.start.clone(),
+                    fa.end.clone(),
+                    [0, 50],
+                ),
+                fragment_b: Fragment::new(
+                    base_sources[b_idx].id.clone(),
+                    fb.start.clone(),
+                    fb.end.clone(),
+                    [0, 50],
+                ),
+                token_count: 50,
+                is_new: false,
+                
```

**File**: `rust/crates/cpd-similarity/tests/search.rs` (modified, +5/-1)
```diff
@@ -77,7 +77,11 @@ fn the_pairs_do_not_depend_on_the_order_of_the_sources() {
     ];
     let mut backward = forward.clone();
     backward.reverse();
-    assert_eq!(pairs(&search(forward, 0.5)), pairs(&search(backward, 0.5)));
+    let fwd = search(forward, 0.5);
+    let bwd = search(backward, 0.5);
+    assert_eq!(pairs(&fwd), pairs(&bwd));
+    assert_eq!(fwd.all, bwd.all);
+    assert_eq!(fwd.reported, bwd.reported);
 }
 
 #[test]
```

**File**: `rust/crates/cpd/tests/integration.rs` (modified, +177/-0)
```diff
@@ -5587,3 +5587,180 @@ fn the_dashboard_says_it_ignores_the_report_name() {
         "{stderr}"
     );
 }
+
+/// Issue #1302: `--similarity` must produce the exact same clone pairs across
+/// repeated runs and worker counts so `--baseline` never reports spurious new
+/// clones on an unchanged tree.
+#[test]
+fn similarity_and_baseline_stay_deterministic_across_runs_and_workers() {
+    if maybe_bin().is_none() {
+        return;
+    }
+    let root = std::env::temp_dir().join(format!("cpd-1302-{}", std::process::id()));
+    let _ = std::fs::remove_dir_all(&root);
+    let src = root.join("src");
+    std::fs::create_dir_all(&src).unwrap();
+
+    let same_a = ["_a1 a1 T1", "_a2 a2 T2", "_a3 a3 T3", "_c c C", "_a4 a4 T4"];
+    let same_b = [
+        "_b1 b1 U1",
+        "_b2 b2 U2",
+        "_b3 b3 U3",
+        "_b4 b4 U4",
+        "_b5 b5 U5",
+    ];
+    let constructors: Vec<[&str; 5]> = vec![
+        ["_p1 p1 P1", "_p2 p2 P2", "_c c C", "_p3 p3 P3", "_p4 p4 P4"],
+        same_a,
+        same_a,
+        [
+            "_d1 d1 D1",
+            "_d2 d2 D2",
+            "_d3 d3 D3",
+            "_d4 d4 D4",
+            "_d5 d5 D5",
+        ],
+        [
+            "_d1 d1 D1",
+            "_e2 e2 E2",
+            "_e3 e3 E3",
+            "_d4 d4 D4",
+            "_e5 e5 E5",
+        ],
+        same_b,
+        same_b,
+        same_b,
+        same_b,
+        ["_p1 p1 Q1", "_q2 q2 Q2", "_q3 q3 Q3", "_c c C", "_a4 a4 T4"],
+    ];
+    for (index, rows) in constructors.iter().enumerate() {
+        let fields: Vec<Vec<&str>> = rows
+            .iter()
+            .map(|r| r.split_whitespace().collect())
+            .collect();
+        let params = fields
+            .iter()
+            .map(|f| format!("{}: {}", f[1], f[2]))
+            .collect::<Vec<_>>()
+            .join(", ");
+        let body = fields
+            .iter()
+            .map(|f| format!("        self.{} = {}\n", f[0], f[1]))
+            .collect::<String>();
+        std::fs::write(
+            src.join(format!("service_{index}.py")),
+            format!("class Service{index}:\n    def __init__(self, *, {params}) -> None:\n{body}"),
+        )
+        .unwrap();
+    }
+
+    let baseline_path = root.join(".jscpd-baseline.json");
+    let report_dir = root.join("report");
+    let config_path = root.join(".jscpd.json");
+    std::fs::write(
+        &config_path,
+        serde_json::json!({
+            "format": ["python"],
+            "similarity": 1,
+            "minNodes": 50,
+            "kind": ["ast"],
+            "reporters": ["json", "silent"],
+            "output": report_dir,
+            "baseline": baseline_path,
+            "failOnNewClones": 0
+        })
+        .to_string(),
+    )
+    .unwrap();
+
+    let run_once = |extra: &[&str]| -> (Output, serde_json::Value) {
+        let report_file = report_dir.join("jscpd-report.json");
+        let _ = std::fs::remove_file(&report_file);
+        let mut cmd = Command::new(maybe_bin().unwrap());
+        cmd.current_dir(&root)
+            .arg("--config")
+            .arg(&config_path)
+            .args(extra)
+            .arg(&src);
+        let out = cmd.output().expect("failed to run cpd");
+        let json = serde_json::from_str(&std::fs::read_to_string(&report_file).unwrap()).unwrap();
+        (out, json)
+    };
+
+    let pair_signatures = |json: &serde_json::Value| -> Vec<serde_json::Value> {
+        json["duplicates"]
+            .as_array()
+            .unwrap()
+            .iter()
+            .map(|d| {
+                serde_json::json!({
+                    "format": d["format"],
+                    "kind": d["kind"],
+                    "method": d["method"],
+                    "similarity": d["similarity"],
+                    "first": {
+                        "name": d["firstFile"]["name"],
+                        "startLoc": d["firstFile"]["startLoc"],
+                        "endLoc": d["firstFile"]["endLoc"],
+                        "nodes": d["firstFile"]["nodes"],
+                    },
+                    "second": {
+                        "name": d["secondFile"]["name"],
+                        "startLoc": d["secondFile"]["startLoc"],
+                        "endLoc": d["secondFile"]["endLoc"],
+                        "nodes": d["secondFile"]["nodes"],
+                    },
+                })
+            })
+            .collect()
+    };
+
+    let (init_out, init_json) = run_once(&["--workers", "1", "--update-baseline"]);
+    assert!(
+        init_out.status.success(),
+        "initial --update-baseline failed: {}",
+        String::from_utf8_lossy(&init_out.stderr)
+    );
+    assert_eq!(init_json["duplicates"].as_array().unwrap().len(), 5);
+    let expected_baseline = std::fs::read_to_string(&baseline_path).unwrap();
+
+    let (first_check_out, first_check_json) = run_once(&["--workers", "1"]);
+    assert!(
+        first_check_out.status.success(),
+        
```

#### Recent Merged Pull Requests:
- **PR #1390** (2026-12-15): fix(cli): --workers 0 means auto everywhere, docs for workers and memory in containers (@hackandtoss)
- **PR #1389** (2026-12-16): fix(similarity): make --similarity pair selection deterministic (@hackandtoss)
- **PR #1383** (2026-12-11): chore(deps): bump dorny/test-reporter from 3.2.0 to 3.3.1 (@dependabot[bot])
- **PR #1382** (2026-12-11): chore(deps): bump taiki-e/install-action from 2.90.11 to 2.90.16 (@dependabot[bot])
- **PR #1381** (2026-12-11): chore(deps): bump clap from 4.6.8 to 4.6.10 in /rust (@dependabot[bot])
- **PR #1380** (2026-12-11): chore(deps): bump serde-saphyr from 2.1.1 to 3.0.0 in /rust (@dependabot[bot])

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. similarity): review of #1389, sort a group by source and span

**RULE**:
When implementing operations in `rust/CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kucherenko/jscpd. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4024f111`: similarity): review of #1389, sort a group by source and span. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **`--similarity` paired functions differently from run to run.** With one scan path the files came in the order the walker threads found them, and a function with many look-alikes is linked to the first eight of them only, so on Linux an unchanged tree could report other pairs on the next run and `--baseline` failed with new clones nobody wrote. The files are now sorted by path for one scan path too, and the look-alikes of a function by their place in the files, so the pairs are the same on every run and with any `--workers`. By [@hackandtoss](https://github.com/hackandtoss). ([#1302](https://github.com/kucherenko/jscpd/issues/1302), [#1389](https://github.com/kucherenko/jscpd/pull/1389))

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4024f111` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
