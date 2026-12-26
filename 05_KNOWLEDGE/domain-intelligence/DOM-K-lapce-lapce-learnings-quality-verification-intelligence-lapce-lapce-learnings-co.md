# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: lapce-lapce-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lapce-lapce-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T08:51:47.507Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lapce-lapce-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lapce-lapce-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T08:51:47.507Z`  
> **Learning ID**: `LEARN-EVO-lapce-lapce-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lapce-lapce-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lapce-lapce-learnings.md`  
> **Source**: github ([https://github.com/lapce/lapce](https://github.com/lapce/lapce))  
> **Source Version**: `c36b11f7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T08:51:39.798Z  
> **Learning ID**: `learn-github-lapce-lapce`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): lapce/lapce

> **Canonical Artifact**: `07_PROJECT_LEARNING/lapce-lapce-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lapce/lapce](https://github.com/lapce/lapce))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T08:41:38.251Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lapce/lapce`
- **Description**: Lightning-fast and Powerful Code Editor written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 39285 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `lapce-app/src/config/core.rs`
```
use serde::{Deserialize, Serialize};
use structdesc::FieldNames;

#[derive(FieldNames, Debug, Clone, Deserialize, Serialize, Default)]
#[serde(rename_all = "kebab-case")]
pub struct CoreConfig {
    #[field_names(desc = "Enable modal editing (Vim like)")]
    pub modal: bool,
    #[field_names(desc = "Set the color theme of Lapce")]
    pub color_theme: String,
    #[field_names(desc = "Set the icon theme of Lapce")]
    pub icon_theme: String,
    #[field_names(
        desc = "Enable customised titlebar and disable OS native one (Linux, BSD, Windows)"
    )]
    pub custom_titlebar: bool,
    #[field_names(
        desc = "Only allow double-click to open files in the file explorer"
    )]
    pub file_explorer_double_click: bool,
    #[field_names(
        desc = "Enable auto-reload for the plugin when its configuration changes."
    )]
    pub auto_reload_plugin: bool,
    #[field_names(
        desc = "Match keyboard shortcuts by key position on a US keyboard, not by the character typed"
    )]
    pub shortcuts_by_position: bool,
}

```

### Core Architecture Module: `lapce-core/src/directory.rs`
```
use std::{ffi::OsString, path::PathBuf, sync::OnceLock};

use directories::{BaseDirs, ProjectDirs};

use crate::meta::NAME;

/// The environment variable that names a profile folder when `--profile-dir` is not given.
pub const PROFILE_DIR_VAR: &str = "LAPCE_PROFILE_DIR";

static PROFILE_DIR: OnceLock<PathBuf> = OnceLock::new();

/// The profile folder: the one set by the command line, else the variable's when it is not empty.
fn profile_dir_from(
    set: Option<&PathBuf>,
    var: Option<OsString>,
) -> Option<PathBuf> {
    set.cloned()
        .or_else(|| var.filter(|v| !v.is_empty()).map(PathBuf::from))
}

fn profile_dir() -> Option<PathBuf> {
    profile_dir_from(PROFILE_DIR.get(), std::env::var_os(PROFILE_DIR_VAR))
}

fn created(dir: PathBuf) -> PathBuf {
    if !dir.exists() {
        if let Err(err) = std::fs::create_dir_all(&dir) {
            tracing::error!("{:?}", err);
        }
    }
    dir
}

pub struct Directory {}

impl Directory {
    /// Puts every Lapce directory under `dir`, config in `config` and everything else in `data`,
    /// for this process. Call it before any directory is read. Returns false if a profile folder
    /// was already set.
    pub fn set_profile_dir(dir: PathBuf) -> bool {
        let dir = std::path::absolute(&dir).unwrap_or(dir);
        PROFILE_DIR.set(dir).is_ok()
    }

    /// The profile folder in use, if any.
    pub fn profile_dir() -> Option<PathBuf> {
        profile_dir()
    }

    pub fn home_dir() -> Option<PathBuf> {
        BaseDirs::new().map(|d| PathBuf::from(d.home_dir()))
    }

    #[cfg(not(feature = "portable"))]
    fn project_dirs() -> Option<ProjectDirs> {
        ProjectDirs::from("dev", "lapce", NAME)
    }

    /// Return path adjacent to lapce executable when built as portable
    #[cfg(feature = "portable")]
    fn project_dirs() -> Option<ProjectDirs> {
        if let Ok(current_exe) = std::env::current_exe() {
            if let Some(parent) = current_exe.parent() {
                return ProjectDirs::from_path(parent.join("lapce-data"));
            }
            unreachable!("Couldn't obtain current process parent path");
        }
        unreachable!("Couldn't obtain current process path");
    }

    // Get path of local data directory
    // Local data directory differs from data directory
    // on some platforms and is not transferred across
    // machines
    pub fn data_local_directory() -> Option<PathBuf> {
        if let Some(profile) = profile_dir() {
            return Some(created(profile.join("data")));
        }
        Self::project_dirs().map(|dir| created(dir.data_local_dir().to_path_buf()))
    }

    /// Get the path to logs directory
    /// Each log file is for individual application startup
    pub fn logs_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::data_local_directory() {
            let dir = dir.join("logs");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }
            Some(dir)
        } else {
            None
        }
    }

    /// Get the path to cache directory
    pub fn cache_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::data_local_directory() {
            let dir = dir.join("cache");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }
            Some(dir)
        } else {
            None
        }
    }

    /// Directory to store proxy executables used on local
    /// host as well, as ones uploaded to remote host when
    /// connecting
    pub fn proxy_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::data_local_directory() {
            let dir = dir.join("proxy");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }
            Some(dir)
        } else {
            None
        }
    }
    /// Get the path to the themes folder
    /// Themes are stored within as individual toml files
    pub fn themes_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::data_local_directory() {
            let dir = dir.join("themes");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }
            Some(dir)
        } else {
            None
        }
    }
    // Get the path to plugins directory
    // Each plugin has own directory that contains
    // metadata file and plugin wasm
    pub fn plugins_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::data_local_directory() {
            let dir = dir.join("plugins");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }
            Some(dir)
        } else {
            None
        }
    }

    // Config directory contain only configuration files
    pub fn config_directory() -> Option<PathBuf> {
        if let Some(profile) = profile_dir() {
            return Some(created(profile.join("config")));
        }
        Self::project_dirs().map(|dir| created(dir.config_dir().to_path_buf()))
    }

    pub fn local_socket() -> Option<PathBuf> {
        Self::data_local_directory().map(|dir| dir.join("local.sock"))
    }

    pub fn updates_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::data_local_directory() {
            let dir = dir.join("updates");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }
            Some(dir)
        } else {
            None
        }
    }

    pub fn queries_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::config_directory() {
            let dir = dir.join("queries");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }

            Some(dir)
        } else {
            None
        }
    }

    pub fn grammars_directory() -> Option<PathBuf> {
        if let Some(dir) = Self::data_local_directory() {
            let dir = dir.join("grammars");
            if !dir.exists() {
                if let Err(err) = std::fs::create_dir(&dir) {
                    tracing::error!("{:?}", err);
                }
            }

            Some(dir)
        } else {
            None
        }
    }
}

#[cfg(test)]
mod tests {
    use std::{
        ffi::OsString,
        path::{Path, PathBuf},
    };

    use super::{Directory, PROFILE_DIR_VAR, profile_dir_from};

    fn assert_every_directory_is_under(profile: &Path) {
        let config = Directory::config_directory().unwrap();
        let data = Directory::data_local_directory().unwrap();
        assert_ne!(config, data, "config and data share a folder");
        for (name, dir) in [
            ("config", Some(config)),
            ("data", Some(data)),
            ("logs", Directory::logs_directory()),
            ("cache", Directory::cache_directory()),
            ("proxy", Directory::proxy_directory()),
            ("themes", Directory::themes_directory()),
            ("plugins", Directory::plugins_directory()),
            ("updates", Directory::updates_directory()),
            ("queries", Directory::queries_directory()),
            ("grammars", Directory::grammars_directory()),
        ] {
            let dir = dir.unwrap();
            assert!(dir.starts_with(profile), "{name}: {dir:?}");
            assert!(dir.is_dir(), "{name}: {dir:?} was not made");
        }
        let socket = Directory::local_socket().unwrap();
        assert!(socket.starts_with(profile), "socket: {socket:?}");
    }

    /// The variable the flag test's child reads its profile folder from.
    const FLAG_TEST_DIR: &str = "LAPCE_TEST_PROFILE_FLAG";

    /// Runs the ignored test `name` in a child process with `var` set to a new profile folder.
    /// A profile folder set in this process would stay set for every later test in it.
    fn in_child(name: &str, var: &str) {
        let profile = tempfile::tempdir().unwrap();
        let profile = std::fs::canonicalize(profile.path()).unwrap();
        let output = std::process::Command::new(std::env::current_exe().unwrap())
            .args(["--exact", name, "--ignored", "--nocapture"])
            .env_remove(PROFILE_DIR_VAR)
            .env_remove(FLAG_TEST_DIR)
            .env(var, &profile)
            .output()
            .unwrap();
        let stdout = String::from_utf8_lossy(&output.stdout);
        assert!(
            output.status.success() && stdout.contains("1 passed"),
            "{stdout}{}",
            String::from_utf8_lossy(&output.stderr)
        );
    }

    #[test]
    #[ignore = "run in a child process"]
    fn every_directory_is_under_the_profile_flag() {
        let Some(profile) = std::env::var_os(FLAG_TEST_DIR) else {
            return;
        };
        assert!(Directory::set_profile_dir(PathBuf::from(&profile)));
        assert_every_directory_is_under(Path::new(&profile));
    }

    #[test]
    #[ignore = "run in a child process"]
    fn every_directory_is_under_the_profile_variable() {
        let Some(profile) = std::env::var_os(PROFILE_DIR_VAR) else {
            return;
        };
        assert_every_directory_is_under(Path::new(&profile));
    }

    #[test]
    fn a_profile_folder_holds_every_lapce_directory() {
        in_child(
            "directory::tests::every_directory_is_under_the_profile_flag",
            FLAG_TEST_DIR,
        );
    }

    #[test]
    fn the_profile_variable_holds_every_lapce_directory() {
        in_child
```

### Core Architecture Module: `lapce-core/src/encoding.rs`
```
/// Convert a utf8 offset into a utf16 offset, if possible  
/// `text` is what the offsets are into
pub fn offset_utf8_to_utf16(
    char_indices: impl Iterator<Item = (usize, char)>,
    offset: usize,
) -> usize {
    if offset == 0 {
        return 0;
    }

    let mut utf16_offset = 0;
    let mut last_ich = None;
    for (utf8_offset, ch) in char_indices {
        last_ich = Some((utf8_offset, ch));

        match utf8_offset.cmp(&offset) {
            std::cmp::Ordering::Less => {}
            // We found the right offset
            std::cmp::Ordering::Equal => {
                return utf16_offset;
            }
            // Implies that the offset was inside of a character
            std::cmp::Ordering::Greater => return utf16_offset,
        }

        utf16_offset += ch.len_utf16();
    }

    // TODO: We could use TrustedLen when that is stabilized and it is impl'd on
    // the iterators we use

    // We did not find the offset. This means that it is either at the end
    // or past the end.
    let text_len = last_ich.map(|(i, c)| i + c.len_utf8());
    if text_len == Some(offset) {
        // Since the utf16 offset was being incremented each time, by now it is equivalent to the length
        // but in utf16 characters
        return utf16_offset;
    }

    utf16_offset
}

pub fn offset_utf8_to_utf16_str(text: &str, offset: usize) -> usize {
    offset_utf8_to_utf16(text.char_indices(), offset)
}

/// Convert a utf16 offset into a utf8 offset, if possible  
/// `char_indices` is an iterator over utf8 offsets and the characters
/// It is cloneable so that it can be iterated multiple times. Though it should be cheaply cloneable.
pub fn offset_utf16_to_utf8(
    char_indices: impl Iterator<Item = (usize, char)>,
    offset: usize,
) -> usize {
    if offset == 0 {
        return 0;
    }

    // We accumulate the utf16 char lens until we find the utf8 offset that matches it
    // or, we find out that it went into the middle of sometext
    // We also keep track of the last offset and char in order to calculate the length of the text
    // if we the index was at the end of the string
    let mut utf16_offset = 0;
    let mut last_ich = None;
    for (utf8_offset, ch) in char_indices {
        last_ich = Some((utf8_offset, ch));

        let ch_utf16_len = ch.len_utf16();

        match utf16_offset.cmp(&offset) {
            std::cmp::Ordering::Less => {}
            // We found the right offset
            std::cmp::Ordering::Equal => {
                return utf8_offset;
            }
            // This implies that the offset was in the middle of a character as we skipped over it
            std::cmp::Ordering::Greater => return utf8_offset,
        }

        utf16_offset += ch_utf16_len;
    }

    // We did not find the offset, this means that it was either at the end
    // or past the end
    // Since we've iterated over all the char indices, the utf16_offset is now the
    // utf16 length
    if let Some((last_utf8_offset, last_ch)) = last_ich {
        last_utf8_offset + last_ch.len_utf8()
    } else {
        0
    }
}

pub fn offset_utf16_to_utf8_str(text: &str, offset: usize) -> usize {
    offset_utf16_to_utf8(text.char_indices(), offset)
}

#[cfg(test)]
mod tests {
    // TODO: more tests with unicode characters

    use crate::encoding::{offset_utf8_to_utf16_str, offset_utf16_to_utf8_str};

    #[test]
    fn utf8_to_utf16() {
        let text = "hello world";

        assert_eq!(offset_utf8_to_utf16_str(text, 0), 0);
        assert_eq!(offset_utf8_to_utf16_str("", 0), 0);

        assert_eq!(offset_utf8_to_utf16_str("", 1), 0);

        assert_eq!(offset_utf8_to_utf16_str("h", 0), 0);
        assert_eq!(offset_utf8_to_utf16_str("h", 1), 1);

        assert_eq!(offset_utf8_to_utf16_str(text, text.len()), text.len());

        assert_eq!(
            offset_utf8_to_utf16_str(text, text.len() - 1),
            text.len() - 1
        );

        assert_eq!(offset_utf8_to_utf16_str(text, text.len() + 1), text.len());

        assert_eq!(offset_utf8_to_utf16_str("×", 0), 0);
        assert_eq!(offset_utf8_to_utf16_str("×", 1), 1);
        assert_eq!(offset_utf8_to_utf16_str("×", 2), 1);
        assert_eq!(offset_utf8_to_utf16_str("a×", 0), 0);
        assert_eq!(offset_utf8_to_utf16_str("a×", 1), 1);
        assert_eq!(offset_utf8_to_utf16_str("a×", 2), 2);
        assert_eq!(offset_utf8_to_utf16_str("a×", 3), 2);
    }

    #[test]
    fn utf16_to_utf8() {
        let text = "hello world";

        assert_eq!(offset_utf16_to_utf8_str(text, 0), 0);
        assert_eq!(offset_utf16_to_utf8_str("", 0), 0);

        assert_eq!(offset_utf16_to_utf8_str("", 1), 0);

        assert_eq!(offset_utf16_to_utf8_str("h", 0), 0);
        assert_eq!(offset_utf16_to_utf8_str("h", 1), 1);

        assert_eq!(offset_utf16_to_utf8_str(text, text.len()), text.len());

        assert_eq!(
            offset_utf16_to_utf8_str(text, text.len() - 1),
            text.len() - 1
        );

        assert_eq!(offset_utf16_to_utf8_str(text, text.len() + 1), text.len());

        assert_eq!(offset_utf16_to_utf8_str("×", 0), 0);
        assert_eq!(offset_utf16_to_utf8_str("×", 1), 2);
        assert_eq!(offset_utf16_to_utf8_str("a×", 0), 0);
        assert_eq!(offset_utf16_to_utf8_str("a×", 1), 1);
        assert_eq!(offset_utf16_to_utf8_str("a×", 2), 3);
        assert_eq!(offset_utf16_to_utf8_str("×a", 1), 2);
        assert_eq!(offset_utf16_to_utf8_str("×a", 2), 3);
    }
}

```

### Core Architecture Module: `lapce-core/src/language.rs`
```
use std::{
    collections::{HashMap, HashSet, hash_map::Entry},
    fmt::Write,
    path::Path,
    str::FromStr,
};

use lapce_rpc::style::{LineStyle, Style};
use once_cell::sync::Lazy;
use regex::Regex;
use strum_macros::{AsRefStr, Display, EnumMessage, EnumString, IntoStaticStr};
use tracing::{Level, event};
use tree_sitter::{Point, TreeCursor};

use crate::{
    directory::Directory,
    syntax::highlight::{HighlightConfiguration, HighlightIssue},
};

#[remain::sorted]
pub enum Indent {
    Space(u8),
    Tab,
}

impl Indent {
    const fn tab() -> &'static str {
        Indent::Tab.as_str()
    }

    const fn space(count: u8) -> &'static str {
        Indent::Space(count).as_str()
    }

    const fn as_str(&self) -> &'static str {
        match self {
            Indent::Tab => "\u{0009}",
            #[allow(clippy::wildcard_in_or_patterns)]
            Indent::Space(v) => match v {
                2 => "\u{0020}\u{0020}",
                4 => "\u{0020}\u{0020}\u{0020}\u{0020}",
                8 | _ => {
                    "\u{0020}\u{0020}\u{0020}\u{0020}\u{0020}\u{0020}\u{0020}\u{0020}"
                }
            },
        }
    }
}

const DEFAULT_CODE_GLANCE_LIST: &[&str] = &["source_file"];
const DEFAULT_CODE_GLANCE_IGNORE_LIST: &[&str] = &["source_file"];

#[macro_export]
macro_rules! comment_properties {
    () => {
        CommentProperties {
            single_line_start: None,
            single_line_end: None,

            multi_line_start: None,
            multi_line_end: None,
            multi_line_prefix: None,
        }
    };
    ($s:expr) => {
        CommentProperties {
            single_line_start: Some($s),
            single_line_end: None,

            multi_line_start: None,
            multi_line_end: None,
            multi_line_prefix: None,
        }
    };
    ($s:expr, $e:expr) => {
        CommentProperties {
            single_line_start: Some($s),
            single_line_end: Some($e),

            multi_line_start: None,
            multi_line_end: None,
            multi_line_prefix: None,
        }
    };
    ($sl_s:expr, $sl_e:expr, $ml_s:expr, $ml_e:expr) => {
        CommentProperties {
            single_line_start: Some($sl_s),
            single_line_end: Some($sl_e),

            multi_line_start: Some($sl_s),
            multi_line_end: None,
            multi_line_prefix: Some($sl_e),
        }
    };
}

#[derive(Eq, PartialEq, Hash, Clone, Copy, Debug, PartialOrd, Ord, Default)]
pub struct SyntaxProperties {
    /// An extra check to make sure that the array elements are in the correct order.  
    /// If this id does not match the enum value, a panic will happen with a debug assertion message.
    id: LapceLanguage,

    /// All tokens that can be used for comments in language
    comment: CommentProperties,
    /// The indent unit.  
    /// "  " for bash, "    " for rust, for example.
    indent: &'static str,
    /// Filenames that belong to this language  
    /// `["Dockerfile"]` for Dockerfile, `[".editorconfig"]` for EditorConfig
    files: &'static [&'static str],
    /// File name extensions to determine the language.  
    /// `["py"]` for python, `["rs"]` for rust, for example.
    extensions: &'static [&'static str],
    /// Tree-sitter properties
    tree_sitter: TreeSitterProperties,
}

#[derive(Eq, PartialEq, Hash, Clone, Copy, Debug, PartialOrd, Ord, Default)]
struct TreeSitterProperties {
    /// the grammar name that's in the grammars folder
    grammar: Option<&'static str>,
    /// the grammar fn name
    grammar_fn: Option<&'static str>,
    /// the query folder name
    query: Option<&'static str>,
    /// Preface: Originally this feature was called "Code Lens", which is not
    /// an LSP "Code Lens". It is renamed to "Code Glance", below doc text is
    /// left unchanged.  
    ///
    /// Lists of tree-sitter node types that control how code lenses are built.
    /// The first is a list of nodes that should be traversed and included in
    /// the lens, along with their children. The second is a list of nodes that
    /// should be excluded from the lens, though they will still be traversed.
    /// See `walk_tree` for more details.
    ///
    /// The tree-sitter playground may be useful when creating these lists:
    /// https://tree-sitter.github.io/tree-sitter/playground
    ///
    /// If unsure, use `DEFAULT_CODE_GLANCE_LIST` and
    /// `DEFAULT_CODE_GLANCE_IGNORE_LIST`.
    code_glance: (&'static [&'static str], &'static [&'static str]),
    /// the tree-sitter tag names that can be put in sticky headers
    sticky_headers: &'static [&'static str],
}

impl TreeSitterProperties {
    const DEFAULT: Self = Self {
        grammar: None,
        grammar_fn: None,
        query: None,
        code_glance: (DEFAULT_CODE_GLANCE_LIST, DEFAULT_CODE_GLANCE_IGNORE_LIST),
        sticky_headers: &[],
    };
}

#[derive(Eq, PartialEq, Hash, Clone, Copy, Debug, PartialOrd, Ord, Default)]
struct CommentProperties {
    /// Single line comment token used when commenting out one line.
    /// "#" for python, "//" for rust for example.
    single_line_start: Option<&'static str>,
    single_line_end: Option<&'static str>,

    /// Multi line comment token used when commenting a selection of lines.
    /// "#" for python, "//" for rust for example.
    multi_line_start: Option<&'static str>,
    multi_line_end: Option<&'static str>,
    multi_line_prefix: Option<&'static str>,
}

/// NOTE: Keep the enum variants "fieldless" so they can cast to usize as array
/// indices into the LANGUAGES array.  See method `LapceLanguage::properties`.
///
/// Do not assign values to the variants because the number of variants and
/// number of elements in the LANGUAGES array change as different features
/// selected by the cargo build command.
#[derive(
    Eq,
    PartialEq,
    Ord,
    PartialOrd,
    Hash,
    Clone,
    Copy,
    Debug,
    Display,
    AsRefStr,
    IntoStaticStr,
    EnumString,
    EnumMessage,
    Default,
)]
#[strum(ascii_case_insensitive)]
#[remain::sorted]
pub enum LapceLanguage {
    // Do not move
    #[remain::unsorted]
    #[default]
    #[strum(message = "Plain Text")]
    PlainText,

    #[strum(message = "Ada")]
    Ada,
    #[strum(message = "Adl")]
    Adl,
    #[strum(message = "Agda")]
    Agda,
    #[strum(message = "Astro")]
    Astro,
    #[strum(message = "Bash")]
    Bash,
    #[strum(message = "Bass")]
    Bass,
    #[strum(message = "Beancount")]
    Beancount,
    #[strum(message = "Bibtex")]
    Bibtex,
    #[strum(message = "Bitbake")]
    Bitbake,
    #[strum(message = "Blade")]
    Blade,
    #[strum(message = "C")]
    C,
    #[strum(message = "Clojure")]
    Clojure,
    #[strum(message = "CMake")]
    Cmake,
    #[strum(message = "Comment")]
    Comment,
    #[strum(message = "C++")]
    Cpp,
    #[strum(message = "C#")]
    Csharp,
    #[strum(message = "CSS")]
    Css,
    #[strum(message = "Cue")]
    Cue,
    #[strum(message = "D")]
    D,
    #[strum(message = "Dart")]
    Dart,
    #[strum(message = "Dhall")]
    Dhall,
    #[strum(message = "Diff")]
    Diff,
    #[strum(message = "Dockerfile")]
    Dockerfile,
    #[strum(message = "Dot")]
    Dot,
    #[strum(message = "Elixir")]
    Elixir,
    #[strum(message = "Elm")]
    Elm,
    #[strum(message = "Erlang")]
    Erlang,
    #[strum(message = "Fish Shell")]
    Fish,
    #[strum(message = "Fluent")]
    Fluent,
    #[strum(message = "Forth")]
    Forth,
    #[strum(message = "Fortran")]
    Fortran,
    #[strum(message = "F#")]
    FSharp,
    #[strum(message = "Gitattributes")]
    Gitattributes,
    #[strum(message = "Git (commit)")]
    GitCommit,
    #[strum(message = "Git (config)")]
    GitConfig,
    #[strum(message = "Git (rebase)")]
    GitRebase,
    #[strum(message = "Gleam")]
    Gleam,
    #[strum(message = "Glimmer")]
    Glimmer,
    #[strum(message = "GLSL")]
    Glsl,
    #[strum(message = "Gn")]
    Gn,
    #[strum(message = "Go")]
    Go,
    #[strum(message = "Go (go.mod)")]
    GoMod,
    #[strum(message = "Go (template)")]
    GoTemplate,
    #[strum(message = "Go (go.work)")]
    GoWork,
    #[strum(message = "GraphQL")]
    GraphQl,
    #[strum(message = "Groovy")]
    Groovy,
    #[strum(message = "Hare")]
    Hare,
    #[strum(message = "Haskell")]
    Haskell,
    #[strum(message = "Haxe")]
    Haxe,
    #[strum(message = "HCL")]
    Hcl,
    #[strum(message = "Hosts file (/etc/hosts)")]
    Hosts,
    #[strum(message = "HTML")]
    Html,
    #[strum(message = "INI")]
    Ini,
    #[strum(message = "Java")]
    Java,
    #[strum(message = "JavaScript")]
    Javascript,
    #[strum(message = "Jinja2")]
    Jinja2,
    #[strum(message = "JSDoc")]
    Jsdoc,
    #[strum(message = "JSON")]
    Json,
    #[strum(message = "JSON5")]
    Json5,
    #[strum(message = "Jsonnet")]
    Jsonnet,
    #[strum(message = "JavaScript React")]
    Jsx,
    #[strum(message = "Julia")]
    Julia,
    #[strum(message = "Just")]
    Just,
    #[strum(message = "KDL")]
    Kdl,
    #[strum(message = "Kotlin")]
    Kotlin,
    #[strum(message = "Kotlin Build Script")]
    KotlinBuildScript,
    #[strum(message = "LaTeX")]
    Latex,
    #[strum(message = "Linker Script")]
    Ld,
    #[strum(message = "LLVM")]
    Llvm,
    #[strum(message = "LLVM MIR")]
    LlvmMir,
    #[strum(message = "Log")]
    Log,
    #[strum(message = "Lua")]
    Lua,
    #[strum(message = "Makefile")]
    Make,
    #[strum(message = "Markdown")]
    Markdown,
    #[strum(serialize = "markdown.inline")]
    MarkdownInline,
    #[strum(message = "Meson")]
    Meson,
    #[strum(message = "NASM")]
    Nasm,
    #[strum(message = "Nix")]
    Nix,
    #[strum(message = "Nu (nushell)")]
    Nushell,
    #[strum(message = "Ocaml")]
    Ocaml,
    #[strum(serialize = "ocaml.interface")]
    OcamlInterface,
    #[strum(message = "Odin")]
    Odin,
    #[strum(message = "OpenCL")]
    OpenCl,
    #[strum(message = "Pascal")]
    Pascal,
    #[strum(message = "Pas
```

### Core Architecture Module: `lapce-core/src/lens.rs`
```
use std::mem;

use lapce_xi_rope::{
    Cursor, Delta, Interval, Metric,
    interval::IntervalBounds,
    tree::{DefaultMetric, Leaf, Node, NodeInfo, TreeBuilder},
};

const MIN_LEAF: usize = 5;
const MAX_LEAF: usize = 10;

pub type LensNode = Node<LensInfo>;

#[derive(Clone)]
pub struct Lens(LensNode);

#[derive(Clone, Debug)]
pub struct LensInfo(usize);

#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct LensData {
    len: usize,
    line_height: usize,
}

#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct LensLeaf {
    len: usize,
    data: Vec<LensData>,
    total_height: usize,
}

pub struct LensIter<'a> {
    cursor: Cursor<'a, LensInfo>,
    end: usize,
}

impl Lens {
    pub fn len(&self) -> usize {
        self.0.len()
    }

    pub fn is_empty(&self) -> bool {
        self.len() == 0
    }

    pub fn line_of_height(&self, height: usize) -> usize {
        let max_height = self.0.count::<LensMetric>(self.0.len());
        if height >= max_height {
            return self.0.len();
        }
        self.0.count_base_units::<LensMetric>(height)
    }

    pub fn height_of_line(&self, line: usize) -> usize {
        let line = self.0.len().min(line);
        self.0.count::<LensMetric>(line)
    }

    pub fn iter(&self) -> LensIter<'_> {
        LensIter {
            cursor: Cursor::new(&self.0, 0),
            end: self.len(),
        }
    }

    pub fn iter_chunks<I: IntervalBounds>(&self, range: I) -> LensIter<'_> {
        let Interval { start, end } = range.into_interval(self.len());

        LensIter {
            cursor: Cursor::new(&self.0, start),
            end,
        }
    }

    pub fn apply_delta<M: NodeInfo>(&mut self, _delta: &Delta<M>) {}
}

impl NodeInfo for LensInfo {
    type L = LensLeaf;

    fn accumulate(&mut self, other: &Self) {
        self.0 += other.0;
    }

    fn compute_info(l: &LensLeaf) -> LensInfo {
        LensInfo(l.total_height)
    }
}

impl Leaf for LensLeaf {
    fn len(&self) -> usize {
        self.len
    }

    fn is_ok_child(&self) -> bool {
        self.data.len() >= MIN_LEAF
    }

    fn push_maybe_split(
        &mut self,
        other: &LensLeaf,
        iv: Interval,
    ) -> Option<LensLeaf> {
        let (iv_start, iv_end) = iv.start_end();
        let mut accum = 0;
        let mut added_len = 0;
        let mut added_height = 0;
        for sec in &other.data {
            if accum + sec.len < iv_start {
                accum += sec.len;
                continue;
            }

            if accum + sec.len <= iv_end {
                accum += sec.len;
                self.data.push(LensData {
                    len: sec.len,
                    line_height: sec.line_height,
                });
                added_len += sec.len;
                added_height += sec.len * sec.line_height;
                continue;
            }

            let len = iv_end - (accum + sec.len);
            self.data.push(LensData {
                len,
                line_height: sec.line_height,
            });
            added_len += len;
            added_height += sec.len * sec.line_height;
            break;
        }
        self.len += added_len;
        self.total_height += added_height;

        if self.data.len() <= MAX_LEAF {
            None
        } else {
            let splitpoint = self.data.len() / 2; // number of spans
            let new = self.data.split_off(splitpoint);
            let new_len = new.iter().map(|d| d.len).sum();
            let new_height = new.iter().map(|d| d.len * d.line_height).sum();
            self.len -= new_len;
            self.total_height -= new_height;
            Some(LensLeaf {
                len: new_len,
                data: new,
                total_height: new_height,
            })
        }
    }
}

#[derive(Copy, Clone)]
pub struct LensMetric(());

impl Metric<LensInfo> for LensMetric {
    fn measure(info: &LensInfo, _len: usize) -> usize {
        info.0
    }

    fn to_base_units(l: &LensLeaf, in_measured_units: usize) -> usize {
        if in_measured_units > l.total_height {
            l.len
        } else if in_measured_units == 0 {
            0
        } else {
            let mut line = 0;
            let mut accum = 0;
            for data in l.data.iter() {
                let leaf_height = data.line_height * data.len;
                let accum_height = accum + leaf_height;
                if accum_height > in_measured_units {
                    return line + (in_measured_units - accum) / data.line_height;
                }
                accum = accum_height;
                line += data.len;
            }
            line
        }
    }

    fn from_base_units(l: &LensLeaf, in_base_units: usize) -> usize {
        let mut line = 0;
        let mut accum = 0;
        for data in l.data.iter() {
            if in_base_units < line + data.len {
                return accum + (in_base_units - line) * data.line_height;
            }
            accum += data.len * data.line_height;
            line += data.len;
        }
        accum
    }

    fn is_boundary(_l: &LensLeaf, _offset: usize) -> bool {
        true
    }

    fn prev(_l: &LensLeaf, offset: usize) -> Option<usize> {
        if offset == 0 { None } else { Some(offset - 1) }
    }

    fn next(l: &LensLeaf, offset: usize) -> Option<usize> {
        if offset < l.len {
            Some(offset + 1)
        } else {
            None
        }
    }

    fn can_fragment() -> bool {
        false
    }
}

impl DefaultMetric for LensInfo {
    type DefaultMetric = LensBaseMetric;
}

#[derive(Copy, Clone)]
pub struct LensBaseMetric(());

impl Metric<LensInfo> for LensBaseMetric {
    fn measure(_: &LensInfo, len: usize) -> usize {
        len
    }

    fn to_base_units(_: &LensLeaf, in_measured_units: usize) -> usize {
        in_measured_units
    }

    fn from_base_units(_: &LensLeaf, in_base_units: usize) -> usize {
        in_base_units
    }

    fn is_boundary(l: &LensLeaf, offset: usize) -> bool {
        LensMetric::is_boundary(l, offset)
    }

    fn prev(l: &LensLeaf, offset: usize) -> Option<usize> {
        LensMetric::prev(l, offset)
    }

    fn next(l: &LensLeaf, offset: usize) -> Option<usize> {
        LensMetric::next(l, offset)
    }

    fn can_fragment() -> bool {
        false
    }
}

pub struct LensBuilder {
    b: TreeBuilder<LensInfo>,
    leaf: LensLeaf,
}

impl Default for LensBuilder {
    fn default() -> LensBuilder {
        LensBuilder {
            b: TreeBuilder::new(),
            leaf: LensLeaf::default(),
        }
    }
}

impl LensBuilder {
    pub fn new() -> LensBuilder {
        LensBuilder::default()
    }

    pub fn add_section(&mut self, len: usize, line_height: usize) {
        if self.leaf.data.len() == MAX_LEAF {
            let leaf = mem::take(&mut self.leaf);
            self.b.push(Node::from_leaf(leaf));
        }
        self.leaf.len += len;
        self.leaf.total_height += len * line_height;
        self.leaf.data.push(LensData { len, line_height });
    }

    pub fn build(mut self) -> Lens {
        self.b.push(Node::from_leaf(self.leaf));
        Lens(self.b.build())
    }
}

impl Iterator for LensIter<'_> {
    type Item = (usize, usize);

    fn next(&mut self) -> Option<Self::Item> {
        if self.cursor.pos() >= self.end {
            return None;
        }
        if let Some((leaf, leaf_pos)) = self.cursor.get_leaf() {
            if leaf.data.is_empty() {
                return None;
            }
            let line = self.cursor.pos();
            self.cursor.next::<LensMetric>();

            let mut lines = 0;
            for data in leaf.data.iter() {
                if leaf_pos < data.len + lines {
                    return Some((line, data.line_height));
                }
                lines += data.len;
            }
            return None;
        }
        None
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_lens_metric() {
        let mut builder = LensBuilder::new();
        builder.add_section(10, 2);
        builder.add_section(1, 25);
        builder.add_section(20, 3);
        let lens = builder.build();

        assert_eq!(31, lens.len());
        assert_eq!(0, lens.height_of_line(0));
        assert_eq!(2, lens.height_of_line(1));
        assert_eq!(20, lens.height_of_line(10));
        assert_eq!(45, lens.height_of_line(11));
        assert_eq!(48, lens.height_of_line(12));
        assert_eq!(105, lens.height_of_line(31));
        assert_eq!(105, lens.height_of_line(32));
        assert_eq!(105, lens.height_of_line(62));

        assert_eq!(0, lens.line_of_height(0));
        assert_eq!(0, lens.line_of_height(1));
        assert_eq!(1, lens.line_of_height(2));
        assert_eq!(1, lens.line_of_height(3));
        assert_eq!(2, lens.line_of_height(4));
        assert_eq!(2, lens.line_of_height(5));
        assert_eq!(3, lens.line_of_height(6));
        assert_eq!(10, lens.line_of_height(20));
        assert_eq!(10, lens.line_of_height(44));
        assert_eq!(11, lens.line_of_height(45));
        assert_eq!(11, lens.line_of_height(46));
        assert_eq!(31, lens.line_of_height(105));
        assert_eq!(31, lens.line_of_height(106));
    }

    #[test]
    fn test_lens_iter() {
        let mut builder = LensBuilder::new();
        builder.add_section(10, 2);
        builder.add_section(1, 25);
        builder.add_section(2, 3);
        let lens = builder.build();

        let mut iter = lens.iter();
        assert_eq!(Some((0, 2)), iter.next());
        assert_eq!(Some((1, 2)), iter.next());
        assert_eq!(Some((2, 2)), iter.next());
        for _ in 0..7 {
            iter.next();
        }
        assert_eq!(Some((10, 25)), iter.next());
        assert_eq!(Some((11, 3)), iter.next());
        assert_eq!(Some((12, 3)), iter.next());
        assert_eq!(None, iter.next());

        let mut iter = lens.iter_chunks(9..12);
        assert_eq!(Some((9, 2)), iter.next());
        
```

### Core Architecture Module: `lapce-core/src/lib.rs`
```
#![allow(clippy::manual_clamp)]

pub mod directory;
pub mod encoding;
pub mod language;
pub mod lens;
pub mod meta;
pub mod rope_text_pos;
pub mod style;
pub mod syntax;
// This is primarily being re-exported to avoid changing every single usage
// in lapce-app. We should probably remove this at some point.
pub use floem_editor_core::*;

```

### Core Architecture Module: `lapce-core/src/meta.rs`
```
#[derive(strum_macros::AsRefStr, PartialEq, Eq)]
pub enum ReleaseType {
    Debug,
    Stable,
    Nightly,
}

include!(concat!(env!("OUT_DIR"), "/meta.rs"));

```

### Core Architecture Module: `lapce-core/src/rope_text_pos.rs`
```
use floem_editor_core::buffer::rope_text::RopeText;
use lsp_types::Position;

use crate::encoding::{offset_utf8_to_utf16, offset_utf16_to_utf8};

pub trait RopeTextPosition: RopeText {
    /// Converts a UTF8 offset to a UTF16 LSP position
    /// Returns None if it is not a valid UTF16 offset
    fn offset_to_position(&self, offset: usize) -> Position {
        let (line, col) = self.offset_to_line_col(offset);
        let line_offset = self.offset_of_line(line);

        let utf16_col =
            offset_utf8_to_utf16(self.char_indices_iter(line_offset..), col);

        Position {
            line: line as u32,
            character: utf16_col as u32,
        }
    }

    fn offset_of_position(&self, pos: &Position) -> usize {
        let (line, column) = self.position_to_line_col(pos);

        self.offset_of_line_col(line, column)
    }

    fn position_to_line_col(&self, pos: &Position) -> (usize, usize) {
        let line = pos.line as usize;
        let line_offset = self.offset_of_line(line);

        let column = offset_utf16_to_utf8(
            self.char_indices_iter(line_offset..),
            pos.character as usize,
        );

        (line, column)
    }
}
impl<T: RopeText> RopeTextPosition for T {}

```

### Core Architecture Module: `lapce-core/src/style.rs`
```
use std::str;

use lapce_rpc::style::{LineStyle, Style};
use lapce_xi_rope::{LinesMetric, Rope, spans::Spans};

pub const SCOPES: &[&str] = &[
    "constant",
    "type",
    "type.builtin",
    "property",
    "comment",
    "constructor",
    "function",
    "label",
    "keyword",
    "string",
    "variable",
    "variable.other.member",
    "operator",
    "attribute",
    "escape",
    "embedded",
    "symbol",
    "punctuation",
    "punctuation.special",
    "punctuation.delimiter",
    "text",
    "text.literal",
    "text.title",
    "text.uri",
    "text.reference",
    "string.escape",
    "conceal",
    "none",
    "tag",
    "markup.bold",
    "markup.italic",
    "markup.list",
    "markup.quote",
    "markup.heading",
    "markup.link.url",
    "markup.link.label",
    "markup.link.text",
];

pub fn line_styles(
    text: &Rope,
    line: usize,
    styles: &Spans<Style>,
) -> Vec<LineStyle> {
    let max_line = text.measure::<LinesMetric>() + 1;

    if line >= max_line {
        return Vec::new();
    }

    let start_offset = text.offset_of_line(line);
    let end_offset = text.offset_of_line(line + 1);
    let line_styles: Vec<LineStyle> = styles
        .iter_chunks(start_offset..end_offset)
        .filter_map(|(iv, style)| {
            let start = iv.start();
            let end = iv.end();
            if start > end_offset || end < start_offset {
                None
            } else {
                let start = start.saturating_sub(start_offset);
                let end = end - start_offset;
                let style = style.clone();
                Some(LineStyle { start, end, style })
            }
        })
        .collect();
    line_styles
}

```

### Core Architecture Module: `lapce-core/src/syntax/edit.rs`
```
use floem_editor_core::buffer::rope_text::{RopeText, RopeTextRef};
use lapce_xi_rope::{
    Rope, RopeDelta, RopeInfo,
    delta::{DeltaElement, InsertDelta},
    multiset::{CountMatcher, Subset},
};
use tree_sitter::Point;

#[derive(Clone)]
pub struct SyntaxEdit(pub(crate) Vec<tree_sitter::InputEdit>);

impl SyntaxEdit {
    pub fn new(edits: Vec<tree_sitter::InputEdit>) -> Self {
        Self(edits)
    }

    pub fn from_delta(text: &Rope, delta: RopeDelta) -> SyntaxEdit {
        let (ins_delta, deletes) = delta.factor();

        Self::from_factored_delta(text, &ins_delta, &deletes)
    }

    pub fn from_factored_delta(
        text: &Rope,
        ins_delta: &InsertDelta<RopeInfo>,
        deletes: &Subset,
    ) -> SyntaxEdit {
        let deletes = deletes.transform_expand(&ins_delta.inserted_subset());

        let mut edits = Vec::new();

        let mut insert_edits = Vec::new();
        // Two inserts without a copy between them stand at one place of the old text.
        let mut old_offset = 0;
        for element in &ins_delta.els {
            match element {
                DeltaElement::Copy(_, end) => old_offset = *end,
                DeltaElement::Insert(inserted) => {
                    insert_edits
                        .push(create_insert_edit(text, old_offset, inserted));
                }
            }
        }
        insert_edits.reverse();
        edits.append(&mut insert_edits);

        let text = ins_delta.apply(text);
        let mut delete_edits: Vec<tree_sitter::InputEdit> = deletes
            .range_iter(CountMatcher::NonZero)
            .map(|(start, end)| create_delete_edit(&text, start, end))
            .collect();
        delete_edits.reverse();
        edits.append(&mut delete_edits);

        SyntaxEdit::new(edits)
    }
}

fn point_at_offset(text: &Rope, offset: usize) -> Point {
    let text = RopeTextRef::new(text);
    let line = text.line_of_offset(offset);
    let col = offset - text.offset_of_line(line);
    Point::new(line, col)
}

fn traverse(point: Point, text: &str) -> Point {
    let Point {
        mut row,
        mut column,
    } = point;

    for ch in text.chars() {
        if ch == '\n' {
            row += 1;
            column = 0;
        } else {
            column += ch.len_utf8();
        }
    }
    Point { row, column }
}

pub fn create_insert_edit(
    old_text: &Rope,
    start: usize,
    inserted: &Rope,
) -> tree_sitter::InputEdit {
    let start_position = point_at_offset(old_text, start);
    tree_sitter::InputEdit {
        start_byte: start,
        old_end_byte: start,
        new_end_byte: start + inserted.len(),
        start_position,
        old_end_position: start_position,
        new_end_position: traverse(
            start_position,
            &inserted.slice_to_cow(0..inserted.len()),
        ),
    }
}

pub fn create_delete_edit(
    old_text: &Rope,
    start: usize,
    end: usize,
) -> tree_sitter::InputEdit {
    let start_position = point_at_offset(old_text, start);
    let end_position = point_at_offset(old_text, end);
    tree_sitter::InputEdit {
        start_byte: start,
        // The old end byte position was at the end
        old_end_byte: end,
        // but since we're deleting everything up to it, it gets 'moved' to where we start
        new_end_byte: start,

        start_position,
        old_end_position: end_position,
        new_end_position: start_position,
    }
}

#[cfg(test)]
mod tests {
    use std::sync::{Arc, atomic::AtomicUsize};

    use lapce_xi_rope::{Delta, Interval, Rope, RopeDelta};
    use tree_sitter::{InputEdit, Point};

    use super::SyntaxEdit;
    use crate::{
        buffer::{Buffer, rope_text::RopeText},
        cursor::CursorAffinity,
        editor::EditType,
        selection::{SelRegion, Selection},
        syntax::{SyntaxLayers, highlight::HighlightConfiguration},
    };

    /// A column counts the bytes from the start of its line.
    #[test]
    fn an_edit_has_the_places_of_its_ends() {
        let text = Rope::from("one\ntwo \u{5b57} three\nfour");
        let in_two = text.offset_of_line(1) + 4;
        let point = Point::new;
        for (from, to, new, places) in [
            (in_two, in_two, "a\u{f6}", [(1, 4), (1, 4), (1, 7)]),
            (in_two, in_two, "a\n\u{5b57}b", [(1, 4), (1, 4), (2, 4)]),
            (in_two, in_two + 3, "", [(1, 4), (1, 7), (1, 4)]),
            (2, in_two, "", [(0, 2), (1, 4), (0, 2)]),
            (text.len(), text.len(), "x", [(2, 4), (2, 4), (2, 5)]),
        ] {
            let interval = Interval::new(from, to);
            let delta = Delta::simple_edit(interval, Rope::from(new), text.len());
            let SyntaxEdit(edits) = SyntaxEdit::from_delta(&text, delta);
            let [edit] = edits.as_slice() else {
                panic!("{} edits", edits.len());
            };
            let found = [
                edit.start_position,
                edit.old_end_position,
                edit.new_end_position,
            ];
            let places = places.map(|(row, column)| point(row, column));
            assert_eq!(found, places, "{from}..{to} for {new:?}");
        }
    }

    /// The bytes of the text after each edit, the one before them first. Those that an edit puts in
    /// are as `new` has them.
    fn texts_between(old: &str, new: &str, edits: &[InputEdit]) -> Vec<Vec<u8>> {
        let mut ids: Vec<usize> = (0..old.len()).collect();
        let mut texts = vec![ids.clone()];
        let mut next_id = old.len();
        for edit in edits {
            let put_in = edit.new_end_byte - edit.start_byte;
            let put_in_ids = next_id..next_id + put_in;
            next_id += put_in;
            ids.splice(edit.start_byte..edit.old_end_byte, put_in_ids);
            texts.push(ids.clone());
        }
        assert_eq!(ids.len(), new.len(), "the length after {edits:?}");
        let mut bytes = old.as_bytes().to_vec();
        bytes.resize(next_id, b'?');
        for (id, byte) in ids.iter().zip(new.bytes()) {
            if *id < old.len() {
                assert_eq!(bytes[*id], byte, "{old:?} to {new:?} by {edits:?}");
            }
            bytes[*id] = byte;
        }
        let as_bytes = |ids: Vec<usize>| ids.iter().map(|id| bytes[*id]).collect();
        texts.into_iter().map(as_bytes).collect()
    }

    /// Claims that the edits make the new text of the old one, each place given in bytes and in rows
    /// and columns.
    #[track_caller]
    fn assert_leads_to(old: &Rope, delta: &RopeDelta) {
        let SyntaxEdit(edits) = SyntaxEdit::from_delta(old, delta.clone());
        let new = delta.apply(old).to_string();
        let texts = texts_between(&old.to_string(), &new, &edits);
        let point = |text: &[u8], offset: usize| {
            let before = &text[..offset];
            let line = before.iter().rposition(|byte| *byte == b'\n');
            let row = before.iter().filter(|byte| **byte == b'\n').count();
            Point::new(row, offset - line.map_or(0, |at| at + 1))
        };
        for (edit, between) in edits.iter().zip(texts.windows(2)) {
            let places = [
                point(&between[0], edit.start_byte),
                point(&between[0], edit.old_end_byte),
                point(&between[1], edit.new_end_byte),
            ];
            let given = [
                edit.start_position,
                edit.old_end_position,
                edit.new_end_position,
            ];
            assert_eq!(given, places, "{old:?} to {new:?} by {edits:?}");
        }
    }

    /// The numbers of a seed.
    struct Random(u64);

    impl Random {
        fn below(&mut self, n: usize) -> usize {
            self.0 ^= self.0 << 13;
            self.0 ^= self.0 >> 7;
            self.0 ^= self.0 << 17;
            (self.0 >> 11) as usize % n
        }

        /// Where a letter of `text` begins or it ends.
        fn place(&mut self, text: &Rope) -> usize {
            let offset = self.below(text.len() + 1);
            text.at_or_prev_codepoint_boundary(offset).unwrap_or(0)
        }

        /// Carets and selections, of which many begin where another ends.
        fn selection(&mut self, text: &Rope) -> Selection {
            let count = 1 + self.below(4);
            let mut places: Vec<_> =
                (0..count + 1).map(|_| self.place(text)).collect();
            places.sort();
            let mut selection = Selection::new();
            for ends in places.windows(2) {
                let from = if self.below(3) == 0 { ends[1] } else { ends[0] };
                selection.add_region(SelRegion::new(
                    from,
                    ends[1],
                    CursorAffinity::Backward,
                    None,
                ));
            }
            selection
        }
    }

    #[test]
    fn the_edits_of_any_change_lead_to_the_new_text() {
        const PARTS: [&str; 6] =
            ["", "a", "\n", "\u{5b57}", "b\u{f6}\n", "\u{2192}\nc\n"];
        for seed in 1..=300 {
            let mut random = Random(seed * 0x9e37_79b9);
            let mut buffer = Buffer::new("one\ntwo \u{5b57}\n\u{2192}\nfour\n");
            for _ in 0..30 {
                let old = buffer.text().clone();
                let change = match random.below(5) {
                    0 => buffer.do_undo().map(|undo| undo.1),
                    1 => buffer.do_redo().map(|redo| redo.1),
                    _ => {
                        let selection = random.selection(&old);
                        let part = PARTS[random.below(PARTS.len())];
                        buffer.reset_edit_type();
                        let edit = buffer.edit([(selection, part)], EditType::Other);
                        Some(edit.1)
                    }
                };
                if let Some(delta) = change {
                    assert_leads_to(&old, &delta);
                }
            }
        }
    }

    /// The undo puts in the two parts of the block, with 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4127** (2026-12-26): **Fix a crash on an undo around a line deleted before**
  *Symptoms*: An undo could end Lapce with all unsaved text, or leave wrong colours, in a file with colours: delete a line, delete the block of lines around where it was, undo. No quick typing is needed. Selections that touch each other and are replaced did the same.  - Such a change puts in two pieces of text at one place. tree-sitter was told that the second stands as far on as the first is long. In a text with letters beyond ASCII that can be inside of a letter, where reading the text panics. The place of an insert is now the end of the text kept before it. - The columns of an edit counted from the end of its line, and those of new text in letters. They count from the line's start, in bytes, as tree-sitter wants them. - tree-sitter calls from C for the text it reads, and a panic can't pass C, so any wrong offset there ended the process. It now gets the bytes from any offset, or none past the end.  A random test follows typing, several carets, selections that touch, undo and redo, and checks each edit's places in bytes and in rows and columns against the text before and after it.  - [x] Added an entry to `CHANGELOG.md` if this change could be valuable to users 

- **Issue #4120** (2026-12-26): **Search by whole letters, and to an end**
  *Symptoms*: A search could end Lapce, with unsaved text in it:  - for whole words, when a match ends with a letter beyond ASCII - for a regular expression that can match nothing, such as `x*` or `foo|`, beside such a letter; with whole words on also in plain ASCII - with the on-screen find, in a line with such a letter before the match  Next, Previous and Replace Next with such a regular expression never ended. All of the find now goes through one loop over the matches in place of seven.  Also:  - Replace All replaces what is found in the text as it is at that moment. It went by the last search that was done, which could be of the text before an edit. That answer is no longer taken for the marks and the count either. - `^` is found once in a line. The search went on in the rest of the line as if that were a line, so `^a` was found three times in "aaa". - A match of nothing is found at the end of the text too. - A first letter beyond ASCII in upper case, as in "École", is found when the case does not count. It was not found at all. - The search of the workspace's files answers for a `$` that is not at the end of the file. Its thread ended without an answer. 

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

### Incident Patch 1: `a1ca8f24` (2026-12-26)
**Commit Message**: Never panic where tree-sitter reads the text

It calls for the text from C, which a panic can't pass, so that any wrong offset ended Lapce.

**File**: `lapce-core/src/syntax/mod.rs` (modified, +1/-11)
```diff
@@ -437,17 +437,7 @@ impl LanguageLayer {
         unsafe { parser.set_cancellation_flag(Some(cancellation_flag)) };
         let tree = parser
             .parse_with(
-                &mut |byte, _| {
-                    if byte <= source.len() {
-                        source
-                            .iter_chunks(byte..)
-                            .next()
-                            .map(|s| s.as_bytes())
-                            .unwrap_or(&[])
-                    } else {
-                        &[]
-                    }
-                },
+                &mut |byte, _| util::bytes_from(source, byte),
                 had_edits.then_some(()).and(self.tree.as_ref()),
             )
             .ok_or(Error::Cancelled)?;
```

**File**: `lapce-core/src/syntax/util.rs` (modified, +5/-1)
```diff
@@ -81,7 +81,11 @@ mod tests {
         parser.set_language(&tree_sitter_json::language()).unwrap();
         let tree = parser.parse("[\"a\", \"b\", 1234]", None).unwrap();
         let array = tree.root_node().child(0).unwrap();
-        for text in ["", "\u{5b57}\u{2192}", "\u{1f980}\u{5b57}\u{2192}\u{1f980}\u{1f980}"] {
+        for text in [
+            "",
+            "\u{5b57}\u{2192}",
+            "\u{1f980}\u{5b57}\u{2192}\u{1f980}\u{1f980}",
+        ] {
             let rope = Rope::from(text);
             for n in 0..array.child_count() {
                 let node = array.child(n).unwrap();
```

---

### Incident Patch 2: `e42b9892` (2026-12-26)
**Commit Message**: Merge pull request #4100 from lapce/a-large-diff-is-quick

Keep how many rows the lines of a diff take

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -17,6 +17,7 @@
 - A swipe stays in the list or editor it began over, and near an axis on that axis. On Wayland the text goes on after a swipe on a touchpad
 - The wheel over the line numbers and over the hidden lines of a diff scrolls as over the text
 - The caret goes over the hidden lines of a diff in one step, and a jump or a find into them shows them. A diff opens with the caret on its first difference, and has a row for the empty line after a file's last line break
+- Typing in a large diff and changing its width are several times quicker
 - When Lapce hits an internal error (a panic), it writes a `crash-*.log` file with a backtrace to its logs folder and shows a notice with the file's path
 
 ### Bug Fixes
```

**File**: `lapce-app/src/doc.rs` (modified, +2/-0)
```diff
@@ -2663,6 +2663,8 @@ impl Styling for DocStyling {
         self.apply_colorization(edid, style, line, &default, attrs_list);
 
         let phantom_text = self.doc.phantom_text(edid, style, line);
+        // A style that changes how wide a letter is, such as bold, has to be in the key of a line
+        // in diff_counts.rs too: a diff keeps the number of a line's rows over a change of styles.
         for line_style in self.doc.line_style(line).iter() {
             if let Some(fg_color) = line_style.style.fg_color.as_ref() {
                 if let Some(fg_color) = config.style_color(fg_color) {
```

**File**: `lapce-app/src/editor.rs` (modified, +36/-21)
```diff
@@ -102,6 +102,7 @@ use crate::{
 };
 
 pub mod diff;
+pub mod diff_counts;
 pub mod diff_lines;
 pub mod diff_rows;
 pub mod diff_scroll;
@@ -3337,24 +3338,36 @@ impl EditorData {
         (offset, false, CursorAffinity::Backward)
     }
 
-    /// Lays out the lines a step can lead to, which can be hidden. floem would do so and take each
-    /// for a line that is drawn, and with one above the view it would shift the view.
+    /// Lays out the lines a step can lead to, which can be hidden.
     fn lay_out_around_carets(&self, cursor: &Cursor) {
+        self.lay_out_carets(cursor, 1);
+    }
+
+    /// Lays out the lines of a diff's carets and selections with `around` more to each side. floem
+    /// would do so when it needs them, take each for a line that is drawn, and with one above the
+    /// view it would shift the view.
+    pub fn lay_out_carets(&self, cursor: &Cursor, around: usize) {
         let last_line = self.editor.last_line();
-        let around = |offset: usize| {
+        let lay_out = |offset: usize| {
+            // After an edit the carets can still be those of the text before.
+            let offset = offset.min(self.editor.rope_text().len());
             let line = self.editor.line_of_offset(offset);
-            for line in line.saturating_sub(1)..=(line + 1).min(last_line) {
+            for line in line.saturating_sub(around)..=(line + around).min(last_line)
+            {
                 self.editor.text_layout_trigger(line, false);
             }
         };
         match &cursor.mode {
             CursorMode::Insert(selection) => {
                 for region in selection.regions() {
-                    around(region.start);
-                    around(region.end);
+                    lay_out(region.start);
+                    lay_out(region.end);
                 }
             }
-            _ => around(cursor.offset()),
+            _ => {
+                lay_out(cursor.start_offset());
+                lay_out(cursor.offset());
+            }
         }
     }
 
@@ -3430,13 +3443,8 @@ impl EditorData {
             let went_on = (to > line) == forward;
             match movement {
                 Movement::Down | Movement::Up if went_on => {
-                    let index = match forward {
-                        true => 0,
-                        false => {
-                            let layout = editor.text_layout_trigger(to, false);
-                            layout.line_count() - 1
-                        }
-                    };
+                    let rows = editor.text_layout_trigger(to, false).line_count();
+                    let index = if forward { 0 } else { rows - 1 };
                     let rvline = RVLine::new(to, index);
                     let start = ColPosition::Start;
                     let horiz = horiz.unwrap_or(&start);
@@ -3985,17 +3993,23 @@ pub(crate) fn compute_screen_lines(
                     }
                 };
                 let first = row - index;
-                let line_rows = lines
-                    .iter_rvlines_init(
+                // Not as the iterator below does, which takes the line for one above the view.
+                let layout = lines.get_init_text_layout(
+                    cache_rev, config_id, &text_prov, line, false,
+                );
+                // None are left in the empty space under the line.
+                let in_view = layout.line_count().saturating_sub(index);
+                let in_view = in_view.min(shown.end - row);
+                let line_rows = (in_view > 0).then(|| {
+                    lines.iter_rvlines_init(
                         &text_prov,
                         cache_rev,
                         config_id,
-                        RVLine::new(line, 0),
+                        RVLine::new(line, index),
                         false,
                     )
-                    .take_while(|info| info.rvline.line == line)
-                    .skip(index);
-                for vline_info in line_rows {
+                });
+                for vline_info in line_rows.into_iter().flatten().take(in_view) {
                     let rvline = vline_info.rvline;
                     let vline_y = ((first + rvline.line_index) * line_height) as f64;
                     rvlines.push(rvline);
@@ -4010,7 +4024,8 @@ pub(crate) fn compute_screen_lines(
                 }
                 // The next line, past the space there may be under this one.
                 row += 1;
-                while matches!(rows.at(side, row), Place::Line { line: l, .. } if l == line)
+                while row < shown.end
+                    && matches!(rows.at(side, row), Place::Line { line: l, .. } if l == line)
                 {
                     row += 1;
                 }
```

**File**: `lapce-app/src/editor/diff.rs` (modified, +7/-2)
```diff
@@ -35,6 +35,7 @@ use serde::{Deserialize, Serialize};
 
 use super::{
     EditorData, EditorViewKind,
+    diff_counts::Counts,
     diff_lines::{
         Moved, diff_lines, hide_far_lines, hide_what_was_hidden, show_line,
     },
@@ -480,6 +481,7 @@ fn rows(
     sides: [&EditorData; 2],
 ) -> Memo<Rc<DiffRows>> {
     let sides = sides.map(|side| {
+        let side = side.clone();
         let editor = side.editor.clone();
         let doc = side.doc_signal();
         let config = side.common.config;
@@ -488,22 +490,25 @@ fn rows(
             let editor = editor.clone();
             cx.create_memo(move |_| Wrap(resolved_wrap(&editor)))
         };
+        let counts = Rc::new(RefCell::new(Counts::default()));
         move || {
             doc.get().cache_rev().track();
             config.track();
             editor.floem_style_id.track();
             // floem's own effect may come after this.
             editor.lines().set_wrap(wrap.get().0);
             let editor = editor.clone();
+            let counts = counts.clone();
+            counts.borrow_mut().begin(&editor, wrap.get().0);
+            side.lay_out_carets(&side.cursor().get_untracked(), 0);
             let last_line = editor.last_line();
             move |line: usize| {
                 // Until the changes of an edit are there, those before it can name lines that
                 // are gone.
                 if line > last_line {
                     return 1;
                 }
-                // Without telling of the layout: what is made of it here is all there is to do.
-                editor.text_layout_trigger(line, false).line_count()
+                counts.borrow_mut().rows(&editor, line)
             }
         }
     });
```

**File**: `lapce-app/src/editor/diff_counts.rs` (added, +215/-0)
```diff
@@ -0,0 +1,215 @@
+//! How many rows the lines of an editor take, kept by what a line consists of.
+//!
+//! A line that has the same text and hints as one counted before has as many rows, so that an edit
+//! or a new colour lays out no line but those it changed. Nothing has to be told of an edit, and
+//! nothing is wrong when it is not. For another width the lines are broken anew, which takes a
+//! small part of the time that shaping their letters does.
+
+use std::{
+    collections::HashMap,
+    hash::{DefaultHasher, Hash, Hasher},
+    sync::Arc,
+};
+
+use floem::{
+    reactive::{SignalGet, SignalWith},
+    views::editor::{
+        Editor,
+        layout::TextLayoutLine,
+        phantom_text::PhantomTextLine,
+        text::WrapMethod,
+        visual_line::{ConfigId, ResolvedWrap},
+    },
+};
+use lapce_core::buffer::rope_text::RopeText;
+
+/// Where a layout breaks a line that is not wrapped: a line break, which a hint can have, and
+/// Unicode's line and paragraph separators.
+const BREAKS: [char; 3] = ['\n', '\u{2028}', '\u{2029}'];
+
+/// The lines that were asked for in the last pass, and in the one under way.
+#[derive(Default)]
+pub struct Counts {
+    /// What the shape of all lines hangs on: the config with its fonts and tabs, and whether they
+    /// are wrapped.
+    of: Option<(ConfigId, bool)>,
+    /// The width at which floem wraps a line.
+    width: f32,
+    before: HashMap<u64, Line>,
+    now: HashMap<u64, Line>,
+}
+
+struct Line {
+    layout: Arc<TextLayoutLine>,
+    width: f32,
+    rows: usize,
+}
+
+impl Counts {
+    /// Begins to count lines wrapped at `wrap`. What the last pass did not ask for goes.
+    pub fn begin(&mut self, editor: &Editor, wrap: ResolvedWrap) {
+        self.width = match editor.es.with_untracked(|style| style.wrap_method()) {
+            WrapMethod::WrapWidth { width } => width,
+            _ => editor.viewport.get_untracked().width() as f32,
+        };
+        let of = Some((editor.config_id(), wrap != ResolvedWrap::None));
+        self.before = std::mem::take(&mut self.now);
+        if self.of != of {
+            self.of = of;
+            self.before.clear();
+        }
+    }
+
+    /// The rows of `line`, which is laid out if none like it has been.
+    pub fn rows(&mut self, editor: &Editor, line: usize) -> usize {
+        let hints = editor.phantom_text(line);
+        let is_wrapped = self.of.is_some_and(|(_, is_wrapped)| is_wrapped);
+        let text = editor.rope_text();
+        let text = text.line_content(line);
+        let own_break =
+            |text: &str| text.trim_end_matches(['\r', '\n']).contains(BREAKS);
+        let breaks = || {
+            own_break(&text)
+                || hints.text.iter().any(|hint| hint.text.contains(BREAKS))
+        };
+        if !is_wrapped && !breaks() {
+            return 1;
+        }
+        let key = key(&text, &hints);
+        if let Some(line) = self.now.get(&key) {
+            return line.rows;
+        }
+        let known = self.before.remove(&key);
+        let known = known.and_then(|known| known.at(is_wrapped, self.width));
+        let counted = known.unwrap_or_else(|| {
+            // Without telling of the layout: what is made of it here is all there is to do.
+            let layout = editor.text_layout_trigger(line, false);
+            Line {
+                rows: layout.line_count(),
+                width: self.width,
+                layout,
+            }
+        });
+        self.now.entry(key).or_insert(counted).rows
+    }
+}
+
+impl Line {
+    /// The line at `width`, unless its layout is also in use elsewhere.
+    fn at(mut self, is_wrapped: bool, width: f32) -> Option<Line> {
+        if is_wrapped && self.width != width {
+            let layout = Arc::get_mut(&mut self.layout)?;
+            layout.text.set_size(width, f32::MAX);
+            self.rows = layout.line_count();
+            self.width = width;
+        }
+        Some(self)
+    }
+}
+
+/// Lines with one key have the same shape. Two that differ and have one by chance would show a
+/// line at a wrong height until it is edited.
+fn key(text: &str, hints: &PhantomTextLine) -> u64 {
+    let mut hasher = DefaultHasher::new();
+    text.hash(&mut hasher);
+    for hint in &hints.text {
+        (hint.col, &hint.text, hint.font_size).hash(&mut hasher);
+    }
+    hasher.finish()
+}
+
+#[cfg(test)]
+mod tests {
+    use std::rc::Rc;
+
+    use floem::headless::TestRoot;
+    use floem::{
+        kurbo::Rect,
+        prelude::SignalUpdate,
+        reactive::Scope,
+        views::editor::{text::SimpleStyling, text_document::TextDocument},
+    };
+
+    use super::*;
+
+    const LINES: usize = 60;
+
+    fn editor(cx: Scope) -> Editor {
+        let line = |n: usize| match n % 4 {
+            0 => format!("{n} {}\n", "words that go on and on ".repeat(n)),
+            1 => format!("\t\t{n}\t{}\n", "of a line\t".repeat(8)),
+            2 => format!("{}{n}{}\n", " ".repea
```

**File**: `lapce-app/tests/app/diff.rs` (modified, +96/-5)
```diff
@@ -6,7 +6,10 @@ use floem::{
     kurbo::{Point, Rect, Vec2},
     reactive::{SignalGet, SignalUpdate, SignalWith},
     ui_events::keyboard::Modifiers,
-    views::editor::{view::DiffSectionKind, visual_line::RVLine},
+    views::editor::{
+        view::DiffSectionKind,
+        visual_line::{RVLine, TextLayoutProvider},
+    },
 };
 use lapce_app::{
     command::{CommandKind, InternalCommand, LapceCommand},
@@ -566,6 +569,11 @@ fn edit_lines(lapce: &mut Lapce, right: bool, out: Range<usize>, text: String) {
 }
 
 fn give_hints(lapce: &mut Lapce, right: bool, lines: Vec<usize>) {
+    let label = ": a hint as long as can be ".repeat(3);
+    give_hints_of(lapce, right, lines, label);
+}
+
+fn give_hints_of(lapce: &mut Lapce, right: bool, lines: Vec<usize>, label: String) {
     diff_editor(lapce, move |diff| {
         let doc = if right { &diff.right } else { &diff.left }.doc();
         let text = doc.buffer.get_untracked();
@@ -574,9 +582,7 @@ fn give_hints(lapce: &mut Lapce, right: bool, lines: Vec<usize>) {
             let start = text.offset_of_line(line);
             let hint = InlayHint {
                 position: text.offset_to_position(start),
-                label: InlayHintLabel::String(
-                    ": a hint as long as can be ".repeat(3),
-                ),
+                label: InlayHintLabel::String(label.clone()),
                 kind: None,
                 text_edits: None,
                 tooltip: None,
@@ -704,7 +710,9 @@ fn stays_level_over_any_change(seed: u64) {
                         Side::Left => &diff.left.editor,
                         Side::Right => &diff.right.editor,
                     };
-                    editor.text_layout(line).line_count()
+                    // Kept nowhere: floem would not lay the line out itself any more.
+                    let wrap = editor.lines().wrap();
+                    editor.new_text_layout(line, 0, wrap).line_count()
                 });
                 let hides_caret = |editor: &EditorData, side: Side| {
                     let editor = &editor.editor;
@@ -753,6 +761,11 @@ pub fn a_diff_stays_level_over_changes_and_a_far_undo() {
     stays_level_over_any_change(14_912_788_301_776_526_209);
 }
 
+/// Lines come into view above those that were there, and are laid out then.
+pub fn a_diff_stays_level_over_lines_that_come_into_view() {
+    stays_level_over_any_change(2_541_360_246_100_669_508);
+}
+
 pub fn a_diff_stays_level_over_other_changes() {
     stays_level_over_any_change(0x9e37_79b9_7f4a_7c15);
 }
@@ -1694,6 +1707,35 @@ pub fn a_caret_far_down_a_wrapped_line_comes_into_view() {
     assert!(
         y > sides.view[1].y0 - 0.5 && y + sides.line_height < sides.view[1].y1 + 0.5
     );
+    let in_view = (sides.view[1].height() / sides.line_height) as usize;
+    assert!(
+        rows.len() <= in_view + 3,
+        "{} rows of {in_view}",
+        rows.len()
+    );
+}
+
+pub fn a_letter_in_a_diff_lays_out_no_line_far_away() {
+    let [left, right] = ["was", "now"].map(long_and_short);
+    let mut lapce = open_two_files(&left, &right, 1100, 700);
+    let far_is_laid_out = |lapce: &Lapce| {
+        diff_editor(lapce, |diff| {
+            [&diff.left, &diff.right].map(|side| {
+                let editor = &side.editor;
+                let rev = side.doc().cache_rev.get_untracked();
+                let lines = editor.lines();
+                let config = editor.config_id();
+                lines.try_get_text_layout(rev, config, 128).is_some()
+            })
+        })
+    };
+    put_caret(&mut lapce, 3, 0);
+    lapce.type_text("a");
+    lapce.settle();
+    assert!(!far_is_laid_out(&lapce)[1], "after a letter");
+    resized_window_layout(&mut lapce, 1000, 700);
+    assert_eq!(far_is_laid_out(&lapce), [false; 2], "at another width");
+    assert_level(&sides(&lapce), "at another width");
 }
 
 /// Sets the offset by hand that a view can have where its text ends, since layouts are of 32 bits.
@@ -1815,3 +1857,52 @@ pub fn a_diff_goes_back_to_the_row_it_was_at_within_a_line() {
     resized_window_layout(&mut lapce, 900, 1100);
     assert_eq!(into_line(&lapce, 74, 4), 0.0);
 }
+
+/// How many rows the right side's `line` is drawn on.
+fn rows_drawn(sides: &Sides, line: usize) -> usize {
+    sides.drawn[1].iter().filter(|row| row.0 == line).count()
+}
+
+/// The layout breaks a line at these for all that it does not wrap.
+pub fn a_diff_that_does_not_wrap_has_the_rows_of_line_separators() {
+    let text = |changed: &str| {
+        let line = |n: usize| match n {
+            2 => "two\u{2028}rows\n".to_string(),
+            4 => "three\u{2029}rows\u{2028}here\n".to_string(),
+            6 => format!("{changed}\n"),
+            n => format!("line {n} {}\n", "that is long ".repeat(20)),
+        };
+        (0..9).map(line).collect::<String>()
+    };
+    let settings = "[editor]\nwrap-style = \"none\"\n";
+    let [left, right] = ["was", "now"].map(text);
+    let mut lapce = open_
```

**File**: `lapce-app/tests/app/tests.rs` (modified, +4/-0)
```diff
@@ -904,6 +904,10 @@ pub const ALL: &[Test] = &[
     Test::headless_only("a_letter_typed_into_a_wrapped_diff_leaves_its_sides_level", diff::a_letter_typed_into_a_wrapped_diff_leaves_its_sides_level),
     Test::headless_only("a_drag_over_a_bar_selects_what_the_pointer_has_passed", diff::a_drag_over_a_bar_selects_what_the_pointer_has_passed),
     Test::headless_only("a_diff_has_a_row_for_the_empty_line_at_its_end", diff::a_diff_has_a_row_for_the_empty_line_at_its_end),
+    Test::headless_only("a_diff_that_wraps_at_a_fixed_width_stands_level", diff::a_diff_that_wraps_at_a_fixed_width_stands_level),
+    Test::headless_only("a_diff_that_does_not_wrap_has_the_rows_of_line_separators", diff::a_diff_that_does_not_wrap_has_the_rows_of_line_separators),
+    Test::headless_only("a_diff_stays_level_over_lines_that_come_into_view", diff::a_diff_stays_level_over_lines_that_come_into_view),
+    Test::headless_only("a_letter_in_a_diff_lays_out_no_line_far_away", diff::a_letter_in_a_diff_lays_out_no_line_far_away),
     Test::headless_only("a_file_that_the_head_does_not_have_keeps_it_when_that_is_told_late", diff::a_file_that_the_head_does_not_have_keeps_it_when_that_is_told_late),
     Test::headless_only("an_edit_that_leaves_the_rows_as_they_are_moves_the_first_line_too", diff::an_edit_that_leaves_the_rows_as_they_are_moves_the_first_line_too),
     Test::headless_only("a_zoomed_diff_keeps_its_first_line_at_another_width", diff::a_zoomed_diff_keeps_its_first_line_at_another_width),
```

#### Recent Merged Pull Requests:
- **PR #4127** (2026-12-26): Fix a crash on an undo around a line deleted before (@dzhou121)
- **PR #4120** (2026-12-26): Search by whole letters, and to an end (@dzhou121)
- **PR #4118** (2026-12-26): Fix a crash on typing quickly into a coloured file with wide letters (@dzhou121)
- **PR #4117** (2026-12-26): Keep the first line in view over all that is not a scroll (@dzhou121)
- **PR #4116** (2026-12-26): Keep a diff's sides level after a jump to a hidden line (@dzhou121)
- **PR #4115** (2026-12-26): Keep an editor's place near its end when the window gets higher (@dzhou121)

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

## X. Never panic where tree-sitter reads the text

**RULE**:
When implementing operations in `lapce-core/src/syntax/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lapce/lapce. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a1ca8f24`: Never panic where tree-sitter reads the text. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `lapce-core/src/syntax/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                &mut |byte, _| util::bytes_from(source, byte),
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                &mut |byte, _| {
                    if byte <= source.len() {
                        source
                            .iter_chunks(byte..)
                            .next()
                            .map(|s| s.as_bytes())
                            .unwrap_or(&[])
                    } else {
                        &[]
                    }
                },
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a1ca8f24` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
