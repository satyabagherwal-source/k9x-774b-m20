# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: makecindy-cindy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T02:55:14.268Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T02:55:14.268Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from makecindy-cindy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source**: github ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Source Version**: `3cd7b22a`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T02:54:29.178Z  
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
> **Harvest Timestamp**: 2026-12-16T02:54:29.172Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `makecindy/cindy`
- **Description**: Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11242 stars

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
}, render: () => <WorktreeProvider><ConversationSearchProvider><AppFrame sidebar={<CCAgentSidebarUpper />} sidebarWidth={400}><div>Issue 16627 synthetic fixture</div></AppFrame></ConversationSearchProvider></WorktreeProvider> });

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
- **Issue #20689** (2026-12-15): **Windows 0.1.184 远程桌面守护进程的计划任务 cindycn-remote-daemon 会弹出终端窗口**
  *Symptoms*: **提交人**: O2 **客户端版本**: 0.1.184  ---  ## 现象  Windows 端更新到 Cindy 0.1.184 后，远程桌面/远程控制守护进程对应的计划任务 `cindycn-remote-daemon` 会弹出一个终端窗口（可见控制台窗口）。由于该任务带登录触发器，此后每次登录 Windows 都会弹出一次；关闭这个窗口会导致守护进程退出、远程控制/远程桌面断开。  ## 原因（根据 0.1.184 安装包核对）  - Windows 端注册的计划任务动作是直接用控制台子系统的 `node.exe` 启动守护进程 supervisor：`node.exe "<state 目录>\supervisor.mjs" supervise --root "<daemon root>"`。 - 该任务以当前用户 `Interactive` 登录类型注册（远程桌面需要访问当前桌面会话，这一点是必要的），触发器为 AtLogOn，且注册脚本在 `Register-ScheduledTask -Force` 之后立即执行 `Start-ScheduledTask`。 - 交互式任务计划程序启动控制台程序时必然会分配一个控制台窗口。守护进程内部派生的子进程设置了 `windowsHide: true`，但最外层的 supervisor 进程本身没有隐藏启动包装。 - 更新过程中守护进程被重新注册/启动，因此更新后开始出现该窗口。  ## 期望  Windows 端保持交互式会话以支持远程桌面，但守护进程启动时不显示任何终端窗口。例如改用 Windows GUI 子系统（windows-subsystem）的启动器来拉起 supervisor，或通过隐藏窗口的包装方式启动；并确保任务停止时子进程一并退出。 --- ## 提交时的任务环境  仅代表提交时快照,不一定是故障环境。OS 来自提交客户端本机,不含 SSH 远端主机;Harness / 模型来自当前任务。与运行环境无关的反馈可忽略本段。 **版本区域**: CN **OS**: macOS arm64 (26.5.1 · Darwin 25.5.0) **Harness**: Claude Code **Model ID**: ` deepseek/deepseek-v4-flash ` **界面语言**: zh-CN
  **Post-Mortem & Fix Analysis**:
  > 感谢你反馈这个问题，也谢谢你提供的详细线索！  本轮在独立 Windows 测试客户端（`d0038a7b51aec24e717990218d831c635a79ecb8`，早于相关修复）通过「允许远程桌面」真实入口复现：计划任务直接执行 `node.exe`，弹出打印 `started` 的终端。测试后已关闭该开关，核对新增任务、子进程和终端均已退出。  对应修复已通过 [#20320](https://github.com/makecindy/cindy/pull/20320) 合并：保留 Interactive 会话，改用 GUI 子系统启动器隐藏启动 supervisor，并用 Job Object 约束子进程；已有任务只迁移动作，不主动中断现有连接。后续 [#20545](https://github.com/makecindy/cindy/pull/20545) 补齐迁移失败的分类及授权内重试。已核对当前主干仍使用该启动器，以及修复 PR 记录的真实 Windows 调度、无窗口和停止回收验证。本轮没有切换到修复后的包，也没有操作正式版守护任务。  `0.1.184` 的版本提交早于上述修复；这里不将合并等同于已发布。修复将随包含这些提交的新版本提供，这个 Issue 先关闭。已经打开的旧窗口会保留到原任务自然结束，新动作在下次任务启动时生效。  更新后如果仍遇到相同问题，欢迎重新打开这个 Issue，或新建 Issue 并关联这里，并附客户端版本、复现步骤和脱敏日志，我们会继续跟进。感谢支持！

- **Issue #20555** (2026-12-15): **iPhone Duo 内屏分屏状态下唤起键盘时输入框未正确抬起**
  *Symptoms*: **提交人**: Sunbelife **客户端版本**: 0.1.180  ---  ### 问题描述 在 iPhone Duo 展开内屏并处于分屏状态使用 Cindy 时，点击输入框唤起系统键盘后，输入框没有正确随键盘向上抬起，导致输入区域位置异常或被遮挡。  ### 复现步骤 1. 在 iPhone Duo 展开内屏，将 Cindy 以分屏状态打开。 2. 在对话界面点击消息输入框唤起系统键盘。 3. 观察输入框是否随键盘正常抬起。  ### 期望行为 在 iPhone Duo 内屏分屏状态下唤起系统键盘时，消息输入框应正确随键盘高度向上抬起，保证完整可见并可正常输入。  ### 故障环境 - **设备与运行模式**：iPhone Duo（展开内屏、分屏状态） --- ## 提交时的任务环境  仅代表提交时快照,不一定是故障环境。OS 来自提交客户端本机,不含 SSH 远端主机;Harness / 模型来自当前任务。与运行环境无关的反馈可忽略本段。 **OS**: macOS arm64 (27.3.0 · Darwin 27.3.0) **Harness**: ACP **Model ID**: ` gemini-4-neon ` **界面语言**: zh-CN
  **Post-Mortem & Fix Analysis**:
  > 感谢你反馈这个问题，也谢谢你提供的线索！  相关修复已通过 [PR #20591](https://github.com/makecindy/cindy/pull/20591) 合并：修正了分屏下键盘屏幕坐标被误判为离屏的问题，让普通输入框与停靠输入框都能使用窗口内的实际键盘遮挡高度，并跟随后续高度变化。定向回归测试和当前修复版本的 CI 已通过。  修复将随包含该改动的新版本发布，这个 Issue 已随 PR 合并自动关闭。更新后如果仍遇到相同问题，欢迎重新打开这个 Issue，或新建 Issue 并关联这里。届时请附上客户端版本、复现步骤及相关日志，我们会继续跟进。感谢支持！
  > **判断**：iPhone Duo 内屏分屏时输入框不随键盘抬起，这个问题已经有了针对性修复。#20591 已合并并关闭本 Issue，当前 main（`3cd7b22`）中可以看到这处改动。完整修复要靠原生和 JS 两部分改动一起生效，目前还缺带有这两部分的 iOS 构建上的真机验收。#20552 是同一提交人、同一版本、同一复现步骤的重复报告，仍处于打开状态。  **行动**：建议由修复作者 @xuzini-xzn 和移动端 QA 一起，确认测试构建同时带有 #18537（iOS 原生窗口内键盘遮挡测量，会改变原生指纹，需要新原生包）和 #20591（JS 判定修复），再到 iPhone Duo 展开内屏的左右分屏下验收：  - 分别进入普通任务、新建任务页、伙伴/群聊，点输入框唤起键盘：输入区完整可见，可以正常输入； - 切换输入法或表情键盘，让键盘高度变化：输入框跟着窗口内的实际遮挡移动； - 收起键盘：输入框回到原位，不留空白，也不再被抬起。  请在 #20552 记下构建号、分屏位置和结果。全部通过后关闭 #20552，标为重复单，并注明从哪个版本开始包含完整修复。  **仅当完整修复构建上仍能复现时**：由移动端开发确认，或补一个最小诊断点，记录同一次键盘弹出时的窗口尺寸、键盘帧（`screenY`/`height`/`width`）、`keyboardOverlap` 和输入框最终位置，不需要会话正文。`keyboardOverlap` 没有上报或数值不对，就查原生窗口测量；数值正确但输入框没抬起，就查对应页面的避让计算。  **技术依据**  - #18537 通过 `UIKeyboardLayoutGuide` 提供窗口内的实际键盘遮挡 `keyboardOverlap`。#20591 修的是它遗漏的一种情况：分屏时键盘通知里的 `screenY` 可能大于窗口高度，原来的 `isOffscreenOrEmptyKeyboardFrame` 在读取遮挡值之前就把键盘判成离屏、返回 0，`keyboardDidShow` 还会清掉后续更新要用的键盘帧。 - 现在 main 上的 `apps/mobile/src/session/keyboardOverlap.ts` 只在 `windowOverlap === undefined` 时才按屏幕坐标判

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

### Incident Patch 1: `9bf83f57` (2026-12-16)
**Commit Message**: fix(orca): 远端 Worker 会话消失后结束待回报快轮询 (#20718)

Only settle a matching projection failure through the existing terminal report flow. Keep unknown handoffs durable until the Lead receipt can be reconciled.

Assisted-by: Cindy (https://cindy.app)

Signed-off-by: DavidShen <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/maker-ipc/__tests__/orcaRemoteWorkerRuntime.test.ts` (modified, +116/-0)
```diff
@@ -1135,6 +1135,122 @@ describe('orca remote worker runtime', () => {
     });
   });
 
+  it.each([1, 2])('retires a restored report when projection %i confirms its session is gone', async missingAt => {
+    const { runtime, deps, invoke, state } = setup({
+      receipts: { a: 'accepted' }, assistant: { id: 'reply-a', content: 'Unverified candidate' },
+    });
+    runtime.stop();
+    const original = invoke.getMockImplementation()!;
+    let projections = 0;
+    invoke.mockImplementation(async (device, channel, args) => {
+      if (channel === 'maker:list-active') return { sessions: [] };
+      if (channel === 'maker:input:get-projection' && ++projections === missingAt) {
+        throw new Error('[NOT_FOUND] Session remote-1 not found');
+      }
+      return original(device, channel, args);
+    });
+    const restored = createOrcaRemoteWorkerRuntime(deps);
+    restored.track({ ...ref, pendingReport: { clientIds: ['a'], baselineMessageId: null } });
+    const scheduled = vi.mocked(deps.setTimeout).mock.lastCall!;
+    expect(scheduled[1]).toBe(2_000);
+    scheduled[0]();
+    await new Promise<void>(resolve => setImmediate(resolve));
+    expect(deps.setTimeout).toHaveBeenLastCalledWith(expect.any(Function), 15_000);
+    expect(deps.onTurnEnded).toHaveBeenCalledExactlyOnceWith('proxy-1', {
+      status: 'error', finalText: '', diagnostic: expect.stringContaining('无法确认'),
+    });
+    expect(deps.onTurnReport).toHaveBeenCalledWith({ proxySessionId: 'proxy-1', inputClientIds: ['a'] });
+    expect(deps.saveReport).toHaveBeenCalledExactlyOnceWith('worker-1', null, undefined);
+    expect(restored.hasPendingReport('proxy-1')).toBe(false);
+    expect(restored.isRemote('proxy-1')).toBe(true);
+    await restored.pollNow();
+    restored.stop();
+    const restarted = createOrcaRemoteWorkerRuntime(deps);
+    restarted.track({ ...ref, pendingReport: vi.mocked(deps.saveReport).mock.lastCall![1] });
+    await restarted.pollNow();
+    expect(restarted.hasPendingReport('proxy-1')).toBe(false);
+    expect(projections).toBe(missingAt);
+    expect(deps.onTurnEnded).toHaveBeenCalledOnce();
+    expect(deps.log.warn).not.toHaveBeenCalled();
+    expect(state.enqueued).toHaveLength(0);
+    restarted.stop();
+  });
+
+  it('keeps a matching history error retryable while a missing peer on the same device settles', async () => {
+    const { runtime, deps, invoke, state } = setup({ receipts: { a: 'accepted' } });
+    const pendingReport = { clientIds: ['a'], baselineMessageId: null };
+    runtime.untrack('proxy-1');
+    runtime.track({ ...ref, pendingReport });
+    runtime.track({ ...ref, workerId: 'worker-2', proxySessionId: 'proxy-2', remoteSessionId: 'remote-2', pendingReport });
+    const original = invoke.getMockImplementation()!;
+    invoke.mockImplementation(async (device, channel, args) => {
+      if (channel === 'maker:input:get-projection' && args[0] === 'remote-1') {
+        throw new Error('[NOT_FOUND] Session remote-1 not found');
+      }
+      if (channel === 'local-db:history:messages') throw new Error('[NOT_FOUND] Session remote-2 not found');
+      return original(device, channel, args);
+    });
+    await runtime.pollNow();
+    expect(deps.onTurnEnded).toHaveBeenCalledExactlyOnceWith('proxy-1', expect.objectContaining({ status: 'error' }));
+    expect(runtime.hasPendingReport('proxy-2')).toBe(true);
+    expect(runtime.isReachable('proxy-2')).toBe(true);
+    invoke.mockImplementation(original);
+    state.assistant = { id: 'reply', content: 'Recovered' };
+    await runtime.pollNow();
+    expect(deps.onTurnEnded).toHaveBeenLastCalledWith('proxy-2', { status: 'done', finalText: 'Recovered' });
+    expect(runtime.hasPendingReport('proxy-2')).toBe(false);
+  });
+
+  it.each([
+    '[NOT_FOUND] Session other not found',
+    '[NOT_FOUND] Session does not exist',
+    '[NOT_FOUND] Channel maker:input:get-projection not found',
+    '[PERMISSION_DENIED] Session remote-1 not found',
+    '[INTERNAL] Session remote-1 not found',
+    '[DEVICE_OFFLINE] target offline',
+  ])('keeps the pending input and recovers after a projection error: %s', async message => {
+    const { runtime, deps, invoke, state } = setup();
+    await runtime.dispatch({ proxySessionId: 'proxy-1', rawContent: 'A', clientId: 'a' });
+    invoke.mockResolvedValueOnce({ sessions: [] }).mockRejectedValueOnce(new Error(message));
+    await runtime.pollNow();
+    expect(runtime.hasPendingReport('proxy-1')).toBe(true);
+    expect(deps.onTurnEnded).not.toHaveBeenCalled();
+    state.receipts.a = 'accepted';
+    state.assistant = { id: 'reply', content: 'Recovered' };
+    await runtime.pollNow();
+    expect(deps.onTurnEnded).toHaveBeenCalledExactlyOnceWith('proxy-1', { status: 'done', finalText: 'Recovered' });
+    expect(state.enqueued).toHaveLength(1);
+  });
+
+  it.each(['dispatch', 'owner', 'target', 'handoff'])('ignores a late missing session after a change of %s', async change => {
+    const { ru
```

**File**: `apps/desktop/src/main/maker-ipc/__tests__/orcaRemoteWorkers.test.ts` (modified, +33/-0)
```diff
@@ -992,6 +992,39 @@ describe('wrapTeamDeps', () => {
     } finally { restoreRunning(); h.workers.stop(); }
   });
 
+  it.each(['refused', 'retirement failed', 'unknown'] as const)(
+    'reconciles a missing remote session through the Lead queue when delivery is %s', async outcome => {
+      const h = await trackedTeam({ handle: (_device, channel) => {
+        if (channel === 'maker:list-active') return ok({ sessions: [] });
+        if (channel === 'maker:input:get-projection') return fail('IPC_ERROR', '[NOT_FOUND] Session remote-1 not found');
+      } });
+      try {
+        await h.service.sendToWorker({ callerLeadSessionId: 'lead-1', targetSessionId: 'proxy-1', message: 'A' });
+        h.deps.sendAutoBridgeToLead.mockImplementationOnce(async () => {
+          if (outcome === 'retirement failed') {
+            store.saveWorkerRemoteReport.mockRejectedValueOnce(new Error('storage unavailable'));
+            return { accepted: true };
+          }
+          store.readInputDeliveryReceipts.mockResolvedValueOnce([]);
+          return { accepted: false, reportRejected: outcome === 'refused', deliveryUnknown: outcome === 'unknown' };
+        });
+        const { runtime } = h.workers;
+        await runtime.pollNow();
+        expect(h.deps.sendAutoBridgeToLead).toHaveBeenCalledWith('lead-1', expect.stringContaining('无法确认'),
+          'w-1', undefined, expect.any(String));
+        expect(runtime.hasPendingReport('proxy-1')).toBe(true);
+        expect(h.getWorker().status).toBe('error');
+        await runtime.pollNow();
+        await runtime.pollNow();
+        expect(h.deps.sendAutoBridgeToLead).toHaveBeenCalledTimes(outcome === 'refused' ? 2 : 1);
+        expect(store.saveWorkerRemoteReport).toHaveBeenLastCalledWith('w-1', null);
+        expect(runtime.hasPendingReport('proxy-1')).toBe(false);
+        expect(h.getWorker().status).toBe('error');
+        expect(h.remoteInvoke.mock.calls.filter(([, channel]) => channel === 'maker:input:enqueue')).toHaveLength(1);
+      } finally { h.workers.stop(); }
+    },
+  );
+
   it.each([true, false])('reconciles an automatic handoff without sending twice after retirement fails (visible input: %s)', async (visibleInput) => {
     const report = reportService();
     const h = await trackedTeam({ handle: report.handle });
```

**File**: `apps/desktop/src/main/maker-ipc/orcaRemoteWorkerRuntime.ts` (modified, +30/-9)
```diff
@@ -463,12 +463,16 @@ export function createOrcaRemoteWorkerRuntime(deps: OrcaRemoteWorkerRuntimeDeps)
     senderMessageClientId?: string,
   ) {
     if (!current(state) || state.awaiting !== awaiting) return;
+    const { ref } = state;
+    const pendingIds = awaiting.clientIds;
     state.inTurn = false;
-    if (!(await awaiting.terminalHandler!(turn, {
-      proxySessionId: state.ref.proxySessionId, inputClientIds: [...inputClientIds],
+    const settled = await awaiting.terminalHandler!(turn, {
+      proxySessionId: ref.proxySessionId, inputClientIds: [...inputClientIds],
       ...(messageId ? { messageId } : {}),
       ...(senderMessageClientId ? { senderMessageClientId } : {}),
-    })) || !current(state) || state.awaiting !== awaiting) return;
+    });
+    if (!settled || !current(state) || state.ref !== ref || state.awaiting !== awaiting ||
+        awaiting.clientIds !== pendingIds || state.delivery) return;
     await persist(state, awaiting, messageId ?? undefined);
     deps.onWorkerStateChanged(state.ref.leadSessionId);
   }
@@ -489,8 +493,26 @@ export function createOrcaRemoteWorkerRuntime(deps: OrcaRemoteWorkerRuntimeDeps)
       }
       return;
     }
-    const delivery = await readDelivery(state.ref, clientIds);
-    if (!current(state) || state.awaiting !== awaiting || awaiting.clientIds !== pendingIds) return;
+    const { ref } = state;
+    const isCurrent = () => current(state) && state.ref === ref &&
+      state.awaiting === awaiting && awaiting.clientIds === pendingIds;
+    const readDeliveryOrFinishMissingSession = async () => {
+      try {
+        return await readDelivery(ref, clientIds);
+      } catch (error) {
+        if (!(error instanceof Error) || error.message !== `[NOT_FOUND] Session ${ref.remoteSessionId} not found`) throw error;
+        if (isCurrent() && !state.delivery && !state.reporting) {
+          await finishTurn(state, {
+            status: 'error',
+            finalText: '',
+            diagnostic: `${deps.deviceName(ref.deviceId)} 上的 Worker 任务已不存在，无法确认执行结果。消息没有重新发送。`,
+          }, null, awaiting, clientIds);
+        }
+        return null;
+      }
+    };
+    const delivery = await readDeliveryOrFinishMissingSession();
+    if (!delivery || !isCurrent()) return;
     if (delivery.waitingForTurn) {
       awaiting.historyScan = null;
       awaiting.missingReplyPolls = 0;
@@ -502,7 +524,6 @@ export function createOrcaRemoteWorkerRuntime(deps: OrcaRemoteWorkerRuntimeDeps)
       state.blockedNotice = notice;
       const noticeId = `orca-blocked:${blocked}`;
       const receipt = await deps.readLeadReportReceipt(state.ref.leadSessionId, noticeId);
-      const isCurrent = () => current(state) && state.awaiting === awaiting && awaiting.clientIds === pendingIds;
       if (!isCurrent()) return;
       const message = `运行设备上的订阅账号不可用，派活消息 ${blocked} 仍在 Worker 队首。可在本机打开该 Worker 的任务，重试原消息或撤回它，让后续消息继续。`;
       if (receipt !== 'unknown' || await deps.notifyBlockedInput(state.ref, noticeId, message, isCurrent)) {
@@ -536,9 +557,9 @@ export function createOrcaRemoteWorkerRuntime(deps: OrcaRemoteWorkerRuntimeDeps)
       clientIds.filter((_, index) => states[index] !== 'removed'),
       scan,
     );
-    if (!current(state) || state.awaiting !== awaiting || awaiting.clientIds !== pendingIds) return;
-    const latest = await readDelivery(state.ref, clientIds);
-    if (!current(state) || state.awaiting !== awaiting || awaiting.clientIds !== pendingIds) return;
+    if (!isCurrent()) return;
+    const latest = await readDeliveryOrFinishMissingSession();
+    if (!latest || !isCurrent()) return;
     if (latest.waitingForTurn || latest.states.some((value, index) => value !== states[index])) {
       awaiting.historyScan = null;
       awaiting.missingReplyPolls = 0;
```

---

### Incident Patch 2: `3cd7b22a` (2026-12-16)
**Commit Message**: fix(orca): 修复团队电脑列表刷新时的成员误告警和伙伴名称闪变 (#20776)

* fix(orca): 稳定电脑刷新期间的远端成员告警和伙伴名称

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: DavidShen <[REDACTED_EMAIL]>

* fix(orca): 刷新时避免成员设置重复播报伙伴不可用

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: DavidShen <[REDACTED_EMAIL]>

---------

Signed-off-by: DavidShen <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/renderer/features/cc-agent/WorkerFormFields.tsx` (modified, +3/-2)
```diff
@@ -57,9 +57,10 @@ export interface WorkerMemberFieldProps {
   selectedCompanionKey: string | null;
   selectCompanion: (choice: SelectableCompanion | null) => void;
   wrapCompanionNames?: boolean;
+  companionPending?: boolean;
 }
 
-export function WorkerMemberField({ eligibleCompanions, selectedCompanionKey, selectCompanion, wrapCompanionNames = false }: WorkerMemberFieldProps) {
+export function WorkerMemberField({ eligibleCompanions, selectedCompanionKey, selectCompanion, wrapCompanionNames = false, companionPending }: WorkerMemberFieldProps) {
   const { t } = useTranslation();
   const memberLabelId = useId();
   if (!eligibleCompanions.length && selectedCompanionKey === null) return null;
@@ -130,7 +131,7 @@ export function WorkerMemberField({ eligibleCompanions, selectedCompanionKey, se
           return button;
         })}
       </div>
-      {selectedCompanionKey !== null && !selectedCompanion?.supported && (
+      {selectedCompanionKey !== null && !companionPending && !selectedCompanion?.supported && (
         <p role="status" className="mt-2 text-12 text-[var(--warning-fg)]">{t('orca.teamView.companionUnavailable')}</p>
       )}
       {selectedCompanion && (
```

**File**: `apps/desktop/src/renderer/features/cc-agent/WorkerTeamMemberFields.tsx` (modified, +3/-2)
```diff
@@ -14,6 +14,7 @@ export interface WorkerTeamEditorProps {
   inactive?: boolean;
   singleDevice?: boolean;
   companionChoices?: readonly SelectableCompanion[];
+  companionPending?: boolean;
 }
 
 export type WorkerTeamTaskVoice = Pick<ReturnType<typeof useFieldVoiceInput>, 'getState' | 'stop' | 'cancel'>;
@@ -30,7 +31,7 @@ interface WorkerTeamMemberFieldsProps extends WorkerTeamEditorProps {
 }
 
 export function WorkerTeamMemberFields({
-  member, onChange, voiceRef, settlingVoice, identity, permission, model, moreSettings, feedback, companionLaunchContext, taskPlaceholder, suggestedTask,
+  member, onChange, voiceRef, settlingVoice, identity, companionPending, permission, model, moreSettings, feedback, companionLaunchContext, taskPlaceholder, suggestedTask,
 }: WorkerTeamMemberFieldsProps) {
   const { t } = useTranslation();
   const taskInputRef = useRef<HTMLTextAreaElement>(null);
@@ -52,7 +53,7 @@ export function WorkerTeamMemberFields({
 
   return (
     <div className="grid w-full min-w-0 grid-cols-[minmax(0,1fr)] gap-3">
-      {identity && <WorkerMemberField {...identity} wrapCompanionNames />}
+      {identity && <WorkerMemberField {...identity} companionPending={companionPending} wrapCompanionNames />}
       <div className="min-w-0">
         <WorkerTaskField
           panel
```

**File**: `apps/desktop/src/renderer/features/cc-agent/WorkerTeamView.tsx` (modified, +47/-31)
```diff
@@ -187,17 +187,18 @@ export function WorkerTeamView({
   const showingProgress = Boolean(progress);
   const loadingDevices = !devicesReady && !showingProgress;
   const deviceScope = JSON.stringify([
-    draftMemoryScope?.key ?? lead.name,
+    draftMemoryScope?.key ?? [getDataOwnerGeneration(), lead.name],
     existingMemberHostId ?? lead.computer?.isCurrent ?? true,
   ]);
-  const loadedDevices = useRef<{ scope: string; devices: readonly WorkerTeamDevice[] } | null>(null);
-  const previousDevices = loadedDevices.current?.scope === deviceScope ? loadedDevices.current.devices : undefined;
+  const loadedDevices = useRef<{
+    scope: string;
+    devices: readonly WorkerTeamDevice[];
+    members: WeakMap<WorkerMemberDraft, { companion?: { name: string }; warning?: string }>;
+  } | null>(null);
+  const previous = open && loadingDevices && loadedDevices.current?.scope === deviceScope ? loadedDevices.current : undefined;
+  const previousDevices = previous?.devices;
   const initialDeviceLoading = loadingDevices && previousDevices === undefined;
-  const displayedDevices = loadingDevices ? previousDevices ?? devices : devices;
-  useEffect(() => {
-    if (!open || loadedDevices.current?.scope !== deviceScope) loadedDevices.current = null;
-    if (open && devicesReady && !showingProgress) loadedDevices.current = { scope: deviceScope, devices };
-  }, [open, deviceScope, devicesReady, showingProgress, devices]);
+  const displayedDevices = previousDevices ?? devices;
   const creatingTeam = progress?.running ?? Boolean(activeCreationDeviceIds?.size);
   const creatingDevices = progress?.activeCreationDeviceIds ?? activeCreationDeviceIds;
   const leadName = progress?.leadTitle ?? lead.name;
@@ -218,13 +219,18 @@ export function WorkerTeamView({
   const roleLabel = (role: string) => BUILTIN_WORKER_ROLES.includes(role) ? builtinRoleName(role) : role;
   const deviceById = new Map(devices.map((device) => [device.deviceId, device]));
   const companionByKey = new Map(companions.map((companion) => [companion.key, companion]));
+  const previousMember = (member: WorkerMemberDraft) => {
+    const { executionDeviceId } = member.values;
+    return executionDeviceId && !deviceById.has(executionDeviceId) ? previous?.members.get(member) : undefined;
+  };
   const memberName = ({ values }: WorkerMemberDraft) => {
     const selected = values.selectedBotKey ? companionByKey.get(values.selectedBotKey) : undefined;
     if (values.selectedBotKey) return selected?.name ?? t('orca.teamView.companionUnavailable');
     return values.selectedRole ? roleLabel(values.selectedRole) : values.customRole;
   };
-  const memberIdentities = draft.members.map(({ id, values }) => {
-    const companion = values.selectedBotKey ? companionByKey.get(values.selectedBotKey) : undefined;
+  const memberIdentities = draft.members.map((member) => {
+    const { id, values } = member;
+    const companion = values.selectedBotKey ? companionByKey.get(values.selectedBotKey) ?? previousMember(member)?.companion : undefined;
     return {
       workerId: id,
       role: resolveWorkerDraftRole(values, companion ?? null, builtinRoleName),
@@ -270,27 +276,22 @@ export function WorkerTeamView({
       return { member, companion, ...presentation, ...progress?.memberDisplay?.get(member.id), favoriteIssues: [], valid: true };
     }
     const device = values.executionDeviceId ? deviceById.get(values.executionDeviceId) : undefined;
-    const displayedDevice = device ?? (loadingDevices && previousDevices
-      ? displayedDevices.find(({ deviceId }) => deviceId === values.executionDeviceId) : undefined);
-    const canUseDevice = (option: WorkerTeamDevice | undefined) => {
-      const available = values.executionDeviceId === null || !!(option?.online && option.supported);
-      const companionAvailable = !values.selectedBotKey || (
-        companion?.supported === true && companion.deviceId === values.executionDeviceId
-        && (companion.kind === 'local' || option?.supportsCompanionWorker === true)
-      );
-      return available && companionAvailable;
-    };
+    const deviceAvailable = values.executionDeviceId === null || !!(device?.online && device.supported);
+    const companionAvailable = !values.selectedBotKey || (
+      companion?.supported === true && companion.deviceId === values.executionDeviceId
+      && (companion.kind === 'local' || device?.supportsCompanionWorker === true)
+    );
     const missingRole = !values.selectedBotKey && !memberIdentities[index].role.trim();
     const validDraft = !missingRole && validateMember(values, member.id);
-    const favoriteIssuesFor = (options: readonly WorkerTeamDevice[]) => {
-      const issues = favorites.getIssues(member);
-      if (favorites.available) issues.push(...unavailableFavoriteMemberFields(values, options, companions));
-      if ((favorites.changed || favorites.matched) && !missingRole && !validDraft && !issues.length) issues.push('model');
-      return issues;
-
```

**File**: `apps/desktop/src/renderer/features/cc-agent/__tests__/CreateWorkerPopover.test.tsx` (modified, +70/-0)
```diff
@@ -2440,6 +2440,76 @@ describe('CreateWorkerPopover', () => {
     },
   );
 
+  it('keeps remote member cards stable while the execution directory refreshes and rechecks them on return', async () => {
+    const draftKey = 'refresh-team-devices';
+    setUpNewTaskFavorites(draftKey);
+    const remote = { deviceId: 'mini', name: 'Mini', platform: 'darwin', supported: true, supportsCompanionWorker: true };
+    const linked = { ...remote, online: true, remoteControlEnabled: true, controlEnabled: true };
+    mocks.linkedDevices = [linked];
+    setRemoteBotsSnapshot([{
+      deviceId: remote.deviceId, deviceName: remote.name, id: 'tutor', name: 'Tutor', online: true,
+      avatar: '🎓', avatarColor: '', description: '', preview: '', activityAt: 1, sessionId: 's', followingSessionIds: [],
+    }]);
+    onTestFinished(() => {
+      mocks.linkedDevices = [];
+      setRemoteBotsSnapshot([]);
+    });
+    const online = { devices: [remote] };
+    const pending = Promise.withResolvers<typeof online>();
+    const listExecutionDevices = vi.fn().mockResolvedValueOnce(online).mockReturnValueOnce(pending.promise).mockResolvedValue(online);
+    Object.assign(window.electronAPI.localDb.orcaWorkflows, { listExecutionDevices });
+    const values = { ...createWorkerDraft(false), executionDeviceId: remote.deviceId, model: 'codex/gpt-5.5' };
+    const editDraft = {
+      members: [
+        { id: 'dev', values: { ...values, selectedRole: 'developer' } },
+        { id: 'bot', values: { ...values, selectedBotKey: 'mini:tutor' } },
+      ],
+      pinnedDevices: [], customRoles: [],
+    };
+    const teamEnable = { leadName: 'Lead', newTask: { draftKey }, editDraft, onSubmit: vi.fn() };
+    const planner = () => <CreateWorkerPopover open executionDevicesEnabled projectSelectionEnabled={false}
+      onClose={vi.fn()} onCreate={vi.fn()} teamEnable={teamEnable} />;
+    const view = render(planner());
+    const submit = await screen.findByRole<HTMLButtonElement>('button', { name: 'orca.newTaskTeam.writeToLead' });
+    const canvas = within(screen.getByTestId('worker-team-canvas'));
+    const checkCards = (offline: boolean) => {
+      for (const [id, name] of [
+        ['dev', 'orca.createWorker.templates.developer.name'],
+        ['bot', offline ? 'orca.teamView.companionUnavailable' : 'Tutor'],
+      ]) {
+        const card = canvas.getByRole('button', { name });
+        expect(card.querySelector('.lucide-triangle-alert') !== null).toBe(offline);
+        expect(card.getAttribute('aria-describedby')?.split(' ')).toEqual(
+          offline ? [`${id}-error`, `${id}-permission`] : [`${id}-permission`],
+        );
+        const warning = document.getElementById(`${id}-error`);
+        if (offline) expect(warning?.textContent).toContain('orca.teamView.favorites.fix.executionDevice');
+        else expect(warning).toBeNull();
+      }
+      expect(submit.closest('footer')?.textContent?.includes('orca.teamView.invalidMember')).toBe(offline);
+    };
+    await waitFor(() => expect(submit.disabled).toBe(false));
+    checkCards(false);
+    fireEvent.click(canvas.getByRole('button', { name: 'Tutor' }));
+    const settings = within(screen.getByRole('complementary', { name: 'orca.teamView.memberSettings' }));
+    mocks.linkedDevices = [];
+    view.rerender(planner());
+    await waitFor(() => expect(listExecutionDevices).toHaveBeenCalledTimes(2));
+    expect(submit.disabled).toBe(true);
+    expect(canvas.getByRole('region', { name: remote.name }).textContent).toContain('orca.createWorker.deviceOnline');
+    checkCards(false);
+    expect(settings.getByText('bots.cloud.loadingDevices')).toBeTruthy();
+    expect(settings.queryByText('orca.teamView.companionUnavailable')).toBeNull();
+    await act(async () => pending.resolve({ devices: [] }));
+    checkCards(true);
+    expect(settings.getAllByText('orca.teamView.companionUnavailable').length).toBeGreaterThan(0);
+    expect(submit.disabled).toBe(true);
+    mocks.linkedDevices = [linked];
+    view.rerender(planner());
+    await waitFor(() => expect(submit.disabled).toBe(false));
+    checkCards(false);
+  });
+
   it('keeps an unavailable previous-host companion visible until the member is reconfigured', async () => {
     vi.stubEnv('DEV', true);
     vi.stubEnv('VITE_CINDY_ORCA_TEAM_MODE', '1');
```

**File**: `apps/desktop/src/renderer/features/cc-agent/__tests__/WorkerTeamView.test.tsx` (modified, +23/-0)
```diff
@@ -651,6 +651,29 @@ describe('team planner device layout', () => {
     expect(dialog.queryByRole('button', { name: archiveName })).toBeNull();
   });
 
+  it('keeps real warnings and never reuses a valid card for a different draft during refresh', () => {
+    const remote = { deviceId: 'remote', name: 'Mini', platform: 'darwin', supported: true, online: true } as const;
+    const valid = { id: 'dev', values: { ...createWorkerDraft(false), selectedRole: 'developer', executionDeviceId: remote.deviceId } };
+    const invalid = { id: 'qa', values: { ...valid.values, selectedRole: 'tester', model: 'missing' } };
+    const planner = (ready: boolean, developer = valid) => (
+      <Tooltip.Provider>
+        <WorkerTeamView open onClose={vi.fn()} lead={{ name: 'Lead' }}
+          draft={{ members: [developer, invalid], pinnedDevices: [], customRoles: [] }} onDraftChange={vi.fn()}
+          devicesReady={ready} devices={ready ? [remote] : []} roles={['developer', 'tester']} companions={[]}
+          limits={limitsWithRoom} Editor={Editor} restoreMember={() => createWorkerDraft(false)} changeRole={(values) => values}
+          validateMember={values => ready && values.model !== 'missing'} modelLabel={() => 'Model'} onSubmit={vi.fn()} />
+      </Tooltip.Provider>
+    );
+    const view = render(planner(true));
+    expect(document.getElementById('dev-error')).toBeNull();
+    expect(document.getElementById('qa-error')?.textContent).toBe('orca.teamView.invalidMember');
+    view.rerender(planner(false));
+    expect(document.getElementById('dev-error')).toBeNull();
+    expect(document.getElementById('qa-error')?.textContent).toBe('orca.teamView.invalidMember');
+    view.rerender(planner(false, { ...valid, values: { ...valid.values, model: 'missing' } }));
+    expect(document.getElementById('dev-error')?.textContent).toBe('orca.teamView.invalidMember');
+  });
+
   it('reuses a single-computer layout on remount only for the same team', () => {
     setDataOwnerGeneration(ownerId);
     const open = (team: string, ready: boolean) => {
```

---

### Incident Patch 3: `743a66a3` (2026-12-16)
**Commit Message**: fix(desktop): 让附着客户端的隐私选择写回已核验的业务目录 (#20723)

* fix(desktop): 让附着客户端的隐私选择写回已核验的业务目录

核对撤回时的账号和数据库，重新读取条款、崩溃上传设置与渠道选择。
手动上传同意在写入及替换前复核固定目录身份，拒绝目录双换。

Signed-off-by: Dash <[REDACTED_EMAIL]>
Assisted-by: Cindy (https://cindy.app)

* test(desktop): Windows 上跳过依赖 POSIX 目录调换钩子的 4 条隐私同意用例

这 4 条用例通过 renameSync、writeFile 钩子在发布点调换业务目录，只对
macOS 和 Linux 的 fd 锚定固定目录路径成立。Windows 走原生目录固定分支，
钩子要么不触发，要么被系统挡住重命名，导致 Windows 单测分片失败。
其余 attached 隐私用例在 Windows 上照常运行。Windows 的调换目录防护
仍需在 Windows 原生环境单独验证。

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: Dash <[REDACTED_EMAIL]>

---------

Signed-off-by: Dash <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/__tests__/attachedPrivacyConsentPersistence.test.ts` (added, +1133/-0)
```diff
@@ -0,0 +1,1133 @@
+import { randomUUID } from 'node:crypto';
+import fs from 'node:fs';
+import os from 'node:os';
+import path from 'node:path';
+import Database from 'better-sqlite3';
+import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
+import { AdmissionError } from '@cindy/maker-core/handover-gate';
+import type { DbClient } from '../localDb/client/DbClient.js';
+import { LEGAL_TERMS_VERSION } from '../../shared/legalTermsVersion.js';
+
+const harness = vi.hoisted(() => ({
+  paths: {
+    userData: '',
+    sessionData: '',
+    crashDumps: '',
+  } as Record<string, string>,
+  isPackaged: true,
+  appVersion: '1.4.0',
+  userId: 'user-privacy-1' as string | null,
+  localMode: false,
+  handlers: new Map<string, (event: object, ...args: unknown[]) => unknown>(),
+  broadcasts: [] as Array<{ channel: string; payload: unknown }>,
+  quitHooks: [] as Array<{ name: string; fn: () => unknown; phase?: string }>,
+  authListeners: new Set<() => void>(),
+  logUploadTarget: { project: 'p', logstore: 'l', endpointHost: 'cn-shanghai.log.aliyuncs.com' } as {
+    project: string;
+    logstore: string;
+    endpointHost: string;
+  } | null,
+  sendLogs: vi.fn(),
+  collectLogs: vi.fn(),
+  netFetch: vi.fn(),
+}));
+
+vi.mock('electron', () => ({
+  app: {
+    getPath: (name: string) => harness.paths[name] ?? harness.paths.userData,
+    setPath: (name: string, value: string) => {
+      harness.paths[name] = value;
+      if (name === 'userData') harness.paths.sessionData = value;
+    },
+    get isPackaged() {
+      return harness.isPackaged;
+    },
+    getVersion: () => harness.appVersion,
+    getLocale: () => 'zh-CN',
+  },
+  BrowserWindow: {
+    getAllWindows: () => [
+      {
+        isDestroyed: () => false,
+        webContents: {
+          send: (channel: string, payload: unknown) => {
+            harness.broadcasts.push({ channel, payload });
+          },
+        },
+      },
+    ],
+  },
+  ipcMain: {
+    handle: (channel: string, fn: (event: object, ...args: unknown[]) => unknown) => {
+      harness.handlers.set(channel, fn);
+    },
+  },
+  net: {
+    fetch: (...args: unknown[]) => harness.netFetch(...args),
+    isOnline: () => false,
+  },
+}));
+
+vi.mock('../logger', () => ({
+  createLogger: () => ({ info: vi.fn(), warn: vi.fn(), error: vi.fn(), debug: vi.fn() }),
+  getLogDir: () => path.join(harness.paths.userData, 'logs'),
+}));
+
+vi.mock('../maker-host/logger-adapter.js', () => ({
+  desktopMakerLogger: { child: () => ({ info: vi.fn(), warn: vi.fn(), error: vi.fn(), debug: vi.fn() }) },
+}));
+
+vi.mock('../lifecycle', () => ({
+  isFatalShutdownReason: () => false,
+  onFatalShutdown: vi.fn(),
+  onQuit: (name: string, fn: () => unknown, phase?: string) => {
+    harness.quitHooks.push({ name, fn, phase });
+  },
+}));
+
+vi.mock('../security/trustedAppRenderer.js', () => ({
+  assertTrustedAppRendererEvent: vi.fn(),
+}));
+
+vi.mock('../authManager', () => ({
+  getAccessToken: () => null,
+  getActiveAuthRealm: () => 'cn',
+  getCurrentUserId: () => harness.userId,
+  getDeviceId: () => 'device-privacy-test',
+  getAuthState: () =>
+    harness.userId
+      ? { isAuthenticated: true, user: { id: harness.userId } }
+      : { isAuthenticated: false, user: null },
+  isLocalMode: () => harness.localMode,
+  hasNoPersistedAuthCredentials: () => true,
+  onAuthStateChange: (listener: () => void) => {
+    harness.authListeners.add(listener);
+    return () => {
+      harness.authListeners.delete(listener);
+    };
+  },
+}));
+
+vi.mock('../maker-host/active-catalog.js', () => ({
+  getBaseOfficialCatalog: () => undefined,
+  getMagpieDiscoveredProviderIds: () => new Map(),
+}));
+
+vi.mock('../clientEndpointsService', () => ({
+  getClientEndpointForRealm: () => 'https://fixture.invalid',
+}));
+
+vi.mock('../i18n.desktop.js', () => ({
+  getResolvedMainLocale: () => 'zh-CN',
+}));
+
+vi.mock('../startup-diagnostics', () => ({
+  getPreviousRunReports: () => [],
+}));
+
+vi.mock('../maker-host/outbound-fetch.desktop', () => ({
+  outboundFetch: vi.fn(async () => {
+    throw new Error('unexpected real outbound fetch');
+  }),
+}));
+
+vi.mock('../appSessionState', () => ({
+  activeOwnerScopeKey: () => harness.userId ?? 'anonymous',
+}));
+
+vi.mock('../performance-trace/upload', () => ({
+  submitPerformanceReport: vi.fn(),
+}));
+
+vi.mock('../log-upload/logUploadTarget', () => ({
+  resolveLogUploadTarget: () => harness.logUploadTarget,
+}));
+
+vi.mock('../log-upload/collectRuntime', () => ({
+  collectLogsFromDisk: (...args: unknown[]) => harness.collectLogs(...args),
+}));
+
+vi.mock('../log-upload/logSink', () => ({
+  sendLogs: (...args: unknown[]) => harness.sendLogs(...args),
+}));
+
+vi.mock('../log-upload/structuredDiagnosticsRuntime', () => ({
+  getDesktopStructuredDiagnostics: () => null,
+  initDesktopStructuredDiagnostics: vi.fn(),
+  noteStructuredDiagnosticsAuthSettled: vi.fn(),
+}));
+
+function setElectronPaths(dir: string):
```

**File**: `apps/desktop/src/main/analyticsSettingsService.ts` (modified, +1/-0)
```diff
@@ -93,6 +93,7 @@ function isLegalTermsUpdateRequired(privacyConsentAccepted: boolean): boolean {
   try {
     return readLegalTermsConsentStatus() === 'outdated';
   } catch (err) {
+    if (err instanceof Error && err.name === 'AdmissionError') throw err;
     log.warn('read legal terms consent failed (non-fatal)', err);
     return false;
   }
```

**File**: `apps/desktop/src/main/canaryFlagStore.ts` (modified, +20/-13)
```diff
@@ -2,35 +2,35 @@ import { app } from 'electron';
 import path from 'node:path';
 import fs from 'node:fs';
 
+import { resolveAttachedServiceProfile } from './attachedClientDataCore.js';
+import { recoveryFailure } from './handoverFailureCore.js';
 import { createLogger } from './logger';
+import { atomicWriteFileSync } from './utils/atomicWriteFile.js';
+import { readBoundedFileNoFollowSync } from './utils/readBoundedFile.js';
 
 const log = createLogger('canaryFlagStore');
 
 const FLAG_FILE = 'canary-flag.json';
+const MAX_FLAG_BYTES = 4096;
 
 function getFlagPath(): string {
-  return path.join(app.getPath('userData'), FLAG_FILE);
+  return path.join(resolveAttachedServiceProfile(app.getPath('userData')), FLAG_FILE);
 }
 
 export function read(): boolean {
-  try {
-    const raw = fs.readFileSync(getFlagPath(), 'utf-8');
-    const parsed = JSON.parse(raw) as { canary?: unknown };
-    return parsed.canary === true;
-  } catch {
-    return false;
-  }
+  return readState() === true;
 }
 
 export function readState(): boolean | null {
-  let raw: string;
+  let bytes: Buffer | null;
   try {
-    raw = fs.readFileSync(getFlagPath(), 'utf-8');
+    bytes = readBoundedFileNoFollowSync(getFlagPath(), MAX_FLAG_BYTES);
   } catch (err) {
     return (err as NodeJS.ErrnoException | null)?.code === 'ENOENT' ? false : null;
   }
+  if (bytes === null) return null;
   try {
-    const parsed = JSON.parse(raw) as { canary?: unknown } | null;
+    const parsed = JSON.parse(bytes.toString('utf8')) as { canary?: unknown } | null;
     if (!parsed || typeof parsed !== 'object' || Array.isArray(parsed) || typeof parsed.canary !== 'boolean') return null;
     return parsed.canary === true;
   } catch {
@@ -40,15 +40,22 @@ export function readState(): boolean | null {
 
 export function write(): void {
   try {
-    fs.writeFileSync(getFlagPath(), JSON.stringify({ canary: true }));
+    const file = getFlagPath();
+    atomicWriteFileSync(file, JSON.stringify({ canary: true }), {
+      beforeWrite: () => {
+        if (getFlagPath() !== file) throw recoveryFailure('DIRECTORY');
+      },
+    });
   } catch (err) {
     log.error('write failed:', err);
   }
 }
 
 export function clear(): void {
   try {
-    fs.unlinkSync(getFlagPath());
+    const file = getFlagPath();
+    if (getFlagPath() !== file) throw recoveryFailure('DIRECTORY');
+    fs.unlinkSync(file);
   } catch {
     return;
   }
```

**File**: `apps/desktop/src/main/legal-terms-store.ts` (modified, +26/-8)
```diff
@@ -1,7 +1,8 @@
 import { acceptLegalTerms } from './stage5LocalPreferencesCore.js';
 import { app } from 'electron';
 import path from 'node:path';
-import { resolveBusinessUserDataDir } from './attachedClientDataCore.js';
+import { resolveAttachedServiceProfile } from './attachedClientDataCore.js';
+import { recoveryFailure } from './handoverFailureCore.js';
 
 import { LEGAL_TERMS_VERSION } from '../shared/legalTermsVersion';
 import { desktopMakerLogger } from './maker-host/logger-adapter.js';
@@ -15,8 +16,12 @@ export interface LegalTermsConsent {
 
 const DEFAULTS: LegalTermsConsent = { acceptedVersion: null };
 
+function settingsFilePath(): string {
+  return path.join(resolveAttachedServiceProfile(app.getPath('userData')), 'legal-terms-consent.json');
+}
+
 const store = createOverrideSettingsFile<LegalTermsConsent>({
-  filePath: () => path.join(resolveBusinessUserDataDir(app.getPath('userData')), 'legal-terms-consent.json'),
+  filePath: settingsFilePath,
   defaults: DEFAULTS,
   normalize: (raw) => {
     if (!raw || typeof raw !== 'object') return { ...DEFAULTS };
@@ -34,22 +39,35 @@ const store = createOverrideSettingsFile<LegalTermsConsent>({
 let acceptedThisSession: string | null = null;
 
 export function readLegalTermsConsentStatus(): 'current' | 'outdated' | 'unknown' {
+  settingsFilePath();
   if (acceptedThisSession === LEGAL_TERMS_VERSION) return 'current';
+  store.invalidateIfChanged();
   const { acceptedVersion } = store.read();
   if (store.isUnreadable()) return 'unknown';
   return acceptedVersion === LEGAL_TERMS_VERSION ? 'current' : 'outdated';
 }
 
 export function acceptCurrentLegalTerms(check = () => {}): void {
+  const target = settingsFilePath();
+  const verifyTarget = () => {
+    check();
+    if (settingsFilePath() !== target) throw recoveryFailure('DIRECTORY');
+  };
   acceptLegalTerms(LEGAL_TERMS_VERSION, {
     acceptSession: version => { acceptedThisSession = version; },
-    alreadySaved: () => !store.isUnreadable() && store.read().acceptedVersion === LEGAL_TERMS_VERSION,
-    save: acceptedVersion => store.writePatch({ acceptedVersion }),
+    alreadySaved: () => {
+      store.invalidateIfChanged();
+      return !store.isUnreadable() && store.read().acceptedVersion === LEGAL_TERMS_VERSION;
+    },
+    save: acceptedVersion => store.writePatch({ acceptedVersion }, undefined, verifyTarget),
     saved: () => log.info('legal terms accepted', { version: LEGAL_TERMS_VERSION }),
-    persistFailed: error => log.warn('persist legal terms consent failed; treating as accepted for this session', {
-      error: error instanceof Error ? error.message : String(error),
-    }),
-  }, check);
+    persistFailed: error => {
+      if (error instanceof Error && error.name === 'AdmissionError') throw error;
+      log.warn('persist legal terms consent failed; treating as accepted for this session', {
+        error: error instanceof Error ? error.message : String(error),
+      });
+    },
+  }, verifyTarget);
 }
 
 export const __testing = {
```

**File**: `apps/desktop/src/main/log-upload/index.ts` (modified, +85/-3)
```diff
@@ -25,8 +25,12 @@ import { isFatalShutdownReason, onFatalShutdown, onQuit } from '../lifecycle';
 import { createLogger, getLogDir } from '../logger';
 import { outboundFetch } from '../maker-host/outbound-fetch.desktop';
 import { getPreviousRunReports } from '../startup-diagnostics';
+import { getActiveAttachedClientData, resolveAttachedServiceProfile } from '../attachedClientDataCore.js';
+import { recoveryFailure } from '../handoverFailureCore.js';
 import { assertTrustedAppRendererEvent } from '../security/trustedAppRenderer.js';
 import { throwIpcError } from '../utils/ipcValidate.js';
+import { pinDirectory, replacePinnedSibling } from '../utils/pinnedDirectory.js';
+import { readBoundedFileNoFollowSync } from '../utils/readBoundedFile.js';
 import { collectLogsFromDisk } from './collectRuntime';
 import {
   crashAtFromMarker,
@@ -108,7 +112,7 @@ const markerFs: MarkerFs = {
   writeFileSync: (file, data) => fs.writeFileSync(file, data),
   renameSync: (from, to) => fs.renameSync(from, to),
   unlinkSync: (file) => fs.unlinkSync(file),
-  statMtimeMs: (file) => fs.statSync(file).mtimeMs,
+  statMtimeMs: (file) => Number(fs.statSync(file, { bigint: true }).mtimeMs),
 };
 
 function ensureMarkerStore(): PendingMarkerStore {
@@ -151,8 +155,11 @@ const gateDeps: ConsentGateDeps = {
   },
 };
 
+const MANUAL_CONSENT_FILE = 'manual-log-upload-consent.json';
+const MAX_MANUAL_CONSENT_BYTES = 4096;
+
 function manualConsentPath(): string {
-  return path.join(app.getPath('userData'), 'manual-log-upload-consent.json');
+  return path.join(resolveAttachedServiceProfile(app.getPath('userData')), MANUAL_CONSENT_FILE);
 }
 
 function parseManualConsent(content: string): boolean {
@@ -163,7 +170,9 @@ function parseManualConsent(content: string): boolean {
 
 async function readManualConsent(): Promise<boolean | null> {
   try {
-    return parseManualConsent(await fs.promises.readFile(manualConsentPath(), 'utf8'));
+    const bytes = readBoundedFileNoFollowSync(manualConsentPath(), MAX_MANUAL_CONSENT_BYTES);
+    if (bytes === null) return null;
+    return parseManualConsent(bytes.toString('utf8'));
   } catch (err) {
     return (err as NodeJS.ErrnoException).code === 'ENOENT' ? false : null;
   }
@@ -177,11 +186,82 @@ async function evaluateManualConsent(): Promise<GateVerdict> {
   return consent ? { kind: 'allowed' } : { kind: 'denied', reason: 'no-consent' };
 }
 
+function directoryScopeDigest(dir: string, stat: fs.BigIntStats): string {
+  return crypto
+    .createHash('sha256')
+    .update(JSON.stringify([dir, String(stat.dev), String(stat.ino), String(stat.birthtimeNs)]))
+    .digest('hex');
+}
+
 async function persistManualConsent(version: string): Promise<void> {
   const file = manualConsentPath();
+  const verifyTarget = () => {
+    if (manualConsentPath() !== file) throw recoveryFailure('DIRECTORY');
+  };
+  const layout = getActiveAttachedClientData();
+  if (layout) {
+    const dir = path.dirname(file);
+    const expected = fs.lstatSync(dir, { bigint: true });
+    if (
+      !expected.isDirectory()
+      || expected.isSymbolicLink()
+      || expected.ino === 0n
+      || directoryScopeDigest(dir, expected) !== layout.scope
+    ) {
+      throw recoveryFailure('DIRECTORY');
+    }
+    const pinned = pinDirectory(dir, dir);
+    const destination = path.join(pinned.path, MANUAL_CONSENT_FILE);
+    const temp = `${destination}.${crypto.randomUUID()}.tmp`;
+    const verifyPinnedTarget = () => {
+      verifyTarget();
+      if (
+        !pinned.stat.isDirectory()
+        || pinned.stat.ino === 0n
+        || pinned.stat.dev !== expected.dev
+        || pinned.stat.ino !== expected.ino
+        || directoryScopeDigest(dir, pinned.stat) !== layout.scope
+      ) {
+        throw recoveryFailure('DIRECTORY');
+      }
+      const current = fs.lstatSync(dir, { bigint: true });
+      if (
+        !current.isDirectory()
+        || current.isSymbolicLink()
+        || current.ino === 0n
+        || current.dev !== pinned.stat.dev
+        || current.ino !== pinned.stat.ino
+      ) {
+        throw recoveryFailure('DIRECTORY');
+      }
+    };
+    let tempCreated = false;
+    try {
+      verifyPinnedTarget();
+      await fs.promises.writeFile(temp, JSON.stringify(version), { flag: 'wx', mode: 0o600 });
+      tempCreated = true;
+      const stat = fs.lstatSync(temp, { bigint: true });
+      if (!stat.isFile() || stat.isSymbolicLink() || stat.nlink !== 1n || !stat.ino) {
+        throw recoveryFailure('DIRECTORY');
+      }
+      verifyPinnedTarget();
+      await replacePinnedSibling(temp, destination, stat.ino, false);
+      tempCreated = false;
+    } catch (err) {
+      if (tempCreated) {
+        await fs.promises.rm(temp, { force: true }).catch(() => undefined);
+      }
+      throw err;
+    } finally {
+      pinned.close();
+    }
+    return;
+  }
   const temp = `${file}.${crypto.randomUUID()}.tmp`;
   try {
+    verifyTarget();
     await fs.promises.writeFile(tem
```

**File**: `apps/desktop/src/main/log-upload/logUploadSettingsStore.ts` (modified, +15/-9)
```diff
@@ -1,20 +1,22 @@
 import { validateAdditionalSettingsOverrides } from '../../shared/settingsEditableCatalog.js';
 
 import { app } from 'electron';
-import fs from 'node:fs';
 import path from 'node:path';
+import { resolveAttachedServiceProfile } from '../attachedClientDataCore.js';
 
 import { desktopMakerLogger } from '../maker-host/logger-adapter.js';
 import { createOverrideSettingsFile } from '../maker-host/override-settings-file.js';
 
 import { inspectSettingsFile } from '../maker-host/settings-inspection.js';
+import { readBoundedFileNoFollowSync } from '../utils/readBoundedFile.js';
 import {
   readAutoDiagnosticsDefault,
   resolveEffectiveAutoDiagnostics,
   type AutoDiagnosticsDefault,
 } from './autoDiagnosticsDefault';
 
 const log = desktopMakerLogger.child('log-upload-settings');
+const MAX_SETTINGS_BYTES = 64 * 1024;
 
 export function inspectLogUploadSettings() {
   const result = inspectSettingsFile({ filePath: settingsFilePath, defaults: DEFAULTS, normalize,
@@ -47,7 +49,7 @@ const DEFAULTS: LogUploadSettings = {
 };
 
 function settingsFilePath(): string {
-  return path.join(app.getPath('userData'), 'log-upload-settings.json');
+  return path.join(resolveAttachedServiceProfile(app.getPath('userData')), 'log-upload-settings.json');
 }
 
 function normalize(raw: unknown): LogUploadSettings {
@@ -62,6 +64,8 @@ function normalize(raw: unknown): LogUploadSettings {
 }
 
 const store = createOverrideSettingsFile<LogUploadSettings>({
+  preserveUnreadableFile: 'until-write',
+  maxBytes: MAX_SETTINGS_BYTES,
   validateOverrides: raw => validateAdditionalSettingsOverrides('diagnostics', raw),
   filePath: settingsFilePath,
   defaults: DEFAULTS,
@@ -92,11 +96,10 @@ function classifyProbe(fileContent: string | null): RecordProbe {
 
 function probeSettingsFile(): RecordProbe {
   try {
-    const file = settingsFilePath();
-    if (!fs.existsSync(file)) return 'none';
-    return classifyProbe(fs.readFileSync(file, 'utf-8'));
-  } catch {
-    return 'invalid';
+    const bytes = readBoundedFileNoFollowSync(settingsFilePath(), MAX_SETTINGS_BYTES);
+    return bytes === null ? 'invalid' : classifyProbe(bytes.toString('utf8'));
+  } catch (error) {
+    return (error as NodeJS.ErrnoException).code === 'ENOENT' ? 'none' : 'invalid';
   }
 }
 
@@ -121,13 +124,15 @@ export function isLogUploadSettingsReadable(): boolean {
 
 export function readLogUploadSettings(): LogUploadSettings {
   probeRecordOnce();
+  store.invalidateIfChanged();
   return store.read();
 }
 
 export function isCrashAutoUploadEnabled(
   channelDefault: AutoDiagnosticsDefault | (() => AutoDiagnosticsDefault) = readAutoDiagnosticsDefault,
 ): boolean {
   probeRecordOnce();
+  store.invalidateIfChanged();
   const state = store.readState();
   const customized = state.customizedKeys.includes('crashAutoUploadEnabled');
   if (customized) return state.value.crashAutoUploadEnabled;
@@ -140,20 +145,21 @@ export function isCrashAutoUploadEnabled(
 
 export function isCrashAutoUploadCustomized(): boolean {
   probeRecordOnce();
+  store.invalidateIfChanged();
   return store.readState().customizedKeys.includes('crashAutoUploadEnabled');
 }
 
 export function setCrashAutoUploadEnabled(enabled: boolean): LogUploadSettings {
   probeRecordOnce();
   store.writePatch({ crashAutoUploadEnabled: enabled }, { preserveDefaults: true });
-  recordProbe = 'valid';
+  recordProbe = store.readState().isCustomized ? 'valid' : 'none';
   return store.read();
 }
 
 export function clearCrashAutoUploadOverride(): LogUploadSettings {
   probeRecordOnce();
   store.writePatch({ crashAutoUploadEnabled: DEFAULTS.crashAutoUploadEnabled });
-  recordProbe = 'valid';
+  recordProbe = store.readState().isCustomized ? 'valid' : 'none';
   return store.read();
 }
 
```

**File**: `apps/desktop/src/main/maker-host/override-settings-file.ts` (modified, +28/-11)
```diff
@@ -55,7 +55,7 @@ export interface OverrideSettingsFile<T> {
     options?: OverrideSettingsCommitOptions,
   ): Promise<OverrideSettingsSnapshot<T> & { status: 'ready' }>;
   onChanged(listener: () => void): () => void;
-  writePatch(patch: Partial<T>, options?: OverrideSettingsPatchOptions): void;
+  writePatch(patch: Partial<T>, options?: OverrideSettingsPatchOptions, beforePublish?: () => void): void;
   writePatchAtomic(patch: Partial<T>, options?: { preserveDefaults?: boolean; assertWritable?: () => void }): Promise<void>;
   updateAtomic(
     updater: (current: OverrideSettingsState<T>) => Partial<T> | null,
@@ -303,7 +303,7 @@ export function createOverrideSettingsFile<T>(options: {
         if (commitOptions.beforePublish) await commitOptions.beforePublish();
         checkWritable();
         commitOptions.assertCurrent?.();
-        writeOverrides(overrides, prepared, maxBytes, commitOptions.compactIfOversized);
+        writeOverrides(overrides, prepared, maxBytes, commitOptions.compactIfOversized, checkWritable);
         return receipt;
       },
     );
@@ -364,6 +364,8 @@ export function createOverrideSettingsFile<T>(options: {
       !(Object.keys(nextOverrides).length === 0 && cached?.readStatus === 'readable') &&
       isEqual(nextOverrides, currentOverrides)
     ) {
+      options.assertWritable?.();
+      beforePublish?.();
       return;
     }
     writeOverrides(nextOverrides, undefined, undefined, false, beforePublish);
@@ -395,7 +397,7 @@ export function createOverrideSettingsFile<T>(options: {
         }
         checkWritable();
         refreshLockedState();
-        writePatch(patch, writeOptions, writeOptions?.assertWritable ? checkWritable : undefined);
+        writePatch(patch, writeOptions, checkWritable);
       },
     );
   }
@@ -431,7 +433,7 @@ export function createOverrideSettingsFile<T>(options: {
         const patch = updater(current);
         if (patch === null) return current.value;
         checkWritable();
-        writePatch(patch, writeOptions, writeOptions?.assertWritable ? checkWritable : undefined);
+        writePatch(patch, writeOptions, checkWritable);
         return readState().value;
       },
     );
@@ -456,11 +458,17 @@ export function createOverrideSettingsFile<T>(options: {
     beforePublish?: () => void,
   ): void {
     if (Object.keys(overrides).length === 0) {
-      beforePublish?.();
-      reset();
+      reset(beforePublish);
       return;
     }
     const file = options.filePath();
+    const checkPublish = () => {
+      options.assertWritable?.();
+      beforePublish?.();
+      if (options.filePath() !== file) {
+        throw new Error(`${options.label} settings target path changed before publish`);
+      }
+    };
     const tmp = `${file}.${process.pid}.${randomBytes(8).toString('hex')}.tmp`;
     let serialized = JSON.stringify(overrides, null, 2);
     if (maxBytes !== undefined && Buffer.byteLength(serialized, 'utf-8') > maxBytes) {
@@ -470,19 +478,19 @@ export function createOverrideSettingsFile<T>(options: {
       }
     }
     fs.mkdirSync(pathDirname(file), { recursive: true });
-    beforePublish?.();
+    checkPublish();
     const fd = fs.openSync(tmp, fs.constants.O_WRONLY | fs.constants.O_CREAT | fs.constants.O_EXCL
       | (fs.constants.O_NOFOLLOW ?? 0), 0o600);
     let replaced = false;
     let identity: fs.BigIntStats | undefined;
     try {
       try {
         identity = fs.fstatSync(fd, { bigint: true });
-        beforePublish?.();
+        checkPublish();
         fs.writeFileSync(fd, serialized, 'utf-8');
         fs.fsyncSync(fd);
       } finally { fs.closeSync(fd); }
-      renameSyncWithRetry(tmp, file, true, beforePublish);
+      renameSyncWithRetry(tmp, file, true, checkPublish);
       replaced = true;
     } finally {
       if (!replaced && identity) {
@@ -500,13 +508,22 @@ export function createOverrideSettingsFile<T>(options: {
     notifyChanged();
   }
 
-  function reset(): T {
+  function reset(beforePublish?: () => void): T {
     const file = options.filePath();
+    const checkPublish = () => {
+      options.assertWritable?.();
+      beforePublish?.();
+      if (options.filePath() !== file) {
+        throw new Error(`${options.label} settings target path changed before publish`);
+      }
+    };
+    checkPublish();
     cachedResolvedPath = file;
     cachedScopeKey = options.scopeKey?.();
     lastIdentityCheckAt = Date.now();
     try {
       if (fs.existsSync(file)) {
+        checkPublish();
         fs.unlinkSync(file);
       }
     } catch (err) {
@@ -553,7 +570,7 @@ export function createOverrideSettingsFile<T>(options: {
         }
         checkWritable();
         invalidate();
-        return reset();
+        return reset(checkWritable);
       },
     );
   }
```

**File**: `apps/desktop/src/main/product-token-usage/reporting.ts` (modified, +77/-17)
```diff
@@ -1,9 +1,16 @@
 import { createReportingTasks, sendReportingBatch, type ProductReporter } from './reporterHandoverCore.js';
 import { app, net } from 'electron';
 import { enrollTokenReporting, reportingWindowId, type TokenEnrollment } from './enrollmentCore.js';
-import { clearTokenGrants, deleteTokenReportingWindow, TOKEN_GRANTS_FILE } from './revocationCore.js';
+import {
+  captureProfileDirectory,
+  clearPinnedTokenGrants,
+  clearTokenGrants,
+  deleteTokenReportingWindow,
+  TOKEN_GRANTS_FILE,
+} from './revocationCore.js';
 import { createHash } from 'node:crypto';
 import path from 'node:path';
+import { getActiveAttachedClientData, resolveAttachedServiceProfile } from '../attachedClientDataCore.js';
 import { getActiveAuthRealm, getCurrentUserId, isLocalMode } from '../authManager.js';
 import { isAnalyticsAllowed } from '../analytics-settings-store.js';
 import { getClientEndpointForRealm } from '../clientEndpointsService.js';
@@ -30,7 +37,8 @@ import {
 
 const log = createLogger('product-token-usage');
 const day = (time: number) => new Date(time).toISOString().slice(0, 10);
-const file = () => path.join(app.getPath('userData'), TOKEN_GRANTS_FILE);
+const profileDir = () => resolveAttachedServiceProfile(app.getPath('userData'));
+const file = () => path.join(profileDir(), TOKEN_GRANTS_FILE);
 interface AccountGrant extends Grant {
   startsAt: number;
   choices: Record<string, string[]>;
@@ -65,15 +73,38 @@ export function interruptTokenReporting() {
 export function revokeAllTokenReporting() {
   if (tasks.closed()) throw new Error('Statistics writer retired');
   interruptTokenReporting();
-  const pending = requireRevocation();
+  const dir = profileDir();
   const snapshot = getCurrentDbClientSnapshot();
   if (snapshot && snapshot.userId !== getCurrentUserId()) throw new Error('Statistics account changed');
-  clearTokenGrants(file());
+  const hadCleanup = cleanupRequired !== undefined;
+  const pending = requireRevocation();
+  const verifyScope = () => {
+    if (profileDir() !== dir) throw new Error('Statistics profile changed');
+    if (snapshot !== getCurrentDbClientSnapshot() || identity() !== pending.account) {
+      throw new Error('Statistics account changed');
+    }
+  };
+  const verifyWritable = () => {
+    if (tasks.closed()) throw new Error('Statistics writer retired');
+    verifyScope();
+  };
+  try {
+    if (getActiveAttachedClientData()) {
+      clearPinnedTokenGrants(captureProfileDirectory(dir), verifyWritable);
+    } else {
+      clearTokenGrants(path.join(dir, TOKEN_GRANTS_FILE), verifyWritable);
+    }
+    verifyWritable();
+    if (Object.keys(load(false)).length !== 0) throw new Error('Token reporting grants were not cleared');
+  } catch (error) {
+    if (!hadCleanup && cleanupRequired === pending) cleanupRequired = undefined;
+    throw error;
+  }
   if (!snapshot) { cleanupRequired = undefined; return; }
-  void tasks.run(() => deleteTokenReportingWindow(snapshot.client, () => {
-    if (snapshot !== getCurrentDbClientSnapshot() || identity() !== pending.account) throw new Error('Statistics account changed');
-  })).then(() => { if (pending === cleanupRequired) cleanupRequired = undefined; },
-    () => log.warn('Local first-day window cleanup deferred'));
+  void tasks.run(() => deleteTokenReportingWindow(snapshot.client, verifyScope)).then(
+    () => { if (pending === cleanupRequired) cleanupRequired = undefined; },
+    () => log.warn('Local first-day window cleanup deferred'),
+  );
 }
 let enrollment:
   | {
@@ -88,6 +119,7 @@ async function ensureBaseline() {
   const snapshot = getCurrentDbClientSnapshot();
   if (cleanupRequired || !owner || !isAnalyticsAllowed() || !snapshot || snapshot.userId !== getCurrentUserId())
     return;
+  const dir = profileDir();
   if (load()[owner]?.account?.startsAt) return;
   if (
     enrollment?.owner === owner &&
@@ -97,7 +129,13 @@ async function ensureBaseline() {
     return enrollment.promise;
   const version = revision;
   const check = () => {
-    if (version !== revision || owner !== identity() || snapshot !== getCurrentDbClientSnapshot() || !isAnalyticsAllowed())
+    if (
+      version !== revision ||
+      owner !== identity() ||
+      snapshot !== getCurrentDbClientSnapshot() ||
+      !isAnalyticsAllowed() ||
+      profileDir() !== dir
+    )
       throw new Error('Token reporting permission changed');
   };
   const promise = enrollTokenReporting(snapshot.client, check).then(value => {
@@ -113,10 +151,17 @@ async function ensureBaseline() {
 }
 
 function storeEnrollment(owner: string, value: TokenEnrollment, beforeWrite?: () => void) {
+  const dir = profileDir();
+  const target = path.join(dir, TOKEN_GRANTS_FILE);
+  const verify = () => {
+    beforeWrite?.();
+    if (profileDir() !== dir) throw new Error('Statistics profile changed');
+  };
+  verify();
   const grants = load(false);
   grants[owner] ??= value.legacy;
   grants[owner].account = value.account;
-  atomicWrite
```

#### Recent Merged Pull Requests:
- **PR #20776** (2026-12-16): fix(orca): 修复团队电脑列表刷新时的成员误告警和伙伴名称闪变 (@DavidShenXD)
- **PR #20764** (2026-12-16): feat(mobile): 在 Apple Watch 上派活、查看结论和安全回复 (@FicoHub)
- **PR #20760** (2026-12-16): perf(mobile): 复用已结束的表格与目录格式化器并减少输入重复处理 (@elfcv)
- **PR #20754** (2026-12-16): perf(mobile): 释放离页视频并恢复插件和群聊的可见性处理 (@elfcv)
- **PR #20749** (2026-12-16): fix(mobile): 回收迟到的图片处理结果并减少无效发件箱扫描 (@elfcv)
- **PR #20738** (2026-12-16): fix(desktop): 归档确认显示任务标题 (@fmfsaisai)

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

## X. orca): 远端 Worker 会话消失后结束待回报快轮询

**RULE**:
When implementing operations in `apps/desktop/src/main/maker-ipc/__tests__/orcaRemoteWorkerRuntime.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9bf83f57`: orca): 远端 Worker 会话消失后结束待回报快轮询. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/main/maker-ipc/__tests__/orcaRemoteWorkerRuntime.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  it.each([1, 2])('retires a restored report when projection %i confirms its session is gone', async missingAt => {
    const { runtime, deps, invoke, state } = setup({
      receipts: { a: 'accepted' }, assistant: { id: 'reply-a', content: 'Unverified candidate' },
    });
    runtime.stop();
    const original = invoke.getMockImplementation()!;
    let projections = 0;
    invoke.mockImplementation(async (device, channel, args) => {
      if (channel === 'maker:list-active') return { sessions: [] };
      if (channel === 'maker:input:get-projection' && ++projections === missingAt) {
        throw new Error('[NOT_FOUND] Session remote-1 not found');
      }
      return original(device, channel, args);
    });
    const restored = createOrcaRemoteWorkerRuntime(deps);
    restored.track({ ...ref, pendingReport: { clientIds: ['a'], baselineMessageId: null } });
    const scheduled = vi.mocked(deps.setTimeout).mock.lastCall!;
    expect(scheduled[1]).toBe(2_000);
    scheduled[0]();
    await new Promise<void>(resolve => setImmediate(resolve));
    expect(deps.setTimeout).toHaveBeenLastCalledWith(expect.any(Function), 15_000);
    expect(deps.onTurnEnded).toHaveBeenCalledExactlyOnceW
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9bf83f57` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
