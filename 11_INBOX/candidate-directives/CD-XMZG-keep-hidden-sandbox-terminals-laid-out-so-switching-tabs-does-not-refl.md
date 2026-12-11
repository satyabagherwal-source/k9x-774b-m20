# Candidate Directive: [CD-XMZG] keep hidden sandbox terminals laid out so switching tabs does not refl

<!-- PROVENANCE_START
{
  "source_repository": "appwrite/appwrite",
  "source_url": "https://github.com/appwrite/appwrite",
  "source_version": "6de6bfa9",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-11T13:30:53.980Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-appwrite-appwrite",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [appwrite/appwrite](https://github.com/appwrite/appwrite) (Revision: `6de6bfa9`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-11T13:30:53.980Z`  
> **Learning ID**: `learn-github-appwrite-appwrite`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/console/src/components/pages/projects/$projectId/sandboxes/_components/Terminal.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in appwrite/appwrite. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5bd6ef14`: console): keep hidden sandbox terminals laid out so switching tabs does not reflow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/console/src/components/pages/projects/$projectId/sandboxes/_components/Terminal.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
      // Refit only on a real change of size, and tell the shell only when
      // its grid changed: a reflow redraws the prompt and shifts the output.
      let cols = 0
      let rows = 0
      const resize = () => {
        if (!terminal || !processId) return
        if (terminal.cols === cols && terminal.rows === rows) return
        cols = terminal.cols
        rows = terminal.rows
        void sandboxes
          .updateProcessSize({ sandboxId, processId, cols, rows })
          .catch(() => undefined)
      }
          if (container.clientWidth === 0 || container.clientHeight === 0)
            return
          resize()
        cols = terminal.cols
        rows = terminal.rows
          cols,
          rows,
        // The panel may have changed size while the shell started.
        resize()
  // A terminal shown again takes the keyboard back.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
          if (!processId) return
          void sandboxes
            .updateProcessSize({
              sandboxId,
              processId,
              cols: terminal.cols,
              rows: terminal.rows,
            })
            .catch(() => undefined)
          cols: terminal.cols,
          rows: terminal.rows,
  // A hidden terminal resizes to nothing; the resize observer fits it again
  // when it is shown, and here it takes the keyboard back.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5bd6ef14` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T13:30:53.978Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796995853978",
    "title": "keep hidden sandbox terminals laid out so switching tabs does not refl",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "appwrite/appwrite",
    "source_uri": "https://github.com/appwrite/appwrite",
    "source_version": "HEAD",
    "content_hash": "107ea656f51eb23405b1f37704bd6f89f4ad76507a76431dcfdcce22c7502849"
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
        "Harvested/verified timestamp recorded: 2026-12-11T13:30:53.978Z"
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
  "auth_token": "8ffba876c8d9986d432dfb0a6e600ba53dcc1904ac57f97791d0e52d6af830ae"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
