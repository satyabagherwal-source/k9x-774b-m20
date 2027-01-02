# Domain I — Content & Information Intelligence: Content & Information Intelligence: mufeedvh-code2prompt-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mufeedvh-code2prompt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T03:50:36.703Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mufeedvh-code2prompt-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mufeedvh-code2prompt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T03:50:36.703Z`  
> **Learning ID**: `LEARN-EVO-mufeedvh-code2prompt-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mufeedvh-code2prompt-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mufeedvh-code2prompt-learnings.md`  
> **Source**: github ([https://github.com/mufeedvh/code2prompt](https://github.com/mufeedvh/code2prompt))  
> **Source Version**: `3e3c9dab`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T03:49:39.219Z  
> **Learning ID**: `learn-github-mufeedvh-code2prompt`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): mufeedvh/code2prompt

> **Canonical Artifact**: `07_PROJECT_LEARNING/mufeedvh-code2prompt-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/mufeedvh/code2prompt](https://github.com/mufeedvh/code2prompt))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-02T03:49:39.213Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mufeedvh/code2prompt`
- **Description**: A CLI tool to convert your codebase into a single LLM prompt with source tree, prompt templating, and token counting.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 7804 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/code2prompt-core/src/analysis.rs`
```
//! Analysis Engine for Codebase Statistics
//!
//! This module computes TOPOLOGY and STRUCTURE.
//! It knows nothing about ASCII art, colors, or how to draw a tree.
//!
//! Inspired by dust and JackYoustra's implementation

use crate::path::FileEntry;
use serde::{Deserialize, Serialize};
use std::cmp::{Ordering, Reverse};
use std::collections::{BTreeMap, BinaryHeap, HashMap};
use std::path::Path;

// ============================================================================
// Public Data Models
// ============================================================================

/// Represents a topological entry in the statistics tree.
///
/// CLEAN ARCHITECTURE: This struct contains NO visual artifacts (like "│ │").
/// It only describes the node's properties and its position in the hierarchy.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TokenMapEntry {
    pub path: String,
    pub name: String,
    pub tokens: usize,
    pub percentage: f64,

    // Topological Metadata
    pub depth: usize,
    /// Is this node the last child of its parent? (Crucial for drawing logic)
    pub is_last_child: bool,
    /// Does this node have visible children in the filtered set?
    pub has_children: bool,

    pub metadata: EntryMetadata,
}

#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
pub struct EntryMetadata {
    pub is_dir: bool,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ExtensionStat {
    pub extension: String,
    pub file_count: usize,
    pub tokens: usize,
    pub percentage: f64,
}

#[derive(Debug, Clone)]
pub struct TokenMapOptions {
    pub max_lines: usize,
    pub min_percent: f64,
}

impl Default for TokenMapOptions {
    fn default() -> Self {
        Self {
            max_lines: 20,
            min_percent: 0.1,
        }
    }
}

// ============================================================================
// CodebaseAnalysis Facade
// ============================================================================

pub struct CodebaseAnalysis<'a> {
    files: &'a [FileEntry],
    total_tokens: usize,
}

impl<'a> CodebaseAnalysis<'a> {
    /// Creates a new analysis over `files` using `total_tokens` as the percentage denominator.
    ///
    /// # Panics
    ///
    /// Panics if `total_tokens` is `0` while any entry in `files` has a non-zero `token_count`.
    pub fn new(files: &'a [FileEntry], total_tokens: usize) -> Self {
        let has_nonzero_tokens = files.iter().any(|f| f.token_count > 0);
        assert!(
            total_tokens > 0 || !has_nonzero_tokens,
            "total_tokens cannot be 0 when files contain non-zero tokens"
        );
        Self {
            files,
            total_tokens,
        }
    }

    /// Generates a flat list of entries representing the filtered tree.
    /// Uses the dust-inspired algorithm to show the most significant entries.
    pub fn token_map(&self, options: TokenMapOptions) -> Vec<TokenMapEntry> {
        // 1. Find common path prefix to strip (for absolute paths)
        let common_prefix = find_common_path_prefix(self.files);

        // 2. Build the tree structure
        let mut root = TreeNode::new(String::new());
        root.tokens = self.total_tokens;

        // Insert all files into the tree
        for file in self.files {
            let path = Path::new(&file.path);

            // Strip common prefix if present
            let path_to_use = if let Some(prefix) = &common_prefix {
                path.strip_prefix(prefix).unwrap_or(path)
            } else {
                path
            };

            let components: Vec<&str> = path_to_use
                .components()
                .filter_map(|c| c.as_os_str().to_str())
                .filter(|c| *c != "/" && !c.is_empty()) // Skip root slash and empty components
                .collect();

            if !components.is_empty() {
                insert_path(
                    &mut root,
                    &components,
                    file.token_count,
                    String::new(),
                    EntryMetadata {
                        is_dir: file.metadata.is_dir,
                    },
                );
            }
        }

        // 2. Select nodes to display using priority queue (dust algorithm)
        let allowed_nodes = select_nodes_to_display(&root, self.total_tokens, &options);

        // 3. Flatten the tree to entries, respecting the selection
        let mut entries = Vec::new();
        rebuild_filtered_tree(
            &root,
            String::new(),
            &allowed_nodes,
            &mut entries,
            0,
            self.total_tokens,
            true,
        );

        // 4. Calculate tokens for files actually displayed (avoid double-counting dirs)
        let displayed_file_tokens: usize = entries
            .iter()
            .filter(|e| !e.metadata.is_dir)
            .map(|e| e.tokens)
            .sum();

        // 5. Calculate total file tokens in the tree (not directory sums)
        let total_file_tokens = calculate_file_tokens(&root);

        // 6. Add "Other files" aggregation if we filtered things out
        let hidden_tokens = total_file_tokens.saturating_sub(displayed_file_tokens);
        if hidden_tokens > 0 {
            // Mark the previous last item as not last anymore
            if let Some(last) = entries.last_mut()
                && last.depth == 0
            {
                last.is_last_child = false;
            }

            entries.push(TokenMapEntry {
                path: "(other files)".to_string(),
                name: "(other files)".to_string(),
                tokens: hidden_tokens,
                // hidden_tokens > 0 guarantees total_tokens > 0 via CodebaseAnalysis::new
                percentage: (hidden_tokens as f64 / self.total_tokens as f64) * 100.0,
                depth: 0,
                is_last_child: true,
                has_children: false,
                metadata: EntryMetadata { is_dir: false },
            });
        }

        entries
    }

    /// Aggregate tokens by file extension
    pub fn by_extension(&self) -> Vec<ExtensionStat> {
        let mut stats: HashMap<String, (usize, usize)> = HashMap::new();

        for file in self.files {
            if file.metadata.is_dir {
                continue;
            }

            let ext = Path::new(&file.path)
                .extension()
                .and_then(|s| s.to_str())
                .unwrap_or("(no extension)")
                .to_string();

            let entry = stats.entry(ext).or_insert((0, 0));
            entry.0 += 1; // file count
            entry.1 += file.token_count; // tokens
        }

        let mut result: Vec<ExtensionStat> = stats
            .into_iter()
            .map(|(ext, (count, tokens))| ExtensionStat {
                extension: ext,
                file_count: count,
                tokens,
                percentage: token_percentage(tokens, self.total_tokens),
            })
            .collect();

        result.sort_by_key(|b| Reverse(b.tokens));
        result
    }

    /// Get raw file entries
    pub fn raw_files(&self) -> &[FileEntry] {
        self.files
    }
}

// ============================================================================
// Internal Tree Structure
// ============================================================================

#[derive(Debug, Clone)]
struct TreeNode {
    tokens: usize,
    children: BTreeMap<String, TreeNode>, // BTreeMap for deterministic ordering!
    path: String,
    metadata: Option<EntryMetadata>,
}

impl TreeNode {
    fn new(path: String) -> Self {
        TreeNode {
            tokens: 0,
            children: BTreeMap::new(),
            path,
            metadata: None,
        }
    }
}

/// Insert a file path into the tree, accumulating tokens up the hierarchy
fn insert_path(
    node: &mut TreeNode,
    components: &[&str],
    tokens: usize,
    parent_path: String,
    file_metadata: EntryMetadata,
) {
    if components.is_empty() {
        return;
    }

    if components.len() == 1 {
        // This is a file (leaf node)
        let file_name = components[0].to_string();
        let file_path = if parent_path.is_empty() {
            file_name.clone()
        } else {
            format!("{}/{}", parent_path, file_name)
        };

        let child = node
            .children
            .entry(file_name)
            .or_insert_with(|| TreeNode::new(file_path));
        child.tokens = tokens;
        child.metadata = Some(file_metadata);
    } else {
        // This is a directory (intermediate node)
        let dir_name = components[0].to_string();
        let dir_path = if parent_path.is_empty() {
            dir_name.clone()
        } else {
            format!("{}/{}", parent_path, dir_name)
        };

        let child = node
            .children
            .entry(dir_name)
            .or_insert_with(|| TreeNode::new(dir_path.clone()));
        child.tokens += tokens; // Accumulate tokens for directory
        child.metadata = Some(EntryMetadata { is_dir: true });

        // Recurse into the next level
        insert_path(child, &components[1..], tokens, dir_path, file_metadata);
    }
}

