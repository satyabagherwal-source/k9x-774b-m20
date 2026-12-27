# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ydb-platform-ydb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ydb-platform-ydb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T12:41:30.237Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ydb-platform-ydb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ydb-platform-ydb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T12:41:30.237Z`  
> **Learning ID**: `LEARN-EVO-ydb-platform-ydb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ydb-platform-ydb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ydb-platform-ydb-learnings.md`  
> **Source**: github ([https://github.com/ydb-platform/ydb](https://github.com/ydb-platform/ydb))  
> **Source Version**: `047aae2c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T12:41:14.832Z  
> **Learning ID**: `learn-github-ydb-platform-ydb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ydb-platform/ydb

> **Canonical Artifact**: `07_PROJECT_LEARNING/ydb-platform-ydb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ydb-platform/ydb](https://github.com/ydb-platform/ydb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-27T12:41:14.826Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ydb-platform/ydb`
- **Description**: YDB is an open source Distributed SQL Database that combines high availability and scalability with strong consistency and ACID transactions
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4794 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/alphabet.rs`
```
use crate::util::int::Usize;

/// A representation of byte oriented equivalence classes.
///
/// This is used in finite state machines to reduce the size of the transition
/// table. This can have a particularly large impact not only on the total size
/// of an FSM, but also on FSM build times because it reduces the number of
/// transitions that need to be visited/set.
#[derive(Clone, Copy)]
pub(crate) struct ByteClasses([u8; 256]);

impl ByteClasses {
    /// Creates a new set of equivalence classes where all bytes are mapped to
    /// the same class.
    pub(crate) fn empty() -> ByteClasses {
        ByteClasses([0; 256])
    }

    /// Creates a new set of equivalence classes where each byte belongs to
    /// its own equivalence class.
    pub(crate) fn singletons() -> ByteClasses {
        let mut classes = ByteClasses::empty();
        for b in 0..=255 {
            classes.set(b, b);
        }
        classes
    }

    /// Set the equivalence class for the given byte.
    #[inline]
    pub(crate) fn set(&mut self, byte: u8, class: u8) {
        self.0[usize::from(byte)] = class;
    }

    /// Get the equivalence class for the given byte.
    #[inline]
    pub(crate) fn get(&self, byte: u8) -> u8 {
        self.0[usize::from(byte)]
    }

    /// Return the total number of elements in the alphabet represented by
    /// these equivalence classes. Equivalently, this returns the total number
    /// of equivalence classes.
    #[inline]
    pub(crate) fn alphabet_len(&self) -> usize {
        // Add one since the number of equivalence classes is one bigger than
        // the last one.
        usize::from(self.0[255]) + 1
    }

    /// Returns the stride, as a base-2 exponent, required for these
    /// equivalence classes.
    ///
    /// The stride is always the smallest power of 2 that is greater than or
    /// equal to the alphabet length. This is done so that converting between
    /// state IDs and indices can be done with shifts alone, which is much
    /// faster than integer division. The "stride2" is the exponent. i.e.,
    /// `2^stride2 = stride`.
    pub(crate) fn stride2(&self) -> usize {
        let zeros = self.alphabet_len().next_power_of_two().trailing_zeros();
        usize::try_from(zeros).unwrap()
    }

    /// Returns the stride for these equivalence classes, which corresponds
    /// to the smallest power of 2 greater than or equal to the number of
    /// equivalence classes.
    pub(crate) fn stride(&self) -> usize {
        1 << self.stride2()
    }

    /// Returns true if and only if every byte in this class maps to its own
    /// equivalence class. Equivalently, there are 257 equivalence classes
    /// and each class contains exactly one byte (plus the special EOI class).
    #[inline]
    pub(crate) fn is_singleton(&self) -> bool {
        self.alphabet_len() == 256
    }

    /// Returns an iterator over all equivalence classes in this set.
    pub(crate) fn iter(&self) -> ByteClassIter {
        ByteClassIter { it: 0..self.alphabet_len() }
    }

    /// Returns an iterator of the bytes in the given equivalence class.
    pub(crate) fn elements(&self, class: u8) -> ByteClassElements {
        ByteClassElements { classes: self, class, bytes: 0..=255 }
    }

    /// Returns an iterator of byte ranges in the given equivalence class.
    ///
    /// That is, a sequence of contiguous ranges are returned. Typically, every
    /// class maps to a single contiguous range.
    fn element_ranges(&self, class: u8) -> ByteClassElementRanges {
        ByteClassElementRanges { elements: self.elements(class), range: None }
    }
}

impl core::fmt::Debug for ByteClasses {
    fn fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        if self.is_singleton() {
            write!(f, "ByteClasses(<one-class-per-byte>)")
        } else {
            write!(f, "ByteClasses(")?;
            for (i, class) in self.iter().enumerate() {
                if i > 0 {
                    write!(f, ", ")?;
                }
                write!(f, "{:?} => [", class)?;
                for (start, end) in self.element_ranges(class) {
                    if start == end {
                        write!(f, "{:?}", start)?;
                    } else {
                        write!(f, "{:?}-{:?}", start, end)?;
                    }
                }
                write!(f, "]")?;
            }
            write!(f, ")")
        }
    }
}

/// An iterator over each equivalence class.
#[derive(Debug)]
pub(crate) struct ByteClassIter {
    it: core::ops::Range<usize>,
}

impl Iterator for ByteClassIter {
    type Item = u8;

    fn next(&mut self) -> Option<u8> {
        self.it.next().map(|class| class.as_u8())
    }
}

/// An iterator over all elements in a specific equivalence class.
#[derive(Debug)]
pub(crate) struct ByteClassElements<'a> {
    classes: &'a ByteClasses,
    class: u8,
    bytes: core::ops::RangeInclusive<u8>,
}

impl<'a> Iterator for ByteClassElements<'a> {
    type Item = u8;

    fn next(&mut self) -> Option<u8> {
        while let Some(byte) = self.bytes.next() {
            if self.class == self.classes.get(byte) {
                return Some(byte);
            }
        }
        None
    }
}

/// An iterator over all elements in an equivalence class expressed as a
/// sequence of contiguous ranges.
#[derive(Debug)]
pub(crate) struct ByteClassElementRanges<'a> {
    elements: ByteClassElements<'a>,
    range: Option<(u8, u8)>,
}

impl<'a> Iterator for ByteClassElementRanges<'a> {
    type Item = (u8, u8);

    fn next(&mut self) -> Option<(u8, u8)> {
        loop {
            let element = match self.elements.next() {
                None => return self.range.take(),
                Some(element) => element,
            };
            match self.range.take() {
                None => {
                    self.range = Some((element, element));
                }
                Some((start, end)) => {
                    if usize::from(end) + 1 != usize::from(element) {
                        self.range = Some((element, element));
                        return Some((start, end));
                    }
                    self.range = Some((start, element));
                }
            }
        }
    }
}

/// A partitioning of bytes into equivalence classes.
///
/// A byte class set keeps track of an *approximation* of equivalence classes
/// of bytes during NFA construction. That is, every byte in an equivalence
/// class cannot discriminate between a match and a non-match.
///
/// Note that this may not compute the minimal set of equivalence classes.
/// Basically, any byte in a pattern given to the noncontiguous NFA builder
/// will automatically be treated as its own equivalence class. All other
/// bytes---any byte not in any pattern---will be treated as their own
/// equivalence classes. In theory, all bytes not in any pattern should
/// be part of a single equivalence class, but in practice, we only treat
/// contiguous ranges of bytes as an equivalence class. So the number of
/// classes computed may be bigger than necessary. This usually doesn't make
/// much of a difference, and keeps the implementation simple.
#[derive(Clone, Debug)]
pub(crate) struct ByteClassSet(ByteSet);

impl Default for ByteClassSet {
    fn default() -> ByteClassSet {
        ByteClassSet::empty()
    }
}

impl ByteClassSet {
    /// Create a new set of byte classes where all bytes are part of the same
    /// equivalence class.
    pub(crate) fn empty() -> Self {
        ByteClassSet(ByteSet::empty())
    }

    /// Indicate the the range of byte given (inclusive) can discriminate a
    /// match between it and all other bytes outside of the range.
    pub(crate) fn set_range(&mut self, start: u8, end: u8) {
        debug_assert!(start <= end);
        if start > 0 {
            self.0.add(start - 1);
        }
        self.0.add(end);
    }

    /// Convert this boolean set to a map that maps all byte values to their
    /// corresponding equivalence class. The last mapping indicates the largest
    /// equivalence class identifier (which is never bigger than 255).
    pub(crate) fn byte_classes(&self) -> ByteClasses {
        let mut classes = ByteClasses::empty();
        let mut class = 0u8;
        let mut b = 0u8;
        loop {
            classes.set(b, class);
            if b == 255 {
                break;
            }
            if self.0.contains(b) {
                class = class.checked_add(1).unwrap();
            }
            b = b.checked_add(1).unwrap();
        }
        classes
    }
}

/// A simple set of bytes that is reasonably cheap to copy and allocation free.
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub(crate) struct ByteSet {
    bits: BitSet,
}

/// The representation of a byte set. Split out so that we can define a
/// convenient Debug impl for it while keeping "ByteSet" in the output.
#[derive(Clone, Copy, Default, Eq, PartialEq)]
struct BitSet([u128; 2]);

impl ByteSet {
    /// Create an empty set of bytes.
    pub(crate) fn empty() -> ByteSet {
        ByteSet { bits: BitSet([0; 2]) }
    }

    /// Add a byte to this set.
    ///
    /// If the given byte already belongs to this set, then this is a no-op.
    pub(crate) fn add(&mut self, byte: u8) {
        let bucket = byte / 128;
        let bit = byte % 128;
        self.bits.0[usize::from(bucket)] |= 1 << bit;
    }

    /// Return true if and only if the given byte is in this set.
    pub(crate) fn contains(&self, byte: u8) -> bool {
        let bucket = byte / 128;
        let bit = byte % 128;
        self.bits.0[usize::from(bucket)] & (1 << bit) > 0
    }
}

