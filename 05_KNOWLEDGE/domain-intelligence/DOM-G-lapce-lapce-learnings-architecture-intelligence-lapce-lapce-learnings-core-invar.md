# Domain G — Architecture Intelligence: Architecture Intelligence: lapce-lapce-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lapce-lapce-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T12:57:33.025Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lapce-lapce-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lapce-lapce-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T12:57:33.025Z`  
> **Learning ID**: `LEARN-EVO-lapce-lapce-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lapce-lapce-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lapce-lapce-learnings.md`  
> **Source**: github ([https://github.com/lapce/lapce](https://github.com/lapce/lapce))  
> **Source Version**: `7e3cc8d0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T12:57:13.308Z  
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
> **Harvest Timestamp**: 2027-01-01T12:57:13.193Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lapce/lapce`
- **Description**: Lightning-fast and Powerful Code Editor written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 39313 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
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
    #[field_names(
        desc = "The folder that new worktrees go into, each by the name of its branch. Empty is the folder beside the repository's with \".worktrees\" after its name. An example is \"~/worktrees/{repository}\""
    )]
    pub worktrees_folder: String,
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
    use crate::process::Start as _;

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
            .start_for_output()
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
    fn the_profile_variable_ho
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
            start: None,
            end: None,
        }
    };
    ($start:expr) => {
        CommentProperties {
            start: Some($start),
            end: None,
        }
    };
    ($start:expr, $end:expr) => {
        CommentProperties {
            start: Some($start),
            end: Some($end),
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
    /// Filenames that belong to this language, with their folders where the name alone does not
    /// tell: `["Dockerfile"]` for Dockerfile, `[".ssh/config"]` for SSH's settings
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
    units: Units,
}

impl TreeSitterProperties {
    const DEFAULT: Self = Self {
        grammar: None,
        grammar_fn: None,
        query: None,
        code_glance: (DEFAULT_CODE_GLANCE_LIST, DEFAULT_CODE_GLANCE_IGNORE_LIST),
        sticky_headers: &[],
        units: Units::NONE,
    };

    /// A grammar that is called otherwise than the language, with the query folder of its name.
    const fn named(name: &'static str) -> Self {
        Self {
            grammar: Some(name),
            grammar_fn: Some(name),
            query: Some(name),
            ..Self::DEFAULT
        }
    }
}

/// The names of the nodes that are functions and types. A node that only declares one, as a
/// function of a trait without a body, is none.
#[derive(Eq, PartialEq, Hash, Clone, Copy, Debug, PartialOrd, Ord, Default)]
pub struct Units {
    pub functions: &'static [&'static str],
    pub types: &'static [&'static str],
    /// Those without a name of their own, which count only where one of `wraps` names them.
    pub unnamed_functions: &'static [&'static str],
    pub unnamed_types: &'static [&'static str],
    /// The nodes that are the function or the type in them, if there is one and no other.
    pub wraps: &'static [&'static str],
}

impl Units {
    pub const NONE: Self = Self {
        functions: &[],
        types: &[],
        unnamed_functions: &[],
        unnamed_types: &[],
        wraps: &[],
    };
}

const BASH_UNITS: Units = Units {
    functions: &["function_definition"],
    ..Units::NONE
};

const JAVASCRIPT_UNITS: Units = Units {
    functions: &[
        "function_declaration",
        "generator_function_declaration",
        "method_definition",
    ],
    types: &["class_declaration"],
    unnamed_functions: &[
        "arrow_function",
        "function",
        "function_expression",
        "generator_function",
    ],
    unnamed_types: &["class"],
    wraps: &[
        "export_statement",
        "lexical_declaration",
        "variable_declaration",
        "variable_declarator",
        "field_definition",
        "expression_statement",
        "assignment_expression",
    ],
};

const KOTLIN_UNITS: Units = Units {
    functions: &["function_declaration", "secondary_constructor"],
    types: &[
        "class_declaration",
        "object_declaration",
        "companion_object",
    ],
    ..Units::NONE
};

const TYPESCRIPT_UNITS: Units = Units {
    functions: &[
        "function_declaration",
        "generator_function_declaration",
        "method_definition",
    ],
    types: &[
        "class_declaration",
        "abstract_class_declaration",
        "interface_declaration",
        "enum_declaration",
    ],
    unnamed_functions: &[
        "arrow_function",
        "function",
        "function_expression",
        "generator_function",
    ],
    unnamed_types: &["class"],
    wraps: &[
        "export_statement",
        "ambient_declaration",
        "lexical_declaration",
        "variable_declaration",
        "variable_declarator",
        "public_field_definition",
        "expression_statement",
        "assignment_expression",
    ],
};

