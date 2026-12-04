# Candidate Directive: [CD-X9NR] docs(readme): document v0.3.4 supply-chain and atomic-commit security features a

<!-- PROVENANCE_START
{
  "source_repository": "ink-q-agy-fast-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T06:05:00.933Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ink-q-agy-fast-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ink-q-agy-fast-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T06:05:00.933Z`  
> **Learning ID**: `LEARN-EVO-ink-q-agy-fast-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.ja.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in INK-Q/agy-fast. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b937f486`: docs(readme): document v0.3.4 supply-chain and atomic-commit security features across all READMEs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.ja.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- **入れ替え前に検証（更新時）：** 注釈付きタグ（`^{}`）を実際のコミット SHA に展開し、`knownTagCommits` を固定して強制再タグ／乗っ取りリリースを拒否（`--force` 指定時も含む）。隔離されたステージングディレクトリへ LF 正規化でクローンし、クローン後の `HEAD` をフェイルクローズ検証および GitHub Release の `SHA256SUMS.txt` ダイジェスト照合、さらに**ライブ MCP スモークテスト**を実行したうえでランタイムファイルをアトミックに置き換えます。破損や改ざんのあるリリースは自動的に拒否され、ユーザーが作成した `rules/AGENTS.local.md` は保持されます（Antigravity が読み込むよう、`---\ntrigger: always_on\n---` の YAML フロントマターを追加してください。`git clone` インストールでは gitignore されます）。
- **ワークスペース書き込み境界、`.git` ガード、安全なアトミックコミット：** `apply_edits` はデフォルトで書き込みと `verify.cwd` をワークスペースの `cwd` 内に強制し（`../`、外部の絶対パス、シンボリックリンク／ディレクトリ・シンボリックリンクによる脱出、`.git` の内部メタデータをブロック。`AGY_FAST_ALLOW_OUTSIDE_CWD=1` で明示的にオプトアウト可）、プロセス内のコミットを直列化して書き込み前の外部変更やシンボリックリンクすり替えを拒否します。さらに `rules/AGENTS.md` は読み取り専用の Plan Mode での書き込みツールの呼び出しを禁止します。
- **タグ乗っ取り対策、`SHA256SUMS.txt` 検証、SLSA ビルド来歴（`v0.3.4+`）：** バックグラウンド更新チェックはデフォルトで **`notify` のみ**（`auto` はオプトイン、`off` はすべてのネットワーク確認を無効化）とし、対象コミット SHA と GitHub 比較 diff URL を表示します。更新時は注釈付きタグ（`^{}`）を展開し `knownTagCommits` を固定して強制再タグ／乗っ取りリリースを拒否（`--force` でも拒否）、クローン後の `HEAD` をフェイルクローズ検証、Release の `SHA256SUMS.txt` ダイジェストを定数時間 `timingSafeEqual` で照合します（Windows でも LF 固定クローン。厳格モードは `AGY_FAST_REQUIRE_CHECKSUMS=1`）。CI／Release ワークフローは全 
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
- **入れ替え前に検証（更新時）：** 隔離されたステージングディレクトリにクローンし、**ライブ MCP スモークテスト**を実行して、ランタイムファイルをアトミックに置き換えます。壊れたリリースは自動的に拒否され、ユーザーが作成した `rules/AGENTS.local.md` は保持されます（Antigravity が読み込むよう、`---\ntrigger: always_on\n---` の YAML フロントマターを追加してください。`git clone` インストールでは gitignore されます）。
- **ワークスペースの書き込み境界と `.git` ガード：** `apply_edits` はデフォルトで書き込みと `verify.cwd` をワークスペースの `cwd` 内に強制し（`../`、外部の絶対パス、シンボリックリンクによる脱出、`.git` の内部メタデータをブロック。`AGY_FAST_ALLOW_OUTSIDE_CWD=1` で明示的にオプトアウト可）、`rules/AGENTS.md` は読み取り専用の Plan Mode での書き込みツールの呼び出しを禁止します。
- **無言のリモートコード置き換えなし：** バックグラウンド更新チェックはデフォルトで **`notify` のみ**（`auto` はオプトイン、`off` はすべてのネットワーク確認を無効化）。
- **ステップごとにブロックするフックはゼロ：** `PreToolUse`、`PostToolUse`、`PreInvocation`、`PostInvocation`、`Stop` のフックは登録しません。
- **フェイルオープンな起動フック：** ディレクトリが読めない場合や stdin が不正な場合、`SessionStart` は `{}` を返してクリーンに終了します — セッションをブロックすることは決してありません。
- **ローカルファーストで監査可能：** 5つの MCP ツールとベンチマーク CLI はすべて100%ローカルで動作し、コードやトランスクリプトのアップロードはゼロです。同梱の `dist/*.mjs` バンドルは非圧縮の ESM で、実行されるすべての行を直接監査できます。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b937f486` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T06:05:01.091Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796364301091",
    "title": "docs(readme): document v0.3.4 supply-chain and atomic-commit security features a",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ink-q-agy-fast-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "826c4a26166b42cb05b9496ecffbce269fae057ee1df954d4f172266350b2df2"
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
        "Harvested/verified timestamp recorded: 2026-12-04T06:05:01.092Z"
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
  "auth_token": "666f9dbf02a4cd914942059577992ba7611e5c83b646f1b82339c702cd768af9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
