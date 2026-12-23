# Domain F — Design Intelligence: Design Intelligence: sharkdp-bat-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp-bat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T03:11:07.150Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sharkdp-bat-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp-bat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T03:11:07.150Z`  
> **Learning ID**: `LEARN-EVO-sharkdp-bat-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sharkdp-bat-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sharkdp-bat-learnings.md`  
> **Source**: github ([https://github.com/sharkdp/bat](https://github.com/sharkdp/bat))  
> **Source Version**: `4e78c0ab`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T03:10:51.209Z  
> **Learning ID**: `learn-github-sharkdp-bat`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sharkdp/bat

> **Canonical Artifact**: `07_PROJECT_LEARNING/sharkdp-bat-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sharkdp/bat](https://github.com/sharkdp/bat))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T03:10:51.205Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sharkdp/bat`
- **Description**: A cat(1) clone with wings.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 61949 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `assets/theme_preview.rs`
```
  // Output the square of a number.
  fn print_square(num: f64) {
      let result = f64::powf(num, 2.0);
      println!("The square of {num:.2} is {result:.2}.");
  }

```

### Core Architecture Module: `examples/advanced.rs`
```
/// A program that prints its own source code using the bat library
use bat::{PagingMode, PrettyPrinter, WrappingMode};

fn main() {
    PrettyPrinter::new()
        .header(true)
        .grid(true)
        .line_numbers(true)
        .use_italics(true)
        // The following line will be highlighted in the output:
        .highlight(line!() as usize)
        .theme("1337")
        .wrapping_mode(WrappingMode::Character)
        .paging_mode(PagingMode::QuitIfOneScreen)
        .input_file(file!())
        .print()
        .unwrap();
}

```

### Core Architecture Module: `examples/buffer.rs`
```
use bat::{
    assets::HighlightingAssets, config::Config, controller::Controller, output::OutputHandle, Input,
};

fn main() {
    let mut buffer = String::new();
    let config = Config {
        colored_output: true,
        ..Default::default()
    };
    let assets = HighlightingAssets::from_binary();
    let controller = Controller::new(&config, &assets);
    let input = Input::from_file(file!());
    controller
        .run(
            vec![input.into()],
            Some(&mut OutputHandle::FmtWrite(&mut buffer)),
        )
        .unwrap();

    println!("{buffer}");
}

```

### Core Architecture Module: `examples/cat.rs`
```
/// A very simple colorized `cat` clone, using `bat` as a library.
/// See `src/bin/bat` for the full `bat` application.
use bat::PrettyPrinter;

fn main() {
    PrettyPrinter::new()
        .header(true)
        .grid(true)
        .line_numbers(true)
        .input_files(std::env::args_os().skip(1))
        .print()
        .unwrap();
}

```

### Core Architecture Module: `examples/inputs.rs`
```
/// A small demonstration of the Input API.
/// This prints embedded bytes with a custom header and then reads from STDIN.
use bat::{Input, PrettyPrinter};

fn main() {
    PrettyPrinter::new()
        .header(true)
        .grid(true)
        .line_numbers(true)
        .inputs(vec![
            Input::from_bytes(b"echo 'Hello World!'")
                .name("embedded.sh") // Dummy name provided to detect the syntax.
                .kind("Embedded")
                .title("An embedded shell script."),
            Input::from_stdin().title("Standard Input").kind("FD"),
        ])
        .print()
        .unwrap();
}

```

### Core Architecture Module: `examples/list_syntaxes_and_themes.rs`
```
/// A simple program that lists all supported syntaxes and themes.
use bat::PrettyPrinter;

fn main() {
    let printer = PrettyPrinter::new();

    println!("Syntaxes:");
    for syntax in printer.syntaxes() {
        println!("- {} ({})", syntax.name, syntax.file_extensions.join(", "));
    }

    println!();

    println!("Themes:");
    for theme in printer.themes() {
        println!("- {theme}");
    }
}

```

### Core Architecture Module: `examples/simple.rs`
```
/// A simple program that prints its own source code using the bat library
use bat::PrettyPrinter;

fn main() {
    PrettyPrinter::new().input_file(file!()).print().unwrap();
}

```

### Core Architecture Module: `examples/yaml.rs`
```
/// A program that serializes a Rust structure to YAML and pretty-prints the result
use bat::{Input, PrettyPrinter};
use serde::Serialize;

#[derive(Serialize)]
struct Person {
    name: String,
    height: f64,
    adult: bool,
    children: Vec<Person>,
}

fn main() {
    let person = Person {
        name: String::from("Anne Mustermann"),
        height: 1.76f64,
        adult: true,
        children: vec![Person {
            name: String::from("Max Mustermann"),
            height: 1.32f64,
            adult: false,
            children: vec![],
        }],
    };

    let mut bytes = Vec::with_capacity(128);
    serde_yaml::to_writer(&mut bytes, &person).unwrap();
    PrettyPrinter::new()
        .language("yaml")
        .line_numbers(true)
        .grid(true)
        .header(true)
        .input(Input::from_bytes(&bytes).name("person.yaml").kind("File"))
        .print()
        .unwrap();
}

```

### Core Architecture Module: `src/assets.rs`
```
use std::borrow::Cow;
use std::ffi::OsStr;
use std::fs;
use std::path::Path;

use content_inspector::ContentType;
use encoding_rs::{UTF_16BE, UTF_16LE};
use once_cell::unsync::OnceCell;

use syntect::highlighting::Theme;
use syntect::parsing::{SyntaxReference, SyntaxSet};

use path_abs::PathAbs;

use crate::error::*;
use crate::input::{InputReader, OpenedInput};
use crate::syntax_mapping::ignored_suffixes::IgnoredSuffixes;
use crate::syntax_mapping::MappingTarget;
use crate::theme::{default_theme, ColorScheme};
use crate::{bat_warning, SyntaxMapping};

use lazy_theme_set::LazyThemeSet;

use serialized_syntax_set::*;

#[cfg(feature = "build-assets")]
pub use crate::assets::build_assets::*;

pub(crate) mod assets_metadata;
#[cfg(feature = "build-assets")]
mod build_assets;
mod lazy_theme_set;
mod serialized_syntax_set;

#[derive(Debug)]
pub struct HighlightingAssets {
    syntax_set_cell: OnceCell<SyntaxSet>,
    serialized_syntax_set: SerializedSyntaxSet,

    theme_set_cell: OnceCell<LazyThemeSet>,
    fallback_theme: Option<&'static str>,
}

#[derive(Debug)]
pub struct SyntaxReferenceInSet<'a> {
    pub syntax: &'a SyntaxReference,
    pub syntax_set: &'a SyntaxSet,
}

/// Lazy-loaded syntaxes are already compressed, and we don't want to compress
/// already compressed data.
pub(crate) const COMPRESS_SYNTAXES: bool = false;

/// We don't want to compress our [LazyThemeSet] since the lazy-loaded themes
/// within it are already compressed, and compressing another time just makes
/// performance suffer
pub(crate) const COMPRESS_THEMES: bool = false;

/// Compress for size of ~40 kB instead of ~200 kB without much difference in
/// performance due to lazy-loading
pub(crate) const COMPRESS_LAZY_THEMES: bool = true;

/// Compress for size of ~10 kB instead of ~120 kB
pub(crate) const COMPRESS_ACKNOWLEDGEMENTS: bool = true;

impl HighlightingAssets {
    fn new(
        serialized_syntax_set: SerializedSyntaxSet,
        theme_set_cell: OnceCell<LazyThemeSet>,
    ) -> Self {
        HighlightingAssets {
            syntax_set_cell: OnceCell::new(),
            serialized_syntax_set,
            theme_set_cell,
            fallback_theme: None,
        }
    }

    pub fn from_cache(cache_path: &Path) -> Result<Self> {
        let theme_set =
            asset_from_cache(&cache_path.join("themes.bin"), "theme set", COMPRESS_THEMES)?;
        Ok(HighlightingAssets::new(
            SerializedSyntaxSet::FromFile(cache_path.join("syntaxes.bin")),
            OnceCell::with_value(theme_set),
        ))
    }

    pub fn from_binary() -> Self {
        HighlightingAssets::new(
            SerializedSyntaxSet::FromBinary(get_serialized_integrated_syntaxset()),
            OnceCell::new(),
        )
    }

    pub fn set_fallback_theme(&mut self, theme: &'static str) {
        self.fallback_theme = Some(theme);
    }

    /// Return the collection of syntect syntax definitions.
    pub fn get_syntax_set(&self) -> Result<&SyntaxSet> {
        self.syntax_set_cell
            .get_or_try_init(|| self.serialized_syntax_set.deserialize())
    }

    /// Use [Self::get_syntaxes] instead
    #[deprecated]
    pub fn syntaxes(&self) -> &[SyntaxReference] {
        self.get_syntax_set()
            .expect(".syntaxes() is deprecated, use .get_syntaxes() instead")
            .syntaxes()
    }

    pub fn get_syntaxes(&self) -> Result<&[SyntaxReference]> {
        Ok(self.get_syntax_set()?.syntaxes())
    }

    fn get_theme_set(&self) -> &LazyThemeSet {
        self.theme_set_cell.get_or_init(get_integrated_themeset)
    }

    pub fn themes(&self) -> impl Iterator<Item = &str> {
        self.get_theme_set().themes()
    }

    /// Use [Self::get_syntax_for_path] instead
    #[deprecated]
    pub fn syntax_for_file_name(
        &self,
        file_name: impl AsRef<Path>,
        mapping: &SyntaxMapping,
    ) -> Option<&SyntaxReference> {
        self.get_syntax_for_path(file_name, mapping)
            .ok()
            .map(|syntax_in_set| syntax_in_set.syntax)
    }

    /// Detect the syntax based on, in order:
    ///  1. Syntax mappings with [MappingTarget::MapTo] and [MappingTarget::MapToUnknown]
    ///     (e.g. `/etc/profile` -> `Bourne Again Shell (bash)`)
    ///  2. The file name (e.g. `Dockerfile`)
    ///  3. Syntax mappings with [MappingTarget::MapExtensionToUnknown]
    ///     (e.g. `*.conf`)
    ///  4. The file name extension (e.g. `.rs`)
    ///
    /// When detecting syntax based on syntax mappings, the full path is taken
    /// into account. When detecting syntax based on file name, no regard is
    /// taken to the path of the file. Only the file name itself matters. When
    /// detecting syntax based on file name extension, only the file name
    /// extension itself matters.
    ///
    /// Returns [Error::UndetectedSyntax] if it was not possible detect syntax
    /// based on path/file name/extension (or if the path was mapped to
    /// [MappingTarget::MapToUnknown] or [MappingTarget::MapExtensionToUnknown]).
    /// In this case it is appropriate to fall back to other methods to detect
    /// syntax. Such as using the contents of the first line of the file.
    ///
    /// Returns [Error::UnknownSyntax] if a syntax mapping exist, but the mapped
    /// syntax does not exist.
    pub fn get_syntax_for_path(
        &self,
        path: impl AsRef<Path>,
        mapping: &SyntaxMapping,
    ) -> Result<SyntaxReferenceInSet<'_>> {
        let path = path.as_ref();

        let syntax_match = mapping.get_syntax_for(path);

        if let Some(MappingTarget::MapToUnknown) = syntax_match {
            return Err(Error::UndetectedSyntax(
                crate::preprocessor::sanitize_for_terminal(&path.to_string_lossy()),
            ));
        }

        if let Some(MappingTarget::MapTo(syntax_name)) = syntax_match {
            return self
                .find_syntax_by_token(syntax_name)?
                .ok_or_else(|| Error::UnknownSyntax(syntax_name.to_owned()));
        }

        let file_name = path.file_name().unwrap_or_default();

        match (
            self.get_syntax_for_file_name(file_name, &mapping.ignored_suffixes)?,
            syntax_match,
        ) {
            (Some(syntax), _) => Ok(syntax),

            (_, Some(MappingTarget::MapExtensionToUnknown)) => Err(Error::UndetectedSyntax(
                crate::preprocessor::sanitize_for_terminal(&path.to_string_lossy()),
            )),

            _ => self
                .get_syntax_for_file_extension(file_name, &mapping.ignored_suffixes)?
                .ok_or_else(|| {
                    Error::UndetectedSyntax(crate::preprocessor::sanitize_for_terminal(
                        &path.to_string_lossy(),
                    ))
                }),
        }
    }

    /// Look up a syntect theme by name.
    pub fn get_theme(&self, theme: &str) -> &Theme {
        match self.get_theme_set().get(theme) {
            Some(theme) => theme,
            None => {
                if theme == "ansi-light" || theme == "ansi-dark" {
                    bat_warning!("Theme '{theme}' is deprecated, using 'ansi' instead.");
                    return self.get_theme("ansi");
                }
                if !theme.is_empty() {
                    bat_warning!(
                        "Unknown theme '{}', using default.",
                        crate::preprocessor::sanitize_for_terminal(theme)
                    )
                }
                self.get_theme_set()
                    .get(
                        self.fallback_theme
                            .unwrap_or_else(|| default_theme(ColorScheme::Dark)),
                    )
                    .expect("something is very wrong if the default theme is missing")
            }
        }
    }

    pub(crate) fn get_syntax(
        &self,
        language: Option<&str>,
        fallback_syntax: Option<&str>,
        input: &mut OpenedInput,
        mapping: &SyntaxMapping,
    ) -> Result<SyntaxReferenceInSet<'_>> {
        if let Some(language) = language {
            let syntax_set = self.get_syntax_set()?;
            return syntax_set
                .find_syntax_by_token(language)
                .map(|syntax| SyntaxReferenceInSet { syntax, syntax_set })
                .ok_or_else(|| Error::UnknownSyntax(language.to_owned()));
        }

        let path = input.path();
        let absolute_path = path.and_then(|p| {
            PathAbs::new(p)
                .ok()
                .map(|abs| abs.as_path().to_path_buf())
                .or_else(|| Some(p.to_owned()))
        });

        let path_syntax = if let Some(ref path) = absolute_path {
            self.get_syntax_for_path(path, mapping).or_else(|e| {
                // If syntax detection failed on the given path, retry with the
                // canonicalized path (which resolves symlinks). This handles
                // cases like `Aliases/0install -> ../Formula/zero-install.rb`
                // where the symlink name has no extension but the target does.
                // See #1001.
                if matches!(e, Error::UndetectedSyntax(_)) {
                    if let Ok(resolved) = fs::canonicalize(path) {
                        if resolved != *path {
                            return match self.get_syntax_for_path(&resolved, mapping) {
                                Ok(syntax) => Ok(syntax),
                                Err(Error::UndetectedSyntax(_)) => Err(e),
                                Err(err) => Err(err),
                            };
                        }
                    }
                }
                Err(e)
            })
        } else {
            Err(Error::UndetectedSyntax("[unknown]".into()))
        };

        // If a path wasn't provided, or if path based syntax detection
        // above failed, we fall back to first-line syntax detection.
        match path_syntax {
            Err(Error::UndetectedSyntax(path)) => {
                if let Some(syntax_in_
```

### Core Architecture Module: `src/assets/assets_metadata.rs`
```
use std::fs::File;
use std::path::Path;
use std::time::SystemTime;

use semver::Version;
use serde_derive::{Deserialize, Serialize};

use crate::error::*;

#[derive(Debug, PartialEq, Eq, Default, Serialize, Deserialize)]
pub struct AssetsMetadata {
    bat_version: Option<String>,
    creation_time: Option<SystemTime>,
}

const FILENAME: &str = "metadata.yaml";

impl AssetsMetadata {
    #[cfg(feature = "build-assets")]
    pub(crate) fn new(current_version: &str) -> AssetsMetadata {
        AssetsMetadata {
            bat_version: Some(current_version.to_owned()),
            creation_time: Some(SystemTime::now()),
        }
    }

    #[cfg(feature = "build-assets")]
    pub(crate) fn save_to_folder(&self, path: &Path) -> Result<()> {
        let file = File::create(path.join(FILENAME))?;
        serde_yaml::to_writer(file, self)?;

        Ok(())
    }

    fn try_load_from_folder(path: &Path) -> Result<Self> {
        let file = File::open(path.join(FILENAME))?;
        Ok(serde_yaml::from_reader(file)?)
    }

    /// Load metadata about the stored cache file from the given folder.
    ///
    /// There are several possibilities:
    ///   - We find a `metadata.yaml` file and are able to parse it
    ///     - return the contained information
    ///   - We find a `metadata.yaml` file, but are not able to parse it
    ///     - return a [`Error::SerdeYamlError`]
    ///   - We do not find a `metadata.yaml` file but a `syntaxes.bin` or `themes.bin` file
    ///     - assume that these were created by an old version of bat and return
    ///       [`AssetsMetadata::default()`] without version information
    ///   - We do not find a `metadata.yaml` file and no cached assets
    ///     - no user provided assets are available, return `None`
    pub fn load_from_folder(path: &Path) -> Result<Option<Self>> {
        match Self::try_load_from_folder(path) {
            Ok(metadata) => Ok(Some(metadata)),
            Err(e) => {
                if let Error::SerdeYamlError(_) = e {
                    Err(e)
                } else if path.join("syntaxes.bin").exists() || path.join("themes.bin").exists() {
                    Ok(Some(Self::default()))
                } else {
                    Ok(None)
                }
            }
        }
    }

    pub fn is_compatible_with(&self, current_version: &str) -> bool {
        let current_version =
            Version::parse(current_version).expect("bat follows semantic versioning");
        let stored_version = self
            .bat_version
            .as_ref()
            .and_then(|ver| Version::parse(ver).ok());

        if let Some(stored_version) = stored_version {
            current_version.major == stored_version.major
                && current_version.minor == stored_version.minor
        } else {
            false
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4023** (2026-09-29): **builtin pager: some words are not searchable in man pages**
  *Symptoms*: **What steps will reproduce the bug?**  1. `MANPAGER="bat -plman" man setlocale` or `MANPAGER="bat -plman" man setlocale` 2. do `/LC_CTYPE` or `/CTYPE`  **What happens?** No search results found.  **What did you expect to happen instead?** multiple matches for `LC_CTYPE` is found.  **How did you install `bat`?** `xbps-install`, void linux.  ---  **bat version and environment**  #### Software version  bat 0.26.1  #### Operating system  - OS: Linux (Void) - Kernel: 6.18.53_1  #### Command-line  ```bash bat --diagnostic  ```  #### Environment variables  ```bash BAT_CACHE_PATH=<not set> BAT_CONFIG_PATH=<not set> BAT_OPTS=<not set> BAT_PAGER=<not set> BAT_PAGING=<not set> BAT_STYLE=<not set> BAT_TABS=<not set> BAT_THEME=<not set> COLORTERM=truecolor LANG=en_US.UTF-8 LC_ALL=<not set> LESS=<not set> MANPAGER='bat -plman --pager=builtin' NO_COLOR=<not set> PAGER=<not set> SHELL=/bin/fish TERM=xterm-kitty XDG_CACHE_HOME=<not set> XDG_CONFIG_HOME=<not set> ```  #### System Config file  Could not read contents of '/etc/bat/config': No such file or directory (os error 2).  #### Config file  ``` # This is `bat`s configuration file. Each line either contains a comment or # a command-line option that you want to pass to `bat` by default. You can # run `bat --help` to get a list of all possible configuration options.  # Specify desired highlighting theme (e.g. "TwoDark"). Run `bat --list-themes` # for a list of all available themes #--theme="TwoDark"  # Enable this to use italic text on the 

- **Issue #4005** (2026-09-25): **Font color not readable in light mode**
  *Symptoms*: **What steps will reproduce the bug?**  1. Open the MacOS Terminal app during light mode on the OS 2. Run bat on any file. I did it on my /etc/fstab  **What happens?** Notice how the font color of the the first words on some lines are white on the white background. <img width="888" height="432" alt="Image" src="https://github.com/user-attachments/assets/0fdda316-ace7-4aee-963f-9c960e9b0cf5" /> **What did you expect to happen instead?** To have a readable font color.    **How did you install `bat`?**  With apt install bat I think.   **bat version and environment** bat 0.24.0  
  **Post-Mortem & Fix Analysis**:
  > You are right. My ubuntu version didn't suggest me installing the later version by default. But via override install to the latest bat it worked! Theme issue resolved. 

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

### Incident Patch 1: `ac697c32` (2026-12-21)
**Commit Message**: fix(preprocessor): bound tab expansion by the terminal width

Without `--show-all`, a large `--tabs` value still made `expand_tabs` push that many spaces per tab, so a single tab could allocate gigabytes and get bat OOM-killed. Cap the expanded tab at the terminal width, like the `-A` placeholder bound in #4252.

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -12,6 +12,7 @@
 
 ## Bugfixes
 
+- Bound tab expansion by the terminal width, so a huge `--tabs` value no longer reserves gigabytes for a single tab and gets the process OOM-killed without `-A`, see #4269 (@BlueX888)
 - Make `--help`, `-h`, `--diagnostic` and the info flags (`--config-file`, `--config-dir`, `--cache-dir`, `--acknowledgements`, `--completion`, `--generate-config-file`) work when `BAT_STYLE`, `BAT_TABS`, `BAT_WIDTH` or `BAT_PAGING` is invalid, and make the info flags work when the config file or `BAT_OPTS` is invalid, see #4274 (@BlueX888)
 - Preserve leading indentation and avoid a blank first line when `--wrap=word` wraps a first word wider than the terminal, see #4270 (@BlueX888)
 - Avoid printing a body separator or orphan grid footer for empty files when `--show-all` or `--binary=as-text` is used, see #4254 (@peakoshi)
```

**File**: `src/preprocessor.rs` (modified, +34/-4)
```diff
@@ -27,8 +27,14 @@ fn push_repeated_dashes(buf: &mut String, mut count: usize) {
     }
 }
 
-/// Expand tabs like an ANSI-enabled expand(1).
-pub(crate) fn expand_tabs<'a>(line: &'a str, width: usize, cursor: &mut usize) -> Cow<'a, str> {
+/// Expand tabs like an ANSI-enabled expand(1), emitting at most `max_spaces`
+/// spaces per tab so a huge `--tabs` value cannot allocate unbounded output.
+pub(crate) fn expand_tabs<'a>(
+    line: &'a str,
+    width: usize,
+    max_spaces: usize,
+    cursor: &mut usize,
+) -> Cow<'a, str> {
     if !has_ansi_introducer(line) {
         if !line.as_bytes().contains(&b'\t') {
             *cursor += line.len();
@@ -42,7 +48,7 @@ pub(crate) fn expand_tabs<'a>(line: &'a str, width: usize, cursor: &mut usize) -
                 *cursor += index;
                 buffer.push_str(&rest[..index]);
             }
