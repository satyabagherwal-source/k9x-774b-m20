# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T11:33:59.898Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T11:33:59.898Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), B (Product Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `b1adeb15`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T11:33:48.102Z  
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
> **Harvest Timestamp**: 2026-12-10T11:33:48.096Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 3600 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/src/archive/bound_volume.rs`
```
use std::fs::File;
use std::io;
use std::sync::OnceLock;

use serde::{Deserialize, Serialize};
use sha2::{Digest, Sha256};

use crate::platform;

const PREFIX_LEN: usize = 64;
const SAMPLE_LEN: usize = 64 * 1024;

#[derive(Clone, PartialEq, Eq, Serialize, Deserialize)]
struct Fingerprint {
    len: usize,
    sha256: [u8; 32],
}

/// The prefix survives truncation. Longer fingerprints also let a new run
/// recognize that prefix after the filesystem gives the volume a new ID.
#[derive(Clone, Serialize, Deserialize)]
pub(crate) struct VolumeBinding {
    id: platform::FileId,
    prefix: Vec<u8>,
    fingerprints: Vec<Fingerprint>,
    #[serde(skip)]
    checked_id: OnceLock<platform::FileId>,
}

impl PartialEq for VolumeBinding {
    fn eq(&self, other: &Self) -> bool {
        self.id == other.id
            && self.prefix == other.prefix
            && self.fingerprints == other.fingerprints
    }
}

impl Eq for VolumeBinding {}

impl VolumeBinding {
    pub(crate) fn capture(file: &File) -> io::Result<Self> {
        let len = file.metadata()?.len();
        if len == 0 {
            return Err(io::Error::other("the original volume is empty"));
        }
        check_link_count(file)?;
        let mut sample = vec![0; len.min(SAMPLE_LEN as u64) as usize];
        read_into(file, &mut sample)?;
        let prefix = sample[..sample.len().min(PREFIX_LEN)].to_vec();
        let mut fingerprints = Vec::new();
        let mut sha = Sha256::new();
        let mut covered = 0;
        for end in std::iter::successors(Some(PREFIX_LEN * 2), |n| Some(n * 2))
            .take_while(|&n| n < sample.len())
            .chain(std::iter::once(sample.len()))
        {
            sha.update(&sample[covered..end]);
            fingerprints.push(Fingerprint {
                len: end,
                sha256: sha.clone().finalize().into(),
            });
            covered = end;
        }
        Ok(Self {
            id: platform::file_id(file)?,
            prefix,
            fingerprints,
            checked_id: OnceLock::new(),
        })
    }

    /// During restore only bytes below the append point are original.
    pub(crate) fn matches(&self, file: &File, unchanged: u64) -> io::Result<bool> {
        let available = file.metadata()?.len().min(unchanged);
        if available == 0 || !(1..=PREFIX_LEN).contains(&self.prefix.len()) {
            return Ok(false);
        }
        let mut prefix = [0; PREFIX_LEN];
        let count = available.min(self.prefix.len() as u64) as usize;
        read_into(file, &mut prefix[..count])?;
        if !self.prefix.starts_with(&prefix[..count]) {
            return Ok(false);
        }
        if self.fingerprints.is_empty() || !self.check_fingerprint(file, available)? {
            return Ok(false);
        }
        check_link_count(file)?;
        Ok(true)
    }

    fn check_fingerprint(&self, file: &File, available: u64) -> io::Result<bool> {
        let id = platform::file_id(file)?;
        if self.checked_id.get() == Some(&id) {
            return Ok(true);
        }
        // Truncation can leave a shorter prefix than the original sample.
        // Check the longest fingerprint that still fits. Smaller prefixes
        // than the first checkpoint are checked against their recorded bytes.
        if let Some(sample) = self
            .fingerprints
            .iter()
            .rev()
            .find(|sample| sample.len as u64 <= available)
        {
            let mut bytes = vec![0; sample.len];
            read_into(file, &mut bytes)?;
            if <[u8; 32]>::from(Sha256::digest(&bytes)) != sample.sha256 {
                return Ok(false);
            }
            let _ = self.checked_id.set(id);
        }
        Ok(true)
    }
}

/// A kept volume never shrinks, so both ends remain available. Small
/// volumes are hashed in full and large ones require only bounded reads.
pub(crate) fn kept_sample(file: &File, len: u64) -> io::Result<[u8; 32]> {
    if file.metadata()?.len() != len {
        return Err(io::Error::other("the original volume length changed"));
    }
    let prefix = len.min(SAMPLE_LEN as u64) as usize;
    let suffix = (len - prefix as u64).min(SAMPLE_LEN as u64) as usize;
    let mut bytes = vec![0; prefix];
    read_into(file, &mut bytes)?;
    let mut digest = Sha256::new();
    digest.update(&bytes);
    platform::read_exact_at(file, &mut bytes[..suffix], len - suffix as u64)?;
    digest.update(&bytes[..suffix]);
    Ok(digest.finalize().into())
}

fn check_link_count(file: &File) -> io::Result<()> {
    if platform::file_link_count(file)? != 1 {
        return Err(io::Error::other("the archive volume has another hard link"));
    }
    Ok(())
}

/// Positional, because the first volume's handle is shared with the
/// archive's readers.
fn read_into(file: &File, bytes: &mut [u8]) -> io::Result<()> {
    platform::read_exact_at(file, bytes, 0)
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::io::{Seek, SeekFrom, Write};

    #[test]
    fn checks_only_the_recorded_bytes_that_survived_a_cut() {
        let named = tempfile::NamedTempFile::new().unwrap();
        let mut file = named.as_file();
        file.write_all(&[1; 80]).unwrap();
        let binding = VolumeBinding::capture(file).unwrap();
        file.set_len(17).unwrap();
        assert!(binding.matches(file, u64::MAX).unwrap());

        file.seek(SeekFrom::End(0)).unwrap();
        file.write_all(&[2; 70]).unwrap();
        assert!(binding.matches(file, 17).unwrap());
        let reopened: VolumeBinding =
            serde_json::from_slice(&serde_json::to_vec(&binding).unwrap()).unwrap();
        assert!(!reopened.matches(file, u64::MAX).unwrap());

        file.seek(SeekFrom::Start(0)).unwrap();
        file.write_all(&[3]).unwrap();
        assert!(!binding.matches(file, 17).unwrap());
    }

    #[test]
    fn verifies_a_copied_volume_and_checks_beyond_the_small_prefix() {
        let original = tempfile::NamedTempFile::new().unwrap();
        let mut source = original.as_file();
        let mut data = vec![b'a'; SAMPLE_LEN];
        source.write_all(&data).unwrap();
        let binding = VolumeBinding::capture(source).unwrap();

        let copy = tempfile::NamedTempFile::new().unwrap();
        let mut destination = copy.as_file();
        assert_ne!(
            platform::file_id(source).unwrap(),
            platform::file_id(destination).unwrap()
        );
        data[4096] = b'b';
        destination.write_all(&data).unwrap();
        assert!(!binding.matches(destination, u64::MAX).unwrap());

        data[4096] = b'a';
        destination.seek(SeekFrom::Start(0)).unwrap();
        destination.write_all(&data).unwrap();
        destination.set_len(20 * 1024).unwrap();
        assert!(binding.matches(destination, u64::MAX).unwrap());
    }
}

```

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

pub(crate) mod bound_volume;
pub mod lzma2;
pub mod names;
#[cfg(feature = "rar")]
mod rar;
pub mod resumable;
mod sevenz;
mod sevenz_walk;
pub mod storage;
pub(crate) mod tar;
mod tarbz2;
pub mod targz;
pub mod tarxz;
pub mod tarzst;
mod xz;
mod zip;

pub use sevenz_walk::{ReadChanged, WrongLength};
pub(crate) use zip::read_back as read_back_zip;

use std::fs;
use std::io::{self, Read, Seek, SeekFrom};
use std::path::{Component, Path, PathBuf};
use std::sync::Arc;
use std::time::SystemTime;

use anyhow::{Context, Result, bail};

use crate::journal::Resume;
use crate::platform;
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
    /// Walks the archive from `from`, or from its start. The box outlives
    /// the cloneable handle it came from, but not the archive's `Storage`:
    /// its reader holds the first volume weakly, and reads fail once the
    /// storage is gone.
    fn walk(&self, from: Option<&Resume>) -> Result<Box<dyn SolidWalker>>;
    /// Whether every checksum of the walk from the point it was opened at
    /// passed before anything was touched. A compressed tar's did, in the
    /// scan that measured its profile. One that says no is walked once
    /// more by the engine, writing nothing, before any of its bytes are
    /// freed.
    fn verified(&self) -> bool {
        true
    }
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

/// A volume is missing from the sequence. Front ends can name the expected
/// part without parsing the diagnostic.
#[derive(Debug)]
pub struct MissingVolume {
    pub expected: PathBuf,
}

impl std::fmt::Display for MissingVolume {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(
            f,
            "{} is missing. Put every volume in one folder and try again. Nothing was modified",
            self.expected.display()
        )
    }
}

impl std::error::Error for MissingVolume {}

/// A file named like a part of the set starts where the archive's own data
/// has already ended. The set is whole without it, so no advice about more
/// parts goes with this.
#[derive(Debug)]
pub struct StrayVolume {
    pub path: PathBuf,
    pub first: PathBuf,
}

impl std::fmt::Display for StrayVolume {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(
            f,
            "{} is named as a part of {}, but the archive ends before it, so it belongs to \
             something else. Move it away and try again. Nothing was modified",
            self.path.display(),
            self.first.display()
        )
    }
}

impl std::error::Error for StrayVolume {}

/// A paused extraction of selected volumes needs a volume at a new location.
#[derive(Debug)]
pub struct MovedVolume {
    pub expected: PathBuf,
}

impl std::fmt::Display for MovedVolume {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(
            f,
            "{} is missing and still holds remaining archive data. Reconnect the drive or return the original volume to continue",
            self.expected.display()
        )
    }
}

impl std::error::Error for MovedVolume {}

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
///
```

