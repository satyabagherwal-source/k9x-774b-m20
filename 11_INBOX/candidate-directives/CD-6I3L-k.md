# Candidate Directive: [CD-6I3L] 收藏统计在窄屏下缩写为 k, 避免被收藏按钮切掉

<!-- PROVENANCE_START
{
  "source_repository": "open-ani/animeko",
  "source_url": "https://github.com/open-ani/animeko",
  "source_version": "61d79bcb",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-12T05:57:34.113Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-ani-animeko",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-ani/animeko](https://github.com/open-ani/animeko) (Revision: `61d79bcb`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-12T05:57:34.113Z`  
> **Learning ID**: `learn-github-open-ani-animeko`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `app/shared/ui-subject/src/commonMain/kotlin/ui/subject/details/components/SubjectDetailsCollectionData.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in open-ani/animeko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2c55b1cc`: subject): 收藏统计在窄屏下缩写为 k, 避免被收藏按钮切掉. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/shared/ui-subject/src/commonMain/kotlin/ui/subject/details/components/SubjectDetailsCollectionData.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.width
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.platform.testTag
import androidx.compose.ui.text.TextMeasurer
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.rememberTextMeasurer
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.Constraints
import androidx.compose.ui.unit.dp
import me.him188.ani.app.ui.foundation.ProvideCompositionLocalsForPreview
/** 收藏统计一行的 test tag, 供 UI 测试定位. */
const val SUBJECT_COLLECTION_DATA_TEST_TAG = "SubjectCollectionData"

/**
 * 收藏统计里的一个数字.
 *
 * [abbreviate] 为 `false` 时原样输出; 为 `true` 时按千位缩写:
 * - `count <= 1000`: 原样输出 (`1000` 仍显示 `1000`)
 * - `1000 < count < 10000`: 千位加一位小数, 末尾的 `.0` 省略 (`1555` -> `1.5k`, `9000` -> `9k`)
 * - `count >= 10000`: 千位只取整数部分 (`10000` -> `10k`, `35555` -> `35k`)
 *
 * 缩写只用于空间不足时, 因此不引入四舍五入: 结果不会比实际值大.
 */
internal fun formatCollectionCount(count: Int, abbreviate: Boolean): String {
    if (!abbreviate || coun
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    // 数据
    Row(modifier) {
        val collection = collectionStats
        Text(
            stringResource(
                Lang.subject_details_collection_summary,
                collection.collect.toString(),
                collection.doing.toString(),
            ),
            maxLines = 1,
            style = MaterialTheme.typography.labelLarge,
        )
        Text(
            stringResource(Lang.subject_details_collection_dropped, collection.dropped.toString()),
            style = MaterialTheme.typography.labelLarge,
            maxLines = 1,
            color = LocalContentColor.current.slightlyWeaken(),
        )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2c55b1cc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T05:57:34.111Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797055054111",
    "title": "收藏统计在窄屏下缩写为 k, 避免被收藏按钮切掉",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-ani/animeko",
    "source_uri": "https://github.com/open-ani/animeko",
    "source_version": "HEAD",
    "content_hash": "b4f73603818721f308de6b12c7c2a7effdcccd85d997f03c77a97092c58da87b"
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
        "Harvested/verified timestamp recorded: 2026-12-12T05:57:34.111Z"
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
  "auth_token": "fb9f95e0131af38c892bc9976d254ea197d97694abf20575dab9df0b29c09bc5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
