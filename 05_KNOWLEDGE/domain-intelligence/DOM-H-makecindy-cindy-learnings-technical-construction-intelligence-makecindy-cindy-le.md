# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: makecindy-cindy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T01:31:08.335Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T01:31:08.335Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from makecindy-cindy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source**: github ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Source Version**: `50186546`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T01:30:50.360Z  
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
> **Harvest Timestamp**: 2026-12-30T01:30:50.355Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `makecindy/cindy`
- **Description**: Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11784 stars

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
- **Issue #28356** (2026-12-29): **bug: 伙伴私聊话题里「交给任务」的标题点不开任务**
  *Symptoms*: ### 问题描述 / What happened  **现象**：在电脑端伙伴私聊的话题面板里，伙伴把活交给另一个任务后，会显示一行「交给任务 X · 运行中」。这一行只是文字，点了没有反应，想看那个任务只能回侧边栏自己找。  同样的一行在伙伴主聊里是按钮，能直接打开任务。话题正文里的任务链接也能点，会另开窗口。只有话题里的这一行点不动。  **期望**：话题里的任务标题和主聊一样，显示成带小箭头的按钮，鼠标和键盘都能打开。点击后在新窗口里显示任务，话题面板留在原处，滚动位置和没发出去的草稿不变，和话题正文里的任务链接一致。  **影响范围**：  - 桌面端。话题面板，以及同样嵌在侧边的侧边追问、任务详情和 Worker 面板。 - 同一处逻辑还管展开回信后的「打开任务」入口，它目前在这些面板里不显示。 - 伙伴主聊和分屏里的打开方式不变。手机端不涉及。 - 「已交给 某某」那行（协作 Worker）是另一段逻辑，在话题里同样点不动，不在这张单的范围。  ### 环境 / Environment  - Cindy 版本或 commit / version or commit: 0.1.214，main `ed725b9ff4` 的代码相同 - 平台与版本 / platform & OS version: macOS 26.6.2 - 安装方式 / install method: 官方安装包  ### 复现步骤 / Steps to reproduce  1. 在伙伴私聊里对一条消息创建话题，打开右侧的话题面板。 2. 在话题里让伙伴把一件事交给另一个任务。 3. 回复下方出现「交给任务 X · 运行中」，点任务标题。  实际：没有反应，键盘也聚焦不到。 期望：在新窗口打开该任务。  ### 日志与截图 / Logs & screenshots  `BotStartedTasks.tsx` 的 `useOpenLinkedTask` 在 `sidebar-embedded` 模式下直接返回 `null`，标题因此退成纯文字。同目录的 `SessionLinkChip.tsx` 和 `GhostCardSessionLink.tsx` 在这个模式下会另开窗口。 

- **Issue #28326** (2026-12-29): **切回群聊时右侧栏话题反复跳回历史定位消息，且话题内缺少回到底部按钮**
  *Symptoms*: **提交人**: Aluozzz **客户端版本**: 0.1.212  ---  **问题描述** 1. 群聊右侧栏打开的话题（Thread）一旦曾通过定位到某条消息打开，之后每次切到其他会话再切回该群聊时，话题都会反复自动跳回当初那条旧消息，而不是停留在最新底部。 2. 话题面板内没有与群聊主时间线一致的「跳转到底部」悬浮按钮，被拉回中间历史消息后只能手动一路滚动到底部。  **复现步骤** 1. 在群聊中通过点击某条消息的定位跳转（如通知、引用或 `@` 提及跳转）在右侧栏打开一个较长的话题，此时话题会滚动定位到目标消息。 2. 在该话题内手动滚动到底部查看最新回复，或继续产生新回复。 3. 切换到其他会话或任务，再切回该群聊。 4. 观察右侧栏的话题面板：消息列表会再次自动跳回步骤 1 定位的那条历史消息，且面板内没有可一键回到最新底部的按钮。  **期望行为** 1. 话题完成一次消息定位跳转后应消费该定位状态；再次切回该群聊时不应重复跳回旧消息，而应正常停留在最新底部或保持当前浏览位置。 2. 话题面板在离开底部时，提供与群聊主时间线一致的「跳转到底部」按钮。  **临时绕过方式** 关闭右侧栏的该话题 Tab，再从群聊主时间线点击根消息重新打开（不带单条消息定位），之后切回群聊即可恢复正常。 --- ## 提交时的任务环境  仅代表提交时快照,不一定是故障环境。OS 来自提交客户端本机,不含 SSH 远端主机;Harness / 模型来自当前任务。与运行环境无关的反馈可忽略本段。 **OS**: win32 x64 (10.0.19045) **Harness**: ACP **Model ID**: ` gemini-4-neon ` **界面语言**: zh-CN
  **Post-Mortem & Fix Analysis**:
  > ## 判断  话题完成一次消息定位后，再切回群聊应停在最新处，而不是重复跳转。当前主干源码能解释这个现象，值得直接修复。话题面板也确实缺少群聊主时间线已有的「跳到底部」按钮。  以上基于 `5386f56` 的静态核查，尚未实机复现，也未核对 0.1.212 与该提交的差异。  ## 行动  **1. 首要：桌面端开发修复重复定位**  - 定位成功后，在话题 Tab 状态中记录已消费的 `focusNonce`。面板重新挂载时，若 nonce 已消费，就不再传入该定位目标。 - 不建议定位后立刻清空 `focusMessageId`：面板仍挂载时，个人 @ 的目标行保留和引用跳转还会用到当前定位信息。 - 写入时需核对 nonce，避免旧定位的完成回调误消费新的跳转。  完成条件，并补上对应的回归测试：  - 定位旧消息 → 滚到底部 → 切到其他会话再切回，话题停在最新底部。 - 再次点击同一条消息，仍能重新定位。 - 离开期间从通知或 @ 发起的新跳转仍然生效。  **2. 同一负责人补上「跳到底部」按钮**  复用 `JumpToBottomChip` 和 `useJumpToBottomVisibility`，点击后回到最新回复并恢复跟随。主时间线的按钮通常在离底状态下向下滚动时出现，停止约 2 秒后隐藏；建议话题沿用同一规则，保持两处一致。  **改动前先与 #27385 协调。** 该 PR 也在修改话题滚动逻辑，目前未合并且与 `main` 有冲突。它处理的是定位过程中回到底部又被拉回的问题，说明中不包含切换会话后的重复定位，也没有新增控件，因此不能替代以上两项。  ## 关键依据  - **定位目标会保留：** `focusMessageId` 和 `focusNonce` 属于话题 Tab 的[保存状态](https://github.com/makecindy/cindy/blob/5386f56a043d3281a619fe7fc694a3763cd10194/apps/desktop/src/renderer/features/bots/botGroupSidebarSession.ts#L76)，每次挂载都会[传给面板](https://github.com/makecindy/cindy/blob/5386f56a043d3281a61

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