### Core Architecture Module: `crates/core/src/archive/names.rs`
```
//! How a ZIP entry's name is read when the archive does not say. A name is
//! UTF-8 when its entry sets the language encoding flag (general purpose
//! bit 11) or carries an Info-ZIP Unicode Path field whose checksum matches
//! the name, which the zip crate applies itself. Any other name is in
//! whatever code page the system that made the archive used: Windows
//! Explorer, WinRAR and older tools write CP932 on Japanese Windows, GBK on
//! Chinese, and so on. The zip crate reads those as CP437, which turns
//! `日本語.txt` into mojibake.
//!
//! One encoding is chosen per archive, from every such name together, and
//! only when the evidence is strong; otherwise names stay CP437, as they
//! always were. A run records the choice in its journal, so a resume reads
//! the names the same way whatever the detection would say by then.

use std::fmt;
use std::str::FromStr;

use encoding_rs::Encoding;
use serde::{Deserialize, Serialize};

/// What names without the UTF-8 flag are read as.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub enum NameEncoding {
    /// The original IBM PC code page, which the ZIP format names as the
    /// default, and what HatchZip always read such names as before.
    #[serde(rename = "cp437")]
    Cp437,
    /// Shift-JIS as Japanese Windows writes it.
    #[serde(rename = "cp932")]
    Cp932,
    /// Simplified Chinese Windows (CP936), read as GB18030, which contains it.
    #[serde(rename = "gbk")]
    Gbk,
    /// Traditional Chinese Windows (CP950).
    #[serde(rename = "big5")]
    Big5,
    /// Korean Windows (CP949, the Unified Hangul Code extension of EUC-KR).
    #[serde(rename = "euc-kr")]
    EucKr,
    /// Russian DOS and the console code page of Russian Windows, which
    /// Windows Explorer and old tools write names in.
    #[serde(rename = "cp866")]
    Cp866,
    /// Russian Windows' ANSI code page.
    #[serde(rename = "cp1251")]
    Cp1251,
    /// UTF-8 without the flag; bytes that are not UTF-8 become U+FFFD.
    #[serde(rename = "utf-8")]
    Utf8,
}

use NameEncoding::*;

impl NameEncoding {
    /// Every encoding, in the order help text lists them.
    pub const ALL: [Self; 8] = [Cp437, Cp932, Gbk, Big5, EucKr, Cp866, Cp1251, Utf8];

    /// The name `--name-encoding` takes and the journal records.
    pub fn name(self) -> &'static str {
        match self {
            Cp437 => "cp437",
            Cp932 => "cp932",
            Gbk => "gbk",
            Big5 => "big5",
            EucKr => "euc-kr",
            Cp866 => "cp866",
            Cp1251 => "cp1251",
            Utf8 => "utf-8",
        }
    }

    /// How output names it.
    pub fn label(self) -> &'static str {
        match self {
            Cp437 => "CP437",
            Cp932 => "CP932 (Shift-JIS)",
            Gbk => "GBK",
            Big5 => "Big5",
            EucKr => "EUC-KR",
            Cp866 => "CP866",
            Cp1251 => "CP1251",
            Utf8 => "UTF-8",
        }
    }

    /// The decoder, or `None` for CP437, which the zip crate decodes.
    pub(crate) fn decoder(self) -> Option<&'static Encoding> {
        match self {
            Cp437 => None,
            Cp932 => Some(encoding_rs::SHIFT_JIS),
            Gbk => Some(encoding_rs::GBK),
            Big5 => Some(encoding_rs::BIG5),
            EucKr => Some(encoding_rs::EUC_KR),
            Cp866 => Some(encoding_rs::IBM866),
            Cp1251 => Some(encoding_rs::WINDOWS_1251),
            Utf8 => Some(encoding_rs::UTF_8),
        }
    }
}

impl fmt::Display for NameEncoding {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(self.label())
    }
}

impl FromStr for NameEncoding {
    type Err = String;

    /// The names above, the code page numbers, and the usual other names
    /// for each, in any case and with or without `-` or `_`.
    fn from_str(s: &str) -> Result<Self, String> {
        let key: String = s
            .chars()
            .filter(|c| !matches!(c, '-' | '_' | ' '))
            .collect::<String>()
            .to_ascii_lowercase();
        Ok(match key.as_str() {
            "cp437" | "ibm437" | "437" => Cp437,
            "cp932" | "932" | "shiftjis" | "sjis" | "windows31j" | "mskanji" => Cp932,
            "gbk" | "cp936" | "936" | "gb2312" | "gb18030" => Gbk,
            "big5" | "cp950" | "950" => Big5,
            "euckr" | "cp949" | "949" | "uhc" => EucKr,
            "cp866" | "ibm866" | "866" => Cp866,
            "cp1251" | "windows1251" | "1251" => Cp1251,
            "utf8" => Utf8,
            _ => {
                let names: Vec<&str> = Self::ALL.iter().map(|e| e.name()).collect();
                return Err(format!(
                    "unknown name encoding '{s}'. Use one of {}",
                    names.join(", ")
                ));
            }
        })
    }
}

/// How likely a character is in a file name written in an encoding: one of
/// the characters that language writes every day, one it writes rarely,
/// or one that points to some other encoding read wrongly.
#[derive(Clone, Copy)]
enum Fit {
    Common,
    Rare,
    Unlikely,
}

/// The encodings detection chooses from. CP1251 is left out: every byte is
/// a character in it, as in CP866, and Cyrillic in either reads as letters
/// in the other, so names made on Russian systems are taken for the code
/// page Windows Explorer writes them in. `--name-encoding` reaches it.
const CANDIDATES: [NameEncoding; 5] = [Cp932, Gbk, Big5, EucKr, Cp866];

/// How far ahead of CP437, and of every other candidate, the best one has
/// to score, out of 1.
const LEAD_OVER_CP437: f64 = 0.25;
const LEAD_OVER_OTHERS: f64 = 0.15;
/// The lowest score an encoding is chosen with.
const LEAST: f64 = 0.75;
/// The fewest characters outside ASCII it takes: one is never enough to
/// tell anything.
const FEWEST: u32 = 2;

/// Picks the encoding of `names`, the names of one archive that are neither
/// flagged as UTF-8 nor valid UTF-8, falling back to CP437 when unsure.
pub(crate) fn detect(names: &[&[u8]]) -> NameEncoding {
    let cp437 = score(Cp437, names).map_or(0.0, |t| t.score());
    let mut scored: Vec<(NameEncoding, Tally)> = CANDIDATES
        .iter()
        .filter_map(|&e| score(e, names).map(|t| (e, t)))
        .collect();
    scored.sort_by(|a, b| b.1.score().total_cmp(&a.1.score()));
    let Some((_, tally)) = scored.first() else {
        return Cp437;
    };
    let top = tally.score();
    let strong =
        |t: &Tally| t.chars >= FEWEST && t.score() >= LEAST && t.score() >= cp437 + LEAD_OVER_CP437;
    if !strong(tally) {
        return Cp437;
    }
    let close: Vec<NameEncoding> = scored
        .iter()
        .filter(|(_, t)| t.score() > top - LEAD_OVER_OTHERS)
        .map(|(e, _)| *e)
        .collect();
    match close[..] {
        [only] => only,
        // Korean names fall wholly in rows that GBK and Big5 fill with
        // everyday hanzi, so all three read them as plausible text. Which
        // syllables they make tells them apart: a few hundred of the 2,350
        // make up most Korean text, while Chinese read as EUC-KR gives any
        // of them.
        _ if close.contains(&EucKr)
            && close.iter().all(|e| matches!(e, Gbk | Big5 | EucKr))
            && scored.iter().any(|(e, t)| *e == EucKr && strong(t))
            && korean(names) =>
        {
            EucKr
        }
        _ => Cp437,
    }
}

#[derive(Default)]
struct Tally {
    /// Twice the common characters, plus the rare ones.
    points: u32,
    /// Characters outside ASCII.
    chars: u32,
}

impl Tally {
    fn add(&mut self, fit: Fit) {
        self.chars += 1;
        self.points += match fit {
            Fit::Common => 2,
            Fit::Rare => 1,
            Fit::Unlikely => 0,
        };
    }

    fn score(&self) -> f64 {
        if self.chars == 0 {
            return 0.0;
        }
        f64::from(self.points) / f64::from(2 * self.chars)
    }
}

/// How plausible `names` are in `encoding`, or `None` if one of them is not
/// valid in it at all.
fn score(encoding: NameEncoding, names: &[&[u8]]) -> Option<Tally> {
    let mut tally = Tally::default();
    for name in names {
        if let Some(decoder) = encoding.decoder() {
            decoder.decode_without_bom_handling_and_without_replacement(name)?;
        }
        match encoding {
            Cp437 => cp437(name, &mut tally),
            Cp866 => cp866(name, &mut tally),
            Cp932 => shift_jis(name, &mut tally),
            Gbk => double(name, &mut tally, gbk),
            Big5 => double(name, &mut tally, big5),
            EucKr => double(name, &mut tally, euc_kr),
            Cp1251 | Utf8 => return None,
        }
    }
    Some(tally)
}

/// Accented letters in Western names are a few among ASCII ones. Words
/// mostly made of bytes outside ASCII are what a double-byte encoding, or
/// Cyrillic, read as CP437 looks like.
fn cp437(name: &[u8], tally: &mut Tally) {
    for word in name.split(|b| b.is_ascii() && !b.is_ascii_alphanumeric()) {
        let high = word.iter().filter(|b| !b.is_ascii()).count();
        let sparse = high * 2 <= word.len();
        for &b in word.iter().filter(|b| !b.is_ascii()) {
            let letter = matches!(b, 0x80..=0x9A | 0xA0..=0xA5 | 0xE1);
            tally.add(if letter && sparse {
                Fit::Common
            } else {
                Fit::Unlikely
            });
        }
    }
}

/// Russian letters, in words of their own. Shift-JIS puts a byte CP866
/// reads as a capital letter before nearly every character, often next to
/// an ASCII one, so a capital after a small letter, or a letter beside a
/// Latin one or a symbol names seldom have, does not count.
fn cp866(name: &[u8], tally: &mut Tally) {
    let upper = |b: u8| matches!(b, 0x80..=0x9F | 0xF0);
    let lower = |b: u8| matches!(b, 0xA0..=0xAF | 0xE0..=0xEF | 0xF1);
    let latin =
        |b: Option<&u8>| b.is_some_and(|b| b.is_ascii_alphabetic() || b"@[\\]^`{|}~".co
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
use std::ffi::{OsString, c_int, c_uint};
use std::io::{self, Read, Seek, SeekFrom};
use std::path::{Path, PathBuf};
use std::sync::mpsc::{Receiver, SyncSender, sync_channel};
use std::sync::{Arc, Condvar, Mutex};
use std::thread;
use std::time::{Duration, SystemTime};

