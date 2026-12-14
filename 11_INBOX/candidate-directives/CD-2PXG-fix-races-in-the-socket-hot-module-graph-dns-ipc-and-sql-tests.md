# Candidate Directive: [CD-2PXG] fix races in the socket, hot, module graph, DNS, IPC and SQL tests

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh/bun",
  "source_url": "https://github.com/oven-sh/bun",
  "source_version": "56aa7999",
  "license": "NOASSERTION",
  "timestamp": "2026-12-14T11:05:53.860Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oven-sh-bun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh/bun](https://github.com/oven-sh/bun) (Revision: `56aa7999`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-14T11:05:53.860Z`  
> **Learning ID**: `learn-github-oven-sh-bun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `test/aot/heavy-test-files-run-apart.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `58a80c85`: test: fix races in the socket, hot, module graph, DNS, IPC and SQL tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `test/aot/heavy-test-files-run-apart.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
const sayWorker = (name: string) =>
  `appendFileSync(process.env.TRAIL, "worker" + process.env.BUN_TEST_WORKER_ID + " ${name}\\n");`;

        fileThatTakes(
          name,
          records[name].waitsFor ? 0 : records[name].milliseconds,
          sayWorker(name) + waitFor(records[name].waitsFor),
        ),
  const lines = readFileSync(trail, "utf8").trim().split("\n");
  return {
    trail: lines.filter(line => !line.startsWith("worker")),
    filesOf: (worker: number) =>
      lines.filter(line => line.startsWith(`worker${worker} `)).map(line => line.split(" ")[1]),
  };
    const { trail } = await trailOf(records, words, "--parallel=6");
  const { filesOf } = await trailOf(
      heavy: { milliseconds: 1500, megabytes: 3000, waitsFor: "a" },
  // by time, and of what does not fit the lightest goes first. The second worker is started when the first has a file.
  expect([filesOf(1), filesOf(2)]).toEqual([["heavy"], ["c", "d", "e", "b", "a"]]);
        writeFileSync("begun", "");
  const untilThereIs = async (file: string) => {
    const deadline = performance.now() + 30_000;
    while (!existsSync(join(String(dir), file))) {
      if (performance.now() > deadline) throw new E
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        fileThatTakes(name, records[name].milliseconds, waitFor(records[name].waitsFor)),
  return readFileSync(trail, "utf8").trim().split("\n");
    const trail = await trailOf(records, words, "--parallel=6");
  const trail = await trailOf(
      heavy: { milliseconds: 1500, megabytes: 3000, waitsFor: "b" },
  // by time, and of what does not fit the lightest goes first.
  expect(trail.filter(line => line.startsWith("start"))).toEqual([
    "start heavy",
    "start c",
    "start d",
    "start e",
    "start b",
    "start a",
  ]);
      proc
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `58a80c85` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T11:05:53.858Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797246353858",
    "title": "fix races in the socket, hot, module graph, DNS, IPC and SQL tests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oven-sh/bun",
    "source_uri": "https://github.com/oven-sh/bun",
    "source_version": "HEAD",
    "content_hash": "ad6f1063e6ecf7cda6bad3253b3aa74c645091303c837e5a91576db735c9c79a"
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
        "Harvested/verified timestamp recorded: 2026-12-14T11:05:53.858Z"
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
  "auth_token": "e4e8db0e793191bae4a54e44fc182493f9f9baa8619c49dc7f2e058a88756cfb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
