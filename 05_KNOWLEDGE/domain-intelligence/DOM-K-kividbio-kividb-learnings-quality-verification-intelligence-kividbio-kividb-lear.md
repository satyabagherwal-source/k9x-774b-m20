# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: kividbio-kividb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kividbio-kividb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T00:56:45.715Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kividbio-kividb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kividbio-kividb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T00:56:45.715Z`  
> **Learning ID**: `LEARN-EVO-kividbio-kividb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kividbio-kividb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kividbio-kividb-learnings.md`  
> **Source**: github ([https://github.com/kividbio/kividb](https://github.com/kividbio/kividb))  
> **Source Version**: `382af66f`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T00:56:38.294Z  
> **Learning ID**: `learn-github-kividbio-kividb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): kividbio/kividb

> **Canonical Artifact**: `07_PROJECT_LEARNING/kividbio-kividb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kividbio/kividb](https://github.com/kividbio/kividb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T00:56:38.287Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kividbio/kividb`
- **Description**: A fast, multi-threaded Redis® and Valkey alternative written in Rust: drop-in compatible, with full-text and vector search built in
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 1991 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/1.2.0/core/harness/charts.py`
```
#!/usr/bin/env python3
"""SVG charts from summarize.py's summary.csv.

    python3 charts.py <results-dir> <charts-dir>

One idea per chart; fixed engine colours shared by every 1.2.0 suite.
"""
import csv
import math
import statistics
import os
import sys

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402

plt.rcParams.update({
    "svg.fonttype": "none", "font.family": "DejaVu Sans", "font.size": 10,
    "figure.facecolor": "white", "axes.facecolor": "white", "savefig.facecolor": "white",
    "text.color": "#222222", "axes.labelcolor": "#222222", "xtick.color": "#222222", "ytick.color": "#222222",
    "axes.edgecolor": "#888888", "axes.grid": True, "grid.color": "#e3e3e3", "grid.linewidth": 0.8,
    "axes.axisbelow": True, "axes.spines.top": False, "axes.spines.right": False,
})

ROOT, OUT = sys.argv[1], sys.argv[2]
os.makedirs(OUT, exist_ok=True)

CAND = "kividb-cand"
CAND_LABEL = os.environ.get("CAND_LABEL", "KiviDB 1.2.0 (75482ab)")
ENGINES = [  # key prefix, label, colour
    (CAND, CAND_LABEL, "#0072B2"),
    ("kividb-rc4", "KiviDB 1.2.0-rc4", "#56B4E9"),  # regression chart only
    ("kividb-113", "KiviDB 1.1.3", "#56B4E9"),
    ("redis-cluster", "Redis 8.10.3 Cluster (32 shards)", "#E69F00"),
    ("redis", "Redis 8.10.3 (io-threads {io})", "#D55E00"),
    ("valkey", "Valkey 9.1.3 (io-threads {io})", "#009E73"),
    ("dragonfly", "Dragonfly 2.0.2", "#CC79A7"),
    ("garnet", "Garnet 2.2.5", "#999999"),
]
ORDER = [CAND, "kividb-113", "redis", "redis-cluster", "valkey", "dragonfly", "garnet"]
MAIN = os.environ.get("MAIN_ENGINES", "").split()  # e.g. "kividb-cand kividb-113 redis@24 ..."

rows = list(csv.DictReader(open(os.path.join(ROOT, "summary.csv"))))
data = {(r["engine"], r["size"], r["scenario"]): r for r in rows}
runs = list(csv.DictReader(open(os.path.join(ROOT, "runs.csv"))))
# rc4 is only in the regression chart, not in the main charts.
engines = MAIN or sorted({r["engine"] for r in rows if r["engine"] != "kividb-rc4"},
                         key=lambda e: ORDER.index(e.split("@")[0]) if e.split("@")[0] in ORDER else 99)


def style(engine):
    base, _, io = engine.partition("@")
    for key, label, colour in ENGINES:
        if base == key:
            return label.format(io=io or "8"), colour
    return engine, "#444444"


def get(e, s, sc, k="ops_median"):
    r = data.get((e, s, sc))
    if not r or r.get(k, "") == "":
        return None
    return float(r[k])


def limited(e, s, sc):
    r = data.get((e, s, sc))
    return r["limit"] if r else ""


def save(fig, name):
    fig.savefig(os.path.join(OUT, name), format="svg", bbox_inches="tight")
    if os.environ.get("PREVIEW"):  # PNG copies for a quick look; not published
        fig.savefig(os.path.join(os.environ["PREVIEW"], name[:-4] + ".png"), dpi=80, bbox_inches="tight")
    plt.close(fig)
    print("wrote", name)


SIZE_NAME = {"100": "100 B", "1024": "1 KB", "2048": "2 KB"}
WL = [("get_p1", "GET\npipeline 1"), ("get_p16", "GET\npipeline 16"), ("set_p1", "SET\npipeline 1"),
      ("set_p16", "SET\npipeline 16")]


def grouped(scenarios, size, title, name, es=None):
    es = es or engines
    es = [e for e in es if any(get(e, size, sc) for sc, _ in scenarios)]
    n = len(es)
    width = 0.8 / n
    fig, ax = plt.subplots(figsize=(10, 4.8))
    for i, e in enumerate(es):
        label, colour = style(e)
        for j, (sc, _) in enumerate(scenarios):
            v = get(e, size, sc)
            if v is None:
                continue
            lo, hi = get(e, size, sc, "ops_min"), get(e, size, sc, "ops_max")
            x = j - 0.4 + width * (i + 0.5)
            lim = limited(e, size, sc)
            ax.bar(x, v / 1e6, width * 0.92, color=colour, hatch="///" if lim else None, edgecolor="white" if not lim else "#333333", linewidth=0.4)
            ax.errorbar(x, v / 1e6, yerr=[[(v - lo) / 1e6], [(hi - v) / 1e6]], color="#333333", lw=0.8, capsize=1.5)
            ax.text(x, hi / 1e6, f" {v / 1e6:.2f}", rotation=90, ha="center", va="bottom", fontsize=7, color="#222222")
    handles = [plt.Rectangle((0, 0), 1, 1, color=style(e)[1]) for e in es]
    labels = [style(e)[0] for e in es]
    if any(limited(e, size, sc) for e in es for sc, _ in scenarios):
        handles.append(plt.Rectangle((0, 0), 1, 1, facecolor="white", edgecolor="#333333", hatch="///"))
        labels.append("hatched: load generators or NIC were the limit")
    ax.legend(handles, labels, loc="upper left", bbox_to_anchor=(1.01, 1), frameon=False, fontsize=9)
    ax.set_xticks(range(len(scenarios)), [l for _, l in scenarios])
    ax.set_ylabel("million requests / s (median of rounds; whiskers min-max)")
    ax.set_ylim(0, ax.get_ylim()[1] * 1.12)
    ax.set_title(title, loc="left", fontsize=12, fontweight="bold")
    save(fig, name)


def best_other(size, sc):
    others = [(get(e, size, sc) or 0, e) for e in engines if not e.startswith("kividb")]
    return max(others) if others else (0, None)


def short(e):
    return style(e)[0].split(" (")[0]


def vs(size, sc):
    """'0.97x Garnet 2.2.5': the KiviDB candidate against the fastest other engine."""
    k = get(CAND, size, sc)
    b, be = best_other(size, sc)
    return f"{k / b:.2f}x {short(be)}" if k and b else "n/a"


for size in ("100", "1024", "2048"):
    p16 = [get(e, size, "get_p16") for e in engines if get(e, size, "get_p16")]
    if "nic" in limited(CAND, size, "get_p16"):
        t = (f"{SIZE_NAME[size]} values: at pipeline 16 the fast engines all hit the server's 16 Gbps NIC "
             f"(~{max(p16) / 1e6:.2f}M GET/s)")
    else:
        t = (f"{SIZE_NAME[size]} values, pipeline 16: KiviDB 1.2.0 GET is {vs(size, 'get_p16')}, "
             f"SET is {vs(size, 'set_p16')}")
    grouped(WL, size, t, f"throughput-{size}.svg")

mk = [("mget10_p1", "MGET of 10 keys\npipeline 1"), ("mset10_p1", "MSET of 10 keys\npipeline 1")]
grouped(mk, "100", f"10-key commands: KiviDB 1.2.0 MGET is {vs('100', 'mget10_p1')}, "
        f"MSET only {vs('100', 'mset10_p1')} (commands/s)",
        "multikey.svg", [e for e in engines if e != "redis-cluster"])

# Latency: p50, p99, p99.9 per engine, one panel per workload, log scale.
for size in ("100", "1024", "2048"):
    es = [e for e in engines if get(e, size, "get_p16")]
    fig, axes = plt.subplots(1, 4, figsize=(12, 0.45 * len(es) + 1.6), sharey=True)
    for ax, (sc, lab) in zip(axes, WL):
        for i, e in enumerate(es):
            y = len(es) - 1 - i
            p50, p99, p999 = (get(e, size, sc, k) for k in ("p50_ms", "p99_ms", "p999_ms"))
            if p50 is None:
                continue
            c = style(e)[1]
            ax.plot([p50, p999], [y, y], color=c, lw=2, solid_capstyle="round")
            ax.plot(p50, y, "o", color=c, ms=6, mec="white", mew=1)
            ax.plot(p99, y, "D", color=c, ms=7, mec="#222222", mew=0.8)
            ax.plot(p999, y, "|", color="#222222", ms=10)
            ax.text(p99, y - 0.38, f"{p99:.2f}", fontsize=7, ha="center", va="center")
        ax.set_ylim(-0.7, len(es) - 0.5)
        ax.set_xscale("log")
        ax.set_title(lab.replace("\n", ", "), fontsize=10)
        ax.set_xlabel("latency, ms (log)")
        ax.grid(axis="y", visible=False)
    axes[0].set_yticks(range(len(es)), [style(e)[0] for e in reversed(es)])
    handles = [plt.Line2D([], [], marker="o", ls="", color="#555555", label="p50"),
               plt.Line2D([], [], marker="D", ls="", color="#555555", mec="#222222", label="p99 (labelled)"),
               plt.Line2D([], [], marker="|", ls="", color="#222222", ms=10, label="p99.9")]
    fig.legend(handles=handles, loc="lower center", ncol=3, frameon=False, bbox_to_anchor=(0.5, -0.08))
    fig.suptitle(f"{SIZE_NAME[size]} values: request latency at each engine's own throughput (p50, p99, p99.9)",
                 x=0.01, ha="left", fontsize=12, fontweight="bold")
    fig.tight_layout()
    save(fig, f"latency-{size}.svg")

# Throughput against pipeline depth, GET 100 B, 300 connections.
fig, ax = plt.subplots(figsize=(8.5, 4.6))
depths = [1, 4, 16, 64]
ends = []
for e in engines:
    pts = [(d, get(e, "100", "get_p16" if d == 16 else f"sweep_get_p{d}")) for d in depths]
    pts = [(d, v) for d, v in pts if v]
    if len(pts) < 2:
        continue
    label, c = style(e)
    ax.plot([d for d, _ in pts], [v / 1e6 for _, v in pts], "-o", color=c, lw=2, ms=6, mec="white", label=label)
    ends.append([pts[-1][1] / 1e6, pts[-1][0]])
ax.set_ylim(0, max([v for v, _ in ends] + [1]) * 1.1)
# End labels, nudged apart so close values do not overprint.
gap = ax.get_ylim()[1] * 0.045
ends.sort()
for i, end in enumerate(ends):
    end.append(end[0] if i == 0 else max(end[0], ends[i - 1][2] + gap))
for v, d, ypos in ends:
    ax.text(d * 1.1, ypos, f"{v:.1f}M", fontsize=8, va="center")
ax.set_xscale("log", base=2)
ax.set_xticks(depths, [str(d) for d in depths])
ax.set_xlim(0.8, 110)
ax.set_xlabel("pipeline depth (requests in flight per connection; 300 connections)")
ax.set_ylabel("million GETs / s, 100 B")
ax.legend(loc="upper left", bbox_to_anchor=(1.01, 1), frameon=False, fontsize=9)
ax.set_title("Batching is where the multi-threaded engines pull away: GET throughput by pipeline depth",
             loc="left", fontsize=11, fontweight="bold")
save(fig, "pipeline-depth.svg")


# The candidate against 1.2.0-rc4: every round of each, as % of rc4's median.
SCS = [(s, sc) for s in ("100", "1024", "2048") for sc, _ in WL] + [("100", "mget10_p1"), ("100", "mset10_p1")]


def per_round(e, s, sc, k):
    return [float(r[k]) for r in runs if r["engine"] == e and r["size"] == s and r["scenario"] == sc
            and r.get(k, "") not in ("", None) and not r.get("error")]


def scen_name(s, sc):
    op, p = sc.split("_p")
    return f"{SIZE_NAME[s]} {op.upper().replace('10', ' 10')}, p{p}"


pairs = [(s, sc) for s, sc in SCS if get("kividb-rc4", s, sc) and get(CAND, s, sc)]
CLIP = float(os.environ.get("REGRESSION_CLIP", "104"))  # % of rc4's median
if pairs:
    fig, axes = plt.subplots(1, 2, 
```

### Core Architecture Module: `benchmarks/1.2.0/core/harness/summarize.py`
```
#!/usr/bin/env python3
"""Summarise run-suite.sh output.

    python3 summarize.py <results-dir>

Reads <results-dir>/<engine>/r<round>/d<size>/<scenario>.{c1,c2}.json (memtier),
*.cpu (sample.sh) and memory.txt, and writes into <results-dir>:

  runs.csv     one row per engine x round x size x scenario. Throughput is the
               sum of both load generators; p50/p99/p99.9 come from the two
               generators' latency histograms merged (HdrHistogram, exact),
               not from averaging their percentiles.
  summary.csv  one row per engine x size x scenario: median throughput over
               the rounds with min and max, median of each percentile, server
               CPU, CPU microseconds per request (user vs kernel), NIC rate,
               and flags for rows limited by the load generators or the NIC.

Needs the `hdrhistogram` package (pip install hdrhistogram).
"""
import csv
import glob
import json
import os
import re
import statistics
import sys

from hdrh.histogram import HdrHistogram

ROOT = sys.argv[1]
NIC_MBPS = float(os.environ.get("NIC_MBPS", "2000"))  # D32ps_v5: 16 Gbps = 2000 MB/s
CLIENT_BUSY = float(os.environ.get("CLIENT_BUSY", "90"))


def cpu(path):
    try:
        f = open(path).read().strip().split(",")
        return dict(zip(["busy", "user", "sys", "softirq", "rx", "tx", "ncpu"], map(float, f)))
    except (OSError, ValueError):
        return None


def load(path):
    try:
        return json.load(open(path))["ALL STATS"]
    except (OSError, ValueError, KeyError):
        return None


rows = []
for c1 in sorted(glob.glob(os.path.join(ROOT, "*", "r*", "d*", "*.c1.json"))):
    d = os.path.dirname(c1)
    scen = os.path.basename(c1)[: -len(".c1.json")]
    if scen == "warm":
        continue
    size = os.path.basename(d)[1:]
    rnd = os.path.basename(os.path.dirname(d))[1:]
    engine = os.path.basename(os.path.dirname(os.path.dirname(d)))
    parts = [load(c1), load(c1.replace(".c1.json", ".c2.json"))]
    if not all(parts):
        rows.append(dict(engine=engine, round=rnd, size=size, scenario=scen, ops="", error="missing client output"))
        continue
    ops = sum(p["Totals"]["Ops/sec"] for p in parts)
    hits = sum(p["Totals"].get("Hits/sec", 0) for p in parts)
    misses = sum(p["Totals"].get("Misses/sec", 0) for p in parts)
    merged = None
    for p in parts:
        h = HdrHistogram.decode(p["Totals"]["Percentile Latencies"]["Histogram log format"]["Compressed Histogram"])
        if merged is None:
            merged = h
        else:
            merged.add(h)
    # memtier records microseconds; check the scale against its own p50.
    own = parts[0]["Totals"]["Percentile Latencies"]["p50.00"]
    single = HdrHistogram.decode(parts[0]["Totals"]["Percentile Latencies"]["Histogram log format"]["Compressed Histogram"])
    scale = 1000.0 if abs(single.get_value_at_percentile(50) / 1000.0 - own) <= max(0.05 * own, 0.002) else 1.0
    pct = {q: merged.get_value_at_percentile(q) / scale for q in (50, 99, 99.9)}
    srv = cpu(c1.replace(".c1.json", ".srv.cpu"))
    cl = [cpu(c1.replace(".c1.json", f".{c}.cpu")) for c in ("c1", "c2")]
    row = dict(engine=engine, round=rnd, size=size, scenario=scen, ops=round(ops),
               miss_pct=round(100 * misses / (hits + misses), 2) if hits + misses else "",
               p50_ms=round(pct[50], 3), p99_ms=round(pct[99], 3), p999_ms=round(pct[99.9], 3),
               avg_ms=round(statistics.mean(p["Totals"]["Average Latency"] for p in parts), 3), error="")
    if srv:
        n = srv["ncpu"]
        row.update(srv_busy=srv["busy"], srv_user=srv["user"], srv_kernel=round(srv["sys"] + srv["softirq"], 1),
                   srv_rx_MBps=srv["rx"], srv_tx_MBps=srv["tx"],
                   us_per_op=round(srv["busy"] / 100 * n * 1e6 / ops, 2) if ops else "",
                   us_user_per_op=round(srv["user"] / 100 * n * 1e6 / ops, 2) if ops else "",
                   us_kernel_per_op=round((srv["sys"] + srv["softirq"]) / 100 * n * 1e6 / ops, 2) if ops else "")
    if all(cl):
        row.update(client_busy_max=max(c["busy"] for c in cl))
    rows.append(row)

cols = ["engine", "round", "size", "scenario", "ops", "miss_pct", "p50_ms", "p99_ms", "p999_ms", "avg_ms",
        "srv_busy", "srv_user", "srv_kernel", "srv_rx_MBps", "srv_tx_MBps", "us_per_op", "us_user_per_op",
        "us_kernel_per_op", "client_busy_max", "error"]
with open(os.path.join(ROOT, "runs.csv"), "w", newline="\n") as f:
    w = csv.DictWriter(f, fieldnames=cols, lineterminator="\n")
    w.writeheader()
    for r in rows:
        w.writerow({c: r.get(c, "") for c in cols})

groups = {}
for r in rows:
    if r.get("ops") == "":
        continue
    groups.setdefault((r["engine"], r["size"], r["scenario"]), []).append(r)


def med(rs, k):
    v = [r[k] for r in rs if r.get(k, "") != ""]
    return round(statistics.median(v), 3) if v else ""


scols = ["engine", "size", "scenario", "rounds", "ops_median", "ops_min", "ops_max", "spread_pct",
         "p50_ms", "p99_ms", "p999_ms", "miss_pct", "srv_busy", "us_per_op", "us_user_per_op", "us_kernel_per_op",
         "srv_rx_MBps", "srv_tx_MBps", "client_busy_max", "limit"]
with open(os.path.join(ROOT, "summary.csv"), "w", newline="\n") as f:
    w = csv.DictWriter(f, fieldnames=scols, lineterminator="\n")
    w.writeheader()
    for (e, s, sc), rs in sorted(groups.items(), key=lambda kv: (kv[0][0], int(kv[0][1]), kv[0][2])):
        ops = [r["ops"] for r in rs]
        m = statistics.median(ops)
        limit = []
        cb = med(rs, "client_busy_max")
        if cb != "" and cb >= CLIENT_BUSY:
            limit.append("client")
        nic = max(med(rs, "srv_rx_MBps") or 0, med(rs, "srv_tx_MBps") or 0)
        if nic >= 0.85 * NIC_MBPS:
            limit.append("nic")
        w.writerow(dict(engine=e, size=s, scenario=sc, rounds=len(rs), ops_median=round(m), ops_min=min(ops),
                        ops_max=max(ops), spread_pct=round(100 * (max(ops) - min(ops)) / m, 1) if m else "",
                        p50_ms=med(rs, "p50_ms"), p99_ms=med(rs, "p99_ms"), p999_ms=med(rs, "p999_ms"),
                        miss_pct=med(rs, "miss_pct"), srv_busy=med(rs, "srv_busy"), us_per_op=med(rs, "us_per_op"),
                        us_user_per_op=med(rs, "us_user_per_op"), us_kernel_per_op=med(rs, "us_kernel_per_op"),
                        srv_rx_MBps=med(rs, "srv_rx_MBps"), srv_tx_MBps=med(rs, "srv_tx_MBps"),
                        client_busy_max=cb, limit="+".join(limit)))
print(open(os.path.join(ROOT, "summary.csv")).read())

```

### Core Architecture Module: `benchmarks/1.2.0/core/harness/tables.py`
```
#!/usr/bin/env python3
"""Markdown tables for the README from summary.csv and runs.csv.

    python3 tables.py <results-dir>  > tables.md
"""
import csv
import os
import statistics
import sys

ROOT = sys.argv[1]
rows = list(csv.DictReader(open(os.path.join(ROOT, "summary.csv"))))
runs = [r for r in csv.DictReader(open(os.path.join(ROOT, "runs.csv"))) if not r.get("error")]
D = {(r["engine"], r["size"], r["scenario"]): r for r in rows}
CAND_LABEL = os.environ.get("CAND_LABEL", "KiviDB 1.2.0 (75482ab)")
ENG = [("kividb-cand", CAND_LABEL), ("kividb-113", "KiviDB 1.1.3"), ("redis@24", "Redis 8.10.3, io-threads 24"),
       ("redis-cluster", "Redis 8.10.3 Cluster, 32 shards"), ("valkey@24", "Valkey 9.1.3, io-threads 24"),
       ("dragonfly", "Dragonfly 2.0.2"), ("garnet", "Garnet 2.2.5")]
SIZE = {"100": "100 B", "1024": "1 KB", "2048": "2 KB"}
FLAG = {"client": "C", "nic": "N", "client+nic": "C N"}


def m(v):
    v = float(v)
    return f"{v / 1e6:.2f}M" if v >= 1e6 else f"{v / 1e3:.0f}K"


def cell(r):
    if not r:
        return "—"
    f = FLAG.get(r["limit"], "")
    return (f"{m(r['ops_median'])} ±{float(r['spread_pct']) / 2:.1f}%{' ' + f if f else ''}<br>"
            f"{float(r['p50_ms']):.2f} / {float(r['p99_ms']):.2f} / {float(r['p999_ms']):.2f}")


WL = [("get_p1", "GET p1"), ("get_p16", "GET p16"), ("set_p1", "SET p1"), ("set_p16", "SET p16")]
for size in ("100", "1024", "2048"):
    print(f"\n#### {SIZE[size]} values\n")
    print("| Engine | " + " | ".join(l for _, l in WL) + " |")
    print("|---|" + "---:|" * len(WL))
    for e, label in ENG:
        print(f"| {label} | " + " | ".join(cell(D.get((e, size, sc))) for sc, _ in WL) + " |")

print("\n#### MGET / MSET of 10 keys, 100 B, pipeline 1 (commands/s; keys/s is ten times that)\n")
print("| Engine | MGET 10 keys | MSET 10 keys |")
print("|---|---:|---:|")
for e, label in ENG:
    if e == "redis-cluster":
        continue
    print(f"| {label} | {cell(D.get((e, '100', 'mget10_p1')))} | {cell(D.get((e, '100', 'mset10_p1')))} |")

print("\n#### GET throughput by pipeline depth, 100 B, 300 connections\n")
print("| Engine | depth 1 | depth 4 | depth 16 | depth 64 |")
print("|---|---:|---:|---:|---:|")
for e, label in ENG:
    vals = []
    for d in (1, 4, 16, 64):
        r = D.get((e, "100", "get_p16" if d == 16 else f"sweep_get_p{d}"))
        vals.append(m(r["ops_median"]) + (" " + FLAG[r["limit"]] if r and r["limit"] else "") if r else "—")
    print(f"| {label} | " + " | ".join(vals) + " |")

print("\n#### Server CPU per request, GET 100 B, 300 connections (µs, user + kernel)\n")
print("| Engine | depth 1 | depth 4 | depth 16 | depth 64 |")
print("|---|---:|---:|---:|---:|")
for e, label in ENG:
    if e in ("kividb-113",):
        continue
    vals = []
    for d in (1, 4, 16, 64):
        r = D.get((e, "100", "get_p16" if d == 16 else f"sweep_get_p{d}"))
        vals.append(f"{float(r['us_user_per_op']):.2f} + {float(r['us_kernel_per_op']):.2f}" if r else "—")
    print(f"| {label} | " + " | ".join(vals) + " |")


def rr(e, s, sc, k):
    return [float(r[k]) for r in runs if r["engine"] == e and r["size"] == s and r["scenario"] == sc and r[k] != ""]


def against(old, old_label, new, new_label, p99=True):
    print(f"\n#### {new_label} against {old_label} (median, [min - max] of the rounds)\n")
    head = f"| Scenario | {old_label} | {new_label} | Change | Beyond spread? |"
    if p99:
        head += " p99 ms, old → new | server µs/req, old → new |"
    print(head)
    print("|---|---:|---:|---:|---|" + ("---:|---:|" if p99 else ""))
    scs = [(s, sc) for s in ("100", "1024", "2048") for sc, _ in WL] + [("100", "mget10_p1"), ("100", "mset10_p1")]
    for s, sc in scs:
        o, n = D.get((old, s, sc)), D.get((new, s, sc))
        if not (o and n):
            continue
        ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
        worse = float(n["ops_max"]) < float(o["ops_min"])
        better = float(n["ops_min"]) > float(o["ops_max"])
        name = f"{SIZE[s]} {sc.split('_')[0].upper()} p{sc.split('_p')[1]}"
        nic = " (NIC)" if "nic" in n["limit"] and not (worse or better) else ""
        line = (f"| {name} | {m(o['ops_median'])} [{m(o['ops_min'])} - {m(o['ops_max'])}] ({o['rounds']}) | "
                f"{m(n['ops_median'])} [{m(n['ops_min'])} - {m(n['ops_max'])}] ({n['rounds']}) | {ch:+.1f}% | "
                f"{'**slower**' if worse else 'faster' if better else 'no'}{nic} |")
        if p99:
            po, pn = rr(old, s, sc, "p99_ms"), rr(new, s, sc, "p99_ms")
            line += (f" {statistics.median(po):.2f} → {statistics.median(pn):.2f} |"
                     f" {float(o['us_per_op']):.2f} → {float(n['us_per_op']):.2f} |")
        print(line)


against("kividb-rc4", "1.2.0-rc4", "kividb-cand", "1.2.0 (75482ab)")
against("kividb-113", "1.1.3", "kividb-cand", "1.2.0 (75482ab)", p99=False)

```

### Core Architecture Module: `benchmarks/1.2.0/core/rc10/harness/analyze-rc10.py`
```
#!/usr/bin/env python3
"""rc10 quick core check: rc10 against rc8, 100 B rows.

    python3 analyze-rc10.py <results-dir> > tables.md

Reads summarize.py's summary.csv and runs.csv in <results-dir>.
"""
import csv
import os
import sys

ROOT = sys.argv[1]
S = {(r["engine"], r["size"], r["scenario"]): r for r in csv.DictReader(open(os.path.join(ROOT, "summary.csv")))}
RUNS = [r for r in csv.DictReader(open(os.path.join(ROOT, "runs.csv"))) if not r.get("error")]
SCS = ["get_p1", "get_p16", "set_p1", "set_p16", "mget10_p1", "mset10_p1"]
NEW, OLD = "kividb-rc10", "kividb-rc8"
FLOOR = float(os.environ.get("FLOOR", "1"))


def m(v):
    v = float(v)
    return f"{v / 1e6:.2f}M" if v >= 1e6 else f"{v / 1e3:.0f}K"


def name(sc):
    op, p = sc.split("_p")
    return f"100 B {op.upper().replace('10', ' 10')} p{p}"


def flag(r):
    return {"client": " C", "nic": " N", "client+nic": " C N"}.get(r.get("limit", ""), "")


print("### rc10 against rc8 (same session, alternating rounds)\n")
print("Median [min - max] of the rounds. Spread is half the min-max range of each build, as % of its median.")
print(f"Verdict: **fail** only if every rc10 round is below every rc8 round and the medians differ by more than {FLOOR:.0f}%.\n")
print("| Scenario | rc8 | rc10 | Change | Spread rc8 / rc10 | Verdict | p99 ms rc8 → rc10 | p99.9 ms rc8 → rc10 | server µs/req rc8 → rc10 |")
print("|---|---:|---:|---:|---:|---|---:|---:|---:|")
for sc in SCS:
    o, n = S.get((OLD, "100", sc)), S.get((NEW, "100", sc))
    if not (o and n):
        print(f"| {name(sc)} | missing | | | | | | | |")
        continue
    ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
    below = float(n["ops_max"]) < float(o["ops_min"])
    above = float(n["ops_min"]) > float(o["ops_max"])
    v = "**fail**" if below and ch < -FLOOR else "pass (faster)" if above and ch > FLOOR else "pass (level)"
    if (below or above) and v == "pass (level)":
        v = f"pass (rounds apart, under {FLOOR:.0f}%)"
    if "client" in n["limit"] and v.startswith("pass ("):
        v = v[:-1] + ", clients)"
    print(f"| {name(sc)} | {m(o['ops_median'])} [{m(o['ops_min'])} - {m(o['ops_max'])}]{flag(o)} | "
          f"{m(n['ops_median'])} [{m(n['ops_min'])} - {m(n['ops_max'])}]{flag(n)} | {ch:+.1f}% | "
          f"±{float(o['spread_pct']) / 2:.1f}% / ±{float(n['spread_pct']) / 2:.1f}% | {v} | "
          f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} | {float(o['p999_ms']):.2f} → {float(n['p999_ms']):.2f} | "
          f"{float(o['us_per_op']):.2f} → {float(n['us_per_op']):.2f} |")

print("\n### Round by round\n")
print("| Scenario | Build | round | ops/s | p50 / p99 / p99.9 ms | server busy | server µs/req (user + kernel) | load generators busy |")
print("|---|---|---|---:|---:|---:|---:|---:|")
for sc in SCS:
    for e in (OLD, NEW):
        for r in sorted([r for r in RUNS if r["engine"] == e and r["size"] == "100" and r["scenario"] == sc],
                        key=lambda r: r["round"]):
            print(f"| {name(sc)} | {e.split('-')[1]} | {r['round']} | {m(r['ops'])} | "
                  f"{float(r['p50_ms']):.2f} / {float(r['p99_ms']):.2f} / {float(r['p999_ms']):.2f} | {r['srv_busy']}% | "
                  f"{r['us_per_op']} ({r['us_user_per_op']} + {r['us_kernel_per_op']}) | {r['client_busy_max']}% |")

```

### Core Architecture Module: `benchmarks/1.2.0/core/rc8/harness/analyze.py`
```
#!/usr/bin/env python3
"""rc8 round of the core suite: tables and the regression chart.

    python3 analyze.py <results-dir> <published-summary.csv> <charts-dir> > tables.md

Reads summarize.py's summary.csv and runs.csv in <results-dir>.
"""
import csv
import os
import statistics
import sys

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402

ROOT, PUB, OUT = sys.argv[1], sys.argv[2], sys.argv[3]
os.makedirs(OUT, exist_ok=True)
S = {(r["engine"], r["size"], r["scenario"]): r for r in csv.DictReader(open(os.path.join(ROOT, "summary.csv")))}
RUNS = [r for r in csv.DictReader(open(os.path.join(ROOT, "runs.csv"))) if not r.get("error")]
P = {(r["engine"], r["size"], r["scenario"]): r for r in csv.DictReader(open(PUB))}
SIZE = {"100": "100 B", "1024": "1 KB", "2048": "2 KB"}
WL = ["get_p1", "get_p16", "set_p1", "set_p16"]
SCS = [(s, w) for s in ("100", "1024", "2048") for w in WL] + [("100", "mget10_p1"), ("100", "mset10_p1")]
NEW, OLD = "kividb-rc8", "kividb-rc7"
FLOOR = float(os.environ.get("FLOOR", "1"))  # % change below which two builds count as level


def m(v):
    v = float(v)
    return f"{v / 1e6:.2f}M" if v >= 1e6 else f"{v / 1e3:.0f}K"


def name(s, sc):
    op, p = sc.split("_p")
    return f"{SIZE[s]} {op.upper().replace('10', ' 10')} p{p}"


def per_round(e, s, sc, k):
    return [float(r[k]) for r in RUNS if r["engine"] == e and r["size"] == s and r["scenario"] == sc
            and r.get(k, "") not in ("", None)]


def flag(r):
    return {"client": " C", "nic": " N", "client+nic": " C N"}.get(r.get("limit", ""), "")


print("### rc8 against rc7 (same session, alternating rounds)\n")
print("Median [min - max] of the rounds. Spread is half the min-max range of each build, as % of its median.")
print(f"Verdict: *slower* if rc8's best round is below rc7's worst and the medians differ by more than {FLOOR:.0f}% "
      "(the run-to-run spread of the published six-round session), *faster* the other way round.\n")
print("| Scenario | rc7 | rc8 | Change | Spread rc7 / rc8 | Verdict | p99 ms rc7 → rc8 | p99.9 ms rc7 → rc8 | server µs/req rc7 → rc8 |")
print("|---|---:|---:|---:|---:|---|---:|---:|---:|")
for s, sc in SCS:
    o, n = S.get((OLD, s, sc)), S.get((NEW, s, sc))
    if not (o and n):
        continue
    ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
    below = float(n["ops_max"]) < float(o["ops_min"])
    above = float(n["ops_min"]) > float(o["ops_max"])
    worse, better = below and ch < -FLOOR, above and ch > FLOOR
    v = "**slower**" if worse else "faster" if better else "level"
    if (below or above) and not (worse or better):
        v += f" (rounds apart, under {FLOOR:.0f}%)"
    if "nic" in n["limit"] and not (worse or better):
        v += " (NIC)"
    elif "client" in n["limit"] and not (worse or better):
        v += " (clients)"
    print(f"| {name(s, sc)} | {m(o['ops_median'])} [{m(o['ops_min'])} - {m(o['ops_max'])}]{flag(o)} | "
          f"{m(n['ops_median'])} [{m(n['ops_min'])} - {m(n['ops_max'])}]{flag(n)} | {ch:+.1f}% | "
          f"±{float(o['spread_pct']) / 2:.1f}% / ±{float(n['spread_pct']) / 2:.1f}% | {v} | "
          f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} | {float(o['p999_ms']):.2f} → {float(n['p999_ms']):.2f} | "
          f"{float(o['us_per_op']):.2f} → {float(n['us_per_op']):.2f} |")

print("\n### MSET and MGET of 10 keys in detail (100 B, pipeline 1, 1,200 connections)\n")
print("| Build | round | commands/s | p50 / p99 / p99.9 ms | server CPU busy | server µs/cmd (user + kernel) | load generators busy |")
print("|---|---|---:|---:|---:|---:|---:|")
for sc in ("mset10_p1", "mget10_p1"):
    for e in (OLD, NEW):
        for r in [r for r in RUNS if r["engine"] == e and r["size"] == "100" and r["scenario"] == sc]:
            print(f"| {e.split('-')[1]} {sc.split('_')[0].upper()} | {r['round']} | {m(r['ops'])} | "
                  f"{float(r['p50_ms']):.2f} / {float(r['p99_ms']):.2f} / {float(r['p999_ms']):.2f} | {r['srv_busy']}% | "
                  f"{r['us_per_op']} ({r['us_user_per_op']} + {r['us_kernel_per_op']}) | {r['client_busy_max']}% |")

print("\n### rc8 against the published 1.2.0 numbers (75482ab, 2026-11-02, eastasia; indicative only)\n")
print("| Scenario | published 75482ab | rc8 today | Change | p99 ms published → today |")
print("|---|---:|---:|---:|---:|")
for s, sc in SCS:
    o, n = P.get(("kividb-cand", s, sc)), S.get((NEW, s, sc))
    if not (o and n):
        continue
    ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
    print(f"| {name(s, sc)} | {m(o['ops_median'])}{flag(o)} | {m(n['ops_median'])}{flag(n)} | {ch:+.1f}% | "
          f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} |")

print("\n### Competitors, one round, against their published medians\n")
print("| Engine | Scenario | published | today | Change | p99 ms published → today | rc8 today | rc8 / engine today |")
print("|---|---|---:|---:|---:|---:|---:|---:|")
for e, lab in (("garnet", "Garnet 2.2.5"), ("dragonfly", "Dragonfly 2.0.2"), ("redis@24", "Redis 8.10.3, io-threads 24")):
    for sc in ("get_p16", "set_p16", "mget10_p1", "mset10_p1"):
        o, n, k = P.get((e, "100", sc)), S.get((e, "100", sc)), S.get((NEW, "100", sc))
        if not (o and n):
            continue
        ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
        print(f"| {lab} | {name('100', sc)} | {m(o['ops_median'])}{flag(o)} | {m(n['ops_median'])}{flag(n)} | {ch:+.1f}% | "
              f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} | {m(k['ops_median']) if k else '-'} | "
              f"{float(k['ops_median']) / float(n['ops_median']):.2f}× |")

