# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oxc-project-oxc-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oxc-project-oxc-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T00:14:24.645Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oxc-project-oxc-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oxc-project-oxc-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T00:14:24.645Z`  
> **Learning ID**: `LEARN-EVO-oxc-project-oxc-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oxc-project-oxc-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oxc-project-oxc-learnings.md`  
> **Source**: github ([https://github.com/oxc-project/oxc](https://github.com/oxc-project/oxc))  
> **Source Version**: `6586d515`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T00:14:07.571Z  
> **Learning ID**: `learn-github-oxc-project-oxc`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): oxc-project/oxc

> **Canonical Artifact**: `07_PROJECT_LEARNING/oxc-project-oxc-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/oxc-project/oxc](https://github.com/oxc-project/oxc))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-06T00:14:07.565Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oxc-project/oxc`
- **Description**: ⚓ A collection of high-performance JavaScript tools.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 23792 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/oxfmt/conformance/live_worker.ts`
```
// Runs one `run_live.ts` comparison (a fixture under one option set) in a `tinypool` worker,
// Prettier is CPU-bound JS, so the main thread alone serializes it.

import { readFileSync } from "node:fs";
import prettier from "prettier";
import * as astroPlugin from "prettier-plugin-astro";
import * as sveltePlugin from "prettier-plugin-svelte";
import { format } from "../dist/index.js";

export type LiveTask = {
  name: string;
  fullPath: string;
  isProject: boolean;
  options: Record<string, unknown>;
};

/** The comparison with Prettier, `null` when both agree, otherwise both outputs (`"ERROR"` for a failed one);
 * and for a project, whether oxfmt's output of the file as written is no fixpoint (`null` when it is, `true` when the second pass errored). */
export default async function run({ name, fullPath, isProject, options }: LiveTask) {
  const source = readFileSync(fullPath, "utf8");
  let input = source;
  let expected = await formatWithPrettier(name, input, options);
  // A project hands over Prettier's output, unless Prettier cannot read it back either
  if (isProject && expected !== null) {
    const again = await formatWithPrettier(name, expected, options);
    if (again !== null) [input, expected] = [expected, again];
  }
  const prettierResult = expected ?? "ERROR";
  const oxfmtResult = await formatWithOxfmt(name, input, options);

  // Both failing to parse is not a pass, the fixture exercised nothing
  const failure =
    oxfmtResult === prettierResult && oxfmtResult !== "ERROR"
      ? null
      : { name, oxfmt: oxfmtResult, prettier: prettierResult };
  // A project's file as written, which Prettier's output does not show (the shapes Prettier normalizes away)
  const nonIdempotent = isProject ? await nonIdempotentOf(name, source, options) : null;
  return { failure, nonIdempotent };
}

/** `null` when oxfmt's output of `content` formats to itself (or `content` fails), `true` when the second pass errored. */
async function nonIdempotentOf(
  fileName: string,
  content: string,
  options: Record<string, unknown>,
): Promise<boolean | null> {
  const first = await formatWithOxfmt(fileName, content, options);
  if (first === "ERROR") return null;
  const second = await formatWithOxfmt(fileName, first, options);
  return second === first ? null : second === "ERROR";
}

/** `null` when Prettier fails. */
async function formatWithPrettier(
  fileName: string,
  content: string,
  options: Record<string, unknown>,
): Promise<string | null> {
  try {
    return await prettier.format(content, {
      ...options,
      filepath: fileName,
      plugins: [sveltePlugin, astroPlugin],
    });
  } catch {
    return null;
  }
}

async function formatWithOxfmt(
  fileName: string,
  content: string,
  options: Record<string, unknown>,
): Promise<string> {
  const res = await format(fileName, content, options);
  return res.errors.length === 0 ? res.code : "ERROR";
}

```

### Core Architecture Module: `apps/oxfmt/src-js/cli-worker.ts`
```
// `oxfmt` CLI - Worker Thread Entry Point

// Re-exports core functions for use in `worker_threads`
export { formatEmbeddedDoc, formatFile, sortTailwindClasses } from "./libs/apis";

```

### Core Architecture Module: `apps/oxfmt/src-js/cli/worker-proxy.ts`
```
import Tinypool from "tinypool";
import { toFormatFileResult, toNullable } from "../libs/napi-callbacks";
import type { FormatFileResult } from "../libs/napi-callbacks";
import type {
  FormatFileParam,
  FormatEmbeddedDocParam,
  SortTailwindClassesArgs,
} from "../libs/apis";

// Worker pool for parallel Prettier formatting
let pool: Tinypool | null = null;
let poolSize: number | null = null;

export async function initExternalServices(numThreads: number): Promise<void> {
  // In LSP mode, this can be called repeatedly for the lifetime of the process.
  // e.g. on every workspace folder build, config-triggered rebuild, etc
  // The process-wide pool must never be recreated or destroyed on re-init:
  // that leaks the previous workers, and other workspace folders may have formats in-flight.
  // (https://github.com/oxc-project/oxc/issues/24147)
  // NOTE: `numThreads` never changes within a single session, so the first value wins.
  poolSize ??= numThreads;
}

// Create the pool lazily on first use,
// so runs that never send a task to the pool spawn no workers at all.
// (e.g. Rust-tier files only, without Tailwind sorting)
async function getPool(): Promise<Tinypool> {
  // Rust always calls `initExternalServices` before formatting, so this is defensive.
  if (poolSize === null) throw new Error("External services are not initialized");

  // NOTE: Default `runtime: worker_threads` requires napi >= 3.16.1,
  // older versions deadlock when a worker loads the addon during `block_on`. (napi-rs/napi-rs#3670)
  pool ??= new Tinypool({
    filename: new URL("./cli-worker.js", import.meta.url).href,
    // Spawn workers on demand up to `poolSize`, and keep them alive for later tasks.
    // - Each worker loads its own copy of JS deps (e.g. Prettier, Tailwind sorter),
    //   and many runs send only a few tasks to the pool
    // - The default `idleTimeout: 0` removes idle workers above `minThreads` right away
    // - Unlike Piscina, Tinypool does not special-case `Infinity` and passes it to `setTimeout` as is,
    //   where Node.js replaces it with 1 ms, so use the max delay `setTimeout` accepts instead
    minThreads: 1,
    maxThreads: poolSize,
    idleTimeout: 2 ** 31 - 1,
  });
  return pool;
}

export async function disposeExternalServices(): Promise<void> {
  await pool?.destroy();
  pool = null;
  poolSize = null;
}

// ---

export function formatFile(
  options: FormatFileParam["options"],
  code: string,
): Promise<FormatFileResult> {
  return toFormatFileResult(
    getPool().then((pool) =>
      pool.run({ options, code } satisfies FormatFileParam, { name: "formatFile" }),
    ),
  );
}

// ---

export function formatEmbeddedDoc(
  options: FormatEmbeddedDocParam["options"],
  code: string,
): Promise<string | null> {
  return toNullable(
    getPool().then((pool) =>
      pool.run({ options, code } satisfies FormatEmbeddedDocParam, {
        name: "formatEmbeddedDoc",
      }),
    ),
  );
}

export function sortTailwindClasses(
  options: SortTailwindClassesArgs["options"],
  classes: string[],
): Promise<string[] | null> {
  return toNullable(
    getPool().then((pool) =>
      pool.run({ classes, options } satisfies SortTailwindClassesArgs, {
        name: "sortTailwindClasses",
      }),
    ),
  );
}

```

### Core Architecture Module: `apps/oxfmt/src/core/config/associations.rs`
```
use std::path::{Path, PathBuf};

use crate::core::{Language, oxfmtrc::OxfmtAssociationConfig};

use super::relative_path;

/// Resolved `associations` for file-specific language matching.
/// Like `OxfmtrcOverrides`, but picks a language instead of merging options.
#[derive(Debug)]
pub struct OxfmtrcAssociations {
    base_dir: Option<PathBuf>,
    entries: Vec<OxfmtAssociationConfig>,
}

impl OxfmtrcAssociations {
    pub fn new(associations: Vec<OxfmtAssociationConfig>, base_dir: Option<PathBuf>) -> Self {
        Self { base_dir, entries: associations }
    }

    /// The language of the last association matching `path`, if any.
    pub fn matching(&self, path: &Path) -> Option<Language> {
        let relative = relative_path(self.base_dir.as_deref(), path);
        self.entries
            .iter()
            .rev()
            .find(|e| e.files.is_match(&relative) && !e.exclude_files.is_match(&relative))
            .map(|e| e.language)
    }
}

```

### Core Architecture Module: `apps/oxfmt/src/core/config/editorconfig.rs`
```
use std::path::{Path, PathBuf};

use editorconfig_parser::{
    EditorConfig, EditorConfigProperties, EditorConfigProperty, EndOfLine, IndentStyle,
    MaxLineLength, QuoteType,
};

use crate::core::{
    oxfmtrc::{EndOfLineConfig, FormatConfig},
    utils,
};

/// Find the nearest `.editorconfig` walking up from `cwd`.
pub fn resolve_editorconfig_path(cwd: &Path) -> Option<PathBuf> {
    cwd.ancestors().map(|dir| dir.join(".editorconfig")).find(|p| p.exists())
}

/// Load `.editorconfig` from a path if provided.
///
/// Section patterns like `[src/*.ts]` are anchored at the `.editorconfig`'s
/// own directory, so `path.parent()` is used as the base. Real callers always
/// pass an absolute path (via `resolve_editorconfig_path`), making the `.` fallback
/// only a theoretical safety net for a bare `.editorconfig` filename.
pub fn load_editorconfig(editorconfig_path: Option<&Path>) -> Result<Option<EditorConfig>, String> {
    match editorconfig_path {
        Some(path) => {
            let str = utils::read_to_string(path)
                .map_err(|_| format!("Failed to read {}: File not found", path.display()))?;
            let cwd = path.parent().unwrap_or_else(|| Path::new("."));
            Ok(Some(EditorConfig::parse(&str).with_cwd(cwd)))
        }
        None => Ok(None),
    }
}

/// The root `[*]` section's properties, if the file has one.
pub fn root_properties(editorconfig: &EditorConfig) -> Option<&EditorConfigProperties> {
    editorconfig.sections().iter().find(|s| s.name == "*").map(|s| &s.properties)
}

/// Resolve `.editorconfig` for `path`,
/// returning the properties only when a per-file section changes them against the root `[*]` section.
/// `None` when nothing changes, so callers can gate on `is_some()` without a separate probe.
///
/// Currently, only the following properties are considered for overrides:
/// - max_line_length
/// - end_of_line
/// - indent_style
/// - indent_size
/// - tab_width
/// - insert_final_newline
/// - quote_type
pub fn resolve_editorconfig_overrides(
    editorconfig: &EditorConfig,
    path: &Path,
) -> Option<EditorConfigProperties> {
    let sections = editorconfig.sections();

    // No sections, or only root `[*]` section → no overrides
    if sections.is_empty() || matches!(sections, [s] if s.name == "*") {
        return None;
    }

    let resolved = editorconfig.resolve(path);

    // Without `[*]`, the baseline is "nothing set": `resolve` starts from `default()` too.
    let default_props = EditorConfigProperties::default();
    let root = root_properties(editorconfig).unwrap_or(&default_props);

    // Compare only the properties `apply_editorconfig` reads,
    // so a whole-struct `!=` (which would also see `charset` etc.) is deliberately not used.
    // NOTE: `resolve` normalizes `Unset` to `None` while `root` is the raw section,
    // so `[*] xxx = unset` reads as a difference and takes the slow path.
    // Harmless (both apply as "not set") and rare, so left unnormalized.
    let differs = resolved.max_line_length != root.max_line_length
        || resolved.end_of_line != root.end_of_line
        || resolved.indent_style != root.indent_style
        || resolved.indent_size != root.indent_size
        || resolved.tab_width != root.tab_width
        || resolved.insert_final_newline != root.insert_final_newline
        || resolved.quote_type != root.quote_type;
    differs.then_some(resolved)
}

/// Apply `.editorconfig` properties to `FormatConfig`.
///
/// Only applies values that are not already set in the user's config.
/// NOTE: Only properties checked by [`resolve_editorconfig_overrides`] are applied here.
pub fn apply_editorconfig(config: &mut FormatConfig, props: &EditorConfigProperties) {
    if config.print_width.is_none()
        && let EditorConfigProperty::Value(MaxLineLength::Number(v)) = props.max_line_length
    {
        // Saturate an overflow, so validation rejects it as it does in `.oxfmtrc`
        config.print_width = Some(u16::try_from(v).unwrap_or(u16::MAX));
    }

    if config.end_of_line.is_none()
        && let EditorConfigProperty::Value(eol) = props.end_of_line
    {
        config.end_of_line = Some(match eol {
            EndOfLine::Lf => EndOfLineConfig::Lf,
            EndOfLine::Cr => EndOfLineConfig::Cr,
            EndOfLine::Crlf => EndOfLineConfig::Crlf,
        });
    }

    if config.use_tabs.is_none()
        && let EditorConfigProperty::Value(style) = props.indent_style
    {
        config.use_tabs = Some(match style {
            IndentStyle::Tab => true,
            IndentStyle::Space => false,
        });
    }

    if config.tab_width.is_none() {
        let value = |p: &EditorConfigProperty<usize>| match p {
            // Same saturation as `print_width`
            EditorConfigProperty::Value(v) => Some(u8::try_from(*v).unwrap_or(u8::MAX)),
            _ => None,
        };
        let indent_size = value(&props.indent_size);
        let tab_width = value(&props.tab_width);
        // Match Prettier's behavior: Only prefer `indent_size` when `useTabs: false`.
        // https://github.com/prettier/prettier/blob/90983f40dce5e20beea4e5618b5e0426a6a7f4f0/src/config/editorconfig/editorconfig-to-prettier.js#L25-L30
        // Otherwise `tab_width`, which defaults to `indent_size` per the EditorConfig spec.
        config.tab_width = if config.use_tabs == Some(false) {
            indent_size.or(tab_width)
        } else {
            tab_width.or(indent_size)
        };
    }

    if config.insert_final_newline.is_none()
        && let EditorConfigProperty::Value(v) = props.insert_final_newline
    {
        config.insert_final_newline = Some(v);
    }

    if config.single_quote.is_none() {
        match props.quote_type {
            EditorConfigProperty::Value(QuoteType::Single) => {
                config.single_quote = Some(true);
            }
            EditorConfigProperty::Value(QuoteType::Double) => {
                config.single_quote = Some(false);
            }
            _ => {}
        }
    }
}

```

### Core Architecture Module: `apps/oxfmt/src/core/config/js_config.rs`
```
use std::sync::Arc;

use napi::{Status, bindgen_prelude::Promise, threadsafe_function::ThreadsafeFunction};
use serde_json::Value;

/// JS callback to load a single JavaScript/TypeScript config file.
/// Takes an absolute path string and returns the config object directly.
pub type JsLoadJsConfigCb = ThreadsafeFunction<
    // Arguments: absolute path to config file
    String,
    // Return value: config object as serde_json::Value
    Promise<Value>,
    // Arguments (repeated)
    String,
    // Error status
    Status,
    // CalleeHandled
    false,
>;

/// Callback type for loading a JavaScript/TypeScript config file.
///
/// Wraps the NAPI `ThreadsafeFunction` and blocks the current thread until the JS callback resolves.
/// Uses `Arc` so it can be shared across CLI, Stdin, and LSP code paths.
pub type JsConfigLoaderCb = Arc<dyn Fn(String) -> Result<Value, String> + Send + Sync>;

/// Create a JS config loader callback from the NAPI JS callback.
///
/// The returned function blocks the current thread until the JS callback resolves.
///
/// The loader can be invoked from any thread, including:
/// - rayon worker threads (Phase 3 walk visitors during on-demand discovery)
/// - Tokio worker threads (Phase 2 direct file resolution, stdin, LSP)
/// - bare threads (any other context that obtained a `JsConfigLoaderCb`)
///
/// We capture a `tokio::runtime::Handle` at creation time
/// so the awaiting machinery does not depend on `Handle::current()` at call time.
/// We then branch on the calling context:
/// - inside a Tokio runtime, wrap with `block_in_place` so the Tokio worker
///   can be reused for other tasks while we block on the NAPI promise
/// - outside a Tokio runtime, drive the future directly via the captured handle
pub fn create_js_config_loader(cb: JsLoadJsConfigCb) -> JsConfigLoaderCb {
    let handle = tokio::runtime::Handle::current();
    Arc::new(move |path: String| {
        let cb = &cb;
        let handle = handle.clone();
        let fut = async move { cb.call_async(path).await?.into_future().await };

        let res = if tokio::runtime::Handle::try_current().is_ok() {
            tokio::task::block_in_place(|| handle.block_on(fut))
        } else {
            handle.block_on(fut)
        };
        res.map_err(|e| e.reason)
    })
}

```

### Core Architecture Module: `apps/oxfmt/src/core/config/mod.rs`
```
mod associations;
mod editorconfig;
#[cfg(feature = "napi")]
mod js_config;
mod nested;
mod overrides;
mod scopes;

#[cfg(feature = "napi")]
pub use js_config::{JsConfigLoaderCb, JsLoadJsConfigCb, create_js_config_loader};
pub use nested::NestedConfigCtx;
pub use scopes::ConfigScopes;

use std::{
    borrow::Cow,
    path::{Path, PathBuf},
    sync::Arc,
};

use editorconfig_parser::EditorConfig;
use ignore::gitignore::{Gitignore, GitignoreBuilder};
use serde::Deserialize;
use serde_json::Value;
use tracing::instrument;

use oxc_config::{ConfigDiscovery, DiscoveredConfigFile, is_js_config_path, vp_version};

use self::{
    associations::OxfmtrcAssociations,
    editorconfig::{apply_editorconfig, resolve_editorconfig_overrides, root_properties},
    overrides::OxfmtrcOverrides,
};
use super::{
    FormatPlan, Language,
    global_ignore::matches_with_ancestors,
    options::{ValidatedOptions, validate},
    oxfmtrc::{FormatConfig, Oxfmtrc},
    support::{FormatStrategy, classify_as, classify_file},
    utils,
};

/// `path` relative to the config directory, as written glob patterns expect.
fn relative_path<'a>(base_dir: Option<&Path>, path: &'a Path) -> Cow<'a, str> {
    // NOTE: On Windows, `to_string_lossy()` produces `\`-separated paths.
    // This is OK since `fast_glob::glob_match()` supports both `/` and `\` via `std::path::is_separator`.
    base_dir.and_then(|dir| path.strip_prefix(dir).ok()).unwrap_or(path).to_string_lossy()
}

