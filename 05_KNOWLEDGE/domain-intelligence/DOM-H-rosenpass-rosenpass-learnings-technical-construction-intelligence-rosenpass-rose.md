# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: rosenpass-rosenpass-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rosenpass-rosenpass-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T18:11:33.901Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rosenpass-rosenpass-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rosenpass-rosenpass-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T18:11:33.901Z`  
> **Learning ID**: `LEARN-EVO-rosenpass-rosenpass-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rosenpass-rosenpass-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rosenpass-rosenpass-learnings.md`  
> **Source**: github ([https://github.com/rosenpass/rosenpass](https://github.com/rosenpass/rosenpass))  
> **Source Version**: `e8356f65`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T18:11:13.322Z  
> **Learning ID**: `learn-github-rosenpass-rosenpass`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): rosenpass/rosenpass

> **Canonical Artifact**: `07_PROJECT_LEARNING/rosenpass-rosenpass-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rosenpass/rosenpass](https://github.com/rosenpass/rosenpass))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-04T18:11:13.314Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rosenpass/rosenpass`
- **Description**: Rosenpass is a post-quantum-secure VPN that uses WireGuard to transport the actual data. 
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml
- **Stars / Engagement**: 1502 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `rosenpass/src/internal/util/b64.rs`
```
//! Utilities for working with Base64

use base64ct::{Base64, Decoder as B64Reader, Encoder as B64Writer};
use zeroize::Zeroize;

use std::fmt::Display;

/// Formatter that displays its input as base64.
///
/// Use through [B64Display].
pub struct B64DisplayHelper<'a, const F: usize>(&'a [u8]);

impl<const F: usize> Display for B64DisplayHelper<'_, F> {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        let mut bytes = [0u8; F];
        let string = b64_encode(self.0, &mut bytes).map_err(|_| std::fmt::Error)?;
        let result = f.write_str(string);
        bytes.zeroize();
        result
    }
}

/// Extension trait that can be used to display values as Base64
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::b64::B64Display;
///
/// let a = vec![0,1,2,3,4,5];
/// assert_eq!(
///   format!("{}", a.fmt_b64::<10>()), // Maximum size of the encoded buffer
///   "AAECAwQF",
/// );
/// ```
pub trait B64Display {
    /// Display this value as base64
    ///
    /// # Examples
    ///
    /// See [B64Display].
    fn fmt_b64<const F: usize>(&self) -> B64DisplayHelper<'_, F>;
}

impl B64Display for [u8] {
    fn fmt_b64<const F: usize>(&self) -> B64DisplayHelper<'_, F> {
        B64DisplayHelper(self)
    }
}

impl<T: AsRef<[u8]>> B64Display for T {
    fn fmt_b64<const F: usize>(&self) -> B64DisplayHelper<'_, F> {
        B64DisplayHelper(self.as_ref())
    }
}

/// Decode a base64-encoded value
///
/// # Examples
///
/// See [b64_encode].
pub fn b64_decode(input: &[u8], output: &mut [u8]) -> anyhow::Result<()> {
    let mut reader = B64Reader::<Base64>::new(input).map_err(|e| anyhow::anyhow!(e))?;
    match reader.decode(output) {
        Ok(_) => (),
        Err(base64ct::Error::InvalidLength) => (),
        Err(e) => {
            return Err(anyhow::anyhow!(e));
        }
    }
    if reader.is_finished() {
        Ok(())
    } else {
        Err(anyhow::anyhow!(
            "Input not decoded completely (buffer size too small?)"
        ))
    }
}

/// Encode a value as base64.
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::b64::{b64_encode, b64_decode};
///
/// let bytes = b"Hello World";
///
/// let mut encoder_buffer = [0u8; 64];
/// let encoded = b64_encode(bytes, &mut encoder_buffer)?;
///
/// let mut bytes_decoded = [0u8; 11];
/// b64_decode(encoded.as_bytes(), &mut bytes_decoded);
/// assert_eq!(bytes, &bytes_decoded);
///
/// Ok::<(), anyhow::Error>(())
/// ```
///
pub fn b64_encode<'o>(input: &[u8], output: &'o mut [u8]) -> anyhow::Result<&'o str> {
    let mut writer = B64Writer::<Base64>::new(output).map_err(|e| anyhow::anyhow!(e))?;
    writer.encode(input).map_err(|e| anyhow::anyhow!(e))?;
    writer.finish().map_err(|e| anyhow::anyhow!(e))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_b64_encode() {
        let input = b"Hello, World!";
        let mut output = [0u8; 20];
        let result = b64_encode(input, &mut output);
        assert!(result.is_ok());
        assert_eq!(result.unwrap(), "SGVsbG8sIFdvcmxkIQ==");
    }

    #[test]
    fn test_b64_encode_small_buffer() {
        let input = b"Hello, World!";
        let mut output = [0u8; 10]; // Small output buffer
        let result = b64_encode(input, &mut output);
        assert!(result.is_err());
        assert_eq!(result.unwrap_err().to_string(), "invalid Base64 length");
    }

    #[test]
    fn test_b64_encode_empty_buffer() {
        let input = b"";
        let mut output = [0u8; 16];
        let result = b64_encode(input, &mut output);
        assert!(result.is_ok());
        assert_eq!(result.unwrap(), "");
    }

    #[test]
    fn test_b64_decode() {
        let input = b"SGVsbG8sIFdvcmxkIQ==";
        let mut output = [0u8; 1000];
        b64_decode(input, &mut output).unwrap();
        assert_eq!(&output[..13], b"Hello, World!");
    }

    #[test]
    fn test_b64_decode_small_buffer() {
        let input = b"SGVsbG8sIFdvcmxkIQ==";
        let mut output = [0u8; 10]; // Small output buffer
        let result = b64_decode(input, &mut output);
        assert!(result.is_err());
        assert_eq!(
            result.unwrap_err().to_string(),
            "Input not decoded completely (buffer size too small?)"
        );
    }

    #[test]
    fn test_b64_decode_empty_buffer() {
        let input = b"";
        let mut output = [0u8; 16];
        let result = b64_decode(input, &mut output);
        assert!(result.is_err());
    }

    #[test]
    fn test_fmt_b64() {
        let input = b"Hello, World!";
        let result = input.fmt_b64::<20>().to_string();
        assert_eq!(result, "SGVsbG8sIFdvcmxkIQ==");
    }

    #[test]
    fn test_fmt_b64_empty_input() {
        let input = b"";
        let result = input.fmt_b64::<16>().to_string();
        assert_eq!(result, "");
    }
}

