# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: makecindy-cindy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T04:32:20.384Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T04:32:20.384Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from makecindy-cindy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source**: github ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Source Version**: `20b78e2d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T04:32:11.791Z  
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
> **Harvest Timestamp**: 2026-12-09T04:32:11.785Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `makecindy/cindy`
- **Description**: Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11119 stars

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
import { useLocation } from 'react-router-dom';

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
function Location() { const location = useLocation(); return <div data-testid="current-route">{location.pathname}{location.search}</div>; }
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
}, render: () => <WorktreeProvider><ConversationSearchProvider><AppFrame sidebar={<CCAgentSidebarUpper />} sidebarWidth={400}><div>Issue 16627 synthetic fixture</div><Location /></AppFrame></ConversationSearchProvider></WorktreeProvider> });

```

### Core Architecture Module: `apps/desktop/scripts/fixtures/archived-orca-workers/ui-page.mjs`
```
import assert from 'node:assert/strict';

export default {
  name: 'archived-orca-workers',
  entry: './fixture.tsx',
  viewport: { width: 960, height: 600 },
  real: 'Full CCAgentSidebarUpper, session store, project grouping, filters, task rows and resolveSessionRoute navigation',
  notCovered: 'Authentication, host SQLite, model execution, remote devices and the history content view use synthetic host boundaries; no user profile or team is created',
  stubs: {
    'src/renderer/contexts/AuthContext': 'export const useAuth = () => ({ user: { id: "issue16627-fixture" }, dataOwnerGeneration: 1, deviceId: "fixture-local" }); export const useOptionalAuthUser = () => ({id:"issue16627-fixture"}); export const useOptionalAuthDeviceId = () => "fixture-local"; export const useOptionalDataOwnerGeneration = () => 1;',
  },
  cases: {
    default: { about: 'Retained archived root and subdirectory Workers stay visible and open without a Lead; active Workers remain in their team' },
  },
  async check(page, ui) {
    await page.locator('[data-session-id="i16627-normal-child"]').first().waitFor();
    await page.locator('[data-session-id="i16627-worker-child"]').first().waitFor();
    assert.equal(await page.locator('[data-session-id="i16627-live-worker"]').count(), 0);
    const workerRow = page.locator('[data-session-id="i16627-worker-child"]').first();
    const normalRow = page.locator('[data-session-id="i16627-normal-child"]').first();
    assert.equal(await workerRow.getByRole('button', { name: '取消归档', exact: true }).count(), 0);
    assert.equal(await normalRow.getByRole('button', { name: '取消归档', exact: true }).count(), 1);
    await ui.capture('retained-workers');
    await page.locator('[data-session-id="i16627-worker-child"]').first().click();
    await page.getByTestId('current-route').filter({ hasText: '/cc-agent/i16627-worker-child' }).waitFor();
    await ui.capture('worker-opened');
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
- **Issue #16832** (2026-12-08): **[Bug] Removing a local project from sidebar leaves stale selection in New Chat project picker**
  *Symptoms*: ### Summary After removing a local project from Cindy's sidebar, the New Chat composer still defaults to that removed project directory (along with its old alias icon and Git branch), even though the project no longer appears in the project picker dropdown.  ### Environment - OS: Windows 11 - Cindy Desktop  ### Steps to Reproduce 1. Add a local Git repository as a project in Cindy (e.g., `/path/to/my-project`) and optionally set a project alias. 2. Start a conversation under that project so the New Chat composer remembers it as the last selected working directory. 3. Remove the project from Cindy's sidebar (keep the local folder on disk). 4. Click "New Chat".  ### Actual Behavior - The project picker pill above the New Chat composer still displays the removed project name, its old alias icon, and its Git branch (`main`). - Opening the project picker dropdown does **not** list the removed project (consistent with `list_projects`). - Underneath, `project-directories.json` still retains an empty mapping (`"local:/path/to/my-project": []`) and `project-auto-icons.json` continues refreshing the removed directory. - If the user sends a message without noticing, a new session is created under the removed directory, refreshing its recency again.  ### Expected Behavior - When a project is removed from the sidebar, Cindy should check whether the New Chat composer's remembered default directory matches the removed project; if so, reset it to "No folder" (or another valid registered proj

- **Issue #16755** (2026-12-09): **ACP 会话在 Auto-review 审批工具期间发送轮内插话（steer）触发 session/prompt (-32603) 失败**
  *Symptoms*: **提交人**: realyuy **客户端版本**: 0.1.166  ---  ### 问题描述  在使用 ACP 插件引擎（`cindy-antigravity-acp` `0.7.21` / `agy`）且权限模式为 `auto`（Auto-review）的任务中，若 Agent 正在发起工具权限审批（特别是包含多个并行 MCP 工具调用时），用户在审批窗口内发送轮内插话（`delivery: "steer"`），会导致整轮回复直接以 `acp-request-failed` 报错中断（「回复未完成」），该条插话也未被写入底层会话。  ### 复现步骤  1. 使用 `cindy-antigravity-acp`（`agy`）引擎开启任务，权限模式保持 `auto`（Cindy Auto-review）。 2. 触发 Agent 在同一轮内发起需要权限审批的 MCP 工具调用（本次场景为同一规划步并发 2 个 MCP 工具调用）。 3. 在后台 Auto-review 正在审批第 1 个工具调用、尚未返回结果时（此时界面无可见确认弹窗），向运行中的任务发送一条轮内插话（`steer`）。  ### 实际结果  - 约 1–2 秒后，Auto-review 检测到用户指令变化并拒绝了第 1 个工具调用：   `Cindy Auto-review denied this tool call: User instructions changed; retry against the latest authorization.` - 紧接着（几毫秒内）底层引擎推进到第 2 个并行工具调用并被取消，同时 Cindy 向 ACP 发送插话 `session/prompt` 收到 JSON-RPC `-32603` 拒绝，任务本轮直接失败：   ```text   ACP session/prompt failed (-32603): Can't add this prompt to session <session-id>: the running prompt is waiting for a permission or question answer; answer it or send session/cancel, then send this prompt again   reason: acp-request-failed   ``` - 该条 `steer` 消息未落入底层 ACP 会话历史；用户后续作为普通新轮重发同一消息后，会话可正常 `resume` 恢复。  ### 预期结果  在 `auto` 权限模式下，后台 Auto-review 权限等待对用户不可见。用户在 ACP 任务中触发轮内插话（`steer`）时，Cindy 的 ACP 适配层应先等待/处理挂起的权限请求，或在必要时先发送 `session/cancel` 再重发该提示，或在收到 `-32603` 时降级为排队等待，而不是直接以 `acp-request-failed` 中断整轮并丢失该条插话。 --- ## 相关日志  提交客户端本机最近 2 小时的运行日志摘录，不代表已定位故障，也不包含 SSH 远端或手机日志。已按来源和字段白名单过滤并脱敏；不读取对话正文或原始请求响应。 ```text - 2026-12-08T09:41:16.612Z [ERROR] [main/serverApiClient] serverApiFetch.redacted_net
  **Post-Mortem & Fix Analysis**:
  > 该问题已有对应修复 PR（#16924）合入主干，先代为关闭。如在最新版本中仍可复现，欢迎携带当前版本号和复现信息提交新的 Issue（可关联本单）。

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

### Incident Patch 1: `d06c33c9` (2026-12-09)
**Commit Message**: fix(mobile): 修复 iOS SwiftUI Form 越界滚动与 AVAudioEngine 异常闪退 (#16996)

* fix(mobile): 修复 iOS SwiftUI Form 越界滚动与 AVAudioEngine 异常闪退

结合 TestFlight / Xcode Organizer 全量线上崩溃分析，修复两类剩余未解决的 iOS / watchOS 原生闪退：

1. SwiftUI Form 首次滚动越界闪退（UpdateCoalescingCollectionView / _validateScrollingTargetIndexPath:）：
   - 更新 dependency-patches/@[REDACTED_EMAIL]，在 FormView.swift 引入 FormInitialScrollCoordinator，在 onDisappear 与目标变更时取消排队滚动，并在执行前校验可见性、非空 children 与当前目标，通过无动画 Transaction 执行 scrollTo。
   - 在 UnifiedModelPickerView.ios.tsx 中对隐藏、搜索中、查询挂起及筛选重置后的 Form 抑制 initialScrollTargetId，并确保 railPosition 仅绑定当前已渲染的 source ID。

2. AVFAudio / AVAudioEngine Objective-C NSException 闪退（_AVAE_Check / installTapOnBus:）：
   - 在 XdtAudioCapture.m 中为引擎启动、入队播放、播放进度读取、停止播放、提示音播放及停止路径补齐 @try/@catch (NSException *)，并校验 player/cuePlayer 仍附着于当前引擎且音频标记非空。
   - 在 cindy-hold-to-talk 新增 CindyHoldToTalkObjCException 桥接类并启用 DEFINES_MODULE，HoldToTalkSpeech.swift 重启前先 stop、installTap 前先 removeTap，并将全部 AVAudioEngine 调用包入 ObjC 异常保护转为 Swift Error。
   - 在 WatchVoiceAudioEngine.swift 中为排空与停播路径增加 engine.isRunning 与 attachedNodes 守卫，并监听 AVAudioEngineConfigurationChange 进行安全清理。

3. 回归测试与补丁说明：
   - 补充 mobileNativeBoundaryContracts.test.ts、uni

**File**: `apps/mobile/modules/cindy-hold-to-talk/ios/CindyHoldToTalk.podspec` (modified, +5/-1)
```diff
@@ -12,5 +12,9 @@ Pod::Spec.new do |s|
   s.static_framework = true
   s.dependency 'ExpoModulesCore'
   s.frameworks = 'AVFAudio', 'CoreImage', 'Speech'
-  s.source_files = '**/*.swift'
+  s.pod_target_xcconfig = {
+    'DEFINES_MODULE' => 'YES',
+    'SWIFT_COMPILATION_MODE' => 'wholemodule'
+  }
+  s.source_files = '**/*.{h,m,swift}'
 end
```

**File**: `apps/mobile/modules/cindy-hold-to-talk/ios/CindyHoldToTalkObjCException.h` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+#import <Foundation/Foundation.h>
+
+NS_ASSUME_NONNULL_BEGIN
+@interface CindyHoldToTalkObjCException : NSObject
++ (BOOL)tryExecute:(void (NS_NOESCAPE ^)(void))block
+             error:(NSError * _Nullable * _Nullable)error;
+@end
+NS_ASSUME_NONNULL_END
```

**File**: `apps/mobile/modules/cindy-hold-to-talk/ios/CindyHoldToTalkObjCException.m` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+#import "CindyHoldToTalkObjCException.h"
+
+@implementation CindyHoldToTalkObjCException
+
++ (BOOL)tryExecute:(void (NS_NOESCAPE ^)(void))block
+             error:(NSError * _Nullable * _Nullable)error {
+  @try {
+    block();
+    return YES;
+  } @catch (NSException *exception) {
+    if (error != NULL) {
+      NSString *reason = exception.reason.length > 0 ? exception.reason : exception.name;
+      *error = [NSError errorWithDomain:@"CindyHoldToTalkObjCException"
+                                   code:1
+                               userInfo:@{
+                                 NSLocalizedDescriptionKey: reason ?: @"Objective-C exception."
+                               }];
+    }
+    return NO;
+  }
+}
+
+@end
```

**File**: `apps/mobile/modules/cindy-hold-to-talk/ios/HoldToTalkSpeech.swift` (modified, +43/-11)
```diff
@@ -302,6 +302,7 @@ final class HoldToTalkMicrophone: HoldToTalkAudioSource, @unchecked Sendable {
       guard await AVAudioApplication.requestRecordPermission() else { throw HoldToTalkFailure.microphoneDenied }
     default: break
     }
+    stop()
     let session = AVAudioSession.sharedInstance()
     let saved = (category: session.category, mode: session.mode, options: session.categoryOptions)
     do {
@@ -313,22 +314,51 @@ final class HoldToTalkMicrophone: HoldToTalkAudioSource, @unchecked Sendable {
       throw HoldToTalkFailure.microphoneUnavailable
     }
     let engine = AVAudioEngine()
-    let input = engine.inputNode
-    let hardware = input.outputFormat(forBus: 0)
-    guard hardware.sampleRate > 0, hardware.channelCount > 0,
+    var inputNode: AVAudioInputNode?
+    var hardwareFormat: AVAudioFormat?
+    do {
+      try CindyHoldToTalkObjCException.tryExecute {
+        let node = engine.inputNode
+        inputNode = node
+        hardwareFormat = node.outputFormat(forBus: 0)
+      }
+    } catch {
+      Self.log.error("microphone input unavailable: \(error.localizedDescription, privacy: .public)")
+      deactivate(saved)
+      throw HoldToTalkFailure.microphoneUnavailable
+    }
+    guard let input = inputNode,
+          let hardware = hardwareFormat,
+          hardware.sampleRate > 0, hardware.channelCount > 0,
           let converter = HoldToTalkAudioConverter(from: hardware, to: format.format) else {
       deactivate(saved)
       throw HoldToTalkFailure.microphoneUnavailable
     }
     let (stream, continuation) = AsyncStream.makeStream(of: HoldToTalkAudioChunk.self)
-    input.installTap(onBus: 0, bufferSize: Self.tapFrames, format: hardware) { buffer, _ in
-      if let chunk = converter.convert(buffer) { continuation.yield(chunk) }
-    }
-    engine.prepare()
     do {
-      try engine.start()
+      try CindyHoldToTalkObjCException.tryExecute {
+        input.removeTap(onBus: 0)
+        input.installTap(onBus: 0, bufferSize: Self.tapFrames, format: hardware) { buffer, _ in
+          if let chunk = converter.convert(buffer) { continuation.yield(chunk) }
+        }
+        engine.prepare()
+      }
+      var startError: Error?
+      try CindyHoldToTalkObjCException.tryExecute {
+        do {
+          try engine.start()
+        } catch {
+          startError = error
+        }
+      }
+      if let startError {
+        throw startError
+      }
     } catch {
-      input.removeTap(onBus: 0)
+      try? CindyHoldToTalkObjCException.tryExecute {
+        input.removeTap(onBus: 0)
+        engine.stop()
+      }
       deactivate(saved)
       Self.log.error("microphone failed to start: \(error.localizedDescription, privacy: .public)")
       throw HoldToTalkFailure.microphoneUnavailable
@@ -351,8 +381,10 @@ final class HoldToTalkMicrophone: HoldToTalkAudioSource, @unchecked Sendable {
       return (self.engine, self.continuation, self.previous)
     }
     guard let engine else { return }
-    engine.inputNode.removeTap(onBus: 0)
-    engine.stop()
+    try? CindyHoldToTalkObjCException.tryExecute {
+      engine.inputNode.removeTap(onBus: 0)
+      engine.stop()
+    }
     continuation?.finish()
     if let saved { deactivate(saved) }
   }
```

**File**: `apps/mobile/modules/xdt-mobile-realtime-audio/ios/XdtAudioCapture.m` (modified, +168/-116)
```diff
@@ -75,6 +75,15 @@ static void MixCueTone(float *out, NSUInteger totalFrames, double sampleRate,
   }
 }
 
+static NSError *AudioCaptureExceptionError(NSException *exception) {
+  NSString *reason = exception.reason.length > 0 ? exception.reason : exception.name;
+  return [NSError errorWithDomain:@"XdtAudioCapture"
+                             code:4
+                         userInfo:@{
+                           NSLocalizedDescriptionKey: reason ?: @"AVAudioEngine exception."
+                         }];
+}
+
 @implementation XdtAudioCapture {
   AudioRing *_ring;
   AVAudioSinkNode *_sink;
@@ -176,80 +185,80 @@ - (BOOL)startEngineWithSampleRate:(double)sampleRate
                playbackSampleRate:(double)playbackSampleRate
                             error:(NSError **)error {
   [self stop];
-  // A graph whose input unit survived session deactivation can accept start()
-  // yet deliver no frames after a route/configuration change. Create it only
-  // after the caller has activated the current session.
-  _engine = [AVAudioEngine new];
-  AVAudioInputNode *input = _engine.inputNode;
-  _voiceProcessingActive = NO;
-  if (enableVoiceProcessing) {
-    NSError *vpError = nil;
-    if ([input setVoiceProcessingEnabled:YES error:&vpError]) {
-      _voiceProcessingActive = YES;
+  @try {
+    _engine = [AVAudioEngine new];
+    AVAudioInputNode *input = _engine.inputNode;
+    _voiceProcessingActive = NO;
+    if (enableVoiceProcessing) {
+      NSError *vpError = nil;
+      if ([input setVoiceProcessingEnabled:YES error:&vpError]) {
+        _voiceProcessingActive = YES;
+      }
     }
-  }
-  AVAudioFormat *format = [input outputFormatForBus:0];
-  if (format.commonFormat != AVAudioPCMFormatFloat32 || format.sampleRate <= 0 || format.channelCount == 0 ||
-      !isfinite(sampleRate) || sampleRate < 8000 || sampleRate > 192000) {
-    if (error) *error = [NSError errorWithDomain:@"XdtAudioCapture" code:1
-      userInfo:@{NSLocalizedDescriptionKey: @"Microphone did not provide a supported PCM format."}];
-    [self stop];
-    return NO;
-  }
-  atomic_store(&_ring->written, 0);
-  atomic_store(&_ring->read, 0);
-  atomic_store(&_ring->overflow, false);
-  _inputSampleRate = format.sampleRate;
-  _targetRate = sampleRate;
-  _playbackRate = (isfinite(playbackSampleRate) && playbackSampleRate >= 8000 && playbackSampleRate <= 48000)
-    ? playbackSampleRate : 24000.0;
-  _sourceFrames = _outputFrames = 0;
-  _chunkIndex = 0;
-  _pending = [NSMutableData new];
-  _hostAnchor = mach_absolute_time();
-  _wallAnchor = NSDate.date.timeIntervalSince1970 * 1000;
-  _captureMuted = NO;
-  _activePlaybackItemId = nil;
-  _activePlaybackStartMs = 0;
-  _activePlaybackQueuedMs = 0;
-  _lastLevelEmitMs = 0;
-  _playbackGeneration++;
+    AVAudioFormat *format = [input outputFormatForBus:0];
+    if (format.commonFormat != AVAudioPCMFormatFloat32 || format.sampleRate <= 0 || format.channelCount == 0 ||
+        !isfinite(sampleRate) || sampleRate < 8000 || sampleRate > 192000) {
+      if (error) *error = [NSError errorWithDomain:@"XdtAudioCapture" code:1
+        userInfo:@{NSLocalizedDescriptionKey: @"Microphone did not provide a supported PCM format."}];
+      [self stop];
+      return NO;
+    }
+    atomic_store(&_ring->written, 0);
+    atomic_store(&_ring->read, 0);
+    atomic_store(&_ring->overflow, false);
+    _inputSampleRate = format.sampleRate;
+    _targetRate = sampleRate;
+    _playbackRate = (isfinite(playbackSampleRate) && playbackSampleRate >= 8000 && playbackSampleRate <= 48000)
+      ? playbackSampleRate : 24000.0;
+    _sourceFrames = _outputFrames = 0;
+    _chunkIndex = 0;
+    _pending = [NSMutableData new];
+    _hostAnchor = mach_absolute_time();
+    _wallAnchor = NSDate.date.timeIntervalSince1970 * 1000;
+    _captureMuted = NO;
+    _activePlaybackItemId = nil;
+    _activePlaybackStartMs = 0;
+    _activePlaybackQueuedMs = 0;
+    _lastLevelEmitMs = 0;
+    _playbackGeneration++;
 
-  AudioRing *ring = _ring;
-  // No ObjC/Swift calls, allocation, dispatch or locks in this receiver.
-  _sink = [[AVAudioSinkNode alloc] initWithReceiverBlock:^OSStatus(
-    const AudioTimeStamp *time, AVAudioFrameCount frames, const AudioBufferList *data) {
-      return Capture(ring, time, frames, data);
-  }];
-  [_engine attachNode:_sink];
-  [_engine connect:input to:_sink format:format];
+    AudioRing *ring = _ring;
+    _sink = [[AVAudioSinkNode alloc] initWithReceiverBlock:^OSStatus(
+      const AudioTimeStamp *time, AVAudioFrameCount frames, const AudioBufferList *data) {
+        return Capture(ring, time, frames, data);
+    }];
+    [_engine attachNode:_sink];
+    [_engine connect:input to:_sink format:format];
 
-  if (fullDuplex) {
-    // Attach full-duplex streaming speech & cue players on the SAME AVAudioEngine
-    // so hardware VoiceProcessingIO (when active) receives the exact downlink echo reference.
-    _playbackFormat = [[AVAudioFormat alloc] initWithCommonFormat:AVAud
```

**File**: `apps/mobile/modules/xdt-mobile-realtime-audio/ios/XdtMobileRealtimeAudioModule.swift` (modified, +8/-2)
```diff
@@ -82,7 +82,12 @@ public class XdtMobileRealtimeAudioModule: Module {
       return self.sessionStateQueue.sync { () -> Bool in
         guard self.isCapturing else { return false }
         let pcmData = Data(base64Encoded: base64Pcm16) ?? Data()
-        return self.capture.enqueuePlaybackItemId(itemId, pcm16: pcmData, sampleRate: sampleRate, done: done)
+        guard self.capture.enqueuePlaybackItemId(itemId, pcm16: pcmData, sampleRate: sampleRate, done: done) else {
+          self.emitError("Realtime audio playback failed.", playbackFailed: true)
+          self.stopCaptureLocked(deactivateImmediately: true)
+          return false
+        }
+        return true
       }
     }
 
@@ -446,8 +451,9 @@ public class XdtMobileRealtimeAudioModule: Module {
     }
   }
 
-  private func emitError(_ message: String, interruptionOutcome: String? = nil) {
+  private func emitError(_ message: String, interruptionOutcome: String? = nil, playbackFailed: Bool = false) {
     var fields: [String: Any] = ["message": message, "captureId": captureId]
+    if playbackFailed { fields["playbackFailed"] = true }
     if let interruptionOutcome {
       fields["interruptionOutcome"] = interruptionOutcome
       fields["interruptionReason"] = interruptionReason
```

**File**: `apps/mobile/plugins/watch-voice/WatchVoiceAudioEngine.swift` (modified, +28/-3)
```diff
@@ -20,6 +20,7 @@ final class WatchVoiceAudioEngine {
   private var playbackTimer: DispatchSourceTimer?
   private var interruptionObserver: NSObjectProtocol?
   private var routeObserver: NSObjectProtocol?
+  private var configChangeObserver: NSObjectProtocol?
   private var isRunning = false
   private var inputTapInstalled = false
   private var playbackEpoch: UInt64 = 0
@@ -84,7 +85,10 @@ final class WatchVoiceAudioEngine {
   private func stopPlaybackLocked(nextGeneration: UInt32) {
     playbackEpoch &+= 1
     scheduledBuffers = 0
-    player.stop()
+    if engine.attachedNodes.contains(player) {
+      player.stop()
+      player.reset()
+    }
     chunker.setAssistantSpeaking(false)
     jitterBuffer.reset(generation: nextGeneration)
   }
@@ -201,7 +205,12 @@ final class WatchVoiceAudioEngine {
   }
 
   private func drainJitterLocked() {
-    guard isRunning, let format = activePlaybackFormat else { return }
+    guard isRunning,
+          engine.isRunning,
+          engine.attachedNodes.contains(player),
+          let format = activePlaybackFormat else {
+      return
+    }
     while scheduledBuffers < 2, let ready = jitterBuffer.pullNext(allowEmptyEnd: scheduledBuffers == 0) {
       let chunk = ready.chunk
       if !chunk.pcm16.isEmpty {
@@ -228,7 +237,7 @@ final class WatchVoiceAudioEngine {
               self.drainJitterLocked()
             }
           }
-          if !player.isPlaying { player.play() }
+          if engine.isRunning && !player.isPlaying { player.play() }
         }
       } else {
         reportPlaybackLocked(chunk: chunk, playedMs: ready.playedMs, level: ready.level, finished: ready.finished)
@@ -333,6 +342,18 @@ final class WatchVoiceAudioEngine {
       self.queue.async { self.chunker.setRoute(nextRoute) }
       self.onRouteChanged?(nextRoute)
     }
+    configChangeObserver = center.addObserver(
+      forName: .AVAudioEngineConfigurationChange,
+      object: engine,
+      queue: nil
+    ) { [weak self] _ in
+      guard let self else { return }
+      self.queue.async { [weak self] in
+        guard let self, self.isRunning, !self.engine.isRunning else { return }
+        self.stopLocked(preservingInterruption: true)
+        self.onAudioError?(.microphone)
+      }
+    }
   }
 
   private func removeObservers() {
@@ -345,6 +366,10 @@ final class WatchVoiceAudioEngine {
       center.removeObserver(obs)
       routeObserver = nil
     }
+    if let obs = configChangeObserver {
+      center.removeObserver(obs)
+      configChangeObserver = nil
+    }
   }
 }
 #endif
```

**File**: `apps/mobile/src/__tests__/mobileNativeBoundaryContracts.test.ts` (modified, +49/-0)
```diff
@@ -148,6 +148,7 @@ describe('mobile native boundary contracts', () => {
     expect(iosModule).toContain('.allowBluetoothA2DP');
     expect(iosModule).toContain('ownedSessionMode');
     expect(iosModule).toContain('AVAudioEngineConfigurationChange');
+    expect(iosModule).toMatch(/guard self\.capture\.enqueuePlaybackItemId\([^\n]+\) else \{\s*self\.emitError\("Realtime audio playback failed\.", playbackFailed: true\)\s*self\.stopCaptureLocked\(deactivateImmediately: true\)\s*return false/);
     expect(iosModule).toContain('AVAudioSession.InterruptionType.ended');
     expect(iosModule).toContain('.shouldResume');
     expect(iosModule).toContain('chunkIndexBase');
@@ -216,6 +217,54 @@ describe('mobile native boundary contracts', () => {
     const installTapIndex = watchAudio.indexOf('inputNode.installTap(onBus: 0');
     expect(removeTapIndex).toBeGreaterThan(-1);
     expect(installTapIndex).toBeGreaterThan(removeTapIndex);
+    expect(watchAudio).toContain('engine.isRunning,');
+    expect(watchAudio).toContain('engine.attachedNodes.contains(player)');
+    expect(watchAudio).toContain('forName: .AVAudioEngineConfigurationChange');
+
+    const audioCaptureObjC = readFileSync(
+      resolve(process.cwd(), 'modules/xdt-mobile-realtime-audio/ios/XdtAudioCapture.m'),
+      'utf8',
+    );
+    expect(audioCaptureObjC).toContain('AudioCaptureExceptionError(NSException *exception)');
+    expect(audioCaptureObjC).toContain('_player.engine != _engine');
+    expect(audioCaptureObjC).toContain('_cuePlayer.engine != _engine');
+    expect(audioCaptureObjC).toContain('if (!marker) return NO;');
+    expect((audioCaptureObjC.match(/@catch \(NSException \*exception\)/g) ?? []).length).toBeGreaterThanOrEqual(8);
+
+    const holdToTalkSpeech = readFileSync(
+      resolve(process.cwd(), 'modules/cindy-hold-to-talk/ios/HoldToTalkSpeech.swift'),
+      'utf8',
+    );
+    const holdToTalkPodspec = readFileSync(
+      resolve(process.cwd(), 'modules/cindy-hold-to-talk/ios/CindyHoldToTalk.podspec'),
+      'utf8',
+    );
+    const holdToTalkObjCHeader = readFileSync(
+      resolve(process.cwd(), 'modules/cindy-hold-to-talk/ios/CindyHoldToTalkObjCException.h'),
+      'utf8',
+    );
+    const holdToTalkObjCImpl = readFileSync(
+      resolve(process.cwd(), 'modules/cindy-hold-to-talk/ios/CindyHoldToTalkObjCException.m'),
+      'utf8',
+    );
+    expect(holdToTalkPodspec).toContain("s.source_files = '**/*.{h,m,swift}'");
+    expect(holdToTalkPodspec).toContain("'DEFINES_MODULE' => 'YES'");
+    expect(holdToTalkObjCHeader).toContain('+ (BOOL)tryExecute:');
+    expect(holdToTalkObjCImpl).toContain('@catch (NSException *exception)');
+    const holdRemoveTap = holdToTalkSpeech.indexOf('input.removeTap(onBus: 0)');
+    const holdInstallTap = holdToTalkSpeech.indexOf('input.installTap(onBus: 0');
+    expect(holdRemoveTap).toBeGreaterThan(-1);
+    expect(holdInstallTap).toBeGreaterThan(holdRemoveTap);
+    expect(holdToTalkSpeech).toContain('CindyHoldToTalkObjCException.tryExecute');
+
+    const expoUiPatch = readFileSync(
+      resolve(process.cwd(), '../../dependency-patches/@expo__ui@58.0.27.patch'),
+      'utf8',
+    );
+    expect(expoUiPatch).toContain('FormInitialScrollCoordinator');
+    expect(expoUiPatch).toContain('scrollCoordinator.cancel()');
+    expect(expoUiPatch).toContain('!(props?.children ?? []).isEmpty');
+    expect(expoUiPatch).toContain('transaction.animation = nil');
 
     const incomingShare = readFileSync(
       resolve(process.cwd(), 'modules/cindy-incoming-share/ios/CindyIncomingShareModule.swift'),
```

---

### Incident Patch 2: `6ddb8843` (2026-12-09)
**Commit Message**: fix(plugins): 说明社区插件提审失败原因并支持重新检查 (#16595)

fix(plugins): explain community publishing blockers

Assisted-by: Cindy (https://cindy.app)

Signed-off-by: Chris <[REDACTED_EMAIL]>
Co-authored-by: Chris <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/renderer/features/plugin/MyPluginsPage.tsx` (modified, +6/-4)
```diff
@@ -31,7 +31,7 @@ import { useAuth } from '@/contexts/AuthContext';
 import { usePluginReviewUpdates } from '@/contexts/PluginReviewUpdatesContext';
 import { useTeamPublishProgress } from '@/contexts/TeamPublishProgressContext';
 import { AttentionDot } from '@/components/sidebar/AttentionDot';
-import { contributionErrorKey, useContributionPreview } from './lib/useContributionPreview';
+import { contributionBlockerText, contributionErrorKey, useContributionPreview } from './lib/useContributionPreview';
 export { contributionErrorKey } from './lib/useContributionPreview';
 import type {
   PluginContributionsApi,
@@ -776,7 +776,9 @@ export function MyPluginsPage({
   if (updateContext.current.key !== updateKey) updateContext.current = { key: updateKey, token: {} };
   const currentUpdateDraft = useContributionPreview(updateKey,
     canPrepareUpdate ? updateInstanceId : undefined, updateVersion, preparePreview, reader.discard);
-  const updateBlocker = currentUpdateDraft?.prepared?.preflight?.blockers[0];
+  const updatePreflight = currentUpdateDraft?.prepared?.preflight;
+  const updateBlocker = updatePreflight?.blockers[0];
+  const updateBlocked = Boolean(updateBlocker) || updatePreflight?.actions.canSubmit === false;
   const published = publishedContent?.key === publishedKey ? publishedContent : null;
   const listedDetail = plugin?.market.state === 'available' ? published?.value : null;
   const listedVersion = plugin?.market.state === 'available' ? plugin.market.version : null;
@@ -850,8 +852,8 @@ export function MyPluginsPage({
         preparing: canPrepareUpdate && !currentUpdateDraft?.prepared && !currentUpdateDraft?.error,
         versionAlreadySubmitted: updateBlocker?.code === 'VERSION_ALREADY_SUBMITTED',
         error: currentUpdateDraft?.error ?? undefined,
-        blocker: updateBlocker
-          ? t(`${copy}.errors.${updateBlocker.code}`, { defaultValue: t(`${copy}.errors.PRECONDITION_FAILED`) })
+        blocker: updateBlocked
+          ? contributionBlockerText(t, updateBlocker?.code)
           : plugin.publisherKind === 'official' ? undefined : updateUnavailable,
       }}
       published={listedDetail ?? null}
```

**File**: `apps/desktop/src/renderer/features/plugin/PluginPublishDialog.tsx` (modified, +23/-14)
```diff
@@ -12,7 +12,7 @@ import type {
 import type { PersonalPluginSummary } from '../../../shared/pluginAuthor';
 import type { GhostPluginListItem } from './lib/ghostPluginViewModel';
 import { teamLocalBlocker } from './team/teamPluginModel';
-import { contributionErrorKey, useContributionPreview } from './lib/useContributionPreview';
+import { contributionBlockerText, contributionErrorKey, useContributionPreview } from './lib/useContributionPreview';
 import { GhostPluginIcon } from './GhostPluginIcon';
 import { PluginDetailRecordRow } from './PluginDetailRecord';
 
@@ -86,7 +86,7 @@ export function PluginPublishDialog({
     mounted.current = true;
     return () => { mounted.current = false; };
   }, []);
-  const pickerReadKey = JSON.stringify([ownerKey, installedRevision, submissionRevision]);
+  const pickerReadKey = JSON.stringify([ownerKey, installedRevision, submissionRevision, pickerRefresh]);
   const pickerRead = pickerPlugins?.key === pickerReadKey ? pickerPlugins : null;
   const pickerReady = !reader.list || Boolean(pickerRead && !pickerRead.failure);
   const pickerItem = localPlugins.find(item => item.id === pickerSelection);
@@ -107,15 +107,19 @@ export function PluginPublishDialog({
   const selectedVersionRead = versionRead?.key === versionReadKey ? versionRead : null;
   const selectedPickerUnavailable = initialUnavailable ?? (selectedVersionRead?.used ? `${copy}.errors.VERSION_ALREADY_SUBMITTED` : null);
   const versionReady = !reader.releases || !selectedPlugin || Boolean(selectedVersionRead && !selectedVersionRead.used && !selectedVersionRead.failure);
-  const pickerKey = JSON.stringify([pickerReadKey, location.key, pickerSelection, pickerItem?.version, pickerRefresh]);
+  const pickerKey = JSON.stringify([pickerReadKey, location.key, pickerSelection, pickerItem?.version]);
   const pickerContextKey = JSON.stringify([pickerKey, open]);
   const pickerContext = useRef({ key: pickerContextKey, token: {}, open });
   if (pickerContext.current.key !== pickerContextKey)
     pickerContext.current = { key: pickerContextKey, token: {}, open };
   const currentPickerDraft = useContributionPreview(pickerKey,
     publicTarget && pickerReady && versionReady && !selectedPickerUnavailable ? pickerItem?.id : undefined,
     publicTarget ? pickerItem?.version : undefined, onPrepare ?? reader.prepare, reader.discard);
-  const pickerBlocker = currentPickerDraft?.prepared?.preflight?.blockers[0];
+  const preflight = currentPickerDraft?.prepared?.preflight;
+  const pickerBlocker = preflight?.blockers[0];
+  const pickerBlocked = Boolean(pickerBlocker) || preflight?.actions.canSubmit === false;
+  const pickerFailure = pickerRead?.failure ?? selectedVersionRead?.failure ?? currentPickerDraft?.error;
+  const publicReady = pickerReady && !selectedPickerUnavailable && !pickerBlocked && preflight?.actions.canSubmit === true;
 
   useEffect(() => {
     let disposed = false;
@@ -217,7 +221,7 @@ export function PluginPublishDialog({
   }) => (
     <button type="button" key={local.id}
       className="flex w-full min-w-0 items-start gap-3 rounded-lg p-2 text-left transition-colors duration-[var(--motion-fast)] aria-pressed:bg-[var(--surface-chip)] enabled:aria-[pressed=false]:hover:bg-[var(--surface-hover-soft)] enabled:active:bg-[var(--surface-chip)] focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-[var(--focus-ring)] disabled:opacity-60"
-      aria-label={`${local.name} · ${local.version} · ${local.id}`}
+      aria-label={`${local.name} · ${local.version} · ${(publicTarget && local.ghostId) || local.id}`}
       aria-describedby={options.unavailable ? `${pickerStatusId}-${local.id}` : undefined}
       aria-pressed={options.selected}
       disabled={options.disabled}
@@ -226,7 +230,7 @@ export function PluginPublishDialog({
       <span className="min-w-0 flex-1 [overflow-wrap:anywhere]">
         <span className={`block text-14 font-medium leading-[1.4286] ${options.unavailable ? 'text-[var(--confirm-desc)]' : 'text-[var(--confirm-title)]'}`}>{local.name}</span>
         <span className="mt-1 block text-12 leading-[1.3333] text-[var(--confirm-desc)]">
-          <span className="tabular-nums">{local.version}</span> · <code>{local.id}</code>
+          <span className="tabular-nums">{local.version}</span> · <code>{(publicTarget && local.ghostId) || local.id}</code>
         </span>
         {options.unavailable ? <span id={`${pickerStatusId}-${local.id}`} className="mt-1 block text-13 leading-[1.5385] text-[var(--confirm-desc)]">{t(options.unavailable, options.unavailableValues)}</span> : null}
       </span>
@@ -251,11 +255,11 @@ export function PluginPublishDialog({
             if (!pickerContext.current.open) onClosed();
           }}
           onInteractOutside={event => event.preventDefault()}
-          className="modal-panel fixed left-1/2 top-1/2 z-modal flex max-h-[70vh] w-[calc(100vw-32px)] max-w-xl -translate-x-1/2 -translate-y-1/2 flex-col p-6">
+          className="m
```

**File**: `apps/desktop/src/renderer/features/plugin/__tests__/MyPluginsPage.test.tsx` (modified, +27/-0)
```diff
@@ -858,6 +858,33 @@ describe('My Plugins facts', () => {
     expect(api.submit).not.toHaveBeenCalled();
   });
 
+  it('explains a reserved community plugin ID and checks again without submitting', async () => {
+    const api = reader();
+    vi.mocked(api.list).mockResolvedValue({ plugins: [], nextCursor: null, queriedAt: at });
+    const local = {
+      id: 'exact-instance',
+      ghostId: 'cindy-test',
+      name: 'Local Plugin',
+      version: '1.0.0',
+    } as GhostPluginListItem;
+    const prepared = packagePreview(local.id, local.version);
+    prepared.preflight!.actions.canSubmit = false;
+    prepared.preflight!.blockers = [{ code: 'PLUGIN_GHOST_ID_RESERVED', message: 'Reserved' }];
+    vi.mocked(api.prepare).mockResolvedValue(prepared);
+    view(api, false, {}, [local]);
+
+    fireEvent.click(screen.getByRole('button', { name: `${prefix}.publishPlugin` }));
+    const picker = screen.getByRole('dialog');
+    await selectPublishingPlugin('Local Plugin · 1.0.0 · cindy-test');
+    expect(await within(picker).findByText(`${prefix}.errors.PLUGIN_GHOST_ID_RESERVED`)).toBeTruthy();
+    expect(within(picker).queryByText(`${prefix}.confirmPublic`)).toBeNull();
+    expect(within(picker).queryByRole('button', { name: `${prefix}.submitVersion 1.0.0` })).toBeNull();
+
+    fireEvent.click(within(picker).getByRole('button', { name: `${prefix}.refreshSummary` }));
+    await waitFor(() => expect(api.prepare).toHaveBeenCalledTimes(2));
+    expect(api.submit).not.toHaveBeenCalled();
+  });
+
   it('discards a snapshot that arrives after closing and reopening the same selection', async () => {
     const api = reader();
     vi.mocked(api.list).mockResolvedValue({ plugins: [], nextCursor: null, queriedAt: at });
```

**File**: `apps/desktop/src/renderer/features/plugin/lib/useContributionPreview.ts` (modified, +8/-0)
```diff
@@ -1,8 +1,16 @@
 import { useEffect, useRef, useState } from 'react';
 import { extractIpcError } from '@/utils/ipcError';
 import type { PluginContributionsApi, PreparedPluginContribution } from '../../../../shared/pluginContributions';
+import type { TFunction } from 'i18next';
 
 const copy = 'settings.ghosts.contribution';
+
+export function contributionBlockerText(t: TFunction, code?: string): string {
+  const fallback = t(`${copy}.errors.PRECONDITION_FAILED`);
+  if (!code || !/^[A-Z][A-Z0-9_]{0,79}$/.test(code)) return fallback;
+  return t(`${copy}.errors.${code}`, { defaultValue: `${fallback} ${t(`${copy}.technicalDetails`)} · ${code}` });
+}
+
 export function contributionErrorKey(error: unknown): string {
   const code = extractIpcError(error)?.code;
   if (code === 'OFFICIAL_PLUGIN_GITHUB_REQUIRED') return `${copy}.unavailable.officialGithubRequired`;
```

**File**: `apps/desktop/src/renderer/i18n/locales/de/common.json` (modified, +5/-2)
```diff
@@ -11035,6 +11035,9 @@
           "CONTRIBUTION_REVISION_STALE": "Die Zielversion hat sich geändert. Aktualisiere die Ansicht, prüfe die Version und bereite sie dann ausdrücklich erneut vor.",
           "RELEASE_VERSION_CONFLICT": "Diese Version kann ihren bestehenden Laufzeitinhalt nicht ersetzen. Aktualisiere die Plugin-Version vor dem Einreichen.",
           "PLUGIN_GHOST_ID_CONFLICT": "Diese Plugin-Kennung wird bereits verwendet. Wähle für ein neues Plugin eine andere Kennung oder melde dich mit dem ursprünglichen Veröffentlichungskonto an, um das bestehende Plugin zu aktualisieren.",
+          "PLUGIN_GHOST_ID_RESERVED": "Diese Plugin-ID ist reserviert. Verwende in ghost.json eine ID ohne das Präfix cindy- und installiere das aktualisierte Paket erneut.",
+          "PUBLISH_GHOST_ID_INVALID": "Eine neue Plugin-ID muss mit einem Buchstaben beginnen. Ändere die ID in ghost.json und installiere das aktualisierte Paket erneut.",
+          "PLUGIN_AUTHOR_UNVERIFIED": "Die Autorenschaft des Plugins wurde noch nicht bestätigt. Wende dich vor dem Einreichen an die Administration.",
           "CONTRIBUTION_OPERATION_NOT_FOUND": "Dieses Konto kann diese Einreichung nicht anzeigen.",
           "PRECONDITION_FAILED": "Dieses Plugin kann derzeit nicht zur Prüfung eingereicht werden.",
           "PERSONAL_CONTEXT_REQUIRED": "Melde dich an, um Plugins zu verwalten, die du beim öffentlichen Marktplatz einreichst.",
@@ -11079,7 +11082,7 @@
         "releaseSha": "SHA-256 des Release-Pakets",
         "uploadedSha": "SHA-256 des hochgeladenen Pakets",
         "publishPlugin": "Plugin veröffentlichen",
-        "chooseLocal": "Wähle ein lokal installiertes Plugin, das du entwickelt hast, prüfe seine Version und reiche es zur Prüfung ein.",
+        "chooseLocal": "Wähle ein selbst entwickeltes Plugin auf diesem Gerät, prüfe die Version und reiche es zur Community-Prüfung ein.",
         "noLocalPlugins": "Noch keine Plugins installiert. Installiere und nutze zuerst ein Plugin, das du entwickelt hast.",
         "noPublishablePlugins": "Keine installierten Plugins zur Veröffentlichung verfügbar. Installiere und nutze ein Plugin, das du entwickelt hast, und prüfe dann in den Details seine Installationsidentität und die Freigabe der Berechtigungen.",
         "unavailable": {
@@ -11112,7 +11115,7 @@
         "loadMoreVersions": "Weitere Versionen laden",
         "notSubmitted": "Nicht zur Prüfung eingereicht",
         "publishingVersion": "Version zur Prüfung · {{version}}",
-        "refreshSummary": "Veröffentlichungsübersicht aktualisieren",
+        "refreshSummary": "Erneut prüfen",
         "versionConsumedHint": "Sobald eine Einreichung zur Prüfung angenommen wurde, kann ihre Versionsnummer nicht erneut verwendet werden, auch nicht nach Abbruch oder Ablehnung.",
         "cancelReview": "Diese Prüfung abbrechen",
         "cancelReviewTitle": "Prüfung von {{name}} {{version}} abbrechen?",
```

**File**: `apps/desktop/src/renderer/i18n/locales/en/common.json` (modified, +5/-2)
```diff
@@ -11034,6 +11034,9 @@
           "CONTRIBUTION_REVISION_STALE": "The target version changed. Refresh and review it, then prepare again explicitly.",
           "RELEASE_VERSION_CONFLICT": "This version cannot replace its existing runtime content. Update the plugin version before submitting.",
           "PLUGIN_GHOST_ID_CONFLICT": "This plugin identifier is already in use. Choose a different identifier for a new plugin, or sign in with the original publishing account to update the existing plugin.",
+          "PLUGIN_GHOST_ID_RESERVED": "This plugin ID is reserved. Choose an ID without the cindy- prefix in ghost.json, then reinstall the plugin from your updated package.",
+          "PUBLISH_GHOST_ID_INVALID": "A new plugin ID must start with a letter. Update the ID in ghost.json and reinstall the plugin from your updated package.",
+          "PLUGIN_AUTHOR_UNVERIFIED": "The plugin’s author has not been verified. Contact an administrator before submitting.",
           "CONTRIBUTION_OPERATION_NOT_FOUND": "This account cannot view this submission.",
           "PRECONDITION_FAILED": "This plugin cannot currently be submitted for review.",
           "PERSONAL_CONTEXT_REQUIRED": "Sign in to manage plugins you submit to the public marketplace.",
@@ -11078,7 +11081,7 @@
         "releaseSha": "Release package SHA-256",
         "uploadedSha": "Uploaded package SHA-256",
         "publishPlugin": "Publish Plugin",
-        "chooseLocal": "Choose a local plugin you developed, check its version, and submit it for review.",
+        "chooseLocal": "Choose a plugin you developed on this device, check its version, then submit it for community review.",
         "noLocalPlugins": "No installed plugins yet. Install and use a plugin you developed first.",
         "noPublishablePlugins": "No installed plugins are available to publish. Install and use a plugin you developed, then check its installation identity and permission approval in the details.",
         "unavailable": {
@@ -11111,7 +11114,7 @@
         "loadMoreVersions": "Load more versions",
         "notSubmitted": "Not submitted for review",
         "publishingVersion": "Version for Review · {{version}}",
-        "refreshSummary": "Refresh publishing summary",
+        "refreshSummary": "Check again",
         "versionConsumedHint": "Once a submission is accepted for review, its version number cannot be reused, even after cancellation or rejection.",
         "cancelReview": "Cancel this review",
         "cancelReviewTitle": "Cancel review of {{name}} {{version}}?",
```

**File**: `apps/desktop/src/renderer/i18n/locales/es/common.json` (modified, +5/-2)
```diff
@@ -11137,6 +11137,9 @@
           "CONTRIBUTION_REVISION_STALE": "La versión de destino cambió. Actualiza y revísala; luego vuelve a prepararla de forma explícita.",
           "RELEASE_VERSION_CONFLICT": "Esta versión no puede reemplazar su contenido de ejecución existente. Actualiza la versión del complemento antes de enviarlo.",
           "PLUGIN_GHOST_ID_CONFLICT": "Este identificador de complemento ya está en uso. Elige otro identificador para un complemento nuevo o inicia sesión con la cuenta de publicación original para actualizar el complemento existente.",
+          "PLUGIN_GHOST_ID_RESERVED": "Este ID está reservado. Usa un ID sin el prefijo cindy- en ghost.json y vuelve a instalar el paquete actualizado.",
+          "PUBLISH_GHOST_ID_INVALID": "El ID de un plugin nuevo debe empezar por una letra. Cambia el ID en ghost.json y vuelve a instalar el paquete actualizado.",
+          "PLUGIN_AUTHOR_UNVERIFIED": "La autoría del plugin aún no se ha verificado. Contacta con un administrador antes de enviarlo.",
           "CONTRIBUTION_OPERATION_NOT_FOUND": "Esta cuenta no puede ver este envío.",
           "PRECONDITION_FAILED": "Este complemento no se puede enviar a revisión en este momento.",
           "PERSONAL_CONTEXT_REQUIRED": "Inicia sesión para administrar los complementos que envíes al mercado público.",
@@ -11181,7 +11184,7 @@
         "releaseSha": "SHA-256 del paquete de lanzamiento",
         "uploadedSha": "SHA-256 del paquete cargado",
         "publishPlugin": "Publicar complemento",
-        "chooseLocal": "Elige un complemento local que hayas desarrollado, revisa su versión y envíalo a revisión.",
+        "chooseLocal": "Elige un plugin que hayas desarrollado en este dispositivo, revisa la versión y envíalo a revisión de la comunidad.",
         "noLocalPlugins": "Aún no hay complementos instalados. Primero instala y usa un complemento que hayas desarrollado.",
         "noPublishablePlugins": "No hay complementos instalados disponibles para publicar. Instala y usa un complemento que hayas desarrollado y luego revisa su identidad de instalación y la aprobación de permisos en los detalles.",
         "unavailable": {
@@ -11214,7 +11217,7 @@
         "loadMoreVersions": "Cargar más versiones",
         "notSubmitted": "No se envió a revisión",
         "publishingVersion": "Versión para revisión · {{version}}",
-        "refreshSummary": "Actualizar resumen de publicación",
+        "refreshSummary": "Volver a comprobar",
         "versionConsumedHint": "Una vez que se acepta un envío para revisión, su número de versión no se puede reutilizar, incluso después de una cancelación o un rechazo.",
         "cancelReview": "Cancelar esta revisión",
         "cancelReviewTitle": "¿Cancelar la revisión de {{name}} {{version}}?",
```

**File**: `apps/desktop/src/renderer/i18n/locales/fr/common.json` (modified, +5/-2)
```diff
@@ -11137,6 +11137,9 @@
           "CONTRIBUTION_REVISION_STALE": "La version cible a changé. Actualisez et vérifiez-la, puis relancez explicitement la préparation.",
           "RELEASE_VERSION_CONFLICT": "Cette version ne peut pas remplacer son contenu d'exécution existant. Changez la version du plugin avant de le soumettre.",
           "PLUGIN_GHOST_ID_CONFLICT": "Cet identifiant de plugin est déjà utilisé. Choisissez un autre identifiant pour un nouveau plugin, ou connectez-vous avec le compte de publication d'origine pour mettre à jour le plugin existant.",
+          "PLUGIN_GHOST_ID_RESERVED": "Cet identifiant est réservé. Utilisez un identifiant sans le préfixe cindy- dans ghost.json, puis réinstallez le paquet mis à jour.",
+          "PUBLISH_GHOST_ID_INVALID": "Un nouvel identifiant de plugin doit commencer par une lettre. Modifiez-le dans ghost.json, puis réinstallez le paquet mis à jour.",
+          "PLUGIN_AUTHOR_UNVERIFIED": "L’auteur du plugin n’a pas encore été vérifié. Contactez un administrateur avant de soumettre le plugin.",
           "CONTRIBUTION_OPERATION_NOT_FOUND": "Ce compte ne peut pas voir cette soumission.",
           "PRECONDITION_FAILED": "Ce plugin ne peut pas être soumis pour revue pour le moment.",
           "PERSONAL_CONTEXT_REQUIRED": "Connectez-vous pour gérer les plugins que vous soumettez au marketplace public.",
@@ -11181,7 +11184,7 @@
         "releaseSha": "SHA-256 du paquet de version",
         "uploadedSha": "SHA-256 du paquet envoyé",
         "publishPlugin": "Publier un plugin",
-        "chooseLocal": "Choisissez un plugin local que vous avez développé, vérifiez sa version et soumettez-le pour revue.",
+        "chooseLocal": "Choisissez un plugin développé sur cet appareil, vérifiez sa version et soumettez-le à l’examen de la communauté.",
         "noLocalPlugins": "Aucun plugin installé pour l'instant. Installez et utilisez d'abord un plugin que vous avez développé.",
         "noPublishablePlugins": "Aucun plugin installé n'est publiable. Installez et utilisez un plugin que vous avez développé, puis vérifiez son identité d'installation et l'approbation de ses autorisations dans les détails.",
         "unavailable": {
@@ -11214,7 +11217,7 @@
         "loadMoreVersions": "Charger plus de versions",
         "notSubmitted": "Non soumis pour revue",
         "publishingVersion": "Version soumise à la revue · {{version}}",
-        "refreshSummary": "Actualiser le récapitulatif de publication",
+        "refreshSummary": "Vérifier à nouveau",
         "versionConsumedHint": "Une fois une soumission acceptée pour revue, son numéro de version ne peut plus être réutilisé, même après annulation ou refus.",
         "cancelReview": "Annuler cette revue",
         "cancelReviewTitle": "Annuler la revue de {{name}} {{version}} ?",
```

---

### Incident Patch 3: `044626df` (2026-12-09)
**Commit Message**: fix: 明确 send_to_session 与 get_task_digest 找不到任务时的提示 (#16964)

* fix: clarify task lookup failures without changing delivery semantics

Assisted-by: OpenAI Codex
Signed-off-by: fmfsaisai <[REDACTED_EMAIL]>

* fix: separate and clarify task lookup hints

Assisted-by: OpenAI Codex
Signed-off-by: fmfsaisai <[REDACTED_EMAIL]>

---------

Signed-off-by: fmfsaisai <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/mcp-integrations/__tests__/taskDigestHost.test.ts` (modified, +43/-3)
```diff
@@ -1,7 +1,7 @@
 import { beforeEach, describe, expect, it, vi } from 'vitest';
-const state = vi.hoisted(() => ({ rows: [] as unknown[], stored: vi.fn() }));
+const state = vi.hoisted(() => ({ rows: [] as unknown[], stored: vi.fn(), dbError: null as Error | null }));
 vi.mock('../../localDb/client/current.js', () => ({ getDbClient: () => ({ drizzle: {
-  select: () => ({ from: () => ({ where: () => ({ limit: async () => state.rows }) }) }),
+  select: () => ({ from: () => ({ where: () => ({ limit: async () => { if (state.dbError) throw state.dbError; return state.rows; } }) }) }),
 } }) }));
 vi.mock('../../localDb/schema.js', () => ({ sessions: {}, botProfileVersions: {}, botSessionLinks: {} }));
 vi.mock('../../maker-host/active-catalog.js', () => ({ getActiveCatalog: () => null }));
@@ -38,7 +38,47 @@ function setup(phase = 'error', errorStatus: number | null = 502) {
   const deps = createDesktopTaskDigestDeps(host);
   return { host, deps, read: createTaskDigestReader(deps) };
 }
-beforeEach(() => { state.rows = [{ ...row }]; state.stored.mockReset().mockResolvedValue(null); });
+beforeEach(() => { state.rows = [{ ...row }]; state.dbError = null; state.stored.mockReset().mockResolvedValue(null); });
+
+describe('desktop task digest lookup failures', () => {
+  it('distinguishes missing and deleted rows without masking read errors or crossing history scope', async () => {
+    const { deps, host } = setup();
+    const registry = new XdtHelperToolRegistry();
+    const unexpectedHistoryRead = async () => { throw new Error('Unexpected history read'); };
+    registerGetTaskDigestTool(registry, {
+      history: {
+        listWorkdirs: unexpectedHistoryRead, listSessions: unexpectedHistoryRead,
+        getMessages: unexpectedHistoryRead, searchChatHistory: unexpectedHistoryRead,
+        taskDigest: createTaskDigestReader(deps),
+        resolveSessionScope: async () => ({ ok: true, sessionIds: ['missing', 'gone', 'fixture-device::missing', 'fixture-device::offline'] }),
+      },
+      getSessionContext: () => ({ sessionId: 'fixture-caller', agentKind: 'codex', workingDir: '/synthetic' }),
+    });
+    const call = async (session_id: string) => {
+      const response = await registry.call('get_task_digest', { session_id });
+      expect(response.isError).toBe(true);
+      const block = response.content[0];
+      if (block.type !== 'text') throw new Error('Expected digest JSON');
+      return JSON.parse(block.text);
+    };
+    state.rows = [];
+    expect(await call('missing')).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: { hint: '没有找到这件任务，请先核对任务 ID。' } });
+    state.rows = [{ ...row, status: 'deleted' }];
+    expect(await call('gone')).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: { hint: '这件任务已删除。' } });
+    state.dbError = new Error('database not ready');
+    await expect(registry.call('get_task_digest', { session_id: 'missing' })).rejects.toBe(state.dbError);
+    expect(await call('denied')).toEqual({ ok: false, errorCode: 'HISTORY_SCOPE_DENIED', data: {
+      hint: '这件任务不在你可读取的范围内。', denied_session_ids: ['denied'],
+    } });
+    vi.mocked(host.invokeRemote).mockResolvedValueOnce({ ok: true, result: null });
+    expect(await call('fixture-device::missing')).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: { hint: '那台电脑上没有这件任务' } });
+    vi.mocked(host.invokeRemote).mockRejectedValueOnce(new Error('DEVICE_OFFLINE'));
+    expect(await call('fixture-device::offline')).toEqual({ ok: false, errorCode: 'REMOTE_UNAVAILABLE', data: {
+      hint: '读不到那台电脑上的任务(可能离线或未允许远程控制):DEVICE_OFFLINE',
+    } });
+    expect(host.getSessionRuntime).not.toHaveBeenCalled();
+  });
+});
 
 describe('desktop task digest route identity', () => {
   it.each([
```

**File**: `apps/desktop/src/main/mcp-integrations/taskDigest.ts` (modified, +2/-1)
```diff
@@ -247,7 +247,8 @@ export function createTaskDigestReader(deps: TaskDigestDeps) {
     }
 
     const facts = await deps.local.readSession(key);
-    if (!facts || facts.status === 'deleted') return { ok: false, errorCode: 'NOT_FOUND', message: '找不到这件任务,它可能已被删除' };
+    if (!facts) return { ok: false, errorCode: 'NOT_FOUND', message: '没有找到这件任务，请先核对任务 ID。' };
+    if (facts.status === 'deleted') return { ok: false, errorCode: 'NOT_FOUND', message: '这件任务已删除。' };
     const [activity, exchange, prStatus, queuedCount] = await Promise.all([
       settle(() => deps.local.readActivity(key), null),
       settle(() => deps.local.readLastExchange(key), { lastUserAsk: null, lastAssistantLine: null }),
```

**File**: `apps/host/src/agent/companion-queue-block.integration.test.mjs` (modified, +9/-1)
```diff
@@ -19,6 +19,7 @@ async function until(check, message) {
 test('two public deliveries to a Codex companion retain their IDs through a pre-admission refusal', t =>
   exerciseHostCompanion(t, async ({ canonical, botId, assembly, maker, input, client }) => {
     const caller = 'fixture-sender';
+    const missing = '11111111-1111-4111-8111-111111111111';
     const row = await client.queryOne('SELECT title, model, agent_kind AS agentKind FROM sessions WHERE id = ?', [canonical]);
     assert.equal(row.agentKind, 'codex');
     const profile = { agentKind: row.agentKind, model: row.model, providerId: null, effort: null, fastMode: false };
@@ -39,7 +40,7 @@ test('two public deliveries to a Codex companion retain their IDs through a pre-
     });
     const sendToSession = createHostGroupTaskTool({
       activeInput: () => undefined, provenance: () => undefined, handoff: () => handoff,
-      isTaskCardOpener: (sender, target) => sender === caller && target === canonical,
+      isTaskCardOpener: (sender, target) => sender === caller && (target === canonical || target === missing),
       deviceId: () => 'fixture-host', readSource: async () => ({ title: 'Fixture sender' }),
     });
     const taskDigest = createTaskDigestReader({
@@ -61,6 +62,13 @@ test('two public deliveries to a Codex companion retain their IDs through a pre-
       assert.equal(result.ok, true, JSON.stringify(result));
       return result;
     };
+    const absent = await server.hostTools.call('send_to_session', { target_session_id: missing, message: 'Check missing task' });
+    assert.equal(absent.isError, true);
+    assert.deepEqual(JSON.parse(absent.content[0].text), {
+      ok: false, errorCode: 'NOT_FOUND', data: {
+        hint: 'Session does not exist\nBare task IDs and local:: IDs are resolved by the Cindy host handling this call. The message was not sent.',
+      },
+    });
     const coordinator = input.orcaCoordinator();
     const ids = [];
     coordinator.setExecutionPaused(canonical, true);
```

**File**: `packages/lizi-mcps/src/__tests__/sendToSessionTool.test.ts` (modified, +74/-13)
```diff
@@ -81,6 +81,10 @@ describe('send_to_session tool', () => {
     expect(parse(await registry.call('send_to_session', { target_session_id: receipt.task_link, device: 'owner', message: 'x' }))).toMatchObject({ errorCode: 'INVALID_ARGS' });
     sendToSharedTask.mockResolvedValueOnce({ ok: false, errorCode: 'DELIVERY_UNKNOWN', message: 'Reconcile first', task_link: receipt.task_link, delivery_id: 'delivery' });
     expect(parse(await registry.call('send_to_session', { target_session_id: receipt.task_link, message: 'x' }))).toMatchObject({ errorCode: 'DELIVERY_UNKNOWN', data: { target_session_id: receipt.task_link, delivery_id: 'delivery' } });
+    sendToSharedTask.mockResolvedValueOnce({ ok: false, errorCode: 'NOT_FOUND', message: 'Not permitted', task_link: receipt.task_link });
+    const denied = await registry.call('send_to_session', { target_session_id: receipt.task_link, message: 'x' });
+    expect(denied.isError).toBe(true);
+    expect(parse(denied)).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: { hint: 'Not permitted', task_link: receipt.task_link, target_session_id: receipt.task_link } });
   });
 
   it('tells the agent when replies cannot come back and when a send to an older computer did not go out', async () => {
@@ -726,17 +730,49 @@ describe('send_to_session tool', () => {
     expect(parse(res)).toMatchObject({ ok: false, errorCode: 'LEAD_NOT_SUPPORTED' });
   });
 
-  it('host 错误码透传 (NOT_FOUND / ARCHIVED / BUSY), isError=true', async () => {
-    for (const errorCode of ['NOT_FOUND', 'ARCHIVED', 'BUSY'] as const) {
-      const { registry } = setup({
-        result: { ok: false, errorCode, message: `msg:${errorCode}` },
-      });
-      const res = await registry.call('send_to_session', {
-        target_session_id: UUID,
-        message: 'x',
-      });
-      expect(res.isError).toBe(true);
-      expect(parse(res)).toMatchObject({ ok: false, errorCode });
+  it('only adds the host clarification to a definite local jump NOT_FOUND', async () => {
+    const hint = 'Session does not exist';
+    const s = setup({ result: { ok: false, errorCode: 'NOT_FOUND', message: hint } });
+    for (const target_session_id of [UUID, `local::${UUID}`]) {
+      const response = await s.registry.call('send_to_session', { target_session_id, message: 'x' });
+      expect(response.isError).toBe(true);
+      expect(parse(response)).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: {
+        hint: hint + '\nBare task IDs and local:: IDs are resolved by the Cindy host handling this call. The message was not sent.',
+      } });
+      expect(s.sendToSession).toHaveBeenLastCalledWith(expect.objectContaining({ targetSessionId: UUID }));
+    }
+    for (const args of [{}, { device: 'remote' }]) {
+      const response = await s.registry.call('send_to_session', { ...args, message: 'x' });
+      expect(response.isError).toBe(true);
+      expect(parse(response)).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: { hint } });
+      expect(s.sendToSession).toHaveBeenLastCalledWith(expect.objectContaining({ targetSessionId: undefined }));
+    }
+    for (const errorCode of ['ARCHIVED', 'BUSY', 'DELETED', 'DELIVERY_UNKNOWN', 'CREATED_NOT_DELIVERED', 'TASK_MOVED'] as const) {
+      const { registry } = setup({ result: { ok: false, errorCode, message: hint } });
+      const response = await registry.call('send_to_session', { target_session_id: UUID, message: 'x' });
+      expect(response.isError).toBe(true);
+      expect(parse(response)).toEqual({ ok: false, errorCode, data: { hint } });
+    }
+    const recovered = setup({ result: { ok: false, errorCode: 'NOT_FOUND', message: hint, recoverySessionId: 'recovery' } });
+    const response = await recovered.registry.call('send_to_session', { target_session_id: UUID, message: 'x' });
+    expect(response.isError).toBe(true);
+    expect(parse(response)).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: { hint, target_session_id: 'recovery' } });
+  });
+
+  it('preserves a moved address on NOT_FOUND from either jump route', async () => {
+    const failure = { ok: false as const, errorCode: 'NOT_FOUND' as const, message: 'Last hop missing',
+      movedTo: { targetSessionId: 'studio::continued' } };
+    const registry = new XdtHelperToolRegistry();
+    registerSendToSessionTool(registry, {
+      getSessionContext: () => ({ sessionId: 'source', workingDir: '/fixture', agentKind: 'codex' }),
+      sendToSession: async () => failure, sendToRemoteSession: async () => failure,
+    });
+    for (const target_session_id of [UUID, `spare::${UUID}`]) {
+      const response = await registry.call('send_to_session', { target_session_id, message: 'hi' });
+      expect(response.isError).toBe(true);
+      expect(parse(response)).toEqual({ ok: false, errorCode: 'NOT_FOUND', data: {
+        hint: failure.message, moved_to: 'studio::continued', moved_note: expect.stringContaining('这条消息没有送达'),
+      } });
     }
   });
 
@@ -863,11 +899,15 @@ describe('send_to_
```

**File**: `packages/lizi-mcps/src/xdt-helper/send_to_session.ts` (modified, +8/-4)
```diff
@@ -189,7 +189,7 @@ const describeSendToSession = (supportsRemote: boolean, supportsShared: boolean)
   '⚠️【不要用于"开协同 / 多 worker"或内部临时子步骤】本工具 create 模式会创建用户侧边栏可见的普通独立任务（不会隐藏，也不进入 Orca 协同分组或 Lead 右侧 worker 栏）。只服务于当前任务的临时代码检查、独立复核、调研或拆分子步骤，优先用当前引擎原生 subagent；用户明确需要多 worker 协同 team 时才使用 cindy_orca。只有在确实需要独立的、用户可见的业务任务（如跟进 issue / jira / pr 或长期独立工作流）时才用本工具新建任务。',
   "",
   "把一条控制层 handoff 消息投递到一个 session。两种模式:",
-  "- 传 target_session_id → jump:投递到该既有 session(已关闭会自动 resume),wake_kind 返 resumed / already-active;wake_kind=queued 仅确认已入队，消费和处理结果待核实，请勿重复投递。",
+  "- 传 target_session_id → jump:投递到该既有 session(已关闭会自动 resume),wake_kind 返 resumed / already-active;wake_kind=queued 仅确认已入队，消费和处理结果待核实，请勿重复投递。裸 ID 或 local::ID 由处理这次调用的 Cindy 宿主查找；远程操作界面所在的电脑不决定目标。",
   ...(supportsRemote ? [
     "- 目标在另一台电脑:target_session_id 传 deviceId::sessionId(history 类目 list_sessions 用 device 参数查到的 id 就是这个形式),消息经远程控制通道发给那台电脑上的既有任务,对方显示来自本任务。要求对方电脑在线并已开启远程控制。",
   ] : []),
@@ -216,7 +216,7 @@ const describeSendToSession = (supportsRemote: boolean, supportsShared: boolean)
   `【create 边界】create 依赖当前 session 上下文标明来源，本机还继承配置;未绑定具体 ${BRAND_NAME} session 的 MCP 调用会返 LEAD_NOT_SUPPORTED,skill 应静默回退普通流程。注意:传了 id 但目标不存在会返 NOT_FOUND(绝不自动新建)——只有完全不传 id 才走 create。`,
   "",
   "【失败码语义】",
-  "- NOT_FOUND: 目标 session 不存在。skill 应清掉自己的绑定并回退到新建/普通流程。",
+  "- NOT_FOUND: 未找到目标时，先核对任务 ID 和目标电脑；不要仅凭相近 ID 或标题换目标重发。已保存的绑定不要只因一次 NOT_FOUND 清除；另行确认原任务已不存在后再清除，只有用户或原流程允许时才新建，否则回到普通流程。",
   "- ARCHIVED: 目标 session 已归档。已有恢复授权时，可先用 control/unarchive_sessions（支持 deviceId::sessionId）恢复，再发送新消息；不能自行推翻用户归档意图。",
   "- DELETED: 目标 session 已删除。skill 应清绑定并回退。",
   "- BUSY: 仅 create 模式的罕见兜底(新建 session 意外已有 turn 在跑)。jump 模式撞忙不再返 BUSY,而是入队并成功返回 wake_kind=queued。",
@@ -531,7 +531,9 @@ export function registerSendToSessionTool(
           dispatcherSessionId: ctx.sessionId,
           ...(silent === true ? { silent: true } : {}),
         });
-        if (!remote.ok) return errorPayload(remote.errorCode, remote.message, {
+        if (!remote.ok) return errorPayload(remote.errorCode, remote.errorCode === "NOT_FOUND" && !remote.movedTo
+          ? `${remote.message}\nThis request targeted computer ${qualified.deviceId}. The message was not sent.`
+          : remote.message, {
           ...movedFields(remote.movedTo, failedDelivery(remote.errorCode)),
           ...failedReplyAccessFields(remote, qualified.deviceId),
         });
@@ -580,7 +582,9 @@ export function registerSendToSessionTool(
             `${BRAND_NAME} 主进程会话服务尚未就绪。请告知用户稍等几秒后重试。`,
           );
         }
-        return errorPayload(result.errorCode, result.message, {
+        return errorPayload(result.errorCode, target_session_id && result.errorCode === "NOT_FOUND" && !result.movedTo && !result.recoverySessionId
+          ? `${result.message}\nBare task IDs and local:: IDs are resolved by the Cindy host handling this call. The message was not sent.`
+          : result.message, {
           ...(result.recoverySessionId ? {
             target_session_id: result.recoverySessionId,
             ...buildTargetSessionUrl(deps.sessionUrl, result.recoverySessionId),
```

#### Recent Merged Pull Requests:
- **PR #17032** (2026-12-09): test(desktop): 处理 Webhook 测试夹具拒绝握手后的 TCP 重置 (@maosiwen119)
- **PR #17026** (2026-12-09): fix(host): Host 上插话排队消息时转发插话选项，排队行会移出队列 (@xdanger)
- **PR #17024** (2026-12-09): fix(voice): 远程语音通话不再截掉声纹确认后放出的语音开头 (@xdanger)
- **PR #17019** (2026-12-09): fix(group-chat): 按模型来源回显群覆盖并识别伙伴主力机 (@AndrewYuan-XD)
- **PR #17012** (2026-12-09): fix(desktop): 新 PR 关联排在手动排序分组最前面 (@fmfsaisai)
- **PR #17009** (2026-12-09): feat(host): 启动续跑派发器按 Desktop 同一套规则判定与派发（未接线） (@dashhuang)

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

## X. mobile): 修复 iOS SwiftUI Form 越界滚动与 AVAudioEngine 异常闪退

**RULE**:
When implementing operations in `apps/mobile/modules/cindy-hold-to-talk/ios/CindyHoldToTalk.podspec`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d06c33c9`: mobile): 修复 iOS SwiftUI Form 越界滚动与 AVAudioEngine 异常闪退. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/mobile/modules/cindy-hold-to-talk/ios/CindyHoldToTalk.podspec`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  s.pod_target_xcconfig = {
    'DEFINES_MODULE' => 'YES',
    'SWIFT_COMPILATION_MODE' => 'wholemodule'
  }
  s.source_files = '**/*.{h,m,swift}'
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  s.source_files = '**/*.swift'
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d06c33c9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
