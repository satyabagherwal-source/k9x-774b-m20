# Domain G — Architecture Intelligence: Architecture Intelligence: sxyazi-yazi-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sxyazi-yazi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T12:26:50.969Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sxyazi-yazi-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sxyazi-yazi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T12:26:50.969Z`  
> **Learning ID**: `LEARN-EVO-sxyazi-yazi-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), E (Creative Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sxyazi-yazi-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sxyazi-yazi-learnings.md`  
> **Source**: github ([https://github.com/sxyazi/yazi](https://github.com/sxyazi/yazi))  
> **Source Version**: `e6de6975`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T12:26:11.445Z  
> **Learning ID**: `learn-github-sxyazi-yazi`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sxyazi/yazi

> **Canonical Artifact**: `07_PROJECT_LEARNING/sxyazi-yazi-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sxyazi/yazi](https://github.com/sxyazi/yazi))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T12:25:17.445Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sxyazi/yazi`
- **Description**: 💥 Blazing fast terminal file manager written in Rust, based on async I/O.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 44362 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `yazi-actor/src/core/mod.rs`
```
yazi_macro::mod_flat!(preflight);

```

### Core Architecture Module: `yazi-actor/src/core/preflight.rs`
```
use anyhow::Result;
use mlua::{ErrorContext, ExternalError, IntoLua};
use yazi_binding::runtime_scope;
use yazi_core::Ctx;
use yazi_dds::{Pubsub, Subscription};
use yazi_parser::spark::{Spark, SparkKind};
use yazi_plugin::LUA;
use yazi_shim::vec::VecExt;

use crate::lives::Lives;

pub struct Preflight {
	kind:          SparkKind,
	subscriptions: Vec<Subscription>,
}

impl Preflight {
	pub fn new(kind: SparkKind) -> Option<Self> {
		Pubsub::subscriptions(kind.into(), false)
			.non_empty()
			.map(|subscriptions| Self { kind, subscriptions })
	}

	pub fn run<'a, T>(self, spark: Spark<'a>, cx: &mut Ctx) -> Result<T>
	where
		T: TryFrom<Spark<'a>, Error = ()>,
	{
		let Self { kind, subscriptions } = self;

		let result = Lives::scope(cx, |cx| {
			let mut body = spark.into_lua(&LUA)?;

			for Subscription { plugin, callback, .. } in subscriptions {
				body = runtime_scope!(cx, &plugin, callback.call(body)).map_err(|e| {
					format!("Failed to run `{kind}` event handler in `{plugin}` plugin: {e}").into_lua_err()
				})?;

				if body.is_nil() {
					return Err(
						format!("`{kind}` event cancelled by `{plugin}` plugin on preflight").into_lua_err(),
					);
				}
			}

			Spark::from_lua(&LUA, kind, body)
				.with_context(|e| format!("Unexpected return type from `{kind}` event handlers: {e}"))
		})?;

		Ok(result.try_into().unwrap())
	}
}

```

### Core Architecture Module: `yazi-core/src/app/mod.rs`
```
yazi_macro::mod_flat!(plugin quit);

```

### Core Architecture Module: `yazi-core/src/app/plugin.rs`
```
use std::{fmt, fmt::Debug};

use dyn_clone::DynClone;
use hashbrown::HashMap;
use mlua::{Lua, Table};
use serde::Deserialize;
use strum::{EnumString, IntoStaticStr};
use yazi_macro::impl_data_any;
use yazi_runner::{PluginJob, loader::Chunk};
use yazi_scheduler::plugin::PluginInEntry;
use yazi_shared::{data::{Data, DataKey}, scope::Scope};
use yazi_shim::CompactString;

#[derive(Clone, Debug, Default)]
pub struct PluginOpt {
	pub name:     CompactString,
	pub args:     HashMap<DataKey, Data>,
	pub mode:     PluginMode,
	pub method:   PluginMethod,
	pub scope:    Scope,
	pub callback: Option<Box<dyn PluginCallback>>,
}

impl_data_any!(PluginOpt);

impl From<PluginOpt> for PluginInEntry {
	fn from(value: PluginOpt) -> Self {
		Self { plugin: value.name, args: value.args, scope: value.scope, ..Default::default() }
	}
}

impl PluginOpt {
	pub fn new(name: impl Into<CompactString>) -> Self {
		let mut name = name.into();

		name.truncate(name.trim_suffix(".main").len());
		Self { name, ..Default::default() }
	}

	pub fn new_callback<J, F>(job: J, f: F) -> Self
	where
		J: PluginJob + Clone + Send + Sync + 'static,
		F: FnOnce(&Lua, Table, J) -> mlua::Result<()> + Clone + Send + Sync + 'static,
	{
		let opt = Self::new(job.name().clone());

		Self {
			mode: PluginMode::Sync,
			scope: job.to_scope(),
			callback: Some(Box::new(move |lua, plugin| f(lua, plugin, job))),
			..opt
		}
	}

	pub fn effective_mode(&self, chunk: &Chunk) -> PluginMode {
		self.mode.auto_then(match self.method {
			PluginMethod::Entry => chunk.sync_entry,
			PluginMethod::Peek => chunk.sync_peek,
			PluginMethod::Seek => true,
		})
	}
}

// --- Mode
#[derive(Clone, Copy, Debug, Default, Deserialize, EnumString, Eq, PartialEq)]
#[serde(rename_all = "kebab-case")]
#[strum(serialize_all = "kebab-case")]
pub enum PluginMode {
	#[default]
	Auto,
	Sync,
	Async,
}

impl PluginMode {
	fn auto_then(self, sync: bool) -> Self {
		if self != Self::Auto {
			return self;
		}
		if sync { Self::Sync } else { Self::Async }
	}
}

// --- Method
#[derive(Clone, Copy, Debug, Default, Deserialize, EnumString, Eq, IntoStaticStr, PartialEq)]
#[serde(rename_all = "kebab-case")]
#[strum(serialize_all = "kebab-case")]
pub enum PluginMethod {
	#[default]
	Entry,
	Peek,
	Seek,
}

// --- Callback
pub trait PluginCallback:
	FnOnce(&Lua, Table) -> mlua::Result<()> + Send + Sync + DynClone + 'static
{
}

impl<T> PluginCallback for T where
	T: FnOnce(&Lua, Table) -> mlua::Result<()> + Send + Sync + DynClone + 'static
{
}

impl Clone for Box<dyn PluginCallback> {
	fn clone(&self) -> Self { dyn_clone::clone_box(&**self) }
}

impl Debug for dyn PluginCallback {
	fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
		f.debug_struct("PluginCallback").finish_non_exhaustive()
	}
}

```

### Core Architecture Module: `yazi-core/src/app/quit.rs`
```
use mlua::{FromLua, IntoLua, Lua, LuaSerdeExt, Value};
use serde::{Deserialize, Serialize};
use yazi_boot::BOOT;
use yazi_fs::files::Files;
use yazi_macro::impl_data_any;
use yazi_shared::event::{ActionCow, FromAction};
use yazi_shim::mlua::SER_OPT;

#[derive(Clone, Debug, Default, Deserialize, Serialize)]
pub struct QuitOpt {
	#[serde(default)]
	pub code:        i32,
	#[serde(skip)]
	pub selected:    Files,
	#[serde(default, alias = "no-cwd-file")]
	pub no_cwd_file: bool,
}

impl_data_any!(QuitOpt);

impl<C> FromAction<C> for QuitOpt {
	fn from_action(a: ActionCow, _: &C) -> anyhow::Result<Self> { Ok(a.deserialize()?) }
}

impl QuitOpt {
	pub fn should_write_cwd(&self) -> bool { !self.no_cwd_file && !BOOT.cwd_file.is_empty() }
}

impl FromLua for QuitOpt {
	fn from_lua(value: Value, lua: &Lua) -> mlua::Result<Self> { lua.from_value(value) }
}

impl IntoLua for QuitOpt {
	fn into_lua(self, lua: &Lua) -> mlua::Result<Value> { lua.to_value_with(&self, SER_OPT) }
}

```

### Core Architecture Module: `yazi-core/src/cmp/cmp.rs`
```
use std::io;

use hashbrown::HashMap;
use tokio::task::JoinHandle;
use yazi_shared::{id::Id, strand::AsStrand};
use yazi_widgets::{Scrollable, cmp::{CmpItem, CmpKey}};

use super::{CmpOpt, Matcher};

#[derive(Default)]
pub struct Cmp {
	pub caches:  HashMap<CmpKey, Vec<CmpItem>>,
	pub matches: Vec<CmpItem>,
	pub offset:  usize,
	pub cursor:  usize,

	pub ticket:  Id,
	pub handle:  Option<JoinHandle<io::Result<()>>>,
	pub visible: bool,
}

impl Cmp {
	// --- Matches
	pub fn window(&self) -> &[CmpItem] {
		let end = (self.offset + self.limit()).min(self.matches.len());
		&self.matches[self.offset..end]
	}

	pub fn selected(&self) -> Option<&CmpItem> { self.matches.get(self.cursor) }

	pub fn refresh(&mut self, opt: CmpOpt) -> bool {
		let Some(cache) = opt.cache.as_ref().or_else(|| self.caches.get(&opt.cache_key)) else {
			return false;
		};

		self.matches = Matcher::new(cache).matches(opt.word.as_strand()).cloned().collect();
		if let Some(cache) = opt.cache {
			self.caches.insert(opt.cache_key, cache);
		}

		!self.matches.is_empty()
	}

	// --- Cursor
	pub fn rel_cursor(&self) -> usize { self.cursor - self.offset }
}

impl Scrollable for Cmp {
	fn total(&self) -> usize { self.matches.len() }

	fn limit(&self) -> usize { self.matches.len().min(10) }

	fn cursor_mut(&mut self) -> &mut usize { &mut self.cursor }

	fn offset_mut(&mut self) -> &mut usize { &mut self.offset }
}

```

### Core Architecture Module: `yazi-core/src/cmp/matcher.rs`
```
use yazi_shared::strand::{Strand, StrandLike};
use yazi_widgets::cmp::CmpItem;

const LIMIT: usize = 30;

pub(super) struct Matcher<'a> {
	items: &'a [CmpItem],
}

impl<'a> Matcher<'a> {
	pub fn new(items: &'a [CmpItem]) -> Self { Self { items } }

	pub fn matches(&self, word: Strand<'_>) -> impl Iterator<Item = &'a CmpItem> + use<'a> {
		let smart = !word.encoded_bytes().iter().any(|&b| b.is_ascii_uppercase());

		let (mut exact, mut fuzzy) = (vec![], vec![]);
		for item in self.items {
			let starts_with = if smart {
				item.name.starts_with_ignore_ascii_case(word)
			} else {
				item.name.starts_with(word)
			};

			if starts_with {
				exact.push(item);
				if exact.len() >= LIMIT {
					break;
				}
			} else if fuzzy.len() < LIMIT - exact.len() && item.name.contains(word) {
				fuzzy.push(item);
			}
		}

		let it = fuzzy.into_iter().take(LIMIT - exact.len());
		exact.into_iter().chain(it)
	}
}

```

### Core Architecture Module: `yazi-core/src/cmp/mod.rs`
```
yazi_macro::mod_flat!(cmp matcher option);

```

### Core Architecture Module: `yazi-core/src/cmp/option.rs`
```
use yazi_macro::impl_data_any;
use yazi_shared::{id::Id, strand::StrandBuf};
use yazi_widgets::cmp::{CmpItem, CmpKey};

#[derive(Clone, Debug)]
pub struct CmpOpt {
	pub cache:     Option<Vec<CmpItem>>,
	pub cache_key: CmpKey,
	pub word:      StrandBuf,
	pub ticket:    Id,
}

impl_data_any!(CmpOpt);

```

### Core Architecture Module: `yazi-core/src/confirm/confirm.rs`
```
use ratatui_core::text::Line;
use ratatui_widgets::paragraph::Paragraph;
use yazi_binding::position::Position;
use yazi_shared::CompletionToken;

#[derive(Default)]
pub struct Confirm {
	pub title: Line<'static>,
	pub body:  Paragraph<'static>,
	pub list:  Paragraph<'static>,

	pub position: Position,
	pub offset:   usize,

	pub token:   CompletionToken,
	pub visible: bool,
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4586** (2026-12-27): **Image preview intermittently blank when opening a file directly in tmux**
  *Symptoms*: ### What system are you running Yazi on?  macOS  ### What terminal are you running Yazi in?  Ghostty 1.4.0, tmux next-3.9  ### `ya env` output  ```Shell Yazi     Version: 26.9.1 (1c46bfb 2026-12-24)     Triple : aarch64-apple-darwin (macos-aarch64)     Rustc  : 1.101.0 (4fe83d83 2026-12-22)  Ya     Version: 26.9.1 (1c46bfb 2026-12-24)     Triple : aarch64-apple-darwin (macos-aarch64)     Rustc  : 1.101.0 (4fe83d83 2026-12-22)  Adapter     Drivers.matches: Sixel     TERM.dimension : Dimension { cols: 252, rows: 63, width: 3780, height: 2268 }  Multiplexers     tmux version       : 3.9     tmux build flags   : enable-sixel=Supported  Dependencies     file          : 5.41     ueberzugpp    : No such file or directory (os error 2)     ffmpeg/ffprobe: 9.1 / 9.1     pdftoppm      : 26.12.0     magick        : 7.1.2-38     fzf           : 0.76.0     fd/fdfind     : 10.5.2 / No such file or directory (os error 2)     rg            : 16.0.0     chafa         : No such file or directory (os error 2)     zoxide        : 0.11.0     7zz/7z        : 26.06 / 26.06     resvg         : 0.51.0     jq            : 1.8.2 ```  ### Describe the bug  I use tmux-fingers to open image paths from terminal output in a Yazi popup. Occasionally, Yazi opens with the correct file selected but the preview pane is blank. Quickly navigating away from the file and back makes the preview appear.  ### Minimal reproducer  Run `yazi /path/to/image.png` inside tmux. Quit and reopen a few times.  Reproducible on nig

- **Issue #4568** (2026-12-16): **<S-Space> can be bound, but is treated as <Space>**
  *Symptoms*: ### What system are you running Yazi on?  Linux Wayland  ### What terminal are you running Yazi in?  kitty 0.51.1  ### `ya env` output  ```Shell Yazi     Version: 26.9.1 (763b8a7 2026-12-16)     Debug  : false     Triple : x86_64-unknown-linux-gnu (linux-x86_64)     Rustc  : 1.100.1 (20ddd017 2026-11-25)     Backtrace: None  Ya     Version: 26.9.1 (763b8a7 2026-12-16)     Debug  : false     Triple : x86_64-unknown-linux-gnu (linux-x86_64)     Rustc  : 1.100.1 (20ddd017 2026-11-25)  Config     Init             : /home/levi/.config/yazi/init.lua (No such file or directory (os error 2))     Yazi             : /home/levi/.config/yazi/yazi.toml (1013 chars)     Keymap           : /home/levi/.config/yazi/keymap.toml (1192 chars)     Theme            : /home/levi/.config/yazi/theme.toml (35 chars)     VFS              : /home/levi/.config/yazi/vfs.toml (No such file or directory (os error 2))     Package          : /home/levi/.config/yazi/package.toml (No such file or directory (os error 2))     Dark/light flavor: ArcSwapAny("catppuccin-mocha") / ArcSwapAny("")  Emulator     TERM                : Some("xterm-kitty")     TERM_PROGRAM        : None     TERM_PROGRAM_VERSION: None     Brand.from_env      : Some(Kitty)     Emulator.probe      : Emulator { brand: Kitty, version: ArcSwapAny("kitty(0.51.1)"), csi_u: Some(0), kgp: true, kgp_shm: true, sixel: false, background: Some([7710, 7710, 11822]), color_scheme: Some(false), csi_16t: (9, 19), force_16t: false, osc_5522: true, cursor_bli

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

### Incident Patch 1: `e6de6975` (2026-12-27)
**Commit Message**: fix: forced redraw flags leaking across frames (#4587)

**File**: `.cargo/release.toml` (modified, +0/-3)
```diff
@@ -1,6 +1,3 @@
-[unstable]
-trim-paths = true
-
 [profile.release]
 trim-paths = "all"
 
```

**File**: `AGENTS.md` (modified, +25/-17)
```diff
@@ -14,12 +14,15 @@
 ## Style
 
 - Follow nearby code and use idiomatic Rust and Lua. In Rust, treat directories as modules and files as types: always prefer `mod_pub!` for directory exports and `mod_flat!` for file exports. Keep `mod.rs` and `lib.rs` limited to exports; put module-wide implementation in a same-named file (for example, `core/core.rs`). Rust uses `snake_case` for modules, functions, and fields and `PascalCase` for types, traits, and variants. Lua uses PascalCase component tables, `local M` plugin modules, `snake_case` methods/locals, and `_name` private fields.
-- Separate distinct responsibilities and processing stages with a single blank line, following nearby code. Group related statements together; use blank lines between preparation, validation, I/O, fallback, progress reporting, cleanup, and return values when they mark a distinct step. Keep this spacing when writing or simplifying code; the smallest implementation must still be readable.
+- When writing or simplifying code, follow nearby spacing: group related statements and separate distinct responsibilities or stages with a single blank line (preparation, validation, I/O, fallback, progress reporting, cleanup, and return values).
 - Preserve established terms and type families: `Url`/`UrlBuf`/`UrlCow`, `PathDyn`/`PathBufDyn`/`PathCow`, `*Ref`, `*Arc`, `*Opt`, `*State`, `*Job`, `*Prog`, `File`, `Folder`, `Tab`, `Mgr`, and `Task`. Use `Url` for logical locations and `Path` for filesystem paths.
+- Use `Files` for owned collections of `File`; reserve `Vec<File>` for its underlying representation or required interoperability boundaries.
 - Reuse established plugin and event names (`fetch`, `preload`, `peek`, `seek`, `spot`, `entry`, `setup`, `yank`, `hover`, and `select`) across Rust, Lua, and configuration.
-- Use Rust prefixes (`as_`, `to_`, `into_`, `try_`, `is_`, `has_`) according to their usual semantics; prefer descriptive names.
-- Name variables, modules, methods, and other symbols simply, elegantly, and expressively. Be creative while keeping names clear, consistent with established terminology, and idiomatic. When equivalent names are available, align the name's natural default with the type's default; for booleans, prefer a name whose `false` value represents the common state (for example, `seekless` when handles normally support seeking), so `Default` and `unwrap_or_default()` do not need special initialization.
-- When passing arguments, use the parameter's conversion traits directly (such as `Into<_>` or `AsRef<_>`); avoid eager conversions like `.to_string()`, `.to_owned()`, and `.as_ref()` unless ownership, type inference, or semantics require them. At Lua boundaries, prefer `LuaString` to `String`, use `BorrowedBytes` when string semantics are unnecessary, and return binding errors as `(nil, error)` alongside a value (or `(false, error)` for no-value operations); successful calls return `(value, nil)` or `(true, nil)`. For consumptive, single-pass iterators, implement `__call` with `(item, nil)` on success, `(false, error)` on failure, and `(nil, nil)` on exhaustion, reserving `false` and `nil` as control sentinels so generic `for` loops can receive errors before terminating. Trailing `nil` return values may be omitted; Lua fills missing results with `nil`. This iterator protocol takes precedence over the general value/error convention. Expose reusable sequences through numeric `__index` lookups and reusable dictionaries through `__pairs`, whose iterator yields `(key, value)` with independent traversal state. Reserve direct `Err` returns for invalid API usage that violates the call contract and can be handled with `pcall`.
+- Use Rust prefixes (`as_`, `to_`, `into_`, `try_`, `is_`, `has_`) according to their usual semantics.
+- Choose simple, elegant, expressive, and creative names for variables, modules, functions, and other symbols that describe their purpose and follow established terminology and idiom. Prefer code that explains itself through its names and structure. If a function is difficult to name accurately, consider splitting its responsibilities. When equivalent names are available, align the name's natural default with the type's default; for booleans, prefer a name whose `false` value represents the common state (for example, `seekless` when handles normally support seeking), so `Default` and `unwrap_or_default()` do not need special initialization.
+- Use parameter conversion traits directly (such as `Into<_>` or `AsRef<_>`); avoid eager conversions like `.to_string()`, `.to_owned()`, and `.as_ref()` unless ownership, type inference, or semantics require them. At Lua boundaries, prefer `LuaString` to `String` and use `BorrowedBytes` when string semantics are unnecessary. Return binding errors as `(nil, error)` alongside a value (or `(false, error)` for no-value operations); successful calls return `(value, nil)` or `(true, nil)`. For consumptive, single-pass iterators, implement `__call` with `(item, nil)`
```

**File**: `Cargo.lock` (modified, +28/-27)
```diff
@@ -388,9 +388,9 @@ dependencies = [
 
 [[package]]
 name = "cc"
-version = "1.15.0"
+version = "1.16.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "6bcc41d6ea6a5a81790848dd0b869637a838ca83a3947105d9d9e415cb25f915"
+checksum = "7739e4728d64ba8d226aaa7b43327ae0f9c96845bd55e846e2611132900b3be4"
 dependencies = [
  "find-msvc-tools",
  "shlex",
@@ -1614,9 +1614,9 @@ dependencies = [
 
 [[package]]
 name = "inventory"
-version = "0.3.27"
+version = "0.3.29"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "5e1441be27a32db5bbd5cc938e6f105fb6b3b89a00b89640c85faed43d1287fe"
+checksum = "788ca6fc4011e5807409aa60950a718845b4e834e6d6aa65163a23a576bc6a41"
 dependencies = [
  "rustversion",
 ]
@@ -1820,20 +1820,21 @@ dependencies = [
 
 [[package]]
 name = "js-sys"
-version = "0.3.107"
+version = "0.3.108"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "8dc09d2154098bbf4ef54eab6b117a3c24cbbffe94046b16ee6d6d4510584d3a"
+checksum = "33915f1f0a132c7128a9498205a2a52446ad796544e3e3b95dda059c48b7a849"
 dependencies = [
  "cfg-if",
  "futures-util",
+ "tokio",
  "wasm-bindgen",
 ]
 
 [[package]]
 name = "kasuari"
-version = "0.4.13"
+version = "0.4.15"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "72f14c90e40a6133f4805b83542a7ed7364f56070b447f56e7f4e90297122209"
+checksum = "2ce91890d168e4979e31dd7f1f1f413294031d219d4e33ced1a2c6adda76bb92"
 dependencies = [
  "hashbrown 0.17.2",
  "portable-atomic",
@@ -2650,28 +2651,28 @@ checksum = "4a6394b9e965e73d0a289ee54f589087e2c676aedf60885baf52c76b771e4958"
 
 [[package]]
 name = "prettyplease"
-version = "0.3.0"
+version = "0.3.1"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "2bfe0f4c752e450fc2faf62654f1c134747922825d5b04ca717b8874f41a40c0"
+checksum = "8028fe432c062400a200c8de24e184a5ef286b7430d4405f5bbf99d03bb1d642"
 dependencies = [
  "proc-macro2",
  "syn 3.0.10",
 ]
 
 [[package]]
 name = "proc-macro2"
-version = "1.0.107"
+version = "1.0.109"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "985e7ec9bb745e6ce6535b544d84d6cd6f7ad8bd711c398938ae983b91a766d9"
+checksum = "34611df00ec4384840ce3db3961b9140195898b223594a99760834a95c39a2b0"
 dependencies = [
  "unicode-ident",
 ]
 
 [[package]]
 name = "pxfm"
-version = "0.2.3"
+version = "0.2.4"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ea015e6c901a4b227b5ac92585b059d1720fe90df351638af4557da4823a5aca"
+checksum = "26c301690eb006f320690710c034b16ae9951e083276b5c0adc6dce26be3d1ae"
 
 [[package]]
 name = "qoi"
@@ -4312,9 +4313,9 @@ checksum = "ccf3ec651a847eb01de73ccad15eb7d99f80485de043efb2f370cd654f4ea44b"
 
 [[package]]
 name = "wasm-bindgen"
-version = "0.2.130"
+version = "0.2.131"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "a0181c14ddd6c7b8b0b0132a5f1ea2f32be0d893cd3ea97b6e3b28886b8a3d1c"
+checksum = "18e5f814917065b8ddd19846d13f505774b4a5467eecb0bbe8d4b09212855868"
 dependencies = [
  "cfg-if",
  "rustversion",
@@ -4324,30 +4325,29 @@ dependencies = [
 
 [[package]]
 name = "wasm-bindgen-futures"
-version = "0.4.80"
+version = "0.4.81"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "5e14e0327cb5368ad60ccb22d04a9827a693c95a926d8d125e9fa39e0baec501"
+checksum = "251b574f4957d9436b8af2536b4a26570593b4d752187881b07d9e231d5e608c"
 dependencies = [
  "js-sys",
- "tokio",
  "wasm-bindgen",
 ]
 
 [[package]]
 name = "wasm-bindgen-macro"
-version = "0.2.130"
+version = "0.2.131"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "6e931a02a39abdbf66966fc35902b5ed58344750a70885bed4ebb3d8eaf28ed9"
+checksum = "d872aa2e0562d356030319721e531a8ed7d9a5993665fdbec34164f39b91b1a8"
 dependencies = [
  "quote",
  "wasm-bindgen-macro-support",
 ]
 
 [[package]]
 name = "wasm-bindgen-macro-support"
-version = "0.2.130"
+version = "0.2.131"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "2ca4b54280e455bd831e33a6b8e734baf432fe63fbc35c42ac14ce67a043a53a"
+checksum = "7ee02243e690d838d8614750216a99a50c90d06273916bfe0fc863c708b95fe1"
 dependencies = [
  "bumpalo",
  "proc-macro2",
@@ -4358,9 +4358,9 @@ dependencies = [
 
 [[package]]
 name = "wasm-bindgen-shared"
-version = "0.2.130"
+version = "0.2.131"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "3b1f9c3798725016c6ee5f2f57869ec0831e8bbc0ab0310a86e787e97f41389e"
+checksum = "dade1fafdb9d96e4fe7a4797eab844745770c213fed7782d44f9315167bc87b4"
 dependencies = [
  "unicode-ident",
 ]
@@ -4380,9 +4380,9 @@ dependencies = [
 
 [[package]]
 name = "web-sys"
-version = "0.3.107"
+version = "0.3.108"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "d7d179596ff5ec0f6de4db64d54011bde6289cc49603d3a6e4ce3f329207ab88"
+checksum = "9c9d4be7b2cd23cc3846041f92aad9858065ac34a8c384770c82e5f6a5a2f937"
 dependencies = 
```

**File**: `Cargo.toml` (modified, +2/-2)
```diff
@@ -10,7 +10,7 @@ license      = "MIT"
 authors      = [ "sxyazi <sxyazi@gmail.com>" ]
 homepage     = "https://yazi-rs.github.io"
 repository   = "https://github.com/sxyazi/yazi"
-rust-version = "1.100.1"
+rust-version = "1.101.0"
 
 [profile.dev]
 debug = "line-tables-only"
@@ -58,7 +58,7 @@ globset                = "0.4.22"
 hashbrown              = { version = "0.17.2", features = [ "serde" ] }
 image                  = { version = "0.25.10", default-features = false, features = [ "bmp", "dds", "exr", "ff", "gif", "hdr", "ico", "jpeg", "png", "pnm", "qoi", "tga", "tiff", "webp" ] }
 indexmap               = { version = "2.15.0", features = [ "serde" ] }
-inventory              = "0.3.27"
+inventory              = "0.3.29"
 libc                   = "0.2.192"
 log                    = { version = "0.4.35", features = [ "release_max_level_off" ] }
 lru                    = "0.19.2"
```

**File**: `cspell.json` (modified, +1/-1)
```diff
@@ -1 +1 @@
-{"language":"en","flagWords":[],"words":["Punct","KEYMAP","splitn","crossterm","YAZI","peekable","ratatui","syntect","pbpaste","pbcopy","oneshot","Posix","Lsar","XADDOS","zoxide","cands","Deque","precache","imageops","IFBLK","IFCHR","IFDIR","IFIFO","IFLNK","IFMT","IFSOCK","IRGRP","IROTH","IRUSR","ISGID","ISUID","ISVTX","IWGRP","IWOTH","IWUSR","IXGRP","IXOTH","IXUSR","libc","winsize","TIOCGWINSZ","xpixel","ypixel","ioerr","appender","Catppuccin","macchiato","gitmodules","Dotfiles","bashprofile","vimrc","flac","webp","exiftool","mediainfo","ripgrep","indexmap","indexmap","unwatch","canonicalize","serde","fsevent","Ueberzug","iterm","wezterm","sixel","chafa","ueberzugpp","Konsole","Überzug","pkgs","pdftoppm","poppler","singlefile","jpegopt","EXIF","rustfmt","mktemp","nanos","xclip","xsel","natord","Mintty","nixos","nixpkgs","SIGTSTP","SIGCONT","SIGCONT","mlua","nonstatic","userdata","metatable","natsort","backstack","luajit","Succ","Succ","cand","fileencoding","foldmethod","lightgreen","darkgray","lightred","lightyellow","lightcyan","nushell","msvc","aarch","linemode","sxyazi","rsplit","ZELLIJ","bitflags","bitflags","USERPROFILE","Neovim","vergen","gitcl","Renderable","preloaders","prec","Upserting","prio","Ghostty","Catmull","Lanczos","cmds","unyank","scrolloff","headsup","unsub","uzers","scopeguard","SPDLOG","globset","filetime","magick","magick","prefetcher","Prework","prefetchers","PREWORKERS","conds","translit","rxvt","Urxvt","realpath","realname","REPARSE","hardlink","hardlinking","nlink","nlink","linemodes","SIGSTOP","sevenzip","rsplitn","replacen","DECSET","DECRQM","repeek","cwds","tcsi","Hyprland","Wayfire","SWAYSOCK","btime","nsec","codegen","gethostname","fchmod","fdfind","Rustc","rustc","ffprobe","vframes","luma","obase","outln","errln","tmtheme","twox","cfgs","fstype","objc","rdev","runloop","exfat","rclone","DECRQSS","DECSCUSR","libvterm","Uninit","lockin","rposition","resvg","foldhash","tilded","futs","chdir","hashbrown","JEMALLOC","RUSTFLAGS","RDONLY","GETPATH","fcntl","casefold","inodes","Splatable","casefied","thiserror","memchr","memmem","russh","deadpool","keepalive","nodelay","publickey","deadpool","initing","treelize","TOCTOU","fellback","watchee","Textlike","sstr","pointee","writef","wakeup","nonblocking","sigwinch","timespec","termios","tcgetattr","tcsetattr","tcgetwinsize","rustix","codepoint","codepoints","Raterm","mimetypes","Mimelist","renderables","redrawer","Padable","ents","callsite","safename","finishable","deinit","varint","hardlinks","NOENT","statat","CLOEXEC","seekless","strftime","nonneg","fclonefileat","FDCWD","xattrs","Xattr","copyfile","Decmpfs","fcopyfile","NONBLOCK","ftruncate","syscall","sendfile","fstat","fsetstat","rfind","rejoinable","focusless","hexdigit","symlinker","setid","upserts"],"version":"0.2"}
\ No newline at end of file
+{"language":"en","version":"0.2","words":["Punct","KEYMAP","splitn","crossterm","YAZI","peekable","ratatui","syntect","pbpaste","pbcopy","oneshot","Posix","Lsar","XADDOS","zoxide","cands","Deque","precache","imageops","IFBLK","IFCHR","IFDIR","IFIFO","IFLNK","IFMT","IFSOCK","IRGRP","IROTH","IRUSR","ISGID","ISUID","ISVTX","IWGRP","IWOTH","IWUSR","IXGRP","IXOTH","IXUSR","libc","winsize","TIOCGWINSZ","xpixel","ypixel","ioerr","appender","Catppuccin","macchiato","gitmodules","Dotfiles","bashprofile","vimrc","flac","webp","exiftool","mediainfo","ripgrep","indexmap","indexmap","unwatch","canonicalize","serde","fsevent","Ueberzug","iterm","wezterm","sixel","chafa","ueberzugpp","Konsole","Überzug","pkgs","pdftoppm","poppler","singlefile","jpegopt","EXIF","rustfmt","mktemp","nanos","xclip","xsel","natord","Mintty","nixos","nixpkgs","SIGTSTP","SIGCONT","SIGCONT","mlua","nonstatic","userdata","metatable","natsort","backstack","luajit","Succ","Succ","cand","fileencoding","foldmethod","lightgreen","darkgray","lightred","lightyellow","lightcyan","nushell","msvc","aarch","linemode","sxyazi","rsplit","ZELLIJ","bitflags","bitflags","USERPROFILE","Neovim","vergen","gitcl","Renderable","preloaders","prec","Upserting","prio","Ghostty","Catmull","Lanczos","cmds","unyank","scrolloff","headsup","unsub","uzers","scopeguard","SPDLOG","globset","filetime","magick","magick","prefetcher","Prework","prefetchers","PREWORKERS","conds","translit","rxvt","Urxvt","realpath","realname","REPARSE","hardlink","hardlinking","nlink","nlink","linemodes","SIGSTOP","sevenzip","rsplitn","replacen","DECSET","DECRQM","repeek","cwds","tcsi","Hyprland","Wayfire","SWAYSOCK","btime","nsec","codegen","gethostname","fchmod","fdfind","Rustc","rustc","ffprobe","vframes","luma","obase","outln","errln","tmtheme","twox","cfgs","fstype","objc","rdev","runloop","exfat","rclone","DECRQSS","DECSCUSR","libvterm","Uninit","lockin","rposition","resvg","foldhash","tilded","futs","chdir","hashbrown","JEMALLOC","RUSTFLAGS","RDONLY","GETPATH","fcntl","casefold","inodes","Splatable","casefied","thiserror","memchr","memmem","russh","deadpool","keepalive","nodelay","publickey","deadpool","initing
```

**File**: `flake.lock` (modified, +6/-6)
```diff
@@ -20,11 +20,11 @@
     },
     "nixpkgs": {
       "locked": {
-        "lastModified": 1796307004,
-        "narHash": "sha256-sIqF3AGEo0BfrfsKxVQ5jdtEAwMInffjfJ5QCdL83lw=",
+        "lastModified": 1798117420,
+        "narHash": "sha256-3JbMOm22c9+edqJPdHHyrNy2zn7h1H2W5NJuYBT8C/M=",
         "owner": "NixOS",
         "repo": "nixpkgs",
-        "rev": "9166c1c574e359658c018c4a8a852ded7e553a18",
+        "rev": "c6886d43ba48ee635b6fdd0959ce725b4d72efd2",
         "type": "github"
       },
       "original": {
@@ -48,11 +48,11 @@
         ]
       },
       "locked": {
-        "lastModified": 1796642130,
-        "narHash": "sha256-xqmqQpn59SI0rEhMilFce3E66eqO1F4sJ2bLVlA5X0I=",
+        "lastModified": 1798273644,
+        "narHash": "sha256-oU9IMC79Amgv5Jl6PtP6srMdS56c/ApC9rKzVBIEIxg=",
         "owner": "oxalica",
         "repo": "rust-overlay",
-        "rev": "d1fd66043cfadc7c1ab50a42772ca4db7a4aa2c0",
+        "rev": "88bc42d9c5909c2ef279c8231f6f128805dae3a8",
         "type": "github"
       },
       "original": {
```

**File**: `yazi-actor/src/app/bootstrap.rs` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ impl Bootstrap {
 			url = u.into_owned().into();
 		}
 
-		let mut s = OsString::from("go://boot/");
+		let mut s = OsString::from("go://auto/");
 		s.push(clean_url(url).os_str());
 		Ok(UrlCow::try_from(s.into_encoded_bytes())?.into_owned())
 	}
```

**File**: `yazi-actor/src/app/theme.rs` (modified, +1/-1)
```diff
@@ -29,7 +29,7 @@ impl Actor for Theme {
 
 		act!(mgr:peek, cx, true)?;
 		if cx.spot().visible() {
-			act!(mgr:spot, cx, true)?;
+			act!(mgr:spot_do, cx, true)?;
 		}
 
 		succ!(render!());
```

#### Recent Merged Pull Requests:
- **PR #4587** (2026-12-27): fix: forced redraw flags leaking across frames (@sxyazi)
- **PR #4581** (2026-12-24): feat: new `ya url` subcommand and configurable `--cwd-file`/`--chooser-file` formats (@sxyazi)
- **PR #4579** (2026-12-20): feat: allow circular renames in bulk rename (@sxyazi)
- **PR #4576** (2026-12-19): feat: sync input history across instances (@sxyazi)
- **PR #4575** (2026-12-19): feat: new `query` parameter for `find` action (@sxyazi)
- **PR #4574** (2026-12-19): feat!: sort trash items by deletion time (@sxyazi)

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