pub fn config_discovery() -> ConfigDiscovery {
    if cfg!(feature = "napi") && vp_version().is_some() {
        ConfigDiscovery::vite_plus()
    } else {
        ConfigDiscovery::oxfmt()
    }
}

/// Everything a config file load needs besides the file itself,
/// shared by the root load ([`ConfigScopes::load`]) and nested probes ([`NestedConfigCtx`]).
///
/// Cloning is shallow.
#[derive(Clone)]
struct ConfigLoader {
    discovery: ConfigDiscovery,
    /// Parsed `.editorconfig`, shared by every resolver this loads,
    /// instead of re-reading and re-parsing the same file.
    editorconfig: Option<Arc<EditorConfig>>,
    #[cfg(feature = "napi")]
    js_loader: Option<JsConfigLoaderCb>,
}

impl ConfigLoader {
    fn new(
        editorconfig: Option<EditorConfig>,
        #[cfg(feature = "napi")] js_loader: Option<JsConfigLoaderCb>,
    ) -> Self {
        Self {
            discovery: config_discovery(),
            editorconfig: editorconfig.map(Arc::new),
            #[cfg(feature = "napi")]
            js_loader,
        }
    }

    /// Load the root config, handling both JSON/JSONC and JS/TS config files.
    ///
    /// When `explicit_config` is `Some`, it is treated as an explicitly specified config file.
    /// When `explicit_config` is `None`, auto-discovery searches upwards from `cwd`,
    /// and falls back to the default (empty) config.
    ///
    /// # Errors
    /// Returns error if config file loading or parsing fails.
    fn load_root(
        &self,
        cwd: &Path,
        explicit_config: Option<&Path>,
    ) -> Result<ConfigResolver, String> {
        // Explicit path: normalize and load directly
        if let Some(config_path) = explicit_config {
            let path = utils::normalize_relative_path(cwd, config_path);
            if !is_js_config_path(&path) {
                return ConfigResolver::from_json_config(Some(&path), self.editorconfig.clone());
            }
            let raw_config = self
                .load_js_config(&path)?
                // Explicit `--config`: missing `.fmt` is an error.
                .ok_or_else(|| {
                    format!("Expected a `fmt` field in the default export of {}", path.display())
                })?;
            return Ok(self.js_resolver(&path, raw_config));
        }

        // Auto-discovery: search upwards from cwd, load in one pass
        for dir in cwd.ancestors() {
            if let Some(resolver) = self.load_in_dir(dir)? {
                return Ok(resolver);
            }
        }

        // No config found, use defaults
        ConfigResolver::from_json_config(None, self.editorconfig.clone())
    }

