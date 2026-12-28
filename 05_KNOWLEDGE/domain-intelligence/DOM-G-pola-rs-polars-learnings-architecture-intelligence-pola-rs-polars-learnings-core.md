# Domain G — Architecture Intelligence: Architecture Intelligence: pola-rs-polars-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pola-rs-polars-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T03:06:46.527Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pola-rs-polars-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pola-rs-polars-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T03:06:46.527Z`  
> **Learning ID**: `LEARN-EVO-pola-rs-polars-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pola-rs-polars-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pola-rs-polars-learnings.md`  
> **Source**: github ([https://github.com/pola-rs/polars](https://github.com/pola-rs/polars))  
> **Source Version**: `ec8d29d1`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T03:06:28.550Z  
> **Learning ID**: `learn-github-pola-rs-polars`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): pola-rs/polars

> **Canonical Artifact**: `07_PROJECT_LEARNING/pola-rs-polars-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/pola-rs/polars](https://github.com/pola-rs/polars))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T03:06:28.544Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pola-rs/polars`
- **Description**: Extremely fast Query Engine for DataFrames, written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 40933 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/chunk_iterator/chunks_exact.rs`
```
use std::slice::ChunksExact;

use super::{BitChunk, BitChunkIterExact};
use crate::trusted_len::TrustedLen;

/// An iterator over a slice of bytes in [`BitChunk`]s.
#[derive(Debug)]
pub struct BitChunksExact<'a, T: BitChunk> {
    iter: ChunksExact<'a, u8>,
    remainder: &'a [u8],
    remainder_len: usize,
    phantom: std::marker::PhantomData<T>,
}

impl<'a, T: BitChunk> BitChunksExact<'a, T> {
    /// Creates a new [`BitChunksExact`].
    #[inline]
    pub fn new(bitmap: &'a [u8], length: usize) -> Self {
        assert!(length <= bitmap.len() * 8);
        let size_of = size_of::<T>();

        let bitmap = &bitmap[..length.saturating_add(7) / 8];

        let split = (length / 8 / size_of) * size_of;
        let (chunks, remainder) = bitmap.split_at(split);
        let remainder_len = length - chunks.len() * 8;
        let iter = chunks.chunks_exact(size_of);

        Self {
            iter,
            remainder,
            remainder_len,
            phantom: std::marker::PhantomData,
        }
    }

    /// Returns the number of chunks of this iterator
    #[inline]
    pub fn len(&self) -> usize {
        self.iter.len()
    }

    /// Returns whether there are still elements in this iterator
    #[inline]
    pub fn is_empty(&self) -> bool {
        self.len() == 0
    }

    /// Returns the remaining [`BitChunk`]. It is zero iff `len / 8 == 0`.
    #[inline]
    pub fn remainder(&self) -> T {
        let remainder_bytes = self.remainder;
        if remainder_bytes.is_empty() {
            return T::zero();
        }
        let remainder = match remainder_bytes.try_into() {
            Ok(a) => a,
            Err(_) => {
                let mut remainder = T::zero().to_ne_bytes();
                remainder_bytes
                    .iter()
                    .enumerate()
                    .for_each(|(index, b)| remainder[index] = *b);
                remainder
            },
        };
        T::from_ne_bytes(remainder)
    }
}

impl<T: BitChunk> Iterator for BitChunksExact<'_, T> {
    type Item = T;

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        self.iter.next().map(|x| match x.try_into() {
            Ok(a) => T::from_ne_bytes(a),
            Err(_) => unreachable!(),
        })
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        self.iter.size_hint()
    }
}

unsafe impl<T: BitChunk> TrustedLen for BitChunksExact<'_, T> {}

impl<T: BitChunk> BitChunkIterExact<T> for BitChunksExact<'_, T> {
    #[inline]
    fn remainder(&self) -> T {
        self.remainder()
    }

    #[inline]
    fn remainder_len(&self) -> usize {
        self.remainder_len
    }
}

```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/chunk_iterator/merge.rs`
```
use super::BitChunk;

/// Merges 2 [`BitChunk`]s into a single [`BitChunk`] so that the new items represents
/// the bitmap where bits from `next` are placed in `current` according to `offset`.
/// # Panic
/// The caller must ensure that `0 < offset < size_of::<T>() * 8`
/// # Example
/// ```rust,ignore
/// let current = 0b01011001;
/// let next    = 0b01011011;
/// let result = merge_reversed(current, next, 1);
/// assert_eq!(result, 0b10101100);
/// ```
#[inline]
pub fn merge_reversed<T>(mut current: T, mut next: T, offset: usize) -> T
where
    T: BitChunk,
{
    // 8 _bits_:
    // current = [c0, c1, c2, c3, c4, c5, c6, c7]
    // next =    [n0, n1, n2, n3, n4, n5, n6, n7]
    // offset = 3
    // expected = [n5, n6, n7, c0, c1, c2, c3, c4]

    // 1. unset most significants of `next` up to `offset`
    let inverse_offset = size_of::<T>() * 8 - offset;
    next <<= inverse_offset;
    // next    =  [n5, n6, n7, 0 , 0 , 0 , 0 , 0 ]

    // 2. unset least significants of `current` up to `offset`
    current >>= offset;
    // current =  [0 , 0 , 0 , c0, c1, c2, c3, c4]

    current | next
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_merge_reversed() {
        let current = 0b00000000;
        let next = 0b00000001;
        let result = merge_reversed::<u8>(current, next, 1);
        assert_eq!(result, 0b10000000);

        let current = 0b01011001;
        let next = 0b01011011;
        let result = merge_reversed::<u8>(current, next, 1);
        assert_eq!(result, 0b10101100);
    }

    #[test]
    fn test_merge_reversed_offset2() {
        let current = 0b00000000;
        let next = 0b00000001;
        let result = merge_reversed::<u8>(current, next, 3);
        assert_eq!(result, 0b00100000);
    }
}

```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/chunk_iterator/mod.rs`
```
mod chunks_exact;
mod merge;

pub use chunks_exact::BitChunksExact;
pub(crate) use merge::merge_reversed;

use crate::trusted_len::TrustedLen;
pub use crate::types::BitChunk;
use crate::types::BitChunkIter;

/// Trait representing an exact iterator over bytes in [`BitChunk`].
pub trait BitChunkIterExact<B: BitChunk>: TrustedLen<Item = B> {
    /// The remainder of the iterator.
    fn remainder(&self) -> B;

    /// The number of items in the remainder
    fn remainder_len(&self) -> usize;

    /// An iterator over individual items of the remainder
    #[inline]
    fn remainder_iter(&self) -> BitChunkIter<B> {
        BitChunkIter::new(self.remainder(), self.remainder_len())
    }
}

/// This struct is used to efficiently iterate over bit masks by loading bytes on
/// the stack with alignments of `uX`. This allows efficient iteration over bitmaps.
#[derive(Debug)]
pub struct BitChunks<'a, T: BitChunk> {
    chunk_iterator: std::slice::ChunksExact<'a, u8>,
    current: T,
    remainder_bytes: &'a [u8],
    last_chunk: T,
    remaining: usize,
    /// offset inside a byte
    bit_offset: usize,
    len: usize,
    phantom: std::marker::PhantomData<T>,
}

/// writes `bytes` into `dst`.
#[inline]
fn copy_with_merge<T: BitChunk>(dst: &mut T::Bytes, bytes: &[u8], bit_offset: usize) {
    bytes
        .windows(2)
        .chain(std::iter::once([bytes[bytes.len() - 1], 0].as_ref()))
        .take(size_of::<T>())
        .enumerate()
        .for_each(|(i, w)| {
            let val = merge_reversed(w[0], w[1], bit_offset);
            dst[i] = val;
        });
}

impl<'a, T: BitChunk> BitChunks<'a, T> {
    /// Creates a [`BitChunks`].
    pub fn new(slice: &'a [u8], offset: usize, len: usize) -> Self {
        assert!(offset + len <= slice.len() * 8);

        let slice = &slice[offset / 8..];
        let bit_offset = offset % 8;
        let size_of = size_of::<T>();

        let bytes_len = len / 8;
        let bytes_upper_len = (len + bit_offset).div_ceil(8);
        let mut chunks = slice[..bytes_len].chunks_exact(size_of);

        let remainder = &slice[bytes_len - chunks.remainder().len()..bytes_upper_len];

        let remainder_bytes = if chunks.len() == 0 { slice } else { remainder };

        let last_chunk = remainder_bytes
            .first()
            .map(|first| {
                let mut last = T::zero().to_ne_bytes();
                last[0] = *first;
                T::from_ne_bytes(last)
            })
            .unwrap_or_else(T::zero);

        let remaining = chunks.size_hint().0;

        let current = chunks
            .next()
            .map(|x| match x.try_into() {
                Ok(a) => T::from_ne_bytes(a),
                Err(_) => unreachable!(),
            })
            .unwrap_or_else(T::zero);

        Self {
            chunk_iterator: chunks,
            len,
            current,
            remaining,
            remainder_bytes,
            last_chunk,
            bit_offset,
            phantom: std::marker::PhantomData,
        }
    }

    #[inline]
    fn load_next(&mut self) {
        self.current = match self.chunk_iterator.next().unwrap().try_into() {
            Ok(a) => T::from_ne_bytes(a),
            Err(_) => unreachable!(),
        };
    }

    /// Returns the remainder [`BitChunk`].
    pub fn remainder(&self) -> T {
        // remaining bytes may not fit in `size_of::<T>()`. We complement
        // them to fit by allocating T and writing to it byte by byte
        let mut remainder = T::zero().to_ne_bytes();

        let remainder = match (self.remainder_bytes.is_empty(), self.bit_offset == 0) {
            (true, _) => remainder,
            (false, true) => {
                // all remaining bytes
                self.remainder_bytes
                    .iter()
                    .take(size_of::<T>())
                    .enumerate()
                    .for_each(|(i, val)| remainder[i] = *val);

                remainder
            },
            (false, false) => {
                // all remaining bytes
                copy_with_merge::<T>(&mut remainder, self.remainder_bytes, self.bit_offset);
                remainder
            },
        };
        let mut remainder = T::from_ne_bytes(remainder);
        let mask = (T::one() << self.remainder_len()) - T::one();
        remainder &= mask;
        remainder
    }

    /// Returns the remainder bits in [`BitChunks::remainder`].
    pub fn remainder_len(&self) -> usize {
        self.len - (size_of::<T>() * ((self.len / 8) / size_of::<T>()) * 8)
    }
}

impl<T: BitChunk> Iterator for BitChunks<'_, T> {
    type Item = T;

    #[inline]
    fn next(&mut self) -> Option<T> {
        if self.remaining == 0 {
            return None;
        }

        let current = self.current;
        let combined = if self.bit_offset == 0 {
            // fast case where there is no offset. In this case, there is bit-alignment
            // at byte boundary and thus the bytes correspond exactly.
            if self.remaining >= 2 {
                self.load_next();
            }
            current
        } else {
            let next = if self.remaining >= 2 {
                // case where `next` is complete and thus we can take it all
                self.load_next();
                self.current
            } else {
                // case where the `next` is incomplete and thus we take the remaining
                self.last_chunk
            };
            merge_reversed(current, next, self.bit_offset)
        };

        self.remaining -= 1;
        Some(combined)
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        // it contains always one more than the chunk_iterator, which is the last
        // one where the remainder is merged into current.
        (self.remaining, Some(self.remaining))
    }
}

impl<T: BitChunk> BitChunkIterExact<T> for BitChunks<'_, T> {
    #[inline]
    fn remainder(&self) -> T {
        self.remainder()
    }

    #[inline]
    fn remainder_len(&self) -> usize {
        self.remainder_len()
    }
}

impl<T: BitChunk> ExactSizeIterator for BitChunks<'_, T> {
    #[inline]
    fn len(&self) -> usize {
        self.chunk_iterator.len()
    }
}

unsafe impl<T: BitChunk> TrustedLen for BitChunks<'_, T> {}

```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/chunks_exact_mut.rs`
```
use super::BitChunk;

