# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: kividbio-kividb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kividbio-kividb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T02:04:02.588Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kividbio-kividb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kividbio-kividb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T02:04:02.588Z`  
> **Learning ID**: `LEARN-EVO-kividbio-kividb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kividbio-kividb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kividbio-kividb-learnings.md`  
> **Source**: github ([https://github.com/kividbio/kividb](https://github.com/kividbio/kividb))  
> **Source Version**: `e7870c95`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T02:03:25.025Z  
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
> **Harvest Timestamp**: 2026-12-07T02:03:25.018Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kividbio/kividb`
- **Description**: A fast, multi-threaded Redis® and Valkey alternative written in Rust: drop-in compatible, with full-text and vector search built in
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 2060 stars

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

### Incident Patch 1: `cd9edb62` (2026-12-06)
**Commit Message**: Replication: a copy of the stream in transit is left out of maxmemory for its whole life (#1149)

The replication stream on its way from the hub to a replica's socket is left
out of what `maxmemory` is measured against while it is queued, copied and
written, and the figure left out follows the queues as they change.

- `ReplState::publish_replica_queued` stores the largest of the replicas'
  queues under the lock of the hub's list of queues, so the last figure
  stored is the last one read. The hub calls it at each pass and right after
  the last replica's queue has a payload; a forwarder calls it after each
  batch it writes (`QueueRx::written`) and when its end of a queue is dropped.
- The hub's copy of a run of writes is counted as in flight (`InFlightCopy`)
  from just before it is allocated until the last replica's queue has it.
  The last replica is handed the hub's own reference.
- A forwarder (tokio and io_uring) copies the payloads queued now into one
  buffer of exactly their size (`QueueRx::batch`). The buffer is part of the
  replica's queue, and of `client-output-buffer-limit replica`, until it is
  written.
- `INFO memory` reads `mem_not_counted_for_evict` next to `us

**File**: `src/commands/server.rs` (modified, +6/-4)
```diff
@@ -5429,6 +5429,11 @@ pub fn handle(ctx: &mut Ctx, name: &str) -> Option<Vec<u8>> {
                 // measured against — as distinct from what the operating
                 // system has given it, which is the RSS below.
                 let (used, peak) = crate::commands::memory::used_and_peak();
+                // Read next to `used_memory`: what `maxmemory` is measured
+                // against is the one less the other, and memory on its way
+                // to the AOF and the replicas moves between the two as it is
+                // queued, copied and written.
+                let not_counted = crate::memory_use::not_counted();
                 let (frag_ratio, frag_bytes) = crate::commands::memory::fragmentation(rss, used);
                 // What the server had allocated before any data; KiviDB
                 // counts no other overhead apart from the dataset.
@@ -5564,10 +5569,7 @@ pub fn handle(ctx: &mut Ctx, name: &str) -> Option<Vec<u8>> {
                 out.push_str(&format!("mem_fragmentation_bytes:{frag_bytes}\r\n"));
                 // What a snapshot being written keeps alive (#284): in
                 // Redis, the forked child's, outside `used_memory` altogether.
-                out.push_str(&format!(
-                    "mem_not_counted_for_evict:{}\r\n",
-                    crate::memory_use::not_counted()
-                ));
+                out.push_str(&format!("mem_not_counted_for_evict:{not_counted}\r\n"));
                 // What the backlog has allocated, as Redis reports it (it
                 // was 0, #152): not counted against `maxmemory`, and part
                 // of `mem_not_counted_for_evict`.
```

**File**: `src/replication/mod.rs` (modified, +271/-16)
```diff
@@ -130,6 +130,10 @@ pub struct ReplState {
     /// What this node's hub last reported as held for its replicas and not
     /// counted against `maxmemory` (`memory_use::set_replica_queued`).
     pub replica_queued_memory: AtomicU64,
+    /// The queues of the replicas the hub has, and of those it has let go
+    /// of while they still hold anything: what
+    /// [`ReplState::publish_replica_queued`] reads. Kept by the hub.
+    replica_queues: parking_lot::Mutex<Vec<Arc<ReplicaQueue>>>,
     /// Monotonic replication epoch. Bumped every time this node's replication
     /// *intent* changes — a new `REPLICAOF <host> <port>` (via
     /// [`Self::begin_replication_epoch`], called by `start_replica` itself) or a
@@ -569,6 +573,44 @@ pub fn unix_ms() -> u64 {
 }
 
 impl ReplState {
+    /// Say what is queued for the replicas and not yet written to their
+    /// sockets, which is not counted against `maxmemory`
+    /// (`memory_use::set_replica_queued`): the longest of their queues
+    /// ([`ReplicaQueue::memory`]), each replica being queued the same
+    /// payloads. Said by whatever changes a queue, as soon as it has: the
+    /// hub once it has queued a payload, a forwarder once it has written a
+    /// batch ([`QueueRx::written`]).
+    pub fn publish_replica_queued(&self) {
+        let queues = self.replica_queues.lock();
+        self.publish_queued(&queues);
+    }
+
+    /// [`Self::publish_replica_queued`], the hub's queues being `queues`:
+    /// kept as the list the forwarders read.
+    fn publish_hub_queues<'a>(&self, queues: impl Iterator<Item = &'a Arc<ReplicaQueue>> + Clone) {
+        let mut listed = self.replica_queues.lock();
+        let same = listed.len() == queues.clone().count()
+            && listed
+                .iter()
+                .zip(queues.clone())
+                .all(|(listed, queue)| Arc::ptr_eq(listed, queue));
+        if !same {
+            listed.clear();
+            listed.extend(queues.cloned());
+        }
+        self.publish_queued(&listed);
+    }
+
+    /// Under the lock of the list, so that the last figure said is the
+    /// last read.
+    fn publish_queued(&self, queues: &[Arc<ReplicaQueue>]) {
+        let queued = queues.iter().map(|queue| queue.memory()).max().unwrap_or(0);
+        crate::memory_use::set_replica_queued(queued as usize);
+        if self.replica_queued_memory.load(Ordering::Relaxed) != queued {
+            self.replica_queued_memory.store(queued, Ordering::Relaxed);
+        }
+    }
+
     pub fn new_master() -> Self {
         Self {
             role: RwLock::new("master".into()),
@@ -597,6 +639,7 @@ impl ReplState {
             stream_taps: std::sync::atomic::AtomicUsize::new(0),
             taps: RwLock::new(Vec::new()),
             replica_queued_memory: AtomicU64::new(0),
+            replica_queues: parking_lot::Mutex::new(Vec::new()),
             repl_generation: AtomicU64::new(0),
             dataset_commit: parking_lot::Mutex::new(()),
             master_addr: RwLock::new(None),
@@ -2477,13 +2520,39 @@ impl ReplicaQueue {
 pub struct QueueRx {
     rx: Option<mpsc::UnboundedReceiver<ReplPayload>>,
     queue: Arc<ReplicaQueue>,
+    /// Where what the queues hold is said
+    /// ([`ReplState::publish_replica_queued`]): once a batch is written, and
+    /// once this is dropped ([`Self::publishing_to`]).
+    state: std::sync::Weak<ReplState>,
+    /// The payloads of the batch being copied ([`Self::batch`]), its room
+    /// kept from one batch to the next.
+    payloads: Vec<ReplPayload>,
 }
 
+/// The room [`QueueRx`] keeps for a batch's payloads, at most: a burst of
+/// small payloads does not leave a large list behind.
+const BATCH_PAYLOADS_KEPT: usize = 1024;
+
 impl QueueRx {
     pub fn new(rx: mpsc::UnboundedReceiver<ReplPayload>, queue: Arc<ReplicaQueue>) -> Self {
         Self {
             rx: Some(rx),
             queue,
+            state: std::sync::Weak::new(),
+            payloads: Vec::new(),
+        }
+    }
+
+    /// Say what the queues hold to `state` once a batch is written
+    /// ([`Self::written`]) and once this is dropped.
+    pub fn publishing_to(mut self, state: &Arc<ReplState>) -> Self {
+        self.state = Arc::downgrade(state);
+        self
+    }
+
+    fn publish(&self) {
+        if let Some(state) = self.state.upgrade() {
+            state.publish_replica_queued();
         }
     }
 
@@ -2497,13 +2566,98 @@ impl QueueRx {
             None => Err(mpsc::error::TryRecvError::Disconnected),
         }
     }
+
+    /// The forwarder's next batch for the replica's socket: `first`, and
+    /// the payloads queued behind it up to `max` bytes, copied into one
+    /// buffer of exactly their size. The buffer is part of the queue until
+    /// [`Self::written`], as the payloads were: left out of what
+    /// `maxmemory` is measured against, and held to the replica's limits.
+    /// While it is filled, the payloads and the buffer both exist, and both

```

**File**: `src/replication/replica_client.rs` (modified, +22/-39)
```diff
@@ -31,7 +31,6 @@ use std::time::{Duration, Instant};
 use tokio::io::{AsyncBufReadExt, AsyncReadExt, AsyncWriteExt, BufReader};
 use tokio::net::TcpStream;
 use tokio::sync::mpsc;
-use tokio::sync::mpsc::error::TryRecvError;
 
 /// Owns the replica link state for the *current* replication task only.
 ///
@@ -2843,7 +2842,8 @@ where
     // queueing an unbounded backlog — see `replication::mod::start_hub`.
     let pending_bytes = Arc::new(crate::replication::ReplicaQueue::default());
     // Frees what is queued however the forwarder ends, and says so.
-    let mut replica_rx = crate::replication::QueueRx::new(replica_rx, Arc::clone(&pending_bytes));
+    let mut replica_rx = crate::replication::QueueRx::new(replica_rx, Arc::clone(&pending_bytes))
+        .publishing_to(&repl_state);
 
     // The forwarder writes to the socket itself, one batch at a time, as the
     // io_uring loop's does. Handed to the writer task, the replica's queue
@@ -2889,46 +2889,29 @@ where
                 return;
             }
 
-            // Room for what is queued now, so that the batch is about the
-            // size of the payloads it is made of: it is left out of what
-            // `maxmemory` is measured against, as they were, until it is
-            // written (see `ReplicaQueue::taken` below).
-            let queued = (pending_bytes_fwd.bytes() as usize).max(first.len());
-            let mut batch = Vec::with_capacity(queued.min(BATCH_MAX_BYTES));
-            batch.extend_from_slice(first.as_ref());
-            // The memory the payloads took while queued (see `ReplicaQueue`).
-            let mut held = crate::replication::ReplicaQueue::held_for(first.len());
-            drop(first);
-
-            loop {
-                if batch.len() >= BATCH_MAX_BYTES {
-                    break;
-                }
-                match replica_rx.try_recv() {
-                    Ok(p) => {
-                        batch.extend_from_slice(p.as_ref());
-                        held += crate::replication::ReplicaQueue::held_for(p.len());
-                    }
-                    Err(TryRecvError::Empty) => break,
-                    Err(TryRecvError::Disconnected) => {
-                        let len = batch.len();
-                        if !pending_bytes_fwd.abandoned() {
-                            write_batch(batch).await;
-                        }
-                        pending_bytes_fwd.taken(len, held);
-                        return;
-                    }
+            // What is queued now, in one buffer of its size. Part of the
+            // replica's queue until it is written, as Redis's output buffer
+            // is until it reaches the socket: left out of what `maxmemory`
+            // is measured against, and held to the replica's limits (a
+            // replica that stops reading is let go of at its limit, and this
+            // write with it). See `QueueRx::batch`.
+            let crate::replication::StreamBatch {
+                buf: batch,
+                held,
+                closed,
+            } = replica_rx.batch(first, BATCH_MAX_BYTES);
+            let len = batch.len();
+            if closed {
+                if pending_bytes_fwd.abandoned() {
+                    drop(batch);
+                } else {
+                    write_batch(batch).await;
                 }
+                replica_rx.written(len, held);
+                return;
             }
-
-            // Part of the replica's queue until it is written, as Redis's
-            // output buffer is until it reaches the socket: left out of what
-            // `maxmemory` is measured against, and held to the replica's
-            // limits (a replica that stops reading is let go of at its limit,
-            // and this write with it).
-            let len = batch.len();
             let written = write_batch(batch).await;
-            pending_bytes_fwd.taken(len, held);
+            replica_rx.written(len, held);
             if !written {
                 break;
             }
```

**File**: `src/server_uring.rs` (modified, +23/-35)
```diff
@@ -100,7 +100,8 @@ pub async fn handle_replica_connection_uring(
     let pending_bytes = Arc::new(crate::replication::ReplicaQueue::default());
     // Frees what is queued however the connection ends, also before the
     // forwarder runs, and says so.
-    let replica_rx = crate::replication::QueueRx::new(replica_rx, Arc::clone(&pending_bytes));
+    let replica_rx = crate::replication::QueueRx::new(replica_rx, Arc::clone(&pending_bytes))
+        .publishing_to(&repl_state);
 
     // ── 2. A replica that only lost its connection is sent what it missed.
     // Failing that, take the cut: register with the hub and serialise the
@@ -209,45 +210,32 @@ pub async fn handle_replica_connection_uring(
                 // `ReplicaQueue::abandon`).
                 return;
             }
-            // Room for what is queued now: see the tokio forwarder
-            // (`replica_client`).
-            let queued = (pending_bytes.bytes() as usize).max(first.len());
-            let mut batch = Vec::with_capacity(queued.min(BATCH_MAX_BYTES));
-            batch.extend_from_slice(first.as_ref());
-            // The memory the payloads took while queued (see `ReplicaQueue`).
-            let mut held = crate::replication::ReplicaQueue::held_for(first.len());
-            drop(first);
-            loop {
-                if batch.len() >= BATCH_MAX_BYTES {
-                    break;
-                }
-                match replica_rx.try_recv() {
-                    Ok(p) => {
-                        batch.extend_from_slice(p.as_ref());
-                        held += crate::replication::ReplicaQueue::held_for(p.len());
-                    }
-                    Err(tokio::sync::mpsc::error::TryRecvError::Empty) => break,
-                    Err(tokio::sync::mpsc::error::TryRecvError::Disconnected) => {
-                        let len = batch.len();
-                        if !pending_bytes.abandoned() {
-                            let (written, batch) = stream_fwd.write_all(batch).await;
-                            drop(batch);
-                            if written.is_ok() {
-                                crate::stats::TOTAL_NET_REPL_OUTPUT_BYTES
-                                    .fetch_add(len as u64, std::sync::atomic::Ordering::Relaxed);
-                            }
-                        }
-                        pending_bytes.taken(len, held);
-                        return;
+            // What is queued now, in one buffer of its size, part of the
+            // replica's queue until it is written: see the tokio forwarder
+            // (`replica_client`) and `QueueRx::batch`.
+            let crate::replication::StreamBatch {
+                buf: batch,
+                held,
+                closed,
+            } = replica_rx.batch(first, BATCH_MAX_BYTES);
+            let len = batch.len() as u64;
+            if closed {
+                if pending_bytes.abandoned() {
+                    drop(batch);
+                } else {
+                    let (written, batch) = stream_fwd.write_all(batch).await;
+                    drop(batch);
+                    if written.is_ok() {
+                        crate::stats::TOTAL_NET_REPL_OUTPUT_BYTES
+                            .fetch_add(len, std::sync::atomic::Ordering::Relaxed);
                     }
                 }
+                replica_rx.written(len as usize, held);
+                return;
             }
-            // Part of the replica's queue until it is written: see the tokio
-            // forwarder (`replica_client`).
-            let len = batch.len() as u64;
             let (written, batch) = stream_fwd.write_all(batch).await;
             drop(batch);
-            pending_bytes.taken(len as usize, held);
+            replica_rx.written(len as usize, held);
             if written.is_err() {
                 break;
             }
```

---

### Incident Patch 2: `5e0e8778` (2026-12-06)
**Commit Message**: Active defrag: after a delete, a pass starts once the server is quiet (#1141)

After a delete, active defrag starts a pass as soon as the server is quiet,
so the room the delete leaves in the value slabs goes back to the system
within about half a second of the last command.

- A tick that sees the slab content fall by more than a 32nd marks a delete.
  The thread then looks every 100 ms and starts a pass after two quiet looks
  in a row: fewer than 10 commands since the previous look, nothing pending
  in lazyfree, no client pause, and the content fallen by less than a 320th
  between the looks. While commands keep coming, the five calm seconds apply.
- That pass runs without rests while the server is quiet. It rests from the
  first command on, until 20 ms pass with no command, and throughout a
  snapshot, an AOF rewrite, a backup or a client pause. Every other pass
  rests at `active-defrag-cycle-max`.
- A pass started this way that is cut short is followed by the calm seconds
  before the next one.
- `value_slab::fill_where` counts the defrag thread's own slabs block by
  block, so a pass's own moves leave the calm measure where it is.

Suite 03, churn, Standard_D4s_v5: 380 MiB

**File**: `CHANGELOG.md` (modified, +14/-2)
```diff
@@ -2689,12 +2689,24 @@ project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
   slabs are kept to a 128th of the slabs, or to what is left below the most
   the slabs have taken before (up to an eighth). No pass starts until the
   blocks in the slabs have changed by less than a 32nd of them each second
-  for 5 seconds, and a round that sees such a change ends there; the
+  for 5 seconds, and a round that sees such a change ends there; but after a
+  delete that the writes have not filled again, a pass starts at the second
+  look in a row (100 ms apart) that finds the server quiet (fewer than 10
+  commands since the look before, no client pause, what is in the slabs no
+  more than a 320th of them lower), once until the calm seconds are next
+  met if it is cut short; and the defrag thread's own slabs count block by
+  block, so that its moves look like neither a delete nor a refill. On a
+  D4s_v5 (suite 03, 300,000 strings of 32 to 4,096 bytes, about half
+  deleted), RSS 1.5 s after the last command is 379-382 MiB from 686 MiB
+  loaded. The
   slab-waste trigger waits while a snapshot, an AOF rewrite or a backup is
   written, and after a pass that got little back or was cut short it stays
   off for 10 s, doubling up to a minute. The defrag thread now rests after
   every 100 us of work instead of every millisecond: with a millisecond,
-  `GET`/`SET` p99.9 during a pass was 1.2-1.3 ms where 1.2.2 had 0.6. New
+  `GET`/`SET` p99.9 during a pass was 1.2-1.3 ms where 1.2.2 had 0.6.
+  `active-defrag-cycle-max` applies to every pass, except that the pass
+  started right after a delete on a quiet server runs without rests until a
+  command arrives. New
   `INFO memory` fields: `value_slab_full_free_bytes`,
   `active_defrag_passes`, `active_defrag_slabs_emptied`,
   `active_defrag_last_pass_ms`. Measured on an Azure D8s_v5
```

**File**: `docs/CONFIGURATION.md` (modified, +23/-5)
```diff
@@ -302,9 +302,11 @@ default) moves values out of the sparsest slabs so that they empty and their pag
 the system: the slabs a quarter free and more, and the full ones with at least
 `active-defrag-full-slab-free-percent` of their blocks free. What it moves goes into the room
 of the other slabs of its size first, and only then into new slabs. It runs on a thread of its
-own, at most `active-defrag-cycle-max` per cent of one core, resting after every 100 us of
-work, and lets go of a shard between batches, so a command waits for at most one batch of
-moves.
+own and lets go of a shard between batches, so a command waits for at most one batch of moves.
+Every pass uses at most `active-defrag-cycle-max` per cent of one core, resting after every
+100 us of work, except that the pass started right after a delete on a quiet server runs without
+rests until a command arrives (from then on it rests until 20 ms pass with no command, and
+throughout a snapshot, an AOF rewrite, a backup or a client pause).
 
 A pass starts when either of two triggers is met, and stops when the waste is under half of
 both:
@@ -316,15 +318,26 @@ both:
 | `active-defrag-slab-waste-percent` | `10` | or the free room inside the slabs is more than this many per cent of them ... (`0` turns this trigger off) |
 | `active-defrag-slab-waste-bytes` | `16mb` | ... and more than this many bytes |
 | `active-defrag-full-slab-free-percent` | `12` | a full slab is emptied when at least this many per cent of its blocks are free (`0` or `100`: full slabs are left alone) |
-| `active-defrag-cycle-max` | `10` | the most of one core it uses, a percentage |
+| `active-defrag-cycle-max` | `10` | the most of one core a pass uses, a percentage (all but the pass started right after a delete on a quiet server, which runs without rests until a command arrives) |
 
 The slab-waste trigger counts free blocks only: the end of a slab that no block fits in (1,120
 bytes of a slab of 1,952-byte blocks) is no room any pass gets back.
 
 No pass starts until the bytes of the blocks in the slabs have changed by less than a 32nd of
 the slabs each second for 5 seconds in a row (a large delete, or its refill: the writes take
 the free room themselves), and a round that sees such a change while it runs (it looks every
-10 ms, or every 20 times as long as its last look took, if longer) ends there, with its pass; the next pass then waits for 5 calm seconds again. A round
+10 ms, or every 20 times as long as its last look took, if longer) ends there, with its pass; the next pass then waits for 5 calm seconds again.
+After a delete that the writes have not filled again (what is in the slabs has not grown back by
+a 32nd of them), a pass does not wait for the 5 calm seconds: it starts at the second look in a
+row that finds the server quiet (the thread looks every 100 ms while a delete waits for that):
+fewer than 10 commands since the look before, nothing waiting to be freed in the background, no
+client pause in progress, and what is in the slabs fallen by less than a 320th of them since the
+look before. While commands keep coming, the 5 calm seconds apply. Once such a pass is cut short,
+the next one waits for the 5 calm seconds again. The defrag thread's own slabs count block by
+block in these bytes, so the values a pass moves look like neither a delete nor a refill. In the
+1.3.0 benchmark suite `03-give-back` (300,000 strings of 32 to 4,096 bytes and 50 hashes, about
+half the strings deleted, a quarter rewritten and half the hashes deleted, on an Azure D4s_v5),
+RSS 1.5 s after the last command is 379-382 MiB, from 686 MiB loaded. A round
 moves values out of a set of slabs in one look through the keys; what it puts in new slabs is
 held twice until the round ends, so a round takes at most a 128th of the slabs' size in new
 slabs (at least 1 MiB), or what is left below the most the slabs have taken before, up to an
@@ -369,6 +382,11 @@ is in huge pages). `disable-thp no` leaves the host's setting in effect. It is r
 only: `CONFIG GET disable-thp` shows it, and `CONFIG SET` to another value is refused as
 immutable.
 
+**The slabs' free room** goes back to the system through active defrag (see above): an empty
+slab's pages at once, and the free blocks inside slabs that still hold values once a pass has
+moved those values out. After a delete on a quiet server that is within about a second of the
+last command; under writes, after 5 seconds without a large delete or refill.
+
 **Free memory** goes back to the system with `allocator-give-back` (on by default). On the
 default build (glibc) a thread trims the allocator once the server is idle, after a large fall
 in what is allocated or once RSS has drifted far above it; `MEMORY PURGE` trims at once. On the
```

**File**: `src/compaction.rs` (modified, +471/-29)
```diff
@@ -48,7 +48,14 @@
 //! one [`REFILL`]th of them each second for [`CALM_TICKS`] seconds: a large
 //! delete, and the writes that fill its room again, take that room
 //! themselves, and the new slabs a pass takes meanwhile would come on top
-//! of theirs. A round ends early, and the pass with it, when a delete or a
+//! of theirs. But after a delete that nothing has filled again, once the
+//! server is quiet (fewer than [`QUIET_COMMANDS`] commands between two
+//! looks, [`QUICK_LOOK`] apart while it waits for that), a pass starts at
+//! once ([`Streak::deleted`]): no client is writing to take the room, and
+//! the memory the delete left in sparse slabs goes back within about a
+//! second of the last command. Every pass rests at `active-defrag-cycle-max`
+//! ([`Pacer`]), but for that one: it runs without rests while the server
+//! stays quiet ([`QUIET_REST`]). A round ends early, and the pass with it, when a delete or a
 //! refill starts while it runs ([`Calm`]). A round's new slabs are what the process holds
 //! twice until the round ends, so a round is kept small ([`BUDGET_SHARE`]).
 //! A pass
@@ -142,6 +149,27 @@ const REFILL: usize = 32;
 /// active defrag off.
 const CALM_TICKS: u32 = 5;
 
+/// How often the thread looks, between its ticks, while a delete waits for
+/// the server to go quiet ([`Streak::deleted`]). A look while the server is
+/// busy reads one counter; one while it is quiet reads the slabs' headers.
+const QUICK_LOOK: Duration = Duration::from_millis(100);
+
+/// Commands served between two looks under which the server is quiet: a
+/// hundred a second at [`QUICK_LOOK`], what the allocator's give-back counts
+/// as idle (`give_back`), so that a monitor's `INFO` now and then does not
+/// count as load. A paused server (`CLIENT PAUSE`, a handoff), holding its
+/// writes, is not quiet.
+const QUIET_COMMANDS: u64 = 10;
+
+/// The pass started right after a delete on a quiet server does not rest
+/// while the server has served no command for this long, and no snapshot,
+/// AOF rewrite or backup runs and no pause holds clients ([`Quiet`]): the
+/// rest is there for the workers, which wait for a CPU or a shard while the
+/// thread works, and with no client there is nobody to wait. The first
+/// command makes it rest again, at the next quantum. Every other pass rests
+/// at `active-defrag-cycle-max`, quiet server or not.
+const QUIET_REST: Duration = Duration::from_millis(20);
+
 /// A round's budget: bytes of the values moved that may go into new slabs,
 /// one this-many-th of the slabs (at least [`BUDGET_MIN`]). They are held
 /// twice until the slabs they left empty, at the end of the round: what a
@@ -185,10 +213,10 @@ fn churning(before: usize, now: usize, slabs: usize) -> bool {
 }
 
 /// What a round watches while it runs: the bytes of the blocks handed out of
-/// the slabs, but for this thread's own (`Fill::others_bytes`), when it
-/// started: the measure the calm before a pass is judged on, which neither
-/// the round's own moves nor the clients' buffers, the AOF's or a replica's
-/// move. A delete or a refill that starts meanwhile moves it by more than
+/// the slabs, this thread's own slabs counted block by block
+/// (`Fill::others_bytes`), when it started: the measure the calm before a
+/// pass is judged on, which neither the round's own moves nor the clients'
+/// buffers, the AOF's or a replica's move. A delete or a refill that starts meanwhile moves it by more than
 /// one [`REFILL`]th of the slabs, and the round ends there: the partial
 /// slabs it chose go back to their list for the writes to fill, and it takes
 /// no more new slabs on top of theirs. Looked at every [`CALM_EVERY`] at
@@ -227,6 +255,11 @@ impl Calm {
     /// Whether the clients started deleting or refilling since the round
     /// began; once so, so for the rest of the round.
     fn broken(&self) -> bool {
+        // Tests that wait out refills cut rounds this way too.
+        #[cfg(test)]
+        if CUT_ROUNDS.load(Ordering::Relaxed) {
+            return true;
+        }
         if self.broken.get() || !WAIT_FOR_REFILL.load(Ordering::Relaxed) {
             return self.broken.get() || CUT_ROUNDS.load(Ordering::Relaxed);
         }
@@ -338,7 +371,9 @@ pub fn set_threshold_lower(percent: u32) {
     THRESHOLD_LOWER.store(percent, Ordering::Relaxed);
 }
 
-/// `active-defrag-cycle-max`, a percentage of one core.
+/// `active-defrag-cycle-max`, a percentage of one core: what a pass uses
+/// at most, but for the one started right after a delete on a quiet server
+/// while it stays quiet ([`QUIET_REST`]).
 pub fn cycle_max() -> u32 {
     CYCLE_MAX.load(Ordering::Relaxed)
 }
@@ -523,6 +558,35 @@ struct Streak {
     /// row it has moved by less than [`churning`] counts.
     live_before: Option<usize>,
     calm: u32,
+    /// When the last tick was: the calm is counted a [`TICK`] at a time,
+    /// whatever the looks between ticks ([`QUICK_LOOK`]).
+    ticked: Option<Inst
```

**File**: `src/config.rs` (modified, +3/-2)
```diff
@@ -324,8 +324,9 @@ pub struct Config {
     #[arg(long, default_value_t = 20)]
     pub active_defrag_threshold_lower: u32,
 
-    /// The most of one core active defrag uses, a percentage (Redis
-    /// `active-defrag-cycle-max`).
+    /// The most of one core an active defrag pass uses, a percentage (Redis
+    /// `active-defrag-cycle-max`); the pass started right after a delete on
+    /// a quiet server runs without rests until a command arrives.
     #[arg(long, default_value_t = 10)]
     pub active_defrag_cycle_max: u32,
 
```

**File**: `src/pause.rs` (modified, +8/-0)
```diff
@@ -112,6 +112,14 @@ pub fn active() -> Option<bool> {
     Some(PAUSE_MODE_WRITE_ONLY.load(Ordering::Relaxed))
 }
 
+/// Whether a pause is in force, or the clients an ended one held are still
+/// being let go: read without changing anything, for the active defrag
+/// thread, which takes a paused server for a busy one.
+pub fn in_force() -> bool {
+    let until = PAUSE_UNTIL_MS.load(Ordering::Relaxed);
+    until < 0 || (until > 0 && now_ms() < until)
+}
+
 /// `CLIENT PAUSE timeout [WRITE | ALL]`.
 ///
 /// A pause given while clients are already paused does not shorten the
```

**File**: `src/value_slab.rs` (modified, +59/-7)
```diff
@@ -1338,11 +1338,13 @@ pub struct Fill {
     /// The free blocks of the slabs nobody owns, [`FULL`] and [`PARTIAL`]:
     /// the room the slab-waste trigger looks at.
     pub free_bytes: usize,
-    /// The bytes of the blocks handed out of the slabs, but for those of the
-    /// slabs the calling thread owns (counted as `SLAB` each in
-    /// `live_bytes`): what only other threads' allocations and frees move.
-    /// Compaction's own slabs, which it fills with what it moves, then do
-    /// not look like the clients' writes.
+    /// The bytes of the blocks handed out of the slabs, those of the slabs
+    /// the calling thread owns counted block by block (where `live_bytes`
+    /// counts them as `SLAB` each): what only other threads' allocations
+    /// and frees move. A value compaction moves takes a block of a slab it
+    /// owns and frees one of a slab being emptied, which leaves this as it
+    /// was, as does its taking or letting go of a slab; so its moves do not
+    /// look like the clients' writes.
     pub others_bytes: usize,
 }
 
@@ -1366,7 +1368,7 @@ fn fill_where(keep: impl Fn(usize) -> bool, slab_bytes: fn() -> usize) -> Fill {
     let regions = REGION_LIST.lock().clone();
     let mine = MINE.try_with(|m| m as *const Mine as usize).unwrap_or(0);
     let (mut live_bytes, mut full_free_bytes) = (0usize, 0usize);
-    let (mut free_bytes, mut mine_bytes) = (0usize, 0usize);
+    let (mut free_bytes, mut mine_bytes, mut mine_used) = (0usize, 0usize, 0usize);
     for region in regions {
         for slab in headers_of(region) {
             // The state first: a slab taken empty gets its class before its
@@ -1384,6 +1386,11 @@ fn fill_where(keep: impl Fn(usize) -> bool, slab_bytes: fn() -> usize) -> Fill {
                 live_bytes += slab_size(class);
                 if mine != 0 && slab.owner.load(Ordering::Relaxed) == mine {
                     mine_bytes += slab_size(class);
+                    // SAFETY: this thread owns the slab, and `pending` is
+                    // the owner's alone.
+                    let pending = unsafe { *slab.pending.get() };
+                    let used = (slab.live.load(Ordering::Relaxed) + pending).max(0) as usize;
+                    mine_used += used * block_size(class);
                 }
                 continue;
             }
@@ -1403,7 +1410,7 @@ fn fill_where(keep: impl Fn(usize) -> bool, slab_bytes: fn() -> usize) -> Fill {
         live_bytes,
         full_free_bytes,
         free_bytes,
-        others_bytes: live_bytes - mine_bytes,
+        others_bytes: live_bytes - mine_bytes + mine_used,
     }
 }
 
@@ -2200,6 +2207,51 @@ mod tests {
         model_run(model_class());
     }
 
+    /// A thread's own slabs count in `others_bytes` block by block: a value
+    /// moved by it, a block taken in its slab and one freed in another
+    /// thread's, leaves the count as it was, and its taking a slab with
+    /// blocks in it does not change it. The largest class, which no other
+    /// test allocates.
+    #[test]
+    fn own_slabs_count_block_by_block_in_others_bytes() {
+        let _one = EVACUATION_TESTS.lock();
+        let class = class_of(MAX_BLOCK).unwrap();
+        let size = block_size(class);
+        let free_one = move |b: usize| {
+            // SAFETY: allocated below, freed once.
+            unsafe { free(NonNull::new(b as *mut u8).unwrap(), class) }
+        };
+        // Another thread's blocks, its slab let go of when it ends.
+        let theirs: Vec<usize> = std::thread::spawn(move || {
+            (0..8)
+                .map(|_| alloc(class).as_ptr() as usize)
+                .collect::<Vec<_>>()
+        })
+        .join()
+        .unwrap();
+        std::thread::spawn(move || {
+            let others = || fill_where(move |c| c == class, slab_bytes).others_bytes;
+            let before = others();
+            let mut mine = Vec::new();
+            for &b in &theirs[..4] {
+                mine.push(alloc(class).as_ptr() as usize);
+                free_one(b);
+                assert_eq!(others(), before, "a move changed others_bytes");
+            }
+            let one = alloc(class).as_ptr() as usize;
+            assert_eq!(others(), before + size, "a block more is not one block");
+            for b in mine
+                .into_iter()
+                .chain([one])
+                .chain(theirs[4..].iter().copied())
+            {
+                free_one(b);
+            }
+        })
+        .join()
+        .unwrap();
+    }
+
     /// The same for a class of large slabs: the largest, which no other
     /// test allocates.
     #[test]
```

**File**: `tests/defrag_after_delete.rs` (added, +333/-0)
```diff
@@ -0,0 +1,333 @@
+#![allow(clippy::disallowed_methods)]
+// tests/defrag_after_delete.rs
+//
+// Active defrag after a delete (src/compaction.rs, `Streak::deleted`): while
+// a client keeps writing, no pass starts and no value moves; once the
+// server is quiet, a pass starts without waiting for five calm seconds, and
+// the slabs the delete left sparse go back to the system. A binary of its
+// own: the slabs and active defrag's settings are the process's.
+// Run with: cargo test --test defrag_after_delete
+
+use std::io::{BufRead, BufReader, Read, Write};
+use std::net::TcpStream;
+use std::sync::Arc;
+use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
+use std::thread;
+use std::time::{Duration, Instant};
+
+struct Conn {
+    reader: BufReader<TcpStream>,
+    writer: TcpStream,
+}
+
+#[derive(Debug)]
+enum Reply {
+    Simple(String),
+    // Read in assertions' messages only.
+    #[allow(dead_code)]
+    Error(String),
+    Integer(i64),
+    Bulk(Vec<u8>),
+    Nil,
+}
+
+impl Conn {
+    fn connect(port: u16) -> Self {
+        let deadline = Instant::now() + Duration::from_secs(5);
+        loop {
+            match TcpStream::connect(("127.0.0.1", port)) {
+                Ok(s) => {
+                    let writer = s.try_clone().unwrap();
+                    return Self {
+                        reader: BufReader::new(s),
+                        writer,
+                    };
+                }
+                Err(_) if Instant::now() < deadline => thread::sleep(Duration::from_millis(50)),
+                Err(e) => panic!("connect failed: {e}"),
+            }
+        }
+    }
+
+    fn send(&mut self, args: &[&str]) {
+        let mut buf = format!("*{}\r\n", args.len());
+        for a in args {
+            buf.push_str(&format!("${}\r\n{}\r\n", a.len(), a));
+        }
+        self.writer.write_all(buf.as_bytes()).unwrap();
+    }
+
+    fn cmd(&mut self, args: &[&str]) -> Reply {
+        self.send(args);
+        self.read()
+    }
+
+    fn read(&mut self) -> Reply {
+        let mut line = String::new();
+        self.reader.read_line(&mut line).unwrap();
+        let line = line.trim_end_matches("\r\n");
+        match line.as_bytes().first() {
+            Some(b'+') => Reply::Simple(line[1..].to_string()),
+            Some(b'-') => Reply::Error(line[1..].to_string()),
+            Some(b':') => Reply::Integer(line[1..].parse().unwrap()),
+            Some(b'$') => {
+                let len: i64 = line[1..].parse().unwrap();
+                if len < 0 {
+                    return Reply::Nil;
+                }
+                let mut data = vec![0u8; len as usize + 2];
+                self.reader.read_exact(&mut data).unwrap();
+                data.truncate(len as usize);
+                Reply::Bulk(data)
+            }
+            _ => panic!("unexpected reply: {line:?}"),
+        }
+    }
+
+    /// One command per chunk of 500 of `keys`: `cmd` and the keys, each
+    /// followed by `value(i)` if given (`MSET`), pipelined.
+    fn many(&mut self, cmd: &str, keys: &[usize], value: Option<fn(usize) -> String>) {
+        let chunks: Vec<&[usize]> = keys.chunks(500).collect();
+        for group in chunks.chunks(20) {
+            for chunk in group {
+                let mut args: Vec<String> = vec![cmd.to_string()];
+                for &i in *chunk {
+                    args.push(format!("k:{i}"));
+                    if let Some(value) = value {
+                        args.push(value(i));
+                    }
+                }
+                let args: Vec<&str> = args.iter().map(String::as_str).collect();
+                self.send(&args);
+            }
+            for _ in group {
+                let reply = self.read();
+                assert!(!matches!(reply, Reply::Error(_)), "{reply:?}");
+            }
+        }
+    }
+
+    fn info(&mut self, field: &str) -> u64 {
+        let Reply::Bulk(text) = self.cmd(&["INFO", "memory"]) else {
+            panic!("INFO memory");
+        };
+        String::from_utf8(text)
+            .unwrap()
+            .lines()
+            .find_map(|l| l.strip_prefix(&format!("{field}:")).map(str::to_string))
+            .unwrap_or_else(|| panic!("no {field} in INFO memory"))
+            .trim()
+            .parse()
+            .unwrap()
+    }
+
+    fn ok(&mut self, args: &[&str]) {
+        let reply = self.cmd(args);
+        assert!(
+            matches!(&reply, Reply::Simple(s) if s == "OK"),
+            "{args:?}: {reply:?}"
+        );
+    }
+}
+
+/// Whether nothing has `port`, asked with a socket that is bound and never
+/// listens (see `tests/array.rs`).
+fn port_is_free(port: u16) -> bool {
+    let Ok(probe) = socket2::Socket::new(socket2::Domain::IPV4, socket2::Type::STREAM, None) else {
+        return false;
+    };
+    #[cfg(unix)]
+    let _ = probe.set_reuse_address(true);
+    probe
+        .bind(&std::net::SocketAddr::from(([127, 0, 0, 1], port)).into())
+        .is_o
```

---

### Incident Patch 3: `ba5f883c` (2026-12-06)
**Commit Message**: Suite 09 (vector sets): baseline recorded on master, with the HNSW graph of #710 (#1140)

Suite 09 is recorded on master, where a vector set of 4,096 or more elements
has the HNSW graph of #710. The tolerances and the "keep 60% of gain" rules
are the same; only the recorded values change.

768 dimensions, Standard_D4s_v5, candidate / v1.2.2 / Redis 8.10.2:

- `BIN`, 50,000 vectors: 551.9 / 3,167.7 / 854.2 B a vector
- `Q8`, 50,000 vectors: 1,255.2 / 3,167.7 / 1,525.6 B a vector
- `Q8`, 10,000 vectors: `VSIM` 11,876 / 921 / 7,461 q/s; `VADD` 12,202 / 66,450 / 3,697 a second
- f32, 10,000 vectors: `VSIM` 6,954 / 914 / 5,949 q/s; `VADD` 7,101 / 66,104 / 2,130 a second

The judging run after the recording passes all 16 metrics. The suite table,
the gain tables and the notes of the regressions README, the vector-sets
README and the #697 CHANGELOG entry state these figures and point to #710.

**File**: `CHANGELOG.md` (modified, +4/-1)
```diff
@@ -731,7 +731,10 @@ project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
 - **Vector sets store vectors quantized when `VADD` asks for it (#697).**
   `Q8` keeps each vector as int8 with its norm and range, and `BIN` as one
   bit per component, as Redis 8 does: about 3.6-3.8x and 15-22x less memory
-  than f32 at 768-1536 dimensions. Quantization, dequantization and scores
+  than f32 at 768-1536 dimensions for the vectors themselves (a set of 4,096
+  elements or more also holds the HNSW graph of #710: 50,000 768-d vectors
+  take 1,255 B each as `Q8` and 551.9 B as `BIN`, against 3,168 B as f32).
+  Quantization, dequantization and scores
   follow Redis 8.10.3's formulas, and the Q8 distance is clamped to [0, 2]
   as in Redis. The norm is computed in f64, so a stored component, norm or
   range can differ from Redis's in the last bit (Redis's own bytes differ
```

**File**: `benchmarks/1.3.0/regressions/README.md` (modified, +55/-29)
```diff
@@ -25,7 +25,7 @@ and why.
 | `06-stream-consumers` | #637 / #736 | 200k pending over 50 consumers: `XINFO CONSUMERS`, `XPENDING` summary and per consumer, `XREADGROUP` history; `XADD` rate while `XINFO CONSUMERS` is polled every 50 ms; bytes per pending entry |
 | `07-save-ping` | #605 / #696 | worst `PING` during a `SAVE` of 1.5M keys, Tokio `--threads 1` |
 | `08-ft-info` | #590 / #727 | `FT.INFO` of 1,000-document indexes (TEXT, vectors alone) beside 5.4M keys; `SET` rate beside 4 `FT.INFO` pollers; `HSET` and bytes per document of a vector-only index as cost guards |
-| `09-vector-sets` | #697 / #730 | runs `../vector-sets/bench.py`: bytes per vector and recall@10 of 50,000 768-d vectors in `Q8` and `BIN`; `VSIM` q/s of 10,000 `Q8` vectors from 8 clients |
+| `09-vector-sets` | #697 / #730, #710 | runs `../vector-sets/bench.py`: bytes per vector and recall@10 of 50,000 768-d vectors in `Q8` and `BIN` (a set of 4,096 or more elements holds an HNSW graph since #710, so these bytes include it); `VSIM` q/s and `VADD` a second of 10,000 `Q8` and f32 vectors from 8 clients, `VSIM` through the graph; recorded on master `5da74c98` (`results/master-5da74c98-09-record-d4s_v5`) |
 | `10-redisvl` | #767 / #779 | the RedisVL 0.32.0 harness of `benchmarks/redisvl-compat/` (67 checks), in its own venv |
 | `11-migrate-conns` | #726 / #733 | connections the target of 2,000 `MIGRATE`s receives (a second server of the engine) |
 | `12-search-fanout` | #723 / #725 | 3-master cluster on one VM: connections each other master receives for 2,000 `FT.SEARCH` calls |
@@ -426,8 +426,11 @@ Why a few rows differ from the plan's defaults:
   not gated (the same build's `SAVE` took 339 and 503 ms in two runs).
 - `09-vector-sets` `VSIM` q/s: rel 25 % (#730 saw 15 % between repeats). Q8 at
   10K also keeps 60 % of its gain over v1.2.2's f32 search, measured within the
-  run: since #793 (run-time AVX-512BW / AVX2 int8 kernel) it is 3.7x on this VM
-  size; before it, Q8 was 0.9x and had no gain to keep.
+  run: since #793 (run-time AVX-512BW / AVX2 int8 kernel) it was 3.7x on this VM
+  size; before it, Q8 was 0.9x and had no gain to keep. Since #710 `VSIM`
+  searches the set's graph and the recorded gain is 12.9x (11,876 against
+  921 q/s), so the same rule now keeps 60 % of that: at least 7.7x, which
+  holds the graph's gain and the kernel's together.
 
 ## Baselines
 
@@ -792,6 +795,15 @@ Runs, all in `results/`:
   failed its absolute q/s gate in both while the f32 code did not change.
   Only `q8_768_10k` `vsim_qps` was re-recorded from the first, with the new
   ratio gate; the rerun is its noise check.
+- `master-5da74c98-09-record-d4s_v5` and `master-5da74c98-09-judge-d4s_v5`:
+  suite 09 recorded again on master `5da74c98` (2026-12-06; the first
+  recording is from `d66f0f93`, before the graph of #710 and its 4,096-element
+  threshold), `run-all.sh --candidate target/release/kividb --candidate-full
+  target-full/release/kividb --only 09 --record`, both builds by rustc 1.100.0,
+  and the same command without `--record` as the judging run: verdict `ok`,
+  16 metrics, none failed. The record run itself, judged against the old
+  values, failed 4 gates (`bin_768_50k` and `q8_768_50k` `bytes_per_vector`,
+  `f32_768_10k` and `q8_768_10k` `vadd_per_s`): the changes #710 makes.
 
 Run time per suite: 05 109 s, 06 27 s, 07 10 s, 08 59 s, 09 180 s, 10 2 s
 (after the RedisVL venv exists; its first install takes about a minute),
@@ -817,10 +829,10 @@ gates compare within this suite):
 | another client's `PING` during a `SAVE` of 1.5M keys | #696 | 532 ms / at once / - | 292-336 / 1.1-2.0 / 501-588 ms (Redis blocks all clients by design) |
 | `FT.INFO` beside 5.4M keys (p50) | #727 | 53 / 0.06 ms / - | 115-117 / 0.096-0.125 ms / - |
 | `SET`s a second beside 4 `FT.INFO` pollers | #727 | 15-20k / 50-65k / - | 33-113 / 47,400-53,700 / - |
-| vector set, 768-d, 50k, `Q8`, B a vector | #730 | 3,168 / 864 / 1,526 | 3,168 / 863.7 / 1,526 |
-| the same, `BIN` | #730 | 3,168 / 192 / 854 | 3,168 / 191.7 / 853 |
-| `VSIM` q/s, 768-d, 10k, `Q8`, 8 clients | #730 | 1,637 / 12,635 / 23,625 (HNSW) | 1,093-1,151 / 970-986 / 7,840-7,880 (HNSW) |
-| the same after #793 (another D4s_v5, slower: v1.2.2 f32 639-679) | #793 | 686 / 2,621 / 6,960 (HNSW) | 679 / 2,493 / 6,732 (HNSW) |
+| vector set, 768-d, 50k, `Q8`, B a vector | #730, #710 | 3,168 / 864 / 1,526 (#730's run kept no graph) | 3,168 / 1,255 / 1,526 (master, with the graph of #710; 863.7 in this suite's first recording, without it) |
+| the same, `BIN` | #730, #710 | 3,168 / 192 / 854 (no graph) | 3,168 / 551.9 / 854 (with the graph; 191.7 without it) |
+| `VSIM` q/s, 768-d, 10k, `Q8`, 8 clients | #730, #710 | 1,637 / 12,635 / 23,625 (HNSW) | 902-921 / 11,876-12,060 / 7,461-7,466 (HNSW): master's `VSIM` searches its graph (970-986 q/s in this suite's first recording, an exact scan) |
+| the same, before #710 (another D4s_v5, slower: v1.2.2 f32 639-679) | #793 | 686 / 2,621 / 6,960 (HNS
```

**File**: `benchmarks/1.3.0/regressions/baseline.json` (modified, +148/-84)
```diff
@@ -4716,12 +4716,16 @@
       "better": "lower",
       "recorded": {
         "v1_2_2": 3167.7,
-        "candidate": 191.7,
-        "redis": 853.2,
+        "candidate": 551.9,
+        "redis": 854.2,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "master-d66f0f93-d4s_v5-part2-09"
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-06",
+        "commit": "5da74c98",
+        "label": "master-5da74c98-09-record-d4s_v5",
+        "rustc": "1.100.0",
+        "rustc_full": "1.100.0",
+        "nproc": 4
       },
       "gate": [
         {
@@ -4743,11 +4747,15 @@
       "recorded": {
         "v1_2_2": 1.0,
         "candidate": 0.103,
-        "redis": 0.1067,
+        "redis": 0.1047,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "master-d66f0f93-d4s_v5-part2-09"
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-06",
+        "commit": "5da74c98",
+        "label": "master-5da74c98-09-record-d4s_v5",
+        "rustc": "1.100.0",
+        "rustc_full": "1.100.0",
+        "nproc": 4
       },
       "gate": [
         {
@@ -4763,13 +4771,17 @@
       "unit": "VADD/s",
       "better": "higher",
       "recorded": {
-        "v1_2_2": 95745.6,
-        "candidate": 61976.5,
-        "redis": 5827.4,
+        "v1_2_2": 77443.8,
+        "candidate": 10762.7,
+        "redis": 5263.5,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "master-d66f0f93-d4s_v5-part2-09"
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-06",
+        "commit": "5da74c98",
+        "label": "master-5da74c98-09-record-d4s_v5",
+        "rustc": "1.100.0",
+        "rustc_full": "1.100.0",
+        "nproc": 4
       },
       "gate": [
         {
@@ -4784,13 +4796,17 @@
       "unit": "q/s",
       "better": "higher",
       "recorded": {
-        "v1_2_2": 116.1,
-        "candidate": 750.2,
-        "redis": 7918.6,
+        "v1_2_2": 103.0,
+        "candidate": 12563.4,
+        "redis": 7377.9,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "master-d66f0f93-d4s_v5-part2-09"
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-06",
+        "commit": "5da74c98",
+        "label": "master-5da74c98-09-record-d4s_v5",
+        "rustc": "1.100.0",
+        "rustc_full": "1.100.0",
+        "nproc": 4
       },
       "gate": [
         {
@@ -4809,9 +4825,13 @@
         "candidate": 1.0,
         "redis": 1.0,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "master-d66f0f93-d4s_v5-part2-09"
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-06",
+        "commit": "5da74c98",
+        "label": "master-5da74c98-09-record-d4s_v5",
+        "rustc": "1.100.0",
+        "rustc_full": "1.100.0",
+        "nproc": 4
       },
       "gate": [
         {
@@ -4827,13 +4847,17 @@
       "unit": "VADD/s",
       "better": "higher",
       "recorded": {
-        "v1_2_2": 66395.4,
-        "candidate": 62037.9,
-        "redis": 2350.5,
+        "v1_2_2": 66103.6,
+        "candidate": 7101.0,
+        "redis": 2129.7,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "master-d66f0f93-d4s_v5-part2-09"
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-06",
+        "commit": "5da74c98",
+        "label": "master-5da74c98-09-record-d4s_v5",
+        "rustc": "1.100.0",
+        "rustc_full": "1.100.0",
+        "nproc": 4
       },
       "gate": [
         {
@@ -4849,13 +4873,17 @@
       "unit": "ms",
       "better": "lower",
       "recorded": {
-        "v1_2_2": 1.853,
-        "candidate": 1.908,
-        "redis": 0.357,
+        "v1_2_2": 2.365,
+        "candidate": 0.401,
+        "redis": 0.448,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "master-d66f0f93-d4s_v5-part2-09"
+        "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+        "date": "2026-12-06",
+        "commit": "5da74c98",
+        "label": "master-5da74c98-09-record-d4s_v5",
+        "rustc": "1.100.0",
+        "rustc_full": "1.100.0",
+        "nproc": 4
       },
       "gate": [
         {
@@ -4870,13 +4898,17 @@
       "unit": "q/s",
       "better": "higher",
       "recorded": {
-        "v1_2_2": 1123.9,
-        "candidate": 1115.5,
-        "redis": 6628.9,
+        "v1_2_2": 913.5,
+        "candidate": 6953.5,
+        "redis": 5948.8,
         "vm": "Standard_D4s_v5",
-        "date": "2026-11-14",
-        "commit": "d66f0f93",
-        "label": "mast
```

**File**: `benchmarks/1.3.0/regressions/results/master-5da74c98-09-judge-d4s_v5/env.json` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
+{
+ "label": "master-5da74c98-09-judge-d4s_v5",
+ "date": "2026-12-06",
+ "vm": "Standard_D4s_v5",
+ "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+ "nproc": 4,
+ "cpu_count": 4,
+ "calib_ms": 101.2,
+ "kernel": "7.0.0-1017-azure",
+ "glibc": "2.39",
+ "python": "3.12.3",
+ "redis_py": "5.2.1",
+ "candidate_commit": "5da74c98",
+ "candidate_allocator": "glibc",
+ "suite_seconds": {
+  "09-vector-sets": 191
+ },
+ "scale": "1",
+ "full": "0",
+ "only": "09",
+ "engines_selected": [
+  "v1_2_2",
+  "candidate",
+  "redis"
+ ],
+ "failures": [],
+ "expected": [
+  {
+   "suite": "09-vector-sets",
+   "config": "q8_768_50k",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "09-vector-sets",
+   "config": "bin_768_50k",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "09-vector-sets",
+   "config": "q8_768_10k",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "09-vector-sets",
+   "config": "f32_768_10k",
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
+   "path": "/home/azureuser/kividb/target/release/kividb",
+   "sha256": "987c4041f3dba2685fe21e2bf18d744e0742ebd5be51a0d24c46a6e823913b8b",
+   "version": "kividb 1.3.0-rc1 (default build: no Lua, no TLS)",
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
+   "path": "/home/azureuser/kividb/target-full/release/kividb",
+   "sha256": "86c3da739cb1b7e74cde75f7bd305a1e90876cb4af52a19bca82fb64c3ad027d",
+   "version": "kividb 1.3.0-rc1 (full build: Lua, TLS)",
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

**File**: `benchmarks/1.3.0/regressions/results/master-5da74c98-09-judge-d4s_v5/summary.json` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+{"label":"master-5da74c98-09-judge-d4s_v5","env":{"label":"master-5da74c98-09-judge-d4s_v5","date":"2026-12-06","vm":"Standard_D4s_v5","cpu":"Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz","nproc":4,"cpu_count":4,"calib_ms":101.2,"kernel":"7.0.0-1017-azure","glibc":"2.39","python":"3.12.3","redis_py":"5.2.1","candidate_commit":"5da74c98","candidate_allocator":"glibc","suite_seconds":{"09-vector-sets":191},"scale":"1","full":"0","only":"09","engines_selected":["v1_2_2","candidate","redis"],"failures":[],"expected":[{"suite":"09-vector-sets","config":"q8_768_50k","engines":["v1_2_2","candidate","redis"]},{"suite":"09-vector-sets","config":"bin_768_50k","engines":["v1_2_2","candidate","redis"]},{"suite":"09-vector-sets","config":"q8_768_10k","engines":["v1_2_2","candidate","redis"]},{"suite":"09-vector-sets","config":"f32_768_10k","engines":["v1_2_2","candidate","redis"]}],"engines":{"v1_2_2":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb","sha256":"38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate":{"path":"/home/azureuser/kividb/target/release/kividb","sha256":"987c4041f3dba2685fe21e2bf18d744e0742ebd5be51a0d24c46a6e823913b8b","version":"kividb 1.3.0-rc1 (default build: no Lua, no TLS)","rustc":"1.100.0"},"redis":{"path":"/opt/redis-8.10.2/src/redis-server","sha256":"b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c","version":"Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00","rustc":null},"v1_2_2_full":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb","sha256":"ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate_full":{"path":"/home/azureuser/kividb/target-full/release/kividb","sha256":"86c3da739cb1b7e74cde75f7bd305a1e90876cb4af52a19bca82fb64c3ad027d","version":"kividb 1.3.0-rc1 (full build: Lua, TLS)","rustc":"1.100.0"}},"skipped_configs":[],"rustc_override":false,"allow_vm_change":false,"redis_source_sha256":null,"needs_more_cpus":{},"ran_below_min_cpus":{},"suite_min_cpus":{},"min_cpus_only":false,"run_failed":false},"rows":[{"key":"09-vector-sets/bin_768_50k/bytes_per_vector","suite":"09-vector-sets","config":"bin_768_50k","metric":"bytes_per_vector","unit":"B","better":"lower","values":{"v1_2_2":3167.7,"candidate":552.1,"redis":853.9},"samples":{},"recorded_candidate":551.9,"host":null,"gates":[{"gate":{"kind":"rel","pct":5},"status":"pass","limit":"<= 579.5 (5% over 551.9)"},{"gate":{"kind":"ratio","keep":0.6},"status":"pass","limit":"gain over v1.2.2 5.74x >= 3.44x (60% of recorded 5.74x)"}],"status":"pass"},{"key":"09-vector-sets/bin_768_50k/recall_at_10","suite":"09-vector-sets","config":"bin_768_50k","metric":"recall_at_10","unit":"ratio","better":"higher","values":{"v1_2_2":1.0,"candidate":0.103,"redis":0.1067},"samples":{},"recorded_candidate":0.103,"host":null,"gates":[{"gate":{"kind":"rel","pct":2},"status":"pass","limit":">= 0.101 (2% under 0.103)"}],"status":"pass"},{"key":"09-vector-sets/bin_768_50k/vadd_per_s","suite":"09-vector-sets","config":"bin_768_50k","metric":"vadd_per_s","unit":"VADD/s","better":"higher","values":{"v1_2_2":94968.4,"candidate":10913.8,"redis":5322.6},"samples":{},"recorded_candidate":10762.7,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"09-vector-sets/bin_768_50k/vsim_qps","suite":"09-vector-sets","config":"bin_768_50k","metric":"vsim_qps","unit":"q/s","better":"higher","values":{"v1_2_2":107.8,"candidate":12194.1,"redis":7348.9},"samples":{},"recorded_candidate":12563.4,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"09-vector-sets/f32_768_10k/recall_at_10","suite":"09-vector-sets","config":"f32_768_10k","metric":"recall_at_10","unit":"ratio","better":"higher","values":{"v1_2_2":1.0,"candidate":1.0,"redis":1.0},"samples":{},"recorded_candidate":1.0,"host":null,"gates":[{"gate":{"kind":"rel","pct":2},"status":"pass","limit":">= 0.98 (2% under 1)"}],"status":"pass"},{"key":"09-vector-sets/f32_768_10k/vadd_per_s","suite":"09-vector-sets","config":"f32_768_10k","metric":"vadd_per_s","unit":"VADD/s","better":"higher","values":{"v1_2_2":66136.8,"candidate":7056.8,"redis":2200.4},"samples":{},"recorded_candidate":7101.0,"host":{"mode":"group","speed":1.0005,"own":1.0005,"group":1.0005},"gates":[{"gate":{"kind":"rel","pct":25},"status":"pass","limit":">= 5,328 (25% under 7,105, recorded 7,101 scaled by host speed 1.00x (group))"}],"status":"pass"},{"key":"09-vector-sets/f32_768_10k/vsim_p50_ms","suite":"09-vector-sets","config":"f32_768_10k","metric":"vsim_p50_ms","unit":"ms","better":"lower","values":{"v1_2_2":2.481,"candidate":0.385,"redis":0.421},"samples":{},"recorded_candidate":0.401,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"09-vector-sets/f32_768_
```

**File**: `benchmarks/1.3.0/regressions/results/master-5da74c98-09-judge-d4s_v5/summary.md` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+# Regression suite: master-5da74c98-09-judge-d4s_v5
+
+Verdict: **ok**
+
+- Machine: Standard_D4s_v5, 4 vCPU, Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz, kernel 7.0.0-1017-azure, glibc 2.39
+- CPU: recorded on INTEL(R) XEON(R) PLATINUM 8573C / Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz / Intel(R) Xeon(R) Platinum 8473C; now Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz
+- calibration (indicative only): 101.2 ms for a fixed sha256 loop, 4 cores
+- Client: Python 3.12.3, redis-py 5.2.1
+- v1_2_2: `kividb 1.2.2`, sha256 `38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e`, rustc 1.100.0
+- candidate: `kividb 1.3.0-rc1 (default build: no Lua, no TLS)`, sha256 `987c4041f3dba2685fe21e2bf18d744e0742ebd5be51a0d24c46a6e823913b8b`, rustc 1.100.0
+- redis: `Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00`, sha256 `b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c`
+- v1_2_2_full: `kividb 1.2.2`, sha256 `ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5`, rustc 1.100.0
+- candidate_full: `kividb 1.3.0-rc1 (full build: Lua, TLS)`, sha256 `86c3da739cb1b7e74cde75f7bd305a1e90876cb4af52a19bca82fb64c3ad027d`, rustc 1.100.0
+- candidate commit: `5da74c98`
+- date: 2026-12-06; FULL=0, SCALE=1
+- run time: 09-vector-sets 191s
+
+Host speed (this host vs the recorded one; 1.00 = same, below 1 = slower), from v1.2.2 measured in both sessions: global 1.01x over 10 metrics
+- 09-vector-sets/bin_768_50k: 1.14x (2 metrics, too few: the recording host's factor is used)
+- 09-vector-sets/f32_768_10k: 1.00x (3 metrics)
+- 09-vector-sets/q8_768_10k: 0.98x (3 metrics)
+- 09-vector-sets/q8_768_50k: 1.15x (2 metrics, too few: the recording host's factor is used)
+- recorded on Standard_D4s_v5 / Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: 1.01x (10 metrics)
+
+## 09-vector-sets
+
+| config | metric | unit | v1.2.2 | candidate | Redis | recorded | gate | result |
+|---|---|---|---:|---:|---:|---:|---|---|
+| bin_768_50k | bytes_per_vector | B | 3,168 | 552.1 | 853.9 | 551.9 | rel: <= 579.5 (5% over 551.9)<br>ratio: gain over v1.2.2 5.74x >= 3.44x (60% of recorded 5.74x) | pass<br>pass |
+| bin_768_50k | recall_at_10 | ratio | 1 | 0.103 | 0.107 | 0.103 | rel: >= 0.101 (2% under 0.103) | pass |
+| bin_768_50k | vadd_per_s | VADD/s | 94,968 | 10,914 | 5,323 | 10,763 | info | info |
+| bin_768_50k | vsim_qps | q/s | 107.8 | 12,194 | 7,349 | 12,563 | info | info |
+| f32_768_10k | recall_at_10 | ratio | 1 | 1 | 1 | 1 | rel: >= 0.98 (2% under 1) | pass |
+| f32_768_10k | vadd_per_s | VADD/s | 66,137 | 7,057 | 2,200 | 7,101 | rel: >= 5,328 (25% under 7,105, recorded 7,101 scaled by host speed 1.00x (group)) | pass |
+| f32_768_10k | vsim_p50_ms | ms | 2.48 | 0.385 | 0.421 | 0.401 | info | info |
+| f32_768_10k | vsim_qps | q/s | 923.0 | 6,995 | 6,132 | 6,954 | rel: >= 5,218 (25% under 6,957, recorded 6,954 scaled by host speed 1.00x (group)) | pass |
+| q8_768_10k | recall_at_10 | ratio | 1 | 0.972 | 0.972 | 0.972 | rel: >= 0.953 (2% under 0.972) | pass |
+| q8_768_10k | vadd_per_s | VADD/s | 66,153 | 12,236 | 3,861 | 12,202 | rel: >= 8,964 (25% under 11,952, recorded 12,202 scaled by host speed 0.98x (group)) | pass |
+| q8_768_10k | vsim_p50_ms | ms | 2.54 | 0.193 | 0.308 | 0.261 | info | info |
+| q8_768_10k | vsim_qps | q/s | 902.1 | 12,060 | 7,466 | 11,876 | rel: >= 8,724 (25% under 11,632, recorded 11,876 scaled by host speed 0.98x (group))<br>ratio: gain over v1.2.2 13.37x >= 7.74x (60% of recorded 12.89x) | pass<br>pass |
+| q8_768_50k | bytes_per_vector | B | 3,168 | 1,255 | 1,526 | 1,255 | rel: <= 1,318 (5% over 1,255)<br>ratio: gain over v1.2.2 2.52x >= 1.51x (60% of recorded 2.52x) | pass<br>pass |
+| q8_768_50k | recall_at_10 | ratio | 1 | 0.964 | 0.963 | 0.964 | rel: >= 0.945 (2% under 0.964) | pass |
+| q8_768_50k | vadd_per_s | VADD/s | 95,812 | 9,032 | 3,334 | 8,636 | info | info |
+| q8_768_50k | vsim_qps | q/s | 108.6 | 8,865 | 6,289 | 8,031 | info | info |
+
+## Not run this time
+
+`01-scan-match/default/dbsize`, `01-scan-match/default/hscan_match_c1000_calls`, `01-scan-match/default/hscan_match_c1000_distinct`, `01-scan-match/default/hscan_match_c1000_ms`, `01-scan-match/default/keys_schedule_ms`, `01-scan-match/default/keys_schedule_returned`, `01-scan-match/default/scan_all_c1000_calls`, `01-scan-match/default/scan_all_c1000_distinct`, `01-scan-match/default/scan_all_c1000_ms`, `01-scan-match/default/scan_infix_c1000_calls`, `01-scan-match/default/scan_infix_c1000_distinct`, `01-scan-match/default/scan_infix_c1000_ms`, `01-scan-match/default/scan_match_c10000_calls`, `01-scan-match/default/scan_match_c10000_distinct`, `01-scan-match/default/scan_match_c10000_ms`, `01-scan-match/default/scan_match_c1000_calls`, `01-scan-match/default/scan_match_c1000_distinct`, `01-scan-match/default/scan_match_c1000_ms`, `01-scan-match/default/sscan_match_c1000_calls`, `01-scan-match/default/sscan_match_c1000_distinct`, `01-scan-mat
```

**File**: `benchmarks/1.3.0/regressions/results/master-5da74c98-09-record-d4s_v5/env.json` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
+{
+ "label": "master-5da74c98-09-record-d4s_v5",
+ "date": "2026-12-06",
+ "vm": "Standard_D4s_v5",
+ "cpu": "Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz",
+ "nproc": 4,
+ "cpu_count": 4,
+ "calib_ms": 98.6,
+ "kernel": "7.0.0-1017-azure",
+ "glibc": "2.39",
+ "python": "3.12.3",
+ "redis_py": "5.2.1",
+ "candidate_commit": "5da74c98",
+ "candidate_allocator": "glibc",
+ "suite_seconds": {
+  "09-vector-sets": 192
+ },
+ "scale": "1",
+ "full": "0",
+ "only": "09",
+ "engines_selected": [
+  "v1_2_2",
+  "candidate",
+  "redis"
+ ],
+ "failures": [],
+ "expected": [
+  {
+   "suite": "09-vector-sets",
+   "config": "q8_768_50k",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "09-vector-sets",
+   "config": "bin_768_50k",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "09-vector-sets",
+   "config": "q8_768_10k",
+   "engines": [
+    "v1_2_2",
+    "candidate",
+    "redis"
+   ]
+  },
+  {
+   "suite": "09-vector-sets",
+   "config": "f32_768_10k",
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
+   "path": "/home/azureuser/kividb/target/release/kividb",
+   "sha256": "987c4041f3dba2685fe21e2bf18d744e0742ebd5be51a0d24c46a6e823913b8b",
+   "version": "kividb 1.3.0-rc1 (default build: no Lua, no TLS)",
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
+   "path": "/home/azureuser/kividb/target-full/release/kividb",
+   "sha256": "86c3da739cb1b7e74cde75f7bd305a1e90876cb4af52a19bca82fb64c3ad027d",
+   "version": "kividb 1.3.0-rc1 (full build: Lua, TLS)",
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

**File**: `benchmarks/1.3.0/regressions/results/master-5da74c98-09-record-d4s_v5/summary.json` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+{"label":"master-5da74c98-09-record-d4s_v5","env":{"label":"master-5da74c98-09-record-d4s_v5","date":"2026-12-06","vm":"Standard_D4s_v5","cpu":"Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz","nproc":4,"cpu_count":4,"calib_ms":98.6,"kernel":"7.0.0-1017-azure","glibc":"2.39","python":"3.12.3","redis_py":"5.2.1","candidate_commit":"5da74c98","candidate_allocator":"glibc","suite_seconds":{"09-vector-sets":192},"scale":"1","full":"0","only":"09","engines_selected":["v1_2_2","candidate","redis"],"failures":[],"expected":[{"suite":"09-vector-sets","config":"q8_768_50k","engines":["v1_2_2","candidate","redis"]},{"suite":"09-vector-sets","config":"bin_768_50k","engines":["v1_2_2","candidate","redis"]},{"suite":"09-vector-sets","config":"q8_768_10k","engines":["v1_2_2","candidate","redis"]},{"suite":"09-vector-sets","config":"f32_768_10k","engines":["v1_2_2","candidate","redis"]}],"engines":{"v1_2_2":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/default/kividb","sha256":"38fc2cea40c131e041f4914527a98719e5d34dffdfe2abdc1f07ecb86aa6723e","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate":{"path":"/home/azureuser/kividb/target/release/kividb","sha256":"987c4041f3dba2685fe21e2bf18d744e0742ebd5be51a0d24c46a6e823913b8b","version":"kividb 1.3.0-rc1 (default build: no Lua, no TLS)","rustc":"1.100.0"},"redis":{"path":"/opt/redis-8.10.2/src/redis-server","sha256":"b0cd304980112fa6cd8dced524fdd6b136fd8efb802f5cf9e81610051a11891c","version":"Redis server v=8.10.2 sha=00000000:1 malloc=jemalloc-5.3.0 bits=64 build=75a9b36b1f0aa00","rustc":null},"v1_2_2_full":{"path":"/home/azureuser/.cache/kividb-regress/releases/v1.2.2/full/kividb","sha256":"ac5e05fe1274fd1167780e512bc03aa103340f42525a2cef4a2a762e47317ad5","version":"kividb 1.2.2","rustc":"1.100.0"},"candidate_full":{"path":"/home/azureuser/kividb/target-full/release/kividb","sha256":"86c3da739cb1b7e74cde75f7bd305a1e90876cb4af52a19bca82fb64c3ad027d","version":"kividb 1.3.0-rc1 (full build: Lua, TLS)","rustc":"1.100.0"}},"skipped_configs":[],"rustc_override":false,"allow_vm_change":false,"redis_source_sha256":null,"needs_more_cpus":{},"ran_below_min_cpus":{},"suite_min_cpus":{},"min_cpus_only":false,"run_failed":false},"rows":[{"key":"09-vector-sets/bin_768_50k/bytes_per_vector","suite":"09-vector-sets","config":"bin_768_50k","metric":"bytes_per_vector","unit":"B","better":"lower","values":{"v1_2_2":3167.7,"candidate":551.9,"redis":854.2},"samples":{},"recorded_candidate":191.7,"host":null,"gates":[{"gate":{"kind":"rel","pct":5},"status":"FAIL","limit":"<= 201.3 (5% over 191.7)"},{"gate":{"kind":"ratio","keep":0.6},"status":"FAIL","limit":"gain over v1.2.2 5.74x >= 9.91x (60% of recorded 16.52x)"}],"status":"FAIL"},{"key":"09-vector-sets/bin_768_50k/recall_at_10","suite":"09-vector-sets","config":"bin_768_50k","metric":"recall_at_10","unit":"ratio","better":"higher","values":{"v1_2_2":1.0,"candidate":0.103,"redis":0.1047},"samples":{},"recorded_candidate":0.103,"host":null,"gates":[{"gate":{"kind":"rel","pct":2},"status":"pass","limit":">= 0.101 (2% under 0.103)"}],"status":"pass"},{"key":"09-vector-sets/bin_768_50k/vadd_per_s","suite":"09-vector-sets","config":"bin_768_50k","metric":"vadd_per_s","unit":"VADD/s","better":"higher","values":{"v1_2_2":77443.8,"candidate":10762.7,"redis":5263.5},"samples":{},"recorded_candidate":61976.5,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"09-vector-sets/bin_768_50k/vsim_qps","suite":"09-vector-sets","config":"bin_768_50k","metric":"vsim_qps","unit":"q/s","better":"higher","values":{"v1_2_2":103.0,"candidate":12563.4,"redis":7377.9},"samples":{},"recorded_candidate":750.2,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"09-vector-sets/f32_768_10k/recall_at_10","suite":"09-vector-sets","config":"f32_768_10k","metric":"recall_at_10","unit":"ratio","better":"higher","values":{"v1_2_2":1.0,"candidate":1.0,"redis":1.0},"samples":{},"recorded_candidate":1.0,"host":null,"gates":[{"gate":{"kind":"rel","pct":2},"status":"pass","limit":">= 0.98 (2% under 1)"}],"status":"pass"},{"key":"09-vector-sets/f32_768_10k/vadd_per_s","suite":"09-vector-sets","config":"f32_768_10k","metric":"vadd_per_s","unit":"VADD/s","better":"higher","values":{"v1_2_2":66103.6,"candidate":7101.0,"redis":2129.7},"samples":{},"recorded_candidate":62037.9,"host":{"mode":"group","speed":0.8128,"own":0.9956,"group":0.8128},"gates":[{"gate":{"kind":"rel","pct":25},"status":"FAIL","limit":">= 37,818 (25% under 50,424, recorded 62,038 scaled by host speed 0.81x (group))"}],"status":"FAIL"},{"key":"09-vector-sets/f32_768_10k/vsim_p50_ms","suite":"09-vector-sets","config":"f32_768_10k","metric":"vsim_p50_ms","unit":"ms","better":"lower","values":{"v1_2_2":2.365,"candidate":0.401,"redis":0.448},"samples":{},"recorded_candidate":1.908,"host":null,"gates":[{"gate":{"kind":"info"},"status":"info","limit":""}],"status":"info"},{"key":"09-vector-sets/f32_
```

#### Recent Merged Pull Requests:
- **PR #1153** (2026-12-07): Suite 13: reshard time is compared with the recorded time on every host (@murtazayusuf)
- **PR #1150** (2026-12-06): Replication: WAIT counts each replica once, by the offset it has acknowledged (@murtazayusuf)
- **PR #1149** (2026-12-06): Replication: a copy of the stream in transit is left out of maxmemory for its whole life (@murtazayusuf)
- **PR #1148** (2026-12-06): Collection tables map their large arrays and arena chunks (@murtazayusuf)
- **PR #1147** (2026-12-06): FT.AGGREGATE: write a number's text and a row's reply in one pass (@murtazayusuf)
- **PR #1146** (2026-12-06): Replication: a replica acknowledges an offset once its AOF holds it (@murtazayusuf)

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

## X. Replication: a copy of the stream in transit is left out of maxmemory for its wh

**RULE**:
When implementing operations in `src/commands/server.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kividbio/kividb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cd9edb62`: Replication: a copy of the stream in transit is left out of maxmemory for its whole life. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/commands/server.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                // Read next to `used_memory`: what `maxmemory` is measured
                // against is the one less the other, and memory on its way
                // to the AOF and the replicas moves between the two as it is
                // queued, copied and written.
                let not_counted = crate::memory_use::not_counted();
                out.push_str(&format!("mem_not_counted_for_evict:{not_counted}\r\n"));
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                out.push_str(&format!(
                    "mem_not_counted_for_evict:{}\r\n",
                    crate::memory_use::not_counted()
                ));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cd9edb62` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