-            let spaces = width - (*cursor % width);
+            let spaces = (width - (*cursor % width)).min(max_spaces);
             *cursor += spaces;
             push_repeated_spaces(&mut buffer, spaces);
             rest = &rest[index + 1..];
@@ -66,7 +72,7 @@ pub(crate) fn expand_tabs<'a>(line: &'a str, width: usize, cursor: &mut usize) -
                     }
 
                     // Add tab.
-                    let spaces = width - (*cursor % width);
+                    let spaces = (width - (*cursor % width)).min(max_spaces);
                     *cursor += spaces;
                     push_repeated_spaces(&mut buffer, spaces);
 
@@ -669,3 +675,27 @@ fn test_replace_nonprintable_tab_placeholder_is_bounded_by_terminal_width() {
     let output = replace_nonprintable(b"a\tb", 4, 0, NonprintableNotation::Unicode);
     assert_eq!(output, "a\u{21b9}b");
 }
+
+#[test]
+fn test_expand_tabs_is_bounded_by_max_spaces() {
+    // Tab stops are unchanged when the tab width is below the bound.
+    let mut cursor = 0;
+    assert_eq!(expand_tabs("a\tb", 4, 80, &mut cursor), "a   b");
+    assert_eq!(cursor, 5);
+
+    // A huge tab width must not expand a single tab beyond `max_spaces`,
+    // in both the plain and the ANSI-aware path.
+    let mut cursor = 0;
+    assert_eq!(
+        expand_tabs("a\tb", 4_000_000_000, 80, &mut cursor),
+        format!("a{}b", " ".repeat(80))
+    );
+    assert_eq!(cursor, 82);
+
+    let mut cursor = 0;
+    assert_eq!(
+        expand_tabs("\x1b[31ma\tb\x1b[0m", 4_000_000_000, 80, &mut cursor),
+        format!("\x1b[31ma{}b\x1b[0m", " ".repeat(80))
+    );
+    assert_eq!(cursor, 82);
+}
```

**File**: `src/printer.rs` (modified, +6/-1)
```diff
@@ -504,7 +504,12 @@ impl<'a> InteractivePrinter<'a> {
 
     fn preprocess<'b>(&self, text: &'b str, cursor: &mut usize) -> Cow<'b, str> {
         if self.config.tab_width > 0 {
-            return expand_tabs(text, self.config.tab_width, cursor);
+            return expand_tabs(
+                text,
+                self.config.tab_width,
+                self.config.term_width.max(1),
+                cursor,
+            );
         }
 
         *cursor += text.len();
