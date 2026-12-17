# Candidate Directive: [CD-ZSIY] Non-Destructive Ingestion Preservation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo/mcp-memory-service",
  "source_url": "https://github.com/doobidoo/mcp-memory-service",
  "source_version": "53a5293c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T08:06:40.426Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-doobidoo-mcp-memory-service",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) (Revision: `53a5293c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T08:06:40.426Z`  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Document chunking pipelines that apply a minimum length threshold (`min_chunk_size`) MUST NOT discard tokens when encountering fragments below that threshold. Sub-threshold fragments MUST be coalesced forward into the succeeding segment, or coalesced backward into the terminal segment if positioned at EOF. A document containing only sub-threshold content MUST be preserved in its entirety as a fallback chunk.

**WHY**:
Hard-filtering sections that fall below `min_chunk_size` silently drops critical, high-signal technical context—such as port configurations, environment variables, numbered runbook steps, or short code stubs—whenever another section in the same document satisfies the threshold.

**WHEN TO APPLY**:
All RAG, agent memory, and document indexing ingestion engines splitting structured text (Markdown, RST, AsciiDoc) on semantic header boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Dict, Any, Tuple

def merge_subthreshold_sections(
    raw_sections: List[Tuple[str, Dict[str, Any]]],
    min_chunk_size: int
) -> List[Tuple[str, Dict[str, Any]]]:
    """
    Coalesces sub-threshold text spans forward into adjacent sections.
    Guarantees zero data loss for short markdown headings or instructions.
    """
    if not raw_sections:
        return []

    merged: List[Tuple[str, Dict[str, Any]]] = []
    buffer_text = ""
    buffer_meta = {}

    for text, meta in raw_sections:
        clean_text = text.strip()
        if not clean_text:
            continue

        if buffer_text:
            # Join pending buffer with current section
            clean_text = f"{buffer_text}\n\n{clean_text}"
            meta = {**buffer_meta, **meta}
            buffer_text = ""
            buffer_meta = {}

        if len(clean_text) >= min_chunk_size:
            merged.append((clean_text, meta))
        else:
            # Accumulate forward
            buffer_text = clean_text
            buffer_meta = meta

    # Handle remaining terminal fragment
    if buffer_text:
        if merged:
            # Join backward with terminal chunk
            prev_text, prev_meta = merged[-1]
            merged[-1] = (f"{prev_text}\n\n{buffer_text}", prev_meta)
        else:
            # Document only consists of sub-threshold content: MUST retain as single chunk
            merged.append((buffer_text, buffer_meta))

    return merged
```

**NEGATIVE CONSTRAINT**:
```python
def chunk_by_sections_BAD(text: str, matches: list, min_chunk_size: int):
    chunks = []
    for i, match in enumerate(matches):
        section_text = extract_section(text, match)
        # BUG: Silently drops any heading content shorter than min_chunk_size
        if len(section_text) >= min_chunk_size:
            chunks.append(section_text)
        # Content < min_chunk_size is silently deleted from the vector index!
    return chunks
```

**VERIFICATION METHOD**:
Verify zero token loss across ingested documents via property tests:
```python
def test_zero_token_loss_invariance():
    document = "# Port\n8443\n\n# Main\n" + ("Long description block " * 30) + "\n\n# Tail\nDone"
    chunks = merge_subthreshold_sections(raw_split(document), min_chunk_size=100)
    
    reconstituted = " ".join([c[0] for c in chunks])
    assert "8443" in reconstituted, "Port 8443 was dropped due to sub-threshold length"
    assert "Done" in reconstituted, "Tail marker was dropped due to sub-threshold length"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:06:40.426Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494800426",
    "title": "Non-Destructive Ingestion Preservation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo/mcp-memory-service",
    "source_uri": "https://github.com/doobidoo/mcp-memory-service",
    "source_version": "HEAD",
    "content_hash": "20ac34dad519f3f0723f498d7a118a8cee070b1206d5a09c5b275b8505603ce3"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:06:40.426Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c4955270f8708420aab5b7127f56726533a8bb72f7c8191e71351a4fffcbd49c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
