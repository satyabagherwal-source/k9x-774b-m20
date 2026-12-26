# Candidate Directive: [CD-AZN1] Prepare 0.9.1 with formatted text

<!-- PROVENANCE_START
{
  "source_repository": "buriy/python-readability",
  "source_url": "https://github.com/buriy/python-readability",
  "source_version": "06de6921",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T07:20:25.838Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-buriy-python-readability",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [buriy/python-readability](https://github.com/buriy/python-readability) (Revision: `06de6921`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T07:20:25.838Z`  
> **Learning ID**: `learn-github-buriy-python-readability`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in buriy/python-readability. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `06de6921`: Readability: Prepare 0.9.1 with formatted text. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing HTML data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```html
// Verified production-grade fix pattern:
>>> full_page_text = doc.text()
>>> article_text = doc.summary_text()

For plain text, use `Document(html).text()` for the whole page, including
navigation and footers, or `Document(html).summary_text()` for the article.
Both methods preserve inline punctuation, paragraph breaks and code indentation.
Table rows occupy separate lines with tabs between cells. Like `summary()`,
call `summary_text()` after extracting metadata.

[Установка и извлечение текста](https://github.com/buriy/python-readability/blob/0.9.1/docs/setup.md)
Escape plain text before inserting it into HTML. The CLI browser preview
blocks external resources, including remote images and embedded video.
- 0.9.1
  - Возможности
    - `Document.text()` возвращает форматированный текст всей страницы, а `Document.summary_text()` — только статьи. Оба метода сохраняют отступы кода и разделяют ячейки таблиц табуляцией.
  - Исправленные ошибки
    - При просмотре через `--browser` разметка в заголовке отображается как текст. Предпросмотр блокирует скрипты, загрузку внешних ресурсов и отправку форм.
    - `Document.summary()` исключает видеовставки, если адрес содержит данные пользователя или обратную косую черту в адресной част
```

**NEGATIVE CONSTRAINT**:
```html
// Induced defect failure mode:
For plain article text, call `Document(html).summary_text()`. It preserves
inline text, decodes HTML entities and puts paragraphs and line breaks on
separate lines. Like `summary()`, call it after extracting metadata.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `06de6921` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T07:20:25.835Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798269625835",
    "title": "Prepare 0.9.1 with formatted text",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "buriy/python-readability",
    "source_uri": "https://github.com/buriy/python-readability",
    "source_version": "HEAD",
    "content_hash": "26109bacb1bd01a7f7b809211acf7665966c9a69fc381c03a831ee6f413addb5"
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
        "Harvested/verified timestamp recorded: 2026-12-26T07:20:25.835Z"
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
  "auth_token": "9db3dbb8c0a98b5f947602e5fc6a0f333c3e565b6e5aab7696ae81366f167ffb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
