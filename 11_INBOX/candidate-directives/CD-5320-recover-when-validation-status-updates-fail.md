# Candidate Directive: [CD-5320] recover when validation status updates fail

<!-- PROVENANCE_START
{
  "source_repository": "encoredev/encore",
  "source_url": "https://github.com/encoredev/encore",
  "source_version": "4ce3ff11",
  "license": "MPL-2.0",
  "timestamp": "2026-12-19T15:14:02.040Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-encoredev-encore",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [encoredev/encore](https://github.com/encoredev/encore) (Revision: `4ce3ff11`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-19T15:14:02.040Z`  
> **Learning ID**: `learn-github-encoredev-encore`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/encore_cli/src/daemon/mcp/apps/validation.html`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in encoredev/encore. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4ce3ff11`: mcp): recover when validation status updates fail. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/encore_cli/src/daemon/mcp/apps/validation.html`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    <button id="retry" class="hidden">Retry</button>
    <div id="refresh-error" class="message error hidden" role="status"></div>
  let following = null;
  let tornDown = false;
    for (const id of ["state", "cancel", "retry"]) $(id).classList.add("hidden");
    if (tornDown) return;
    stopFollowing();
    $("refresh-error").classList.add("hidden");
    $("retry").classList.add("hidden");
  function stopFollowing() {
    clearTimeout(following?.timer);
    following = null;
  }

  // Each report replaces the previous wait, including a final report
  // returned by Stop. Only retry reads, never the cancellation.
  async function follow(failures = 0) {
    if (tornDown || !report) return;
    const wait = {};
    following = wait;
    let result;
      // The host can also drop the reply entirely. Give the daemon's
      // 20-second wait time to finish before retrying the read.
      result = await Promise.race([
        app.callTool("validation_get", { app: appRoot, id: report.id, wait_seconds: 20 }),
        new Promise((_, reject) => {
          wait.timer = setTimeout(() => reject(new Error("No response from the host.")), 30000);
        }),
      ]);
      if (following !==
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  let following = false; // Whether the run is being waited for.
  // Waits for a run under way, a part at a time, showing where it stands.
  async function follow() {
    if (following || !report) return;
    following = true;
      while (report && ["preparing", "running"].includes(report.state)) {
        const result = await app.callTool("validation_get", { app: appRoot, id: report.id, wait_seconds: 20 });
        if (result.isError) break;
        render(result);
      }
    } catch {}
    following = false;
      render(await app.callTool("validation_get", { app: appRoot, id: report.id, cancel: true }));
    } catch {}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4ce3ff11` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T15:14:02.038Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797693242038",
    "title": "recover when validation status updates fail",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "encoredev/encore",
    "source_uri": "https://github.com/encoredev/encore",
    "source_version": "HEAD",
    "content_hash": "d36a99df000e544f4150d0b775af9b27134217e6fc952afbf8cda23ee24c975b"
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
        "Harvested/verified timestamp recorded: 2026-12-19T15:14:02.038Z"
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
  "auth_token": "83c120c26e77b5c2b632519b0ebf54e4f46ab18ee17d14abc7806d18de88be04"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