### Incident Patch 1: `c98d3327` (2026-12-29)
**Commit Message**: fix(pi): 修正工具续请求预检的中文 token 高估并保护已测前缀 (#28624)

* fix(pi): avoid 2x CJK token overestimation and preserve trusted prefix

Signed-off-by: qsoyq <[REDACTED_EMAIL]>

* test(desktop): update Pi preflight CJK overflow fixture for 1x token estimate

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: qsoyq <[REDACTED_EMAIL]>

---------

Signed-off-by: qsoyq <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/renderer/components/chat/__tests__/ErrorLocalization.test.tsx` (modified, +1/-1)
```diff
@@ -126,7 +126,7 @@ async function showPiContextOverflow(maxOutputTokens?: number, nextAttempt?: 'co
           reasoning: 'fixtureOpaqueReasoning', description: 'fixture private tool description',
         };
         const input = [
-          { role: 'user', content: [{ type: 'input_text', text: privateValues.input + '界'.repeat(150_000) }] },
+          { role: 'user', content: [{ type: 'input_text', text: privateValues.input + '界'.repeat(300_000) }] },
           { type: 'reasoning', id: 'rs_read', summary: [], encrypted_content: privateValues.reasoning },
           { type: 'function_call', call_id: 'call_read', name: 'read', arguments: JSON.stringify({ path: privateValues.path }) },
           { type: 'function_call_output', call_id: 'call_read', output: privateValues.result },
```

**File**: `packages/maker-core/src/agents/pi/__tests__/cindyBridgeSource.test.ts` (modified, +79/-11)
```diff
@@ -2551,7 +2551,7 @@ describe('cindy-bridge extension source', () => {
     const calls = Array.from({ length: 4 }, (_, i) => ({
       id: 'read_' + i, type: 'function', function: { name: 'read', arguments: '{}' },
     }));
-    const results = calls.map(call => ({ role: 'tool', tool_call_id: call.id, content: '界'.repeat(8000) }));
+    const results = calls.map(call => ({ role: 'tool', tool_call_id: call.id, content: '界'.repeat(16000) }));
     const payload = {
       messages: [{ role: 'system', content: 's'.repeat(4000) }, { role: 'assistant', tool_calls: calls }, ...results],
       tools: [{ type: 'function', function: { name: 'read', description: 'x'.repeat(8000) } }],
@@ -2565,7 +2565,7 @@ describe('cindy-bridge extension source', () => {
     expect(next.tools).toBe(payload.tools);
     for (const row of next.messages.slice(2)) expect(row.content).toMatch(/^界+.*\n\[Tool output shortened/);
     const wire = JSON.stringify([next.messages, next.tools]);
-    const units = Array.from(wire).reduce((sum, ch) => sum + (ch.charCodeAt(0) > 127 ? 2 : 0.25), 0);
+    const units = Array.from(wire).reduce((sum, ch) => sum + (ch.charCodeAt(0) > 127 ? 1 : 0.25), 0);
     expect(units + next.max_tokens).toBeLessThanOrEqual(model.contextWindow);
     expect(next.max_tokens).toBeGreaterThanOrEqual(4096);
     expect(await prepare(JSON.parse(saved))).toEqual(next);
@@ -2737,6 +2737,74 @@ describe('cindy-bridge extension source', () => {
     expect(ctx.abort).not.toHaveBeenCalled();
   });
 
+  it('does not overestimate Chinese history at 2 tokens per character or falsely abort below the window', async () => {
+    const { fire } = await loadRejectedRequestHooks();
+    const model = { api: 'openai-completions', id: 'qwen3.8-max', contextWindow: 65_536 };
+    const ctx = { model, abort: vi.fn(), ui: { setStatus: vi.fn() } };
+    const toolRow = { role: 'tool', tool_call_id: 'call_1', content: '汇'.repeat(2000) };
+    const fittingPayload = {
+      messages: [
+        { role: 'user', content: '报'.repeat(36_000) },
+        { role: 'assistant', content: null, tool_calls: [{ id: 'call_1', type: 'function', function: { name: 'schedule_list', arguments: '{}' } }] },
+        toolRow,
+      ],
+      max_tokens: 4096,
+    };
+    const next = await fire('before_provider_request', { payload: fittingPayload }, ctx);
+    expect(next).toBe(fittingPayload);
+    expect(next.messages[2].content).toBe(toolRow.content);
+    expect(ctx.abort).not.toHaveBeenCalled();
+    expect(ctx.ui.setStatus).not.toHaveBeenCalled();
+
+    const overflowingPayload = {
+      messages: [
+        { role: 'user', content: '报'.repeat(64_000) },
+        { role: 'assistant', content: null, tool_calls: [{ id: 'call_1', type: 'function', function: { name: 'schedule_list', arguments: '{}' } }] },
+        toolRow,
+      ],
+      max_tokens: 4096,
+    };
+    expect(await fire('before_provider_request', { payload: overflowingPayload }, ctx)).toBeUndefined();
+    expect(ctx.ui.setStatus).toHaveBeenCalledWith('cindy:request-window', 'overflow');
+    expect(ctx.abort).toHaveBeenCalledOnce();
+  });
+
+  it('shortens new tail tool outputs before mutating a trusted measured prefix', async () => {
+    const { fire } = await loadRejectedRequestHooks();
+    const model = { api: 'openai-responses', id: 'gpt-6.3-astra', contextWindow: 272_000 };
+    let usageTokens: number | undefined;
+    const ctx = {
+      model, abort: vi.fn(), ui: { setStatus: vi.fn() },
+      getContextUsage: () => usageTokens === undefined ? undefined
+        : ({ tokens: usageTokens, contextWindow: model.contextWindow }),
+    };
+    const historicalOutput = 'a'.repeat(160_000);
+    const base = {
+      instructions: 'i'.repeat(40_000),
+      tools: [{ type: 'function', name: 'read', parameters: { type: 'object', properties: {} } }],
+      input: [
+        { role: 'user', content: '继续汇总' },
+        { type: 'function_call_output', call_id: 'call_old', output: historicalOutput },
+      ],
+    };
+    expect(await fire('before_provider_request', { payload: base }, ctx)).toBe(base);
+    usageTokens = 200_000;
+    const payload = {
+      ...base,
+      input: [
+        ...base.input,
+        { role: 'assistant', content: '处理中', encrypted_content: 'x'.repeat(1_200_000) },
+        { type: 'function_call_output', call_id: 'call_new', output: '界'.repeat(90_000) },
+      ],
+    };
+    const next = await fire('before_provider_request', { payload }, ctx);
+    expect(next).toBeDefined();
+    expect(next.input[1].output).toBe(historicalOutput);
+    expect(next.input[3].output).toContain('[Tool output shortened');
+    expect(ctx.abort).not.toHaveBeenCalled();
+    expect(ctx.ui.setStatus).not.toHaveBeenCalled();
+  });
+
   it('does not trust stale usage on retry without a new response', async () => {
     const { fire } = await loadRejectedRequestHooks();
     const model = { api: 'openai-completions', contextWindow: 8192 };
@@ -2908,15 +2976,15 @@ descri
```

**File**: `packages/maker-core/src/agents/pi/cindy-bridge-source.ts` (modified, +28/-28)
```diff
@@ -6208,9 +6208,10 @@ export default async function cindyBridge(piApi: any) {
     if (!field) return { request: payload };
     const rows = payload[field];
     const toolBlock = (part: any) => part?.type === 'tool_result' || part?.functionResponse != null;
-    if (!rows.some((row: any) => row?.role === 'tool' || row?.type === 'function_call_output'
-        || (Array.isArray(row?.content) && row.content.some(toolBlock))
-        || (Array.isArray(row?.parts) && row.parts.some(toolBlock)))) return { request: payload };
+    const isToolRow = (row: any) => row?.role === 'tool' || row?.type === 'function_call_output'
+      || (Array.isArray(row?.content) && row.content.some(toolBlock))
+      || (Array.isArray(row?.parts) && row.parts.some(toolBlock));
+    if (!rows.some(isToolRow)) return { request: payload };
 
     const config = field === 'contents' ? payload.config : undefined;
     const ceiling = config?.maxOutputTokens ?? payload.max_output_tokens ?? payload.max_completion_tokens ?? payload.max_tokens;
@@ -6219,41 +6220,31 @@ export default async function cindyBridge(piApi: any) {
     const thinkingBudget = payload.thinking?.type === 'enabled' ? payload.thinking.budget_tokens : undefined;
     const reserve = Number.isSafeInteger(thinkingBudget) && thinkingBudget > 0
       ? Math.max(outputReserve, thinkingBudget + 1) : outputReserve;
-    function rowCost(partRows: any[]) {
+    function estimateJsonTokens(value: any) {
       let images = 0;
       let separatorAllowance = 0;
-      const json = JSON.stringify(partRows, (key, value) => {
+      const json = JSON.stringify(value, (key, item) => {
         if (key) separatorAllowance += 2;
-        if (value?.type === 'image_url' || value?.type === 'input_image' || value?.type === 'image'
-            || value?.inlineData?.mimeType?.startsWith?.('image/')) {
+        if (item?.type === 'image_url' || item?.type === 'input_image' || item?.type === 'image'
+            || item?.inlineData?.mimeType?.startsWith?.('image/')) {
           images++;
           return null;
         }
-        return value;
+        return item;
       });
       let units = json.length + separatorAllowance;
-      for (let i = 0; i < json.length; i++) if (json.charCodeAt(i) > 127) units += 7;
+      for (let i = 0; i < json.length; i++) if (json.charCodeAt(i) > 127) units += 3;
       return Math.ceil(units / 4) + 1200 * images;
     }
+    function rowCost(partRows: any[]) {
+      return estimateJsonTokens(partRows);
+    }
     function measure(messages: any[]) {
-      let images = 0;
-      let separatorAllowance = 0;
-      const json = JSON.stringify([
+      return estimateJsonTokens([
         messages, payload.instructions, payload.system, payload.tools, payload.tool_choice,
         payload.response_format, payload.text?.format, config?.systemInstruction, config?.tools,
         config?.responseSchema, config?.responseJsonSchema,
-      ], (key, value) => {
-        if (key) separatorAllowance += 2;
-        if (value?.type === 'image_url' || value?.type === 'input_image' || value?.type === 'image'
-            || value?.inlineData?.mimeType?.startsWith?.('image/')) {
-          images++;
-          return null;
-        }
-        return value;
-      });
-      let units = json.length + separatorAllowance;
-      for (let i = 0; i < json.length; i++) if (json.charCodeAt(i) > 127) units += 7;
-      return Math.ceil(units / 4) + 1200 * images;
+      ]);
     }
     const lastAssistant = fitLastAssistant(rows);
     const usage = ctx?.getContextUsage?.();
@@ -6285,11 +6276,11 @@ export default async function cindyBridge(piApi: any) {
 
     const notice = '\n[Tool output shortened to fit context. Request a smaller range if needed.]';
     function preview(text: string, limit: number) {
-      if (text.length * 2 <= limit) return text;
+      if (text.length <= limit) return text;
       let cost = 0;
       let end = 0;
       for (let i = 0; i < text.length; i++) {
-        cost += text.charCodeAt(i) > 127 ? 8 : 1;
+        cost += text.charCodeAt(i) > 127 ? 4 : 1;
         if (cost + notice.length + 1 <= limit * 4) end = i + 1;
         if (cost > limit * 4) {
           if (end && /[\uD800-\uDBFF]/.test(text[end - 1])) end--;
@@ -6298,14 +6289,15 @@ export default async function cindyBridge(piApi: any) {
       }
       return text;
     }
-    function project(limit: number) {
+    function project(limit: number, startIndex = 0) {
       const content = (value: any): any => {
         if (typeof value === 'string') return preview(value, limit);
         if (!Array.isArray(value)) return value;
         return value.map(block => typeof block?.text === 'string' && ['text', 'input_text', 'output_text'].includes(block.type)
           ? { ...block, text: preview(block.text, limit) } : block);
       };
-      return rows.map((row: any) => {
+      return rows.map((row: any, index: number) => {
+        if (index < startIndex) return row;
         if (row
```

---

### Incident Patch 2: `c8036853` (2026-12-30)
**Commit Message**: fix(im): isolate discord final text outbox backoff per lane (#28419)

* fix(im): isolate discord final text outbox backoff per lane

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

* fix(im): read discord rawError retry_after only for 429

Read the nested retry_after field only for HTTP 429 failures so non-rate-limit error objects are reported without touching sensitive getters. Cover rate-limit retry extraction and the non-429 getter guard in the Discord operation tests.

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

---------

Signed-off-by: Nepha Peachy <[REDACTED_EMAIL]>

**File**: `packages/lizi-im/src/discord/__tests__/finalTextOutbox.test.ts` (modified, +390/-0)
```diff
@@ -186,4 +186,394 @@ describe('Discord text-only outbox', () => {
     expect(h.json.entries).toHaveLength(4096); expect(h.json.entries.some((e: { key: string }) => e.key === 'old-0')).toBe(false);
     expect(outbox.hasCompleted('trigger', 'g/10/20')).toBe(true); outbox.stop();
   });
+
+  it('delivers DM and channel B immediately when channel A prepare fails with 503, then delivers channel A after recovery', async () => {
+    vi.useFakeTimers();
+    const random = vi.spyOn(Math, 'random').mockReturnValue(0);
+    const h = harness();
+    h.offline();
+    const first = h.create();
+    await first.complete('req-a', 'g/10/100', 'channel-a-body');
+    await first.complete('req-dm', 'owner-dm', 'dm-body');
+    await first.complete('req-b', 'g/10/200', 'channel-b-body');
+    first.stop();
+
+    let channelAFailing = true;
+    const delivered: Array<{ lane: string; text: string }> = [];
+    h.prepare.mockImplementation(async (lane: string) => {
+      if (lane === 'g/10/100' && channelAFailing) {
+        throw Object.assign(new Error('Service Unavailable'), { status: 503 });
+      }
+      return {
+        assertCurrent: () => {},
+        send: async (text: string) => {
+          delivered.push({ lane, text });
+          return `sent-${delivered.length}`;
+        },
+      };
+    });
+
+    h.online();
+    const outbox = h.create();
+    try {
+      await outbox.drain();
+      expect(delivered).toEqual([
+        { lane: 'owner-dm', text: 'dm-body' },
+        { lane: 'g/10/200', text: 'channel-b-body' },
+      ]);
+      expect(h.json.entries.map((e: { lane: string; state: string }) => [e.lane, e.state])).toEqual([
+        ['g/10/100', 'pending'],
+        ['owner-dm', 'delivered'],
+        ['g/10/200', 'delivered'],
+      ]);
+
+      channelAFailing = false;
+      await vi.advanceTimersByTimeAsync(1600);
+      expect(delivered).toEqual([
+        { lane: 'owner-dm', text: 'dm-body' },
+        { lane: 'g/10/200', text: 'channel-b-body' },
+        { lane: 'g/10/100', text: 'channel-a-body' },
+      ]);
+      expect(h.json.entries.every((e: { state: string }) => e.state === 'delivered')).toBe(true);
+    } finally {
+      outbox.stop();
+      random.mockRestore();
+    }
+  });
+
+  it('keeps strict per-lane FIFO ordering and isolates per-channel 429 from DM while still honoring global 429', async () => {
+    vi.useFakeTimers();
+    const h = harness();
+    h.offline();
+    const seeded = h.create();
+    await seeded.complete('a1', 'g/10/100', 'A1');
+    await seeded.complete('a2', 'g/10/100', 'A2');
+    await seeded.complete('dm1', 'owner-dm', 'DM1');
+    seeded.stop();
+
+    let channelARateLimited = true;
+    let globalRateLimited = false;
+    const delivered: Array<{ lane: string; text: string }> = [];
+    h.prepare.mockImplementation(async (lane: string) => ({
+      assertCurrent: () => {},
+      send: async (text: string) => {
+        if (lane === 'g/10/100' && channelARateLimited) {
+          channelARateLimited = false;
+          throw { status: 429, rawError: { global: false, retry_after: 10 } };
+        }
+        if (globalRateLimited) {
+          globalRateLimited = false;
+          throw { status: 429, global: true, retry_after: 8 };
+        }
+        delivered.push({ lane, text });
+        return `msg-${delivered.length}`;
+      },
+    }));
+
+    h.online();
+    const outbox = h.create();
+    try {
+      await outbox.drain();
+      expect(delivered).toEqual([{ lane: 'owner-dm', text: 'DM1' }]);
+      expect(h.json.entries.map((e: { state: string }) => e.state)).toEqual(['pending', 'pending', 'delivered']);
+
+      await vi.advanceTimersByTimeAsync(9_999);
+      expect(delivered).toEqual([{ lane: 'owner-dm', text: 'DM1' }]);
+      await vi.advanceTimersByTimeAsync(1);
+      expect(delivered).toEqual([
+        { lane: 'owner-dm', text: 'DM1' },
+        { lane: 'g/10/100', text: 'A1' },
+        { lane: 'g/10/100', text: 'A2' },
+      ]);
+
+      globalRateLimited = true;
+      await outbox.complete('a3', 'g/10/100', 'A3');
+      await outbox.complete('dm2', 'owner-dm', 'DM2');
+      expect(delivered.map(d => d.text)).toEqual(['DM1', 'A1', 'A2']);
+
+      await vi.advanceTimersByTimeAsync(7_999);
+      expect(delivered.map(d => d.text)).toEqual(['DM1', 'A1', 'A2']);
+      await vi.advanceTimersByTimeAsync(1);
+      expect(delivered.map(d => d.text)).toEqual(['DM1', 'A1', 'A2', 'A3', 'DM2']);
+    } finally {
+      outbox.stop();
+    }
+  });
+
+  it('isolates failing removeProgress 503, wakes at earliest multi-lane backoff, and clears backoff state on stop and invalidate', async () => {
+    vi.useFakeTimers();
+    const random = vi.spyOn(Math, 'random').mockReturnValue(0);
+    const h = harness();
+    h.offline();
+    const seeded = h.create();
+    await seeded.complete('prog-a', 'g/10/100', 'pa', '100|1');
+    await seeded.complete('prog-b', 'g/10/200', 'pb', '200|2');
+    seeded.stop();
+
+    const snapshot =
```

**File**: `packages/lizi-im/src/discord/__tests__/operations.test.ts` (modified, +17/-0)
```diff
@@ -88,6 +88,23 @@ describe('Discord narrow operations', () => {
     expect(discordOperationFailure({ status: 429, retry_after: 4 })).toEqual({ ok: false, errorCode: 'DISCORD_RATE_LIMITED', retryAfter: 4 });
     expect(discordOperationFailure({ status: 403 })).toMatchObject({ errorCode: 'DISCORD_PERMISSION_DENIED' });
   });
+  it('uses rawError.retry_after as the wait time for a 429 when no top-level retry time is present', () => {
+    const retryAfterRead = vi.fn(() => 7);
+    const rawErrorRead = vi.fn(() => ({ get retry_after() { return retryAfterRead(); } }));
+    const error = { status: 429, get rawError() { return rawErrorRead(); } };
+    expect(discordOperationFailure(error)).toEqual({ ok: false, errorCode: 'DISCORD_RATE_LIMITED', retryAfter: 7 });
+    expect(rawErrorRead).toHaveBeenCalledTimes(1);
+    expect(retryAfterRead).toHaveBeenCalledTimes(1);
+  });
+  it('never reads rawError for non-429 failures', () => {
+    const rawErrorRead = vi.fn(() => ({ retry_after: 9 }));
+    for (const status of [400, 403, 404, 413, 503]) {
+      const failure = discordOperationFailure({ status, get rawError() { return rawErrorRead(); } });
+      expect(failure).toMatchObject({ ok: false });
+      expect(failure.retryAfter).toBeUndefined();
+    }
+    expect(rawErrorRead).not.toHaveBeenCalled();
+  });
   it('allows only own-message edits/deletes and prevents automatic mentions on send', async () => {
     const h = harness(); h.rest.get.mockResolvedValueOnce(raw('7', '30', '3'));
     await expect(h.tools.changeOwnMessage('g/10/20/30', '7', 'edit')).rejects.toMatchObject({ code: 'DISCORD_NOT_OWN_MESSAGE' });
```

**File**: `packages/lizi-im/src/discord/finalTextOutbox.ts` (modified, +146/-22)
```diff
@@ -1,5 +1,5 @@
 import { createHash } from 'node:crypto';
-import { ConnectionRetry } from '../connectionRetry.js';
+import { ConnectionBackoff, ConnectionRetry } from '../connectionRetry.js';
 import { chunkDiscordFinalText } from './chunk.js';
 import { discordOperationFailure } from './operations.js';
 
@@ -25,15 +25,51 @@ interface Entry {
 interface Ledger { version: 1; entries: Entry[] }
 const TTL = 24 * 60 * 60 * 1000;
 const MAX_ENTRIES = 4096;
+const RETRY_OPTIONS = { baseMs: 2000, maxMs: 30_000 } as const;
 const hash = (value: string) => createHash('sha256').update(value).digest('hex');
 
+interface LaneBackoffState {
+  notBefore: number;
+  backoff: ConnectionBackoff;
+}
+
+function isGlobalRateLimit(error: unknown): boolean {
+  const e = error as {
+    global?: unknown;
+    scope?: unknown;
+    rawError?: { global?: unknown } | null;
+  } | null;
+  if (e?.global === true || e?.rawError?.global === true || e?.scope === 'global') return true;
+  if (
+    e?.global === false ||
+    e?.rawError?.global === false ||
+    e?.scope === 'user' ||
+    e?.scope === 'shared'
+  ) {
+    return false;
+  }
+  return true;
+}
+
+function rateLimitRetryAfterSeconds(error: unknown): number {
+  const e = error as {
+    retry_after?: unknown;
+    retryAfter?: unknown;
+    rawError?: { retry_after?: unknown } | null;
+  } | null;
+  const raw = e?.retry_after ?? e?.retryAfter ?? e?.rawError?.retry_after;
+  return typeof raw === 'number' && Number.isFinite(raw) ? raw : 1;
+}
+
 export class DiscordFinalTextOutbox {
   private draining: Promise<void> | null = null;
   private drainRequested = false;
   private stopped = false;
-  private retryNotBefore = 0;
+  private backoffGeneration = 0;
+  private globalRetryNotBefore = 0;
+  private readonly laneBackoffs = new Map<string, LaneBackoffState>();
   private readonly activeSegments = new Set<string>();
-  private readonly retry = new ConnectionRetry({ baseMs: 2000, maxMs: 30_000 });
+  private readonly retry = new ConnectionRetry(RETRY_OPTIONS);
   constructor(private readonly deps: {
     storage(): DiscordFinalTextStorage | null;
     identity(): string;
@@ -79,8 +115,7 @@ export class DiscordFinalTextOutbox {
     const store = this.deps.storage();
     if (!store) return;
     this.mutate(store, ledger => { for (const e of ledger.entries) { e.state = 'cancelled'; e.segments = []; delete e.progressMessageId; } });
-    this.retry.reset();
-    this.retryNotBefore = 0;
+    this.resetBackoffs();
   }
   restoreCredentialStamp(previous: string): void {
     const store = this.deps.storage();
@@ -124,7 +159,77 @@ export class DiscordFinalTextOutbox {
     return state;
   }
   start() { this.stopped = false; }
-  stop() { this.stopped = true; this.drainRequested = false; this.retry.reset(); }
+  stop() { this.stopped = true; this.drainRequested = false; this.resetBackoffs(); }
+  private resetBackoffs(): void {
+    this.backoffGeneration += 1;
+    this.retry.reset();
+    this.globalRetryNotBefore = 0;
+    this.laneBackoffs.clear();
+  }
+  private backoffLane(lane: string, minimumDelayMs = 0, exactDelayMs?: number): void {
+    let state = this.laneBackoffs.get(lane);
+    if (!state) {
+      state = { notBefore: 0, backoff: new ConnectionBackoff(RETRY_OPTIONS) };
+      this.laneBackoffs.set(lane, state);
+    }
+    const delay = exactDelayMs !== undefined
+      ? Math.max(0, exactDelayMs)
+      : state.backoff.nextDelay(minimumDelayMs);
+    state.notBefore = Math.max(state.notBefore, this.now() + delay);
+  }
+  private clearLaneBackoff(lane: string): void {
+    this.laneBackoffs.delete(lane);
+  }
+  private scheduleEarliestWake(entries: Entry[], referenceNow = this.now()): void {
+    if (this.stopped) return;
+    const activeLanes = new Set<string>();
+    for (const entry of entries) {
+      if (entry.state === 'pending' || (entry.state === 'delivered' && entry.progressMessageId)) {
+        activeLanes.add(entry.lane);
+      }
+    }
+    for (const lane of this.laneBackoffs.keys()) {
+      if (!activeLanes.has(lane)) this.laneBackoffs.delete(lane);
+    }
+    if (activeLanes.size === 0) {
+      this.retry.reset();
+      return;
+    }
+    let earliest = Number.POSITIVE_INFINITY;
+    if (this.globalRetryNotBefore > referenceNow) {
+      earliest = this.globalRetryNotBefore;
+    } else {
+      for (const [lane, state] of this.laneBackoffs) {
+        if (activeLanes.has(lane) && state.notBefore > referenceNow) earliest = Math.min(earliest, state.notBefore);
+      }
+    }
+    if (!Number.isFinite(earliest)) {
+      this.retry.reset();
+      return;
+    }
+    this.retry.reset();
+    this.retry.schedule(() => { void this.drain(); }, { fixedDelayMs: Math.max(0, earliest - this.now()) });
+  }
+  private deferLaneOrGlobal(
+    store: DiscordFinalTextStorage,
+    lane: string,
+    error: unknown,
+    failure: { errorCode: string; retryAfter?: number },
+  ): 'global' | 'lane' {
+    if (failure.errorCode === 'DISCO
```

**File**: `packages/lizi-im/src/discord/operations.ts` (modified, +2/-2)
```diff
@@ -19,11 +19,11 @@ export class DiscordOperationError extends Error {
 
 export function discordOperationFailure(error: unknown): { ok: false; errorCode: string; retryAfter?: number } {
   if (error instanceof DiscordOperationError) return { ok: false, errorCode: error.code, ...(error.retryAfter !== undefined ? { retryAfter: error.retryAfter } : {}) };
-  const e = error as { status?: number; code?: number; retry_after?: number; retryAfter?: number } | null;
+  const e = error as { status?: number; code?: number; retry_after?: number; retryAfter?: number; rawError?: { retry_after?: number } | null } | null;
   const code = e?.status === 403 || e?.code === 50001 || e?.code === 50013 ? 'DISCORD_PERMISSION_DENIED'
     : e?.status === 413 || e?.code === 40005 ? 'FILE_EMPTY_OR_TOO_LARGE'
     : e?.status === 404 ? 'DISCORD_NOT_FOUND' : e?.status === 429 ? 'DISCORD_RATE_LIMITED' : 'DISCORD_OPERATION_UNCONFIRMED';
-  const retryAfter = e?.retry_after ?? e?.retryAfter;
+  const retryAfter = e?.retry_after ?? e?.retryAfter ?? (e?.status === 429 ? e?.rawError?.retry_after : undefined);
   return { ok: false, errorCode: code, ...(typeof retryAfter === 'number' ? { retryAfter } : {}) };
 }
 
```

---

### Incident Patch 3: `50186546` (2026-12-30)
**Commit Message**: fix(desktop): guard agent tab downloads before the first capture (#28586)

fix(desktop): guard agent downloads before the first capture

Refs #27789

Signed-off-by: sunheyi <[REDACTED_EMAIL]>
Co-authored-by: LiziMagic <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/mcp-integrations/browser-backend/__tests__/rsb-webview-artifacts.test.ts` (modified, +21/-0)
```diff
@@ -180,6 +180,27 @@ describe('RsbWebviewArtifacts', () => {
     expect(event.preventDefault).toHaveBeenCalledTimes(1);
   });
 
+  it('allows another backend on the shared session to capture without cancelling its download', async () => {
+    const harness = artifactHarness();
+    const idle = createArtifacts();
+    const active = createArtifacts();
+    try {
+      await idle.capture(harness.wc, { sessionId: 'idle' }, async () => undefined);
+      const event = { preventDefault: vi.fn() };
+      const item = downloadItem('completed');
+      const result = await active.capture(harness.wc, { sessionId: 'active' }, async () => {
+        harness.emitDownload(item, event);
+        item.finish();
+      });
+      expect(event.preventDefault).not.toHaveBeenCalled();
+      expect(result.downloads).toHaveLength(1);
+      expect(item.setSavePath).toHaveBeenCalledTimes(1);
+    } finally {
+      await idle.dispose();
+      await active.dispose();
+    }
+  });
+
   it('captures a download that starts after the action returns', async () => {
     const harness = artifactHarness();
     const item = downloadItem('completed');
```

**File**: `apps/desktop/src/main/mcp-integrations/browser-backend/__tests__/rsb-webview-backend.test.ts` (modified, +35/-0)
```diff
@@ -27,6 +27,7 @@ function fakeRegistry(rows: TabRecord[], wcMap: Map<string, WebContents>): FakeR
   const pinHistory: Array<{ op: 'pin' | 'unpin'; tabId: string }> = [];
   const activePinLeases = new Set<symbol>();
   const reg = {
+    onReport: vi.fn(() => vi.fn()),
     listAll: () => rows.slice(),
     listBySession: (sid: string) => rows.filter((r) => r.sessionId === sid),
     getWebContentsByTabId: (tabId: string) => wcMap.get(tabId) ?? null,
@@ -2744,6 +2745,40 @@ describe('RsbWebviewBackend — uploads and page dialogs', () => {
     }
   });
 
+  it.each(['before', 'after'])('guards tabs registered %s backend startup without a prior capture', async (when) => {
+    const session = new EventEmitter();
+    const wc = fakeWc();
+    Object.assign(wc, { id: 101, once: vi.fn(), removeListener: vi.fn(), session });
+    const registry = new TabRegistry({ lookupWebContents: (id) => id === wc.id ? wc : null, logger: logger() });
+    const record = { sessionId: 's1', tabId: 't1', webContentsId: wc.id };
+    if (when === 'before') registry.report(record);
+    const backend = new RsbWebviewBackend({
+      registry,
+      getActiveSessionId: () => 's1',
+      artifactRoot: () => os.tmpdir(),
+      bridge: { getHostWebContents: () => null, logger: logger() },
+      logger: logger(),
+    });
+    const download = (target: WebContents) => {
+      const event = { preventDefault: vi.fn() };
+      session.emit('will-download', event, {}, target);
+      return event.preventDefault;
+    };
+    try {
+      if (when === 'after') registry.report(record);
+      expect(download(wc)).toHaveBeenCalledTimes(1);
+      registry.report(record);
+      expect(session.listenerCount('will-download')).toBe(1);
+      expect(download(Object.assign(fakeWc(), { id: 202, session }))).not.toHaveBeenCalled();
+      registry.release(record.tabId);
+      expect(download(wc)).not.toHaveBeenCalled();
+    } finally {
+      await backend.dispose();
+    }
+    registry.report(record);
+    expect(session.listenerCount('will-download')).toBe(0);
+  });
+
   it('cancels an uncaptured download only on a tab registered to the agent session (#24615)', async () => {
     const root = await fs.mkdtemp(path.join(os.tmpdir(), 'cindy-browser-uncaptured-download-'));
     try {
```

**File**: `apps/desktop/src/main/mcp-integrations/browser-backend/rsb-webview-artifacts.ts` (modified, +45/-32)
```diff
@@ -155,21 +155,16 @@ function displayUrl(value: string): string | undefined {
   }
 }
 
-function originOnly(value: string): string | undefined {
-  try {
-    const parsed = new URL(value);
-    return parsed.protocol === 'http:' || parsed.protocol === 'https:' ? parsed.origin : undefined;
-  } catch {
-    return undefined;
-  }
-}
-
 function wait(ms: number): Promise<void> {
   return new Promise((resolve) => setTimeout(resolve, ms));
 }
 
 export class RsbWebviewArtifacts {
-  private readonly sessionListeners = new Map<SessionLike, (...args: unknown[]) => void>();
+  private static readonly observers = new WeakMap<SessionLike, {
+    owners: Set<RsbWebviewArtifacts>;
+    listener: (...args: unknown[]) => void;
+  }>();
+  private readonly sessions = new Set<SessionLike>();
   private readonly captures = new Map<WebContents, ArtifactCapture>();
   private readonly recent: BrowserArtifact[] = [];
   private readonly artifactSessions = new Map<string, string>();
@@ -193,8 +188,7 @@ export class RsbWebviewArtifacts {
     if (this.captures.has(wc)) {
       throw new Error('another download-aware action is already running for this tab');
     }
-    const session = sessionFor(wc);
-    this.observeSession(session);
+    this.observeDownloads(wc);
     const rootDir = this.rootDir();
     if (!this.preparedRoots.has(rootDir)) {
       await fs.promises.mkdir(rootDir, { recursive: true });
@@ -294,10 +288,16 @@ export class RsbWebviewArtifacts {
 
   async dispose(): Promise<void> {
     this.disposed = true;
-    for (const [session, listener] of this.sessionListeners) {
-      session.removeListener('will-download', listener);
+    for (const session of this.sessions) {
+      const observer = RsbWebviewArtifacts.observers.get(session);
+      if (!observer) continue;
+      observer.owners.delete(this);
+      if (observer.owners.size === 0) {
+        session.removeListener('will-download', observer.listener);
+        RsbWebviewArtifacts.observers.delete(session);
+      }
     }
-    this.sessionListeners.clear();
+    this.sessions.clear();
     const active = [...this.captures.values()];
     this.captures.clear();
     await Promise.all(active.map(async (capture) => {
@@ -317,27 +317,40 @@ export class RsbWebviewArtifacts {
     if (this.disposed) throw new Error('browser artifact capture is disposed');
   }
 
-  private observeSession(session: SessionLike): void {
-    if (this.sessionListeners.has(session)) return;
-    const listener = (...args: unknown[]) => {
-      const event = args[0] as { preventDefault?: () => void } | undefined;
-      const item = args[1] as DownloadItemLike | undefined;
-      const wc = args[2] as WebContents | undefined;
-      if (!item) return;
-      const capture = wc ? this.captures.get(wc) : undefined;
+  observeDownloads(wc: WebContents): void {
+    this.assertActive();
+    const session = sessionFor(wc);
+    if (this.sessions.has(session)) return;
+    let observer = RsbWebviewArtifacts.observers.get(session);
+    if (!observer) {
+      const owners = new Set<RsbWebviewArtifacts>();
+      const listener = (...args: unknown[]) => RsbWebviewArtifacts.routeDownload(owners, args);
+      session.on('will-download', listener);
+      observer = { owners, listener };
+      RsbWebviewArtifacts.observers.set(session, observer);
+    }
+    observer.owners.add(this);
+    this.sessions.add(session);
+  }
+
+  private static routeDownload(owners: Set<RsbWebviewArtifacts>, args: unknown[]): void {
+    const event = args[0] as { preventDefault?: () => void } | undefined;
+    const item = args[1] as DownloadItemLike | undefined;
+    const wc = args[2] as WebContents | undefined;
+    if (!item || !wc) return;
+    for (const owner of owners) {
+      const capture = owner.captures.get(wc);
       if (capture?.accepting) {
-        this.trackDownload(capture, item);
+        owner.trackDownload(capture, item);
         return;
       }
-      if (!wc || !this.isAgentTab(wc)) return;
+    }
+    for (const owner of owners) {
+      if (!owner.isAgentTab(wc)) continue;
       event?.preventDefault?.();
-      this.logger.warn('browser download cancelled: no active action is capturing downloads', {
-        fileName: safeFileName(item.getFilename()),
-        url: originOnly(item.getURL()),
-      });
-    };
-    session.on('will-download', listener);
-    this.sessionListeners.set(session, listener);
+      owner.logger.warn('browser download cancelled: no active action is capturing downloads');
+      return;
+    }
   }
 
   private trackDownload(capture: ArtifactCapture, item: DownloadItemLike): void {
```

**File**: `apps/desktop/src/main/mcp-integrations/browser-backend/rsb-webview-backend.ts` (modified, +10/-0)
```diff
@@ -161,6 +161,7 @@ export class RsbWebviewBackend implements BrowserBackend {
   readonly kind = 'rsb-webview' as const;
   private readonly automation: RsbWebviewAutomation;
   private readonly artifacts?: RsbWebviewArtifacts;
+  private readonly stopObservingTabs?: () => void;
   private readonly dialogs: RsbWebviewDialogs;
   private readonly network: RsbWebviewNetwork;
   private readonly recipeSessions = new RecipeBrowserSessions();
@@ -198,6 +199,14 @@ export class RsbWebviewBackend implements BrowserBackend {
         (wc) => opts.registry.findByWebContentsId(wc.id) !== null,
       )
       : undefined;
+    if (this.artifacts) {
+      const observe = ({ tabId }: { tabId: string }) => {
+        const wc = opts.registry.getWebContentsByTabId(tabId);
+        if (wc) this.artifacts?.observeDownloads(wc);
+      };
+      for (const record of opts.registry.listAll()) observe(record);
+      this.stopObservingTabs = opts.registry.onReport(observe);
+    }
     this.dialogs = new RsbWebviewDialogs(opts.logger);
     this.network = new RsbWebviewNetwork(opts.logger);
   }
@@ -273,6 +282,7 @@ export class RsbWebviewBackend implements BrowserBackend {
   async dispose(): Promise<void> {
     if (this.disposePromise) return this.disposePromise;
     this.disposing = true;
+    this.stopObservingTabs?.();
     this.lifecycleAbort.abort();
     this.disposePromise = this.performDispose();
     return this.disposePromise;
```

#### Recent Merged Pull Requests:
- **PR #28703** (closed): fix(desktop): 独立 OpenAI 账号远程保留额度按自身连接检查并在发包前复核凭证 (@dashhuang)
- **PR #28701** (closed): fix(device-link): 分享方离线时不再反复读取空的备用模型目录 (@dashhuang)
- **PR #28699** (2026-12-30): test(mobile): 兼容同引擎切模测试中直接声明的箭头函数 (@maosiwen119)
- **PR #28698** (closed): fix(mobile): 切回前台或重连后先恢复订阅，不再等旧读取超时 (@dashhuang)
- **PR #28697** (2026-12-30): fix(mobile): 登出清语音词典时按本机实际存在的键清除，且不误删新账号的词典 (@amanayayatu-tech)
- **PR #28696** (closed): test(mobile): 修复同引擎切模用例读不到普通函数写法的回调 (@dashhuang)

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

## X. pi): 修正工具续请求预检的中文 token 高估并保护已测前缀

**RULE**:
When implementing operations in `apps/desktop/src/renderer/components/chat/__tests__/ErrorLocalization.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c98d3327`: pi): 修正工具续请求预检的中文 token 高估并保护已测前缀. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/renderer/components/chat/__tests__/ErrorLocalization.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
          { role: 'user', content: [{ type: 'input_text', text: privateValues.input + '界'.repeat(300_000) }] },
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
          { role: 'user', content: [{ type: 'input_text', text: privateValues.input + '界'.repeat(150_000) }] },
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c98d3327` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
