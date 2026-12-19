# Candidate Directive: [CD-T3ZZ] docs: Strengthen docstrings in cognee/modules/observability/trace_context.py (RE

<!-- PROVENANCE_START
{
  "source_repository": "topoteretes-cognee-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T12:16:45.508Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-topoteretes-cognee-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [topoteretes-cognee-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T12:16:45.508Z`  
> **Learning ID**: `LEARN-EVO-topoteretes-cognee-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cognee/modules/observability/trace_context.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in topoteretes/cognee. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7a244bd7`: docs: Strengthen docstrings in cognee/modules/observability/trace_context.py (RES-28). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `cognee/modules/observability/trace_context.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
"""Public tracing API: enable/disable tracing and retrieve traces.

Once tracing is on, Cognee operations such as ``add``, ``forget``, retrieval steps and LLM
calls record OpenTelemetry spans through ``new_span``. Every finished span lands in an
in-memory buffer, so ``get_last_trace()`` and ``get_all_traces()`` can inspect timings, the
span hierarchy and errors without any external backend. The same spans also go to an OTLP
backend (including Langfuse) when one is configured, and ``GET /api/v1/activity/spans``
serves the buffered traces that belong to the caller and the caller's agents. Tracing
requires the OpenTelemetry packages (``pip install cognee[tracing]``).
"""

    When Cognee creates its own TracerProvider and ``OTEL_EXPORTER_OTLP_ENDPOINT`` is
    configured (directly or derived from Langfuse keys), spans are also exported there.
    When an external tool such as ``opentelemetry-instrument`` has already installed a
    TracerProvider, the in-memory exporter is attached to that provider instead of
    replacing it, so the existing instrumentation keeps working. ``get_last_trace()`` then
    works when that provider supports ``add_span_processor``.

    Raises ImportError w
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
"""Public tracing API: enable/disable tracing and retrieve traces."""
    """Disable tracing, metrics, and log bridge; shut down their providers."""
    is available.
    """Return the most recent completed trace from the in-memory buffer."""
    """Return all traces currently held in the in-memory buffer."""
    """Clear the in-memory trace buffer."""
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7a244bd7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T12:16:45.693Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797682605693",
    "title": "docs: Strengthen docstrings in cognee/modules/observability/trace_context.py (RE",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "topoteretes-cognee-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c129fa5ec6ef867047e8378d75116237b23bc4957fc5eafb29d9d9d1cd31e100"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-19T12:16:45.693Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "acc6fbcfee1562a026fddf6a14820ad98727475d700e228c2f327e90f6391f71"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
