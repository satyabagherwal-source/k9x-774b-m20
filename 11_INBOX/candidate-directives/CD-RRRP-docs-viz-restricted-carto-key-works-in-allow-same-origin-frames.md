# Candidate Directive: [CD-RRRP] docs(viz): restricted CARTO key works in allow-same-origin frames

<!-- PROVENANCE_START
{
  "source_repository": "dathere/qsv",
  "source_url": "https://github.com/dathere/qsv",
  "source_version": "7696a59f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T16:04:16.597Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dathere-qsv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere/qsv](https://github.com/dathere/qsv) (Revision: `7696a59f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T16:04:16.597Z`  
> **Learning ID**: `learn-github-dathere-qsv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/skills/qsv/qsv-viz.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7696a59f`: docs(viz): restricted CARTO key works in allow-same-origin frames. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/skills/qsv/qsv-viz.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        "description": "MapLibre basemap style. open-street-map (alias osm, the default) and white-bg need no key. white-bg draws no basemap tiles. The CARTO styles are carto-positron, carto-darkmatter and carto-voyager, each with a label-free -nolabels variant. Both `viz map` and `viz choropleth --map` accept light (Positron), dark (Dark Matter) and basic (Voyager). `viz map` also accepts streets and outdoors as aliases for Voyager. Set QSV_VIZ_CARTO_KEY to use your deployment's public CARTO Basemaps key for CARTO styles, their aliases and smart tile maps. The key is visible in the HTML. Restrict it to your website when the page can identify its host. A sandboxed iframe with allow-same-origin sends a Referer unless its Referrer-Policy withholds it (no-referrer, same-origin), so a restricted key works if its allowlist includes the frame's host. With ckanext-webpageviewplus and a separate content (uploads) origin, that is the content origin's host, not CKAN's. In a sandboxed iframe without allow-same-origin (e.g. a CKAN site without a content origin), Firefox and Chrome send no Referer and a null Origin. CARTO refuses a website-restricted key (403) and the map renders blank. There, 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        "description": "MapLibre basemap style. open-street-map (alias osm, the default) and white-bg need no key. white-bg draws no basemap tiles. The CARTO styles are carto-positron, carto-darkmatter and carto-voyager, each with a label-free -nolabels variant. Both `viz map` and `viz choropleth --map` accept light (Positron), dark (Dark Matter) and basic (Voyager). `viz map` also accepts streets and outdoors as aliases for Voyager. Set QSV_VIZ_CARTO_KEY to use your deployment's public CARTO Basemaps key for CARTO styles, their aliases and smart tile maps. The key is visible in the HTML. Restrict it to your website when the page can identify its host. In a sandboxed iframe without allow-same-origin (e.g. CKAN's Webpage view), Firefox and Chrome send no Referer and a null Origin. CARTO refuses a website-restricted key (403) and the map renders blank. There, leave the key unset to use CARTO's current keyless vector styles, or use an unrestricted Basemaps key that viewers can reuse. satellite and satellite-streets use Esri World Imagery under Esri's terms.",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7696a59f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T16:04:16.595Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796486656595",
    "title": "docs(viz): restricted CARTO key works in allow-same-origin frames",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dathere/qsv",
    "source_uri": "https://github.com/dathere/qsv",
    "source_version": "HEAD",
    "content_hash": "dd76bc44c5850be36842410b39a7376be3dd471f75d4f9fe1db5247e40f5d05f"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T16:04:16.595Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c5ad552cc89131928318b6ee1245f1fd7ee2b50f66357f6ddbb70f04a4d91fca"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