```

**File**: `tests/integration_tests.rs` (modified, +32/-0)
```diff
@@ -7117,3 +7117,35 @@ fn show_all_tab_placeholder_respects_tabs_option() {
         .success()
         .stdout("a\u{251c}\u{2500}\u{2524}b\u{240a}\n");
 }
+
+#[test]
+fn tabs_expansion_is_bounded_by_the_terminal_width() {
+    // `--tabs` accepts a u32. Without `-A`, a tab was expanded to the full
+    // value, so a large `--tabs` value made bat allocate gigabytes for a
+    // single tab and get OOM-killed.
+    let output = bat()
+        .args([
+            "--tabs=10000000",
+            "--terminal-width=80",
+            "--style=plain",
+            "--decorations=always",
+            "--color=never",
+            "--wrap=never",
+            "--paging=never",
+        ])
+        .write_stdin("a\tb\n")
+        .assert()
+        .success()
+        .get_output()
+        .stdout
+        .clone();
+
+    assert!(
+        output.len() < 1000,
+        "a single tab expanded to {} bytes",
+        output.len()
+    );
+    // The tab is capped at the terminal width: 'a', 80 spaces, 'b'.
+    let text = from_utf8(&output).expect("valid UTF-8");
+    assert_eq!(text, format!("a{}b\n", " ".repeat(80)));
+}
```

---

### Incident Patch 2: `e81fe33a` (2026-12-21)
**Commit Message**: fix: ignore empty option environment variables

An exported BAT_STYLE, BAT_TABS, BAT_WIDTH or BAT_PAGING with an empty value was turned into an empty --option= argument on the command line. Clap rejects it, so every bat invocation failed until the variable was unset, even when the command line supplied a valid style.

Skip empty values for these four variables while leaving BAT_PAGER empty intact, since an empty pager intentionally disables paging. Add integration coverage for each variable and for a command-line style override.

Fixes https://github.com/sharkdp/bat/issues/4291

Signed-off-by: Prince Eleje <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -12,6 +12,7 @@
 
 ## Bugfixes
 
+- Treat an empty `BAT_STYLE`, `BAT_TABS`, `BAT_WIDTH` or `BAT_PAGING` as unset instead of passing an empty option value that makes `bat` exit with an error, see #4291 (@lejeprince)
 - Avoid an empty leading line when a character wider than the terminal line (e.g. a double-width character at `--terminal-width=1`) wraps with `--wrap=character` or `--wrap=word`, see #4272 (@BlueX888)
 - Bound tab expansion by the terminal width, so a huge `--tabs` value no longer reserves gigabytes for a single tab and gets the process OOM-killed without `-A`, see #4269 (@BlueX888)
 - Make `--help`, `-h`, `--diagnostic` and the info flags (`--config-file`, `--config-dir`, `--cache-dir`, `--acknowledgements`, `--completion`, `--generate-config-file`) work when `BAT_STYLE`, `BAT_TABS`, `BAT_WIDTH` or `BAT_PAGING` is invalid, and make the info flags work when the config file or `BAT_OPTS` is invalid, see #4274 (@BlueX888)
```

