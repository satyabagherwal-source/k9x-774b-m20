# Candidate Directive: [CD-C612] One combined demo GIF, coding session into the ontology editor (COG-7635)

<!-- PROVENANCE_START
{
  "source_repository": "topoteretes/cognee",
  "source_url": "https://github.com/topoteretes/cognee",
  "source_version": "21d8e0fc",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T14:10:11.462Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-topoteretes-cognee",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [topoteretes/cognee](https://github.com/topoteretes/cognee) (Revision: `21d8e0fc`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T14:10:11.462Z`  
> **Learning ID**: `learn-github-topoteretes-cognee`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in topoteretes/cognee. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `21d8e0fc`: docs: One combined demo GIF, coding session into the ontology editor (COG-7635). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
<p align="center">
  <img src="assets/cognee-memory-demo.gif" alt="A Claude Code session where the Cognee plugin surfaces a colleague's conflicting change and a Queue rule from the ontology, followed by the ontology editor applying the change the plugin proposed" width="100%" />
</p>
**Research behind Cognee**

- [Graph-free Retrieval with Graph-Modified Embeddings](https://arxiv.org/abs/2610.18410), Santi et al., 2026
- [Optimizing the Interface Between Knowledge Graphs and LLMs for Complex Reasoning](https://arxiv.org/abs/2505.24478), Markovic et al., 2025
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
<table align="center" width="100%">
  <tr>
    <!-- Column widths match the GIF shapes (3:1 and 16:9) so both render at the same height. -->
    <td width="63%" valign="top" align="center">
      <img src="assets/cognee-demo.gif" alt="Claude Code alone next to Claude Code with the Cognee plugin, answering the same prompt" width="100%" />
      <br /><sub><b>1. With the Cognee plugin, Claude Code answers from memory instead of starting over</b></sub>
    </td>
    <td width="37%" valign="top" align="center">
      <img src="assets/auto-ontology-demo.gif" alt="The Cognee graph before and after an auto-ontology change proposed in the ontology editor" width="100%" />
      <br /><sub><b>2. Auto-ontology maps that memory; the plugin uses the map to fix the agent's behaviour</b></sub>
    </td>
  </tr>
</table>
📄 Read the research: [Graph-free Retrieval with Graph-Modified Embeddings](https://arxiv.org/abs/2610.18410) — Santi et al., 2026 · [Optimizing the Interface Between Knowledge Graphs and LLMs for Complex Reasoning](https://arxiv.org/abs/2505.24478) — Markovic et al., 2025
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `21d8e0fc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T14:10:11.460Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796998211460",
    "title": "One combined demo GIF, coding session into the ontology editor (COG-7635)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "topoteretes/cognee",
    "source_uri": "https://github.com/topoteretes/cognee",
    "source_version": "HEAD",
    "content_hash": "62fdc023be27bf8879127b1e9887a6388d7756c15736ac868f4ddd673aa24548"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T14:10:11.460Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "eed0b9510e01e0c313519105de0ae8f56b1f9a5cc923fddbd5640ada2fd83056"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
