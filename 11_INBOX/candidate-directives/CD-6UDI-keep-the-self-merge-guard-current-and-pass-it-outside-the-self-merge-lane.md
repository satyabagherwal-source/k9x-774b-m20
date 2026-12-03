# Candidate Directive: [CD-6UDI] keep the self-merge guard current and pass it outside the self-merge lane

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires/agent-of-empires",
  "source_url": "https://github.com/agent-of-empires/agent-of-empires",
  "source_version": "92f5506f",
  "license": "MIT",
  "timestamp": "2026-12-03T09:40:44.742Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-agent-of-empires-agent-of-empires",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) (Revision: `92f5506f`).  
> **License**: MIT | **Timestamp**: `2026-12-03T09:40:44.742Z`  
> **Learning ID**: `learn-github-agent-of-empires-agent-of-empires`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/scripts/self-merge-guard.cjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4e3210d2`: ci): keep the self-merge guard current and pass it outside the self-merge lane. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/scripts/self-merge-guard.cjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
// skip approval as the merging user, so the self-merge lane (a SELF_MERGER PR
// with a fix, test or docs title) needs this check to stand in for review.
// Outside the lane the check passes and the ordinary code-owner review rule
// applies, except when SELF_MERGER enqueues the PR, the PR changes CI or the
// guard, or its file list is truncated: the merge_group run executes the PR's
// own workflow files and the bypass would let it merge unapproved, so the
// approval is required. Inside the lane, the check lists what is missing.
const RELAY_NAME = 'Self-merge guard relay';
const ACTIONS_APP_ID = 15368;
// Marks results the rerun workflow posts for heads without a guard job.
const POSTED_ID = 'self-merge-guard-posted';
const inLane = (author, title) => author === SELF_MERGER && LANE_TITLE.test(title);

  changedFiles, codeowners, enqueuer }) {
  const lane = inLane(author, title);
  // The files API stops at 3000 entries; an unseen path could be protected.
  const truncated = listedFiles < changedFiles;
  const gatePath = lane ? undefined : files.find(p =>
    p.startsWith('.github/workflows/') || GUARDED_PATHS.some(g => p.startsWith(g)));
  if (!lane && enqueuer !== SELF_MERGER
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// skip approval as the merging user, whoever wrote the PR, so this check
// demands a code-owner approval unless the PR qualifies for the lane.
  changedFiles, codeowners }) {

  if (author !== SELF_MERGER) {
    return [...failures, `needs a code-owner approval from a writer on head ${headSha}`];
  }
  if (!LANE_TITLE.test(title)) {
    failures.push(`title "${title}" is not a fix, test or docs conventional title`);
  // The files API stops at 3000 entries; an unseen path could be protected.
  if (listedFiles < changedFiles) {
// `codeowners` defaults to the trusted base checkout's copy.
async function run({ github, context, core, codeowners = fs.readFileSync('.github/CODEOWNERS', 'utf8') }) {
  const number = context.eventName === 'merge_group'
    ? queuedPr(context.payload.merge_group.head_ref)
    : context.payload.pull_request.number;
  if (number === null) {
    core.setFailed(`Unrecognized merge group ref ${context.payload.merge_group.head_ref}`);
    return;
  }
  // Read live state: a re-run reuses the original event payload.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4e3210d2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T09:40:44.740Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796290844740",
    "title": "keep the self-merge guard current and pass it outside the self-merge lane",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "agent-of-empires/agent-of-empires",
    "source_uri": "https://github.com/agent-of-empires/agent-of-empires",
    "source_version": "HEAD",
    "content_hash": "f12b5d4dd0463a7a336822fce5879039c2c0760139174a61c04a396f598324af"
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
        "Harvested/verified timestamp recorded: 2026-12-03T09:40:44.740Z"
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
  "auth_token": "56b685bf148952cea1f61b1e643dc0ffa26c47ef1c9e666d4094c96595d8f3a3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
