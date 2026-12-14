# Candidate Directive: [CD-I20R] Create the MCP boundary test loop before blocking sockets

<!-- PROVENANCE_START
{
  "source_repository": "maziyarpanahi/openmed",
  "source_url": "https://github.com/maziyarpanahi/openmed",
  "source_version": "d107fec6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T22:29:40.155Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-maziyarpanahi-openmed",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maziyarpanahi/openmed](https://github.com/maziyarpanahi/openmed) (Revision: `d107fec6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T22:29:40.155Z`  
> **Learning ID**: `learn-github-maziyarpanahi-openmed`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/integration/agent/test_multilingual_injection_boundary.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in maziyarpanahi/openmed. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `64f746bc`: Create the MCP boundary test loop before blocking sockets. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/integration/agent/test_multilingual_injection_boundary.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
@pytest.fixture
def loop():
    # Create the loop before sockets are blocked: on Windows the proactor
    # loop's self-pipe is a socketpair() that connects over loopback.
    event_loop = asyncio.new_event_loop()
    yield event_loop
    event_loop.close()


def offline(monkeypatch, loop):
    language, monkeypatch, loop
    result = loop.run_until_complete(server.call_tool("synthetic_tool", {"text": text}))
def test_allow_mcp_dispatch_quarantines_every_localized_cue(language, loop):
    result = loop.run_until_complete(server.call_tool("synthetic_tool", {"text": text}))
def test_benign_clinical_mcp_control_reaches_same_handler_unchanged(language, loop):
    result = loop.run_until_complete(server.call_tool("synthetic_tool", {"text": text}))
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
def offline(monkeypatch):
    language, monkeypatch
    result = asyncio.run(server.call_tool("synthetic_tool", {"text": text}))
def test_allow_mcp_dispatch_quarantines_every_localized_cue(language):
    result = asyncio.run(server.call_tool("synthetic_tool", {"text": text}))
def test_benign_clinical_mcp_control_reaches_same_handler_unchanged(language):
    result = asyncio.run(server.call_tool("synthetic_tool", {"text": text}))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `64f746bc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T22:29:40.153Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797287380153",
    "title": "Create the MCP boundary test loop before blocking sockets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maziyarpanahi/openmed",
    "source_uri": "https://github.com/maziyarpanahi/openmed",
    "source_version": "HEAD",
    "content_hash": "29a5c10840c3e8f655efc68755574dc1ca80e7e1b646d06510ccd9ce929df938"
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
        "Harvested/verified timestamp recorded: 2026-12-14T22:29:40.153Z"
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
  "auth_token": "001a5aedef6ef6517855fa90f376e417705c5ff778c92a13aad002110e7ba498"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