/// An iterator over mutable slices of bytes of exact size.
///
/// # Safety
/// The slices returned by this iterator are guaranteed to have length equal to
/// `size_of::<T>()`.
#[derive(Debug)]
pub struct BitChunksExactMut<'a, T: BitChunk> {
    chunks: std::slice::ChunksExactMut<'a, u8>,
    remainder: &'a mut [u8],
    remainder_len: usize,
    marker: std::marker::PhantomData<T>,
}

impl<'a, T: BitChunk> BitChunksExactMut<'a, T> {
    /// Returns a new [`BitChunksExactMut`]
    #[inline]
    pub fn new(bitmap: &'a mut [u8], length: usize) -> Self {
        assert!(length <= bitmap.len() * 8);
        let size_of = size_of::<T>();

        let bitmap = &mut bitmap[..length.saturating_add(7) / 8];

        let split = (length / 8 / size_of) * size_of;
        let (chunks, remainder) = bitmap.split_at_mut(split);
        let remainder_len = length - chunks.len() * 8;

        let chunks = chunks.chunks_exact_mut(size_of);
        Self {
            chunks,
            remainder,
            remainder_len,
            marker: std::marker::PhantomData,
        }
    }

    /// The remainder slice
    #[inline]
    pub fn remainder(&mut self) -> &mut [u8] {
        self.remainder
    }

    /// The length of the remainder slice in bits.
    #[inline]
    pub fn remainder_len(&mut self) -> usize {
        self.remainder_len
    }
}

impl<'a, T: BitChunk> Iterator for BitChunksExactMut<'a, T> {
    type Item = &'a mut [u8];

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        self.chunks.next()
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        self.chunks.size_hint()
    }
}

```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/fmt.rs`
```
use std::fmt::Write;

use super::is_set;

/// Formats `bytes` taking into account an offset and length of the form
pub fn fmt(
    bytes: &[u8],
    offset: usize,
    length: usize,
    f: &mut std::fmt::Formatter<'_>,
) -> std::fmt::Result {
    assert!(offset < 8);

    write!(f, "Bitmap {{ len: {length}, offset: {offset}, bytes: [")?;
    let mut remaining = length;
    if remaining == 0 {
        f.write_str("] }")?;
        return Ok(());
    }

    let first = bytes[0];
    let bytes = &bytes[1..];
    let empty_before = 8usize.saturating_sub(remaining + offset);
    f.write_str("0b")?;
    for _ in 0..empty_before {
        f.write_char('_')?;
    }
    let until = std::cmp::min(8, offset + remaining);
    for i in offset..until {
        if is_set(first, offset + until - 1 - i) {
            f.write_char('1')?;
        } else {
            f.write_char('0')?;
        }
    }
    for _ in 0..offset {
        f.write_char('_')?;
    }
    remaining -= until - offset;

    if remaining == 0 {
        f.write_str("] }")?;
        return Ok(());
    }

    let number_of_bytes = remaining / 8;
    for byte in &bytes[..number_of_bytes] {
        f.write_str(", ")?;
        f.write_fmt(format_args!("{byte:#010b}"))?;
    }
    remaining -= number_of_bytes * 8;
    if remaining == 0 {
        f.write_str("] }")?;
        return Ok(());
    }

    let last = bytes[std::cmp::min((length + offset).div_ceil(8), bytes.len() - 1)];
    let remaining = (length + offset) % 8;
    f.write_str(", ")?;
    f.write_str("0b")?;
    for _ in 0..(8 - remaining) {
        f.write_char('_')?;
    }
    for i in 0..remaining {
        if is_set(last, remaining - 1 - i) {
            f.write_char('1')?;
        } else {
            f.write_char('0')?;
        }
    }
    f.write_str("] }")
}

```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/iterator.rs`
```
use polars_utils::slice::load_padded_le_u64;

use super::get_bit_unchecked;
use crate::bitmap::MutableBitmap;
use crate::trusted_len::TrustedLen;

/// An iterator over bits according to the [LSB](https://en.wikipedia.org/wiki/Bit_numbering#Least_significant_bit),
/// i.e. the bytes `[4u8, 128u8]` correspond to `[false, false, true, false, ..., true]`.
#[derive(Debug, Clone)]
pub struct BitmapIter<'a> {
    bytes: &'a [u8],
    word: u64,
    word_len: usize,
    rest_len: usize,
}

impl<'a> BitmapIter<'a> {
    /// Creates a new [`BitmapIter`].
    pub fn new(bytes: &'a [u8], offset: usize, len: usize) -> Self {
        if len == 0 {
            return Self {
                bytes,
                word: 0,
                word_len: 0,
                rest_len: 0,
            };
        }

        assert!(bytes.len() * 8 >= offset + len);
        let first_byte_idx = offset / 8;
        let bytes = &bytes[first_byte_idx..];
        let offset = offset % 8;

        // Make sure during our hot loop all our loads are full 8-byte loads
        // by loading the remainder now if it exists.
        let word = load_padded_le_u64(bytes) >> offset;
        let mod8 = bytes.len() % 8;
        let first_word_bytes = if mod8 > 0 { mod8 } else { 8 };
        let bytes = &bytes[first_word_bytes..];

        let word_len = (first_word_bytes * 8 - offset).min(len);
        let rest_len = len - word_len;
        Self {
            bytes,
            word,
            word_len,
            rest_len,
        }
    }

    /// Consumes and returns the number of `1` / `true` values at the beginning of the iterator.
    ///
    /// This performs the same operation as `(&mut iter).take_while(|b| b).count()`.
    ///
    /// This is a lot more efficient than consecutively polling the iterator and should therefore
    /// be preferred, if the use-case allows for it.
    pub fn take_leading_ones(&mut self) -> usize {
        let word_ones = usize::min(self.word_len, self.word.trailing_ones() as usize);
        self.word_len -= word_ones;
        self.word = self.word.wrapping_shr(word_ones as u32);

        if self.word_len != 0 {
            return word_ones;
        }

        let mut num_leading_ones = word_ones;

        while self.rest_len != 0 {
            self.word_len = usize::min(self.rest_len, 64);
            self.rest_len -= self.word_len;

            unsafe {
                let chunk = self.bytes.get_unchecked(..8).try_into().unwrap();
                self.word = u64::from_le_bytes(chunk);
                self.bytes = self.bytes.get_unchecked(8..);
            }

            let word_ones = usize::min(self.word_len, self.word.trailing_ones() as usize);
            self.word_len -= word_ones;
            self.word = self.word.wrapping_shr(word_ones as u32);
            num_leading_ones += word_ones;

            if self.word_len != 0 {
                return num_leading_ones;
            }
        }

        num_leading_ones
    }

    /// Consumes and returns the number of `0` / `false` values at the start of the iterator.
    ///
    /// This performs the same operation as `(&mut iter).take_while(|b| !b).count()`.
    ///
    /// This is a lot more efficient than consecutively polling the iterator and should therefore
    /// be preferred, if the use-case allows for it.
    pub fn take_leading_zeros(&mut self) -> usize {
        let word_zeros = usize::min(self.word_len, self.word.trailing_zeros() as usize);
        self.word_len -= word_zeros;
        self.word = self.word.wrapping_shr(word_zeros as u32);

        if self.word_len != 0 {
            return word_zeros;
        }

        let mut num_leading_zeros = word_zeros;

        while self.rest_len != 0 {
            self.word_len = usize::min(self.rest_len, 64);
            self.rest_len -= self.word_len;
            unsafe {
                let chunk = self.bytes.get_unchecked(..8).try_into().unwrap();
                self.word = u64::from_le_bytes(chunk);
                self.bytes = self.bytes.get_unchecked(8..);
            }

            let word_zeros = usize::min(self.word_len, self.word.trailing_zeros() as usize);
            self.word_len -= word_zeros;
            self.word = self.word.wrapping_shr(word_zeros as u32);
            num_leading_zeros += word_zeros;

            if self.word_len != 0 {
                return num_leading_zeros;
            }
        }

        num_leading_zeros
    }

    /// Returns the number of remaining elements in the iterator
    #[inline]
    pub fn num_remaining(&self) -> usize {
        self.word_len + self.rest_len
    }

    /// Collect at most `n` elements from this iterator into `bitmap`
    pub fn collect_n_into(&mut self, bitmap: &mut MutableBitmap, n: usize) {
        fn collect_word(
            word: &mut u64,
            word_len: &mut usize,
            bitmap: &mut MutableBitmap,
            n: &mut usize,
        ) {
            while *n > 0 && *word_len > 0 {
                {
                    let trailing_ones = u32::min(word.trailing_ones(), *word_len as u32);
                    let shift = u32::min(usize::min(*n, u32::MAX as usize) as u32, trailing_ones);
                    *word = word.wrapping_shr(shift);
                    *word_len -= shift as usize;
                    *n -= shift as usize;

                    bitmap.extend_constant(shift as usize, true);
                }

                {
                    let trailing_zeros = u32::min(word.trailing_zeros(), *word_len as u32);
                    let shift = u32::min(usize::min(*n, u32::MAX as usize) as u32, trailing_zeros);
                    *word = word.wrapping_shr(shift);
                    *word_len -= shift as usize;
                    *n -= shift as usize;

                    bitmap.extend_constant(shift as usize, false);
                }
            }
        }

        let mut n = usize::min(n, self.num_remaining());
        bitmap.reserve(n);

        collect_word(&mut self.word, &mut self.word_len, bitmap, &mut n);

        if n == 0 {
            return;
        }

        let num_words = n / 64;

        if num_words > 0 {
            assert!(self.bytes.len() >= num_words * size_of::<u64>());

            bitmap.extend_from_slice(self.bytes, 0, num_words * u64::BITS as usize);

            self.bytes = unsafe { self.bytes.get_unchecked(num_words * 8..) };
            self.rest_len -= num_words * u64::BITS as usize;
            n -= num_words * u64::BITS as usize;
        }

        if n == 0 {
            return;
        }

        assert!(self.bytes.len() >= size_of::<u64>());

        self.word_len = usize::min(self.rest_len, 64);
        self.rest_len -= self.word_len;
        unsafe {
            let chunk = self.bytes.get_unchecked(..8).try_into().unwrap();
            self.word = u64::from_le_bytes(chunk);
            self.bytes = self.bytes.get_unchecked(8..);
        }

        collect_word(&mut self.word, &mut self.word_len, bitmap, &mut n);

        debug_assert!(self.num_remaining() == 0 || n == 0);
    }
}

