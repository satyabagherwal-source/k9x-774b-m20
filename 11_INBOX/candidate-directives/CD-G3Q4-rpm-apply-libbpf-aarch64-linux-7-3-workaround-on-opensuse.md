# Candidate Directive: [CD-G3Q4] rpm): apply libbpf aarch64 Linux 7.3 workaround on openSUSE

<!-- PROVENANCE_START
{
  "source_repository": "domcyrus-rustnet-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T04:24:20.822Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-domcyrus-rustnet-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [domcyrus-rustnet-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T04:24:20.822Z`  
> **Learning ID**: `LEARN-EVO-domcyrus-rustnet-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rpm/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in domcyrus/rustnet. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `73d99fe2`: rpm): apply libbpf aarch64 Linux 7.3 workaround on openSUSE. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rpm/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
The [spec](rustnet.spec) builds the tagged release. Starting with `1.7.0-2`
(extended to openSUSE in `1.8.0-2`), it includes a Fedora and openSUSE aarch64
build workaround for libbpf 1.7.0: its private `linux/types.h` lacks the
`__s128` and `__u128` types required by Linux 7.3 headers.
`LIBBPF_SYS_EXTRA_CFLAGS` includes the upstream-compatible typedefs only while
compiling libbpf-sys, preserving any existing extra flags (and is exported in
openSUSE's `%install` phase too so `%{cargo_install}` does not rebuild
libbpf-sys without the header).
[spec 文件](rustnet.spec) 构建带版本标签的发布源码。从 `1.7.0-2` 起（并在 `1.8.0-2`
扩展到 openSUSE），其中包含针对 Fedora 与 openSUSE aarch64 的 libbpf 1.7.0
构建兼容措施：其私有 `linux/types.h` 缺少 Linux 7.3 头文件所需的 `__s128` 和
`__u128` 类型。通过 `LIBBPF_SYS_EXTRA_CFLAGS`，仅在编译 libbpf-sys 时包含与上游一致的类型定义，并保留已有的额外编译参数（在 openSUSE 的 `%install` 阶段也会导出相同的环境变量，以避免 `%{cargo_install}` 在缺少该头文件的情况下重新编译 libbpf-sys）。
[spec ファイル](rustnet.spec) はリリースタグのソースをビルドします。`1.7.0-2` 以降
（`1.8.0-2` で openSUSE にも適用）、Fedora および openSUSE aarch64 向けに
libbpf 1.7.0 のビルド互換処理を含めています。同梱の `linux/types.h` には Linux 7.3
のヘッダーが必要とする `__s128` と `__u128` がありません。`LIBBPF_SYS_EXTRA_CFLAGS`
で既存の追加フラグを保持しつつ、libbpf-sys のコンパイル時だけ上流と同じ型定義を読み込みま
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
The [spec](rustnet.spec) builds the tagged release. Starting with `1.7.0-2`, it
includes a Fedora aarch64 build workaround for libbpf 1.7.0: its private
`linux/types.h` lacks the `__s128` and `__u128` types required by Linux 7.3
headers. `LIBBPF_SYS_EXTRA_CFLAGS` includes the upstream-compatible typedefs
only while compiling libbpf-sys, preserving any existing extra flags.
[spec 文件](rustnet.spec) 构建带版本标签的发布源码。从 `1.7.0-2` 起，其中包含针对
Fedora aarch64 的 libbpf 1.7.0 构建兼容措施：其私有 `linux/types.h` 缺少
Linux 7.3 头文件所需的 `__s128` 和 `__u128` 类型。通过
`LIBBPF_SYS_EXTRA_CFLAGS`，仅在编译 libbpf-sys 时包含与上游一致的类型定义，
并保留已有的额外编译参数。
[spec ファイル](rustnet.spec) はリリースタグのソースをビルドします。`1.7.0-2` 以降、
Fedora aarch64 向けに libbpf 1.7.0 のビルド互換処理を含めています。
同梱の `linux/types.h` には Linux 7.3 のヘッダーが必要とする `__s128` と
`__u128` がありません。`LIBBPF_SYS_EXTRA_CFLAGS` で既存の追加フラグを保持し、

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T04:24:20.952Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796185460952",
    "title": "rpm): apply libbpf aarch64 Linux 7.3 workaround on openSUSE",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "domcyrus-rustnet-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c8bb344c32fe11d2de11778933e9a29f2ae4a4985b64cc1d4cece84903fece15"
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
        "Harvested/verified timestamp recorded: 2026-12-02T04:24:20.953Z"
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
  "auth_token": "454ce7c1aae54229358fc729e46983e27e364ad5547fe86255e6bed6a1862408"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