// ============================================================================
// Priority Queue Filtering (Dust Algorithm)
// ============================================================================

/// Helper for Priority Queue - sorts nodes by tokens (descending)
#[derive(Debug, Clone, Eq, PartialEq)]
struct NodePriority {
    tokens: usize,
    path: String,
    depth: usize,
}

impl Ord for NodePriority {
    fn cmp(&self, other: &Self) -> Ordering {
        // Order by tokens (descending), then by depth (ascending for ties), then by path
        self.tokens
            .cmp(&other.tokens)
            .then_with(|| other.depth.cmp(&self.depth)) // Prefer shallower when equal tokens
            .then_with(|| self.path.cmp(&other.path))
    }
}

im
```

### Core Architecture Module: `crates/code2prompt-core/src/builtin_templates.rs`
```
//! Built-in templates embedded as static resources.
//!
//! This module provides access to all built-in templates that are embedded
//! directly into the binary, making them available even when the crate is
//! installed from crates.io without access to the source file structure.

use std::{collections::HashMap, sync::OnceLock};

/// Information about a built-in template
#[derive(Debug, Clone, Copy)]
pub struct BuiltinTemplate {
    pub name: &'static str,
    pub content: &'static str,
    pub description: &'static str,
}

/// All built-in templates embedded as static strings
pub struct BuiltinTemplates;

static TEMPLATES: OnceLock<HashMap<&'static str, BuiltinTemplate>> = OnceLock::new();

impl BuiltinTemplates {
    /// Get all available built-in templates
    pub fn get_all() -> &'static HashMap<&'static str, BuiltinTemplate> {
        TEMPLATES.get_or_init(|| {
            HashMap::from([
                (
                    "default-markdown",
                    BuiltinTemplate {
                        name: "Default (Markdown)",
                        content: include_str!("default_template_md.hbs"),
                        description: "Default markdown template for code analysis",
                    },
                ),
                (
                    "default-xml",
                    BuiltinTemplate {
                        name: "Default (XML)",
                        content: include_str!("default_template_xml.hbs"),
                        description: "Default XML template for code analysis",
                    },
                ),
                (
                    "binary-exploitation-ctf-solver",
                    BuiltinTemplate {
                        name: "Binary Exploitation CTF Solver",
                        content: include_str!("../templates/binary-exploitation-ctf-solver.hbs"),
                        description: "Template for solving binary exploitation CTF challenges",
                    },
                ),
                (
                    "clean-up-code",
                    BuiltinTemplate {
                        name: "Clean Up Code",
                        content: include_str!("../templates/clean-up-code.hbs"),
                        description: "Template for code cleanup and refactoring",
                    },
                ),
                (
                    "cryptography-ctf-solver",
                    BuiltinTemplate {
                        name: "Cryptography CTF Solver",
                        content: include_str!("../templates/cryptography-ctf-solver.hbs"),
                        description: "Template for solving cryptography CTF challenges",
                    },
                ),
                (
                    "document-the-code",
                    BuiltinTemplate {
                        name: "Document the Code",
                        content: include_str!("../templates/document-the-code.hbs"),
                        description: "Template for generating code documentation",
                    },
                ),
                (
                    "find-security-vulnerabilities",
                    BuiltinTemplate {
                        name: "Find Security Vulnerabilities",
                        content: include_str!("../templates/find-security-vulnerabilities.hbs"),
                        description: "Template for security vulnerability analysis",
                    },
                ),
                (
                    "fix-bugs",
                    BuiltinTemplate {
                        name: "Fix Bugs",
                        content: include_str!("../templates/fix-bugs.hbs"),
                        description: "Template for bug fixing and debugging",
                    },
                ),
                (
                    "improve-performance",
                    BuiltinTemplate {
                        name: "Improve Performance",
                        content: include_str!("../templates/improve-performance.hbs"),
                        description: "Template for performance optimization",
                    },
                ),
                (
                    "refactor",
                    BuiltinTemplate {
                        name: "Refactor",
                        content: include_str!("../templates/refactor.hbs"),
                        description: "Template for code refactoring",
                    },
                ),
                (
                    "reverse-engineering-ctf-solver",
                    BuiltinTemplate {
                        name: "Reverse Engineering CTF Solver",
                        content: include_str!("../templates/reverse-engineering-ctf-solver.hbs"),
                        description: "Template for solving reverse engineering CTF challenges",
                    },
                ),
                (
                    "web-ctf-solver",
                    BuiltinTemplate {
                        name: "Web CTF Solver",
                        content: include_str!("../templates/web-ctf-solver.hbs"),
                        description: "Template for solving web CTF challenges",
                    },
                ),
                (
                    "write-git-commit",
                    BuiltinTemplate {
                        name: "Write Git Commit",
                        content: include_str!("../templates/write-git-commit.hbs"),
                        description: "Template for generating git commit messages",
                    },
                ),
                (
                    "write-github-pull-request",
                    BuiltinTemplate {
                        name: "Write GitHub Pull Request",
                        content: include_str!("../templates/write-github-pull-request.hbs"),
                        description: "Template for generating GitHub pull request descriptions",
                    },
                ),
                (
                    "write-github-readme",
                    BuiltinTemplate {
                        name: "Write GitHub README",
                        content: include_str!("../templates/write-github-readme.hbs"),
                        description: "Template for generating GitHub README files",
                    },
                ),
            ])
        })
    }

    /// Get a specific template by its key
    pub fn get_template(key: &str) -> Option<BuiltinTemplate> {
        Self::get_all().get(key).cloned()
    }

    /// Get all template keys
    pub fn get_template_keys() -> Vec<&'static str> {
        Self::get_all().keys().copied().collect()
    }

    /// Check if a template exists
    pub fn has_template(key: &str) -> bool {
        Self::get_all().contains_key(key)
    }
}

```

### Core Architecture Module: `crates/code2prompt-core/src/compression.rs`
```
//! Render declaration spans from the same syntax tree used for entity extraction.

use crate::entity_map::{EntitySummary, summarize};
use sem_core::model::entity::SemanticEntity;
use std::collections::{HashMap, HashSet};
use std::fmt::Write;
use std::path::Path;
use tree_sitter::{Node, Tree};

const INDENT: &str = "    ";

// Document and data plugins describe sections or keys, not declarations.
pub(crate) fn is_compressible(path: &str) -> bool {
    let extension = Path::new(path)
        .extension()
        .and_then(|s| s.to_str())
        .unwrap_or("");
    ![
        "md", "mdx", "json", "toml", "yaml", "yml", "csv", "tsv", "tex", "latex", "cls", "sty",
    ]
    .iter()
    .any(|ext| extension.eq_ignore_ascii_case(ext))
}

struct Header {
    start: usize,
    line: usize,
    header_end: usize,
    end: usize,
}

pub(crate) fn render(
    source: &str,
    entities: &[SemanticEntity],
    tree: Option<&Tree>,
    line_numbers: bool,
    include_map: bool,
) -> (Option<String>, Vec<EntitySummary>) {
    // A missing grammar or an unrecognized file must retain the original text.
    let mut signatures = HashMap::new();
    let code = tree.and_then(|tree| {
        let headers = collect_headers(
            source,
            entities,
            tree,
            include_map.then_some(&mut signatures),
        );
        (!headers.is_empty()).then(|| render_headers(source, headers, line_numbers))
    });
    let summaries = if include_map {
        summarize(entities, |e| {
            signatures.get(e.id.as_str()).map(|s| (*s).to_owned())
        })
    } else {
        Vec::new()
    };
    (code, summaries)
}

fn collect_headers<'a>(
    source: &'a str,
    entities: &'a [SemanticEntity],
    tree: &Tree,
    mut signatures: Option<&mut HashMap<&'a str, &'a str>>,
) -> Vec<Header> {
    let mut headers = Vec::new();
    let offsets: Vec<_> = std::iter::once(0)
        .chain(source.match_indices('\n').map(|(i, _)| i + 1))
        .collect();
    let mut positions = SourcePositions::default();
    for entity in entities {
        let Some((node, header)) =
            declaration(tree.root_node(), source, &offsets, entity, &mut positions)
        else {
            continue;
        };
        if let Some(signatures) = &mut signatures {
            signatures.insert(&entity.id, source[header.start..header.header_end].trim());
        }
        headers.push(header);

        // sem-core 0.13 omits required trait methods, but the Rust grammar exposes them.
        if node.kind() == "trait_item"
            && let Some(body) = node.child_by_field_name("body")
        {
            let mut cursor = body.walk();
            for method in body
                .named_children(&mut cursor)
                .filter(|n| n.kind() == "function_signature_item")
            {
                headers.extend(header_for_declaration(method, source));
            }
        }
    }
    headers
}

