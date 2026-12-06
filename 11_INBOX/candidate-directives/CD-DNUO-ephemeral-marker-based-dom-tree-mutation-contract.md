# Candidate Directive: [CD-DNUO] Ephemeral Marker-Based DOM Tree Mutation Contract

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:13:04.746Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:13:04.746Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Any non-trivial, multi-node DOM tree transformation (such as list item outdenting, merging, or unwrapping) MUST convert dynamic selection ranges into static DOM bookmark nodes (`<span data-mce-type="bookmark">`) before modifying structural tree topology, and MUST strip those marker spans immediately upon range restoration.

**WHY**:
Native browser `Selection` and `Range` objects hold direct memory pointers to text nodes and offsets within container nodes. When removing nodes, moving child nodes across blocks, or splitting lists, native DOM nodes are reparented or deleted. This immediately invalidates range endpoints, causing silent caret jumps to document root (`body`), cursor freezing, or `IndexSizeError: The offset is larger than the node's length`.

**WHEN TO APPLY**:
All custom WYSIWYG editor implementations, contentEditable controllers, and rich-text parsing modules interacting with mutable DOM trees.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface DOMRangeBookmark {
  startId: string;
  endId?: string;
}

export function executeDomMutationWithBookmark(
  dom: Document,
  range: Range,
  mutationFn: () => void
): Range {
  const startId = `_bm_start_${Date.now()}_${Math.random()}`;
  const startSpan = dom.createElement('span');
  startSpan.setAttribute('data-type', 'bookmark');
  startSpan.id = startId;
  startSpan.style.display = 'none';

  // Insert bookmark at cursor position
  const clonedStart = range.cloneRange();
  clonedStart.collapse(true);
  clonedStart.insertNode(startSpan);

  try {
    // Perform complex DOM restructuring while bookmark span moves with its parent
    mutationFn();

    // Reconstruct and normalize range from relocated bookmark span
    const targetStartSpan = dom.getElementById(startId);
    if (!targetStartSpan || !targetStartSpan.parentNode) {
      throw new Error('DOM structural mutation severed bookmark reference');
    }

    const parent = targetStartSpan.parentNode;
    const restoredIndex = Array.prototype.indexOf.call(parent.childNodes, targetStartSpan);
    
    // Purge bookmark before re-applying browser range
    parent.removeChild(targetStartSpan);

    const newRange = dom.createRange();

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:13:04.895Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544784895",
    "title": "Ephemeral Marker-Based DOM Tree Mutation Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "585dda7c76516d448af5f60d5d1aaef3eaa0a06fd75d5cf8f6ae19a676b94a40"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:13:04.895Z"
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
  "auth_token": "161bc7b7894738859a3e4f1939a3f5d7747abcf3bca2eb22e4d064bb35b8f4c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
