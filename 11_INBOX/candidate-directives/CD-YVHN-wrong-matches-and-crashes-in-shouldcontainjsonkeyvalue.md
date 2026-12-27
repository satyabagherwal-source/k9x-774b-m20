# Candidate Directive: [CD-YVHN] wrong matches and crashes in shouldContainJsonKeyValue

<!-- PROVENANCE_START
{
  "source_repository": "kotest/kotest",
  "source_url": "https://github.com/kotest/kotest",
  "source_version": "92c1a305",
  "license": "Apache-2.0",
  "timestamp": "2026-12-27T17:14:32.555Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kotest-kotest",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kotest/kotest](https://github.com/kotest/kotest) (Revision: `92c1a305`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-27T17:14:32.555Z`  
> **Learning ID**: `learn-github-kotest-kotest`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `kotest-assertions/kotest-assertions-json/src/jvmMain/kotlin/io/kotest/assertions/json/keyvalues.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kotest/kotest. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9cf04f64`: wrong matches and crashes in shouldContainJsonKeyValue. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `kotest-assertions/kotest-assertions-json/src/jvmMain/kotlin/io/kotest/assertions/json/keyvalues.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import com.jayway.jsonpath.spi.mapper.MappingException
      // read only once, because a path with append() changes the document
      val extractedValue = parsedJson.read<Any?>(path)
      val configuration = parsedJson.configuration()
      val rawValue = configuration.jsonProvider().unwrap(extractedValue)
      val convertedValue = try {
         configuration.mappingProvider().map(extractedValue, tClass, configuration)
      } catch (e: MappingException) {
         if (isJsonType(tClass)) rawValue else throw e
      } catch (e: IncompatibleClassChangeError) { // json-smart, when it maps a JSON object to a class such as Integer
         if (isJsonType(tClass)) rawValue else throw e
      }
      ExtractedValue(if (isNarrowed(rawValue, convertedValue)) rawValue else convertedValue)
/**
 * A value that cannot be read as one of these types is a mismatch. For other types, JsonPath may just not know how to
 * create them, so its error is kept.
 */
private fun isJsonType(tClass: Class<*>): Boolean =
   Number::class.java.isAssignableFrom(tClass) || tClass == String::class.java ||
      tClass == Boolean::class.javaObjectType || tClass == List::class.java || tClass == Map::class.java 
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
      val extractedValue = parsedJson.read(path, tClass)
      ExtractedValue(extractedValue)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9cf04f64` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T17:14:32.553Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798391672553",
    "title": "wrong matches and crashes in shouldContainJsonKeyValue",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kotest/kotest",
    "source_uri": "https://github.com/kotest/kotest",
    "source_version": "HEAD",
    "content_hash": "488755e0b2a10e19b3276145f5fabf8470a25ad40de742c12c5b4f73580d125f"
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
        "Harvested/verified timestamp recorded: 2026-12-27T17:14:32.553Z"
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
  "auth_token": "1f6e2103291e18ff2aced2d834dff9e564380b4399f888e75e615fba974195cb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
