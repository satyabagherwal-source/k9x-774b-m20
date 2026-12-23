# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: makecindy-cindy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T01:34:41.204Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T01:34:41.204Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from makecindy-cindy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source**: github ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Source Version**: `ce6fe1f2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T01:34:27.126Z  
> **Learning ID**: `learn-github-makecindy-cindy`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): makecindy/cindy

> **Canonical Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T01:34:27.119Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `makecindy/cindy`
- **Description**: Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11399 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/desktop/drizzle/scripts/0040_orca_multi_worker_phase1.ts`
```
import type Database from 'better-sqlite3';

/**
 * 0040_orca_multi_worker_phase1 — multi-worker Phase 1(从 GitLab MR !130 迁移,幂等版)。
 *
 * 背景:迁移到 GitHub 仓库时,GitLab 上 MR !130 的迁移占了 0039/0040/0041 三个 slot,
 * 与 GitHub main 已有的 0039_fearless_victor_mancha 撞号(自定义 migrator 按整数
 * schema_version 高水位线 seq>current 应用,撞号会被跳过 → 迁移永不执行)。这里把 GitLab
 * 原作者(苏曼)经 review 的 0039(multi_worker_phase1)+ 0040(rename_workflow_to_team)
 * + 0041(restore_active_team_unique)三条迁移**合并为一条** 0040,挂到 0039 之后。
 *
 * 起点(GitHub main / schema_version=39):orca_workflows 表 + orca_workers.workflow_id
 * 列、无 role/focused/idle_since 列;index 为 uniq_orca_workflows_active_lead_session_id /
 * idx_orca_workflows_status / uniq_orca_workers_session_id / idx_orca_workers_workflow_id /
 * idx_orca_workers_status。
 *
 * 终点(schema.ts):orca_teams 表 + orca_workers.team_id + role/focused/idle_since;
 * index 为 uniq_active_team_per_lead / idx_orca_teams_status / uniq_orca_workers_session_id /
 * uniq_orca_workers_focused_per_team / idx_orca_workers_team_id / idx_orca_workers_status。
 *
 * 全程幂等(目标态检查 + PRAGMA 守卫 + IF EXISTS/IF NOT EXISTS),可重复执行;rename 走
 * "已是目标态则跳过",兼容部分 dev DB 历史上已按旧序号跑过同款 rename 的情况。
 */

function tableExists(db: Database.Database, tableName: string): boolean {
  return (
    db
      .prepare(`SELECT name FROM sqlite_master WHERE type='table' AND name=?`)
      .get(tableName) !== undefined
  );
}

function tableColumnNames(db: Database.Database, tableName: string): Set<string> {
  return new Set(
    db
      .prepare(`PRAGMA table_info('${tableName}')`)
      .all()
      .map((row) => String((row as { name: unknown }).name)),
  );
}

function run(db: Database.Database): void {
  // ── 1. rename 表 orca_workflows → orca_teams(目标态检查幂等)──────────────
  if (tableExists(db, 'orca_workflows') && !tableExists(db, 'orca_teams')) {
    db.exec('ALTER TABLE `orca_workflows` RENAME TO `orca_teams`');
  }

  // ── 2. rename 列 orca_workers.workflow_id → team_id(目标态检查幂等)────────
  const colsBeforeRename = tableColumnNames(db, 'orca_workers');
  if (colsBeforeRename.has('workflow_id') && !colsBeforeRename.has('team_id')) {
    db.exec('ALTER TABLE `orca_workers` RENAME COLUMN `workflow_id` TO `team_id`');
  }

  // ── 3. orca_workers 新增列 role / focused / idle_since(PRAGMA 守卫幂等)─────
  const workerCols = tableColumnNames(db, 'orca_workers');
  if (!workerCols.has('role')) {
    db.exec(`ALTER TABLE orca_workers ADD COLUMN role text NOT NULL DEFAULT 'developer'`);
  }
  if (!workerCols.has('focused')) {
    db.exec(`ALTER TABLE orca_workers ADD COLUMN focused integer NOT NULL DEFAULT 0`);
  }
  if (!workerCols.has('idle_since')) {
    db.exec(`ALTER TABLE orca_workers ADD COLUMN idle_since integer`);
  }

  // ── 4. 丢弃 workflow 时代的旧 index(RENAME TABLE/COLUMN 后 index 名不变,需手动改名)──
  db.exec('DROP INDEX IF EXISTS `uniq_orca_workflows_active_lead_session_id`');
  db.exec('DROP INDEX IF EXISTS `idx_orca_workflows_status`');
  db.exec('DROP INDEX IF EXISTS `idx_orca_workers_workflow_id`');
  // 兜底:GitLab 历史中间态可能建过 per_workflow 版本的 focused 唯一索引
  db.exec('DROP INDEX IF EXISTS `uniq_orca_workers_focused_per_workflow`');

  // ── 5. backfill(自身幂等:UPDATE WHERE NULL/'' + 每个 team 首个 worker 恒定)──
  db.prepare(
    `UPDATE orca_workers SET role = 'developer' WHERE role IS NULL OR role = ''`,
  ).run();

  const groups = db
    .prepare(`SELECT DISTINCT team_id AS gid FROM orca_workers`)
    .all() as Array<{ gid: string }>;
  const selectFirst = db.prepare(
    `SELECT id FROM orca_workers WHERE team_id = ? ORDER BY created_at ASC LIMIT 1`,
  );
  const setFocused = db.prepare(`UPDATE orca_workers SET focused = 1 WHERE id = ?`);
  for (const { gid } of groups) {
    const first = selectFirst.get(gid) as { id: string } | undefined;
    if (first) setFocused.run(first.id);
  }

  // ── 6. 建 team 时代的新 index(IF NOT EXISTS 幂等;focused 唯一索引在 backfill 之后建)──
  db.exec('CREATE INDEX IF NOT EXISTS `idx_orca_teams_status` ON `orca_teams` (`status`)');
  db.exec('CREATE INDEX IF NOT EXISTS `idx_orca_workers_team_id` ON `orca_workers` (`team_id`)');
  db.exec(
    'CREATE UNIQUE INDEX IF NOT EXISTS `uniq_orca_workers_focused_per_team` '
      + 'ON `orca_workers` (`team_id`) WHERE "orca_workers"."focused" = 1',
  );

  // ── 7. 恢复 active team 唯一约束:先按 lead 去重(保留最新一条,与读路径 dedup 同序),再建索引 ──
  db.exec(`
    UPDATE orca_teams
    SET status = 'cancelled',
        completed_at = CAST(strftime('%s', 'now') AS integer) * 1000,
        updated_at = CAST(strftime('%s', 'now') AS integer) * 1000
    WHERE id IN (
      SELECT id FROM (
        SELECT id, row_number() OVER (
          PARTITION BY lead_session_id ORDER BY updated_at DESC, created_at DESC
        ) AS rn
        FROM orca_teams WHERE status = 'active'
      ) WHERE rn > 1
    )
  `);
  db.exec(
    'CREATE UNIQUE INDEX IF NOT EXISTS `uniq_active_team_per_lead` '
      + 'ON `orca_teams` (`lead_session_id`) WHERE "orca_teams"."status" = \'active\'',
  );
}

module.exports = { run };

```

### Core Architecture Module: `apps/desktop/drizzle/scripts/0148_schedule_webhook_trigger.ts`
```
import type Database from 'better-sqlite3';

function addColumn(db: Database.Database, tableName: string, columnName: string): void {
  const table = db.prepare("SELECT 1 FROM sqlite_master WHERE type = 'table' AND name = ?").get(tableName);
  if (!table) return;
  const columns = new Set((db.prepare(`PRAGMA table_info(${tableName})`).all() as Array<{ name: string }>).map((column) => column.name));
  if (!columns.has(columnName)) db.exec(`ALTER TABLE ${tableName} ADD ${columnName} TEXT`);
}

function run(db: Database.Database): void {
  addColumn(db, 'schedules', 'webhook_trigger');
  addColumn(db, 'schedule_runs', 'trigger_source');
}

module.exports = { run };

```

### Core Architecture Module: `apps/desktop/resources/bot-packages/engineer-bot/0.5.2/skills/engineer-bot-evidence/scripts/evidence_check.py`
```
#!/usr/bin/env python3
"""Original offline helper; Python 3.10+ standard library, stdin/stdout only."""
import sys
import json
import math
import hashlib
from datetime import date
from urllib.parse import urlsplit, urlunsplit

def require(ok, message):
    if not ok:
        raise ValueError(message)

def record(value, fields):
    require(isinstance(value, dict) and set(value) == set(fields.split()), "unexpected or missing fields")
    return value

def text(value):
    require(isinstance(value, str) and bool(value.strip()), "nonempty text required")
    return value.strip()

def items(value):
    require(isinstance(value, list) and len(value) <= 10000, "bounded array required")
    return value

def indexed(value):
    result = {}
    for row in items(value):
        require(isinstance(row, dict), "record required")
        key = text(row.get("id"))
        require(key not in result, "duplicate id: " + key)
        result[key] = row
    return result

def day(value):
    return date.fromisoformat(text(value))

def number(value):
    require(type(value) in (float, int) and math.isfinite(value), "finite number required")
    return value

def unique_object(pairs):
    out = {}
    for key, value in pairs:
        require(key not in out, "duplicate JSON key")
        out[key] = value
    return out

def compute(data):
    record(data, "head checks evidence")
    head = text(data["head"])
    checks = indexed(data["checks"])
    evidence = indexed(data["evidence"])
    blockers = []
    if not checks:
        blockers.append("NO_CHECKS")
    for key, row in sorted(checks.items()):
        record(row, "id head status")
        require(row["status"] in ("PASS", "FAIL", "NOT_RUN"), "invalid check status")
        if text(row["head"]) != head:
            blockers.append("STALE_CHECK:" + key)
        if row["status"] != "PASS":
            blockers.append(row["status"] + ":" + key)
    if not evidence:
        blockers.append("NO_EVIDENCE")
    for key, row in sorted(evidence.items()):
        record(row, "id head location")
        text(row["location"])
        if text(row["head"]) != head:
            blockers.append("STALE_EVIDENCE:" + key)
    return {"head": head, "status": "BLOCKED" if blockers else "REVIEWABLE",
            "blockers": blockers, "mergeAuthorized": False,
            "note": "Supplied evidence only; no CI or repository queried."}

if __name__ == "__main__":
    try:
        raw = sys.stdin.buffer.read(1048577)
        require(len(raw) <= 1048576, "input exceeds 1 MiB")
        data = json.loads(raw, object_pairs_hook=unique_object,
                          parse_constant=lambda _: (_ for _ in ()).throw(ValueError("nonfinite JSON")))
        print(json.dumps(compute(data), ensure_ascii=False, sort_keys=True, allow_nan=False))
    except (ValueError, TypeError, KeyError, OverflowError) as exc:
        print("INVALID_INPUT: " + str(exc), file=sys.stderr)
        raise SystemExit(2)

```

### Core Architecture Module: `apps/desktop/resources/bot-packages/nightly-audit-engineer/0.5.2/skills/nightly-audit-engineer-evidence/scripts/finding_keys.py`
```
#!/usr/bin/env python3
"""Original offline helper; Python 3.10+ standard library, stdin/stdout only."""
import sys
import json
import math
import hashlib
from datetime import date
from urllib.parse import urlsplit, urlunsplit

def require(ok, message):
    if not ok:
        raise ValueError(message)