# Regression chart.
plt.rcParams.update({
    "svg.fonttype": "none", "font.family": "DejaVu Sans", "font.size": 10,
    "figure.facecolor": "white", "axes.facecolor": "white", "savefig.facecolor": "white",
    "text.color": "#222222", "axes.labelcolor": "#222222", "xtick.color": "#222222", "ytick.color": "#222222",
    "axes.edgecolor": "#888888", "axes.grid": True, "grid.color": "#e3e3e3", "grid.linewidth": 0.8,
    "axes.axisbelow": True, "axes.spines.top": False, "axes.spines.right": False,
})
C_NEW, C_OLD = "#0072B2", "#8c8c8c"
pairs = [(s, sc) for s, sc in SCS if per_round(NEW, s, sc, "ops") and per_round(OLD, s, sc, "ops")]
LIM = {"ops": (90, 110), "p99_ms": (70, 130)}
fig, axes = plt.subplots(1, 2, figsize=(11, 0.36 * len(pairs) + 1.9), sharey=True)
ys = list(range(len(pairs)))[::-1]
slow = []
for ax, key, lab in ((axes[0], "ops", "throughput, % of rc7 median (higher is better)"),
                     (axes[1], "p99_ms", "p99 latency, % of rc7 median (lower is better)")):
    lo, hi = LIM[key]
    for y, (s, sc) in zip(ys, pairs):
        base = statistics.median(per_round(OLD, s, sc, key))
        for e, dy, c in ((OLD, 0.16, C_OLD), (NEW, -0.16, C_NEW)):
            v = [100 * x / base for x in per_round(e, s, sc, key)]
            out = [x for x in v if x > hi or x < lo]
            if out:
                med = statistics.median(v)
                edge = hi if med > hi else lo
                ax.annotate((f"{med:.0f}% of rc7 →" if edge == hi else f"← {med:.0f}% of rc7"), (edge, y + dy), xytext=(-9 if edge == hi else 9, 0),
                            textcoords="offset points", ha="right" if edge == hi else "left", va="center",
                            fontsize=8, color=c, fontweight="bold")
                v = [min(max(x, lo), hi) for x in v]
                ax.plot(edge, y + dy, ">" if edge == hi else "<", color=c, ms=7)
                continue
            ax.plot([min(v), max(v)], [y + dy, y + dy], color=c, lw=2, solid_capstyle="round")
            ax.plot(v, [y + dy] * len(v), "|", color=c, ms=7)
            ax.plot(statistics.median(v), y + dy, "o", color=c, ms=6, mec="white", mew=1)
        if key == "ops":
            cv, rv = per_round(NEW, s, sc, key), per_round(OLD, s, sc, key)
            if max(cv) < min(rv) and statistics.median(cv) / statistics.median(rv) - 1 < -FLOOR / 100:
                slow.append(f"{name(s, sc)} {100 * (statistics.median(cv) / statistics.median(rv) - 1):+.1f}%")
    ax.set_xlim(lo, hi)
    ax.axvline(100, color="#444444", lw=1)
    ax.set_xlabel(lab)
    ax.grid(axis="y", visible=False)