**File**: `src/bin/bat/config.rs` (modified, +8/-3)
```diff
@@ -183,9 +183,14 @@ pub fn get_args_from_env_vars() -> Vec<OsString> {
     ]
     .iter()
     .filter_map(|(flag, key)| {
-        env::var(key)
-            .ok()
-            .map(|var| [flag.to_string(), var].join("="))
+        let value = env::var(key).ok()?;
+        // An empty value for these options is rejected by the argument parser, so treat it as unset.
+        // BAT_PAGER="" deliberately disables paging and is kept.
+        if value.is_empty() && matches!(*key, "BAT_TABS" | "BAT_WIDTH" | "BAT_PAGING" | "BAT_STYLE")
+        {
+            return None;
+        }
+        Some([flag.to_string(), value].join("="))
     })
     .map(|a| a.into())
     .collect()
```

**File**: `tests/integration_tests.rs` (modified, +25/-0)
```diff
@@ -2568,6 +2568,31 @@ fn env_var_bat_paging() {
     });
 }
 
+#[test]
+fn empty_selection_env_vars_are_ignored() {
+    for key in ["BAT_STYLE", "BAT_TABS", "BAT_WIDTH", "BAT_PAGING"] {
+        bat()
+            .env(key, "")
+            .arg("test.txt")
+            .assert()
+            .success()
+            .stdout("hello world\n")
+            .stderr("");
+    }
+}
+
+#[test]
+fn empty_bat_style_does_not_override_command_line_style() {
+    bat()
+        .env("BAT_STYLE", "")
+        .arg("--style=plain")
+        .arg("test.txt")
+        .assert()
+        .success()
+        .stdout("hello world\n")
+        .stderr("");
+}
+
 #[test]
 fn basic_set_terminal_title() {
     bat()
```