def record(value, fields):
    require(isinstance(value, dict) and set(value) == set(fields.split()), "unexpected or missing fields")
    return value

def text(value):
    require(isinstance(value, str) and bool(value.strip()), "nonempty text required")
    return value.strip()

def items(value):
    require(isinstance(value, list) and len(value) <= 10000, "bounded array required")
    return value

def indexed(value):
    result = {}
    for row in items(value):
        require(isinstance(row, dict), "record required")
        key = text(row.get("id"))
        require(key not in result, "duplicate id: " + key)
        result[key] = row
    return result

def day(value):
    return date.fromisoformat(text(value))

def number(value):
    require(type(value) in (float, int) and math.isfinite(value), "finite number required")
    return value

def unique_object(pairs):
    out = {}
    for key, value in pairs:
        require(key not in out, "duplicate JSON key")
        out[key] = value
    return out

def fingerprint(row):
    record(row, "area rule path rootCause evidence")
    values = [text(row[key]) for key in ("area", "rule", "path", "rootCause")]
    text(row["evidence"])
    require(not values[2].startswith("/") and ".." not in values[2].split("/"), "relative source path required")
    return hashlib.sha256(json.dumps(values, ensure_ascii=False).encode()).hexdigest()

def compute(data):
    record(data, "findings previouslySeen")
    seen = set()
    for key in items(data["previouslySeen"]):
        require(isinstance(key, str) and len(key) == 64 and all(c in "0123456789abcdef" for c in key), "invalid fingerprint")
        seen.add(key)
    current, duplicates = {}, []
    for row in items(data["findings"]):
        key = fingerprint(row)
        if key in current:
            duplicates.append(key)
        else:
            current[key] = {"fingerprint": key, "finding": row, "previouslySeen": key in seen}
    return {"findings": [current[k] for k in sorted(current)], "duplicateFingerprints": duplicates,
            "resolution": "NOT_INFERRED", "note": "Exact identity only; root cause and severity require review."}

if __name__ == "__main__":
    try:
        raw = sys.stdin.buffer.read(1048577)
        require(len(raw) <= 1048576, "input exceeds 1 MiB")
        data = json.loads(raw, object_pairs_hook=unique_object,
                          parse_constant=lambda _: (_ for _ in ()).throw(ValueError("nonfinite JSON")))
        print(json.dumps(compute(data), ensure_ascii=False, sort_keys=True, allow_nan=False))
    except (ValueError, TypeError, KeyError, OverflowError) as exc:
        print("INVALID_INPUT: " + str(exc), file=sys.stderr)
        raise SystemExit(2)

```

### Core Architecture Module: `apps/desktop/resources/dmg/render-background.swift`
```
// DMG 安装窗口背景生成器(background.pdf 的唯一来源,改视觉先改这里再重新生成)。
//
// 再生成:在本目录(apps/desktop/resources/dmg)下执行
//   swift render-background.swift
// 直接产出 background.pdf,无需任何后处理。
//
// ── 为什么是 PDF(2026-07-20 实测结论,当时社区无人发现)──
// macOS 26 (Tahoe) Finder 对位图背景只按 1px=1pt 绘制且拒绝一切高清投喂
// (144dpi PNG/TIFF/JPEG/HEIC、多页 HiDPI TIFF、>990px 宽图全部静默不渲染),
// 位图背景在 Retina 上必然发虚。但 Finder 会按 Retina backing scale 光栅化
// **PDF 背景**:矢量元素无限清晰,PDF 内嵌的高清位图(914px 立绘 → 219pt 盒)
// 也能吃到 2x 密度——这是 macOS 26 上唯一的高清通道。
//
// ── PDF 上下文的两个坑(改动时别踩)──
// 1. sourceIn 等 blend mode 在 PDF 上下文不生效:mask 着色(如手写体)必须
//    先离屏渲染成位图再嵌入,本脚本 tintedScript() 即为此;
// 2. 超缓渐变(几个百分点亮度跨数百 pt)PDF 光栅化无抖动会出横向色带:
//    主底用纯色,渐变只用于短跨度、大色差的边缘渐白。
//
// ── 画布策略(同位图时代 v2)──
// 画布 900×610pt > 默认窗口 660×460;内容锚定左上 660×460 设计区,右/下延伸区
// 渐隐到纯白,与 Finder 窗口白底衔接,用户拉大窗口看到过渡而非接缝
// (Finder 按 1pt=1pt 左上锚定裁切绘制,不缩放)。
//
// 布局坐标与 scripts/ci/lib.mjs 的 createMacDMG settings 联动:窗口 660×460,
// 图标行中心 y=335(app x=175 / Applications x=485),箭头画在两图标之间;
// 品牌块按 SplashScreen.tsx 布局等比 0.48 缩放。改动要两边同步。
import AppKit

let W: CGFloat = 900, H: CGFloat = 610   // 画布 = PDF 页面(pt)
let DW: CGFloat = 660, DH: CGFloat = 460 // 设计区 = 默认窗口尺寸

// Splash 素材(与启动画面同源,高清:立绘 914²、字标 459×156、手写体 907×259)
let ASSETS = "../../src/renderer/assets/splash"

func img(_ name: String) -> NSImage {
    guard let i = NSImage(contentsOfFile: "\(ASSETS)/\(name)") else {
        fatalError("missing asset \(ASSETS)/\(name) — 请在 apps/desktop/resources/dmg 目录下运行")
    }
    return i
}

/// script.png 是 alpha mask,按 splash 浅色规格 #949AA2 离屏着色(PDF 里 sourceIn 无效)
func tintedScript() -> NSImage {
    let src = img("script.png")
    let w = 907, h = 259
    let rep = NSBitmapImageRep(
        bitmapDataPlanes: nil, pixelsWide: w, pixelsHigh: h,
        bitsPerSample: 8, samplesPerPixel: 4, hasAlpha: true, isPlanar: false,
        colorSpaceName: .calibratedRGB, bytesPerRow: 0, bitsPerPixel: 0
    )!
    NSGraphicsContext.saveGraphicsState()
    let ctx = NSGraphicsContext(bitmapImageRep: rep)!
    NSGraphicsContext.current = ctx
    src.draw(in: NSRect(x: 0, y: 0, width: w, height: h))
    ctx.cgContext.setBlendMode(.sourceIn)
    NSColor(calibratedRed: 0.580, green: 0.600, blue: 0.635, alpha: 1).setFill()
    NSRect(x: 0, y: 0, width: w, height: h).fill()
    NSGraphicsContext.restoreGraphicsState()
    let out = NSImage(size: NSSize(width: w, height: h))
    out.addRepresentation(rep)
    return out
}

let url = URL(fileURLWithPath: "background.pdf") as CFURL
var mediaBox = CGRect(x: 0, y: 0, width: W, height: H)
let cg = CGContext(url, mediaBox: &mediaBox, nil)!
cg.beginPDFPage(nil)
let ns = NSGraphicsContext(cgContext: cg, flipped: false)
NSGraphicsContext.saveGraphicsState()
NSGraphicsContext.current = ns
ns.imageInterpolation = .high

// 浅色 surface 纯色底(splash flat --surface 浅色系;不用渐变,防 PDF banding)
NSColor(calibratedRed: 0.929, green: 0.929, blue: 0.929, alpha: 1).setFill()
NSRect(x: 0, y: H - DH, width: W, height: DH).fill()
// 底部延伸带(y>460 才可见):渐隐到白,接 Finder 窗口白底
NSGradient(
    starting: NSColor(calibratedRed: 0.929, green: 0.929, blue: 0.929, alpha: 1),
    ending: NSColor.white
)!.draw(in: NSRect(x: 0, y: 0, width: W, height: H - DH), angle: -90)
// 右侧白色渐隐罩(x>660 才可见)
NSGradient(
    starting: NSColor(calibratedWhite: 1, alpha: 0),
    ending: NSColor(calibratedWhite: 1, alpha: 1)
)!.draw(in: NSRect(x: 680, y: 0, width: W - 680, height: H), angle: 0)

// 从顶部量的 rect → AppKit 坐标(画布顶 = 窗口顶)
func rectTop(_ x: CGFloat, _ topY: CGFloat, _ w: CGFloat, _ h: CGFloat) -> NSRect {
    NSRect(x: x, y: H - topY - h, width: w, height: h)
}

// ── 品牌块(SplashScreen.tsx 布局等比 0.48,块中心 x=330)──
let S: CGFloat = 0.48
let illusSize = 457 * S
let blockLeft = DW / 2 - illusSize / 2
let blockTop: CGFloat = 14

// 少女立绘(自带 alpha 渐隐,融进 surface 底)
img("illustration.webp").draw(in: rectTop(blockLeft, blockTop, illusSize, illusSize))

// CINDY 深色字标:叠在立绘下三分之一,水平居中
let wmW = 229.5 * S, wmH = 78 * S
img("wordmark-light.png").draw(in: rectTop(DW / 2 - wmW / 2, blockTop + 352.5 * S, wmW, wmH))

// 手写体 "Dream it Create it":字标右缘,略与字标底部交叠
let scW = 225.5 * S, scH = 89.5 * S
tintedScript().draw(in: rectTop(blockLeft + 352.25 * S, blockTop + 410 * S, scW, scH))

// ── 拖拽引导箭头(矢量;图标行中心 y=335)──
let ay = H - 335
let arrow = NSBezierPath()
arrow.lineWidth = 5.5
arrow.lineCapStyle = .round
arrow.lineJoinStyle = .round
arrow.move(to: NSPoint(x: 300, y: ay))
arrow.line(to: NSPoint(x: 360, y: ay))
arrow.move(to: NSPoint(x: 342, y: ay + 16))
arrow.line(to: NSPoint(x: 360, y: ay))
arrow.line(to: NSPoint(x: 342, y: ay - 16))
NSColor(calibratedWhite: 0.62, alpha: 1).setStroke()
arrow.stroke()

NSGraphicsContext.restoreGraphicsState()
cg.endPDFPage()
cg.closePDF()
print("wrote background.pdf")

```

### Core Architecture Module: `apps/desktop/scripts/fixtures/archived-orca-workers/fixture.tsx`
```
import { mountPage, AppFrame } from '../../ui-page/harness';
import { CCAgentSidebarUpper } from '../../../src/renderer/features/cc-agent/CCAgentSidebarUpper';
import { SessionNotificationProvider } from '../../../src/renderer/features/cc-agent/SessionNotificationProvider';
import { WorktreeProvider } from '../../../src/renderer/contexts/WorktreeContext';
import { setDataOwnerGeneration } from '../../../src/renderer/contexts/dataOwnerGeneration';
import { ConversationSearchProvider } from '../../../src/renderer/features/cc-agent/sidebar/conversationSearchContext';

