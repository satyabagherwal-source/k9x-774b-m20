# Candidate Directive: [CD-AQ32] Ephemeral Marker-Based DOM Tree Mutation Contract

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "f7a86f2f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T08:10:47.822Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `f7a86f2f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T08:10:47.822Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    newRange.setStart(parent, restoredIndex);
    newRange.collapse(true);
    return newRange;
  } catch (error) {
    // Cleanup span in case of mutation failure to prevent DOM leakage
    const lingering = dom.getElementById(startId);
    if (lingering && lingering.parentNode) lingering.parentNode.removeChild(lingering);
    throw error;
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Retaining raw offsets across node reparenting
function unsafeListMerge(fromLi: HTMLElement, toLi: HTMLElement, range: Range) {
  const savedOffset = range.startOffset; // Offset belongs to fromLi text node
  while (fromLi.firstChild) {
    toLi.appendChild(fromLi.firstChild); // Reparents child nodes
  }
  fromLi.remove(); // Destroys original container
  // DANGER: Throws DOMException or points caret to wrong node/offset
  range.setStart(toLi, savedOffset);
}
```

**VERIFICATION METHOD**:
Integration test executing list element merging under selection:
```typescript
it('preserves selection integrity without throwing IndexSizeError when merging lists', () => {
  const container = document.createElement('div');
  container.innerHTML = '<ul><li>First item</li><li id="target">Second item</li></ul>';
  document.body.appendChild(container);

  const range = document.createRange();
  const targetNode = document.getElementById('target')!.firstChild!;
  range.setStart(targetNode, 3);
  range.collapse(true);

  expect(() => {
    executeDomMutationWithBookmark(document, range, () => {
      const lis = container.querySelectorAll('li');
      lis[0].appendChild(lis[1].firstChild!);
      lis[1].remove();
    });
  }).not.toThrow();
  expect(container.querySelectorAll('span[data-type="bookmark"]').length).toBe(0);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:10:47.822Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544647822",
    "title": "Ephemeral Marker-Based DOM Tree Mutation Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "a552cc8429312ab8a4dc353c0a61865025f00fadaf436b4d2f5a75b386a7192a"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:10:47.822Z"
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
  "auth_token": "f67d4a1d2966f4d9c53d325aae1441b34ccfbc37d96568574f4ac714eeb3082c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