impl Iterator for BitmapIter<'_> {
    type Item = bool;

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        if self.word_len == 0 {
            if self.rest_len == 0 {
                return None;
            }

            self.word_len = self.rest_len.min(64);
            self.rest_len -= self.word_len;

            unsafe {
                let chunk = self.bytes.get_unchecked(..8).try_into().unwrap();
                self.word = u64::from_le_bytes(chunk);
                self.bytes = self.bytes.get_unchecked(8..);
            }
        }

        let ret = self.word & 1 != 0;
        self.word >>= 1;
        self.word_len -= 1;
        Some(ret)
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        let num_remaining = self.num_remaining();
        (num_remaining, Some(num_remaining))
    }

    #[inline]
    fn fold<B, F>(self, init: B, mut f: F) -> B
    where
        F: FnMut(B, Self::Item) -> B,
    {
        let mut acc = init;
        let mut word = self.word;
        let mut word_len = self.word_len;
        let mut bytes = self.bytes;
        let mut rest_len = self.rest_len;
        loop {
            for i in 0..word_len {
                acc = f(acc, (word >> i) & 1 != 0);
            }
            if rest_len == 0 {
                return acc;
            }
            word_len = rest_len.min(64);
            rest_len -= word_len;
            unsafe {
                let chunk = bytes.get_unchecked(..8).try_into().unwrap();
                word = u64::from_le_bytes(chunk);
                bytes = bytes.get_unchecked(8..);
            }
        }
    }

    #[inline]
    fn nth(&mut self, mut n: usize) -> Option<Self::Item> {
        if n >= self.word_len + self.rest_len {
            self.word = 0;
            self.word_len = 0;
            self.rest_len = 0;
            return None;
        }

        // Advance words in buffer, skip words as needed
        if n >= self.word_len {
            n -= self.word_len;

            let word_offset = n / 64;
            n -= word_offset * 64;
            self.rest_len -= word_offset * 64;

            self.word_len = self.rest_len.min(64);
            self.rest_len -= self.word_len;

            let byte_offset = 8 * word_offset;

            // Safety: bytes is large enough at construction time.
            debug_assert!(byte_offset + 8 <= self.bytes.len());
            unsafe {
                let chunk = self
                    .bytes
                    .get_unchecked(byte_offset..byte_offset + 8)
                    .try_into()
                    .unwrap();
                self.word = u64::from_le_bytes(chunk);
                self.bytes = self.bytes.get_unchecked(byte_offset + 8..);
            }
        }

        // At this point, n < self.word_len
        debug_assert!(self.word_len > n);

        // Advance index by n and take value at final index
        self.word >>= n;
        sel
```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/mod.rs`
```
#![allow(unsafe_op_in_unsafe_fn)]
//! General utilities for bitmaps representing items where LSB is the first item.
mod chunk_iterator;
mod chunks_exact_mut;
mod fmt;
mod iterator;
mod slice_iterator;
mod zip_validity;

pub(crate) use chunk_iterator::merge_reversed;
pub use chunk_iterator::{BitChunk, BitChunkIterExact, BitChunks, BitChunksExact};
pub use chunks_exact_mut::BitChunksExactMut;
pub use fmt::fmt;
pub use iterator::BitmapIter;
use polars_utils::slice::load_padded_le_u64;
pub use slice_iterator::SlicesIterator;
pub use zip_validity::{ZipValidity, ZipValidityIter};

use crate::bitmap::aligned::AlignedBitmapSlice;

/// Returns whether bit at position `i` in `byte` is set or not
#[inline]
pub fn is_set(byte: u8, i: usize) -> bool {
    debug_assert!(i < 8);
    byte & (1 << i) != 0
}

/// Sets bit at position `i` in `byte`.
#[inline(always)]
pub fn set_bit_in_byte(byte: u8, i: usize, value: bool) -> u8 {
    debug_assert!(i < 8);
    let mask = !(1 << i);
    let insert = (value as u8) << i;
    (byte & mask) | insert
}

/// Returns whether bit at position `i` in `bytes` is set or not.
///
/// # Safety
/// `i >= bytes.len() * 8` results in undefined behavior.
#[inline(always)]
pub unsafe fn get_bit_unchecked(bytes: &[u8], i: usize) -> bool {
    let byte = *bytes.get_unchecked(i / 8);
    let bit = (byte >> (i % 8)) & 1;
    bit != 0
}

/// Sets bit at position `i` in `bytes` without doing bound checks.
/// # Safety
/// `i >= bytes.len() * 8` results in undefined behavior.
#[inline(always)]
pub unsafe fn set_bit_unchecked(bytes: &mut [u8], i: usize, value: bool) {
    let byte = bytes.get_unchecked_mut(i / 8);
    *byte = set_bit_in_byte(*byte, i % 8, value);
}

/// Returns the number of bytes required to hold `bits` bits.
#[inline]
pub fn bytes_for(bits: usize) -> usize {
    bits.saturating_add(7) / 8
}

/// Returns the number of zero bits in the slice offsetted by `offset` and a length of `length`.
/// # Panics
/// This function panics iff `offset + len > 8 * slice.len()``.
pub fn count_zeros(slice: &[u8], offset: usize, len: usize) -> usize {
    if len == 0 {
        return 0;
    }

    assert!(8 * slice.len() >= offset + len);

    // Fast-path: fits in a single u64 load.
    let first_byte_idx = offset / 8;
    let offset_in_byte = offset % 8;
    if offset_in_byte + len <= 64 {
        let mut word = load_padded_le_u64(&slice[first_byte_idx..]);
        word >>= offset_in_byte;
        word <<= 64 - len;
        return len - word.count_ones() as usize;
    }

    let aligned = AlignedBitmapSlice::<u64>::new(slice, offset, len);
    let ones_in_prefix = aligned.prefix().count_ones() as usize;
    let ones_in_bulk: usize = aligned.bulk_iter().map(|w| w.count_ones() as usize).sum();
    let ones_in_suffix = aligned.suffix().count_ones() as usize;
    len - ones_in_prefix - ones_in_bulk - ones_in_suffix
}

/// Returns the number of zero bits before seeing a one bit in the slice offsetted by `offset` and
/// a length of `length`.
///
/// # Panics
/// This function panics iff `offset + len > 8 * slice.len()``.
pub fn leading_zeros(slice: &[u8], offset: usize, len: usize) -> usize {
    if len == 0 {
        return 0;
    }

    assert!(8 * slice.len() >= offset + len);

    let aligned = AlignedBitmapSlice::<u64>::new(slice, offset, len);
    let leading_zeros_in_prefix =
        (aligned.prefix().trailing_zeros() as usize).min(aligned.prefix_bitlen());
    if leading_zeros_in_prefix < aligned.prefix_bitlen() {
        return leading_zeros_in_prefix;
    }
    if let Some(full_zero_bulk_words) = aligned.bulk_iter().position(|w| w != 0) {
        return aligned.prefix_bitlen()
            + full_zero_bulk_words * 64
            + aligned.bulk()[full_zero_bulk_words].trailing_zeros() as usize;
    }

    aligned.prefix_bitlen()
        + aligned.bulk_bitlen()
        + (aligned.suffix().trailing_zeros() as usize).min(aligned.suffix_bitlen())
}

/// Returns the number of one bits before seeing a zero bit in the slice offsetted by `offset` and
/// a length of `length`.
///
/// # Panics
/// This function panics iff `offset + len > 8 * slice.len()``.
pub fn leading_ones(slice: &[u8], offset: usize, len: usize) -> usize {
    if len == 0 {
        return 0;
    }

    assert!(8 * slice.len() >= offset + len);

    let aligned = AlignedBitmapSlice::<u64>::new(slice, offset, len);
    let leading_ones_in_prefix = aligned.prefix().trailing_ones() as usize;
    if leading_ones_in_prefix < aligned.prefix_bitlen() {
        return leading_ones_in_prefix;
    }
    if let Some(full_one_bulk_words) = aligned.bulk_iter().position(|w| w != u64::MAX) {
        return aligned.prefix_bitlen()
            + full_one_bulk_words * 64
            + aligned.bulk()[full_one_bulk_words].trailing_ones() as usize;
    }

    aligned.prefix_bitlen() + aligned.bulk_bitlen() + aligned.suffix().trailing_ones() as usize
}

/// Returns the number of zero bits before seeing a one bit in the slice offsetted by `offset` and
/// a length of `length`.
///
/// # Panics
/// This function panics iff `offset + len > 8 * slice.len()``.
pub fn trailing_zeros(slice: &[u8], offset: usize, len: usize) -> usize {
    if len == 0 {
        return 0;
    }

    assert!(8 * slice.len() >= offset + len);

    let aligned = AlignedBitmapSlice::<u64>::new(slice, offset, len);
    let trailing_zeros_in_suffix = ((aligned.suffix() << ((64 - aligned.suffix_bitlen()) % 64))
        .leading_zeros() as usize)
        .min(aligned.suffix_bitlen());
    if trailing_zeros_in_suffix < aligned.suffix_bitlen() {
        return trailing_zeros_in_suffix;
    }
    if let Some(full_zero_bulk_words) = aligned.bulk_iter().rev().position(|w| w != 0) {
        return aligned.suffix_bitlen()
            + full_zero_bulk_words * 64
            + aligned.bulk()[aligned.bulk().len() - full_zero_bulk_words - 1].leading_zeros()
                as usize;
    }

    let trailing_zeros_in_prefix = ((aligned.prefix() << ((64 - aligned.prefix_bitlen()) % 64))
        .leading_zeros() as usize)
        .min(aligned.prefix_bitlen());
    aligned.suffix_bitlen() + aligned.bulk_bitlen() + trailing_zeros_in_prefix
}

/// Returns the number of one bits before seeing a zero bit in the slice offsetted by `offset` and
/// a length of `length`.
///
/// # Panics
/// This function panics iff `offset + len > 8 * slice.len()``.
pub fn trailing_ones(slice: &[u8], offset: usize, len: usize) -> usize {
    if len == 0 {
        return 0;
    }

    assert!(8 * slice.len() >= offset + len);

    let aligned = AlignedBitmapSlice::<u64>::new(slice, offset, len);
    let trailing_ones_in_suffix =
        (aligned.suffix() << ((64 - aligned.suffix_bitlen()) % 64)).leading_ones() as usize;
    if trailing_ones_in_suffix < aligned.suffix_bitlen() {
        return trailing_ones_in_suffix;
    }
    if let Some(full_one_bulk_words) = aligned.bulk_iter().rev().position(|w| w != u64::MAX) {
        return aligned.suffix_bitlen()
            + full_one_bulk_words * 64
            + aligned.bulk()[aligned.bulk().len() - full_one_bulk_words - 1].leading_ones()
                as usize;
    }

    let trailing_ones_in_prefix =
        (aligned.prefix() << ((64 - aligned.prefix_bitlen()) % 64)).leading_ones() as usize;
    aligned.suffix_bitlen() + aligned.bulk_bitlen() + trailing_ones_in_prefix
}

#[cfg(test)]
mod tests {
    use rand::RngExt;

    use super::*;
    use crate::bitmap::Bitmap;

    #[test]
    fn leading_trailing() {
        macro_rules! testcase {
            ($slice:expr, $offset:expr, $length:expr => lz=$lz:expr,lo=$lo:expr,tz=$tz:expr,to=$to:expr) => {
                assert_eq!(
                    leading_zeros($slice, $offset, $length),
                    $lz,
                    "leading_zeros"
                );
                assert_eq!(leading_ones($slice, $offset, $length), $lo, "leading_ones");
                assert_eq!(
                    trailing_zeros($slice, $offset, $length),
                    $tz,
                    "trailing_zeros"
                );
                assert_eq!(
                    trailing_ones($slice, $offset, $length),
                    $to,
                    "trailing_ones"
                );
            };
        }

        testcase!(&[], 0, 0 => lz=0,lo=0,tz=0,to=0);
        testcase!(&[0], 0, 1 => lz=1,lo=0,tz=1,to=0);
        testcase!(&[1], 0, 1 => lz=0,lo=1,tz=0,to=1);

        testcase!(&[0b010], 0, 3 => lz=1,lo=0,tz=1,to=0);
        testcase!(&[0b101], 0, 3 => lz=0,lo=1,tz=0,to=1);
        testcase!(&[0b100], 0, 3 => lz=2,lo=0,tz=0,to=1);
        testcase!(&[0b110], 0, 3 => lz=1,lo=0,tz=0,to=2);
        testcase!(&[0b001], 0, 3 => lz=0,lo=1,tz=2,to=0);
        testcase!(&[0b011], 0, 3 => lz=0,lo=2,tz=1,to=0);

        testcase!(&[0b010], 1, 2 => lz=0,lo=1,tz=1,to=0);
        testcase!(&[0b101], 1, 2 => lz=1,lo=0,tz=0,to=1);
        testcase!(&[0b100], 1, 2 => lz=1,lo=0,tz=0,to=1);
        testcase!(&[0b110], 1, 2 => lz=0,lo=2,tz=0,to=2);
        testcase!(&[0b001], 1, 2 => lz=2,lo=0,tz=2,to=0);
        testcase!(&[0b011], 1, 2 => lz=0,lo=1,tz=1,to=0);
    }

    #[ignore = "Fuzz test. Too slow"]
    #[test]
    fn leading_trailing_fuzz() {
        let mut rng = rand::rng();

        const SIZE: usize = 1000;
        const REPEATS: usize = 10_000;

        let mut v = Vec::<bool>::with_capacity(SIZE);

        for _ in 0..REPEATS {
            v.clear();
            let offset = rng.random_range(0..SIZE);
            let length = rng.random_range(0..SIZE - offset);
            let extra_padding = rng.random_range(0..64);

            let mut num_remaining = usize::min(SIZE, offset + length + extra_padding);
            while num_remaining > 0 {
                let chunk_size = rng.random_range(1..=num_remaining);
                v.extend(
                    rng.clone()
                        .sample_iter(rand::distr::slice::Choose::new(&[false, true]).unwrap())
                        .take(chunk_size),
                );
                
```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/slice_iterator.rs`
```
use crate::bitmap::Bitmap;

/// Internal state of [`SlicesIterator`]
#[derive(Debug, Clone, PartialEq)]
enum State {
    // normal iteration
    Nominal,
    // nothing more to iterate.
    Finished,
}

/// Iterator over a bitmap that returns slices of set regions.
///
/// This is the most efficient method to extract slices of values from arrays
/// with a validity bitmap.
/// For example, the bitmap `00101111` returns `[(0,4), (6,1)]`
#[derive(Debug, Clone)]
pub struct SlicesIterator<'a> {
    values: std::slice::Iter<'a, u8>,
    count: usize,
    mask: u8,
    max_len: usize,
    current_byte: &'a u8,
    state: State,
    len: usize,
    start: usize,
    on_region: bool,
}

impl<'a> SlicesIterator<'a> {
    /// Creates a new [`SlicesIterator`]
    pub fn new(values: &'a Bitmap) -> Self {
        let (buffer, offset, _) = values.as_slice();
        let mut iter = buffer.iter();

        let (current_byte, state) = match iter.next() {
            Some(b) => (b, State::Nominal),
            None => (&0, State::Finished),
        };

        Self {
            state,
            count: values.len() - values.unset_bits(),
            max_len: values.len(),
            values: iter,
            mask: 1u8.rotate_left(offset as u32),
            current_byte,
            len: 0,
            start: 0,
            on_region: false,
        }
    }

    #[inline]
    fn finish(&mut self) -> Option<(usize, usize)> {
        self.state = State::Finished;
        if self.on_region {
            Some((self.start, self.len))
        } else {
            None
        }
    }

    #[inline]
    fn current_len(&self) -> usize {
        self.start + self.len
    }

    /// Returns the total number of slots.
    /// It corresponds to the sum of all lengths of all slices.
    #[inline]
    pub fn slots(&self) -> usize {
        self.count
    }
}

impl Iterator for SlicesIterator<'_> {
    type Item = (usize, usize);

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        loop {
            if self.state == State::Finished {
                return None;
            }
            if self.current_len() == self.max_len {
                return self.finish();
            }

            if self.mask == 1 {
                // at the beginning of a byte => try to skip it all together
                match (self.on_region, self.current_byte) {
                    (true, &255u8) => {
                        self.len = std::cmp::min(self.max_len - self.start, self.len + 8);
                        if let Some(v) = self.values.next() {
                            self.current_byte = v;
                        };
                        continue;
                    },
                    (false, &0) => {
                        self.len = std::cmp::min(self.max_len - self.start, self.len + 8);
                        if let Some(v) = self.values.next() {
                            self.current_byte = v;
                        };
                        continue;
                    },
                    _ => (), // we need to run over all bits of this byte
                }
            };

            let value = (self.current_byte & self.mask) != 0;
            self.mask = self.mask.rotate_left(1);

            match (self.on_region, value) {
                (true, true) => self.len += 1,
                (false, false) => self.len += 1,
                (true, false) => {
                    self.on_region = false;
                    let result = (self.start, self.len);
                    self.start += self.len;
                    self.len = 1;
                    if self.mask == 1 {
                        // reached a new byte => try to fetch it from the iterator
                        if let Some(v) = self.values.next() {
                            self.current_byte = v;
                        };
                    }
                    return Some(result);
                },
                (false, true) => {
                    self.start += self.len;
                    self.len = 1;
                    self.on_region = true;
                },
            }

            if self.mask == 1 {
                // reached a new byte => try to fetch it from the iterator
                match self.values.next() {
                    Some(v) => self.current_byte = v,
                    None => return self.finish(),
                };
            }
        }
    }
}

```

### Core Architecture Module: `crates/polars-arrow/src/bitmap/utils/zip_validity.rs`
```
use crate::bitmap::Bitmap;
use crate::bitmap::utils::BitmapIter;
use crate::trusted_len::TrustedLen;

/// An [`Iterator`] over validity and values.
#[derive(Debug, Clone)]
pub struct ZipValidityIter<T, I, V>
where
    I: Iterator<Item = T>,
    V: Iterator<Item = bool>,
{
    values: I,
    validity: V,
}

impl<T, I, V> ZipValidityIter<T, I, V>
where
    I: Iterator<Item = T>,
    V: Iterator<Item = bool>,
{
    /// Creates a new [`ZipValidityIter`].
    /// # Panics
    /// This function panics if the size_hints of the iterators are different
    pub fn new(values: I, validity: V) -> Self {
        assert_eq!(values.size_hint(), validity.size_hint());
        Self { values, validity }
    }
}

impl<T, I, V> Iterator for ZipValidityIter<T, I, V>
where
    I: Iterator<Item = T>,
    V: Iterator<Item = bool>,
{
    type Item = Option<T>;

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        let value = self.values.next();
        let is_valid = self.validity.next();
        is_valid
            .zip(value)
            .map(|(is_valid, value)| is_valid.then(|| value))
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        self.values.size_hint()
    }

    #[inline]
    fn nth(&mut self, n: usize) -> Option<Self::Item> {
        let value = self.values.nth(n);
        let is_valid = self.validity.nth(n);
        is_valid
            .zip(value)
            .map(|(is_valid, value)| is_valid.then(|| value))
    }

    #[inline]
    fn fold<B, F>(self, init: B, mut f: F) -> B
    where
        F: FnMut(B, Self::Item) -> B,
    {
        let mut values = self.values;
        self.validity
            .fold(init, |acc, is_valid| match values.next() {
                Some(value) => f(acc, is_valid.then_some(value)),
                None => acc,
            })
    }
}

impl<T, I, V> DoubleEndedIterator for ZipValidityIter<T, I, V>
where
    I: DoubleEndedIterator<Item = T>,
    V: DoubleEndedIterator<Item = bool>,
{
    #[inline]
    fn next_back(&mut self) -> Option<Self::Item> {
        let value = self.values.next_back();
        let is_valid = self.validity.next_back();
        is_valid
            .zip(value)
            .map(|(is_valid, value)| is_valid.then(|| value))
    }
}

unsafe impl<T, I, V> TrustedLen for ZipValidityIter<T, I, V>
where
    I: TrustedLen<Item = T>,
    V: TrustedLen<Item = bool>,
{
}

impl<T, I, V> ExactSizeIterator for ZipValidityIter<T, I, V>
where
    I: ExactSizeIterator<Item = T>,
    V: ExactSizeIterator<Item = bool>,
{
}

/// An [`Iterator`] over [`Option<T>`]
/// This enum can be used in two distinct ways:
/// * as an iterator, via `Iterator::next`
/// * as an enum of two iterators, via `match self`
///
/// The latter allows specializing to when there are no nulls
#[derive(Debug, Clone)]
pub enum ZipValidity<T, I, V>
where
    I: Iterator<Item = T>,
    V: Iterator<Item = bool>,
{
    /// There are no null values
    Required(I),
    /// There are null values
    Optional(ZipValidityIter<T, I, V>),
}

impl<T, I, V> ZipValidity<T, I, V>
where
    I: Iterator<Item = T>,
    V: Iterator<Item = bool>,
{
    /// Returns a new [`ZipValidity`]
    pub fn new(values: I, validity: Option<V>) -> Self {
        match validity {
            Some(validity) => Self::Optional(ZipValidityIter::new(values, validity)),
            _ => Self::Required(values),
        }
    }
}

impl<'a, T, I> ZipValidity<T, I, BitmapIter<'a>>
where
    I: Iterator<Item = T>,
{
    /// Returns a new [`ZipValidity`] and drops the `validity` if all values
    /// are valid.
    pub fn new_with_validity(values: I, validity: Option<&'a Bitmap>) -> Self {
        // only if the validity has nulls we take the optional branch.
        match validity.and_then(|validity| (validity.unset_bits() > 0).then(|| validity.iter())) {
            Some(validity) => Self::Optional(ZipValidityIter::new(values, validity)),
            _ => Self::Required(values),
        }
    }
}

impl<T, I, V> Iterator for ZipValidity<T, I, V>
where
    I: Iterator<Item = T>,
    V: Iterator<Item = bool>,
{
    type Item = Option<T>;

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        match self {
            Self::Required(values) => values.next().map(Some),
            Self::Optional(zipped) => zipped.next(),
        }
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        match self {
            Self::Required(values) => values.size_hint(),
            Self::Optional(zipped) => zipped.size_hint(),
        }
    }

    #[inline]
    fn nth(&mut self, n: usize) -> Option<Self::Item> {
        match self {
            Self::Required(values) => values.nth(n).map(Some),
            Self::Optional(zipped) => zipped.nth(n),
        }
    }

    #[inline]
    fn fold<B, F>(self, init: B, mut f: F) -> B
    where
        F: FnMut(B, Self::Item) -> B,
    {
        match self {
            Self::Required(values) => values.fold(init, |acc, value| f(acc, Some(value))),
            Self::Optional(zipped) => zipped.fold(init, f),
        }
    }
}

impl<T, I, V> DoubleEndedIterator for ZipValidity<T, I, V>
where
    I: DoubleEndedIterator<Item = T>,
    V: DoubleEndedIterator<Item = bool>,
{
    #[inline]
    fn next_back(&mut self) -> Option<Self::Item> {
        match self {
            Self::Required(values) => values.next_back().map(Some),
            Self::Optional(zipped) => zipped.next_back(),
        }
    }

    #[inline]
    fn rfold<B, F>(self, init: B, mut f: F) -> B
    where
        F: FnMut(B, Self::Item) -> B,
    {
        match self {
            Self::Required(values) => values.rfold(init, |acc, value| f(acc, Some(value))),
            Self::Optional(zipped) => zipped.rfold(init, f),
        }
    }
}

impl<T, I, V> ExactSizeIterator for ZipValidity<T, I, V>
where
    I: ExactSizeIterator<Item = T>,
    V: ExactSizeIterator<Item = bool>,
{
}

unsafe impl<T, I, V> TrustedLen for ZipValidity<T, I, V>
where
    I: TrustedLen<Item = T>,
    V: TrustedLen<Item = bool>,
{
}

impl<T, I, V> ZipValidity<T, I, V>
where
    I: Iterator<Item = T>,
    V: Iterator<Item = bool>,
{
    /// Unwrap into an iterator that has no null values.
    pub fn unwrap_required(self) -> I {
        match self {
            ZipValidity::Required(i) => i,
            _ => panic!("Could not 'unwrap_required'. 'ZipValidity' iterator has nulls."),
        }
    }

    /// Unwrap into an iterator that has null values.
    pub fn unwrap_optional(self) -> ZipValidityIter<T, I, V> {
        match self {
            ZipValidity::Optional(i) => i,
            _ => panic!("Could not 'unwrap_optional'. 'ZipValidity' iterator has no nulls."),
        }
    }
}

```

### Core Architecture Module: `crates/polars-arrow/src/compute/utils.rs`
```
use std::borrow::Borrow;
use std::ops::{BitAnd, BitOr};

use polars_error::{PolarsResult, polars_ensure};

use crate::array::Array;
use crate::bitmap::{Bitmap, and_not, push_bitchunk, ternary};

pub fn combine_validities_and3(
    opt1: Option<&Bitmap>,
    opt2: Option<&Bitmap>,
    opt3: Option<&Bitmap>,
) -> Option<Bitmap> {
    match (opt1, opt2, opt3) {
        (Some(a), Some(b), Some(c)) => Some(ternary(a, b, c, |x, y, z| x & y & z)),
        (Some(a), Some(b), None) => Some(a.bitand(b)),
        (Some(a), None, Some(c)) => Some(a.bitand(c)),
        (None, Some(b), Some(c)) => Some(b.bitand(c)),
        (Some(a), None, None) => Some(a.clone()),
        (None, Some(b), None) => Some(b.clone()),
        (None, None, Some(c)) => Some(c.clone()),
        (None, None, None) => None,
    }
}

pub fn combine_validities_and(opt_l: Option<&Bitmap>, opt_r: Option<&Bitmap>) -> Option<Bitmap> {
    match (opt_l, opt_r) {
        (Some(l), Some(r)) => Some(l.bitand(r)),
        (None, Some(r)) => Some(r.clone()),
        (Some(l), None) => Some(l.clone()),
        (None, None) => None,
    }
}

pub fn combine_validities_or(opt_l: Option<&Bitmap>, opt_r: Option<&Bitmap>) -> Option<Bitmap> {
    match (opt_l, opt_r) {
        (Some(l), Some(r)) => Some(l.bitor(r)),
        _ => None,
    }
}

pub fn combine_validities_and_not(
    opt_l: Option<&Bitmap>,
    opt_r: Option<&Bitmap>,
) -> Option<Bitmap> {
    match (opt_l, opt_r) {
        (Some(l), Some(r)) => Some(and_not(l, r)),
        (None, Some(r)) => Some(!r),
        (Some(l), None) => Some(l.clone()),
        (None, None) => None,
    }
}

pub fn combine_validities_and_many<B: Borrow<Bitmap>>(bitmaps: &[Option<B>]) -> Option<Bitmap> {
    let mut bitmaps = bitmaps
        .iter()
        .flatten()
        .map(|b| b.borrow())
        .collect::<Vec<_>>();

    match bitmaps.len() {
        0 => None,
        1 => bitmaps.pop().cloned(),
        2 => combine_validities_and(bitmaps.pop(), bitmaps.pop()),
        3 => combine_validities_and3(bitmaps.pop(), bitmaps.pop(), bitmaps.pop()),
        _ => {
            let mut iterators = bitmaps
                .iter()
                .map(|v| v.fast_iter_u64())
                .collect::<Vec<_>>();
            let mut buffer = Vec::with_capacity(iterators.first().unwrap().size_hint().0 + 2);

            'rows: loop {
                // All ones so as identity for & operation
                let mut out = u64::MAX;
                for iter in iterators.iter_mut() {
                    if let Some(v) = iter.next() {
                        out &= v
                    } else {
                        break 'rows;
                    }
                }
                push_bitchunk(&mut buffer, out);
            }

            // All ones so as identity for & operation
            let mut out = [u64::MAX, u64::MAX];
            let mut len = 0;
            for iter in iterators.into_iter() {
                let (rem, rem_len) = iter.remainder();
                len = rem_len;

                for (out, rem) in out.iter_mut().zip(rem) {
                    *out &= rem;
                }
            }
            push_bitchunk(&mut buffer, out[0]);
            if len > 64 {
                push_bitchunk(&mut buffer, out[1]);
            }
            let bitmap = Bitmap::from_u8_vec(buffer, bitmaps[0].len());
            if bitmap.unset_bits() == 0 {
                None
            } else {
                Some(bitmap)
            }
        },
    }
}

// Errors iff the two arrays have a different length.
#[inline]
pub fn check_same_len(lhs: &dyn Array, rhs: &dyn Array) -> PolarsResult<()> {
    polars_ensure!(lhs.len() == rhs.len(), ComputeError:
            "arrays must have the same length"
    );
    Ok(())
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #31762** (2026-12-24): **Streaming `over` uses quadratic memory with `implode(maintain_order=False)`**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import resource  import polars as pl  maintain_order = False  # with True, the peak memory increases by only ~15 MiB n, groups = 40_000, 10  lf = pl.LazyFrame({"x": pl.repeat(1.0, n, eager=True)}).with_columns(g=pl.int_range(n) % groups) query = lf.select(pl.col("x").implode(maintain_order=maintain_order).list.sum().over("g"))  before = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss query.collect(engine="streaming") after = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss print(pl.__version__, (after - before) // 1024, "MiB") ```   ### Log output  ```shell  ```  ### Issue description  Increase of the peak memory for a column of 40,000 `Float64` values (0.3 MB), on Linux with 16 threads:  | Polars | `maintain_order=True` | `maintain_order=False` | |---|---:|---:| | 1.39.3 | 13 MiB | 13 MiB | | 1.40.0 | 13 MiB | ~2,900 MiB | | 1.44.2 | 12 MiB | ~3,000 MiB | | 2.2.0 | 15 MiB | 1,242 MiB |  Doubling `n` in the example roughly quadruples the increase (Polars 2.2.0, `maintain_order=False`):  | `n` | 10,000 | 20,000 | 40,000 | 80,000 | |---|---:|---:|---:|---:| | Increase | 93 MiB | 324 MiB | 1,241 MiB | 4,908 MiB |  Parallelism is not the cause: on 2.2.0, the increase is practically the same with `POLARS_MAX_THREADS=1`.  Only the streaming engine is affec

- **Issue #31713** (2026-12-22): **Float32/Float16 group_by sum loses a large part of the total in large groups**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import numpy as np import polars as pl  print("polars", pl.__version__, "threads", pl.thread_pool_size()) rng = np.random.default_rng(0) columns = {     "float32 ones": np.ones(20_000_000, np.float32),     "float32 prices": np.round(rng.uniform(1, 100, 10_000_000), 2).astype(np.float32),     "float16 ones": np.ones(5_000, np.float16), } for name, x in columns.items():     df = pl.DataFrame({"g": np.zeros(len(x), np.int32), "x": x})     print(         f"{name:14s}  exact {x.astype(np.float64).sum():.1f}"         f"  Series.sum() {df['x'].sum():.1f}"         f"  group_by sum {df.group_by('g').agg(pl.col('x').sum()).item(0, 'x'):.1f}"     ) ```  Run as `for t in 1 2 8; do POLARS_MAX_THREADS=$t python repro.py; done`:  ``` polars 2.2.0 threads 1 float32 ones    exact 20000000.0  Series.sum() 20000000.0  group_by sum 16777216.0 float32 prices  exact 504928879.5  Series.sum() 504928896.0  group_by sum 504284896.0 float16 ones    exact 5000.0  Series.sum() 5000.0  group_by sum 2048.0 polars 2.2.0 threads 2 float32 ones    exact 20000000.0  Series.sum() 20000000.0  group_by sum 20000000.0 float32 prices  exact 504928879.5  Series.sum() 504928896.0  group_by sum 504373696.0 float16 ones    exact 5000.0  Series.sum() 5000.0  group_by sum 4096.0 polars 2.2.0 threads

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

### Incident Patch 1: `d39290f0` (2026-12-26)
**Commit Message**: fix: Various fixes to parallel hashmap (#31841)

**File**: `crates/polars-utils/src/parma/raw/mod.rs` (modified, +116/-88)
```diff
@@ -1,6 +1,6 @@
 use std::alloc::Layout;
 use std::marker::PhantomData;
-use std::mem::MaybeUninit;
+use std::mem::{DropGuard, MaybeUninit};
 use std::ptr::without_provenance_mut;
 use std::sync::atomic::{AtomicPtr, AtomicUsize, Ordering};
 use std::sync::{Condvar, Mutex, MutexGuard, RwLock};
@@ -161,17 +161,17 @@ impl<K: ?Sized, V> AllocHeader<K, V> {
 
 // A pointer to an entry in the table must be in one of three states:
 //     0               = unclaimed entry
-//     p               = claimed entry
-//     usize::MAX      = claimed entry, now deleted
+//     p               = claimed entry, possibly deleted (see DELETE_BIT)
+//     usize::MAX      = claimed entry, now removed
 // The only valid transitions are those which move down the above list.
 const UNCLAIMED: usize = 0;
 const DELETED: usize = usize::MAX;
 
 // The state field inside an entry is determined by the bottom three bits.
-// If the DELETE_BIT is set then the entry is considered to be deleted and the
-// upper bits contain the next pointer in the freelist. For this reason entries
-// have to be aligned to at least 8 bytes. Otherwise, the top bits contain
-// the hash.
+// If the DELETE_BIT is set then the entry is considered to be deleted and, once
+// it is in the freelist, the upper bits contain the next pointer. For this
+// reason entries have to be aligned to at least 8 bytes. Otherwise, the top bits
+// contain the hash.
 const INIT_BIT: usize = 0b001;
 const WAIT_BIT: usize = 0b010;
 const DELETE_BIT: usize = 0b100;
@@ -218,10 +218,11 @@ impl<K: Key + ?Sized, V> EntryHeader<K, V> {
             if p.is_null() {
                 std::alloc::handle_alloc_error(layout);
             }
+            let p = DropGuard::new(p, |p| std::alloc::dealloc(p.cast(), layout));
             let state = without_provenance_mut(hash & !(INIT_BIT | WAIT_BIT | DELETE_BIT));
-            Self::state_ptr(p).write(AtomicPtr::new(state));
-            key.init(Self::key_ptr(p));
-            p
+            Self::state_ptr(*p).write(AtomicPtr::new(state));
+            key.init(Self::key_ptr(*p));
+            DropGuard::dismiss(p)
         }
     }
 
@@ -377,6 +378,11 @@ impl<K: Key + ?Sized, V> RawTable<K, V> {
                     if state.addr() & DELETE_BIT == 0 {
                         Self::insert_uniq_entry_exclusive(alloc, state.addr(), entry_ptr);
                         entries_reinserted += 1;
+                    } else {
+                        // Left behind by a failed insert.
+                        let old_head = self.freelist_head.swap(entry_ptr, Ordering::AcqRel);
+                        (*EntryHeader::state_ptr(entry_ptr))
+                            .store(old_head.map_addr(|a| a | DELETE_BIT), Ordering::Release);
                     }
                 }
             }
@@ -400,7 +406,6 @@ impl<K: Key + ?Sized, V> RawTable<K, V> {
         &self,
         hash: usize,
         header: &AllocHeader<K, V>,
-        entry: &AtomicPtr<EntryHeader<K, V>>,
         new_entry_ptr: *mut EntryHeader<K, V>,
         val_f: impl FnOnce(&K) -> Result<V, E>,
     ) -> Result<*mut EntryHeader<K, V>, E> {
@@ -414,9 +419,9 @@ impl<K: Key + ?Sized, V> RawTable<K, V> {
             let state = &*EntryHeader::state_ptr(new_entry_ptr);
             let old_state;
             if !matches!(r, Ok(Ok(_))) {
-                let old_head = self.freelist_head.swap(new_entry_ptr, Ordering::AcqRel);
-                old_state = state.swap(old_head.map_addr(|a| a | DELETE_BIT), Ordering::Release);
-                entry.store(without_provenance_mut(DELETED), Ordering::Relaxed);
+                // The entry may have been rehashed into a newer table meanwhile, so leave it for
+                // the next rehash to move to the freelist, or for `drop` to free.
+                old_state = state.swap(without_provenance_mut(DELETE_BIT), Ordering::Release);
                 header.num_deletions.fetch_add(1, Ordering::Release);
             } else {
                 old_state = state.swap(
@@ -494,97 +499,114 @@ impl<K: Key + ?Sized, V> RawTable<K, V> {
 
     fn try_find_or_insert_impl<E>(
         &self,
-        orig_probe_alloc: *mut AllocHeader<K, V>,
+        mut orig_probe_alloc: *mut AllocHeader<K, V>,
         mut prober: Prober,
         hash: usize,
         key: &K,
         val_f: impl FnOnce(&K) -> Result<V, E>,
         mut eq: impl FnMut(&K) -> bool,
     ) -> Result<*mut EntryHeader<K, V>, E> {
         unsafe {
-            let new_entry_ptr = EntryHeader::<K, V>::new(hash, key);
-
-            let alloc = self.start_insert_attempt();
-            if alloc != orig_probe_alloc {
-                prober = Prober::new(hash);
-            }
-
-            let header = &*alloc;
-            let tags = header.tags(alloc);
-            let entries = header.entries(alloc);
-            let group_mask = TagGroup::idx_mask(header.num_entries);
-            let mut needle = TagGroup::all_occupied(hash);
+            let new_entry = DropGuard::new(Entry
```

**File**: `crates/polars-utils/src/parma/raw/probe.rs` (modified, +3/-1)
```diff
@@ -81,7 +81,9 @@ impl TagGroup {
     pub fn matches(&mut self, other: &mut TagGroup) -> TagMatches {
         let self_tags = *self.0.get_mut();
         let other_tags = *other.0.get_mut();
-        TagMatches(((self_tags ^ other_tags).wrapping_sub(repeat(1))) & !self_tags & repeat(0x80))
+        // Masking out the top bits prevents borrows between tags, which would give false matches.
+        let diff = (self_tags ^ other_tags) & repeat(0x7f);
+        TagMatches((repeat(0x80) - diff) & !self_tags & repeat(0x80))
     }
 }
 
```

---

### Incident Patch 2: `dd451077` (2026-12-25)
**Commit Message**: fix: Keep the list of a SQL UNNEST join readable by its qualified name (#31836)

**File**: `crates/polars-sql/src/binder.rs` (modified, +1/-1)
```diff
@@ -60,7 +60,7 @@ use crate::{SQLContext, dyn_visit};
 
 /// `name` with a part that is random for each process, so that a statement can't have the same
 /// name.
-fn internal_name(name: &str) -> String {
+pub(crate) fn internal_name(name: &str) -> String {
     static TOKEN: LazyLock<u64> = LazyLock::new(|| RandomState::new().hash_one(0));
     format!("{name}_{:016x}", *TOKEN)
 }
```

**File**: `crates/polars-sql/src/context.rs` (modified, +112/-43)
```diff
@@ -1,7 +1,7 @@
 use std::borrow::Cow;
 use std::ops::{ControlFlow, Deref};
 use std::sync::atomic::{AtomicU64, Ordering};
-use std::sync::{Arc, Mutex, OnceLock, RwLock};
+use std::sync::{Arc, LazyLock, Mutex, OnceLock, RwLock};
 
 use chrono::{NaiveDateTime, SubsecRound};
 use polars_core::prelude::*;
@@ -47,7 +47,7 @@ use crate::action::{
     AddRows, CatalogAction, Change, ContextChange, ContextEdit, SqlAction, TableContents,
     TableEdit, Target,
 };
-use crate::binder::{is_outer_name, join_suffix};
+use crate::binder::{internal_name, is_outer_name, join_suffix};
 use crate::catalog::{
     CallArg, CallParts, CatalogAlter, CatalogNamespace, CatalogRead, CatalogRegistry,
     CatalogSpellings, CatalogStatement, CatalogTable, CurrentCatalog, MergeClausePlan, MergePlan,
@@ -3509,9 +3509,13 @@ impl SQLContext {
 
     /// Process UNNEST as a lateral operation when it contains column references
     /// (handles `CROSS JOIN UNNEST(col) AS name` by exploding the referenced col).
+    ///
+    /// The values take the place of the list for `*` and unqualified names; `left_relations`
+    /// read their list under a hidden name.
     fn process_unnest_lateral(
-        &self,
-        lf: LazyFrame,
+        &mut self,
+        mut lf: LazyFrame,
+        left_relations: &[String],
         alias: &Option<TableAlias>,
         array_exprs: &[SQLExpr],
         with_offset: bool,
@@ -3522,18 +3526,25 @@ impl SQLContext {
             .ok_or_else(|| polars_err!(SQLSyntax: "UNNEST table must have an alias"))?;
         polars_ensure!(!with_offset, SQLInterface: "UNNEST tables do not support WITH OFFSET; use WITH ORDINALITY");
 
-        let (mut explode_cols, mut rename_from, mut rename_to) = (
-            Vec::with_capacity(array_exprs.len()),
-            Vec::with_capacity(array_exprs.len()),
-            Vec::with_capacity(array_exprs.len()),
-        );
-        let is_single_col = array_exprs.len() == 1;
-
+        let item_name = alias.name.value.as_str();
+        let schema = self.get_frame_schema(&mut lf)?;
+        // The columns of `lf` to explode, and the names of their values.
+        let mut lists: Vec<PlSmallStr> = Vec::with_capacity(array_exprs.len() + 1);
+        let mut names: Vec<PlSmallStr> = Vec::with_capacity(array_exprs.len() + 1);
+        let mut new_columns = Vec::new();
         for (i, arr_expr) in array_exprs.iter().enumerate() {
-            let col_name = match arr_expr {
-                SQLExpr::Identifier(ident) => PlSmallStr::from_str(&ident.value),
+            let (mut list, name) = match arr_expr {
+                SQLExpr::Identifier(ident) => (PlSmallStr::from_str(&ident.value), &ident.value),
                 SQLExpr::CompoundIdentifier(parts) => {
-                    PlSmallStr::from_str(&parts.last().unwrap().value)
+                    let exprs = resolve_compound_identifier(self, parts, Some(&schema))?;
+                    match exprs.as_slice() {
+                        [expr] if let Expr::Column(list) = strip_outer_alias(expr) => {
+                            (list, &parts.last().unwrap().value)
+                        },
+                        _ => polars_bail!(
+                            SQLInterface: "CROSS JOIN UNNEST of a struct field is not supported, found `{}`", arr_expr
+                        ),
+                    }
                 },
                 SQLExpr::Array(_) => polars_bail!(
                     SQLInterface: "CROSS JOIN UNNEST with both literal arrays and column references is not supported"
@@ -3543,54 +3554,104 @@ impl SQLContext {
                 ),
             };
             // alias: column name from "AS t(col)", or table alias
-            if let Some(name) = alias
+            let name = alias
                 .columns
                 .get(i)
                 .map(|c| c.name.value.as_str())
-                .or_else(|| is_single_col.then_some(alias.name.value.as_str()))
-                .filter(|name| !name.is_empty() && *name != col_name.as_str())
-            {
-                rename_from.push(col_name.clone());
-                rename_to.push(PlSmallStr::from_str(name));
+                .or_else(|| (array_exprs.len() == 1).then_some(item_name))
+                .filter(|name| !name.is_empty())
+                .unwrap_or(name);
+            // Each value needs its own column to explode.
+            if lists.contains(&list) {
+                let repeated = unique_column_name();
+                new_columns.push(col(list).alias(repeated.clone()));
+                list = repeated;
+            }
+            lists.push(list);
+            names.push(PlSmallStr::from_str(name));
+        }
+
+        for list in &lists {
+            let mut hidden = None;
+            for relation in left_relations {
+                let Some(mut relation_lf) = self.get_relation_frame(relation)? else {
+                    continue;
+                };
+                for column in self.get_frame_schema(&mut relation_lf)?.iter_
```

**File**: `crates/polars-sql/src/functions.rs` (modified, +3/-3)
```diff
@@ -38,7 +38,7 @@ use sqlparser::ast::{
 };
 use sqlparser::tokenizer::Span;
 
-use crate::context::{is_correlated_result_col, is_using_left_key};
+use crate::context::{is_correlated_result_col, is_hidden_from_column};
 use crate::datetime_template::{ParseFormat, format_with_template, parse_format};
 use crate::group_context::{
     ValueOverNoRows, has_marked_aggregate, is_marked_aggregate, mark_aggregate,
@@ -2637,7 +2637,7 @@ impl SQLFunctionVisitor<'_> {
                                 .iter_names()
                                 .filter(|name| {
                                     rx.is_match(name)
-                                        && !is_using_left_key(name)
+                                        && !is_hidden_from_column(name)
                                         && !is_correlated_result_col(name)
                                 })
                                 .cloned()
@@ -2656,7 +2656,7 @@ impl SQLFunctionVisitor<'_> {
                         let hidden: Vec<PlSmallStr> = active_schema
                             .iter()
                             .flat_map(|schema| schema.iter_names())
-                            .filter(|name| is_using_left_key(name) || is_correlated_result_col(name))
+                            .filter(|name| is_hidden_from_column(name) || is_correlated_result_col(name))
                             .cloned()
                             .collect();
                         Ok(match hidden.is_empty() {
```

**File**: `crates/polars-sql/src/sql_visitors.rs` (modified, +4/-3)
```diff
@@ -14,7 +14,7 @@ use sqlparser::ast::{
 use sqlparser::keywords::ALL_KEYWORDS;
 
 use crate::catalog::CatalogSpellings;
-use crate::context::{RelationName, is_using_left_key, match_qualifier, object_name_to_string};
+use crate::context::{RelationName, is_hidden_from_column, match_qualifier, object_name_to_string};
 use crate::dyn_visit::{self, visit_expressions};
 use crate::subquery::is_correlated_subquery;
 use crate::subquery_pull_up::expr_subquery;
@@ -277,8 +277,9 @@ pub(crate) fn check_ambiguous_column(
     let mut tables: Vec<_> = joined_aliases
         .iter()
         .filter(|(t, cols)| {
-            // A hidden USING key is the relation's own column.
-            cols.get(col).is_some_and(|name| !is_using_left_key(name))
+            // A hidden column is the relation's own.
+            cols.get(col)
+                .is_some_and(|name| !is_hidden_from_column(name))
                 && !using_cols.iter().any(|(ut, uc)| ut == *t && uc == col)
         })
         .map(|(t, _)| t.as_str())
```

**File**: `crates/polars-sql/src/subquery_outer_select.rs` (modified, +3/-2)
```diff
@@ -33,7 +33,8 @@ use sqlparser::ast::{
 
 use crate::SQLContext;
 use crate::context::{
-    RelationName, combine_conditions, is_correlated_result_col, is_using_left_key, match_qualifier,
+    RelationName, combine_conditions, is_correlated_result_col, is_hidden_from_column,
+    match_qualifier,
 };
 use crate::dyn_visit::{self, visit_expressions};
 use crate::functions::PolarsSQLFunctions;
@@ -373,7 +374,7 @@ impl SQLContext {
         let wildcard_items: Vec<(&str, SQLExpr)> = if is_wildcard {
             schema
                 .iter_names()
-                .filter(|name| !is_correlated_result_col(name) && !is_using_left_key(name))
+                .filter(|name| !is_correlated_result_col(name) && !is_hidden_from_column(name))
                 .map(|name| {
                     (
                         name.as_str(),
```

**File**: `py-polars/tests/unit/sql/test_unnest.py` (modified, +114/-1)
```diff
@@ -1,14 +1,18 @@
 from __future__ import annotations
 
 from decimal import Decimal as D
+from typing import TYPE_CHECKING, Any
 
 import pytest
 
 import polars as pl
-from polars.exceptions import SQLInterfaceError, SQLSyntaxError
+from polars.exceptions import DuplicateError, SQLInterfaceError, SQLSyntaxError
 from polars.testing import assert_frame_equal
 from tests.unit.sql.asserts import assert_sql_matches
 
+if TYPE_CHECKING:
+    from polars._typing import EngineType
+
 # ---------------------------------------------------------------------------------
 # NOTE: 'UNNEST' is available as both a table function and a select-level function
 # ---------------------------------------------------------------------------------
@@ -230,3 +234,112 @@ def test_unnest_with_ordinality() -> None:
     assert df.sql(query).rows() == [(1, 1), (2, 2)]
     with pytest.raises(SQLInterfaceError, match="is a column already"):
         df.sql("SELECT * FROM self CROSS JOIN UNNEST(xs) WITH ORDINALITY AS u(x)")
+
+
+@pytest.mark.parametrize(
+    ("query", "expected"),
+    [
+        (
+            "SELECT COUNT(DISTINCT k.a) FROM t k CROSS JOIN UNNEST(k.a) AS u(a)",
+            [(2,)],
+        ),
+        (
+            "SELECT k.a, u.a FROM t k CROSS JOIN UNNEST(k.a) AS u(a)",
+            [([1, 2], 1), ([1, 2], 2), ([2, 3], 2), ([2, 3], 3)],
+        ),
+        (
+            "SELECT k.a, u.x FROM t k CROSS JOIN UNNEST(k.a) AS u(x) WHERE u.x = k.id",
+            [([1, 2], 1), ([2, 3], 2)],
+        ),
+        (
+            "SELECT k.* FROM t k CROSS JOIN UNNEST(k.a) AS u(a) WHERE a = 1",
+            [(1, [1, 2], [7])],
+        ),
+        (
+            "SELECT k.a, SUM(u.a) FROM t k CROSS JOIN UNNEST(k.a) AS u(a) GROUP BY k.a",
+            [([1, 2], 3), ([2, 3], 5)],
+        ),
+        # A name that another column has.
+        (
+            "SELECT k.id, u.id FROM t k CROSS JOIN UNNEST(k.a) AS u(id)",
+            [(1, 1), (1, 2), (2, 2), (2, 3)],
+        ),
+        # The same list twice, and the list of another relation.
+        (
+            """
+            SELECT k.a, u.a, w.a FROM t k CROSS JOIN UNNEST(k.a) AS u(a)
+            CROSS JOIN UNNEST(k.a) AS w(a) WHERE u.a < w.a
+            """,
+            [([1, 2], 1, 2), ([2, 3], 2, 3)],
+        ),
+        (
+            """
+            SELECT k.a, p.a, u.a FROM t k JOIN p ON k.id = p.id
+            CROSS JOIN UNNEST(p.a) AS u(a)
+            """,
+            [([1, 2], [4], 4), ([2, 3], [5, 6], 5), ([2, 3], [5, 6], 6)],
+        ),
+        (
+            "SELECT k.a, p.a, u.a FROM t k JOIN p USING (id) CROSS JOIN UNNEST(k.b) AS u(a)",
+            [([1, 2], [4], 7), ([2, 3], [5, 6], 8)],
+        ),
+        # The same list twice in one UNNEST.
+        (
+            "SELECT u.id, u.x, k.a FROM t k CROSS JOIN UNNEST(k.a, k.a) AS u(id, x)",
+            [(1, 1, [1, 2]), (2, 2, [1, 2]), (2, 2, [2, 3]), (3, 3, [2, 3])],
+        ),
+        (
+            """
+            SELECT x, y, z, n FROM t k
+            CROSS JOIN UNNEST(a, k.a, a) WITH ORDINALITY AS u(x, y, z, n)
+            """,
+            [(1, 1, 1, 1), (2, 2, 2, 1), (2, 2, 2, 2), (3, 3, 3, 2)],
+        ),
+        # Read by a subquery.
+        (
+            """
+            SELECT k.id, (SELECT COUNT(*) FROM p WHERE p.id = u.a) AS n,
+                   (SELECT COUNT(*) FROM t j WHERE j.a = k.a) AS m
+            FROM t k CROSS JOIN UNNEST(k.a) AS u(a)
+            """,
+            [(1, 1, 1), (1, 1, 1), (2, 0, 1), (2, 1, 1)],
+        ),
+    ],
+)
+@pytest.mark.parametrize("engine", ["in-memory", "streaming"])
+def test_unnest_qualified_columns(
+    query: str, expected: list[tuple[Any, ...]], engine: EngineType
+) -> None:
+    frames = {
+        "t": pl.LazyFrame({"id": [1, 2], "a": [[1, 2], [2, 3]], "b": [[7], [8]]}),
+        "p": pl.LazyFrame({"id": [1, 2], "a": [[4], [5, 6]]}),
+    }
+    result = pl.SQLContext(frames).execute(query).collect(engine=engine)
+    assert sorted(result.rows()) == expected
+
+
+def test_unnest_wildcard_and_struct_items() -> None:
+    df = pl.DataFrame({"id": [1], "s": [[{"k": 5}, {"k": 6}]]})
+    # The values take the place of the list in `*`.
+    res = df.sql("SELECT * FROM self CROSS JOIN UNNEST(self.s) AS s ORDER BY s.k")
+    assert res.rows() == [(1, {"k": 5}), (1, {"k": 6})]
+    res = df.sql("SELECT self.s, s.k FROM self CROSS JOIN UNNEST(self.s) AS s")
+    assert sorted(res["k"]) == [5, 6]
+    assert res["s"].to_list() == [[{"k": 5}, {"k": 6}]] * 2
+
+
+def test_unnest_repeated_list_without_column_names() -> None:
+    df = pl.DataFrame({"a": [[1, 2]]})
+    with pytest.raises(DuplicateError, match="column 'a' is duplicate"):
+        df.sql("SELECT * FROM self CROSS JOIN UNNEST(self.a, self.a) AS u")
+
+
+def test_wildcard_keeps_columns_named_like_hidden_ones() -> None:
+    df = pl.DataFrame({"__POLARS_HIDDEN_FROM_id": [7], "b": [8]})
+    assert df.sql("SELECT * FROM self").rows() == [(7, 8)]
+
+
+def test_unnest_ambi
```

---

### Incident Patch 3: `b10989c6` (2026-12-25)
**Commit Message**: fix: Read NULL for the omitted keys of grouping sets in correlated SQL subqueries (#31835)

**File**: `crates/polars-sql/src/context.rs` (modified, +25/-8)
```diff
@@ -6568,6 +6568,7 @@ impl SQLContext {
                 &query.order_by,
                 grouping.as_ref(),
                 &subquery_names,
+                &bindings,
             )?;
             // The remaining clauses run on the aggregated frame.
             self.group_scope.mark_whole_frame_windows = false;
@@ -9254,6 +9255,7 @@ impl SQLContext {
         order_by: &Option<OrderBy>,
         grouping: Option<&GroupingSets>,
         subquery_names: &PlHashSet<PlSmallStr>,
+        bindings: &SubqueryBindings,
     ) -> PolarsResult<(LazyFrame, Vec<PlSmallStr>, OutputAliases, Option<OrderBy>)> {
         // Ordinary grouping stores each computed key in a hidden column. The other
         // expressions read that column, as the key's output name can be taken by
@@ -9344,9 +9346,14 @@ impl SQLContext {
             projections
         };
 
+        let reduce_correlated_cols = |e| {
+            reduce_correlated_cols_in_group_context(e, &|e| {
+                grouping.is_some_and(|grouping| grouping.is_key(e))
+            })
+        };
         let projections: Vec<Expr> = projections
             .into_iter()
-            .map(reduce_correlated_cols_in_group_context)
+            .map(reduce_correlated_cols)
             .collect();
 
         // Note: HAVING is evaluated in the group context (`group_by().having(...)` for
@@ -9363,7 +9370,7 @@ impl SQLContext {
                 Some(_) => having_expr,
                 None => bind_stored_keys(having_expr, &stored_keys),
             };
-            reduce_correlated_cols_in_group_context(having_expr)
+            reduce_correlated_cols(having_expr)
         });
 
         // Resolve scalar subqueries in HAVING and the ORDER BY aggregates against the
@@ -9393,8 +9400,7 @@ impl SQLContext {
         let mut subquery_names = subquery_names.clone();
         subquery_names.extend(new_subquery_names);
 
-        extra_projections
-            .extend(qualify.map(|(name, e)| (name, reduce_correlated_cols_in_group_context(e))));
+        extra_projections.extend(qualify.map(|(name, e)| (name, reduce_correlated_cols(e))));
 
         // Note: remove the `group_by` keys as Polars adds those implicitly.
         let mut aliased_aggregations: PlHashMap<PlSmallStr, PlSmallStr> = PlHashMap::new();
@@ -9432,6 +9438,7 @@ impl SQLContext {
             whole_frame_partition: whole_frame_partition.as_ref(),
             subquery_names: &subquery_names,
             subqueries_after_aggregation: grouping.is_none() && group_by_keys.is_empty(),
+            correlated_after_aggregation: grouping.is_some_and(GroupingSets::omits_keys),
             subqueries_read_after: PlIndexSet::new(),
             aggregates: AggregateOutputs::with_capacity(projections.len()),
         };
@@ -9628,8 +9635,16 @@ impl SQLContext {
                     aggregation_projection.iter_mut(),
                     &schema_before,
                 )?;
-                let aggregated =
+                let mut aggregated =
                     grouping.aggregate(lf, &key_schema, &aggregation_projection, &agg_names)?;
+                if !splitter.subqueries_read_after.is_empty() {
+                    aggregated = self.lower_on_grouped_rows(
+                        aggregated,
+                        grouping.column_keys(&key_schema),
+                        &splitter.subqueries_read_after,
+                        bindings,
+                    )?;
+                }
                 match having {
                     Some(having) => aggregated.filter(having.cast(DataType::Boolean)),
                     None => aggregated,
@@ -10714,14 +10729,16 @@ pub(crate) fn strip_outer_alias(expr: &Expr) -> Expr {
 }
 
 /// Reduce decorrelated correlated-subquery columns, which hold one value per input row,
-/// to the single value they take within a group. An aggregate reads them per row.
-fn reduce_correlated_cols_in_group_context(expr: Expr) -> Expr {
+/// to the single value they take within a group. An aggregate reads them per row, and a group
+/// key has one value already.
+fn reduce_correlated_cols_in_group_context(expr: Expr, is_key: &dyn Fn(&Expr) -> bool) -> Expr {
     match expr {
+        e if is_key(&e) => e,
         Expr::Column(name) if is_correlated_result_col(&name) => Expr::Column(name).first(),
         e if is_marked_aggregate(&e) => e,
         e => e
             .map_children(
-                &mut |c, _| Ok(reduce_correlated_cols_in_group_context(c)),
+                &mut |c, _| Ok(reduce_correlated_cols_in_group_context(c, is_key)),
                 &mut (),
             )
             .unwrap(),
```

**File**: `crates/polars-sql/src/group_context.rs` (modified, +13/-5)
```diff
@@ -67,6 +67,9 @@ pub(crate) struct GroupContextSplitter<'a> {
     /// Without GROUP BY there is one aggregated row even when there is no input row, so
     /// only that row can hold its value.
     pub(crate) subqueries_after_aggregation: bool,
+    /// Whether a correlated subquery outside the aggregates is read from the aggregated rows.
+    /// The rows of a grouping set that omits a key it reads have NULL for that key.
+    pub(crate) correlated_after_aggregation: bool,
     /// The subqueries that are read from the aggregated rows.
     pub(crate) subqueries_read_after: PlIndexSet<PlSmallStr>,
     pub(crate) aggregates: AggregateOutputs,
@@ -83,11 +86,16 @@ impl GroupContextSplitter<'_> {
     /// The scalar subquery that `expr` reads from the aggregated rows.
     fn subquery_read_after<'e>(&self, expr: &'e Expr) -> Option<&'e PlSmallStr> {
         match expr {
-            Expr::Agg(AggExpr::First(inner)) if self.subqueries_after_aggregation => {
-                match inner.as_ref() {
-                    Expr::Column(name) if self.subquery_names.contains(name) => Some(name),
-                    _ => None,
-                }
+            Expr::Agg(AggExpr::First(inner)) => match inner.as_ref() {
+                Expr::Column(name)
+                    if (self.subqueries_after_aggregation
+                        && self.subquery_names.contains(name))
+                        || (self.correlated_after_aggregation
+                            && is_correlated_result_col(name)) =>
+                {
+                    Some(name)
+                },
+                _ => None,
             },
             _ => None,
         }
```

**File**: `crates/polars-sql/src/grouping_sets.rs` (modified, +31/-0)
```diff
@@ -236,6 +236,37 @@ impl GroupingSets {
             .collect()
     }
 
+    /// Whether a set omits a key, which is NULL in its rows.
+    pub(crate) fn omits_keys(&self) -> bool {
+        self.sets.iter().any(|set| set.len() < self.keys.len())
+    }
+
+    /// The keys that are input columns, each with the name of the column that holds its grouped
+    /// values.
+    pub(crate) fn column_keys<'a>(
+        &'a self,
+        key_schema: &'a Schema,
+    ) -> impl Iterator<Item = (&'a PlSmallStr, &'a PlSmallStr)> {
+        self.stripped_keys
+            .iter()
+            .zip(key_schema.iter_names())
+            .filter_map(|(mut key, name)| {
+                // A SELECT alias of a column that has the name of another one is a nested alias.
+                while let Expr::Alias(inner, _) = key {
+                    key = inner;
+                }
+                match key {
+                    Expr::Column(column) => Some((column, name)),
+                    _ => None,
+                }
+            })
+    }
+
+    /// Whether `expr` is a key.
+    pub(crate) fn is_key(&self, expr: &Expr) -> bool {
+        self.stripped_keys.contains(expr)
+    }
+
     /// The `GROUPING()` bits of a call within one set: an argument the set omits
     /// contributes a set bit, the last argument being the least significant.
     fn call_value(set: &[usize], args: &[usize]) -> i64 {
```

**File**: `crates/polars-sql/src/subquery.rs` (modified, +46/-0)
```diff
@@ -1188,6 +1188,52 @@ impl SQLContext {
         Ok((lowering.lf, rewritten))
     }
 
+    /// `lf`, the rows of the grouping sets, with the correlated subqueries `names` of `bindings`
+    /// evaluated for these rows. `keys` are the grouped columns, each with its name in `lf`.
+    pub(crate) fn lower_on_grouped_rows<'a>(
+        &mut self,
+        mut lf: LazyFrame,
+        keys: impl Iterator<Item = (&'a PlSmallStr, &'a PlSmallStr)>,
+        names: &PlIndexSet<PlSmallStr>,
+        bindings: &SubqueryBindings,
+    ) -> PolarsResult<LazyFrame> {
+        // The subqueries read the keys by their names in the FROM, which other columns may have.
+        let hidden: Vec<(PlSmallStr, PlSmallStr)> = self
+            .get_frame_schema(&mut lf)?
+            .iter_names()
+            .map(|name| (name.clone(), unique_column_name()))
+            .collect();
+        let columns: Vec<Expr> = hidden
+            .iter()
+            .map(|(name, hidden)| col(name.clone()).alias(hidden.clone()))
+            .chain(keys.map(|(column, name)| col(name.clone()).alias(column.clone())))
+            .collect();
+        let mut lf = lf.select(columns);
+        let schema = self.get_frame_schema(&mut lf)?;
+        let mut columns: Vec<Expr> = hidden
+            .into_iter()
+            .map(|(name, hidden)| col(hidden).alias(name))
+            .collect();
+        let mut lowering = CorrelatedLowering {
+            ctx: self,
+            lf,
+            outer_schema: &schema,
+            scope: LowerScope::ScalarAndPredicates,
+            bindings: &mut SubqueryBindings::new(),
+            join_tree: None,
+            query_depth: 0,
+            skips: Vec::new(),
+            changed: false,
+        };
+        for (subquery, kind, name) in bindings.iter().filter(|(_, _, name)| names.contains(name)) {
+            let Some(lowered) = lowering.lower(subquery, kind.clone())? else {
+                polars_bail!(SQLSyntax: "a subquery outside an aggregate can only read the GROUP BY keys of the query around it: {}", subquery);
+            };
+            columns.push(col(lowered).alias(name.clone()));
+        }
+        Ok(lowering.lf.select(columns))
+    }
+
     // Lower the correlated subqueries of a `JOIN ... ON` condition against the
     // input they read, one conjunct at a time, so that the condition reads
     // plain columns of the inputs. A conjunct that `correlated_join_side`
```

**File**: `py-polars/tests/unit/sql/test_grouping_sets.py` (modified, +93/-0)
```diff
@@ -845,3 +845,96 @@ def test_window_over_selected_aggregate() -> None:
         """,
         expected={"a": [1, 2, None], "m": [10, 30, 10], "w": [30, 30, 30]},
     )
+
+
+@pytest.fixture
+def outer_and_inner() -> dict[str, pl.LazyFrame]:
+    return {
+        "o": pl.LazyFrame({"v": [1, 1, 2, None], "w": [1, 2, 2, 5]}),
+        "i": pl.LazyFrame({"k": [1, 1, 2, 4], "g": [5, 6, 2, 1]}),
+    }
+
+
+@pytest.mark.parametrize(
+    ("item", "expected"),
+    [
+        # The rows for the keys 1, 2 and NULL, and the total row, whose key is NULL.
+        ("(SELECT COUNT(*) FROM i WHERE i.k = o.v)", [2, 1, 0, 0]),
+        ("(SELECT MAX(g) FROM i WHERE i.k = o.v)", [6, 2, None, None]),
+        ("(SELECT COUNT(*) FROM i WHERE i.k = o.v OR o.v IS NULL)", [2, 1, 4, 4]),
+        ("(SELECT g FROM i WHERE i.k >= o.v ORDER BY g LIMIT 1)", [1, 1, None, None]),
+        ("EXISTS (SELECT 1 FROM i WHERE i.k = o.v)", [True, True, False, False]),
+        ("NOT EXISTS (SELECT 1 FROM i WHERE i.k = o.v)", [False, False, True, True]),
+        ("v IN (SELECT k FROM i WHERE i.g > o.v)", [True, False, False, False]),
+        ("SUM(w) + (SELECT COUNT(*) FROM i WHERE i.k = o.v)", [5, 3, 5, 10]),
+        ("GROUPING(v) + (SELECT COUNT(*) FROM i WHERE i.k = o.v)", [2, 1, 0, 1]),
+        ("SUM((SELECT COUNT(*) FROM i WHERE i.k = o.v)) OVER ()", [3, 3, 3, 3]),
+        # An aggregate reads the subquery for each input row.
+        ("SUM((SELECT COUNT(*) FROM i WHERE i.k = o.v))", [4, 1, 0, 5]),
+        ("MAX((SELECT MAX(g) FROM i WHERE i.k = o.w))", [6, 2, None, 6]),
+    ],
+)
+def test_grouping_sets_correlated_subquery(
+    outer_and_inner: dict[str, pl.LazyFrame], item: str, expected: list[Any]
+) -> None:
+    assert_grouping_sets_matches(
+        outer_and_inner,
+        f"SELECT v, {item} AS r FROM o GROUP BY ROLLUP(v) ORDER BY GROUPING(v), v NULLS LAST",
+        expected={"v": [1, 2, None, None], "r": expected},
+        compare_with_duckdb=False,
+    )
+
+
+@pytest.mark.parametrize(
+    ("query", "expected"),
+    [
+        (
+            "SELECT v, w, (SELECT COUNT(*) FROM i WHERE k = o.v AND g > o.w) AS r FROM o GROUP BY CUBE(v, w)",
+            [(1, 1, 2), (1, 2, 2), (1, None, 0), (2, 2, 0), (2, None, 0), (None, 1, 0), (None, 2, 0), (None, 5, 0), (None, 5, 0), (None, None, 0), (None, None, 0)],
+        ),
+        (
+            "SELECT v, w, (SELECT COUNT(*) FROM i WHERE k = o.v) AS r FROM o GROUP BY GROUPING SETS ((v), (w))",
+            [(1, None, 2), (2, None, 1), (None, 1, 0), (None, 2, 0), (None, 5, 0), (None, None, 0)],
+        ),
+        (
+            "SELECT v, COUNT(*) AS n FROM o GROUP BY ROLLUP(v) HAVING NOT EXISTS (SELECT 1 FROM i WHERE k = o.v)",
+            [(None, 1), (None, 4)],
+        ),
+        # The total row of no input rows.
+        (
+            "SELECT v, COUNT(*) AS n, (SELECT COUNT(*) FROM i WHERE k = o.v) AS r FROM o WHERE v > 9 GROUP BY ROLLUP(v)",
+            [(None, 0, 0)],
+        ),
+        # The output names are those of other columns.
+        (
+            "SELECT v AS w, w AS v, (SELECT COUNT(*) FROM i WHERE k = o.v) AS r FROM o GROUP BY ROLLUP(o.v, o.w)",
+            [(1, 1, 2), (1, 2, 2), (1, None, 2), (2, 2, 1), (2, None, 1), (None, 5, 0), (None, None, 0), (None, None, 0)],
+        ),
+        (
+            "SELECT p.v AS a, (SELECT COUNT(*) FROM i WHERE k = p.v) AS r FROM o JOIN o p ON o.w = p.w GROUP BY ROLLUP(a)",
+            [(1, 2), (2, 1), (None, 0), (None, 0)],
+        ),
+        # The subquery is the key.
+        (
+            "SELECT (SELECT COUNT(*) FROM i WHERE k = o.v) AS r, COUNT(*) AS n FROM o GROUP BY ROLLUP(r)",
+            [(0, 1), (1, 1), (2, 2), (None, 4)],
+        ),
+    ],
+)  # fmt: skip
+@pytest.mark.parametrize("engine", ENGINES)
+def test_grouping_sets_correlated_subquery_rows(
+    outer_and_inner: dict[str, pl.LazyFrame],
+    query: str,
+    expected: list[tuple[Any, ...]],
+    engine: EngineType,
+) -> None:
+    result = pl.SQLContext(outer_and_inner).execute(query).collect(engine=engine)
+    assert sorted(result.rows(), key=repr) == sorted(expected, key=repr)
+
+
+def test_grouping_sets_correlated_subquery_ungrouped_column(
+    outer_and_inner: dict[str, pl.LazyFrame],
+) -> None:
+    query = "SELECT v, (SELECT COUNT(*) FROM i WHERE k = o.w) AS r FROM o GROUP BY ROLLUP(v)"
+    with pytest.raises(SQLSyntaxError, match="can only read the GROUP BY keys"):
+        pl.SQLContext(outer_and_inner).execute(query, eager=True)
```

#### Recent Merged Pull Requests:
- **PR #31841** (2026-12-26): fix: Various fixes to parallel hashmap (@orlp)
- **PR #31840** (closed): fix(rust): Validate logical dtypes of 'by' columns before physical conversion in join_asof (@Rushi873)
- **PR #31836** (2026-12-25): fix: Keep the list of a SQL UNNEST join readable by its qualified name (@ritchie46)
- **PR #31835** (2026-12-25): fix: Read NULL for the omitted keys of grouping sets in correlated SQL subqueries (@ritchie46)
- **PR #31827** (2026-12-25): fix: Draw separate RANDOM() values per outer row in correlated SQL subqueries and per group in aggregates (@ritchie46)
- **PR #31826** (2026-12-25): fix: Read a column in ORDER BY of nested SQL queries before an item that only Polars names after it (@ritchie46)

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

## X. Various fixes to parallel hashmap

**RULE**:
When implementing operations in `crates/polars-utils/src/parma/raw/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pola-rs/polars. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d39290f0`: Various fixes to parallel hashmap. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/polars-utils/src/parma/raw/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::mem::{DropGuard, MaybeUninit};
//     p               = claimed entry, possibly deleted (see DELETE_BIT)
//     usize::MAX      = claimed entry, now removed
// If the DELETE_BIT is set then the entry is considered to be deleted and, once
// it is in the freelist, the upper bits contain the next pointer. For this
// reason entries have to be aligned to at least 8 bytes. Otherwise, the top bits
// contain the hash.
            let p = DropGuard::new(p, |p| std::alloc::dealloc(p.cast(), layout));
            Self::state_ptr(*p).write(AtomicPtr::new(state));
            key.init(Self::key_ptr(*p));
            DropGuard::dismiss(p)
                    } else {
                        // Left behind by a failed insert.
                        let old_head = self.freelist_head.swap(entry_ptr, Ordering::AcqRel);
                        (*EntryHeader::state_ptr(entry_ptr))
                            .store(old_head.map_addr(|a| a | DELETE_BIT), Ordering::Release);
                // The entry may have been rehashed into a newer table meanwhile, so leave it for
                // the next rehash to move to the freelist, or for `drop` to free.
                old_state = state.swap
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::mem::MaybeUninit;
//     p               = claimed entry
//     usize::MAX      = claimed entry, now deleted
// If the DELETE_BIT is set then the entry is considered to be deleted and the
// upper bits contain the next pointer in the freelist. For this reason entries
// have to be aligned to at least 8 bytes. Otherwise, the top bits contain
// the hash.
            Self::state_ptr(p).write(AtomicPtr::new(state));
            key.init(Self::key_ptr(p));
            p
        entry: &AtomicPtr<EntryHeader<K, V>>,
                let old_head = self.freelist_head.swap(new_entry_ptr, Ordering::AcqRel);
                old_state = state.swap(old_head.map_addr(|a| a | DELETE_BIT), Ordering::Release);
                entry.store(without_provenance_mut(DELETED), Ordering::Relaxed);
        orig_probe_alloc: *mut AllocHeader<K, V>,
            let new_entry_ptr = EntryHeader::<K, V>::new(hash, key);

            let alloc = self.start_insert_attempt();
            if alloc != orig_probe_alloc {
                prober = Prober::new(hash);
            }

            let header = &*alloc;
            let tags = header.tags(alloc);
            let entries = header.entries(alloc);
     
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d39290f0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
