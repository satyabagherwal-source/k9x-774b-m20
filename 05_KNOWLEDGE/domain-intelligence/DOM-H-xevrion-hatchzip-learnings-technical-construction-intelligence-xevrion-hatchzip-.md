# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T15:02:05.094Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T15:02:05.094Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `941b03a7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T15:01:52.379Z  
> **Learning ID**: `learn-github-xevrion-hatchzip`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): xevrion/hatchzip

> **Canonical Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-07T15:01:52.179Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 3484 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/src/archive/fixtures/7z/generate.py`
```
"""Regenerate the 7z fixtures with Python 3 and 7-Zip (`7zz`, or set SEVENZIP)."""

import os
from pathlib import Path
import shutil
import subprocess
import tempfile

HERE = Path(__file__).resolve().parent
SEVENZIP = os.environ.get("SEVENZIP", "7zz")


def noise(length, seed):
    x = seed
    out = bytearray()
    for _ in range(length):
        x = (x * 1103515245 + 12345) & 0x7FFFFFFF
        out.append((x >> 16) & 0xFF)
    return bytes(out)


def text(length, seed):
    words = [noise(2 + i % 5, 1000 + i).hex() for i in range(32)]
    x = seed
    out = bytearray()
    line = 0
    while len(out) < length:
        picked = []
        for _ in range(3):
            x = (x * 1103515245 + 12345) & 0x7FFFFFFF
            picked.append(words[(x >> 16) % len(words)])
        out += f"{line:06} {' '.join(picked)} loads the level and its textures\n".encode()
        line += 1
    return bytes(out[:length])


# The larger tree: enough output for 7-Zip's own block size at -mx=1, 1 MiB.
LARGE = {
    "game/data/a.txt": text(600_000, 1),
    "game/data/b.txt": text(900_000, 2),
    "game/data/noise.bin": noise(40_000, 3),
    "game/data/c.txt": text(700_000, 4),
    "game/readme.txt": b"7z restart point fixture\n",
}

# The smaller tree. 7-Zip sorts a solid block by extension, so the random
# file comes last, from 450,000 on: it lies across the 524,288 mark, and the
# 128 KiB block that starts there cannot be compressed.
SMALL = {
    "game/a.txt": text(200_000, 5),
    "game/noise.bin": noise(90_000, 6),
    "game/b.txt": text(250_000, 7),
    "game/readme.txt": b"7z restart point fixture\n",
}

# Text alone, for the archive written on one thread.
PLAIN = {
    "game/a.txt": text(200_000, 5),
    "game/b.txt": text(250_000, 7),
    "game/readme.txt": b"7z restart point fixture\n",
}

# Six files for one solid block, in the order 7-Zip packs them: random
# files, which a compressor can only store, between text files. Their output
# lies at 0, 3,000, 15,000, 25,000, 39,000 and 41,000 of the block.
SOLID = {
    "game/a.bin": noise(3_000, 11),
    "game/b.bin": noise(12_000, 12),
    "game/c.txt": text(10_000, 13),
    "game/d.txt": text(14_000, 14),
    "game/e.bin": noise(2_000, 15),
    "game/f.txt": text(8_000, 16),
}

# One text file, for a block of one file.
ALONE = {
    "game/a.txt": text(30_000, 17),
}

# What the method fixtures hold, a few KiB.
TINY = {
    "game/text.txt": text(20_000, 8),
    "game/tool.exe": b"MZ" + bytes(range(256)) * 20,
}


def make(name, files, *switches):
    target = HERE / name
    target.unlink(missing_ok=True)
    with tempfile.TemporaryDirectory() as tmp:
        for path, data in files.items():
            file = Path(tmp) / path
            file.parent.mkdir(parents=True, exist_ok=True)
            file.write_bytes(data)
            # A fixed time, so a rebuilt fixture has the same header.
            os.utime(file, (1_700_000_000, 1_700_000_000))
        for folder in sorted(Path(tmp).rglob("*")):
            if folder.is_dir():
                os.utime(folder, (1_700_000_000, 1_700_000_000))
        subprocess.run(
            [SEVENZIP, "a", "-bso0", "-bsp0", str(target), "game", *switches],
            cwd=tmp,
            check=True,
        )


if shutil.which(SEVENZIP) is None:
    raise SystemExit(f"{SEVENZIP} is not on PATH")

make("resets.7z", LARGE, "-mx=1", "-mmt=4")
make("dense.7z", SMALL, "-m0=lzma2:d=64k:c=128k", "-mmt=4")
make("one-piece.7z", PLAIN, "-m0=lzma2:d=64k", "-mmt=1")
make("lzma.7z", TINY, "-m0=lzma")
make("ppmd.7z", TINY, "-m0=ppmd")
make("filter.7z", TINY, "-m0=bcj", "-m1=lzma2")
make("bcj2.7z", TINY, "-m0=bcj2", "-m1=lzma2", "-m2=lzma", "-m3=lzma", "-mb0:1", "-mb0s1:2", "-mb0s2:3")
make("encrypted.7z", TINY, "-mx=1", "-pfixture")
# 4 KiB LZMA2 blocks, so the random files lie in chunks of their own. Without
# `-ms=100f1g`, 7-Zip gives every stored file a block to itself.
make("solid-lzma2.7z", SOLID, "-m0=lzma2:d=4k:c=4k", "-mmt=2", "-ms=on")
make("solid-copy.7z", SOLID, "-m0=copy", "-ms=100f1g")
make("solid-deflate.7z", SOLID, "-m0=deflate", "-ms=on")
make("one-file.7z", ALONE, "-m0=lzma2:d=64k", "-mmt=1")

```

### Core Architecture Module: `crates/core/src/archive/fixtures/zst/generate.py`
```
#!/usr/bin/env python3
"""Rebuilds the zstd fixtures with the real zstd 1.5.7 and pzstd 1.5.7.

Run from this folder with both CLIs on PATH. The payloads are deterministic,
so the properties in README.md stay true; byte-identical output is not
promised across zstd builds.
"""

import io
import random
import struct
import subprocess
import tarfile

SMALL = 128 * 1024
BIG = 4 * 1024 * 1024


def noise(length: int, seed: int) -> bytes:
    rnd = random.Random(seed)
    return bytes(rnd.getrandbits(8) for _ in range(length))


def text(length: int) -> bytes:
    words = (
        "hatch every byte of the archive back into files while the disk stays nearly "
        "full and a crash at any moment loses nothing 42 1337 zran"
    ).split()
    out = []
    n = 0
    x = 0x2545F4914F6CDD1D
    while n < length:
        x ^= (x << 13) & 0xFFFFFFFFFFFFFFFF
        x ^= x >> 7
        x ^= (x << 17) & 0xFFFFFFFFFFFFFFFF
        w = words[x % len(words)]
        out.append(w.encode())
        out.append(b"\n" if x & 0x700 == 0 else b" ")
        n += len(w) + 1
    return b"".join(out)[:length]


def tar(name: str, files: dict[str, bytes], empty_dir: bool) -> None:
    with tarfile.open(name, "w", format=tarfile.GNU_FORMAT) as t:
        for path, data in files.items():
            ti = tarfile.TarInfo(path)
            ti.size = len(data)
            ti.mode = 0o644
            ti.mtime = 1700000000
            ti.uid = ti.gid = 0
            ti.uname = ti.gname = ""
            t.addfile(ti, io.BytesIO(data))
        if empty_dir:
            ti = tarfile.TarInfo("game/empty")
            ti.type = tarfile.DIRTYPE
            ti.mode = 0o755
            ti.mtime = 1700000000
            ti.uid = ti.gid = 0
            ti.uname = ti.gname = ""
            t.addfile(ti)


def zstd(args: list[str]) -> None:
    subprocess.run(["zstd", "-q", *args], check=True)


def read(name: str) -> bytes:
    with open(name, "rb") as f:
        return f.read()


def write(name: str, data: bytes) -> None:
    with open(name, "wb") as f:
        f.write(data)


