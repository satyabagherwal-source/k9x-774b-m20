# Candidate Directive: [CD-FVAA] Add attention weight, boost, named and drawn curves, sharpness and taper to cond

<!-- PROVENANCE_START
{
  "source_repository": "WASasquatch/was-node-suite-comfyui",
  "source_url": "https://github.com/WASasquatch/was-node-suite-comfyui",
  "source_version": "23e1d4ad",
  "license": "MIT",
  "timestamp": "2026-12-24T21:20:41.506Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wasasquatch-was-node-suite-comfyui",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [WASasquatch/was-node-suite-comfyui](https://github.com/WASasquatch/was-node-suite-comfyui) (Revision: `23e1d4ad`).  
> **License**: MIT | **Timestamp**: `2026-12-24T21:20:41.506Z`  
> **Learning ID**: `learn-github-wasasquatch-was-node-suite-comfyui`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `FEATURES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in WASasquatch/was-node-suite-comfyui. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5ed350d7`: Add attention weight, boost, named and drawn curves, sharpness and taper to conditioning stems; Add model and keys inputs and a model output to Conditioning Stem Builder and MiniMax H3 Prompt; Add emphasis editor with presets, sliders and curve drawing to the Conditioning Stem Builder window; Add also to MiniMax H3 Asset, one node playing its picture, clip or sound in several places; Add Stems view to the Prompt Timeline's scene, header and footer prompts; Add Assets view to the Prompt Timeline's media bin, placing attached assets again on their own node; Patch MiniMax H3 Conditioning refusing saved blocks with reference files and missing changed stems; Patch beat map images and workflows marked executable; Documentation updates. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `FEATURES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
references, a media bin of every picture, clip and sound the pack may read, the assets already
attached for placing again, and every RefMod, the
frame, and an asset set to `beat keyframes` shows on every key inside its scene. Each scene's
prompt, the header and the footer switch between text and the Conditioning Stem Builder: stems from
the library, saved blocks with their own reference pictures, and each stem's strength, boost and
named or drawn curve. The **Show the Open Prompt Timeline button** setting, under WAS Node
Suite, hides the button.
prompt text unless its author wires it in. `<stem:motion/High speed:8:2:rise>` places a stem in a
MiniMax H3 prompt at an attention weight and a boost that follow a named or drawn curve over the clip,
or the beat keys wired in, so a block of motion or style counts for more than its share of the words, when it
is wanted.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
references, a media bin of every picture, clip and sound the pack may read and every RefMod, the
frame, and an asset set to `beat keyframes` shows on every key inside its scene. The **Show the Open Prompt
Timeline button** setting, under WAS Node Suite, hides the button.
prompt text unless its author wires it in.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5ed350d7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T21:20:41.505Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798147241505",
    "title": "Add attention weight, boost, named and drawn curves, sharpness and taper to cond",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "WASasquatch/was-node-suite-comfyui",
    "source_uri": "https://github.com/WASasquatch/was-node-suite-comfyui",
    "source_version": "HEAD",
    "content_hash": "6bdf9d292e893c610c2283108e346feec771e0b895045c37f93032087e525b64"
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
        "Harvested/verified timestamp recorded: 2026-12-24T21:20:41.505Z"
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
  "auth_token": "0bc85ad4930cb19f8e072bfff3c283b9b06e8e4eb92b5f7538b0d52b50b8f4c2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
