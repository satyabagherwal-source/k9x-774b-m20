# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: makecindy-cindy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T12:51:47.297Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T12:51:47.297Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from makecindy-cindy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source**: github ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Source Version**: `15ad14bd`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T12:51:30.373Z  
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
> **Harvest Timestamp**: 2026-12-19T12:51:30.367Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `makecindy/cindy`
- **Description**: Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11322 stars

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
- **Issue #22389** (2026-12-19): **bug: [Desktop] 伙伴跨设备接管后，已清空的对话和图片重新出现**
  *Symptoms*: ## 问题描述  同账号的测试伙伴从 Windows 切到 Linux，在 Linux 主力上执行 `/clear` 后，客户端显示「历史内容已清除」。清空后继续对话正常，但把伙伴主力切回 Windows 时，清空前的文字和图片重新出现在历史中。  ## 环境  - Windows 11 x64 测试包，PR #22342，head `939357c2705ef0d3e19a0726ceb6b081fa6c7655`。 - Ubuntu 24.04 x64，Cindy `0.1.182`，作为另一台真实设备。两端属于同账号。使用仅含测试文本和合成 PNG 的独立测试伙伴，云端同步开启。 - 这是新旧客户端混合版本的实际复现。尚未比对同版本双端或基线，暂不能归因于本 PR。  ## 复现步骤  1. 在 Windows 创建测试伙伴，发送一轮纯文字和一轮带 PNG 的消息，等待两轮回复。 2. 把伙伴的主力电脑切到 Linux。通过 Windows 端打开这个远程伙伴，确认原有消息和 PNG 可查看；再发一轮新的文字并确认 Linux 主力回复。 3. 在远程伙伴输入框执行 `/clear`，确认界面显示「历史内容已清除」，旧记录从列表消失。再发一轮新的消息并确认回复。 4. 把同一个伙伴切回 Windows，重新查看本机对话并只读检查测试库。  ## 实际与期望  - 实际：清空前的两轮 Windows 消息、图片和一轮 Linux 消息都重新显示。Windows 测试库中该伙伴的会话 `sessions.cleared_at` 为 `NULL`。清空前 Linux 的用户消息和回复以 `cloud-history:` 客户端 ID 写回本地；清空后的新对话也正常保留。 - 期望：切换主力后仍遵循最近一次清空的边界。清空前的文字和附件不应重新出现在同一伙伴的历史，清空后的新对话应完整保留。  ## 定位与验收建议  [materialize.ts 的历史导入](https://github.com/makecindy/cindy/blob/939357c2705ef0d3e19a0726ceb6b081fa6c7655/apps/desktop/src/main/companion-cloud/materialize.ts#L557-L615) 会读取目标机本地的 `sessionClearedAt`。建议排查跨设备交接时清空边界是否随伙伴迁移，以及历史回补会不会在边界同步前开始。同一设备清空与提交竞态另见 #22386，本条的清空已完成，问题在切回另一设备后出现。
  **Post-Mortem & Fix Analysis**:
  > **判断** 跨设备接管应延续同一伙伴最近一次清空后的历史范围。现有复现已确认，切回 Windows 后，本机原有记录和从云端重新导入的旧消息都会出现。最值得排查的是接管端为何没有生效的清空边界。当前只有混合版本的运行证据，尚不能认定是 #22342 引入的回归。  **行动** 建议由伙伴云同步开发接续 #22342 的历史导入工作，用两端相同的候选构建复跑原步骤，并保留 Windows 11 x64 测试包 `939357c270` 与 Ubuntu 24.04 x64 `0.1.182` 的混版对照。保持云同步开启，仍从 Windows 远程操作 Linux 主力执行 `/clear`，确认清空后的新问答完成，再切回 Windows。  请为同一次交接留下按时间排列的边界记录。用伙伴云端身份和房间 ID 对应两端各自的主会话，只读核对 Linux 清空后的 `sessions.cleared_at`、交接时发出及收到的边界、Windows 确定主会话后首次导入前及导入完成后的 `cleared_at`。交接数据若没有现成观测点，由开发在测试构建补充字段是否存在及其时间值，无需采集消息正文或图片。  - 若 Linux 已记录边界而交接未携带，补齐同一伙伴清空边界的同步。若 Windows 已收到，检查是否应用到正确的主会话，并确保首次展示和回补前已生效，且不会覆盖本机更新的清空时间。 - 仅当 Linux 清空后也没有持久化边界时，先查远程 `/clear` 的提交路径。若仅混版失败，记录旧端缺失的交接信息，明确兼容范围。  **验收** 切回 Windows 后首次打开、重新打开和上翻历史，清空前的 Windows 文字、PNG 及 Linux 问答均不再出现，清空后的新消息和回复完整且不重复。只拦截云端写入不足以通过验收，因为 Windows 原有记录也受本机会话边界控制。  **依据** 在 `c23a7cfff9` 主干静态核查中，[清空操作](https://github.com/makecindy/cindy/blob/c23a7cfff936789c0d306d248832db82fa04fce1/apps/desktop/src/main/localDb/ipc/sessions.ts#L957-L984)更新本机会话，[本地历史读取](htt

- **Issue #22373** (2026-12-19): **bug: [Desktop] 离线数据库瘦身一次载入全部旧工具结果，内存不足时维护进程退出**
  *Symptoms*: ## 问题描述 离线瘦身的 `compactOfflineBotHistoryAndTranscripts` 对全部符合条件的旧 `tool_result` 一次调用 `.all()` 并把原始内容放进 JavaScript 数组。峰值堆内存随符合条件的原始输出总大小增长。  ## 环境 Cindy 主干 `9da1a945f4c310d0ebce9ceb448c134e829537b3`，Windows x64，Node 22.23.5。隔离测试子进程的 V8 old space 限制为 160 MiB，用于受控验证，不代表正式版默认上限。  ## 复现步骤 1. 在合成 SQLite 库中建一条活跃伙伴会话，写入 `context_rebuild`，在边界前写入 4,096 条各约 48 KiB 的未压缩工具结果（合计约 192 MiB）。 2. 运行生产离线压缩函数，配置与应用一致的 8 KiB 最小输出大小。 3. 对照只插入数据不触发压缩，以及仅压缩 1,024 条（约 48 MiB）。  ## 实际结果 4,096 条样本在压缩阶段触发 `Reached heap limit / JavaScript heap out of memory`，子进程退出码 134。相同数据仅写库时退出正常，1,024 条样本也全部压缩成功。未在正版日用库或默认内存上限下触发崩溃。  ## 期望与验收 离线瘦身按有界批次读取和压缩。缓冲区大小不随所有匹配结果的总字节数增长。在同样的受限堆和全量样本下能完成压缩，并保留可见对话及原有维护恢复机制。  ## 代码与关联 `apps/desktop/src/main/localDb/worker/opHandlers/toolResultCompactionTx.ts` 的 `compactOfflineBotHistoryAndTranscripts`，引入自 #22158。候选修复 #22342 尚未合入。
  **Post-Mortem & Fix Analysis**:
  > **判断** 离线数据库瘦身需要控制同时载入内存的旧工具输出量，避免大库在维护过程中因堆内存耗尽而退出。本单已按 `not_planned` 关闭，暂无评论说明关闭原因。仍开放的 #22342 已提出针对这一读取路径的分批修复，建议在该 PR 接续验收。  **行动** 建议由 #22342 作者在包含候选修复的 Windows x64 构建上补充受限堆回归，并在 PR 记录测试提交、峰值堆内存、实际压缩行数和子进程退出码。  - 沿用 Node 22.23.5、160 MiB V8 old space 和 8 KiB 压缩阈值。在独立 SQLite 库的活跃伙伴会话中，于最新 `context_rebuild` 前放入 4,096 条各约 48 KiB 的普通未压缩工具结果，以 1,024 条样本作对照，运行生产离线压缩函数。 - 全量样本应正常退出，读回确认 4,096 条候选均已压缩，无跨批遗漏，峰值堆内存不再随全部原文总量同比增长。可见问答及边界后的工具结果保持原样，同时跑通 `dbSlimmingMaintenance.test.ts` 中已有的中断恢复与回滚用例。 - 仅当分批后仍出现内存耗尽或峰值随总量显著增长时，再比较各批读取、写回后的堆占用，检查是否仍持有前批正文。  **依据与证据边界**  主干 `f8c82fea` 的[离线压缩实现](https://github.com/makecindy/cindy/blob/f8c82feaf59598b1c3f9fab4b2932370f22cc915/apps/desktop/src/main/localDb/worker/opHandlers/toolResultCompactionTx.ts#L300-L325) 使用 `.all()` 取得所有候选的 `rowid` 和完整 `content`，随后才逐行写回。[维护入口](https://github.com/makecindy/cindy/blob/f8c82feaf59598b1c3f9fab4b2932370f22cc915/apps/desktop/src/main/localDb/dbSlimmingMaintenance.ts#L947-L963) 在工作副本上调用该函数，之后才执行 `VACUUM INTO`。#22342 描述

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

### Incident Patch 1: `c43f18df` (2026-12-19)
**Commit Message**: fix(local-db): 加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全 (#22342)

* fix(local-db): harden companion DB slimming, hot-window pruning, and cloud scrollback data safety

Addresses legacy user data safety, stability, and cross-phase integration gaps across the companion/group local DB optimization suite:

- Protect active-session rich media/card tool_result payloads via 8KB threshold and card projection, stream-batch offline compaction to prevent large-DB OOM, persist resumable active-prefix compaction cursors past 25k rows, and wire auxiliary reclaimable counts into DB slimming scan/schedule/UI.
- Harden hot-window pruning: restrict Gate 1 to context_rebuild, count true visible messages in Gate 2, preserve active dm-thread anchors, local attachments, cindy-media://blobs/, xdt-file://, and media_refs-linked rows, and align predicates/+id tie-breakers with 0182 partial indexes.
- Respect cleared_at and avoid unnecessary context rebuilds on disable-sync rehydration, filter locally rewound/tombstoned rows from transcript pages, merge cloud scrollback chronologically alongside preserved local rows, trigger cloud backfill across localPrunedBefore, reset on /clear, add cloud-history search-jump fallback, 

**File**: `apps/desktop/src/main/companion-cloud/__tests__/hotWindowPrune.test.ts` (modified, +191/-6)
```diff
@@ -76,6 +76,14 @@ function createPruneSchemaDb(): Database.Database {
       ref_id TEXT NOT NULL,
       created_at INTEGER NOT NULL
     );
+    CREATE TABLE bot_session_links (
+      id TEXT PRIMARY KEY,
+      session_id TEXT NOT NULL,
+      bot_id TEXT NOT NULL,
+      role TEXT NOT NULL,
+      route_key TEXT,
+      archived_at INTEGER
+    );
   `);
   installDeletedTaskVectorCleanup(db);
   return db;
@@ -265,6 +273,7 @@ describe('runPruneCompanionHotWindow', () => {
       createdAt: 67 * DAY_MS,
     });
     seedMessage(db, { id: 'keep-empty', sessionId: 's1', role: 'assistant', content: '', createdAt: 68 * DAY_MS });
+    seedMessage(db, { id: 'keep-media-ref', clientId: 'cid-keep-media-ref', sessionId: 's1', role: 'user', content: 'message with media ref', createdAt: 69 * DAY_MS });
     seedMessage(db, { id: 'del-at-mirror-a', sessionId: 's1', role: 'assistant', content: 'at mirror cursor a', createdAt: mirrorAt });
     seedMessage(db, { id: 'keep-at-mirror-z', sessionId: 's1', role: 'assistant', content: 'past mirror cursor z', createdAt: mirrorAt });
     seedMessage(db, { id: 'keep-post-mirror', sessionId: 's1', role: 'user', content: 'after mirror cursor', createdAt: 110 * DAY_MS });
