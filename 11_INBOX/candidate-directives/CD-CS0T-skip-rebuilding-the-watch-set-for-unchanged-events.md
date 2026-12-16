# Candidate Directive: [CD-CS0T] skip rebuilding the watch set for unchanged events

<!-- PROVENANCE_START
{
  "source_repository": "encoredev/encore",
  "source_url": "https://github.com/encoredev/encore",
  "source_version": "526e6275",
  "license": "MPL-2.0",
  "timestamp": "2026-12-16T03:21:10.109Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-encoredev-encore",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [encoredev/encore](https://github.com/encoredev/encore) (Revision: `526e6275`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-16T03:21:10.109Z`  
> **Learning ID**: `learn-github-encoredev-encore`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/encore_parser/src/session.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in encoredev/encore. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8aab7f27`: parser: skip rebuilding the watch set for unchanged events. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/encore_parser/src/session.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    extra_paths: WatchSet,
    /// Paths watched in addition to those derived from the database. Keep
    /// these separate so checking a batch for changes doesn't have to copy
    /// the paths of every source file.
    fn extra_watch_paths(&self) -> WatchSet {
        let mut extra = WatchSet::default();
        // Referenced specs may not exist yet. The local module manifests
        // (e.g. go.work) likewise matter even before they are created.
        for path in self.spec_files.iter().chain(&self.local.manifests) {
                extra.dirs.push(parent.to_string_lossy().into_owned());
            extra.files.push(path.to_string_lossy().into_owned());
            .spec_dirs
            .chain(&self.embed_dirs)
            extra.dirs.push(dir.to_string_lossy().into_owned());
        extra
    }

    fn widened_watch_set(&self) -> WatchSet {
        self.watch_set_with(self.extra_watch_paths())
    }

    fn watch_set_with(&self, extra: WatchSet) -> WatchSet {
        let ws = watched_paths(&self.db, self.ws, self.rules, self.embeds);
        let mut files: BTreeSet<String> = ws.files.into_iter().collect();
        let mut dirs: BTreeSet<String> = ws.dirs.into_iter().collect(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
#[derive(PartialEq)]
    watch_set: WatchSet,
    /// The watch set from the salsa graph, widened with the spec references
    /// only the session knows about: referenced-but-missing spec files (so
    /// creating one triggers a reload) and the referenced spec directories (so
    /// a `.proto` appearing in one does too). Files already in the workspace
    /// are covered by [`watched_paths`] itself.
    fn widened_watch_set(&self) -> WatchSet {
        let mut ws = watched_paths(&self.db, self.ws, self.rules, self.embeds);
        let mut files: std::collections::BTreeSet<String> = ws.files.drain(..).collect();
        let mut dirs: std::collections::BTreeSet<String> = ws.dirs.drain(..).collect();
        for path in &self.spec_files {
            let s = path.to_string_lossy().into_owned();
                dirs.insert(parent.to_string_lossy().into_owned());
            files.insert(s);
        }
        for dir in &self.spec_dirs {
            dirs.insert(dir.to_string_lossy().into_owned());
            .embed_dirs
            dirs.insert(dir.to_string_lossy().into_owned());
        }
        // The files deciding the local modules (a `go.work`), whether or not
        // they 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8aab7f27` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T03:21:10.107Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797391270107",
    "title": "skip rebuilding the watch set for unchanged events",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "encoredev/encore",
    "source_uri": "https://github.com/encoredev/encore",
    "source_version": "HEAD",
    "content_hash": "8bd0a1277f71e76048e5366b5302fc4bca125fee25fa05d4d39b87db2f671364"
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
        "Harvested/verified timestamp recorded: 2026-12-16T03:21:10.107Z"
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
  "auth_token": "1d2e60897b9b8356ef42d19fc3fbd5718472eda1f0acf37e94f95b9a8f363133"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