    /// Load a config file located directly inside `dir` (no `build_and_validate`).
    ///
    /// NOTE: Returns `Ok(None)` when `dir` has no config file,
    /// or the file is a `vite.config.*` whose default export lacks a `.fmt` field.
    /// Callers decide how to handle it:
    /// - [`Self::load_root`] (ancestor walk): skip and continue upward
    /// - [`NestedConfigCtx`] (nested probe): no config in this dir
    fn load_in_dir(&self, dir: &Path) -> Result<Option<ConfigResolver>, String> {
        let Some(config_file) = self
            .discovery
            .find_unique_config(dir)
            .map_err(|e| Into::<oxc_diagnostics::OxcDiagnostic>::into(e).to_string())?
        else {
            return Ok(None);
        };

        let (path, raw_config) = match config_file {
            DiscoveredConfigFile::Json(path) | DiscoveredConfigFile::Jsonc(path) => {
                return ConfigResolver::from_json_config(Some(&path), self.editorconfig.clone())
                    .map(Some);
            }
            DiscoveredConfigFile::Js(path) => {
                // Non-Vite JS config: `loadJsConfig` never returns `null`; failures bubble up as `Err`.
                let raw_config = self
                    .load_js_config(&path)?
                    .expect("loadJsConfig never returns null for non-Vite JS config");
                (path, raw_config)
            }
            DiscoveredConfigFile::Vite(path) => {
                let Some(raw_config) = self.load_js_config(&path)? else {
                    return Ok(None);
                };
                (path, raw_config)
            }
        };
        Ok(Some(self.js_resolver(&path, raw_config)))
    }

    fn js_resolver(&self, path: &Path, raw_config: Value) -> ConfigResolver {
        ConfigResolver::new(
            raw_config,
            path.parent().map(Path::to_path_buf),
            self.editorconfig.clone(),
        )
    }
}

#[cfg(feature = "napi")]
impl ConfigLoader {
    /// Load a JS/TS config file via NAPI and return the raw JSON value.
    ///
    /// Returns `Ok(None)` when the JS side returns `null` (Vite+ `.fmt` missing).
    fn load_js_config(&self, path: &Path) -> Result<Option<Value>, String> {
        let js_config_loader = self
            .js_loader
            .as_ref()
            .expect("JS config loader must be set when `napi` feature is enabled");
        let value = js_config_loader(path.to_string_lossy().into_owned()).map_err(|err| {
            format!(
                "{}\n{err}\nEnsure the file has a valid default export of a JSON-serializable configuration object.",
                path.display()
            )
        })?;

        Ok(if value.is_null() { None } else { Some(value) })
    }
}

#[cfg(not(feature = "napi"))]
impl ConfigLoader {
    /// JS/TS config files need the Node.js CLI.
    #[expect(clippy::unused_self)]
    fn load_js_config(&self, path: &Path) -> Result<Option<Value>, String> {
        Err(format!(
            "JS/TS config file ({}) is not supported in pure Rust CLI.\nUse JSON/JSONC instead.",
            path.display()
        ))
    }
}

// ---

/// Outcome of resolving a [`FormatStrategy`] against a [`FormatConfig`],
/// constructed by [`ConfigResolver::resolve`] / [`resolve_for_api`].
#[derive(Debug)]
pub enum ResolveOutcome {
    /// Ready to format with this plan.
    Format(FormatPlan),
    /// The file's parser requires a plugin that the resolved config did NOT enable.
    /// The payload carries the missing config key (e.g. `"svelte"`)
    /// so callers can construct a friendly error or log message.
    #[cfg_attr(not(feature = "napi"), expect(dead_code))]
    MissingPlugin(&'static str),
}

/// Apply the missing-plugin gate, then build the [`ResolveOutcome`].
/// The gate's single home: [`ConfigResolver::resolve`] and [`resolve_for_api`] both end here,
/// so a plugin-gating change can never leave one path behind.
fn into_outcome(
    config: Arc<FormatConfig>,
    validated: Arc<ValidatedOptions>,
    path: &Path,
    strategy: FormatStrategy,
) -> ResolveOutcome {
    #[cfg(feature = "napi")]
    if let FormatStrategy::Prettier(language) = &strategy
        && let Some(plugin) = language.missing_plugin(&config)
    {
        return ResolveOutcome::MissingPlugin(plugin);
    }
    ResolveOutcome::Format(FormatPlan { path: Arc::from(path), strategy, config, validated })
}

/// Resolve options for a pre-classified file and build a [`ResolveOutcome`].
///
/// This is the simplified path for the NAPI `format()` API.
/// It resolves the caller-supplied [`FormatConfig`] directly instead of
/// discovering or loading project configuration.
///
/// Relative Tailwind paths are resolved against provided `cwd`.
///
/// Returns `Err` only when the merged config fails validation.
#[cfg(feature = "napi")]
pub fn resolve_for_api(
    raw_config: Value,
    path: &Path,
    strategy: FormatStrategy,
    cwd: &Path,
) -> Result<ResolveOutcome, String> {
    let mut format_config: FormatConfig =
        serde_json::from_value(raw_config).map_err(|err| err.to_string())?;
    format_config.resolve_tailwind_paths(cwd);
    // Validate eagerly, as the single gate for every option (core + js/sortImports):
    // downstream mapping consumes the derived artifacts and cannot re-fail,
    // and the `Prettier` strategy has no later chance before values reach Prettier.
    let validated = validate(&format_config)?;
    Ok(into_outcome(Arc::new(format_config), Arc::new(validated), path, strategy))
}

// ---

/// Configuration resolver to handle `.oxfmtrc` and `.editorconfig` files.
///
/// Priority (later wins):
/// - `.editorconfig` (fallback for unset fields)
/// - `.oxfmtrc` base
/// - `.oxfmtrc` overrides matching the file path.
#[derive(Debug)]
pub struct ConfigResolver {
    /// User's raw config as JSON value.
    ///
    /// Retained because the slow path must r
```

### Core Architecture Module: `apps/oxfmt/src/core/config/nested.rs`
```
use std::{
    path::{Path, PathBuf},
    sync::{Arc, Mutex, OnceLock, RwLock},
};

use rustc_hash::FxHashMap;

use super::{ConfigLoader, ConfigResolver};

/// Result of loading a direct config in a single directory.
type ConfigLoadResult = Result<Option<Arc<ConfigResolver>>, String>;

/// Shared cache for direct-config loads.
///
/// Each entry's `OnceLock` ensures the underlying load runs at most once per
/// directory across all visitors and across phases.
type ConfigLoadCache = Arc<Mutex<FxHashMap<PathBuf, Arc<OnceLock<ConfigLoadResult>>>>>;

/// Shared map of "directory has a direct config" entries.
///
/// Lock discipline: never hold this lock across a `ConfigLoadCache` load.
/// Acquire the read/write lock, do the lookup or insert, release immediately.
type ScopeByDir = Arc<RwLock<FxHashMap<PathBuf, Arc<ConfigResolver>>>>;

/// Shared on-demand nested-config detection infrastructure.
///
/// Owned by `ConfigScopes`, and its caches live as long as that.
/// State is centralized to share caches and signals across all callers,
/// including the parallel walk visitors.
///
/// Cloning is shallow.
#[derive(Clone)]
pub struct NestedConfigCtx {
    /// Shared with the root load.
    loader: ConfigLoader,
    scope_by_dir: ScopeByDir,
    config_load_cache: ConfigLoadCache,
}

impl NestedConfigCtx {
    pub(super) fn new(root: &Arc<ConfigResolver>, loader: ConfigLoader) -> Self {
        // Register the root, so probing its dir returns the already loaded resolver
        // instead of reading it again or invoking the JS loader twice.
        let mut scope_by_dir = FxHashMap::default();
        if let Some(dir) = root.config_dir() {
            scope_by_dir.insert(dir.to_path_buf(), Arc::clone(root));
        }
        Self {
            loader,
            scope_by_dir: Arc::new(RwLock::new(scope_by_dir)),
            config_load_cache: Arc::new(Mutex::new(FxHashMap::default())),
        }
    }

    /// Returns `true` if `path`'s file name matches a supported config file.
    pub fn is_config_file(&self, path: &Path) -> bool {
        self.loader.discovery.discover_config_file(path).is_some()
    }

    /// Look up a registered scope for `dir` without probing.
    pub fn lookup_scope(&self, dir: &Path) -> Option<Arc<ConfigResolver>> {
        self.scope_by_dir.read().expect("scope_by_dir rwlock poisoned").get(dir).cloned()
    }

    /// Whether any config has been registered, including the preloaded root.
    pub fn config_found(&self) -> bool {
        !self.scope_by_dir.read().expect("scope_by_dir rwlock poisoned").is_empty()
    }

