# Domain G — Architecture Intelligence: Architecture Intelligence: anshpay-simbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "anshpay-simbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T04:37:43.201Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-anshpay-simbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anshpay-simbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T04:37:43.201Z`  
> **Learning ID**: `LEARN-EVO-anshpay-simbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from anshpay-simbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/anshpay-simbox-learnings.md`  
> **Source**: github ([https://github.com/anshpay/simbox](https://github.com/anshpay/simbox))  
> **Source Version**: `deb97480`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T04:36:41.679Z  
> **Learning ID**: `learn-github-anshpay-simbox`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): anshpay/simbox

> **Canonical Artifact**: `07_PROJECT_LEARNING/anshpay-simbox-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/anshpay/simbox](https://github.com/anshpay/simbox))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T04:36:41.671Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `anshpay/simbox`
- **Description**: Run Apple's ecosystem at near-native speed on Linux, zero-VM iOS/iPadOS/watchOS/tvOS 27.2 simulators, Mac-free SwiftUI/XCTest dev, and 316ms instant-wake macOS KVM.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 2115 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/simbox/cli/engine.py`
```
"""CLI registration and handler for ``simbox engine``."""

from __future__ import annotations

import argparse
from typing import TYPE_CHECKING, Any

from simbox.cli.common import print_json, resolve_attr
from simbox.cli.formatting import (
    format_engine_status,
    format_lib_checks,
    format_x86sim_install_status,
)
from simbox.compat import check_upstream_compatibility
from simbox.errors import SimboxError
from simbox.paths import SimboxPaths

if TYPE_CHECKING:
    from simbox.config import SimboxConfig


def register_engine_parsers(
    subparsers: argparse._SubParsersAction[Any],
    json_parent: argparse.ArgumentParser,
) -> None:
    engine_parser = subparsers.add_parser(
        "engine",
        help="Manage reims-vgpu (macOS VM) and x86sim (Linux-native iOS 27.2) engines.",
    )
    engine_sub = engine_parser.add_subparsers(dest="engine_cmd", required=True)

    engine_status = engine_sub.add_parser(
        "status", parents=[json_parent], help="Show installed engine status."
    )
    engine_status.add_argument(
        "--backend",
        choices=("reims", "x86sim", "all"),
        default="reims",
        help="Which engine backend to inspect (default: reims).",
    )

    engine_install = engine_sub.add_parser(
        "install", parents=[json_parent], help="Install or update an engine backend."
    )
    engine_install.add_argument(
        "--backend",
        choices=("reims", "x86sim"),
        default="reims",
        help="Engine backend to install: reims (macOS VMs) or x86sim (native iOS 27.2).",
    )
    engine_install.add_argument("--tag", default=None, help="Specific GitHub release tag.")
    engine_install.add_argument(
        "--from-source",
        action="store_true",
        help="Shallow-clone steelbrain/reims-vgpu and run scripts/install-ctl.sh --yes.",
    )
    engine_install.add_argument(
        "--ref",
        default=None,
        help="Git branch/tag/SHA to build when using --from-source (default: master).",
    )
    engine_install.add_argument(
        "--disable-spice",
        action="store_true",
        help="Patch scripts/install-ctl.sh to disable SPICE server (for Arch/OpenSSL-3 hosts).",
    )
    engine_install.add_argument(
        "--native",
        action="store_true",
        help=(
            "Build QEMU and reims-ctl with host-native CPU targeting (-march=native / "
            "-C target-cpu=native; requires --from-source)."
        ),
    )
    engine_install.add_argument(
        "--no-optimize-tcg",
        action="store_true",
        help=(
            "Disable automatic TCG/QEMU source build optimizations "
            "(--disable-qom-cast-debug, liburing, 2 GiB TB cache; requires --from-source)."
        ),
    )
    engine_install.add_argument(
        "--force",
        action="store_true",
        help="Reinstall even if the target release is already present.",
    )
    engine_install.add_argument(
        "--prerelease",
        action="store_true",
        help="Allow pre-release GitHub builds when installing prebuilt engine.",
    )

    engine_sub.add_parser(
        "check-libs",
        parents=[json_parent],
        help="Run ldd on discovered engine binaries to check shared libraries.",
    )


def _observed_release_ref(status: Any) -> str | None:
    """Return the first non-blank string release tag or version recorded on a status object."""
    for attr in ("tag", "version"):
        val = getattr(status, attr, None)
        if isinstance(val, str) and val.strip():
            return val.strip()
    return None


def _check_reims_status_compat(status: Any) -> None:
    """Emit release-tag drift warning only for prebuilt release installs (not --from-source)."""
    if getattr(status, "source", None) == "source":
        return
    check_upstream_compatibility("reims-vgpu", _observed_release_ref(status))


def handle_engine_command(
    paths: SimboxPaths,
    args: argparse.Namespace,
    *,
    config: SimboxConfig | None = None,
) -> int:
    from simbox.config import resolve_option

    if args.engine_cmd == "status":
        if args.backend == "x86sim":
            x_status = resolve_attr("get_x86sim_status")(paths)
            check_upstream_compatibility("x86sim", _observed_release_ref(x_status))
            if args.json:
                print_json(x_status.to_dict())
            else:
                print(format_x86sim_install_status(x_status))
            return 0
        if args.backend == "all":
            reims_status = resolve_attr("get_engine_status")(paths)
            x_status = resolve_attr("get_x86sim_status")(paths)
            _check_reims_status_compat(reims_status)
            check_upstream_compatibility("x86sim", _observed_release_ref(x_status))
            if args.json:
                print_json(
                    {
                        "reims": reims_status.to_dict(),
                        "x86sim": x_status.to_dict(),
                    }
                )
            else:
                print(format_engine_status(reims_status))
                print("")
                print(format_x86sim_install_status(x_status))
            return 0
        status = resolve_attr("get_engine_status")(paths)
        _check_reims_status_compat(status)
        if args.json:
            print_json(status.to_dict())
        else:
            print(format_engine_status(status))
        return 0

    if args.engine_cmd == "install":
        if args.backend == "x86sim":
            unsupported_flags: list[str] = []
            if args.from_source:
                unsupported_flags.append("--from-source")
            if args.ref is not None:
                unsupported_flags.append("--ref")
            if args.disable_spice:
                unsupported_flags.append("--disable-spice")
            if args.native:
                unsupported_flags.append("--native")
            if args.no_optimize_tcg:
                unsupported_flags.append("--no-optimize-tcg")
            if unsupported_flags:
                raise SimboxError(
                    f"{', '.join(unsupported_flags)} cannot be used with --backend x86sim",
                    hint="Use 'simbox engine install --backend x86sim [--tag TAG] [--force]'.",
                )
            effective_tag = resolve_option(
                args.tag,
                env_var="SIMBOX_X86SIM_TAG",
                config_value=config.x86sim_tag if config is not None else None,
                default=None,
            )
            x_status = resolve_attr("install_x86sim")(
                paths,
                tag=effective_tag,
                force=args.force,
                include_prerelease=args.prerelease,
            )
            check_upstream_compatibility("x86sim", _observed_release_ref(x_status))
            if args.json:
                print_json(x_status.to_dict())
            else:
                print(format_x86sim_install_status(x_status))
            return 0

        if args.from_source:
            conflicts: list[str] = []
            if args.tag is not None:
                conflicts.append("--tag")
            if args.force:
                conflicts.append("--force")
            if args.prerelease:
                conflicts.append("--prerelease")
            if conflicts:
                raise SimboxError(
                    f"Cannot combine {', '.join(conflicts)} with --from-source",
                    hint=(
                        "Use --ref <BRANCH|TAG|SHA> with --from-source, or omit "
                        "--from-source for prebuilt releases."
                    ),
                )
            src_kwargs: dict[str, Any] = {"ref": "master" if args.ref is None else args.ref}
            if args.disable_spice:
                src_kwargs["disable_spice"] = True
            if args.native:
                src_kwargs["native_cpu"] = True
            if args.no_optimize_tcg:
                src_kwargs["optimize_tcg"] = False
            status = resolve_attr("install_engine_from_source")(paths, **src_kwargs)
        else:
            src_only: list[str] = []
            if args.ref is not None:
                src_only.append("--ref")
            if args.disable_spice:
                src_only.append("--disable-spice")
            if args.native:
                src_only.append("--native")
            if args.no_optimize_tcg:
                src_only.append("--no-optimize-tcg")
            if src_only:
                raise SimboxError(
                    f"{', '.join(src_only)} can only be used with --from-source",
                    hint=(
                        "Pass --from-source with --ref / --disable-spice / --native / "
                        "--no-optimize-tcg, or use --tag <TAG> for a prebuilt release."
                    ),
                )
            effective_reims_tag = resolve_option(
                args.tag,
                env_var="SIMBOX_REIMS_TAG",
                config_value=config.reims_tag if config is not None else None,
                default=None,
            )
            status = resolve_attr("install_prebuilt_engine")(
                paths,
                tag=effective_reims_tag,
                force=args.force,
                include_prerelease=args.prerelease,
            )
            _check_reims_status_compat(status)
        if args.json:
            print_json(status.to_dict())
        else:
            print(format_engine_status(status))
        return 0

    if args.engine_cmd == "check-libs":
        results = resolve_attr("check_engine_libs")(paths)
        reims_present = any(r.binary_name == "reims-ctl" and r.present for r in results)
        qemu_present = any(r.binary_name.startswith("qemu-system-") and r.present for r in results)
        all_present_ok = all(r.ok for r in results if r.present)
        overall_ok = reims_present and qemu_present and all_present_ok
        if args.json:
            print_json(
                {
                    "ok": overall_ok,
          
```

### Core Architecture Module: `src/simbox/core/__init__.py`
```
"""Shared low-level infrastructure for simbox.

Submodules are intentionally imported explicitly (rather than eagerly re-exported here)
so ``simbox.cli`` preserves fast startup without pulling ``urllib`` or ``tarfile`` early.
"""

from __future__ import annotations

__all__: list[str] = []

```

### Core Architecture Module: `src/simbox/core/archive.py`
```
"""Hardened tar.gz extraction and SHA-256 checksum parsing/verification."""

from __future__ import annotations

import hashlib
import hmac
import os
import re
from pathlib import Path, PurePosixPath

from simbox.errors import ChecksumMismatchError, EngineInstallError, UnsafeArchiveError

MAX_ARCHIVE_MEMBERS = 20_000
MAX_ARCHIVE_UNCOMPRESSED_BYTES = 4 * 1024 * 1024 * 1024  # 4 GiB
SHA256_CHUNK_SIZE = 1024 * 1024  # 1 MiB
_HEX64_RE = re.compile(r"^[0-9a-fA-F]{64}\Z")


def parse_sha256sums(text: str) -> dict[str, str]:
    """Parse standard SHA256SUMS lines (`sha256  file` or `sha256 *file`) into {filename: hex}."""
    checksums: dict[str, str] = {}
    for line_no, raw_line in enumerate(text.splitlines(), start=1):
        line = raw_line.strip()
        if not line or line.startswith("#"):
            continue
        parts = line.split(None, 1)
        if len(parts) != 2:
            raise EngineInstallError(f"Malformed SHA256SUMS entry on line {line_no}: {raw_line!r}")
        digest, raw_name = parts[0], parts[1].strip()
        if not _HEX64_RE.match(digest):
            raise EngineInstallError(
                f"Invalid SHA-256 digest on line {line_no}: {digest!r} (expected 64 hex chars)"
            )
        filename = raw_name.removeprefix("*").removeprefix("./").strip()
        if not filename:
            raise EngineInstallError(f"Empty filename in SHA256SUMS on line {line_no}")
        lowered = digest.lower()
        existing = checksums.get(filename)
        if existing is not None and existing != lowered:
            raise EngineInstallError(f"Conflicting SHA-256 entries for {filename!r} in SHA256SUMS")
        checksums[filename] = lowered

    if not checksums:
        raise EngineInstallError("SHA256SUMS file contained no valid checksum entries")
    return checksums


def verify_sha256(file_path: Path, expected_hex: str) -> str:
    """Stream file_path in 1 MiB chunks and verify its SHA-256 digest strictly."""
    if not _HEX64_RE.match(expected_hex):
        raise EngineInstallError(
            f"Expected SHA-256 checksum is malformed: {expected_hex!r} (need 64 hex chars)"
        )
    expected = expected_hex.lower()
    hasher = hashlib.sha256()
    with Path(file_path).open("rb") as handle:
        while chunk := handle.read(SHA256_CHUNK_SIZE):
            hasher.update(chunk)
    actual = hasher.hexdigest().lower()
    if not hmac.compare_digest(actual, expected):
        raise ChecksumMismatchError(
            f"SHA-256 mismatch for {file_path.name}: expected {expected}, got {actual}",
            expected=expected,
            actual=actual,
            path=Path(file_path),
            hint="Re-download the release archive or check upstream SHA256SUMS.",
        )
    return actual


def _validate_archive_member_path(name: str, *, label: str) -> PurePosixPath:
    if not name or "\x00" in name:
        raise UnsafeArchiveError(f"Archive {label} is empty or contains NUL bytes: {name!r}")
    if "\\" in name:
        raise UnsafeArchiveError(
            f"Archive {label} contains disallowed backslash character: {name!r}"
        )
    if name.startswith("/"):
        raise UnsafeArchiveError(f"Archive {label} uses an absolute path: {name!r}")
    posix = PurePosixPath(name)
    if posix.is_absolute():
        raise UnsafeArchiveError(f"Archive {label} is absolute: {name!r}")
    if ".." in posix.parts:
        raise UnsafeArchiveError(f"Archive {label} contains parent traversal '..': {name!r}")
    return posix


def _resolve_virtual_path(
    dest_root: Path,
    rel_path: PurePosixPath,
    symlinks: dict[Path, Path],
) -> Path:
    """Resolve rel_path against dest_root while tracking archive-internal symlinks."""
    current = dest_root
    for part in rel_path.parts:
        if part in ("", "."):
            continue
        current = (current / part).resolve(strict=False)
        if current in symlinks:
            current = symlinks[current]
        if not current.is_relative_to(dest_root):
            raise UnsafeArchiveError(
                f"Archive entry {rel_path.as_posix()!r} escapes destination directory"
            )
    return current


def _verify_extracted_symlinks(dest_root: Path) -> None:
    """Walk extracted tree without following symlinks and verify every symlink stays inside root."""
    for walk_root, dirnames, filenames in os.walk(dest_root, followlinks=False):
        root_path = Path(walk_root)
        for entry_name in (*dirnames, *filenames):
            entry_path = root_path / entry_name
            if not entry_path.is_symlink():
                continue
            try:
                resolved = entry_path.resolve(strict=False)
            except (OSError, RuntimeError) as exc:
                raise UnsafeArchiveError(
                    f"Extracted symlink {entry_path} could not be safely resolved: {exc}"
                ) from exc
            if not resolved.is_relative_to(dest_root):
                raise UnsafeArchiveError(
                    f"Extracted symlink {entry_path} resolves outside destination directory"
                )


def safe_extract_tar_gz(
    archive_path: Path,
    dest_dir: Path,
    *,
    max_members: int | None = None,
    max_uncompressed_bytes: int | None = None,
) -> Path:
    """Safely extract a .tar.gz archive, blocking tar-slip, special nodes, bombs, and escapes."""
    import tarfile

    effective_max_members = MAX_ARCHIVE_MEMBERS if max_members is None else max_members
    effective_max_bytes = (
        MAX_ARCHIVE_UNCOMPRESSED_BYTES if max_uncompressed_bytes is None else max_uncompressed_bytes
    )

    dest_dir.mkdir(parents=True, exist_ok=True)
    dest_root = dest_dir.resolve()

    try:
        with tarfile.open(archive_path, mode="r:gz") as tf:
            members = tf.getmembers()
            if len(members) > effective_max_members:
                raise UnsafeArchiveError(
                    f"Archive contains {len(members)} members, exceeding limit of "
                    f"{effective_max_members}"
                )

            symlinks: dict[Path, Path] = {}
            seen_paths: set[PurePosixPath] = set()
            seen_targets: set[Path] = set()
            safe_members: list[tarfile.TarInfo] = []
            total_uncompressed_bytes = 0

            for member in members:
                if member.ischr() or member.isblk() or member.isfifo():
                    raise UnsafeArchiveError(
                        f"Archive member {member.name!r} is a disallowed special device/FIFO node"
                    )
                if not (member.isreg() or member.isdir() or member.issym() or member.islnk()):
                    raise UnsafeArchiveError(
                        f"Archive member {member.name!r} has unsupported tar entry type "
                        f"{member.type!r}"
                    )
                if member.size < 0:
                    raise UnsafeArchiveError(
                        f"Archive member {member.name!r} has negative size {member.size}"
                    )
                total_uncompressed_bytes += member.size
                if total_uncompressed_bytes > effective_max_bytes:
                    raise UnsafeArchiveError(
                        f"Archive uncompressed size exceeds limit of {effective_max_bytes} bytes"
                    )

                rel_posix = _validate_archive_member_path(member.name, label="member path")
                if not rel_posix.parts or rel_posix.parts == (".",):
                    if not member.isdir():
                        raise UnsafeArchiveError(
                            f"Archive member {member.name!r} targets archive root "
                            "and is not a directory"
                        )
                    continue

                if rel_posix in seen_paths:
                    raise UnsafeArchiveError(
                        f"Archive contains duplicate member path: {rel_posix.as_posix()!r}"
                    )
                seen_paths.add(rel_posix)

                parent_posix = rel_posix.parent
                resolved_parent = _resolve_virtual_path(dest_root, parent_posix, symlinks)
                target = (resolved_parent / rel_posix.name).resolve(strict=False)
                if not target.is_relative_to(dest_root):
                    raise UnsafeArchiveError(
                        f"Archive member {member.name!r} resolves outside destination directory"
                    )
                if target in seen_targets:
                    raise UnsafeArchiveError(
                        f"Archive contains duplicate resolved path: {rel_posix.as_posix()!r}"
                    )
                seen_targets.add(target)

                if member.issym():
                    linkname = member.linkname
                    if "\\" in linkname:
                        raise UnsafeArchiveError(
                            f"Archive symlink {member.name!r} contains disallowed backslash "
                            f"in target {linkname!r}"
                        )
                    if not linkname or "\x00" in linkname or linkname.startswith("/"):
                        raise UnsafeArchiveError(
                            f"Archive symlink {member.name!r} has unsafe target {linkname!r}"
                        )
                    link_target = (resolved_parent / linkname).resolve(strict=False)
                    if not link_target.is_relative_to(dest_root):
                        raise UnsafeArchiveError(
                            f"Archive symlink {member.name!r} -> {linkname!r} escapes destination"
                        )
                    symlinks[target] = link_target

                elif member.islnk():
                    link_posix = _validate_archive_member_path(
                        member.linkname, label=f"hardlink target for {member.name!r}"
                    )
                    link_target = _resolve_virtual_path(dest_root, link_posix, symlinks)
```

### Core Architecture Module: `src/simbox/core/fs.py`
```
"""Atomic filesystem operations, dir_fd anchoring, locking, bounded reads, and disk guards."""

from __future__ import annotations

import contextlib
import errno
import fcntl
import json
import logging
import os
import secrets
import shutil
import stat
import tempfile
import threading
import weakref
from collections.abc import Iterator, Sequence
from pathlib import Path
from typing import Any

from simbox.errors import (
    DiskSpaceError,
    EngineInstallError,
    IphoneBridgeError,
    SimboxError,
    VmError,
)

logger = logging.getLogger(__name__)

MAX_PNG_FILE_BYTES = 100 * 1024 * 1024  # 100 MiB (shared with simbox._png without eager import)
MAX_TOML_BYTES = 2 * 1024 * 1024  # 2 MiB cap for reading vm.toml / vms.toml
VM_LIFECYCLE_LOCK_NAME = ".simbox-vm.lock"

_AT_FDCWD = -100
_RENAME_EXCHANGE = 2


def fsync_dir(directory: Path) -> None:
    """Fsync a directory fd for rename/unlink crash durability."""
    flags = os.O_RDONLY | getattr(os, "O_DIRECTORY", 0)
    try:
        dir_fd = os.open(directory, flags)
    except OSError:
        return
    try:
        os.fsync(dir_fd)
    except OSError:
        pass
    finally:
        os.close(dir_fd)


def atomic_write_text(
    path: Path,
    content: str,
    *,
    encoding: str = "utf-8",
    mode: int | None = None,
) -> None:
    """Atomically write UTF-8 text via a same-directory temp file and os.replace."""
    target = Path(path)
    target.parent.mkdir(parents=True, exist_ok=True)
    effective_mode = mode
    if effective_mode is None:
        try:
            effective_mode = stat.S_IMODE(target.stat().st_mode)
        except FileNotFoundError:
            effective_mode = None

    tmp_path: Path | None = None
    try:
        with tempfile.NamedTemporaryFile(
            mode="w",
            encoding=encoding,
            dir=target.parent,
            prefix=".simbox-",
            suffix=".tmp",
            delete=False,
        ) as handle:
            tmp_path = Path(handle.name)
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        if effective_mode is not None:
            os.chmod(tmp_path, effective_mode)
        os.replace(tmp_path, target)
        tmp_path = None
        fsync_dir(target.parent)
    finally:
        if tmp_path is not None:
            tmp_path.unlink(missing_ok=True)


def atomic_write_bytes(path: Path, content: bytes, *, mode: int | None = None) -> None:
    """Atomically write raw bytes via a same-directory temp file and os.replace."""
    target = Path(path)
    target.parent.mkdir(parents=True, exist_ok=True)
    effective_mode = mode
    if effective_mode is None:
        try:
            effective_mode = stat.S_IMODE(target.stat().st_mode)
        except FileNotFoundError:
            effective_mode = None

    tmp_path: Path | None = None
    try:
        with tempfile.NamedTemporaryFile(
            mode="wb",
            dir=target.parent,
            prefix=".simbox-",
            suffix=".tmp",
            delete=False,
        ) as handle:
            tmp_path = Path(handle.name)
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        if effective_mode is not None:
            os.chmod(tmp_path, effective_mode)
        os.replace(tmp_path, target)
        tmp_path = None
        fsync_dir(target.parent)
    finally:
        if tmp_path is not None:
            tmp_path.unlink(missing_ok=True)


def atomic_write_json(
    path: Path,
    payload: Any,
    *,
    indent: int = 2,
    mode: int | None = None,
) -> None:
    """Atomically serialize payload as strict formatted JSON (allow_nan=False)."""
    serialized = json.dumps(payload, indent=indent, sort_keys=True, allow_nan=False) + "\n"
    atomic_write_text(path, serialized, mode=mode)


def atomic_update_symlink(
    link_path: Path,
    target: Path,
    *,
    error_cls: type[SimboxError] = EngineInstallError,
) -> None:
    """Atomically replace a symlink via temp-symlink + os.replace."""
    link_path.parent.mkdir(parents=True, exist_ok=True)
    tmp_link = link_path.parent / f".simbox-link-{secrets.token_hex(6)}.tmp"
    try:
        os.symlink(target, tmp_link)
        os.replace(tmp_link, link_path)
        fsync_dir(link_path.parent)
    except OSError as exc:
        tmp_link.unlink(missing_ok=True)
        raise error_cls(
            f"Failed to atomically update symlink {link_path} -> {target}: {exc}"
        ) from exc


def remove_path_force(path: Path) -> None:
    """Remove a file, symlink (including dangling), or directory tree without raising."""
    if not os.path.lexists(path):
        return
    if path.is_symlink() or not path.is_dir():
        path.unlink(missing_ok=True)
    else:
        shutil.rmtree(path, ignore_errors=True)


def try_atomic_dir_exchange(path_a: Path, path_b: Path) -> bool:
    """Atomically exchange two paths via Linux glibc renameat2(RENAME_EXCHANGE) if available."""
    import ctypes

    try:
        libc = ctypes.CDLL(None, use_errno=True)
        renameat2 = libc.renameat2
    except (OSError, AttributeError):
        return False

    renameat2.argtypes = [
        ctypes.c_int,
        ctypes.c_char_p,
        ctypes.c_int,
        ctypes.c_char_p,
        ctypes.c_uint,
    ]
    renameat2.restype = ctypes.c_int
    rc = renameat2(
        _AT_FDCWD,
        os.fsencode(path_a),
        _AT_FDCWD,
        os.fsencode(path_b),
        _RENAME_EXCHANGE,
    )
    return rc == 0


def read_bounded_proc_bytes(path: Path, max_bytes: int) -> bytes:
    """Read at most max_bytes from a virtual procfs/sysfs file."""
    with path.open("rb") as fh:
        return fh.read(max_bytes)


def read_bounded_regular_bytes_with_mode(
    path: Path, max_bytes: int, *, follow_symlinks: bool = False
) -> tuple[bytes, int]:
    """Read a regular file up to max_bytes, returning (bytes, mode) without FD leaks."""
    flags = os.O_RDONLY | getattr(os, "O_NONBLOCK", 0)
    if not follow_symlinks:
        flags |= getattr(os, "O_NOFOLLOW", 0)
    fd = os.open(path, flags)
    try:
        st = os.fstat(fd)
        if not stat.S_ISREG(st.st_mode):
            raise OSError(errno.EINVAL, f"Not a regular file: {path}")
        if st.st_size > max_bytes:
            raise OSError(errno.EFBIG, f"File exceeds {max_bytes} bytes: {path}")
        mode = stat.S_IMODE(st.st_mode)
        with os.fdopen(fd, "rb") as fh:
            fd = -1
            data = fh.read(max_bytes + 1)
        if len(data) > max_bytes:
            raise OSError(errno.EFBIG, f"File exceeds {max_bytes} bytes: {path}")
        return data, mode
    finally:
        if fd >= 0:
            os.close(fd)


def read_bounded_regular_bytes(
    path: Path, max_bytes: int, *, follow_symlinks: bool = False
) -> bytes:
    """Read a regular file up to max_bytes."""
    return read_bounded_regular_bytes_with_mode(path, max_bytes, follow_symlinks=follow_symlinks)[0]


def ensure_free_disk_space(
    target_dir: Path,
    min_bytes: int,
    *,
    hint: str = "Free up disk space or set SIMBOX_HOME on another volume.",
) -> None:
    """Guard against allocating or downloading large images onto a nearly full volume."""
    probe = target_dir.expanduser()
    while not probe.exists() and probe != probe.parent:
        probe = probe.parent
    usage = shutil.disk_usage(probe)
    if usage.free < min_bytes:
        free_gib = usage.free / (1024**3)
        need_gib = min_bytes / (1024**3)
        raise DiskSpaceError(
            f"Insufficient free disk space at {probe}: {free_gib:.2f} GiB free, "
            f"need at least {need_gib:.2f} GiB",
            path=probe,
            required_bytes=min_bytes,
            available_bytes=usage.free,
            hint=hint,
        )


@contextlib.contextmanager
def vm_lifecycle_lock(vm_dir: Path, *, action: str) -> Iterator[None]:
    """Acquire a non-blocking exclusive advisory lock guarding VM start/--defrag concurrency."""
    lock_path = vm_dir / VM_LIFECYCLE_LOCK_NAME
    flags = os.O_CREAT | os.O_RDWR | getattr(os, "O_NOFOLLOW", 0) | getattr(os, "O_NONBLOCK", 0)
    fd = -1
    try:
        fd = os.open(lock_path, flags, 0o600)
        st = os.fstat(fd)
        if not stat.S_ISREG(st.st_mode):
            raise VmError(
                f"Refusing to use non-regular VM lifecycle lock file {lock_path}",
                hint="Remove the unexpected non-regular lock file and retry.",
            )
        try:
            fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
        except BlockingIOError as exc:
            raise VmError(
                f"Cannot {action}: another VM lifecycle operation (such as start or --defrag) "
                f"is currently in progress for {vm_dir.name!r}",
                hint="Wait for the concurrent operation to finish and retry.",
            ) from exc
    except OSError as exc:
        if fd >= 0:
            with contextlib.suppress(OSError):
                os.close(fd)
        if exc.errno in (errno.EAGAIN, errno.EWOULDBLOCK):
            raise VmError(
                f"Cannot {action}: another VM lifecycle operation (such as start or --defrag) "
                f"is currently in progress for {vm_dir.name!r}",
                hint="Wait for the concurrent operation to finish and retry.",
            ) from exc
        raise VmError(f"Failed to acquire VM lifecycle lock {lock_path}: {exc}") from exc
    except BaseException:
        if fd >= 0:
            with contextlib.suppress(OSError):
                os.close(fd)
        raise

    try:
        yield
    finally:
        with contextlib.suppress(OSError):
            fcntl.flock(fd, fcntl.LOCK_UN)
        with contextlib.suppress(OSError):
            os.close(fd)


def open_dir_anchored(
    target_dir: Path,
    *,
    create: bool = True,
    resolve: bool = True,
) -> int:
    """Open target_dir via step-by-step O_DIRECTORY|O_NOFOLLOW traversal from '/'."""
    canonical = target_dir.resolve() if resolve else target
```

### Core Architecture Module: `src/simbox/core/host.py`
```
"""Pure Linux host probe helpers shared by doctor, optimize, and turbo."""

from __future__ import annotations

import ctypes
import fcntl
import os
import re
import stat
import struct
import sys
from collections.abc import Mapping
from pathlib import Path

from simbox.core.fs import read_bounded_proc_bytes
from simbox.core.validate import has_control_chars

_OCTAL_ESCAPE_RE = re.compile(r"\\([0-7]{3})")
_MAX_CPUINFO_BYTES = 4 * 1024 * 1024  # 4 MiB cap for /proc/cpuinfo

# Linux ext2/btrfs file-attribute ioctl constants (FS_IOC_GETFLAGS / FS_NOCOMP_FL).
_IOC_SIZEBITS = 14
_IOC_NRSHIFT = 0
_IOC_TYPESHIFT = _IOC_NRSHIFT + 8
_IOC_SIZESHIFT = _IOC_TYPESHIFT + 8
_IOC_DIRSHIFT = _IOC_SIZESHIFT + _IOC_SIZEBITS
_IOC_READ = 2
_IOC_WRITE = 1
_ULONG_SIZE = ctypes.sizeof(ctypes.c_long)

FS_IOC_GETFLAGS = (
    (_IOC_READ << _IOC_DIRSHIFT)
    | (ord("f") << _IOC_TYPESHIFT)
    | (1 << _IOC_NRSHIFT)
    | (_ULONG_SIZE << _IOC_SIZESHIFT)
)
FS_IOC_SETFLAGS = (
    (_IOC_WRITE << _IOC_DIRSHIFT)
    | (ord("f") << _IOC_TYPESHIFT)
    | (2 << _IOC_NRSHIFT)
    | (_ULONG_SIZE << _IOC_SIZESHIFT)
)
FS_COMPR_FL = 0x00000004
FS_NOCOMP_FL = 0x00000400

SW_RENDERER_MARKERS: tuple[str, ...] = ("llvmpipe", "lavapipe", "swiftshader")


def _unescape_mount_path(raw: str) -> str:
    return _OCTAL_ESCAPE_RE.sub(lambda m: chr(int(m.group(1), 8)), raw)


def _normalize_posix_parts(path: Path | str) -> tuple[str, ...]:
    raw = str(path)
    if not raw.startswith("/"):
        raw = str(Path.cwd() / raw)
    parts: list[str] = ["/"]
    for part in raw.split("/"):
        if part in ("", "."):
            continue
        if part == "..":
            if len(parts) > 1:
                parts.pop()
            continue
        parts.append(part)
    return tuple(parts)


def parse_mount_fstype(mounts_content: str, target_path: Path) -> str | None:
    """Find the filesystem type for target_path via longest mountpoint prefix match."""
    target_parts = _normalize_posix_parts(target_path)
    best_len = -1
    best_fstype: str | None = None

    for line in mounts_content.splitlines():
        stripped = line.strip()
        if not stripped or stripped.startswith("#"):
            continue
        fields = stripped.split()
        if len(fields) < 3:
            continue
        mountpoint = _unescape_mount_path(fields[1])
        fstype = fields[2]
        mount_parts = _normalize_posix_parts(mountpoint)

        if len(mount_parts) > len(target_parts):
            continue
        if target_parts[: len(mount_parts)] != mount_parts:
            continue

        if len(mount_parts) >= best_len:
            best_len = len(mount_parts)
            best_fstype = fstype

    return best_fstype


def detect_btrfs_nocomp(path: Path) -> bool | None:
    """Return True if FS_NOCOMP_FL is set on regular file ``path``, False if unset, None if N/A."""
    if not sys.platform.startswith("linux"):
        return None
    raw = str(path)
    if not raw or has_control_chars(raw):
        return None

    flags = os.O_RDONLY | getattr(os, "O_NONBLOCK", 0) | getattr(os, "O_NOFOLLOW", 0)
    try:
        fd = os.open(path, flags)
    except (OSError, ValueError):
        return None

    try:
        st = os.fstat(fd)
        if not stat.S_ISREG(st.st_mode):
            return None
        buf = bytearray(max(ctypes.sizeof(ctypes.c_long), 4))
        fcntl.ioctl(fd, FS_IOC_GETFLAGS, buf, True)
        flags_val = struct.unpack_from("@I", buf, 0)[0]
        return bool(flags_val & FS_NOCOMP_FL)
    except OSError:
        return None
    finally:
        os.close(fd)


def read_host_cpuinfo_flags(cpuinfo_path: Path = Path("/proc/cpuinfo")) -> set[str]:
    """Parse the first `flags` line from /proc/cpuinfo into a lowercase set of CPU features."""
    try:
        raw = read_bounded_proc_bytes(cpuinfo_path, _MAX_CPUINFO_BYTES).decode(
            "utf-8", errors="replace"
        )
    except OSError:
        return set()

    for line in raw.splitlines():
        if ":" not in line:
            continue
        key, value = line.split(":", 1)
        if key.strip().lower() == "flags":
            return {token.strip().lower() for token in value.split() if token.strip()}
    return set()


def is_software_vulkan_gpu(gpu: Mapping[str, str]) -> bool:
    """Return True if a parsed vulkaninfo GPU entry is a software/CPU renderer."""
    if gpu.get("device_type") == "PHYSICAL_DEVICE_TYPE_CPU":
        return True
    name_lower = gpu.get("device_name", "").lower()
    driver_lower = gpu.get("driver_name", "").lower()
    return any(marker in name_lower or marker in driver_lower for marker in SW_RENDERER_MARKERS)

```

### Core Architecture Module: `src/simbox/core/net.py`
```
"""Hardened HTTPS networking, redirect validation, bounded streaming, and GitHub Releases API."""

from __future__ import annotations

import contextlib
import json
import re
import time
import urllib.parse
from collections.abc import Callable
from pathlib import Path
from typing import TYPE_CHECKING, Any, BinaryIO

from simbox import __version__
from simbox.errors import EngineInstallError

if TYPE_CHECKING:
    import urllib.request

USER_AGENT = f"simbox/{__version__}"
ALLOWED_API_HOSTS = frozenset({"api.github.com"})
ALLOWED_DOWNLOAD_HOSTS = frozenset(
    {
        "github.com",
        "objects.githubusercontent.com",
        "release-assets.githubusercontent.com",
    }
)
MAX_RELEASES_JSON_BYTES = 2 * 1024 * 1024  # 2 MiB
MAX_CHECKSUMS_BYTES = 1 * 1024 * 1024  # 1 MiB
MAX_ARCHIVE_DOWNLOAD_BYTES = 2 * 1024 * 1024 * 1024  # 2 GiB
MAX_REDIRECTS = 5
DOWNLOAD_CHUNK_SIZE = 1024 * 1024  # 1 MiB
_ASCII_UINT_RE = re.compile(r"[0-9]+")
_MAX_CONTENT_LENGTH_RAW_CHARS = 256
_MAX_CONTENT_LENGTH_DIGITS = 64
_MAX_CONTENT_LENGTH_BITS = 212  # ~6.5e63, safely below CPython's 4300-digit int-to-str limit


def validate_https_url(url: str, *, allowed_hosts: frozenset[str]) -> str:
    """Validate that url uses HTTPS, has no userinfo, and targets an allowlisted host."""
    try:
        parsed = urllib.parse.urlsplit(url)
    except ValueError as exc:
        raise EngineInstallError(f"Malformed URL {url!r}: {exc}") from exc

    if parsed.scheme.lower() != "https":
        raise EngineInstallError(f"Refusing non-HTTPS URL: {url!r}")
    if parsed.username is not None or parsed.password is not None:
        raise EngineInstallError(f"Refusing URL with embedded credentials: {url!r}")
    hostname = (parsed.hostname or "").lower()
    if hostname not in allowed_hosts:
        allowed = ", ".join(sorted(allowed_hosts))
        raise EngineInstallError(
            f"Refusing request to untrusted host {hostname!r} (allowed: {allowed})"
        )
    return url


def get_redirect_handler_class() -> type[Any]:
    """Lazily define AllowlistedRedirectHandler to avoid eager urllib.request imports."""
    existing = globals().get("_AllowlistedRedirectHandler")
    if existing is not None:
        return existing

    import urllib.request

    class _AllowlistedRedirectHandler(urllib.request.HTTPRedirectHandler):
        """Redirect handler enforcing HTTPS, hostname allowlist, and max redirect hops."""

        def __init__(
            self,
            allowed_hosts: frozenset[str],
            *,
            max_redirects: int = MAX_REDIRECTS,
        ) -> None:
            super().__init__()
            self._allowed_hosts = allowed_hosts
            self._max_redirects = max_redirects
            self._redirect_count = 0

        def redirect_request(
            self,
            req: urllib.request.Request,
            fp: Any,
            code: int,
            msg: str,
            headers: Any,
            newurl: str,
        ) -> urllib.request.Request | None:
            self._redirect_count += 1
            try:
                if self._redirect_count > self._max_redirects:
                    raise EngineInstallError(
                        f"Too many HTTP redirects (>{self._max_redirects}) for {req.full_url}"
                    )
                resolved_url = urllib.parse.urljoin(req.full_url, newurl)
                validate_https_url(resolved_url, allowed_hosts=self._allowed_hosts)
            except Exception:
                if fp is not None:
                    with contextlib.suppress(Exception):
                        fp.close()
                raise
            return super().redirect_request(req, fp, code, msg, headers, resolved_url)

    globals()["_AllowlistedRedirectHandler"] = _AllowlistedRedirectHandler
    return _AllowlistedRedirectHandler


def build_url_opener(allowed_hosts: frozenset[str]) -> urllib.request.OpenerDirector:
    """Build a urllib OpenerDirector protected by strict HTTPS redirect validation."""
    import urllib.request

    handler_cls = get_redirect_handler_class()
    return urllib.request.build_opener(handler_cls(allowed_hosts, max_redirects=MAX_REDIRECTS))


def _get_header_values(headers: Any, name: str) -> list[Any]:
    """Return all non-None values for an HTTP header name from HTTPMessage or mapping headers."""
    if headers is None:
        return []
    get_all = getattr(headers, "get_all", None)
    if callable(get_all):
        values = get_all(name)
        if values is None:
            return []
        if isinstance(values, (list, tuple)):
            return [v for v in values if v is not None]
        return [values]
    items = getattr(headers, "items", None)
    if callable(items):
        target = name.lower()
        return [
            v for k, v in items() if isinstance(k, str) and k.lower() == target and v is not None
        ]
    get = getattr(headers, "get", None)
    if callable(get):
        value = get(name)
        if value is None:
            value = get(name.lower())
        return [] if value is None else [value]
    return []


def _declared_content_length(resp: Any, *, url: str) -> int | None:
    """Return a validated non-negative Content-Length from resp headers, if declared.

    Per RFC 9112 §6.3, Transfer-Encoding overrides Content-Length. Because CPython's
    ``http.client.HTTPResponse`` only decodes a single ``chunked`` transfer coding,
    any unsupported or undecoded Transfer-Encoding framing fails closed with
    EngineInstallError before opening/streaming the response.
    Repeated or comma-separated identical ASCII decimal values are accepted per
    RFC 9110 §8.6; malformed, negative, non-ASCII, oversized, or conflicting
    Content-Length values fail closed with EngineInstallError per RFC 9112 §6.3.
    """
    headers = getattr(resp, "headers", None)
    if headers is None:
        return None

    te_tokens: list[str] = []
    for raw_te in _get_header_values(headers, "Transfer-Encoding"):
        if not isinstance(raw_te, str):
            raise EngineInstallError(f"Unsupported Transfer-Encoding header received from {url}")
        for part in raw_te.split(","):
            token = part.strip(" \t").lower()
            if token:
                te_tokens.append(token)
    if te_tokens:
        if te_tokens != ["chunked"] or getattr(resp, "chunked", False) is not True:
            raise EngineInstallError(
                f"Unsupported Transfer-Encoding framing received from {url}: {', '.join(te_tokens)}"
            )
        return None

    raw_values = _get_header_values(headers, "Content-Length")
    if not raw_values:
        return None

    parsed_values: set[int] = set()
    for raw in raw_values:
        if isinstance(raw, bool):
            raise EngineInstallError(f"Invalid Content-Length header received from {url}")
        if isinstance(raw, int):
            if raw < 0:
                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
            if raw.bit_length() > _MAX_CONTENT_LENGTH_BITS:
                raise EngineInstallError(
                    f"Response from {url} declared an oversized Content-Length header"
                )
            parsed_values.add(raw)
            continue
        if not isinstance(raw, str):
            raise EngineInstallError(f"Invalid Content-Length header received from {url}")
        for part in raw.split(","):
            token = part.strip(" \t")
            if _ASCII_UINT_RE.fullmatch(token) is None:
                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
            # Guard both significant digit count and raw token length so absurdly padded
            # headers (including >4300-digit values that exceed CPython's int-to-str
            # limit in HTTPResponse.begin()) fail closed consistently across Python versions.
            normalized = token.lstrip("0") or "0"
            if len(normalized) > _MAX_CONTENT_LENGTH_DIGITS:
                raise EngineInstallError(
                    f"Response from {url} declared an oversized Content-Length header"
                )
            if len(token) > _MAX_CONTENT_LENGTH_RAW_CHARS:
                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
            parsed_values.add(int(normalized))

    if len(parsed_values) > 1:
        raise EngineInstallError(f"Conflicting Content-Length headers received from {url}")
    return next(iter(parsed_values))


def _validate_declared_content_length(resp: Any, *, max_bytes: int, url: str) -> int | None:
    """Validate declared Content-Length headers and fail fast if they exceed max_bytes."""
    declared = _declared_content_length(resp, url=url)
    if declared is not None and declared > max_bytes:
        raise EngineInstallError(
            f"Response from {url} declared Content-Length of {declared} bytes, "
            f"exceeding size limit of {max_bytes} bytes"
        )
    return declared


def read_bounded_stream(
    resp: Any,
    *,
    max_bytes: int,
    deadline: float,
    url: str,
    sink: BinaryIO | None = None,
) -> bytes:
    """Stream from an HTTP response with strict byte limit, deadline, and Content-Length checks."""
    declared = _validate_declared_content_length(resp, max_bytes=max_bytes, url=url)
    # When a server sends repeated identical Content-Length values (e.g. "9, 9"),
    # CPython's HTTPResponse leaves resp.length = None and would read until connection EOF.
    # Bound non-chunked HTTPResponse reads to the validated length before the first read.
    if (
        declared is not None
        and getattr(resp, "chunked", None) is False
        and getattr(resp, "length", -1) is None
    ):
        resp.length = declared
    chunks: list[bytes] = []
    total_bytes = 0
    while True:
        if time.monotonic() > deadline:
            raise EngineInstallError(f"Download from {url} exceeded wall-clock deadline")
        chunk = resp.read(DOWNLOA
```

### Core Architecture Module: `src/simbox/core/subproc.py`
```
"""Safe argv subprocess execution, LC_ALL=C environment helpers, and bounded pipe draining."""

from __future__ import annotations

import contextlib
import os
import selectors
import subprocess
import threading
import time
from collections.abc import Mapping, Sequence
from pathlib import Path
from typing import IO

from simbox.errors import SimboxError, SubprocessError


def c_locale_env(
    base: Mapping[str, str] | None = None,
    *,
    extra: Mapping[str, str] | None = None,
) -> dict[str, str]:
    """Return a copy of the process environment with LC_ALL=C forced."""
    env = dict(os.environ if base is None else base)
    if extra:
        env.update(extra)
    env["LC_ALL"] = "C"
    return env


def run_argv(
    cmd: Sequence[str],
    *,
    timeout: float | None = None,
    env: Mapping[str, str] | None = None,
    cwd: Path | None = None,
    check: bool = False,
    c_locale: bool = False,
    error_cls: type[SimboxError] = SubprocessError,
) -> subprocess.CompletedProcess[str]:
    """Run an external command strictly via argv list (never shell=True)."""
    argv = list(cmd)
    if not argv:
        raise error_cls("Command argv must not be empty")
    effective_env: dict[str, str] | None
    if c_locale:
        effective_env = c_locale_env(env)
    elif env is not None:
        effective_env = dict(env)
    else:
        effective_env = None

    try:
        proc = subprocess.run(
            argv,
            cwd=cwd,
            env=effective_env,
            capture_output=True,
            text=True,
            encoding="utf-8",
            errors="replace",
            timeout=timeout,
            check=False,
        )
    except subprocess.TimeoutExpired as exc:
        out_txt = (
            exc.stdout.decode("utf-8", errors="replace")
            if isinstance(exc.stdout, (bytes, bytearray))
            else (exc.stdout if isinstance(exc.stdout, str) else "")
        )
        err_txt = (
            exc.stderr.decode("utf-8", errors="replace")
            if isinstance(exc.stderr, (bytes, bytearray))
            else (exc.stderr if isinstance(exc.stderr, str) else "")
        )
        raise SubprocessError(
            f"Command timed out after {timeout}s: {' '.join(argv)}",
            cmd=argv,
            stdout=out_txt,
            stderr=err_txt,
        ) from exc
    except OSError as exc:
        raise error_cls(f"Failed to execute {argv[0]!r}: {exc}") from exc

    if check and proc.returncode != 0:
        raise SubprocessError(
            f"Command failed (exit {proc.returncode}): {' '.join(argv)}",
            cmd=argv,
            returncode=proc.returncode,
            stdout=proc.stdout,
            stderr=proc.stderr,
        )
    return proc


def drain_stream_bounded(
    stream: IO[bytes] | None,
    sink: bytearray,
    *,
    deadline: float,
    stop_event: threading.Event,
    max_bytes: int | None = None,
    timed_out_flag: threading.Event | None = None,
    error_flag: threading.Event | None = None,
) -> None:
    """Drain a subprocess pipe using non-blocking selector reads bounded by deadline/stop_event."""
    if stream is None:
        return
    selector: selectors.DefaultSelector | None = None
    registered = False
    fd = -1
    try:
        fd = stream.fileno()
        with contextlib.suppress(OSError):
            os.set_blocking(fd, False)
        selector = selectors.DefaultSelector()
        selector.register(fd, selectors.EVENT_READ)
        registered = True
        while not stop_event.is_set():
            rem = deadline - time.monotonic()
            if rem <= 0:
                if timed_out_flag is not None:
                    timed_out_flag.set()
                break
            events = selector.select(timeout=min(0.05, rem))
            if not events:
                continue
            while not stop_event.is_set():
                try:
                    chunk = os.read(fd, 65536)
                except BlockingIOError:
                    break
                if not chunk:
                    return
                if max_bytes is None:
                    sink.extend(chunk)
                else:
                    rem_bytes = max_bytes - len(sink)
                    if rem_bytes > 0:
                        sink.extend(chunk[:rem_bytes])
                if time.monotonic() >= deadline:
                    if timed_out_flag is not None:
                        timed_out_flag.set()
                    return
    except (OSError, ValueError):
        if error_flag is not None and not stop_event.is_set():
            error_flag.set()
    finally:
        if selector is not None:
            if registered:
                with contextlib.suppress(Exception):
                    selector.unregister(fd)
            with contextlib.suppress(Exception):
                selector.close()
        with contextlib.suppress(OSError, ValueError):
            stream.close()


def wait_proc_locked(
    proc: subprocess.Popen[bytes],
    lock: threading.Lock,
    timeout: float,
    *,
    wake_event: threading.Event | None = None,
    finished_event: threading.Event | None = None,
) -> int | None:
    """Wait for proc to exit, serializing every poll/reap under lock."""
    end = time.monotonic() + max(0.0, timeout)
    delay = 0.002
    while True:
        with lock:
            rc = proc.poll()
            if rc is not None:
                if finished_event is not None:
                    finished_event.set()
                return rc
        if wake_event is not None and wake_event.is_set():
            return None
        rem = end - time.monotonic()
        if rem <= 0:
            return None
        step = min(delay, rem)
        if wake_event is not None:
            if wake_event.wait(step):
                return None
        else:
            time.sleep(step)
        delay = min(delay * 2.0, 0.025)

```

### Core Architecture Module: `src/simbox/core/validate.py`
```
"""Shared input, numeric, JSON, path-segment, and ELF binary validators."""

from __future__ import annotations

import json
import math
import os
import re
from pathlib import Path
from typing import Any

from simbox.errors import (
    EngineInstallError,
    HostCheckError,
    IphoneBridgeError,
    SimboxError,
    VmError,
)

MAX_VM_CPUS = 1024
MAX_VM_MEMORY_GB = 4096
VALID_DISK_CONTROLLERS: frozenset[str] = frozenset({"nvme", "virtio", "ahci"})

SAFE_SEGMENT_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._-]{0,127}\Z")
VM_NAME_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\Z")
SNAPSHOT_NAME_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._ -]{0,63}\Z")
SSH_USER_RE = re.compile(r"^[a-z_][a-z0-9_.-]{0,63}\Z")

_SAFE_INT_FORMAT_BITS = 1024


def has_control_chars(value: str) -> bool:
    """Return True if value contains any ASCII control character (0x00-0x1F or 0x7F)."""
    return any(ord(ch) < 0x20 or ord(ch) == 0x7F for ch in value)


def has_surrogates(value: str) -> bool:
    """Return True if value contains lone UTF-16 surrogate code points."""
    return any(0xD800 <= ord(ch) <= 0xDFFF for ch in value)


def safe_int_repr(value: object) -> str:
    """Format value safely without tripping CPython's 4300-digit int-to-str cap."""
    if (
        isinstance(value, int)
        and not isinstance(value, bool)
        and value.bit_length() > _SAFE_INT_FORMAT_BITS
    ):
        return "<oversized integer>"
    return repr(value)


def safe_num_repr(value: object) -> str:
    """Format numeric value safely without tripping CPython's int-to-str digit cap."""
    if (
        isinstance(value, int)
        and not isinstance(value, bool)
        and value.bit_length() > _SAFE_INT_FORMAT_BITS
    ):
        return f"<int({value.bit_length()} bits)>"
    return repr(value)


def _reject_json_constant(token: str) -> Any:
    raise ValueError(f"Non-standard JSON constant not allowed: {token!r}")


def strict_json_loads(raw_json: str) -> Any:
    """Parse JSON while rejecting NaN, Infinity, and -Infinity constants."""
    return json.loads(raw_json, parse_constant=_reject_json_constant)


def validate_safe_segment(
    value: str,
    *,
    label: str,
    error_cls: type[SimboxError] = EngineInstallError,
) -> str:
    """Ensure a remote version or asset name is a single safe path segment."""
    if (
        not isinstance(value, str)
        or not value
        or "\x00" in value
        or "/" in value
        or "\\" in value
        or ".." in value
        or not SAFE_SEGMENT_RE.match(value)
    ):
        raise error_cls(f"Unsafe {label}: {value!r}")
    return value


def validate_vm_name(name: str) -> str:
    """Validate a VM name against option injection and path traversal."""
    if not isinstance(name, str) or ".." in name or not VM_NAME_RE.match(name):
        raise VmError(
            f"Invalid VM name {name!r}",
            hint=(
                "VM names must start with an alphanumeric character, be at most 64 chars, "
                "use only letters, digits, '.', '_', '-', and never contain '..'."
            ),
        )
    return name


def validate_snapshot_name(name: str) -> str:
    """Validate a snapshot name against option injection, path traversal, and control chars."""
    if (
        not isinstance(name, str)
        or ".." in name
        or name != name.strip()
        or not SNAPSHOT_NAME_RE.match(name)
    ):
        raise VmError(
            f"Invalid snapshot name {name!r}",
            hint=(
                "Snapshot names must start with an alphanumeric character, be at most 64 chars, "
                "and contain only letters, digits, spaces, '.', '_', '-'."
            ),
        )
    return name


def validate_ssh_user(user: str, *, error_cls: type[SimboxError] = VmError) -> str:
    """Validate a guest SSH username strictly."""
    if not isinstance(user, str) or not SSH_USER_RE.match(user):
        raise error_cls(
            f"Invalid SSH username {user!r}",
            hint="Username must match ^[a-z_][a-z0-9_.-]{0,63}$.",
        )
    return user


def validate_port(
    port: int,
    label: str = "ssh_port",
    *,
    error_cls: type[SimboxError] = VmError,
) -> int:
    """Validate a TCP/UDP port integer in [1, 65535], rejecting booleans."""
    if isinstance(port, bool) or not isinstance(port, int):
        raise error_cls(
            f"{label} must be an integer between 1 and 65535, got {type(port).__name__}"
        )
    if not (1 <= port <= 65535):
        raise error_cls(f"{label} must be an integer between 1 and 65535")
    return port


def validate_bounded_int(
    value: int,
    label: str,
    *,
    minimum: int = 1,
    maximum: int,
    error_cls: type[SimboxError] = VmError,
) -> int:
    """Validate an integer in [minimum, maximum], rejecting booleans."""
    if isinstance(value, bool) or not isinstance(value, int):
        raise error_cls(
            f"{label} must be an integer between {minimum} and {maximum}, "
            f"got {type(value).__name__}"
        )
    if value < minimum or value > maximum:
        raise error_cls(f"{label} must be an integer between {minimum} and {maximum}")
    return value


def validate_positive_timeout(
    value: float,
    label: str,
    *,
    max_value: float | None = None,
    error_cls: type[SimboxError] = VmError,
) -> float:
    """Validate a strictly positive finite float timeout, rejecting booleans and overflows."""
    if isinstance(value, bool) or not isinstance(value, (int, float)):
        raise error_cls(f"{label} must be a finite number > 0, got {type(value).__name__}")
    try:
        numeric = float(value)
    except OverflowError as exc:
        raise error_cls(f"{label} is too large to represent as a finite float") from exc
    if not math.isfinite(numeric) or numeric <= 0.0:
        raise error_cls(f"{label} must be a finite number > 0, got {numeric!r}")
    if max_value is not None and numeric > max_value:
        raise error_cls(f"{label} must be <= {max_value:g}, got {numeric!r}")
    return numeric


def validate_non_negative_int(
    value: int,
    *,
    label: str,
    max_value: int | None = None,
    error_cls: type[SimboxError] = HostCheckError,
) -> int:
    """Validate a non-negative integer, rejecting booleans and oversized int repr crashes."""
    if isinstance(value, bool) or not isinstance(value, int) or value < 0:
        raise error_cls(f"{label} must be a non-negative integer, got {safe_num_repr(value)}")
    if max_value is not None and value > max_value:
        raise error_cls(f"{label} must be <= {max_value}, got {safe_num_repr(value)}")
    return value


def validate_int_range(
    value: int,
    *,
    label: str,
    minimum: int | None = None,
    maximum: int | None = None,
    error_cls: type[SimboxError] = IphoneBridgeError,
) -> int:
    """Validate an integer within optional [minimum, maximum] bounds."""
    if isinstance(value, bool) or not isinstance(value, int):
        raise error_cls(f"{label} must be an integer, got {type(value).__name__}")
    if minimum is not None and value < minimum:
        raise error_cls(f"{label} must be >= {minimum}, got {safe_num_repr(value)}")
    if maximum is not None and value > maximum:
        raise error_cls(f"{label} must be <= {maximum}, got {safe_num_repr(value)}")
    return value


def validate_finite_float(
    value: float,
    *,
    label: str,
    minimum: float | None = None,
    maximum: float | None = None,
    error_cls: type[SimboxError] = IphoneBridgeError,
) -> float:
    """Validate a finite float within optional [minimum, maximum] bounds."""
    if isinstance(value, bool) or not isinstance(value, (int, float)):
        raise error_cls(f"{label} must be a finite number, got {type(value).__name__}")
    try:
        numeric = float(value)
    except OverflowError as exc:
        raise error_cls(f"{label} is too large to represent as a finite float") from exc
    if not math.isfinite(numeric):
        raise error_cls(f"{label} must be a finite number, got {numeric!r}")
    if minimum is not None and numeric < minimum:
        raise error_cls(f"{label} must be >= {minimum:g}, got {numeric!r}")
    if maximum is not None and numeric > maximum:
        raise error_cls(f"{label} must be <= {maximum:g}, got {numeric!r}")
    return numeric


def is_executable_file(path: Path) -> bool:
    """Return True if path is an existing regular file with execute permission."""
    return path.is_file() and os.access(path, os.X_OK)


def read_exact_fd(fd: int, size: int) -> bytes:
    """Read up to size bytes from a raw file descriptor, handling short reads."""
    chunks: list[bytes] = []
    remaining = size
    while remaining > 0:
        chunk = os.read(fd, remaining)
        if not chunk:
            break
        chunks.append(chunk)
        remaining -= len(chunk)
    return b"".join(chunks)

```

### Core Architecture Module: `src/simbox/engine/__init__.py`
```
"""reims-vgpu engine management: status, library checks, prebuilt & source installs."""

from __future__ import annotations

from typing import Any

from simbox.core.archive import parse_sha256sums, safe_extract_tar_gz, verify_sha256
from simbox.core.fs import (
    atomic_update_symlink,
    remove_path_force,
    try_atomic_dir_exchange,
)
from simbox.core.net import (
    ALLOWED_API_HOSTS,
    ALLOWED_DOWNLOAD_HOSTS,
    MAX_ARCHIVE_DOWNLOAD_BYTES,
    MAX_CHECKSUMS_BYTES,
    USER_AGENT,
    build_url_opener,
    get_redirect_handler_class,
    read_bounded_stream,
    validate_https_url,
)
from simbox.core.validate import validate_safe_segment
from simbox.engine.libs import (
    check_engine_libs,
    detect_spice_openssl_mismatch,
    parse_ldd_missing,
    should_disable_spice_for_source_build,
)
from simbox.engine.models import (
    MAX_ARCHIVE_MEMBERS,
    MAX_ARCHIVE_UNCOMPRESSED_BYTES,
    MAX_RELEASES_JSON_BYTES,
    MIN_INSTALL_FREE_BYTES,
    REIMS_RELEASES_API,
    REIMS_REPO_URL,
    EngineStatus,
    LibCheckResult,
    QemuRsPatchResult,
    ReleaseAsset,
    ReleaseInfo,
)
from simbox.engine.prebuilt import install_prebuilt_engine, select_linux_x86_64_release
from simbox.engine.source_build import install_engine_from_source
from simbox.engine.status import get_engine_status


def __getattr__(name: str) -> Any:
    if name == "_AllowlistedRedirectHandler":
        return get_redirect_handler_class()
    raise AttributeError(f"module {__name__!r} has no attribute {name!r}")


def __dir__() -> list[str]:
    return sorted(set(globals()) | {"_AllowlistedRedirectHandler"})


__all__ = [
    "ALLOWED_API_HOSTS",
    "ALLOWED_DOWNLOAD_HOSTS",
    "MAX_ARCHIVE_DOWNLOAD_BYTES",
    "MAX_ARCHIVE_MEMBERS",
    "MAX_ARCHIVE_UNCOMPRESSED_BYTES",
    "MAX_CHECKSUMS_BYTES",
    "MAX_RELEASES_JSON_BYTES",
    "MIN_INSTALL_FREE_BYTES",
    "REIMS_RELEASES_API",
    "REIMS_REPO_URL",
    "USER_AGENT",
    "EngineStatus",
    "LibCheckResult",
    "QemuRsPatchResult",
    "ReleaseAsset",
    "ReleaseInfo",
    "atomic_update_symlink",
    "build_url_opener",
    "check_engine_libs",
    "detect_spice_openssl_mismatch",
    "get_engine_status",
    "get_redirect_handler_class",
    "install_engine_from_source",
    "install_prebuilt_engine",
    "parse_ldd_missing",
    "parse_sha256sums",
    "read_bounded_stream",
    "remove_path_force",
    "safe_extract_tar_gz",
    "select_linux_x86_64_release",
    "should_disable_spice_for_source_build",
    "try_atomic_dir_exchange",
    "validate_https_url",
    "validate_safe_segment",
    "verify_sha256",
]

```

### Core Architecture Module: `src/simbox/engine/libs.py`
```
"""Shared library (`ldd` / `ldconfig`) and SPICE OpenSSL compatibility checks."""

from __future__ import annotations

import os
import platform
import re
import shutil
import subprocess
from pathlib import Path

from simbox.engine.models import LibCheckResult
from simbox.paths import (
    SimboxPaths,
    find_engine_tool,
    find_qemu_binary,
    find_reims_ctl,
)

_LDD_MISSING_RE = re.compile(r"^\s*([^\s=>]+)\s*=>\s*not found\b")
_LDCONFIG_LEFT_RE = re.compile(r"^\s*([^\s(]+)\s*\(([^)]*)\)\s*$")
_MACHINE_ABI_QUALIFIER: dict[str, str] = {
    "x86_64": "x86-64",
    "amd64": "x86-64",
    "aarch64": "aarch64",
    "arm64": "aarch64",
}
_LDCONFIG_FALLBACK_PATHS: tuple[Path, ...] = (
    Path("/sbin/ldconfig"),
    Path("/usr/sbin/ldconfig"),
)
_SPICE_LIB_CANDIDATES: tuple[Path, ...] = (
    Path("/usr/lib64/libspice-server.so"),
    Path("/usr/lib64/libspice-server.so.1"),
    Path("/usr/lib/x86_64-linux-gnu/libspice-server.so.1"),
    Path("/usr/lib/x86_64-linux-gnu/libspice-server.so"),
    Path("/usr/lib/aarch64-linux-gnu/libspice-server.so.1"),
    Path("/usr/lib/aarch64-linux-gnu/libspice-server.so"),
    Path("/usr/lib/libspice-server.so"),
    Path("/usr/lib/libspice-server.so.1"),
)


def parse_ldd_missing(output: str) -> list[str]:
    """Extract missing shared library sonames (`libfoo.so.X => not found`) from `ldd` output."""
    missing: list[str] = []
    seen: set[str] = set()
    for line in output.splitlines():
        match = _LDD_MISSING_RE.match(line)
        if match:
            lib = match.group(1)
            if lib not in seen:
                seen.add(lib)
                missing.append(lib)
    return missing


def detect_spice_openssl_mismatch(ldd_output: str) -> bool:
    """Return True if `ldd` output for libspice-server reports missing OpenSSL/transitive libs."""
    if not isinstance(ldd_output, str) or not ldd_output:
        return False
    missing = parse_ldd_missing(ldd_output)
    return bool(missing)


def _parse_ldconfig_spice_path(output: str, *, machine: str | None = None) -> Path | None:
    """Resolve native 64-bit libspice-server.so path from `ldconfig -p` output."""
    arch = (machine if machine is not None else platform.machine()).strip().lower()
    required_abi = _MACHINE_ABI_QUALIFIER.get(arch)

    for line in output.splitlines():
        if "=>" not in line:
            continue
        left, right = line.split("=>", 1)
        lib_path = right.strip()
        if not lib_path or "/lib32/" in lib_path or "/i386-linux-gnu/" in lib_path:
            continue

        match = _LDCONFIG_LEFT_RE.match(left)
        if not match:
            continue
        soname = match.group(1)
        if soname != "libspice-server.so" and not soname.startswith("libspice-server.so."):
            continue
        abi_tokens = {token.strip().lower() for token in match.group(2).split(",")}
        if required_abi is not None and required_abi not in abi_tokens:
            continue
        return Path(lib_path)
    return None


def _find_spice_library() -> Path | None:
    ldconfig_bin = shutil.which("ldconfig")
    if ldconfig_bin is None:
        for fallback in _LDCONFIG_FALLBACK_PATHS:
            try:
                if fallback.is_file():
                    ldconfig_bin = str(fallback)
                    break
            except OSError:
                continue

    if ldconfig_bin is not None:
        try:
            proc = subprocess.run(
                [ldconfig_bin, "-p"],
                capture_output=True,
                text=True,
                env={**os.environ, "LC_ALL": "C"},
                timeout=15,
                check=False,
            )
            if proc.returncode == 0:
                resolved = _parse_ldconfig_spice_path(proc.stdout)
                if resolved is not None:
                    try:
                        if resolved.is_file():
                            return resolved
                    except OSError:
                        pass
        except (OSError, subprocess.TimeoutExpired):
            pass

    for candidate in _SPICE_LIB_CANDIDATES:
        try:
            if candidate.is_file():
                return candidate
        except OSError:
            continue
    return None


def should_disable_spice_for_source_build() -> bool:
    """Probe host libspice-server.so with `LC_ALL=C ldd` for missing transitive libraries."""
    ldd_bin = shutil.which("ldd")
    if ldd_bin is None:
        return False

    target = _find_spice_library()
    if target is None:
        return False

    try:
        proc = subprocess.run(
            [ldd_bin, "--", str(target)],
            capture_output=True,
            text=True,
            env={**os.environ, "LC_ALL": "C"},
            timeout=15,
            check=False,
        )
    except (OSError, subprocess.TimeoutExpired):
        return False

    if proc.returncode != 0:
        return False
    return detect_spice_openssl_mismatch(f"{proc.stdout}\n{proc.stderr}")


def check_engine_libs(paths: SimboxPaths) -> list[LibCheckResult]:
    """Run `ldd` on discovered engine binaries and report any missing shared libraries."""
    targets: list[tuple[str, Path | None]] = [
        ("reims-ctl", find_reims_ctl(paths)),
        ("qemu-system-x86_64", find_qemu_binary("x86_64", paths)),
        ("qemu-system-aarch64", find_qemu_binary("aarch64", paths)),
        ("reims-vgpu-compile", find_engine_tool("reims-vgpu-compile", paths)),
    ]

    ldd_bin = shutil.which("ldd")
    ldd_env = {**os.environ, "LC_ALL": "C"}
    results: list[LibCheckResult] = []
    for name, binary_path in targets:
        if binary_path is None:
            results.append(LibCheckResult(binary_name=name, binary_path=None, present=False))
            continue
        if ldd_bin is None:
            results.append(
                LibCheckResult(
                    binary_name=name,
                    binary_path=binary_path,
                    present=True,
                    error="ldd binary not found in PATH",
                )
            )
            continue

        try:
            proc = subprocess.run(
                [ldd_bin, str(binary_path)],
                capture_output=True,
                text=True,
                env=ldd_env,
                timeout=15,
                check=False,
            )
        except (OSError, subprocess.TimeoutExpired) as exc:
            results.append(
                LibCheckResult(
                    binary_name=name,
                    binary_path=binary_path,
                    present=True,
                    error=str(exc),
                )
            )
            continue

        combined = f"{proc.stdout}\n{proc.stderr}"
        missing = tuple(parse_ldd_missing(combined))
        # Static executables make ldd exit 1 with "not a dynamic executable" — treat as clean.
        if (
            proc.returncode != 0
            and "not a dynamic executable" not in combined.lower()
            and not missing
        ):
            err_msg = (
                proc.stderr.strip() or proc.stdout.strip() or f"ldd exited with {proc.returncode}"
            )
            results.append(
                LibCheckResult(
                    binary_name=name,
                    binary_path=binary_path,
                    present=True,
                    missing_libs=missing,
                    error=err_msg,
                )
            )
        else:
            results.append(
                LibCheckResult(
                    binary_name=name,
                    binary_path=binary_path,
                    present=True,
                    missing_libs=missing,
                )
            )
    return results

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #31** (2026-12-11): **chore(release): prepare v0.1.1**
  *Symptoms*: ## Summary Prepares the **`v0.1.1`** release (first automated PyPI Trusted Publishing release): - Bump package version to `0.1.1` in `pyproject.toml` and `src/simbox/__init__.py` (`_FALLBACK_VERSION`), and update `ARCHITECTURE.md` to reference `_FALLBACK_VERSION` generically. - Document `## [0.1.1] - 2026-12-11` in `CHANGELOG.md` covering #17, #22, #24, #26, and #27 with updated comparison links. - Bump `[build-system]` lower bound to `setuptools>=77.0.3` (matching PEP 639 `license`/`license-files` support) and add `Changelog` under `[project.urls]`. - Rewrite all 9 relative image paths and 8 relative repository links in `README.md` to absolute GitHub/raw URLs (and fix the `#mac-free-apple-dev-loop-simbox-dev--simbox-turbo` anchor) so every asset and legal link renders cleanly on PyPI.  ## Verification - [x] `ruff check .` & `ruff format --check .` pass - [x] `mypy src/simbox` passes (0 issues in 75 source files) - [x] `pytest` passes (819 passed) - [x] `uv build` + `twine check --strict` pass on both wheel and sdist (`Metadata-Version: 2.4`, `License-Expression: MIT`, all 3 license files included) - [x] Neon Extra (XHigh) review: approved (all 17 URLs verified `200 OK`) - [x] CodeRabbit CLI review: 0 findings across all 5 files  <!-- This is an auto-generated comment: release notes by coderabbit.ai -->  <!-- coderabbit-ai-generated:v1 -->  ## Summary by CodeRabbit  * **Release**   * Updated the app version to 0.1.1. * **Documentation**   * Added the 0.1.1 release notes and u

- **Issue #27** (2026-12-11): **fix(net): validate HTTP Content-Length to reject truncated downloads**
  *Symptoms*: ## Summary Ports and hardens @MSedgeMC's PR #16 (`fix(engine): reject truncated HTTP bodies against Content-Length`) onto the post-refactor shared networking core (`src/simbox/core/net.py`), protecting both `reims-vgpu` (`simbox.engine.prebuilt`) and `x86sim` (`simbox.native.installer`) downloads and GitHub release fetches.  Supersedes #16 (co-authored with `MSedgeMC`).  ### Hardened HTTP Framing & `Content-Length` Validation (`src/simbox/core/net.py`) - **Truncated & over-length body rejection:** Rejects premature EOF (`total_bytes < declared`) and fails fast inside the read loop before writing/buffering when `total_bytes > declared` or `declared > max_bytes`. - **RFC 9112 §6.3 fail-closed `Content-Length` parsing:** Strictly accepts ASCII `[0-9]+` tokens trimmed of HTTP OWS (`" \t"`) and non-`bool` non-negative integers; rejects malformed, negative, Unicode-digit, oversized (>64 significant digits or >256 raw chars), mixed valid+malformed, and conflicting multi-value headers with `EngineInstallError`. - **Safe `Transfer-Encoding` transport guard:** Accepts single `Transfer-Encoding: chunked` only when affirmatively decoded (`resp.chunked is True`), failing closed on unsupported or undecoded framings (such as `gzip, chunked` paired with `Content-Length: 0` on CPython `HTTPResponse`) before opening `dest_path`. - **Keep-alive bounding on repeated identical `Content-Length`:** Applies the normalized length to non-chunked `HTTPResponse` when CPython leaves `resp.length is None`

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

### Incident Patch 1: `4c3c9a3b` (2026-12-09)
**Commit Message**: fix: harden live simulator CLI timeouts, open-ui Xcode lookup, and optimize reporting (#9)

* fix: harden live simulator CLI timeouts, open-ui Xcode lookup, and optimize reporting

* fix: enforce wall-clock SECONDS in guest watchdog and stub sudo in install tests

**File**: `src/simbox/cli.py` (modified, +91/-10)
```diff
@@ -949,17 +949,35 @@ def _register_iphone_parsers(
 
     iphone_list = iphone_sub.add_parser("list", help="List iOS Simulators on the guest.")
     iphone_list.add_argument("name", help="VM name.")
+    iphone_list.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest simctl list timeout in seconds (default: 90).",
+    )
     _add_ssh_options(iphone_list)
     iphone_list.add_argument("--json", action="store_true", help="Output JSON.")
 
     iphone_boot = iphone_sub.add_parser("boot", help="Boot an iOS Simulator.")
     iphone_boot.add_argument("name", help="VM name.")
     iphone_boot.add_argument("device", help="Simulator UDID or exact device name.")
+    iphone_boot.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest simctl boot timeout in seconds (default: 180).",
+    )
     _add_ssh_options(iphone_boot)
 
     iphone_shutdown = iphone_sub.add_parser("shutdown", help="Shut down an iOS Simulator.")
     iphone_shutdown.add_argument("name", help="VM name.")
     iphone_shutdown.add_argument("device", help="Simulator UDID, 'booted', or device name.")
+    iphone_shutdown.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest simctl shutdown timeout in seconds (default: 60).",
+    )
     _add_ssh_options(iphone_shutdown)
 
     iphone_install = iphone_sub.add_parser(
@@ -969,6 +987,12 @@ def _register_iphone_parsers(
     iphone_install.add_argument("name", help="VM name.")
     iphone_install.add_argument("device", help="Simulator UDID, 'booted', or device name.")
     iphone_install.add_argument("app_path", help="Local path to simulator-built .app directory.")
+    iphone_install.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest simctl install timeout in seconds (default: 300).",
+    )
     _add_ssh_options(iphone_install)
 
     iphone_launch = iphone_sub.add_parser("launch", help="Launch an installed app by bundle ID.")
@@ -987,6 +1011,12 @@ def _register_iphone_parsers(
     iphone_open_url.add_argument("name", help="VM name.")
     iphone_open_url.add_argument("device", help="Simulator UDID, 'booted', or device name.")
     iphone_open_url.add_argument("url", help="URL or custom scheme deep link.")
+    iphone_open_url.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest simctl openurl timeout in seconds (default: 60).",
+    )
     _add_ssh_options(iphone_open_url)
 
     iphone_screenshot = iphone_sub.add_parser(
@@ -1008,7 +1038,7 @@ def _register_iphone_parsers(
         "--timeout",
         type=float,
         default=60.0,
-        help="Screenshot timeout in seconds (default: 60).",
+        help="Screenshot timeout in seconds per guest command (default: 60).",
     )
     _add_ssh_options(iphone_screenshot)
     iphone_screenshot.add_argument("--json", action="store_true", help="Output JSON.")
@@ -1019,6 +1049,12 @@ def _register_iphone_parsers(
     )
     iphone_displays.add_argument("name", help="VM name.")
     iphone_displays.add_argument("device", help="Simulator UDID, 'booted', or device name.")
+    iphone_displays.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest simctl display enumeration timeout in seconds (default: 60).",
+    )
     _add_ssh_options(iphone_displays)
     iphone_displays.add_argument("--json", action="store_true", help="Output JSON.")
 
@@ -1045,6 +1081,12 @@ def _register_iphone_parsers(
         default=None,
         help="Power state for --display (on or off).",
     )
+    iphone_display.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest simctl display command timeout in seconds per step (default: 60).",
+    )
     _add_ssh_options(iphone_display)
     iphone_display.add_argument("--json", action="store_true", help="Output JSON.")
 
@@ -1059,6 +1101,12 @@ def _register_iphone_parsers(
         default=None,
         help="Optional simulator UDID, 'booted', or device name to focus.",
     )
+    iphone_open_ui.add_argument(
+        "--timeout",
+        type=float,
+        default=None,
+        help="Guest UI launch timeout in seconds (default: 30).",
+    )
     _add_ssh_options(iphone_open_ui)
     iphone_open_ui.add_argument("--json", action="store_true", help="Output JSON.")
 
@@ -1569,23 +1617,37 @@ def _handle_iphone_command(paths: SimboxPaths, args: argparse.Namespace) -> int:
         return 0
 
     if args.iphone_cmd == "list":
-        devices = bridge.list_devices()
+        devices = (
+            bridge.list_devices(timeout=args.timeout)
+            if args.timeout is not None
+            else bridge.list_devices()
+        )
         if args.json:
             _print_json([dev.to_dict() for dev in devices])
         else:
             print(_format_simulator_list(devices))
         return 0
 
  
```

**File**: `src/simbox/iphone.py` (modified, +178/-66)
```diff
@@ -52,10 +52,11 @@
 _MAX_GUEST_SCRIPT_BYTES = 4 * 1024 * 1024  # 4 MiB
 _SIMCTL_LIST_TIMEOUT = 90.0  # Cold-boot simdiskimaged runtime mount can take ~35-45s
 _GUEST_TIMEOUT_GRACE_SECONDS = 10.0
-_MAX_GUEST_TIMEOUT_SECS = 86400 * 30
+_MAX_GUEST_TIMEOUT_SECS = 86400 * 7  # 7 days (well under Linux epoll/poll INT32_MAX ms cap)
+_MAX_HOST_SSH_TIMEOUT_SECS = _MAX_GUEST_TIMEOUT_SECS + _GUEST_TIMEOUT_GRACE_SECONDS
 _VALID_POSTURES: frozenset[str] = frozenset({"folded", "unfolded", "both"})
 _DEVICE_HUB_APP_PATH = "/Applications/Xcode.app/Contents/Applications/DeviceHub.app"
-_SIMULATOR_APP_PATH = "/Applications/Xcode.app/Contents/Applications/Simulator.app"
+_SIMULATOR_APP_PATH = "/Applications/Xcode.app/Contents/Developer/Applications/Simulator.app"
 _CONTROL_SOCKET_ERROR_MARKERS: tuple[str, ...] = (
     "control socket connect",
     "mux_client_hello_exchange",
@@ -221,7 +222,12 @@ def _validate_timeout_int(timeout: int) -> int:
     return timeout
 
 
-def _validate_timeout_float(timeout: float, label: str = "timeout") -> float:
+def _validate_timeout_float(
+    timeout: float,
+    label: str = "timeout",
+    *,
+    max_value: float = _MAX_GUEST_TIMEOUT_SECS,
+) -> float:
     if isinstance(timeout, bool) or not isinstance(timeout, (int, float)):
         raise SshError(f"{label} must be a finite number > 0, got {timeout!r}")
     try:
@@ -232,6 +238,8 @@ def _validate_timeout_float(timeout: float, label: str = "timeout") -> float:
         ) from exc
     if not math.isfinite(val) or val <= 0:
         raise SshError(f"{label} must be a finite number > 0, got {timeout!r}")
+    if val > max_value:
+        raise SshError(f"{label} must be <= {max_value:g} seconds, got {val:g}")
     return val
 
 
@@ -730,12 +738,18 @@ def validate_display_selector(display: str) -> str:
     return display
 
 
-def _wrap_guest_timeout(cmd: str, timeout_seconds: float) -> str:
+def _wrap_guest_timeout(
+    cmd: str,
+    timeout_seconds: float,
+    *,
+    secs_arg: str | None = None,
+) -> str:
     """Wrap a guest command in a Bash 3.2-safe watchdog with HUP/INT/TERM cleanup (exit 124)."""
     if not isinstance(cmd, str) or not cmd or "\x00" in cmd:
         raise IphoneBridgeError("Guest command must be a non-empty string without NUL bytes")
     clean_timeout = _validate_timeout_float(timeout_seconds, "timeout")
     secs = min(_MAX_GUEST_TIMEOUT_SECS, max(1, math.ceil(clean_timeout)))
+    limit_expr = '"$1"' if secs_arg is not None else str(secs)
     script = (
         '_sbx_pid=""; _sbx_wd=""; _sbx_tree=""; '
         '_sbx_flag="$(mktemp "${TMPDIR:-/tmp}/.simbox-to.XXXXXX" 2>/dev/null '
@@ -803,12 +817,11 @@ def _wrap_guest_timeout(cmd: str, timeout_seconds: float) -> str:
         '_sbx_slp=""; '
         'trap \'if [ -n "$_sbx_slp" ]; then kill "$_sbx_slp" 2>/dev/null || true; fi; exit 0\' '
         "TERM INT HUP; "
-        "_sbx_i=0; "
-        f'while [ "$_sbx_i" -lt {secs} ]; do '
+        "SECONDS=0; "
+        f'while [ "$SECONDS" -lt {limit_expr} ]; do '
         'kill -0 "$_sbx_pid" 2>/dev/null || exit 0; '
         'sleep 1 </dev/null >/dev/null 2>&1 & _sbx_slp=$!; wait "$_sbx_slp" 2>/dev/null || true; '
         '_sbx_slp=""; '
-        "_sbx_i=$((_sbx_i + 1)); "
         "done; "
         'if kill -0 "$_sbx_pid" 2>/dev/null; then '
         'if [ -n "$_sbx_flag" ]; then printf \'1\\n\' > "$_sbx_flag" 2>/dev/null || true; fi; '
@@ -848,6 +861,8 @@ def _wrap_guest_timeout(cmd: str, timeout_seconds: float) -> str:
         "fi; "
         'exit "$_sbx_rc"'
     )
+    if secs_arg is not None:
+        return f"bash -c {shlex.quote(script)} _ {secs_arg}"
     return f"bash -c {shlex.quote(script)}"
 
 
@@ -1836,7 +1851,9 @@ def _exec(
         retry_on_stale_mux: bool = False,
         _control_path: Path | None | _UnsetType = _UNSET,
     ) -> subprocess.CompletedProcess[str]:
-        clean_timeout = _validate_timeout_float(timeout, "timeout")
+        clean_timeout = _validate_timeout_float(
+            timeout, "timeout", max_value=_MAX_HOST_SSH_TIMEOUT_SECS
+        )
         ctrl_path = (
             self._prepare_control_path() if isinstance(_control_path, _UnsetType) else _control_path
         )
@@ -1903,7 +1920,9 @@ def run(
         retry_on_stale_mux: bool = False,
     ) -> subprocess.CompletedProcess[str]:
         """Run a command inside the guest over SSH."""
-        clean_timeout = _validate_timeout_float(timeout, "timeout")
+        clean_timeout = _validate_timeout_float(
+            timeout, "timeout", max_value=_MAX_HOST_SSH_TIMEOUT_SECS
+        )
         clean_cmd = self._validate_remote_cmd(remote_cmd)
         ctrl_path = self._prepare_control_path()
         argv = self.build_ssh_argv(clean_cmd, _control_path=ctrl_path)
@@ -1924,7 +1943,9 @@ def run_bytes(
         retry_on_stale_mux: bool = False,
     ) -> subprocess.CompletedProcess[bytes]:
         """Run an SSH command with raw binary stdin/stdout and optional stale-mux recovery."""
-        clean_timeout = _va
```

**File**: `src/simbox/optimize.py` (modified, +120/-11)
```diff
@@ -1527,6 +1527,104 @@ def _defrag_btrfs_disk(vm_dir: Path, vm_name: str, disk_path: Path, fstype: str
         raise VmError(f"btrfs filesystem defragment failed for {disk_path}: {detail}")
 
 
+def _parse_guest_optimize_summary(guest_out: str) -> tuple[str, str]:
+    """Parse debloat-macos.sh summary into `(step_status, concise_detail)`."""
+    lines = guest_out.splitlines()
+    start_idx = 0
+    for idx, raw_line in enumerate(lines):
+        if raw_line.strip() == "=== simbox macOS debloat summary ===":
+            start_idx = idx + 1
+            break
+    summary_lines = lines[start_idx:]
+
+    applied_idx: int | None = None
+    applied_header = ""
+    applied_header_count: int | None = None
+    for idx, raw_line in enumerate(summary_lines):
+        stripped = raw_line.strip()
+        m = re.match(r"^Applied\s*\(([0-9]{1,9})\)\s*:$", stripped)
+        if m:
+            applied_idx = idx
+            applied_header = stripped
+            applied_header_count = int(m.group(1))
+            break
+    if applied_idx is None:
+        for idx, raw_line in enumerate(summary_lines):
+            stripped = raw_line.strip()
+            if stripped.startswith("Applied"):
+                applied_idx = idx
+                applied_header = stripped
+                break
+    if applied_idx is None:
+        return ("applied", "Completed guest optimization")
+
+    applied_items: list[str] = []
+    skipped_idx: int | None = None
+    skipped_header_count: int | None = None
+    for idx, raw_line in enumerate(summary_lines[applied_idx + 1 :], start=applied_idx + 1):
+        stripped = raw_line.strip()
+        if not stripped:
+            continue
+        m_skip = re.match(r"^Skipped/Warnings\s*\(([0-9]{1,9})\)\s*:$", stripped)
+        if m_skip:
+            skipped_idx = idx
+            skipped_header_count = int(m_skip.group(1))
+            break
+        if stripped.startswith("+ "):
+            item = stripped[2:].strip()
+            if item:
+                applied_items.append(item)
+            continue
+        break
+
+    skipped_items: list[str] = []
+    if skipped_idx is None:
+        for idx, raw_line in enumerate(summary_lines[applied_idx + 1 :], start=applied_idx + 1):
+            stripped = raw_line.strip()
+            m_skip = re.match(r"^Skipped/Warnings\s*\(([0-9]{1,9})\)\s*:$", stripped)
+            if m_skip:
+                skipped_idx = idx
+                skipped_header_count = int(m_skip.group(1))
+                break
+    if skipped_idx is not None:
+        for raw_line in summary_lines[skipped_idx + 1 :]:
+            stripped = raw_line.strip()
+            if not stripped:
+                continue
+            if stripped.startswith("- "):
+                item = stripped[2:].strip()
+                if item:
+                    skipped_items.append(item)
+                continue
+            break
+
+    skipped_count = len(skipped_items) if skipped_items else (skipped_header_count or 0)
+    skip_suffix = f" ({skipped_count} skipped/warning(s))" if skipped_count > 0 else ""
+
+    if applied_items:
+        preview = ", ".join(applied_items[:6])
+        if len(applied_items) > 6:
+            preview = f"{preview} (+{len(applied_items) - 6} more)"
+        return ("applied", f"Applied {len(applied_items)} optimization(s): {preview}{skip_suffix}")
+
+    if applied_header_count is not None:
+        if applied_header_count == 0:
+            status = "skipped" if skipped_count > 0 else "applied"
+            return (status, f"Applied 0 optimizations{skip_suffix}")
+        return ("applied", f"Applied {applied_header_count} optimization(s){skip_suffix}")
+
+    if applied_header.endswith(":"):
+        cleaned = applied_header.rstrip(":").strip() or "Completed guest optimization"
+        return ("applied", f"{cleaned}{skip_suffix}")
+    return ("applied", f"{applied_header}{skip_suffix}")
+
+
+def _summarize_guest_optimize_output(guest_out: str) -> str:
+    """Summarize debloat-macos.sh stdout into a concise single-line OptimizeStep detail."""
+    _, detail = _parse_guest_optimize_summary(guest_out)
+    return detail
+
+
 @contextlib.contextmanager
 def _resolve_debloat_script(vm_manager: VmManager) -> Iterator[Path]:
     import importlib.resources
@@ -1985,7 +2083,11 @@ def _tune_regular_aux(aux_file: Path) -> None:
             OptimizeStep(
                 name="cpuid_flags",
                 status="skipped",
-                detail=f"Skipped offline vm.toml CPUID flag tuning ({reason})",
+                detail=(
+                    f"Skipped offline vm.toml CPUID flag tuning ({reason})"
+                    if profile == "q35-x86_64"
+                    else f"x86_64 CPUID flags do not apply to profile {profile!r}"
+                ),
             )
         )
         steps.append(
@@ -1999,14 +2101,24 @@ def _tune_regular_aux(aux_file: Path) -> None:
             OptimizeStep(
                 name="legacy_hda",
           
```

**File**: `tests/test_cli.py` (modified, +106/-0)
```diff
@@ -1622,3 +1622,109 @@ def test_wave4_optimize_iphone_displays_posture_screenshot_all_open_ui_and_launc
             assert main(["iphone", "smoke-test", "macos27", "--display", "inner", "--json"]) == 0
             capsys.readouterr()
             assert m_smoke.call_args.kwargs["display"] == "inner"
+
+    def test_wave5_iphone_timeout_flags(
+        self, tmp_path: Path, capsys: pytest.CaptureFixture[str]
+    ) -> None:
+        from simbox.iphone import IphoneBridge, SimulatorDisplay
+
+        app_dir = tmp_path / "Demo.app"
+        app_dir.mkdir()
+        displays = [
+            SimulatorDisplay(
+                screen_id="1",
+                name="LCD",
+                device_name="primary",
+                screen_type="Integrated",
+                width=1398,
+                height=2034,
+                scale=3,
+                colorspace="DCI-P3",
+                unique_id="768F4CAA-6A88-4016-9D58-0E175AAFB4BE",
+                role="cover",
+            )
+        ]
+        with (
+            patch.object(IphoneBridge, "list_devices", return_value=[]) as m_list,
+            patch.object(IphoneBridge, "boot", return_value="Booted") as m_boot,
+            patch.object(IphoneBridge, "shutdown", return_value="Shut down") as m_shut,
+            patch.object(IphoneBridge, "install_app", return_value="Installed") as m_inst,
+            patch.object(IphoneBridge, "open_url", return_value="Opened") as m_url,
+            patch.object(IphoneBridge, "list_displays", return_value=displays) as m_disp,
+            patch.object(IphoneBridge, "set_posture", return_value="Set posture") as m_post,
+            patch.object(IphoneBridge, "set_display_power", return_value="Set power") as m_pow,
+            patch.object(IphoneBridge, "open_ui", return_value="Opened UI") as m_ui,
+        ):
+            assert main(["iphone", "list", "macos27", "--timeout", "150"]) == 0
+            m_list.assert_called_once_with(timeout=150.0)
+
+            assert main(["iphone", "boot", "macos27", "booted", "--timeout", "240"]) == 0
+            m_boot.assert_called_once_with("booted", timeout=240.0)
+
+            assert main(["iphone", "shutdown", "macos27", "booted", "--timeout", "90"]) == 0
+            m_shut.assert_called_once_with("booted", timeout=90.0)
+
+            assert (
+                main(["iphone", "install", "macos27", "booted", str(app_dir), "--timeout", "480"])
+                == 0
+            )
+            m_inst.assert_called_once_with("booted", app_dir, timeout=480.0)
+
+            assert (
+                main(
+                    [
+                        "iphone",
+                        "open-url",
+                        "macos27",
+                        "booted",
+                        "x10x-dev://pulse",
+                        "--timeout",
+                        "90",
+                    ]
+                )
+                == 0
+            )
+            m_url.assert_called_once_with("booted", "x10x-dev://pulse", timeout=90.0)
+
+            assert main(["iphone", "displays", "macos27", "booted", "--timeout", "120"]) == 0
+            m_disp.assert_called_once_with("booted", timeout=120.0)
+
+            assert (
+                main(
+                    [
+                        "iphone",
+                        "display",
+                        "macos27",
+                        "booted",
+                        "--posture",
+                        "folded",
+                        "--timeout",
+                        "120",
+                    ]
+                )
+                == 0
+            )
+            m_post.assert_called_once_with("booted", "folded", timeout=120.0)
+
+            assert (
+                main(
+                    [
+                        "iphone",
+                        "display",
+                        "macos27",
+                        "booted",
+                        "--display",
+                        "cover",
+                        "--power",
+                        "on",
+                        "--timeout",
+                        "120",
+                    ]
+                )
+                == 0
+            )
+            m_pow.assert_called_once_with("booted", "cover", True, timeout=120.0)
+
+            assert main(["iphone", "open-ui", "macos27", "booted", "--timeout", "75"]) == 0
+            m_ui.assert_called_once_with("booted", timeout=75.0)
+            capsys.readouterr()
```

**File**: `tests/test_iphone.py` (modified, +425/-13)
```diff
@@ -609,12 +609,14 @@ def test_boot_by_name_and_launch_and_open_url(self) -> None:
         bridge.shutdown("booted")
 
         cmds = [call.args[0] for call in ssh.run.call_args_list]
-        assert cmds[1] == f"xcrun simctl boot {SAMPLE_UDID}"
+        assert f"xcrun simctl boot {SAMPLE_UDID}" in cmds[1]
+        assert "exit 124" in cmds[1]
         assert f"xcrun simctl launch {SAMPLE_UDID} com.x10x.app --env staging" in cmds[2]
         assert "exit 124" in cmds[2]
         assert "xcrun simctl openurl booted exp://127.0.0.1:8081" in cmds[3]
         assert "exit 124" in cmds[3]
-        assert cmds[4] == "xcrun simctl shutdown booted"
+        assert "xcrun simctl shutdown booted" in cmds[4]
+        assert "exit 124" in cmds[4]
 
     def test_install_app_rejects_ipa_and_nul_and_uploads_validated_tar_preserving_symlinks(
         self, tmp_path: Path
@@ -694,15 +696,20 @@ def inspect_tar_stream(
         assert bin_link.linkname == "Versions/Current/Core"
 
         cmd = captured_cmd[0]
-        assert "mkdir -p -- /tmp/simbox-app-" in cmd
-        assert "chmod -- 700 /tmp/simbox-app-" in cmd
-        assert "trap 'chmod -R -- u+w /tmp/simbox-app-" in cmd
-        assert "trap 'exit 129' HUP" in cmd
-        assert "trap 'exit 130' INT" in cmd
-        assert "trap 'exit 143' TERM" in cmd
-        assert "tar -xf - -C /tmp/simbox-app-" in cmd
-        assert f"xcrun simctl install {SAMPLE_UDID} /tmp/simbox-app-" in cmd
-        assert "/app.app" in cmd
+        argv = shlex.split(cmd)
+        assert argv[:2] == ["bash", "-c"]
+        assert len(argv) == 3
+        script = argv[2]
+        assert "SECONDS=0;" in script
+        assert "mkdir -p -- /tmp/simbox-app-" in script
+        assert "chmod -- 700 /tmp/simbox-app-" in script
+        assert "trap 'chmod -R -- u+w /tmp/simbox-app-" in script
+        assert "trap 'exit 129' HUP" in script
+        assert "trap 'exit 130' INT" in script
+        assert "trap 'exit 143' TERM" in script
+        assert "tar -xf - -C /tmp/simbox-app-" in script
+        assert f"xcrun simctl install {SAMPLE_UDID} /tmp/simbox-app-" in script
+        assert "/app.app" in script
 
     def test_validate_app_bundle_tree_rejects_escaping_symlinks_and_special_files(
         self, tmp_path: Path
@@ -6094,8 +6101,8 @@ def fake_stream_fail_second(cmd: str, dest: Path, *, max_bytes: int, timeout: fl
         assert ui_cmd.index("$XDP/../Applications/DeviceHub.app") < ui_cmd.index(
             "/Applications/Xcode.app/Contents/Applications/DeviceHub.app"
         )
-        assert ui_cmd.index("$XDP/../Applications/Simulator.app") < ui_cmd.index(
-            "/Applications/Xcode.app/Contents/Applications/Simulator.app"
+        assert ui_cmd.index("$XDP/Applications/Simulator.app") < ui_cmd.index(
+            "/Applications/Xcode.app/Contents/Developer/Applications/Simulator.app"
         )
         assert "launchctl asuser" in ui_cmd
         assert f"-CurrentDeviceUDID {SAMPLE_UDID}" in ui_cmd
@@ -6114,6 +6121,10 @@ def fake_stream_fail_second(cmd: str, dest: Path, *, max_bytes: int, timeout: fl
         (ui_bin / "xcode-select").chmod(0o755)
         (ui_bin / "open").write_text("#!/bin/sh\nexit 1\n", encoding="utf-8")
         (ui_bin / "open").chmod(0o755)
+        (ui_bin / "stat").write_text("#!/bin/sh\nprintf 'simbox\\n'\n", encoding="utf-8")
+        (ui_bin / "stat").chmod(0o755)
+        (ui_bin / "sudo").write_text("#!/bin/sh\nexit 1\n", encoding="utf-8")
+        (ui_bin / "sudo").chmod(0o755)
         (ui_bin / "launchctl").write_text("#!/bin/sh\nexit 42\n", encoding="utf-8")
         (ui_bin / "launchctl").chmod(0o755)
         ui_fail_proc = subprocess.run(
@@ -7779,3 +7790,404 @@ def fake_foreign_fstat(fd: int) -> os.stat_result:
             mock_rmdir.assert_not_called()
         finally:
             os.close(foreign_fd)
+
+    def test_wave5_open_ui_custom_xcode_console_guard_and_timeout_propagation(
+        self, tmp_path: Path
+    ) -> None:
+        ssh = MagicMock(spec=GuestSshClient)
+        bridge = IphoneBridge(ssh)
+        valid_png = _minimal_valid_png()
+
+        # 1. open_ui finds Simulator.app under custom Xcode $XDP/Applications/Simulator.app
+        #    (e.g. /Applications/Xcode-26.6.0.app/Contents/Developer/Applications/Simulator.app),
+        #    probing all $XDP-relative candidates before hardcoded /Applications/Xcode.app paths.
+        ssh.run.return_value = _completed("Opened Simulator.app\n")
+        bridge.open_ui(SAMPLE_UDID, timeout=45.0)
+        ui_cmd = ssh.run.call_args.args[0]
+        assert ssh.run.call_args.kwargs["timeout"] == pytest.approx(55.0)
+        assert ui_cmd.index("$XDP/Applications/Simulator.app") < ui_cmd.index(
+            "/Applications/Xcode.app/Contents/Applications/DeviceHub.app"
+        )
+
+        # Default open_ui / screenshot preserve _SIMCTL_LIST_TIMEOUT (90s) floor for name lookup.
+        devices_json_90 = json.dumps(
+            {
+                "devices": {
+          
```

**File**: `tests/test_optimize.py` (modified, +70/-0)
```diff
@@ -2720,3 +2720,73 @@ def test_optimize_vm_jemalloc_and_legacy_hda_lifecycle(
         steps_arm = {s.name: s for s in rep_arm.steps}
         assert steps_arm["legacy_hda"].status == "skipped"
         assert "only applies to q35-x86_64" in steps_arm["legacy_hda"].detail
+
+    def test_wave5_guest_summary_and_running_arm64_skip_messages(self, tmp_path: Path) -> None:
+        from simbox.optimize import _parse_guest_optimize_summary, _summarize_guest_optimize_output
+
+        full_out = (
+            "Applied noise before summary\n"
+            "=== simbox macOS debloat summary ===\n"
+            "Applied (8):\n"
+            "  + spotlight:off\n"
+            "  + siri:off\n"
+            "  + timemachine:off\n"
+            "  + ui:dock-no-delay\n"
+            "  + screensaver:off\n"
+            "  + power:sleep-off\n"
+            "  + macos:disable:com.apple.audiomxd\n"
+            "  + sshd:multiplexing\n"
+            "Skipped/Warnings (1):\n"
+            "  - sim:cache-prune (xcrun timed out)\n"
+        )
+        summary = _summarize_guest_optimize_output(full_out)
+        assert summary.startswith("Applied 8 optimization(s): spotlight:off, siri:off")
+        assert "(+2 more)" in summary
+        assert "(1 skipped/warning(s))" in summary
+        assert not summary.endswith(":")
+
+        zero_with_skips = (
+            "=== simbox macOS debloat summary ===\n"
+            "Applied (0):\n"
+            "Skipped/Warnings (2):\n"
+            "  - sudo unavailable\n"
+            "  - defaults unavailable\n"
+        )
+        zero_status, zero_detail = _parse_guest_optimize_summary(zero_with_skips)
+        assert zero_status == "skipped"
+        assert zero_detail == "Applied 0 optimizations (2 skipped/warning(s))"
+        assert "already tuned" not in zero_detail
+
+        zero_clean_status, zero_clean_detail = _parse_guest_optimize_summary(
+            "=== simbox macOS debloat summary ===\nApplied (0):\nSkipped/Warnings (0):\n"
+        )
+        assert zero_clean_status == "applied"
+        assert zero_clean_detail == "Applied 0 optimizations"
+
+        # Running vmapple-arm64 VM reports x86_64-only steps as profile-inapplicable,
+        # and does not instruct stopping the VM for legacy HDA / CPUID tuning.
+        paths = SimboxPaths(home=tmp_path / "home")
+        mgr = VmManager(paths)
+        arm_dir = tmp_path / "vms" / "macos27"
+        arm_dir.mkdir(parents=True)
+        (arm_dir / "disk.img").write_bytes(b"\x00" * 4096)
+        (arm_dir / "vm.toml").write_text(
+            'name = "macos27"\nprofile = "vmapple-arm64"\ncpus = 4\ndisk = "disk.img"\n',
+            encoding="utf-8",
+        )
+        mounts = tmp_path / "mounts"
+        mounts.write_text(f"/dev/sda1 {tmp_path} ext4 rw 0 0\n", encoding="utf-8")
+        with (
+            patch.object(mgr, "vm_dir", return_value=arm_dir),
+            patch("simbox.optimize.resolve_live_vm_pid", return_value=12345),
+        ):
+            rep_running_arm = optimize_vm(
+                mgr, "macos27", pin=False, mounts_path=mounts, proc_root=tmp_path / "p"
+            )
+        steps = {s.name: s for s in rep_running_arm.steps}
+        assert "do not apply to profile" in steps["cpuid_flags"].detail
+        assert "only applies to q35-x86_64" in steps["legacy_hda"].detail
+        joined_notes = "\n".join(rep_running_arm.notes)
+        assert "legacy HDA" not in joined_notes
+        assert "CPUID" not in joined_notes
+        assert "jemalloc" in joined_notes
```

---

### Incident Patch 2: `5c21bff1` (2026-12-11)
**Commit Message**: fix(net): validate HTTP Content-Length to reject truncated downloads (#27)

Port and harden PR #16 on top of the modularized simbox.core.net layout:
- Validate Content-Length headers defensively in read_bounded_stream() across
  HTTPMessage (.get_all), dict/mapping (.items, case-insensitive), and
  .get()-only response headers.
- Enforce strict ASCII decimal digits ([0-9]+) with bounded digit/bit length
  so Unicode digits, signs, underscores, booleans, and huge integers never
  bypass validation or trigger int-to-str conversion limits.
- Respect RFC 9112 §6.3 (Transfer-Encoding overrides Content-Length) and
  RFC 9110 §8.6 (accept repeated/comma-separated identical values; reject
  conflicting values with EngineInstallError).
- Fail fast before reading when declared Content-Length exceeds max_bytes,
  and reject both truncated (total_bytes < declared) and over-length
  (total_bytes > declared) responses while preserving partial-file cleanup
  in download_https_file() and _download_x86sim_file().

Co-authored-by: MSedgeMC <[REDACTED_EMAIL]>

**File**: `src/simbox/core/net.py` (modified, +145/-10)
```diff
@@ -4,6 +4,7 @@
 
 import contextlib
 import json
+import re
 import time
 import urllib.parse
 from collections.abc import Callable
@@ -30,6 +31,10 @@
 MAX_ARCHIVE_DOWNLOAD_BYTES = 2 * 1024 * 1024 * 1024  # 2 GiB
 MAX_REDIRECTS = 5
 DOWNLOAD_CHUNK_SIZE = 1024 * 1024  # 1 MiB
+_ASCII_UINT_RE = re.compile(r"[0-9]+")
+_MAX_CONTENT_LENGTH_RAW_CHARS = 256
+_MAX_CONTENT_LENGTH_DIGITS = 64
+_MAX_CONTENT_LENGTH_BITS = 212  # ~6.5e63, safely below CPython's 4300-digit int-to-str limit
 
 
 def validate_https_url(url: str, *, allowed_hosts: frozenset[str]) -> str:
@@ -110,6 +115,114 @@ def build_url_opener(allowed_hosts: frozenset[str]) -> urllib.request.OpenerDire
     return urllib.request.build_opener(handler_cls(allowed_hosts, max_redirects=MAX_REDIRECTS))
 
 
+def _get_header_values(headers: Any, name: str) -> list[Any]:
+    """Return all non-None values for an HTTP header name from HTTPMessage or mapping headers."""
+    if headers is None:
+        return []
+    get_all = getattr(headers, "get_all", None)
+    if callable(get_all):
+        values = get_all(name)
+        if values is None:
+            return []
+        if isinstance(values, (list, tuple)):
+            return [v for v in values if v is not None]
+        return [values]
+    items = getattr(headers, "items", None)
+    if callable(items):
+        target = name.lower()
+        return [
+            v for k, v in items() if isinstance(k, str) and k.lower() == target and v is not None
+        ]
+    get = getattr(headers, "get", None)
+    if callable(get):
+        value = get(name)
+        if value is None:
+            value = get(name.lower())
+        return [] if value is None else [value]
+    return []
+
+
+def _declared_content_length(resp: Any, *, url: str) -> int | None:
+    """Return a validated non-negative Content-Length from resp headers, if declared.
+
+    Per RFC 9112 §6.3, Transfer-Encoding overrides Content-Length. Because CPython's
+    ``http.client.HTTPResponse`` only decodes a single ``chunked`` transfer coding,
+    any unsupported or undecoded Transfer-Encoding framing fails closed with
+    EngineInstallError before opening/streaming the response.
+    Repeated or comma-separated identical ASCII decimal values are accepted per
+    RFC 9110 §8.6; malformed, negative, non-ASCII, oversized, or conflicting
+    Content-Length values fail closed with EngineInstallError per RFC 9112 §6.3.
+    """
+    headers = getattr(resp, "headers", None)
+    if headers is None:
+        return None
+
+    te_tokens: list[str] = []
+    for raw_te in _get_header_values(headers, "Transfer-Encoding"):
+        if not isinstance(raw_te, str):
+            raise EngineInstallError(f"Unsupported Transfer-Encoding header received from {url}")
+        for part in raw_te.split(","):
+            token = part.strip(" \t").lower()
+            if token:
+                te_tokens.append(token)
+    if te_tokens:
+        if te_tokens != ["chunked"] or getattr(resp, "chunked", False) is not True:
+            raise EngineInstallError(
+                f"Unsupported Transfer-Encoding framing received from {url}: {', '.join(te_tokens)}"
+            )
+        return None
+
+    raw_values = _get_header_values(headers, "Content-Length")
+    if not raw_values:
+        return None
+
+    parsed_values: set[int] = set()
+    for raw in raw_values:
+        if isinstance(raw, bool):
+            raise EngineInstallError(f"Invalid Content-Length header received from {url}")
+        if isinstance(raw, int):
+            if raw < 0:
+                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
+            if raw.bit_length() > _MAX_CONTENT_LENGTH_BITS:
+                raise EngineInstallError(
+                    f"Response from {url} declared an oversized Content-Length header"
+                )
+            parsed_values.add(raw)
+            continue
+        if not isinstance(raw, str):
+            raise EngineInstallError(f"Invalid Content-Length header received from {url}")
+        for part in raw.split(","):
+            token = part.strip(" \t")
+            if _ASCII_UINT_RE.fullmatch(token) is None:
+                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
+            # Guard both significant digit count and raw token length so absurdly padded
+            # headers (including >4300-digit values that exceed CPython's int-to-str
+            # limit in HTTPResponse.begin()) fail closed consistently across Python versions.
+            normalized = token.lstrip("0") or "0"
+            if len(normalized) > _MAX_CONTENT_LENGTH_DIGITS:
+                raise EngineInstallError(
+                    f"Response from {url} declared an oversized Content-Length header"
+                )
+            if len(token) > _MAX_CONTENT_LENGTH_RAW_CHARS:
+                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
+            parsed_va
```

**File**: `tests/_engine_helpers.py` (modified, +15/-1)
```diff
@@ -7,6 +7,7 @@
 import shutil
 import tarfile
 from pathlib import Path
+from typing import Any
 
 _REAL_SHUTIL_WHICH = shutil.which
 
@@ -34,10 +35,23 @@ def _build_tar_gz(path: Path, entries: list[tuple[tarfile.TarInfo, bytes | None]
 
 
 class _FakeHttpResponse:
-    def __init__(self, chunks: list[bytes], *, interrupt_after: int | None = None) -> None:
+    def __init__(
+        self,
+        chunks: list[bytes],
+        *,
+        interrupt_after: int | None = None,
+        content_length: int | str | None = None,
+        headers: Any | None = None,
+    ) -> None:
         self._chunks = list(chunks)
         self._reads = 0
         self._interrupt_after = interrupt_after
+        if headers is not None:
+            self.headers: Any = headers
+        elif content_length is not None:
+            self.headers = {"Content-Length": str(content_length)}
+        else:
+            self.headers = {}
 
     def read(self, _size: int = -1) -> bytes:
         self._reads += 1
```

**File**: `tests/test_core.py` (modified, +550/-1)
```diff
@@ -3,12 +3,15 @@
 from __future__ import annotations
 
 import hashlib
+import http.client
 import io
 import os
 import stat
 import sys
 import tarfile
+import time
 from pathlib import Path
+from typing import Any
 
 import pytest
 
@@ -27,6 +30,9 @@
 from simbox.core.net import (
     ALLOWED_API_HOSTS,
     ALLOWED_DOWNLOAD_HOSTS,
+    download_https_file,
+    fetch_github_releases,
+    read_bounded_stream,
     validate_https_url,
 )
 from simbox.core.subproc import c_locale_env, run_argv
@@ -178,6 +184,550 @@ def test_sha256_and_safe_extract(self, tmp_path: Path) -> None:
         with pytest.raises(UnsafeArchiveError):
             safe_extract_tar_gz(bad_tar, tmp_path / "bad_out")
 
+    def test_content_length_truncation_exact_and_cleanup(self, tmp_path: Path) -> None:
+        class _StreamResp:
+            def __init__(self, chunks: list[bytes], headers: Any = None) -> None:
+                self._chunks = list(chunks)
+                self.headers = headers
+                self.read_calls = 0
+
+            def read(self, _size: int = -1) -> bytes:
+                self.read_calls += 1
+                return self._chunks.pop(0) if self._chunks else b""
+
+            def __enter__(self) -> _StreamResp:
+                return self
+
+            def __exit__(self, *args: object) -> None:
+                return None
+
+        class _StaticOpener:
+            def __init__(self, resp: _StreamResp) -> None:
+                self._resp = resp
+
+            def open(self, *_args: object, **_kwargs: object) -> _StreamResp:
+                return self._resp
+
+        url = "https://github.com/x86sim/x86sim/releases/download/v0.12.6/archive.tar.gz"
+        dest = tmp_path / "archive.tar.gz"
+
+        # 1. Truncated binary file download is rejected and partial file is unlinked.
+        with pytest.raises(EngineInstallError, match="received 5 of 64 bytes"):
+            download_https_file(
+                url,
+                dest,
+                max_bytes=1024,
+                opener_factory=lambda _hosts: _StaticOpener(
+                    _StreamResp([b"short"], headers={"Content-Length": "64"})
+                ),
+            )
+        assert not dest.exists()
+
+        # 2. Truncated JSON releases response is rejected.
+        with pytest.raises(EngineInstallError, match="truncated"):
+            fetch_github_releases(
+                "https://api.github.com/repos/x86sim/x86sim/releases",
+                opener_factory=lambda _hosts: _StaticOpener(
+                    _StreamResp([b'[{"tag_name": "v1.0.0"}]'], headers={"Content-Length": "4096"})
+                ),
+            )
+
+        # 3. Exact matching Content-Length (dict, lowercase key, HTTPMessage, 0-byte) succeeds.
+        download_https_file(
+            url,
+            dest,
+            max_bytes=1024,
+            opener_factory=lambda _hosts: _StaticOpener(
+                _StreamResp([b"full", b"-body"], headers={"content-length": " 9\t"})
+            ),
+        )
+        assert dest.read_bytes() == b"full-body"
+
+        msg_exact = http.client.HTTPMessage()
+        msg_exact.add_header("Content-Length", "0")
+        assert (
+            read_bounded_stream(
+                _StreamResp([], headers=msg_exact),
+                max_bytes=1024,
+                deadline=time.monotonic() + 10.0,
+                url=url,
+            )
+            == b""
+        )
+
+        # 4. Oversized declared Content-Length fails fast BEFORE calling resp.read()
+        # and does not create or clobber dest_path.
+        oversized_resp = _StreamResp([b"should-not-read"], headers={"Content-Length": "2048"})
+        dest_oversized = tmp_path / "oversized.bin"
+        with pytest.raises(EngineInstallError, match="exceeding size limit of 1024 bytes"):
+            download_https_file(
+                url,
+                dest_oversized,
+                max_bytes=1024,
+                opener_factory=lambda _hosts: _StaticOpener(oversized_resp),
+            )
+        assert oversized_resp.read_calls == 0
+        assert not dest_oversized.exists()
+
+        existing_dest = tmp_path / "existing.bin"
+        existing_dest.write_bytes(b"preserve-me")
+        oversized_resp_existing = _StreamResp(
+            [b"should-not-read"], headers={"Content-Length": "2048"}
+        )
+        with pytest.raises(EngineInstallError, match="exceeding size limit of 1024 bytes"):
+            download_https_file(
+                url,
+                existing_dest,
+                max_bytes=1024,
+                opener_factory=lambda _hosts: _StaticOpener(oversized_resp_existing),
+            )
+        assert oversized_resp_existing.read_calls == 0
+        assert existing_dest.read_bytes() == b"preserve-me"
+
+        # 5. Body larger than declared Content-Length fails fast inside the read loop
+        # before draining subsequent chunks, and unlinks the partial file.
+        over_resp = _StreamResp(
+  
```

**File**: `tests/test_engine_prebuilt.py` (modified, +35/-0)
```diff
@@ -422,6 +422,41 @@ def open(self, req: urllib.request.Request, timeout: float = 30.0) -> _FakeHttpR
             _download_to_file(url, dest, timeout=10.0, max_bytes=1024)
         assert not dest.exists()
 
+    def test_read_bounded_stream_rejects_truncated_content_length_bodies(
+        self, tmp_path: Path
+    ) -> None:
+        url = "https://github.com/steelbrain/reims-vgpu/releases/download/v1.0.0/a.tar.gz"
+        dest = tmp_path / "a.tar.gz"
+
+        class TruncatedOpener:
+            def open(self, req: urllib.request.Request, timeout: float = 30.0) -> _FakeHttpResponse:
+                return _FakeHttpResponse([b"short"], content_length=64)
+
+        with (
+            patch("simbox.engine.prebuilt._build_url_opener", return_value=TruncatedOpener()),
+            pytest.raises(EngineInstallError, match="truncated"),
+        ):
+            _download_to_file(url, dest, max_bytes=1024)
+        assert not dest.exists()
+
+        class TruncatedJsonOpener:
+            def open(self, req: urllib.request.Request, timeout: float = 30.0) -> _FakeHttpResponse:
+                return _FakeHttpResponse([b'[{"tag_name": "v1.0.0"}]'], content_length=4096)
+
+        with (
+            patch("simbox.engine.prebuilt._build_url_opener", return_value=TruncatedJsonOpener()),
+            pytest.raises(EngineInstallError, match="truncated"),
+        ):
+            _fetch_releases()
+
+        class CompleteOpener:
+            def open(self, req: urllib.request.Request, timeout: float = 30.0) -> _FakeHttpResponse:
+                return _FakeHttpResponse([b"full-body"], content_length=9)
+
+        with patch("simbox.engine.prebuilt._build_url_opener", return_value=CompleteOpener()):
+            _download_to_file(url, dest, max_bytes=1024)
+        assert dest.read_bytes() == b"full-body"
+
     def test_fetch_releases_catches_invalid_utf8(self) -> None:
         class BadUtf8Opener:
             def open(self, req: urllib.request.Request, timeout: float = 30.0) -> _FakeHttpResponse:
```

**File**: `tests/test_x86sim.py` (modified, +44/-0)
```diff
@@ -990,6 +990,50 @@ def open(self, *_a: object, **_kw: object) -> object:
             timeout=5.0,
         )
 
+    # 9b. Truncated and invalid Content-Length headers fail closed in x86sim installer helpers.
+    class _X86SimResp:
+        def __init__(self, payload: bytes, headers: dict[str, str]) -> None:
+            self._chunks = [payload]
+            self.headers = headers
+
+        def read(self, _size: int = -1) -> bytes:
+            return self._chunks.pop(0) if self._chunks else b""
+
+        def __enter__(self) -> _X86SimResp:
+            return self
+
+        def __exit__(self, *args: object) -> None:
+            return None
+
+    class _X86SimOpener:
+        def __init__(self, payload: bytes, headers: dict[str, str]) -> None:
+            self._payload = payload
+            self._headers = headers
+
+        def open(self, *_a: object, **_kw: object) -> _X86SimResp:
+            return _X86SimResp(self._payload, self._headers)
+
+    x86_dest = tmp_path / "x86sim-trunc.txt"
+    monkeypatch.setattr(
+        "simbox.native.installer._build_url_opener",
+        lambda _hosts: _X86SimOpener(b"short", {"Content-Length": "64"}),
+    )
+    with pytest.raises(EngineInstallError, match="truncated"):
+        _download_x86sim_file(
+            "https://github.com/x86sim/x86sim/releases/download/v0.12.6/SHA256SUMS",
+            x86_dest,
+            max_bytes=1024,
+            timeout=5.0,
+        )
+    assert not x86_dest.exists()
+
+    monkeypatch.setattr(
+        "simbox.native.installer._build_url_opener",
+        lambda _hosts: _X86SimOpener(b'[{"tag_name": "v0.12.6"}]', {"Content-Length": "bogus"}),
+    )
+    with pytest.raises(EngineInstallError, match="Invalid Content-Length"):
+        _fetch_x86sim_releases(timeout=5.0)
+
     # 10. SIMBOX_X86SIM_BIN invalid override does NOT fall through to managed binary.
     paths = SimboxPaths(tmp_path / "simbox-home")
     managed_bin = paths.x86sim_current_link / "x86sim.AppImage"
```

---

### Incident Patch 3: `96b8d38e` (2026-12-09)
**Commit Message**: Wave 3: ARM64 vmapple TCG optimization, native engine build, QMP HID/JIT telemetry & diagnostics (#7)

* Wave 3: ARM64 vmapple TCG optimization, native engine build, QMP HID/JIT telemetry & diagnostics

* Address CodeRabbit Round 1 review findings on PR #7

* Address CodeRabbit Round 2 review findings on PR #7

* fix(wave3): harden source-install hashing, path containment, and doctor hints

* fix(wave3): unify Bash configure scanner, pin Cargo root, and harden doctor/paths

* fix(wave3): harden lock scoping, liburing >=0.3 check, invalid overrides, and doctor hints

* fix(wave3): surface override discovery errors, validate ssh_port, lock cache root, and normalize pkg-config

* fix(wave3): harden PKG_CONFIG probing, doctor discovery errors, and aux.img.trimmed fstype

* fix(doctor,engine): address CodeRabbit Round 8 discovery and PKG_CONFIG findings

* fix(doctor,engine): address CodeRabbit Round 9 registry, pkg-config, and cargo lock findings

**File**: `COMMON_ISSUES.md` (modified, +7/-0)
```diff
@@ -117,3 +117,10 @@ This file records every recurring or notable finding caught by **Gemini 4 Neon (
   - Check `network.get("enabled", True) is False` when resolving `ssh_port` from `vm.toml` (`reims-ctl` retains `ssh_port` when networking is disabled).
   - Guard stopped-only `--defrag` and `start_vm` with a shared non-blocking advisory lock (`<vm_dir>/.simbox-vm.lock`, `O_CREAT | O_RDWR | O_NOFOLLOW`, `0o600`, `S_ISREG`, `LOCK_EX | LOCK_NB`).
   - Always stub BOTH `launchctl` and `xcrun` (and isolate `SIMBOX_GUEST_STATE_DIR` + `SIMBOX_SSHD_ETC_DIR`) in every test that executes `debloat-macos.sh` so pytest on macOS never touches the developer's GUI session or simulators.
+
+## 12. ARM64 `vmapple` TCG Optimization & Native Build Lessons (Wave 3)
+- **Never disable networking (`network.enabled = false`) on `vmapple-arm64` VMs:** Removing the `virtio-net-pci` device shifts `reims-graphics-pci` from PCI slot `00:05.0` to `00:04.0`, which can hang macOS 27 boot at ~50% progress during graphics initialization. Keep `network.enabled = true` on `vmapple-arm64` VMs (`simbox doctor` warns via `arm64_tcg`).
+- **Never compile QEMU TCG with `-O3 --enable-lto` on Zen 3:** Empirical benchmarks on AMD Ryzen (Zen 3) with GCC 16 proved that `-O3 --enable-lto` causes L1 instruction cache bloat in the TCG interpreter/translator hot paths, regressing ARM64 TCG boot time by **+4.7%** and QMP latency by **+35%**. Keep default `-O2` (no LTO); only inject `--disable-qom-cast-debug`, optional `--enable-linux-io-uring` (when `pkg-config --exists -- liburing` succeeds), and opt-in `'--extra-cflags=-march=native'` (plus Rust `RUSTFLAGS="-C target-cpu=native"`) via `--native`.
+- **Cap ARM64 TCG `vmapple` VMs at 4 vCPUs on x86-64 hosts:** Assigning 8 vCPUs under MTTCG causes host APU all-core downclocking and cross-vCPU MTTCG lock contention, resulting in >2× slower boot (and potential display handoff stalls) compared to 4 vCPUs. Both `simbox vm optimize` and `simbox doctor` (`arm64_tcg`) flag `cpus > 4` on `vmapple-arm64` VMs running on `x86_64`.
+- **Raise ARM64 TCG TB cache to 2 GiB (`tb-size=2048`) only on >=12 GiB hosts:** QEMU's default 1 GiB TCG Translation Block cache overflows and triggers costly full TB flushes during macOS 27 boot and Xcode/Simulator workloads; raising `tb-size=2048` in `crates/reims-ctl/src/host.rs` eliminates mid-boot TB flushes (verifiable live via `simbox vm jit-stats <name>` / QMP `human-monitor-command` `"info jit"`), while gating on host RAM >= 12 GiB protects 8 GiB hosts from OOM pressure.
+- **`hao-runtime` architectural wall for `PLATFORM_IOSSIMULATOR` / `dyld_sim`:** `hao-runtime` cannot execute `iOS 27.1+` `arm64`-only simulator binaries (`PLATFORM_IOSSIMULATOR` / `dyld_sim` shared cache and `MAP_JIT` enforcement). Native `macos27-arm64` (`vmapple-arm64`, 4 vCPUs, 2 GiB TB cache) remains the required execution path for `iOS 27.1+` / `iPhone Duo` Simulator while `macos26-x64` (KVM) remains the 60fps x86-64 daily driver.
```

**File**: `src/simbox/cli.py` (modified, +137/-3)
```diff
@@ -4,6 +4,7 @@
 import contextlib
 import importlib.resources
 import json
+import math
 import re
 import sys
 from collections.abc import Iterator, Sequence
@@ -125,11 +126,48 @@ def _format_engine_status(status: EngineStatus) -> str:
         rows.append(("SHA-256", status.sha256))
     if status.installed_at:
         rows.append(("Installed At", status.installed_at))
+    if status.tcg_tb_size_mb is not None:
+        rows.append(("TCG TB Cache", f"{status.tcg_tb_size_mb} MiB"))
+    if status.qemu_native_march is not None or status.rust_native_cpu is not None:
+        if status.qemu_native_march is True and status.rust_native_cpu is True:
+            native_str = "yes"
+        elif status.qemu_native_march is False and status.rust_native_cpu is False:
+            native_str = "no"
+        else:
+            qemu_label = (
+                "native"
+                if status.qemu_native_march is True
+                else ("non-native" if status.qemu_native_march is False else "unknown")
+            )
+            rust_label = (
+                "native"
+                if status.rust_native_cpu is True
+                else ("non-native" if status.rust_native_cpu is False else "unknown")
+            )
+            prefix = (
+                "partial"
+                if (status.qemu_native_march is True or status.rust_native_cpu is True)
+                else "no"
+            )
+            native_str = f"{prefix} (QEMU: {qemu_label}, Rust: {rust_label})"
+        rows.append(("Native CPU", native_str))
+    elif status.native_cpu is not None:
+        rows.append(("Native CPU", "yes" if status.native_cpu else "no"))
+    if status.qom_cast_debug_disabled is not None:
+        rows.append(("QOM Cast Debug", "disabled" if status.qom_cast_debug_disabled else "enabled"))
+    if status.io_uring_enabled is not None:
+        rows.append(("Linux io_uring", "enabled" if status.io_uring_enabled else "disabled"))
+    elif status.io_uring_state == "auto":
+        rows.append(("Linux io_uring", "auto"))
 
     width = max(len(label) for label, _ in rows) + 1
     lines = [f"reims-vgpu engine: {state}"]
     for label, value in rows:
         lines.append(f"  {f'{label}:':<{width}} {value}")
+    if status.warnings:
+        lines.append("  Warnings:")
+        for warning in status.warnings:
+            lines.append(f"    - {warning}")
     return "\n".join(lines)
 
 
@@ -336,14 +374,69 @@ def _format_optimize_report(report: OptimizeReport) -> str:
     }
     for step in report.steps:
         badge = badges.get(step.status, f"[{step.status.upper()}]")
-        lines.append(f"  {badge} {step.name:<18} {step.detail}")
+        lines.append(f"  {badge} {step.name:<22} {step.detail}")
     if report.notes:
         lines.append("  Notes:")
         for note in report.notes:
             lines.append(f"    - {note}")
     return "\n".join(lines)
 
 
+def _format_jit_stats(vm_name: str, stats: dict[str, Any]) -> str:
+    if not stats.get("tcg_active"):
+        detail = stats.get("message") or "JIT information is only available with accel=tcg"
+        return f"TCG JIT Stats for VM '{vm_name}': inactive ({detail})"
+
+    gen_bytes = stats.get("gen_code_bytes")
+    cap_bytes = stats.get("tb_capacity_bytes")
+    util = stats.get("utilization_pct")
+    if (
+        isinstance(gen_bytes, int)
+        and not isinstance(gen_bytes, bool)
+        and isinstance(cap_bytes, int)
+        and not isinstance(cap_bytes, bool)
+    ):
+        try:
+            gen_mib = gen_bytes / (1024 * 1024)
+            cap_mib = cap_bytes / (1024 * 1024)
+        except OverflowError:
+            code_line = "-"
+        else:
+            if math.isfinite(gen_mib) and math.isfinite(cap_mib):
+                util_str = ""
+                if isinstance(util, (int, float)) and not isinstance(util, bool):
+                    try:
+                        if math.isfinite(util):
+                            util_str = f" ({util:.2f}%)"
+                    except OverflowError:
+                        util_str = ""
+                code_line = (
+                    f"{gen_mib:.1f} / {cap_mib:.1f} MiB ({gen_bytes}/{cap_bytes} bytes){util_str}"
+                )
+            else:
+                code_line = "-"
+    else:
+        code_line = "-"
+
+    def _fmt_int(val: Any) -> str:
+        return f"{val:,}" if isinstance(val, int) and not isinstance(val, bool) else "-"
+
+    return "\n".join(
+        [
+            f"TCG JIT Stats for VM '{vm_name}' (active)",
+            f"  TB Cache:       {code_line}",
+            f"  TB Count:       {_fmt_int(stats.get('tb_count'))}",
+            f"  TB Flushes:     {_fmt_int(stats.get('tb_flush_count'))}",
+            f"  TB Invalidates: {_fmt_int(stats.get('tb_invalidate_count'))}",
+            (
+                f"  TLB Flushes:    full={_fmt_int(stats.get('tlb_full_flushes'))}, "
+                f"partial={_fmt_int(stats.get('tlb_partial_flushes'))}, "
+       
```

**File**: `src/simbox/doctor.py` (modified, +782/-72)
```diff
@@ -13,9 +13,17 @@
 from pathlib import Path
 from typing import Any
 
-from simbox.errors import HostCheckError
-from simbox.optimize import _MAX_TOML_BYTES, _read_bounded_regular_bytes, detect_btrfs_nocomp
+from simbox.engine import EngineStatus, get_engine_status
+from simbox.errors import HostCheckError, VmError
+from simbox.optimize import (
+    _MAX_TOML_BYTES,
+    MAX_VM_CPUS,
+    _read_bounded_regular_bytes,
+    detect_btrfs_nocomp,
+)
 from simbox.paths import (
+    REIMS_CTL_CONFIG_DIR_ENV,
+    REIMS_CTL_DATA_DIR_ENV,
     SimboxPaths,
     find_engine_tool,
     find_qemu_binary,
@@ -24,6 +32,7 @@
     reims_data_dir,
 )
 from simbox.profiles import Architecture, VmProfile, get_profile, recommend_resources
+from simbox.vm import validate_vm_name
 
 MIN_KERNEL_VERSION: tuple[int, int, int] = (7, 2, 0)
 DEFAULT_MIN_FREE_GB = 80
@@ -79,6 +88,7 @@
 _BYTES_PER_GIB = 1024.0**3
 _MAX_SYSFS_BYTES = 64 * 1024
 _MAX_PROC_BYTES = 4 * 1024 * 1024
+_REIMS_MAX_SAVE_CPUS = 256
 
 
 def _read_bounded_text(path: Path, max_bytes: int) -> str:
@@ -579,7 +589,7 @@ def _check_disk(paths: SimboxPaths, min_free_gb: int) -> tuple[CheckResult, floa
                 _read_bounded_text(_PROC_MOUNTS, _MAX_PROC_BYTES),
                 target.resolve(),
             )
-        except (OSError, UnicodeDecodeError):
+        except (OSError, RuntimeError, UnicodeDecodeError):
             fstype = None
 
     cow_supported = fstype in COW_REFLINK_FSTYPES
@@ -700,14 +710,52 @@ def _check_host_libs() -> CheckResult:
     )
 
 
-def _check_engine(paths: SimboxPaths, profile: VmProfile | None = None) -> CheckResult:
-    reims_ctl = find_reims_ctl(paths)
-    qemu_x64 = find_qemu_binary("x86_64", paths)
-    qemu_arm64 = find_qemu_binary("aarch64", paths)
-    companions = {
-        tool: find_engine_tool(tool, paths)
-        for tool in ("reims-vgpu-compile", "reims-restore", "reims-util")
-    }
+class _EngineStatusUnsetType:
+    pass
+
+
+_ENGINE_STATUS_UNSET = _EngineStatusUnsetType()
+
+
+def _check_engine(
+    paths: SimboxPaths,
+    profile: VmProfile | None = None,
+    *,
+    engine_status: EngineStatus | None | _EngineStatusUnsetType = _ENGINE_STATUS_UNSET,
+) -> CheckResult:
+    if engine_status is None:
+        return CheckResult(
+            name="engine",
+            severity=Severity.WARN,
+            summary="Could not inspect reims-vgpu engine installation",
+            detail="Engine status lookup failed due to a filesystem or path error.",
+            fix_hint="Run 'simbox engine status' or check permissions under SIMBOX_HOME.",
+        )
+    if isinstance(engine_status, _EngineStatusUnsetType):
+        try:
+            reims_ctl = find_reims_ctl(paths)
+            qemu_x64 = find_qemu_binary("x86_64", paths)
+            qemu_arm64 = find_qemu_binary("aarch64", paths)
+            companions = {
+                tool: find_engine_tool(tool, paths)
+                for tool in ("reims-vgpu-compile", "reims-restore", "reims-util")
+            }
+        except (OSError, ValueError, RuntimeError) as exc:
+            return CheckResult(
+                name="engine",
+                severity=Severity.WARN,
+                summary="Could not inspect reims-vgpu engine installation",
+                detail=f"Engine binary discovery failed: {exc}",
+                fix_hint="Run 'simbox engine status' or check permissions under SIMBOX_HOME.",
+            )
+    else:
+        reims_ctl = engine_status.reims_ctl
+        qemu_x64 = engine_status.qemu_x86_64
+        qemu_arm64 = engine_status.qemu_aarch64
+        companions = {
+            tool: engine_status.tools.get(tool)
+            for tool in ("reims-vgpu-compile", "reims-restore", "reims-util")
+        }
 
     if reims_ctl is None:
         return CheckResult(
@@ -874,61 +922,286 @@ def _check_kvm_tuning() -> CheckResult:
     )
 
 
-def _collect_reims_vm_dirs() -> list[tuple[Path, str | None]]:
+def _format_discovery_error(env_var: str, fallback_label: str, exc: Exception) -> str:
+    msg = _escape_control_chars(str(exc)) or type(exc).__name__
+    if os.environ.get(env_var, "").strip():
+        if msg.startswith((f"{env_var}:", f"Invalid {env_var} ")):
+            return msg
+        return f"{env_var}: {msg}"
+    return f"{fallback_label}: {msg}"
+
+
+def _discovery_fix_hint(discovery_errors: list[str]) -> str:
+    failed_env_vars = [
+        var
+        for var in (REIMS_CTL_CONFIG_DIR_ENV, REIMS_CTL_DATA_DIR_ENV)
+        if any(err.startswith((f"{var}:", f"Invalid {var} ")) for err in discovery_errors)
+    ]
+    if len(failed_env_vars) == 1:
+        return f"Fix or unset invalid {failed_env_vars[0]} environment variable"
+    if len(failed_env_vars) > 1:
+        return f"Fix or unset invalid {' and '.join(failed_env_vars)} environment variables"
+    return (
+        "Verify HOME, XDG_CONFIG_HOME, XDG_DATA_HOME, vms.toml validity, "
+        "vm.toml files, and reims-ctl directory permissions"
+    )
+
+
+def 
```

**File**: `src/simbox/drivers.py` (modified, +1/-1)
```diff
@@ -688,7 +688,7 @@ def _read_set_toml_min_kernels(
     raw_bytes = _read_bounded_regular_file(set_toml_path)
     try:
         parsed = tomllib.loads(raw_bytes.decode("utf-8"))
-    except (UnicodeDecodeError, tomllib.TOMLDecodeError) as exc:
+    except (UnicodeDecodeError, tomllib.TOMLDecodeError, RecursionError) as exc:
         raise DriverError(f"Failed to parse {set_toml_path}: {exc}") from exc
 
     if not isinstance(parsed, dict):
```

**File**: `src/simbox/engine.py` (modified, +1643/-113)
```diff
@@ -2,6 +2,8 @@
 
 import contextlib
 import ctypes
+import errno
+import fcntl
 import hashlib
 import hmac
 import http.client
@@ -11,15 +13,18 @@
 import platform
 import re
 import secrets
+import shlex
 import shutil
+import stat
 import subprocess
 import tarfile
 import tempfile
 import time
 import urllib.error
 import urllib.parse
 import urllib.request
-from dataclasses import dataclass
+from collections.abc import Callable, Iterator, Mapping, Sequence
+from dataclasses import dataclass, replace
 from datetime import UTC, datetime
 from pathlib import Path, PurePosixPath
 from typing import Any, BinaryIO
@@ -33,6 +38,7 @@
     UnsafeArchiveError,
 )
 from simbox.paths import (
+    XDG_DATA_HOME_ENV,
     SimboxPaths,
     atomic_write_json,
     atomic_write_text,
@@ -67,7 +73,7 @@
 
 _SHA256_CHUNK_SIZE = 1024 * 1024  # 1 MiB
 _DOWNLOAD_CHUNK_SIZE = 256 * 1024  # 256 KiB
-_HEX64_RE = re.compile(r"^[0-9a-fA-F]{64}$")
+_HEX64_RE = re.compile(r"^[0-9a-fA-F]{64}\Z")
 _SAFE_SEGMENT_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$")
 _GIT_REF_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._/-]{0,127}$")
 _FULL_SHA_RE = re.compile(r"^[0-9a-fA-F]{40}(?:[0-9a-fA-F]{24})?$")
@@ -93,13 +99,38 @@
     Path("/usr/lib/libspice-server.so"),
     Path("/usr/lib/libspice-server.so.1"),
 )
+_CASE_ARM_BODY_RE = r"(?:(?!;;|;&|^[ \t]*esac(?:\s|;|#|$)).)*?"
 _LINUX_X64_CASE_RE = re.compile(
-    r"(Linux/x86_64\)(?:(?!;;).)*?^[ \t]*QEMU_CONFIGURE=)(\([^)]*\))",
+    rf"(^[ \t]*Linux/x86_64\){_CASE_ARM_BODY_RE}^[ \t]*QEMU_CONFIGURE=)(\([^)]*\))",
     flags=re.DOTALL | re.MULTILINE,
 )
-_ENABLE_SPICE_FLAG_RE = re.compile(r"(?<=[\s(])--enable-spice(?=\s|\)|$)")
-_DISABLE_SPICE_FLAG_RE = re.compile(r"(?<=[\s(])--disable-spice(?=\s|\)|$)")
-_ENABLE_SPICE_PROTOCOL_FLAG_RE = re.compile(r"(?<=[\s(])--enable-spice-protocol(?=\s|\)|$)")
+_MARCH_FLAG_RE = re.compile(r"(?:^|\s)-march=(\S+)")
+_RUSTFLAGS_TARGET_CPU_RE = re.compile(r"(?:^|\s)(?:-C\s*|--codegen(?:\s+|=))target[-_]cpu=")
+_TARGET_CPU_PREFIXES: tuple[str, ...] = ("target-cpu=", "target_cpu=")
+_COMBINED_TARGET_CPU_PREFIXES: tuple[str, ...] = (
+    "-Ctarget-cpu=",
+    "-Ctarget_cpu=",
+    "--codegen=target-cpu=",
+    "--codegen=target_cpu=",
+)
+_MAX_SOURCE_PATCH_FILE_BYTES = 2 * 1024 * 1024  # 2 MiB
+_MAX_MANIFEST_BYTES = 256 * 1024  # 256 KiB
+_BINARY_HASH_CHUNK_SIZE = 64 * 1024  # 64 KiB
+_MAX_BINARY_HASH_BYTES = 512 * 1024 * 1024  # 512 MiB
+_MAX_TCG_TB_SIZE_MB = 1_048_576
+_PKG_CONFIG_NAME_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._+-]{0,127}\Z")
+_PKG_CONFIG_VERSION_RE = re.compile(r"^[0-9]+(?:\.[0-9]+)*\Z")
+_MIN_LIBURING_VERSION = "0.3"
+_BASH_UNQUOTED_SEPARATORS: tuple[str, ...] = (" ", "\t", "\n")
+_MEMTOTAL_RE = re.compile(r"^MemTotal:\s+([0-9]+)\s*kB\s*$")
+_PROC_MEMINFO = Path("/proc/meminfo")
+_MAX_MEMINFO_BYTES = 256 * 1024
+_MAX_MEMINFO_KB_DIGITS = 20
+_MIN_TCG_TB_2G_RAM_BYTES = 12 * 1024 * 1024 * 1024  # 12 GiB
+_DEFAULT_TCG_TB_SIZE_MB = 2048
+_SOURCE_INSTALL_LOCK_NAME = ".source-install.lock"
+_SHARED_SOURCE_INSTALL_LOCK_NAME = ".simbox-source-install.lock"
+_HOST_RS_VMAPPLE_TCG_LINE = '(Profile::VmappleArm64, "tcg") => "tcg,thread=multi",'
 _COMPANION_TOOLS: tuple[str, ...] = ("reims-vgpu-compile", "reims-restore", "reims-util")
 _BIN_COMPANION_TOOLS: tuple[str, ...] = ("reims-restore", "reims-util")
 
@@ -161,8 +192,21 @@ class EngineStatus:
     manifest_path: Path | None
     sha256: str | None = None
     installed_at: str | None = None
+    tcg_tb_size_mb: int | None = None
+    native_cpu: bool | None = None
+    qemu_native_march: bool | None = None
+    rust_native_cpu: bool | None = None
+    qom_cast_debug_disabled: bool | None = None
+    io_uring_enabled: bool | None = None
+    io_uring_state: str | None = None
+    warnings: tuple[str, ...] = ()
 
     def to_dict(self) -> dict[str, Any]:
+        effective_native_cpu = (
+            _derive_native_cpu(self.qemu_native_march, self.rust_native_cpu)
+            if (self.qemu_native_march is not None or self.rust_native_cpu is not None)
+            else self.native_cpu
+        )
         return {
             "installed": self.installed,
             "version": self.version,
@@ -176,6 +220,14 @@ def to_dict(self) -> dict[str, Any]:
             "manifest_path": str(self.manifest_path) if self.manifest_path else None,
             "sha256": self.sha256,
             "installed_at": self.installed_at,
+            "tcg_tb_size_mb": self.tcg_tb_size_mb,
+            "native_cpu": effective_native_cpu,
+            "qemu_native_march": self.qemu_native_march,
+            "rust_native_cpu": self.rust_native_cpu,
+            "qom_cast_debug_disabled": self.qom_cast_debug_disabled,
+            "io_uring_enabled": self.io_uring_enabled,
+            "io_uring_state": self.io_uring_state,
+            "warnings": list(self.warnings),
         }
 
 
@@ -774,47 +826,1163 @@ def should_disable_spice_for_source_build() -> bool:
     return detect_spice_openssl_mismatch(f"{proc.stdout}\n{proc.
```

**File**: `src/simbox/optimize.py` (modified, +323/-33)
```diff
@@ -8,6 +8,7 @@
 import json
 import math
 import os
+import platform
 import re
 import shutil
 import stat
@@ -451,9 +452,9 @@ def resolve_live_vm_pid(vm_dir: Path, *, proc_root: Path = Path("/proc")) -> int
         return None
 
     pid_strs = {str(pid_file)}
-    with contextlib.suppress(OSError):
+    with contextlib.suppress(OSError, RuntimeError):
         pid_strs.add(str(pid_file.resolve()))
-    with contextlib.suppress(OSError):
+    with contextlib.suppress(OSError, RuntimeError):
         pid_strs.add(str(vm_dir.resolve() / "qemu.pid"))
 
     if any(_arg_references_pidfile(arg, pid_strs) for arg in argv):
@@ -735,7 +736,7 @@ def _classify_toml_table_header(body: str) -> tuple[bool, bool]:
         return True, False
     try:
         parsed = tomllib.loads(f"{body}\n")
-    except (tomllib.TOMLDecodeError, ValueError):
+    except (tomllib.TOMLDecodeError, ValueError, RecursionError):
         return False, False
     if not isinstance(parsed, dict) or len(parsed) != 1:
         return False, False
@@ -755,7 +756,13 @@ def update_vm_toml_cpu_flags(
         raw_bytes, toml_mode = _read_bounded_regular_bytes_with_mode(toml_path, _MAX_TOML_BYTES)
         raw_text = raw_bytes.decode("utf-8")
         doc = tomllib.loads(raw_text)
-    except (OSError, tomllib.TOMLDecodeError, UnicodeDecodeError, ValueError) as exc:
+    except (
+        OSError,
+        tomllib.TOMLDecodeError,
+        UnicodeDecodeError,
+        ValueError,
+        RecursionError,
+    ) as exc:
         raise VmError(f"Failed to read or parse {toml_path}: {exc}") from exc
 
     if doc.get("profile") != "q35-x86_64":
@@ -858,7 +865,7 @@ def update_vm_toml_cpu_flags(
     new_text = "".join(new_lines)
     try:
         reparsed = tomllib.loads(new_text)
-    except (tomllib.TOMLDecodeError, ValueError) as exc:
+    except (tomllib.TOMLDecodeError, ValueError, RecursionError) as exc:
         raise VmError(f"Refusing to write invalid TOML to {toml_path}: {exc}") from exc
 
     reparsed_q35 = reparsed.get("q35")
@@ -918,6 +925,61 @@ def to_dict(self) -> dict[str, Any]:
         }
 
 
+def _resolve_vm_toml_file_path(
+    raw_value: Any,
+    vm_dir: Path,
+    resolved_vm_dir: Path,
+    toml_path: Path,
+    label: str,
+) -> tuple[Path | None, bool]:
+    """Validate and resolve a file path configured in vm.toml, returning (path, is_relative)."""
+    if not isinstance(raw_value, str) or not raw_value.strip():
+        return None, False
+    if _has_control_chars(raw_value):
+        raise VmError(f"Invalid {label} path in {toml_path}: {raw_value!r}")
+    if raw_value.endswith("/") or (os.sep != "/" and raw_value.endswith(os.sep)):
+        raise VmError(f"Invalid {label} path in {toml_path}: {raw_value!r} must refer to a file")
+    raw_p = Path(raw_value)
+    if (
+        raw_p.name in {"", ".", ".."}
+        or raw_value in {".", ".."}
+        or raw_value.endswith(("/.", "/.."))
+    ):
+        raise VmError(f"Invalid {label} path in {toml_path}: {raw_value!r} must refer to a file")
+    if raw_p.is_absolute():
+        return raw_p, False
+    if ".." in raw_p.parts:
+        raise VmError(
+            f"Refusing relative {label} path containing '..' in {toml_path}: {raw_value!r}"
+        )
+    candidate = vm_dir / raw_p
+    cur_ancestor = vm_dir
+    for part in raw_p.parent.parts:
+        cur_ancestor = cur_ancestor / part
+        try:
+            resolved_ancestor = cur_ancestor.resolve()
+        except (OSError, RuntimeError) as exc:
+            raise VmError(f"Cannot resolve {label} path {candidate}: {exc}") from exc
+        if not resolved_ancestor.is_relative_to(resolved_vm_dir):
+            raise VmError(
+                f"Refusing relative {label} path with ancestor escaping VM directory "
+                f"{resolved_vm_dir}: {raw_value!r}"
+            )
+    try:
+        resolved_candidate = candidate.resolve()
+    except (OSError, RuntimeError) as exc:
+        raise VmError(f"Cannot resolve {label} path {candidate}: {exc}") from exc
+    if not resolved_candidate.is_relative_to(resolved_vm_dir):
+        raise VmError(
+            f"Refusing relative {label} path escaping VM directory {resolved_vm_dir}: {raw_value!r}"
+        )
+    if resolved_candidate == resolved_vm_dir:
+        raise VmError(
+            f"Invalid {label} path in {toml_path}: {raw_value!r} resolves to the VM directory"
+        )
+    return resolved_vm_dir / raw_p, True
+
+
 def _detect_path_fstype(target_path: Path, mounts_path: Path) -> str | None:
     from simbox.doctor import parse_mount_fstype
 
@@ -927,7 +989,7 @@ def _detect_path_fstype(target_path: Path, mounts_path: Path) -> str | None:
         return None
     try:
         resolved = target_path.resolve()
-    except OSError:
+    except (OSError, RuntimeError):
         resolved = target_path
     return parse_mount_fstype(mounts_text, resolved)
 
@@ -950,7 +1012,7 @@ def _defrag_btrfs_disk(vm_dir: Path, vm_name: str, disk_path: Path, fsty
```

**File**: `src/simbox/paths.py` (modified, +60/-14)
```diff
@@ -27,6 +27,22 @@
 }
 
 
+def _safe_home() -> Path | None:
+    """Return Path.home(), or None if the user's home directory cannot be determined."""
+    try:
+        return Path.home()
+    except (RuntimeError, OSError):
+        return None
+
+
+def _safe_reims_data_dir() -> Path | None:
+    """Return reims_data_dir(), or None if override is invalid or HOME cannot be resolved."""
+    try:
+        return reims_data_dir()
+    except (ValueError, RuntimeError, OSError):
+        return None
+
+
 def xdg_data_home() -> Path:
     """Return $XDG_DATA_HOME if absolute and non-empty, otherwise ~/.local/share."""
     env_xdg = os.environ.get(XDG_DATA_HOME_ENV, "").strip()
@@ -47,19 +63,34 @@ def xdg_config_home() -> Path:
     return Path.home() / ".config"
 
 
+def _safe_expanduser(raw: str) -> Path | None:
+    """Expand leading ``~`` safely, returning None when ``~user`` cannot be expanded."""
+    path = Path(raw)
+    try:
+        return path.expanduser()
+    except (RuntimeError, ValueError, OSError):
+        return None
+
+
 def reims_data_dir() -> Path:
     """Return reims-ctl's data directory (REIMS_CTL_DATA_DIR, else $XDG_DATA_HOME/reims-ctl)."""
     env_dir = os.environ.get(REIMS_CTL_DATA_DIR_ENV, "").strip()
     if env_dir:
-        return Path(env_dir).expanduser()
+        expanded = _safe_expanduser(env_dir)
+        if expanded is None:
+            raise ValueError(f"Invalid {REIMS_CTL_DATA_DIR_ENV} override: {env_dir!r}")
+        return expanded
     return xdg_data_home() / "reims-ctl"
 
 
 def reims_config_dir() -> Path:
     """Return reims-ctl's config directory (REIMS_CTL_CONFIG_DIR -> XDG_CONFIG_HOME/reims-ctl)."""
     env_dir = os.environ.get(REIMS_CTL_CONFIG_DIR_ENV, "").strip()
     if env_dir:
-        return Path(env_dir).expanduser()
+        expanded = _safe_expanduser(env_dir)
+        if expanded is None:
+            raise ValueError(f"Invalid {REIMS_CTL_CONFIG_DIR_ENV} override: {env_dir!r}")
+        return expanded
     return xdg_config_home() / "reims-ctl"
 
 
@@ -117,14 +148,20 @@ def is_generic_system_root(root: Path) -> bool:
     """Return True for shared system/toolchain prefixes (/, /usr, /usr/local, ~/.cargo)."""
     try:
         resolved = root.resolve()
-    except OSError:
+    except (OSError, RuntimeError):
         resolved = root
     generic_roots = {
         Path("/"),
         Path("/usr"),
         Path("/usr/local"),
-        (Path.home() / ".cargo").resolve(),
     }
+    home = _safe_home()
+    if home is not None:
+        cargo_root = home / ".cargo"
+        try:
+            generic_roots.add(cargo_root.resolve())
+        except (OSError, RuntimeError):
+            generic_roots.add(cargo_root)
     return resolved in generic_roots
 
 
@@ -202,18 +239,23 @@ def _append_unique(items: list[Path], candidate: Path) -> None:
         items.append(candidate)
 
 
-def _reims_ctl_qemu_current_dir() -> Path:
-    return reims_data_dir() / "qemu" / "current"
+def _reims_ctl_qemu_current_dir() -> Path | None:
+    reims_data = _safe_reims_data_dir()
+    if reims_data is None:
+        return None
+    return reims_data / "qemu" / "current"
 
 
 def find_reims_ctl(paths: SimboxPaths | None = None) -> Path | None:
     """Locate the reims-ctl binary across managed, cargo, system, and PATH locations."""
     resolved_paths = paths or SimboxPaths()
     candidates = [
         resolved_paths.engine_current_link / "bin" / "reims-ctl",
-        Path.home() / ".cargo" / "bin" / "reims-ctl",
-        _OPT_REIMS_DIR / "bin" / "reims-ctl",
     ]
+    home = _safe_home()
+    if home is not None:
+        candidates.append(home / ".cargo" / "bin" / "reims-ctl")
+    candidates.append(_OPT_REIMS_DIR / "bin" / "reims-ctl")
     for candidate in candidates:
         if _is_executable_file(candidate):
             return candidate
@@ -258,9 +300,10 @@ def find_qemu_binary(arch: str, paths: SimboxPaths | None = None) -> Path | None
         _append_unique(candidates, root / "qemu" / "bin" / binary_name)
         _append_unique(candidates, root / "qemu" / binary_name)
 
-    # 3. Source-built / reims-ctl managed QEMU under $XDG_DATA_HOME/reims-ctl/qemu/current
-    _append_unique(candidates, reims_qemu_current / "bin" / binary_name)
-    _append_unique(candidates, reims_qemu_current / binary_name)
+    # 3. Source-built / reims-ctl managed QEMU under $REIMS_CTL_DATA_DIR or $XDG_DATA_HOME/reims-ctl
+    if reims_qemu_current is not None:
+        _append_unique(candidates, reims_qemu_current / "bin" / binary_name)
+        _append_unique(candidates, reims_qemu_current / binary_name)
 
     # 4. System /opt/reims-vgpu/qemu/bin
     _append_unique(candidates, _OPT_REIMS_DIR / "qemu" / "bin" / binary_name)
@@ -300,8 +343,9 @@ def find_engine_tool(tool_name: str, paths: SimboxPaths | None = None) -> Path |
                 _append_unique(candidates, root / "qemu" / tool_name)
 
     reims_qemu_current = _reims_ctl_qemu_current_dir()
-    _append_unique(candid
```

**File**: `src/simbox/qmp.py` (modified, +204/-26)
```diff
@@ -34,6 +34,38 @@
 _VALID_SCREENDUMP_FORMATS = frozenset({"png", "ppm"})
 _VALID_MOUSE_BUTTONS = frozenset({"left", "right", "middle"})
 
+_MAX_INPUT_DELAY_MS = 60_000
+_MAX_JIT_INT_DIGITS = 30
+
+_JIT_GEN_CODE_RE = re.compile(
+    r"^[ \t]*gen code size[ \t]+([0-9]+)/([0-9]+)(?=[ \t]*(?:\r?$|\())",
+    re.MULTILINE,
+)
+_JIT_TB_COUNT_RE = re.compile(
+    r"^[ \t]*TB count[ \t]+([0-9]+)(?=[ \t]*(?:\r?$|\())",
+    re.MULTILINE,
+)
+_JIT_TB_FLUSH_RE = re.compile(
+    r"^[ \t]*TB flush count[ \t]+([0-9]+)(?=[ \t]*(?:\r?$|\())",
+    re.MULTILINE,
+)
+_JIT_TB_INVALIDATE_RE = re.compile(
+    r"^[ \t]*TB invalidate count[ \t]+([0-9]+)(?=[ \t]*(?:\r?$|\())",
+    re.MULTILINE,
+)
+_JIT_TLB_FULL_RE = re.compile(
+    r"^[ \t]*TLB full flushes[ \t]+([0-9]+)(?=[ \t]*(?:\r?$|\())",
+    re.MULTILINE,
+)
+_JIT_TLB_PARTIAL_RE = re.compile(
+    r"^[ \t]*TLB partial flushes[ \t]+([0-9]+)(?=[ \t]*(?:\r?$|\())",
+    re.MULTILINE,
+)
+_JIT_TLB_ELIDED_RE = re.compile(
+    r"^[ \t]*TLB elided flushes[ \t]+([0-9]+)(?=[ \t]*(?:\r?$|\())",
+    re.MULTILINE,
+)
+
 _QMP_CONTENTION_HINT = (
     "Verify the VM is running and no other QMP client (such as reims-ctl) is holding "
     "QEMU's single-client QMP monitor socket open."
@@ -104,22 +136,37 @@ def _validate_raw_path(path: Path | str, label: str) -> Path:
     return Path(raw)
 
 
+def _safe_value_repr(value: Any) -> str:
+    if isinstance(value, int) and not isinstance(value, bool) and value.bit_length() > 1024:
+        return f"<int ({value.bit_length()} bits)>"
+    return repr(value)
+
+
 def _validate_positive_timeout(value: float, label: str) -> float:
-    if (
-        isinstance(value, bool)
-        or not isinstance(value, (int, float))
-        or not math.isfinite(value)
-        or value <= 0
-    ):
-        raise QmpError(f"{label} must be a finite number > 0, got {value!r}")
+    if isinstance(value, bool) or not isinstance(value, (int, float)):
+        raise QmpError(f"{label} must be a finite number > 0, got {_safe_value_repr(value)}")
+    try:
+        finite = math.isfinite(value)
+    except OverflowError:
+        finite = False
+    if not finite or value <= 0:
+        raise QmpError(f"{label} must be a finite number > 0, got {_safe_value_repr(value)}")
     return float(value)
 
 
-def _validate_int(value: int, label: str, *, minimum: int | None = None) -> int:
+def _validate_int(
+    value: int,
+    label: str,
+    *,
+    minimum: int | None = None,
+    maximum: int | None = None,
+) -> int:
     if isinstance(value, bool) or not isinstance(value, int):
-        raise QmpError(f"{label} must be an integer, got {value!r}")
+        raise QmpError(f"{label} must be an integer, got {_safe_value_repr(value)}")
     if minimum is not None and value < minimum:
-        raise QmpError(f"{label} must be >= {minimum}, got {value}")
+        raise QmpError(f"{label} must be >= {minimum}, got {_safe_value_repr(value)}")
+    if maximum is not None and value > maximum:
+        raise QmpError(f"{label} must be <= {maximum}, got {_safe_value_repr(value)}")
     return value
 
 
@@ -140,6 +187,68 @@ def fnv1a_64(data: bytes) -> int:
     return h
 
 
+def _parse_jit_int_digits(raw_digits: str) -> int | None:
+    if len(raw_digits) > _MAX_JIT_INT_DIGITS:
+        return None
+    try:
+        return int(raw_digits)
+    except ValueError:
+        return None
+
+
+def _parse_optional_jit_int(pattern: re.Pattern[str], raw_text: str) -> int | None:
+    match = pattern.search(raw_text)
+    return _parse_jit_int_digits(match.group(1)) if match is not None else None
+
+
+def parse_qemu_jit_info(raw_text: str) -> dict[str, bool | int | float | str | None]:
+    """Parse QEMU HMP `info jit` output into structured TCG JIT cache and TLB statistics."""
+    if not isinstance(raw_text, str):
+        raise QmpError(f"raw_text must be a string, got {type(raw_text).__name__}")
+
+    gen_match = _JIT_GEN_CODE_RE.search(raw_text)
+    if gen_match is None:
+        cleaned_msg = raw_text.strip() or None
+        return {
+            "tcg_active": False,
+            "gen_code_bytes": None,
+            "tb_capacity_bytes": None,
+            "utilization_pct": None,
+            "tb_count": None,
+            "tb_flush_count": None,
+            "tb_invalidate_count": None,
+            "tlb_full_flushes": None,
+            "tlb_partial_flushes": None,
+            "tlb_elided_flushes": None,
+            "message": cleaned_msg,
+        }
+
+    gen_code_bytes = _parse_jit_int_digits(gen_match.group(1))
+    tb_capacity_bytes = _parse_jit_int_digits(gen_match.group(2))
+    utilization_pct: float | None = None
+    if gen_code_bytes is not None and tb_capacity_bytes is not None and tb_capacity_bytes > 0:
+        try:
+            pct = (gen_code_bytes / tb_capacity_bytes) * 100.0
+        except OverflowError:
+            pct = math.nan
+        if math.isfinite(pct):
+            utilization_pct = round(pct, 2)
+
+    return {
+        "tcg_active":
```

#### Recent Merged Pull Requests:
- **PR #31** (2026-12-11): chore(release): prepare v0.1.1 (@anshpay)
- **PR #27** (2026-12-11): fix(net): validate HTTP Content-Length to reject truncated downloads (@anshpay)
- **PR #26** (2026-12-11): fix: update compat baselines, wire config.toml into dev/turbo/host/drivers, and check relative imports (@anshpay)
- **PR #24** (2026-12-11): chore: align changelog, narrow trademark scope, and SHA-pin GitHub Actions (@anshpay)
- **PR #22** (2026-12-11): fix(iphone): ignore non-string fields in simctl device listing (@MSedgeMC)
- **PR #21** (closed): chore(deps): bump softprops/action-gh-release from 2 to 3 (@dependabot[bot])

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

## X. harden live simulator CLI timeouts, open-ui Xcode lookup, and optimize reporting

**RULE**:
When implementing operations in `src/simbox/cli.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anshpay/simbox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4c3c9a3b`: harden live simulator CLI timeouts, open-ui Xcode lookup, and optimize reporting. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/simbox/cli.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    iphone_list.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl list timeout in seconds (default: 90).",
    )
    iphone_boot.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl boot timeout in seconds (default: 180).",
    )
    iphone_shutdown.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl shutdown timeout in seconds (default: 60).",
    )
    iphone_install.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl install timeout in seconds (default: 300).",
    )
    iphone_open_url.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl openurl timeout in seconds (default: 60).",
    )
        help="Screenshot timeout in seconds per guest command (default: 60).",
    iphone_displays.add_argument(
        "--timeout",
        type=float,
        default=None,
        help="Guest simctl display enumeration timeout in seconds (default: 60).",
    )
    iphone_display.add_argument(
        "--timeout",
        type=float,
   
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        help="Screenshot timeout in seconds (default: 60).",
        devices = bridge.list_devices()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4c3c9a3b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
