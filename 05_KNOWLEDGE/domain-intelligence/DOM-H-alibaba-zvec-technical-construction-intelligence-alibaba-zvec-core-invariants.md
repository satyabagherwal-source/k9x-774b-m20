# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: alibaba/zvec Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alibaba/zvec",
  "source_url": "https://github.com/alibaba/zvec",
  "source_version": "12aeae8a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T18:27:58.992Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alibaba-zvec",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba/zvec](https://github.com/alibaba/zvec) (Revision: `12aeae8a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T18:27:58.992Z`  
> **Learning ID**: `learn-github-alibaba-zvec`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), J (Search & Distribution Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alibaba/zvec:

# Forensic Learning Record (Deep Inspection): alibaba/zvec

> **Canonical Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T18:27:55.831Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `alibaba/zvec`
- **Description**: A lightweight, lightning-fast, in-process vector database
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 16374 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/sqlengine/bench_common.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <cstdint>
#include <functional>
#include <memory>
#include <optional>
#include <string>
#include <utility>
#include <vector>
#include <zvec/db/collection.h>
#include <zvec/db/options.h>
#include <zvec/db/query.h>
#include <zvec/db/schema.h>
#include <zvec/db/status.h>
#include "db/index/common/delete_store.h"
#include "db/index/common/id_map.h"
#include "db/index/common/version_manager.h"
#include "db/index/segment/segment.h"
#include "db/index/segment/segment_manager.h"
#include "db/sqlengine/sqlengine.h"

namespace zvec::benchmarks::sqlengine {

enum class BenchMode {
  kEngine,  // Direct SQLEngine::execute / execute_group_by / execute_doc_ids.
  kDb,      // Public C++ Collection::query / group_by_query / delete_by_filter.
};

enum class Preset {
  kDefault,
  kLarge,
};

enum class OpKind {
  kQuery,
  kGroupBy,
  kDeleteByFilter,
};

const char *ModeName(BenchMode mode);
const char *PresetName(Preset preset);
const char *OpKindName(OpKind op);

// Deterministic splitmix64 vector generator shared across datasets.
std::vector<float> MakeDeterministicVec(uint64_t seed, uint32_t dim);
std::string MakeQueryVecRaw(uint32_t dim);

// Process CPU time (user + system) in microseconds.
double ProcessCpuUs();
// Current peak RSS in MiB (0 if unavailable).
double PeakRssMib();
// Platform, architecture, compiler, and hardware thread count summary.
std::string EnvironmentJson();
std::string JsonEscape(const std::string &input);

// Persisted dataset readiness marker helpers.
bool IsDatasetReady(const std::string &dir, const std::string &fingerprint);
void MarkDatasetReady(const std::string &dir, const std::string &fingerprint);
bool CopyDirectoryFast(const std::string &src, const std::string &dst);

// Opens the same persisted Collection directory either via the public
// Collection API (--mode db) or directly into SQLEngine + Segments
// (--mode engine) with identical segment ordering and DeleteStore state.
class DatasetHandle {
 public:
  static Result<std::unique_ptr<DatasetHandle>> Open(const std::string &path,
                                                     BenchMode mode,
                                                     bool enable_mmap);
  ~DatasetHandle();

  BenchMode mode() const {
    return mode_;
  }
  const std::string &path() const {
    return path_;
  }
  bool enable_mmap() const {
    return enable_mmap_;
  }
  size_t segment_count() const;
  uint64_t doc_count() const;

  Result<size_t> ExecuteQuery(const SearchQuery &query) const;
  Result<size_t> ExecuteGroupBy(const GroupByVectorQuery &query) const;
  // Executes the ID-selection phase in engine mode (execute_doc_ids when
  // available, or full-scan execute fallback on older revisions) and calls
  // Collection::delete_by_filter on a writable clone in db mode.
  Result<size_t> ExecuteDeleteByFilter(const std::string &filter,
                                       bool mutates_collection,
                                       const std::string &scratch_dir) const;

 private:
  DatasetHandle() = default;

  BenchMode mode_{BenchMode::kDb};
  std::string path_;
  bool enable_mmap_{true};

  // --mode db state.
  Collection::Ptr collection_;

  // --mode engine state.
  VersionManager::Ptr version_manager_;
  IDMap::Ptr id_map_;
  DeleteStore::Ptr delete_store_;
  SegmentManager::Ptr segment_manager_;
  Segment::Ptr writing_segment_;
  CollectionSchema::Ptr schema_;
  std::vector<Segment::Ptr> segments_;
  zvec::sqlengine::SQLEngine::Ptr engine_;
};

struct CaseMetrics {
  std::string name;
  std::string suite;
  std::string dataset;
  OpKind op{OpKind::kQuery};
  size_t rows{0};
  int iterations{0};
  int warmup{0};
  double p50_us{0.0};
  double p90_us{0.0};
  double p99_us{0.0};
  double mean_us{0.0};
  double min_us{0.0};
  double cpu_us{0.0};
  double qps{0.0};
  bool ok{false};
  std::string error;

  // Optional concurrent throughput results (populated when concurrent > 0).
  bool has_concurrent{false};
  int concurrent_threads{0};
  uint64_t concurrent_ops{0};
  double concurrent_qps{0.0};
  double concurrent_p50_us{0.0};
  double concurrent_p99_us{0.0};
  double concurrent_cpu_per_op_us{0.0};
};

struct RunConfig {
  BenchMode mode{BenchMode::kDb};
  Preset preset{Preset::kDefault};
  std::string data_dir;
  bool rebuild{false};
  int warmup{2};
  int iterations_override{0};
  int concurrent_threads{0};
  double concurrent_duration_sec{2.0};
};

// Measures a single benchmark case with warm-up, repeated runs, and optional
// multi-threaded concurrent QPS.
CaseMetrics MeasureCase(const std::string &name, const std::string &suite,
                        const std::string &dataset, OpKind op,
                        int default_iters, bool supports_concurrent,
                        const RunConfig &cfg,
                        const std::function<Result<size_t>()> &fn);

// Writes the full JSON report consumed by report.py / run_benchmarks.py.
bool WriteJsonReport(const std::string &report_path, const RunConfig &cfg,
                     const std::string &suite_filter,
                     const std::string &case_filter,
                     const std::vector<CaseMetrics> &results,
                     const std::string &datasets_json);

}  // namespace zvec::benchmarks::sqlengine

```

### Core Architecture Module: `benchmarks/sqlengine/report.py`
```
# Copyright 2025-present the zvec project
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Markdown report rendering for SQL engine benchmarks."""

from __future__ import annotations

from typing import Any


def _fmt_lat(us: float | None) -> str:
    if us is None:
        return "N/A"
    if us >= 1000.0:
        return f"{us / 1000.0:.2f} ms"
    return f"{us:.1f} us"


def _fmt_qps(qps: float | None) -> str:
    if qps is None:
        return "N/A"
    if qps >= 1000.0:
        return f"{qps:,.0f}"
    return f"{qps:,.1f}"


def _fmt_ratio(numerator: float, denominator: float) -> str:
    if denominator <= 0.0:
        return "N/A"
    return f"{numerator / denominator:.2f}x"


def _table(headers: list[str], rows: list[list[Any]]) -> str:
    lines = []
    for row in (headers, ["---"] * len(headers), *rows):
        cells = [str(cell).replace("|", r"\|").replace("\n", " ") for cell in row]
        lines.append("| " + " | ".join(cells) + " |")
    return "\n".join(lines)


def _render_environment(env: dict[str, Any]) -> list[str]:
    return [
        "## Environment",
        "",
        _table(
            [
                "Platform",
                "Arch",
                "Compiler",
                "HW threads",
                "Query threads",
                "BF ratio",
                "FTS BF ratio",
            ],
            [
                [
                    env.get("platform", "N/A"),
                    env.get("architecture", "N/A"),
                    env.get("compiler", "N/A"),
                    env.get("hardware_threads", "N/A"),
                    env.get("query_thread_count", "N/A"),
                    env.get("bf_ratio", "N/A"),
                    env.get("fts_bf_ratio", "N/A"),
                ]
            ],
        ),
        "",
    ]


def _render_datasets(datasets: dict[str, Any]) -> list[str]:
    if not datasets:
        return []
    rows = []
    for name, info in datasets.items():
        rows.append(
            [
                f"`{name}`",
                info.get("storage", "N/A"),
                info.get("segments", "N/A"),
                f"{info.get('physical_docs', 0):,}",
                f"{info.get('live_docs', 0):,}",
            ]
        )
    return [
        "## Datasets",
        "",
        _table(
            ["Dataset", "Storage", "Segments", "Physical docs", "Live docs"],
            rows,
        ),
        "",
    ]


def render_single_report(
    meta: dict[str, Any], reports_by_mode: dict[str, dict[str, Any]]
) -> str:
    """Render single-revision report (single mode or engine vs db side-by-side)."""
    first = next(iter(reports_by_mode.values()))
    lines = [
        "# SQL engine benchmark report",
        "",
        f"- Run: `{meta.get('run_id', 'N/A')}`",
        f"- Started: {meta.get('started_at', 'N/A')}",
        f"- Revision: `{meta.get('revision', 'unknown')}`",
        f"- Preset: `{first.get('preset', 'default')}`",
        f"- Suite: `{first.get('suite_filter', 'all')}`"
        + (f" (filter: `{first['case_filter']}`)" if first.get("case_filter") else ""),
        f"- Modes: {', '.join(f'`{m}`' for m in reports_by_mode)}",
        "",
    ]
    lines.extend(_render_environment(first.get("environment", {})))
    lines.extend(_render_datasets(first.get("datasets", {})))

    if "engine" in reports_by_mode and "db" in reports_by_mode:
        eng_cases = {c["name"]: c for c in reports_by_mode["engine"]["cases"]}
        db_cases = {c["name"]: c for c in reports_by_mode["db"]["cases"]}
        mismatches = 0
        failures = 0
        rows = []
        for c in reports_by_mode["db"]["cases"]:
            name = c["name"]
            ec = eng_cases.get(name)
            dc = db_cases.get(name)
            ok = bool(ec and dc and ec["ok"] and dc["ok"])
            parity = bool(ok and ec["rows"] == dc["rows"])
            if not ok:
                failures += 1
            if ok and not parity:
                mismatches += 1
            check = (
                "OK"
                if parity
                else ("ERR" if not ok else f"DIFF({ec['rows']}/{dc['rows']})")
            )
            rows.append(
                [
                    f"`{name}`",
                    c["suite"],
                    c["op"],
                    dc["rows"] if dc else "N/A",
                    _fmt_lat(ec["p50_us"]) if ec else "N/A",
                    _fmt_lat(ec["p99_us"]) if ec else "N/A",
                    _fmt_lat(dc["p50_us"]) if dc else "N/A",
                    _fmt_lat(dc["p99_us"]) if dc else "N/A",
                    _fmt_qps(dc["qps"]) if dc else "N/A",
                    _fmt_lat(dc["cpu_us"]) if dc else "N/A",
                    check,
                ]
            )
        lines.extend(
            [
                "## Results (`engine` vs `db`)",
                "",
                f"Cases: {len(rows)}, failures: {failures}, row-count mismatches: {mismatches}",
                "",
                _table(
                    [
                        "Case",
                        "Suite",
                        "Op",
                        "Rows",
                        "Engine P50",
                        "Engine P99",
                        "DB P50",
                        "DB P99",
                        "DB QPS",
                        "DB CPU/op",
                        "Check",
                    ],
                    rows,
                ),
                "",
            ]
        )
    else:
        mode, report = next(iter(reports_by_mode.items()))
        failures = sum(1 for c in report["cases"] if not c["ok"])
        rows = []
        for c in report["cases"]:
            rows.append(
                [
                    f"`{c['name']}`",
                    c["suite"],
                    c["op"],
                    c["rows"],
                    _fmt_lat(c["p50_us"]),
                    _fmt_lat(c["p99_us"]),
                    _fmt_lat(c["mean_us"]),
                    _fmt_lat(c["cpu_us"]),
                    _fmt_qps(c["qps"]),
                    "OK" if c["ok"] else f"ERR: {c.get('error', '')}",
                ]
            )
        lines.extend(
            [
                f"## Results (`{mode}`)",
                "",
                f"Cases: {len(rows)}, failures: {failures}",
                "",
                _table(
                    [
                        "Case",
                        "Suite",
                        "Op",
                        "Rows",
                        "P50",
                        "P99",
                        "Mean",
                        "CPU/op",
                        "QPS",
                        "Check",
                    ],
                    rows,
                ),
                "",
            ]
        )

    # Render concurrent QPS summary if present in any mode.
    conc_rows = []
    for mode, report in reports_by_mode.items():
        for c in report["cases"]:
            if "concurrent" in c:
                cc = c["concurrent"]
                conc_rows.append(
                    [
                        f"`{c['name']}`",
                        f"`{mode}`",
                        cc["threads"],
                        c["rows"],
                        _fmt_qps(cc["qps"]),
                        _fmt_lat(cc["p50_us"]),
                        _fmt_lat(cc["p99_us"]),
                        _fmt_lat(cc["cpu_per_op_us"]),
                        cc["ops"],
                    ]
                )
    if conc_rows:
        lines.extend(
            [
                "## Concurrent throughput",
                "",
                _table(
                    [
                        "Case",
                        "Mode",
                        "Threads",
                        "Rows",
                        "QPS",
                        "P50",
                        "P99",
                        "CPU/op",
                        "Ops",
                    ],
                    conc_rows,
                ),
                "",
            ]
        )
    return "\n".join(lines)


def render_ab_report(
    meta: dict[str, Any],
    baseline_by_mode: dict[str, dict[str, Any]],
    candidate_by_mode: dict[str, dict[str, Any]],
) -> str:
    """Render side-by-side A/B comparison across baseline and candidate runs."""
    base_label = meta.get("baseline_label", "baseline")
    cand_label = meta.get("candidate_label", "candidate")
    first = next(iter(candidate_by_mode.values()))

    lines = [
        "# SQL engine A/B benchmark report",
        "",
        f"- Run: `{meta.get('run_id', 'N/A')}`",
        f"- Started: {meta.get('started_at', 'N/A')}",
        f"- Baseline: `{base_label}`"
        + (
            f" (sha256: `{meta['baseline_sha256'][:12]}`)"
            if meta.get("baseline_sha256")
            else ""
        ),
        f"- Candidate: `{cand_label}`"
        + (
            f" (sha256: `{meta['candidate_sha256'][:12]}`)"
            if meta.get("candidate_sha256")
            else ""
        ),
        f"- Preset: `{first.get('preset', 'default')}`",
        f"- Suite: `{first.get('suite_filter', 'all')}`"
        + (f" (filter: `{first['case_filter']}`)" if first.get("case_filter") else ""),
        "",
    ]
    lines.extend(_render_environment(first.get("environment", {})))
    lines.extend(_render_datasets(first.get("datasets", {})))

    for mode in candidate_by_mode:
       
```

### Core Architecture Module: `benchmarks/sqlengine/run_benchmarks.py`
```
#!/usr/bin/env python3
# Copyright 2025-present the zvec project
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Run SQL engine benchmarks and generate JSON + Markdown reports."""

from __future__ import annotations

import argparse
import datetime
import hashlib
import json
import subprocess
import sys
import tempfile
import uuid
from pathlib import Path

from report import render_ab_report, render_single_report

ROOT = Path(__file__).resolve().parents[2]
BINARY_NAME = "sqlengine_bench" + (".exe" if sys.platform == "win32" else "")


def utc_now() -> str:
    return datetime.datetime.now(datetime.timezone.utc).isoformat()


def emit(message: str) -> None:
    sys.stdout.write(message + "\n")
    sys.stdout.flush()


def emit_err(message: str) -> None:
    sys.stderr.write(message + "\n")
    sys.stderr.flush()


def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as stream:
        for chunk in iter(lambda: stream.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()


def git_revision(repo: Path) -> str:
    try:
        out = subprocess.check_output(
            ["git", "-C", str(repo), "rev-parse", "--short=9", "HEAD"],
            stderr=subprocess.DEVNULL,
            text=True,
        ).strip()
        dirty = subprocess.call(
            ["git", "-C", str(repo), "diff", "--quiet"],
            stderr=subprocess.DEVNULL,
        )
        return f"{out}-dirty" if dirty else out
    except Exception:
        return "unknown"


def resolve_binary(explicit: Path | None, bin_dir: Path) -> Path:
    if explicit is not None:
        candidate = explicit.expanduser().resolve()
        if not candidate.is_file():
            raise RuntimeError(f"Benchmark binary not found: {candidate}")
        return candidate
    candidate = bin_dir.expanduser().resolve() / BINARY_NAME
    if not candidate.is_file():
        raise RuntimeError(
            f"Missing benchmark binary: {candidate}. Build with:\n"
            f"  cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_BENCHMARKS=ON\n"
            f"  cmake --build build --parallel --target sqlengine_bench"
        )
    return candidate


def run_bench_once(
    binary: Path,
    mode: str,
    report_path: Path,
    log_path: Path,
    args: argparse.Namespace,
    rebuild: bool,
) -> dict:
    cmd = [
        str(binary),
        f"--mode={mode}",
        f"--preset={args.preset}",
        f"--suite={args.suite}",
        f"--data_dir={args.data_dir}",
        f"--report={report_path}",
        f"--warmup={args.warmup}",
        f"--iterations={args.iterations}",
        f"--concurrent_threads={args.concurrent_threads}",
        f"--concurrent_duration_sec={args.concurrent_duration}",
        f"--query_threads={args.query_threads}",
    ]
    if args.filter:
        cmd.append(f"--filter={args.filter}")
    if rebuild:
        cmd.append("--rebuild=true")

    log_path.parent.mkdir(parents=True, exist_ok=True)
    emit(f"[RUN] {' '.join(cmd)}")
    with log_path.open("w", encoding="utf-8") as log_file:
        proc = subprocess.run(
            cmd, stdout=log_file, stderr=subprocess.STDOUT, check=False
        )
    if proc.returncode != 0:
        tail = log_path.read_text(encoding="utf-8", errors="replace").splitlines()[-20:]
        raise RuntimeError(
            f"Benchmark failed (exit={proc.returncode}); see {log_path}\n"
            + "\n".join(tail)
        )
    if not report_path.is_file():
        raise RuntimeError(f"Benchmark exited 0 but wrote no report: {report_path}")
    return json.loads(report_path.read_text(encoding="utf-8"))


def check_ab_parity(
    baseline_by_mode: dict[str, dict], candidate_by_mode: dict[str, dict]
) -> list[str]:
    problems = []
    for mode, cand_rep in candidate_by_mode.items():
        if mode not in baseline_by_mode:
            continue
        base_map = {c["name"]: c for c in baseline_by_mode[mode]["cases"]}
        for cc in cand_rep["cases"]:
            bc = base_map.get(cc["name"])
            if not bc:
                problems.append(f"[{mode}] missing baseline case: {cc['name']}")
                continue
            if not bc["ok"] or not cc["ok"]:
                problems.append(f"[{mode}] failed case: {cc['name']}")
            elif bc["rows"] != cc["rows"]:
                problems.append(
                    f"[{mode}] row mismatch on {cc['name']}: "
                    f"baseline={bc['rows']} candidate={cc['rows']}"
                )
    return problems


def parse_args() -> argparse.Namespace:
    default_data = Path(tempfile.gettempdir()) / "zvec-sqlengine-bench"
    default_out = Path(tempfile.gettempdir()) / "zvec-sqlengine-bench-reports"
    parser = argparse.ArgumentParser(
        description="Run SQL engine benchmarks and write JSON + Markdown reports."
    )
    parser.add_argument(
        "--bin-dir",
        type=Path,
        default=ROOT / "build" / "bin",
        help="Directory containing sqlengine_bench (default: build/bin)",
    )
    parser.add_argument(
        "--bin",
        type=Path,
        default=None,
        help="Explicit path to sqlengine_bench executable (overrides --bin-dir)",
    )
    parser.add_argument(
        "--baseline-bin",
        type=Path,
        default=None,
        help="Baseline sqlengine_bench executable for side-by-side A/B run",
    )
    parser.add_argument(
        "--candidate-bin",
        type=Path,
        default=None,
        help="Candidate sqlengine_bench executable for side-by-side A/B run",
    )
    parser.add_argument(
        "--baseline-label",
        default="baseline",
        help="Label/revision shown for baseline in A/B report",
    )
    parser.add_argument(
        "--candidate-label",
        default="candidate",
        help="Label/revision shown for candidate in A/B report",
    )
    parser.add_argument(
        "--compare",
        nargs=2,
        type=Path,
        metavar=("BASELINE_JSON", "CANDIDATE_JSON"),
        default=None,
        help="Compare two previously generated JSON reports without running binaries",
    )
    parser.add_argument(
        "--mode",
        choices=("engine", "db", "both"),
        default="both",
        help="Execution mode: engine, db, or both on the same dataset (default: both)",
    )
    parser.add_argument(
        "--preset",
        choices=("default", "large"),
        default="default",
        help="Dataset scale preset (default: default)",
    )
    parser.add_argument(
        "--suite",
        default="all",
        help="Comma-separated suites: all|single|ranked|scalar|parquet|deletion",
    )
    parser.add_argument(
        "--filter",
        default="",
        help="Comma-separated case substring or glob filter (e.g. 'hnsw_inv_*')",
    )
    parser.add_argument(
        "--data-dir",
        type=Path,
        default=default_data,
        help=f"Directory to cache persisted datasets (default: {default_data})",
    )
    parser.add_argument(
        "--output-dir",
        type=Path,
        default=default_out,
        help=f"Root directory for timestamped run reports (default: {default_out})",
    )
    parser.add_argument("--warmup", type=int, default=2, help="Warm-up iterations")
    parser.add_argument(
        "--iterations",
        type=int,
        default=0,
        help="Measured iterations per case (0 uses preset defaults)",
    )
    parser.add_argument(
        "--concurrent-threads",
        type=int,
        default=0,
        help="Concurrent QPS threads for designated cases (0 disables)",
    )
    parser.add_argument(
        "--concurrent-duration",
        type=float,
        default=2.0,
        help="Concurrent QPS run duration in seconds (default: 2.0)",
    )
    parser.add_argument(
        "--query-threads",
        type=int,
        default=0,
        help="Override zvec query_thread_count (0 uses default)",
    )
    parser.add_argument(
        "--rebuild",
        action="store_true",
        help="Force rebuilding persisted datasets before running",
    )
    parser.add_argument(
        "--list",
        action="store_true",
        help="List matching benchmark cases and exit",
    )
    return parser.parse_args()


def report_parity_problems(header: str, problems: list[str]) -> int:
    if not problems:
        return 0
    emit_err(header)
    for problem in problems:
        emit_err(f"  - {problem}")
    return 1


def run_compare(args: argparse.Namespace, run_id: str, run_dir: Path) -> int:
    base_json = json.loads(args.compare[0].read_text(encoding="utf-8"))
    cand_json = json.loads(args.compare[1].read_text(encoding="utf-8"))
    base_mode = base_json.get("mode", "db")
    cand_mode = cand_json.get("mode", "db")
    if base_mode != cand_mode:
        raise RuntimeError(
            f"Cannot compare reports with different modes: {base_mode} vs {cand_mode}"
        )
    run_dir.mkdir(parents=True, exist_ok=True)
    meta = {
        "run_id": run_id,
        "started_at": utc_now(),
        "baseline_label": args.baseline_label,
        "candidate_label": args.candidate_label,
    }
    md = render_ab_report(meta, {base_mode: base_json}, {cand_mode: cand_json})
    report_md = run_dir / "report.md"
    report_md.write_text(md, encoding="utf-8")
    emit(f"Report written to: {report_md}")
    problems = check_ab_parity({base_mode: base_json}, {cand_mode: cand_json})
    return report_parity_problems("WARNING: parity issues detected:", problems)


de
```

### Core Architecture Module: `benchmarks/sqlengine/workloads.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <string>
#include <vector>
#include "bench_common.h"

namespace zvec::benchmarks::sqlengine {

struct CaseDescriptor {
  std::string name;
  std::string suite;
  std::string dataset;
  OpKind op{OpKind::kQuery};
  int default_iters_default{15};
  int default_iters_large{7};
  bool supports_concurrent{false};
};

// Returns descriptors for all registered benchmark cases matching the
// comma-separated suite and case filters.
std::vector<CaseDescriptor> SelectCases(const std::string &suite_filter,
                                        const std::string &case_filter);

// Executes all selected cases against persisted datasets under cfg.data_dir
// (generating and caching only datasets needed by selected cases). Populates
// `out_results` and `out_datasets_json`. Returns true if every executed case
// succeeded.
bool RunSelectedWorkloads(const RunConfig &cfg, const std::string &suite_filter,
                          const std::string &case_filter,
                          std::vector<CaseMetrics> *out_results,
                          std::string *out_datasets_json);

}  // namespace zvec::benchmarks::sqlengine

```

### Core Architecture Module: `python/zvec/tool/util.py`
```
# Copyright 2025-present the zvec project
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
from __future__ import annotations

import importlib
from typing import Any, Optional


def require_module(module: str, mitigation: Optional[str] = None) -> Any:
    """Import a Python module and raise a user-friendly error if it is not available.

    This utility helps provide actionable error messages when optional dependencies
    are missing. It attempts to import the given module and, on failure, suggests
    a `pip install` command based on either the module name or an optional
    mitigation package name.

    Args:
        module (str): The full module name to import (e.g., ``"numpy"``, ``"pandas.io.parquet"``).
        mitigation (Optional[str], optional): The package name to suggest for installation
            if the import fails. If not provided, the top-level package of `module`
            will be used (e.g., ``"pandas"`` for ``"pandas.io.parquet"``).

    Returns:
        Any: The imported module object.

    Raises:
        ImportError: If the module cannot be imported, with a clear installation hint.

    Examples:
        >>> import zvec
        >>> np = zvec.require_module("numpy")
        >>> pq = zvec.require_module("pyarrow.parquet", mitigation="pyarrow")

    Note:
        This function is intended for lazy-loading optional dependencies
        with helpful error messages, not for core dependencies.
    """
    try:
        return importlib.import_module(module)
    except ImportError as e:
        package = mitigation or module
        msg = f"Required package '{package}' is not installed. "
        if "." in module:
            top_level = module.split(".", maxsplit=1)[0]
            msg += f"Module '{module}' is part of '{top_level}', "
            if mitigation:
                msg += f"please pip install '{mitigation}'."
            else:
                msg += f"please pip install '{top_level}'."
        else:
            msg += f"Please pip install '{package}'."
        raise ImportError(msg) from e

```

### Core Architecture Module: `src/ailego/utility/bit_string_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <vector>
#include <zvec/ailego/internal/platform.h>

namespace zvec {

namespace ailego {

class BitStringWriter {
 public:
  BitStringWriter(uint8_t *buffer, size_t buffer_size)
      : buffer_(buffer), buffer_size_(buffer_size), offset_(0) {
    ::memset(buffer_, 0, buffer_size_);
  }

  bool write(uint64_t data, int nbit) {
    if (buffer_size_ * 8 < nbit + offset_) {
      return false;
    }

    int bits_remain = 8 - (offset_ & 7);

    if (nbit <= bits_remain) {
      buffer_[offset_ >> 3] |= data << (offset_ & 7);
      offset_ += nbit;
    } else {
      size_t j = offset_ >> 3;
      buffer_[j++] |= data << (offset_ & 7);
      offset_ += nbit;
      data >>= bits_remain;
      while (data != 0) {
        buffer_[j++] |= data;
        data >>= 8;
      }
    }

    return true;
  }

  size_t offset() {
    return offset_;
  }

 private:
  uint8_t *buffer_;
  size_t buffer_size_;
  size_t offset_;
};

class BitStringReader {
 public:
  BitStringReader(const uint8_t *buffer, size_t buffer_size)
      : buffer_(buffer), buffer_size_(buffer_size), offset_(0) {}

  bool read(uint64_t &data, int nbit) {
    if (buffer_size_ * 8 < nbit + offset_) {
      return false;
    }

    int bits_remain = 8 - (offset_ & 7);

    uint64_t result = buffer_[offset_ >> 3] >> (offset_ & 7);
    if (nbit <= bits_remain) {
      result &= (1 << nbit) - 1;
      offset_ += nbit;

      data = result;
    } else {
      int temp = bits_remain;
      size_t i = (offset_ >> 3) + 1;
      offset_ += nbit;
      nbit -= bits_remain;

      while (nbit > 8) {
        result |= ((uint64_t)buffer_[i++]) << temp;
        temp += 8;
        nbit -= 8;
      }

      uint64_t last_byte = buffer_[i];

      last_byte &= (1 << nbit) - 1;
      result |= last_byte << temp;

      data = result;
    }

    return true;
  }

  size_t offset() {
    return offset_;
  }

 private:
  const uint8_t *buffer_;
  size_t buffer_size_;
  size_t offset_;
};

}  // namespace ailego

}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/bitset_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <vector>
#include <zvec/ailego/internal/platform.h>

namespace zvec {

namespace ailego {

/*! Bitset Helper
 */
class BitsetHelper {
 public:
  //! Constructor
  BitsetHelper() = default;

  //! Constructor
  BitsetHelper(void *buf, size_t len)
      : array_(reinterpret_cast<uint32_t *>(buf)),
        size_(len / sizeof(uint32_t)) {}

  //! Mount a buffer as bitset
  void mount(void *buf, size_t len) {
    array_ = reinterpret_cast<uint32_t *>(buf);
    size_ = len / sizeof(uint32_t);
  }

  //! Umount the buffer
  void umount() {
    array_ = nullptr;
    size_ = 0u;
  }

  // ！Clear the bitset
  void clear() {
    memset(array_, 0, sizeof(uint32_t) * size_);
  }

  //! Test a bit in bitset
  bool test(size_t num) const {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    return ((array_[num >> 5] & (1u << (num & 0x1f))) != 0);
  }

  //! Set a bit in bitset
  void set(size_t num) {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    uint32_t mask = (1u << (num & 0x1f));
    array_[num >> 5] |= mask;
  }

  //! Reset a bit in bitset
  void reset(size_t num) {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    uint32_t mask = (1u << (num & 0x1f));
    array_[num >> 5] &= ~mask;
  }

  //! Toggle a bit in bitset
  void flip(size_t num) {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    uint32_t mask = (1u << (num & 0x1f));
    array_[num >> 5] ^= mask;
  }

  //! Extract the bitset to an array
  void extract(size_t base, std::vector<size_t> *out) const {
    const uint32_t *iter = array_;
    const uint32_t *last = array_ + size_;

    for (; iter != last; ++iter) {
      uint32_t w = *iter;

      while (w != 0) {
        uint32_t c = ailego_ctz32(w);
        w &= ~(1u << c);
        out->push_back(base + c);
      }
      base += 32u;
    }
  }

  //! Extract the bitset to an array
  void extract(std::vector<size_t> *out) const {
    this->extract(0, out);
  }

  //! Check if all bits are set to true
  bool test_all() const;

  //! Check if any bits are set to true
  bool test_any() const;

  //! Check if none of the bits are set to true
  bool test_none() const;

  //! Compute the cardinality of a bitset
  size_t cardinality() const;

  //! Calculate the size of buffer if it contains N bits
  static size_t BufferSize(size_t n) {
    return (((n + 0x1f) >> 5) << 2);
  }

  //! Calculate the count of bits can be contained
  static size_t BitsCount(size_t len) {
    return ((len >> 2) << 2);
  }

  //! Check if all bits are set to true
  static bool TestAll(const uint32_t *arr, size_t size);

  //! Check if cube bits are set to true
  static bool TestAny(const uint32_t *arr, size_t size);

  //! Check if none of the bits are set to true
  static bool TestNone(const uint32_t *arr, size_t size);

  //! Compute the AND cardinality between two bitsets
  static size_t BitwiseAndCardinality(const uint32_t *lhs, const uint32_t *rhs,
                                      size_t size);

  //! Compute the OR cardinality between two bitsets
  static size_t BitwiseOrCardinality(const uint32_t *lhs, const uint32_t *rhs,
                                     size_t size);

  //! Compute the ANDNOT cardinality between two bitsets
  static size_t BitwiseAndnotCardinality(const uint32_t *lhs,
                                         const uint32_t *rhs, size_t size);

  //! Compute the XOR cardinality between two bitsets
  static size_t BitwiseXorCardinality(const uint32_t *lhs, const uint32_t *rhs,
                                      size_t size);

  //! Compute the cardinality of a bitset
  static size_t Cardinality(const uint32_t *arr, size_t size);

  //! Perform binary AND
  static void BitwiseAnd(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary AND_NOT
  static void BitwiseAndnot(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary OR
  static void BitwiseOr(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary XOR
  static void BitwiseXor(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary NOT
  static void BitwiseNot(uint32_t *arr, size_t size);

 private:
  uint32_t *array_{nullptr};
  size_t size_{0u};
};

}  // namespace ailego

}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/concurrency_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <cstdint>

namespace zvec {
namespace ailego {

class ConcurrencyHelper {
 public:
  ConcurrencyHelper();

  //! get hardware concurrency from either vm or container
  static uint32_t container_aware_concurrency();

 private:
  uint32_t concurrency_{0};
};

}  // namespace ailego
}  // namespace zvec
```

### Core Architecture Module: `src/ailego/utility/dl_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <string>
#include <zvec/ailego/internal/platform.h>

namespace zvec {
namespace ailego {

/*! Dynamic Library Helper
 */
struct DLHelper {
  //! Load library from path
  static void *Load(const char *path, std::string *err);

  //! Unload a library
  static void Unload(void *handle);

  //! Retrieve a symbol from a library handle
  static void *Symbol(void *handle, const char *symbol);

  //! Load library from path
  static void *Load(const std::string &path, std::string *err) {
    return DLHelper::Load(path.c_str(), err);
  }

  //! Retrieve a symbol from a library handle
  static void *Symbol(void *handle, const std::string &symbol) {
    return DLHelper::Symbol(handle, symbol.c_str());
  }
};

}  // namespace ailego
}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/math_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <array>
#include <cmath>
#include <limits>
#include <type_traits>
#include <zvec/ailego/utility/float_helper.h>
namespace zvec {
namespace ailego {

/*! Math Helper
 */
struct MathHelper {
  //! Calculate the absolute value
  template <typename T, typename R = float>
  static inline auto Absolute(const T &x) ->
      typename std::enable_if<std::is_arithmetic<T>::value, R>::type {
    return static_cast<R>(std::abs(x));
  }

  //! Calculate the absolute value
  template <typename R = float>
  static inline R Absolute(const Float16 &x) {
    return static_cast<R>(Float16::Absolute(x));
  }

  //! Calculate the absolute difference
  template <typename T, typename R = float>
  static inline auto AbsoluteDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_integral<T>::value, R>::type {
    auto m = ((x ^ y) & -(x < y));
    auto d =
        static_cast<typename std::make_unsigned<T>::type>((x ^ m) - (y ^ m));
    return static_cast<R>(d);
  }

  //! Calculate the absolute difference
  template <typename T, typename R = float>
  static inline auto AbsoluteDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_floating_point<T>::value, R>::type {
    return static_cast<R>(std::abs(x - y));
  }

  //! Calculate the absolute difference
  template <typename R = float>
  static inline R AbsoluteDifference(const Float16 &x, const Float16 &y) {
    return static_cast<R>(std::abs(x - y));
  }

  //! Calculate the squared difference
  template <typename T, typename R = float>
  static inline auto SquaredDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_integral<T>::value, R>::type {
    auto m = ((x ^ y) & -(x < y));
    auto d =
        static_cast<typename std::make_unsigned<T>::type>((x ^ m) - (y ^ m));
    return static_cast<R>(d * d);
  }

  //! Calculate the squared difference
  template <typename T, typename R = float>
  static inline auto SquaredDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_floating_point<T>::value, R>::type {
    auto d = x - y;
    return static_cast<R>(d * d);
  }

  //! Calculate the squared difference
  template <typename R = float>
  static inline R SquaredDifference(const Float16 &x, const Float16 &y) {
    auto d = x - y;
    return static_cast<R>(d * d);
  }

  //! Test whether two integral numbers are equal
  template <class T>
  static inline auto IsAlmostEqual(const T &x, const T &y, int) ->
      typename std::enable_if<std::is_integral<T>::value, bool>::type {
    return (x == y);
  }

  //! Test whether two floating point numbers are equal
  template <class T>
  static inline auto IsAlmostEqual(const T &x, const T &y, int ulp) ->
      typename std::enable_if<std::is_floating_point<T>::value, bool>::type {
    // the machine epsilon has to be scaled to the magnitude of the values used
    // and multiplied by the desired precision in ULPs (units in the last place)
    return ((std::fabs(x - y) <=
             std::numeric_limits<T>::epsilon() * std::fabs(x + y) * ulp) ||
            (std::fabs(x - y) < std::numeric_limits<T>::min()));
  }
};

}  // namespace ailego
}  // namespace zvec

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #988** (2026-12-25): **[Bug] delete_by_filter leaves a deleted primary key unavailable for reinsertion**
  *Symptoms*: ## English  After `delete_by_filter` removes the only matching document, `fetch` returns no document and the count is zero. Reinserting the same primary key should succeed and restore the count to one. Instead, `insert` returns `ALREADY_EXISTS` and the count stays zero. This breaks delete-and-reload jobs that reuse stable IDs.  As a control, replacing the filter deletion with `assert c.delete("p").ok()` lets the same insert succeed. The filter case also reproduced after `optimize()` and after closing and reopening the collection.  ## 中文  用 `delete_by_filter` 删除唯一一条匹配记录后，`fetch` 已查不到该主键，计数也为 0。预期同一主键可重新插入，计数恢复为 1。实际 `insert` 返回 `ALREADY_EXISTS`，计数仍为 0，影响使用固定 ID 的删除后重导流程。  将脚本中的过滤删除换成 `assert c.delete("p").ok()`，相同插入即可成功。过滤删除后再执行 `optimize()` 或关闭并重开，也能复现。  ## Reproduction / 复现步骤  In a Python 3.10 environment, install the release with `python -m pip install zvec==0.9.0 numpy==2.2.6`. Save the script as `repro.py` and run `python repro.py`. 安装上述版本后运行脚本即可复现，每次运行使用新的临时集合。  ```python from pathlib import Path from tempfile import TemporaryDirectory  import zvec as z  z.init() with TemporaryDirectory() as tmp:     schema = z.CollectionSchema(         "catalog",         fields=[z.FieldSchema("rank", z.DataType.INT32)],         vectors=[z.VectorSchema("v", z.DataType.VECTOR_FP32, dimension=2)],     )     c = z.create_and_open(str(Path(tmp) / "db"), schema)     try:         doc = z.Doc(id="p", fields={"rank": 1}, vectors={"v": [1.0, 0.0]})         assert c.insert(doc).ok()         c.dele

- **Issue #984** (2026-12-14): **[Bug] Repeated multi-segment scalar Top 10 queries can abort in Arrow plan completion on macOS arm64**
  *Symptoms*: Repeated unfiltered scalar Top 10 queries can terminate a read-only C++ client on macOS arm64. I reproduced the same crash on upstream main at `e3e5140d` and on two revisions of #980. The client issues one query at a time and never writes during the run.  ### Reproduction  1. Build in CMake Release mode. On the affected machine I used an Apple M3 Pro, macOS 27.2.1, Apple Clang 21 and the bundled Arrow 21. Set `GlobalConfig::ConfigData::query_thread_count` to 4. 2. Create a collection with a non-nullable 32-dimensional FP32 Flat/L2 field, a non-nullable INT32 field `serial`, two range-indexed fields (INT64 and a 1 KiB string) and an FTS string field. Set `schema.set_max_doc_count_per_segment(1024)`. Insert eight batches of 1,024 documents, using `std::to_string(i)` as the primary key and `i` as `serial` for rows 0–8191. After each batch create and release a collection iterator to seal the segment. Call `optimize(OptimizeOptions{1})`, then close the collection. The benchmark verified eight nonempty persisted segments with 1,024 rows each. 3. In a fresh process open the fixture read-only with mmap and run the loop below. Repeat the process because the failure is intermittent. No vector, text search or predicate is required in the query.  ```cpp auto opened = Collection::Open(path, CollectionOptions{true, true}); if (!opened) throw std::runtime_error(opened.error().c_str()); auto collection = *opened; for (int i = 0; i < 304; ++i) {   SearchQuery q;   q.topk_ = 10;   q.output_fie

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

### Incident Patch 1: `47965f5e` (2026-12-29)
**Commit Message**: fix(index): record the thread-local context slot atomically on first use (#1052)

**File**: `src/core/interface/index.cc` (modified, +13/-12)
```diff
@@ -238,21 +238,22 @@ thread_local static std::array<core::IndexContext::Pointer,
 
 
 bool Index::init_context() {
-  context_index_ = (magic_enum::enum_integer(param_.index_type) - 1) * 2 +
-                   static_cast<size_t>(is_sparse_);
-  if (context_list[context_index_] == nullptr) {
-    if ((context_list[context_index_] = streamer_->create_context()) ==
-        nullptr) {
-      LOG_ERROR("Failed to create context");
-      return false;
-    }
-  }
-  return true;
+  return acquire_context() != nullptr;
 }
 
 core::IndexContext::Pointer &Index::acquire_context() {
-  init_context();
-  return context_list[context_index_];
+  const size_t slot = (magic_enum::enum_integer(param_.index_type) - 1) * 2 +
+                      static_cast<size_t>(is_sparse_);
+  // Mark the slot on first use, not when a reader opens. A shared refine
+  // index can be queried concurrently, but its slot is constant.
+  if (context_index_.load(std::memory_order_relaxed) != slot)
+    context_index_.store(slot, std::memory_order_relaxed);
+  auto &context = context_list[slot];
+  if (!context) {
+    context = streamer_->create_context();
+    if (!context) LOG_ERROR("Failed to create context");
+  }
+  return context;
 }
 
 // An idle context belongs to its index and thread. Active contexts
```

**File**: `src/include/zvec/core/interface/index.h` (modified, +1/-1)
```diff
@@ -400,7 +400,7 @@ class ZVEC_CORE_API Index {
   // kernels. When set, converter_/reformer_/metric_ stay null.
   std::shared_ptr<turbo::Quantizer> turbo_quantizer_{};
 
-  size_t context_index_{std::numeric_limits<size_t>::max()};
+  std::atomic<size_t> context_index_{std::numeric_limits<size_t>::max()};
   core::IndexStorage::Pointer storage_{};
   // Active for the lifetime of one open() session; invalidated on explicit
   // close() or a successful open() switch so deferred merge dumps reject stale
```

**File**: `tests/core/interface/index_interface_test.cc` (modified, +25/-0)
```diff
@@ -76,6 +76,10 @@ std::string ReadIndexBytesForTest(const std::string &path) {
 
 class TestableIVFIndex : public IVFIndex {
  public:
+  using Index::init;
+  using Index::QueryContext;
+  using IVFIndex::open;
+
   int create_and_init_streamer_for_test(const BaseIndexParam &param) {
     return create_and_init_streamer(param);
   }
@@ -1105,6 +1109,27 @@ TEST(IndexInterface, IvfBufferPoolSearchAfterOpenThreadExits) {
   auto read_index = IndexFactory::CreateAndInitIndex(*param);
   ASSERT_NE(nullptr, read_index);
 
+  // An unused reader of the same type must not retire a live TLS context
+  // when it closes on the querying thread.
+  {
+    TestableIVFIndex active, unused;
+    const StorageOptions options{StorageOptions::StorageType::kMMAP, false,
+                                 true};
+    ASSERT_EQ(0, active.init(*param));
+    ASSERT_EQ(0, unused.init(*param));
+    ASSERT_EQ(0, active.open(index_name, options));
+    ASSERT_EQ(0, unused.open(index_name, options));
+    {
+      TestableIVFIndex::QueryContext acquired(active);
+      ASSERT_EQ(0, acquired.status());
+      auto *context = acquired.get().get();
+      ASSERT_NE(nullptr, context);
+      ASSERT_EQ(0, unused.close());
+      EXPECT_EQ(context, acquired.get().get());
+    }
+    ASSERT_EQ(0, active.close());
+  }
+
   // Load on a short-lived thread. Buffer-backed sub-indexes must own every
   // pointer they retain after Open rather than referencing that thread's TLS.
   int open_rc = -1;
```

**File**: `tests/db/forward_filter_collection_test.cc` (modified, +8/-5)
```diff
@@ -2122,12 +2122,15 @@ TEST_P(ParquetReadBudgetTest,
     }
   };
 
+  // A range predicate can scan both 1 MiB payload blocks before filtering.
+  // Leave room for overlapping batches and Parquet decode buffers.
+  q.filter_ = "id >= 10 AND id < 20";
+  ASSERT_NO_FATAL_FAILURE(check_query(4096));
+
+  // IN keeps the same rows on the inverted index path through
+  // fetch_blocks_result, where the tight budgets exercise the copy retry.
+  q.filter_ = "id IN (10,11,12,13,14,15,16,17,18,19)";
   for (size_t kib : {2048u, 2080u, 2112u, 2144u}) {
-    q.filter_ = "id >= 10 AND id < 20";
-    ASSERT_NO_FATAL_FAILURE(check_query(kib));
-    // This fixture can convert range predicates to forward scans. IN keeps
-    // the same rows on the inverted index path through fetch_blocks_result.
-    q.filter_ = "id IN (10,11,12,13,14,15,16,17,18,19)";
     ASSERT_NO_FATAL_FAILURE(check_query(kib));
     EXPECT_GT(probe_->fetch_shared_block_scans.load(), 0);
   }
```

---

### Incident Patch 2: `3a6c667a` (2026-12-28)
**Commit Message**: fix(db): sync manifests before rename and validate them before cleanup (#1055)

**File**: `src/db/collection.cc` (modified, +7/-2)
```diff
@@ -2686,15 +2686,20 @@ Status CollectionImpl::recovery() {
 
   version_manager_ = version_manager.value();
   const auto v = version_manager_->get_current_version();
+  s = v.validate_for_recovery();
+  if (!s.ok()) {
+    return Status::InternalError("Invalid collection manifest: ", path_, ", ",
+                                 s.message());
+  }
+
   schema_ = std::make_shared<CollectionSchema>(v.schema());
   options_.enable_mmap_ = v.enable_mmap();
   s = recover_idmap_and_delete_store();
   CHECK_RETURN_STATUS(s);
 
   // recover persist segments
   segment_manager_ = std::make_shared<SegmentManager>();
-
-  auto segment_metas = v.persisted_segment_metas();
+  const auto segment_metas = v.persisted_segment_metas();
 
   // Remove crash-leftover segment dirs before opening segments; safe
   // under the exclusive file lock held above. Read-only opens hold only
```

**File**: `src/db/common/durable_file.h` (modified, +3/-2)
```diff
@@ -46,11 +46,12 @@ class DurableFile {
   static Outcome CreateNew(const std::string &destination,
                            std::string_view contents, const Hook &hook = {});
 
+  // Flush pending writes to persistent storage.
+  static Status Sync(ailego::File &file, const std::string &path);
+
  private:
   friend class DurableFileTest;
 
-  static Status Sync(ailego::File &file, const std::string &path);
-
   // Sync the directory entry before a manifest can reference the file.
   // An unsupported directory flush is distinct from a failed write.
   static Status SyncDirectory(const std::string &path);
```

**File**: `src/db/index/common/version_manager.cc` (modified, +58/-32)
```diff
@@ -13,42 +13,41 @@
 // limitations under the License.
 
 #include "version_manager.h"
-#include <cerrno>
 #include <cstdint>
-#include <cstring>
 #include <filesystem>
-#include <fstream>
 #include <memory>
 #include <mutex>
+#include <optional>
 #include <regex>
 #include <sstream>
 #include <string>
 #include <type_traits>
 #include <utility>
+#include <zvec/ailego/io/file.h>
 #include <zvec/ailego/logger/logger.h>
 #include <zvec/ailego/pattern/expected.hpp>
-#include <zvec/ailego/utility/string_helper.h>
+#include <zvec/ailego/utility/file_helper.h>
 #include <zvec/db/status.h>
+#include "db/common/durable_file.h"
 #include "db/common/file_helper.h"
 #include "db/common/typedef.h"
+#include "db/common/utils.h"
 #include "db/index/common/manifest_codec.h"
-#include "db/index/common/type_helper.h"
 
 namespace zvec {
 
 Status Version::Load(const std::string &path, Version *version) {
-  std::ifstream ifs;
-  ailego::FileHelper::OpenIfstream(ifs, path, std::ios::binary);
-  if (!ifs.is_open()) {
+  ailego::File reader;
+  if (!reader.open(path, true)) {
     LOG_ERROR("Failed to open file: %s", path.c_str());
-    return Status::InternalError("Failed to open file");
+    return Status::InternalError("Failed to open manifest: ", path);
   }
 
-  // Manifests are small (kilobytes), so reading the whole file at once keeps
-  // the decoder simple.
-  std::ostringstream buffer;
-  buffer << ifs.rdbuf();
-  const std::string encoded = buffer.str();
+  const auto size = reader.size();
+  std::string encoded(size, '\0');
+  if (size == 0 || reader.read(encoded.data(), size) != size) {
+    return Status::InternalError("Empty or unreadable manifest: ", path);
+  }
 
   ManifestData manifest;
   auto status = ManifestCodec::Decode(encoded, &manifest);
@@ -57,30 +56,34 @@ Status Version::Load(const std::string &path, Version *version) {
     return Status::InternalError("Failed to parse manifest");
   }
 
-  version->set_schema(*manifest.schema);
-
-  version->set_enable_mmap(manifest.enable_mmap);
+  Version loaded;
+  loaded.schema_ = std::move(manifest.schema);
+  loaded.enable_mmap_ = manifest.enable_mmap;
+  loaded.writing_segment_meta_ = std::move(manifest.writing_segment_meta);
+  loaded.id_map_path_suffix_ = manifest.id_map_path_suffix;
+  loaded.delete_snapshot_path_suffix_ = manifest.delete_snapshot_path_suffix;
+  loaded.next_segment_id_ = manifest.next_segment_id;
 
+  auto &segments = loaded.persisted_segment_metas_map_;
+  segments.reserve(manifest.persisted_segment_metas.size());
   for (auto &meta : manifest.persisted_segment_metas) {
-    version->add_persisted_segment_meta(meta);
-  }
-
-  if (manifest.writing_segment_meta) {
-    version->reset_writing_segment_meta(manifest.writing_segment_meta);
+    const auto id = meta->id();
+    if (!segments.try_emplace(id, std::move(meta)).second) {
+      return Status::InternalError("Duplicate segment ID ", id,
+                                   " in manifest: ", path);
+    }
   }
-
-  version->set_id_map_path_suffix(manifest.id_map_path_suffix);
-  version->set_delete_snapshot_path_suffix(
-      manifest.delete_snapshot_path_suffix);
-
-  version->set_next_segment_id(manifest.next_segment_id);
-
+  *version = std::move(loaded);
   return Status::OK();
 }
 
 Status Version::Save(const std::string &path, const Version &version) {
+  if (!version.schema_) {
+    return Status::InvalidArgument("Cannot save a version without a schema");
+  }
+
   ManifestData manifest;
-  manifest.schema = std::make_shared<CollectionSchema>(version.schema());
+  manifest.schema = version.schema_;
   manifest.enable_mmap = version.enable_mmap();
   manifest.persisted_segment_metas = version.persisted_segment_metas();
   manifest.writing_segment_meta = version.writing_segment_meta();
@@ -132,12 +135,16 @@ Status Version::Save(const std::string &path, const Version &version) {
   }
 
   if (writer.write(encoded.data(), encoded.size()) != encoded.size()) {
-    LOG_ERROR("Failed to serialize manifest to file: %s, err: %s",
+    LOG_ERROR("Failed to write staged manifest: %s, err: %s",
               staged_path.c_str(),
               ailego::FileHelper::GetLastErrorString().c_str());
-    return Status::InternalError("Failed to serialize manifest to file");
+    return Status::InternalError("Failed to write staged manifest: ",
+                                 staged_path);
   }
 
+  status = DurableFile::Sync(writer, staged_path);
+  CHECK_RETURN_STATUS(status);
+
   if (!writer.close_checked()) {
     LOG_ERROR("Failed to close staged manifest file: %s, err: %s",
               staged_path.c_str(),
@@ -155,6 +162,25 @@ Status Version::Save(const std::string &path, const Version &version) {
   return Status::OK();
 }
 
+Status Version::validate_for_recovery() const {
+  if (!writing_segment_meta_ ||
+      !writing_segment_meta_->has_writing_forward_block()) {
+    return Status::InternalError("Missing writing segment or forward block");
+  }
+
+  const auto writing_id = w
```

**File**: `src/db/index/common/version_manager.h` (modified, +2/-0)
```diff
@@ -36,6 +36,8 @@ class Version {
 
   static Status Save(const std::string &path, const Version &version);
 
+  Status validate_for_recovery() const;
+
   // Scoped to the calling thread so a test cannot fail unrelated flushes.
   // Runs after the staged manifest file is created and before publication.
   inline static thread_local void (*before_save_for_test)() = nullptr;
```

**File**: `tests/db/collection_test.cc` (modified, +60/-0)
```diff
@@ -4502,6 +4502,66 @@ TEST_F(CollectionTest, Feature_Optimize_Superseded_Index_File_Removed) {
   }
 }
 
+TEST_F(CollectionTest, IncompleteManifestDoesNotRemoveSegments) {
+  ASSERT_NO_FATAL_FAILURE(create(make_schema()));
+  std::vector<Doc> docs{make_doc("saved", 42)};
+  ASSERT_NO_FATAL_FAILURE(expect_write(collection_->insert(docs), 1));
+  ASSERT_TRUE(collection_->flush().ok());
+  ASSERT_TRUE(collection_->close().ok());
+
+  auto manager = VersionManager::Recovery(col_path);
+  ASSERT_TRUE(manager.has_value());
+  auto version = manager.value()->get_current_version();
+  ASSERT_NE(version.writing_segment_meta(), nullptr);
+  const auto writing_id = version.writing_segment_meta()->id();
+  const auto next_id = version.next_segment_id();
+  const auto segment = FileHelper::MakeSegmentPath(col_path, writing_id);
+  const auto orphan = FileHelper::MakeTempSegmentPath(col_path, next_id);
+  ASSERT_TRUE(std::filesystem::create_directory(orphan));
+
+  // Keep the previous manifest to catch silent rollback.
+  const auto path =
+      FileHelper::MakeFilePath(col_path, FileID::MANIFEST_FILE, 2);
+  ASSERT_FALSE(std::filesystem::exists(path));
+  auto expect_rejected = [&] {
+    auto opened = Collection::Open(col_path, options_);
+    ASSERT_FALSE(opened.has_value());
+    EXPECT_EQ(opened.error().code(), StatusCode::INTERNAL_ERROR);
+    EXPECT_NE(opened.error().message().find("manifest"), std::string::npos);
+    EXPECT_TRUE(std::filesystem::is_directory(segment));
+    EXPECT_TRUE(std::filesystem::is_directory(orphan));
+  };
+
+  std::ofstream(path, std::ios::binary).close();
+  ASSERT_FALSE(VersionManager::Recovery(col_path).has_value());
+  ASSERT_NO_FATAL_FAILURE(expect_rejected());
+
+  for (const auto id : {writing_id, next_id, next_id + 1}) {
+    SCOPED_TRACE(id);
+    auto invalid = version;
+    const auto meta = std::make_shared<SegmentMeta>(id);
+    ASSERT_TRUE(invalid.add_persisted_segment_meta(meta).ok());
+    ASSERT_TRUE(Version::Save(path, invalid).ok());
+    ASSERT_NO_FATAL_FAILURE(expect_rejected());
+  }
+
+  version.set_next_segment_id(0);
+  ASSERT_TRUE(Version::Save(path, version).ok());
+  ASSERT_NO_FATAL_FAILURE(expect_rejected());
+  version.set_next_segment_id(next_id);
+  version.writing_segment_meta()->remove_writing_forward_block();
+  ASSERT_TRUE(Version::Save(path, version).ok());
+  ASSERT_NO_FATAL_FAILURE(expect_rejected());
+  version.reset_writing_segment_meta(nullptr);
+  ASSERT_TRUE(Version::Save(path, version).ok());
+  ASSERT_NO_FATAL_FAILURE(expect_rejected());
+
+  ASSERT_TRUE(FileHelper::RemoveFile(path));
+  ASSERT_NO_FATAL_FAILURE(reopen());
+  EXPECT_FALSE(std::filesystem::exists(orphan));
+  ASSERT_NO_FATAL_FAILURE(expect_value("saved", 42));
+}
+
 TEST_F(CollectionTest, Feature_Recovery_Orphan_Segment_Dirs_Removed) {
   namespace fs = std::filesystem;
   int doc_count = 1000;
```

**File**: `tests/db/index/common/version_manager_test.cc` (modified, +39/-0)
```diff
@@ -14,9 +14,11 @@
 
 #include "db/index/common/version_manager.h"
 #include <filesystem>
+#include <fstream>
 #include <memory>
 #include <gtest/gtest.h>
 #include "db/common/file_helper.h"
+#include "db/index/common/manifest_codec.h"
 #include "db/index/common/meta.h"
 #include "zvec/db/schema.h"
 
@@ -136,6 +138,7 @@ TEST_F(VersionManagerTest, VersionLoadSave) {
   // Load version
   Version loaded_version;
   EXPECT_TRUE(Version::Load(manifest_path, &loaded_version).ok());
+  EXPECT_TRUE(loaded_version.validate_for_recovery().ok());
 
   // Verify loaded version matches original
   EXPECT_EQ(loaded_version.schema().name(), "test_collection");
@@ -182,6 +185,39 @@ TEST_F(VersionManagerTest, VersionLoadSave) {
   EXPECT_EQ(loaded_version.id_map_path_suffix(), 100);
   EXPECT_EQ(loaded_version.delete_snapshot_path_suffix(), 200);
   EXPECT_EQ(loaded_version.next_segment_id(), 3);
+
+  Version replacement;
+  replacement.set_schema(CollectionSchema("replacement"));
+  ASSERT_TRUE(Version::Save(manifest_path, replacement).ok());
+  ASSERT_TRUE(Version::Load(manifest_path, &loaded_version).ok());
+  EXPECT_EQ(loaded_version.validate_for_recovery().code(),
+            StatusCode::INTERNAL_ERROR);
+  EXPECT_EQ(loaded_version.schema().name(), "replacement");
+  EXPECT_TRUE(loaded_version.persisted_segment_metas().empty());
+  EXPECT_EQ(loaded_version.writing_segment_meta(), nullptr);
+}
+
+TEST_F(VersionManagerTest, DuplicateSegmentIdsLeaveLoadedVersionUnchanged) {
+  ManifestData manifest;
+  manifest.schema = std::make_shared<CollectionSchema>("invalid");
+  auto segment = std::make_shared<SegmentMeta>(7);
+  manifest.persisted_segment_metas = {segment, segment};
+  std::string encoded;
+  ASSERT_TRUE(ManifestCodec::Encode(manifest, &encoded).ok());
+  const auto path = test_path_ + "/manifest";
+  std::ofstream file(path, std::ios::binary);
+  file << encoded;
+  file.close();
+  ASSERT_TRUE(file.good());
+
+  Version version;
+  version.set_schema(CollectionSchema("original"));
+  version.reset_writing_segment_meta(std::make_shared<SegmentMeta>(1));
+  ASSERT_FALSE(Version::Load(path, &version).ok());
+  EXPECT_EQ(version.schema().name(), "original");
+  EXPECT_TRUE(version.persisted_segment_metas().empty());
+  ASSERT_NE(version.writing_segment_meta(), nullptr);
+  EXPECT_EQ(version.writing_segment_meta()->id(), 1u);
 }
 
 // Test VersionManager creation and recovery
@@ -308,6 +344,9 @@ TEST_F(VersionManagerTest, ErrorConditions) {
 
   std::filesystem::create_directories(version_path);
 
+  EXPECT_EQ(Version::Save(version_path + "/manifest.0", Version{}).code(),
+            StatusCode::INVALID_ARGUMENT);
+
   // Create initial version
   Version initial_version;
   CollectionSchema schema;
```

---

### Incident Patch 3: `ecba4d82` (2026-12-29)
**Commit Message**: fix(db): use primary row counts for FTS merge offsets after add_column (#1058)

**File**: `src/db/index/common/meta.h` (modified, +14/-7)
```diff
@@ -22,6 +22,7 @@
 #include <set>
 #include <sstream>
 #include <vector>
+#include "db/common/constants.h"
 #include "db/common/utils.h"
 #include "db/index/common/type_helper.h"
 
@@ -314,16 +315,22 @@ class SegmentMeta {
   }
 
   uint32_t doc_count() const {
-    uint32_t count{0};
-    if (writing_forward_block_.has_value()) {
-      count = writing_forward_block_->doc_count();
-    }
+    // Column-only blocks from DDL store values for existing rows. Count the
+    // primary blocks, keeping the old sum for metadata without an ID column.
+    uint32_t scalar_count = 0;
+    uint32_t primary_count = 0;
+    bool has_primary = false;
     for (const auto &block : persisted_blocks_) {
-      if (block.type() == BlockType::SCALAR) {
-        count += block.doc_count();
+      if (block.type() != BlockType::SCALAR) continue;
+      scalar_count += block.doc_count();
+      if (block.contain_column(GLOBAL_DOC_ID)) {
+        has_primary = true;
+        primary_count += block.doc_count();
       }
     }
-    return count;
+    const auto writing_count =
+        writing_forward_block_ ? writing_forward_block_->doc_count() : 0;
+    return writing_count + (has_primary ? primary_count : scalar_count);
   }
 
   std::vector<BlockMeta> &persisted_blocks() {
```

**File**: `src/db/index/segment/segment.cc` (modified, +5/-3)
```diff
@@ -3546,9 +3546,10 @@ arrow::Result<TablePtr> SegmentImpl::fetch_perf(
 
   // Parallel to segment_doc_ids: each pair is (chunk_index, row_index_in_chunk)
   std::vector<std::pair<int64_t, int64_t>> chunk_row_indices_for_ids;
+  const auto row_count = segment_meta_->doc_count();
   for (const auto segment_doc_id : segment_doc_ids) {
     if (segment_doc_id < 0 ||
-        static_cast<uint64_t>(segment_doc_id) >= segment_meta_->doc_count()) {
+        static_cast<uint64_t>(segment_doc_id) >= row_count) {
       LOG_ERROR("Segment doc ID %d is out of bounds", segment_doc_id);
       return arrow::Status::IndexError("Segment doc ID out of bounds");
     }
@@ -5558,6 +5559,8 @@ SegmentImpl::build_persisted_read_state() const {
   next->num_rows = static_cast<int64_t>(doc_ids_.size());
   ForwardColumn::ChunkLayouts forward_layouts;
   std::map<std::vector<uint64_t>, size_t> layouts;
+  const auto fetch_row_count =
+      options_.read_only_ ? segment_meta_->doc_count() : 0;
   size_t fetchable = 0;
   for (size_t i = 0; i < fields.size(); ++i) {
     auto &column = next->columns[fields[i]->name()];
@@ -5574,8 +5577,7 @@ SegmentImpl::build_persisted_read_state() const {
     }
     if (!options_.read_only_ || !column.forward.ok() ||
         column.data->num_chunks() == 0 ||
-        static_cast<uint64_t>(column.data->length()) !=
-            segment_meta_->doc_count()) {
+        static_cast<uint64_t>(column.data->length()) != fetch_row_count) {
       continue;
     }
     std::vector<uint64_t> offsets{0};
```

**File**: `tests/db/collection_test.cc` (modified, +79/-0)
```diff
@@ -8909,6 +8909,85 @@ TEST_F(CollectionTest, Feature_NoVectorCollection_FtsLifecycle) {
   FileHelper::RemoveDirectory(col_path);
 }
 
+TEST_F(CollectionTest, FtsMergeUsesPrimaryRowCountAfterAddColumn) {
+  auto check_segment_count = [](uint32_t expected) {
+    auto manager = VersionManager::Recovery(col_path);
+    ASSERT_TRUE(manager.has_value()) << manager.error().message();
+    const auto segments =
+        (*manager)->get_current_version().persisted_segment_metas();
+    ASSERT_EQ(segments.size(), 1u);
+    EXPECT_EQ(segments.front()->doc_count(), expected);
+  };
+  CollectionSchema schema("fts_add_column");
+  ASSERT_TRUE(schema
+                  .add_field(std::make_shared<FieldSchema>(
+                      "content", DataType::STRING, false,
+                      std::make_shared<FtsIndexParams>()))
+                  .ok());
+  auto doc = [](const std::string &pk, const std::string &term) {
+    Doc d;
+    d.set_pk(pk);
+    d.set<std::string>("content", term);
+    return d;
+  };
+  for (bool mmap : {true, false}) {
+    SCOPED_TRACE(mmap);
+    for (bool purge : {false, true}) {
+      SCOPED_TRACE(purge);
+      options_.enable_mmap_ = mmap;
+      ASSERT_NO_FATAL_FAILURE(create(schema));
+      std::vector<Doc> head{doc("0", "head"), doc("1", "head"),
+                            doc("2", "head"), doc("3", "head")};
+      ASSERT_NO_FATAL_FAILURE(expect_write(collection_->insert(head), 4));
+      // add_column seals the first segment and writes four more column
+      // values for the same four rows.
+      auto extra =
+          std::make_shared<FieldSchema>("extra", DataType::INT32, true);
+      ASSERT_TRUE(collection_->add_column(extra, "", AddColumnOptions()).ok());
+      ASSERT_NO_FATAL_FAILURE(check_segment_count(4u));
+      std::vector<Doc> tail{doc("4", "tail"), doc("5", "tail")};
+      ASSERT_NO_FATAL_FAILURE(expect_write(collection_->insert(tail), 2));
+      if (purge) {
+        // Two of six rows exceed the 30% purge threshold.
+        ASSERT_NO_FATAL_FAILURE(
+            expect_write(collection_->delete_({"0", "2"}), 2));
+      }
+
+      auto check_hits = [&](const std::string &term,
+                            const std::set<std::string> &expected) {
+        SearchQuery query;
+        query.target_.field_name_ = "content";
+        FtsClause fts;
+        fts.query_string_ = term;
+        query.target_.clause_ = fts;
+        query.topk_ = 6;
+        auto result = collection_->query(query);
+        ASSERT_TRUE(result.has_value()) << result.error().message();
+        ASSERT_EQ(result->size(), expected.size());
+        std::set<std::string> hits;
+        for (const auto &hit : *result) hits.insert(hit->pk());
+        EXPECT_EQ(hits, expected);
+      };
+      auto check_results = [&] {
+        if (purge) {
+          ASSERT_NO_FATAL_FAILURE(check_hits("head", {"1", "3"}));
+        } else {
+          ASSERT_NO_FATAL_FAILURE(check_hits("head", {"0", "1", "2", "3"}));
+        }
+        ASSERT_NO_FATAL_FAILURE(check_hits("tail", {"4", "5"}));
+      };
+      ASSERT_NO_FATAL_FAILURE(check_results());
+      ASSERT_TRUE(collection_->optimize().ok());
+      ASSERT_NO_FATAL_FAILURE(check_segment_count(purge ? 4u : 6u));
+      ASSERT_NO_FATAL_FAILURE(check_results());
+      ASSERT_NO_FATAL_FAILURE(reopen());
+      ASSERT_NO_FATAL_FAILURE(check_results());
+      ASSERT_TRUE(collection_->destroy().ok());
+      collection_.reset();
+    }
+  }
+}
+
 TEST_F(CollectionTest, Feature_FtsOptimizeAcceptsGlobalDocIdGaps) {
   FileHelper::RemoveDirectory(col_path);
 
```

**File**: `tests/db/index/common/meta_test.cc` (modified, +32/-1)
```diff
@@ -14,6 +14,7 @@
 
 #include "db/index/common/meta.h"
 #include <gtest/gtest.h>
+#include "db/common/constants.h"
 
 using namespace zvec;
 
@@ -167,6 +168,36 @@ TEST(SegmentMetaTest, DocCountCalculation) {
   EXPECT_EQ(segment_meta.doc_count(), 75);
 }
 
+TEST(SegmentMetaTest, DocCountIgnoresColumnOnlyBlocks) {
+  SegmentMeta meta(1);
+  meta.add_persisted_block({1, BlockType::SCALAR, 0, 3, 4, {"extra"}});
+  meta.add_persisted_block(
+      {2, BlockType::SCALAR, 0, 3, 4, {USER_ID, GLOBAL_DOC_ID, "x"}});
+  meta.add_persisted_block(
+      {3, BlockType::SCALAR, 4, 5, 2, {GLOBAL_DOC_ID, USER_ID, "x"}});
+  meta.add_persisted_block({4, BlockType::SCALAR, 4, 5, 2, {"extra"}});
+  meta.add_persisted_block({5, BlockType::SCALAR, 0, 5, 6, {"another"}});
+  meta.set_writing_forward_block(
+      {6, BlockType::SCALAR, 6, 6, 1, {GLOBAL_DOC_ID}});
+
+  EXPECT_EQ(meta.doc_count(), 7u);
+}
+
+TEST(SegmentMetaTest, DocCountFallsBackOnlyWithoutPersistedPrimaryBlocks) {
+  SegmentMeta meta(1);
+  meta.add_persisted_block({1, BlockType::SCALAR, 0, 3, 4, {}});
+  meta.add_persisted_block({2, BlockType::SCALAR, 4, 5, 2, {}});
+  meta.add_persisted_block(
+      {3, BlockType::VECTOR_INDEX, 0, 5, 6, {GLOBAL_DOC_ID}});
+  meta.set_writing_forward_block(
+      {4, BlockType::SCALAR, 6, 6, 1, {GLOBAL_DOC_ID}});
+  EXPECT_EQ(meta.doc_count(), 7u);
+
+  // A zero-row primary block still identifies the persisted row layout.
+  meta.add_persisted_block({5, BlockType::SCALAR, 0, 0, 0, {GLOBAL_DOC_ID}});
+  EXPECT_EQ(meta.doc_count(), 1u);
+}
+
 TEST(SegmentMetaTest, IndexedVectorFieldsOperations) {
   SegmentMeta segment_meta(1);
 
@@ -249,4 +280,4 @@ TEST(SegmentMetaTest, EqualityOperators) {
 
   EXPECT_FALSE(segment1 == segment2);
   EXPECT_TRUE(segment1 != segment2);
-}
\ No newline at end of file
+}
```

#### Recent Merged Pull Requests:
- **PR #1059** (closed): fix(db): preserve legacy numeric columns named _zvec_uid_ (@luoxiaojian)
- **PR #1058** (2026-12-29): fix(db): use primary row counts for FTS merge offsets after add_column (@luoxiaojian)
- **PR #1055** (2026-12-28): fix(db): sync manifests before rename and validate them before cleanup (@zhourrr)
- **PR #1052** (2026-12-29): fix(index): record the thread-local context slot atomically on first use (@iaojnh)
- **PR #1051** (closed): feat(diskann): page buffered builds and bound graph read workspaces (@iaojnh)
- **PR #1045** (closed): fix(manifest): durable publish, retain generations and recover previous manifest (@dorynkov)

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

## X. index): record the thread-local context slot atomically on first use

**RULE**:
When implementing operations in `src/core/interface/index.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `47965f5e`: index): record the thread-local context slot atomically on first use. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/core/interface/index.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
  return acquire_context() != nullptr;
  const size_t slot = (magic_enum::enum_integer(param_.index_type) - 1) * 2 +
                      static_cast<size_t>(is_sparse_);
  // Mark the slot on first use, not when a reader opens. A shared refine
  // index can be queried concurrently, but its slot is constant.
  if (context_index_.load(std::memory_order_relaxed) != slot)
    context_index_.store(slot, std::memory_order_relaxed);
  auto &context = context_list[slot];
  if (!context) {
    context = streamer_->create_context();
    if (!context) LOG_ERROR("Failed to create context");
  }
  return context;
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  context_index_ = (magic_enum::enum_integer(param_.index_type) - 1) * 2 +
                   static_cast<size_t>(is_sparse_);
  if (context_list[context_index_] == nullptr) {
    if ((context_list[context_index_] = streamer_->create_context()) ==
        nullptr) {
      LOG_ERROR("Failed to create context");
      return false;
    }
  }
  return true;
  init_context();
  return context_list[context_index_];
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `47965f5e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