impl core::fmt::Debug for BitSet {
    fn fmt(&self, f: &mut core::fmt::Formatter) -> core::fmt::Result {
        let mut fmtd = f.debug_set();
        for b in 0u8..=255 {
            if (ByteSet { bits: *self }).contains(b) {
                fmtd.entry(&b);
            }
        }
        fmtd.finis
```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/buffer.rs`
```
use alloc::{vec, vec::Vec};

/// The default buffer capacity that we use for the stream buffer.
const DEFAULT_BUFFER_CAPACITY: usize = 64 * (1 << 10); // 64 KB

/// A fairly simple roll buffer for supporting stream searches.
///
/// This buffer acts as a temporary place to store a fixed amount of data when
/// reading from a stream. Its central purpose is to allow "rolling" some
/// suffix of the data to the beginning of the buffer before refilling it with
/// more data from the stream. For example, let's say we are trying to match
/// "foobar" on a stream. When we report the match, we'd like to not only
/// report the correct offsets at which the match occurs, but also the matching
/// bytes themselves. So let's say our stream is a file with the following
/// contents: `test test foobar test test`. Now assume that we happen to read
/// the aforementioned file in two chunks: `test test foo` and `bar test test`.
/// Naively, it would not be possible to report a single contiguous `foobar`
/// match, but this roll buffer allows us to do that. Namely, after the second
/// read, the contents of the buffer should be `st foobar test test`, where the
/// search should ultimately resume immediately after `foo`. (The prefix `st `
/// is included because the roll buffer saves N bytes at the end of the buffer,
/// where N is the maximum possible length of a match.)
///
/// A lot of the logic for dealing with this is unfortunately split out between
/// this roll buffer and the `StreamChunkIter`.
///
/// Note also that this buffer is not actually required to just report matches.
/// Because a `Match` is just some offsets. But it *is* required for supporting
/// things like `try_stream_replace_all` because that needs some mechanism for
/// knowing which bytes in the stream correspond to a match and which don't. So
/// when a match occurs across two `read` calls, *something* needs to retain
/// the bytes from the previous `read` call because you don't know before the
/// second read call whether a match exists or not.
#[derive(Debug)]
pub(crate) struct Buffer {
    /// The raw buffer contents. This has a fixed size and never increases.
    buf: Vec<u8>,
    /// The minimum size of the buffer, which is equivalent to the maximum
    /// possible length of a match. This corresponds to the amount that we
    /// roll
    min: usize,
    /// The end of the contents of this buffer.
    end: usize,
}

impl Buffer {
    /// Create a new buffer for stream searching. The minimum buffer length
    /// given should be the size of the maximum possible match length.
    pub(crate) fn new(min_buffer_len: usize) -> Buffer {
        let min = core::cmp::max(1, min_buffer_len);
        // The minimum buffer amount is also the amount that we roll our
        // buffer in order to support incremental searching. To this end,
        // our actual capacity needs to be at least 1 byte bigger than our
        // minimum amount, otherwise we won't have any overlap. In actuality,
        // we want our buffer to be a bit bigger than that for performance
        // reasons, so we set a lower bound of `8 * min`.
        //
        // TODO: It would be good to find a way to test the streaming
        // implementation with the minimal buffer size. For now, we just
        // uncomment out the next line and comment out the subsequent line.
        // let capacity = 1 + min;
        let capacity = core::cmp::max(min * 8, DEFAULT_BUFFER_CAPACITY);
        Buffer { buf: vec![0; capacity], min, end: 0 }
    }

    /// Return the contents of this buffer.
    #[inline]
    pub(crate) fn buffer(&self) -> &[u8] {
        &self.buf[..self.end]
    }

    /// Return the minimum size of the buffer. The only way a buffer may be
    /// smaller than this is if the stream itself contains less than the
    /// minimum buffer amount.
    #[inline]
    pub(crate) fn min_buffer_len(&self) -> usize {
        self.min
    }

    /// Return all free capacity in this buffer.
    fn free_buffer(&mut self) -> &mut [u8] {
        &mut self.buf[self.end..]
    }

    /// Refill the contents of this buffer by reading as much as possible into
    /// this buffer's free capacity. If no more bytes could be read, then this
    /// returns false. Otherwise, this reads until it has filled the buffer
    /// past the minimum amount.
    pub(crate) fn fill<R: std::io::Read>(
        &mut self,
        mut rdr: R,
    ) -> std::io::Result<bool> {
        let mut readany = false;
        loop {
            let readlen = rdr.read(self.free_buffer())?;
            if readlen == 0 {
                return Ok(readany);
            }
            readany = true;
            self.end += readlen;
            if self.buffer().len() >= self.min {
                return Ok(true);
            }
        }
    }

    /// Roll the contents of the buffer so that the suffix of this buffer is
    /// moved to the front and all other contents are dropped. The size of the
    /// suffix corresponds precisely to the minimum buffer length.
    ///
    /// This should only be called when the entire contents of this buffer have
    /// been searched.
    pub(crate) fn roll(&mut self) {
        let roll_start = self
            .end
            .checked_sub(self.min)
            .expect("buffer capacity should be bigger than minimum amount");
        let roll_end = roll_start + self.min;

        assert!(roll_end <= self.end);
        self.buf.copy_within(roll_start..roll_end, 0);
        self.end = self.min;
    }
}

```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/byte_frequencies.rs`
```
pub const BYTE_FREQUENCIES: [u8; 256] = [
    55,  // '\x00'
    52,  // '\x01'
    51,  // '\x02'
    50,  // '\x03'
    49,  // '\x04'
    48,  // '\x05'
    47,  // '\x06'
    46,  // '\x07'
    45,  // '\x08'
    103, // '\t'
    242, // '\n'
    66,  // '\x0b'
    67,  // '\x0c'
    229, // '\r'
    44,  // '\x0e'
    43,  // '\x0f'
    42,  // '\x10'
    41,  // '\x11'
    40,  // '\x12'
    39,  // '\x13'
    38,  // '\x14'
    37,  // '\x15'
    36,  // '\x16'
    35,  // '\x17'
    34,  // '\x18'
    33,  // '\x19'
    56,  // '\x1a'
    32,  // '\x1b'
    31,  // '\x1c'
    30,  // '\x1d'
    29,  // '\x1e'
    28,  // '\x1f'
    255, // ' '
    148, // '!'
    164, // '"'
    149, // '#'
    136, // '$'
    160, // '%'
    155, // '&'
    173, // "'"
    221, // '('
    222, // ')'
    134, // '*'
    122, // '+'
    232, // ','
    202, // '-'
    215, // '.'
    224, // '/'
    208, // '0'
    220, // '1'
    204, // '2'
    187, // '3'
    183, // '4'
    179, // '5'
    177, // '6'
    168, // '7'
    178, // '8'
    200, // '9'
    226, // ':'
    195, // ';'
    154, // '<'
    184, // '='
    174, // '>'
    126, // '?'
    120, // '@'
    191, // 'A'
    157, // 'B'
    194, // 'C'
    170, // 'D'
    189, // 'E'
    162, // 'F'
    161, // 'G'
    150, // 'H'
    193, // 'I'
    142, // 'J'
    137, // 'K'
    171, // 'L'
    176, // 'M'
    185, // 'N'
    167, // 'O'
    186, // 'P'
    112, // 'Q'
    175, // 'R'
    192, // 'S'
    188, // 'T'
    156, // 'U'
    140, // 'V'
    143, // 'W'
    123, // 'X'
    133, // 'Y'
    128, // 'Z'
    147, // '['
    138, // '\\'
    146, // ']'
    114, // '^'
    223, // '_'
    151, // '`'
    249, // 'a'
    216, // 'b'
    238, // 'c'
    236, // 'd'
    253, // 'e'
    227, // 'f'
    218, // 'g'
    230, // 'h'
    247, // 'i'
    135, // 'j'
    180, // 'k'
    241, // 'l'
    233, // 'm'
    246, // 'n'
    244, // 'o'
    231, // 'p'
    139, // 'q'
    245, // 'r'
    243, // 's'
    251, // 't'
    235, // 'u'
    201, // 'v'
    196, // 'w'
    240, // 'x'
    214, // 'y'
    152, // 'z'
    182, // '{'
    205, // '|'
    181, // '}'
    127, // '~'
    27,  // '\x7f'
    212, // '\x80'
    211, // '\x81'
    210, // '\x82'
    213, // '\x83'
    228, // '\x84'
    197, // '\x85'
    169, // '\x86'
    159, // '\x87'
    131, // '\x88'
    172, // '\x89'
    105, // '\x8a'
    80,  // '\x8b'
    98,  // '\x8c'
    96,  // '\x8d'
    97,  // '\x8e'
    81,  // '\x8f'
    207, // '\x90'
    145, // '\x91'
    116, // '\x92'
    115, // '\x93'
    144, // '\x94'
    130, // '\x95'
    153, // '\x96'
    121, // '\x97'
    107, // '\x98'
    132, // '\x99'
    109, // '\x9a'
    110, // '\x9b'
    124, // '\x9c'
    111, // '\x9d'
    82,  // '\x9e'
    108, // '\x9f'
    118, // '\xa0'
    141, // '¡'
    113, // '¢'
    129, // '£'
    119, // '¤'
    125, // '¥'
    165, // '¦'
    117, // '§'
    92,  // '¨'
    106, // '©'
    83,  // 'ª'
    72,  // '«'
    99,  // '¬'
    93,  // '\xad'
    65,  // '®'
    79,  // '¯'
    166, // '°'
    237, // '±'
    163, // '²'
    199, // '³'
    190, // '´'
    225, // 'µ'
    209, // '¶'
    203, // '·'
    198, // '¸'
    217, // '¹'
    219, // 'º'
    206, // '»'
    234, // '¼'
    248, // '½'
    158, // '¾'
    239, // '¿'
    255, // 'À'
    255, // 'Á'
    255, // 'Â'
    255, // 'Ã'
    255, // 'Ä'
    255, // 'Å'
    255, // 'Æ'
    255, // 'Ç'
    255, // 'È'
    255, // 'É'
    255, // 'Ê'
    255, // 'Ë'
    255, // 'Ì'
    255, // 'Í'
    255, // 'Î'
    255, // 'Ï'
    255, // 'Ð'
    255, // 'Ñ'
    255, // 'Ò'
    255, // 'Ó'
    255, // 'Ô'
    255, // 'Õ'
    255, // 'Ö'
    255, // '×'
    255, // 'Ø'
    255, // 'Ù'
    255, // 'Ú'
    255, // 'Û'
    255, // 'Ü'
    255, // 'Ý'
    255, // 'Þ'
    255, // 'ß'
    255, // 'à'
    255, // 'á'
    255, // 'â'
    255, // 'ã'
    255, // 'ä'
    255, // 'å'
    255, // 'æ'
    255, // 'ç'
    255, // 'è'
    255, // 'é'
    255, // 'ê'
    255, // 'ë'
    255, // 'ì'
    255, // 'í'
    255, // 'î'
    255, // 'ï'
    255, // 'ð'
    255, // 'ñ'
    255, // 'ò'
    255, // 'ó'
    255, // 'ô'
    255, // 'õ'
    255, // 'ö'
    255, // '÷'
    255, // 'ø'
    255, // 'ù'
    255, // 'ú'
    255, // 'û'
    255, // 'ü'
    255, // 'ý'
    255, // 'þ'
    255, // 'ÿ'
];

```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/debug.rs`
```
/// A type that wraps a single byte with a convenient fmt::Debug impl that
/// escapes the byte.
pub(crate) struct DebugByte(pub(crate) u8);

impl core::fmt::Debug for DebugByte {
    fn fmt(&self, f: &mut core::fmt::Formatter) -> core::fmt::Result {
        // Special case ASCII space. It's too hard to read otherwise, so
        // put quotes around it. I sometimes wonder whether just '\x20' would
        // be better...
        if self.0 == b' ' {
            return write!(f, "' '");
        }
        // 10 bytes is enough to cover any output from ascii::escape_default.
        let mut bytes = [0u8; 10];
        let mut len = 0;
        for (i, mut b) in core::ascii::escape_default(self.0).enumerate() {
            // capitalize \xab to \xAB
            if i >= 2 && b'a' <= b && b <= b'f' {
                b -= 32;
            }
            bytes[len] = b;
            len += 1;
        }
        write!(f, "{}", core::str::from_utf8(&bytes[..len]).unwrap())
    }
}

```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/error.rs`
```
use crate::util::{
    primitives::{PatternID, SmallIndex},
    search::MatchKind,
};

/// An error that occurred during the construction of an Aho-Corasick
/// automaton.
///
/// Build errors occur when some kind of limit has been exceeded, either in the
/// number of states, the number of patterns of the length of a pattern. These
/// limits aren't part of the public API, but they should generally be large
/// enough to handle most use cases.
///
/// When the `std` feature is enabled, this implements the `std::error::Error`
/// trait.
#[derive(Clone, Debug)]
pub struct BuildError {
    kind: ErrorKind,
}

/// The kind of error that occurred.
#[derive(Clone, Debug)]
enum ErrorKind {
    /// An error that occurs when allocating a new state would result in an
    /// identifier that exceeds the capacity of a `StateID`.
    StateIDOverflow {
        /// The maximum possible id.
        max: u64,
        /// The maximum ID requested.
        requested_max: u64,
    },
    /// An error that occurs when adding a pattern to an Aho-Corasick
    /// automaton would result in an identifier that exceeds the capacity of a
    /// `PatternID`.
    PatternIDOverflow {
        /// The maximum possible id.
        max: u64,
        /// The maximum ID requested.
        requested_max: u64,
    },
    /// Occurs when a pattern string is given to the Aho-Corasick constructor
    /// that is too long.
    PatternTooLong {
        /// The ID of the pattern that was too long.
        pattern: PatternID,
        /// The length that was too long.
        len: usize,
    },
}

impl BuildError {
    pub(crate) fn state_id_overflow(
        max: u64,
        requested_max: u64,
    ) -> BuildError {
        BuildError { kind: ErrorKind::StateIDOverflow { max, requested_max } }
    }

    pub(crate) fn pattern_id_overflow(
        max: u64,
        requested_max: u64,
    ) -> BuildError {
        BuildError {
            kind: ErrorKind::PatternIDOverflow { max, requested_max },
        }
    }

    pub(crate) fn pattern_too_long(
        pattern: PatternID,
        len: usize,
    ) -> BuildError {
        BuildError { kind: ErrorKind::PatternTooLong { pattern, len } }
    }
}

#[cfg(feature = "std")]
impl std::error::Error for BuildError {}

impl core::fmt::Display for BuildError {
    fn fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        match self.kind {
            ErrorKind::StateIDOverflow { max, requested_max } => {
                write!(
                    f,
                    "state identifier overflow: failed to create state ID \
                     from {}, which exceeds the max of {}",
                    requested_max, max,
                )
            }
            ErrorKind::PatternIDOverflow { max, requested_max } => {
                write!(
                    f,
                    "pattern identifier overflow: failed to create pattern ID \
                     from {}, which exceeds the max of {}",
                    requested_max, max,
                )
            }
            ErrorKind::PatternTooLong { pattern, len } => {
                write!(
                    f,
                    "pattern {} with length {} exceeds \
                     the maximum pattern length of {}",
                    pattern.as_usize(),
                    len,
                    SmallIndex::MAX.as_usize(),
                )
            }
        }
    }
}

/// An error that occurred during an Aho-Corasick search.
///
/// An error that occurs during a search is limited to some kind of
/// misconfiguration that resulted in an illegal call. Stated differently,
/// whether an error occurs is not dependent on the specific bytes in the
/// haystack.
///
/// Examples of misconfiguration:
///
/// * Executing a stream or overlapping search on a searcher that was built was
/// something other than [`MatchKind::Standard`](crate::MatchKind::Standard)
/// semantics.
/// * Requested an anchored or an unanchored search on a searcher that doesn't
/// support unanchored or anchored searches, respectively.
///
/// When the `std` feature is enabled, this implements the `std::error::Error`
/// trait.
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct MatchError(alloc::boxed::Box<MatchErrorKind>);

impl MatchError {
    /// Create a new error value with the given kind.
    ///
    /// This is a more verbose version of the kind-specific constructors, e.g.,
    /// `MatchError::unsupported_stream`.
    pub fn new(kind: MatchErrorKind) -> MatchError {
        MatchError(alloc::boxed::Box::new(kind))
    }

    /// Returns a reference to the underlying error kind.
    pub fn kind(&self) -> &MatchErrorKind {
        &self.0
    }

    /// Create a new "invalid anchored search" error. This occurs when the
    /// caller requests an anchored search but where anchored searches aren't
    /// supported.
    ///
    /// This is the same as calling `MatchError::new` with a
    /// [`MatchErrorKind::InvalidInputAnchored`] kind.
    pub fn invalid_input_anchored() -> MatchError {
        MatchError::new(MatchErrorKind::InvalidInputAnchored)
    }

    /// Create a new "invalid unanchored search" error. This occurs when the
    /// caller requests an unanchored search but where unanchored searches
    /// aren't supported.
    ///
    /// This is the same as calling `MatchError::new` with a
    /// [`MatchErrorKind::InvalidInputUnanchored`] kind.
    pub fn invalid_input_unanchored() -> MatchError {
        MatchError::new(MatchErrorKind::InvalidInputUnanchored)
    }

    /// Create a new "unsupported stream search" error. This occurs when the
    /// caller requests a stream search while using an Aho-Corasick automaton
    /// with a match kind other than [`MatchKind::Standard`].
    ///
    /// The match kind given should be the match kind of the automaton. It
    /// should never be `MatchKind::Standard`.
    pub fn unsupported_stream(got: MatchKind) -> MatchError {
        MatchError::new(MatchErrorKind::UnsupportedStream { got })
    }

    /// Create a new "unsupported overlapping search" error. This occurs when
    /// the caller requests an overlapping search while using an Aho-Corasick
    /// automaton with a match kind other than [`MatchKind::Standard`].
    ///
    /// The match kind given should be the match kind of the automaton. It
    /// should never be `MatchKind::Standard`.
    pub fn unsupported_overlapping(got: MatchKind) -> MatchError {
        MatchError::new(MatchErrorKind::UnsupportedOverlapping { got })
    }