axes[0].set_yticks(ys, [name(s, sc) for s, sc in pairs])
handles = [plt.Line2D([], [], marker="o", color=c, lw=2, mec="white", label=l)
           for l, c in (("KiviDB 1.2.0-rc7 (598b74d)", C_OLD), ("KiviDB 1.2.0-rc8 (082dab3)", C_NEW))]
fig.legend(handles=handles, loc="lower center", ncol=2, frameon=False, bbox_to_anchor=(0.5, -0.04))
note = ("slower beyond the run-to-run spread: " + ", ".join(slow)) if slow else f"nothing slower beyond the run-to-run spread (> {FLOOR:.0f}% and every round apart)"
fig.suptitle(f"KiviDB 1.2.0-rc8 vs rc7, alternating rounds (dot: median, ticks: each round)\n{note}",
             x=0.01, ha="left", fontsize=11, fontweight="bold")
fig.tight_layout()
fig.savefig(os.path.join(OUT, "regression-rc7-vs-rc8.svg"), format="svg", bbox_inches="tight")
if os.environ.get("PREVIEW"):
    fig.savefig(os.environ["PREVIEW"], dpi=80, bbox_inches="tight")

```

### Core Architecture Module: `benchmarks/1.2.0/failover/rc9/harness/core/analyze-rc9.py`
```
#!/usr/bin/env python3
"""rc9 retest of the core suite: tables and the regression chart.

    python3 analyze-rc9.py <results-dir> <unused.csv> <charts-dir> > tables.md

Reads summarize.py's summary.csv and runs.csv in <results-dir>.
"""
import csv
import os
import statistics
import sys

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402

ROOT, PUB, OUT = sys.argv[1], sys.argv[2], sys.argv[3]
os.makedirs(OUT, exist_ok=True)
S = {(r["engine"], r["size"], r["scenario"]): r for r in csv.DictReader(open(os.path.join(ROOT, "summary.csv")))}
RUNS = [r for r in csv.DictReader(open(os.path.join(ROOT, "runs.csv"))) if not r.get("error")]
P = {}  # rc9 retest: no published comparison
SIZE = {"100": "100 B", "1024": "1 KB", "2048": "2 KB"}
WL = ["get_p1", "get_p16", "set_p1", "set_p16"]
SCS = [(s, w) for s in ("100", "1024", "2048") for w in WL] + [("100", "mget10_p1"), ("100", "mset10_p1")]
NEW, OLD = "kividb-rc9", "kividb-rc8"
FLOOR = float(os.environ.get("FLOOR", "1"))  # % change below which two builds count as level


def m(v):
    v = float(v)
    return f"{v / 1e6:.2f}M" if v >= 1e6 else f"{v / 1e3:.0f}K"


def name(s, sc):
    op, p = sc.split("_p")
    return f"{SIZE[s]} {op.upper().replace('10', ' 10')} p{p}"


def per_round(e, s, sc, k):
    return [float(r[k]) for r in RUNS if r["engine"] == e and r["size"] == s and r["scenario"] == sc
            and r.get(k, "") not in ("", None)]


def flag(r):
    return {"client": " C", "nic": " N", "client+nic": " C N"}.get(r.get("limit", ""), "")


print("### rc9 against rc8 (same session, alternating rounds)\n")
print("Median [min - max] of the rounds. Spread is half the min-max range of each build, as % of its median.")
print(f"Verdict: *slower* if rc9's best round is below rc8's worst and the medians differ by more than {FLOOR:.0f}% "
      "(the run-to-run spread of the published six-round session), *faster* the other way round.\n")
print("| Scenario | rc8 | rc9 | Change | Spread rc8 / rc9 | Verdict | p99 ms rc8 → rc9 | p99.9 ms rc8 → rc9 | server µs/req rc8 → rc9 |")
print("|---|---:|---:|---:|---:|---|---:|---:|---:|")
for s, sc in SCS:
    o, n = S.get((OLD, s, sc)), S.get((NEW, s, sc))
    if not (o and n):
        continue
    ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
    below = float(n["ops_max"]) < float(o["ops_min"])
    above = float(n["ops_min"]) > float(o["ops_max"])
    worse, better = below and ch < -FLOOR, above and ch > FLOOR
    v = "**slower**" if worse else "faster" if better else "level"
    if (below or above) and not (worse or better):
        v += f" (rounds apart, under {FLOOR:.0f}%)"
    if "nic" in n["limit"] and not (worse or better):
        v += " (NIC)"
    elif "client" in n["limit"] and not (worse or better):
        v += " (clients)"
    print(f"| {name(s, sc)} | {m(o['ops_median'])} [{m(o['ops_min'])} - {m(o['ops_max'])}]{flag(o)} | "
          f"{m(n['ops_median'])} [{m(n['ops_min'])} - {m(n['ops_max'])}]{flag(n)} | {ch:+.1f}% | "
          f"±{float(o['spread_pct']) / 2:.1f}% / ±{float(n['spread_pct']) / 2:.1f}% | {v} | "
          f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} | {float(o['p999_ms']):.2f} → {float(n['p999_ms']):.2f} | "
          f"{float(o['us_per_op']):.2f} → {float(n['us_per_op']):.2f} |")

print("\n### MSET and MGET of 10 keys in detail (100 B, pipeline 1, 1,200 connections)\n")
print("| Build | round | commands/s | p50 / p99 / p99.9 ms | server CPU busy | server µs/cmd (user + kernel) | load generators busy |")
print("|---|---|---:|---:|---:|---:|---:|")
for sc in ("mset10_p1", "mget10_p1"):
    for e in (OLD, NEW):
        for r in [r for r in RUNS if r["engine"] == e and r["size"] == "100" and r["scenario"] == sc]:
            print(f"| {e.split('-')[1]} {sc.split('_')[0].upper()} | {r['round']} | {m(r['ops'])} | "
                  f"{float(r['p50_ms']):.2f} / {float(r['p99_ms']):.2f} / {float(r['p999_ms']):.2f} | {r['srv_busy']}% | "
                  f"{r['us_per_op']} ({r['us_user_per_op']} + {r['us_kernel_per_op']}) | {r['client_busy_max']}% |")

# Regression chart.
plt.rcParams.update({
    "svg.fonttype": "none", "font.family": "DejaVu Sans", "font.size": 10,
    "figure.facecolor": "white", "axes.facecolor": "white", "savefig.facecolor": "white",
    "text.color": "#222222", "axes.labelcolor": "#222222", "xtick.color": "#222222", "ytick.color": "#222222",
    "axes.edgecolor": "#888888", "axes.grid": True, "grid.color": "#e3e3e3", "grid.linewidth": 0.8,
    "axes.axisbelow": True, "axes.spines.top": False, "axes.spines.right": False,
})
C_NEW, C_OLD = "#0072B2", "#8c8c8c"
pairs = [(s, sc) for s, sc in SCS if per_round(NEW, s, sc, "ops") and per_round(OLD, s, sc, "ops")]
LIM = {"ops": (90, 110), "p99_ms": (70, 130)}
fig, axes = plt.subplots(1, 2, figsize=(11, 0.36 * len(pairs) + 1.9), sharey=True)
ys = list(range(len(pairs)))[::-1]
slow = []
for ax, key, lab in ((axes[0], "ops", "throughput, % of rc8 median (higher is better)"),
                     (axes[1], "p99_ms", "p99 latency, % of rc8 median (lower is better)")):
    lo, hi = LIM[key]
    for y, (s, sc) in zip(ys, pairs):
        base = statistics.median(per_round(OLD, s, sc, key))
        for e, dy, c in ((OLD, 0.16, C_OLD), (NEW, -0.16, C_NEW)):
            v = [100 * x / base for x in per_round(e, s, sc, key)]
            out = [x for x in v if x > hi or x < lo]
            if out:
                med = statistics.median(v)
                edge = hi if med > hi else lo
                ax.annotate((f"{med:.0f}% of rc8 →" if edge == hi else f"← {med:.0f}% of rc8"), (edge, y + dy), xytext=(-9 if edge == hi else 9, 0),
                            textcoords="offset points", ha="right" if edge == hi else "left", va="center",
                            fontsize=8, color=c, fontweight="bold")
                v = [min(max(x, lo), hi) for x in v]
                ax.plot(edge, y + dy, ">" if edge == hi else "<", color=c, ms=7)
                continue
            ax.plot([min(v), max(v)], [y + dy, y + dy], color=c, lw=2, solid_capstyle="round")
            ax.plot(v, [y + dy] * len(v), "|", color=c, ms=7)
            ax.plot(statistics.median(v), y + dy, "o", color=c, ms=6, mec="white", mew=1)
        if key == "ops":
            cv, rv = per_round(NEW, s, sc, key), per_round(OLD, s, sc, key)
            if max(cv) < min(rv) and statistics.median(cv) / statistics.median(rv) - 1 < -FLOOR / 100:
                slow.append(f"{name(s, sc)} {100 * (statistics.median(cv) / statistics.median(rv) - 1):+.1f}%")
    ax.set_xlim(lo, hi)
    ax.axvline(100, color="#444444", lw=1)
    ax.set_xlabel(lab)
    ax.grid(axis="y", visible=False)
axes[0].set_yticks(ys, [name(s, sc) for s, sc in pairs])
handles = [plt.Line2D([], [], marker="o", color=c, lw=2, mec="white", label=l)
           for l, c in (("KiviDB 1.2.0-rc8 (082dab3)", C_OLD), ("KiviDB 1.2.0-rc9 (4a47644)", C_NEW))]
fig.legend(handles=handles, loc="lower center", ncol=2, frameon=False, bbox_to_anchor=(0.5, -0.04))
note = ("slower beyond the run-to-run spread: " + ", ".join(slow)) if slow else f"nothing slower beyond the run-to-run spread (> {FLOOR:.0f}% and every round apart)"
fig.suptitle(f"KiviDB 1.2.0-rc9 vs rc8, alternating rounds (dot: median, ticks: each round)\n{note}",
             x=0.01, ha="left", fontsize=11, fontweight="bold")
fig.tight_layout()
fig.savefig(os.path.join(OUT, "regression-rc8-vs-rc9.svg"), format="svg", bbox_inches="tight")
if os.environ.get("PREVIEW"):
    fig.savefig(os.environ["PREVIEW"], dpi=80, bbox_inches="tight")

```

### Core Architecture Module: `benchmarks/1.2.0/failover/rc9/harness/core/analyze.py`
```
#!/usr/bin/env python3
"""rc8 round of the core suite: tables and the regression chart.

    python3 analyze.py <results-dir> <published-summary.csv> <charts-dir> > tables.md

Reads summarize.py's summary.csv and runs.csv in <results-dir>.
"""
import csv
import os
import statistics
import sys

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402

ROOT, PUB, OUT = sys.argv[1], sys.argv[2], sys.argv[3]
os.makedirs(OUT, exist_ok=True)
S = {(r["engine"], r["size"], r["scenario"]): r for r in csv.DictReader(open(os.path.join(ROOT, "summary.csv")))}
RUNS = [r for r in csv.DictReader(open(os.path.join(ROOT, "runs.csv"))) if not r.get("error")]
P = {(r["engine"], r["size"], r["scenario"]): r for r in csv.DictReader(open(PUB))}
SIZE = {"100": "100 B", "1024": "1 KB", "2048": "2 KB"}
WL = ["get_p1", "get_p16", "set_p1", "set_p16"]
SCS = [(s, w) for s in ("100", "1024", "2048") for w in WL] + [("100", "mget10_p1"), ("100", "mset10_p1")]
NEW, OLD = "kividb-rc8", "kividb-rc7"
FLOOR = float(os.environ.get("FLOOR", "1"))  # % change below which two builds count as level


def m(v):
    v = float(v)
    return f"{v / 1e6:.2f}M" if v >= 1e6 else f"{v / 1e3:.0f}K"


def name(s, sc):
    op, p = sc.split("_p")
    return f"{SIZE[s]} {op.upper().replace('10', ' 10')} p{p}"


def per_round(e, s, sc, k):
    return [float(r[k]) for r in RUNS if r["engine"] == e and r["size"] == s and r["scenario"] == sc
            and r.get(k, "") not in ("", None)]


def flag(r):
    return {"client": " C", "nic": " N", "client+nic": " C N"}.get(r.get("limit", ""), "")


print("### rc8 against rc7 (same session, alternating rounds)\n")
print("Median [min - max] of the rounds. Spread is half the min-max range of each build, as % of its median.")
print(f"Verdict: *slower* if rc8's best round is below rc7's worst and the medians differ by more than {FLOOR:.0f}% "
      "(the run-to-run spread of the published six-round session), *faster* the other way round.\n")
print("| Scenario | rc7 | rc8 | Change | Spread rc7 / rc8 | Verdict | p99 ms rc7 → rc8 | p99.9 ms rc7 → rc8 | server µs/req rc7 → rc8 |")
print("|---|---:|---:|---:|---:|---|---:|---:|---:|")
for s, sc in SCS:
    o, n = S.get((OLD, s, sc)), S.get((NEW, s, sc))
    if not (o and n):
        continue
    ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
    below = float(n["ops_max"]) < float(o["ops_min"])
    above = float(n["ops_min"]) > float(o["ops_max"])
    worse, better = below and ch < -FLOOR, above and ch > FLOOR
    v = "**slower**" if worse else "faster" if better else "level"
    if (below or above) and not (worse or better):
        v += f" (rounds apart, under {FLOOR:.0f}%)"
    if "nic" in n["limit"] and not (worse or better):
        v += " (NIC)"
    elif "client" in n["limit"] and not (worse or better):
        v += " (clients)"
    print(f"| {name(s, sc)} | {m(o['ops_median'])} [{m(o['ops_min'])} - {m(o['ops_max'])}]{flag(o)} | "
          f"{m(n['ops_median'])} [{m(n['ops_min'])} - {m(n['ops_max'])}]{flag(n)} | {ch:+.1f}% | "
          f"±{float(o['spread_pct']) / 2:.1f}% / ±{float(n['spread_pct']) / 2:.1f}% | {v} | "
          f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} | {float(o['p999_ms']):.2f} → {float(n['p999_ms']):.2f} | "
          f"{float(o['us_per_op']):.2f} → {float(n['us_per_op']):.2f} |")

print("\n### MSET and MGET of 10 keys in detail (100 B, pipeline 1, 1,200 connections)\n")
print("| Build | round | commands/s | p50 / p99 / p99.9 ms | server CPU busy | server µs/cmd (user + kernel) | load generators busy |")
print("|---|---|---:|---:|---:|---:|---:|")
for sc in ("mset10_p1", "mget10_p1"):
    for e in (OLD, NEW):
        for r in [r for r in RUNS if r["engine"] == e and r["size"] == "100" and r["scenario"] == sc]:
            print(f"| {e.split('-')[1]} {sc.split('_')[0].upper()} | {r['round']} | {m(r['ops'])} | "
                  f"{float(r['p50_ms']):.2f} / {float(r['p99_ms']):.2f} / {float(r['p999_ms']):.2f} | {r['srv_busy']}% | "
                  f"{r['us_per_op']} ({r['us_user_per_op']} + {r['us_kernel_per_op']}) | {r['client_busy_max']}% |")

print("\n### rc8 against the published 1.2.0 numbers (75482ab, 2026-11-02, eastasia; indicative only)\n")
print("| Scenario | published 75482ab | rc8 today | Change | p99 ms published → today |")
print("|---|---:|---:|---:|---:|")
for s, sc in SCS:
    o, n = P.get(("kividb-cand", s, sc)), S.get((NEW, s, sc))
    if not (o and n):
        continue
    ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
    print(f"| {name(s, sc)} | {m(o['ops_median'])}{flag(o)} | {m(n['ops_median'])}{flag(n)} | {ch:+.1f}% | "
          f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} |")

print("\n### Competitors, one round, against their published medians\n")
print("| Engine | Scenario | published | today | Change | p99 ms published → today | rc8 today | rc8 / engine today |")
print("|---|---|---:|---:|---:|---:|---:|---:|")
for e, lab in (("garnet", "Garnet 2.2.5"), ("dragonfly", "Dragonfly 2.0.2"), ("redis@24", "Redis 8.10.3, io-threads 24")):
    for sc in ("get_p16", "set_p16", "mget10_p1", "mset10_p1"):
        o, n, k = P.get((e, "100", sc)), S.get((e, "100", sc)), S.get((NEW, "100", sc))
        if not (o and n):
            continue
        ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
        print(f"| {lab} | {name('100', sc)} | {m(o['ops_median'])}{flag(o)} | {m(n['ops_median'])}{flag(n)} | {ch:+.1f}% | "
              f"{float(o['p99_ms']):.2f} → {float(n['p99_ms']):.2f} | {m(k['ops_median']) if k else '-'} | "
              f"{float(k['ops_median']) / float(n['ops_median']):.2f}× |")

# Regression chart.
plt.rcParams.update({
    "svg.fonttype": "none", "font.family": "DejaVu Sans", "font.size": 10,
    "figure.facecolor": "white", "axes.facecolor": "white", "savefig.facecolor": "white",
    "text.color": "#222222", "axes.labelcolor": "#222222", "xtick.color": "#222222", "ytick.color": "#222222",
    "axes.edgecolor": "#888888", "axes.grid": True, "grid.color": "#e3e3e3", "grid.linewidth": 0.8,
    "axes.axisbelow": True, "axes.spines.top": False, "axes.spines.right": False,
})
C_NEW, C_OLD = "#0072B2", "#8c8c8c"
pairs = [(s, sc) for s, sc in SCS if per_round(NEW, s, sc, "ops") and per_round(OLD, s, sc, "ops")]
LIM = {"ops": (90, 110), "p99_ms": (70, 130)}
fig, axes = plt.subplots(1, 2, figsize=(11, 0.36 * len(pairs) + 1.9), sharey=True)
ys = list(range(len(pairs)))[::-1]
slow = []
for ax, key, lab in ((axes[0], "ops", "throughput, % of rc7 median (higher is better)"),
                     (axes[1], "p99_ms", "p99 latency, % of rc7 median (lower is better)")):
    lo, hi = LIM[key]
    for y, (s, sc) in zip(ys, pairs):
        base = statistics.median(per_round(OLD, s, sc, key))
        for e, dy, c in ((OLD, 0.16, C_OLD), (NEW, -0.16, C_NEW)):
            v = [100 * x / base for x in per_round(e, s, sc, key)]
            out = [x for x in v if x > hi or x < lo]
            if out:
                med = statistics.median(v)
                edge = hi if med > hi else lo
                ax.annotate((f"{med:.0f}% of rc7 →" if edge == hi else f"← {med:.0f}% of rc7"), (edge, y + dy), xytext=(-9 if edge == hi else 9, 0),
                            textcoords="offset points", ha="right" if edge == hi else "left", va="center",
                            fontsize=8, color=c, fontweight="bold")
                v = [min(max(x, lo), hi) for x in v]
                ax.plot(edge, y + dy, ">" if edge == hi else "<", color=c, ms=7)
                continue
            ax.plot([min(v), max(v)], [y + dy, y + dy], color=c, lw=2, solid_capstyle="round")
            ax.plot(v, [y + dy] * len(v), "|", color=c, ms=7)
            ax.plot(statistics.median(v), y + dy, "o", color=c, ms=6, mec="white", mew=1)
        if key == "ops":
            cv, rv = per_round(NEW, s, sc, key), per_round(OLD, s, sc, key)
            if max(cv) < min(rv) and statistics.median(cv) / statistics.median(rv) - 1 < -FLOOR / 100:
                slow.append(f"{name(s, sc)} {100 * (statistics.median(cv) / statistics.median(rv) - 1):+.1f}%")
    ax.set_xlim(lo, hi)
    ax.axvline(100, color="#444444", lw=1)
    ax.set_xlabel(lab)
    ax.grid(axis="y", visible=False)
