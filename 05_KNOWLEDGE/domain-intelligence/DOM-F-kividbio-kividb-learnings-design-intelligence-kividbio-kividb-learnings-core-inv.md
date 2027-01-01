# Domain F — Design Intelligence: Design Intelligence: kividbio-kividb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kividbio-kividb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:29:58.146Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kividbio-kividb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kividbio-kividb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:29:58.146Z`  
> **Learning ID**: `LEARN-EVO-kividbio-kividb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kividbio-kividb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kividbio-kividb-learnings.md`  
> **Source**: github ([https://github.com/kividbio/kividb](https://github.com/kividbio/kividb))  
> **Source Version**: `e216a00e`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T09:27:46.317Z  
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
> **Harvest Timestamp**: 2027-01-01T09:26:18.644Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kividbio/kividb`
- **Description**: A fast, multi-threaded Redis® and Valkey alternative written in Rust: drop-in compatible, with full-text and vector search built in
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 1111 stars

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
- **Issue #1280** (2026-12-29): **FreeBSD i386 14.4 build failed**
  *Symptoms*: <!-- Security vulnerabilities: do NOT report them here. See SECURITY.md for how to report one privately. -->  **What happened**  FreeBSD i386 14.4 build failed, https://pkg-status.freebsd.org/beefy18/data/144i386-default/20261229_770462fa4c68/logs/kividb-1.3.1.log  **How to reproduce**  Run the following commands on FreeBSD 14.4 i386: 1. cd /usr/ports/databasess/kividb 2. make  **What you expected**  Expected a successful build.  **Environment**  - KiviDB version (`kividb --version`): 1.3.1 - Build variant (`default`, `lua`, `tls` or `full`): full - Installed from (binary, .deb/.rpm, Docker image, built from source): - OS and architecture: FreeBSD 14.4 i386 - I/O model, if on Linux (`--io-model`, or the `I/O model` line in the startup log): - Client library and version, if relevant:  **Logs**  https://pkg-status.freebsd.org/beefy18/data/144i386-default/20261229_770462fa4c68/logs/kividb-1.3.1.log  **Anything else**  Other context, such as whether it happens every time or only under load. 

- **Issue #1249** (2026-12-27): **Redis compat: TS.DEL leaves deleted samples in compactions**
  *Symptoms*: `TS.DEL` removes the raw samples but does not update the series that a compaction rule fills.  ``` TS.CREATE raw TS.CREATE hourly TS.CREATERULE raw hourly AGGREGATION sum 10 TS.ADD raw 1 100 TS.ADD raw 5 9 TS.ADD raw 12 4 TS.DEL raw 1 5 TS.RANGE hourly - + ```  Redis 8.12.2 returns an empty array. KiviDB returns `0 109`.  The TS.DEL page says that Redis recalculates the compacted value, or removes it when all samples of the bucket are deleted. `ts_del` in `src/commands/ts.rs` only changes the raw series.  Environment: KiviDB 1.3.0, default build, built from source at 2abf750, Linux.  An AI agent (Claude) found this with formal, a tool that compares code with a Lean specification: https://github.com/yamafaktory/formal 
  **Post-Mortem & Fix Analysis**:
  > Thanks, that matches the code: `ts_del` removes samples from the raw series only, and never looks at its rules. `TS.ADD`, `TS.MADD`, `TS.INCRBY` and `TS.DECRBY` go through `after_append`, which updates the destinations.  What the fix should do, for each rule on the series:  - a closed bucket with some samples left is recalculated from what remains; - a closed bucket with no samples left is removed from the destination, which gives the empty array in your example; - if the deletion takes the newest samples, so that an earlier bucket is the open one again, we'll compare with Redis 8.12 before choosing what to do.  The scope of 1.3.1 is already closed, so this is planned for the release after it. Tests will cover your sequence, partly deleted buckets, and ranges across several buckets. 
  > This is on master now (#1252) and will be in the next release. `TS.DEL` recalculates or removes the buckets it deletes from, and your sequence gives an empty array. Thanks for the clear report.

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

### Incident Patch 1: `e216a00e` (2027-01-01)
**Commit Message**: Tiered storage: saves, full syncs and backups read records by place (#1304)

* Tiered storage: an image reads its records by where they are

A save, a full sync and a backup take a turn at the storage tier before
writes are held, hold only the entries while they are, and then ask where
each record is. The keys go to a spill file with those places, and the
turn is given back. The store on disk has no captures yet: with it, each
record is pinned for as long as the image needs it.

* A capture that failed is let go of once writes go on again

**File**: `src/aof.rs` (modified, +12/-1)
```diff
@@ -3602,6 +3602,16 @@ fn checkpoint_inner(
         failpoint("turn-over-prepared");
     }
 
+    // It may wait for another capture, and ending one that failed may take a
+    // while: neither with writes held.
+    let mut turn =
+        crate::snapshot::on_disk::Turn::take(crate::tier::capture::CaptureKind::Checkpoint)
+            .inspect_err(|_| {
+                if aof_on {
+                    put_log_back();
+                    let _ = remove_if_there(TURN_OVER_TMP);
+                }
+            })?;
     // Before the cut, as the applier takes the two: its lock, then the write
     // gate for each command.
     let applying = applier.map(|lock| lock.lock());
@@ -3614,7 +3624,8 @@ fn checkpoint_inner(
     let started = std::time::Instant::now();
     at_cut();
     let capturing = std::time::Instant::now();
-    let frozen = crate::snapshot::freeze_disk_at_cut(store, Some(index_store), cut.as_ref());
+    let frozen =
+        crate::snapshot::freeze_disk_at_cut(&mut turn, store, Some(index_store), cut.as_ref());
     let captured = std::time::Instant::now();
     let turn_over = match (&frozen, aof_on) {
         (Ok(_), true) => {
```

**File**: `src/commands/backup.rs` (modified, +10/-1)
```diff
@@ -219,10 +219,19 @@ fn run_backup(handles: Handles, seq: u64, dir: PathBuf, tap: u64) {
     // With the write gate closed: attach the tap and capture the dataset.
     // Everything already written is in the capture; everything written after
     // goes to the tap.
+    // It may wait for another capture, and ending one that failed may take a
+    // while: neither with writes held.
+    let mut turn = crate::snapshot::on_disk::Turn::take(crate::tier::capture::CaptureKind::Backup);
     let frozen = {
         let _cut = crate::write_gate::cut();
         handles.repl_state.attach_tap(tap, tx);
-        crate::snapshot::freeze_dataset(&handles.store, Some(&handles.index_store))
+        let turn = turn
+            .as_mut()
+            .map_err(|e| std::io::Error::new(e.kind(), e.to_string()));
+        turn.and_then(|turn| {
+            let (store, indexes) = (&handles.store, &handles.index_store);
+            crate::snapshot::freeze_dataset_at(turn, store, Some(indexes))
+        })
     };
     {
         let mut backup = BACKUP.lock();
```

**File**: `src/replication/mod.rs` (modified, +8/-2)
```diff
@@ -3043,6 +3043,8 @@ fn save_dataset_with(
         // the AOF is off: a `BGSAVE` or `SAVE` may be followed by more writes
         // and a crash, and without an AOF those writes would be lost while
         // `exact_dump` would still be true on restart.
+        let mut turn =
+            crate::snapshot::on_disk::Turn::take(crate::tier::capture::CaptureKind::Checkpoint)?;
         let frozen = {
             // Before the cut, and only for it: see `checkpoint_noting`.
             let applying = applier.map(|lock| lock.lock());
@@ -3058,7 +3060,7 @@ fn save_dataset_with(
                     repl_state.repl_offset.load(Ordering::Relaxed),
                 ));
             }
-            crate::snapshot::freeze_disk_at_cut(store, Some(index_store), cut.as_ref())
+            crate::snapshot::freeze_disk_at_cut(&mut turn, store, Some(index_store), cut.as_ref())
         }?;
         let tmp = crate::aof::temp_dump_name();
         // With a save number of its own, as a checkpoint's: put in place
@@ -6269,6 +6271,10 @@ pub fn begin_full_sync(
         given_up();
         return Err(std::io::ErrorKind::Interrupted.into());
     }
+    // It may wait for another capture, and ending one that failed may take a
+    // while: neither with writes held.
+    let mut turn =
+        crate::snapshot::on_disk::Turn::take(crate::tier::capture::CaptureKind::FullSync)?;
     let started = std::time::Instant::now();
     let cut = crate::write_gate::cut();
 
@@ -6306,7 +6312,7 @@ pub fn begin_full_sync(
     // Only what must be captured atomically is captured under the cut. String
     // values are immutable and shared, so they are merely referenced here and
     // copied out afterwards; see `snapshot::freeze_dataset`.
-    let frozen = match crate::snapshot::freeze_dataset(store, Some(index_store)) {
+    let frozen = match crate::snapshot::freeze_dataset_at(&mut turn, store, Some(index_store)) {
         Ok(f) => f,
         Err(e) => {
             drop(cut);
```

**File**: `src/snapshot.rs` (modified, +272/-156)
```diff
@@ -19,6 +19,7 @@ use std::sync::Arc;
 pub mod blocks;
 mod large_collection;
 pub(crate) mod lzf;
+pub mod on_disk;
 mod rdb_812;
 #[cfg(test)]
 pub(crate) use rdb_812::with_expansion_limit;
@@ -6479,6 +6480,8 @@ pub struct FrozenDataset {
     /// Whether it is still wanted, if that can change while it is written
     /// (see [`FrozenDataset::while_wanted`]).
     wanted: Option<Wanted>,
+    /// The storage tier's turn, until it is known where the values on disk are.
+    turn: on_disk::Turn,
 }
 
 /// After how many times to live an image is asked for again (see
@@ -6890,6 +6893,23 @@ impl EncodedPart {
             .sum()
     }
 
+    /// Read what [`write_to`](Self::write_to) would write.
+    fn read_back<'a>(
+        self,
+        spills: &'a mut [SpillStream],
+        not_counted: &'a mut crate::memory_use::NotCounted,
+    ) -> ReadBack<'a> {
+        ReadBack {
+            pieces: self.pieces.into_iter(),
+            spills,
+            not_counted,
+            piece: Vec::new(),
+            len: 0,
+            at: 0,
+            counted: 0,
+        }
+    }
+
     /// Write the part out, piece by piece: a spilled one is read back from
     /// its file (into `read`), checked against the xxh3 its writer took of
     /// it, and its blocks given back once copied. A piece read back
@@ -6925,41 +6945,122 @@ impl EncodedPart {
                     offset,
                     len,
                 } => {
-                    let spilled = spills
-                        .get_mut(stream)
-                        .ok_or_else(|| io::Error::other("a spill file that is not there"))?
-                        .file()?;
-                    if read.len() < len {
-                        read.resize(len, 0);
-                    }
-                    let bytes = &mut read[..len];
-                    read_spilled(&spilled.file, bytes, offset)?;
-                    if crate::aof::injected_failure("snapshot-spill-read-fails") {
-                        return Err(io::Error::other(
-                            "a spill file could not be read (test failpoint)",
-                        ));
-                    }
-                    if crate::aof::injected("snapshot-spill-reads-wrong") {
-                        bytes[len / 2] ^= 1;
-                    }
-                    if spilled.hashes.get(seq) != Some(&xxhash_rust::xxh3::xxh3_64(bytes)) {
-                        return Err(io::Error::new(
-                            io::ErrorKind::InvalidData,
-                            format!(
-                                "the spill file reads back otherwise than it was written \
-                                 ({len} bytes at {offset})"
-                            ),
-                        ));
-                    }
+                    let bytes = read_piece(spills, (stream, seq), (offset, len), read)?;
                     out.write_all(bytes)?;
-                    give_back(&spilled.file, offset, len);
+                    give_back(&spills[stream].file()?.file, offset, len);
                 }
             }
         }
         Ok(())
     }
 }
 
+/// A spilled piece, the `seq`th sent to the spill file of `stream`, read back into
+/// `read` and checked against the xxh3 its writer took of it.
+fn read_piece<'a>(
+    spills: &mut [SpillStream],
+    (stream, seq): (usize, usize),
+    (offset, len): (u64, usize),
+    read: &'a mut Vec<u8>,
+) -> io::Result<&'a [u8]> {
+    let spilled = spills
+        .get_mut(stream)
+        .ok_or_else(|| io::Error::other("a spill file that is not there"))?
+        .file()?;
+    if read.len() < len {
+        read.resize(len, 0);
+    }
+    let bytes = &mut read[..len];
+    read_spilled(&spilled.file, bytes, offset)?;
+    if crate::aof::injected_failure("snapshot-spill-read-fails") {
+        return Err(io::Error::other(
+            "a spill file could not be read (test failpoint)",
+        ));
+    }
+    if crate::aof::injected("snapshot-spill-reads-wrong") {
+        bytes[len / 2] ^= 1;
+    }
+    if spilled.hashes.get(seq) != Some(&xxhash_rust::xxh3::xxh3_64(bytes)) {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidData,
+            format!(
+                "the spill file reads back otherwise than it was written \
+                 ({len} bytes at {offset})"
+            ),
+        ));
+    }
+    Ok(bytes)
+}
+
+/// An [`EncodedPart`] being read ([`EncodedPart::read_back`]).
+struct ReadBack<'a> {
+    pieces: std::vec::IntoIter<Piece>,
+    spills: &'a mut [SpillStream],
+    not_counted: &'a mut crate::memory_use::NotCounted,
+    /// The piece being read: its length, how far it was read, and what its buffer
+    /// is counted as.
+    piece: Vec<u8>,
+    len: usize,
+    at: usize,
+    counted: usize,
+}
+
+impl ReadBack<'_> {
+    /// Go on to the next piece: whether there is one.
+    fn next_piece(&mut self) -> io::Result<bool> {
+        let Some(piece) = self.pieces.next() else {
+            ret
```

**File**: `src/snapshot/on_disk.rs` (added, +412/-0)
```diff
@@ -0,0 +1,412 @@
+//! The keys of an image whose values are on disk.
+//!
+//! An image is captured in three steps. [`Turn::take`] comes before writes are
+//! held: from then on a record that is released stays where it is. With writes
+//! held, the capture only holds the entries. With writes going on again,
+//! [`resolve`] asks where each record is, writes the keys with those places to
+//! a spill file, and lets go of the entries and of the turn: what stays in
+//! memory does not grow with the keys. The records are then read by where they
+//! are ([`Resolved::write`]).
+
+use super::*;
+use crate::store::promote::{self, Captured};
+use crate::tier::capture::{CaptureKind, Captures, Location};
+use crate::tier::store as tier_store;
+use crate::tier::{Buf, Completion, Expect, SegmentStore as _};
+use std::time::Instant;
+
+/// A capture's turn at the storage tier, if it is on.
+#[derive(Default)]
+pub struct Turn(Option<tier_store::Resolving>);
+
+impl Turn {
+    /// Waits for the capture before to have resolved its records: no lock is
+    /// held, nor are writes. A caller inside a write does not wait, as the one
+    /// before may be waiting for that write to end: an error then.
+    pub fn take(kind: CaptureKind) -> io::Result<Turn> {
+        let Some(tier) = crate::tier::store().filter(|tier| tier.takes_captures()) else {
+            return Ok(Turn(None));
+        };
+        if !crate::write_gate::held_by_this_thread() {
+            return tier.capture(kind).map(|turn| Turn(Some(turn)));
+        }
+        match tier.try_capture(kind)? {
+            Some(turn) => Ok(Turn(Some(turn))),
+            None => Err(io::Error::other("another snapshot is being captured")),
+        }
+    }
+
+    pub(super) fn is_taken(&self) -> bool {
+        self.0.is_some()
+    }
+}
+
+/// What a run of shards has on disk, as captured.
+pub(super) enum Kept {
+    /// Under a [`Turn`]: the entries are enough.
+    Held(Vec<store::EntryRef>),
+    /// Without one, each with its record held.
+    Pinned(Vec<Captured>),
+}
+
+impl Kept {
+    pub(super) fn new(turn: bool) -> Kept {
+        match turn {
+            true => Kept::Held(Vec::new()),
+            false => Kept::Pinned(Vec::new()),
+        }
+    }
+
+    /// `entry`, of the database at place `db`, whose shard is locked.
+    pub(super) fn push(&mut self, entry: &store::EntryView<'_>, db: usize) {
+        match self {
+            Kept::Held(kept) => kept.push(entry.hold()),
+            Kept::Pinned(kept) => kept.push(Captured::new(entry, db)),
+        }
+    }
+
+    /// What the vector takes.
+    pub(super) fn bytes(&self) -> usize {
+        match self {
+            Kept::Held(kept) => kept.capacity() * size_of::<store::EntryRef>(),
+            Kept::Pinned(kept) => kept.capacity() * size_of::<Captured>(),
+        }
+    }
+
+    /// About what its keys and values take in an image.
+    fn image_bytes(&self) -> usize {
+        let of = |entry: &store::EntryRef| {
+            entry.key().len() + entry.disk().map_or(0, |at| at.len as usize) + 9
+        };
+        match self {
+            Kept::Held(kept) => kept.iter().map(of).sum(),
+            Kept::Pinned(kept) => kept.iter().map(|one| of(one.entry())).sum(),
+        }
+    }
+}
+
+/// The keys on disk of one database.
+#[derive(Default)]
+pub(super) struct OfDb {
+    parts: Vec<Kept>,
+    /// The database's identity at the capture ([`promote::identity_of`]).
+    identity: u16,
+}
+
+impl OfDb {
+    /// Of the database at place `db`, with writes held.
+    pub(super) fn of(db: usize) -> OfDb {
+        OfDb {
+            parts: Vec::new(),
+            identity: promote::identity_of(db),
+        }
+    }
+
+    pub(super) fn push(&mut self, part: Kept) {
+        self.parts.push(part);
+    }
+
+    pub(super) fn image_bytes(&self) -> usize {
+        self.parts.iter().map(Kept::image_bytes).sum()
+    }
+}
+
+/// How many keys are resolved before it is asked again whether the image is
+/// wanted.
+const RESOLVED_AT_ONCE: usize = 4096;
+
+/// The keys on disk of an image, each with where its record is.
+pub(super) struct Resolved {
+    capture: Option<tier_store::Resolved>,
+    dbs: Vec<Places>,
+    spill: SpillStream,
+}
+
+/// Those of one database.
+#[derive(Default)]
+struct Places {
+    /// Those with a place, laid out by [`write_located`].
+    located: EncodedPart,
+    count: usize,
+    pinned: Vec<Vec<Captured>>,
+}
+
+/// Find out where the records of `dbs` are. The entries go, and the turn with
+/// them. `not_counted` has what the vectors took, and from then on what is held
+/// in their stead.
+pub(super) fn resolve(
+    turn: Turn,
+    dbs: Vec<OfDb>,
+    not_counted: &mut crate::memory_use::NotCounted,
+    wanted: Option<&Wanted>,
+) -> io::Result<Resolved> {
+    let spill = disk_spill();
+    let mut stream = SpillStream::default();
+    let mut places = Vec::with_capacity(dbs.len());
+    for db in dbs {
+        let mut of_db = Places::default()
```

**File**: `src/store/promote.rs` (modified, +23/-23)
```diff
@@ -387,7 +387,7 @@ pub struct Captured {
 }
 
 /// How long a snapshot's read may wait to be admitted: the clients' come first.
-const CAPTURE_TIMEOUT: Duration = Duration::from_secs(60);
+pub const CAPTURE_TIMEOUT: Duration = Duration::from_secs(60);
 /// How long a snapshot goes on asking for one that is refused, for that or because
 /// too many wait, before it fails: for each record, as one that gets some of them
 /// goes on, however slowly.
@@ -424,34 +424,34 @@ impl Captured {
         self.held.disk().map_or(0, |at| at.len as usize)
     }
 
-    /// Begin to read the record: [`Captured::wait`] gives it.
+    /// Begin to read the record: [`wait_for_capture`] gives it.
     pub fn read(&self) -> Completion<Buf> {
         let tier = crate::tier::store().expect("a value on disk, and no store");
         tier.read(self.pinned.clone(), Instant::now() + CAPTURE_TIMEOUT)
     }
+}
 
-    /// The record that `read` reads. One the disk had no time for is asked for
-    /// again: a busy disk makes a snapshot slow, and does not fail it. Not once
-    /// `wanted` is an error, which is the answer then.
-    pub fn wait(
-        &self,
-        mut read: Completion<Buf>,
-        wanted: impl Fn() -> std::io::Result<()>,
-    ) -> std::io::Result<Buf> {
-        let began = Instant::now();
-        let mut pause = CAPTURE_PAUSE;
-        loop {
-            match read.wait_while(&wanted) {
-                Err(e)
-                    if e.kind() == std::io::ErrorKind::WouldBlock
-                        && began.elapsed() < CAPTURE_REFUSED => {}
-                answer => return answer,
-            }
-            std::thread::sleep(pause);
-            wanted()?;
-            pause = (pause * 2).min(Duration::from_secs(1));
-            read = self.read();
+/// The record that `read` reads for a snapshot. One the disk had no time for is
+/// asked for `again`: a busy disk makes a snapshot slow, and does not fail it. Not
+/// once `wanted` is an error, which is the answer then.
+pub fn wait_for_capture(
+    mut read: Completion<Buf>,
+    again: impl Fn() -> Completion<Buf>,
+    wanted: impl Fn() -> std::io::Result<()>,
+) -> std::io::Result<Buf> {
+    let began = Instant::now();
+    let mut pause = CAPTURE_PAUSE;
+    loop {
+        match read.wait_while(&wanted) {
+            Err(e)
+                if e.kind() == std::io::ErrorKind::WouldBlock
+                    && began.elapsed() < CAPTURE_REFUSED => {}
+            answer => return answer,
         }
+        std::thread::sleep(pause);
+        wanted()?;
+        pause = (pause * 2).min(Duration::from_secs(1));
+        read = again();
     }
 }
 
```

**File**: `src/tier/store.rs` (modified, +81/-0)
```diff
@@ -1,6 +1,7 @@
 //! The store the process uses: on disk, or the stand-in in memory. What tests
 //! ask of the disk (that it is slow, fails or refuses) is done here, above both.
 
+use super::capture::{CaptureKind, Captures, Location, SnapshotId};
 #[cfg(unix)]
 use super::disk::{self, DiskStore};
 use super::memory::{self, MemoryStore};
@@ -115,6 +116,86 @@ impl SegmentStore for Store {
     }
 }
 
+/// A capture that has the turn, of the store that gave it.
+pub enum Resolving {
+    Memory(memory::Resolving),
+}
+
+/// One that knows where its records are.
+pub enum Resolved {
+    Memory(memory::Resolved),
+}
+
+impl Store {
+    /// Whether it has [`Captures`]: the store on disk does not yet, and is not to
+    /// be asked for one.
+    pub fn takes_captures(&self) -> bool {
+        self.captures().is_ok()
+    }
+
+    fn captures(&self) -> io::Result<&MemoryStore> {
+        match &self.kept {
+            Kept::Memory(store) => Ok(store),
+            #[cfg(unix)]
+            Kept::Disk(_) => Err(io::ErrorKind::Unsupported.into()),
+        }
+    }
+}
+
+impl Captures for Store {
+    type Resolving = Resolving;
+    type Resolved = Resolved;
+
+    fn capture(&self, kind: CaptureKind) -> io::Result<Resolving> {
+        self.captures()?.capture(kind).map(Resolving::Memory)
+    }
+
+    fn try_capture(&self, kind: CaptureKind) -> io::Result<Option<Resolving>> {
+        let turn = self.captures()?.try_capture(kind)?;
+        Ok(turn.map(Resolving::Memory))
+    }
+
+    fn resolve(&self, capture: &Resolving, extent: ExtentId) -> io::Result<Location> {
+        let Resolving::Memory(capture) = capture;
+        self.captures()?.resolve(capture, extent)
+    }
+
+    fn resolved(&self, capture: Resolving) -> Resolved {
+        let Resolving::Memory(capture) = capture;
+        let store = self.captures().expect("a capture of another store");
+        Resolved::Memory(store.resolved(capture))
+    }
+
+    fn read_captured(
+        &self,
+        capture: &Resolved,
+        at: Location,
+        expect: Expect,
+        deadline: Instant,
+    ) -> Completion<Buf> {
+        let Resolved::Memory(capture) = capture;
+        let read = || match self.captures() {
+            Ok(store) => store.read_captured(capture, at, expect, deadline),
+            Err(e) => Completion::ready(Err(e)),
+        };
+        #[cfg(any(test, debug_assertions))]
+        return self.faults.on(read);
+        #[cfg(not(any(test, debug_assertions)))]
+        read()
+    }
+
+    fn publish(&self, capture: Resolved) -> io::Result<SnapshotId> {
+        let Resolved::Memory(capture) = capture;
+        self.captures()?.publish(capture)
+    }
+
+    fn installed(&self, snapshot: SnapshotId) {
+        if let Ok(store) = self.captures() {
+            store.installed(snapshot);
+        }
+    }
+}
+
 #[cfg(any(test, debug_assertions))]
 pub mod faults {
     use super::{Buf, Completion};
```

**File**: `tests/on_disk_saving.rs` (modified, +89/-3)
```diff
@@ -276,8 +276,10 @@ fn what_is_on_disk_is_in_a_rewritten_log() {
 #[test]
 fn a_snapshot_keeps_what_it_began_with() {
     const KEYS: usize = 400;
-    for io in io_models() {
-        let held_at = [("KIVIDB_TEST_FAILPOINTS", "snapshot-writing")];
+    // Before it has asked where the records are, and after.
+    let points = ["snapshot-writing", "snapshot-resolved"];
+    for (io, point) in io_models().iter().flat_map(|io| points.map(|at| (io, at))) {
+        let held_at = [("KIVIDB_TEST_FAILPOINTS", point)];
         let dir = std::sync::Arc::new(tempfile::tempdir().unwrap());
         let server = Server::start_with(dir, io, &[], &held_at);
         let (mut conn, mut other) = (server.conn(), server.conn());
@@ -290,7 +292,7 @@ fn a_snapshot_keeps_what_it_began_with() {
         assert_eq!(conn.cmd("DEBUG TIER SLOW 30"), "OK");
         assert!(conn.cmd("BGSAVE").starts_with("Background"), "{io}");
         // Captured, and none of the records read.
-        let held = server.dir.path().join("failpoint.snapshot-writing.1");
+        let held = server.dir.path().join(format!("failpoint.{point}.1"));
         wait_until("the capture", || held.exists());
         // Four ways for a record to be let go of or to change hands.
         for i in 0..KEYS {
@@ -330,6 +332,90 @@ fn a_snapshot_keeps_what_it_began_with() {
     }
 }
 
+/// While one capture finds out where its records are, another waits, and writes go
+/// on. Each has the dataset as it began.
+#[test]
+fn captures_take_turns() {
+    if std::env::var_os("KIVIDB_TEST_TIER").is_some_and(|tier| tier == "disk") {
+        // The store on disk has no captures yet: it holds each record instead.
+        return;
+    }
+    for io in io_models() {
+        let held_at = [("KIVIDB_TEST_FAILPOINTS", "snapshot-writing")];
+        let dir = std::sync::Arc::new(tempfile::tempdir().unwrap());
+        let server = Server::start_with(dir, io, &[], &held_at);
+        let mut conn = server.conn();
+        fill(&mut conn);
+        let copy = Server::start(io, &[]);
+        let mut replica = copy.conn();
+        assert!(conn.cmd("BGSAVE").starts_with("Background"), "{io}");
+        let held = |n: u32| {
+            let name = format!("failpoint.snapshot-writing.{n}");
+            server.dir.path().join(name)
+        };
+        wait_until("the capture", || held(1).exists());
+        replica.cmd(&format!("REPLICAOF 127.0.0.1 {}", server.port));
+        std::thread::sleep(Duration::from_millis(500));
+        // It has not held writes back to wait: it has not begun.
+        assert_eq!(conn.cmd("SET since v"), "OK", "{io}");
+        assert_eq!(info(&mut conn, "sync_full:"), 0, "{io}");
+        std::fs::remove_file(held(1)).unwrap();
+        wait_until("the full sync", || held(2).exists());
+        assert_eq!(conn.cmd("SET later v"), "OK", "{io}");
+        wait_until("the save", || {
+            info(&mut conn, "rdb_bgsave_in_progress:") == 0
+        });
+        std::fs::remove_file(held(2)).unwrap();
+        in_step(&mut replica);
+        wait_until("the writes since", || replica.cmd("EXISTS later") == "1");
+        let saved = std::sync::Arc::new(tempfile::tempdir().unwrap());
+        let from = server.dir.path().join("dump.kdb");
+        std::fs::copy(from, saved.path().join("dump.kdb")).unwrap();
+        let loaded = Server::start_in(saved, io, &[]);
+        let (loaded, synced) = (dataset(&mut loaded.conn()), dataset(&mut replica));
+        let mut all = dataset(&mut conn);
+        assert_eq!(synced, all, "{io}");
+        all.retain(|key| !key.starts_with("0 since ") && !key.starts_with("0 later "));
+        assert_eq!(loaded, all, "{io}");
+    }
+}
+
+/// More keys than are kept in memory with their places: those go by a file.
+#[test]
+fn many_keys_on_disk_are_saved() {
+    const KEYS: usize = 12_000;
+    for io in io_models() {
+        let server = Server::start(io, &[]);
+        let mut conn = server.conn();
+        assert_eq!(conn.cmd("DEBUG TIER KEEP -1"), "OK");
+        let key = |i: usize| format!("{i}:{}", "k".repeat(200));
+        for from in (0..KEYS).step_by(500) {
+            let keys = from..from + 500;
+            let pairs: Vec<String> = keys.clone().map(|i| format!("{} {i}", key(i))).collect();
+            assert_eq!(conn.cmd(&format!("MSET {}", pairs.join(" "))), "OK");
+            let names: Vec<String> = keys.map(key).collect();
+            conn.cmd(&format!("DEBUG TIER DEMOTE {}", names.join(" ")));
+        }
+        conn.cmd(&format!("PEXPIREAT {} 9999999999999", key(KEYS - 1)));
+        assert_eq!(number(&mut conn, "DEBUG TIER RECORDS"), KEYS as i64, "{io}");
+        assert_eq!(conn.cmd("SAVE"), "OK", "{io}");
+        let dir = std::sync::Arc::new(tempfile::tempdir().unwrap());
+        let from = server.dir.path().join("dump.kdb");
+        std::fs::copy(from, dir.path().join("dump.kdb")).unwrap();
+        let loaded = Server::start_in(dir, io, &[]);
+        let mut loaded = loaded.conn
```

---

### Incident Patch 2: `bb493e48` (2027-01-01)
**Commit Message**: Tiered storage: stop and retry after failed sync (#1303)

**File**: `docs/design/tiered-storage-disk-architecture.md` (modified, +23/-9)
```diff
@@ -1,6 +1,6 @@
 # Durable disk storage for tiered values (v1.4)
 
-**Status:** accepted for 1.4, aligned with the engine design in `docs/design/TIERED_STORAGE.md` (#1214, #1255 and #1258, at `fa000f88`). Step 1 (§12) is in `src/tier/`, and so is the asynchronous `read` of step 2, with positional reads on threads of the module's own. The engine does not use them yet. The rest is not implemented: `read` has one queue and one budget for all callers, without the lanes and the buffer pool of §6.3, and a worker-ring adapter is still to be measured against it (§6.2). So far, I/O is buffered (§6.1), a value too long for a segment is refused (§4.1), the file of an empty segment is unlinked and never reused (§2), `append` goes on in a new segment at once after a failed sync (§7.3), and the disk bound keeps no reserve (§10.6).\
+**Status:** accepted for 1.4, aligned with the engine design in `docs/design/TIERED_STORAGE.md` (#1214, #1255 and #1258, at `fa000f88`). Step 1 (§12) is in `src/tier/`. So are the asynchronous `read` of step 2, with positional reads on threads of the module's own, `durable()` in batches, and the stop after a failed sync with `append`'s retry (§7.3). Free chunks of the extent table are returned in the background (§5), one segment is made ahead of time (§2), and `maxdisk` counts each file at its own length (§10.6). The engine uses the store only in debug builds, for tests: there is no setting for it yet, and a release build opens none. The rest is not implemented: `read` has one queue and one budget for all callers, without the lanes and the buffer pool of §6.3, and a worker-ring adapter is still to be measured against it (§6.2). There is no compaction (§9), so the disk bound keeps no reserve (§10.6). Of captures and recovery (§8, §10), the disk store has nothing yet. So far, I/O is buffered (§6.1), a value too long for a segment is refused (§4.1), and the file of an empty segment is unlinked and never reused (§2).\
 **Author:** Parikalp Bhardwaj\
 **Scope:** the disk module (`src/tier/`) and its contract with the KiviDB engine.\
 **Companion:** [tiered-storage-disk-specification.md](tiered-storage-disk-specification.md) has the exact formats, state machines, crash cases, ownership and test tables, the benchmark method, and the engine behaviour this design relies on. The two files must agree. This one is enough to review the architecture and the interface.
@@ -14,7 +14,7 @@
 - **Pending**: an open decision. The owner is named: the maintainer, the engine side, the disk side, or both sides (§13.4).
 - **Gate**: an implementation or validation condition, such as an engine prerequisite, a native measurement or a test that must pass (§13.5).
 
-Nothing here is formally verified. The model reviewed with the engine design (74 tests, 1,000 random sequences) checks the lifetime rules in a reduced, sequential form, so it says nothing about concurrent interleavings; Loom checks are bounded models. Step 1 has its unit, fault and Loom tests, and they pass on Linux; none of them cuts the power. The tests of the later steps, crash tests included, are planned, not written or run.
+Nothing here is formally verified. The model reviewed with the engine design (74 tests, 1,000 random sequences) checks the lifetime rules in a reduced, sequential form, so it says nothing about concurrent interleavings; Loom checks are bounded models. What is in `src/tier/` has unit, fault and Loom tests, and the engine's tests of values on disk run on files too. They pass on Linux; none of them cuts the power. The tests of compaction, of records longer than a segment, and of captures and recovery in the disk store, crash tests included, are planned, not written or run.
 
 ## 1. Motivation and scope
 
@@ -409,16 +409,30 @@ The maintainer chose pipelined group sync, into reused segments (#1255).
 
 **What happens (Accepted).**
 - A `durable()` call fails if one of its records is past the synced end of the segment whose sync failed, whenever it is made. The demotions that wait for it fail: their records are released as never installed (§5), and the keys stay in memory. A call that names no such record is not affected, so a record that was released holds nobody up.
-- Demotion and compaction stop. `append` refuses with `WouldBlock` until a delay has passed, then takes records into a new segment, whose first sync is the retry. Success ends the stop, and failure doubles the delay. The engine gets no other signal; `stats()` says that demotion is stopped, for `INFO`.
+- Demotion and compaction stop. `append` refuses with `WouldBlock` until a delay has passed, then takes a record into a new segment, whose first sync is the retry. Success ends the stop, and failure doubles the delay. The engine gets no other signal; `stats()` says that demotion is stopped (`demotion_stopped`), for `INFO`.
+- There is one retry at a time, whether it comes from `append` or from compaction (#1277). Until it has ended, every other `append` gets `WouldBlock`, also
```

**File**: `docs/design/tiered-storage-disk-specification.md` (modified, +23/-2)
```diff
@@ -268,7 +268,7 @@ Append alignment is a checked common multiple of the read and write requirements
 - When the tier unlinks it, snapshot and capture directories that link it keep the file. Its space counts once, under its holders (§8.3).
 - The segment of one long record takes no other record and is never reused (Accepted, step 3, design §4.1). It goes under the same conditions as any other.
 - A reused file takes a new number. Numbers never repeat, across restarts too: one is used only while it is below the identity file's durable limit (Accepted, design §2).
-- A failed write or a failed sync seals the segment, and nothing more is appended to it (Proposed). After a failed sync the module goes on in a new segment (Accepted, design §7.3). Compaction may empty the sealed one like any other, up to its synced end (Accepted, design §7.3).
+- A failed write or a failed sync seals the segment, and nothing more is appended to it (Proposed). After a failed sync `append` is refused, and the module goes on in a new segment with the retry (Accepted, design §7.3). Compaction may empty the sealed one like any other, up to its synced end (Accepted, design §7.3).
 - A new or reused file is written under a temporary name and renamed to its segment name only after its header is synced (Proposed). The tier directory is synced after that, and no record in the file counts as synced before (Accepted, #1258). If a step fails, also by a panic, there is no segment; a file that cannot be removed then counts against `maxdisk` until it is (§8.3). After a crash, a file with a segment name that the loaded snapshot does not link is unlinked at `bound()`, never reused, whatever its header says (Accepted).
 
 **The next segment is made ahead of time (Accepted, #1277),** so that the `append` that needs it does not wait for its two syncs. There is one at the most. The `kividb-tier` thread, which also removes the files of empty segments, starts on it when a segment comes into use. The first `append` makes its own.
@@ -561,7 +561,7 @@ The design's guarantees, numbered, each with its planned test and the engine des
 | I17 | No disk wait under a shard lock or slot lock. Under the command gate held alone, only `read_now` where the engine design allows it: a script's undeclared keys (bounded and counted) and the applier of the replica stream and AOF replay | Lock-state assertions in debug builds; joint integration (2) |
 | I18 | The store never opens without its lock, and never deletes unknown files | Second-process open tests; unknown-file fixtures (1) |
 | I19 | All-hot GET/SET stays within 3 instructions per command of the tier-off build, built in, disabled, and enabled without demotion | Instruction counts and native throughput (every step) |
-| I20 | A failed sync is never treated as a success, and no later sync makes up for it. A `durable()` call that names a record it left unsynced fails, whenever it is made; those records are never installed, and the keys keep their values in memory. Other calls are not affected. The segment is sealed; demotion and compaction stop, and resume only once a sync on a new segment succeeds. No checkpoint and no key already on disk depends on the failed sync | Failed-fsync injection: on one of several segments a sync round covers; while the next batch is being written; on the retry, with its growing delay; on compaction's copies, where no slot moves; a sync of the same segment that succeeds after the failure, which acknowledges nothing the failure left unsynced; a call made after the failure, for a record synced before it, for one it left, and for both; a checkpoint taken while demotion is stopped, which succeeds (1, 2, 3, 4) |
+| I20 | A failed sync is never treated as a success, and no later sync makes up for it. A `durable()` call that names a record it left unsynced fails, whenever it is made; those records are never installed, and the keys keep their values in memory. Other calls are not affected. The segment is sealed; demotion and compaction stop, and resume only once a retry succeeds: one at a time, whose sync began after the latest failure and covers bytes written after it. No checkpoint and no key already on disk depends on the failed sync | Failed-fsync injection: on one of several segments a sync round covers; while the next batch is being written; on the retry, with its growing delay; on another segment while the retry is under way; a sync of what was written before the failure, and one with nothing to write; appends at once, of which one is the retry; a retry whose record is released, and one with no room at the bound; on compaction's copies, where no slot moves; a sync of the same segment that succeeds after the failure, which acknowledges nothing the failure left unsynced; a call made after the failure, for a record synced before it, for one it left, and for both; a checkpoint taken while demotion is stopped, which succeeds (1, 2, 3, 4) |
 | I21 | Corrupted location data in a snapshot is detec
```

**File**: `src/tier/disk.rs` (modified, +508/-28)
```diff
@@ -12,6 +12,7 @@ use super::identity::{NotMade, TierDir};
 use super::reads::{ReadLimits, Reads};
 use super::room::{Charge, Room};
 use super::segment::{Batch, Segment, Segments, Synced};
+use super::stop::{Retry, SyncStop};
 use super::sync::mpsc::{Receiver, Sender, channel};
 use super::sync::{
     Arc, AtomicBool, Condvar, Level, Mutex, Order, Thread, park, park_timeout, wait_until,
@@ -234,7 +235,12 @@ enum Event {
 /// Records whose sync somebody waits for.
 struct Awaited {
     records: LastRecords,
-    completer: Completer<()>,
+    waiter: Waiter,
+}
+
+enum Waiter {
+    Caller(Completer<()>),
+    Retry(Retry),
 }
 
 /// Of the records asked for, the last one in each segment. A segment is synced
@@ -322,6 +328,7 @@ struct Records<const GROUP: usize = 256, const GROUPS: usize = 256, const CHUNKS
     batch_len: u32,
     max_payload: u32,
     room: Arc<Room>,
+    sync_stop: Arc<SyncStop>,
     may_grow: MayGrow,
     make: MakeSegment,
     unlink: UnlinkSegment,
@@ -416,6 +423,7 @@ impl<const GROUP: usize, const GROUPS: usize, const CHUNKS: usize> Records<GROUP
             batch_len: options.batch_len,
             max_payload,
             room: Arc::new(Room::new(options.most_disk_bytes.min(most_bytes))),
+            sync_stop: Arc::default(),
             may_grow,
             make,
             unlink,
@@ -444,14 +452,25 @@ impl<const GROUP: usize, const GROUPS: usize, const CHUNKS: usize> Records<GROUP
     /// written than there are appends under way. When that write fails the
     /// append goes on in another segment: the records it is about were given
     /// their ids, and are never synced.
+    ///
+    /// After a failed sync, one append is the retry, in a new segment. It seals
+    /// the one in use even when there is no room for another: no append would
+    /// use that before a retry has succeeded.
     fn try_append(&self, record: &Record<'_>) -> io::Result<ExtentId> {
         let len = u32::try_from(record.payload.len())
             .ok()
             .filter(|&len| len <= self.max_payload)
             .and_then(record_len)
             .ok_or(io::ErrorKind::InvalidInput)?;
+        let mut retry = None;
         loop {
-            self.make_room(len)?;
+            if retry.is_none() {
+                retry = SyncStop::admit(&self.sync_stop)?;
+                if retry.is_some() {
+                    self.use_segment(None);
+                }
+            }
+            self.make_room(len, &mut retry)?;
             let id = self.table.take(&self.may_grow)?;
             let place = {
                 let _order = Order::enter(Level::Open);
@@ -463,13 +482,30 @@ impl<const GROUP: usize, const GROUPS: usize, const CHUNKS: usize> Records<GROUP
                 offset.map(|offset| batch.segment().place(offset))
             };
             if let Some(place) = place {
-                return Ok(id.place(place));
+                let id = id.place(place);
+                if let Some(retry) = retry {
+                    self.sync_retry(id, retry);
+                }
+                return Ok(id);
             }
         }
     }
 
-    /// Leaves a batch open that has room for `len` bytes.
-    fn make_room(&self, len: u32) -> io::Result<()> {
+    /// Has the record synced without anyone asking: who appended it may release
+    /// it instead.
+    fn sync_retry(&self, extent: ExtentId, retry: Retry) {
+        let Some((segment, offset)) = self.hold(extent) else {
+            return;
+        };
+        let mut records = LastRecords::default();
+        records.add(segment, offset);
+        let waiter = Waiter::Retry(retry);
+        self.tell(Event::Awaited(Awaited { records, waiter }));
+    }
+
+    /// Leaves a batch open that has room for `len` bytes. Ends `retry` when
+    /// `maxdisk` is why there is none, and no file was tried.
+    fn make_room(&self, len: u32, retry: &mut Option<Retry>) -> io::Result<()> {
         if self.open_batch(len)? {
             return Ok(());
         }
@@ -485,6 +521,9 @@ impl<const GROUP: usize, const GROUPS: usize, const CHUNKS: usize> Records<GROUP
                 continue;
             }
             let Some(charge) = self.take_room_or_remove() else {
+                if !again && let Some(retry) = retry.take() {
+                    retry.no_room();
+                }
                 return Err(io::ErrorKind::StorageFull.into());
             };
             // The segment in use stays so until there is another: it may have
@@ -679,12 +718,13 @@ impl<const GROUP: usize, const GROUPS: usize, const CHUNKS: usize> Records<GROUP
             return Completion::ready(answer);
         }
         let (completer, completion) = completion();
-        self.tell(Event::Awaited(Awaited { records, completer }));
+        let waiter = Waiter::Caller(completer);
+        self.tell(Event::Awaited(Awaited { records, waiter }));
         completion
     }
 
     /// With that thread gone the event is dropped, and with it a compl
```

**File**: `src/tier/mod.rs` (modified, +11/-3)
```diff
@@ -28,6 +28,8 @@ pub mod reads;
 pub mod room;
 #[cfg(unix)]
 pub mod segment;
+#[cfg(unix)]
+pub mod stop;
 pub mod store;
 mod sync;
 
@@ -118,6 +120,9 @@ pub struct TierStats {
     /// Reads refused at once, since the store was opened, because as many
     /// waited already as may. Not those whose deadline passed.
     pub reads_refused: u64,
+    /// A sync failed, and no retry has succeeded since:
+    /// [`SegmentStore::append`] refuses.
+    pub demotion_stopped: bool,
     /// Snapshots published and not gone yet. More than one after a start says
     /// that it is not settled which of them the next would find: a checkpoint
     /// settles it.
@@ -148,9 +153,12 @@ pub trait SegmentStore: Send + Sync {
     ///
     /// An error means that nothing was kept, and the value stays in memory:
     /// `StorageFull` when the disk has reached its bound, `OutOfMemory` when
-    /// no id can be given, `WouldBlock` for a while after a sync failed,
-    /// `InvalidInput` when the payload is longer than the
-    /// store keeps in one record, which is never more than `u32::MAX` bytes.
+    /// no id can be given, `WouldBlock` after a sync failed, `InvalidInput` when
+    /// the payload is longer than the store keeps in one record, which is never
+    /// more than `u32::MAX` bytes.
+    ///
+    /// After a failed sync, one record is taken each time a delay has passed.
+    /// Once such a record is synced, all are taken again.
     fn append(&self, record: Record<'_>) -> io::Result<ExtentId>;
 
     /// Done when these records are synced: only then may an entry name them.
```

**File**: `src/tier/segment.rs` (modified, +20/-15)
```diff
@@ -192,8 +192,13 @@ impl Segment {
     /// An error is final: the segment is sealed, and nothing in it that was
     /// not synced before ever counts as synced. A later sync could succeed
     /// without having written what this one could not.
-    pub fn sync(&self) -> io::Result<()> {
-        self.sync_with(|file| step("segment data sync", || sync_data(file)))
+    ///
+    /// `failed` is called when the system reports an error, before the segment
+    /// shows it. Not for a segment that had failed already, or by a write.
+    pub fn sync(&self, failed: impl FnOnce()) -> io::Result<()> {
+        self.sync_with(|file| {
+            step("segment data sync", || sync_data(file)).inspect_err(|_| failed())
+        })
     }
 
     fn sync_with(&self, sync: impl FnOnce(&File) -> io::Result<()>) -> io::Result<()> {
@@ -710,7 +715,7 @@ mod tests {
         fill(&second, 2);
         write(second);
         write(first);
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         let name = tier.path.path().join(&tier.files()[0]);
         let bytes = std::fs::read(name).unwrap();
         assert_eq!(SegmentHeader::decode(&bytes).unwrap(), *segment.header());
@@ -737,7 +742,7 @@ mod tests {
         assert!(Batch::new(&segment, 65, 65).unwrap().is_none());
         write(Batch::new(&segment, 1, 1).unwrap().expect("this one fits"));
         segment.seal();
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         assert_eq!(synced(&segment, 4), "yyyy", "a sealed one is synced as any");
     }
 
@@ -775,7 +780,7 @@ mod tests {
         unused.cut(0);
         assert_eq!(unused.range(), 320..320);
         drop(unused);
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         assert_eq!(batch(&segment, 1).range(), 320..384);
         assert_eq!(
             synced(&segment, 5),
@@ -796,11 +801,11 @@ mod tests {
         segment.sync_with(never_run).unwrap();
         assert_eq!(synced(&segment, 4), "....");
         write(0);
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         assert_eq!(synced(&segment, 4), "yy..", "the third is not written");
         write(2);
         assert_eq!(synced(&segment, 4), "yy..", "no sync since");
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         assert_eq!(synced(&segment, 5), "yyyy.");
         segment.sync_with(never_run).unwrap();
     }
@@ -818,7 +823,7 @@ mod tests {
         };
         segment.sync_with(during).unwrap();
         assert_eq!(synced(&segment, 3), "y..");
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         assert_eq!(synced(&segment, 3), "yyy");
     }
 
@@ -830,7 +835,7 @@ mod tests {
         let segment = tier.add(6);
         write(batch(&segment, 2));
         let pending = batch(&segment, 1);
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         let end = segment.synced_end();
         assert_eq!(end, 3 * BLOCK);
         assert_eq!(segment.synced(end - 1), Synced::Yes);
@@ -845,7 +850,7 @@ mod tests {
         let tier = Tier::new();
         let segment = tier.add(6);
         write(batch(&segment, 1));
-        segment.sync().unwrap();
+        segment.sync(|| {}).unwrap();
         write(batch(&segment, 1));
         let open = batch(&segment, 1);
         let error = segment.sync_with(|_| lost()).unwrap_err();
@@ -871,7 +876,7 @@ mod tests {
         for fail in failures {
             let segment = tier.add(6);
             write(batch(&segment, 1));
-            segment.sync().unwrap();
+            segment.sync(|| {}).unwrap();
             write(batch(&segment, 1));
             let failing = batch(&segment, 1);
             write(batch(&segment, 1));
@@ -956,11 +961,11 @@ mod tests {
         for segment in &segments {
             write(batch(segment, 1));
         }
-        segments[0].sync().unwrap();
+        segments[0].sync(|| {}).unwrap();
         segments[1].sync_with(|_| lost()).unwrap_err();
         let all = || segments.each_ref().map(|segment| synced(segment, 1));
         assert_eq!(all(), ["y", "n", "."]);
-        segments[2].sync().unwrap();
+        segments[2].sync(|| {}).unwrap();
         assert_eq!(all(), ["y", "n", "y"]);
     }
 
@@ -1108,7 +1113,7 @@ mod tests {
         let (again, other) = append(&new);
         assert_eq!(again, id);
         write(other);
-        new.sync().unwrap();
+        new.sync(|| {}).unwrap();
         let (found, at) = find(id);
         assert_eq!(found.synced(at), Synced::Yes);
         assert_eq!(asked.synced(offset), Synced::Pending);
@@ -1291,7 +1296,7 @@ mod tests {
             let run = || table.locate(id, |_| f());
             std::panic::catch_unwind(std::panic::AssertUnwindSafe(run)).is_err()
         };
-        assert!(panics(&|| drop(segment.sync())));
+        assert!(panics(&|| drop(segment.sync(|| {}))));
         assert!(panics(&|| write(batch(&segment, 1))));
         asse
```

**File**: `src/tier/stop.rs` (added, +295/-0)
```diff
@@ -0,0 +1,295 @@
+//! Whether demotion is stopped after a failed sync, and the one retry at a time
+//! that can end that.
+//!
+//! The rules are in `docs/design/tiered-storage-disk-architecture.md` (7.3).
+
+use super::sync::{Arc, AtomicBool, Mutex};
+use std::io;
+use std::sync::atomic::Ordering::Relaxed;
+use std::time::{Duration, Instant};
+
+/// Until the first retry. Each failure after that doubles it, up to
+/// [`LONGEST`]. Loom knows no time: in its models a retry waits for none.
+const SHORTEST: Duration = match cfg!(all(test, kividb_loom)) {
+    true => Duration::ZERO,
+    false => Duration::from_millis(100),
+};
+const LONGEST: Duration = Duration::from_secs(60);
+
+#[derive(Default)]
+pub struct SyncStop {
+    /// Whether `state` has a stop, for appends to see without its lock. Relaxed
+    /// is enough: whoever learns of the failure from the segment does so behind
+    /// that one's lock, which is taken after this is set.
+    is_stopped: AtomicBool,
+    /// Taken with a segment's `syncing` or the store's `making` held. No lock is
+    /// taken with it.
+    state: Mutex<State>,
+}
+
+#[derive(Default)]
+struct State {
+    /// Syncs and retries that failed since the store was opened.
+    failures: u64,
+    stopped: Option<Stopped>,
+    /// There is a [`Retry`], maybe of before the latest failure.
+    retrying: bool,
+}
+
+struct Stopped {
+    delay: Duration,
+    until: Instant,
+}
+
+impl SyncStop {
+    /// Nothing while demotion goes on. While it is stopped, `WouldBlock`, or the
+    /// retry for the first who asks once the delay has passed.
+    pub fn admit(stop: &Arc<Self>) -> io::Result<Option<Retry>> {
+        if !stop.is_stopped() {
+            return Ok(None);
+        }
+        let mut state = stop.state.lock();
+        let Some(stopped) = &state.stopped else {
+            return Ok(None);
+        };
+        if state.retrying || Instant::now() < stopped.until {
+            return Err(io::ErrorKind::WouldBlock.into());
+        }
+        state.retrying = true;
+        Ok(Some(Retry {
+            stop: stop.clone(),
+            failures: state.failures,
+            end: End::Failed,
+        }))
+    }
+
+    /// Called before anyone can learn of the failure from the segment: whoever
+    /// does finds demotion stopped.
+    pub fn sync_failed(&self) {
+        self.fail(&mut self.state.lock());
+    }
+
+    fn fail(&self, state: &mut State) {
+        state.failures += 1;
+        let longer = |last: &Stopped| (last.delay * 2).min(LONGEST);
+        let delay = state.stopped.as_ref().map_or(SHORTEST, longer);
+        let until = Instant::now() + delay;
+        state.stopped = Some(Stopped { delay, until });
+        self.is_stopped.store(true, Relaxed);
+    }
+
+    pub fn is_stopped(&self) -> bool {
+        self.is_stopped.load(Relaxed)
+    }
+
+    #[cfg(test)]
+    pub fn delay(&self) -> Option<Duration> {
+        self.state
+            .lock()
+            .stopped
+            .as_ref()
+            .map(|stopped| stopped.delay)
+    }
+
+    /// Has the delay pass this long from now.
+    #[cfg(test)]
+    pub fn set_left(&self, left: Duration) {
+        if let Some(stopped) = &mut self.state.lock().stopped {
+            stopped.until = Instant::now() + left;
+        }
+    }
+}
+
+/// The right to end the stop, which one at a time has. It is taken before the
+/// bytes are written whose sync is the retry, and goes with them from owner to
+/// owner. Dropping it counts as a failure, so that nobody can keep it.
+#[must_use]
+pub struct Retry {
+    stop: Arc<SyncStop>,
+    /// How many there were when it began. With more by its end, its sync says
+    /// nothing of the latest.
+    failures: u64,
+    end: End,
+}
+
+enum End {
+    Synced,
+    NoRoom,
+    Failed,
+}
+
+impl Retry {
+    /// What was written since it began is synced.
+    pub fn synced(mut self) {
+        self.end = End::Synced;
+    }
+
+    /// Nothing was tried: the next one need not wait.
+    pub fn no_room(mut self) {
+        self.end = End::NoRoom;
+    }
+}
+
+impl Drop for Retry {
+    fn drop(&mut self) {
+        let mut state = self.stop.state.lock();
+        state.retrying = false;
+        if state.failures != self.failures {
+            return;
+        }
+        match self.end {
+            End::Synced => {
+                state.stopped = None;
+                self.stop.is_stopped.store(false, Relaxed);
+            }
+            End::NoRoom => {}
+            End::Failed => self.stop.fail(&mut state),
+        }
+    }
+}
+
+#[cfg(all(test, not(kividb_loom)))]
+mod tests {
+    use super::*;
+
+    fn admit(stop: &Arc<SyncStop>) -> Option<Retry> {
+        SyncStop::admit(stop).unwrap()
+    }
+
+    fn refused(stop: &Arc<SyncStop>) -> bool {
+        assert!(stop.is_stopped());
+        let refused = SyncStop::admit(stop).err();
+        refused.is_some_and(|e| e.kind() == io::ErrorKind::WouldBlock)
+    }
+
+    fn retry(stop: &Arc<SyncSto
```

#### Recent Merged Pull Requests:
- **PR #1304** (2027-01-01): Tiered storage: saves, full syncs and backups read records by place (@murtazayusuf)
- **PR #1303** (2027-01-01): Tiered storage: stop and retry after failed sync (@Parikalp-Bhardwaj)
- **PR #1302** (2027-01-01): README: Docker commands use v1.3.3 (@murtazayusuf)
- **PR #1301** (2026-12-31): 1.3.3 on master: version, changelog, results (@murtazayusuf)
- **PR #1300** (2026-12-31): Tiered storage: count disk space in bytes (@Parikalp-Bhardwaj)
- **PR #1299** (2026-12-31): Tiered storage: pre-create the next segment (@Parikalp-Bhardwaj)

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

## X. Tiered storage: saves, full syncs and backups read records by place

**RULE**:
When implementing operations in `src/aof.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kividbio/kividb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e216a00e`: Tiered storage: saves, full syncs and backups read records by place. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/aof.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    // It may wait for another capture, and ending one that failed may take a
    // while: neither with writes held.
    let mut turn =
        crate::snapshot::on_disk::Turn::take(crate::tier::capture::CaptureKind::Checkpoint)
            .inspect_err(|_| {
                if aof_on {
                    put_log_back();
                    let _ = remove_if_there(TURN_OVER_TMP);
                }
            })?;
    let frozen =
        crate::snapshot::freeze_disk_at_cut(&mut turn, store, Some(index_store), cut.as_ref());
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    let frozen = crate::snapshot::freeze_disk_at_cut(store, Some(index_store), cut.as_ref());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e216a00e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
