# Candidate Directive: [CD-IUCZ] stop saving a cut-off page when monolith is killed before it finishes

<!-- PROVENANCE_START
{
  "source_repository": "linkwarden/linkwarden",
  "source_url": "https://github.com/linkwarden/linkwarden",
  "source_version": "03ef7b7f",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-24T23:42:58.355Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkwarden-linkwarden",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkwarden/linkwarden](https://github.com/linkwarden/linkwarden) (Revision: `03ef7b7f`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-24T23:42:58.355Z`  
> **Learning ID**: `learn-github-linkwarden-linkwarden`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/worker/lib/preservationScheme/handleMonolith.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in linkwarden/linkwarden. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `20e18407`: worker): stop saving a cut-off page when monolith is killed before it finishes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/worker/lib/preservationScheme/handleMonolith.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  stall) printf '<html>cut o'; echo wrote >> "$FAKE_MONOLITH_LOG"; exec sleep 30 ;;
  killed) printf '<html>cut o'; kill -KILL $$ ;;
  it("doesn't save the part of the page monolith had written when the timeout killed it", async () => {
    vi.stubEnv("FAKE_MONOLITH", "stall");
    const controller = new AbortController();

    const result = handleMonolith(link, "<html>hi</html>", controller.signal);
    await vi.waitFor(async () => expect(await runs()).toContain("wrote"), {
      timeout: 5000,
    });
    controller.abort();

    await expect(result).rejects.toThrow(/abort/i);
    await settle();

    expect(createFile).not.toHaveBeenCalled();
    expect(prisma.link.update).not.toHaveBeenCalled();
  });

  it("doesn't save the part of the page monolith had written when something else killed it, like running out of memory", async () => {
    vi.stubEnv("FAKE_MONOLITH", "killed");

    await expect(
      handleMonolith(link, "<html>hi</html>", new AbortController().signal)
    ).rejects.toThrow("Monolith exited with SIGKILL");

    expect(createFile).not.toHaveBeenCalled();
    expect(prisma.link.update).not.toHaveBeenCalled();
  });

```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `20e18407` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T23:42:58.353Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798155778353",
    "title": "stop saving a cut-off page when monolith is killed before it finishes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkwarden/linkwarden",
    "source_uri": "https://github.com/linkwarden/linkwarden",
    "source_version": "HEAD",
    "content_hash": "6e21849b5571eca6b91678b920d108e6d00a0b7aba7f93bdd79a11bcf457d687"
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
        "Harvested/verified timestamp recorded: 2026-12-24T23:42:58.353Z"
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
  "auth_token": "3bd7d449f44bd05c30c3c642a39a7b5f4ebbf4a51561eaaec5a3825960e3c925"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
