# Candidate Directive: [CD-M07V] Non-Destructive Folding Invariant for Rich Agent Artifacts

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs/sheprd",
  "source_url": "https://github.com/sheprd-labs/sheprd",
  "source_version": "d9e6f1d9",
  "license": "Apache-2.0",
  "timestamp": "2026-12-28T11:16:17.179Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sheprd-labs-sheprd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs/sheprd](https://github.com/sheprd-labs/sheprd) (Revision: `d9e6f1d9`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-28T11:16:17.179Z`  
> **Learning ID**: `learn-github-sheprd-labs-sheprd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                || (line.starts_with('[') && line.ends_with(')'))
        })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Classifying turns as plain based solely on tool execution exit code
fn is_plain_bad(tool: &ToolInvocation) -> bool {
    // HAZARD: ToolKind::Delete or Image generation returns status 0 (Success),
    // causing destructive file operations or visual proofs to be hidden from user!
    tool.status == 0 
}
```

**VERIFICATION METHOD**:
Automated regression test feeding a sequence of automated updates containing embedded `ToolKind::Delete`, `ToolKind::Move`, and `ToolContent::Image` payloads, asserting that `updates.hides(entry_id)` evaluates to `false`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T11:16:17.178Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798456577178",
    "title": "Non-Destructive Folding Invariant for Rich Agent Artifacts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sheprd-labs/sheprd",
    "source_uri": "https://github.com/sheprd-labs/sheprd",
    "source_version": "HEAD",
    "content_hash": "a1c056450809bf09c3a09c8b8d36a0ac42ba67a9912d75e0cfc1a6347059aec3"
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
        "Harvested/verified timestamp recorded: 2026-12-28T11:16:17.178Z"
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
  "auth_token": "aa88536a17138dbe493bdb8c2a59c104b8cc5b4be32d0e95269ce757d6a88f57"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