#[derive(Eq, PartialEq, Hash, Clone, Copy, Debug, PartialOrd, Ord, Default)]
struct CommentProperties {
    /// What a comment begins with: "#" for python, "//" for rust.
    start: Option<&'static str>,
    /// What it ends with, in a language whose comments do not end with their line: "*/" for CSS.
    end: Option<&'static str>,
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
 
```

### Core Architecture Module: `lapce-core/src/lens.rs`
```
use std::mem;

use floem_rope::{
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
        ass
```

### Core Architecture Module: `lapce-core/src/lib.rs`
```
#![allow(clippy::manual_clamp)]

pub mod directory;
pub mod encoding;
pub mod language;
pub mod lens;
pub mod meta;
pub mod panics;
pub mod process;
pub mod rope_text_pos;
pub mod style;
pub mod syntax;
pub mod units;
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

### Core Architecture Module: `lapce-core/src/panics.rs`
```
//! Panics that are no fault of Lapce's, but the way that a library tells of an error.

use std::{
    cell::Cell,
    panic::{AssertUnwindSafe, catch_unwind},
};

thread_local! {
    static IS_EXPECTED: Cell<bool> = const { Cell::new(false) };
}

/// Whether a panic of this thread is caught by [`or_error`], for a panic hook, which runs before.
pub fn is_expected() -> bool {
    IS_EXPECTED.get()
}

/// What `run` gives, or the words of its panic.
pub fn or_error<T>(run: impl FnOnce() -> T) -> Result<T, String> {
    let before = IS_EXPECTED.replace(true);
    let caught = catch_unwind(AssertUnwindSafe(run));
    IS_EXPECTED.set(before);
    caught.map_err(|words| match words.downcast::<String>() {
        Ok(words) => *words,
        Err(words) => match words.downcast::<&str>() {
            Ok(words) => words.to_string(),
            Err(_) => "It panicked".to_string(),
        },
    })
}

#[cfg(test)]
mod tests {
    use super::{is_expected, or_error};

    #[test]
    fn a_panic_is_an_error_with_its_words() {
        assert_eq!(or_error(is_expected), Ok(true));
        assert!(!is_expected());
        let file = "a.txt";
        let words = or_error(|| panic!("no {file}")).map(|(): ()| ());
        assert_eq!(words, Err("no a.txt".to_string()));
        let words = or_error(|| panic!("none")).map(|(): ()| ());
        assert_eq!(words, Err("none".to_string()));
        assert!(!is_expected());
    }
}

```

### Core Architecture Module: `lapce-core/src/process.rs`
```
//! Every process that Lapce starts is started here, but those that a library
//! starts by itself.
//!
//! macOS makes a pipe first and marks it to be closed in other programs second.
//! A program that another thread starts in between gets the pipe's end too, and
//! whoever reads the pipe to its end then waits until that program ends, which a
//! language server or a shell may not do for hours. So on macOS one process is
//! started at a time. Only the start is held, never the wait. A start can hang
//! too, where the program or its folder is on a drive that does not answer: the
//! others do not wait for it longer than [`HANGS_AFTER`].

#![allow(clippy::disallowed_methods)]

use std::{
    io::Result,
    process::{Child, Command, ExitStatus, Output, Stdio},
    time::Duration,
};

use parking_lot::{Mutex, MutexGuard};

static STARTING: Mutex<()> = Mutex::new(());

/// Most starts take a few milliseconds.
const HANGS_AFTER: Duration = Duration::from_secs(3);

/// Hold what this gives while a library starts a process by itself, and no
/// longer.
#[must_use]
pub fn starting() -> Option<MutexGuard<'static, ()>> {
    cfg!(target_os = "macos")
        .then(|| STARTING.try_lock_for(HANGS_AFTER))
        .flatten()
}

/// How a [`Command`] is started in place of its own `spawn`, `output` and
/// `status`.
pub trait Start {
    fn start(&mut self) -> Result<Child>;

    /// Waits for the end with an empty input and gives both outputs, whatever
    /// the command had been told about the three.
    fn start_for_output(&mut self) -> Result<Output>;

    fn start_for_status(&mut self) -> Result<ExitStatus>;
}

impl Start for Command {
    fn start(&mut self) -> Result<Child> {
        let _starting = starting();
        self.spawn()
    }

    fn start_for_output(&mut self) -> Result<Output> {
        self.stdin(Stdio::null())
            .stdout(Stdio::piped())
            .stderr(Stdio::piped())
            .start()?
            .wait_with_output()
    }

    fn start_for_status(&mut self) -> Result<ExitStatus> {
        self.start()?.wait()
    }
}

#[cfg(all(test, target_os = "macos"))]
mod tests {
    use std::{
        process::{Command, Stdio},
        sync::{Barrier, mpsc},
        time::{Duration, Instant},
    };

    use parking_lot::Mutex;

    use super::{Start, starting};

    /// What waits for the start that hangs then starts all at once.
    static ONE_AT_A_TIME: Mutex<()> = Mutex::new(());

    #[test]
    fn a_start_that_hangs_does_not_hold_up_the_others() {
        let _alone = ONE_AT_A_TIME.lock();
        let hangs = starting();
        let (sender, ended) = mpsc::channel();
        let other = std::thread::spawn(move || {
            let status = Command::new("/usr/bin/true").start_for_status();
            sender.send(status).unwrap();
        });
        let ended = ended.recv_timeout(Duration::from_secs(10));
        drop(hangs);
        other.join().unwrap();
        assert!(ended.is_ok_and(|status| status.unwrap().success()));
    }

    #[test]
    fn a_process_does_not_wait_for_one_started_beside_it() {
        const ROUNDS: usize = 100;
        const BESIDE: usize = 4;
        const LONG: Duration = Duration::from_secs(5);

        let _alone = ONE_AT_A_TIME.lock();
        for round in 0..ROUNDS {
            let together = Barrier::new(2 * BESIDE);
            let slowest = std::thread::scope(|scope| {
                let long: Vec<_> = (0..BESIDE)
                    .map(|_| {
                        scope.spawn(|| {
                            let mut command = Command::new("/bin/sleep");
                            command
                                .arg(LONG.as_secs().to_string())
                                .stdin(Stdio::piped())
                                .stdout(Stdio::piped())
                                .stderr(Stdio::piped());
                            together.wait();
                            command.start().unwrap()
                        })
                    })
                    .collect();
                let short: Vec<_> = (0..BESIDE)
                    .map(|_| {
                        scope.spawn(|| {
                            let mut command = Command::new("/usr/bin/true");
                            together.wait();
                            let begun = Instant::now();
                            command.start_for_output().unwrap();
                            begun.elapsed()
                        })
                    })
                    .collect();
                let slowest =
                    short.into_iter().map(|short| short.join().unwrap()).max();
                for long in long {
                    let mut long = long.join().unwrap();
                    long.kill().unwrap();
                    long.wait().unwrap();
                }
                slowest.unwrap()
            });
            assert!(
                slowest < LONG - Duration::from_secs(1),
                "round {round}: a process that ends at once was waited for \
                 {slowest:?}, as long as the one beside it ran"
            );
        }
    }
}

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4387** (2027-01-01): **Build the Linux packages for one platform at a time**
  *Symptoms*: The nightly failed in the jobs "linux" and "deb (ubuntu, jammy)" with "cannot allocate memory", and failed the same way when those were run again. Both build amd64 and arm64 side by side. The last step of each, the link with fat LTO, takes 6.6 GB at its peak for amd64, and two of them no longer fit into the runner's 16 GB.  buildkit now runs one step at a time in the jobs "linux" and "deb". The binaries are built as before. The two jobs take longer, by a rough reckoning 45 to 60 minutes or more.  The jobs for Fedora build amd64 alone, and the one of the proxy links a smaller program, so they stay as they are.  Not tried before this pull request: the option itself, which is known from buildkit's source alone, and how much memory the link for arm64 takes. The release workflow runs on this pull request, as it changes that file, and publishes nothing here. 

- **Issue #4384** (2027-01-01): **Name conversions by from, as Rust does**
  *Symptoms*: A conversion from one type to another is `From` in Rust, and Lapce had many as `Type::of(value)` or `x_of(y)`. They have the usual names now:  - One value that cannot fail: `impl From`, as `PrName::from(&pull_request)`. - What can give nothing, or is made of several things: `from_x`, as `CheckState::from_checks`, or `x_from_y` for a function. - What reads a text or an answer: `parse_x`. - What reads the disk, a program or a signal: a verb, as `WorkspaceRepository::open` and `TitleName::read`.  Methods that look something up, as `path_of(&self, ..)`, keep their names.  Nothing but names and impls is changed. 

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

### Incident Patch 1: `8a72ba44` (2027-01-01)
**Commit Message**: Build the Linux packages for one platform at a time

The jobs "linux" and "deb" build for amd64 and arm64 side by side. The
last step of each, the link with fat LTO, takes 6.6 GB, and two of them no
longer fit into the 16 GB of the runner: a nightly failed with "cannot
allocate memory". buildkit now runs one step at a time there. The binaries
are built as before, and the two jobs take longer.

**File**: `.github/workflows/release.yml` (modified, +6/-2)
```diff
@@ -117,7 +117,9 @@ jobs:
       - uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd
       - name: Build deb packages
         run: |
-          docker buildx create --driver=docker-container --use
+          # Two links of Lapce at once do not fit into the runner's memory.
+          docker buildx create --driver=docker-container --use \
+            --buildkitd-flags '--oci-max-parallelism=1'
           docker buildx bake --pull ubuntu-focal-binary
 
       - name: Gzip
@@ -176,7 +178,9 @@ jobs:
 
       - name: Build deb packages
         run: |
-          docker buildx create --driver=docker-container --use
+          # Two links of Lapce at once do not fit into the runner's memory.
+          docker buildx create --driver=docker-container --use \
+            --buildkitd-flags '--oci-max-parallelism=1'
           docker buildx bake --pull ${{ matrix.os-name }}-${{ matrix.os-version }}-package
 
       - uses: actions/upload-artifact@bbbca2ddaa5d8feaa63e36b76fdaad77386f024f
```

---

### Incident Patch 2: `7e3cc8d0` (2027-01-01)
**Commit Message**: Merge pull request #4387 from lapce/linux-packages-one-platform-at-a-time

Build the Linux packages for one platform at a time

**File**: `.github/workflows/release.yml` (modified, +6/-2)
```diff
@@ -117,7 +117,9 @@ jobs:
       - uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd
       - name: Build deb packages
         run: |
-          docker buildx create --driver=docker-container --use
+          # Two links of Lapce at once do not fit into the runner's memory.
+          docker buildx create --driver=docker-container --use \
+            --buildkitd-flags '--oci-max-parallelism=1'
           docker buildx bake --pull ubuntu-focal-binary
 
       - name: Gzip
@@ -176,7 +178,9 @@ jobs:
 
       - name: Build deb packages
         run: |
-          docker buildx create --driver=docker-container --use
+          # Two links of Lapce at once do not fit into the runner's memory.
+          docker buildx create --driver=docker-container --use \
+            --buildkitd-flags '--oci-max-parallelism=1'
           docker buildx bake --pull ${{ matrix.os-name }}-${{ matrix.os-version }}-package
 
       - uses: actions/upload-artifact@bbbca2ddaa5d8feaa63e36b76fdaad77386f024f
```

#### Recent Merged Pull Requests:
- **PR #4387** (2027-01-01): Build the Linux packages for one platform at a time (@dzhou121)
- **PR #4384** (2027-01-01): Name conversions by from, as Rust does (@dzhou121)
- **PR #4383** (2027-01-01): Let git rename a pack that Lapce reads on Windows (@dzhou121)
- **PR #4382** (2027-01-01): Say which file can't be read, and stay at the row after a search (@dzhou121)
- **PR #4381** (2026-12-31): Test five things of the search in the list of branches (@dzhou121)
- **PR #4378** (2026-12-31): Say in the list of branches what changed since one looked and what is reviewed (@dzhou121)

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

## X. Build the Linux packages for one platform at a time

**RULE**:
When implementing operations in `.github/workflows/release.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lapce/lapce. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8a72ba44`: Build the Linux packages for one platform at a time. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/release.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
          # Two links of Lapce at once do not fit into the runner's memory.
          docker buildx create --driver=docker-container --use \
            --buildkitd-flags '--oci-max-parallelism=1'
          # Two links of Lapce at once do not fit into the runner's memory.
          docker buildx create --driver=docker-container --use \
            --buildkitd-flags '--oci-max-parallelism=1'
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
          docker buildx create --driver=docker-container --use
          docker buildx create --driver=docker-container --use
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8a72ba44` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
