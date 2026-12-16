# Domain G — Architecture Intelligence: Architecture Intelligence: pola-rs-polars-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pola-rs-polars-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T01:26:50.050Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pola-rs-polars-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pola-rs-polars-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T01:26:50.050Z`  
> **Learning ID**: `LEARN-EVO-pola-rs-polars-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pola-rs-polars-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pola-rs-polars-learnings.md`  
> **Source**: github ([https://github.com/pola-rs/polars](https://github.com/pola-rs/polars))  
> **Source Version**: `810c68cc`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T01:26:32.468Z  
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
> **Harvest Timestamp**: 2026-12-16T01:26:32.270Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pola-rs/polars`
- **Description**: Extremely fast Query Engine for DataFrames, written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 40785 stars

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
- **Issue #31552** (2026-12-11): **`search_sorted` returns wrong indices for nested dtypes containing a `Categorical`**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import polars as pl  # Register "c" and "b" before "a", so the physical codes don't follow the string order. # The series has to stay alive to keep the codes assigned. codes = pl.Series(["c", "b", "a"], dtype=pl.Categorical)  s = pl.Series([["a"], ["b"], ["b"], ["c"]], dtype=pl.List(pl.Categorical)) assert s.is_sorted() print(s.search_sorted(s).to_list())  s = pl.Series([{"x": v} for v in ["a", "b", "b", "c"]], dtype=pl.Struct({"x": pl.Categorical})) assert s.is_sorted() print(s.search_sorted(s).to_list()) ```  ### Log output  ```shell [4, 4, 4, 4] [4, 4, 4, 4] ```  ### Issue description  `search_sorted` returns wrong indices when the dtype is a `List`, `Array` or `Struct` that contains a `Categorical`. A plain `Categorical` series is fine, because it is cast to `String` first.  For nested dtypes, `search_sorted` row-encodes the sorted series and the search values and binary-searches the encoded rows. The sorted series is converted to its physical representation first, so its categoricals are encoded as their physical codes, while `sort` orders them by their strings.  On 2.2.0 the search values are encoded from the logical dtype, so the two encodings don't match and the result is wrong regardless of how the codes were assigned. With #31526 both sides are 

- **Issue #31530** (2026-12-10): **SQL: `CASE`/`IF` turns a date/time branch into text when another branch is a string literal**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the latest version of Polars.  ### Reproducible example  ```python import datetime as dt import polars as pl  ctx = pl.SQLContext(t=pl.DataFrame({     "i": [0, 1, 2],     "ts": [dt.datetime(2020, 1, 1, 12), dt.datetime(2020, 1, 2), None], }))  ctx.execute("SELECT CASE WHEN ts IS NULL THEN '2021-01-01' ELSE ts END AS x FROM t", eager=True) # observed: String ['2020-01-01 12:00:00.000000', '2020-01-02 00:00:00.000000', '2021-01-01'] # expected: Datetime [2020-01-01 12:00:00, 2020-01-02 00:00:00, 2021-01-01 00:00:00]  ctx.execute("SELECT i FROM t WHERE CASE WHEN ts IS NULL THEN '2021-01-01' ELSE ts END = '2020-01-02'", eager=True) # observed: no rows # expected: [1] ```  ### Issue description  A `CASE` or `IF` whose branches mix a date, datetime or time value with a string literal returns a String column: the temporal values are cast to text instead of the literal being read as a date/time. Comparisons on the result then compare text and miss rows. `COALESCE`, `IFNULL`, `NULLIF`, `GREATEST` and `LEAST` read the literal as a date/time already (#30464).  The simple form `CASE ts WHEN '2020-01-02' THEN ...` raises "cannot compare 'date/datetime/time' to a string value".  ### Expected behavior  As PostgreSQL and DuckDB: the literal takes the type of the temporal branches.  ### Installed versions  2.2.0 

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

### Incident Patch 1: `71a13c0d` (2026-12-15)
**Commit Message**: fix: Make `pl.duration` overflow-safe, constant-fold it exactly as it evaluates, and speed it up (#31129)

**File**: `crates/polars-core/src/chunked_array/temporal/duration.rs` (modified, +397/-0)
```diff
@@ -1,5 +1,14 @@
+use std::cmp::Ordering;
+
 use chrono::Duration as ChronoDuration;
+use polars_arrow::array::{PrimitiveArray, Splitable};
+use polars_arrow::bitmap::Bitmap;
+use polars_arrow::compute::utils::combine_validities_and;
+use polars_arrow::temporal_conversions::{NANOSECONDS, NANOSECONDS_IN_DAY};
+use polars_compute::min_max::MinMaxKernel;
+use polars_utils::broadcast::broadcast_len;
 
+use crate::chunked_array::ops::arity::{broadcast_binary_elementwise, unary_elementwise};
 use crate::fmt::{fmt_duration_string, iso_duration_string};
 use crate::prelude::DataType::Duration;
 use crate::prelude::*;
@@ -82,3 +91,391 @@ impl DurationChunked {
         Int64Chunked::from_iter_options(name, vals).into_duration(tu)
     }
 }
+
+/// Nanoseconds in each (weeks, days, hours, minutes, seconds, milliseconds,
+/// microseconds, nanoseconds) component of [`impl_duration`].
+const COMPONENT_NS: [i64; 8] = [
+    7 * NANOSECONDS_IN_DAY,
+    NANOSECONDS_IN_DAY,
+    3_600 * NANOSECONDS,
+    60 * NANOSECONDS,
+    NANOSECONDS,
+    TimeUnit::Milliseconds.nanoseconds(),
+    TimeUnit::Microseconds.nanoseconds(),
+    1,
+];
+
+/// The duration in `time_unit` of the (weeks, days, hours, minutes, seconds, milliseconds,
+/// microseconds, nanoseconds) inputs: the exact integer sum plus the float sum (summed in float
+/// precision), truncated once; null where the total does not fit. Integer inputs must fit Int64
+/// (the type coercion and the literal fold both cast them to it).
+pub fn impl_duration(s: &[Column], time_unit: TimeUnit) -> PolarsResult<Column> {
+    polars_ensure!(
+        s.len() == 8 && s.iter().all(|c| c.dtype().is_integer() || c.dtype().is_float()),
+        InvalidOperation: "duration expects 8 integer or float inputs"
+    );
+    let name = s[0].name().clone();
+    let dtype = Duration(time_unit);
+    let unit_ns = time_unit.nanoseconds();
+    // (an empty input only broadcasts against scalars)
+    let len = broadcast_len(s.iter())?;
+    if len == 0 {
+        return Ok(Column::new_empty(name, &dtype));
+    }
+
+    // (a null scalar makes every result null)
+    let is_scalar = |c: &Column| c.len() == 1 || matches!(c, Column::Scalar(_));
+    if s.iter().any(|c| is_scalar(c) && c.has_nulls()) {
+        return Ok(Column::full_null(name, len, &dtype));
+    }
+
+    // The inputs other than zero scalars, with their units
+    let is_zero = |c: &Column| is_scalar(c) && c.get(0).is_ok_and(|v| v.extract() == Some(0.0));
+    let (ints, floats): (Vec<_>, Vec<_>) = s
+        .iter()
+        .zip(COMPONENT_NS)
+        .filter(|(c, _)| !is_zero(c))
+        .partition(|(c, _)| c.dtype().is_integer());
+
+    // Floats are rescaled to `time_unit` (dividing exactly, unlike `Column / f64`) and summed
+    let mut float_sum = None;
+    for (c, component_ns) in floats {
+        let c = c.cast(&DataType::Float64)?;
+        let c = c.as_materialized_series_maintain_scalar().f64()?.clone();
+        let term = match component_ns.cmp(&unit_ns) {
+            Ordering::Equal => c,
+            Ordering::Greater => &c * (component_ns / unit_ns) as f64,
+            Ordering::Less => {
+                let divisor = (unit_ns / component_ns) as f64;
+                c.apply_values(|v| v / divisor)
+            },
+        };
+        float_sum = Some(match float_sum {
+            Some(sum) => &sum + &term,
+            None => term,
+        });
+    }
+
+    // Integers are summed exactly, then truncated to `time_unit` together with the floats.
+    let total = match (ints.as_slice(), float_sum) {
+        ([], Some(sum)) => sum.into_column(),
+        ([], None) => Column::new_scalar(name.clone(), 0i64.into(), len),
+        (ints, float_sum) => {
+            let int_len = if ints.iter().all(|(c, _)| is_scalar(c)) {
+                1
+            } else {
+                len
+            };
+            integer_sum(ints, unit_ns, int_len, float_sum.as_ref())?
+        },
+    };
+    let mut duration = total.cast(&dtype)?;
+    duration.broadcast_in_place_to(len)?;
+    Ok(duration.with_name(name))
+}
+
+/// The exact sum of the integer `terms` in the finest unit that they need (so that rescaling
+/// them only multiplies), plus `floats`, truncated once to `time_unit`; null where the final
+/// duration does not fit.
+fn integer_sum(
+    terms: &[(&Column, i64)],
+    unit_ns: i64,
+    len: usize,
+    floats: Option<&Float64Chunked>,
+) -> PolarsResult<Column> {
+    // Sum scalar integers once, then broadcast over the float column if present.
+    if len == 1 {
+        let mut total_ns = 0i128;
+        for &(c, component_ns) in terms {
+            let c = c.strict_cast(&DataType::Int64)?;
+            total_ns += c.get(0)?.extract::<i64>().unwrap() as i128 * component_ns as i128;
+        }
+        let q = total_ns / unit_ns as i128;
+        let r = (total_ns % unit_ns as i128) as i64;
+        let Some(f) = floats else {
+            let scalar = Scalar::new(DataType::Int64, i64::tr
```

**File**: `crates/polars-core/src/chunked_array/temporal/mod.rs` (modified, +2/-0)
```diff
@@ -22,6 +22,8 @@ use chrono::NaiveTime;
 use chrono::TimeZone as _;
 #[cfg(feature = "timezones")]
 use chrono_tz::Tz;
+#[cfg(feature = "dtype-duration")]
+pub use duration::impl_duration;
 #[cfg(feature = "timezones")]
 use polars_arrow::legacy::kernels::{Ambiguous, NonExistent, convert_to_naive_local};
 #[cfg(feature = "timezones")]
```

**File**: `crates/polars-ops/src/series/ops/duration.rs` (removed, +0/-91)
```diff
@@ -1,91 +0,0 @@
-use polars_arrow::temporal_conversions::{MICROSECONDS, MILLISECONDS, NANOSECONDS, SECONDS_IN_DAY};
-use polars_core::datatypes::{AnyValue, DataType, TimeUnit};
-use polars_core::prelude::Column;
-use polars_error::PolarsResult;
-use polars_utils::broadcast::broadcast_len;
-
-pub fn impl_duration(s: &[Column], time_unit: TimeUnit) -> PolarsResult<Column> {
-    if s.iter().any(|s| s.is_empty()) {
-        return Ok(Column::new_empty(
-            s[0].name().clone(),
-            &DataType::Duration(time_unit),
-        ));
-    }
-
-    // TODO: Handle overflow for UInt64
-    let weeks = &s[0];
-    let days = &s[1];
-    let hours = &s[2];
-    let minutes = &s[3];
-    let seconds = &s[4];
-    let mut milliseconds = s[5].clone();
-    let mut microseconds = s[6].clone();
-    let mut nanoseconds = s[7].clone();
-
-    let is_scalar = |s: &Column| s.len() == 1;
-    let is_zero = |av: AnyValue<'_>| match av {
-        v if v.is_integer() => v == AnyValue::Int64(0),
-        v if v.is_float() => v == AnyValue::Float64(0.0),
-        _ => false,
-    };
-    let is_zero_scalar = |s: &Column| is_scalar(s) && is_zero(s.get(0).unwrap());
-
-    // Process subseconds
-    let max_len = broadcast_len(s.iter())?;
-    let mut duration = match time_unit {
-        TimeUnit::Microseconds => {
-            microseconds.broadcast_in_place_to(max_len)?;
-            if !is_zero_scalar(&nanoseconds) {
-                microseconds = (microseconds + (nanoseconds.wrapping_trunc_div_scalar(1_000)))?;
-            }
-            if !is_zero_scalar(&milliseconds) {
-                microseconds = (microseconds + milliseconds * 1_000)?;
-            }
-            microseconds
-        },
-        TimeUnit::Nanoseconds => {
-            nanoseconds.broadcast_in_place_to(max_len)?;
-            if !is_zero_scalar(&microseconds) {
-                nanoseconds = (nanoseconds + microseconds * 1_000)?;
-            }
-            if !is_zero_scalar(&milliseconds) {
-                nanoseconds = (nanoseconds + milliseconds * 1_000_000)?;
-            }
-            nanoseconds
-        },
-        TimeUnit::Milliseconds => {
-            milliseconds.broadcast_in_place_to(max_len)?;
-            if !is_zero_scalar(&nanoseconds) {
-                milliseconds = (milliseconds + (nanoseconds.wrapping_trunc_div_scalar(1_000_000)))?;
-            }
-            if !is_zero_scalar(&microseconds) {
-                milliseconds = (milliseconds + (microseconds.wrapping_trunc_div_scalar(1_000)))?;
-            }
-            milliseconds
-        },
-    };
-
-    // Process other duration specifiers
-    let multiplier = match time_unit {
-        TimeUnit::Nanoseconds => NANOSECONDS,
-        TimeUnit::Microseconds => MICROSECONDS,
-        TimeUnit::Milliseconds => MILLISECONDS,
-    };
-    if !is_zero_scalar(seconds) {
-        duration = (duration + seconds * multiplier)?;
-    }
-    if !is_zero_scalar(minutes) {
-        duration = (duration + minutes * (multiplier * 60))?;
-    }
-    if !is_zero_scalar(hours) {
-        duration = (duration + hours * (multiplier * 60 * 60))?;
-    }
-    if !is_zero_scalar(days) {
-        duration = (duration + days * (multiplier * SECONDS_IN_DAY))?;
-    }
-    if !is_zero_scalar(weeks) {
-        duration = (duration + weeks * (multiplier * SECONDS_IN_DAY * 7))?;
-    }
-
-    duration.cast(&DataType::Duration(time_unit))
-}
```

**File**: `crates/polars-ops/src/series/ops/mod.rs` (modified, +2/-4)
```diff
@@ -153,11 +153,9 @@ mod not;
 #[cfg(feature = "dtype-array")]
 pub mod concat_arr;
 pub mod concat_list;
-#[cfg(feature = "dtype-duration")]
-pub(crate) mod duration;
-#[cfg(feature = "dtype-duration")]
-pub use duration::*;
 pub use not::*;
+#[cfg(feature = "dtype-duration")]
+pub use polars_core::chunked_array::temporal::impl_duration;
 
 pub trait SeriesSealed {
     fn as_series(&self) -> &Series;
```

**File**: `crates/polars-plan/src/dsl/functions/temporal.rs` (modified, +29/-86)
```diff
@@ -1,7 +1,7 @@
 use chrono::{Datelike, Timelike};
-use polars_arrow::temporal_conversions::{NANOSECONDS, NANOSECONDS_IN_DAY};
+#[cfg(feature = "dtype-duration")]
+use polars_core::chunked_array::temporal::impl_duration;
 use polars_defs::time::date_diff::DateDiffUnit;
-use polars_utils::array;
 
 use super::*;
 
@@ -335,106 +335,49 @@ impl DurationArgs {
     impl_unit_setter!(with_microseconds(microseconds));
     impl_unit_setter!(with_nanoseconds(nanoseconds));
 
-    fn as_literal(&self) -> Option<Expr> {
-        use time_unit::convert_time_units;
-
-        let extract_i64_as_i128 = |e: &Expr| {
+    #[cfg(feature = "dtype-duration")]
+    fn as_literal(input: &[Expr; 8], time_unit: TimeUnit) -> Option<Expr> {
+        // Fold by evaluating the function expr on the literals, cast as type coercion casts
+        // them (other dtypes, nulls, and integers that do not fit into i64 are not folded)
+        let to_column = |e: &Expr| {
             let Expr::Literal(lv) = e else { return None };
             let av = lv.to_any_value()?;
-            if !av.is_integer() {
+            let scalar = if av.is_integer() {
+                Scalar::from(av.extract::<i64>()?)
+            } else if av.is_float() {
+                Scalar::from(av.extract::<f64>()?)
+            } else {
                 return None;
             };
-            av.extract::<i64>().map(i128::from)
-        };
-        let extract_f64 = |e: &Expr| {
-            let Expr::Literal(lv) = e else { return None };
-            let av = lv.to_any_value()?;
-            av.extract::<f64>()
+            Some(scalar.into_column(PlSmallStr::EMPTY))
         };
-        let overflows_i64 = |e: &&Expr| {
-            let Expr::Literal(lv) = e else { return false };
-            let av = lv.to_any_value();
-            match av {
-                Some(AnyValue::UInt128(x)) => x > i64::MAX as u128,
-                Some(AnyValue::UInt64(x)) => x > i64::MAX as u64,
-                Some(AnyValue::Int128(x)) => x < i64::MIN as i128 || x > i64::MAX as i128,
-                _ => false,
-            }
-        };
-
-        let fields = [
-            &self.weeks,
-            &self.days,
-            &self.hours,
-            &self.minutes,
-            &self.seconds,
-            &self.milliseconds,
-            &self.microseconds,
-            &self.nanoseconds,
-        ];
-
-        // go into the function expr implementation to throw an error
-        if fields.iter().any(overflows_i64) {
-            return None;
-        }
-
-        let d = if let Some(fields) = array::try_map(fields, extract_i64_as_i128) {
-            let [w, d, h, m, s, ms, us, ns] = fields;
 
-            let total_ns = w * 7 * NANOSECONDS_IN_DAY as i128
-                + d * NANOSECONDS_IN_DAY as i128
-                + h * 3600 * NANOSECONDS as i128
-                + m * 60 * NANOSECONDS as i128
-                + s * NANOSECONDS as i128
-                + ms * 1_000_000
-                + us * 1_000
-                + ns;
+        let inputs = input.iter().map(to_column).collect::<Option<Vec<_>>>()?;
+        let d = impl_duration(&inputs, time_unit).ok()?;
 
-            convert_time_units(total_ns, TimeUnit::Nanoseconds, self.time_unit) as i64
-        } else if let Some(fields) = array::try_map(fields, extract_f64) {
-            let [w, d, h, m, s, ms, us, ns] = fields;
-
-            let total_ns = w * 7.0 * NANOSECONDS_IN_DAY as f64
-                + d * NANOSECONDS_IN_DAY as f64
-                + h * 3600.0 * NANOSECONDS as f64
-                + m * 60.0 * NANOSECONDS as f64
-                + s * NANOSECONDS as f64
-                + ms * 1_000_000.0
-                + us * 1_000.0
-                + ns;
-
-            convert_time_units(total_ns, TimeUnit::Nanoseconds, self.time_unit) as i64
-        } else {
-            return None;
-        };
-
-        Some(
-            Expr::Literal(LiteralValue::Scalar(Scalar::new(
-                DataType::Duration(self.time_unit),
-                AnyValue::Duration(d, self.time_unit),
-            )))
-            .alias(PlSmallStr::from_static("duration")),
-        )
+        let scalar = Scalar::new(DataType::Duration(time_unit), d.get(0).ok()?.into_static());
+        Some(lit(scalar).alias(PlSmallStr::from_static("duration")))
     }
 }
 
 /// Construct a column of [`Duration`] from the provided [`DurationArgs`]
 #[cfg(feature = "dtype-duration")]
 pub fn duration(args: DurationArgs) -> Expr {
-    if let Some(e) = args.as_literal() {
+    let input = [
+        args.weeks,
+        args.days,
+        args.hours,
+        args.minutes,
+        args.seconds,
+        args.milliseconds,
+        args.microseconds,
+        args.nanoseconds,
+    ];
+    if let Some(e) = DurationArgs::as_literal(&input, args.time_unit) {
         return e;
     }
     Expr::Function {
-        input: vec![
-            args.weeks,
-            args.days,
-            args.hours,
-            args.minutes,
-            ar
```

**File**: `crates/polars-utils/src/array.rs` (modified, +0/-13)
```diff
@@ -3,19 +3,6 @@ use std::mem::ManuallyDrop;
 #[repr(C)]
 struct ArrayPair<T, const NUM_LEFT: usize, const NUM_RIGHT: usize>([T; NUM_LEFT], [T; NUM_RIGHT]);
 
-pub fn try_map<T, U, const N: usize>(
-    array: [T; N],
-    f: impl FnMut(T) -> Option<U>,
-) -> Option<[U; N]> {
-    let mut array = array.map(f);
-
-    if array.iter().any(Option::is_none) {
-        return None;
-    }
-
-    Some(std::array::from_fn(|n| array[n].take().unwrap()))
-}
-
 /// Concatenate 2 arrays.
 pub fn array_concat<T, const NUM_LEFT: usize, const NUM_RIGHT: usize, const NUM_TOTAL: usize>(
     left: [T; NUM_LEFT],
```

**File**: `py-polars/src/polars/functions/as_datatype.py` (modified, +5/-0)
```diff
@@ -333,6 +333,11 @@ def duration(
     For non-fixed durations such as "calendar month" or "calendar day",
     please use :meth:`polars.Expr.dt.offset_by` instead.
 
+    Integer components are combined exactly, and float components with float
+    precision; their sum is then truncated (towards zero) to `time_unit`. Totals that
+    do not fit into `time_unit`, or are not finite, are null (integer inputs that do
+    not fit into Int64 raise an error).
+
     Examples
     --------
     >>> from datetime import datetime
```

**File**: `py-polars/tests/unit/functions/as_datatype/test_duration.py` (modified, +156/-0)
```diff
@@ -1,11 +1,13 @@
 from __future__ import annotations
 
 from datetime import date, datetime, timedelta
+from decimal import Decimal
 from typing import TYPE_CHECKING
 
 import pytest
 
 import polars as pl
+from polars.exceptions import InvalidOperationError, ShapeError
 from polars.testing import assert_frame_equal
 
 if TYPE_CHECKING:
@@ -17,6 +19,13 @@ def test_empty_duration() -> None:
     assert s.dtypes == [pl.Duration("us")]
     assert s.shape == (0, 1)
 
+    # (an empty input only broadcasts against scalars)
+    df = pl.DataFrame({"a": [1, 2, 3]})
+    empty = pl.col("a").filter(pl.col("a") > 100)
+    assert df.select(pl.duration(days=1, hours=empty)).shape == (0, 1)
+    with pytest.raises(ShapeError):
+        df.select(pl.duration(days="a", hours=empty))
+
 
 @pytest.mark.parametrize(
     ("time_unit", "expected"),
@@ -261,3 +270,150 @@ def test_duration_from_i128_23050() -> None:
             )
         ),
     )
+
+
+@pytest.mark.parametrize(
+    ("components", "unit", "expected"),
+    [
+        # Sum integers before truncating towards zero in the output unit.
+        ({"microseconds": 1, "nanoseconds": 999_999}, "ms", 1),
+        ({"milliseconds": 2, "nanoseconds": -2_000_999}, "us", 0),
+        ({"weeks": 50_000, "days": -349_999}, "ns", 86_400 * 10**9),
+        ({"weeks": -50_000, "days": 349_999}, "ns", -86_400 * 10**9),
+        ({"days": 300 * 365, "nanoseconds": 1}, "us", 300 * 365 * 86_400 * 10**6),
+        ({"weeks": 15_000, "days": 2_000}, "ns", None),
+        # Sum floats before truncating. Multiplying by a reciprocal can round up.
+        ({"seconds": 1.0, "microseconds": -1.0}, "ms", 999),
+        ({"nanoseconds": 4_413_651_200_609_999.5}, "us", 4_413_651_200_609),
+        ({"nanoseconds": 71, "microseconds": 0.9289999999999999}, "us", 0),
+        # Add the float subtotal to the exact integer subtotal, then truncate once.
+        ({"nanoseconds": 999, "microseconds": 0.9995}, "us", 1),
+        ({"nanoseconds": 500, "microseconds": -1.2}, "us", 0),
+        ({"seconds": 1, "nanoseconds": -1, "milliseconds": 0.5}, "ms", 1_000),
+        ({"nanoseconds": 2**53 + 1, "seconds": 0.0}, "ns", 2**53 + 1),
+        (
+            {"nanoseconds": 2**53 + 1, "seconds": 0.5, "milliseconds": -500.0},
+            "ns",
+            2**53 + 1,
+        ),
+        (
+            {"seconds": 10**10, "nanoseconds": 1_000, "microseconds": 0.0},
+            "us",
+            10**16 + 1,
+        ),
+        ({"days": 200_000, "hours": -4_800_000.0}, "ns", 0),
+        ({"nanoseconds": -(9 * 10**18), "seconds": 1.8e10}, "ns", 9 * 10**18),
+        # Add the float subtotal's integer part exactly, rounding only the fractions.
+        ({"nanoseconds": 2**53 + 1, "microseconds": 0.5}, "ns", 2**53 + 501),
+        ({"nanoseconds": 2**60 + 1, "seconds": 1e-9}, "ns", 2**60 + 2),
+        ({"nanoseconds": 2**60, "microseconds": -0.0005}, "ns", 2**60 - 1),
+        ({"nanoseconds": -(2**60), "microseconds": 0.0005}, "ns", -(2**60) + 1),
+        (
+            {"nanoseconds": 9_100_000_000_000_001_999, "microseconds": 1.5},
+            "us",
+            9_100_000_000_000_003,
+        ),
+        (
+            {"nanoseconds": 1_700_000_000_123_456_789, "seconds": 0.5},
+            "ns",
+            1_700_000_000_623_456_789,
+        ),
+        (
+            {"days": 200_000, "nanoseconds": 1, "hours": -4_800_000.5},
+            "us",
+            -1_799_999_999,
+        ),
+        # Near the Int64 limits.
+        ({"nanoseconds": -(2**63), "microseconds": -0.0005}, "ns", -(2**63)),
+        ({"nanoseconds": 2**63 - 2, "microseconds": 0.0015}, "ns", 2**63 - 1),
+        ({"nanoseconds": 2**63 - 2, "microseconds": 0.0025}, "ns", None),
+        ({"days": 1, "seconds": float("nan")}, "ns", None),
+        ({"milliseconds": float("inf")}, "ms", None),
+        ({"milliseconds": float(2**63)}, "ms", None),
+        ({"milliseconds": float(2**63 - 1024)}, "ms", 2**63 - 1024),
+        ({"milliseconds": float(-(2**63))}, "ms", -(2**63)),
+    ],
+)
+def test_duration_combines_components(
+    components: dict[str, float], unit: TimeUnit, expected: int | None
+) -> None:
+    folded = pl.duration(**components, time_unit=unit)  # type: ignore[arg-type]
+    assert folded.meta.is_literal(allow_aliasing=True)
+    assert pl.select(folded.to_physical())["duration"].item() == expected
+
+    df = pl.DataFrame({k: [v, None] for k, v in components.items()})
+    columns = {k: pl.col(k) for k in components}
+    physical = pl.duration(**columns, time_unit=unit).to_physical()  # type: ignore[arg-type]
+    assert df.select(physical).to_series().to_list() == [expected, None]
+    assert df.head(1).select(physical).item() == expected
+
+
+def test_duration_broadcast_scalars() -> None:
+    df = pl.DataFrame(
+        {"h": [-4_800_000.0, -4_799_999.0, None], "i": [2, -25, 2**61]}
+    ).with_columns(ns=pl.lit(1501), missing=pl.lit(None, dtype=pl.Int64))
+    result = df.select(
+        wide=
```

---

### Incident Patch 2: `af4d900d` (2026-12-15)
**Commit Message**: fix: Don't keep the sorted flag through a wrapping cast that can overflow (#31419)

**File**: `crates/polars-core/src/chunked_array/cast.rs` (modified, +9/-3)
```diff
@@ -10,7 +10,9 @@ use super::flags::StatisticsFlags;
 #[cfg(feature = "dtype-datetime")]
 use crate::prelude::DataType::Datetime;
 use crate::prelude::*;
-use crate::utils::{handle_array_casting_failures, handle_casting_failures};
+use crate::utils::{
+    get_numeric_upcast_supertype_lossless, handle_array_casting_failures, handle_casting_failures,
+};
 
 #[derive(Copy, Clone, Debug, Default, PartialEq, Hash, Eq)]
 #[cfg_attr(feature = "serde-lazy", derive(Serialize, Deserialize))]
@@ -197,11 +199,15 @@ where
                 // maintain sorted if data types
                 // - remain signed
                 // - unsigned -> signed
-                // this may still fail with overflow?
+                // - nothing wraps: other overflow raises or becomes null (caught by the null
+                //   count) but a wrapping cast reorders values unless the target holds them all
                 let to_signed = dtype.is_signed_integer();
                 let unsigned2unsigned =
                     self.dtype().is_unsigned_integer() && dtype.is_unsigned_integer();
-                let allowed = to_signed || unsigned2unsigned;
+                let allowed = (to_signed || unsigned2unsigned)
+                    && (options != CastOptions::Overflowing
+                        || get_numeric_upcast_supertype_lossless(self.dtype(), dtype).as_ref()
+                            == Some(dtype));
 
                 if (allowed)
                     && (s.null_count() == self.null_count())
```

**File**: `py-polars/tests/unit/io/test_parquet.py` (modified, +6/-3)
```diff
@@ -3172,22 +3172,25 @@ def test_conserve_sortedness(
         }
     )
 
-    for col, descending, nulls_last in [("a", False, False), ("c", True, True)]:
+    for col, descending, nulls_first in [("a", False, False), ("c", True, True)]:
         col_idx = df.get_column_index(col)
         f.seek(0)
         pq.write_table(
             df.to_arrow(),
             f,
             sorting_columns=[
-                pq.SortingColumn(col_idx, descending, nulls_last),
+                pq.SortingColumn(col_idx, descending, nulls_first),
             ],
         )
         f.truncate()
         f.seek(0)
 
         plmonkeypatch.setenv("POLARS_VERBOSE", "1")
 
-        df = pl.scan_parquet(f, parallel=parallel).filter(pl.col.f > 1).collect()
+        # drop a middle row, so the null at either end is kept
+        out = pl.scan_parquet(f, parallel=parallel).filter(pl.col.f != 2).collect()
+        assert out[col].null_count() == 1
+        assert out[col].flags["SORTED_DESC" if descending else "SORTED_ASC"]
 
         captured = capfd.readouterr().err
 
```

**File**: `py-polars/tests/unit/operations/test_cast.py` (modified, +39/-0)
```diff
@@ -717,6 +717,45 @@ def test_cast_temporal_in_range_keeps_sorted_flag_30077(
     assert s.cast(to_dtype, strict=False).flags["SORTED_ASC"]
 
 
+@pytest.mark.parametrize("descending", [False, True])
+@pytest.mark.parametrize(
+    ("values", "from_dtype", "to_dtype"),
+    [
+        ([0, 1, 2**32], pl.Int64, pl.Int32),
+        ([1, 2, 2**31], pl.UInt32, pl.Int32),
+        ([1, 2, 256], pl.UInt64, pl.UInt8),
+        ([1.0, 2.0, float("nan")], pl.Float64, pl.Int32),
+    ],
+)
+def test_cast_wrapping_overflow_unsets_sorted_flag(
+    values: list[Any],
+    from_dtype: PolarsDataType,
+    to_dtype: PolarsDataType,
+    descending: bool,
+) -> None:
+    s = pl.Series(values, dtype=from_dtype).sort(descending=descending)
+    assert s.flags["SORTED_DESC" if descending else "SORTED_ASC"]
+
+    # the last value wraps (or NaN becomes 0), so the result is no longer sorted
+    result = s.cast(to_dtype, wrap_numerical=True)
+    assert not result.flags["SORTED_ASC"]
+    assert not result.flags["SORTED_DESC"]
+    assert result.min() == min(result.to_list())
+    assert result.max() == max(result.to_list())
+
+
+@pytest.mark.parametrize(
+    ("from_dtype", "to_dtype"),
+    [(pl.Int32, pl.Int64), (pl.UInt32, pl.Int64), (pl.UInt8, pl.UInt16)],
+)
+def test_cast_wrapping_lossless_keeps_sorted_flag(
+    from_dtype: PolarsDataType, to_dtype: PolarsDataType
+) -> None:
+    # scans cast to a lossless supertype with wrapping (to skip overflow checks)
+    s = pl.Series([None, 1, 2], dtype=from_dtype).sort()
+    assert s.cast(to_dtype, wrap_numerical=True).flags["SORTED_ASC"]
+
+
 def test_cast_integer_to_decimal() -> None:
     s = pl.Series([1, 2, 3])
     result = s.cast(pl.Decimal(10, 2))
```

---

### Incident Patch 3: `94a24914` (2026-12-15)
**Commit Message**: fix: Deadlock in block_in_place_on inside rayon (#31555)

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -3091,6 +3091,7 @@ dependencies = [
  "polars-error",
  "polars-utils",
  "rand",
+ "rayon",
  "slotmap",
  "tokio",
 ]
```

**File**: `crates/polars-async/Cargo.toml` (modified, +1/-0)
```diff
@@ -17,6 +17,7 @@ hwlocality-sys = { workspace = true, optional = true }
 parking_lot = { workspace = true }
 pin-project-lite = { workspace = true }
 rand = { workspace = true }
+rayon = { workspace = true }
 slotmap = { workspace = true }
 tokio = { workspace = true, features = ["rt-multi-thread", "sync", "net", "time"] }
 
```

**File**: `crates/polars-async/src/lib.rs` (modified, +80/-1)
```diff
@@ -1,7 +1,12 @@
+use std::pin::Pin;
+use std::sync::atomic::{AtomicBool, Ordering};
 use std::sync::{Arc, LazyLock};
+use std::task::{Context, Poll, Waker};
+use std::time::Duration;
 
 use polars_error::polars_warn;
 use polars_utils::relaxed_cell::RelaxedCell;
+use polars_utils::with_drop::WithDrop;
 use tokio::runtime::{Builder, Runtime};
 
 use crate::executor::{THREAD_SPAWNED_BY_POLARS_EXECUTOR, is_scheduling_polars_executor_thread};
@@ -74,15 +79,89 @@ impl RuntimeManager {
     /// simultaneously a deadlock may occur.
     pub fn block_in_place_on<F>(&self, future: F) -> F::Output
     where
-        F: Future,
+        F: Future + Send,
+        F::Output: Send,
     {
         if THREAD_SPAWNED_BY_POLARS_EXECUTOR.get() {
             executor::block_in_place(|| self.rt.block_on(future))
+        } else if rayon::current_thread_index().is_some() {
+            self.block_on_rayon_worker(future)
         } else {
             tokio::task::block_in_place(|| self.rt.block_on(future))
         }
     }
 
+    /// Evaluates the future on this rayon worker. If the future has to wait, it continues as a
+    /// task on the async runtime while this worker runs other rayon jobs, so that rayon jobs the
+    /// future waits on can still make progress.
+    fn block_on_rayon_worker<F>(&self, future: F) -> F::Output
+    where
+        F: Future + Send,
+        F::Output: Send,
+    {
+        let mut out = None;
+        let join_result = {
+            let done = AtomicBool::new(false);
+            let waiter = std::thread::current();
+            let mut task = std::pin::pin!(async {
+                out = Some(future.await);
+                done.store(true, Ordering::Release);
+                waiter.unpark();
+            });
+
+            // Many calls finish without waiting, which needs no task.
+            let ready = {
+                let _guard = self.rt.enter();
+                task.as_mut()
+                    .poll(&mut Context::from_waker(Waker::noop()))
+                    .is_ready()
+            };
+            if ready {
+                Ok(())
+            } else {
+                let task: Pin<&mut (dyn Future<Output = ()> + Send + '_)> = task;
+
+                // SAFETY: we wait until the task has finished before returning from here,
+                // after which the runtime no longer accesses it. If for whatever reason we
+                // unwind we abort.
+                let abort = WithDrop::new((), |()| std::process::abort());
+                let task: Pin<&'static mut (dyn Future<Output = ()> + Send)> =
+                    unsafe { std::mem::transmute(task) };
+                let mut handle = self.rt.spawn(task);
+
+                while !handle.is_finished() {
+                    match rayon::yield_now() {
+                        Some(rayon::Yield::Executed) => {},
+                        // Sleep until the task is done, but wake up now and then to run new
+                        // rayon jobs.
+                        Some(rayon::Yield::Idle) if !done.load(Ordering::Acquire) => {
+                            std::thread::park_timeout(Duration::from_millis(1))
+                        },
+                        Some(rayon::Yield::Idle) => std::thread::yield_now(),
+                        None => unreachable!(),
+                    }
+                }
+
+                WithDrop::dismiss(abort);
+                // Unconstrained, as the coop budget could make it return Pending even though
+                // the task has finished.
+                let Poll::Ready(join_result) =
+                    std::pin::pin!(tokio::task::unconstrained(&mut handle))
+                        .poll(&mut Context::from_waker(Waker::noop()))
+                else {
+                    unreachable!()
+                };
+                join_result
+            }
+        };
+
+        match join_result {
+            Ok(()) => out.unwrap(),
+            Err(e) if e.is_panic() => std::panic::resume_unwind(e.into_panic()),
+            Err(e) => panic!("{e}"),
+        }
+    }
+
     /// Blocks this thread to evaluate the given future.
     ///
     /// Panics if the current thread is an async runtime worker thread.
```

**File**: `crates/polars-plan/src/lib.rs` (modified, +1/-0)
```diff
@@ -1,3 +1,4 @@
+#![recursion_limit = "256"]
 #![cfg_attr(docsrs, feature(doc_cfg))]
 #![cfg_attr(feature = "nightly", allow(clippy::needless_pass_by_ref_mut))] // remove once stable
 #![cfg_attr(feature = "nightly", allow(clippy::blocks_in_conditions))] // Remove once stable.
```

**File**: `crates/polars-plan/src/plans/conversion/dsl_to_ir/mod.rs` (modified, +4/-3)
```diff
@@ -142,9 +142,10 @@ async fn fetch_metadata(
 
     // A resolver's schema may call a plugin on a blocking thread, which can't be aborted: it is
     // waited for when anything fails, so that it doesn't keep running after the query returned.
-    let mut futures = FuturesUnordered::<Pin<Box<dyn Future<Output = PolarsResult<()>>>>>::new();
+    let mut futures =
+        FuturesUnordered::<Pin<Box<dyn Future<Output = PolarsResult<()>> + Send>>>::new();
     let mut resolver_futures =
-        FuturesUnordered::<Pin<Box<dyn Future<Output = PolarsResult<()>>>>>::new();
+        FuturesUnordered::<Pin<Box<dyn Future<Output = PolarsResult<()>> + Send>>>::new();
 
     for dsl in lp.into_iter() {
         match dsl {
@@ -211,7 +212,7 @@ async fn fetch_metadata(
 
 /// Runs the futures until the first error.
 async fn run_all(
-    futures: &mut FuturesUnordered<Pin<Box<dyn Future<Output = PolarsResult<()>>>>>,
+    futures: &mut FuturesUnordered<Pin<Box<dyn Future<Output = PolarsResult<()>> + Send>>>,
 ) -> PolarsResult<()> {
     use futures::stream::StreamExt;
     while let Some(result) = futures.next().await {
```

**File**: `crates/polars-plan/src/plans/optimizer/call_dsl_resolvers.rs` (modified, +4/-2)
```diff
@@ -33,7 +33,7 @@ pub(super) fn call_dsl_resolvers(
     opt_flags: OptFlags,
     hooks: ExecutionHooks,
 ) -> PolarsResult<()> {
-    let mut resolve_tasks: FuturesUnordered<Pin<Box<dyn Future<Output = _>>>> =
+    let mut resolve_tasks: FuturesUnordered<Pin<Box<dyn Future<Output = _> + Send>>> =
         FuturesUnordered::new();
     // We can have same args pointing to same cache. This means the same resolver was referenced
     // multiple times in the plan, but were not CSE'd, so we must split the caches.
@@ -376,7 +376,9 @@ pub(super) fn call_dsl_resolvers(
 /// when another one failed. A resolver may call a plugin on a blocking thread, which can't be
 /// aborted: it should not keep running after the query has returned its error, but one that never
 /// returns must not hang the error.
-fn drain_resolve_tasks<T>(resolve_tasks: &mut FuturesUnordered<Pin<Box<dyn Future<Output = T>>>>) {
+fn drain_resolve_tasks<T>(
+    resolve_tasks: &mut FuturesUnordered<Pin<Box<dyn Future<Output = T> + Send>>>,
+) {
     if !resolve_tasks.is_empty()
         && ASYNC.block_in_place_on(crate::utils::drain_bounded(resolve_tasks))
         && verbose()
```

**File**: `crates/polars-plan/src/plans/optimizer/expand_datasets.rs` (modified, +5/-6)
```diff
@@ -7,7 +7,7 @@ use std::sync::Arc;
 use std::sync::Mutex;
 
 use futures::StreamExt;
-use futures::future::LocalBoxFuture;
+use futures::future::BoxFuture;
 use futures::stream::FuturesUnordered;
 use polars_core::config;
 use polars_core::error::{PolarsResult, polars_bail, polars_ensure};
@@ -49,8 +49,7 @@ pub(super) fn expand_datasets(
     prune_hive_filters: bool,
     apply_scan_predicate_to_scan_ir: ApplyScanPredicateFn,
 ) -> PolarsResult<()> {
-    // Polled locally by block_in_place_on; the continuations do not need Send.
-    let mut expansion_tasks: FuturesUnordered<LocalBoxFuture<'static, (Node, PolarsResult<IR>)>> =
+    let mut expansion_tasks: FuturesUnordered<BoxFuture<'static, (Node, PolarsResult<IR>)>> =
         FuturesUnordered::new();
     let mut hive_filter_nodes = Vec::new();
 
@@ -282,11 +281,11 @@ fn expand_concurrently(
     scans: Vec<(Node, Option<Arc<[PlSmallStr]>>)>,
     ir_arena: &mut Arena<IR>,
     expr_arena: &Arena<AExpr>,
-    mut on_expanded: impl FnMut(&mut Arena<IR>, Node, PolarsResult<IR>) -> PolarsResult<()>,
+    mut on_expanded: impl FnMut(&mut Arena<IR>, Node, PolarsResult<IR>) -> PolarsResult<()> + Send,
 ) -> PolarsResult<()> {
     let py_scan_resolve_threadpool =
         Arc::new(PyScanResolveThreadPool::new_scan_resolve_thread_pool());
-    let mut expansion_tasks: FuturesUnordered<LocalBoxFuture<'static, (Node, PolarsResult<IR>)>> =
+    let mut expansion_tasks: FuturesUnordered<BoxFuture<'static, (Node, PolarsResult<IR>)>> =
         FuturesUnordered::new();
 
     for (node, columns) in scans {
@@ -490,7 +489,7 @@ fn spawn_expansion(
     ir: IR,
     args: DatasetScanArgs,
     py_scan_resolve_threadpool: Arc<PyScanResolveThreadPool>,
-) -> LocalBoxFuture<'static, (Node, PolarsResult<IR>)> {
+) -> BoxFuture<'static, (Node, PolarsResult<IR>)> {
     assert!(matches!(ir, IR::Scan { .. }));
 
     let handle = AbortOnDropHandle(ASYNC.spawn_blocking(move || {
```

#### Recent Merged Pull Requests:
- **PR #31642** (closed): feat: add lsuffix and rsuffix support to join (@ChickenisLegit)
- **PR #31641** (2026-12-15): feat: Cherry pick PR#31547 onto 2026-12-01 nanook backport branch (@lun3x)
- **PR #31631** (2026-12-15): fix: Raise if the current snapshot of an Iceberg table is missing (@kdn36)
- **PR #31620** (2026-12-15): feat: Read Iceberg deletion vectors natively (@kdn36)
- **PR #31617** (2026-12-14): perf: Fill the tail of the merge indicator with one `resize` (@dsprenkels)
- **PR #31616** (2026-12-14): refactor: Replace `contains_dtype_recursive` with `satisfies_recursive` (@dsprenkels)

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

## X. Make `pl.duration` overflow-safe, constant-fold it exactly as it evaluates, and 

**RULE**:
When implementing operations in `crates/polars-core/src/chunked_array/temporal/duration.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pola-rs/polars. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `71a13c0d`: Make `pl.duration` overflow-safe, constant-fold it exactly as it evaluates, and speed it up. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/polars-core/src/chunked_array/temporal/duration.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::cmp::Ordering;

use polars_arrow::array::{PrimitiveArray, Splitable};
use polars_arrow::bitmap::Bitmap;
use polars_arrow::compute::utils::combine_validities_and;
use polars_arrow::temporal_conversions::{NANOSECONDS, NANOSECONDS_IN_DAY};
use polars_compute::min_max::MinMaxKernel;
use polars_utils::broadcast::broadcast_len;
use crate::chunked_array::ops::arity::{broadcast_binary_elementwise, unary_elementwise};

/// Nanoseconds in each (weeks, days, hours, minutes, seconds, milliseconds,
/// microseconds, nanoseconds) component of [`impl_duration`].
const COMPONENT_NS: [i64; 8] = [
    7 * NANOSECONDS_IN_DAY,
    NANOSECONDS_IN_DAY,
    3_600 * NANOSECONDS,
    60 * NANOSECONDS,
    NANOSECONDS,
    TimeUnit::Milliseconds.nanoseconds(),
    TimeUnit::Microseconds.nanoseconds(),
    1,
];

/// The duration in `time_unit` of the (weeks, days, hours, minutes, seconds, milliseconds,
/// microseconds, nanoseconds) inputs: the exact integer sum plus the float sum (summed in float
/// precision), truncated once; null where the total does not fit. Integer inputs must fit Int64
/// (the type coercion and the literal fold both cast them to it).
pub fn impl_duration(s: &[Column], time_
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `71a13c0d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
