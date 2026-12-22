# Candidate Directive: [CD-K574] Answer an unchanged build from a record

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc/blaze",
  "source_url": "https://github.com/indexable-inc/blaze",
  "source_version": "b62f24d6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T23:40:38.608Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-indexable-inc-blaze",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc/blaze](https://github.com/indexable-inc/blaze) (Revision: `b62f24d6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T23:40:38.608Z`  
> **Learning ID**: `learn-github-indexable-inc-blaze`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `compiler/src/project/commands.zig`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c2a8ec9a`: Answer an unchanged build from a record. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `compiler/src/project/commands.zig`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
pub const From = union(enum) {
    /// These, and `error.Unchanged` when an earlier build wrote the same programs and all is as it was then.
    built: *Built,
};

const Built = struct {
    /// All that decides which programs there are, apart from the package.
    what: S,
    /// Set with `error.Unchanged`.
    dir: S = "",
    alone: bool = false,
    programs: []const S = &.{},
    const what: ?S = switch (from) {
        .kept => "",
        .built => |b| b.what,
        .fresh, .verdicts => null,
    };
    if (what) |build_of| if (!builtin.is_test) {
        record.* = .of(io, home, below.key, try @import("../store/artifact_cache.zig").compilerId(io), &ready, dir, file, build_of);
            .yes => {
                if (from == .built) {
                    from.built.dir = dir;
                    from.built.alone = file != null;
                    from.built.programs = record.programs;
                }
                return error.Unchanged;
            },
    };
        if (from == .kept) if (settling) |s| {
        };
    if (l.report.status() == 0 and lacks.len == 0) if (l.settling) |s| s.record.keep(a, l.library.?.uses, s.witness, try l.package.made(a), null) catch
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
pub const From = enum {
    if (from == .kept and !builtin.is_test) {
        record.* = .of(io, home, below.key, try @import("../store/artifact_cache.zig").compilerId(io), &ready, dir, file);
            .yes => return error.Unchanged,
    }
        if (settling) |s| {
        }
    if (l.report.status() == 0 and lacks.len == 0) if (l.settling) |s| s.record.keep(a, l.library.?.uses, s.witness, try l.package.made(a)) catch |err| try w.print("the next check reads all of this again, because its record is not written: {t}\n", .{err});
    const l = load(a, io, lib, o.dir, target, workers, w, .verdicts, o.tests) catch |err| {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c2a8ec9a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T23:40:38.606Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797982838606",
    "title": "Answer an unchanged build from a record",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "indexable-inc/blaze",
    "source_uri": "https://github.com/indexable-inc/blaze",
    "source_version": "HEAD",
    "content_hash": "1553e49b98b2431b10d09b7363242ceda260af4b48f681c750fd9c4052b52ab4"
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
        "Harvested/verified timestamp recorded: 2026-12-22T23:40:38.606Z"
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
  "auth_token": "1b6d0dd382f78cba1c2fe029926785229bff7d5acca3305d1e058296705a91d3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
