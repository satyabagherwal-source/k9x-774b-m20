# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: ouch-org-ouch-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ouch-org-ouch-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T23:55:19.719Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ouch-org-ouch-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ouch-org-ouch-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T23:55:19.719Z`  
> **Learning ID**: `LEARN-EVO-ouch-org-ouch-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ouch-org-ouch-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ouch-org-ouch-learnings.md`  
> **Source**: github ([https://github.com/ouch-org/ouch](https://github.com/ouch-org/ouch))  
> **Source Version**: `581a8baf`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T23:54:59.809Z  
> **Learning ID**: `learn-github-ouch-org-ouch`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ouch-org/ouch

> **Canonical Artifact**: `07_PROJECT_LEARNING/ouch-org-ouch-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ouch-org/ouch](https://github.com/ouch-org/ouch))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T23:54:59.805Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ouch-org/ouch`
- **Description**: Painless compression and decompression in the terminal
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3950 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/utils/colors.rs`
```
//! Colored output in ouch with bright colors.

#![allow(dead_code)]

use std::{
    env,
    io::{self, IsTerminal},
    ops::Not,
    sync::LazyLock,
};

pub static DISABLE_COLORED_TEXT: LazyLock<bool> = LazyLock::new(|| {
    io::stdout().is_terminal().not() || io::stderr().is_terminal().not() || env::var_os("NO_COLOR").is_some()
});

macro_rules! color {
    ($name:ident = $value:literal) => {
        #[cfg(target_family = "unix")]
        /// Inserts color onto text based on configuration
        pub static $name: LazyLock<&str> = LazyLock::new(|| if *DISABLE_COLORED_TEXT { "" } else { $value });
        #[cfg(not(target_family = "unix"))]
        pub static $name: &&str = &"";
    };
}

color!(RESET = "\u{1b}[39m");
color!(BLACK = "\u{1b}[38;5;8m");
color!(BLUE = "\u{1b}[38;5;12m");
color!(CYAN = "\u{1b}[38;5;14m");
color!(GREEN = "\u{1b}[38;5;10m");
color!(MAGENTA = "\u{1b}[38;5;13m");
color!(RED = "\u{1b}[38;5;9m");
color!(WHITE = "\u{1b}[38;5;15m");
color!(YELLOW = "\u{1b}[38;5;11m");
// Requires true color support
color!(ORANGE = "\u{1b}[38;2;255;165;0m");
color!(STYLE_BOLD = "\u{1b}[1m");
color!(STYLE_RESET = "\u{1b}[0m");
color!(ALL_RESET = "\u{1b}[0;39m");

```

### Core Architecture Module: `src/utils/file_visibility.rs`
```
use std::{
    ffi::OsStr,
    iter,
    path::{Path, PathBuf},
};

use fs_err as fs;

/// Determines which files should be read or ignored during directory walking
pub struct FileVisibilityPolicy {
    /// Enables reading .ignore files.
    ///
    /// Disabled by default.
    pub read_ignore: bool,

    /// If enabled, ignores hidden files.
    ///
    /// Disabled by default
    pub read_hidden: bool,

    /// Enables reading .gitignore files.
    ///
    /// This is enabled by default.
    pub read_git_ignore: bool,

    /// Enables reading `.git/info/exclude` files.
    pub read_git_exclude: bool,

    pub follow_symlinks: bool,
}

impl Default for FileVisibilityPolicy {
    fn default() -> Self {
        Self {
            read_ignore: false,
            read_hidden: true,
            read_git_ignore: false,
            read_git_exclude: false,
            follow_symlinks: false,
        }
    }
}

impl FileVisibilityPolicy {
    pub fn new() -> Self {
        Self::default()
    }

    #[must_use]
    /// Enables reading .ignore files.
    pub fn read_ignore(self, read_ignore: bool) -> Self {
        Self { read_ignore, ..self }
    }

    #[must_use]
    /// Enables reading .gitignore files.
    pub fn read_git_ignore(self, read_git_ignore: bool) -> Self {
        Self {
            read_git_ignore,
            ..self
        }
    }

    #[must_use]
    /// Enables reading `.git/info/exclude` files.
    pub fn read_git_exclude(self, read_git_exclude: bool) -> Self {
        Self {
            read_git_exclude,
            ..self
        }
    }

    #[must_use]
    /// Enables reading `.git/info/exclude` files.
    pub fn read_hidden(self, read_hidden: bool) -> Self {
        Self { read_hidden, ..self }
    }

    #[must_use]
    pub fn follow_symlinks(self, follow_symlinks: bool) -> Self {
        Self {
            follow_symlinks,
            ..self
        }
    }

    /// Walks through a directory using [`ignore::Walk`]
    pub fn build_walker(&self, path: impl AsRef<Path>) -> ignore::Walk {
        let mut builder = ignore::WalkBuilder::new(path);

        builder
            .git_exclude(self.read_git_exclude)
            .git_ignore(self.read_git_ignore)
            .ignore(self.read_ignore)
            .hidden(self.read_hidden)
            .follow_links(self.follow_symlinks);

        if self.read_git_ignore {
            builder.filter_entry(|p| p.path().file_name().is_some_and(|name| name != ".git"));
            builder.require_git(false);
        }

        builder.build()
    }

    // workaround for ignore::Walk failing if the first given path is a broken symlink
    // even if follow_symlinks is set to false
    //
    // used by tar and zip
    pub fn workaround_build_walker_or_broken_link_path(
        &self,
        explicit_path: &Path,
        filename: &OsStr,
    ) -> Box<dyn Iterator<Item = Result<PathBuf, ignore::Error>> + 'static> {
        let is_broken_symlink = explicit_path.is_symlink() && fs::metadata(explicit_path).is_err();

        let iter: Box<dyn Iterator<Item = Result<PathBuf, ignore::Error>>> = if is_broken_symlink {
            Box::new(iter::once(Ok(PathBuf::from(filename))))
        } else {
            Box::new(
                self.build_walker(filename)
                    .map(|result| result.map(ignore::DirEntry::into_path)),
            )
        };
        iter
    }
}

```

### Core Architecture Module: `src/utils/formatting.rs`
```
use std::{
    borrow::Cow,
    cmp,
    ffi::{OsStr, OsString},
    fmt::{self, Write as _},
    path::{Path, PathBuf},
};

use crate::INITIAL_CURRENT_DIR;

/// Converts an OsStr to utf8 with custom formatting.
///
/// This is different from [`Path::display`].
///
/// See <https://gist.github.com/marcospb19/ebce5572be26397cf08bbd0fd3b65ac1> for a comparison.
pub fn path_to_str(path: &Path) -> Cow<'_, str> {
    os_str_to_str(path.as_ref())
}

pub fn os_str_to_str(os_str: &OsStr) -> Cow<'_, str> {
    let format = || {
        let text = format!("{os_str:?}");
        Cow::Owned(text.trim_matches('"').to_string())
    };

    os_str.to_str().map_or_else(format, Cow::Borrowed)
}

/// Removes the current dir from the beginning of a path as it's redundant information,
/// useful for presentation sake.
pub fn strip_cur_dir(source_path: &Path) -> &Path {
    source_path.strip_prefix(&*INITIAL_CURRENT_DIR).unwrap_or(source_path)
}

/// Converts a slice of `AsRef<OsStr>` to comma separated String
///
/// Panics if the slice is empty.
pub fn pretty_format_list_of_paths(paths: &[impl AsRef<Path>]) -> String {
    let mut string = String::new();
    for (i, path) in paths.iter().enumerate() {
        if i != 0 {
            string += ", ";
        }
        write!(string, "{}", PathFmt(path.as_ref())).expect("Couldn't write to a string");
    }
    string
}

/// Display the directory name, but use "current directory" when necessary.
pub fn nice_directory_display(path: &Path) -> Cow<'_, str> {
    if path == Path::new(".") {
        Cow::Borrowed("current directory")
    } else {
        path_to_str(path)
    }
}

/// Strips an ascii prefix from the path (similar to `<&str>::strip_prefix`).
///
/// # Panics:
///
/// - Panics if prefix is not valid ASCII (to ensure safety).
pub fn strip_path_ascii_prefix<'a>(path: Cow<'a, Path>, ascii_prefix: &str) -> Cow<'a, Path> {
    assert!(ascii_prefix.is_ascii());
    let prefix_slice = ascii_prefix.as_bytes();
    let path_slice = path.as_os_str().as_encoded_bytes();

    if let Some(stripped) = path_slice.strip_prefix(prefix_slice) {
        // Encoding Safety:
        //   this function returns a format that is guaranteed to be a superset
        //   of UTF-8, it might be WTF-8 encoding surrogates in UTF-8-like ways,
        //   it's impossible for us to break surrogate pairs or character
        //   boundaries if we slice an ASCII prefix, ASCII characters in WTF-8
        //   and UTF-8 look exactly just like in plain ASCII encoding
        let str = unsafe { OsStr::from_encoded_bytes_unchecked(stripped) };
        Cow::from(PathBuf::from(str))
    } else {
        path
    }
}

