# Candidate Directive: [CD-UJDB] XML-Style Markup Tag Boundary Tokenization Invariance

<!-- PROVENANCE_START
{
  "source_repository": "hf-ibm-granite-granite-docling-v2-2b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T10:33:36.680Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ibm-granite-granite-docling-v2-2b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ibm-granite-granite-docling-v2-2b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T10:33:36.680Z`  
> **Learning ID**: `LEARN-EVO-hf-ibm-granite-granite-docling-v2-2b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Document markup tokenizers defining open/close semantic tags (`<doclang>`, `<code class=">`, `</caption>`, `<checkbox selected="true">`) MUST enforce that composite markup delimiters are registered as **indivisible atomic tokens** in `added_tokens_decoder` with `clean_up_tokenization_spaces: false`. Codebases MUST NOT allow subword splitting across structural XML delimiters or whitespace stripping around tag boundaries.

**WHY**:
When structural delimiters (e.g., `<code class="` or `</doclang>`) are tokenized as individual characters or subwords (`<`, `code`, `class`, `="`), the autoregressive decoder can introduce malformed whitespace (e.g., `< code class = "`), syntax hallucinations, or infinite tag generation loops. Furthermore, automated cleanup of spaces corrupts code indentation and LaTeX formula semantics embedded within the page.

**WHEN TO APPLY**:
All vision-language parsers emitting domain-specific formats (DocLang, HTML, Markdown, LaTeX) where markup coordinates and hierarchy dictate parsing correctness.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from tokenizers import Tokenizer
from tokenizers.models import BPE
from tokenizers.added_tokens import AddedToken

def register_doclang_grammar_tokens(tokenizer: Tokenizer, vocab_map: dict[str, int]) -> None:
    # Explicit list of atomic structural tags required by Granite-Docling
    structural_tags = [
        "<doclang>", "</doclang>",
        "<content>", "</content>",
        "<code>", "</code>", '<code class="',
        "<checkbox>", "</checkbox>",
        '<checkbox selected="true">', '<checkbox selected="false">',
        '<checkbox class="selected"/>', '<checkbox class="unselected"/>',
        "<caption>", "</caption>",
        "<base64>", "</base64>",
        "<![CDATA[", "]]>",
        "<br/>", "<corn/>", "<ched/>"
    ]
    
    tokens_to_add = [
        AddedToken(
            content=tag,
            single_word=False,
            lstrip=False,
            rstrip=False,
            normalized=False,
            special=True
        )
        for tag in structural_tags
    ]
    
    # Invariant: Must add as special tokens to bypass byte-level BPE split
    tokenizer.add_special_tokens(tokens_to_add)

def verify_atomic_tokenization(tokenizer: Tokenizer, test_string: str) -> None:
    encoding = tokenizer.encode(test_string)
    # The composite token must NOT be split into multiple IDs
    assert len(encoding.ids) == 1, (

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T10:33:36.910Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798799616910",
    "title": "XML-Style Markup Tag Boundary Tokenization Invariance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ibm-granite-granite-docling-v2-2b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "34d802c3ef1a575127c0a171573cbe757b0b9954d69177088b01551ebea58c28"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2027-01-01T10:33:36.911Z"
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
  "auth_token": "adef108e1b341c68d23e5666dd9c52422c31194f0c6d6972c81e8bd9b6e926e8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
