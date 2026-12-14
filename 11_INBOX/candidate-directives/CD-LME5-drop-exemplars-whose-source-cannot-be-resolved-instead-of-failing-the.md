# Candidate Directive: [CD-LME5] drop exemplars whose source cannot be resolved instead of failing the

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "bc2e1c1c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T02:00:43.421Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `bc2e1c1c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T02:00:43.421Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/operator/src/insert.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bc2e1c1c`: operator): drop exemplars whose source cannot be resolved instead of failing the batch. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/operator/src/insert.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    ///
    /// Exemplars whose source cannot be resolved, or whose inherited tags the destination
    /// lacks, are dropped instead of failing the batch. Drops are counted only once the
    /// write succeeds, so a client retrying a failed request does not count them again. When
    /// the output carries write completions, as confirmed writes do, the drops are counted
    /// once those completions are awaited and report no error.
        mut exemplars: ExemplarBatch,
            return meter_empty_exemplar_write(&ctx).await;
        let mut drops = ExemplarDrops {
            unresolved_source: exemplars
                .retain(|exemplar| resolved_table_ids.contains_key(exemplar.metric.as_ref())),
            missing_destination_tag: 0,
        };
        if exemplars.is_empty() {
            return Ok(drops.record_on_success(meter_empty_exemplar_write(&ctx).await?));
        }
        let missing_tags = exemplars
            .distinct_tags()
            .iter()
            .filter(|tag| !destination.meta.schema.contains_column(tag.as_str()))
            .cloned()
            .collect::<BTreeSet<_>>();
        if !missing_tags.is_empty() {
            debug!(
                "D
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        exemplars: ExemplarBatch,
            let catalog = ctx.current_catalog();
            let schema = ctx.current_schema();
            let metered = InstantAndNormalInsertRequests::default();
            let write_cost = write_meter!(
                catalog,
                schema.clone(),
                metered,
                ctx.write_rows_to_admit(catalog, &schema, 0),
                ctx.channel() as u8
            )
            .await
            .context(WriteRejectedSnafu)?;
            return Ok(Output::new(
                OutputData::AffectedRows(0),
                OutputMeta::new_with_cost(write_cost as _),
            ));
        self.execute_exemplar_write(
            exemplars,
            resolved_table_ids,
            destination,
            !instant_table_ids.is_empty(),
            ctx,
        )
        .await
                let table = self
                    .with_context(|| InvalidInsertRequestSnafu {
                        reason: format!(
                            "exemplar source {name} must be an existing logical metric-engine table"
                        ),
                    })?;
            ensure!(
                inf
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bc2e1c1c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T02:00:43.420Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797213643419",
    "title": "drop exemplars whose source cannot be resolved instead of failing the",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GreptimeTeam/greptimedb",
    "source_uri": "https://github.com/GreptimeTeam/greptimedb",
    "source_version": "HEAD",
    "content_hash": "2e950180b0db0ce89845824cdaa04c3bdc5ddc3e27a1ed22603e31144fda0cb5"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T02:00:43.420Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "05548eca432d961e80c4811ce1d8085fff5b5a102d534f5ffbd5a6ab3b1aed74"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