```

### Core Architecture Module: `rosenpass/src/internal/util/controlflow.rs`
```
#![allow(unused)]
//! A collection of control flow utility macros

#[macro_export]
/// A simple for loop to repeat a $body a number of times
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::repeat;
/// let mut sum = 0;
/// repeat!(10, {
///     sum += 1;
/// });
/// assert_eq!(sum, 10);
/// ```
macro_rules! repeat {
    ($times:expr, $body:expr) => {
        for _ in 0..($times) {
            $body
        }
    };
}
pub use repeat;

#[macro_export]
/// Return unless the condition $cond is true, with return value $val, if given.
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::return_unless;
/// fn test_fn() -> i32 {
///     return_unless!(true, 1);
///     0
/// }
/// assert_eq!(test_fn(), 0);
///
/// fn test_fn2() -> i32 {
///     return_unless!(false, 1);
///     0
/// }
/// assert_eq!(test_fn2(), 1);
/// ```
macro_rules! return_unless {
    ($cond:expr) => {
        if !($cond) {
            return;
        }
    };
    ($cond:expr, $val:expr) => {
        if !($cond) {
            return $val;
        }
    };
}
pub use return_unless;

#[macro_export]
/// Return if the condition $cond is true, with return value $val, if given.
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::return_if;
/// fn test_fn() -> i32 {
///     return_if!(true, 1);
///     0
/// }
/// assert_eq!(test_fn(), 1);
///
/// fn test_fn2() -> i32 {
///     return_if!(false, 1);
///     0
/// }
/// assert_eq!(test_fn2(), 0);
/// ```
macro_rules! return_if {
    ($cond:expr) => {
        if $cond {
            return;
        }
    };
    ($cond:expr, $val:expr) => {
        if $cond {
            return $val;
        }
    };
}
pub use return_if;

#[macro_export]
/// Break unless the condition is true, from the loop with label $val, if given.
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::break_if;
/// let mut sum = 0;
/// for i in 0..10 {
///     break_if!(i == 5);
///     sum += 1;
/// }
/// assert_eq!(sum, 5);
///
/// let mut sum = 0;
/// 'one: for _ in 0..10 {
///     for j in 0..20 {
///     break_if!(j == 5, 'one);
///     sum += 1;
///     }
/// }
/// assert_eq!(sum, 5);
/// ```
macro_rules! break_if {
    ($cond:expr) => {
        if $cond {
            break;
        }
    };
    ($cond:expr, $val:tt) => {
        if $cond {
            break $val;
        }
    };
}
pub use break_if;

#[macro_export]
/// Continue if the condition is true, in the loop with label $val, if given.
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::continue_if;
/// let mut sum = 0;
/// for i in 0..10 {
///     continue_if!(i == 5);
///     sum += 1;
/// }
/// assert_eq!(sum, 9);
///
/// let mut sum = 0;
/// 'one: for i in 0..10 {
///     continue_if!(i == 5, 'one);
///     sum += 1;
/// }
/// assert_eq!(sum, 9);
/// ```
macro_rules! continue_if {
    ($cond:expr) => {
        if $cond {
            continue;
        }
    };
    ($cond:expr, $val:tt) => {
        if $cond {
            continue $val;
        }
    };
}
pub use continue_if;

```

### Core Architecture Module: `rosenpass/src/internal/util/convert.rs`
```
//! Additional helpers to [std::convert]: Traits for conversions between types.

/// Variant of [std::convert::Into] with an explicitly specified type.
///
/// This facilitates method chaining.
///
/// # Examples
///
/// We can create a nicer implementation of the following function using this extension trait.
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::convert::IntoTypeExt;
///
/// fn encode_char_u32_be_1(c: char) -> [u8; 4] {
///     let i : u32 = c.into();
///     i.to_be_bytes()
/// }
///
/// fn encode_char_u32_be_2(c: char) -> [u8; 4] {
///     c.into_type::<u32>().to_be_bytes()
/// }
///
/// assert_eq!(encode_char_u32_be_1('X'), [0x00, 0x00, 0x00, 0x58]);
/// assert_eq!(encode_char_u32_be_1('X'), encode_char_u32_be_2('X'));
///
/// ```
pub trait IntoTypeExt {
    /// Variant of [std::convert::Into] with explicitly specified type.
    ///
    /// # Examples
    ///
    /// See [IntoTypeExt].
    fn into_type<T>(self) -> T
    where
        Self: Into<T>,
    {
        self.into()
    }
}

impl<T> IntoTypeExt for T {}

/// Variant of [std::convert::TryInto] with an explicitly specified type.
///
/// This facilitates method chaining.
///
/// # Examples
///
/// We can create a nicer implementation of the following function using this extension trait.
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::convert::TryIntoTypeExt;
/// use rosenpass::internal::util::result::OkExt;
///
/// fn encode_char_u16_be_1(c: char) -> Result<[u8; 2], <char as TryInto<u16>>::Error> {
///     let i : u16 = c.try_into()?;
///     Ok(i.to_be_bytes())
/// }
///
/// fn encode_char_u16_be_2(c: char) -> Result<[u8; 2], <char as TryInto<u16>>::Error> {
///     c.try_into_type::<u16>()?.to_be_bytes().ok()
/// }
///
/// assert_eq!(encode_char_u16_be_1('X'), Ok([0x00, 0x58]));
/// assert_eq!(encode_char_u16_be_1('X'), encode_char_u16_be_2('X'));
///
/// const HEART_CAT : char = '😻'; // 1F63B
/// assert!(encode_char_u16_be_1(HEART_CAT).is_err());
/// assert_eq!(encode_char_u16_be_1(HEART_CAT), encode_char_u16_be_2(HEART_CAT));
/// ```
pub trait TryIntoTypeExt {
    /// Variant of [std::convert::TryInto] with explicitly specified type.
    ///
    /// # Examples
    ///
    /// See [TryIntoTypeExt].
    fn try_into_type<T>(self) -> Result<T, <Self as TryInto<T>>::Error>
    where
        Self: TryInto<T>,
    {
        self.try_into()
    }
}

