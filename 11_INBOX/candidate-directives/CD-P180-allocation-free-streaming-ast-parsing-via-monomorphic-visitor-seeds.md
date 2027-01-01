# Candidate Directive: [CD-P180] Allocation-Free Streaming AST Parsing via Monomorphic Visitor Seeds

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:05:21.016Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:05:21.016Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing multi-megabyte/gigabyte structured exports or bulk operational logs where only specific nested fields are needed, parsers MUST NOT deserialize into intermediate untyped Document Object Models (`serde_json::Value`). Instead, parsers MUST implement state-accumulating deserializer visitors (`serde::de::DeserializeSeed` and `Visitor`) that consume fields via single-pass token streaming and explicitly discard unwanted payloads using zero-allocation placeholders (`serde::de::IgnoredAny`).

**WHY**:
Deserializing a 500 MB Telegram chat history export or JSON log dump into `serde_json::Value` allocates tens of millions of heap nodes (`Value::Object`, `Value::Array`, `Value::String`), easily triggering multi-gigabyte memory spikes and causing Out-Of-Memory (OOM) aborts in CLI or agent worker processes. Streaming visitor seeds operate in $O(1)$ memory overhead relative to input size, achieving up to a 10x throughput increase.

**WHEN TO APPLY**:
Extracting tabular data, message ID lists, or specific records from large JSON, YAML, or CBOR streams produced by chat logs, analytics events, or data warehouse dumps.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{BufReader, Read};
use serde::de::{self, DeserializeSeed, IgnoredAny, MapAccess, SeqAccess, Visitor};

pub struct MessageIdStreamer;

impl MessageIdStreamer {
    pub fn collect_ids<R: Read>(reader: R) -> Result<Vec<i32>, String> {
        let mut de = serde_json::Deserializer::from_reader(BufReader::new(reader));
        let mut ids = Vec::new();
        let mut seed = RootSeed { ids: &mut ids };
        seed.deserialize(&mut de).map_err(|e| e.to_string())?;
        Ok(ids)
    }
}

struct RootSeed<'a> {
    ids: &'a mut Vec<i32>,
}

impl<'de> DeserializeSeed<'de> for RootSeed<'_> {
    type Value = ();
    fn deserialize<D>(self, deserializer: D) -> Result<(), D::Error>
    where
        D: de::Deserializer<'de>,
    {
        deserializer.deserialize_map(RootVisitor { ids: self.ids })
    }
}

struct RootVisitor<'a> {
    ids: &'a mut Vec<i32>,
}

impl<'de> Visitor<'de> for RootVisitor<'_> {
    type Value = ();
    fn expecting(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        f.write_str("a top-level export JSON object")
    }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:05:21.263Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794321263",
    "title": "Allocation-Free Streaming AST Parsing via Monomorphic Visitor Seeds",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8060e752ef0b946bd41c8d85599a80819de768f08a1c8d4f32c98335b193f52b"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2027-01-01T09:05:21.263Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "b41a5c0f804e39d9c01d6d4961e62272b27eb0bb721d706e2104baaf60e116c4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
