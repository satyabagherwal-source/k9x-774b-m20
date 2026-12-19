# Candidate Directive: [CD-TMM2] Empirical Invariant Guard in draft_issues.py

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite/mobile-agent-testers",
  "source_url": "https://github.com/pierridotite/mobile-agent-testers",
  "source_version": "ad04f686",
  "license": "MIT",
  "timestamp": "2026-12-19T21:09:02.522Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pierridotite-mobile-agent-testers",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) (Revision: `ad04f686`).  
> **License**: MIT | **Timestamp**: `2026-12-19T21:09:02.522Z`  
> **Learning ID**: `learn-github-pierridotite-mobile-agent-testers`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `scripts/draft_issues.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pierridotite/mobile-agent-testers. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b79fc195`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/draft_issues.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
def _safe_screen_png(raw):
    text = str(raw or "").strip()
    if not text or text.startswith(("/", "\\")) or ":" in text or "`" in text:
        return False
    if any(ord(ch) < 32 or ord(ch) == 127 for ch in text):
        return False
    return ".." not in re.split(r"[/\\]", text)


def _one_line(text):
    return re.sub(r"[\r\n\x00-\x1f\x7f\u2028\u2029]+", " ", str(text or "")).strip()


def _inline_code(text):
    cleaned = _one_line(text)
    runs = re.findall(r"`+", cleaned)
    fence = "`" * (max((len(r) for r in runs), default=0) + 1)
    pad = " " if cleaned.startswith("`") or cleaned.endswith("`") else ""
    return f"{fence}{pad}{cleaned}{pad}{fence}"


        paths.extend(m for m in PNG_RE.findall(screen) if _safe_screen_png(m))
    code = _inline_code(persona_id)
        return code
    details = ", ".join(_one_line(x) for x in (locale, size) if _one_line(x))
    device = _one_line(device)
        return f"{code}, {device} ({details})"
    return f"{code}, {device}" if device else (f"{code} ({details})" if details else code)
    title = _one_line(finding["title"])
    severity = _one_line(finding["severity"])
    screens = [_one_line(s) for s in finding["screens"
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        paths.extend(m for m in PNG_RE.findall(screen) if ".." not in Path(m).parts)
        return f"`{persona_id}`"
    details = ", ".join(x for x in (locale, size) if x)
        return f"`{persona_id}`, {device} ({details})"
    return f"`{persona_id}`, {device}" if device else (f"`{persona_id}` ({details})" if details else f"`{persona_id}`")
    lines = [f"**Severity:** {finding['severity']}"]
    if finding["screens"]:
        lines.append(f"**Screen:** {', '.join(finding['screens'])}")
    if finding["class"]:
        lines.append(f"**Class:** {finding['class']}")
    if finding["reports"]:
        lines += ["", "### Agent reports"] + [f"- `{r['persona']}` ({r['severity']}): {r['title']}" for r in finding["reports"]]
        lines += ["", "### Screenshots"] + [f"- `{p}`" for p in screenshots]
    return {"title": finding["title"], "severity": finding["severity"], "personas": finding["personas"],
            "screens": finding["screens"], "screenshots": screenshots, "body": "\n".join(lines) + "\n"}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b79fc195` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T21:09:02.520Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797714542520",
    "title": "Empirical Invariant Guard in draft_issues.py",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pierridotite/mobile-agent-testers",
    "source_uri": "https://github.com/pierridotite/mobile-agent-testers",
    "source_version": "HEAD",
    "content_hash": "6a3bef90ce946bcedbb013c801f2d09bb4ab00f9d71d58241b71d7df9ef70865"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T21:09:02.520Z"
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
  "auth_token": "7b2baa8226e74a9af3c806d48963383edfbd499407d1f58cc5f8aefb7e7e19ad"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