impl<T> TryIntoTypeExt for T {}

```

### Core Architecture Module: `rosenpass/src/internal/util/file.rs`
```
//! Helpers for working with files

use anyhow::ensure;
use std::fs::File;
use std::io::Read;
use std::os::unix::fs::OpenOptionsExt;
use std::{fs::OpenOptions, path::Path};

/// Level of secrecy applied for a file
pub enum Visibility {
    /// The file might contain a public key
    Public,
    /// The file might contain a secret key
    Secret,
}

/// Open a file writeably, truncating the file.
///
/// Sensible default permissions are chosen based on the value of `visibility`
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use std::io::{Write, Read};
/// use tempfile::tempdir;
/// use rosenpass::internal::util::file::{fopen_r, fopen_w, Visibility};
///
/// const CONTENTS : &[u8] = b"Hello World";
///
/// let dir = tempdir()?;
/// let path = dir.path().join("secret_key");
///
/// let mut f = fopen_w(&path, Visibility::Secret)?;
/// f.write_all(CONTENTS)?;
///
/// let mut f = fopen_r(&path)?;
/// let mut b = Vec::new();
/// f.read_to_end(&mut b)?;
/// assert_eq!(CONTENTS, &b);
///
/// Ok::<(), std::io::Error>(())
/// ```
pub fn fopen_w<P: AsRef<Path>>(path: P, visibility: Visibility) -> std::io::Result<File> {
    let mut options = OpenOptions::new();
    options.create(true).write(true).read(false).truncate(true);
    match visibility {
        Visibility::Public => options.mode(0o644),
        Visibility::Secret => options.mode(0o600),
    };
    options.open(path)
}

/// Open a file readably
///
/// # Examples
///
/// See [fopen_w].
pub fn fopen_r<P: AsRef<Path>>(path: P) -> std::io::Result<File> {
    OpenOptions::new()
        .read(true)
        .write(false)
        .create(false)
        .truncate(false)
        .open(path)
}

/// Extension trait for [std::io::Read] adding [ReadSliceToEnd::read_slice_to_end]
pub trait ReadSliceToEnd {
    /// Error type returned by functions in this trait
    type Error;

    /// Read slice asserting that the length of the data to read is at most
    /// as long as the buffer to read into
    ///
    /// Note that this *may* append data read to `buf` even if the function fails,
    /// so the caller should make no assumptions about the contents of the buffer
    /// after calling read_slice_to_end if the result is an error.
    ///
    /// # Examples
    ///
    #[cfg_attr(feature = "expose_internal_modules", doc = "```")]
    #[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
    /// use rosenpass::internal::util::file::ReadSliceToEnd;
    ///
    /// const DATA : &[u8] = b"Hello World";
    ///
    /// // It is OK if file and buffer are equally long
    /// let mut buf = vec![b' '; 11];
    /// let res = Clone::clone(&DATA).read_slice_to_end(&mut buf[..DATA.len()]);
    /// assert!(res.is_ok());  // Read is overlong
    /// assert_eq!(buf, DATA); // Finally, data was successfully read
    ///
    /// // It is OK if the buffer is longer than the file
    /// let mut buf = vec![b' '; 16];
    /// let res = Clone::clone(&DATA).read_slice_to_end(&mut buf);
    /// assert!(matches!(res, Ok(11)));
    /// assert_eq!(buf, b"Hello World     "); // Data was still read to the buffer!
    ///
    /// // It is not OK if the buffer is shorter than the file
    /// let mut buf = vec![b' '; 5];
    /// let res = Clone::clone(&DATA).read_slice_to_end(&mut buf);
    /// assert!(res.is_err());
    ///
    /// // THE BUFFER MAY STILL BE FILLED THOUGH, BUT THIS IS NOT GUARANTEED
    /// assert_eq!(buf, b"Hello"); // Data was still read to the buffer!
    ///
    /// Ok::<(), std::io::Error>(())
    /// ```
    fn read_slice_to_end(&mut self, buf: &mut [u8]) -> Result<usize, Self::Error>;
}

impl<R: Read> ReadSliceToEnd for R {
    type Error = anyhow::Error;

    fn read_slice_to_end(&mut self, buf: &mut [u8]) -> anyhow::Result<usize> {
        let mut dummy = [0u8; 8];
        let mut read = 0;
        while read < buf.len() {
            let bytes_read = self.read(&mut buf[read..])?;
            if bytes_read == 0 {
                break;
            }
            read += bytes_read;
        }
        ensure!(self.read(&mut dummy)? == 0, "File too long!");
        Ok(read)
    }
}

/// Extension trait for [`std::io::Read`] adding [ReadExactToEnd::read_exact_to_end]
pub trait ReadExactToEnd {
    /// Error type returned by functions in this trait
    type Error;

    /// Read slice asserting that the length of the data to be read
    /// and the buffer are exactly the same length.
    ///
    /// Note that this *may* append data read to `buf` even if the function fails,
    /// so the caller should make no assumptions about the contents of the buffer
    /// after calling read_exact_to_end if the result is an error.
    ///
    /// # Examples
    ///
    #[cfg_attr(feature = "expose_internal_modules", doc = "```")]
    #[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
    /// use rosenpass::internal::util::file::ReadExactToEnd;
    ///
    /// const DATA : &[u8] = b"Hello World";
    ///
    /// // It is OK if file and buffer are equally long
    /// let mut buf = vec![b' '; 11];
    /// let res = Clone::clone(&DATA).read_exact_to_end(&mut buf[..DATA.len()]);
    /// assert!(res.is_ok());  // Read is overlong
    /// assert_eq!(buf, DATA); // Finally, data was successfully read
    ///
    /// // It is not OK if the buffer is longer than the file
    /// let mut buf = vec![b' '; 16];
    /// let res = Clone::clone(&DATA).read_exact_to_end(&mut buf);
    /// assert!(res.is_err());
    ///
    /// // THE BUFFER MAY STILL BE FILLED THOUGH, BUT THIS IS NOT GUARANTEED
    /// // The read implementation for &[u8] happens not to do this
    /// assert_eq!(buf, b"                "); // Data was still read to the buffer!
    ///
    /// // It is not OK if the buffer is shorter than the file
    /// let mut buf = vec![b' '; 5];
    /// let res = Clone::clone(&DATA).read_exact_to_end(&mut buf);
    /// assert!(res.is_err());
    ///
    /// // THE BUFFER MAY STILL BE FILLED THOUGH, BUT THIS IS NOT GUARANTEED
    /// assert_eq!(buf, b"Hello"); // Data was still read to the buffer!
    ///
    /// Ok::<(), std::io::Error>(())
    /// ```
    fn read_exact_to_end(&mut self, buf: &mut [u8]) -> Result<(), Self::Error>;
}

