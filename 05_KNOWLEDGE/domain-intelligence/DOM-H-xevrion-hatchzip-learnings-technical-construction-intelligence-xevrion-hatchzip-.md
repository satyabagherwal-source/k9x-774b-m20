# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xevrion-hatchzip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xevrion-hatchzip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T03:46:16.426Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xevrion-hatchzip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xevrion-hatchzip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T03:46:16.426Z`  
> **Learning ID**: `LEARN-EVO-xevrion-hatchzip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xevrion-hatchzip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xevrion-hatchzip-learnings.md`  
> **Source**: github ([https://github.com/xevrion/hatchzip](https://github.com/xevrion/hatchzip))  
> **Source Version**: `1382e0b8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T03:46:03.056Z  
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
> **Harvest Timestamp**: 2026-12-09T03:46:03.048Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xevrion/hatchzip`
- **Description**: HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split archives in place, so it needs free space for the extracted files only. Desktop app and CLI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 3546 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/src/archive/bound_volume.rs`
```
use std::fs::File;
use std::io::{self, Read, Seek, SeekFrom};
#[cfg(feature = "rar")]
use std::sync::OnceLock;

use serde::{Deserialize, Serialize};
#[cfg(feature = "rar")]
use sha2::{Digest, Sha256};

use crate::platform;

const PREFIX_LEN: usize = 64;
#[cfg(feature = "rar")]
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
    #[cfg(feature = "rar")]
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
    #[cfg(feature = "rar")]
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

    #[cfg(feature = "rar")]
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

    #[cfg(not(feature = "rar"))]
    fn check_fingerprint(&self, _file: &File, _available: u64) -> io::Result<bool> {
        Err(io::Error::other("this build cannot verify RAR volumes"))
    }
}

/// A kept volume never shrinks, so both ends remain available. Small
/// volumes are hashed in full and large ones require only bounded reads.
#[cfg(feature = "rar")]
pub(crate) fn kept_sample(mut file: &File, len: u64) -> io::Result<[u8; 32]> {
    if file.metadata()?.len() != len {
        return Err(io::Error::other("the original RAR volume length changed"));
    }
    let prefix = len.min(SAMPLE_LEN as u64) as usize;
    let suffix = (len - prefix as u64).min(SAMPLE_LEN as u64) as usize;
    let mut bytes = vec![0; prefix];
    read_into(file, &mut bytes)?;
    let mut digest = Sha256::new();
    digest.update(&bytes);
    file.seek(SeekFrom::Start(len - suffix as u64))?;
    file.read_exact(&mut bytes[..suffix])?;
    digest.update(&bytes[..suffix]);
    Ok(digest.finalize().into())
}

fn check_link_count(file: &File) -> io::Result<()> {
    if platform::file_link_count(file)? != 1 {
        return Err(io::Error::other("the archive volume has another hard link"));
    }
    Ok(())
}

fn read_into(mut file: &File, bytes: &mut [u8]) -> io::Result<()> {
    file.seek(SeekFrom::Start(0))?;
    file.read_exact(bytes)
}

#[cfg(all(test, feature = "rar"))]
mod tests {
    use super::*;
    use std::io::Write;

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
#[cfg(feature = "rar")]
mod rar;
pub mod resumable;
mod sevenz;
// The engine starts walking blocks with it in a later change.
#[allow(dead_code)]
mod sevenz_walk;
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

/// A RAR volume is missing from the sequence. Front ends can name the
/// expected part without parsing the diagnostic.
#[derive(Debug)]
pub struct MissingRarVolume {
    pub expected: PathBuf,
}

impl std::fmt::Display for MissingRarVolume {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(
            f,
            "{} is missing. Put every volume in one folder and try again. Nothing was modified",
            self.expected.display()
        )
    }
}

impl std::error::Error for MissingRarVolume {}

/// A paused RAR extraction needs a volume at a new location.
#[derive(Debug)]
pub struct MovedRarVolume {
    pub expected: PathBuf,
}

impl std::fmt::Display for MovedRarVolume {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(
            f,
            "{} is missing and still holds remaining RAR data. Reconnect the drive or return the original volume to continue",
            self.expected.display()
        )
    }
}

impl std::error::Error for MovedRarVolume {}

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
        r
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
    Codec, Damaged, Format, Item, Kind, MissingRarVolume, Opened, PasswordCheck, PasswordNeeded,
    Sink, Stream, Unit, Worker, WrongPassword, is_symlink_mode, safe_path,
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

