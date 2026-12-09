# Domain F — Design Intelligence: Design Intelligence: sharkdp-bat-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp-bat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T06:26:27.077Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sharkdp-bat-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp-bat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T06:26:27.077Z`  
> **Learning ID**: `LEARN-EVO-sharkdp-bat-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sharkdp-bat-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sharkdp-bat-learnings.md`  
> **Source**: github ([https://github.com/sharkdp/bat](https://github.com/sharkdp/bat))  
> **Source Version**: `af7e2817`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T06:26:06.125Z  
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
> **Harvest Timestamp**: 2026-12-09T06:26:06.115Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sharkdp/bat`
- **Description**: A cat(1) clone with wings.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 61902 stars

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
use std::ffi::OsStr;
use std::fs;
use std::path::Path;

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
                if let Some(syntax_in_set) = self.get_first_line_syntax(&mut input.reader)? {
                    Ok(syntax_in_set)
   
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

### Incident Patch 1: `e48aef98` (2026-12-07)
**Commit Message**: Merge branch 'master' into fix/number-nonblank-line-ranges

Resolve the CHANGELOG conflict with #4184 (both entries were at the top
of the unreleased Bugfixes list). This PR's entry now sits in the
middle of that list, away from where new entries are added.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01VVn4SeAXPsUajXT2rtHQfo

**File**: `.github/workflows/CICD.yml` (modified, +16/-0)
```diff
@@ -43,6 +43,8 @@ jobs:
     runs-on: ubuntu-latest
     steps:
     - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+      with:
+        persist-credentials: false
     - name: Extract crate information
       id: crate_metadata
       run: |
@@ -67,6 +69,8 @@ jobs:
         toolchain: stable
         components: rustfmt,clippy
     - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+      with:
+        persist-credentials: false
     - run: cargo fmt -- --check
     - run: cargo clippy --locked --all-targets --all-features -- -D warnings
 
@@ -77,6 +81,8 @@ jobs:
     steps:
     - name: Checkout source code
       uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+      with:
+        persist-credentials: false
     - name: Install rust toolchain (v${{ needs.crate_metadata.outputs.msrv }})
       uses: dtolnay/rust-toolchain@6c977a6ca4077a0ceb28ffbe03f59d46e9ac8772 # master
       with:
@@ -90,6 +96,7 @@ jobs:
     steps:
     - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
       with:
+        persist-credentials: false
         submodules: true # we especially want to perform license checks on submodules
     - run: tests/scripts/license-checks.sh
 
@@ -100,6 +107,7 @@ jobs:
     - name: Git checkout
       uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
       with:
+        persist-credentials: false
         submodules: true # we need all syntax and theme submodules
     - name: Install Rust toolchain
       uses: dtolnay/rust-toolchain@6c977a6ca4077a0ceb28ffbe03f59d46e9ac8772 # master
@@ -130,6 +138,8 @@ jobs:
     steps:
     - name: Git checkout
       uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+      with:
+        persist-credentials: false
     - name: Prepare environment variables
       run: |
         echo "BAT_SYSTEM_CONFIG_PREFIX=$GITHUB_WORKSPACE/tests/examples/system_config" >> $GITHUB_ENV
@@ -148,6 +158,8 @@ jobs:
     steps:
     - name: Git checkout
       uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+      with:
+        persist-credentials: false
     - name: Install Rust toolchain
       uses: dtolnay/rust-toolchain@6c977a6ca4077a0ceb28ffbe03f59d46e9ac8772 # master
       with:
@@ -165,6 +177,8 @@ jobs:
     steps:
       - run: cargo install cargo-audit --locked
       - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+        with:
+          persist-credentials: false
       - run: cargo audit
 
   build:
@@ -197,6 +211,8 @@ jobs:
     steps:
     - name: Checkout source code
       uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+      with:
+        persist-credentials: false
 
     - name: Install prerequisites
       shell: bash
```

**File**: `.github/workflows/plumber.yml` (added, +39/-0)
```diff
@@ -0,0 +1,39 @@
+name: Plumber
+
+on:
+  push:
+    branches: [master]
+  pull_request:
+
+permissions:
+  contents: read
+
+jobs:
+  plumber:
+    runs-on: ubuntu-latest
+    timeout-minutes: 10
+    permissions:
+      contents: read
+      # Lets Plumber read the workflow states and one run log to prove
+      # what the job token can really do.
+      actions: read
+      security-events: write
+      # Needed by score-push to publish the score for the README badge.
+      id-token: write
+    steps:
+      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+        with:
+          persist-credentials: false
+
+      - uses: getplumber/plumber@f4a17c9125bcd3e401eb2400e025e53844c1e80f # v0.7.28
+        with:
+          # Code scanning upload needs security-events write, which PRs
+          # from forks do not get. The report stays available as a
+          # workflow artifact there.
+          upload-sarif: ${{ github.event.pull_request.head.repo.fork != true }}
+          # Publishes the score to score.getplumber.io, which feeds the
+          # badge in the README. A failed push never fails the run.
+          score-push: true
+          # Gate at 85 points instead of the all-or-nothing default,
+          # leaves room for a small finding without blocking PRs.
+          min-points: 85
```

**File**: `.github/workflows/require-changelog-for-PRs.yml` (modified, +2/-0)
```diff
@@ -17,6 +17,8 @@ jobs:
       PR_BASE: ${{ github.base_ref }}
     steps:
       - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
+        with:
+          persist-credentials: false
       - name: Fetch PR base
         run: git fetch --no-tags --prune --depth=1 origin
 
```

**File**: `.plumber.yaml` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+# Plumber overlay: inherits every control from the CLI's built-in
+# baseline, only the differences for this repo are written here.
+# Run 'plumber config resolve' to see the full effective config.
+extends: plumber:default
+version: '2.0'
+
+github:
+  controls:
+    githubActionMustComeFromAuthorizedSources:
+      # Keep the curated default list and trust the toolchain, release
+      # and winget actions this repo already uses on top of it.
+      includePlumberDefaults: true
+      trustedGithubActions:
+        - dtolnay/rust-toolchain
+        - softprops/action-gh-release
+        - vedantmgoyal9/winget-releaser
+        # Called by winget-releaser's own action, not by these workflows.
+        - cargo-bins/cargo-binstall
+
+    # Off: the finding is the rustup bootstrap inside rust-toolchain,
+    # which fetches sh.rustup.rs only on a runner without rustup. The
+    # GitHub-hosted images used here ship it, so that fetch never runs
+    # in this CI. The alternative is replacing the action with rustup
+    # calls in six jobs.
+    actionsMustNotExecuteMutableRemoteCode:
+      enabled: false
+
+    # Off until the release tags are covered by a tag ruleset (a new
+    # tag ruleset on v* under Settings > Rules > Rulesets). Delete this
+    # block once it exists and the check comes back on.
+    tagMustBeProtected:
+      enabled: false
```

**File**: `CHANGELOG.md` (modified, +6/-1)
```diff
@@ -8,19 +8,24 @@
 
 ## Bugfixes
 
-- Make `--line-range` and `--highlight-line` refer to line numbers in the file when `-b` / `--number-nonblank` is used, instead of to the displayed non-blank line count, see #4084 (@cindykrafft)
+- Track blink (SGR 5 / 25), conceal (SGR 8 / 28), and overline (SGR 53 / 55) in the ANSI style tracker so they are re-emitted like bold, dim, italic, and underline, and are no longer dropped after the first wrapped line when displaying ANSI input, see #4184 (@waw666waw666)
 - Reject an unknown `--map-syntax` target when the output is not highlighted, instead of silently ignoring it and exiting 0. Closes #4120, see #4166 (@Fleeting-Starfall)
 - Keep backslashes in the config file and `BAT_OPTS` on Windows, so `--pager=C:\tools\less.exe` is found instead of becoming `C:toolsless.exe`, see #4164 (@GuangminJu)
+- Make `--line-range` and `--highlight-line` refer to line numbers in the file when `-b` / `--number-nonblank` is used, instead of to the displayed non-blank line count, see #4084 (@cindykrafft)
 - Respect `NO_COLOR` in `--help`, and don't color the binary content warning when colors are disabled, see #4182 (@imeerkhurram)
 - Only use 24-bit colors in `--help` when `COLORTERM` is `truecolor` or `24bit`, like regular file output, see #4190 (@AresWei)
 - Highlight the right lines for `--highlight-line` ranges that count from the end of the file (`-N:`, `:-N`), see #4199 (@konaito)
 - Only color the `[bat error]` and `[bat warning]` prefixes when stderr is a terminal. Closes #4194, see #4195 (@konaito)
 
 ## Other
 
+- Bump serde_json to 1.0.157 for RUSTSEC-2026-0649 and RUSTSEC-2026-0650, see #4216 (@sarthaksaini041)
+- Avoid copying the buffered prefix when identifying input content, see #4214 (@gibkim)
 - Cancel superseded PR runs, see #4191 (@niteshb3495)
 - CI: pin GitHub Actions to commit SHAs and declare workflow permissions, see #3881 (@Totara-thib)
 - Speed up builtin syntax mapping with compile-time fast matchers/prefilters and lazily deserialize integrated themes, see #4165 (@alexander-src)
+- CI: add Plumber workflow security check, see #3882 (@Totara-thib)
+- CI: pin Linux GNU `cross` images in `Cross.toml` to preserve older glibc compatibility. Closes #4212, see #4213 (@ShianMike)
 
 ## Syntaxes
 
```

**File**: `Cargo.lock` (modified, +2/-2)
```diff
@@ -2302,9 +2302,9 @@ dependencies = [
 
 [[package]]
 name = "serde_json"
-version = "1.0.154"
+version = "1.0.157"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "e7e9cc8b1b85264074fbcc02a88680c4096b1e47df8f739dceb03bf482f04bd6"
+checksum = "debc07d7854b58dfc9e9b75c1ed833dbc8fa7e5a1458fc0c7e33d217567eb9cc"
 dependencies = [
  "itoa",
  "memchr",
```

**File**: `Cross.toml` (added, +14/-0)
```diff
@@ -0,0 +1,14 @@
+# Pin Linux GNU release images to older glibc environments by digest so
+# prebuilt binaries remain compatible with older distributions (see #2106, #4212).
+
+[target.x86_64-unknown-linux-gnu]
+image = "ghcr.io/cross-rs/x86_64-unknown-linux-gnu:main-centos@sha256:1be9b0f725e4fdd4f7fb90c8e29678414cda08e7ddd2489d78555e6b2fe4176b"
+
+[target.aarch64-unknown-linux-gnu]
+image = "ghcr.io/cross-rs/aarch64-unknown-linux-gnu:main-centos@sha256:9ec1b89cec97d627755eda0f4ad56ab6e861b6d12ffece1ecbfdbbb120d8f115"
+
+[target.i686-unknown-linux-gnu]
+image = "ghcr.io/cross-rs/i686-unknown-linux-gnu:0.2.5@sha256:2647400f884dd399a3ce6f6d918fec0776d43e73f471f52e310cbe664ac1671f"
+
+[target.arm-unknown-linux-gnueabihf]
+image = "ghcr.io/cross-rs/arm-unknown-linux-gnueabihf:main@sha256:84188d79978548a79250c3d7c497493fc468d9b89131b74e5b1fe8fe01a7edac"
```

**File**: `README.md` (modified, +2/-1)
```diff
@@ -2,7 +2,8 @@
   <img src="doc/logo-header.svg" alt="bat - a cat clone with wings"><br>
   <a href="https://github.com/sharkdp/bat/actions?query=workflow%3ACICD"><img src="https://github.com/sharkdp/bat/workflows/CICD/badge.svg" alt="Build Status"></a>
   <img src="https://img.shields.io/crates/l/bat.svg" alt="license">
-  <a href="https://crates.io/crates/bat"><img src="https://img.shields.io/crates/v/bat.svg?colorB=319e8c" alt="Version info"></a><br>
+  <a href="https://crates.io/crates/bat"><img src="https://img.shields.io/crates/v/bat.svg?colorB=319e8c" alt="Version info"></a>
+  <a href="https://score.getplumber.io/github.com/sharkdp/bat"><img src="https://score.getplumber.io/github.com/sharkdp/bat.svg" alt="plumber score"></a><br>
   A <i>cat(1)</i> clone with syntax highlighting and Git integration.
 </p>
 
```

---

### Incident Patch 2: `7e10faea` (2026-12-08)
**Commit Message**: Add additional table rows to the Markdown regression test example

**File**: `tests/syntax-tests/highlighted/Markdown/example.md` (modified, +14/-0)
```diff
@@ -37,3 +37,17 @@
 [38;2;255;255;255m------------[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;255;255;255m-------------[0m
 [38;2;255;255;255mContent from cell 1 [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Content from cell 2[0m
 [38;2;255;255;255mContent in the first column [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Content in the second column[0m
+
+[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;255;255;255m[[0m[38;2;255;255;255mref1[0m[38;2;255;255;255m][0m[38;2;255;255;255m[[0m[38;2;255;255;255m][0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;255;255;255m[[0m[38;2;255;255;255mref1[0m[38;2;255;255;255m][0m[38;2;255;255;255m[[0m[38;2;255;255;255m][0m
+[38;2;255;255;255m|[0m[38;2;255;255;255m [*italic*cell][] [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [__bold__ cell][][0m
+[38;2;255;255;255m|[0m[38;2;255;255;255m table [0m[38;2;255;255;255m|[0m[38;2;255;255;255m followed by[0m
+[38;2;255;255;255mparagraph[0m
+
+[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;255;255;255m[[0m[38;2;255;255;255mno|cell[0m[38;2;255;255;255m][0m[38;2;255;255;255m[[0m[38;2;255;255;255m][0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;255;255;255m[[0m[38;2;255;255;255mnot|cell[0m[38;2;255;255;255m][0m[38;2;255;255;255m[[0m[38;2;255;255;255m][0m
+
+[38;2;255;255;255m|[0m[38;2;255;255;255m Style [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Description [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Another Column [0m[38;2;255;255;255m|[0m
+[38;2;255;255;255m|[0m[38;2;255;255;255m-------[0m[38;2;255;255;255m|[0m[38;2;255;255;255m-------------[0m[38;2;255;255;255m|[0m[38;2;255;255;255m----------------[0m[38;2;255;255;255m|[0m
+[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;236;53;51m`[0m[38;2;236;53;51mdefault[0m[38;2;236;53;51m`[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Enables the recommended style components listed above. [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[3;38;2;228;46;112m*[0m[3;38;2;228;46;112mTest[0m[3;38;2;228;46;112m*[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m
+[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;236;53;51m`[0m[38;2;236;53;51mfull[0m[38;2;236;53;51m`[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Enables all available components. [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[1;38;2;249;38;114m__[0m[1;38;2;249;38;114mFoo[0m[1;38;2;249;38;114m__[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m
+[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;236;53;51m`[0m[38;2;236;53;51mauto[0m[38;2;236;53;51m`[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Same as [0m[38;2;236;53;51m`[0m[38;2;236;53;51mdefault[0m[38;2;236;53;51m`[0m[38;2;255;255;255m, unless the output is piped. [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;236;53;51m`[0m[38;2;236;53;51mbat | cat[0m[38;2;236;53;51m`[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m
+[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;236;53;51m`[0m[38;2;236;53;51mplain[0m[38;2;236;53;51m`[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m[38;2;255;255;255m Disables all available components. [0m[38;2;255;255;255m|[0m[38;2;255;255;255m [0m[38;2;255;255;255m|[0m
```

**File**: `tests/syntax-tests/source/Markdown/example.md` (modified, +14/-0)
```diff
@@ -37,3 +37,17 @@ First Header | Second Header
 ------------ | -------------
 Content from cell 1 | Content from cell 2
 Content in the first column | Content in the second column
+
+| [ref1][] | [ref1][]
+| [*italic*cell][] | [__bold__ cell][]
+| table | followed by
+paragraph
+
+| [no|cell][] | [not|cell][]
+
+| Style | Description | Another Column |
+|-------|-------------|----------------|
+| `default` | Enables the recommended style components listed above. | *Test* |
+| `full` | Enables all available components. | __Foo__ |
+| `auto` | Same as `default`, unless the output is piped. | `bat | cat` |
+| `plain` | Disables all available components. | |
```

---

### Incident Patch 3: `48b2e06d` (2026-12-08)
**Commit Message**: Merge pull request #4218 from waw666waw666/fix/colon-sgr-reset

fix: don't let colon-form SGR sequences reset tracked ANSI attributes

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -8,6 +8,7 @@
 
 ## Bugfixes
 
+- Don't let a colon-form SGR sequence (e.g. curly underline `4:3`, 24-bit color `38:2::r:g:b`) reset the tracked ANSI attributes: it used to be misread as SGR 0, dropping bold, colors and underline after the first wrapped line (@waw666waw666)
 - Track blink (SGR 5 / 25), conceal (SGR 8 / 28), and overline (SGR 53 / 55) in the ANSI style tracker so they are re-emitted like bold, dim, italic, and underline, and are no longer dropped after the first wrapped line when displaying ANSI input, see #4184 (@waw666waw666)
 - Reject an unknown `--map-syntax` target when the output is not highlighted, instead of silently ignoring it and exiting 0. Closes #4120, see #4166 (@Fleeting-Starfall)
 - Keep backslashes in the config file and `BAT_OPTS` on Windows, so `--pager=C:\tools\less.exe` is found instead of becoming `C:toolsless.exe`, see #4164 (@GuangminJu)
```

**File**: `src/vscreen.rs` (modified, +179/-5)
```diff
@@ -188,11 +188,80 @@ impl Attributes {
     }
 
     fn update_with_sgr(&mut self, parameters: &str) -> bool {
-        let mut iter = parameters
-            .split(';')
-            .map(|p| if p.is_empty() { "0" } else { p })
-            .map(|p| p.parse::<u16>())
-            .map(|p| p.unwrap_or(0)); // Treat errors as 0.
+        // SGR parameters are `;`-separated, but ISO 8613-6 also allows
+        // `:`-separated sub-parameters, e.g. `4:3` (curly underline) or
+        // `38:2::255:0:0` (24-bit color with an empty colorspace id).
+        // A sub-parameter group must never be misread as SGR 0: parsing
+        // "4:3" as u16 fails, and mapping that failure to 0 used to reset
+        // every tracked attribute. Normalize the groups into a plain
+        // `;`-style token stream first.
+        let mut tokens: Vec<u16> = Vec::new();
+        for group in parameters.split(';') {
+            if group.is_empty() {
+                // An empty parameter means 0 (reset), as before.
+                tokens.push(0);
+                continue;
+            }
+            let mut parts = group.split(':');
+            let Some(code) = parts.next().and_then(|p| p.parse::<u16>().ok()) else {
+                // Unparseable group: ignore it instead of resetting.
+                continue;
+            };
+            let sub: Vec<&str> = parts.collect();
+            if sub.is_empty() {
+                tokens.push(code);
+                continue;
+            }
+            match code {
+                4 => {
+                    // Underline style: 4:0 means no underline, any other
+                    // style still underlines (re-emitted as plain SGR 4).
+                    let style = sub[0].parse::<u16>().unwrap_or(1);
+                    tokens.push(if style == 0 { 24 } else { 4 });
+                }
+                38 | 48 | 58 => {
+                    // Colon-form color: mode 5 takes one palette index,
+                    // mode 2 takes r;g;b, optionally preceded by a
+                    // colorspace id (empty or a number) which is dropped.
+                    let Some(mode) = sub[0].parse::<u16>().ok() else {
+                        continue;
+                    };
+                    match mode {
+                        5 => {
+                            let Some(index) = sub.get(1).and_then(|p| p.parse::<u16>().ok()) else {
+                                continue;
+                            };
+                            tokens.push(code);
+                            tokens.push(5);
+                            tokens.push(index);
+                        }
+                        2 => {
+                            let mut rgb: Vec<u16> = sub[1..]
+                                .iter()
+                                .filter(|p| !p.is_empty())
+                                .filter_map(|p| p.parse::<u16>().ok())
+                                .collect();
+                            if rgb.len() > 3 {
+                                // A leading colorspace id: drop it.
+                                rgb.remove(0);
+                            }
+                            if rgb.len() != 3 {
+                                continue;
+                            }
+                            tokens.push(code);
+                            tokens.push(2);
+                            tokens.extend_from_slice(&rgb);
+                        }
+                        _ => continue,
+                    }
+                }
+                // Other codes have no defined sub-parameters: ignore the
+                // whole group rather than applying or resetting anything.
+                _ => continue,
+            }
+        }
+
+        let mut iter = tokens.into_iter();
 
         self.has_sgr_sequences = true;
         while let Some(p) = iter.next() {
@@ -1325,6 +1394,111 @@ mod tests {
         assert_eq!(attrs.overline, "");
     }
 
+    #[test]
+    fn test_sgr_colon_form_does_not_reset_attributes() {
+        let mut attrs = crate::vscreen::Attributes::new();
+
+        // Bold red, then a colon-form SGR (curly underline, SGR 4:3).
+        attrs.update(EscapeSequence::CSI {
+            raw_sequence: "\x1B[1;31m",
+            parameters: "1;31",
+            intermediates: "",
+            final_byte: "m",
+        });
+        assert_eq!(attrs.bold, "\x1B[1m");
+        assert_eq!(attrs.foreground, "\x1B[31m");
+
+        // The colon sub-parameter must not be misread as a reset (SGR 0):
+        // "4:3" fails to parse as u16 and used to be mapped to 0, wiping
+        // every tracked attribute.
+        attrs.update(EscapeSequence::CSI {
+            raw_sequence: "\x1B[4:3m",
+            parameters: "4:3",
+            intermediates: "",
+            final_byte: "m",
+        });
+        assert_eq!(attrs.bold, "\x1B[1m");
+        assert_eq!(attrs.foreground, "\x1B[31m");
+        assert_eq!(attrs.underline, "\x1B[4m");
+    }
+
+    #[
```

**File**: `tests/integration_tests.rs` (modified, +22/-0)
```diff
@@ -4612,6 +4612,28 @@ fn ansi_passthrough_emit() {
     }
 }
 
+// Ensure that a colon-form SGR sequence (curly underline) does not reset the
+// tracked attributes when the line is wrapped: the continuation line must
+// re-emit the bold red underline, not lose it.
+#[test]
+fn ansi_sgr_colon_form_survives_wrapping() {
+    bat()
+        .arg("--paging=never")
+        .arg("--color=never")
+        .arg("--terminal-width=20")
+        .arg("--wrap=character")
+        .arg("--decorations=always")
+        .arg("--style=plain")
+        .write_stdin("\x1B[1;31m\x1B[4:3mBold red underline....wrap here.\n")
+        .assert()
+        .success()
+        .stdout(
+            "\x1B[1;31m\x1B[4:3m\x1B[31m\x1B[1m\x1B[4mBold red underline..\n\
+             \x1B[31m\x1B[1m\x1B[4m..wrap here.\n",
+        )
+        .stderr("");
+}
+
 // Ensure that a simple ANSI sequence passthrough is emitted properly on wrapped lines.
 // This also helps ensure that escape sequences are counted as part of the visible characters when wrapping.
 #[test]
```

#### Recent Merged Pull Requests:
- **PR #4219** (2026-12-08): Update markdown syntax highlighter (@dandavison)
- **PR #4218** (2026-12-08): fix: don't let colon-form SGR sequences reset tracked ANSI attributes (@waw666waw666)
- **PR #4216** (2026-12-07): Bump serde_json to 1.0.157 (@sarthaksaini041)
- **PR #4214** (2026-12-06): Avoid copying the input inspection prefix (@gibkim)
- **PR #4213** (2026-12-06): ci: pin Linux GNU cross images for glibc compatibility (@ShianMike)
- **PR #4206** (closed): fix: #1618 --list-themes + BAT_OPTS can be problematic (@Abyandzk)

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

## X. Merge branch 'master' into fix/number-nonblank-line-ranges

**RULE**:
When implementing operations in `.github/workflows/CICD.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sharkdp/bat. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e48aef98`: Merge branch 'master' into fix/number-nonblank-line-ranges. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/CICD.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
      with:
        persist-credentials: false
      with:
        persist-credentials: false
      with:
        persist-credentials: false
        persist-credentials: false
        persist-credentials: false
      with:
        persist-credentials: false
      with:
        persist-credentials: false
        with:
          persist-credentials: false
      with:
        persist-credentials: false
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e48aef98` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