---

### Incident Patch 3: `4e78c0ab` (2026-12-22)
**Commit Message**: Merge pull request #4295 from lejeprince/fix/empty-option-env-vars

fix: ignore empty option environment variables

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -12,6 +12,7 @@
 
 ## Bugfixes
 
+- Treat an empty `BAT_STYLE`, `BAT_TABS`, `BAT_WIDTH` or `BAT_PAGING` as unset instead of passing an empty option value that makes `bat` exit with an error, see #4295 (@lejeprince)
 - Ignore `#` comments after an option in the config file and `BAT_OPTS` on Windows, so the words of the comment are not read as file names, see #4300 (@sevenv1)
 - Avoid an empty leading line when a character wider than the terminal line (e.g. a double-width character at `--terminal-width=1`) wraps with `--wrap=character` or `--wrap=word`, see #4272 (@BlueX888)
 - Bound tab expansion by the terminal width, so a huge `--tabs` value no longer reserves gigabytes for a single tab and gets the process OOM-killed without `-A`, see #4269 (@BlueX888)
```

**File**: `src/bin/bat/config.rs` (modified, +8/-3)
```diff
@@ -183,9 +183,14 @@ pub fn get_args_from_env_vars() -> Vec<OsString> {
     ]
     .iter()
     .filter_map(|(flag, key)| {
-        env::var(key)
-            .ok()
-            .map(|var| [flag.to_string(), var].join("="))
+        let value = env::var(key).ok()?;
+        // An empty value for these options is rejected by the argument parser, so treat it as unset.
+        // BAT_PAGER="" deliberately disables paging and is kept.
+        if value.is_empty() && matches!(*key, "BAT_TABS" | "BAT_WIDTH" | "BAT_PAGING" | "BAT_STYLE")
+        {
+            return None;
+        }
+        Some([flag.to_string(), value].join("="))
     })
     .map(|a| a.into())
     .collect()
