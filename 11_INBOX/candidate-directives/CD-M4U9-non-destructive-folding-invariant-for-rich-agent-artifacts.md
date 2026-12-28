# Candidate Directive: [CD-M4U9] Non-Destructive Folding Invariant for Rich Agent Artifacts

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs-sheprd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T11:16:22.955Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sheprd-labs-sheprd-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs-sheprd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T11:16:22.955Z`  
> **Learning ID**: `LEARN-EVO-sheprd-labs-sheprd-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any automated conversation turn-folding or message-collapsing engine **MUST NOT** fold or conceal turns containing interactive cards, file mutations (`Edit`, `Delete`, `Move`), visual diffs (`ToolContent::Diff`), or inline media (`ToolContent::Image`, fenced code blocks ` ``` `, `~~~`, or standalone links `[...]`). Automatic folding **MUST** be restricted strictly to pure informational notices that produce zero UI mutations or side-effects.

**WHY**:
Collapsing turns into an aggregated summary row ("3 checks passed") removes the child turns from the active DOM/render tree. If an agent executes a tool that deletes a file, produces a diff, outputs an image screenshot, or generates an interactive action button within what otherwise looks like an automated run, folding renders critical security-sensitive code changes and reviewable media invisible to the engineer.

**WHEN TO APPLY**:
AI agent chat interfaces, conversational IDE panes, audit logs, and workflow run trees.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, PartialEq, Eq)]
pub enum ToolKind {
    Read,
    Edit,
    Delete,
    Move,
    Execute,
}

pub enum ToolContent {
    Text(String),
    Diff { path: String, patch: String },
    Image { mime_type: String, data: Vec<u8> },
}

pub struct ToolInvocation {
    pub kind: ToolKind,
    pub content: Vec<ToolContent>,
}

pub fn is_foldable_plain_turn(entries: &[Entry]) -> bool {
    entries.iter().all(|entry| match &entry.kind {
        EntryKind::User | EntryKind::Thought => true,
        EntryKind::Notice | EntryKind::Image | EntryKind::Handoff => false,
        EntryKind::Agent { text } => !draws_more(text),
        EntryKind::Turn(summary) => summary.end == TurnEnd::Done && summary.patch.is_none(),
        EntryKind::Tool(tool) => {
            // Invariant: Modifying filesystem or displaying artifacts is never plain
            !matches!(tool.kind, ToolKind::Edit | ToolKind::Delete | ToolKind::Move)
                && !tool.content.iter().any(|c| matches!(c, ToolContent::Diff { .. } | ToolContent::Image { .. }))
        }
    })
}

fn draws_more(text: &str) -> bool {
    ["```", "~~~", "!["].iter().any(|needle| text.contains(needle))
        || text.lines().map(str::trim).any(|line| {
            (line.starts_with("::") && !line.starts_with("::next "))

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T11:16:23.168Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798456583168",
    "title": "Non-Destructive Folding Invariant for Rich Agent Artifacts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sheprd-labs-sheprd-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fb1c98046583c90a9a13dce1e71d3fc1bdee8d407f7d41672ab7937385ef476d"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-28T11:16:23.168Z"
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
  "auth_token": "e42220dc0b6b3b30ffa33fda68744abea45e3d6b2dad600f6c8f6225f37c1ad5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