// sem-core provides exact text and lines, but no byte columns. A position
// can only be claimed once, even when identical declarations share a line.
#[derive(Default)]
struct SourcePositions {
    next: usize,
    used: HashSet<usize>,
}

fn declaration<'a>(
    root: Node<'a>,
    source: &str,
    offsets: &[usize],
    entity: &SemanticEntity,
    positions: &mut SourcePositions,
) -> Option<(Node<'a>, Header)> {
    let line = *offsets.get(entity.start_line.checked_sub(1)?)?;
    let end = offsets
        .get(entity.end_line)
        .copied()
        .unwrap_or(source.len());
    let text = entity.content.as_str();
    let first_char = text.chars().next()?.len_utf8();
    // Search forward in source order first. Retry earlier positions only
    // when the extractor returned entities out of order.
    let span = source.get(line..end)?;
    let from = positions.next.saturating_sub(line).min(span.len());
    let matches = |offset: usize| {
        span[offset..]
            .match_indices(text)
            .map(move |(i, _)| line + offset + i)
    };
    let forward = matches(from);
    let earlier = matches(0).take_while(|&i| i < line + from);
    forward.chain(earlier).find_map(|start| {
        let node = declaration_at(root, start, start + text.len())?;
        let header = header_for_declaration(node, source)?;
        if !positions.used.insert(start) {
            return None;
        }
        positions.next = start + first_char;
        Some((node, header))
    })
}

