# Domain G — Architecture Intelligence: Architecture Intelligence: pola-rs-polars-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pola-rs-polars-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T19:24:18.556Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pola-rs-polars-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pola-rs-polars-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T19:24:18.556Z`  
> **Learning ID**: `LEARN-EVO-pola-rs-polars-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), B (Product Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pola-rs-polars-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pola-rs-polars-learnings.md`  
> **Source**: github ([https://github.com/pola-rs/polars](https://github.com/pola-rs/polars))  
> **Source Version**: `a241f8b7`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T19:24:02.529Z  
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
> **Harvest Timestamp**: 2026-12-22T19:24:02.520Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pola-rs/polars`
- **Description**: Extremely fast Query Engine for DataFrames, written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 40848 stars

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
- **Issue #31713** (2026-12-22): **Float32/Float16 group_by sum loses a large part of the total in large groups**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import numpy as np import polars as pl  print("polars", pl.__version__, "threads", pl.thread_pool_size()) rng = np.random.default_rng(0) columns = {     "float32 ones": np.ones(20_000_000, np.float32),     "float32 prices": np.round(rng.uniform(1, 100, 10_000_000), 2).astype(np.float32),     "float16 ones": np.ones(5_000, np.float16), } for name, x in columns.items():     df = pl.DataFrame({"g": np.zeros(len(x), np.int32), "x": x})     print(         f"{name:14s}  exact {x.astype(np.float64).sum():.1f}"         f"  Series.sum() {df['x'].sum():.1f}"         f"  group_by sum {df.group_by('g').agg(pl.col('x').sum()).item(0, 'x'):.1f}"     ) ```  Run as `for t in 1 2 8; do POLARS_MAX_THREADS=$t python repro.py; done`:  ``` polars 2.2.0 threads 1 float32 ones    exact 20000000.0  Series.sum() 20000000.0  group_by sum 16777216.0 float32 prices  exact 504928879.5  Series.sum() 504928896.0  group_by sum 504284896.0 float16 ones    exact 5000.0  Series.sum() 5000.0  group_by sum 2048.0 polars 2.2.0 threads 2 float32 ones    exact 20000000.0  Series.sum() 20000000.0  group_by sum 20000000.0 float32 prices  exact 504928879.5  Series.sum() 504928896.0  group_by sum 504373696.0 float16 ones    exact 5000.0  Series.sum() 5000.0  group_by sum 4096.0 polars 2.2.0 threads

- **Issue #31695** (2026-12-18): **Dynamic partition overwrite keeps old rows of uuid identity partitions**
  *Symptoms*: ### Reproducible example  ```python import tempfile import uuid  import polars as pl from pyiceberg.catalog.sql import SqlCatalog from pyiceberg.partitioning import PartitionField, PartitionSpec from pyiceberg.schema import Schema from pyiceberg.transforms import IdentityTransform from pyiceberg.types import LongType, NestedField, UUIDType  d = tempfile.mkdtemp() catalog = SqlCatalog("c", uri=f"sqlite:///{d}/c.db", warehouse=f"file://{d}") catalog.create_namespace("ns") table = catalog.create_table(     "ns.t",     Schema(NestedField(1, "u", UUIDType()), NestedField(2, "id", LongType())),     partition_spec=PartitionSpec(PartitionField(1, 1000, IdentityTransform(), "u")), ) u1, u2 = uuid.UUID(int=1).bytes, uuid.UUID(int=2).bytes pl.LazyFrame({"u": [u1, u2], "id": [1, 7]}).sink_iceberg(table, mode="append") pl.LazyFrame({"u": [u1], "id": [2]}).sink_iceberg(     table, mode="overwrite", partition_overwrite="dynamic" ) print(sorted(pl.scan_iceberg(table).collect()["id"]))  # [1, 2, 7], expected [2, 7] ```  ### Issue description  A dynamic partition overwrite of a table partitioned by `identity` on a `uuid` column keeps the old rows of the written partition. The overwrite succeeds without an error.  The cause is upstream. PyIceberg 0.12.0 reads `uuid` partition values from manifests as `uuid.UUID`, while its literals hold the 16 bytes, so its partition filter never matches. PyIceberg's own `table.scan(row_filter=EqualTo("u", ...))` plans no files either. This is fixed in apache/i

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

### Incident Patch 1: `a241f8b7` (2026-12-22)
**Commit Message**: fix: Raise on temporal values beyond `chrono` range (#31423)

**File**: `crates/polars-core/src/fmt.rs` (modified, +5/-1)
```diff
@@ -1192,8 +1192,12 @@ impl Display for AnyValue<'_> {
             AnyValue::StringOwned(v) => write!(f, "{}", format_args!("\"{v}\"")),
             AnyValue::Binary(d) => format_blob(f, d),
             AnyValue::BinaryOwned(d) => format_blob(f, d),
+            // (dates beyond chrono's range have no calendar form, so show the raw days)
             #[cfg(feature = "dtype-date")]
-            AnyValue::Date(v) => write!(f, "{}", date32_to_date(*v)),
+            AnyValue::Date(v) => match date32_to_date_opt(*v) {
+                Some(date) => write!(f, "{date}"),
+                None => write!(f, "{v}d"),
+            },
             #[cfg(feature = "dtype-datetime")]
             AnyValue::Datetime(v, tu, tz) => fmt_datetime(f, *v, *tu, *tz),
             #[cfg(feature = "dtype-datetime")]
```

**File**: `crates/polars-python/src/conversion/any_value.rs` (modified, +4/-8)
```diff
@@ -19,7 +19,6 @@ use polars_core::series::union_variant_of_kind;
 use polars_core::utils::any_values_to_supertype_and_n_dtypes;
 #[cfg(feature = "dtype-map")]
 use polars_core::utils::polars_arrow::array::{MAP_KEY_NAME, MAP_VALUE_NAME};
-use polars_core::utils::polars_arrow::temporal_conversions::date32_to_date;
 use polars_utils::aliases::PlFixedStateQuality;
 use pyo3::exceptions::{PyOverflowError, PyTypeError, PyValueError};
 use pyo3::prelude::*;
@@ -33,7 +32,8 @@ use pyo3::types::{
 use pyo3::{IntoPyObjectExt, PyTypeCheck, intern};
 
 use super::datetime::{
-    datetime_to_py_object, elapsed_offset_to_timedelta, nanos_since_midnight_to_naivetime,
+    datetime_to_py_object, days_to_naive_date, elapsed_offset_to_timedelta,
+    nanos_since_midnight_to_naivetime,
 };
 use super::{ObjectValue, Wrap, struct_dict};
 use crate::error::PyPolarsErr;
@@ -99,19 +99,15 @@ pub(crate) fn any_value_into_py_object<'py>(
         AnyValue::CategoricalOwned(cat, map) | AnyValue::EnumOwned(cat, map) => unsafe {
             map.cat_to_str_unchecked(cat).into_bound_py_any(py)
         },
-        AnyValue::Date(v) => {
-            let date = date32_to_date(v);
-            date.into_bound_py_any(py)
-        },
+        AnyValue::Date(v) => days_to_naive_date(v)?.into_bound_py_any(py),
         AnyValue::Datetime(v, time_unit, time_zone) => {
             datetime_to_py_object(py, v, time_unit, time_zone)
         },
         AnyValue::DatetimeOwned(v, time_unit, time_zone) => {
             datetime_to_py_object(py, v, time_unit, time_zone.as_ref().map(AsRef::as_ref))
         },
         AnyValue::Duration(v, time_unit) => {
-            let time_delta = elapsed_offset_to_timedelta(v, time_unit);
-            time_delta.into_bound_py_any(py)
+            elapsed_offset_to_timedelta(v, time_unit)?.into_bound_py_any(py)
         },
         AnyValue::Time(v) => nanos_since_midnight_to_naivetime(v).into_bound_py_any(py),
         AnyValue::Array(v, _) | AnyValue::List(v) => PySeries::new(v).to_list(py),
```

**File**: `crates/polars-python/src/conversion/chunked_array.rs` (modified, +20/-15)
```diff
@@ -1,18 +1,30 @@
 use chrono::NaiveTime;
 use polars_compute::decimal::DecimalFmtBuffer;
-use polars_core::utils::polars_arrow::temporal_conversions::date32_to_date;
 use pyo3::BoundObject;
 use pyo3::prelude::*;
 use pyo3::types::{PyBytes, PyList, PyNone};
 
 use super::datetime::{
-    datetime_to_py_object, elapsed_offset_to_timedelta, nanos_since_midnight_to_naivetime,
+    datetime_to_py_object, days_to_naive_date, elapsed_offset_to_timedelta,
+    nanos_since_midnight_to_naivetime,
 };
 use super::struct_dict;
 use crate::interned;
 use crate::prelude::*;
 use crate::py_modules::pl_utils;
 
+struct Fallible<T>(PyResult<T>);
+
+impl<'py, T: IntoPyObject<'py>> IntoPyObject<'py> for Fallible<T> {
+    type Target = T::Target;
+    type Output = T::Output;
+    type Error = PyErr;
+
+    fn into_pyobject(self, py: Python<'py>) -> PyResult<Self::Output> {
+        self.0?.into_pyobject(py).map_err(Into::into)
+    }
+}
+
 impl<'py> IntoPyObject<'py> for &Wrap<&StringChunked> {
     type Target = PyList;
     type Output = Bound<'py, Self::Target>;
@@ -70,7 +82,7 @@ impl<'py> IntoPyObject<'py> for &Wrap<&DurationChunked> {
             .0
             .physical()
             .iter()
-            .map(|opt_v| opt_v.map(|v| elapsed_offset_to_timedelta(v, time_unit)));
+            .map(|opt_v| opt_v.map(|v| Fallible(elapsed_offset_to_timedelta(v, time_unit))));
         PyList::new(py, iter)
     }
 }
@@ -83,17 +95,10 @@ impl<'py> IntoPyObject<'py> for &Wrap<&DatetimeChunked> {
     fn into_pyobject(self, py: Python<'py>) -> Result<Self::Output, Self::Error> {
         let time_zone = self.0.time_zone().as_ref();
         let time_unit = self.0.time_unit();
-        let objects = self
-            .0
-            .physical()
-            .iter()
-            .map(|opt_v| {
-                opt_v
-                    .map(|v| datetime_to_py_object(py, v, time_unit, time_zone))
-                    .transpose()
-            })
-            .collect::<PyResult<Vec<_>>>()?;
-        PyList::new(py, objects)
+        let iter = self.0.physical().iter().map(|opt_v| {
+            opt_v.map(|v| Fallible(datetime_to_py_object(py, v, time_unit, time_zone)))
+        });
+        PyList::new(py, iter)
     }
 }
 
@@ -126,7 +131,7 @@ impl<'py> IntoPyObject<'py> for &Wrap<&DateChunked> {
             .0
             .physical()
             .iter()
-            .map(|opt_v| opt_v.map(date32_to_date));
+            .map(|opt_v| opt_v.map(|v| Fallible(days_to_naive_date(v))));
         PyList::new(py, iter)
     }
 }
```

**File**: `crates/polars-python/src/conversion/datetime.rs` (modified, +82/-41)
```diff
@@ -2,71 +2,112 @@
 
 use std::str::FromStr;
 
-use chrono::{DateTime, Datelike, FixedOffset, NaiveDateTime, NaiveTime, TimeDelta, TimeZone as _};
+use chrono::{Datelike, FixedOffset, NaiveDate, NaiveTime, TimeDelta, TimeZone as _};
 use chrono_tz::Tz;
 use polars::datatypes::TimeUnit;
 use polars_core::datatypes::TimeZone;
+use polars_core::utils::polars_arrow::temporal_conversions::date32_to_date_opt;
+use pyo3::exceptions::{PyOverflowError, PyValueError};
 use pyo3::types::PyAnyMethods;
-use pyo3::{Bound, IntoPyObjectExt, PyAny, PyResult, Python, intern};
+use pyo3::{Bound, IntoPyObject, IntoPyObjectExt, PyAny, PyErr, PyResult, Python, intern};
 
 use crate::error::PyPolarsErr;
 use crate::py_modules::pl_utils;
 
-pub fn elapsed_offset_to_timedelta(elapsed: i64, time_unit: TimeUnit) -> TimeDelta {
-    let (in_second, nano_multiplier) = match time_unit {
-        TimeUnit::Nanoseconds => (1_000_000_000, 1),
-        TimeUnit::Microseconds => (1_000_000, 1_000),
-        TimeUnit::Milliseconds => (1_000, 1_000_000),
-    };
-    let mut elapsed_sec = elapsed / in_second;
-    let mut elapsed_nanos = nano_multiplier * (elapsed % in_second);
-    if elapsed_nanos < 0 {
-        // TimeDelta expects nanos to always be positive.
-        elapsed_sec -= 1;
-        elapsed_nanos += 1_000_000_000;
+/// Convert a duration to a [`TimeDelta`], raising `OverflowError` for `i64::MIN` milliseconds
+/// (`TimeDelta`'s range is ±`i64::MAX` ms).
+pub fn elapsed_offset_to_timedelta(elapsed: i64, time_unit: TimeUnit) -> PyResult<TimeDelta> {
+    match time_unit {
+        TimeUnit::Nanoseconds => Some(TimeDelta::nanoseconds(elapsed)),
+        TimeUnit::Microseconds => Some(TimeDelta::microseconds(elapsed)),
+        TimeUnit::Milliseconds => TimeDelta::try_milliseconds(elapsed),
     }
-    TimeDelta::new(elapsed_sec, elapsed_nanos as u32).unwrap()
+    .ok_or_else(|| {
+        PyOverflowError::new_err(format!(
+            "duration out of range: {elapsed}{}",
+            time_unit.to_ascii()
+        ))
+    })
+}
+
+/// Whether a date or (local) datetime is within Python's range (years 1-9999).
+fn in_python_range(value: &impl Datelike) -> bool {
+    (1..=9999).contains(&value.year())
 }
 
-/// Convert time-units-since-epoch to a more structured object.
-pub fn timestamp_to_naive_datetime(since_epoch: i64, time_unit: TimeUnit) -> NaiveDateTime {
-    DateTime::UNIX_EPOCH.naive_utc() + elapsed_offset_to_timedelta(since_epoch, time_unit)
+fn datetime_out_of_range(since_epoch: i64, time_unit: TimeUnit) -> PyErr {
+    PyValueError::new_err(format!(
+        "datetime out of range: {since_epoch}{}",
+        time_unit.to_ascii()
+    ))
+}
+
+/// Convert days-since-epoch to a date, raising `ValueError` beyond Python's range.
+pub fn days_to_naive_date(days: i32) -> PyResult<NaiveDate> {
+    date32_to_date_opt(days)
+        .filter(in_python_range)
+        .ok_or_else(|| PyValueError::new_err(format!("date out of range: {days}d")))
 }
 
 /// Convert nanoseconds-since-midnight to a more structured object.
 pub fn nanos_since_midnight_to_naivetime(nanos_since_midnight: i64) -> NaiveTime {
-    NaiveTime::from_hms_opt(0, 0, 0).unwrap()
-        + elapsed_offset_to_timedelta(nanos_since_midnight, TimeUnit::Nanoseconds)
+    NaiveTime::MIN + TimeDelta::nanoseconds(nanos_since_midnight)
+}
+
+fn local_datetime_to_py<'py>(
+    py: Python<'py>,
+    dt: impl Datelike + IntoPyObject<'py>,
+    v: i64,
+    tu: TimeUnit,
+) -> PyResult<Bound<'py, PyAny>> {
+    if !in_python_range(&dt) {
+        return Err(datetime_out_of_range(v, tu));
+    }
+    dt.into_bound_py_any(py)
 }
 
+/// Convert a timestamp to a Python `datetime`, checking the year in local time.
 pub fn datetime_to_py_object<'py>(
     py: Python<'py>,
     v: i64,
     tu: TimeUnit,
     tz: Option<&TimeZone>,
 ) -> PyResult<Bound<'py, PyAny>> {
-    if let Some(time_zone) = tz {
-        if let Ok(tz) = Tz::from_str(time_zone) {
-            let utc_datetime = DateTime::UNIX_EPOCH + elapsed_offset_to_timedelta(v, tu);
-            if utc_datetime.year() >= 2100 {
-                // chrono-tz does not support dates after 2100
-                // https://github.com/chronotope/chrono-tz/issues/135
-                pl_utils(py)
-                    .bind(py)
-                    .getattr(intern!(py, "to_py_datetime"))?
-                    .call1((v, tu.to_ascii(), time_zone.as_str()))
-            } else {
-                let datetime = utc_datetime.with_timezone(&tz);
-                datetime.into_bound_py_any(py)
-            }
-        } else if let Ok(tz) = FixedOffset::from_str(time_zone) {
-            let naive_datetime = timestamp_to_naive_datetime(v, tu);
-            let datetime = tz.from_utc_datetime(&naive_datetime);
-            datetime.into_bound_py_any(py)
-        } else {
-            Err(PyPolarsErr::Other(format!("Could not parse timezone: {time_zone}")).into())
+    let utc = tu
+        .timestamp_to_datetime_opt(v)
+        .ok_or_else
```

**File**: `py-polars/src/polars/_utils/convert.py` (modified, +6/-1)
```diff
@@ -159,7 +159,12 @@ def to_py_datetime(
     if time_zone is None:
         return EPOCH + td
     else:
-        dt = EPOCH_UTC + td
+        try:
+            dt = EPOCH_UTC + td
+        except OverflowError:
+            # a UTC date just beyond year 9999 can still be in range locally
+            dt = EPOCH_UTC + (td - timedelta(days=1))
+            return _localize_datetime(dt, time_zone) + timedelta(days=1)
         return _localize_datetime(dt, time_zone)
 
 
```

**File**: `py-polars/tests/unit/datatypes/test_temporal.py` (modified, +104/-0)
```diff
@@ -2699,3 +2699,107 @@ def test_string_to_temporal_cast_unsupported() -> None:
         InvalidOperationError, match=r"^casting from string to time is not supported\."
     ):
         pl.Series(["10:30:45"]).cast(pl.Time)
+
+
+@pytest.mark.parametrize(
+    ("value", "dtype", "exception"),
+    [
+        # beyond chrono's range, or at its minimum with a negative offset
+        (2**31 - 1, pl.Date, ValueError),
+        (-(2**31), pl.Date, ValueError),
+        (2**62, pl.Datetime("ms"), ValueError),
+        (-(2**62), pl.Datetime("ms", "UTC"), ValueError),
+        (-8334601228800000, pl.Datetime("ms", "America/New_York"), ValueError),
+        # outside years 1-9999 in UTC
+        (-719163, pl.Date, ValueError),
+        (2932897, pl.Date, ValueError),
+        (253402300800000, pl.Datetime("ms"), ValueError),
+        (253402300800000, pl.Datetime("ms", "Asia/Kolkata"), ValueError),
+        # outside years 1-9999 only after applying the offset
+        (253402297200000, pl.Datetime("ms", "Asia/Kolkata"), ValueError),
+        (-62135596800000, pl.Datetime("ms", "America/New_York"), ValueError),
+        # the minimum i64 is one millisecond below chrono's TimeDelta range
+        (-(2**63), pl.Duration("ms"), OverflowError),
+    ],
+)
+def test_temporal_out_of_range_raises_on_conversion(
+    value: int, dtype: PolarsDataType, exception: type[Exception]
+) -> None:
+    s = pl.Series([None, 0, value]).cast(dtype)
+    with pytest.raises(exception, match="out of range"):
+        s.to_list()
+    with pytest.raises(exception, match="out of range"):
+        s[-1]
+
+
+@pytest.mark.parametrize(
+    ("value", "dtype", "expected"),
+    [
+        (-719162, pl.Date, "0001-01-01"),
+        (2932896, pl.Date, "9999-12-31"),
+        (-62135596800000, pl.Datetime("ms"), "0001-01-01T00:00:00"),
+        (253402300799999, pl.Datetime("ms"), "9999-12-31T23:59:59.999000"),
+        (-62135596800000, pl.Datetime("ms", "UTC"), "0001-01-01T00:00:00+00:00"),
+        # the corresponding UTC years are 0 and 10000
+        (-62135600400000, pl.Datetime("ms", "Etc/GMT-1"), "0001-01-01T00:00:00+01:00"),
+        (253402300800000, pl.Datetime("ms", "Etc/GMT+1"), "9999-12-31T23:00:00-01:00"),
+        (
+            253402280999999,
+            pl.Datetime("ms", "Asia/Kolkata"),
+            "9999-12-31T23:59:59.999000+05:30",
+        ),
+        (
+            -62135578800000,
+            pl.Datetime("ms", "America/New_York"),
+            "0001-01-01T00:03:58-04:56:02",
+        ),
+    ],
+)
+def test_temporal_at_python_range_limits_converts(
+    value: int, dtype: PolarsDataType, expected: str
+) -> None:
+    s = pl.Series([None, value]).cast(dtype)
+    null, result = s.to_list()
+    assert null is None
+    assert result.isoformat() == s[-1].isoformat() == expected
+
+
+@pytest.mark.parametrize(
+    ("time_zone", "valid_iso", "invalid"),
+    [
+        # chrono and python year limits at each fixed offset
+        (
+            "+05:30",
+            "9999-12-31T23:59:59.999+05:30",
+            [2**62, 8210266876799999, 253402297200000],
+        ),
+        (
+            "-05:30",
+            "0001-01-01T00:00-05:30",
+            [-(2**62), -8334601228800000, -62135596800000],
+        ),
+    ],
+)
+def test_fixed_offset_datetime_out_of_range_raises_on_conversion(
+    time_zone: str,
+    valid_iso: str,
+    invalid: list[int],
+    plmonkeypatch: PlMonkeyPatch,
+) -> None:
+    # fixed offsets have no `Etc/GMT` form, so are only accepted from Arrow when set
+    plmonkeypatch.setenv("POLARS_IGNORE_TIMEZONE_PARSE_ERROR", "1")
+    valid = datetime.fromisoformat(valid_iso)
+    valid_ms = (valid - datetime(1970, 1, 1, tzinfo=UTC)) // timedelta(milliseconds=1)
+    s = pl.Series(pa.array([valid_ms, *invalid], pa.timestamp("ms", tz=time_zone)))
+    assert s[0] == valid
+    assert s[0].utcoffset() == valid.utcoffset()
+    for idx in range(1, len(s)):
+        with pytest.raises(ValueError, match="out of range"):
+            s[idx]
+    with pytest.raises(ValueError, match="out of range"):
+        s.to_list()
+
+
+def test_date_beyond_chrono_range_repr() -> None:
+    s = pl.Series([-(2**31), 0, 2**31 - 1]).cast(pl.Date)
+    assert "\t-2147483648d\n\t1970-01-01\n\t2147483647d\n" in repr(s)
```

**File**: `py-polars/tests/unit/series/test_item.py` (modified, +1/-3)
```diff
@@ -1,7 +1,6 @@
 from __future__ import annotations
 
 import datetime
-import sys
 
 import pytest
 
@@ -41,8 +40,7 @@ def test_df_item_out_of_bounds(index: int, s: pl.Series) -> None:
         s.item(index)
 
 
-@pytest.mark.skipif(sys.version_info < (3, 14, 0), reason="Version specific error")
 def test_series_item_out_of_range_date() -> None:
     s = pl.Series([datetime.date(9999, 12, 31)]).dt.offset_by("1d")
-    with pytest.raises(ValueError, match="year must be in"):
+    with pytest.raises(ValueError, match="date out of range"):
         s.item()
```

**File**: `py-polars/tests/unit/series/test_to_list.py` (modified, +1/-1)
```diff
@@ -26,5 +26,5 @@ def test_to_list(s: pl.Series) -> None:
 
 def test_series_to_list_out_of_range_datetime() -> None:
     s = pl.Series([datetime.datetime(9999, 12, 31)]).dt.offset_by("1d")
-    with pytest.raises(ValueError, match="year"):
+    with pytest.raises(ValueError, match="datetime out of range"):
         s.to_list()
```

---

### Incident Patch 2: `751b09c2` (2026-12-22)
**Commit Message**: fix: Sum all floats as f64 in group_by (#31747)

**File**: `crates/polars-expr/src/reduce/sum.rs` (modified, +88/-31)
```diff
@@ -1,14 +1,13 @@
 use std::borrow::Cow;
 
-use num_traits::{NumCast, Zero};
+use num_traits::{AsPrimitive, Zero};
 use polars_arrow::array::PrimitiveArray;
 #[cfg(feature = "dtype-decimal")]
 use polars_compute::decimal::{DEC128_MAX_PREC, dec128_fits};
 use polars_compute::float_sum::FloatSum;
 use polars_core::error::constants::LENGTH_LIMIT_MSG;
 use polars_core::prelude::sum_output_dtype;
-use polars_core::with_match_physical_numeric_polars_type;
-use polars_utils::float::IsFloat;
+use polars_core::with_match_physical_integer_polars_type;
 use polars_utils::index::{idxsize_to_u64, idxsize_try_from};
 
 use super::*;
@@ -35,8 +34,24 @@ pub fn new_sum_reduction(
 
     Ok(match dtype {
         Boolean => new_reduction(dtype, BoolSumReducer, null_on_empty),
-        _ if dtype.is_primitive_numeric() => {
-            with_match_physical_numeric_polars_type!(dtype.to_physical(), |$T| {
+        #[cfg(feature = "dtype-f16")]
+        Float16 => new_reduction(
+            dtype,
+            FloatSumReducer::<Float16Type>(PhantomData),
+            null_on_empty,
+        ),
+        Float32 => new_reduction(
+            dtype,
+            FloatSumReducer::<Float32Type>(PhantomData),
+            null_on_empty,
+        ),
+        Float64 => new_reduction(
+            dtype,
+            FloatSumReducer::<Float64Type>(PhantomData),
+            null_on_empty,
+        ),
+        _ if dtype.is_integer() => {
+            with_match_physical_integer_polars_type!(dtype.to_physical(), |$T| {
                 new_reduction(dtype, NumSumReducer::<$T>(PhantomData), null_on_empty)
             })
         },
@@ -71,8 +86,7 @@ impl<T> Clone for NumSumReducer<T> {
 impl<T> Reducer for NumSumReducer<T>
 where
     T: PolarsNumericType,
-    <T as PolarsNumericType>::Native: SumCast + FloatSum<f64>,
-    ChunkedArray<T>: ChunkAgg<T::Native>,
+    <T as PolarsNumericType>::Native: SumCast,
 {
     type Dtype = T;
     type Value = <T::Native as SumCast>::Sum;
@@ -98,37 +112,85 @@ where
     }
 
     fn reduce_ca(&self, v: &mut Self::Value, ca: &ChunkedArray<Self::Dtype>, _seq_id: u64) {
-        if T::Native::is_float() {
-            *v += ChunkAgg::sum(ca).map(Into::into).unwrap_or(Zero::zero());
-        } else {
-            for arr in ca.downcast_iter() {
-                if arr.has_nulls() {
-                    for x in arr.iter() {
-                        *v += x.copied().map(Into::into).unwrap_or(Zero::zero());
-                    }
-                } else {
-                    for x in arr.values_iter().copied() {
-                        *v += x.into();
-                    }
+        for arr in ca.downcast_iter() {
+            if arr.has_nulls() {
+                for x in arr.iter() {
+                    *v += x.copied().map(Into::into).unwrap_or(Zero::zero());
+                }
+            } else {
+                for x in arr.values_iter().copied() {
+                    *v += x.into();
                 }
             }
         }
     }
 
+    fn finish(
+        &self,
+        v: Vec<Self::Value>,
+        m: Option<Bitmap>,
+        dtype: &DataType,
+    ) -> PolarsResult<Series> {
+        let arr = Box::new(PrimitiveArray::from_vec(v).with_validity(m));
+        Ok(unsafe {
+            Series::from_chunks_and_dtype_unchecked(
+                PlSmallStr::EMPTY,
+                vec![arr],
+                &sum_output_dtype(dtype),
+            )
+        })
+    }
+}
+
+/// Sums float values in f64, rounding to the input type on `finish()`.
+struct FloatSumReducer<T>(PhantomData<T>);
+impl<T> Clone for FloatSumReducer<T> {
+    fn clone(&self) -> Self {
+        Self(PhantomData)
+    }
+}
+
+impl<T> Reducer for FloatSumReducer<T>
+where
+    T: PolarsNumericType,
+    T::Native: FloatSum<f64> + AsPrimitive<f64>,
+    f64: AsPrimitive<T::Native>,
+    ChunkedArray<T>: ChunkAgg<T::Native>,
+{
+    type Dtype = T;
+    type Value = f64;
+    const ORDER_INDEPENDENT: bool = true;
+
+    #[inline(always)]
+    fn init(&self) -> Self::Value {
+        0.0
+    }
+
+    #[inline(always)]
+    fn combine(&self, a: &mut Self::Value, b: &Self::Value) {
+        *a += *b;
+    }
+
+    #[inline(always)]
+    fn reduce_one(&self, a: &mut Self::Value, b: Option<T::Native>, _seq_id: u64) {
+        *a += b.map_or(0.0, |x| x.as_());
+    }
+
+    fn reduce_ca(&self, v: &mut Self::Value, ca: &ChunkedArray<Self::Dtype>, _seq_id: u64) {
+        *v += ChunkAgg::_sum_as_f64(ca);
+    }
+
     #[inline(always)]
     unsafe fn reduce_range(
         &self,
         v: &mut Self::Value,
         arr: &PrimitiveArray<T::Native>,
         start: usize,
         len: usize,
-        seq_id: u64,
+        _seq_id: u64,
     ) -> bool {
-        if !T::Native::is_f64() {
-            return unsafe { reduce_range_per_row(self, v, arr, start, len, seq_id) };
-        }
         let (sum, num_valid) = unsafe { float_sum_range(arr, start, len) };
-        *v += <Self::Value as NumCast>::from(sum).unwrap();
+       
```

**File**: `py-polars/tests/unit/operations/test_group_by.py` (modified, +21/-0)
```diff
@@ -4063,3 +4063,24 @@ def test_group_by_keys_without_input_columns_31324() -> None:
     assert_frame_equal(
         q.collect(), pl.DataFrame(schema={"k": pl.Int64, "x": pl.List(pl.Int32)})
     )
+
+
+@pytest.mark.parametrize(
+    ("dtype", "start"),
+    [(pl.Float16, 2048.0), (pl.Float32, 2.0**24), (pl.Float64, 2.0**24)],
+)
+def test_group_by_sum_float_31713(dtype: PolarsDataType, start: float) -> None:
+    # In Float16/Float32, adding 1.0 to `start` one at a time rounds back down.
+    df = pl.DataFrame(
+        {
+            "g": [0] * 1001 + [1, 1],
+            "x": [start] + [1.0] * 1000 + [None, 2.0],
+        },
+        schema={"g": pl.Int32, "x": dtype},
+    )
+    out = df.group_by("g").agg(pl.col("x").sum()).sort("g")
+    expected = pl.DataFrame(
+        {"g": [0, 1], "x": [start + 1000.0, 2.0]},
+        schema={"g": pl.Int32, "x": dtype},
+    )
+    assert_frame_equal(out, expected)
```

---

### Incident Patch 3: `8e76965a` (2026-12-22)
**Commit Message**: fix: Support SQL subqueries that read the outer row through nested derived tables or set operations, and nested subquery filters with unqualified outer names (#31385)

**File**: `crates/polars-sql/src/clause_scope.rs` (added, +187/-0)
```diff
@@ -0,0 +1,187 @@
+//! The clause of a query block that a visitor is in, which decides the names in scope:
+//!
+//! - A FROM item reads the FROM items before it.
+//! - The expressions of a PIVOT or UNPIVOT read only its own columns, and ORDER BY of a set
+//!   operation reads only the columns of its result.
+//! - WHERE and join conditions read the columns of the FROM items.
+//! - A SELECT item also reads the aliases of SELECT items.
+//! - HAVING also reads SELECT items that are a column or field.
+//! - ORDER BY, GROUP BY, DISTINCT ON, QUALIFY and WINDOW read SELECT items by any name they
+//!   have, also one that only the planner gives them.
+use polars_core::prelude::PlHashMap;
+use sqlparser::ast::{Expr as SQLExpr, OrderBy, Select, TableFactor, TableWithJoins, Visit};
+
+use crate::macros::root_exprs;
+
+#[derive(Clone, Copy, PartialEq, Eq)]
+pub(crate) enum Clause {
+    /// A FROM item.
+    From,
+    /// The expressions of a PIVOT or UNPIVOT, not its input table, ORDER BY of a set
+    /// operation, or a join condition in a join whose alias renames its columns.
+    OwnColumns,
+    /// WHERE or a join condition.
+    Condition,
+    /// A SELECT item.
+    Item,
+    GroupBy,
+    Having,
+    /// A clause that reads the SELECT items by any name.
+    ReadsItems,
+}
+
+/// A clause, and the range of the FROM items it reads.
+#[derive(Clone, Copy)]
+pub(crate) struct ClauseScope {
+    pub(crate) clause: Clause,
+    pub(crate) start: usize,
+    pub(crate) end: usize,
+}
+
+/// The clauses of a query block, or of the query blocks of a set operation. A visitor calls
+/// [`Self::at_factor`] and [`Self::at_expr`] on every FROM item and expression it enters.
+pub(crate) struct Clauses {
+    factors: PlHashMap<*const TableFactor, ClauseScope>,
+    /// The outermost expressions of each clause.
+    exprs: PlHashMap<*const SQLExpr, ClauseScope>,
+    pub(crate) current: ClauseScope,
+}
+
+impl Clauses {
+    /// The clauses of query blocks that together have `count` FROM items.
+    pub(crate) fn new(count: usize) -> Self {
+        Self {
+            factors: PlHashMap::default(),
+            exprs: PlHashMap::default(),
+            current: ClauseScope {
+                clause: Clause::Item,
+                start: 0,
+                end: count,
+            },
+        }
+    }
+
+    /// Adds the clauses of `select`, whose FROM items are `start..end`. `factors` has each FROM
+    /// item with the end of the range it reads.
+    pub(crate) fn add_select<'a>(
+        &mut self,
+        select: &Select,
+        start: usize,
+        end: usize,
+        factors: impl IntoIterator<Item = (usize, &'a TableFactor)>,
+    ) {
+        for (end, factor) in factors {
+            let scope = ClauseScope {
+                clause: Clause::From,
+                start,
+                end,
+            };
+            self.factors.insert(std::ptr::from_ref(factor), scope);
+            self.add_pivots(
+                factor,
+                ClauseScope {
+                    clause: Clause::OwnColumns,
+                    ..scope
+                },
+            );
+        }
+        let scope = |clause| ClauseScope { clause, start, end };
+        for tbl in &select.from {
+            self.add_join_conditions(tbl, scope(Clause::Condition));
+        }
+        self.add(&select.selection, scope(Clause::Condition));
+        self.add(&select.projection, scope(Clause::Item));
+        let reads_items = scope(Clause::ReadsItems);
+        self.add(&select.distinct, reads_items);
+        self.add(&select.group_by, scope(Clause::GroupBy));
+        self.add(&select.having, scope(Clause::Having));
+        self.add(&select.qualify, reads_items);
+        self.add(&select.named_window, reads_items);
+    }
+
+    /// Adds the ORDER BY of the query block, or of the set operation.
+    pub(crate) fn add_order_by(&mut self, order_by: &OrderBy, is_set_operation: bool) {
+        let scope = ClauseScope {
+            clause: if is_set_operation {
+                Clause::OwnColumns
+            } else {
+                Clause::ReadsItems
+            },
+            ..self.current
+        };
+        self.add(order_by, scope);
+    }
+
+    fn add_join_conditions(&mut self, tbl: &TableWithJoins, scope: ClauseScope) {
+        for join in &tbl.joins {
+            self.add(&join.join_operator, scope);
+        }
+        for factor in std::iter::once(&tbl.relation).chain(tbl.joins.iter().map(|j| &j.relation)) {
+            if let TableFactor::NestedJoin {
+                table_with_joins,
+                alias,
+            } = factor
+            {
+                // The FROM items only have the columns that the alias names.
+                let renames = alias
+                    .as_ref()
+                    .is_some_and(|alias| !alias.columns.is_empty());
+                let clause = if renames {
+                    Clause::OwnColumns
+                } else {
+                    s
```

**File**: `crates/polars-sql/src/context.rs` (modified, +29/-3)
```diff
@@ -2704,6 +2704,19 @@ impl SQLContext {
         }
     }
 
+    /// Whether `name` names a relation of the FROM being planned, one before the relation
+    /// `before` if that is given.
+    pub(crate) fn is_active_relation(&self, name: &str, before: Option<&Ident>) -> bool {
+        let qualifier = [Ident::new(name)];
+        self.active_relations
+            .iter()
+            .filter(|relation| !relation.hidden)
+            .take_while(|relation| {
+                before.is_none_or(|before| relation.parts().last() != Some(&before.value))
+            })
+            .any(|relation| relation.named_by(&qualifier, false))
+    }
+
     /// Make the relations of `from` the ones a qualified column may name.
     pub(crate) fn set_active_relations(&mut self, from: &[TableWithJoins]) {
         self.active_relations = declared_relations(from, &self.catalog_spellings);
@@ -10014,7 +10027,7 @@ fn item_aliases(
 }
 
 /// The `RENAME` items of a wildcard.
-fn rename_items(options: &WildcardAdditionalOptions) -> &[IdentWithAlias] {
+pub(crate) fn rename_items(options: &WildcardAdditionalOptions) -> &[IdentWithAlias] {
     match &options.opt_rename {
         Some(RenameSelectItem::Single(rename)) => std::slice::from_ref(rename),
         Some(RenameSelectItem::Multiple(renames)) => renames,
@@ -10051,17 +10064,26 @@ fn qualifier_names(relation: &str, qualifier: &str) -> bool {
 /// A relation's name in scope, in the parts `FROM` wrote: an alias or a quoted `"a.b"` is one
 /// part, `tpch.lineitem` two. A catalog table, whose name is rewritten to its full name, is also
 /// known by the name written for it at that place.
-#[derive(Clone, Debug, PartialEq)]
+#[derive(Clone, Debug)]
 pub(crate) struct RelationName {
     parts: Vec<String>,
     written: Option<Vec<String>>,
+    /// Whether the alias of a join in parentheses hides the relation in SQL.
+    hidden: bool,
+}
+
+impl PartialEq for RelationName {
+    fn eq(&self, other: &Self) -> bool {
+        self.parts == other.parts && self.written == other.written
+    }
 }
 
 impl RelationName {
     pub(crate) fn new(parts: Vec<String>) -> Self {
         Self {
             parts,
             written: None,
+            hidden: false,
         }
     }
 
@@ -10350,7 +10372,11 @@ pub(crate) fn factor_relations<'a>(
             names.extend(
                 children
                     .into_iter()
-                    .filter(|child| Some(child) != name.as_ref()),
+                    .filter(|child| Some(child) != name.as_ref())
+                    .map(|child| RelationName {
+                        hidden: child.hidden || name.is_some(),
+                        ..child
+                    }),
             );
         }
     }
```

**File**: `crates/polars-sql/src/lateral.rs` (modified, +1056/-181)
```diff
@@ -29,22 +29,26 @@ use polars_utils::format_pl_smallstr;
 use sqlparser::ast::{
     BinaryOperator as SQLBinaryOperator, Distinct, Expr as SQLExpr, FunctionArg, FunctionArgExpr,
     GroupByExpr, Ident, Join, JoinConstraint, JoinOperator, LimitClause, ObjectName, OrderBy,
-    OrderByKind, Query, SelectItem, SelectItemQualifiedWildcardKind, SetExpr, TableAlias,
-    TableAliasColumnDef, TableFactor, TableFunctionArgs, TableWithJoins, Value as SQLValue,
-    ValueWithSpan, Visitor, VisitorMut,
+    OrderByKind, Query, Select, SelectItem, SelectItemQualifiedWildcardKind, SetExpr,
+    SetQuantifier, TableAlias, TableAliasColumnDef, TableFactor, TableFunctionArgs, TableWithJoins,
+    Value as SQLValue, ValueWithSpan, Visitor, VisitorMut, WildcardAdditionalOptions,
 };
 
+use crate::clause_scope::{Clause, ClauseScope, Clauses};
 use crate::context::{RelationName, match_qualifier, relation_name};
 use crate::functions::PolarsSQLFunctions;
 use crate::group_context::ValueOverNoRows;
 use crate::positional_join::is_positional_join;
 use crate::sql_visitors::{expr_contains_subquery, is_column_selector};
 use crate::subquery::{
-    NestedScopes, literal_count, literal_row_range, row_indexed_once, strip_nested,
+    NestedScopes, clause_names, column_item_name, derived_column_names, literal_count,
+    literal_row_range, row_indexed_once, strip_nested, table_factors,
 };
 use crate::subquery_group_by::{is_aggregate_call, is_count_star};
 use crate::subquery_outer_select::calls_query_function;
-use crate::subquery_pull_up::{has_aggregate, select_values, sql_function};
+use crate::subquery_pull_up::{
+    builtin_aggregate_call, calls_unknown_function, has_aggregate, select_values, sql_function,
+};
 use crate::table_functions::PolarsTableFunctions;
 use crate::{SQLContext, col, dyn_visit, unique_column_name};
 
@@ -58,64 +62,254 @@ pub(crate) struct LateralJoin {
     pub(crate) keys: [PlSmallStr; 2],
 }
 
+/// A query block of the derived table: its relations, their columns, its SELECT aliases, and
+/// whether it is an aggregate without GROUP BY.
+struct LateralBlock {
+    names: Vec<RelationName>,
+    schema: Schema,
+    aliases: Vec<Ident>,
+    /// The names of SELECT items that ORDER BY, GROUP BY or HAVING read, and those they read
+    /// as the first part of a qualified name.
+    item_names: Vec<Ident>,
+    item_roots: Vec<Ident>,
+    /// Those of `item_names` that each clause reads as the item. It reads the others as an
+    /// outer column.
+    order_by_names: Vec<Ident>,
+    group_by_names: Vec<Ident>,
+    having_names: Vec<Ident>,
+    /// The number of `names` and of `schema` columns of the first `i` FROM items, for each `i`.
+    preceding: Vec<(usize, usize)>,
+    empty_group: bool,
+}
+
+/// The query blocks of a query body, or `None` if one of its parts is not a query block.
+fn query_blocks(body: &SetExpr) -> Option<Vec<&Select>> {
+    match body {
+        SetExpr::Select(select) => Some(vec![select]),
+        // The domain id is the last column of each query block, so the blocks must be
+        // combined by position.
+        SetExpr::SetOperation {
+            set_quantifier:
+                SetQuantifier::ByName | SetQuantifier::AllByName | SetQuantifier::DistinctByName,
+            ..
+        } => None,
+        SetExpr::SetOperation { left, right, .. } => {
+            let mut selects = query_blocks(left)?;
+            selects.extend(query_blocks(right)?);
+            Some(selects)
+        },
+        _ => None,
+    }
+}
+
+/// [`query_blocks`], mutable, also for a set operation by name.
+fn query_blocks_mut(body: &mut SetExpr) -> Option<Vec<&mut Select>> {
+    match body {
+        SetExpr::Select(select) => Some(vec![select]),
+        SetExpr::SetOperation { left, right, .. } => {
+            let mut selects = query_blocks_mut(left)?;
+            selects.extend(query_blocks_mut(right)?);
+            Some(selects)
+        },
+        _ => None,
+    }
+}
+
 /// The columns of the relations of the derived table, whose names bind to them first.
 struct Inner<'a> {
     names: &'a [RelationName],
+    /// The first `column_count` columns of `schema`.
     schema: &'a Schema,
+    column_count: usize,
     aliases: &'a [Ident],
+    item_names: &'a [Ident],
+    item_roots: &'a [Ident],
+    /// Whether every name is one of the derived table.
+    only_own: bool,
 }
 
-impl Inner<'_> {
+impl<'a> Inner<'a> {
+    /// The names in scope in a clause of the query block.
+    fn at(block: &'a LateralBlock, scope: ClauseScope) -> Self {
+        let (name_count, column_count) = block.preceding[scope.end];
+        let (aliases, item_names, item_roots): (&[_], &[_], &[_]) = match scope.clause {
+            Clause::From | Clause::OwnColumns | Clause::Condition => (&[], &[], &[]),
+            Clause::Item => (&block.aliases, &[], &[]),
+            Clause::GroupBy => (&block.aliases, &block.group_by_names, &block.item_roots),
+            Clause::Having => (&block.alia
```

**File**: `crates/polars-sql/src/lib.rs` (modified, +1/-0)
```diff
@@ -3,6 +3,7 @@
 #![deny(missing_docs)]
 mod action;
 mod catalog;
+mod clause_scope;
 mod context;
 mod copy;
 mod datetime_template;
```

**File**: `crates/polars-sql/src/macros.rs` (modified, +1/-1)
```diff
@@ -1448,7 +1448,7 @@ fn table_names(table: &TableWithJoins, names: &mut Vec<RelationName>) {
 }
 
 /// The outermost expressions of `node`.
-fn root_exprs<T: Visit>(node: &T) -> Vec<*const SQLExpr> {
+pub(crate) fn root_exprs<T: Visit>(node: &T) -> Vec<*const SQLExpr> {
     struct Roots {
         depth: usize,
         roots: Vec<*const SQLExpr>,
```

**File**: `crates/polars-sql/src/subquery.rs` (modified, +475/-59)
```diff
@@ -3,7 +3,7 @@
 //! Subquery shapes the rewrites can't soundly express return `None` so the
 //! caller falls back to the generic filter path.
 use std::borrow::Cow;
-use std::ops::ControlFlow;
+use std::ops::{ControlFlow, Range};
 
 use polars_core::prelude::*;
 use polars_core::utils::try_get_supertype;
@@ -20,17 +20,19 @@ use polars_utils::aliases::PlHashSet;
 use polars_utils::arena::Arena;
 use polars_utils::format_pl_smallstr;
 use sqlparser::ast::{
-    BinaryOperator as SQLBinaryOperator, Distinct, Expr as SQLExpr, Fetch, GroupByExpr, Ident,
-    LimitClause, NamedWindowDefinition, NamedWindowExpr, OrderByKind, Query, Select, SelectItem,
-    SetExpr, TableFactor, TableWithJoins, UnaryOperator as SQLUnaryOperator, Value as SQLValue,
-    ValueWithSpan, VisitMut, Visitor, VisitorMut, WindowSpec, WindowType,
+    AccessExpr, BinaryOperator as SQLBinaryOperator, Distinct, Expr as SQLExpr, Fetch, GroupByExpr,
+    Ident, LimitClause, NamedWindowDefinition, NamedWindowExpr, OrderBy, OrderByKind, Query,
+    Select, SelectItem, SelectItemQualifiedWildcardKind, SetExpr, TableFactor, TableWithJoins,
+    UnaryOperator as SQLUnaryOperator, Value as SQLValue, ValueWithSpan, VisitMut, Visitor,
+    VisitorMut, WildcardAdditionalOptions, WindowSpec, WindowType,
 };
 
 use crate::catalog::CatalogSpellings;
+use crate::clause_scope::{Clause, Clauses};
 use crate::context::{
     CORRELATED_COL_PREFIX, FilterMode, RelationName, TableInfo, combine_conditions,
     declared_relations, flatten_and_conditions, get_table_name, join_idents, match_qualifier,
-    relation_name,
+    relation_name, rename_items,
 };
 use crate::dyn_visit::{self, visit_expressions, visit_expressions_mut};
 use crate::functions::PolarsSQLFunctions;
@@ -881,9 +883,7 @@ impl SQLContext {
         let Some(selection) = selection else {
             return Ok(Some(unchanged(inner_lf)));
         };
-        if !expr_contains_subquery(selection)
-            || !is_correlated_subquery(subquery, self.catalog_spellings())
-        {
+        if !expr_contains_subquery(selection) {
             return Ok(Some(unchanged(inner_lf)));
         }
         let factored = factored_selection(selection);
@@ -903,7 +903,10 @@ impl SQLContext {
                 rest.push(conj);
             }
         }
-        if with_subquery.is_empty() {
+        // An unqualified outer column correlates the subquery as well.
+        if with_subquery.is_empty()
+            || (rest.is_empty() && !is_correlated_subquery(subquery, self.catalog_spellings()))
+        {
             return Ok(Some(unchanged(inner_lf)));
         }
 
@@ -3602,7 +3605,7 @@ fn block_selects(query: &Query) -> Vec<&Select> {
 }
 
 /// The FROM items of `tbl`, the items of its nested joins included.
-fn table_factors<'a>(tbl: &'a TableWithJoins, factors: &mut Vec<&'a TableFactor>) {
+pub(crate) fn table_factors<'a>(tbl: &'a TableWithJoins, factors: &mut Vec<&'a TableFactor>) {
     for factor in std::iter::once(&tbl.relation).chain(tbl.joins.iter().map(|j| &j.relation)) {
         factors.push(factor);
         if let TableFactor::NestedJoin {
@@ -3615,33 +3618,161 @@ fn table_factors<'a>(tbl: &'a TableWithJoins, factors: &mut Vec<&'a TableFactor>
 }
 
 /// The relations the query blocks of a nested query declare, without those of the queries
-/// nested in it, and their struct columns, found when first asked for.
+/// nested in it, and the names of its SELECT items.
 struct BlockScope {
-    names: Vec<RelationName>,
+    clauses: Clauses,
     /// The query blocks without their projection and WHERE.
     from_clauses: Vec<Select>,
+    /// The relation each FROM item declares.
+    names: Vec<Option<RelationName>>,
+    items: BlockItems,
     /// Whether the query, or a nested query around it, has CTEs. A CTE may hide the table
     /// of a name, so the columns are not known.
     has_ctes: bool,
-    struct_columns: Option<Option<PlHashSet<PlSmallStr>>>,
+    /// The columns of each FROM item, and those after their joins, found when first asked
+    /// for. `None` if they are not known.
+    factor_columns: Vec<Option<Option<BlockColumns>>>,
+    joined_columns: Option<Option<BlockColumns>>,
+}
+
+/// The columns of a FROM item, and those that may be struct columns.
+#[derive(Default)]
+struct BlockColumns {
+    all: PlHashSet<PlSmallStr>,
+    structs: PlHashSet<PlSmallStr>,
+}
+
+impl BlockColumns {
+    fn add(&mut self, schema: &Schema) {
+        for (name, dtype) in schema.iter() {
+            self.all.insert(name.clone());
+            if matches!(dtype, DataType::Struct(_)) {
+                self.structs.insert(name.clone());
+            }
+        }
+    }
+
+    fn contains(&self, name: &str, is_struct: bool) -> bool {
+        if is_struct {
+            self.structs.contains(name)
+        } else {
+            self.all.contains(name)
+        }
+    }
+}
+
+/// The names that the SELECT items of a [`BlockScope`] have or may have.
+#[derive(Default)]
+struct BlockItems {
+
```

**File**: `crates/polars-sql/src/subquery_outer_select.rs` (modified, +6/-0)
```diff
@@ -570,7 +570,13 @@ impl Visitor for OuterReads<'_> {
         ControlFlow::Continue(())
     }
 
+    fn pre_visit_table_factor(&mut self, factor: &TableFactor) -> ControlFlow<()> {
+        self.nested.at_factor(factor);
+        ControlFlow::Continue(())
+    }
+
     fn pre_visit_expr(&mut self, expr: &SQLExpr) -> ControlFlow<()> {
+        self.nested.at_expr(expr);
         let outer = match expr {
             SQLExpr::Identifier(ident) => {
                 !self.nested.is_nested() && !self.schema.contains(&ident.value)
```

**File**: `crates/polars-sql/src/subquery_pull_up.rs` (modified, +8/-0)
```diff
@@ -1500,6 +1500,14 @@ pub(crate) fn builtin_aggregate_call(
     first_aggregate_call(ctx, node, |f| f.is_ok_and(|f| f.is_builtin_aggregate()))
 }
 
+/// Whether `node` calls a user-defined or unknown function outside of its subqueries.
+pub(crate) fn calls_unknown_function(ctx: &SQLContext, node: &(impl Visit + ?Sized)) -> bool {
+    first_aggregate_call(ctx, node, |f| {
+        matches!(f, Ok(PolarsSQLFunctions::Udf(_)) | Err(_))
+    })
+    .is_some()
+}
+
 /// Whether `node` calls an aggregate outside of its subqueries. A function that isn't
 /// known counts as one.
 pub(crate) fn has_aggregate(ctx: &SQLContext, node: &(impl Visit + ?Sized)) -> bool {
```

#### Recent Merged Pull Requests:
- **PR #31761** (2026-12-22): ci: Use latest tagged versions when deploying (@carnarez)
- **PR #31759** (2026-12-22): perf: Shift and gather all groups in one pass, and use this for SQL window frames (@ritchie46)
- **PR #31758** (2026-12-22): perf: Speed up str.extract for patterns that match to the end of the string (@ritchie46)
- **PR #31757** (2026-12-22): docs(python): Update PostHog hosts, version switcher and remove Plausible in the published docs (@carnarez)
- **PR #31754** (2026-12-22): chore: Update PostHog hosts and remove Plausible (@carnarez)
- **PR #31753** (2026-12-22): perf: Collect `DELTA_BINARY_PACKED` values in bulk (@alexander-beedie)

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

## X. Raise on temporal values beyond `chrono` range

**RULE**:
When implementing operations in `crates/polars-core/src/fmt.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pola-rs/polars. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a241f8b7`: Raise on temporal values beyond `chrono` range. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/polars-core/src/fmt.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            // (dates beyond chrono's range have no calendar form, so show the raw days)
            AnyValue::Date(v) => match date32_to_date_opt(*v) {
                Some(date) => write!(f, "{date}"),
                None => write!(f, "{v}d"),
            },
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            AnyValue::Date(v) => write!(f, "{}", date32_to_date(*v)),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a241f8b7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
