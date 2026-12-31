# Candidate Directive: [CD-GT3X] Agentic Thinking State and Chat Formatting Canonical Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-meituan-longcat-longcat-2.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T12:27:14.182Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meituan-longcat-longcat-2.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meituan-longcat-longcat-2.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T12:27:14.182Z`  
> **Learning ID**: `LEARN-EVO-hf-meituan-longcat-longcat-2.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When serving chat templates that support agentic tool calling and internal reasoning chains (`enable_thinking`), the tokenizer and engine MUST guarantee that reasoning tokens (`<thought>...</thought>`) are segregated from actionable tool-call payloads, and conversation history MUST preserve reasoning content conditionally through explicit schema flags (`save_history_reasoning_content`) without leaking malformed JSON escape sequences into raw model input buffers.

**WHY**:
In agentic workflows requiring multi-turn code synthesis and verification, models that emit thoughts directly into the assistant role turn without token demarcation fail during subsequent JSON decoding passes. If `save_history_reasoning_content` is defaulted to `true` without proper handling of tool call schema serialization, intermediate thought tokens corrupt the tool parser's grammar, causing syntax errors in tool execution loops.

**WHEN TO APPLY**:
In all agent runtime loop scaffolds, LLM prompt serializers, and tokenizer chat template formatting routines handling reasoning models.

**VERIFIED IMPLEMENTATION PATTERN**:
```jinja
{# Jinja2 Chat Template Invariant for Thinking & Tool Enforcement #}
{%- set tool_choice = tool_choice | default('auto') -%}
{%- set enable_thinking = enable_thinking | default(false) -%}
{%- if enable_thinking is not sameas true and enable_thinking is not sameas false -%}
    {%- set enable_thinking = false -%}
{%- endif -%}
{%- set save_history_reasoning_content = save_history_reasoning_content | default(true) -%}

{%- for message in messages -%}
    {%- if message['role'] == 'user' -%}
        {{ '<|im_start|>user\n' + message['content'] + '<|im_end|>\n' }}
    {%- elif message['role'] == 'assistant' -%}
        {{ '<|im_start|>assistant\n' }}
        {%- if message.get('reasoning_content') and save_history_reasoning_content -%}
            {{ '<thought>\n' + message['reasoning_content'] + '\n</thought>\n' }}
        {%- endif -%}
        {%- if message.get('tool_calls') -%}
            {{ '<tool_call>\n' + (message['tool_calls'] | tojson) + '\n</tool_call>\n' }}
        {%- else -%}
            {{ message['content'] }}
        {%- endif -%}
        {{ '<|im_end|>\n' }}
    {%- elif message['role'] == 'tool' -%}
        {{ '<|im_start|>tool\n' + message['content'] + '<|im_end|>\n' }}
    {%- endif -%}
{%- endfor -%}
{%- if add_generation_prompt -%}
    {{ '<|im_start|>assistant\n' }}
    {%- if enable_thinking -%}
        {{ '<thought>\n' }}
    {%- endif -%}
{%- endif -%}
```

**NEGATIVE CONSTRAINT**:
```jinja
{# NEVER concatenate raw unescaped reasoning text into tool arguments #}
{% for message in messages %}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T12:27:14.396Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798720034396",
    "title": "Agentic Thinking State and Chat Formatting Canonical Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meituan-longcat-longcat-2.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "14f7c6e7ee0f87ae1bea5c6a469af5a0231a46ad7ce3aca167ce73754ccd4191"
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
        "Harvested/verified timestamp recorded: 2026-12-31T12:27:14.396Z"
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
  "auth_token": "7f8f02e9b5cb4ca3d57181db726bd53248305c9d2a5c9bc94ad7d2d37f6f2d7a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