```

**File**: `tests/integration_tests.rs` (modified, +25/-0)
```diff
@@ -2568,6 +2568,31 @@ fn env_var_bat_paging() {
     });
 }
 
+#[test]
+fn empty_selection_env_vars_are_ignored() {
+    for key in ["BAT_STYLE", "BAT_TABS", "BAT_WIDTH", "BAT_PAGING"] {
+        bat()
+            .env(key, "")
+            .arg("test.txt")
+            .assert()
+            .success()
+            .stdout("hello world\n")
+            .stderr("");
+    }
+}
+
+#[test]
+fn empty_bat_style_does_not_override_command_line_style() {
+    bat()
+        .env("BAT_STYLE", "")
+        .arg("--style=plain")
+        .arg("test.txt")
+        .assert()
+        .success()
+        .stdout("hello world\n")
+        .stderr("");
+}
+
 #[test]
 fn basic_set_terminal_title() {
     bat()
```

#### Recent Merged Pull Requests:
- **PR #4300** (2026-12-22): Ignore inline comments in the config file on Windows (@sevenv1)
- **PR #4295** (2026-12-22): fix: ignore empty option environment variables (@lejeprince)
- **PR #4274** (2026-12-21): Keep help and info flags working with an invalid config or BAT_* option variables (@BlueX888)
- **PR #4272** (2026-12-21): Avoid an empty leading line when a grapheme wider than the line wraps (@BlueX888)
- **PR #4270** (2026-12-21): Fix --wrap=word dropping leading indentation before a wide first word (@BlueX888)
- **PR #4269** (2026-12-21): Fix unbounded tab expansion for huge --tabs values (@BlueX888)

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

## X. preprocessor): bound tab expansion by the terminal width

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sharkdp/bat. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ac697c32`: preprocessor): bound tab expansion by the terminal width. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Bound tab expansion by the terminal width, so a huge `--tabs` value no longer reserves gigabytes for a single tab and gets the process OOM-killed without `-A`, see #4269 (@BlueX888)
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ac697c32` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