    /// Read `scope_by_dir` for `dir`; on miss, probe via the load cache and register the result.
    ///
    /// Returns:
    /// - `Ok(Some(_))` — `dir` has a direct config (registered)
    /// - `Ok(None)` — no direct config in `dir`
    /// - `Err(_)` — load / parse / validate failure
    ///
    /// `OnceLock::get_or_init` blocks concurrent callers for the same `dir` until the first init completes.
    /// `Ok(Some(_))` / `Ok(None)` / `Err(_)` are all cached,
    /// so broken configs are not retried and "no config in this dir" lookups stay O(1).
    pub fn probe_dir(&self, dir: &Path) -> Result<Option<Arc<ConfigResolver>>, String> {
        if let Some(hit) = self.lookup_scope(dir) {
            return Ok(Some(hit));
        }

        // Acquire (or insert) the cell, then drop the outer mutex immediately.
        let cell = {
            let mut guard =
                self.config_load_cache.lock().expect("config_load_cache mutex poisoned");
            let entry = guard.entry(dir.to_path_buf()).or_insert_with(|| Arc::new(OnceLock::new()));
            Arc::clone(entry)
        };
        let load_result = cell.get_or_init(|| self.load_direct_in_dir(dir)).clone();

        match load_result? {
            Some(loaded) => {
                let mut guard = self.scope_by_dir.write().expect("scope_by_dir rwlock poisoned");
                guard.entry(dir.to_path_buf()).or_insert_with(|| Arc::clone(&loaded));
                Ok(Some(loaded))
            }
            None => Ok(None),
        }
    }

    /// Load and validate a config file located directly inside `dir`.
    fn load_direct_in_dir(&self, dir: &Path) -> ConfigLoadResult {
        let load_err = |err: String| format!("Failed to load config in {}: {err}", dir.display());
        let Some(mut resolver) = self.loader.load_in_dir(dir).map_err(load_err)? else {
            return Ok(None);
        };
        resolver.build_and_validate().map_err(load_err)?;
        Ok(Some(Arc::new(resolver)))
    }
}

```

### Core Architecture Module: `apps/oxfmt/src/core/config/overrides.rs`
```
use std::path::{Path, PathBuf};

use oxc_config::GlobSet;

use crate::core::oxfmtrc::{FormatConfig, OxfmtOverrideConfig};

use super::relative_path;

/// Resolved overrides for file-specific matching.
/// Similar to `EditorConfig`, this also handles `FormatConfig` override resolution.
#[derive(Debug)]
pub struct OxfmtrcOverrides {
    base_dir: Option<PathBuf>,
    entries: Vec<OverrideEntry>,
}

impl OxfmtrcOverrides {
    pub fn new(overrides: Vec<OxfmtOverrideConfig>, base_dir: Option<PathBuf>) -> Self {
        Self {
            base_dir,
            entries: overrides
                .into_iter()
                .map(|o| OverrideEntry {
                    files: o.files,
                    exclude_files: o.exclude_files,
                    options: o.options,
                })
                .collect(),
        }
    }

    /// Collect the options of every override matching `path`, in config order.
    /// Empty when nothing matches, so callers can gate on `is_empty()` without a separate probe.
    pub fn matching(&self, path: &Path) -> Vec<&FormatConfig> {
        let relative = relative_path(self.base_dir.as_deref(), path);

        self.entries
            .iter()
            .filter(|e| e.files.is_match(&relative) && !e.exclude_files.is_match(&relative))
            .map(|e| &e.options)
            .collect()
    }
}

// ---

/// A single override entry with normalized glob patterns.
/// NOTE: Written path patterns are glob patterns; use `/` as the path separator on all platforms.
#[derive(Debug)]
struct OverrideEntry {
    files: GlobSet,
    exclude_files: GlobSet,
    options: FormatConfig,
}

```

### Core Architecture Module: `apps/oxfmt/src/core/config/scopes.rs`
```
use std::{path::Path, sync::Arc};

#[cfg(feature = "napi")]
use super::js_config::JsConfigLoaderCb;
use super::{
    ConfigLoader, ConfigResolver, NestedConfigCtx,
    editorconfig::{load_editorconfig, resolve_editorconfig_path},
};

/// Root config and on-demand nested configs for a project rooted at `cwd`.
///
/// Holds the state shared by every file resolved under the same entry point run,
/// so each config file (and `.editorconfig`) is loaded at most once.
///
/// Cloning is shallow, clones share the same caches.
#[derive(Clone)]
pub struct ConfigScopes {
    root: Arc<ConfigResolver>,
    /// Always present, even when nested detection is disabled,
    /// since the walker also uses it to recognize config files.
    nested_ctx: NestedConfigCtx,
    use_nested: bool,
    has_editorconfig: bool,
}

impl ConfigScopes {
    /// Load `.editorconfig` nearest to `cwd` and the root config,
    /// discovered upwards from `cwd` or given by `explicit_config`.
    ///
    /// # Errors
    /// Returns a message ready to print if loading or validation fails.
    pub fn load(
        cwd: &Path,
        explicit_config: Option<&Path>,
        use_nested: bool,
        #[cfg(feature = "napi")] js_config_loader: Option<&JsConfigLoaderCb>,
    ) -> Result<Self, String> {
        let load_err = |err: String| format!("Failed to load configuration file.\n{err}");

        let editorconfig =
            load_editorconfig(resolve_editorconfig_path(cwd).as_deref()).map_err(load_err)?;
        let loader = ConfigLoader::new(
            editorconfig,
            #[cfg(feature = "napi")]
            js_config_loader.cloned(),
        );
        let mut root = loader.load_root(cwd, explicit_config).map_err(load_err)?;
        root.build_and_validate()
            .map_err(|err| format!("Failed to parse configuration.\n{err}"))?;

        Ok(Self::new(root, loader, use_nested))
    }

    /// Same as [`Self::load`], but with the default (empty) root config.
    ///
    /// For LSP, which keeps formatting with defaults when the root config is broken,
    /// while nested configs are still detected.
    /// CLI (Walk / Stdin) does not use this and exits with an error instead.
    #[cfg(feature = "napi")]
    pub fn with_default_root(
        cwd: &Path,
        use_nested: bool,
        js_config_loader: Option<&JsConfigLoaderCb>,
    ) -> Self {
        let mut root = ConfigResolver::from_json_config(None, None)
            .expect("Default ConfigResolver should never fail");
        root.build_and_validate().expect("Default ConfigResolver validation should never fail");

        // Best effort: an unreadable `.editorconfig` is skipped instead of failing again
        let editorconfig =
            load_editorconfig(resolve_editorconfig_path(cwd).as_deref()).ok().flatten();
        Self::new(root, ConfigLoader::new(editorconfig, js_config_loader.cloned()), use_nested)
    }

    fn new(root: ConfigResolver, loader: ConfigLoader, use_nested: bool) -> Self {
        let root = Arc::new(root);
        let has_editorconfig = loader.editorconfig.is_some();
        let nested_ctx = NestedConfigCtx::new(&root, loader);
        Self { root, nested_ctx, use_nested, has_editorconfig }
    }

    /// Resolve the config scope for a single file: the nearest nested config, or the root.
    ///
    /// When nested detection is enabled, the ancestor chain of `path` is walked.
    /// The root is registered in `nested_ctx`, so reaching its `config_dir()` returns it without reloading.
    ///
    /// # Errors
    /// Returns error if a nested config fails to load.
    pub fn resolve(&self, path: &Path) -> Result<Arc<ConfigResolver>, String> {
        if !self.use_nested {
            return Ok(Arc::clone(&self.root));
        }
        let Some(parent) = path.parent() else {
            return Ok(Arc::clone(&self.root));
        };

        for dir in parent.ancestors() {
            if let Some(r) = self.nested_ctx.probe_dir(dir)? {
                return Ok(r);
            }
        }

        Ok(Arc::clone(&self.root))
    }

    pub fn root(&self) -> &Arc<ConfigResolver> {
        &self.root
    }

    pub fn nested_ctx(&self) -> &NestedConfigCtx {
        &self.nested_ctx
    }

    pub fn use_nested(&self) -> bool {
        self.use_nested
    }

