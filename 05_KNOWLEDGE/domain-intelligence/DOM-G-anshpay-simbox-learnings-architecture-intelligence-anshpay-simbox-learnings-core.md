# Domain G — Architecture Intelligence: Architecture Intelligence: anshpay-simbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "anshpay-simbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T10:05:31.053Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-anshpay-simbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anshpay-simbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T10:05:31.053Z`  
> **Learning ID**: `LEARN-EVO-anshpay-simbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from anshpay-simbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/anshpay-simbox-learnings.md`  
> **Source**: github ([https://github.com/anshpay/simbox](https://github.com/anshpay/simbox))  
> **Source Version**: `f306c98c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T10:05:21.613Z  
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
> **Harvest Timestamp**: 2026-12-30T10:05:21.606Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `anshpay/simbox`
- **Description**: Open-source execution fabric for mobile & Apple development: Linux x86sim/KVM/Android, outbound Mac/device mesh, policy routing, .simtrace/.simstate, and visual sweeps.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 3838 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/simbox/cli/engine.py`
```
"""CLI registration and handler for ``simbox engine``."""

from __future__ import annotations

import argparse
from typing import TYPE_CHECKING, Any

from simbox.cli.common import emit_model, emit_result, resolve_attr
from simbox.cli.table import register_table
from simbox.errors import SimboxError

if TYPE_CHECKING:
    from simbox.config import SimboxConfig
    from simbox.paths import SimboxPaths


_ENGINE_TABLE = """
engine >engine_cmd | $top
engine status +json | Show installed engine status.
  --backend={reims|x86sim|all}=reims | Which engine backend to inspect (default: reims).
engine install +json apple_notice! | Install or update an engine backend.
  --backend={reims|x86sim}=reims | Engine backend to install: reims (macOS VMs) or x86sim
    | (native iOS 27.2).
  --tag | Specific GitHub release tag.
  --from-source! | Shallow-clone steelbrain/reims-vgpu and run scripts/install-ctl.sh --yes.
  --ref | Git branch/tag/SHA to build when using --from-source (default: master).
  --disable-spice! | Patch scripts/install-ctl.sh to disable SPICE server
    | (for Arch/OpenSSL-3 hosts).
  --native! | Build QEMU and reims-ctl with host-native CPU targeting (-march=native /
    | -C target-cpu=native; requires --from-source).
  --no-optimize-tcg! | Disable automatic TCG/QEMU source build optimizations
    | (--disable-qom-cast-debug, liburing, 2 GiB TB cache; requires --from-source).
  --force! | Reinstall even if the target release is already present.
  --prerelease! | Allow pre-release GitHub builds when installing prebuilt engine.
engine check-libs +json | Run ldd on discovered engine binaries to check shared libraries.
"""


def register_engine_parsers(
    subparsers: argparse._SubParsersAction[Any],
    json_parent: argparse.ArgumentParser,
) -> None:
    register_table(subparsers, _ENGINE_TABLE, parents={"json": json_parent})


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
    from simbox.compat import check_upstream_compatibility

    check_upstream_compatibility("reims-vgpu", _observed_release_ref(status))


def _set_flags(args: argparse.Namespace, specs: tuple[tuple[str, str, bool], ...]) -> list[str]:
    return [
        flag
        for flag, attr, is_opt in specs
        if (getattr(args, attr) is not None if is_opt else bool(getattr(args, attr)))
    ]


_SRC_ONLY_SPECS: tuple[tuple[str, str, bool], ...] = (
    ("--ref", "ref", True),
    ("--disable-spice", "disable_spice", False),
    ("--native", "native", False),
    ("--no-optimize-tcg", "no_optimize_tcg", False),
)


def handle_engine_command(
    paths: SimboxPaths,
    args: argparse.Namespace,
    *,
    config: SimboxConfig | None = None,
) -> int:
    from simbox.cli import formatting
    from simbox.compat import check_upstream_compatibility
    from simbox.config import resolve_option

    cmd = args.engine_cmd

    if cmd == "status":
        if args.backend == "x86sim":
            x_status = resolve_attr("get_x86sim_status")(paths)
            check_upstream_compatibility("x86sim", _observed_release_ref(x_status))
            return emit_model(args.json, x_status, formatting.format_x86sim_install_status, ok=None)
        reims_status = resolve_attr("get_engine_status")(paths)
        if args.backend == "all":
            x_status = resolve_attr("get_x86sim_status")(paths)
            _check_reims_status_compat(reims_status)
            check_upstream_compatibility("x86sim", _observed_release_ref(x_status))
            emit_result(
                args.json,
                lambda: {"reims": reims_status.to_dict(), "x86sim": x_status.to_dict()},
                lambda: (
                    f"{formatting.format_engine_status(reims_status)}\n\n"
                    f"{formatting.format_x86sim_install_status(x_status)}"
                ),
            )
            return 0
        _check_reims_status_compat(reims_status)
        return emit_model(args.json, reims_status, formatting.format_engine_status, ok=None)

    if cmd == "install":
        if args.backend == "x86sim":
            bad = _set_flags(args, (("--from-source", "from_source", False), *_SRC_ONLY_SPECS))
            if bad:
                raise SimboxError(
                    f"{', '.join(bad)} cannot be used with --backend x86sim",
                    hint="Use 'simbox engine install --backend x86sim [--tag TAG] [--force]'.",
                )
            tag = resolve_option(
                args.tag,
                env_var="SIMBOX_X86SIM_TAG",
                config_value=config.x86sim_tag if config is not None else None,
                default=None,
            )
            x_status = resolve_attr("install_x86sim")(
                paths, tag=tag, force=args.force, include_prerelease=args.prerelease
            )
            check_upstream_compatibility("x86sim", _observed_release_ref(x_status))
            return emit_model(args.json, x_status, formatting.format_x86sim_install_status, ok=None)

        if args.from_source:
            bad = _set_flags(
                args,
                (
                    ("--tag", "tag", True),
                    ("--force", "force", False),
                    ("--prerelease", "prerelease", False),
                ),
            )
            if bad:
                raise SimboxError(
                    f"Cannot combine {', '.join(bad)} with --from-source",
                    hint=(
                        "Use --ref <BRANCH|TAG|SHA> with --from-source, or omit "
                        "--from-source for prebuilt releases."
                    ),
                )
            src_kw: dict[str, Any] = {"ref": "master" if args.ref is None else args.ref}
            if args.disable_spice:
                src_kw["disable_spice"] = True
            if args.native:
                src_kw["native_cpu"] = True
            if args.no_optimize_tcg:
                src_kw["optimize_tcg"] = False
            status = resolve_attr("install_engine_from_source")(paths, **src_kw)
        else:
            bad = _set_flags(args, _SRC_ONLY_SPECS)
            if bad:
                raise SimboxError(
                    f"{', '.join(bad)} can only be used with --from-source",
                    hint=(
                        "Pass --from-source with --ref / --disable-spice / --native / "
                        "--no-optimize-tcg, or use --tag <TAG> for a prebuilt release."
                    ),
                )
            tag = resolve_option(
                args.tag,
                env_var="SIMBOX_REIMS_TAG",
                config_value=config.reims_tag if config is not None else None,
                default=None,
            )
            status = resolve_attr("install_prebuilt_engine")(
                paths, tag=tag, force=args.force, include_prerelease=args.prerelease
            )
            _check_reims_status_compat(status)
        return emit_model(args.json, status, formatting.format_engine_status, ok=None)

    if cmd == "check-libs":
        results = resolve_attr("check_engine_libs")(paths)
        overall_ok = (
            any(r.binary_name == "reims-ctl" and r.present for r in results)
            and any(r.binary_name.startswith("qemu-system-") and r.present for r in results)
            and all(r.ok for r in results if r.present)
        )
        emit_result(
            args.json,
            lambda: {"ok": overall_ok, "results": [r.to_dict() for r in results]},
            lambda: formatting.format_lib_checks(results),
        )
        return 0 if overall_ok else 1

    raise SimboxError(f"Unhandled engine subcommand: {cmd!r}")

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
from simbox.cli.table import build_table
from simbox.errors import FabricError

if TYPE_CHECKING:
    from simbox.config import SimboxConfig
    from simbox.paths import SimboxPaths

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


_STATE_TABLE = f"""
state +json >state_cmd | $top
state pack +child_json | Pack app-container files, defaults, and permissions into a .simstate
    | fixture.
  dest | Output .simstate archive path.
  --name* | Fixture name slug.
  --bundle-id* | Target app bundle identifier.
  --platform=ios | Target platform (default: ios).
  --files-dir <DIR> | Directory containing Documents/, Library/Preferences/, etc.
  --defaults-json <PATH> | Optional JSON file containing raw UserDefaults key/value pairs.
  --encoded-defaults! | Interpret --defaults-json as already-encoded Simbox plist marker JSON
    | (for lossless data/date markers).
  --permission[] <SERVICE=ACTION> | TCC permission mapping (repeatable, e.g. photos=grant).
  --notes="" | Optional fixture description.
  --no-redact! | Disable automatic secret redaction on defaults/notes.
state inspect +child_json | Verify and display metadata for a .simstate fixture.
  state_file | Path to .simstate archive.
state verify +child_json | Stream-verify SHA-256 integrity and safety limits of a .simstate
    | fixture.
  state_file | Path to .simstate archive.
state extract +child_json | Verify and atomically extract a .simstate fixture to a directory.
  state_file | Path to .simstate archive.
  dest_dir | Destination directory.
  --overwrite! | Replace existing destination.
state fork +child_json | Create a private writable workspace from a verified local .simstate
    | fixture.
  state_file | Path to .simstate archive.
  --name* | New workspace name under SIMBOX_HOME/state-forks.
  --parent-sha256* | Expected lowercase SHA-256 of the archive bytes.
state checkpoint +child_json | Save a writable fork without replacing existing files.
    | {_CHECKPOINT_WARNING}
  name | Workspace name under SIMBOX_HOME/state-forks.
  dest | New .simstate archive path outside state-forks.
  --parent* | Original parent .simstate archive.
  --parent-sha256* | Trusted SHA-256 of the parent archive.
state diff +child_json | Compare two verified .simstate fixtures.
  left_state | Baseline .simstate archive.
  right_state | Candidate .simstate archive.
  --require-identical! | Exit 1 if fixture contents differ. Ignore names, state IDs and
    | timestamps.
state capture +child_json | Capture live app state from a simulator/device into a .simstate
    | fixture.
  device | Target simulator/device name.
  bundle_id | Target app bundle identifier.
  dest | Output .simstate archive path.
  --name | Optional fixture name slug.
  --platform=ios | Target platform (default: ios).
  --permission[] <SERVICE=ACTION> | Additional TCC permission metadata to record (repeatable).
  --notes="" | Optional fixture notes.
  --no-redact! | Disable automatic secret redaction on captured defaults/notes.
  +node
state restore +child_json | Verify and restore a .simstate fixture onto a target
    | simulator/device.
  state_file | Path to .simstate archive.
  device | Target simulator/device name.
  --bundle-id | Optional bundle_id assertion (must match fixture bundle_id).
  --strict-permissions! | Fail closed when the target backend cannot apply fixture TCC
    | permissions.
  +node
"""


def register_state_parsers(
    subparsers: argparse._SubParsersAction[argparse.ArgumentParser],
    json_parent: argparse.ArgumentParser,
) -> None:
    """Register ``simbox state`` subcommands."""
    parsers = build_table(
        subparsers,
        _STATE_TABLE,
        parents={"json": json_parent, "child_json": make_child_json_parent()},
        snippets={"node": _add_node_flags},
        allow_abbrev=False,
    )
    parsers[("state", "checkpoint")].description = _CHECKPOINT_WARNING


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
            from simbox.core.fs import read_bounded_regular_bytes
            from simbox.core.validate import strict_json_loads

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
            bundle_id=args.bundle_id,
            platform=args.platform,
            files_dir=files_dir,
            defaults=defaults,
            defaults_encoded=bool(getattr(args, "encoded_defaults", False)),
            permissions=perms,
            notes=args.notes,
            redact=not bool(args.no_redact),
        )
        if want_json:
            emit_fabric_json(
                {"ok": True, "path": str(dest), "fixture": fixture.to_dict()}, domain="state"
            )
        else:
            print_output(
                f"Packed .simstate {fixture.state_id} ({len(fixture.member_hashes)} file(s), "
                f"redacted={fixture.redacted}) -> {dest}"
            )
        return 0

    if cmd in ("inspect", "verify"):
        src = require_cli_path(args.state_file, "state_file", err_cls=FabricError)
        fixture = resolve_attr("load_simstate")(src)
        if want_json:
            emit_fabric_json(
                {"ok": True, "verified": True, "path": str(src), "fixture": fixture.to_dict()},
                domain="state",
            )
        else:
            print_output(
                f"Verified .simstate {fixture.state_id}: name={fixture.name} "
                f"bundle_id={fixture.bundle_id} platform={fixture.platform} "
                f"files={len(fixture.member_hashes)} defaults={len(fixture.defaults)} "
                f"permissions={len(fixture.permissions)} redacted={fixture.redacted}"
            )
        return 0

    if cmd == "extract":
        src = require_cli_path(args.state_file, "state_file", err_cls=FabricError)
        dest_dir = require_cli_path(args.dest_dir, "dest_dir", err_cls=FabricError)
        fixture = resolve_attr("extract_simstate")(src, dest_dir, overwrite=bool(args.overwrite))
        if want_json:
            emit_fabric_json(
                {
                    "ok": True,
                    "path": str(src),
                    "dest_dir": str(dest_dir),
                    "fixture": fixture.to_dict(),
                },
                domain="state",
            )
        else:
            print_output(
                f"Extracted .simstate {fixture.state_id} ({len(fixture.member_hashes)} file(s)) "
                f"-> {dest_dir}"
            )
        return 0

    if cmd == "fork":
        fork = resolve_attr("fork_simstate")(
            paths,
            require_cli_path(args.state_file, "state_file", err_cls=FabricError),
            name=args.name,
            parent_sha256=args.parent_sha256,
        )
        if want_json:
            emit_fabric_json({"ok": True, **fork.to_dict()}, domain="state")
        else:
            print_output(f"Forked .simstate {fork.parent_state_id} -> {fork.workspace}")
        return 0

    if cmd == "checkpoint":
        print(f"Warning: {_CHECKPOINT_WARNING}", file=sys.stderr, flush=True)
        fixture = resolve_attr("checkpoint_simstate")(
            paths,
            require_cl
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
    with file_path.open("rb") as handle:
        while chunk := handle.read(SHA256_CHUNK_SIZE):
            hasher.update(chunk)
    actual = hasher.hexdigest()
    if not hmac.compare_digest(actual, expected):
        raise ChecksumMismatchError(
            f"SHA-256 mismatch for {file_path.name}: expected {expected}, got {actual}",
            expected=expected,
            actual=actual,
            path=file_path,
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
                if member.isdev():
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
                if not rel_posix.parts:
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

                resolved_parent = _resolve_virtual_path(dest_root, rel_posix.parent, symlinks)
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
                    _resolve_virtual_path(dest_root, link_posix, symlinks)

                safe_members.append(member)

            tf.extractall(path=dest_root, members=safe_members, filter="data")
            _verify_extracted_symlinks(dest_root)
    except tarfile.FilterError as exc:
        raise UnsafeArchiveError(f"Tar safety filter rejected archive: {exc}") from
```

### Core Architecture Module: `src/simbox/core/dirswap.py`
```
"""Swap a freshly built folder into place, and put the previous one back if anything fails."""

from __future__ import annotations

import contextlib
import os
import secrets
import tempfile
from collections.abc import Callable, Iterator
from pathlib import Path

from simbox.core.fs import (
    atomic_update_symlink,
    fsync_dir,
    remove_tree_writable,
    try_atomic_dir_exchange,
)
from simbox.errors import SimboxError


def _identity(path: Path) -> tuple[int, int] | None:
    try:
        info = os.lstat(path)
    except FileNotFoundError:
        return None
    return info.st_dev, info.st_ino


class DirSwap:
    """One pending swap. Folders are told apart by inode, so an interrupt at any point is safe."""

    def __init__(self, stage: Path, error_cls: type[SimboxError]) -> None:
        self.stage = stage
        self._owned = {_identity(stage)}
        self.undo_after_link: Callable[[], None] | None = None
        self._error_cls = error_cls
        self._dest: Path | None = None
        self._link: tuple[Path, Path, Path | None, bool] | None = None

    def activate(self, new: Path, dest: Path) -> None:
        """Move ``new`` (the stage or a folder inside it) to ``dest``, keeping what was there."""
        try:
            self._new, self._new_id = new, _identity(new)
            self._old_id = _identity(dest)
            self._owned |= {self._new_id, self._old_id}
            self._backup = dest.parent / f".simbox-backup-{secrets.token_hex(6)}"
            self._dest = dest
            exchanged = (
                dest.is_dir() and not dest.is_symlink() and try_atomic_dir_exchange(new, dest)
            )
            if not exchanged:
                if self._old_id is not None:
                    os.rename(dest, self._backup)
                os.rename(new, dest)
            fsync_dir(dest.parent)
        except OSError as exc:
            raise self._error_cls(f"Failed to activate {dest}: {exc}") from exc

    def point(self, link: Path, target: Path) -> None:
        """Point the symlink ``link`` at ``target``."""
        try:
            previous = Path(os.readlink(link)) if link.is_symlink() else None
            unrestorable = previous is None and os.path.lexists(link)
        except OSError as exc:
            raise self._error_cls(f"Failed to read current link {link}: {exc}") from exc
        self._link = (link, target, previous, unrestorable)
        atomic_update_symlink(link, target, error_cls=self._error_cls)

    def _previous_folder(self) -> Path | None:
        if self._old_id is None:
            return None
        for path in (self._backup, self._new):
            if _identity(path) == self._old_id:
                return path
        return None

    def undo(self, cause: BaseException) -> None:
        """Restore the link, then the folder; raise saying where things are if that fails."""
        reason = str(cause) or type(cause).__name__
        if self._link is not None:
            link, target, previous_target, unrestorable = self._link
            try:
                current = Path(os.readlink(link)) if link.is_symlink() else None
                if current == previous_target:
                    pass
                elif unrestorable:
                    raise OSError("what was there before was not a symlink")
                elif previous_target is None and current == target:
                    link.unlink()
                elif previous_target is not None and current in {None, target}:
                    atomic_update_symlink(link, previous_target, error_cls=self._error_cls)
                else:
                    self.undo_after_link = None  # another writer moved the link; leave it theirs
            except (OSError, SimboxError) as exc:
                kept = self._previous_folder()
                note = f"; previous version preserved at {kept}" if kept else ""
                raise self._error_cls(
                    f"{reason}; restoring {link} failed ({exc}), so the active link still points "
                    f"to {target}{note}"
                ) from cause

        if self.undo_after_link is not None:
            self.undo_after_link()
        dest = self._dest
        if dest is None or _identity(dest) == self._old_id:
            return
        previous = self._previous_folder()
        try:
            if _identity(dest) == self._new_id:
                if previous is not None and try_atomic_dir_exchange(previous, dest):
                    return
                try:
                    os.rename(dest, self._backup if previous == self._new else self._new)
                except OSError:
                    remove_tree_writable(dest)
            if self._old_id is None:
                return
            if previous is None:
                raise FileNotFoundError("the previous version is no longer there")
            if os.path.lexists(dest):
                raise FileExistsError(f"something else is now at {dest}")
            os.rename(previous, dest)
        except OSError as exc:
            note = f"; it remains preserved at {previous}" if previous else ""
            raise self._error_cls(
                f"{reason}; restoring the previous {dest} failed ({exc}){note}"
            ) from cause

    def cleanup(self) -> None:
        for leftover in (self._backup if self._dest else None, self.stage):
            with contextlib.suppress(OSError):
                if leftover is not None and _identity(leftover) in self._owned - {None}:
                    remove_tree_writable(leftover)


@contextlib.contextmanager
def dir_swap(parent: Path, *, prefix: str, error_cls: type[SimboxError]) -> Iterator[DirSwap]:
    """Yield a staging folder in ``parent``; an exception in the body undoes the whole swap."""
    try:
        swap = DirSwap(Path(tempfile.mkdtemp(prefix=prefix, dir=parent)), error_cls)
    except OSError as exc:
        raise error_cls(f"Failed to create a staging folder in {parent}: {exc}") from exc
    try:
        yield swap
    except BaseException as exc:
        swap.undo(exc)
        swap.cleanup()
        raise
    swap.cleanup()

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

_READ_FLAGS = os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK | os.O_CLOEXEC
_DIR_FLAGS = os.O_DIRECTORY | os.O_CLOEXEC
_ANCHOR_FLAGS = getattr(os, "O_PATH", os.O_RDONLY) | _DIR_FLAGS
_NO_HARDLINK_ERRNOS = frozenset(
    {errno.EPERM, errno.EACCES, errno.EOPNOTSUPP, errno.ENOSYS, errno.EXDEV, errno.EMLINK}
)


def _file_id(st: os.stat_result) -> tuple[int, int]:
    return st.st_dev, st.st_ino


def fsync_dir(directory: Path) -> None:
    """Fsync a directory for rename/unlink crash durability where the filesystem allows it."""
    with contextlib.suppress(OSError):
        fsync_dir_strict(directory)


def fsync_dir_strict(directory: Path, *, follow_symlinks: bool = True) -> None:
    """Strictly fsync a directory fd, propagating open or sync OSErrors."""
    flags = os.O_RDONLY | _DIR_FLAGS
    dir_fd = os.open(directory, flags if follow_symlinks else flags | os.O_NOFOLLOW)
    try:
        os.fsync(dir_fd)
    finally:
        os.close(dir_fd)


class LockFileTypeError(OSError):
    """Something other than a regular file sits at a lock file's path."""


def open_locked(path: str | Path, *, private: bool = False, blocking: bool = True) -> int:
    """Open and exclusively ``flock`` a lock file; release it with ``unlock_and_close``.

    Failures surface as ``OSError``: ``ELOOP`` for a symlink, ``LockFileTypeError`` for any other
    non-regular file, ``BlockingIOError`` when not ``blocking`` and the lock is held elsewhere.
    """
    fd = os.open(path, os.O_CREAT | os.O_RDWR | os.O_NOFOLLOW | os.O_CLOEXEC, 0o600)
    try:
        if not stat.S_ISREG(os.fstat(fd).st_mode):
            raise LockFileTypeError(f"Not a regular file: {path}")
        if private:
            os.fchmod(fd, 0o600)
        fcntl.flock(fd, fcntl.LOCK_EX if blocking else fcntl.LOCK_EX | fcntl.LOCK_NB)
        # A lock on a file that was removed or replaced meanwhile excludes nobody.
        if not os.path.samestat(os.fstat(fd), os.lstat(path)):
            raise OSError(errno.ESTALE, "Lock file was replaced, try again", str(path))
        return fd
    except BaseException:
        with contextlib.suppress(OSError):
            os.close(fd)
        raise


def unlock_and_close(fd: int | None) -> None:
    """Release a held ``flock`` descriptor, leaving its lock file in place."""
    if fd is None or fd < 0:
        return
    try:
        with contextlib.suppress(OSError):
            fcntl.flock(fd, fcntl.LOCK_UN)
    finally:
        with contextlib.suppress(OSError):
            os.close(fd)


def atomic_write_text(
    path: Path,
    content: str,
    *,
    encoding: str = "utf-8",
    mode: int | None = None,
) -> None:
    """Atomically write text via a same-directory temp file and os.replace."""
    atomic_write_bytes(path, content.encode(encoding), mode=mode)


def atomic_write_bytes(path: Path, content: bytes, *, mode: int | None = None) -> None:
    """Atomically write raw bytes via a same-directory temp file and os.replace."""
    target = Path(path)
    target.parent.mkdir(parents=True, exist_ok=True)
    if mode is None:
        with contextlib.suppress(FileNotFoundError):
            mode = stat.S_IMODE(target.stat().st_mode)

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
        if mode is not None:
            os.chmod(tmp_path, mode)
        os.replace(tmp_path, target)
        tmp_path = None
        fsync_dir(target.parent)
    finally:
        if tmp_path is not None:
            with contextlib.suppress(OSError):
                tmp_path.unlink(missing_ok=True)


def json_file_bytes(payload: object, *, indent: int | None = 2) -> bytes:
    serialized = json.dumps(payload, indent=indent, sort_keys=True, allow_nan=False) + "\n"
    return serialized.encode("utf-8")


def atomic_write_json(
    path: Path,
    payload: Any,
    *,
    indent: int | None = 2,
    mode: int | None = None,
) -> None:
    """Atomically serialize payload as strict formatted JSON (allow_nan=False)."""
    atomic_write_bytes(path, json_file_bytes(payload, indent=indent), mode=mode)


def atomic_update_symlink(
    link_path: Path,
    target: Path,
    *,
    error_cls: type[SimboxError] = EngineInstallError,
) -> None:
    """Atomically replace a symlink via temp-symlink + os.replace."""
    tmp_link = link_path.parent / f".simbox-link-{secrets.token_hex(6)}.tmp"
    try:
        link_path.parent.mkdir(parents=True, exist_ok=True)
        os.symlink(target, tmp_link)
        os.replace(tmp_link, link_path)
        fsync_dir(link_path.parent)
    except BaseException as exc:
        with contextlib.suppress(OSError):
            tmp_link.unlink(missing_ok=True)
        if not isinstance(exc, OSError):
            raise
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


def remove_tree_writable(path: Path) -> None:
    """Remove ``path`` even if it holds read-only folders, never following a symlink."""
    if path.is_symlink() or not path.is_dir():
        path.unlink(missing_ok=True)
        return
    # Python reports a symlink here as NotImplementedError or ValueError, not OSError.
    unchangeable = (OSError, NotImplementedError, ValueError)
    with contextlib.suppress(*unchangeable):
        os.chmod(path, 0o700, follow_symlinks=False)
    for _, folders, _, dir_fd in os.fwalk(path):
        for name in folders:
            with contextlib.suppress(*unchangeable):
                os.chmod(name, 0o700, dir_fd=dir_fd, follow_symlinks=False)
    shutil.rmtree(path)


def _rename_with_flag(src: Path, dst: Path, flag: int) -> int | None:
    """Rename through the C library; return its errno (0 when done), or None if it cannot."""
    import ctypes

    args: tuple[Any, ...]
    try:
        if sys.platform == "darwin":
            rename = ctypes.CDLL("libSystem.B.dylib", use_errno=True).renamex_np
            rename.argtypes = [ctypes.c_char_p, ctypes.c_char_p, ctypes.c_uint]
            args = (os.fsencode(src), os.fsencode(dst), flag)
        else:
            rename = ctypes.CDLL(None, use_errno=True).renameat2
            at_path: list[Any] = [ctypes.c_int, ctypes.c_char_p]
            rename.argtypes = [*at_path, *at_path, ctypes.c_uint]
            args = (_AT_FDCWD, os.fsencode(src), _AT_FDCWD, os.fsencode(dst), flag)
    except (OSError, AttributeError):
        return None
    rename.restype = ctypes.c_int
    ctypes.set_errno(0)
    return 0 if rename(*args) == 0 else ctypes.get_errno()


def try_atomic_dir_exchange(path_a: Path, path_b: Path) -> bool:
    """Atomically exchange two paths via Linux glibc renameat2(RENAME_EXCHANGE) if available."""
    return sys.platform != "darwin" and _rename_with_flag(path_a, path_b, _RENAME_EXCHANGE) == 0


def try_rename_noreplace(src: Path, dst: Path) -> bool | None:
    """Atomically rename ``src`` to ``dst`` only when ``dst`` does not exist.

    Uses macOS ``renamex_np(RENAME_EXCL)`` and Linux ``renameat2(RENAME_NOREPLACE)``.
    Returns ``True`` on success, ``False`` if ``dst`` already exists (``EEXIST``/``ENOTEMPTY``),
    or ``None`` if atomic no-replace rename is unavailable on this host/filesystem.
    Re-raises ``OSError`` for any other rename failure.
    """
    if sys.platform not in {"darwin", "linux"}:
        return None
    flag = _DARWIN_RENAME_EXCL if sys.platform == "darwin" else _RENAME_NOREPLACE
    err = _rename_with_flag(src, dst, flag)
    if err == 0:
        return True
    if err in (errno.EEXIST, errno.ENOTEMPTY):
        return False
    if err in (None, errno.ENOSYS, errno.EINVAL, errno.EOPNOTSUPP, errno.ENOTSUP):
        return None
    raise OSError(err, os.strerror(err), str(src), None, str(dst))


def read_bounded_proc_bytes(path: Path, max_bytes: int) -> bytes:
    """Read at most max_bytes from a virtual procfs/sysfs file."""
    with path.open("rb") as fh:
        return fh.read(max_bytes)


def read_bounded_regular_bytes_with_mode(
    path: Path | str, max_bytes: int, *, follow_symlinks: bool = False, dir_fd: int | None = None
) -> tuple[bytes, int]:
    """Read a regular file up to max_bytes, returning (bytes, mode) without FD leaks.

    Refusals surface as ``OSError``: ``EINVAL`` for a non-regular file, ``EFBIG`` above the limit,
    ``ELOOP`` for a symlink. A disk fault that reports ``EINVAL`` or ``EFBIG`` becomes ``EIO``.
    """
    flags = os.O_RDONLY | os.O_NONBLOCK | (0 if follow_symlinks else os.O_NOFOLLOW)
    fd = -1
    data = b""
    try:
        fd = os.open(path, flags, dir_fd=dir_fd)
        st 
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
_DISCRETE_GPU = "PHYSICAL_DEVICE_TYPE_DISCRETE_GPU"
_HARDWARE_VULKAN_DEVICE_TYPES: frozenset[str] = frozenset(
    {
        _DISCRETE_GPU,
        "PHYSICAL_DEVICE_TYPE_INTEGRATED_GPU",
        "PHYSICAL_DEVICE_TYPE_VIRTUAL_GPU",
    }
)
_MAX_CPUINFO_BYTES = 4 * 1024 * 1024  # 4 MiB cap for /proc/cpuinfo

# Linux ext2/btrfs file attributes: _IOR('f', 1, long), and the "do not compress" flag.
_LONG_SIZE = ctypes.sizeof(ctypes.c_long)
FS_IOC_GETFLAGS = 2 << 30 | _LONG_SIZE << 16 | ord("f") << 8 | 1
FS_NOCOMP_FL = 0x00000400

SW_RENDERER_MARKERS: tuple[str, ...] = ("llvmpipe", "lavapipe", "swiftshader")


def _unescape_mount_path(raw: str) -> str:
    return _OCTAL_ESCAPE_RE.sub(lambda m: chr(int(m.group(1), 8)), raw)


def _normalize_posix_parts(path: Path | str) -> tuple[str, ...]:
    raw = str(path)
    if not raw.startswith("/"):
        raw = str(Path.cwd() / raw)
    parts: list[str] = []
    for part in raw.split("/"):
        if part == "..":
            del parts[-1:]
        elif part not in ("", "."):
            parts.append(part)
    return ("/", *parts)


MountTableEntry = tuple[tuple[str, ...], str]


def parse_mounts_table(mounts_content: str) -> tuple[MountTableEntry, ...]:
    """Parse /proc/mounts content once into normalized (mount_parts, fstype) entries."""
    entries: list[MountTableEntry] = []
    for line in mounts_content.splitlines():
        fields = line.split()
        if len(fields) >= 3 and not fields[0].startswith("#"):
            entries.append((_normalize_posix_parts(_unescape_mount_path(fields[1])), fields[2]))
    return tuple(entries)


def lookup_mount_fstype(mounts_table: Sequence[MountTableEntry], target_path: Path) -> str | None:
    """Find the filesystem type for target_path from a pre-parsed mounts table."""
    target_parts = _normalize_posix_parts(target_path)
    best: MountTableEntry = ((), "")
    for entry in mounts_table:
        mount = entry[0]
        # On a tie the later line wins: it is mounted over the earlier one.
        if len(mount) >= len(best[0]) and target_parts[: len(mount)] == mount:
            best = entry
    return best[1] if best[0] else None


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

    try:
        fd = os.open(path, os.O_RDONLY | os.O_NONBLOCK | os.O_NOFOLLOW)
    except (OSError, ValueError):
        return None

    try:
        if not stat.S_ISREG(os.fstat(fd).st_mode):
            return None
        buf = bytearray(_LONG_SIZE)
        fcntl.ioctl(fd, FS_IOC_GETFLAGS, buf, True)
        return bool(struct.unpack_from("@I", buf)[0] & FS_NOCOMP_FL)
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
        key, found, value = line.partition(":")
        if found and key.strip().lower() == "flags":
            return set(value.lower().split())
    return set()


def is_software_vulkan_gpu(gpu: Mapping[str, str]) -> bool:
    """Return True if a parsed vulkaninfo GPU entry is a software/CPU renderer."""
    if gpu.get("device_type") == "PHYSICAL_DEVICE_TYPE_CPU":
        return True
    names = (gpu.get("device_name", "").lower(), gpu.get("driver_name", "").lower())
    return any(marker in name for marker in SW_RENDERER_MARKERS for name in names)


_VULKANINFO_KEYS = {
    "deviceName": "device_name",
    "driverName": "driver_name",
    "driverInfo": "driver_info",
    "apiVersion": "api_version",
    "driverVersion": "driver_version",
    "deviceType": "device_type",
    "vendorID": "vendor_id",
    "deviceID": "device_id",
}


def parse_vulkaninfo_summary(output: str) -> list[dict[str, str]]:
    """Extract GPU device summaries from ``vulkaninfo --summary`` output."""
    gpus: list[dict[str, str]] = []
    in_devices = False
    for raw_line in output.splitlines():
        stripped = raw_line.strip()
        if raw_line[:1].isspace():
            kv_match = _KV_RE.match(raw_line)
            if gpus and kv_match and kv_match[1] in _VULKANINFO_KEYS:
                gpus[-1][_VULKANINFO_KEYS[kv_match[1]]] = kv_match[2]
        elif not in_devices:
            in_devices = stripped == "Devices:"
        elif header := _GPU_HEADER_RE.match(stripped):
            gpus.append({"id": header[1]})
        elif stripped.endswith(":"):
            break  # the next section
    return [gpu for gpu in gpus if "device_name" in gpu or "api_version" in gpu]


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
        warning = "vulkaninfo not found in PATH; unable to verify hardware Vulkan GPU."
        return HostVulkanGpuProbe(False, None, "unknown", warning=warning)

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
        warning = f"vulkaninfo --summary failed to run: {exc}"
        return HostVulkanGpuProbe(False, None, "unknown", warning=warning)

    if proc.returncode != 0:
        stderr_snippet = " | ".join(proc.stderr.strip().splitlines()[:2])
        detail = f" ({stderr_snippet})" if stderr_snippet else ""
        warning = f"vulkaninfo --summary exited with status {proc.returncode}{detail}."
        return HostVulkanGpuProbe(False, None, "unknown", warning=warning)

    gpus = tuple(parse_vulkaninfo_summary(proc.stdout))
    if not gpus:
        warning = "No Vulkan GPUs detected by vulkaninfo --summary."
        return HostVulkanGpuProbe(False, None, "unavailable", warning=warning)

    hardware = [gpu for gpu in gpus if is_hardware_vulkan_gpu(gpu)]
    if hardware:
        # min() keeps the first of equals, so without a discrete GPU the first one wins.
        primary = min(hardware, key=lambda gpu: gpu["device_type"] != _DISCRETE_GPU)
        return HostVulkanGpuProbe(True, primary["device_name"].strip(), "hardware", gpus)

    software = [gpu for gpu in gpus if is_software_vulkan_gpu(gpu)]
    if software:
        name = software[0].get("device_name", "").strip() or None
        warning = (
            f"Only software Vulkan renderer detected ({name or 'unknown'}); "
            "hardware Vulkan GPU unavailable."
        )
        return HostVulkanGpuProbe(False, name, "software", gpus, warning)

    warning = (
        "vulkaninfo --summary returned incomplete GPU metadata; "
        "unable to verify hardware Vulkan GPU."
    )
    return HostVulkanGpuProbe(False, None, "unknown", gpus, warning)

```

### Core Architecture Module: `src/simbox/core/lazy.py`
```
"""Load a package's public names on first use, so each command imports only what it needs."""

from __future__ import annotations

import sys
from collections.abc import Callable
from importlib import import_module


def lazy_api(package: str) -> tuple[Callable[[str], object], Callable[[], list[str]]]:
    """Return ``__getattr__`` and ``__dir__`` that read ``<package>.api`` when first needed."""

    def api() -> dict[str, object]:
        try:
            return vars(import_module(f"{package}.api"))
        except AttributeError as exc:  # else Python reports a missing name, or skips ``__all__``
            raise ImportError(f"{package} could not be loaded: {exc}") from exc

    def names() -> list[str]:
        return sorted(name for name in api() if name[0] != "_" and name != "annotations")

    def load(name: str) -> object:
        if name == "__all__":
            return names()
        if not name.startswith("_"):
            # Loading api.py also loads the submodules, which land on the package itself.
            for place in (api(), vars(sys.modules[package])):
                if name in place:
                    return place[name]
        raise AttributeError(f"module {package!r} has no attribute {name!r}")

    def listing() -> list[str]:
        found = names()  # first: this loads the package
        return sorted({*found, *(n for n in vars(sys.modules[package]) if n[0] != "_")})

    return load, listing

```

### Core Architecture Module: `src/simbox/core/net.py`
```
"""Hardened HTTPS networking, redirect validation, bounded streaming, and GitHub Releases API."""

from __future__ import annotations

import contextlib
import functools
import hashlib
import json
import os
import re
import stat
import time
import urllib.parse
from collections.abc import Callable
from pathlib import Path
from typing import IO, TYPE_CHECKING, Any

from simbox import __version__
from simbox.core.fs import read_bounded_regular_bytes
from simbox.errors import EngineInstallError

if TYPE_CHECKING:
    import socket
    import urllib.request

    from _typeshed import SupportsWrite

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
CONNECT_TIMEOUT_PER_ADDRESS = 5.0
DOWNLOAD_CHUNK_SIZE = 1024 * 1024  # 1 MiB
_ASCII_UINT_RE = re.compile(r"[0-9]+")
_STRONG_ETAG_RE = re.compile(r'"[ -~]*"')
_CONTENT_RANGE_RE = re.compile(r"^bytes\s+([0-9]+)-([0-9]+)/([0-9]+)$")
_MAX_CONTENT_LENGTH_RAW_CHARS = 256
_MAX_CONTENT_LENGTH_DIGITS = 64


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


@functools.cache
def get_redirect_handler_class() -> type[Any]:
    """Lazily define AllowlistedRedirectHandler to avoid eager urllib.request imports."""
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

    return _AllowlistedRedirectHandler


def _connect(address: tuple[str, int], timeout: Any, source: Any = None) -> socket.socket:
    """Connect to the first address that answers, so one dead server cannot use up the timeout."""
    import socket

    # urllib passes a marker object when the caller gave no timeout.
    given = timeout is None or isinstance(timeout, (int, float))
    limit = timeout if given else socket.getdefaulttimeout()
    short = (
        CONNECT_TIMEOUT_PER_ADDRESS if limit is None else min(limit, CONNECT_TIMEOUT_PER_ADDRESS)
    )
    host, port = address
    found = socket.getaddrinfo(host, port, type=socket.SOCK_STREAM)
    # getaddrinfo leaves the network interface out of a link-local IPv6 address's text.
    scopes = [f"%{info[4][3]}" if len(info[4]) == 4 and info[4][3] else "" for info in found]
    *others, last = [
        (f"{info[4][0]}{scope}", port) for info, scope in zip(found, scopes, strict=True)
    ]
    for candidate in others:
        with contextlib.suppress(OSError):
            sock = socket.create_connection(candidate, short, source)
            sock.settimeout(limit)
            return sock
    return socket.create_connection(last, limit, source)


def _https_handler() -> urllib.request.HTTPSHandler:
    import http.client
    import urllib.request

    class Connection(http.client.HTTPSConnection):
        def __init__(self, *args: Any, **kwargs: Any) -> None:
            super().__init__(*args, **kwargs)
            self._create_connection = _connect

    class Handler(urllib.request.HTTPSHandler):
        def do_open(self, http_class: Any, req: urllib.request.Request, **kwargs: Any) -> Any:
            return super().do_open(Connection, req, **kwargs)

    return Handler()


def build_url_opener(allowed_hosts: frozenset[str]) -> urllib.request.OpenerDirector:
    """Build a urllib OpenerDirector protected by strict HTTPS redirect validation."""
    import urllib.request

    handler_cls = get_redirect_handler_class()
    return urllib.request.build_opener(
        handler_cls(allowed_hosts, max_redirects=MAX_REDIRECTS), _https_handler()
    )


def _get_header_values(resp: Any, name: str) -> list[str]:
    """Return every value sent for a header, from an HTTPMessage or a plain mapping."""
    headers = getattr(resp, "headers", None)
    if headers is None:
        return []
    wanted = name.lower()
    return [str(v) for k, v in headers.items() if k.lower() == wanted and v is not None]


def _is_oversized_number(token: str) -> bool:
    return len(token.lstrip("0")) > _MAX_CONTENT_LENGTH_DIGITS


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
    te_tokens = [
        token
        for value in _get_header_values(resp, "Transfer-Encoding")
        for part in value.split(",")
        if (token := part.strip(" \t").lower())
    ]
    if te_tokens:
        if te_tokens != ["chunked"] or getattr(resp, "chunked", False) is not True:
            raise EngineInstallError(
                f"Unsupported Transfer-Encoding framing received from {url}: {', '.join(te_tokens)}"
            )
        return None

    declared: set[int] = set()
    for value in _get_header_values(resp, "Content-Length"):
        for part in value.split(","):
            token = part.strip(" \t")
            if _ASCII_UINT_RE.fullmatch(token) is None:
                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
            # int() refuses more than 4300 digits with a bare ValueError.
            if _is_oversized_number(token):
                raise EngineInstallError(
                    f"Response from {url} declared an oversized Content-Length header"
                )
            if len(token) > _MAX_CONTENT_LENGTH_RAW_CHARS:
                raise EngineInstallError(f"Invalid Content-Length header received from {url}")
            declared.add(int(token))

    if len(declared) > 1:
        raise EngineInstallError(f"Conflicting Content-Length headers received from {url}")
    return declared.pop() if declared else None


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
    return getattr(getattr(getattr(resp, "fp", None), "raw", None), "_sock", None)


def _parse_content_range(
    resp: Any,
    *,
    expected_start: int,
    max_bytes: int,
    url: str,
) -> tuple[int, int, int]:
    """Validate RFC 9110 Content-Range for a 206 suffix resume response."""
    raw_values = _get_header_values(resp, "Content-Range")
    if len(raw_values) != 1:
        raise EngineInstallError(f"Missing or invalid Content-Range header received from {url}")
    match = _CONTENT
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
from collections.abc import Callable, Mapping, Sequence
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


def _text(data: bytes | bytearray | str | None) -> str:
    if isinstance(data, (bytes, bytearray)):
        return data.decode("utf-8", errors="replace")
    return data or ""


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
    try:
        proc = subprocess.run(
            argv,
            cwd=cwd,
            env=c_locale_env(env) if c_locale else env,
            capture_output=True,
            text=True,
            encoding="utf-8",
            errors="replace",
            timeout=timeout,
            check=False,
        )
    except subprocess.TimeoutExpired as exc:
        raise SubprocessError(
            f"Command timed out after {timeout}s: {' '.join(argv)}",
            cmd=argv,
            stdout=_text(exc.stdout),
            stderr=_text(exc.stderr),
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
    try:
        fd = stream.fileno()
        with contextlib.suppress(OSError):
            os.set_blocking(fd, False)
        with selectors.DefaultSelector() as selector:
            selector.register(fd, selectors.EVENT_READ)
            while not stop_event.is_set():
                remaining = deadline - time.monotonic()
                if remaining <= 0:
                    if timed_out_flag is not None:
                        timed_out_flag.set()
                    return
                if not selector.select(timeout=min(0.05, remaining)):
                    continue
                with contextlib.suppress(BlockingIOError):
                    chunk = os.read(fd, 65536)
                    if not chunk:
                        return
                    room = len(chunk) if max_bytes is None else max(0, max_bytes - len(sink))
                    sink.extend(chunk[:room])
    except (OSError, ValueError):
        if error_flag is not None and not stop_event.is_set():
            error_flag.set()
    finally:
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


def _signal_group(proc: subprocess.Popen[bytes], sig: signal.Signals) -> None:
    """Signal the whole process group, and its leader directly in case the group call fails."""
    with contextlib.suppress(OSError):
        os.killpg(proc.pid, sig)
    with contextlib.suppress(OSError):
        proc.send_signal(sig)


def _terminate_group(proc: subprocess.Popen[bytes], grace: float) -> None:
    """Ask the process group to stop, then SIGKILL all of it and reap ``proc``."""
    try:
        _signal_group(proc, signal.SIGTERM)
        with contextlib.suppress(subprocess.TimeoutExpired):
            proc.wait(timeout=grace)
    finally:
        # Even when the leader exited cleanly, a descendant may still hold the pipes open.
        # In ``finally``: a second Ctrl-C during the grace period must not skip this.
        _signal_group(proc, signal.SIGKILL)
        with contextlib.suppress(subprocess.TimeoutExpired, OSError):
            proc.wait(timeout=grace)


class _Capture:
    """The first or last ``limit`` bytes of one output stream."""

    def __init__(self, limit: int, *, keep_tail: bool) -> None:
        self.limit = limit
        self.keep_tail = keep_tail
        self.data = bytearray()
        self.truncated = False

    def add(self, chunk: bytes) -> None:
        self.data += chunk
        if len(self.data) > self.limit:
            self.truncated = True
            if self.keep_tail:
                del self.data[: -self.limit]
            else:
                del self.data[self.limit :]

    def text(self) -> str:
        return _text(self.data)


def _run_group(
    argv: list[str],
    *,
    cwd: str | None,
    env: Mapping[str, str] | None,
    timeout: float,
    captures: tuple[_Capture, _Capture],
    grace: float,
    stage: list[str],
    on_stderr_chunk: Callable[[bytes], None] | None = None,
) -> int:
    """Run ``argv`` in its own process group on one thread; never leave any of it running.

    ``stage`` reads ``pre_launch``, then ``spawning`` while inside ``Popen``, then ``launched``.
    """
    deadline = time.monotonic() + timeout
    with selectors.DefaultSelector() as selector:
        stage[:] = ["spawning"]
        proc = subprocess.Popen(
            argv,
            stdin=subprocess.DEVNULL,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            env=env,
            cwd=cwd,
            start_new_session=True,
        )
        try:
            stage[:] = ["launched"]
            for pipe, capture in zip((proc.stdout, proc.stderr), captures, strict=True):
                if pipe is None:
                    raise OSError("Missing subprocess pipe")
                os.set_blocking(pipe.fileno(), False)
                selector.register(pipe, selectors.EVENT_READ, capture)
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
                        selector.unregister(key.fileobj)
                        continue
                    key.data.add(chunk)
                    if on_stderr_chunk is not None and key.data is captures[1]:
                        on_stderr_chunk(chunk)
            try:
                return proc.wait(timeout=max(0.0, deadline - time.monotonic()))
            except subprocess.TimeoutExpired:
                raise subprocess.TimeoutExpired(argv, timeout) from None
        except BaseException:
            _terminate_group(proc, grace)
            raise
        finally:
            for pipe in (proc.stdout, proc.stderr):
                if pipe is not None:
                    with contextlib.suppress(OSError, ValueError):
                        pipe.close()


def run_bounded(
    argv: list[str],
    *,
    env: Mapping[str, str],
    cwd: str | None,
    timeout: float,
    max_bytes: int,
    stage_out: list[str] | None = None,
    on_stderr_chunk: Callable[[bytes], None] | None = None,
) -> subprocess.CompletedProcess[str]:
    """Drain both pipes on one thread, retaining a bounded tail of each stream.

    When ``stage_out`` is provided, records:
    - ``["pre_launch"]`` before validation and selector creation (``Popen`` was never entered),
    - ``["spawning"]`` immediately before calling ``subprocess.Popen`` (errors inside ``Popen``
      may be confirmed pre-exec/pipe-setup failures or post-fork parent-side errors), and
    - ``["launched"]`` immediately after ``subprocess.Popen`` returns (child has launched).
    """
    stage = [] if stage_out is None else stage_out
    stage[:] = ["pre_launch"]
    if max_bytes <= 0:
        raise ValueError("max_bytes must be positive")
    out, err = _Capture(max_bytes, keep_tail=True), _Capture(max_bytes, keep_tail=True)
    code = _run_group(
        argv,
        cwd=cwd,
        env=env,
        timeout=timeout,
        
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

### Incident Patch 1: `38ac432d` (2026-12-26)
**Commit Message**: perf(android): reduce peak memory when restoring large app files (#377)

Read each file into its tar record and hash that same slice. Bound the read by the remaining encoded stream budget including the final two blocks.

Co-authored-by: GPT-6.3 Astra <[REDACTED_EMAIL]>

**File**: `crates/simbox-world/src/drivers/android.rs` (modified, +42/-60)
```diff
@@ -2676,10 +2676,6 @@ impl AndroidDriver {
         self.probe_run_as(adb, dev, pkg, deadline)?;
 
         let (tar_bytes, expected_digests) = build_android_restore_tar(unpacked_dir)?;
-        if tar_bytes.len() > TAR_STREAM_LIMIT {
-            return Err(Code::ContainerViolation
-                .err("Android restore tar stream exceeded the encoded archive limit"));
-        }
 
         let suffix = format!("{:016x}", rand::random::<u64>());
         let stage_name = format!(".simbox-stage-{suffix}");
@@ -4897,20 +4893,34 @@ fn tar_split_ustar_path(path: &str) -> Option<(&str, &str)> {
     None
 }
 
-fn tar_append_header(
-    out: &mut Vec<u8>,
+fn tar_append_record<'a>(
+    out: &'a mut Vec<u8>,
     name: &str,
     prefix: &str,
     mode: u64,
-    size: u64,
     typeflag: u8,
-) -> DriverResult<()> {
-    let mut hdr = [0u8; 512];
+    data: impl Read,
+) -> DriverResult<&'a [u8]> {
+    // Fill the header from the bytes actually read. Reserve two final tar blocks.
+    let header = out.len();
+    let start = header + 512;
+    out.resize(start, 0);
+    let limit = TAR_STREAM_LIMIT - 1024;
+    let size = data
+        .take(limit.saturating_sub(start) as u64 + 1)
+        .read_to_end(out)?;
+    let end = out.len();
+    if end > limit {
+        return Err(violation(
+            "Android restore tar stream exceeded the encoded archive limit",
+        ));
+    }
+    let hdr = &mut out[header..start];
     hdr[..name.len()].copy_from_slice(name.as_bytes());
     tar_write_octal(&mut hdr[100..108], mode)?;
     tar_write_octal(&mut hdr[108..116], 0)?;
     tar_write_octal(&mut hdr[116..124], 0)?;
-    tar_write_octal(&mut hdr[124..136], size)?;
+    tar_write_octal(&mut hdr[124..136], size as u64)?;
     tar_write_octal(&mut hdr[136..148], 0)?;
     hdr[148..156].fill(b' ');
     hdr[156] = typeflag;
@@ -4922,63 +4932,38 @@ fn tar_append_header(
     let checksum: u64 = hdr.iter().map(|&b| u64::from(b)).sum();
     let chk = format!("{checksum:06o}\0 ");
     hdr[148..156].copy_from_slice(chk.as_bytes());
-    out.extend_from_slice(&hdr);
-    Ok(())
+    out.resize(end.next_multiple_of(512), 0);
+    Ok(&out[start..end])
 }
 
-fn tar_append_pax_path(out: &mut Vec<u8>, full_path: &str) -> DriverResult<()> {
+fn tar_pax_path(full_path: &str) -> String {
     let body = format!("path={full_path}\n");
     let mut len = body.len() + 2;
     loop {
         let candidate = format!("{len} {body}");
         if candidate.len() == len {
-            tar_append_header(
-                out,
-                "PaxHeaders/entry",
-                "",
-                0o644,
-                candidate.len() as u64,
-                b'x',
-            )?;
-            out.extend_from_slice(candidate.as_bytes());
-            let rem = candidate.len() % 512;
-            if rem != 0 {
-                out.resize(out.len() + (512 - rem), 0);
-            }
-            return Ok(());
+            return candidate;
         }
         len = candidate.len();
     }
 }
 
-fn tar_append_entry(
-    out: &mut Vec<u8>,
+fn tar_append_entry<'a>(
+    out: &'a mut Vec<u8>,
     full_path: &str,
-    mode: u64,
-    typeflag: u8,
-    data: &[u8],
-) -> DriverResult<()> {
-    if let Some((prefix, name)) = tar_split_ustar_path(full_path) {
-        tar_append_header(out, name, prefix, mode, data.len() as u64, typeflag)?;
+    file: Option<File>,
+) -> DriverResult<&'a [u8]> {
+    let (prefix, name) = if let Some(parts) = tar_split_ustar_path(full_path) {
+        parts
     } else {
-        tar_append_pax_path(out, full_path)?;
-        tar_append_header(
-            out,
-            "PaxLongPath/entry",
-            "",
-            mode,
-            data.len() as u64,
-            typeflag,
-        )?;
-    }
-    if !data.is_empty() {
-        out.extend_from_slice(data);
-        let rem = data.len() % 512;
-        if rem != 0 {
-            out.resize(out.len() + (512 - rem), 0);
-        }
+        let pax = tar_pax_path(full_path);
+        tar_append_record(out, "PaxHeaders/entry", "", 0o644, b'x', pax.as_bytes())?;
+        ("", "PaxLongPath/entry")
+    };
+    match file {
+        Some(file) => tar_append_record(out, name, prefix, 0o600, b'0', file),
+        None => tar_append_record(out, name, prefix, 0o700, b'5', io::empty()),
     }
-    Ok(())
 }
 
 fn build_android_restore_tar(
@@ -4990,7 +4975,7 @@ fn build_android_restore_tar(
 
     for enrolled in ENROLLED_ROOTS {
         // Always include every enrolled root directory (empty 0700 if absent in snapshot).
-        tar_append_entry(&mut tar, &format!("{enrolled}/"), 0o700, b'5', &[])?;
+        tar_append_entry(&mut tar, &format!("{enrolled}/"), None)?;
         let Ok(sub_fd) = cow::subdir(&root_fd, OsStr::new(enrolled)) else {
             continue;
         };
@@ -5005,16 +4990,13 @@ fn build_android_restore_tar(
                 let child_rel = format!("{rel}/{leaf}");
                 match cow::kind(&dir, &child)? {
           
```

---

### Incident Patch 2: `e856910c` (2026-12-27)
**Commit Message**: perf(android): attach boot evidence without rebuilding the action result (#384)

Co-authored-by: Codex <[REDACTED_EMAIL]>

**File**: `src/simbox/fabric/drivers/android.py` (modified, +46/-93)
```diff
@@ -21,7 +21,7 @@
 import time
 import uuid
 from collections.abc import Callable, Collection, Iterator, Mapping, Sequence
-from dataclasses import dataclass, replace
+from dataclasses import dataclass
 from pathlib import Path
 from typing import Any
 
@@ -55,6 +55,7 @@
     NodeCapabilityManifest,
     NodeStatus,
     StepKind,
+    clone_json_value,
     validate_android_serials,
     validate_fabric_slug,
 )
@@ -2042,6 +2043,16 @@ def result(
             data=data,
         )
 
+    def boot_refusal(self, prior: str, **fields: Any) -> dict[str, Any]:
+        return {
+            "device_id": self.device,
+            **fields,
+            "prior_state": prior,
+            "lifecycle_transition": "noop",
+            "partial_boot": False,
+            "did_transition": False,
+        }
+
     def error(self, exc: Exception, **data: Any) -> DriverActionResult:
         return self.result(
             sanitize_detail(str(exc)),
@@ -3813,29 +3824,15 @@ def record(state: str, **identity: str) -> None:
                 f"Ambiguous pre-existing Android emulator serials for AVD "
                 f"{clean_name!r}: {serials}",
                 ok=False,
-                device_id=clean_name,
-                serials=[m.serial for m in matches],
-                prior_state="running",
-                lifecycle_transition="noop",
-                partial_boot=False,
-                did_transition=False,
+                **action.boot_refusal("running", serials=[m.serial for m in matches]),
             )
 
         pre_entry = matches[0]
         serial = pre_entry.serial
         if pre_entry.adb_state != "device":
             state, detail, _ = pre_entry.refusal(clean_name)
             record(state, serial=serial)
-            return action.result(
-                detail,
-                ok=False,
-                device_id=clean_name,
-                serial=serial,
-                prior_state=state,
-                lifecycle_transition="noop",
-                partial_boot=False,
-                did_transition=False,
-            )
+            return action.result(detail, ok=False, **action.boot_refusal(state, serial=serial))
 
         expected_tid = pre_entry.properties.get("transport_id")
         record("running", serial=serial)
@@ -3845,16 +3842,9 @@ def _serial_rebound_result(
             *,
             actual_transport_id: str | None = None,
         ) -> DriverActionResult:
-            rebound_data: dict[str, Any] = {
-                "device_id": clean_name,
-                "serial": serial,
-                "actual_avd": actual_avd,
-                "serial_rebound": True,
-                "prior_state": "running",
-                "lifecycle_transition": "noop",
-                "partial_boot": False,
-                "did_transition": False,
-            }
+            rebound_data = action.boot_refusal(
+                "running", serial=serial, actual_avd=actual_avd, serial_rebound=True
+            )
             if expected_tid is not None:
                 rebound_data["expected_transport_id"] = expected_tid
             if actual_transport_id is not None:
@@ -3871,11 +3861,7 @@ def _serial_rebound_result(
                     f"Pre-existing serial {serial} attachment changed for AVD "
                     f"{clean_name!r} (transport_id {expected_tid!r} -> {actual_transport_id!r})"
                 )
-            return action.result(
-                detail_msg,
-                ok=False,
-                **rebound_data,
-            )
+            return action.result(detail_msg, ok=False, **rebound_data)
 
         booted = False
         for _ in self._poll_until(wait_deadline):
@@ -3987,10 +3973,10 @@ def _boot_device_impl(
 
         def _finalize_boot_result(result: DriverActionResult) -> DriverActionResult:
             snapshot = self._finish_boot_transition(boot_op_id)
-            data = dict(result.data)
-            data["boot_op_id"] = boot_op_id
-            data["boot_transition"] = snapshot
-            return replace(result, data=data)
+            # The action owns a freshly validated result. Clone just the new evidence.
+            evidence = {"boot_op_id": boot_op_id, "boot_transition": snapshot}
+            result.data.update(clone_json_value(evidence, "DriverActionResult.data"))
+            return result
 
         action = _Action(self, "boot-device", clean_name)
         if dry_run:
@@ -4017,6 +4003,18 @@ def _finalize_boot_result(result: DriverActionResult) -> DriverActionResult:
         matched_serial: str | None = None
         log_path: Path | None = None
 
+        def refused(detail: str, **evidence: Any) -> DriverActionResult:
+            self._update_boot_transition(
+                boot_op_id,
+                prior_state=prior_state,
+                did_transition=False,
+                attempted=False,
+                partial_boot=False,
+            )
+            return _finalize_boot_result(
+                action.result(d
```

---

### Incident Patch 3: `0dd78e8c` (2026-12-26)
**Commit Message**: refactor(fabric): keep worker and local build environments consistent (#382)

Share inherited variable filtering while keeping SIMBOX_HOME local. Check both boundaries inside the actual build commands.

Co-authored-by: Codex <[REDACTED_EMAIL]>

**File**: `src/simbox/deploy/mesh_worker.py` (modified, +2/-36)
```diff
@@ -66,6 +66,7 @@
     MeshJobRequest,
     MeshJobResult,
     MeshOperationError,
+    build_step_env,
     check_mandatory_step_provenance,
     decode_and_validate_mesh_png,
     normalize_console_origin,
@@ -86,7 +87,6 @@
     validate_request_digest,
     validate_session_id,
     validate_step_command,
-    validate_step_env,
     validate_worker_token,
     verify_git_source_rev,
 )
@@ -140,25 +140,6 @@
 _ALLOWED_REMOTE_TOOLS: frozenset[str] = frozenset(
     {"swift", "xcodebuild", "xcrun", "xtool", "simbox", "gradle"}
 )
-_SAFE_PASSTHROUGH_ENV_EXACT: frozenset[str] = frozenset(
-    {
-        "PATH",
-        "HOME",
-        "USER",
-        "LOGNAME",
-        "LANG",
-        "TMPDIR",
-        "TEMP",
-        "TMP",
-        "TERM",
-        "DEVELOPER_DIR",
-        "ANDROID_HOME",
-        "ANDROID_SDK_ROOT",
-        "JAVA_HOME",
-    }
-)
-_SAFE_PASSTHROUGH_ENV_PREFIXES: tuple[str, ...] = ("XDG_", "SWIFT_")
-_SENSITIVE_ENV_SUBSTRINGS: tuple[str, ...] = ("TOKEN", "SECRET", "PASSWORD", "PASSWD", "API_KEY")
 
 
 def compute_worker_mesh_features(
@@ -1008,21 +989,6 @@ def _resolve_allowlisted_tool(command: Sequence[str], *, exec_root: Path) -> lis
     return [located, *clean_cmd[1:]]
 
 
-def _build_scrubbed_step_env(overrides: Mapping[str, str]) -> dict[str, str]:
-    clean_overrides = validate_step_env(overrides)
-    env: dict[str, str] = {}
-    for k, v in os.environ.items():
-        if any(s in k.upper() for s in _SENSITIVE_ENV_SUBSTRINGS):
-            continue
-        if k in _SAFE_PASSTHROUGH_ENV_EXACT or any(
-            k.startswith(p) for p in _SAFE_PASSTHROUGH_ENV_PREFIXES
-        ):
-            env[k] = v
-    env["LC_ALL"] = "C"
-    env.update(clean_overrides)
-    return env
-
-
 def _run_bounded_subprocess_group(
     argv: list[str],
     *,
@@ -1505,7 +1471,7 @@ def _run_build_step(
         root, expected_rev=expected_rev, allow_dirty=bool(params.get("allow_dirty", False))
     )
     argv = _resolve_allowlisted_tool(params["command"], exec_root=root)
-    env = _build_scrubbed_step_env(params.get("env", {}))
+    env = build_step_env(params.get("env", {}), local=False)
     rc, stdout, stderr, out_truncated, err_truncated = _run_bounded_subprocess_group(
         argv,
         cwd=cwd,
```

**File**: `src/simbox/fabric/mesh_protocol.py` (modified, +37/-0)
```diff
@@ -110,6 +110,24 @@
 _ENV_NAME_RE = re.compile(r"^[A-Z_][A-Z0-9_]{0,63}\Z", re.ASCII)
 _ORIGIN_RE = re.compile(r"^https?://[A-Za-z0-9.\[\]:-]+/?\Z", re.ASCII)
 _LOOPBACK_HOSTS: frozenset[str] = frozenset({"127.0.0.1", "::1"})
+_INHERITED_STEP_ENV: frozenset[str] = frozenset(
+    {
+        "PATH",
+        "HOME",
+        "USER",
+        "LOGNAME",
+        "LANG",
+        "TMPDIR",
+        "TEMP",
+        "TMP",
+        "TERM",
+        "DEVELOPER_DIR",
+        "ANDROID_HOME",
+        "ANDROID_SDK_ROOT",
+        "JAVA_HOME",
+    }
+)
+_SENSITIVE_ENV_SUBSTRINGS: tuple[str, ...] = ("TOKEN", "SECRET", "PASSWORD", "PASSWD", "API_KEY")
 _BLOCKED_STEP_ENV_EXACT: frozenset[str] = frozenset(
     {
         "PATH",
@@ -624,6 +642,24 @@ def validate_step_env(raw_env: object) -> dict[str, str]:
     return out
 
 
+def build_step_env(overrides: Mapping[str, str], *, local: bool) -> dict[str, str]:
+    clean = validate_step_env(overrides)
+    env: dict[str, str] = {}
+    for name, value in os.environ.items():
+        if not (
+            name in _INHERITED_STEP_ENV
+            or name.startswith(("XDG_", "SWIFT_"))
+            or (local and name == "SIMBOX_HOME")
+        ):
+            continue
+        upper = name.upper()
+        if not any(part in upper for part in _SENSITIVE_ENV_SUBSTRINGS):
+            env[name] = value
+    env["LC_ALL"] = "C"
+    env.update(clean)
+    return env
+
+
 def validate_mesh_timeout(
     timeout: object,
     *,
@@ -1460,6 +1496,7 @@ def from_dict(cls, raw: Mapping[str, Any]) -> MeshNodeRecord:
     "MeshNodeRecord",
     "MeshOperationError",
     "WorkerCompletionPayload",
+    "build_step_env",
     "check_mandatory_step_provenance",
     "compute_request_digest",
     "decode_and_validate_mesh_png",
```

**File**: `src/simbox/fabric/runner.py` (modified, +2/-35)
```diff
@@ -25,6 +25,7 @@
     DEFAULT_MESH_JOB_TIMEOUT_SECONDS,
     MAX_STEP_LOG_BYTES,
     MeshOperationError,
+    build_step_env,
     check_mandatory_step_provenance,
     generate_op_id,
     validate_enrollment_id,
@@ -68,26 +69,6 @@
 _ALLOWED_STEP_TOOLS: frozenset[str] = frozenset(
     {"swift", "xcodebuild", "xcrun", "xtool", "simbox", "gradle"}
 )
-_SAFE_LOCAL_ENV_EXACT: frozenset[str] = frozenset(
-    {
-        "PATH",
-        "HOME",
-        "USER",
-        "LOGNAME",
-        "LANG",
-        "TMPDIR",
-        "TEMP",
-        "TMP",
-        "TERM",
-        "DEVELOPER_DIR",
-        "SIMBOX_HOME",
-        "ANDROID_HOME",
-        "ANDROID_SDK_ROOT",
-        "JAVA_HOME",
-    }
-)
-_SAFE_LOCAL_ENV_PREFIXES: tuple[str, ...] = ("XDG_", "SWIFT_")
-_SENSITIVE_ENV_SUBSTRINGS: tuple[str, ...] = ("TOKEN", "SECRET", "PASSWORD", "PASSWD", "API_KEY")
 
 
 @dataclass(frozen=True)
@@ -430,20 +411,6 @@ def _resolve_local_step_tool(command: Sequence[str], *, workspace_root: Path) ->
     return [located, *clean_cmd[1:]]
 
 
-def _build_local_step_env(overrides: Mapping[str, str]) -> dict[str, str]:
-    clean_overrides = validate_step_env(overrides)
-    env: dict[str, str] = {}
-    for k, v in os.environ.items():
-        upper = k.upper()
-        if any(s in upper for s in _SENSITIVE_ENV_SUBSTRINGS):
-            continue
-        if k in _SAFE_LOCAL_ENV_EXACT or k.startswith(_SAFE_LOCAL_ENV_PREFIXES):
-            env[k] = v
-    env["LC_ALL"] = "C"
-    env.update(clean_overrides)
-    return env
-
-
 def validate_executor_binding(
     selected: NodeCapabilityManifest,
     driver: SimboxDriver | None,
@@ -844,7 +811,7 @@ def text_field(key: str) -> str | None:
         allow_dirty=request.allow_dirty,
     )
     resolved_argv = _resolve_local_step_tool(request.command, workspace_root=ws_root)
-    local_env = _build_local_step_env(request.env)
+    local_env = build_step_env(request.env, local=True)
     try:
         rc, stdout_text, stderr_text, out_trunc, err_trunc = run_process_group_bounded(
             resolved_argv,
```

**File**: `tests/test_deploy_mesh_worker.py` (modified, +3/-2)
```diff
@@ -38,6 +38,7 @@
     VALID_MESH_OPS,
     MeshJobRequest,
     MeshJobResult,
+    build_step_env,
     decode_and_validate_mesh_png,
 )
 from simbox.fabric.models import (
@@ -1583,9 +1584,9 @@ def test_step_dispatchers_preserve_build_commands_and_scrub_worker_env(
         "GRADLE_HOME",
     ):
         monkeypatch.setenv(name, "/tmp/worker-only")
-        assert name not in mesh_worker._build_scrubbed_step_env({})
+        assert name not in build_step_env({}, local=False)
         with pytest.raises(FabricError, match="disallowed"):
-            mesh_worker._build_scrubbed_step_env({name: "override"})
+            build_step_env({name: "override"}, local=False)
 
 
 def test_worker_journal_preserves_pending_work_at_byte_limit(
```

**File**: `tests/test_fabric_runner_and_verify.py` (modified, +3/-0)
```diff
@@ -350,6 +350,7 @@ def test_local_run_fabric_step_dry_run_and_gradlew_cas_provenance(
         gradlew.write_text(
             "#!/bin/sh\n"
             "set -eu\n"
+            'if [ -z "${SIMBOX_HOME:-}" ] || [ -n "${XDG_TOKEN:-}" ]; then exit 6; fi\n'
             'if [ -n "${AWS_SECRET_ACCESS_KEY:-}" ]; then exit 7; fi\n'
             "mkdir -p build/Local.app\n"
             'printf "<plist><dict><key>CFBundleIdentifier</key>'
@@ -361,6 +362,8 @@ def test_local_run_fabric_step_dry_run_and_gradlew_cas_provenance(
             encoding="utf-8",
         )
         os.chmod(gradlew, 0o700)
+        monkeypatch.setenv("SIMBOX_HOME", str(paths.home))
+        monkeypatch.setenv("XDG_TOKEN", "private")
         monkeypatch.setenv("AWS_SECRET_ACCESS_KEY", "top-secret-must-scrub")
 
         local_m = _manifest(
```

**File**: `tests/test_mesh_cas_and_remote_exec.py` (modified, +3/-0)
```diff
@@ -568,6 +568,7 @@ def test_remote_run_step_e2e_source_rev_allowlist_env_scrub_and_artifact_return(
         gradlew.write_text(
             "#!/bin/sh\n"
             "set -eu\n"
+            'if [ -n "${SIMBOX_HOME:-}${SWIFT_aPi_KeY:-}" ]; then exit 10; fi\n'
             'if [ -n "${SIMBOX_AUTH_TOKEN:-}" ]; then echo "LEAKED_TOKEN" >&2; exit 9; fi\n'
             'if [ "${CUSTOM_BUILD_FLAG:-}" != "release-42" ]; then '
             'echo "MISSING_FLAG" >&2; exit 8; fi\n'
@@ -595,6 +596,8 @@ def test_remote_run_step_e2e_source_rev_allowlist_env_scrub_and_artifact_return(
             "simbox.fabric.mesh_protocol.shutil.which",
             lambda name: git_real if name == "git" else None,
         )
+        monkeypatch.setenv("SIMBOX_HOME", str(tmp_path / "private"))
+        monkeypatch.setenv("SWIFT_aPi_KeY", "private")
         monkeypatch.setenv("SIMBOX_AUTH_TOKEN", "must-not-leak-to-step")
 
         with _live_console(tmp_path) as (_srv, origin, _console_paths):
```

#### Recent Merged Pull Requests:
- **PR #401** (2026-12-29): Clarify that external Maestro reports planned steps even on failure (@anshpay)
- **PR #400** (2026-12-29): Let external Maestro run on eligible local Android emulators (@anshpay)
- **PR #399** (2026-12-29): Show how to verify the manual Android or iOS recording you just saved (@anshpay)
- **PR #398** (2026-12-29): Verify fresh Android and iOS hold-still recordings against the first manual reset (@anshpay)
- **PR #397** (2026-12-29): Flag mismatched worker receipts and failed cleanup in Android and iOS save reports (@anshpay)
- **PR #396** (2026-12-29): Verify fresh Android and iOS saves and report stale or changed recordings (@anshpay)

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

## X. android): reduce peak memory when restoring large app files

**RULE**:
When implementing operations in `crates/simbox-world/src/drivers/android.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anshpay/simbox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `38ac432d`: android): reduce peak memory when restoring large app files. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/simbox-world/src/drivers/android.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
fn tar_append_record<'a>(
    out: &'a mut Vec<u8>,
    data: impl Read,
) -> DriverResult<&'a [u8]> {
    // Fill the header from the bytes actually read. Reserve two final tar blocks.
    let header = out.len();
    let start = header + 512;
    out.resize(start, 0);
    let limit = TAR_STREAM_LIMIT - 1024;
    let size = data
        .take(limit.saturating_sub(start) as u64 + 1)
        .read_to_end(out)?;
    let end = out.len();
    if end > limit {
        return Err(violation(
            "Android restore tar stream exceeded the encoded archive limit",
        ));
    }
    let hdr = &mut out[header..start];
    tar_write_octal(&mut hdr[124..136], size as u64)?;
    out.resize(end.next_multiple_of(512), 0);
    Ok(&out[start..end])
fn tar_pax_path(full_path: &str) -> String {
            return candidate;
fn tar_append_entry<'a>(
    out: &'a mut Vec<u8>,
    file: Option<File>,
) -> DriverResult<&'a [u8]> {
    let (prefix, name) = if let Some(parts) = tar_split_ustar_path(full_path) {
        parts
        let pax = tar_pax_path(full_path);
        tar_append_record(out, "PaxHeaders/entry", "", 0o644, b'x', pax.as_bytes())?;
        ("", "PaxLongPath/entry")
    };
    mat
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        if tar_bytes.len() > TAR_STREAM_LIMIT {
            return Err(Code::ContainerViolation
                .err("Android restore tar stream exceeded the encoded archive limit"));
        }
fn tar_append_header(
    out: &mut Vec<u8>,
    size: u64,
) -> DriverResult<()> {
    let mut hdr = [0u8; 512];
    tar_write_octal(&mut hdr[124..136], size)?;
    out.extend_from_slice(&hdr);
    Ok(())
fn tar_append_pax_path(out: &mut Vec<u8>, full_path: &str) -> DriverResult<()> {
            tar_append_header(
                out,
                "PaxHeaders/entry",
                "",
                0o644,
                candidate.len() as u64,
                b'x',
            )?;
            out.extend_from_slice(candidate.as_bytes());
            let rem = candidate.len() % 512;
            if rem != 0 {
                out.resize(out.len() + (512 - rem), 0);
            }
            return Ok(());
fn tar_append_entry(
    out: &mut Vec<u8>,
    mode: u64,
    typeflag: u8,
    data: &[u8],
) -> DriverResult<()> {
    if let Some((prefix, name)) = tar_split_ustar_path(full_path) {
        tar_append_header(out, name, prefix, mode, data.len() as u64, typeflag)?;
        tar_appen
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `38ac432d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
