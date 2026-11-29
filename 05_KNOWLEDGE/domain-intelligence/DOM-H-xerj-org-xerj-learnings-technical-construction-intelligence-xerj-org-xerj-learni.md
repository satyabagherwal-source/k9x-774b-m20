# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xerj-org-xerj-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org-xerj-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T13:47:54.248Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xerj-org-xerj-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org-xerj-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T13:47:54.248Z`  
> **Learning ID**: `LEARN-EVO-xerj-org-xerj-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), F (Design Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xerj-org-xerj-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xerj-org-xerj-learnings.md`  
> **Source**: github ([https://github.com/xerj-org/xerj](https://github.com/xerj-org/xerj))  
> **Source Version**: `95751de9`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T13:47:46.589Z  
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
> **Harvest Timestamp**: 2026-11-29T13:47:46.582Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xerj-org/xerj`
- **Description**: AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, agent memory and RAG. Elasticsearch-compatible API; Corpus Hub serves hundreds of reference memory corpora.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 22697 stars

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
        "loaded model dims={} in {:.2}s on {} cores\n",
        embedder.dims(),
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

### Core Architecture Module: `engine/crates/xerj-ai/src/chunker.rs`
```
//! Text chunking for retrieval-augmented generation (RAG).
//!
//! Splits long documents into overlapping chunks suitable for embedding.
//! Attempts to break at sentence boundaries to preserve semantic coherence.

use serde::{Deserialize, Serialize};
use xerj_common::XerjError;

/// Result alias.
pub type Result<T> = std::result::Result<T, XerjError>;

// ─────────────────────────────────────────────────────────────────────────────
// Chunk
// ─────────────────────────────────────────────────────────────────────────────

/// A text chunk produced by [`TextChunker`].
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct Chunk {
    /// The chunk text.
    pub text: String,
    /// Byte offset of the first character in the source document.
    pub start_offset: usize,
    /// Byte offset one past the last character in the source document.
    pub end_offset: usize,
    /// The ID of the parent document (set by the caller).
    pub parent_doc_id: Option<u64>,
    /// 0-based chunk index within the document.
    pub chunk_index: usize,
}

impl Chunk {
    /// Byte length of this chunk.
    pub fn len(&self) -> usize {
        self.end_offset - self.start_offset
    }

    pub fn is_empty(&self) -> bool {
        self.start_offset == self.end_offset
    }
}

// ─────────────────────────────────────────────────────────────────────────────
// TextChunker
// ─────────────────────────────────────────────────────────────────────────────

/// Splits text into overlapping chunks, breaking at sentence boundaries
/// when possible.
#[derive(Debug, Clone)]
pub struct TextChunker {
    /// Target chunk size in characters.
    pub chunk_size: usize,
    /// Number of characters to overlap between consecutive chunks.
    pub overlap: usize,
}

impl TextChunker {
    pub fn new(chunk_size: usize, overlap: usize) -> Self {
        assert!(
            overlap < chunk_size,
            "overlap must be smaller than chunk_size"
        );
        Self {
            chunk_size,
            overlap,
        }
    }

    /// Split `text` into chunks.
    ///
    /// Attempts to break at sentence boundaries (`.`, `!`, `?` followed by
    /// whitespace). Falls back to word boundaries, then character boundaries.
    pub fn chunk(&self, text: &str, parent_doc_id: Option<u64>) -> Vec<Chunk> {
        if text.is_empty() {
            return vec![];
        }

        // Work in char indices for correctness with multi-byte UTF-8
        let chars: Vec<(usize, char)> = text.char_indices().collect();
        let char_count = chars.len();

        if char_count <= self.chunk_size {
            return vec![Chunk {
                text: text.to_owned(),
                start_offset: 0,
                end_offset: text.len(),
                parent_doc_id,
                chunk_index: 0,
            }];
        }

        let mut chunks = Vec::new();
        let mut chunk_start_char = 0usize; // char index

        while chunk_start_char < char_count {
            let chunk_end_char = (chunk_start_char + self.chunk_size).min(char_count);

            // Find a good break point near chunk_end_char
            let break_char = if chunk_end_char >= char_count {
                char_count
            } else {
                self.find_sentence_break(&chars, chunk_end_char)
                    .or_else(|| self.find_word_break(&chars, chunk_end_char))
                    .unwrap_or(chunk_end_char)
            };

            let byte_start = chars[chunk_start_char].0;
            let byte_end = if break_char >= char_count {
                text.len()
            } else {
                chars[break_char].0
            };

            let chunk_text = text[byte_start..byte_end].to_owned();
            if !chunk_text.trim().is_empty() {
                chunks.push(Chunk {
                    text: chunk_text,
                    start_offset: byte_start,
                    end_offset: byte_end,
                    parent_doc_id,
                    chunk_index: chunks.len(),
                });
            }

            if break_char >= char_count {
                break;
            }

            // Advance from the ACTUAL break, not by a fixed
            // `chunk_size - overlap` step from the chunk start (RC4 W2
            // item 18): when the break landed before `start + chunk_size`
            // (early sentence/word boundary), the fixed step skipped the
            // chars in `break_char..start + step` — up to `chunk_size/4`
            // minus overlap chars (64 with the auto-embed 512/64 defaults)
            // silently absent from every chunk and every passage vector.
            // Starting the next chunk `overlap` chars before the previous
            // chunk's real end guarantees contiguous coverage and exactly
            // `overlap` shared chars. The `max(start + 1)` clamp guarantees
            // forward progress for degenerate configs whose overlap reaches
            // back past the early break.
            chunk_start_char = break_char
                .saturating_sub(self.overlap)
                .max(chunk_start_char + 1);
        }

        // Coverage assertion (debug builds): every non-whitespace char of
        // the input lies inside at least one chunk. Only whitespace may be
        // skipped (whitespace-only chunks are intentionally dropped above).
        debug_assert!(
            {
                let mut covered = vec![false; text.len()];
                for c in &chunks {
                    for b in &mut covered[c.start_offset..c.end_offset] {
                        *b = true;
                    }
                }
                text.char_indices()
                    .all(|(i, ch)| covered[i] || ch.is_whitespace())
            },
            "TextChunker dropped non-whitespace input between chunks"
        );

        chunks
    }

    /// Search backwards from `end_char` for a sentence boundary
    /// (`. `, `! `, `? ` or `.\n`).
    fn find_sentence_break(&self, chars: &[(usize, char)], end_char: usize) -> Option<usize> {
        let search_from = end_char.saturating_sub(self.chunk_size / 4);
        for i in (search_from..end_char).rev() {
            if i + 1 >= chars.len() {
                continue;
            }
            let c = chars[i].1;
            let next = chars[i + 1].1;
            if (c == '.' || c == '!' || c == '?') && (next == ' ' || next == '\n') {
                return Some(i + 2); // start after the punctuation + space
            }
        }
        None
    }

    /// Search backwards from `end_char` for a word boundary (space).
    fn find_word_break(&self, chars: &[(usize, char)], end_char: usize) -> Option<usize> {
        let search_from = end_char.saturating_sub(self.chunk_size / 4);
        for i in (search_from..end_char).rev() {
            if chars[i].1.is_whitespace() {
                return Some(i + 1);
            }
        }
        None
    }
}

// ─────────────────────────────────────────────────────────────────────────────
// Tests
// ─────────────────────────────────────────────────────────────────────────────

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn short_text_produces_single_chunk() {
        let chunker = TextChunker::new(200, 20);
        let chunks = chunker.chunk("Hello world.", None);
        assert_eq!(chunks.len(), 1);
        assert_eq!(chunks[0].text, "Hello world.");
        assert_eq!(chunks[0].start_offset, 0);
    }

    #[test]
    fn chunks_cover_full_text() {
        let text = "The quick brown fox jumps over the lazy dog. ".repeat(20);
        let chunker = TextChunker::new(100, 20);
        let chunks = chunker.chunk(&text, Some(42));

        // Every character should be covered by at least one chunk
        for chunk in &chunks {
            assert!(!chunk.text.is_empty());
            assert_eq!(chunk.text, text[chunk.start_offset..chunk.end_offset]);
        }

        // Parent doc ID is propagated
        for chunk in &chunks {
            assert_eq!(chunk.parent_doc_id, Some(42));
        }
    }

    #[test]
    fn overlap_creates_overlap_in_content() {
        let text = "word ".repeat(100);
        let chunker = TextChunker::new(50, 10);
        let chunks = chunker.chunk(&text, None);

        // Consecutive chunks should have some shared content
        if chunks.len() >= 2 {
            let a_end = chunks[0].end_offset;
            let b_start = chunks[1].start_offset;
            // b_start should be before a_end (overlap)
            assert!(
                b_start < a_end,
                "expected overlap: chunk[0] ends at {a_end}, chunk[1] starts at {b_start}"
            );
        }
    }

    #[test]
    fn chunk_indices_are_sequential() {
        let text = "sentence one. sentence two. sentence three. ".repeat(10);
        let chunker = TextChunker::new(80, 15);
        let chunks = chunker.chunk(&text, None);
        for (i, chunk) in chunks.iter().enumerate() {
            assert_eq!(chunk.chunk_index, i);
        }
    }

    #[test]
    fn empty_text_returns_empty() {
        let chunker = TextChunker::new(100, 10);
        assert!(chunker.chunk("", None).is_empty());
    }

    /// Every non-whitespace byte of `text` must be covered by at least one
    /// chunk's `[start_offset, end_offset)` range. (Whitespace-only regions
    /// may legitimately be skipped: whitespace-only chunks are dropped.)
    fn assert_full_coverage(text: &str, chunks: &[Chunk], ctx: &str) {
        let mut covered = vec![false; text.len()];
        for c in chunks {
            for b in &mut covered[c.start_offset..c.end_offset] {
                *b = true;
            }
        }
        let bytes = text.as_bytes();
        let dropped: Vec<usize> = covered
            .iter()
            .enumerate()
            .filter(|(i, cov)| !**cov && !bytes[*i].is_ascii_whitespace())
            .map(|(i, _)| i)
            .collect();
        assert!(
            dropped.is_empty(),
            "{ctx
```

### Core Architecture Module: `engine/crates/xerj-ai/src/decide.rs`
```
//! Local zero-shot decision head — tier 2 of the System One decide ladder.
//!
//! [`crate::neural`] answers *what is this text about* with vectors; this
//! module answers *what is this text* with probabilities over labels, in
//! process, via the same candle path. It is the rung below the history vote
//! in `xerj-api`'s decide ladder (issue #1057): when the `[decisions]`
//! history index has support the vote wins, and this head answers what the
//! history cannot — a node with no labelled history at all, or a question
//! whose payload retrieves no labelled neighbour.
//!
//! # The contract: pair scoring, not a fixed vocabulary
//!
//! A classifier head has a fixed `id2label`; decision questions arrive with
//! arbitrary labels (`noul` positive labels, `choice` criteria options), so a
//! fixed-vocabulary head cannot answer them. The head therefore loads an
//! NLI-shaped sequence-pair scorer — `id2label` must name `entailment` — and
//! scores one (premise, hypothesis) pair per candidate label, premise = the
//! payload text, hypothesis = [`hypothesis`] applied to the label. The
//! entailment probability of each hypothesis is renormalised across the
//! question's labels to a distribution that sums to 1. This is the
//! zero-shot-classification design the HF pipeline made standard, and it is
//! the shape the open `xerj-decide` model (issue #1064) is trained against:
//! v1.1 loads through this path unchanged.
//!
//! # Local files only — no egress
//!
//! Unlike [`crate::neural`], this module has **no hub download**: there is no
//! `hf-hub` dependency and no network code, so it adds nothing to the
//! published egress inventory. Weights are read from a configured directory
//! holding `config.json`, `tokenizer.json` and `model.safetensors` — the same
//! three files [`crate::neural::NeuralConfig::local_dir`] expects. A
//! deployment gets a checkpoint onto the machine the same way it gets any
//! other air-gapped asset.
//!
//! Weights load as F32 safetensors. candle 0.9 no longer ships the quantized
//! safetensors `VarBuilder` that earlier versions had (`gguf` is the only
//! quantized container left), so "quantized weights" in the issue's sense
//! would mean a gguf loader — deliberately not built here; the ≤ 300 MB
//! download budget is a property of the trained artifact (#1064), not of the
//! loader.
//!
//! Compiled only under the `decide-local` cargo feature.

use std::collections::HashMap;
use std::path::{Path, PathBuf};
use std::sync::{Arc, Mutex, OnceLock, Weak};

use anyhow::{anyhow, Context, Result};
use candle_core::{DType, Device, IndexOp, Tensor};
use candle_nn::VarBuilder;
use candle_transformers::models::modernbert::{Config, ModernBertForSequenceClassification};
use tokenizers::{Encoding, Tokenizer, TruncationParams};

use crate::microbatch::group_by_padded_cost;

/// Cap on tokens per (premise, hypothesis) pair. Decision payloads are SMS-
/// and ticket-shaped, and every extra token is paid by every pair in the
/// batch; 512 covers the payload shapes the benchmarks use with headroom.
pub const MAX_TOKENS: usize = 512;

/// Rows in one forward pass — the same knee the neural embedder measured
/// ([`crate::neural`]): throughput climbs to 64 rows on CPU and then
/// flattens.
const MAX_BATCH_ROWS: usize = 64;

/// Ceiling on `rows × padded_sequence_length` for one forward pass, bounding
/// the activation memory one call can allocate. Same value as the neural
/// embedder's.
const PADDED_TOKEN_BUDGET: usize = 4_096;

/// How one label becomes an NLI hypothesis. Deterministic and part of the
/// model contract (#1064 trains against exactly this sentence); a template
/// is required because a bare label word is not a premise-hypothesis
/// statement an NLI head was trained to judge.
pub fn hypothesis(label: &str) -> String {
    format!("This example is {label}.")
}

/// The competing hypothesis for a `noul`: a binary question is scored as two
/// candidate statements, the positive label and its negation, so the answer
/// is a comparison rather than one unopposed score.
pub fn negation_hypothesis(label: &str) -> String {
    format!("This example is not {label}.")
}

/// How to obtain the decision model. A directory, not a hub id — see the
/// module header: this tier has no download path.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct DecideConfig {
    /// Directory holding `config.json`, `tokenizer.json` and
    /// `model.safetensors`.
    pub model_dir: PathBuf,
}

/// One scoring request: a payload and the candidate labels to judge it
/// against. `hypotheses` are full hypothesis strings (build them with
/// [`hypothesis`] / [`negation_hypothesis`]) so the caller controls label
/// wording; this module only scores what it is handed.
#[derive(Debug, Clone)]
pub struct ScoreRequest {
    pub premise: String,
    pub hypotheses: Vec<String>,
}

/// A loaded ModernBERT-class zero-shot decision head. Cheap to share behind
/// an `Arc`; scoring takes `&self`.
pub struct DecideModel {
    model: ModernBertForSequenceClassification,
    tokenizer: Tokenizer,
    device: Device,
    /// Row of the classifier head that means "entailment", resolved from
    /// `id2label` at load time.
    entailment: usize,
    pad_token_id: u32,
    /// The label vocabulary, for diagnostics (`/_decide`, `/v1/models`).
    labels: Vec<String>,
}

impl DecideModel {
    /// The classifier's own label vocabulary, index-ordered.
    pub fn labels(&self) -> &[String] {
        &self.labels
    }

    /// Load the model from a local directory. **Blocking** — callers run
    /// this off the async executor (see [`DecideHandle`]).
    pub fn load(cfg: &DecideConfig) -> Result<Self> {
        let dir = &cfg.model_dir;
        let config_path = dir.join("config.json");
        let tokenizer_path = dir.join("tokenizer.json");
        let weights_path = dir.join("model.safetensors");
        for (name, path) in [
            ("config.json", &config_path),
            ("tokenizer.json", &tokenizer_path),
            ("model.safetensors", &weights_path),
        ] {
            if !path.exists() {
                return Err(anyhow!(
                    "decide model dir {} is missing {name} (candle requires safetensors \
                     weights, not pytorch_model.bin)",
                    dir.display()
                ));
            }
        }

        let config_json = std::fs::read_to_string(&config_path)
            .with_context(|| format!("read decide config {}", config_path.display()))?;
        let config: Config = serde_json::from_str(&config_json)
            .with_context(|| format!("parse decide config {}", config_path.display()))?;
        let (entailment, labels) = entailment_index(&config)
            .with_context(|| format!("decide config {}", config_path.display()))?;

        let mut tokenizer = Tokenizer::from_file(&tokenizer_path)
            .map_err(|e| anyhow!("load tokenizer {}: {e}", tokenizer_path.display()))?;
        // Padding is applied per batch in [`Self::score_blocking`], so that
        // one long pair cannot charge every short pair its length — the same
        // discipline as [`crate::neural`].
        tokenizer.with_padding(None);
        tokenizer
            .with_truncation(Some(TruncationParams {
                max_length: MAX_TOKENS.min(config.max_position_embeddings.max(1)),
                ..Default::default()
            }))
            .map_err(|e| anyhow!("configure decide tokenizer truncation: {e}"))?;

        let device = Device::Cpu;
        let vb = unsafe {
            VarBuilder::from_mmaped_safetensors(
                std::slice::from_ref(&weights_path),
                DType::F32,
                &device,
            )
            .with_context(|| format!("map decide weights {}", weights_path.display()))?
        };
        let model = ModernBertForSequenceClassification::load(vb, &config)
            .map_err(|e| anyhow!("load ModernBERT classifier: {e}"))?;

        Ok(Self {
            model,
            tokenizer,
            device,
            entailment,
            pad_token_id: config.pad_token_id,
            labels,
        })
    }

    /// Score every request's hypotheses against its premise. Returns, per
    /// request, one probability per hypothesis (input order) summing to 1.
    /// **Blocking / CPU-bound** — call via `spawn_blocking`.
    ///
    /// All pairs across all requests are flattened and pushed through the
    /// model in length-homogeneous batches, so a request's cost is paid once
    /// for all of its labels.
    pub fn score_blocking(&self, requests: &[ScoreRequest]) -> Result<Vec<Vec<f32>>> {
        if requests.is_empty() {
            return Ok(Vec::new());
        }
        let mut pairs: Vec<(String, String)> = Vec::new();
        let mut spans: Vec<(usize, usize)> = Vec::with_capacity(requests.len()); // (start, len)
        for req in requests {
            if req.hypotheses.is_empty() {
                return Err(anyhow!(
                    "a score request with no hypotheses cannot be scored"
                ));
            }
            spans.push((pairs.len(), req.hypotheses.len()));
            for hypothesis in &req.hypotheses {
                pairs.push((req.premise.clone(), hypothesis.clone()));
            }
        }

        let encodings = self
            .tokenizer
            .encode_batch(pairs, true)
            .map_err(|e| anyhow!("tokenize decide pairs: {e}"))?;
        let lengths: Vec<usize> = encodings
            .iter()
            .map(|enc| enc.get_ids().len().min(MAX_TOKENS))
            .collect();

        // Entailment probability per pair, input order. With template
        // post-processing every encoding holds at least [CLS] and [SEP], so
        // a length of 0 cannot occur.
        let mut entailment_probs: Vec<f32> = vec![0.0; lengths.len()];
        for rows in group_by_padded_cost(&lengths, MAX_BATCH_ROWS, PADDED_TOKEN_BUDGET) {
            let seq_len = ro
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

### Incident Patch 1: `5808574a` (2026-11-29)
**Commit Message**: fix(autoindex): verify TLS certificates on non-loopback node URLs (#3196)

* fix(autoindex): verify TLS certificates on non-loopback node URLs

The three autoindex node clients accepted any TLS certificate:
Es::with_bulk_policy (esclient.rs), CatalogClient::new (staleness.rs)
and fetch_catalog_run_prefixes (xc.rs) all set
danger_accept_invalid_certs(true) unconditionally. The bulk client sends
the admin API key on every request, so a man in the middle on a
non-loopback node URL could read the key and every indexed document.

The bypass exists because a loopback node mints a self-signed certificate
on first start, and the default node URL is loopback. The fix applies the
same gate the proxy bypass already uses: accept invalid certificates
only when xerj_common::localauth::url_is_loopback(url) holds, and verify
normally everywhere else. Non-loopback nodes with self-signed certificates
now fail closed until they present a certificate the system roots trust.
The two main.rs sites are test-only and untouched.

Regression tests in esclient.rs: the gate predicate is pinned for
loopback hosts, LAN addresses, public hosts and userinfo spoofs, and a
live test against a self-signed TLS server

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -1099,6 +1099,7 @@ The model, its bundle and its serve rule are those of rc.102.
   setting above it does not raise that cap. `_async_search`,
   `_search/template` and `_msearch/template` do not read the setting yet.
 - The CSV extractor now caps one record at 16 MiB of decoded bytes (issue [#3201](https://github.com/xerj-org/xerj/issues/3201)). A quoted field may span newlines, so a single record could previously be as large as the whole input stream: the parser buffered it all before returning it. An oversize record is now counted as junk and extraction stops there, with the records before it still indexed; an oversize header row junks the file instead of failing it, so one hostile file cannot abort the whole autoindex run.
+- Autoindex clients no longer accept any TLS certificate on non-loopback node URLs: the certificate bypass now applies only to loopback nodes, which mint a self-signed certificate on first start, and a non-loopback node must present a certificate the system roots trust. Before this, the bulk client sent the admin API key over a connection that accepted any certificate, so a man in the middle on a non-loopback node URL could read the key and every indexed document. This covers every autoindex-family node client (index, map, status, remove, `xerj search`, `status`, `def`, `eval`, `gain`, `memory`, `budget`, `xc`, feedback and the catalog side reads), so a non-loopback node that serves the self-signed certificate it minted on first start now needs `XERJ_CA_CERT=<file>` (or `--ca-cert <file>` on `autoindex` index, map, status and remove). The node presenting exactly that certificate is accepted at any address; any other certificate must chain to it and be valid for the URL's host, so passing an organisation CA does not let other holders of its certificates impersonate the node. (issue [#3195](https://github.com/xerj-org/xerj/issues/3195))
 - An alias filter declared on one member no longer applies to every member:
   `_search`, `_count`, `_msearch`, `_delete_by_query`, `_update_by_query`,
   EQL and `_cat/count` now pair each member's filter with its own index, so
```

**File**: `engine/Cargo.lock` (modified, +3/-0)
```diff
@@ -7509,10 +7509,12 @@ dependencies = [
  "pdf_oxide",
  "quick-xml 0.41.0",
  "rayon",
+ "rcgen",
  "regex",
  "reqwest",
  "ring",
  "rusqlite",
+ "rustls",
  "serde",
  "serde_json",
  "serde_yaml",
@@ -7522,6 +7524,7 @@ dependencies = [
  "tar",
  "tempfile",
  "tokio",
+ "tokio-rustls",
  "toml",
  "tree-sitter",
  "tree-sitter-bash",
```

**File**: `engine/crates/xerj-api/tests/autoindex_changed_file_drops_stale_symbols.rs` (modified, +1/-0)
```diff
@@ -97,6 +97,7 @@ fn index_cfg(
         stub_globs: Vec::new(),
         default_stubs: true,
         url: url.to_owned(),
+        ca_cert: None,
         api_key: None,
         api_key_file: None,
         workers: 1,
```

**File**: `engine/crates/xerj-api/tests/autoindex_html_inline_script.rs` (modified, +1/-0)
```diff
@@ -107,6 +107,7 @@ fn index_cfg(root: &Path, state_dir: &Path, url: &str, prefix: &str) -> IndexCfg
         stub_globs: Vec::new(),
         default_stubs: true,
         url: url.to_owned(),
+        ca_cert: None,
         api_key: None,
         api_key_file: None,
         workers: 1,
```

**File**: `engine/crates/xerj-api/tests/autoindex_legacy_journal_migrates.rs` (modified, +1/-0)
```diff
@@ -67,6 +67,7 @@ fn index_cfg(root: &Path, state_dir: &Path, url: &str, no_graph: bool) -> IndexC
         stub_globs: Vec::new(),
         default_stubs: true,
         url: url.to_owned(),
+        ca_cert: None,
         api_key: None,
         api_key_file: None,
         workers: 1,
```

**File**: `engine/crates/xerj-api/tests/memtable_budget_autoindex.rs` (modified, +1/-0)
```diff
@@ -49,6 +49,7 @@ fn index_cfg(root: &Path, state_dir: &Path, url: &str) -> IndexCfg {
         stub_globs: Vec::new(),
         default_stubs: true,
         url: url.to_owned(),
+        ca_cert: None,
         api_key: None,
         api_key_file: None,
         workers: 2,
```

**File**: `engine/crates/xerj-api/tests/proxy_semantic_autoindex_resumes.rs` (modified, +1/-0)
```diff
@@ -154,6 +154,7 @@ fn index_cfg(root: &Path, state_dir: &Path, url: &str, prefix: &str, no_graph: b
         stub_globs: Vec::new(),
         default_stubs: true,
         url: url.to_owned(),
+        ca_cert: None,
         api_key: None,
         api_key_file: None,
         workers: 1,
```

**File**: `engine/crates/xerj-autoindex/Cargo.toml` (modified, +17/-0)
```diff
@@ -76,6 +76,12 @@ hmac = "0.12"
 # no new native build; here it is only a direct dependency of the corpus-pack
 # publish/verify path.
 ring.workspace = true
+# `--ca-cert` pinning (`esclient::with_node_tls_policy`): a custom server
+# certificate verifier handed to reqwest via `use_preconfigured_tls`, which
+# downcasts to the rustls 0.23 `ClientConfig` reqwest itself links. Same
+# version and feature set as xerj-sources (ring provider, no aws-lc-rs), so
+# this adds no new package to the tree.
+rustls = { version = "0.23", default-features = false, features = ["ring", "std", "tls12", "logging"] }
 
 
 # --- AST code extraction (tree-sitter). Grammars expose a tree-sitter-language
@@ -193,3 +199,14 @@ tokio = { workspace = true }
 
 [dev-dependencies]
 base64 = "0.23.1"
+# TLS regression test: a self-signed server the clients must accept only on
+# loopback. Both are already in the workspace lockfile (rcgen as a workspace
+# dep, tokio-rustls via reqwest/axum-server), so this adds no new package to
+# the tree. Default features are off on purpose: tokio-rustls defaults to the
+# aws-lc-rs provider, the C/asm backend this workspace keeps out of the
+# cross-compile matrix; `ring` is the provider the rest of the tree already
+# uses. The test reaches rustls through tokio-rustls' re-export
+# (`tokio_rustls::rustls`) rather than a direct dep, so no default-features
+# handling is involved at all.
+rcgen = { workspace = true }
+tokio-rustls = { version = "0.26", default-features = false, features = ["logging", "ring", "tls12"] }
```

---

### Incident Patch 2: `5c9bdfd1` (2026-11-29)
**Commit Message**: fix(autoindex): bound YAML node expansion before materialising Value (#3159)

* fix(autoindex): bound YAML node expansion before materialising Value

Motivation: parses_as_yaml_stream materialised untrusted YAML into
serde_yaml::Value with no node or alias budget, so a 7,351 byte alias
bomb expands to 17.85 GiB RSS (issue #3157, vendor red-team transcript
finding B1). The sniff tier runs on every crawled file before any size
gate, so a handful of such files OOM-kills the indexer.

Root cause: serde_yaml 0.9.34 materialises every alias as a full deep
copy (jump replays the anchored event subtree into a fresh Value), and
its only guards are nesting depth 128 and jumpcount above 100 times the
event count. The jump guard bounds alias jumps, not expanded nodes: each
jump replays a whole anchored subtree.

Fix: a new yaml_budget module counts expanded nodes with a visitor that
aborts past 100,000 nodes, before any Value is built. Aliases count as
the nodes they expand to, because serde_yaml replays anchored events
through the visitor on every reference. Each call site treats an
over-budget stream the way it already treats a parse error: not YAML in
the sniffer, junk-filed in the YAML and

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -1099,6 +1099,7 @@ The model, its bundle and its serve rule are those of rc.102.
   setting above it does not raise that cap. `_async_search`,
   `_search/template` and `_msearch/template` do not read the setting yet.
 - The CSV extractor now caps one record at 16 MiB of decoded bytes (issue [#3201](https://github.com/xerj-org/xerj/issues/3201)). A quoted field may span newlines, so a single record could previously be as large as the whole input stream: the parser buffered it all before returning it. An oversize record is now counted as junk and extraction stops there, with the records before it still indexed; an oversize header row junks the file instead of failing it, so one hostile file cannot abort the whole autoindex run.
+- A YAML alias bomb no longer OOMs autoindex: YAML parsed from untrusted files is now counted against a node budget that scales with the input (at least 100,000 expanded nodes, or one node per two input bytes) before any `Value` is materialised, and an over-budget stream is junk-filed instead of expanding. A 7,351 byte input that expanded to 17.85 GiB RSS is now rejected, while a large ordinary record file (20k items, about 1 MB) still extracts. (issue [#3157](https://github.com/xerj-org/xerj/issues/3157))
 - The SQL dump, XML, log and plain-text extractors now cap per-unit allocations (issue [#3211](https://github.com/xerj-org/xerj/issues/3211)). One tuple with more values than the 512-field per-record cap keeps only the first 512, and one quoted SQL string value is truncated at the 1 MiB head cap; XML elements nested past 128 deep have their subtree skipped instead of growing record keys quadratically; log `key=value` lifting stops at the 512-field cap; plain-text lines stored in the chunk window are truncated to the 8 KiB chunk cap, so the window can no longer reach 640 MiB. In every case the rest of the file still extracts.
 - `xerj brain` no longer reports "nothing indexable" when the brain meta document is absent or predates `nodes_index`: an unanswerable live-node count is now reported as unverified instead of being read as zero, while a confirmed zero still takes the empty-corpus exit. (issue [#3077](https://github.com/xerj-org/xerj/issues/3077))
 - Autoindex clients no longer accept any TLS certificate on non-loopback node URLs: the certificate bypass now applies only to loopback nodes, which mint a self-signed certificate on first start, and a non-loopback node must present a certificate the system roots trust. Before this, the bulk client sent the admin API key over a connection that accepted any certificate, so a man in the middle on a non-loopback node URL could read the key and every indexed document. This covers every autoindex-family node client (index, map, status, remove, `xerj search`, `status`, `def`, `eval`, `gain`, `memory`, `budget`, `xc`, feedback and the catalog side reads), so a non-loopback node that serves the self-signed certificate it minted on first start now needs `XERJ_CA_CERT=<file>` (or `--ca-cert <file>` on `autoindex` index, map, status and remove). The node presenting exactly that certificate is accepted at any address; any other certificate must chain to it and be valid for the URL's host, so passing an organisation CA does not let other holders of its certificates impersonate the node. (issue [#3195](https://github.com/xerj-org/xerj/issues/3195))
```

**File**: `engine/crates/xerj-autoindex/src/extract/txt.rs` (modified, +25/-4)
```diff
@@ -139,6 +139,17 @@ fn split_frontmatter(text: &str) -> Option<(Option<String>, &str)> {
 /// prose between two `---` rules is not frontmatter.
 fn frontmatter(text: &str) -> Option<(serde_yaml::Mapping, &str)> {
     let (block, rest) = frontmatter_block(text)?;
+    // #3157: an over-budget block is not frontmatter, same as a block
+    // strict YAML refuses.
+    if matches!(
+        crate::yaml_budget::check_yaml_node_budget(
+            block,
+            crate::yaml_budget::yaml_node_budget(block)
+        ),
+        crate::yaml_budget::YamlBudgetOutcome::OverBudget
+    ) {
+        return None;
+    }
     let serde_yaml::Value::Mapping(map) = serde_yaml::from_str(block).ok()? else {
         return None;
     };
@@ -268,13 +279,23 @@ impl SkillCard {
 fn skill_card(text: &str) -> Option<SkillCard> {
     let text = text.strip_prefix('\u{feff}').unwrap_or(text);
     let (block, _) = frontmatter_block(text)?;
-    let card = match serde_yaml::from_str(block) {
-        Ok(serde_yaml::Value::Mapping(map)) => SkillCard {
+    // #3157: an over-budget block is treated exactly like one strict YAML
+    // refuses, so the two keys are read from their own lines.
+    let over_budget = matches!(
+        crate::yaml_budget::check_yaml_node_budget(
+            block,
+            crate::yaml_budget::yaml_node_budget(block)
+        ),
+        crate::yaml_budget::YamlBudgetOutcome::OverBudget
+    );
+    let parsed = (!over_budget).then(|| serde_yaml::from_str(block));
+    let card = match parsed {
+        Some(Ok(serde_yaml::Value::Mapping(map))) => SkillCard {
             name: frontmatter_line(&map, "name"),
             description: frontmatter_line(&map, "description"),
         },
-        Ok(_) => return None,
-        Err(_) => SkillCard {
+        Some(Ok(_)) => return None,
+        _ => SkillCard {
             name: loose_line(block, "name"),
             description: loose_line(block, "description"),
         },
```

**File**: `engine/crates/xerj-autoindex/src/extract/unity.rs` (modified, +25/-0)
```diff
@@ -161,6 +161,19 @@ fn emit_doc(
     sink: Sink,
 ) -> bool {
     let text = String::from_utf8_lossy(body);
+    // #3157: an over-budget body is junk, same as one that does not parse.
+    if matches!(
+        crate::yaml_budget::check_yaml_node_budget(
+            &text,
+            crate::yaml_budget::yaml_node_budget(&text)
+        ),
+        crate::yaml_budget::YamlBudgetOutcome::OverBudget
+    ) {
+        if !truncated_by_sampling {
+            stats.junk += 1;
+        }
+        return true;
+    }
     let parsed: serde_yaml::Value = match serde_yaml::from_str(&text) {
         Ok(v) => v,
         Err(_) => {
@@ -277,6 +290,18 @@ pub fn extract_meta(path: &Path, gzip: bool, sink: Sink) -> Result<ExtractStats>
     };
     let (text, _) = crate::sniff::decode_text(&bytes);
     let text = text.trim_start_matches('\u{feff}');
+    // #3157: an over-budget .meta file is junk, same as one that does not
+    // parse.
+    if matches!(
+        crate::yaml_budget::check_yaml_node_budget(
+            text,
+            crate::yaml_budget::yaml_node_budget(text)
+        ),
+        crate::yaml_budget::YamlBudgetOutcome::OverBudget
+    ) {
+        stats.junk += 1;
+        return Ok(stats);
+    }
     let parsed: serde_yaml::Value = match serde_yaml::from_str(text) {
         Ok(v) => v,
         Err(_) => {
```

**File**: `engine/crates/xerj-autoindex/src/extract/yaml_x.rs` (modified, +59/-0)
```diff
@@ -15,6 +15,19 @@ pub fn extract(path: &Path, gzip: bool, sink: Sink) -> Result<ExtractStats> {
         return Ok(stats);
     };
     let (text, _) = crate::sniff::decode_text(&bytes);
+    // #3157: an over-budget stream is junk-filed whole, before any `Value`
+    // is built. A stream that does not parse keeps the per-document path
+    // below, so the good documents before a bad one still extract.
+    if matches!(
+        crate::yaml_budget::check_yaml_node_budget(
+            &text,
+            crate::yaml_budget::yaml_node_budget(&text)
+        ),
+        crate::yaml_budget::YamlBudgetOutcome::OverBudget
+    ) {
+        stats.junk += 1;
+        return Ok(stats);
+    }
     let mut any = false;
     for (d, de) in serde_yaml::Deserializer::from_str(&text).enumerate() {
         let yv: serde_yaml::Value = match serde_yaml::Value::deserialize(de) {
@@ -125,4 +138,50 @@ mod tests {
         assert_eq!(stats.records, 2);
         assert_eq!(stats.junk, 0);
     }
+
+    /// #3157: the alias-bomb shape must be junk-filed, never materialised.
+    /// Before the node-budget gate this test OOM-killed the runner (7,351
+    /// bytes expanding to 17.85 GiB RSS through `Value::deserialize`).
+    #[test]
+    fn yaml_alias_bomb_is_junked_not_materialised() {
+        let mut s = String::from("---\nt: t\n---\n");
+        for _ in 0..12 {
+            s.push_str("# c\n");
+        }
+        s.push_str("a0: &a0 [");
+        s.push_str(&vec!["lol"; 1000].join(","));
+        s.push_str("]\n");
+        for i in 1..=8usize {
+            s.push_str(&format!("a{i}: &a{i} ["));
+            s.push_str(&vec![format!("*a{}", i - 1); 100].join(","));
+            s.push_str("]\n");
+        }
+        assert_eq!(s.len(), 7351, "fixture must match the reported repro size");
+        let (stats, n) = extract_str(&s);
+        assert_eq!(n, 0, "an alias bomb must not fabricate records");
+        assert!(stats.junk >= 1, "the over-budget stream is junk-filed");
+    }
+
+    /// Review follow-up on #3159: a large ordinary record file must still
+    /// extract. 20k list items with 4 fields each (about 1 MB, roughly
+    /// 180k nodes) was junked whole by the flat 100,000 node budget; the
+    /// budget now scales with the input, so all 20,000 records extract.
+    #[test]
+    fn large_ordinary_record_file_still_extracts() {
+        let mut s = String::with_capacity(1_150_000);
+        for i in 0..20_000usize {
+            s.push_str(&format!(
+                "- id: {i}\n  name: item{i}\n  flag: true\n  score: 1.5\n"
+            ));
+        }
+        assert!(
+            (1_000_000..1_500_000).contains(&s.len()),
+            "fixture must be about 1 MB, got {} bytes",
+            s.len()
+        );
+        let (stats, n) = extract_str(&s);
+        assert_eq!(n, 20_000, "all 20,000 records must extract");
+        assert_eq!(stats.records, 20_000);
+        assert_eq!(stats.junk, 0, "a large ordinary file must not be junked");
+    }
 }
```

**File**: `engine/crates/xerj-autoindex/src/lib.rs` (modified, +1/-0)
```diff
@@ -82,6 +82,7 @@ pub mod walk;
 pub mod watch;
 pub mod worktree;
 pub mod xc;
+pub mod yaml_budget;
 pub mod zero_hits;
 
 use anyhow::{Context, Result};
```

**File**: `engine/crates/xerj-autoindex/src/sniff.rs` (modified, +56/-0)
```diff
@@ -2462,6 +2462,20 @@ fn markdown_signature(nonblank: &[&str]) -> bool {
 /// consecutive paragraphs does.
 fn parses_as_yaml_stream(text: &str) -> bool {
     use serde::Deserialize as _;
+    // #3157: count expanded nodes first. `Value` materialises every alias
+    // as a deep copy, so an alias bomb expands past any memory the process
+    // has; the budget aborts the count long before that. An over-budget
+    // stream is not YAML. An unparseable stream keeps the existing path
+    // below, which returns false on the first error.
+    if matches!(
+        crate::yaml_budget::check_yaml_node_budget(
+            text,
+            crate::yaml_budget::yaml_node_budget(text)
+        ),
+        crate::yaml_budget::YamlBudgetOutcome::OverBudget
+    ) {
+        return false;
+    }
     let mut structured = 0usize;
     for de in serde_yaml::Deserializer::from_str(text) {
         match serde_yaml::Value::deserialize(de) {
@@ -5286,6 +5300,48 @@ mod text_family_tests {
         );
     }
 
+    /// The alias-bomb shape from #3157: 9 anchors, `a0` a flow sequence of
+    /// 1000 plain scalars, each later anchor 100 references to the previous
+    /// one, 12 comment lines so the frontmatter gate passes. 7,351 bytes,
+    /// expanding to 17.85 GiB RSS through the unguarded `Value` parse.
+    fn yaml_alias_bomb() -> String {
+        let mut s = String::from("---\nt: t\n---\n");
+        for _ in 0..12 {
+            s.push_str("# c\n");
+        }
+        s.push_str("a0: &a0 [");
+        s.push_str(&vec!["lol"; 1000].join(","));
+        s.push_str("]\n");
+        for i in 1..=8usize {
+            s.push_str(&format!("a{i}: &a{i} ["));
+            s.push_str(&vec![format!("*a{}", i - 1); 100].join(","));
+            s.push_str("]\n");
+        }
+        s
+    }
+
+    /// #3157: an alias bomb must not be called YAML, and must not be
+    /// materialised. Before the node-budget gate this test OOM-killed the
+    /// runner (7,351 bytes expanding to 17.85 GiB RSS).
+    #[test]
+    fn yaml_alias_bomb_is_not_yaml() {
+        let bomb = yaml_alias_bomb();
+        assert_eq!(
+            bomb.len(),
+            7351,
+            "fixture must match the reported repro size"
+        );
+        assert!(
+            !parses_as_yaml_stream(&bomb),
+            "an alias bomb must fail the parse tier, not expand into a Value (#3157)"
+        );
+        assert_ne!(
+            classify_full(&bomb),
+            Family::Yaml,
+            "an alias bomb must fail closed to text, never reach the YAML extractor (#3157)"
+        );
+    }
+
     /// #587 (item 3): the lookahead required `body.len() >= 2`, so a
     /// frontmatter file whose body is a single non-blank line still went to
     /// the YAML extractor, which keeps the frontmatter mapping and discards
```

**File**: `engine/crates/xerj-autoindex/src/yaml_budget.rs` (added, +562/-0)
```diff
@@ -0,0 +1,562 @@
+//! A node budget for YAML parsed from untrusted files.
+//!
+//! `serde_yaml::Value` materialises every alias as a full deep copy, and
+//! the only guards serde_yaml 0.9.34 ships are nesting depth 128 and a
+//! jump count of 100 times the event count. The jump guard bounds alias
+//! jumps, not expanded nodes: each jump replays a whole anchored subtree,
+//! so a 7,351 byte alias bomb expands to 17.85 GiB RSS (#3157). Count the
+//! expanded nodes with a visitor that aborts past a budget, before any
+//! `Value` is built, and treat an over-budget stream the way each call
+//! site already treats a parse error. The budget scales with the input
+//! size (see [`yaml_node_budget`]): a large ordinary file gets headroom,
+//! a small input that expands hugely does not. Node count alone does not
+//! bound memory (a few aliases of one long string are few nodes but many
+//! owned copies), so scalar, key and tag bytes are charged against a
+//! byte budget that also scales with the input (see
+//! [`yaml_scalar_byte_budget`]).
+
+use serde::de::{DeserializeSeed, EnumAccess, MapAccess, SeqAccess, VariantAccess, Visitor};
+use std::cell::Cell;
+use std::fmt;
+use std::rc::Rc;
+
+/// Floor for the node budget: the smallest budget any stream gets, so a
+/// small input that expands hugely is still rejected at the same place.
+/// A 7,351 byte alias bomb expands past this long before the counting
+/// visitor has done any real work, and the count aborts before any
+/// `Value` is built.
+pub const YAML_NODE_BUDGET: usize = 100_000;
+
+/// One expanded node per this many input bytes. Ordinary YAML carries at
+/// most about one node per 2 bytes (a node needs at least a key or scalar
+/// plus its punctuation, and the record-style files the extractor sees
+/// run closer to one node per 5 bytes), so a stream that needs more nodes
+/// than half its bytes is almost always expanding aliases. A few legal
+/// but unusual shapes are denser: a flow mapping of bare keys with
+/// implicit null values (`{a,b,c}` is 7 bytes and 7 nodes) or a local
+/// tag on every scalar (`!t 0,` is 5 bytes and 3 nodes). Past the floor
+/// such a file is junked like a bomb; that is a deliberate trade-off.
+/// Kept as a divisor so the budget stays in integer arithmetic.
+const YAML_NODE_BUDGET_BYTES_PER_NODE: usize = 2;
+
+/// Nodes added on top of the per-byte share, so a stream exactly at the
+/// one-node-per-two-bytes density still fits: its enclosing collection
+/// and document nodes come on top of the per-scalar share, and the
+/// integer division rounds down. `[0,1,...]` with n elements and no
+/// trailing newline is 2n+1 bytes and n+1 nodes, one more than len/2.
+const YAML_NODE_BUDGET_SLACK: usize = 64;
+
+/// Budget for one stream of `text`: the floor, or one node per
+/// [`YAML_NODE_BUDGET_BYTES_PER_NODE`] input bytes plus
+/// [`YAML_NODE_BUDGET_SLACK`], whichever is larger.
+/// A large but ordinary file scales up with its size instead of being
+/// junked whole: 20k list items with 4 fields each (about 1 MB, roughly
+/// 180k nodes) gets a budget of about 500k, while the 7,351 byte alias
+/// bomb still gets the 100,000 floor and is rejected.
+///
+/// The trade-off is explicit: the largest YAML the extractor reads
+/// (16 MiB) now budgets about 8.4M nodes, so a file that genuinely holds
+/// that many nodes may transiently materialise roughly 400 MB to 1.3 GB
+/// (50 to 150 bytes per `Value` node) instead of the 10 to 20 MB the flat
+/// budget capped. What the scaling still stops is the bomb shape: a large
+/// expansion from a small input, which is what an alias bomb is.
+pub fn yaml_node_budget(text: &str) -> usize {
+    YAML_NODE_BUDGET.max(text.len() / YAML_NODE_BUDGET_BYTES_PER_NODE + YAML_NODE_BUDGET_SLACK)
+}
+
+/// Floor for the scalar byte budget (see [`yaml_scalar_byte_budget`]).
+pub const YAML_SCALAR_BYTE_BUDGET: usize = 4 << 20;
+
+/// Materialised scalar bytes allowed per input byte. Without aliases a
+/// scalar's decoded text is never much longer than its source: escapes
+/// shrink or grow from 2 to at most 3 bytes (`\L` is U+2028). 4x leaves
+/// headroom; what can multiply materialised bytes is replay, by alias
+/// copies or by a `%TAG` handle resolving to a long local prefix on every
+/// use, and both are charged here.
+const YAML_SCALAR_BYTES_PER_INPUT_BYTE: usize = 4;
+
+/// Scalar byte budget for one stream of `text`: the floor, or
+/// [`YAML_SCALAR_BYTES_PER_INPUT_BYTE`] per input byte, whichever is
+/// larger. The node budget alone does not bound memory: one long anchored
+/// scalar referenced through a few hundred aliases is a few thousand nodes
+/// but as many owned `String` copies of the scalar once materialised, so a
+/// 104 KB input could need about 4 GB. Every string a scalar, key or tag
+/// materialises is charged here by its length.
+pub fn yaml_scalar_byte_budget(text: &str) -> usize {
+    YAML_SCALAR_BYTE_BUDGET.max(text.len().saturating_mul(YAML_SCALAR_BY
```

---

### Incident Patch 3: `95751de9` (2026-11-29)
**Commit Message**: fix(engine): honour per-field analyzer on text fields (#3308) (#3316)

* fix(engine): honour per-field analyzer on text fields (#3308)

A per-field `analyzer` on a text field was accepted, echoed back by
`_mapping`, and never applied: `build_fts_field_configs` gave every Text
field the index default or standard, and the memtable ignored it too.
Unknown analyzer names were accepted silently at mapping time.

Honour the field's declared analyzer (then index default, then standard)
in the memtable, at flush, at merge, in segment query projection, and in
the stored-doc scan. The effective per-field analyzer for segment paths is
decided once at open/create/mapping change and recorded in
`analysis-binding.json`; a pre-fix index whose segments predate the
declaration keeps the index default until reindex. Unknown analyzer names
are rejected at mapping time with a 400 (`mapper_parsing_exception`).
Also registers the missing builtin `stop` analyzer, which the ES-YAML
suite already declares.

Tests watched fail on unmodified main and pass with the fix:
`per_field_english_analyzer_survives_flush`,
`per_field_unknown_analyzer_rejected_at_create`,
`per_field_unknown_analyzer_rejected_on_put_map

**File**: `docs/ZERO_TOKEN_DIRECTION.md` (modified, +5/-1)
```diff
@@ -280,7 +280,11 @@ The descriptions below are the defects as found and measured.
   is accepted. At the time, this is why stemming could not be turned on. Fixed
   by PR [#991](https://github.com/xerj-org/xerj/pull/991): the declared
   default analyzer is honoured at flush, at segment query and at merge, and
-  stemming can be turned on. As of #1059 `xerj autoindex` turns it on by
+  stemming can be turned on. The per-field half was fixed separately by the
+  PR for [#3308](https://github.com/xerj-org/xerj/issues/3308): a text
+  field's own `analyzer` is honoured in the memtable, at flush, at merge,
+  in segment query projection and in the stored-doc scan, and an unknown
+  analyzer name is rejected at mapping time with a 400. As of #1059 `xerj autoindex` turns it on by
   default: every dataset index it CREATES for profiler-marked semantic prose
   (the measured `word_ratio`/`mean_tokens` election) declares the built-in
   Snowball `stemmer` analyzer as `analysis.analyzer.default`; indexes created
```

**File**: `engine/crates/xerj-api/src/es_compat.rs` (modified, +289/-0)
```diff
@@ -2551,6 +2551,194 @@ mod runtime_field_type_tests {
         );
     }
 
+    // #3308: an unknown per-field analyzer is refused at mapping time
+    // with a 400, not accepted and silently ignored.
+    #[tokio::test]
+    async fn create_index_rejects_unknown_per_field_analyzer_over_http() {
+        let router = crate::router::build_es_compat_router(test_state());
+        let response = router
+            .oneshot(
+                Request::put("/pf-unknown-analyzer")
+                    .header("content-type", "application/json")
+                    .body(Body::from(
+                        json!({"mappings": {"properties": {
+                            "title": {"type": "text", "analyzer": "nope"}
+                        }}})
+                        .to_string(),
+                    ))
+                    .expect("request"),
+            )
+            .await
+            .expect("create response");
+        let status = response.status();
+        let bytes = to_bytes(response.into_body(), usize::MAX)
+            .await
+            .expect("response bytes");
+        let body: Value = serde_json::from_slice(&bytes).unwrap_or(Value::Null);
+        assert_eq!(
+            status,
+            StatusCode::BAD_REQUEST,
+            "unknown per-field analyzer is rejected at mapping time; got {status} {body}"
+        );
+        assert_eq!(body["error"]["type"], "mapper_parsing_exception", "{body}");
+        assert!(
+            body["error"]["reason"]
+                .as_str()
+                .unwrap_or("")
+                .contains("unknown analyzer [nope]"),
+            "{body}"
+        );
+    }
+
+    async fn send_json(
+        router: &axum::Router,
+        method: &str,
+        path: &str,
+        body: Value,
+    ) -> (StatusCode, Value) {
+        let response = router
+            .clone()
+            .oneshot(
+                Request::builder()
+                    .method(method)
+                    .uri(path)
+                    .header("content-type", "application/json")
+                    .body(Body::from(body.to_string()))
+                    .expect("request"),
+            )
+            .await
+            .expect("response");
+        let status = response.status();
+        let bytes = to_bytes(response.into_body(), usize::MAX)
+            .await
+            .expect("response bytes");
+        (
+            status,
+            serde_json::from_slice(&bytes).unwrap_or(Value::Null),
+        )
+    }
+
+    // #3316 review: adding or changing `analyzer` on an EXISTING text field
+    // through `PUT _mapping` was answered 200, echoed by `GET _mapping`, and
+    // never applied (the handler skips existing fields). ES refuses it with
+    // 400; resending the current value stays a no-op.
+    #[tokio::test]
+    async fn put_mapping_refuses_analyzer_change_on_existing_field() {
+        let router = crate::router::build_es_compat_router(test_state());
+        let (status, body) = send_json(
+            &router,
+            "PUT",
+            "/pf-analyzer-change",
+            json!({"mappings": {"properties": {"title": {"type": "text"}}}}),
+        )
+        .await;
+        assert_eq!(status, StatusCode::OK, "{body}");
+        let (status, body) = send_json(
+            &router,
+            "PUT",
+            "/pf-analyzer-change/_mapping",
+            json!({"properties": {"title": {"type": "text", "analyzer": "english"}}}),
+        )
+        .await;
+        assert_eq!(
+            status,
+            StatusCode::BAD_REQUEST,
+            "changing an existing field's analyzer must be refused; got {status} {body}"
+        );
+        assert!(
+            body["error"]["reason"]
+                .as_str()
+                .unwrap_or("")
+                .contains("Cannot update parameter [analyzer] from [default] to [english]"),
+            "{body}"
+        );
+        let (status, body) =
+            send_json(&router, "GET", "/pf-analyzer-change/_mapping", Value::Null).await;
+        assert_eq!(status, StatusCode::OK, "{body}");
+        assert!(
+            body["pf-analyzer-change"]["mappings"]["properties"]["title"]
+                .get("analyzer")
+                .is_none(),
+            "the refused analyzer must not be echoed by GET _mapping: {body}"
+        );
+        // Resending the field unchanged is still accepted.
+        let (status, body) = send_json(
+            &router,
+            "PUT",
+            "/pf-analyzer-change/_mapping",
+            json!({"properties": {"title": {"type": "text"}}}),
+        )
+        .await;
+        assert_eq!(status, StatusCode::OK, "{body}");
+    }
+
+    // #3316 round-2 review: an index created before #3308 has
+    // `options.analyzer == None` in its persisted schema while its stored
+    // `es_mapping.json` (what GET _mapping returns) still says `english`.
+    // Clients that sync their mapping at startup (elasticsearch-dsl
+    // `Index.save()`, Sprin
```

**File**: `engine/crates/xerj-api/tests/cluster_metadata_replicates.rs` (modified, +50/-0)
```diff
@@ -476,6 +476,56 @@ async fn index_metadata_propagates_and_a_new_leader_still_commits() {
     }
 }
 
+/// #3316 review: an unknown per-field analyzer in `PUT _mapping` was
+/// checked only by `Index::add_fields`, which in cluster mode runs when each
+/// member APPLIES the already-committed mapping command. The client got a
+/// 500 internal error instead of the 400 `mapper_parsing_exception`, and the
+/// failing command stayed in the log. The handler's plan phase must refuse
+/// it before anything is proposed.
+#[tokio::test(flavor = "multi_thread", worker_threads = 4)]
+async fn put_mapping_with_an_unknown_analyzer_is_a_400_before_it_is_proposed() {
+    let members = ring(true).await;
+    let dead = [false, false, false];
+    let leader = wait_leader(&members, &dead).await;
+    let follower = (0..3).find(|i| *i != leader).expect("a follower");
+    let (status, body) = put_json(
+        &members[follower].app,
+        "/pf_unknown",
+        json!({ "mappings": { "properties": { "title": { "type": "text" } } } }),
+    )
+    .await;
+    assert!(status.is_success(), "create: {status} {body}");
+    for member in &members {
+        wait_status(&members, member, "/pf_unknown", StatusCode::OK).await;
+    }
+    let (status, body) = put_json(
+        &members[follower].app,
+        "/pf_unknown/_mapping",
+        json!({ "properties": { "body": { "type": "text", "analyzer": "nope" } } }),
+    )
+    .await;
+    assert_eq!(
+        status,
+        StatusCode::BAD_REQUEST,
+        "unknown analyzer must be refused with 400: {body}"
+    );
+    assert_eq!(body["error"]["type"], "mapper_parsing_exception", "{body}");
+    assert!(
+        body.to_string().contains("unknown analyzer [nope]"),
+        "{body}"
+    );
+    for member in &members {
+        let (_, mapping) = get(&member.app, "/pf_unknown/_mapping").await;
+        assert!(
+            !mapping.to_string().contains("nope"),
+            "the refused field must not reach any member: {mapping}"
+        );
+    }
+    for member in &members {
+        let _ = member.shutdown.send(true);
+    }
+}
+
 #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
 async fn a_ring_with_no_leader_does_not_create_the_index() {
     let members = ring(false).await;
```

**File**: `engine/crates/xerj-engine/examples/alloc_count.rs` (modified, +1/-2)
```diff
@@ -49,7 +49,6 @@ fn main() {
     // Build inputs OUTSIDE the measured region: parse + analyze every doc,
     // and synthesize turbo-style auto ids (20-char, like the bulk path).
     let reg = AnalyzerRegistry::default();
-    let analyzer = reg.get_analyzer("standard").unwrap();
     let schema = Schema::default();
     type DocInput = (
         String,
@@ -60,7 +59,7 @@ fn main() {
     for i in 0..n_docs {
         let line = &raw[i % raw.len()];
         let v: Value = serde_json::from_str(line).unwrap();
-        let analyzed = analyze_doc(&v, &schema, &analyzer);
+        let analyzed = analyze_doc(&v, &schema, &reg);
         // Auto-id shape: 20 base62-ish chars, unique per doc.
         let id = format!("{:020x}", 0xdead_0000_0000u64 + i as u64);
         inputs.push((id, Arc::new(v), analyzed));
```

**File**: `engine/crates/xerj-engine/src/filter_should_fast_path_tests.rs` (modified, +1/-1)
```diff
@@ -426,7 +426,7 @@ fn filter_range_beside_should_projects_3518() {
             &text,
             &exact,
             &exact,
-            SegmentAnalyzerBinding::Standard,
+            SegmentAnalyzerBinding::Standard(&EMPTY_FIELD_ANALYZERS),
             None,
             DateDocs::Probe(&fields),
         )
```

**File**: `engine/crates/xerj-engine/src/index.rs` (modified, +1072/-158)
```diff
@@ -12629,6 +12629,24 @@ pub struct Index {
     /// (pre-existing, split) behaviour rather than silently changing how
     /// its unflushed documents match.
     segment_default_analyzer_honored: bool,
+    /// #3308: the analyzer name the SEGMENT paths use for each text field
+    /// that declares a per-field analyzer, decided per field at open (or
+    /// create, or mapping change) and stable for the life of the index.
+    /// A field is present here only when its mapping declares an analyzer;
+    /// the value is the declared name when the index's segments were
+    /// written with it, else the index text analyzer
+    /// ([`Self::segment_text_analyzer`]), the same conservative posture
+    /// #937 took for the index default: a pre-fix index whose segments
+    /// were written with the index default keeps them, the decision is
+    /// recorded in `analysis-binding.json` so it cannot flip later, and
+    /// reindex is the only repair. The memtable is NOT bound by this map
+    /// (see `analyzer_for_field`): it always honours the declared
+    /// analyzer for unflushed documents.
+    ///
+    /// Guarded by a plain (std) lock: decisions change only on mapping
+    /// updates, and every reader already holds the schema or is on a
+    /// cold path (open / flush / search setup).
+    segment_field_analyzers: std::sync::RwLock<HashMap<String, String>>,
     /// #1092 — which `analysis` spelling built [`Self::registry`]
     /// (`Canonical` for every index this build creates; possibly
     /// `LegacyShorthandOnly` for a pre-#204 index reopened with documents).
@@ -13449,6 +13467,19 @@ impl Index {
             )));
         }
 
+        // #3308: refuse a per-field analyzer the registry cannot resolve,
+        // checked BEFORE the index directory is created so a rejected create
+        // leaves nothing behind. The probe registry is built from the same
+        // settings the real registry below uses.
+        {
+            let probe_registry = build_registry_from_settings(&settings);
+            if let Err(reason) = validate_field_analyzers(&schema.fields, &probe_registry) {
+                return Err(EngineError::Common(
+                    xerj_common::XerjError::invalid_mapping(reason),
+                ));
+            }
+        }
+
         let index_dir = data_dir.join(name.as_str());
         // Defense-in-depth: IndexName::validate rejects '.', '..', separators,
         // and '..' substrings, so join cannot escape data_dir. The debug_assert
@@ -13535,6 +13566,33 @@ impl Index {
         publish_index_meta_objects(&store, &index_dir, name.as_str());
         let registry = Arc::new(build_registry_from_settings(&settings));
 
+        // #3308: a new index honours every declared per-field analyzer
+        // from birth (it is empty: no segments can disagree). Record the
+        // decisions so the first reopen cannot mistake it for a pre-fix
+        // index.
+        let segment_text_analyzer_name: &str = if registry.get_analyzer("default").is_some() {
+            "default"
+        } else {
+            "standard"
+        };
+        let segment_field_analyzers: HashMap<String, String> = managed
+            .schema
+            .fields
+            .iter()
+            .filter(|f| f.field_type == FieldType::Text)
+            .filter_map(|f| {
+                f.options.analyzer.as_deref().map(|declared| {
+                    let effective = if declared == "default" {
+                        segment_text_analyzer_name.to_string()
+                    } else {
+                        declared.to_string()
+                    };
+                    (f.name.clone(), effective)
+                })
+            })
+            .collect();
+        write_analysis_binding_field_analyzers(&index_dir, &segment_field_analyzers);
+
         info!(name = name.as_str(), "index created");
         let has_dates = managed
             .fields()
@@ -13612,6 +13670,7 @@ impl Index {
             query_cache_misses: Arc::new(AtomicU64::new(0)),
             registry,
             segment_default_analyzer_honored: true,
+            segment_field_analyzers: std::sync::RwLock::new(segment_field_analyzers),
             analysis_binding: AnalysisBinding::Canonical,
             data_dir: index_dir,
             flush_doc_threshold,
@@ -13881,6 +13940,29 @@ impl Index {
             &registry,
             segment_doc_count > 0 || store.version_map.live_count() > 0,
         );
+        // #3308: per-field segment analyzers, decided once at open (see
+        // `field_analyzer_bindings_for_open`). The name mirrors
+        // `segment_text_analyzer()` exactly: the method cannot run yet,
+        // no `Index` exists.
+        let segment_text_analyzer_name: &str =
+            if segment_default_analyzer_honored && registry.get_analyzer("default").is_some() {
+                "default"
+            } else {
+                "standard"
+            };
+        let segment_field_analyz
```

**File**: `engine/crates/xerj-engine/src/memtable.rs` (modified, +287/-106)
```diff
@@ -13,7 +13,7 @@ use std::sync::OnceLock;
 use rustc_hash::{FxHashMap, FxHashSet};
 use serde_json::Value;
 use xerj_common::normalizer::KeywordNormalizers;
-use xerj_common::types::{FieldType, Schema};
+use xerj_common::types::{FieldConfig, FieldType, Schema};
 use xerj_compress::field_codec::{FieldAnalyzer, FieldEncoding};
 use xerj_fts::analyzer::{AnalyzerPipeline, AnalyzerRegistry, Token};
 use xerj_fts::bm25::Bm25Scorer;
@@ -1372,8 +1372,8 @@ impl ShardedFtsMemtable {
     /// registry's "default" pipeline when one was configured via index
     /// settings, else "standard".  Every shard shares the same registry
     /// (see `with_registry_and_shards`), so shard 0 is representative.
-    /// Used by the bulk turbo path to pre-analyze docs OUTSIDE the
-    /// shard write locks via [`analyze_doc`].
+    /// Retained for direct callers that need the index-default pipeline
+    /// (the insert and query paths resolve per field instead, #3308).
     pub fn default_analyzer(&self) -> Option<Arc<AnalyzerPipeline>> {
         let g = self.shards[0].read();
         g.active
@@ -1864,26 +1864,56 @@ impl ShardedFtsMemtable {
     pub fn search_text(&self, query: &str, fields: &[&str], limit: usize) -> Vec<MemtableHit> {
         static NO_BOOSTS: std::sync::OnceLock<std::collections::HashMap<String, f32>> =
             std::sync::OnceLock::new();
-        self.search_text_boosted(
+        // Historical contract: the index default (else `standard`) for every
+        // field. Callers that know the schema pass the per-field resolver
+        // through `search_text_boosted` instead.
+        let default_analyzer = |_: &str| {
+            self.shards
+                .iter()
+                .find_map(|s| {
+                    let g = s.read();
+                    g.active
+                        .registry
+                        .get_analyzer("default")
+                        .or_else(|| g.active.registry.get_analyzer("standard"))
+                })
+                .expect("standard analyzer always present")
+        };
+        self.search_text_boosted_inner(
             query,
             fields,
             limit,
+            limit,
             NO_BOOSTS.get_or_init(std::collections::HashMap::new),
+            None,
+            &default_analyzer,
         )
+        .0
     }
 
     /// `search_text` with per-field boost multipliers from the query tree
     /// (ES `boost` on match clauses / `field^N` on multi_match). Fields
     /// absent from the map score with boost 1.0.
+    ///
+    /// #3308: `field_analyzer` resolves the pipeline for one field.
     pub fn search_text_boosted(
         &self,
         query: &str,
         fields: &[&str],
         limit: usize,
         field_boosts: &std::collections::HashMap<String, f32>,
+        field_analyzer: &dyn Fn(&str) -> Arc<AnalyzerPipeline>,
     ) -> Vec<MemtableHit> {
-        self.search_text_boosted_inner(query, fields, limit, limit, field_boosts, None)
-            .0
+        self.search_text_boosted_inner(
+            query,
+            fields,
+            limit,
+            limit,
+            field_boosts,
+            None,
+            field_analyzer,
+        )
+        .0
     }
 
     /// `search_text_boosted` with counting DECOUPLED from materialisation:
@@ -1901,8 +1931,17 @@ impl ShardedFtsMemtable {
         fields: &[&str],
         limit: usize,
         field_boosts: &std::collections::HashMap<String, f32>,
+        field_analyzer: &dyn Fn(&str) -> Arc<AnalyzerPipeline>,
     ) -> (Vec<MemtableHit>, u64) {
-        self.search_text_boosted_inner(query, fields, limit, usize::MAX, field_boosts, None)
+        self.search_text_boosted_inner(
+            query,
+            fields,
+            limit,
+            usize::MAX,
+            field_boosts,
+            None,
+            field_analyzer,
+        )
     }
 
     /// `search_text_boosted_with_total` scored against INDEX-WIDE BM25
@@ -1924,8 +1963,17 @@ impl ShardedFtsMemtable {
         limit: usize,
         field_boosts: &std::collections::HashMap<String, f32>,
         stats: Option<&xerj_fts::CollectionStats>,
+        field_analyzer: &dyn Fn(&str) -> Arc<AnalyzerPipeline>,
     ) -> (Vec<MemtableHit>, u64) {
-        self.search_text_boosted_inner(query, fields, limit, usize::MAX, field_boosts, stats)
+        self.search_text_boosted_inner(
+            query,
+            fields,
+            limit,
+            usize::MAX,
+            field_boosts,
+            stats,
+            field_analyzer,
+        )
     }
 
     /// `dis_max` over single-field text subs, each scored through the SAME
@@ -1944,8 +1992,16 @@ impl ShardedFtsMemtable {
         tie_breaker: f32,
         limit: usize,
         stats: Option<&xerj_fts::CollectionStats>,
+        field_analyzer: &dyn Fn(&str) -> Arc<AnalyzerPipeline>,
     ) -> (Vec<MemtableHit>, u64) {
-        self.search_dis_max_gated_with_total_using(subs, tie_breaker, limit, stats, &|_, _| true)
+      
```

**File**: `engine/crates/xerj-engine/tests/analyze_reservation_matches_usage.rs` (modified, +1/-2)
```diff
@@ -128,7 +128,6 @@ fn packed_vector_doc(rng: &mut Rng) -> String {
 /// way the raw bulk path holds them.
 fn measured_peak(docs: &[String]) -> u64 {
     let registry = AnalyzerRegistry::default();
-    let analyzer = registry.get_analyzer("standard").unwrap();
     let schema = Schema::default();
     let base = LIVE.load(Ordering::Relaxed);
     PEAK.store(base, Ordering::Relaxed);
@@ -138,7 +137,7 @@ fn measured_peak(docs: &[String]) -> u64 {
         .collect();
     let analyzed: Vec<_> = parsed
         .iter()
-        .map(|v| analyze_doc(v, &schema, &analyzer))
+        .map(|v| analyze_doc(v, &schema, &registry))
         .collect();
     let peak = (PEAK.load(Ordering::Relaxed) - base).max(0) as u64;
     drop(analyzed);
```

#### Recent Merged Pull Requests:
- **PR #3775** (2026-11-29): hub: author-approved contribution candidates (14511 repos) (@xerj-team)
- **PR #3773** (2026-11-29): hub: author-approved contribution candidates (14511 repos) (@xerj-team)
- **PR #3771** (2026-11-29): hub: author-approved contribution candidates (14511 repos) (@xerj-team)
- **PR #3769** (2026-11-29): hub: author-approved contribution candidates (14508 repos) (@xerj-team)
- **PR #3766** (closed): feat(cluster): promote an in-sync replica when a primary's node goes silent (#3760) (@drk-ram)
- **PR #3765** (2026-11-29): hub: author-approved contribution candidates (14509 repos) (@xerj-team)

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

## X. autoindex): verify TLS certificates on non-loopback node URLs

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xerj-org/xerj. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5808574a`: autoindex): verify TLS certificates on non-loopback node URLs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Autoindex clients no longer accept any TLS certificate on non-loopback node URLs: the certificate bypass now applies only to loopback nodes, which mint a self-signed certificate on first start, and a non-loopback node must present a certificate the system roots trust. Before this, the bulk client sent the admin API key over a connection that accepted any certificate, so a man in the middle on a non-loopback node URL could read the key and every indexed document. This covers every autoindex-family node client (index, map, status, remove, `xerj search`, `status`, `def`, `eval`, `gain`, `memory`, `budget`, `xc`, feedback and the catalog side reads), so a non-loopback node that serves the self-signed certificate it minted on first start now needs `XERJ_CA_CERT=<file>` (or `--ca-cert <file>` on `autoindex` index, map, status and remove). The node presenting exactly that certificate is accepted at any address; any other certificate must chain to it and be valid for the URL's host, so passing an organisation CA does not let other holders of its certificates impersonate the node. (issue [#3195](https://github.com/xerj-org/xerj/issues/3195))
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5808574a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
