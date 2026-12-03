# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: parcel-bundler-parcel-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "parcel-bundler-parcel-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T09:06:05.836Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-parcel-bundler-parcel-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [parcel-bundler-parcel-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T09:06:05.836Z`  
> **Learning ID**: `LEARN-EVO-parcel-bundler-parcel-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from parcel-bundler-parcel-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/parcel-bundler-parcel-learnings.md`  
> **Source**: github ([https://github.com/parcel-bundler/parcel](https://github.com/parcel-bundler/parcel))  
> **Source Version**: `8965c1fd`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T09:05:56.344Z  
> **Learning ID**: `learn-github-parcel-bundler-parcel`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): parcel-bundler/parcel

> **Canonical Artifact**: `07_PROJECT_LEARNING/parcel-bundler-parcel-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/parcel-bundler/parcel](https://github.com/parcel-bundler/parcel))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T09:05:56.339Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `parcel-bundler/parcel`
- **Description**: The zero configuration build tool for the web. 📦🚀
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 44039 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/src/asset.rs`
```
use std::{
  hash::{Hash, Hasher},
  path::Path,
  sync::Arc,
};

use bitflags::bitflags;
use serde::{Deserialize, Serialize};

use crate::{
  AssetGraph, AssetIndex, BundleBehavior, Content, Dependency, PathId, SourceLocation, SourceUrl,
  Target, impl_bitflags_serde,
};

#[derive(Debug, Clone, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Asset {
  pub loc: SourceLocation,
  #[serde(rename = "type")]
  pub ty: AssetType,
  pub content: Arc<dyn Content>,
  pub target: Arc<Target>,
  pub pipeline: Option<hstr::Atom>,
  pub bundle_behavior: BundleBehavior,
  pub flags: AssetFlags,
  pub unique_key: Option<Arc<str>>,
  pub dependencies: Vec<Dependency>,
  pub symbols: AssetSymbols,
}

#[derive(PartialEq, Eq, Clone, Debug)]
pub struct AssetKey {
  pub loc: SourceLocation,
  pub ty: AssetType,
  pub target: Arc<Target>,
  pub pipeline: Option<hstr::Atom>,
  pub bundle_behavior: BundleBehavior,
  pub unique_key: Option<Arc<str>>,
}

impl std::hash::Hash for AssetKey {
  fn hash<H: std::hash::Hasher>(&self, state: &mut H) {
    // The target is left out: hashing one is far more expensive than the rest of the key, and
    // very few assets differ only by target, so it is left to the equality check.
    self.loc.hash(state);
    self.ty.hash(state);
    self.pipeline.hash(state);
    self.bundle_behavior.hash(state);
    self.unique_key.hash(state);
  }
}

impl Asset {
  pub fn id(&self, project_root: &PathId) -> String {
    format!("{:016x}", self.id_u64(project_root))
  }

  pub fn id_u64(&self, project_root: &PathId) -> u64 {
    let mut hasher = xxhash_rust::xxh3::Xxh3Default::new();
    self.stable_hash(project_root, &mut hasher);
    hasher.digest()
  }

  pub fn stable_hash<H: Hasher>(&self, project_root: &PathId, state: &mut H) {
    self.loc.stable_hash(project_root, state);
    self.ty.hash(state);
    self.target.stable_hash(project_root, state);
    self.pipeline.hash(state);
    self.bundle_behavior.hash(state);
    self.unique_key.hash(state);
  }

  pub fn key(&self) -> AssetKey {
    AssetKey {
      loc: self.loc.clone(),
      ty: self.ty.clone(),
      target: self.target.clone(),
      pipeline: self.pipeline.clone(),
      bundle_behavior: self.bundle_behavior.clone(),
      unique_key: self.unique_key.clone(),
    }
  }
}

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub enum AssetType {
  Js,
  Jsx,
  Ts,
  Tsx,
  Mdx,
  Css,
  StyleAttribute,
  Sass,
  Scss,
  Html,
  Xhtml,
  Svg,
  Json,
  Jsonld,
  Toml,
  Yaml,
  Png,
  Jpeg,
  Gif,
  WebP,
  Tiff,
  Bmp,
  Ico,
  Avif,
  Other(hstr::Atom),
  // Append new variants so existing asset hashes keep their discriminants.
  Xml,
  Rss,
  Atom,
}

impl Default for AssetType {
  fn default() -> Self {
    AssetType::Js
  }
}

impl Serialize for AssetType {
  fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
  where
    S: serde::Serializer,
  {
    self.extension().serialize(serializer)
  }
}

impl<'de> Deserialize<'de> for AssetType {
  fn deserialize<D>(deserializer: D) -> Result<Self, D::Error>
  where
    D: serde::Deserializer<'de>,
  {
    let ext: String = Deserialize::deserialize(deserializer)?;
    Ok(Self::from_extension(&ext))
  }
}

impl AssetType {
  pub fn is_xml(&self) -> bool {
    matches!(self, AssetType::Xml | AssetType::Rss | AssetType::Atom)
  }

  pub fn extension(&self) -> &str {
    match self {
      AssetType::Js => "js",
      AssetType::Jsx => "jsx",
      AssetType::Ts => "ts",
      AssetType::Tsx => "tsx",
      AssetType::Mdx => "mdx",
      AssetType::Css => "css",
      AssetType::StyleAttribute => "style", // ???
      AssetType::Sass => "sass",
      AssetType::Scss => "scss",
      AssetType::Html => "html",
      AssetType::Xhtml => "xhtml",
      AssetType::Xml => "xml",
      AssetType::Rss => "rss",
      AssetType::Atom => "atom",
      AssetType::Svg => "svg",
      AssetType::Json => "json",
      AssetType::Jsonld => "jsonld",
      AssetType::Yaml => "yaml",
      AssetType::Toml => "toml",
      AssetType::Png => "png",
      AssetType::Jpeg => "jpg",
      AssetType::Gif => "gif",
      AssetType::WebP => "webp",
      AssetType::Tiff => "tiff",
      AssetType::Bmp => "bmp",
      AssetType::Ico => "ico",
      AssetType::Avif => "avif",
      AssetType::Other(s) => s,
    }
  }

  pub fn from_extension(ext: &str) -> AssetType {
    match ext {
      "js" => AssetType::Js,
      "jsx" => AssetType::Jsx,
      "mjs" => AssetType::Js,
      "cjs" => AssetType::Js,
      "ts" | "mts" | "cts" => AssetType::Ts,
      "tsx" => AssetType::Tsx,
      "mdx" => AssetType::Mdx,
      "css" => AssetType::Css,
      "style" => AssetType::StyleAttribute,
      "sass" => AssetType::Sass,
      "scss" => AssetType::Scss,
      "html" | "htm" => AssetType::Html,
      "xhtml" => AssetType::Xhtml,
      "xml" => AssetType::Xml,
      "rss" => AssetType::Rss,
      "atom" => AssetType::Atom,
      "svg" => AssetType::Svg,
      "json" => AssetType::Json,
      "jsonld" => AssetType::Jsonld,
      "yaml" => AssetType::Yaml,
      "yml" => AssetType::Yaml,
      "toml" => AssetType::Toml,
      "png" => AssetType::Png,
      "jpeg" => AssetType::Jpeg,
      "jpg" => AssetType::Jpeg,
      "gif" => AssetType::Gif,
      "webp" => AssetType::WebP,
      "tiff" => AssetType::Tiff,
      "bmp" => AssetType::Bmp,
      "ico" => AssetType::Ico,
      "avif" => AssetType::Avif,
      ext => AssetType::Other(ext.into()),
    }
  }

  pub fn from_path(path: &Path) -> AssetType {
    if let Some(ext) = path.extension().and_then(|ext| ext.to_str()) {
      AssetType::from_extension(ext)
    } else {
      AssetType::Other("".into())
    }
  }

  pub fn from_url(url: &SourceUrl) -> AssetType {
    AssetType::from_extension(url.extension())
  }

  pub fn from_mime(mime: &str) -> AssetType {
    match mime {
      // https://mimesniff.spec.whatwg.org/#javascript-mime-type
      "application/ecmascript" => AssetType::Js,
      "application/javascript" => AssetType::Js,
      "application/x-ecmascript" => AssetType::Js,
      "application/x-javascript" => AssetType::Js,
      "text/ecmascript" => AssetType::Js,
      "text/javascript" => AssetType::Js,
      "text/javascript1.0" => AssetType::Js,
      "text/javascript1.1" => AssetType::Js,
      "text/javascript1.2" => AssetType::Js,
      "text/javascript1.3" => AssetType::Js,
      "text/javascript1.4" => AssetType::Js,
      "text/javascript1.5" => AssetType::Js,
      "text/jscript" => AssetType::Js,
      "text/livescript" => AssetType::Js,
      "text/x-ecmascript" => AssetType::Js,
      "text/x-javascript" => AssetType::Js,
      "module" => AssetType::Js,
      "application/json" => AssetType::Json,
      "application/ld+json" => AssetType::Jsonld,
      "application/yaml" => AssetType::Yaml,
      "application/toml" => AssetType::Toml,
      "text/css" => AssetType::Css,
      "text/sass" => AssetType::Sass,
      "text/scss" => AssetType::Scss,
      "text/html" => AssetType::Html,
      "application/xhtml+xml" => AssetType::Xhtml,
      "application/xml" | "text/xml" => AssetType::Xml,
      "application/rss+xml" => AssetType::Rss,
      "application/atom+xml" => AssetType::Atom,
      "image/svg+xml" => AssetType::Svg,
      "image/png" => AssetType::Png,
      "image/jpeg" => AssetType::Jpeg,
      "image/gif" => AssetType::Gif,
      "image/webp" => AssetType::WebP,
      "image/tiff" => AssetType::Tiff,
      "image/bmp" => AssetType::Bmp,
      "image/x-icon" | "image/vnd.microsoft.icon" => AssetType::Ico,
      "image/avif" => AssetType::Avif,
      mime => AssetType::Other(
        mime
          .split('/')
          .nth(1)
          .map(|m| m.into())
          .unwrap_or_else(|| mime.into()),
      ),
    }
  }

  pub fn mime(&self) -> &'static str {
    match self {
      AssetType::Js => "application/javascript",
      AssetType::Jsx => "application/javascript",
      AssetType::Ts => "application/javascript",
      AssetType::Tsx => "application/javascript",
      AssetType::Mdx => "application/javascript",
      AssetType::Css => "text/css",
      AssetType::StyleAttribute => todo!(),
      AssetType::Sass => "text/sass",
      AssetType::Scss => "text/scss",
      AssetType::Html => "text/html",
      AssetType::Xhtml => "application/xhtml+xml",
      AssetType::Xml => "application/xml",
      AssetType::Rss => "application/rss+xml",
      AssetType::Atom => "application/atom+xml",
      AssetType::Svg => "image/svg+xml",
      AssetType::Json => "application/json",
      AssetType::Jsonld => "application/json",
      AssetType::Yaml => "application/yaml",
      AssetType::Toml => "application/toml",
      AssetType::Png => "image/png",
      AssetType::Jpeg => "image/jpeg",
      AssetType::Gif => "image/gif",
      AssetType::WebP => "image/webp",
      AssetType::Tiff => "image/tiff",
      AssetType::Bmp => "image/bmp",
      AssetType::Ico => "image/x-icon",
      AssetType::Avif => "image/avif",
      AssetType::Other(_) => "application/octet-stream",
    }
  }

  pub fn is_js(&self) -> bool {
    use AssetType::*;
    // SVG is included because it can be compiled to a React component (JSX),
    // in which case its output format matters for dep propagation.
    matches!(self, Js | Jsx | Ts | Tsx | Mdx | Json | Toml | Yaml | Svg)
  }

  pub fn is_binary(&self) -> bool {
    use AssetType::*;
    matches!(self, Png | Jpeg | Gif | WebP | Bmp | Ico | Avif | Other(..))
  }
}

bitflags! {
  #[derive(Debug, Clone, Copy, Hash, PartialEq, Eq, Default)]
  pub struct AssetFlags: u32 {
    const IS_SOURCE = 1 << 0;
    const SIDE_EFFECTS = 1 << 1;
    const IS_BUNDLE_SPLITTABLE = 1 << 2;
    const LARGE_BLOB = 1 << 3;
    const HAS_CJS_EXPORTS = 1 << 4;
    const STATIC_EXPORTS = 1 << 5;
    const SHOULD_WRAP = 1 << 6;
    const IS_CONSTANT_MODULE = 1 << 7;
    const HAS_NODE_REPLACEMENTS = 1 << 8;
    const HAS_SYMBOLS = 1 << 9;
    const IS_HTML_ATTR = 1 << 10;
    const IS_HTML_TAG = 1 << 11;
    const IS_ESM = 1 << 12;
    const A
```

### Core Architecture Module: `crates/core/src/asset_graph.rs`
```
use std::{
  borrow::Cow,
  collections::{HashMap, HashSet},
  sync::Arc,
};

use fixedbitset::FixedBitSet;
use rayon::prelude::*;
use rustc_hash::FxHashSet;
use serde::Serialize;

use crate::{
  Asset, AssetFlags, AssetIds, AssetKey, AssetRequest, AssetRequestKey, AssetType, BuildMode,
  BundleBehavior, CodeFrame, Dependency, DependencyFlags, DependencyResolution, Diagnostic,
  DiagnosticList, DiagnosticSeverity, Entry, Environment, EnvironmentFlags, FileContent,
  ImportType, InvalidationMap, LogLevel, ParcelOptions, PathId, Priority, SourceLocation,
  SpecifierType, SymbolName, SymbolResolution,
  config::ParcelConfig,
  request::{RequestResult, TransformQueue},
};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize)]
pub struct AssetNodeIndex(pub u32);

impl AssetNodeIndex {
  #[inline]
  pub fn index(&self) -> usize {
    self.0 as usize
  }

  #[inline]
  pub fn from_index(index: usize) -> AssetNodeIndex {
    AssetNodeIndex(index as u32)
  }
}

impl std::fmt::Display for AssetNodeIndex {
  fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
    self.0.fmt(f)
  }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize)]
pub struct AssetIndex(pub u32);

impl AssetIndex {
  #[inline]
  pub fn index(&self) -> usize {
    self.0 as usize
  }

  #[inline]
  pub fn from_index(index: usize) -> AssetIndex {
    AssetIndex(index as u32)
  }
}

impl std::fmt::Display for AssetIndex {
  fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
    self.0.fmt(f)
  }
}

#[derive(Debug, Clone)]
pub struct AssetNode {
  pub request: Arc<AssetRequest>,
  pub pending_symbols: Vec<SymbolName>,
  pub requested: bool,
  pub asset: Option<AssetIndex>,
  /// Whether the build loads the asset: it is an entry, has side effects or is loaded
  /// asynchronously, or symbols are resolved through it. An asset transformed for an earlier
  /// build may no longer be, e.g. when the only exports that used it aren't requested anymore.
  pub loaded: bool,
}

impl AssetNode {
  fn deferred(
    request: Arc<AssetRequest>,
    pending_symbols: Vec<SymbolName>,
    requested: bool,
  ) -> Self {
    AssetNode {
      request,
      pending_symbols,
      requested,
      asset: None,
      loaded: false,
    }
  }

  fn needs_transform(&self) -> bool {
    self.asset.is_none() && self.requested
  }

  fn defer(&mut self) {
    if self.asset.take().is_some() {
      self.pending_symbols.clear();
      self.requested = true;
    }
  }

  fn replace_request(&mut self, request: Arc<AssetRequest>) -> bool {
    if self.request.content.eq(&*request.content)
      && self.request.side_effects == request.side_effects
    {
      return false;
    }

    self.request = request;
    self.defer();
    true
  }

  fn mark_requested(&mut self) -> bool {
    if self.asset.is_none() && !self.requested {
      self.requested = true;
      true
    } else {
      false
    }
  }

  fn resolve(&mut self, asset: AssetIndex) -> Vec<SymbolName> {
    self.asset = Some(asset);
    std::mem::take(&mut self.pending_symbols)
  }

  fn is_current_request(&self, request: &Arc<AssetRequest>) -> bool {
    Arc::ptr_eq(&self.request, request)
  }

  /// Constructs a synthetic resolved node for an existing asset.
  pub fn from_asset(asset_index: AssetIndex, asset: &Asset) -> Self {
    AssetNode {
      request: Arc::new(AssetRequest {
        loc: asset.loc.clone(),
        ty: asset.ty.clone(),
        pipeline: asset.pipeline.clone(),
        target: asset.target.clone(),
        content: asset.content.clone(),
        side_effects: asset.flags.contains(AssetFlags::SIDE_EFFECTS),
        unique_key: asset.unique_key.clone(),
      }),
      pending_symbols: Vec::new(),
      requested: true,
      asset: Some(asset_index),
      loaded: true,
    }
  }
}

#[derive(Debug, Clone)]
pub struct AssetGraph<'a> {
  pub asset_nodes: Cow<'a, [AssetNode]>,
  pub assets: Cow<'a, [Asset]>,
  pub entries: Cow<'a, [Entry]>,
  /// Each asset's id in packaged output, kept by `AssetGraphBuilder` so that ids stay the same
  /// across incremental builds.
  pub asset_ids: Cow<'a, AssetIds>,
}

#[derive(Debug, Clone)]
pub struct AssetGraphBuildResult<'a> {
  pub asset_graph: AssetGraph<'a>,
  /// Assets transformed during this build, and those whose imported symbols resolve differently
  /// than in the previous build. Either changes the asset's packaged code.
  pub changed_assets: Vec<AssetIndex>,
  /// Assets not in `changed_assets` whose requested symbols changed, e.g. because another asset
  /// started importing one of their exports. Only packagers that remove unused symbols read them.
  pub changed_requests: Vec<AssetIndex>,
}

/// Stateful builder for the asset graph, enabling incremental rebuilds.
///
/// The builder owns the persistent asset graph state across builds. After calling
/// `invalidate()` with the set of changed file paths, the next call to `build()`
/// re-transforms only the affected assets and their transitive dependents.
pub struct AssetGraphBuilder {
  /// The asset graph nodes, monotonically growing across builds.
  asset_nodes: Vec<AssetNode>,
  assets: Vec<Asset>,
  /// The id of each asset in `assets` as of the last successful build. Never changed once
  /// assigned (see `AssetIds`).
  asset_ids: AssetIds,
  assets_by_key: HashMap<AssetKey, AssetIndex>,
  /// Deduplication map: stable request identity (everything but content) → slot index
  /// in `asset_nodes`.
  nodes_by_request: HashMap<AssetRequestKey, AssetNodeIndex>,
  /// Reverse invalidation map: which assets to re-transform when a file changes.
  invalidation_map: InvalidationMap,
  /// Entry points. `entry.asset` is set after the first build.
  entries: Vec<Entry>,
  options: Arc<ParcelOptions>,
  queue: TransformQueue,
  /// The symbols requested from each asset at the end of the last successful build.
  requests: RequestSnapshot,
}

impl AssetGraphBuilder {
  /// The entries, resolved with their targets.
  pub fn entries(&self) -> &[Entry] {
    &self.entries
  }

  pub fn new(entries: Vec<Entry>, config: Arc<ParcelConfig>, options: Arc<ParcelOptions>) -> Self {
    AssetGraphBuilder {
      asset_nodes: Vec::new(),
      assets: Vec::new(),
      asset_ids: AssetIds::default(),
      assets_by_key: HashMap::new(),
      nodes_by_request: HashMap::new(),
      invalidation_map: InvalidationMap::default(),
      entries,
      queue: TransformQueue::new(config, options.clone()),
      options,
      requests: RequestSnapshot::default(),
    }
  }

  /// Marks assets as needing re-transformation based on changed/created file URLs.
  /// `changed` are modified or deleted files; `created` are newly created files.
  /// Call before `build()` to trigger an incremental rebuild.
  pub fn invalidate(
    &mut self,
    changed: &[PathId],
    created: &[PathId],
    deleted: &[PathId],
  ) -> FxHashSet<AssetNodeIndex> {
    let affected = self.invalidation_map.invalidate(changed, created, deleted);

    for node_index in &affected {
      self.reset_asset(*node_index);
    }

    affected
  }

  fn reset_asset(&mut self, node_index: AssetNodeIndex) {
    self.asset_nodes[node_index.index()].defer();
  }

  /// Builds (or incrementally rebuilds) the asset graph.
  ///
  /// On the first call, performs a full build starting from entries.
  /// On subsequent calls after `invalidate()`, re-transforms only the affected assets.
  ///
  /// Returns a borrowed `AssetGraph` view suitable for bundling.
  pub fn build(&mut self) -> Result<AssetGraph<'_>, DiagnosticList> {
    Ok(self.build_with_changes()?.asset_graph)
  }

  /// Builds the asset graph and reports every asset transformed during this build.
  pub fn build_with_changes(&mut self) -> Result<AssetGraphBuildResult<'_>, DiagnosticList> {
    let mut queue = &mut self.queue;
    let mut changed_assets = Vec::new();
    let mut errors: Vec<(AssetNodeIndex, DiagnosticList)> = Vec::new();

    // Ensure every entry has an asset node. Existing entries retain their node across builds.
    for entry in &mut self.entries {
      if entry.asset.is_none() {
        let req = Arc::new(AssetRequest {
          loc: SourceLocation {
            url: entry.url.clone(),
            start: Default::default(),
            end: Default::default(),
          },
          ty: AssetType::from_url(&entry.url),
          content: Arc::new(FileContent::new(
            entry.url.to_file_path()?,
            self.options.input_fs.clone(),
          )),
          target: entry.target.clone(),
          pipeline: None,
          // A placeholder: this only affects how importers of the entry resolve its symbols, and
          // their requests carry the file's real side effects, which replace this one.
          side_effects: true,
          unique_key: None,
        });

        let node_index = AssetNodeIndex::from_index(self.asset_nodes.len());
        self.asset_nodes.push(AssetNode::deferred(
          req.clone(),
          if entry.target.flags.contains(EnvironmentFlags::IS_LIBRARY) {
            vec![SymbolName::Namespace]
          } else {
            Vec::new()
          },
          true,
        ));
        entry.asset = Some(node_index);
        self.nodes_by_request.insert(req.stable_key(), node_index);
      }
    }

    // Queue all requested nodes that have not been transformed yet, including new entries and
    // nodes deferred by invalidation.
    for (node_offset, node) in self.asset_nodes.iter().enumerate() {
      if node.needs_transform() {
        queue.transform(
          AssetNodeIndex::from_index(node_offset),
          node.request.clone(),
        );
      }
    }

    let mut reachable;
    let mut missing_symbols = Vec::new();
    // Importers whose symbols resolve to a different asset or name than in the previous build.
    // When the graph is derived more than once, a difference in any derivation is recorded,
    // which may over-report but never misses a change from 
```

### Core Architecture Module: `crates/core/src/asset_ids.rs`
```
use rustc_hash::FxHashMap;

use crate::AssetIndex;

/// The shortest id an asset gets.
const MIN_LEN: u8 = 4;
/// Enough base62 digits for any `u64`, so two distinct hashes always differ by this length.
const MAX_LEN: u8 = 11;

pub(super) const ALPHABET: &[u8; 62] =
  b"0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
const PREFIX_SPACE: u64 = 62u64.pow(4);

// Two base62 digits in output order.
static PAIRS: [[u8; 2]; 62 * 62] = {
  let mut pairs = [[0; 2]; 62 * 62];
  let mut i = 0;
  while i < pairs.len() {
    pairs[i] = [ALPHABET[i % 62], ALPHABET[i / 62]];
    i += 1;
  }
  pairs
};

/// Each asset's id in packaged output: a short base62 prefix (least significant digit first) of
/// its stable hash (`Asset::id_u64`), which every reference to the asset repeats.
#[derive(Debug, Clone, Default)]
pub struct AssetIds {
  /// Every id, concatenated.
  strings: String,
  /// Each asset's id within `strings`, by asset index.
  end: Vec<usize>,
}

impl AssetIds {
  /// The number of assets with an id. Assets are indexed in the order they were added.
  pub fn len(&self) -> usize {
    self.end.len()
  }

  pub fn is_empty(&self) -> bool {
    self.end.is_empty()
  }

  /// The id of an asset, which must have one.
  pub fn get(&self, asset: AssetIndex) -> &str {
    let start = if asset.index() > 0 {
      self.end[asset.index() - 1]
    } else {
      0
    };
    let end = self.end[asset.index()];
    &self.strings[start..end]
  }

  pub fn assign_short(&mut self, hashes: Vec<u64>) {
    let (strings, end) = short_ids(&hashes);
    self.strings = strings;
    self.end = end;
  }

  /// Assigns full ids to the next assets. Only used in development.
  pub fn extend(&mut self, hashes: Vec<u64>) {
    if hashes.is_empty() {
      return;
    }

    self.strings.reserve(hashes.len() * MAX_LEN as usize);
    for hash in hashes {
      let encoded = full_id(hash);
      // SAFETY: alphabet is ascii.
      self
        .strings
        .push_str(unsafe { std::str::from_utf8_unchecked(&encoded) });
      self.end.push(self.strings.len());
    }
  }
}

/// Encodes an id as eleven ASCII base62 digits, least significant digit first.
fn full_id(mut id: u64) -> [u8; MAX_LEN as usize] {
  std::array::from_fn(|_| {
    let digit = ALPHABET[(id % 62) as usize];
    id /= 62;
    digit
  })
}

/// The shortest distinguishing little-endian base62 prefix of each id, with a minimum of four
/// digits. Equal ids get the same prefix. The ranges are in input order, and adding an id
/// only lengthens existing ids that share its prefix.
fn short_ids(ids: &[u64]) -> (String, Vec<usize>) {
  let mut candidates = collision_candidates(&ids);
  let extra = extend_prefixes(&mut candidates);
  let mut strings = Vec::with_capacity(4 * ids.len() + extra);
  let mut end = Vec::with_capacity(ids.len());
  // Write the fixed-width part in runs, then append the extra digits at each collision.
  let mut start = 0;
  for Candidate { index, len, .. } in candidates {
    if len == MIN_LEN {
      continue;
    }
    append_prefixes(&ids[start..=index], &mut strings, &mut end);
    let mut suffix = ids[index] / PREFIX_SPACE;
    for _ in MIN_LEN..len {
      strings.push(ALPHABET[(suffix % 62) as usize]);
      suffix /= 62;
    }
    end[index] = strings.len();
    start = index + 1;
  }
  append_prefixes(&ids[start..], &mut strings, &mut end);
  (
    // SAFETY: The alphabet is ASCII.
    unsafe { String::from_utf8_unchecked(strings) },
    end,
  )
}

fn prefix_bytes(id: u64) -> [u8; 4] {
  let prefix = (id % PREFIX_SPACE) as usize;
  let [a, b] = PAIRS[prefix % (62 * 62)];
  let [c, d] = PAIRS[prefix / (62 * 62)];
  [a, b, c, d]
}

fn append_prefixes(ids: &[u64], strings: &mut Vec<u8>, end: &mut Vec<usize>) {
  let start = strings.len();
  end.extend((0..ids.len()).map(|i| start + 4 * i + 4));
  strings.extend(ids.iter().flat_map(|&id| prefix_bytes(id)));
}

struct Candidate {
  index: usize,
  prefix: u64,
  suffix: u64,
  len: u8,
}

fn collision_candidates(ids: &[u64]) -> Vec<Candidate> {
  // Fold the four-digit prefix space into a smaller bitmap for small graphs. Unrelated prefixes
  // can land in the same bucket, but only a bucket hit needs an exact comparison.
  let words = ids
    .len()
    .min((PREFIX_SPACE as usize).div_ceil(64))
    .next_power_of_two();
  let mut bits = vec![0u64; 2 * words];
  let (seen, repeated) = bits.split_at_mut(words);
  let bucket = |id: u64| {
    let prefix = (id % PREFIX_SPACE) as usize;
    ((prefix >> 6) & (words - 1), 1u64 << (prefix & 63))
  };
  let mut hits = 0;
  for &id in ids {
    let (word, bit) = bucket(id);
    if seen[word] & bit != 0 {
      repeated[word] |= bit;
      hits += 1;
    }
    seen[word] |= bit;
  }

  if hits == 0 {
    return Vec::new();
  }
  // Each hit accounts for itself and at most one earlier id in its bucket.
  let mut candidates = Vec::with_capacity((2 * hits).min(ids.len()));
  for (index, &id) in ids.iter().enumerate() {
    let (word, bit) = bucket(id);
    if repeated[word] & bit != 0 {
      candidates.push(Candidate {
        index,
        prefix: id % PREFIX_SPACE,
        suffix: id / PREFIX_SPACE,
        len: 4,
      });
    }
  }
  candidates
}

// Check one more digit only for prefixes shared by distinct ids. A representative suffix
// always fits in fewer than 64 bits once the first four digits have been stripped.
fn extend_prefixes(candidates: &mut [Candidate]) -> usize {
  const AMBIGUOUS: u64 = u64::MAX;
  let mut witnesses = FxHashMap::with_capacity_and_hasher(candidates.len(), Default::default());
  let mut extra = 0;
  for len in MIN_LEN..MAX_LEN {
    witnesses.clear();
    for candidate in candidates.iter().filter(|c| c.len == len) {
      let witness = witnesses
        .entry(candidate.prefix)
        .or_insert(candidate.suffix);
      if *witness != candidate.suffix {
        *witness = AMBIGUOUS;
      }
    }
    let mut extended = 0;
    for candidate in candidates.iter_mut().filter(|c| c.len == len) {
      if witnesses[&candidate.prefix] == AMBIGUOUS {
        candidate.len += 1;
        if candidate.len < MAX_LEN {
          candidate.prefix = candidate.prefix * 62 + candidate.suffix % 62;
          candidate.suffix /= 62;
        }
        extended += 1;
      }
    }
    if extended == 0 {
      break;
    }
    extra += extended;
  }
  extra
}

#[cfg(test)]
mod test {
  use super::{full_id, short_ids};

  #[test]
  fn short_ids_match_pairwise_prefix_comparison() {
    const ALPHABET: &[u8; 62] = b"0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    let mut ids = vec![0, u64::MAX, 0, u64::MAX, 1, 1 + (1 << 18)];
    // Force every possible distinguishing length, including eleven digits, with
    // duplicates on both sides of the collision and zero padding at the high end.
    for len in 4..=10 {
      let step = 62u64.pow(len);
      ids.extend([step, u64::MAX - step, step, u64::MAX - step]);
    }
    for i in 0..128u64 {
      let hash = xxhash_rust::xxh3::xxh3_64(&i.to_le_bytes());
      ids.push(hash);
      ids.push(hash / 62u64.pow(6) * 62u64.pow(6));
    }

    let encoded: Vec<String> = ids
      .iter()
      .copied()
      .map(|mut id| {
        (0..11)
          .map(|_| {
            let digit = ALPHABET[(id % 62) as usize];
            id /= 62;
            char::from(digit)
          })
          .collect()
      })
      .collect();

    for (&id, expected) in ids.iter().zip(&encoded) {
      assert_eq!(full_id(id).as_slice(), expected.as_bytes());
    }

    for size in [0, 1, 2, 6, ids.len()] {
      let (strings, end) = short_ids(&ids[..size]);
      assert_eq!(end.len(), size);
      let mut offset = 0;
      for (id, end) in encoded[..size].iter().zip(&end) {
        let len = (4..=11)
          .find(|&len| {
            encoded[..size]
              .iter()
              .all(|other| other == id || other[..len] != id[..len])
          })
          .unwrap();
        assert_eq!(*end, offset + len);
        assert_eq!(&strings[offset..*end], &id[..len]);
        offset += len;
      }
      assert_eq!(strings.len(), offset);
    }
  }

  #[test]
  fn short_ids_extend_shared_prefixes() {
    let base = 5 + 7 * 62 + 11 * 62u64.pow(2) + 13 * 62u64.pow(3);
    let ids = [
      base,
      // Shares 4 digits with `base`.
      base + 62u64.pow(4),
      // Shares 5 digits with `base`.
      base + 62u64.pow(5),
      1,
      // A duplicate asset.
      1,
    ];
    let (string, end) = short_ids(&ids);
    let mut offset = 0;
    let short: Vec<&str> = end
      .into_iter()
      .map(|end| {
        let res = &string[offset..end];
        offset = end;
        res
      })
      .collect();
    assert_eq!(short, ["57bd00", "57bd1", "57bd01", "1000", "1000"]);
  }

  #[test]
  fn short_ids_dont_depend_on_order() {
    let ids: Vec<u64> = (0..2000u64)
      .map(|i| i.wrapping_mul(0x9e3779b97f4a7c15) % 62u64.pow(5))
      .collect();
    let (string, end) = short_ids(&ids);
    let mut offset = 0;
    let short: Vec<&str> = end
      .into_iter()
      .map(|end| {
        let res = &string[offset..end];
        offset = end;
        res
      })
      .collect();
    let reversed: Vec<u64> = ids.iter().rev().copied().collect();
    let (string, end) = short_ids(&reversed);
    let mut offset = 0;
    let mut reversed_short: Vec<&str> = end
      .into_iter()
      .map(|end| {
        let res = &string[offset..end];
        offset = end;
        res
      })
      .collect();
    reversed_short.reverse();
    assert_eq!(short, reversed_short);
    let unique: std::collections::HashSet<_> = short.iter().collect();
    assert_eq!(unique.len(), ids.len());
  }
}

```

### Core Architecture Module: `crates/core/src/bundle.rs`
```
use std::sync::{
  Arc, Mutex, OnceLock,
  atomic::{AtomicU8, Ordering},
};

use bitflags::bitflags;
use serde::{Deserialize, Serialize};

use crate::{
  AssetIndex, AssetType, EnvironmentFlags, ParcelOptions, PathId, SourceUrl, Target,
  impl_bitflags_serde, packaging::is_content_hashed,
};

#[derive(Debug, Clone)]
pub struct Bundle {
  pub id: u64,
  pub ty: AssetType,
  pub target: Arc<Target>,
  pub bundle_behavior: BundleBehavior,
  pub flags: BundleFlags,
  pub dist_path: Option<PathId>,
  pub assets: Vec<AssetIndex>,
  pub entry_assets: Vec<AssetIndex>,
  pub main_entry_asset: Option<AssetIndex>,
  pub referenced_bundles: Vec<usize>,
  /// Naming state managed by core during packaging. Construct with `Default::default()`.
  pub name_state: NameState,
}

/// A bundle's final name, and while it is being packaged, the bundles it declared access to.
#[derive(Debug, Default)]
pub struct NameState {
  /// The final dist path, once known. Until then, the namer's template (`dist_path`) is used.
  final_path: OnceLock<PathId>,
  /// Sorted ids of the bundles this bundle declared in `Content::bundle_dependencies`. Only set
  /// while the bundle is being packaged; name access is unchecked otherwise.
  declared: Mutex<Option<Box<[u64]>>>,
  /// Whether reading the name before the final path is set is an error. See `NameStatus`.
  status: AtomicU8,
}

/// How the name of a bundle without a final path may be read.
#[repr(u8)]
enum NameStatus {
  /// The template is used. This is the case before packaging starts, and for bundles whose final
  /// path is their template. It is the default, so it's never constructed explicitly.
  #[allow(dead_code)]
  Template = 0,
  /// The name is only known after the bundle is packaged, so reading it earlier is an error: the
  /// reader did not declare it as a dependency.
  Pending = 1,
  /// The bundle is in a cycle of bundles that embed each other's names, which are packaged with
  /// provisional (template) names first.
  Provisional = 2,
}

impl NameState {
  /// Marks the bundle's name as only known once it has been packaged.
  pub fn mark_pending(&self) {
    self
      .status
      .store(NameStatus::Pending as u8, Ordering::Relaxed);
  }

  /// Allows the bundle's provisional name to be read before its final path is set.
  pub fn mark_provisional(&self) {
    self
      .status
      .store(NameStatus::Provisional as u8, Ordering::Relaxed);
  }
}

impl Clone for NameState {
  fn clone(&self) -> Self {
    // Declarations belong to a single packaging of a single bundle struct.
    NameState {
      final_path: self.final_path.clone(),
      declared: Mutex::new(None),
      status: AtomicU8::new(self.status.load(Ordering::Relaxed)),
    }
  }
}

bitflags! {
  #[derive(Debug, Clone, Copy)]
  pub struct BundleFlags: u8 {
    const NEEDS_STABLE_NAME = 1 << 0;
    const IS_SPLITTABLE = 1 << 1;
    const IS_PLACEHOLDER = 1 << 2;
    const ENTRY = 1 << 3;
  }
}

impl_bitflags_serde!(BundleFlags);

#[derive(Debug, Default, PartialEq, Eq, Hash, Clone, Copy, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum BundleBehavior {
  #[default]
  None,
  Inline,
  Isolated,
}

impl Bundle {
  /// The URL of this bundle relative to `from`, which must have declared this bundle as a
  /// dependency if it is being packaged.
  pub fn relative_url(&self, from: &Bundle) -> Option<String> {
    from.check_name_access(self);
    let path = if self.id == from.id {
      self.current_path()?
    } else {
      self.reference_path()?
    };
    Some(path.relative_url(&from.dist_path?))
  }

  pub fn relative_specifier(&self, from: &Bundle) -> Option<String> {
    self.relative_url(from).map(|mut r| {
      if !r.starts_with(".") {
        r.insert_str(0, "./");
      }
      r
    })
  }

  /// The bundle's final dist path if known, otherwise its template path.
  pub fn dist_path(&self) -> PathId {
    self.current_path().unwrap()
  }

  pub fn dist_url(&self) -> SourceUrl {
    SourceUrl::from_path(&self.dist_path())
  }

  /// The dist-root-relative name of the bundle.
  pub fn name(&self) -> String {
    self
      .reference_path()
      .unwrap()
      .relative_url_from_dir(&self.target.dist_dir)
  }

  pub fn absolute_url(&self) -> String {
    let name = self.name();
    let public_url = self.target.public_url.trim_end_matches('/');
    if public_url.is_empty() {
      format!("/{}", name)
    } else {
      format!("{}/{}", public_url, name)
    }
  }

  /// A dist-root-relative key for this bundle that doesn't change with its content. The runtime
  /// resolves it to the final name through its manifest, so reading it is not a name dependency.
  pub fn stable_key(&self) -> String {
    self
      .dist_path
      .unwrap()
      .relative_url_from_dir(&self.target.dist_dir)
  }

  /// The string a namer must include in the file name of a bundle that may be content hashed.
  pub fn hash_reference(&self) -> String {
    format!("{:016x}", self.id)
  }

  /// Whether the bundle starts a JS execution context: something other than Parcel's loader runs
  /// it (an entry, a script in a page, a worker, a URL import), so it executes its entries on
  /// load. The bundles it loads resolve through its context's manifest.
  pub fn is_context_root(&self) -> bool {
    self.ty == AssetType::Js && !self.entry_assets.is_empty()
  }

  /// Whether the bundle's name gets a content hash when content hashing is enabled. Stable names,
  /// inline bundles (never written), libraries and server-side bundles are not hashed.
  pub fn may_be_content_hashed(&self) -> bool {
    !self.flags.contains(BundleFlags::NEEDS_STABLE_NAME)
      && self.bundle_behavior != BundleBehavior::Inline
      && !self.target.flags.contains(EnvironmentFlags::IS_LIBRARY)
      && self.target.environment.is_browser()
  }

  /// Sets the bundle's final dist path. It can only be set once.
  pub fn set_final_path(&self, path: PathId) {
    self
      .name_state
      .final_path
      .set(path)
      .expect("final path was already set");
  }

  /// Whether the bundle's final dist path is known.
  pub fn has_final_path(&self) -> bool {
    self.name_state.final_path.get().is_some()
  }

  /// The path the bundle is written to, once it is known: its final path, or the namer's path
  /// for a bundle that isn't content hashed. `None` before the bundle is named, and for inline
  /// bundles, which aren't written.
  pub fn output_path(&self, options: &ParcelOptions) -> Option<PathId> {
    if let Some(path) = self.name_state.final_path.get() {
      return Some(*path);
    }
    if self.bundle_behavior == BundleBehavior::Inline
      || self.dist_path.is_none()
      || is_content_hashed(self, options)
    {
      return None;
    }
    self.dist_path
  }

  fn current_path(&self) -> Option<PathId> {
    self.name_state.final_path.get().copied().or(self.dist_path)
  }

  /// Whether the bundle's name can be read: it has its final path, or doesn't need one yet.
  pub fn is_name_available(&self) -> bool {
    self.has_final_path()
      || self.name_state.status.load(Ordering::Relaxed) != NameStatus::Pending as u8
  }

  /// The path to embed when another bundle references this one by name.
  fn reference_path(&self) -> Option<PathId> {
    if !self.is_name_available() {
      panic!(
        "The name of bundle {} was read before it was known. Declare the bundles whose names a packager reads in `Content::bundle_dependencies`.",
        self.stable_key()
      );
    }
    self.current_path()
  }

  /// Declares the bundles whose names or inline content this bundle may access while it is being
  /// packaged. Cleared by `end_packaging`.
  pub fn begin_packaging(&self, mut declared: Vec<u64>) {
    declared.sort_unstable();
    declared.dedup();
    *self.name_state.declared.lock().unwrap() = Some(declared.into_boxed_slice());
  }

  pub fn end_packaging(&self) {
    *self.name_state.declared.lock().unwrap() = None;
  }

  /// Whether this bundle may access `target`'s name or inline content. Always true outside of
  /// packaging.
  pub fn may_access(&self, target: &Bundle) -> bool {
    target.id == self.id
      || match &*self.name_state.declared.lock().unwrap() {
        Some(declared) => declared.binary_search(&target.id).is_ok(),
        None => true,
      }
  }

  fn check_name_access(&self, target: &Bundle) {
    if !self.may_access(target) {
      panic!(
        "The packager for bundle {} accessed the name of bundle {}, which it did not declare in `Content::bundle_dependencies`.",
        self.stable_key(),
        target.stable_key()
      );
    }
  }
}

#[cfg(test)]
mod tests {
  use super::*;
  use std::path::Path;

  fn bundle(id: u64, name: &str) -> Bundle {
    let dist_dir = PathId::new(Path::new("/dist"));
    Bundle {
      id,
      ty: AssetType::Js,
      target: Arc::new(Target {
        dist_dir,
        ..Default::default()
      }),
      bundle_behavior: BundleBehavior::None,
      flags: BundleFlags::empty(),
      dist_path: Some(dist_dir.child(name)),
      assets: Vec::new(),
      entry_assets: Vec::new(),
      main_entry_asset: None,
      referenced_bundles: Vec::new(),
      name_state: Default::default(),
    }
  }

  #[test]
  fn name_access_is_unchecked_outside_packaging() {
    let a = bundle(1, "a.js");
    let b = bundle(2, "b.js");
    assert_eq!(b.relative_url(&a).as_deref(), Some("b.js"));
  }

  #[test]
  fn declared_and_own_names_are_accessible_while_packaging() {
    let a = bundle(1, "a.js");
    let b = bundle(2, "b.js");
    a.begin_packaging(vec![2]);
    assert_eq!(b.relative_specifier(&a).as_deref(), Some("./b.js"));
    assert_eq!(a.relative_url(&a).as_deref(), Some(""));
    a.end_packaging();
  }

  #[test]
  #[should_panic(expected = "The packager for bundle a.js accessed the name of bundle b.js")]
  fn undeclared_names_are_not_accessible_while_packaging() {
    let a = bundle(1, "a.js");
    let b = bundle(2, "b.js");
    a.begin_packaging(vec![3]);
    b.relative_ur
```

### Core Architecture Module: `crates/core/src/bundle_graph.rs`
```
use std::{
  collections::{HashMap, HashSet},
  sync::OnceLock,
};

use fixedbitset::FixedBitSet;

use crate::{
  AssetFlags, AssetIndex, AssetType, BundleBehavior, BundleFlags, DependencyResolution,
  Environment, PathId, asset_graph::AssetGraph, bundle::Bundle,
};

#[derive(Clone, Copy, Debug, Hash, PartialEq, Eq)]
pub struct DependencyId {
  pub asset: AssetIndex,
  pub dependency: usize,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum BundleGraphDependencyResolution {
  None,
  Deferred,
  External,
  Excluded,
  Asset(AssetIndex),
  Internalized(AssetIndex),
  Bundle {
    bundle_index: u32,
    asset_index: AssetIndex,
  },
}

bitflags::bitflags! {
  /// The kinds of bundles that reference a bundle as a dependency target.
  #[derive(Debug, Default, Clone, Copy, PartialEq, Eq)]
  struct Referrers: u8 {
    /// HTML pages, which load its references and provide its manifest.
    const HTML = 1 << 0;
    /// SVG and XML documents, which load its references.
    const DOCUMENT = 1 << 1;
    /// Anything else.
    const OTHER = 1 << 2;
  }
}

bitflags::bitflags! {
  /// The environments that a bundle graph contains.
  #[derive(Debug, Default, Clone, Copy, PartialEq, Eq)]
  pub struct BundleEnvironments: u16 {
    const BROWSER = 1 << 0;
    const WEB_WORKER = 1 << 1;
    const SERVICE_WORKER = 1 << 2;
    const WORKLET = 1 << 3;
    const NODE = 1 << 4;
    const ELECTRON_MAIN = 1 << 5;
    const ELECTRON_RENDERER = 1 << 6;
    const REACT_CLIENT = 1 << 7;
    const REACT_SERVER = 1 << 8;
  }
}

impl From<Environment> for BundleEnvironments {
  fn from(value: Environment) -> Self {
    match value {
      Environment::Browser => BundleEnvironments::BROWSER,
      Environment::WebWorker => BundleEnvironments::WEB_WORKER,
      Environment::ServiceWorker => BundleEnvironments::SERVICE_WORKER,
      Environment::Worklet => BundleEnvironments::WORKLET,
      Environment::Node => BundleEnvironments::NODE,
      Environment::ElectronMain => BundleEnvironments::ELECTRON_MAIN,
      Environment::ElectronRenderer => BundleEnvironments::ELECTRON_RENDERER,
      Environment::ReactClient => BundleEnvironments::REACT_CLIENT,
      Environment::ReactServer => BundleEnvironments::REACT_SERVER,
    }
  }
}

impl BundleEnvironments {
  /// Environments whose bundles are served to browsers.
  pub const CLIENT: Self = Self::BROWSER
    .union(Self::WEB_WORKER)
    .union(Self::SERVICE_WORKER)
    .union(Self::WORKLET)
    .union(Self::REACT_CLIENT);

  /// Environments whose bundles run on a server. Electron is neither: its main process and
  /// renderers ship together in the app, and nothing is served publicly.
  pub const SERVER: Self = Self::NODE.union(Self::REACT_SERVER);

  pub fn has_client(&self) -> bool {
    self.intersects(Self::CLIENT)
  }

  pub fn has_server(&self) -> bool {
    self.intersects(Self::SERVER)
  }
}

#[derive(Debug)]
pub struct BundleGraph<'a> {
  pub asset_graph: AssetGraph<'a>,
  pub bundles: Vec<Bundle>,
  dependency_resolutions: HashMap<DependencyId, BundleGraphDependencyResolution>,
  pub project_root: PathId,
  /// What kinds of bundles reference each bundle as a dependency target, by bundle id (see
  /// `is_page_hosted`), computed on first use once bundling is complete.
  referrers: OnceLock<HashMap<u64, Referrers>>,
  /// The first bundle containing each asset (see `first_bundle_containing`), computed on first use.
  first_bundles: OnceLock<Vec<u32>>,
  /// Assets that evaluate asynchronously (see `is_async_asset`), computed on first use. `None`
  /// when no asset contains top-level await, which is almost always.
  async_assets: OnceLock<Option<FixedBitSet>>,
  /// The bundles each asset's dependencies resolve to, in dependency order (see
  /// `bundle_dependency_targets`), computed on first use. Indexed by asset index.
  asset_bundle_targets: OnceLock<Vec<Box<[u32]>>>,
  /// Bundle indices by bundle id, computed on first use.
  bundle_indices: OnceLock<HashMap<u64, u32>>,
  /// Each bundle's `context_closure`, computed on first use. Indexed by bundle index.
  context_closures: OnceLock<Vec<OnceLock<Box<[usize]>>>>,
  bundle_environments: OnceLock<BundleEnvironments>,
  /// Assets that something outside the one bundle containing them may refer to by id (see
  /// `is_bundle_private`), computed on first use.
  externally_referenced: OnceLock<FixedBitSet>,
}

impl<'a> BundleGraph<'a> {
  pub fn new(
    asset_graph: AssetGraph<'a>,
    bundles: Vec<Bundle>,
    dependency_resolutions: HashMap<DependencyId, BundleGraphDependencyResolution>,
    project_root: PathId,
  ) -> Self {
    BundleGraph {
      asset_graph,
      bundles,
      dependency_resolutions,
      project_root,
      referrers: OnceLock::new(),
      first_bundles: OnceLock::new(),
      async_assets: OnceLock::new(),
      asset_bundle_targets: OnceLock::new(),
      bundle_indices: OnceLock::new(),
      context_closures: OnceLock::new(),
      bundle_environments: OnceLock::new(),
      externally_referenced: OnceLock::new(),
    }
  }

  /// Whether nothing outside the one bundle that contains `asset` refers to it by id: no other
  /// bundle contains it or depends on it (directly, or through an import symbol resolved to it),
  /// no runtime runs it as an entry, no loader or internalized import requires it, and it doesn't
  /// evaluate asynchronously (the async module evaluator requires modules by id). Packagers may
  /// then refer to it by an index local to the bundle.
  pub fn is_bundle_private(&self, asset: AssetIndex) -> bool {
    !self
      .externally_referenced
      .get_or_init(|| self.compute_externally_referenced())
      .contains(asset.index())
  }

  fn compute_externally_referenced(&self) -> FixedBitSet {
    const NONE: u32 = u32::MAX;
    let len = self.asset_graph.assets.len();
    let mut referenced = FixedBitSet::with_capacity(len);
    // The bundle containing each asset, if exactly one does.
    let mut owners = vec![NONE; len];
    for (bundle_index, bundle) in self.bundles.iter().enumerate() {
      let bundle_index = bundle_index as u32;
      for asset in &bundle.assets {
        let owner = &mut owners[asset.index()];
        if *owner == NONE {
          *owner = bundle_index;
        } else if *owner != bundle_index {
          referenced.insert(asset.index());
        }
      }
      for entry in bundle.entry_assets.iter().chain(&bundle.main_entry_asset) {
        referenced.insert(entry.index());
      }
    }

    for (bundle_index, bundle) in self.bundles.iter().enumerate() {
      let bundle_index = bundle_index as u32;
      let reference = |referenced: &mut FixedBitSet, target: AssetIndex| {
        if owners[target.index()] != bundle_index {
          referenced.insert(target.index());
        }
      };
      for &asset_index in &bundle.assets {
        let asset = self.asset_graph.asset(asset_index);
        for dependency_index in 0..asset.dependencies.len() {
          match self.dependency_resolution(asset_index, dependency_index) {
            BundleGraphDependencyResolution::Asset(target) => reference(&mut referenced, target),
            BundleGraphDependencyResolution::Bundle { asset_index, .. }
            | BundleGraphDependencyResolution::Internalized(asset_index) => {
              referenced.insert(asset_index.index())
            }
            _ => {}
          }
        }
        // Importers require the asset an imported symbol resolves to, skipping re-exports.
        for import in &asset.symbols.imports {
          if let Some(target) = import.resolved.asset_index() {
            reference(&mut referenced, target);
          }
        }
      }
    }

    if let Some(async_assets) = self.async_assets() {
      referenced.union_with(async_assets);
    }
    referenced
  }

  /// The asset's id in packaged output (see `AssetIds`).
  pub fn asset_id(&self, asset: AssetIndex) -> &str {
    self.asset_graph.asset_ids.get(asset)
  }

  /// The media query gating every asset in a CSS bundle, if any. Any media
  /// entry common to all assets' accumulated style conditions soundly gates
  /// loading the whole bundle, because each asset also wraps its own rules in
  /// its full condition; the gate is a fetch-priority hint, never the source
  /// of correctness.
  pub fn common_style_media(&self, bundle: &Bundle) -> Option<String> {
    let mut common: Option<Vec<&str>> = None;
    for asset_index in &bundle.assets {
      let asset = self.asset_graph.asset(*asset_index);
      let media = match &asset.target.style_condition {
        Some(condition) if !condition.media.is_empty() => &condition.media,
        // An unconditional asset means nothing gates the whole bundle.
        _ => return None,
      };
      common = Some(match common {
        None => media.iter().map(|m| &**m).collect(),
        Some(prev) => prev
          .into_iter()
          .filter(|m| media.iter().any(|entry| &**entry == *m))
          .collect(),
      });
      if common.as_ref().is_some_and(|c| c.is_empty()) {
        return None;
      }
    }
    let common = common?;
    // Emit a single common entry as the gate. Joining entries with `and` is
    // not generally valid media-query syntax (a media type must come first,
    // and entries may themselves be comma-separated lists), and the attribute
    // gates application, not just fetch priority, so an invalid gate would
    // disable the stylesheet entirely. Any single common entry is a sound
    // gate on its own: every asset's condition already requires it.
    common.first().map(|gate| gate.to_string())
  }

  pub fn dependency_resolution(
    &self,
    asset_index: AssetIndex,
    dependency_index: usize,
  ) -> BundleGraphDependencyResolution {
    if let Some(res) = self.dependency_resolutions.get(&DependencyId {
      asset: asset_index,
      dependency: dependency_index,
    }) {
      return res.clone();
    }

    let dep = &self.asset_graph.asset(asset_index).dependencies[dependency_index];
    match &dep.resolution
```

### Core Architecture Module: `crates/core/src/bundler.rs`
```
use std::collections::HashSet;

use crate::{
  BundleBehavior, Diagnostic, DiagnosticList, ParcelOptions, asset_graph::AssetGraph,
  bundle_graph::BundleGraph, config::ParcelConfig, namer::name,
};

pub trait Bundler: Send + Sync {
  fn bundle<'a>(
    &self,
    asset_graph: AssetGraph<'a>,
    options: &ParcelOptions,
  ) -> Result<BundleGraph<'a>, DiagnosticList>;
}

pub fn bundle<'a>(
  asset_graph: AssetGraph<'a>,
  config: &ParcelConfig,
  options: &ParcelOptions,
) -> Result<BundleGraph<'a>, DiagnosticList> {
  let mut bundle_graph = config.bundler.bundle(asset_graph, options)?;
  bundle_graph.project_root = options.project_root.clone();

  let mut seen_bundles = HashSet::new();
  let mut duplicate_bundles = HashSet::new();
  for i in 0..bundle_graph.bundles.len() {
    if bundle_graph.bundles[i].dist_path.is_none() {
      bundle_graph.bundles[i].dist_path = Some(name(
        &bundle_graph,
        &bundle_graph.bundles[i],
        config,
        options,
      )?);
    }

    let bundle = &bundle_graph.bundles[i];
    if bundle.bundle_behavior != BundleBehavior::Inline {
      let full_url = bundle.dist_path();
      if seen_bundles.contains(&full_url) {
        duplicate_bundles.insert(full_url);
      } else {
        seen_bundles.insert(full_url);
      }
    }
  }

  // Bundles are identified by id when declaring dependencies (`Content::bundle_dependencies`).
  debug_assert!(
    {
      let mut ids = HashSet::new();
      bundle_graph
        .bundles
        .iter()
        .all(|bundle| ids.insert(bundle.id))
    },
    "bundle ids must be unique"
  );

  if !duplicate_bundles.is_empty() {
    let mut duplicates = duplicate_bundles
      .into_iter()
      .map(|p| p.to_path_buf().to_string_lossy().into_owned())
      .collect::<Vec<_>>();
    duplicates.sort();

    return Err(
      Diagnostic::from_message(format!(
        "Multiple bundles with the same name were found:\n  • {}",
        duplicates.join("\n  • ")
      ))
      .into(),
    );
  }

  Ok(bundle_graph)
}

```

### Core Architecture Module: `crates/core/src/chunked_text.rs`
```
//! Text built from pieces, so that large pieces (e.g. each module's code in a bundle) are written
//! out without first being copied into one buffer.

use std::{borrow::Cow, ops::Range, sync::Arc};

use xxhash_rust::xxh3::Xxh3;

use crate::{
  Content, ContentType, Diagnostic, FileSystem, PathId, content::source_mapping_url_comment,
  content_type,
};

/// Text made of pieces: small writes are appended to an arena, and larger text is referenced
/// (`Arc<str>`) or moved in rather than copied.
#[derive(Default, Debug, Clone)]
pub struct ChunkedText {
  pieces: Vec<Piece>,
  /// The text of `Piece::Arena`s.
  arena: String,
  len: usize,
}

#[derive(Debug, Clone)]
enum Piece {
  Arena(Range<usize>),
  Shared(Arc<str>, Range<usize>),
  Owned(Box<str>),
}

/// Text shorter than this is copied into the arena, where a piece would cost more than the copy.
const MIN_PIECE_LEN: usize = 256;

impl ChunkedText {
  pub fn new() -> Self {
    Self::default()
  }

  pub fn len(&self) -> usize {
    self.len
  }

  pub fn is_empty(&self) -> bool {
    self.len == 0
  }

  /// Appends a copy of `text`.
  pub fn push_str(&mut self, text: &str) {
    if text.is_empty() {
      return;
    }
    let start = self.arena.len();
    self.arena.push_str(text);
    self.len += text.len();
    match self.pieces.last_mut() {
      Some(Piece::Arena(range)) if range.end == start => range.end = self.arena.len(),
      _ => self.pieces.push(Piece::Arena(start..self.arena.len())),
    }
  }

  /// Appends `text[range]`, referencing `text` rather than copying it.
  pub fn push_shared(&mut self, text: &Arc<str>, range: Range<usize>) {
    if range.len() < MIN_PIECE_LEN {
      self.push_str(&text[range]);
      return;
    }
    self.len += range.len();
    self.pieces.push(Piece::Shared(text.clone(), range));
  }

  /// Appends `text`, moving it rather than copying it.
  pub fn push_owned(&mut self, text: String) {
    if text.len() < MIN_PIECE_LEN {
      self.push_str(&text);
      return;
    }
    self.len += text.len();
    self.pieces.push(Piece::Owned(text.into_boxed_str()));
  }

  /// The pieces, in order.
  pub fn chunks(&self) -> impl Iterator<Item = &str> {
    self.pieces.iter().map(|piece| match piece {
      Piece::Arena(range) => &self.arena[range.clone()],
      Piece::Shared(text, range) => &text[range.clone()],
      Piece::Owned(text) => &**text,
    })
  }

  pub fn to_string(&self) -> String {
    let mut out = String::with_capacity(self.len);
    for chunk in self.chunks() {
      out.push_str(chunk);
    }
    out
  }

  /// The last `len` bytes or fewer, possibly cut in the middle of a character.
  fn tail(&self, len: usize) -> Vec<u8> {
    let mut chunks: Vec<&[u8]> = Vec::new();
    let mut remaining = len;
    for chunk in self.pieces.iter().rev().map(|piece| match piece {
      Piece::Arena(range) => &self.arena.as_bytes()[range.clone()],
      Piece::Shared(text, range) => &text.as_bytes()[range.clone()],
      Piece::Owned(text) => text.as_bytes(),
    }) {
      if remaining == 0 {
        break;
      }
      let take = chunk.len().min(remaining);
      chunks.push(&chunk[chunk.len() - take..]);
      remaining -= take;
    }
    chunks.reverse();
    chunks.concat()
  }

  fn hash_into(&self, hasher: &mut Xxh3) {
    for chunk in self.chunks() {
      hasher.update(chunk.as_bytes());
    }
  }
}

/// Code and its source map, written without concatenating their pieces.
#[derive(Debug)]
pub struct ChunkedTextContent {
  code: ChunkedText,
  map: Option<ChunkedText>,
}

impl ChunkedTextContent {
  pub fn new(code: ChunkedText, map: Option<ChunkedText>) -> Self {
    ChunkedTextContent { code, map }
  }
}

impl Content for ChunkedTextContent {
  fn estimate_size(&self) -> Result<usize, Diagnostic> {
    Ok(self.code.len())
  }

  fn read(&self) -> Result<Vec<u8>, Diagnostic> {
    Ok(self.code.to_string().into_bytes())
  }

  fn read_string(&self) -> Result<Cow<'_, str>, Diagnostic> {
    Ok(Cow::Owned(self.code.to_string()))
  }

  fn content_hash(&self) -> Result<u128, Diagnostic> {
    // The same as `ContentWithSourceMap` with the same code and map.
    let mut hasher = Xxh3::new();
    match &self.map {
      Some(map) => {
        hasher.update(&(self.code.len() as u64).to_le_bytes());
        self.code.hash_into(&mut hasher);
        map.hash_into(&mut hasher);
      }
      None => self.code.hash_into(&mut hasher),
    }
    Ok(hasher.digest128())
  }

  fn write(&self, fs: &dyn FileSystem, path: PathId) -> Result<(), Diagnostic> {
    let mut chunks: Vec<&[u8]> = self.code.chunks().map(str::as_bytes).collect();
    let Some(map) = &self.map else {
      return Ok(fs.write_vectored(path, &chunks)?);
    };
    let map_path = path.add_extension("map");
    let comment = source_mapping_url_comment(path, map_path, &self.code.tail(4096));
    if let Some(comment) = &comment {
      chunks.push(comment.as_bytes());
    }
    fs.write_vectored(path, &chunks)?;
    let map_chunks: Vec<&[u8]> = map.chunks().map(str::as_bytes).collect();
    fs.write_vectored(map_path, &map_chunks)?;
    Ok(())
  }

  fn ty(&self) -> ContentType {
    content_type!("ChunkedTextContent")
  }
}

#[cfg(test)]
mod tests {
  use super::*;
  use crate::{BufferContent, ContentWithSourceMap, MemoryFileSystem};

  fn text(parts: &[&str]) -> ChunkedText {
    let mut text = ChunkedText::new();
    for (index, part) in parts.iter().enumerate() {
      match index % 3 {
        0 => text.push_str(part),
        1 => text.push_shared(&Arc::from(format!("--{part}--")), 2..2 + part.len()),
        _ => text.push_owned(part.to_string()),
      }
    }
    text
  }

  #[test]
  fn pieces_concatenate_in_order() {
    let long = "x".repeat(1000);
    let text = text(&["a", &long, "b", "c", "d", &long, "e"]);
    let expected = format!("a{long}bcd{long}e");
    assert_eq!(text.to_string(), expected);
    assert_eq!(text.len(), expected.len());
    // Spans the last two pieces.
    assert_eq!(text.tail(3), b"xxe");
    assert_eq!(text.tail(1 << 20), expected.as_bytes());
  }

  #[test]
  fn content_matches_contiguous_content() {
    let long = "y".repeat(5000);
    let code = text(&["var a = 1;\n", &long, "\n", "b();\n"]);
    let map = text(&["{\"version\":3", &long, "}"]);
    let contiguous =
      ContentWithSourceMap::new_string(code.to_string(), map.to_string().into_bytes());
    let content = ChunkedTextContent::new(code.clone(), Some(map.clone()));
    assert_eq!(
      content.content_hash().unwrap(),
      contiguous.content_hash().unwrap()
    );
    assert_eq!(
      ChunkedTextContent::new(code.clone(), None)
        .content_hash()
        .unwrap(),
      BufferContent::new_string(code.to_string())
        .content_hash()
        .unwrap()
    );

    let fs = MemoryFileSystem::new();
    fs.create_dir(PathId::new(std::path::Path::new("/dist"))).unwrap();
    let a = PathId::new(std::path::Path::new("/dist/a.js"));
    let b = PathId::new(std::path::Path::new("/dist/b.js"));
    content.write(&fs, a).unwrap();
    contiguous.write(&fs, b).unwrap();
    let written = fs.read(a).unwrap();
    assert_eq!(
      String::from_utf8(written).unwrap(),
      String::from_utf8(fs.read(b).unwrap())
        .unwrap()
        .replace("b.js.map", "a.js.map")
    );
    assert_eq!(
      fs.read(a.add_extension("map")).unwrap(),
      map.to_string().into_bytes()
    );
  }
}

```

### Core Architecture Module: `crates/core/src/config.rs`
```
use either::Either;
use glob_match::glob_match;
use indexmap::IndexMap;
use serde::Deserialize;
use std::{borrow::Cow, collections::HashSet, ffi::OsStr, path::Path, slice, sync::Arc};

use crate::{
  Diagnostic, DiagnosticList, FileSystem, ImportType, PathId, SourceUrl, bundler::Bundler,
  namer::Namer, optimizer::Optimizer, reporter::Reporter, resolver::Resolver,
  transformer::Transformer,
};

pub struct ParcelConfig {
  pub resolvers: Vec<Arc<dyn Resolver>>,
  pub transformers: PipelineMap<dyn Transformer>,
  pub bundler: Arc<dyn Bundler>,
  pub namers: Vec<Arc<dyn Namer>>,
  pub optimizers: PipelineMap<dyn Optimizer>,
  pub compressors: PipelineMap<()>,
  pub reporters: Vec<Arc<dyn Reporter>>,
}

impl ParcelConfig {
  pub fn read(
    fs: &dyn FileSystem,
    path: PathId,
    factory: &dyn PluginFactory,
  ) -> Result<ParcelConfig, DiagnosticList> {
    let content = fs.read(path)?;
    Self::from_json(path, &content, factory)
  }

  pub fn from_json(
    path: PathId,
    json: &[u8],
    factory: &dyn PluginFactory,
  ) -> Result<ParcelConfig, DiagnosticList> {
    // Parsed as JSON5, as in Parcel 2, so that configs may have comments.
    let raw: RawParcelConfig = json5::from_str(std::str::from_utf8(json)?)
      .map_err(|err| Diagnostic::from(err).with_url(&SourceUrl::from_path(&path)))?;
    raw.resolve(factory, path)
  }
}

pub struct PipelineMap<T: ?Sized>(pub Vec<(String, Vec<PipelineNode<T>>)>);

impl<T: ?Sized> Default for PipelineMap<T> {
  fn default() -> Self {
    PipelineMap(Vec::new())
  }
}

#[derive(Default)]
pub struct Plugin<T: ?Sized> {
  pub package_name: String,
  pub key_path: Option<String>,
  pub plugin: Arc<T>,
}

impl<T: ?Sized> Clone for Plugin<T> {
  fn clone(&self) -> Self {
    Plugin {
      package_name: self.package_name.clone(),
      key_path: self.key_path.clone(),
      plugin: self.plugin.clone(),
    }
  }
}

impl<T: ?Sized> PartialEq for Plugin<T> {
  fn eq(&self, other: &Self) -> bool {
    self.package_name == other.package_name
  }
}

impl<T> std::fmt::Debug for Plugin<T> {
  fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
    self.package_name.fmt(f)
  }
}

#[derive(Clone)]
pub enum PipelineNode<T: ?Sized> {
  Plugin(Arc<T>),
  Spread,
}

impl<T: ?Sized> PipelineMap<T> {
  pub fn get<'a, P: AsRef<str>>(
    &'a self,
    path: Cow<'a, str>,
    pipeline: &Option<P>,
  ) -> Pipeline<'a, T> {
    let basename = Path::new(&*path)
      .file_name()
      .unwrap_or_else(|| OsStr::new(&*path))
      .to_str()
      .unwrap()
      .to_owned();

    let current = pipeline.as_ref().and_then(|pipeline| {
      self
        .0
        .iter()
        .find(|(pattern, _)| is_match(pattern, &path, &basename, pipeline.as_ref()))
        .map(|(_, pipeline)| pipeline.iter())
    });

    Pipeline {
      pipelines: &self.0,
      path,
      basename: basename,
      // A missing named pipeline must not fall back to a default pipeline.
      pipeline_index: if pipeline.is_some() && current.is_none() {
        self.0.len()
      } else {
        0
      },
      current,
      stack: Vec::new(),
      seen: HashSet::new(),
    }
  }

  /// Like `get`, but a named pipeline that has no entry for `path` falls back to the unnamed
  /// patterns rather than to no plugins. For optimizers: a bundle whose main asset was imported
  /// through a named pipeline, e.g. `url:./image.png`, is optimized like any other unless the
  /// config gives that pipeline its own optimizers.
  pub fn get_or_unnamed<'a, P: AsRef<str>>(
    &'a self,
    path: Cow<'a, str>,
    pipeline: &Option<P>,
  ) -> Pipeline<'a, T> {
    let pipeline = pipeline
      .as_ref()
      .map(|pipeline| pipeline.as_ref())
      .filter(|pipeline| {
        let basename = Path::new(&*path)
          .file_name()
          .and_then(OsStr::to_str)
          .unwrap_or(&path);
        self
          .0
          .iter()
          .any(|(pattern, _)| is_match(pattern, &path, basename, pipeline))
      });
    self.get(path, &pipeline)
  }

  /// The pipeline to transform the file at `path` with when it is imported as `import_type`, given
  /// the `pipeline` it was resolved with. A JavaScript import without a named pipeline uses the
  /// `js` pipeline where one applies, e.g. to turn JSON into a module. A JavaScript import must
  /// also have a transformer, or the file would become an empty module, so it is an error if the
  /// pipeline has none. That includes a pattern configured with no plugins, e.g. `"*.zip": []`.
  /// Other imports, such as URLs, can reference any file as is.
  pub fn import_pipeline(
    &self,
    path: &str,
    pipeline: Option<hstr::Atom>,
    import_type: ImportType,
  ) -> Result<Option<hstr::Atom>, Diagnostic> {
    if import_type != ImportType::JavaScript {
      return Ok(pipeline);
    }

    let has_plugins =
      |pipeline: &Option<&str>| self.get(Cow::Borrowed(path), pipeline).next().is_some();
    if pipeline.is_none() && has_plugins(&Some("js")) {
      return Ok(Some("js".into()));
    }
    if has_plugins(&pipeline.as_deref()) {
      return Ok(pipeline);
    }

    Err(Diagnostic {
      origin: Some("@parcel/core".into()),
      ..Diagnostic::from_message(format!(
        "No transformers found for {}{}.",
        path,
        pipeline
          .map(|pipeline| format!(" with pipeline: '{}'", pipeline))
          .unwrap_or_default()
      ))
    })
  }

  pub fn named_pipelines(&self) -> impl Iterator<Item = &str> {
    self
      .0
      .iter()
      .filter_map(|(glob, _)| glob.split_once(':').map(|g| g.0))
  }
}

fn is_match(pattern: &str, path: &str, basename: &str, pipeline: &str) -> bool {
  let (pattern_pipeline, glob) = pattern.split_once(':').unwrap_or(("", pattern));
  pipeline == pattern_pipeline && (glob_match(glob, basename) || glob_match(glob, path))
}

pub struct Pipeline<'a, T: ?Sized> {
  pipelines: &'a [(String, Vec<PipelineNode<T>>)],
  pipeline_index: usize,
  path: Cow<'a, str>,
  basename: String,
  current: Option<slice::Iter<'a, PipelineNode<T>>>,
  stack: Vec<slice::Iter<'a, PipelineNode<T>>>,
  seen: HashSet<*const T>,
}

impl<'a, T: ?Sized> Pipeline<'a, T> {
  pub fn change_type(&mut self, path: String, pipeline: &mut Option<hstr::Atom>) {
    self.basename = Path::new(&path)
      .file_name()
      .unwrap_or_else(|| OsStr::new(&path))
      .to_str()
      .unwrap()
      .to_owned();
    self.path = Cow::Owned(path);

    self.stack.clear();
    self.current = pipeline.as_ref().and_then(|pipeline| {
      self
        .pipelines
        .iter()
        .find(|(pattern, _)| is_match(pattern, &self.path, &self.basename, pipeline.as_ref()))
        .map(|(_, pipeline)| pipeline.iter())
    });

    // For type changes, we do fall back to a default pipeline if a named pipeline does not exist.
    self.pipeline_index = 0;
    if pipeline.is_some() && self.current.is_none() {
      *pipeline = None;
    }
  }

  fn next_pipeline(&mut self) -> Option<&'a [PipelineNode<T>]> {
    while let Some((pattern, pipeline)) = self.pipelines.get(self.pipeline_index) {
      self.pipeline_index += 1;
      if is_match(pattern, &self.path, &self.basename, "") {
        return Some(pipeline);
      }
    }

    None
  }
}

impl<T: ?Sized> Iterator for Pipeline<'_, T> {
  type Item = Arc<T>;

  fn next(&mut self) -> Option<Self::Item> {
    loop {
      if self.current.is_none() {
        self.current = Some(self.next_pipeline()?.iter());
      }

      match self.current.as_mut().unwrap().next() {
        Some(PipelineNode::Plugin(plugin)) => {
          if self.seen.insert(Arc::as_ptr(plugin)) {
            return Some(plugin.clone());
          }
        }
        Some(PipelineNode::Spread) => {
          if let Some(pipeline) = self.next_pipeline() {
            self.stack.push(self.current.take().unwrap());
            self.current = Some(pipeline.iter());
          }
        }
        None => {
          if let Some(parent) = self.stack.pop() {
            self.current = Some(parent);
          } else {
            return None;
          }
        }
      }
    }
  }
}

// impl Default for ParcelConfig {
//   fn default() -> Self {
//     ParcelConfig {
//       transformers: PipelineMap(indexmap! {
//         "*.{js,mjs,jsm,jsx,es6,ts,tsx}".into() => vec![PipelineNode::Plugin(PluginNode {
//           package_name: "@parcel/transformer-js".into(),
//           resolve_from: "/".into(),
//           key_path: None
//         })],
//       }),
//       resolvers: vec![],
//       bundler: PluginNode {
//         package_name: "@parcel/bundler-default".into(),
//         resolve_from: "/".into(),
//         key_path: None,
//       },
//       namers: vec![],
//       runtimes: vec![],
//       optimizers: PipelineMap(indexmap! {}),
//       packagers: indexmap! {},
//       validators: PipelineMap(indexmap! {}),
//       compressors: PipelineMap(indexmap! {}),
//       reporters: vec![],
//     }
//   }
// }

#[derive(serde::Deserialize)]
#[serde(untagged)]
enum PluginWithConfig {
  Plugin(String),
  Config {
    plugin: String,
    config: serde_json::Value,
  },
}

impl PluginWithConfig {
  fn plugin(&self) -> &str {
    match self {
      PluginWithConfig::Plugin(p) => p,
      PluginWithConfig::Config { plugin, .. } => plugin,
    }
  }

  fn resolve<
    T: ?Sized,
    F: Fn(&str, Option<serde_json::Value>) -> Result<Arc<T>, DiagnosticList>,
    DiagnosticList,
  >(
    self,
    factory: &F,
  ) -> Result<Arc<T>, DiagnosticList> {
    match self {
      PluginWithConfig::Plugin(plugin) => factory(&plugin, None),
      PluginWithConfig::Config { plugin, config } => factory(&plugin, Some(config)),
    }
  }
}

#[derive(Deserialize)]
struct RawParcelConfig {
  extends: Option<ParcelConfigExtends>,
  resolvers: Option<RawPipeline>,
  transformers: Option<RawPipelineMap>,
  bundler: Option<PluginWithConfig>,
  namers: Option<RawPipeline>,
  optimizers: Option<RawPipelineMap>,
  reporters: Option<RawPipeline>,
}

#[derive(Deserialize)
```

### Core Architecture Module: `crates/core/src/content.rs`
```
use std::{any::Any, borrow::Cow, hash::Hash, sync::Arc};

use xxhash_rust::xxh3::{Xxh3, xxh3_128};

use crate::{
  AssetIndex, Bundle, BundleGraph, Diagnostic, DiagnosticList, FileSystem, ParcelOptions, PathId,
};

#[derive(Hash, PartialEq, Eq, Clone, Debug)]
pub struct ContentType(u128);

impl ContentType {
  pub const fn new(name: &str) -> Self {
    let digest = sha2_const_stable::Sha256::new()
      .update(name.as_bytes())
      .finalize();
    ContentType::from_bytes([
      digest[0], digest[1], digest[3], digest[4], digest[5], digest[6], digest[7], digest[8],
      digest[9], digest[10], digest[11], digest[12], digest[13], digest[14], digest[15],
      digest[16],
    ])
  }

  pub const fn from_bytes(bytes: [u8; 16]) -> Self {
    let id = u128::from_le_bytes(bytes);
    ContentType(id)
  }
}

/// Builds a stable content type id by prefixing the plugin crate's package name.
#[macro_export]
macro_rules! content_type {
  ($name:literal) => {
    const {
      $crate::ContentType::new(concat!(
        "parcel-core.content.v1\0",
        env!("CARGO_PKG_NAME"),
        "\0",
        $name
      ))
    }
  };
}

// Deliberately NOT `std::fmt::Debug`: a Debug supertrait puts every content
// type's full Debug impl in the `dyn Content` vtable, which retains the Debug
// code for the entire embedded AST (the swc AST for JsContent, the
// lightningcss StyleSheet for CssContent — several hundred KiB of formatting
// code the linker otherwise strips).
pub trait Content: Any + Send + Sync {
  /// Reads the content as a byte vector.
  fn read(&self) -> Result<Vec<u8>, Diagnostic>;

  /// Estimates the size in bytes before packaging, minification, and compression.
  /// Buffered content should use its byte length; ASTs should retain the size of
  /// their parser input. Override this fallback to avoid serializing the content.
  fn estimate_size(&self) -> Result<usize, Diagnostic> {
    Ok(self.read()?.len())
  }

  fn read_string(&self) -> Result<Cow<'_, str>, Diagnostic> {
    Ok(Cow::Owned(String::from_utf8(self.read()?)?))
  }

  /// Writes the content to a file.
  fn write(&self, fs: &dyn FileSystem, path: PathId) -> Result<(), Diagnostic> {
    Ok(fs.write(path, &self.read()?)?)
  }

  /// A hash of everything written for this content, used to name content hashed bundles. It must
  /// change whenever any written byte changes, including the source map.
  fn content_hash(&self) -> Result<u128, Diagnostic> {
    Ok(xxh3_128(&self.read()?))
  }

  fn eq(&self, other: &dyn Content) -> bool {
    let a = self.read();
    let b = other.read();
    a == b
  }

  /// Stable id for this content type.
  fn ty(&self) -> ContentType;

  /// Bundles whose names (`Bundle::relative_url` etc.) or inline content
  /// (`get_inline_bundle_content`) `package` may access for `bundle`. Called before packaging,
  /// to order it after the bundles it depends on. This is a contract: it may over-approximate, but
  /// accessing a bundle that isn't listed is an error. Content that overrides `package` must
  /// override this too. The default `package` accesses nothing.
  #[allow(unused_variables)]
  fn bundle_dependencies(&self, bundle_graph: &BundleGraph, bundle: &Bundle) -> Vec<usize> {
    Vec::new()
  }

  /// Inline bundles whose content `package` embeds in `bundle`, through `get_inline_bundle_content`.
  /// These are packaged ahead of `bundle` (once for each directory they're embedded in), so it can
  /// read them without waiting. Unlike `bundle_dependencies`, this shouldn't over-approximate, since
  /// a bundle listed but not embedded is packaged for nothing. Inline bundles not listed are
  /// packaged when `package` asks for them, and only those also in `bundle_dependencies` (which
  /// `package` may access at all) are scheduled.
  ///
  /// Defaults to every inline bundle that the bundle's dependencies resolve to, which is what most
  /// packagers embed.
  fn embedded_bundles(&self, bundle_graph: &BundleGraph, bundle: &Bundle) -> Vec<usize> {
    bundle_graph
      .inline_bundle_dependency_targets(bundle)
      .collect()
  }

  /// Assets outside `bundle` whose content or symbols `package` reads for it, e.g. the class
  /// names of a CSS module that a JS bundle imports. Incremental builds re-package `bundle` when
  /// they change. It may over-approximate, at the cost of re-packaging more often.
  #[allow(unused_variables)]
  fn embedded_assets(&self, bundle_graph: &BundleGraph, bundle: &Bundle) -> Vec<AssetIndex> {
    Vec::new()
  }

  #[allow(unused_variables)]
  fn package(
    &self,
    bundle_graph: &BundleGraph,
    bundle: &Bundle,
    get_inline_bundle_content: &dyn Fn(usize) -> Result<Arc<dyn Content>, DiagnosticList>,
    options: &ParcelOptions,
  ) -> Result<Arc<dyn Content>, DiagnosticList> {
    if bundle.assets.len() != 1 {
      return Err(
        Diagnostic {
          message: "Raw bundles must only contain one asset".into(),
          code_frames: vec![],
          origin: Some("@parcel/package-raw".into()),
          documentation_url: None,
          hints: vec![],
          severity: crate::DiagnosticSeverity::Error,
        }
        .into(),
      );
    }

    Ok(
      bundle_graph
        .asset_graph
        .asset(bundle.assets[0])
        .content
        .clone(),
    )
  }
}

impl std::fmt::Debug for dyn Content {
  fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
    f.write_str("<content>")
  }
}

impl dyn Content {
  pub fn downcast_ref<T: 'static>(&self) -> Option<&T> {
    let v = self as &dyn Any;
    v.downcast_ref()
  }
}

impl serde::Serialize for dyn Content {
  fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
  where
    S: serde::Serializer,
  {
    serde_bytes::serialize(
      &self
        .read()
        .map_err(|e| serde::ser::Error::custom(e.to_string()))?,
      serializer,
    )
  }
}

pub struct FileContent {
  path: PathId,
  fs: Arc<dyn FileSystem>,
}

impl FileContent {
  pub fn new(path: PathId, fs: Arc<dyn FileSystem>) -> Self {
    FileContent { path, fs }
  }
}

impl Content for FileContent {
  fn estimate_size(&self) -> Result<usize, Diagnostic> {
    let stat = self
      .fs
      .stat(self.path)
      .ok_or_else(|| std::io::Error::other(format!("Could not stat {:?}", self.path)))?;
    usize::try_from(stat.size).map_err(|_| {
      std::io::Error::other(format!(
        "File size exceeds addressable memory: {:?}",
        self.path
      ))
      .into()
    })
  }

  fn read(&self) -> Result<Vec<u8>, Diagnostic> {
    Ok(self.fs.read(self.path)?)
  }

  fn write(&self, fs: &dyn FileSystem, path: PathId) -> Result<(), Diagnostic> {
    // Use native FS copy so we get copy on write behavior.
    if Arc::as_ptr(&self.fs) == fs {
      Ok(fs.copy(self.path, path)?)
    } else {
      Ok(fs.write(path, &self.read()?)?)
    }
  }

  fn eq(&self, other: &dyn Content) -> bool {
    if let Some(other) = other.downcast_ref::<FileContent>() {
      Arc::ptr_eq(&self.fs, &other.fs) && self.path == other.path
    } else {
      false
    }
  }

  fn content_hash(&self) -> Result<u128, Diagnostic> {
    Ok(xxh3_128(&self.fs.read(self.path)?))
  }

  fn ty(&self) -> ContentType {
    content_type!("FileContent")
  }
}

impl std::fmt::Debug for FileContent {
  fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
    write!(f, "FileContent {{ path: {:?} }}", self.path)
  }
}

#[derive(Debug)]
enum Buffer {
  Bytes(Vec<u8>),
  String(String),
}

impl Buffer {
  fn to_vec(&self) -> Vec<u8> {
    match self {
      Buffer::Bytes(v) => v.clone(),
      Buffer::String(v) => v.clone().into_bytes(),
    }
  }

  fn as_bytes(&self) -> &[u8] {
    match self {
      Buffer::Bytes(v) => v.as_slice(),
      Buffer::String(v) => v.as_bytes(),
    }
  }

  fn as_str(&self) -> Result<Cow<'_, str>, Diagnostic> {
    match self {
      Buffer::Bytes(v) => Ok(Cow::Borrowed(std::str::from_utf8(v)?)),
      Buffer::String(v) => Ok(Cow::Borrowed(v.as_str())),
    }
  }
}

#[derive(Debug)]
pub struct BufferContent {
  buf: Buffer,
}

impl BufferContent {
  pub fn new(buf: Vec<u8>) -> Self {
    BufferContent {
      buf: Buffer::Bytes(buf),
    }
  }

  pub fn new_string(string: String) -> Self {
    BufferContent {
      buf: Buffer::String(string),
    }
  }
}

impl Content for BufferContent {
  fn estimate_size(&self) -> Result<usize, Diagnostic> {
    Ok(self.buf.as_bytes().len())
  }

  fn read(&self) -> Result<Vec<u8>, Diagnostic> {
    Ok(self.buf.to_vec())
  }

  fn content_hash(&self) -> Result<u128, Diagnostic> {
    Ok(xxh3_128(self.buf.as_bytes()))
  }

  fn read_string(&self) -> Result<Cow<'_, str>, Diagnostic> {
    self.buf.as_str()
  }

  fn write(&self, fs: &dyn FileSystem, path: PathId) -> Result<(), Diagnostic> {
    Ok(fs.write(path, self.buf.as_bytes())?)
  }

  fn ty(&self) -> ContentType {
    content_type!("BufferContent")
  }
}

#[derive(Debug)]
pub struct ContentWithSourceMap {
  code: Buffer,
  map: Vec<u8>,
}

impl ContentWithSourceMap {
  pub fn new(code: Vec<u8>, map: Vec<u8>) -> Self {
    ContentWithSourceMap {
      code: Buffer::Bytes(code),
      map,
    }
  }

  pub fn new_string(code: String, map: Vec<u8>) -> Self {
    ContentWithSourceMap {
      code: Buffer::String(code),
      map,
    }
  }

  pub fn source_map(&self) -> &[u8] {
    &self.map
  }
}

impl Content for ContentWithSourceMap {
  fn estimate_size(&self) -> Result<usize, Diagnostic> {
    Ok(self.code.as_bytes().len())
  }

  fn read(&self) -> Result<Vec<u8>, Diagnostic> {
    Ok(self.code.to_vec())
  }

  fn content_hash(&self) -> Result<u128, Diagnostic> {
    // The map is written next to the code, so a map-only change (e.g. `sourcesContent`) must not
    // keep the same name.
    let mut hasher = Xxh3::new();
    let code = self.code.as_bytes();
    hasher.update(&(code.len() as u64).to_le_bytes());
    hasher.update(code);
    hasher.update(&self.map);
    Ok(hasher.digest128())
  }

  fn read_string(&self) -> Result<Cow<'
```

### Core Architecture Module: `crates/core/src/context.rs`
```
use std::sync::Arc;

use crate::{
  Dependency, DependencyResolution, DiagnosticList, FileSystem, ParcelOptions, Resolver,
  Transformer, config::PipelineMap, resolver::resolve,
};

/// What a transformer or resolver plugin can reach while it runs.
///
/// `fs` is the per-request file system: any files a plugin reads through it (config or sidecar
/// files, `package.json`s, existence checks, globs, ...) are recorded as invalidations, so a change
/// to any of them re-runs the request. Read through `fs` rather than `options.input_fs` so this
/// tracking applies. Read an asset's own source through `asset.content`, not `fs`.
///
/// [`resolve`](Self::resolve) runs a dependency through the configured resolver plugins, the same
/// way the dependencies a transformer adds are resolved.
pub struct PluginContext<'a> {
  pub options: &'a ParcelOptions,
  pub fs: &'a Arc<dyn FileSystem>,
  /// The resolvers still available to this plugin. A resolver only sees those after itself, so
  /// that resolving from inside a resolver cannot recurse back into it.
  resolvers: &'a [Arc<dyn Resolver>],
  /// Named pipelines are recognized in specifiers (e.g. `url:./foo.png`) only when some
  /// transformer declares them.
  transformers: Option<&'a PipelineMap<dyn Transformer>>,
}

impl<'a> PluginContext<'a> {
  /// A context with no resolvers, for calling a plugin outside of a build, e.g. in tests.
  /// [`resolve`](Self::resolve) fails for every dependency.
  pub fn new(options: &'a ParcelOptions, fs: &'a Arc<dyn FileSystem>) -> Self {
    PluginContext {
      options,
      fs,
      resolvers: &[],
      transformers: None,
    }
  }

  /// Resolves through `resolvers`, recognizing the named pipelines `transformers` declares.
  pub fn with_resolvers(
    mut self,
    resolvers: &'a [Arc<dyn Resolver>],
    transformers: &'a PipelineMap<dyn Transformer>,
  ) -> Self {
    self.resolvers = resolvers;
    self.transformers = Some(transformers);
    self
  }

  /// Resolves `dep` with the configured resolver plugins.
  ///
  /// Every file probed along the way is read through [`fs`](Self::fs), so it invalidates the
  /// request the plugin is running for.
  pub fn resolve(&self, dep: &Dependency) -> Result<DependencyResolution, DiagnosticList> {
    resolve(dep, self)
  }

  pub(crate) fn resolvers(&self) -> &'a [Arc<dyn Resolver>] {
    self.resolvers
  }

  pub(crate) fn transformers(&self) -> Option<&'a PipelineMap<dyn Transformer>> {
    self.transformers
  }

  /// The context for the resolver at `index` in [`resolvers`](Self::resolvers): the same, but
  /// with only the resolvers after it.
  pub(crate) fn for_resolver(&self, index: usize) -> PluginContext<'a> {
    PluginContext {
      options: self.options,
      fs: self.fs,
      resolvers: &self.resolvers[index + 1..],
      transformers: self.transformers,
    }
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #10404** (2026-11-29): **Fix panic on re-exported string literal export names**
  *Symptoms*: # ↪️ Pull Request  Closes #10383.  Re-exporting a string literal export name from another module (`export { "a b" } from './m.js'`, ES2022 arbitrary module namespace names) crashed the JS transformer with `internal error: entered unreachable code` at `crates/js/src/transformer/utils.rs:122`.  `Collect::visit_named_export` called `match_export_name_ident(&named.orig)` for every named export specifier. That helper assumes `orig` is an `Ident`, which is only guaranteed when the export has no `from` source. With a source, `orig` can be a `Str`.  The fix reads `orig` with `match_export_name` when the export has a source (the name is only used as the imported specifier there), and keeps the `Ident` path for `export {foo};`, including the `import {foo} from "x"; export {foo};` re-export case. `modules.rs` already only calls `match_export_name_ident` when `src` is `None`, so it is unchanged.  This targets `v3`. The `v2` branch has the same call in `packages/transformers/js/core/src/collect.rs` (and `hoist.rs` handles re-exports separately), so 2.x would need its own change; I have not touched `v2` here.  ## 💻 Examples  ```js // index.js export { "a b" } from './other'; export { "a b" as c } from './other'; export { foo as "x y" } from './other';  // other.js const value = 'value'; export { value as "a b" }; export const foo = 'foo'; ```  Before: the build aborts with the panic above. After: the entry exports `{"a b": "value", c: "value", "x y": "foo"}` in both development and produc

- **Issue #10403** (2026-11-29): **v3: Reduce bundle sizes**
  *Symptoms*: Reduces Parcel 3 bundle sizes in a number of ways, up to 38% on some benchmarks. These optimizations often produce smaller bundles with brotli compression than bundlers with scope hoisting.  * **Inner module tree shaking** – tracks exports to imports within a module so that if the imported module is side effect free, it can be skipped when the export that uses it is unused. Currently only supported for function exports. * **Short asset ids** – 4 character  base 62 ids for modules in optimized bundles, expanded when there are hash collisions. * **Numeric ids for modules only used in one bundle** – Only some modules need to be exported from a bundle so they can be used by other bundles. Other modules are only needed locally. These get numeric ids which compress much better with brotli than the public base 62 strings. In addition, since a module's dependencies are usually adjacent to a module, the require calls are written as relative indices, so `r(1)` refers to the module after this one. This improves repetition. * **Inlined ESM helpers** – helpers for exports and CJS interop are inlined into the bundle so they can be called directly rather than required in every module. * **Tree shake ESM interop** – When an ESM module imports another ESM module, we can eliminate the code to define and read the `__esModule` flag. * **Runtime only in context roots** – the bundle runtime is only added to context roots rather than every bundle. Async bundles reuse the existing runtime on 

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

### Incident Patch 1: `6323bc8b` (2026-11-29)
**Commit Message**: Fix panic on re-exported string literal export names (#10404)

**File**: `crates/js/src/transformer/collect.rs` (modified, +72/-12)
```diff
@@ -547,18 +547,22 @@ impl Visit for Collect {
             Some(exported) => match_export_name(exported),
             None => match_export_name(&named.orig),
           };
-          let orig = match_export_name_ident(&named.orig);
-          let is_reexport = if source.is_none() {
-            // import {foo} from "xyz";
-            // export {foo};
-            self.imports.get(&id!(orig))
-          } else {
-            None
-          };
-          let (source, specifier) = if let Some(reexport) = is_reexport {
-            (Some(reexport.source.clone()), reexport.specifier.clone())
-          } else {
-            (source, orig.sym.clone())
+          let (source, specifier) = match source {
+            // export {foo} from "xyz";
+            // export {"a b"} from "xyz";
+            // `orig` can be a string literal here, so read it as an export name.
+            Some(source) => (Some(source), match_export_name(&named.orig).0),
+            None => {
+              // Without a source, `orig` is always an Ident.
+              let orig = match_export_name_ident(&named.orig);
+              if let Some(reexport) = self.imports.get(&id!(orig)) {
+                // import {foo} from "xyz";
+                // export {foo};
+                (Some(reexport.source.clone()), reexport.specifier.clone())
+              } else {
+                (None, orig.sym.clone())
+              }
+            }
           };
           self.exports.insert(
             exported.0.clone(),
@@ -1548,6 +1552,32 @@ mod tests {
       .collect()
   }
 
+  /// The (exported, source, imported) triples a module re-exports from its dependencies.
+  fn reexported_symbols(code: &str) -> Vec<(String, String, String)> {
+    let (_, symbols) = run_with_transformation(code, |context, module| {
+      let mut collect = Collect::new(
+        context.unresolved_mark,
+        Mark::fresh(Mark::root()),
+        false,
+        true,
+      );
+      module.visit_with(&mut collect);
+      let sources: Vec<JsWord> = vec!["a".into(), "b".into()];
+      collect.into_symbols(|source| sources.iter().position(|s| s == source).unwrap() as u32)
+    });
+    symbols
+      .indirect
+      .iter()
+      .map(|symbol| {
+        (
+          symbol.exported.as_str().to_string(),
+          ["a", "b"][symbol.dep_index as usize].to_string(),
+          symbol.imported.as_str().to_string(),
+        )
+      })
+      .collect()
+  }
+
   fn pairs(pairs: &[(&str, &str)]) -> Vec<(String, String)> {
     pairs
       .iter()
@@ -1706,6 +1736,28 @@ mod tests {
     }
   }
 
+  #[test]
+  fn reexport_string_literal_name() {
+    let triples = |items: &[(&str, &str, &str)]| -> Vec<(String, String, String)> {
+      items
+        .iter()
+        .map(|(e, s, i)| (e.to_string(), s.to_string(), i.to_string()))
+        .collect()
+    };
+    assert_eq!(
+      reexported_symbols("export { \"a b\" } from 'a';"),
+      triples(&[("a b", "a", "a b")])
+    );
+    assert_eq!(
+      reexported_symbols("export { \"a b\" as c, \"d\" as \"e f\" } from 'a';"),
+      triples(&[("c", "a", "a b"), ("e f", "a", "d")])
+    );
+    assert_eq!(
+      reexported_symbols("export { foo as \"x y\" } from 'b';"),
+      triples(&[("x y", "b", "foo")])
+    );
+  }
+
   /// The exports each owned import is owned by, by imported name.
   fn import_owners(code: &str) -> Vec<(String, Vec<String>)> {
     let (_, symbols) = run_with_transformation(code, |context, module| {
@@ -2003,6 +2055,14 @@ mod tests {
     );
   }
 
+  #[test]
+  fn reexport_of_import() {
+    assert_eq!(
+      reexported_symbols("import { foo } from 'a'; export { foo as bar };"),
+      vec![("bar".to_string(), "a".to_string(), "foo".to_string())]
+    );
+  }
+
   #[test]
   fn this_in_a_function_is_not_a_self_reference() {
     assert_eq!(
```

**File**: `crates/parcel/tests/fixtures/esm/js-export-string-name/index.js` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+export { "a b" } from './other';
+export { "a b" as c } from './other';
+export { foo as "x y" } from './other';
```

**File**: `crates/parcel/tests/fixtures/esm/js-export-string-name/other.js` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+const value = 'value';
+export { value as "a b" };
+export const foo = 'foo';
```

**File**: `crates/parcel/tests/fixtures/esm/js-export-string-name/test.json` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+[
+  {
+    "description": "should re-export string literal export names",
+    "input": "index.js",
+    "output": {
+      "a b": "value",
+      "c": "value",
+      "x y": "foo"
+    }
+  },
+  {
+    "description": "should re-export string literal export names with scope hoisting",
+    "input": "index.js",
+    "options": {
+      "mode": "production"
+    },
+    "output": {
+      "a b": "value",
+      "c": "value",
+      "x y": "foo"
+    }
+  }
+]
```

#### Recent Merged Pull Requests:
- **PR #10404** (2026-11-29): Fix panic on re-exported string literal export names (@O1sumitkumar)
- **PR #10403** (2026-11-29): v3: Reduce bundle sizes (@devongovett)
- **PR #10401** (closed): Add an opt-out for generated import maps (@Mubelotix)
- **PR #10400** (2026-11-18): Add config and options to native plugin init, and support multiple diagnostics (@devongovett)
- **PR #10399** (2026-11-17): Add markdown transformer, html includes and macros, and custom namer rules (@devongovett)
- **PR #10393** (2026-11-11): Improve v3 performance (@devongovett)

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

## X. panic on re-exported string literal export names

**RULE**:
When implementing operations in `crates/js/src/transformer/collect.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in parcel-bundler/parcel. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6323bc8b`: panic on re-exported string literal export names. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/js/src/transformer/collect.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
          let (source, specifier) = match source {
            // export {foo} from "xyz";
            // export {"a b"} from "xyz";
            // `orig` can be a string literal here, so read it as an export name.
            Some(source) => (Some(source), match_export_name(&named.orig).0),
            None => {
              // Without a source, `orig` is always an Ident.
              let orig = match_export_name_ident(&named.orig);
              if let Some(reexport) = self.imports.get(&id!(orig)) {
                // import {foo} from "xyz";
                // export {foo};
                (Some(reexport.source.clone()), reexport.specifier.clone())
              } else {
                (None, orig.sym.clone())
              }
            }
  /// The (exported, source, imported) triples a module re-exports from its dependencies.
  fn reexported_symbols(code: &str) -> Vec<(String, String, String)> {
    let (_, symbols) = run_with_transformation(code, |context, module| {
      let mut collect = Collect::new(
        context.unresolved_mark,
        Mark::fresh(Mark::root()),
        false,
        true,
      );
      module.visit_with(&mut collect);
      let sources: Vec<JsWo
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
          let orig = match_export_name_ident(&named.orig);
          let is_reexport = if source.is_none() {
            // import {foo} from "xyz";
            // export {foo};
            self.imports.get(&id!(orig))
          } else {
            None
          };
          let (source, specifier) = if let Some(reexport) = is_reexport {
            (Some(reexport.source.clone()), reexport.specifier.clone())
          } else {
            (source, orig.sym.clone())
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6323bc8b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