fn declaration_at(root: Node<'_>, start: usize, stop: usize) -> Option<Node<'_>> {
    let mut node = root.named_descendant_for_byte_range(start, stop)?;
    // Rust outer attributes are sibling nodes bundled into the entity content.
    if node.kind() == "source_file" || node.start_byte() != start || node.end_byte() != stop {
        node = node.first_named_child_for_byte(start)?;
        while node.kind() == "attribute_item" {
            node = node.next_named_sibling()?;
        }
    }
    if node.start_byte() < start || node.end_byte() != stop || node.is_error() {
        return None;
    }
    // sem-core includes the JS/TS export wrapper in the entity span. The inner
    // declaration owns the body, and header_for_declaration keeps the export prefix.
    if node.kind() == "export_statement" {
        return node.child_by_field_name("declaration");
    }
    Some(node)
}

fn header_for_declaration(node: Node<'_>, source: &str) -> Option<Header> {
    let mut first = node
        .parent()
        .filter(|p| p.kind() == "export_statement")
        .unwrap_or(node);
    while let Some(prev) = first
        .prev_named_sibling()
        .filter(|n| matches!(n.kind(), "attribute_item" | "decorator"))
    {
        first = prev;
    }

    let mut end = node.end_byte();
    let header_end = if let Some(body) = body_node(node) {
        let start = body.start_byte();
        // Keep the opening brace without including a same-line statement.
        start + usize::from(body.child(0).is_some_and(|child| child.kind() == "{"))
    } else {
        match node.kind() {
            "function_signature_item"
            | "method_signature"
            | "property_signature"
            | "function_signature"
            | "abstract_method_signature"
            | "type_item"
            | "type_alias_declaration"
            | "struct_item"
            | "mod_item"
            | "associated_type" => {
                if source[end..].starts_with(';') {
                    end += 1;
                }
                end
            }
            // Unknown declaration shapes may contain executable code. Only keep
            // the prefix through their name, or skip them if no name is available.
            _ => node.child_by_field_name("name")?.end_byte(),
        }
    };
    Some(Header {
        start: first.start_byte(),
        line: first.start_position().row + 1,
        header_end,
        end,
    })
}

fn body_node(node: Node<'_>) -> Option<Node<'_>> {
    let declaration = match node.kind() {
        // TypeScript stores the aliased type in the same field as a variable initializer.
        "type_alias_declaration" => return None,
        "decorated_definition" => node.child_by_field_name("definition")?,
        "lexical_declaration" | "variable_declaration" => node.named_child(0)?,
        "call_expression" => {
            let args = node.child_by_field_name("arguments")?;
            let mut cursor = args.walk();
            return args
                .named_children(&mut cursor)
                .find_map(|arg| arg.child_by_field_name("body"));
        }
        _ => node,
    };
    if let Some(body) = declaration.child_by_field_name("body") {
        return Some(body);
    }
    let value = declaration.child_by_field_name("value")?;
    Some(value.child_by_field_name("body").unwrap_or(value))
}

fn render_headers(source: &str, mut headers: Vec<Header>, numbered: bool) -> String {
    headers.sort_by_key(|h| (h.start, std::cmp::Reverse(h.end)));
    let mut output = String::new();
    let mut open = Vec::new();
    let mut last = 0;

    for h in headers {
        if h.start < last {
            continue;
        }
        render_gap(
            &mut output,
            &mut open,
            &source[last..h.start],
            last,
            numbered,
        );
        while open.last().is_some_and(|&end| end <= h.start) {
            open.pop();
        }
        for (i, text) in source[h.start..h.header_end].trim_end().lines().enumerate() {
            if numbered {
                write!(output, "{:4} | ", h.line + i).unwrap();
            }
            writeln!(output, "{}{}", INDENT.repeat(open.len()), text.trim()).unwrap();
        }
        open.push(h.end);
        last = h.header_end;
    }
    render_gap(&mut output, &mut open, &source[last..], last, numbered);
    output
}

// Consume each completed range once, including ranges that end inside a gap.
fn render_gap(
    output: &mut String,
    open: &mut Vec<usize>,
    skipped: &str,
    start: usize,
    numbered: bool,
) {
    let Some(offset) = skipped.find(|c: char| !c.is_whitespace()) else {
        return;
    };
    while open.last().is_some_and(|&end| end <= start + offset) {
        open.pop();
    }
    if numbered {
        output.push_str("     | ");
    }
    writeln!(output, "{}…", INDENT.repeat(open.len())).unwrap();
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn document_extensions_are_case_insensitive() {
        assert!(!is_compressible("example/README.MD"));
        assert!(!is_compressible("data.json"));
        assert!(is_compressible("main.rs"));
    }

    #[test]
    fn blank_gaps_do_not_emit_markers() {
        let mut output = String::new();
        render_gap(&mut output, &mut Vec::new(), "\n \n", 0, true);
        assert!(output.is_empty());
    }

    #[test]
    fn gap_depth_tracks_the_first_omitted_byte() {
        let mut output = String::new();
        let mut open = vec![100, 12];
        render_gap(&mut output, &mut
```

### Core Architecture Module: `crates/code2prompt-core/src/configuration.rs`
```
//! This module defines the `Code2PromptConfig` struct and its Builder for configuring the behavior
//! of code2prompt in a stateless manner. It includes all parameters needed for file traversal,
//! code filtering, token counting, and more.

use crate::file_processor::FileProcessorsConfig;
use crate::template::OutputFormat;
use crate::tokenizer::TokenizerType;
use crate::{sort::FileSortMethod, tokenizer::TokenFormat};
use derive_builder::Builder;
use serde::{Deserialize, Serialize};
use std::collections::{HashMap, HashSet};
use std::path::PathBuf;

/// Default maximum raw size (in bytes) for reading and tokenizing a single file.
pub const DEFAULT_MAX_FILE_SIZE: u64 = 10 * 1024 * 1024;

/// Configuration object defining preferences and filters for code prompt generation.
/// 
/// This stateless object can be cloned freely and shared across multiple sessions.
/// Use `Code2PromptConfigBuilder` for construction with validation.
/// 
/// # Example
/// ```
/// use code2prompt_core::configuration::Code2PromptConfig;
/// 
/// let config = Code2PromptConfig::builder()
///     .hidden(true)
///     .build()
///     .unwrap();
/// ```
///
/// 
/// # Errors
/// `build()` returns `ConfigError` if validation fails.
#[derive(Debug, Clone, Builder)]
#[builder(setter(into), default)]
pub struct Code2PromptConfig {
    /// Path to the root directory of the codebase.
    pub path: PathBuf,

    /// List of glob-like patterns to include.
    pub include_patterns: Vec<String>,

    /// List of glob-like patterns to exclude.
    pub exclude_patterns: Vec<String>,

    /// If true, code lines will be numbered in the output.
    pub line_numbers: bool,

    /// If true, paths in the output will be absolute instead of relative.
    pub absolute_path: bool,

    /// If true, code2prompt will generate a full directory tree, ignoring include/exclude rules.
    pub full_directory_tree: bool,

    /// If true, code blocks will not be wrapped in Markdown fences (```).
    pub no_codeblock: bool,

    /// If true, symbolic links will be followed during traversal.
    pub follow_symlinks: bool,

    /// If true, extract an entity-level code map (functions, classes, ...) for
    /// each file via sem-core, exposed to templates as `FileEntry.entities` and a
    /// top-level `code_map`. Requires the `entity-map` build feature.
    ///
    /// Default: `false`
    pub entity_map: bool,

    /// Replace supported source bodies with signature outlines before counting tokens.
    /// Files without usable declarations keep their processed content. Requires
    /// the `entity-map` build feature, even when the separate code map is disabled.
    ///
    /// Default: `false`
    pub compress: bool,

    /// Include hidden files and directories in processing.
    /// 
    /// Default: `false`
    pub hidden: bool,

    /// Skip Git ignore rules from `.gitignore`, `.git/info/exclude`, and global Git excludes.
    /// Rules in `.ignore` still apply.
    pub no_ignore: bool,

    /// Defines the sorting method for files.
    pub sort_method: Option<FileSortMethod>,

    /// Determines the output format of the final prompt.
    pub output_format: OutputFormat,

    /// Set custom template content for prompt generation.
    /// 
    /// Overrides default template. Template must be valid Handlebars format.
    /// 
    /// # Errors
    /// Returns error during `build()` if template syntax is invalid.
    pub custom_template: Option<String>,

    /// The tokenizer encoding to use for counting tokens.
    pub encoding: TokenizerType,

    /// The counting format to use for token counting.
    pub token_format: TokenFormat,

    /// If true, the git diff between HEAD and index will be included.
    pub diff_enabled: bool,

    /// If set, contains two branch names for which code2prompt will generate a git diff.
    pub diff_branches: Option<(String, String)>,

    /// Populated internally from `diff_branches` before traversal: the set of
    /// relative file paths that changed between the two branches. When
    /// present, `discover_files` prunes both the source tree and the
    /// collected file content down to just these paths, mirroring how
    /// `include_patterns` filters both. Not user-configurable directly.
    pub diff_files: Option<HashSet<PathBuf>>,

    /// If set, contains two branch names for which code2prompt will retrieve the git log.
    pub log_branches: Option<(String, String)>,

    /// The name of the template used.
    pub template_name: String,

    /// The template string itself.
    pub template_str: String,

    /// Extra template data
    pub user_variables: HashMap<String, String>,

    /// If true, detailed token map breakdown will be displayed in output.
    ///
    /// Note: Token counting always happens internally for performance optimization
    /// (parallelized during file I/O). This flag only controls whether the breakdown
    /// is shown to users in the final output.
    pub token_map_enabled: bool,

    /// If true, starts with all files deselected.
    pub deselected: bool,

    /// Settings for file-type processors (e.g. Jupyter notebooks).
    pub processors: FileProcessorsConfig,

    /// Maximum raw file size in bytes to read and tokenize.
    ///
    /// Files strictly larger than this limit are skipped. Set to `None` to disable the limit.
    ///
    /// Default: `Some(DEFAULT_MAX_FILE_SIZE)` (10 MiB)
    pub max_file_size: Option<u64>,
}

impl Default for Code2PromptConfig {
    fn default() -> Self {
        Self {
            path: PathBuf::default(),
            include_patterns: Vec::new(),
            exclude_patterns: Vec::new(),
            line_numbers: false,
            absolute_path: false,
            full_directory_tree: false,
            no_codeblock: false,
            follow_symlinks: false,
            entity_map: false,
            compress: false,
            hidden: false,
            no_ignore: false,
            sort_method: None,
            output_format: OutputFormat::default(),
            custom_template: None,
            encoding: TokenizerType::default(),
            token_format: TokenFormat::default(),
            diff_enabled: false,
            diff_branches: None,
            diff_files: None,
            log_branches: None,
            template_name: String::new(),
            template_str: String::new(),
            user_variables: HashMap::new(),
            token_map_enabled: false,
            deselected: false,
            processors: FileProcessorsConfig::default(),
            max_file_size: Some(DEFAULT_MAX_FILE_SIZE),
        }
    }
}

impl Code2PromptConfig {
    pub(crate) fn validate_features(&self) -> anyhow::Result<()> {
        if cfg!(feature = "entity-map") {
            return Ok(());
        }
        for (name, enabled) in [("entity_map", self.entity_map), ("compress", self.compress)] {
            if enabled {
                anyhow::bail!(
                    "`{name}` needs code2prompt built with the `entity-map` feature \
                     (rebuild with `--features entity-map`)"
                );
            }
        }
        Ok(())
    }

    pub fn builder() -> Code2PromptConfigBuilder {
        Code2PromptConfigBuilder::default()
    }
}

/// Output destination for code2prompt
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Default)]
#[serde(rename_all = "lowercase")]
pub enum OutputDestination {
    #[default]
    Stdout,
    Clipboard,
    File,
}

/// TOML configuration structure that can be serialized/deserialized
#[derive(Debug, Clone, Serialize, Deserialize, Default)]
#[serde(default)]
pub struct TomlConfig {
    /// Default output behavior: "stdout", "clipboard", or "file"
    pub default_output: OutputDestination,

    /// Path to the codebase directory
    pub path: Option<String>,

    /// Patterns to include
    pub include_patterns: Vec<String>,

    /// Patterns to exclude
    pub exclude_patterns: Vec<String>,

    /// Display options
    pub line_numbers: bool,
    pub absolute_path: bool,
    pub full_directory_tree: bool,

    /// Output format
    pub output_format: Option<OutputFormat>,

    /// Sort method
    pub sort_method: Option<FileSortMethod>,

    /// Tokenizer settings
    pub encoding: Option<TokenizerType>,
    pub token_format: Option<TokenFormat>,

    /// Git settings
    pub diff_enabled: bool,
    pub diff_branches: Option<Vec<String>>,
    pub log_branches: Option<Vec<String>>,

    /// Template settings
    pub template_name: Option<String>,
    pub template_str: Option<String>,

    /// User variables
    pub user_variables: HashMap<String, String>,

    /// Token map
    pub token_map_enabled: bool,

    /// Initial selection state
    pub deselected: bool,

    /// File processor settings (nested tables such as `[processors.ipynb]`)
    pub processors: FileProcessorsConfig,

    /// Maximum raw file size in bytes to read and tokenize (`0` disables the limit).
    /// When omitted, defaults to [`DEFAULT_MAX_FILE_SIZE`].
    pub max_file_size: Option<u64>,
}

impl TomlConfig {
    /// Load TOML configuration from a string
    pub fn from_toml_str(content: &str) -> Result<Self, toml::de::Error> {
        toml::from_str(content)
    }

    /// Convert TOML configuration to string
    pub fn to_string(&self) -> Result<String, toml::ser::Error> {
        toml::to_string_pretty(self)
    }

    /// Convert TomlConfig to Code2PromptConfig
    pub fn to_code2prompt_config(&self) -> Code2PromptConfig {
        let mut builder = Code2PromptConfig::builder();

        if let Some(path) = &self.path {
            builder.path(PathBuf::from(path));
        }

        builder
            .include_patterns(self.include_patterns.clone())
            .exclude_patterns(self.exclude_patterns.clone())
            .line_numbers(self.line_numbers)
            .absolute_path(self.absolute_path)
            .full_directory_tree(self.full_directory_tree);

        builder.output_format(self.output_format.unwrap_or_d
```

### Core Architecture Module: `crates/code2prompt-core/src/entity_map.rs`
```
//! Entity-level code map via [sem-core](https://github.com/Ataraxy-Labs/sem).
//!
//! When the `entity-map` feature is enabled, code2prompt extracts the structural
//! entities (functions, classes, methods, ...) from each source file using
//! sem-core's tree-sitter parsers. The result is exposed to templates both
//! per-file (`FileEntry.entities`) and as a top-level `code_map` aggregate, so a
//! prompt can include a compact outline of the codebase instead of, or alongside,
//! full file contents.
//!
//! sem-core is offline and emits no telemetry, so enabling this does not change
//! code2prompt's privacy posture.

#[cfg(feature = "entity-map")]
use sem_core::model::entity::SemanticEntity;
use serde::{Deserialize, Serialize};

/// A single structural entity (function, class, method, ...) within a file.
///
/// This is a deliberately small projection of sem-core's internal entity type:
/// it carries only what a prompt template needs (name, kind, line range,
/// signature, parent), not source bodies or content hashes.
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq)]
pub struct EntitySummary {
    /// Entity name, e.g. `process_single_file`.
    pub name: String,
    /// Entity kind as reported by sem-core, e.g. `function`, `class`, `method`.
    pub kind: String,
    /// 1-based first line of the entity.
    pub start_line: usize,
    /// 1-based last line of the entity.
    pub end_line: usize,
    /// Trimmed first source line, or the body-free header when compressing.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub signature: Option<String>,
    /// Name of the enclosing entity (e.g. the class a method belongs to), if any.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub parent: Option<String>,
}

/// A file paired with its entity outline, used for the top-level `code_map`
/// template variable (an aggregate view alongside the per-file `entities`).
#[derive(Debug, Clone, Serialize)]
pub struct FileCodeMap {
    pub path: String,
    pub entities: Vec<EntitySummary>,
}

/// Extract the entity outline for one file's contents.
///
/// `file_path` is used by sem-core to pick the right language parser (by
/// extension). Returns an empty vector for files in languages sem-core does not
/// parse, so it is safe to call on every file.
#[cfg(feature = "entity-map")]
pub fn extract_entities(file_path: &str, content: &str) -> Vec<EntitySummary> {
    let (entities, _) = parse(file_path, content);
    summarize(&entities, |e| {
        e.content
            .lines()
            .next()
            .map(str::trim)
            .filter(|s| !s.is_empty())
            .map(str::to_owned)
    })
}

#[cfg(feature = "entity-map")]
pub(crate) fn parse(
    file_path: &str,
    content: &str,
) -> (Vec<SemanticEntity>, Option<tree_sitter::Tree>) {
    use sem_core::parser::{plugins::create_default_registry, registry::ParserRegistry};

    // Reuse sem-core's plugins across files handled by the same Rayon worker.
    thread_local! {
        static REGISTRY: ParserRegistry = create_default_registry();
    }
    REGISTRY.with(|registry| {
        registry
            .extract_entities_with_tree(file_path, content)
            .unwrap_or_default()
    })
}

#[cfg(feature = "entity-map")]
pub(crate) fn summarize(
    entities: &[SemanticEntity],
    signature: impl Fn(&SemanticEntity) -> Option<String>,
) -> Vec<EntitySummary> {
    let names: std::collections::HashMap<_, _> =
        entities.iter().map(|e| (&e.id, &e.name)).collect();
    entities
        .iter()
        .map(|e| EntitySummary {
            name: e.name.clone(),
            kind: e.entity_type.clone(),
            start_line: e.start_line,
            end_line: e.end_line,
            signature: signature(e),
            parent: e
                .parent_id
                .as_ref()
                .and_then(|id| names.get(id))
                .map(|name| (*name).clone()),
        })
        .collect()
}

/// No-op when the `entity-map` feature is disabled, so the rest of the codebase
/// compiles and runs identically without the sem-core dependency.
#[cfg(not(feature = "entity-map"))]
pub fn extract_entities(_file_path: &str, _content: &str) -> Vec<EntitySummary> {
    Vec::new()
}

#[cfg(all(test, feature = "entity-map"))]
mod tests {
    use super::*;

    #[test]
    fn extracts_rust_entities() {
        let src = "pub struct Cache { size: usize }\n\nimpl Cache {\n    pub fn new(size: usize) -> Self { Cache { size } }\n}\n\nfn helper(x: i32) -> i32 { x * 2 }\n";
        let got = extract_entities("util.rs", src);
        assert!(!got.is_empty(), "expected entities, got none: {got:?}");
        assert!(got.iter().any(|e| e.name == "helper"));
    }

    #[test]
    fn extracts_python_entities() {
        let src = "class Calculator:\n    def add(self, a, b):\n        return a + b\n\ndef main():\n    pass\n";
        let got = extract_entities("math.py", src);
        assert!(!got.is_empty(), "expected entities, got none: {got:?}");
    }
}

```

### Core Architecture Module: `crates/code2prompt-core/src/file_processor/csv.rs`
```
//! CSV file processor with schema extraction.
//!
//! This processor uses the `csv` crate to robustly parse CSV files and extract:
//! - Column headers
//! - One sample data row
//!
//! This provides sufficient context for LLMs to understand the data structure
//! without wasting tokens on thousands of rows.

use super::{DefaultTextProcessor, FileProcessor};
use anyhow::{Context, Result};
use std::path::Path;

/// CSV processor that extracts headers and one sample row.
///
/// Uses streaming to avoid loading large files into memory.
/// Falls back to raw text if parsing fails.
pub struct CsvProcessor;

impl CsvProcessor {
    /// Internal processing with specific delimiter.
    ///
    /// # Arguments
    ///
    /// * `content` - Raw CSV bytes
    /// * `delimiter` - Field delimiter (b',' for CSV, b'\t' for TSV)
    /// * `path` - File path for error messages
    pub(crate) fn process_with_delimiter(
        &self,
        content: &[u8],
        delimiter: u8,
        _path: &Path,
    ) -> Result<String> {
        let mut reader = csv::ReaderBuilder::new()
            .delimiter(delimiter)
            .flexible(true) // Allow variable number of fields
            .from_reader(content);

        // Extract headers
        let headers = reader
            .headers()
            .context("Failed to read CSV headers")?
            .iter()
            .map(|s| s.to_string())
            .collect::<Vec<_>>();

        if headers.is_empty() {
            anyhow::bail!("CSV file has no headers");
        }

        // Read first data row
        let mut records = reader.records();
        let first_row = records
            .next()
            .transpose()
            .context("Failed to read first data row")?;

        let mut output = String::new();
        output.push_str("CSV Schema (1 sample row):\n");
        output.push_str(&format!("Headers: {}\n", headers.join(", ")));

        if let Some(row) = first_row {
            let values: Vec<String> = row.iter().map(|field| format!("\"{}\"", field)).collect();
            output.push_str(&format!("Sample: {}\n", values.join(", ")));

            // Count remaining rows for truncation message
            let remaining_rows = records.count();
            if remaining_rows > 0 {
                output.push_str(&format!("... [{} more rows omitted]\n", remaining_rows));
            }
        } else {
            output.push_str("(No data rows found)\n");
        }

        Ok(output)
    }
}

impl FileProcessor for CsvProcessor {
    fn process(&self, content: &[u8], path: &Path) -> Result<String> {
        match self.process_with_delimiter(content, b',', path) {
            Ok(result) => Ok(result),
            Err(e) => {
                log::warn!(
                    "CSV parsing failed for {:?}: {}. Using raw text fallback.",
                    path,
                    e
                );
                // Fallback to raw text
                let fallback = DefaultTextProcessor;
                fallback.process(content, path)
            }
        }
    }
}

```

### Core Architecture Module: `crates/code2prompt-core/src/file_processor/default.rs`
```
//! Default text processor for standard file types.
//!
//! This processor handles all file types that don't require special processing.
//! It converts raw bytes to UTF-8 strings using lossy conversion to handle
//! invalid UTF-8 sequences gracefully.

use super::FileProcessor;
use anyhow::Result;
use chardetng::{EncodingDetector, Iso2022JpDetection, Utf8Detection};
use std::path::Path;

/// Default processor that converts bytes to UTF-8 string.
///
/// This processor uses the `chardetng` crate to detect the encoding of the input bytes
/// and converts them to a UTF-8 string. If the encoding cannot be determined, it
/// defaults to UTF-8. Invalid sequences are replaced with the Unicode replacement character.
pub struct DefaultTextProcessor;

impl FileProcessor for DefaultTextProcessor {
    fn process(&self, content: &[u8], _path: &Path) -> Result<String> {
        let mut detector = EncodingDetector::new(Iso2022JpDetection::Deny);
        detector.feed(content, true);

        // Guess the encoding; if none is found, default to UTF-8
        let encoding = detector.guess(None, Utf8Detection::Allow);

        let (cow, _encoding_used, _had_errors) = encoding.decode(content);

        match cow {
            std::borrow::Cow::Owned(s) => Ok(s),
            std::borrow::Cow::Borrowed(s) => Ok(s.to_string()),
        }
    }
}

```

### Core Architecture Module: `crates/code2prompt-core/src/file_processor/ipynb.rs`
```
//! Jupyter Notebook (.ipynb) file processor.
//!
//! This processor parses Jupyter notebook JSON and extracts:
//! - Total number of cells and their types
//! - Code cells (and optionally markdown cells)
//! - A configurable number of sample cells
//! - Optional cell outputs
//!
//! This provides LLMs with notebook structure context without overwhelming them with all cells.

use super::{DefaultTextProcessor, FileProcessor, IpynbProcessorConfig};
use crate::util::markdown_code_fence;
use anyhow::{Context, Result};
use serde_json::Value;
use std::path::Path;

/// Jupyter Notebook processor that extracts code cells and metadata.
#[derive(Default)]
pub struct JupyterNotebookProcessor {
    config: IpynbProcessorConfig,
}

impl JupyterNotebookProcessor {
    pub fn new(config: IpynbProcessorConfig) -> Self {
        Self { config }
    }

    fn extract_source(source: &Value) -> String {
        match source {
            Value::String(s) => s.clone(),
            Value::Array(arr) => arr
                .iter()
                .filter_map(|v| v.as_str())
                .collect::<Vec<_>>()
                .join(""),
            _ => String::from("(Unable to extract source)"),
        }
    }

    fn code_language(notebook: &Value) -> String {
        [
            "/metadata/language_info/name",
            "/metadata/kernelspec/language",
        ]
        .iter()
        .filter_map(|pointer| notebook.pointer(pointer)?.as_str())
        .find_map(|name| name.split_whitespace().next())
        .unwrap_or("python")
        .to_lowercase()
    }

    fn append_outputs(output: &mut String, cell: &Value) {
        let Some(outputs) = cell.get("outputs").and_then(|v| v.as_array()) else {
            return;
        };
        if outputs.is_empty() {
            return;
        }

        output.push_str("Output:\n");
        for out in outputs {
            let output_type = out
                .get("output_type")
                .and_then(|v| v.as_str())
                .unwrap_or("");
            match output_type {
                "stream" => {
                    if let Some(text) = out.get("text") {
                        let text = Self::extract_source(text);
                        output.push_str(&text);
                        if !text.ends_with('\n') {
                            output.push('\n');
                        }
                    }
                }
                "execute_result" | "display_data" => {
                    if let Some(data) = out.get("data")
                        && let Some(text) = data.get("text/plain")
                    {
                        let text = Self::extract_source(text);
                        output.push_str(&text);
                        if !text.ends_with('\n') {
                            output.push('\n');
                        }
                    }
                }
                "error" => {
                    let ename = out.get("ename").and_then(|v| v.as_str()).unwrap_or("Error");
                    let evalue = out.get("evalue").and_then(|v| v.as_str()).unwrap_or("");
                    output.push_str(&format!("{}: {}\n", ename, evalue));
                }
                _ => {}
            }
        }
        output.push('\n');
    }
}

impl FileProcessor for JupyterNotebookProcessor {
    fn process(&self, content: &[u8], _path: &Path) -> Result<String> {
        // Parse notebook JSON
        let notebook: Value =
            serde_json::from_slice(content).context("Failed to parse .ipynb file as JSON")?;

        // Extract cells array
        let cells = notebook
            .get("cells")
            .and_then(|v| v.as_array())
            .context("Notebook has no 'cells' array")?;

        // Count cell types and collect code / markdown cells
        let mut code_cells = Vec::new();
        let mut markdown_cells = Vec::new();
        let mut markdown_count = 0;
        let mut raw_count = 0;

        for cell in cells {
            let cell_type = cell
                .get("cell_type")
                .and_then(|v| v.as_str())
                .unwrap_or("unknown");

            match cell_type {
                "code" => code_cells.push(cell),
                "markdown" => {
                    markdown_count += 1;
                    markdown_cells.push(cell);
                }
                "raw" => raw_count += 1,
                _ => {}
            }
        }

        let total_cells = cells.len();

        // Format output
        let mut output = String::new();
        output.push_str("Jupyter Notebook Summary:\n");
        output.push_str(&format!(
            "Total cells: {} ({} code, {} markdown, {} raw)\n\n",
            total_cells,
            code_cells.len(),
            markdown_count,
            raw_count
        ));

        if self.config.include_markdown {
            for (idx, cell) in markdown_cells.iter().enumerate() {
                output.push_str(&format!("Markdown Cell #{}:\n", idx + 1));
                if let Some(source) = cell.get("source") {
                    let text = Self::extract_source(source);
                    output.push_str(&text);
                    if !text.ends_with('\n') {
                        output.push('\n');
                    }
                    output.push('\n');
                }
            }
        }

        if code_cells.is_empty() {
            output.push_str("(No code cells found)\n");
            return Ok(output);
        }

        let language = Self::code_language(&notebook);
        let max_cells_to_show = self.config.max_code_cells.min(code_cells.len());

        for (idx, cell) in code_cells.iter().take(max_cells_to_show).enumerate() {
            output.push_str(&format!("Code Cell #{}:\n", idx + 1));

            // Extract source code
            if let Some(source) = cell.get("source") {
                let code = Self::extract_source(source);

                let fence = markdown_code_fence(&code);
                output.push_str(&format!("{fence}{language}\n"));
                output.push_str(&code);
                if !code.ends_with('\n') {
                    output.push('\n');
                }
                output.push_str(&format!("{fence}\n\n"));
            }

            if self.config.include_outputs {
                Self::append_outputs(&mut output, cell);
            }
        }

        if code_cells.len() > max_cells_to_show {
            output.push_str(&format!(
                "... [{} more code cells omitted]\n",
                code_cells.len() - max_cells_to_show
            ));
        }

        Ok(output)
    }
}

impl JupyterNotebookProcessor {
    /// Process with fallback to raw text on error.
    pub fn process_with_fallback(&self, content: &[u8], path: &Path) -> Result<String> {
        match self.process(content, path) {
            Ok(result) => Ok(result),
            Err(e) => {
                log::warn!(
                    "Jupyter notebook parsing failed for {:?}: {}. Using raw text fallback.",
                    path,
                    e
                );
                let fallback = DefaultTextProcessor;
                fallback.process(content, path)
            }
        }
    }
}

```

### Core Architecture Module: `crates/code2prompt-core/src/file_processor/jsonl.rs`
```
//! JSON Lines (JSONL) file processor with schema extraction.
//!
//! This processor parses JSONL/NDJSON files and extracts:
//! - Field names from the first JSON object
//! - One sample JSON object
//!
//! This provides sufficient context for LLMs without including thousands of lines.

use super::{DefaultTextProcessor, FileProcessor};
use anyhow::{Context, Result};
use serde_json::Value;
use std::borrow::Cow;
use std::path::Path;

/// JSONL processor that extracts schema and one sample line.
pub struct JsonLinesProcessor;

impl FileProcessor for JsonLinesProcessor {
    fn process(&self, content: &[u8], path: &Path) -> Result<String> {
        let text = match std::str::from_utf8(content) {
            Ok(text) => Cow::Borrowed(text.strip_prefix('\u{feff}').unwrap_or(text)),
            Err(_) => Cow::Owned(DefaultTextProcessor.process(content, path)?),
        };
        let mut lines = text.lines();

        // Get first line
        let first_line = match lines.next() {
            Some(line) if !line.trim().is_empty() => line,
            _ => {
                anyhow::bail!("JSONL file is empty or has no valid lines");
            }
        };

        // Parse first line as JSON
        let json_obj: Value = serde_json::from_str(first_line)
            .with_context(|| format!("Failed to parse first line as JSON: {}", first_line))?;

        // Extract field names
        let fields = if let Value::Object(map) = &json_obj {
            map.keys().cloned().collect::<Vec<_>>()
        } else {
            anyhow::bail!("First line is not a JSON object");
        };

        if fields.is_empty() {
            anyhow::bail!("JSON object has no fields");
        }

        // Count remaining lines
        let remaining_lines = lines.filter(|line| !line.trim().is_empty()).count();

        // Format output
        let mut output = String::new();
        output.push_str("JSONL Schema (1 sample line):\n");
        output.push_str(&format!("Fields: {}\n", fields.join(", ")));
        output.push_str(&format!("Sample: {}\n", first_line));

        if remaining_lines > 0 {
            output.push_str(&format!("... [{} more lines omitted]\n", remaining_lines));
        }

        Ok(output)
    }
}

impl JsonLinesProcessor {
    /// Process with fallback to raw text on error.
    pub fn process_with_fallback(&self, content: &[u8], path: &Path) -> Result<String> {
        match self.process(content, path) {
            Ok(result) => Ok(result),
            Err(e) => {
                log::warn!(
                    "JSONL parsing failed for {:?}: {}. Using raw text fallback.",
                    path,
                    e
                );
                let fallback = DefaultTextProcessor;
                fallback.process(content, path)
            }
        }
    }
}

```

### Core Architecture Module: `crates/code2prompt-core/src/file_processor/mod.rs`
```
//! File processor module for handling different file types intelligently.
//!
//! This module provides a strategy pattern for processing file contents based on their extension
//! in order to optimize for LLM token usage. The main idea is to extract the schema rather than
//! raw data where applicable. (e.g., schema + sample for CSV, code cells for Jupyter notebooks).

use anyhow::Result;
use serde::{Deserialize, Serialize};
use std::path::Path;

mod csv;
mod default;
mod ipynb;
mod jsonl;
mod tsv;

pub use csv::CsvProcessor;
pub use default::DefaultTextProcessor;
pub use ipynb::JupyterNotebookProcessor;
pub use jsonl::JsonLinesProcessor;
pub use tsv::TsvProcessor;

/// Configuration for the Jupyter notebook (`.ipynb`) file processor.
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq)]
#[serde(default)]
pub struct IpynbProcessorConfig {
    /// Maximum number of code cells to include in the processed output.
    ///
    /// Default: `3`
    pub max_code_cells: usize,

    /// When true, include cell outputs (stdout / text/plain / errors) after each code cell.
    ///
    /// Default: `false`
    pub include_outputs: bool,

    /// When true, include markdown cells in the processed output.
    ///
    /// Default: `false`
    pub include_markdown: bool,
}

impl Default for IpynbProcessorConfig {
    fn default() -> Self {
        Self {
            max_code_cells: 3,
            include_outputs: false,
            include_markdown: false,
        }
    }
}

/// Configuration for all file processors.
#[derive(Debug, Clone, Default, Serialize, Deserialize, PartialEq, Eq)]
#[serde(default)]
pub struct FileProcessorsConfig {
    /// Jupyter notebook processor settings.
    pub ipynb: IpynbProcessorConfig,
}

/// Trait for processing file contents into LLM-optimized string representations.
///
/// Each processor takes raw bytes and produces a formatted string suitable for
/// inclusion in an LLM prompt. Processors may extract schemas, truncate content,
/// or apply other transformations to reduce token usage while preserving semantic value.
pub trait FileProcessor: Send + Sync {
    /// Process file content and return a formatted string.
    ///
    /// # Arguments
    ///
    /// * `content` - Raw file bytes
    /// * `path` - File path for context and error messages
    ///
    /// # Returns
    ///
    /// * `Result<String>` - Processed content or error
    fn process(&self, content: &[u8], path: &Path) -> Result<String>;
}

/// Factory function to get the appropriate processor for a file extension.
///
/// # Arguments
///
/// * `extension` - File extension (without dot)
/// * `processors` - Processor configuration (used by configurable processors such as ipynb)
///
/// # Returns
///
/// * `Box<dyn FileProcessor>` - Processor instance for the given extension
pub fn get_processor_for_extension(
    extension: &str,
    processors: &FileProcessorsConfig,
) -> Box<dyn FileProcessor> {
    match extension.to_lowercase().as_str() {
        "csv" => Box::new(CsvProcessor),
        "tsv" => Box::new(TsvProcessor),
        "jsonl" | "ndjson" => Box::new(JsonLinesProcessor),
        "ipynb" => Box::new(JupyterNotebookProcessor::new(processors.ipynb.clone())),
        // Future processors can be added here:
        // "parquet" => Box::new(ParquetProcessor),
        // "xml" => Box::new(XmlProcessor),
        _ => Box::new(DefaultTextProcessor),
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #411** (2027-01-01): **Panic "Broken pipe" (exit 101) when stdout is piped into a reader that closes early (e.g. | head)**
  *Symptoms*: ## Panic « Broken pipe » when stdout is piped into a reader that closes early (e.g. `| head`)  **Version:** code2prompt 5.0.0 (built from source, `cargo build --locked -p code2prompt`) **OS:** Linux x86_64  ### MRE  ```sh mkdir mre && cd mre printf 'x\n' > a.txt head -c 2000000 /dev/zero | tr '\0' 'A' > big.txt   # enough output to overflow the pipe buffer code2prompt . -O - | head -3 ```  ### Observed  `head` prints the first lines, then closes the pipe. code2prompt keeps writing and panics:  ``` thread 'main' panicked at library/std/src/io/stdio.rs:1209:9: failed printing to stdout: Broken pipe (os error 32) note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace ```  Pipeline exit code: **101** (panic). With a small output that fits in the pipe buffer before `head` exits, no panic occurs — the panic only appears when the reader closes the pipe mid-write.  ### Expected  Exit silently when the downstream reader closes the pipe (like `rg`, `grep`, and most Unix CLIs): no panic message, no backtrace note, exit code 0 or 141 (SIGPIPE).  ### Code context  The prompt is written to stdout with plain `print!`/`writeln!` (`-O -` path in `crates/code2prompt/src/main.rs`), so Rust's default broken-pipe panic applies. Handling `BrokenPipe` (or using a writer that maps it to a clean exit) would fix it. 

- **Issue #217** (2025-12-22): **.gitignore does not work on Windows**
  *Symptoms*: **1. Bug Description**  code2prompt isn't filtering files and directories specified in the `.gitignore` on Windows.  **2. To Reproduce**  ```bash mkdir test_project cd test_project ```  ```bash echo node_modules/> .gitignore ```  ```bash echo console.log('Hello, World!'); > index.js mkdir node_modules echo { "name": "some-package" } > node_modules/package.json ```  ```bash code2prompt . ```  **3. Expected Behavior** It should not contain node_modules/  **4. Actual Behavior** ```` Project Path: test_project  Source Tree:  ```txt test_project ├── index.js └── node_modules     └── package.json  ```  `index.js`:  ```js console.log('Hello, World!');   ```  `node_modules\package.json`:  ```json { "name": "some-package" }   ``` ```` **5. System Information**  * Windows 11 * code2prompt 4.0.2 * downloaded from releases  **6. Additional Context** This issue seems to be specific to Windows. My hypothesis is that it might be related to how file paths and path separators (`\` on Windows vs. `/` in `.gitignore`) are handled.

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

### Incident Patch 1: `1bb82de9` (2027-01-01)
**Commit Message**: fix(core): don't prompt for fields of each/with items

extract_undefined_variables matched every bare {{name}} in the template text,
so item fields such as {{token_count}} inside {{#each files}} were treated as
user variables. Passing a copy of a default template with -t prompted for
kind, name, signature, start_line and end_line.

Walk the parsed template instead and skip names looked up inside each/with
blocks. The core crate no longer needs regex.

Co-Authored-By: Claude Sonnet 5.6 <[REDACTED_EMAIL]>

**File**: `Cargo.lock` (modified, +0/-1)
```diff
@@ -476,7 +476,6 @@ dependencies = [
  "log",
  "predicates",
  "rayon",
- "regex",
  "rstest",
  "sem-core",
  "serde",
```

**File**: `crates/code2prompt-core/Cargo.toml` (modified, +0/-1)
```diff
@@ -42,7 +42,6 @@ git2 = { workspace = true }
 globset = { workspace = true }
 handlebars = { workspace = true }
 log = { workspace = true }
-regex = { workspace = true }
 serde = { workspace = true }
 serde_json = { workspace = true }
 termtree = { workspace = true }
```

**File**: `crates/code2prompt-core/src/template.rs` (modified, +46/-9)
```diff
@@ -33,8 +33,7 @@
 //! # Ok::<(), anyhow::Error>(())
 //! ```
 use anyhow::{Result, anyhow};
-use handlebars::{Handlebars, handlebars_helper, no_escape};
-use regex::Regex;
+use handlebars::{Handlebars, Template, handlebars_helper, no_escape, template::TemplateElement};
 use serde::{Deserialize, Serialize};
 use std::borrow::Cow;
 use std::io::Write;
@@ -108,7 +107,11 @@ pub fn handlebars_setup(template_str: &str, template_name: &str) -> Result<Handl
 /// - `absolute_code_path`, `source_tree`, `files`, `path`, `code`, `extension`
 /// - `no_codeblock`, `git_diff`, `git_diff_branch`, `git_log_branch`
 ///
-/// The Handlebars keywords `else` and `this` are skipped as well.
+/// The Handlebars keyword `this` is skipped as well.
+///
+/// Names inside `{{#each}}` and `{{#with}}` blocks are fields of the current item,
+/// such as `token_count` inside `{{#each files}}`, so they are not reported. A
+/// template that does not parse yields no variables.
 ///
 /// # Arguments
 ///
@@ -140,14 +143,48 @@ pub fn extract_undefined_variables(template: &str) -> Vec<String> {
         "git_diff_branch",
         "git_log_branch",
         // Handlebars syntax that looks like a variable
-        "else",
         "this",
     ];
-    let re = Regex::new(r"\{\{\s*(?P<var>[a-zA-Z_][a-zA-Z_0-9]*)\s*\}\}").unwrap();
-    re.captures_iter(template)
-        .map(|cap| cap["var"].to_string())
-        .filter(|var| !registered_identifiers.contains(&var.as_str()))
-        .collect()
+    let mut variables = Vec::new();
+    if let Ok(template) = Template::compile(template) {
+        collect_root_variables(&template, &mut variables);
+    }
+    variables.retain(|var| !registered_identifiers.contains(&var.as_str()));
+    variables
+}
+
+/// Collects the plain identifiers that are looked up in the root context.
+fn collect_root_variables(template: &Template, variables: &mut Vec<String>) {
+    for element in &template.elements {
+        match element {
+            TemplateElement::Expression(tag) | TemplateElement::HtmlExpression(tag)
+                if tag.params.is_empty() && tag.hash.is_empty() =>
+            {
+                if let Some(name) = tag.name.as_name()
+                    && name.starts_with(|c: char| c.is_ascii_alphabetic() || c == '_')
+                    && name.chars().all(|c| c.is_ascii_alphanumeric() || c == '_')
+                {
+                    variables.push(name.to_string());
+                }
+            }
+            TemplateElement::HelperBlock(block) => {
+                let changes_context = matches!(block.name.as_name(), Some("each" | "with"));
+                if !changes_context && let Some(body) = &block.template {
+                    collect_root_variables(body, variables);
+                }
+                // `{{else}}` renders in the surrounding context.
+                if let Some(inverse) = &block.inverse {
+                    collect_root_variables(inverse, variables);
+                }
+            }
+            TemplateElement::DecoratorBlock(block) | TemplateElement::PartialBlock(block) => {
+                if let Some(body) = &block.template {
+                    collect_root_variables(body, variables);
+                }
+            }
+            _ => {}
+        }
+    }
 }
 
 /// Renders a registered template with the provided context data.
```

**File**: `crates/code2prompt-core/tests/template.rs` (modified, +17/-0)
```diff
@@ -43,6 +43,23 @@ mod handlebars {
         let variables = extract_undefined_variables(template_str);
         assert_eq!(variables, vec!["name"]);
     }
+
+    #[test]
+    fn ignores_item_fields_inside_context_blocks() {
+        let template_str = "{{#each files}}{{path}} {{token_count}}\
+            {{#if code}}{{extension}} {{mod_time}}{{/if}}{{else}}{{empty_note}}{{/each}}\
+            {{#with metadata}}{{is_dir}}{{/with}}\
+            {{#if git_diff}}{{heading}}{{/if}}{{{footer}}}";
+        let variables = extract_undefined_variables(template_str);
+        assert_eq!(variables, vec!["empty_note", "heading", "footer"]);
+    }
+
+    #[rstest::rstest]
+    #[case::markdown(include_str!("../src/default_template_md.hbs"))]
+    #[case::xml(include_str!("../src/default_template_xml.hbs"))]
+    fn default_templates_need_no_user_variables(#[case] template_str: &str) {
+        assert!(extract_undefined_variables(template_str).is_empty());
+    }
 }
 
 mod rendering {
```

---

### Incident Patch 2: `0294b630` (2026-12-31)
**Commit Message**: Merge pull request #407 from SanderYaz/fix/diff-unborn-repository

fix(core): show staged changes in a repository without commits

**File**: `crates/code2prompt-core/src/git.rs` (modified, +9/-5)
```diff
@@ -6,7 +6,7 @@
 //! - Repository validation and reference checking
 
 use anyhow::{Context, Result};
-use git2::{DiffOptions, Repository};
+use git2::{DiffOptions, ErrorCode, Repository};
 use log::info;
 use std::collections::HashSet;
 use std::path::{Path, PathBuf};
@@ -80,17 +80,21 @@ fn diff_options(subpath: &Path) -> DiffOptions {
 /// 
 /// Returns error if:
 /// - Repository is invalid or cannot be opened
-/// - HEAD reference is missing or corrupt
+/// - HEAD reference is corrupt
 /// - Git operations fail during diff generation
 pub fn get_git_diff(repo_path: &Path) -> Result<String> {
     let (repo, subpath) = open_repository(repo_path)?;
 
-    let head = repo.head().context("Failed to get repository head")?;
-    let head_tree = head.peel_to_tree().context("Failed to peel to tree")?;
+    // Without a first commit there is no HEAD tree, so everything staged is new.
+    let head_tree = match repo.head() {
+        Ok(head) => Some(head.peel_to_tree().context("Failed to peel to tree")?),
+        Err(error) if error.code() == ErrorCode::UnbornBranch => None,
+        Err(error) => return Err(error).context("Failed to get repository head"),
+    };
 
     // Generate diff for staged changes (HEAD vs. index)
     let staged_diff = repo
-        .diff_tree_to_index(Some(&head_tree), None, Some(&mut diff_options(&subpath)))
+        .diff_tree_to_index(head_tree.as_ref(), None, Some(&mut diff_options(&subpath)))
         .context("Failed to generate diff for staged changes")?;
 
     let mut staged_diff_text = Vec::new();
```

**File**: `crates/code2prompt-core/tests/git.rs` (modified, +21/-0)
```diff
@@ -64,6 +64,27 @@ mod diff {
         assert!(diff.contains("Modified content"));
     }
 
+    #[test]
+    fn repository_without_commits() {
+        let temp_dir = TempDir::new().expect("Failed to create temp dir");
+        let repo_path = temp_dir.path();
+        let repo = Repository::init(repo_path).expect("Failed to initialize repository");
+
+        let diff = get_git_diff(repo_path).expect("Failed to get git diff");
+        assert_eq!(diff, "no diff between HEAD and index");
+
+        fs::write(repo_path.join("test_file.txt"), "Staged content\n")
+            .expect("Failed to write to test file");
+        let mut index = repo.index().expect("Failed to get repository index");
+        index
+            .add_path("test_file.txt".as_ref())
+            .expect("Failed to add file to index");
+        index.write().expect("Failed to write index");
+
+        let diff = get_git_diff(repo_path).expect("Failed to get git diff");
+        assert!(diff.contains("+Staged content"));
+    }
+
     #[test]
     fn between_branches() {
         // Create a temporary directory
```

---

### Incident Patch 3: `2b62fb44` (2026-12-31)
**Commit Message**: Merge pull request #405 from fireheartjerry/fix/promptfmt

fix(core): preserve indentation changes in Git diffs

**File**: `crates/code2prompt-core/src/git.rs` (modified, +0/-1)
```diff
@@ -55,7 +55,6 @@ fn open_repository(path: &Path) -> Result<(Repository, PathBuf)> {
 /// Diff options limited to `subpath`, or to the whole repository when it is empty.
 fn diff_options(subpath: &Path) -> DiffOptions {
     let mut options = DiffOptions::new();
-    options.ignore_whitespace(true);
     if !subpath.as_os_str().is_empty() {
         // Treat directory names such as `[id]` literally.
         options.disable_pathspec_match(true).pathspec(subpath);
```

**File**: `crates/code2prompt-core/tests/git.rs` (modified, +19/-0)
```diff
@@ -545,6 +545,25 @@ mod subdirectory {
         assert_eq!(changed_files(&diff).len(), FILES.len());
     }
 
+    #[test]
+    fn staged_and_branch_diffs_preserve_indentation_changes() {
+        let (temp_dir, repo) = repo_with_feature_branch();
+        commit_files(&repo, "if ready:\n    prepare()\nsend()\n");
+        let updated = "if ready:\n    prepare()\n    send()\n";
+        let subdirectory = temp_dir.path().join("app/[id]");
+        fs::write(subdirectory.join("page.txt"), updated).unwrap();
+        let mut index = repo.index().unwrap();
+        index.add_path(Path::new("app/[id]/page.txt")).unwrap();
+        index.write().unwrap();
+        let staged = get_git_diff(&subdirectory).unwrap();
+
+        commit_files(&repo, updated);
+        let branch = get_git_diff_between_branches(&subdirectory, "HEAD^", "HEAD").unwrap();
+        for diff in [staged, branch] {
+            assert!(diff.contains("-send()\n+    send()\n"), "{diff}");
+        }
+    }
+
     #[test]
     fn branch_diff_is_limited_to_the_subdirectory() {
         let (temp_dir, _repo) = repo_with_feature_branch();
```

#### Recent Merged Pull Requests:
- **PR #435** (2027-01-01): build(deps): bump marked from 17.0.6 to 18.4.5 in /website (@dependabot[bot])
- **PR #432** (closed): build(deps): bump rmcp from 3.17.0 to 3.17.1 (@dependabot[bot])
- **PR #422** (2027-01-01): Forbid unsafe Rust across the workspace (@ODAncona)
- **PR #420** (2027-01-01): fix(core): write relative paths with / on Windows (@nadirbakri)
- **PR #419** (2027-01-01): fix(cli): accept main..feature for the branch options (@karthikodes)
- **PR #418** (2027-01-01): fix(cli): warn when the prompt contains no files (@karthikodes)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
