# Candidate Directive: [CD-ATRW] Micro-Tokenized Context-Aware Text Normalization Pre-Processing

<!-- PROVENANCE_START
{
  "source_repository": "hf-conwayresearch-underdog-woof-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T09:34:37.413Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-conwayresearch-underdog-woof-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-conwayresearch-underdog-woof-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T09:34:37.413Z`  
> **Learning ID**: `LEARN-EVO-hf-conwayresearch-underdog-woof-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Deterministic edge text-to-speech engines MUST execute structured lexical expansion (phone numbers, time formats, currencies, numeric ranges) via ordered, non-overlapping regular expressions with strict non-capturing boundaries BEFORE generating phonetic/subword tokens. Normalizers MUST NOT rely on large language model hallucinations or non-deterministic string replacements.

**WHY**:
Pronunciation failures on hard cases (e.g., dialing `415-555-0199` as "four hundred fifteen million..." or reading "5:30 p.m." as "five thirty p m") account for >90% of TTS intelligibility degradation. Hardcoded rule cascades guarantee $1.42\%$ WER on domain-specific inputs while consuming less than 15 KB of deterministic compiled code, whereas LLM-based normalizers require hundreds of megabytes of weights.

**WHEN TO APPLY**:
All embedded, on-device, or real-time voice synthesis and screen-reading systems handling conversational or arbitrary user text inputs containing structured alphanumeric data.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re

class DeterministicTTSNormalizer:
    # Ordered rule cascade: Matches must be resolved from most specific to least specific
    _PHONE_REGEX = re.compile(r'\b(?:\+?1[-.\s]?)?\(?([0-9]{3})\)?[-.\s]?([0-9]{3})[-.\s]?([0-9]{4})\b')
    _TIME_REGEX = re.compile(r'\b([0-1]?[0-9]|2[0-3]):([0-5][0-9])\s*(a\.m\.|p\.m\.|am|pm)?\b', re.IGNORECASE)
    _CURRENCY_REGEX = re.compile(r'\$([0-9]+(?:\.[0-9]{2})?)\b')

    @classmethod
    def normalize_phone(cls, match: re.Match) -> str:
        area, prefix, line = match.groups()
        # Segment into individual digits to prevent large number grouping
        return f"{' '.join(area)}, {' '.join(prefix)}, {' '.join(line)}"

    @classmethod
    def normalize_time(cls, match: re.Match) -> str:
        hours, minutes, meridian = match.groups()
        h_int = int(hours)
        m_int = int(minutes)
        m_str = "o'clock" if m_int == 0 else (f"oh {m_int}" if m_int < 10 else f"{m_int}")
        meridian_str = f" {meridian.replace('.', '').upper()}" if meridian else ""
        return f"{h_int} {m_str}{meridian_str}"

    @classmethod
    def normalize(cls, text: str) -> str:
        # Atomic transformation pipeline
        text = cls._PHONE_REGEX.sub(cls.normalize_phone, text)
        text = cls._TIME_REGEX.sub(cls.normalize_time, text)
        return text
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Naive string replacement or arbitrary whitespace splitting
def bad_normalize(text: str) -> str:
    # Fails on punctuation boundaries, incorrectly expands dates and currencies
    for token in text.split(" "):
        if "-" in token: # Destroys hyphenated words like "state-of-the-art"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:34:37.627Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798709677627",
    "title": "Micro-Tokenized Context-Aware Text Normalization Pre-Processing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-conwayresearch-underdog-woof-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b72808556eb461409e1f2f78ec134cc06e14397c9c2dd9288f65503f1f36312e"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:34:37.627Z"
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
  "auth_token": "2b3986e949d3feba3f7db835f5fcc04cf67390fef3eb54f192baca0864f8267d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
