# Domain G — Architecture Intelligence: Architecture Intelligence: pola-rs-polars-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pola-rs-polars-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T11:33:12.655Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pola-rs-polars-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pola-rs-polars-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T11:33:12.655Z`  
> **Learning ID**: `LEARN-EVO-pola-rs-polars-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pola-rs-polars-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pola-rs-polars-learnings.md`  
> **Source**: github ([https://github.com/pola-rs/polars](https://github.com/pola-rs/polars))  
> **Source Version**: `9ed782a8`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T11:32:58.374Z  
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
> **Harvest Timestamp**: 2026-12-14T11:32:58.369Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pola-rs/polars`
- **Description**: Extremely fast Query Engine for DataFrames, written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 40845 stars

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

### Incident Patch 1: `70e52037` (2026-12-14)
**Commit Message**: fix: Raise instead of panicking on writes to `hf://` paths (#31611)

**File**: `crates/polars-io/src/cloud/object_store_setup.rs` (modified, +3/-1)
```diff
@@ -367,7 +367,9 @@ impl PolarsObjectStoreBuilder {
                 #[cfg(not(feature = "http"))]
                 return err_missing_feature("http", &cloud_location.scheme);
             },
-            CloudType::Hf => panic!("impl error: unresolved hf:// path"),
+            CloudType::Hf => polars_bail!(
+                InvalidOperation: "unresolved Hugging Face path: {}", self.path
+            ),
             CloudType::Ext(scheme) => {
                 let prefix = &self.path.as_str()[..self.path.authority_end_position()];
 
```

**File**: `crates/polars-plan/src/plans/conversion/dsl_to_ir/mod.rs` (modified, +24/-1)
```diff
@@ -15,7 +15,7 @@ use polars_error::{ErrorAttachment, SqlLocation, feature_gated};
 use polars_io::ExternalCompression;
 use polars_utils::format_pl_smallstr;
 use polars_utils::itertools::Itertools;
-use polars_utils::pl_path::PlRefPath;
+use polars_utils::pl_path::{CloudScheme, PlRefPath};
 use polars_utils::unique_id::UniqueId;
 use polars_utils::with_drop::WithDrop;
 
@@ -1535,6 +1535,29 @@ pub fn to_alp_impl(lp: DslPlan, ctxt: &mut DslConversionContext) -> PolarsResult
                 })
             }
 
+            // Writes to `hf://` are not supported: raise before the sink runs. A provider function
+            // may return a writable instead of a path under the base path.
+            let sink_path = match &payload {
+                SinkType::File(FileSinkOptions {
+                    target: SinkTarget::Path(path),
+                    ..
+                }) => Some(path),
+                SinkType::Partitioned(options)
+                    if !matches!(
+                        options.file_path_provider,
+                        Some(FileProviderType::Function(_))
+                    ) =>
+                {
+                    Some(&options.base_path)
+                },
+                _ => None,
+            };
+            if let Some(path) = sink_path
+                && matches!(path.scheme(), Some(CloudScheme::Hf))
+            {
+                polars_bail!(InvalidOperation: "writing to Hugging Face is not supported: {}", path);
+            }
+
             let input = to_alp_impl(owned(input), &mut ctxt).context(failed_here!(sink))?;
             let input_schema = ctxt.lp_arena.get(input).schema(ctxt.lp_arena).into_owned();
 
```

**File**: `py-polars/tests/unit/io/cloud/test_cloud.py` (modified, +37/-0)
```diff
@@ -216,6 +216,43 @@ def test_huggingface_token_env_var() -> None:
     assert b"Bearer of news" in capture
 
 
+@pytest.mark.parametrize(
+    "write",
+    [
+        lambda lf, path: lf.sink_parquet(f"{path}.parquet"),
+        lambda lf, path: lf.filter(False).sink_csv(pl.PartitionBy(path, key="a")),
+        lambda lf, path: lf.collect().write_parquet(f"{path}.parquet"),
+        lambda lf, path: lf.collect().write_csv(f"{path}.csv"),
+    ],
+    ids=["sink", "partitioned_empty", "write_parquet", "write_csv"],
+)
+def test_write_hf_raises(write: Any) -> None:
+    lf = pl.LazyFrame({"a": [1]})
+    with pytest.raises(
+        pl.exceptions.InvalidOperationError,
+        match="writing to Hugging Face is not supported",
+    ):
+        write(lf, "hf://datasets/ns/name/out")
+
+
+def test_partitioned_sink_hf_base_to_writable() -> None:
+    buf = io.BytesIO()
+    pl.LazyFrame({"a": [1]}).sink_csv(
+        pl.PartitionBy(
+            "hf://datasets/ns/name/out", key="a", file_path_provider=lambda _: buf
+        )
+    )
+    assert buf.getvalue() == b"a\n1\n"
+
+
+def test_read_parquet_metadata_hf_raises() -> None:
+    with pytest.raises(
+        pl.exceptions.InvalidOperationError,
+        match="unresolved Hugging Face path",
+    ):
+        pl.read_parquet_metadata("hf://datasets/ns/name/x.parquet")
+
+
 @pytest.mark.parametrize(
     "func",
     [
```

---

### Incident Patch 2: `9ed782a8` (2026-12-14)
**Commit Message**: fix: Match Parquet sorting columns to their leaf column (#31420)

Co-authored-by: Simon Lin <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `crates/polars-io/src/parquet/read/mod.rs` (modified, +1/-1)
```diff
@@ -35,7 +35,7 @@ pub use options::{ParallelStrategy, ParquetOptions};
 use polars_error::{ErrString, PolarsError};
 pub use polars_parquet::arrow::read::infer_schema;
 pub use polars_parquet::read::FileMetadata;
-pub use read_impl::{create_sorting_map, try_set_sorted_flag};
+pub use read_impl::try_set_sorted_flag;
 pub use reader::ParquetReader;
 pub use utils::materialize_empty_df;
 
```

**File**: `crates/polars-io/src/parquet/read/read_impl.rs` (modified, +16/-30)
```diff
@@ -60,41 +60,31 @@ fn should_copy_sortedness(dtype: &DataType) -> bool {
     )
 }
 
-pub fn try_set_sorted_flag(series: &mut Series, col_idx: usize, sorting_map: &[(usize, IsSorted)]) {
-    let Some((sorted_col, is_sorted)) = sorting_map.first() else {
+pub fn try_set_sorted_flag(series: &mut Series, md: &RowGroupMetadata) {
+    let Some(sorting) = md.sorting_columns().and_then(|s| s.first()) else {
         return;
     };
-    if *sorted_col != col_idx || !should_copy_sortedness(series.dtype()) {
+    if !should_copy_sortedness(series.dtype()) {
         return;
     }
+    // A sorting column indexes one leaf, so it only sorts a field made of just that leaf.
+    let leaf_idxs = md.columns_idxs_under_root_iter(series.name());
+    if !matches!(leaf_idxs, Some(&[leaf]) if leaf == sorting.column_idx as usize) {
+        return;
+    }
+    let is_sorted = if sorting.descending {
+        IsSorted::Descending
+    } else {
+        IsSorted::Ascending
+    };
     if config::verbose() {
         eprintln!(
             "Parquet conserved SortingColumn for column chunk of '{}' to {is_sorted:?}",
             series.name()
         );
     }
 
-    series.set_sorted_flag(*is_sorted);
-}
-
-pub fn create_sorting_map(md: &RowGroupMetadata) -> Vec<(usize, IsSorted)> {
-    let capacity = md.sorting_columns().map_or(0, |s| s.len());
-    let mut sorting_map = Vec::with_capacity(capacity);
-
-    if let Some(sorting_columns) = md.sorting_columns() {
-        for sorting in sorting_columns {
-            sorting_map.push((
-                sorting.column_idx as usize,
-                if sorting.descending {
-                    IsSorted::Descending
-                } else {
-                    IsSorted::Ascending
-                },
-            ))
-        }
-    }
-
-    sorting_map
+    series.set_sorted_flag(is_sorted);
 }
 
 fn column_idx_to_series(
@@ -211,8 +201,6 @@ fn rg_to_dfs_optionally_par_over_columns(
             split_slice_at_file(&mut n_rows_processed, md.num_rows(), slice.0, slice_end);
         let current_row_count = md.num_rows() as IdxSize;
 
-        let sorting_map = create_sorting_map(md);
-
         let f = |column_i: &usize| {
             let (name, field) = schema.get_at_index(*column_i).unwrap();
 
@@ -234,7 +222,7 @@ fn rg_to_dfs_optionally_par_over_columns(
                 store,
             )?;
 
-            try_set_sorted_flag(&mut series, *column_i, &sorting_map);
+            try_set_sorted_flag(&mut series, md);
             Ok(series.into_column())
         };
 
@@ -351,8 +339,6 @@ fn rg_to_dfs_par_over_rg(
                     assert!(std::env::var("POLARS_PANIC_IF_PARQUET_PARSED").is_err())
                 }
 
-                let sorting_map = create_sorting_map(md);
-
                 let columns = projection
                     .iter()
                     .map(|column_i| {
@@ -376,7 +362,7 @@ fn rg_to_dfs_par_over_rg(
                             store,
                         )?;
 
-                        try_set_sorted_flag(&mut series, *column_i, &sorting_map);
+                        try_set_sorted_flag(&mut series, md);
                         Ok(series.into_column())
                     })
                     .collect::<PolarsResult<Vec<_>>>()?;
```

**File**: `crates/polars-parquet/src/parquet/metadata/file_metadata.rs` (modified, +37/-4)
```diff
@@ -1,6 +1,8 @@
+use std::cell::LazyCell;
 use std::sync::Arc;
 
 use polars_buffer::Buffer;
+use polars_parquet_format::SortingColumn;
 use polars_utils::aliases::{InitHashMaps, PlHashMap};
 
 use super::RowGroupMetadata;
@@ -96,7 +98,8 @@ impl FileMetadata {
     /// `predicate_top_level_names` is treated as a subset of
     /// `keep_top_level_names`; pass `&[]` to drop all stats. `created_by` and
     /// `key_value_metadata` are also dropped (not needed by the read hot
-    /// path); `column_orders` is kept for the remaining leaves.
+    /// path); `column_orders` is kept for the remaining leaves. Sorting columns
+    /// are renumbered to the remaining leaves and cut at the first pruned one.
     ///
     /// Metadata for encrypted files is returned unpruned, as decrypting column
     /// chunks relies on each column's position in the full file schema.
@@ -154,8 +157,25 @@ impl FileMetadata {
                 .is_none_or(|o| o.len() == pruned_schema.columns().len())
         );
 
-        // 3. Per row group: pick chunks whose top-level field is in `keep`,
-        //    drop stats from non-predicate columns.
+        // Sorting columns index the source leaves: map each to its index among the
+        // kept leaves, or `None` if pruned. Built only if a row group has any.
+        let kept_leaf_idx = LazyCell::new(|| {
+            let mut num_kept = 0;
+            self.schema_descr
+                .columns()
+                .iter()
+                .map(|column| {
+                    keep.contains_key(column.path_in_schema[0].as_str())
+                        .then(|| {
+                            num_kept += 1;
+                            num_kept - 1
+                        })
+                })
+                .collect::<Vec<Option<i32>>>()
+        });
+
+        // 3. Per row group: pick chunks whose top-level field is in `keep`, drop
+        //    stats from non-predicate columns, and renumber the sorting columns.
         let mut max_row_group_height = 0;
         let row_groups: Vec<RowGroupMetadata> = self
             .row_groups
@@ -178,7 +198,20 @@ impl FileMetadata {
                     columns: kept_chunks,
                     total_byte_size: rg.total_byte_size() as i64,
                     num_rows: rg.num_rows() as i64,
-                    sorting_columns: rg.sorting_columns().map(|sc| sc.to_vec()),
+                    // Later sorting columns only order the ties of earlier ones, so the
+                    // list stops before the first pruned (or out-of-range) one.
+                    sorting_columns: rg.sorting_columns().map(|sorting_columns| {
+                        sorting_columns
+                            .iter()
+                            .map_while(|s| {
+                                let column_idx = (*kept_leaf_idx.get(s.column_idx as usize)?)?;
+                                Some(SortingColumn {
+                                    column_idx,
+                                    ..s.clone()
+                                })
+                            })
+                            .collect()
+                    }),
                 };
 
                 let md = RowGroupMetadata::from_compact(&pruned_schema, compact_rg, None)?;
```

**File**: `crates/polars-stream/src/nodes/io_sources/parquet/row_group_data_fetch.rs` (modified, +1/-5)
```diff
@@ -6,12 +6,11 @@ use std::sync::atomic::{AtomicUsize, Ordering};
 use polars_buffer::Buffer;
 use polars_core::prelude::PlHashMap;
 use polars_core::runtime::ASYNC;
-use polars_core::series::IsSorted;
 use polars_core::utils::polars_arrow::bitmap::Bitmap;
 use polars_error::{PolarsResult, polars_ensure};
 use polars_io::cloud::concurrency::in_issue_order;
 use polars_io::predicates::ScanIOPredicate;
-use polars_io::prelude::{FileMetadata, create_sorting_map};
+use polars_io::prelude::FileMetadata;
 use polars_io::utils::byte_source::{ByteSource, DynByteSource};
 use polars_parquet::parquet::error::ParquetResult;
 use polars_parquet::read::RowGroupMetadata;
@@ -27,7 +26,6 @@ pub(super) struct RowGroupData {
     pub(super) row_offset: usize,
     pub(super) slice: Option<(usize, usize)>,
     pub(super) row_group_metadata: RowGroupMetadata,
-    pub(super) sorting_map: Vec<(usize, IsSorted)>,
 }
 
 pub(super) struct RowGroupDataFetcher {
@@ -200,7 +198,6 @@ impl RowGroupDataFetcher {
             row_offset: current_row_offset,
             slice,
         } = self.row_groups.pop_front()?;
-        let sorting_map = create_sorting_map(&self.metadata.row_groups[idx]);
 
         let metadata = self.metadata.clone();
         let current_byte_source = self.byte_source.clone();
@@ -300,7 +297,6 @@ impl RowGroupDataFetcher {
                 slice,
                 // @TODO: Remove clone
                 row_group_metadata: row_group_metadata.clone(),
-                sorting_map,
             })
         }));
 
```

**File**: `crates/polars-stream/src/nodes/io_sources/parquet/row_group_decode.rs` (modified, +2/-16)
```diff
@@ -516,14 +516,7 @@ fn decode_column(
     let mut series = Series::try_from((arrow_field, arrays))?;
     canonicalize_parquet_maps(&mut series)?;
 
-    if let Some(col_idxs) = row_group_data
-        .row_group_metadata
-        .columns_idxs_under_root_iter(&arrow_field.name)
-    {
-        if col_idxs.len() == 1 {
-            try_set_sorted_flag(&mut series, col_idxs[0], &row_group_data.sorting_map);
-        }
-    }
+    try_set_sorted_flag(&mut series, &row_group_data.row_group_metadata);
 
     // TODO: Also load in the metadata.
 
@@ -1264,14 +1257,7 @@ fn decode_column_prefiltered(
 
     let mut series = Series::try_from((arrow_field, array))?;
 
-    if let Some(col_idxs) = row_group_data
-        .row_group_metadata
-        .columns_idxs_under_root_iter(&arrow_field.name)
-    {
-        if col_idxs.len() == 1 {
-            try_set_sorted_flag(&mut series, col_idxs[0], &row_group_data.sorting_map);
-        }
-    }
+    try_set_sorted_flag(&mut series, &row_group_data.row_group_metadata);
 
     canonicalize_parquet_maps(&mut series)?;
 
```

**File**: `py-polars/tests/unit/io/test_parquet.py` (modified, +28/-0)
```diff
@@ -7882,6 +7882,34 @@ def test_read_parquet_unrecognized_type_ignores_sorting_columns_28627() -> None:
     assert not df["y"].flags["SORTED_ASC"]
 
 
+@pytest.mark.may_fail_cloud  # reason: sortedness flag
+@pytest.mark.parametrize("descending", [False, True])
+@pytest.mark.parametrize("prune_metadata", [False, True])
+def test_read_parquet_sorting_column_leaf(
+    prune_metadata: bool, descending: bool, plmonkeypatch: PlMonkeyPatch
+) -> None:
+    # sorting columns are leaf indices: "x" is leaf 2 (field 1) after the two leaves
+    # of "s". pruned metadata must renumber x's sorting column when "x" is selected,
+    # and drop it (and y's, which only orders x's ties) when "x" is not
+    plmonkeypatch.setenv("POLARS_PRUNE_PARQUET_METADATA", str(int(prune_metadata)))
+    s = [{"a": 1, "b": 3}, {"a": 2, "b": 1}, {"a": 3, "b": 2}]
+    x = [3, 2, 1] if descending else [1, 2, 3]
+    tbl = pa.table({"s": s, "x": x, "y": [3, 1, 2]})
+    f = io.BytesIO()
+    sorting_columns = [pq.SortingColumn(2, descending), pq.SortingColumn(3)]
+    pq.write_table(tbl, f, sorting_columns=sorting_columns)
+    f.seek(0)
+    lf = pl.scan_parquet(f)
+    flag = "SORTED_DESC" if descending else "SORTED_ASC"
+
+    assert lf.select("x").collect()["x"].flags[flag]
+    assert lf.select("s", "x").collect()["x"].flags[flag]
+
+    # dropping a row on "y" decodes "x" prefiltered
+    assert lf.filter(pl.col("y") > 1).select("x").collect()["x"].flags[flag]
+    assert not lf.select("s", "y").collect()["y"].flags["SORTED_ASC"]
+
+
 @pytest.mark.parametrize(
     "field",
     [
```

---

### Incident Patch 3: `529b0a13` (2026-12-14)
**Commit Message**: fix: Skip bool collections, sets and maps (including nested) in Parquet Thrift metadata (#31409)

**File**: `crates/polars-parquet/src/parquet/handwritten_thrift/file_metadata_thrift.rs` (modified, +29/-25)
```diff
@@ -47,21 +47,42 @@ fn bool_field(f: &FieldIdentifier, name: &str) -> ParquetResult<bool> {
         .ok_or_else(|| ParquetError::oos(format!("{name} is not a boolean field")))
 }
 
-/// Decode a Thrift list by reading the prefix and invoking `read_one` for
-/// each element. Pre-sizes the `Vec` from the list header.
+/// Decode a Thrift list, calling `read_one` per element. Every element takes
+/// at least one byte, so the count can't exceed the remaining input.
 #[inline]
 fn read_list<T>(
     prot: &mut ThriftSliceInputProtocol<'_>,
     mut read_one: impl FnMut(&mut ThriftSliceInputProtocol<'_>) -> ParquetResult<T>,
 ) -> ParquetResult<Vec<T>> {
-    let list = prot.read_list_begin()?;
-    let mut v = Vec::with_capacity(list.size.max(0) as usize);
-    for _ in 0..list.size {
+    let size = prot.read_list_begin()?.size as usize;
+    let remaining = prot.as_slice().len();
+    if size > remaining {
+        return Err(ParquetError::oos(format!(
+            "list count {size} exceeds remaining input of {remaining} bytes"
+        )));
+    }
+    let mut v = Vec::new();
+    v.try_reserve_exact(size)?;
+    for _ in 0..size {
         v.push(read_one(prot)?);
     }
     Ok(v)
 }
 
+/// Read a Thrift `binary` as an uncopied [`ByteRange`] relative to `origin_ptr`.
+#[inline]
+fn read_byte_range(
+    prot: &mut ThriftSliceInputProtocol<'_>,
+    origin_ptr: *const u8,
+) -> ParquetResult<ByteRange> {
+    let len = prot.read_vlq()?;
+    let len = u32::try_from(len)
+        .map_err(|_| ParquetError::oos(format!("binary length {len} exceeds u32::MAX")))?;
+    let offset = prot.offset_from(origin_ptr);
+    prot.skip_bytes(len as usize)?;
+    Ok(ByteRange { offset, len })
+}
+
 /// Walk a Thrift struct's fields, dispatching on id; unmatched ids skip.
 /// `$f` exposes `f.id`, `f.field_type`, `f.bool_val` inside each arm.
 /// Evaluates to whether the struct had any field (for a union: a variant).
@@ -360,12 +381,7 @@ fn read_column_chunk(
         6 => column_index_offset = Some(prot.read_i64()?),
         7 => column_index_length = Some(prot.read_i32()?),
         8 => crypto_metadata = Some(read_column_crypto_metadata(prot)?),
-        9 => {
-            let len = prot.read_vlq()? as u32;
-            let offset = prot.offset_from(origin_ptr);
-            prot.skip_bytes(len as usize)?;
-            encrypted_column_metadata = Some(ByteRange { offset, len });
-        },
+        9 => encrypted_column_metadata = Some(read_byte_range(prot, origin_ptr)?),
     });
 
     // Encrypted column metadata without crypto metadata is out of spec, and is ignored.
@@ -566,25 +582,13 @@ fn read_statistics(
     let mut is_min_value_exact: Option<bool> = None;
 
     // Ids 1/2 (deprecated max/min from pre-2019 writers): skip without alloc.
-    // Ids 5/6 (max_value/min_value): record (offset, len) into the shared
-    // footer; skip the bytes themselves.
     read_struct_fields!(prot, |f| {
         1 => prot.skip_binary()?,
         2 => prot.skip_binary()?,
         3 => null_count = Some(prot.read_i64()?),
         4 => distinct_count = Some(prot.read_i64()?),
-        5 => {
-            let len = prot.read_vlq()? as u32;
-            let offset = prot.offset_from(origin_ptr);
-            prot.skip_bytes(len as usize)?;
-            max_value = Some(ByteRange { offset, len });
-        },
-        6 => {
-            let len = prot.read_vlq()? as u32;
-            let offset = prot.offset_from(origin_ptr);
-            prot.skip_bytes(len as usize)?;
-            min_value = Some(ByteRange { offset, len });
-        },
+        5 => max_value = Some(read_byte_range(prot, origin_ptr)?),
+        6 => min_value = Some(read_byte_range(prot, origin_ptr)?),
         7 => is_max_value_exact = Some(bool_field(&f, "is_max_value_exact")?),
         8 => is_min_value_exact = Some(bool_field(&f, "is_min_value_exact")?),
     });
```

**File**: `crates/polars-parquet/src/parquet/handwritten_thrift/parquet_thrift.rs` (modified, +66/-37)
```diff
@@ -15,12 +15,11 @@
 // specific language governing permissions and limitations
 // under the License.
 
-// Verbatim arrow-rs 57.0 port (see module docs in `mod.rs`). Polars wires only
-// the read-side primitives into the file-metadata decoder; the write-side
-// primitives + `ThriftReadInputProtocol` + `ReadThrift` macros stay byte-identical
-// to arrow-rs for future re-ports but are unused in this build. Allow the
-// resulting dead-code / private-interfaces lints at the module boundary so the
-// source body itself remains an unmodified copy of arrow-rs.
+// Ported from arrow-rs 57.0 (see `mod.rs`). Only the read side is wired into
+// the footer decoder; the write side, `ThriftReadInputProtocol` and `ReadThrift`
+// macros are kept for re-ports but unused, hence the allow below. Re-ports must
+// keep the Polars read-side fixes: fastparquet's bare `0x00` empty list,
+// one-byte bool elements, set/map skipping, and the varint/size limits.
 #![allow(dead_code, private_interfaces)]
 
 //! Structs used for encoding and decoding Parquet Thrift objects.
@@ -63,6 +62,8 @@ pub(crate) enum ThriftProtocolError {
     IO(Error),
     InvalidFieldType(u8),
     InvalidElementType(u8),
+    InvalidCollectionSize(u64),
+    InvalidVarint,
     FieldDeltaOverflow { field_delta: u8, last_field_id: i16 },
     InvalidBoolean(u8),
     Utf8Error,
@@ -80,7 +81,13 @@ impl From<ThriftProtocolError> for ParquetError {
                 general_err!("Unexpected struct field type {}", value)
             },
             ThriftProtocolError::InvalidElementType(value) => {
-                general_err!("Unexpected list/set element type {}", value)
+                general_err!("Unexpected list/set/map element type {}", value)
+            },
+            ThriftProtocolError::InvalidCollectionSize(value) => {
+                general_err!("Collection size {} exceeds i32::MAX", value)
+            },
+            ThriftProtocolError::InvalidVarint => {
+                general_err!("Invalid varint (longer than 10 bytes or wider than 64 bits)")
             },
             ThriftProtocolError::FieldDeltaOverflow {
                 field_delta,
@@ -190,25 +197,26 @@ impl TryFrom<u8> for FieldType {
     }
 }
 
-impl TryFrom<ElementType> for FieldType {
-    type Error = ThriftProtocolError;
-    fn try_from(value: ElementType) -> std::result::Result<Self, Self::Error> {
+/// The type to skip a collection element as (a bool element is one byte).
+impl From<ElementType> for FieldType {
+    fn from(value: ElementType) -> Self {
         match value {
-            ElementType::Bool => Ok(Self::BooleanTrue),
-            ElementType::Byte => Ok(Self::Byte),
-            ElementType::I16 => Ok(Self::I16),
-            ElementType::I32 => Ok(Self::I32),
-            ElementType::I64 => Ok(Self::I64),
-            ElementType::Double => Ok(Self::Double),
-            ElementType::Binary => Ok(Self::Binary),
-            ElementType::List => Ok(Self::List),
-            ElementType::Struct => Ok(Self::Struct),
-            _ => Err(ThriftProtocolError::InvalidFieldType(value as u8)),
+            ElementType::Bool => Self::Byte,
+            ElementType::Byte => Self::Byte,
+            ElementType::I16 => Self::I16,
+            ElementType::I32 => Self::I32,
+            ElementType::I64 => Self::I64,
+            ElementType::Double => Self::Double,
+            ElementType::Binary => Self::Binary,
+            ElementType::List => Self::List,
+            ElementType::Set => Self::Set,
+            ElementType::Map => Self::Map,
+            ElementType::Struct => Self::Struct,
         }
     }
 }
 
-// Thrift compact protocol types for list elements
+// Thrift compact protocol collection element types
 #[derive(Clone, Copy, Debug, Eq, PartialEq)]
 pub(crate) enum ElementType {
     Bool = 2,
@@ -264,14 +272,14 @@ pub(crate) struct FieldIdentifier {
     pub(crate) bool_val: Option<bool>,
 }
 
-/// Struct used to describe a [thrift list].
+/// Struct used to describe a [thrift list] or set.
 ///
 /// [thrift list]: https://github.com/apache/thrift/blob/master/doc/specs/thrift-compact-protocol.md#list-and-set
 #[derive(Clone, Debug, Eq, PartialEq)]
 pub(crate) struct ListIdentifier {
     /// The type for each element in the list.
     pub(crate) element_type: ElementType,
-    /// Number of elements contained in the list.
+    /// Number of elements in the list; `read_list_begin` ensures it's non-negative.
     pub(crate) size: i32,
 }
 
@@ -319,7 +327,11 @@ pub(crate) trait ThriftCompactInputProtocol<'a> {
         let mut shift = 7;
         loop {
             let byte = self.read_byte()?;
-            in_progress |= ((byte & 0x7F) as u64).wrapping_shl(shift);
+            // the 10th byte holds only bit 63 and must end the varint
+            if shift == 63 && byte > 1 {
+                return Err(ThriftProtocolError::InvalidVarint);
+            }
+            in_progress |= ((byte & 0x7F) as u64) << shift;
             if byt
```

**File**: `py-polars/tests/unit/io/test_parquet.py` (modified, +107/-3)
```diff
@@ -7445,11 +7445,11 @@ def _write_patched_parquet(
     return io.BytesIO(body + footer + len(footer).to_bytes(4, "little") + b"PAR1")
 
 
-def _unrecognized_type(prev_field_id: int) -> bytes:
+def _unrecognized_type(prev_field_id: int, payload: bytes = b"") -> bytes:
     # `logical_type` (id 10) following field `prev_field_id` of a `SchemaElement`,
-    # set to an (empty) union variant (id 100) this reader doesn't know
+    # set to a union variant (id 100) this reader doesn't know, with fields `payload`
     header = (10 - prev_field_id) << 4 | 0x0C  # struct field
-    return bytes([header, 0x0C, 0xC8, 0x01, 0x00, 0x00])
+    return bytes([header, 0x0C, 0xC8, 0x01]) + payload + b"\x00\x00"
 
 
 UINT64_TYPE, STRING_TYPE = b"\x4c\xac\x13\x40\x12\x00\x00", b"\x4c\x1c\x00\x00"
@@ -7579,3 +7579,107 @@ def test_read_parquet_unrecognized_type_ignores_sorting_columns_28627() -> None:
     df = pl.read_parquet(f)
     assert not df["x"].flags["SORTED_ASC"]
     assert not df["y"].flags["SORTED_ASC"]
+
+
+@pytest.mark.parametrize(
+    "field",
+    [
+        # list<bool> of one out-of-spec byte (3), skipped as a raw byte
+        pytest.param(b"\xb9\x11\x03", id="bool-list"),
+        pytest.param(b"\xbb\x00", id="empty-map"),
+        # list<map<i32, set<i32>>> of [{1: {1}}]
+        pytest.param(b"\xb9\x1b\x01\x5a\x02\x15\x02", id="nested-collections"),
+    ],
+)
+@pytest.mark.parametrize("in_logical_type", [False, True])
+def test_read_parquet_skips_unknown_collection_field(
+    field: bytes, in_logical_type: bool
+) -> None:
+    # insert an unknown field into the leaf's `SchemaElement` (id 15, delta 0xb from
+    # its `name`), or into a logical type variant polars doesn't know (id 11)
+    if in_logical_type:
+        field = _unrecognized_type(4, payload=field)
+    tbl = pa.table({"x": [2.5]})
+    f = _write_patched_parquet(tbl, {UNTYPED_X: b"\x18\x01x" + field + b"\x00"})
+    assert pq.read_table(f)["x"].to_pylist() == [2.5]  # the bytes are valid Thrift
+    f.seek(0)
+    assert pl.read_parquet(f)["x"].to_list() == [2.5]
+
+
+@pytest.mark.parametrize(
+    ("field", "match"),
+    [
+        # 64 nested lists or maps, the innermost holding values past the skip depth
+        pytest.param(
+            b"\xb9" + b"\x19" * 63 + b"\x11\x01",
+            "cannot parse past Byte",
+            id="bool-too-deep",
+        ),
+        pytest.param(
+            b"\xbb" + b"\x01\x5b\x02" * 63 + b"\x01\x51\x02\x01",
+            "cannot parse past I32",
+            id="map-too-deep",
+        ),
+        # a set or map of 2^31 elements (collection sizes are i32)
+        pytest.param(
+            b"\xba\xf5\x80\x80\x80\x80\x08",
+            "Collection size 2147483648",
+            id="set-too-large",
+        ),
+        pytest.param(
+            b"\xbb\x80\x80\x80\x80\x08",
+            "Collection size 2147483648",
+            id="map-too-large",
+        ),
+        # a map whose key type is 0
+        pytest.param(b"\xbb\x01\x05", "map element type 0", id="map-key-type"),
+        # a list<i32> count padded to 11 bytes, or with bit 64 set
+        pytest.param(
+            b"\xb9\xf5\x81" + b"\x80" * 9 + b"\x00\x02",
+            "Invalid varint",
+            id="varint-too-long",
+        ),
+        pytest.param(
+            b"\xb9\xf5\x81" + b"\x80" * 8 + b"\x02\x02",
+            "Invalid varint",
+            id="varint-overflow",
+        ),
+        # bit 63 set: a valid varint, but too large a count
+        pytest.param(
+            b"\xb9\xf5\x81" + b"\x80" * 8 + b"\x01",
+            "Collection size 9223372036854775809",
+            id="varint-bit-63",
+        ),
+    ],
+)
+def test_read_parquet_rejects_malformed_unknown_field(field: bytes, match: str) -> None:
+    tbl = pa.table({"x": [2.5]})
+    f = _write_patched_parquet(tbl, {UNTYPED_X: b"\x18\x01x" + field + b"\x00"})
+    with pytest.raises(pl.exceptions.ComputeError, match=match):
+        pl.read_parquet(f)
+
+
+@pytest.mark.parametrize(
+    ("old", "new", "match"),
+    [
+        # more schema elements than remaining footer bytes
+        pytest.param(
+            b"\x15\x04\x19\x2c",
+            b"\x15\x04\x19\xfc\xff\xff\xff\xff\x07",
+            "list count 2147483647 exceeds remaining input",
+            id="schema-count",
+        ),
+        # a `max_value` length of 2^32 + 8 (must not be truncated to 8)
+        pytest.param(
+            b"\x28\x08",
+            b"\x28\x88\x80\x80\x80\x10",
+            "binary length 4294967304 exceeds u32::MAX",
+            id="statistics-length",
+        ),
+    ],
+)
+def test_read_parquet_rejects_oversized_footer_length(
+    old: bytes, new: bytes, match: str
+) -> None:
+    with pytest.raises(pl.exceptions.ComputeError, match=match):
+        pl.read_parquet(_write_patched_parquet(pa.table({"x": [2.5]}), {old: new}))
```

#### Recent Merged Pull Requests:
- **PR #31615** (closed): fix: Preserve fractional scalars in integer Series arithmetic and comparisons (@Marchematics)
- **PR #31611** (2026-12-14): fix: Raise instead of panicking on writes to `hf://` paths (@kdn36)
- **PR #31595** (closed): fix(python): Allow re-entering a Config context manager (@wangentong50-cmyk)
- **PR #31578** (2026-12-11): feat: Better OOC disk space limits (@orlp)
- **PR #31576** (2026-12-11): fix: Order categoricals in nested and extension dtypes by their strings in `search_sorted` and `is_sorted` (@dancsi)
- **PR #31571** (2026-12-11): perf: Fuse simple projections into InMemorySource nodes (@orlp)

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

## X. Raise instead of panicking on writes to `hf://` paths

**RULE**:
When implementing operations in `crates/polars-io/src/cloud/object_store_setup.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pola-rs/polars. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `70e52037`: Raise instead of panicking on writes to `hf://` paths. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/polars-io/src/cloud/object_store_setup.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            CloudType::Hf => polars_bail!(
                InvalidOperation: "unresolved Hugging Face path: {}", self.path
            ),
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            CloudType::Hf => panic!("impl error: unresolved hf:// path"),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `70e52037` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