impl<R: Read> ReadExactToEnd for R {
    type Error = anyhow::Error;

    fn read_exact_to_end(&mut self, buf: &mut [u8]) -> anyhow::Result<()> {
        let mut dummy = [0u8; 8];
        self.read_exact(buf)?;
        ensure!(self.read(&mut dummy)? == 0, "File too long!");
        Ok(())
    }
}

/// Load a value from a file
pub trait LoadValue {
    /// Error type returned
    type Error;

    /// Load a value from a file
    ///
    /// # Examples
    ///
    #[cfg_attr(feature = "expose_internal_modules", doc = "```")]
    #[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
    /// use std::path::Path;
    /// use std::io::Write;
    /// use tempfile::tempdir;
    /// use rosenpass::internal::util::file::{fopen_r, fopen_w, LoadValue, ReadExactToEnd, StoreValue, Visibility};
    ///
    /// #[derive(Debug, PartialEq, Eq)]
    /// struct MyInt(pub u32);
    ///
    /// impl StoreValue for MyInt {
    ///     type Error = std::io::Error;
    ///
    ///     fn store<P: AsRef<Path>>(&self, path: P) -> Result<(), Self::Error> {
    ///         let mut f = fopen_w(path, Visibility::Public)?;
    ///         f.write_all(&self.0.to_le_bytes())
    ///     }
    /// }
    ///
    /// impl LoadValue for MyInt {
    ///     type Error = anyhow::Error;
    ///
    ///     fn load<P: AsRef<Path>>(path: P) -> Result<Self, Self::Error>
    ///     where
    ///         Self: Sized,
    ///     {
    ///         let mut b = [0u8; 4];
    ///         fopen_r(path)?.read_exact_to_end(&mut b)?;
    ///         Ok(MyInt(u32::from_le_bytes(b)))
    ///     }
    /// }
    ///
    /// let dir = tempdir()?;
    /// let path = dir.path().join("my_int");
    ///
    /// let orig = MyInt(17);
    /// orig.store(&path)?;
    ///
    /// let copy = MyInt::load(&path)?;
    /// assert_eq!(orig, copy);
    ///
    /// Ok::<(), anyhow::Error>(())
    /// ```
    fn load<P: AsRef<Path>>(path: P) -> Result<Self, Self::Error>
    where
        Self: Sized;
}

/// Load a value from a file encoded as base64
pub trait LoadValueB64 {
    /// Error type returned
    type Error;

    /// Load a value from a file encoded as base64
    ///
    /// # Examples
    ///
    #[cfg_attr(feature = "expose_internal_modules", doc = "```")]
    #[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
    /// use std::path::Path;
    /// use tempfile::tempdir;
    /// use rosenpass::internal::util::b64::{b64_decode, b64_encode};
    /// use rosenpass::internal::util::file::{
    ///     fopen_r, fopen_w, LoadValueB64, ReadSliceToEnd, StoreValueB64, StoreValueB64Writer,
    ///     Visibility,
    /// };
    ///
    /// #[derive(Debug, PartialEq, Eq)]
    /// struct MyInt(pub u32);
    ///
    /// impl StoreValueB64Writer for MyInt {
    ///     type Error = anyhow::Error;
    ///
    ///     fn store_b64_writer<const F: usize, W: std::io::Write>(
    ///         &self,
    ///         mut writer: W,
    ///     ) -> Result<(), Self::Error> {
    ///         // Let me just point out while writing this example,
    ///         // that this API is currently, entirely shit in terms of
    ///         // how it deals with buffer lengths.
    ///         let mut buf = [0u8; F];
    ///         let b64 = b64_encode(&self.0.to_le_bytes(), &mut buf)?;
    ///         writer.write_all(b64.as_bytes())?;
    ///         Ok(())
    ///     }
    /// }
    ///
    /// impl StoreValueB64 for MyInt {
    ///     type Error = anyhow::Error;
    ///
    ///     fn store_b64<const F: usize, P: AsRef<Path>>(&self, path: P) -> Result<(), Self::Error>
    ///     where
    ///         Self: Sized,
    ///     {
    ///         // The buffer length (first generi
```

### Core Architecture Module: `rosenpass/src/internal/util/fmt/debug.rs`
```
//! Helpers for string formatting with the debug formatter; extensions for [std::fmt::Debug]

use std::any::type_name;
use std::borrow::{Borrow, BorrowMut};
use std::ops::{Deref, DerefMut};

/// Debug formatter which just prints the type name;
/// used to wrap values which do not support the Debug
/// trait themselves
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```rust")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```rust,ignore")]
/// use rosenpass::internal::util::fmt::debug::NullDebug;
///
/// // Does not implement debug
/// struct NoDebug;
///
/// #[derive(Debug)]
/// struct ShouldSupportDebug {
///     #[allow(dead_code)]
///     no_debug: NullDebug<NoDebug>,
/// }
///
/// let val = ShouldSupportDebug {
///     no_debug: NullDebug(NoDebug),
/// };
/// ```
pub struct NullDebug<T>(pub T);

impl<T> std::fmt::Debug for NullDebug<T> {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str("NullDebug<")?;
        f.write_str(type_name::<T>())?;
        f.write_str(">")?;
        Ok(())
    }
}

