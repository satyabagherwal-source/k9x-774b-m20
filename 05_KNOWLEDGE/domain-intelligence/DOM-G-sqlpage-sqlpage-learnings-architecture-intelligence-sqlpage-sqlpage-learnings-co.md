# Domain G — Architecture Intelligence: Architecture Intelligence: sqlpage-sqlpage-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage-sqlpage-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T13:58:46.748Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sqlpage-sqlpage-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage-sqlpage-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T13:58:46.748Z`  
> **Learning ID**: `LEARN-EVO-sqlpage-sqlpage-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sqlpage-sqlpage-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sqlpage-sqlpage-learnings.md`  
> **Source**: github ([https://github.com/sqlpage/SQLPage](https://github.com/sqlpage/SQLPage))  
> **Source Version**: `193aef90`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T13:58:31.551Z  
> **Learning ID**: `learn-github-sqlpage-sqlpage`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sqlpage/SQLPage

> **Canonical Artifact**: `07_PROJECT_LEARNING/sqlpage-sqlpage-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sqlpage/SQLPage](https://github.com/sqlpage/SQLPage))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T13:58:31.544Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sqlpage/SQLPage`
- **Description**: Fast SQL-only data application builder. Automatically build a UI on top of SQL queries. 
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 2594 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `scripts/render-landing-sculpture.mjs`
```
/** Regenerate both fallbacks from the production scene. Requires ImageMagick. */
import { execFile } from "node:child_process";
import { copyFile, mkdtemp, rm } from "node:fs/promises";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { fileURLToPath } from "node:url";
import { promisify } from "node:util";
import { chromium } from "@playwright/test";

const run = promisify(execFile);
const baseURL = process.argv[2];
if (!baseURL)
  throw new Error(
    "Usage: node scripts/render-landing-sculpture.mjs <local site URL>",
  );
const assets = fileURLToPath(
  new URL("../examples/official-site/assets/landing/assets/", import.meta.url),
);
const temporary = await mkdtemp(join(tmpdir(), "sqlpage-sculpture-"));
let browser;
try {
  browser = await chromium.launch({ args: ["--enable-unsafe-swiftshader"] });
  const page = await browser.newPage({
    viewport: { width: 1000, height: 1000 },
    deviceScaleFactor: 1,
  });
  const errors = [];
  page.on("pageerror", (error) => errors.push(error.message));
  // Offline rendering must never choose the low-power atlas it is replacing.
  // Keep this override identical to the desktop pose test in landing.spec.ts.
  await page.route(
    "**/assets/landing/js/scene/database-scene.js",
    async (route) => {
      const response = await route.fetch();
      const source = await response.text();
      const timing = "const elapsed = performance.now() - submittedAt;";
      if (!source.includes(timing))
        throw new Error("Update the offline GPU timing override");
      await route.fulfill({
        response,
        body: source.replace(timing, "const elapsed = 0;"),
      });
    },
  );
  await page.route("**/__sculpture-render", (route) =>
    route.fulfill({
      contentType: "text/html",
      body: `<!doctype html><html><body style="margin:0">
      <div class="sqlpage-world"><div id="mount"></div><div id="hit"></div></div>
      <script type="module">
        import { createDatabaseScene } from '/assets/landing/js/scene/database-scene.js';
        window.sculptureState = {motion:false, opacity:1, turn:0, frame:{left:0,top:0,size:1000}};
        createDatabaseScene({
          mount:document.querySelector('#mount'), hitArea:document.querySelector('#hit'),
          getState:()=>window.sculptureState,
          onReady:()=>{window.sceneReady=true},
          onError:()=>{throw new Error('Sculpture render failed')}
        });
      </script></body></html>`,
    }),
  );
  await page.goto(new URL("/__sculpture-render", baseURL).href);
  await page.waitForFunction(() => window.sceneReady, null, {
    timeout: 60_000,
  });
  const frames = [];
  for (let i = 0; i < 64; i++) {
    const turn = (i / 64) * Math.PI * 2;
    await page.evaluate((turn) => {
      window.sculptureState.turn = turn;
    }, turn);
    await page.waitForFunction(
      (turn) =>
        document.querySelector("canvas").dataset.scrollTurn === String(turn),
      turn,
    );
    // Wait for submission and paint before capturing the transparent square.
    await page.evaluate(
      () =>
        new Promise((resolve) =>
          requestAnimationFrame(() => requestAnimationFrame(resolve)),
        ),
    );
    const frame = join(temporary, `${String(i).padStart(2, "0")}.png`);
    await page
      .locator("canvas")
      .screenshot({ path: frame, omitBackground: true });
    frames.push(frame);
  }
  if (errors.length) throw new Error(errors.join("\n"));
  await run("magick", [
    frames[0],
    "-quality",
    "88",
    join(temporary, "scene-first-frame.webp"),
  ]);
  await run("magick", [
    "montage",
    ...frames,
    "-geometry",
    "400x400+0+0",
    "-tile",
    "8x8",
    "-background",
    "none",
    "-quality",
    "65",
    "-define",
    "heic:speed=4",
    join(temporary, "sculpture-turns.avif"),
  ]);
  // Leave the versioned pair intact if either encoder fails.
  for (const asset of ["scene-first-frame.webp", "sculpture-turns.avif"])
    await copyFile(join(temporary, asset), join(assets, asset));
  console.log(
    "Rendered the first frame and 64 low-power views from the production scene.",
  );
} finally {
  await browser?.close();
  await rm(temporary, { recursive: true, force: true });
}

```

### Core Architecture Module: `src/render.rs`
```
//! Handles the rendering of SQL query results into HTTP responses using components.
//!
//! This module is responsible for transforming database query results into formatted HTTP responses
//! by utilizing a component-based rendering system. It supports multiple output formats including HTML,
//! JSON, and CSV.
//!
//! # Components
//!
//! Components are small user interface elements that display data in specific ways. The rendering
//! system supports two types of parameters for components:
//!
//! * **Top-level parameters**: Properties that customize the component's appearance and behavior
//! * **Row-level parameters**: The actual data to be displayed within the component
//!
//! # Page Context States
//!
//! The rendering process moves through different states represented by [`PageContext`]:
//!
//! * `Header`: Initial state for processing HTTP headers and response setup
//! * `Body`: Active rendering state where component output is generated
//! * `Close`: Final state indicating the response is complete
//!
//! # Header Components
//!
//! Some components must be processed before any response body is sent:
//!
//! * [`status_code`](https://sql-page.com/component.sql?component=status_code): Sets the HTTP response status
//! * [`http_header`](https://sql-page.com/component.sql?component=http_header): Sets custom HTTP headers
//! * [`redirect`](https://sql-page.com/component.sql?component=redirect): Performs HTTP redirects
//! * `authentication`: Handles password-protected access
//! * `cookie`: Manages browser cookies
//!
//! # Body Components
//!
//! The module supports multiple output formats through different renderers:
//!
//! * HTML: Renders templated HTML output using components
//! * JSON: Generates JSON responses for API endpoints
//! * CSV: Creates downloadable CSV files
//!
//! For more details on available components and their usage, see the
//! [SQLPage documentation](https://sql-page.com/documentation.sql).

use crate::AppState;
use crate::diagnostic::Diagnostic;
use crate::templates::SourcedTemplate;
use crate::webserver::ErrorWithStatus;
use crate::webserver::database::{SqlFile, diagnostic::SqlSource, sql::SourceSpan};
use crate::webserver::error::{ClientError, anyhow_error_status, html_data};
use crate::webserver::http::{RequestContext, ResponseFormat};
use crate::webserver::response_writer::{AsyncResponseWriter, ResponseWriter};
use actix_web::body::MessageBody;
use actix_web::cookie::time::OffsetDateTime;
use actix_web::cookie::time::format_description::well_known::Rfc3339;
use actix_web::http::header::{
    ContentDisposition, DispositionParam, DispositionType, TryIntoHeaderPair,
};
use actix_web::http::{StatusCode, header};
use actix_web::{HttpResponse, HttpResponseBuilder};
use anyhow::{Context as AnyhowContext, bail};
use awc::cookie::time::Duration;
use handlebars::{BlockContext, JsonValue, Renderable};
use serde_json::{Value, json};
use std::borrow::Cow;
use std::convert::TryFrom;
use std::fmt::Write as _;
use std::io::Write;
use std::path::Path;
use std::str::FromStr;
use std::sync::Arc;

pub enum PageContext {
    /// Indicates that we should stay in the header context
    Header(HeaderContext),

    /// Indicates that we should start rendering the body
    Body {
        http_response: HttpResponseBuilder,
        renderer: AnyRenderBodyContext,
    },

    /// The response is ready, and should be sent as is. No further statements should be executed
    Close(HttpResponse),
}

/// Handles the first SQL statements, before the headers have been sent to
pub struct HeaderContext {
    app_state: Arc<AppState>,
    pub request_context: RequestContext,
    pub writer: ResponseWriter,
    response: HttpResponseBuilder,
    has_status: bool,
}

impl HeaderContext {
    #[must_use]
    pub fn new(
        app_state: Arc<AppState>,
        request_context: RequestContext,
        writer: ResponseWriter,
    ) -> Self {
        let mut response = HttpResponseBuilder::new(StatusCode::OK);
        response.content_type(request_context.response_format.content_type());
        if request_context.response_format == ResponseFormat::Html {
            let tpl = &app_state.config.content_security_policy;
            request_context
                .content_security_policy
                .apply_to_response(tpl, &mut response);
        }
        Self {
            app_state,
            request_context,
            writer,
            response,
            has_status: false,
        }
    }
    pub async fn handle_row(self, data: JsonValue) -> anyhow::Result<PageContext> {
        self.handle_row_with_source(data, None).await
    }

    pub(crate) async fn handle_row_with_source(
        self,
        data: JsonValue,
        span: Option<SourceSpan>,
    ) -> anyhow::Result<PageContext> {
        log::debug!("Handling header row: {data}");
        let Some(component) =
            get_object_str(&data, "component").and_then(|s| HeaderComponent::try_from(s).ok())
        else {
            return self.start_body(data, span).await;
        };
        let file = self.request_context.sql_file.clone();
        let result = match component {
            HeaderComponent::StatusCode => self.status_code(&data).map(PageContext::Header),
            HeaderComponent::HttpHeader => self.add_http_header(&data).map(PageContext::Header),
            HeaderComponent::Redirect => self.redirect(&data),
            HeaderComponent::Json => self.json(&data),
            HeaderComponent::Csv => self.csv(&data).await,
            HeaderComponent::Cookie => self.add_cookie(&data).map(PageContext::Header),
            HeaderComponent::Authentication => self.authentication(data).await,
            HeaderComponent::Download => self.download(&data),
            HeaderComponent::Log => self.log(&data),
        };
        at_statement(result, &file, span)
    }

    pub async fn handle_error(self, err: anyhow::Error) -> anyhow::Result<PageContext> {
        if self.request_context.response_format != ResponseFormat::Html
            || anyhow_error_status(&err).is_some()
        {
            return Err(err);
        }
        // The page hasn't sent its headers. Its length, media type, cookies and
        // other headers belong to the successful response, not the error page.
        let mut error_page = Self::new(self.app_state, self.request_context, self.writer);
        error_page
            .response
            .status(StatusCode::INTERNAL_SERVER_ERROR)
            .insert_header((header::CACHE_CONTROL, "no-store"));
        let mut data = html_data(
            &err,
            &error_page.app_state,
            Some(&error_page.request_context),
            None,
            false,
        );
        data["component"] = json!("error");
        error_page.start_body(data, None).await
    }

    fn status_code(mut self, data: &JsonValue) -> anyhow::Result<Self> {
        let status_code = data
            .as_object()
            .and_then(|m| m.get("status"))
            .with_context(|| "status_code component requires a status")?
            .as_u64()
            .with_context(|| "status must be a number")?;
        let code = u16::try_from(status_code)
            .with_context(|| format!("status must be a number between 0 and {}", u16::MAX))?;
        self.response.status(StatusCode::from_u16(code)?);
        self.has_status = true;
        Ok(self)
    }

    fn insert_header(&mut self, header: impl TryIntoHeaderPair) -> anyhow::Result<()> {
        let pair = header.try_into_pair().map_err(Into::into)?;
        self.response.insert_header(pair);
        Ok(())
    }

    fn append_header(&mut self, header: impl TryIntoHeaderPair) -> anyhow::Result<()> {
        let pair = header.try_into_pair().map_err(Into::into)?;
        self.response.append_header(pair);
        Ok(())
    }

    fn add_http_header(mut self, data: &JsonValue) -> anyhow::Result<Self> {
        let obj = data.as_object().with_context(|| "expected object")?;
        for (name, value) in obj {
            if name == "component" {
                continue;
            }
            let value_str = value
                .as_str()
                .with_context(|| "http header values must be strings")?;
            if name.eq_ignore_ascii_case("location") && !self.has_status {
                self.response.status(StatusCode::FOUND);
                self.has_status = true;
            }
            let header = TryIntoHeaderPair::try_into_pair((name.as_str(), value_str))
                .map_err(|e| anyhow::anyhow!("Invalid header: {name}:{value_str}: {e:#?}"))?;
            self.insert_header(header)?;
        }
        Ok(self)
    }

    fn add_cookie(mut self, data: &JsonValue) -> anyhow::Result<Self> {
        let obj = data.as_object().with_context(|| "expected object")?;
        let name = obj
            .get("name")
            .and_then(JsonValue::as_str)
            .with_context(|| "cookie name must be a string")?;
        let mut cookie = actix_web::cookie::Cookie::named(name);

        let path = obj.get("path").and_then(JsonValue::as_str);
        if let Some(path) = path {
            cookie.set_path(path);
        } else {
            cookie.set_path("/");
        }
        let domain = obj.get("domain").and_then(JsonValue::as_str);
        if let Some(domain) = domain {
            cookie.set_domain(domain);
        }

        let remove = obj.get("remove");
        if remove == Some(&json!(true)) || remove == Some(&json!(1)) {
            cookie.make_removal();
            self.response.cookie(cookie);
            log::trace!("Removing cookie {name}");
            return Ok(self);
        }

        let value = obj
            .get("value")
            .and_then(JsonValue::as_str)
            .with_context(|| "The 'value' property of the cookie component is required (unless 'remove' is set) and must be a string.")?;
        cookie.set_value(value);
        let http_only = obj.get("http_only");
        cookie.set_http_only(http_only !=
```

### Core Architecture Module: `src/utils.rs`
```
use serde_json::{Map, Value};

#[must_use]
pub fn add_value_to_map(
    mut map: Map<String, Value>,
    (key, value): (String, Value),
) -> Map<String, Value> {
    use Value::Array;
    use serde_json::map::Entry::{Occupied, Vacant};
    match map.entry(key) {
        Vacant(vacant) => {
            vacant.insert(value);
        }
        Occupied(mut old_entry) => {
            let mut new_array = if let Array(v) = value { v } else { vec![value] };
            match old_entry.get_mut() {
                Array(old_array) => old_array.append(&mut new_array),
                old_scalar => {
                    new_array.insert(0, old_scalar.take());
                    *old_scalar = Array(new_array);
                }
            }
        }
    }
    map
}

macro_rules! static_filename {
    ($filename:expr) => {
        include_str!(concat!(
            env!("CARGO_MANIFEST_DIR"),
            "/frontend/dist/",
            $filename,
            ".filename.txt"
        ))
    };
}

pub(crate) use static_filename;

```

### Core Architecture Module: `src/webserver/database/sql/statement.rs`
```
//! Immutable SQL-file statements consumed by the executor.

use std::path::PathBuf;

use super::super::csv_import::CsvImport;
use super::super::diagnostic::SqlLocation;
use super::super::sqlpage_expr::{RowExpr, StandaloneExpr};
use super::super::sqlpage_functions::functions::SqlPageFunctionName;

/// A parsed and rewritten SQL file ready for repeated execution.
#[derive(Default)]
pub struct SqlFile {
    pub(in crate::webserver::database) statements: Box<[FileStatement]>,
    pub source_path: PathBuf,
    pub(crate) source: std::sync::Arc<str>,
}

/// One statement in a SQL file.
#[derive(Debug)]
pub(in crate::webserver::database) enum FileStatement {
    Query(Query),
    SetVariable {
        target: VariableName,
        value: Query,
    },
    CsvImport {
        import: CsvImport,
        span: SourceSpan,
    },
    Error {
        cause: std::sync::Arc<anyhow::Error>,
        location: SqlLocation,
    },
}

/// A query and its original source location.
#[derive(Debug, PartialEq)]
pub(in crate::webserver::database) struct Query {
    pub body: QueryBody,
    pub source_span: SourceSpan,
}

/// The legal ways `SQLPage` obtains rows.
///
/// Keeping output expressions inside each variant prevents a synthetic row
/// from containing an expression that requires a database row input.
#[derive(Debug, PartialEq)]
pub(in crate::webserver::database) enum QueryBody {
    Database(DatabaseQuery),
    StaticSimpleSelect(StaticSimpleSelect),
}

/// A statement executed by the configured database.
#[derive(Debug, PartialEq)]
pub(in crate::webserver::database) struct DatabaseQuery {
    pub sql: String,
    /// Evaluated once, in placeholder order, before executing `sql`.
    pub bindings: Box<[StandaloneExpr]>,
    /// JSON decoding flags for the trailing private input columns.
    pub row_input_json: Box<[bool]>,
    /// Evaluated once for every returned database row.
    pub computed_columns: Box<[OutputColumn<RowExpr>]>,
    pub json_columns: Box<[String]>,
}

impl DatabaseQuery {
    /// Whether row evaluation needs the request's existing connection and
    /// must therefore wait until the database stream is closed.
    pub(crate) fn must_buffer_rows(&self) -> bool {
        self.computed_columns
            .iter()
            .any(|column| column.value.contains_function(SqlPageFunctionName::run_sql))
    }
}

/// Execution plan for a documented static simple select.
#[derive(Debug, PartialEq)]
pub(in crate::webserver::database) struct StaticSimpleSelect {
    pub columns: Box<[OutputColumn<StandaloneExpr>]>,
}

/// A named SQLPage-owned output expression.
#[derive(Debug, PartialEq, Eq)]
pub(in crate::webserver::database) struct OutputColumn<Expr> {
    pub name: String,
    pub value: Expr,
}

/// A validated variable name used as the target of a `SET` statement.
#[derive(Debug, PartialEq, Eq)]
pub(in crate::webserver::database) struct VariableName(pub String);

/// A location in the SQL source.
#[derive(Debug, PartialEq, Clone, Copy)]
pub(crate) struct SourceSpan {
    pub start: SourceLocation,
    pub end: SourceLocation,
}

/// A line and column in the SQL source.
#[derive(Debug, PartialEq, Clone, Copy)]
pub(crate) struct SourceLocation {
    pub line: usize,
    pub column: usize,
}

impl From<sqlparser::tokenizer::Location> for SourceLocation {
    fn from(location: sqlparser::tokenizer::Location) -> Self {
        Self {
            line: usize::try_from(location.line).unwrap_or(usize::MAX),
            column: usize::try_from(location.column).unwrap_or(usize::MAX),
        }
    }
}

```

### Core Architecture Module: `examples/SQLPage developer user interface/website/js/code-editor.js`
```
const cdn = "https://cdn.jsdelivr.net/npm/monaco-editor@0.50.0/";

function on_monaco_load() {
  // Create an editor div, display it after the '#code-editor' textarea, hide the textarea, and create a Monaco editor in the div with the contents of the textarea
  // When the form is submitted, set the value of the textarea to the value of the Monaco editor
  const textarea = document.getElementById("code-editor");
  const editorDiv = document.createElement("div");
  editorDiv.style.width = "100%";
  editorDiv.style.height = "700px";
  textarea.parentNode.insertBefore(editorDiv, textarea.nextSibling);
  const monacoConfig = {
    value: textarea.value,
    language: "sql",
  };

  self.MonacoEnvironment = {
    baseUrl: `${cdn}min/`,
  };
  const editor = monaco.editor.create(editorDiv, monacoConfig);
  textarea.style.display = "none";
  const form = textarea.form;
  form.addEventListener("submit", () => {
    textarea.value = editor.getValue();
  });
}

function set_require_config() {
  require.config({ paths: { vs: `${cdn}min/vs` } });
  require(["vs/editor/editor.main"], on_monaco_load);
}
const loader_script = document.createElement("script");
loader_script.src = `${cdn}min/vs/loader.js`;
loader_script.onload = set_require_config;
document.head.appendChild(loader_script);

```

### Core Architecture Module: `examples/official-site/assets/copy-code.js`
```
/** Select the code for the browser's Copy command if clipboard access is unavailable. */
export async function copyCode(code, label) {
  try {
    await navigator.clipboard.writeText(code.textContent);
    return `${label} copied.`;
  } catch {
    code.closest("[tabindex]")?.focus({ preventScroll: true });
    const range = document.createRange();
    range.selectNodeContents(code);
    const selection = window.getSelection();
    selection.removeAllRanges();
    selection.addRange(range);
    return `${label} selected. Use Copy.`;
  }
}

```

### Core Architecture Module: `examples/official-site/assets/highlightjs-launch.js`
```
// Code remains readable while the optional highlighter loads.
if (document.querySelector("pre code")) {
  highlightCode().catch(() => {
    // The CDN may be unavailable.
  });
}

async function highlightCode() {
  const base =
    "https://cdn.jsdelivr.net/npm/@highlightjs/cdn-assets@11.12.0/es";
  const { default: engine } = await import(`${base}/highlight.min.js`);
  await Promise.all(
    ["sql", "json", "handlebars", "nginx"].map(async (language) => {
      if (engine.getLanguage(language)) return;
      if (!document.querySelector(`code.language-${language}`)) return;
      const { default: grammar } = await import(
        `${base}/languages/${language}.min.js`
      );
      engine.registerLanguage(language, grammar);
    }),
  );
  // Replacing a snippet's contents clears a selection made while the CDN loaded.
  const selection = window.getSelection();
  for (const code of document.querySelectorAll("pre code")) {
    if (!selection?.containsNode(code, true)) engine.highlightElement(code);
  }
}

```

### Core Architecture Module: `examples/official-site/assets/landing/js/comparison.js`
```
/** Native scrolling remains available without enhancement, including on touch screens. */
export function initComparison(root, signal) {
  const section = root.querySelector(".comparison-section");
  const track = section.querySelector(".comparison-track");
  const cards = [...track.children];
  const previous = section.querySelector("[data-comparison-previous]");
  const next = section.querySelector("[data-comparison-next]");
  const status = section.querySelector("[data-comparison-status]");
  const motion = matchMedia("(prefers-reduced-motion: reduce)");
  let destination = null;

  function update() {
    const offsets = cards.map((card) => card.offsetLeft);
    const first = offsets.findIndex(
      (left, index) => left + cards[index].offsetWidth > track.scrollLeft + 2,
    );
    const last = offsets.findLastIndex(
      (left) => left < track.scrollLeft + track.clientWidth - 2,
    );
    previous.disabled = track.scrollLeft <= 2;
    next.disabled =
      track.scrollLeft >= track.scrollWidth - track.clientWidth - 2;
    const range =
      first === last ? String(first + 1) : `${first + 1}–${last + 1}`;
    const label = `${range} of ${cards.length} alternatives`;
    // Avoid repeating live announcements during every frame of a smooth scroll.
    if (status.textContent !== label) status.textContent = label;
  }

  function goTo(left) {
    destination = Math.max(
      0,
      Math.min(left, track.scrollWidth - track.clientWidth),
    );
    track.scrollTo({
      left: destination,
      behavior: motion.matches ? "instant" : "smooth",
    });
  }

  function move(direction) {
    // Equal-width grid columns snap one card at a time; native scrolling clamps the ends.
    const step = cards[1].offsetLeft;
    // Repeated clicks advance from the requested card, even while a previous
    // smooth scroll is still exposing a partial card and updating the status.
    const index =
      Math.round((destination ?? track.scrollLeft) / step) + direction;
    goTo(index * step);
  }

  previous.addEventListener("click", () => move(-1), { signal });
  next.addEventListener("click", () => move(1), { signal });
  track.addEventListener("scroll", update, { passive: true, signal });
  const followNativeScroll = () => {
    destination = null;
  };
  track.addEventListener("scrollend", followNativeScroll, { signal });
  track.addEventListener("pointerdown", followNativeScroll, {
    passive: true,
    signal,
  });
  track.addEventListener("wheel", followNativeScroll, {
    passive: true,
    signal,
  });
  const keys = {
    ArrowLeft: () => move(-1),
    ArrowRight: () => move(1),
    Home: () => goTo(0),
    End: () => goTo(track.scrollWidth),
  };
  track.addEventListener(
    "keydown",
    (event) => {
      if (event.target !== track || !keys[event.key]) return;
      event.preventDefault();
      keys[event.key]();
    },
    { signal },
  );
  const observer = new ResizeObserver(() => {
    destination = null;
    update();
  });
  observer.observe(track);
  section.querySelector(".comparison-controls").hidden = false;
  update();
  return () => observer.disconnect();
}

```

### Core Architecture Module: `examples/official-site/assets/landing/js/component-demos.js`
```
import { copyCode } from "../../copy-code.js";
import { initSqlHighlight } from "./sql-highlight.js";
import { initTabs, selectTab } from "./tabs.js";

/** Prepare the next live example before changing the visible preview and SQL. */
export function initComponentDemos(root, signal) {
  const panel = root.querySelector("#demo-panel");
  const viewport = panel.querySelector(".demo-preview");
  const source = root.querySelector("#demo-source");
  const status = root.querySelector(".demo-status");
  const renderSource = initSqlHighlight(source, signal);
  const media = matchMedia("(prefers-reduced-motion: reduce)");
  const picker = root.querySelector(".component-picker");
  let preview = viewport.querySelector("iframe");
  let component = "table";
  let sourceFiles = { main: source.textContent };
  let request;
  let pending;
  let animation;
  let fade;
  let resizePreview;
  const previewHeight = (content) =>
    `${Math.ceil(content.getBoundingClientRect().height) + 2}px`;

  function resizePanel(change, entering = false) {
    const before = panel.getBoundingClientRect().height;
    animation?.cancel();
    fade?.cancel();
    change();
    const after = panel.getBoundingClientRect().height;
    if (media.matches) return;
    if (root.dataset.renderer === "baked") {
      // Retain the entrance fade without relaying every animated height through
      // the page's section and sculpture ResizeObservers.
      if (entering) fade = panel.animate([{ opacity: 0 }, { opacity: 1 }], 180);
      return;
    }
    animation = panel.animate(
      [
        { height: `${before}px`, opacity: entering ? 0 : 1 },
        { height: `${after}px`, opacity: 1 },
      ],
      { duration: 320, easing: "cubic-bezier(0.22, 1, 0.36, 1)" },
    );
  }

  function fitPreview() {
    resizePreview?.disconnect();
    const content = preview.contentDocument?.querySelector(
      "#sqlpage_main_wrapper",
    );
    if (!content) return;
    const fit = () => {
      const height = previewHeight(content);
      if (viewport.style.height !== height)
        resizePanel(() => {
          viewport.style.height = height;
        });
    };
    resizePreview = new ResizeObserver(fit);
    resizePreview.observe(content);
    fit();
  }
  preview.addEventListener("load", fitPreview, { signal });
  fitPreview();

  const copy = root.querySelector("[data-copy-sql]");
  copy.hidden = false;
  copy.addEventListener(
    "click",
    async () => {
      status.textContent = await copyCode(source, "SQL");
    },
    { signal },
  );
  initTabs(
    root.querySelector(".source-tabs"),
    "aria-selected",
    (button) => {
      source.setAttribute("aria-labelledby", button.id);
      status.textContent = "";
      resizePanel(() => {
        void renderSource(sourceFiles[button.dataset.file]);
      });
    },
    signal,
  );

  function loadPreview(frame, requestSignal) {
    return new Promise((resolve, reject) => {
      let observer;
      const abort = () => {
        observer?.disconnect();
        reject(new DOMException("Demo cancelled", "AbortError"));
      };
      requestSignal.addEventListener("abort", abort, { once: true });
      frame.addEventListener(
        "load",
        async () => {
          const document = frame.contentDocument;
          if (!document?.querySelector("#sqlpage_main_wrapper")) {
            reject(new Error("Preview unavailable"));
            return;
          }
          const ready = () => {
            if (document.querySelector("[data-pre-init]")) return;
            observer?.disconnect();
            requestSignal.removeEventListener("abort", abort);
            resolve();
          };
          await document.fonts.ready;
          if (requestSignal.aborted) return;
          observer = new MutationObserver(ready);
          observer.observe(document, { attributes: true, subtree: true });
          ready();
        },
        { once: true, signal: requestSignal },
      );
    });
  }

  async function selectDemo(button) {
    request?.abort();
    pending?.remove();
    fade?.cancel();
    const next = button.dataset.demo;
    if (next === component) {
      panel.removeAttribute("aria-busy");
      return;
    }
    const controller = new AbortController();
    request = controller;
    const incoming = preview.cloneNode(false);
    pending = incoming;
    incoming.title = "Loading SQLPage component demo";
    incoming.setAttribute("aria-hidden", "true");
    incoming.inert = true;
    incoming.loading = "eager";
    const loaded = loadPreview(incoming, controller.signal);
    incoming.src = `/landing-demos/demo.sql?component=${next}`;
    viewport.append(incoming);
    panel.setAttribute("aria-busy", "true");
    status.textContent = "";
    try {
      const [files] = await Promise.all([
        next === "catalog"
          ? null
          : fetch(`/landing-demos/source.sql?component=${next}`, {
              signal: controller.signal,
            }).then((response) => {
              if (!response.ok) throw new Error("Source unavailable");
              return response.json();
            }),
        loaded,
      ]);
      if (controller.signal.aborted) return;
      if (!media.matches) {
        fade = panel.animate([{ opacity: 1 }, { opacity: 0 }], {
          duration: 100,
          fill: "forwards",
        });
        await fade.finished;
      }
      if (controller.signal.aborted) return;
      resizePreview?.disconnect();
      preview.removeEventListener("load", fitPreview);
      const outgoing = preview;
      resizePanel(() => {
        outgoing.remove();
        preview = incoming;
        pending = null;
        component = next;
        incoming.title = "Live SQLPage component demo";
        incoming.removeAttribute("aria-hidden");
        incoming.inert = false;
        viewport.style.height = previewHeight(
          incoming.contentDocument.querySelector("#sqlpage_main_wrapper"),
        );
        panel.dataset.demo = next;
        panel.setAttribute("aria-labelledby", button.id);
        root.querySelector('[data-file="save"]').hidden = next !== "form";
        root.querySelector("#demo-filename").textContent = `${next}.sql`;
        const link = panel.querySelector(".demo-docs");
        link.href = files
          ? `/component.sql?component=${next}`
          : "/components.sql";
        link.firstChild.textContent = files
          ? `Explore the ${next} component `
          : "Browse the component reference ";
        if (files) {
          sourceFiles = { main: files.source, save: files.save_source };
          // Avoid an intermediate one-line loading state or a nested resize.
          const main = root.querySelector("#demo-filename");
          selectTab(root.querySelector(".source-tabs"), main);
          source.setAttribute("aria-labelledby", main.id);
          void renderSource(sourceFiles.main);
        }
      }, true);
      preview.addEventListener("load", fitPreview, { signal });
      fitPreview();
      panel.removeAttribute("aria-busy");
    } catch {
      if (controller.signal.aborted) return;
      controller.abort();
      incoming.remove();
      fade?.cancel();
      panel.removeAttribute("aria-busy");
      selectTab(picker, picker.querySelector(`[data-demo="${component}"]`));
      status.textContent = "The demo could not load. Please try again.";
    }
  }
  initTabs(
    picker,
    "aria-selected",
    (button) => void selectDemo(button),
    signal,
  );
  media.addEventListener(
    "change",
    () => {
      if (media.matches) animation?.cancel();
    },
    { signal },
  );
  return () => {
    request?.abort();
    pending?.remove();
    resizePreview?.disconnect();
    animation?.cancel();
    fade?.cancel();
  };
}

```

### Core Architecture Module: `examples/official-site/assets/landing/js/experience.js`
```
import { initScrollProgress } from "./scroll-progress.js";

/** CDN and WebGL failures are isolated from ordinary page navigation. */
export function initExperience(root) {
  const section = root.querySelector(".experience");
  const mount = root.querySelector(".scene-canvas");
  const hitArea = root.querySelector(".model-interaction");
  const error = root.querySelector(".scene-error");
  const media = matchMedia("(prefers-reduced-motion: reduce)");
  const state = { motion: !media.matches };
  const events = new AbortController();
  let controller, stopScroll;
  let generation = 0;
  let disposed = false;
  function syncMotion() {
    state.motion = !media.matches;
    root.dataset.motion = state.motion ? "on" : "off";
  }
  function setStatus(status) {
    root.dataset.scene = status;
    error.hidden = status !== "error";
    hitArea.dataset.ready = String(status === "ready");
    // The renderer enables input only while the loaded sculpture is visible.
    if (status !== "ready") {
      hitArea.inert = true;
      hitArea.tabIndex = -1;
    }
  }
  function stopScene() {
    controller?.dispose();
    controller = undefined;
  }
  async function startScene() {
    const attempt = ++generation;
    stopScene();
    setStatus("loading");
    try {
      const { createDatabaseScene } = await import("./scene/database-scene.js");
      if (disposed || attempt !== generation) return;
      controller = createDatabaseScene({
        mount,
        hitArea,
        getState: () => state,
        onReady() {
          if (disposed || attempt !== generation) return;
          setStatus("ready");
        },
        onError() {
          if (disposed || attempt !== generation) return;
          setStatus("error");
          // Allow a synchronous constructor callback to return before disposal.
          queueMicrotask(() => {
            if (!disposed && attempt === generation) stopScene();
          });
        },
      });
    } catch (cause) {
      if (disposed || attempt !== generation) return;
      console.error("SQLPage scene failed to load", cause);
      stopScene();
      setStatus("error");
    }
  }
  stopScroll = initScrollProgress(section, state);
  syncMotion();
  media.addEventListener("change", syncMotion, { signal: events.signal });
  root
    .querySelector("[data-retry]")
    .addEventListener("click", startScene, { signal: events.signal });
  root
    .querySelector(".brand")
    .addEventListener("click", () => controller?.reset(), {
      signal: events.signal,
    });
  void startScene();
  return () => {
    disposed = true;
    generation++;
    events.abort();
    stopScroll?.();
    stopScene();
  };
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1718** (2026-12-11): **"Targeted row id anchor is above title when freeze_headers=true" is back**
  *Symptoms*: ### SQL file that shows the bug  ```sql see https://github.com/sqlpage/SQLPage/issues/840 ```  ### What happens  bug https://github.com/sqlpage/SQLPage/issues/840 is back in v0.46.3  ### What you expected  _No response_  ### Database  SQLite  ### Database version  3  ### SQLPage version  v0.48.0  ### Last SQLPage version where it worked  ?  ### Anything else  _No response_
  **Post-Mortem & Fix Analysis**:
  > Hello ! If you think https://github.com/sqlpage/SQLPage/issues/840 should be reopened, then could you please explain why, directly in that issue thread ?

- **Issue #1717** (2026-12-11): **table shows all columns when freeze_headers=FALSE**
  *Symptoms*: ### SQL file that shows the bug  ```sql SELECT	'table' AS component 	,TRUE as search 	,'Suchbegriff...' as search_placeholder 	,TRUE as border 	,TRUE as small 	,TRUE as sort         ,TRUE as hover         ,TRUE as striped_rows 	,FALSE as freeze_headers ;  SELECT TABNAME AS TABLENAME, RECCOUNT as RECORDCOUNT  FROM TABLES; ```  ### What happens  table shows all columns when freeze_headers=FALSE  ### What you expected  _No response_  ### Database  SQLite  ### Database version  3  ### SQLPage version  v0.47.0  ### Last SQLPage version where it worked  ?  ### Anything else  _No response_
  **Post-Mortem & Fix Analysis**:
  > Hello ! Can you explain your issue ? Maybe provide a screenshot and a few words about what you expect and what you are seeing instead ? I do no *table shows all columns when freeze_headers=FALSE*. Freezing headers ensures the title row at the top of a table always stays visible, it is not supposed to hide columns...
  > Here is a screenshot:  FALSE as freeze_headers <img width="723" height="2419" alt="FALSE as freeze_headers" src="https://github.com/user-attachments/assets/5c77cef5-72cd-4151-afc5-c8d52c959d53" />  TRUE as freeze_headers <img width="720" height="1217" alt="TRUE as freeze_headers" src="https://github.com/user-attachments/assets/855b84cb-c169-400d-822c-c06b088da04a" />  Here is the sql source: select  'shell'  as component 	,'table test' as title 	,'database' as icon 	,'fluid' as layout 	,'v0.0.1 &#169; 2026 &#128119; build with **[SQLPage](https://sql-page.com)**' as footer  drop table if exists tables;  create table if not exists tables ( 	TABNAME TEXT, 	RECCOUNT INTEGER );  insert into tables( 	TABNAME, 	RECCOUNT ) values ('ADR',124598), ('AFA',9766), ('AFAMNT',858668), ('NAEEW',858668), ('ANGEIEL',858668), ('ANSPR',858668), ('AUFMFO',858668), ('BAB',78678767), ('BBAFIST',78678767), ('BBAPARA',78678767), ('BMPVERW',78678767), ('BUCHSA',78678767), ('BUERGFIST',78678767), ('BWADETAIL',7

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

### Incident Patch 1: `193aef90` (2026-12-20)
**Commit Message**: Match database-backed file paths exactly to prevent OIDC path bypass (#1727)

* Match database-backed file paths exactly

Compare the stored sqlpage_files path with the requested path in Rust so a database collation cannot resolve a request to a differently spelled file. This prevents OIDC protected-path bypasses through case, accent, or Unicode aliases.

* Clarify security fix changelog entry

* Make database alias regression test exercise folding collations

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -2,6 +2,9 @@
 
 ## unreleased
 
+- **Security fix: OIDC-protected pages could be opened without login when stored in `sqlpage_files`.** Affected: sites with custom `oidc_protected_paths` (not the default `/`) that store protected files in the database on MySQL, MariaDB, SQL Server or another case- or accent-insensitive collation. Impact: an unauthenticated visitor could open a protected page by using a differently cased or accented spelling of its path. Database file paths are now matched exactly, including case and accents. Everyone else is unaffected.
+  - If you cannot upgrade immediately, set `oidc_protected_paths` to `["/"]` and `oidc_public_paths` to `[]` to require login for all pages.
+  - Thanks to [@ucsurf](https://github.com/ucsurf) for reporting this.
 - Buttons can display inline badges or notification indicators with the `badge` property. ([#1471](https://github.com/sqlpage/SQLPage/pull/1471))
 
 - Add custom HTML attributes to forms, buttons, datagrids, cards, lists and tables with `html_attributes` (`_sqlpage_html_attributes` on table rows). Check queries using `SELECT *` for these newly interpreted columns before upgrading. ([#631](https://github.com/sqlpage/SQLPage/issues/631))
```

**File**: `README.md` (modified, +1/-0)
```diff
@@ -310,6 +310,7 @@ CREATE TABLE sqlpage_files(
 
 Make sure to update `last_modified` every time you update the contents of a file (or do it inside a TRIGGER).
 SQLPage will re-parse a file from the database only when it has been modified.
+File paths are matched exactly, including letter case, independently of the database collation.
 For static files, SQLPage uses this timestamp for the HTTP `Last-Modified` header.
 Store timestamps in UTC. Browsers cannot distinguish versions modified in the same second using this header.
 
```

**File**: `src/filesystem.rs` (modified, +108/-23)
```diff
@@ -355,7 +355,7 @@ impl DbFsQueries {
 
     async fn make_last_modified_query(db: &Database) -> anyhow::Result<AnyStatement<'static>> {
         let last_modified_query = format!(
-            "SELECT last_modified from sqlpage_files WHERE path = {}",
+            "SELECT path, last_modified from sqlpage_files WHERE path = {}",
             make_placeholder(db.info.kind, 1),
         );
         let param_types: &[AnyTypeInfo; 1] = &[<str as Type<Postgres>>::type_info().into()];
@@ -365,7 +365,7 @@ impl DbFsQueries {
 
     async fn make_read_file_query(db: &Database) -> anyhow::Result<AnyStatement<'static>> {
         let read_file_query = format!(
-            "SELECT contents from sqlpage_files WHERE path = {}",
+            "SELECT path, contents from sqlpage_files WHERE path = {}",
             make_placeholder(db.info.kind, 1),
         );
         let param_types: &[AnyTypeInfo; 1] = &[<str as Type<Postgres>>::type_info().into()];
@@ -375,7 +375,7 @@ impl DbFsQueries {
 
     async fn make_exists_query(db: &Database) -> anyhow::Result<AnyStatement<'static>> {
         let exists_query = format!(
-            "SELECT 1 from sqlpage_files WHERE path = {}",
+            "SELECT path from sqlpage_files WHERE path = {}",
             make_placeholder(db.info.kind, 1),
         );
         let param_types: &[AnyTypeInfo; 1] = &[<str as Type<Postgres>>::type_info().into()];
@@ -387,10 +387,11 @@ impl DbFsQueries {
         app_state: &AppState,
         path: &Path,
     ) -> anyhow::Result<Option<DateTime<Utc>>> {
+        let requested = database_path(path);
         let Some(row) = self
             .last_modified
             .query()
-            .bind(path.display().to_string())
+            .bind(&requested)
             .fetch_optional(&app_state.db.connection)
             .await
             .with_context(|| {
@@ -402,10 +403,20 @@ impl DbFsQueries {
         else {
             return Ok(None);
         };
+        let stored_path: String = row.try_get(0).with_context(|| {
+            format!(
+                "Unable to decode the path of {} from the database",
+                path.display()
+            )
+        })?;
+        if stored_path != requested {
+            log_database_path_mismatch(&stored_path, path);
+            return Ok(None);
+        }
         // PostgreSQL TIMESTAMP and SQL Server DATETIME2 store no time zone.
-        row.try_get::<Option<DateTime<Utc>>, _>(0)
+        row.try_get::<Option<DateTime<Utc>>, _>(1)
             .or_else(|_| {
-                row.try_get::<Option<NaiveDateTime>, _>(0)
+                row.try_get::<Option<NaiveDateTime>, _>(1)
                     .map(|time| time.map(|t| t.and_utc()))
             })
             .with_context(|| {
@@ -418,47 +429,121 @@ impl DbFsQueries {
 
     async fn read_file(&self, app_state: &AppState, path: &Path) -> anyhow::Result<Vec<u8>> {
         log::debug!("Reading file {} from the database", path.display());
+        let requested = database_path(path);
         self.read_file
-            .query_as::<(Vec<u8>,)>()
-            .bind(path.display().to_string())
+            .query_as::<(String, Vec<u8>)>()
+            .bind(&requested)
             .fetch_optional(&app_state.db.connection)
             .await
             .map_err(anyhow::Error::from)
-            .and_then(|modified| {
-                if let Some((modified,)) = modified {
-                    Ok(modified)
-                } else {
+            .and_then(|row| match row {
+                Some((stored_path, contents)) if stored_path == requested => Ok(contents),
+                Some((stored_path, _)) => {
+                    log_database_path_mismatch(&stored_path, path);
                     Err(ErrorWithStatus {
                         status: actix_web::http::StatusCode::NOT_FOUND,
                     }
                     .into())
                 }
+                None => Err(ErrorWithStatus {
+                    status: actix_web::http::StatusCode::NOT_FOUND,
+                }
+                .into()),
             })
             .with_context(|| format!("Unable to read {} from the database", path.display()))
     }
 
     async fn file_exists(&self, app_state: &AppState, path: &Path) -> anyhow::Result<bool> {
-        let query = self
-            .exists
-            .query_as::<(i32,)>()
-            .bind(path.display().to_string());
+        let requested = database_path(path);
+        let query = self.exists.query_as::<(String,)>().bind(&requested);
         log::trace!(
             "Checking if file {} exists by executing query: \n\
             {}\n\
             with parameters: {:?}",
             path.display(),
             self.exists.sql(),
-            (path,)
+            (&requested,)
         );
         let result = query.fetch_optional(&app_state.db.connection).await;
         log::debug!("DB File exists result: {result:?}");
-        result.map(|result| result.is_some()).with_context(|| {
-     
```

**File**: `tests/core/path_aliases.rs` (modified, +79/-1)
```diff
@@ -1,6 +1,9 @@
 use actix_web::{body::to_bytes, http::StatusCode};
+use sqlpage::AppState;
+use sqlpage::webserver::{database::SupportedDatabase, make_placeholder};
+use sqlx::executor::Executor as _;
 
-use crate::common::{response_with, test_config};
+use crate::common::{make_app_data_from_config, response_with, response_with_data, test_config};
 
 async fn assert_sql_response(path: &str, expected_status: StatusCode) {
     let response = match response_with(path, test_config()).await {
@@ -52,3 +55,78 @@ async fn windows_trailing_dot_sql_alias_is_forbidden() {
 async fn windows_ntfs_stream_sql_alias_is_forbidden() {
     assert_windows_alias_response("/tests/core/sql_source.sql::$DATA", StatusCode::FORBIDDEN).await;
 }
+
+#[actix_web::test]
+async fn database_file_path_aliases_are_not_resolved() {
+    let stored_path = "keys_alias/secret.sql";
+    let mut config = test_config();
+    if config.database_url.starts_with("sqlite") {
+        config.database_url =
+            "sqlite://file:test_database_file_path_aliases?mode=memory&cache=shared".to_string();
+    }
+    let state = AppState::init(&config).await.unwrap();
+    // Only engines whose default collation folds these aliases reach the exact
+    // path check. SQLite needs an explicit NOCASE column to fold them.
+    let aliases: &[(&str, &str)] = match state.db.info.database_type {
+        SupportedDatabase::Sqlite => {
+            state
+                .db
+                .connection
+                .execute(
+                    "CREATE TABLE sqlpage_files(path VARCHAR(255) NOT NULL PRIMARY KEY COLLATE NOCASE, \
+                     contents BLOB, last_modified TIMESTAMP DEFAULT CURRENT_TIMESTAMP)",
+                )
+                .await
+                .unwrap();
+            &[
+                ("KEYS_ALIAS/SECRET.SQL", "KEYS_ALIAS/SECRET.SQL"),
+                (
+                    "\u{212A}eys_alias/secret.sql",
+                    "%E2%84%AAeys_alias/secret.sql",
+                ),
+            ]
+        }
+        SupportedDatabase::MySql => &[
+            ("KEYS_ALIAS/SECRET.SQL", "KEYS_ALIAS/SECRET.SQL"),
+            ("k\u{e9}ys_alias/secret.sql", "k%C3%A9ys_alias/secret.sql"),
+        ],
+        SupportedDatabase::Mssql => &[("KEYS_ALIAS/SECRET.SQL", "KEYS_ALIAS/SECRET.SQL")],
+        _ => return,
+    };
+    super::store_file_in_db(
+        &state,
+        stored_path,
+        b"select 'text' as component, 'SQL executed' as contents;",
+    )
+    .await;
+    let data = make_app_data_from_config(config).await.unwrap();
+
+    let lookup_sql = format!(
+        "SELECT path FROM sqlpage_files WHERE path = {}",
+        make_placeholder(state.db.info.kind, 1)
+    );
+    for &(alias, url) in aliases {
+        let resolved = sqlx::query_as::query_as::<_, (String,)>(&lookup_sql)
+            .bind(alias)
+            .fetch_optional(&state.db.connection)
+            .await
+            .unwrap();
+        assert_eq!(
+            resolved.as_ref().map(|(path,)| path.as_str()),
+            Some(stored_path),
+            "the database collation must resolve {alias:?} to the stored path"
+        );
+
+        let response = response_with_data(format!("/{url}"), data.clone())
+            .await
+            .unwrap()
+            .into_parts()
+            .1;
+        assert_eq!(response.status(), StatusCode::NOT_FOUND, "{url}");
+        let body = to_bytes(response.into_body()).await.unwrap();
+        assert!(
+            !String::from_utf8_lossy(&body).contains("SQL executed"),
+            "{url}"
+        );
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #1727** (2026-12-20): Match database-backed file paths exactly to prevent OIDC path bypass (@lovasoa)
- **PR #1724** (2026-12-15): Support custom HTML attributes on components and rows (@lovasoa)
- **PR #1723** (2026-12-15): Clarify severity for HTML injection and arbitrary JavaScript execution (@lovasoa)
- **PR #1722** (2026-12-14): Prevent GeoJSON features from inserting HTML into map credits (@lovasoa)
- **PR #1721** (2026-12-13): Keep charts MIT-licensed and fix fresh Cargo installs with updated dependencies (@lovasoa)
- **PR #1720** (2026-12-11): Temporary Tabler workaround: Keep frozen table headers opaque (@lovasoa)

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

## X. Match database-backed file paths exactly to prevent OIDC path bypass

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sqlpage/SQLPage. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `193aef90`: Match database-backed file paths exactly to prevent OIDC path bypass. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **Security fix: OIDC-protected pages could be opened without login when stored in `sqlpage_files`.** Affected: sites with custom `oidc_protected_paths` (not the default `/`) that store protected files in the database on MySQL, MariaDB, SQL Server or another case- or accent-insensitive collation. Impact: an unauthenticated visitor could open a protected page by using a differently cased or accented spelling of its path. Database file paths are now matched exactly, including case and accents. Everyone else is unaffected.
  - If you cannot upgrade immediately, set `oidc_protected_paths` to `["/"]` and `oidc_public_paths` to `[]` to require login for all pages.
  - Thanks to [@ucsurf](https://github.com/ucsurf) for reporting this.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `193aef90` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