def main() -> None:
    small = {
        "game/README.txt": b"HatchZip zstd fixture\n" * 20,
        "game/data/random.bin": noise(SMALL, 1234),
        "game/data/text.txt": text(SMALL),
    }
    big = {
        "game/README.txt": b"zstd fixture\n" * 100,
        # Compressible, so the fixture stays small; the file sizes still make
        # pzstd write more than one frame.
        "game/random.bin": (b"compressible pzstd frame\n" * (BIG // 24 + 1))[:BIG],
        "game/text.txt": text(BIG),
    }
    tar("payload.tar", small, True)
    tar("big.tar", big, False)

    zstd(["-3", "-f", "-o", "zst-one.tar.zst", "payload.tar"])
    zstd(["-3", "--no-check", "-f", "-o", "zst-nocheck-one.tar.zst", "payload.tar"])

    # Streaming input keeps zstd from shrinking the window to the content
    # size, so these two declare a window the format must refuse.
    for log, out in [(27, "zst-long27.tar.zst"), (31, "zst-long31.tar.zst")]:
        with open("payload.tar", "rb") as src:
            with open(out, "wb") as dst:
                subprocess.run(
                    ["zstd", "-q", "-3", f"--zstd=wlog={log}", "-c"],
                    stdin=src,
                    stdout=dst,
                    check=True,
                )

    # Two frames, the split inside a file's data.
    tar_bytes = read("payload.tar")
    half = len(tar_bytes) // 2 - (len(tar_bytes) // 2) % 512
    write("half1", tar_bytes[:half])
    write("half2", tar_bytes[half:])
    zstd(["-3", "-f", "-o", "half1.zst", "half1"])
    zstd(["-3", "-f", "-o", "half2.zst", "half2"])
    write("zst-two.tar.zst", read("half1.zst") + read("half2.zst"))

    zstd(["-3", "--no-check", "-f", "-o", "half1n.zst", "half1"])
    zstd(["-3", "--no-check", "-f", "-o", "half2n.zst", "half2"])
    write(
        "zst-nocheck-two.tar.zst", read("half1n.zst") + read("half2n.zst")
    )

    # pzstd's 12-byte skippable frame: magic, size 4, "pzst".
    skip = struct.pack("<II", 0x184D2A50, 4) + b"pzst"
    write("zst-skip.tar.zst", read("half1.zst") + skip + read("half2.zst"))

    # A trailing skippable frame shaped like the seekable format's table.
    table = struct.pack("<I", 2) + struct.pack("<II", 0, 0) * 2
    write(
        "zst-seekable.tar.zst",
        read("zst-two.tar.zst") + struct.pack("<II", 0x184D2A5E, len(table)) + table,
    )

    # A trained dictionary, which the format refuses.
    subprocess.run(["mkdir", "-p", "train"], check=True)
    subprocess.run(
        f"split -b 4096 -d -a 3 payload.tar train/s", shell=True, check=True
    )
    zstd(["--train", *sorted(__import__("glob").glob("train/s*")), "-o", "dict"])
    zstd(["-3", "-D", "dict", "-f", "-o", "zst-dict.tar.zst", "payload.tar"])

    good = read("zst-one.tar.zst")
    bad = bytearray(good)
    bad[len(bad) // 2] ^= 0xFF
    write("zst-bad-check.tar.zst", bad)
    write("zst-truncated.tar.zst", good[:-8])
    bad_magic = bytearray(good)
    bad_magic[0] ^= 0xFF
    write("zst-bad-magic.tar.zst", bad_magic)

    write("notar.txt", b"this is not a tar archive, just one file\n")
    zstd(["-3", "-f", "-o", "zst-notar.tar.zst", "notar.txt"])

    # Several real frames with a skippable frame before every one, as pzstd
    # writes them; the second frame holds only the tar's end blocks.
    subprocess.run(
        ["pzstd", "-q", "-p", "4", "-f", "-o", "zst-pzstd.tar.zst", "big.tar"],
        check=True,
    )

    for name in ["payload.tar", "big.tar", "half1", "half2", "notar.txt"]:
        __import__("os").remove(name)
    for name in ["half1.zst", "half2.zst", "half1n.zst", "half2n.zst"]:
        __import__("os").remove(name)
    subprocess.run(["rm", "-rf", "train", "dict"], check=True)


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `crates/core/src/archive/lzma2.rs`
```
//! LZMA2 chunk headers, followed without decoding anything.
//!
//! An LZMA2 stream is a list of chunks and a zero byte. Every chunk's header
//! gives its packed and unpacked length, so the list can be followed without
//! decoding. A chunk that resets the dictionary borrows nothing from the
//! output before it: a fresh decoder started there gives the bytes one that
//! came from the stream's start would give. Those chunks are the only places
//! inside a 7z solid block where decoding can restart with nothing saved,
//! and [`map`] finds them. It only reads.
//!
//! The headers lie a chunk apart, 64 KiB of packed data at most, so reaching
//! them all means reading about as much as the stream holds, whichever way
//! it is read. [`map`] reads the stream once, front to back, and a
//! [`Budget`] can end the walk early; the [`Map`] then says how far it got.
//!
//! The bytes come from an archive nobody vouches for. Sizes are added with
//! checks, the [`Budget`] caps how many headers are followed, and the points
//! kept in memory are capped as well.

use std::fmt;
use std::io::{self, Read, Seek, SeekFrom};

/// The most chunk headers one [`Budget`] covers. A chunk holds at most 2 MiB
/// of output and 64 KiB packed, so this covers at most 256 GiB of packed
/// data; 7-Zip 26.05 wrote a chunk per 48 KB of data that does not compress,
/// about 200 GB in all. A stream of the smallest chunks the format allows
/// reaches it in 16 MiB, which is what it is for.
pub const MAX_CHUNKS: u64 = 1 << 22;

/// The most restart points kept for one stream: 16 MiB of them. Left to
/// choose the spacing, 7-Zip 26.05 put them 1 MiB of output apart at its
/// lowest level and 128 MiB apart at its default.
pub const MAX_POINTS: usize = 1 << 20;

/// How much work a walk may do: how many more chunk headers may be read,
/// and a question asked before every read of the archive that ends the walk
/// when the answer is yes. One budget is shared by every stream of an
/// archive, so many blocks cannot multiply the work.
pub struct Budget<'a> {
    chunks: u64,
    stop: &'a dyn Fn() -> bool,
}

impl Default for Budget<'_> {
    fn default() -> Self {
        Self::of(MAX_CHUNKS)
    }
}

impl<'a> Budget<'a> {
    pub fn of(chunks: u64) -> Self {
        Self {
            chunks,
            stop: &|| false,
        }
    }

    /// Ends the walk once `stop` answers yes: a time limit, or a caller that
    /// no longer wants the answer. It is asked before each read, of
    /// [`WINDOW`] bytes at most, and a read under way is not interrupted.
    pub fn until(self, stop: &'a dyn Fn() -> bool) -> Self {
        Self { stop, ..self }
    }

    fn take(&mut self) -> bool {
        match self.chunks.checked_sub(1) {
            Some(left) => {
                self.chunks = left;
                true
            }
            None => false,
        }
    }
}

/// A chunk that resets the dictionary, other than the one a stream starts
/// with. Both offsets count from the stream's start.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Point {
    /// Where the chunk's control byte lies in the packed stream.
    pub packed: u64,
    /// Where its output begins in the stream's output.
    pub output: u64,
}

#[derive(Debug, PartialEq, Eq)]
pub struct Map {
    /// In stream order. Empty when the only dictionary reset is the one at
    /// the start, which every stream has.
    pub points: Vec<Point>,
    pub chunks: u64,
    pub packed_len: u64,
    pub output_len: u64,
    /// The output of the chunks that were followed, counted from the
    /// stream's start: `output_len` for a complete map.
    pub output_seen: u64,
    /// Whether the walk reached the stream's end. If the [`Budget`] ended
    /// it before that, `points` and `chunks` cover `output_seen` bytes of
    /// output and nothing is known about the rest, not even that it is a
    /// valid stream.
    pub complete: bool,
}

impl Map {
    /// The longest stretch of output that must be decoded in one go: between
    /// two neighbouring points, before the earliest one, or after the last
    /// one. For a map that is not complete this covers only what was seen,
    /// so the stream's longest stretch is this or longer.
    pub fn widest(&self) -> u64 {
        let mut from = 0;
        let mut widest = 0;
        for end in self
            .points
            .iter()
            .map(|p| p.output)
            .chain([self.output_seen])
        {
            widest = widest.max(end.saturating_sub(from));
            from = end;
        }
        widest
    }
}

#[derive(Debug)]
pub enum Error {
    /// The archive could not be read.
    Read(io::Error),
    /// The bytes are not an LZMA2 stream of the length and output given.
    Invalid(&'static str),
    /// More chunks or restart points than are followed.
    TooLong,
}

impl fmt::Display for Error {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Error::Read(e) => write!(f, "reading the LZMA2 chunk headers: {e}"),
            Error::Invalid(what) => write!(f, "the LZMA2 data is not valid: {what}"),
            Error::TooLong => f.write_str("the LZMA2 data has more chunks than are followed"),
        }
    }
}

impl std::error::Error for Error {}

/// The dictionary size a 7z LZMA2 coder's property byte names, as the xz
/// format defines it: one bit of mantissa, five of exponent.
pub fn dict_size(props: u8) -> Option<u32> {
    match u32::from(props) {
        40 => Some(u32::MAX),
        bits @ 0..40 => Some((2 | (bits & 1)) << (bits / 2 + 11)),
        _ => None,
    }
}

/// Whether a chunk's LZMA properties byte (`lc`, `lp`, `pb`) is one an LZMA2
/// decoder accepts: `lc + lp` may not exceed 4.
fn props_valid(props: u8) -> bool {
    if props > (4 * 5 + 4) * 9 + 8 {
        return false;
    }
    let rest = props % (9 * 5);
    rest / 9 + rest % 9 <= 4
}

/// The longest chunk header: control, two sizes, properties.
const HEADER: usize = 6;

/// How much is read at once. The stream is read whole, in order, in pieces
/// of this size, and the headers are picked out of them. Reading only the
/// headers, with a seek to each, was measured to take about 10 times as long
/// on a block that is not in the page cache (docs/formats.md): every header
/// is then a read of its own from the disk, a chunk after the last. It is
/// also the most that is read between two questions to the [`Budget`].
pub const WINDOW: usize = 256 * 1024;

/// The stream's bytes around the last header read. It only moves forward.
struct Window {
    buf: Vec<u8>,
    /// Offset in the stream of `buf[0]`.
    at: u64,
    have: usize,
}

impl Window {
    /// Reads on until the `want` bytes at `pos` are held, and says whether
    /// they are: `false` when the budget ended the walk before a read. The
    /// caller has checked that the bytes lie inside the stream, which is
    /// `len` bytes from `start` in `reader`, and never asks for a `pos`
    /// before one it asked for earlier.
    fn reach<R: Read + Seek>(
        &mut self,
        reader: &mut R,
        (start, len): (u64, u64),
        (pos, want): (u64, usize),
        budget: &Budget,
    ) -> Result<bool, Error> {
        loop {
            let end = self.at + self.have as u64;
            if pos.saturating_add(want as u64) <= end {
                return Ok(true);
            }
            if (budget.stop)() {
                return Ok(false);
            }
            // A header that lies across the end of what is held keeps its
            // bytes; anything else held is chunk data and is dropped.
            let keep = end.saturating_sub(pos).min(self.have as u64) as usize;
            self.buf.copy_within(self.have - keep..self.have, 0);
            self.at = end - keep as u64;
            self.have = keep;
            let fill = (len - end).min((WINDOW - keep) as u64) as usize + keep;
            let from = start
                .checked_add(end)
                .ok_or(Error::Invalid("it lies past the end of any file"))?;
            reader.seek(SeekFrom::Start(from)).map_err(Error::Read)?;
            while self.have < fill {
                match reader.read(&mut self.buf[self.have..fill]) {
                    Ok(0) => break,
                    Ok(n) => self.have += n,
                    Err(e) if e.kind() == io::ErrorKind::Interrupted => {}
                    Err(e) => return Err(Error::Read(e)),
                }
            }
            if self.have == keep {
                return Err(Error::Invalid("the archive ends before it does"));
            }
        }
    }

    /// The `want` bytes at `pos`, which [`reach`](Self::reach) said are held.
    fn bytes(&self, pos: u64, want: usize) -> &[u8] {
        let skip = (pos - self.at) as usize;
        &self.buf[skip..skip + want]
    }
}

/// Follows the chunk headers of the LZMA2 stream that is `len` bytes at
/// `start` in `reader`, and returns where decoding can restart.
///
/// The stream is accepted only if a decoder could accept it too: it starts
/// with a dictionary reset, every reset is followed by new properties before
/// LZMA data, every chunk lies inside the stream, the end marker is its last
/// byte, and the chunks' output adds up to exactly `output`.
///
/// If the budget ends the walk before the stream's end, the map covers the
/// chunks followed until then and says so ([`Map::complete`]). Running out
/// of chunk headers or points is [`Error::TooLong`] and gives no map.
pub fn map<R: Read + Seek>(
    reader: &mut R,
    start: u64,
    len: u64,
    output: u64,
    budget: &mut Budget,
) -> Result<Map, Error> {
    // What the next chunk must reset, as 7-Zip's and xz's decoders track it.
    #[derive(PartialEq)]
    enum Need {
        Dictionary,
        Properties,
        Nothing,
    }

    let mut window = Window {
        buf: vec![0; WINDOW.min(usize::try_from(len).unwrap_or(WINDOW))],
        at: 0,
        have: 0,
    };
    let mut 
```

### Core Architecture Module: `crates/core/src/archive/mod.rs`
```
//! What the engine needs from an archive format: the archive split into
//! units, byte ranges that can be truncated away once every file in them is
//! safely on disk, and a way to decode one unit.

pub mod lzma2;
#[cfg(feature = "rar")]
mod rar;
pub mod resumable;
mod sevenz;
pub mod storage;
mod tar;
mod tarbz2;
pub mod targz;
pub mod tarxz;
pub mod tarzst;
mod xz;
mod zip;

pub(crate) use zip::read_back as read_back_zip;

use std::fs;
use std::io::{self, Read, Seek, SeekFrom};
use std::path::{Component, Path, PathBuf};
use std::sync::Arc;
use std::time::SystemTime;

use anyhow::{Context, Result, bail};

use crate::journal::Resume;
use storage::{Storage, Tail};
use targz::Event;
use targz::Profile;

/// An archive that is one compressed stream, decodable only from the front:
/// everything it holds is inside one decode pass, so instead of units
/// extracted from the end, the whole archive is one unit extracted front to
/// back, and the engine frees the compressed bytes behind the decoder. See
/// `targz` and `tarxz`.
pub trait SolidStream: Send + Sync {
    /// What a scan measured about the output: see [`targz::Profile`].
    fn profile(&self) -> &targz::Profile;
    /// Walks the archive from `from`, or from its start. The walk depends
    /// on nothing but the archive, so the box outlives the cloneable
    /// handle it came from.
    fn walk(&self, from: Option<&Resume>) -> Result<Box<dyn SolidWalker>>;
}

/// The walk a [`SolidStream`] produces: the tar's events and, at the
/// [`Event::Point`] ones, how decoding can restart.
pub trait SolidWalker {
    /// The next event. `Data` is at most `max` bytes, borrowed until the
    /// next call.
    fn next(&mut self, max: usize) -> Result<Event<'_>>;
    /// The resume point at the `Point` event just returned. Its `unit` is
    /// left for the engine to fill in.
    fn point(&self) -> Result<Resume>;
    /// The archive byte a resume point here would restart in. Cheap: for
    /// measuring only.
    fn point_byte(&self) -> Option<u64>;
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Kind {
    File,
    Dir,
    /// The link target is the item's data.
    Symlink,
    /// Hard links point at an earlier entry, which is extracted later than
    /// the link when going from the end, so they are made at the very end.
    HardLink(PathBuf),
}

#[derive(Clone, Debug)]
pub struct Item {
    pub path: PathBuf,
    pub size: u64,
    pub kind: Kind,
    pub mode: Option<u32>,
    pub mtime: Option<SystemTime>,
}

#[derive(Clone)]
pub struct Unit {
    /// Where the unit's bytes begin. Once it is committed the archive is
    /// truncated to this offset.
    pub start: u64,
    /// The format's own handle for the unit: a ZIP entry index, a 7z block.
    pub key: usize,
    pub items: Vec<Item>,
    /// Decoding it needs the archive's password.
    pub encrypted: bool,
}

/// The archive is encrypted and nothing can be read without its password.
/// Front ends look for this error to ask for one.
#[derive(Debug)]
pub struct PasswordNeeded;

impl std::fmt::Display for PasswordNeeded {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str("this archive is password protected")
    }
}

impl std::error::Error for PasswordNeeded {}

/// The password doesn't open the archive.
#[derive(Debug)]
pub struct WrongPassword;

impl std::fmt::Display for WrongPassword {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str("incorrect password")
    }
}

impl std::error::Error for WrongPassword {}

/// The archive is damaged, found while opening it and before anything was
/// touched. Front ends look for this error to report damage as such.
#[derive(Debug)]
pub struct Damaged(pub anyhow::Error);

impl std::fmt::Display for Damaged {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{:#}", self.0)
    }
}

impl std::error::Error for Damaged {}

/// An entry's data does not decode, or decodes to something other than what
/// the archive records for it. Unlike [`Damaged`], this is found while the
/// entry is extracted, when part of the archive may already be gone. Only a
/// unit its format vouches for ([`Format::damage_proof`]) gets this error,
/// and a run allowed to ([`crate::session::skip_damaged`]) saves what decoded
/// and goes on. It prints as the error it holds.
#[derive(Debug)]
pub struct DamagedData {
    pub error: anyhow::Error,
    pub fault: Fault,
}

impl DamagedData {
    /// The decoder could not go on, or what came out is not as long as the
    /// archive records.
    pub(crate) fn because(why: &'static str) -> anyhow::Error {
        Self::of(anyhow::anyhow!(why), Fault::Decode)
    }

    /// Everything decoded, to something other than the checksum says.
    pub(crate) fn checksum(why: &'static str) -> anyhow::Error {
        Self::of(anyhow::anyhow!(why), Fault::Checksum)
    }

    pub(crate) fn of(error: anyhow::Error, fault: Fault) -> anyhow::Error {
        Self { error, fault }.into()
    }
}

impl std::fmt::Display for DamagedData {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{:#}", self.error)
    }
}

impl std::error::Error for DamagedData {}

/// How an entry's data turned out to be damaged.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Fault {
    /// The decoder read the entry to its end without a fault, and only the
    /// checksum of what came out is wrong. The decoder is as it would be
    /// after any other entry, so in a solid block the entries after this one
    /// still decode.
    Checksum,
    /// The same, said by a decoder that checks a whole unit of one entry
    /// itself and reads no further once it has: there is nothing after the
    /// entry to go on to.
    UnitChecksum,
    /// The decoder could not go on, or stopped at another length than the
    /// archive records. Nothing after that point in the same stream can be
    /// decoded.
    Decode,
}

impl Fault {
    /// Whether the unit's decoder can hand out the entries after this one.
    pub fn goes_on(self) -> bool {
        self == Self::Checksum
    }
}

/// What a failure to decode a unit's data proves: see
/// [`Format::damage_proof`] and [`read_fault`].
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Proof {
    /// Compressed data that ends before its decoder is done is damage too.
    /// Not where a decoder answers a failed allocation the same way, as the
    /// bzip2 crate does.
    pub end: bool,
}

/// A 7z entry in a block of several decoded to its end, to something other
/// than the CRC-32 the archive records for it. HatchZip takes this checksum
/// itself, so that the block's decoder is untouched by a mismatch: see
/// `sevenz::Checked`.
#[derive(Debug)]
pub struct WrongChecksum;

impl std::fmt::Display for WrongChecksum {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str("its data does not match its checksum (CRC mismatch)")
    }
}

impl std::error::Error for WrongChecksum {}

/// What the zip crate says when an entry it read to the end fails its CRC-32.
const ZIP_CHECKSUM: &str = "Invalid checksum";
/// What lzma-rust2 says about a match that reaches back before the data.
const LZMA_DISTANCE: &str = "dist overflow";

/// Whether `e`, a failed read of an entry's data in a unit with `proof`,
/// says the data is damaged, and how. Only what the decoders in this build
/// report for data they cannot decode counts. Anything else stops the run
/// as the error it is, with nothing cut: the system's own failures, which
/// carry its error number, and a decoder that could not get memory, which
/// lzma-rust2 reports from a read as [`io::ErrorKind::OutOfMemory`] since it
/// grows its dictionary while decoding.
///
/// - `InvalidData`: lzma-rust2, PPMd and sevenz-rust2 on data that does not
///   decode, the zip crate on a CRC-32 that does not match.
/// - `InvalidInput`: lzma-rust2 on an LZMA2 chunk header that is none,
///   flate2 on a deflate stream that does not decode, and the bzip2 crate
///   around its own error, of which only the two data errors count. flate2
///   reports every failure of inflate alike, but zlib-rs, the backend this
///   build is pinned to, takes all the memory it needs when the stream is
///   set up, so while reading it fails on the data alone.
/// - `UnexpectedEof`: compressed data that ends early, where
///   [`Proof::end`] says a decoder means nothing else by it.
pub fn read_fault(e: &io::Error, proof: Proof) -> Option<Fault> {
    use io::ErrorKind as Kind;
    if e.raw_os_error().is_some() {
        return None;
    }
    let inner = e.get_ref();
    if inner.is_some_and(|i| i.is::<WrongChecksum>()) {
        return Some(Fault::Checksum);
    }
    if let Some(bz) = inner.and_then(|i| i.downcast_ref::<bzip2::Error>()) {
        return matches!(bz, bzip2::Error::Data | bzip2::Error::DataMagic).then_some(Fault::Decode);
    }
    if let Some(sz) = inner.and_then(|i| i.downcast_ref::<sevenz_rust2::Error>()) {
        // What sevenz-rust2 says once a block of one file is out whole, the
        // only blocks whose check is left to it. Its reader fails every
        // read after that.
        return matches!(sz, sevenz_rust2::Error::ChecksumVerificationFailed)
            .then_some(Fault::UnitChecksum);
    }
    match e.kind() {
        Kind::InvalidData if e.to_string() == ZIP_CHECKSUM => Some(Fault::Checksum),
        Kind::InvalidData | Kind::InvalidInput => Some(Fault::Decode),
        Kind::UnexpectedEof if proof.end => Some(Fault::Decode),
        Kind::Other if e.to_string() == LZMA_DISTANCE => Some(Fault::Decode),
        _ => None,
    }
}

/// The archive is valid but uses something this build does not extract: an
/// unknown or unprovided check, an unknown filter, several xz streams, or a
/// dictionary too large to hold. Front ends report it as unsupported, never
/// as damage.
#[derive(D
```

### Core Architecture Module: `crates/core/src/archive/rar.rs`
```
//! RAR archives: one `.rar` file or a volume set (`name.part1.rar`,
//! `name.part2.rar`, ... or `name.rar`, `name.r00`, ...).
//!
//! A RAR archive that is not solid stores its files one after another, each
//! header followed by the file's data, much like tar. So every file is a
//! unit: the headers of every volume are read here, files are extracted from
//! the last one first, and after each batch the archive is truncated to the
//! header of the lowest file in it. A volume is deleted once every file that
//! starts in it or reaches into it is out. A file split over several volumes
//! belongs to the volume it starts in, so its later pieces only go once all
//! of it is committed. What is left is always a prefix of the set whose
//! headers are untouched, which UnRAR still reads.
//!
//! Decoding is UnRAR's, through its C interface. UnRAR finds a file only by
//! reading every header before it, so a batch is decoded on one thread,
//! lowest file first, by one archive handle that walks forward. A helper
//! thread turns UnRAR's data callback into the reader the engine's sinks
//! take. A stored file that lies whole in one volume is plain bytes at a
//! known offset, so the engine can stream it and free its space as it goes,
//! as it does for tar.
//!
//! A solid archive compresses every file against the ones before it and
//! decodes only front to back, and UnRAR can't save its decoder's state, so
//! a crash could never resume. It is one unit, extracted only while the
//! archive is kept.
//!
//! An archive made with "Encrypt file names" (`rar -hp`) encrypts its
//! headers too. They are decrypted here with the password (see `crypt`), so
//! the same parser reads them, and every offset is the real one on disk:
//! a file starts at the IV or salt in front of its header, which is where a
//! truncation cuts.

mod crypt;

use std::collections::{HashMap, HashSet};
use std::ffi::{c_int, c_uint};
use std::io::{self, Read, Seek, SeekFrom};
use std::path::Path;
use std::sync::mpsc::{Receiver, SyncSender, sync_channel};
use std::sync::{Arc, Condvar, Mutex};
use std::thread;
use std::time::{Duration, SystemTime};

use anyhow::{Context, Result, anyhow, bail};
use sha2::{Digest, Sha256};
use unrar_ng_sys as native;

use super::storage::{Part, Reader, Storage};
use super::{
    Codec, Damaged, Format, Item, Kind, Opened, PasswordCheck, PasswordNeeded, Sink, Stream, Unit,
    Worker, WrongPassword, is_symlink_mode, safe_path,
};
use crate::platform;

pub use super::RAR as NAME;

const SIG5: &[u8] = b"Rar!\x1A\x07\x01\x00";
const SIG4: &[u8] = b"Rar!\x1A\x07\x00";

/// RAR 5 headers are at most 2 MiB by the format's own limit.
const MAX_HEADER: u64 = 2 << 20;

/// UnRAR refuses a larger dictionary unless asked, and decoding with one
/// takes that much memory. RAR 7 can write up to 64 GB.
const MAX_DICT: u64 = 4 << 30;

/// UnRAR keeps a password to this many characters, terminator included.
const MAX_PASSWORD: usize = 128;

/// Room for the longest name UnRAR reads (`MAXPATHSIZE`).
const NAME_ROOM: usize = 0x10000;

/// Something this build can't extract, as opposed to damage. Refused before
/// anything is touched, like damage, but reported as what it is.
#[derive(Debug)]
struct Unsupported(String);

impl std::fmt::Display for Unsupported {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str(&self.0)
    }
}

impl std::error::Error for Unsupported {}

fn unsupported(why: impl Into<String>) -> anyhow::Error {
    Unsupported(why.into()).into()
}

/// The RAR 5 password check value of an encrypted file: 64 bits derived from
/// the password with PBKDF2, so a wrong password is caught without decoding.
#[derive(Clone, PartialEq, Eq, Hash)]
struct Check {
    /// Log2 of the PBKDF2 iteration count.
    count: u8,
    salt: [u8; 16],
    value: [u8; 8],
}

impl Check {
    /// What UnRAR's `CryptData::SetKey50` derives: PBKDF2-HMAC-SHA256 run 32
    /// iterations past the key, folded into 8 bytes.
    fn matches(&self, password: &str) -> bool {
        let mut derived = [0u8; 32];
        pbkdf2::pbkdf2_hmac::<Sha256>(
            rar_password(password).as_bytes(),
            &self.salt,
            (1u32 << self.count) + 32,
            &mut derived,
        );
        let mut folded = [0u8; 8];
        for (i, b) in derived.iter().enumerate() {
            folded[i % 8] ^= b;
        }
        folded == self.value
    }
}

/// The password as UnRAR uses it: cut to `MAX_PASSWORD - 1` wide characters,
/// which are UTF-16 units on Windows and code points elsewhere.
fn rar_password(password: &str) -> String {
    let mut wide = wide(password);
    wide.truncate(MAX_PASSWORD - 1);
    wide_to_string(&wide)
}

/// What the headers of one file say, in one volume. A file that spans
/// volumes has one of these in each.
struct Header {
    volume: usize,
    /// Where the header begins in the joined archive.
    start: u64,
    /// Where the data in this volume begins, and how long it is.
    data: u64,
    packed: u64,
    name: String,
    rar5: bool,
    dir: bool,
    size: u64,
    before: bool,
    after: bool,
    encrypted: bool,
    check: Option<Check>,
    link: bool,
    solid: bool,
    stored: bool,
    crc: Option<u32>,
    dict: u64,
    /// A compression version UnRAR knows.
    known: bool,
    mode: Option<u32>,
    mtime: Option<SystemTime>,
}

#[derive(Default)]
struct Parsed {
    headers: Vec<Header>,
    /// Some volume says the archive is solid.
    solid: bool,
    /// The last volume read says more volumes follow.
    more: bool,
    /// Some volume is RAR 4, whose encrypted files have no check value.
    rar4: bool,
    /// Whether the first volume's headers are encrypted. UnRAR refuses a
    /// set whose volumes differ, and so does HatchZip.
    encrypted_headers: Option<bool>,
    /// The password is known to be right: it matched the check value of
    /// the archive encryption header, or a header decrypted with it passed
    /// its checksum. Until then, a header that fails is a wrong password;
    /// from then on, it is damage.
    proven: bool,
    /// Header keys derived so far, by salt (and iteration count). The
    /// derivation is slow on purpose, and the volumes of a set, or every
    /// header of a RAR 4 archive, name the same salt.
    keys5: HashMap<([u8; 16], u8), [u8; 32]>,
    keys4: Keys4,
}

/// RAR 4 header keys and IVs, by salt.
type Keys4 = HashMap<[u8; 8], ([u8; 16], [u8; 16])>;

impl Parsed {
    fn agree(&mut self, v: usize, encrypted: bool) -> Result<()> {
        match self.encrypted_headers {
            None => self.encrypted_headers = Some(encrypted),
            Some(first) if first != encrypted => bail!(
                "volume {} {} encrypted file names, and the first volume {}",
                v + 1,
                if encrypted { "has" } else { "does not have" },
                if first { "does" } else { "does not" }
            ),
            Some(_) => {}
        }
        Ok(())
    }
}

/// One file, joined from its pieces in every volume it spans.
struct File {
    /// The volumes it starts and ends in.
    first: usize,
    last: usize,
    /// Its first header, in the joined archive.
    start: u64,
    /// Where its data lies in each volume, in order.
    pieces: Vec<(u64, u64)>,
    name: String,
    rar5: bool,
    dir: bool,
    size: u64,
    encrypted: bool,
    check: Option<Check>,
    link: bool,
    solid: bool,
    stored: bool,
    crc: Option<u32>,
    dict: u64,
    known: bool,
    mode: Option<u32>,
    mtime: Option<SystemTime>,
}

impl File {
    /// The name as it is extracted. RAR 5 separates folders with `/` only,
    /// so a `\` is part of a name, which Windows can't hold; WinRAR writes
    /// it as `_` there, and so does HatchZip everywhere, so the output is
    /// the same on every system. RAR 4 names use `\`.
    fn path_name(&self) -> String {
        clean_name(&self.name, self.rar5)
    }

    fn item(&self) -> Result<Item> {
        let path = safe_path(&self.path_name()).ok_or_else(|| {
            anyhow!(
                "'{}' would be written outside the destination folder; extraction refused",
                self.name
            )
        })?;
        Ok(Item {
            path,
            size: if self.dir { 0 } else { self.size },
            kind: if self.dir { Kind::Dir } else { Kind::File },
            mode: self.mode,
            mtime: self.mtime,
        })
    }

    /// Whether UnRAR's name for this file extracts to the same place.
    fn same_name(&self, unrar: &str) -> bool {
        // UnRAR reports names with the separator of the system it runs on,
        // `\` on Windows; the headers always use `/` in RAR 5.
        let unrar = unrar.replace(std::path::MAIN_SEPARATOR, "/");
        let ours = safe_path(&self.path_name());
        ours.is_some() && ours == safe_path(&clean_name(&unrar, self.rar5))
    }

    /// Whether UnRAR's header for this file, the first piece of it, agrees
    /// with HatchZip's on what extraction relies on besides the name: how
    /// big its data is in the archive and once decoded, its checksum, and
    /// whether it is a folder, encrypted or solid.
    fn same_header(&self, h: &native::HeaderDataEx) -> bool {
        let wide = |low: c_uint, high: c_uint| u64::from(low) | u64::from(high) << 32;
        let (flags, hash_type, crc) = (h.flags, h.hash_type, h.file_crc);
        let is = |flag: c_uint| flags & flag != 0;
        let sizes = self.dir
            || (wide(h.unp_size, h.unp_size_high) == self.size
                && Some(wide(h.pack_size, h.pack_size_high)) == self.pieces.first().map(|p| p.1));
        // UnRAR's CRC field shares its room with BLAKE2 hashes.
        let crc = hash_type != native::RAR_HASH_CRC32 || self.crc.is_none_or(|c| c == crc);
        is(native::RHDF_DIRECTORY) == self.dir
            && is(native::RHDF_ENCRYPTED) == self.encrypted
            && is(native::RHDF_SOLID) == self.solid
           
```

### Core Architecture Module: `crates/core/src/archive/rar/crypt.rs`
```
//! Decrypting RAR headers, for archives made with "Encrypt file names"
//! (`rar -hp`), exactly as UnRAR's `crypt3.cpp` and `crypt5.cpp` do it.
//!
//! RAR 5 encrypts every header after the archive encryption header with
//! AES-256-CBC, under a key derived from the password with
//! PBKDF2-HMAC-SHA256, and puts a fresh 16-byte IV in front of each one.
//! RAR 4 encrypts every header after the main header with AES-128-CBC, and
//! puts an 8-byte salt in front of each one; the key and the IV both come
//! from the password and that salt through RAR 3's own SHA-1 derivation.
//! Either way a header is padded to a whole number of 16-byte blocks.

use aes::{Aes128, Aes256};
use cbc::cipher::block_padding::NoPadding;
use cbc::cipher::{BlockModeDecrypt, KeyIvInit};
use sha2::Sha256;

pub(super) const BLOCK: u64 = 16;

/// The AES-256 key of a RAR 5 archive's headers: PBKDF2-HMAC-SHA256 of the
/// password, as UTF-8, over `2^count` iterations (`CryptData::SetKey50`).
pub(super) fn key5(password: &str, salt: &[u8; 16], count: u8) -> [u8; 32] {
    let mut key = [0u8; 32];
    pbkdf2::pbkdf2_hmac::<Sha256>(password.as_bytes(), salt, 1u32 << count, &mut key);
    key
}

/// Decrypts whole blocks of a RAR 5 header in place.
pub(super) fn decrypt5(key: &[u8; 32], iv: &[u8], buf: &mut [u8]) {
    cbc::Decryptor::<Aes256>::new_from_slices(key, iv)
        .expect("a 32-byte key and a 16-byte IV")
        .decrypt_padded::<NoPadding>(buf)
        .expect("whole blocks");
}

/// Decrypts whole blocks of a RAR 4 header in place.
pub(super) fn decrypt4(key: &[u8; 16], iv: &[u8; 16], buf: &mut [u8]) {
    cbc::Decryptor::<Aes128>::new_from_slices(key, iv)
        .expect("a 16-byte key and a 16-byte IV")
        .decrypt_padded::<NoPadding>(buf)
        .expect("whole blocks");
}

/// The AES-128 key and IV of a RAR 4 header with the given salt
/// (`CryptData::SetKey30`). `password` is the password as UnRAR holds it,
/// in 16-bit little-endian units. 2^18 rounds each hash the password and
/// salt, then the round number; the IV takes one byte of an intermediate
/// digest every 2^14 rounds, and the key is the final digest.
pub(super) fn key4(password: &[u8], salt: &[u8; 8]) -> ([u8; 16], [u8; 16]) {
    const ROUNDS: u32 = 0x40000;
    let mut raw = password.to_vec();
    raw.extend_from_slice(salt);
    let mut sha = Sha1::new();
    let mut iv = [0u8; 16];
    for i in 0..ROUNDS {
        sha.update(&mut raw, true);
        sha.update(&mut [i as u8, (i >> 8) as u8, (i >> 16) as u8], false);
        if i % (ROUNDS / 16) == 0 {
            let digest = sha.clone().finish();
            iv[(i / (ROUNDS / 16)) as usize] = digest[4] as u8;
        }
    }
    let digest = sha.finish();
    let mut key = [0u8; 16];
    for (i, word) in digest[..4].iter().enumerate() {
        key[i * 4..i * 4 + 4].copy_from_slice(&word.to_le_bytes());
    }
    (key, iv)
}

/// SHA-1 as UnRAR's `sha1.cpp` computes it, including the quirk of RAR 2.9
/// that RAR 3 and 4 keep for compatibility: hashing a whole 64-byte block
/// straight from the input overwrites that block with the last sixteen
/// words of its message schedule. The key derivation hashes the same buffer
/// 2^18 times, so with a password of 29 or more characters, long enough for
/// such a block, every later round hashes what the quirk wrote.
#[derive(Clone)]
struct Sha1 {
    state: [u32; 5],
    count: u64,
    buf: [u8; 64],
}

impl Sha1 {
    fn new() -> Self {
        Self {
            state: [0x67452301, 0xEFCDAB89, 0x98BADCFE, 0x10325476, 0xC3D2E1F0],
            count: 0,
            buf: [0; 64],
        }
    }

    /// Hashes one block and returns the last sixteen words of its message
    /// schedule, which UnRAR leaves in its workspace.
    fn compress(state: &mut [u32; 5], block: &[u8]) -> [u32; 16] {
        let mut w = [0u32; 16];
        for (i, word) in w.iter_mut().enumerate() {
            *word = u32::from_be_bytes(block[i * 4..i * 4 + 4].try_into().expect("four bytes"));
        }
        let [mut a, mut b, mut c, mut d, mut e] = *state;
        for i in 0..80 {
            if i >= 16 {
                w[i & 15] = (w[(i + 13) & 15] ^ w[(i + 8) & 15] ^ w[(i + 2) & 15] ^ w[i & 15])
                    .rotate_left(1);
            }
            let (f, k) = match i {
                0..20 => ((b & c) | (!b & d), 0x5A827999),
                20..40 => (b ^ c ^ d, 0x6ED9EBA1),
                40..60 => ((b & c) | (b & d) | (c & d), 0x8F1BBCDC),
                _ => (b ^ c ^ d, 0xCA62C1D6u32),
            };
            let t = a
                .rotate_left(5)
                .wrapping_add(f)
                .wrapping_add(e)
                .wrapping_add(k)
                .wrapping_add(w[i & 15]);
            e = d;
            d = c;
            c = b.rotate_left(30);
            b = a;
            a = t;
        }
        for (s, v) in state.iter_mut().zip([a, b, c, d, e]) {
            *s = s.wrapping_add(v);
        }
        w
    }

    /// `sha1_process`, or with `rar29` `sha1_process_rar29`, which writes
    /// back into `data`.
    fn update(&mut self, data: &mut [u8], rar29: bool) {
        let mut j = (self.count & 63) as usize;
        self.count += data.len() as u64;
        let mut i = 0;
        if j + data.len() > 63 {
            i = 64 - j;
            self.buf[j..].copy_from_slice(&data[..i]);
            Self::compress(&mut self.state, &self.buf);
            while i + 63 < data.len() {
                let w = Self::compress(&mut self.state, &data[i..i + 64]);
                if rar29 {
                    for (k, word) in w.iter().enumerate() {
                        data[i + k * 4..i + k * 4 + 4].copy_from_slice(&word.to_le_bytes());
                    }
                }
                i += 64;
            }
            j = 0;
        }
        self.buf[j..j + data.len() - i].copy_from_slice(&data[i..]);
    }

    /// The digest as UnRAR's `sha1_done` gives it: the five state words.
    fn finish(mut self) -> [u32; 5] {
        let bits = self.count.wrapping_mul(8);
        let mut pos = (self.count & 63) as usize;
        self.buf[pos] = 0x80;
        pos += 1;
        if pos > 56 {
            self.buf[pos..].fill(0);
            Self::compress(&mut self.state, &self.buf);
            pos = 0;
        }
        self.buf[pos..56].fill(0);
        self.buf[56..].copy_from_slice(&bits.to_be_bytes());
        Self::compress(&mut self.state, &self.buf);
        self.state
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    fn hex(words: [u32; 5]) -> String {
        words.iter().map(|w| format!("{w:08x}")).collect()
    }

    fn digest(data: &[u8]) -> String {
        let mut sha = Sha1::new();
        // In pieces, to cross block boundaries both ways.
        for piece in data.chunks(37) {
            sha.update(&mut piece.to_vec(), false);
        }
        hex(sha.finish())
    }

    /// Without the quirk this is plain SHA-1 (FIPS 180 test vectors).
    #[test]
    fn plain_sha1_matches_the_standard() {
        assert_eq!(digest(b""), "da39a3ee5e6b4b0d3255bfef95601890afd80709");
        assert_eq!(digest(b"abc"), "a9993e364706816aba3e25717850c26c9cd0d89d");
        assert_eq!(
            digest(&b"a".repeat(1000)),
            "291e9a6c66994949b57ba5e650361e98fc36b1ba"
        );
    }

    /// The quirk changes only a block hashed straight from the input, and
    /// leaves the digest of that call alone.
    #[test]
    fn the_rar29_quirk_rewrites_whole_blocks_of_the_input() {
        let mut short = b"x".repeat(60);
        let mut sha = Sha1::new();
        sha.update(&mut short, true);
        assert_eq!(short, b"x".repeat(60));

        let mut long = b"y".repeat(200);
        let mut quirky = Sha1::new();
        quirky.update(&mut long, true);
        assert_ne!(long, b"y".repeat(200));
        assert_eq!(hex(quirky.finish()), digest(&b"y".repeat(200)));
    }
}

```

### Core Architecture Module: `crates/core/src/archive/resumable.rs`
```
//! Decoders that can stop, have their position recorded in the journal, and
//! start again from that position in a later process. That is what lets the
//! engine free the archive bytes behind a large file while it is still being
//! extracted: once a position is durable, nothing before it is ever read
//! again.
//!
//! Stored data can restart at any byte. Deflate can restart at any block
//! boundary, the technique of zlib's `examples/zran.c`: a block boundary may
//! fall inside a byte, so the position is kept in bits, and the decoder
//! needs the 32 KiB of output before it, which back-references reach into.
//!
//! [`Gzip`] wraps the same raw inflate in gzip members: it parses their
//! headers, checks each trailer's CRC-32 and length, and can also restart at
//! the start of any member, where nothing from before is needed.

use std::ffi::CStr;
use std::io::{Read, Seek, SeekFrom};

use anyhow::{Context, Result, anyhow, bail};
use libz_rs_sys as z;

use super::storage::Reader;
use super::{Codec, DamagedData, Fault, Stream};

/// How much output from just before a resume point a decoder needs to start
/// there: the deflate window.
pub const WINDOW: usize = 32 * 1024;

const INPUT_BUF: usize = 1024 * 1024;

/// The longest file name or comment a gzip header may hold.
const MAX_GZIP_NAME: usize = 64 * 1024;

pub struct Decoder {
    inner: Inner,
}

enum Inner {
    Stored(Stored),
    Deflate(Inflate),
}

impl Decoder {
    /// Starts decoding `stream` at `bit`, counted in bits from the start of
    /// the archive: the start of the data, or a point an earlier run
    /// recorded. `window` is the output just before that point, up to
    /// [`WINDOW`] bytes.
    pub fn new(reader: Reader, stream: &Stream, bit: u64, window: &[u8]) -> Result<Self> {
        let end = stream.data_start + stream.packed;
        if bit / 8 < stream.data_start || bit / 8 > end {
            bail!("the journal's resume point lies outside the file's data");
        }
        let inner = match stream.codec {
            Codec::Stored => {
                if !bit.is_multiple_of(8) {
                    bail!("the journal's resume point lies inside a byte of stored data");
                }
                Inner::Stored(Stored {
                    reader,
                    pos: bit / 8,
                    end,
                })
            }
            Codec::Deflate => Inner::Deflate(Inflate::new(reader, bit, end, window, INPUT_BUF)?),
        };
        Ok(Self { inner })
    }

    /// Decodes into `buf`. Returns 0 only at the end of the data.
    pub fn read(&mut self, buf: &mut [u8]) -> Result<usize> {
        match &mut self.inner {
            Inner::Stored(s) => s.read(buf),
            Inner::Deflate(d) => d.read(buf),
        }
    }

    /// Where decoding could restart, in bits from the start of the archive,
    /// if it can be stopped right after the output handed out so far.
    pub fn restart_point(&self) -> Option<u64> {
        match &self.inner {
            Inner::Stored(s) => Some(s.pos * 8),
            Inner::Deflate(d) => d.restart_point(),
        }
    }
}

struct Stored {
    reader: Reader,
    pos: u64,
    end: u64,
}

impl Stored {
    fn read(&mut self, buf: &mut [u8]) -> Result<usize> {
        let n = (self.end - self.pos).min(buf.len() as u64) as usize;
        if n == 0 {
            return Ok(0);
        }
        self.reader.seek(SeekFrom::Start(self.pos))?;
        self.reader
            .read_exact(&mut buf[..n])
            .context("reading the archive")?;
        self.pos += n as u64;
        Ok(n)
    }
}

/// A raw inflate over the archive that reports block boundaries.
struct Inflate {
    /// Boxed because zlib's state keeps a pointer back to it.
    strm: Box<z::z_stream>,
    reader: Reader,
    input: Vec<u8>,
    /// The next archive offset to read into `input`.
    next_read: u64,
    end: u64,
    /// Archive offset of the first byte handed to zlib, and how many bytes
    /// it has taken since. Counted here because zlib's own `total_in` is 32
    /// bits on Windows.
    fed_from: u64,
    taken: u64,
    /// `data_type` after the last call, which says whether zlib stopped
    /// right after a block and how many bits it holds unread.
    data_type: i32,
    done: bool,
}

impl Inflate {
    /// `input` is the size of the input buffer: [`INPUT_BUF`], except in
    /// tests that make every boundary fall across a refill.
    fn new(mut reader: Reader, bit: u64, end: u64, window: &[u8], input: usize) -> Result<Self> {
        let byte = bit / 8;
        let skip = (bit % 8) as u32;
        // A point inside a byte: the bits below `skip` belong to the block
        // before, the rest are fed in by hand.
        let partial = if skip == 0 {
            None
        } else {
            let mut b = [0u8];
            reader.seek(SeekFrom::Start(byte))?;
            reader.read_exact(&mut b).context("reading the archive")?;
            Some(b[0] >> skip)
        };
        let start = if partial.is_some() { byte + 1 } else { byte };
        let mut strm = Box::new(z::z_stream::default());
        // Negative window bits: raw deflate, no zlib or gzip wrapper.
        let ret = unsafe {
            z::inflateInit2_(
                &mut *strm,
                -15,
                z::zlibVersion(),
                size_of::<z::z_stream>() as i32,
            )
        };
        if ret != z::Z_OK {
            bail!("starting the deflate decoder failed ({ret})");
        }
        // Constructed right away so that every error below still ends the
        // decoder.
        let mut me = Self {
            strm,
            reader,
            input: vec![0; input],
            next_read: start,
            end,
            fed_from: start,
            taken: 0,
            data_type: 0,
            done: false,
        };
        if let Some(bits) = partial {
            let ret = unsafe { z::inflatePrime(&mut *me.strm, (8 - skip) as i32, i32::from(bits)) };
            if ret != z::Z_OK {
                bail!("resuming the deflate decoder failed ({ret})");
            }
        }
        if !window.is_empty() {
            let ret = unsafe {
                z::inflateSetDictionary(&mut *me.strm, window.as_ptr(), window.len() as u32)
            };
            if ret != z::Z_OK {
                bail!("resuming the deflate decoder failed ({ret})");
            }
        }
        Ok(me)
    }

    /// Fills the input buffer if zlib has taken all of it.
    fn refill(&mut self) -> Result<()> {
        if self.strm.avail_in == 0 && self.next_read < self.end {
            let n = (self.end - self.next_read).min(self.input.len() as u64) as usize;
            self.reader.seek(SeekFrom::Start(self.next_read))?;
            self.reader
                .read_exact(&mut self.input[..n])
                .context("reading the archive")?;
            self.next_read += n as u64;
            self.strm.next_in = self.input.as_ptr();
            self.strm.avail_in = n as u32;
        }
        Ok(())
    }

    /// The archive offset of the next byte zlib has not taken.
    fn pos(&self) -> u64 {
        self.fed_from + self.taken
    }

    /// Takes one byte of input past zlib, for the gzip framing between
    /// deflate streams. `None` at the end of the archive.
    fn raw_byte(&mut self) -> Result<Option<u8>> {
        self.refill()?;
        if self.strm.avail_in == 0 {
            return Ok(None);
        }
        // SAFETY: `avail_in` bytes from `next_in` lie inside `self.input`.
        let b = unsafe { *self.strm.next_in };
        self.strm.next_in = unsafe { self.strm.next_in.add(1) };
        self.strm.avail_in -= 1;
        self.taken += 1;
        Ok(Some(b))
    }

    /// After the end of a deflate stream: hands back the whole bytes zlib
    /// pulled into its bit buffer without using them, so that [`pos`] is the
    /// first byte after the deflate data.
    ///
    /// [`pos`]: Self::pos
    fn give_back_unused(&mut self) {
        // zlib skips to a byte boundary after the last block, so what it
        // holds is whole bytes. zlib-rs was seen to hold none, at every
        // member end of the unit tests with buffers down to one byte; zlib
        // may, so this stays.
        let unused = (self.data_type & 63) as u64 / 8;
        // SAFETY: `next_in` points into `self.input`.
        let in_buffer = unsafe { self.strm.next_in.offset_from(self.input.as_ptr()) } as u64;
        if unused <= in_buffer {
            self.strm.next_in = unsafe { self.strm.next_in.sub(unused as usize) };
            self.strm.avail_in += unused as u32;
            self.taken -= unused;
        } else {
            // They came from an earlier fill of the buffer: read them again.
            let at = self.pos() - unused;
            self.fed_from = at;
            self.taken = 0;
            self.next_read = at;
            self.strm.avail_in = 0;
        }
    }

    /// Starts a new raw deflate stream at [`pos`](Self::pos), keeping the
    /// input already read.
    fn restart(&mut self) -> Result<()> {
        let ret = unsafe { z::inflateReset(&mut *self.strm) };
        if ret != z::Z_OK {
            bail!("restarting the deflate decoder failed ({ret})");
        }
        self.done = false;
        self.data_type = 0;
        Ok(())
    }

    /// The output just before the current position that the rest of the
    /// stream may refer back to, up to [`WINDOW`] bytes.
    fn window(&self) -> Result<Vec<u8>> {
        let mut window = vec![0; WINDOW];
        let mut len = 0u32;
        // SAFETY: the buffer holds WINDOW bytes, the most zlib ever copies.
        let ret = unsafe { z::inflateGetDictionary(&*self.strm, window.as_mut_ptr(), &mut len) };
        if ret != z::Z_OK || len as usize > WINDOW {
            bail!("reading the deflate window failed ({ret})");
        }
        window.truncate(len as usize);
        Ok(window)
    }

    fn read(&mut self, buf: &mut [u8]) -> Resu
```

### Core Architecture Module: `crates/core/src/archive/sevenz.rs`
```
//! 7z keeps its header at the end, like ZIP, and stores its packed data as
//! blocks in order. A solid block is decoded from its start, so the unit is
//! the whole block, and it is freed once all its files are out.
//!
//! An LZMA2 block may hold chunks that reset the dictionary, where decoding
//! could start afresh. Nothing uses them yet: [`lzma2_stream`] and
//! `Format::restarts` only find them, for `check` to report.

use std::io::{self, Read, Seek, SeekFrom};
use std::sync::Arc;
use std::time::SystemTime;

use anyhow::{Context, Result, anyhow, bail};
use sevenz_rust2::{
    Archive, ArchiveEntry, ArchiveWriter, Block, BlockDecoder, Password, SIGNATURE_HEADER_SIZE,
};

use super::lzma2;
use super::storage::{Reader, Storage, Tail};
use super::{
    BlockRestarts, Format, Item, Kind, Opened, PasswordNeeded, Proof, Restarts, Sink, Unit,
    Unmapped, Unsupported, Worker, WrongChecksum, WrongPassword, is_symlink_mode, safe_path,
};

/// Files with no data (directories, empty files) live only in the header.
/// They get a unit of their own that starts where the header does, so it's
/// done first and truncating it frees nothing that's still needed.
const NO_DATA: usize = usize::MAX;

const AES: &[u8] = &[0x06, 0xF1, 0x07, 0x01];
const BCJ2: &[u8] = &[0x03, 0x03, 0x01, 0x1B];

struct SevenZ {
    storage: Arc<Storage>,
    archive: Archive,
    password: Password,
    checks: Checks,
}

/// The CRC-32 checks HatchZip makes itself, taken out of `archive` so that
/// sevenz-rust2 does not make them: see [`take_over_checks`].
struct Checks {
    /// By file, as the header numbers them: the CRC-32 the archive records.
    crcs: Vec<Option<u64>>,
    /// By block: what a failure to decode it proves, if its checks are here.
    proofs: Vec<Option<Proof>>,
}

pub fn open(
    storage: &Arc<Storage>,
    tail: Option<Arc<Tail>>,
    password: Option<&str>,
) -> Result<Opened> {
    use sevenz_rust2::Error;

    let resuming = tail.as_ref().map(|t| t.start);
    let mut reader = storage.reader(tail);
    let password = password.map_or_else(Password::empty, Password::new);
    let archive = Archive::read(&mut reader, &password).map_err(|e| match e {
        Error::PasswordRequired => anyhow::Error::new(PasswordNeeded),
        Error::BadSignature(_) | Error::UnsupportedVersion { .. } => {
            anyhow!("not a readable 7z archive: {e}")
        }
        // sevenz-rust2 0.24.2 refuses a block with no packed stream while
        // reading the header; 0.24.1 let it through to our own checks. Both
        // are the same damage, so they read the same.
        Error::Other(m)
            if m == "Block has no packed streams"
                || m == "no packed streams, can't read encoded header" =>
        {
            inconsistent()
        }
        // An encrypted header that won't parse is almost always the wrong
        // password; damage can't be told apart from it.
        _ if !password.is_empty() => anyhow::Error::new(WrongPassword),
        e => anyhow!("not a readable 7z archive: {e}"),
    })?;

    if archive.files.iter().any(|f| f.is_anti_item()) {
        bail!("this 7z archive contains deletion records (anti-items), which are not supported");
    }

    // Decoding finds an unknown method only when its block is reached, after
    // the blocks behind it were committed and their bytes freed. Refuse it
    // here instead, while the archive is still whole.
    refuse_unsupported_methods(&archive, resuming.is_none())?;

    let (starts, data_end) = block_starts(&archive)?;
    if resuming.is_none() {
        check_layout(&archive, &mut reader, data_end)?;
    }
    let tail_start = resuming.unwrap_or(data_end);

    let mut covered = vec![false; archive.files.len()];
    let mut units = Vec::with_capacity(archive.blocks.len() + 1);
    let mut spans = Vec::with_capacity(archive.blocks.len());
    for (block, &start) in starts.iter().enumerate() {
        // Exactly the slice the decoder will walk, so items line up with
        // what it hands back.
        let first = archive.stream_map.block_first_file_index[block];
        let count = BlockDecoder::new(1, block, &archive, &password, &mut reader).entry_count();
        spans.push(first..first + count);
        let files = archive
            .files
            .get(first..first + count)
            .ok_or_else(inconsistent)?;
        let end = starts.get(block + 1).copied().unwrap_or(data_end);
        if start == end {
            // No packed bytes, so the block starts where the next one does,
            // and committing it would truncate that block's data. All it can
            // hold is empty files, which are made like those of no block.
            if files.iter().any(|f| f.size() > 0) {
                return Err(inconsistent());
            }
            continue;
        }
        covered[first..first + count].fill(true);
        let items = files.iter().map(item).collect::<Result<_>>()?;
        let encrypted = archive.blocks[block]
            .coders
            .iter()
            .any(|c| c.encoder_method_id() == AES);
        units.push(Unit {
            start,
            key: block,
            items,
            encrypted,
        });
    }
    let empty: Vec<Item> = archive
        .files
        .iter()
        .zip(&covered)
        .filter(|(_, covered)| !**covered)
        .map(|(f, _)| item(f))
        .collect::<Result<_>>()?;
    if !empty.is_empty() {
        units.push(Unit {
            start: tail_start,
            key: NO_DATA,
            items: empty,
            encrypted: false,
        });
    }

    let mut archive = archive;
    let checks = take_over_checks(&mut archive, &spans);
    Ok(Opened {
        name: "7z",
        format: Box::new(SevenZ {
            storage: storage.clone(),
            archive,
            password,
            checks,
        }),
        units,
        tail_start,
    })
}

/// Whether a block in these methods fails to decode, once its decoder is
/// built, only when its data is damaged, and what such a failure looks
/// like ([`super::read_fault`]). Zstandard, Brotli and LZ4 can refuse valid
/// data while reading it, such as a window larger than the decoder allows,
/// and an encrypted block fails the same way with a wrong password, so
/// those are never taken for damaged. The decoders that are vouched for
/// can still run out of memory while reading, which they report as
/// something else than damaged data, except the bzip2 crate, which then
/// says its input ended early: a bzip2 block that ends early proves nothing.
fn vouched(block: &Block) -> Option<Proof> {
    use sevenz_rust2::EncoderMethod as Method;
    let filters = [
        Method::ID_DELTA,
        Method::ID_BCJ_X86,
        Method::ID_BCJ_PPC,
        Method::ID_BCJ_IA64,
        Method::ID_BCJ_ARM,
        Method::ID_BCJ_ARM64,
        Method::ID_BCJ_ARM_THUMB,
        Method::ID_BCJ_SPARC,
        Method::ID_BCJ_RISCV,
        Method::ID_BCJ2,
    ];
    let codecs = [
        Method::ID_COPY,
        Method::ID_LZMA,
        Method::ID_LZMA2,
        Method::ID_BZIP2,
        Method::ID_DEFLATE,
        Method::ID_PPMD,
    ];
    let ids = || block.coders.iter().map(|c| c.encoder_method_id());
    ids()
        .all(|id| filters.contains(&id) || codecs.contains(&id))
        .then(|| Proof {
            end: !ids().any(|id| id == Method::ID_BZIP2),
        })
}

/// Takes the CRC-32 checks of every block [`vouched`] for out of `archive`,
/// for [`Checked`] to make. sevenz-rust2's own check answers a mismatch in
/// place of the entry's last read, which loses the bytes of that read, and
/// fails every read after it, so one file with a wrong checksum would end
/// its whole block. A solid block whose decoder never faulted still decodes
/// after such a file, and each file after it has a checksum of its own to
/// be judged by.
///
/// A block is taken over only if every file with data in it has a checksum:
/// then its files' checks cover all of its output, and the block's own,
/// which sevenz-rust2 would report inside its last file, adds nothing. Any
/// other block of several files is left to sevenz-rust2 and never taken for
/// damaged. A block of one file stays with sevenz-rust2 as well, which
/// checks it as a whole however the archive records the checksum: that
/// check hands out every byte before it reports, and nothing follows the
/// file. `spans` gives the files of each block.
fn take_over_checks(archive: &mut Archive, spans: &[std::ops::Range<usize>]) -> Checks {
    let mut crcs = vec![None; archive.files.len()];
    let mut proofs = vec![None; archive.blocks.len()];
    for (block, span) in spans.iter().enumerate() {
        let Some(proof) = vouched(&archive.blocks[block]) else {
            continue;
        };
        let Some(files) = archive.files.get_mut(span.clone()) else {
            continue;
        };
        if files.iter().filter(|f| f.has_stream).count() == 1 {
            proofs[block] = Some(proof);
            continue;
        }
        if !files.iter().all(|f| f.has_crc || !f.has_stream) {
            continue;
        }
        for (file, crc) in files.iter_mut().zip(&mut crcs[span.clone()]) {
            if file.has_stream {
                *crc = Some(file.crc);
                file.has_crc = false;
            }
        }
        archive.blocks[block].has_crc = false;
        proofs[block] = Some(proof);
    }
    Checks { crcs, proofs }
}

/// An entry's data as the block's decoder hands it out, with its CRC-32
/// taken on the way. A mismatch is reported once every byte has been
/// handed on, as the error of the read that would have said the data is
/// over, and leaves the decoder under it as it is.
///
/// The check is settled as soon as the entry's last byte is out, and the
/// decoder is never asked for more. sevenz-rust2 reads one byte past the
/// last entry of a block to make sure nothing follows, which decodes the
/// end of the stream; a fault there b
```

### Core Architecture Module: `crates/core/src/archive/storage.rs`
```
//! The archive's bytes, whether one file or a split set (`.001`, `.002`, ...,
//! RAR volumes, or a native split ZIP's `.z01`, ..., `.zip`), and the only
//! code allowed to shrink them.

use std::fs::{self, File, OpenOptions};
use std::io::{self, Read, Seek, SeekFrom};
use std::path::{Path, PathBuf};
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};

use anyhow::{Context, Result, anyhow, bail};

use crate::platform;

#[derive(Clone, Debug)]
pub struct Part {
    pub path: PathBuf,
    /// Where this part begins in the joined archive.
    pub start: u64,
    /// The part's length before extraction started.
    pub len: u64,
}

/// Bytes from the end of the archive saved to a side file, served back at
/// their original offsets once the real ones are truncated away.
pub struct Tail {
    pub start: u64,
    pub bytes: Vec<u8>,
}

pub struct Storage {
    parts: Arc<[Part]>,
    /// The first part stays open and locked for the whole run, so two runs
    /// can't eat the same archive.
    first: File,
    /// Set for an extraction that keeps the archive. Every method that
    /// changes the archive's bytes refuses from then on, so a bug elsewhere
    /// can't cost the user an archive they asked to keep.
    whole: AtomicBool,
    reads: Arc<Reads>,
    sfv_checked: AtomicBool,
}

/// How much of the archive its readers have read. Opening a compressed tar
/// decodes all of it before anything else, which takes minutes for a large
/// one, so front ends show this from another thread while an archive opens.
#[derive(Debug, Default)]
pub struct Reads {
    pub done: AtomicU64,
    /// How much the current pass reads in all: the archive's length, or
    /// less when a resumed compressed tar is read from its resume point.
    pub total: AtomicU64,
    /// Reads that did not return what the archive holds: one the system
    /// failed, or one answered with zeros because a volume could not be
    /// opened or ended early. Opening a half-extracted archive counts some,
    /// reading past where it was cut. While a unit is decoded none are
    /// expected, so a run that sees one takes no decoding failure for damage.
    pub gaps: AtomicU64,
}

impl Reads {
    pub fn reset(&self) {
        self.done.store(0, Ordering::Relaxed);
        self.total.store(0, Ordering::Relaxed);
    }

    /// The share of the pass read so far, if a pass is under way.
    pub fn fraction(&self) -> Option<f64> {
        let total = self.total.load(Ordering::Relaxed);
        let done = self.done.load(Ordering::Relaxed);
        (total > 0).then(|| (done as f64 / total as f64).min(1.0))
    }
}

impl Storage {
    /// Opens `path`, plus its sibling volumes if it is part of a split set.
    pub fn open(path: &Path, writable: bool) -> Result<Self> {
        let paths = volume_set(path)?;
        let mut parts = Vec::with_capacity(paths.len());
        let mut start = 0;
        for p in paths {
            let len = fs::metadata(&p)
                .with_context(|| format!("reading {}", p.display()))?
                .len();
            parts.push(Part {
                path: p,
                start,
                len,
            });
            start += len;
        }
        Self::with_parts(parts, writable)
    }

    /// Reopens a set whose original layout was recorded in the journal.
    pub fn from_parts(recorded: &[(PathBuf, u64)], writable: bool) -> Result<Self> {
        let mut parts = Vec::with_capacity(recorded.len());
        let mut start = 0;
        for (path, len) in recorded {
            parts.push(Part {
                path: path.clone(),
                start,
                len: *len,
            });
            start += len;
        }
        Self::with_parts(parts, writable)
    }

    fn with_parts(parts: Vec<Part>, writable: bool) -> Result<Self> {
        // Extracting in place shrinks and deletes the volumes. Through a
        // link, that would happen to whatever file it points to, which need
        // not be an archive at all.
        if writable {
            for p in &parts {
                if fs::symlink_metadata(&p.path).is_ok_and(|m| m.is_symlink()) {
                    bail!(
                        "{} is a link. HatchZip changes the archive file itself, so open the file \
                         the link points to instead. Nothing was modified",
                        p.path.display()
                    );
                }
            }
        }
        let path = &parts[0].path;
        let first = if writable {
            platform::open_exclusive(path).map_err(|e| match e.kind() {
                io::ErrorKind::WouldBlock => {
                    anyhow!(
                        "{} is in use by another program or HatchZip process",
                        path.display()
                    )
                }
                _ => anyhow!(e).context(format!(
                    "opening {} for reading and writing",
                    path.display()
                )),
            })?
        } else {
            File::open(path).with_context(|| format!("opening {}", path.display()))?
        };
        Ok(Self {
            parts: parts.into(),
            first,
            whole: AtomicBool::new(false),
            reads: Arc::default(),
            sfv_checked: AtomicBool::new(false),
        })
    }

    /// Whether this storage has already been verified against an .sfv file.
    pub fn sfv_checked(&self) -> bool {
        self.sfv_checked.load(Ordering::Relaxed)
    }

    pub fn mark_sfv_checked(&self) {
        self.sfv_checked.store(true, Ordering::Relaxed);
    }

    /// From now on nothing may shrink, punch, write to or delete the
    /// archive.
    pub fn protect(&self) {
        self.whole.store(true, Ordering::Relaxed);
    }

    pub fn protected(&self) -> bool {
        self.whole.load(Ordering::Relaxed)
    }

    fn may_change(&self) -> Result<()> {
        if self.protected() {
            bail!(
                "refusing to modify {}: this extraction keeps the archive",
                self.primary().display()
            );
        }
        Ok(())
    }

    /// The first volume that has another name, if any. Shrinking a file
    /// shrinks it under every name it has, so extracting in place would
    /// empty a hard link that may be the only copy someone meant to keep.
    pub fn hard_linked(&self) -> Option<&Path> {
        self.parts
            .iter()
            .find(|p| platform::link_count(&p.path).is_ok_and(|n| n > 1))
            .map(|p| p.path.as_path())
    }

    pub fn primary(&self) -> &Path {
        &self.parts[0].path
    }

    pub fn parts(&self) -> &[Part] {
        &self.parts
    }

    pub fn record(&self) -> Vec<(PathBuf, u64)> {
        self.parts.iter().map(|p| (p.path.clone(), p.len)).collect()
    }

    /// The archive's original length.
    pub fn original_len(&self) -> u64 {
        self.parts.last().map_or(0, |p| p.start + p.len)
    }

    /// How much of the archive is still on disk, checking that what is left
    /// is an untouched prefix of the original.
    pub fn current_len(&self) -> Result<u64> {
        let mut end = 0;
        for (i, p) in self.parts.iter().enumerate() {
            let actual = match fs::metadata(&p.path) {
                Ok(m) => m.len(),
                Err(e) if e.kind() == io::ErrorKind::NotFound && i > 0 => 0,
                Err(e) => return Err(e).with_context(|| format!("reading {}", p.path.display())),
            };
            if actual > p.len {
                bail!(
                    "{} has grown since extraction started and will not be modified",
                    p.path.display()
                );
            }
            if actual == 0 && i > 0 {
                break;
            }
            if end != p.start {
                bail!(
                    "{} is missing a piece before {}",
                    self.primary().display(),
                    p.path.display()
                );
            }
            end = p.start + actual;
            if actual < p.len {
                break;
            }
        }
        Ok(end)
    }

    /// Shrinks the archive to its first `len` bytes: whole volumes past that
    /// point are deleted, the one it falls in is truncated.
    pub fn set_len(&self, len: u64) -> Result<()> {
        self.may_change()?;
        for (i, p) in self.parts.iter().enumerate().rev() {
            if p.start + p.len <= len {
                break;
            }
            if i == 0 {
                platform::set_len_now(&self.first, len)?;
            } else if p.start >= len {
                match fs::remove_file(&p.path) {
                    Err(e) if e.kind() != io::ErrorKind::NotFound => {
                        return Err(e).with_context(|| format!("deleting {}", p.path.display()));
                    }
                    _ => {}
                }
            } else {
                let f = OpenOptions::new().write(true).open(&p.path)?;
                if f.metadata()?.len() > len - p.start {
                    platform::set_len_now(&f, len - p.start)?;
                }
            }
        }
        Ok(())
    }

    /// Gives back the disk space of the bytes in `[from, to)` while every
    /// offset stays where it was; they read as zeros afterwards. Returns
    /// false if the filesystem can't. Filesystems free whole blocks only, so
    /// up to a block at each end may stay allocated until truncation.
    pub fn punch(&self, from: u64, to: u64) -> Result<bool> {
        self.may_change()?;
        for (i, p) in self.parts.iter().enumerate() {
            let (start, end) = (from.max(p.start), to.min(p.start + p.len));
            if start >= end {
                continue;
            }
            let (offset, len) = (start - p.start, end - start);
            let punched = if i == 0 {
                platform::punch_hole(&self.first, offset, len)
            } else {
                OpenOptio
```

### Core Architecture Module: `crates/core/src/archive/tar.rs`
```
//! An uncompressed tar is a run of header plus data records with nothing
//! shared between them, so every entry is a unit. There is no index; the
//! headers are read in one pass. On resume the same pass over what is left
//! stops at the truncation point, where the zeros read like the end of the
//! archive.

use std::io::{Cursor, Read, Seek, SeekFrom};
use std::path::Path;
use std::sync::Arc;

use ::tar::EntryType;
use anyhow::{Context, Result, anyhow, bail};

use super::storage::{Reader, Storage, Tail};
use super::{Codec, Format, Item, Kind, Opened, Sink, Stream, Unit, Worker, safe_path};
use crate::fsutil;

struct Entry {
    data_start: u64,
    size: u64,
    /// For symlinks: the target, which tar keeps in the header, not the data.
    target: Option<Vec<u8>>,
}

struct Tar {
    storage: Arc<Storage>,
    entries: Vec<Entry>,
}

pub fn open(storage: &Arc<Storage>, tail: Option<Arc<Tail>>) -> Result<Opened> {
    let resuming = tail.as_ref().map(|t| t.start);
    let mut archive = ::tar::Archive::new(storage.reader(tail));
    let mut units = Vec::new();
    let mut entries = Vec::new();
    let mut end = 0;

    for entry in archive
        .entries_with_seek()
        .context("reading the tar headers")?
    {
        let mut e = entry.context("reading the tar headers")?;
        // The unit starts where the previous entry ended, so any long-name
        // or pax records in between belong to it, and so does an entry that
        // is skipped.
        let start = end;
        end = e
            .size()
            .checked_next_multiple_of(512)
            .and_then(|n| n.checked_add(e.raw_file_position()))
            .ok_or_else(|| anyhow!("reading the tar headers: an entry size is invalid"))?;
        let Some((item, target)) = describe(&mut e)? else {
            continue;
        };
        units.push(Unit {
            start,
            key: entries.len(),
            items: vec![item],
            encrypted: false,
        });
        entries.push(Entry {
            data_start: e.raw_file_position(),
            size: e.size(),
            target,
        });
    }
    super::size_links(units.iter_mut().flat_map(|u: &mut Unit| &mut u.items));

    Ok(Opened {
        name: "tar",
        format: Box::new(Tar {
            storage: storage.clone(),
            entries,
        }),
        units,
        tail_start: resuming.unwrap_or(end),
    })
}

/// What a tar entry extracts to, and a symlink's target, which tar keeps in
/// the header rather than the data. `None` for entries that extract to
/// nothing: "./", and pax global headers, which carry defaults such as the
/// commit id `git archive` records. Shared with compressed tar, so both
/// refuse and accept exactly the same entries. A hard link's size is left
/// at 0 for [`super::size_links`] to fill in.
pub(super) fn describe<R: Read>(
    e: &mut ::tar::Entry<'_, R>,
) -> Result<Option<(Item, Option<Vec<u8>>)>> {
    let pax_mtime = pax_mtime(e);
    let header = e.header();
    let name = String::from_utf8_lossy(&e.path_bytes()).into_owned();
    let kind = match header.entry_type() {
        EntryType::Regular | EntryType::Continuous => Kind::File,
        EntryType::Directory => Kind::Dir,
        EntryType::Symlink => Kind::Symlink,
        EntryType::Link => {
            let target = e
                .link_name()?
                .map(|t| t.to_string_lossy().into_owned())
                .unwrap_or_default();
            Kind::HardLink(safe_path(&target).ok_or_else(|| {
                anyhow!(
                    "hard link '{name}' points outside the destination folder; extraction refused"
                )
            })?)
        }
        EntryType::XGlobalHeader => return Ok(None),
        EntryType::GNUSparse => {
            bail!("'{name}' is a sparse file, which is not supported")
        }
        other => bail!("'{name}' is a {other:?} entry, which cannot be created"),
    };
    let Some(path) = safe_path(&name) else {
        // "./" at the top of many tarballs names the output folder itself.
        if kind == Kind::Dir {
            return Ok(None);
        }
        bail!("'{name}' would be written outside the destination folder; extraction refused");
    };
    let target = match kind {
        Kind::Symlink => Some(
            e.link_name_bytes()
                .map(|b| b.into_owned())
                .unwrap_or_default(),
        ),
        _ => None,
    };
    let size = match &kind {
        Kind::File => e.size(),
        Kind::Symlink => target.as_ref().map_or(0, |t| t.len() as u64),
        Kind::HardLink(_) | Kind::Dir => 0,
    };
    // GNU tar writes times before 1970 as negative base-256 numbers, which
    // the tar crate hands back in two's complement.
    let mtime = pax_mtime
        .or_else(|| header.mtime().ok().map(|s| s as i64))
        .and_then(fsutil::from_epoch_secs);
    let mode = header.mode().ok();
    Ok(Some((
        Item {
            path,
            size,
            kind,
            mode,
            mtime,
        },
        target,
    )))
}

/// The pax `mtime` record, in whole seconds rounded down. Pax archives keep
/// a time the header field can't hold (before 1970, after 2242) only there.
fn pax_mtime<R: Read>(e: &mut ::tar::Entry<'_, R>) -> Option<i64> {
    let extensions = e.pax_extensions().ok()??;
    let value = extensions
        .filter_map(|x| x.ok())
        .find(|x| x.key_bytes() == b"mtime")?
        .value()
        .ok()?
        .parse::<f64>()
        .ok()?;
    value.is_finite().then(|| value.floor() as i64)
}

impl Format for Tar {
    fn worker(&self, _threads: u32) -> Result<Box<dyn Worker + '_>> {
        Ok(Box::new(TarWorker {
            fmt: self,
            reader: self.storage.reader(None),
        }))
    }

    fn stream(&self, unit: &Unit) -> Result<Option<Stream>> {
        let entry = &self.entries[unit.key];
        if unit.items[0].kind != Kind::File {
            return Ok(None);
        }
        Ok(Some(Stream {
            data_start: entry.data_start,
            packed: entry.size,
            codec: Codec::Stored,
            crc: None,
        }))
    }
}

struct TarWorker<'a> {
    fmt: &'a Tar,
    reader: Reader,
}

impl Worker for TarWorker<'_> {
    fn extract(&mut self, unit: &Unit, sink: &mut dyn Sink) -> Result<()> {
        let entry = &self.fmt.entries[unit.key];
        let item = &unit.items[0];
        if let Some(target) = &entry.target {
            return sink.item(item, &mut Cursor::new(target));
        }
        if !matches!(item.kind, Kind::File) {
            return sink.item(item, &mut std::io::empty());
        }
        self.reader.seek(SeekFrom::Start(entry.data_start))?;
        sink.item(item, &mut (&mut self.reader).take(entry.size))
    }
}

/// What ends a restored tar. Hard links whose targets are still in the
/// archive get their entries back, since the originals were cut off with the
/// extracted part and the link can't be made before its target exists. Then
/// the two zero blocks that mark the end.
pub fn closing(hard_links: &[(&Path, &Path)]) -> Result<Vec<u8>> {
    let mut b = ::tar::Builder::new(Vec::new());
    for (path, target) in hard_links {
        let mut h = ::tar::Header::new_gnu();
        h.set_entry_type(EntryType::Link);
        h.set_size(0);
        h.set_mode(0o644);
        b.append_link(&mut h, path, target)
            .with_context(|| format!("writing the tar entry for '{}'", path.display()))?;
    }
    Ok(b.into_inner()?)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #237** (2026-12-06): **GUI: the space panel stays stale after a run stops with no space**
  *Symptoms*: The main window's runner callback does not set the plan from the task, and the panel marks itself stale only for done or failed phases. After `Update::NoSpace` the panel still shows the old plan, typically "Sufficient disk space", next to the footer's "Insufficient disk space". Direction: set the plan in the callback like the task window does, and mark the panel stale for `no_space` too. Pointers: `crates/gui/src/main_window.rs` (the Runner install callback), `crates/gui/ui/main-window.slint` (`SpacePanel stale`). 
  **Post-Mortem & Fix Analysis**:
  > Working on this. The fix will come in its own pull request with a regression test, and that pull request will close this.

- **Issue #236** (2026-12-06): **GUI: two instances share settings.json.tmp and can lose every setting**
  *Symptoms*: Saves write a fixed `settings.json.tmp` beside `settings.json` and rename it over. Two app instances can interleave: one can rename the other's half-written temp file into place, and the next load falls back to defaults. The whole struct is saved, so the last writer also reverts the other instance's changes. Direction: a per-process temp name and a merge or a lock. Pointer: `crates/gui/src/settings.rs` (`save_to`, `save`). 
  **Post-Mortem & Fix Analysis**:
  > Working on this. The fix will come in its own pull request with a regression test, and that pull request will close this.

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

### Incident Patch 1: `c506ccef` (2026-12-06)
**Commit Message**: fix(core): refuse a damaged journal instead of trusting its numbers (#216)

A journal is parsed before anything proves where it came from, so its
fields are attacker's choice for anyone who can put one next to an
archive:

- the window's hex decoder sliced the string by byte, which panics on a
  multi-byte character cut in half, in release too;
- a resume point naming a u64::MAX file panicked while rounding it to
  the next block, and one claiming more bytes written than the entry
  holds wrapped the remaining size;
- the saved tail was read whole before any bound, and its part lengths
  and end offset were added unchecked.

Each is now a refusal with a message: hex is decoded by bytes, sizes use
checked arithmetic, and the tail must fit the same 1 GB bound the ZIP
index has.

**File**: `crates/cli/tests/journal.rs` (modified, +20/-0)
```diff
@@ -503,3 +503,23 @@ fn a_crash_while_cleaning_up_takes_the_journal_first() {
         "the tail is never read again once the journal is gone"
     );
 }
+
+/// A saved tail past what any index can hold is refused before it is read:
+/// journals are read before anything proves where they came from, and
+/// loading a huge one would take the memory first. The bound is the same
+/// the engine keeps, so the test lowers it through the engine's knob
+/// instead of writing a gigabyte.
+#[test]
+fn a_tail_past_the_index_bound_is_refused_unread() {
+    let tmp = TempDir::new().unwrap();
+    let archive = zip_of(tmp.path(), "game.zip", &files());
+    let out = tmp.path().join("out");
+    assert!(!extract(&archive, &out, &crash()).status.success());
+    let [journal, tail] = side_files(&archive);
+
+    let run = extract(&archive, &out, &[("HATCHZIP_MAX_TAIL", "16")]);
+    let stderr = String::from_utf8_lossy(&run.stderr);
+    assert!(!run.status.success());
+    assert!(stderr.contains("larger than any saved index"), "{stderr}");
+    assert!(journal.exists() && tail.exists(), "nothing was removed");
+}
```

**File**: `crates/cli/tests/targz.rs` (modified, +36/-0)
```diff
@@ -1200,3 +1200,39 @@ fn points_closer_than_a_block_still_free_space() {
         "only {freed} bytes freed of {before}; points 50 KiB apart inside a 64 KiB punch unit freed nothing"
     );
 }
+
+/// A journal whose stream point names a file too large to pad is refused
+/// with an error. Sizing the padding panicked on it, and a journal is
+/// read before anything proves where it came from.
+#[test]
+fn a_journal_pointing_at_an_impossible_file_size_is_refused() {
+    let tmp = TempDir::new().unwrap();
+    let files = files();
+    let archive = build(tmp.path(), &files);
+    let out = tmp.path().join("out");
+    let crashed = extract(
+        &archive,
+        &out,
+        &stream_env(&[
+            ("HATCHZIP_CRASH_AT", "stream-after-journal"),
+            ("HATCHZIP_CRASH_AFTER", "2"),
+        ]),
+    );
+    assert!(!crashed.status.success());
+
+    let saved = side_files(&archive)[0].clone();
+    let mut j = journal(&archive);
+    let at = &mut j["resume"]["stream"]["at"];
+    assert!(
+        at.get("file").is_some(),
+        "the fixture's points must fall inside a file: {at}"
+    );
+    at["file"]["size"] = serde_json::json!(u64::MAX);
+    fs::write(&saved, serde_json::to_vec(&j).unwrap()).unwrap();
+
+    let run = extract(&archive, &out, &[]);
+    assert!(!run.status.success());
+    let stderr = String::from_utf8_lossy(&run.stderr);
+    assert!(stderr.contains("too large to pad"), "{stderr}");
+    assert!(stderr.contains("will not be modified"), "{stderr}");
+}
```

**File**: `crates/core/src/archive/tarbz2.rs` (modified, +5/-1)
```diff
@@ -185,7 +185,11 @@ pub fn open(storage: &Arc<Storage>, from: Option<&Resume>) -> Result<Opened> {
         .unwrap_or_default()
         .to_string_lossy()
         .into_owned();
-    storage.expect_reads(storage.original_len() - from.map_or(0, |r| r.bit / 8));
+    storage.expect_reads(
+        storage
+            .original_len()
+            .saturating_sub(from.map_or(0, |r| r.bit / 8)),
+    );
     let (items, profile) = super::scan(&solid, from)
         .map_err(|e| anyhow::Error::new(super::Damaged(e)))
         .with_context(|| format!("checking {name} (nothing was changed)"))?;
```

**File**: `crates/core/src/archive/targz.rs` (modified, +42/-6)
```diff
@@ -592,7 +592,12 @@ pub(super) fn resumed_state(s: &StreamPoint, written: u64) -> Result<(State, Opt
                 item: item.clone(),
                 data_start: *data_start,
                 left: size - written,
-                pad: size.next_multiple_of(512) - size,
+                pad: size.checked_next_multiple_of(512).ok_or_else(|| {
+                    anyhow!(
+                        "the journal's resume point names a file too large to pad; the \
+                             archive will not be modified"
+                    )
+                })? - size,
             };
             (state, Some((item, written)))
         }
@@ -688,7 +693,11 @@ pub fn open(storage: &Arc<Storage>, from: Option<&Resume>) -> Result<Opened> {
         .unwrap_or_default()
         .to_string_lossy()
         .into_owned();
-    storage.expect_reads(storage.original_len() - from.map_or(0, |r| r.bit / 8));
+    storage.expect_reads(
+        storage
+            .original_len()
+            .saturating_sub(from.map_or(0, |r| r.bit / 8)),
+    );
     let (items, profile) = super::scan(&solid, from)
         .map_err(|e| anyhow::Error::new(super::Damaged(e)))
         .with_context(|| format!("checking {name} (nothing was changed)"))?;
@@ -806,12 +815,19 @@ mod hex {
 
     pub fn deserialize<'de, D: Deserializer<'de>>(d: D) -> Result<Vec<u8>, D::Error> {
         let s = String::deserialize(d)?;
-        if !s.len().is_multiple_of(2) {
+        let b = s.as_bytes();
+        if !b.len().is_multiple_of(2) {
             return Err(D::Error::custom("odd-length hex string"));
         }
-        (0..s.len())
-            .step_by(2)
-            .map(|i| u8::from_str_radix(&s[i..i + 2], 16).map_err(D::Error::custom))
+        b.chunks(2)
+            .map(|pair| {
+                let high = (pair[0] as char).to_digit(16);
+                let low = (pair[1] as char).to_digit(16);
+                match (high, low) {
+                    (Some(h), Some(l)) => Ok((h * 16 + l) as u8),
+                    _ => Err(D::Error::custom("a hex string holds 0-9 and a-f")),
+                }
+            })
             .collect()
     }
 }
@@ -820,6 +836,26 @@ mod hex {
 mod tests {
     use super::*;
 
+    /// A window string that cuts a multi-byte character in half is refused
+    /// with an error. Slicing by byte index panicked, and a journal is
+    /// parsed before anything proves where it came from, so anyone who can
+    /// put one next to an archive chose the crash.
+    #[test]
+    fn a_window_that_cuts_a_character_is_refused() {
+        #[derive(Debug, serde::Deserialize)]
+        struct Window {
+            #[serde(with = "super::hex")]
+            window: Vec<u8>,
+        }
+        let err = serde_json::from_str::<Window>(r#"{"window":"a€"}"#);
+        assert!(err.is_err(), "a cut character was decoded: {err:?}");
+        let err = serde_json::from_str::<Window>(r#"{"window":"zz"}"#);
+        assert!(err.is_err(), "non-hex digits were decoded: {err:?}");
+        // The ordinary form still round-trips.
+        let w: Window = serde_json::from_str(r#"{"window":"00ff10"}"#).unwrap();
+        assert_eq!(w.window, [0x00, 0xff, 0x10]);
+    }
+
     /// 0.1.8 reads this journal structure and has no defaults for the gzip
     /// fields, so a point must write them even at their defaults. Only the
     /// fields added after it may stay out.
```

**File**: `crates/core/src/archive/tarxz.rs` (modified, +5/-1)
```diff
@@ -237,7 +237,11 @@ pub fn open(storage: &Arc<Storage>, from: Option<&Resume>) -> Result<Opened> {
         .unwrap_or_default()
         .to_string_lossy()
         .into_owned();
-    storage.expect_reads(storage.original_len() - from.map_or(0, |r| r.bit / 8));
+    storage.expect_reads(
+        storage
+            .original_len()
+            .saturating_sub(from.map_or(0, |r| r.bit / 8)),
+    );
     let read = (|| -> Result<(Solid, Vec<Item>, Profile)> {
         let solid = Solid::new(storage.clone(), from)?;
         let (items, profile) = super::scan(&solid, from)?;
```

**File**: `crates/core/src/archive/tarzst.rs` (modified, +5/-1)
```diff
@@ -370,7 +370,11 @@ pub fn open(storage: &Arc<Storage>, from: Option<&Resume>) -> Result<Opened> {
         .unwrap_or_default()
         .to_string_lossy()
         .into_owned();
-    storage.expect_reads(storage.original_len() - from.map_or(0, |r| r.bit / 8));
+    storage.expect_reads(
+        storage
+            .original_len()
+            .saturating_sub(from.map_or(0, |r| r.bit / 8)),
+    );
     let read = (|| -> Result<(Solid, Vec<Item>, Profile)> {
         let solid = Solid::new(storage.clone(), from)?;
         let (items, profile) = super::scan(&solid, from)?;
```

**File**: `crates/core/src/engine.rs` (modified, +22/-8)
```diff
@@ -92,8 +92,9 @@ fn always_stream() -> bool {
 const MAX_TOTAL_SIZE: u64 = 1 << 62;
 
 /// The most an archive may hold after its last unit: the index and whatever
-/// else is saved before the extraction starts.
-fn max_tail() -> u64 {
+/// else is saved before the extraction starts. Journals use it too, so a
+/// saved tail larger than any index is refused before it is read.
+pub(crate) fn max_tail() -> u64 {
     test_knob("HATCHZIP_MAX_TAIL").map_or(1_000_000_000, u64::from)
 }
 
@@ -371,8 +372,10 @@ fn first_not_apart<'a>(
 }
 
 /// The tail is read into memory when the extraction begins and stays there
-/// until it ends. An index is nowhere near [`max_tail`], so a fresh
-/// extraction of an archive that holds more after its last unit is refused.
+/// until it ends. An index is nowhere near [`max_tail`], so a new
+/// extraction of an archive that holds more after its last unit is refused,
+/// and a journal checks its saved tail against the same bound before
+/// reading it.
 pub(crate) fn check_tail(len: u64, tail_start: u64) -> Result<()> {
     if len.saturating_sub(tail_start) > max_tail() {
         bail!(
@@ -635,8 +638,10 @@ impl Job {
         let storage = Arc::new(storage);
         let opened = archive::open(&storage, None, password)?;
         let top = storage.original_len();
-        // A run that already began has the tail loaded, so only a new one
-        // is refused.
+        // The tail is read into memory when the extraction begins and stays
+        // there until it ends. An index is nowhere near this big. A run
+        // that already began is refused at its journal, which checks the
+        // saved tail against the same bound before reading it.
         check_tail(top, opened.tail_start)?;
         Self::build(storage, opened, top)
     }
@@ -2585,7 +2590,14 @@ impl Run<'_> {
         let step = stream_step();
         let mut punching = self.job.punch_support();
         let what = format!("'{}'", item.path.display());
-        self.ensure_room(out, &what, item.size - written, punching)?;
+        let left = item.size.checked_sub(written).ok_or_else(|| {
+            anyhow!(
+                "the journal records more of '{}' written than the archive holds. The archive \
+                 will not be modified",
+                item.path.display()
+            )
+        })?;
+        self.ensure_room(out, &what, left, punching)?;
 
         let mut buf = vec![0; BUF_SIZE];
         loop {
@@ -2885,7 +2897,9 @@ impl Run<'_> {
                     let f = open
                         .take()
                         .ok_or_else(|| anyhow!("the tar stream ends a file it never began"))?;
-                    let pad = f.item.size.next_multiple_of(4096) - f.item.size;
+                    let pad = f.item.size.checked_next_multiple_of(4096).ok_or_else(|| {
+                        anyhow!("'{}' has a size HatchZip cannot pad", f.item.path.display())
+                    })? - f.item.size;
                     let path = f.item.path.clone();
                     let parent = f.dest.parent().map(Path::to_path_buf);
                     let whole = f.unread(false);
```

**File**: `crates/core/src/journal.rs` (modified, +25/-3)
```diff
@@ -656,11 +656,29 @@ impl Journal {
             journal.skip_damaged,
         );
         journal.check_bound(paths)?;
+        // A file past what a saved index can hold is not one HatchZip
+        // wrote, and reading it whole would take the memory before any
+        // check could run: journals are read before their owner is.
+        let tail_size = fs::metadata(&paths.tail)
+            .with_context(|| format!("reading {}", paths.tail.display()))?
+            .len();
+        if tail_size > crate::engine::max_tail() {
+            bail!(
+                "{} is larger than any saved index HatchZip writes, so it does not belong to \
+                 {}. Nothing was modified",
+                paths.tail.display(),
+                paths.archive.display()
+            );
+        }
         let tail =
             fs::read(&paths.tail).with_context(|| format!("reading {}", paths.tail.display()))?;
-        let len: u64 = journal.parts.iter().map(|(_, l)| l).sum();
+        let len = journal
+            .parts
+            .iter()
+            .try_fold(0u64, |sum, (_, l)| sum.checked_add(*l))
+            .ok_or_else(|| anyhow!("{} is damaged", paths.journal.display()))?;
         if crc32fast::hash(&tail) != journal.tail_crc
-            || journal.tail_start + tail.len() as u64 != len
+            || journal.tail_start.checked_add(tail.len() as u64) != Some(len)
         {
             bail!("{} does not match its journal", paths.tail.display());
         }
@@ -742,7 +760,11 @@ impl Journal {
             }
         }
         // Restore only ever saves bytes it overwrites inside the archive.
-        let len: u64 = self.parts.iter().map(|(_, l)| l).sum();
+        let len = self
+            .parts
+            .iter()
+            .try_fold(0u64, |sum, (_, l)| sum.checked_add(*l))
+            .ok_or_else(|| anyhow!("{} is damaged", paths.journal.display()))?;
         let within = |(at, bytes): &(u64, Vec<u8>)| {
             at.checked_add(bytes.len() as u64)
                 .is_some_and(|end| end <= len)
```

---

### Incident Patch 2: `9864f94d` (2026-12-06)
**Commit Message**: fix(gui): merge settings saves from separate instances (#245)

Two instances shared one settings.json.tmp and each wrote the whole struct, so one could rename the other's half-written file over the settings and the last writer reverted the other's choices. Saves now use a temp name unique per process and save, take a lock file while reading and replacing, and merge only the keys the change touched into what is on disk.

**File**: `crates/gui/src/main_window.rs` (modified, +2/-1)
```diff
@@ -1026,9 +1026,10 @@ impl App {
 
     fn change_settings(&self, f: impl FnOnce(&mut Settings)) {
         let mut settings = self.settings.borrow_mut();
+        let before = settings.clone();
         f(&mut settings);
         if let Some(file) = &self.settings_file {
-            settings.save(file);
+            settings.save(&before, file);
         }
     }
 
```

**File**: `crates/gui/src/settings.rs` (modified, +206/-17)
```diff
@@ -2,18 +2,62 @@
 //! never an error: the app starts with the defaults and overwrites it on the
 //! next change.
 
+use std::ffi::OsStr;
 use std::path::{Path, PathBuf};
 use std::sync::OnceLock;
+use std::sync::atomic::{AtomicU64, Ordering};
 use std::sync::mpsc::{Sender, channel};
 
 use anyhow::{Context, Result};
 use serde::de::DeserializeOwned;
 use serde::{Deserialize, Deserializer, Serialize};
+use serde_json::{Map, Value};
 
 use crate::platform;
 
 pub const DEFAULT_KEEP_FREE: u64 = 2_000_000_000;
 
+/// Names the next temporary file. The process id alone repeats after a
+/// crash, and two saves on one process must not share a name either.
+static NEXT_TMP: AtomicU64 = AtomicU64::new(0);
+
+/// `settings.json.lock`, `settings.json.<pid>.<n>.tmp` and so on.
+fn beside(path: &Path, suffix: &str) -> PathBuf {
+    let mut name = path
+        .file_name()
+        .unwrap_or_else(|| OsStr::new("settings.json"))
+        .to_os_string();
+    name.push(suffix);
+    path.with_file_name(name)
+}
+
+fn read_object(path: &Path) -> Option<Map<String, Value>> {
+    let bytes = std::fs::read(path).ok()?;
+    match serde_json::from_slice(&bytes).ok()? {
+        Value::Object(object) => Some(object),
+        _ => None,
+    }
+}
+
+/// Writes the keys that changed between `before` and `new` into the object
+/// another instance may have written meanwhile, and leaves the rest alone.
+fn merge(before: &Map<String, Value>, new: &Map<String, Value>, disk: &mut Map<String, Value>) {
+    for (key, value) in new {
+        // A key this instance changed is its to write. Everything else on
+        // disk may be newer than this instance.
+        if before.get(key) != Some(value) {
+            disk.insert(key.clone(), value.clone());
+        }
+    }
+    for key in before.keys() {
+        // `language` and `destination_folder` vanish when set back to none,
+        // so dropping one is a change like any other.
+        if !new.contains_key(key) {
+            disk.remove(key);
+        }
+    }
+}
+
 /// Light or dark, for every window.
 #[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize)]
 #[serde(rename_all = "snake_case")]
@@ -178,57 +222,115 @@ impl Settings {
             .unwrap_or_default()
     }
 
-    pub fn save_to(&self, path: &Path) -> Result<()> {
+    /// Saves this state, merging the keys that changed since `before` into
+    /// the file on disk. Another instance may have written the keys this one
+    /// did not touch, so those stay as they are.
+    pub fn save_to(&self, before: &Settings, path: &Path) -> Result<()> {
         if let Some(dir) = path.parent() {
             std::fs::create_dir_all(dir).with_context(|| format!("creating {}", dir.display()))?;
         }
-        // Written aside and renamed over, so a crash never leaves half a file.
-        let tmp = path.with_extension("json.tmp");
-        let json = serde_json::to_vec_pretty(self)?;
-        std::fs::write(&tmp, json).with_context(|| format!("writing {}", tmp.display()))?;
+        // Two instances read, merge and write the same file. The lock keeps
+        // one from replacing a file the other has not read yet, and it stays
+        // on disk: deleting it would race the next instance opening it.
+        let lock_path = beside(path, ".lock");
+        let lock = std::fs::OpenOptions::new()
+            .read(true)
+            .write(true)
+            .create(true)
+            .truncate(false)
+            .open(&lock_path)
+            .with_context(|| format!("opening {}", lock_path.display()))?;
+        lock.lock()
+            .with_context(|| format!("locking {}", lock_path.display()))?;
+
+        let before = serde_json::to_value(before)?;
+        let new = serde_json::to_value(self)?;
+        let before = before
+            .as_object()
+            .expect("a Settings always serializes as a JSON object");
+        let new_object = new
+            .as_object()
+            .expect("a Settings always serializes as a JSON object");
+        // A missing or broken file is replaced whole; there is nothing worth
+        // keeping in it.
+        let mut disk = read_object(path).unwrap_or_else(|| new_object.clone());
+        merge(before, new_object, &mut disk);
+
+        let json = serde_json::to_vec_pretty(&Value::Object(disk))?;
+        // Unique per process and save: a fixed name lets one instance rename
+        // another's half-written file into place.
+        let tmp = beside(
+            path,
+            &format!(
+                ".{}.{}.tmp",
+                std::process::id(),
+                NEXT_TMP.fetch_add(1, Ordering::Relaxed)
+            ),
+        );
+        if let Err(e) = std::fs::write(&tmp, json) {
+            let _ = std::fs::remove_file(&tmp);
+            return Err(e).with_context(|| format!("writing {}", tmp.display()));
+        }
         // Windows refuses to replace a file another program has open, and a
         // virus scanner 
```

---

### Incident Patch 3: `526c2ba9` (2026-12-06)
**Commit Message**: fix(core): patch the 7z start header before appending the restored index (#251)

* fix(core): patch the 7z start header before appending the restored index

A restored 7z gets its new header from sevenz-rust2, which can pack it
larger than the header 7-Zip wrote. The archive then ends up longer than
it started, and patching the start header afterwards went through
write_at, which refuses a file that has grown, so the restore failed with
"has grown since extraction started". Seen on a 4.7 GB 7z made by 7-Zip
where the new header came out 69 bytes larger.

The start header is now patched first, while the archive is still no
longer than it was. Undo is unchanged: the old bytes are saved in the
journal before either write.

* docs(core): restore patches the 7z start header before the append

**File**: `crates/cli/tests/restore.rs` (modified, +25/-0)
```diff
@@ -659,6 +659,31 @@ fn restores_a_split_7z() {
     check_with_7z(&first, &listing);
 }
 
+// Made by 7-Zip, whose header packs smaller than the one restore writes back.
+#[test]
+fn restores_a_7z_whose_new_header_is_larger_than_the_old() {
+    let tmp = TempDir::new().unwrap();
+    let src = Path::new(env!("CARGO_MANIFEST_DIR")).join("tests/fixtures/restore/grows.7z");
+    let archive = tmp.path().join("game.7z");
+    fs::copy(&src, &archive).unwrap();
+    let original = read_7z(fs::read(&archive).unwrap());
+    let size = fs::metadata(&archive).unwrap().len();
+    let out = tmp.path().join("out");
+
+    crash_extract(&archive, &out, "after-journal", 0);
+    assert_ok(&restore(&archive, &[]));
+    assert_side_files_gone(&archive);
+    assert!(fs::metadata(&archive).unwrap().len() > size);
+
+    let listing = read_7z(fs::read(&archive).unwrap());
+    assert_split_between(&out, &listing, &original.files);
+    check_with_7z(&archive, &listing);
+
+    assert_ok(&extract(&archive, &out, &[]));
+    assert_tree(&out, &original.files);
+    assert_consumed(&archive);
+}
+
 type Build = fn(&Path, &Files) -> PathBuf;
 
 #[test]
```

**File**: `crates/core/src/restore.rs` (modified, +13/-9)
```diff
@@ -16,16 +16,19 @@
 //! 3. Delete output files of batches that were never committed, as a resume
 //!    does: those entries are still in the archive. Make the links the
 //!    journal holds for entries already cut off.
-//! 4. Save the journal with `restoring` set to the bytes step 6 overwrites.
+//! 4. Save the journal with `restoring` set to the bytes step 5 overwrites.
 //!    From here on, any HatchZip run that finds the journal first cuts the
 //!    archive back to `committed_len` and puts those bytes back.
-//! 5. Append the new index at `committed_len` and flush it. A native split
+//! 5. Overwrite what has to change below `committed_len` (only the 7z start
+//!    header) and flush it. This comes before the append: a new index can be
+//!    larger than the one extraction cut off, and once the archive is longer
+//!    than it started, a write below its end is refused as a sign that
+//!    another program changed it.
+//! 6. Append the new index at `committed_len` and flush it. A native split
 //!    ZIP whose `.zip` is gone gets a new `.zip` holding only the index
 //!    instead, created where nothing is, as the disk after the last one
 //!    left; undoing that is deleting it, as for any part past
 //!    `committed_len`.
-//! 6. Overwrite what has to change below it (only the 7z start header) and
-//!    flush it.
 //! 7. Open the result as a fresh archive with the same parsers extraction
 //!    uses, and check it lists exactly the entries left. If not, undo.
 //! 8. If the extraction replaced files, move them back to the paths step 3
@@ -235,6 +238,12 @@ pub fn restore(archive: &Path, output: Option<&Path>) -> Result<Restored> {
         journal.restoring = Some(undo);
         journal.save(&paths)?;
 
+        // Patched before the append, which can leave the archive longer than write_at allows.
+        for (at, bytes) in &index.patches {
+            job.storage
+                .write_at(*at, bytes)
+                .context("writing the new index")?;
+        }
         let written = match &new_last {
             Some(last) => match write_new_part(last, &index.append) {
                 // Another program put a file there after the check above.
@@ -261,11 +270,6 @@ pub fn restore(archive: &Path, output: Option<&Path>) -> Result<Restored> {
         };
         written.context("writing the new index")?;
         engine::crash_point("restore-appended");
-        for (at, bytes) in &index.patches {
-            job.storage
-                .write_at(*at, bytes)
-                .context("writing the new index")?;
-        }
         engine::crash_point("restore-written");
 
         let found = reopen(&primary);
```

#### Recent Merged Pull Requests:
- **PR #262** (2026-12-06): docs(core): put the rename flush doc comments back on their functions (@xevrion)
- **PR #261** (2026-12-06): fix(core): keep the archive's resolved path in its profile record (@xevrion)
- **PR #260** (2026-12-06): fix(core): read file flags as 32 bits so the check builds on 32-bit ARM (@Xnick417x)
- **PR #257** (2026-12-06): fix(gui): show the no-space plan without clearing the measured one (@011010)
- **PR #256** (2026-12-06): fix(core): stop a link copy when a leftover part can't be removed (@xevrion)
- **PR #255** (2026-12-06): fix(core): refuse shared pack-restore journals in restore (@samyyy2311)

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

## X. core): refuse a damaged journal instead of trusting its numbers

**RULE**:
When implementing operations in `crates/cli/tests/journal.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c506ccef`: core): refuse a damaged journal instead of trusting its numbers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/cli/tests/journal.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

/// A saved tail past what any index can hold is refused before it is read:
/// journals are read before anything proves where they came from, and
/// loading a huge one would take the memory first. The bound is the same
/// the engine keeps, so the test lowers it through the engine's knob
/// instead of writing a gigabyte.
#[test]
fn a_tail_past_the_index_bound_is_refused_unread() {
    let tmp = TempDir::new().unwrap();
    let archive = zip_of(tmp.path(), "game.zip", &files());
    let out = tmp.path().join("out");
    assert!(!extract(&archive, &out, &crash()).status.success());
    let [journal, tail] = side_files(&archive);

    let run = extract(&archive, &out, &[("HATCHZIP_MAX_TAIL", "16")]);
    let stderr = String::from_utf8_lossy(&run.stderr);
    assert!(!run.status.success());
    assert!(stderr.contains("larger than any saved index"), "{stderr}");
    assert!(journal.exists() && tail.exists(), "nothing was removed");
}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c506ccef` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
