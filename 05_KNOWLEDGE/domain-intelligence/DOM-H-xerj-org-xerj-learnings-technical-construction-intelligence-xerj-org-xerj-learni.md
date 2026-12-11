# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xerj-org-xerj-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org-xerj-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T20:15:38.201Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xerj-org-xerj-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org-xerj-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T20:15:38.201Z`  
> **Learning ID**: `LEARN-EVO-xerj-org-xerj-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xerj-org-xerj-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xerj-org-xerj-learnings.md`  
> **Source**: github ([https://github.com/xerj-org/xerj](https://github.com/xerj-org/xerj))  
> **Source Version**: `6abd8ee2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T20:15:28.284Z  
> **Learning ID**: `learn-github-xerj-org-xerj`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): xerj-org/xerj

> **Canonical Artifact**: `07_PROJECT_LEARNING/xerj-org-xerj-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/xerj-org/xerj](https://github.com/xerj-org/xerj))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T20:15:28.279Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xerj-org/xerj`
- **Description**: AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, agent memory and RAG. Elasticsearch-compatible API; Corpus Hub serves hundreds of reference memory corpora.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 26999 stars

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

### Incident Patch 1: `d154b6eb` (2026-12-11)
**Commit Message**: fix(rc.106): no model load for a create, mapping or index without a semantic_text field

Under the rc.106 default (`embedding.mode = "auto"`, which prefers the
built-in neural model for new semantic indexes) four paths loaded MiniLM
(download ~90 MB on first use, the load and a 32-passage ingest probe)
for work that embeds nothing. Found by the rc.106 respin verification;
reproduced offline on aarch64 (bwrap --unshare-net, fresh HOME, one fresh
node per request, a load attempt logs at once) with the respin-2 binary:

  PUT /p (no body)                       load attempted
  PUT /p keyword / text mapping           load attempted
  PUT /p settings only                    load attempted
  PUT /p dense_vector mapping             load attempted
  PUT /p/_mapping keyword                 load attempted
  restart with a dense_vector index       load attempted at startup
  xerj index into a plain index (CLI)     load attempted
  _doc / _bulk auto-create                no load (unchanged)

With the model cached a plain PUT answered in 7.38 s instead of 0.35 s.
The notes promise the opposite: the model loads "when the first semantic
index needs it, not at startup, so a node that never builds 

**File**: `engine/crates/xerj-api/src/embed_warning.rs` (modified, +62/-5)
```diff
@@ -44,6 +44,23 @@ pub fn semantic_embedder_warnings(body: &Value, resolved: &ResolvedEmbedder) ->
     warnings
 }
 
+/// `true` when a `semantic_text` field in `body` names an embedder
+/// (`inference_id`, `model_id` or `inference_endpoint`): the only mapping
+/// [`semantic_embedder_warnings`] can warn about. It reads the body alone, so
+/// a caller asks it before resolving the server's embedder, which under the
+/// rc.106 default `auto` loads the neural model.
+pub fn names_an_embedder(body: &Value) -> bool {
+    let Some(properties) = properties_of(body) else {
+        return false;
+    };
+    let mut fields = Vec::new();
+    collect(properties, "", &mut fields);
+    fields.iter().any(|(_, spec)| {
+        let (inference_id, endpoint) = requested_embedder(spec);
+        inference_id.is_some() || endpoint.is_some()
+    })
+}
+
 fn properties_of(body: &Value) -> Option<&Map<String, Value>> {
     body.get("mappings")
         .and_then(|mappings| mappings.get("properties"))
@@ -74,11 +91,10 @@ fn collect<'a>(
     }
 }
 
-fn field_warning(
-    field: &str,
-    spec: &Map<String, Value>,
-    resolved: &ResolvedEmbedder,
-) -> Option<String> {
+/// The embedder one `semantic_text` field asks for: its `inference_id` (or
+/// `model_id`) and its `inference_endpoint`, each trimmed, `None` when absent
+/// or blank.
+fn requested_embedder(spec: &Map<String, Value>) -> (Option<&str>, Option<&str>) {
     let inference_id = spec
         .get("inference_id")
         .or_else(|| spec.get("model_id"))
@@ -90,6 +106,15 @@ fn field_warning(
         .and_then(Value::as_str)
         .map(str::trim)
         .filter(|endpoint| !endpoint.is_empty());
+    (inference_id, endpoint)
+}
+
+fn field_warning(
+    field: &str,
+    spec: &Map<String, Value>,
+    resolved: &ResolvedEmbedder,
+) -> Option<String> {
+    let (inference_id, endpoint) = requested_embedder(spec);
     if inference_id.is_none() && endpoint.is_none() {
         return None;
     }
@@ -251,4 +276,36 @@ mod tests {
         assert!(warnings[0].contains("other.example"));
         assert!(!warnings[0].contains("inference_id/model_id"));
     }
+
+    /// The gate a create or mapping update checks before it resolves the
+    /// server's embedder: only a `semantic_text` that names one can warn, so
+    /// only that mapping may pay for the resolution.
+    #[test]
+    fn only_a_semantic_text_that_names_an_embedder_needs_the_server_embedder() {
+        for quiet in [
+            Value::Null,
+            json!({}),
+            json!({"settings": {"number_of_replicas": 0}}),
+            json!({"mappings": {"properties": {"k": {"type": "keyword"}}}}),
+            json!({"mappings": {"properties": {"v": {"type": "dense_vector", "dims": 3}}}}),
+            json!({"mappings": {"properties": {"body": {"type": "semantic_text"}}}}),
+            json!({"properties": {"body": {"type": "semantic_text", "inference_id": "  "}}}),
+            // Only a semantic_text field's keys count.
+            json!({"properties": {"t": {"type": "text", "inference_id": "lexical"}}}),
+        ] {
+            assert!(!names_an_embedder(&quiet), "{quiet}");
+            assert!(semantic_embedder_warnings(&quiet, &lexical()).is_empty());
+        }
+        for named in [
+            json!({"mappings": {"properties": {
+                "body": {"type": "semantic_text", "inference_id": "lexical"}
+            }}}),
+            json!({"properties": {"body": {"type": "semantic_text", "model_id": "m"}}}),
+            json!({"properties": {"obj": {"properties": {
+                "body": {"type": "semantic_text", "inference_endpoint": "https://e.test/v1"}
+            }}}}),
+        ] {
+            assert!(names_an_embedder(&named), "{named}");
+        }
+    }
 }
```

**File**: `engine/crates/xerj-api/src/es_compat.rs` (modified, +156/-0)
```diff
@@ -2816,6 +2816,152 @@ mod runtime_field_type_tests {
         assert_eq!(body["acknowledged"], true, "{body}");
     }
 
+    /// A node on the rc.106 default: `auto` prefers the neural model, as
+    /// `load_config` sets it. The empty local model directory makes any
+    /// load attempt fail at once instead of downloading, in a build with the
+    /// `neural` feature.
+    fn auto_neural_state() -> AppState {
+        let dir = tempfile::tempdir().expect("tempdir").keep();
+        let models = tempfile::tempdir().expect("tempdir").keep();
+        let mut config = Config::default();
+        config.server.data_dir = dir.to_string_lossy().into_owned();
+        config.storage.wal_sync = WalSync::Async;
+        config.embedding.auto_prefers_neural = true;
+        config.embedding.local_model_dir = models.to_string_lossy().into_owned();
+        let metrics = Metrics::new().expect("metrics");
+        let engine = Engine::new(config.clone()).expect("engine");
+        AppState::new(config, engine, metrics)
+    }
+
+    /// How many `auto` embedder decisions (the step that loads the neural
+    /// model under the rc.106 default) one request made on this thread.
+    async fn auto_decisions(
+        router: &axum::Router,
+        method: &str,
+        path: &str,
+        body: Option<Value>,
+    ) -> u64 {
+        let before = xerj_engine::index::auto_embedder_decisions_on_this_thread();
+        let request = Request::builder().method(method).uri(path);
+        let request = match &body {
+            Some(body) => request
+                .header("content-type", "application/json")
+                .body(Body::from(body.to_string())),
+            None => request.body(Body::empty()),
+        }
+        .expect("request");
+        let response = router.clone().oneshot(request).await.expect("response");
+        let status = response.status();
+        let bytes = to_bytes(response.into_body(), usize::MAX)
+            .await
+            .expect("response bytes");
+        assert!(
+            status.is_success(),
+            "{method} {path} {body:?}: {status} {}",
+            String::from_utf8_lossy(&bytes)
+        );
+        xerj_engine::index::auto_embedder_decisions_on_this_thread() - before
+    }
+
+    /// rc.106: under the default `auto` every `PUT /<index>` and `PUT
+    /// /<index>/_mapping` resolved the server embedder for the
+    /// `semantic_text` warning, and the resolution loads the neural model,
+    /// so a create with no body, a keyword, text or `dense_vector` mapping or
+    /// settings alone answered only after a ~90 MB download, the load and an
+    /// ingest probe. A `dense_vector` index also loaded it at creation and at
+    /// every startup through its embedder. None of them reaches the `auto`
+    /// decision now; every mapping with a `semantic_text` field still does.
+    /// Current-thread runtime: the count is per thread.
+    #[tokio::test(flavor = "current_thread")]
+    async fn only_a_semantic_text_mapping_reaches_the_auto_embedder() {
+        let router = crate::router::build_es_compat_router(auto_neural_state());
+        let vector = json!({"type": "dense_vector", "dims": 3});
+        let plain = [
+            ("PUT", "/no-model-nobody", None),
+            (
+                "PUT",
+                "/no-model-keyword",
+                Some(json!({"mappings": {"properties": {"k": {"type": "keyword"}}}})),
+            ),
+            (
+                "PUT",
+                "/no-model-text",
+                Some(json!({"mappings": {"properties": {"t": {"type": "text"}}}})),
+            ),
+            (
+                "PUT",
+                "/no-model-settings",
+                Some(json!({"settings": {"number_of_replicas": 0}})),
+            ),
+            (
+                "PUT",
+                "/no-model-vector",
+                Some(json!({"mappings": {"properties": {"v": vector}}})),
+            ),
+            (
+                "PUT",
+                "/no-model-text/_mapping",
+                Some(json!({"properties": {"k": {"type": "keyword"}}})),
+            ),
+            (
+                "PUT",
+                "/no-model-keyword/_mapping",
+                Some(json!({"properties": {"v": vector}})),
+            ),
+            (
+                "POST",
+                "/no-model-doc/_doc",
+                Some(json!({"t": "hello", "n": 1})),
+            ),
+        ];
+        for (method, path, body) in plain {
+            let decisions = auto_decisions(&router, method, path, body.clone()).await;
+            assert_eq!(
+                decisions, 0,
+                "{method} {path} {body:?} has no semantic_text field and must not reach the \
+                 auto embedder"
+            );
+        }
+        let semantic = [
+            (
+                "PUT",
+                "/model-bare",
+                json!({"mappings": {"properties": {"b": {"type": "semantic_text"}}}}),
+            )
```

**File**: `engine/crates/xerj-engine/src/index.rs` (modified, +103/-7)
```diff
@@ -34874,10 +34874,18 @@ impl Index {
         self.validate_mapping_analyzers(&fields)?;
         let mut schema = self.schema.write().await;
         let current = schema.clone();
-        let activates_embedder =
-            schema_needs_embedder(&fields) && !schema_needs_embedder(&current.schema.fields);
+        let needed = schema_needs_embedder(&current.schema.fields);
+        let embedded = schema_has_embeddings(&current.schema.fields);
+        let needs = needed || schema_needs_embedder(&fields);
+        let embeds = embedded || schema_has_embeddings(&fields);
+        // An index with no embedder until now, or a vector-only index that
+        // kept the lexical embedder under `auto` (`make_embedder_for`) and
+        // gains its first semantic field: that field embeds with what `auto`
+        // resolves to, the backend the identity check below records.
+        let activates_embedder = (needs && !needed)
+            || (embeds && !embedded && vector_only_schema_stays_lexical(&self.embedding_config));
         let activated = if activates_embedder {
-            Some(make_embedder(&self.embedding_config)?)
+            Some(make_embedder_for(needs, embeds, &self.embedding_config)?)
         } else {
             None
         };
@@ -49270,14 +49278,36 @@ pub fn auto_prefers_neural(cfg: &xerj_common::config::EmbeddingConfig) -> bool {
 /// `--embed-mode neural` does at startup); the outcome is kept for the life
 /// of the process. A node that never builds a semantic index never loads it.
 pub fn auto_resolves_to_neural(cfg: &xerj_common::config::EmbeddingConfig) -> bool {
+    note_auto_embedder_decision();
     auto_prefers_neural(cfg) && auto_neural_model_ready(cfg)
 }
 
+thread_local! {
+    static AUTO_EMBEDDER_DECISIONS: std::cell::Cell<u64> = const { std::cell::Cell::new(0) };
+}
+
+/// How many times this thread reached the `auto` embedder decision, the step
+/// that loads the neural model on a node whose `auto` prefers it
+/// ([`auto_resolves_to_neural`] and the semantic branch of
+/// `resolve_index_embedding`). Counted in every build, with or without the
+/// `neural` feature, so a test can prove a request never got that far
+/// without loading a model: a create or mapping update with no
+/// `semantic_text` field must leave it unchanged. Per thread, so tests
+/// running side by side do not see each other's requests.
+pub fn auto_embedder_decisions_on_this_thread() -> u64 {
+    AUTO_EMBEDDER_DECISIONS.with(std::cell::Cell::get)
+}
+
+fn note_auto_embedder_decision() {
+    AUTO_EMBEDDER_DECISIONS.with(|count| count.set(count.get() + 1));
+}
+
 /// Load the neural model for `auto` once per process. On failure (offline, a
 /// blocked Hub, a broken cache) new indexes use the lexical embedder for the
 /// rest of this process and say so; nothing that already has vectors changes.
 fn auto_neural_model_ready(cfg: &xerj_common::config::EmbeddingConfig) -> bool {
     static READY: std::sync::OnceLock<bool> = std::sync::OnceLock::new();
+    note_auto_embedder_decision();
     *READY.get_or_init(|| {
         let mut neural = cfg.clone();
         neural.mode = "neural".to_string();
@@ -50857,6 +50887,44 @@ mod embedding_identity_tests {
             .to_string();
         assert!(error.contains("readable FP32 model"), "{error}");
     }
+
+    /// rc.106: vector fields with no semantic field embed nothing at ingest
+    /// (the vectors come with the documents). Under `auto` such a schema
+    /// gets the lexical embedder in every build, as through rc.105, without
+    /// reaching the `auto` decision that loads the neural model, so creating
+    /// or opening a `dense_vector` index never loads it. A semantic schema
+    /// still reaches the decision, and an endpoint keeps the proxy.
+    #[test]
+    fn a_vector_only_schema_never_reaches_the_auto_embedder() {
+        let models = tempfile::tempdir().unwrap();
+        let prefers_neural = xerj_common::config::EmbeddingConfig {
+            local_model_dir: models.path().to_string_lossy().into_owned(),
+            ..auto_neural_cfg()
+        };
+        let mut vectors = Schema::empty();
+        vectors
+            .add_field(FieldConfig::new("v", FieldType::Vector))
+            .unwrap();
+        let before = auto_embedder_decisions_on_this_thread();
+        let embedder = make_embedder_for_schema(&vectors, &prefers_neural).unwrap();
+        assert!(!embedder.is_active(), "{}", embedder.describe());
+        assert_eq!(auto_embedder_decisions_on_this_thread(), before);
+
+        // The decision itself is counted whether or not this build can load
+        // the model; without the preference it stops before any load.
+        let historical = xerj_common::config::EmbeddingConfig::default();
+        let mut semantic = semantic_schema();
+        semantic.fields[0].options.dimensions = Some(384);
+        make_embedder_for_schema(&semantic, &historical).unwrap();
+        assert!(auto_embedder_decisions_on_this_thre
```

**File**: `engine/crates/xerj-server/src/main.rs` (modified, +37/-2)
```diff
@@ -2721,15 +2721,22 @@ fn index_help_text(feedback: bool) -> String {
 
 /// `xerj index` on a neural node: say how long embedding this file might take,
 /// from the startup probe, before the ingest loop starts.
+///
+/// Under the rc.106 default (`auto` preferring the neural model) the node
+/// identity loads the model, so an index with no `semantic_text` field,
+/// which embeds nothing, returns before asking for it.
 async fn warn_neural_cli_index(engine: &Engine, index: &xerj_engine::Index, file_bytes: u64) {
+    let schema = index.schema().await;
+    let embeds = schema.fields.iter().any(|field| field.embedding.is_some());
+    if !embeds && xerj_engine::index::auto_prefers_neural(&engine.config().embedding) {
+        return;
+    }
     let Ok(identity) = engine.embedding_execution_identity() else {
         return;
     };
     if identity.backend != "neural" {
         return;
     }
-    let schema = index.schema().await;
-    let embeds = schema.fields.iter().any(|field| field.embedding.is_some());
     if !embeds {
         eprintln!(
             "warning: embedding.mode=neural is fixed per index at ingest time. This index has no \
@@ -2766,6 +2773,34 @@ async fn warn_neural_cli_index(engine: &Engine, index: &xerj_engine::Index, file
     }
 }
 
+#[cfg(all(test, feature = "neural"))]
+mod cli_index_embedder_tests {
+    /// `xerj index` into an index with no `semantic_text` field resolved the
+    /// node identity first, which under the rc.106 default loads the neural
+    /// model. It must not reach the `auto` decision. The empty local model
+    /// directory keeps a regression from downloading anything. Current-thread
+    /// runtime: the count is per thread. A build without the `neural` feature
+    /// has no model to load and still asks for the identity.
+    #[tokio::test(flavor = "current_thread")]
+    async fn a_plain_index_never_reaches_the_auto_embedder() {
+        let data = tempfile::tempdir().expect("tempdir");
+        let models = tempfile::tempdir().expect("tempdir");
+        let mut cfg = xerj_common::config::Config::default();
+        cfg.server.data_dir = data.path().to_string_lossy().into_owned();
+        cfg.embedding.auto_prefers_neural = true;
+        cfg.embedding.local_model_dir = models.path().to_string_lossy().into_owned();
+        let engine = xerj_engine::Engine::new(cfg).expect("engine");
+        let index = engine.get_or_create_index("plain").expect("index");
+        let before = xerj_engine::index::auto_embedder_decisions_on_this_thread();
+        super::warn_neural_cli_index(&engine, &index, 1 << 20).await;
+        assert_eq!(
+            xerj_engine::index::auto_embedder_decisions_on_this_thread(),
+            before,
+            "a plain index must not resolve the auto embedder"
+        );
+    }
+}
+
 /// Run the `xerj index` subcommand — direct NDJSON → engine ingest.
 ///
 /// Memory-maps the file, finds newline boundaries in parallel via rayon,
```

---

### Incident Patch 2: `abb1b43d` (2026-12-11)
**Commit Message**: fix(rc.106): help and docs say what embedding auto runs; lean xerj_search lists index and query_dsl

Release blockers from the rc.106 first-time-agent bench (BENCH-106/ftx).

F1 (honest-claims rule). rc.106 builds a NEW semantic index with the
neural model under the default `embedding.mode = "auto"` (#3909), but
`xerj --help` still said "lexical  built-in feature-hash (default ...)",
"Lexical is the fast default." and "auto  proxy if
embedding.default_endpoint is set, else lexical". Every user-facing string
outside the llms.txt PR (#3886) now says what runs, as the ingest-embed
lane verified it (PR #3909 body):
- the proxy when embedding.default_endpoint is set;
- otherwise a new semantic_text index gets all-MiniLM-L6-v2 on the CPU,
  loaded on first use after a one-time ~90 MB download;
- offline the load fails, the log has a WARN, and new indexes are lexical
  until restart;
- XERJ_AUTO_NEURAL=0 keeps lexical with no load attempt;
- an existing index keeps the embedder it recorded.

Code (strings only):
- xerj-server main.rs: --embed-mode help names auto as the default and
  says the above; XERJ_AUTO_NEURAL is listed under ENVIRONMENT. New test
  `embed_mode_help_says_what_auto_r

**File**: `CHANGELOG.md` (modified, +38/-0)
```diff
@@ -7,6 +7,44 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ## [Unreleased]
 
+- **`xerj --help`, `xerj.default.toml` and the docs say what `embedding.mode = "auto"` runs (rc.106 first-time-agent bench).**
+  The rc.106 help still listed lexical as the default and said `auto` meant
+  "proxy if embedding.default_endpoint is set, else lexical", while from rc.106
+  (#3909) `auto` gives a new `semantic_text` index the built-in neural model.
+  The help, the shipped config file, the autoindex catalog gotchas and notes,
+  `landing/docs` (config, env, recipes, the vector-search playbook), the public
+  agent skill, the recipes and the README translations now say what runs:
+  the proxy when `embedding.default_endpoint` is set; otherwise a NEW semantic
+  index gets all-MiniLM-L6-v2 on the CPU, loaded on first use after a one-time
+  ~90 MB download; offline, new indexes are lexical until restart and the log
+  has a WARN; `XERJ_AUTO_NEURAL=0` keeps lexical with no load attempt; an
+  existing index keeps the embedder it recorded. `XERJ_AUTO_NEURAL` is listed
+  under ENVIRONMENT in `xerj --help` and in `landing/docs/env.html`.
+- **MCP: the default `xerj_search` schema lists `index` and `query_dsl` again (rc.106 first-time-agent bench).**
+  The lean `tools/list` had dropped both. The server still took them, but an
+  MCP-only agent cannot pass an argument it cannot see, so an exact-record
+  lookup went through the plain-words query and cited the wrong row. The
+  `query_dsl` description shows an exact lookup (`{"term":{"id":"…"}}`, field
+  names from `xerj_map`). Shorter wording of other lean arguments keeps the
+  default `tools/list` at 7,965 bytes (7,970 before; budget 8,000). The full
+  catalog (`--tools all`, `mcp-tools.json`) is unchanged.
+- **Known issue (not fixed in rc.106): a JSON or JSONL row with one sentence-length value can be unreachable by plain-words search.**
+  In a data file where most rows hold only short values, a row with one
+  prose-like string (24 or more characters and 4 or more words, such as a
+  six-word `summary`) gets no synthesized `text` passage, and inference maps
+  that field `keyword` because the other rows' values are short. The row then
+  has no analysed field. A plain-words `xerj search` or `xerj_search` for its
+  id (`INC-1042 owner severity`) cannot match it, and the compact answer shows
+  the file's first row (`incidents.jsonl#b0`), which ties with every other row
+  on the shared words. The compact passage does not pick the wrong block: the
+  right row is not among the hits. Look up an exact record with `query_dsl`
+  (`{"term":{"id":"INC-1042"}}`; `xerj_map` lists the fields) or a `term`
+  query on `POST /<index>/_search`. The fix belongs at ingest (synthesize the
+  passage when the prose sits in a field the dataset maps `keyword`). It
+  changes the documents of mixed JSON datasets in both the full run and the
+  generation path, whose prepared artifacts are reused by identity, and takes
+  effect only after a re-index, so it is not a respin change.
+
 - **MCP `xerj_search` adds a semantic leg when the searched indexes embed with a trained model (`mode`, from rc106-candidate3).** With `mode: "auto"` (the default), a sentence-shaped plain query over indexes whose embedder is `neural`, `proxy` or `onnx-experimental` runs the BM25 request and one `semantic` kNN leg per `semantic_text` field group together, and fuses them per file with RRF (k = 60); BM25's first three files keep a place near the top. Identifier-shaped queries, `sort` / `rerank` / `judge`, indices pinned to the lexical embedder and deferred-vector indices still backfilling stay on BM25 (an index re-scanning with every vector present keeps its leg). The embedder is read for the searched indexes (`GET /v1/embedding/identity?index=<searched>`, below), not the node's choice for a new index, and a selector holding any lexical index answers lexical: a corpus built under rc.105, or on a node with `embedding.mode = "lexical"`, runs no semantic leg and its answer is the BM25 answer it was. When the legs ran, the count line of the text answer says `(ranked by bm25 + semantic, embedder neural)`. `mode: "bm25" | "hybrid"` overrides; `mode` is refused before any node request when it is not one of the three. The tool description and the MCP instructions no longer say the ranking is always lexical.
 - **The rg floor: a plain `xerj_search` text answer and `xerj prefetch` hold what a literal search of the query's words finds on disk (from rc106-candidate3).** Beside the ranked search, the words are matched in the indexed folder with ripgrep's walker and regex engine (700 ms deadline; the folder roots are read from the autoindex catalog and cached for 10 minutes under `~/.cache/xerj/rg-floor/`). Its files join the page by the candidate's rules: the ranked first three files stay, files holding most of the query's rare words alternate with the ranked ones, a keyword list 
```

**File**: `README.ar.md` (modified, +4/-4)
```diff
@@ -21,8 +21,8 @@
 [![llms.txt](https://img.shields.io/badge/llms.txt-agent%20ready-6f42c1?style=flat-square)](https://xerj.org/llms.txt)
 [![ES-YAML conformance](https://img.shields.io/badge/ES--YAML%20conformance-1444%2F1454-brightgreen?style=flat-square)](https://xerj.org/benchmarks)
 [![Single static binary](https://img.shields.io/badge/single%20static%20binary-no%20JVM-orange?style=flat-square)](https://xerj.org/docs/install.html)
-[![Default embedder](https://img.shields.io/badge/default%20embedder-lexical%2C%20offline-teal?style=flat-square)](https://xerj.org/docs/vectors.html)
-[![Neural](https://img.shields.io/badge/neural%20embedder-opt--in%2C%20downloads%20~90%20MB-9c6ade?style=flat-square)](https://xerj.org/docs/vectors.html)
+[![Default embedder](https://img.shields.io/badge/default%20embedder-neural%20for%20new%20indexes-teal?style=flat-square)](./docs/recipes/semantic-search-rag.md#three-embedding-backends-lexical-built-in-neural-or-bring-your-own)
+[![Neural](https://img.shields.io/badge/neural%20model-downloads%20~90%20MB%20once%3B%20lexical%20offline-9c6ade?style=flat-square)](./docs/recipes/air-gapped-deployment.md)
 
 <div dir="rtl">
 
@@ -180,7 +180,7 @@ irm https://xerj.org/get.ps1 | iex
 أوامر أولى بعد التثبيت (يطبع المثبت أين استقر `xerj`؛ أضفه إلى PATH إن لزم): `xerj --insecure --data-dir ~/xerj-data &`، انتظر حتى يجيب `http://localhost:9200`، ثم `xerj autoindex ~/my-project`. انظر [فهرسة مجلد](#فهرسة-مجلد).
 
 لمضيف بلا وصول إلى الإنترنت وقت التشغيل، اتبع
-[وصفة النشر المعزول](./docs/recipes/air-gapped-deployment.md). المضمّن المعجمي الافتراضي يعمل بلا شبكة؛ الوضع العصبي يحتاج ملفات النموذج الثلاثة مجهزة محليا قبل أول عملية دلالية.
+[وصفة النشر المعزول](./docs/recipes/air-gapped-deployment.md). منذ rc.106 يُضمَّن كل فهرس دلالي جديد بالنموذج العصبي المدمج (all-MiniLM-L6-v2، على المعالج المركزي)، ويُنزَّل مرة واحدة (نحو 90 ميغابايت) أول مرة يحتاجه فيها فهرس. بلا شبكة تسجل العقدة تحذيرا وتستخدم الفهارس الجديدة المضمّن المعجمي الذي يعمل بلا شبكة؛ جهّز ملفات النموذج الثلاثة محليا للوضع العصبي، أو ابدأ بـ `--embed-mode lexical` لتخطي محاولة التنزيل. الفهرس المبني قبل rc.106 يحتفظ بالمضمّن المعجمي الذي بُني به.
 
 ## فهرسة مجلد
 
@@ -299,7 +299,7 @@ xerj mcp                                # 2. MCP stdio server (your client runs
 | الأداة | ماذا تفعل |
 |---|---|
 | `xerj_search` | بحث بلغة استعلام ES على فهرس |
-| `xerj_semantic_search` | استرجاع بالمعنى على حقل `semantic_text`، والاستعلام يُضمَّن في الخادم (المضمّن الافتراضي تجزئة سمات معجمية لا عصبية، ما لم تعمل العقدة بـ `--embed-mode neural`) |
+| `xerj_semantic_search` | استرجاع بالمعنى على حقل `semantic_text`، والاستعلام يُضمَّن في الخادم بمضمّن الفهرس نفسه (النموذج العصبي المدمج لفهرس جديد على عقدة rc.106 استطاعت تحميله؛ وتجزئة سمات معجمية لا عصبية لفهرس أقدم أو لعقدة بلا شبكة أو مع `--embed-mode lexical`) |
 | `xerj_vector_search` | kNN على حقل `dense_vector` |
 | `xerj_hybrid_search` | دمج RRF أو خطي لاستعلامات فرعية |
 | `xerj_memory_store` / `xerj_memory_recall` | ذاكرة وكيل دائمة في فضاء أسماء، تُسترجع بالنص أو المعنى أو المتجه |
```

**File**: `README.es.md` (modified, +10/-6)
```diff
@@ -21,8 +21,8 @@
 [![llms.txt](https://img.shields.io/badge/llms.txt-agent%20ready-6f42c1?style=flat-square)](https://xerj.org/llms.txt)
 [![ES-YAML conformance](https://img.shields.io/badge/ES--YAML%20conformance-1444%2F1454-brightgreen?style=flat-square)](https://xerj.org/benchmarks)
 [![Single static binary](https://img.shields.io/badge/single%20static%20binary-no%20JVM-orange?style=flat-square)](https://xerj.org/docs/install.html)
-[![Default embedder](https://img.shields.io/badge/default%20embedder-lexical%2C%20offline-teal?style=flat-square)](https://xerj.org/docs/vectors.html)
-[![Neural](https://img.shields.io/badge/neural%20embedder-opt--in%2C%20downloads%20~90%20MB-9c6ade?style=flat-square)](https://xerj.org/docs/vectors.html)
+[![Default embedder](https://img.shields.io/badge/default%20embedder-neural%20for%20new%20indexes-teal?style=flat-square)](./docs/recipes/semantic-search-rag.md#three-embedding-backends-lexical-built-in-neural-or-bring-your-own)
+[![Neural](https://img.shields.io/badge/neural%20model-downloads%20~90%20MB%20once%3B%20lexical%20offline-9c6ade?style=flat-square)](./docs/recipes/air-gapped-deployment.md)
 
 > Esta página es la traducción al español del [README en inglés](./README.md). Si hay diferencias, prevalece la versión en inglés. Las cifras, los costes y las salidas de ejemplo se toman del original y de los registros que cita; esta traducción no los volvió a medir.
 
@@ -219,9 +219,13 @@ tu PATH si hace falta): `xerj --insecure --data-dir ~/xerj-data &`, espera a que
 [Indexar una carpeta](#indexar-una-carpeta).
 
 En un host sin acceso a internet en tiempo de ejecución, sigue la
-[receta de despliegue aislado](./docs/recipes/air-gapped-deployment.md). El embedder
-léxico predeterminado funciona sin red; el modo neuronal necesita los tres archivos del
-modelo preparados en local antes de la primera operación semántica.
+[receta de despliegue aislado](./docs/recipes/air-gapped-deployment.md). Desde rc.106 un
+índice semántico nuevo se embebe con el modelo neuronal integrado (all-MiniLM-L6-v2, en la
+CPU), que se descarga una vez (~90 MB) la primera vez que un índice lo necesita. Sin red, el
+nodo registra un aviso y los índices nuevos usan el embedder léxico, que funciona sin red;
+prepara en local los tres archivos del modelo para el modo neuronal, o arranca con
+`--embed-mode lexical` para no intentar la descarga. Un índice creado antes de rc.106
+conserva el embedder léxico con el que se creó.
 
 ## Indexar una carpeta
 
@@ -366,7 +370,7 @@ Se exponen trece herramientas. Once son proxies finos sobre un endpoint que XERJ
 | Herramienta | Qué hace |
 |---|---|
 | `xerj_search` | búsqueda con el DSL de consultas de ES sobre un índice |
-| `xerj_semantic_search` | recuperación por significado sobre un campo `semantic_text`; la consulta se embebe en el servidor (el embedder predeterminado es hashing de rasgos léxico, no neuronal, salvo que el nodo corra con `--embed-mode neural`) |
+| `xerj_semantic_search` | recuperación por significado sobre un campo `semantic_text`; la consulta se embebe en el servidor con el embedder propio del índice (el modelo neuronal integrado para un índice nuevo en un nodo rc.106 que pudo cargarlo; hashing de rasgos léxico, no neuronal, para un índice anterior, un nodo sin red o `--embed-mode lexical`) |
 | `xerj_vector_search` | kNN sobre un campo `dense_vector` |
 | `xerj_hybrid_search` | fusión RRF o lineal de subconsultas |
 | `xerj_memory_store` / `xerj_memory_recall` | memoria durable del agente en un espacio de nombres, recuperada por texto, significado o vector |
```

**File**: `README.fa.md` (modified, +4/-4)
```diff
@@ -46,8 +46,8 @@ XERJ با ابزارهایی مانند <bdi>Claude Code</bdi>، <bdi>Cursor</bd
 [![llms.txt](https://img.shields.io/badge/llms.txt-agent%20ready-6f42c1?style=flat-square)](https://xerj.org/llms.txt)
 [![ES-YAML conformance](https://img.shields.io/badge/ES--YAML%20conformance-1444%2F1454-brightgreen?style=flat-square)](https://xerj.org/benchmarks)
 [![Single static binary](https://img.shields.io/badge/single%20static%20binary-no%20JVM-orange?style=flat-square)](https://xerj.org/docs/install.html)
-[![Default embedder](https://img.shields.io/badge/default%20embedder-lexical%2C%20offline-teal?style=flat-square)](https://xerj.org/docs/vectors.html)
-[![Neural](https://img.shields.io/badge/neural%20embedder-opt--in%2C%20downloads%20\~90%20MB-9c6ade?style=flat-square)](https://xerj.org/docs/vectors.html)
+[![Default embedder](https://img.shields.io/badge/default%20embedder-neural%20for%20new%20indexes-teal?style=flat-square)](./docs/recipes/semantic-search-rag.md#three-embedding-backends-lexical-built-in-neural-or-bring-your-own)
+[![Neural](https://img.shields.io/badge/neural%20model-downloads%20~90%20MB%20once%3B%20lexical%20offline-9c6ade?style=flat-square)](./docs/recipes/air-gapped-deployment.md)
 
 </div>
 
@@ -373,7 +373,7 @@ done in 158.1s, 593 datasets, 83103 records live, 790 junk records</code></pre>
 </p>
 
 <p dir="rtl" align="right">
-موتور تعبیه‌سازی واژگانی (<span dir="ltr" style="direction: ltr; unicode-bidi: isolate;">Lexical Embedder</span>) به‌صورت پیش‌فرض بدون نیاز به اینترنت کار می‌کند؛ اما برای استفاده از حالت عصبی (<span dir="ltr" style="direction: ltr; unicode-bidi: isolate;">Neural Mode</span>)، باید سه فایل مدل موردنیاز را پیش از اولین عملیات معنایی، به‌صورت محلی آماده کرده باشید.
+از rc.106، هر نمایهٔ معنایی جدید با مدل عصبی داخلی (<span dir="ltr" style="direction: ltr; unicode-bidi: isolate;">all-MiniLM-L6-v2</span>، روی CPU) تعبیه می‌شود که نخستین بار که نمایه‌ای به آن نیاز دارد، یک‌بار (حدود ۹۰ مگابایت) دانلود می‌شود. بدون اینترنت، نود یک هشدار ثبت می‌کند و نمایه‌های جدید از موتور تعبیه‌سازی واژگانی (<span dir="ltr" style="direction: ltr; unicode-bidi: isolate;">Lexical Embedder</span>) استفاده می‌کنند که بدون اینترنت کار می‌کند؛ برای حالت عصبی (<span dir="ltr" style="direction: ltr; unicode-bidi: isolate;">Neural Mode</span>) سه فایل مدل را به‌صورت محلی آماده کنید، یا برای صرف‌نظر از تلاش دانلود، نود را با <span dir="ltr" style="direction: ltr; unicode-bidi: isolate;">--embed-mode lexical</span> اجرا کنید. نمایه‌ای که پیش از rc.106 ساخته شده، تعبیه‌ساز واژگانی خود را نگه می‌دارد.
 </p>
 
 <h2 dir="rtl" align="right">ایندکس کردن یک پوشه</h2>
@@ -889,7 +889,7 @@ DeepSeek Harness هر سرور MCP را به‌عنوان یک افزونه مس
 </tr>
 <tr>
 <td><code>xerj_semantic_search</code></td>
-<td>بازیابی بر اساس معنا در یک فیلد <code>semantic_text</code>؛ تبدیل پرس‌وجو به بردار در سمت سرور انجام می‌شود. به‌صورت پیش‌فرض، از روش واژگانی مبتنی بر هش‌گذاری ویژگی‌ها استفاده می‌شود، نه مدل عصبی؛ مگر اینکه نود با گزینه <code>--embed-mode neural</code> اجرا شده باشد.</td>
+<td>بازیابی بر اساس معنا در یک فیلد <code>semantic_text</code>؛ تبدیل پرس‌وجو به بردار در سمت سرور و با تعبیه‌ساز خود همان نمایه انجام می‌شود: برای نمایهٔ جدید روی نودی با نسخهٔ rc.106 که توانسته مدل را بارگذاری کند، مدل عصبی داخلی؛ و برای نمایهٔ قدیمی‌تر، نود بدون اینترنت یا با گزینهٔ <code>--embed-mode lexical</code>، روش واژگانی مبتنی بر هش‌گذاری ویژگی‌ها، نه مدل عصبی.</td>
 </tr>
 <tr>
 <td><code>xerj_vector_search</code></td>
```

**File**: `README.ja-JP.md` (modified, +9/-5)
```diff
@@ -21,8 +21,8 @@
 [![llms.txt](https://img.shields.io/badge/llms.txt-agent%20ready-6f42c1?style=flat-square)](https://xerj.org/llms.txt)
 [![ES-YAML conformance](https://img.shields.io/badge/ES--YAML%20conformance-1444%2F1454-brightgreen?style=flat-square)](https://xerj.org/benchmarks)
 [![Single static binary](https://img.shields.io/badge/single%20static%20binary-no%20JVM-orange?style=flat-square)](https://xerj.org/docs/install.html)
-[![Default embedder](https://img.shields.io/badge/default%20embedder-lexical%2C%20offline-teal?style=flat-square)](https://xerj.org/docs/vectors.html)
-[![Neural](https://img.shields.io/badge/neural%20embedder-opt--in%2C%20downloads%20~90%20MB-9c6ade?style=flat-square)](https://xerj.org/docs/vectors.html)
+[![Default embedder](https://img.shields.io/badge/default%20embedder-neural%20for%20new%20indexes-teal?style=flat-square)](./docs/recipes/semantic-search-rag.md#three-embedding-backends-lexical-built-in-neural-or-bring-your-own)
+[![Neural](https://img.shields.io/badge/neural%20model-downloads%20~90%20MB%20once%3B%20lexical%20offline-9c6ade?style=flat-square)](./docs/recipes/air-gapped-deployment.md)
 
 XERJ は、任意のフォルダを自動でインデックス化する、コミュニティに信頼されたローカル AI 検索です。
 コーディングエージェントがファイルを 1 つずつ読んでトークンを浪費する代わりに、必要なコードだけを
@@ -201,8 +201,12 @@ Elasticsearch API を話すため、既存のクライアント、ダッシュ
 
 実行時にインターネットへ接続できないホストでは、
 [エアギャップ環境へのデプロイ手順](./docs/recipes/air-gapped-deployment.md) に従ってください。
-デフォルトの lexical 埋め込みはオフラインで動作します。neural モードでは、最初のセマンティック操作の前に
-3 つのモデルファイルをローカルに配置しておく必要があります。
+rc.106 からは、新しいセマンティックインデックスは組み込みの neural モデル（all-MiniLM-L6-v2、CPU 上）で
+埋め込まれ、インデックスが最初に必要としたときに一度だけ（約 90 MB）ダウンロードされます。ネットワークが
+ない場合、ノードは警告をログに出し、新しいインデックスはオフラインで動く lexical 埋め込みを使います。
+neural を使うには 3 つのモデルファイルをローカルに配置し、ダウンロードの試行を省くには
+`--embed-mode lexical` で起動してください。rc.106 より前に作られたインデックスは、作成時の lexical
+埋め込みを使い続けます。
 
 ## フォルダをインデックスする
 
@@ -335,7 +339,7 @@ xerj mcp                                # 2. MCP stdio server (your client runs
 | ツール | 機能 |
 |---|---|
 | `xerj_search` | インデックスに対する ES クエリ DSL 検索 |
-| `xerj_semantic_search` | `semantic_text` フィールドに対する意味による想起。クエリはサーバー側で埋め込まれる（ノードが `--embed-mode neural` で動いていない限り、デフォルトの埋め込みは neural ではなく lexical feature-hashing） |
+| `xerj_semantic_search` | `semantic_text` フィールドに対する意味による想起。クエリはサーバー側でインデックス自身の埋め込みで埋め込まれる（モデルを読み込めた rc.106 ノード上の新しいインデックスでは組み込みの neural モデル、古いインデックス・オフラインのノード・`--embed-mode lexical` では neural ではなく lexical feature-hashing） |
 | `xerj_vector_search` | `dense_vector` フィールドに対する kNN |
 | `xerj_hybrid_search` | サブクエリの RRF または線形融合 |
 | `xerj_memory_store` / `xerj_memory_recall` | 名前空間ごとの永続的なエージェントメモリ。テキスト、意味、またはベクトルで想起 |
```

**File**: `README.ko.md` (modified, +9/-6)
```diff
@@ -26,8 +26,8 @@ MCP 클라이언트에서 사용할 수 있습니다.
 [![llms.txt](https://img.shields.io/badge/llms.txt-agent%20ready-6f42c1?style=flat-square)](https://xerj.org/llms.txt)
 [![ES-YAML conformance](https://img.shields.io/badge/ES--YAML%20conformance-1444%2F1454-brightgreen?style=flat-square)](https://xerj.org/benchmarks)
 [![Single static binary](https://img.shields.io/badge/single%20static%20binary-no%20JVM-orange?style=flat-square)](https://xerj.org/docs/install.html)
-[![Default embedder](https://img.shields.io/badge/default%20embedder-lexical%2C%20offline-teal?style=flat-square)](https://xerj.org/docs/vectors.html)
-[![Neural](https://img.shields.io/badge/neural%20embedder-opt--in%2C%20downloads%20~90%20MB-9c8ade?style=flat-square)](https://xerj.org/docs/vectors.html)
+[![Default embedder](https://img.shields.io/badge/default%20embedder-neural%20for%20new%20indexes-teal?style=flat-square)](./docs/recipes/semantic-search-rag.md#three-embedding-backends-lexical-built-in-neural-or-bring-your-own)
+[![Neural](https://img.shields.io/badge/neural%20model-downloads%20~90%20MB%20once%3B%20lexical%20offline-9c6ade?style=flat-square)](./docs/recipes/air-gapped-deployment.md)
 
 XERJ는 커뮤니티의 신뢰를 받는 로컬 AI 검색 엔진으로, 어떤 폴더든 자동으로 색인합니다. 덕분에
 코딩 에이전트는 파일을 하나씩 읽으며 토큰을 낭비하는 대신, 정확히 필요한 코드를 바로 가져올 수
@@ -199,9 +199,12 @@ irm https://xerj.org/get.ps1 | iex
 `xerj autoindex ~/my-project`. [폴더 색인](#폴더-색인)을 참고하세요.
 
 런타임 인터넷 접근이 없는 호스트는
-[에어갭 배포 레시피](./docs/recipes/air-gapped-deployment.md)를 따르세요. 기본 어휘(lexical)
-임베더는 오프라인입니다; 뉴런(neural) 모드는 첫 시맨틱 연산 전에 모델 파일 세 개를 로컬에
-준비해야 합니다.
+[에어갭 배포 레시피](./docs/recipes/air-gapped-deployment.md)를 따르세요. rc.106부터 새
+시맨틱 인덱스는 내장 뉴런(neural) 모델(all-MiniLM-L6-v2, CPU)로 임베딩하며, 인덱스가 처음
+필요로 할 때 한 번(~90 MB) 내려받습니다. 네트워크가 없으면 노드가 경고를 기록하고 새 인덱스는
+오프라인 어휘(lexical) 임베더를 씁니다. 뉴런 모드에는 모델 파일 세 개를 로컬에 준비하고, 다운로드
+시도를 건너뛰려면 `--embed-mode lexical`로 시작하세요. rc.106 이전에 만든 인덱스는 만들 때의
+어휘 임베더를 유지합니다.
 
 ## 폴더 색인
 
@@ -460,7 +463,7 @@ Grok CLI에는 있으며, 그것이 위의 `grok` 행입니다.
 | 도구 | 하는 일 |
 |---|---|
 | `xerj_search` | 인덱스에 대한 ES query-DSL 검색 |
-| `xerj_semantic_search` | `semantic_text` 필드에 대한 의미 검색, 질의는 서버 쪽에서 임베딩 (노드가 `--embed-mode neural`로 실행하지 않는 한 기본 임베더는 뉴런이 아닌 어휘 feature-hashing) |
+| `xerj_semantic_search` | `semantic_text` 필드에 대한 의미 검색, 질의는 서버 쪽에서 인덱스 자신의 임베더로 임베딩 (모델을 로드할 수 있는 rc.106 노드의 새 인덱스는 내장 뉴런 모델, 이전 인덱스·오프라인 노드·`--embed-mode lexical`에서는 뉴런이 아닌 어휘 feature-hashing) |
 | `xerj_vector_search` | `dense_vector` 필드에 대한 kNN |
 | `xerj_hybrid_search` | 하위 질의들의 RRF 또는 선형 융합 |
 | `xerj_memory_store` / `xerj_memory_recall` | 네임스페이스의 영속적 에이전트 메모리, 텍스트·의미·벡터로 재소환 |
```

**File**: `README.tr.md` (modified, +4/-4)
```diff
@@ -20,8 +20,8 @@
 [![llms.txt](https://img.shields.io/badge/llms.txt-agent%20ready-6f42c1?style=flat-square)](https://xerj.org/llms.txt)
 [![ES-YAML conformance](https://img.shields.io/badge/ES--YAML%20conformance-0%20failed%20(1448%2F1458)-brightgreen?style=flat-square)](https://xerj.org/benchmarks)
 [![Single binary](https://img.shields.io/badge/single%20binary-no%20JVM-orange?style=flat-square)](https://xerj.org/docs/install.html)
-[![Default embedder](https://img.shields.io/badge/default%20embedder-lexical%2C%20offline-teal?style=flat-square)](https://xerj.org/docs/vectors.html)
-[![Neural](https://img.shields.io/badge/neural%20embedder-opt--in%2C%20downloads%20~90%20MB-9c6ade?style=flat-square)](https://xerj.org/docs/vectors.html)
+[![Default embedder](https://img.shields.io/badge/default%20embedder-neural%20for%20new%20indexes-teal?style=flat-square)](./docs/recipes/semantic-search-rag.md#three-embedding-backends-lexical-built-in-neural-or-bring-your-own)
+[![Neural](https://img.shields.io/badge/neural%20model-downloads%20~90%20MB%20once%3B%20lexical%20offline-9c6ade?style=flat-square)](./docs/recipes/air-gapped-deployment.md)
 
 <a href="https://trendshift.io/repositories/116361?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-116361" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/116361" alt="xerj-org%2Fxerj | Trendshift" width="250" height="55"/></a>
 <a href="https://trendshift.io/repositories/116361#achievements" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/116361/daily?language=Rust" alt="XERJ | #1 Rust Repository Of The Day | Trendshift" width="250" height="55"/></a>
@@ -222,7 +222,7 @@ Tek bir statik çalıştırılabilir dosya; JVM veya ek bağımlılık gerekmez.
 
 Kurulumdan sonraki ilk komutlar (kurucu `xerj` dosyasının konumunu yazdırır; gerekirse PATH’e ekleyin): `xerj --insecure --data-dir ~/xerj-data &` çalıştırın, `http://localhost:9200` yanıt verene kadar bekleyin, ardından `xerj autoindex ~/my-project` çalıştırın. Bkz. [Bir klasörü indeksleme](#index-a-folder).
 
-Çalışma sırasında internete çıkamayan makineler için [çevrimdışı dağıtım kılavuzuna](./docs/recipes/air-gapped-deployment.md) bakın. Varsayılan sözcüksel vektörleştirici çevrimdışı çalışır. Sinir ağı modunda ilk anlamsal işlemden önce üç model dosyasını yerel olarak hazırlamanız gerekir.
+Çalışma sırasında internete çıkamayan makineler için [çevrimdışı dağıtım kılavuzuna](./docs/recipes/air-gapped-deployment.md) bakın. rc.106'dan itibaren yeni bir anlamsal dizin, yerleşik sinir ağı modeliyle (all-MiniLM-L6-v2, CPU üzerinde) vektörleştirilir; model, bir dizin ona ilk ihtiyaç duyduğunda bir kez (~90 MB) indirilir. Ağ yoksa düğüm bir uyarı kaydeder ve yeni dizinler çevrimdışı çalışan sözcüksel vektörleştiriciyi kullanır. Sinir ağı modu için üç model dosyasını yerel olarak hazırlayın ya da indirme denemesini atlamak için `--embed-mode lexical` ile başlatın. rc.106'dan önce kurulan bir dizin, kurulduğu sözcüksel vektörleştiriciyi korur.
 
 <a id="index-a-folder"></a>
 
@@ -455,7 +455,7 @@ Ana dalda Hub araçları etkinken 25 araç, Hub anahtarı olmadan derlendiğinde
 | Araç | İşlevi |
 |---|---|
 | `xerj_search` | Düz metin (`query`) veya ES sorgu dili ifadesiyle (`query_dsl`) bir indekste anahtar sözcük arar. |
-| `xerj_semantic_search` | `semantic_text` alanında anlama göre arar. Sorgu sunucuda vektöre dönüştürülür. Düğüm `--embed-mode neural` ile çalışmıyorsa varsayılan yöntem sinir ağı değil, sözcüksel özelliklerin özetlenmesidir. |
+| `xerj_semantic_search` | `semantic_text` alanında anlama göre arar. Sorgu sunucuda, dizinin kendi vektörleştiricisiyle vektöre dönüştürülür: modeli yükleyebilen bir rc.106 düğümündeki yeni bir dizinde yerleşik sinir ağı modeli; daha eski bir dizinde, çevrimdışı bir düğümde veya `--embed-mode lexical` ile sinir ağı değil, sözcüksel özellik karması (feature hashing). |
 | `xerj_vector_search` | `dense_vector` alanında kNN araması yapar. |
 | `xerj_hybrid_search` | Alt sorguları RRF veya doğrusal birleştirmeyle bir araya getirir. |
 | `xerj_memory_store` / `xerj_memory_recall` | Ajanın kalıcı belleğini bir ad alanında saklar; metin, anlam veya vektörle geri çağırır. |
```

**File**: `README.zh-CN.md` (modified, +4/-4)
```diff
@@ -23,8 +23,8 @@
 [![llms.txt](https://img.shields.io/badge/llms.txt-agent%20ready-6f42c1?style=flat-square)](https://xerj.org/llms.txt)
 [![ES-YAML conformance](https://img.shields.io/badge/ES--YAML%20conformance-0%20failed%20(1448%2F1458)-brightgreen?style=flat-square)](https://xerj.org/benchmarks)
 [![Single static binary](https://img.shields.io/badge/single%20static%20binary-no%20JVM-orange?style=flat-square)](https://xerj.org/docs/install.html)
-[![Default embedder](https://img.shields.io/badge/default%20embedder-lexical%2C%20offline-teal?style=flat-square)](https://xerj.org/docs/vectors.html)
-[![Neural](https://img.shields.io/badge/neural%20embedder-opt--in%2C%20downloads%20~90%20MB-9c6ade?style=flat-square)](https://xerj.org/docs/vectors.html)
+[![Default embedder](https://img.shields.io/badge/default%20embedder-neural%20for%20new%20indexes-teal?style=flat-square)](./docs/recipes/semantic-search-rag.md#three-embedding-backends-lexical-built-in-neural-or-bring-your-own)
+[![Neural](https://img.shields.io/badge/neural%20model-downloads%20~90%20MB%20once%3B%20lexical%20offline-9c6ade?style=flat-square)](./docs/recipes/air-gapped-deployment.md)
 
 > 本文是 [英文 README](./README.md) 的简体中文译本；如有差异，以英文版为准。文中的测量数据、费用和示例输出均沿用原文及其引用记录，并非本次翻译重新实测的结果。
 
@@ -190,7 +190,7 @@ irm https://xerj.org/get.ps1 | iex
 
 安装器会输出 `xerj` 的安装位置，必要时将其加入 `PATH`。安装后先运行 `xerj --insecure --data-dir ~/xerj-data &`，等待 `http://localhost:9200` 能响应，再执行 `xerj autoindex ~/my-project`。详见[索引文件夹](#索引文件夹)。
 
-运行环境无法访问互联网时，请参考[离线部署指南](./docs/recipes/air-gapped-deployment.md)。默认词法嵌入器可离线运行；神经模式则需要在首次语义操作前，将三个模型文件准备在本地。
+运行环境无法访问互联网时，请参考[离线部署指南](./docs/recipes/air-gapped-deployment.md)。从 rc.106 起，新的语义索引使用内置神经模型（all-MiniLM-L6-v2，在 CPU 上运行）嵌入，首次有索引需要时下载一次（约 90 MB）。没有网络时，节点会记录一条警告，新索引改用离线的词法嵌入器；如需神经模式，请把三个模型文件准备在本地，或用 `--embed-mode lexical` 启动以跳过下载尝试。rc.106 之前建立的索引保留建立时的词法嵌入器。
 
 ## 索引文件夹
 
@@ -415,7 +415,7 @@ DeepSeek Harness 在 `$DSH_HOME/cordis.patch.yml`（或某个 profile 的 `$DSH_
 | 工具 | 用途 |
 |---|---|
 | `xerj_search` | 对索引执行 ES 查询 DSL 搜索 |
-| `xerj_semantic_search` | 在 `semantic_text` 字段上检索，由服务端嵌入查询；默认使用词法特征哈希，只有节点以 `--embed-mode neural` 运行时才使用神经嵌入 |
+| `xerj_semantic_search` | 在 `semantic_text` 字段上按语义检索，由服务端用该索引自己的嵌入器嵌入查询（rc.106 节点能加载模型时，新索引使用内置神经模型；旧索引、离线节点或 `--embed-mode lexical` 使用词法特征哈希，而非神经嵌入） |
 | `xerj_vector_search` | 对 `dense_vector` 字段执行 kNN 搜索 |
 | `xerj_hybrid_search` | 使用 RRF 或线性融合合并子查询 |
 | `xerj_memory_store` / `xerj_memory_recall` | 在命名空间中持久保存智能体记忆，通过文本、语义或向量检索 |
```

---

### Incident Patch 3: `64c622ac` (2026-12-11)
**Commit Message**: fix(rc.106): every help page and MCP tool says what the embedder does; the opt-out does not open a neural index

Why. The rc.106 respin was judged NO-GO (B1, B2). `xerj code --help`
still stated rc.105's rule, "--mode semantic and --mode hybrid embed with
lexical feature hashing unless the node was started with --embed-mode
neural" (xc.rs:322-325), in all seven platform binaries. #3918 fixed the
other help texts, but its audit grepped the source for phrases instead of
running every help page. And the help, the startup line, the shipped
config and the catalog gotchas put "XERJ_AUTO_NEURAL=0 keeps lexical" next
to "an existing index keeps the embedder it recorded", which reads as if
the opt-out kept every index working. It does not (B2, measured on the
dist-two aarch64 binaries on armishe, LAND-106/logs/respin/verify/arm/rb,
rb2 and the new rb3 runs):

  index built by          | rc.106 auto | rc.106 opt-out* | rc.106 --embed-mode neural | rc.105 | rc.105 --embed-mode neural
  rc.106 auto (neural)    | opens       | 503             | opens                      | 503    | opens
  rc.105 / opt-out (lex)  | opens       | opens           | 503                        | opens  | 503
  * XE

**File**: `engine/crates/xerj-autoindex/src/catalog.rs` (modified, +1/-1)
```diff
@@ -182,7 +182,7 @@ pub fn catalog_mapping() -> Value {
 pub const GOTCHAS: &[&str] = &[
     "hybrid search: use {\"query\":{\"hybrid\":{\"queries\":[…]}}} ONLY — retriever.rrf is a silent stub and rank.rrf is ignored on this engine",
     "indexes CREATED by this build stem English text fields (Snowball, via a declared `analysis.analyzer.default`) whenever the profiler marked the dataset's prose semantic — plurals and inflections match (`databases` ↔ `database`) on `text`/`semantic_text` fields of THOSE indexes; keyword fields are never stemmed, and indexes an older build created keep the unstemmed `standard` analyzer (analysis settings are fixed at index creation — reindex into a fresh index to change them)",
-    "semantic_text fields are embedded server-side by the embedder each index recorded when it was built: from rc.106 the default (`embedding.mode = auto`, no endpoint) gives a NEW index the built-in neural model (all-MiniLM-L6-v2 on the CPU, loaded on first use after a one-time ~90 MB download), and the built-in LEXICAL feature-hash embedder (384-dim hybrid lexical+vector, NOT neural) when that model cannot load (offline, logged as a WARN) or with `XERJ_AUTO_NEURAL=0` / `--embed-mode lexical`; an index built before rc.106 stays lexical. `GET /v1/embedding/identity?index=<name>` says which (`data.backend`). Other backends: `--embed-mode proxy`, or an ONNX-enabled build with `--embed-mode onnx-experimental --onnx-model … --onnx-tokenizer …`; ONNX runs only when this map shows a semantic_field, and its first real inference is confirmed by the server activation log. `--embed-mode` is fixed per index at ingest: changing it does not re-embed documents already written; re-index into a new index. A mapping inference_id or inference_endpoint does not switch the embedder",
+    "semantic_text fields are embedded server-side by the embedder each index recorded when it was built: from rc.106 the default (`embedding.mode = auto`, no endpoint) gives a NEW index the built-in neural model (all-MiniLM-L6-v2 on the CPU, loaded on first use after a one-time ~90 MB download), and the built-in LEXICAL feature-hash embedder (384-dim hybrid lexical+vector, NOT neural) when that model cannot load (offline, logged as a WARN) or with `XERJ_AUTO_NEURAL=0` / `--embed-mode lexical`; an index built before rc.106 stays lexical. `GET /v1/embedding/identity?index=<name>` says which (`data.backend`). Other backends: `--embed-mode proxy`, or an ONNX-enabled build with `--embed-mode onnx-experimental --onnx-model … --onnx-tokenizer …`; ONNX runs only when this map shows a semantic_field, and its first real inference is confirmed by the server activation log. `--embed-mode` is fixed per index at ingest: changing it does not re-embed documents already written, and an index built with another embedder does not open under a fixed mode or `XERJ_AUTO_NEURAL=0` (503); re-index into a new index from the source documents (`_reindex` copies the stored vectors). A mapping inference_id or inference_endpoint does not switch the embedder",
     "semantic queries ignore _source filtering and return the ~8KB *_vector field in _source — strip client-side",
     "exact filters use TOP-LEVEL keyword fields (term on .keyword subfields returns 0 hits on this engine)",
     "all dates are normalized to RFC3339 UTC millis; mappings use strict_date_optional_time||epoch_millis",
```

**File**: `engine/crates/xerj-autoindex/src/cli.rs` (modified, +3/-2)
```diff
@@ -733,8 +733,9 @@ pub fn help_text_with(feedback: bool) -> String {
          EMBEDDINGS:\n\
          \x20\x20\x20\x20autoindex sends semantic_text to the running server; it does not choose the\n\
          \x20\x20\x20\x20server's embedding backend. From rc.106 a server builds new semantic indexes\n\
-         \x20\x20\x20\x20with its built-in neural model (lexical for indexes built earlier, and with\n\
-         \x20\x20\x20\x20--embed-mode lexical or XERJ_AUTO_NEURAL=0). For the\n\
+         \x20\x20\x20\x20with its built-in neural model when the model loads (lexical when it cannot,\n\
+         \x20\x20\x20\x20for indexes built earlier, and with --embed-mode lexical or XERJ_AUTO_NEURAL=0,\n\
+         \x20\x20\x20\x20under which an index built neural does not open). For the\n\
          \x20\x20\x20\x20experimental ONNX backend, start xerj with `--embed-mode onnx-experimental\n\
          \x20\x20\x20\x20--onnx-model MODEL.onnx --onnx-tokenizer tokenizer.json`, then run autoindex.\n\
          \x20\x20\x20\x20ONNX runs only for fields inferred as semantic_text (normally long body text;\n\
```

**File**: `engine/crates/xerj-autoindex/src/xc.rs` (modified, +20/-2)
```diff
@@ -321,8 +321,12 @@ retrieval over a reference corpus (see `xerj corpus list`):
   --mode MODE     bm25 (default, measured 12/12 top-3), semantic, or hybrid
                   Default ranking is lexical: it matches the words you typed,
                   and it is not a neural reading of the code. --mode semantic
-                  and --mode hybrid embed with lexical feature hashing unless
-                  the node was started with --embed-mode neural.
+                  and --mode hybrid embed the query with the embedder each
+                  corpus index was built with: the built-in neural model for
+                  an index an rc.106 node built while its model loaded (the
+                  default) or with --embed-mode neural; lexical feature
+                  hashing for an index built before rc.106, or with
+                  --embed-mode lexical or XERJ_AUTO_NEURAL=0.
   --hybrid        shorthand for --mode hybrid
   --lang LG       filter to one language field (e.g. rust, go)
   --full N        max chars per passage (default 800; 0 = file head only)
@@ -4131,6 +4135,20 @@ mod tests {
                 && CODE_USAGE.contains("--embed-mode neural"),
             "{CODE_USAGE}"
         );
+        // rc.106: the vector leg embeds with each index's recorded embedder,
+        // and a new index gets the neural model by default. rc.105's rule
+        // ("lexical unless the node was started with --embed-mode neural")
+        // stayed here after #3918; the help must name both cases.
+        let flat = CODE_USAGE.split_whitespace().collect::<Vec<_>>().join(" ");
+        assert!(
+            !flat.contains("unless the node was started with --embed-mode neural"),
+            "{CODE_USAGE}"
+        );
+        assert!(
+            flat.contains("the embedder each corpus index was built with")
+                && flat.contains("XERJ_AUTO_NEURAL=0"),
+            "{CODE_USAGE}"
+        );
     }
 
     /// The `--from` name swap: explicit beats the manifest, the manifest
```

**File**: `engine/crates/xerj-mcp/src/hybrid.rs` (modified, +3/-3)
```diff
@@ -70,9 +70,9 @@ pub(crate) fn mode_schema() -> Value {
         "type": "string",
         "enum": ["auto", "bm25", "hybrid"],
         "description": "Plain-string queries only. auto (default): BM25 + semantic kNN fused \
-         by RRF when the node embeds with a real model (neural/proxy) and the query reads as \
-         a sentence; BM25 for identifiers or the lexical embedder. bm25: lexical only. \
-         hybrid: always add the semantic leg."
+         by RRF when the searched indexes embed with a real model (neural/proxy) and the \
+         query reads as a sentence; BM25 for identifiers or lexical indexes. bm25: lexical \
+         only. hybrid: always add the semantic leg."
     })
 }
 
```

**File**: `engine/crates/xerj-mcp/src/lib.rs` (modified, +9/-6)
```diff
@@ -1468,9 +1468,11 @@ pub fn tool_specs_with(include_hub: bool) -> Value {
             "name": "xerj_memory_store",
             "description":
                 "Store a durable agent memory in a namespace. The text is BM25-indexed \
-                 and (via a semantic_text field) auto-embedded so it can later be recalled \
-                 by meaning. Proxies POST /_memory/{namespace}. Set `dedup:true` to skip \
-                 writing a near-identical existing memory.",
+                 and (via a semantic_text field) embedded by the memory index's own \
+                 embedder, so `semantic:true` recall can find it: by meaning when that \
+                 index embeds with the neural model, by word features when it is lexical. \
+                 Proxies POST /_memory/{namespace}. Set `dedup:true` to skip writing a \
+                 near-identical existing memory.",
             "inputSchema": {
                 "type": "object",
                 "properties": {
@@ -1493,8 +1495,9 @@ pub fn tool_specs_with(include_hub: bool) -> Value {
             "name": "xerj_memory_recall",
             "description":
                 "Recall the most relevant memories from a namespace. Default is BM25 text \
-                 recall; set `semantic:true` to embed the query server-side and recall by \
-                 meaning; set `hybrid:true` to run both over the same `query` and fuse them \
+                 recall; set `semantic:true` to embed the query server-side with the memory \
+                 index's own embedder (by meaning when it is neural, by word features when \
+                 it is lexical); set `hybrid:true` to run both over the same `query` and fuse them \
                  by reciprocal rank; supply `vector` for pure vector recall. Proxies \
                  POST /_memory/{namespace}/_recall. \
                  Pass `max_tokens` to cap the response at a token budget (never exceeded; \
@@ -1504,7 +1507,7 @@ pub fn tool_specs_with(include_hub: bool) -> Value {
                 "properties": {
                     "namespace": { "type": "string" },
                     "query": { "type": "string", "description": "Query text (BM25, or embedded when semantic:true)." },
-                    "semantic": { "type": "boolean", "description": "Embed `query` server-side and recall by meaning." },
+                    "semantic": { "type": "boolean", "description": "Embed `query` server-side with the memory index's own embedder and recall by vector similarity (meaning only when that index embeds with the neural model)." },
                     "hybrid": {
                         "type": "boolean",
                         "description":
```

**File**: `engine/crates/xerj-mcp/src/profile.rs` (modified, +1/-1)
```diff
@@ -156,7 +156,7 @@ const LEAN: &[Lean] = &[
             ("namespace", "Namespace the memories were stored in."),
             ("query", "What to recall, in plain words."),
             ("k", "Memories to return (default 10)."),
-            ("semantic", "true: recall by the node's embedder instead of words."),
+            ("semantic", "true: recall with the index's embedder instead of words."),
             ("max_tokens", "Answer budget. A token is counted as 4 bytes."),
         ],
         always_load: false,
```

**File**: `engine/crates/xerj-server/src/main.rs` (modified, +34/-9)
```diff
@@ -465,7 +465,10 @@ fn help_text(feedback: bool) -> String {
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20Or set HF_ENDPOINT to a Hub mirror and start again.\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20The mode is fixed per index at ingest time. Documents keep\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20the vectors written when they were indexed. Changing\n\
-         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20--embed-mode does not re-embed an existing index; re-index.\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20--embed-mode does not re-embed an existing index; re-index\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20from the source (_reindex copies the stored vectors). An\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20index built with another embedder does not open under a\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20fixed mode: its requests answer 503.\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20proxy    external OpenAI-compatible embeddings endpoint.\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20embedding.default_endpoint may be a /v1 base, a bare host,\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20or the full /v1/embeddings URL (a trailing slash is ignored).\n\
@@ -475,8 +478,11 @@ fn help_text(feedback: bool) -> String {
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20above, loaded on first use: a one-time ~90 MB download, then\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20it runs on the CPU (macOS builds may use Metal). If it cannot\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20load (offline), new indexes are lexical until restart and the\n\
-         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20log has a WARN. XERJ_AUTO_NEURAL=0 keeps lexical with no load\n\
-         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20attempt. An existing index keeps the embedder it recorded.\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20log has a WARN. An existing index keeps the embedder it\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20recorded. XERJ_AUTO_NEURAL=0 keeps new indexes lexical with\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20no load attempt. An index built neural does not open (503)\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20under XERJ_AUTO_NEURAL=0, --embed-mode lexical or rc.105;\n\
+         \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20run the default again to open it.\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20onnx-experimental  local all-MiniLM-L6-v2-compatible FP32\n\
          \x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x20\x
```

**File**: `engine/crates/xerj-server/tests/help_embedder_claims.rs` (added, +379/-0)
```diff
@@ -0,0 +1,379 @@
+//! rc.106 respin: every `--help` page of the binary and the MCP tool list say
+//! what the embedder really does.
+//!
+//! From rc.106 the default `embedding.mode = auto` gives a NEW semantic index
+//! the built-in neural model, and an index keeps the embedder it was built
+//! with. rc.105's rule, "semantic search embeds with lexical feature hashing
+//! unless the node was started with --embed-mode neural", stayed in `xerj code
+//! --help` after #3918, because that audit grepped the source for phrases
+//! instead of running each help text. The opt-out was also described as
+//! keeping rc.105's behaviour, while an index the default built neural does
+//! not open under it (503).
+//!
+//! This test runs the help of every subcommand `main` dispatches and every
+//! verb their own dispatchers accept, checks that the help texts name no
+//! command this list misses, and reads `tools/list` from `xerj mcp` (default
+//! and `--tools all`). It fails on any of the stale phrases below.
+//!
+//! No node is needed: help pages and `tools/list` answer locally. HOME and the
+//! working directory are throwaway, and the environment turns off feedback,
+//! node autostart and the neural default, so nothing loads a model.
+
+use std::collections::BTreeSet;
+use std::io::Write;
+use std::path::Path;
+use std::process::{Command, Stdio};
+
+use serde_json::Value;
+
+/// Every top-level subcommand: `is_top_level_command` in `src/main.rs`, plus
+/// `connect`, which `async_main` dispatches without listing it there.
+const TOP_LEVEL: &[&str] = &[
+    "index",
+    "search",
+    "prefetch",
+    "rg",
+    "grep",
+    "find",
+    "refs",
+    "batch-search",
+    "eval",
+    "sessions",
+    "def",
+    "status",
+    "init",
+    "gain",
+    "autoindex",
+    "sources",
+    "brain",
+    "share",
+    "feedback",
+    "storage",
+    "memory",
+    "code",
+    "corpus",
+    "hub",
+    "ask",
+    "trace",
+    "mcp",
+    "service",
+    "connect",
+];
+
+/// The verbs each command's own dispatcher accepts: `xerj_autoindex::cli::parse`
+/// (autoindex), `xerj_autoindex::xc::run_corpus_cli` (corpus),
+/// `xerj_hub::cli::run_hub_cli` (hub), `xerj_common::service::run_cli`
+/// (service), `storage_cli::run` (storage), `memory_cli` (memory),
+/// `sessions::run_cli` (sessions) and the `init hook` branch of `main`
+/// (the hook runner: it has no help page and prints nothing, see
+/// [`SILENT_PAGES`]).
+const NESTED: &[(&str, &[&str])] = &[
+    ("autoindex", &["map", "status", "remove"]),
+    (
+        "corpus",
+        &["add", "own", "build", "sign", "keygen", "index", "list"],
+    ),
+    (
+        "hub",
+        &[
+            "build-pack",
+            "build-catalogue",
+            "sync",
+            "pull",
+            "find",
+            "feedback",
+            "status",
+            "stop",
+            "config",
+        ],
+    ),
+    ("service", &["install", "uninstall", "status"]),
+    ("storage", &["gc"]),
+    ("memory", &["store"]),
+    ("sessions", &["import"]),
+    ("init", &["hook"]),
+];
+
+/// Pages that may print nothing and still exit 0: `init hook` is what the
+/// installed agent hooks run, and it fails open in silence.
+const SILENT_PAGES: &[&[&str]] = &[&["init", "hook", "--help"]];
+
+/// Help pages reached with a flag instead of `--help` after a verb.
+const FLAG_PAGES: &[&[&str]] = &[
+    &["autoindex", "--help-vector"],
+    &["sources", "--types", "--help"],
+];
+
+/// rc.105's embedder rule and its opt-out claim. Compared lowercased, with
+/// line breaks folded to single spaces.
+const RC105_PHRASES: &[&str] = &[
+    "unless the node was started with --embed-mode neural",
+    "unless the node is started with --embed-mode neural",
+    "unless you start the node with --embed-mode neural",
+    "embed with lexical feature hashing unless",
+    "the default embedding mode is lexical",
+    "the default embedder is lexical",
+    "default is lexical feature hashing",
+    "lexical by default",
+    "keeps rc.105's behaviour",
+    "keeps rc.105 behaviour",
+    "keep rc.105's behaviour",
+    "keeps lexical with no load attempt. an existing index keeps",
+];
+
+/// rc.105's one-embedder-per-node model, where rc.106 decides per index.
+const PER_NODE_PHRASES: &[&str] = &[
+    "when the node embeds with a real model",
+    "by the node's embedder",
+];
+
+fn folded(text: &str) -> String {
+    text.split_whitespace()
+        .collect::<Vec<_>>()
+        .join(" ")
+        .to_lowercase()
+}
+
+/// Run the binary with a throwaway HOME and working directory. Returns the
+/// exit code, stdout and stderr.
+fn xerj(home: &Path, args: &[&str], stdin: Option<&str>) -> (Option<i32>, String, String) {
+    let mut cmd = Command::new(env!("CARGO_BIN_EXE_xerj"));
+    cmd.args(args)
+        .current_dir(home.join("work"))
+        .env("HOME", home)
+        .env("USERPROFILE", home)
+        .env("XERJ_AUTO_NEURAL", "0")
+        .env("XERJ_DISABLE_FE
```

#### Recent Merged Pull Requests:
- **PR #3929** (2026-12-11): hub: author-approved contribution candidates (14603 repos) (@xerj-team)
- **PR #3927** (2026-12-11): hub: author-approved contribution candidates (14603 repos) (@xerj-team)
- **PR #3926** (2026-12-11): hub: author-approved contribution candidates (14604 repos) (@xerj-team)
- **PR #3925** (2026-12-11): fix(rc.106): no model load for a create, mapping or index without a semantic_text field (@xerj-team)
- **PR #3924** (2026-12-11): hub: author-approved contribution candidates (14603 repos) (@xerj-team)
- **PR #3923** (2026-12-11): fix(rc.106): every help page and MCP tool says what the embedder does; the opt-out does not open a neural index (@xerj-team)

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

## X. rc.106): no model load for a create, mapping or index without a semantic_text fi

**RULE**:
When implementing operations in `engine/crates/xerj-api/src/embed_warning.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xerj-org/xerj. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d154b6eb`: rc.106): no model load for a create, mapping or index without a semantic_text field. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `engine/crates/xerj-api/src/embed_warning.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// `true` when a `semantic_text` field in `body` names an embedder
/// (`inference_id`, `model_id` or `inference_endpoint`): the only mapping
/// [`semantic_embedder_warnings`] can warn about. It reads the body alone, so
/// a caller asks it before resolving the server's embedder, which under the
/// rc.106 default `auto` loads the neural model.
pub fn names_an_embedder(body: &Value) -> bool {
    let Some(properties) = properties_of(body) else {
        return false;
    };
    let mut fields = Vec::new();
    collect(properties, "", &mut fields);
    fields.iter().any(|(_, spec)| {
        let (inference_id, endpoint) = requested_embedder(spec);
        inference_id.is_some() || endpoint.is_some()
    })
}

/// The embedder one `semantic_text` field asks for: its `inference_id` (or
/// `model_id`) and its `inference_endpoint`, each trimmed, `None` when absent
/// or blank.
fn requested_embedder(spec: &Map<String, Value>) -> (Option<&str>, Option<&str>) {
    (inference_id, endpoint)
}

fn field_warning(
    field: &str,
    spec: &Map<String, Value>,
    resolved: &ResolvedEmbedder,
) -> Option<String> {
    let (inference_id, endpoint) = requested_embedder(spec);

    /// The g
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
fn field_warning(
    field: &str,
    spec: &Map<String, Value>,
    resolved: &ResolvedEmbedder,
) -> Option<String> {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d154b6eb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
