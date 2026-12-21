# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: kividbio-kividb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kividbio-kividb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T23:05:39.981Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kividbio-kividb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kividbio-kividb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T23:05:39.981Z`  
> **Learning ID**: `LEARN-EVO-kividbio-kividb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kividbio-kividb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kividbio-kividb-learnings.md`  
> **Source**: github ([https://github.com/kividbio/kividb](https://github.com/kividbio/kividb))  
> **Source Version**: `9301aa8d`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T23:05:24.267Z  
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
> **Harvest Timestamp**: 2026-12-21T23:05:24.260Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kividbio/kividb`
- **Description**: A fast, multi-threaded Redis® and Valkey alternative written in Rust: drop-in compatible, with full-text and vector search built in
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 1116 stars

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

### Incident Patch 1: `9301aa8d` (2026-12-21)
**Commit Message**: AOF: the turn-over moves the log aside before the new log takes its name; a start stops on a new log without its old log (#1236)

* AOF: a start stops on a checkpoint's new log without its old log, first checkpoint included

A log on a later save number than the one on disk, with no appendonly.aof.prev
beside it, stops the start also when there is no save number on disk (no
checkpoint has finished in the data directory yet). The message names the files
found and the length the new log records for its old log, and says how to go on:
put appendonly.aof.prev back, or move appendonly.aof out of the data directory
and start from dump.kdb. The files are left as they are.

* AOF: the turn-over moves the log aside, and syncs the directory, before the new log takes its name

prepare_new_log, before writes are held, writes and syncs the new log,
renames appendonly.aof to appendonly.aof.prev and syncs the directory; the
writer appends to the same open file under its new name. At the turn-over,
with the log locked, the new log takes the name appendonly.aof (one rename),
and finish_turn_over syncs the old log and the directory before any of the
new log's writes is reported synced. A checkpoint 

**File**: `CHANGELOG.md` (modified, +24/-0)
```diff
@@ -109,6 +109,30 @@ project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
 
 ### Changed
 
+- **A checkpoint's turn-over moves the log aside, and syncs the directory, before
+  the new log takes its name.** The checkpoint writes and syncs the new log, moves
+  `appendonly.aof` to `appendonly.aof.prev` and syncs the directory before writes are
+  held; the writer goes on appending to the same file. At the turn-over the new log
+  takes the name `appendonly.aof` (one rename with the log locked, in place of
+  two), and the directory is synced before any of its writes is reported synced. A
+  power failure at any step leaves every log the dataset on disk goes on from under
+  `appendonly.aof`, `appendonly.aof.prev` or `appendonly.aof.rewrite.tmp`. A
+  checkpoint that fails before its turn-over gives the log its name back; if it
+  cannot, writes go on to `appendonly.aof.prev`, `aof_current_size` reads it, and the
+  next checkpoint turns the log over from there. From the move to the turn-over the
+  log is `appendonly.aof.prev` only: a copy of the data directory made then must take
+  it with `dump.kdb`. One more directory sync per checkpoint, made with nothing held;
+  the write path is unchanged. The files are those 1.3.0 writes and reads.
+- **A start with the AOF on stops on a checkpoint's new log without its old log.**
+  `appendonly.aof` on a later save number than the one on disk, with no
+  `appendonly.aof.prev` beside it, stops the start also when there is neither a save
+  number (`dump.kdb.gen`) nor a dump on disk, as at the first checkpoint in a data
+  directory, as it does after one has finished. A dump and a log without
+  `dump.kdb.gen`, as a restore leaves them, load as they are.
+  The message names the files found, the length the new log records for the old log,
+  and the two ways on: put `appendonly.aof.prev` back and start again, or move
+  `appendonly.aof` out of the data directory and start from `dump.kdb`. The files are
+  left as they are.
 - **The compatibility, client smoke and Sentinel workflows compare with Redis 8.12.2.**
   The three workflows pin `redis:8.12.2` by digest in place of 8.10.3. The nine client
   libraries get the same replies from both servers, Sentinel fails KiviDB nodes over,
```

**File**: `docs/ERRORS.md` (modified, +1/-1)
```diff
@@ -39,7 +39,7 @@ on disk.
 | `dump.kdb cannot be loaded: the snapshot ends inside its {section} section: it is cut short` (or `… inside a section's magic …`, `… before its last database does …`) | `dump.kdb`, the AOF's preamble, a `--preload-file` or a master's full sync is cut short, for example inside the section that holds search indexes, HNSW graphs or index aliases. The key TTLs and function libraries stored after that point would be lost, so since 1.2.1 the image is refused; 1.2.0 and earlier loaded it with a warning (`snapshot index section is unreadable`). In a full sync, the replica keeps its dataset. | **Now.** Restore `dump.kdb` from a backup or another node, or start from the AOF if it is complete. |
 | `dump.kdb cannot be loaded: compressed snapshot: block {n} (at byte {offset}) …` (`… is cut short`, `… does not match its checksum: it is damaged`, `… does not decompress …`), `compressed snapshot: it is cut short after block {n} …, before its end marker`, `… its end marker … is damaged or does not match …`, `… bytes follow its end marker …`, `… its header is damaged …` | A compressed snapshot (written with `rdbcompression yes`, opt-in since 1.3.0) is cut short or damaged: in `dump.kdb`, a `--preload-file`, a backup's base or a master's full sync. Each block is checked before any of it is used, and the file must end with its end marker; one that does not is refused whole, never loaded in part. In a full sync, the replica keeps its dataset and syncs again. | **Now.** Restore `dump.kdb` from a backup or another node, or start from the AOF if it is complete. `kividb kdb-decompress` refuses the file for the same reason. |
 | `appendonly.aof.prev, left by a checkpoint that finished, cannot be kept aside: {e}. dump.kdb was saved with the AOF off since, and may not hold its writes, so it is not removed without a copy. Free disk space in the data directory, or move appendonly.aof.prev out of it, and start again` | A checkpoint finished without removing its old log, and a save with the AOF off came after: the old log may hold writes the snapshot does not, so it is kept aside before it is removed. Keeping it aside failed, usually for lack of disk space on a filesystem without hard links. Nothing has been removed. | Free disk space in `dir`, or move `appendonly.aof.prev` out of `dir` (keep it: it may hold writes the snapshot does not), then start again. |
-| `appendonly.aof continues from save number {n}, but dump.kdb is save {m}…` | The AOF and the snapshot belong to different points in time, so the writes in between are in neither. | **Now.** Restore a matching pair from a backup, or decide which file to keep and move the other away. |
+| `appendonly.aof continues from save number {n}, but dump.kdb is save {m}…`, `appendonly.aof continues from save number {n}, but there is no save number on disk…` | The AOF and the snapshot belong to different points in time, so the writes in between are in neither. When the log was started by a checkpoint, the message says so, with the length `appendonly.aof.prev` had then: the log goes on from that old log, which is not in `dir`. The second form is the same with no checkpoint finished in `dir` yet (no `dump.kdb.gen`, and no dump: a dump and a log without `dump.kdb.gen` load as they are). Nothing is changed on disk. | **Now.** Put `appendonly.aof.prev` back (a copy of it, of the length the message gives), or restore a matching pair from a backup, and start again. To start without those writes, move `appendonly.aof` out of `dir`: the server starts from `dump.kdb` (empty if there is none), and the writes in the moved file can be sent to it (`tail -c +17 <file> \| redis-cli --pipe`). |
 | `appendonly.aof ends in a partial record that could not be cut off: {e}` | The AOF ends mid-record (normal after a crash), but the file cannot be truncated to remove it. | Check the file's permissions and the disk. |
 | `appendonly.aof is older than dump.kdb and cannot be started again on it: {e}`, `appendonly.aof cannot be started again on dump.kdb with what was added to it: {e}`, `appendonly.aof.prev cannot be read: {e}` | The log is older than the snapshot (see the `older than dump.kdb` warning below), and a new log could not be made in its place: keeping the old one aside, writing the new one, or syncing `dir` failed. Nothing has been removed: the old logs, and any copy already kept aside, are still in `dir`. | Check the disk space and permissions of `dir`, then start again. |
 | `preload-file '{path}' could not be loaded: {e}` | `preload-file` names a file that is missing, cut short or damaged (`{e}` says which), or not a dataset KiviDB reads. An RDB file's checksum is checked unless `rdbchecksum no` is set. A file of a Dragonfly snapshot in Dragonfly's own format (a `-summary.dfs` file and a `-NNNN.dfs` file for each shard) is refused: by its `.dfs` name; renamed, by the fields Dragonfly 1.32 and later write in these files; and, for a summary from an earlier Dragonfly, as a file Dra
```

**File**: `docs/PERSISTENCE.md` (modified, +27/-0)
```diff
@@ -95,6 +95,33 @@ If a checkpoint is stopped part way (a crash, a kill), the previous log is
 kept as `appendonly.aof.prev`. At the next start it is replayed, and then
 the new log, on top of the snapshot the checkpoint started from.
 
+The log is turned over in two renames, each on disk before the next step.
+Before writes are held, the checkpoint writes and syncs the new, empty log
+as `appendonly.aof.rewrite.tmp`, moves `appendonly.aof` to
+`appendonly.aof.prev` and syncs the directory; the server goes on appending
+to the same file under its new name. At the turn-over the new log takes the
+name `appendonly.aof`, the one rename made with the log locked, and the
+directory is synced again before any write in the new log is reported
+synced. However a checkpoint stops, a power failure included, every log the
+dataset on disk goes on from is under one of those three names.
+
+From the move to the turn-over, which takes as long as the capture of the
+dataset, the log is `appendonly.aof.prev` and there is no `appendonly.aof`:
+a copy of the data directory made then (a backup of the files, not a
+`BGSAVE` or `BACKUP`) must take `appendonly.aof.prev` with `dump.kdb`, or it
+holds the dump without the writes since. A checkpoint that fails before its
+turn-over gives the log its name back; should that rename fail, the server
+goes on writing to `appendonly.aof.prev` (`aof_current_size` in `INFO`
+gives its size), a start replays it as the old log of a checkpoint that did
+not finish, and the next checkpoint turns the log over from there.
+
+A start that finds `appendonly.aof` on a later save number than the one on
+disk, with no `appendonly.aof.prev` beside it, stops, and says what to do
+(see [ERRORS.md](ERRORS.md)). With no save number on disk (no
+`dump.kdb.gen`), it stops only when there is no dump either: `dump.kdb` and
+`appendonly.aof` copied without `dump.kdb.gen`, as a restore leaves them,
+load as they are.
+
 ### The old log is complete before the new one is replayed
 
 The old log's last writes and the new log's first ones reach the disk
```

**File**: `src/aof.rs` (modified, +228/-33)
```diff
@@ -179,7 +179,20 @@ static AOF_LAST_REWRITE_OK: std::sync::atomic::AtomicBool =
 /// an operator truncating it, a restart), and a *wrong* durability metric is
 /// worse than a slightly more expensive one. `INFO` is not a hot path.
 pub fn current_size() -> u64 {
-    std::fs::metadata(AOF_PATH).map(|m| m.len()).unwrap_or(0)
+    std::fs::metadata(log_path()).map(|m| m.len()).unwrap_or(0)
+}
+
+/// The name of the file the writer appends to: `appendonly.aof`, or
+/// `appendonly.aof.prev` from a checkpoint's move of the log aside to its
+/// turn-over (see [`prepare_new_log`]), and after a checkpoint that failed
+/// before its turn-over could not give the log its name back (see
+/// [`put_log_back`]).
+fn log_path() -> &'static str {
+    if LOG_MOVED_ASIDE.load(Ordering::Relaxed) {
+        AOF_PREV_PATH
+    } else {
+        AOF_PATH
+    }
 }
 
 /// Bytes the AOF held at the last rewrite (or at startup). See [`AOF_BASE_SIZE`].
@@ -599,6 +612,58 @@ fn old_log_end_on_disk(log: &[u8]) -> std::io::Result<OldLogEnd> {
     old_log_end(log, prev_len, |len| hash_of_end_of(&prev, len))
 }
 
+/// The length the record at the start of `log` gives the old log it goes on
+/// from (see [`old_log_end_record`]); `None` if it has no such record.
+fn recorded_old_log_len(log: &[u8]) -> Option<u64> {
+    aof_delta_generation(log)?;
+    let (cmd, _) = parse_one_command(&log[AOF_DELTA_HEADER_LEN..])?;
+    as_old_log_end(&cmd).map(|(len, _)| len)
+}
+
+/// Stop a start whose log, `log`, goes on from save number `aof_generation`,
+/// past `dump_generation`, the save number on disk (0: none), with no old log
+/// beside it: the dump it goes on from is not here, nor, for the new log of a
+/// checkpoint that did not finish, the old log. Its writes would be applied
+/// over a dataset without the ones before them. Nothing is changed on disk,
+/// and the message says which files were found and what can be done.
+fn refuse_log_after_another_save(log: &[u8], aof_generation: u64, dump_generation: u64) -> ! {
+    let found = if dump_generation == 0 {
+        format!(
+            "{AOF_PATH} continues from save number {aof_generation}, but there is no save number \
+             on disk (no {AOF_GEN_PATH}: no checkpoint has finished in this data directory): the \
+             log and the dataset on disk do not belong together, and the writes made before \
+             save number {aof_generation} are in neither"
+        )
+    } else {
+        format!(
+            "{AOF_PATH} continues from save number {aof_generation}, but dump.kdb is save number \
+             {dump_generation}: the two files do not belong together, and the writes made \
+             between those saves are in neither"
+        )
+    };
+    let started = match recorded_old_log_len(log) {
+        Some(len) => format!(
+            " {AOF_PATH} was started by a checkpoint after {AOF_PREV_PATH}, which was {len} bytes \
+             long then and holds the writes made since the dump that checkpoint started from; \
+             there is no {AOF_PREV_PATH} in the data directory."
+        ),
+        None => format!(
+            " Neither the dump of save number {aof_generation} nor an {AOF_PREV_PATH} that \
+             {AOF_PATH} goes on from is in the data directory."
+        ),
+    };
+    log_fatal!(
+        "{found}.{started} To load those writes, put {AOF_PREV_PATH} back (or the dump.kdb and \
+         {AOF_GEN_PATH} of save number {aof_generation}) and start again: {AOF_PATH} is left \
+         as it is. To start without them, move {AOF_PATH} out of the data directory: the \
+         server then starts from what dump.kdb holds (empty if there is none), and the writes \
+         in the file moved can be sent to it (`tail -c +17 <file> | redis-cli --pipe`; a first \
+         record KIVIDB.AOF-OLD-LOG-END is refused as an unknown command and changes nothing), \
+         knowing that the writes before them are not in the dataset"
+    );
+    std::process::exit(1);
+}
+
 /// Say, at a start, that the old log of a checkpoint that did not finish
 /// stops short of where the new log goes on from, and what is done.
 fn warn_of_short_old_log(why: &str) {
@@ -2265,32 +2330,62 @@ const TURN_OVER_APPENDING: &str = "appendonly.aof.prev.len";
 // Stopped at any point, a turn-over leaves files that recovery reads as they
 // were before it or as they are after it (see [`recover_turn_over`]). The
 // new, empty log is written in full first, under a name of its own; then the
-// log is moved aside, and the new one takes its name. It used to be the
-// other way round: a crash after the log was moved aside left
-// `appendonly.aof.prev` and no log at all, and a start that found no log
-// replayed nothing, `.prev` included — every write since the snapshot lost.
+// log is moved aside, and the new one takes its name. Stopped in between,
+// the new log is there to take the name, and a start that finds
+// `appendonly.aof.prev` with no log beside i
```

**File**: `tests/checkpoint.rs` (modified, +480/-9)
```diff
@@ -826,6 +826,95 @@ fn a_crash_while_the_log_is_turned_over_loses_nothing() {
     }
 }
 
+/// A checkpoint's turn-over leaves its new log under the log's name and the
+/// old log as `appendonly.aof.prev`. A data directory with the new log and
+/// without the old log (taken away here) holds the old log's writes in no
+/// file: the start is refused, whether a checkpoint finished before (the
+/// dump has a save number) or this is the first one (there is none). The
+/// message names the files and what to do, the log is left as it is, and
+/// with the old log put back the start loads everything.
+#[test]
+fn a_new_log_without_its_old_log_stops_the_start_saying_what_to_do() {
+    for &io in io_models() {
+        for earlier in [false, true] {
+            let what = format!("{io}, a checkpoint finished before: {earlier}");
+            let mut server = Server::start(io, "turn-over-syncing");
+            let mut c = server.conn();
+            let mut held = 1;
+            if earlier {
+                fill(&mut c, "dumped", 100);
+                send(&mut c, &["SAVE"]);
+                server.pass("turn-over-syncing.1");
+                assert!(c.read().ok(), "{what}");
+                held = 2;
+            }
+            fill(&mut c, "k", 300);
+            durable(&mut c);
+            assert_eq!(c.cmd(&["BGREWRITEAOF"]).s(), STARTED, "{what}");
+            assert!(
+                server.reached(&format!("turn-over-syncing.{held}"), LONG),
+                "{what}"
+            );
+            drop(c);
+            server.kill();
+            server.release(&format!("turn-over-syncing.{held}"));
+            server.failpoints.clear();
+            let prev = server.dir.join("appendonly.aof.prev");
+            let old = std::fs::read(&prev).unwrap();
+            std::fs::remove_file(&prev).unwrap();
+            let log = std::fs::read(server.dir.join("appendonly.aof")).unwrap();
+
+            // Not `restart`: it waits for the server to answer.
+            server.child = launch(&server.dir, server.port, server.io, "", true);
+            server.wait_exit();
+            let status = server.child.wait().unwrap();
+            assert!(!status.success(), "{what}: {status:?}");
+            let said = std::fs::read_to_string(server.dir.join("server.log")).unwrap();
+            let found = if earlier {
+                "appendonly.aof continues from save number 2, but dump.kdb is save number 1: the \
+                 two files do not belong together"
+            } else {
+                "appendonly.aof continues from save number 1, but there is no save number on disk \
+                 (no dump.kdb.gen: no checkpoint has finished in this data directory)"
+            };
+            assert!(said.contains(found), "{what}: {said}");
+            assert!(
+                said.contains(&format!(
+                    "appendonly.aof was started by a checkpoint after appendonly.aof.prev, which \
+                     was {} bytes long then",
+                    old.len()
+                )),
+                "{what}: {said}"
+            );
+            assert!(
+                said.contains(
+                    "To load those writes, put appendonly.aof.prev back (or the dump.kdb and \
+                     dump.kdb.gen of save number"
+                ),
+                "{what}: {said}"
+            );
+            assert!(
+                said.contains(
+                    "To start without them, move appendonly.aof out of the data directory"
+                ),
+                "{what}: {said}"
+            );
+            assert_eq!(
+                std::fs::read(server.dir.join("appendonly.aof")).unwrap(),
+                log,
+                "{what}: the log was changed"
+            );
+
+            // The old log put back: everything loads, the checkpoint's old
+            // log and then its new one.
+            std::fs::write(&prev, &old).unwrap();
+            let mut c = server.restart();
+            let dumped = if earlier { 100 } else { 0 };
+            assert_eq!(c.cmd(&["DBSIZE"]).i(), 300 + dumped, "{what}");
+        }
+    }
+}
+
 /// What a crash in that window left before 1.1.3 — `appendonly.aof.prev`,
 /// and no log or an empty one (the writer creates it at start) — is
 /// recovered from too.
@@ -2790,6 +2879,13 @@ struct Synced {
     lengths: std::collections::HashMap<u64, u64>,
     /// The directory was synced after the last turn-over.
     dir_since_turn_over: bool,
+    /// The last turn-over's log was moved aside, and the directory synced,
+    /// before the turn-over: of its renames, the first was on disk before
+    /// the second was made.
+    moved_aside_ahead: bool,
+    /// The log was moved aside, and nothing since: not the directory synced,
+    /// not the turn-over made.
+    move_pending: bool,
 }
 
 #[cfg(unix)]
@@ -2798,19 +2894,33 @@ impl Synced {
         let notes = std::fs::read_to_string(dir.join("synced-lengths.test")).unwrap_o
```

---

### Incident Patch 2: `248363b4` (2026-12-21)
**Commit Message**: docs: numbers for every 1.3.0 gain; RedisVL in the compat job (#784)

* docs: numbers for every 1.3.0 gain; RedisVL in the compat job

CHANGELOG [Unreleased]: each performance, memory and latency entry now
states what was measured, before and after, and on what machine, taken
from its PR: the cluster reshard (#294), search and MIGRATE connections
(#723, #726), stream memory and its read cost (#683, new entry), pending
entry memory (#637: 7 B, not about 5), string.format's cost (#747), the
SAVE stall (#605), and the setups of #751, #752, #753, #754 and #697.
The SCAN baseline (#751) is now master before #757 and #769.

docs/PERFORMANCE.md: "What 1.3.0 changed", one row per gain and a table
of what the gains cost, with the PRs' own measurements until the release
regression suite re-records them on one VM.

benchmarks/redisvl-compat: ci.sh per the compat contract, and --junitxml
and --json flags on the harness, so compat.yml runs it as a fifth step.

* compat: skip the redisvl step for releases before 1.3.0

RedisVL's HybridQuery needs FT.HYBRID ... SCORER (#767), so a 1.2.x image
would fail eight checks on every weekly run until 1.3.0 ships. The step
reads the tag of KIVIDB_IMAGE and

**File**: `.github/workflows/compat.yml` (modified, +18/-0)
```diff
@@ -76,6 +76,24 @@ jobs:
         timeout-minutes: 15
         run: benchmarks/ci/run-harness.sh gptcache
 
+      # RedisVL's HybridQuery needs FT.HYBRID ... SCORER, which KiviDB has from 1.3.0 (#767):
+      # releases before it would fail eight checks every week, so they are skipped. A tag that is
+      # not vMAJOR.MINOR.PATCH (a master build given by hand, say) always runs.
+      - name: redisvl
+        if: ${{ !cancelled() }}
+        timeout-minutes: 5
+        run: |
+          tag=${KIVIDB_IMAGE##*/}
+          tag=${tag%%@*}
+          case $tag in *:*) tag=${tag#*:} ;; *) tag= ;; esac
+          if [[ $tag =~ ^v?([0-9]+)\.([0-9]+)\.([0-9]+)(-.*)?$ ]] &&
+            (( BASH_REMATCH[1] < 1 || (BASH_REMATCH[1] == 1 && BASH_REMATCH[2] < 3) )); then
+            echo "::notice title=redisvl::skipped for $tag: RedisVL's HybridQuery needs KiviDB 1.3.0 or later (#767)"
+            printf '### redisvl\n\nSkipped: `%s` is older than 1.3.0, which RedisVL'"'"'s HybridQuery needs (#767).\n\n' "$tag" >> "$GITHUB_STEP_SUMMARY"
+            exit 0
+          fi
+          benchmarks/ci/run-harness.sh redisvl
+
       - name: langchain
         if: ${{ !cancelled() }}
         timeout-minutes: 5
```

**File**: `CHANGELOG.md` (modified, +70/-12)
```diff
@@ -988,6 +988,31 @@ See [docs/releases/v1.3.0.md](docs/releases/v1.3.0.md) for what to check before
 
 ### Changed
 
+- **Streams take 10 to 25 times less memory (#683).** An entry was a tree
+  node of its own, with each field and value allocated apart; entries are
+  now packed into blocks that share their field names, with delta-encoded
+  IDs. `used_memory` per entry, before and after, on an Azure D32s_v5
+  (Linux x86-64, one thread): one field `f`=`v`, a million entries in one
+  stream, 158.4 to 6.1 bytes (RSS 192.0 to 6.6); one field with an 8-byte
+  value, 158.4 to 13.2; one field over 1,000 streams of 1,000 entries,
+  159.0 to 14.0; five fields with the same names, 200,000 entries, 478.5 to
+  51.2; five fields under four sets of names in turn, 478.5 to 70.4; five
+  fields with names of their own, 498.6 to 101.1; one field with a 200-byte
+  value, 350.9 to 215.8. A million one-field entries take 22 MB of process
+  RSS, down from 207 MB. (These were measured with an anchor every 16
+  entries; the released layout has one every 8, which adds about 0.13 bytes
+  an entry.) Reading costs more instructions, since entries are decoded as
+  they are returned: under callgrind on Linux aarch64, `XDEL` +3.7%,
+  `XRANGE … COUNT 1` +3.4%, `XRANGE … COUNT 10` +5.7% with one field and
+  +7.4% with five, `XREAD COUNT 10` +5.8%, while a five-field `XADD` takes
+  about 21% fewer. In throughput on an Apple Silicon laptop, commands moved
+  between -5% (`XREADGROUP` of a consumer's history) and +15% (`XRANGE` of
+  one ID). A payload whose entries are out of order (a crafted `RESTORE` or
+  RDB file) is sorted once at the end of its load: 2.0 s for 3.2 million
+  shuffled entries, where 1.2 took 0.82 s; entries in order load in 85 ms
+  instead of 271 ms. Snapshots, `DUMP` payloads, replication and the AOF
+  keep their formats, in both directions.
+
 - **An atomic slot migration holds client writes on the source for a few
   milliseconds at a time while it captures the slots.** The first cut
   through the write stream attaches the tap and lists the keys' names: that
@@ -4259,7 +4284,12 @@ See [docs/releases/v1.3.0.md](docs/releases/v1.3.0.md) for what to check before
   with 14 significant digits and `10 / 2` as `5`, and `cmsgpack` packs `10 / 2` as
   an integer and `1.5` as a 32-bit float. The docs now say scripts run on
   Lua 5.4 and list what differs from Redis, with workarounds
-  ([SCRIPTS.md](docs/SCRIPTS.md)).
+  ([SCRIPTS.md](docs/SCRIPTS.md)). The check costs 201 to 368 more
+  instructions per `string.format` call (callgrind, 200,000 calls in one
+  `EVAL`): `EVALSHA` of a script of 20 `string.format` calls went from
+  60.0k to 57.4k requests a second (-4.4%, `redis-benchmark -c 50`, Azure
+  D4s_v5). A script with no `string.format` call measured 84k and 80k a
+  second, within that VM's run-to-run noise.
 
 - **Memory freed by a large delete goes back to the system once the server
   is idle (#753).** Deleting a hash of 3M fields left `used_memory` at
@@ -4272,6 +4302,10 @@ See [docs/releases/v1.3.0.md](docs/releases/v1.3.0.md) for what to check before
   tens of milliseconds: `MEMORY PURGE` gives the memory back on demand.
   `INFO memory` has `allocator_trims` and `allocator_trims_skipped_busy`;
   `allocator-give-back no` turns it off. Linux builds on glibc only.
+  Measured on an Azure D4s_v5 (glibc 2.39), with the server idle after the
+  delete: RSS is at 16.9 MiB 1.5 s after the 3M-field `DEL` and 16.8 MiB
+  after the `HDEL`s. Redis 8.10.2 on the same VM went from 75.8 to
+  62.7 MiB over about 10 s, and from 39.1 to 13.5 MiB over about 7 s.
 
 - **A shard's table grows without holding up other clients (#752).** A
   full table grew in one step, every key hashed again with the shard
@@ -4286,6 +4320,9 @@ See [docs/releases/v1.3.0.md](docs/releases/v1.3.0.md) for what to check before
   to live, every 20 s, now hands the shard to a waiting writer between its
   turns instead of taking it back first. The longest `PING` is now 21 ms
   at 8 million keys and 20-24 ms at 17.5 million (Redis: 17-18 ms).
+  Measured on an Azure D4s_v5 with the issue's harness: pipelines of 2,000
+  `SET`s of 16-byte values from redis-py, and a `PING` every millisecond on
+  another connection. Loading takes the same time.
 
 - **An atomic slot import that does not complete keeps the keys the node
   held of those slots before it (#745).** A canceled, failed or timed-out
@@ -4302,8 +4339,12 @@ See [docs/releases/v1.3.0.md](docs/releases/v1.3.0.md) for what to check before
 - **A long `KEYS`, `SCAN` or `DEL` of a big value no longer holds up every
   other connection on the Tokio I/O model (#754).** The Tokio worker that
   got such a command was often the one waiting on the sockets for everyone,
-  so a `PING` on another connection waited for the whole command (140 ms
-  behind a `KEYS` over 2M keys). That work now runs with the worker's other
+  so a `PING` on another connection waited for the whole comman
```

**File**: `benchmarks/README.md` (modified, +1/-0)
```diff
@@ -57,6 +57,7 @@ add a step for it to `compat.yml` with its own `timeout-minutes`.
 | `semantic-kernel` | semantic-kernel 1.47.0 | a few seconds, after a `uv sync` of several minutes |
 | `haystack-valkey` | valkey-haystack 1.0.0 | under 30 s |
 | `gptcache` | GPTCache 0.1.44 | 1 to 5 min (the first run downloads its ONNX model) |
+| `redisvl` | redisvl 0.32.0, through this folder's own harness (67 checks) | seconds, after an install of under a minute (not yet timed in CI) |
 | `langchain` | langchain-redis 0.2.6, through this folder's own harness (33 checks) | under 10 s in all, the install included |
 | `langgraph` | langgraph-checkpoint-redis 0.6.0 with langgraph 1.2.19, through this folder's own harness (23 checks) | under 10 s in all, the install included |
 | `llamaindex` | llama-index-core 0.14.25 with its Redis stores, through this folder's own harness (54 checks) | under 10 s in all, the install included |
```

**File**: `benchmarks/redisvl-compat/ci.sh` (added, +25/-0)
```diff
@@ -0,0 +1,25 @@
+#!/usr/bin/env bash
+# CI entry point for this harness (the contract is in benchmarks/README.md).
+#   ci.sh setup DIR              a Python 3.12 venv with requirements.txt (redisvl 0.32.0, redis-py 8.1.0, ...)
+#   ci.sh run DIR PORT OUT.xml   redisvl_kividb_compat.py against 127.0.0.1:PORT, as JUnit XML
+# The checks are this folder's harness, which drives RedisVL's own SearchIndex, HybridQuery,
+# AggregateHybridQuery, SemanticCache and SemanticRouter (REPORT.md). A stub plays the embedding
+# model, so nothing is downloaded beyond the pinned packages and no API key is needed. Any port works.
+set -euo pipefail
+here=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
+cmd=${1:-} dir=${2:-}
+case $cmd in
+  setup)
+    rm -rf "$dir/venv"
+    uv venv -q --python 3.12 "$dir/venv"
+    VIRTUAL_ENV=$dir/venv uv pip install -q -r "$here/requirements.txt"
+    ;;
+  run)
+    port=$3 out=$4
+    # The harness exits 1 when a check fails: that is a result, written to OUT.xml, not a failed run.
+    timeout 300 "$dir/venv/bin/python" "$here/redisvl_kividb_compat.py" \
+      --url "redis://127.0.0.1:$port" --label ci --json "$dir/results.json" --junitxml "$out" || true
+    test -s "$out"
+    ;;
+  *) echo "usage: ci.sh setup DIR | ci.sh run DIR PORT OUT.xml" >&2; exit 2 ;;
+esac
```

**File**: `benchmarks/redisvl-compat/redisvl_kividb_compat.py` (modified, +45/-3)
```diff
@@ -10,8 +10,11 @@
   python redisvl_kividb_compat.py --url redis://127.0.0.1:6380 --label kividb
   python redisvl_kividb_compat.py --url redis://127.0.0.1:6399 --label redis8
 
-Writes results-<label>.json next to the script. Run the same command against stock Redis
-(for example the `redis:8.10` image) with a different --label to get a comparison.
+Writes results-<label>.json next to the script (--json PATH puts it elsewhere). Run the
+same command against stock Redis (for example the `redis:8.10` image) with a different
+--label to get a comparison. --junitxml PATH also writes the checks as JUnit XML, one
+<testcase> per check, which is what benchmarks/ci/compare.py reads in the compat workflow
+(ci.sh).
 
 What it covers, from redisvl itself:
   * SearchIndex: create, load, and query a hash index (FLAT and HNSW) and a JSON index.
@@ -47,6 +50,7 @@
 import sys
 import time
 import uuid
+import xml.etree.ElementTree as ET
 from importlib.metadata import version
 
 import redis
@@ -558,13 +562,47 @@ def added():
             pass
 
 
+def write_junit(path, seconds):
+    """The checks as JUnit XML. A check named "Group: what" is classname "redisvl.Group" and
+    name "what", so the same check has the same name against every server."""
+    failed = sum(1 for row in results if row["status"] != "PASS")
+    root = ET.Element("testsuites")
+    suite = ET.SubElement(root, "testsuite", {
+        "name": "redisvl-compat",
+        "tests": str(len(results)),
+        "failures": str(failed),
+        "errors": "0",
+        "skipped": "0",
+        "time": f"{seconds:.3f}",
+    })
+    for row in results:
+        group, sep, name = row["check"].partition(": ")
+        if not sep:
+            group, name = "", group
+        case = ET.SubElement(suite, "testcase", {
+            "classname": f"redisvl.{group}" if group else "redisvl",
+            "name": name,
+            "time": f"{row['ms'] / 1000:.3f}",
+        })
+        if row["status"] != "PASS":
+            failure = ET.SubElement(case, "failure", {"message": str(row["detail"])[:400]})
+            failure.text = str(row["detail"])
+    ET.ElementTree(root).write(path, encoding="utf-8", xml_declaration=True)
+
+
 # ---------------------------------------------------------------- main
 def main():
     parser = argparse.ArgumentParser(
         description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
     parser.add_argument("--url", default="redis://127.0.0.1:6380")
     parser.add_argument("--label", default="kividb")
+    parser.add_argument("--json", metavar="PATH",
+                        help="where to write the JSON results (default: results-<label>.json "
+                             "next to this script)")
+    parser.add_argument("--junitxml", metavar="PATH",
+                        help="also write the checks as JUnit XML, for benchmarks/ci/compare.py")
     args = parser.parse_args()
+    started = time.time()
 
     client = redis.Redis.from_url(args.url)
     server_version = client.info("server").get("redis_version", "?")
@@ -598,7 +636,8 @@ def main():
     else:
         print("lua commands seen: none")
 
-    out = os.path.join(os.path.dirname(os.path.abspath(__file__)), f"results-{args.label}.json")
+    out = args.json or os.path.join(
+        os.path.dirname(os.path.abspath(__file__)), f"results-{args.label}.json")
     with open(out, "w") as fh:
         json.dump({
             "label": args.label,
@@ -615,6 +654,9 @@ def main():
         }, fh, indent=2)
         fh.write("\n")
     print(f"wrote {out}")
+    if args.junitxml:
+        write_junit(args.junitxml, time.time() - started)
+        print(f"wrote {args.junitxml}")
     return 1 if counts["FAIL"] else 0
 
 
```

**File**: `docs/PERFORMANCE.md` (modified, +57/-0)
```diff
@@ -8,6 +8,7 @@
 
 - [Bare metal](#bare-metal)
 - [1.3.0 on Azure VMs](#130-on-azure-vms)
+- [What 1.3.0 changed](#what-130-changed)
 - [The 1.2.0 suite, on Azure VMs](#the-120-suite-on-azure-vms)
 - [Memory of small sets](#memory-of-small-sets)
 - [Memory of small hashes](#memory-of-small-hashes)
@@ -128,6 +129,62 @@ such row. These are cloud VMs, so absolute numbers are lower than on the
   <img src="../assets/benchmarks/1.3.0/migration-write-hold-light.png" alt="Slot migration: longest hold of client writes" width="720">
 </picture>
 
+## What 1.3.0 changed
+
+Every gain in 1.3.0 that has a regression suite, with the values the suite recorded:
+[benchmarks/1.3.0/regressions/](../benchmarks/1.3.0/regressions/README.md) runs the 1.2.2
+release binary, the build under test and Redis 8.10.2 on the same VM, one server at a time,
+and `baseline.json` there holds every value below with its date, VM size and commit. The
+"suite" column is the folder that measures the row again (`run-all.sh`, in that README). All
+rows are from an Azure D4s_v5, except the three of `04-long-commands`, from a D8s_v5.
+
+| What was measured | 1.2.2 | 1.3.0 | Redis 8.10.2 | Suite |
+|---|---:|---:|---:|---|
+| `redis-cli` 7.0.15 `--cluster reshard` of 1,000 slots (183,100 keys; 3 masters, 3M keys) | 381.8 s | 25.3 s | 7.1 s | `13-cluster-reshard` (#294) |
+| Connections each other master received for 2,000 `FT.SEARCH` calls (3-master cluster) | 2,000 | 1 | n/a | `12-search-fanout` (#723) |
+| Connections the target received for 2,000 `MIGRATE`s | 2,000 | 1 | 1 | `11-migrate-conns` (#726) |
+| Stream memory, one field, 1M entries (`used_memory` an entry) | 158.4 B | 6.2 B | 13.1 B | `05-stream-memory` (#683) |
+| Stream memory, five fields with shared names, 200,000 entries | 478.4 B | 14.7 B | 26.2 B | `05-stream-memory` |
+| Stream memory, five fields with unique names | 478.4 B | 54.0 B | 75.4 B | `05-stream-memory` |
+| Stream memory, one field with a 200-byte value | 350.9 B | 216.5 B | 216.3 B | `05-stream-memory` |
+| Process RSS, 1M one-field stream entries | 195.8 MiB | 20.7 MiB | 25.4 MiB | `05-stream-memory` |
+| `XINFO CONSUMERS`, 200,000 pending over 50 consumers | 65.2 ms | 0.40 ms | 0.36 ms | `06-stream-consumers` (#637) |
+| `XADD` to a stream whose `XINFO CONSUMERS` is polled every 50 ms | 42,800/s | 117,400/s | 144,100/s | `06-stream-consumers` |
+| Full `SCAN 0 MATCH schedule:* COUNT 1000`, 2,002,000 keys | 1,672 ms | 406 ms | 571 ms | `01-scan-match` (#751) |
+| Full `SCAN 0 COUNT 1000`, same keys | 3,616 ms | 2,180 ms | 2,213 ms | `01-scan-match` |
+| Longest `PING` on another connection while 8M keys are loaded (Tokio) | 112.1 ms | 9.7 ms | 8.2 ms | `02-growth-ping` (#752) |
+| Longest `PING` while 17.5M keys with `EX` are loaded | 160.5 ms | 17.0 ms | 12.2 ms | `02-growth-ping`, `FULL=1` |
+| Longest `PING` on another connection during `KEYS` over 2M keys (Tokio) | 129.3 ms | 0.4 ms | 210.6 ms | `04-long-commands` (#754) |
+| Longest `PING` during `SCAN … COUNT 2000000` (Tokio) | 269.9 ms | 0.5 ms | 468.6 ms | `04-long-commands` |
+| Longest `PING` during `DEL` of a 3M-field hash (Tokio) | 130.6 ms | 0.8 ms | 340.4 ms | `04-long-commands` |
+| Another client's `PING` during a `SAVE` of 1.5M keys (Tokio, `--threads 1`) | 333.3 ms | 1.5 ms | 501.4 ms | `07-save-ping` (#605) |
+| RSS 1.5 s after `DEL` of a 3M-field hash | 196.4 MiB | 13.6 MiB | 75.8 MiB (19.5 after 15 s) | `03-give-back` (#753) |
+| RSS 1.5 s after `HDEL` of 1M fields | 74.1 MiB | 13.6 MiB | 39.3 MiB (13.6 after 15 s) | `03-give-back` |
+| `FT.INFO` of a 1,000-document index beside 5.4M other keys | 116.3 ms | 0.12 ms | not measured | `08-ft-info` (#590) |
+| `SET`s a second beside 4 clients polling `FT.INFO` | 113 | 47,430 | not measured | `08-ft-info` |
+| Vector set memory, 768 dimensions, 50,000 vectors, `Q8` (bytes a vector, with the HNSW graph) | 3,168 (stored f32) | 1,255 | 1,526 | `09-vector-sets` (#697, #710) |
+| The same, `BIN` | 3,168 (stored f32) | 551.9 | 854.2 | `09-vector-sets` |
+| `VSIM` queries a second, 768 dimensions, 10,000 vectors, `Q8` | 921 | 11,880 | 7,461 | `09-vector-sets` |
+| RedisVL 0.32.0 checks passed | 59 of 67 | 67 of 67 | 67 of 67 (8.10.3, [REPORT.md](../benchmarks/redisvl-compat/REPORT.md)) | `10-redisvl` (#767) |
+
+"n/a": Redis has no cluster-wide search to compare with. "Not measured": the suite does not
+run Redis for that row.
+
+What these gains cost, as the same suites and the pull requests recorded it:
+
+| Cost | 1.2.2 | 1.3.0 | Where |
+|---|---:|---:|---|
+| `XRANGE … COUNT 10` over five-field entries, requests a second | 89,960 | 86,380 | `05-stream-memory`, D4s_v5 |
+| `XRANGE` of one ID, requests a second | 485,400 | 443,300 | `05-stream-memory`, D4s_v5 |
+| Stream reads, instructions a command (callgrind): `XDEL`, `XRANGE … COUNT 1`, `XRANGE … COUNT 10` with one and five fields, `XREAD COUNT 10` | | +3.7%, +3.4%, +5.7%, +7.4%, +5.8% | [#683](https://github.com/kividbio/kividb/pull/683), Linux aarc
```

#### Recent Merged Pull Requests:
- **PR #1236** (2026-12-21): AOF: the turn-over moves the log aside before the new log takes its name; a start stops on a new log without its old log (@murtazayusuf)
- **PR #1235** (2026-12-21): Add a GitHub Action at the root: uses: kividbio/kividb@<ref> (@murtazayusuf)
- **PR #1234** (2026-12-21): Tests: the chosen-slowly tests send their command on eight connections (@murtazayusuf)
- **PR #1233** (2026-12-21): Capture large packed lists in parallel at chunk boundaries (@8000cabbage)
- **PR #1232** (2026-12-17): Compat: the sidekiq-unique-jobs harness pins Sidekiq and requires examples to run (@murtazayusuf)
- **PR #1231** (2026-12-17): Docs: Redis 8.12 is the version KiviDB behaves like; a parity page for its additions (@murtazayusuf)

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

## X. AOF: the turn-over moves the log aside before the new log takes its name; a star

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kividbio/kividb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9301aa8d`: AOF: the turn-over moves the log aside before the new log takes its name; a start stops on a new log without its old log. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **A checkpoint's turn-over moves the log aside, and syncs the directory, before
  the new log takes its name.** The checkpoint writes and syncs the new log, moves
  `appendonly.aof` to `appendonly.aof.prev` and syncs the directory before writes are
  held; the writer goes on appending to the same file. At the turn-over the new log
  takes the name `appendonly.aof` (one rename with the log locked, in place of
  two), and the directory is synced before any of its writes is reported synced. A
  power failure at any step leaves every log the dataset on disk goes on from under
  `appendonly.aof`, `appendonly.aof.prev` or `appendonly.aof.rewrite.tmp`. A
  checkpoint that fails before its turn-over gives the log its name back; if it
  cannot, writes go on to `appendonly.aof.prev`, `aof_current_size` reads it, and the
  next checkpoint turns the log over from there. From the move to the turn-over the
  log is `appendonly.aof.prev` only: a copy of the data directory made then must take
  it with `dump.kdb`. One more directory sync per checkpoint, made with nothing held;
  the write path is unchanged. The files are those 1.3.0 writes and reads.
- **A start with the AOF on stops on a checkp
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9301aa8d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
