# Domain G — Architecture Intelligence: Architecture Intelligence: anshpay-simbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "anshpay-simbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T20:54:07.375Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-anshpay-simbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anshpay-simbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T20:54:07.375Z`  
> **Learning ID**: `LEARN-EVO-anshpay-simbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from anshpay-simbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/anshpay-simbox-learnings.md`  
> **Source**: github ([https://github.com/anshpay/simbox](https://github.com/anshpay/simbox))  
> **Source Version**: `865458ad`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T20:53:56.686Z  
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
> **Harvest Timestamp**: 2026-12-19T20:53:56.681Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `anshpay/simbox`
- **Description**: Open-source execution fabric for mobile & Apple development: Linux x86sim/KVM/Android, outbound Mac/device mesh, policy routing, .simtrace/.simstate, and visual sweeps.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 3699 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md, Dockerfile.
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
        help="Install or inspect the simulator and VM engines.",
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
    engine_install.set_defaults(apple_notice=True)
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
                    "
```

### Core Architecture Module: `src/simbox/cli/state.py`
```
"""PEP 562 lazy CLI registration and handlers for ``simbox state``."""

from __future__ import annotations

import argparse
import sys
from typing import TYPE_CHECKING, Any

from simbox.cli.common import (
    optional_cli_path,
    parse_kv_pairs,
    print_output,
    require_cli_path,
    resolve_attr,
)
from simbox.cli.fabric_common import (
    add_remote_mesh_flags,
    build_optional_remote_client,
    emit_fabric_json,
    load_optional_spec,
    make_child_json_parent,
)
from simbox.core.fs import read_bounded_regular_bytes
from simbox.core.validate import strict_json_loads
from simbox.errors import FabricError
from simbox.paths import SimboxPaths

if TYPE_CHECKING:
    from simbox.config import SimboxConfig

_CHECKPOINT_WARNING = (
    "Simbox v0.1.5 and v0.1.6 reject checkpoints containing parent_sha256 and parent_state_id. "
    "Keep the original archive for rollback."
)
_BACKEND_CHOICES: tuple[str, ...] = ("linux-x86sim", "mac-native")
_MAX_DEFAULTS_JSON_BYTES = 4 * 1024 * 1024


def _add_node_flags(parser: argparse.ArgumentParser) -> None:
    parser.add_argument("--spec", default=None, metavar="PATH", help="Path to simbox.toml.")
    parser.add_argument("--target-node", default=None, help="Pin execution to a specific node_id.")
    parser.add_argument(
        "--backend",
        action="append",
        choices=_BACKEND_CHOICES,
        default=[],
        help="Prefer a backend with app state capture and restore (repeatable).",
    )
    parser.add_argument(
        "--timeout",
        type=float,
        default=120.0,
        help="Operation timeout in seconds (default: 120.0).",
    )
    add_remote_mesh_flags(parser)


def register_state_parsers(
    subparsers: argparse._SubParsersAction[argparse.ArgumentParser],
    json_parent: argparse.ArgumentParser,
) -> None:
    """Register ``simbox state`` subcommands."""
    child_json = make_child_json_parent()
    state_p = subparsers.add_parser(
        "state",
        parents=[json_parent],
        allow_abbrev=False,
        help="Pack, verify, extract, fork, checkpoint, diff, capture, and restore "
        "portable .simstate fixtures.",
    )
    state_sub = state_p.add_subparsers(dest="state_cmd", required=True)

    pack_p = state_sub.add_parser(
        "pack",
        parents=[child_json],
        allow_abbrev=False,
        help="Pack app-container files, defaults, and permissions into a .simstate fixture.",
    )
    pack_p.add_argument("dest", help="Output .simstate archive path.")
    pack_p.add_argument("--name", required=True, help="Fixture name slug.")
    pack_p.add_argument("--bundle-id", required=True, help="Target app bundle identifier.")
    pack_p.add_argument("--platform", default="ios", help="Target platform (default: ios).")
    pack_p.add_argument(
        "--files-dir",
        default=None,
        metavar="DIR",
        help="Directory containing Documents/, Library/Preferences/, etc.",
    )
    pack_p.add_argument(
        "--defaults-json",
        default=None,
        metavar="PATH",
        help="Optional JSON file containing raw UserDefaults key/value pairs.",
    )
    pack_p.add_argument(
        "--encoded-defaults",
        action="store_true",
        default=False,
        help=(
            "Interpret --defaults-json as already-encoded Simbox plist marker JSON "
            "(for lossless data/date markers)."
        ),
    )
    pack_p.add_argument(
        "--permission",
        action="append",
        default=[],
        metavar="SERVICE=ACTION",
        help="TCC permission mapping (repeatable, e.g. photos=grant).",
    )
    pack_p.add_argument("--notes", default="", help="Optional fixture description.")
    pack_p.add_argument(
        "--no-redact",
        action="store_true",
        help="Disable automatic secret redaction on defaults/notes.",
    )

    insp_p = state_sub.add_parser(
        "inspect",
        parents=[child_json],
        allow_abbrev=False,
        help="Verify and display metadata for a .simstate fixture.",
    )
    insp_p.add_argument("state_file", help="Path to .simstate archive.")

    ver_p = state_sub.add_parser(
        "verify",
        parents=[child_json],
        allow_abbrev=False,
        help="Stream-verify SHA-256 integrity and safety limits of a .simstate fixture.",
    )
    ver_p.add_argument("state_file", help="Path to .simstate archive.")

    ext_p = state_sub.add_parser(
        "extract",
        parents=[child_json],
        allow_abbrev=False,
        help="Verify and atomically extract a .simstate fixture to a directory.",
    )
    ext_p.add_argument("state_file", help="Path to .simstate archive.")
    ext_p.add_argument("dest_dir", help="Destination directory.")
    ext_p.add_argument("--overwrite", action="store_true", help="Replace existing destination.")

    fork_p = state_sub.add_parser(
        "fork",
        parents=[child_json],
        allow_abbrev=False,
        help="Create a private writable workspace from a verified local .simstate fixture.",
    )
    fork_p.add_argument("state_file", help="Path to .simstate archive.")
    fork_p.add_argument(
        "--name", required=True, help="New workspace name under SIMBOX_HOME/state-forks."
    )
    fork_p.add_argument(
        "--parent-sha256", required=True, help="Expected lowercase SHA-256 of the archive bytes."
    )

    checkpoint = state_sub.add_parser(
        "checkpoint",
        description=_CHECKPOINT_WARNING,
        parents=[child_json],
        allow_abbrev=False,
        help="Save a writable fork without replacing existing files. " + _CHECKPOINT_WARNING,
    )
    checkpoint.add_argument("name", help="Workspace name under SIMBOX_HOME/state-forks.")
    checkpoint.add_argument("dest", help="New .simstate archive path outside state-forks.")
    checkpoint.add_argument("--parent", required=True, help="Original parent .simstate archive.")
    checkpoint.add_argument(
        "--parent-sha256", required=True, help="Trusted SHA-256 of the parent archive."
    )

    diff_p = state_sub.add_parser(
        "diff",
        parents=[child_json],
        allow_abbrev=False,
        help="Compare two verified .simstate fixtures.",
    )
    diff_p.add_argument("left_state", help="Baseline .simstate archive.")
    diff_p.add_argument("right_state", help="Candidate .simstate archive.")

    diff_p.add_argument(
        "--require-identical",
        action="store_true",
        help="Exit 1 if fixture contents differ. Ignore names, state IDs and timestamps.",
    )

    cap_p = state_sub.add_parser(
        "capture",
        parents=[child_json],
        allow_abbrev=False,
        help="Capture live app state from a simulator/device into a .simstate fixture.",
    )
    cap_p.add_argument("device", help="Target simulator/device name.")
    cap_p.add_argument("bundle_id", help="Target app bundle identifier.")
    cap_p.add_argument("dest", help="Output .simstate archive path.")
    cap_p.add_argument("--name", default=None, help="Optional fixture name slug.")
    cap_p.add_argument("--platform", default="ios", help="Target platform (default: ios).")
    cap_p.add_argument(
        "--permission",
        action="append",
        default=[],
        metavar="SERVICE=ACTION",
        help="Additional TCC permission metadata to record (repeatable).",
    )
    cap_p.add_argument("--notes", default="", help="Optional fixture notes.")
    cap_p.add_argument(
        "--no-redact",
        action="store_true",
        help="Disable automatic secret redaction on captured defaults/notes.",
    )
    _add_node_flags(cap_p)

    rest_p = state_sub.add_parser(
        "restore",
        parents=[child_json],
        allow_abbrev=False,
        help="Verify and restore a .simstate fixture onto a target simulator/device.",
    )
    rest_p.add_argument("state_file", help="Path to .simstate archive.")
    rest_p.add_argument("device", help="Target simulator/device name.")
    rest_p.add_argument(
        "--bundle-id",
        default=None,
        help="Optional bundle_id assertion (must match fixture bundle_id).",
    )
    rest_p.add_argument(
        "--strict-permissions",
        action="store_true",
        help="Fail closed when the target backend cannot apply fixture TCC permissions.",
    )
    _add_node_flags(rest_p)


def handle_state_command(
    paths: SimboxPaths,
    args: argparse.Namespace,
    *,
    config: SimboxConfig | None = None,
) -> int:
    """Handle ``simbox state`` subcommands."""
    _ = config
    cmd = args.state_cmd
    want_json = bool(getattr(args, "json", False))

    if cmd == "pack":
        dest = require_cli_path(args.dest, "dest", err_cls=FabricError)
        files_dir = optional_cli_path(args.files_dir, "--files-dir", err_cls=FabricError)
        defaults: dict[str, Any] = {}
        if args.defaults_json is not None:
            def_path = require_cli_path(args.defaults_json, "--defaults-json", err_cls=FabricError)
            try:
                raw_bytes = read_bounded_regular_bytes(def_path, _MAX_DEFAULTS_JSON_BYTES)
            except OSError as exc:
                raise FabricError(f"Failed to read {def_path}: {exc}") from exc
            try:
                parsed = strict_json_loads(raw_bytes.decode("utf-8"))
            except RecursionError as exc:
                raise FabricError(
                    "Defaults JSON exceeds maximum nesting depth",
                    hint="Flatten nested structures in --defaults-json to 32 levels or fewer.",
                ) from exc
            except (UnicodeDecodeError, ValueError) as exc:
                raise FabricError(f"Invalid JSON in {def_path}: {exc}") from exc
            if not isinstance(parsed, dict):
                raise FabricError("--defaults-json must contain a JSON object")
            defaults = parsed
        perms = parse_kv_pairs(args.permission or [])
        fixture = resolve_attr("create_simstate")(
            dest,
            name=args.name,
            bundle_id=args.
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
import sys
import tempfile
import threading
import weakref
from collections.abc import Iterator, Sequence
from pathlib import Path
from typing import Any

from simbox._png import MAX_PNG_FILE_BYTES
from simbox.errors import (
    DiskSpaceError,
    EngineInstallError,
    IphoneBridgeError,
    SimboxError,
    VmError,
)

logger = logging.getLogger(__name__)

MAX_TOML_BYTES = 2 * 1024 * 1024  # 2 MiB cap for reading vm.toml / vms.toml
VM_LIFECYCLE_LOCK_NAME = ".simbox-vm.lock"

_AT_FDCWD = -100
_RENAME_NOREPLACE = 1
_RENAME_EXCHANGE = 2
_DARWIN_RENAME_EXCL = 0x00000004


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


def fsync_dir_strict(directory: Path) -> None:
    """Strictly fsync a directory fd, propagating open or sync OSErrors."""
    flags = os.O_RDONLY | getattr(os, "O_DIRECTORY", 0) | getattr(os, "O_CLOEXEC", 0)
    dir_fd = os.open(directory, flags)
    try:
        os.fsync(dir_fd)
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
            with contextlib.suppress(OSError):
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
            with contextlib.suppress(OSError):
                tmp_path.unlink(missing_ok=True)


def atomic_write_json(
    path: Path,
    payload: Any,
    *,
    indent: int | None = 2,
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


def try_rename_noreplace(src: Path, dst: Path) -> bool | None:
    """Atomically rename ``src`` to ``dst`` only when ``dst`` does not exist.

    Uses macOS ``renamex_np(RENAME_EXCL)`` and Linux ``renameat2(RENAME_NOREPLACE)``.
    Returns ``True`` on success, ``False`` if ``dst`` already exists (``EEXIST``/``ENOTEMPTY``),
    or ``None`` if atomic no-replace rename is unavailable on this host/filesystem.
    Re-raises ``OSError`` for any other rename failure.
    """
    if sys.platform == "darwin":
        import ctypes

        try:
            libsystem = ctypes.CDLL("libSystem.B.dylib", use_errno=True)
            renamex_np = libsystem.renamex_np
        except (OSError, AttributeError):
            return None

        renamex_np.argtypes = [
            ctypes.c_char_p,
            ctypes.c_char_p,
            ctypes.c_uint,
        ]
        renamex_np.restype = ctypes.c_int
        ctypes.set_errno(0)
        rc = renamex_np(
            os.fsencode(src),
            os.fsencode(dst),
            _DARWIN_RENAME_EXCL,
        )
        if rc == 0:
            return True
        err = ctypes.get_errno()
        if err in (errno.EEXIST, errno.ENOTEMPTY):
            return False
        if err in (errno.ENOTSUP, errno.EOPNOTSUPP, errno.EINVAL, errno.ENOSYS):
            return None
        raise OSError(err, os.strerror(err), str(src), None, str(dst))

    if sys.platform != "linux":
        return None

    import ctypes

    try:
        libc = ctypes.CDLL(None, use_errno=True)
        renameat2 = libc.renameat2
    except (OSError, AttributeError):
        return None

    renameat2.argtypes = [
        ctypes.c_int,
        ctypes.c_char_p,
        ctypes.c_int,
        ctypes.c_char_p,
        ctypes.c_uint,
    ]
    renameat2.restype = ctypes.c_int
    ctypes.set_errno(0)
    rc = renameat2(
        _AT_FDCWD,
        os.fsencode(src),
        _AT_FDCWD,
        os.fsencode(dst),
        _RENAME_NOREPLACE,
    )
    if rc == 0:
        return True
    err = ctypes.get_errno()
    if err in (errno.EEXIST, errno.ENOTEMPTY):
        return False
    if err in (errno.ENOSYS, errno.EINVAL, errno.EOPNOTSUPP, errno.ENOTSUP):
        return None
    raise OSError(err, os.strerror(err), str(src), None, str(dst))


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
  
```

### Core Architecture Module: `src/simbox/core/host.py`
```
"""Pure Linux host probe helpers shared by doctor, optimize, and turbo."""

from __future__ import annotations

import ctypes
import fcntl
import os
import re
import shutil
import stat
import struct
import subprocess
import sys
from collections.abc import Mapping, Sequence
from dataclasses import dataclass
from pathlib import Path
from typing import Literal

from simbox.core.fs import read_bounded_proc_bytes
from simbox.core.validate import has_control_chars

_OCTAL_ESCAPE_RE = re.compile(r"\\([0-7]{3})")
_GPU_HEADER_RE = re.compile(r"^(GPU\d+)\s*:\s*$")
_KV_RE = re.compile(r"^\s*([A-Za-z0-9_]+)\s*=\s*(.+?)\s*$")
_HARDWARE_VULKAN_DEVICE_TYPES: frozenset[str] = frozenset(
    {
        "PHYSICAL_DEVICE_TYPE_DISCRETE_GPU",
        "PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU",
        "PHYSICAL_DEVICE_TYPE_VIRTUAL_GPU",
    }
)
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


MountTableEntry = tuple[tuple[str, ...], str]


def parse_mounts_table(mounts_content: str) -> tuple[MountTableEntry, ...]:
    """Parse /proc/mounts content once into normalized (mount_parts, fstype) entries."""
    entries: list[MountTableEntry] = []
    for line in mounts_content.splitlines():
        stripped = line.strip()
        if not stripped or stripped.startswith("#"):
            continue
        fields = stripped.split()
        if len(fields) < 3:
            continue
        mountpoint = _unescape_mount_path(fields[1])
        fstype = fields[2]
        entries.append((_normalize_posix_parts(mountpoint), fstype))
    return tuple(entries)


def lookup_mount_fstype(mounts_table: Sequence[MountTableEntry], target_path: Path) -> str | None:
    """Find the filesystem type for target_path from a pre-parsed mounts table."""
    target_parts = _normalize_posix_parts(target_path)
    best_len = -1
    best_fstype: str | None = None

    for mount_parts, fstype in mounts_table:
        if len(mount_parts) > len(target_parts):
            continue
        if target_parts[: len(mount_parts)] != mount_parts:
            continue

        if len(mount_parts) >= best_len:
            best_len = len(mount_parts)
            best_fstype = fstype

    return best_fstype


def parse_mount_fstype(mounts_content: str, target_path: Path) -> str | None:
    """Find the filesystem type for target_path via longest mountpoint prefix match."""
    return lookup_mount_fstype(parse_mounts_table(mounts_content), target_path)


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


def _append_valid_gpu(gpus: list[dict[str, str]], candidate: dict[str, str] | None) -> None:
    if candidate is not None and ("device_name" in candidate or "api_version" in candidate):
        gpus.append(candidate)


def parse_vulkaninfo_summary(output: str) -> list[dict[str, str]]:
    """Extract GPU device summaries from ``vulkaninfo --summary`` output."""
    gpus: list[dict[str, str]] = []
    current: dict[str, str] | None = None
    in_devices = False

    key_map = {
        "deviceName": "device_name",
        "driverName": "driver_name",
        "driverInfo": "driver_info",
        "apiVersion": "api_version",
        "driverVersion": "driver_version",
        "deviceType": "device_type",
        "vendorID": "vendor_id",
        "deviceID": "device_id",
    }

    for raw_line in output.splitlines():
        stripped = raw_line.strip()
        is_indented = bool(raw_line) and raw_line[0].isspace()

        if not in_devices:
            if not is_indented and stripped == "Devices:":
                in_devices = True
            continue

        if not stripped:
            continue

        if not is_indented:
            # Skip underline separator lines like "========" or "--------".
            if set(stripped) <= {"=", "-"}:
                continue
            header_match = _GPU_HEADER_RE.match(stripped)
            if header_match:
                _append_valid_gpu(gpus, current)
                current = {"id": header_match.group(1)}
                continue
            # Any other non-indented section header ends the Devices: section.
            if stripped.endswith(":"):
                _append_valid_gpu(gpus, current)
                current = None
                break
            continue

        if current is None:
            continue

        kv_match = _KV_RE.match(raw_line)
        if kv_match:
            raw_key, value = kv_match.group(1), kv_match.group(2)
            mapped = key_map.get(raw_key)
            if mapped is not None:
                current[mapped] = value

    _append_valid_gpu(gpus, current)
    return gpus


def is_hardware_vulkan_gpu(gpu: Mapping[str, str]) -> bool:
    """Return True if a parsed vulkaninfo GPU entry is a recognized hardware GPU."""
    return (
        not is_software_vulkan_gpu(gpu)
        and bool(gpu.get("device_name", "").strip())
        and gpu.get("device_type") in _HARDWARE_VULKAN_DEVICE_TYPES
    )


@dataclass(frozen=True)
class HostVulkanGpuProbe:
    """Outcome of probing the host Vulkan GPU stack via ``vulkaninfo --summary``."""

    gpu_available: bool
    gpu_name: str | None
    state: Literal["hardware", "software", "unavailable", "unknown"]
    gpus: tuple[dict[str, str], ...] = ()
    warning: str | None = None


def probe_host_vulkan_gpu(*, timeout: float = 5.0) -> HostVulkanGpuProbe:
    """Probe the Linux host's usable Vulkan GPUs via ``vulkaninfo --summary``.

    Distinguishes hardware Vulkan GPUs (discrete/integrated/virtual) from CPU
    software renderers (``lavapipe``/``llvmpipe``/``swiftshader``), unavailable
    stacks, and missing/failing probes. Always runs with ``LC_ALL=C`` and a
    bounded timeout and never raises on missing tools or subprocess failure.
    """
    vulkaninfo = shutil.which("vulkaninfo")
    if not vulkaninfo:
        return HostVulkanGpuProbe(
            gpu_available=False,
            gpu_name=None,
            state="unknown",
            gpus=(),
            warning="vulkaninfo not found in PATH; unable to verify hardware Vulkan GPU.",
        )

    try:
        proc = subprocess.run(
            [vulkaninfo, "--summary"],
            capture_output=True,
            encoding="utf-8",
            errors="replace",
            env={**os.environ, "LC_ALL": "C"},
            timeout=timeout,
            check=False,
        )
    except (OSError, subprocess.TimeoutExpired) as exc:
        return HostVulkanGpuProbe(
            gpu_available=False,
            gpu_name=None,
            state="unknown",
            gpus=(),
            warning=f"vulkaninfo --summary failed to run: {exc}",
        )

    if proc.returncode != 0:
        stderr_snippet = " | ".join(proc.stderr.strip().splitlines()[:2])
        detail = f" ({stderr_snippet})" if stderr_snippet else ""
        return HostVulkanGpuProbe(
            gpu_available=Fa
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
    try:
        port = parsed.port
    except ValueError as exc:
        raise EngineInstallError(f"Malformed URL {url!r}: {exc}") from exc
    if port is not None and port != 443:
        raise EngineInstallError(
            f"Refusing URL with non-default HTTPS port {port}: {url!r} (only port 443 is allowed)"
        )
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


def _extract_response_socket(resp: Any) -> Any:
    """Best-effort lookup of the underlying socket for per-read deadline enforcement."""
    fp = getattr(resp, "fp", None)
    raw = getattr(fp, "raw", None) if fp is not None else None
    sock = getattr(raw, "_sock", None) if raw is not None else None
    if sock is not None and callable(getattr(sock, "settimeout", None)):
        return sock
    return None


def read_bounded_stream(
    resp: Any,
    *,
    max_bytes: int,
    deadline: float,
    url: str,
    sink: BinaryIO | None = None,
    sock: Any = None,
) -> bytes:
    """Stream from an HTTP response with strict byte limit, deadline, and Content-Length che
```

### Core Architecture Module: `src/simbox/core/subproc.py`
```
"""Safe argv subprocess execution, LC_ALL=C environment helpers, and bounded pipe draining."""

from __future__ import annotations

import contextlib
import os
import selectors
import signal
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


def run_bounded(
    argv: list[str],
    *,
    env: Mapping[str, str],
    cwd: str | None,
    timeout: float,
    max_bytes: int,
    stage_out: list[str] | None = None,
) -> subprocess.CompletedProcess[str]:
    """Drain both pipes on one thread, retaining a bounded tail of each stream.

    When ``stage_out`` is provided, records:
    - ``["pre_launch"]`` before validation and selector creation (``Popen`` was never entered),
    - ``["spawning"]`` immediately before calling ``subprocess.Popen`` (errors inside ``Popen``
      may be confirmed pre-exec/pipe-setup failures or post-fork parent-side errors), and
    - ``["launched"]`` immediately after ``subprocess.Popen`` returns (child has launched).
    """
    if stage_out is not None:
        stage_out[:] = ["pre_launch"]
    if max_bytes <= 0:
        raise ValueError("max_bytes must be positive")
    deadline = time.monotonic() + timeout
    buffers = (bytearray(), bytearray())
    truncated = [False, False]
    with selectors.DefaultSelector() as selector:
        if stage_out is not None:
            stage_out[:] = ["spawning"]
        with subprocess.Popen(
            argv,
            stdin=subprocess.DEVNULL,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            env=env,
            cwd=cwd,
            start_new_session=True,
        ) as proc:
            if stage_out is not None:
                stage_out[:] = ["launched"]
            try:
                for index, pipe in enumerate((proc.stdout, proc.stderr)):
                    if pipe is None:
                        raise OSError("Missing subprocess pipe")
                    os.set_blocking(pipe.fileno(), False)
                    selector.register(pipe, selectors.EVENT_READ, index)
                while selector.get_map():
                    remaining = deadline - time.monotonic()
                    if remaining <= 0:
                        raise subprocess.TimeoutExpired(argv, timeout)
                    for key, _ in selector.select(min(remaining, 1.0)):
                        try:
                            chunk = os.read(key.fd, 65536)
                        except BlockingIOError:
                            continue
                        if not chunk:
                            selector.unregister(key.fd)
                            continue
                        buf = buffers[key.data]
                        buf.extend(chunk)
                        if len(buf) > max_bytes:
                            truncated[key.data] = True
                            del buf[:-max_bytes]
                code = proc.wait(timeout=max(0.0, deadline - time.monotonic()))
            except BaseException:
                pgid = proc.pid
                try:
                    if proc.poll() is None:
                        with contextlib.suppress(ProcessLookupError, PermissionError, OSError):
                            os.killpg(pgid, signal.SIGTERM)
                        with contextlib.suppress(ProcessLookupError, OSError):
                            proc.terminate()
                        try:
                            proc.wait(timeout=0.2)
                        except subprocess.TimeoutExpired:
                            with contextlib.suppress(ProcessLookupError, PermissionError, OSError):
                                os.killpg(pgid, signal.SIGKILL)
                            with contextlib.suppress(ProcessLookupError, OSError):
                                proc.kill()
                finally:
                    with contextlib.suppress(ProcessLookupError, PermissionError, OSError):
                        os.killpg(pgid, signal.SIGKILL)
                    if proc.poll() is None:
                        with contextlib.suppress(ProcessLookupError, OSError):
                            proc.kill()
                    with contextlib.suppress(subprocess.TimeoutExpired, OSError):
                        proc.wait(timeout=0.2)
                raise

    def decode(index: int) -> str:
        # Never let a truncated suffix masquerade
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


def _parse_finite_json_float(token: str) -> float:
    value = float(token)
    if not math.isfinite(value):
        raise ValueError(f"non-finite float not allowed: {token!r}")
    return value


def strict_json_loads(raw_json: str) -> Any:
    """Parse JSON while rejecting NaN, Infinity, -Infinity, overflowing floats, and deep nesting."""
    try:
        return json.loads(
            raw_json,
            parse_constant=_reject_json_constant,
            parse_float=_parse_finite_json_float,
        )
    except RecursionError as exc:
        raise ValueError("JSON nesting too deep") from exc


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

### Core Architecture Module: `src/simbox/deploy/mesh_worker.py`
```
"""Outbound heterogeneous mesh worker daemon powering ``simbox join``."""

from __future__ import annotations

import base64
import contextlib
import errno
import fcntl
import hashlib
import http.client
import io
import json
import logging
import os
import secrets
import select
import shutil
import socket
import ssl
import stat
import subprocess
import tempfile
import threading
import time
from collections.abc import Mapping, Sequence
from dataclasses import dataclass, field, replace
from pathlib import Path
from typing import Any

from simbox._png import parse_and_validate_png_bytes
from simbox.core.fs import atomic_write_bytes, atomic_write_json, read_bounded_regular_bytes
from simbox.core.net import read_bounded_stream
from simbox.core.subproc import run_process_group_bounded
from simbox.core.validate import has_control_chars, has_surrogates, strict_json_loads
from simbox.errors import FabricError, SimboxError, SubprocessError
from simbox.fabric.artifacts import ArtifactStore
from simbox.fabric.cas_transfer import (
    MAX_CAS_WIRE_BYTES,
    ArtifactTransferLimit,
    ArtifactUnavailable,
    materialize_artifact_for_install,
    pack_artifact_archive,
    unpack_and_import_artifact_archive,
    validate_cas_artifact_id,
)
from simbox.fabric.drivers import build_default_registry
from simbox.fabric.mesh_protocol import (
    DEFAULT_EXEC_TIMEOUT_SECONDS,
    DEFAULT_INSTALL_EXEC_TIMEOUT_SECONDS,
    MAX_MESH_BODY_BYTES,
    MAX_MESH_FRAME_BYTES,
    MAX_MESH_TIMEOUT_SECONDS,
    MAX_OPS_JOURNAL_BYTES,
    MAX_STEP_LOG_BYTES,
    MAX_WORKER_OPS,
    MESH_OFFLINE_SECONDS,
    MESH_PROTOCOL_VERSION,
    VALID_MESH_OPS,
    MeshJobRequest,
    MeshJobResult,
    MeshOperationError,
    check_mandatory_step_provenance,
    decode_and_validate_mesh_png,
    normalize_console_origin,
    normalize_remote_manifest,
    sanitize_optional_timing_ms,
    validate_console_origin,
    validate_enrollment_id,
    validate_exec_timeout,
    validate_job_id,
    validate_join_code,
    validate_lease_generation,
    validate_mesh_features,
    validate_mesh_labels,
    validate_mesh_outcome,
    validate_mesh_timeout,
    validate_op_id,
    validate_relative_exec_path,
    validate_request_digest,
    validate_session_id,
    validate_step_command,
    validate_step_env,
    validate_worker_token,
    verify_git_source_rev,
)
from simbox.fabric.models import (
    ArtifactManifest,
    BackendKind,
    DeviceSpec,
    DriverActionResult,
    NodeCapabilityManifest,
    NodeStatus,
    StepKind,
    validate_fabric_slug,
)
from simbox.fabric.protocol import (
    BootPinUnsupported,
    DriverRegistry,
    SimboxDriver,
    call_driver_boot_device,
    call_driver_stop_device,
    host_cpu_cores,
    host_memory_gb,
    merge_labels,
    normalize_host_arch,
    normalize_host_os,
    sanitize_json_data,
    sanitize_single_line,
    sanitize_warning,
    utc_now_iso,
)
from simbox.paths import SimboxPaths

logger = logging.getLogger(__name__)

WORKER_JOURNAL_SCHEMA_VERSION = 1
_DEFAULT_EXCHANGE_TIMEOUT = 15.0
_MAX_RESPONSE_BYTES = 256 * 1024
_MAX_CREDENTIAL_BYTES = 64 * 1024
_MAX_BACKOFF_SECONDS = 30.0
_DEFAULT_HEARTBEAT_INTERVAL = max(1.0, min(5.0, MESH_OFFLINE_SECONDS / 3.0))
_VALID_MESH_ROUTES: frozenset[str] = frozenset({"pair", "poll"})
_BACKEND_PREFERENCE: tuple[BackendKind, ...] = (
    BackendKind.MAC_NATIVE,
    BackendKind.LINUX_X86SIM,
    BackendKind.LINUX_KVM_VM,
    BackendKind.ANDROID,
    BackendKind.MAC_TART_VM,
    BackendKind.PHYSICAL_IOS,
)
_BACKEND_RANK: dict[BackendKind, int] = {b: i for i, b in enumerate(_BACKEND_PREFERENCE)}
_JOURNAL_STATES: frozenset[str] = frozenset({"running", "completed", "failed", "uncertain"})
_CAS_STREAM_CHUNK_BYTES = 64 * 1024
_ALLOWED_REMOTE_TOOLS: frozenset[str] = frozenset(
    {"swift", "xcodebuild", "xcrun", "xtool", "simbox", "gradle"}
)
_SAFE_PASSTHROUGH_ENV_EXACT: frozenset[str] = frozenset(
    {
        "PATH",
        "HOME",
        "USER",
        "LOGNAME",
        "LANG",
        "TMPDIR",
        "TEMP",
        "TMP",
        "TERM",
        "DEVELOPER_DIR",
        "ANDROID_HOME",
        "ANDROID_SDK_ROOT",
        "JAVA_HOME",
    }
)
_SAFE_PASSTHROUGH_ENV_PREFIXES: tuple[str, ...] = ("XDG_", "SWIFT_")
_SENSITIVE_ENV_SUBSTRINGS: tuple[str, ...] = ("TOKEN", "SECRET", "PASSWORD", "PASSWD", "API_KEY")


_NON_INSTALLABLE_BACKENDS: frozenset[BackendKind] = frozenset({BackendKind.MAC_TART_VM})


def compute_worker_mesh_features(
    *,
    allow_remote_exec: bool = False,
    exec_root: Path | None = None,
    backend: BackendKind | None = None,
) -> tuple[str, ...]:
    """Return canonical mesh feature flags advertised by this worker.

    Omits ``cas-install`` for backends whose ``install_app()`` is unsupported
    (such as ``mac-tart-vm``).
    """
    features: list[str] = []
    if backend is None or backend not in _NON_INSTALLABLE_BACKENDS:
        features.append("cas-install")
    if allow_remote_exec and exec_root is not None:
        features.append("run-step")
    return validate_mesh_features(features)


class MeshWorkerRejected(MeshOperationError):
    """Console rejected the join code or worker credential (HTTP 401); stop retrying."""

    def __init__(self, message: str, *, hint: str | None = None) -> None:
        super().__init__(message, code="worker_rejected", http_status=401, hint=hint)


class MeshUploadRejected(MeshOperationError):
    """Console or proxy rejected payload size (HTTP 413); degrade result and resume polling."""

    def __init__(self, message: str, *, hint: str | None = None) -> None:
        super().__init__(message, code="upload_too_large", http_status=413, hint=hint)


class MeshLeaseSuperseded(MeshOperationError):
    """Console rejected a superseded worker session or lease generation (HTTP 409 stale_lease)."""

    def __init__(self, message: str, *, hint: str | None = None) -> None:
        super().__init__(message, code="stale_lease", http_status=409, hint=hint)


def _fsync_dir_strict(directory: Path) -> None:
    flags = os.O_RDONLY | getattr(os, "O_DIRECTORY", 0)
    fd = os.open(directory, flags)
    try:
        os.fsync(fd)
    finally:
        os.close(fd)


def _sanitize_worker_labels(labels: Sequence[object]) -> tuple[str, ...]:
    """Validate mesh labels and strip ``local`` so remote nodes never suppress ``remote``."""
    return tuple(lbl for lbl in validate_mesh_labels(labels) if lbl.strip().lower() != "local")


def worker_journal_dir(paths: SimboxPaths) -> Path:
    """Return the dedicated directory for worker operation journals (separate from credentials)."""
    return paths.home / "mesh" / "worker-ops"


def worker_journal_path(paths: SimboxPaths, node_id: str) -> Path:
    """Return the persisted ``0o600`` operation journal path for ``node_id``."""
    return worker_journal_dir(paths) / f"{validate_fabric_slug(node_id, 'node_id')}.json"


class _WorkerPostReplaceFsyncError(MeshOperationError):
    """Raised when worker journal replacement succeeded on disk before dir fsync failed."""


@dataclass
class _WorkerOpEntry:
    op_id: str
    job_id: str
    op: str
    request_digest: str
    session_id: str
    lease_generation: int
    state: str
    acked: bool
    seq: int
    exec_ms: float | None = None
    result_ok: bool | None = None
    outcome: str | None = None
    detail: str = ""
    data: dict[str, Any] = field(default_factory=dict)
    error: str | None = None
    error_type: str | None = None
    frame_stored: bool = False
    compacted: bool = False
    delivery_abandoned: bool = False
    artifact_upload_pending: bool = False

    def to_persisted_dict(self) -> dict[str, Any]:
        return {
            "op_id": self.op_id,
            "job_id": self.job_id,
            "op": self.op,
            "request_digest": self.request_digest,
            "session_id": self.session_id,
            "lease_generation": self.lease_generation,
            "state": self.state,
            "acked": self.acked,
            "seq": self.seq,
            "exec_ms": self.exec_ms,
            "result_ok": self.result_ok,
            "outcome": self.outcome,
            "detail": self.detail,
            "data": sanitize_json_data(self.data),
            "error": self.error,
            "error_type": self.error_type,
            "frame_stored": self.frame_stored,
            "compacted": self.compacted,
            "delivery_abandoned": self.delivery_abandoned,
            "artifact_upload_pending": self.artifact_upload_pending,
        }


class WorkerOpJournal:
    """Exclusive, crash-safe local operation journal for one enrolled mesh worker.

    Stored under ``<SIMBOX_HOME>/mesh/worker-ops/<node_id>.json`` (never under
    ``mesh/worker-*.json`` so it cannot collide with saved worker credentials).
    Bound to ``(origin, node_id, enrollment_id)`` so re-pairing never replays another
    enrollment's outcomes.
    """

    def __init__(
        self,
        paths: SimboxPaths,
        *,
        origin: str,
        node_id: str,
        enrollment_id: str | None = None,
    ) -> None:
        self.paths = paths
        self.origin = normalize_console_origin(origin)
        self.node_id = validate_fabric_slug(node_id, "node_id")
        self.enrollment_id = (
            validate_enrollment_id(enrollment_id) if enrollment_id is not None else None
        )
        self.dir_path = worker_journal_dir(paths)
        self.journal_path = worker_journal_path(paths, self.node_id)
        self.frames_dir = self.dir_path / "frames"
        self.lock_path = self.dir_path / f"{self.node_id}.lock"
        self._lock_fd: int | None = None
        self._entries: dict[str, _WorkerOpEntry] = {}
        self._seq = 0
        self.last_lease_generation: int | None = None
        self.pending_session_id: str | None = None

        try:
            self._acquire_lock()
            self._load()
        except BaseException:
            self.close()
            raise

    def __del__(self) -> None:
        with contextli
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #67** (2026-12-17): **error: x86sim command timed out after 60.0s: start iphone18max**
  *Symptoms*: ### What happened?  Ref to the [Quickstart] section at [https://github.com/anshpay/simbox].  Everything is fine before running boot operation on my AMD Ryzen9 5950X with 128G memory and GTX 1050Ti ,Ubuntu 26.04 LTS.  > simbox native boot iphone18max error: x86sim command timed out after 60.0s: start iphone18max hint: Verify host load and that no x86sim daemon is wedged.  ### Reproduction Steps  python -m venv myvenv source ./myvenv/bin/activate pip --version pip 25.1.1 from /vphone/ios/simbox/myvenv/lib/python3.14/site-packages/pip (python 3.14)  git clone https://github.com/anshpay/simbox.git cd simbox pip install -e .  simbox engine install --backend x86sim simbox native status simbox native gpus simbox native presets  simbox native setup-xcode --xip ../../deps/Xcode_27.2.xip simbox native runtime fetch 24B8117 simbox native create iphone18max --preset iphone-18-pro-max --gpu auto simbox native boot iphone18max   # Broken here    ### Host Environment  > lsb_release -a No LSB modules are available. Distributor ID: Ubuntu Description:    Ubuntu 26.04.1 LTS Release:        26.04 Codename:       resolute  > uname -a Linux mx 7.0.0-48-generic #48-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 13:12:37 UTC 2026 x86_64 GNU/Linux  > python --version Python 3.14.4  > pip --version pip 25.1.1 from /usr/lib/python3/dist-packages/pip (python 3.14)  > free -h                total        used        free      shared  buff/cache   available Mem:           121Gi        10Gi       2.7Gi       795Mi 
  **Post-Mortem & Fix Analysis**:
  > After pulling latest code with commit `17e46f074`,  `simbox native boot iphone18max` still not work.  What I do: ```shell > git pull origin main > pip install -e . > simbox native status simbox native (x86sim) — READY   Binary:      /home/mx/.local/share/simbox/engine/x86sim/releases/0.12.9/x86sim.AppImage   Darling:     userns   GPU:         NVIDIA GeForce GTX 1050 Ti · discrete (2 usable)   AOT:         available   Can Boot:    yes  [OK]   Processor                AMD Ryzen 9 5950X 16-Core Processor, 32 threads [OK]   Linux kernel             7.0.0-48-generic [OK]   Memory                   121 GB [OK]   Disk space               76 GB free in /home/mx/.local/share/x86sim [OK]   Graphics (Vulkan)        drivers: asahi, freedreno, gfxstream_vk, intel, intel_hasvk, nouveau, nvidia, radeon, virtio [OK]   Programs                 curl, openssl, setsid, ip, ipsw, 7-Zip [OK]   Resource limits          systemd user manager: devices get a disk IO cap and low CPU priority [OK]   Apple's simula
  > Landed #80 on `main` (building on @MSedgeMC's fix in #68):  1. `x86sim start` now receives the full `--timeout` budget (plus `--wait-slot`, minimum 60s) instead of timing out at a hardcoded 60s. 2. Default per-phase boot timeout (`--timeout`) is now **360s** for startup and **360s** for `wait home`, giving cold first boots and `x86sim`'s 180s stall recovery room to finish. 3. If `wait home` still exits 1 with `no frame`, Simbox now prints next steps to inspect `simbox native devices --json` and the AppImage boot log (`~/.cache/x86sim/launcher-boot-<device-id>.log`) before retrying.  Leaving this issue open until you can retest on `main` (and if `no frame` still occurs, please attach the boot log so we can investigate the underlying frame/GPU stall).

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

### Incident Patch 1: `80d6a02f` (2026-12-18)
**Commit Message**: Keep build diagnostics when the checked-out revision changes

**File**: `src/simbox/deploy/mesh_worker.py` (modified, +14/-3)
```diff
@@ -1839,9 +1839,20 @@ def execute_mesh_job(
                 if params.get("expected_source_rev") is not None:
                     # Pin the full pre-build HEAD even for abbreviated requests.
                     # Generated outputs may themselves be untracked.
-                    _verify_exec_root_git_rev(
-                        resolved_root, expected_rev=actual_rev, allow_dirty=True
-                    )
+                    try:
+                        _verify_exec_root_git_rev(
+                            resolved_root, expected_rev=actual_rev, allow_dirty=True
+                        )
+                    except FabricError as exc:
+                        return MeshJobResult(
+                            ok=False,
+                            op=op,
+                            outcome="failed",
+                            detail=exc.message,
+                            data=step_data,
+                            error=exc.message,
+                            error_type=type(exc).__name__,
+                        )
                 resolved_out = _resolve_contained_path(resolved_root, rel_out_art, must_exist=True)
                 store = (
                     ArtifactStore(paths)
```

**File**: `tests/test_mesh_cas_and_remote_exec.py` (modified, +7/-1)
```diff
@@ -577,7 +577,8 @@ def test_remote_run_step_e2e_source_rev_allowlist_env_scrub_and_artifact_return(
             "> build/Out.app/Info.plist\n"
             'printf "binary-data" > build/Out.app/Out\n'
             "chmod 755 build/Out.app/Out\n"
-            'if [ "$1" = move-head ]; then git commit --allow-empty -qm moved; fi\n'
+            'if [ "$1" = move-head ]; then '
+            "git commit --allow-empty -qm moved; echo MOVED >&2; fi\n"
             'echo "BUILD_OK"\n',
             encoding="utf-8",
         )
@@ -696,6 +697,11 @@ def test_remote_run_step_e2e_source_rev_allowlist_env_scrub_and_artifact_return(
                 assert not moved.ok
                 assert "does not match" in moved.detail
                 assert head_rev in moved.detail
+                assert moved.data["source_rev"] == head_rev
+                assert moved.data["exit_code"] == 0
+                assert "BUILD_OK" in moved.data["stdout"]
+                assert "MOVED" in moved.data["stderr"]
+                assert "artifact_id" not in moved.data
                 assert not moved.artifacts
             finally:
                 stop.set()
```

---

### Incident Patch 2: `eabbec22` (2026-12-18)
**Commit Message**: Synchronize timeout tests with probe entry and late completion

**File**: `tests/test_fabric_models.py` (modified, +40/-14)
```diff
@@ -1431,6 +1431,25 @@ def provenance(self) -> HardwareProvenance:
         assert res_prop[0].status is NodeStatus.READY
         assert prop_calls == 1
 
+        def probe_until_started(
+            registry: DriverRegistry, *started: _threading.Event
+        ) -> list[NodeCapabilityManifest]:
+            from types import SimpleNamespace
+
+            # Expire the probe budget only after every driver enters. A busy
+            # runner may otherwise exhaust it before a worker even starts.
+            # Keep a real upper bound in case a worker never reaches its gate.
+            limit = _time.monotonic() + 5.0
+
+            def clock() -> float:
+                if all(event.is_set() for event in started) or _time.monotonic() >= limit:
+                    return 1.0
+                return 0.0
+
+            with monkeypatch.context() as patch:
+                patch.setattr(proto_mod, "time", SimpleNamespace(monotonic=clock))
+                return registry.probe_all(timeout=0.05)
+
         # 2. Hung driver is not re-entered while previous probe is running, and recovers once done.
         hung_entered = _threading.Event()
         hung_release = _threading.Event()
@@ -1469,8 +1488,8 @@ def probe_capabilities(
         reg_hung.register(hung_drv)
         hung_prop_guard = True
         try:
-            first = reg_hung.probe_all(timeout=0.05)
-            assert hung_entered.wait(timeout=2.0)
+            first = probe_until_started(reg_hung, hung_entered)
+            assert hung_entered.is_set()
             assert first[0].status is NodeStatus.OFFLINE
             assert hung_calls == 1
 
@@ -1494,7 +1513,8 @@ def probe_capabilities(
         finally:
             hung_prop_guard = False
             hung_release.set()
-            assert hung_exited.wait(timeout=5.0)
+            if hung_entered.is_set():
+                assert hung_exited.wait(timeout=5.0)
 
         # Wait briefly for worker finally block to release in-flight tracking, then probe succeeds.
         deadline_wait = _time.monotonic() + 2.0
@@ -1508,26 +1528,29 @@ def probe_capabilities(
         assert hung_calls == 2
 
         # 3. Slot 2 finishing AFTER deadline while slot 1 builds offline manifest is rejected.
+        slot1_entered = _threading.Event()
+        slot2_entered = _threading.Event()
         slot1_release = _threading.Event()
         slot2_allow_finish = _threading.Event()
-        slot2_done = _threading.Event()
+        slot2_worker: _threading.Thread | None = None
 
         class _SlowSlot1(_StubProbeDriver):
             def probe_capabilities(
                 self, *, node_id: str | None = None, labels: tuple[str, ...] = ()
             ) -> NodeCapabilityManifest:
-                slot1_release.wait(timeout=5.0)
+                slot1_entered.set()
+                slot1_release.wait(timeout=15.0)
                 return super().probe_capabilities(node_id=node_id, labels=labels)
 
         class _LateSlot2(_StubProbeDriver):
             def probe_capabilities(
                 self, *, node_id: str | None = None, labels: tuple[str, ...] = ()
             ) -> NodeCapabilityManifest:
-                slot2_allow_finish.wait(timeout=5.0)
-                try:
-                    return super().probe_capabilities(node_id=node_id, labels=labels)
-                finally:
-                    slot2_done.set()
+                nonlocal slot2_worker
+                slot2_worker = _threading.current_thread()
+                slot2_entered.set()
+                slot2_allow_finish.wait(timeout=15.0)
+                return super().probe_capabilities(node_id=node_id, labels=labels)
 
         orig_offline = proto_mod._offline_probe_manifest
 
@@ -1540,17 +1563,20 @@ def _release_slot2_after_deadline(
         ) -> NodeCapabilityManifest:
             if backend is BackendKind.LINUX_X86SIM and not slot2_allow_finish.is_set():
                 slot2_allow_finish.set()
-                assert slot2_done.wait(timeout=5.0)
-                # Give worker thread a moment to record completed_at and signal done.set().
-                _time.sleep(0.02)
+                # Ensure the late result has actually been recorded before
+                # the registry examines it, independent of CPU scheduling.
+                assert slot2_worker is not None
+                slot2_worker.join(timeout=5.0)
+                assert not slot2_worker.is_alive()
             return orig_offline(driver, backend, labels, warning, **kwargs)
 
         monkeypatch.setattr(proto_mod, "_offline_probe_manifest", _release_slot2_after_deadline)
         reg_late = DriverRegistry()
         reg_late.register(_SlowSlot1(BackendKind.LINUX_X86SIM, HardwareProvenance.LINUX_EMULATED))
         reg_late.register(_LateSlot2(BackendKind.MAC_NATIVE, HardwareProvenance.APPLE_HARDWARE))
         try:
-            late_res = reg_late.probe_all(timeout=0.05)
+            late_res = probe_until_started(reg_late, slot1_entered, slot2_entered)
+   
```

---

### Incident Patch 3: `0a621c93` (2026-12-17)
**Commit Message**: Reject pinned remote artifacts when Git HEAD changes during the build

(cherry picked from commit d2686978393809a0e23a2a2087cfa868a5fac9ec)

**File**: `src/simbox/deploy/mesh_worker.py` (modified, +6/-0)
```diff
@@ -1836,6 +1836,12 @@ def execute_mesh_job(
                     error_type="FabricError",
                 )
             if rel_out_art is not None:
+                if params.get("expected_source_rev") is not None:
+                    # Pin the full pre-build HEAD even for abbreviated requests.
+                    # Generated outputs may themselves be untracked.
+                    _verify_exec_root_git_rev(
+                        resolved_root, expected_rev=actual_rev, allow_dirty=True
+                    )
                 resolved_out = _resolve_contained_path(resolved_root, rel_out_art, must_exist=True)
                 store = (
                     ArtifactStore(paths)
```

**File**: `tests/test_mesh_cas_and_remote_exec.py` (modified, +16/-0)
```diff
@@ -577,6 +577,7 @@ def test_remote_run_step_e2e_source_rev_allowlist_env_scrub_and_artifact_return(
             "> build/Out.app/Info.plist\n"
             'printf "binary-data" > build/Out.app/Out\n'
             "chmod 755 build/Out.app/Out\n"
+            'if [ "$1" = move-head ]; then git commit --allow-empty -qm moved; fi\n'
             'echo "BUILD_OK"\n',
             encoding="utf-8",
         )
@@ -681,6 +682,21 @@ def test_remote_run_step_e2e_source_rev_allowlist_env_scrub_and_artifact_return(
                 )
                 assert dirty_res.ok is False
                 assert "dirty" in dirty_res.detail.lower()
+
+                # Dirty files are allowed here, but a different commit is not.
+                moved = remote.run_step(
+                    StepKind.BUILD,
+                    ["./gradlew", "move-head"],
+                    expected_source_rev=head_rev[:12],
+                    allow_dirty=True,
+                    output_artifact="build/Out.app",
+                    env={"CUSTOM_BUILD_FLAG": "release-42"},
+                    download_store=op_store,
+                )
+                assert not moved.ok
+                assert "does not match" in moved.detail
+                assert head_rev in moved.detail
+                assert not moved.artifacts
             finally:
                 stop.set()
                 worker_thread.join(timeout=5.0)
```

#### Recent Merged Pull Requests:
- **PR #191** (2026-12-19): Run the offline expense sync service from an installed wheel (@anshpay)
- **PR #189** (2026-12-19): Build an isolated Android expense fixture for checkpoint handoff (@anshpay)
- **PR #188** (2026-12-19): Produce and fork an offline expense checkpoint from separate private directories (@anshpay)
- **PR #187** (2026-12-19): Reconstruct and verify one offline expenses checkpoint before forking (@anshpay)
- **PR #185** (2026-12-19): Show both synthetic cancellation outcomes in a read-only local browser view (@anshpay)
- **PR #184** (2026-12-19): Keep the GPU shader-cache test independent of the host filesystem (@anshpay)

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

## X. Keep build diagnostics when the checked-out revision changes

**RULE**:
When implementing operations in `src/simbox/deploy/mesh_worker.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anshpay/simbox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `80d6a02f`: Keep build diagnostics when the checked-out revision changes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/simbox/deploy/mesh_worker.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
                    try:
                        _verify_exec_root_git_rev(
                            resolved_root, expected_rev=actual_rev, allow_dirty=True
                        )
                    except FabricError as exc:
                        return MeshJobResult(
                            ok=False,
                            op=op,
                            outcome="failed",
                            detail=exc.message,
                            data=step_data,
                            error=exc.message,
                            error_type=type(exc).__name__,
                        )
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
                    _verify_exec_root_git_rev(
                        resolved_root, expected_rev=actual_rev, allow_dirty=True
                    )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `80d6a02f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
