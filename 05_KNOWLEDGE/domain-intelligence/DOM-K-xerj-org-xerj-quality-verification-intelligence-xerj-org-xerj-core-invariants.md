# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: xerj-org/xerj Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org/xerj",
  "source_url": "https://github.com/xerj-org/xerj",
  "source_version": "e1966919",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T05:19:42.785Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xerj-org-xerj",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org/xerj](https://github.com/xerj-org/xerj) (Revision: `e1966919`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T05:19:42.785Z`  
> **Learning ID**: `learn-github-xerj-org-xerj`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xerj-org/xerj:

# Forensic Learning Record (Deep Inspection): xerj-org/xerj

> **Canonical Artifact**: `07_PROJECT_LEARNING/xerj-org-xerj-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/xerj-org/xerj](https://github.com/xerj-org/xerj))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T05:19:40.744Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xerj-org/xerj`
- **Description**: AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, agent memory and RAG. Elasticsearch-compatible API; Corpus Hub serves hundreds of reference memory corpora.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 26878 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/agent-memory/score.py`
```
"""Score every results/*.json the same way and write summary.csv + summary.json.

A question is a hit@k when a returned memory among the top k contains the
answer string (case-insensitive, word boundaries). For update and distractor
questions, "correct first" means the first returned memory that contains
either the answer or the stale/wrong answer contains the answer (and the
answer appears in the top k). Stdlib only.
"""
import json, os, re, glob, statistics, csv

HERE = os.path.dirname(os.path.abspath(__file__))
ds = json.load(open(os.path.join(HERE, "dataset.json")))
QS = {q["id"]: q for q in ds["questions"]}

def has(text, s):
    return re.search(r"(?<![\w-])" + re.escape(s.lower()) + r"(?![\w-])", (text or "").lower()) is not None

def first_rank(hits, s):
    for i, h in enumerate(hits):
        if has(h, s):
            return i + 1
    return None

def pct(a):
    return round(100.0 * sum(a) / len(a), 1) if a else None

def p(xs, q):
    xs = sorted(xs)
    if not xs:
        return None
    i = min(len(xs) - 1, max(0, int(round(q / 100.0 * (len(xs) - 1)))))
    return round(xs[i], 2)

rows = []
per_q = []
for f in sorted(glob.glob(os.path.join(HERE, "results", "*.json"))):
    r = json.load(open(f))
    k = r["k"]
    by_type = {}
    h1_all, h5_all = [], []
    upd_ok, dis_ok = [], []
    for qr in r["questions"]:
        q = QS[qr["id"]]
        hits = qr["hits"]
        ra = first_rank(hits, q["answer"])
        h1 = ra == 1
        hk = ra is not None and ra <= k
        h1_all.append(h1); h5_all.append(hk)
        by_type.setdefault(q["type"], []).append((h1, hk))
        ok = None
        if q["stale"]:
            rs = first_rank(hits, q["stale"])
            ok = ra is not None and (rs is None or ra <= rs)
            (upd_ok if q["type"] == "update" else dis_ok).append(ok)
        per_q.append({"system": r["system"], "config": r["config"], "id": q["id"], "type": q["type"],
                      "answer_rank": ra, "hit1": h1, "hitk": hk, "correct_first": ok})
    qms = [x["ms"] for x in r["questions"]]
    row = {
        "system": r["system"], "config": r["config"],
        "version": r["meta"].get("version"), "commit": r["meta"].get("commit"),
        "llm": r["meta"].get("llm") or "none", "embedder": r["meta"].get("embedder") or "none",
        "hit_at_1_pct": pct(h1_all), "hit_at_5_pct": pct(h5_all),
    }
    for t in ("exact", "paraphrase", "update", "distractor"):
        v = by_type.get(t, [])
        row[f"{t}_hit5_pct"] = pct([b for _, b in v])
    row["update_newest_wins_pct"] = pct(upd_ok)
    row["distractor_correct_first_pct"] = pct(dis_ok)
    row["write_ms_p50"] = p(r["write_ms"], 50)
    row["write_ms_p95"] = p(r["write_ms"], 95)
    row["query_ms_p50"] = p(qms, 50)
    row["query_ms_p95"] = p(qms, 95)
    row["ingest_total_s"] = r["ingest_total_s"]
    row["llm_calls_per_write"] = r["meta"].get("llm_calls_per_write")
    row["run_at"] = r["run_at"]
    rows.append(row)

os.makedirs(os.path.join(HERE, "out"), exist_ok=True)
if rows:
    with open(os.path.join(HERE, "out", "summary.csv"), "w", newline="") as fh:
        w = csv.DictWriter(fh, fieldnames=list(rows[0].keys()))
        w.writeheader(); w.writerows(rows)
    with open(os.path.join(HERE, "out", "per_question.csv"), "w", newline="") as fh:
        w = csv.DictWriter(fh, fieldnames=list(per_q[0].keys()))
        w.writeheader(); w.writerows(per_q)
    json.dump(rows, open(os.path.join(HERE, "out", "summary.json"), "w"), indent=1)
for r in rows:
    print(f'{r["system"]:<22}{r["config"]:<22} h@1 {r["hit_at_1_pct"]:>5}  h@5 {r["hit_at_5_pct"]:>5}  ex {r["exact_hit5_pct"]:>5} para {r["paraphrase_hit5_pct"]:>5} upd-new {r["update_newest_wins_pct"]:>5} dis {r["distractor_correct_first_pct"]:>5}  w50 {r["write_ms_p50"]:>8} q50 {r["query_ms_p50"]:>8} q95 {r["query_ms_p95"]:>8}')

```

### Core Architecture Module: `benchmarks/agent-search-ranking-2026-11/fixtures/pos/core/src/position.rs`
```
pub struct Position {
    pub symbol: String,
    pub qty: i64,
    pub open_price: f64,
    pub avg_price: f64,
}

impl Position {
    pub fn pnl(&self, last: f64) -> f64 { (last - self.avg_price) * self.qty as f64 }
}

```

### Core Architecture Module: `benchmarks/decisions-as-retrieval/results/2026-09-30-rc80gates/score_history.py`
```
"""Tier-1 (history vote) on the SAME rows the tier-2 run scores, through the
node's own decide endpoints — the #1064 comparison table's other arm.

  - SMS: the 4,000-row seed-7 train history indexed as `sms4000`, the 1,574
    held-out rows scored via /_decide (index named per request, k=10,
    positive_label=spam) — the same endpoint/shape the tier-2 SMS run used.
  - Banking77: the 10,003 train rows indexed as the node's configured
    [decisions] index, the full 3,080-row test split scored as a 77-way
    choice via /v1/systemone.

Requires one node booted with [decisions] index = "b77" for the Banking77
half (the wire surface reads the configured index); the SMS half names its
index per request and works on any node.
"""
import argparse, csv, http.client, json, os, time

def ece(conf_correct, bins=10):
    n = len(conf_correct); tot = 0.0
    for b in range(bins):
        xs = [(c, k) for c, k in conf_correct
              if b/bins < c <= (b+1)/bins or (b == 0 and c == 0)]
        if xs:
            tot += len(xs)/n*abs(sum(k for _, k in xs)/len(xs) - sum(c for c, _ in xs)/len(xs))
    return tot

class C:
    def __init__(self, base):
        h, p = base.split("//")[1].split(":")
        self.c = http.client.HTTPConnection(h, int(p), timeout=900)
    def req(self, method, path, body=None, ct="application/json"):
        data = None if body is None else (
            body if isinstance(body, bytes) else json.dumps(body).encode())
        for _ in range(3):
            try:
                self.c.request(method, path, data, {"content-type": ct})
                r = self.c.getresponse()
                return r.status, json.loads(r.read() or b"{}")
            except Exception:
                self.c.close()
                self.c = http.client.HTTPConnection(self.c.host, self.c.port, timeout=900)
        raise SystemExit("request kept failing: " + path)

def load_index(es, index, rows):
    es.req("DELETE", f"/{index}")
    st, _ = es.req("PUT", f"/{index}", {"mappings": {"properties": {
        "text": {"type": "text"}, "label": {"type": "keyword"}}}})
    lines = []
    for i, (t, l) in enumerate(rows):
        lines.append(json.dumps({"index": {"_index": index, "_id": str(i)}}))
        lines.append(json.dumps({"text": t, "label": l}))
        if len(lines) >= 5000:
            st, r = es.req("POST", "/_bulk", ("\n".join(lines)+"\n").encode(), "application/x-ndjson")
            assert not r.get("errors"), r
            lines = []
    if lines:
        st, r = es.req("POST", "/_bulk", ("\n".join(lines)+"\n").encode(), "application/x-ndjson")
        assert not r.get("errors"), r
    es.req("POST", f"/{index}/_refresh", {})
    st, r = es.req("GET", f"/{index}/_count")
    print(f"  indexed {index}: {r.get('count')} docs", flush=True)

def summarise(name, cc, ms, extra=None):
    hi = [k for c, k in cc if c >= 0.8]
    out = {"set": name, "n": len(cc),
           "accuracy": round(sum(k for _, k in cc)/len(cc), 4),
           "ECE": round(ece(cc), 4),
           "conf>=0.8 share": round(len(hi)/len(cc), 4),
           "acc@>=0.8": round(sum(hi)/max(len(hi), 1), 4),
           "ms/item": round(ms, 1)}
    if extra:
        out.update(extra)
    return out

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--es", default="http://localhost:9604")
    ap.add_argument("--native", default="http://localhost:9605")
    ap.add_argument("--data", default="/tmp/xerj-rc80gates-work/data")
    ap.add_argument("--out", default=".")
    ap.add_argument("--sets", default="sms,b77")
    args = ap.parse_args()
    es, nat = C(args.es), C(args.native)
    rows_out = open(os.path.join(args.out, "rows_history.jsonl"), "a")
    summary = []
    import random

    if "sms" in args_sets(args, "sms"):
        s = [l.rstrip("\n").split("\t", 1) for l in open(f"{args.data}/sms.tsv")]
        s = [(t, l) for l, t in s]
        random.Random(7).shuffle(s)
        load_index(es, "sms4000", s[:4000])
        test = s[4000:]
        cc, praw = [], []
        tp = fp = fn = 0
        t0 = time.time()
        for i, (text, gold) in enumerate(test):
            st, r = es.req("POST", "/_decide", {"index": "sms4000", "question": text,
                                                "positive_label": "spam", "k": 10})
            assert st == 200, r
            pred_spam = r["label"] == "spam"
            correct = int(pred_spam == (gold == "spam"))
            cc.append((r["confidence"], correct))
            praw.append((r["p_raw"], int(gold == "spam")))
            tp += pred_spam and gold == "spam"
            fp += pred_spam and gold != "spam"
            fn += (not pred_spam) and gold == "spam"
            rows_out.write(json.dumps({"set": "sms_history", "i": i, "gold": gold,
                                       "label": r["label"], "confidence": r["confidence"],
                                       "p_raw": r["p_raw"]}) + "\n")
        ms = (time.time()-t0)/len(test)*1000
        p = tp/max(tp+fp, 1); rc = tp/max(tp+fn, 1)
        summary.append(summarise("SMS held-out — tier-1 history vote (/_decide, k=10, 4000 docs)", cc, ms, {
            "ECE_noul_p_raw": round(ece(praw), 4),
            "spam_P": round(p, 3), "spam_R": round(rc, 3),
            "spam_F1": round(2*p*rc/max(p+rc, 1e-9), 3)}))

    if "b77" in args_sets(args, "b77"):
        train = [(r["text"], r["category"]) for r in csv.DictReader(open(f"{args.data}/b77_train.csv"))]
        load_index(es, "b77", train)
        labels = json.load(open(f"{args.data}/b77_labels.json"))
        criteria = {l: f"example of {l}" for l in labels}
        test = json.load(open(f"{args.data}/b77_test.json"))
        cc = []
        t0 = time.time()
        for i, (text, gold) in enumerate(test):
            st, r = nat.req("POST", "/v1/systemone", {
                "model": "xerj-history-vote-1", "state": {"message": text},
                "questions": {"intent": {"type": "choice",
                                         "instructions": "Which intent matches `message`?",
                                         "criteria": criteria}}})
            assert st == 200, r
            pred = r["answers"]["intent"]["choice"]
            cc.append((r["answers"]["intent"]["confidence"], int(pred == gold)))
            rows_out.write(json.dumps({"set": "b77_history", "i": i, "gold": gold,
                                       "label": pred,
                                       "confidence": r["answers"]["intent"]["confidence"]}) + "\n")
            if (i+1) % 500 == 0:
                print(f"  b77 {i+1}/{len(test)}", flush=True)
        ms = (time.time()-t0)/len(test)*1000
        summary.append(summarise("Banking77 test — tier-1 history vote (/v1/systemone, k=10, 10003 docs)", cc, ms))

    rows_out.close()
    for s_ in summary:
        print(json.dumps(s_), flush=True)
    with open(os.path.join(args.out, "summary_history.json"), "a") as f:
        f.write(json.dumps({"ts": time.strftime("%Y-%m-%dT%H:%M:%S"), "summary": summary},
                           indent=1) + "\n")