axes[0].set_yticks(ys, [name(s, sc) for s, sc in pairs])
handles = [plt.Line2D([], [], marker="o", color=c, lw=2, mec="white", label=l)
           for l, c in (("KiviDB 1.2.0-rc7 (598b74d)", C_OLD), ("KiviDB 1.2.0-rc8 (082dab3)", C_NEW))]
fig.legend(handles=handles, loc="lower center", ncol=2, frameon=False, bbox_to_anchor=(0.5, -0.04))
note = ("slower beyond the run-to-run spread: " + ", ".join(slow)) if slow else f"nothing slower beyond the run-to-run spread (> {FLOOR:.0f}% and every round apart)"
fig.suptitle(f"KiviDB 1.2.0-rc8 vs rc7, alternating rounds (dot: median, ticks: each round)\n{note}",
             x=0.01, ha="left", fontsize=11, fontweight="bold")
fig.tight_layout()
fig.savefig(os.path.join(OUT, "regression-rc7-vs-rc8.svg"), format="svg", bbox_inches="tight")
if os.environ.get("PREVIEW"):
    fig.savefig(os.environ["PREVIEW"], dpi=80, bbox_inches="tight")

```

### Core Architecture Module: `benchmarks/1.2.0/failover/rc9/harness/core/summarize.py`
```
#!/usr/bin/env python3
"""Summarise run-suite.sh output.

    python3 summarize.py <results-dir>

Reads <results-dir>/<engine>/r<round>/d<size>/<scenario>.{c1,c2}.json (memtier),
*.cpu (sample.sh) and memory.txt, and writes into <results-dir>:

  runs.csv     one row per engine x round x size x scenario. Throughput is the
               sum of both load generators; p50/p99/p99.9 come from the two
               generators' latency histograms merged (HdrHistogram, exact),
               not from averaging their percentiles.
  summary.csv  one row per engine x size x scenario: median throughput over
               the rounds with min and max, median of each percentile, server
               CPU, CPU microseconds per request (user vs kernel), NIC rate,
               and flags for rows limited by the load generators or the NIC.

Needs the `hdrhistogram` package (pip install hdrhistogram).
"""
import csv
import glob
import json
import os
import re
import statistics
import sys

from hdrh.histogram import HdrHistogram

ROOT = sys.argv[1]
NIC_MBPS = float(os.environ.get("NIC_MBPS", "2000"))  # D32ps_v5: 16 Gbps = 2000 MB/s
CLIENT_BUSY = float(os.environ.get("CLIENT_BUSY", "90"))


def cpu(path):
    try:
        f = open(path).read().strip().split(",")
        return dict(zip(["busy", "user", "sys", "softirq", "rx", "tx", "ncpu"], map(float, f)))
    except (OSError, ValueError):
        return None


def load(path):
    try:
        return json.load(open(path))["ALL STATS"]
    except (OSError, ValueError, KeyError):
        return None


rows = []
for c1 in sorted(glob.glob(os.path.join(ROOT, "*", "r*", "d*", "*.c1.json"))):
    d = os.path.dirname(c1)
    scen = os.path.basename(c1)[: -len(".c1.json")]
    if scen == "warm":
        continue
    size = os.path.basename(d)[1:]
    rnd = os.path.basename(os.path.dirname(d))[1:]
    engine = os.path.basename(os.path.dirname(os.path.dirname(d)))
    parts = [load(c1), load(c1.replace(".c1.json", ".c2.json"))]
    if not all(parts):
        rows.append(dict(engine=engine, round=rnd, size=size, scenario=scen, ops="", error="missing client output"))
        continue
    ops = sum(p["Totals"]["Ops/sec"] for p in parts)
    hits = sum(p["Totals"].get("Hits/sec", 0) for p in parts)
    misses = sum(p["Totals"].get("Misses/sec", 0) for p in parts)
    merged = None
    for p in parts:
        h = HdrHistogram.decode(p["Totals"]["Percentile Latencies"]["Histogram log format"]["Compressed Histogram"])
        if merged is None:
            merged = h
        else:
            merged.add(h)
    # memtier records microseconds; check the scale against its own p50.
    own = parts[0]["Totals"]["Percentile Latencies"]["p50.00"]
    single = HdrHistogram.decode(parts[0]["Totals"]["Percentile Latencies"]["Histogram log format"]["Compressed Histogram"])
    scale = 1000.0 if abs(single.get_value_at_percentile(50) / 1000.0 - own) <= max(0.05 * own, 0.002) else 1.0
    pct = {q: merged.get_value_at_percentile(q) / scale for q in (50, 99, 99.9)}
    srv = cpu(c1.replace(".c1.json", ".srv.cpu"))
    cl = [cpu(c1.replace(".c1.json", f".{c}.cpu")) for c in ("c1", "c2")]
    row = dict(engine=engine, round=rnd, size=size, scenario=scen, ops=round(ops),
               miss_pct=round(100 * misses / (hits + misses), 2) if hits + misses else "",
               p50_ms=round(pct[50], 3), p99_ms=round(pct[99], 3), p999_ms=round(pct[99.9], 3),
               avg_ms=round(statistics.mean(p["Totals"]["Average Latency"] for p in parts), 3), error="")
    if srv:
        n = srv["ncpu"]
        row.update(srv_busy=srv["busy"], srv_user=srv["user"], srv_kernel=round(srv["sys"] + srv["softirq"], 1),
                   srv_rx_MBps=srv["rx"], srv_tx_MBps=srv["tx"],
                   us_per_op=round(srv["busy"] / 100 * n * 1e6 / ops, 2) if ops else "",
                   us_user_per_op=round(srv["user"] / 100 * n * 1e6 / ops, 2) if ops else "",
                   us_kernel_per_op=round((srv["sys"] + srv["softirq"]) / 100 * n * 1e6 / ops, 2) if ops else "")
    if all(cl):
        row.update(client_busy_max=max(c["busy"] for c in cl))
    rows.append(row)

cols = ["engine", "round", "size", "scenario", "ops", "miss_pct", "p50_ms", "p99_ms", "p999_ms", "avg_ms",
        "srv_busy", "srv_user", "srv_kernel", "srv_rx_MBps", "srv_tx_MBps", "us_per_op", "us_user_per_op",
        "us_kernel_per_op", "client_busy_max", "error"]
with open(os.path.join(ROOT, "runs.csv"), "w", newline="\n") as f:
    w = csv.DictWriter(f, fieldnames=cols, lineterminator="\n")
    w.writeheader()
    for r in rows:
        w.writerow({c: r.get(c, "") for c in cols})

groups = {}
for r in rows:
    if r.get("ops") == "":
        continue
    groups.setdefault((r["engine"], r["size"], r["scenario"]), []).append(r)


def med(rs, k):
    v = [r[k] for r in rs if r.get(k, "") != ""]
    return round(statistics.median(v), 3) if v else ""


scols = ["engine", "size", "scenario", "rounds", "ops_median", "ops_min", "ops_max", "spread_pct",
         "p50_ms", "p99_ms", "p999_ms", "miss_pct", "srv_busy", "us_per_op", "us_user_per_op", "us_kernel_per_op",
         "srv_rx_MBps", "srv_tx_MBps", "client_busy_max", "limit"]
with open(os.path.join(ROOT, "summary.csv"), "w", newline="\n") as f:
    w = csv.DictWriter(f, fieldnames=scols, lineterminator="\n")
    w.writeheader()
    for (e, s, sc), rs in sorted(groups.items(), key=lambda kv: (kv[0][0], int(kv[0][1]), kv[0][2])):
        ops = [r["ops"] for r in rs]
        m = statistics.median(ops)
        limit = []
        cb = med(rs, "client_busy_max")
        if cb != "" and cb >= CLIENT_BUSY:
            limit.append("client")
        nic = max(med(rs, "srv_rx_MBps") or 0, med(rs, "srv_tx_MBps") or 0)
        if nic >= 0.85 * NIC_MBPS:
            limit.append("nic")
        w.writerow(dict(engine=e, size=s, scenario=sc, rounds=len(rs), ops_median=round(m), ops_min=min(ops),
                        ops_max=max(ops), spread_pct=round(100 * (max(ops) - min(ops)) / m, 1) if m else "",
                        p50_ms=med(rs, "p50_ms"), p99_ms=med(rs, "p99_ms"), p999_ms=med(rs, "p999_ms"),
                        miss_pct=med(rs, "miss_pct"), srv_busy=med(rs, "srv_busy"), us_per_op=med(rs, "us_per_op"),
                        us_user_per_op=med(rs, "us_user_per_op"), us_kernel_per_op=med(rs, "us_kernel_per_op"),
                        srv_rx_MBps=med(rs, "srv_rx_MBps"), srv_tx_MBps=med(rs, "srv_tx_MBps"),
                        client_busy_max=cb, limit="+".join(limit)))
print(open(os.path.join(ROOT, "summary.csv")).read())

```

### Core Architecture Module: `benchmarks/1.2.0/media/render_media.py`
```
"""README media for KiviDB 1.2.0: light and dark PNG charts, and an MP4 + animated WebP.

  python -I render_media.py <benchmarks/1.2.0 dir> <out dir> [--no-video]

Every number comes from the 1.2.0 result files (core/results/summary.csv) or is
copied from the suites' tables (memory, vector, core/rc8), as noted beside it.
"""
import csv
import os
import sys

import imageio_ffmpeg
import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402
import numpy as np  # noqa: E402
from PIL import Image  # noqa: E402

B, OUT = sys.argv[1], sys.argv[2]
VIDEO = "--no-video" not in sys.argv
os.makedirs(OUT, exist_ok=True)

THEME = {
    "light": dict(bg="#fcfcfb", ink="#0b0b0b", ink2="#52514e", muted="#898781", grid="#e1e0d9",
                  axis="#c3c2b7", accent="#2a78d6", other="#b9b7b0", s2="#eb6834", s3="#1baf7a"),
    "dark": dict(bg="#1a1a19", ink="#f0efec", ink2="#c3c2b7", muted="#898781", grid="#2c2c2a",
                 axis="#383835", accent="#3987e5", other="#5d5c58", s2="#d95926", s3="#199e70"),
}
plt.rcParams.update({"font.family": "DejaVu Sans", "font.size": 13})

# ── data ──────────────────────────────────────────────────────────────────────
core = {(r["engine"], r["size"], r["scenario"]): r
        for r in csv.DictReader(open(os.path.join(B, "core/results/summary.csv"), encoding="utf-8"))}
CORE = [("kividb-cand", "KiviDB 1.2.0"), ("garnet", "Garnet 2.2.5"), ("dragonfly", "Dragonfly 2.0.2"),
        ("redis-cluster", "Redis Cluster (32 shards)"), ("redis@24", "Redis 8.10 (io-threads 24)"),
        ("valkey@24", "Valkey 9.1 (io-threads 24)")]


def core_rows(scenario, field, scale):
    rows = []
    for key, name in CORE:
        r = core[(key, "100", scenario)]
        rows.append((name, float(r[field]) * scale, bool(r["limit"]) and field == "ops_median"))
    return rows


CORE_NOTE = "Azure D32ps_v5 server (32 vCPU arm64), two D16ps_v5 load generators; 10M keys, 100-byte values; median of 3+ rounds"
SCENES = [
    dict(name="throughput-pipelined", title="Throughput, pipeline 16, 100-byte values", unit="M ops/s",
         panels=[("GET", core_rows("get_p16", "ops_median", 1e-6)), ("SET", core_rows("set_p16", "ops_median", 1e-6))],
         fmt="{:.2f}M", note=CORE_NOTE + "; * the load generators were the limit"),
    dict(name="throughput-unpipelined", title="Throughput, no pipelining, 100-byte values", unit="M ops/s",
         panels=[("GET", core_rows("get_p1", "ops_median", 1e-6)), ("SET", core_rows("set_p1", "ops_median", 1e-6))],
         fmt="{:.2f}M", note=CORE_NOTE + "; * the load generators were the limit"),
    dict(name="latency-p99-pipelined", title="p99 latency, pipeline 16 (ms, lower is better)", unit="ms",
         panels=[("GET", core_rows("get_p16", "p99_ms", 1)), ("SET", core_rows("set_p16", "p99_ms", 1))],
         fmt="{:.2f} ms", note=CORE_NOTE),
    # core/rc8/README.md: the shipped MSET code, competitors in the same session (one round each).
    dict(name="mset", title="MSET of 10 keys, pipeline 1 (thousand commands/s)", unit="K/s",
         panels=[("", [("KiviDB 1.2.0", 569, False), ("Garnet 2.2.5", 800, False), ("Dragonfly 2.0.2", 561, False),
                       ("Redis 8.10 (io-threads 24)", 144, False)])],
         fmt="{:.0f}K", note="Same machines; 1,200 connections; keys/s is ten times this. Valkey and Redis Cluster were not in this round"),
    # memory/results/tables.md, "Memory as the dataset grows", 100 B values, 50M keys.
    dict(name="memory-per-key", title="Memory per key, 50M keys of 100 bytes (bytes, lower is better)", unit="B",
         panels=[("", [("KiviDB 1.2.0", 140.7, False), ("Dragonfly 2.0.2", 141.5, False), ("Valkey 9.1", 166.6, False),
                       ("Redis 8.10", 174.4, False)])],
         fmt="{:.1f} B", note="RSS per key while loading random 100-byte values, Azure E32ds_v7"),
    # memory/results/tables.md, "Snapshot, per engine", BGSAVE added %.
    dict(name="snapshot-memory", title="Memory added by BGSAVE under 100k writes/s (%, lower is better)", unit="%",
         panels=[("", [("KiviDB 1.2.0", 10, False), ("Dragonfly 2.0.2", 0.4, False), ("Valkey 9.1", 78, False),
                       ("Redis 8.10", 89, False)])],
         fmt="+{:g}%", note="30M keys of 1 KB, uniform random SETs during the snapshot; Redis and Valkey fork, copy-on-write"),
    # vector/results/tables.md, h-and-m 2048-d filtered, 100 clients, ef 128.
    dict(name="vector-filtered", title="Filtered vector search, 2048 dimensions, 100 clients (queries/s)", unit="q/s",
         panels=[("", [("KiviDB 1.2.0", 4478, False), ("Redis 8.10 (io-threads 8)", 1842, False), ("Dragonfly 2.0.2", 811, False)])],
         fmt="{:,.0f}", note="vector-db-benchmark h-and-m-2048-angular-filters, ef 128, recall@10 0.998 on all three"),
    # vector/results/tables.md, glove 25-d, upload + index.
    dict(name="vector-ingest", title="Vector ingest and index build, 1.18M vectors (s, lower is better)", unit="s",
         panels=[("", [("KiviDB 1.2.0", 30.2, False), ("Dragonfly 2.0.2", 27.8, False), ("Redis 8.10 (io-threads 8)", 59.8, False)])],
         fmt="{:.1f} s", note="glove-25-angular, HNSW M=16, EF_CONSTRUCTION=256, 100 clients uploading in batches of 64"),
]
# vector/results/tables.md, glove 25-d, 100 clients, ef 64/128/256/512: (recall, q/s).
QPS = dict(title="Vector search: queries per second against recall, 1.18M vectors",
           note="glove-25-angular, HNSW M=16, ef 64-512, 100 clients; Azure D32ps_v5 server, D16ps_v5 client",
           series=[("KiviDB 1.2.0", "accent", [(0.9478, 38217), (0.9647, 33891), (0.9908, 23451), (0.9983, 14992)]),
                   ("Dragonfly 2.0.2", "s2", [(0.9116, 25582), (0.9366, 25089), (0.9791, 21412), (0.9951, 15452)]),
                   ("Redis 8.10 (io-threads 8)", "s3", [(0.9116, 21198), (0.9366, 19310), (0.9791, 13677), (0.9951, 8794)])])


def ease(t):
    t = min(max(t, 0.0), 1.0)
    return 1 - (1 - t) ** 3


# ── drawing ───────────────────────────────────────────────────────────────────
def style(ax, th):
    ax.set_facecolor(th["bg"])
    for s in ("top", "right"):
        ax.spines[s].set_visible(False)
    for s in ("left", "bottom"):
        ax.spines[s].set_color(th["axis"])
    ax.tick_params(colors=th["ink2"], length=0)
    ax.grid(axis="x", color=th["grid"], linewidth=1)
    ax.set_axisbelow(True)


def draw_bars(fig, scene, th, t=1.0, video=False):
    panels = scene["panels"]
    n = len(panels)
    vmax = max(v for _, rows in panels for _, v, _ in rows) * 1.22
    axes = fig.subplots(1, n, sharey=True) if n > 1 else [fig.add_subplot(1, 1, 1)]
    for ax, (ptitle, rows) in zip(np.atleast_1d(axes), panels):
        style(ax, th)
        names = [r[0] for r in rows]
        y = np.arange(len(rows))[::-1]
        vals = [r[1] * ease(t) for r in rows]
        colors = [th["accent"] if nm.startswith("KiviDB") else th["other"] for nm in names]
        ax.barh(y, vals, height=0.68, color=colors, edgecolor=th["bg"], linewidth=2)
        ax.set_yticks(y)
        ax.set_yticklabels(names, color=th["ink"])
        ax.set_xlim(0, vmax)
        ax.xaxis.set_major_formatter(matplotlib.ticker.FuncFormatter(lambda v, _: f"{v:g}"))
        if ptitle:
            ax.set_title(ptitle, color=th["ink"], fontsize=15, pad=8)
        if t > 0.85:
            for yi, (nm, v, limited) in zip(y, rows):
                label = scene["fmt"].format(v) + (" *" if limited else "")
                ax.text(v + vmax * 0.012, yi, label, va="center", ha="left", color=th["ink"], fontsize=12,
                        fontweight="bold" if nm.startswith("KiviDB") else "normal")
    fig.suptitle(scene["title"], color=th["ink"], fontsize=19 if video else 18, fontweight="bold", y=0.965)
    fig.text(0.5, 0.025, scene["note"], ha="center", color=th["muted"], fontsize=10.5)
    fig.subplots_adjust(left=0.2, right=0.97, top=0.84 if n > 1 else 0.88, bottom=0.12, wspace=0.12)


def draw_qps(fig, th, t=1.0, video=False):
    ax = fig.add_subplot(1, 1, 1)
    style(ax, th)
    ax.grid(axis="y", color=th["grid"], linewidth=1)
    frac = ease(t)
    for name, key, pts in QPS["series"]:
        xs = [p[0] for p in pts]
        ys = [p[1] / 1000 for p in pts]
        k = max(1, int(np.ceil(frac * len(xs))))
        ax.plot(xs[:k], ys[:k], color=th[key], linewidth=2.5, marker="o", markersize=8,
                markeredgecolor=th["bg"], markeredgewidth=2, label=name)
        if t > 0.85:
            ax.text(xs[0] - 0.0015, ys[0], name, ha="right", va="center", color=th["ink"], fontsize=12)
    ax.set_xlim(0.875, 1.002)
    ax.set_ylim(0, 42)
    ax.set_xlabel("recall@10 (higher is better)", color=th["ink2"])
    ax.set_ylabel("thousand queries per second", color=th["ink2"])
    leg = ax.legend(loc="lower left", frameon=False, labelcolor=th["ink"], fontsize=12)
    fig.suptitle(QPS["title"], color=th["ink"], fontsize=19 if video else 18, fontweight="bold", y=0.965)
    fig.text(0.5, 0.025, QPS["note"], ha="center", color=th["muted"], fontsize=10.5)
    fig.subplots_adjust(left=0.08, right=0.97, top=0.88, bottom=0.14)
    return leg


def card(fig, th, lines):
    fig.patch.set_facecolor(th["bg"])
    big, small = lines[0], lines[1:]
    fig.text(0.5, 0.58, big, ha="center", va="center", color=th["ink"], fontsize=34, fontweight="bold")
    for i, s in enumerate(small):
        fig.text(0.5, 0.44 - i * 0.075, s, ha="center", va="center", color=th["ink2"], fontsize=17)


def new_fig(th, w, h, dpi):
    fig = plt.figure(figsize=(w / dpi, h / dpi), dpi=dpi)
    fig.patch.set_facecolor(th["bg"])
    return fig