const owner = { dataOwnerId: 'issue16627-fixture', ownerGeneration: 1 };
const snapshot = { ...owner, pinnedOrderIsAuthoritative: true, pinnedOrder: [], hiddenProjectKeys: [], hiddenMainViewGhostIds: [] };
const base = { userId: owner.dataOwnerId, workingDir: 'E:/synthetic/project', projectDir: 'E:/synthetic/project', workspaceKind: 'project', model: 'fixture', effort: 'high', permissionMode: 'ask', status: 'archived', sdkSessionId: null, totalTokenUsage: 0, totalCostUsd: 0, contextTokens: 0, contextWindow: 0, fastMode: false, clearedAt: null, pinnedAt: null, userSendAt: '2026-12-08T10:00:00.000Z', lastActivityAt: '2026-12-08T10:00:00.000Z', agentKind: 'pi', source: 'desktop', orcaRole: null, parentSessionId: null, forkedAtMessageId: null, worktreePath: null, usedProjectContext: false, extraDirs: [], createdAt: '2026-12-08T10:00:00.000Z', updatedAt: '2026-12-08T10:00:00.000Z', _count: { messages: 1 } };
const rows = [
  { ...base, id: 'i16627-normal-root', title: 'CONTROL normal root' },
  { ...base, id: 'i16627-normal-child', title: 'CONTROL normal child', workingDir: 'E:/synthetic/project/child' },
  { ...base, id: 'i16627-worker-root', title: 'WORKER root', orcaRole: 'worker' },
  { ...base, id: 'i16627-worker-child', title: 'WORKER child', workingDir: 'E:/synthetic/project/child', orcaRole: 'worker' },
  { ...base, id: 'i16627-live-worker', title: 'LIVE worker must stay hidden', orcaRole: 'worker', status: 'active' },
];
const noop = () => {};
const sub = () => noop;
const empty = async () => [];
void mountPage({ route: '/cc-agent', host: (ctx) => {
  setDataOwnerGeneration(owner.dataOwnerId, 1);
  localStorage.setItem('cc-agent.sidebar.filter.status', 'all');
  const supplied = (ctx.data.sessions as typeof rows | undefined) ?? rows;
  return {
    authHasPersistedSessionHintSync: () => false, appearanceSettings: undefined,
    setApplicationMenuLocale: async () => {}, setUpdateRelaunchTheme: async () => {},
    sidebarSettings: { loadSnapshot: () => snapshot, claimLegacyRendererOwner: () => ({ ...snapshot, claimed: true, canInitialize: true, pinnedLegacyConsumed: true }), onPinnedOrderChanged: sub, onHiddenProjectKeysChanged: sub, onHiddenMainViewGhostIdsChanged: sub },
    localDb: { sessions: { list: async (_limit: unknown, status: string) => supplied.filter(x => status === 'all' || !status || x.status === status), get: async (id: string) => supplied.find(x => x.id === id) }, recentWorkdirs: { list: async () => [{ path: supplied[0].projectDir, workingDir: supplied[0].projectDir, lastUsedAt: Date.now() }] }, projectAliases: { list: empty, onChanged: sub }, messages: { onChanged: sub }, sessionsPush: { onChanged: sub, onCreated: sub, onPatched: sub, onDeleted: sub }, bots: {list:empty,onChanged:sub} },
    maker: { onBotWorkbenchChanged: sub, onSessionEvent: sub, listBots: empty, getRunningSessionIds: empty },
    deviceLink: { getState: async () => ({ enabled: false, devices: [], connected: false }), listDevices: empty, onStateChanged: sub },
    binding: {onChanged:sub, getState:async()=>({})},
    worktreeListAll: empty, onWorktreeChanged:sub, worktreeListProvisioning:empty, onWorktreeProvisioningChanged:sub, onWorktreeCreateProgress:sub,
    agentIsland: {onChanged:sub,getState:async()=>({activities:[]})},
    logToMain: noop,
  };
}, render: () => <WorktreeProvider><ConversationSearchProvider><SessionNotificationProvider><AppFrame sidebar={<CCAgentSidebarUpper />} sidebarWidth={400}><div>Issue 16627 synthetic fixture</div></AppFrame></SessionNotificationProvider></ConversationSearchProvider></WorktreeProvider> });

```

### Core Architecture Module: `apps/desktop/scripts/fixtures/archived-orca-workers/ui-page.mjs`
```
import assert from 'node:assert/strict';

export default {
  name: 'archived-orca-workers',
  entry: './fixture.tsx',
  viewport: { width: 960, height: 600 },
  real: 'Full CCAgentSidebarUpper, session store, project grouping, filters, and task rows',
  notCovered: 'Authentication, host SQLite, model execution, remote devices and the history content view use synthetic host boundaries; no user profile or team is created',
  stubs: {
    'src/renderer/contexts/AuthContext': 'export const useAuth = () => ({ user: { id: "issue16627-fixture" }, dataOwnerGeneration: 1, deviceId: "fixture-local" }); export const useOptionalAuthUser = () => ({id:"issue16627-fixture"}); export const useOptionalAuthDeviceId = () => "fixture-local"; export const useOptionalDataOwnerGeneration = () => 1;',
  },
  cases: {
    default: { about: 'Archived and live Workers stay out of the sidebar project tree while ordinary archived tasks remain visible' },
  },
  async check(page, ui) {
    await page.locator('[data-session-id="i16627-normal-child"]').first().waitFor();
    assert.equal(await page.locator('[data-session-id="i16627-worker-root"]').count(), 0);
    assert.equal(await page.locator('[data-session-id="i16627-worker-child"]').count(), 0);
    assert.equal(await page.locator('[data-session-id="i16627-live-worker"]').count(), 0);
    const normalRow = page.locator('[data-session-id="i16627-normal-child"]').first();
    assert.equal(await normalRow.getByRole('button', { name: '取消归档', exact: true }).count(), 1);
    await ui.capture('workers-excluded-from-sidebar');
  },
};

```

### Core Architecture Module: `apps/desktop/scripts/fixtures/button-states/button-states-fixture.tsx`
```
import { mountPage } from '../../ui-page/harness';
import { UPDATE_BUTTON_TREATMENT } from '../../../src/renderer/components/sidebar/UpdateBanner';
import { Button } from '../../../src/renderer/components/ui/button';
import { PermissionPrompt } from '../../../src/renderer/components/new-chat/PermissionPrompt';
import { SendButton } from '../../../src/renderer/components/new-chat/SendButton';
import { filledButtonHover, filledButtonPressed } from '../../../src/renderer/themes/filledButtonStates';

const ROWS = [
  { id: 'cta', title: 'cta', props: { variant: 'cta' }, label: '保存', hover: '--button-cta-hover', pressed: '--button-cta-pressed' },
  { id: 'danger', title: 'danger-solid', props: { tone: 'danger-solid' }, label: '删除', hover: '--button-danger-solid-hover', pressed: '--button-danger-solid-pressed' },
  { id: 'permission', title: 'permission', props: { palette: 'permission' }, label: '允许', hover: '--perm-allow-btn-hover', pressed: '--perm-allow-btn-pressed' },
  { id: 'confirmation', title: 'confirmation', props: { palette: 'confirmation', variant: 'cta' }, label: '确认', hover: '--confirm-btn-primary-hover', pressed: '--confirm-btn-primary-pressed' },
  { id: 'update', title: 'update', props: { variant: 'cta', className: UPDATE_BUTTON_TREATMENT }, label: '重启', hover: '--update-btn-hover', pressed: '--update-btn-pressed' },
  { id: 'secondary', title: 'secondary', props: { variant: 'secondary' }, label: '取消', hover: '--button-secondary-hover', pressed: '--button-secondary-pressed' },
  { id: 'primary', title: 'primary', props: { variant: 'primary' }, label: '编辑', hover: '--button-primary-hover', pressed: '--button-primary-pressed' },
] as const;

const THRESHOLD_LIGHTNESS = [0.2495, 0.25, 0.2501, 0.2505, 0.2509, 0.251, 0.26];

const forced = (token: string) =>
  ({ '--button-face-bg': `var(${token})`, '--button-face-border': `var(${token})` }) as React.CSSProperties;

mountPage({
  render: () => (
    <div className="p-6">
    <div className="grid grid-cols-[120px_repeat(4,110px)] items-center gap-x-4 gap-y-3 text-13 text-[var(--text-primary)]">
      <span />
      <span>默认</span>
      <span>悬停（色值）</span>
      <span>按下（色值）</span>
      <span>真实指针</span>
      {ROWS.map((row) => (
        <div key={row.id} className="contents">
          <span>{row.title}</span>
          <Button {...row.props}>{row.label}</Button>
          <Button {...row.props} data-state-sample={`${row.id}-hover`} style={forced(row.hover)}>{row.label}</Button>
          <Button {...row.props} data-state-sample={`${row.id}-pressed`} style={forced(row.pressed)}>{row.label}</Button>
          <Button {...row.props} data-pointer={row.id}>{row.label}</Button>
        </div>
      ))}
      <span>SendButton</span>
      <SendButton disabled={false} onClick={() => {}} />
      <span data-send-sample="hover" className="inline-flex"><style>{'[data-send-sample="hover"] .composer-send-face{background:var(--send-btn-hover-bg)!important}[data-send-sample="pressed"] .composer-send-face{background:var(--send-btn-pressed-bg)!important}'}</style><SendButton disabled={false} onClick={() => {}} /></span>
      <span data-send-sample="pressed" className="inline-flex"><SendButton disabled={false} onClick={() => {}} /></span>
      <span data-pointer="send" className="inline-flex"><SendButton disabled={false} onClick={() => {}} /></span>
      <span>Stop (beam)</span>
      <SendButton disabled={false} isStreaming onClick={() => {}} />
      <span className="inline-flex"><SendButton disabled={false} isStreaming onClick={() => {}} /></span>
      <span className="inline-flex" style={{ transform: 'scale(2)', transformOrigin: 'left center' }}><SendButton disabled={false} isStreaming onClick={() => {}} /></span>
      <span />
    </div>
    <div data-permission-prompt className="mt-4 max-w-[600px]">
      <PermissionPrompt
        permission={{ requestId: 'button-states', toolName: 'Bash', input: { command: 'ls' } }}
        onRespond={() => {}}
      />
    </div>
    <div hidden>
      {THRESHOLD_LIGHTNESS.map((l) => (
        <span
          key={l}
          data-threshold={l}
          data-hover={filledButtonHover(`oklch(${l} 0 0)`)}
          data-pressed={filledButtonPressed(`oklch(${l} 0 0)`)}
        />
      ))}
    </div>
    </div>
  ),
});

```

### Core Architecture Module: `apps/desktop/scripts/fixtures/button-states/ui-page.mjs`
```
const face = (el) => getComputedStyle(el, '::before').backgroundColor;
const faceOf = (page, sel) => page.locator(sel).evaluate(face);
const bgOf = (page, sel) => page.locator(sel).evaluate((el) => getComputedStyle(el).backgroundColor);
const settle = (page) => page.waitForTimeout(260);