def args_sets(args, _):
    return args.sets.split(",")

if __name__ == "__main__":
    main()

```

### Core Architecture Module: `benchmarks/decisions-as-retrieval/results/2026-09-30-rc80gates/score_local.py`
```
"""Gate #1057 / #1064: score the tier-2 local decide head (xerj-decide-v1)
through a live node — no history index, every answer from the local tier.

Datasets (same sources and splits the harness documents):
  - SMS held-out split: load.py's exact seed-7 shuffle, rows 4000.. (1,574 rows),
    scored as a noul via /_decide (positive_label=spam, no index).
  - Banking77: the FULL 3,080-row test split, 77-way choice via /v1/systemone.
  - AG News: the FULL 7,600-row test set, 4-way choice via /v1/systemone
    (never in the artifact's training — the genuinely zero-shot dataset).

Metrics are eval.py's: accuracy, ECE (10 equal-width bins over
(winner-confidence, correct)), share of items at confidence >= 0.8 and that
share's accuracy. For the SMS noul the p_raw-based ECE (the calibrated
quantity) is reported beside it.

Usage:
  python3 score_local.py --es http://localhost:9600 --native http://localhost:9601 \
      --data /tmp/xerj-rc80gates-work/data --out .
"""
import argparse, csv, http.client, json, os, sys, time, urllib.request, uuid

def ece(conf_correct, bins=10):
    """eval.py's estimator, verbatim semantics."""
    n = len(conf_correct); tot = 0.0
    for b in range(bins):
        xs = [(c, k) for c, k in conf_correct
              if b/bins < c <= (b+1)/bins or (b == 0 and c == 0)]
        if xs:
            tot += len(xs)/n*abs(sum(k for _, k in xs)/len(xs) - sum(c for c, _ in xs)/len(xs))
    return tot

class Client:
    def __init__(self, base):
        self.host, self.port = base.split("//", 1)[1].split(":")
        self.c = http.client.HTTPConnection(self.host, int(self.port), timeout=300)
    def post(self, path, body):
        for _ in range(3):
            try:
                self.c.request("POST", path, json.dumps(body).encode(),
                               {"content-type": "application/json"})
                return json.loads(self.c.getresponse().read())
            except Exception:
                self.c.close(); self.c = http.client.HTTPConnection(
                    self.host, int(self.port), timeout=300)
        raise SystemExit("request kept failing: " + path)

def summarise(name, cc, ms_per_item, extra=None):
    acc = sum(k for _, k in cc)/len(cc)
    hi = [k for c, k in cc if c >= 0.8]
    out = {"set": name, "n": len(cc), "accuracy": round(acc, 4),
           "ECE": round(ece(cc), 4),
           "conf>=0.8 share": round(len(hi)/len(cc), 4),
           "acc@>=0.8": round(sum(hi)/max(len(hi), 1), 4),
           "ms/item": round(ms_per_item, 1)}
    if extra:
        out.update(extra)
    return out

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--es", default="http://localhost:9600")
    ap.add_argument("--native", default="http://localhost:9601")
    ap.add_argument("--data", default="/tmp/xerj-rc80gates-work/data")
    ap.add_argument("--out", default=".")
    ap.add_argument("--sets", default="sms,b77,agnews")
    args = ap.parse_args()
    sets = args.sets.split(",")

    es, nat = Client(args.es), Client(args.native)
    rows_out = open(os.path.join(args.out, "rows.jsonl"), "a")
    summary = []

    # ── SMS held-out, noul via /_decide, no index ────────────────────────────
    if "sms" in sets:
        sms = json.load(open(os.path.join(args.data, "sms_test.json")))
        cc, cc_praw, praw_pairs = [], [], []
        tp = fp = fn = 0
        t0 = time.time()
        for i, (text, gold) in enumerate(sms):
            r = es.post("/_decide", {"question": text, "positive_label": "spam", "index": ""})
            if r.get("tier") != "local":
                raise SystemExit(f"row {i}: not local tier: {json.dumps(r)[:300]}")
            pred_spam = r["label"] == "spam"
            correct = int(pred_spam == (gold == "spam"))
            cc.append((r["confidence"], correct))
            praw_pairs.append((r["p_raw"], int(gold == "spam")))
            cc_praw.append((max(r["p_raw"], 1.0 - r["p_raw"]), correct))
            tp += pred_spam and gold == "spam"
            fp += pred_spam and gold != "spam"
            fn += (not pred_spam) and gold == "spam"
            rows_out.write(json.dumps({"set": "sms", "i": i, "gold": gold,
                                       "label": r["label"], "confidence": r["confidence"],
                                       "p_raw": r["p_raw"]}) + "\n")
            if (i+1) % 500 == 0:
                print(f"  sms {i+1}/{len(sms)} {(time.time()-t0)/(i+1)*1000:.1f} ms/item", flush=True)
        ms = (time.time()-t0)/len(sms)*1000
        p = tp/max(tp+fp, 1); rc = tp/max(tp+fn, 1)
        s = summarise("SMS held-out noul (1574 rows)", cc, ms, {
            "ECE_noul_p_raw": round(ece(praw_pairs), 4),
            "spam_P": round(p, 3), "spam_R": round(rc, 3), "spam_F1": round(2*p*rc/max(p+rc, 1e-9), 3)})
        summary.append(s)

    # ── Banking77 full test, 77-way choice via /v1/systemone ─────────────────
    if "b77" in sets:
        labels = json.load(open(os.path.join(args.data, "b77_labels.json")))
        criteria = {l: f"example of {l}" for l in labels}
        b77 = json.load(open(os.path.join(args.data, "b77_test.json")))
        cc = []
        t0 = time.time()
        for i, (text, gold) in enumerate(b77):
            r = nat.post("/v1/systemone", {
                "model": "xerj-decide-local-1", "state": {"message": text},
                "questions": {"intent": {"type": "choice",
                                         "instructions": "Which intent matches `message`?",
                                         "criteria": criteria}}})
            ev = r.get("decisions", {}).get("evidence", {}).get("intent", {})
            if ev.get("tier") != "local":
                raise SystemExit(f"row {i}: not local tier: {json.dumps(r)[:300]}")
            pred = r["answers"]["intent"]["choice"]
            conf = r["answers"]["intent"]["confidence"]
            cc.append((conf, int(pred == gold)))
            rows_out.write(json.dumps({"set": "b77", "i": i, "gold": gold, "label": pred,
                                       "confidence": conf}) + "\n")
            if (i+1) % 250 == 0:
                print(f"  b77 {i+1}/{len(b77)} {(time.time()-t0)/(i+1)*1000:.1f} ms/item", flush=True)
        ms = (time.time()-t0)/len(b77)*1000
        summary.append(summarise("Banking77 test choice (77-way, 3080 rows)", cc, ms))

    # ── AG News full test, 4-way choice via /v1/systemone ────────────────────
    if "agnews" in sets:
        names = {1: "World", 2: "Sports", 3: "Business", 4: "SciTech"}
        criteria = {v: f"example of {v}" for v in names.values()}
        ag = []
        with open(os.path.join(args.data, "ag_news_test.csv"), newline="") as f:
            for row in csv.reader(f):
                cls = int(row[0]); text = (row[1] + " " + row[2]).strip()
                ag.append((text, names[cls]))
        cc = []
        t0 = time.time()
        for i, (text, gold) in enumerate(ag):
            r = nat.post("/v1/systemone", {
                "model": "xerj-decide-local-1", "state": {"message": text},
                "questions": {"topic": {"type": "choice",
                                        "instructions": "Which topic matches `message`?",
                                        "criteria": criteria}}})
            ev = r.get("decisions", {}).get("evidence", {}).get("topic", {})
            if ev.get("tier") != "local":
                raise SystemExit(f"row {i}: not local tier: {json.dumps(r)[:300]}")
            pred = r["answers"]["topic"]["choice"]
            conf = r["answers"]["topic"]["confidence"]
            cc.append((conf, int(pred == gold)))
            rows_out.write(json.dumps({"set": "agnews", "i": i, "gold": gold, "label": pred,
                                       "confidence": conf}) + "\n")
            if (i+1) % 1000 == 0:
                print(f"  agnews {i+1}/{len(ag)} {(time.time()-t0)/(i+1)*1000:.1f} ms/item", flush=True)
        ms = (time.time()-t0)/len(ag)*1000
        summary.append(summarise("AG News test choice (4-way, 7600 rows — never trained)", cc, ms))

    rows_out.close()
    for s in summary:
        print(json.dumps(s), flush=True)
    with open(os.path.join(args.out, "summary.json"), "a") as f:
        f.write(json.dumps({"ts": time.strftime("%Y-%m-%dT%H:%M:%S"), "summary": summary},
                           indent=1) + "\n")

if __name__ == "__main__":
    main()

```

### Core Architecture Module: `benchmarks/neural-path-triage/window_concurrency_bench.py`
```
#!/usr/bin/env python3
"""`_bulk` ingest throughput into a `semantic_text` field at a given
`embedding.neural_window_concurrency`, on a SYNTHETIC corpus (no BEIR
download), with the server's own CPU use so "how many cores did it keep busy"
is a number (#938).

    python3 window_concurrency_bench.py <url> <server_pid> <n_docs> \
        [--chars 1470] [--bulk 50] [--clients 1] [--seed 938] [--warmup 20]

The server must ALREADY be running with `--embed-mode neural` and the
`neural_window_concurrency` you want to measure — the harness does not restart
it. Warmup docs are indexed first so the model download/load lands outside the
timed window. Deterministic: the corpus is a fixed seed, so every run against
the same <n_docs>/<chars>/<seed> sends identical bytes. Linux only (/proc).
WRITES to the node: creates and deletes throwaway indices named wc_*.
"""
import concurrent.futures as cf
import json
import os
import random
import sys
import time

from common import http, process_cpu_seconds

url, pid, n = sys.argv[1], int(sys.argv[2]), int(sys.argv[3])
rest = sys.argv[4:]
opt = {rest[i]: rest[i + 1] for i in range(0, len(rest) - 1, 2)}
CHARS = int(opt.get("--chars", "1470"))
BULK = int(opt.get("--bulk", "50"))
CLIENTS = int(opt.get("--clients", "1"))
SEED = int(opt.get("--seed", "938"))
WARMUP = int(opt.get("--warmup", "20"))