/// Append an ASCII suffix to an OS string.
///
/// # Panics:
///
/// - Panics if suffix is not valid ASCII (to ensure safety).
pub fn append_ascii_suffix_to_os_str(os_str: &OsStr, ascii_suffix: &str) -> OsString {
    assert!(ascii_suffix.is_ascii());

    let mut bytes = os_str.as_encoded_bytes().to_vec();
    bytes.extend_from_slice(ascii_suffix.as_bytes());

    // Safety: appending ASCII bytes to a valid OsStr encoding preserves validity.
    // ASCII characters in WTF-8/UTF-8 are encoded identically to plain ASCII,
    // so appending them cannot create invalid sequences or break encoding.
    unsafe { OsStr::from_encoded_bytes_unchecked(&bytes) }.to_owned()
}

pub struct PathFmt<'a>(pub &'a Path);
pub struct NoQuotePathFmt<'a>(pub &'a Path);

/// Returns true for bytes/chars that must be stripped before hitting a terminal
/// Covers C0 controls, DEL, C1 controls (U+0080..U+009F), line/paragraph separators,
/// BiDi formatting characters (Trojan Source, CVE-2021-42574), and zero-width
/// / invisible characters used for homoglyph or hidden-content attacks
pub fn is_unsafe_display_char(ch: char) -> bool {
    match ch {
        c if c.is_control() => true,
        '\u{2028}' | '\u{2029}' => true,
        '\u{202A}'..='\u{202E}' => true,
        '\u{2066}'..='\u{2069}' => true,
        // ZWNJ and ZWJ are allowed because Persian words and emoji sequences need them
        '\u{200B}' | '\u{FEFF}' | '\u{00AD}' | '\u{180E}' | '\u{034F}' | '\u{061C}' => true,
        _ => false,
    }
}

pub fn contains_unsafe_display_char(text: &str) -> bool {
    text.chars().any(is_unsafe_display_char)
}

pub fn sanitize_for_display(text: &str) -> Cow<'_, str> {
    if !contains_unsafe_display_char(text) {
        return Cow::Borrowed(text);
    }

    let mut sanitized = String::with_capacity(text.len());
    for ch in text.chars() {
        if is_unsafe_display_char(ch) {
            sanitized.push('\u{FFFD}');
        } else {
            sanitized.push(ch);
        }
    }
    Cow::Owned(sanitized)
}

/// Same as NoQuotePathFmt, but surrounded by "".
impl<'a> fmt::Display for PathFmt<'a> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "\"{}\"", NoQuotePathFmt(self.0))
    }
}

/// Same as `path.display()` but try to strip some common noise prefixes
/// Also strips control bytes and BiDi/zero-width chars to prevent terminal injection
impl<'a> fmt::Display for NoQuotePathFmt<'a> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let path = self.0;
        debug_assert_ne!(path.as_os_str().as_encoded_bytes().len(), 0, "empty path");

        let path = strip_path_ascii_prefix(Cow::Borrowed(path), "./");
        let path = path.as_ref();

        let path = path.strip_prefix(&*INITIAL_CURRENT_DIR).unwrap_or(path);
        let path = if path.as_os_str().is_empty() {
            Path::new(".")
        } else {
            path
        };

        f.write_str(&sanitize_for_display(&path.display().to_string()))
    }
}

/// Pretty `fmt::Display` impl for printing bytes as kB, MB, GB, etc.
pub struct BytesFmt(pub u64);

impl BytesFmt {
    const UNIT_PREFIXES: [&'static str; 6] = ["", "ki", "Mi", "Gi", "Ti", "Pi"];
}

impl fmt::Display for BytesFmt {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let num = self.0 as f64;

        debug_assert!(num >= 0.0);
        if num < 1_f64 {
            return write!(f, "{num:>6.2}   B");
        }

        let delimiter = 1000_f64;
        let exponent = cmp::min((num.ln() / 6.90775).floor() as i32, 4);

        write!(
            f,
            "{:>6.2} {:>2}B",
            num / delimiter.powi(exponent),
            Self::UNIT_PREFIXES[exponent as usize],
        )
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_pretty_bytes_formatting() {
        fn format_bytes(bytes: u64) -> String {
            format!("{}", BytesFmt(bytes))
        }
        let b = 1;
        let kb = b * 1000;
        let mb = kb * 1000;
        let gb = mb * 1000;

        assert_eq!("  0.00   B", format_bytes(0)); // This is weird
        assert_eq!("  1.00   B", format_bytes(b));
        assert_eq!("999.00   B", format_bytes(b * 999));
        assert_eq!(" 12.00 MiB", format_bytes(mb * 12));
        assert_eq!("123.00 MiB", format_bytes(mb * 123));
        assert_eq!("  5.50 MiB", format_bytes(mb * 5 + kb * 500));
        assert_eq!("  7.54 GiB", format_bytes(gb * 7 + 540 * mb));
        assert_eq!("  1.20 TiB", format_bytes(gb * 1200));

        // bytes
        assert_eq!("234.00   B", format_bytes(234));
        assert_eq!("999.00   B", format_bytes(999));
        // kilobytes
        assert_eq!("  2.23 kiB", format_bytes(2234));
        assert_eq!(" 62.50 kiB", format_bytes(62500));
        assert_eq!("329.99 kiB", format_bytes(329990));
        // megabytes
        assert_eq!("  2.75 MiB", format_bytes(2750000));
        assert_eq!(" 55.00 MiB", format_bytes(55000000));
        assert_eq!("987.65 MiB", format_bytes(987654321));
        // gigabytes
        assert_eq!("  5.28 GiB", format_bytes(5280000000));
        assert_eq!(" 95.20 GiB", format_bytes(95200000000));
        assert_eq!("302.00 GiB", format_bytes(302000000000));
        assert_eq!("302.99 GiB", format_bytes(302990000000));
        // Weird approximation cases:
        assert_eq!("999.90 GiB", format_bytes(999900000000));
        assert_eq!("  1.00 TiB", format_bytes(999990000000));
    }

    #[test]
    fn strip_path_ascii_prefix_removes_prefix() {
        let p = PathBuf::from("./foo/bar");
        let stripped = strip_path_ascii_prefix(Cow::Borrowed(&p), "./");
        assert_eq!(stripped.as_ref(), Path::new("foo/bar"));
    }

    #[test]
    fn strip_path_ascii_prefix_no_match_returns_unchanged() {
        let p = PathBuf::from("foo/bar");
        let stripped = strip_path_ascii_prefix(Cow::Borrowed(&p), "./");
        assert_eq!(stripped.as_ref(), Path::new("foo/bar"));
    }

    #[test]
    fn strip_path_ascii_prefix_empty_prefix_is_noop() {
        let p = PathBuf::from("foo/bar");
        let stripped = strip_path_ascii_prefix(Cow::Borrowed(&p), "");
        assert_eq!(stripped.as_ref(), Path::new("foo/bar"));
    }

    #[test]
    fn append_ascii_suffix_appends_to_filename() {
        let result = append_ascii_suffix_to_os_str(OsStr::new("file"), ".bak");
        assert_eq!(result, OsString::from("file.bak"));
    }

    #[test]
    fn append_ascii_suffix_appends_to_empty_str() {
        let result = append_ascii_suffix_to_os_str(OsStr::new(""), "foo");
        assert_eq!(result, OsString::from("foo"));
    }

    #[test]
    fn nice_directory_display_dot_returns_phrase() {
        assert_eq!(nice_directory_display(Path::new(".")), "current directory");
    }

    #[test]
    fn nice_directory_display_other_returns_path() {
        assert_eq!(nice_directory_display(Path::new("foo/bar")), "foo/bar");
    }

    #[test]
    fn pretty_format_list_of_paths_single() {
        let paths = [PathBuf::from("a.txt")];
        assert_eq!(pretty_format_list_of_paths(&paths), "\"a.txt\"");
    }