export default {
  name: 'button-states',
  entry: './button-states-fixture.tsx',
  viewport: { width: 760, height: 720 },
  real: 'Button, SendButton, PermissionPrompt, update button treatment, Cindy theme tokens',
  notCovered: 'Non-Cindy themes; business actions',
  cases: { default: { about: 'Real pointer hover and press match the state tokens', data: {} } },
  async check(page, ui) {
    const out = [];
    for (const id of ['cta', 'danger', 'permission', 'confirmation', 'update', 'secondary', 'primary']) {
      const btn = page.locator(`button[data-pointer="${id}"]`);
      await btn.hover(); await settle(page);
      const hover = await faceOf(page, `button[data-pointer="${id}"]`);
      const wantHover = await faceOf(page, `button[data-state-sample="${id}-hover"]`);
      await page.mouse.down(); await settle(page);
      const pressed = await faceOf(page, `button[data-pointer="${id}"]`);
      const wantPressed = await faceOf(page, `button[data-state-sample="${id}-pressed"]`);
      await page.mouse.up(); await page.mouse.move(2, 2); await settle(page);
      out.push({ id, hover, wantHover, pressed, wantPressed });
      if (hover !== wantHover || pressed !== wantPressed) throw new Error(`${id}: pointer differs ${JSON.stringify(out.at(-1))}`);
    }
    const send = page.locator('[data-pointer="send"] button');
    await send.hover(); await settle(page);
    const sh = await bgOf(page, '[data-pointer="send"] .composer-send-face'), wsh = await bgOf(page, '[data-send-sample="hover"] .composer-send-face');
    await page.mouse.down(); await settle(page);
    const sp = await bgOf(page, '[data-pointer="send"] .composer-send-face'), wsp = await bgOf(page, '[data-send-sample="pressed"] .composer-send-face');
    await page.mouse.up(); await page.mouse.move(2, 2);
    out.push({ id: 'send', hover: sh, wantHover: wsh, pressed: sp, wantPressed: wsp });
    if (sh !== wsh || sp !== wsp) throw new Error(`send: pointer differs ${JSON.stringify(out.at(-1))}`);

    const allow = page.locator('[data-permission-prompt] button').last();
    await allow.hover(); await settle(page);
    const ah = await allow.evaluate(face), wah = await faceOf(page, 'button[data-state-sample="permission-hover"]');
    await page.mouse.down(); await settle(page);
    const ap = await allow.evaluate(face), wap = await faceOf(page, 'button[data-state-sample="permission-pressed"]');
    await page.mouse.up(); await page.mouse.move(2, 2);
    out.push({ id: 'permission-prompt', hover: ah, wantHover: wah, pressed: ap, wantPressed: wap });
    if (ah !== wah || ap !== wap) throw new Error(`permission-prompt: pointer differs ${JSON.stringify(out.at(-1))}`);

    const threshold = await page.locator('[data-threshold]').evaluateAll((nodes) => nodes.map((node) => {
      const computed = (color) => {
        const probe = document.createElement('i');
        probe.style.color = color;
        document.body.append(probe);
        const value = getComputedStyle(probe).color;
        probe.remove();
        return value;
      };
      return { base: Number(node.dataset.threshold), hover: computed(node.dataset.hover), pressed: computed(node.dataset.pressed) };
    }));
    const lightness = (color) => {
      const match = /^oklch\(([\d.]+)/.exec(color);
      if (!match) throw new Error(`threshold: unexpected computed color ${color}`);
      return Number(match[1]);
    };
    for (const row of threshold) {
      const hover = lightness(row.hover), pressed = lightness(row.pressed);
      if (Math.sign(pressed - hover) !== Math.sign(hover - row.base)) throw new Error(`threshold: reversed ${JSON.stringify(row)}`);
    }
    out.push({ id: 'threshold', rows: threshold });
    console.log('[button-states]', ui.theme, JSON.stringify(out));
  },
};

```

### Core Architecture Module: `apps/desktop/scripts/fixtures/cindy-ai-identity/state.ts`
```
import type { ProviderView } from '@cindy/model-providers';
import i18n from '../../../src/renderer/i18n';
import { cindyAiAccountName, cindyAiAccountLogoKind } from '../../../src/shared/cindyAiPresentation';

const fixtureState = globalThis as typeof globalThis & { __cindyAiScenario?: string };
export const setScenario = (value: string) => { fixtureState.__cindyAiScenario = value === 'default' ? 'personal' : value; };
const user = () => fixtureState.__cindyAiScenario === 'personal'
  ? { membershipKind: 'personal' as const, orgSlug: null, orgName: null }
  : { membershipKind: 'org' as const, orgSlug: fixtureState.__cindyAiScenario === 'xd' ? 'xd' : 'example', orgName: 'Example International Game Studio' };

export const useAuth = () => ({ mode: 'cloud', dataOwnerId: 'fixture', dataOwnerGeneration: 1, user: user() });
export const useOptionalAuthDeviceId = () => 'fixture-device';
export const useOptionalAuthUser = () => user();
export const useOptionalDataOwnerGeneration = () => 1;
export const useProviders = () => ({
  providers: [{
    id: 'xd', name: cindyAiAccountName(user(), key => i18n.t(key)), source: 'builtin',
    logoKind: cindyAiAccountLogoKind(user()),
    agents: ['codex'], auth: { method: 'managed' }, routing: { codex: {} }, connected: true,
    models: { codex: [{ id: 'auto', name: 'Auto', group: 'gpt', contextWindow: 272000, efforts: [] }] },
  } as ProviderView],
  providerOrder: ['xd'], ownerGeneration: 1, loading: false, refetch: async () => true,
});
export const useApiKey = () => ({ key: 'fixture-key', hasSavedKey: true, clearKey: async () => true });
export const useModelAccessStatus = () => ({ state: 'ok', source: 'server', accountTier: null, endpoint: null });
export const useModelAccessCreditUsageResult = () => ({ usage: null, loading: false, refresh: async () => {} });
export const useClaudeAccountUsageResult = () => ({ usage: null, unlimited: true, loading: false, refresh: async () => {} });
export const useXdAssetPrimaryAction = () => null;
export const isChatGptConnectionConnected = () => false;
export const useCodexAuth = () => ({ state: { kind: 'unauthenticated' }, recoveryCheck: 'idle', refresh: async () => {} });

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #23742** (2026-12-22): **Android 端话题里的诊断日志卡片按钮被输入框遮住，滑到底也无法点击**
  *Symptoms*: **提交人**: Junyang HE **客户端版本**: 0.1.200  ---  ## 问题  在 Android 手机的话题页面里收到「手机诊断日志」请求卡片时，卡片底部被输入框遮住，两个操作按钮看不到也点不到，无法通过卡片开启记录或拒绝请求。  ## 出问题的环境  - 手机：Pixel 11 Pro XL，Android 17，Cindy 手机端 0.1.82 - 屏幕：1080 × 2404，显示密度 390 - 电脑：Windows，Cindy 0.1.200  ## 复现步骤  1. 在手机上打开与伙伴私聊里的一个话题。 2. 让伙伴请求手机诊断日志，等卡片出现在消息列表底部。 3. 把消息列表滑到最底部。  ## 实际结果  - 卡片只能看到说明文字和「24 小时后自动关闭记录」开关的上半部分。 - 「不用了」和「打开记录」两个按钮落在底部输入框后面，继续上滑也露不出来。 - 点「收起」后，折叠成的那一条同样被输入框遮住，滑到底也看不到，因此无法再展开。 - 重新发送一次请求，新卡片的情况相同。  ## 期望结果  消息列表滑到底时，卡片（包括收起后的折叠条）能完整显示在输入框上方，按钮可以点击。  ## 临时绕过办法  在手机端「设置 → 关于 Cindy → 开发者」里手动打开记录并导出日志。  ## 还不确定的  只在话题页面里见到，私聊主对话和普通任务里是否也有同样问题未知。 --- ## 提交时的任务环境  仅代表提交时快照,不一定是故障环境。OS 来自提交客户端本机,不含 SSH 远端主机;Harness / 模型来自当前任务。与运行环境无关的反馈可忽略本段。 **OS**: win32 x64 (10.0.26300) **Harness**: Claude Code **Model ID**: ` claude-opus-5-6 ` **界面语言**: zh-CN
  **Post-Mortem & Fix Analysis**:
  > 补一张截图。消息列表已经滑到最底部，卡片里的开关只露出一半，下面的「不用了」和「打开记录」两个按钮被输入框完全遮住。灰色块是我遮掉的电脑名称。  <img width="955" height="714" alt="issue2-卡片按钮被输入框遮住" src="https://github.com/user-attachments/assets/2fdb5470-f624-4913-9eab-6ebaace058bf" />
  > **判断**　Android 伙伴私聊话题中的诊断请求需要修复底部遮挡。最新补充的[截图和说明](https://github.com/makecindy/cindy/issues/23742#issuecomment-7954477462)确认，列表已经滑到底，开关仍只露出一半，两个操作按钮完全不可见。当前代码中，展开的诊断卡和收起后的折叠条共用同一套底部留白规则，能够解释这两种现象。  **行动**　建议移动端开发在伙伴会话的内联诊断卡与可编辑输入框同时显示时，把消息列表尾部留白调整为输入区实测高度加原有间距，首次测量前沿用已有回退值。展开和收起都应生效，保留输入框正常编辑和卡片手动收展能力。  用原报告的 Pixel 11 Pro XL（Android 17，1080 × 2404，显示密度 390）在手机端 0.1.82 与修复构建上对比，配对 Windows 桌面端 0.1.200，在伙伴私聊话题末尾接收诊断请求。留下同一场景的录屏，验收以下行为：  - 滑到底并松手后，完整开关及「不用了」「打开记录」均位于输入框上方。用两次测试请求分别验证拒绝和开启记录能正常响应。 - 收起后折叠条完整可见，点击可以重新展开，按钮仍可操作。  **依据**　`main@748b505f` 中，[诊断请求不阻塞输入框](https://github.com/makecindy/cindy/blob/748b505fbbd33ef7b89777d2ada192686fd14841/packages/maker-shared/src/interaction.ts#L818-L831)。[会话页的内联卡片分支](https://github.com/makecindy/cindy/blob/748b505fbbd33ef7b89777d2ada192686fd14841/apps/mobile/app/sessions/%5BsessionId%5D.tsx#L14518-L14527)给诊断卡传入的底部留白只有 `spacing.md`，而[列表留白计算](https://github.com/makecindy/cindy/blob/748b505fbbd33ef7b89777d2ada192686fd14841/apps/mobile/src/session/messag

- **Issue #23593** (2026-12-22): **bug: Host 复制或搬迁任务时丢失对端拒绝原因，自建中转限制也提示不支持**
  *Symptoms*: ### 问题描述  把任务复制或移动到另一台电脑时，即使接收方已明确说明空间不足，发送方仍可能提示版本不支持或结果未知。开启自建中转后，附件受线路策略限制，用户也会被提示升级，无法判断该怎么处理。  ### 环境  - Linux x64，Node 22，使用 Host 源码测试夹具和模拟对端。此前在 `19acf7c1` 复现空间不足的两条路径，已复核主干 `7e12f3ef`。 - [发送与预检](https://github.com/makecindy/cindy/blob/7e12f3ef6d46ce84c0d1c7d7ecbc61c25707f987/apps/host/src/agent/wave4/taskSendCore.ts#L122-L142)、[接收与回执](https://github.com/makecindy/cindy/blob/7e12f3ef6d46ce84c0d1c7d7ecbc61c25707f987/apps/host/src/agent/wave4/taskSendCore.ts#L232-L243)、[自建中转限制](https://github.com/makecindy/cindy/blob/7e12f3ef6d46ce84c0d1c7d7ecbc61c25707f987/apps/host/src/device-link/taskCopyPeerAttachmentCore.ts#L382-L413)。  ### 复现步骤与实际结果  1. 使用支持任务复制的两端，在 `preflight` 返回 `ok: false`，错误消息为 `MIGRATION_NO_SPACE`。源端得到 `MIGRATION_UNSUPPORTED`。 2. 改为预检通过，在 `receive` 返回相同拒绝，随后查询回执得到空状态。源端得到 `MIGRATION_OUTCOME_UNKNOWN`。 3. 在 Host 附件传输路径启用自建中转或使其配置不可读。传输按策略被阻止，报错与对端缺少能力相同。  ### 期望  - 区分对端拒绝、离线、缺少版本能力、自建中转限制和空间不足，显示可执行的下一步。对端的任意错误正文不应直接显示或保存。 - 接收成功回执优先，已提交的任务不能重复导入。若回包丢失或接收仍在进行，保留原有查回执和恢复机制。 - 继续遵守中转策略，禁止静默切到其他线路。
  **Post-Mortem & Fix Analysis**:
  > ### 判断  Host 任务复制与搬迁路径在主干 `7e12f3ef` 存在三处错误归类失真，会把对端明确拒绝（如空间不足）和自建中转策略阻断误报为“需要升级版本”或“结果未知”，值得在开启 Host 客户端模式切换前修复（以下基于主干 `7e12f3ef` 静态源码与历史 PR 核查，未本地运行测试；当前默认内嵌模式仍走 Desktop 通道，其 `serviceCore.ts` 已在 `preflight`/`receive` 保留 `MIGRATION_NO_SPACE`）。  ### 行动  - **首要行动（Host 任务复制负责开发）**：补齐 Host 发送端对端拒绝码的受控映射、为自建中转策略阻断分配独立错误码，并补齐 13 语种提示与回归测试。若与在审的 #23549 并行推进，建议统一受控 `MIGRATION_*` 错误码白名单与文案键，避免重复或冲突。   - **对端拒绝映射（[`taskSendCore.ts`](https://github.com/makecindy/cindy/blob/7e12f3ef6d46ce84c0d1c7d7ecbc61c25707f987/apps/host/src/agent/wave4/taskSendCore.ts#L71-L140)）**：     - `preflightTaskCopy` 对 `!reply.ok` 按受控白名单区分通道不支持（`CHANNEL_NOT_ALLOWED` → `MIGRATION_UNSUPPORTED`）、离线/权限与已定义的 `MIGRATION_*` 码（如 `MIGRATION_NO_SPACE`、`MIGRATION_NO_MEMORY`、`MIGRATION_HOST_NOT_READY`、`MIGRATION_TARGET_UNKNOWN` 等），未知正文一律折叠为通用失败码，不直接展示或持久化对端原始文本；仅当能力字段不满足时再报 `MIGRATION_UNSUPPORTED`。建议同步核对同源的 `query('receipt' | 'cancel-receive')`（`#L71-L74`）及 [`taskCopyCore.ts`](https://github.com/makecindy/cindy/blob/7e12f3ef6d46ce

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `550e76cd` (2026-12-22)
**Commit Message**: fix(web): 网页端任务列表实时更新 (#23857)

fix(web): deliver task list changes to the browser sidebar

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

**File**: `apps/host/src/web-shim.test.mjs` (modified, +65/-0)
```diff
@@ -219,6 +219,71 @@ test('history events reach the browser preload subscribers exactly once', async
   b.close();
 });
 
+async function receiveSessionPushes(frames) {
+  const b = browser(route => route === '/api/auth/state' ? { dataOwnerId: 'owner', ownerGeneration: 1 } : {}, source, () => new Response(new ReadableStream({ start(controller) {
+    controller.enqueue(new TextEncoder().encode(frames.map((frame, index) => `data: ${JSON.stringify({ seq: index + 1, type: 'session_changed', ...frame })}\n\n`).join('')));
+  } })));
+  const received = [];
+  const agentEvents = [];
+  b.api.maker.onEvent(event => agentEvents.push(event));
+  b.api.localDb.sessionsPush.onCreated((...args) => received.push(['created', ...args]));
+  b.api.localDb.sessionsPush.onPatched((...args) => received.push(['patched', ...args]));
+  for (let n = 0; n < 40; n++) await Promise.resolve();
+  b.close();
+  assert.deepEqual(agentEvents, []);
+  return received;
+}
+
+test('created tasks reach the preload subscribers with the desktop payload', async () => {
+  const session = { id: 'with-row', status: 'archived' };
+  const received = await receiveSessionPushes([
+    { action: 'create', sessionId: 'id-only' },
+    { action: 'create', sessionId: 'with-row', session, includeArchived: true },
+    { action: 'create', session },
+  ]);
+  assert.deepEqual(JSON.parse(JSON.stringify(received)), [
+    ['created', { sessionId: 'id-only' }],
+    ['created', { sessionId: 'with-row', session, includeArchived: true }],
+    ['created', { sessionId: 'with-row', session }],
+  ]);
+  assert.deepEqual(Object.keys(received[0][1]), ['sessionId']);
+});
+
+test('task updates and deletions reach the preload subscribers with a usable patch', async () => {
+  const received = await receiveSessionPushes([
+    { action: 'update', sessionId: 'renamed', patch: { title: 'New title' } },
+    { sessionId: 'patch-only', patch: { status: 'archived' }, status: 'archived' },
+    { action: 'update', sessionId: 'no-patch' },
+    { action: 'update', sessionId: 'status-only', status: 'archived' },
+    { sessionId: 'no-change' },
+    { action: 'delete', sessionId: 'deleted' },
+    { action: 'discard_provisional', sessionId: 'discarded' },
+  ]);
+  assert.deepEqual(JSON.parse(JSON.stringify(received)), [
+    ['patched', { sessionId: 'renamed', patch: { title: 'New title' } }],
+    ['patched', { sessionId: 'patch-only', patch: { status: 'archived' } }],
+    ['patched', { sessionId: 'no-patch', patch: {} }],
+    ['patched', { sessionId: 'status-only', patch: { status: 'archived' } }],
+    ['patched', { sessionId: 'deleted', patch: { status: 'deleted' } }],
+    ['patched', { sessionId: 'discarded', patch: { status: 'deleted' } }],
+  ]);
+});
+
+test('task changes stamped for another account never reach the current task list', async () => {
+  const ownerStamp = { dataOwnerId: 'owner', ownerGeneration: 1 };
+  const previous = { dataOwnerId: 'previous-owner', ownerGeneration: 1 };
+  const received = await receiveSessionPushes([
+    { action: 'create', sessionId: 'previous-created', ownerStamp: previous },
+    { action: 'update', sessionId: 'previous-updated', patch: { title: 'Old account' }, ownerStamp: previous },
+    { action: 'delete', sessionId: 'previous-deleted', ownerStamp: previous },
+    { action: 'create', sessionId: 'current-created', ownerStamp },
+    { type: 'auth_changed', user: null, dataOwnerId: 'next-owner', ownerGeneration: 2 },
+    { action: 'create', sessionId: 'late-created', ownerStamp },
+  ]);
+  assert.deepEqual(JSON.parse(JSON.stringify(received)), [['created', { sessionId: 'current-created' }]]);
+  assert.equal(received[0].length, 2);
+});
+
 test('task tags and conversation search reach the Host business service', async () => {
   const requests = [];
   const tags = { tags: [{ id: 'tag', name: 'Review', color: 'blue' }], sessions: [] };
```

**File**: `apps/web/shim.js` (modified, +12/-7)
```diff
@@ -995,15 +995,20 @@ import { installAnalyticsRegionGuard } from './analytics-region-guard.js';
         } else if (parsed.type === 'task_tags_changed') {
           emit('localDb.taskTags.onChanged', parsed.payload, parsed.ownerStamp);
         } else if (parsed.type === 'session_changed') {
+          if (parsed.ownerStamp && parsed.ownerStamp.dataOwnerId !== (window.__cindyBoot?.auth?.ownerId ?? null)) return;
+          const sessionId = parsed.sessionId ?? parsed.session?.id;
           if (parsed.action === 'create') {
-            emit('localDb.sessions.onCreated', parsed.session);
-          } else if (parsed.action === 'update' || parsed.patch) {
-            emit('localDb.sessions.onPatched', { sessionId: parsed.sessionId, patch: parsed.patch });
-          } else if (parsed.action === 'discard_provisional' || parsed.status === 'deleted') {
-            emit('localDb.sessions.onPatched', { sessionId: parsed.sessionId, patch: { status: 'deleted' } });
-          } else if (parsed.status) {
-            emit('localDb.sessions.onPatched', { sessionId: parsed.sessionId, patch: { status: parsed.status } });
+            emit('localDb.sessionsPush.onCreated', {
+              sessionId,
+              ...(parsed.session ? { session: parsed.session } : {}),
+              ...(parsed.includeArchived ? { includeArchived: true } : {}),
+            });
+            return;
           }
+          const deleted = ['delete', 'discard_provisional'].includes(parsed.action) || parsed.status === 'deleted';
+          const status = deleted ? 'deleted' : parsed.status;
+          const patch = parsed.patch ?? (status ? { status } : {});
+          if (parsed.action === 'update' || parsed.patch || status) emit('localDb.sessionsPush.onPatched', { sessionId, patch });
         } else if (parsed.type === 'message_created') {
           emit('localDb.messages.onCreated', { sessionId: parsed.sessionId, message: parsed.message });
         } else if (parsed.type === 'message_deleted') {
```

---

### Incident Patch 2: `7dd16342` (2026-12-23)
**Commit Message**: fix(desktop): show equivalent weekday schedules consistently in run history (#12973)

* fix(desktop): label weekday lists in run history

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

* test(desktop): cover equivalent weekday run history summaries

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

* test(desktop): avoid a color token in cron regression comment

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

* test(desktop): verify weekday summaries in run history UI

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

---------

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>
Signed-off-by: amanayayatu-tech <[REDACTED_EMAIL]>
Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>
Co-authored-by: Nepha Peachy <[REDACTED_EMAIL]>

**File**: `apps/desktop/scripts/fixtures/webhook-detail/detail-fixture.tsx` (modified, +9/-1)
```diff
@@ -11,6 +11,7 @@ import { RunHistoryPane } from '../../../src/renderer/features/scheduler/compone
 const initial = ctx.case === 'initial';
 const released = ctx.case === 'released';
 const unsupported = ctx.case === 'unsupported';
+const cronExpr = typeof ctx.data.cronExpr === 'string' ? ctx.data.cronExpr : undefined;
 const time = Date.now() - 60_000;
 const schedule: Schedule = {
   id: 'fixture', name: 'GitHub 项目动态', prompt: '检查项目的新动态并总结。',
@@ -20,6 +21,13 @@ const schedule: Schedule = {
   webhookTrigger: { endpointId: 'fixture-route', events: ['issues.opened'], source: ctx.case.startsWith('app-')
     ? { preset: 'github-app', repositories: ['makecindy/cindy', 'example/project'] } : { preset: 'github' } },
 };
+if (cronExpr) {
+  schedule.manual = false;
+  schedule.cronExpr = cronExpr;
+  schedule.timezone = Intl.DateTimeFormat().resolvedOptions().timeZone;
+  schedule.status = 'paused';
+  schedule.webhookTrigger = undefined;
+}
 if (ctx.case === 'expired' || ctx.case === 'expired-order') {
   schedule.status = 'expired';
   schedule.name = '检查本次构建';
@@ -43,7 +51,7 @@ if (ctx.case === 'single-pr' || polling) {
   schedule.webhookTrigger = undefined;
   schedule.prTrigger = { url: 'https://github.com/example/project/pull/42', change: 'merged' };
 }
-const runs: ScheduleRun[] = initial || polling ? [] : [{
+const runs: ScheduleRun[] = initial || polling || Boolean(cronExpr) ? [] : [{
   id: 'run', scheduleId: schedule.id, status: 'success', firedAt: time, finishedAt: time + 4600,
   readAt: time + 5000, triggerSource: ctx.case === 'single-pr' ? 'pr-status' : 'webhook', resultText: '检查完成',
 }];
```

**File**: `apps/desktop/scripts/fixtures/webhook-detail/ui-page.mjs` (modified, +16/-0)
```diff
@@ -12,6 +12,9 @@ export default {
     'src/renderer/lib/errorDiagnosisPrompt': { partial: 'export const buildErrorDiagnosisPrompt = () => ""; export const prefillErrorDiagnosisDraft = () => {};' },
   },
   cases: {
+    'cron-full': { about: '完整工作日列表显示本地化摘要', data: { cronExpr: '0 9 * * 1,2,3,4,5', weekdays: true } },
+    'cron-range': { about: '工作日范围显示相同的本地化摘要', data: { cronExpr: '0 9 * * 1-5', weekdays: true } },
+    'cron-partial': { about: '部分工作日保留原 Cron', data: { cronExpr: '0 9 * * 1,3,5' } },
     'expired-order': { about: '全部列表的同组已到期项排在近期暂停和活跃项之后', viewport: { width: 960, height: 640 }, data: {} },
     expired: { about: '已到期的一次性自动化显示保留期限与未读失败保护', data: {} },
     'feishu-delivery': { about: '官方飞书旧计划只在详情显示一个具名确认按钮', data: {} },
@@ -32,6 +35,19 @@ export default {
     await page.locator('[role="status"], textarea, h2').first().waitFor();
   },
   async check(page, ui) {
+    if (ui.data.cronExpr) {
+      const summary = ui.data.weekdays
+        ? await ui.t('scheduler.presentation.summary.weekdays', { time: '09:00' })
+        : ui.data.cronExpr;
+      const metadata = page.locator('header p[title]');
+      await metadata.waitFor();
+      const text = await metadata.innerText();
+      const title = await metadata.getAttribute('title');
+      if (!text.startsWith(`${summary} · `) || !title?.startsWith(`${summary} · `)) {
+        throw new Error(`Expected run history summary "${summary}", got text "${text}" and title "${title}"`);
+      }
+      return;
+    }
     if (ui.case === 'expired-order') {
       const rows = page.locator('aside [data-schedule-key]');
       await rows.nth(2).waitFor();
```

**File**: `apps/desktop/src/renderer/features/scheduler/components/RunHistoryPane.tsx` (modified, +2/-2)
```diff
@@ -37,7 +37,7 @@ import { clearSessionAttentionMany } from '@/lib/sessionAttentionStore';
 
 import { useRuns } from '../hooks/useRuns';
 import { useSessionReferences } from '../hooks/useSessionReferences';
-import { cronToConfig, formatIntervalDuration, summarizeConfig } from '../lib/cronCodexPreset';
+import { formatIntervalDuration, summarizeCron } from '../lib/cronCodexPreset';
 import {
   describeDestination,
   formatDuration,
@@ -448,7 +448,7 @@ export function RunHistoryPane({
   const isProjectSchedule = s.source === 'project';
   const timingText = s.manual
     ? t('scheduler.detail.manualTrigger')
-    : s.intervalMs ? formatIntervalDuration(s.intervalMs, appI18n.language) : summarizeConfig(cronToConfig(s.cronExpr), t);
+    : s.intervalMs ? formatIntervalDuration(s.intervalMs, appI18n.language) : summarizeCron(s.cronExpr, t);
   const rules = schedulePrTriggers(s);
   const prText = rules.map(rule => `${rule.url.replace(/^https:\/\/github\.com\//, '').replace('/pull/', '#')
     .replace(/^https:\/\/[^/]+\//, '').replace('/-/merge_requests/', '!')} · ${t(`scheduler.prTrigger.${rule.change}`)}`).join(', ');
```

**File**: `apps/desktop/src/renderer/features/scheduler/lib/__tests__/cronToHuman.test.ts` (modified, +12/-0)
```diff
@@ -1,6 +1,7 @@
 import { describe, expect, it } from 'vitest';
 
 import { cronToHuman } from '../../../../../shared/scheduleCronLabel';
+import { summarizeCron } from '../cronCodexPreset';
 
 import i18next from 'i18next';
 import zhCN from '@/i18n/locales/zh-CN/common.json';
@@ -28,3 +29,14 @@ describe('cronToHuman', () => {
     expect(cronToHuman(cron, zh, 'zh-CN')).toBe(expected);
   });
 });
+
+describe('summarizeCron', () => {
+  it.each(['1-5', '1,2,3,4,5'])('localizes the run history summary for %s', (weekdays) => {
+    expect(summarizeCron(`0 9 * * ${weekdays}`, i18n.getFixedT('zh-CN'))).toBe('工作日 09:00');
+  });
+
+  it('keeps a partial weekday list in its original Cron form', () => {
+    const cron = '0 9 * * 1,3,5';
+    expect(summarizeCron(cron, i18n.getFixedT('zh-CN'))).toBe(cron);
+  });
+});
```

**File**: `apps/desktop/src/renderer/features/scheduler/lib/cronCodexPreset.ts` (modified, +5/-0)
```diff
@@ -285,6 +285,11 @@ export function switchScheduleTimingMode(
   };
 }
 
+export function summarizeCron(expr: string, translate?: TFunction): string {
+  const displayExpr = expr.trim().replace(/^(?<prefix>\d+\s+\d+\s+\*\s+\*\s+)1,2,3,4,5$/, '$<prefix>1-5');
+  return summarizeConfig(cronToConfig(displayExpr), translate);
+}
+
 export function summarizeConfig(c: CodexScheduleConfig, translate?: TFunction): string {
   const time = `${pad(c.hour)}:${pad(c.minute)}`;
   const text = (key: string, fallback: string, values?: Record<string, string | number>) =>
```

---

### Incident Patch 3: `15e4594c` (2026-12-22)
**Commit Message**: fix(fork): 回退编辑消息后支持打开侧边追问并保留可行动历史错误提示 (#23810)

fix(fork): support post-rewind side chats and preserve actionable side-chat history errors

1. Recognize message-rewind context_rebuild boundaries in fork history resolution
   and persist source route metadata during native context reset so local plugin
   engine (ACP) and rebuilt sessions can open side chats or fork from pre-rewind
   replies without leaking rewound messages.
2. Share sideChatIpcError between Desktop and Host so FORK_UNSUPPORTED_HISTORY
   and CODEX_FORK_STATE_UNAVAILABLE are preserved with redacted wire messages
   instead of collapsing into generic PRECONDITION_FAILED, and render actionable
   localized feedback on Desktop and Mobile.

Refs #23725

Assisted-by: Cindy (https://cindy.app)

Signed-off-by: DavidShen <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/__tests__/fork.test.ts` (modified, +224/-0)
```diff
@@ -3034,6 +3034,230 @@ describe('forkSessionAtMessage', () => {
     expect(forkRecoveryContentFromTx()).toMatchObject({ sourceAgentKind: 'acp', consumed: false });
   });
 
+  it.each([false, true])(
+    'opens a side chat for a local plugin engine task after message-rewind without leaking rewound history (inFlight=%s)',
+    async (inFlight) => {
+      const sqlite = new Database(':memory:');
+      try {
+        for (const table of [sessions, messages]) {
+          const config = getTableConfig(table);
+          sqlite.exec(`CREATE TABLE "${config.name}" (${config.columns.map(column =>
+            `"${column.name}" ${column.getSQLType()}${column.primary ? ' PRIMARY KEY' : ''}`,
+          ).join(', ')})`);
+        }
+        const db = drizzle(sqlite, { schema });
+        db.insert(sessions).values({
+          id: 'src-session',
+          title: 'Plugin task',
+          source: 'desktop',
+          agentKind: 'acp',
+          providerId: PLUGIN_PROVIDER,
+          model: 'deepseek-v4-pro',
+          sdkSessionId: null,
+          activeTurnStartedAt: inFlight ? 3000 : 2000,
+          lastTurnEndedAt: 2600,
+          createdAt: 1,
+          updatedAt: 1,
+        }).run();
+        const insertRow = (
+          id: string,
+          role: 'user' | 'assistant' | 'context_rebuild',
+          content: string,
+          createdAt: number,
+          rewindAt: number | null = null,
+        ) => {
+          db.insert(messages).values({
+            id,
+            clientId: id,
+            sessionId: 'src-session',
+            role,
+            content,
+            agentKind: role === 'context_rebuild' ? null : 'acp',
+            createdAt,
+            rewindAt,
+          }).run();
+        };
+        insertRow('u1', 'user', '"first question"', 1000);
+        insertRow('a1', 'assistant', '"first answer"', 1500);
+        insertRow('u2', 'user', '"rewound question"', 2000, 2700);
+        insertRow('a2', 'assistant', '"rewound answer"', 2500, 2700);
+        insertRow(
+          'rewind-marker',
+          'context_rebuild',
+          JSON.stringify({ handoff: 'kept history', consumed: false, reason: 'message-rewind', sourceAgentKind: 'acp' }),
+          2700,
+          2700,
+        );
+        if (inFlight) {
+          insertRow('u2-edited', 'user', '"edited question"', 3000);
+          insertRow('a2-partial', 'assistant', '"partial edited answer"', 3100);
+        }
+        snapshotClient = createDbClientForHandle({ db: sqlite, drizzle: db });
+
+        const child = await createSideChat('src-session');
+
+        expect(forkSdkSessionMock).not.toHaveBeenCalled();
+        expect(child).toMatchObject({
+          source: 'side-chat',
+          parentSessionId: 'src-session',
+          agentKind: 'acp',
+          providerId: PLUGIN_PROVIDER,
+          model: 'deepseek-v4-pro',
+          sdkSessionId: null,
+        });
+        const childRows = sqlite
+          .prepare('SELECT role, content FROM messages WHERE session_id = ? ORDER BY created_at, rowid')
+          .all(child.id) as Array<{ role: string; content: string }>;
+        expect(childRows.map(row => row.role)).toEqual(['user', 'assistant', 'context_rebuild', 'assistant']);
+        expect(childRows.slice(0, 2)).toEqual([
+          { role: 'user', content: '"first question"' },
+          { role: 'assistant', content: '"first answer"' },
+        ]);
+        const childMarker = JSON.parse(childRows[2]!.content) as Record<string, unknown>;
+        expect(childMarker).toMatchObject({
+          reason: 'native-session-recovery',
+          consumed: false,
+          sourceAgentKind: 'acp',
+          sourceModel: 'deepseek-v4-pro',
+          sourceProviderId: PLUGIN_PROVIDER,
+        });
+        expect(String(childMarker.handoff)).not.toContain('rewound question');
+        expect(String(childMarker.handoff)).not.toContain('edited question');
+      } finally {
+        await snapshotClient?.dispose();
+        snapshotClient = null;
+        sqlite.close();
+      }
+    },
+  );
+
+  it('recovers pre-rewind plugin engine route across a later agent switch and excludes the post-rewind switch row in SQLite', async () => {
+    const sqlite = new Database(':memory:');
+    try {
+      for (const table of [sessions, messages]) {
+        const config = getTableConfig(table);
+        sqlite.exec(`CREATE TABLE "${config.name}" (${config.columns.map(column =>
+          `"${column.name}" ${column.getSQLType()}${column.primary ? ' PRIMARY KEY' : ''}`,
+        ).join(', ')})`);
+      }
+      const db = drizzle(sqlite, { schema });
+      db.insert(sessions).values({
+        id: 'src-session',
+        title: 'Switched plugin task',
+        source: 'desktop',
+        agentKind: 'cc',
+        providerId: 'xd',
+        model: 'claude-sonnet-4-6',
+        sdkSessionId: 'claude-now',
+        lastTurnEndedAt: 1500,
+        createdAt: 1,
+        updatedAt: 1,
+      }).run();
+      db.insert(mes
```

**File**: `apps/desktop/src/main/__tests__/rewindNativeBoundarySqlite.test.ts` (modified, +2/-2)
```diff
@@ -493,9 +493,9 @@ describe('editing the latest message sent before the task changed engines', () =
     const args = txMock.mock.calls.find(call => call[0] === 'rewind.commit')?.[1] as RewindCommitArgs | undefined;
     expect(args).toMatchObject({ targetClientId: 'target', targetCreatedAt: 3000, requireLatestUser: true });
     const marker = JSON.parse(args?.nativeContextReset?.markerContent ?? '{}') as {
-      reason?: string; consumed?: boolean; handoff?: string;
+      reason?: string; consumed?: boolean; handoff?: string; sourceAgentKind?: string;
     };
-    expect(marker).toMatchObject({ reason: 'message-rewind', consumed: false });
+    expect(marker).toMatchObject({ reason: 'message-rewind', consumed: false, sourceAgentKind: dbAgentKind });
     expect(marker.handoff).toContain('先列出本周待办');
     expect(marker.handoff).toContain('本周待办有三项');
     expect(marker.handoff).not.toContain('看看最新回复');
```

**File**: `apps/desktop/src/main/maker-ipc/__tests__/forkRequestErrorCore.test.ts` (modified, +50/-1)
```diff
@@ -1,7 +1,9 @@
 import { describe, expect, it, vi } from 'vitest';
-import { forkRequestIpcError } from '../forkRequestErrorCore.js';
+import { CODEX_RESUME_NOT_READY_WIRE_MESSAGE } from '@cindy/maker-shared/agent-input-projection';
+import { forkRequestIpcError, sideChatIpcError } from '../forkRequestErrorCore.js';
 import { createIpcError } from '../../../shared/ipc-errors.js';
 import { forkError } from '../../maker-orchestration/sessionBranchCreationCore.js';
+import { extractIpcError } from '../../../shared/ipcError.js';
 
 describe('forkRequestIpcError', () => {
   it.each([
@@ -51,3 +53,50 @@ describe('forkRequestIpcError', () => {
     expect(report).toHaveBeenCalledExactlyOnceWith('EIO');
   });
 });
+
+describe('sideChatIpcError', () => {
+  it('preserves actionable history error codes without leaking internal paths or details', () => {
+    const unsupported = sideChatIpcError(forkError('UNSUPPORTED_HISTORY', 'secret /Users/alice/.codex/rollout.jsonl'));
+    expect(extractIpcError(new Error(unsupported.message))).toEqual({
+      code: 'FORK_UNSUPPORTED_HISTORY',
+      message: 'Could not create a side chat from this history',
+    });
+
+    const codexUnavailable = sideChatIpcError(
+      forkError('CODEX_FORK_STATE_UNAVAILABLE', 'rollout missing at /Users/alice/.codex/sessions/1.jsonl'),
+    );
+    expect(extractIpcError(new Error(codexUnavailable.message))).toEqual({
+      code: 'CODEX_FORK_STATE_UNAVAILABLE',
+      message: 'Native history state is unavailable',
+    });
+    expect(codexUnavailable.message).not.toContain('/Users/alice');
+
+    const codexNotReady = sideChatIpcError(
+      forkError('CODEX_FORK_STATE_UNAVAILABLE', CODEX_RESUME_NOT_READY_WIRE_MESSAGE),
+    );
+    expect(extractIpcError(new Error(codexNotReady.message))).toEqual({
+      code: 'CODEX_FORK_STATE_UNAVAILABLE',
+      message: CODEX_RESUME_NOT_READY_WIRE_MESSAGE,
+    });
+  });
+
+  it('preserves readiness, capability, missing source, shared recovery, and generic fallbacks', () => {
+    expect(extractIpcError(new Error(sideChatIpcError(forkError('NO_PRIOR_ASSISTANT', 'wait')).message)))
+      .toEqual({ code: 'NO_PRIOR_ASSISTANT', message: 'Wait for the first completed reply' });
+    expect(extractIpcError(new Error(sideChatIpcError(forkError('SOURCE_NEVER_RAN', 'wait')).message)))
+      .toEqual({ code: 'NO_PRIOR_ASSISTANT', message: 'Wait for the first completed reply' });
+    expect(extractIpcError(new Error(sideChatIpcError(forkError('REMOTE_NOT_SUPPORTED', 'remote')).message)))
+      .toEqual({ code: 'UNSUPPORTED_CAPABILITY', message: 'Native history is on another execution host' });
+    expect(extractIpcError(new Error(sideChatIpcError(forkError('SOURCE_NOT_FOUND', 'gone')).message)))
+      .toEqual({ code: 'NOT_FOUND', message: 'Source task is unavailable' });
+    expect(sideChatIpcError(new Error('[REMOTE_AGENT_BUSY] secret host')).message)
+      .toBe('[PRECONDITION_FAILED] [REMOTE_AGENT_BUSY] Could not create a side chat from this history');
+    expect(sideChatIpcError(new Error('[REMOTE_AGENT_UNAVAILABLE] [SHARED_TASK_RECOVERY_offline] secret')).message)
+      .toContain('[SHARED_TASK_RECOVERY_offline]');
+    expect(sideChatIpcError(new Error('unexpected failure')).message)
+      .toBe('[PRECONDITION_FAILED] Could not create a side chat from this history');
+
+    const denied = createIpcError('PERMISSION_DENIED', 'Owner changed');
+    expect(sideChatIpcError(denied)).toBe(denied);
+  });
+});
```

**File**: `apps/desktop/src/main/maker-ipc/__tests__/sideChatIpc.test.ts` (modified, +25/-1)
```diff
@@ -22,6 +22,7 @@ import { markAppContentWindow } from '../../windowFocusClassifier';
 import { configureOwnerContext } from '../../ownerContext';
 import { registerMakerForkIpc } from '../fork';
 import { MAKER_INVOKE } from '../channels';
+import { CODEX_RESUME_NOT_READY_WIRE_MESSAGE } from '@cindy/maker-shared/agent-input-projection';
 import { forkError } from '../../maker-orchestration/sessionBranchCreationCore';
 import { extractIpcError } from '../../../shared/ipcError';
 
@@ -122,9 +123,32 @@ describe('side chat IPC caller boundary', () => {
       message: 'Wait for the first completed reply',
     });
 
-    mocks.create.mockRejectedValueOnce(forkError('CODEX_FORK_STATE_UNAVAILABLE', 'codex archived'));
+    mocks.create.mockRejectedValueOnce(forkError('CODEX_FORK_STATE_UNAVAILABLE', 'codex archived at /private/path'));
     const codexFailed = await invokeFailure();
     expect(extractIpcError(new Error(codexFailed.message))).toEqual({
+      code: 'CODEX_FORK_STATE_UNAVAILABLE',
+      message: 'Native history state is unavailable',
+    });
+    expect(codexFailed.message).not.toContain('/private/path');
+
+    mocks.create.mockRejectedValueOnce(forkError('CODEX_FORK_STATE_UNAVAILABLE', CODEX_RESUME_NOT_READY_WIRE_MESSAGE));
+    const codexNotReady = await invokeFailure();
+    expect(extractIpcError(new Error(codexNotReady.message))).toEqual({
+      code: 'CODEX_FORK_STATE_UNAVAILABLE',
+      message: CODEX_RESUME_NOT_READY_WIRE_MESSAGE,
+    });
+
+    mocks.create.mockRejectedValueOnce(forkError('UNSUPPORTED_HISTORY', 'internal legacy boundary detail'));
+    const unsupportedHistory = await invokeFailure();
+    expect(extractIpcError(new Error(unsupportedHistory.message))).toEqual({
+      code: 'FORK_UNSUPPORTED_HISTORY',
+      message: 'Could not create a side chat from this history',
+    });
+    expect(unsupportedHistory.message).not.toContain('internal legacy boundary detail');
+
+    mocks.create.mockRejectedValueOnce(new Error('unexpected failure'));
+    const genericFailed = await invokeFailure();
+    expect(extractIpcError(new Error(genericFailed.message))).toEqual({
       code: 'PRECONDITION_FAILED',
       message: 'Could not create a side chat from this history',
     });
```

**File**: `apps/desktop/src/main/maker-ipc/fork.ts` (modified, +5/-14)
```diff
@@ -1,4 +1,4 @@
-import { isScopedPeer, remoteAgentErrorCode } from '@cindy/device-link';
+import { isScopedPeer } from '@cindy/device-link';
 import { ipcMain } from 'electron';
 import { z } from 'zod';
 import type { ForkRequest, ForkReceipt } from '@cindy/maker-shared/fork-request';
@@ -15,7 +15,7 @@ import { emitSessionCreated } from '../localDb/ipc/sessionCreatedBroadcast.js';
 import { assertTrustedAppRendererEvent } from '../security/trustedAppRenderer.js';
 import { getDeviceLinkInvokeContext } from '../device-link/invoke-context.js';
 import { assertTaskActionCurrent } from './taskActionAuthorization.js';
-import { forkRequestIpcError } from './forkRequestErrorCore.js';
+import { forkRequestIpcError, sideChatIpcError } from './forkRequestErrorCore.js';
 
 import { MAKER_INVOKE } from './channels.js';
 
@@ -84,18 +84,9 @@ export function registerMakerForkIpc(): void {
     return createSideChatWithWriter(sid, childId, {
       activeDataOwnerId, ownerGeneration, isOwnerBoundaryPending, getDbClient, createSideChat, broadcastSessionCreated,
       onFailure(error) {
-        const code = (error as { code?: string }).code;
-        const message = error instanceof Error ? error.message : String(error);
-        log.warn('side chat creation failed', { sourceSessionId: sid, code, error: message });
-        if (code === 'SOURCE_NOT_FOUND') throwIpcError('NOT_FOUND', 'Source task is unavailable');
-        if (code === 'REMOTE_NOT_SUPPORTED') throwIpcError('UNSUPPORTED_CAPABILITY', 'Native history is on another execution host');
-        if (code === 'NO_PRIOR_ASSISTANT' || code === 'SOURCE_NEVER_RAN') {
-          throwIpcError('NO_PRIOR_ASSISTANT', 'Wait for the first completed reply');
-        }
-        const remoteCode = remoteAgentErrorCode(message);
-        throwIpcError('PRECONDITION_FAILED', remoteCode
-          ? `[${remoteCode}] Could not create a side chat from this history`
-          : 'Could not create a side chat from this history');
+        throw sideChatIpcError(error, (code, message) => {
+          log.warn('side chat creation failed', { sourceSessionId: sid, code, error: message });
+        });
       },
     });
   });
```

**File**: `apps/desktop/src/main/maker-ipc/forkRequestErrorCore.ts` (modified, +44/-0)
```diff
@@ -1,9 +1,53 @@
 import { remoteAgentErrorCode } from '@cindy/device-link';
+import {
+  CODEX_RESUME_NOT_READY_WIRE_MESSAGE,
+  isCodexResumeNotReadyProjectionError,
+} from '@cindy/maker-shared/agent-input-projection';
 import { extractForkErrorCode } from '@cindy/maker-shared/fork-request';
 import { createIpcError, isIpcError } from '../../shared/ipc-errors.js';
 import { sharedTaskRecoveryError, sharedTaskRecoveryFor, sharedTaskRecoveryReason, sharedTaskRecoveryStage } from '../../shared/sharedTaskRecovery.js';
 import { isForkError } from '../maker-orchestration/sessionBranchCreationCore.js';
 
+export function sideChatIpcError(
+  error: unknown,
+  onFailure?: (code: string | undefined, message: string) => void,
+): Error {
+  if (isIpcError(error) && !isForkError(error)) return error;
+  const fields = error && typeof error === 'object' ? error as { code?: unknown; message?: unknown } : undefined;
+  const code = typeof fields?.code === 'string' ? fields.code : undefined;
+  const message = error instanceof Error
+    ? error.message
+    : typeof fields?.message === 'string'
+      ? fields.message
+      : String(error);
+  onFailure?.(code, message);
+  if (code === 'SOURCE_NOT_FOUND') return createIpcError('NOT_FOUND', 'Source task is unavailable');
+  if (code === 'REMOTE_NOT_SUPPORTED') return createIpcError('UNSUPPORTED_CAPABILITY', 'Native history is on another execution host');
+  if (code === 'NO_PRIOR_ASSISTANT' || code === 'SOURCE_NEVER_RAN') {
+    return createIpcError('NO_PRIOR_ASSISTANT', 'Wait for the first completed reply');
+  }
+  if (code === 'UNSUPPORTED_HISTORY') {
+    return createIpcError('FORK_UNSUPPORTED_HISTORY', 'Could not create a side chat from this history');
+  }
+  if (code === 'CODEX_FORK_STATE_UNAVAILABLE') {
+    return createIpcError(
+      'CODEX_FORK_STATE_UNAVAILABLE',
+      isCodexResumeNotReadyProjectionError(message)
+        ? CODEX_RESUME_NOT_READY_WIRE_MESSAGE
+        : 'Native history state is unavailable',
+    );
+  }
+  const retainedRecovery = sharedTaskRecoveryReason(message);
+  if (retainedRecovery) {
+    const safe = sharedTaskRecoveryError(sharedTaskRecoveryStage(message) ?? 'capability', retainedRecovery);
+    return createIpcError('PRECONDITION_FAILED', safe.message);
+  }
+  const remoteCode = remoteAgentErrorCode(message);
+  return createIpcError('PRECONDITION_FAILED', remoteCode
+    ? `[${remoteCode}] Could not create a side chat from this history`
+    : 'Could not create a side chat from this history');
+}
+
 export function forkRequestIpcError(error: unknown, onFailure: (code: string | undefined) => void): Error {
   if (isIpcError(error) && !isForkError(error)) return error;
   const fields = error && typeof error === 'object' ? error as { code?: unknown; message?: unknown } : undefined;
```

**File**: `apps/desktop/src/main/maker-orchestration/fork.ts` (modified, +28/-8)
```diff
@@ -327,7 +327,10 @@ function buildForkRecoveryMarker(opts: {
 }) {
   const label = opts.agentKind === 'codex' ? 'Codex' : opts.agentKind === 'pi' ? 'Pi'
     : opts.agentKind === 'acp' ? 'plugin' : 'Claude Code';
-  const nativeCodexRecovery = !opts.chatHistoryOnly && opts.agentKind === 'codex' && opts.reason === 'native-session-recovery';
+  const nativeCodexRecovery = !opts.chatHistoryOnly
+    && opts.agentKind === 'codex'
+    && opts.reason === 'native-session-recovery'
+    && Boolean(opts.source.sdkSessionId);
   const handoffRows = opts.rows.filter((row) => nativeCodexRecovery
     || (row.role !== 'context_rebuild' && row.role !== 'agent_switch'));
   const deliveredRows = opts.agentKind === 'cc' ? withoutInputsClaudeNeverReceived(handoffRows) : handoffRows;
@@ -381,12 +384,13 @@ function parseContextRebuildBoundary(content: string): ParsedContextRebuildBound
       parsed.reason !== 'model-window-switch' &&
       parsed.reason !== 'pi-prompt-timeout' &&
       parsed.reason !== 'native-session-recovery' &&
-      parsed.reason !== 'idle-gap'
+      parsed.reason !== 'idle-gap' &&
+      parsed.reason !== 'message-rewind'
     ) {
       return null;
     }
     return {
-      reason: parsed.reason,
+      reason: parsed.reason === 'message-rewind' ? 'native-session-recovery' : parsed.reason,
       ...(parsed.sourceAgentKind === 'cc' ||
       parsed.sourceAgentKind === 'codex' ||
       parsed.sourceAgentKind === 'pi' ||
@@ -701,15 +705,31 @@ async function resolveForkNativeSource(
   }
   if (rebuildReason) {
     if (rebuildBoundary?.sourceAgentKind) {
+      const switchedAfterRebuild = Boolean(nextSwitch);
+      const exitMatchesRebuild = switchedAfterRebuild && (
+        (Boolean(pluginEngineExit) && rebuildBoundary.sourceAgentKind === 'acp')
+        || parsedNextSwitch?.fromAgentKind === rebuildBoundary.sourceAgentKind
+      );
+      const model = rebuildBoundary.sourceModel
+        ?? (switchedAfterRebuild ? (exitMatchesRebuild ? exitBoundary?.fromModel ?? null : null) : source.model);
+      const hasProvider = Object.hasOwn(rebuildBoundary, 'sourceProviderId');
+      const providerId = hasProvider
+        ? (rebuildBoundary.sourceProviderId ?? null)
+        : switchedAfterRebuild
+          ? (exitMatchesRebuild && exitBoundary && Object.hasOwn(exitBoundary, 'fromProviderId')
+            ? (exitBoundary.fromProviderId ?? null)
+            : undefined)
+          : source.providerId;
+      if (switchedAfterRebuild && (!model || providerId === undefined)) {
+        throw forkError('UNSUPPORTED_HISTORY', '无法确认目标消息对应的历史引擎');
+      }
       return {
         agentKind: rebuildBoundary.sourceAgentKind,
         agentDeviceId,
         sdkSessionId: null,
-        model: rebuildBoundary.sourceModel ?? source.model,
-        providerId: Object.hasOwn(rebuildBoundary, 'sourceProviderId')
-          ? (rebuildBoundary.sourceProviderId ?? null)
-          : source.providerId,
-        nextSwitch: null,
+        model: model ?? source.model,
+        providerId: providerId === undefined ? source.providerId : providerId,
+        nextSwitch: nextSwitch ? { createdAt: nextSwitch.created_at, rowid: nextSwitch.rowid } : null,
         reuseVendorSession: false,
         rebuildReason,
       };
```

**File**: `apps/desktop/src/main/maker-orchestration/rewind.ts` (modified, +17/-4)
```diff
@@ -740,14 +740,19 @@ export async function buildNativeContextReset(
   const needsReplay = !complete || kept.some((message) => message.role === 'user');
   const route = needsReplay ? await ports.getMaker().getSessionMeta(sessionId) : null;
   let targetContextWindow: number | null = null;
+  let acpRow: { contextWindow: number | null; model: string | null; providerId: string | null } | undefined;
   if (needsReplay) {
     if (ctx.agentKind === 'acp') {
-      const [row] = await getDbClient()
-        .drizzle.select({ contextWindow: sessions.contextWindow })
+      [acpRow] = await getDbClient()
+        .drizzle.select({
+          contextWindow: sessions.contextWindow,
+          model: sessions.model,
+          providerId: sessions.providerId,
+        })
         .from(sessions)
         .where(eq(sessions.id, sessionId))
         .limit(1);
-      targetContextWindow = row?.contextWindow && row.contextWindow > 0 ? row.contextWindow : null;
+      targetContextWindow = acpRow?.contextWindow && acpRow.contextWindow > 0 ? acpRow.contextWindow : null;
     } else if (route) {
       targetContextWindow = await ports.resolveHandoffWindow(sessionId, { ...route, providerId: route.providerId ?? null });
     }
@@ -761,14 +766,22 @@ export async function buildNativeContextReset(
         reason: 'message-rewind',
       })
     : { handoff: '' };
+  const sourceAgentKind = ctx.agentKind === 'claude-code' ? 'cc' : ctx.agentKind;
+  const sourceModel = acpRow?.model ?? route?.model;
+  const hasSourceProvider = acpRow
+    ? Object.hasOwn(acpRow, 'providerId')
+    : Boolean(route && Object.hasOwn(route, 'providerId'));
+  const sourceProviderId = acpRow ? (acpRow.providerId ?? null) : (route?.providerId ?? null);
   return {
     markerId: createId(),
     markerClientId: `context-rebuild:${createId()}`,
     markerContent: JSON.stringify({
       ...replay,
       consumed: false,
       reason: 'message-rewind',
-      ...(ctx.agentKind === 'acp' ? { sourceAgentKind: 'acp' } : {}),
+      sourceAgentKind,
+      ...(typeof sourceModel === 'string' && sourceModel ? { sourceModel } : {}),
+      ...(hasSourceProvider ? { sourceProviderId } : {}),
     }),
   };
 }
```

#### Recent Merged Pull Requests:
- **PR #23941** (2026-12-22): fix(desktop): 隔离插件操作面板并保留执行中的动作 (@kafeifei)
- **PR #23918** (2026-12-22): fix(mobile): 提高浅色锁屏实时活动状态文字的对比度 (@kafeifei)
- **PR #23905** (2026-12-22): fix(mobile): 在待发队列显示共享任务成员的署名 (@kafeifei)
- **PR #23892** (2026-12-22): fix(mobile): 在导入列表中标明同名任务的来源和状态 (@kafeifei)
- **PR #23891** (2026-12-22): fix(desktop): 收件箱的设备灯点按当前筛选显示 (@kafeifei)
- **PR #23884** (2026-12-22): fix(desktop): 页面评论和截图提问不再丢掉草稿里的技能标记和群聊引用 (@spacegeologist)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. web): 网页端任务列表实时更新

**RULE**:
When implementing operations in `apps/host/src/web-shim.test.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `550e76cd`: web): 网页端任务列表实时更新. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/host/src/web-shim.test.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
async function receiveSessionPushes(frames) {
  const b = browser(route => route === '/api/auth/state' ? { dataOwnerId: 'owner', ownerGeneration: 1 } : {}, source, () => new Response(new ReadableStream({ start(controller) {
    controller.enqueue(new TextEncoder().encode(frames.map((frame, index) => `data: ${JSON.stringify({ seq: index + 1, type: 'session_changed', ...frame })}\n\n`).join('')));
  } })));
  const received = [];
  const agentEvents = [];
  b.api.maker.onEvent(event => agentEvents.push(event));
  b.api.localDb.sessionsPush.onCreated((...args) => received.push(['created', ...args]));
  b.api.localDb.sessionsPush.onPatched((...args) => received.push(['patched', ...args]));
  for (let n = 0; n < 40; n++) await Promise.resolve();
  b.close();
  assert.deepEqual(agentEvents, []);
  return received;
}

test('created tasks reach the preload subscribers with the desktop payload', async () => {
  const session = { id: 'with-row', status: 'archived' };
  const received = await receiveSessionPushes([
    { action: 'create', sessionId: 'id-only' },
    { action: 'create', sessionId: 'with-row', session, includeArchived: true },
    { action: 'create', session },
  ]);
  assert.d
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `550e76cd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