use anyhow::{Context, Result, anyhow, bail};
use sha2::{Digest, Sha256};
use unrar_ng_sys as native;

use super::storage::{Part, Reader, Storage, volume_path};
use super::{
    Codec, Damaged, Format, Item, Kind, MissingVolume, Opened, PasswordCheck, PasswordNeeded, Sink,
    Stream, Unit, Worker, WrongPassword, is_symlink_mode, safe_path,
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
            &&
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
//! can start afresh. A large block that is LZMA2 and nothing else and has
//! such chunks can be extracted as a stream ([`Format::solid_unit`]): front
//! to back, by our own decoder in `sevenz_walk`, while the engine frees its
//! bytes behind the last chunk a crash could restart at. Every other block
//! is decoded whole by sevenz-rust2, and freed once all its files are out.

use std::io::{self, Read, Seek, SeekFrom};
use std::ops::Range;
use std::sync::{Arc, Mutex, OnceLock};

use anyhow::{Context, Result, anyhow, bail};
use sevenz_rust2::{
    Archive, ArchiveEntry, ArchiveWriter, Block, BlockDecoder, Password, SIGNATURE_HEADER_SIZE,
};

use super::lzma2;
use super::sevenz_walk;
use super::storage::{Reader, Storage, Tail};
use super::targz::Profile;
use super::{
    BlockRestarts, Format, Item, Kind, Opened, PasswordNeeded, Proof, Restarts, Sink, SolidStream,
    SolidWalker, Unit, Unmapped, Unsupported, Worker, WrongChecksum, WrongPassword,
    is_symlink_mode, safe_path,
};
use crate::fsutil;
use crate::journal::Resume;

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
    /// By block: its files, as the header numbers them.
    spans: Vec<Range<usize>>,
    /// The point a resumed run continues the block it names from.
    resume: Option<Resume>,
    /// By block: the stream it can be extracted as, worked out the first
    /// time the engine asks, since that reads the block's packed data.
    streams: Vec<OnceLock<Option<BlockStream>>>,
}

/// A block that is LZMA2 and nothing else, with restart points, extracted
/// front to back: see [`Format::solid_unit`].
struct BlockStream {
    storage: Arc<Storage>,
    block: sevenz_walk::Block,
    profile: Profile,
    /// What the last walk that reached the end read between restart
    /// points: the engine's checking walk, which the extracting walk from
    /// the same place is then held to.
    sums: Arc<Mutex<Option<sevenz_walk::Sums>>>,
}

impl SolidStream for BlockStream {
    fn profile(&self) -> &Profile {
        &self.profile
    }

    fn walk(&self, from: Option<&Resume>) -> Result<Box<dyn SolidWalker>> {
        // The packed data lies before the saved tail, as for the workers.
        let reader = self.storage.reader(None);
        let began = from.map_or(self.block.start, |r| r.bit / 8);
        // The engine walks the block once to check it, then again to
        // extract it. The first leaves what it read; the second, from the
        // same place, takes that and must read the same.
        let checked = self
            .sums
            .lock()
            .unwrap_or_else(|e| e.into_inner())
            .take()
            .filter(|s| s.from == began);
        let walker = sevenz_walk::Walker::new(reader, self.block.clone(), from)?;
        Ok(Box::new(match checked {
            Some(sums) => walker.expecting(sums.ranges),
            None => walker.recording(self.sums.clone()),
        }))
    }

    /// Nothing decoded the block when it was opened: the profile is worked
    /// out from its header and chunk map.
    fn verified(&self) -> bool {
        false
    }
}

/// The CRC-32 checks HatchZip makes itself, taken out of `archive` so that
/// sevenz-rust2 does not make them: see [`take_over_checks`].
struct Checks {
    /// By file, as the header numbers them: the CRC-32 the archive records.
    crcs: Vec<Option<u64>>,
    /// By block: what a failure to decode it proves, if its checks are here.
    proofs: Vec<Option<Proof>>,
}

/// Parses the archive. `point` is where a resumed run left a block it was
/// extracting as a stream; it is checked against the header before anything
/// is touched, and the files of that block before it are left out of the
/// block's unit, since the point claims them.
pub fn open(
    storage: &Arc<Storage>,
    tail: Option<Arc<Tail>>,
    password: Option<&str>,
    point: Option<&Resume>,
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
        storage.refuse_parts_past(archive_end(&mut reader)?)?;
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

    if let Some(r) = point {
        trim_resumed(&archive, &mut reader, &mut units, r)?;
    }

    let mut archive = archive;
    let checks = take_over_checks(&mut archive, &spans);
    let streams = archive.blocks.iter().map(|_| OnceLock::new()).collect();
    Ok(Opened {
        name: "7z",
        format: Box::new(SevenZ {
            storage: storage.clone(),
            archive,
            password,
            checks,
            spans,
            resume: point.cloned(),
            streams,
        }),
        units,
        tail_start,
    })
}