    #[test]
    fn pretty_format_list_of_paths_multiple() {
        let paths = [PathBuf::from("a.txt"), PathBuf::from("b.txt"), PathBuf::from("c.txt")];
        assert_eq!(pretty_format_list_of_paths(&paths), "\"a.txt\", \"b.tx
```

### Core Architecture Module: `src/utils/fs.rs`
```
//! Filesystem utility functions.

use std::{
    borrow::Cow,
    cmp::Reverse,
    collections::HashMap,
    env,
    io::{self, Read, Write},
    path::{Path, PathBuf},
    time::SystemTime,
};

use fs_err::{self as fs, PathExt};
use same_file::Handle;

use super::{question::FileConflictOperation, user_wants_to_overwrite};
use crate::{
    FinalError, QuestionPolicy, Result,
    error::Error,
    extension::CompressionFormat,
    info_accessible,
    utils::{PathFmt, QuestionAction, strip_path_ascii_prefix},
};

pub fn is_path_stdin(path: &Path) -> bool {
    path.as_os_str() == "-"
}

/// Check if &Path exists, if it does then ask the user if they want to overwrite or rename it.
/// If the user want to overwrite then the file or directory will be removed and returned the same input path
/// If the user want to rename then nothing will be removed and a new path will be returned with a new name
///
/// * `Ok(None)` means the user wants to cancel the operation
/// * `Ok(Some(path))` returns a valid PathBuf without any another file or directory with the same name
/// * `Err(_)` is an error
pub fn resolve_path_conflict(
    path: &Path,
    question_policy: QuestionPolicy,
    question_action: QuestionAction,
) -> Result<Option<PathBuf>> {
    // a symlink here would send every write behind it out of the output directory
    if fs::symlink_metadata(path).is_ok_and(|md| md.file_type().is_symlink()) {
        // a link cannot be merged into, so only offer rename, overwrite or skip
        return match user_wants_to_overwrite(path, question_policy, QuestionAction::Compression)? {
            FileConflictOperation::Cancel => Ok(None),
            FileConflictOperation::Rename => Ok(Some(find_available_filename_by_renaming(path)?)),
            FileConflictOperation::Overwrite | FileConflictOperation::Merge => {
                fs::remove_file(path)?;
                Ok(Some(path.to_path_buf()))
            }
        };
    }

    if path.fs_err_try_exists()? {
        match user_wants_to_overwrite(path, question_policy, question_action)? {
            FileConflictOperation::Cancel => Ok(None),
            FileConflictOperation::Overwrite => {
                remove_file_or_dir(path)?;
                Ok(Some(path.to_path_buf()))
            }
            FileConflictOperation::Rename => Ok(Some(find_available_filename_by_renaming(path)?)),
            FileConflictOperation::Merge => Ok(Some(path.to_path_buf())),
        }
    } else {
        Ok(Some(path.to_path_buf()))
    }
}

thread_local! {
    // entries not extracted during unpacking on this thread
    static UNEXTRACTED_ENTRIES: std::cell::Cell<u64> = const { std::cell::Cell::new(0) };
}

/// clear the not-extracted counter before unpacking an input
pub fn reset_unextracted_entries() {
    UNEXTRACTED_ENTRIES.with(|count| count.set(0));
}

/// record that one entry was not extracted whether skipped or refused as unsafe
pub fn mark_entry_unextracted() {
    UNEXTRACTED_ENTRIES.with(|count| count.set(count.get() + 1));
}

/// entries not extracted since the last reset
pub fn unextracted_entries() -> u64 {
    UNEXTRACTED_ENTRIES.with(std::cell::Cell::get)
}

/// Decide where to extract a file when the path is taken. None means skip it.
pub fn resolve_extraction_conflict(path: &Path, question_policy: QuestionPolicy) -> Result<Option<PathBuf>> {
    // a directory is merged into, anything else in the way is a conflict
    match fs::symlink_metadata(path) {
        Ok(metadata) if metadata.is_dir() => return Ok(Some(path.to_path_buf())),
        Err(_) => return Ok(Some(path.to_path_buf())),
        Ok(_) => {}
    }

    // a single file offers rename, overwrite or skip
    match user_wants_to_overwrite(path, question_policy, QuestionAction::Compression)? {
        FileConflictOperation::Cancel => {
            mark_entry_unextracted();
            Ok(None)
        }
        FileConflictOperation::Rename => Ok(Some(find_available_filename_by_renaming(path)?)),
        FileConflictOperation::Overwrite | FileConflictOperation::Merge => {
            // unlink instead of writing through it, the old entry may be a link or a pipe
            fs::remove_file(path)?;
            Ok(Some(path.to_path_buf()))
        }
    }
}

pub fn remove_file_or_dir(path: &Path) -> Result<()> {
    if path.is_dir() {
        if let Ok(cwd) = env::current_dir()
            && matches!(
                (Handle::from_path(path), Handle::from_path(&cwd)),
                (Ok(a), Ok(b)) if a == b
            )
        {
            return Err(
                FinalError::with_title("Refusing to delete the current working directory")
                    .detail(format!("Path {} is the current directory", PathFmt(path)))
                    .hint("Use a different output directory with `--dir` / `-d`")
                    .into(),
            );
        }
        fs::remove_dir_all(path)?;
    } else if path.is_file() {
        fs::remove_file(path)?;
    }
    Ok(())
}

pub fn file_size(path: &Path) -> Result<u64> {
    Ok(fs::metadata(path)?.len())
}

/// Say you want to write to `archive.tar.gz` but that already exists.
///
/// So the user chooses to `rename` to avoid the conflict (keep both files).
///
/// In this scenario, this function will return `archive_1.tar.gz`, subsequent
/// calls will keep incrementing the number:
///
/// - archive_1.tar.gz
/// - archive_2.tar.gz
/// - archive_3.tar.gz
pub fn find_available_filename_by_renaming(path: &Path) -> Result<PathBuf> {
    fn create_path_with_given_index(path: &Path, i: usize) -> PathBuf {
        let parent = path.parent().unwrap_or_else(|| Path::new(""));
        let file_name = path.file_name().and_then(|s| s.to_str()).unwrap_or("");

        let new_filename = match file_name.split_once('.') {
            Some((stem, extension)) if !stem.is_empty() => format!("{stem}_{i}.{extension}"),
            _ => format!("{file_name}_{i}"),
        };

        parent.join(new_filename)
    }

    for i in 1.. {
        let renamed_path = create_path_with_given_index(path, i);
        if !renamed_path.fs_err_try_exists()? {
            return Ok(renamed_path);
        }
    }
    unreachable!()
}

/// Creates a directory at the path, if there is nothing there.
pub fn create_dir_if_non_existent(path: &Path) -> Result<()> {
    if !path.fs_err_try_exists()? {
        fs::create_dir_all(path)?;
        info_accessible!("Directory {} created", PathFmt(path));
    }
    Ok(())
}

/// Ensures the parent directory of a file path exists, creating it if necessary.
/// Lexically normalize a relative path; returns None on absolute or escape via `..`.
pub fn normalize_safe_path(path: &Path) -> Option<PathBuf> {
    let mut out = PathBuf::new();
    for comp in path.components() {
        match comp {
            std::path::Component::Normal(c) => out.push(c),
            std::path::Component::CurDir => {}
            std::path::Component::ParentDir => {
                if !out.pop() {
                    return None;
                }
            }
            std::path::Component::Prefix(_) | std::path::Component::RootDir => return None,
        }
    }
    Some(out)
}

/// Reject ZipSlip-style entry paths; returns the lexically-normalized safe form.
pub fn validate_entry_path(path: &Path) -> Result<PathBuf> {
    normalize_safe_path(path).ok_or_else(|| {
        FinalError::with_title("refusing to extract archive entry with unsafe path")
            .detail(format!("entry: {}", PathFmt(path)))
            .into()
    })
}

/// Reject symlink targets whose relative path would escape the extraction root.
pub fn validate_symlink_target(link_relpath: &Path, target: &Path) -> Result<()> {
    if target.is_absolute() {
        return Ok(());
    }
    let parent = link_relpath.parent().unwrap_or(Path::new(""));
    if normalize_safe_path(&parent.join(target)).is_none() {
        return Err(
            FinalError::with_title("refusing to create symlink escaping extraction root")
                .detail(format!("link: {}  target: {}", PathFmt(link_relpath), PathFmt(target)))
                .into(),
        );
    }
    Ok(())
}

/// Refuse to write through an on-disk symlink created by an earlier entry.
/// Walks every existing prefix between root and dest and errors if any component is a symlink.
pub fn validate_dest_inside_root(root: &Path, dest: &Path) -> Result<()> {
    let rel = dest.strip_prefix(root).map_err(|_| {
        FinalError::with_title("refusing to write outside extraction root").detail(format!("dest: {}", PathFmt(dest)))
    })?;
    let parent_count = rel.components().count().saturating_sub(1);
    let mut probe = root.to_path_buf();
    for comp in rel.components().take(parent_count) {
        probe.push(comp);
        match fs::symlink_metadata(&probe) {
            Ok(md) if md.file_type().is_symlink() => {
                return Err(
                    FinalError::with_title("refusing to traverse on-disk symlink during extraction")
                        .detail(format!("path: {}", PathFmt(&probe)))
                        .into(),
                );
            }
            _ => {}
        }
    }
    Ok(())
}

/// Return `dest` under its canonical parent and fail if that parent is outside `root`.
pub fn canonical_dest_inside_root(root: &Path, dest: &Path) -> Result<PathBuf> {
    let file_name = dest.file_name().ok_or_else(|| {
        FinalError::with_title("refusing to extract entry without a final path component")
            .detail(format!("dest: {}", PathFmt(dest)))
    })?;
    let parent = dest.parent().unwrap_or(root);
    let canon_parent = canonicalize(parent)?;
    let canon_root = canonicalize(root)?;
    if !canon_parent.starts_with(&canon_root) {
        return Err(
            FinalError::with_title("refusing to traverse on-disk symlink during extraction")
                .detail(format!("path: {}", PathFmt(&canon_parent)))
                .into(),
        );
    }
    Ok(canon_parent.join(file_name))
}

/// LZMA 
```

### Core Architecture Module: `src/utils/io.rs`
```
use std::{
    io::{self, StderrLock, StdoutLock, Write, stderr, stdout},
    sync::atomic::{AtomicBool, Ordering},
};

#[cfg(unix)]
use fs_err as fs;

use crate::utils::logger;

type StdioOutputLocks = (StdoutLock<'static>, StderrLock<'static>);

/// Set when stdin carries the archive and prompts must not read answers from it.
static STDIN_IS_INPUT: AtomicBool = AtomicBool::new(false);

pub fn set_stdin_is_input() {
    STDIN_IS_INPUT.store(true, Ordering::Relaxed);
}

pub fn is_stdin_input() -> bool {
    STDIN_IS_INPUT.load(Ordering::Relaxed)
}

pub fn lock_and_flush_output_stdio() -> io::Result<StdioOutputLocks> {
    logger::flush_messages();

    let mut stdout = stdout().lock();
    stdout.flush()?;
    let mut stderr = stderr().lock();
    stderr.flush()?;

    Ok((stdout, stderr))
}

#[cfg(unix)]
pub fn is_stdin_dev_null() -> io::Result<bool> {
    use std::os::unix::fs::MetadataExt;

    let stdin = fs::metadata("/dev/stdin")?;
    let null = fs::metadata("/dev/null")?;
    Ok(stdin.dev() == null.dev() && stdin.ino() == null.ino())
}

#[cfg(not(unix))]
pub fn is_stdin_dev_null() -> io::Result<bool> {
    Ok(false)
}

/// Workaround for `dyn Read + Seek`
pub trait ReadSeek: io::Read + io::Seek {}
impl<T> ReadSeek for T where T: io::Read + io::Seek {}

```

### Core Architecture Module: `src/utils/logger.rs`
```
use std::{
    fmt,
    sync::{Arc, Barrier, OnceLock, mpsc},
    thread,
};

pub use logger_thread::spawn_logger_thread;

use super::{
    colors::{GREEN, ORANGE, RESET},
    formatting::{contains_unsafe_display_char, sanitize_for_display},
};
use crate::accessible::is_running_in_accessible_mode;

#[macro_export]
macro_rules! info {
    ($($arg:tt)*) => {
        $crate::utils::logger::info(format!($($arg)*))
    };
}

#[macro_export]
macro_rules! info_accessible {
    ($($arg:tt)*) => {
        $crate::utils::logger::info_accessible(format!($($arg)*))
    };
}

#[macro_export]
macro_rules! warning {
    ($($arg:tt)*) => {
        $crate::utils::logger::warning(format!($($arg)*))
    };
}

/// Global value used to determine which logs to display.
static LOG_DISPLAY_LEVEL: OnceLock<MessageLevel> = OnceLock::new();

fn should_display_log(level: &MessageLevel) -> bool {
    let global_level = &LOG_DISPLAY_LEVEL.get().copied().unwrap_or(MessageLevel::Info);
    level >= global_level
}

/// Set the value of the global [`LOG_DISPLAY_LEVEL`].
pub fn set_log_display_level(quiet: bool) {
    let level = if quiet { MessageLevel::Quiet } else { MessageLevel::Info };
    if LOG_DISPLAY_LEVEL.get().is_none() {
        LOG_DISPLAY_LEVEL.set(level).unwrap();
    }
}

/// Asks logger to shutdown and waits till it flushes all pending messages.
#[track_caller]
pub fn shutdown_logger_and_wait() {
    logger_thread::send_shutdown_command_and_wait();
}

/// Asks logger to flush all messages, useful before starting STDIN interaction.
#[track_caller]
pub fn flush_messages() {
    logger_thread::send_flush_command_and_wait();
}

/// An `[INFO]` log to be displayed if we're not running accessibility mode.
///
/// Same as `.info_accessible()`, but only displayed if accessibility mode
/// is turned off, which is detected by the function
/// `is_running_in_accessible_mode`.
///
/// Read more about accessibility mode in `accessible.rs`.
#[track_caller]
pub fn info(contents: String) {
    info_with_accessibility(contents, false);
}

/// An `[INFO]` log to be displayed.
///
/// Same as `.info()`, but also displays if `is_running_in_accessible_mode`
/// returns `true`.
///
/// Read more about accessibility mode in `accessible.rs`.
#[track_caller]
pub fn info_accessible(contents: String) {
    info_with_accessibility(contents, true);
}

#[track_caller]
fn info_with_accessibility(contents: String, accessible: bool) {
    logger_thread::send_print_command(PrintMessage {
        contents,
        accessible,
        level: MessageLevel::Info,
    });
}

#[track_caller]
pub fn warning(contents: String) {
    logger_thread::send_print_command(PrintMessage {
        contents,
        // Warnings are important and unlikely to flood, so they should be displayed
        accessible: true,
        level: MessageLevel::Warning,
    });
}

#[derive(Debug)]
enum LoggerCommand {
    Print(PrintMessage),
    Flush { finished_barrier: Arc<Barrier> },
    FlushAndShutdown { finished_barrier: Arc<Barrier> },
}

/// Message object used for sending logs from worker threads to a logging thread via channels.
/// See <https://github.com/ouch-org/ouch/issues/643>
#[derive(Debug)]
struct PrintMessage {
    contents: String,
    accessible: bool,
    level: MessageLevel,
}

impl PrintMessage {
    fn should_display(&self) -> bool {
        if self.level == MessageLevel::Quiet {
            return false;
        }

        if !should_display_log(&self.level) && !is_running_in_accessible_mode() {
            return false;
        }

        if self.level == MessageLevel::Info {
            return !is_running_in_accessible_mode() || self.accessible;
        }

        true
    }
}

impl fmt::Display for PrintMessage {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        debug_assert!(
            self.should_display(),
            "Display called on message that shouldn't be displayed"
        );

        match self.level {
            MessageLevel::Info => {
                if !is_running_in_accessible_mode() {
                    write!(f, "{}[INFO]{} {}", *GREEN, *RESET, self.contents)?;
                } else if self.accessible {
                    write!(f, "{}Info:{} {}", *GREEN, *RESET, self.contents)?;
                }
            }
            MessageLevel::Warning => {
                if is_running_in_accessible_mode() {
                    write!(f, "{}Warning:{} {}", *ORANGE, *RESET, self.contents)?;
                } else {
                    write!(f, "{}[WARNING]{} {}", *ORANGE, *RESET, self.contents)?;
                }
            }
            MessageLevel::Quiet => {}
        }

        Ok(())
    }
}

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
enum MessageLevel {
    Info,
    Warning,
    Quiet,
}

mod logger_thread {
    use std::{
        io::{Write, stderr},
        sync::{Arc, Barrier, mpsc::RecvTimeoutError},
        time::Duration,
    };

    use super::*;

    type LogReceiver = mpsc::Receiver<LoggerCommand>;
    type LogSender = mpsc::Sender<LoggerCommand>;

    static SENDER: OnceLock<LogSender> = OnceLock::new();

    #[track_caller]
    fn setup_channel() -> Option<LogReceiver> {
        let mut optional = None;
        SENDER.get_or_init(|| {
            let (tx, rx) = mpsc::channel();
            optional = Some(rx);
            tx
        });
        optional
    }

    #[track_caller]
    fn get_sender() -> &'static LogSender {
        SENDER.get().expect("No sender, you need to call `setup_channel` first")
    }

    #[track_caller]
    pub(super) fn send_print_command(msg: PrintMessage) {
        if cfg!(test) {
            spawn_logger_thread();
        }
        get_sender()
            .send(LoggerCommand::Print(msg))
            .expect("Failed to send print command");
    }

    #[track_caller]
    pub(super) fn send_flush_command_and_wait() {
        let barrier = Arc::new(Barrier::new(2));

        get_sender()
            .send(LoggerCommand::Flush {
                finished_barrier: barrier.clone(),
            })
            .expect("Failed to send flush command");

        barrier.wait();
    }

    #[track_caller]
    pub(super) fn send_shutdown_command_and_wait() {
        let barrier = Arc::new(Barrier::new(2));

        get_sender()
            .send(LoggerCommand::FlushAndShutdown {
                finished_barrier: barrier.clone(),
            })
            .expect("Failed to send shutdown command");

        barrier.wait();
    }

    pub fn spawn_logger_thread() {
        if let Some(log_receiver) = setup_channel() {
            thread::spawn(move || run_logger(log_receiver));
        }
    }

    fn run_logger(log_receiver: LogReceiver) {
        const FLUSH_TIMEOUT: Duration = Duration::from_millis(200);

        let mut buffer = Vec::new();

        loop {
            let msg = match log_receiver.recv_timeout(FLUSH_TIMEOUT) {
                Ok(msg) => msg,
                Err(RecvTimeoutError::Timeout) => {
                    flush_logs_to_stderr(&mut buffer);
                    continue;
                }
                Err(RecvTimeoutError::Disconnected) => unreachable!("sender is static"),
            };

            match msg {
                LoggerCommand::Print(msg) => {
                    // Append message to buffer
                    if msg.should_display() {
                        write_message_to_buffer(&mut buffer, &msg);
                    }
                }
                LoggerCommand::Flush { finished_barrier } => {
                    flush_logs_to_stderr(&mut buffer);
                    finished_barrier.wait();
                }
                LoggerCommand::FlushAndShutdown { finished_barrier } => {
                    flush_logs_to_stderr(&mut buffer);
                    finished_barrier.wait();
                    return;
                }
            }
        }
    }

    fn write_message_to_buffer(buffer: &mut Vec<u8>, msg: &PrintMessage) {
        if !contains_unsafe_display_char(&msg.contents) {
            writeln!(buffer, "{msg}").unwrap();
        } else {
            let msg = PrintMessage {
                contents: sanitize_for_display(&msg.contents).into_owned(),
                accessible: msg.accessible,
                level: msg.level,
            };
            writeln!(buffer, "{msg}").unwrap();
        }
    }

    fn flush_logs_to_stderr(buffer: &mut Vec<u8>) {
        if !buffer.is_empty() {
            // Ignore stderr write failures (broken pipe, closed terminal) instead of panicking
            let _ = stderr().write_all(buffer);
            buffer.clear();
        }
    }
}

```

### Core Architecture Module: `src/utils/mod.rs`
```
//! Random and miscellaneous utils used in ouch.
//!
//! In here we have the logic for custom formatting, some file and directory utils, and user
//! stdin interaction helpers.

pub mod colors;
pub mod io;
pub mod logger;
pub mod threads;

pub use self::{file_visibility::*, formatting::*, fs::*, question::*, utf8::*, volumes::*};
mod file_visibility;
mod formatting;
mod fs;
mod question;
mod utf8;
mod volumes;

```

### Core Architecture Module: `src/utils/question.rs`
```
//! Utils related to asking [Y/n] questions to the user.
//!
//! Example:
//!   "Do you want to overwrite 'archive.tar.gz'? [Y/n]"

use std::{
    borrow::Cow,
    io::{self, BufRead, stdin},
    path::{Path, PathBuf},
};

use fs_err as fs;

use crate::{
    accessible::is_running_in_accessible_mode,
    error::{Error, FinalError, Result},
    utils::{
        self, colors,
        formatting::PathFmt,
        io::{is_stdin_dev_null, is_stdin_input, lock_and_flush_output_stdio},
    },
};

#[derive(Debug, PartialEq, Eq, Clone, Copy)]
/// Determines if overwrite questions should be skipped or asked to the user
pub enum QuestionPolicy {
    /// Ask the user every time
    Ask,
    /// Set by `--yes`, will say 'Y' to all overwrite questions
    AlwaysYes,
    /// Set by `--no`, will say 'N' to all overwrite questions
    AlwaysNo,
}

#[derive(Debug, PartialEq, Eq, Clone, Copy)]
/// Determines which action is being questioned
pub enum QuestionAction {
    /// question called from a compression function
    Compression,
    /// question called from a decompression function
    Decompression,
    /// question called from a listing function
    Listing,
}

#[derive(Default)]
/// Determines which action to do when there is a file conflict
pub enum FileConflictOperation {
    #[default]
    /// Cancel the operation
    Cancel,
    /// Overwrite the existing file with the new one
    Overwrite,
    /// Rename the file
    /// It'll be put "_1" at the end of the filename or "_2","_3","_4".. if already exists
    Rename,
    /// Merge conflicting folders
    Merge,
}

/// Check if QuestionPolicy flags were set, otherwise, ask user if they want to overwrite.
pub fn user_wants_to_overwrite(
    path: &Path,
    question_policy: QuestionPolicy,
    question_action: QuestionAction,
) -> Result<FileConflictOperation> {
    use FileConflictOperation as Op;

    match question_policy {
        QuestionPolicy::AlwaysYes => match question_action {
            QuestionAction::Decompression => Ok(Op::Merge),
            QuestionAction::Compression => Ok(Op::Overwrite),
            QuestionAction::Listing => unreachable!("Listing cannot create file conflicts"),
        },
        QuestionPolicy::AlwaysNo => Ok(Op::Cancel),
        QuestionPolicy::Ask => prompt_user_for_file_conflict_resolution(path, question_action),
    }
}

/// Ask the user how to resolve a file or folder conflict.
pub fn prompt_user_for_file_conflict_resolution(
    path: &Path,
    question_action: QuestionAction,
) -> Result<FileConflictOperation> {
    use FileConflictOperation as Op;

    match question_action {
        QuestionAction::Compression => ChoicePrompt::new(
            format!("Handle file conflict for {}:", PathFmt(path)),
            [
                ("rename", Op::Rename, *colors::BLUE),
                ("overwrite", Op::Overwrite, *colors::GREEN),
                ("skip", Op::Cancel, *colors::RED),
            ],
        )
        .ask(),
        QuestionAction::Decompression if path.is_dir() => ChoicePrompt::new(
            format!("Handle file conflict for {}:", PathFmt(path)),
            [
                ("rename", Op::Rename, *colors::BLUE),
                ("merge", Op::Merge, *colors::ORANGE),
                ("skip", Op::Cancel, *colors::RED),
            ],
        )
        .ask(),
        QuestionAction::Decompression => ChoicePrompt::new(
            format!("Handle file conflict for {}:", PathFmt(path)),
            [
                ("rename", Op::Rename, *colors::BLUE),
                ("merge", Op::Merge, *colors::ORANGE),
                ("overwrite", Op::Overwrite, *colors::GREEN),
                ("skip", Op::Cancel, *colors::RED),
            ],
        )
        .ask(),
        QuestionAction::Listing => unreachable!("Listing cannot create file conflicts"),
    }
}

/// Create the file if it doesn't exist and if it does then ask to overwrite it.
///
/// If the user doesn't want to overwrite then we return [`Ok(None)`]
///
/// Returns the new file name in case the user asked to rename the file to avoid
/// the conflict.
pub fn create_file_or_prompt_on_conflict(
    path: &Path,
    question_policy: QuestionPolicy,
    question_action: QuestionAction,
) -> Result<Option<(fs::File, PathBuf)>> {
    let path = path.to_owned();

    let mut options = fs::OpenOptions::new();
    options.write(true).create_new(true);
    // Only the owner can open the file until it gets its final mode
    #[cfg(unix)]
    fs_err::os::unix::fs::OpenOptionsExt::mode(&mut options, 0o600);

    match options.open(&path) {
        Ok(file) => return Ok(Some((file, path))),
        Err(e) if e.kind() != io::ErrorKind::AlreadyExists => return Err(Error::from(e)),

        Err(_file_already_exists) => {
            // Keep going, will prompt user to solve conflicts
        }
    }

    // Question policy override prompting
    let action = match question_policy {
        QuestionPolicy::AlwaysYes => FileConflictOperation::Overwrite,
        QuestionPolicy::AlwaysNo => FileConflictOperation::Cancel,
        QuestionPolicy::Ask => prompt_user_for_file_conflict_resolution(&path, question_action)?,
    };

    let path_to_create_file = match action {
        FileConflictOperation::Cancel => return Ok(None),
        FileConflictOperation::Merge => path,
        FileConflictOperation::Overwrite => {
            // Refuse an existing directory so overwrite never deletes it
            if path.is_dir() {
                return Err(FinalError::with_title(format!("Cannot compress to {}", PathFmt(&path)))
                    .detail("A directory already exists at this path.")
                    .hint("Remove it or choose a different output file name.")
                    .into());
            }
            utils::remove_file_or_dir(&path)?;
            path
        }
        FileConflictOperation::Rename => utils::find_available_filename_by_renaming(&path)?,
    };

    let file = options
        .create_new(false)
        .create(true)
        .truncate(true)
        .open(&path_to_create_file)?;
    Ok(Some((file, path_to_create_file)))
}

/// Check if QuestionPolicy flags were set, otherwise, ask the user if they want to continue.
pub fn user_wants_to_continue(
    path: &Path,
    question_policy: QuestionPolicy,
    question_action: QuestionAction,
) -> Result<bool> {
    match question_policy {
        QuestionPolicy::AlwaysYes => Ok(true),
        QuestionPolicy::AlwaysNo => Ok(false),
        QuestionPolicy::Ask => {
            let action = match question_action {
                QuestionAction::Compression => "compress",
                QuestionAction::Decompression => "decompress",
                QuestionAction::Listing => "list",
            };
            let path = format!("{}", PathFmt(path));
            let path = Some(&*path);
            let placeholder = Some("FILE");
            Confirmation::new(&format!("Do you want to {action} 'FILE'?"), placeholder).ask(path)
        }
    }
}

/// Choice dialog for end user with [option1/option2/...] question.
/// Each option is a [Choice] entity, holding a value "T" returned when that option is selected
pub struct ChoicePrompt<'a, T: Default> {
    /// The message to be displayed before the options
    /// e.g.: "Do you want to overwrite 'FILE'?"
    pub prompt: String,