    /// Create a new "unsupported empty pattern" error. This occurs when the
    /// caller requests a search for which matching an automaton that contains
    /// an empty pattern string is not supported.
    pub fn unsupported_empty() -> MatchError {
        MatchError::new(MatchErrorKind::UnsupportedEmpty)
    }
}

/// The underlying kind of a [`MatchError`].
///
/// This is a **non-exhaustive** enum. That means new variants may be added in
/// a semver-compatible release.
#[non_exhaustive]
#[derive(Clone, Debug, Eq, PartialEq)]
pub enum MatchErrorKind {
    /// An error indicating that an anchored search was requested, but from a
    /// searcher that was built without anchored support.
    InvalidInputAnchored,
    /// An error indicating that an unanchored search was requested, but from a
    /// searcher that was built without unanchored support.
    InvalidInputUnanchored,
    /// An error indicating that a stream search was attempted on an
    /// Aho-Corasick automaton with an unsupported `MatchKind`.
    UnsupportedStream {
        /// The match semantics for the automaton that was used.
        got: MatchKind,
    },
    /// An error indicating that an overlapping search was attempted on an
    /// Aho-Corasick automaton with an unsupported `MatchKind`.
    UnsupportedOverlapping {
        /// The match semantics for the automaton that was used.
        got: MatchKind,
    },
    /// An error indicating that the operation requested doesn't support
    /// automatons that contain an empty pattern string.
    UnsupportedEmpty,
}

#[cfg(feature = "std")]
impl std::error::Error for MatchError {}

impl core::fmt::Display for MatchError {
    fn fmt(&self, f: &mut core::fmt::Formatter) -> core::fmt::Result {
        match *self.kind() {
            MatchErrorKind::InvalidInputAnchored => {
                write!(f, "anchored searches are not supported or enabled")
            }
            MatchErrorKind::InvalidInputUnanchored => {
                write!(f, "unanchored searches are not supported or enabled")
            }
            MatchErrorKind::UnsupportedStream { got } => {
                write!(
                    f,
                    "match kind {:?} does not support stream searching",
                    got,
                )
            }
            MatchErrorKind::UnsupportedOverlapping { got } => {
                write!(
                    f,
                    "match kind {:?} does not support overlapping searches",
                    got,
                )
            }
            MatchErrorKind::UnsupportedEmpty => {
                write!(
                    f,
                    "matching with an empty pattern string is not \
                     supported for this operation",
                )
            }
        }
    }
}

```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/int.rs`
```
/*!
This module provides several integer oriented traits for converting between
both fixed size integers and integers whose size varies based on the target
(like `usize`).

The main design principle for this module is to centralize all uses of `as`.
The thinking here is that `as` makes it very easy to perform accidental lossy
conversions, and if we centralize all its uses here under more descriptive
higher level operations, its use and correctness becomes easier to audit.

This was copied mostly wholesale from `regex-automata`.

NOTE: for simplicity, we don't take target pointer width into account here for
`usize` conversions. Since we currently only panic in debug mode, skipping the
check when it can be proven it isn't needed at compile time doesn't really
matter. Now, if we wind up wanting to do as many checks as possible in release
mode, then we would want to skip those when we know the conversions are always
non-lossy.
*/

// We define a little more than what we need, but I'd rather just have
// everything via a consistent and uniform API then have holes.
#![allow(dead_code)]

pub(crate) trait U8 {
    fn as_usize(self) -> usize;
}

impl U8 for u8 {
    fn as_usize(self) -> usize {
        usize::from(self)
    }
}

pub(crate) trait U16 {
    fn as_usize(self) -> usize;
    fn low_u8(self) -> u8;
    fn high_u8(self) -> u8;
}

impl U16 for u16 {
    fn as_usize(self) -> usize {
        usize::from(self)
    }

    fn low_u8(self) -> u8 {
        self as u8
    }

    fn high_u8(self) -> u8 {
        (self >> 8) as u8
    }
}

pub(crate) trait U32 {
    fn as_usize(self) -> usize;
    fn low_u8(self) -> u8;
    fn low_u16(self) -> u16;
    fn high_u16(self) -> u16;
}

impl U32 for u32 {
    #[inline]
    fn as_usize(self) -> usize {
        #[cfg(debug_assertions)]
        {
            usize::try_from(self).expect("u32 overflowed usize")
        }
        #[cfg(not(debug_assertions))]
        {
            self as usize
        }
    }

    fn low_u8(self) -> u8 {
        self as u8
    }

    fn low_u16(self) -> u16 {
        self as u16
    }

    fn high_u16(self) -> u16 {
        (self >> 16) as u16
    }
}

pub(crate) trait U64 {
    fn as_usize(self) -> usize;
    fn low_u8(self) -> u8;
    fn low_u16(self) -> u16;
    fn low_u32(self) -> u32;
    fn high_u32(self) -> u32;
}

impl U64 for u64 {
    fn as_usize(self) -> usize {
        #[cfg(debug_assertions)]
        {
            usize::try_from(self).expect("u64 overflowed usize")
        }
        #[cfg(not(debug_assertions))]
        {
            self as usize
        }
    }

    fn low_u8(self) -> u8 {
        self as u8
    }

    fn low_u16(self) -> u16 {
        self as u16
    }

    fn low_u32(self) -> u32 {
        self as u32
    }

    fn high_u32(self) -> u32 {
        (self >> 32) as u32
    }
}

pub(crate) trait I8 {
    fn as_usize(self) -> usize;
    fn to_bits(self) -> u8;
    fn from_bits(n: u8) -> i8;
}

impl I8 for i8 {
    fn as_usize(self) -> usize {
        #[cfg(debug_assertions)]
        {
            usize::try_from(self).expect("i8 overflowed usize")
        }
        #[cfg(not(debug_assertions))]
        {
            self as usize
        }
    }

    fn to_bits(self) -> u8 {
        self as u8
    }

    fn from_bits(n: u8) -> i8 {
        n as i8
    }
}

pub(crate) trait I32 {
    fn as_usize(self) -> usize;
    fn to_bits(self) -> u32;
    fn from_bits(n: u32) -> i32;
}

impl I32 for i32 {
    fn as_usize(self) -> usize {
        #[cfg(debug_assertions)]
        {
            usize::try_from(self).expect("i32 overflowed usize")
        }
        #[cfg(not(debug_assertions))]
        {
            self as usize
        }
    }

    fn to_bits(self) -> u32 {
        self as u32
    }

    fn from_bits(n: u32) -> i32 {
        n as i32
    }
}

pub(crate) trait I64 {
    fn as_usize(self) -> usize;
    fn to_bits(self) -> u64;
    fn from_bits(n: u64) -> i64;
}

impl I64 for i64 {
    fn as_usize(self) -> usize {
        #[cfg(debug_assertions)]
        {
            usize::try_from(self).expect("i64 overflowed usize")
        }
        #[cfg(not(debug_assertions))]
        {
            self as usize
        }
    }

    fn to_bits(self) -> u64 {
        self as u64
    }

    fn from_bits(n: u64) -> i64 {
        n as i64
    }
}

pub(crate) trait Usize {
    fn as_u8(self) -> u8;
    fn as_u16(self) -> u16;
    fn as_u32(self) -> u32;
    fn as_u64(self) -> u64;
}

impl Usize for usize {
    fn as_u8(self) -> u8 {
        #[cfg(debug_assertions)]
        {
            u8::try_from(self).expect("usize overflowed u8")
        }
        #[cfg(not(debug_assertions))]
        {
            self as u8
        }
    }

    fn as_u16(self) -> u16 {
        #[cfg(debug_assertions)]
        {
            u16::try_from(self).expect("usize overflowed u16")
        }
        #[cfg(not(debug_assertions))]
        {
            self as u16
        }
    }

    fn as_u32(self) -> u32 {
        #[cfg(debug_assertions)]
        {
            u32::try_from(self).expect("usize overflowed u32")
        }
        #[cfg(not(debug_assertions))]
        {
            self as u32
        }
    }

    fn as_u64(self) -> u64 {
        #[cfg(debug_assertions)]
        {
            u64::try_from(self).expect("usize overflowed u64")
        }
        #[cfg(not(debug_assertions))]
        {
            self as u64
        }
    }
}

// Pointers aren't integers, but we convert pointers to integers to perform
// offset arithmetic in some places. (And no, we don't convert the integers
// back to pointers.) So add 'as_usize' conversions here too for completeness.
//
// These 'as' casts are actually okay because they're always non-lossy. But the
// idea here is to just try and remove as much 'as' as possible, particularly
// in this crate where we are being really paranoid about offsets and making
// sure we don't panic on inputs that might be untrusted. This way, the 'as'
// casts become easier to audit if they're all in one place, even when some of
// them are actually okay 100% of the time.

pub(crate) trait Pointer {
    fn as_usize(self) -> usize;
}

impl<T> Pointer for *const T {
    fn as_usize(self) -> usize {
        self as usize
    }
}

```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/mod.rs`
```
pub(crate) mod alphabet;
#[cfg(feature = "std")]
pub(crate) mod buffer;
pub(crate) mod byte_frequencies;
pub(crate) mod debug;
pub(crate) mod error;
pub(crate) mod int;
pub(crate) mod prefilter;
pub(crate) mod primitives;
pub(crate) mod remapper;
pub(crate) mod search;
pub(crate) mod special;

```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/prefilter.rs`
```
use core::{
    cmp,
    fmt::Debug,
    panic::{RefUnwindSafe, UnwindSafe},
    u8,
};

use alloc::{sync::Arc, vec, vec::Vec};

use crate::{
    packed,
    util::{
        alphabet::ByteSet,
        search::{Match, MatchKind, Span},
    },
};

/// A prefilter for accelerating a search.
///
/// This crate uses prefilters in the core search implementations to accelerate
/// common cases. They typically only apply to cases where there are a small
/// number of patterns (less than 100 or so), but when they do, thoughput can
/// be boosted considerably, perhaps by an order of magnitude. When a prefilter
/// is active, it is used whenever a search enters an automaton's start state.
///
/// Currently, prefilters cannot be constructed by
/// callers. A `Prefilter` can only be accessed via the
/// [`Automaton::prefilter`](crate::automaton::Automaton::prefilter)
/// method and used to execute a search. In other words, a prefilter can be
/// used to optimize your own search implementation if necessary, but cannot do
/// much else. If you have a use case for more APIs, please submit an issue.
#[derive(Clone, Debug)]
pub struct Prefilter {
    finder: Arc<dyn PrefilterI>,
    memory_usage: usize,
}

impl Prefilter {
    /// Execute a search in the haystack within the span given. If a match or
    /// a possible match is returned, then it is guaranteed to occur within
    /// the bounds of the span.
    ///
    /// If the span provided is invalid for the given haystack, then behavior
    /// is unspecified.
    #[inline]
    pub fn find_in(&self, haystack: &[u8], span: Span) -> Candidate {
        self.finder.find_in(haystack, span)
    }

    #[inline]
    pub(crate) fn memory_usage(&self) -> usize {
        self.memory_usage
    }
}

/// A candidate is the result of running a prefilter on a haystack at a
/// particular position.
///
/// The result is either no match, a confirmed match or a possible match.
///
/// When no match is returned, the prefilter is guaranteeing that no possible
/// match can be found in the haystack, and the caller may trust this. That is,
/// all correct prefilters must never report false negatives.
///
/// In some cases, a prefilter can confirm a match very quickly, in which case,
/// the caller may use this to stop what it's doing and report the match. In
/// this case, prefilter implementations must never report a false positive.
/// In other cases, the prefilter can only report a potential match, in which
/// case the callers must attempt to confirm the match. In this case, prefilter
/// implementations are permitted to return false positives.
#[derive(Clone, Debug)]
pub enum Candidate {
    /// No match was found. Since false negatives are not possible, this means
    /// the search can quit as it is guaranteed not to find another match.
    None,
    /// A confirmed match was found. Callers do not need to confirm it.
    Match(Match),
    /// The start of a possible match was found. Callers must confirm it before
    /// reporting it as a match.
    PossibleStartOfMatch(usize),
}

impl Candidate {
    /// Convert this candidate into an option. This is useful when callers
    /// do not distinguish between true positives and false positives (i.e.,
    /// the caller must always confirm the match).
    pub fn into_option(self) -> Option<usize> {
        match self {
            Candidate::None => None,
            Candidate::Match(ref m) => Some(m.start()),
            Candidate::PossibleStartOfMatch(start) => Some(start),
        }
    }
}

/// A prefilter describes the behavior of fast literal scanners for quickly
/// skipping past bytes in the haystack that we know cannot possibly
/// participate in a match.
trait PrefilterI:
    Send + Sync + RefUnwindSafe + UnwindSafe + Debug + 'static
{
    /// Returns the next possible match candidate. This may yield false
    /// positives, so callers must confirm a match starting at the position
    /// returned. This, however, must never produce false negatives. That is,
    /// this must, at minimum, return the starting position of the next match
    /// in the given haystack after or at the given position.
    fn find_in(&self, haystack: &[u8], span: Span) -> Candidate;
}

impl<P: PrefilterI + ?Sized> PrefilterI for Arc<P> {
    #[inline(always)]
    fn find_in(&self, haystack: &[u8], span: Span) -> Candidate {
        (**self).find_in(haystack, span)
    }
}

/// A builder for constructing the best possible prefilter. When constructed,
/// this builder will heuristically select the best prefilter it can build,
/// if any, and discard the rest.
#[derive(Debug)]
pub(crate) struct Builder {
    count: usize,
    ascii_case_insensitive: bool,
    start_bytes: StartBytesBuilder,
    rare_bytes: RareBytesBuilder,
    memmem: MemmemBuilder,
    packed: Option<packed::Builder>,
    // If we run across a condition that suggests we shouldn't use a prefilter
    // at all (like an empty pattern), then disable prefilters entirely.
    enabled: bool,
}

impl Builder {
    /// Create a new builder for constructing the best possible prefilter.
    pub(crate) fn new(kind: MatchKind) -> Builder {
        let pbuilder = kind
            .as_packed()
            .map(|kind| packed::Config::new().match_kind(kind).builder());
        Builder {
            count: 0,
            ascii_case_insensitive: false,
            start_bytes: StartBytesBuilder::new(),
            rare_bytes: RareBytesBuilder::new(),
            memmem: MemmemBuilder::default(),
            packed: pbuilder,
            enabled: true,
        }
    }

    /// Enable ASCII case insensitivity. When set, byte strings added to this
    /// builder will be interpreted without respect to ASCII case.
    pub(crate) fn ascii_case_insensitive(mut self, yes: bool) -> Builder {
        self.ascii_case_insensitive = yes;
        self.start_bytes = self.start_bytes.ascii_case_insensitive(yes);
        self.rare_bytes = self.rare_bytes.ascii_case_insensitive(yes);
        self
    }

    /// Return a prefilter suitable for quickly finding potential matches.
    ///
    /// All patterns added to an Aho-Corasick automaton should be added to this
    /// builder before attempting to construct the prefilter.
    pub(crate) fn build(&self) -> Option<Prefilter> {
        if !self.enabled {
            debug!("prefilter not enabled, skipping");
            return None;
        }
        // If we only have one pattern, then deferring to memmem is always
        // the best choice. This is kind of a weird case, because, well, why
        // use Aho-Corasick if you only have one pattern? But maybe you don't
        // know exactly how many patterns you'll get up front, and you need to
        // support the option of multiple patterns. So instead of relying on
        // the caller to branch and use memmem explicitly, we just do it for
        // them.
        if !self.ascii_case_insensitive {
            if let Some(pre) = self.memmem.build() {
                debug!("using memmem prefilter");
                return Some(pre);
            }
        }
        let (packed, patlen, minlen) = if self.ascii_case_insensitive {
            (None, usize::MAX, 0)
        } else {
            let patlen = self.packed.as_ref().map_or(usize::MAX, |p| p.len());
            let minlen = self.packed.as_ref().map_or(0, |p| p.minimum_len());
            let packed =
                self.packed.as_ref().and_then(|b| b.build()).map(|s| {
                    let memory_usage = s.memory_usage();
                    debug!(
                        "built packed prefilter (len: {}, \
                         minimum pattern len: {}, memory usage: {}) \
                         for consideration",
                        patlen, minlen, memory_usage,
                    );
                    Prefilter { finder: Arc::new(Packed(s)), memory_usage }
                });
            (packed, patlen, minlen)
        };
        match (self.start_bytes.build(), self.rare_bytes.build()) {
            // If we could build both start and rare prefilters, then there are
            // a few cases in which we'd want to use the start-byte prefilter
            // over the rare-byte prefilter, since the former has lower
            // overhead.
            (prestart @ Some(_), prerare @ Some(_)) => {
                debug!(
                    "both start (len={}, rank={}) and \
                     rare (len={}, rank={}) byte prefilters \
                     are available",
                    self.start_bytes.count,
                    self.start_bytes.rank_sum,
                    self.rare_bytes.count,
                    self.rare_bytes.rank_sum,
                );
                if patlen <= 16
                    && minlen >= 2
                    && self.start_bytes.count >= 3
                    && self.rare_bytes.count >= 3
                {
                    debug!(
                        "start and rare byte prefilters available, but \
                             they're probably slower than packed so using \
                             packed"
                    );
                    return packed;
                }
                // If the start-byte prefilter can scan for a smaller number
                // of bytes than the rare-byte prefilter, then it's probably
                // faster.
                let has_fewer_bytes =
                    self.start_bytes.count < self.rare_bytes.count;
                // Otherwise, if the combined frequency rank of the detected
                // bytes in the start-byte prefilter is "close" to the combined
                // frequency rank of the rare-byte prefilter, then we pick
                // the start-byte prefilter even if the rare-byte prefilter
                // heuristically searches for rare bytes. This is because the
                // rare-byte prefilter has higher constant costs, so we tend to
                // prefer the start-byte prefilter when we can.
             
```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/primitives.rs`
```
/*!
Lower level primitive types that are useful in a variety of circumstances.

# Overview

This list represents the principle types in this module and briefly describes
when you might want to use them.

* [`PatternID`] - A type that represents the identifier of a regex pattern.
This is probably the most widely used type in this module (which is why it's
also re-exported in the crate root).
* [`StateID`] - A type the represents the identifier of a finite automaton
state. This is used for both NFAs and DFAs, with the notable exception of
the hybrid NFA/DFA. (The hybrid NFA/DFA uses a special purpose "lazy" state
identifier.)
* [`SmallIndex`] - The internal representation of both a `PatternID` and a
`StateID`. Its purpose is to serve as a type that can index memory without
being as big as a `usize` on 64-bit targets. The main idea behind this type
is that there are many things in regex engines that will, in practice, never
overflow a 32-bit integer. (For example, like the number of patterns in a regex
or the number of states in an NFA.) Thus, a `SmallIndex` can be used to index
memory without peppering `as` casts everywhere. Moreover, it forces callers
to handle errors in the case where, somehow, the value would otherwise overflow
either a 32-bit integer or a `usize` (e.g., on 16-bit targets).
*/

// The macro we use to define some types below adds methods that we don't
// use on some of the types. There isn't much, so we just squash the warning.
#![allow(dead_code)]

use alloc::vec::Vec;

use crate::util::int::{Usize, U16, U32, U64};

/// A type that represents a "small" index.
///
/// The main idea of this type is to provide something that can index memory,
/// but uses less memory than `usize` on 64-bit systems. Specifically, its
/// representation is always a `u32` and has `repr(transparent)` enabled. (So
/// it is safe to transmute between a `u32` and a `SmallIndex`.)
///
/// A small index is typically useful in cases where there is no practical way
/// that the index will overflow a 32-bit integer. A good example of this is
/// an NFA state. If you could somehow build an NFA with `2^30` states, its
/// memory usage would be exorbitant and its runtime execution would be so
/// slow as to be completely worthless. Therefore, this crate generally deems
/// it acceptable to return an error if it would otherwise build an NFA that
/// requires a slice longer than what a 32-bit integer can index. In exchange,
/// we can use 32-bit indices instead of 64-bit indices in various places.
///
/// This type ensures this by providing a constructor that will return an error
/// if its argument cannot fit into the type. This makes it much easier to
/// handle these sorts of boundary cases that are otherwise extremely subtle.
///
/// On all targets, this type guarantees that its value will fit in a `u32`,
/// `i32`, `usize` and an `isize`. This means that on 16-bit targets, for
/// example, this type's maximum value will never overflow an `isize`,
/// which means it will never overflow a `i16` even though its internal
/// representation is still a `u32`.
///
/// The purpose for making the type fit into even signed integer types like
/// `isize` is to guarantee that the difference between any two small indices
/// is itself also a small index. This is useful in certain contexts, e.g.,
/// for delta encoding.
///
/// # Other types
///
/// The following types wrap `SmallIndex` to provide a more focused use case:
///
/// * [`PatternID`] is for representing the identifiers of patterns.
/// * [`StateID`] is for representing the identifiers of states in finite
/// automata. It is used for both NFAs and DFAs.
///
/// # Representation
///
/// This type is always represented internally by a `u32` and is marked as
/// `repr(transparent)`. Thus, this type always has the same representation as
/// a `u32`. It is thus safe to transmute between a `u32` and a `SmallIndex`.
///
/// # Indexing
///
/// For convenience, callers may use a `SmallIndex` to index slices.
///
/// # Safety
///
/// While a `SmallIndex` is meant to guarantee that its value fits into `usize`
/// without using as much space as a `usize` on all targets, callers must
/// not rely on this property for safety. Callers may choose to rely on this
/// property for correctness however. For example, creating a `SmallIndex` with
/// an invalid value can be done in entirely safe code. This may in turn result
/// in panics or silent logical errors.
#[derive(
    Clone, Copy, Debug, Default, Eq, Hash, PartialEq, PartialOrd, Ord,
)]
#[repr(transparent)]
pub(crate) struct SmallIndex(u32);

