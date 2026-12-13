# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xerj-org-xerj-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org-xerj-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T15:50:28.895Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xerj-org-xerj-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org-xerj-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T15:50:28.895Z`  
> **Learning ID**: `LEARN-EVO-xerj-org-xerj-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xerj-org-xerj-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xerj-org-xerj-learnings.md`  
> **Source**: github ([https://github.com/xerj-org/xerj](https://github.com/xerj-org/xerj))  
> **Source Version**: `897e3b0d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T15:49:46.391Z  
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
> **Harvest Timestamp**: 2026-12-13T15:49:46.385Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xerj-org/xerj`
- **Description**: AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, agent memory and RAG. Elasticsearch-compatible API; Corpus Hub serves hundreds of reference memory corpora.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 27101 stars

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
- **Issue #3805** (2026-12-13): **[bug]: 一个文件刚更新，xerj正在创建索引，文件又更新了，于是xerj重新创建索引，此时xerj发现该文件的key已经存在，创建索引失败，反复尝试，反复失败，后续所有索引都无法再更新，整个索引库过期**
  *Symptoms*: ### XERJ version  1.0.0-rc.105  ### How did you install / run XERJ?  Prebuilt release binary  ### Operating system & architecture  Windows 10 x86_64  ### Steps to reproduce  ```shell 1. xerj运行中 2. 一个文件被更新，xerj的watch模式检测到文件更新，为它创建索引，索引尚未创建完成 3. 立即再更新刚才那个文件，xerj会重新创建索引，发现该文件的key已经存在，索引失败 watch: pass 0 FAILED after 73.0s: catalog projection contains duplicate document ID file:ms-v3:axf2-55afa01b91e8a622cf36fdb8514e5c23-276e 4. 后续整个代码仓库的所有文件都被此阻挡，无法再更新，整个代码仓库的索引过期 ```  ### Expected behavior  索引失效，因为一个文件高频反复修改，导致整个索引库失效。除了删除state目录重建索引，别无它法，重启xerj索引进程都没用。  ### Actual behavior  应当避免出现这种情况，能正常索引才对  ### Is this an Elasticsearch wire-compatibility divergence?  Unknown / not sure  ### Elasticsearch reference (if a compat divergence)  _No response_  ### Relevant logs  ```shell  ```  ### Confirmations  - [x] I searched existing issues and did not find a duplicate. - [x] I can reproduce this with a minimal example on a clean data directory.

- **Issue #3640** (2026-11-29): **keyword normalizer residuals after #3565: fields/docvalue_fields/sort values, query_string terms, nested template paths**
  *Symptoms*: Left out of #3565 (#3529) and listed in its body:  1. `fields` / `docvalue_fields` output and sort values can show the original value. ES shows the normalized one. 2. Terms in `query_string` and `simple_query_string` on a normalized keyword are not normalized. 3. Dynamic templates are applied only when a new top-level string maps to a normalized keyword. Object leaves, other mappings and `path_match` on nested paths are not applied. 4. Race: if a flush is draining the first document a template maps at the moment the schema gains the field, that segment can be written unnormalized. 5. Cost: `resolve_keyword_query` rebuilds `KeywordNormalizers::from_schema` on every query. It could be cached with the schema version.  Expected: ES answers for 1-3, before and after `_flush`, with YAML cases beside `search/640_keyword_normalizer.yml`; 4 closed by building the normalizers under the same lock as the drain.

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

### Incident Patch 1: `91670111` (2026-12-13)
**Commit Message**: fix(engine,release): glibc 2.35 floor, distinct-field bulk mapping, free-RAM cap, and companion-omitting BM25 hydration (#3689)

Rebased from PR #3689 onto rc.107 main, preserving rc.107 narrow column
cache and dynamic_templates context, and gating hydrate_deferred_cold_sources
warm in-place fast path on omit.is_none() so unmerged semantic segments
skip embedding companion columns.

Verified:
- bash scripts/glibc-baseline.sh --self-test: ok
- python3 .github/scripts/workflow-timeout-guard.py: 41/41 ok
- cargo test -p xerj-engine --lib -- governor::tests hydration_source_columns_drop_embedding_companions first_bulk_maps_repeated_fields_once_and_rejects_a_real_explosion bm25_over_an_unmerged_semantic_segment_skips_vector_columns: 91 passed, 0 failed
- cargo fmt --all: clean

**File**: `.github/workflows/release.yml` (modified, +29/-3)
```diff
@@ -54,8 +54,18 @@ jobs:
       fail-fast: false
       matrix:
         include:
+          # gnu is pinned to Ubuntu 22.04 (glibc 2.35), not ubuntu-latest.
+          # ubuntu-latest moved to Ubuntu 26.04 in November 2026; a binary
+          # linked there requires GLIBC_2.43 (libm) and does not start on
+          # Debian 13 (2.41) or Ubuntu 24.04 (2.39). glibc keeps old symbol
+          # versions, so 2.35 runs on Debian 12+, Ubuntu 22.04+, and current
+          # Fedora/RHEL 10. The check below fails the job if a newer symbol
+          # sneaks in. 22.04 runners are deprecated and retire 2027-04-17;
+          # before that, move this leg to a 2.35 sysroot (container or
+          # zigbuild) rather than back to ubuntu-latest.
           - target: x86_64-unknown-linux-gnu
-            os: ubuntu-latest
+            os: ubuntu-22.04
+            glibc_max: "2.35"
           - target: x86_64-unknown-linux-musl
             os: ubuntu-latest
             # Same-arch musl: `musl-tools` is enough (musl-gcc wraps
@@ -65,8 +75,11 @@ jobs:
             linker_env: |
               CC_x86_64_unknown_linux_musl=musl-gcc
               CARGO_TARGET_X86_64_UNKNOWN_LINUX_MUSL_LINKER=musl-gcc
+          # Same glibc floor as the x86_64 gnu leg: the cross libc is the
+          # runner's libc6-dev-arm64-cross, so this image must be 22.04 too.
           - target: aarch64-unknown-linux-gnu
-            os: ubuntu-latest
+            os: ubuntu-22.04
+            glibc_max: "2.35"
             # Build jemalloc with a 64 KiB page (LG_PAGE=16). jemalloc refuses
             # to start when the runtime page size exceeds its compile-time page,
             # so a default 4 KiB build SIGABRTs on 16 KiB-page aarch64 kernels
@@ -213,6 +226,19 @@ jobs:
             cargo build --release --locked --target ${{ matrix.target }} -p xerj-server
           fi
 
+      # The gnu legs are built on Ubuntu 22.04 so the shipped binary's
+      # newest GLIBC_* version stays <= 2.35. This fails the job if a
+      # toolchain or a C dependency links a newer symbol anyway.
+      - name: Check glibc baseline (linux-gnu)
+        if: matrix.glibc_max
+        shell: bash
+        working-directory: engine
+        run: |
+          set -euo pipefail
+          ../scripts/glibc-baseline.sh --self-test
+          ../scripts/glibc-baseline.sh --max "${{ matrix.glibc_max }}" \
+            "target/${{ matrix.target }}/release/xerj"
+
       - name: Stage artifacts (Unix)
         if: matrix.windows != true
         shell: bash
@@ -235,7 +261,7 @@ jobs:
           # .deb for the linux-gnu targets (issue #810), packed from the SAME
           # staged binary the tar.gz above just packed — same file, no rebuild,
           # so the two assets cannot drift. musl targets stay tar.gz-only.
-          # These legs all run on ubuntu-latest, where dpkg-deb is preinstalled.
+          # The gnu legs run on ubuntu-22.04, where dpkg-deb is preinstalled.
           # The control-file version must be a real Debian version string: on a
           # tag that is the tag; on a main-push canary the ref name ("main") is
           # not, so the engine workspace version ships instead while the ASSET
```

**File**: `docs/PACKAGING_DEBIAN.md` (modified, +7/-7)
```diff
@@ -44,13 +44,13 @@ Properties, all enforced at build time by `scripts/build-deb.sh`:
   anything outside the glibc set appears (a `libssl.so.3` here would mean a
   feature regression, not a packaging tweak), and derives the `libc6` floor
   from the newest `GLIBC_*` symbol version the binary actually references.
-  Consequence worth knowing before you install on anything old: the floor is
-  the CI runner's glibc (at the time of writing the official linux-gnu
-  binaries reference symbols up to `GLIBC_2.39`, measured by running
-  `scripts/verify-release.sh` on a glibc-2.35 host and reading its failure),
-  so the `.deb` will not install-and-run on Debian 12 (bookworm, glibc 2.36)
-  or older — this is a property of the binaries we already ship, not of the
-  `.deb` format.
+  The gnu release is built on Ubuntu 22.04 and
+  `scripts/glibc-baseline.sh --max 2.35` fails the job if the binary
+  references anything newer, so the floor is glibc 2.35: the `.deb` installs
+  on Debian 12 (bookworm, glibc 2.36), Debian 13 (glibc 2.41), Ubuntu 22.04
+  and newer. It will not install on anything older than glibc 2.35. A binary
+  built on `ubuntu-latest` (Ubuntu 26.04, glibc 2.43) required `GLIBC_2.43`
+  and did not start on Debian 13; that image is no longer the gnu builder.
 - The musl targets stay tar.gz-only (a static-musl `.deb` is unusual and
   nobody asked); macOS and Windows are unaffected.
 
```

**File**: `engine/crates/xerj-common/src/config.rs` (modified, +7/-1)
```diff
@@ -1970,7 +1970,13 @@ pub struct LimitsConfig {
     ///   64 GiB ≤ effective < 128 GiB   → 16 GiB cap
     ///   effective ≥ 128 GiB            → 32 GiB cap
     ///
-    /// so a laptop is never sized for ~20 GiB of memtables and a big server is
+    /// That tier is then lowered to resident memory plus three quarters of
+    /// what is free right now (`MemAvailable`, and on Linux the cgroup
+    /// headroom `memory.max - memory.current` when that is tighter). A 16 GiB
+    /// box with 5 GiB free no longer keeps an 8 GiB cap and grows until the
+    /// OOM killer fires. The tier still wins when more than that is free, so
+    /// a quiet server is unchanged. An explicit `0` or `N` below does not
+    /// take this step. A laptop is never sized for ~20 GiB of memtables and a big server is
     /// no longer starved by a flat 8 GiB. A host under 16 GiB used to take the
     /// 8 GiB step and then the machine, so an 8 GiB box's budget was all of
     /// its RAM; half of RAM leaves room for the OS during a merge (#1122).
```

**File**: `engine/crates/xerj-engine/src/governor.rs` (modified, +251/-1)
```diff
@@ -2281,6 +2281,49 @@ fn cap_memory_limit(machine_limit: u64, cap_mb: u64) -> u64 {
     machine_limit.min(cap_mb.saturating_mul(1024 * 1024))
 }
 
+/// Share of memory that is free *right now* the AUTO cap may still claim.
+/// The rest stays for the kernel, page cache, and other processes, so the
+/// breaker trips before the OOM killer. Three quarters of a 5 GiB
+/// `MemAvailable` is 3.75 GiB — an 8 GiB tier on that box was killed at
+/// about 4 GiB RSS, and an explicit 3500 MiB cap was not.
+const AVAILABLE_MEMORY_CAP_NUMERATOR: u64 = 3;
+const AVAILABLE_MEMORY_CAP_DENOMINATOR: u64 = 4;
+
+/// Lower an AUTO tier to what is actually free.
+///
+/// `free_bytes` is the room for a *new* allocation (`MemAvailable`, or the
+/// cgroup headroom when that is tighter), not memory this process already
+/// holds. The ceiling is the resident set plus that fraction of `free_bytes`,
+/// and it never raises the tier. `None` leaves the tier alone. An explicit
+/// cap does not call this — `auto_tier` is the caller's gate.
+fn apply_available_memory_ceiling(
+    tiered_limit: u64,
+    free_bytes: Option<u64>,
+    rss_bytes: u64,
+) -> u64 {
+    let Some(free) = free_bytes else {
+        return tiered_limit;
+    };
+    let claim =
+        free.saturating_mul(AVAILABLE_MEMORY_CAP_NUMERATOR) / AVAILABLE_MEMORY_CAP_DENOMINATOR;
+    let ceiling = rss_bytes.saturating_add(claim).max(1);
+    tiered_limit.min(ceiling).max(1)
+}
+
+/// AUTO caps move with free memory. A fixed cap (`auto_tier == false`) is
+/// the operator's number and is returned unchanged.
+fn maybe_lower_auto_cap_to_free(
+    auto_tier: bool,
+    tiered_limit: u64,
+    free_bytes: Option<u64>,
+    rss_bytes: u64,
+) -> u64 {
+    if !auto_tier {
+        return tiered_limit;
+    }
+    apply_available_memory_ceiling(tiered_limit, free_bytes, rss_bytes)
+}
+
 /// Lower a tiered cap to the Windows commit ceiling. `None` (Linux, macOS, a
 /// failed probe) returns `tiered_limit` unchanged.
 fn apply_windows_commit_ceiling(
@@ -2631,7 +2674,32 @@ fn build(config: &Config) -> ResourceGovernor {
     if let Some(warning) = &resolved_process_cap.warning {
         tracing::warn!("{warning}");
     }
-    let tiered_memory_limit = cap_memory_limit(effective_memory_bytes, resolved_process_cap.cap_mb);
+    let tier_before_availability =
+        cap_memory_limit(effective_memory_bytes, resolved_process_cap.cap_mb);
+    // The tier is a fraction of *total* RAM (or the cgroup limit). On a
+    // shared box that total is not free: a 16 GiB host with 5 GiB available
+    // still picked an 8 GiB cap, the process grew until the kernel OOM
+    // killer fired, and the breaker never tripped. Only the AUTO tier moves;
+    // an explicit `XERJ_MAX_PROCESS_MEMORY_MB` stays what the operator set.
+    let free_for_auto = free_bytes_for_auto_cap();
+    let tiered_memory_limit = maybe_lower_auto_cap_to_free(
+        resolved_process_cap.auto_tier,
+        tier_before_availability,
+        free_for_auto,
+        current_process_memory_bytes(),
+    );
+    if resolved_process_cap.auto_tier && tiered_memory_limit < tier_before_availability {
+        if let Some(free) = free_for_auto {
+            tracing::info!(
+                "memory: {} is free right now (MemAvailable, and the cgroup headroom when \
+                 one is set), so the auto cap is {} instead of the {} tier. Set \
+                 limits.max_process_memory_mb or XERJ_MAX_PROCESS_MEMORY_MB for a fixed ceiling",
+                format_gib(free),
+                format_gib(tiered_memory_limit),
+                format_gib(tier_before_availability),
+            );
+        }
+    }
     // Windows only: the tier above is still physical RAM / cgroup. A no-pagefile
     // box's commit limit is about that RAM, and other processes have already
     // charged most of it. Lower the cap to what this process can still commit,
@@ -3039,6 +3107,108 @@ fn cgroup_memory_limit_bytes() -> Option<u64> {
     None
 }
 
+/// Bytes this cgroup can still allocate under the tightest finite limit on
+/// the path: that limit minus the usage recorded at the same level
+/// (`memory.current` on v2, `memory.usage_in_bytes` on v1). `None` when no
+/// finite limit is visible or that level has no usage file — the caller
+/// then uses `MemAvailable` alone, which on a host with no cgroup is the
+/// right number and inside a container can be the host's.
+#[cfg(target_os = "linux")]
+fn tightest_headroom_up_hierarchy(
+    root: &str,
+    rel: &str,
+    limit_file: &str,
+    usage_file: &str,
+) -> Option<u64> {
+    let mut rel = rel.trim().to_string();
+    let mut best_limit: Option<u64> = None;
+    let mut best_usage: Option<Option<u64>> = None;
+    loop {
+        let dir = format!("{root}{rel}");
+        if let Ok(raw) = std::fs::read_to_string(format!("{dir}/{limit_file}")) {
+            if let Some(limit) = fold_cgroup_memory_limit(None, &raw) {
+                if best_limit.is_none_or(|bes
```

**File**: `engine/crates/xerj-engine/src/index.rs` (modified, +405/-112)
```diff
@@ -4267,7 +4267,7 @@ mod flush_publication_recovery_tests {
         assert_eq!(row_projected.len(), cold.hits.len());
         for h in &cold.hits {
             let (seg, pos) = &row_projected[&h.id];
-            let mut rows = idx.hydrate_fts_rows_cold(seg, &[*pos], None).unwrap();
+            let mut rows = idx.hydrate_fts_rows_cold(seg, &[*pos], None, None).unwrap();
             let doc = rows.remove(pos).unwrap();
             assert_eq!(doc["_id"].as_str(), Some(h.id.as_str()));
             assert!(doc["_source"]["body_vector_chunks"].is_array());
@@ -10741,6 +10741,209 @@ mod semantic_deadline_regression_tests {
         );
     }
 
+    /// A first `_bulk` into an index with no mapping used to count one
+    /// "new field" per document. Three fields times a couple of hundred
+    /// documents crossed `max_fields_per_index` (500), the evolve returned
+    /// without writing a mapping, and the bulk still reported success.
+    /// Search then matched every document at the same score. Distinct
+    /// names are what the limit counts, and a bulk that really does not
+    /// fit fails before those documents are published.
+    #[tokio::test]
+    async fn first_bulk_maps_repeated_fields_once_and_rejects_a_real_explosion() {
+        let dir = TempDir::new().unwrap();
+        let mut config = xerj_common::config::Config::default();
+        config.server.data_dir = dir.path().to_string_lossy().into_owned();
+        let engine_instance = Engine::new(config).expect("engine");
+        engine_instance
+            .create_index("pubmed", Schema::empty())
+            .unwrap();
+        let index = engine_instance.get_index("pubmed").unwrap();
+
+        // 200 documents x 3 fields = 600 entries, over the default limit of
+        // 500 if each occurrence is counted, and 3 distinct names if not.
+        let docs: Vec<(String, Arc<[u8]>)> = (0..200)
+            .map(|i| {
+                let title = if i == 0 {
+                    "crispr landmark paper"
+                } else {
+                    "unrelated mitochondria review"
+                };
+                let source = serde_json::json!({
+                    "pmid": format!("{i}"),
+                    "title": title,
+                    "abstract": "a gene editing abstract"
+                });
+                (
+                    format!("doc-{i}"),
+                    Arc::<[u8]>::from(serde_json::to_vec(&source).unwrap()),
+                )
+            })
+            .collect();
+        index
+            .index_batch_turbo_raw(docs)
+            .await
+            .expect("repeated fields in one bulk must map, not trip the field limit");
+        let schema = index.schema().await;
+        assert!(
+            schema.field("title").is_some(),
+            "dynamic mapping must record title, got {schema:?}"
+        );
+        assert!(schema.field("abstract").is_some());
+        assert!(schema.field("pmid").is_some());
+        let found = index
+            .search(
+                &xerj_query::parse_request(&serde_json::json!({
+                    "query": {"match": {"title": "crispr"}},
+                    "size": 10
+                }))
+                .unwrap(),
+            )
+            .await
+            .unwrap();
+        assert_eq!(
+            found.hits.len(),
+            1,
+            "only the one title that contains the term is a hit, got {:?}",
+            found.hits.iter().map(|h| &h.id).collect::<Vec<_>>()
+        );
+        assert_eq!(found.hits[0].id, "doc-0");
+        assert!(
+            found.hits[0].score != 1.0,
+            "a mapped match must not be the unmapped constant score 1.0"
+        );
+
+        // A bulk whose distinct new fields do not fit must fail, and must
+        // not leave the documents searchable under an empty mapping.
+        let dir = TempDir::new().unwrap();
+        let mut config = xerj_common::config::Config::default();
+        config.server.data_dir = dir.path().to_string_lossy().into_owned();
+        config.limits.max_fields_per_index = 4;
+        let engine_instance = Engine::new(config).expect("engine");
+        engine_instance
+            .create_index("explode", Schema::empty())
+            .unwrap();
+        let index = engine_instance.get_index("explode").unwrap();
+        let mut wide = serde_json::Map::new();
+        for i in 0..8 {
+            wide.insert(
+                format!("field_{i}"),
+                serde_json::json!(format!("value {i}")),
+            );
+        }
+        let err = index
+            .index_batch_turbo_raw(vec![(
+                "wide".into(),
+                Arc::<[u8]>::from(serde_json::to_vec(&serde_json::Value::Object(wide)).unwrap()),
+            )])
+            .await
+            .expect_err("more distinct fields than the limit must fail the bulk");
+        assert!(
+            err.to_string().contains("Limit of total fields"),
+            "unexpected error: {err}"
+        )
```

**File**: `landing/docs/analyzers.html` (modified, +15/-0)
```diff
@@ -250,6 +250,21 @@ <h2>english</h2>
   <h2>stemmer</h2>
   <p>Standard + English stemming, without the stop-word list. Use it when you want stemming but short words such as "not" or "it" still matter.</p>
 
+  <h2 id="stemmer-language">Stemming languages other than English</h2>
+  <p>A custom <code class="inline">stemmer</code> token filter takes ES's <code class="inline">language</code> option, so one index can stem Russian, German, Spanish and the rest of the Snowball set. Declare the filter and the analyzer that uses it when the index is created, and make it the index default — this build does not apply a per-field <code class="inline">analyzer</code> from the mapping (see below):</p>
+<pre class="code">$ curl -sX PUT http://localhost:9200/ru-docs \
+    -H 'Content-Type: application/json' \
+    -d '{
+      "settings": { "analysis": {
+        "filter":   { "ru_stem": { "type": "stemmer", "language": "russian" } },
+        "analyzer": { "default":  { "type": "custom", "tokenizer": "standard",
+                                    "filter": ["lowercase", "ru_stem"] } }
+      } },
+      "mappings": { "properties": { "body": { "type": "text" } } }
+    }'</pre>
+  <p>Supported languages are the 18 Snowball algorithms bundled by <code class="inline">rust-stemmers</code>: arabic, danish, dutch, english (also <code class="inline">porter</code> and <code class="inline">porter2</code>), finnish, french, german, greek, hungarian, italian, norwegian, portuguese, romanian, russian, spanish, swedish, tamil, turkish. Any other name is refused at index-create time instead of silently building a filter that stems nothing.</p>
+  <p>Snowball is a suffix stripper, not a dictionary lemmatizer. Russian <code class="inline">рыба</code> and <code class="inline">рыбы</code> both become <code class="inline">рыб</code>, but the full noun paradigm is not conflated: <code class="inline">минтай</code> becomes <code class="inline">минта</code> while <code class="inline">минтая</code> becomes <code class="inline">минт</code>. Where that matters, expand the query with the word forms or pre-lemmatize the text before indexing.</p>
+
   <h2 id="stemming">Turn on stemming for English prose</h2>
   <p>The default analyzer does not stem, and that costs BM25 relevance on English prose. On the BEIR NFCorpus test set, XERJ BM25 scores nDCG@10 <strong>0.3016</strong> with the default analyzer and <strong>0.3195</strong> with the <code class="inline">stemmer</code> analyzer (<a href="https://github.com/xerj-org/xerj/blob/main/benchmarks/query-1-2026-11/README.md">Query-1 benchmark, 2026-11-06</a>). For articles, docs, tickets or chat, set an English analyzer as the index default when you create the index:</p>
 <pre class="code">$ curl -sX PUT http://localhost:9200/articles \
```

**File**: `scripts/glibc-baseline.sh` (added, +88/-0)
```diff
@@ -0,0 +1,88 @@
+#!/usr/bin/env bash
+# ─────────────────────────────────────────────────────────────────────────────
+# glibc-baseline.sh — fail a linux-gnu release binary whose GLIBC_* symbol
+# versions are newer than the floor we promise.
+#
+# ubuntu-latest became Ubuntu 26.04 (glibc 2.43) in November 2026. A gnu
+# binary linked there references GLIBC_2.43 (libm: the new versions of
+# acosf/sqrtf/…) and does not start on Debian 13 (glibc 2.41) or Ubuntu
+# 24.04 (glibc 2.39). The release workflow builds the gnu targets on
+# Ubuntu 22.04, whose glibc is 2.35, and this script is the gate that the
+# floor did not creep back up: glibc keeps old symbol versions, so a binary
+# whose newest requirement is 2.35 runs on 2.35 and on everything newer
+# (Debian 12, Ubuntu 22.04, Debian 13, Ubuntu 24.04/26.04).
+#
+# Usage:
+#   scripts/glibc-baseline.sh --self-test
+#   scripts/glibc-baseline.sh --max 2.35 path/to/xerj
+# ─────────────────────────────────────────────────────────────────────────────
+set -euo pipefail
+
+die() { echo "glibc-baseline.sh: $*" >&2; exit 1; }
+
+# True (exit 0) when version $1 is strictly newer than $2. `sort -V` so
+# 2.9 sorts before 2.35.
+version_gt() {
+  [ "$(printf '%s\n%s\n' "$1" "$2" | sort -V | head -n1)" != "$1" ]
+}
+
+# Newest GLIBC_x.y token on stdin, without the GLIBC_ prefix. Empty when
+# the input names none.
+newest_glibc() {
+  grep -oE 'GLIBC_[0-9]+(\.[0-9]+)*' | sed 's/^GLIBC_//' | sort -Vu | tail -n1
+}
+
+self_test() {
+  local newest
+  newest=$(printf '%s\n' 'memcpy@GLIBC_2.17' 'sqrtf@GLIBC_2.35' 'GLIBC_2.34' | newest_glibc)
+  [ "$newest" = "2.35" ] || die "self-test: newest was ${newest:-<empty>}, expected 2.35"
+  version_gt 2.43 2.35 || die "self-test: 2.43 should be newer than 2.35"
+  if version_gt 2.35 2.35; then
+    die "self-test: equal versions must not compare newer"
+  fi
+  if version_gt 2.35 2.39; then
+    die "self-test: 2.35 must not compare newer than 2.39"
+  fi
+  if version_gt 2.9 2.35; then
+    die "self-test: 2.9 must not compare newer than 2.35"
+  fi
+  echo "glibc-baseline.sh: self-test ok"
+}
+
+MAX=""
+BIN=""
+SELF_TEST=0
+while [ $# -gt 0 ]; do
+  case "$1" in
+    --max) MAX="${2:-}"; shift ;;
+    --self-test) SELF_TEST=1 ;;
+    -h|--help)
+      awk 'NR>1 && /^#/ {sub(/^# ?/, ""); print; next} NR>1 {exit}' "$0"
+      exit 0
+      ;;
+    *)
+      if [ -n "$BIN" ]; then
+        die "unexpected argument: $1"
+      fi
+      BIN="$1"
+      ;;
+  esac
+  shift
+done
+
+if [ "$SELF_TEST" -eq 1 ]; then
+  self_test
+  [ -z "$BIN" ] && exit 0
+fi
+
+[ -n "$MAX" ] || die "--max VERSION is required (for example 2.35)"
+[ -n "$BIN" ] || die "binary path is required"
+[ -f "$BIN" ] || die "not a file: $BIN"
+command -v objdump >/dev/null 2>&1 || die "objdump is not on PATH (binutils)"
+
+newest=$(objdump -T "$BIN" 2>/dev/null | newest_glibc || true)
+[ -n "$newest" ] || die "no GLIBC_* symbols in $BIN — objdump failed, or this is not a glibc ELF"
+if version_gt "$newest" "$MAX"; then
+  die "$BIN requires GLIBC_${newest}, newer than the ${MAX} baseline. Build the gnu release on an older glibc (Ubuntu 22.04) so it starts on Debian 12/13 and Ubuntu 22.04+"
+fi
+echo "glibc-baseline.sh: $BIN newest GLIBC_${newest} (baseline ${MAX})"
```

---

### Incident Patch 2: `c365fc6c` (2026-12-13)
**Commit Message**: fix(npm): honor byte and timeout limits for memory-only hooks (#3960)

Author: @RahulAdyaa (PR #3960, CLA signed in #3962).

Verified:
- node --test packaging/npm/xerj/test/*.cjs: 52 passed, 0 failed (3 integration skipped without XERJ_IT_URL)

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -7,6 +7,10 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ## [Unreleased]
 
+### Fixed
+
+- The npm hook installer now passes `--prefetch-bytes` and `--prefetch-ms` to memory recall even without index prefetch. The hook also waits for the configured recall timeout instead of cutting it short at 4.5 seconds.
+
 ## [1.0.0-rc.107] - 2026-12-12
 
 <!-- notes-exempt: #3931 (rc.106 field-report rows, docs only) #3886 (agent wiring & llms.txt docs) -->
```

**File**: `packaging/npm/xerj/README.md` (modified, +3/-2)
```diff
@@ -103,8 +103,9 @@ Two prefixes on the same root count as ambiguous, and the hook stays silent unle
 - It fails open. Any error, a node that does not answer within 150 ms connect /
   300 ms catalog / 700 ms search, a non-loopback URL, malformed input or an
   unindexed root prints nothing and exits 0. A 1.5 s watchdog bounds the whole
-  process (4.5 s for `rewrite`/`compact`, and `--prefetch-ms` + 1.5 s for
-  `prefetch`, which run the xerj binary).
+  process. Modes that run the xerj binary get at least 4.5 s. Both `prefetch`
+  and `memory` extend this to `--prefetch-ms` + 1.5 s when longer. Each uses
+  its own `--prefetch-bytes` budget, even when combined.
 - It never emits `allow`, so it cannot widen permissions. Only `rewrite` and the
   shell guard emit `updatedInput`, and the host's permission rules still apply to
   the result. Only `redirect`, `--grep deny` and the shell guard (for a wait loop
```

**File**: `packaging/npm/xerj/bin/xerj.cjs` (modified, +5/-4)
```diff
@@ -146,8 +146,8 @@ function command(o, mcp) {
   if (mcp) parts.push('--mcp', mcp);
   if (o.mode === 'redirect') parts.push('--max-redirects', String(o.maxRedirects));
   if (usesBinary(o)) parts.push('--xerj-cmd', sq(o.xerjCmd));
-  if (modeHas(o, 'prefetch') && o.prefetchBytes !== null) parts.push('--prefetch-bytes', String(o.prefetchBytes));
-  if (modeHas(o, 'prefetch') && o.prefetchMs !== null) parts.push('--prefetch-ms', String(o.prefetchMs));
+  if (usesPrefetch(o) && o.prefetchBytes !== null) parts.push('--prefetch-bytes', String(o.prefetchBytes));
+  if (usesPrefetch(o) && o.prefetchMs !== null) parts.push('--prefetch-ms', String(o.prefetchMs));
   if (!o.shellGuard) parts.push('--shell-guard', 'off');
   if (modeHas(o, 'memory') && o.memoryDir !== null) parts.push('--memory-dir', sq(o.memoryDir));
   if (modeHas(o, 'memory') && o.memoryNs !== null) parts.push('--memory-ns', o.memoryNs);
@@ -156,10 +156,11 @@ function command(o, mcp) {
 
 const modeHas = (o, m) => String(o.mode).split(',').includes(m);
 const usesBinary = (o) => BINARY.some((m) => modeHas(o, m));
+const usesPrefetch = (o) => modeHas(o, 'prefetch') || modeHas(o, 'memory');
 // Seconds the host waits for the hook: above the hook's own watchdog.
 const hookTimeout = (o) => {
   if (!usesBinary(o)) return 3;
-  const ms = modeHas(o, 'prefetch') || modeHas(o, 'memory') ? (o.prefetchMs ?? 4000) : 0;
+  const ms = usesPrefetch(o) ? (o.prefetchMs ?? 4000) : 0;
   return Math.max(6, Math.ceil((ms + 2500) / 1000));
 };
 
@@ -174,7 +175,7 @@ function groupsFor(o, mcp, withToolHook) {
     if (modeHas(o, 'rewrite')) g.push(['PreToolUse', { matcher: 'Bash', hooks: [hook] }]);
     if (modeHas(o, 'rewrite') || modeHas(o, 'compact')) g.push(['PostToolUse', { matcher: 'Grep', hooks: [hook] }]);
     if (modeHas(o, 'memory')) g.push(['PostToolUse', { matcher: 'Write|Edit|MultiEdit', hooks: [hook] }]);
-    if (modeHas(o, 'prefetch') || modeHas(o, 'memory')) g.push(['UserPromptSubmit', { hooks: [hook] }]);
+    if (usesPrefetch(o)) g.push(['UserPromptSubmit', { hooks: [hook] }]);
     // The shell guard rides on PreToolUse Bash; `rewrite` already has that group.
     // A delegated `xerj init --hooks` installs the engine's own guard instead.
     if (o.shellGuard && !modeHas(o, 'rewrite')) g.push(['PreToolUse', { matcher: 'Bash', hooks: [hook] }]);
```

**File**: `packaging/npm/xerj/lib/hook.cjs` (modified, +1/-1)
```diff
@@ -1044,7 +1044,7 @@ async function main() {
   try {
     const pre = parseArgs(process.argv.slice(2));
     if (BINARY_MODES.some((m) => pre.modes.has(m))) wd = PREFETCH_WATCHDOG_MS;
-    if (pre.modes.has('prefetch')) wd = Math.max(wd, pre.prefetchMs + CATALOG_MS + 1200);
+    if (pre.modes.has('prefetch') || pre.modes.has('memory')) wd = Math.max(wd, pre.prefetchMs + CATALOG_MS + 1200);
   } catch { /* parse again below */ }
   const watchdog = setTimeout(() => { metrics.outcome = 'watchdog'; logMetrics(metrics); process.exit(0); }, wd);
   try {
```

**File**: `packaging/npm/xerj/test/install.test.cjs` (modified, +11/-0)
```diff
@@ -196,6 +196,17 @@ test('install memory: PostToolUse on Write|Edit|MultiEdit and UserPromptSubmit,
   assert.equal(cli(project(null), ['install', '--mode', 'memory']).status, 1, 'memory needs the binary');
 });
 
+test('install memory without index prefetch forwards both recall limits', () => {
+  const dir = project(null);
+  const r = cli(dir, ['install', '--mode', 'memory', '--xerj-bin', '/opt/xerj',
+    '--prefetch-bytes', '1024', '--prefetch-ms', '9000']);
+  assert.equal(r.status, 0, r.stderr);
+  const h = settings(dir).hooks.UserPromptSubmit[0].hooks[0];
+  assert.match(h.command, /--prefetch-bytes 1024\b/);
+  assert.match(h.command, /--prefetch-ms 9000\b/);
+  assert.equal(h.timeout, 12);
+});
+
 test('unknown subcommand prints usage', () => {
   const r = spawnSync(process.execPath, [BIN, 'autoindex', '.'], { encoding: 'utf8' });
   assert.equal(r.status, 2);
```

---

### Incident Patch 3: `1c8a4f15` (2026-12-13)
**Commit Message**: fix(autoindex,engine,api): land rebased #3858 (#3805), #3819 (snapshots), and #3782 (#3487, #3764)

Rebased three CLA-signed PRs onto post-rc.107 main (resolving only
CHANGELOG.md:7 and an already-landed index.rs test hunk):
- #3858 (closes #3805): publish autoindex generations whose plan repeats
  a content key when files update mid-index.
- #3819: list persisted snapshots and read committed manifests after
  node restart.
- #3782 (closes #3487, #3764): enforce exact boolean matching in
  match/match_phrase/multi_match before flush and align filtered-alias
  selectors with ES.

Verified locally:
- cargo test -p xerj-autoindex --lib -- incremental_reconcile sync:: (118 passed)
- cargo test -p xerj-engine --lib -- boolean bool_flush (passed)
- cargo test -p xerj-api --test boolean_match_in_filter_context_3487 --test snapshot_listing + all 5 alias_filter suites (passed)
- cargo fmt --all -- --check (0 diffs)

**File**: `docs/SNAPSHOT_AND_RESTORE.md` (modified, +13/-12)
```diff
@@ -28,7 +28,7 @@ Everything below was read out of the source. The handlers are in
 | `GET` | `/_snapshot/{repo}` | read a repository config (`*` or `_all` returns all of them) |
 | `DELETE` | `/_snapshot/{repo}` | deregister a repository |
 | `PUT` | `/_snapshot/{repo}/{snapshot}` | take a snapshot |
-| `GET` | `/_snapshot/{repo}/{snapshot}` | read one snapshot's info |
+| `GET` | `/_snapshot/{repo}/{snapshot}` | read one snapshot's info (`_all` or `*` lists snapshots) |
 | `POST` | `/_snapshot/{repo}/{snapshot}/_restore` | restore |
 | `GET` | `/_cat/repositories` | plain-text `name type` lines, one per repository, no header row |
 
@@ -267,14 +267,15 @@ Returns `{"snapshots": [<manifest>]}`, or 404
 `index_not_found_exception` if either the repository or the snapshot is unknown
 (`es_compat.rs:23265-23283`).
 
-This handler reads an in-memory map keyed by `"{repo}/{snapshot}"`, populated
-when the snapshot was taken in this process (`es_compat.rs:23257-23258`). After
-a restart it returns 404 even though the files are still on disk. Restore does
-not use that map: it reads `manifest.json` from the repository directory, so
-restoring a snapshot taken before a restart still works.
+The handler reads committed `manifest.json` files from the registered
+filesystem repository. An exact name remains readable after restarting and
+re-registering the repository. Internal file checksums are omitted from the
+response.
 
-There is no `GET /_snapshot/{repo}/_all` and no wildcard listing of snapshots;
-the lookup is an exact key match.
+`GET /_snapshot/{repo}/_all` and `GET /_snapshot/{repo}/*` return snapshots
+sorted by name. An empty repository returns `{"snapshots":[]}`. Unpublished
+build and replacement directories are excluded. A corrupt manifest fails the
+request so a partial list cannot be mistaken for a complete inventory.
 
 ## Restore replaces index directories
 
@@ -527,8 +528,8 @@ Confirmed absent from the code, not merely undocumented:
   them.
 - **`GET /_snapshot`** with no repository. The route is `/_snapshot/:repo`; use
   `GET /_snapshot/_all` or `GET /_snapshot/*` to list repositories.
-- **Listing snapshots in a repository.** `GET /_snapshot/{repo}/{snapshot}` is
-  an exact key lookup; `_all` and wildcards are not handled.
+- **Snapshot selector patterns.** Only exact names, `_all`, and `*` are
+  supported. Partial patterns and comma-separated selectors are not expanded.
 - **Anything but a local filesystem repository.** The `type` field you send is
   stored and echoed by `_cat/repositories` but is never acted on. There is no
   S3, GCS, Azure or HDFS implementation; the engine always does a local
@@ -543,8 +544,8 @@ Confirmed absent from the code, not merely undocumented:
   Rejected with 400, as listed above.
 - **`ignore_unavailable`, `include_global_state`, `partial`,
   `include_aliases`.** Not parsed on either verb.
-- **Persistent repository and snapshot metadata.** Both maps are in-memory and
-  are lost on restart.
+- **Persistent repository registration.** Repository configurations are lost
+  on restart. Re-register the same location to list and restore its snapshots.
 - **Cluster-wide coordination.** Both operations act on the local node's
   `data_dir`.
 - **Compression or encryption of the copy.** Files are copied as they are on
```

**File**: `engine/crates/xerj-api/src/es_compat.rs` (modified, +126/-19)
```diff
@@ -20664,7 +20664,7 @@ async fn search_impl(
     // time, before any member is searched.
     let mut parsed_alias_filters: HashMap<String, Vec<xerj_query::ast::QueryNode>> = HashMap::new();
     for (member, filters) in &member_alias_filters {
-        match parse_alias_filters(filters) {
+        match parse_alias_filters(body.query.as_ref(), filters) {
             Ok(parsed) => {
                 parsed_alias_filters.insert(member.clone(), parsed);
             }
@@ -32015,24 +32015,73 @@ pub async fn get_aliases(State(state): State<AppState>) -> impl IntoResponse {
 /// two-member alias with a filter on one member answered only the filtered
 /// member's slice). Parts are the selector names as written, so an alias
 /// still resolves after expansion removed its name from the member list.
+///
+/// A member that several selector parts reach is filtered the way ES filters
+/// it, and as `resolve_reindex_sources` already does for `_reindex` (#3764):
+///
+/// * reached through a concrete name, a wildcard or `_all`, or through an
+///   alias that has no filter, it is unfiltered: the caller asked for the
+///   whole index, and a filtered alias beside it cannot narrow that;
+/// * otherwise it is filtered by the UNION of the filters of the aliases that
+///   reach it, one `bool.should` clause with `minimum_should_match: 1`, so a
+///   document visible through any of them is visible through the pair. The
+///   same filter reached twice counts once.
+///
+/// Unfiltered members are absent from the map, as members that no alias
+/// filters always were.
 fn collect_alias_filters_by_member<'a>(
     state: &AppState,
     parts: impl Iterator<Item = &'a str>,
 ) -> HashMap<String, Vec<Value>> {
     let mut by_member: HashMap<String, Vec<Value>> = HashMap::new();
+    // Members an alias with no filter exposes whole, and the parts that name
+    // indices rather than aliases (concrete names, wildcards, `_all`).
+    let mut whole: HashSet<String> = HashSet::new();
+    let mut direct: Vec<&str> = Vec::new();
     for part in parts {
         let part = part.trim();
         if part.is_empty() {
             continue;
         }
-        if let Some(entry) = state.engine.aliases.get(part) {
-            for backing in entry.value().iter() {
-                if let Some(filter) = alias_filter_for(state, backing, part) {
-                    by_member.entry(backing.clone()).or_default().push(filter);
+        let Some(entry) = state.engine.aliases.get(part) else {
+            direct.push(part);
+            continue;
+        };
+        for backing in entry.value().iter() {
+            match alias_filter_for(state, backing, part) {
+                Some(filter) => {
+                    let filters = by_member.entry(backing.clone()).or_default();
+                    if !filters.contains(&filter) {
+                        filters.push(filter);
+                    }
+                }
+                None => {
+                    whole.insert(backing.clone());
                 }
             }
         }
     }
+    // Only a member some alias filters can be reached whole, so the direct
+    // parts are tested against those, not against every index in the node.
+    by_member.retain(|member, _| {
+        !whole.contains(member)
+            && !direct.iter().any(|part| {
+                if *part == "_all" {
+                    true
+                } else if part.contains('*') {
+                    glob_match_simple(part, member)
+                } else {
+                    part == member
+                }
+            })
+    });
+    for filters in by_member.values_mut() {
+        if filters.len() > 1 {
+            *filters = vec![json!({
+                "bool": { "should": std::mem::take(filters), "minimum_should_match": 1 }
+            })];
+        }
+    }
     by_member
 }
 
@@ -32060,9 +32109,28 @@ fn apply_alias_filters(
 /// Parse one member's alias filters into query nodes (#3065). A malformed
 /// filter is the same 400 the combined query used to produce at parse time,
 /// before any member is searched.
+///
+/// `query` is the request's own query, the one these filters are ANDed onto.
+/// ES counts the clauses of the query a shard runs, so the query and its
+/// filters spend one `MAX_CLAUSE_COUNT` budget (#3764). They are parsed apart
+/// here, each well inside the cap on its own, so the pair is first parsed as
+/// the one `bool` that `_count` and the by-query paths send the engine
+/// (`must` the query, `filter` the filters), and only to charge that budget.
+/// A query and filters that do not fit the cap together answer ES's 400
+/// `too_many_clauses` on every path, not only on the ones that build the joined
+/// query.
 fn parse_alias_filters(
+    query: Option<&Value>,
     filters: &[Value],
 ) -> std::result::Result<Vec<xerj_query::ast::QueryNode>, xerj_common::XerjError> {
+    let joined = json!({
+        "bool": {
+            "must": [query.cloned().unwrap_
```

**File**: `engine/crates/xerj-api/tests/alias_filter_selector_semantics_3764.rs` (added, +383/-0)
```diff
@@ -0,0 +1,383 @@
+//! Issue #3764 items 1, 4 and 5, from the review of #3185: how an index that
+//! several selectors reach is filtered, and what the filter costs the query.
+//!
+//! * Item 4: an index selected through two filtered aliases
+//!   (`index=fa,fb`) is filtered by BOTH filters ORed (`bool.should`,
+//!   `minimum_should_match: 1`), as ES does and as `_reindex` already does.
+//!   xerj ANDed them, so two aliases over disjoint slices answered nothing.
+//! * Item 5: an index named directly, or through an unfiltered alias, and
+//!   also through a filtered alias (`index=t,fa`) is not filtered: the
+//!   caller asked for the whole index. xerj filtered it.
+//! * Item 1: ES counts the clauses of the query the shard runs, which is the
+//!   user query plus the alias filter ANDed onto it. xerj parsed them apart,
+//!   so each stayed under `MAX_CLAUSE_COUNT` (1,024) while the query that ran
+//!   did not, and `_search` answered 200 where `_count` (which builds one
+//!   combined query) and ES answer 400 `too_many_clauses`.
+//!
+//! These go through the real HTTP routes: the selector resolution, the
+//! per-member filter and the clause budget only meet there.
+#![allow(
+    clippy::disallowed_methods,
+    reason = "integration test; the #1122 rule (engine/clippy.toml) guards the shipped node"
+)]
+
+use axum::body::Body;
+use axum::http::{Request, StatusCode};
+use serde_json::{json, Value};
+use tower::ServiceExt;
+
+async fn app() -> (axum::Router, tempfile::TempDir) {
+    let dir = tempfile::tempdir().expect("tempdir");
+    let mut config = xerj_common::config::Config::default();
+    config.server.data_dir = dir.path().to_string_lossy().into_owned();
+    config.storage.wal_sync = xerj_common::config::WalSync::Async;
+    let metrics = xerj_common::metrics::Metrics::new().expect("metrics");
+    let engine = xerj_engine::Engine::new(config.clone()).expect("engine");
+    let state = xerj_api::state::AppState::new(config, engine, metrics);
+    (xerj_api::router::build_es_compat_router(state), dir)
+}
+
+async fn send(
+    app: &axum::Router,
+    method: &str,
+    path: &str,
+    ctype: &str,
+    body: String,
+) -> (StatusCode, Value) {
+    let mut req = Request::builder().method(method).uri(path);
+    if !body.is_empty() {
+        req = req.header("content-type", ctype);
+    }
+    let response = app
+        .clone()
+        .oneshot(req.body(Body::from(body)).unwrap())
+        .await
+        .unwrap();
+    let status = response.status();
+    let bytes = axum::body::to_bytes(response.into_body(), usize::MAX)
+        .await
+        .unwrap();
+    (
+        status,
+        serde_json::from_slice(&bytes).unwrap_or(Value::Null),
+    )
+}
+
+async fn call(app: &axum::Router, method: &str, path: &str, body: Value) -> (StatusCode, Value) {
+    let text = if body.is_null() {
+        String::new()
+    } else {
+        body.to_string()
+    };
+    send(app, method, path, "application/json", text).await
+}
+
+/// Index `t` holds docs 1..=4 with `cat` a, b, c, d; index `u` holds docs 5
+/// and 6 with `cat` a and z. Aliases: `fa` (t, `cat: a`), `fb` (t,
+/// `cat: b`), `un` (t, no filter), `mix` (t with `cat: a`, u unfiltered).
+async fn seed(app: &axum::Router) {
+    for (index, docs) in [
+        ("t", vec![("1", "a"), ("2", "b"), ("3", "c"), ("4", "d")]),
+        ("u", vec![("5", "a"), ("6", "z")]),
+    ] {
+        let (st, body) = call(
+            app,
+            "PUT",
+            &format!("/{index}"),
+            json!({"mappings": {"properties": {"cat": {"type": "keyword"}}}}),
+        )
+        .await;
+        assert_eq!(st, StatusCode::OK, "create {index}: {body}");
+        for (id, cat) in docs {
+            let (st, body) = call(
+                app,
+                "POST",
+                &format!("/{index}/_doc/{id}"),
+                json!({"cat": cat}),
+            )
+            .await;
+            assert_eq!(st, StatusCode::CREATED, "index doc {id}: {body}");
+        }
+        let (st, body) = call(app, "POST", &format!("/{index}/_refresh"), Value::Null).await;
+        assert_eq!(st, StatusCode::OK, "refresh {index}: {body}");
+    }
+    let (st, body) = call(
+        app,
+        "POST",
+        "/_aliases",
+        json!({"actions": [
+            {"add": {"index": "t", "alias": "fa", "filter": {"term": {"cat": "a"}}}},
+            {"add": {"index": "t", "alias": "fb", "filter": {"term": {"cat": "b"}}}},
+            {"add": {"index": "t", "alias": "un"}},
+            {"add": {"index": "t", "alias": "mix", "filter": {"term": {"cat": "a"}}}},
+            {"add": {"index": "u", "alias": "mix"}},
+        ]}),
+    )
+    .await;
+    assert_eq!(st, StatusCode::OK, "create aliases: {body}");
+}
+
+async fn ids_of(app: &axum::Router, selector: &str, query: &Value) -> Vec<String> {
+    let (st, body) = call(
+        app,
+        "POST",
+        &format!("/{selector}/_search"),
+        json!({"query": query, "size": 50
```

**File**: `engine/crates/xerj-api/tests/boolean_exact_spelling_3764.rs` (added, +278/-0)
```diff
@@ -0,0 +1,278 @@
+//! Issue #3764 item 7: a `boolean` field accepts exactly `true` / `false`.
+//!
+//! ES builds a term from the whole query value on a boolean field
+//! (`BooleanFieldMapper.indexedValueForSearch`), and a value that is not
+//! exactly `true` or `false` is refused. A lenient clause (a JSON `match` with
+//! `lenient: true`, and `query_string` when it names no `default_field`) turns
+//! the refusal into "matches nothing"; a strict one is a 400 (#3511).
+//!
+//! The engine used to tokenise the value with a case-folding analyzer, so
+//! `"TRUE"` was `true` and matched every `true` doc. #3178 made the JSON
+//! `match` rewrite exact, but that rewrite reads only the explicit mapping
+//! and never sees `query_string`, which lowers to the same `Match` node
+//! inside the parser. The engine answers it now, on the one node every
+//! spelling lowers to, so a dynamically mapped boolean and `query_string`
+//! agree with ES too.
+#![allow(
+    clippy::disallowed_methods,
+    reason = "integration test; the #1122 rule (engine/clippy.toml) guards the shipped node"
+)]
+
+use axum::body::Body;
+use axum::http::{Request, StatusCode};
+use serde_json::{json, Value};
+use tower::ServiceExt;
+
+async fn app() -> (axum::Router, tempfile::TempDir) {
+    let dir = tempfile::tempdir().expect("tempdir");
+    let mut config = xerj_common::config::Config::default();
+    config.server.data_dir = dir.path().to_string_lossy().into_owned();
+    config.storage.wal_sync = xerj_common::config::WalSync::Async;
+    let metrics = xerj_common::metrics::Metrics::new().expect("metrics");
+    let engine = xerj_engine::Engine::new(config.clone()).expect("engine");
+    let state = xerj_api::state::AppState::new(config, engine, metrics);
+    (xerj_api::router::build_es_compat_router(state), dir)
+}
+
+async fn send(
+    app: &axum::Router,
+    method: &str,
+    path: &str,
+    ctype: &str,
+    body: String,
+) -> (StatusCode, Value) {
+    let mut req = Request::builder().method(method).uri(path);
+    if !body.is_empty() {
+        req = req.header("content-type", ctype);
+    }
+    let response = app
+        .clone()
+        .oneshot(req.body(Body::from(body)).unwrap())
+        .await
+        .unwrap();
+    let status = response.status();
+    let bytes = axum::body::to_bytes(response.into_body(), usize::MAX)
+        .await
+        .unwrap();
+    (
+        status,
+        serde_json::from_slice(&bytes).unwrap_or(Value::Null),
+    )
+}
+
+/// Index `p`: `active` true on docs 1 and 3, false on 2 and 4; `tag` red on
+/// 1 and 2, blue on 3 and 4. `mapped` declares both fields; otherwise the
+/// engine infers them.
+async fn seeded(mapped: bool) -> (axum::Router, tempfile::TempDir) {
+    let (app, dir) = app().await;
+    if mapped {
+        let (st, body) = send(
+            &app,
+            "PUT",
+            "/p",
+            "application/json",
+            json!({"mappings": {"properties": {
+                "active": {"type": "boolean"},
+                "tag": {"type": "keyword"}
+            }}})
+            .to_string(),
+        )
+        .await;
+        assert_eq!(st, StatusCode::OK, "create index: {body}");
+    }
+    let ndjson = "{\"index\":{\"_id\":\"1\"}}\n{\"active\":true,\"tag\":\"red\"}\n\
+                  {\"index\":{\"_id\":\"2\"}}\n{\"active\":false,\"tag\":\"red\"}\n\
+                  {\"index\":{\"_id\":\"3\"}}\n{\"active\":true,\"tag\":\"blue\"}\n\
+                  {\"index\":{\"_id\":\"4\"}}\n{\"active\":false,\"tag\":\"blue\"}\n";
+    let (st, body) = send(
+        &app,
+        "POST",
+        "/p/_bulk?refresh=true",
+        "application/x-ndjson",
+        ndjson.to_string(),
+    )
+    .await;
+    assert_eq!(st, StatusCode::OK, "bulk index: {body}");
+    assert_eq!(body["errors"], json!(false), "bulk errors: {body}");
+    (app, dir)
+}
+
+async fn total(app: &axum::Router, path: &str, query: &Value) -> (StatusCode, Value) {
+    let (st, resp) = send(
+        app,
+        "POST",
+        path,
+        "application/json",
+        json!({ "query": query }).to_string(),
+    )
+    .await;
+    let got = if path.ends_with("_count") {
+        resp["count"].clone()
+    } else {
+        resp["hits"]["total"]["value"].clone()
+    };
+    (st, got)
+}
+
+fn qs(query: &str) -> Value {
+    json!({"query_string": {"query": query}})
+}
+
+fn lenient_match(value: &str) -> Value {
+    json!({"match": {"active": {"query": value, "lenient": true}}})
+}
+
+/// Exact spellings match, any other spelling matches nothing, and a clause
+/// that refuses the value inside a compound query behaves as an empty clause
+/// (`NOT` of it keeps every doc, as `MatchNoDocsQuery` does in ES).
+fn lenient_cases() -> Vec<(String, Value, u64)> {
+    let mut cases: Vec<(String, Value, u64)> = vec![
+        ("qs active:true".into(), qs("active:true"), 2),
+        ("qs active:false".into(), qs("active:false"), 2),
+        ("qs active:TRUE".into(), qs("active:TRUE"),
```

**File**: `engine/crates/xerj-api/tests/boolean_match_in_filter_context_3487.rs` (added, +234/-0)
```diff
@@ -0,0 +1,234 @@
+//! Issue #3487: a `match` on a `boolean` field inside `constant_score.filter`
+//! or `bool.filter` matched nothing until the first `_flush`, and `_count`
+//! disagreed with `_search`. Index `b` holds three docs (`active`: true,
+//! false, true).
+//!
+//! ```text
+//! index    query                                         _search  _count   after _flush
+//! dynamic  match {active: true}                          2        2        2 / 2
+//! dynamic  constant_score.filter.match {active: true}    0        0        2 / 2
+//! dynamic  bool.filter [match {active: true}]            0        0        2 / 2
+//! mapped   constant_score.filter.match {active: true}    2        0        2 / 2
+//! mapped   bool.filter [match {active: true}]            2        0        2 / 2
+//! ```
+//!
+//! Two causes. The wrapped clause is answered by the stored-doc scan, whose
+//! `Match` arm had no case for a JSON boolean doc value (#3178 added it). And
+//! the API-layer `match` to `term` rewrite reads only the explicit mapping,
+//! so it never saw a dynamically mapped boolean; the engine answered the
+//! clause as a tokenised `match` instead of the exact `term` ES runs.
+//!
+//! Every spelling of the value (`true`, `"true"`, `{"query": "true"}`) must
+//! give ES's answer on `_search` and `_count`, mapped and dynamic, before and
+//! after `_flush`.
+#![allow(
+    clippy::disallowed_methods,
+    reason = "integration test; the #1122 rule (engine/clippy.toml) guards the shipped node"
+)]
+
+use axum::body::Body;
+use axum::http::{Request, StatusCode};
+use serde_json::{json, Value};
+use tower::ServiceExt;
+
+async fn app() -> (axum::Router, tempfile::TempDir) {
+    let dir = tempfile::tempdir().expect("tempdir");
+    let mut config = xerj_common::config::Config::default();
+    config.server.data_dir = dir.path().to_string_lossy().into_owned();
+    config.storage.wal_sync = xerj_common::config::WalSync::Async;
+    let metrics = xerj_common::metrics::Metrics::new().expect("metrics");
+    let engine = xerj_engine::Engine::new(config.clone()).expect("engine");
+    let state = xerj_api::state::AppState::new(config, engine, metrics);
+    (xerj_api::router::build_es_compat_router(state), dir)
+}
+
+async fn send(
+    app: &axum::Router,
+    method: &str,
+    path: &str,
+    ctype: &str,
+    body: String,
+) -> (StatusCode, Value) {
+    let mut req = Request::builder().method(method).uri(path);
+    if !body.is_empty() {
+        req = req.header("content-type", ctype);
+    }
+    let response = app
+        .clone()
+        .oneshot(req.body(Body::from(body)).unwrap())
+        .await
+        .unwrap();
+    let status = response.status();
+    let bytes = axum::body::to_bytes(response.into_body(), usize::MAX)
+        .await
+        .unwrap();
+    (
+        status,
+        serde_json::from_slice(&bytes).unwrap_or(Value::Null),
+    )
+}
+
+/// Index `b` with `active` true / false / true. `mapped` declares `active` as
+/// `boolean`; otherwise the field is inferred from the first document.
+async fn seeded(mapped: bool) -> (axum::Router, tempfile::TempDir) {
+    let (app, dir) = app().await;
+    if mapped {
+        let (st, body) = send(
+            &app,
+            "PUT",
+            "/b",
+            "application/json",
+            json!({"mappings": {"properties": {"active": {"type": "boolean"}}}}).to_string(),
+        )
+        .await;
+        assert_eq!(st, StatusCode::OK, "create index: {body}");
+    }
+    let ndjson = "{\"index\":{\"_id\":\"1\"}}\n{\"active\":true}\n\
+                  {\"index\":{\"_id\":\"2\"}}\n{\"active\":false}\n\
+                  {\"index\":{\"_id\":\"3\"}}\n{\"active\":true}\n";
+    let (st, body) = send(
+        &app,
+        "POST",
+        "/b/_bulk?refresh=true",
+        "application/x-ndjson",
+        ndjson.to_string(),
+    )
+    .await;
+    assert_eq!(st, StatusCode::OK, "bulk index: {body}");
+    assert_eq!(body["errors"], json!(false), "bulk errors: {body}");
+    (app, dir)
+}
+
+async fn total(app: &axum::Router, path: &str, query: &Value) -> (StatusCode, Value) {
+    let (st, resp) = send(
+        app,
+        "POST",
+        path,
+        "application/json",
+        json!({ "query": query }).to_string(),
+    )
+    .await;
+    let got = if path.ends_with("_count") {
+        resp["count"].clone()
+    } else {
+        resp["hits"]["total"]["value"].clone()
+    };
+    (st, got)
+}
+
+/// `match {active: <spelling>}` for every accepted spelling of `value`.
+fn match_clauses(value: bool) -> Vec<Value> {
+    let text = value.to_string();
+    vec![
+        json!({"match": {"active": value}}),
+        json!({"match": {"active": text}}),
+        json!({"match": {"active": {"query": text}}}),
+        json!({"match": {"active": {"query": value}}}),
+    ]
+}
+
+/// The clause wrapped the ways #3487 reports (`constant_score.filter`,
+/// `bool.filter`), plus the other `bool` slots and the bare clause so a
+/
```

**File**: `engine/crates/xerj-api/tests/snapshot_listing.rs` (added, +180/-0)
```diff
@@ -0,0 +1,180 @@
+use axum::body::Body;
+use axum::http::{Request, StatusCode};
+use http_body_util::BodyExt;
+use serde_json::{json, Value};
+use tower::ServiceExt;
+use xerj_api::{router::build_es_compat_router, state::AppState};
+use xerj_common::{config::Config, metrics::Metrics};
+use xerj_engine::Engine;
+
+fn app(config: &Config) -> axum::Router {
+    build_es_compat_router(AppState::new(
+        config.clone(),
+        Engine::new(config.clone()).unwrap(),
+        Metrics::new().unwrap(),
+    ))
+}
+
+async fn send(app: &axum::Router, method: &str, path: &str, body: Value) -> (StatusCode, Value) {
+    let response = app
+        .clone()
+        .oneshot(
+            Request::builder()
+                .method(method)
+                .uri(path)
+                .header("content-type", "application/json")
+                .body(Body::from(body.to_string()))
+                .unwrap(),
+        )
+        .await
+        .unwrap();
+    let status = response.status();
+    let bytes = response.into_body().collect().await.unwrap().to_bytes();
+    (status, serde_json::from_slice(&bytes).unwrap())
+}
+
+#[tokio::test]
+async fn snapshot_listing_reads_committed_manifests_after_restart() {
+    let data = tempfile::tempdir().unwrap();
+    let mut config = Config::default();
+    config.server.data_dir = data.path().to_str().unwrap().into();
+    config.auth.enabled = false;
+    let repository = json!({"type": "fs", "settings": {"location": data.path().join("backups")}});
+    let first = app(&config);
+    assert_eq!(
+        send(&first, "PUT", "/_snapshot/backups", repository.clone())
+            .await
+            .0,
+        StatusCode::OK
+    );
+    assert_eq!(
+        send(&first, "GET", "/_snapshot/backups/_all", json!({})).await,
+        (StatusCode::OK, json!({"snapshots": []}))
+    );
+    assert_eq!(
+        send(&first, "PUT", "/docs", json!({})).await.0,
+        StatusCode::OK
+    );
+    for name in ["second", "first"] {
+        let (status, response) = send(
+            &first,
+            "PUT",
+            &format!("/_snapshot/backups/{name}"),
+            json!({"indices": "docs"}),
+        )
+        .await;
+        assert_eq!(status, StatusCode::OK, "{response}");
+    }
+    // A crash can leave a fully written manifest in an unpublished sibling.
+    for name in [
+        ".first.building-00000000000000000000000000000001",
+        ".first.replaced-00000000000000000000000000000002",
+    ] {
+        let work = data.path().join("backups").join(name);
+        std::fs::create_dir(&work).unwrap();
+        std::fs::copy(
+            data.path().join("backups/first/manifest.json"),
+            work.join("manifest.json"),
+        )
+        .unwrap();
+    }
+    std::fs::create_dir(data.path().join("backups/incomplete")).unwrap();
+    drop(first);
+    let restarted = app(&config);
+    send(&restarted, "PUT", "/_snapshot/backups", repository).await;
+    let (status, response) = send(&restarted, "GET", "/_snapshot/backups/_all", json!({})).await;
+    assert_eq!(status, StatusCode::OK, "{response}");
+    let snapshots = response["snapshots"].as_array().unwrap();
+    assert_eq!(snapshots.len(), 2);
+    assert_eq!(snapshots[0]["snapshot"], "first");
+    assert_eq!(snapshots[1]["snapshot"], "second");
+    let (status, wildcard) = send(&restarted, "GET", "/_snapshot/backups/*", json!({})).await;
+    assert_eq!(status, StatusCode::OK);
+    assert_eq!(wildcard, response);
+    struct NoIndices;
+    impl xerj_engine::index_guard::IndexVisibility for NoIndices {
+        fn visible(&self, _: &str) -> bool {
+            false
+        }
+    }
+    let hidden = xerj_engine::index_guard::scoped(
+        std::sync::Arc::new(NoIndices),
+        send(&restarted, "GET", "/_snapshot/backups/_all", json!({})),
+    )
+    .await;
+    assert_eq!(hidden, (StatusCode::OK, json!({"snapshots": []})));
+    let hidden = xerj_engine::index_guard::scoped(
+        std::sync::Arc::new(NoIndices),
+        send(&restarted, "GET", "/_snapshot/backups/first", json!({})),
+    )
+    .await;
+    assert_eq!(hidden.0, StatusCode::NOT_FOUND);
+    let special = ".published.building-00000000000000000000000000000003";
+    let (status, created) = send(
+        &restarted,
+        "PUT",
+        &format!("/_snapshot/backups/{special}"),
+        json!({"indices": "docs"}),
+    )
+    .await;
+    assert_eq!(status, StatusCode::OK, "{created}");
+    let (status, special_info) = send(
+        &restarted,
+        "GET",
+        &format!("/_snapshot/backups/{special}"),
+        json!({}),
+    )
+    .await;
+    assert_eq!(status, StatusCode::OK, "{special_info}");
+    assert_eq!(special_info["snapshots"][0]["snapshot"], special);
+    for snapshot in snapshots {
+        assert_eq!(snapshot["indices"], json!(["docs"]));
+        assert!(snapshot.get("xerj_files").is_none());
+    }
+    let (status, named) = send(&restarted, "GET", "/_snapshot/backups/first", json
```

**File**: `engine/crates/xerj-autoindex/src/generation_catalog.rs` (modified, +129/-11)
```diff
@@ -6,9 +6,11 @@
 //! complete, retry-stable projection without performing HTTP I/O.
 
 use crate::catalog;
+use crate::state::Plan;
 use crate::sync::{CommittedManifest, GenerationManifest, SyncOperationKind};
 use anyhow::{Context, Result};
 use serde_json::{json, Value};
+use std::borrow::Cow;
 use std::collections::{BTreeMap, BTreeSet};
 
 #[derive(Debug, Clone, PartialEq)]
@@ -170,6 +172,11 @@ pub fn project_generation(
         .execution
         .as_ref()
         .context("catalog generation has no execution identity")?;
+    // #3805: a plan sealed before junk rows were required to own their catalog
+    // id can name one content key twice. Resolve that here, deterministically,
+    // instead of refusing a generation whose durable replay would then fail on
+    // every pass and every restart.
+    let desired_plan = settled_plan(&desired.plan);
     let mut documents = BTreeMap::new();
     let mut managed_ids = BTreeSet::new();
     // #294 tripwire: counted from the sealed manifest, so a resumed or no-op
@@ -214,7 +221,7 @@ pub fn project_generation(
         .collect();
 
     for group in &desired.groups {
-        let assignment = desired.plan.files.get(&group.content_id).with_context(|| {
+        let assignment = desired_plan.files.get(&group.content_id).with_context(|| {
             format!(
                 "catalog group {} has no desired file assignment",
                 group.group_id
@@ -259,7 +266,7 @@ pub fn project_generation(
         }
     }
 
-    for junk in &desired.plan.junk_files {
+    for junk in &desired_plan.junk_files {
         // A junk/skipped file has no `plan.files` entry by construction, so
         // these cannot double-count the groups above.
         code.observe(&junk.format, 0);
@@ -292,7 +299,7 @@ pub fn project_generation(
         sum.checked_add(group.expected_junk_records)
             .context("catalog total junk-record count overflow")
     })?;
-    for dataset in &desired.plan.datasets {
+    for dataset in &desired_plan.datasets {
         let stats = dataset_stats.get(&dataset.slug).with_context(|| {
             format!(
                 "catalog generation has no exact statistics for dataset {}",
@@ -342,7 +349,7 @@ pub fn project_generation(
         .iter()
         .map(|group| 1usize + group.aliases.len())
         .sum::<usize>()
-        .checked_add(desired.plan.junk_files.len())
+        .checked_add(desired_plan.junk_files.len())
         .context("catalog file count overflow")?;
     let mut run_doc = json!({
         "doc_kind": "run",
@@ -355,8 +362,8 @@ pub fn project_generation(
         "files_total": files_total,
         "unique_content_files": desired.groups.len(),
         "files_indexed": desired.groups.len(),
-        "duplicate_files": desired.plan.duplicate_files.len(),
-        "files_junk": desired.plan.junk_files.len(),
+        "duplicate_files": desired_plan.duplicate_files.len(),
+        "files_junk": desired_plan.junk_files.len(),
         "records_total": total_records,
         "junk_records_total": total_junk_records,
         // Code/AST coverage (`CodeCoverage`): `records_total` counts records,
@@ -365,28 +372,27 @@ pub fn project_generation(
         "code_files": code.files,
         "code_files_indexed": code.indexed,
         "code_files_junked": code.junked,
-        "semantic": desired
-            .plan
+        "semantic": desired_plan
             .datasets
             .iter()
             .any(|dataset| dataset.semantic_field.is_some()),
     });
     // #2336: absent unless every PDF failed to start the isolated parser, so
     // a generation with no such failure serializes the run document it always
     // did. The terminal line reads this field back and exits 1.
-    if let Some(n) = desired.plan.pdf_worker_unavailable_count() {
+    if let Some(n) = desired_plan.pdf_worker_unavailable_count() {
         run_doc["pdf_worker_unavailable"] = json!(n);
     }
     // #2370: omitted when no family is entirely or mostly junked, so a clean
     // generation serializes the run document it always did.
-    let family_warnings = crate::family_junk::from_groups(&desired.plan, &desired.groups);
+    let family_warnings = crate::family_junk::from_groups(&desired_plan, &desired.groups);
     if !family_warnings.is_empty() {
         run_doc["family_junk_warnings"] = serde_json::to_value(&family_warnings)
             .expect("family junk warnings are strings and counts");
     }
     // #929: a generation that lacks a dataset says so in the one document every
     // reader of the corpus starts from (`Plan::refused_run_fields`).
-    for (key, value) in desired.plan.refused_run_fields() {
+    for (key, value) in desired_plan.refused_run_fields() {
         run_doc[key] = value;
     }
     managed_ids.insert(format!("run:{}", metadata.generation_id));
@@ -508,6 +514,20 @@ fn insert_unique(documents: &mut BTreeMap<String, Value>, id: String, doc: Value
     Ok(())
 }
 
+/// The plan as the catalog mu
```

**File**: `engine/crates/xerj-autoindex/src/incremental_reconcile_http_tests.rs` (modified, +152/-0)
```diff
@@ -8166,3 +8166,155 @@ fn no_graph_batch_synced_snapshot_and_unsynced_committed_converge_end_to_end() {
         "edited file content must be live in gen 2"
     );
 }
+
+/// Rewrite the pending generation's sealed plan the way builds before the
+/// junk-ownership rule sealed it: an indexed file whose content key also has a
+/// stale skipped row, and one junk file listed twice (its rejection, then the
+/// quarantine of the same content). The manifest digest is recomputed, so the
+/// journal stays internally valid — only the plan repeats keys.
+fn seal_repeated_junk_keys(state_dir: &Path, live_rel: &str, junk_rel: &str) {
+    let path = state_dir.join("journal.ndjson");
+    let mut lines: Vec<String> = fs::read_to_string(&path)
+        .unwrap()
+        .lines()
+        .map(str::to_owned)
+        .collect();
+    let index = lines
+        .iter()
+        .rposition(|line| {
+            serde_json::from_str::<Value>(line)
+                .ok()
+                .is_some_and(|event| event["kind"] == "sync_begin")
+        })
+        .expect("a pending generation was sealed");
+    let mut sync: crate::sync::PendingSync = serde_json::from_str(&lines[index]).unwrap();
+    let live_key = sync
+        .desired
+        .plan
+        .files
+        .iter()
+        .find(|(_, assignment)| assignment.rel == live_rel)
+        .map(|(key, _)| key.clone())
+        .expect("the changed file is indexed by the sealed generation");
+    let rejected = sync
+        .desired
+        .plan
+        .junk_files
+        .iter()
+        .find(|junk| junk.rel == junk_rel)
+        .cloned()
+        .expect("the binary file is junk in the sealed generation");
+    sync.desired.plan.junk_files.push(JunkFile {
+        file_key: live_key,
+        rel: live_rel.into(),
+        format: "csv".into(),
+        status: "skipped".into(),
+        reason: "changed while this run was reading it".into(),
+        bytes: 1,
+    });
+    sync.desired.plan.junk_files.push(JunkFile {
+        status: "skipped".into(),
+        reason: "changed while this run was reading it".into(),
+        ..rejected
+    });
+    sync.desired_manifest_digest = crate::sync::manifest_digest(&sync.desired).unwrap();
+    let mut record = serde_json::to_value(&sync).unwrap();
+    record["kind"] = Value::String("sync_begin".into());
+    lines[index] = record.to_string();
+    fs::write(&path, lines.join("\n") + "\n").unwrap();
+}
+
+/// #3805: `watch: pass 0 FAILED: catalog projection contains duplicate document
+/// ID file:…`. A generation sealed with a plan that names one content key twice
+/// is replayed from the journal, never rebuilt, so every pass and every restart
+/// died at the same catalog projection and the index stopped updating for good.
+/// The restart must publish that generation and converge on what a fresh run
+/// builds, keeping the newest bytes of the file that was being rewritten.
+#[test]
+fn a_sealed_generation_that_repeats_a_content_key_publishes_after_a_restart() {
+    let _guard = HTTP_E2E_LOCK.lock().unwrap_or_else(|p| p.into_inner());
+    let corpus = tempfile::tempdir().unwrap();
+    let state_dir = tempfile::tempdir().unwrap();
+    let root = corpus.path().canonicalize().unwrap();
+    fs::write(root.join("a.csv"), "id,value\n1,alpha\n").unwrap();
+    fs::write(root.join("b.csv"), "id,value\n2,beta\n").unwrap();
+    fs::write(
+        root.join("blob.bin"),
+        b"\x00\x01\x02\x03 not a document \x00",
+    )
+    .unwrap();
+    let endpoint = HttpEndpoint::start();
+    let config = cfg(&root, state_dir.path(), &endpoint.url, false);
+    let mut carry = crate::watch::Carry::default();
+    crate::watch::one_pass(&config, &root, &mut carry, &crate::watch::ChangeSet::full())
+        .0
+        .unwrap();
+
+    // The file is rewritten and the pass that publishes it is cut short after
+    // its generation was sealed.
+    fs::write(root.join("a.csv"), "id,value\n1,alpha-two\n").unwrap();
+    endpoint.state.lock().unwrap().fail_next_data_bulk = true;
+    let burst = crate::watch::ChangeSet::from_paths(&[root.join("a.csv")]);
+    let (outcome, _) = crate::watch::one_pass(&config, &root, &mut carry, &burst);
+    assert!(outcome.is_err(), "the injected bulk failure fails the pass");
+    assert_eq!(journal_events(state_dir.path(), "sync_begin"), 2);
+    assert_eq!(journal_events(state_dir.path(), "sync_commit"), 1);
+    seal_repeated_junk_keys(state_dir.path(), "a.csv", "blob.bin");
+
+    // `watch::run`'s pass 0 after a restart: an empty cache and a full burst.
+    let mut restarted = crate::watch::Carry::default();
+    let (outcome, _) = crate::watch::one_pass(
+        &config,
+        &root,
+        &mut restarted,
+        &crate::watch::ChangeSet::full(),
+    );
+    let message = outcome
+        .as_ref()
+        .err()
+        .map(|error| format!("{error:#}"))
+        .unwrap_or_default();
+    assert!(
+        !message.contains("duplicate document ID"),
+       
```

#### Recent Merged Pull Requests:
- **PR #3963** (2026-12-13): hub: author-approved contribution candidates (14605 repos) (@xerj-team)
- **PR #3962** (closed): cla: add RahulAdyaa to .contributors (@RahulAdyaa)
- **PR #3961** (2026-12-13): hub: author-approved contribution candidates (14605 repos) (@xerj-team)
- **PR #3960** (closed): fix(npm): honor byte and timeout limits for memory-only hooks (@RahulAdyaa)
- **PR #3959** (2026-12-13): hub: author-approved contribution candidates (14606 repos) (@xerj-team)
- **PR #3958** (closed): fix(autoindex): recover sealed generations containing duplicate file statuses (#3805) (@ZuyVladislav)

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

## X. engine,release): glibc 2.35 floor, distinct-field bulk mapping, free-RAM cap, an

**RULE**:
When implementing operations in `.github/workflows/release.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xerj-org/xerj. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `91670111`: engine,release): glibc 2.35 floor, distinct-field bulk mapping, free-RAM cap, and companion-omitting BM25 hydration. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/release.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
          # gnu is pinned to Ubuntu 22.04 (glibc 2.35), not ubuntu-latest.
          # ubuntu-latest moved to Ubuntu 26.04 in November 2026; a binary
          # linked there requires GLIBC_2.43 (libm) and does not start on
          # Debian 13 (2.41) or Ubuntu 24.04 (2.39). glibc keeps old symbol
          # versions, so 2.35 runs on Debian 12+, Ubuntu 22.04+, and current
          # Fedora/RHEL 10. The check below fails the job if a newer symbol
          # sneaks in. 22.04 runners are deprecated and retire 2027-04-17;
          # before that, move this leg to a 2.35 sysroot (container or
          # zigbuild) rather than back to ubuntu-latest.
            os: ubuntu-22.04
            glibc_max: "2.35"
          # Same glibc floor as the x86_64 gnu leg: the cross libc is the
          # runner's libc6-dev-arm64-cross, so this image must be 22.04 too.
            os: ubuntu-22.04
            glibc_max: "2.35"
      # The gnu legs are built on Ubuntu 22.04 so the shipped binary's
      # newest GLIBC_* version stays <= 2.35. This fails the job if a
      # toolchain or a C dependency links a newer symbol anyway.
      - name: Check glibc baseline (linux-gnu)
        if: matrix.gli
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            os: ubuntu-latest
            os: ubuntu-latest
          # These legs all run on ubuntu-latest, where dpkg-deb is preinstalled.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `91670111` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