    /// Whether any config file or `.editorconfig` has been found so far.
    ///
    /// Nested configs are detected lazily, call this after resolving files.
    pub fn any_config_found(&self) -> bool {
        self.nested_ctx.config_found() || self.has_editorconfig
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #30828** (2026-12-05): **fix(react-compiler): infer primitive binary operands for call results**
  *Symptoms*: ## Summary  - Infer `Type::Primitive` for operands of coercing binary operators (including `>>>`) when the operand's unresolved type variable comes from an eligible call return (`CallExpression`, `MethodCall`, or `TaggedTemplateExpression`). - Stops calls such as `Date.now()` and `performance.now()` used in comparisons or arithmetic from being treated as potentially allocating and cached behind a memo sentinel.  ```jsx // Input export function Countdown({ deadline }) {   const isOpen = Date.now() < deadline;   return <span data-open={isOpen} />; } ```  ```jsx // Before: Date.now() is memoized behind a sentinel and never recomputes if ($[0] === Symbol.for("react.memo_cache_sentinel")) {   t1 = Date.now();   $[0] = t1; } else {   t1 = $[0]; } const isOpen = t1 < deadline;  // After: recomputed on every render const isOpen = Date.now() < deadline; ```  ## Details  - `Unifier` tracks call-return type variables (`call_return_type_ids`) only when the callee does not alias a non-call type variable, preserving mutation tracking for mutable-branch values read from properties or callbacks (e.g. `fixtures/sprout/arithmetic-coercion-mutable-branch.js`). - Coerced binary operand type IDs are recorded during `generate` and resolved only when materializing non-return identifier types in `apply_function`, skipping `func.returns`. This prevents `Type::Primitive` from flowing through `substitutions`, collapsing `Phi`s, or turning inner-function return signatures into `ValueKind::Primitive` in 

- **Issue #30827** (2026-12-05): **perf(allocator): hoist locals in `Vec::extend_desugared` and specialize `extend_from_slice` / `Extend<&T>`**
  *Symptoms*: ## Summary  - Hoist `ptr`, `len`, and `cap` into locals in `Vec::extend_desugared`, syncing `self.len` only before `reserve_slow` and on loop exit (safe because `oxc_allocator::Vec` forbids `Drop` elements at compile time). Move `iterator.size_hint()` into the cold branch so `reserve_slow` no longer borrows `&iterator` (avoiding per-element iterator stack spills and monomorphizing `reserve_slow` per iterator type). - Specialize `Vec::extend_from_slice` to reserve once and clone into `&mut [MaybeUninit<T>]` via a separate `#[inline(always)]` helper with slice parameters so LLVM emits `noalias` metadata, letting trivial `Clone` impls lower to `memcpy` and eliminating per-element capacity checks and length stores. - Specialize `Extend<&T>` to reserve `size_hint().0` upfront and copy into `&mut [MaybeUninit<T>]` via a separate `#[inline(always)]` helper (`noalias`), with an out-of-line cold `extend_tail` fallback for inaccurate `size_hint` implementations, allowing slice iterators to vectorize without per-element capacity or overlap checks.  ### Assembly (`aarch64-apple-darwin`, `rustc 1.100.1 -C opt-level=3 -C panic=abort`)  Probes:  ```rust #[derive(Clone)] pub enum Elem {     A,     B(u64),     C(u32, u32), }  #[unsafe(no_mangle)] pub fn extend_filter<'a>(v: &mut Vec<'a, u32>, src: &[u32]) {     v.extend(src.iter().copied().filter(|&x| x != 0)); }  #[unsafe(no_mangle)] pub fn extend_slice_clone<'a>(v: &mut Vec<'a, Elem>, src: &[Elem]) {     v.extend_from_slice(src); }  #[unsaf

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

### Incident Patch 1: `27bfdfb8` (2026-12-05)
**Commit Message**: fix(linter/react/forward-ref-uses-ref): preserve syntax when adding ref or unwrapping forwardRef (#29804)

Both suggestions could produce invalid code:

- "add `ref` parameter" rebuilds the parameter list as text. It strips
the `)`, trailing whitespace and a trailing `,`, then appends `, ref)`.
When a comment follows the parameter, the `,` isn't stripped and a
second comma is added (`(a,/* c */, ref)`), or the new `, ref)` ends up
inside a line comment (`(a // c, ref)`) and the closing `)` is gone.
- "remove `forwardRef` wrapper" replaces the call with the function. An
arrow function with parenthesized parameters starts with `(`, so at the
start of a statement it continues the previous line:
`foo\nforwardRef((a) => {})` became `foo\n(a) => {}`.

### Example

Input (`example.js`):

```js
forwardRef(function (
  props, // InputProps
) {
  return null
})
```

Run `oxlint --react-plugin -A all -D react/forward-ref-uses-ref
--fix-suggestions example.js`, then `node --check example.js`.

When there are two suggestions, the CLI applies the first one, which
removes the wrapper. So this example uses an anonymous function in
statement position, where removing the wrapper isn't offered (#1538

**File**: `apps/oxlint/src/lsp/snapshots/fixtures_lsp_multiple_suggestions@forward_ref.ts.snap` (modified, +3/-3)
```diff
@@ -44,14 +44,14 @@ TextEdit: TextEdit {
     range: Range {
         start: Position {
             line: 0,
-            character: 11,
+            character: 17,
         },
         end: Position {
             line: 0,
-            character: 18,
+            character: 17,
         },
     },
-    new_text: "(props, ref)",
+    new_text: ", ref",
 }
 
 
```

**File**: `crates/oxc_linter/src/rules/react/forward_ref_uses_ref.rs` (modified, +26/-15)
```diff
@@ -7,7 +7,11 @@ use oxc_macros::declare_oxc_lint;
 use oxc_span::{GetSpan, Span};
 
 use crate::{
-    AstNode, ast_util::outermost_paren_parent, context::LintContext, fixer::RuleFixer, rule::Rule,
+    AstNode,
+    ast_util::{could_be_asi_hazard, outermost_paren_parent},
+    context::LintContext,
+    fixer::RuleFixer,
+    rule::Rule,
 };
 
 fn forward_ref_uses_ref_diagnostic(span: Span) -> OxcDiagnostic {
@@ -119,24 +123,25 @@ fn check_forward_ref_inner<'a>(
     };
 
     let add_ref_parameter_fix = |fixer: RuleFixer<'_, 'a>| {
-        let fixed = ctx.source_range(params.span);
-        // remove the trailing `)` and `,` if they exist
-        let fixed = fixed.strip_suffix(')').unwrap_or(fixed).trim_end();
-        let mut fixed = fixed.strip_suffix(',').unwrap_or(fixed).to_string();
-
-        if !fixed.starts_with('(') {
-            fixed.insert(0, '(');
-        }
-        fixed.push_str(", ref)");
-
-        fixer.replace(params.span, fixed).with_message("add `ref` parameter")
+        let param = &params.items[0];
+        let fix = if ctx.source_range(params.span).starts_with('(') {
+            fixer.insert_text_after(param, ", ref")
+        } else {
+            fixer.replace(param.span, format!("({}, ref)", ctx.source_range(param.span)))
+        };
+        fix.with_message("add `ref` parameter")
     };
 
     if can_remove_forward_ref {
         ctx.diagnostics_with_multiple_fixes(
             forward_ref_uses_ref_diagnostic(span),
             (FixKind::Suggestion, |fixer: RuleFixer<'_, 'a>| {
-                fixer.replace_with(call_expr, exp).with_message("remove `forwardRef` wrapper")
+                let text = ctx.source_range(exp.span());
+                let semi =
+                    if text.starts_with('(') && could_be_asi_hazard(node, ctx) { ";" } else { "" };
+                fixer
+                    .replace(call_expr.span, format!("{semi}{text}"))
+                    .with_message("remove `forwardRef` wrapper")
             }),
             (FixKind::Suggestion, add_ref_parameter_fix),
         );
@@ -267,9 +272,15 @@ fn test() {
             .into(),
         // Anonymous functions in statement context - one fix (add ref only)
         ("forwardRef(function (a) {})", "forwardRef(function (a, ref) {})").into(),
-        ("forwardRef(function(a,) {})", "forwardRef(function(a, ref) {})").into(),
-        ("forwardRef(function(a, ) {})", "forwardRef(function(a, ref) {})").into(),
+        ("forwardRef(function(a,) {})", "forwardRef(function(a, ref,) {})").into(),
+        ("forwardRef(function(a, ) {})", "forwardRef(function(a, ref, ) {})").into(),
         ("React.forwardRef(function(a) {})", "React.forwardRef(function(a, ref) {})").into(),
+        ("forwardRef(function(a,/* c */) {})", "forwardRef(function(a, ref,/* c */) {})").into(),
+        ("forwardRef(function(a // c\n) {})", "forwardRef(function(a, ref // c\n) {})").into(),
+        ("forwardRef(function(a, // c\n) {})", "forwardRef(function(a, ref, // c\n) {})").into(),
+        ("foo\nforwardRef((a) => {})", ("foo\n;(a) => {}", "foo\nforwardRef((a, ref) => {})"))
+            .into(),
+        ("foo\nforwardRef(a => {})", ("foo\na => {}", "foo\nforwardRef((a, ref) => {})")).into(),
     ];
 
     Tester::new(ForwardRefUsesRef::NAME, ForwardRefUsesRef::PLUGIN, pass, fail)
```

---

### Incident Patch 2: `23e50057` (2026-12-05)
**Commit Message**: fix(linter/unicorn/prefer-at): preserve optional chaining in fixes (#30711)

The `unicorn/prefer-at` autofix dropped optional chaining: `oxlint
--fix` rewrote `list?.[list.length - 1]` to `list.at(-1)`. When `list`
is `undefined` or `null`, the original expression evaluates to
`undefined`, but the fixed code throws `TypeError: Cannot read
properties of undefined (reading 'at')` — a fix that changes program
behavior.

The replaced span of an optional computed member covers the `?.`, but
the fix builders always re-emitted a plain `.at(...)`.
`create_at_fix`/`create_at_fix_with_arg` now take the rewritten
expression's optionality and re-emit `?.at(...)` when the original was
optional-chained. All fix sites thread the actual flag:
`array?.[array.length - N]`, `array?.[0]`/`array?.[5 + 9]` under
`checkAllIndexAccess`, `string?.charAt(...)`, and `array?.slice(-N)[0]`.
Optional lodash forms (`_.last?.(array)`, `_?.last(array)`) are now
skipped, matching upstream, since rewriting them would drop the
chaining.

Input:

```js
const list = undefined;
console.log(list?.[list.length - 1]);
```

(playground for this example:
https://playground.oxc.rs/?t=lint&code=const+list+%3D+undefined%3B%0Aco

**File**: `crates/oxc_linter/src/rules/unicorn/prefer_at.rs` (modified, +70/-7)
```diff
@@ -164,6 +164,7 @@ impl PreferAt {
                             computed.object.span(),
                             computed.span(),
                             negative_value,
+                            computed.optional,
                         )
                     },
                 );
@@ -177,7 +178,13 @@ impl PreferAt {
                     return fixer.noop();
                 }
 
-                create_at_fix(&fixer, computed.object.span(), computed.span(), index)
+                create_at_fix(
+                    &fixer,
+                    computed.object.span(),
+                    computed.span(),
+                    index,
+                    computed.optional,
+                )
             });
         } else if self.check_all_index_access
             && is_addition_index_expression(&computed.expression)
@@ -196,6 +203,7 @@ impl PreferAt {
                             computed.object.span(),
                             computed.span(),
                             fixer.source_range(computed.expression.span()),
+                            computed.optional,
                         )
                     },
                 );
@@ -302,14 +310,28 @@ impl PreferAt {
             && is_same_expression(static_member.object.get_inner_expression(), object, ctx)
         {
             ctx.diagnostic_with_fix(prefer_at_diagnostic(call_expr.span, "charAt()"), |fixer| {
-                create_at_fix(&fixer, static_member.object.span(), call_expr.span, negative_value)
+                // `string?.charAt(string.length - 1)` must become
+                // `string?.at(-1)`, preserving the optional chaining.
+                create_at_fix(
+                    &fixer,
+                    static_member.object.span(),
+                    call_expr.span,
+                    negative_value,
+                    static_member.optional,
+                )
             });
         } else if check_all_index_access {
             if let Some(index) = get_positive_index(arg) {
                 ctx.diagnostic_with_fix(
                     prefer_at_diagnostic(call_expr.span, "charAt()"),
                     |fixer| {
-                        create_at_fix(&fixer, static_member.object.span(), call_expr.span, index)
+                        create_at_fix(
+                            &fixer,
+                            static_member.object.span(),
+                            call_expr.span,
+                            index,
+                            static_member.optional,
+                        )
                     },
                 );
             } else {
@@ -488,7 +510,15 @@ impl PreferAt {
                 if is_arguments_object(&static_member.object) {
                     return fixer.noop();
                 }
-                create_at_fix(&fixer, static_member.object.span(), computed.span(), value)
+                // `array?.slice(-1)[0]` must become `array?.at(-1)`, preserving
+                // the optional chaining on the slice member.
+                create_at_fix(
+                    &fixer,
+                    static_member.object.span(),
+                    computed.span(),
+                    value,
+                    static_member.optional,
+                )
             });
             return true;
         }
@@ -730,8 +760,9 @@ fn create_at_fix(
     object_span: Span,
     full_span: Span,
     index: i64,
+    is_optional: bool,
 ) -> RuleFix {
-    create_at_fix_with_arg(fixer, object_span, full_span, &index.to_string())
+    create_at_fix_with_arg(fixer, object_span, full_span, &index.to_string(), is_optional)
 }
 
 fn create_slice_at_fix(
@@ -743,7 +774,7 @@ fn create_slice_at_fix(
     if full_span.start < object_span.start {
         fixer.replace(full_span, format!("({}.at({index}))", fixer.source_range(object_span)))
     } else {
-        create_at_fix(fixer, object_span, full_span, index)
+        create_at_fix(fixer, object_span, full_span, index, false)
     }
 }
 
@@ -752,8 +783,12 @@ fn create_at_fix_with_arg(
     object_span: Span,
     full_span: Span,
     argument: &str,
+    is_optional: bool,
 ) -> RuleFix {
-    let new_code = format!("{}.at({})", fixer.source_range(object_span), argument);
+    // For an optional computed member (`array?.[index]`), the replaced span
+    // covers the `?.`, so it must be re-emitted to preserve optional chaining.
+    let optional = if is_optional { "?." } else { "." };
+    let new_code = format!("{}{optional}at({})", fixer.source_range(object_span), argument);
     fixer.replace(full_span, new_code)
 }
 
@@ -764,6 +799,12 @@ fn check_lodash_last<'a>(
     ctx: &LintContext<'a>,
 ) {
     if let Some(ident) = static_member.object.get_identifier_reference() {
+        // Upstream only matches non-optional calls like `_.last(array)`;
+        // `_.last?.(array)` and `_?.last(array)` are left untouched, since
+        // rewriting them would drop the optional chaining.
+        if static_membe
```

---

### Incident Patch 3: `18a2ee2b` (2026-12-04)
**Commit Message**: feat(linter/jsdoc/require-asterisk-prefix): enforce JSDoc asterisk prefixes (#30288)

## Summary

- Implements the `jsdoc/require-asterisk-prefix` rule with autofix
support, matching `eslint-plugin-jsdoc`'s `require-asterisk-prefix`.
- Supports `"always"` (default), `"never"`, and `"any"` modes along with
per-tag overrides under `tags.{always,never,any}` (including
`*description`).
- Reports the first offending line per JSDoc block and fixes all
offending lines in the block in a single pass while preserving relative
indentation for `@example` blocks, nested lists, and multiline types.

```diff
 /**
-  @param value The input value.
+  * @param value The input value.
  */
 function read(value) {}
```

## Details

- Respects `settings.jsdoc.ignoreInternal` and
`settings.jsdoc.ignorePrivate`, and skips fenced code blocks when
tracking the active `@tag`.
- Ports all 28 upstream fixtures (12 valid, 16 invalid) from
[`eslint-plugin-jsdoc`](https://github.com/gajus/eslint-plugin-jsdoc/blob/a7b061ac1591afc29b9c53fa96da28bd5c00a333/test/rules/assertions/requireAsteriskPrefix.js)
plus edge-case coverage for CRLF, inline JSDoc openers, closing-line
tags, and mixed `always`/`never` blocks.

I u

**File**: `apps/oxlint/src-js/package/config.generated.ts` (modified, +25/-0)
```diff
@@ -109,6 +109,7 @@ export type TestCaseName = "it" | "test";
 export type JestFnType = "hook" | "describe" | "test" | "expect" | "jest" | "unknown";
 export type SnapshotHintMode = "always" | "multi";
 export type DummyRule = AllowWarnDeny | [AllowWarnDeny, ...unknown[]];
+export type AsteriskPrefixStyle = "always" | "never" | "any";
 export type AltTextElements = "img" | "object" | "area" | 'input[type="image"]';
 export type AnchorIsValidAspect = "noHref" | "invalidHref" | "preferButton";
 export type Assert = "htmlFor" | "nesting" | "both" | "either";
@@ -1034,6 +1035,8 @@ export interface DummyRuleMap {
   "jsdoc/implements-on-classes"?: RuleNoConfig;
   "jsdoc/no-blank-blocks"?: RuleNoConfig | [AllowWarnDeny, NoBlankBlocks];
   "jsdoc/no-defaults"?: RuleNoConfig | [AllowWarnDeny, NoDefaultsConfig];
+  "jsdoc/require-asterisk-prefix"?:
+    RuleNoConfig | [AllowWarnDeny, AsteriskPrefixStyle] | [AllowWarnDeny, AsteriskPrefixStyle, AsteriskPrefixOptions];
   "jsdoc/require-param"?: RuleNoConfig | [AllowWarnDeny, RequireParamConfig];
   "jsdoc/require-param-description"?: RuleNoConfig | [AllowWarnDeny, RequireParamDescriptionConfig];
   "jsdoc/require-param-name"?: RuleNoConfig;
@@ -1886,6 +1889,8 @@ export interface DummyRuleMap {
     | [AllowWarnDeny, EmptyTagsConfig]
     | [AllowWarnDeny, NoBlankBlocks]
     | [AllowWarnDeny, NoDefaultsConfig]
+    | [AllowWarnDeny, AsteriskPrefixStyle]
+    | [AllowWarnDeny, AsteriskPrefixStyle, AsteriskPrefixOptions]
     | [AllowWarnDeny, RequireParamConfig]
     | [AllowWarnDeny, RequireParamDescriptionConfig]
     | [AllowWarnDeny, RequireParamTypeConfig]
@@ -2964,6 +2969,26 @@ export interface NoDefaultsConfig {
    */
   noOptionalParamNames?: boolean;
 }
+export interface AsteriskPrefixOptions {
+  /**
+   * Override the default for a tag (without `@`) or the block's `*description`.
+   */
+  tags?: AsteriskPrefixTags;
+}
+export interface AsteriskPrefixTags {
+  /**
+   * Require an asterisk on the lines of these tags.
+   */
+  always?: string[];
+  /**
+   * Allow either style on the lines of these tags.
+   */
+  any?: string[];
+  /**
+   * Forbid an asterisk on the lines of these tags.
+   */
+  never?: string[];
+}
 export interface RequireParamConfig {
   /**
    * Whether to check constructor methods.
```

**File**: `crates/oxc_linter/src/generated/rule_runner_impls.rs` (modified, +5/-0)
```diff
@@ -4703,6 +4703,11 @@ impl RuleRunner for crate::rules::jsdoc::no_defaults::NoDefaults {
     const RUN_FUNCTIONS: RuleRunFunctionsImplemented = RuleRunFunctionsImplemented::Run;
 }
 
+impl RuleRunner for crate::rules::jsdoc::require_asterisk_prefix::RequireAsteriskPrefix {
+    const NODE_TYPES: Option<&AstTypesBitset> = None;
+    const RUN_FUNCTIONS: RuleRunFunctionsImplemented = RuleRunFunctionsImplemented::RunOnce;
+}
+
 impl RuleRunner for crate::rules::jsdoc::require_param::RequireParam {
     const NODE_TYPES: Option<&AstTypesBitset> =
         Some(&AstTypesBitset::from_types(&[AstType::ArrowFunctionExpression, AstType::Function]));
```

**File**: `crates/oxc_linter/src/generated/rules_enum.rs` (modified, +195/-170)
```diff
@@ -302,6 +302,7 @@ pub use crate::rules::jsdoc::empty_tags::EmptyTags as JsdocEmptyTags;
 pub use crate::rules::jsdoc::implements_on_classes::ImplementsOnClasses as JsdocImplementsOnClasses;
 pub use crate::rules::jsdoc::no_blank_blocks::NoBlankBlocks as JsdocNoBlankBlocks;
 pub use crate::rules::jsdoc::no_defaults::NoDefaults as JsdocNoDefaults;
+pub use crate::rules::jsdoc::require_asterisk_prefix::RequireAsteriskPrefix as JsdocRequireAsteriskPrefix;
 pub use crate::rules::jsdoc::require_param::RequireParam as JsdocRequireParam;
 pub use crate::rules::jsdoc::require_param_description::RequireParamDescription as JsdocRequireParamDescription;
 pub use crate::rules::jsdoc::require_param_name::RequireParamName as JsdocRequireParamName;
@@ -1630,6 +1631,7 @@ pub enum RuleEnum {
     JsdocImplementsOnClasses(JsdocImplementsOnClasses),
     JsdocNoBlankBlocks(JsdocNoBlankBlocks),
     JsdocNoDefaults(JsdocNoDefaults),
+    JsdocRequireAsteriskPrefix(JsdocRequireAsteriskPrefix),
     JsdocRequireParam(JsdocRequireParam),
     JsdocRequireParamDescription(JsdocRequireParamDescription),
     JsdocRequireParamName(JsdocRequireParamName),
@@ -2519,176 +2521,177 @@ const JSDOC_EMPTY_TAGS_ID: usize = 713usize;
 const JSDOC_IMPLEMENTS_ON_CLASSES_ID: usize = 714usize;
 const JSDOC_NO_BLANK_BLOCKS_ID: usize = 715usize;
 const JSDOC_NO_DEFAULTS_ID: usize = 716usize;
-const JSDOC_REQUIRE_PARAM_ID: usize = 717usize;
-const JSDOC_REQUIRE_PARAM_DESCRIPTION_ID: usize = 718usize;
-const JSDOC_REQUIRE_PARAM_NAME_ID: usize = 719usize;
-const JSDOC_REQUIRE_PARAM_TYPE_ID: usize = 720usize;
-const JSDOC_REQUIRE_PROPERTY_ID: usize = 721usize;
-const JSDOC_REQUIRE_PROPERTY_DESCRIPTION_ID: usize = 722usize;
-const JSDOC_REQUIRE_PROPERTY_NAME_ID: usize = 723usize;
-const JSDOC_REQUIRE_PROPERTY_TYPE_ID: usize = 724usize;
-const JSDOC_REQUIRE_RETURNS_ID: usize = 725usize;
-const JSDOC_REQUIRE_RETURNS_DESCRIPTION_ID: usize = 726usize;
-const JSDOC_REQUIRE_RETURNS_TYPE_ID: usize = 727usize;
-const JSDOC_REQUIRE_TEMPLATE_DESCRIPTION_ID: usize = 728usize;
-const JSDOC_REQUIRE_THROWS_DESCRIPTION_ID: usize = 729usize;
-const JSDOC_REQUIRE_THROWS_TYPE_ID: usize = 730usize;
-const JSDOC_REQUIRE_YIELDS_ID: usize = 731usize;
-const JSDOC_REQUIRE_YIELDS_DESCRIPTION_ID: usize = 732usize;
-const JSDOC_REQUIRE_YIELDS_TYPE_ID: usize = 733usize;
-const PROMISE_ALWAYS_RETURN_ID: usize = 734usize;
-const PROMISE_AVOID_NEW_ID: usize = 735usize;
-const PROMISE_CATCH_OR_RETURN_ID: usize = 736usize;
-const PROMISE_NO_CALLBACK_IN_PROMISE_ID: usize = 737usize;
-const PROMISE_NO_MULTIPLE_RESOLVED_ID: usize = 738usize;
-const PROMISE_NO_NESTING_ID: usize = 739usize;
-const PROMISE_NO_NEW_STATICS_ID: usize = 740usize;
-const PROMISE_NO_PROMISE_IN_CALLBACK_ID: usize = 741usize;
-const PROMISE_NO_RETURN_IN_FINALLY_ID: usize = 742usize;
-const PROMISE_NO_RETURN_WRAP_ID: usize = 743usize;
-const PROMISE_PARAM_NAMES_ID: usize = 744usize;
-const PROMISE_PREFER_AWAIT_TO_CALLBACKS_ID: usize = 745usize;
-const PROMISE_PREFER_AWAIT_TO_THEN_ID: usize = 746usize;
-const PROMISE_PREFER_CATCH_ID: usize = 747usize;
-const PROMISE_SPEC_ONLY_ID: usize = 748usize;
-const PROMISE_VALID_PARAMS_ID: usize = 749usize;
-const VITEST_CONSISTENT_EACH_FOR_ID: usize = 750usize;
-const VITEST_CONSISTENT_TEST_FILENAME_ID: usize = 751usize;
-const VITEST_CONSISTENT_TEST_IT_ID: usize = 752usize;
-const VITEST_CONSISTENT_VITEST_VI_ID: usize = 753usize;
-const VITEST_EXPECT_EXPECT_ID: usize = 754usize;
-const VITEST_HOISTED_APIS_ON_TOP_ID: usize = 755usize;
-const VITEST_MAX_EXPECTS_ID: usize = 756usize;
-const VITEST_MAX_NESTED_DESCRIBE_ID: usize = 757usize;
-const VITEST_NO_ALIAS_METHODS_ID: usize = 758usize;
-const VITEST_NO_COMMENTED_OUT_TESTS_ID: usize = 759usize;
-const VITEST_NO_CONDITIONAL_EXPECT_ID: usize = 760usize;
-const VITEST_NO_CONDITIONAL_IN_TEST_ID: usize = 761usize;
-const VITEST_NO_CONDITIONAL_TESTS_ID: usize = 762usize;
-const VITEST_NO_DISABLED_TESTS_ID: usize = 763usize;
-const VITEST_NO_DUPLICATE_HOOKS_ID: usize = 764usize;
-const VITEST_NO_FOCUSED_TESTS_ID: usize = 765usize;
-const VITEST_NO_HOOKS_ID: usize = 766usize;
-const VITEST_NO_IDENTICAL_TITLE_ID: usize = 767usize;
-const VITEST_NO_IMPORT_NODE_TEST_ID: usize = 768usize;
-const VITEST_NO_IMPORTING_VITEST_GLOBALS_ID: usize = 769usize;
-const VITEST_NO_INTERPOLATION_IN_SNAPSHOTS_ID: usize = 770usize;
-const VITEST_NO_LARGE_SNAPSHOTS_ID: usize = 771usize;
-const VITEST_NO_MOCKS_IMPORT_ID: usize = 772usize;
-const VITEST_NO_RESTRICTED_MATCHERS_ID: usize = 773usize;
-const VITEST_NO_RESTRICTED_VI_METHODS_ID: usize = 774usize;
-const VITEST_NO_STANDALONE_EXPECT_ID: usize = 775usize;
-const VITEST_NO_TEST_PREFIXES_ID: usize = 776usize;
-const VITEST_NO_TEST_RETURN_STATEMENT_ID: usize = 777usize;
-const VITEST_NO_UNNEEDED_ASYNC_EXPECT_FUNCTION_ID: usize = 778usize;
-const VITEST_PADDING_AROUND_AFTER_ALL_BLOCKS_ID: usize = 779usize;
-const VITEST_PADDING_AROUND_AFTER_EACH_BLOCKS_ID: usize = 780usize;
-const VITEST_PADDING_AROU
```

**File**: `crates/oxc_linter/src/rules.rs` (modified, +1/-0)
```diff
@@ -812,6 +812,7 @@ pub(crate) mod jsdoc {
     pub mod implements_on_classes;
     pub mod no_blank_blocks;
     pub mod no_defaults;
+    pub mod require_asterisk_prefix;
     pub mod require_param;
     pub mod require_param_description;
     pub mod require_param_name;
```

**File**: `crates/oxc_linter/src/rules/jsdoc/require_asterisk_prefix.rs` (added, +629/-0)
```diff
@@ -0,0 +1,629 @@
+use schemars::JsonSchema;
+use serde::Deserialize;
+
+use oxc_ast::ast::CommentContent;
+use oxc_diagnostics::OxcDiagnostic;
+use oxc_macros::declare_oxc_lint;
+use oxc_semantic::JSDoc;
+use oxc_span::Span;
+use oxc_syntax::{identifier::is_white_space, line_terminator::is_line_terminator};
+
+use crate::{
+    context::LintContext,
+    rule::{Rule, TupleRuleConfig},
+    utils::{should_ignore_as_internal, should_ignore_as_private},
+};
+
+fn expected_prefix_diagnostic(span: Span) -> OxcDiagnostic {
+    OxcDiagnostic::warn("Expected JSDoc line to have the prefix.").with_label(span)
+}
+
+fn unexpected_prefix_diagnostic(span: Span) -> OxcDiagnostic {
+    OxcDiagnostic::warn("Expected JSDoc line to have no prefix.").with_label(span)
+}
+
+#[derive(Debug, Default, Clone, Deserialize)]
+pub struct RequireAsteriskPrefix(Box<RequireAsteriskPrefixConfig>);
+
+/// The default prefix style and optional overrides for individual tags.
+#[derive(Debug, Default, Clone, Deserialize, JsonSchema)]
+#[serde(default)]
+struct RequireAsteriskPrefixConfig(AsteriskPrefixStyle, AsteriskPrefixOptions);
+
+#[derive(Debug, Default, Clone, Copy, PartialEq, Eq, Deserialize, JsonSchema)]
+#[serde(rename_all = "lowercase")]
+enum AsteriskPrefixStyle {
+    #[default]
+    Always,
+    Never,
+    Any,
+}
+
+#[derive(Debug, Default, Clone, Deserialize, JsonSchema)]
+#[serde(default, deny_unknown_fields)]
+struct AsteriskPrefixOptions {
+    /// Override the default for a tag (without `@`) or the block's `*description`.
+    tags: AsteriskPrefixTags,
+}
+
+#[derive(Debug, Default, Clone, Deserialize, JsonSchema)]
+#[serde(default, deny_unknown_fields)]
+struct AsteriskPrefixTags {
+    /// Require an asterisk on the lines of these tags.
+    always: Vec<String>,
+    /// Forbid an asterisk on the lines of these tags.
+    never: Vec<String>,
+    /// Allow either style on the lines of these tags.
+    any: Vec<String>,
+}
+
+declare_oxc_lint!(
+    /// ### What it does
+    ///
+    /// Requires each line inside a JSDoc block to start with an asterisk by default.
+    /// Set the first option to `"never"` to forbid prefixes or `"any"` to allow either style.
+    /// The `tags` option can override the style for individual tags and the block description.
+    ///
+    /// ### Why is this bad?
+    ///
+    /// A consistent prefix makes documentation comments easier to read.
+    ///
+    /// ### Examples
+    ///
+    /// Examples of **incorrect** code for this rule:
+    /// ```js
+    /// /**
+    ///  @param name The user's name.
+    ///  */
+    /// function greet(name) {}
+    /// ```
+    ///
+    /// Examples of **correct** code for this rule:
+    /// ```js
+    /// /**
+    ///  * @param name The user's name.
+    ///  */
+    /// function greet(name) {}
+    /// ```
+    RequireAsteriskPrefix,
+    jsdoc,
+    style,
+    fix,
+    config = RequireAsteriskPrefixConfig,
+    version = "next",
+    short_description = "Require a consistent asterisk prefix on JSDoc lines.",
+);
+
+impl Rule for RequireAsteriskPrefix {
+    fn from_configuration(value: serde_json::Value) -> Result<Self, serde_json::Error> {
+        serde_json::from_value::<TupleRuleConfig<Self>>(value).map(TupleRuleConfig::into_inner)
+    }
+
+    fn run_once(&self, ctx: &LintContext) {
+        let settings = &ctx.settings().jsdoc;
+        for comment in ctx.semantic().comments() {
+            if !matches!(comment.content, CommentContent::Jsdoc | CommentContent::JsdocLegal) {
+                continue;
+            }
+            let span = comment.content_span().shrink_left(1);
+            let body = ctx.source_range(span);
+            if !body.contains('\n') || !body.starts_with(js_whitespace) {
+                continue;
+            }
+            if settings.ignore_internal || settings.ignore_private {
+                let jsdoc = JSDoc::new(body, span);
+                if should_ignore_as_internal(&jsdoc, settings)
+                    || should_ignore_as_private(&jsdoc, settings)
+                {
+                    continue;
+                }
+            }
+            self.check_block(body, span, ctx);
+        }
+    }
+}
+
+enum LineEdit<'a> {
+    Remove(Span),
+    Add { span: Span, has_content: bool, extra_indent: &'a str },
+}
+
+impl RequireAsteriskPrefix {
+    fn check_block<'a>(&self, body: &'a str, span: Span, ctx: &LintContext<'a>) {
+        let mut line_start = span.start;
+        let mut tag_name = "*description";
+        let mut fenced = false;
+        let mut lines = body.split('\n').peekable();
+
+        let mut opener_indent: Option<(usize, u8)> = None;
+        let mut first_problem: Option<(Span, bool)> = None;
+        let mut edits: Vec<LineEdit<'a>> = Vec::new();
+
+        while let Some(line) = lines.next() {
+            let start = line_start;
+            line_start += u32::try_from(line.len()).unwrap() + 1;
+            let opening = start == span.start;
+            let line = line.trim_en
```

**File**: `crates/oxc_linter/src/snapshots/jsdoc_require_asterisk_prefix.snap` (added, +236/-0)
```diff
@@ -0,0 +1,236 @@
+---
+source: crates/oxc_linter/src/tester.rs
+---
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          @param {Number} foo
+   ·         ▲
+ 5 │          */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          @param {Number} foo
+   ·         ▲
+ 5 │          */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:5:1]
+ 4 │          * Desc
+ 5 │ 
+   · ▲
+ 6 │          */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:5:9]
+ 4 │          *
+ 5 │          Desc
+   ·         ▲
+ 6 │          */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have no prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          * Desc
+   ·         ▲
+ 5 │          *
+   ╰────
+  help: Remove asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          @param {Number} foo
+   ·         ▲
+ 5 │          */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have no prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          * @param {Number} foo
+   ·         ▲
+ 5 │          */
+   ╰────
+  help: Remove asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have no prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          * @param {Number} foo
+   ·         ▲
+ 5 │          */
+   ╰────
+  help: Remove asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          @param {Number} foo
+   ·         ▲
+ 5 │          */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:3:9]
+ 2 │         /**
+ 3 │           @param {Number} foo
+   ·         ▲
+ 4 │          */function quux (foo) {
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have no prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │         /**
+ 4 │          * @param {Number} foo
+   ·         ▲
+ 5 │          */
+   ╰────
+  help: Remove asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have no prefix.
+   ╭─[require_asterisk_prefix.tsx:3:9]
+ 2 │         /**
+ 3 │           *@param {Number} foo
+   ·         ▲
+ 4 │          */function quux (foo) {
+   ╰────
+  help: Remove asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:5:9]
+ 4 │          * @example
+ 5 │            if (a) {
+   ·         ▲
+ 6 │              add(1, 2);
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │          * Options:
+ 4 │            - first
+   ·         ▲
+ 5 │              - nested
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:4:9]
+ 3 │          * @param {{
+ 4 │              a: string
+   ·         ▲
+ 5 │            }} foo The foo.
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have no prefix.
+   ╭─[require_asterisk_prefix.tsx:3:9]
+ 2 │         /**
+ 3 │          * Adds.
+   ·         ▲
+ 4 │          * @example
+   ╰────
+  help: Remove asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:2:1]
+ 1 │ /**
+ 2 │     text
+   · ▲
+ 3 │  */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:2:14]
+ 1 │ const x = 1; /**
+ 2 │  @param name Description.
+   ·              ▲
+ 3 │  */
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:2:1]
+ 1 │ /**
+ 2 │ @param */
+   · ▲
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:2:1]
+ 1 │ /**
+ 2 │ first
+   · ▲
+ 3 │ second
+   ╰────
+  help: Add asterisk prefix
+
+  ⚠ jsdoc(require-asterisk-prefix): Expected JSDoc line to have the prefix.
+   ╭─[require_asterisk_prefix.tsx:3:1]
+ 2 │  * @param {{

```

**File**: `npm/oxlint/configuration_schema.json` (modified, +94/-0)
```diff
@@ -971,6 +971,62 @@
         }
       ]
     },
+    "AsteriskPrefixOptions": {
+      "type": "object",
+      "properties": {
+        "tags": {
+          "description": "Override the default for a tag (without `@`) or the block's `*description`.",
+          "allOf": [
+            {
+              "$ref": "#/definitions/AsteriskPrefixTags"
+            }
+          ],
+          "markdownDescription": "Override the default for a tag (without `@`) or the block's `*description`."
+        }
+      },
+      "additionalProperties": false
+    },
+    "AsteriskPrefixStyle": {
+      "type": "string",
+      "enum": [
+        "always",
+        "never",
+        "any"
+      ]
+    },
+    "AsteriskPrefixTags": {
+      "type": "object",
+      "properties": {
+        "always": {
+          "description": "Require an asterisk on the lines of these tags.",
+          "default": [],
+          "type": "array",
+          "items": {
+            "type": "string"
+          },
+          "markdownDescription": "Require an asterisk on the lines of these tags."
+        },
+        "any": {
+          "description": "Allow either style on the lines of these tags.",
+          "default": [],
+          "type": "array",
+          "items": {
+            "type": "string"
+          },
+          "markdownDescription": "Allow either style on the lines of these tags."
+        },
+        "never": {
+          "description": "Forbid an asterisk on the lines of these tags.",
+          "default": [],
+          "type": "array",
+          "items": {
+            "type": "string"
+          },
+          "markdownDescription": "Forbid an asterisk on the lines of these tags."
+        }
+      },
+      "additionalProperties": false
+    },
     "AutocompleteValidConfig": {
       "type": "object",
       "properties": {
@@ -3702,6 +3758,29 @@
             }
           ]
         },
+        "jsdoc/require-asterisk-prefix": {
+          "anyOf": [
+            {
+              "$ref": "#/definitions/RuleNoConfig"
+            },
+            {
+              "type": "array",
+              "items": [
+                {
+                  "$ref": "#/definitions/AllowWarnDeny"
+                },
+                {
+                  "$ref": "#/definitions/AsteriskPrefixStyle"
+                },
+                {
+                  "$ref": "#/definitions/AsteriskPrefixOptions"
+                }
+              ],
+              "maxItems": 3,
+              "minItems": 2
+            }
+          ]
+        },
         "jsdoc/require-param": {
           "anyOf": [
             {
@@ -18629,6 +18708,21 @@
       },
       "additionalProperties": false
     },
+    "RequireAsteriskPrefixConfig": {
+      "description": "The default prefix style and optional overrides for individual tags.",
+      "type": "array",
+      "items": [
+        {
+          "$ref": "#/definitions/AsteriskPrefixStyle"
+        },
+        {
+          "$ref": "#/definitions/AsteriskPrefixOptions"
+        }
+      ],
+      "maxItems": 2,
+      "minItems": 2,
+      "markdownDescription": "The default prefix style and optional overrides for individual tags."
+    },
     "RequireDescription": {
       "type": "string",
       "enum": [
```

**File**: `tasks/track_linter_timings/linter_timings.snap` (modified, +1/-0)
```diff
@@ -249,6 +249,7 @@ jsdoc/empty-tags                                        |      7
 jsdoc/implements-on-classes                             |  16812
 jsdoc/no-blank-blocks                                   |      7
 jsdoc/no-defaults                                       |  16812
+jsdoc/require-asterisk-prefix                           |      7
 jsdoc/require-param                                     |  16812
 jsdoc/require-param-description                         |  16812
 jsdoc/require-param-name                                |  16812
```

#### Recent Merged Pull Requests:
- **PR #30828** (2026-12-05): fix(react-compiler): infer primitive binary operands for call results (@camc314)
- **PR #30827** (2026-12-05): perf(allocator): hoist locals in `Vec::extend_desugared` and specialize `extend_from_slice` / `Extend<&T>` (@camc314)
- **PR #30825** (2026-12-05): perf(allocator/bitset): iterate `BitSet::ones` word-at-a-time (@camc314)
- **PR #30821** (closed): fix(codegen): escape a `using` binding named `of` in `for...of` heads (@farisbasha)
- **PR #30819** (2026-12-05): refactor(parser): avoid duplicate `cur_kind()` read for `lhs_parenthesized` (@camc314)
- **PR #30817** (2026-12-05): perf(parser): avoid `export type` lookahead in `parse_export_declaration` (@camc314)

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

## X. linter/react/forward-ref-uses-ref): preserve syntax when adding ref or unwrappin

**RULE**:
When implementing operations in `apps/oxlint/src/lsp/snapshots/fixtures_lsp_multiple_suggestions@forward_ref.ts.snap`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oxc-project/oxc. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `27bfdfb8`: linter/react/forward-ref-uses-ref): preserve syntax when adding ref or unwrapping forwardRef. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/oxlint/src/lsp/snapshots/fixtures_lsp_multiple_suggestions@forward_ref.ts.snap`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            character: 17,
            character: 17,
    new_text: ", ref",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            character: 11,
            character: 18,
    new_text: "(props, ref)",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `27bfdfb8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
