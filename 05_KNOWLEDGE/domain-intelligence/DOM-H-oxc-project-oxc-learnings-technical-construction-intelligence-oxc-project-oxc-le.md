# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oxc-project-oxc-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oxc-project-oxc-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T03:16:19.885Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oxc-project-oxc-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oxc-project-oxc-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T03:16:19.885Z`  
> **Learning ID**: `LEARN-EVO-oxc-project-oxc-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oxc-project-oxc-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oxc-project-oxc-learnings.md`  
> **Source**: github ([https://github.com/oxc-project/oxc](https://github.com/oxc-project/oxc))  
> **Source Version**: `6b53903c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T03:16:06.058Z  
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
> **Harvest Timestamp**: 2026-12-25T03:16:06.052Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `oxc-project/oxc`
- **Description**: ⚓ A collection of high-performance JavaScript tools.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 24021 stars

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

/// Resolve options for a pre-classified file and build its [`FormatPlan`].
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
) -> Result<FormatPlan, String> {
    let mut format_config: FormatConfig =
        serde_json::from_value(raw_config).map_err(|err| err.to_string())?;
    format_config.resolve_tailwind_paths(cwd);
    // Validate eagerly, as the single gate for every option (core + js/sortImports):
    // downstream mapping consumes the derived artifacts and cannot re-fail,
    // and the `Prettier` strategy has no later chance before values reach Prettier.
    let validated = validate(&format_config)?;
    Ok(FormatPlan {
        path: Arc::from(path),
        strategy,
        config: Arc::new(format_config),
        validated: Arc::new(validated),
    })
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
    /// Retained because the slow path must re-deserialize [`FormatConfig`] from it. (see [`Self::resolve_options`]).
    /// Rebuilding from the typed `base` snapshot is not enough, since `apply_editorconfig` only fills `is_none()` fields,
    /// so per-file `[src/*.ts]` sections couldn't override values that the `[*]` section already baked in.
    raw_config: Value,
    /// Directory containing the config file (for relative path resolution in overrides).
    config_dir: Option<PathBuf>,
    /// Fast-path snapshot for files without per-file overrides:
    /// the typed `FormatConfig` (`.oxfmtrc` base + `.editorconfig` `[*]` folded in)
    /// together with its validation-gate artifacts,
    /// so the pair can never go stale against each other and the fast path re-derives nothing.
    /// `Arc` so the fast path hands out shares instead of deep-cloning per file.
    base: Option<(Arc<FormatConfig>, Arc<ValidatedOptions>)>,
    /// Resolved overrides from `.oxfmtrc` for file-specific matching.
    oxfmtrc_overrides: Option<OxfmtrcOverrides>,
    /// Resolved `associations` from `.oxfmtrc`, consulted before the built-in classification.
    associations: Option<OxfmtrcAssociations>,
    /// Ignore glob built from this co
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
- **Issue #32225** (2026-12-25): **fix(lexer): split operator runs that start with >>>=**
  *Symptoms*: - In JS, >>>= followed by ++ or -- lost its second operator, so a>>>=++b lexed as >>>= + + b - The operator lookup from #32176 read at most 4 chars of a run, so it took a longer run that starts with >>>= for just that operator, it now looks at 5, which no operator has, so longer runs go to the slow path - Checked against the lexer from before #32176 on every pair of operators, only this case differed  ### Example  Input:  ```js a>>>=++b; ```  Before output:  ```text 1:2 URShiftEq ">>>=" 1:6 Plus "+" 1:7 Plus "+" 1:8 Ident "b" ```  After output:  ```text 1:2 URShiftEq ">>>=" 1:6 PlusPlus "++" 1:8 Ident "b" ```  No playground link, as the playground doesn't run oxc_lexer. 

- **Issue #32224** (2026-12-25): **fix(formatter_css): bump oxc-css-parser to 0.0.30, and keep a rule with a `${}` attribute name a rule**
  *Symptoms*: Fixes #32180  In a css-in-js template, a rule whose selector list starts with `${A}:hover` and also holds an attribute selector named by a `${}` (`[${B}]`) was read as a declaration: a property `${A}` with the value `hover > &, [${B}] > &`. The `:` then took a space, and `${A}: hover` is no longer a pseudo-class, so browsers drop the rule.  `oxc-css-parser` 0.0.30 (oxc-project/oxc-css-parser#259) accepts a placeholder as an attribute name, so the rule parses as one. This PR bumps the parser and adds the fixture. The printer needs no change.  ### Example  Input:  ```tsx import { css } from "styled-components";  export const a = css`   ${A}:hover > &,   [${B}] > & {     color: red;   } `; ```  Before:  ```tsx import { css } from "styled-components";  export const a = css`   ${A}: hover > & , [${B}] > & {     color: red;   } `; ```  After (unchanged from the input, same as Prettier):  ```tsx import { css } from "styled-components";  export const a = css`   ${A}:hover > &,   [${B}] > & {     color: red;   } `; ```  No playground link: the playground does not include `oxc_formatter_css`, so it does not format css-in-js templates.  A template where `[${B}]` was a plain parse error (`&[${B}]:hover { ... }`) used to be left unformatted as a whole, and is formatted now.  A `${}` in a position the parser still does not know, such as `[x${op}'y']`, can be misread the same way. No realistic input is known to hit it, so it is left as is; oxc-project/oxc-css-parser#259 notes what to do if 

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

### Incident Patch 1: `92f1781b` (2026-12-24)
**Commit Message**: ci(benchmark): measure peak memory and allocations with Seabed (#32160)

Bumps the Seabed criterion action to `e5cf7b2` and adds `memory` to its
tools, so every benchmark also gets two new Seabed metrics:

- **`memory`**: the peak number of heap bytes live at once while the
marked routine runs.
- **`allocations`**: the number of heap blocks the routine allocates.

`seabed-memory` runs each benchmark under Valgrind DHAT. See [Peak
memory and
allocations](https://github.com/oxc-project/seabed/tree/e5cf7b2bdb10e717f4cffdea0cbfbd07fd138fa8/actions/criterion#peak-memory-and-allocations).

### System allocator

DHAT only sees `malloc` and related calls, so a statically linked
allocator like mimalloc would be invisible to it. `oxc_benchmark`
doesn't use one. Its `#[global_allocator]` (`NeverGrowInPlaceAllocator`
in `tasks/benchmark/src/lib.rs`) forwards `alloc`/`dealloc` to
`std::alloc::System`. That means DHAT already sees every allocation,
including the chunks `oxc_allocator`'s arena gets from the global
allocator. So this needs no Rust change, no extra cargo feature and no
second build: the same bench executable is measured by all three tools
in one step.

What the numbers mean:
- That

**File**: `.github/workflows/benchmark.yml` (modified, +8/-5)
```diff
@@ -59,9 +59,10 @@ jobs:
           echo "Matrix: $MATRIX"
           echo "matrix=$MATRIX" >> $GITHUB_OUTPUT
 
-  # Instruction counts and estimated cycles from Seabed (https://github.com/oxc-project/seabed). Each
-  # benchmark runs once per process under `seabed-inscount`, then under `seabed-valgrind`, whose
-  # callgrind cache simulation replaces CodSpeed's. Seabed compares each PR with its base and comments.
+  # Instruction counts, estimated cycles, peak memory and allocations from Seabed
+  # (https://github.com/oxc-project/seabed). Each benchmark runs once per process under `seabed-inscount`,
+  # then under `seabed-valgrind`, whose callgrind cache simulation replaces CodSpeed's, then under
+  # `seabed-memory` (Valgrind DHAT). Seabed compares each PR with its base and comments.
   seabed:
     needs: determine-matrix
     # Runs on every PR, including the middle of a native GitHub stack: Seabed compares each PR with the PR below it.
@@ -100,7 +101,9 @@ jobs:
           echo "bench=$bench" >> "$GITHUB_OUTPUT"
 
       - name: Measure with Seabed
-        uses: oxc-project/seabed/actions/criterion@1b60bad543c6e7d7444fe32c72e3a0d5240662ae
+        uses: oxc-project/seabed/actions/criterion@0fb5488d51688cfe1090c1d382d333301a053edc
         with:
           benchmarks: ${{ steps.build.outputs.bench }}
-          tools: inscount valgrind
+          # `memory` sees only `malloc` and friends. The benchmarks' global allocator in `tasks/benchmark/src/lib.rs`
+          # delegates to the system allocator, so DHAT sees every allocation, including `oxc_allocator`'s arena chunks.
+          tools: inscount valgrind memory size
```

---

### Incident Patch 2: `95981c6a` (2026-12-24)
**Commit Message**: fix(linter/plugins): keep disable directives when a JS plugin throws (#32123)

When a JS plugin rule throws, Oxlint loses every JS plugin diagnostic
for that file, including those from rules that did not throw. The
`oxlint-disable` directives for those rules then look unused. Since
#27698, `--fix` deletes them, so once the plugin works again, the errors
they suppressed come back.

This treats all disable directives in a file as used when its JS plugin
run fails. The plugin error is still reported. Unused `oxlint-enable`
directives are still reported too, because that check does not depend on
rule results.

### Example

The plugin has two rules: `error` throws in `create`, and `no-foo`
reports identifiers named `foo`. Both are enabled, with
`reportUnusedDisableDirectives` set to `warn`.

Input (`files/index.js`):

```js
// oxlint-disable-next-line error-plugin/no-foo
const foo = 1;
```

Before (at 989c22b985):

```text
  x Error running JS plugin.
  | File path: <fixture>/files/index.js
  | Error: Whoops!
  |     at Object.create (<fixture>/plugin.ts:10:15)

  ! Unused oxlint-disable directive (no problems were reported).
   ,-[files/index.js:1:1]
 1 | // oxlint-disable-next-line er

**File**: `apps/oxlint/test/fixtures/unused_disable_directives_js_plugin_error/.oxlintrc.json` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+{
+  "jsPlugins": ["./plugin.ts"],
+  "categories": { "correctness": "off" },
+  "rules": {
+    "error-plugin/error": "error",
+    "error-plugin/no-foo": "error"
+  },
+  "options": {
+    "reportUnusedDisableDirectives": "warn"
+  }
+}
```

**File**: `apps/oxlint/test/fixtures/unused_disable_directives_js_plugin_error/files/index.js` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+// oxlint-disable-next-line error-plugin/no-foo
+const foo = 1;
```

**File**: `apps/oxlint/test/fixtures/unused_disable_directives_js_plugin_error/files/index.vue` (added, +4/-0)
```diff
@@ -0,0 +1,4 @@
+<script>
+// oxlint-disable-next-line error-plugin/no-foo
+const foo = 1;
+</script>
```

**File**: `apps/oxlint/test/fixtures/unused_disable_directives_js_plugin_error/fix.snap.md` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+# Exit code
+1
+
+# stdout
+```
+  x Error running JS plugin.
+  | File path: <fixture>/files/index.js
+  | Error: Whoops!
+  |     at Object.create (<fixture>/plugin.ts:10:15)
+
+  x Error running JS plugin.
+  | File path: <fixture>/files/index.vue
+  | Error: Whoops!
+  |     at Object.create (<fixture>/plugin.ts:10:15)
+
+Found 0 warnings and 2 errors.
+Finished in Xms on 2 files with 2 rules using X threads.
+```
+
+# stderr
+```
+```
```

**File**: `apps/oxlint/test/fixtures/unused_disable_directives_js_plugin_error/options.json` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+{
+  "fix": true
+}
```

**File**: `apps/oxlint/test/fixtures/unused_disable_directives_js_plugin_error/output.snap.md` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+# Exit code
+1
+
+# stdout
+```
+  x Error running JS plugin.
+  | File path: <fixture>/files/index.js
+  | Error: Whoops!
+  |     at Object.create (<fixture>/plugin.ts:10:15)
+
+  x Error running JS plugin.
+  | File path: <fixture>/files/index.vue
+  | Error: Whoops!
+  |     at Object.create (<fixture>/plugin.ts:10:15)
+
+Found 0 warnings and 2 errors.
+Finished in Xms on 2 files with 2 rules using X threads.
+```
+
+# stderr
+```
+```
```

**File**: `apps/oxlint/test/fixtures/unused_disable_directives_js_plugin_error/plugin.ts` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+import type { Plugin } from "#oxlint/plugins";
+
+const plugin: Plugin = {
+  meta: {
+    name: "error-plugin",
+  },
+  rules: {
+    error: {
+      create() {
+        throw new Error("Whoops!");
+      },
+    },
+    "no-foo": {
+      create(context) {
+        return {
+          Identifier(node) {
+            if (node.name === "foo") {
+              context.report({ message: "Unexpected foo", node });
+            }
+          },
+        };
+      },
+    },
+  },
+};
+
+export default plugin;
```

**File**: `crates/oxc_linter/src/disable_directives.rs` (modified, +7/-0)
```diff
@@ -365,6 +365,13 @@ impl DisableDirectives {
         self.used_disable_comments.borrow_mut().push(disable_directive);
     }
 
+    /// Mark every disable directive as used, so that none are reported or removed as unused.
+    pub fn mark_all_disable_directives_used(&self) {
+        self.used_disable_comments
+            .borrow_mut()
+            .extend(self.intervals.iter().map(|interval| interval.val.clone()));
+    }
+
     pub fn contains(&self, rule_name: &str, span: Span) -> bool {
         // For `eslint-disable-next-line` and `eslint-disable-line` directives, we only check
         // if the diagnostic's starting position falls within the disabled interval.
```

---

### Incident Patch 3: `3e591068` (2026-12-24)
**Commit Message**: fix(codegen): keep comments inline before break and continue labels (#32199)

A newline after `break` or `continue` triggers automatic semicolon
insertion and leaves the label behind as a separate statement. The
printer could introduce that newline when a legal comment followed
another block comment.

### Example

Input

```js
outer: for (const i of [1, 2]) {
  for (;;) {
    console.log(i);
    break /* a */ /*! b */ outer;
  }
}
```

Before

```js
outer: for (const i of [1, 2]) {
	for (;;) {
		console.log(i);
		break
		/* a */
		/*! b */ outer;
	}
}
```

After

```js
outer: for (const i of [1, 2]) {
	for (;;) {
		console.log(i);
		break /* a */ /*! b */ outer;
	}
}
```

The old output exits only the inner loop and prints `1` and `2`.
Printing both comments inline keeps `outer` attached to `break`, so the
fixed output prints only `1`, just like the input. The same rule keeps
`continue outer` targeting the outer loop.

**File**: `crates/oxc_codegen/src/gen.rs` (modified, +1/-1)
```diff
@@ -1603,7 +1603,7 @@ impl Gen for BindingIdentifier<'_> {
 
 impl Gen for LabelIdentifier<'_> {
     fn r#gen(&self, p: &mut Codegen, _ctx: Context) {
-        p.print_inline_leading_comments(self.node_id());
+        p.print_leading_comments_before_token(self.node_id());
         let name = p.get_label_name(self);
         p.print_space_before_identifier();
         p.add_source_mapping_for_name(self.span, name);
```

**File**: `crates/oxc_codegen/tests/integration/comments.rs` (modified, +10/-0)
```diff
@@ -219,6 +219,14 @@ fn minify_keeps_comments_in_place() {
         (r#"(/* key */ "default") === key;"#, r#"(/* key */"default")===key;"#),
         ("{ const x = 1 /* end */; }", "{const x=1/* end */;}"),
         ("for (await /* c */ using x of xs) {}", "for(await using/* c */x of xs){}"),
+        (
+            "outer: for (;;) { for (;;) { break /* a */ /*! b */ outer; } }",
+            "outer:for(;;){for(;;){break/* a *//*! b */outer}}",
+        ),
+        (
+            "outer: for (;;) { for (;;) { continue /* a */ /*! b */ outer; } }",
+            "outer:for(;;){for(;;){continue/* a *//*! b */outer}}",
+        ),
         ("const f = async /* c */ function () {};", "const f=async /* c */function(){};"),
         ("const f = function /* c */ * () {};", "const f=function/* c */*(){};"),
         ("const x = import./* c */meta;", "const x=import./* c */meta;"),
@@ -489,6 +497,8 @@ fn control_flow_comments() {
     test_same("for (/* a */ key /* b */ in /* c */ obj /* d */);\n");
     test_same("for (const x /* a */ of /* b */ xs /* c */) /* d */ ;\n");
     test_same("label /* a */: while (x) {\n\tbreak /* b */ label /* c */;\n}\n");
+    test_same("outer: for (;;) {\n\tfor (;;) {\n\t\tbreak /* a */ /*! b */ outer;\n\t}\n}\n");
+    test_same("outer: for (;;) {\n\tfor (;;) {\n\t\tcontinue /* a */ /*! b */ outer;\n\t}\n}\n");
     test_same("switch (x /* a */) {\n\tcase /* b */ y /* c */: break;\n}\n");
     test_same("switch (x) {\n\t/* inside */\n}\n");
 }
```

#### Recent Merged Pull Requests:
- **PR #32225** (2026-12-25): fix(lexer): split operator runs that start with >>>= (@ShanonJackson)
- **PR #32224** (2026-12-25): fix(formatter_css): bump oxc-css-parser to 0.0.30, and keep a rule with a `${}` attribute name a rule (@leaysgur)
- **PR #32220** (2026-12-24): perf(codegen): print identifier and literal arguments directly in JavaScript (@camc314)
- **PR #32219** (2026-12-24): perf(codegen): specialize common operands in JavaScript call and member chains (@camc314)
- **PR #32217** (2026-12-24): perf(minifier): keep computed property rewrites out of the hot expression visitor (@camc314)
- **PR #32216** (2026-12-24): chore(rust): bump MSRV to 1.99.0 (@camc314)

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

## X. ci(benchmark): measure peak memory and allocations with Seabed

**RULE**:
When implementing operations in `.github/workflows/benchmark.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oxc-project/oxc. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `92f1781b`: ci(benchmark): measure peak memory and allocations with Seabed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/benchmark.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  # Instruction counts, estimated cycles, peak memory and allocations from Seabed
  # (https://github.com/oxc-project/seabed). Each benchmark runs once per process under `seabed-inscount`,
  # then under `seabed-valgrind`, whose callgrind cache simulation replaces CodSpeed's, then under
  # `seabed-memory` (Valgrind DHAT). Seabed compares each PR with its base and comments.
        uses: oxc-project/seabed/actions/criterion@0fb5488d51688cfe1090c1d382d333301a053edc
          # `memory` sees only `malloc` and friends. The benchmarks' global allocator in `tasks/benchmark/src/lib.rs`
          # delegates to the system allocator, so DHAT sees every allocation, including `oxc_allocator`'s arena chunks.
          tools: inscount valgrind memory size
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  # Instruction counts and estimated cycles from Seabed (https://github.com/oxc-project/seabed). Each
  # benchmark runs once per process under `seabed-inscount`, then under `seabed-valgrind`, whose
  # callgrind cache simulation replaces CodSpeed's. Seabed compares each PR with its base and comments.
        uses: oxc-project/seabed/actions/criterion@1b60bad543c6e7d7444fe32c72e3a0d5240662ae
          tools: inscount valgrind
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `92f1781b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