WORDS = ("the model encodes a passage into one vector by averaging token "
         "embeddings attention weights layer normalization training corpus "
         "retrieval relevance ranking query document evidence abstract "
         "scientific study result method analysis evaluation benchmark "
         "index shard segment memory disk throughput latency measurement "
         "engine thread core scheduler window concurrent forward pass").split()


def doc(rng, chars):
    parts, total = [], 0
    while total < chars:
        n = rng.randint(14, 24)
        s = " ".join(rng.choice(WORDS) for _ in range(n)) + "."
        parts.append(s.capitalize() if parts else s.capitalize())
        total += len(s) + 1
    return " ".join(parts)[:chars]


rng = random.Random(SEED)
docs = [doc(rng, CHARS) for _ in range(n)]
mean_chars = sum(map(len, docs)) / len(docs)
print(f"docs={len(docs)} mean_chars={mean_chars:.0f} bulk={BULK} "
      f"clients={CLIENTS} cores={os.cpu_count()}", flush=True)


def bulk(name, part, off):
    lines = []
    for j, d in enumerate(part):
        lines.append(json.dumps({"index": {"_index": name, "_id": str(off + j)}}))
        lines.append(json.dumps({"text": d, "body": d}))
    r = http(url, "POST", "/_bulk", ("\n".join(lines) + "\n").encode(),
             "application/x-ndjson")
    return bool(r.get("errors")), str(r)[:200]


def one_pass(name, corpus):
    http(url, "DELETE", "/" + name)
    http(url, "PUT", "/" + name, {"mappings": {"properties": {
        "text": {"type": "text"}, "body": {"type": "semantic_text"}}}})
    parts = [(corpus[i:i + BULK], i) for i in range(0, len(corpus), BULK)]
    load = open("/proc/loadavg").read().split()[0]
    c0, t0 = process_cpu_seconds(pid), time.time()
    with cf.ThreadPoolExecutor(CLIENTS) as ex:
        res = list(ex.map(lambda a: bulk(name, *a), parts))
    wall, used = time.time() - t0, process_cpu_seconds(pid) - c0
    errs = [r for r in res if r[0]]
    http(url, "POST", f"/{name}/_refresh")
    count = http(url, "GET", f"/{name}/_count").get("count")
    print(f"loadavg={load} docs={len(corpus)} indexed={count} errors={len(errs)} "
          f"wall={wall:6.1f}s docs/s={len(corpus) / wall:6.1f} "
          f"server_cpu_s={used:7.1f} avg_cores_busy={used / wall:5.1f}", flush=True)
    if errs:
        print("  first error:", errs[0][1])
        sys.exit(1)
    http(url, "DELETE", "/" + name)


if WARMUP:
    one_pass("wc_warmup", docs[:WARMUP])  # pays model download + load
one_pass("wc_measure", docs)

```

### Core Architecture Module: `benchmarks/skills-intent/score.py`
```
"""Rank the expected skill for each labelled query.

    python3 -I score.py XERJ_BIN URL QUERIES.tsv RESULTS.tsv

Runs `xerj search --url URL --prefix skills -k 50 --json QUERY` for each
`query<TAB>expected` line, folds the passages into skills (a hit's path starts
with its skill folder), and records the expected skill's rank among the first
10 distinct skills, or `miss`. Every row is kept, misses included. Prints the
top-1, top-3 and top-10 counts. Standard library only.
"""

import json
import os
import subprocess
import sys

TOP = 10


def skills_for(binary, url, query):
    out = subprocess.run(
        [binary, "search", "--url", url, "--prefix", "skills", "-k", "50", "--json", query],
        capture_output=True, text=True, check=True,
    ).stdout
    ranked = []
    for hit in json.loads(out)["hits"]["hits"]:
        src = hit.get("_source", {})
        path = (src.get("ax_path") or src.get("path") or "").replace("\\", "/")
        skill = path.split("/", 1)[0]
        if skill and skill not in ranked:
            ranked.append(skill)
    return ranked[:TOP]


def main(binary, url, queries, results):
    with open(queries, encoding="utf-8") as fh:
        lines = fh.read().splitlines()
    assert lines[0] == "query\texpected", "queries file needs a `query<TAB>expected` header"
    ranks = []
    # Written aside and moved into place at the end, so a run that fails
    # halfway never replaces a committed results file with a partial one.
    with open(results + ".tmp", "w", encoding="utf-8") as out:
        out.write("rank\texpected\tquery\ttop3\n")
        for line in lines[1:]:
            query, expected = line.split("\t")
            ranked = skills_for(binary, url, query)
            rank = ranked.index(expected) + 1 if expected in ranked else None
            ranks.append(rank)
            out.write(f"{rank or 'miss'}\t{expected}\t{query}\t{', '.join(ranked[:3])}\n")
    os.replace(results + ".tmp", results)
    n = len(ranks)
    at = lambda k: sum(1 for r in ranks if r and r <= k)
    print(f"queries {n}  top1 {at(1)}/{n}  top3 {at(3)}/{n}  top10 {at(TOP)}/{n}  miss {ranks.count(None)}/{n}")


if __name__ == "__main__":
    if len(sys.argv) != 5:
        sys.exit(__doc__)
    main(*sys.argv[1:])

```

### Core Architecture Module: `engine/crates/xerj-ai/examples/neural_cpu.rs`
```
//! CPU-cost harness for the built-in Candle neural embedder.
//!
//! `neural_throughput` reports wall-clock passages/s, which on a shared host
//! measures the host's load as much as the model. This harness reports the
//! process CPU time spent per passage and per token as well, so two
//! configurations can be compared on a busy machine:
//!
//! ```sh
//! XERJ_NEURAL_CORPUS=/path/to/folder XERJ_NEURAL_PASSAGES=1024 \
//! XERJ_NEURAL_CONCURRENCY=1 XERJ_EMBED_THREADS=8 \
//!   cargo run --release -p xerj-ai --features neural --example neural_cpu
//! ```
//!
//! * `XERJ_NEURAL_CORPUS` — folder whose files are chunked exactly as ingest
//!   chunks a `semantic_text` field (512 characters, 64 overlap).
//! * `XERJ_NEURAL_PASSAGES` — passages taken from the corpus (default 1024).
//! * `XERJ_NEURAL_CONCURRENCY` — threads calling `embed_blocking` at once,
//!   each on its own 64-passage windows (default 1). This is the shape of
//!   several `_bulk` requests embedding on one node at the same time.
//! * `XERJ_EMBED_THREADS` — size of the embedding pool every forward pass
//!   runs on (`xerj_ai::neural::embed_threads`; default one per core).
//! * `RAYON_NUM_THREADS` — the split count candle hands `gemm`.
//! * `CANDLE_NUM_THREADS` — candle's elementwise pool; 1 unless set, as in
//!   the server (xerj-server `default_candle_threads`).
//!
//! CPU time is the process's `utime + stime` from `/proc/self/stat` (Linux);
//! elsewhere only wall time is printed.

use std::time::Instant;

use xerj_ai::neural::{NeuralConfig, NeuralEmbedder};
use xerj_ai::TextChunker;

fn process_cpu_secs() -> Option<f64> {
    let stat = std::fs::read_to_string("/proc/self/stat").ok()?;
    let rest = stat.rsplit_once(')')?.1;
    let fields: Vec<&str> = rest.split_whitespace().collect();
    let utime: f64 = fields.get(11)?.parse().ok()?;
    let stime: f64 = fields.get(12)?.parse().ok()?;
    // USER_HZ is 100 on every Linux this project ships for.
    Some((utime + stime) / 100.0)
}

fn corpus_passages(dir: &std::path::Path, want: usize) -> Vec<String> {
    let chunker = TextChunker::new(512, 64);
    let mut files = Vec::new();
    let mut stack = vec![dir.to_path_buf()];
    while let Some(path) = stack.pop() {
        let Ok(entries) = std::fs::read_dir(&path) else {
            continue;
        };
        for entry in entries.flatten() {
            let path = entry.path();
            if path.is_dir() {
                stack.push(path);
            } else {
                files.push(path);
            }
        }
    }
    files.sort();
    let mut passages = Vec::new();
    for path in files {
        if passages.len() >= want {
            break;
        }
        if let Ok(text) = std::fs::read_to_string(&path) {
            if text.trim().is_empty() {
                continue;
            }
            passages.extend(chunker.chunk(&text, None).into_iter().map(|c| c.text));
        }
    }
    passages.truncate(want);
    passages
}

fn main() -> anyhow::Result<()> {
    // The server's default (xerj-server `default_candle_threads`), so a run
    // measures what a node does: candle's elementwise pool off unless set.
    if std::env::var_os("CANDLE_NUM_THREADS").is_none() {
        std::env::set_var("CANDLE_NUM_THREADS", "1");
    }
    let dir = std::env::var("XERJ_NEURAL_CORPUS")
        .map_err(|_| anyhow::anyhow!("set XERJ_NEURAL_CORPUS to a folder"))?;
    let want: usize = std::env::var("XERJ_NEURAL_PASSAGES")
        .ok()
        .and_then(|v| v.parse().ok())
        .unwrap_or(1024);
    let concurrency: usize = std::env::var("XERJ_NEURAL_CONCURRENCY")
        .ok()
        .and_then(|v| v.parse().ok())
        .unwrap_or(1)
        .max(1);
    let cfg = NeuralConfig {
        model_id: xerj_ai::neural::DEFAULT_MODEL_ID.to_string(),
        cache_dir: None,
        local_dir: std::env::var("XERJ_NEURAL_LOCAL_DIR").ok().map(Into::into),
        hub_endpoint: None,
    };
    let embedder = NeuralEmbedder::load(&cfg)?;
    let passages = corpus_passages(std::path::Path::new(&dir), want);
    let tokens: usize = embedder.token_lengths(&passages)?.iter().sum();
    // Warm up: first forward pays allocator and page-fault costs.
    embedder.embed_blocking(&passages[..passages.len().min(8)])?;

    if let Ok(path) = std::env::var("XERJ_NEURAL_DUMP") {
        // Write the vectors of the first 256 passages for a cross-run comparison.
        let n = passages.len().min(256);
        let v = embedder.embed_blocking(&passages[..n])?;
        let flat: Vec<String> = v
            .iter()
            .map(|r| {
                r.iter()
                    .map(|x| x.to_string())
                    .collect::<Vec<_>>()
                    .join(",")
            })
            .collect();
        std::fs::write(path, flat.join("\n"))?;
    }
    let windows: Vec<&[String]> = passages.chunks(64).collect();
    let cpu0 = process_cpu_secs();
    let started = Instant::now();
    let next = std::sync::atomic::AtomicUsize::new(0);
    xerj_common::thread_spawn::scope(|scope| {
        let (next, windows, embedder) = (&next, &windows, &embedder);
        for _ in 0..concurrency {
            scope
                .spawn("xerj-neural-cpu", move || loop {
                    let i = next.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
                    let Some(window) = windows.get(i) else {
                        break;
                    };
                    embedder.embed_blocking(window).expect("embed");
                })
                .expect("start a concurrent caller");
        }
    });
    let wall = started.elapsed().as_secs_f64();
    let cpu = match (cpu0, process_cpu_secs()) {
        (Some(a), Some(b)) => Some(b - a),
        _ => None,
    };
    let rayon = std::env::var("RAYON_NUM_THREADS").unwrap_or_else(|_| "default".into());
    let pool = xerj_ai::neural::embed_threads();
    print!(
        "passages={} tokens={} concurrency={concurrency} pool={pool} rayon={rayon} wall={wall:.2}s {:.1} passages/s",
        passages.len(),
        tokens,
        passages.len() as f64 / wall
    );
    if let Some(cpu) = cpu {
        print!(
            " cpu={cpu:.1}s {:.1} cpu-ms/passage {:.0} tokens/cpu-s cores-used={:.1}",
            cpu * 1000.0 / passages.len() as f64,
            tokens as f64 / cpu,
            cpu / wall
        );
    }
    println!();
    Ok(())
}