impl<T> From<T> for NullDebug<T> {
    fn from(value: T) -> Self {
        NullDebug(value)
    }
}

impl<T> Deref for NullDebug<T> {
    type Target = T;

    fn deref(&self) -> &Self::Target {
        self.0.borrow()
    }
}

impl<T> DerefMut for NullDebug<T> {
    fn deref_mut(&mut self) -> &mut Self::Target {
        self.0.borrow_mut()
    }
}

impl<T> Borrow<T> for NullDebug<T> {
    fn borrow(&self) -> &T {
        self.deref()
    }
}

impl<T> BorrowMut<T> for NullDebug<T> {
    fn borrow_mut(&mut self) -> &mut T {
        self.deref_mut()
    }
}

impl<T> AsRef<T> for NullDebug<T> {
    fn as_ref(&self) -> &T {
        self.deref()
    }
}

impl<T> AsMut<T> for NullDebug<T> {
    fn as_mut(&mut self) -> &mut T {
        self.deref_mut()
    }
}

```

### Core Architecture Module: `rosenpass/src/internal/util/fmt/mod.rs`
```
//! Helpers for string formatting; extensions for [std::fmt]

pub mod debug;

```

### Core Architecture Module: `rosenpass/src/internal/util/functional.rs`
```
//! Syntax sugar & helpers for a functional programming style and method chains

/// Mutate a value; mostly syntactic sugar
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use std::borrow::Borrow;
/// use rosenpass::internal::util::functional::{mutating, MutatingExt, sideeffect, SideffectExt, ApplyExt};
/// use rosenpass::internal::util::mem::DiscardResultExt;
///
/// // Say you have a function that takes a mutable reference
/// fn replace<T: Copy + Eq>(slice: &mut [T], targ: T, by: T) {
///     for val in slice.iter_mut() {
///         if *val == targ {
///             *val = by;
///         }
///     }
/// }
///
/// // Or you have some action that you want to perform as a side effect
/// fn count<T: Copy + Eq>(accumulator: &mut usize, slice: &[T], targ: T) {
///     *accumulator += slice.iter()
///         .filter(|e| *e == &targ)
///         .count();
/// }
///
/// // Lets say, you also have a function that actually modifies the value
/// fn rot2<const N : usize>(slice: [u8; N]) -> [u8; N] {
///    let it = slice.iter()
///        .cycle()
///        .skip(2)
///        .take(N);
///
///    let mut ret = [0u8; N];
///    for (no, elm) in it.enumerate() {
///        ret[no] = *elm;
///    }
///
///    ret
/// }
///
/// // Then these function are kind of clunky to use in an expression;
/// // it can be done, but the resulting code is a bit verbose
/// let mut accu = 0;
/// assert_eq!(b"llo_WorldHe", &{
///     let mut buf = b"Hello World".to_owned();
///     count(&mut accu, &buf, b'l');
///     replace(&mut buf, b' ', b'_');
///     rot2(buf)
/// });
/// assert_eq!(accu, 3);
///
/// // Instead you could use mutating for a slightly prettier syntax,
/// // but this makes only sense if you want to apply a single action
/// assert_eq!(b"Hello_World",
///     &mutating(b"Hello World".to_owned(), |buf|
///         replace(buf, b' ', b'_')));
///
/// // The same is the case for sideeffect()
/// assert_eq!(b"Hello World",
///     &sideeffect(b"Hello World".to_owned(), |buf|
///         count(&mut accu, buf, b'l')));
/// assert_eq!(accu, 6);
///
/// // Calling rot2 on its own is straightforward of course
/// assert_eq!(b"llo WorldHe", &rot2(b"Hello World".to_owned()));
///
/// // These operations can be conveniently used in a method chain
/// // by using the extension traits.
/// //
/// // This is also quite handy if you just need to
/// // modify a value in a long method chain.
/// //
/// // Here apply() also comes in quite handy, because we can use it
/// // to modify the value itself (turning it into a reference).
/// assert_eq!(b"llo_WorldHe",
///     b"Hello World"
///         .to_owned()
///         .sideeffect(|buf| count(&mut accu, buf, b'l'))
///         .mutating(|buf| replace(buf, b' ', b'_'))
///         .apply(rot2)
///         .borrow() as &[u8]);
/// assert_eq!(accu, 9);
///
/// // There is also the mutating_mut variant, which can operate on any mutable reference;
/// // this is mainly useful in a method chain if you are dealing with a mutable reference.
/// //
/// // This example is quite artificial though.
/// assert_eq!(b"llo_WorldHe",
///     b"hello world"
///         .to_owned()
///         .mutating(|buf|
///             // Can not use sideeffect_ref at the start, because it drops the mut reference
///             // status
///             buf.sideeffect_mut(|buf| count(&mut accu, buf, b'l'))
///                .mutating_mut(|buf| replace(buf, b' ', b'_'))
///                .mutating_mut(|buf| replace(buf, b'h', b'H'))
///                .mutating_mut(|buf| replace(buf, b'w', b'W'))
///                // Using rot2 is more complex now
///                .mutating_mut(|buf| {
///                  *buf = rot2(*buf);
///                })
///                // Can use sideeffect_ref at the end, because we no longer need
///                // the &mut reference
///                .sideeffect_ref(|buf| count(&mut accu, *buf, b'l'))
///                // And we can use apply to fix the return value – if we really want to go
///                // crazy and avoid using a {} block
///                .apply(|_| ())
///                // [super::mem::DiscardResult::discard_result] does the same job and it is more explicit.
///                .discard_result())
///         .borrow() as &[u8]);
/// assert_eq!(accu, 15);
/// ```
pub fn mutating<T, F>(mut v: T, mut f: F) -> T
where
    F: FnMut(&mut T),
{
    f(&mut v);
    v
}

/// Mutating values on the fly in a method chain
pub trait MutatingExt {
    /// Mutating values on the fly in a method chain (owning)
    ///
    /// # Examples
    ///
    /// See [mutating].
    fn mutating<F>(self, f: F) -> Self
    where
        F: FnMut(&mut Self);

    /// Mutating values on the fly in a method chain (non-owning)
    ///
    /// # Examples
    ///
    /// See [mutating].
    fn mutating_mut<F>(&mut self, f: F) -> &mut Self
    where
        F: FnMut(&mut Self);
}

