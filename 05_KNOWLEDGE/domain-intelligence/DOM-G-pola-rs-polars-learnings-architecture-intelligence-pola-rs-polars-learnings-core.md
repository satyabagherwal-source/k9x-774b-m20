# Domain G — Architecture Intelligence: Architecture Intelligence: pola-rs-polars-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pola-rs-polars-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T03:14:09.746Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pola-rs-polars-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pola-rs-polars-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T03:14:09.746Z`  
> **Learning ID**: `LEARN-EVO-pola-rs-polars-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pola-rs-polars-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pola-rs-polars-learnings.md`  
> **Source**: github ([https://github.com/pola-rs/polars](https://github.com/pola-rs/polars))  
> **Source Version**: `0a14e573`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T03:13:47.911Z  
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
> **Harvest Timestamp**: 2026-12-30T03:13:47.790Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pola-rs/polars`
- **Description**: Extremely fast Query Engine for DataFrames, written in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 40947 stars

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
- **Issue #31818** (2026-12-29): **collect_batches hides an engine panic and returns partial data, which sink_delta commits**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import polars as pl  n = 100_003 # Only the last row makes the engine panic. width = pl.when(pl.col("i") == n - 1).then(2**63 - 1).otherwise(1) lf = pl.LazyFrame({"i": range(n)}).select("i", s=pl.col("i").cast(pl.String).str.zfill(width))  print(sum(df.height for df in lf.collect_batches(chunk_size=10_000)))  # no error, rows missing lf.collect(engine="streaming")  # PanicException ```  The first statement prints `0` or `10000`, depending on timing, instead of raising. The second one raises:  ``` pyo3_runtime.PanicException: Formatting argument out of range ```  ### Log output  ```shell polars-stream: running sink_batches in subgraph polars-stream: running select in subgraph polars-stream: running in-memory-source in subgraph  thread 'async-executor-12' (1307699) panicked at crates/polars-ops/src/chunked_array/strings/pad.rs:53:13: Formatting argument out of range ```  ### Issue description  If the streaming engine panics while `collect_batches` runs, the iterator ends as if the query were complete. The panic is printed to `stderr`, but the caller gets part of the rows and no exception.  **Delta:** `sink_delta` writes through `collect_batches` for `mode="merge"`, and when `delta_write_options` are given. It then commits the incomplete data and reports suc
  **Post-Mortem & Fix Analysis**:
  > Reproduced both behaviours. The root cause is that `collect_batches` runs the streaming engine inside a worker and the panic in the worker is only printed to stderr, never surfaced to the Python iterator. `sink_delta`'s `merge` and the `delta_write_options` path then commit whatever rows made it through before the panic.  Two concrete fixes, in order of impact:  1. In `collect_batches`, wrap the worker that drives the streaming pipeline so a panic is captured (e.g. via `std::panic::catch_unwind` or by checking the bridge's error channel on each `__next__`) and re-raised as a `ComputeError` from the iterator. This single change fixes `collect_batches`, `sink_delta` (both `merge` and `overwrite` with `delta_write_options`), and the disk-spill case in #31578 you mentioned — `collect` already raises, so `collect_batches` should be a strict superset.  2. Independently, `sink_delta` shouldn't commit until the iterator has signalled clean completion. Even with (1), a half-written commit could

- **Issue #31762** (2026-12-24): **Streaming `over` uses quadratic memory with `implode(maintain_order=False)`**
  *Symptoms*: ### Checks  - [x] I have checked that this issue has not already been reported. - [x] I have confirmed this bug exists on the [latest version](https://pypi.org/project/polars/) of Polars.  ### Reproducible example  ```python import resource  import polars as pl  maintain_order = False  # with True, the peak memory increases by only ~15 MiB n, groups = 40_000, 10  lf = pl.LazyFrame({"x": pl.repeat(1.0, n, eager=True)}).with_columns(g=pl.int_range(n) % groups) query = lf.select(pl.col("x").implode(maintain_order=maintain_order).list.sum().over("g"))  before = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss query.collect(engine="streaming") after = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss print(pl.__version__, (after - before) // 1024, "MiB") ```   ### Log output  ```shell  ```  ### Issue description  Increase of the peak memory for a column of 40,000 `Float64` values (0.3 MB), on Linux with 16 threads:  | Polars | `maintain_order=True` | `maintain_order=False` | |---|---:|---:| | 1.39.3 | 13 MiB | 13 MiB | | 1.40.0 | 13 MiB | ~2,900 MiB | | 1.44.2 | 12 MiB | ~3,000 MiB | | 2.2.0 | 15 MiB | 1,242 MiB |  Doubling `n` in the example roughly quadruples the increase (Polars 2.2.0, `maintain_order=False`):  | `n` | 10,000 | 20,000 | 40,000 | 80,000 | |---|---:|---:|---:|---:| | Increase | 93 MiB | 324 MiB | 1,241 MiB | 4,908 MiB |  Parallelism is not the cause: on 2.2.0, the increase is practically the same with `POLARS_MAX_THREADS=1`.  Only the streaming engine is affec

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

### Incident Patch 1: `4f8569f4` (2026-12-29)
**Commit Message**: fix: Raise in `collect_batches` if the engine panics instead of returning partial data (#31825)

**File**: `crates/polars-lazy/src/frame/mod.rs` (modified, +12/-5)
```diff
@@ -776,7 +776,7 @@ impl LazyFrame {
         let ldf = self.sink_batches(
             PlanCallback::new(move |df| {
                 // Stop if receiver has closed.
-                let send_result = send.send(Ok(df));
+                let send_result = send.send(Ok(Ok(df)));
                 Ok(send_result.is_err())
             }),
             maintain_order,
@@ -785,8 +785,11 @@ impl LazyFrame {
         let runner = move || {
             // We use spawn_blocking here as it has a high blocking thread pool limit.
             polars_core::runtime::ASYNC.spawn_blocking(move || {
-                if let Err(e) = ldf.collect_with_engine(engine) {
-                    runner_send.send(Err(e)).ok();
+                let run = std::panic::AssertUnwindSafe(|| ldf.collect_with_engine(engine));
+                match std::panic::catch_unwind(run) {
+                    Ok(Ok(_)) => {},
+                    Ok(Err(e)) => drop(runner_send.send(Ok(Err(e)))),
+                    Err(panic) => drop(runner_send.send(Err(panic))),
                 }
             });
         };
@@ -2457,7 +2460,8 @@ fn to_planned_query(node: Node, ir_arena: &Arena<IR>, expr_arena: &Arena<AExpr>)
 }
 
 pub struct CollectBatches {
-    recv: Receiver<PolarsResult<DataFrame>>,
+    /// Holds a panic of the query as `Err`. The query is complete only when it ends without one.
+    recv: Receiver<std::thread::Result<PolarsResult<DataFrame>>>,
     runner: Option<Box<dyn FnOnce() + Send + 'static>>,
 }
 
@@ -2475,6 +2479,9 @@ impl Iterator for CollectBatches {
 
     fn next(&mut self) -> Option<Self::Item> {
         self.start();
-        self.recv.recv().ok()
+        match self.recv.recv().ok()? {
+            Ok(batch) => Some(batch),
+            Err(panic) => std::panic::resume_unwind(panic),
+        }
     }
 }
```

**File**: `crates/polars-python/src/lazyframe/general.rs` (modified, +10/-2)
```diff
@@ -22,7 +22,7 @@ use polars_plan::dsl::dsl_resolver::DslResolver;
 use polars_plan::plans::{AExpr, HintIR, IR, Sorted};
 use polars_utils::arena::{Arena, Node};
 use polars_utils::python_function::PythonObject;
-use pyo3::exceptions::{PyTypeError, PyValueError};
+use pyo3::exceptions::{PyKeyboardInterrupt, PyTypeError, PyValueError};
 use pyo3::prelude::*;
 use pyo3::pybacked::PyBackedStr;
 use pyo3::types::{PyCapsule, PyDict, PyDictMethods, PyList, PyMapping};
@@ -1771,7 +1771,15 @@ impl PyCollectBatches {
 
     fn __next__(slf: PyRef<'_, Self>, py: Python) -> PyResult<Option<PyDataFrame>> {
         let inner = Arc::clone(&slf.inner);
-        py.enter_polars(|| PolarsResult::Ok(inner.lock().next().transpose()?.map(PyDataFrame::new)))
+        let batch = py.enter_polars(|| {
+            PolarsResult::Ok(inner.lock().next().transpose()?.map(PyDataFrame::new))
+        });
+        if matches!(&batch, Err(e) if e.is_instance_of::<PyKeyboardInterrupt>(py)) {
+            // Consume the signal that Python still has pending, which would otherwise raise a
+            // second KeyboardInterrupt. This runs signal handlers, so no locks may be held here.
+            py.check_signals()?;
+        }
+        batch
     }
 
     #[allow(unused_variables)]
```

**File**: `py-polars/tests/unit/io/test_collect_batches.py` (modified, +29/-0)
```diff
@@ -7,6 +7,7 @@
 import pytest
 
 import polars as pl
+from polars.exceptions import PanicException
 from polars.testing import assert_frame_equal
 
 if TYPE_CHECKING:
@@ -48,6 +49,34 @@ def test_collect_batches() -> None:
     assert_frame_equal(pl.concat(frames), df)
 
 
+def _panics_on_last_row(n_rows: int) -> pl.LazyFrame:
+    def f(s: pl.Series) -> pl.Series:
+        if s[-1] == n_rows - 1:
+            # Raising this from Python panics in Rust.
+            msg = "engine panic"
+            raise PanicException(msg)
+        return s
+
+    return pl.LazyFrame({"a": range(n_rows)}).select(
+        pl.col("a").map_batches(f, return_dtype=pl.Int64, is_elementwise=True)
+    )
+
+
+@pytest.mark.parametrize("engine", ["in-memory", "streaming"])
+@pytest.mark.parametrize("lazy", [True, False])
+def test_collect_batches_raises_panic_31818(engine: EngineType, lazy: bool) -> None:
+    lf = _panics_on_last_row(10_000)
+    with pytest.raises(PanicException, match="engine panic"):
+        for _ in lf.collect_batches(engine=engine, chunk_size=100, lazy=lazy):
+            pass
+
+
+def test_collect_batches_arrow_c_stream_raises_panic_31818() -> None:
+    pa = pytest.importorskip("pyarrow")
+    with pytest.raises(OSError, match="engine panic"):
+        pa.table(_panics_on_last_row(10_000).collect_batches(chunk_size=100))
+
+
 def test_chunk_size() -> None:
     df = pl.DataFrame({"a": range(113)})
 
```

**File**: `py-polars/tests/unit/io/test_delta.py` (modified, +46/-2)
```diff
@@ -9,7 +9,7 @@
 from datetime import UTC, date, datetime
 from decimal import Decimal
 from pathlib import Path
-from typing import TYPE_CHECKING, Any
+from typing import TYPE_CHECKING, Any, Literal
 
 import pyarrow as pa
 import pytest
@@ -22,7 +22,7 @@
 import polars as pl
 from polars._plr import PyLazyFrame
 from polars._utils.wrap import wrap_ldf
-from polars.exceptions import ArgumentRemovedError, ComputeError
+from polars.exceptions import ArgumentRemovedError, ComputeError, PanicException
 from polars.io.cloud._utils import NoPickleOption
 from polars.io.cloud.credential_provider._builder import (
     _init_credential_provider_builder,
@@ -607,6 +607,50 @@ def test_write_delta_with_merge_and_no_table(tmp_path: Path) -> None:
         )
 
 
+@pytest.mark.write_disk
+@pytest.mark.parametrize("mode", ["merge", "overwrite"])
+def test_sink_delta_does_not_commit_after_panic_31818(
+    tmp_path: Path, mode: Literal["merge", "overwrite"]
+) -> None:
+    def f(s: pl.Series) -> pl.Series:
+        if s[-1] == 9_999:
+            # Raising this from Python panics in Rust.
+            msg = "engine panic"
+            raise PanicException(msg)
+        return s
+
+    lf = pl.LazyFrame({"a": range(10_000)}).select(
+        pl.col("a").map_batches(f, return_dtype=pl.Int64, is_elementwise=True)
+    )
+    df = pl.DataFrame({"a": [-1, -2]})
+    df.write_delta(tmp_path)
+
+    def write() -> None:
+        if mode == "merge":
+            lf.sink_delta(
+                tmp_path,
+                mode="merge",
+                delta_merge_options={
+                    "predicate": "s.a = t.a",
+                    "source_alias": "s",
+                    "target_alias": "t",
+                },
+            ).when_not_matched_insert_all().execute()
+        else:
+            # With `delta_write_options`, deltalake writes instead of the native sink.
+            lf.sink_delta(
+                tmp_path,
+                mode="overwrite",
+                delta_write_options={"commit_properties": None},
+            )
+
+    with pytest.raises(Exception, match="engine panic"):
+        write()
+
+    assert DeltaTable(tmp_path).version() == 0
+    assert_frame_equal(pl.read_delta(tmp_path), df)
+
+
 @pytest.mark.write_disk
 def test_write_delta_with_merge(tmp_path: Path) -> None:
     df = pl.DataFrame({"a": [1, 2, 3]})
```

**File**: `py-polars/tests/unit/ooc/test_ooc.py` (modified, +3/-0)
```diff
@@ -87,3 +87,6 @@ def test_ooc_min_free_disk_aborts_query(
     q = pl.LazyFrame({"a": range(100_000)}).sort("a", descending=True)
     with pytest.raises(pl.exceptions.ComputeError, match="out of disk space"):
         q.collect(engine="streaming")
+    with pytest.raises(pl.exceptions.ComputeError, match="out of disk space"):
+        for _ in q.collect_batches(engine="streaming"):
+            pass
```

---

### Incident Patch 2: `0a14e573` (2026-12-29)
**Commit Message**: fix(python): Don't load Iceberg tables with PyIceberg on every scan (#31895)

**File**: `py-polars/src/polars/io/iceberg/_dataset.py` (modified, +3/-1)
```diff
@@ -688,7 +688,9 @@ def to_dataset_scan(
         iceberg_filter: str | None = None,
     ) -> tuple[LazyFrame, str] | None:
         """Construct a LazyFrame scan."""
-        _record_read(self.table.get().metadata.table_uuid)
+        # Loads the table with PyIceberg, so only if a statement asks for it.
+        if _TABLE_READS:
+            _record_read(self.table.get().metadata.table_uuid)
         names = self._file_position_names() or ()
         # Computed by the scan, not read from the table.
         if names:
```

---

### Incident Patch 3: `157999df` (2026-12-29)
**Commit Message**: fix: Renew vended storage credentials during Iceberg table maintenance (#31629)

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `py-polars/src/polars/io/iceberg/_credentials.py` (modified, +142/-10)
```diff
@@ -4,6 +4,7 @@
 
 import hashlib
 import pickle
+import threading
 import time
 from typing import TYPE_CHECKING, Any, Final, Literal
 
@@ -22,7 +23,10 @@
     _reusable_catalog,
 )
 from polars.io.iceberg._plugin import (
+    _ADLS_SAS_TOKEN,
+    _AZURE_SCHEMES,
     _PROPERTY_SCHEMES,
+    _S3_CLIENT_PROPERTIES,
     _account_sas_properties,
     _catalog_storage_options,
     _is_credential_key,
@@ -46,6 +50,10 @@
 # The catalog is asked again this long after a failed renewal, or one that gave
 # expired credentials.
 _RETRY_SECONDS = 10
+# A renewing FileIO looks at most this often whether its credentials are expiring:
+# a catalog that cannot renew them is not asked at every use. Sooner if they expire
+# before that.
+_FILE_IO_CHECK_SECONDS = 10
 
 # Vended credentials that the catalog renews, by FileIO property prefix: object
 # store key → the key the credential provider returns it under
@@ -313,22 +321,29 @@ def _now() -> float:
     return time.time()
 
 
-def refresh_file_io(
-    tbl: pyiceberg.table.Table, current: pyiceberg.table.Table | None = None
+def renew_file_io(
+    tbl: pyiceberg.table.Table,
+    current: pyiceberg.table.Table | None = None,
+    *,
+    force: bool = False,
 ) -> None:
     """
     Give `tbl` a FileIO with newly vended credentials, if its own are expiring.
 
     For the PyIceberg side of a sink (manifests, cleanup), which may run long after
     the table was loaded. Best effort: on failure, the FileIO is left as it is.
-    `current` is the table as loaded just now, if the caller has it.
+    `current` is the table as loaded just now, if the caller has it. With `force`,
+    credentials that expire are renewed also if they are not expiring yet: before a
+    step that cannot renew them underway.
+
+    Only the credentials change: the FileIO is also left as it is if the new one is
+    of another type or reaches another object store. Files listed with the one may
+    be deleted with the other.
     """
     expires_at = _expires_at(tbl.io.properties, _table_location(tbl))
-    if (
-        not _reloadable(tbl)
-        or expires_at is None
-        or expires_at - _RENEW_BEFORE_EXPIRY_SECONDS > _now()
-    ):
+    if not _reloadable(tbl) or expires_at is None:
+        return
+    if not force and expires_at - _RENEW_BEFORE_EXPIRY_SECONDS > _now():
         return
     if current is None:
         try:
@@ -340,5 +355,122 @@ def refresh_file_io(
                 )
             return
     # Not those of a table dropped and created again.
-    if current.metadata.table_uuid == tbl.metadata.table_uuid:
-        tbl.io = current.io
+    if current.metadata.table_uuid != tbl.metadata.table_uuid:
+        return
+    if not _same_store(tbl.io, current.io, _table_location(tbl)):
+        if verbose():
+            eprint(
+                "iceberg: the table's storage credentials are not renewed: the "
+                "catalog now gives another FileIO or object store"
+            )
+        return
+    tbl.io = current.io
+
+
+def _same_store(old: Any, new: Any, location: str) -> bool:
+    """Whether FileIO `new` reaches the object store of `old`, at `location`."""
+    return type(new) is type(old) and _store_properties(
+        old.properties, location
+    ) == _store_properties(new.properties, location)
+
+
+def _store_properties(properties: Mapping[str, Any], location: str) -> dict[str, Any]:
+    """
+    The FileIO properties of `location`'s cloud, without those the catalog renews.
+
+    That is all that tells where a path of the table is: the endpoint, the storage
+    account. Not the properties of the catalog itself (e.g. its own token).
+    """
+    from polars.io.iceberg._dataset import ICEBERG_TO_OBJECT_STORE_CONFIG_KEY_MAP
+
+    scheme = _url_scheme(location)
+    prefixes = tuple(p for p, schemes in _PROPERTY_SCHEMES.items() if scheme in schemes)
+    renewable = _RENEWABLE_CREDENTIAL_KEYS.get(_credential_prefix(location), {})
+
+    def renewed(key: str) -> bool:
+        # Per-account SAS tokens and expiries are named after the account's host.
+        if key.startswith(f"{_ADLS_SAS_TOKEN}.") or "expires-at" in key:
+            return True
+        key = _S3_CLIENT_PROPERTIES.get(key, key)
+        return ICEBERG_TO_OBJECT_STORE_CONFIG_KEY_MAP.get(key) in renewable
+
+    if scheme in _AZURE_SCHEMES:
+        # PyIceberg sets it in the properties of a FileIO at its first use: a FileIO
+        # just loaded does not have it yet.
+        account = _default_adls_account_name(properties, location)
+        properties = {"adls.account-name": account, **properties}
+
+    # Empty values are unset, as in PyIceberg.
+    return {
+        k: v
+        for k, v in properties.items()
+        if k.startswith(prefixes) and v not in ("", None) and not renewed(k)
+    }
+
+
+def _default_adls_account_name(properties: Mapping[str, Any], location: str) -> str:
+    """
+    The account PyIceberg accesses if the properties have no `adls.account-name`.
+
```

**File**: `py-polars/src/polars/io/iceberg/_maintenance.py` (modified, +25/-15)
```diff
@@ -109,6 +109,7 @@ def rewrite_manifests(
     from pyiceberg.exceptions import CommitFailedException, CommitStateUnknownException
     from pyiceberg.table import Table
 
+    from polars.io.iceberg._credentials import renewing_file_io
     from polars.io.iceberg._sink import (
         _SINK_UUID_PROPERTY,
         _AlreadyCommitted,
@@ -161,7 +162,8 @@ def rewrite_manifests(
         table.name(),
         table.metadata,
         table.metadata_location,
-        table.io,
+        # Vended credentials may expire while the manifests are read and written.
+        renewing_file_io(table),
         catalog,  # type: ignore[arg-type]
         table.config,
     )
@@ -721,7 +723,7 @@ def rewrite_data_files(
     from pyiceberg.table import Table
 
     from polars.io.iceberg._cache import commit_file_io, release_commit_file_io
-    from polars.io.iceberg._credentials import refresh_file_io
+    from polars.io.iceberg._credentials import renewing_file_io
     from polars.io.iceberg._delete import _candidate_tasks, _WriteBase
     from polars.io.iceberg._planning import plan_files
     from polars.io.iceberg._sink import (
@@ -780,29 +782,27 @@ def rewrite_data_files(
     state = IcebergSinkState.new(table, storage_options=storage_options)
     sink_uuid = state.sink_uuid_str
     catalog = _SinkCatalog(table.catalog, sink_uuid, verbose=False)
+    # Vended credentials may expire while the groups are written, and while the
+    # commit rewrites the manifests of the removed files.
+    commit_io = commit_file_io(renewing_file_io(table))
     # the commit's base: the snapshot planned on, also if `table` is refreshed
     wrapped = Table(
         table.name(),
         table.metadata,
         table.metadata_location,
-        table.io,
+        commit_io,
         catalog,  # type: ignore[arg-type]
         table.config,
     )
     written: list[tuple[list[_IcebergSinkedFile], int | None]] = []
     producers: list[Any] = []
     landed = False
-    commit_io = table.io
     try:
         # one by one: a failed group keeps the earlier ones' files for the cleanup
         written.extend(
             _write_group(table, group, binpack, storage_options, sink_uuid)
             for group in groups
         )
-        # vended credentials may have expired while the groups were written
-        refresh_file_io(table)
-        commit_io = commit_file_io(table.io)
-        wrapped.io = commit_io
         with _replace_transaction(wrapped, sink_uuid, replace, "main") as tx:
             _assert_replace_base(tx, replace)
             added = [
@@ -1290,6 +1290,7 @@ def _delete_expired_files(
     from pyiceberg.utils.properties import property_as_bool
 
     from polars._warnings import issue_warning
+    from polars.io.iceberg._credentials import renewing_file_io
 
     def keep_files(reason: str) -> ExpiredFiles:
         issue_warning(
@@ -1315,7 +1316,8 @@ def keep_files(reason: str) -> ExpiredFiles:
     ]
     if not removed:
         return ExpiredFiles()
-    io = table.io
+    # Vended credentials may expire while manifests are read and files are deleted.
+    io = renewing_file_io(table)
     executor = ExecutorFactory.get_or_create()
 
     # Kept: the names of kept manifest lists, manifests and statistics.
@@ -1559,6 +1561,7 @@ def remove_orphan_files(
     """
     from polars._warnings import issue_warning
     from polars.exceptions import InvalidOperationError
+    from polars.io.iceberg._credentials import renewing_file_io
 
     _refuse_without_gc(table.metadata, name, _ORPHANS_REFUSED)
     _refuse_refs_loading(table, name, _ORPHANS_REFUSED)
@@ -1573,21 +1576,25 @@ def remove_orphan_files(
         raise InvalidOperationError(msg)
     table_location = table.location().rstrip("/")
     root = table_location if location is None else location.rstrip("/")
-    _check_location(table.io, root, table_location, name)
+    # Vended credentials may expire during the run. The listing and the deletes use
+    # the filesystem of the FileIO itself: `renewed()`.
+    io = renewing_file_io(table)
+    _check_location(io.renewed(), root, table_location, name)
 
     before = table.metadata
     # The files referenced before the listing must all be in it.
     referenced = _readable_references(table, name)
     referenced_location = table.metadata_location
     try:
-        listed = _list_files(table.io, root)
+        # The listing cannot renew them underway: it fails if it outlasts them.
+        listed = _list_files(io.renewed(force=True), root)
     except NotImplementedError:
         raise
     except Exception as error:
         msg = f"{_ORPHANS_REFUSED.format(name)}: listing '{root}' failed ({error})"
         raise InvalidOperationError(msg) from error
     _check_listing(
-        table.io,
+        io.renewed(),
         listed,
         referenced,
         table.metadata_location,
@@ -1609,7 +1616,7 @@ def remove_orphan_files(
             referenced = referenced | _readable_references(current_tab
```

**File**: `py-polars/src/polars/io/iceberg/_sink.py` (modified, +4/-4)
```diff
@@ -2771,12 +2771,12 @@ def commit(self, sinked_files: list[_IcebergSinkedFile]) -> pl.DataFrame:
         if verbose:
             eprint(f"IcebergSinkState[commit]: mode: '{self.mode}'")
 
-        from polars.io.iceberg._credentials import refresh_file_io
+        from polars.io.iceberg._credentials import renew_file_io
 
         table = self.table()
         # The manifests are written with the table's FileIO, whose vended credentials
         # may have expired while the data was written.
-        refresh_file_io(table)
+        renew_file_io(table)
 
         try:
             self._commit(table, sinked_files, verbose=verbose)
@@ -3428,14 +3428,14 @@ def _may_have_landed(self, *, missing_table: bool = False) -> bool:
         """
         from pyiceberg.exceptions import NoSuchTableError
 
-        from polars.io.iceberg._credentials import refresh_file_io
+        from polars.io.iceberg._credentials import renew_file_io
 
         table = self.table()
         try:
             current = table.catalog.load_table(table.name())
             if _landed(current, table, self.sink_uuid_str):
                 return True
-            refresh_file_io(table, current)
+            renew_file_io(table, current)
         except NoSuchTableError:
             return missing_table
         except Exception:
```

**File**: `py-polars/tests/unit/io/test_iceberg.py` (modified, +185/-7)
```diff
@@ -6664,35 +6664,213 @@ def test_sink_iceberg_commit_renews_file_io(
 
     # The table's FileIO is kept while its credentials are valid.
     file_io = tbl.io
-    credentials.refresh_file_io(tbl)
+    credentials.renew_file_io(tbl)
     assert tbl.io is file_io
 
+    # Unless the caller cannot renew them underway.
+    credentials.renew_file_io(tbl, force=True)
+    assert tbl.io is not file_io
+    file_io = tbl.io
+
     # A catalog that cannot be reached leaves it as it is.
     clock.now = now + 3600
     load_table = catalog.load_table
     plmonkeypatch.setattr(catalog, "load_table", lambda identifier: 1 / 0)
-    credentials.refresh_file_io(tbl)
+    credentials.renew_file_io(tbl)
     assert tbl.io is file_io
 
     # A table the caller loaded already is not loaded again.
     catalog.properties.update(_gcs_vended_properties("t2", now + 7200))
-    credentials.refresh_file_io(tbl, load_table(tbl.name()))
+    credentials.renew_file_io(tbl, load_table(tbl.name()))
     assert tbl.io.properties["gcs.oauth2.token"] == "t2"
 
     plmonkeypatch.setattr(catalog, "load_table", load_table)
     clock.now = now + 7200
     catalog.properties.update(_gcs_vended_properties("t3", now + 9000))
-    credentials.refresh_file_io(tbl)
+    credentials.renew_file_io(tbl)
     assert tbl.io.properties["gcs.oauth2.token"] == "t3"
 
+    # Only the credentials are renewed: a FileIO of another object store or type
+    # is not taken over. Files listed with the one may be deleted with the other.
+    file_io = tbl.io
+    clock.now = now + 9000
+    catalog.properties.update(_gcs_vended_properties("t4", now + 9900))
+    for key, value in (
+        ("gcs.service.host", "http://other:4443"),
+        ("py-io-impl", "pyiceberg.io.fsspec.FsspecFileIO"),
+    ):
+        catalog.properties[key] = value
+        assert load_table(tbl.name()).io.properties["gcs.oauth2.token"] == "t4"
+        credentials.renew_file_io(tbl)
+        assert tbl.io is file_io
+        del catalog.properties[key]
+    # Properties of the catalog itself may change.
+    catalog.properties.update(
+        {**_gcs_vended_properties("t5", now + 9900), "token": "new"}
+    )
+    credentials.renew_file_io(tbl)
+    assert tbl.io.properties["gcs.oauth2.token"] == "t5"
+
     # The sink does so before it commits: manifests are written with the FileIO.
-    refreshed: list[pyiceberg.table.Table] = []
-    plmonkeypatch.setattr(credentials, "refresh_file_io", refreshed.append)
+    renewed: list[pyiceberg.table.Table] = []
+    plmonkeypatch.setattr(credentials, "renew_file_io", renewed.append)
     tbl, _ = new_iceberg_table(
         tmp_path / "b", schema=IcebergSchema(NestedField(1, "a", LongType()))
     )
     pl.LazyFrame({"a": [1]}).sink_iceberg(tbl, mode="append")
-    assert [t is tbl for t in refreshed] == [True]
+    assert [t is tbl for t in renewed] == [True]
+
+
+@pytest.mark.write_disk
+def test_renewing_file_io(tmp_path: Path, plmonkeypatch: PlMonkeyPatch) -> None:
+    import polars.io.iceberg._credentials as credentials
+
+    now = int(datetime.now().timestamp())
+    clock = _fixed_clock(plmonkeypatch, now)
+    tbl, catalog = _vended_table(
+        tmp_path, _gcs_vended_properties("t1", now + 3600), "gs"
+    )
+    loaded = tbl.io
+    file_io = credentials.renewing_file_io(tbl)
+
+    def token() -> str:
+        return str(file_io.renewed().properties["gcs.oauth2.token"])
+
+    # The table's own FileIO, while its credentials are valid.
+    assert file_io.renewed() is loaded
+
+    # Renewed on use, before they expire.
+    catalog.properties.update(_gcs_vended_properties("t2", now + 7200))
+    clock.now = now + 3600 - 30
+    assert token() == "t2"
+    assert file_io.properties["gcs.oauth2.token"] == "t2"
+    assert file_io.renewed() is tbl.io
+
+    # A catalog that cannot be reached is asked again after a while, not at every use.
+    clock.now = now + 7200 - 30
+    loads: list[Any] = []
+    load_table = catalog.load_table
+
+    def unreachable(identifier: Any) -> Any:
+        loads.append(identifier)
+        raise ConnectionError
+
+    plmonkeypatch.setattr(catalog, "load_table", unreachable)
+    assert token() == "t2"
+    assert token() == "t2"
+    assert len(loads) == 1
+    clock.now += 10
+    assert token() == "t2"
+    assert len(loads) == 2
+
+    # But again once the credentials expire, if that is sooner: the catalog may be
+    # back by then.
+    clock.now = now + 7200 - 4
+    assert token() == "t2"
+    assert len(loads) == 3
+    clock.now = now + 7200 - 1
+    assert token() == "t2"
+    assert len(loads) == 3
+    clock.now = now + 7200
+    assert token() == "t2"
+    assert len(loads) == 4
+
+    # A failure that takes long is not repeated at every use: the wait starts after
+    # the attempt.
+    def slow(identifier: Any) -> Any:
+        clock.now += 30
+        return unreachable(identifier)
+
+    plmonkeypatch.setattr(catalog, "load_table", slow)
+    clock.now += 10
+    assert tok
```

**File**: `py-polars/tests/unit/sql/test_catalogs.py` (modified, +185/-0)
```diff
@@ -9835,6 +9835,41 @@ def unreferenced_avro_files(catalog: CountingCatalog, *identifier: str) -> set[s
 }
 
 
+def renewed_at_every_use(monkeypatch: pytest.MonkeyPatch) -> list[tuple[Any, bool]]:
+    """
+    Give a table a new FileIO at every use of its renewing FileIO.
+
+    Returns the FileIOs given, each with whether its renewal was forced.
+    """
+    import polars.io.iceberg._credentials as credentials
+
+    renewals: list[tuple[Any, bool]] = []
+    monkeypatch.setattr(credentials, "_FILE_IO_CHECK_SECONDS", 0)
+
+    def renew_file_io(tbl: Any, current: Any = None, *, force: bool = False) -> None:
+        tbl.io = type(tbl.io)(tbl.io.properties)
+        renewals.append((tbl.io, force))
+
+    monkeypatch.setattr(credentials, "renew_file_io", renew_file_io)
+    return renewals
+
+
+def recorded_avro_reads(monkeypatch: pytest.MonkeyPatch) -> list[Any]:
+    """The FileIOs that manifest lists and manifests are read with, at each read."""
+    from pyiceberg.io.pyarrow import PyArrowFileIO
+
+    read_with: list[Any] = []
+    new_input = PyArrowFileIO.new_input
+
+    def recording_new_input(self: Any, location: str) -> Any:
+        if location.endswith(".avro"):
+            read_with.append(self)
+        return new_input(self, location)
+
+    monkeypatch.setattr(PyArrowFileIO, "new_input", recording_new_input)
+    return read_with
+
+
 @pytest.mark.write_disk
 @pytest.mark.parametrize(
     "statement",
@@ -9868,6 +9903,35 @@ def test_call_rewrite_manifests(lake: CountingCatalog, statement: str) -> None:
     assert ctx.execute(query, eager=True).item() == 3
 
 
+@pytest.mark.write_disk
+def test_call_rewrite_manifests_renews_storage_credentials(
+    lake: CountingCatalog, monkeypatch: pytest.MonkeyPatch
+) -> None:
+    from pyiceberg.io.pyarrow import PyArrowFileIO
+
+    ctx = lake_ctx(lake)
+    ctx.execute("INSERT INTO lineitem VALUES (3, 'c')")
+    renewals = renewed_at_every_use(monkeypatch)
+    written_with: list[Any] = []
+    new_output = PyArrowFileIO.new_output
+
+    def recording_new_output(self: Any, location: str) -> Any:
+        if location.endswith(".avro"):
+            written_with.append(self)
+        return new_output(self, location)
+
+    monkeypatch.setattr(PyArrowFileIO, "new_output", recording_new_output)
+
+    res = ctx.execute("CALL lake.system.rewrite_manifests('lineitem')", eager=True)
+
+    assert_frame_equal(res, pl.DataFrame([[2], [1]], schema=MANIFEST_COUNTS))
+    # Vended credentials may expire while manifests are read and written: the new
+    # manifest is written with renewed ones, and so is the manifest list after it.
+    assert len(written_with) == 2
+    assert {id(io) for io in written_with} <= {id(io) for io, _ in renewals}
+    assert written_with[0] is not written_with[1]
+
+
 @pytest.mark.write_disk
 def test_call_rewrite_manifests_specs_and_partitions(lake: CountingCatalog) -> None:
     ctx = lake_ctx(lake)
@@ -9990,6 +10054,45 @@ def test_call_expire_snapshots(lake: CountingCatalog, tmp_path: Path) -> None:
         ctx.execute(f"SELECT * FROM lineitem FOR VERSION AS OF {old[0]}", eager=True)
 
 
+@pytest.mark.write_disk
+def test_call_expire_snapshots_renews_storage_credentials(
+    lake: CountingCatalog, monkeypatch: pytest.MonkeyPatch
+) -> None:
+    from pyiceberg.io.pyarrow import PyArrowFileIO
+
+    ctx = lake_ctx(lake)
+    ctx.execute("INSERT INTO lineitem VALUES (3, 'c')")
+    ctx.execute("DELETE FROM lineitem WHERE k = 1")
+    renewals = renewed_at_every_use(monkeypatch)
+    read_with = recorded_avro_reads(monkeypatch)
+    deleted_with: list[Any] = []
+    delete = PyArrowFileIO.delete
+
+    def recording_delete(self: Any, location: Any) -> None:
+        deleted_with.append(self)
+        delete(self, location)
+
+    monkeypatch.setattr(PyArrowFileIO, "delete", recording_delete)
+
+    res = ctx.execute(
+        f"CALL lake.system.expire_snapshots(table => 'lineitem', older_than => {LATER})",
+        eager=True,
+    )
+
+    # A data file, a manifest and two manifest lists.
+    assert sum(res.row(0)) == 4
+    # Vended credentials may expire during the cleanup, long after the table was
+    # loaded: each delete uses the table's FileIO as renewed by then.
+    renewed = {id(io) for io, _ in renewals}
+    assert len(deleted_with) == 4
+    assert len({id(io) for io in deleted_with}) == 4
+    assert {id(io) for io in deleted_with} <= renewed
+    # So does each read of a manifest list or manifest before them.
+    assert read_with
+    assert len({id(io) for io in read_with}) == len(read_with)
+    assert {id(io) for io in read_with} <= renewed
+
+
 @pytest.mark.write_disk
 def test_call_expire_snapshots_retention(lake: CountingCatalog) -> None:
     ctx = lake_ctx(lake)
@@ -10752,6 +10855,54 @@ def test_call_remove_orphan_files_delete_fails(
     assert stray.exists()
 
 
+@pytest.mark.write_disk
+def test_call_remove_orphan_files_renews_storage_credentials(
+    lake: CountingCatalog, monkeypatch: pytest.
```

#### Recent Merged Pull Requests:
- **PR #31895** (2026-12-29): fix(python): Don't load Iceberg tables with PyIceberg on every scan (@kdn36)
- **PR #31892** (2026-12-29): docs: Add the polars CLI to the installation page (@kdn36)
- **PR #31880** (2026-12-29): perf: Read Iceberg deletion vectors without a HEAD request (@kdn36)
- **PR #31872** (2026-12-29): feat: Support TRANSLATE in SQL (@kdn36)
- **PR #31863** (2026-12-28): feat: Read the SQL clock in UTC and return CURRENT_TIMESTAMP with time zone UTC (@ritchie46)
- **PR #31862** (2026-12-28): feat: Support timestamps of different time zones in SQL operations (@ritchie46)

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

## X. Raise in `collect_batches` if the engine panics instead of returning partial dat

**RULE**:
When implementing operations in `crates/polars-lazy/src/frame/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pola-rs/polars. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4f8569f4`: Raise in `collect_batches` if the engine panics instead of returning partial data. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/polars-lazy/src/frame/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                let send_result = send.send(Ok(Ok(df)));
                let run = std::panic::AssertUnwindSafe(|| ldf.collect_with_engine(engine));
                match std::panic::catch_unwind(run) {
                    Ok(Ok(_)) => {},
                    Ok(Err(e)) => drop(runner_send.send(Ok(Err(e)))),
                    Err(panic) => drop(runner_send.send(Err(panic))),
    /// Holds a panic of the query as `Err`. The query is complete only when it ends without one.
    recv: Receiver<std::thread::Result<PolarsResult<DataFrame>>>,
        match self.recv.recv().ok()? {
            Ok(batch) => Some(batch),
            Err(panic) => std::panic::resume_unwind(panic),
        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                let send_result = send.send(Ok(df));
                if let Err(e) = ldf.collect_with_engine(engine) {
                    runner_send.send(Err(e)).ok();
    recv: Receiver<PolarsResult<DataFrame>>,
        self.recv.recv().ok()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4f8569f4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