impl SmallIndex {
    /// The maximum index value.
    #[cfg(any(target_pointer_width = "32", target_pointer_width = "64"))]
    pub const MAX: SmallIndex =
        // FIXME: Use as_usize() once const functions in traits are stable.
        SmallIndex::new_unchecked(core::i32::MAX as usize - 1);

    /// The maximum index value.
    #[cfg(target_pointer_width = "16")]
    pub const MAX: SmallIndex =
        SmallIndex::new_unchecked(core::isize::MAX - 1);

    /// The total number of values that can be represented as a small index.
    pub const LIMIT: usize = SmallIndex::MAX.as_usize() + 1;

    /// The zero index value.
    pub const ZERO: SmallIndex = SmallIndex::new_unchecked(0);

    /// The number of bytes that a single small index uses in memory.
    pub const SIZE: usize = core::mem::size_of::<SmallIndex>();

    /// Create a new small index.
    ///
    /// If the given index exceeds [`SmallIndex::MAX`], then this returns
    /// an error.
    #[inline]
    pub fn new(index: usize) -> Result<SmallIndex, SmallIndexError> {
        SmallIndex::try_from(index)
    }

    /// Create a new small index without checking whether the given value
    /// exceeds [`SmallIndex::MAX`].
    ///
    /// Using this routine with an invalid index value will result in
    /// unspecified behavior, but *not* undefined behavior. In particular, an
    /// invalid index value is likely to cause panics or possibly even silent
    /// logical errors.
    ///
    /// Callers must never rely on a `SmallIndex` to be within a certain range
    /// for memory safety.
    #[inline]
    pub const fn new_unchecked(index: usize) -> SmallIndex {
        // FIXME: Use as_u32() once const functions in traits are stable.
        SmallIndex::from_u32_unchecked(index as u32)
    }

    /// Create a new small index from a `u32` without checking whether the
    /// given value exceeds [`SmallIndex::MAX`].
    ///
    /// Using this routine with an invalid index value will result in
    /// unspecified behavior, but *not* undefined behavior. In particular, an
    /// invalid index value is likely to cause panics or possibly even silent
    /// logical errors.
    ///
    /// Callers must never rely on a `SmallIndex` to be within a certain range
    /// for memory safety.
    #[inline]
    pub const fn from_u32_unchecked(index: u32) -> SmallIndex {
        SmallIndex(index)
    }

    /// Like [`SmallIndex::new`], but panics if the given index is not valid.
    #[inline]
    pub fn must(index: usize) -> SmallIndex {
        SmallIndex::new(index).expect("invalid small index")
    }

    /// Return this small index as a `usize`. This is guaranteed to never
    /// overflow `usize`.
    #[inline]
    pub const fn as_usize(&self) -> usize {
        // FIXME: Use as_usize() once const functions in traits are stable.
        self.0 as usize
    }

    /// Return this small index as a `u64`. This is guaranteed to never
    /// overflow.
    #[inline]
    pub const fn as_u64(&self) -> u64 {
        // FIXME: Use u64::from() once const functions in traits are stable.
        self.0 as u64
    }

    /// Return the internal `u32` of this small index. This is guaranteed to
    /// never overflow `u32`.
    #[inline]
    pub const fn as_u32(&self) -> u32 {
        self.0
    }

    /// Return the internal `u32` of this small index represented as an `i32`.
    /// This is guaranteed to never overflow an `i32`.
    #[inline]
    pub const fn as_i32(&self) -> i32 {
        // This is OK because we guarantee that our max value is <= i32::MAX.
        self.0 as i32
    }

    /// Returns one more than this small index as a usize.
    ///
    /// Since a small index has constraints on its maximum value, adding `1` to
    /// it will always fit in a `usize`, `isize`, `u32` and a `i32`.
    #[inline]
    pub fn one_more(&self) -> usize {
        self.as_usize() + 1
    }

    /// Decode this small index from the bytes given using the native endian
    /// byte order for the current target.
    ///
    /// If the decoded integer is not representable as a small index for the
    /// current target, then this returns an error.
    #[inline]
    pub fn from_ne_bytes(
        bytes: [u8; 4],
    ) -> Result<SmallIndex, SmallIndexError> {
        let id = u32::from_ne_bytes(bytes);
        if id > SmallIndex::MAX.as_u32() {
            return Err(SmallIndexError { attempted: u64::from(id) });
        }
        Ok(SmallIndex::new_unchecked(id.as_usize()))
    }

    /// Decode this small index from the bytes given using the native endian
    /// byte order for the current target.
    ///
    /// This is analogous to [`SmallIndex::new_unchecked`] in that is does not
    /// check whether the decoded integer is representable as a small index.
    #[inline]
    pub fn from_ne_bytes_unchecked(bytes: [u8; 4]) -> SmallIndex {
        SmallIndex::new_unchecked(u32::from_ne_bytes(bytes).as_usize())
    }

    /// Return the underlying small index integer as raw bytes in native endian
    /// format.
    #[inline]
    pub fn to_ne_bytes(&self) -> [u8; 4] {
        self.0.to_ne_bytes()
    }
}

impl<T> core::ops::Index<SmallIndex> for [T] {
    type Output = T;

    #[inline]
    fn index(&self, index: SmallIndex) -> &T {
        &self[index.as_usize()]
    }
}

