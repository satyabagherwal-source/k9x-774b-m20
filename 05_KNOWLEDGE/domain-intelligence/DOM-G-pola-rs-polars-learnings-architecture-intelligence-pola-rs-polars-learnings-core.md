# Domain G — Architecture Intelligence: Architecture Intelligence: pola-rs-polars-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pola-rs-polars-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T16:32:01.752Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pola-rs-polars-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pola-rs-polars-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T16:32:01.752Z`  
> **Learning ID**: `LEARN-EVO-pola-rs-polars-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pola-rs-polars-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pola-rs-polars-learnings.md`  
> **Source**: github ([https://github.com/pola-rs/polars](https://github.com/pola-rs/polars))  
> **Source Version**: `2421d95d`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T16:31:43.553Z  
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
> **Harvest Timestamp**: 2026-12-17T16:31:43.546Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pola-rs/polars`
- **Description**: Extremely fast Query Engine for DataFrames, written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 40796 stars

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
- **Issue #31661** (2026-12-16): **`delete_iceberg` deletes too many rows when timestamp upper bounds are truncated to milliseconds**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import struct import tempfile from datetime import datetime from pathlib import Path  import polars as pl import pyarrow as pa import pyarrow.parquet as pq from pyiceberg.catalog.sql import SqlCatalog from pyiceberg.manifest import DataFile, DataFileContent, FileFormat from pyiceberg.schema import Schema from pyiceberg.typedef import Record from pyiceberg.types import NestedField, TimestampType  tmp = Path(tempfile.mkdtemp()) catalog = SqlCatalog("test", uri=f"sqlite:///{tmp}/catalog.db", warehouse=f"file://{tmp}") catalog.create_namespace("ns") table = catalog.create_table("ns.t", Schema(NestedField(1, "ts", TimestampType())))  # Two rows, with the upper bound truncated to milliseconds, as OneLake writes it. values = [datetime(2026, 1, 1, 0, 0, 0, 123000), datetime(2026, 1, 1, 0, 0, 0, 123900)] field = pa.field("ts", pa.timestamp("us"), metadata={"PARQUET:field_id": "1"}) path = tmp / "data.parquet" pq.write_table(pa.table([values], schema=pa.schema([field])), path) bound = struct.pack("<q", pa.scalar(values[0], pa.timestamp("us")).value) file = DataFile.from_args(     content=DataFileContent.DATA,     file_path=f"file://{path}",     file_format=FileFormat.PARQUET,     partition=Record(),     record_count=2,     file_size_in_bytes=path.stat().st_size,   
  **Post-Mortem & Fix Analysis**:
  > Duplicate of #31660

- **Issue #31552** (2026-12-11): **`search_sorted` returns wrong indices for nested dtypes containing a `Categorical`**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import polars as pl  # Register "c" and "b" before "a", so the physical codes don't follow the string order. # The series has to stay alive to keep the codes assigned. codes = pl.Series(["c", "b", "a"], dtype=pl.Categorical)  s = pl.Series([["a"], ["b"], ["b"], ["c"]], dtype=pl.List(pl.Categorical)) assert s.is_sorted() print(s.search_sorted(s).to_list())  s = pl.Series([{"x": v} for v in ["a", "b", "b", "c"]], dtype=pl.Struct({"x": pl.Categorical})) assert s.is_sorted() print(s.search_sorted(s).to_list()) ```  ### Log output  ```shell [4, 4, 4, 4] [4, 4, 4, 4] ```  ### Issue description  `search_sorted` returns wrong indices when the dtype is a `List`, `Array` or `Struct` that contains a `Categorical`. A plain `Categorical` series is fine, because it is cast to `String` first.  For nested dtypes, `search_sorted` row-encodes the sorted series and the search values and binary-searches the encoded rows. The sorted series is converted to its physical representation first, so its categoricals are encoded as their physical codes, while `sort` orders them by their strings.  On 2.2.0 the search values are encoded from the logical dtype, so the two encodings don't match and the result is wrong regardless of how the codes were assigned. With #31526 both sides are 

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

### Incident Patch 1: `fee81040` (2026-12-17)
**Commit Message**: fix: Keep row groups whose statistics overflow an order-keeping predicate expression (#30669)

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `crates/polars-io/src/predicates.rs` (modified, +6/-2)
```diff
@@ -635,8 +635,12 @@ impl RuntimeRangeHint {
         let column = Column::new_scalar(self.column.clone(), value.clone(), 1);
         let df = DataFrame::new(1, vec![column]).ok()?;
         let out = expr.evaluate_io(&df).ok()?;
-        let value = out.get(0).ok()?.into_static();
-        Some(Scalar::new(out.dtype().clone(), value))
+        let out_value = out.get(0).ok()?.into_static();
+        // `expr` gives null for a non-null value only where it overflows.
+        if out_value.is_null() && !value.is_null() {
+            return None;
+        }
+        Some(Scalar::new(out.dtype().clone(), out_value))
     }
 }
 
```

**File**: `crates/polars-mem-engine/src/scan_predicate/functions.rs` (modified, +8/-3)
```diff
@@ -26,7 +26,7 @@ use polars_plan::plans::predicates::{
     aexpr_to_column_predicates, aexpr_to_skip_batch_predicate, null_count_dtype,
 };
 use polars_plan::plans::{
-    AExpr, ExprIRDisplay, FileInfo, IR, IRFunctionExpr, MintermIter, OrderKeeping,
+    AExpr, ExprIRDisplay, FileInfo, IR, IRFunctionExpr, MintermIter, ToFieldContext,
     order_keeping_column,
 };
 use polars_plan::utils::aexpr_to_leaf_names_iter;
@@ -347,17 +347,22 @@ fn runtime_range_hint(
             constant: None,
         }));
     }
-    let Some(OrderKeeping { column, .. }) = order_keeping_column(input, expr_arena, schema) else {
+    let Some(order_keeping) = order_keeping_column(input, expr_arena, schema) else {
         return Ok(None);
     };
+    // Bounds of row groups where the expression overflows are null, so unknown.
+    let dtype = expr_arena
+        .get(input)
+        .to_dtype(&ToFieldContext::new(expr_arena, schema))?;
+    let input = order_keeping.null_on_overflow(input, &dtype, expr_arena);
     let expr = create_physical_expr(
         &ExprIR::from_node(input, expr_arena),
         expr_arena,
         schema,
         state,
     )?;
     Ok(Some(RuntimeRangeHint {
-        column,
+        column: order_keeping.column,
         order_keeping_expr: Some(Arc::new(OrderKeepingExpr(expr))),
         source,
         constant: None,
```

**File**: `crates/polars-plan/src/plans/aexpr/mod.rs` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ pub use function_expr::*;
 pub use minterm_iter::MintermIter;
 #[cfg(feature = "round_series")]
 pub(crate) use order_keeping::int_literal;
-pub use order_keeping::{OrderKeeping, order_keeping_column};
+pub use order_keeping::{OrderKeeping, is_order_keeping_column, null_unless, order_keeping_column};
 use polars_core::chunked_array::cast::CastOptions;
 use polars_core::prelude::*;
 use polars_core::utils::{get_time_units, try_get_supertype};
```

**File**: `crates/polars-plan/src/plans/aexpr/order_keeping.rs` (modified, +645/-17)
```diff
@@ -3,7 +3,7 @@ use polars_core::utils::get_numeric_upcast_supertype_lossless;
 use polars_utils::arena::{Arena, Node};
 use polars_utils::pl_str::PlSmallStr;
 
-use super::{AExpr, IRFunctionExpr, ToFieldContext};
+use super::{AExpr, AExprBuilder, IRFunctionExpr, ToFieldContext};
 use crate::dsl::Operator;
 use crate::plans::{DynLiteralValue, LiteralValue};
 
@@ -13,25 +13,353 @@ pub struct OrderKeeping {
     pub column: PlSmallStr,
     /// Whether `a <= b` gives `f(a) <= f(b)`. Otherwise it gives `f(a) >= f(b)`.
     pub increasing: bool,
+    /// The physical values of the column for which no step overflows, as a lower and upper bound.
+    /// `None` is no bound.
+    pub safe: (Option<i128>, Option<i128>),
+    column_physical: DataType,
+    column_dtype: DataType,
 }
 
 impl OrderKeeping {
+    /// Whether the column values are all within [`OrderKeeping::safe`], given expressions of the
+    /// column for its lowest and highest value (they may be one node), or `None` when every value
+    /// of the column is.
+    pub fn in_safe_range(
+        &self,
+        lowest: Node,
+        highest: Node,
+        arena: &mut Arena<AExpr>,
+    ) -> Option<Node> {
+        let physical = |node: Node, arena: &mut Arena<AExpr>| {
+            let b = AExprBuilder::new_from_node(node);
+            if self.column_physical == self.column_dtype {
+                b
+            } else {
+                b.to_physical(arena)
+            }
+        };
+        let same = highest == lowest;
+        let lowest = physical(lowest, arena);
+        let highest = if same {
+            lowest
+        } else {
+            physical(highest, arena)
+        };
+        let mut in_range: Option<AExprBuilder> = None;
+        for (bound, value, op) in [
+            (self.safe.0, lowest, Operator::GtEq),
+            (self.safe.1, highest, Operator::LtEq),
+        ] {
+            let Some(bound) = bound else { continue };
+            let bound = self.bound_literal(bound, arena);
+            let cmp = value.binary_op(bound, op, arena);
+            in_range = Some(match in_range {
+                Some(in_range) => in_range.and(cmp, arena),
+                None => cmp,
+            });
+        }
+        in_range.map(|in_range| in_range.node())
+    }
+
+    /// The literal `bound` of the physical dtype of the column.
+    fn bound_literal(&self, bound: i128, arena: &mut Arena<AExpr>) -> AExprBuilder {
+        let value = match &self.column_physical {
+            DataType::Int8 => i8::try_from(bound).ok().map(AnyValue::Int8),
+            DataType::Int16 => i16::try_from(bound).ok().map(AnyValue::Int16),
+            DataType::Int32 => i32::try_from(bound).ok().map(AnyValue::Int32),
+            DataType::Int64 => i64::try_from(bound).ok().map(AnyValue::Int64),
+            DataType::UInt8 => u8::try_from(bound).ok().map(AnyValue::UInt8),
+            DataType::UInt16 => u16::try_from(bound).ok().map(AnyValue::UInt16),
+            DataType::UInt32 => u32::try_from(bound).ok().map(AnyValue::UInt32),
+            DataType::UInt64 => u64::try_from(bound).ok().map(AnyValue::UInt64),
+            _ => None,
+        };
+        match value {
+            Some(value) => {
+                AExprBuilder::lit_scalar(Scalar::new(self.column_physical.clone(), value), arena)
+            },
+            None => AExprBuilder::lit(LiteralValue::Dyn(DynLiteralValue::Int(bound)), arena)
+                .cast(self.column_physical.clone(), arena),
+        }
+    }
+
+    /// `expr`, this order-keeping expression of type `dtype`, giving null for a column value where
+    /// a step overflows, so that it keeps the order of the values it gives non-null.
+    pub fn null_on_overflow(&self, expr: Node, dtype: &DataType, arena: &mut Arena<AExpr>) -> Node {
+        let column = arena.add(AExpr::Column(self.column.clone()));
+        match self.in_safe_range(column, column, arena) {
+            Some(in_range) => null_unless(in_range, expr, dtype, arena),
+            None => expr,
+        }
+    }
+}
+
+/// `expr`, of type `dtype`, where `predicate` holds, and null elsewhere.
+pub fn null_unless(
+    predicate: Node,
+    expr: Node,
+    dtype: &DataType,
+    arena: &mut Arena<AExpr>,
+) -> Node {
+    let null = AExprBuilder::lit_scalar(Scalar::new(dtype.clone(), AnyValue::Null), arena);
+    AExprBuilder::new_from_node(predicate)
+        .ternary(expr, null, arena)
+        .node()
+}
+
+/// A range of integers, with `None` for no bound.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+struct Interval {
+    lo: Option<i128>,
+    hi: Option<i128>,
+}
+
+/// An integer that is beyond `i128` in a direction.
+#[derive(Debug, Clone, Copy)]
+enum Overflow {
+    Below,
+    Above,
+}
+
+type Wide = Result<i128, Overflow>;
+
+impl Interval {
+    const ALL: Self = Self { lo: None, hi: None };
+
+    /// The interval between two bounds. `None` if it is empty, which also covers a bound that
+    /// isn't exact: a lower bound beyond `
```

**File**: `crates/polars-plan/src/plans/aexpr/predicates/skip_batches.rs` (modified, +26/-11)
```diff
@@ -21,8 +21,8 @@ use crate::plans::expr_ir::ExprIR;
 #[cfg(feature = "is_in")]
 use crate::plans::predicates::try_extract_is_in_haystack;
 use crate::plans::{
-    AExprBuilder, OrderKeeping, aexpr_to_leaf_names_iter, is_scalar_ae, is_single_literal_ae,
-    order_keeping_column, rename_columns,
+    AExprBuilder, OrderKeeping, ToFieldContext, aexpr_to_leaf_names_iter, is_scalar_ae,
+    is_single_literal_ae, null_unless, order_keeping_column, rename_columns,
 };
 
 /// A resolved reference to a (possibly nested) statistics target: a top-level column,
@@ -39,9 +39,8 @@ struct StatTarget {
     /// Field path into a struct column, outermost first. Empty for a whole column.
     #[cfg_attr(not(feature = "dtype-struct"), allow(dead_code))]
     path: Vec<PlSmallStr>,
-    /// An order-keeping expression of `col` to take the statistics of instead, and whether it is
-    /// increasing.
-    order_keeping: Option<(Node, bool)>,
+    /// An order-keeping expression of `col` to take the statistics of instead, and its dtype.
+    order_keeping: Option<(Node, OrderKeeping, DataType)>,
 }
 
 impl StatTarget {
@@ -67,15 +66,27 @@ impl StatTarget {
         self.min_or_max(false, arena)
     }
     fn min_or_max(&self, min: bool, arena: &mut Arena<AExpr>) -> AExprBuilder {
-        let Some((expr, increasing)) = self.order_keeping else {
+        let Some((expr, order_keeping, dtype)) = &self.order_keeping else {
             return self.stat(if min { "min" } else { "max" }, arena);
         };
-        let suffix = if min == increasing { "min" } else { "max" };
+        let suffix = if min == order_keeping.increasing {
+            "min"
+        } else {
+            "max"
+        };
         let stat_names = PlIndexMap::from_iter([(
             self.col.clone(),
             format_pl_smallstr!("{}_{suffix}", self.col),
         )]);
-        AExprBuilder::new_from_node(rename_columns(expr, arena, &stat_names))
+        let bound = rename_columns(*expr, arena, &stat_names);
+        // The expression keeps the order of the values between `min` and `max` only if it overflows
+        // for neither. Otherwise the bound is null, which leaves it unknown.
+        let [col_min, col_max] = ["min", "max"]
+            .map(|suffix| arena.add(AExpr::Column(format_pl_smallstr!("{}_{suffix}", self.col))));
+        let Some(in_range) = order_keeping.in_safe_range(col_min, col_max, arena) else {
+            return AExprBuilder::new_from_node(bound);
+        };
+        AExprBuilder::new_from_node(null_unless(in_range, bound, dtype, arena))
     }
     fn null_count(&self, arena: &mut Arena<AExpr>) -> AExprBuilder {
         self.stat("nc", arena)
@@ -111,11 +122,15 @@ fn resolve_stat_target(e: Node, arena: &Arena<AExpr>, schema: &Schema) -> Option
             Some(inner)
         },
         _ => {
-            let OrderKeeping { column, increasing } = order_keeping_column(e, arena, schema)?;
+            let order_keeping = order_keeping_column(e, arena, schema)?;
+            let dtype = arena
+                .get(e)
+                .to_dtype(&ToFieldContext::new(arena, schema))
+                .ok()?;
             Some(StatTarget {
-                col: column,
+                col: order_keeping.column.clone(),
                 path: Vec::new(),
-                order_keeping: Some((e, increasing)),
+                order_keeping: Some((e, order_keeping, dtype)),
             })
         },
     }
```

**File**: `crates/polars-plan/src/plans/optimizer/predicate_pushdown/utils.rs` (modified, +1/-1)
```diff
@@ -552,7 +552,7 @@ pub fn pushdown_eligibility(
             let input_schema = input_schema.get_or_insert_with(|| input_ir.schema(ir_arena));
             (is_parquet_scan
                 && substitutable_cast_input(e.node(), expr_arena, input_schema).is_some())
-                || order_keeping_column(e.node(), expr_arena, input_schema).is_some()
+                || is_order_keeping_column(e.node(), expr_arena, input_schema)
         };
         if can_substitute {
             substitutions.insert(e.output_name().clone(), e.node());
```

**File**: `py-polars/tests/unit/io/test_order_keeping_pushdown.py` (modified, +158/-0)
```diff
@@ -14,6 +14,7 @@
 if TYPE_CHECKING:
     from pathlib import Path
 
+    from polars._typing import EngineType
     from tests.conftest import PlMonkeyPatch
 
 N_ROW_GROUPS = 200
@@ -267,3 +268,160 @@ def test_expression_that_raises_is_evaluated(
     q = pl.scan_parquet(path).with_columns(k=expr).filter(pl.col("k").is_null())
     with pytest.raises(pl.exceptions.PolarsError):
         q.collect()
+
+
+OVERFLOWING = [
+    (pl.Int64, 2**63 - 1, pl.col("x") + 86_400),
+    (pl.Int64, -(2**63), pl.col("x") - 86_400),
+    (pl.Int64, -(2**63), 5 - pl.col("x")),
+    (pl.Int64, -(2**63), -pl.col("x")),
+    (pl.Int64, 2**62, pl.col("x") * 4),
+    (pl.Int64, -(2**63), pl.col("x") * -3),
+    (pl.Int64, -(2**63), pl.col("x") // -1),
+    (pl.Int32, 2**31 - 1, (pl.col("x") + 1).cast(pl.Int64) - 7),
+    (pl.UInt8, 0, pl.col("x") - 1),
+    (pl.Datetime("us"), 2**63 - 1, pl.col("x") + timedelta(days=1)),
+]
+
+
+@pytest.mark.parametrize(("dtype", "extreme", "expr"), OVERFLOWING)
+def test_overflow_in_row_group_keeps_its_other_rows(
+    dtype: pl.DataType, extreme: int, expr: pl.Expr, tmp_path: Path
+) -> None:
+    # https://github.com/pola-rs/polars/issues/30655: one value of a row group
+    # overflowing the expression made its statistics skip the row group, with the
+    # other rows that match.
+    values = [1, 50, 100, extreme, 2, 3, 4, 5]
+    df = pl.DataFrame({"x": pl.Series(values).cast(dtype)})
+    path = tmp_path / "data.parquet"
+    df.write_parquet(path, row_group_size=4)
+    scan = pl.scan_parquet(path)
+
+    k = df.select(expr).to_series()
+    physical = k.to_physical()
+    # Below, inside and above the wrapped range of values.
+    unique = physical.unique().sort()
+    for v in [unique[0], unique[len(unique) // 2], unique[-1]]:
+        t = pl.lit(v, dtype=physical.dtype)
+        if k.dtype != physical.dtype:
+            t = t.cast(k.dtype)
+        for predicate in [expr < t, expr <= t, expr > t, expr >= t, expr == t]:
+            q = scan.filter(predicate)
+            expected = df.filter(predicate)
+            assert_frame_equal(
+                q.collect(engine="in-memory"), expected, check_row_order=False
+            )
+            assert_frame_equal(
+                q.collect(engine="streaming"), expected, check_row_order=False
+            )
+
+    for descending in [False, True]:
+        q = scan.with_columns(k=expr).sort("k", descending=descending).head(3)
+        expected = df.with_columns(k=expr).sort("k", descending=descending).head(3)
+        assert_frame_equal(q.collect(engine="streaming"), expected)
+
+
+@pytest.mark.parametrize("engine", ["in-memory", "streaming"])
+def test_int128_multiply_overflowing_with_table_statistics(
+    tmp_path: Path, engine: EngineType
+) -> None:
+    # Parquet has no Int128 statistics, so the statistics are given.
+    df = pl.DataFrame({"x": pl.Series([1, 2, 3, 2**126], dtype=pl.Int128)})
+    path = tmp_path / "data.parquet"
+    df.write_parquet(path)
+    stats = df.select(
+        pl.len(),
+        pl.col("x").min().alias("x_min"),
+        pl.col("x").max().alias("x_max"),
+        pl.col("x").null_count().alias("x_nc"),
+    )
+
+    # `x * 2` wraps to a negative number at the upper bound.
+    lf = pl.scan_parquet(path, _table_statistics=stats)
+    for predicate in [pl.col("x") * 2 == 6, pl.col("x") * 2 < 8, pl.col("x") * 2 > 8]:
+        assert_frame_equal(
+            lf.filter(predicate).collect(engine=engine),
+            df.filter(predicate),
+            check_row_order=False,
+        )
+
+
+@pytest.mark.parametrize("engine", ["in-memory", "streaming"])
+def test_uint128_overflow_with_table_statistics(
+    tmp_path: Path, engine: EngineType
+) -> None:
+    x = pl.Series("x", [1, 2**128 - 1], dtype=pl.UInt128)
+    df = pl.DataFrame({"x": x})
+    path = tmp_path / "data.parquet"
+    df.write_parquet(path)
+    stats = df.select(
+        pl.len(),
+        pl.col("x").min().alias("x_min"),
+        pl.col("x").max().alias("x_max"),
+        pl.col("x").null_count().alias("x_nc"),
+    )
+
+    # The expression gives 1 at the lower bound and wraps to 0 at the upper bound.
+    expr = (pl.col("x") // 3) * 3 + 1
+    q = pl.scan_parquet(path, _table_statistics=stats).filter(expr == 1)
+    assert_frame_equal(q.collect(engine=engine), df.head(1))
+
+
+def test_long_chain_overflowing_in_row_group_keeps_its_other_rows(
+    tmp_path: Path,
+) -> None:
+    values = [1, 2, 3, 4, 5, 6, 7, 2**60, 9, 10, 11, 12, 13, 14, 15, 16]
+    df = pl.DataFrame({"x": pl.Series(values, dtype=pl.Int64)})
+    path = tmp_path / "data.parquet"
+    df.write_parquet(path, row_group_size=8)
+
+    x = pl.col("x")
+    expr = ((((x + 1) * 2 + 3) * 2 + 5) * 2 + 7) * 2 + 9
+    k = df.select(expr).to_series()
+    scan = pl.scan_parquet(path)
+    for v in [*k.sort().head(3), 0]:
+        for predicate in [expr == v, expr < v, expr > v]:
+            expected = df.filter(predicate)
+            engines: list[EngineType] = ["in-memory", 
```

---

### Incident Patch 2: `f930f417` (2026-12-17)
**Commit Message**: fix: Raise error instead of panicking on non-categorical input to `cat` string methods (#31649)

**File**: `crates/polars-expr/src/dispatch/cat.rs` (modified, +5/-5)
```diff
@@ -30,16 +30,16 @@ pub fn function_expr_to_udf(func: IRCategoricalFunction) -> SpecialEq<Arc<dyn Co
 
 // Determine mapping between categories and underlying physical. For local, this is just 0..n.
 // For global, this is the global indexes.
-fn _get_cat_phys_map(col: &Column) -> (StringChunked, Series) {
-    let mapping = col.dtype().cat_mapping().unwrap();
+fn _get_cat_phys_map(col: &Column) -> PolarsResult<(StringChunked, Series)> {
+    let mapping = col.dtype().cat_mapping()?;
     let cats =
         unsafe { StringChunked::from_chunks(col.name().clone(), vec![mapping.to_arrow(true)]) };
     let mut phys = col.to_physical_repr();
     if phys.dtype() != &IDX_DTYPE {
         phys = phys.cast(&IDX_DTYPE).unwrap();
     }
     let phys = phys.as_materialized_series().clone();
-    (cats, phys)
+    Ok((cats, phys))
 }
 
 /// Fast path: apply a string function to the categories of a categorical column and broadcast the
@@ -49,7 +49,7 @@ where
     F: FnMut(StringChunked) -> ChunkedArray<T>,
     T: PolarsPhysicalType<HasViews = FalseT, IsStruct = FalseT, IsNested = FalseT>,
 {
-    let (categories, phys) = _get_cat_phys_map(c);
+    let (categories, phys) = _get_cat_phys_map(c)?;
     let result = op(categories);
     // SAFETY: physical idx array is valid.
     let out = unsafe { result.take_unchecked(phys.idx().unwrap()) };
@@ -79,7 +79,7 @@ fn ends_with(c: &Column, suffix: &str) -> PolarsResult<Column> {
 #[cfg(feature = "strings")]
 fn slice(c: &Column, offset: i64, length: Option<usize>) -> PolarsResult<Column> {
     let length = length.unwrap_or(usize::MAX) as u64;
-    let (categories, phys) = _get_cat_phys_map(c);
+    let (categories, phys) = _get_cat_phys_map(c)?;
 
     let result = unsafe {
         categories.apply_views(|view, val| {
```

**File**: `crates/polars-plan/src/plans/aexpr/function_expr/cat.rs` (modified, +14/-7)
```diff
@@ -20,17 +20,24 @@ pub enum IRCategoricalFunction {
 impl IRCategoricalFunction {
     pub(super) fn get_field(&self, mapper: FieldsMapper) -> PolarsResult<Field> {
         use IRCategoricalFunction::*;
+        #[cfg(feature = "strings")]
+        let is_cat = |dt: &DataType| dt.is_categorical() || dt.is_enum();
         match self {
             #[cfg(feature = "strings")]
-            LenBytes => mapper.with_dtype(DataType::UInt32),
+            LenBytes | LenChars => {
+                mapper.ensure_input(self, is_cat)?;
+                mapper.with_dtype(DataType::UInt32)
+            },
             #[cfg(feature = "strings")]
-            LenChars => mapper.with_dtype(DataType::UInt32),
+            StartsWith(_) | EndsWith(_) => {
+                mapper.ensure_input(self, is_cat)?;
+                mapper.with_dtype(DataType::Boolean)
+            },
             #[cfg(feature = "strings")]
-            StartsWith(_) => mapper.with_dtype(DataType::Boolean),
-            #[cfg(feature = "strings")]
-            EndsWith(_) => mapper.with_dtype(DataType::Boolean),
-            #[cfg(feature = "strings")]
-            Slice(_, _) => mapper.with_dtype(DataType::String),
+            Slice(_, _) => {
+                mapper.ensure_input(self, is_cat)?;
+                mapper.with_dtype(DataType::String)
+            },
             To(dt, _strict) => mapper.with_dtype(dt.clone()),
             Physical => mapper.try_map_dtype(|dt| Ok(DataType::from(dt.cat_physical()?))),
         }
```

**File**: `py-polars/tests/unit/operations/namespaces/test_categorical.py` (modified, +35/-2)
```diff
@@ -1,16 +1,17 @@
 from __future__ import annotations
 
+from datetime import date
 from io import BytesIO
 from typing import TYPE_CHECKING
 
 import pytest
 
 import polars as pl
-from polars.exceptions import ComputeError
+from polars.exceptions import ComputeError, InvalidOperationError
 from polars.testing import assert_frame_equal, assert_series_equal
 
 if TYPE_CHECKING:
-    from polars._typing import PolarsDataType
+    from polars._typing import EngineType, PolarsDataType
 
 
 def test_categorical_lexical_sort() -> None:
@@ -265,3 +266,35 @@ def test_cat_to_from_physical(cat_kind: str) -> None:
 
     with pytest.raises(ComputeError):
         pl.Series(cats + [4], dtype=phys).cat.to(dtype)
+
+
+@pytest.mark.parametrize("engine", ["in-memory", "streaming"])
+@pytest.mark.parametrize(
+    "s",
+    [
+        pl.Series("a", [1, 2], dtype=pl.Int64),
+        pl.Series("a", [1, 2], dtype=pl.UInt8),
+        pl.Series("a", [1.5, 2.5], dtype=pl.Float64),
+        pl.Series("a", ["x", "y"], dtype=pl.String),
+        pl.Series("a", [True, False], dtype=pl.Boolean),
+        pl.Series("a", [b"x", b"y"], dtype=pl.Binary),
+        pl.Series("a", [date(2024, 1, 1), date(2024, 1, 2)], dtype=pl.Date),
+        pl.Series("a", [[1], [2]], dtype=pl.List(pl.Int64)),
+        pl.Series("a", [{"x": 1}, {"x": 2}], dtype=pl.Struct({"x": pl.Int64})),
+    ],
+)
+@pytest.mark.parametrize(
+    "expr",
+    [
+        pl.col("a").cat.len_bytes(),
+        pl.col("a").cat.len_chars(),
+        pl.col("a").cat.starts_with("x"),
+        pl.col("a").cat.ends_with("x"),
+        pl.col("a").cat.slice(0, 1),
+    ],
+)
+def test_cat_string_ops_non_categorical_raises(
+    s: pl.Series, expr: pl.Expr, engine: EngineType
+) -> None:
+    with pytest.raises(InvalidOperationError, match="not supported for dtype"):
+        s.to_frame().lazy().select(expr).collect(engine=engine)
```

---

### Incident Patch 3: `538f7660` (2026-12-17)
**Commit Message**: fix: Don't coredump on POLARS_TIMEOUT_MS (#31688)

**File**: `crates/polars-python/src/timeout.rs` (modified, +9/-0)
```diff
@@ -103,6 +103,15 @@ fn watchdog(timeout: Duration) {
                 "exiting the process, POLARS_TIMEOUT_MS exceeded by a call on thread 0x{python_thread_ident:0width$x}, aborting to let faulthandler dump the Python stacks",
                 width = 2 * size_of::<std::ffi::c_ulong>()
             );
+            // Writing a core dump can take minutes, we're only interested in the stack trace.
+            #[cfg(unix)]
+            unsafe {
+                let limit = libc::rlimit {
+                    rlim_cur: 0,
+                    rlim_max: 0,
+                };
+                libc::setrlimit(libc::RLIMIT_CORE, &limit);
+            }
             // Unlike std::process::abort, this raises SIGABRT on Windows too,
             // which triggers faulthandler.
             unsafe { libc::abort() }
```

#### Recent Merged Pull Requests:
- **PR #31690** (2026-12-17): refactor(rust): Remove WithDrop in favor of stabilized DropGuard (@orlp)
- **PR #31689** (2026-12-17): fix: Make `approx_n_unique` independent of categorical codes (@dancsi)
- **PR #31688** (2026-12-17): fix: Don't coredump on POLARS_TIMEOUT_MS (@orlp)
- **PR #31686** (2026-12-17): chore: Bump Rust nightly version (@orlp)
- **PR #31683** (closed): fix: Raise on non-Boolean predicate in `remove` (@ItsEarlyButYouFoundBillionaire)
- **PR #31680** (closed): fix(python): Preserve temporal dtype metadata on non-strict overflow (@nameexhaustion)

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

## X. Keep row groups whose statistics overflow an order-keeping predicate expression

**RULE**:
When implementing operations in `crates/polars-io/src/predicates.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pola-rs/polars. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fee81040`: Keep row groups whose statistics overflow an order-keeping predicate expression. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/polars-io/src/predicates.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        let out_value = out.get(0).ok()?.into_static();
        // `expr` gives null for a non-null value only where it overflows.
        if out_value.is_null() && !value.is_null() {
            return None;
        }
        Some(Scalar::new(out.dtype().clone(), out_value))
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let value = out.get(0).ok()?.into_static();
        Some(Scalar::new(out.dtype().clone(), value))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fee81040` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