impl<T> MutatingExt for T {
    fn mutating<F>(self, f: F) -> Self
    where
        F: FnMut(&mut Self),
    {
        mutating(self, f)
    }

    fn mutating_mut<F>(&mut self, mut f: F) -> &mut Self
    where
        F: FnMut(&mut Self),
    {
        f(self);
        self
    }
}

/// Apply a sideeffect using some value in an expression
///
/// # Examples
///
/// See [mutating].
pub fn sideeffect<T, F>(v: T, mut f: F) -> T
where
    F: FnMut(&T),
{
    f(&v);
    v
}

/// Apply sideeffect on the fly in a method chain
pub trait SideffectExt {
    /// Apply sideeffect on the fly in a method chain (owning)
    ///
    /// # Examples
    ///
    /// See [mutating].
    fn sideeffect<F>(self, f: F) -> Self
    where
        F: FnMut(&Self);
    /// Apply sideeffect on the fly in a method chain (immutable ref)
    ///
    /// # Examples
    ///
    /// See [mutating].
    fn sideeffect_ref<F>(&self, f: F) -> &Self
    where
        F: FnMut(&Self);
    /// Apply sideeffect on the fly in a method chain (mutable ref)
    ///
    /// # Examples
    ///
    /// See [mutating].
    fn sideeffect_mut<F>(&mut self, f: F) -> &mut Self
    where
        F: FnMut(&Self);
}

impl<T> SideffectExt for T {
    fn sideeffect<F>(self, f: F) -> Self
    where
        F: FnMut(&Self),
    {
        sideeffect(self, f)
    }

    fn sideeffect_ref<F>(&self, mut f: F) -> &Self
    where
        F: FnMut(&Self),
    {
        f(self);
        self
    }

    fn sideeffect_mut<F>(&mut self, mut f: F) -> &mut Self
    where
        F: FnMut(&Self),
    {
        f(self);
        self
    }
}

/// Just run the function
///
/// This is occasionally useful; in particular, you can
/// use it to control the meaning of the question mark operator.
///
/// # Examples
///
#[cfg_attr(feature = "expose_internal_modules", doc = "```")]
#[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
/// use rosenpass::internal::util::functional::run;
///
/// fn add_and_mul(a: Option<u32>, b: Option<u32>, c: anyhow::Result<u32>, d: anyhow::Result<u32>) -> u32 {
///     run(|| -> anyhow::Result<u32> {
///         let ab = run(|| Some(a? * b?)).unwrap_or(0);
///         Ok(ab + c? + d?)
///     }).unwrap()
/// }
///
/// assert_eq!(98, add_and_mul(Some(10), Some(9), Ok(3), Ok(5)));
/// assert_eq!(8, add_and_mul(None, Some(15), Ok(3), Ok(5)));
/// ```
pub fn run<R, F: FnOnce() -> R>(f: F) -> R {
    f()
}

/// Apply a function to a value in a method chain
pub trait ApplyExt: Sized {
    /// Apply a function to a value in a method chain
    ///
    /// # Examples
    ///
    /// See [mutating].
    fn apply<R, F>(self, f: F) -> R
    where
        F: FnOnce(Self) -> R;
}

impl<T: Sized> ApplyExt for T {
    fn apply<R, F>(self, f: F) -> R
    where
        F: FnOnce(Self) -> R,
    {
        f(self)
    }
}

```

### Core Architecture Module: `rosenpass/src/internal/util/int/mod.rs`
```
//! Helpers for working with integer types

pub mod modular;
pub mod u64uint;

```

### Core Architecture Module: `rosenpass/src/internal/util/int/modular.rs`
```
//! Numeric types for modular arithmetic

use num_traits::{
    CheckedMul, Euclid, Num, Unsigned, WrappingNeg, Zero, ops::overflowing::OverflowingAdd,
};

/// Summary-trait for numeric types that can serve as the basis for Modulus
pub trait ModuleBase: Num + Ord + Copy + Unsigned + OverflowingAdd + Zero {}
impl<T> ModuleBase for T where T: Num + Ord + Copy + Unsigned + OverflowingAdd + Zero {}

/// Represents a modulus; i.e. the range of values some number type is allowed to use.
///
/// This is based on some inner representation.
///
/// This is not just a value of the underlying representation, because it also supports the modulus
/// [Self::new_full_range()], which indicates that the full range of the underlying type is to be
/// supported.
///
/// Note that zero is not a valid modulus
#[derive(Debug, Copy, Clone, PartialEq, Eq)]
pub struct Modulus<T: ModuleBase> {
    /// Inner representation of the type
    modulus: T,
}

impl<T: ModuleBase> Modulus<T> {
    /// Create a new [Self] without any checks
    fn raw_new(modulus: T) -> Self {
        Self { modulus }
    }

    /// Create a new [Self] that indicates that the full range of the underlying type is to be used
    pub fn new_full_range() -> Self {
        Self::raw_new(T::zero())
    }

    /// Try to create a new [Self]. Will return None only if `modulus == 0`
    pub fn try_new(modulus: T) -> Option<Self> {
        match modulus == T::zero() {
            true => None,
            false => Some(Self::raw_new(modulus)),
        }
    }

    /// Like [Self::try_new] but will panic if `modulus == 0`
    ///
    /// # Panic
    ///
    /// Will panic if `modulus == 0`
    pub fn new_or_panic(modulus: T) -> Self {
        match Self::try_new(modulus) {
            None => panic!("Can not create Modulus with modulus zero!"),
            Some(me) => me,
        }
    }

    /// Check if this [Self] represents the full range of the underlying type
    pub fn is_full_range(&self) -> bool {
        self.modulus == T::zero()
    }

    /// Get the raw modulus. I.e. the value of the underlying type that can be given to
    /// a modulo operation to implement modular arithmetic.
    ///
    /// Will return None if [Self::is_full_range].
    pub fn modulus(&self) -> Option<T> {
        match self.is_full_range() {
            true => None,
            false => Some(self.modulus),
        }
    }

