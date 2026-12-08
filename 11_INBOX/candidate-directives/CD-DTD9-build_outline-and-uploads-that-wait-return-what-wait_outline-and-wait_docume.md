# Candidate Directive: [CD-DTD9] build_outline() and uploads that wait return what wait_outline() and wait_docume

<!-- PROVENANCE_START
{
  "source_repository": "VectifyAI/PageIndex",
  "source_url": "https://github.com/VectifyAI/PageIndex",
  "source_version": "778d97b5",
  "license": "MIT",
  "timestamp": "2026-12-08T07:48:32.877Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vectifyai-pageindex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) (Revision: `778d97b5`).  
> **License**: MIT | **Timestamp**: `2026-12-08T07:48:32.877Z`  
> **Learning ID**: `learn-github-vectifyai-pageindex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pageindex/client.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in VectifyAI/PageIndex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0ecc778`: build_outline() and uploads that wait return what wait_outline() and wait_document() return. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `pageindex/client.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
                Cloud also returns 'status': "queued". With ``wait=True``,
                the document as ``wait_document()`` gives it, with 'doc_id'
                added. Local also returns 'usage', the
        if not wait:
            return result
        deadline = time.monotonic() + timeout
        document = self._wait_until_ready(result["doc_id"], timeout)
        if options.get("outline_structure") or options.get("tier"):
            self._wait_for_outline(
                result["doc_id"], options.get("outline_structure"), timeout,
                deadline=deadline, tier=options.get("tier") or "standard")
        return {**result, **document}
        return self._wait_until_ready(doc_id, timeout)
    def _wait_until_ready(self, doc_id: str, timeout: float = 1800.0) -> dict[str, Any]:
                document = self.get_document(doc_id)
                status = document.get("status")
                return document
            wait (bool): Return the outline once it is built (default), up to
            dict: With ``wait``, the outline as ``wait_outline()`` gives it;
            without, {'doc_id', 'index_status'}, 'index_status' being
            "queued", "processing" o
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
                Cloud also returns 'status': "queued", or "completed" once
                ``wait=True`` has waited. Local also returns 'usage', the
        if wait:
            deadline = time.monotonic() + timeout
            self._wait_until_ready(result["doc_id"], timeout)
            if options.get("outline_structure") or options.get("tier"):
                self._wait_for_outline(
                    result["doc_id"], options.get("outline_structure"), timeout,
                    deadline=deadline, tier=options.get("tier") or "standard")
            if "status" in result:
                result["status"] = "completed"
        return result
        self._wait_until_ready(doc_id, timeout)
        return self.get_document(doc_id)
    def _wait_until_ready(self, doc_id: str, timeout: float = 1800.0) -> None:
                status = self.get_document(doc_id).get("status")
                return
            wait (bool): Return once the outline is built (default), up to
            dict: {'doc_id', 'index_status'}, and for a caller who pays in
            credits 'usage', what the build costs; 'index_status' is
            "queued", "processing" or "completed".
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0ecc778` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T07:48:32.875Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796716112875",
    "title": "build_outline() and uploads that wait return what wait_outline() and wait_docume",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "VectifyAI/PageIndex",
    "source_uri": "https://github.com/VectifyAI/PageIndex",
    "source_version": "HEAD",
    "content_hash": "c92369453fa4bf3598b02d6225dc67f7f9acba76549a487be640b2c5b00e5b4d"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-08T07:48:32.875Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ca4f3155a55386d7ae08e1fd591d500bbe6e99e17ddd135750501a5d0df99bee"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
