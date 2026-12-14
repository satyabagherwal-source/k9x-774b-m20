# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xerj-org-xerj-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org-xerj-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T19:52:43.201Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xerj-org-xerj-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org-xerj-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T19:52:43.201Z`  
> **Learning ID**: `LEARN-EVO-xerj-org-xerj-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), C (Market & Business Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xerj-org-xerj-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xerj-org-xerj-learnings.md`  
> **Source**: github ([https://github.com/xerj-org/xerj](https://github.com/xerj-org/xerj))  
> **Source Version**: `4206aa77`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T19:52:34.389Z  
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
> **Harvest Timestamp**: 2026-12-14T19:52:34.247Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xerj-org/xerj`
- **Description**: AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, agent memory and RAG. Elasticsearch-compatible API; Corpus Hub serves hundreds of reference memory corpora.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 27274 stars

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

### Incident Patch 1: `461a1a06` (2026-12-13)
**Commit Message**: hardening(server,engine,docs): bound Tokio/Rayon pools under tight memory caps and document WSL2 .wslconfig (#1122)

Motivation
----------
Complete the remaining actionable hardening items on #1122 after PR #3754:
1. Verify no new production std::thread::spawn / Builder::spawn / scoped std
   spawn violations landed across the workspace crates.
2. Bound Tokio worker_threads and max_blocking_threads cleanly under tight
   memory caps (limits.max_process_memory_mb <= 2048, XERJ_MAX_PROCESS_MEMORY_MB,
   small cgroups, or low available RAM), and harden Rayon global search-pool
   initialization against spawn-failure fallback into Rayon's default
   unguarded std::thread::Builder pool.
3. Document WSL2 VM OOM mitigation (.wslconfig memory/swap limits and pinning
   max_process_memory_mb below the VM ceiling).

Root cause / changes
--------------------
- engine/crates/xerj-server/src/main.rs:
  * Added resolve_runtime_memory_budget_mb, detect_runtime_memory_budget_mb,
    peek_config_max_process_memory_mb, runtime_worker_threads,
    additional_blocking_threads_for_memory, and build_runtime_with_blocking.
  * On roomy hosts (>= 16 GiB RAM / 8 GiB+ cap) worker_threads and
    max_blockin

**File**: `docs/LOCAL_NODE.md` (modified, +7/-0)
```diff
@@ -91,6 +91,13 @@ still starting is acted on too, also within the budget (#3418).
   [the CLI reference](https://xerj.org/docs/cli#service).
 - **Windows**: the spawn code compiles for `x86_64-pc-windows-msvc`, but no
   test runs it on Windows.
+- **WSL2 VM memory ceiling**: under heavy ingest inside WSL2, the `vmmem` VM
+  can OOM-kill the node (or crash the VM with no panic line) when the VM or
+  Windows commit limit is exhausted (#1122). Set explicit `memory` and `swap`
+  caps in `%UserProfile%\.wslconfig` (then `wsl --shutdown`) and set
+  `XERJ_MAX_PROCESS_MEMORY_MB` / `[limits] max_process_memory_mb` below the
+  VM limit so XERJ's breaker drains before the VM dies. See
+  [docs/recipes/production-deployment.md](./recipes/production-deployment.md#running-inside-wsl2-wslconfig-memory-limit).
 - **A node stopped with SIGSTOP or Ctrl-Z** in its own terminal still
   accepts TCP connections, so clients do not start a second one. Their calls
   time out instead (30 s per MCP call). If it was stopped before it opened
```

**File**: `docs/recipes/production-deployment.md` (modified, +39/-0)
```diff
@@ -422,6 +422,45 @@ processes already hold most of the RAM, the startup log adds a
 `memory: only … is available right now` warning. In that case set
 `max_process_memory_mb` to fit what is left.
 
+#### Running inside WSL2 (`.wslconfig` memory limit)
+
+When running XERJ inside Windows Subsystem for Linux 2 (WSL2), the Linux
+utility VM (`vmmem`) has its own memory ceiling — by default 50% of Windows
+host RAM — and shares commit space with Windows. Under sustained bulk ingest
+or heavy merges, anonymous heap plus Linux page cache for memory-mapped
+segments can push `vmmem` to that ceiling. When the WSL2 VM itself hits its
+memory or Windows host commit limit, Windows or the guest kernel can terminate
+the process (or crash the VM) with `SIGKILL` and no panic or `FATAL` line,
+before XERJ's in-process breaker can drain (#1122).
+
+To keep WSL2 runs stable:
+
+1. **Set an explicit VM ceiling and swap in `%UserProfile%\.wslconfig` on
+   Windows**, leaving comfortable headroom for Windows and desktop apps, then
+   restart WSL with `wsl --shutdown`:
+
+   ```ini
+   [wsl2]
+   memory=8GB
+   swap=4GB
+   ```
+
+2. **Pin XERJ's process cap below the WSL2 VM ceiling** so XERJ's circuit
+   breaker rejects excess writes with HTTP `429` and flushes/drains *before*
+   the VM runs out of memory. For an 8 GB WSL2 VM, start with 4 GiB:
+
+   ```toml
+   [limits]
+   max_process_memory_mb = 4096
+   ```
+
+   Or pass `XERJ_MAX_PROCESS_MEMORY_MB=4096` in the environment. On tight caps
+   (`<= 2048` MiB) or small VMs, XERJ also automatically scales down its Tokio
+   worker and blocking thread pools to stay within the memory budget.
+
+3. **Verify inside WSL2** with `free -h` and check the startup log's
+   `memory: detected …` line to confirm XERJ sees the intended ceiling.
+
 ### Bound retained segment hydration
 
 Every index shares one process-wide admission authority for the seven
```

**File**: `engine/crates/xerj-engine/src/pools.rs` (modified, +136/-11)
```diff
@@ -108,27 +108,102 @@ pub fn sizing() -> PoolSizing {
     *SIZING.get_or_init(|| resolve(&EngineConfig::default(), None).sizing)
 }
 
+#[derive(Debug, PartialEq, Eq)]
+enum GlobalPoolOutcome {
+    Installed(usize),
+    DegradedToOne(String),
+    AlreadyInitialized(usize),
+    Unavailable(String),
+}
+
+fn is_global_pool_already_initialized(err_msg: &str) -> bool {
+    err_msg
+        .to_ascii_lowercase()
+        .contains("already been initialized")
+}
+
+/// Pure fallback logic for [`install_search_pool`] (#1122).
+///
+/// `rayon::current_num_threads()` lazily initializes Rayon's global pool with
+/// `std::thread::Builder::spawn` (and panics/aborts under `panic = "abort"`) if
+/// no global pool exists yet. Only call `current_threads` when `build_global`
+/// failed because a global pool was *already* initialized; on an OS spawn
+/// failure (`EAGAIN` / `ENOMEM`), retry with 1 safe thread instead.
+fn install_global_pool_with<F, G>(
+    threads: usize,
+    mut build_global: F,
+    current_threads: G,
+) -> GlobalPoolOutcome
+where
+    F: FnMut(usize) -> Result<(), String>,
+    G: FnOnce() -> usize,
+{
+    let width = threads.max(1);
+    match build_global(width) {
+        Ok(()) => GlobalPoolOutcome::Installed(width),
+        Err(err) if is_global_pool_already_initialized(&err) => {
+            GlobalPoolOutcome::AlreadyInitialized(current_threads())
+        }
+        Err(err) if width > 1 => match build_global(1) {
+            Ok(()) => GlobalPoolOutcome::DegradedToOne(err),
+            Err(retry) if is_global_pool_already_initialized(&retry) => {
+                GlobalPoolOutcome::AlreadyInitialized(current_threads())
+            }
+            Err(retry) => {
+                GlobalPoolOutcome::Unavailable(format!("{err}; one-thread retry: {retry}"))
+            }
+        },
+        Err(err) => GlobalPoolOutcome::Unavailable(err),
+    }
+}
+
 /// Search fan-out runs on rayon's *global* pool, so honouring
 /// `engine.search_workers` means building that pool explicitly — rayon
 /// otherwise defaults it to every core on first use.
 ///
 /// `build_global` can only succeed once per process. If some par_iter already
 /// ran, the request cannot be honoured; that is reported with the width the
-/// process actually has, instead of leaving the operator to guess.
+/// process actually has, instead of leaving the operator to guess. If building
+/// the wide pool fails to spawn threads (`EAGAIN` / `ENOMEM`), retry at one
+/// thread through [`safe_rayon_spawn`] rather than falling into rayon's
+/// default unguarded global-pool initializer (#1122).
 fn install_search_pool(threads: usize) {
     static DONE: std::sync::Once = std::sync::Once::new();
     DONE.call_once(|| {
-        if let Err(err) = rayon::ThreadPoolBuilder::new()
-            .num_threads(threads)
-            .thread_name(|i| format!("xerj-search-{i}"))
-            .spawn_handler(safe_rayon_spawn)
-            .build_global()
-        {
-            let actual = rayon::current_num_threads();
-            if actual != threads {
+        let width = threads.max(1);
+        let outcome = install_global_pool_with(
+            width,
+            |n| {
+                rayon::ThreadPoolBuilder::new()
+                    .num_threads(n)
+                    .thread_name(|i| format!("xerj-search-{i}"))
+                    .spawn_handler(safe_rayon_spawn)
+                    .build_global()
+                    .map_err(|e| e.to_string())
+            },
+            rayon::current_num_threads,
+        );
+        match outcome {
+            GlobalPoolOutcome::Installed(_) => {}
+            GlobalPoolOutcome::DegradedToOne(err) => {
                 tracing::warn!(
-                    "engine.search_workers={threads} could not be applied ({err}); search \
-                     fan-out runs on the already-initialised global pool of {actual} threads"
+                    "engine.search_workers={width} could not start all threads ({err}); \
+                     search fan-out degraded to 1 thread (#1122)"
+                );
+            }
+            GlobalPoolOutcome::AlreadyInitialized(actual) => {
+                if actual != width {
+                    tracing::warn!(
+                        "engine.search_workers={width} could not be applied (global pool already \
+                         initialized); search fan-out runs on the already-initialised global pool \
+                         of {actual} threads"
+                    );
+                }
+            }
+            GlobalPoolOutcome::Unavailable(err) => {
+                tracing::error!(
+                    "engine.search_workers={width} global pool could not be initialized ({err}) \
+                     (#1122)"
                 );
             }
         }
@@ -472,4 +547,54 @@ mod tests {
         });
         assert_eq!(sum, (0..64u32).sum::<u32>());
     }
+
+    /// #1122: if Rayon's global pool fails to spawn a wide pool (`EAGAI
```

**File**: `engine/crates/xerj-server/src/main.rs` (modified, +356/-9)
```diff
@@ -3930,14 +3930,17 @@ fn main() -> Result<()> {
     // Cores from the resource policy, so `XERJ_NUM_CPUS` and a container CPU
     // quota reach the async runtime the same way they reach every pool (#240).
     let cores = xerj_common::resource::cores();
-    // ~8× cores, clamped to a sane band; env override wins.
-    let worker_threads = std::env::var("TOKIO_WORKER_THREADS")
+    let memory_budget_mb = detect_runtime_memory_budget_mb();
+    // ~8× cores, clamped to a sane band and bounded under tight memory caps
+    // (#1122); explicit TOKIO_WORKER_THREADS always wins for worker count.
+    let env_workers = std::env::var("TOKIO_WORKER_THREADS")
         .ok()
         .and_then(|v| v.parse::<usize>().ok())
-        .filter(|&n| n > 0)
-        .unwrap_or_else(|| (cores * 8).clamp(64, 512));
-    let rt = build_runtime(worker_threads)?;
-    let blocking_pool_warm_target = additional_blocking_threads(worker_threads);
+        .filter(|&n| n > 0);
+    let worker_threads = runtime_worker_threads(cores, env_workers, memory_budget_mb);
+    let blocking_pool_warm_target =
+        additional_blocking_threads_for_memory(worker_threads, memory_budget_mb);
+    let rt = build_runtime_with_blocking(worker_threads, blocking_pool_warm_target)?;
     run_to_exit(rt, async_main(blocking_pool_warm_target))
 }
 
@@ -4051,6 +4054,188 @@ fn additional_blocking_threads(worker_threads: usize) -> usize {
     blocking_thread_cap(worker_threads).saturating_sub(worker_threads.max(1))
 }
 
+/// MiB of memory budget per Tokio runtime thread slot when bounding pools
+/// under tight memory caps (#1122).
+///
+/// Each Tokio thread reserves [`RT_THREAD_STACK_SIZE`] (4 MiB) of stack
+/// virtual address space plus kernel task state, alternate signal stack, and
+/// allocator thread caches. Allocating at most one worker slot and one
+/// blocking slot per 64 MiB keeps combined Tokio stack virtual memory within
+/// ~12.5% of the memory cap (e.g. at 2048 MiB: ≤32 workers + ≤32 blocking =
+/// 256 MiB instead of up to 512 workers + 512 blocking = 4 GiB), while leaving
+/// roomy hosts (≥16 GiB RAM / 8 GiB+ cap) on the existing policy.
+const RUNTIME_MEMORY_MB_PER_THREAD_SLOT: u64 = 64;
+
+/// Best-effort read of `--config` / `-c` from server CLI arguments before the
+/// runtime is constructed. Returns `None` if omitted or malformed.
+fn peek_config_path_from_args(args: &[String]) -> Option<PathBuf> {
+    let mut iter = args.iter();
+    while let Some(arg) = iter.next() {
+        if matches!(arg.as_str(), "--config" | "-c") {
+            let val = iter.next()?;
+            if !looks_like_flag(val) {
+                return Some(PathBuf::from(val));
+            }
+            return None;
+        }
+    }
+    None
+}
+
+/// Best-effort extraction of `[limits].max_process_memory_mb` from raw TOML.
+fn peek_max_process_memory_mb_from_toml(raw: &str) -> Option<u64> {
+    let parsed: toml::Value = toml::from_str(raw).ok()?;
+    let val = parsed.get("limits")?.get("max_process_memory_mb")?;
+    let n = val.as_integer()?;
+    u64::try_from(n).ok()
+}
+
+/// Best-effort read of `limits.max_process_memory_mb` from `--config` / `-c`
+/// or `XERJ_CONFIG` ahead of Tokio runtime construction. Errors are ignored
+/// here so `load_config_with_data_dir_origin` inside `async_main` reports them
+/// through its normal path.
+fn peek_config_max_process_memory_mb() -> Option<u64> {
+    let args: Vec<String> = std::env::args().skip(1).collect();
+    if args
+        .first()
+        .is_some_and(|a| is_top_level_command(a) || xerj_hub::cli::is_bare_question(Some(a)))
+    {
+        return None;
+    }
+    let config_path = peek_config_path_from_args(&args)
+        .or_else(|| std::env::var("XERJ_CONFIG").ok().map(PathBuf::from))?;
+    let raw = std::fs::read_to_string(&config_path).ok()?;
+    peek_max_process_memory_mb_from_toml(&raw)
+}
+
+/// Resolve the effective memory budget (in MiB) used to bound Tokio worker and
+/// blocking thread pools at boot (#1122).
+///
+/// Mirrors `xerj_engine::governor`'s cap precedence:
+/// - `XERJ_MAX_PROCESS_MEMORY_MB` wins over `limits.max_process_memory_mb`.
+/// - An explicit positive MiB cap is min'd with `machine_limit_bytes` (which
+///   already accounts for Linux cgroup limits).
+/// - `0` / `off` / `unlimited` keeps `machine_limit_bytes` (still cgroup-aware).
+/// - AUTO (`None` / `AUTO_PROCESS_MEMORY_MB` / `"auto"`) applies the governor's
+///   machine tier (`< 16 GiB => half of RAM`, then `8 / 16 / 32 GiB`), lowered
+///   to `available_bytes` when available RAM is tighter.
+fn resolve_runtime_memory_budget_mb(
+    machine_limit_bytes: Option<u64>,
+    available_bytes: Option<u64>,
+    config_max_process_memory_mb: Option<u64>,
+    env_max_process_memory_mb: Option<&str>,
+) -> Option<u64> {
+    const MIB: u64 = 1024 * 1024;
+    const GIB: u64 = 1024 * MIB;
+    let machine_mb = machine_limit_bytes.map(|b| (b / MIB).max(1));
+    let avail_mb = available_bytes.map(|b| 
```

**File**: `landing/docs/troubleshooting.html` (modified, +8/-0)
```diff
@@ -260,6 +260,14 @@ <h2>Symptom: node RAM climbs forever</h2>
 xerj_memory_usage_bytes 14200000000  # 14 GB and climbing</pre>
   <p><strong>Fix:</strong> lower <code class="inline">flush_size_mb</code> so memtables don't grow unbounded, and set an explicit <code class="inline">[limits] max_process_memory_mb</code> if the automatic cap does not suit the host. Quantization is not a memory fix today: <code class="inline">scalar8</code> (opted into per field with <code class="inline">index_options</code>) shrinks the kNN scoring working set, not resident memory (<a href="https://github.com/xerj-org/xerj/issues/392">#392</a>), and the node-wide <code class="inline">[vector] default_quantization</code> key is not wired.</p>
 
+  <h2>Symptom: WSL2 VM crashes or node vanishes with no panic line under heavy ingest</h2>
+  <p><strong>Likely cause:</strong> WSL2's Linux utility VM (<code class="inline">vmmem</code>) hit its default memory ceiling (50% of Windows host RAM) or the Windows host ran out of commit space, so Hyper-V or the guest OOM killer terminated the process with <code class="inline">SIGKILL</code> before XERJ's in-process memory breaker could drain (<a href="https://github.com/xerj-org/xerj/issues/1122">#1122</a>).</p>
+  <p><strong>Check:</strong> run <code class="inline">free -h</code> inside WSL2 and compare against XERJ's startup <code class="inline">memory: detected …</code> log line.</p>
+  <p><strong>Fix:</strong> set explicit <code class="inline">memory</code> and <code class="inline">swap</code> limits in <code class="inline">%UserProfile%\.wslconfig</code> on Windows, run <code class="inline">wsl --shutdown</code>, and pin <code class="inline">[limits] max_process_memory_mb</code> (or <code class="inline">XERJ_MAX_PROCESS_MEMORY_MB</code>) comfortably below the WSL2 VM ceiling (for example <code class="inline">4096</code> inside an <code class="inline">8GB</code> VM) so writes receive HTTP 429 and flush/drain before the VM runs out of memory:</p>
+<pre class="code">[wsl2]
+memory=8GB
+swap=4GB</pre>
+
   <h2>Symptom: WAL warnings on restart after a crash</h2>
   <p><strong>Likely cause:</strong> the server was killed mid-write (power loss, OOM kill, a full disk), leaving a torn or corrupt WAL file.</p>
   <p><strong>Check:</strong> the first boot log. XERJ repairs the WAL on its own and never refuses to start over it: a torn tail is truncated (<code class="inline">WAL open: healed torn tail (crash/ENOSPC leftover) by truncation</code>), a file with mid-file corruption is frozen and appends move to a fresh generation (<code class="inline">WAL open: mid-file corruption detected</code>), and unreadable frames are skipped during replay (<code class="inline">skipping corrupt WAL entry during replay</code>).</p>
```

---

### Incident Patch 2: `5ecd263c` (2026-12-13)
**Commit Message**: feat(engine,perf): proactive multi-index memory pressure flush and perf gate workflow (#2427, #2433)

Motivation:
Harden the node memory cap across 400+ small indices (#2427) by proactively flushing dirty memtables and cross-accounting flush/merge buffers before hitting the hard breaker, and wire the release performance gate workflow + real smoke-tier baseline (#2433).

Changes:
- xerj-engine (governor.rs, engine.rs, index.rs, memtable.rs): global memtable pressure flush triggers under soft RSS/memtable pressure, cross-accounted flush+merge concurrency bounds, admission-RSS reservation accounting, and strict read transient hard-limit handling.
- xerj-engine/tests/memcap_many_indices_2427.rs: 420-small-index regression tests (CI 384 MB cap + full-scale --ignored 1024 MB cap).
- deploy/workflows/perf-release-gate.yml: ready-to-activate blocking CI workflow (timeout-minutes 45/60; placed in deploy/workflows/ because current PAT lacks workflow scope).
- benchmarks/perf-gate-2433/RESULTS.md: measured 420-index results and raw honest smoke-tier autoindex_release_gate.sh baseline.

Verification:
- cargo fmt --manifest-path engine/Cargo.toml --all -- --check: PASS
- cargo clippy -p xerj-en

**File**: `benchmarks/perf-gate-2433/RESULTS.md` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+# Autoindex Release Performance Gate — Smoke Tier Baseline (`#2433`, `#2427`)
+
+Reproducible command:
+
+```bash
+XERJ_AUTO_NEURAL=0 bash scripts/perf/autoindex_release_gate.sh \
+  --bin engine/target/release/xerj \
+  --tier smoke \
+  --port 19400
+```
+
+- **Binary:** release `xerj v1.0.0-rc.107` (branch `rc108-w2-memcap-perf-2427`, `XERJ_AUTO_NEURAL=0`, Linux `aarch64`)
+- **Corpus:** `200 MB` deterministic synthetic corpus (`seed=2421`, `8,772` files, `209,720,901` bytes across code, csv, deep_paths, flight_json, html, jsonl, logs, markdown, multi_json, tiny)
+- **Memory cap:** `XERJ_MAX_PROCESS_MEMORY_MB=2048`
+
+## 1. `#2427` Multi-Index Hard Memory Cap Regression Results (`memcap_many_indices_2427`)
+
+| Run | Indices | Docs | Configured Cap | Watermark | Peak RSS | Peak Memtable | Drops | 429 Retries | Breaker Tripped | Elapsed | Result |
+|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---|
+| CI (`memcap_2427_ci`) | 420 | 8,400 | 384 MB | 364 MB | **223 MB** | 8 MB | 4 | 295 | `false` | 4.98 s | **PASS** |
+| Full-scale (`--ignored`, `ulimit -n 65536`) | 420 | 105,000 | 1,024 MB | 972 MB | **900 MB** | 227 MB | 365 | 0 | `false` | 40.05 s | **PASS** |
+
+## 2. `#2433` Live `autoindex_release_gate.sh --tier smoke` Output (Raw, Honest Baseline)
+
+### autoindex release gate: FAIL (xerj v1.0.0-rc.107, tier smoke)
+
+| check | value | budget | result | note |
+|---|---|---|---|---|
+| autoindex completes (no OOM/abort/EAGAIN/timeout) | NO | exit 0/3, node alive | **FAIL** | exit 1 (2,321 CSV records refused: total fields limit [500] exceeded at 521 fields on `tables/*.csv`) |
+| autoindex throughput (MB/s) | 1.74 | >= 1.5 | **FAIL** | 195 of 200 MB indexed in 112.5 s (failed due to exit 1) |
+| node peak RSS (MB), cap 2048 | 2356 | <= 2048 | **FAIL** | `XERJ_MAX_PROCESS_MEMORY_MB=2048`; anon peak 2242 MB, file peak 32 MB; over cap 12/1179 samples (anon 8) |
+| client peak RSS (MB) | 619 | <= 768 | pass | peak threads 80 |
+| state dir / source | 0.031 | <= 1.2 | pass | 6 MB state |
+| index + state on disk (MB) | 621 | <= 250 | **FAIL** | 3.10x source |
+| indices per prefix | 33 | <= 40 | pass | 824,122 docs |
+| uncached search p95 (ms) | 100.2 | <= 1000 | pass | cli 82.8 / raw 107.2 / mcp 58.7 |
+| uncached search max (ms) | 277.0 | <= 2000 | pass | n=60, errors=0 |
+| queries with hits (%) | 100.0 | >= 90 | pass | |
+| search errors | 0 | 0 | pass | |
+| circuit-breaker trips | 7 | <= 0 | **FAIL** | |
+| bulk retries / 429s | 13 | <= 20 | pass | |
+| node restart (s) | 0.75 | <= 60 | pass | |
+
+### Actionable Findings Caught by the Gate
+1. **500-field mapping cap on `tables/*.csv`:** The synthetic CSV family routes multiple wide tables into a shared index reaching 521 fields, causing HTTP 400 refusals and exit `1`.
+2. **Short transient RSS overshoot (12/1179 samples, +308 MB over 2048 MB):** Concurrent bulk + flush on large CSV/JSONL files caused 7 circuit-breaker trips and a brief spike to 2,356 MB.
+3. **On-disk ratio (`3.10x` vs `1.25x` budget):** 614 MB index + 6 MB state for 200 MB synthetic input (824,122 docs across 33 indices).
+
+Workflow template ready for activation (copy to `.github/workflows/perf-release-gate.yml` with `workflow`-scoped credentials): [`deploy/workflows/perf-release-gate.yml`](../../deploy/workflows/perf-release-gate.yml).
```

**File**: `deploy/workflows/perf-release-gate.yml` (added, +140/-0)
```diff
@@ -0,0 +1,140 @@
+name: Perf Release Gate
+
+# Standalone blocking performance gate (#2433) running
+# `scripts/perf/autoindex_release_gate.sh` against budgets in
+# `scripts/perf/budgets.toml`. Staged under `deploy/workflows/` for activation
+# into `.github/workflows/perf-release-gate.yml` (kept separate from
+# `release.yml` so PR, nightly, and release tiers stay modular and conflict-free).
+
+on:
+  pull_request:
+    branches: [main]
+    paths:
+      - 'engine/crates/xerj-engine/**'
+      - 'engine/crates/xerj-storage/**'
+      - 'engine/crates/xerj-fts/**'
+      - 'engine/crates/xerj-autoindex/**'
+      - 'engine/crates/xerj-server/**'
+      - 'engine/crates/xerj-common/**'
+      - 'scripts/perf/**'
+      - '.github/workflows/perf-release-gate.yml'
+  schedule:
+    # 04:23 UTC nightly — off the top of the hour to avoid GitHub cron congestion.
+    - cron: '23 4 * * *'
+  release:
+    types: [created, published]
+  workflow_dispatch:
+    inputs:
+      tier:
+        description: 'Budget tier to run (smoke, 1gb, or 5gb)'
+        required: true
+        default: '1gb'
+        type: choice
+        options:
+          - smoke
+          - 1gb
+          - 5gb
+
+permissions:
+  contents: read
+
+concurrency:
+  group: perf-release-gate-${{ github.ref }}
+  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
+
+env:
+  FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: "true"
+  CARGO_TERM_COLOR: always
+  XERJ_AUTO_NEURAL: "0"
+  XERJ_DISABLE_FEEDBACK: "true"
+
+jobs:
+  perf-gate-pr-nightly:
+    name: Autoindex perf gate (smoke / 1gb)
+    runs-on: ubuntu-latest
+    timeout-minutes: 45
+    if: >-
+      github.event_name == 'pull_request' ||
+      (github.event_name == 'schedule' && github.repository == 'xerj-org/xerj') ||
+      (github.event_name == 'workflow_dispatch' && inputs.tier != '5gb')
+    steps:
+      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
+
+      - name: Install Rust toolchain
+        uses: dtolnay/rust-toolchain@032958afbdc797a9164d3bc0b56325c1308924a5 # 1.97.1
+
+      - name: Cache Cargo artifacts
+        uses: Swatinem/rust-cache@6323deb102c322ba6fcbdcafc7e3dddab59af2b6 # v2.9.2
+        with:
+          workspaces: engine
+
+      - name: Build release xerj binary
+        run: cd engine && cargo build --release --locked -p xerj-server
+
+      - name: Select tier
+        id: tier
+        run: |
+          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
+            echo "name=${{ inputs.tier }}" >> "$GITHUB_OUTPUT"
+          elif [ "${{ github.event_name }}" = "schedule" ]; then
+            echo "name=1gb" >> "$GITHUB_OUTPUT"
+          else
+            echo "name=smoke" >> "$GITHUB_OUTPUT"
+          fi
+
+      - name: Run autoindex release performance gate (${{ steps.tier.outputs.name }})
+        env:
+          MIN_FREE_GB: "4"
+        run: |
+          scripts/perf/autoindex_release_gate.sh \
+            --bin engine/target/release/xerj \
+            --tier "${{ steps.tier.outputs.name }}" \
+            --work "${RUNNER_TEMP}/xerj-perf-gate" \
+            --out "${RUNNER_TEMP}/xerj-perf-gate/out"
+
+      - name: Upload perf gate artifacts
+        if: always()
+        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
+        with:
+          name: perf-gate-${{ steps.tier.outputs.name }}-${{ github.run_id }}
+          path: ${{ runner.temp }}/xerj-perf-gate/out
+          if-no-files-found: ignore
+
+  perf-gate-release-5gb:
+    name: Autoindex perf gate (5gb release)
+    runs-on: ubuntu-latest
+    timeout-minutes: 60
+    if: >-
+      (github.event_name == 'release' && github.repository == 'xerj-org/xerj') ||
+      (github.event_name == 'workflow_dispatch' && inputs.tier == '5gb')
+    steps:
+      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
+
+      - name: Install Rust toolchain
+        uses: dtolnay/rust-toolchain@032958afbdc797a9164d3bc0b56325c1308924a5 # 1.97.1
+
+      - name: Cache Cargo artifacts
+        uses: Swatinem/rust-cache@6323deb102c322ba6fcbdcafc7e3dddab59af2b6 # v2.9.2
+        with:
+          workspaces: engine
+
+      - name: Build release xerj binary
+        run: cd engine && cargo build --release --locked -p xerj-server
+
+      - name: Run autoindex release performance gate (5gb)
+        env:
+          MIN_FREE_GB: "4"
+        run: |
+          scripts/perf/autoindex_release_gate.sh \
+            --bin engine/target/release/xerj \
+            --tier 5gb \
+            --work "${RUNNER_TEMP}/xerj-perf-gate-5gb" \
+            --out "${RUNNER_TEMP}/xerj-perf-gate-5gb/out"
+
+      - name: Upload perf gate artifacts (5gb)
+        if: always()
+        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
+        with:
+          name: perf-gate-5gb-${{ github.run_id }}
+          path: ${{ runner.temp }}/xerj-perf-gate-5gb/out
+          if-no-files-found: ignore
```

**File**: `engine/crates/xerj-engine/src/engine.rs` (modified, +175/-7)
```diff
@@ -42,6 +42,13 @@ use crate::{EngineError, Result};
 /// reads) without the drain worker competing with ingest for every tick.
 const MEMORY_DRAIN_MIN_INTERVAL: std::time::Duration = std::time::Duration::from_secs(2);
 
+/// Minimum spacing between proactive soft-pressure memtable flushes (#2427).
+const PROACTIVE_FLUSH_MIN_INTERVAL: std::time::Duration = std::time::Duration::from_secs(1);
+
+const DRAIN_KIND_NONE: u8 = 0;
+const DRAIN_KIND_PROACTIVE: u8 = 1;
+const DRAIN_KIND_BREAKER: u8 = 2;
+
 /// RSS, in percent of the memory watermark, from which the sampler returns
 /// freed allocator pages to the OS on its own (#2427). See
 /// [`pressure_purge_due`].
@@ -232,6 +239,20 @@ fn sample_drain_due(
 static MEMORY_DRAIN_TX: std::sync::OnceLock<std::sync::mpsc::SyncSender<()>> =
     std::sync::OnceLock::new();
 
+/// Highest-priority drain kind pending for the drain worker (#2427).
+/// `DRAIN_KIND_BREAKER` (2) always upgrades a pending `DRAIN_KIND_PROACTIVE`
+/// (1) so a hard breaker drain is never delayed or dropped behind a proactive
+/// soft-pressure flush.
+static PENDING_DRAIN_KIND: std::sync::atomic::AtomicU8 =
+    std::sync::atomic::AtomicU8::new(DRAIN_KIND_NONE);
+
+fn enqueue_drain_request(kind: u8) {
+    PENDING_DRAIN_KIND.fetch_max(kind, std::sync::atomic::Ordering::AcqRel);
+    if let Some(tx) = MEMORY_DRAIN_TX.get() {
+        let _ = tx.try_send(());
+    }
+}
+
 /// Ask the drain worker to flush, at most once per [`MEMORY_DRAIN_MIN_INTERVAL`].
 ///
 /// The sampler requests a drain on its own clock (`pressure_drain_due`). A
@@ -248,9 +269,7 @@ pub(crate) fn request_memory_pressure_drain() {
     if !drain_request_due() {
         return;
     }
-    if let Some(tx) = MEMORY_DRAIN_TX.get() {
-        let _ = tx.try_send(());
-    }
+    enqueue_drain_request(DRAIN_KIND_BREAKER);
 }
 
 fn drain_request_due() -> bool {
@@ -5482,6 +5501,96 @@ impl Engine {
         loaded.len()
     }
 
+    /// Proactive soft-pressure memtable flush (#2427): sheds dirty memtable
+    /// heap BEFORE RSS hits the hard watermark or total memtables cross the
+    /// hard 429 budget.
+    ///
+    /// Across 400+ small indices, no single index crosses its per-index
+    /// `flush_size_mb` (512 MiB default), so dirty memtables accumulate until
+    /// the hard breaker fires. This flushes the largest dirty memtables first
+    /// (and oldest dirty first within each 64 KiB size bucket), one index at a
+    /// time with small-index coalescing, without releasing warm caches or
+    /// rejecting writes. Stops early once both global memtable bytes and live
+    /// RSS drop below the soft-pressure hysteresis target.
+    pub async fn proactive_memtable_flush(&self) -> usize {
+        let dirty = self.dirty_indices_largest_and_oldest_first();
+        if dirty.is_empty() {
+            return 0;
+        }
+        let governor = crate::governor::global();
+        let mut flushed = 0usize;
+        for (name, idx) in &dirty {
+            if idx.memtable_bytes() == 0 {
+                continue;
+            }
+            if idx.flush_one_shard_at_a_time().await.is_ok() {
+                flushed += 1;
+            } else {
+                tracing::warn!(
+                    index = name.as_str(),
+                    "proactive soft-pressure flush failed"
+                );
+            }
+            if let Some(g) = &governor {
+                let total_mem = self.total_memtable_bytes();
+                g.refresh_memtable(total_mem);
+                // If a hard breaker engaged mid-sweep, keep going through the
+                // rest of the dirty memtables (or let the upgraded breaker
+                // drain finish). Otherwise stop early once we have cleared a
+                // 25% hysteresis margin below both soft thresholds.
+                if !g.memory_breaker_engaged() && !g.memtable_breaker_engaged() {
+                    let soft_mem = g.soft_memtable_flush_bytes();
+                    let mem_clear = soft_mem == 0 || total_mem < (soft_mem * 3) / 4;
+                    let soft_rss = g.soft_pressure_rss_bytes();
+                    let rss_clear = soft_rss == 0 || g.observed_rss_bytes() < soft_rss;
+                    if mem_clear && rss_clear {
+                        break;
+                    }
+                }
+            }
+        }
+        if flushed > 0 {
+            let should_purge = governor.as_ref().is_none_or(|g| {
+                let soft_rss = g.soft_pressure_rss_bytes();
+                soft_rss == 0 || g.observed_rss_bytes() >= soft_rss
+            });
+            if should_purge {
+                purge_allocator_pages();
+            }
+        }
+        flushed
+    }
+
+    /// Dirty open indices ordered for proactive flushing (#2427): largest
+    /// 64 KiB size bucket first, then oldest dirty timestamp (`dirty_since_ms`)
+    /// first, then largest exact byte count.
+    fn dirty_indices_largest_and_oldest_first(&self) -> Vec<(String, Arc<Index
```

**File**: `engine/crates/xerj-engine/src/governor.rs` (modified, +385/-39)
```diff
@@ -152,6 +152,31 @@ pub const MEMORY_RSS_NOISE_BYTES: u64 = 4 * 1024 * 1024;
 /// `XERJ_MEMORY_BREAKER_RELEASE_PCT` overrides it (50..=99).
 pub const DEFAULT_MEMORY_RELEASE_PERCENT: u8 = 85;
 
+/// Soft-pressure RSS threshold, as a percentage of the effective memory cap
+/// (#2427).
+///
+/// Crossing this line does NOT reject writes (no HTTP 429). Instead, it
+/// proactively flushes the largest/oldest dirty memtables across all indices
+/// and bounds concurrent FST/flush/merge builds so RSS sheds heap BEFORE it
+/// reaches the 95% hard watermark or the 100% cap.
+pub const DEFAULT_SOFT_PRESSURE_RSS_PERCENT: u64 = 72;
+
+/// Global memtable proactive-flush threshold, as a percentage of the process
+/// memory cap (#2427).
+///
+/// With 400+ small indices, no individual index reaches its per-index
+/// `storage.flush_size_mb` (512 MiB default), while the hard `auto_memtable_budget`
+/// floor can sit at 50% of small caps (e.g. 1.5 GiB on a 3 GiB cap). Proactively
+/// flushing dirty memtables once global memtable bytes cross 25% of the memory
+/// cap (or 75% of an explicit smaller memtable budget) keeps heap bounded without
+/// tripping the 429 circuit breaker.
+pub const SOFT_MEMTABLE_CAP_PERCENT: u64 = 25;
+
+/// Global memtable proactive-flush threshold, as a percentage of the configured
+/// `memtable_budget_bytes` (#2427), taking the tighter of this and
+/// [`SOFT_MEMTABLE_CAP_PERCENT`] of the memory cap.
+pub const SOFT_MEMTABLE_BUDGET_PERCENT: u64 = 75;
+
 /// Share of the process memory limit held back for searches, in percent
 /// (#2427 read-budget isolation).
 ///
@@ -570,6 +595,14 @@ pub struct ResourceGovernor {
     /// In-flight memtable flush builds and their estimated working set
     /// (#2427). See [`ResourceGovernor::reserve_flush_build`].
     flush_ledger: Arc<FlushLedger>,
+    /// Bounded concurrency semaphore for FST / flush builds while
+    /// [`Self::soft_memory_pressure`] is active (#2427): 1 permit for caps
+    /// <= 1 GiB, 2 permits otherwise, preventing 400+ small indices from
+    /// stacking temporary FST/zstd/column buffers between soft pressure and
+    /// the hard watermark.
+    soft_build_pool: Arc<Semaphore>,
+    /// Configured permit count for [`Self::soft_build_pool`].
+    max_soft_pressure_builds: usize,
 
     // ── item 1: per-query memory guard (`max_query_memory_mb`) ──────────
     /// Maximum bytes a single query may be estimated to allocate. `0` = off.
@@ -812,6 +845,12 @@ impl ResourceGovernor {
     /// Ingest admission. Returns a 429 `circuit_breaking_exception` when the
     /// process is at/over the memtable budget or the RSS watermark. This is
     /// the parent breaker that turns the OOM into a survivable 429.
+    ///
+    /// Below soft pressure (`sampled < soft_pressure_rss_bytes`) this does
+    /// only relaxed atomic loads. Once sampled RSS reaches soft pressure (or
+    /// before the first sampler tick), it verifies live process RSS so a fast
+    /// write burst across hundreds of small indices cannot cross the hard
+    /// memory cap between 100 ms sampler ticks (#2427).
     pub fn check_ingest_admission(&self) -> Result<(), XerjError> {
         if self.memtable_tripped.load(Ordering::Relaxed) {
             self.note_rejection(BreakerRejection::Memtable);
@@ -829,35 +868,56 @@ impl ResourceGovernor {
             self.note_rejection(BreakerRejection::Memory);
             let rss = self.rss_bytes.load(Ordering::Relaxed);
             let watermark = self.memory_watermark_bytes.load(Ordering::Relaxed);
-            let starved = self.commit_starved.load(Ordering::Relaxed);
-            // Inside the release band (#1250) RSS is already under the
-            // watermark while the drain finishes; say so rather than print a
-            // false `>=`. A commit-starvation trip with RSS still under the
-            // watermark is neither of those: the process has not crossed the
-            // RSS line, Windows has run out of commit.
-            let relation = if starved && rss < watermark {
-                "under"
-            } else if rss >= watermark {
-                ">="
-            } else {
-                "draining below"
-            };
-            let commit = (self.commit_capped || starved).then(|| CommitBreakerDetail {
-                limit: self.commit_limit_bytes,
-                available: self.available_commit_bytes.load(Ordering::Relaxed),
-                reserve: self.commit_reserve_bytes,
-            });
-            return Err(XerjError::circuit_breaking(memory_breaker_reason(
-                rss,
-                relation,
-                watermark,
-                self.memory_limit_bytes,
-                commit,
-            )));
+            return Err(self.memory_breaker_error(rss, watermark));
+        }
+        // #2427: close the 100 ms sampler blind spot near the cap. When sampled
+        // RSS is already in the soft-pressure zone (or no sample has landed
+        // yet), chec
```

**File**: `engine/crates/xerj-engine/src/index.rs` (modified, +58/-24)
```diff
@@ -17598,11 +17598,11 @@ impl Index {
                 .fold((0usize, 0usize), |(d, b), (_, sd, sb)| {
                     (d.saturating_add(sd), b.saturating_add(sb))
                 });
-            let breaker_engaged =
-                crate::governor::global().is_some_and(|g| g.memory_breaker_engaged());
+            let under_pressure =
+                crate::governor::global().is_some_and(|g| g.soft_memory_pressure());
             if total_refresh_docs <= SMALL_REFRESH_MAX_DOCS
                 && total_refresh_bytes <= SMALL_REFRESH_MAX_BYTES
-                && !breaker_engaged
+                && !under_pressure
             {
                 let outer_permit = wait_for_flush_permit(
                     &index_name,
@@ -37102,8 +37102,11 @@ impl Index {
         // The await below uses the same detach on timeout (#1635): the
         // coordinator is not aborted (#1015).
         let coordinator = tokio::spawn(async move {
-            let shard_batches =
-                plan_flush_shard_batches(&memtable, fanout == FlushFanout::Parallel);
+            // #2427/#2929: coalesce tiny memtables (<=256 docs, <=2 MiB) into
+            // one segment even on `FlushFanout::Serial`, so a pressure drain
+            // across 400+ small indices produces one segment per index instead
+            // of up to 16 tiny segments per index (still peak concurrency = 1).
+            let shard_batches = plan_flush_shard_batches(&memtable, true);
             let mut shard_futures = Vec::with_capacity(shard_batches.len());
             let mut result: Result<()> = Ok(());
             for shard_batch in shard_batches {
@@ -37281,6 +37284,12 @@ impl Index {
         self.memtable.size_bytes()
     }
 
+    /// Monotonic millisecond timestamp when this index's memtable became dirty,
+    /// or `0` when clean (#2427).
+    pub fn memtable_dirty_since_ms(&self) -> u64 {
+        self.memtable.dirty_since_ms()
+    }
+
     /// Estimated heap held by this index's in-memory HNSW graph and the
     /// doc-id <-> node-id maps beside it (#2427). Lock-free: reads values
     /// cached on the last insert, delete or reload.
@@ -47844,28 +47853,51 @@ async fn do_flush_shards_with_opts(
         }
     };
     // #2427 — while the parent RSS breaker is engaged, finalizes run one at
-    // a time (see `flush_pressure_gate`). Same deadline and same
-    // before-the-freeze failure as the finalize gate above.
-    let pressure_permit = if !bypass_finalize_gate
-        && crate::governor::global().is_some_and(|g| g.memory_breaker_engaged())
-    {
-        match wait_for_flush_permit(
-            &index_name,
-            "the memory-pressure flush gate",
-            admit_timeout,
-            crate::flush_pressure_gate().acquire(),
-        )
-        .await
-        {
-            Ok(permit) => permit,
-            Err(error) => {
-                drop(fin_permit);
-                on_drained();
-                return Err(error);
+    // a time (`flush_pressure_gate`). While soft memory pressure is active
+    // (before the hard watermark), bound concurrent FST/flush builds via the
+    // governor's `soft_build_pool` so 400+ small indices cannot stack temporary
+    // FST/zstd/column working buffers. Same deadline and before-the-freeze
+    // failure as the finalize gate above.
+    let (pressure_permit, soft_build_permit) = if !bypass_finalize_gate {
+        match crate::governor::global() {
+            Some(g) if g.memory_breaker_engaged() => {
+                match wait_for_flush_permit(
+                    &index_name,
+                    "the memory-pressure flush gate",
+                    admit_timeout,
+                    crate::flush_pressure_gate().acquire(),
+                )
+                .await
+                {
+                    Ok(permit) => (permit, None),
+                    Err(error) => {
+                        drop(fin_permit);
+                        on_drained();
+                        return Err(error);
+                    }
+                }
             }
+            Some(g) if g.soft_memory_pressure() => {
+                match wait_for_flush_permit(
+                    &index_name,
+                    "the soft-pressure build gate",
+                    admit_timeout,
+                    g.soft_build_pool().acquire_owned(),
+                )
+                .await
+                {
+                    Ok(permit) => (None, permit),
+                    Err(error) => {
+                        drop(fin_permit);
+                        on_drained();
+                        return Err(error);
+                    }
+                }
+            }
+            _ => (None, None),
         }
     } else {
-        None
+        (None, None)
     };
     // #2427 — reserve this build's working set before the freeze. The build
     // (JSON re-parse, postings, doc-value columns, stored encode) allocates a
@@ -47904,6 +47936,7 @@ async fn do_flush_shards_
```

**File**: `engine/crates/xerj-engine/src/memtable.rs` (modified, +96/-26)
```diff
@@ -6,7 +6,7 @@
 //! store for O(N) term/range/agg queries without JSON parsing per document.
 
 use std::collections::HashMap;
-use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
+use std::sync::atomic::{AtomicBool, AtomicU64, AtomicUsize, Ordering};
 use std::sync::Arc;
 use std::sync::OnceLock;
 
@@ -1298,12 +1298,76 @@ const DEFAULT_ENGINE_MEMTABLE_SHARDS: usize = 16;
 /// so the downstream segment writer observes docs in canonical order
 /// even though different shards saw pushes at different wall-clock
 /// instants.
+/// Shared per-index memtable byte aggregate + first-dirty timestamp (#2427).
+///
+/// Maintained incrementally by every shard so the governor sampler and the
+/// proactive soft-pressure flusher read total bytes and dirty age with zero
+/// shard locks.
+#[derive(Debug, Default)]
+struct MemtableByteCounter {
+    bytes: AtomicUsize,
+    dirty_since_ms: AtomicU64,
+}
+
+impl MemtableByteCounter {
+    fn new() -> Self {
+        Self::default()
+    }
+
+    fn monotonic_ms() -> u64 {
+        static ORIGIN: OnceLock<std::time::Instant> = OnceLock::new();
+        let ms = ORIGIN
+            .get_or_init(std::time::Instant::now)
+            .elapsed()
+            .as_millis();
+        // Keep 0 reserved for "clean / empty".
+        u64::try_from(ms).unwrap_or(u64::MAX).max(1)
+    }
+
+    #[inline]
+    fn add(&self, delta: usize) {
+        if delta == 0 {
+            return;
+        }
+        let prev = self.bytes.fetch_add(delta, Ordering::Relaxed);
+        if prev == 0 {
+            let _ = self.dirty_since_ms.compare_exchange(
+                0,
+                Self::monotonic_ms(),
+                Ordering::Relaxed,
+                Ordering::Relaxed,
+            );
+        }
+    }
+
+    #[inline]
+    fn sub(&self, delta: usize) {
+        if delta == 0 {
+            return;
+        }
+        let prev = self.bytes.fetch_sub(delta, Ordering::Relaxed);
+        if prev <= delta {
+            self.dirty_since_ms.store(0, Ordering::Relaxed);
+        }
+    }
+
+    #[inline]
+    fn bytes(&self) -> usize {
+        self.bytes.load(Ordering::Relaxed)
+    }
+
+    #[inline]
+    fn dirty_since_ms(&self) -> u64 {
+        self.dirty_since_ms.load(Ordering::Relaxed)
+    }
+}
+
 pub struct ShardedFtsMemtable {
     shards: Vec<parking_lot::RwLock<ShardGenerations>>,
     shard_mask: usize,
     /// Shared aggregate of all shards' `total_bytes` for this index — every
     /// shard mirrors its deltas here so the sampler reads one atomic.
-    aggregate_bytes: Arc<AtomicUsize>,
+    aggregate_bytes: Arc<MemtableByteCounter>,
     /// The index's keyword normalizers (#3513), shared with every generation
     /// of every shard so the doc-values columns hold normalized values.
     keyword_normalizers: KeywordNormalizerHandle,
@@ -1353,7 +1417,7 @@ pub(crate) struct ShardGenerations {
     /// (every generation of a shard shares the same registry and byte
     /// aggregate — see [`FtsMemtable::with_registry_and_aggregate`]).
     registry: Arc<AnalyzerRegistry>,
-    aggregate: Arc<AtomicUsize>,
+    aggregate: Arc<MemtableByteCounter>,
     keyword_normalizers: KeywordNormalizerHandle,
 }
 
@@ -1415,7 +1479,7 @@ impl ShardedFtsMemtable {
 
     pub fn with_registry_and_shards(registry: Arc<AnalyzerRegistry>, num_shards: usize) -> Self {
         let n = num_shards.max(1).next_power_of_two();
-        let aggregate_bytes = Arc::new(AtomicUsize::new(0));
+        let aggregate_bytes = Arc::new(MemtableByteCounter::new());
         let keyword_normalizers: KeywordNormalizerHandle = Arc::default();
         let shards = (0..n)
             .map(|_| {
@@ -1585,7 +1649,15 @@ impl ShardedFtsMemtable {
     /// relaxed load of the shared aggregate the shards maintain
     /// incrementally at every `total_bytes` update — no shard locks taken.
     pub fn size_bytes(&self) -> usize {
-        self.aggregate_bytes.load(Ordering::Relaxed)
+        self.aggregate_bytes.bytes()
+    }
+
+    /// Monotonic millisecond timestamp when this memtable transitioned from
+    /// empty to dirty, or `0` when empty (#2427). Used by proactive
+    /// soft-pressure flushing to prefer the oldest dirty memtables when sizes
+    /// are comparable.
+    pub fn dirty_since_ms(&self) -> u64 {
+        self.aggregate_bytes.dirty_since_ms()
     }
 
     /// Drop a doc from whichever shard owns it.  A doc can sit in a frozen
@@ -3488,9 +3560,7 @@ impl FrozenClaim {
             });
         }
         if removed_bytes > 0 {
-            self.memtable
-                .aggregate_bytes
-                .fetch_sub(removed_bytes, Ordering::Relaxed);
+            self.memtable.aggregate_bytes.sub(removed_bytes);
         }
         // Mirror the pre-#1015 drain accounting: the freeing bytes stay
         // attributed to the flush pipeline until the flush task finishes.
@@ -3587,8 +3657,7 @@ impl FtsMemtable {
             .collect();
         self.index = FxHashMap::default();
         se
```

**File**: `engine/crates/xerj-engine/tests/memcap_many_indices_2427.rs` (added, +400/-0)
```diff
@@ -0,0 +1,400 @@
+//! Issue #2427 regression test: hard memory ceiling across 400+ small indices.
+//!
+//! Replays a high-index-count `_bulk` workload (420 distinct small indices with
+//! mixed text, keyword, numeric, array, and nested-object fields) under an
+//! explicit process memory cap. Verifies:
+//!   1. Peak process RSS stays within the configured cap (or the parent memory
+//!      circuit breaker engages strictly before the cap and never releases
+//!      while `rss >= watermark`).
+//!   2. Proactive soft-pressure flushes and breaker drains drain dirty
+//!      memtables across all 420 indices without losing documents.
+//!   3. All sampled indices remain queryable with exact document counts.
+
+use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
+use std::sync::Arc;
+use std::time::{Duration, Instant};
+
+use serde_json::json;
+use tempfile::TempDir;
+use xerj_common::config::Config;
+use xerj_engine::bulk::process_bulk;
+use xerj_engine::governor;
+use xerj_engine::Engine;
+use xerj_query::parse_request;
+
+const MIB: u64 = 1024 * 1024;
+const INDEX_COUNT: usize = 420;
+
+fn build_mixed_bulk_ndjson(
+    index_start: usize,
+    index_end: usize,
+    wave: usize,
+    docs_per_index_in_wave: usize,
+    body_repeats: usize,
+) -> (String, usize) {
+    let mut body = String::with_capacity((index_end - index_start) * docs_per_index_in_wave * 700);
+    let mut actions = 0usize;
+    let filler = "telemetry memtable governor pressure flush segment fst merge ";
+    let prose = filler.repeat(body_repeats);
+    for idx_i in index_start..index_end {
+        let index_name = format!("memcap-small-{idx_i:03}");
+        for d in 0..docs_per_index_in_wave {
+            let doc_num = wave * docs_per_index_in_wave + d;
+            let doc_id = format!("w{wave}-d{doc_num}");
+            body.push_str(&format!(
+                "{{\"index\":{{\"_index\":\"{index_name}\",\"_id\":\"{doc_id}\"}}}}\n"
+            ));
+            let doc = json!({
+                "title": format!("Record {doc_num} for tenant {idx_i}"),
+                "body": format!("{prose} shard_{idx_i} wave_{wave} doc_{doc_num}"),
+                "env": if idx_i % 2 == 0 { "prod" } else { "staging" },
+                "category": format!("cat_{}", idx_i % 32),
+                "seq": doc_num as u64,
+                "latency_ms": (idx_i as f64 * 1.25) + (doc_num as f64 * 0.5),
+                "tags": [
+                    format!("tenant_{idx_i}"),
+                    format!("bucket_{}", doc_num % 16),
+                    "mixed_bulk"
+                ],
+                "metrics": [doc_num as u64, (idx_i * 10 + d) as u64, 42],
+                "meta": {
+                    "host": format!("node-{:02}", idx_i % 12),
+                    "region": if idx_i % 3 == 0 { "us-east" } else { "eu-west" },
+                    "retries": doc_num % 5,
+                    "active": (doc_num % 2) == 0
+                }
+            });
+            body.push_str(&doc.to_string());
+            body.push('\n');
+            actions += 1;
+        }
+    }
+    (body, actions)
+}
+
+async fn count_index_docs(engine: &Engine, name: &str) -> u64 {
+    let idx = engine.get_index(name).expect("index must exist");
+    let req = parse_request(&json!({ "query": { "match_all": {} }, "size": 0, "from": 0 }))
+        .expect("parse_request");
+    idx.search(&req).await.expect("search").total.value
+}
+
+struct ReplayStats {
+    cap_bytes: u64,
+    watermark_bytes: u64,
+    peak_rss_bytes: u64,
+    peak_memtable_bytes: u64,
+    pre_final_drain_memtable_bytes: u64,
+    memtable_drop_events: usize,
+    accepted_docs: usize,
+    retries_429: usize,
+    breaker_engaged_ever: bool,
+    breaker_released_above_watermark: bool,
+    elapsed: Duration,
+}
+
+async fn run_many_indices_workload(
+    cap_mb: u64,
+    max_total_memtable_mb: u64,
+    waves: usize,
+    docs_per_index_per_wave: usize,
+    body_repeats: usize,
+) -> (Arc<Engine>, TempDir, ReplayStats) {
+    let dir = TempDir::new().expect("tempdir");
+    let mut config = Config::default();
+    config.server.data_dir = dir.path().to_str().unwrap().to_string();
+    config.limits.max_process_memory_mb = cap_mb;
+    config.limits.max_total_memtable_mb = max_total_memtable_mb;
+    config.limits.memory_watermark_percent = 95;
+    // Keep per-index flush thresholds high (default 512 MiB) so NO individual
+    // small index hits its own flush threshold — global pressure MUST drive
+    // flushing across the 420 small indices.
+    config.storage.flush_size_mb = 512;
+    // Use 4 ingest shards per index (like typical small-index configs) to keep
+    // 420 indices brisk while still exercising multi-shard coalescing & builds.
+    config.engine.ingest_shards = 4;
+
+    let engine = Arc::new(Engine::new(config).expect("Engine::new"));
+    engine.spawn_resource_sampler();
+
+    let gov = governor::global().expect("governor installed by Engine::new");
+    let cap_
```

---

### Incident Patch 3: `5709df4c` (2026-12-13)
**Commit Message**: feat(bench,release,security): add xerj bench agent, release scorecard generator, and Cosign provenance verification (#1787, #1802, #1794)

Motivation:
Provide a zero-API-key, repo-grounded A/B benchmark command ('xerj bench agent') comparing XERJ vs grep/rg with losses preserved (#1787), an honest release scorecard generator tracing every metric to measured benchmark files (#1802), and Sigstore/Cosign + SLSA provenance verification for release artifacts (#1794).

Changes:
- xerj-autoindex/src/bench_agent.rs + xerj-server/src/main.rs: 'xerj bench agent <repo>' with auto-task generation or --tasks file, Arm A (XERJ) vs Arm B (rg/grep) side-by-side payload/token/call/latency/accuracy reporting, and honest loss preservation.
- benchmarks/agentquery-bench/harness/: curated 18-task suite (tasks.json), verify.py, README.md, and measured xerj-rc108-run/{results.json,SUMMARY.md}.
- scripts/release/gen_scorecard.py + test_gen_scorecard.py: aggregates verified benchmark files into benchmarks/RELEASE_SCORECARD.{md,json}, marking any unmeasured cell explicitly as unmeasured.
- scripts/verify-release.sh (--verify-cosign), deploy/workflows/release-cosign-scorecard.yml (timeout-minutes on every jo

**File**: `README.md` (modified, +51/-0)
```diff
@@ -338,6 +338,43 @@ warning and new indexes use the offline lexical embedder instead; stage the thre
 locally for neural, or start with `--embed-mode lexical` to skip the download attempt. An index
 built before rc.106 keeps the lexical embedder it was built with.
 
+### Verifying signed release binaries
+
+Once a maintainer with GitHub `workflow` scope activates the staged release
+workflow template ([`deploy/workflows/release-cosign-scorecard.yml`](./deploy/workflows/release-cosign-scorecard.yml),
+see [`deploy/workflows/README.md`](./deploy/workflows/README.md)) in
+`.github/workflows/release.yml`, every tagged release publishes `SHA256SUMS`,
+keyless Sigstore Cosign signature bundles (`*.sigstore.json`), and SLSA build
+provenance attestations generated directly on GitHub Actions.
+
+1. **Checksums:**
+
+```sh
+sha256sum -c SHA256SUMS --ignore-missing
+```
+
+2. **Sigstore Cosign keyless OIDC signature:**
+
+```sh
+cosign verify-blob \
+  --bundle xerj-1.0.0-rc.108-x86_64-unknown-linux-gnu.tar.gz.sigstore.json \
+  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
+  --certificate-identity-regexp '^https://github\.com/xerj-org/xerj/\.github/workflows/release\.yml@refs/tags/' \
+  xerj-1.0.0-rc.108-x86_64-unknown-linux-gnu.tar.gz
+```
+
+3. **SLSA build provenance (via GitHub CLI):**
+
+```sh
+gh attestation verify xerj-1.0.0-rc.108-x86_64-unknown-linux-gnu.tar.gz --repo xerj-org/xerj
+```
+
+Or verify every published target archive, checksum, Cosign bundle, and host smoke test in one command:
+
+```sh
+scripts/verify-release.sh --verify-cosign v1.0.0-rc.108
+```
+
 ## Index a folder
 
 Start the server, then point `autoindex` at anything:
@@ -801,6 +838,20 @@ reimplementation of Elasticsearch internals, and it is not a fork.
 
 ## Benchmarks
 
+The release-pinned accuracy, speed, and cost card lives in
+[`benchmarks/RELEASE_SCORECARD.md`](./benchmarks/RELEASE_SCORECARD.md) (generated by
+[`scripts/release/gen_scorecard.py`](./scripts/release/gen_scorecard.py), with every measured cell
+tracing directly to a repository artifact and any missing cell marked `unmeasured`). To run the
+built-in XERJ vs `grep`/`rg` A/B benchmark (`AgentQuery-Bench`) on any local repository with no
+external API keys:
+
+```sh
+xerj bench agent /path/to/repo --out benchmarks/agentquery-bench/local-run
+```
+
+See [`benchmarks/agentquery-bench/harness/`](./benchmarks/agentquery-bench/harness/README.md) for
+the curated task suite, offline verifier, and raw measured results (losses preserved).
+
 XERJ is benchmarked head to head against Elasticsearch 8.13.4 across ingest, full-text
 search, aggregations, vector search, and reads issued under a concurrent write flood. The
 latest closed-loop run scores 55 wins, 26 ties, 4 losses, including 1.72x ingest throughput
```

**File**: `benchmarks/RELEASE_SCORECARD.json` (added, +865/-0)
```diff
@@ -0,0 +1,865 @@
+{
+  "schema_version": "release-scorecard-v1",
+  "version": "v1.0.0-rc.107",
+  "git_commit": "985aa58db",
+  "generated_at_utc": "2026-12-13T18:48:32Z",
+  "honesty_policy": "Every measured value traces to a repository-visible artifact; any missing artifact or field is explicitly reported as unmeasured; losses are preserved verbatim.",
+  "agentquery_bench_local": {
+    "status": "measured",
+    "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+    "tasks_total": {
+      "status": "measured",
+      "value": 18,
+      "unit": "tasks",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "grep_tool": {
+      "status": "measured",
+      "value": "grep",
+      "unit": "",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "xerj_accuracy_pct": {
+      "status": "measured",
+      "value": 94.44,
+      "unit": "%",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "grep_accuracy_pct": {
+      "status": "measured",
+      "value": 100.0,
+      "unit": "%",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "xerj_tasks_accurate": {
+      "status": "measured",
+      "value": 17,
+      "unit": "tasks",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "grep_tasks_accurate": {
+      "status": "measured",
+      "value": 18,
+      "unit": "tasks",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "xerj_total_tokens": {
+      "status": "measured",
+      "value": 2403,
+      "unit": "est_tokens",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "grep_total_tokens": {
+      "status": "measured",
+      "value": 21132,
+      "unit": "est_tokens",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "token_savings_pct": {
+      "status": "measured",
+      "value": 88.63,
+      "unit": "%",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "xerj_wall_ms_p50": {
+      "status": "measured",
+      "value": 147.05,
+      "unit": "ms",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "xerj_wall_ms_p95": {
+      "status": "measured",
+      "value": 396.72,
+      "unit": "ms",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "grep_wall_ms_p50": {
+      "status": "measured",
+      "value": 9.81,
+      "unit": "ms",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "grep_wall_ms_p95": {
+      "status": "measured",
+      "value": 22.25,
+      "unit": "ms",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "xerj_total_calls": {
+      "status": "measured",
+      "value": 18,
+      "unit": "calls",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "grep_total_calls": {
+      "status": "measured",
+      "value": 22,
+      "unit": "calls",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "token_head_to_head": {
+      "status": "measured",
+      "value": {
+        "xerj_wins": 13,
+        "grep_wins": 4,
+        "ties": 1
+      },
+      "unit": "",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "accuracy_head_to_head": {
+      "status": "measured",
+      "value": {
+        "xerj_wins": 0,
+        "grep_wins": 1,
+        "ties": 17
+      },
+      "unit": "",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "latency_head_to_head": {
+      "status": "measured",
+      "value": {
+        "xerj_wins": 0,
+        "grep_wins": 18,
+        "ties": 0
+      },
+      "unit": "",
+      "source": "benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json",
+      "note": ""
+    },
+    "xerj_losses": [
+      {
+        "id": "def-resolved-prefix",
+        "kind": "definition",
+        "accuracy_winner": "tie",
+        "token_winner": "grep",
+        "latency_winner": "grep",
+        "xerj_accurate": true,
+        "grep_accurate": true,
+        "xerj_tokens": 79,
+        "grep_tokens": 73
+      },
+      {
+        "id": "search-qrels-empty-error",
+        "kind": "search",
+        "accuracy_winner": "tie",
+        "token_winner": "grep",
+
```

**File**: `benchmarks/RELEASE_SCORECARD.md` (added, +97/-0)
```diff
@@ -0,0 +1,97 @@
+# XERJ Release Scorecard — v1.0.0-rc.107
+
+- **Release:** `v1.0.0-rc.107` (commit `985aa58db`)
+- **Generated (UTC):** `2026-12-13T18:48:32Z`
+- **Generator:** `scripts/release/gen_scorecard.py` (`release-scorecard-v1`)
+- **Honesty contract:** Every measured value traces to a repository-visible artifact; any missing artifact or field is explicitly reported as unmeasured; losses are preserved verbatim.
+
+## 1. Agent Retrieval: XERJ vs `grep`/`rg` (AgentQuery-Bench `#1787`)
+
+Source: [`benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json`](../benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json)
+
+| Metric | XERJ (Arm A) | grep/rg (Arm B) | Notes / Source |
+|---|---:|---:|---|
+| Hit accuracy | 17/18 (94.44%) | 18/18 (100.0%) | XERJ 0W / 17T / 1L |
+| Total estimated tokens (`bytes / 4`) | 2403 | 21132 | +88.63% saved (13W / 1T / 4L) |
+| Command calls / turns | 18 | 22 | baseline tool: `grep` |
+| Wall latency p50 / p95 (ms) | 147.05 / 396.72 | 9.81 / 22.25 | XERJ 0W / 0T / 18L |
+
+Preserved XERJ task-level losses on accuracy or tokens (4 task(s)):
+- `def-resolved-prefix` (`definition`): acc_winner=`tie`, tok_winner=`grep` (XERJ 79 tok vs grep 73 tok)
+- `search-qrels-empty-error` (`search`): acc_winner=`tie`, tok_winner=`grep` (XERJ 233 tok vs grep 19 tok)
+- `search-already-indexed-msg` (`search`): acc_winner=`tie`, tok_winner=`grep` (XERJ 326 tok vs grep 42 tok)
+- `neg-absent-config-key` (`negative`): acc_winner=`grep`, tok_winner=`grep` (XERJ 75 tok vs grep 0 tok)
+
+## 2. End-to-End Coding Agent Study: XERJ vs Ripgrep (Citrus Code)
+
+Source: [`benchmarks/agentquery-bench/citrus-code-2026-11-24/runs.jsonl`](../benchmarks/agentquery-bench/citrus-code-2026-11-24/runs.jsonl)
+
+| Arm | Content accuracy | Median total tokens | Total turns | Median wall (s) |
+|---|---:|---:|---:|---:|
+| `baseline` | 54/54 (100.0%) | 10334 | 186 | 7.41 |
+| `free_choice` | 54/54 (100.0%) | 9642 | 184 | 8.69 |
+| `guided` | 53/54 (98.15%) | 6398 | 158 | 7.04 |
+
+- Matched-pair token change vs ripgrep baseline: **guided -27.82%**, **free choice -15.93%**.
+
+## 3. Full-Store LLM Baseline vs Retrieval
+
+Source: [`benchmarks/query-1-2026-11/results/2026-11-06/latency.json`](../benchmarks/query-1-2026-11/results/2026-11-06/latency.json)
+
+| Arm | Input tokens (p50) | Latency p50 (ms) | Notes |
+|---|---:|---:|---|
+| Full-store LLM baseline (Opus 5.5, 1 q/call) | 172870.0 | 3310.7 (API 2273.5) | whole store pasted per question |
+| BM25 top-10 + Opus 5.5 RAG | 4424.0 | 2736.7 (API 1648.0) | 39.08× fewer input tokens vs full-store |
+| XERJ BM25 `_search` retrieval only (5,000 records) | — | 0.81 (p95 0.993) | returns records, no LLM generation |
+
+## 4. Retrieval Quality & Rerank Cost (BEIR)
+
+| Dataset | Queries | BM25 nDCG@10 | Rerank nDCG@10 | W / T / L | Rerank cost (USD) | Wall p50 / p95 (s) | Raw ECE | Source |
+|---|---:|---:|---:|---:|---:|---:|---:|---|
+| `scifact` | 300 | 0.6572 | 0.741 | 82/188/30 | $0.4027 | 1.49 / 1.6 | 0.1023 | [`benchmarks/beir-hybrid/results/2026-09-20-rerank-full/scifact-full-run.json`](../benchmarks/beir-hybrid/results/2026-09-20-rerank-full/scifact-full-run.json) |
+| `nfcorpus` | 323 | 0.3016 | 0.3312 | 118/131/74 | $0.32 | 1.48 / 1.58 | 0.1332 | [`benchmarks/beir-hybrid/results/2026-09-20-rerank-full/nfcorpus-full-run.json`](../benchmarks/beir-hybrid/results/2026-09-20-rerank-full/nfcorpus-full-run.json) |
+| `fiqa` | 648 | 0.2382 | 0.3638 | 249/342/57 | $0.6375 | 1.23 / 1.39 | 0.3109 | [`benchmarks/beir-hybrid/results/2026-09-20-rerank-full-fiqa/fiqa-full-run.json`](../benchmarks/beir-hybrid/results/2026-09-20-rerank-full-fiqa/fiqa-full-run.json) |
+
+## 5. Decision Calibration Gate (FiQA Pair-Level)
+
+Source: [`benchmarks/decisions-calibration/results/2026-09-30-pairlevel-fiqa/gate.json`](../benchmarks/decisions-calibration/results/2026-09-30-pairlevel-fiqa/gate.json)
+
+| Metric | Value |
+|---|---:|
+| Total pairs | 19440 |
+| Raw held-out ECE (query split) | 0.2872 |
+| Isotonic held-out ECE (query split) | 0.0088 |
+| Gate threshold | <= 0.1 |
+| Meets gate | True |
+
+## 6. Multi-Harness Compatibility & Wire Token Efficiency
+
+Source: [`scripts/bench/harness-eval/results/release-16harness-10uc-matrix.json`](../scripts/bench/harness-eval/results/release-16harness-10uc-matrix.json)
+
+| Metric | Value |
+|---|---:|
+| Harnesses tested | 16 |
+| All passed | True |
+| Raw JSON tokens (`o200k_base`) | 5785 |
+| CLI prose tokens (`o200k_base`) | 1041 |
+| LEANE default tokens (`o200k_base`) | 686 |
+| LEANE savings vs raw JSON | 88.1% |
+| LEANE savings vs CLI prose | 34.1% |
+
+## 7. Engine Speed & Footprint vs Elasticsearch 8.13.4
+
+Source: [`demo/playbooks/SCORECARD.md`](../demo/playbooks/SCORECARD.md)
+
+| Metric | XERJ | Elasticsearch 8.13.4 |
+|---|---:|---:|
+| Scorecard summary (W / T / L / N/A) | 55W / 26T / 4L / 3 N/A | — |
+| Ingest 100k × c1 (docs/s) | 191,286 | 111,073 |
+| kNN k=10 (p50 ms) | 1.76 | 2.08 |
+| kNN recal
```

**File**: `benchmarks/agentquery-bench/harness/README.md` (added, +81/-0)
```diff
@@ -0,0 +1,81 @@
+# AgentQuery-Bench Open Harness (`xerj bench agent`, #1787)
+
+This directory contains the self-contained open harness and curated task suite
+for **`xerj bench agent`** — a zero-API-key, reproducible A/B benchmark that
+runs the exact same repo-grounded retrieval tasks twice against any local
+repository:
+
+- **Arm A (XERJ):** queries a local or configured XERJ node through the same
+  `xerj def` / `xerj search` query pipeline and compact LEANE rendering used by
+  coding agents (auto-indexing the target repo into a temporary prefix if not
+  already indexed).
+- **Arm B (`rg` / `grep`):** runs `rg` (or `grep -rn` fallback when `rg` is not
+  installed) against the same repository for the exact same tasks.
+
+Both arms are scored identically on:
+1. **Payload bytes & estimated tokens (`bytes / 4`)**
+2. **Command calls / turns**
+3. **Wall-clock latency (p50 and p95, in ms)**
+4. **Hit accuracy** (expected `file:line` within ±3 lines for definitions;
+   expected file found for references/searches; zero false positives for
+   negative controls)
+
+All per-task wins, ties, and losses are recorded verbatim in `results.json` and
+`SUMMARY.md`. Losses are never filtered or suppressed.
+
+## Quick start on any local repository
+
+Start a local XERJ node (offline lexical mode requires no model download):
+
+```sh
+xerj --insecure --embed-mode lexical --data-dir /tmp/xerj-bench-data &
+```
+
+Run `xerj bench agent` on any repository (auto-generates a deterministic
+repo-grounded task set when `--tasks` is omitted):
+
+```sh
+xerj bench agent /path/to/any-repo \
+  --url http://127.0.0.1:9200 \
+  --out benchmarks/agentquery-bench/local-run
+```
+
+## Reproducing the curated `xerj-rc108-run`
+
+The curated 18-task suite in [`tasks.json`](./tasks.json) targets
+`engine/crates/xerj-autoindex/src` (6 definitions, 4 cross-file references,
+6 code/error searches, and 2 negative controls):
+
+```sh
+xerj bench agent engine/crates/xerj-autoindex/src \
+  --tasks benchmarks/agentquery-bench/harness/tasks.json \
+  --url http://127.0.0.1:9200 \
+  --out benchmarks/agentquery-bench/harness/xerj-rc108-run
+```
+
+Verify the saved output offline (stdlib-only Python 3):
+
+```sh
+python3 benchmarks/agentquery-bench/harness/verify.py \
+  --results benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json \
+  --tasks benchmarks/agentquery-bench/harness/tasks.json
+```
+
+## Task file schema
+
+`--tasks` accepts JSON (`{"tasks": [...]}` or `[...]`), JSONL (one task object
+per line), or TOML (`[[tasks]]`):
+
+```json
+{
+  "id": "def-bulk-admission",
+  "kind": "definition",
+  "query": "BulkAdmission",
+  "grep_pattern": "BulkAdmission",
+  "expected_files": ["esclient.rs"],
+  "expected_locations": ["esclient.rs:471"],
+  "description": "Locate struct BulkAdmission."
+}
+```
+
+Valid `kind` values: `definition`, `reference`, `search`, `negative`.
```

**File**: `benchmarks/agentquery-bench/harness/tasks.json` (added, +171/-0)
```diff
@@ -0,0 +1,171 @@
+{
+  "schema_version": "agentquery-bench-tasks-v1",
+  "target_repo_rel": "engine/crates/xerj-autoindex/src",
+  "description": "Curated 18-task AgentQuery-Bench suite grounded in engine/crates/xerj-autoindex/src (definitions, cross-file references, multi-term code/error search, and negative controls).",
+  "tasks": [
+    {
+      "id": "def-bulk-admission",
+      "kind": "definition",
+      "query": "BulkAdmission",
+      "grep_pattern": "BulkAdmission",
+      "expected_files": ["esclient.rs"],
+      "expected_locations": ["esclient.rs:471"],
+      "description": "Locate struct BulkAdmission controlling bulk request backpressure."
+    },
+    {
+      "id": "def-vectors-mode",
+      "kind": "definition",
+      "query": "VectorsMode",
+      "grep_pattern": "VectorsMode",
+      "expected_files": ["cli.rs"],
+      "expected_locations": ["cli.rs:41"],
+      "description": "Locate enum VectorsMode for inline/deferred semantic vector backfill."
+    },
+    {
+      "id": "def-query-metrics",
+      "kind": "definition",
+      "query": "QueryMetrics",
+      "grep_pattern": "QueryMetrics",
+      "expected_files": ["eval.rs"],
+      "expected_locations": ["eval.rs:75"],
+      "description": "Locate struct QueryMetrics storing per-query nDCG/recall/MRR."
+    },
+    {
+      "id": "def-resolved-prefix",
+      "kind": "definition",
+      "query": "ResolvedPrefix",
+      "grep_pattern": "ResolvedPrefix",
+      "expected_files": ["search.rs"],
+      "expected_locations": ["search.rs:1263"],
+      "description": "Locate struct ResolvedPrefix normalizing index prefixes."
+    },
+    {
+      "id": "def-staleness-hint",
+      "kind": "definition",
+      "query": "StalenessHint",
+      "grep_pattern": "StalenessHint",
+      "expected_files": ["staleness.rs"],
+      "expected_locations": ["staleness.rs:75"],
+      "description": "Locate struct StalenessHint reporting stale indexed folders."
+    },
+    {
+      "id": "def-ignore-options",
+      "kind": "definition",
+      "query": "IgnoreOptions",
+      "grep_pattern": "IgnoreOptions",
+      "expected_files": ["ignore_rules.rs"],
+      "expected_locations": ["ignore_rules.rs:205"],
+      "description": "Locate struct IgnoreOptions configuring .gitignore/.xerjignore walking."
+    },
+    {
+      "id": "ref-staleness-hint",
+      "kind": "reference",
+      "query": "StalenessHint",
+      "grep_pattern": "StalenessHint",
+      "expected_files": ["def.rs", "freshness.rs", "search.rs", "staleness.rs"],
+      "expected_locations": ["staleness.rs:75"],
+      "description": "Find cross-file references to StalenessHint."
+    },
+    {
+      "id": "ref-ignore-options",
+      "kind": "reference",
+      "query": "IgnoreOptions",
+      "grep_pattern": "IgnoreOptions",
+      "expected_files": [
+        "budget.rs",
+        "cli.rs",
+        "ignore_rules.rs",
+        "lib.rs",
+        "source.rs",
+        "staleness.rs",
+        "walk.rs"
+      ],
+      "expected_locations": ["ignore_rules.rs:205"],
+      "description": "Find cross-file references to IgnoreOptions across walker and CLI."
+    },
+    {
+      "id": "ref-vectors-mode",
+      "kind": "reference",
+      "query": "VectorsMode",
+      "grep_pattern": "VectorsMode",
+      "expected_files": ["cli.rs", "lib.rs"],
+      "expected_locations": ["cli.rs:41"],
+      "description": "Find cross-file references to VectorsMode."
+    },
+    {
+      "id": "ref-resolve-prefix",
+      "kind": "reference",
+      "query": "resolve_prefix",
+      "grep_pattern": "resolve_prefix",
+      "expected_files": ["def.rs", "eval.rs", "pack.rs", "search.rs", "status_cli.rs"],
+      "expected_locations": ["search.rs:1283"],
+      "description": "Find cross-file callers of resolve_prefix."
+    },
+    {
+      "id": "search-qrels-empty-error",
+      "kind": "search",
+      "query": "qrels file holds no judgments",
+      "expected_files": ["eval.rs"],
+      "expected_locations": ["eval.rs:128"],
+      "description": "Locate the exact error string for an empty qrels file."
+    },
+    {
+      "id": "search-already-indexed-msg",
+      "kind": "search",
+      "query": "already indexed; nothing new to send",
+      "expected_files": ["lib.rs"],
+      "expected_locations": ["lib.rs:143"],
+      "description": "Locate the no-op resume summary suffix message."
+    },
+    {
+      "id": "search-flood-stage-check",
+      "kind": "search",
+      "query": "flood-stage disk watermark fail fast",
+      "expected_files": ["flood.rs"],
+      "expected_locations": ["flood.rs:1"],
+      "description": "Multi-term conceptual search for flood-stage preflight protection."
+    },
+    {
+      "id": "search-transient-refresh-finalize-gate",
+      "kind": "search",
+      "query": "transient refresh finalize gate retry",
+      "expected_files": ["esclient.rs"],
+      "expected_locations": ["esclient.rs:91"],
+      "description": "Multi-term search for transi
```

**File**: `benchmarks/agentquery-bench/harness/verify.py` (added, +168/-0)
```diff
@@ -0,0 +1,168 @@
+#!/usr/bin/env python3
+"""Offline verifier for AgentQuery-Bench (`xerj bench agent`) runs (#1787).
+
+Checks that a `results.json` file produced by `xerj bench agent` is internally
+consistent, matches the task manifest when supplied, computes tokens strictly
+as `payload_bytes // 4`, recomputes aggregate accuracy/token/latency statistics
+(including p50/p95), and never drops losses from head-to-head counts.
+
+Usage:
+    python3 benchmarks/agentquery-bench/harness/verify.py \
+        --results benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json \
+        --tasks benchmarks/agentquery-bench/harness/tasks.json
+"""
+
+from __future__ import annotations
+
+import argparse
+import json
+import math
+import sys
+from pathlib import Path
+from typing import Any
+
+
+def percentile(values: list[float], p: float) -> float:
+    if not values:
+        return 0.0
+    s = sorted(values)
+    idx = max(0, min(len(s) - 1, math.ceil(len(s) * p) - 1))
+    return round(s[idx], 2)
+
+
+def approx_eq(a: float, b: float, tol: float = 0.02) -> bool:
+    return abs(float(a) - float(b)) <= tol
+
+
+def verify(results_path: Path, tasks_path: Path | None = None) -> list[str]:
+    errors: list[str] = []
+    data: dict[str, Any] = json.loads(results_path.read_text(encoding="utf-8"))
+
+    if data.get("schema_version") != "agentquery-bench-v1":
+        errors.append(f"unexpected schema_version: {data.get('schema_version')!r}")
+
+    tasks = data.get("tasks")
+    if not isinstance(tasks, list) or not tasks:
+        errors.append("results.json contains no task entries")
+        return errors
+
+    if tasks_path is not None:
+        manifest = json.loads(tasks_path.read_text(encoding="utf-8"))
+        expected_tasks = manifest["tasks"] if isinstance(manifest, dict) else manifest
+        expected_ids = [t["id"] for t in expected_tasks]
+        observed_ids = [t["task"]["id"] for t in tasks]
+        if observed_ids != expected_ids:
+            errors.append(
+                f"task ID mismatch vs {tasks_path}: expected {expected_ids}, got {observed_ids}"
+            )
+
+    for arm in ("xerj", "grep"):
+        agg = data.get(arm, {})
+        items = [t[arm] for t in tasks]
+        n = len(items)
+        if agg.get("tasks_total") != n:
+            errors.append(f"{arm}.tasks_total={agg.get('tasks_total')} != {n}")
+
+        acc = sum(1 for r in items if r.get("hit_accurate"))
+        if agg.get("tasks_accurate") != acc:
+            errors.append(f"{arm}.tasks_accurate={agg.get('tasks_accurate')} != {acc}")
+
+        exp_acc_pct = round(acc / n * 100.0, 2)
+        if not approx_eq(agg.get("accuracy_pct", -1), exp_acc_pct):
+            errors.append(f"{arm}.accuracy_pct={agg.get('accuracy_pct')} != {exp_acc_pct}")
+
+        tot_bytes = sum(int(r["payload_bytes"]) for r in items)
+        tot_tok = sum(int(r["est_tokens"]) for r in items)
+        tot_calls = sum(int(r["calls"]) for r in items)
+
+        for idx, r in enumerate(items):
+            want_tok = int(r["payload_bytes"]) // 4
+            if int(r["est_tokens"]) != want_tok:
+                errors.append(
+                    f"task[{idx}].{arm}.est_tokens={r['est_tokens']} != bytes//4 ({want_tok})"
+                )
+
+        if agg.get("total_payload_bytes") != tot_bytes:
+            errors.append(f"{arm}.total_payload_bytes={agg.get('total_payload_bytes')} != {tot_bytes}")
+        if agg.get("total_est_tokens") != tot_tok:
+            errors.append(f"{arm}.total_est_tokens={agg.get('total_est_tokens')} != {tot_tok}")
+        if agg.get("total_calls") != tot_calls:
+            errors.append(f"{arm}.total_calls={agg.get('total_calls')} != {tot_calls}")
+
+        walls = [float(r["wall_ms"]) for r in items]
+        p50 = percentile(walls, 0.50)
+        p95 = percentile(walls, 0.95)
+        if not approx_eq(agg.get("wall_ms_p50", -1), p50):
+            errors.append(f"{arm}.wall_ms_p50={agg.get('wall_ms_p50')} != {p50}")
+        if not approx_eq(agg.get("wall_ms_p95", -1), p95):
+            errors.append(f"{arm}.wall_ms_p95={agg.get('wall_ms_p95')} != {p95}")
+
+    # Verify head-to-head counts account for every task (losses included, never dropped).
+    for field, key in (
+        ("token_head_to_head", "token_winner"),
+        ("accuracy_head_to_head", "accuracy_winner"),
+        ("latency_head_to_head", "latency_winner"),
+    ):
+        h2h = data.get(field, {})
+        xw = sum(1 for t in tasks if t.get(key) == "xerj")
+        gw = sum(1 for t in tasks if t.get(key) == "grep")
+        ti = sum(1 for t in tasks if t.get(key) == "tie")
+        if (h2h.get("xerj_wins"), h2h.get("grep_wins"), h2h.get("ties")) != (xw, gw, ti):
+            errors.append(
+                f"{field}={h2h} != expected (xerj={xw}, grep={gw}, ties={ti})"
+            )
+        if xw + gw + ti != len(tasks):
+            errors.append(f"{field} sum != total tasks ({len(tasks)})")
+
+    grep_tok = data["grep"][
```

**File**: `benchmarks/agentquery-bench/harness/xerj-rc108-run/SUMMARY.md` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+# AgentQuery-Bench Summary
+
+- **Binary:** `xerj v1.0.0-rc.107`
+- **Repo:** `/tmp/wt-w1-bench-card-sign/engine/crates/xerj-autoindex`
+- **Prefix:** `aq108` (autoindexed: true, index wall: 39596.62 ms)
+- **Task source:** `file:benchmarks/agentquery-bench/harness/tasks.json` (18 tasks, k=5)
+- **Token estimator:** `bytes / 4`
+- **Baseline tool:** `grep`
+- **Generated (UTC):** `2026-12-13T18:47:58Z`
+
+## Arm comparison
+
+| Metric | Arm A (XERJ) | Arm B (grep/rg) | Delta / Notes |
+|---|---:|---:|---|
+| Hit accuracy | 17/18 (94.4%) | 18/18 (100.0%) | XERJ 0W / 17T / 1L |
+| Payload bytes (total) | 9630 | 84558 | mean 535.0 vs 4697.7 |
+| Estimated tokens (`bytes / 4`) | 2403 | 21132 | +88.6% saved (XERJ 13W / 1T / 4L) |
+| Command calls / turns | 18 (mean 1.00) | 22 (mean 1.22) | — |
+| Wall latency p50 / p95 (ms) | 147.05 / 396.72 | 9.81 / 22.25 | XERJ 0W / 0T / 18L |
+
+## Breakdown by task kind
+
+| Kind | Tasks | XERJ acc | grep/rg acc | XERJ tokens | grep/rg tokens | XERJ p50 ms | grep/rg p50 ms |
+|---|---:|---:|---:|---:|---:|---:|---:|
+| `definition` | 6 | 6/6 | 6/6 | 550 | 3716 | 121.55 | 8.44 |
+| `reference` | 4 | 4/4 | 4/4 | 233 | 3715 | 229.60 | 9.81 |
+| `search` | 6 | 6/6 | 6/6 | 1545 | 13701 | 143.39 | 13.45 |
+| `negative` | 2 | 1/2 | 2/2 | 75 | 0 | 131.04 | 6.33 |
+
+## Per-task results (losses preserved)
+
+| Task | Kind | XERJ acc | grep acc | XERJ tok | grep tok | XERJ ms | grep ms | Calls (X/G) | Winner (acc / tok / ms) |
+|---|---|:-:|:-:|---:|---:|---:|---:|:-:|---|
+| `def-bulk-admission` | `definition` | PASS | PASS | 46 | 326 | 396.72 | 13.37 | 1/1 | tie / xerj / grep |
+| `def-vectors-mode` | `definition` | PASS | PASS | 100 | 110 | 206.68 | 8.44 | 1/1 | tie / xerj / grep |
+| `def-query-metrics` | `definition` | PASS | PASS | 79 | 113 | 117.26 | 8.14 | 1/1 | tie / xerj / grep |
+| `def-resolved-prefix` | `definition` | PASS | PASS | 79 | 73 | 113.27 | 9.77 | 1/1 | tie / grep / grep |
+| `def-staleness-hint` | `definition` | PASS | PASS | 112 | 454 | 121.55 | 12.12 | 1/1 | tie / xerj / grep |
+| `def-ignore-options` | `definition` | PASS | PASS | 134 | 2640 | 147.05 | 8.27 | 1/1 | tie / xerj / grep |
+| `ref-staleness-hint` | `reference` | PASS | PASS | 44 | 454 | 229.60 | 11.99 | 1/1 | tie / xerj / grep |
+| `ref-ignore-options` | `reference` | PASS | PASS | 56 | 2640 | 288.56 | 8.24 | 1/1 | tie / xerj / grep |
+| `ref-vectors-mode` | `reference` | PASS | PASS | 61 | 110 | 215.42 | 12.51 | 1/1 | tie / xerj / grep |
+| `ref-resolve-prefix` | `reference` | PASS | PASS | 72 | 511 | 241.14 | 9.81 | 1/1 | tie / xerj / grep |
+| `search-qrels-empty-error` | `search` | PASS | PASS | 233 | 19 | 322.48 | 7.16 | 1/1 | tie / grep / grep |
+| `search-already-indexed-msg` | `search` | PASS | PASS | 326 | 42 | 223.53 | 10.09 | 1/1 | tie / grep / grep |
+| `search-flood-stage-check` | `search` | PASS | PASS | 326 | 1239 | 124.26 | 22.25 | 1/2 | tie / xerj / grep |
+| `search-transient-refresh-finalize-gate` | `search` | PASS | PASS | 189 | 1189 | 166.97 | 15.03 | 1/2 | tie / xerj / grep |
+| `search-declaration-preview-chars` | `search` | PASS | PASS | 185 | 9138 | 107.22 | 18.81 | 1/2 | tie / xerj / grep |
+| `search-deterministic-pack-merge` | `search` | PASS | PASS | 286 | 2074 | 143.39 | 13.45 | 1/2 | tie / xerj / grep |
+| `neg-absent-symbol` | `negative` | PASS | PASS | 0 | 0 | 131.04 | 6.33 | 1/1 | tie / tie / grep |
+| `neg-absent-config-key` | `negative` | MISS | PASS | 75 | 0 | 132.37 | 9.36 | 1/1 | grep / grep / grep |
```

**File**: `benchmarks/agentquery-bench/harness/xerj-rc108-run/results.json` (added, +2240/-0)
```diff
@@ -0,0 +1,2240 @@
+{
+  "schema_version": "agentquery-bench-v1",
+  "xerj_version": "xerj v1.0.0-rc.107",
+  "generated_at_utc": "2026-12-13T18:47:58Z",
+  "repo": "/tmp/wt-w1-bench-card-sign/engine/crates/xerj-autoindex",
+  "prefix": "aq108",
+  "autoindexed": true,
+  "index_wall_ms": 39596.62,
+  "task_source": "file:benchmarks/agentquery-bench/harness/tasks.json",
+  "k": 5,
+  "token_estimator": "bytes / 4",
+  "grep_tool": "grep",
+  "xerj": {
+    "arm": "xerj",
+    "tool": "xerj def/search",
+    "tasks_total": 18,
+    "tasks_accurate": 17,
+    "accuracy_pct": 94.44,
+    "file_hits": 17,
+    "location_hits": 14,
+    "total_calls": 18,
+    "mean_calls": 1.0,
+    "total_payload_bytes": 9630,
+    "mean_payload_bytes": 535.0,
+    "total_est_tokens": 2403,
+    "mean_est_tokens": 133.5,
+    "wall_ms_total": 3428.51,
+    "wall_ms_mean": 190.47,
+    "wall_ms_p50": 147.05,
+    "wall_ms_p95": 396.72
+  },
+  "grep": {
+    "arm": "grep",
+    "tool": "grep",
+    "tasks_total": 18,
+    "tasks_accurate": 18,
+    "accuracy_pct": 100.0,
+    "file_hits": 18,
+    "location_hits": 18,
+    "total_calls": 22,
+    "mean_calls": 1.22,
+    "total_payload_bytes": 84558,
+    "mean_payload_bytes": 4697.67,
+    "total_est_tokens": 21132,
+    "mean_est_tokens": 1174.0,
+    "wall_ms_total": 205.14,
+    "wall_ms_mean": 11.4,
+    "wall_ms_p50": 9.81,
+    "wall_ms_p95": 22.25
+  },
+  "token_savings_pct": 88.63,
+  "token_head_to_head": {
+    "xerj_wins": 13,
+    "grep_wins": 4,
+    "ties": 1
+  },
+  "accuracy_head_to_head": {
+    "xerj_wins": 0,
+    "grep_wins": 1,
+    "ties": 17
+  },
+  "latency_head_to_head": {
+    "xerj_wins": 0,
+    "grep_wins": 18,
+    "ties": 0
+  },
+  "by_kind": [
+    {
+      "kind": "definition",
+      "tasks": 6,
+      "xerj_accurate": 6,
+      "grep_accurate": 6,
+      "xerj_tokens": 550,
+      "grep_tokens": 3716,
+      "xerj_wall_ms_p50": 121.55,
+      "grep_wall_ms_p50": 8.44
+    },
+    {
+      "kind": "reference",
+      "tasks": 4,
+      "xerj_accurate": 4,
+      "grep_accurate": 4,
+      "xerj_tokens": 233,
+      "grep_tokens": 3715,
+      "xerj_wall_ms_p50": 229.6,
+      "grep_wall_ms_p50": 9.81
+    },
+    {
+      "kind": "search",
+      "tasks": 6,
+      "xerj_accurate": 6,
+      "grep_accurate": 6,
+      "xerj_tokens": 1545,
+      "grep_tokens": 13701,
+      "xerj_wall_ms_p50": 143.39,
+      "grep_wall_ms_p50": 13.45
+    },
+    {
+      "kind": "negative",
+      "tasks": 2,
+      "xerj_accurate": 1,
+      "grep_accurate": 2,
+      "xerj_tokens": 75,
+      "grep_tokens": 0,
+      "xerj_wall_ms_p50": 131.04,
+      "grep_wall_ms_p50": 6.33
+    }
+  ],
+  "tasks": [
+    {
+      "task": {
+        "id": "def-bulk-admission",
+        "kind": "definition",
+        "query": "BulkAdmission",
+        "grep_pattern": "BulkAdmission",
+        "expected_files": [
+          "esclient.rs"
+        ],
+        "expected_locations": [
+          "esclient.rs:471"
+        ],
+        "description": "Locate struct BulkAdmission controlling bulk request backpressure."
+      },
+      "xerj": {
+        "arm": "xerj",
+        "tool": "xerj def",
+        "calls": 1,
+        "payload_bytes": 184,
+        "est_tokens": 46,
+        "wall_ms": 396.72,
+        "hit_count": 3,
+        "matched_files": [
+          "src/esclient.rs"
+        ],
+        "matched_locations": [
+          "src/esclient.rs:471",
+          "src/esclient.rs:29",
+          "src/esclient.rs:538"
+        ],
+        "file_hit": true,
+        "location_hit": true,
+        "expected_file_recall": 1.0,
+        "hit_accurate": true
+      },
+      "grep": {
+        "arm": "grep",
+        "tool": "grep",
+        "calls": 1,
+        "payload_bytes": 1307,
+        "est_tokens": 326,
+        "wall_ms": 13.37,
+        "hit_count": 16,
+        "matched_files": [
+          "src/esclient.rs"
+        ],
+        "matched_locations": [
+          "src/esclient.rs:4",
+          "src/esclient.rs:29",
+          "src/esclient.rs:471",
+          "src/esclient.rs:538",
+          "src/esclient.rs:552",
+          "src/esclient.rs:888",
+          "src/esclient.rs:911",
+          "src/esclient.rs:1722",
+          "src/esclient.rs:1814",
+          "src/esclient.rs:1839",
+          "src/esclient.rs:5105",
+          "src/esclient.rs:5134",
+          "src/esclient.rs:5168",
+          "src/esclient.rs:5180",
+          "src/esclient.rs:7092",
+          "src/esclient.rs:7143"
+        ],
+        "file_hit": true,
+        "location_hit": true,
+        "expected_file_recall": 1.0,
+        "hit_accurate": true
+      },
+      "token_winner": "xerj",
+      "accuracy_winner": "tie",
+      "latency_winner": "grep"
+    },
+    {
+      "task": {
+        "id": "def-vectors-mode",
+        "kind": "definition",
+        "query": "VectorsMode",
+        "grep_pattern": "VectorsMode",
+        "expected_files": [
+          "cli.rs"
+        ],
+     
```

#### Recent Merged Pull Requests:
- **PR #3983** (2026-12-14): hub: author-approved contribution candidates (14602 repos) (@xerj-team)
- **PR #3982** (2026-12-14): hub: author-approved contribution candidates (14603 repos) (@xerj-team)
- **PR #3981** (2026-12-14): hub: author-approved contribution candidates (14601 repos) (@xerj-team)
- **PR #3979** (2026-12-14): hub: author-approved contribution candidates (14601 repos) (@xerj-team)
- **PR #3978** (2026-12-14): hub: author-approved contribution candidates (14601 repos) (@xerj-team)
- **PR #3976** (2026-12-14): hub: author-approved contribution candidates (14601 repos) (@xerj-team)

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

## X. hardening(server,engine,docs): bound Tokio/Rayon pools under tight memory caps a

**RULE**:
When implementing operations in `docs/LOCAL_NODE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xerj-org/xerj. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `461a1a06`: hardening(server,engine,docs): bound Tokio/Rayon pools under tight memory caps and document WSL2 .wslconfig. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/LOCAL_NODE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **WSL2 VM memory ceiling**: under heavy ingest inside WSL2, the `vmmem` VM
  can OOM-kill the node (or crash the VM with no panic line) when the VM or
  Windows commit limit is exhausted (#1122). Set explicit `memory` and `swap`
  caps in `%UserProfile%\.wslconfig` (then `wsl --shutdown`) and set
  `XERJ_MAX_PROCESS_MEMORY_MB` / `[limits] max_process_memory_mb` below the
  VM limit so XERJ's breaker drains before the VM dies. See
  [docs/recipes/production-deployment.md](./recipes/production-deployment.md#running-inside-wsl2-wslconfig-memory-limit).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `461a1a06` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