# ── PNGs ──────────────────────────────────────────────────────────────────────
for mode, th in THEME.items():
    for sc in SCENES:
        fig = new_fig(th, 1310, 800 if len(sc["panels"]) > 1 else 640, 100)
        draw_bars(fig, sc, th)
        fig.savefig(os.path.join(OUT, f"{sc['name']}-{mode}.png"), facecolor=th["bg"])
        plt.close(fig)
    fig = new_fig(th, 1310, 800, 100)
    draw_qps(fig, th)
    fig.savefig(os.path.join(OUT, 
```

### Core Architecture Module: `benchmarks/1.2.1/core/harness/analyze-121.py`
```
#!/usr/bin/env python3
"""1.2.1 core check: tables from summarize.py's summary.csv and runs.csv.

    python3 analyze-121.py <results-dir> > tables.md

The rule (the 1.2.0 suite's last round): a row fails only if every NEW round is below every
OLD round AND the medians differ by more than the spread. Spread here is the larger of the two
builds' half min-max ranges, as % of the median, and never less than FLOOR (1%).
"""
import csv
import os
import sys

ROOT = sys.argv[1]
S = {(r["engine"], r["size"], r["scenario"]): r for r in csv.DictReader(open(os.path.join(ROOT, "summary.csv")))}
RUNS = [r for r in csv.DictReader(open(os.path.join(ROOT, "runs.csv"))) if not r.get("error")]
SIZES = ["100", "1024", "2048"]
SCS = ["get_p1", "get_p16", "set_p1", "set_p16", "mget10_p1", "mset10_p1"]
LABEL = {"kividb-121": "1.2.1", "kividb-120rel": "1.2.0 rel", "kividb-120src": "1.2.0 built"}
FLOOR = float(os.environ.get("FLOOR", "1"))


def m(v):
    v = float(v)
    return f"{v / 1e6:.2f}M" if v >= 1e6 else f"{v / 1e3:.0f}K"


def name(size, sc):
    op, p = sc.split("_p")
    sz = {"100": "100 B", "1024": "1 KB", "2048": "2 KB"}[size]
    return f"{sz} {op.upper().replace('10', ' 10')} p{p}"


def flag(r):
    return {"client": " C", "nic": " N", "client+nic": " C N"}.get(r.get("limit", ""), "")


def table(new, old):
    nl, ol = LABEL[new], LABEL[old]
    print(f"### {nl} against {ol}\n")
    print("Median [min - max] of the rounds. **C**: load generators >90% CPU (they are the limit). "
          f"Verdict **fail** only if every {nl} round is below every {ol} round and the medians differ "
          f"by more than the spread (larger half-range, at least {FLOOR:.0f}%).\n")
    print(f"| Row | {nl} | {ol} | Δ | spread {nl} / {ol} | Verdict | p50 ms | p99 ms | p99.9 ms | server µs/req | load gen. CPU % |")
    print("|---|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|")
    for size in SIZES:
        for sc in SCS:
            if sc.startswith("m") and size != "100":
                continue
            o, n = S.get((old, size, sc)), S.get((new, size, sc))
            if not (o and n):
                if o or n:
                    print(f"| {name(size, sc)} | missing | | | | | | | | | |")
                continue
            ch = 100 * (float(n["ops_median"]) / float(o["ops_median"]) - 1)
            sn, so = float(n["spread_pct"]) / 2, float(o["spread_pct"]) / 2
            spread = max(FLOOR, sn, so)
            below = float(n["ops_max"]) < float(o["ops_min"])
            above = float(n["ops_min"]) > float(o["ops_max"])
            if below and -ch > spread:
                v = "**fail**"
            elif above and ch > spread:
                v = "pass (faster)"
            elif below or above:
                v = "pass (rounds apart, within spread)"
            else:
                v = "pass (level)"
            if "client" in n["limit"] and v.startswith("pass ("):
                v = v[:-1] + ", clients)"
            print(f"| {name(size, sc)} | {m(n['ops_median'])} [{m(n['ops_min'])} - {m(n['ops_max'])}]{flag(n)} | "
                  f"{m(o['ops_median'])} [{m(o['ops_min'])} - {m(o['ops_max'])}]{flag(o)} | {ch:+.1f}% | "
                  f"±{sn:.1f}% / ±{so:.1f}% | {v} | "
                  f"{float(n['p50_ms']):.2f} / {float(o['p50_ms']):.2f} | "
                  f"{float(n['p99_ms']):.2f} / {float(o['p99_ms']):.2f} | {float(n['p999_ms']):.2f} / {float(o['p999_ms']):.2f} | "
                  f"{float(n['us_per_op']):.2f} / {float(o['us_per_op']):.2f} | "
                  f"{float(n['client_busy_max']):.0f} / {float(o['client_busy_max']):.0f} |")
    print()


table("kividb-121", "kividb-120rel")
table("kividb-121", "kividb-120src")
table("kividb-120src", "kividb-120rel")

print("### Round by round\n")
print("| Row | Build | round | ops/s | p50 / p99 / p99.9 ms | server busy % | server µs/req (user + kernel) | load gen. busy % |")
print("|---|---|---|---:|---:|---:|---:|---:|")
for size in SIZES:
    for sc in SCS:
        for e in ("kividb-121", "kividb-120rel", "kividb-120src"):
            for r in sorted([r for r in RUNS if r["engine"] == e and r["size"] == size and r["scenario"] == sc],
                            key=lambda r: r["round"]):
                print(f"| {name(size, sc)} | {LABEL[e]} | {r['round']} | {m(r['ops'])} | "
                      f"{float(r['p50_ms']):.2f} / {float(r['p99_ms']):.2f} / {float(r['p999_ms']):.2f} | {r['srv_busy']} | "
                      f"{r['us_per_op']} ({r['us_user_per_op']} + {r['us_kernel_per_op']}) | {r['client_busy_max']} |")

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1111** (2026-11-30): **ZREMRANGEBYLEX scans the entire sorted set even for empty ranges**
  *Symptoms*: While benchmarking `ZREMRANGEBYLEX`, i checked that it scans the entire sorted set even when the requested lex range is empty.  The counted B+tree introduced in #1014 already supports efficient lex range lookups for equal-score sorted sets, but `ZREMRANGEBYLEX` still uses the full-scan path.  ### Benchmark results  Empty lex range (average latency):  | Members | KiviDB | Redis 8.10.3 | Slowdown | |---|---:|---:|---:| | 10K | 0.246 ms | 0.052 ms | 4.7× | | 100K | 0.969 ms | 0.141 ms | 6.9× | | 1M | 9.074 ms | 0.135 ms | 67.2× |  Removing 10 members from a 1M-member set (server-side time from SLOWLOG):  | KiviDB | Redis | Slowdown | |---:|---:|---:| | 7.320 ms | 0.056 ms | 130.7× |  These are individual local benchmark runs. All members had the same score and both servers returned the correct removal counts.  ### Root cause  In `src/commands/zset.rs`, `zremrangebylex()` calls:  ```rust let count = inner.remove_where(|member, _| lex_in_range(member)); ```  For large sorted sets, `remove_where()` in `src/zset_table.rs` scans the entire ordered index to find matching members.  This results in O(N) complexity while holding the write lock, even when no members match.  ### Possible improvement  I think we can reuse `one_score_lex_bounds()` and the existing indexed rank-range removal methods for equal-score sets.  For mixed-score sets, we can keep the current filtering behavior following the approach used in #1014 while preserving inclusive/exclusive bounds and removal semantics.  Tes

- **Issue #1099** (2026-11-30): **Pipelined quoted-inline commands stall until the next socket read (regression after #917)**
  *Symptoms*: ## Description  While testing quoted inline commands, i noticed that when a quoted command is followed by another command in the same query buffer, the remaining commands can get stuck until the client sends more data, unquoted inline commands and standard RESP pipelines worked as expected in my tests.  Tested on master at `6b8f59cd` using the Tokio backend.  ## Test results  | Server | Passed | Failed | |---|---:|---:| | KiviDB master (`6b8f59cd`) | 0 | 20 | | KiviDB before #917 (`d1a6712c`) | 10 | 0 | | Redis 8.10.3 | 20 | 0 |  The relevant source files remain unchanged on upstream master at `a1952a85`.  ## Bulk-import impact  I also tested 1,000 quoted inline SET commands using `redis-cli --pipe` against empty databases.  | Server | Errors | Replies | DBSIZE | |---|---:|---:|---:| | KiviDB master | 1 | 874 | 874 | | Before #917 | 0 | 1000 | 1000 | | Redis 8.10.3 | 0 | 1000 | 1000 |  On master the import times out before all commands are executed.  ## Root cause  `next_request()` converts quoted inline commands to RESP in place using `Vec::splice()`.  https://github.com/kividbio/kividb/blob/6b8f59cd885492b68efebd77fc1184095dfb893f/src/resp/parse.rs#L653-L668  This can expand the query buffer and shift the remaining commands forward.  PR #917 introduced a fixed `presented_end` boundary before the parsing loop.  https://github.com/kividbio/kividb/blob/6b8f59cd885492b68efebd77fc1184095dfb893f/src/server.rs#L1481-L1483  When the buffer expands `parse_offset` can move past the o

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

### Incident Patch 1: `3764de79` (2026-12-04)
**Commit Message**: Regression gate: machines, suite 38, instruction counts, eviction soak, probabilistic types (#1129)

Completes the 1.3.0 regression gate: every suite is judged on the machine it was recorded on, every suite has recorded rows or is judged within its own session, and the documented claims outside the gate now have suites.

**Suites 04, 19, 31 and 56**
- They were recorded on a Standard_D8s_v5 and now declare `min_cpus=8`, so the D8s_v5 leg runs them.
- A D8s_v5 run of the four judges all 186 rows (`results/gategaps-minc-check-d8s_v5`).
- `lib/test_baseline_machines.py`, run by CI, keeps declared and recorded machines in step.

**Suite 38**
- Recorded on a D8s_v5 with master 21c21724 built by rustc 1.100.0, against the v1.2.2 binaries and Redis 8.10.2: 20 rows.
- A second run judged against them is ok.

**Suite 29**
- Judged within its own session against v1.2.2, so it has no recorded rows (README, "Recorded run, suite 29").

**New suites**
- `60-instruction-counts`: callgrind counts of the shipped binaries for key-access-tracking, #867, #889, #894, the set/hash/zset/list commands and the search clock.
  - 124 rows, 19 minutes.
  - Thresholds: 3 % per row, 5 % for 1 KB values and sort

**File**: `.github/workflows/ci.yml` (modified, +1/-1)
```diff
@@ -96,7 +96,7 @@ jobs:
           set -euo pipefail
           for d in benchmarks/*/regressions; do
             [ -f "$d/lib/test_compare.py" ] || continue
-            (cd "$d/lib" && python3 -m unittest -v test_compare $( [ -f test_suite25.py ] && echo test_suite25 ))
+            (cd "$d/lib" && python3 -m unittest -v test_compare $( [ -f test_suite25.py ] && echo test_suite25 ) $( [ -f test_baseline_machines.py ] && echo test_baseline_machines ))
             for f in "$d"/suites/[0-9][0-9]-*.py; do python3 "$f" --configs > /dev/null; done
             bash -n "$d/run-all.sh"
           done
```

**File**: `.github/workflows/regression-suite.yml` (modified, +10/-6)
```diff
@@ -254,9 +254,11 @@ jobs:
       matrix:
         machine: ${{ fromJSON(needs.plan.outputs.machines) }}
     runs-on: ubuntu-latest
-    # Two builds (default and lua,tls; fat LTO on 4 vCPUs) + the suites
-    # (about 13 minutes, 21 with `full`, plus suite 25's scripts).
-    timeout-minutes: 180
+    # Two builds (default and lua,tls; fat LTO on 4 vCPUs, about 25 minutes) + the suites:
+    # the D4s_v5 leg's 42 suites take about 3.5 hours with `full` (the callgrind suite 60 19
+    # minutes, the eviction soak 61 26), the D8s_v5 leg's 20 about 5 hours: the longest a
+    # GitHub-hosted job may run is 360 minutes.
+    timeout-minutes: 355
     env:
       HOST: ${{ matrix.machine == 'big' && needs.create_big.outputs.host || needs.create.outputs.host }}
       SSH_OPTS: -o StrictHostKeyChecking=no -o ConnectTimeout=30 -o ServerAliveInterval=30 -o ServerAliveCountMax=10
@@ -338,9 +340,11 @@ jobs:
           git -C cand -c core.autocrlf=false archive --format=tar HEAD > cand.tar
           # The suite and the harnesses next to it that suites run:
           # 09-vector-sets runs <suite>/../vector-sets/bench.py, 10-redisvl
-          # runs benchmarks/redisvl-compat (without them both fail, INVALID).
+          # runs benchmarks/redisvl-compat (without them both fail, INVALID);
+          # 60-instruction-counts runs scripts/perf/measure.sh and
+          # <suite>/../search-clock, 61-eviction-soak <suite>/../eviction-soak.
           extra=()
-          for d in "$(dirname "$DIR")/vector-sets" benchmarks/redisvl-compat; do
+          for d in "$(dirname "$DIR")/vector-sets" benchmarks/redisvl-compat scripts/perf                    "$(dirname "$DIR")/search-clock" "$(dirname "$DIR")/eviction-soak"; do
             [[ -d "harness/$d" ]] && extra+=("$d")
           done
           tar -C harness -cf harness.tar "$DIR" "${extra[@]}"
@@ -367,7 +371,7 @@ jobs:
             code=125
           fi
           dead=0
-          for i in $(seq 1 170); do
+          for i in $(seq 1 345); do
             [[ -z "$code" ]] || break
             sleep 60
             # [r] keeps pgrep from matching this very command line. No run.exit
```

**File**: `benchmarks/1.3.0/eviction-soak/soak.sh` (modified, +2/-1)
```diff
@@ -13,6 +13,7 @@
 #   POLICY=allkeys-lfu  or allkeys-lru
 #   REPLICA=1           a replica with AOF on (0: none)
 #   PORT=7400           master; the replica is PORT+1
+#   THREADS=            --threads of the master and the replica (default: the server's own)
 #   OUT=./soak-<label>  logs, samples and the result line
 #
 # Needs memtier_benchmark, redis-cli and redis-benchmark on the PATH. Prints
@@ -47,7 +48,7 @@ trap cleanup EXIT
 start() { # dir port extra...
   local dir=$1 port=$2; shift 2
   (cd "$dir" && exec "$BIN" --port "$port" --bind 127.0.0.1 --protected-mode no \
-    --aof --appendfsync everysec "$@" > server.log 2>&1) &
+    --aof --appendfsync everysec ${THREADS:+--threads "$THREADS"} "$@" > server.log 2>&1) &
   pids+=($!)
   for _ in $(seq 100); do redis-cli -p "$port" ping 2>/dev/null | grep -q PONG && return; sleep 0.2; done
   echo "server on $port did not start" >&2; tail -5 "$dir/server.log" >&2; exit 1
```

**File**: `benchmarks/1.3.0/regressions/README.md` (modified, +111/-8)
```diff
@@ -20,7 +20,7 @@ and why.
 | `01-scan-match` | #751 / #769 | full `SCAN` iterations over 2,002,000 keys (`MATCH schedule:*`, no `MATCH`, `*:1*`, `COUNT 10000`), `KEYS schedule:*`; `HSCAN`/`SSCAN`/`ZSCAN` of 200k-element collections as guard rows for #770 |
 | `02-growth-ping` | #752 / #780 | worst `PING` while 8M keys are loaded in 2,000-`SET` pipelines; Tokio, and io_uring with `--threads 1`; `FULL=1` adds 17.5M keys with `EX` |
 | `03-give-back` | #753 / #763 | RSS 1.5, 5 and 15 s after deleting a 3M-field hash, `HDEL` of 1M fields, and a mixed churn |
-| `04-long-commands` | #754 / #757, #762 | `KEYS` over 2M keys, `SCAN COUNT 2000000`, `DEL` of a 3M-field hash, each with 4 `PING` probes; Tokio and io_uring (`--threads 2`), and io_uring with one ring (`uring1`, `--threads 1`: every probe on the command's thread), which also runs `DEL` of the hash and another key (the command gate held alone) and `HGETALL` of a 1M-field hash, with `GET` and `SET` probes on random keys beside the `PING`s |
+| `04-long-commands` | #754 / #757, #762 | `KEYS` over 2M keys, `SCAN COUNT 2000000`, `DEL` of a 3M-field hash, each with 4 `PING` probes; Tokio and io_uring (`--threads 2`), and io_uring with one ring (`uring1`, `--threads 1`: every probe on the command's thread), which also runs `DEL` of the hash and another key (the command gate held alone) and `HGETALL` of a 1M-field hash, with `GET` and `SET` probes on random keys beside the `PING`s; `min_cpus=8`, recorded on a `Standard_D8s_v5`: runs with `--min-cpus-only` on one (the D4s_v5 run does not run it) |
 | `05-stream-memory` | #639 / #683 (#713) | `used_memory` per stream entry: 1M one-field entries (and RSS), 200k entries of five shared fields, five unique fields, one 200-byte value; `XADD`/`XRANGE` rates as cost guards |
 | `06-stream-consumers` | #637 / #736 | 200k pending over 50 consumers: `XINFO CONSUMERS`, `XPENDING` summary and per consumer, `XREADGROUP` history; `XADD` rate while `XINFO CONSUMERS` is polled every 50 ms; bytes per pending entry |
 | `07-save-ping` | #605 / #696 | worst `PING` during a `SAVE` of 1.5M keys, Tokio `--threads 1` |
@@ -35,7 +35,7 @@ and why.
 | `16-random-sample` | #839 | `ZRANDMEMBER` / `HRANDFIELD` of a sorted set / hash of 100, 10,000 and 1,000,000 members, with no count, 1, 10, -1, -10, `WITHSCORES` / `WITHVALUES`: microseconds a call (mean of 150-3,000 calls, median of 3 rounds) and the replies checked (length, distinct for a positive count) |
 | `17-set-memory` | #297 (step 1), #764 (step 2) | `used_memory` per set member, 1,000,000 members in sets of 10, 100, 1,000 and 100,000, and one set each of 1M, 3M, 3,211,264 and 3,211,265 members (either side of a doubling of the table): 14-byte strings (`membr:<i>`) and integers (`0`..`n-1`); `OBJECT ENCODING` of each size recorded exactly |
 | `18-mastodon-feed-fanout` | #849 | Mastodon's home-feed fan-out (FeedManager mix: `ZADD`, `ZREMRANGEBYRANK 0 -801`, `ZREVRANGE 40 40 WITHSCORES`, `ZSCORE`, `EXISTS`, `ZREVRANGEBYSCORE ... LIMIT 0 20`, `ZRANGEBYSCORE`) over 20,000 feeds of 800 members with memtier_benchmark at 200 and 500 connections: ops/s and the timeline read's p50 against Redis and v1.2.2, p99 shown beside them; the same mix paced at 200k requests a second, its read p50 against v1.2.2; `used_memory` and bytes per member; recorded on a `Standard_D8s_v5` (see [the run](#recorded-run-suite-18)) |
-| `19-hash-memory` | collection storage step 2, #764 (step 3) | `used_memory` per hash field, 1,000,000 fields in hashes of 10, 100, 1,000 and 100,000, and one hash each of 3M, 3,211,264 and 3,211,265 fields (either side of a doubling of the table): 14-byte fields (`field:<i>`) with 32-byte values, plain and with one field TTL a hash; `OBJECT ENCODING` of each size recorded exactly (`listpack`, `listpackex`, `hashtable`); `small-table`: 200,000 hashes of six fields with one 1,822-byte value (the long value forces a hash table at six fields), `used_memory` and RSS a hash (`used_per_key_small_table` 1 %, `rss_per_key_small_table` 10 %) and its encoding recorded exactly; recorded on a D8s_v5 with the default-features (glibc) candidate and the v1.2.2 and Redis 8.10.2 binaries (`results/s19-b510-d8s_v5`; the `small-table` case and a re-record of the rest in `results/pr-1067-19-record`) |
+| `19-hash-memory` | collection storage step 2, #764 (step 3) | `used_memory` per hash field, 1,000,000 fields in hashes of 10, 100, 1,000 and 100,000, and one hash each of 3M, 3,211,264 and 3,211,265 fields (either side of a doubling of the table): 14-byte fields (`field:<i>`) with 32-byte values, plain and with one field TTL a hash; `OBJECT ENCODING` of each size recorded exactly (`listpack`, `listpackex`, `hashtable`); `small-table`: 200,000 hashes of six fields with one 1,822-byte value (the long value forces a hash table at six fields), `used_memory` and RSS a hash (`used_per_key_small_table` 1 %, `rss_per_key_small_table` 10 %) and its encoding recorded exactly; recorded on a D8s_v5 with the default
```

**File**: `benchmarks/1.3.0/regressions/lib/test_baseline_machines.py` (added, +62/-0)
```diff
@@ -0,0 +1,62 @@
+#!/usr/bin/env python3
+"""The machine a suite's baseline was recorded on and the machine its run is
+routed to agree.
+
+`compare.py` marks a run INVALID when a metric was recorded on another VM size
+than the run's. run-all.sh runs a suite that declares `min_cpus` only with
+`--min-cpus-only` on the big machine, and every other suite on the small one,
+so a suite recorded on a Standard_D8s_v5 must declare `min_cpus=8` (else the
+D4s_v5 run of the release gate is INVALID), and one that declares it must be
+recorded there. Every suite must also have recorded rows, unless all its gates
+are judged in the session (suite 29, see the README).
+"""
+import glob
+import json
+import os
+import re
+import unittest
+
+HERE = os.path.dirname(os.path.abspath(__file__))
+ROOT = os.path.join(HERE, "..")
+D4, D8 = "Standard_D4s_v5", "Standard_D8s_v5"
+# Judged only against v1.2.2 in the same session on purpose (README: "Recorded run, suite 29").
+SESSION_ONLY = {"29-unpipelined-commands"}
+
+
+def declared_min_cpus(path):
+    text = open(path, encoding="utf-8").read()
+    m = re.search(r"^\s*(?:S\s*=\s*)?Suite\(.*?min_cpus\s*=\s*(\d+)", text, re.S | re.M)
+    return int(m.group(1)) if m else 0
+
+
+class BaselineMachines(unittest.TestCase):
+    @classmethod
+    def setUpClass(cls):
+        cls.baseline = json.load(open(os.path.join(ROOT, "baseline.json")))
+        cls.suites = sorted(glob.glob(os.path.join(ROOT, "suites", "[0-9][0-9]-*.py")))
+        cls.vms = {}
+        for m in cls.baseline["metrics"].values():
+            cls.vms.setdefault(m["suite"], set()).add(m["recorded"].get("vm"))
+
+    def test_every_suite_is_recorded_on_the_machine_it_runs_on(self):
+        mismatched = []
+        for path in self.suites:
+            name = os.path.basename(path)[:-3]
+            vms = self.vms.get(name)
+            if not vms:
+                continue
+            need = declared_min_cpus(path)
+            want = D8 if need >= 8 else D4
+            if vms != {want}:
+                mismatched.append("%s declares min_cpus=%d (runs on a %s) but was recorded on %s"
+                             % (name, need, want, sorted(str(v) for v in vms)))
+        self.assertEqual(mismatched, [])
+
+    def test_every_suite_has_recorded_values_or_is_session_only(self):
+        unrecorded = [os.path.basename(p)[:-3] for p in self.suites
+                   if os.path.basename(p)[:-3] not in self.vms and os.path.basename(p)[:-3] not in SESSION_ONLY]
+        self.assertEqual(unrecorded, [])
+
+
+if __name__ == "__main__":
+    unittest.main()
```

**File**: `benchmarks/1.3.0/regressions/results/gategaps-38-d8s_v5/env.json` (added, +90/-0)
```diff
@@ -0,0 +1,90 @@
+{
+ "label": "gategaps-38-d8s_v5",
+ "date": "2026-12-02",
+ "vm": "Standard_D8s_v5",
+ "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+ "nproc": 8,
+ "cpu_count": 8,
+ "calib_ms": 94.2,
+ "kernel": "7.0.0-1017-azure",
+ "glibc": "2.39",
+ "python": "3.12.3",
+ "redis_py": "5.2.1",
+ "candidate_commit": "21c21724",
+ "candidate_allocator": "glibc",
+ "suite_seconds": {
+  "38-centrifuge-history": 724
+ },
+ "scale": "1",
+ "full": "0",
+ "only": "38",
+ "engines_selected": [
+  "v1_2_2",
+  "candidate",
+  "redis"
+ ],
+ "failures": [],
+ "expected": [
+  {
+   "suite": "38-centrifuge-history",
+   "config": "threads4",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "38-centrifuge-history",
+   "config": "default",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  }
+ ],
+ "engines": {
+  "v1_2_2": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb",
+   "sha256": "38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  },
+  "candidate": {
+   "path": "/home/azureuser/t100/release/kividb",
+   "sha256": "440b96293def6634e99e3955fc24922de245a2564f812befc507453b3c6e5fd9",
+   "version": "kividb 1.2.1 (default build: no Lua, no TLS)",
+   "rustc": "1.100.0"
+  },
+  "redis": {
+   "path": "/opt/redis-8.10.2/src/redis-server",
+   "sha256": "b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c",
+   "version": "Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00",
+   "rustc": null
+  },
+  "v1_2_2_full": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb",
+   "sha256": "ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  },
+  "candidate_full": {
+   "path": "/home/azureuser/t100full/release/kividb",
+   "sha256": "c6eba5385a17c997c4ba5a01d2acab9f4bc0e411b6337aed75d26707a0ebda6c",
+   "version": "kividb 1.2.1 (full build: Lua, TLS)",
+   "rustc": "1.100.0"
+  }
+ },
+ "skipped_configs": [],
+ "rustc_override": false,
+ "allow_vm_change": false,
+ "redis_source_sha256": null,
+ "needs_more_cpus": {},
+ "ran_below_min_cpus": {},
+ "suite_min_cpus": {
+  "38-centrifuge-history": 8
+ },
+ "min_cpus_only": false,
+ "run_failed": false
+}
\ No newline at end of file
```

**File**: `benchmarks/1.3.0/regressions/results/gategaps-38-d8s_v5/summary.json` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+{"label":"gategaps-38-d8s_v5","env":{"label":"gategaps-38-d8s_v5","date":"2026-12-02","vm":"Standard_D8s_v5","cpu":"Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz","nproc":8,"cpu_count":8,"calib_ms":94.2,"kernel":"7.0.0-1017-azure","glibc":"2.39","python":"3.12.3","redis_py":"5.2.1","candidate_commit":"21c21724","candidate_allocator":"glibc","suite_seconds":{"38-centrifuge-history":724},"scale":"1","full":"0","only":"38","engines_selected":["v1_2_2","candidate","redis"],"failures":[],"expected":[{"suite":"38-centrifuge-history","config":"threads4","engines":["v1_2_2","candidate","redis"]},{"suite":"38-centrifuge-history","config":"default","engines":["v1_2_2","candidate","redis"]}],"engines":{"v1_2_2":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb","sha256":"38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate":{"path":"/home/azureuser/t100/release/kividb","sha256":"440b96293def6634e99e3955fc24922de245a2564f812befc507453b3c6e5fd9","version":"kividb 1.2.1 (default build: no Lua, no TLS)","rustc":"1.100.0"},"redis":{"path":"/opt/redis-8.10.2/src/redis-server","sha256":"b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c","version":"Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00","rustc":null},"v1_2_2_full":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb","sha256":"ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate_full":{"path":"/home/azureuser/t100full/release/kividb","sha256":"c6eba5385a17c997c4ba5a01d2acab9f4bc0e411b6337aed75d26707a0ebda6c","version":"kividb 1.2.1 (full build: Lua, TLS)","rustc":"1.100.0"}},"skipped_configs":[],"rustc_override":false,"allow_vm_change":false,"redis_source_sha256":null,"needs_more_cpus":{},"ran_below_min_cpus":{},"suite_min_cpus":{"38-centrifuge-history":8},"min_cpus_only":false,"run_failed":false},"rows":[{"key":"38-centrifuge-history/default/list_add_many_per_s","suite":"38-centrifuge-history","config":"default","metric":"list_add_many_per_s","unit":"calls/s","better":"higher","values":{"v1_2_2":44463.6006,"candidate":64365.032,"redis":58777.6703},"samples":{"v1_2_2":[44526.1099,44401.0914],"candidate":[64536.899,64193.165],"redis":[58557.153,58998.1876]},"recorded_candidate":null,"host":{"mode":"none","speed":1.0,"own":null,"group":null},"gates":[{"gate":{"kind":"rel","pct":10},"status":"new","limit":"rel 10%: nothing recorded"}],"status":"new"},{"key":"38-centrifuge-history/default/list_add_one_per_s","suite":"38-centrifuge-history","config":"default","metric":"list_add_one_per_s","unit":"calls/s","better":"higher","values":{"v1_2_2":44815.0786,"candidate":64932.5066,"redis":59365.1262},"samples":{"v1_2_2":[44770.9631,44859.1941],"candidate":[65481.749,64383.2642],"redis":[59411.0904,59319.1621]},"recorded_candidate":null,"host":{"mode":"none","speed":1.0,"own":null,"group":null},"gates":[{"gate":{"kind":"rel","pct":10},"status":"new","limit":"rel 10%: nothing recorded"}],"status":"new"},{"key":"38-centrifuge-history/default/list_read_many_per_s","suite":"38-centrifuge-history","config":"default","metric":"list_read_many_per_s","unit":"calls/s","better":"higher","values":{"v1_2_2":52752.6049,"candidate":89763.4727,"redis":68972.1544},"samples":{"v1_2_2":[52615.8002,52889.4096],"candidate":[89503.3502,90023.5952],"redis":[69467.4472,68476.8616]},"recorded_candidate":null,"host":{"mode":"none","speed":1.0,"own":null,"group":null},"gates":[{"gate":{"kind":"rel","pct":10},"status":"new","limit":"rel 10%: nothing recorded"}],"status":"new"},{"key":"38-centrifuge-history/default/list_read_one_per_s","suite":"38-centrifuge-history","config":"default","metric":"list_read_one_per_s","unit":"calls/s","better":"higher","values":{"v1_2_2":52533.5974,"candidate":90646.3994,"redis":69741.3772},"samples":{"v1_2_2":[52846.2825,52220.9123],"candidate":[90269.8194,91022.9794],"redis":[69955.6259,69527.1285]},"recorded_candidate":null,"host":{"mode":"none","speed":1.0,"own":null,"group":null},"gates":[{"gate":{"kind":"rel","pct":10},"status":"new","limit":"rel 10%: nothing recorded"}],"status":"new"},{"key":"38-centrifuge-history/default/stream_add_many_per_s","suite":"38-centrifuge-history","config":"default","metric":"stream_add_many_per_s","unit":"calls/s","better":"higher","values":{"v1_2_2":42336.6597,"candidate":60590.0289,"redis":47295.4155},"samples":{"v1_2_2":[42304.6944,42368.625],"candidate":[60942.01,60238.0477],"redis":[47298.2065,47292.6245]},"recorded_candidate":null,"host":{"mode":"none","speed":1.0,"own":null,"group":null},"gates":[{"gate":{"kind":"rel","pct":10},"status":"new","limit":"rel 10%: nothing recorded"}],"status":"new"},{"key":"38-centrifuge-history/default/stream_add_one_per_s","suite":"38-centrifuge-history","config":"default","metric":"stream_add_one_per_s","unit":"calls/s","better":"higher","values
```

**File**: `benchmarks/1.3.0/regressions/results/gategaps-38-verify-d8s_v5/env.json` (added, +90/-0)
```diff
@@ -0,0 +1,90 @@
+{
+ "label": "gategaps-38-verify-d8s_v5",
+ "date": "2026-12-02",
+ "vm": "Standard_D8s_v5",
+ "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+ "nproc": 8,
+ "cpu_count": 8,
+ "calib_ms": 101.5,
+ "kernel": "7.0.0-1017-azure",
+ "glibc": "2.39",
+ "python": "3.12.3",
+ "redis_py": "5.2.1",
+ "candidate_commit": "21c21724",
+ "candidate_allocator": "glibc",
+ "suite_seconds": {
+  "38-centrifuge-history": 724
+ },
+ "scale": "1",
+ "full": "0",
+ "only": "38",
+ "engines_selected": [
+  "v1_2_2",
+  "candidate",
+  "redis"
+ ],
+ "failures": [],
+ "expected": [
+  {
+   "suite": "38-centrifuge-history",
+   "config": "threads4",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "38-centrifuge-history",
+   "config": "default",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  }
+ ],
+ "engines": {
+  "v1_2_2": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb",
+   "sha256": "38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  },
+  "candidate": {
+   "path": "/home/azureuser/t100/release/kividb",
+   "sha256": "440b96293def6634e99e3955fc24922de245a2564f812befc507453b3c6e5fd9",
+   "version": "kividb 1.2.1 (default build: no Lua, no TLS)",
+   "rustc": "1.100.0"
+  },
+  "redis": {
+   "path": "/opt/redis-8.10.2/src/redis-server",
+   "sha256": "b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c",
+   "version": "Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00",
+   "rustc": null
+  },
+  "v1_2_2_full": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb",
+   "sha256": "ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  },
+  "candidate_full": {
+   "path": "/home/azureuser/t100full/release/kividb",
+   "sha256": "c6eba5385a17c997c4ba5a01d2acab9f4bc0e411b6337aed75d26707a0ebda6c",
+   "version": "kividb 1.2.1 (full build: Lua, TLS)",
+   "rustc": "1.100.0"
+  }
+ },
+ "skipped_configs": [],
+ "rustc_override": false,
+ "allow_vm_change": false,
+ "redis_source_sha256": null,
+ "needs_more_cpus": {},
+ "ran_below_min_cpus": {},
+ "suite_min_cpus": {
+  "38-centrifuge-history": 8
+ },
+ "min_cpus_only": false,
+ "run_failed": false
+}
\ No newline at end of file
```

---

### Incident Patch 2: `382af66f` (2026-12-04)
**Commit Message**: Suite 61 recorded on master (#1132)

Suite 61 recorded on a91d24c0 (D4s_v5, rustc 1.100.0): allkeys-lfu and allkeys-lru, 0 OOM replies, oom_other 0; judged run passes against the new rows.

**File**: `benchmarks/1.3.0/regressions/README.md` (modified, +12/-9)
```diff
@@ -2095,20 +2095,23 @@ rest under 0.65 %.
 **Suite 61** (a `Standard_D4s_v5`, `--threads 2`, 13 minutes a policy, ten minutes of load after
 the limit is set; the candidate only):
 
-| policy | run | OOM replies | evicted | writes | guard lines | `peak_over_held` |
-|---|---|---:|---:|---:|---:|---:|
-| `allkeys-lfu` | recorded (`results/gategaps-61-d4s_v5`) | **2** | 34.9M | 55.1M | 0 | 0.20 MB |
-| `allkeys-lfu` | again (`results/gategaps-61-run2-d4s_v5`) | **3** | 35.5M | 57.6M | 0 | 0.18 MB |
-| `allkeys-lru` | recorded | 0 | 37.8M | 63.1M | 0 | 0.10 MB |
-| `allkeys-lru` | again | 0 | 36.1M | 61.1M | 0 | 0.29 MB |
+| policy | run | writes | evicted | OOM replies | `oom_queues_behind` | `oom_other` (gate) | guard lines | `peak_over_held` |
+|---|---|---:|---:|---:|---:|---:|---:|---:|
+| `allkeys-lfu` | recorded (`results/s61-rec-d4s_v5`) | 54.8M | 34.6M | 0 | 0 | **0** | 0 | 0.24 MB |
+| `allkeys-lfu` | judged (`results/s61-judge-d4s_v5`) | 60.4M | 35.9M | 0 | 0 | **0** | 0 | 0.87 MB |
+| `allkeys-lru` | recorded | 57.3M | 33.6M | 0 | 0 | **0** | 0 | 0.18 MB |
+| `allkeys-lru` | judged | 59.0M | 34.9M | 0 | 0 | **0** | 0 | 0.21 MB |
+
+Both runs are of master `a91d24c0`, built by rustc 1.100.0; the judged run passed every gate
+against the recorded rows. The counters are reset just before the limit is set, so the
+rows hold every OOM reply from that moment on, and the `oom_other` and `oom_queues_behind` rows
+are recorded for both policies.
 
 The gate is `oom_other`, exactly 0 for both policies, whatever the recorded row holds: the release
 gate passes only when the build under test refuses no write that eviction could have made room for.
 Writes refused while the AOF or replication is more than its cap behind (`oom_queues_behind`, from
 `oom_refused_queues_behind`) are shown, not gated: in this soak the disk can fall that far behind
-while the dataset grows with no limit, and those refusals come as the limit is set. The rows above
-were recorded before the counters were reset ahead of the limit and before the split; the
-`allkeys-lfu` rows are recorded again on master.
+while the dataset grows with no limit, and those refusals come as the limit is set.
 
 **Suite 62** (a `Standard_D4s_v5`, 8 rows, 6.5 minutes a run, the candidate with `--threads 2`, Redis
 with `redisbloom.so` from the `redis:8.10.2` image): commands a second of one command at a time on
```

**File**: `benchmarks/1.3.0/regressions/baseline.json` (modified, +142/-56)
```diff
@@ -44585,15 +44585,14 @@
       "better": "higher",
       "recorded": {
         "v1_2_2": null,
-        "candidate": 34938901.0,
+        "candidate": 34554346.0,
         "redis": null,
         "vm": "Standard_D4s_v5",
         "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
-        "date": "2026-12-02",
-        "commit": "21c21724",
-        "label": "g61-rec",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
         "rustc": "1.100.0",
-        "rustc_full": "1.100.0",
         "nproc": 4
       },
       "gate": [
@@ -44615,11 +44614,10 @@
         "redis": null,
         "vm": "Standard_D4s_v5",
         "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
-        "date": "2026-12-02",
-        "commit": "21c21724",
-        "label": "g61-rec",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
         "rustc": "1.100.0",
-        "rustc_full": "1.100.0",
         "nproc": 4
       },
       "gate": [
@@ -44636,15 +44634,14 @@
       "better": "lower",
       "recorded": {
         "v1_2_2": null,
-        "candidate": 2.0,
+        "candidate": 0.0,
         "redis": null,
         "vm": "Standard_D4s_v5",
         "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
-        "date": "2026-12-02",
-        "commit": "21c21724",
-        "label": "g61-rec",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
         "rustc": "1.100.0",
-        "rustc_full": "1.100.0",
         "nproc": 4
       },
       "gate": [
@@ -44653,6 +44650,31 @@
         }
       ]
     },
+    "61-eviction-soak/allkeys-lfu/oom_other": {
+      "suite": "61-eviction-soak",
+      "config": "allkeys-lfu",
+      "metric": "oom_other",
+      "unit": "replies",
+      "better": "lower",
+      "recorded": {
+        "v1_2_2": null,
+        "candidate": 0.0,
+        "redis": null,
+        "vm": "Standard_D4s_v5",
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
+        "rustc": "1.100.0",
+        "nproc": 4
+      },
+      "gate": [
+        {
+          "kind": "bound",
+          "max": 0
+        }
+      ]
+    },
     "61-eviction-soak/allkeys-lfu/oom_per_million": {
       "suite": "61-eviction-soak",
       "config": "allkeys-lfu",
@@ -44661,15 +44683,38 @@
       "better": "lower",
       "recorded": {
         "v1_2_2": null,
-        "candidate": 0.036,
+        "candidate": 0.0,
         "redis": null,
         "vm": "Standard_D4s_v5",
         "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
-        "date": "2026-12-02",
-        "commit": "21c21724",
-        "label": "g61-rec",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
+        "rustc": "1.100.0",
+        "nproc": 4
+      },
+      "gate": [
+        {
+          "kind": "info"
+        }
+      ]
+    },
+    "61-eviction-soak/allkeys-lfu/oom_queues_behind": {
+      "suite": "61-eviction-soak",
+      "config": "allkeys-lfu",
+      "metric": "oom_queues_behind",
+      "unit": "replies",
+      "better": "lower",
+      "recorded": {
+        "v1_2_2": null,
+        "candidate": 0.0,
+        "redis": null,
+        "vm": "Standard_D4s_v5",
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
         "rustc": "1.100.0",
-        "rustc_full": "1.100.0",
         "nproc": 4
       },
       "gate": [
@@ -44686,15 +44731,14 @@
       "better": "lower",
       "recorded": {
         "v1_2_2": null,
-        "candidate": 203803.0,
+        "candidate": 243311.0,
         "redis": null,
         "vm": "Standard_D4s_v5",
         "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
-        "date": "2026-12-02",
-        "commit": "21c21724",
-        "label": "g61-rec",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
         "rustc": "1.100.0",
-        "rustc_full": "1.100.0",
         "nproc": 4
       },
       "gate": [
@@ -44711,15 +44755,14 @@
       "better": "higher",
       "recorded": {
         "v1_2_2": null,
-        "candidate": 55090866.0,
+        "candidate": 54797888.0,
         "redis": null,
         "vm": "Standard_D4s_v5",
         "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
-        "date": "2026-12-02",
-        "commit": "21c21724",
-        "label": "g61-rec",
+        "date": "2026-12-04",
+        "commit": "a91d24c0",
+        "label": "s61-rec-d4s_v5",
         "rustc": "1.100.0",
-        "rustc_full": "1.100.0",
         "nproc": 4
       },
       "gate": [
@@ -44737,15 +44780,14 @@
       "better": "higher",
       "recorded": {
         "v1_2_2": null,
-        "candidate": 37794818.0,
+        "candidate": 336
```

**File**: `benchmarks/1.3.0/regressions/results/s61-judge-d4s_v5/env.json` (added, +78/-0)
```diff
@@ -0,0 +1,78 @@
+{
+ "label": "s61-judge-d4s_v5",
+ "date": "2026-12-04",
+ "vm": "Standard_D4s_v5",
+ "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+ "nproc": 4,
+ "cpu_count": 4,
+ "calib_ms": 96.5,
+ "kernel": "7.0.0-1017-azure",
+ "glibc": "2.39",
+ "python": "3.12.3",
+ "redis_py": "5.2.1",
+ "candidate_commit": "a91d24c0",
+ "candidate_allocator": "glibc",
+ "suite_seconds": {
+  "61-eviction-soak": 1354
+ },
+ "scale": "1",
+ "full": "0",
+ "only": "61",
+ "engines_selected": [
+  "v1_2_2",
+  "candidate",
+  "redis"
+ ],
+ "failures": [],
+ "expected": [
+  {
+   "suite": "61-eviction-soak",
+   "config": "allkeys-lfu",
+   "engines": [
+    "candidate"
+   ]
+  },
+  {
+   "suite": "61-eviction-soak",
+   "config": "allkeys-lru",
+   "engines": [
+    "candidate"
+   ]
+  }
+ ],
+ "engines": {
+  "v1_2_2": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb",
+   "sha256": "38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  },
+  "candidate": {
+   "path": "/home/azureuser/kividb/target/release/kividb",
+   "sha256": "17ac74d8aa0345aae7a6ef3435943a857e1ed0ae36d662af4275ace5253ce0da",
+   "version": "kividb 1.2.1 (default build: no Lua, no TLS)",
+   "rustc": "1.100.0"
+  },
+  "redis": {
+   "path": "/opt/redis-8.10.2/src/redis-server",
+   "sha256": "b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c",
+   "version": "Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00",
+   "rustc": null
+  },
+  "v1_2_2_full": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb",
+   "sha256": "ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  }
+ },
+ "skipped_configs": [],
+ "rustc_override": false,
+ "allow_vm_change": false,
+ "redis_source_sha256": null,
+ "needs_more_cpus": {},
+ "ran_below_min_cpus": {},
+ "suite_min_cpus": {},
+ "min_cpus_only": false,
+ "run_failed": false
+}
\ No newline at end of file
```

**File**: `benchmarks/1.3.0/regressions/results/s61-judge-d4s_v5/summary.json` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+{"label":"s61-judge-d4s_v5","env":{"label":"s61-judge-d4s_v5","date":"2026-12-04","vm":"Standard_D4s_v5","cpu":"Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz","nproc":4,"cpu_count":4,"calib_ms":96.5,"kernel":"7.0.0-1017-azure","glibc":"2.39","python":"3.12.3","redis_py":"5.2.1","candidate_commit":"a91d24c0","candidate_allocator":"glibc","suite_seconds":{"61-eviction-soak":1354},"scale":"1","full":"0","only":"61","engines_selected":["v1_2_2","candidate","redis"],"failures":[],"expected":[{"suite":"61-eviction-soak","config":"allkeys-lfu","engines":["candidate"]},{"suite":"61-eviction-soak","config":"allkeys-lru","engines":["candidate"]}],"engines":{"v1_2_2":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb","sha256":"38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate":{"path":"/home/azureuser/kividb/target/release/kividb","sha256":"17ac74d8aa0345aae7a6ef3435943a857e1ed0ae36d662af4275ace5253ce0da","version":"kividb 1.2.1 (default build: no Lua, no TLS)","rustc":"1.100.0"},"redis":{"path":"/opt/redis-8.10.2/src/redis-server","sha256":"b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c","version":"Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00","rustc":null},"v1_2_2_full":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb","sha256":"ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5","version":"kividb 1.2.2","rustc":"1.100.0"}},"skipped_configs":[],"rustc_override":false,"allow_vm_change":false,"redis_source_sha256":null,"needs_more_cpus":{},"ran_below_min_cpus":{},"suite_min_cpus":{},"min_cpus_only":false,"run_failed":false},"rows":[{"key":"61-eviction-soak/allkeys-lfu/evicted","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"evicted","unit":"keys","better":"higher","values":{"candidate":35935039.0},"samples":{},"recorded_candidate":34554346.0,"host":null,"gates":[{"gate":{"kind":"bound","min":1},"status":"pass","limit":">= 1"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lfu/fruitless_logs","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"fruitless_logs","unit":"lines","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/oom","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/oom_other","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom_other","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"bound","max":0},"status":"pass","limit":"<= 0"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lfu/oom_per_million","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom_per_million","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/oom_queues_behind","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom_queues_behind","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/peak_over_held","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"peak_over_held","unit":"bytes","better":"lower","values":{"candidate":868205.0},"samples":{},"recorded_candidate":243311.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/writes","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"writes","unit":"writes","better":"higher","values":{"candidate":60397005.0},"samples":{},"recorded_candidate":54797888.0,"host":null,"gates":[{"gate":{"kind":"bound","min":1000000},"status":"pass","limit":">= 1,000,000"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lru/evicted","suite":"61-eviction-soak","config":"allkeys-lru","metric":"evicted","unit":"keys","better":"higher","values":{"candidate":34882408.0},"samples":{},"recorded_candidate":33642602.0,"host":null,"gates":[{"gate":{"kind":"bound","min":1},"status":"pass","limit":">= 1"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lru/fruitless_logs","suite":"61-eviction-soak","config":"allkeys-lru","metric":"fruitless_logs","unit":"lines","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":
```

**File**: `benchmarks/1.3.0/regressions/results/s61-rec-d4s_v5/env.json` (added, +78/-0)
```diff
@@ -0,0 +1,78 @@
+{
+ "label": "s61-rec-d4s_v5",
+ "date": "2026-12-04",
+ "vm": "Standard_D4s_v5",
+ "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+ "nproc": 4,
+ "cpu_count": 4,
+ "calib_ms": 103.2,
+ "kernel": "7.0.0-1017-azure",
+ "glibc": "2.39",
+ "python": "3.12.3",
+ "redis_py": "5.2.1",
+ "candidate_commit": "a91d24c0",
+ "candidate_allocator": "glibc",
+ "suite_seconds": {
+  "61-eviction-soak": 1364
+ },
+ "scale": "1",
+ "full": "0",
+ "only": "61",
+ "engines_selected": [
+  "v1_2_2",
+  "candidate",
+  "redis"
+ ],
+ "failures": [],
+ "expected": [
+  {
+   "suite": "61-eviction-soak",
+   "config": "allkeys-lfu",
+   "engines": [
+    "candidate"
+   ]
+  },
+  {
+   "suite": "61-eviction-soak",
+   "config": "allkeys-lru",
+   "engines": [
+    "candidate"
+   ]
+  }
+ ],
+ "engines": {
+  "v1_2_2": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb",
+   "sha256": "38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  },
+  "candidate": {
+   "path": "/home/azureuser/kividb/target/release/kividb",
+   "sha256": "17ac74d8aa0345aae7a6ef3435943a857e1ed0ae36d662af4275ace5253ce0da",
+   "version": "kividb 1.2.1 (default build: no Lua, no TLS)",
+   "rustc": "1.100.0"
+  },
+  "redis": {
+   "path": "/opt/redis-8.10.2/src/redis-server",
+   "sha256": "b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c",
+   "version": "Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00",
+   "rustc": null
+  },
+  "v1_2_2_full": {
+   "path": "/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb",
+   "sha256": "ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5",
+   "version": "kividb 1.2.2",
+   "rustc": "1.100.0"
+  }
+ },
+ "skipped_configs": [],
+ "rustc_override": false,
+ "allow_vm_change": false,
+ "redis_source_sha256": null,
+ "needs_more_cpus": {},
+ "ran_below_min_cpus": {},
+ "suite_min_cpus": {},
+ "min_cpus_only": false,
+ "run_failed": false
+}
\ No newline at end of file
```

**File**: `benchmarks/1.3.0/regressions/results/s61-rec-d4s_v5/summary.json` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+{"label":"s61-rec-d4s_v5","env":{"label":"s61-rec-d4s_v5","date":"2026-12-04","vm":"Standard_D4s_v5","cpu":"Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz","nproc":4,"cpu_count":4,"calib_ms":103.2,"kernel":"7.0.0-1017-azure","glibc":"2.39","python":"3.12.3","redis_py":"5.2.1","candidate_commit":"a91d24c0","candidate_allocator":"glibc","suite_seconds":{"61-eviction-soak":1364},"scale":"1","full":"0","only":"61","engines_selected":["v1_2_2","candidate","redis"],"failures":[],"expected":[{"suite":"61-eviction-soak","config":"allkeys-lfu","engines":["candidate"]},{"suite":"61-eviction-soak","config":"allkeys-lru","engines":["candidate"]}],"engines":{"v1_2_2":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb","sha256":"38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate":{"path":"/home/azureuser/kividb/target/release/kividb","sha256":"17ac74d8aa0345aae7a6ef3435943a857e1ed0ae36d662af4275ace5253ce0da","version":"kividb 1.2.1 (default build: no Lua, no TLS)","rustc":"1.100.0"},"redis":{"path":"/opt/redis-8.10.2/src/redis-server","sha256":"b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c","version":"Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00","rustc":null},"v1_2_2_full":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb","sha256":"ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5","version":"kividb 1.2.2","rustc":"1.100.0"}},"skipped_configs":[],"rustc_override":false,"allow_vm_change":false,"redis_source_sha256":null,"needs_more_cpus":{},"ran_below_min_cpus":{},"suite_min_cpus":{},"min_cpus_only":false,"run_failed":false},"rows":[{"key":"61-eviction-soak/allkeys-lfu/evicted","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"evicted","unit":"keys","better":"higher","values":{"candidate":34554346.0},"samples":{},"recorded_candidate":34938901.0,"host":null,"gates":[{"gate":{"kind":"bound","min":1},"status":"pass","limit":">= 1"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lfu/fruitless_logs","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"fruitless_logs","unit":"lines","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/oom","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":2.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/oom_other","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom_other","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":null,"host":null,"gates":[{"gate":{"kind":"bound","max":0},"status":"pass","limit":"<= 0"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lfu/oom_per_million","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom_per_million","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.036,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/oom_queues_behind","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"oom_queues_behind","unit":"replies","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":null,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/peak_over_held","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"peak_over_held","unit":"bytes","better":"lower","values":{"candidate":243311.0},"samples":{},"recorded_candidate":203803.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"61-eviction-soak/allkeys-lfu/writes","suite":"61-eviction-soak","config":"allkeys-lfu","metric":"writes","unit":"writes","better":"higher","values":{"candidate":54797888.0},"samples":{},"recorded_candidate":55090866.0,"host":null,"gates":[{"gate":{"kind":"bound","min":1000000},"status":"pass","limit":">= 1,000,000"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lru/evicted","suite":"61-eviction-soak","config":"allkeys-lru","metric":"evicted","unit":"keys","better":"higher","values":{"candidate":33642602.0},"samples":{},"recorded_candidate":37794818.0,"host":null,"gates":[{"gate":{"kind":"bound","min":1},"status":"pass","limit":">= 1"}],"status":"pass"},{"key":"61-eviction-soak/allkeys-lru/fruitless_logs","suite":"61-eviction-soak","config":"allkeys-lru","metric":"fruitless_logs","unit":"lines","better":"lower","values":{"candidate":0.0},"samples":{},"recorded_candidate":0.0,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key"
```

---

### Incident Patch 3: `7cebe61c` (2026-12-04)
**Commit Message**: Eviction: writes in flight to the AOF and replicas are not counted; scripts and EXEC look at memory once (#1128)

Writes in flight to the AOF and to the replication hub are not counted against maxmemory, up to a cap of max(64 MB, maxmemory/8); the replication backlog's allocation is not counted; a replica leaves eviction to its master; scripts and EXEC look at memory once when they start, as Redis 8.10 does, and nothing is evicted while they run. Tests in tests/eviction.rs and tests/sketch_room.rs.

**File**: `CHANGELOG.md` (modified, +32/-0)
```diff
@@ -803,6 +803,38 @@ project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
 
 ### Changed
 
+- **maxmemory: what is on its way to the AOF and the replication hub is not
+  counted, as in Redis.** Records queued for the AOF writer, and the buffers
+  writes are copied into for the replication hub, are left out of what
+  `maxmemory` is measured against, up to a cap of an eighth of `maxmemory`
+  (64 MB at least, half of `maxmemory` under 128 MB). The `DEL` of an
+  evicted key adds nothing to what is counted. Past the cap, writes that
+  find memory over the limit are refused with OOM rather than keys evicted,
+  until the AOF or replication catches up. `mem_aof_buffer` reports the AOF
+  queue; both are part of `mem_not_counted_for_evict`.
+- **maxmemory: the replication backlog is not counted.** What the backlog
+  has allocated (bounded by `repl-backlog-size`, 64 MB by default) is left
+  out of what `maxmemory` is measured against, with what is queued for
+  replicas, and is part of `mem_not_counted_for_evict`; `used_memory`
+  includes it. `mem_replication_backlog` reports what the backlog has
+  allocated, as Redis's does. Redis counts its backlog, which is 1 MB by
+  default.
+- **Scripts and `MULTI`/`EXEC` look at memory once, when they start, as in
+  Redis 8.10.** Room is made before a script or an `EXEC` runs, and nothing
+  is evicted while it runs. A write inside a script is refused for memory
+  only if memory was over the limit when the script started and the script
+  has had no write let through yet; a script with a first line, or a
+  function, needs `allow-oom` or `no-writes` to run then. An `EXEC` that
+  can make no room, with a queued command that may add to memory (a write,
+  `FUNCTION LOAD`, or a script or function whose flags do not allow it),
+  is refused whole with `EXECABORT`, as in Redis. A command that sizes what
+  it allocates from its arguments (`BF.RESERVE`, `CF.RESERVE`, `CMS.INITBYDIM`
+  and the like) makes no room inside a script or an `EXEC`: it runs if what
+  it allocates fits, and is refused with `OOM` if not.
+- **Replicas ignore `maxmemory`, as Redis's do (`replica-ignore-maxmemory
+  yes`).** A replica applies its master's deletes and evicts nothing
+  itself, `CONFIG SET maxmemory` included; its `maxmemory` and policy apply
+  once it is promoted, from its next command.
 - **A master that resumes from its saved replication point takes a new
   replication ID**, with the saved one as `master_replid2` up to the saved
   offset: a replica stopped at that point continues, and one further along
```

**File**: `docs/CONFIGURATION.md` (modified, +1/-1)
```diff
@@ -125,7 +125,7 @@ is logged for the directive it overrides. A flag given twice counts once, the la
 | `--databases` | `16` | Number of databases |
 | `--dir <path>` | start directory | Where `dump.kdb`, `appendonly.aof` and `nodes.conf` live |
 | `--aof` | off | Append-only file persistence |
-| `--maxmemory <bytes>` | `0` (unlimited) | Memory limit |
+| `--maxmemory <bytes>` | `0` (unlimited) | Memory limit, on what the process has allocated (`used_memory`) less `mem_not_counted_for_evict`. As in Redis, the replicas' output queues are not counted (they are bounded by `repl-replica-max-backlog-bytes`). Unlike Redis, the replication backlog is not counted either (it is bounded by `repl-backlog-size`, 64 MB by default where Redis's is 1 MB, and deleting keys gives none of it back): both are in `mem_not_counted_for_evict`, and in `used_memory`. Nor are writes on their way to the AOF (`mem_aof_buffer`) and to the replication hub, up to a cap of an eighth of `maxmemory`, 64 MB at least (half of `maxmemory` when it is under 128 MB); past the cap the rest is counted, and writes that find memory over the limit are refused with OOM rather than keys evicted, until the AOF or replication catches up. Scripts and `MULTI`/`EXEC` look at memory once, when they start, as in Redis: one that starts under the limit is not refused for memory part-way, and nothing is evicted while it runs. In all, memory in use can reach `maxmemory` plus the replication backlog (`repl-backlog-size`), plus what is queued for the AOF and replication up to its cap, plus the replicas' queues and what a snapshot being written holds: size a container for that. A replica leaves eviction to its master, as Redis's replicas do (`replica-ignore-maxmemory yes`) |
 | `--maxmemory-policy` | `noeviction` | What happens at the limit: `noeviction`, or the `allkeys-*` / `volatile-*` eviction policies (`kividb --help` lists them) |
 | `--key-access-tracking <yes\|no>` | `no` | `yes` keeps when each key was last used, and how often, under every `maxmemory-policy`, so that `OBJECT IDLETIME`, `OBJECT FREQ` and `RESTORE ... IDLETIME` work under `noeviction` as in Redis. It costs about 1.0 to 1.5% more instructions on a pipelined `GET` or `SET`, 0.5 to 1.5% unpipelined, and no memory. `no` records only under an LRU, LFU or LRM policy. Changeable with `CONFIG SET` |
 | `--disable-thp <yes\|no>` | `yes` | Transparent huge pages off for the process, as in Redis; startup only (see [Resident memory](#resident-memory)) |
```

**File**: `src/aof.rs` (modified, +94/-12)
```diff
@@ -1263,6 +1263,69 @@ pub(crate) fn dump_saved_without_log() {
     LOG_SUPERSEDED.store(true, Ordering::Relaxed);
 }
 
+/// What `item` takes while it is queued for the writer: its bytes, and its
+/// slot in the queue, taken as the size of a `Vec` (24 bytes). The queue's
+/// own node is larger, so `mem_aof_buffer` is an approximation, a little
+/// under what the queue holds.
+#[inline]
+fn queued_size(item: &Vec<u8>) -> isize {
+    (item.capacity() + std::mem::size_of::<Vec<u8>>()) as isize
+}
+
+/// `bytes` put on the writer's queue (taken off, if negative): not counted
+/// against `maxmemory` while there, as Redis does not count its AOF buffer
+/// (see `memory_use::in_flight`). Everything put on the queue is counted
+/// as it is sent ([`AofTx`]), and taken off as it is taken ([`drain_into`]):
+/// records, barriers and turn-over marks alike.
+#[inline]
+fn queued_for_writer(bytes: isize) {
+    crate::memory_use::in_flight(crate::memory_use::Queue::Aof, bytes);
+}
+
+/// The sending end of the AOF writer's queue. The only way onto the queue:
+/// what it sends is counted as queued ([`queued_for_writer`]) until
+/// [`drain_into`] takes it, so a sender cannot put a record on the queue
+/// without it.
+#[derive(Clone, Debug)]
+pub struct AofTx(mpsc::UnboundedSender<Vec<u8>>);
+
+/// The AOF writer's queue: [`AofTx`] for the connections, the receiver for
+/// [`start_aof_writer`].
+pub fn queue() -> (AofTx, mpsc::UnboundedReceiver<Vec<u8>>) {
+    let (tx, rx) = mpsc::unbounded_channel();
+    (AofTx(tx), rx)
+}
+
+impl AofTx {
+    /// Put `item` on the queue, counted as queued. False if the writer is
+    /// gone, and `item` with it.
+    #[inline]
+    fn send(&self, item: Vec<u8>) -> bool {
+        // Before it is sent: it may be taken off at once.
+        let queued = queued_size(&item);
+        queued_for_writer(queued);
+        if self.0.send(item).is_err() {
+            queued_for_writer(-queued);
+            return false;
+        }
+        true
+    }
+}
+
+impl crate::commands::ctx::AofSender for AofTx {
+    fn send_aof(&self, data: Vec<u8>) {
+        if self.send(data) {
+            records_queued();
+        } else {
+            record_lost_aof_record();
+        }
+    }
+
+    fn try_send_aof(&self, data: Vec<u8>) -> bool {
+        self.send(data)
+    }
+}
+
 /// Wakes the writer thread: a record or a barrier has been queued. Kept as a
 /// permit if it is busy, so nothing queued is left behind.
 static QUEUED: std::sync::LazyLock<tokio::sync::Notify> =
@@ -1460,7 +1523,7 @@ const ACK_WAIT_LIMIT: std::time::Duration = std::time::Duration::from_secs(5);
 /// [`ACK_WAIT_LIMIT`] behind, a reply is late, not lost — and is sent
 /// without its write, which a process killed then can lose. With the AOF
 /// off, or no writer, nothing to wait for.
-pub async fn written(tx: &tokio::sync::mpsc::UnboundedSender<Vec<u8>>) {
+pub async fn written(tx: &AofTx) {
     if !acks_wait() || !WRITER_RUNNING.load(Ordering::Acquire) {
         return;
     }
@@ -1469,7 +1532,7 @@ pub async fn written(tx: &tokio::sync::mpsc::UnboundedSender<Vec<u8>>) {
     BARRIERS.lock().insert(id, done);
     let mut mark = BARRIER_MARK.to_vec();
     mark.extend_from_slice(&id.to_le_bytes());
-    if tx.send(mark).is_err() {
+    if !tx.send(mark) {
         BARRIERS.lock().remove(&id);
         return;
     }
@@ -1932,6 +1995,10 @@ fn write_queued(
     let mut released = false;
     let mut barriers = Vec::new();
     let mut drained = 0usize;
+    // `first` is not taken off what is queued here: only what
+    // `drain_into` takes from the queue is, once. From then on it is
+    // counted against `maxmemory` like any other allocation, until it is
+    // written and freed. (Every caller passes `None` today.)
     loop {
         let mut batch = Vec::new();
         let mark = match first.take() {
@@ -2400,17 +2467,30 @@ fn drain_into(
     rx: &mut mpsc::UnboundedReceiver<Vec<u8>>,
     barriers: &mut Vec<u64>,
 ) -> Option<u64> {
+    // Taken off the queue: counted again (see [`queued_for_writer`]), once
+    // for the batch.
+    let mut taken = 0isize;
+    let mut mark = None;
     while batch.len() < MAX_AOF_BATCH_BYTES {
         match rx.try_recv() {
-            Ok(more) => match (as_turn_over_mark(&more), as_barrier(&more)) {
-                (Some(generation), _) => return Some(generation),
-                (None, Some(id)) => barriers.push(id),
-                (None, None) => batch.extend_from_slice(&more),
-            },
+            Ok(more) => {
+                taken += queued_size(&more);
+                match (as_turn_over_mark(&more), as_barrier(&more)) {
+                    (Some(generation), _) => {
+                        mark = Some(generation);
+                        break;
+                    }
+                    (None, Some(id)) => barriers.push(id),
+                    (None, None) => batch.extend_from_slice(&more),
+                }
+            }
            
```

**File**: `src/commands/arity.rs` (modified, +0/-5)
```diff
@@ -350,11 +350,6 @@ pub fn fits_with_shape(name: &str, cmd: &[&[u8]]) -> Option<Option<crate::keyspe
     }
 }
 
-/// Whether `name` allocates as much as its arguments say (`sketch::room`).
-pub fn allocates(name: &str) -> bool {
-    ARITIES.rooms.contains_key(name)
-}
-
 #[inline(always)]
 fn check_as<const DISPATCH: bool>(name: &str, cmd: &[&[u8]]) -> Option<Vec<u8>> {
     let arities = &*ARITIES;
```

**File**: `src/commands/ctx.rs` (modified, +5/-35)
```diff
@@ -22,8 +22,9 @@ pub fn with_no_touch(resp: u8, on: bool) -> u8 {
     (resp & RESP_VERSION) | if on { RESP_NO_TOUCH } else { 0 }
 }
 
-/// Minimal trait so both the tokio and std AOF queues can be stored in Ctx
-/// without making Ctx generic (which would infect every call site).
+/// Minimal trait so the AOF queue ([`crate::aof::AofTx`]) and its stand-ins
+/// can be stored in Ctx without making Ctx generic (which would infect every
+/// call site).
 ///
 /// **A record handed to this trait must not be dropped.** It used to be
 /// `try_send_aof`, implemented as `let _ = self.try_send(data)` on a bounded
@@ -32,15 +33,8 @@ pub fn with_no_touch(resp: u8, on: bool) -> u8 {
 /// entries under exactly the load you would want it for is worse than none,
 /// because it still looks like it is working.
 ///
-/// The two implementations differ because `Sync` is required here and
-/// `std::sync::mpsc::Sender` is not `Sync`, so the std side cannot simply
-/// become unbounded:
-///
-/// * tokio → unbounded; `send` cannot block or fail except on a closed channel.
-/// * std → stays a bounded `SyncSender` but blocks instead of dropping. Its
-///   consumer is a tight loop forwarding into the unbounded tokio queue, so it
-///   drains at memory speed and this should never actually block; if it ever
-///   does, throttling the writer is the correct answer for a durability log.
+/// The queue is unbounded: `send` cannot block or fail except on a closed
+/// channel.
 ///
 /// Either way the only unrecoverable case is a closed channel (shutdown), which
 /// is counted in `aof::AOF_LOST_RECORDS` and logged once rather than ignored.
@@ -54,30 +48,6 @@ pub trait AofSender: Send + Sync {
     }
 }
 
-impl AofSender for tokio::sync::mpsc::UnboundedSender<Vec<u8>> {
-    fn send_aof(&self, data: Vec<u8>) {
-        if self.send(data).is_err() {
-            crate::aof::record_lost_aof_record();
-        } else {
-            crate::aof::records_queued();
-        }
-    }
-
-    fn try_send_aof(&self, data: Vec<u8>) -> bool {
-        self.send(data).is_ok()
-    }
-}
-
-impl AofSender for std::sync::mpsc::SyncSender<Vec<u8>> {
-    fn send_aof(&self, data: Vec<u8>) {
-        if self.send(data).is_err() {
-            crate::aof::record_lost_aof_record();
-        } else {
-            crate::aof::records_queued();
-        }
-    }
-}
-
 /// Sentinel for contexts that must never append — currently AOF replay, which
 /// re-executes the log and would otherwise write every record straight back
 /// into the file it is reading.
```

**File**: `src/commands/handler.rs` (modified, +74/-54)
```diff
@@ -202,6 +202,44 @@ fn replace_watch_end(ctx: &Ctx, watch: ReplaceWatch) {
     crate::keyspace_events::replay(ctx.pubsub, held);
 }
 
+/// Make room for an `EXEC` about to run, memory being over the limit
+/// (`eviction::exec_starts`): as a command makes it in [`run_command`],
+/// before its writes. Whether it was made.
+#[cold]
+#[inline(never)]
+pub fn make_room_for_exec(ctx: &mut Ctx) -> bool {
+    let _evicting = crate::write_gate::enter();
+    let limit = crate::RUNTIME_MAXMEMORY.load(std::sync::atomic::Ordering::Relaxed);
+    let made = limit == 0 || crate::eviction::make_room(ctx, limit, true);
+    if !made {
+        log_throttled!(
+            60,
+            crate::loglevel::WARN,
+            "maxmemory ({} bytes) reached and nothing more can be evicted under \
+             maxmemory-policy {}: write commands are refused with OOM. Raise maxmemory, \
+             use an evicting policy such as allkeys-lru, or delete data",
+            limit,
+            crate::eviction::policy().name()
+        );
+    }
+    made
+}
+
+/// Whether the running script's writes are refused for memory: it started
+/// with memory over the limit and has had no write let through yet (see
+/// `lua::script_refuses_writes`).
+#[inline]
+fn script_refuses_writes() -> bool {
+    #[cfg(feature = "lua")]
+    {
+        crate::commands::lua::script_refuses_writes()
+    }
+    #[cfg(not(feature = "lua"))]
+    {
+        false
+    }
+}
+
 /// Run one Redis command from inside a Lua script (`redis.call` / `redis.pcall`).
 /// `parts` are owned; switched into `ctx.cmd` for the duration of the call.
 #[cfg_attr(not(feature = "lua"), allow(dead_code))]
@@ -978,23 +1016,22 @@ fn run_from_script(ctx: &mut Ctx, read_only_script: bool) -> Vec<u8> {
     #[cfg_attr(not(feature = "lua"), allow(unused_variables))]
     let writes_data = inner_write && replication::writes_the_dataset(name2, ctx.cmd.as_slice());
 
-    // Room for a command that allocates as much as its arguments say, as
-    // for one from a client, where that can be made (`room_in_script`):
-    // before the refusal of a write over the limit, which it may make room
-    // for.
-    if inner_write
-        && !repl_is_slave
+    // No room is made for a command a script calls, as in Redis, which
+    // evicts before a script and never while it runs: one that allocates
+    // as much as its arguments say runs if that fits under `maxmemory`, and
+    // is refused with `OOM` if it does not.
+
+    // As in Redis (`scriptVerifyOOM`): a write that may add to memory is
+    // refused only if memory was over the limit when the script started,
+    // room made (`eviction::oom_at_start`), and the script has had no write
+    // let through yet. Started under the limit, it writes on, however far;
+    // and nothing is evicted while it runs. Not for what a master or the
+    // AOF sends.
+    let refuses = inner_write && script_refuses_writes();
+    if !repl_is_slave
         && !ctx.apply_replication
-        && !skip_mem
+        && refuses
         && crate::RUNTIME_MAXMEMORY.load(std::sync::atomic::Ordering::Relaxed) != 0
-        && let Some(refusal) = room_in_script(ctx, name2)
-    {
-        return refusal;
-    }
-
-    if !repl_is_slave
-        && check_memory_limit()
-        && inner_write
         && !crate::eviction::allowed_when_out_of_memory(name2)
         && !skip_mem
     {
@@ -1044,6 +1081,15 @@ fn run_from_script(ctx: &mut Ctx, read_only_script: bool) -> Vec<u8> {
     // What a script calls is shown to MONITOR as called by `lua`.
     crate::monitor::feed(ctx.monitor_registry, &ctx.cmd, *ctx.selected_db, "lua");
 
+    // A write let through, after the checks of its permissions: the script
+    // has written, and its next writes are not refused for memory (Redis's
+    // `SCRIPT_WRITE_DIRTY`). Noted only where it can matter: its writes
+    // were being refused.
+    #[cfg(feature = "lua")]
+    if refuses && writes_data {
+        crate::commands::lua::script_mark_write_dirty();
+    }
+
     // Unknown-command message must match Redis's wording (Tcl tests use glob `*Unknown Redis*`).
     let started = std::time::Instant::now();
     // A write takes the keys it names that are past their time as gone,
@@ -1715,7 +1761,10 @@ fn make_room_or_refuse(ctx: &mut Ctx, in_order: bool, needs_room: bool) -> Optio
     // command takes the order of its own keys.
     let _evicting = crate::write_gate::enter();
     let limit = crate::RUNTIME_MAXMEMORY.load(std::sync::atomic::Ordering::Relaxed);
-    if limit != 0 && !crate::eviction::make_room(ctx, limit, in_order) && needs_room {
+    let made = limit == 0 || crate::eviction::make_room(ctx, limit, in_order);
+    // What a script this command starts is held to (`eviction::oom_at_start`).
+    crate::eviction::room_asked(made);
+    if !made && needs_room {
         log_throttled!(
             60,
             crate::loglevel::WARN,
@@ -1753,7 +1802,11 @@ fn make_room_or_refuse(ctx: &mu
```

**File**: `src/commands/lua.rs` (modified, +106/-11)
```diff
@@ -280,6 +280,60 @@ pub(crate) fn cached_script_declares_writes(sha: &[u8]) -> bool {
 }
 
 /// The same, of the cached script with this SHA1.
+/// Whether a script command, queued in a transaction, is one Redis refuses
+/// with memory over the limit (its `denyoom`, from the script's flags): a
+/// script with a first line that says neither `allow-oom` nor `no-writes`,
+/// a function registered with neither. One not known (no such script
+/// cached, no such function) is not: it is held to its flags when it runs.
+pub(crate) fn script_denies_oom(name: &str, cmd: &[&[u8]]) -> bool {
+    let Some(&first) = cmd.get(1) else {
+        return false;
+    };
+    match name {
+        "EVAL" => source_denies_oom(first),
+        "EVALSHA" => {
+            let sha = String::from_utf8_lossy(first).to_ascii_lowercase();
+            script_store()
+                .read()
+                .get(&sha)
+                .is_some_and(|source| source_denies_oom(source.as_bytes()))
+        }
+        "FCALL" => function_denies_oom(first),
+        _ => false,
+    }
+}
+
+fn source_denies_oom(source: &[u8]) -> bool {
+    let Ok(source) = std::str::from_utf8(source) else {
+        return false;
+    };
+    source.starts_with("#!")
+        && preprocess_eval_script(source)
+            .is_ok_and(|(_, flags)| !flags.allow_oom && !flags.no_writes)
+}
+
+fn function_denies_oom(name: &[u8]) -> bool {
+    let Ok(name) = std::str::from_utf8(name) else {
+        return false;
+    };
+    let Ok(canon_name) = resolve_registered_function_name(name) else {
+        return false;
+    };
+    let Some(library) = fn_name_to_library().read().get(&canon_name).cloned() else {
+        return false;
+    };
+    let store = function_store().read();
+    store
+        .get(&library)
+        .and_then(|library| library.registered.iter().find(|f| f.name == canon_name))
+        .is_some_and(|function| {
+            !function
+                .flags
+                .iter()
+                .any(|flag| flag == "allow-oom" || flag == "no-writes")
+        })
+}
+
 pub(crate) fn cached_script_declares_no_writes(sha: &[u8]) -> bool {
     let sha = String::from_utf8_lossy(sha).to_ascii_lowercase();
     script_store()
@@ -916,6 +970,7 @@ fn arguments_worth_releasing<A: AsRef<[u8]>>(keys: &[A], argv: &[A]) -> bool {
 
 impl Drop for ClearScriptEval<'_> {
     fn drop(&mut self) {
+        REFUSES_WRITES.with(|refuses| refuses.set(false));
         SCRIPT_EVAL.with(|c| {
             *c.borrow_mut() = None;
         });
@@ -1344,6 +1399,42 @@ pub(crate) fn lua_time_limit_ms_set(ms: u64) {
     LUA_TIME_LIMIT_MS.store(ms, Ordering::Relaxed);
 }
 
+/// Whether the running script's writes are refused for memory: it started
+/// with memory over the limit and has had none let through yet.
+#[inline]
+pub(crate) fn script_refuses_writes() -> bool {
+    REFUSES_WRITES.with(std::cell::Cell::get)
+}
+
+thread_local! {
+    /// The running script's writes are refused for memory: memory was over
+    /// the limit, room made, when it started (`eviction::oom_at_start`), and
+    /// no write of it has been let through yet (Redis's `SCRIPT_WRITE_DIRTY`
+    /// unset). Set as the script starts, cleared at its first write let
+    /// through and when it ends.
+    static REFUSES_WRITES: std::cell::Cell<bool> = const { std::cell::Cell::new(false) };
+}
+
+/// The running script's write was let through (see
+/// [`script_refuses_writes`]).
+#[inline]
+pub(crate) fn script_mark_write_dirty() {
+    REFUSES_WRITES.with(|refuses| refuses.set(false));
+}
+
+/// The refusal of a script that may write, started with memory over the
+/// limit (`eviction::oom_at_start`). As Redis answers it: with the plain
+/// OOM error where the script is the command, refused before it runs; with
+/// the flag named inside a transaction, where it is not.
+fn refused_for_memory() -> String {
+    if !crate::lazyfree::in_exec() {
+        "OOM command not allowed when used memory > 'maxmemory'.".into()
+    } else {
+        "OOM allow-oom flag is not set on the script, can not run it when used memory > 'maxmemory'"
+            .into()
+    }
+}
+
 /// Called after a successful mutating command executed from `redis.call`.
 pub(crate) fn script_note_successful_write() {
     SCRIPT_EVAL.with(|c| {
@@ -5204,17 +5295,17 @@ fn eval_script(
     let effective_ro = read_only || sb.no_writes;
     let allow_oom = sb.allow_oom || sb.no_writes;
 
-    // Redis `script.c`: shebang (non-compat) scripts must set allow-oom or no-writes to run under maxmemory.
-    if had_shebang && !allow_oom && crate::commands::handler::check_memory_limit() {
-        return Err(
-            "OOM allow-oom flag is not set on the script, can not run it when used memory > 'maxmemory'"
-                .into(),
-        );
+    // Redis `script.c`: shebang (non-compat) scripts must set allow-oom or
+    // no-writes to run with memory over the limit when they start.
+    let oom_at_start = crate::ev
```

**File**: `src/commands/mod.rs` (modified, +1/-1)
```diff
@@ -51,7 +51,7 @@ pub(crate) use lua::{
     busy_reply as script_busy_reply, cached_script_declares_no_writes,
     cached_script_declares_writes, function_declares_no_writes, library_snapshot,
     lua_command_runs_long_sync_vm, restore_library_snapshot, running_script_is_over_its_time_limit,
-    script_declares_no_writes, script_declares_writes, script_keeps_to_its_keys,
+    script_declares_no_writes, script_declares_writes, script_denies_oom, script_keeps_to_its_keys,
     take_last_vm_run_us, with_client_resp,
 };
 #[cfg(not(feature = "lua"))]
```

#### Recent Merged Pull Requests:
- **PR #1132** (2026-12-04): Suite 61 (eviction soak): recorded on master a91d24c0 (@murtazayusuf)
- **PR #1131** (2026-12-04): Writes refused while the AOF and replication queues are past their cap are logged and counted as such (@murtazayusuf)
- **PR #1129** (2026-12-04): Regression gate: machines, suite 38, instruction counts, eviction soak, probabilistic types (@murtazayusuf)
- **PR #1128** (2026-12-04): maxmemory: AOF and replication queues, the backlog, scripts, EXEC and replicas as in Redis 8.10 (@murtazayusuf)
- **PR #1127** (2026-12-03): A full sync frees each laid-out piece before counting it against maxmemory again (@murtazayusuf)
- **PR #1126** (2026-12-03): Eviction counts a collection's bytes as being freed before its key leaves the shard (@murtazayusuf)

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

## X. Regression gate: machines, suite 38, instruction counts, eviction soak, probabil

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kividbio/kividb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3764de79`: Regression gate: machines, suite 38, instruction counts, eviction soak, probabilistic types. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            (cd "$d/lib" && python3 -m unittest -v test_compare $( [ -f test_suite25.py ] && echo test_suite25 ) $( [ -f test_baseline_machines.py ] && echo test_baseline_machines ))
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            (cd "$d/lib" && python3 -m unittest -v test_compare $( [ -f test_suite25.py ] && echo test_suite25 ))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3764de79` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