### Core Architecture Module: `crates/core/src/archive/sevenz_walk.rs`
```
//! Our own decode of a 7z block that is LZMA2 and nothing else, as a
//! [`SolidWalker`]: from the block's start or from a chunk that resets the
//! dictionary, the block's output split into its files by the header's
//! sizes, each file's CRC-32 checked as it ends.
//!
//! sevenz-rust2's `BlockDecoder` can only begin at the start of a block, so
//! a block that restarts in the middle needs a chain of our own. This one
//! is small because only lzma-rust2's `Lzma2Reader::new` is used, which is
//! all a fresh decoder needs at a reset chunk: nothing from before it.

use std::io::{self, Read, Seek, SeekFrom};

use anyhow::{Context, Result, anyhow, bail};
use lzma_rust2::Lzma2Reader;

use super::lzma2;
use super::targz::{BUF, CodecKind, Event, StreamPoint, TarAt};
use super::{Item, Kind, SolidWalker, WrongChecksum};
use crate::fsutil;
use crate::journal::Resume;

/// The longest link target read. Paths do not run past this on any system
/// that has them, and the size comes from an archive nobody vouches for.
const LINK_MAX: u64 = 64 * 1024;

/// A file of the block, in the order its data comes.
pub(super) struct File {
    pub item: Item,
    /// The CRC-32 the header records, if it records one.
    pub crc: Option<u32>,
}

/// What the walk needs to know about a block.
pub(super) struct Block {
    /// Where the LZMA2 stream begins in the archive, and its length.
    pub start: u64,
    pub len: u64,
    /// What the stream decodes to: the files' sizes added up.
    pub output: u64,
    /// The dictionary size the coder's property byte names.
    pub dict: u32,
    /// The stream's restart points, from [`lzma2::map`].
    pub points: Vec<lzma2::Point>,
    pub files: Vec<File>,
}

/// The file being handed out.
struct Open {
    index: usize,
    left: u64,
    crc: crc32fast::Hasher,
}

pub(super) struct Walker<R: Read> {
    decoder: Lzma2Reader<io::Take<R>>,
    block: Block,
    /// Offset in the block's output where each file begins.
    starts: Vec<u64>,
    buf: Vec<u8>,
    /// Offset in the block's output of the next byte.
    out: u64,
    next_file: usize,
    /// A file a resumed run continues: how much of it is written and the
    /// CRC-32 of that, used when the file is started.
    resumed: Option<(u64, u32)>,
    open: Option<Open>,
    next_point: usize,
    /// The point the last `Point` event stood for.
    at: Option<lzma2::Point>,
    ended: bool,
}

impl<R: Read + Seek> Walker<R> {
    /// Decodes `block` from its start, or from the point `from` names. A
    /// resume point that does not match the block is refused before
    /// anything is read.
    pub(super) fn new(mut reader: R, block: Block, from: Option<&Resume>) -> Result<Self> {
        let mut starts = Vec::with_capacity(block.files.len());
        let mut total = 0u64;
        for f in &block.files {
            starts.push(total);
            total = total
                .checked_add(f.item.size)
                .ok_or_else(|| anyhow!("this 7z archive's header is inconsistent"))?;
        }
        if total != block.output {
            bail!("this 7z archive's header is inconsistent");
        }

        let (mut packed, mut out, mut next_file) = (0, 0, 0);
        let mut resumed = None;
        if let Some(r) = from {
            let s = r
                .stream
                .as_ref()
                .filter(|s| s.kind == CodecKind::SevenZ)
                .ok_or_else(|| {
                    anyhow!("the journal's resume point does not belong to a 7z block")
                })?;
            let invalid = || anyhow!("the journal's resume point does not match the 7z block");
            packed = (r.bit / 8).checked_sub(block.start).ok_or_else(invalid)?;
            if r.bit % 8 != 0
                || !block
                    .points
                    .iter()
                    .any(|p| p.packed == packed && p.output == s.tar_pos)
            {
                return Err(invalid());
            }
            out = s.tar_pos;
            match &s.at {
                TarAt::Boundary if r.written == 0 => {
                    next_file = starts
                        .iter()
                        .position(|&st| st == out)
                        .ok_or_else(invalid)?;
                }
                TarAt::File {
                    path,
                    size,
                    data_start,
                    ..
                } => {
                    next_file = block
                        .files
                        .iter()
                        .zip(&starts)
                        .position(|(f, st)| {
                            st == data_start
                                && f.item.path == *path
                                && f.item.size == *size
                                && f.item.kind == Kind::File
                        })
                        .ok_or_else(invalid)?;
                    if out.checked_sub(*data_start) != Some(r.written) || r.written >= *size {
                        return Err(invalid());
                    }
                    resumed = Some((r.written, r.crc));
                }
                _ => return Err(invalid()),
            }
        }
        let next_point = block.points.partition_point(|p| p.output <= out);

        reader
            .seek(SeekFrom::Start(
                block
                    .start
                    .checked_add(packed)
                    .ok_or_else(|| anyhow!("this 7z archive's header is inconsistent"))?,
            ))
            .context("reading the 7z block")?;
        let decoder = Lzma2Reader::new(reader.take(block.len - packed), block.dict, None);
        Ok(Self {
            decoder,
            block,
            starts,
            buf: vec![0; BUF],
            out,
            next_file,
            resumed,
            open: None,
            next_point,
            at: None,
            ended: false,
        })
    }

    /// Whether a restart point lies exactly here, and if so, takes it.
    fn point_here(&mut self) -> bool {
        while self
            .block
            .points
            .get(self.next_point)
            .is_some_and(|p| p.output < self.out)
        {
            self.next_point += 1;
        }
        match self.block.points.get(self.next_point) {
            Some(p) if p.output == self.out => {
                self.at = Some(*p);
                self.next_point += 1;
                true
            }
            _ => false,
        }
    }

    pub(super) fn next(&mut self, max: usize) -> Result<Event<'_>> {
        if let Some(open) = &self.open {
            if open.left == 0 {
                let open = self.open.take().expect("checked above");
                let file = &self.block.files[open.index];
                if file.crc.is_some_and(|crc| crc != open.crc.finalize()) {
                    return Err(anyhow::Error::new(WrongChecksum))
                        .with_context(|| format!("checking '{}'", file.item.path.display()));
                }
                return Ok(Event::FileEnd);
            }
            if self.point_here() {
                return Ok(Event::Point);
            }
            let open = self.open.as_mut().expect("checked above");
            let mut n = max.min(self.buf.len()).min(clamp(open.left));
            if let Some(p) = self.block.points.get(self.next_point) {
                n = n.min(clamp(p.output - self.out));
            }
            let n = self
                .decoder
                .read(&mut self.buf[..n.max(1)])
                .context("decoding a 7z block")?;
            if n == 0 {
                bail!("the 7z block ends before its files do");
            }
            open.crc.update(&self.buf[..n]);
            open.left -= n as u64;
            self.out += n as u64;
            return Ok(Event::Data(&self.buf[..n]));
        }

        if self.next_file == self.block.files.len() {
            if !self.ended {
                let mut more = [0u8; 1];
                if self
                    .decoder
                    .read(&mut more)
                    .context("decoding a 7z block")?
                    != 0
                {
                    bail!("the 7z block holds more than its files");
                }
                self.ended = true;
            }
            return Ok(Event::End);
        }
        if self.point_here() {
            return Ok(Event::Point);
        }
        let index = self.next_file;
        self.next_file += 1;
        let item = self.block.files[index].item.clone();
        match item.kind {
            Kind::File => {
                let (done, crc) = self.resumed.take().unwrap_or((0, 0));
                self.open = Some(Open {
                    index,
                    left: item.size - done,
                    crc: crc32fast::Hasher::new_with_initial(crc),
                });
                Ok(Event::Entry {
                    item,
                    link: None,
                    done,
                })
            }
            Kind::Symlink => {
                if item.size > LINK_MAX {
                    bail!(
                        "the link '{}' has a target of {} bytes, which is too long",
                        item.path.display(),
                        item.size
                    );
                }
                let mut target = vec![0; item.size as usize];
                self.decoder
                    .read_exact(&mut target)
                    .context("decoding a 7z block")?;
                self.out += item.size;
                let crc = self.block.files[index].crc;
                if crc.is_some_and(|crc| crc != crc32fast::hash(&target)) {
                    return Err(anyhow::Error::new(WrongChecksum))
                        .with_context(|| format!("checking '{}'", item.path.display()));
                }
                Ok(Event::Entry {
                    item,
                    link: Some(target),
         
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

### Incident Patch 1: `a7ddd9b9` (2026-12-08)
**Commit Message**: fix(core): catch empty zero-offset and long-comment ZIP64 end records in place (#268)

* fix(core): catch empty zero-offset and long-comment ZIP64 end records in place

* test(core): cover 0-entry broken comment record and ZIP64 size overflow

**File**: `crates/core/src/archive/zip.rs` (modified, +101/-41)
```diff
@@ -460,21 +460,7 @@ fn refuse_lone_segment(storage: &Storage) -> Result<()> {
     {
         // Searched for in what was read, so a self-extractor's offsets do
         // not matter; else where the locator says, if it ends there.
-        let found = match zip64_end_in(&t, l) {
-            Some(i) => Some(t[i..i + 56].to_vec()),
-            None => {
-                let loc_at = len - want + l as u64;
-                u64_at(&t, l + 8)
-                    .filter(|&o| o.checked_add(56).is_some_and(|e| e <= loc_at))
-                    .and_then(|o| Some((o, read_at(&mut r, o, 56).ok()?)))
-                    .filter(|(o, b)| {
-                        u32_at(b, 0) == Some(ZIP64_EOCD)
-                            && u64_at(b, 4).and_then(|n| o.checked_add(12)?.checked_add(n))
-                                == Some(loc_at)
-                    })
-                    .map(|(_, b)| b)
-            }
-        };
+        let found = zip64_end_for_locator(&mut r, &t, len - want, l).map(|(_, rec)| rec);
         if let Some(rec) = found {
             if this == 0xFFFF {
                 this = u32_at(&rec, 16).unwrap_or(0xFFFF);
@@ -505,19 +491,29 @@ fn refuse_lone_segment(storage: &Storage) -> Result<()> {
 /// that record as other tools do; only cutting it needs the doubt settled.
 /// The rule is the one [`rebuild_index`] applies to the saved tail.
 fn index_doubt<R: Read + Seek>(storage: &Storage, zip: &ZipArchive<R>) -> Result<Option<String>> {
-    if zip.is_empty() && zip.central_directory_start() > zip.offset() {
-        return Ok(Some(
-            "this ZIP's index names no entries, yet the file holds data before it, so \
-             extracting it in place would only delete it. Nothing was modified"
-                .into(),
-        ));
-    }
     let len = storage.original_len();
     let want = len.min(END_SEARCH);
     let base = len - want;
     let mut r = storage.reader(None);
     let t = read_at(&mut r, base, want as usize)?;
     let candidates = eocd_candidates(&t);
+    if zip.is_empty() {
+        let end_start = match candidates.first() {
+            Some(&at) if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) => {
+                zip64_end_for_locator(&mut r, &t, base, at - 20)
+                    .map_or(base + at as u64, |(o, _)| o)
+            }
+            Some(&at) => base + at as u64,
+            None => 0,
+        };
+        if end_start > 0 || zip.central_directory_start() > zip.offset() {
+            return Ok(Some(
+                "this ZIP's index names no entries, yet the file holds data before it, so \
+                 extracting it in place would only delete it. Nothing was modified"
+                    .into(),
+            ));
+        }
+    }
     if candidates.len() < 2 {
         return Ok(None);
     }
@@ -530,22 +526,18 @@ fn index_doubt<R: Read + Seek>(storage: &Storage, zip: &ZipArchive<R>) -> Result
     // lowest, as far back as a saved tail may reach. A record whose
     // directory lies further back is not counted as holding together.
     let lowest = len.saturating_sub(crate::engine::max_tail());
-    let claimed = |at: usize| -> Option<u64> {
-        let (end, size) = if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) {
-            let record = zip64_end_in(&t, at - 20)?;
-            (record, u64_at(&t, record + 40)?)
+    let mut from = base;
+    for &at in &candidates {
+        let claimed = if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) {
+            zip64_end_for_locator(&mut r, &t, base, at - 20)
+                .and_then(|(end, rec)| end.checked_sub(u64_at(&rec, 40)?))
         } else {
-            (at, u64::from(u32_at(&t, at + 12)?))
+            u32_at(&t, at + 12).and_then(|s| (base + at as u64).checked_sub(u64::from(s)))
         };
-        (base + end as u64).checked_sub(size)
-    };
-    let from = candidates
-        .iter()
-        .filter_map(|&at| claimed(at))
-        .filter(|&start| start >= lowest)
-        .min()
-        .unwrap_or(base)
-        .min(base);
+        if let Some(start) = claimed.filter(|&start| start >= lowest) {
+            from = from.min(start);
+        }
+    }
     let all = read_at(&mut r, from, (len - from) as usize)?;
     let holding = candidates
         .iter()
@@ -589,10 +581,30 @@ fn eocd_candidates(t: &[u8]) -> Vec<usize> {
 fn zip64_end_in(t: &[u8], locator: usize) -> Option<usize> {
     (0..locator.saturating_sub(55)).rev().find(|&i| {
         u32_at(t, i) == Some(ZIP64_EOCD)
-            && u64_at(t, i + 4).is_some_and(|n| i as u64 + 12 + n == locator as u64)
+            && u64_at(t, i + 4).and_then(|n| (i as u64).checked_add(12)?.checked_add(n))
+                == Some(locator as u64)
     })
 }
 
+/// File offset and 56-byte fixed header of the ZIP64 end record named by the
+/// locator at `locator` in `t` (where `t` begins at `base`).
+fn zip64_end_for_locator(
+    r: &mut Reader,
+    t: &[u8],
+    base: u64,
+    locator: usi
```

---

### Incident Patch 2: `b3e04b97` (2026-12-08)
**Commit Message**: feat(core): build the core for Android (#283)

* feat(core): build the core for Android

Android's kernel is Linux, so platform/android.rs takes linux.rs and
replaces what differs: a direct flock for open_exclusive, since std's
File::try_lock is unsupported there; no state folder until the app names
one; a flush per file, since syncfs does not reach the disk through
shared storage's FUSE; and fallocate64 for punching, whose offsets stay
64 bits on 32-bit ARM.

CI lints the core without RAR for aarch64, armv7 and x86_64 Android with
the runner's newest NDK, which must be r28 or later.

* fix(core): leave the environment lookup out of Android builds

**File**: `.github/workflows/ci.yml` (modified, +52/-1)
```diff
@@ -162,13 +162,64 @@ jobs:
           arguments: ${{ matrix.arguments }}
           command-arguments: --hide-inclusion-graph
 
+  # The core for the three Android ABIs an app ships, linted only: nothing
+  # runs on Android yet. Without RAR, since UnRAR opens archives by name and
+  # an app gets the archive as a descriptor. zstd's C source needs the NDK's
+  # compiler. The runner has several NDKs and its ANDROID_NDK_HOME is not the
+  # newest, so the newest is taken and must be r28 or later.
+  android:
+    name: clippy (${{ matrix.target }})
+    needs: changes
+    if: needs.changes.outputs.code == 'true'
+    runs-on: ubuntu-24.04
+    timeout-minutes: 20
+    strategy:
+      fail-fast: false
+      matrix:
+        include:
+          - target: aarch64-linux-android
+            compiler: aarch64-linux-android
+          - target: armv7-linux-androideabi
+            compiler: armv7a-linux-androideabi
+          - target: x86_64-linux-android
+            compiler: x86_64-linux-android
+    steps:
+      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
+        with:
+          persist-credentials: false
+      - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
+        with:
+          key: ${{ matrix.target }}
+      # The compiler for Android 11 (API 30), the oldest the app supports.
+      - name: NDK compiler
+        env:
+          TARGET: ${{ matrix.target }}
+          COMPILER: ${{ matrix.compiler }}
+        run: |
+          ndk=${ANDROID_NDK_LATEST_HOME:?the runner image has no NDK}
+          version=$(sed -n 's/^Pkg.Revision *= *//p' "$ndk/source.properties")
+          echo "NDK $version at $ndk"
+          [ "${version%%.*}" -ge 28 ] || { echo "NDK r28 or later is needed" >&2; exit 1; }
+          bin="$ndk/toolchains/llvm/prebuilt/linux-x86_64/bin"
+          cc="$bin/${COMPILER}30-clang"
+          [ -x "$cc" ] || { echo "No NDK compiler at $cc" >&2; exit 1; }
+          var=$(echo "$TARGET" | tr - _)
+          echo "CC_$var=$cc" >> "$GITHUB_ENV"
+          echo "AR_$var=$bin/llvm-ar" >> "$GITHUB_ENV"
+      - run: rustup target add "$TARGET"
+        env:
+          TARGET: ${{ matrix.target }}
+      - run: cargo clippy -p hatchzip-core --all-targets --locked --target "$TARGET" -- -D warnings
+        env:
+          TARGET: ${{ matrix.target }}
+
   # The one check branch protection requires, so adding or renaming a job
   # above never means editing the protection rules. This passes when
   # everything that ran passed, and treats skipped as fine.
   result:
     name: ci result
     if: always()
-    needs: [changes, check, test, deny]
+    needs: [changes, check, test, deny, android]
     runs-on: ubuntu-24.04
     timeout-minutes: 5
     steps:
```

**File**: `AGENTS.md` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ HatchZip extracts archives in place: it extracts an archive's units (ZIP entries
 
 ## Operating systems
 
-- Everything that differs between systems lives in `crates/core/src/platform/`, one file per system (`linux.rs`, `macos.rs`, `windows.rs`, shared Unix code in `unix.rs`) providing the same items.
+- Everything that differs between systems lives in `crates/core/src/platform/`, one file per system (`linux.rs`, `macos.rs`, `windows.rs`, shared Unix code in `unix.rs`) providing the same items. `android.rs` takes `linux.rs` and replaces the items Android does differently.
 - No `cfg(target_os)`, `cfg(windows)` or `cfg!(windows)` outside that module. `cfg(debug_assertions)` for test knobs is fine.
 - CI runs the tests on Linux, macOS and Windows, since nobody develops on the latter two.
 
```

**File**: `crates/core/src/platform/android.rs` (added, +73/-0)
```diff
@@ -0,0 +1,73 @@
+//! Android. The kernel is Linux, so everything not here comes from
+//! `linux.rs`; what is here is what bionic or Android's storage does
+//! differently.
+
+use std::fs::File;
+use std::io;
+use std::os::fd::AsRawFd;
+use std::path::Path;
+
+pub use super::linux::*;
+
+/// Opens the archive for writing and makes sure no other HatchZip run has it.
+/// The lock is advisory, so it never gets in the way of our own readers.
+/// The standard library's `File::try_lock` is unsupported on Android, so
+/// this asks for the same `flock` itself.
+pub fn open_exclusive(path: &Path) -> io::Result<File> {
+    let file = std::fs::OpenOptions::new()
+        .read(true)
+        .write(true)
+        .open(path)?;
+    // SAFETY: the descriptor is open for as long as `file` is.
+    if unsafe { libc::flock(file.as_raw_fd(), libc::LOCK_EX | libc::LOCK_NB) } == 0 {
+        return Ok(file);
+    }
+    let e = io::Error::last_os_error();
+    match e.raw_os_error() {
+        Some(libc::EWOULDBLOCK) => Err(io::ErrorKind::WouldBlock.into()),
+        _ => Err(e),
+    }
+}
+
+/// An app has no home folder to keep state in, and nothing should be
+/// written before the app has said where, so there is none yet.
+pub fn state_dir() -> Option<std::path::PathBuf> {
+    None
+}
+
+/// Shared storage is a FUSE file system, where `syncfs` does not reach the
+/// disk, so each file is flushed on its own as on macOS.
+pub const SYNC_EACH_FILE: bool = true;
+
+pub fn sync_batch(_output: &Path) -> io::Result<()> {
+    Ok(())
+}
+
+/// Frees `len` bytes at `offset` without changing the file's length. Returns
+/// `Ok(false)` when the filesystem can't, as Android 11's shared storage
+/// can't. The kernel zeroes partial blocks at either end and frees the
+/// whole ones in between, so the range needs no alignment.
+///
+/// `fallocate64` rather than `fallocate`, whose `off_t` is 32 bits on 32-bit
+/// Android and would stop at 2 GiB.
+pub fn punch_hole(file: &File, offset: u64, len: u64) -> io::Result<bool> {
+    if len == 0 {
+        return Ok(true);
+    }
+    let (Ok(off), Ok(len)) = (i64::try_from(offset), i64::try_from(len)) else {
+        return Err(io::ErrorKind::InvalidInput.into());
+    };
+    loop {
+        let mode = libc::FALLOC_FL_PUNCH_HOLE | libc::FALLOC_FL_KEEP_SIZE;
+        // SAFETY: the descriptor is open for as long as `file` is.
+        if unsafe { libc::fallocate64(file.as_raw_fd(), mode, off, len) } == 0 {
+            return Ok(true);
+        }
+        let e = io::Error::last_os_error();
+        match e.raw_os_error() {
+            Some(libc::EINTR) => continue,
+            Some(libc::EOPNOTSUPP | libc::ENOSYS) => return Ok(false),
+            _ => return Err(e),
+        }
+    }
+}
```

**File**: `crates/core/src/platform/linux.rs` (modified, +13/-4)
```diff
@@ -1,3 +1,6 @@
+//! Linux. Android runs the same kernel, so `android.rs` takes everything
+//! here except the few items marked for Linux alone.
+
 use std::fs::File;
 use std::io;
 use std::os::fd::AsRawFd;
@@ -8,15 +11,17 @@ pub(crate) use super::unix::decode_rar_path;
 #[cfg(feature = "rar")]
 pub(crate) use super::unix::file_id;
 pub(crate) use super::unix::file_link_count;
+#[cfg(target_os = "linux")]
+pub use super::unix::open_exclusive;
 
 pub use super::unix::{
     LINKS_COME_BACK, allocated_bytes, apply_mode, create_new_no_follow, create_symlink,
     create_symlink_new, device, file_identity, flush_renamed, foreign_owner, is_locked,
     journal_save_orders_renames, link_count, local_parts, local_time, meta_identity, mode_hides,
-    name_problem, names, open_exclusive, open_existing_no_follow, open_folder_no_follow,
-    open_read_no_follow, open_source, path_identity, path_len, read_back_open, read_back_read,
-    remove_same, rename_flushed, same_file, same_filesystem, set_len_now, symlink_is_ours,
-    sync_dir, unlock_file, unlock_folder, unread_cause, zip_link_target, zip_mode,
+    name_problem, names, open_existing_no_follow, open_folder_no_follow, open_read_no_follow,
+    open_source, path_identity, path_len, read_back_open, read_back_read, remove_same,
+    rename_flushed, same_file, same_filesystem, set_len_now, symlink_is_ours, sync_dir,
+    unlock_file, unlock_folder, unread_cause, zip_link_target, zip_mode,
 };
 
 /// Renames `from` to `to`, failing with `AlreadyExists` instead of
@@ -50,6 +55,7 @@ pub fn rename_no_replace(from: &Path, to: &Path) -> io::Result<()> {
 }
 
 /// `$XDG_STATE_HOME/hatchzip`, defaulting to `~/.local/state/hatchzip`.
+#[cfg(target_os = "linux")]
 pub fn state_dir() -> Option<std::path::PathBuf> {
     Some(
         super::absolute_env("XDG_STATE_HOME")
@@ -208,8 +214,10 @@ pub const MAX_PATH_LEN: usize = 4095 - ".hatchzip-part".len();
 
 /// One `syncfs` per batch replaces an fsync per file, which matters when a
 /// batch holds thousands of small files.
+#[cfg(target_os = "linux")]
 pub const SYNC_EACH_FILE: bool = false;
 
+#[cfg(target_os = "linux")]
 pub fn sync_batch(output: &Path) -> io::Result<()> {
     let f = File::open(output)?;
     if unsafe { libc::syncfs(f.as_raw_fd()) } != 0 {
@@ -222,6 +230,7 @@ pub fn sync_batch(output: &Path) -> io::Result<()> {
 /// `Ok(false)` when the filesystem can't, as FAT32 and exFAT can't. The
 /// kernel zeroes partial blocks at either end and frees the whole ones in
 /// between, so the range needs no alignment.
+#[cfg(target_os = "linux")]
 pub fn punch_hole(file: &File, offset: u64, len: u64) -> io::Result<bool> {
     if len == 0 {
         return Ok(true);
```

**File**: `crates/core/src/platform/mod.rs` (modified, +16/-2)
```diff
@@ -1,5 +1,7 @@
 //! Everything that differs between operating systems. Each file provides the
 //! same items; nothing outside this module may use `cfg(target_os)`.
+//! Android, whose kernel is Linux, takes `linux.rs` and replaces the items
+//! that differ in `android.rs`.
 
 use std::fs;
 use std::path::{Path, PathBuf};
@@ -11,11 +13,16 @@ mod unix;
 #[cfg(all(test, unix))]
 pub use unix::link_folder;
 
-#[cfg(target_os = "linux")]
+#[cfg(any(target_os = "linux", target_os = "android"))]
 mod linux;
 #[cfg(target_os = "linux")]
 pub use linux::*;
 
+#[cfg(target_os = "android")]
+mod android;
+#[cfg(target_os = "android")]
+pub use android::*;
+
 #[cfg(target_os = "macos")]
 mod macos;
 #[cfg(target_os = "macos")]
@@ -37,7 +44,12 @@ pub fn ansi_bytes(_s: &str) -> Option<Vec<u8>> {
     None
 }
 
-#[cfg(not(any(target_os = "linux", target_os = "macos", windows)))]
+#[cfg(not(any(
+    target_os = "linux",
+    target_os = "android",
+    target_os = "macos",
+    windows
+)))]
 compile_error!("HatchZip has no platform module for this system yet; add one in src/platform/");
 
 /// What tells whether a file is still the one that was read: its size, its
@@ -97,6 +109,8 @@ impl Lost {
 
 /// An absolute environment variable as a path. Relative values are ignored,
 /// so a crafted variable cannot send profile state into the archive's folder.
+/// Android's state folder comes from the app, never from the environment.
+#[cfg(not(target_os = "android"))]
 pub fn absolute_env(name: &str) -> Option<std::path::PathBuf> {
     std::env::var_os(name)
         .map(std::path::PathBuf::from)
```

**File**: `crates/core/src/platform/unix.rs` (modified, +2/-1)
```diff
@@ -1,4 +1,4 @@
-//! Shared by Linux and macOS.
+//! Shared by Linux, Android and macOS.
 
 use std::fs::{self, File};
 use std::io;
@@ -20,6 +20,7 @@ pub fn same_filesystem(a: &Path, b: &Path) -> bool {
 
 /// Opens the archive for writing and makes sure no other HatchZip run has it.
 /// The lock is advisory, so it never gets in the way of our own readers.
+#[cfg(not(target_os = "android"))]
 pub fn open_exclusive(path: &Path) -> io::Result<File> {
     let file = fs::OpenOptions::new().read(true).write(true).open(path)?;
     match file.try_lock() {
```

---

### Incident Patch 3: `8bfd4136` (2026-12-08)
**Commit Message**: build(deps): bump the minor-and-patch group with 5 updates (#276)

Bumps the minor-and-patch group with 5 updates:

| Package | From | To |
| --- | --- | --- |
| [zstd](https://github.com/gyscos/zstd-rs) | `0.14.4` | `0.14.5` |
| [crc32fast](https://github.com/srijs/rust-crc32fast) | `1.5.5` | `1.5.6` |
| [libz-rs-sys](https://github.com/trifectatechfoundation/zlib-rs) | `0.6.8` | `0.6.9` |
| [sha2](https://github.com/RustCrypto/hashes) | `0.11.1` | `0.11.3` |
| [clap](https://github.com/clap-rs/clap) | `4.6.9` | `4.6.10` |


Updates `zstd` from 0.14.4 to 0.14.5
- [Release notes](https://github.com/gyscos/zstd-rs/releases)
- [Commits](https://github.com/gyscos/zstd-rs/compare/v0.14.4...v0.14.5)

Updates `crc32fast` from 1.5.5 to 1.5.6
- [Commits](https://github.com/srijs/rust-crc32fast/compare/v1.5.5...v1.5.6)

Updates `libz-rs-sys` from 0.6.8 to 0.6.9
- [Release notes](https://github.com/trifectatechfoundation/zlib-rs/releases)
- [Changelog](https://github.com/trifectatechfoundation/zlib-rs/blob/main/docs/release.md)
- [Commits](https://github.com/trifectatechfoundation/zlib-rs/compare/v0.6.8...v0.6.9)

Updates `sha2` from 0.11.1 to 0.11.3
- [Commits](https://github.com/RustCrypto

**File**: `Cargo.lock` (modified, +18/-18)
```diff
@@ -838,19 +838,19 @@ dependencies = [
 
 [[package]]
 name = "clap"
-version = "4.6.9"
+version = "4.6.10"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "844c5c0b65be192cb68d570cca1b21a6444431d24e39c084dc0336177015337c"
+checksum = "50066ca966813ca8957ee15361752f19424a8ff620dbe9c8993d9f99d99b04b3"
 dependencies = [
  "clap_builder",
  "clap_derive",
 ]
 
 [[package]]
 name = "clap_builder"
-version = "4.6.7"
+version = "4.6.10"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ec0797fb7aeb1406c84efac526901f7ec3ead2124f946b494e72879d4b54704d"
+checksum = "a0ed97c96ef4efb3cc84e09fa388df4463e7cc3224ec38d7b1d9e45749333590"
 dependencies = [
  "anstream",
  "anstyle",
@@ -1079,9 +1079,9 @@ dependencies = [
 
 [[package]]
 name = "crc32fast"
-version = "1.5.5"
+version = "1.5.6"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "2b929dd2a135771f40afabd1073f85eed59c800b7c61901e5c254270497dad64"
+checksum = "fd9ae8fcb3ea71b0b26338b4ffb13006bb175de8fd07921089a906ce7e5e6945"
 dependencies = [
  "cfg-if",
 ]
@@ -2955,9 +2955,9 @@ dependencies = [
 
 [[package]]
 name = "libz-rs-sys"
-version = "0.6.8"
+version = "0.6.9"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "434324ee61a8e4a05dd3fdf03d51c073ea7fdaf5a35b2ca33c4ca9f3f37def4a"
+checksum = "f03f646627118e75ffb67077e6c263a188ef0c84092e6459f073bf4d0e8def67"
 dependencies = [
  "zlib-rs",
 ]
@@ -4510,9 +4510,9 @@ dependencies = [
 
 [[package]]
 name = "sha2"
-version = "0.11.1"
+version = "0.11.3"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "47d7069beb7d6ac7b9acd1039986e73443f24234f41074da099d6f994ac9ad19"
+checksum = "820083d430c52864bf834423fc988cbcf61685d6f9d22a765a64e3f6cfe3521c"
 dependencies = [
  "cfg-if",
  "cpufeatures",
@@ -6610,9 +6610,9 @@ dependencies = [
 
 [[package]]
 name = "zlib-rs"
-version = "0.6.8"
+version = "0.6.9"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "b268e58e7c693d7c271f93ffc4ba3b380412554231c85bf61ca7af91042a4112"
+checksum = "aa76918995d776d9dd34d371030be228d021137449771493d56e29f77e4148ac"
 
 [[package]]
 name = "zmij"
@@ -6634,27 +6634,27 @@ dependencies = [
 
 [[package]]
 name = "zstd"
-version = "0.14.4"
+version = "0.14.5"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ad5020ab8f27bfc0024ad0a07aed6bf022a16208f479686fbed4fdd0c85eb0b3"
+checksum = "465cb081cac3a28a84ef547702dba1fe0f4a9f22e4e57a0b675ceee028c2af80"
 dependencies = [
  "zstd-safe",
 ]
 
 [[package]]
 name = "zstd-safe"
-version = "8.3.0"
+version = "8.4.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "5a9ea9cc2576c2fcc104e9cec04f46e3ede564f4fbc206831e4ef7e859a4140d"
+checksum = "9b09bddd92c53b91833f4df03e0ea07e02d8367cfcd15a3b9acda94fc273f793"
 dependencies = [
  "zstd-sys",
 ]
 
 [[package]]
 name = "zstd-sys"
-version = "2.1.3+zstd.1.5.7"
+version = "2.2.0+zstd.1.6.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "f729a06d0257428fd9d997ac8db7e1407bd0262ab016b085b36bc52957c0052d"
+checksum = "c3f4089cda6dda4dc43c43dd9f8964140064fd2f752f3da46c3a483c3c175160"
 dependencies = [
  "cc",
  "pkg-config",
```

#### Recent Merged Pull Requests:
- **PR #302** (2026-12-08): fix(core): flush the new output folder's entry in its parent before the archive is first cut (@xevrion)
- **PR #300** (closed): ci: check DCO sign-off on pull requests (@xevrion)
- **PR #298** (2026-12-08): feat(core): salvage the complete entries of a cut-off ZIP (@xevrion)
- **PR #297** (2026-12-08): feat(cli): ask once for a password several archives share (@xevrion)
- **PR #294** (2026-12-08): docs(site): add guides for large game archives and Steam Deck (@xevrion)
- **PR #293** (2026-12-08): refactor(core): let a unit be the stream, not only the whole archive (@xevrion)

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

## X. core): catch empty zero-offset and long-comment ZIP64 end records in place

**RULE**:
When implementing operations in `crates/core/src/archive/zip.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xevrion/hatchzip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a7ddd9b9`: core): catch empty zero-offset and long-comment ZIP64 end records in place. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/archive/zip.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        let found = zip64_end_for_locator(&mut r, &t, len - want, l).map(|(_, rec)| rec);
    if zip.is_empty() {
        let end_start = match candidates.first() {
            Some(&at) if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) => {
                zip64_end_for_locator(&mut r, &t, base, at - 20)
                    .map_or(base + at as u64, |(o, _)| o)
            }
            Some(&at) => base + at as u64,
            None => 0,
        };
        if end_start > 0 || zip.central_directory_start() > zip.offset() {
            return Ok(Some(
                "this ZIP's index names no entries, yet the file holds data before it, so \
                 extracting it in place would only delete it. Nothing was modified"
                    .into(),
            ));
        }
    }
    let mut from = base;
    for &at in &candidates {
        let claimed = if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) {
            zip64_end_for_locator(&mut r, &t, base, at - 20)
                .and_then(|(end, rec)| end.checked_sub(u64_at(&rec, 40)?))
            u32_at(&t, at + 12).and_then(|s| (base + at as u64).checked_sub(u64::from(s)))
        if let Some(start) = clai
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let found = match zip64_end_in(&t, l) {
            Some(i) => Some(t[i..i + 56].to_vec()),
            None => {
                let loc_at = len - want + l as u64;
                u64_at(&t, l + 8)
                    .filter(|&o| o.checked_add(56).is_some_and(|e| e <= loc_at))
                    .and_then(|o| Some((o, read_at(&mut r, o, 56).ok()?)))
                    .filter(|(o, b)| {
                        u32_at(b, 0) == Some(ZIP64_EOCD)
                            && u64_at(b, 4).and_then(|n| o.checked_add(12)?.checked_add(n))
                                == Some(loc_at)
                    })
                    .map(|(_, b)| b)
            }
        };
    if zip.is_empty() && zip.central_directory_start() > zip.offset() {
        return Ok(Some(
            "this ZIP's index names no entries, yet the file holds data before it, so \
             extracting it in place would only delete it. Nothing was modified"
                .into(),
        ));
    }
    let claimed = |at: usize| -> Option<u64> {
        let (end, size) = if at >= 20 && u32_at(&t, at - 20) == Some(ZIP64_LOCATOR) {
            let record = zip64_end_in(&t, at - 20)?;
            (record, u
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a7ddd9b9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