    /// Check if the given value is contained in the range represented by this [Self]
    pub fn contains(&self, v: T) -> bool {
        match self.is_full_range() {
            true => true,
            false => v < self.modulus,
        }
    }
    /// Double the modulus.
    ///
    /// Correctly handles the case that `v.double().is_full_range()`.
    ///
    /// # Examples
    ///
    #[cfg_attr(feature = "expose_internal_modules", doc = "```rust")]
    #[cfg_attr(not(feature = "expose_internal_modules"), doc = "```ignore")]
    /// use rosenpass::internal::util::int::modular::Modulus;
    ///
    /// fn m(v: u8) -> Modulus<u8> {
    ///   Modulus::new_or_panic(v)
    /// }
    ///
    /// assert_eq!(m(100).double(), Some(m(200)));
    /// assert_eq!(m(128).double(), Some(Modulus::new_full_range()));
    /// assert_eq!(m(129).double(), None);
    /// ```
    pub fn double(&self) -> Option<Self> {
        let s = self.modulus()?;
        match s.overflowing_add(&s) {
            (d, true) if d > T::zero() => None,
            (d, _) => Some(Self::raw_new(d)),
        }
    }

    /// Create a new [ModularArithmetic] by taking the value modulo the modulus
    pub fn new_number<U: Into<T>>(self, value: U) -> ModularArithmetic<T>
    where
        T: ModularArithmeticBase,
    {
        ModularArithmetic::modular_new(value.into(), self)
    }

    /// Apply [Self::new_number] to each of the parameters, return whatever result the closure
    /// produces
    pub fn with_converted<U, const N: usize, R, F>(&self, params: [U; N], f: F) -> R
    where
        Self: Copy,
        T: std::fmt::Debug + ModularArithmeticBase,
        U: Into<T>,
        F: FnOnce([ModularArithmetic<T>; N]) -> R,
    {
        let params = params.map(|v| self.new_number(v));
        f(params)
    }

    /// Apply [Self::new_number] to each of the parameters, converting the result to the underlying
    /// representation
    pub fn formula<U, const N: usize, F>(&self, params: [U; N], f: F) -> T
    where
        Self: Copy,
        T: std::fmt::Debug + ModularArithmeticBase,
        U: Into<T>,
        F: FnOnce([ModularArithmetic<T>; N]) -> ModularArithmetic<T>,
    {
        self.with_converted(params, f).value()
    }
}

/// Summary trait for types that can serve as the basis for [ModularArithmetic]
pub trait ModularArithmeticBase:
    ModuleBase
    + std::fmt::Debug
    + Num
    + PartialOrd
    + Ord
    + Copy
    + Unsigned
    + CheckedMul
    + Euclid
    + WrappingNeg
{
}
impl<T> ModularArithmeticBase for T where
    T: ModuleBase
        + std::fmt::Debug
        + Num
        + PartialOrd
        + Ord
        + Copy
        + Unsigned
        + CheckedMul
        + Euclid
        + WrappingNeg
{
}

/// Modular arithmetic with an arbitrary modulus
#[derive(Debug, Copy, Clone)]
pub struct ModularArithmetic<T: ModularArithmeticBase> {
    /// The modulus
    modulus: Modulus<T>,
    /// The value inside the modulus
    ///
    /// Note that `self.modulus.contains(self.value)` must always hold.
    value: T,
}

impl<T: ModularArithmeticBase> ModularArithmetic<T> {
    /// Construct a new [Self].
    ///
    /// Will return `None` unless `module.`[contains](Modulus::contains)`(value)`.
    pub fn try_new(value: T, module: Modulus<T>) -> Option<Self> {
        module.contains(value).then_some(Self {
            value,
            modulus: module,
        })
    }

    /// Construct a new [Self].
    ///
    /// # Panic
    ///
    /// Will panic unless `module.`[contains](Modulus::contains)`(value)`.
    pub fn modular_new(value: T, module: Modulus<T>) -> Self {
        let value = match module.modulus() {
            Some(m) => value.rem_euclid(&m),
            None => value,
        };

        Self {
            modulus: module,
            value,
        }
    }

    /// Return the modulus
    pub fn modulus(&self) -> &Modulus<T> {
        &self.modulus
    }

    /// The inner value
    pub fn value(&self) -> T {
        self.value
    }
}

impl<T: ModularArithmeticBase> PartialEq for ModularArithmetic<T> {
    fn eq(&self, other: &Self) -> bool {
        self.value == other.value
    }
}

impl<T: ModularArithmeticBase> Eq for ModularArithmetic<T> {}

impl<T: ModularArithmeticBase> PartialOrd for ModularArithmetic<T> {
    fn partial_cmp(&self, other: &Self) -> Option<std::cmp::Ordering> {
        Some(self.cmp(other))
    }
}

impl<T: ModularArithmeticBase> Ord for ModularArithmetic<T> {
    fn cmp(&self, other: &Self) -> std::cmp::Ordering {
        self.value.cmp(&other.value)
    }
}

impl<T: ModularArithmeticBase> std::ops::Neg for ModularArithmetic<T> {
    type Output = Self;

    fn neg(self) -> Self::Output {
        let ret = match self.modulus().modulus() {
            None => self.value().wrapping_neg(),
            // `modulus - 0` would be the modulus itself, which is not contained
            // in the modulus; the canonical representative of -0 is 0
            Some(modulus) => match self.value().is_zero() {
                true => T::zero(),
                false => modulus - self.value(),
            },
        };

        Self {
            value: ret,
            modulus: self.modulus,
        }
    }
}

impl<T: ModularArithmeticBase> std::ops::Sub for ModularArithmetic<T> {
    type Output = Self;

    fn sub(self, rhs: Self) -> Self::Output {
        assert_eq!(self.modulus(), rhs.modulus());

        if self < rhs {
            return -(rhs - self);
        }

        Self {
            value: self.value() - rhs.value(),
            modulus: self.modulus,
        }
    }
}

impl<T: ModularArithmeticBase> std::ops::Add for ModularArithmetic<T> {
    type Output = Self;

    fn add(self, rhs: Self) -> Self::Output {
        self - (-rhs)
    }
}