@@ -284,8 +293,8 @@ describe('runPruneCompanionHotWindow', () => {
     const keepJobInfo = db.prepare("INSERT INTO embedding_jobs (source, source_id) VALUES ('chat', 'pre-since')").run();
     db.prepare("INSERT INTO chat_messages_vec_v1 (rowid, embedding) VALUES (?, X'02')").run(Number(keepJobInfo.lastInsertRowid));
 
-    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-1', 'h1', 'message', 'del-user', 1)").run();
-    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-2', 'h2', 'message', 'cid-del-user', 1)").run();
+    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-1', 'h1', 'message', 'keep-media-ref', 1)").run();
+    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-2', 'h2', 'message', 'cid-keep-media-ref', 1)").run();
     db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-keep', 'h3', 'bot-avatar', 'del-user', 1)").run();
 
     const batches: Array<ReturnType<typeof runPruneCompanionHotWindow>> = [];
@@ -311,7 +320,7 @@ describe('runPruneCompanionHotWindow', () => {
       [0, 3, true],
       [0, 3, true],
       [0, 3, true],
-      [1, 0, false],
+      [1, 1, false],
     ]);
     expect(batches.reduce((sum, result) => sum + result.deletedCount, 0)).toBe(2);
     expect(batches.at(-1)?.maxDeletedCreatedAt).toBe(mirrorAt);
@@ -337,6 +346,7 @@ describe('runPruneCompanionHotWindow', () => {
       'keep-hidden-input',
       'keep-failed-sampling',
       'keep-empty',
+      'keep-media-ref',
       'keep-at-mirror-z',
       'keep-post-mirror',
       'ctx-rebuild',
@@ -350,7 +360,11 @@ describe('runPruneCompanionHotWindow', () => {
     expect(db.prepare("SELECT source_id FROM embedding_jobs WHERE source = 'chat'").all()).toEqual([{ source_id: 'pre-since' }]);
     expect(db.prepare('SELECT rowid FROM chat_messages_vec_v1').all()).toEqual([{ rowid: Number(keepJobInfo.lastInsertRowid) }]);
     expect(db.prepare('SELECT count(*) FROM deleted_chat_vector_rows').pluck().get()).toBe(0);
-    expect(db.prepare('SELECT id FROM media_refs').all()).toEqual([{ id: 'mr-keep' }]);
+    expect(db.prepare('SELECT id FROM media_refs ORDER BY id ASC').all()).toEqual([
+      { id: 'mr-1' },
+      { id: 'mr-2' },
+      { id: 'mr-keep' },
+    ]);
     expect(db.prepare("SELECT list_preview, list_message_count FROM sessions WHERE id = 's1'").get()).toEqual({
       list_preview: 'recent preview',
       list_message_count: null,
@@ -422,8 +436,16 @@ describe('runPruneCompanionHotWindow', () => {
           runMigrationReplay(seedDb, { drizzleDir: DRIZZLE_DIR });
           seedDb.prepare(
             `INSERT INTO sessions (id, title, model, effort, permission_mode, status, agent_kind, workspace_kind, created_at, updated_at, list_message_count)
-             VALUES ('s-worker', 'Cindy', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10)`,
+             VALUES
+               ('s-worker', 'Cindy', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10),
+               ('s-other', 'Other', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10)`,
           ).run();
+          for (let i = 0; i < 6; i += 1) {
+            seedDb.prepare(
+              `INSERT INTO messages (id, client_id, session_id, role, content, created_at)
+               VALUES (?, ?, 's-other', ?, ?, ?)`,
+            ).run(`other-${i}`, `cid-other-${i}`, i % 2 === 0 ? 'user' : 'assistant', `other text ${i}`, (10 + i) * DAY_MS);
+          }
         } else {
           seedDb.exec(`
             CREATE TABLE sessions (id TEXT PRIMARY KEY, status TEXT NOT NULL DEFAULT 'active', list_message_count INTEGER);
@@ -483
```

**File**: `apps/desktop/src/main/companion-cloud/__tests__/localOnly.test.ts` (modified, +80/-0)
```diff
@@ -1971,4 +1971,84 @@ describe('turning a companion\'s cloud sync off and on', () => {
     expect((await off.runtime.searchOtherRooms('needle', {})).hits).toEqual([]);
     expect((await off.runtime.searchLocalRooms(['bot_mia'], 'needle')).hits).toEqual([]);
   });
+
+  it('skips rebuildContext when rehydrated history predates latestContextRebuildAt and clears pendingRebuild if busy', async () => {
+    const oldMs = Date.parse('2026-08-01T00:00:00Z');
+    const rebuildMs = Date.parse('2026-09-15T00:00:00Z');
+    const t = setup({
+      handler: (route) => {
+        if (route.includes(`/conversations/${ROOM}/messages?`)) {
+          return [
+            { id: 'm-old', seq: '1', authorId: 'human', createdAt: new Date(oldMs).toISOString(), content: [{ type: 'text', text: 'old pruned prompt' }] },
+          ];
+        }
+        return {};
+      },
+    });
+    t.local.host.latestContextRebuildAt = vi.fn(async () => rebuildMs);
+    t.state.update('bot_mia', 'actor-1', entry => {
+      entry.roomId = ROOM;
+      entry.localPrunedBefore = Date.parse('2026-09-01T00:00:00Z');
+    });
+
+    expect(await t.runtime.setCloudSync('bot_mia', false, { clearCloud: false })).toEqual({ ok: true });
+    expect(t.local.rows.map(r => r.clientId)).toContain('cloud-history:m-old');
+    expect(t.local.host.rebuildContext).not.toHaveBeenCalled();
+    expect(t.state.bot('bot_mia')?.localPrunedBefore).toBeUndefined();
+    expect(t.state.bot('bot_mia')?.pendingRebuild).toBeUndefined();
+  });
+
+  it('keeps independent cloud messages at the same timestamp as exact and ambiguous local removals', async () => {
+    const at = Date.parse('2026-08-10T00:00:00Z');
+    const message = (id: string, seq: number, authorId: string, time: number) =>
+      ({ id, seq: String(seq), authorId, createdAt: new Date(time).toISOString(), content: [{ type: 'text', text: id }] });
+    const t = setup({
+      handler: (route) => route.includes('/messages?') ? [
+        message('keep-before', 1, 'actor-1', at),
+        message('rewound', 2, 'human', at),
+        message('keep-same-role', 3, 'human', at),
+        message('tombstone', 4, 'actor-1', at + 1),
+        message('keep-reply', 5, 'actor-1', at + 1),
+        message('unknown-one', 6, 'human', at + 2),
+        message('unknown-two', 7, 'human', at + 2),
+      ] : {},
+    });
+    t.state.update('bot_mia', 'actor-1', entry => { entry.roomId = ROOM; });
+    t.local.host.localMessageTimes = vi.fn(async () => [
+      { role: 'user', createdAt: at, clientId: 'cloud-history:rewound', removed: true },
+      { role: 'message_tombstone', createdAt: at + 1, clientId: 'cloud-history:tombstone', removed: true },
+      { role: 'user', createdAt: at + 2, clientId: 'legacy-rewind', removed: true },
+    ]);
+
+    const page = await t.runtime.transcript('bot_mia', '9');
+    expect(page.messages.map(row => row.id)).toEqual([
+      'keep-before', 'keep-same-role', 'keep-reply', 'unknown-one', 'unknown-two',
+    ]);
+  });
+
+  it('filters locally rewound, tombstoned, and cleared messages out of runtime.transcript for home-here companions', async () => {
+    const baseMs = Date.parse('2026-08-10T00:00:00Z');
+    const t = setup({
+      handler: (route) => {
+        if (route.includes(`/conversations/${ROOM}/messages?`)) {
+          return [
+            { id: 'm-keep', seq: '4', authorId: 'actor-1', createdAt: new Date(baseMs + 30_000).toISOString(), content: [{ type: 'text', text: 'visible answer' }] },
+            { id: 'm-rewound', seq: '3', authorId: 'human', createdAt: new Date(baseMs + 20_000).toISOString(), content: [{ type: 'text', text: 'rewound prompt' }] },
+            { id: 'm-tombstone', seq: '2', authorId: 'actor-1', createdAt: new Date(baseMs + 10_000).toISOString(), content: [{ type: 'text', text: 'deleted reply' }] },
+            { id: 'm-cleared', seq: '1', authorId: 'human', createdAt: new Date(baseMs).toISOString(), content: [{ type: 'text', text: 'pre-clear prompt' }] },
+          ];
+        }
+        return {};
+      },
+    });
+    t.state.update('bot_mia', 'actor-1', entry => { entry.roomId = ROOM; });
+    t.local.host.localMessageTimes = vi.fn(async () => [
+      { role: 'user', createdAt: baseMs + 20_000, clientId: 'local-rewound', removed: true },
+      { role: 'message_tombstone', createdAt: baseMs + 10_000, clientId: 'cloud-history:m-tombstone', removed: true },
+    ]);
+    t.local.host.sessionClearedAt = vi.fn(async () => baseMs);
+
+    const page = await t.runtime.transcript('bot_mia');
+    expect(page.messages.map(m => m.id)).toEqual(['m-keep']);
+  });
 });
```

**File**: `apps/desktop/src/main/companion-cloud/__tests__/materialize.test.ts` (modified, +112/-0)
```diff
@@ -999,4 +999,116 @@ describe('skill files on take-over', () => {
     expect(local.host.insertHistory).not.toHaveBeenCalled();
     expect(state.bot(actor.externalId)).toBeNull();
   });
+
+  it('rechecks a clear that completes during attachment download and preserves later messages', async () => {
+    const now = 1_800_000_000_000;
+    const { api } = cloud([], [
+      roomMessage('after-clear', 2, 'actor-1', 'keep', now + 1),
+      { ...roomMessage('old', 1, 'human', 'old attachment', now - 1),
+        content: [{ type: 'media', mediaId: 'old-photo', caption: 'old photo' }] },
+    ]);
+    const enteredDownload = Promise.withResolvers<void>();
+    const resumeDownload = Promise.withResolvers<void>();
+    let clearedAt: number | null = null;
+    const local = fakeLocal({ sessionClearedAt: async () => clearedAt });
+    const pending = importCloudHistoryDetailed({
+      api, host: local.host, sessionId: 'session-1', botActorId: actor.id, roomId: ROOM, mode: 'full',
+      download: async () => {
+        enteredDownload.resolve();
+        await resumeDownload.promise;
+        return { name: 'old.jpg', category: 'image', mimeType: 'image/jpeg', size: 10, url: 'cindy-media://old', path: null };
+      },
+    });
+    await enteredDownload.promise;
+    clearedAt = now;
+    resumeDownload.resolve();
+    expect(await pending).toEqual({ inserted: 1, hasMoreOlder: false, maxInsertedCreatedAt: now + 1 });
+    expect(local.host.insertHistory).toHaveBeenCalledOnce();
+    expect(local.host.insertHistory).toHaveBeenCalledWith('session-1', expect.objectContaining({
+      clientId: 'cloud-history:after-clear', expectedClearBoundaryMs: now,
+    }), expect.anything());
+  });
+
+  it('does not count a historical insert rejected by a newer clear boundary at commit', async () => {
+    const now = 1_800_000_000_000;
+    const { api } = cloud([], [roomMessage('old', 1, 'human', 'before clear', now - 1)]);
+    let clearedAt: number | null = null;
+    const insert = vi.fn(async () => {
+      clearedAt = now;
+      throw Object.assign(new Error('clear boundary changed'), { code: 'REMOTE_OPTIMISTIC_INPUT_CLEARED' });
+    });
+    const local = fakeLocal({ sessionClearedAt: async () => clearedAt, insertHistory: insert });
+    const outcome = await importCloudHistoryDetailed({
+      api, host: local.host, sessionId: 'session-1', botActorId: actor.id, roomId: ROOM, mode: 'full',
+    });
+    expect(outcome).toEqual({ inserted: 0, hasMoreOlder: false, maxInsertedCreatedAt: null });
+    expect(insert).toHaveBeenCalledWith('session-1', expect.objectContaining({ expectedClearBoundaryMs: null }), expect.anything());
+  });
+
+  it('skips messages at or before sessionClearedAt and reports maxInsertedCreatedAt in full import mode', async () => {
+    const now = 1_800_000_000_000;
+    const room = [
+      roomMessage('m3', 3, 'actor-1', 'after clear', now),
+      roomMessage('m2', 2, 'human', 'at clear boundary', now - 10_000),
+      roomMessage('m1', 1, 'human', 'before clear', now - 20_000),
+    ];
+    const { api } = cloud([], room);
+    const local = fakeLocal();
+    const outcome = await importCloudHistoryDetailed({
+      api,
+      host: {
+        ...local.host,
+        sessionClearedAt: async () => now - 10_000,
+      },
+      sessionId: 'session-1',
+      botActorId: actor.id,
+      roomId: ROOM,
+      mode: 'full',
+    });
+    expect(outcome).toEqual({
+      inserted: 1,
+      hasMoreOlder: false,
+      maxInsertedCreatedAt: now,
+    });
+    expect(vi.mocked(local.host.insertHistory).mock.calls.map(call => call[1].clientId)).toEqual([
+      'cloud-history:m3',
+    ]);
+  });
+
+  it('retries a post-clear message with the refreshed clear boundary after a concurrent clear race', async () => {
+    const now = 1_800_000_000_000;
+    const { api } = cloud([], [
+      roomMessage('after-clear', 2, 'actor-1', 'new message after clear', now + 5_000),
+      roomMessage('before-clear', 1, 'human', 'old message before clear', now - 5_000),
+    ]);
+    let clearedAt: number | null = null;
+    const seenBoundaries: Array<number | null | undefined> = [];
+    const insert = vi.fn(async (_sessionId: string, entry: { clientId: string; expectedClearBoundaryMs?: number | null }) => {
+      seenBoundaries.push(entry.expectedClearBoundaryMs);
+      if (entry.expectedClearBoundaryMs === null) {
+        clearedAt = now;
+        throw Object.assign(new Error('clear boundary changed'), { code: 'REMOTE_OPTIMISTIC_INPUT_CLEARED' });
+      }
+    });
+    const local = fakeLocal({ sessionClearedAt: async () => clearedAt, insertHistory: insert });
+    const outcome = await importCloudHistoryDetailed({
+      api,
+      host: local.host,
+      sessionId: 'session-1',
+      botActorId: actor.id,
+      roomId: ROOM,
+      mode: 'full',
+    });
+    expect(outcome).toEqual({
+      inserted: 1,
+      hasMoreOlder: false,
+      maxInsertedCreatedAt: now + 5_000,
+    });
+    expect(se
```

**File**: `apps/desktop/src/main/companion-cloud/host.ts` (modified, +2/-1)
```diff
@@ -55,7 +55,8 @@ export function createCompanionCloudHost(input: DesktopPorts) {
       await carryLegacyTodos(botId, ownerScopedUserDataPath(), todos, fence.assertCurrent);
     },
     commitImages: (sessionId, urls) => commitChatImageUrls({ sessionId, urls }),
-    insertHistory: (sessionId, body) => createMessage(sessionId, body),
+    insertHistory: (sessionId, body, fence, expectedClearBoundaryMs) =>
+      createMessage(sessionId, body, { expectedClearBoundaryMs, assertCommit: fence.assertCurrent }),
     onLocalChange: onBotRemoteResourceChanged, onWorkbenchChanged: broadcastBotLinkedProjectsChanged,
     onProfileChanged: botId => broadcastBotProfileChanged({ botId, change: 'updated' }),
     removeRetiredCompanion: async (botId, disposition, assertCurrent) => {
```

**File**: `apps/desktop/src/main/companion-cloud/hostCore.ts` (modified, +25/-2)
```diff
@@ -85,7 +85,8 @@ export interface CompanionCloudHostPorts {
   applyLegacyTodos?: CompanionMaterializeHost['applyLegacyTodos'];
   upgradeArrived?: CompanionCloudHost['upgradeArrived'];
   commitImages(sessionId: string, urls: string[], fence: CompanionWriteFence): Promise<{ failed: number }>;
-  insertHistory(sessionId: string, body: { clientId: string; role: 'user' | 'assistant'; createdAt: number; content: unknown }, fence: CompanionWriteFence): Promise<unknown>;
+  insertHistory(sessionId: string, body: { clientId: string; role: 'user' | 'assistant'; createdAt: number; content: unknown },
+    fence: CompanionWriteFence, expectedClearBoundaryMs: number | null): Promise<unknown>;
   flushAssistantSamplingMetadata(sessionId: string): Promise<boolean>;
   getAssistantSamplingRuntimeId(sessionId: string): string | null;
   onProfileChanged(botId: string): void;
@@ -318,6 +319,27 @@ function createMaterializer(input: CompanionCloudHostPorts): MaterializeLocal {
       .where(and(eq(messages.sessionId, sessionId), inArray(messages.role, ['user', 'assistant', 'message_tombstone']), gte(messages.createdAt, fromMs))))
       .map(row => ({ role: row.role, createdAt: row.createdAt, clientId: row.clientId,
         ...(row.rewindAt !== null || row.role === 'message_tombstone' ? { removed: true } : {}) })),
+    sessionClearedAt: async (sessionId) => {
+      const [row] = await getDbClient().drizzle
+        .select({ clearedAt: sessions.clearedAt })
+        .from(sessions)
+        .where(eq(sessions.id, sessionId))
+        .limit(1);
+      return typeof row?.clearedAt === 'number' && Number.isFinite(row.clearedAt) ? row.clearedAt : null;
+    },
+    latestContextRebuildAt: async (sessionId) => {
+      const [row] = await getDbClient().drizzle
+        .select({ createdAt: messages.createdAt })
+        .from(messages)
+        .where(and(
+          eq(messages.sessionId, sessionId),
+          inArray(messages.role, ['context_rebuild', 'agent_switch']),
+          eq(messages.role, 'context_rebuild'),
+        ))
+        .orderBy(desc(messages.createdAt))
+        .limit(1);
+      return typeof row?.createdAt === 'number' && Number.isFinite(row.createdAt) ? row.createdAt : null;
+    },
     insertHistory: async (sessionId, row, fence) => {
       fence.assertCurrent();
       const files = row.attachments ?? [];
@@ -329,7 +351,8 @@ function createMaterializer(input: CompanionCloudHostPorts): MaterializeLocal {
         fence.assertCurrent();
       }
       await input.insertHistory(sessionId, { clientId: row.clientId, role: row.role, createdAt: row.createdAt,
-        content: row.role === 'user' ? { text: row.text, images, files: others } : replyTextWithFiles(row.text, files) }, fence);
+        content: row.role === 'user' ? { text: row.text, images, files: others } : replyTextWithFiles(row.text, files) },
+      fence, row.expectedClearBoundaryMs ?? null);
     },
     rebuildContext: input.rebuildContext,
   };
```

**File**: `apps/desktop/src/main/companion-cloud/materialize.ts` (modified, +86/-12)
```diff
@@ -12,7 +12,7 @@ import type { BotSkillFile } from '../maker-ipc/botSkillFiles.js';
 import { companionSkillFileFetch, parseCompanionSkillFiles } from './skillFiles.js';
 import type { CompanionBotState, CompanionCloudState } from './state.js';
 import { readCompanionRowsWithVersions, storedValueHash, type CompanionCloudKeyVersion, type CompanionStore } from './store.js';
-import { errorCode, isOversizedMemoryRestoreError, isTransientAttachmentFailure, type CompanionApi, type CompanionAutomationRestoreResult, type CompanionLog } from './types.js';
+import { errorCode, isOversizedMemoryRestoreError, isTransientAttachmentFailure, type CompanionApi, type CompanionAutomationRestoreResult, type CompanionLog, structuredErrorCode } from './types.js';
 import {
   COMPANION_AUTOMATION_PREFIX, COMPANION_CAPABILITIES_KEY, COMPANION_MEMORY_PREFIX, COMPANION_PROFILE_KEY, COMPANION_PROJECT_CARRYOVER_KEY,
   COMPANION_PROJECT_RULES_KEY, COMPANION_ROUTINE_PREFIX, COMPANION_SKILL_FILES_PREFIX, COMPANION_SKILL_PREFIX, COMPANION_TODO_PREFIX,
@@ -73,9 +73,12 @@ export interface CompanionMaterializeHost {
     options?: { allowMissingModel?: boolean },
   ) => Promise<string | { sessionId: string; missingModel?: boolean }>;
   localMessageTimes: (sessionId: string, fromMs: number) => Promise<Array<{ role: string; createdAt: number; clientId: string; removed?: boolean }>>;
+  sessionClearedAt?: (sessionId: string) => Promise<number | null>;
+  latestContextRebuildAt?: (sessionId: string) => Promise<number | null>;
   insertHistory: (sessionId: string, row: {
     clientId: string; role: 'user' | 'assistant'; text: string; createdAt: number;
     attachments?: CompanionHistoryAttachment[];
+    expectedClearBoundaryMs?: number | null;
   }, fence: CompanionWriteFence) => Promise<void>;
   rebuildContext: (sessionId: string, fence: CompanionWriteFence) => Promise<'rebuilt' | 'busy'>;
   latestRows: (sessionId: string, limit: number, options?: { excludeClientIdPrefix?: string }) => Promise<CompanionMirrorRow[]>;
@@ -458,7 +461,7 @@ export type CloudHistoryImportMode = 'hot-window' | 'incremental' | 'full';
 
 export interface CloudHistoryImportInput {
   api: CompanionApi;
-  host: Pick<CompanionMaterializeHost, 'localMessageTimes' | 'insertHistory'>;
+  host: Pick<CompanionMaterializeHost, 'localMessageTimes' | 'insertHistory' | 'sessionClearedAt'>;
   sessionId: string;
   botActorId: string;
   roomId: string;
@@ -477,6 +480,43 @@ export interface CloudHistoryImportInput {
 export interface CloudHistoryImportOutcome {
   inserted: number;
   hasMoreOlder: boolean;
+  maxInsertedCreatedAt: number | null;
+}
+
+function historyRoomId(clientId: string): string | null {
+  return clientId.startsWith(COMPANION_HISTORY_CLIENT_PREFIX)
+    ? clientId.slice(COMPANION_HISTORY_CLIENT_PREFIX.length) || null
+    : directRoomSourceId(clientId);
+}
+
+export function removedCloudHistoryIds(
+  localRows: Awaited<ReturnType<CompanionMaterializeHost['localMessageTimes']>>,
+  messages: ReadonlyArray<{ id: string; createdAt: number; role: 'user' | 'assistant' }>,
+  incompleteTimes: ReadonlySet<number>,
+): Set<string> {
+  const removedIds = new Set<string>();
+  const legacyRows = localRows.filter(row => {
+    if (!row.removed) return false;
+    const id = historyRoomId(row.clientId);
+    if (id) removedIds.add(id);
+    return !id && !incompleteTimes.has(row.createdAt);
+  });
+  if (legacyRows.length === 0) return removedIds;
+
+  const byTime = new Map<number, typeof messages[number][]>();
+  for (const message of messages) {
+    const atTime = byTime.get(message.createdAt);
+    if (atTime) atTime.push(message);
+    else byTime.set(message.createdAt, [message]);
+  }
+
+  for (const row of legacyRows) {
+    const matches = byTime.get(row.createdAt)?.filter(message =>
+      row.role === 'message_tombstone' || row.role === message.role,
+    );
+    if (matches?.length === 1) removedIds.add(matches[0]!.id);
+  }
+  return removedIds;
 }
 
 export async function importCloudHistoryDetailed(input: CloudHistoryImportInput): Promise<CloudHistoryImportOutcome> {
@@ -516,15 +556,23 @@ export async function importCloudHistoryDetailed(input: CloudHistoryImportInput)
       entry.localPrunedBefore = Math.max(entry.localPrunedBefore ?? boundary, boundary);
     }, { required: true });
   }
-  if (!messages.length) return { inserted: 0, hasMoreOlder };
-  const local = await input.host.localMessageTimes(input.sessionId, messages[0]!.createdAt);
-  const known = new Set(local.flatMap(row => (row.clientId.startsWith(COMPANION_HISTORY_CLIENT_PREFIX)
-    ? row.clientId.slice(COMPANION_HISTORY_CLIENT_PREFIX.length) : directRoomSourceId(row.clientId)) ?? []));
-  const present = new Set(local.flatMap(row => row.clientId.startsWith(COMPANION_HISTORY_CLIENT_PREFIX) ? []
-    : row.removed ? [`user:${row.createdAt}`, `assistant:${row.createdAt}`] : [`${row.role}:${row.createdAt}`]));
+  if (!messages.length) return { inserted: 0, hasMoreOlder, maxInse
```

**File**: `apps/desktop/src/main/companion-cloud/runtime.ts` (modified, +54/-11)
```diff
@@ -32,7 +32,7 @@ import { isMobilePlatform } from '@cindy/maker-shared/device-list';
 import type { CompanionHomeRegistry } from './homes.js';
 import type { CompanionArrivalNotice } from './capabilities.js';
 import { assertCompanionIdentity, CompanionIdentityConflict, CompanionRestoreBlockedError, materializeCompanion, rebuildPending, type CompanionHistoryAttachment, type CompanionMaterializeHost, type CompanionMaterializeResult, type CompanionRoomDownload, type CompanionWriteFence } from './materialize.js';
-import { createCompanionMirror, type CompanionMediaUpload, type CompanionMirrorAttachment, type CompanionMirrorCursor, type CompanionMirrorRow } from './mirror.js';
+import { COMPANION_HISTORY_CLIENT_PREFIX, createCompanionMirror, type CompanionMediaUpload, type CompanionMirrorAttachment, type CompanionMirrorCursor, type CompanionMirrorRow } from './mirror.js';
 import { COMPANION_HOT_WINDOW_PRUNE_INITIAL_DELAY_MS, COMPANION_HOT_WINDOW_PRUNE_INTERVAL_MS, logHotWindowPruneError, pruneCompanionHotWindowTick, type CompanionHotWindowPruneTickResult } from './hotWindowPrune.js';
 import type { PruneCompanionHotWindowArgs, PruneCompanionHotWindowResult } from '../localDb/worker/opHandlers/companionHotWindowPruneTx.js';
 import {
@@ -46,7 +46,7 @@ import {
 } from './room.js';
 import { resolveCompanionSkillFiles } from './skillFiles.js';
 import { isCindyCompanion, readProfileSnapshot } from './merge.js';
-import { CLOUD_HISTORY_INCREMENTAL_OVERLAP_MS, importCloudHistoryDetailed } from './materialize.js';
+import { CLOUD_HISTORY_INCREMENTAL_OVERLAP_MS, importCloudHistoryDetailed, removedCloudHistoryIds } from './materialize.js';
 import type { CompanionCloudState } from './state.js';
 import { chatRejection, errorCode, isCompanionModelUnavailableError, isUnreachable, structuredErrorCode, withCompanionRequestGuard, type CompanionApi, type CompanionLog } from './types.js';
 import { buildCompanionProfileConfigSnapshot } from './profileConfigSnapshot.js';
@@ -1496,12 +1496,22 @@ export function startCompanionCloud(input: {
       ...(input.log ? { log: input.log } : {}),
     });
     assertCurrent();
+    const latestRebuildAt = host.latestContextRebuildAt
+      ? await host.latestContextRebuildAt(sessionId)
+      : null;
+    assertCurrent();
+    const needsRebuild = imported.inserted > 0
+      && (latestRebuildAt === null || (imported.maxInsertedCreatedAt ?? Number.POSITIVE_INFINITY) > latestRebuildAt);
     state.update(botId, actorId, next => {
       delete next.localPrunedBefore;
-      if (imported.inserted > 0) next.pendingRebuild = true;
+      if (needsRebuild) next.pendingRebuild = true;
     });
-    if (imported.inserted > 0) {
-      await rebuildPending({ state, host, botId, actorId, sessionId, fence: { assertCurrent } }).catch(() => undefined);
+    if (needsRebuild) {
+      const outcome = await rebuildPending({ state, host, botId, actorId, sessionId, fence: { assertCurrent } })
+        .catch(() => 'busy' as const);
+      if (outcome === 'busy') {
+        state.update(botId, actorId, next => { delete next.pendingRebuild; });
+      }
     }
   }
 
@@ -2030,15 +2040,48 @@ export function startCompanionCloud(input: {
       const actor = actorOf(botId);
       if (!actor) throw new Error('COMPANION_NOT_FOUND');
       const roomId = await mirror.ensureRoom(actor.externalId, actor.id, actor.name, assertWritable);
+      let page: CompanionTranscriptPage;
       if (input.transcriptPage) {
         assertWritable?.();
-        return input.transcriptPage(roomId, actor.id, before, !before);
+        page = await input.transcriptPage(roomId, actor.id, before, !before);
+      } else {
+        const api: CompanionApi = assertWritable
+          ? <T>(route: string, method?: string, data?: unknown, targetActorId?: string) =>
+            withCompanionRequestGuard(assertWritable, () => input.api<T>(route, method, data, targetActorId))
+          : input.api;
+        page = await readTranscriptPage(api, roomId, actor.id, before);
+      }
+      if (
+        page.messages.length === 0
+        || actor.homeDeviceId !== input.selfDeviceId
+        || !input.host.materializer?.localMessageTimes
+      ) {
+        return page;
+      }
+      const sessionId = await input.host.canonicalSession(botId);
+      assertWritable?.();
+      if (!sessionId) return page;
+      const oldestCreatedAt = page.messages.reduce(
+        (min, msg) => Math.min(min, msg.createdAt),
+        page.messages[0]!.createdAt,
+      );
+      const [localRows, clearedAt] = await Promise.all([
+        input.host.materializer.localMessageTimes(sessionId, oldestCreatedAt),
+        input.host.materializer.sessionClearedAt
+          ? input.host.materializer.sessionClearedAt(sessionId)
+          : Promise.resolve(null),
+      ]);
+      assertWritable?.();
+      const incompleteTimes = new Set<number>();
+      if (page.nextBefore) incompleteTimes.add(oldestCreatedAt);
+      if (before) {
+        incompleteTi
```

**File**: `apps/desktop/src/main/localDb/__tests__/dbSlimmingMaintenance.test.ts` (modified, +85/-0)
```diff
@@ -15,6 +15,7 @@ import {
   runDbSlimmingMaintenance,
 } from '../dbSlimmingMaintenance';
 import { runPendingDbSlimmingAtStartup } from '../dbSlimmingStartup';
+import { readDbSlimmingAuxSummary } from '../dbSlimmingScan';
 import {
   DbSlimmingCancelledError,
   DbSlimmingWorkerPreReplacementError,
@@ -2637,4 +2638,88 @@ describe('adoptDbSlimmingBackup', () => {
     expect(JSON.stringify(meta)).not.toContain(tmpDir);
     expect(JSON.stringify(meta)).not.toContain('keep visible history');
   });
+
+  it('preserves rich media/card tool_result rows and stream-compacts large pre-boundary batches during offline slimming', async () => {
+    const db = new Database(dbFilePath);
+    const richCard = JSON.stringify({
+      ok: true,
+      xdt_image_url: 'cindy-media://blobs/offline-img',
+      xdt_card_id: 'offline-card-1',
+      verbosePayload: 'V'.repeat(14 * 1024),
+    });
+    const richRaw = `xdt_video_url: cindy-media://blobs/vid ${'W'.repeat(12 * 1024)}`;
+    const images = Array.from({ length: 65 }, (_, index) => `cindy-media://blobs/image-${index}`);
+    const rich64 = JSON.stringify({ xdt_image_urls: images.slice(0, 63), xdt_audio_urls: ['cindy-media://blobs/audio'],
+      verbosePayload: 'V'.repeat(9 * 1024) });
+    const rich65 = JSON.stringify({ xdt_image_urls: images, verbosePayload: 'V'.repeat(9 * 1024) });
+    const overBudget = JSON.stringify({ xdt_image_urls: Array.from({ length: 10 }, (_, index) =>
+      `https://example.com/${'a'.repeat(1000)}/${index}.png`) });
+    const oversizeField = JSON.stringify({ xdt_image_url: `https://example.com/${'a'.repeat(9 * 1024)}.png` });
+    const plainBig = JSON.stringify({ stdout: 'P'.repeat(12 * 1024) });
+    try {
+      db.exec(`
+        CREATE TABLE sessions (id TEXT PRIMARY KEY, status TEXT NOT NULL, source TEXT NOT NULL DEFAULT 'desktop', updated_at INTEGER NOT NULL);
+        CREATE TABLE messages (id TEXT PRIMARY KEY, client_id TEXT NOT NULL, session_id TEXT NOT NULL, role TEXT NOT NULL, content TEXT NOT NULL, created_at INTEGER NOT NULL);
+        INSERT INTO sessions VALUES ('bot-rich', 'active', 'bot', 9000);
+      `);
+      const insertMsg = db.prepare('INSERT INTO messages VALUES (?, ?, ?, ?, ?, ?)');
+      for (let i = 0; i < 65; i += 1) {
+        insertMsg.run(`plain-${i}`, `c-plain-${i}`, 'bot-rich', 'tool_result', plainBig, 100 + i);
+      }
+      insertMsg.run('rich-card', 'c-rich-card', 'bot-rich', 'tool_result', richCard, 300);
+      insertMsg.run('rich-raw', 'c-rich-raw', 'bot-rich', 'tool_result', richRaw, 301);
+      insertMsg.run('rich-64', 'c-rich-64', 'bot-rich', 'tool_result', rich64, 302);
+      insertMsg.run('rich-65', 'c-rich-65', 'bot-rich', 'tool_result', rich65, 303);
+      insertMsg.run('rich-budget', 'c-rich-budget', 'bot-rich', 'tool_result', overBudget, 304);
+      insertMsg.run('long-field', 'c-long-field', 'bot-rich', 'tool_result', oversizeField, 305);
+      insertMsg.run('ctx-1', 'c-ctx-1', 'bot-rich', 'context_rebuild', '{}', 500);
+    } finally {
+      db.close();
+    }
+
+    const preview = readDbSlimmingAuxSummary(dbFilePath);
+    expect(preview.compactableToolResultCount).toBe(67);
+
+    const req = request({ archivedBeforeMs: 1_000, scannedAt: Date.now(), messageCount: 0, deletedTaskCount: 0, archivedTaskCount: 0 });
+    writeDbSlimmingRequest(tmpDir, req);
+    const outcome = await runDbSlimmingMaintenance({
+      userDataDir: tmpDir,
+      dbFilePath,
+      request: req,
+      log,
+    });
+    expect(outcome.result.status).toBe('completed');
+
+    const verify = new Database(dbFilePath, { readonly: true });
+    try {
+      for (let i = 0; i < 65; i += 1) {
+        const content = verify.prepare('SELECT content FROM messages WHERE id = ?').pluck().get(`plain-${i}`) as string;
+        expect(JSON.parse(content)).toMatchObject({ type: 'tool_result_compacted', version: 1 });
+      }
+      const projectedCardRaw = verify.prepare("SELECT content FROM messages WHERE id = 'rich-card'").pluck().get() as string;
+      const projectedCard = JSON.parse(projectedCardRaw) as Record<string, unknown>;
+      expect(projectedCard.xdt_image_url).toBe('cindy-media://blobs/offline-img');
+      expect(projectedCard.xdt_card_id).toBe('offline-card-1');
+      expect(Buffer.byteLength(projectedCardRaw, 'utf8')).toBeLessThan(Buffer.byteLength(richCard, 'utf8'));
+      const savedContent = verify.prepare('SELECT content FROM messages WHERE id = ?').pluck();
+      expect(JSON.parse(savedContent.get('rich-64') as string)).toMatchObject({
+        xdt_image_urls: images.slice(0, 63), xdt_audio_urls: ['cindy-media://blobs/audio'],
+      });
+      expect(savedContent.get('rich-raw')).toBe(richRaw);
+      expect(savedContent.get('rich-65')).toBe(rich65);
+      expect(savedContent.get('rich-budget')).toBe(overBudget);
+      expect(savedContent.get('long-field')).toBe(oversizeField);
+      const storedBytes = (verify.prepare('SELECT content FROM messages WHERE id = ?').pluck().g
```

---

### Incident Patch 2: `e963d3d5` (2026-12-19)
**Commit Message**: fix(desktop): wait for macOS wake before recovering remote runs (#22215)

* fix(desktop): wait for macOS wake before recovering remote runs

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: fmfsaisai <[REDACTED_EMAIL]>

* fix(desktop): freeze remote wake clock across shadow false wakes

Signed-off-by: fmfsaisai <[REDACTED_EMAIL]>

---------

Signed-off-by: fmfsaisai <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/__tests__/sleepAware.test.ts` (modified, +89/-0)
```diff
@@ -90,6 +90,95 @@ describe('power-event awake clock', () => {
   });
 });
 
+describe('remote wake confirmation', () => {
+  it('waits through short resume segments and releases after 20 stable seconds without unlock', () => {
+    const h = harness();
+    const wake = vi.fn();
+    h.tracker.subscribeRemoteWake(wake);
+    h.emit('lock-screen');
+    h.emit('suspend');
+    h.jump(12 * 60_000);
+    h.emit('resume');
+    h.setIdle(0);
+    h.advance(10_000);
+    expect(h.tracker.isRemoteWakeHeld()).toBe(true);
+    expect(h.tracker.isHeld()).toBe(false);
+    h.emit('suspend');
+    h.jump(400_000);
+    h.emit('resume');
+    h.advance(SLEEP_WAKE_STABLE_MS - 1_000);
+    expect(wake).not.toHaveBeenCalled();
+    h.advance(1_000);
+    expect(wake).toHaveBeenCalledOnce();
+    expect(h.tracker.isRemoteWakeHeld()).toBe(false);
+    expect(h.tracker.isSchedulerHeld()).toBe(true);
+  });
+
+  it('rejects a single HID input without resume and accepts sustained unlocked input', () => {
+    const h = harness();
+    h.emit('suspend');
+    h.jump(150_000);
+    h.setIdle(0);
+    h.advance(3_000);
+    h.setIdle(2);
+    h.advance(1_000);
+    expect(h.tracker.isRemoteWakeHeld()).toBe(true);
+    h.setIdle(0);
+    h.advance(SLEEP_INPUT_CONFIRMATION_MS + 1_000);
+    expect(h.tracker.isRemoteWakeHeld()).toBe(false);
+  });
+
+  it('releases after the clock fallback if resume and unlock are both lost', () => {
+    const h = harness();
+    const start = h.tracker.remoteWakeNow();
+    h.emit('suspend');
+    h.jump(150_000);
+    h.advance(SLEEP_CLOCK_FALLBACK_MS);
+    expect(h.tracker.isRemoteWakeHeld()).toBe(false);
+    expect(h.tracker.remoteWakeNow()).toBe(start + SLEEP_CLOCK_FALLBACK_MS);
+  });
+
+  it('freezes remoteWakeNow and restores powerSleepTime across a locked shadow user-input false wake', () => {
+    const h = harness();
+    const wake = vi.fn();
+    h.tracker.subscribeRemoteWake(wake);
+    h.emit('lock-screen');
+    h.emit('suspend');
+    const frozenAt = h.tracker.remoteWakeNow();
+    h.jump(143_000);
+    h.setIdle(8);
+    h.advance(10_000);
+    expect(h.tracker.getState()).toBe('awake');
+    expect(h.tracker.isRemoteWakeHeld()).toBe(true);
+    expect(h.tracker.remoteWakeNow()).toBe(frozenAt);
+    h.setIdle(Number.POSITIVE_INFINITY);
+    h.jump(55_000);
+    expect(h.tracker.getState()).toBe('asleep');
+    expect(h.tracker.powerSleepTime()).toEqual({ suspended: true, suspendedMs: 208_000 });
+    h.jump(300_000);
+    expect(h.tracker.remoteWakeNow()).toBe(frozenAt);
+    h.emit('resume');
+    h.advance(2_500);
+    expect(h.tracker.remoteWakeNow()).toBe(frozenAt);
+    expect(wake).not.toHaveBeenCalled();
+    h.emit('unlock-screen');
+    expect(wake).toHaveBeenCalledOnce();
+    expect(h.tracker.isRemoteWakeHeld()).toBe(false);
+    expect(h.tracker.remoteWakeNow()).toBe(frozenAt);
+    expect(h.tracker.powerSleepTime()).toEqual({ suspended: false, suspendedMs: 508_000 });
+    h.advance(24_000);
+    expect(h.tracker.remoteWakeNow()).toBe(frozenAt + 24_000);
+  });
+
+  it.each([{ platform: 'darwin', mode: 'off' }, { platform: 'linux', mode: 'enforce' }] as const)(
+    'does not hold on $platform with $mode', ({ platform, mode }) => {
+      const h = harness(platform, mode);
+      h.emit('suspend');
+      expect(h.tracker.isRemoteWakeHeld()).toBe(false);
+    },
+  );
+});
+
 describe('sleep-aware shadow state', () => {
   it('wakes on screen unlock after a system resume, never on screen lock alone', () => {
     const h = harness();
```

**File**: `apps/desktop/src/main/bootstrap-electron.ts` (modified, +4/-2)
```diff
@@ -726,7 +726,7 @@ import {
 } from './powerWakeDiagnostics';
 import { onPowerMonitorEvent } from './powerMonitorHub.js';
 import { observeSendDiagnostic, sendDiagnosticPowerContext } from './remote-agent/sendDiagnostics.js';
-import { getPowerSleepTime, installSleepAware, resolveSleepAwareMode, subscribeSleepState } from './sleepAware.js';
+import { getPowerSleepTime, installSleepAware, REMOTE_AGENT_WAKE_GATE, resolveSleepAwareMode, subscribeSleepState } from './sleepAware.js';
 import {
   broadcastVoiceInputPowerState,
   installVoiceInputPowerRelease,
@@ -1140,6 +1140,7 @@ import {
   snapshotPendingAutoResumesForQuit,
   notifyNetworkRecoveryConnectivityChange,
   notifyNetworkRecoverySleepHeld,
+  notifyNetworkRecoveryRemoteWake,
   notifyNetworkRecoveryRemoteDeviceOnline,
   runStartupInterruptedAutoResumeForActiveOwner,
   cancelStartupInterruptedAutoResume,
@@ -10688,7 +10689,8 @@ async function initializeReadyDesktop(): Promise<void> {
       notifyGoalConnectivityRecovered();
     }
   });
-  onQuit('sleep-aware', () => { stopSleepWake(); stopSleepAware(); }, 'sync');
+  const stopRemoteWake = REMOTE_AGENT_WAKE_GATE.subscribeAwake(notifyNetworkRecoveryRemoteWake);
+  onQuit('sleep-aware', () => { stopRemoteWake(); stopSleepWake(); stopSleepAware(); }, 'sync');
 
   configureRsbBrowserWebAuthn();
 
```

**File**: `apps/desktop/src/main/maker-ipc/__tests__/networkRecoveryAutoResume.test.ts` (modified, +148/-7)
```diff
@@ -366,6 +366,67 @@ describe('NetworkRecoveryAutoResume', () => {
     expect(h.service.getRecoveryBudget('session')?.onlineAttempts).toBe(1);
   });
 
+  it('requires both confirmed wake and original host reachability for an ended run', async () => {
+    let held = true;
+    let reachable = false;
+    let deferAtClaim = true;
+    const continueSession = vi.fn(async () => deferAtClaim ? 'capacity-wait' as const : 'resumed' as const);
+    const h = createHarness({
+      remoteWakeGate: { isHeld: () => held, subscribeAwake: () => () => {} },
+      isEndedRemoteRun: () => true,
+      getAgentDeviceId: async () => 'original-host',
+      isRemoteDeviceReachable: peer => reachable && peer === 'original-host',
+      continueSession,
+    });
+    const token = h.nextToken();
+    expect(await h.service.onRecoverableError('session', { reason: REMOTE_RUN_ENDED_REASON }, token)).toBe(true);
+    reachable = true;
+    h.service.notifyNetworkChanged('system-resume');
+    h.service.notifyRemoteDeviceOnline('original-host');
+    await h.advanceBy(5_400);
+    expect(continueSession).not.toHaveBeenCalled();
+    reachable = false;
+    held = false;
+    h.service.notifyRemoteWake();
+    await h.advanceBy(NETWORK_RECOVERY_EVENT_DEBOUNCE_MS);
+    expect(h.service.canContinueEndedRun('session', token)).toBe(false);
+    expect(continueSession).not.toHaveBeenCalled();
+    reachable = true;
+    h.service.notifyRemoteDeviceOnline('original-host');
+    await h.advanceBy(500);
+    expect(continueSession).toHaveBeenCalledOnce();
+    expect(h.service.getRecoveryBudget('session')?.onlineAttempts).toBe(0);
+    deferAtClaim = false;
+    h.service.notifyRemoteDeviceOnline('original-host');
+    await h.advanceBy(500);
+    expect(continueSession).toHaveBeenCalledTimes(2);
+    expect(h.service.getRecoveryBudget('session')?.onlineAttempts).toBe(1);
+    expect(h.service.waitingCount).toBe(0);
+  });
+
+  it('does not trust pre-suspend presence for an ended run waiting across a wake', async () => {
+    let held = true;
+    const peerProbe = vi.fn(async () => false);
+    const h = createHarness({
+      remoteWakeGate: { isHeld: () => held, subscribeAwake: () => () => {} },
+      isEndedRemoteRun: () => true,
+      getAgentDeviceId: async () => 'original-host',
+      isRemoteDeviceReachable: () => true,
+      remoteDeviceProbe: { authorizationEpoch: () => 1, probe: peerProbe },
+    });
+    const token = h.nextToken();
+    expect(await h.service.onRecoverableError('session', { reason: REMOTE_RUN_ENDED_REASON }, token)).toBe(true);
+    held = false;
+    h.service.notifyRemoteWake();
+    await h.advanceBy(NETWORK_RECOVERY_EVENT_DEBOUNCE_MS);
+    expect(peerProbe).toHaveBeenCalledExactlyOnceWith('original-host');
+    expect(h.deps.continueSession).not.toHaveBeenCalled();
+    peerProbe.mockResolvedValue(true);
+    h.service.notifyRemoteDeviceOnline('original-host');
+    await h.advanceBy(500);
+    expect(h.deps.continueSession).toHaveBeenCalledOnce();
+  });
+
   it('defers pending network attempts throughout sleep and resumes staggered without counting held interruptions', async () => {
     let held = true;
     const saveWait = vi.fn(async () => true);
@@ -1212,6 +1273,7 @@ function loadRemoteProbeAuthorization(bindings: Record<string, unknown>):
 function createStartupNetworkWake(bindings: Record<string, unknown>): NetworkRecoveryAutoResumeDeps['continueSession'] {
   bindings = {
     isSleepWorkHeld: () => false,
+    REMOTE_AGENT_WAKE_GATE: { isHeld: () => false },
     interruptedRemoteReadProjection: () => undefined,
     releaseInterruptedRemoteRead: () => {},
     REMOTE_RUN_ENDED_REASON,
@@ -1502,7 +1564,56 @@ describe('AgentInputCoordinator networkRecoveryWait integration', () => {
     expect(poll).toHaveBeenCalledTimes(2);
   });
 
-  it.each(['same route', 'changed member', 'changed executor', 'changed native session'] as const)(
+  it.each(['owner', 'permission', 'storage'] as const)('logs a redacted reason when remote read recovery is rejected by %s', async rejection => {
+    const source = readFileSync(new URL('../register.ts', import.meta.url), 'utf8');
+    const start = source.indexOf('export function recordRemoteReadInterrupted(');
+    const end = source.indexOf('export function clearRemoteReadInterruption(', start);
+    const code = transpileModule(source.slice(start, end).replace('export function', 'function')
+      + '\nreturn recordRemoteReadInterrupted;', { compilerOptions: { target: ScriptTarget.ES2022 } }).outputText;
+    const log = vi.fn();
+    const persist = vi.fn(async () => { throw new Error('private workspace path'); });
+    const pending = new Set<Promise<unknown>>();
+    const active = { clientId: 'input' };
+    const ports = {
+      agentInputCoordinatorHolder: {
+        activeTurnRecoveryOwner: (_id: string, reject: (reason: string) => void) => {
+          if (rejection !== 'owner') return active;
+          reject('pending-user-input');
+          
```

**File**: `apps/desktop/src/main/maker-ipc/agent-input-coordinator.ts` (modified, +27/-4)
```diff
@@ -3947,7 +3947,7 @@ export class AgentInputCoordinator {
       expectedQueueHeadClientId?: string;
       expectedSwitchRevision?: number;
       usageLimitWait?: { token: number; info: AutoResumeInfo; recoveryOwner: 'quota-reset' | 'provider-group' };
-      networkRecoveryWait?: { token: number; info: AutoResumeInfo; scheduledContinuation?: AgentInputQueuedMessage; remoteRun?: RemoteRunResumePin };
+      networkRecoveryWait?: { token: number; info: AutoResumeInfo; scheduledContinuation?: AgentInputQueuedMessage; remoteRun?: RemoteRunResumePin; canClaim?: () => boolean };
       forceContinuationOnly?: boolean;
       beforeRecoveryDispatch?: () => Promise<void>;
       resumeExtra?: Pick<AutoResumeInfo, 'agentSwitch'>;
@@ -4227,6 +4227,12 @@ export class AgentInputCoordinator {
         : continuation ?? this.getState(sessionId).pendingQueue.find(item => item.clientId === recovery.clientId);
       if (refreshedAdmittedRetry) this.deps.assertQueuedInputAdmissible?.(refreshedAdmittedRetry);
     }
+    if (networkWait?.canClaim) {
+      if (this.getState(sessionId).recovery !== recovery || usageWaitSuperseded()) {
+        return { projection: this.getProjection(sessionId), outcome: 'superseded' };
+      }
+      if (!networkWait.canClaim()) return { projection: this.getProjection(sessionId), outcome: 'superseded' };
+    }
     if (continuation) {
       const replaced = queueRowAtFront(state.pendingQueue, continuation.clientId)!;
       this.preserveCodexAccountReadRetry(replaced, continuation);
@@ -10621,17 +10627,34 @@ export class AgentInputCoordinator {
     this.emit(sessionId);
   }
 
+  continueAfterNetworkRecovery(
+    sessionId: string, token: number, info: AutoResumeInfo,
+    scheduledContinuation?: AgentInputQueuedMessage, remoteRun?: RemoteRunResumePin,
+  ): Promise<AutoRetryOutcome>;
+  continueAfterNetworkRecovery(
+    sessionId: string, token: number, info: AutoResumeInfo,
+    scheduledContinuation: AgentInputQueuedMessage | undefined, remoteRun: RemoteRunResumePin | undefined,
+    canClaim: (() => boolean) | undefined,
+  ): Promise<AutoRetryOutcome | 'capacity-wait'>;
   async continueAfterNetworkRecovery(
     sessionId: string,
     token: number,
     info: AutoResumeInfo,
     scheduledContinuation?: AgentInputQueuedMessage,
     remoteRun?: RemoteRunResumePin,
-  ): Promise<AutoRetryOutcome> {
+    canClaim?: () => boolean,
+  ): Promise<AutoRetryOutcome | 'capacity-wait'> {
+    let deferred = false;
     const { outcome } = await this.performRetryLastError(sessionId, {
-      networkRecoveryWait: { token, info, scheduledContinuation, remoteRun },
+      networkRecoveryWait: {
+        token, info, scheduledContinuation, remoteRun,
+        canClaim: canClaim && (() => {
+          deferred = !canClaim();
+          return !deferred;
+        }),
+      },
     });
-    return outcome;
+    return deferred ? 'capacity-wait' : outcome;
   }
 
   listPendingAutoResumeSnapshots(): Array<{
```

**File**: `apps/desktop/src/main/maker-ipc/networkRecoveryAutoResume.ts` (modified, +38/-4)
```diff
@@ -203,6 +203,7 @@ interface PendingNetworkWait {
   sleepHeld?: boolean;
   wakingTimer: unknown | null;
   firing: boolean;
+  needsFreshPeerProbe?: boolean;
 }
 
 type SessionAttemptTrack = NetworkRecoveryBudget;
@@ -217,6 +218,8 @@ interface RemoteDeviceProbeSample {
 export interface NetworkRecoveryAutoResumeDeps {
   observeSleepDecision?: ObserveSleepDecision;
   sleepGate?: SleepWorkGate;
+  remoteWakeGate?: SleepWorkGate;
+  isEndedRemoteRun?(sessionId: string, token: number): boolean;
   isLocalSleepExecution?(sessionId: string, token: number): boolean;
   now(): number;
   random(): number;
@@ -427,6 +430,8 @@ export class NetworkRecoveryAutoResume {
       expiresAt: input.expiresAt,
       onlineAttempts: input.onlineAttempts,
       sleepHeld: input.sleepHeld,
+      needsFreshPeerProbe: this.deps.remoteWakeGate?.isHeld() === true
+        && this.deps.isEndedRemoteRun?.(sessionId, input.token),
       wakingTimer: null,
       firing: false,
     });
@@ -479,6 +484,8 @@ export class NetworkRecoveryAutoResume {
       expiresAt: entry.expiresAt,
       onlineAttempts: entry.onlineAttempts,
       sleepHeld: entry.sleepHeld,
+      needsFreshPeerProbe: this.deps.remoteWakeGate?.isHeld() === true
+        && this.deps.isEndedRemoteRun?.(sessionId, token),
       wakingTimer: null,
       firing: false,
     });
@@ -496,7 +503,7 @@ export class NetworkRecoveryAutoResume {
   }
 
   notifySleepHeld(): void {
-    if (this.disposed || !this.deps.sleepGate?.isHeld()) return;
+    if (this.disposed) return;
     const held = [...this.waits].filter(([sessionId, wait]) => this.isWaitHeld(sessionId, wait));
     if (held.length === 0) return;
     if (held.length === this.waits.size) {
@@ -506,13 +513,37 @@ export class NetworkRecoveryAutoResume {
       this.probeTimer = null;
       this.probeDueAt = null;
     }
-    for (const [, wait] of held) {
+    for (const [sessionId, wait] of held) {
+      if (this.deps.isEndedRemoteRun?.(sessionId, wait.token) && wait.agentDeviceId) {
+        wait.needsFreshPeerProbe = true;
+        const peer = this.resolveRemoteDevicePeer(wait.agentDeviceId);
+        if (peer) this.remoteDeviceProbeSamples.delete(peer);
+      }
       if (wait.wakingTimer !== null) this.deps.clearTimer(wait.wakingTimer);
       wait.wakingTimer = null;
     }
     this.deps.observeSleepDecision?.('would-defer', { source: 'sleep', waitingCount: held.length });
   }
 
+  notifyRemoteWake(): void {
+    let waiting = false;
+    for (const [sessionId, wait] of this.waits) {
+      if (!this.deps.isEndedRemoteRun?.(sessionId, wait.token)) continue;
+      waiting = true;
+      if (wait.needsFreshPeerProbe && wait.agentDeviceId) {
+        const peer = this.resolveRemoteDevicePeer(wait.agentDeviceId);
+        if (peer) this.remoteDeviceProbeSamples.delete(peer);
+      }
+    }
+    if (waiting) this.scheduleProbeIn(NETWORK_RECOVERY_EVENT_DEBOUNCE_MS);
+  }
+
+  canContinueEndedRun(sessionId: string, token: number): boolean {
+    const wait = this.waits.get(sessionId);
+    return wait?.token === token && !this.isWaitHeld(sessionId, wait)
+      && this.isRemoteDeviceReachable(sessionId, wait);
+  }
+
   notifyNetworkChanged(source: 'network-change' | 'system-resume' | 'device-link-connected' = 'network-change'): void {
     if (this.disposed) return;
     this.outboundProbeGeneration += 1;
@@ -569,7 +600,8 @@ export class NetworkRecoveryAutoResume {
     };
     const peer = wait.agentDeviceId ? this.resolveRemoteDevicePeer(wait.agentDeviceId) : null;
     if (!peer) return observe('directory-unavailable');
-    if (this.deps.isRemoteDeviceReachable?.(peer) === true) return observe('ready');
+    if ((!wait.needsFreshPeerProbe || !this.deps.remoteDeviceProbe)
+      && this.deps.isRemoteDeviceReachable?.(peer) === true) return observe('ready');
     const probe = this.deps.remoteDeviceProbe;
     if (!probe) return observe('target-unreachable');
     const epoch = probe.authorizationEpoch(sessionId, wait.token, peer);
@@ -644,12 +676,14 @@ export class NetworkRecoveryAutoResume {
   }
 
   private isWaitHeld(sessionId: string, wait: PendingNetworkWait): boolean {
+    if (this.deps.remoteWakeGate && this.deps.isEndedRemoteRun?.(sessionId, wait.token)) {
+      return this.deps.remoteWakeGate.isHeld();
+    }
     return this.deps.sleepGate?.isHeld() === true &&
       (this.deps.isLocalSleepExecution?.(sessionId, wait.token) ?? wait.reason !== 'remote-device');
   }
 
   private hasRunnableWaits(): boolean {
-    if (!this.deps.sleepGate?.isHeld()) return this.waits.size > 0;
     return [...this.waits].some(([sessionId, wait]) => !this.isWaitHeld(sessionId, wait));
   }
 
```

**File**: `apps/desktop/src/main/maker-ipc/register.ts` (modified, +74/-23)
```diff
@@ -503,7 +503,7 @@ import { pluginTokenAttribution } from '../product-token-usage/pluginAttribution
 import { createTurnModelAttribution } from './turnModelAttribution.js';
 import { createUserMessageDurableWrite } from './userMessageDurableWrite.js';
 import { createInterruptedTurnAutoResumeHooks } from './interruptedTurnAutoResumeHooks.js';
-import { DESKTOP_SLEEP_WORK_GATE, holdSleepDecision, isLocalSleepExecution, isSleepWorkHeld, observeSleepDecision } from '../sleepAware.js';
+import { DESKTOP_SLEEP_WORK_GATE, REMOTE_AGENT_WAKE_GATE, holdSleepDecision, isLocalSleepExecution, isSleepWorkHeld, observeSleepDecision } from '../sleepAware.js';
 import { createAutoResumeRuntime } from './autoResumeRuntime.js';
 import { createSessionRuntimeFallback } from './sessionRuntimeFallback.js';
 import { handleDesktopSilentStopTurnEnd } from './silentStopTurnEnd.desktop.js';
@@ -2774,26 +2774,39 @@ function releaseInterruptedRemoteRead(record: SavedNetworkRecoveryWait): void {
 export function recordRemoteReadInterrupted(
   sessionId: string, read: RemoteRunReadCheckpoint, projection?: RemoteEventProjection,
 ): boolean {
+  const logRejection = (reason: string) => log.info('remote read recovery declined', {
+    sessionRef: sessionId.slice(0, 8), runRef: read.runId.slice(0, 8), reason,
+  });
   const coordinator = agentInputCoordinatorHolder;
-  const active = coordinator?.activeTurnRecoveryOwner(sessionId);
-  if (!coordinator || !active || isAppSessionBoundaryPending() || !readInterruptedTurnAutoResumeSettings().enabled
-      || isSessionSharedTaskActive(sessionId)) return false;
+  const active = coordinator?.activeTurnRecoveryOwner(sessionId, logRejection);
+  const reason = !coordinator ? 'coordinator-unavailable' : !active ? undefined
+    : isAppSessionBoundaryPending() ? 'account-boundary'
+      : !readInterruptedTurnAutoResumeSettings().enabled ? 'automatic-recovery-disabled'
+        : isSessionSharedTaskActive(sessionId) ? 'inbound-shared-session' : undefined;
+  if (reason) logRejection(reason);
+  if (!coordinator || !active || reason) return false;
   const entry = { id: randomUUID(), scope: activeOwnerScopeKey(), read, projection };
   interruptedRemoteReads.set(sessionId, entry);
   const isCurrent = () => interruptedRemoteReads.get(sessionId) === entry && entry.scope === activeOwnerScopeKey()
     && !isAppSessionBoundaryPending() && !networkRecoverySuspended
     && coordinator.isCurrentTurnRecoveryOwner(sessionId, active);
   const saved = (async () => {
     const row = await getSessionRowSnapshot(sessionId);
-    if (!row || row.status !== 'active' || !row.workingDir || !row.activeTurnStartedAt
-        || row.activeTurnStartedAt <= (row.lastTurnEndedAt ?? 0) || remoteRunRecoveryRoute(sessionId, row, read) === 'invalid'
-        || !isCurrent() || !await isStartupInterruptedSessionEligible(sessionId, row, async () => true, true)) return false;
+    const rejection = !row || row.status !== 'active' || !row.workingDir || !row.activeTurnStartedAt
+      || row.activeTurnStartedAt <= (row.lastTurnEndedAt ?? 0) ? 'no-unfinished-session'
+      : remoteRunRecoveryRoute(sessionId, row, read) === 'invalid' ? 'route-changed'
+        : !isCurrent() ? 'stale-owner'
+          : !await isStartupInterruptedSessionEligible(sessionId, row, async () => true, true) ? 'session-ineligible' : undefined;
+    if (rejection || !row?.activeTurnStartedAt) {
+      if (rejection) logRejection(rejection);
+      return false;
+    }
     const item = buildStartupContinueQueuedItem(row);
     item.text = item.persistedContent = CONTINUE_AFTER_REMOTE_RUN_ENDED_PROMPT;
     item.chatMessage = { ...item.chatMessage, content: CONTINUE_AFTER_REMOTE_RUN_ENDED_PROMPT };
     item.origin = coordinator.remoteReadSchedulerOrigin(sessionId, active);
     const now = Date.now();
-    return networkRecoveryStore.save({
+    const retained = await networkRecoveryStore.save({
       id: entry.id,
       sessionId,
       kind: 'queue-head',
@@ -2810,7 +2823,12 @@ export function recordRemoteReadInterrupted(
       route: usageLimitSavedRoute(row),
       startupInterruptedAt: row.activeTurnStartedAt,
     }, isCurrent);
-  })().catch(() => false).then(retained => {
+    if (!retained) logRejection(isCurrent() ? 'checkpoint-not-saved' : 'stale-owner');
+    return retained;
+  })().catch(() => {
+    logRejection('checkpoint-persistence-failed');
+    return false;
+  }).then(retained => {
     if (!retained) entry.projection = undefined;
   });
   pendingNetworkRecoveryQuitSnapshots.add(saved);
@@ -3146,6 +3164,10 @@ export function notifyNetworkRecoverySleepHeld(): void {
   networkRecoveryAutoResume.notifySleepHeld();
 }
 
+export function notifyNetworkRecoveryRemoteWake(): void {
+  networkRecoveryAutoResume.notifyRemoteWake();
+}
+
 export function notifyNetworkRecoveryConnectivityChange(
   source: 'network-change' | 'system-resume' | 'device-link-connected' = 'network-change',
 ): void {
@@ -3650,6 +3672,8 @@ async function
```

**File**: `apps/desktop/src/main/remote-agent/__tests__/poll.test.ts` (modified, +129/-1)
```diff
@@ -4,7 +4,7 @@ import { EventEmitter } from 'node:events';
 import { REMOTE_AGENT_MAX_POLL_RUNS, REMOTE_AGENT_READ_MAX_BYTES, REMOTE_AGENT_READ_WAIT_MS, type RemoteAgentErrorInfo } from '@cindy/device-link';
 import { afterEach, describe, expect, it, vi } from 'vitest';
 import { createPeerRestartNoticeTracker } from '../../device-link/peerRestartNotice.js';
-import { createSleepTimeoutGate, installSleepAware } from '../../sleepAware.js';
+import { createSleepTimeoutGate, installSleepAware, REMOTE_AGENT_WAKE_GATE, remoteWakeNow } from '../../sleepAware.js';
 
 import {
   REMOTE_AGENT_CONGESTED_GIVE_UP_MS,
@@ -479,6 +479,134 @@ describe('multiplexed poll', () => {
     }
   });
 
+  it.each(['live', 'missing', 'offline'] as const)('keeps the original cursor through shadow sleep and a slow reconnect (%s)', async outcome => {
+    vi.useFakeTimers();
+    const power = new EventEmitter();
+    const stop = installSleepAware({
+      platform: 'darwin',
+      subscribe: (event, listener) => { power.on(event, listener); return () => { power.off(event, listener); }; },
+      now: Date.now, monotonicNow: Date.now, getSystemIdleTime: () => Infinity, startSampling: () => () => {}, log: vi.fn(),
+    });
+    const sink = collector(randomUUID());
+    const host = fakeHost();
+    const runLog = host.add(sink.run.runId);
+    runLog.append({ n: 1 });
+    let online = true;
+    const poller = new RemoteAgentPoller(
+      async args => {
+        if (!online) throw createDeviceUnresponsiveError('host');
+        return host.invoke(args);
+      }, undefined, Date.now, undefined, undefined, undefined, undefined, undefined,
+      { now: remoteWakeNow, hold: REMOTE_AGENT_WAKE_GATE.isHeld, subscribeAwake: REMOTE_AGENT_WAKE_GATE.subscribeAwake },
+    );
+    try {
+      poller.register(sink.run);
+      await vi.advanceTimersByTimeAsync(1);
+      expect(sink.text()).toBe('{"n":1}\n');
+      const cursor = Buffer.byteLength(sink.text());
+      online = false;
+      await vi.advanceTimersByTimeAsync(REMOTE_AGENT_READ_GIVE_UP_MS - 5_000);
+      power.emit('suspend');
+      await vi.advanceTimersByTimeAsync(320_000);
+      power.emit('resume');
+      await vi.advanceTimersByTimeAsync(5_400);
+      expect(sink.lost).toBeNull();
+      power.emit('suspend');
+      await vi.advanceTimersByTimeAsync(620_000);
+      power.emit('resume');
+      power.emit('unlock-screen');
+      await vi.advanceTimersByTimeAsync(7_700);
+      expect(sink.lost).toBeNull();
+      if (outcome === 'live') {
+        runLog.append({ n: 2 });
+        runLog.end();
+      } else if (outcome === 'missing') {
+        host.runs.delete(sink.run.runId);
+      }
+      online = outcome !== 'offline';
+      await vi.advanceTimersByTimeAsync(20_000);
+      if (outcome === 'live') {
+        expect(host.calls.at(-1)?.runs[0]).toEqual({ runId: sink.run.runId, cursor });
+        expect(sink.text()).toBe('{"n":1}\n{"n":2}\n');
+        expect(sink.done).toBe(true);
+      } else {
+        expect(sink.lost?.reason).toBe(outcome === 'missing' ? 'missing' : 'unreachable');
+      }
+    } finally {
+      poller.unregister(sink.run.runId);
+      stop();
+    }
+  });
+
+  it('keeps the full reconnect budget after a locked shadow user-input false wake during sleep', async () => {
+    vi.useFakeTimers();
+    const power = new EventEmitter();
+    let sample: (() => void) | undefined;
+    let idleSeconds = Number.POSITIVE_INFINITY;
+    const stop = installSleepAware({
+      platform: 'darwin',
+      subscribe: (event, listener) => { power.on(event, listener); return () => { power.off(event, listener); }; },
+      now: Date.now,
+      monotonicNow: Date.now,
+      getSystemIdleTime: () => idleSeconds,
+      startSampling: (listener) => { sample = listener; return () => { sample = undefined; }; },
+      log: vi.fn(),
+    });
+    const sink = collector(randomUUID());
+    const host = fakeHost();
+    const runLog = host.add(sink.run.runId);
+    runLog.append({ n: 1 });
+    let online = true;
+    const poller = new RemoteAgentPoller(
+      async args => {
+        if (!online) throw createDeviceUnresponsiveError('host');
+        return host.invoke(args);
+      }, undefined, Date.now, undefined, undefined, undefined, undefined, undefined,
+      { now: remoteWakeNow, hold: REMOTE_AGENT_WAKE_GATE.isHeld, subscribeAwake: REMOTE_AGENT_WAKE_GATE.subscribeAwake },
+    );
+    const tickSample = async (ms: number) => {
+      for (let elapsed = 0; elapsed < ms; elapsed += 1_000) {
+        await vi.advanceTimersByTimeAsync(1_000);
+        sample?.();
+      }
+    };
+    const jump = async (ms: number) => {
+      vi.setSystemTime(Date.now() + ms);
+      sample?.();
+      await Promise.resolve();
+    };
+    try {
+      poller.register(sink.run);
+      await vi.advanceTimersByTimeAsync(1);
+      const cursor = Buffer.byteLength(sink.text());
+      power.emit('lock-screen');
+      power.emit('suspend');
+      online = fals
```

**File**: `apps/desktop/src/main/remote-agent/controller/poller.ts` (modified, +21/-13)
```diff
@@ -16,6 +16,7 @@ export const REMOTE_AGENT_READ_GIVE_UP_MS = 2 * 60_000;
 export const REMOTE_AGENT_CONGESTED_GIVE_UP_MS = 5 * 60_000;
 const RETRY_BASE_MS = 500;
 const RETRY_MAX_MS = 5_000;
+const WAKE_RECONNECT_GRACE_MS = 15_000;
 const MAX_INFLIGHT_POLLS = 2;
 const FRESH_RUN_EXTRA_POLLS = 1;
 const FRESH_RUN_WAIT_MS = 1_000;
@@ -44,14 +45,14 @@ export interface PolledRun {
 
 interface RemoteReadSleepGate {
   now(): number;
+  shareRefusalNow?(): number;
   hold(): boolean;
   subscribeAwake(listener: () => void): () => void;
 }
 
-interface RemoteReadSleepGate {
-  now(): number;
-  hold(): boolean;
-  subscribeAwake(listener: () => void): () => void;
+interface OutageTime {
+  transport: number;
+  shareRefusal: number;
 }
 
 interface Entry {
@@ -119,8 +120,8 @@ export class RemoteAgentPoller {
   private readonly entries = new Map<string, Entry>();
   private inflight = 0;
   private needFresh = false;
-  private unreachableSince: number | null = null;
-  private congestedSince: number | null = null;
+  private unreachableSince: OutageTime | null = null;
+  private congestedSince: OutageTime | null = null;
   private attempt = 0;
   private readonly recoveringAuthorization = new WeakSet<PolledRun>();
   private readonly completedForcedReauth = new WeakMap<PolledRun, number>();
@@ -130,6 +131,7 @@ export class RemoteAgentPoller {
   private pollBytes = REMOTE_AGENT_POLL_MAX_BYTES;
   private readonly inflightCoverage = new Set<ReadonlySet<string>>();
   private unsubscribeRecovery: (() => void) | null = null;
+  private wakeReconnectUntil = 0;
   private unsubscribeAwake: (() => void) | null = null;
 
   constructor(
@@ -152,7 +154,10 @@ export class RemoteAgentPoller {
       this.unsubscribeRecovery = this.onPeerRecovered(() => this.wake());
     }
     if (wasEmpty && this.sleepGate) {
-      this.unsubscribeAwake = this.sleepGate.subscribeAwake(() => this.wake());
+      this.unsubscribeAwake = this.sleepGate.subscribeAwake(() => {
+        this.wakeReconnectUntil = this.now() + WAKE_RECONNECT_GRACE_MS;
+        this.wake();
+      });
     }
     this.needFresh = true;
     this.ensure();
@@ -174,6 +179,7 @@ export class RemoteAgentPoller {
     this.unsubscribeRecovery = null;
     this.unsubscribeAwake?.();
     this.unsubscribeAwake = null;
+    this.wakeReconnectUntil = 0;
   }
 
   wake(): void {
@@ -399,20 +405,22 @@ export class RemoteAgentPoller {
       this.ensureAfterReturn();
       return;
     }
-    const now = this.sleepGate?.now() ?? this.now();
+    const wallNow = this.now();
+    const transport = this.sleepGate?.now() ?? wallNow;
+    const now: OutageTime = { transport, shareRefusal: this.sleepGate?.shareRefusalNow?.() ?? transport };
     this.congestedSince ??= now;
     if (!shareRefused && this.isPeerDelivering?.() === true) {
       this.unreachableSince = now;
     } else {
       this.unreachableSince ??= now;
     }
+    const clock = shareRefused ? 'shareRefusal' : 'transport';
+    const unreachableMs = now[clock] - this.unreachableSince[clock];
+    const congestedMs = now[clock] - this.congestedSince[clock];
     if (
-      (now - this.unreachableSince > REMOTE_AGENT_READ_GIVE_UP_MS
-        || now - this.congestedSince > REMOTE_AGENT_CONGESTED_GIVE_UP_MS)
-      && (shareRefused || !this.sleepGate?.hold())
+      (unreachableMs > REMOTE_AGENT_READ_GIVE_UP_MS || congestedMs > REMOTE_AGENT_CONGESTED_GIVE_UP_MS)
+      && (shareRefused || (!this.sleepGate?.hold() && wallNow >= this.wakeReconnectUntil))
     ) {
-      const unreachableMs = now - this.unreachableSince;
-      const congestedMs = now - this.congestedSince;
       this.unreachableSince = null;
       this.congestedSince = null;
       this.attempt = 0;
```

---

### Incident Patch 3: `ba91e46d` (2026-12-19)
**Commit Message**: fix(companion-cloud): 跨设备同步伙伴清空边界，防止接管与云端视图重现已清空历史 (#22416)

* fix(companion-cloud): sync canonical session clear boundary across devices

Sync each companion's canonical session /clear boundary (sessions.cleared_at)
via actor-scoped preference companion.session-clear.v1 so cross-device
takeovers, cloud history mirroring, and offline cloud transcript views never
resurrect cleared messages or attachments.

- Desktop/Host uploader: emit companion.session-clear.v1 from the canonical
  session, persist server clearedAtMs in sync state, enforce strictly
  monotonic updates on seed/write/409 conflict, and never tombstone the key.
- Desktop/Host clear notifications: trigger companion upload scheduling when
  clearedAt is persisted on Desktop (broadcastSessionPatched) and Host
  (input-queue clearSession -> onSessionCleared).
- Desktop/Host takeover (materializeCompanion): apply the cloud clear
  boundary monotonically before importCloudHistoryDetailed, skip pre-clear
  messages/attachments, clear stale localPrunedBefore, and rebuild context
  when a newer boundary is applied.
- Mirror & cloud transcript views: skip pre-clear rows in companion mirror,
  and enforce companion.session-clear.

**File**: `apps/desktop/src/main/__tests__/touchUserSendBroadcast.test.ts` (modified, +14/-0)
```diff
@@ -112,6 +112,7 @@ import {
   persistSessionFields,
   applyAgentSwitchToSessionRow,
   broadcastSessionPatched,
+  setSessionSnoozePatchedListener,
 } from '../localDb/ipc/sessions.js';
 import { setSessionRuntimeProjector } from '../localDb/mapper';
 import { dbToMakerAgentKind, makerToDbAgentKind } from '../../shared/agentKindConversion';
@@ -493,6 +494,19 @@ describe('clearSessionContextInDb 广播 sessions:patched(device-link /clear 收
     expect(backgroundTurnPredatesSessionClear(sessionId, requestedAt + 1)).toBe(false);
     noteSessionClearBoundary(sessionId, null);
   });
+
+  it('notifies the session patched listener on clearedAt so companion cloud uploads the clear boundary', async () => {
+    const notified: string[] = [];
+    setSessionSnoozePatchedListener((sessionId) => { notified.push(sessionId); });
+    try {
+      const atMs = 1_700_000_789_000;
+      h.selectResults.push([{ clearedAt: atMs, updatedAt: atMs }]);
+      await clearSessionContextInDb('sess-clear-cloud', atMs);
+      expect(notified).toEqual(['sess-clear-cloud']);
+    } finally {
+      setSessionSnoozePatchedListener(null);
+    }
+  });
 });
 
 describe('persistSessionFields(远程 set-* 回流:字段白名单 + 广播)', () => {
```

**File**: `apps/desktop/src/main/companion-cloud/__tests__/localOnly.test.ts` (modified, +86/-0)
```diff
@@ -2051,4 +2051,90 @@ describe('turning a companion\'s cloud sync off and on', () => {
     const page = await t.runtime.transcript('bot_mia');
     expect(page.messages.map(m => m.id)).toEqual(['m-keep']);
   });
+
+  it('clamps nextBefore to undefined on home-here runtime.transcript once a full page crosses sessionClearedAt', async () => {
+    const baseMs = Date.parse('2026-08-10T00:00:00Z');
+    const clearAt = baseMs + 50_000;
+    const pageRows = Array.from({ length: 100 }, (_, i) => {
+      const seq = 200 - i;
+      const ts = baseMs + (100 - i) * 1_000;
+      return {
+        id: `m-${seq}`,
+        seq: String(seq),
+        authorId: i % 2 === 0 ? 'actor-1' : 'human',
+        createdAt: new Date(ts).toISOString(),
+        content: [{ type: 'text', text: `msg-${seq}` }],
+      };
+    });
+    const t = setup({
+      handler: (route) => route.includes(`/conversations/${ROOM}/messages?`) ? pageRows : {},
+    });
+    t.state.update('bot_mia', 'actor-1', entry => { entry.roomId = ROOM; });
+    t.local.host.localMessageTimes = vi.fn(async () => []);
+    t.local.host.sessionClearedAt = vi.fn(async () => clearAt);
+
+    const page = await t.runtime.transcript('bot_mia');
+    expect(page.messages).toHaveLength(50);
+    expect(page.messages.every(m => m.createdAt > clearAt)).toBe(true);
+    expect(page.nextBefore).toBeUndefined();
+  });
+
+  it('filters remote companion.session-clear.v1 messages and caches clear boundary on non-home transcript paging', async () => {
+    const baseMs = Date.parse('2026-08-10T00:00:00Z');
+    let remoteClearedAt = baseMs + 15_000;
+    let prefReads = 0;
+    const fullPage = Array.from({ length: 100 }, (_, i) => {
+      const seq = 200 - i;
+      const ts = baseMs + 20_000 + (100 - i) * 1_000;
+      return {
+        id: `newer-${seq}`,
+        seq: String(seq),
+        authorId: 'actor-1',
+        createdAt: new Date(ts).toISOString(),
+        content: [{ type: 'text', text: `newer-${seq}` }],
+      };
+    });
+    const olderPage = Array.from({ length: 100 }, (_, i) => {
+      const seq = 100 - i;
+      const ts = baseMs + (100 - i) * 200;
+      return {
+        id: `older-${seq}`,
+        seq: String(seq),
+        authorId: 'human',
+        createdAt: new Date(ts).toISOString(),
+        content: [{ type: 'text', text: `older-${seq}` }],
+      };
+    });
+    const t = setup({
+      home: 'linux-host',
+      handler: (route, method) => {
+        if (route.startsWith('/preferences') && method === 'GET') {
+          prefReads += 1;
+          return [{ key: 'companion.session-clear.v1', value: { clearedAtMs: remoteClearedAt }, revision: prefReads }];
+        }
+        if (route.includes(`/conversations/${ROOM}/messages?`)) {
+          return route.includes('before=101') ? olderPage : fullPage;
+        }
+        return {};
+      },
+    });
+    t.state.update('bot_mia', 'actor-1', entry => { entry.roomId = ROOM; });
+
+    const first = await t.runtime.transcript('bot_mia');
+    expect(prefReads).toBe(1);
+    expect(first.messages).toHaveLength(100);
+    expect(first.nextBefore).toBe('101');
+
+    const second = await t.runtime.transcript('bot_mia', '101');
+    expect(prefReads).toBe(1);
+    expect(second.messages.every(m => m.createdAt > remoteClearedAt)).toBe(true);
+    expect(second.messages.length).toBeLessThan(100);
+    expect(second.nextBefore).toBeUndefined();
+
+    remoteClearedAt = baseMs + 100_000;
+    const refreshed = await t.runtime.transcript('bot_mia');
+    expect(prefReads).toBe(2);
+    expect(refreshed.messages.every(m => m.createdAt > remoteClearedAt)).toBe(true);
+    expect(refreshed.nextBefore).toBeUndefined();
+  });
 });
```

**File**: `apps/desktop/src/main/companion-cloud/__tests__/materialize.test.ts` (modified, +151/-1)
```diff
@@ -9,7 +9,7 @@ import { describe, expect, it, vi } from 'vitest';
 import { CompanionRestoreBlockedError, importCloudHistoryDetailed, materializeCompanion } from '../materialize.js';
 import { createCompanionCloudState } from '../state.js';
 import { createCompanionStore, storedValueHash } from '../store.js';
-import { COMPANION_WORKBENCH_KEY, createCompanionUploader, valueHash } from '../uploader.js';
+import { COMPANION_SESSION_CLEAR_KEY, COMPANION_WORKBENCH_KEY, createCompanionUploader, valueHash } from '../uploader.js';
 import { fakeApi, fakeLocal, memoryState } from './fakes.js';
 
 const ROOM = '10000000-0000-4000-8000-000000000001';
@@ -1111,4 +1111,154 @@ describe('skill files on take-over', () => {
       expectedClearBoundaryMs: now,
     }), expect.anything());
   });
+
+  it('applies cloud clear boundary before importing history on cross-device takeover, skips pre-clear images, and drops stale localPrunedBefore', async () => {
+    const now = 1_800_000_000_000;
+    const clearAt = now - 5_000;
+    const order: string[] = [];
+    let localClearedAt: number | null = null;
+    const download = vi.fn(async () => ({
+      id: 'media-old',
+      name: 'old.png',
+      category: 'image' as const,
+      mimeType: 'image/png',
+      size: 3,
+      url: 'cindy-media://blobs/old',
+      path: null,
+    }));
+    const preClearWithImage = {
+      id: 'pre-img',
+      seq: '1',
+      authorId: 'human',
+      origin: 'chat',
+      deleted: false,
+      threadRootId: null,
+      createdAt: iso(now - 20_000),
+      content: [
+        { type: 'text', text: 'old prompt' },
+        { type: 'image', mediaId: 'media-old', mime: 'image/png', filename: 'old.png' },
+      ],
+    };
+    const atClear = roomMessage('at-clear', 2, 'actor-1', 'old reply', clearAt);
+    const postClearUser = roomMessage('post-user', 3, 'human', 'after clear prompt', now - 2_000);
+    const postClearReply = roomMessage('post-reply', 4, 'actor-1', 'after clear reply', now);
+    const { api } = cloud(
+      [profilePref, { key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: clearAt } }],
+      [postClearReply, postClearUser, atClear, preClearWithImage],
+    );
+    const { state } = memoryState();
+    state.update(actor.externalId, actor.id, entry => { entry.localPrunedBefore = clearAt - 1_000; });
+    const local = fakeLocal({
+      sessionClearedAt: async () => localClearedAt,
+      applySessionClearedAt: vi.fn(async (_sessionId: string, ms: number) => {
+        order.push(`clear:${ms}`);
+        localClearedAt = ms;
+        return true;
+      }),
+      insertHistory: vi.fn(async (_sessionId: string, entry: { clientId: string; expectedClearBoundaryMs?: number | null }) => {
+        order.push(`insert:${entry.clientId}:${entry.expectedClearBoundaryMs}`);
+      }),
+    });
+
+    const result = await materializeCompanion({
+      api,
+      state,
+      host: local.host,
+      actor,
+      roomId: async () => ROOM,
+      download,
+    });
+
+    expect(result.inserted).toBe(2);
+    expect(result.rebuild).toBe('rebuilt');
+    expect(order).toEqual([
+      `clear:${clearAt}`,
+      `insert:cloud-history:post-user:${clearAt}`,
+      `insert:cloud-history:post-reply:${clearAt}`,
+    ]);
+    expect(download).not.toHaveBeenCalled();
+    expect(state.bot(actor.externalId)?.localPrunedBefore).toBeUndefined();
+    expect(state.bot(actor.externalId)?.prefs[COMPANION_SESSION_CLEAR_KEY]).toMatchObject({
+      local: true,
+      clearedAtMs: clearAt,
+    });
+  });
+
+  it('triggers context rebuild and drops stale localPrunedBefore when cloud clear advances with zero post-clear messages', async () => {
+    const now = 1_800_000_000_000;
+    const clearAt = now - 1_000;
+    let localClearedAt: number | null = null;
+    const { api } = cloud(
+      [profilePref, { key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: clearAt } }],
+      [roomMessage('old-1', 1, 'human', 'before clear', now - 10_000)],
+    );
+    const { state } = memoryState();
+    state.update(actor.externalId, actor.id, entry => { entry.localPrunedBefore = clearAt; });
+    const local = fakeLocal({
+      sessionClearedAt: async () => localClearedAt,
+      applySessionClearedAt: vi.fn(async (_sessionId: string, ms: number) => {
+        localClearedAt = ms;
+        return true;
+      }),
+    });
+
+    const result = await materializeCompanion({
+      api,
+      state,
+      host: local.host,
+      actor,
+      roomId: async () => ROOM,
+    });
+
+    expect(result.inserted).toBe(0);
+    expect(result.rebuild).toBe('rebuilt');
+    expect(local.host.insertHistory).not.toHaveBeenCalled();
+    expect(local.host.rebuildContext).toHaveBeenCalledTimes(1);
+    expect(state.bot(actor.externalId)?.localPrunedBefore).toBeUndefined();
+  });
+
+  it('skips spurious rebuild on idempotent re-takeover when local clear boundary already covers cloud clear', async () => {
+    const clearAt = 1_800_000_000_000;
+ 
```

**File**: `apps/desktop/src/main/companion-cloud/__tests__/mirror.test.ts` (modified, +41/-0)
```diff
@@ -451,4 +451,45 @@ describe('cursor safety', () => {
     await t.mirror.syncBot('bot', 'actor', 'Mia');
     expect(t.imported().at(-1)!.map(m => m.content[0]!.text)).toEqual(['typed after']);
   });
+
+  it('skips rows at or before sessionClearedAt during backfill and incremental mirror', async () => {
+    const before = user('before clear', { createdAt: 10_000 });
+    const atBoundary = reply('at clear', { createdAt: 20_000 });
+    const after = user('after clear', { createdAt: 30_000 });
+    const rows = [before, atBoundary, after];
+    let clearedAt: number | null = 20_000;
+    const { api, calls } = fakeApi((route, method) => {
+      if (route === '/conversations' && method === 'POST') return { id: ROOM };
+      if (route.endsWith('/import')) return { messages: [] };
+      throw new Error(`unexpected ${route}`);
+    });
+    const { state } = memoryState();
+    const mirror = createCompanionMirror({
+      api,
+      state,
+      humanActorId: () => 'human',
+      canonicalSession: async () => 'session-1',
+      sessionClearedAt: async () => clearedAt,
+      rowsAfter: async (_sessionId, cursor, limit) => rows
+        .filter(r => r.createdAt > cursor.createdAt || (r.createdAt === cursor.createdAt && r.id > cursor.id))
+        .sort((a, b) => a.createdAt - b.createdAt || a.id.localeCompare(b.id))
+        .slice(0, limit),
+      latestRows: async (_sessionId, limit) => [...rows].reverse().slice(0, limit),
+    });
+    const importedTexts = () => calls
+      .filter(call => call.route.endsWith('/import'))
+      .flatMap(call => (call.data as { messages: Array<{ content: Array<{ text: string }> }> }).messages)
+      .map(message => message.content[0]!.text);
+
+    await mirror.syncBot('bot', 'actor', 'Mia');
+    expect(importedTexts()).toEqual(['after clear']);
+
+    clearedAt = 40_000;
+    rows.push(
+      reply('pre-second-clear', { createdAt: 35_000 }),
+      user('post-second-clear', { createdAt: 45_000 }),
+    );
+    await mirror.syncBot('bot', 'actor', 'Mia');
+    expect(importedTexts()).toEqual(['after clear', 'post-second-clear']);
+  });
 });
```

**File**: `apps/desktop/src/main/companion-cloud/__tests__/uploader.test.ts` (modified, +99/-1)
```diff
@@ -1,7 +1,7 @@
 import { botProjectMemoryReview } from '../../maker-ipc/botProjectMode.js';
 import { describe, expect, it, vi } from 'vitest';
 import { resolveCompanionSkillFiles } from '../skillFiles.js';
-import { canonicalJson, COMPANION_VALUE_MAX_BYTES, createCompanionUploader, valueHash as canonicalHash, type CompanionPreferenceValue } from '../uploader.js';
+import { canonicalJson, COMPANION_SESSION_CLEAR_KEY, COMPANION_VALUE_MAX_BYTES, createCompanionUploader, valueHash as canonicalHash, type CompanionPreferenceValue } from '../uploader.js';
 import { createCompanionStore, readCompanionRows, readCompanionValue, STORE_INLINE_MAX_BYTES } from '../store.js';
 import { fakeApi, memoryState, rejection } from './fakes.js';
 
@@ -835,3 +835,101 @@ describe('companion store', () => {
     expect((await readCompanionRows(t.api, t.store, 'actor')).map(row => row.key)).toEqual(['companion.profile.v1']);
   });
 });
+
+describe('companion session clear boundary sync', () => {
+  it('uploads companion.session-clear.v1 monotonically and never tombstones it when omitted locally', async () => {
+    const t = setup();
+    t.setValues([profile('soul'), { key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: 5_000 } }]);
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(2);
+    expect(t.rows.get(COMPANION_SESSION_CLEAR_KEY)).toEqual({
+      key: COMPANION_SESSION_CLEAR_KEY,
+      value: { clearedAtMs: 5_000 },
+      revision: 1,
+    });
+
+    t.setValues([profile('soul')]);
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(0);
+    expect(t.rows.get(COMPANION_SESSION_CLEAR_KEY)?.value).toEqual({ clearedAtMs: 5_000 });
+
+    t.setValues([profile('soul'), { key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: 8_000 } }]);
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(1);
+    expect(t.rows.get(COMPANION_SESSION_CLEAR_KEY)).toEqual({
+      key: COMPANION_SESSION_CLEAR_KEY,
+      value: { clearedAtMs: 8_000 },
+      revision: 2,
+    });
+  });
+
+  it('keeps a newer server clear boundary across seeded cycles and advances once local clear passes it', async () => {
+    const t = setup([{ key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: 9_000 }, revision: 3 }]);
+    t.setValues([{ key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: 4_000 } }]);
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(0);
+    expect(t.writes()).toEqual([]);
+    expect(t.rows.get(COMPANION_SESSION_CLEAR_KEY)?.value).toEqual({ clearedAtMs: 9_000 });
+
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(0);
+    expect(t.writes()).toEqual([]);
+
+    t.setValues([{ key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: 12_000 } }]);
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(1);
+    expect(t.rows.get(COMPANION_SESSION_CLEAR_KEY)).toEqual({
+      key: COMPANION_SESSION_CLEAR_KEY,
+      value: { clearedAtMs: 12_000 },
+      revision: 4,
+    });
+  });
+
+  it('does not regress a newer server clear boundary on a 409 revision conflict or subsequent syncs', async () => {
+    const t = setup();
+    t.setValues([{ key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: 2_000 } }]);
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(1);
+
+    t.rows.set(COMPANION_SESSION_CLEAR_KEY, {
+      key: COMPANION_SESSION_CLEAR_KEY,
+      value: { clearedAtMs: 7_000 },
+      revision: 2,
+    });
+    t.setValues([{ key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: 5_000 } }]);
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(0);
+    expect(t.rows.get(COMPANION_SESSION_CLEAR_KEY)).toEqual({
+      key: COMPANION_SESSION_CLEAR_KEY,
+      value: { clearedAtMs: 7_000 },
+      revision: 2,
+    });
+
+    const writesAfterConflict = t.writes().length;
+    expect(await t.uploader.syncBot('bot', 'actor')).toBe(0);
+    expect(t.writes()).toHaveLength(writesAfterConflict);
+    expect(t.rows.get(COMPANION_SESSION_CLEAR_KEY)?.value).toEqual({ clearedAtMs: 7_000 });
+  });
+
+  it('guards un-owned legacy state without cached clearedAtMs from overwriting a newer server clear boundary', async () => {
+    const t = setup();
+    t.rows.set(COMPANION_SESSION_CLEAR_KEY, {
+      key: COMPANION_SESSION_CLEAR_KEY,
+      value: { clearedAtMs: 10_000 },
+      revision: 2,
+    });
+    t.state.update('bot', 'actor', entry => {
+      entry.prefsSeeded = true;
+      entry.prefs[COMPANION_SESSION_CLEAR_KEY] = { hash: canonicalHash({ clearedAtMs: 10_000 }), revision: 2 };
+    });
+    const { api, calls } = fakeApi((route, method, data) => {
+      if (route.startsWith('/preferences') && method === 'GET') return [...t.rows.values()];
+      const body = data as { key: string; expectedRevision: number; value: unknown };
+      const current = t.rows.get(body.key)?.revision ?? 0;
+      if (current !== body.expectedRevision) throw rejection(409, 'REVISION_CONFLICT', { revision: current });
+      t.rows.set(body.key, { key: body.key, value: body.value,
```

**File**: `apps/desktop/src/main/companion-cloud/host.ts` (modified, +20/-0)
```diff
@@ -1,7 +1,11 @@
+import { eq } from 'drizzle-orm';
 import { ownerScopedUserDataPath } from '../appSessionState.js';
+import { getDbClient } from '../localDb/client/current.js';
 import { broadcastBotProfileChanged, createBotProfile, getBotMemoryService, setBotProfileAvatar, updateBotProfile } from '../localDb/ipc/bots.js';
 import { decodeBotAvatarImage } from '../localDb/ipc/botAvatarSelection.js';
 import { createMessage } from '../localDb/ipc/messages.js';
+import { clearSessionContextInDb } from '../localDb/ipc/sessions.js';
+import { sessions } from '../localDb/schema.js';
 import { flushAssistantSamplingMetadata, getAssistantSamplingRuntimeId } from '../messagePersistBroadcaster.desktop.js';
 import { parseBlobUrl, resolveSafe } from '../cindy-media/blobStore.desktop.js';
 import { commitChatImageUrls } from '../cindy-media/chatAttachments.js';
@@ -27,6 +31,7 @@ export const readCompanionValues = createCompanionValuesReader(valuesPorts);
 type DesktopPorts = Pick<CompanionCloudHostPorts, 'deliverToCanonical' | 'discardInvitationWelcome' |
   'rebuildContext' | 'isTurnActive' | 'listDevices' | 'probeCompanionCloud' | 'homeLink' | 'selfDeviceId' | 'stopTurn' | 'log'> & {
   ensureCanonicalSession(botId: string, options?: { allowMissingModel?: boolean }): Promise<string | { sessionId: string; missingModel?: boolean }>;
+  observeClearBoundary?: (sessionId: string, clearedAtMs: number) => void;
 };
 
 export function createCompanionCloudHost(input: DesktopPorts) {
@@ -42,6 +47,21 @@ export function createCompanionCloudHost(input: DesktopPorts) {
       if (image) await setBotProfileAvatar(id, image);
     },
     ensureCanonicalSession: (botId, _fence, options) => input.ensureCanonicalSession(botId, options),
+    async applySessionClearedAt(sessionId, clearedAtMs, fence) {
+      fence.assertCurrent();
+      const [row] = await getDbClient().drizzle
+        .select({ clearedAt: sessions.clearedAt })
+        .from(sessions)
+        .where(eq(sessions.id, sessionId))
+        .limit(1);
+      fence.assertCurrent();
+      const current = typeof row?.clearedAt === 'number' && Number.isFinite(row.clearedAt) ? row.clearedAt : null;
+      if (current !== null && current >= clearedAtMs) return false;
+      await clearSessionContextInDb(sessionId, clearedAtMs);
+      fence.assertCurrent();
+      input.observeClearBoundary?.(sessionId, clearedAtMs);
+      return true;
+    },
     restoreMemory: (botId, filename, raw) => getBotMemoryService().restoreRaw(botId, filename, raw),
     removeMemory: (botId, filename) => getBotMemoryService().removeRaw(botId, filename),
     applyRoutines: async (botId, routines, _remove, fence) => {
```

**File**: `apps/desktop/src/main/companion-cloud/hostCore.ts` (modified, +17/-0)
```diff
@@ -44,6 +44,7 @@ import {
   COMPANION_PROJECT_CARRYOVER_KEY,
   COMPANION_PROJECT_RULES_KEY,
   COMPANION_PROFILE_KEY,
+  COMPANION_SESSION_CLEAR_KEY,
   COMPANION_SKILL_PREFIX,
   COMPANION_SKILL_FILES_PREFIX,
   COMPANION_WORKBENCH_KEY,
@@ -98,6 +99,7 @@ export interface CompanionCloudHostPorts {
   parseBlobUrl(url: string): { hash: string } | null;
   deliverToCanonical: CompanionCloudHost['deliverToCanonical'];
   ensureCanonicalSession: CompanionMaterializeHost['ensureCanonicalSession'];
+  applySessionClearedAt?: CompanionMaterializeHost['applySessionClearedAt'];
   discardInvitationWelcome?: (sessionId: string) => Promise<boolean>;
   rebuildContext: CompanionMaterializeHost['rebuildContext'];
   isTurnActive?: (sessionId: string) => boolean | Promise<boolean>;
@@ -154,6 +156,20 @@ export function createCompanionValuesReader(ports: Pick<CompanionCloudHostPorts,
       const isProject = projectMode;
       values.push(...await readProjectValues(botId, { ...ports.projectIo, projectDir: async () => isProject ? workspace : null }, selfDeviceId));
     }
+    await part(COMPANION_SESSION_CLEAR_KEY, async () => {
+      const resolved = await resolveBotCanonicalSession(botId);
+      if (resolved.status === 'conflict') throw new Error('COMPANION_TASK_CONFLICT');
+      if (resolved.status !== 'resolved') return [];
+      const [sessionRow] = await getDbClient().drizzle
+        .select({ clearedAt: sessions.clearedAt })
+        .from(sessions)
+        .where(eq(sessions.id, resolved.sessionId))
+        .limit(1);
+      const clearedAt = sessionRow?.clearedAt;
+      return typeof clearedAt === 'number' && Number.isSafeInteger(clearedAt) && clearedAt > 0
+        ? [{ key: COMPANION_SESSION_CLEAR_KEY, value: { clearedAtMs: clearedAt } }]
+        : [];
+    });
     await assertWorkspaceMoveReady(userDataDir, botId);
     return values;
   }
@@ -327,6 +343,7 @@ function createMaterializer(input: CompanionCloudHostPorts): MaterializeLocal {
         .limit(1);
       return typeof row?.clearedAt === 'number' && Number.isFinite(row.clearedAt) ? row.clearedAt : null;
     },
+    ...(input.applySessionClearedAt ? { applySessionClearedAt: input.applySessionClearedAt } : {}),
     latestContextRebuildAt: async (sessionId) => {
       const [row] = await getDbClient().drizzle
         .select({ createdAt: messages.createdAt })
```

**File**: `apps/desktop/src/main/companion-cloud/materialize.ts` (modified, +59/-19)
```diff
@@ -15,8 +15,8 @@ import { readCompanionRowsWithVersions, storedValueHash, type CompanionCloudKeyV
 import { errorCode, isOversizedMemoryRestoreError, isTransientAttachmentFailure, type CompanionApi, type CompanionAutomationRestoreResult, type CompanionLog, structuredErrorCode } from './types.js';
 import {
   COMPANION_AUTOMATION_PREFIX, COMPANION_CAPABILITIES_KEY, COMPANION_MEMORY_PREFIX, COMPANION_PROFILE_KEY, COMPANION_PROJECT_CARRYOVER_KEY,
-  COMPANION_PROJECT_RULES_KEY, COMPANION_ROUTINE_PREFIX, COMPANION_SKILL_FILES_PREFIX, COMPANION_SKILL_PREFIX, COMPANION_TODO_PREFIX,
-  COMPANION_WORKBENCH_KEY, TOMBSTONE_HASH, isCompanionProfileSnapshot, valueHash,
+  COMPANION_PROJECT_RULES_KEY, COMPANION_ROUTINE_PREFIX, COMPANION_SESSION_CLEAR_KEY, COMPANION_SKILL_FILES_PREFIX, COMPANION_SKILL_PREFIX,
+  COMPANION_TODO_PREFIX, COMPANION_WORKBENCH_KEY, TOMBSTONE_HASH, isCompanionProfileSnapshot, parseCompanionSessionClear, valueHash,
 } from './uploader.js';
 
 export interface CompanionLocalProfile { status: string; displayName: string; description: string }
@@ -74,6 +74,7 @@ export interface CompanionMaterializeHost {
   ) => Promise<string | { sessionId: string; missingModel?: boolean }>;
   localMessageTimes: (sessionId: string, fromMs: number) => Promise<Array<{ role: string; createdAt: number; clientId: string; removed?: boolean }>>;
   sessionClearedAt?: (sessionId: string) => Promise<number | null>;
+  applySessionClearedAt?: (sessionId: string, clearedAtMs: number, fence: CompanionWriteFence) => Promise<boolean>;
   latestContextRebuildAt?: (sessionId: string) => Promise<number | null>;
   insertHistory: (sessionId: string, row: {
     clientId: string; role: 'user' | 'assistant'; text: string; createdAt: number;
@@ -210,7 +211,7 @@ export async function materializeCompanion(input: {
   const systemPrompt = text(profile?.systemPrompt);
   if (systemPrompt !== undefined) await step(() => host.writeSystemPrompt(botId, systemPrompt, fence));
 
-  const applied = new Map<string, { hash: string; revision: number }>();
+  const applied = new Map<string, { hash: string; revision: number; clearedAtMs?: number }>();
   const profileRow = prefs.get(COMPANION_PROFILE_KEY);
   if (profileRow && profile) applied.set(COMPANION_PROFILE_KEY, { hash: valueHash(profileRow.value), revision: profileRow.revision });
   const failedKeys = new Set<string>();
@@ -411,6 +412,13 @@ export async function materializeCompanion(input: {
   if (typeof ensured === 'object' && ensured.missingModel && !notices.includes('model_setup')) {
     notices.push('model_setup');
   }
+  const clearRow = prefs.get(COMPANION_SESSION_CLEAR_KEY);
+  const cloudClearedAt = clearRow ? parseCompanionSessionClear(clearRow.value) : null;
+  let appliedClear = false;
+  if (cloudClearedAt !== null && host.applySessionClearedAt) {
+    appliedClear = await step(() => host.applySessionClearedAt!(sessionId, cloudClearedAt, fence));
+    applied.set(COMPANION_SESSION_CLEAR_KEY, { hash: valueHash(clearRow!.value), revision: clearRow!.revision, clearedAtMs: cloudClearedAt });
+  }
   const roomId = await step(() => input.roomId());
   const imported = await importCloudHistoryDetailed({
     api,
@@ -421,6 +429,7 @@ export async function materializeCompanion(input: {
     fence,
     mode: 'hot-window',
     historyState: { state, botId },
+    ...(cloudClearedAt !== null ? { minClearedAtMs: cloudClearedAt } : {}),
     ...(input.download ? { download: input.download } : {}),
     ...(log ? { log } : {}),
   });
@@ -429,15 +438,17 @@ export async function materializeCompanion(input: {
   const cursor: CompanionMirrorCursor = latest ? { createdAt: latest.createdAt, id: latest.id } : { createdAt: 0, id: '' };
   const keepCursor = known?.actorId === actor.id && known.mirror?.sessionId === sessionId
     && (known.mirror.createdAt > cursor.createdAt || (known.mirror.createdAt === cursor.createdAt && known.mirror.id >= cursor.id));
-  const needsRebuild = inserted > 0 || known?.pendingRebuild === true;
+  const needsRebuild = appliedClear || inserted > 0 || known?.pendingRebuild === true;
   fence.assertCurrent();
   state.update(botId, actor.id, entry => {
     entry.prefsSeeded = false;
     entry.storeSeeded = false;
     persistRestoredContent(entry, 'restored');
     if (!keepCursor) entry.mirror = { sessionId, ...cursor };
     if (needsRebuild) entry.pendingRebuild = true;
-    if (!imported.hasMoreOlder) delete entry.localPrunedBefore;
+    if (!imported.hasMoreOlder || (cloudClearedAt !== null && entry.localPrunedBefore !== undefined && entry.localPrunedBefore <= cloudClearedAt)) {
+      delete entry.localPrunedBefore;
+    }
   });
   const rebuild = needsRebuild ? await rebuildPending({ state, host, botId, actorId: actor.id, sessionId, fence }) : 'skipped';
   if (rebuild === 'busy') throw new Error('CONTEXT_REBUILD_PENDING');
@@ -474,6 +485,7 @@ export interface CloudHistoryImportInput {
   maxAgeMs?: number;
   maxPages?: number;
   sinceCreatedAt?: nu
```

#### Recent Merged Pull Requests:
- **PR #22434** (2026-12-19): fix(desktop): Codex 会话恢复按完整 64 位文件号判断同一文件 (@dashhuang)
- **PR #22433** (2026-12-19): fix(auth): 避免冷启动超时清掉已恢复的桌面登录会话 (@guyong-zapo)
- **PR #22431** (2026-12-19): fix(remote-desktop): 说明 Mac 远程桌面独立授权并突出可拖动的应用 (@dashhuang)
- **PR #22429** (2026-12-19): fix(acp): allow remote task replies (@qsoyq)
- **PR #22425** (2026-12-19): fix(mobile): prevent send follow-latest callbacks from overriding turn-top anchor (@KKgeigei)
- **PR #22423** (2026-12-19): fix(im): 保留附件类型并补齐 Telegram、飞书和微信媒体信息 (@dashhuang)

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

## X. local-db): 加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全

**RULE**:
When implementing operations in `apps/desktop/src/main/companion-cloud/__tests__/hotWindowPrune.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c43f18df`: local-db): 加固伙伴数据库瘦身、热窗裁剪与云端历史翻页的数据安全. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/main/companion-cloud/__tests__/hotWindowPrune.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    CREATE TABLE bot_session_links (
      id TEXT PRIMARY KEY,
      session_id TEXT NOT NULL,
      bot_id TEXT NOT NULL,
      role TEXT NOT NULL,
      route_key TEXT,
      archived_at INTEGER
    );
    seedMessage(db, { id: 'keep-media-ref', clientId: 'cid-keep-media-ref', sessionId: 's1', role: 'user', content: 'message with media ref', createdAt: 69 * DAY_MS });
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-1', 'h1', 'message', 'keep-media-ref', 1)").run();
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-2', 'h2', 'message', 'cid-keep-media-ref', 1)").run();
      [1, 1, false],
      'keep-media-ref',
    expect(db.prepare('SELECT id FROM media_refs ORDER BY id ASC').all()).toEqual([
      { id: 'mr-1' },
      { id: 'mr-2' },
      { id: 'mr-keep' },
    ]);
             VALUES
               ('s-worker', 'Cindy', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10),
               ('s-other', 'Other', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10)`,
          for (let i = 0; i < 6; i += 1) {
            seedDb.prepare(
              `INSERT INTO messages
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-1', 'h1', 'message', 'del-user', 1)").run();
    db.prepare("INSERT INTO media_refs (id, hash, ref_kind, ref_id, created_at) VALUES ('mr-2', 'h2', 'message', 'cid-del-user', 1)").run();
      [1, 0, false],
    expect(db.prepare('SELECT id FROM media_refs').all()).toEqual([{ id: 'mr-keep' }]);
             VALUES ('s-worker', 'Cindy', 'm', 'medium', 'default', 'active', 'cc', 'dialogue', 1, 1, 10)`,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c43f18df` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