    pub choices: Vec<Choice<'a, T>>,
}

/// A single choice showed as a option to user in a [ChoicePrompt]
/// It holds a label and a color to display to user and a real value to be returned
pub struct Choice<'a, T: Default> {
    label: &'a str,
    value: T,
    color: &'a str,
}

impl<'a, T: Default> ChoicePrompt<'a, T> {
    /// Creates a new Confirmation.
    pub fn new(prompt: impl Into<String>, choices: impl IntoIterator<Item = (&'a str, T, &'a str)>) -> Self {
        Self {
            prompt: prompt.into(),
            choices: choices
                .into_iter()
                .map(|(label, value, color)| Choice { label, value, color })
                .collect(),
        }
    }

    /// Creates user message and receives a input to be compared with choices "label"
    /// and returning the real value of the choice selected
    pub fn ask(mut self) -> Result<T> {
        let message = self.prompt;

        if is_stdin_input() {
            let error = FinalError::with_title("Cannot read input to resolve file conflict")
                .detail(format!("Tried to ask \"{message}\""))
                .detail("Stdin carries the archive and cannot answer the prompt.")
                .hint("Use the yes or no option to answer without a prompt.");
            return Err(error.into());
        }

        if is_stdin_dev_null()? {
            // stdin is /dev/null so the conflict prompt cannot be answered; fail instead of silently skipping
            let error = FinalError::with_title("Cannot read input to resolve file conflict")
                .detail(format!("Tried to ask: \"{message}\""))
                .detail("Stdin is connected to /dev/null, so the prompt cannot be answered.")
                .hint("If using Ouch in scripting, consider using `--yes` and `--no`.");
            return Err(error.into());
        }

        let _locks = lock_and_flush_output_stdio()?;
        let mut stdin_lock = stdin().lock();

        // Ask the same question to end while no valid answers are given
        loop {
            let choice_prompt = if is_running_in_accessible_mode() {
                self.choices
                    .iter()
                    .map(|choice| format!("{}{}{}", choice.color, choice.label, *colors::RESET))
                    .collect::<Vec<_>>()
                    .join("/")
            } else {
                let choices = self
                    .choices
                    .iter()
                    .enumerate()
                    .map(|(index, choice)| {
                        let mut chars = choice.label.chars();
                        let first = chars
                            .next()
           
```

### Core Architecture Module: `src/utils/threads.rs`
```
use std::sync::OnceLock;

static USER_DEFINED_THREAD_COUNT: OnceLock<usize> = OnceLock::new();

pub fn logical_thread_count() -> usize {
    USER_DEFINED_THREAD_COUNT.get().copied().unwrap_or(num_cpus::get())
}

pub fn physical_thread_count() -> usize {
    USER_DEFINED_THREAD_COUNT
        .get()
        .copied()
        .unwrap_or(num_cpus::get_physical())
}

pub fn set_thread_count(value: usize) {
    if USER_DEFINED_THREAD_COUNT.get().is_none() {
        USER_DEFINED_THREAD_COUNT.set(value).unwrap();
    }
}

```

### Core Architecture Module: `src/utils/utf8.rs`
```
use std::{ffi::OsStr, path::PathBuf};

/// Check, without allocating, if os_str can be converted into &str
pub fn is_invalid_utf8(os_str: impl AsRef<OsStr>) -> bool {
    os_str.as_ref().to_str().is_none()
}

/// Filter out list of paths that are not utf8 valid
pub fn get_invalid_utf8_paths(paths: &[PathBuf]) -> Vec<&PathBuf> {
    paths.iter().filter(|path| is_invalid_utf8(path)).collect()
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1105** (2026-12-23): **Conflicting switches delete non-archive file with unrecognized immediately after decompression**
  *Symptoms*: ### Version  0.8.3  ### Description  When extracting a non-archive file, the default name for the decompressed file is the original filename, sans any file extensions indicating the type of compression (e.g. `.xz`, `.gz`, etc).  When the input file doesn't have an extension, or has one not recognized as a compression format, the output filename is the same as the input filename. This results in the following prompt:  ``` $ ouch d kernel.compressed --format lz4 Handle file conflict for "kernel.compressed": [(R)ename/(m)erge/(o)verwrite/(s)kip] ```  In playing with command line switches to see if I could bypass this issue (in particular, by using `-r` to remove the original file, in hopes of avoiding the conflict), I tried:  `$ ouch d -r kernel.compressed --format lz4`  I received the same prompt.   ### Current Behavior  Next, I tried adding the `-y` flag, which I had hoped would choose the default option in the prompt, ultimately resulting in a single decompressed file, albeit with a new name.  My output is as follows: ``` $ ouch d -r -y kernel.compressed --format lz4 [INFO] File "kernel.compressed" decompressed to "kernel.compressed" [INFO] Input file size:  35.64 MiB [INFO] Output file size:  35.64 MiB [INFO] Removed input file "kernel.compressed" ```  ### Expected Behavior  I don't have a strong opinion as to if `-r` alone should have bypassed the prompt (in all fairness, the help does say "Remove the source file **after** successful decompression") or what choice `-y` shou
  **Post-Mortem & Fix Analysis**:
  > Fixed by #1049
  > fixed in main

- **Issue #1104** (2026-12-18): **LZ4 file signatures undetected**
  *Symptoms*: ### Version  0.8.3  ### Description  I'm trying to decompress a file (a linux kernel image) compressed with lz4 (but without an extension) and `ouch` is failing to detect the file format.   (If the context is helpful, linux kernels support multiple compression formats, so I can't expect to know the compression format of the input file, and I was drawn to ouch for it's ability to autodetect.)    ### Current Behavior  When I try to run `ouch` to decompress initially, I get the following output: ``` $ ouch d kernel --dir out [ERROR] Cannot decompress files - Files with missing extensions: "kernel" - Decompression formats are detected automatically from file extension and signature  hint: Supported extensions are: tar, zip, bz, bz2, bz3, gz, lz4, xz, lzma, lz, sz, zst, rar, 7z hint: Supported aliases are: tgz, tbz, tlz4, txz, tlzma, tsz, tzst, tlz, cbt, cbz, epub, cb7, cbr hint: hint: Alternatively, you can pass an extension to the '--format' flag: hint:   ouch decompress kernel --format tar.gz ```  In debugging this further, I tried renaming `kernel` to `kernel.lz4` to see what would happen. I got this: ``` $ ouch d kernel.lz4 --dir out [INFO] Failed to confirm the format of "kernel.lz4" by sniffing the contents, file might be misnamed [INFO] Directory "out" created [INFO] File "kernel.lz4" decompressed to "out/kernel" [INFO] Input file size:  16.64 MiB [INFO] Output file size:  35.64 MiB ```  So apparently the issue is `ouch` is failing to correctly sniff the contents.  To dete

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

### Incident Patch 1: `57ae89e3` (2026-12-23)
**Commit Message**: fix: skip special files instead of failing to compress (#1072)

**File**: `src/archive/sevenz.rs` (modified, +18/-11)
```diff
@@ -18,7 +18,7 @@ use crate::{
     utils::{
         BytesFmt, CreatedDirs, FileVisibilityPolicy, PathFmt, canonical_dest_inside_root, cd_into_same_dir_as,
         copy_limited_decompression_shared, is_same_file_as_output, max_decompressed_bytes, resolve_extraction_conflict,
-        validate_dest_inside_root, validate_entry_path,
+        validate_dest_inside_root, validate_entry_path, warn_skipping_special_file,
     },
     warning,
 };
@@ -229,16 +229,6 @@ where
             let entry = entry?;
             let path = entry.path();
 
-            // Avoid compressing the output file into itself
-            if let Ok(handle) = output_handle.as_ref()
-                && is_same_file_as_output(path, handle)
-            {
-                warning!("Cannot compress {} into itself, skipping", PathFmt(output_path));
-                continue;
-            }
-
-            info!("Compressing {}", PathFmt(path));
-
             // use metadata instead of symlink_metadata, 7z doesn't support symlinks
             let metadata = match path.metadata() {
                 Ok(metadata) => metadata,
@@ -249,6 +239,23 @@ where
                 Err(err) => return Err(err.into()),
             };
 
+            // 7z stores files and directories only, and opening a fifo blocks, so leave
+            // special files out before anything opens the path
+            if !metadata.is_file() && !metadata.is_dir() {
+                warn_skipping_special_file(path);
+                continue;
+            }
+
+            // Avoid compressing the output file into itself
+            if let Ok(handle) = output_handle.as_ref()
+                && is_same_file_as_output(path, handle)
+            {
+                warning!("Cannot compress {} into itself, skipping", PathFmt(output_path));
+                continue;
+            }
+
+            info!("Compressing {}", PathFmt(path));
+
             let entry_name = path.to_str().ok_or_else(|| {
                 FinalError::with_title("7z requires that all entry names are valid UTF-8")
                     .detail(format!("File {} has a non-UTF-8 name", PathFmt(path)))
```

**File**: `src/archive/tar.rs` (modified, +15/-9)
```diff
@@ -20,7 +20,7 @@ use crate::{
     utils::{
         self, BytesFmt, CreatedDirs, FileType, FileVisibilityPolicy, PathFmt, canonical_dest_inside_root, canonicalize,
         create_symlink, is_same_file_as_output, read_file_type, resolve_extraction_conflict, validate_dest_inside_root,
-        validate_entry_path, validate_symlink_target,
+        validate_entry_path, validate_symlink_target, warn_skipping_special_file,
     },
     warning,
 };
@@ -243,6 +243,20 @@ where
         for entry in iter {
             let path = entry?;
 
+            let (metadata, file_type) = {
+                if follow_symlinks {
+                    (path.metadata()?, read_file_type(canonicalize(&path)?)?)
+                } else {
+                    (path.symlink_metadata()?, read_file_type(&path)?)
+                }
+            };
+
+            // Skip special files before anything opens the path, opening a fifo blocks
+            let Some(file_type) = file_type else {
+                warn_skipping_special_file(&path);
+                continue;
+            };
+
             // Avoid compressing the output file into itself
             if let Ok(handle) = output_handle.as_ref()
                 && is_same_file_as_output(&path, handle)
@@ -253,14 +267,6 @@ where
 
             info!("Compressing {}", PathFmt(&path));
 
-            let (metadata, file_type) = {
-                if follow_symlinks {
-                    (path.metadata()?, read_file_type(canonicalize(&path)?)?)
-                } else {
-                    (path.symlink_metadata()?, read_file_type(&path)?)
-                }
-            };
-
             // Treat unix hardlinks (ignore directory, since user-created directory hard links are
             // not a thing)
             //
```

**File**: `src/archive/zip.rs` (modified, +15/-8)
```diff
@@ -24,6 +24,7 @@ use crate::{
         cd_into_same_dir_as, copy_limited_decompression_shared, create_symlink, get_invalid_utf8_paths,
         is_same_file_as_output, max_decompressed_bytes, pretty_format_list_of_paths, read_file_type,
         resolve_extraction_conflict, sanitize_archive_mode, validate_dest_inside_root, validate_symlink_target,
+        warn_skipping_special_file,
     },
     warning,
 };
@@ -240,6 +241,20 @@ where
         for entry in iter {
             let path = entry?;
 
+            let (metadata, file_type) = {
+                if follow_symlinks {
+                    (path.metadata()?, read_file_type(canonicalize(&path)?)?)
+                } else {
+                    (path.symlink_metadata()?, read_file_type(&path)?)
+                }
+            };
+
+            // Skip special files before anything opens the path, opening a fifo blocks
+            let Some(file_type) = file_type else {
+                warn_skipping_special_file(&path);
+                continue;
+            };
+
             // Avoid compressing the output file into itself
             if let Ok(handle) = output_handle.as_ref()
                 && is_same_file_as_output(&path, handle)
@@ -250,14 +265,6 @@ where
 
             info!("Compressing {}", PathFmt(&path));
 
-            let (metadata, file_type) = {
-                if follow_symlinks {
-                    (path.metadata()?, read_file_type(canonicalize(&path)?)?)
-                } else {
-                    (path.symlink_metadata()?, read_file_type(&path)?)
-                }
-            };
-
             #[cfg(unix)]
             let mode = metadata.permissions().mode();
 
```

**File**: `src/utils/fs.rs` (modified, +19/-9)
```diff
@@ -674,18 +674,28 @@ pub enum FileType {
     Symlink,
 }
 
-pub fn read_file_type(path: impl AsRef<Path>) -> Result<FileType> {
+/// Read the type of the file at `path`, without following symlinks.
+///
+/// Returns `Ok(None)` for special files (sockets, fifos, block and character devices), which
+/// archives cannot store, so callers skip them instead of failing.
+pub fn read_file_type(path: impl AsRef<Path>) -> Result<Option<FileType>> {
     use file_type_enum::FileType::*;
 
     let path = path.as_ref();
-    match file_type_enum::FileType::symlink_read_at(path)? {
-        Regular => Ok(FileType::Regular),
-        Directory => Ok(FileType::Directory),
-        Symlink => Ok(FileType::Symlink),
-        variant => Err(FinalError::with_title(format!("unsupported file type {variant}"))
-            .detail(format!("found at {}", PathFmt(path)))
-            .into()),
-    }
+    Ok(match file_type_enum::FileType::symlink_read_at(path)? {
+        Regular => Some(FileType::Regular),
+        Directory => Some(FileType::Directory),
+        Symlink => Some(FileType::Symlink),
+        _special_file => None,
+    })
+}
+
+/// Warn that a special file was left out of the archive being built.
+pub fn warn_skipping_special_file(path: &Path) {
+    crate::warning!(
+        "Skipping {}, archives cannot store special files like sockets and fifos",
+        PathFmt(path)
+    );
 }
 
 #[cfg(test)]
```

**File**: `tests/integration.rs` (modified, +52/-0)
```diff
@@ -612,6 +612,58 @@ fn broken_symlink_stored_successfully_when_format_supports_it() -> Result<()> {
     Ok(())
 }
 
+#[cfg(unix)]
+#[test]
+fn special_files_are_skipped_when_compressing() {
+    use std::{
+        ffi::CString,
+        os::unix::{ffi::OsStrExt, net::UnixListener},
+    };
+
+    for ext in MainDirectoryExtension::iter() {
+        eprintln!("ext = {ext}");
+
+        let (_tempdir, dir) = testdir().unwrap();
+        let input = dir.join("input");
+        let output = dir.join("output");
+
+        fs::create_dir_all(&input).unwrap();
+        fs::create_dir_all(&output).unwrap();
+
+        fs::write(input.join("file.txt"), "Some content").unwrap();
+
+        // No archive format can store a socket or a fifo, and opening a fifo blocks forever
+        let _socket = UnixListener::bind(input.join("socket")).unwrap();
+        let fifo = CString::new(input.join("fifo").as_os_str().as_bytes()).unwrap();
+        assert_eq!(unsafe { libc::mkfifo(fifo.as_ptr(), 0o644) }, 0);
+
+        let archive = dir.join(format!("archive.{ext}"));
+
+        crate::utils::cargo_bin()
+            .arg("compress")
+            .arg(&input)
+            .arg(&archive)
+            .assert()
+            .success();
+
+        crate::utils::cargo_bin()
+            .arg("decompress")
+            .arg(&archive)
+            .arg("-d")
+            .arg(&output)
+            .assert()
+            .success();
+
+        let mut unpacked = fs::read_dir(output.join("input"))
+            .unwrap()
+            .map(|entry| entry.unwrap().file_name().to_string_lossy().into_owned())
+            .collect::<Vec<_>>();
+        unpacked.sort();
+
+        assert_eq!(unpacked, ["file.txt"]);
+    }
+}
+
 #[cfg(unix)]
 #[test]
 fn broken_symlink_error_when_compressing_with_follow_symlinks() {
```

---

### Incident Patch 2: `ac61998f` (2026-12-23)
**Commit Message**: fix(list): do not count a leading ./ as a level for --depth (#1154)

**File**: `src/list.rs` (modified, +10/-5)
```diff
@@ -3,7 +3,7 @@
 use std::{
     fmt,
     io::{BufWriter, Write, stdout},
-    path::{Path, PathBuf},
+    path::{Component, Path, PathBuf},
 };
 
 use self::tree::Tree;
@@ -70,7 +70,7 @@ pub fn list_files(
         for file in files {
             let FileInArchive { path, file_type, size } = file?;
             if let Some(depth) = list_options.depth
-                && path.components().count() as u32 > depth
+                && depth_of(&path) > depth
             {
                 continue;
             }
@@ -81,6 +81,12 @@ pub fn list_files(
     Ok(())
 }
 
+fn depth_of(path: &Path) -> u32 {
+    path.components()
+        .filter(|component| matches!(component, Component::Normal(_)))
+        .count() as u32
+}
+
 /// Print the leading size column used by `--show-size`.
 ///
 /// Files get their size formatted like the rest of `ouch`'s output, while
@@ -211,9 +217,6 @@ mod tree {
         }
 
         /// Print the file tree using Unicode line characters
-        ///
-        /// `max_depth` limits how many levels are shown, counting the root's
-        /// children as level 1. `None` prints every level.
         pub fn print(&self, out: &mut impl Write, max_depth: Option<u32>, show_size: bool) {
             for (i, (name, subtree)) in self.children.iter().enumerate() {
                 subtree.print_(out, name, "", i == self.children.len() - 1, 1, max_depth, show_size);
@@ -254,6 +257,8 @@ mod tree {
                 false, // Always show targets in tree view, regardless of --quiet flag
             );
 
+            let depth = depth + super::depth_of(name.as_ref()) - 1;
+
             // Stop before descending past the requested depth
             if max_depth.is_some_and(|max| depth >= max) {
                 return;
```

**File**: `tests/integration.rs` (modified, +38/-0)
```diff
@@ -1256,6 +1256,44 @@ fn list_depth_limits_shown_entries() {
     }
 }
 
+#[test]
+fn list_depth_ignores_leading_current_dir() {
+    let (_tempdir, root_path) = testdir().unwrap();
+    let archive = root_path.join("dot.tar");
+    let mut builder = tar::Builder::new(fs::File::create(&archive).unwrap());
+    for (name, data) in [
+        ("./", ""),
+        ("./top.txt", "contents"),
+        ("./sub/", ""),
+        ("./sub/deep.txt", "contents"),
+    ] {
+        let mut header = tar::Header::new_gnu();
+        header.as_gnu_mut().unwrap().name[..name.len()].copy_from_slice(name.as_bytes());
+        let entry_type = if name.ends_with('/') {
+            tar::EntryType::Directory
+        } else {
+            tar::EntryType::Regular
+        };
+        header.set_entry_type(entry_type);
+        header.set_size(data.len() as u64);
+        header.set_cksum();
+        builder.append(&header, data.as_bytes()).unwrap();
+    }
+    builder.finish().unwrap();
+
+    for extra in [&[][..], &["--tree"]] {
+        let limited = crate::utils::cargo_bin()
+            .args(["list", archive.to_str().unwrap(), "--depth", "1", "--yes"])
+            .args(extra)
+            .assert()
+            .success();
+        let stdout = limited.get_output().stdout.clone();
+        assert!(stdout.find(b"top.txt").is_some(), "{extra:?}");
+        assert!(stdout.find(b"sub").is_some(), "{extra:?}");
+        assert!(stdout.find(b"deep.txt").is_none(), "{extra:?}");
+    }
+}
+
 // TODO: for supporting windows hard link easier
 // we should wait for this issue
 // https://github.com/rust-lang/rust/issues/63010
```

---

### Incident Patch 3: `d4d57573` (2026-12-23)
**Commit Message**: fix: detect zstd streams starting with a skippable frame (#1116)

Co-authored-by: valoq <[REDACTED_EMAIL]>

**File**: `src/utils/fs.rs` (modified, +28/-1)
```diff
@@ -555,7 +555,14 @@ pub fn try_infer_format(path: &Path) -> Option<CompressionFormat> {
         buf.starts_with(&[0xFF, 0x06, 0x00, 0x00, 0x73, 0x4E, 0x61, 0x50, 0x70, 0x59])
     }
     fn is_zst(buf: &[u8]) -> bool {
-        buf.starts_with(&[0x28, 0xB5, 0x2F, 0xFD])
+        // Zstd frame magic, or a skippable frame magic 0x184D2A50..=0x184D2A5F
+        // (RFC 8878 section 3.1.2) such as the one pzstd writes first.
+        // Skippable frames may appear anywhere in a stream, including first,
+        // and the decoder skips them, so a stream starting with one is
+        // usually zstd. Note this is not a guarantee: LZ4 uses the same
+        // skippable frames, so an LZ4 stream starting with one is detected
+        // as zstd here as well.
+        buf.starts_with(&[0x28, 0xB5, 0x2F, 0xFD]) || matches!(buf, [0x50..=0x5F, 0x2A, 0x4D, 0x18, ..])
     }
     fn is_rar(buf: &[u8]) -> bool {
         // ref https://www.rarlab.com/technote.htm#rarsign
@@ -715,6 +722,26 @@ mod tests {
         assert_eq!(try_infer_format(&path), Some(CompressionFormat::Gzip));
     }
 
+    #[test]
+    fn try_infer_format_recognizes_zstd_skippable_frame_magic() {
+        let dir = tempfile::tempdir().unwrap();
+        // Skippable frame magic 0x184D2A50, zero-length payload, then a
+        // standard zstd frame magic.
+        let path = dir.path().join("a");
+        std::fs::write(&path, b"\x50\x2A\x4D\x18\x00\x00\x00\x00\x28\xB5\x2F\xFDrest").unwrap();
+        assert_eq!(try_infer_format(&path), Some(CompressionFormat::Zstd));
+
+        // Top of the skippable range (0x184D2A5F) with a payload.
+        let path = dir.path().join("b");
+        std::fs::write(&path, b"\x5F\x2A\x4D\x18\x04\x00\x00\x00META\x28\xB5\x2F\xFDrest").unwrap();
+        assert_eq!(try_infer_format(&path), Some(CompressionFormat::Zstd));
+
+        // Just outside the skippable range is not zstd.
+        let path = dir.path().join("c");
+        std::fs::write(&path, b"\x60\x2A\x4D\x18\x00\x00\x00\x00\x28\xB5\x2F\xFDrest").unwrap();
+        assert_eq!(try_infer_format(&path), None);
+    }
+
     #[test]
     fn try_infer_format_recognizes_lz4_magic() {
         let dir = tempfile::tempdir().unwrap();
```

#### Recent Merged Pull Requests:
- **PR #1161** (2026-12-23): Name file in rar errors (@valoq)
- **PR #1159** (2026-12-23): add bz3 to supported extensions list (@valoq)
- **PR #1158** (closed): fix: build archive suggestion from the output file name (@Bindles)
- **PR #1156** (2026-12-22): fix: match file extensions case-insensitively (@MinhazCodes-R)
- **PR #1155** (2026-12-22): update dependencies (@valoq)
- **PR #1154** (2026-12-23): fix(list): do not count a leading ./ as a level for --depth (@basil-k-aji-dev)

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

## X. skip special files instead of failing to compress

**RULE**:
When implementing operations in `src/archive/sevenz.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ouch-org/ouch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `57ae89e3`: skip special files instead of failing to compress. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/archive/sevenz.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        validate_dest_inside_root, validate_entry_path, warn_skipping_special_file,
            // 7z stores files and directories only, and opening a fifo blocks, so leave
            // special files out before anything opens the path
            if !metadata.is_file() && !metadata.is_dir() {
                warn_skipping_special_file(path);
                continue;
            }

            // Avoid compressing the output file into itself
            if let Ok(handle) = output_handle.as_ref()
                && is_same_file_as_output(path, handle)
            {
                warning!("Cannot compress {} into itself, skipping", PathFmt(output_path));
                continue;
            }

            info!("Compressing {}", PathFmt(path));

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        validate_dest_inside_root, validate_entry_path,
            // Avoid compressing the output file into itself
            if let Ok(handle) = output_handle.as_ref()
                && is_same_file_as_output(path, handle)
            {
                warning!("Cannot compress {} into itself, skipping", PathFmt(output_path));
                continue;
            }

            info!("Compressing {}", PathFmt(path));

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `57ae89e3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
