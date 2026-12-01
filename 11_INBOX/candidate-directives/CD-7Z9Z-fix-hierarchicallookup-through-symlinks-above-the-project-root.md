# Candidate Directive: [CD-7Z9Z] Fix hierarchicalLookup through symlinks above the project root

<!-- PROVENANCE_START
{
  "source_repository": "react/metro",
  "source_url": "https://github.com/react/metro",
  "source_version": "6ac4534f",
  "license": "MIT",
  "timestamp": "2026-12-01T22:42:06.551Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-metro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react/metro](https://github.com/react/metro) (Revision: `6ac4534f`).  
> **License**: MIT | **Timestamp**: `2026-12-01T22:42:06.551Z`  
> **Learning ID**: `learn-github-react-metro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/metro-file-map/src/lib/TreeFS.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in react/metro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0ed10f8f`: metro-file-map: Fix hierarchicalLookup through symlinks above the project root. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/metro-file-map/src/lib/TreeFS.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
// Whether a normal path is within an ancestor ('' contains every path).
        // the target and each ancestor collapsed into, i.e. grandparentofroot,
        // parentofroot and root, as ancestors.
          // The target is '..' repeated this many times.
          const targetDepth =
            normalSymlinkTarget === ''
              ? 0
              : (normalSymlinkTarget.length + 1) / 3;
            i <= targetDepth && /* for Flow, always true: */ isDirectory(node);
            if (i >= targetDepth - joinedResult.collapsedSegments) {
              reverseAncestors.push({
                ancestorOfRootIdx: i,
                node,
                normalPath: collapsedPath,
                segmentName: this.#pathUtils.getBasenameOfNthAncestor(i),
              });
            }
        // the symlink target, and start collecting ancestors only from the
        // target itself (i.e. the basename of the normal target path) onwards,
        // or, if segments collapsed, from the first that didn't. Each
        // collapsed segment beyond the first removed a '../' before that.
        unseenPathFromIdx =
          normalSymlinkTarget.lastIndexOf(path.sep) +
          1 -
      
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Whether a normal path is within an ancestor ('' contains every path), as
// relativeToAncestor(...) != null but without building the remainder.
// Null if not within the ancestor ('' is the root).
function relativeToAncestor(
  normalPath: string,
  ancestorNormalPath: string,
): ?string {
  if (ancestorNormalPath === '' || normalPath === ancestorNormalPath) {
    return ancestorNormalPath === '' ? normalPath : '';
  }
  return normalPath.startsWith(ancestorNormalPath + path.sep)
    ? normalPath.slice(ancestorNormalPath.length + 1)
    : null;
}

        // parentofroot and root as ancestors.
            i <= joinedResult.collapsedSegments &&
            /* for Flow, always true: */ isDirectory(node);
            reverseAncestors.push({
              ancestorOfRootIdx: i,
              node,
              normalPath: collapsedPath,
              segmentName: this.#pathUtils.getBasenameOfNthAncestor(i),
            });
        // the symlink target, and start collecting ancestors only
        // from the target itself (ie, the basename of the normal target path)
        // onwards.
        unseenPathFromIdx = normalSymlinkTarget.lastIndexOf(path.sep) + 1;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0ed10f8f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T22:42:06.549Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796164926549",
    "title": "Fix hierarchicalLookup through symlinks above the project root",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react/metro",
    "source_uri": "https://github.com/react/metro",
    "source_version": "HEAD",
    "content_hash": "f659612f4c8bc2553fea3b2c072d554c7c47377cf10eeb8a61e4ef203c866fec"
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
        "Harvested/verified timestamp recorded: 2026-12-01T22:42:06.549Z"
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
  "auth_token": "34bb8a42624cb460da68852047fd7e06c1a9efd26a4c90db4837f3bd8b45f44d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
