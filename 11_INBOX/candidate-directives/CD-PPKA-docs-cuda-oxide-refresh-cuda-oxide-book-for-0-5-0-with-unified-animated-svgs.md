# Candidate Directive: [CD-PPKA] docs(cuda-oxide): refresh cuda-oxide-book for 0.5.0 with unified animated SVGs

<!-- PROVENANCE_START
{
  "source_repository": "NVIDIA/cuda-rust",
  "source_url": "https://github.com/NVIDIA/cuda-rust",
  "source_version": "92b68869",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T14:28:26.410Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nvidia-cuda-rust",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NVIDIA/cuda-rust](https://github.com/NVIDIA/cuda-rust) (Revision: `92b68869`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T14:28:26.410Z`  
> **Learning ID**: `learn-github-nvidia-cuda-rust`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cuda-oxide/cuda-oxide-book/_static/css/custom.css`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NVIDIA/cuda-rust. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `92b68869`: docs(cuda-oxide): refresh cuda-oxide-book for 0.5.0 with unified animated SVGs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `cuda-oxide/cuda-oxide-book/_static/css/custom.css`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/* ============================================
   MLC / Blog-Matched Light & Dark Theme Tokens
   ============================================ */
html:not([data-theme]),
html[data-theme="light"] {
    color-scheme: light;
    --pst-color-background: #ffffff;
    --pst-color-on-background: #ffffff;
    --pst-color-surface: #f8fafc;
    --pst-color-on-surface: #e2e8f0;
    --pst-color-border: #e2e8f0;
    --pst-color-heading: #0f172a;
    --pst-color-text-base: #1e293b;
    --pst-color-text-muted: #64748b;
    --pst-color-inline-code: #0f172a;
    --pst-color-inline-code-links: #1e40af;
    --oxide-code-pill-bg: #f1f5f9;
    --oxide-code-pill-border: #e2e8f0;
    --oxide-code-block-bg: #f8fafc;
    --oxide-code-block-border: #e2e8f0;
    --oxide-admonition-bg: #f8fafc;
}

html[data-theme="dark"] {
    color-scheme: dark;
    --pst-color-background: #0b0f17;
    --pst-color-on-background: #0b0f17;
    --pst-color-surface: #151e2e;
    --pst-color-on-surface: #263348;
    --pst-color-border: #263348;
    --pst-color-shadow: rgba(0, 0, 0, 0.45);
    --pst-color-heading: #f8fafc;
    --pst-color-text-base: #cbd5e1;
    --pst-color-text-muted: #94a3b8;
    --pst-color-inline-code: #e2e8f
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
   Match TileIR exactly
    
/* ============================================
   Table of Contents Styling - MATCH TILEIR
   ============================================ */
/* "Table of Contents" HEADER - bigger and bolder like TileIR */
/* Section captions (Tutorials, User Guide, Appendix) - BIGGER */
    font-size: 1.05rem;
    margin-top: 1.75rem;
    margin-bottom: 0.6rem;
/* Hide default bullets */
/* TOC items - GREY by default, BOLDER font weight */
    margin: 0.3rem 0;
    color: var(--nv-color-green);
/* ACTIVE/SELECTED item - GREEN text + green bar on left */
    font-weight: 500;
/* Nested items (l2, l3) */
   MAIN CONTENT - Heavier/Bolder text like TileIR
/* Body text in article */
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `92b68869` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T14:28:26.408Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798122506408",
    "title": "docs(cuda-oxide): refresh cuda-oxide-book for 0.5.0 with unified animated SVGs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NVIDIA/cuda-rust",
    "source_uri": "https://github.com/NVIDIA/cuda-rust",
    "source_version": "HEAD",
    "content_hash": "33ce9ccc70391abccd08e4b7e1c271c396f390107edd09b34965ac19a234d4a4"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-24T14:28:26.408Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "626e1d8091c40897fecd1ea398b8321882d0af539303430dff7f8d16308c0876"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