```

### Core Architecture Module: `rosenpass/src/internal/util/int/u64uint/constants.rs`
```
//! Constants for u64 <-> usize conversion

/// Largest numeric value that can be safely represented both as
/// a u64 and a usize
pub const MAX_USIZE_IN_U64: usize = match u64::BITS >= usize::BITS {
    true => usize::MAX,
    false => u64::MAX as usize,
};

/// Largest numeric value that can be safely represented both as
/// a u64 and a usize
pub const MAX_U64_IN_USIZE: u64 = MAX_USIZE_IN_U64 as u64;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1139** (2026-10-19): **bug in whitepaper publishing: whitepaper is published on every branch, not just on main/stable**
  *Symptoms*: - [x] decide on which branches the whitepaper should actually be published (maybe `main`/stable or GH-protected branches)?   - publish on branch `v0.2.x`   - publish a "nightly" version on branch `main` - [x] fix CI to only publish the whitepaper on these branches - https://github.com/rosenpass/rosenpass-website/issues/304

- **Issue #1127** (2026-10-07): **apply aacfc9871e0007a72a12cc6ed466d610584e9135 to all CI jobs (fix MacOS resource reporting)**
  *Symptoms*: 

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

### Incident Patch 1: `76742811` (2026-11-05)
**Commit Message**: fix(api/mio): close API connections at end of stream

A zero-byte read for a nonempty buffer is end-of-stream, but recv treated
it as WouldBlock.

**File**: `rosenpass/src/api/mio/connection.rs` (modified, +6/-1)
```diff
@@ -255,8 +255,13 @@ pub trait MioConnectionContext {
                     break Ok(None);
                 }
 
+                // Connection closed by the client
+                Ok(Ret { bytes_read: 0, .. }) => {
+                    conn.invalid_read = true; // closed later by mio_manager
+                    break Ok(None);
+                }
+
                 // Would block
-                Ok(Ret { bytes_read: 0, .. }) => break Ok(None),
                 Err((_, Some(K::WouldBlock))) => break Ok(None),
 
                 // Just keep going
```

---

### Incident Patch 2: `b5f4219c` (2026-11-05)
**Commit Message**: fix(api/mio): close a failing API connection instead of failing the event loop

**File**: `rosenpass/src/api/mio/manager.rs` (modified, +9/-2)
```diff
@@ -160,9 +160,16 @@ pub trait MioManagerContext {
         }
 
         let mut conn = MioConnectionFocus::new(self, idx);
-        conn.poll()?;
+        // A connection-local failure closes this connection only; the others keep being served
+        let poll_failed = match conn.poll() {
+            Ok(_) => false,
+            Err(e) => {
+                log::warn!("Closing API connection after error: {e:?}");
+                true
+            }
+        };
 
-        if conn.should_close() {
+        if poll_failed || conn.should_close() {
             let conn = self.mio_manager_mut().connections[idx].take().unwrap();
             let mio_token = conn.mio_token();
             if let Err(e) = conn.close(self.app_server_mut()) {
```

---

### Incident Patch 3: `e8356f65` (2026-11-26)
**Commit Message**: README.md: fix URL to `rp` tool

**File**: `readme.md` (modified, +2/-2)
```diff
@@ -11,7 +11,7 @@ This repository contains
 
 1. A description of the [Rosenpass protocol](https://rosenpass.eu/docs/rosenpass-project/whitepaper/)
 2. The reference implementation of the protocol – the [rosenpass tool](./rosenpass)
-3. A frontend integrating Rosenpass and WireGuard to create a vpn – the [rp frontend](./rp)
+3. A frontend integrating Rosenpass and WireGuard to create a vpn – the [rp frontend](./rosenpass/src/rp)
 4. [Security analysis](./analysis) of the protocol using proverif
 
 ## Getting started
@@ -37,7 +37,7 @@ The [rosenpass tool](./rosenpass) is written in Rust and uses liboqs[^liboqs]. T
 
 As with any application a small risk of critical security issues (such as buffer overflows, remote code execution) exists; the Rosenpass application is written in the Rust programming language which is much less prone to such issues. Rosenpass can also write keys to files instead of supplying them to WireGuard With a bit of scripting the stand alone mode of the implementation can be used to run the application in a Container, VM or on another host. This mode can also be used to integrate tools other than WireGuard with Rosenpass.
 
-The [`rp`](./rp) tool written in Rust makes it easy to create a VPN using WireGuard and Rosenpass.
+The [`rp`](./rosenpass/src/rp) tool written in Rust makes it easy to create a VPN using WireGuard and Rosenpass.
 
 `rp` is easy to get started with but has a few drawbacks; it runs as root, demanding access to both WireGuard
 and Rosenpass private keys, takes control of the interface and works with exactly one interface. If you do not feel confident about running Rosenpass as root, you should use the stand-alone mode to create a more secure setup using containers, jails, or virtual machines.
```

#### Recent Merged Pull Requests:
- **PR #1230** (closed): chore(deps): bump the weekly-cargo-patches group across 1 directory with 40 updates (@dependabot[bot])
- **PR #1229** (closed): chore(deps): bump the weekly-cargo-patches group across 1 directory with 24 updates (@dependabot[bot])
- **PR #1225** (closed): chore(deps): bump the weekly-cargo-patches group across 1 directory with 21 updates (@dependabot[bot])
- **PR #1223** (2026-11-06): Dev/karo/api secure memory transport (@koraa)
- **PR #1208** (closed): chore(deps): bump the weekly-cargo-patches group across 1 directory with 8 updates (@dependabot[bot])
- **PR #1207** (closed): chore(deps): bump nix-vm-test from `c8781a0` to `ca6eb23` (@dependabot[bot])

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

## X. api/mio): close API connections at end of stream

**RULE**:
When implementing operations in `rosenpass/src/api/mio/connection.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rosenpass/rosenpass. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `76742811`: api/mio): close API connections at end of stream. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rosenpass/src/api/mio/connection.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                // Connection closed by the client
                Ok(Ret { bytes_read: 0, .. }) => {
                    conn.invalid_read = true; // closed later by mio_manager
                    break Ok(None);
                }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                Ok(Ret { bytes_read: 0, .. }) => break Ok(None),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `76742811` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