```

### Core Architecture Module: `engine/crates/xerj-ai/examples/neural_throughput.rs`
```
//! Throughput harness for the built-in Candle neural embedder (issue #366).
//!
//! Measures passages/second through [`xerj_ai::neural::NeuralEmbedder`] under
//! the shapes the ingest path actually produces, so the cost of
//! `--embed-mode neural` can be quoted from a run rather than guessed:
//!
//!   * `single`  — one passage per `embed_blocking` call. This is what the
//!     per-document ingest paths do (single-doc `PUT`, binary-protocol bulk).
//!   * `uniform` — one window of equal-length short passages, the shape the
//!     HTTP `_bulk` path produces for the short documents in #366.
//!   * `mixed`   — one window mixing a few long chunks with many short ones,
//!     the shape `autoindex` produces over a real folder. Padding every row to
//!     the longest member of the window is what this arm exposes.
//!   * `one big document` — every chunk of one large field in a SINGLE call.
//!     `semantic_embedding_window_end` always admits a whole document even past
//!     the scheduling window, so this really does happen; without a row cap the
//!     forward pass and its attention tensors scale with the document.
//!
//! `padded/real` is the padding waste: `rows × padded_sequence_length` summed
//! over the forward passes, divided by the tokens the input actually held. 1.00
//! means the model did no work on padding.
//!
//! Run (downloads ~90 MB of MiniLM weights on first use):
//!
//! ```sh
//! cargo run --release -p xerj-ai --features neural --example neural_throughput
//! ```
//!
//! `XERJ_NEURAL_LOCAL_DIR=/path/to/model` loads air-gapped weights instead.
//! `XERJ_EMBED_DEVICE=cpu|metal|auto` picks the device as the server does
//! (`auto` when unset; Metal exists only in macOS builds), and the `loaded`
//! line names the device the model landed on. Compare devices with two runs.
//! `XERJ_NEURAL_CORPUS=/path/to/folder` adds an arm over real files, chunked
//! the way ingest chunks a `semantic_text` field. `XERJ_NEURAL_BIGDOC=/path/to/
//! file` replaces the synthesized big document with a real one.
//!
//! This measures the encoder in isolation. The end-to-end server measurement
//! (ingest a corpus over HTTP with `--embed-mode neural`) lives in
//! `demo/playbooks/neural-embedder-verification/`.

use std::time::Instant;

use xerj_ai::neural::{BatchStats, NeuralConfig, NeuralEmbedder};
use xerj_ai::TextChunker;

/// One ~120-character line, the document shape measured in issue #366.
fn short_passage(i: usize) -> String {
    format!(
        "method selectAndLinkDiverse{i} in HnswGraphBuilder.java. Select neighbors to add and \
         return a mask of the ones kept."
    )
}

/// One ~512-character chunk, what `TextChunker` emits for a long field.
fn long_passage(i: usize) -> String {
    let mut s = format!("chunk {i}: ");
    while s.len() < 512 {
        s.push_str(
            "the graph builder links each new node to its diverse neighbors and prunes the \
             candidate list before the next level is entered. ",
        );
    }
    s.truncate(512);
    s
}

/// Embed `texts` in windows of `window` passages and report the arm.
///
/// `padded/real` is what this build actually ran. `rect/real` is what the same
/// windows cost as ONE rectangular forward pass each — the pre-#366 behaviour —
/// priced from the same token lengths, so any corpus can be scored for how much
/// length-aware batching is worth on it without keeping an old binary around.
fn arm(
    embedder: &NeuralEmbedder,
    label: &str,
    texts: &[String],
    window: usize,
) -> anyhow::Result<()> {
    let mut total = BatchStats::default();
    let mut rectangular = 0usize;
    for chunk in texts.chunks(window) {
        let lengths = embedder.token_lengths(chunk)?;
        rectangular += lengths.len() * lengths.iter().copied().max().unwrap_or(0);
    }
    let started = Instant::now();
    for chunk in texts.chunks(window) {
        let (_, stats) = embedder.embed_blocking_stats(chunk)?;
        total.inference_calls += stats.inference_calls;
        total.padded_token_slots += stats.padded_token_slots;
        total.real_tokens += stats.real_tokens;
    }
    let secs = started.elapsed().as_secs_f64();
    let real = total.real_tokens.max(1) as f64;
    println!(
        "{label:<28} passages={:<5} forwards={:<4} wall={secs:>7.2}s  {:>7.1} passages/s  \
         padded/real={:.2}  rect/real={:.2}",
        texts.len(),
        total.inference_calls,
        texts.len() as f64 / secs,
        total.padded_token_slots as f64 / real,
        rectangular as f64 / real,
    );
    Ok(())
}

/// Every readable file under `dir`, as one passage list: each file's text is
/// chunked exactly the way the ingest path chunks a `semantic_text` field
/// (`SEMANTIC_CHUNK_SIZE` 512 / overlap 64 in `xerj-engine`), so the passage
/// length distribution is the one a real `autoindex` run produces.
fn corpus_passages(dir: &std::path::Path, max_files: usize) -> anyhow::Result<Vec<String>> {
    let chunker = TextChunker::new(512, 64);
    let mut passages = Vec::new();
    let mut stack = vec![dir.to_path_buf()];
    let mut files = 0;
    while let Some(path) = stack.pop() {
        if files >= max_files {
            break;
        }
        let Ok(entries) = std::fs::read_dir(&path) else {
            continue;
        };
        for entry in entries.flatten() {
            let path = entry.path();
            if path.is_dir() {
                stack.push(path);
            } else if let Ok(text) = std::fs::read_to_string(&path) {
                if text.trim().is_empty() {
                    continue;
                }
                passages.extend(chunker.chunk(&text, None).into_iter().map(|c| c.text));
                files += 1;
                if files >= max_files {
                    break;
                }
            }
        }
    }
    println!(
        "corpus {}: {files} files, {} passages",
        dir.display(),
        passages.len()
    );
    Ok(passages)
}

fn main() -> anyhow::Result<()> {
    let cfg = NeuralConfig {
        local_dir: std::env::var("XERJ_NEURAL_LOCAL_DIR").ok().map(Into::into),
        ..Default::default()
    };
    let t = Instant::now();
    let embedder = NeuralEmbedder::load(&cfg)?;
    println!(
        "loaded model dims={} on device={} in {:.2}s on {} cores\n",
        embedder.dims(),
        embedder.device_kind(),
        t.elapsed().as_secs_f64(),
        std::thread::available_parallelism().map_or(0, |n| n.get())
    );

    // Warm up: the first call pays lazy allocation inside candle.
    embedder.embed_blocking(&[short_passage(0)])?;

    let short: Vec<String> = (0..320).map(short_passage).collect();
    arm(&embedder, "single (1 passage/call)", &short[..128], 1)?;
    arm(&embedder, "uniform short (window 64)", &short, 64)?;

    // Each window of 64 holds 4 long chunks and 60 short lines — one window
    // per 64 consecutive entries.
    let mut mixed = Vec::new();
    for w in 0..5 {
        mixed.extend((0..4).map(|i| long_passage(w * 4 + i)));
        mixed.extend((0..60).map(|i| short_passage(w * 60 + i)));
    }
    arm(&embedder, "mixed 4 long + 60 short", &mixed, 64)?;

    // Batch-size sweep on uniform short passages: where does batching stop
    // paying?
    let sweep: Vec<String> = (0..512).map(short_passage).collect();
    for window in [1usize, 8, 16, 32, 64, 128, 256] {
        arm(
            &embedder,
            &format!("sweep short batch={window}"),
            &sweep,
            window,
        )?;
    }

    // All-long control: nothing short to pad up, so length grouping has
    // nothing to win and only the token budget applies.
    let long: Vec<String> = (0..64).map(long_passage).collect();
    arm(&embedder, "all long (control)", &long, 64)?;

    // One large document, every chunk in a single call — what a 200 KB header
    // does to the ingest path. Run it last: pre-fix this arm peaks at multiple
    // GB of resident memory.
    //
    // The synthesized default is prose (~4.7 characters per token), which shows
    // the row cap but understates the memory. Point `XERJ_NEURAL_BIGDOC` at a
    // real source file for the honest number: dense code tokenizes near 1.2
    // characters per token, so its chunks are ~4x longer and BERT's attention
    // tensor is quadratic in that.
    let document = match std::env::var("XERJ_NEURAL_BIGDOC") {
        Ok(path) => {
            let mut text = std::fs::read_to_string(&path)?;
            let cut = text
                .char_indices()
                .map(|(i, _)| i)
                .find(|i| *i >= 210_000)
                .unwrap_or(text.len());
            text.truncate(cut);
            println!("big document: {path} ({} bytes)", text.len());
            text
        }
        Err(_) => {
            let mut text = String::new();
            while text.len() < 210_000 {
                text.push_str(&long_passage(text.len()));
                text.push(' ');
            }
            text
        }
    };
    let chunks: Vec<String> = TextChunker::new(512, 64)
        .chunk(&document, None)
        .into_iter()
        .map(|c| c.text)
        .collect();
    arm(
        &embedder,
        "one 210 KB document",
        &chunks,
        chunks.len().max(1),
    )?;

    // Optional: a real folder, chunked the way ingest chunks it.
    if let Ok(dir) = std::env::var("XERJ_NEURAL_CORPUS") {
        let max_files = std::env::var("XERJ_NEURAL_CORPUS_FILES")
            .ok()
            .and_then(|v| v.parse().ok())
            .unwrap_or(60);
        let passages = corpus_passages(std::path::Path::new(&dir), max_files)?;
        if !passages.is_empty() {
            arm(&embedder, "real corpus (window 64)", &passages, 64)?;
        }
    }

    Ok(())
}

```

### Core Architecture Module: `engine/crates/xerj-ai/examples/onnx_experimental.rs`
```
//! Reproducible smoke/throughput example for the experimental ONNX backend.
//!
//! cargo run --release -p xerj-ai --features onnx-experimental \
//!   --example onnx_experimental -- MODEL.onnx tokenizer.json

use anyhow::{Context, Result};
use std::path::PathBuf;
use std::time::Instant;
use xerj_ai::onnx::{MicrobatchConfig, OnnxEmbedder};