/// Checks a resume point against the block it names, before anything is
/// touched, and leaves the files it claims out of that block's unit. Only
/// what the header and one archive byte can tell is checked here: the block
/// is LZMA2 alone, the point lies in its packed data on a chunk that resets
/// the dictionary, and it falls in or between its files as the header lays
/// them out. That the chunks from there reach the block's end is checked
/// when the block's stream is made, which a resumed run asks for first.
fn trim_resumed(
    archive: &Archive,
    reader: &mut Reader,
    units: &mut [Unit],
    r: &Resume,
) -> Result<()> {
    let refuse = || anyhow!("the journal's resume point does not match the 7z archive");
    sevenz_walk::point_of(r)?;
    let unit = units
        .iter_mut()
        .find(|u| u.start == r.unit && u.key != NO_DATA)
        .ok_or_else(refuse)?;
    let s = lzma2_stream(archive, unit.key).map_err(|_| refuse())?;
    let byte = r.bit / 8;
    if !r.bit.is_multiple_of(8) || byte < s.start || byte - s.start >= s.len {
   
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

### Incident Patch 1: `8902a5f6` (2026-12-10)
**Commit Message**: fix(core): leave out a 7z time the system cannot hold instead of panicking (#330)

**File**: `crates/core/src/archive/sevenz.rs` (modified, +22/-2)
```diff
@@ -8,7 +8,6 @@
 
 use std::io::{self, Read, Seek, SeekFrom};
 use std::sync::Arc;
-use std::time::SystemTime;
 
 use anyhow::{Context, Result, anyhow, bail};
 use sevenz_rust2::{
@@ -21,6 +20,7 @@ use super::{
     BlockRestarts, Format, Item, Kind, Opened, PasswordNeeded, Proof, Restarts, Sink, Unit,
     Unmapped, Unsupported, Worker, WrongChecksum, WrongPassword, is_symlink_mode, safe_path,
 };
+use crate::fsutil;
 
 /// Files with no data (directories, empty files) live only in the header.
 /// They get a unit of their own that starts where the header does, so it's
@@ -658,9 +658,13 @@ fn item(f: &ArchiveEntry) -> Result<Item> {
     } else {
         Kind::File
     };
+    // A FILETIME, as in a ZIP's NTFS field. sevenz-rust2's own conversion
+    // panics on a time `SystemTime` can't hold, which on Windows is any
+    // from 2^63 on.
     let mtime = f
         .has_last_modified_date
-        .then(|| SystemTime::from(f.last_modified_date()));
+        .then(|| u64::from(f.last_modified_date()))
+        .and_then(fsutil::from_filetime);
     Ok(Item {
         path,
         size: f.size(),
@@ -1098,6 +1102,22 @@ mod tests {
         assert_eq!(has, had);
     }
 
+    /// A 7z time is a FILETIME, which goes up to 2^64 - 1, while Windows'
+    /// `SystemTime` ends at 2^63. Such a time is left out, as the same
+    /// time in a ZIP's NTFS field is, rather than stopping the program.
+    #[test]
+    fn a_modification_time_the_system_cannot_hold_is_left_out() {
+        let mut f = ArchiveEntry::new_file("late.txt");
+        f.has_last_modified_date = true;
+        for ticks in [1 << 63, u64::MAX] {
+            f.last_modified_date = ticks.into();
+            assert_eq!(item(&f).unwrap().mtime, fsutil::from_filetime(ticks));
+        }
+        f.last_modified_date = 133_000_000_000_000_000.into();
+        let mtime = item(&f).unwrap().mtime.unwrap();
+        assert_eq!(fsutil::epoch_secs(mtime), Some(1_655_526_400));
+    }
+
     /// Archives from the real 7-Zip; see fixtures/7z/.
     fn fixture(name: &str) -> &'static [u8] {
         match name {
```

---

### Incident Patch 2: `9d6eafbd` (2026-12-09)
**Commit Message**: ci: run formatting and clippy on the changed crates before a push, and leave the test suite to CI (#321)

**File**: `.githooks/pre-push` (modified, +51/-10)
```diff
@@ -1,11 +1,14 @@
 #!/bin/sh
-# The checks from CI, run before the push leaves your machine. Push is rare
-# enough to afford the wait, and a failure here is far cheaper than a red
-# build on main.
+# Quick checks before the push leaves your machine: formatting, and clippy on
+# the crates the push changes. The test suite runs in CI on Linux, macOS and
+# Windows; run the tests for what you changed yourself before pushing (see
+# "Test budget" in .claude/skills/verify/SKILL.md). Several pushes at once each
+# running the whole suite from a fresh target folder can keep a laptop busy
+# for an hour.
 #
-# This mirrors the `check` and `test` jobs in .github/workflows/ci.yml. If you
-# change one, change the other. The macOS and Windows test runs only happen
-# in CI.
+# The clippy flags match the first clippy run in the `check` job in
+# .github/workflows/ci.yml; if you change one, change the other. CI also runs
+# clippy with `--features rar`, which the hook leaves to CI.
 
 echo "Checking formatting..."
 cargo fmt --all --check || {
@@ -14,10 +17,48 @@ cargo fmt --all --check || {
   exit 1
 }
 
-echo "Running clippy..."
-cargo clippy --all-targets --locked -- -D warnings || exit 1
+# What the push changes: against main, or against its upstream where there is
+# no origin/main. Main comes first because after a rebase the upstream is the
+# old tip, and the diff would also hold everything main gained meanwhile. If
+# neither is known, everything counts as changed.
+base=$(git merge-base HEAD origin/main 2>/dev/null) ||
+  base=$(git merge-base HEAD '@{u}' 2>/dev/null) ||
+  base=""
+if [ -n "$base" ]; then
+  changed=$(git diff --name-only "$base" HEAD)
+else
+  changed="Cargo.toml"
+fi
 
-echo "Running tests..."
-cargo test --locked || exit 1
+# Every other crate builds on the core, and the workspace files change them
+# all, so either means the whole workspace. Otherwise only the crates the
+# push touches.
+packages=""
+whole=""
+for path in $changed; do
+  case "$path" in
+    Cargo.toml | Cargo.lock | rust-toolchain.toml | clippy.toml | crates/core/*) whole=1 ;;
+    crates/cli/*) packages="$packages hatchzip" ;;
+    crates/gui/*) packages="$packages hatchzip-gui" ;;
+    crates/shell/*) packages="$packages hatchzip-shell" ;;
+  esac
+done
+
+if [ -n "$whole" ]; then
+  echo "Running clippy on the workspace..."
+  cargo clippy --workspace --all-targets --locked -- -D warnings || exit 1
+elif [ -n "$packages" ]; then
+  # Each crate once.
+  packages=$(printf '%s\n' $packages | sort -u | tr '\n' ' ')
+  echo "Running clippy on: $packages"
+  args=""
+  for p in $packages; do
+    args="$args -p $p"
+  done
+  # shellcheck disable=SC2086
+  cargo clippy $args --all-targets --locked -- -D warnings || exit 1
+else
+  echo "No Rust crate changed; skipping clippy."
+fi
 
 echo "All checks passed."
```

**File**: `CONTRIBUTING.md` (modified, +1/-1)
```diff
@@ -49,7 +49,7 @@ git config core.hooksPath .githooks
 | Hook | Checks |
 |---|---|
 | `pre-commit` | `cargo fmt --check` |
-| `pre-push` | Formatting, clippy and the test suite, matching CI |
+| `pre-push` | Formatting, and clippy on the crates the push changes (the whole workspace when `crates/core` or `Cargo.toml` changes). The test suite runs in CI; run the tests for what you changed before pushing. |
 
 ### Test knobs
 
```

---

### Incident Patch 3: `b1adeb15` (2026-12-10)
**Commit Message**: feat(packaging): build a Microsoft Store package (#331)

**File**: `.github/workflows/msstore.yml` (added, +96/-0)
```diff
@@ -0,0 +1,96 @@
+name: msstore
+
+# Builds the Microsoft Store package (packaging/msstore) and checks that it
+# installs and runs. Nothing is published and no secret is used: the Store
+# signs the package itself, and the copy for test machines is signed with a
+# certificate made for the run and thrown away. The release workflow is
+# separate and doesn't depend on this one.
+#
+# The programs are built from a release tag's source: the pushed tag, or
+# the `release` input, or else the latest release. The packaging files come
+# from this run's own commit, so a package can be made for a release that
+# predates them.
+#
+# The artifact holds HatchZip-x64.msixupload, the file to upload in Partner
+# Center, and HatchZip-x64-test.msix with its .cer for trying the package on
+# a Windows machine first (see packaging/msstore/README.md).
+on:
+  push:
+    tags: ['v*']
+  workflow_dispatch:
+    inputs:
+      release:
+        description: Release tag to package, like v0.1.14 (default the latest release)
+        required: false
+  pull_request:
+    paths:
+      - 'packaging/msstore/**'
+      - '.github/workflows/msstore.yml'
+
+env:
+  CARGO_TERM_COLOR: always
+
+permissions:
+  contents: read
+
+concurrency:
+  group: ${{ github.workflow }}-${{ github.ref }}
+  cancel-in-progress: true
+
+jobs:
+  msix:
+    runs-on: windows-latest
+    timeout-minutes: 60
+    defaults:
+      run:
+        shell: bash
+    steps:
+      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
+        with:
+          persist-credentials: false
+      - name: pick the release
+        env:
+          GH_TOKEN: ${{ github.token }}
+          INPUT_RELEASE: ${{ inputs.release }}
+        run: |
+          if [ "$GITHUB_REF_TYPE" = tag ]; then tag="$GITHUB_REF_NAME"
+          elif [ -n "$INPUT_RELEASE" ]; then tag="$INPUT_RELEASE"
+          else tag=$(gh release view --repo "$GITHUB_REPOSITORY" --json tagName --jq .tagName)
+          fi
+          case "$tag" in v[0-9]*) ;; *) echo "not a release tag: $tag"; exit 1 ;; esac
+          echo "packaging $tag"
+          git fetch --depth 1 origin "refs/tags/$tag:refs/tags/$tag"
+          git worktree add release "$tag"
+      # The same build as the release's Windows job, from the tag's source.
+      - name: build
+        working-directory: release
+        run: cargo build --release --locked -p hatchzip -p hatchzip-gui --features rar
+      - name: stage the payload
+        run: |
+          echo "HATCHZIP_VERSION=$(release/target/release/hatchzip.exe --version | awk '{print $2}')" >> "$GITHUB_ENV"
+          mkdir -p dist/payload
+          cp release/target/release/hatchzip.exe release/target/release/hatchzip-gui.exe release/README.md dist/payload/
+          cp release/LICENSE-MIT dist/payload/LICENSE-MIT.txt
+          cp release/LICENSE-APACHE dist/payload/LICENSE-APACHE.txt
+          cp release/LICENSE-UNRAR dist/payload/LICENSE-UNRAR.txt
+      - name: build the package
+        shell: pwsh
+        run: packaging/msstore/build-msix.ps1 dist/payload $env:HATCHZIP_VERSION -TestCertificate
+      - name: install, run and remove the package
+        shell: pwsh
+        run: packaging/msstore/test-msix.ps1 dist/HatchZip-x64-test.msix dist/HatchZip-x64-test.cer $env:HATCHZIP_VERSION
+      - name: checksum
+        run: |
+          cd dist
+          for f in HatchZip-x64.msixupload HatchZip-x64.msix HatchZip-x64-test.msix HatchZip-x64-test.cer; do
+            sha256sum "$f" > "$f.sha256"
+          done
+      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
+        with:
+          name: msstore-${{ env.HATCHZIP_VERSION }}
+          path: |
+            dist/HatchZip-x64.msixupload*
+            dist/HatchZip-x64.msix*
+            dist/HatchZip-x64-test.msix*
+            dist/HatchZip-x64-test.cer*
+          if-no-files-found: error
```

**File**: `packaging/README.md` (modified, +1/-0)
```diff
@@ -14,6 +14,7 @@ runs, so any step can be repeated by hand.
 | `hatchzip_amd64.deb`, `hatchzip_arm64.deb`, `hatchzip-x86_64.rpm` | App, CLI, `hz` link, man pages, completions, menu entry, icons | [nfpm](https://nfpm.goreleaser.com) | Ubuntu 22.04 (x86_64 and arm64) |
 | `HatchZip-x86_64.AppImage` | App | [linuxdeploy](https://github.com/linuxdeploy/linuxdeploy), [appimagetool](https://github.com/AppImage/appimagetool) | Ubuntu 22.04 |
 | PyPI `hatchzip` wheels and sdist (not on the releases page) | The CLI | [maturin](https://www.maturin.rs); see [PyPI](#pypi) | Each OS |
+| `HatchZip-x64.msixupload` for the Microsoft Store (not on the releases page; built by the `msstore` workflow) | App, CLI (`hatchzip` and `hz` aliases) | MakeAppx, MakePri; see [msstore/README.md](msstore/README.md) | Windows |
 
 Every file gets a `.sha256` next to it. Every package is installed and run
 before anything is published: in clean Ubuntu 22.04, Debian 12 (Bookworm),
```

**File**: `packaging/msstore/AppxManifest.xml` (added, +118/-0)
```diff
@@ -0,0 +1,118 @@
+<?xml version="1.0" encoding="utf-8"?>
+<!--
+  The Microsoft Store package. build-msix.ps1 copies this next to the
+  programs, sets Identity's Version from the release, and packs it.
+
+  Identity Name, Publisher and PublisherDisplayName are the ones on Partner
+  Center's Product management, Product identity page for HatchZip (Store ID
+  9N7B59N6WPKC, package family name Xevrion.HatchZip_9vj4cx5bt0vww). The
+  Store refuses a package whose identity doesn't match them. They aren't
+  secret: anyone who installs the app can read them.
+-->
+<Package
+  xmlns="http://schemas.microsoft.com/appx/manifest/foundation/windows10"
+  xmlns:uap="http://schemas.microsoft.com/appx/manifest/uap/windows10"
+  xmlns:uap2="http://schemas.microsoft.com/appx/manifest/uap/windows10/2"
+  xmlns:uap3="http://schemas.microsoft.com/appx/manifest/uap/windows10/3"
+  xmlns:uap5="http://schemas.microsoft.com/appx/manifest/uap/windows10/5"
+  xmlns:desktop4="http://schemas.microsoft.com/appx/manifest/desktop/windows10/4"
+  xmlns:rescap="http://schemas.microsoft.com/appx/manifest/foundation/windows10/restrictedcapabilities"
+  IgnorableNamespaces="uap uap2 uap3 uap5 desktop4 rescap">
+
+  <!-- From Partner Center. Version is set by build-msix.ps1. -->
+  <Identity
+    Name="Xevrion.HatchZip"
+    Publisher="CN=90A90904-C059-4724-9BFA-A42633C34A4E"
+    Version="1.0.0.0"
+    ProcessorArchitecture="x64" />
+
+  <Properties>
+    <DisplayName>HatchZip</DisplayName>
+    <!-- From Partner Center. -->
+    <PublisherDisplayName>Xevrion</PublisherDisplayName>
+    <Logo>Assets\StoreLogo.png</Logo>
+    <Description>Extract large archives in place, removing the archive as it goes.</Description>
+  </Properties>
+
+  <!-- 1809 is the oldest Windows 10 the Store still sells to that has every
+       extension below; the programs themselves run on any Windows 10. -->
+  <Dependencies>
+    <TargetDeviceFamily Name="Windows.Desktop" MinVersion="10.0.17763.0" MaxVersionTested="10.0.26100.0" />
+  </Dependencies>
+
+  <Resources>
+    <Resource Language="en-us" />
+  </Resources>
+
+  <Applications>
+    <!-- The desktop app: Start menu entry, Open with, and the Explorer
+         right-click entries, which run the same command lines as the ones
+         the free build's Settings window registers (crates/shell). -->
+    <!-- SupportsMultipleInstances: MakeAppx requires it for the console
+         alias below, and it's how the app runs outside the package anyway,
+         one copy per archive. -->
+    <Application Id="HatchZip" Executable="hatchzip-gui.exe" EntryPoint="Windows.FullTrustApplication" desktop4:SupportsMultipleInstances="true">
+      <uap:VisualElements
+        DisplayName="HatchZip"
+        Description="Extract large archives in place, removing the archive as it goes."
+        BackgroundColor="transparent"
+        Square150x150Logo="Assets\Square150x150Logo.png"
+        Square44x44Logo="Assets\Square44x44Logo.png">
+        <uap:DefaultTile Wide310x150Logo="Assets\Wide310x150Logo.png" Square71x71Logo="Assets\SmallTile.png" Square310x310Logo="Assets\LargeTile.png" />
+      </uap:VisualElements>
+      <Extensions>
+        <uap:Extension Category="windows.fileTypeAssociation">
+          <!-- Explorer starts one copy per selected archive, as it does for
+               the free build's registry entries. -->
+          <uap3:FileTypeAssociation Name="archives" MultiSelectModel="Document">
+            <uap:DisplayName>Archive</uap:DisplayName>
+            <uap:SupportedFileTypes>
+              <uap:FileType>.zip</uap:FileType>
+              <uap:FileType>.7z</uap:FileType>
+              <uap:FileType>.rar</uap:FileType>
+              <uap:FileType>.r00</uap:FileType>
+              <uap:FileType>.tar</uap:FileType>
+              <uap:FileType>.tgz</uap:FileType>
+              <uap:FileType>.gz</uap:FileType>
+              <uap:FileType>.tbz2</uap:FileType>
+              <uap:FileType>.tbz</uap:FileType>
+              <uap:FileType>.bz2</uap:FileType>
+              <uap:FileType>.txz</uap:FileType>
+              <uap:FileType>.xz</uap:FileType>
+              <uap:FileType>.zst</uap:FileType>
+              <uap:FileType>.tzst</uap:FileType>
+              <uap:FileType>.001</uap:FileType>
+            </uap:SupportedFileTypes>
+            <uap2:SupportedVerbs>
+              <uap3:Verb Id="ExtractFiles" Parameters="--extract-files &quot;%1&quot;">Extract files with HatchZip…</uap3:Verb>
+              <uap3:Verb Id="ExtractHere" Parameters="--extract-here &quot;%1&quot;">Extract here with HatchZip</uap3:Verb>
+              <uap3:Verb Id="ExtractHereKeep" Parameters="--keep-archive --extract-here &quot;%1&quot;">Extract here with HatchZip (keep archive)</uap3:Verb>
+              <uap3:Verb Id="ExtractTo" Parameters="--extract-to &quot;%1&quot;">Extract to a new folder with HatchZip</uap3:Verb>
+              <uap3:Verb Id="Test" Parameters="--test &quot;%1&quot;">Test archive with Hatch
```

**File**: `packaging/msstore/README.md` (added, +212/-0)
```diff
@@ -0,0 +1,212 @@
+# Microsoft Store package
+
+HatchZip as an MSIX package for the Microsoft Store: the same desktop app
+and command line as the free downloads, signed by Microsoft and updated by
+the Store. The GitHub downloads stay exactly as they are.
+
+| Partner Center | Value |
+|---|---|
+| Package/Identity/Name | `Xevrion.HatchZip` |
+| Package/Identity/Publisher | `CN=90A90904-C059-4724-9BFA-A42633C34A4E` |
+| Package/Properties/PublisherDisplayName | `Xevrion` |
+| Package family name | `Xevrion.HatchZip_9vj4cx5bt0vww` |
+| Store ID | `9N7B59N6WPKC` |
+| Store page | https://apps.microsoft.com/detail/9N7B59N6WPKC |
+
+The name "HatchZip" is reserved for this account, and the reservation
+lapses unless an app is submitted under it within three months.
+
+| File | What it is |
+|---|---|
+| `AppxManifest.xml` | The package manifest, with the identity Partner Center gave HatchZip |
+| `Assets/` | The logos, rendered from `assets/icon` by `make-assets.py` |
+| `make-assets.py` | Rewrites `Assets/` (needs `rsvg-convert`; uses `oxipng` if present) |
+| `build-msix.ps1` | Builds `dist\HatchZip-x64.msix` and `dist\HatchZip-x64.msixupload` |
+| `test-msix.ps1` | Installs a test-signed package, runs the CLI through its aliases, removes it |
+| `listing.md` | Draft of the Store listing, in English and Simplified Chinese |
+
+## Building
+
+The `msstore` workflow (`.github/workflows/msstore.yml`) builds and tests the
+package on every `v*` tag, on pull requests that change this folder, and when
+run by hand. It needs no secrets. It builds the programs from a release
+tag's source (the pushed tag, the `release` input, or else the latest
+release), with this folder as it is on the run's own commit. Its artifact, `msstore-<version>`, holds:
+
+- `HatchZip-x64.msixupload`, the file to upload in Partner Center;
+- `HatchZip-x64.msix`, the same package unzipped;
+- `HatchZip-x64-test.msix` and `HatchZip-x64-test.cer`, the package signed with
+  a throwaway certificate made for that run, for trying it on a Windows PC.
+
+By hand, on Windows with the Windows SDK, from the folder the MSI is built
+from (see [../README.md](../README.md)):
+
+```powershell
+cargo build --release --locked -p hatchzip -p hatchzip-gui --features rar
+# stage dist\payload as the msstore workflow does, then:
+packaging\msstore\build-msix.ps1 dist\payload 0.1.14 -TestCertificate
+packaging\msstore\test-msix.ps1 dist\HatchZip-x64-test.msix dist\HatchZip-x64-test.cer 0.1.14
+```
+
+To try the test package on a PC, in an administrator PowerShell:
+
+```powershell
+Import-Certificate -FilePath HatchZip-x64-test.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
+Add-AppxPackage HatchZip-x64-test.msix
+```
+
+The certificate is self-signed and only trusted for installing packages
+(`TrustedPeople`); remove it afterwards in `certlm.msc`.
+
+### Version numbers
+
+The Store wants four numbers with the first above 0, and keeps the fourth
+for itself. `build-msix.ps1` adds 1 to the first: 0.1.14 is packaged as
+1.1.14.0 and 1.0.0 will be 2.0.0.0, so each release is higher than the last
+and the Store offers it as an update.
+
+### Logos
+
+`make-assets.py` places the 16 px grid icon at a multiple of 16 px on a
+whole pixel inside each logo, so the edges stay sharp, and uses the 16 and
+24 px drawings for those sizes. `build-msix.ps1` runs MakePri, which maps
+`Assets\StoreLogo.png` and the rest to the `scale-*` and `targetsize-*`
+files.
+
+## What the package declares
+
+- **One application**, `hatchzip-gui.exe`, with the Start menu entry.
+- **The command line** through the app execution aliases `hatchzip` and
+  `hz`, which Windows puts in `%LOCALAPPDATA%\Microsoft\WindowsApps`, already
+  on every user's PATH. The alias extension sits on the app's Application
+  but names `hatchzip.exe` as its `Executable`, the way Windows Terminal's
+  `wt.exe` alias does, and declares `desktop4:Subsystem="console"` so it runs
+  in the terminal it's typed in.
+  [uap5:Extension](https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-uap5-extension),
+  [uap5:AppExecutionAlias](https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-uap5-appexecutionalias)
+- **No second application.** The first version gave `hatchzip.exe` its own
+  Application with `AppListEntry="none"`. Partner Center refused that upload
+  on 2026-12-10: "The package file HatchZip-x64.msix specifies a headless
+  app. You don't have permission to create a headless app." Allowing it
+  takes a `HeadlessAppBypass` waiver from Microsoft. `build-msix.ps1` now
+  refuses a manifest with `AppListEntry="none"`.
+- **A file type association** for every type in `crates/shell`'s list, with
+  the five right-click entries the free build's Settings window adds. They
+  run the same command lines. On Windows 11 they appear under "Show more
+  options", like the free build's.
+- **`runFullTrust`**, the only capability. A full-trust desktop app
```

**File**: `packaging/msstore/build-msix.ps1` (added, +122/-0)
```diff
@@ -0,0 +1,122 @@
+# Builds the Microsoft Store package from the same folder build-msi.ps1
+# takes: the files of the CLI release zip plus hatchzip-gui.exe.
+#
+#   packaging\msstore\build-msix.ps1 dist\payload 0.1.14 [-TestCertificate]
+#
+# Writes, in dist\:
+#   HatchZip-x64.msix             unsigned; the Store signs it
+#   HatchZip-x64.msixupload       the .msix zipped, the file Partner Center takes
+# and with -TestCertificate, for installing on a test machine:
+#   HatchZip-x64-test.msix        the same package signed with a throwaway,
+#                                 self-signed certificate made for this run
+#   HatchZip-x64-test.cer         that certificate, to trust before installing
+#
+# Needs the Windows SDK (MakeAppx, MakePri, SignTool), which GitHub's
+# Windows runners have.
+
+param(
+    [Parameter(Mandatory)] [string] $Payload,
+    [Parameter(Mandatory)] [string] $Version,
+    [switch] $TestCertificate
+)
+
+$ErrorActionPreference = 'Stop'
+
+# The Store wants four numbers, the first one not 0, and keeps the fourth
+# for itself. HatchZip's versions start at 0, so the first is shifted up by
+# one: 0.1.14 is 1.1.14.0 and 1.0.0 will be 2.0.0.0, so every release is
+# higher than the one before, as Store updates need.
+$plain = ($Version -split '[-+]')[0]
+if ($plain -notmatch '^(\d+)\.(\d+)\.(\d+)$') { throw "$Version is not a version like 0.1.0" }
+$parts = @(([int]$Matches[1] + 1), [int]$Matches[2], [int]$Matches[3])
+if ($parts | Where-Object { $_ -gt 65535 }) { throw "$Version doesn't fit the Store's version numbers" }
+$storeVersion = ($parts + 0) -join '.'
+
+# What goes in the package. The PowerShell completion script stays out: the
+# package folder isn't a place anyone sources scripts from.
+$files = 'hatchzip.exe', 'hatchzip-gui.exe', 'README.md',
+    'LICENSE-MIT.txt', 'LICENSE-APACHE.txt', 'LICENSE-UNRAR.txt'
+$missing = $files | Where-Object { -not (Test-Path (Join-Path $Payload $_)) }
+if ($missing) { throw "missing from ${Payload}: $($missing -join ', ')" }
+
+# The newest SDK on the machine that has all three tools.
+function SdkTool($name) {
+    $found = Get-ChildItem "${env:ProgramFiles(x86)}\Windows Kits\10\bin\10.*\x64\$name" -ErrorAction SilentlyContinue |
+        Sort-Object { [version]$_.Directory.Parent.Name } | Select-Object -Last 1
+    if (-not $found) { throw "$name not found; install the Windows SDK" }
+    $found.FullName
+}
+$makeappx = SdkTool makeappx.exe
+$makepri = SdkTool makepri.exe
+
+$root = Resolve-Path (Join-Path $PSScriptRoot '..\..')
+$dist = Join-Path $root 'dist'
+$work = Join-Path $dist 'msix'
+$layout = Join-Path $work 'layout'
+Remove-Item -Recurse -Force -ErrorAction SilentlyContinue $work
+New-Item -ItemType Directory -Force $layout | Out-Null
+
+foreach ($f in $files) { Copy-Item (Join-Path $Payload $f) $layout }
+Copy-Item -Recurse (Join-Path $PSScriptRoot 'Assets') $layout
+
+$manifest = [xml](Get-Content -Raw -Encoding UTF8 (Join-Path $PSScriptRoot 'AppxManifest.xml'))
+$manifest.Package.Identity.Version = $storeVersion
+$manifest.Save((Join-Path $layout 'AppxManifest.xml'))
+$identity = $manifest.Package.Identity
+# Partner Center refuses an application with no Start menu entry (a
+# "headless app") unless Microsoft grants a waiver; see the README.
+if ($manifest.OuterXml -match 'AppListEntry="none"') {
+    throw 'AppxManifest.xml has an Application with AppListEntry="none", which Partner Center refuses as a headless app'
+}
+if ($manifest.OuterXml -like '*PARTNER-CENTER-*') {
+    Write-Warning "AppxManifest.xml still has the PARTNER-CENTER-... placeholders. Partner Center will refuse this upload until Name, Publisher and PublisherDisplayName are the ones on its Product identity page."
+}
+
+# resources.pri maps Assets\StoreLogo.png and the rest to the scale and
+# target-size variants make-assets.py wrote. Without it Windows finds none
+# of them.
+$priConfig = Join-Path $work 'priconfig.xml'
+& $makepri createconfig /cf $priConfig /dq en-US /pv 10.0.0 /o | Out-Host
+if ($LASTEXITCODE) { throw "makepri createconfig exited with $LASTEXITCODE" }
+& $makepri new /pr $layout /cf $priConfig /mn (Join-Path $layout 'AppxManifest.xml') /of (Join-Path $layout 'resources.pri') /o | Out-Host
+if ($LASTEXITCODE) { throw "makepri new exited with $LASTEXITCODE" }
+
+# MakeAppx checks the manifest against the package schema and fails on
+# anything it doesn't accept, so a package that builds has a valid manifest.
+$msix = Join-Path $dist 'HatchZip-x64.msix'
+& $makeappx pack /d $layout /p $msix /o | Out-Host
+if ($LASTEXITCODE) { throw "makeappx pack exited with $LASTEXITCODE" }
+
+# An .msixupload is a zip of the package (and, optionally, symbols for
+# crash reports, which this leaves out).
+$upload = Join-Path $dist 'HatchZip-x64.msixupload'
+$zip = Join-Path $work 'upload.zip'
+Compress-Archive -Path $msix -DestinationPath $zip -Force
+Move-Item -Force $zip $upload
+Write-Host "built $msix and $upload, version $storeVersion"
+
+if ($Te
```

**File**: `packaging/msstore/listing.md` (added, +203/-0)
```diff
@@ -0,0 +1,203 @@
+# Microsoft Store listing draft
+
+Text to paste into Partner Center for the HatchZip submission. Everything in
+it is true of the app today; check it again against the README before each
+submission that changes the app's features.
+
+## Product
+
+- Name: HatchZip (reserved)
+- Store ID: 9N7B59N6WPKC
+- Store page: https://apps.microsoft.com/detail/9N7B59N6WPKC (live once the
+  first submission passes certification)
+- Package identity: `Xevrion.HatchZip`, publisher
+  `CN=90A90904-C059-4724-9BFA-A42633C34A4E`, display name `Xevrion`, family
+  name `Xevrion.HatchZip_9vj4cx5bt0vww`. Already in `AppxManifest.xml`.
+- Account: individual.
+
+## Category
+
+Utilities & tools. Secondary: Productivity.
+
+## Description (English)
+
+> Extract huge archives without needing double the space.
+>
+> Extracting a 180 GB archive that unpacks to 200 GB normally needs 380 GB free, because the archive and everything extracted from it have to exist at the same time. HatchZip needs a little over 200 GB. It extracts the archive from the end and cuts each finished part off the archive file as it goes, so the space the archive gives back is reused for the next files.
+>
+> - Reads ZIP (including ZIP64 and self-extracting .exe), 7z, RAR 4 and 5, tar, .tar.gz, .tar.bz2, .tar.xz, .tar.zst, and split archives (.001, .part1.rar, .z01).
+> - Tells you whether the files will fit before it changes anything, and keeps 2 GB of free space the whole way through.
+> - Can be stopped, or crash, at any moment and pick up where it left off.
+> - Checks every file's CRC as it goes; a damaged file stops the extraction and stays in the archive.
+> - Can also extract normally and keep the archive, extract only the files you pick, or test an archive without writing anything.
+> - Right-click an archive in File Explorer and choose Extract here with HatchZip (under Show more options on Windows 11), or open it in the app.
+> - Includes the hatchzip command line tool (also as hz) for scripts and terminals.
+> - No network access, no telemetry, no accounts.
+>
+> HatchZip is open source (MIT or Apache-2.0) and free to download from hatchzip.dev. The Microsoft Store version is the same app, signed by Microsoft and kept up to date by the Store. Buying it here supports its development.
+
+## Description (Simplified Chinese)
+
+Terms follow the app's zh_CN catalog and site/zh.html.
+
+> 解压超大压缩包，无需双倍磁盘空间。
+>
+> 一个 180 GB、解压后为 200 GB 的压缩包，通常需要 380 GB 可用空间，因为压缩包和解压出的文件必须同时存在。HatchZip 只需略多于 200 GB：它从压缩包末尾开始解压，每解压完一部分，就把这一部分从压缩包文件中截掉，边解压边删除，空间也随之释放。
+>
+> - 支持 ZIP（包括 ZIP64 和自解压 .exe 文件）、7z、RAR 4 和 RAR 5、tar、.tar.gz、.tar.bz2、.tar.xz、.tar.zst，以及分卷压缩包（.001、.part1.rar、.z01）。
+> - 在开始解压前先检查能否放得下，并在整个过程中预留 2 GB 可用空间。
+> - 随时可以停止，即使中途崩溃也不要紧，再次运行会从中断处继续。
+> - 解压时逐个检查文件的 CRC；遇到损坏的文件会停止解压，该文件仍保留在压缩包中。
+> - 也可以常规解压并保留压缩包、只解压选中的文件，或在不写入任何内容的情况下测试压缩包。
+> - 在文件资源管理器中右键点击压缩包，选择 Extract here with HatchZip（在 Windows 11 上位于“显示更多选项”中），或在应用中打开它。
+> - 附带 hatchzip 命令行工具（也可用简短的 hz），适用于脚本和终端。
+> - 不使用网络，没有遥测，无需账户。
+>
+> HatchZip 是开源软件（MIT 或 Apache-2.0 许可），可在 hatchzip.dev 免费下载。Microsoft Store 版本是同一个应用，由 Microsoft 签名，并由 Store 自动更新。在这里购买可以支持它的开发。
+
+The right-click entries are English in every language: the package
+declares them without translations. Translating them means adding a
+`resources.pri` string table; not done yet.
+
+## Short feature list (up to 20, one line each)
+
+1. Extracts in place: needs room for the files, not the archive too
+2. ZIP, 7z, RAR, tar and split archives
+3. Checks the space before it starts
+4. Resumes after a stop or crash
+5. Checks every file's CRC
+6. Right-click Extract here in File Explorer
+7. Command line tool included
+8. No network access, no telemetry
+
+## What's different from the free GitHub build
+
+Put this in the description (it is, in the last paragraph above) and in the
+FAQ on the site if one is added:
+
+- **Signed by Microsoft.** The Store signs the package, and Windows installs
+  it like any other Store app. The GitHub downloads for Windows are not code
+  signed yet.
+- **Updates through the Store**, automatically, like any Store app.
+- **Supports the developer.** Every feature is in both; nothing is held back
+  from the free build, and nothing will be.
+
+## Price and trial (decided)
+
+- **Base price: 9.99 USD tier.** In Partner Center, Pricing and
+  availability, Base price, pick the 9.99 USD tier. After the 15% Store fee
+  that leaves about 8.49 USD per sale, before taxes.
+- **Per-market prices**, set in the same section: select a market, Create,
+  then pick a tier or enter a free-form price in the local currency (a
+  free-form price is for one market at a time, not a market group).
+  [Set and schedule app pricing](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/schedule-pricing-changes)
+  - India: about ₹199. Pick the nearest tier the list offers, or enter 199
+    as a free-form INR price.
+  - China: about ¥39. Pick the nearest tier, or enter 39 as a free-form CN
```

**File**: `packaging/msstore/make-assets.py` (added, +103/-0)
```diff
@@ -0,0 +1,103 @@
+#!/usr/bin/env python3
+"""Renders the logos the Microsoft Store package needs from the app icon.
+
+    python3 -I packaging/msstore/make-assets.py
+
+Needs rsvg-convert (librsvg) and, if it's installed, uses oxipng to shrink
+the files. The PNGs are committed, like the rest of the icon set, so
+building the package never needs librsvg.
+
+The icon is drawn on a 16 px grid (see assets/icon/hatchzip.svg), so each
+logo places it at a multiple of 16 px on a whole pixel, centred on a
+transparent canvas of the size Windows asks for. 16 and 24 px use their own
+pixel-fitted drawings. Every file goes in packaging/msstore/Assets/, named
+the way MakePri reads scale and target-size qualifiers.
+"""
+
+import re
+import shutil
+import subprocess
+import sys
+import tempfile
+from pathlib import Path
+
+HERE = Path(__file__).resolve().parent
+ICON = HERE.parent.parent / "assets" / "icon"
+OUT = HERE / "Assets"
+
+SCALES = [100, 125, 150, 200, 400]
+# The sizes File Explorer, the taskbar and Start ask for; 256 is the one
+# Explorer's large icon view uses.
+TARGET_SIZES = [16, 24, 32, 48, 256]
+
+# name, width and height at scale 100, how much of the shorter side the
+# icon may fill. The Store logo and the app list icon are the icon itself;
+# tiles keep the margin Windows' own tiles have.
+LOGOS = [
+    ("StoreLogo", 50, 50, 1.0),
+    ("Square44x44Logo", 44, 44, 1.0),
+    ("Square150x150Logo", 150, 150, 0.66),
+    ("Wide310x150Logo", 310, 150, 0.66),
+    ("SmallTile", 71, 71, 0.66),
+    ("LargeTile", 310, 310, 0.66),
+]
+
+
+def drawing(size: int) -> tuple[Path, int]:
+    """The drawing to use for an icon of at most `size` px, and its size."""
+    if size < 24:
+        return ICON / "hatchzip-16.svg", 16
+    if size < 32:
+        return ICON / "hatchzip-24.svg", 24
+    return ICON / "hatchzip.svg", size // 16 * 16
+
+
+def inner(svg: Path) -> tuple[str, str]:
+    text = svg.read_text()
+    view_box = re.search(r'viewBox="([^"]+)"', text).group(1)
+    body = re.search(r"<svg[^>]*>(.*)</svg>", text, re.S).group(1)
+    return view_box, body
+
+
+def render(width: int, height: int, fill: float, out: Path, tmp: Path) -> None:
+    svg, size = drawing(int(min(width, height) * fill))
+    view_box, body = inner(svg)
+    x, y = (width - size) // 2, (height - size) // 2
+    wrapper = tmp / "logo.svg"
+    wrapper.write_text(
+        f'<svg xmlns="http://www.w3.org/2000/svg" width="{width}" height="{height}">'
+        f'<svg x="{x}" y="{y}" width="{size}" height="{size}" viewBox="{view_box}">'
+        f"{body}</svg></svg>"
+    )
+    subprocess.run(["rsvg-convert", "-o", str(out), str(wrapper)], check=True)
+
+
+def main() -> int:
+    if not shutil.which("rsvg-convert"):
+        print("rsvg-convert not found; install librsvg", file=sys.stderr)
+        return 1
+    if OUT.exists():
+        shutil.rmtree(OUT)
+    OUT.mkdir()
+    with tempfile.TemporaryDirectory() as t:
+        tmp = Path(t)
+        for name, w, h, fill in LOGOS:
+            for scale in SCALES:
+                sw, sh = round(w * scale / 100), round(h * scale / 100)
+                render(sw, sh, fill, OUT / f"{name}.scale-{scale}.png", tmp)
+        # Unplated icons, drawn with no tile behind them, for the taskbar and
+        # Explorer. The icon has its own background, so the light-theme
+        # variant is the same picture.
+        for size in TARGET_SIZES:
+            first = OUT / f"Square44x44Logo.targetsize-{size}.png"
+            render(size, size, 1.0, first, tmp)
+            for form in ("altform-unplated", "altform-lightunplated"):
+                shutil.copy(first, OUT / f"Square44x44Logo.targetsize-{size}_{form}.png")
+    if shutil.which("oxipng"):
+        subprocess.run(["oxipng", "-q", "-o", "4", "--strip", "all", *map(str, OUT.glob("*.png"))], check=True)
+    print(f"wrote {len(list(OUT.glob('*.png')))} files in {OUT}")
+    return 0
+
+
+if __name__ == "__main__":
+    sys.exit(main())
```

**File**: `packaging/msstore/test-msix.ps1` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+# Installs the test-signed package the way a Store install lays it out,
+# runs the command line through its `hatchzip` and `hz` aliases, checks the
+# right-click verbs were registered, and removes it again. Needs an
+# administrator shell, to trust the throwaway certificate for the machine.
+#
+#   packaging\msstore\test-msix.ps1 dist\HatchZip-x64-test.msix dist\HatchZip-x64-test.cer 0.1.14
+
+param(
+    [Parameter(Mandatory)] [string] $Msix,
+    [Parameter(Mandatory)] [string] $Certificate,
+    [Parameter(Mandatory)] [string] $Version
+)
+
+$ErrorActionPreference = 'Stop'
+$root = Resolve-Path (Join-Path $PSScriptRoot '..\..')
+$aliases = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps'
+
+$problems = [Collections.Generic.List[string]]::new()
+function Check([bool] $ok, [string] $problem) {
+    if (-not $ok) { $problems.Add($problem); Write-Host "FAIL: $problem" }
+}
+
+$name = ([xml](Get-Content -Raw (Join-Path $PSScriptRoot 'AppxManifest.xml'))).Package.Identity.Name
+$trusted = Import-Certificate -FilePath $Certificate -CertStoreLocation Cert:\LocalMachine\TrustedPeople
+try {
+    Add-AppxPackage -Path $Msix
+    $package = Get-AppxPackage -Name $name
+    if (-not $package) { throw "$name is not installed" }
+    Write-Host "installed $($package.PackageFullName) in $($package.InstallLocation)"
+    $apps = @((Get-AppxPackageManifest $package).Package.Applications.Application)
+    Write-Host "applications: $($apps.Id -join ', ')"
+    Check ($apps.Count -eq 1) "expected one application, found $($apps.Count)"
+
+    foreach ($exe in 'hatchzip.exe', 'hz.exe') {
+        $alias = Join-Path $aliases $exe
+        Check (Test-Path $alias) "no $exe alias in $aliases"
+        if (Test-Path $alias) {
+            $out = (& $alias --version | Out-String).Trim()
+            Write-Host "$exe --version: $out"
+            Check ($out -match [regex]::Escape($Version)) "$exe --version printed '$out', expected $Version"
+        }
+    }
+
+    # The release smoke test, through the alias: a ZIP and the RAR fixtures
+    # extracted in place and compared byte for byte.
+    $alias = Join-Path $aliases 'hatchzip.exe'
+    & python (Join-Path $root '.github\scripts\smoke.py') $alias
+    Check ($LASTEXITCODE -eq 0) "the smoke test through the alias exited with $LASTEXITCODE"
+
+    Check (Test-Path (Join-Path $package.InstallLocation 'hatchzip-gui.exe')) 'hatchzip-gui.exe is not in the package'
+    Check (Test-Path (Join-Path $package.InstallLocation 'resources.pri')) 'resources.pri is not in the package'
+
+    # Windows registers the association as a per-package ProgID, listed under
+    # each type's OpenWithProgids, with the verbs under its Shell key.
+    $progIds = (Get-Item 'Registry::HKEY_CURRENT_USER\Software\Classes\.zip\OpenWithProgids' -ErrorAction SilentlyContinue).Property |
+        Where-Object { $_ -like 'AppX*' }
+    $verbs = $progIds |
+        ForEach-Object { Get-ChildItem "Registry::HKEY_CLASSES_ROOT\$_\Shell" -ErrorAction SilentlyContinue } |
+        Where-Object { $_.PSChildName -in 'ExtractHere', 'ExtractFiles', 'ExtractTo', 'ExtractHereKeep', 'Test' } |
+        ForEach-Object PSChildName | Sort-Object -Unique
+    Write-Host "right-click verbs registered: $($verbs -join ', ')"
+    Check ($verbs.Count -eq 5) "expected 5 right-click verbs, found $($verbs.Count)"
+} finally {
+    Get-AppxPackage -Name $name | Remove-AppxPackage
+    Remove-Item -Force "Cert:\LocalMachine\TrustedPeople\$($trusted.Thumbprint)"
+}
+
+Check (-not (Test-Path (Join-Path $aliases 'hatchzip.exe'))) 'the hatchzip alias is still there after removing the package'
+if ($problems.Count) { throw "test-msix: $($problems -join '; ')" }
+Write-Host 'the package installs, runs through its aliases, and removes cleanly'
```

#### Recent Merged Pull Requests:
- **PR #335** (2026-12-10): fix(core): read an .sfv file that starts with a byte order mark (@Xeltic69)
- **PR #334** (2026-12-10): ci: ignore site-only pushes to main (@utkarsh777-wins)
- **PR #333** (2026-12-10): feat: ask for support once after a large extraction, and list the ways to pay (@xevrion)
- **PR #331** (2026-12-10): feat(packaging): build a Microsoft Store package (@xevrion)
- **PR #330** (2026-12-10): fix(core): leave out a 7z time the system cannot hold instead of panicking (@Xeltic69)
- **PR #329** (2026-12-10): fix(core): extract a GNU incremental tar's folders instead of refusing them (@Xeltic69)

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

## X. core): leave out a 7z time the system cannot hold instead of panicking

**RULE**:
When implementing operations in `crates/core/src/archive/sevenz.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8902a5f6`: core): leave out a 7z time the system cannot hold instead of panicking. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/archive/sevenz.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::fsutil;
    // A FILETIME, as in a ZIP's NTFS field. sevenz-rust2's own conversion
    // panics on a time `SystemTime` can't hold, which on Windows is any
    // from 2^63 on.
        .then(|| u64::from(f.last_modified_date()))
        .and_then(fsutil::from_filetime);
    /// A 7z time is a FILETIME, which goes up to 2^64 - 1, while Windows'
    /// `SystemTime` ends at 2^63. Such a time is left out, as the same
    /// time in a ZIP's NTFS field is, rather than stopping the program.
    #[test]
    fn a_modification_time_the_system_cannot_hold_is_left_out() {
        let mut f = ArchiveEntry::new_file("late.txt");
        f.has_last_modified_date = true;
        for ticks in [1 << 63, u64::MAX] {
            f.last_modified_date = ticks.into();
            assert_eq!(item(&f).unwrap().mtime, fsutil::from_filetime(ticks));
        }
        f.last_modified_date = 133_000_000_000_000_000.into();
        let mtime = item(&f).unwrap().mtime.unwrap();
        assert_eq!(fsutil::epoch_secs(mtime), Some(1_655_526_400));
    }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::time::SystemTime;
        .then(|| SystemTime::from(f.last_modified_date()));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8902a5f6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
