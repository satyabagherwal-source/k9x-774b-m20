# Candidate Directive: [CD-Y2ES] peer-review blockers — hybrid fusion score direction, IVF backend resolution

<!-- PROVENANCE_START
{
  "source_repository": "StarTrail-org/LEANN",
  "source_url": "https://github.com/StarTrail-org/LEANN",
  "source_version": "2eca0edb",
  "license": "MIT",
  "timestamp": "2026-12-10T04:51:40.852Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-startrail-org-leann",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) (Revision: `2eca0edb`).  
> **License**: MIT | **Timestamp**: `2026-12-10T04:51:40.852Z`  
> **Learning ID**: `learn-github-startrail-org-leann`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/leann-core/src/leann/api.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarTrail-org/LEANN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2089a667`: peer-review blockers — hybrid fusion score direction, IVF backend resolution. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/leann-core/src/leann/api.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
import threading
def _vector_scores_are_distances(backend_name: str, distance_metric: str | None) -> bool:
    """Whether a backend's returned 'distances' are lower-is-better.

    faiss (HNSW/IVF) and DiskANN return raw inner product for the
    inner-product metrics ("mips"/"cosine") — higher is better — but L2
    distance for "l2". flashlib* backends always return kneighbors L2
    distance regardless of the configured metric.
    """
    metric = (distance_metric or "mips").lower()
    return metric == "l2" or backend_name.startswith("flashlib")


        # One shared connection is not safe for concurrent cursors on every
        # sqlite3 build; serialize access so search() stays thread-safe.
        self._lock = threading.Lock()
            # search() is read-only; the connection is shared across threads
            # (concurrent LeannSearcher.search calls), so it must not be
            # bound to the creating thread.
            self._conn = sqlite3.connect(self._db_path, check_same_thread=False)
        with self._lock:
            conn = self._connect()
            conn.executemany(
                "DELETE FROM bm25_passages WHERE id = ?", ((pid,) for pid in remove_ids)

```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
            self._conn = sqlite3.connect(self._db_path)
        conn = self._connect()
        conn.executemany("DELETE FROM bm25_passages WHERE id = ?", ((pid,) for pid in remove_ids))
        conn.executemany(
            "INSERT INTO bm25_passages(id, text) VALUES (?, ?)",
            (
                    d["id"],
                    _CJK_RUN.sub(_fts5_cjk_ngrams, d.get("text", ""))
                    if self._cjk_ngrams
                    else d.get("text", ""),
                )
                for d in documents
            ),
        )
        conn.commit()
        conn = self._connect()
        if self._cjk_ngrams:
            fts5_query = _fts5_cjk_query(query)
        else:
            terms = re.sub(r"[^\w\s]", "", query).lower().split()
            fts5_query = " OR ".join(terms)
        if not fts5_query:
            return []
        rows = conn.execute(
            "SELECT id, -bm25(bm25_passages) AS score "
            "FROM bm25_passages WHERE bm25_passages MATCH ? "
            "ORDER BY score DESC LIMIT ?",
            (fts5_query, top_k),
        ).fetchall()
        if self._conn is not None:
            self._conn.clos
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2089a667` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T04:51:40.850Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796878300850",
    "title": "peer-review blockers — hybrid fusion score direction, IVF backend resolution",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarTrail-org/LEANN",
    "source_uri": "https://github.com/StarTrail-org/LEANN",
    "source_version": "HEAD",
    "content_hash": "40641d7bd297247013c7d6607c2e4921fe1c7f0cb5a762959af5c9a8ef10a752"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (4 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-10T04:51:40.850Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ae165baba7f52271fb1a17c87db57855f901aadf84755c2af8b24adff60fbc4c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