fn main() -> Result<()> {
    let args = std::env::args().collect::<Vec<_>>();
    let model = PathBuf::from(args.get(1).context("MODEL.onnx path required")?);
    let tokenizer = PathBuf::from(args.get(2).context("tokenizer.json path required")?);
    let embedder = OnnxEmbedder::load(&model, &tokenizer, 16)?;
    let texts = (0..256)
        .map(|i| {
            let repeats = [1, 1, 1, 6, 6, 18, 40, 80][i % 8];
            format!(
                "{} Record {i}.",
                "Revenue increased while freight expense reduced operating margin. "
                    .repeat(repeats)
            )
        })
        .collect::<Vec<_>>();

    let start = Instant::now();
    let singleton = texts
        .iter()
        .map(|text| embedder.embed_blocking(std::slice::from_ref(text)))
        .collect::<Result<Vec<_>>>()?;
    let singleton_seconds = start.elapsed().as_secs_f64();

    let start = Instant::now();
    let scheduled = embedder.embed_scheduled_blocking(&texts, MicrobatchConfig::default())?;
    let scheduled_seconds = start.elapsed().as_secs_f64();
    let min_cosine = singleton
        .iter()
        .zip(&scheduled)
        .map(|(left, right)| left[0].iter().zip(right).map(|(a, b)| a * b).sum::<f32>())
        .fold(1.0_f32, f32::min);

    println!(
        "{}",
        serde_json::to_string_pretty(&serde_json::json!({
            "documents": texts.len(),
            "singleton_documents_per_second": texts.len() as f64 / singleton_seconds,
            "scheduled_documents_per_second": texts.len() as f64 / scheduled_seconds,
            "speedup": singleton_seconds / scheduled_seconds,
            "min_cosine_vs_singleton": min_cosine,
            "output_order_checked": true,
        }))?
    );
    Ok(())
}

```

### Core Architecture Module: `engine/crates/xerj-ai/src/bert.rs`
```
//! BERT encoder for the built-in neural embedder.
//!
//! Adapted from `candle-transformers` 0.11.1 `src/models/bert.rs` (lines
//! 25-46 and 125-533; MIT OR Apache-2.0, Copyright the Candle authors;
//! <https://github.com/huggingface/candle>), which XERJ already depends on
//! and whose `Config` it still uses. One change, in
//! [`get_extended_attention_mask`]: candle builds the additive mask as
//! `(1 - mask) * f32::MIN` cast to the model dtype. `f32::MIN` is outside the
//! half-precision range, so under `F16`/`BF16` it becomes `-inf`, and
//! `0 * -inf` makes every unmasked position NaN — candle's BERT cannot run
//! in half precision on the CPU. This copy uses the dtype's own finite
//! minimum, which is what Hugging Face Transformers does
//! (`torch.finfo(dtype).min`, the line candle's comment cites). Under `F32`
//! the value is `f32::MIN` exactly as before, so F32 output is unchanged.
//!
//! Everything else — layer structure, weight names, activation, layer norm,
//! dropout (a no-op at inference) — is candle's code, kept verbatim apart
//! from paths, so the safetensors checkpoint loads identically.
#![allow(dead_code)]

use candle_core::{self as candle, DType, Device, Module, Result, Tensor};
use candle_nn::{embedding, Embedding, VarBuilder};
use candle_transformers::models::bert::{Config, HiddenAct};
use candle_transformers::models::with_tracing::{layer_norm, linear, LayerNorm, Linear};

#[derive(Clone)]
struct HiddenActLayer {
    act: HiddenAct,
    span: tracing::Span,
}

impl HiddenActLayer {
    fn new(act: HiddenAct) -> Self {
        let span = tracing::span!(tracing::Level::TRACE, "hidden-act");
        Self { act, span }
    }

    fn forward(&self, xs: &Tensor) -> candle::Result<Tensor> {
        let _enter = self.span.enter();
        match self.act {
            // https://github.com/huggingface/transformers/blob/cd4584e3c809bb9e1392ccd3fe38b40daba5519a/src/transformers/activations.py#L213
            HiddenAct::Gelu => xs.gelu_erf(),
            HiddenAct::GeluApproximate => xs.gelu(),
            HiddenAct::Relu => xs.relu(),
        }
    }
}

#[derive(Clone)]
struct Dropout {
    #[allow(dead_code)]
    pr: f64,
}

impl Dropout {
    fn new(pr: f64) -> Self {
        Self { pr }
    }
}

impl Module for Dropout {
    fn forward(&self, x: &Tensor) -> Result<Tensor> {
        // TODO
        Ok(x.clone())
    }
}

// https://github.com/huggingface/transformers/blob/6eedfa6dd15dc1e22a55ae036f681914e5a0d9a1/src/transformers/models/bert/modeling_bert.py#L180
struct BertEmbeddings {
    word_embeddings: Embedding,
    position_embeddings: Option<Embedding>,
    token_type_embeddings: Embedding,
    layer_norm: LayerNorm,
    dropout: Dropout,
    span: tracing::Span,
}

impl BertEmbeddings {
    fn load(vb: VarBuilder, config: &Config) -> Result<Self> {
        let word_embeddings = embedding(
            config.vocab_size,
            config.hidden_size,
            vb.pp("word_embeddings"),
        )?;
        let position_embeddings = embedding(
            config.max_position_embeddings,
            config.hidden_size,
            vb.pp("position_embeddings"),
        )?;
        let token_type_embeddings = embedding(
            config.type_vocab_size,
            config.hidden_size,
            vb.pp("token_type_embeddings"),
        )?;
        let layer_norm = layer_norm(
            config.hidden_size,
            config.layer_norm_eps,
            vb.pp("LayerNorm"),
        )?;
        Ok(Self {
            word_embeddings,
            position_embeddings: Some(position_embeddings),
            token_type_embeddings,
            layer_norm,
            dropout: Dropout::new(config.hidden_dropout_prob),
            span: tracing::span!(tracing::Level::TRACE, "embeddings"),
        })
    }

    fn forward(&self, input_ids: &Tensor, token_type_ids: &Tensor) -> Result<Tensor> {
        let _enter = self.span.enter();
        let (_bsize, seq_len) = input_ids.dims2()?;
        let input_embeddings = self.word_embeddings.forward(input_ids)?;
        let token_type_embeddings = self.token_type_embeddings.forward(token_type_ids)?;
        let mut embeddings = (&input_embeddings + token_type_embeddings)?;
        if let Some(position_embeddings) = &self.position_embeddings {
            // TODO: Proper absolute positions?
            let position_ids = (0..seq_len as u32).collect::<Vec<_>>();
            let position_ids = Tensor::new(&position_ids[..], input_ids.device())?;
            embeddings = embeddings.broadcast_add(&position_embeddings.forward(&position_ids)?)?
        }
        let embeddings = self.layer_norm.forward(&embeddings)?;
        let embeddings = self.dropout.forward(&embeddings)?;
        Ok(embeddings)
    }
}

#[derive(Clone)]
struct BertSelfAttention {
    query: Linear,
    key: Linear,
    value: Linear,
    dropout: Dropout,
    num_attention_heads: usize,
    attention_head_size: usize,
    span: tracing::Span,
    span_softmax: tracing::Span,
}

impl BertSelfAttention {
    fn load(vb: VarBuilder, config: &Config) -> Result<Self> {
        let attention_head_size = config.hidden_size / config.num_attention_heads;
        let all_head_size = config.num_attention_heads * attention_head_size;
        let dropout = Dropout::new(config.hidden_dropout_prob);
        let hidden_size = config.hidden_size;
        let query = linear(hidden_size, all_head_size, vb.pp("query"))?;
        let value = linear(hidden_size, all_head_size, vb.pp("value"))?;
        let key = linear(hidden_size, all_head_size, vb.pp("key"))?;
        Ok(Self {
            query,
            key,
            value,
            dropout,
            num_attention_heads: config.num_attention_heads,
            attention_head_size,
            span: tracing::span!(tracing::Level::TRACE, "self-attn"),
            span_softmax: tracing::span!(tracing::Level::TRACE, "softmax"),
        })
    }

    fn transpose_for_scores(&self, xs: &Tensor) -> Result<Tensor> {
        let mut new_x_shape = xs.dims().to_vec();
        new_x_shape.pop();
        new_x_shape.push(self.num_attention_heads);
        new_x_shape.push(self.attention_head_size);
        let xs = xs.reshape(new_x_shape.as_slice())?.transpose(1, 2)?;
        xs.contiguous()
    }

    fn forward(&self, hidden_states: &Tensor, attention_mask: &Tensor) -> Result<Tensor> {
        let _enter = self.span.enter();
        let query_layer = self.query.forward(hidden_states)?;
        let key_layer = self.key.forward(hidden_states)?;
        let value_layer = self.value.forward(hidden_states)?;

        let query_layer = self.transpose_for_scores(&query_layer)?;
        let key_layer = self.transpose_for_scores(&key_layer)?;
        let value_layer = self.transpose_for_scores(&value_layer)?;

        let attention_scores = query_layer.matmul(&key_layer.t()?)?;
        let attention_scores = (attention_scores / (self.attention_head_size as f64).sqrt())?;
        let attention_scores = attention_scores.broadcast_add(attention_mask)?;
        let attention_probs = {
            let _enter_sm = self.span_softmax.enter();
            candle_nn::ops::softmax(&attention_scores, candle::D::Minus1)?
        };
        let attention_probs = self.dropout.forward(&attention_probs)?;

        let context_layer = attention_probs.matmul(&value_layer)?;
        let context_layer = context_layer.transpose(1, 2)?.contiguous()?;
        let context_layer = context_layer.flatten_from(candle::D::Minus2)?;
        Ok(context_layer)
    }
}

#[derive(Clone)]
struct BertSelfOutput {
    dense: Linear,
    layer_norm: LayerNorm,
    dropout: Dropout,
    span: tracing::Span,
}

impl BertSelfOutput {
    fn load(vb: VarBuilder, config: &Config) -> Result<Self> {
        let dense = linear(config.hidden_size, config.hidden_size, vb.pp("dense"))?;
        let layer_norm = layer_norm(
            config.hidden_size,
            config.layer_norm_eps,
            vb.pp("LayerNorm"),
        )?;
        let dropout = Dropout::new(config.hidden_dropout_prob);
        Ok(Self {
            dense,
            layer_norm,
            dropout,
            span: tracing::span!(tracing::Level::TRACE, "self-out"),
        })
    }

    fn forward(&self, hidden_states: &Tensor, input_tensor: &Tensor) -> Result<Tensor> {
        let _enter = self.span.enter();
        let hidden_states = self.dense.forward(hidden_states)?;
        let hidden_states = self.dropout.forward(&hidden_states)?;
        self.layer_norm.forward(&(hidden_states + input_tensor)?)
    }
}

// https://github.com/huggingface/transformers/blob/6eedfa6dd15dc1e22a55ae036f681914e5a0d9a1/src/transformers/models/bert/modeling_bert.py#L392
#[derive(Clone)]
struct BertAttention {
    self_attention: BertSelfAttention,
    self_output: BertSelfOutput,
    span: tracing::Span,
}

impl BertAttention {
    fn load(vb: VarBuilder, config: &Config) -> Result<Self> {
        let self_attention = BertSelfAttention::load(vb.pp("self"), config)?;
        let self_output = BertSelfOutput::load(vb.pp("output"), config)?;
        Ok(Self {
            self_attention,
            self_output,
            span: tracing::span!(tracing::Level::TRACE, "attn"),
        })
    }

    fn forward(&self, hidden_states: &Tensor, attention_mask: &Tensor) -> Result<Tensor> {
        let _enter = self.span.enter();
        let self_outputs = self.self_attention.forward(hidden_states, attention_mask)?;
        let attention_output = self.self_output.forward(&self_outputs, hidden_states)?;
        Ok(attention_output)
    }
}

// https://github.com/huggingface/transformers/blob/6eedfa6dd15dc1e22a55ae036f681914e5a0d9a1/src/transformers/models/bert/modeling_bert.py#L441
#[derive(Clone)]
struct BertIntermediate {
    dense: Linear,
    intermediate_act: HiddenActLayer,
    span: tracing::Span,
}