impl<T> core::ops::IndexMut<SmallIndex> for [T] {
    #[inline]
    fn index_mut(&mut self, index: SmallInde
```

### Core Architecture Module: `contrib/crates/aho-corasick-1.1.5/src/util/remapper.rs`
```
use alloc::vec::Vec;

use crate::{nfa::noncontiguous, util::primitives::StateID};

/// Remappable is a tightly coupled abstraction that facilitates remapping
/// state identifiers in DFAs.
///
/// The main idea behind remapping state IDs is that DFAs often need to check
/// if a certain state is a "special" state of some kind (like a match state)
/// during a search. Since this is extremely perf critical code, we want this
/// check to be as fast as possible. Partitioning state IDs into, for example,
/// into "non-match" and "match" states means one can tell if a state is a
/// match state via a simple comparison of the state ID.
///
/// The issue is that during the DFA construction process, it's not
/// particularly easy to partition the states. Instead, the simplest thing is
/// to often just do a pass over all of the states and shuffle them into their
/// desired partitionings. To do that, we need a mechanism for swapping states.
/// Hence, this abstraction.
///
/// Normally, for such little code, I would just duplicate it. But this is a
/// key optimization and the implementation is a bit subtle. So the abstraction
/// is basically a ham-fisted attempt at DRY. The only place we use this is in
/// the dense and one-pass DFAs.
///
/// See also src/dfa/special.rs for a more detailed explanation of how dense
/// DFAs are partitioned.
pub(crate) trait Remappable: core::fmt::Debug {
    /// Return the total number of states.
    fn state_len(&self) -> usize;

    /// Swap the states pointed to by the given IDs. The underlying finite
    /// state machine should be mutated such that all of the transitions in
    /// `id1` are now in the memory region where the transitions for `id2`
    /// were, and all of the transitions in `id2` are now in the memory region
    /// where the transitions for `id1` were.
    ///
    /// Essentially, this "moves" `id1` to `id2` and `id2` to `id1`.
    ///
    /// It is expected that, after calling this, the underlying state machine
    /// will be left in an inconsistent state, since any other transitions
    /// pointing to, e.g., `id1` need to be updated to point to `id2`, since
    /// that's where `id1` moved to.
    ///
    /// In order to "fix" the underlying inconsistent state, a `Remapper`
    /// should be used to guarantee that `remap` is called at the appropriate
    /// time.
    fn swap_states(&mut self, id1: StateID, id2: StateID);

    /// This must remap every single state ID in the underlying value according
    /// to the function given. For example, in a DFA, this should remap every
    /// transition and every starting state ID.
    fn remap(&mut self, map: impl Fn(StateID) -> StateID);
}

/// Remapper is an abstraction the manages the remapping of state IDs in a
/// finite state machine. This is useful when one wants to shuffle states into
/// different positions in the machine.
///
/// One of the key complexities this manages is the ability to correctly move
/// one state multiple times.
///
/// Once shuffling is complete, `remap` must be called, which will rewrite
/// all pertinent transitions to updated state IDs. Neglecting to call `remap`
/// will almost certainly result in a corrupt machine.
#[derive(Debug)]
pub(crate) struct Remapper {
    /// A map from the index of a state to its pre-multiplied identifier.
    ///
    /// When a state is swapped with another, then their corresponding
    /// locations in this map are also swapped. Thus, its new position will
    /// still point to its old pre-multiplied StateID.
    ///
    /// While there is a bit more to it, this then allows us to rewrite the
    /// state IDs in a DFA's transition table in a single pass. This is done
    /// by iterating over every ID in this map, then iterating over each
    /// transition for the state at that ID and re-mapping the transition from
    /// `old_id` to `map[dfa.to_index(old_id)]`. That is, we find the position
    /// in this map where `old_id` *started*, and set it to where it ended up
    /// after all swaps have been completed.
    map: Vec<StateID>,
    /// A way to map indices to state IDs (and back).
    idx: IndexMapper,
}

impl Remapper {
    /// Create a new remapper from the given remappable implementation. The
    /// remapper can then be used to swap states. The remappable value given
    /// here must the same one given to `swap` and `remap`.
    ///
    /// The given stride should be the stride of the transition table expressed
    /// as a power of 2. This stride is used to map between state IDs and state
    /// indices. If state IDs and state indices are equivalent, then provide
    /// a `stride2` of `0`, which acts as an identity.
    pub(crate) fn new(r: &impl Remappable, stride2: usize) -> Remapper {
        let idx = IndexMapper { stride2 };
        let map = (0..r.state_len()).map(|i| idx.to_state_id(i)).collect();
        Remapper { map, idx }
    }

    /// Swap two states. Once this is called, callers must follow through to
    /// call `remap`, or else it's possible for the underlying remappable
    /// value to be in a corrupt state.
    pub(crate) fn swap(
        &mut self,
        r: &mut impl Remappable,
        id1: StateID,
        id2: StateID,
    ) {
        if id1 == id2 {
            return;
        }
        r.swap_states(id1, id2);
        self.map.swap(self.idx.to_index(id1), self.idx.to_index(id2));
    }

    /// Complete the remapping process by rewriting all state IDs in the
    /// remappable value according to the swaps performed.
    pub(crate) fn remap(mut self, r: &mut impl Remappable) {
        // Update the map to account for states that have been swapped
        // multiple times. For example, if (A, C) and (C, G) are swapped, then
        // transitions previously pointing to A should now point to G. But if
        // we don't update our map, they will erroneously be set to C. All we
        // do is follow the swaps in our map until we see our original state
        // ID.
        //
        // The intuition here is to think about how changes are made to the
        // map: only through pairwise swaps. That means that starting at any
        // given state, it is always possible to find the loop back to that
        // state by following the swaps represented in the map (which might be
        // 0 swaps).
        //
        // We are also careful to clone the map before starting in order to
        // freeze it. We use the frozen map to find our loops, since we need to
        // update our map as well. Without freezing it, our updates could break
        // the loops referenced above and produce incorrect results.
        let oldmap = self.map.clone();
        for i in 0..r.state_len() {
            let cur_id = self.idx.to_state_id(i);
            let mut new_id = oldmap[i];
            if cur_id == new_id {
                continue;
            }
            loop {
                let id = oldmap[self.idx.to_index(new_id)];
                if cur_id == id {
                    self.map[i] = new_id;
                    break;
                }
                new_id = id;
            }
        }
        r.remap(|sid| self.map[self.idx.to_index(sid)]);
    }
}

/// A simple type for mapping between state indices and state IDs.
///
/// The reason why this exists is because state IDs are "premultiplied" in a
/// DFA. That is, in order to get to the transitions for a particular state,
/// one need only use the state ID as-is, instead of having to multiply it by
/// transition table's stride.
///
/// The downside of this is that it's inconvenient to map between state IDs
/// using a dense map, e.g., Vec<StateID>. That's because state IDs look like
/// `0`, `stride`, `2*stride`, `3*stride`, etc., instead of `0`, `1`, `2`, `3`,
/// etc.
///
/// Since our state IDs are premultiplied, we can convert back-and-forth
/// between IDs and indices by simply unmultiplying the IDs and multiplying the
/// indices.
///
/// Note that for a sparse NFA, state IDs and indices are equivalent. In this
/// case, we set the stride of the index mapped to be `0`, which acts as an
/// identity.
#[derive(Debug)]
struct IndexMapper {
    /// The power of 2 corresponding to the stride of the corresponding
    /// transition table. 'id >> stride2' de-multiplies an ID while 'index <<
    /// stride2' pre-multiplies an index to an ID.
    stride2: usize,
}

impl IndexMapper {
    /// Convert a state ID to a state index.
    fn to_index(&self, id: StateID) -> usize {
        id.as_usize() >> self.stride2
    }

    /// Convert a state index to a state ID.
    fn to_state_id(&self, index: usize) -> StateID {
        // CORRECTNESS: If the given index is not valid, then it is not
        // required for this to panic or return a valid state ID. We'll "just"
        // wind up with panics or silent logic errors at some other point. But
        // this is OK because if Remappable::state_len is correct and so is
        // 'to_index', then all inputs to 'to_state_id' should be valid indices
        // and thus transform into valid state IDs.
        StateID::new_unchecked(index << self.stride2)
    }
}

impl Remappable for noncontiguous::NFA {
    fn state_len(&self) -> usize {
        noncontiguous::NFA::states(self).len()
    }

    fn swap_states(&mut self, id1: StateID, id2: StateID) {
        noncontiguous::NFA::swap_states(self, id1, id2)
    }

    fn remap(&mut self, map: impl Fn(StateID) -> StateID) {
        noncontiguous::NFA::remap(self, map)
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #63176** (2026-12-21): **[NEW RBO] Bugs related to distinct**
  *Symptoms*: ``` SELECT COUNT(*) FROM (     SELECT DISTINCT t.b + SUM(t.c) AS x     FROM t AS t WHERE EXISTS (SELECT 1 FROM u AS u WHERE u.b = t.b)     GROUP BY t.b ) AS q WHERE q.x = 1; ```

- **Issue #62047** (2026-12-08): **DROP COLUMN leaves statistics referencing removed columns**
  *Symptoms*: `ALTER TABLE ... DROP COLUMN` succeeds but leaves a named statistics definition referencing the removed column. This was reproduced on both row-oriented and standalone column-oriented tables. Row-oriented tables also allow a single `ALTER TABLE` to create statistics on a column that the same statement drops.  ## Reproduction  Named column statistics (`ADD STATISTICS ... WITH (COUNT_MIN_SKETCH)`) must be available on the deployment. Execute each SQL statement as a separate request, using the same database connection.  ### Row-oriented table  ```sql CREATE TABLE stats_drop_row (     id Uint64 NOT NULL,     a Int32,     b Int32,     PRIMARY KEY (id) );  ALTER TABLE stats_drop_row     ADD STATISTICS s ON (a, b) WITH (COUNT_MIN_SKETCH);  ALTER TABLE stats_drop_row DROP COLUMN a; ```  All requests succeed (CLI exit code `0`) without errors or warnings. Inspect the schema:  ```sh ydb scheme describe stats_drop_row --format proto-json-base64 ```  Relevant excerpt, with column types and unrelated fields omitted:  ```json {   "columns": [     {       "name": "id"     },     {       "name": "b"     }   ],   "statistics": [     {       "name": "s",       "columns": [         "a",         "b"       ],       "types": [         "COUNT_MIN_SKETCH"       ]     }   ] } ```  Column `a` no longer exists, but statistics `s` still references it.  ### Column-oriented table  The same issue was reproduced with this table:  ```sql CREATE TABLE stats_drop_column (     id Uint64 NOT NULL,     v Utf8 NOT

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

### Incident Patch 1: `06481edf` (2026-12-26)
**Commit Message**: [BlobStorage] Fix delayed synchronization of a bridge pile after a pool is made ordinary, and follow-ups for vertical syncer slots (#64966)

**File**: `ydb/core/blobstorage/ut_blobstorage/bridge_pool_mode.cpp` (modified, +36/-0)
```diff
@@ -1505,6 +1505,42 @@ Y_UNIT_TEST_SUITE(BridgePoolMode) {
         }
     }
 
+    // the parts of the pile getting back don't need to be synced when their pool is made ordinary, so the pile doesn't wait
+    // for them to be deleted
+    Y_UNIT_TEST(MakeOrdinaryWhilePileIsBeingSynced) {
+        TSyncerTracker tracker;
+        TEnvironmentSetup env(MakeTwoPileSettings());
+        env.CreatePool();
+        env.Sim(TDuration::Seconds(30));
+        const ui32 groupId = GetLogicalPoolGroups(env, 1).front();
+        const ui32 partId = GetPileGroups(env, groupId).at(1);
+        TDataChecker checker(env);
+        checker.Write(groupId);
+        env.Runtime->FilterFunction = [&](ui32 nodeId, std::unique_ptr<IEventHandle>& ev) {
+            return tracker.OnEvent(nodeId, ev);
+        };
+        SwitchBridgePileState(env, 1, NKikimrBridge::TClusterState::DISCONNECTED);
+        WaitForPileState(env, 1, NKikimrBridge::TClusterState::DISCONNECTED);
+        tracker.Hold = true;
+        SwitchBridgePileState(env, 1, NKikimrBridge::TClusterState::NOT_SYNCHRONIZED_1);
+        WaitForPileState(env, 1, NKikimrBridge::TClusterState::NOT_SYNCHRONIZED_2);
+        WaitUntil(env, [&] { return !tracker.Held.empty(); }, "syncer finished");
+        env.Sim(TDuration::Seconds(30)); // the static group is synced by now
+        UNIT_ASSERT_EQUAL(GetPileState(env, 1), NKikimrBridge::TClusterState::NOT_SYNCHRONIZED_2);
+
+        const auto response = ChangeStoragePoolBridgeMode(env, 1, false);
+        UNIT_ASSERT_C(response.GetSuccess(), response.GetErrorDescription());
+        WaitUntil(env, [&] { return GetPileState(env, 1) == NKikimrBridge::TClusterState::SYNCHRONIZED; },
+            "pile synchronized", TDuration::Seconds(1), 15);
+        UNIT_ASSERT_C(HasGroup(env.FetchBaseConfig(), partId), "part deleted before the delay passed");
+
+        checker.Write(groupId);
+        WaitUntil(env, [&] { return HasOnlyPart(env, GetGroupInfo(env, groupId), 0); }, "group with the only part");
+        checker.Write(groupId);
+        checker.CheckAll();
+        env.Runtime->FilterFunction = {};
+    }
+
     // the part dropped by the pool made ordinary stops getting requests for the whole delay before it is deleted, even
     // when the pool has been made bridged and ordinary again in between
     Y_UNIT_TEST(RepeatedModeChanges) {
```

**File**: `ydb/core/blobstorage/ut_blobstorage/bridge_syncer.cpp` (modified, +167/-3)
```diff
@@ -1486,6 +1486,50 @@ Y_UNIT_TEST_SUITE(BridgeSyncerLimit) {
         test.FinishSync(1);
     }
 
+    // The slot kept has no syncer, so the ones running get the whole rate.
+    Y_UNIT_TEST(KeptSlotTakesNoRate) {
+        constexpr ui64 totalRate = 160'000'000;
+        TLimitedSyncersEnv test(2, 1);
+        auto& env = test.Env;
+        auto& tracker = test.Tracker;
+        std::map<ui32, ui64> rates;
+        NBridgeTest::TEventHold commits(env, [&](IEventHandle& ev) {
+            return ev.GetTypeRewrite() == TEvBlobStorage::EvPut &&
+                ev.Get<TEvBlobStorage::TEvPut>()->Id.TabletID() == env.TabletId;
+        });
+        bool committing = false;
+        env.Runtime->FilterFunction = [&](ui32 nodeId, std::unique_ptr<IEventHandle>& ev) {
+            if (ev->GetTypeRewrite() == TEvBlobStorage::EvControllerNodeServiceSetUpdate) {
+                const auto& record = ev->Get<TEvBlobStorage::TEvControllerNodeServiceSetUpdate>()->Record;
+                if (record.HasBridgeSyncNodeRateBytesPerSecond()) {
+                    rates[nodeId] = record.GetBridgeSyncNodeRateBytesPerSecond();
+                }
+            }
+            return (!committing || commits.Filter(nodeId, ev)) && tracker.OnEvent(nodeId, ev);
+        };
+        auto checkRates = [&](size_t numRunning) {
+            UNIT_ASSERT_VALUES_EQUAL(tracker.GetNumRunning(), numRunning);
+            for (const auto& [nodeId, targets] : tracker.NodeSyncers) {
+                if (!targets.empty()) {
+                    UNIT_ASSERT_VALUES_EQUAL_C(rates[nodeId], totalRate / numRunning, "nodeId# " << nodeId);
+                }
+            }
+        };
+        SetBridgeSyncTotalRate(env, totalRate);
+        env.Sim(TDuration::Seconds(5));
+        checkRates(2);
+
+        const ui32 vertical = tracker.Started.front().second;
+        committing = true;
+        UNIT_ASSERT(test.Finish(vertical).empty());
+        UNIT_ASSERT(commits.HasHeld());
+        checkRates(1);
+        commits.Release();
+        env.Sim(TDuration::Seconds(5));
+        UNIT_ASSERT_VALUES_EQUAL(tracker.Started.back().second, vertical);
+        checkRates(2);
+    }
+
     // There is nothing to keep the slot for after the last stage.
     Y_UNIT_TEST(SyncedVerticalGroupGivesSlotUpBeforeCommit) {
         TLimitedSyncersEnv test(1, 1);
@@ -1545,6 +1589,7 @@ Y_UNIT_TEST_SUITE(BridgeSyncerLimit) {
         auto& tracker = test.Tracker;
         const ui32 vertical = tracker.Started.front().second;
         UNIT_ASSERT(test.Finish(vertical) == std::vector<ui32>{vertical});
+        NBridgeTest::WaitUntil(env, [&] { return tracker.FindHeld(vertical); }, "syncer finished", TDuration::Seconds(1));
 
         const auto groups = env.GetGroups();
         const auto it = std::ranges::find_if(groups, [&](ui32 groupId) {
@@ -1555,14 +1600,12 @@ Y_UNIT_TEST_SUITE(BridgeSyncerLimit) {
         request.AddCommand()->MutableDeleteSpecificGroups()->AddGroupIds(*it);
         const auto response = env.Invoke(request);
         UNIT_ASSERT_C(response.GetSuccess(), response.GetErrorDescription());
+        tracker.Release(env, vertical); // the node learns that the group is gone when it reports the syncer
         env.Sim(TDuration::Seconds(5));
 
         UNIT_ASSERT_VALUES_EQUAL(tracker.GetNumRunning(), 1);
         const ui32 next = tracker.Started.back().second;
         UNIT_ASSERT_VALUES_UNEQUAL(next, vertical);
-        std::erase_if(tracker.Held, [&](const auto& held) {
-            return held.second->template Get<NStorage::TEvNodeWardenNotifySyncerFinished>()->TargetGroupId.GetRawId() == vertical;
-        });
         UNIT_ASSERT(test.Finish(next) == std::vector<ui32>{next});
         test.FinishSync(1);
     }
@@ -1653,6 +1696,127 @@ Y_UNIT_TEST_SUITE(BridgeSyncerLimit) {
         test.FinishSync(TLimitedSyncersEnv::NumGroups);
     }
 
+    // The group has been vertical before the limit was turned off, which doesn't matter when the limit is back.
+    Y_UNIT_TEST(LimitTurnedOffAndBackPicksVerticalGroupAnew) {
+        TLimitedSyncersEnv test(TLimitedSyncersEnv::NumGroups, 1); // no group waits, so BSC has no syncers to start
+        auto& env = test.Env;
+        const auto running = test.GetRunning();
+        const ui32 before = *running.begin();
+        const ui32 after = *running.rbegin();
+        UNIT_ASSERT(test.Finish(before) == std::vector<ui32>{before});
+
+        for (ui32 maxSyncers : {0, 1}) {
+            NBridgeTest::SetBridgeSyncMaxSyncers(env, maxSyncers);
+            env.Sim(TDuration::Seconds(5));
+        }
+        UNIT_ASSERT(test.GetRunning() == running);
+        UNIT_ASSERT(test.Finish(after).empty());
+        for (ui32 target : running) {
+            if (target != after) {
+                const auto started = test.Finish(target);
+                UNIT_ASSERT(started.empty() || started == std::vector<ui32>{after});
+            }
+        }
+        UNIT_ASSERT(test.GetRunning() == std::set<ui32>{after});
+        te
```

**File**: `ydb/core/mind/bscontroller/bridge.cpp` (modified, +9/-6)
```diff
@@ -1937,6 +1937,15 @@ void TBlobStorageController::EnqueueSyncer(TSyncerState& syncerState, bool stage
     ScheduleSyncers();
 }
 
+void TBlobStorageController::TrimVerticalSyncTargets() {
+    while (VerticalSyncTargets.size() > GetMaxVerticalSyncTargets()) {
+        const auto it = VerticalSyncTargets.begin();
+        TSyncerState& syncerState = TargetGroupToSyncerState.at(*it);
+        VerticalSyncTargets.erase(it);
+        EnqueueSyncer(syncerState);
+    }
+}
+
 void TBlobStorageController::ScheduleSyncers() {
     // A rejoining pile can have thousands of blocked targets. Coalesce changes that can make them runnable.
     if (!Loaded || SyncersScheduled || (SyncersRequiringAction.Empty() && !BridgeSyncNodeRatesDirty)) {
@@ -1988,12 +1997,6 @@ void TBlobStorageController::ProcessSyncers(THashSet<TNodeId> nodesToUpdate, TSy
         SyncersScheduled = false;
     }
 
-    while (VerticalSyncTargets.size() > GetMaxVerticalSyncTargets()) { // the settings have changed
-        const auto it = VerticalSyncTargets.begin();
-        TSyncerState& syncerState = TargetGroupToSyncerState.at(*it);
-        VerticalSyncTargets.erase(it);
-        EnqueueSyncer(syncerState);
-    }
     size_t numKeptSlots = std::ranges::count_if(VerticalSyncTargets, [&](TGroupId targetGroupId) {
         return TargetGroupToSyncerState.at(targetGroupId).NodeIds.empty();
     });
```

**File**: `ydb/core/mind/bscontroller/cmds_storage_pool.cpp` (modified, +2/-0)
```diff
@@ -554,6 +554,8 @@ namespace NKikimr::NBsController {
             MakeStoragePoolGroupsBridged(id);
         } else {
             MakeStoragePoolGroupsOrdinary(id, cmd.GetRetainPileName());
+            // the pile may have been waiting only for the parts that don't need to be synced anymore
+            Callbacks.push_back([&self = Self] { self.CheckUnsyncedBridgePiles(); });
         }
         Callbacks.push_back([&self = Self] { self.CheckBridgeGroupModes(); });
     }
```

**File**: `ydb/core/mind/bscontroller/config_cmd.cpp` (modified, +1/-0)
```diff
@@ -223,6 +223,7 @@ namespace NKikimr::NBsController {
                             db.Table<T>().Key(true).Update<T::BridgeSyncVerticalSlots>(Self->BridgeSyncVerticalSlots);
                             Self->ScheduleSyncers();
                         }
+                        Self->TrimVerticalSyncTargets();
                         return;
                     }
 
```

**File**: `ydb/core/mind/bscontroller/impl.h` (modified, +1/-0)
```diff
@@ -2811,6 +2811,7 @@ class TBlobStorageController : public NKikimr::NTabletFlatExecutor::TTabletActor
 
     // the target from VerticalSyncTargets stays there only when its next stage has just been committed
     void EnqueueSyncer(TSyncerState& syncerState, bool stageCommitted = false);
+    void TrimVerticalSyncTargets(); // to be called when the settings change
     void ScheduleSyncers();
     void HandleProcessSyncers();
     void ProcessSyncers(THashSet<TNodeId> nodesToUpdate = {}, TSyncerState *only = nullptr);
```

---

### Incident Patch 2: `f34bd8b2` (2026-12-26)
**Commit Message**: Show peak memory in KQP statistics and current usage on the Plan2svg timeline (#65017)

**File**: `ydb/core/kqp/executer_actor/kqp_executer_stats.cpp` (modified, +1/-1)
```diff
@@ -1685,7 +1685,7 @@ void TQueryExecutionStats::ExportAggExecStats(TAggExecStat* metrics) {
     ui64 hopLateEventsCount = 0;
 
     for (const auto& [stageId, stageStat] : StageStats) {
-        memoryUsageBytes += stageStat.MaxMemoryUsage.Sum;
+        memoryUsageBytes += stageStat.MemoryUsage.Sum;
         tasksCount += stageStat.Task2Index.size();
         for (auto b : stageStat.IngressBytes) {
             inputBytes += b;
```

**File**: `ydb/core/kqp/executer_actor/kqp_executer_stats.h` (modified, +3/-0)
```diff
@@ -350,6 +350,9 @@ struct TNodeExecutionStats {
 
     THistoryStats<TGlobalMemoryUsage> GlobalMemoryUsage;
 
+    TNodeExecutionStats() {
+        MemoryUsage.Scale = 1_MB;
+    }
     void Resize(ui32 taskCount);
     void SetHistorySampleCount(ui32 historySampleCount);
     void UpdateStats(const NYql::NDqProto::TDqTaskStats& taskStats, NYql::NDqProto::EComputeState state, ui64 memoryUsage, ui64 maxMemoryUsage);
```

**File**: `ydb/core/kqp/executer_actor/kqp_executer_stats_ut.cpp` (modified, +45/-0)
```diff
@@ -30,6 +30,51 @@ TStageExecutionStats PreparedStage(ui32 taskCount) {
 
 Y_UNIT_TEST_SUITE(KqpExecuterStats) {
 
+    Y_UNIT_TEST(CurrentAndPeakMemoryUsage) {
+        TQueryExecutionStats query(Ydb::Table::QueryStatsCollection::STATS_COLLECTION_PROFILE, nullptr, nullptr, 0);
+        auto& stage = query.StageStats[1];
+        stage = PreparedStage(2);
+        TNodeExecutionStats node;
+        stage.SetHistorySampleCount(32);
+        node.SetHistorySampleCount(32);
+
+        auto report = [&](ui64 taskId, ui64 bytes, ui64 peakBytes) {
+            auto task = TaskStats(taskId);
+            stage.UpdateStats(7, task, NYql::NDqProto::COMPUTE_STATE_EXECUTING, bytes, peakBytes, 0);
+            node.UpdateStats(task, NYql::NDqProto::COMPUTE_STATE_EXECUTING, bytes, peakBytes);
+        };
+        auto check = [&](ui64 bytes, ui64 minMB, ui64 maxMB) {
+            TAggExecStat metrics;
+            query.ExportAggExecStats(&metrics);
+            UNIT_ASSERT_VALUES_EQUAL(metrics.MemoryUsageBytes, bytes);
+            for (auto* memory : {&stage.MemoryUsage, &node.MemoryUsage}) {
+                NYql::NDqProto::TDqStatsAggr stats;
+                memory->ExportAggStats(0, stats);
+                UNIT_ASSERT_VALUES_EQUAL(stats.GetCnt(), 2);
+                UNIT_ASSERT_VALUES_EQUAL(stats.GetMin(), minMB);
+                UNIT_ASSERT_VALUES_EQUAL(stats.GetMax(), maxMB);
+                UNIT_ASSERT_VALUES_EQUAL(stats.GetSum(), bytes / 1_MB);
+                UNIT_ASSERT(!stats.GetHistory().empty());
+                UNIT_ASSERT_VALUES_EQUAL(stats.GetHistory().rbegin()->GetValue(), bytes / 1_MB);
+            }
+        };
+
+        report(1, 2_MB, 2_MB);
+        report(2, 4_MB, 4_MB);
+        check(6_MB, 2, 4);
+        report(1, 8_MB, 8_MB);
+        check(12_MB, 4, 8);
+        report(1, 1_MB + 512_KB, 8_MB);
+        check(5_MB + 512_KB, 1, 4);
+
+        for (auto* peak : {&stage.MaxMemoryUsage, &node.MaxMemoryUsage}) {
+            NYql::NDqProto::TDqStatsAggr stats;
+            peak->ExportAggStats(stats);
+            UNIT_ASSERT_VALUES_EQUAL(stats.GetSum(), 12_MB);
+            UNIT_ASSERT(stats.GetHistory().empty());
+        }
+    }
+
     Y_UNIT_TEST(StageNodeCountedOnFirstReport) {
         auto stage = PreparedStage(3);
         Report(stage, 7, 1, NYql::NDqProto::COMPUTE_STATE_EXECUTING);
```

**File**: `ydb/core/kqp/query_plan/query_plan.cpp` (modified, +1/-3)
```diff
@@ -990,9 +990,7 @@ TString AddExecStatsToTxPlan(const TString& txPlanJson, const NYql::NDqProto::TD
                 if ((*stat)->HasSourceCpuTimeUs()) {
                     FillAggrStat(stats, (*stat)->GetSourceCpuTimeUs(), "SourceCpuTimeUs");
                 }
-                if ((*stat)->HasMemoryUsageMB()) {
-                    FillAggrStat(stats, (*stat)->GetMemoryUsageMB(), "MemoryUsageMB");
-                }
+                FillAggrStat(stats, (*stat)->GetMemoryUsageMB(), "MemoryUsageMB");
                 if ((*stat)->HasMaxMemoryUsage()) {
                     FillAggrStat(stats, (*stat)->GetMaxMemoryUsage(), "MaxMemoryUsage");
                 }
```

**File**: `ydb/core/kqp/ut/query/kqp_stats_ut.cpp` (modified, +10/-1)
```diff
@@ -1498,6 +1498,9 @@ Y_UNIT_TEST(StageNodesFull) {
         if (node.IsMap()) {
             if (auto* stats = node.GetMapSafe().FindPtr("Stats"); stats && stats->IsMap() && stats->Has("Nodes")) {
                 ++stagesWithNodes;
+                UNIT_ASSERT_C(stats->GetValueByPath("MemoryUsageMB.History"), plan);
+                UNIT_ASSERT_C(stats->GetValueByPath("MaxMemoryUsage.Sum"), plan);
+                UNIT_ASSERT_C(!stats->GetValueByPath("MaxMemoryUsage.History"), plan);
                 ui64 tasks = 0;
                 ui64 finished = 0;
                 ui64 lastNodeId = 0;
@@ -1548,7 +1551,13 @@ Y_UNIT_TEST(StatsProfile) {
     NJson::ReadJsonTree(result.GetQueryPlan(), &plan, true);
 
     auto node1 = FindPlanNodeByKv(plan, "Node Type", "ResultSet");
-    UNIT_ASSERT_GE(node1.GetMap().at("Nodes").GetArraySafe().size(), 1);
+    const auto& nodes = node1.GetMap().at("Nodes").GetArraySafe();
+    UNIT_ASSERT_GE(nodes.size(), 1);
+    for (const auto& node : nodes) {
+        UNIT_ASSERT_C(node.GetValueByPath("MemoryUsageMB.History"), plan);
+        UNIT_ASSERT_C(node.GetValueByPath("MaxMemoryUsage.Sum"), plan);
+        UNIT_ASSERT_C(!node.GetValueByPath("MaxMemoryUsage.History"), plan);
+    }
 }
 
 // The per node memory history of a profiled query carries what the query holds on the node (Memory + ExternalMemory
```

**File**: `ydb/library/plan2svg/render.cpp` (modified, +0/-2)
```diff
@@ -798,8 +798,6 @@ void TPlan::PrintMemoryStrip(const std::shared_ptr<TStage>& s, ui32& y0, ui64 px
 
     if (s->MemoryUsage && !s->MemoryUsage->History.Values.empty()) {
         PrintValues(s->Svg, s->MemoryUsage->History, px, y0, pw, INTERNAL_HEIGHT, "Max MEM " + FormatBytes(s->MemoryUsage->History.MaxValue * 1_MB), Config.Palette.Mem.Medium, Config.Palette.Mem.Medium);
-    } else if (s->MaxMemoryUsage && !s->MaxMemoryUsage->History.Values.empty()) {
-        PrintValues(s->Svg, s->MaxMemoryUsage->History, px, y0, pw, INTERNAL_HEIGHT, "Max MEM " + FormatBytes(s->MaxMemoryUsage->History.MaxValue), Config.Palette.Mem.Medium, Config.Palette.Mem.Medium);
     }
 
     if (s->SpillingComputeBytes && !s->SpillingComputeBytes->History.Deriv.empty()) {
```

**File**: `ydb/library/plan2svg/ut/data/cluster_nodes.json` (modified, +1/-1)
```diff
@@ -1 +1 @@
-{"Plan":{"Plans":[{"PlanNodeId":14,"Plans":[{"PlanNodeId":13,"Plans":[{"PlanNodeId":12,"Plans":[{"PlanNodeId":11,"Plans":[{"PlanNodeId":10,"Plans":[{"PlanNodeId":9,"Plans":[{"PlanNodeId":8,"Plans":[{"PlanNodeId":7,"Plans":[{"PlanNodeId":6,"Plans":[{"Tables":["lineitem"],"PlanNodeId":5,"Operators":[{"Inputs":[{"InternalOperatorId":1}],"E-Rows":"60003790.2","Predicate":"l_shipdate > 9204","Pushdown":"True","Name":"Filter","E-Size":"1091184527","E-Cost":"0"},{"Scan":"Parallel","E-Size":"1.091184527e+10","Name":"TableFullScan","Inputs":[],"Path":"/Root/tpch100/lineitem","E-Rows":"600037902","Table":"lineitem","ReadColumns":["l_orderkey (-∞, +∞)","l_linenumber (-∞, +∞)","l_discount","l_extendedprice","l_shipdate"],"SsaProgram":{"Command":[{"Assign":{"Constant":{"Uint16":9204},"Column":{"Id":17}}},{"Assign":{"Function":{"YqlOperationId":15,"KernelIdx":0,"FunctionType":2,"Arguments":[{"Id":12},{"Id":17}]},"Column":{"Id":18}}},{"Assign":{"Constant":{"Uint8":0},"Column":{"Id":19}}},{"Assign":{"Function":{"YqlOperationId":17,"KernelIdx":1,"FunctionType":2,"Arguments":[{"Id":18},{"Id":19}]},"Column":{"Id":20}}},{"Filter":{"Predicate":{"Id":20}}},{"Projection":{"Columns":[{"Id":3},{"Id":4},{"Id":7}]}}]},"E-Cost":"0"}],"Node Type":"Filter-TableFullScan","Stats":{"WaitOutputTimeUs":{"Count":16,"Sum":389803493,"Max":26105415,"Min":23368849,"History":[2265,16063,3995,22690750,4424,24156481,5875,47708893,6658,53428438,7247,69743972,8726,89700839,10001,110444534,11001,110444534,12001,118090227,12544,137389627,13803,167967914,14328,183512546,14820,188801471,15556,200946332,16609,220120215,17002,220907953,19002,257391373,19441,263285374,20002,271288818,20404,279052915,22002,301958509,22377,310492826,24491,340854713,25003,346667193,25395,353822683,26403,370745940,27002,380240160,27318,384827715,28311,388098509,29224,389803164,29998,389803493]},"ComputeNodes":[{"Tasks":[{"FinishTimeMs":1752678667957,"Host":"mr-nvme-testing-004.ydb.yandex.net","IngressBytes":668254808,"WaitOutputTimeUs":24804468,"OutputRows":20641003,"StartTimeMs":1752678640162,"IngressRows":20641003,"ComputeTimeUs":648652,"NodeId":7,"OutputChannels":[{"WaitTimeUs":9455001,"ChannelId":42,"Rows":20641003,"DstStageId":2,"Bytes":495496408}],"WaitInputTimeUs":68997,"TaskId":11,"OutputBytes":495496408}],"PeakMemoryUsageBytes":2557824,"DurationUs":27795000,"CpuTimeUs":705383}],"UseLlvm":"undefined","Table":[{"Path":"/Root/tpch100/lineitem","ReadRows":{"Count":16,"Sum":323494519,"Max":20852491,"Min":19580992},"ReadBytes":{"Count":16,"Sum":10473172664,"Max":675101792,"Min":633936926}}],"OutputRows":{"Count":16,"Sum":323494519,"Max":20852491,"Min":19580992},"IngressBytes":{"Count":16,"Sum":10473172664,"Max":675101792,"Min":633936926},"PhysicalStageId":0,"FinishedTasks":16,"IngressRows":{"Count":16,"Sum":323494519,"Max":20852491,"Min":19580992},"DurationUs":{"Count":16,"Sum":436292000,"Max":27795000,"Min":26481000},"MaxMemoryUsage":{"Count":16,"Sum":48234496,"Max":3145728,"Min":1048576,"History":[0,1048576,1,2097152,3,13631488,9,15728640,27,16777216,1000,16777216,1969,18874368,1980,20971520,2073,20971520,2076,23068672,2098,23068672,2100,25165824,2111,27262976,2167,27262976,2169,29360128,2197,29360128,2202,31457280,2204,33554432,2205,35651584,2226,37748736,2313,39845888,2314,39845888,2317,41943040,2321,44040192,2331,46137344,2404,46137344,2406,48234496,29998,48234496]},"BaseTimeMs":1752678637959,"Output":[{"Pop":{"Rows":{"Count":16,"Sum":323494519,"Max":20852491,"Min":19580992},"LastMessageMs":{"Count":16,"Sum":461473,"Max":29997,"Min":27811},"Chunks":{"Count":16,"Sum":5547,"Max":522,"Min":244},"ResumeMessageMs":{"Count":16,"Sum":438735,"Max":29224,"Min":26402},"FirstMessageMs":{"Count":16,"Sum":35029,"Max":2331,"Min":1969},"ActiveMessageMs":{"Count":16,"Max":29997,"Min":1969},"Bytes":{"Count":16,"Sum":7765627092,"Max":500572998,"Min":470051408},"PauseMessageMs":{"Count":16,"Sum":39598,"Max":2684,"Min":2249},"ActiveTimeUs":{"Count":16,"Sum":426444000,"Max":27743000,"Min":25608000},"WaitTimeUs":{"Count":16,"Sum":140709228,"Max":10692659,"Min":7185683},"WaitPeriods":{"Count":16,"Sum":741,"Max":52,"Min":42},"WaitMessageMs":{"Count":16,"Max":29224,"Min":2249}},"Name":"7","Push":{"Rows":{"Count":16,"Sum":323494519,"Max":20852491,"Min":19580992},"LastMessageMs":{"Count":16,"Sum":437679,"Max":29224,"Min":26427},"Chunks":{"Count":16,"Sum":89292,"Max":5804,"Min":5356},"ResumeMessageMs":{"Count":16,"Sum":437344,"Max":29224,"Min":26403},"FirstMessageMs":{"Count":16,"Sum":35029,"Max":2331,"Min":1969},"ActiveMessageMs":{"Count":16,"Max":29224,"Min":1969},"Bytes":{"Count":16,"Sum":6328447600,"Max":411707699,"Min":376942573},"PauseMessageMs":{"Count":16,"Sum":326,"Max":36,"Min":3},"ActiveTimeUs":{"Count":16,"Sum":402650000,"Max":26970000,"Min":24239000},"WaitTimeUs":{"Count":16,"Sum":97653931,"Max":7966956,"Min":3794738},"WaitPeriods":{"Count":16,"Sum":1046,"Max":110,"Min":58},"WaitMessageMs":{"Count":16,"Max":29224,"Min":3}}}],"CpuTimeUs":{"Count":16,"Sum":10084301,"Max":663
```

**File**: `ydb/library/plan2svg/ut/data/cte_ingress.json` (modified, +1/-1)
```diff
@@ -1 +1 @@
-{"Plan":{"Node Type":"Query","PlanNodeType":"Query","Plans":[{"Node Type":"ResultSet_1_0","PlanNodeId":18,"PlanNodeType":"ResultSet","Plans":[{"CTE Name":"precompute_0_2","Node Type":"ConstantExpr-ConstantExpr","Operators":[{"Inputs":[{"InternalOperatorId":1}],"Iterator":"precompute_0_2","Name":"Iterator"},{"Inputs":[],"Member":"precompute_0_2","Name":"Member"}],"PlanNodeId":17,"Stats":{"BaseTimeMs":1723705166389,"CpuTimeUs":{"Count":1,"History":[5,1073],"Max":1073,"Min":1073,"Sum":1073},"DurationUs":{"Count":1,"Max":3000,"Min":3000,"Sum":3000},"MaxMemoryUsage":{"Count":1,"History":[5,524288],"Max":524288,"Min":524288,"Sum":524288},"Output":[{"Name":"RESULT","Pop":{"Bytes":{"Count":1,"History":[5,12],"Max":12,"Min":12,"Sum":12},"Chunks":{"Count":1,"Max":1,"Min":1,"Sum":1},"FirstMessageMs":{"Count":1,"Max":2,"Min":2,"Sum":2},"LastMessageMs":{"Count":1,"Max":2,"Min":2,"Sum":2},"Rows":{"Count":1,"Max":1,"Min":1,"Sum":1}},"Push":{"Chunks":{"Count":1,"Max":1,"Min":1,"Sum":1},"FirstMessageMs":{"Count":1,"Max":1,"Min":1,"Sum":1},"LastMessageMs":{"Count":1,"Max":1,"Min":1,"Sum":1},"Rows":{"Count":1,"Max":1,"Min":1,"Sum":1}}}],"OutputBytes":{"Count":1,"Max":12,"Min":12,"Sum":12},"OutputRows":{"Count":1,"Max":1,"Min":1,"Sum":1},"PhysicalStageId":0,"ResultBytes":{"Count":1,"Max":12,"Min":12,"Sum":12},"ResultRows":{"Count":1,"Max":1,"Min":1,"Sum":1},"StageDurationUs":3000,"Tasks":1,"UseLlvm":"undefined"}}]},{"Node Type":"ResultSet_1_1","PlanNodeId":16,"PlanNodeType":"ResultSet","Plans":[{"CTE Name":"precompute_0_1","Node Type":"ConstantExpr-ConstantExpr","Operators":[{"Inputs":[{"InternalOperatorId":1}],"Iterator":"precompute_0_1","Name":"Iterator"},{"Inputs":[],"Member":"precompute_0_1","Name":"Member"}],"PlanNodeId":15,"Stats":{"BaseTimeMs":1723705166389,"CpuTimeUs":{"Count":1,"History":[3,521],"Max":521,"Min":521,"Sum":521},"DurationUs":{"Count":1,"Max":1000,"Min":1000,"Sum":1000},"MaxMemoryUsage":{"Count":1,"History":[3,524288],"Max":524288,"Min":524288,"Sum":524288},"Output":[{"Name":"RESULT","Pop":{"Bytes":{"Count":1,"History":[3,5],"Max":5,"Min":5,"Sum":5},"Chunks":{"Count":1,"Max":1,"Min":1,"Sum":1},"FirstMessageMs":{"Count":1,"Max":1,"Min":1,"Sum":1},"LastMessageMs":{"Count":1,"Max":1,"Min":1,"Sum":1},"Rows":{"Count":1,"Max":1,"Min":1,"Sum":1}},"Push":{"Chunks":{"Count":1,"Max":1,"Min":1,"Sum":1},"FirstMessageMs":{"Count":1,"Max":1,"Min":1,"Sum":1},"LastMessageMs":{"Count":1,"Max":1,"Min":1,"Sum":1},"Rows":{"Count":1,"Max":1,"Min":1,"Sum":1}}}],"OutputBytes":{"Count":1,"Max":5,"Min":5,"Sum":5},"OutputRows":{"Count":1,"Max":1,"Min":1,"Sum":1},"PhysicalStageId":1,"ResultBytes":{"Count":1,"Max":5,"Min":5,"Sum":5},"ResultRows":{"Count":1,"Max":1,"Min":1,"Sum":1},"StageDurationUs":1000,"Tasks":1,"UseLlvm":"undefined"}}]},{"Node Type":"ResultSet_1_2","PlanNodeId":14,"PlanNodeType":"ResultSet","Plans":[{"CTE Name":"precompute_0_0","Node Type":"ConstantExpr-ConstantExpr","Operators":[{"Inputs":[{"InternalOperatorId":1}],"Iterator":"precompute_0_0","Name":"Iterator"},{"Inputs":[],"Member":"precompute_0_0","Name":"Member"}],"PlanNodeId":13,"Stats":{"BaseTimeMs":1723705166389,"CpuTimeUs":{"Count":1,"History":[84,469],"Max":469,"Min":469,"Sum":469},"DurationUs":{"Count":1,"Max":82000,"Min":82000,"Sum":82000},"MaxMemoryUsage":{"Count":1,"History":[84,524288],"Max":524288,"Min":524288,"Sum":524288},"Output":[{"Name":"RESULT","Pop":{"Bytes":{"Count":1,"History":[84,4],"Max":4,"Min":4,"Sum":4},"Chunks":{"Count":1,"Max":1,"Min":1,"Sum":1},"FirstMessageMs":{"Count":1,"Max":2,"Min":2,"Sum":2},"LastMessageMs":{"Count":1,"Max":2,"Min":2,"Sum":2},"Rows":{"Count":1,"Max":1,"Min":1,"Sum":1}},"Push":{"Chunks":{"Count":1,"Max":1,"Min":1,"Sum":1},"FirstMessageMs":{"Count":1,"Max":2,"Min":2,"Sum":2},"LastMessageMs":{"Count":1,"Max":2,"Min":2,"Sum":2},"Rows":{"Count":1,"Max":1,"Min":1,"Sum":1}}}],"OutputBytes":{"Count":1,"Max":4,"Min":4,"Sum":4},"OutputRows":{"Count":1,"Max":1,"Min":1,"Sum":1},"PhysicalStageId":2,"ResultBytes":{"Count":1,"Max":4,"Min":4,"Sum":4},"ResultRows":{"Count":1,"Max":1,"Min":1,"Sum":1},"StageDurationUs":82000,"Tasks":1,"UseLlvm":"undefined"}}]},{"Node Type":"Precompute_0_1","Parent Relationship":"InitPlan","PlanNodeId":6,"PlanNodeType":"Materialize","Plans":[{"Node Type":"Aggregate-Limit","Operators":[{"Inputs":[{"InternalOperatorId":1}],"Name":"Aggregate"},{"Inputs":[{"ExternalPlanNodeId":4}],"Limit":"1","Name":"Limit"}],"PlanNodeId":5,"Plans":[{"CTE Name":"Stage_5","Node Type":"UnionAll","PlanNodeId":4,"PlanNodeType":"Connection"}],"Stats":{"BaseTimeMs":1723705164501,"CpuTimeUs":{"Count":1,"History":[6,3486,201,3518,1807,3518,1871,3774,1872,3777],"Max":3777,"Min":3777,"Sum":3777},"DurationUs":{"Count":1,"Max":1000,"Min":1000,"Sum":1000},"Input":[{"Name":"8","Pop":{"Bytes":{"Count":1,"History":[6,0,1807,0,1871,5,1872,5],"Max":5,"Min":5,"Sum":5},"Chunks":{"Count":1,"Max":1,"Min":1,"Sum":1},"FirstMessageMs":{"Count":1,"Max":1871,"Min":1871,"Sum":1871},"LastMessageMs":{"Count":1,"Max":1871,"Min":1871,"S
```

---

### Incident Patch 3: `7be0d228` (2026-12-26)
**Commit Message**: Fix stale and overestimated load in MLP read balancing (#65031)

Co-authored-by: Grok Build <[REDACTED_EMAIL]>

**File**: `ydb/core/persqueue/events/internal/protos/events.proto` (modified, +1/-1)
```diff
@@ -186,7 +186,7 @@ message TEvMLPConsumerStatus {
     optional uint64 MessageCount = 9;
     optional uint64 LockedMessageCount = 10;
     optional uint64 DelayedMessageCount = 11;
-    // Messages that can be returned to readers. Locked and delayed messages are not included.
+    // Messages that can be returned to readers. Locked, delayed and expired messages are not included.
     // With KeepMessageOrder it is the number of available groups, otherwise it includes an estimate
     // for the messages that are not fetched yet.
     optional uint64 ReadyMessageCount = 12;
```

**File**: `ydb/core/persqueue/pqrb/read_balancer__mlp_balancing.cpp` (modified, +11/-5)
```diff
@@ -70,9 +70,13 @@ TStructuredMessage TMLPConsumer::LogPrefix() const {
         {"consumer", ConsumerName});
 }
 
-const TPartitionGraph::Node* TMLPConsumer::PickNextPartition(ui32 maxNumberOfMessages) {
+const TPartitionGraph::Node* TMLPConsumer::PickNextPartition(ui32 maxNumberOfMessages, TInstant now) {
     if (AppData()->FeatureFlags.GetEnableMLPLoadAwareReadBalancing()) {
-        if (const auto partitionId = PartitionSelector.Select(maxNumberOfMessages)) {
+        if (PartitionSelectorOutdated) {
+            PartitionSelector.SetPartitions(PartitionsForBalancing);
+            PartitionSelectorOutdated = false;
+        }
+        if (const auto partitionId = PartitionSelector.Select(maxNumberOfMessages, now)) {
             return GetPartitionGraph().GetPartition(*partitionId);
         }
     }
@@ -115,7 +119,7 @@ TPrepareGetPartitionResponse TMLPConsumer::PrepareGetPartitionResponse(const TSt
         }
     }
 
-    result.Node = PickNextPartition(maxNumberOfMessages);
+    result.Node = PickNextPartition(maxNumberOfMessages, now);
     if (!result.Node) {
         return result;
     }
@@ -205,7 +209,7 @@ bool TMLPConsumer::SetUseForReading(
         }
 
         if (load) {
-            PartitionSelector.UpdateLoad(partitionId, *load);
+            PartitionSelector.UpdateLoad(partitionId, *load, TAppData::TimeProvider->Now());
         }
 
         status.Generation = generation;
@@ -241,7 +245,9 @@ void TMLPConsumer::Rebuild() {
             PartitionsForBalancing.push_back(partitionId);
         }
     }
-    PartitionSelector.SetPartitions(PartitionsForBalancing);
+    // The selector is updated by the next read request: rebuilds are frequent when the tablet starts,
+    // and the selector is not used at all when the feature flag is disabled.
+    PartitionSelectorOutdated = true;
 
     LOG_D("Rebuild partitions for balancing", {"partitionsForBalancing", JoinSeq(",", PartitionsForBalancing)});
 }
```

**File**: `ydb/core/persqueue/pqrb/read_balancer__mlp_balancing.h` (modified, +3/-1)
```diff
@@ -59,14 +59,16 @@ class TMLPConsumer : public TLogPrefix {
 private:
     TDuration GetReceiveAttemptIdPeriod() const;
     TReceiveAttemptPartitionDelete MakeDeleteKey(const TString& receiveAttemptId) const;
-    const TPartitionGraph::Node* PickNextPartition(ui32 maxNumberOfMessages);
+    const TPartitionGraph::Node* PickNextPartition(ui32 maxNumberOfMessages, TInstant now);
 
     const TMLPBalancer& Balancer;
     const TString ConsumerName;
 
     ui32 PartitionIterator = 0;
     std::vector<ui32> PartitionsForBalancing;
     TMLPPartitionSelector PartitionSelector;
+    // PartitionsForBalancing has changed since it was passed to PartitionSelector.
+    bool PartitionSelectorOutdated = false;
 
     // Mapping of SQS FIFO receive-request-attempt-id to the partition it was routed to.
     struct TReceiveAttemptPartition {
```

**File**: `ydb/core/persqueue/pqrb/read_balancer__mlp_partition_selector.cpp` (modified, +20/-3)
```diff
@@ -28,7 +28,7 @@ void TMLPPartitionSelector::SetPartitions(const std::vector<ui32>& partitionIds)
     }
 }
 
-void TMLPPartitionSelector::UpdateLoad(ui32 partitionId, const TMLPReadLoad& load) {
+void TMLPPartitionSelector::UpdateLoad(ui32 partitionId, const TMLPReadLoad& load, TInstant now) {
     auto& partition = Partitions[partitionId];
     Exclude(partitionId, partition);
 
@@ -37,16 +37,29 @@ void TMLPPartitionSelector::UpdateLoad(ui32 partitionId, const TMLPReadLoad& loa
     partition.UncoveredMessages = load.ReadyMessages - covered;
     partition.WaitingRequests = load.WaitingRequests - covered;
     partition.DelayedMessages = load.DelayedMessages;
+    partition.ReportedAt = now;
 
     Include(partitionId, partition);
 }
 
-std::optional<ui32> TMLPPartitionSelector::Select(ui64 maxNumberOfMessages) {
+std::optional<ui32> TMLPPartitionSelector::Select(ui64 maxNumberOfMessages, TInstant now) {
     if (PartitionIds.empty()) {
         return std::nullopt;
     }
 
-    const ui32 partitionId = ShouldSelectCovered() ? std::get<ui32>(*Covered.begin()) : SelectUncovered();
+    ui32 partitionId = SelectCandidate();
+    // Each iteration drops an outdated load, so the loop is finite.
+    while (true) {
+        auto& candidate = Partitions[partitionId];
+        if (candidate.UncoveredMessages == 0 || now - candidate.ReportedAt <= LoadTtl) {
+            break;
+        }
+        Exclude(partitionId, candidate);
+        candidate.UncoveredMessages = 0;
+        candidate.DelayedMessages = 0;
+        Include(partitionId, candidate);
+        partitionId = SelectCandidate();
+    }
 
     auto& partition = Partitions[partitionId];
     Exclude(partitionId, partition);
@@ -83,6 +96,10 @@ void TMLPPartitionSelector::Exclude(ui32 partitionId, const TPartition& partitio
     }
 }
 
+ui32 TMLPPartitionSelector::SelectCandidate() {
+    return ShouldSelectCovered() ? std::get<ui32>(*Covered.begin()) : SelectUncovered();
+}
+
 bool TMLPPartitionSelector::ShouldSelectCovered() {
     if (TotalUncovered == 0) {
         return true;
```

**File**: `ydb/core/persqueue/pqrb/read_balancer__mlp_partition_selector.h` (modified, +9/-2)
```diff
@@ -3,6 +3,7 @@
 #include <library/cpp/containers/absl/btree_set.h>
 #include <library/cpp/containers/absl/flat_hash_map.h>
 
+#include <util/datetime/base.h>
 #include <util/system/types.h>
 
 #include <optional>
@@ -31,23 +32,28 @@ struct TMLPReadLoad {
 //   Among equal ones, the partition with more delayed messages is preferred.
 // * While there are uncovered messages, every IdlePartitionPeriod-th request goes to a partition
 //   that has neither uncovered messages nor waiting requests, so that it is not left without readers.
+// * If a partition has not reported its load for LoadTtl (its tablet is down, for example), its messages
+//   are not taken into account until the next report.
 class TMLPPartitionSelector {
 public:
     static constexpr ui64 IdlePartitionPeriod = 10;
+    // Partitions report their load every second.
+    static constexpr TDuration LoadTtl = TDuration::Seconds(5);
 
     // Replaces the set of partitions to choose from. The known load of the partitions is kept.
     void SetPartitions(const std::vector<ui32>& partitionIds);
     // Replaces the estimate for the partition with the reported load.
-    void UpdateLoad(ui32 partitionId, const TMLPReadLoad& load);
+    void UpdateLoad(ui32 partitionId, const TMLPReadLoad& load, TInstant now);
     // Returns nullopt if there are no partitions to choose from.
-    std::optional<ui32> Select(ui64 maxNumberOfMessages);
+    std::optional<ui32> Select(ui64 maxNumberOfMessages, TInstant now);
 
 private:
     struct TPartition {
         // Ready messages that are not covered by read requests.
         ui64 UncoveredMessages = 0;
         ui64 WaitingRequests = 0;
         ui64 DelayedMessages = 0;
+        TInstant ReportedAt;
         // Number of the last request routed to the partition.
         ui64 LastSelection = 0;
         // Position in PartitionIds. Empty if the partition does not take part in balancing.
@@ -63,6 +69,7 @@ class TMLPPartitionSelector {
     void Include(ui32 partitionId, const TPartition& partition);
     void Exclude(ui32 partitionId, const TPartition& partition);
 
+    ui32 SelectCandidate();
     bool ShouldSelectCovered();
     ui32 SelectUncovered() const;
 
```

**File**: `ydb/core/persqueue/pqrb/ut/mlp_partition_selector_ut.cpp` (modified, +60/-28)
```diff
@@ -8,10 +8,12 @@ namespace NKikimr::NPQ::NBalancing {
 
 namespace {
 
-std::map<ui32, size_t> SelectMany(TMLPPartitionSelector& selector, size_t count, ui64 maxNumberOfMessages = 1) {
+constexpr TInstant Now = TInstant::Seconds(1000);
+
+std::map<ui32, size_t> SelectMany(TMLPPartitionSelector& selector, size_t count, ui64 maxNumberOfMessages = 1, TInstant now = Now) {
     std::map<ui32, size_t> result;
     for (size_t i = 0; i < count; ++i) {
-        const auto partitionId = selector.Select(maxNumberOfMessages);
+        const auto partitionId = selector.Select(maxNumberOfMessages, now);
         UNIT_ASSERT(partitionId.has_value());
         ++result[*partitionId];
     }
@@ -24,10 +26,10 @@ Y_UNIT_TEST_SUITE(TMLPPartitionSelectorTests) {
 
 Y_UNIT_TEST(NoPartitions) {
     TMLPPartitionSelector selector;
-    UNIT_ASSERT(!selector.Select(1).has_value());
+    UNIT_ASSERT(!selector.Select(1, Now).has_value());
 
-    selector.UpdateLoad(0, {.ReadyMessages = 10});
-    UNIT_ASSERT_C(!selector.Select(1).has_value(), "Only the partitions from SetPartitions may be chosen");
+    selector.UpdateLoad(0, {.ReadyMessages = 10}, Now);
+    UNIT_ASSERT_C(!selector.Select(1, Now).has_value(), "Only the partitions from SetPartitions may be chosen");
 }
 
 Y_UNIT_TEST(EvenWithoutMessages) {
@@ -41,8 +43,8 @@ Y_UNIT_TEST(EvenWithoutMessages) {
 Y_UNIT_TEST(ProportionalToReadyMessages) {
     TMLPPartitionSelector selector;
     selector.SetPartitions({0, 1});
-    selector.UpdateLoad(0, {.ReadyMessages = 1000});
-    selector.UpdateLoad(1, {.ReadyMessages = 3000});
+    selector.UpdateLoad(0, {.ReadyMessages = 1000}, Now);
+    selector.UpdateLoad(1, {.ReadyMessages = 3000}, Now);
 
     const auto counts = SelectMany(selector, 400);
     UNIT_ASSERT_DOUBLES_EQUAL(static_cast<double>(counts.at(0)), 100, 10);
@@ -57,7 +59,7 @@ Y_UNIT_TEST(LaggingPartitionsAmongMany) {
     }
     selector.SetPartitions(partitions);
     for (ui32 i = 0; i < 40; ++i) {
-        selector.UpdateLoad(i, i < 10 ? TMLPReadLoad{.ReadyMessages = 1000} : TMLPReadLoad{.WaitingRequests = 90});
+        selector.UpdateLoad(i, i < 10 ? TMLPReadLoad{.ReadyMessages = 1000} : TMLPReadLoad{.WaitingRequests = 90}, Now);
     }
 
     const auto counts = SelectMany(selector, 1000);
@@ -71,7 +73,7 @@ Y_UNIT_TEST(LaggingPartitionsAmongMany) {
 Y_UNIT_TEST(BurstBetweenReportsIsSpread) {
     TMLPPartitionSelector selector;
     selector.SetPartitions({0, 1, 2});
-    selector.UpdateLoad(0, {.ReadyMessages = 5});
+    selector.UpdateLoad(0, {.ReadyMessages = 5}, Now);
 
     // Five requests cover the messages, the rest are spread evenly.
     const std::map<ui32, size_t> expected = {{0, 6}, {1, 1}, {2, 1}};
@@ -81,19 +83,19 @@ Y_UNIT_TEST(BurstBetweenReportsIsSpread) {
 Y_UNIT_TEST(MaxNumberOfMessagesIsAccounted) {
     TMLPPartitionSelector selector;
     selector.SetPartitions({0, 1});
-    selector.UpdateLoad(0, {.ReadyMessages = 20});
+    selector.UpdateLoad(0, {.ReadyMessages = 20}, Now);
 
     // Two requests cover all the messages.
     const std::map<ui32, size_t> covering = {{0, 2}};
     UNIT_ASSERT(SelectMany(selector, 2, 10) == covering);
-    UNIT_ASSERT_VALUES_EQUAL(*selector.Select(10), 1);
+    UNIT_ASSERT_VALUES_EQUAL(*selector.Select(10, Now), 1);
 }
 
 Y_UNIT_TEST(FewestWaitingRequests) {
     TMLPPartitionSelector selector;
     selector.SetPartitions({0, 1});
-    selector.UpdateLoad(0, {.WaitingRequests = 5});
-    selector.UpdateLoad(1, {.WaitingRequests = 2});
+    selector.UpdateLoad(0, {.WaitingRequests = 5}, Now);
+    selector.UpdateLoad(1, {.WaitingRequests = 2}, Now);
 
     const std::map<ui32, size_t> levelled = {{1, 3}};
     UNIT_ASSERT(SelectMany(selector, 3) == levelled);
@@ -104,8 +106,8 @@ Y_UNIT_TEST(FewestWaitingRequests) {
 Y_UNIT_TEST(WaitingRequestsCoverReadyMessages) {
     TMLPPartitionSelector selector;
     selector.SetPartitions({0, 1});
-    selector.UpdateLoad(0, {.ReadyMessages = 10, .WaitingRequests = 10});
-    selector.UpdateLoad(1, {.ReadyMessages = 5});
+    selector.UpdateLoad(0, {.ReadyMessages = 10, .WaitingRequests = 10}, Now);
+    selector.UpdateLoad(1, {.ReadyMessages = 5}, Now);
 
     const std::map<ui32, size_t> expected = {{1, 5}};
     UNIT_ASSERT(SelectMany(selector, 5) == expected);
@@ -116,7 +118,7 @@ Y_UNIT_TEST(ReportReplacesEstimate) {
     selector.SetPartitions({0, 1});
     SelectMany(selector, 10);
 
-    selector.UpdateLoad(0, {.WaitingRequests = 0});
+    selector.UpdateLoad(0, {.WaitingRequests = 0}, Now);
     // Partition 1 still has five requests by the estimate.
     const std::map<ui32, size_t> expected = {{0, 5}};
     UNIT_ASSERT(SelectMany(selector, 5) == expected);
@@ -125,20 +127,20 @@ Y_UNIT_TEST(ReportReplacesEstimate) {
 Y_UNIT_TEST(IdlePartitionIsNotLeftWithoutReaders) {
     TMLPPartitionSelector selector;
     selector.SetPartitions({0, 1});
-    selector.UpdateLoad(0, {.ReadyMessages = 1000000});
+    selector.UpdateLoad(0, {.ReadyMessages = 1000000}, Now)
```

**File**: `ydb/core/persqueue/pqtablet/partition/mlp/mlp_consumer.cpp` (modified, +13/-5)
```diff
@@ -437,6 +437,7 @@ void TConsumerActor::HandleOnInit(TEvKeyValue::TEvResponse::TPtr& ev) {
     }
 
     Storage->FinishInitialization();
+    StorageRecovered = true;
     CommitIfNeeded();
     UpdateLockedGroupsIdInChildPartitions(true);
 
@@ -1336,11 +1337,18 @@ void TConsumerActor::NotifyPQRB(bool force) {
         ev->Record.SetLockedMessageCount(metrics.LockedMessageCount);
         ev->Record.SetDelayedMessageCount(metrics.DelayedMessageCount);
         ev->Record.SetMessageCount(GetMessageCountInQueue(*Storage, PartitionEndOffset));
-        ev->Record.SetReadyMessageCount(Storage->GetReadyMessageCount(PartitionEndOffset));
-        // The requests that have not been processed yet may get messages, so they are not waiting.
-        ev->Record.SetWaitingReadRequestCount(CountIf(ReadRequestsQueue, [](const TReadRequest& request) {
-            return request.WaitForMessagesStartedAt != TInstant::Max();
-        }));
+        if (StorageRecovered) {
+            ev->Record.SetReadyMessageCount(Storage->GetReadyMessageCount(PartitionEndOffset));
+            // The requests that have not been processed yet may get messages, so they are not waiting.
+            ev->Record.SetWaitingReadRequestCount(CountIf(ReadRequestsQueue, [](const TReadRequest& request) {
+                return request.WaitForMessagesStartedAt != TInstant::Max();
+            }));
+        } else {
+            // It is not known yet which messages are committed, and all the requests wait for the recovery.
+            // The field is set explicitly: without it PQRB estimates ready messages by MessageCount.
+            ev->Record.SetReadyMessageCount(0);
+            ev->Record.SetWaitingReadRequestCount(ReadRequestsQueue.size());
+        }
 
         Send(PartitionActorId, std::move(ev));
         LastUseForReading = useForReading;
```

**File**: `ydb/core/persqueue/pqtablet/partition/mlp/mlp_consumer.h` (modified, +2/-0)
```diff
@@ -126,6 +126,8 @@ class TConsumerActor : public TBaseTabletActor<TConsumerActor>
     TActorId DLQMoverActorId;
 
     std::unique_ptr<TStorage> Storage;
+    // The snapshot and WAL have been applied to Storage.
+    bool StorageRecovered = false;
 
     struct TReadRequest {
         TEvPQ::TEvMLPReadRequest::TPtr Ev;
```

#### Recent Merged Pull Requests:
- **PR #65077** (2026-12-27): Update muted_ya (release-asan) in main (@ydbot)
- **PR #65073** (2026-12-27): Update muted_ya (relwithdebinfo) in main (@ydbot)
- **PR #65071** (2026-12-27): Update muted_ya (relwithdebinfo) in main (@ydbot)
- **PR #65070** (2026-12-27): Update muted_ya (relwithdebinfo) in stable-26-4-1 (@ydbot)
- **PR #65069** (2026-12-27): Update muted_ya (relwithdebinfo) in stable-26-3-1 (@ydbot)
- **PR #65067** (2026-12-27): Sync branches 261227-0047: main to prestable-27-1-1 (@ydbot)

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

## X. [BlobStorage] Fix delayed synchronization of a bridge pile after a pool is made 

**RULE**:
When implementing operations in `ydb/core/blobstorage/ut_blobstorage/bridge_pool_mode.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ydb-platform/ydb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `06481edf`: [BlobStorage] Fix delayed synchronization of a bridge pile after a pool is made ordinary, and follow-ups for vertical syncer slots. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `ydb/core/blobstorage/ut_blobstorage/bridge_pool_mode.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    // the parts of the pile getting back don't need to be synced when their pool is made ordinary, so the pile doesn't wait
    // for them to be deleted
    Y_UNIT_TEST(MakeOrdinaryWhilePileIsBeingSynced) {
        TSyncerTracker tracker;
        TEnvironmentSetup env(MakeTwoPileSettings());
        env.CreatePool();
        env.Sim(TDuration::Seconds(30));
        const ui32 groupId = GetLogicalPoolGroups(env, 1).front();
        const ui32 partId = GetPileGroups(env, groupId).at(1);
        TDataChecker checker(env);
        checker.Write(groupId);
        env.Runtime->FilterFunction = [&](ui32 nodeId, std::unique_ptr<IEventHandle>& ev) {
            return tracker.OnEvent(nodeId, ev);
        };
        SwitchBridgePileState(env, 1, NKikimrBridge::TClusterState::DISCONNECTED);
        WaitForPileState(env, 1, NKikimrBridge::TClusterState::DISCONNECTED);
        tracker.Hold = true;
        SwitchBridgePileState(env, 1, NKikimrBridge::TClusterState::NOT_SYNCHRONIZED_1);
        WaitForPileState(env, 1, NKikimrBridge::TClusterState::NOT_SYNCHRONIZED_2);
        WaitUntil(env, [&] { return !tracker.Held.empty(); }, "syncer finished");
        env.Sim(TDuration::Seconds(30)); // t
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `06481edf` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