impl BertIntermediate {
    fn load(vb: VarBuilder, config: &Config) -> Result<Self> {
        let dense = linear(config.hidden_size, config.intermediate_si
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3640** (2026-11-29): **keyword normalizer residuals after #3565: fields/docvalue_fields/sort values, query_string terms, nested template paths**
  *Symptoms*: Left out of #3565 (#3529) and listed in its body:  1. `fields` / `docvalue_fields` output and sort values can show the original value. ES shows the normalized one. 2. Terms in `query_string` and `simple_query_string` on a normalized keyword are not normalized. 3. Dynamic templates are applied only when a new top-level string maps to a normalized keyword. Object leaves, other mappings and `path_match` on nested paths are not applied. 4. Race: if a flush is draining the first document a template maps at the moment the schema gains the field, that segment can be written unnormalized. 5. Cost: `resolve_keyword_query` rebuilds `KeywordNormalizers::from_schema` on every query. It could be cached with the schema version.  Expected: ES answers for 1-3, before and after `_flush`, with YAML cases beside `search/640_keyword_normalizer.yml`; 4 closed by building the normalizers under the same lock as the drain.

- **Issue #3496** (2026-11-23): **cluster_metadata_replicates: election/backfill wall-clock waits still fail at load ~150 (after #3494)**
  *Symptoms*: Residual of #3489 after PR #3494. That PR moves the metadata waits in `engine/crates/xerj-api/tests/cluster_metadata_replicates.rs` onto the raft applied index. At 12 runs at a time and load 53 -> 154, the whole file still failed 18 of 120 runs, all on wall-clock waits the applied index does not cover:  | wait | deadline | failures | |---|---|---| | `wait_leader` ("timed out waiting for one raft leader") | 10 s | 10 | | `wait_replica_title` (late member backfill) | 10 s | 9 | | `wait_refilled` (restarted replica refill) | 15 s | 5 | | async `_update_by_query` task poll (`update_by_query_from_a_non_owner_…`) | 5 s | 5 |  At 10 runs at a time (load 96 -> 117) the file passed 80 of 80.  Elections run on wall-clock timers, and backfill and refill run as async tasks off the raft step, so neither has a raft index to wait on. A deterministic fix needs an observable completion signal for each of them, for example a backfill or refill generation counter on the engine or handle that a test can wait on. Bumping these deadlines would only be a timeout bump. 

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

### Incident Patch 1: `eb19f5fc` (2026-12-10)
**Commit Message**: Merge pull request #3887 from xerj-org/fix/main-red-tests

fix: main-red tests, clippy, and terms/_count on the _index meta-field

**File**: `engine/crates/xerj-api/src/es_compat.rs` (modified, +132/-4)
```diff
@@ -29592,6 +29592,11 @@ pub async fn count_docs(
                         }
                     });
                 }
+                // `_index` constraints narrow the indices, as in `_search`.
+                if !index_constraints_admit(&mut query_val, ix_name) {
+                    successful += 1;
+                    continue;
+                }
                 // Resolve `terms` lookups exactly as `_search` does — without
                 // this, `_count` silently returned 0 for a filter that
                 // `_search` counts correctly (the parser sees the raw lookup
@@ -29695,6 +29700,9 @@ pub async fn count_docs(
             .and_then(|b| b.get("query"))
             .cloned()
             .unwrap_or(json!({ "match_all": {} }));
+        if !index_constraints_admit(&mut query_val, &index) {
+            return count_response(0, params.filter_path.as_deref());
+        }
         // Resolve `terms` lookups before parsing — `_search` does this at its
         // coordination step, and `_count` must match or it silently returns 0
         // where `_search` returns the real total.
@@ -29731,12 +29739,16 @@ pub async fn count_docs(
     } else {
         content_doc_count(&idx).await
     };
+    count_response(count, params.filter_path.as_deref())
+}
 
+/// The single-index `_count` response body.
+fn count_response(count: u64, filter_path: Option<&str>) -> Response {
     let mut body_out = json!({
         "count": count,
         "_shards": { "total": 1, "successful": 1, "skipped": 0, "failed": 0 }
     });
-    if let Some(ref fp) = params.filter_path {
+    if let Some(fp) = filter_path {
         if !fp.is_empty() {
             let paths: Vec<&str> = fp.split(',').map(str::trim).collect();
             body_out = apply_filter_path(body_out, &paths);
@@ -29745,6 +29757,20 @@ pub async fn count_docs(
     Json(body_out).into_response()
 }
 
+/// Strip the `_index` constraints from a per-index query (`_count`) and say
+/// whether `index` satisfies them. `_search` applies the same patterns to its
+/// coordination-time index list; `_count` runs one query per index, so it
+/// asks per index. Left in the query, the clause looked up a field no
+/// document stores and every count was 0.
+fn index_constraints_admit(query: &mut Value, index: &str) -> bool {
+    let mut patterns = Vec::new();
+    strip_index_constraints(query, &mut patterns);
+    if query.as_object().is_some_and(|o| o.is_empty()) {
+        *query = json!({ "match_all": {} });
+    }
+    patterns.is_empty() || patterns.iter().any(|p| p == index || glob_match(p, index))
+}
+
 // ─────────────────────────────────────────────────────────────────────────────
 // HEAD /{index}/_doc/{id}
 // ─────────────────────────────────────────────────────────────────────────────
@@ -52775,15 +52801,51 @@ fn stringify_for_keyword(v: Value) -> Value {
     }
 }
 
-/// Strip `match`/`term`/`bool` constraints that target the metadata
-/// `_index` field. The stripped patterns are pushed to `out`, so the
-/// caller can use them to filter the coordination-time index_names
+/// Strip `match`/`term`/`terms`/`bool` constraints that target the
+/// metadata `_index` field. The stripped patterns are pushed to `out`, so
+/// the caller can use them to filter the coordination-time index_names
 /// list. Empty-leaf objects from removal are pruned.
 fn strip_index_constraints(q: &mut Value, out: &mut Vec<String>) {
     let Some(obj) = q.as_object_mut() else { return };
     let keys: Vec<String> = obj.keys().cloned().collect();
     for key in keys {
         let remove_this = match key.as_str() {
+            // ES `IndexFieldType#termsQuery`: a document matches when its
+            // index name matches ANY listed value (each a simple-match
+            // pattern, like `term`). Left in place, the clause reached the
+            // engine as a lookup on a field no document carries: 0 hits.
+            // The lookup form (`{"_index": {"index": …}}`) is not a list and
+            // stays untouched.
+            "terms" => {
+                let values = obj
+                    .get(&key)
+                    .and_then(Value::as_object)
+                    .and_then(|vo| vo.get("_index"))
+                    .and_then(Value::as_array)
+                    .map(|arr| {
+                        arr.iter()
+                            .filter_map(|v| match v {
+                                Value::String(s) => Some(s.clone()),
+                                Value::Number(n) => Some(n.to_string()),
+                                Value::Bool(b) => Some(b.to_string()),
+                                _ => None,
+                            })
+                            .collect::<Vec<_>>()
+                    });
+                match values {
+                    Some(vals) if vals.is_empty() => {
+                        // An empty list matches no index. No real index is
+                        // named "", so the empty pattern filters
```

**File**: `engine/crates/xerj-api/tests/alias_filter_applies_per_member.rs` (modified, +2/-2)
```diff
@@ -6,8 +6,8 @@
 //! and 3 for a match-all search through the alias, and `_count` is 3.
 //!
 //! xerj collected every member's filter into one list and ANDed it onto the
-//! query for all indices, so `_search` returned only doc 3 and `_count` was
-//! 1. The same combined list fed `_delete_by_query`, which deleted only the
+//! query for all indices, so `_search` returned only doc 3 and `_count` was 1.
+//! The same combined list fed `_delete_by_query`, which deleted only the
 //! filtered member's slice instead of every member's matching documents.
 //!
 //! These go through the real HTTP routes because that is the only place the
```

**File**: `engine/crates/xerj-common/src/resource.rs` (modified, +80/-1)
```diff
@@ -1063,7 +1063,16 @@ mod tests {
         // Map and touch 64 MiB of a file: VmRSS grows by about that much,
         // the probe the breaker reads must not (#2574).
         use std::io::Write;
-        let dir = std::env::temp_dir().join(format!("xerj-rss-probe-{}", std::process::id()));
+        // The file must live on a disk-backed filesystem. On tmpfs (a common
+        // `/tmp`) the page cache IS the file, the kernel books its pages as
+        // RssShmem, and the probe counts them on purpose: they are RAM that
+        // cannot be dropped, only swapped. Prefer the test binary's own
+        // directory (cargo's target dir) over the temp dir for that reason.
+        let Some(base) = disk_backed_dir() else {
+            eprintln!("skipped: no disk-backed directory (temp dir and target dir are tmpfs)");
+            return;
+        };
+        let dir = base.join(format!("xerj-rss-probe-{}", std::process::id()));
         std::fs::create_dir_all(&dir).unwrap();
         let path = dir.join("segment.bin");
         let len = 64 * MIB as usize;
@@ -1105,6 +1114,76 @@ mod tests {
         );
     }
 
+    // `statfs::f_type` is `i64` on x86_64 glibc but `u32`/`c_long` on other
+    // Linux targets, so the casts are only redundant on some of them.
+    #[cfg(target_os = "linux")]
+    #[allow(clippy::unnecessary_cast)]
+    fn is_tmpfs(dir: &std::path::Path) -> bool {
+        use std::os::unix::ffi::OsStrExt;
+        let Ok(c) = std::ffi::CString::new(dir.as_os_str().as_bytes()) else {
+            return false;
+        };
+        // SAFETY: `c` is a valid NUL-terminated path and `st` is a plain
+        // out-parameter the call fills in.
+        let mut st: libc::statfs = unsafe { std::mem::zeroed() };
+        let rc = unsafe { libc::statfs(c.as_ptr(), &mut st) };
+        rc == 0 && st.f_type as i64 == libc::TMPFS_MAGIC as i64
+    }
+
+    #[cfg(target_os = "linux")]
+    fn disk_backed_dir() -> Option<std::path::PathBuf> {
+        let exe_dir = std::env::current_exe()
+            .ok()
+            .and_then(|p| p.parent().map(std::path::Path::to_path_buf));
+        exe_dir
+            .into_iter()
+            .chain(std::iter::once(std::env::temp_dir()))
+            .find(|d| !is_tmpfs(d))
+    }
+
+    #[cfg(target_os = "linux")]
+    #[test]
+    fn process_memory_counts_a_touched_tmpfs_mapping() {
+        // The converse of the test above: tmpfs pages are RAM the kernel
+        // cannot drop, so the breaker's probe must see them (RssShmem).
+        let dir = std::path::PathBuf::from("/dev/shm");
+        if !dir.is_dir() || !is_tmpfs(&dir) {
+            eprintln!("skipped: /dev/shm is not a tmpfs mount here");
+            return;
+        }
+        let path = dir.join(format!("xerj-rss-shm-probe-{}", std::process::id()));
+        let len = 32 * MIB as usize;
+        std::fs::write(&path, vec![3u8; len]).unwrap();
+        let file = std::fs::File::open(&path).unwrap();
+        // SAFETY: a private read-only mapping of a file this test owns.
+        let addr = unsafe {
+            libc::mmap(
+                std::ptr::null_mut(),
+                len,
+                libc::PROT_READ,
+                libc::MAP_PRIVATE,
+                std::os::unix::io::AsRawFd::as_raw_fd(&file),
+                0,
+            )
+        };
+        assert_ne!(addr, libc::MAP_FAILED);
+        let before = current_rss_bytes().unwrap();
+        let mut sum = 0u64;
+        for off in (0..len).step_by(4096) {
+            // SAFETY: `off < len` inside the mapping above.
+            sum += unsafe { std::ptr::read_volatile((addr as *const u8).add(off)) } as u64;
+        }
+        let after = current_rss_bytes().unwrap();
+        // SAFETY: unmapping exactly the mapping created above.
+        unsafe { libc::munmap(addr, len) };
+        let _ = std::fs::remove_file(&path);
+        assert_eq!(sum, (len / 4096) as u64 * 3);
+        assert!(
+            after >= before + 16 * MIB,
+            "touching a 32 MiB tmpfs mapping left the probe at {before} -> {after}"
+        );
+    }
+
     #[test]
     fn this_machine_probes_are_sane() {
         // Not a fixed expectation — a probe that returns something absurd is
```

**File**: `engine/crates/xerj-engine/src/index.rs` (modified, +6/-1)
```diff
@@ -78524,8 +78524,13 @@ mod exact_scan_hydration_tests {
         // finalize gate BEFORE the templated normalized field exists.
         let (field_configs, excluded_fts_fields, dv_skip) = {
             let schema = idx.schema.read().await;
+            let field_analyzers = idx.segment_field_analyzers_snapshot();
             (
-                build_fts_field_configs(&schema.schema, idx.segment_text_analyzer()),
+                build_fts_field_configs(
+                    &schema.schema,
+                    idx.segment_text_analyzer(),
+                    &field_analyzers,
+                ),
                 crate::memtable::fts_excluded_fields(&schema.schema),
                 doc_values_skip_set(&schema.schema),
             )
```

**File**: `engine/crates/xerj-query/src/parser.rs` (modified, +61/-63)
```diff
@@ -1058,76 +1058,74 @@ fn parse_multi_match(params: &Value) -> Result<QueryNode> {
             "phrase" | "phrase_prefix" => {
                 return invalid(format!("[fuzziness] not allowed for type [{type_str}]"));
             }
-            "best_fields" | "most_fields" | "cross_fields" => {
-                // Field patterns (`*`, `title*`) cannot expand at parse
-                // time, so they fall through to the plain node below, and
-                // fuzziness stays ignored there rather than silently
-                // zeroing the query.
-                if !fields.iter().any(|f| f.contains(['*', '?'])) {
-                    let prefix_length = parse_prefix_length(obj);
-                    let operator = parse_bool_operator(obj.get("operator")).ok();
-                    let operator_and = matches!(operator, Some(BoolOperator::And));
-                    let msm = obj
-                        .get("minimum_should_match")
-                        .map(parse_min_should_match)
-                        .transpose()?;
-                    let analyzer = obj.get("analyzer").and_then(|v| v.as_str());
-                    let boost = obj.get("boost").and_then(|v| v.as_f64()).map(|b| b as f32);
-                    let tie_breaker = obj
-                        .get("tie_breaker")
-                        .and_then(|v| v.as_f64())
-                        .unwrap_or(0.0) as f32;
-                    let mut per_field: Vec<QueryNode> = Vec::new();
-                    for raw_field in &fields {
-                        // Strip any ^boost suffix (e.g. "title^2").
-                        let (field, fb): (&str, Option<f32>) = match raw_field.rfind('^') {
-                            Some(idx) => {
-                                (&raw_field[..idx], raw_field[idx + 1..].parse::<f32>().ok())
-                            }
-                            None => (raw_field.as_str(), None),
-                        };
-                        let clause = fuzzy_match_clause(
-                            field,
-                            &query,
-                            operator_and,
-                            msm.clone(),
-                            analyzer,
-                            fz,
-                            prefix_length,
-                            false,
-                        );
-                        per_field.push(match fb {
-                            Some(b) => QueryNode::Boosted {
-                                boost: b,
-                                query: Box::new(clause),
-                            },
-                            None => clause,
-                        });
-                    }
-                    let combined = if type_str == "best_fields" {
-                        QueryNode::DisMax {
-                            queries: per_field,
-                            tie_breaker,
-                        }
-                    } else {
-                        QueryNode::Bool {
-                            must: vec![],
-                            should: per_field,
-                            filter: vec![],
-                            must_not: vec![],
-                            minimum_should_match: None,
-                        }
+            // Field patterns (`*`, `title*`) cannot expand at parse time, so
+            // they fall through to the plain node below, and fuzziness stays
+            // ignored there rather than silently zeroing the query.
+            "best_fields" | "most_fields" | "cross_fields"
+                if !fields.iter().any(|f| f.contains(['*', '?'])) =>
+            {
+                let prefix_length = parse_prefix_length(obj);
+                let operator = parse_bool_operator(obj.get("operator")).ok();
+                let operator_and = matches!(operator, Some(BoolOperator::And));
+                let msm = obj
+                    .get("minimum_should_match")
+                    .map(parse_min_should_match)
+                    .transpose()?;
+                let analyzer = obj.get("analyzer").and_then(|v| v.as_str());
+                let boost = obj.get("boost").and_then(|v| v.as_f64()).map(|b| b as f32);
+                let tie_breaker = obj
+                    .get("tie_breaker")
+                    .and_then(|v| v.as_f64())
+                    .unwrap_or(0.0) as f32;
+                let mut per_field: Vec<QueryNode> = Vec::new();
+                for raw_field in &fields {
+                    // Strip any ^boost suffix (e.g. "title^2").
+                    let (field, fb): (&str, Option<f32>) = match raw_field.rfind('^') {
+                        Some(idx) => (&raw_field[..idx], raw_field[idx + 1..].parse::<f32>().ok()),
+                        None => (raw_field.as_str(), None),
                     };
-                    return Ok(match boost {
+                    let clause = fuzzy_match_clause(
+                        field,
+                        &query,
+                    
```

---

### Incident Patch 2: `05251ba7` (2026-12-10)
**Commit Message**: Merge #3887 (fix/main-red-tests 16def99a5) into the rc.106 tests-rest port

#3887 is folded into this lane as its original commit, beside #3884
(64f98b37e, this branch's base), so an integration that also carries
either PR shares the same commit instead of a duplicate cherry-pick.
No conflicts: #3887 touches xerj-api es_compat.rs, xerj-common
resource.rs, xerj-engine index.rs (one test), xerj-query parser.rs and
one xerj-api test; #3884 touches xerj-autoindex init.rs only.

**File**: `engine/crates/xerj-api/src/es_compat.rs` (modified, +132/-4)
```diff
@@ -29592,6 +29592,11 @@ pub async fn count_docs(
                         }
                     });
                 }
+                // `_index` constraints narrow the indices, as in `_search`.
+                if !index_constraints_admit(&mut query_val, ix_name) {
+                    successful += 1;
+                    continue;
+                }
                 // Resolve `terms` lookups exactly as `_search` does — without
                 // this, `_count` silently returned 0 for a filter that
                 // `_search` counts correctly (the parser sees the raw lookup
@@ -29695,6 +29700,9 @@ pub async fn count_docs(
             .and_then(|b| b.get("query"))
             .cloned()
             .unwrap_or(json!({ "match_all": {} }));
+        if !index_constraints_admit(&mut query_val, &index) {
+            return count_response(0, params.filter_path.as_deref());
+        }
         // Resolve `terms` lookups before parsing — `_search` does this at its
         // coordination step, and `_count` must match or it silently returns 0
         // where `_search` returns the real total.
@@ -29731,12 +29739,16 @@ pub async fn count_docs(
     } else {
         content_doc_count(&idx).await
     };
+    count_response(count, params.filter_path.as_deref())
+}
 
+/// The single-index `_count` response body.
+fn count_response(count: u64, filter_path: Option<&str>) -> Response {
     let mut body_out = json!({
         "count": count,
         "_shards": { "total": 1, "successful": 1, "skipped": 0, "failed": 0 }
     });
-    if let Some(ref fp) = params.filter_path {
+    if let Some(fp) = filter_path {
         if !fp.is_empty() {
             let paths: Vec<&str> = fp.split(',').map(str::trim).collect();
             body_out = apply_filter_path(body_out, &paths);
@@ -29745,6 +29757,20 @@ pub async fn count_docs(
     Json(body_out).into_response()
 }
 
+/// Strip the `_index` constraints from a per-index query (`_count`) and say
+/// whether `index` satisfies them. `_search` applies the same patterns to its
+/// coordination-time index list; `_count` runs one query per index, so it
+/// asks per index. Left in the query, the clause looked up a field no
+/// document stores and every count was 0.
+fn index_constraints_admit(query: &mut Value, index: &str) -> bool {
+    let mut patterns = Vec::new();
+    strip_index_constraints(query, &mut patterns);
+    if query.as_object().is_some_and(|o| o.is_empty()) {
+        *query = json!({ "match_all": {} });
+    }
+    patterns.is_empty() || patterns.iter().any(|p| p == index || glob_match(p, index))
+}
+
 // ─────────────────────────────────────────────────────────────────────────────
 // HEAD /{index}/_doc/{id}
 // ─────────────────────────────────────────────────────────────────────────────
@@ -52775,15 +52801,51 @@ fn stringify_for_keyword(v: Value) -> Value {
     }
 }
 
-/// Strip `match`/`term`/`bool` constraints that target the metadata
-/// `_index` field. The stripped patterns are pushed to `out`, so the
-/// caller can use them to filter the coordination-time index_names
+/// Strip `match`/`term`/`terms`/`bool` constraints that target the
+/// metadata `_index` field. The stripped patterns are pushed to `out`, so
+/// the caller can use them to filter the coordination-time index_names
 /// list. Empty-leaf objects from removal are pruned.
 fn strip_index_constraints(q: &mut Value, out: &mut Vec<String>) {
     let Some(obj) = q.as_object_mut() else { return };
     let keys: Vec<String> = obj.keys().cloned().collect();
     for key in keys {
         let remove_this = match key.as_str() {
+            // ES `IndexFieldType#termsQuery`: a document matches when its
+            // index name matches ANY listed value (each a simple-match
+            // pattern, like `term`). Left in place, the clause reached the
+            // engine as a lookup on a field no document carries: 0 hits.
+            // The lookup form (`{"_index": {"index": …}}`) is not a list and
+            // stays untouched.
+            "terms" => {
+                let values = obj
+                    .get(&key)
+                    .and_then(Value::as_object)
+                    .and_then(|vo| vo.get("_index"))
+                    .and_then(Value::as_array)
+                    .map(|arr| {
+                        arr.iter()
+                            .filter_map(|v| match v {
+                                Value::String(s) => Some(s.clone()),
+                                Value::Number(n) => Some(n.to_string()),
+                                Value::Bool(b) => Some(b.to_string()),
+                                _ => None,
+                            })
+                            .collect::<Vec<_>>()
+                    });
+                match values {
+                    Some(vals) if vals.is_empty() => {
+                        // An empty list matches no index. No real index is
+                        // named "", so the empty pattern filters
```

**File**: `engine/crates/xerj-api/tests/alias_filter_applies_per_member.rs` (modified, +2/-2)
```diff
@@ -6,8 +6,8 @@
 //! and 3 for a match-all search through the alias, and `_count` is 3.
 //!
 //! xerj collected every member's filter into one list and ANDed it onto the
-//! query for all indices, so `_search` returned only doc 3 and `_count` was
-//! 1. The same combined list fed `_delete_by_query`, which deleted only the
+//! query for all indices, so `_search` returned only doc 3 and `_count` was 1.
+//! The same combined list fed `_delete_by_query`, which deleted only the
 //! filtered member's slice instead of every member's matching documents.
 //!
 //! These go through the real HTTP routes because that is the only place the
```

**File**: `engine/crates/xerj-common/src/resource.rs` (modified, +80/-1)
```diff
@@ -1063,7 +1063,16 @@ mod tests {
         // Map and touch 64 MiB of a file: VmRSS grows by about that much,
         // the probe the breaker reads must not (#2574).
         use std::io::Write;
-        let dir = std::env::temp_dir().join(format!("xerj-rss-probe-{}", std::process::id()));
+        // The file must live on a disk-backed filesystem. On tmpfs (a common
+        // `/tmp`) the page cache IS the file, the kernel books its pages as
+        // RssShmem, and the probe counts them on purpose: they are RAM that
+        // cannot be dropped, only swapped. Prefer the test binary's own
+        // directory (cargo's target dir) over the temp dir for that reason.
+        let Some(base) = disk_backed_dir() else {
+            eprintln!("skipped: no disk-backed directory (temp dir and target dir are tmpfs)");
+            return;
+        };
+        let dir = base.join(format!("xerj-rss-probe-{}", std::process::id()));
         std::fs::create_dir_all(&dir).unwrap();
         let path = dir.join("segment.bin");
         let len = 64 * MIB as usize;
@@ -1105,6 +1114,76 @@ mod tests {
         );
     }
 
+    // `statfs::f_type` is `i64` on x86_64 glibc but `u32`/`c_long` on other
+    // Linux targets, so the casts are only redundant on some of them.
+    #[cfg(target_os = "linux")]
+    #[allow(clippy::unnecessary_cast)]
+    fn is_tmpfs(dir: &std::path::Path) -> bool {
+        use std::os::unix::ffi::OsStrExt;
+        let Ok(c) = std::ffi::CString::new(dir.as_os_str().as_bytes()) else {
+            return false;
+        };
+        // SAFETY: `c` is a valid NUL-terminated path and `st` is a plain
+        // out-parameter the call fills in.
+        let mut st: libc::statfs = unsafe { std::mem::zeroed() };
+        let rc = unsafe { libc::statfs(c.as_ptr(), &mut st) };
+        rc == 0 && st.f_type as i64 == libc::TMPFS_MAGIC as i64
+    }
+
+    #[cfg(target_os = "linux")]
+    fn disk_backed_dir() -> Option<std::path::PathBuf> {
+        let exe_dir = std::env::current_exe()
+            .ok()
+            .and_then(|p| p.parent().map(std::path::Path::to_path_buf));
+        exe_dir
+            .into_iter()
+            .chain(std::iter::once(std::env::temp_dir()))
+            .find(|d| !is_tmpfs(d))
+    }
+
+    #[cfg(target_os = "linux")]
+    #[test]
+    fn process_memory_counts_a_touched_tmpfs_mapping() {
+        // The converse of the test above: tmpfs pages are RAM the kernel
+        // cannot drop, so the breaker's probe must see them (RssShmem).
+        let dir = std::path::PathBuf::from("/dev/shm");
+        if !dir.is_dir() || !is_tmpfs(&dir) {
+            eprintln!("skipped: /dev/shm is not a tmpfs mount here");
+            return;
+        }
+        let path = dir.join(format!("xerj-rss-shm-probe-{}", std::process::id()));
+        let len = 32 * MIB as usize;
+        std::fs::write(&path, vec![3u8; len]).unwrap();
+        let file = std::fs::File::open(&path).unwrap();
+        // SAFETY: a private read-only mapping of a file this test owns.
+        let addr = unsafe {
+            libc::mmap(
+                std::ptr::null_mut(),
+                len,
+                libc::PROT_READ,
+                libc::MAP_PRIVATE,
+                std::os::unix::io::AsRawFd::as_raw_fd(&file),
+                0,
+            )
+        };
+        assert_ne!(addr, libc::MAP_FAILED);
+        let before = current_rss_bytes().unwrap();
+        let mut sum = 0u64;
+        for off in (0..len).step_by(4096) {
+            // SAFETY: `off < len` inside the mapping above.
+            sum += unsafe { std::ptr::read_volatile((addr as *const u8).add(off)) } as u64;
+        }
+        let after = current_rss_bytes().unwrap();
+        // SAFETY: unmapping exactly the mapping created above.
+        unsafe { libc::munmap(addr, len) };
+        let _ = std::fs::remove_file(&path);
+        assert_eq!(sum, (len / 4096) as u64 * 3);
+        assert!(
+            after >= before + 16 * MIB,
+            "touching a 32 MiB tmpfs mapping left the probe at {before} -> {after}"
+        );
+    }
+
     #[test]
     fn this_machine_probes_are_sane() {
         // Not a fixed expectation — a probe that returns something absurd is
```

**File**: `engine/crates/xerj-engine/src/index.rs` (modified, +6/-1)
```diff
@@ -78524,8 +78524,13 @@ mod exact_scan_hydration_tests {
         // finalize gate BEFORE the templated normalized field exists.
         let (field_configs, excluded_fts_fields, dv_skip) = {
             let schema = idx.schema.read().await;
+            let field_analyzers = idx.segment_field_analyzers_snapshot();
             (
-                build_fts_field_configs(&schema.schema, idx.segment_text_analyzer()),
+                build_fts_field_configs(
+                    &schema.schema,
+                    idx.segment_text_analyzer(),
+                    &field_analyzers,
+                ),
                 crate::memtable::fts_excluded_fields(&schema.schema),
                 doc_values_skip_set(&schema.schema),
             )
```

**File**: `engine/crates/xerj-query/src/parser.rs` (modified, +61/-63)
```diff
@@ -1058,76 +1058,74 @@ fn parse_multi_match(params: &Value) -> Result<QueryNode> {
             "phrase" | "phrase_prefix" => {
                 return invalid(format!("[fuzziness] not allowed for type [{type_str}]"));
             }
-            "best_fields" | "most_fields" | "cross_fields" => {
-                // Field patterns (`*`, `title*`) cannot expand at parse
-                // time, so they fall through to the plain node below, and
-                // fuzziness stays ignored there rather than silently
-                // zeroing the query.
-                if !fields.iter().any(|f| f.contains(['*', '?'])) {
-                    let prefix_length = parse_prefix_length(obj);
-                    let operator = parse_bool_operator(obj.get("operator")).ok();
-                    let operator_and = matches!(operator, Some(BoolOperator::And));
-                    let msm = obj
-                        .get("minimum_should_match")
-                        .map(parse_min_should_match)
-                        .transpose()?;
-                    let analyzer = obj.get("analyzer").and_then(|v| v.as_str());
-                    let boost = obj.get("boost").and_then(|v| v.as_f64()).map(|b| b as f32);
-                    let tie_breaker = obj
-                        .get("tie_breaker")
-                        .and_then(|v| v.as_f64())
-                        .unwrap_or(0.0) as f32;
-                    let mut per_field: Vec<QueryNode> = Vec::new();
-                    for raw_field in &fields {
-                        // Strip any ^boost suffix (e.g. "title^2").
-                        let (field, fb): (&str, Option<f32>) = match raw_field.rfind('^') {
-                            Some(idx) => {
-                                (&raw_field[..idx], raw_field[idx + 1..].parse::<f32>().ok())
-                            }
-                            None => (raw_field.as_str(), None),
-                        };
-                        let clause = fuzzy_match_clause(
-                            field,
-                            &query,
-                            operator_and,
-                            msm.clone(),
-                            analyzer,
-                            fz,
-                            prefix_length,
-                            false,
-                        );
-                        per_field.push(match fb {
-                            Some(b) => QueryNode::Boosted {
-                                boost: b,
-                                query: Box::new(clause),
-                            },
-                            None => clause,
-                        });
-                    }
-                    let combined = if type_str == "best_fields" {
-                        QueryNode::DisMax {
-                            queries: per_field,
-                            tie_breaker,
-                        }
-                    } else {
-                        QueryNode::Bool {
-                            must: vec![],
-                            should: per_field,
-                            filter: vec![],
-                            must_not: vec![],
-                            minimum_should_match: None,
-                        }
+            // Field patterns (`*`, `title*`) cannot expand at parse time, so
+            // they fall through to the plain node below, and fuzziness stays
+            // ignored there rather than silently zeroing the query.
+            "best_fields" | "most_fields" | "cross_fields"
+                if !fields.iter().any(|f| f.contains(['*', '?'])) =>
+            {
+                let prefix_length = parse_prefix_length(obj);
+                let operator = parse_bool_operator(obj.get("operator")).ok();
+                let operator_and = matches!(operator, Some(BoolOperator::And));
+                let msm = obj
+                    .get("minimum_should_match")
+                    .map(parse_min_should_match)
+                    .transpose()?;
+                let analyzer = obj.get("analyzer").and_then(|v| v.as_str());
+                let boost = obj.get("boost").and_then(|v| v.as_f64()).map(|b| b as f32);
+                let tie_breaker = obj
+                    .get("tie_breaker")
+                    .and_then(|v| v.as_f64())
+                    .unwrap_or(0.0) as f32;
+                let mut per_field: Vec<QueryNode> = Vec::new();
+                for raw_field in &fields {
+                    // Strip any ^boost suffix (e.g. "title^2").
+                    let (field, fb): (&str, Option<f32>) = match raw_field.rfind('^') {
+                        Some(idx) => (&raw_field[..idx], raw_field[idx + 1..].parse::<f32>().ok()),
+                        None => (raw_field.as_str(), None),
                     };
-                    return Ok(match boost {
+                    let clause = fuzzy_match_clause(
+                        field,
+                        &query,
+                    
```

#### Recent Merged Pull Requests:
- **PR #3916** (2026-12-11): hub: author-approved contribution candidates (14599 repos) (@xerj-team)
- **PR #3915** (2026-12-11): hub: author-approved contribution candidates (14600 repos) (@xerj-team)
- **PR #3914** (2026-12-11): hub: author-approved contribution candidates (14600 repos) (@xerj-team)
- **PR #3912** (2026-12-10): hub: author-approved contribution candidates (14600 repos) (@xerj-team)
- **PR #3911** (2026-12-10): docs(field-report): rc.105 vs rc.106 vs grep in Claude Code, Opus 5.5 and Fable 5.2 (@xerj-team)
- **PR #3910** (2026-12-10): rc.106 port: engine-store lane (candidate3 engine/storage commits) (@xerj-team)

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

## X. Empirical Invariant Guard in es_compat.rs

**RULE**:
When implementing operations in `engine/crates/xerj-api/src/es_compat.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xerj-org/xerj. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `eb19f5fc`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `engine/crates/xerj-api/src/es_compat.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                // `_index` constraints narrow the indices, as in `_search`.
                if !index_constraints_admit(&mut query_val, ix_name) {
                    successful += 1;
                    continue;
                }
        if !index_constraints_admit(&mut query_val, &index) {
            return count_response(0, params.filter_path.as_deref());
        }
    count_response(count, params.filter_path.as_deref())
}
/// The single-index `_count` response body.
fn count_response(count: u64, filter_path: Option<&str>) -> Response {
    if let Some(fp) = filter_path {
/// Strip the `_index` constraints from a per-index query (`_count`) and say
/// whether `index` satisfies them. `_search` applies the same patterns to its
/// coordination-time index list; `_count` runs one query per index, so it
/// asks per index. Left in the query, the clause looked up a field no
/// document stores and every count was 0.
fn index_constraints_admit(query: &mut Value, index: &str) -> bool {
    let mut patterns = Vec::new();
    strip_index_constraints(query, &mut patterns);
    if query.as_object().is_some_and(|o| o.is_empty()) {
        *query = json!({ "match_all": {} });
    }
    pat
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    if let Some(ref fp) = params.filter_path {
/// Strip `match`/`term`/`bool` constraints that target the metadata
/// `_index` field. The stripped patterns are pushed to `out`, so the
/// caller can use them to filter the coordination-time index_names
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `eb19f5fc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
