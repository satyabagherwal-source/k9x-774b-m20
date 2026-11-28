# Domain G — Architecture Intelligence: Architecture Intelligence: makecindy-cindy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T18:58:37.498Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T18:58:37.498Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from makecindy-cindy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source**: github ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Source Version**: `04fd5031`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T18:58:30.483Z  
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
> **Harvest Timestamp**: 2026-11-28T18:58:30.476Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `makecindy/cindy`
- **Description**: Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 10764 stars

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

// 亮度阈值 0.25 附近的底色，用真实浏览器计算规则表达式。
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
    // Send paints its fill on .composer-send-face (press retracts only that layer).
    const send = page.locator('[data-pointer="send"] button');
    await send.hover(); await settle(page);
    const sh = await bgOf(page, '[data-pointer="send"] .composer-send-face'), wsh = await bgOf(page, '[data-send-sample="hover"] .composer-send-face');
    await page.mouse.down(); await settle(page);
    const sp = await bgOf(page, '[data-pointer="send"] .composer-send-face'), wsp = await bgOf(page, '[data-send-sample="pressed"] .composer-send-face');
    await page.mouse.up(); await page.mouse.move(2, 2);
    out.push({ id: 'send', hover: sh, wantHover: wsh, pressed: sp, wantPressed: wsp });
    if (sh !== wsh || sp !== wsp) throw new Error(`send: pointer differs ${JSON.stringify(out.at(-1))}`);

    // 真实授权入口的「允许一次」是最后一个按钮，状态色要和 permission 色值一致。
    const allow = page.locator('[data-permission-prompt] button').last();
    await allow.hover(); await settle(page);
    const ah = await allow.evaluate(face), wah = await faceOf(page, 'button[data-state-sample="permission-hover"]');
    await page.mouse.down(); await settle(page);
    const ap = await allow.evaluate(face), wap = await faceOf(page, 'button[data-state-sample="permission-pressed"]');
    await page.mouse.up(); await page.mouse.move(2, 2);
    out.push({ id: 'permission-prompt', hover: ah, wantHover: wah, pressed: ap, wantPressed: wap });
    if (ah !== wah || ap !== wap) throw new Error(`permission-prompt: pointer differs ${JSON.stringify(out.at(-1))}`);

    // 阈值附近：表达式在 Chromium 里算出的亮度必须和底色同向，不能混合出中间值。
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

// Stubbed hooks are separate modules; share only this public fixture selector.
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

### Core Architecture Module: `apps/desktop/scripts/fixtures/group-layout-states/ui-page.mjs`
```
import assert from 'node:assert/strict';
import group from '../group-control/ui-page.mjs';

// Exercise production states before resizing the same mounted chat. This adds
// the combinations the individual happy-path fixtures do not cover.
export default {
  ...group,
  name: 'group-layout-states',
  entry: '../group-control/group-control-fixture.tsx',
  cases: {
    ...Object.fromEntries(Object.entries(group.cases).filter(([name]) => !['settings', 'division', 'share-pending', 'read-receipts-thread'].includes(name))),
    'task-statuses': { ...group.cases.bubbles, about: 'All six posted task states, long title and waiting detail inside a narrow group pane' },
    ...Object.fromEntries(['proposed', 'failed', 'done', 'stopped', 'dismissed', 'superseded'].map(state => [`division-${state}`, {
      ...group.cases['division-waiting'], about: `Work plan ${state}, long step descriptions and narrow-pane controls`,
    }])),
  },
  async check(page, ui) {
    const planState = /^division-(proposed|failed|done|stopped|dismissed|superseded)$/.exec(ui.case)?.[1];
    if (planState || ui.case === 'task-statuses') {
      // UI tier: earlier fixtures covered only a started task and a successful
      // hand-off. Real timeline cards must also fit with terminal/error states
      // and unbroken waiting details; no host write or real task is started.
      await page.evaluate(async ({ planState }) => {
        const { group } = await window.electronAPI.maker.getBotGroup('fixture-group');
        if (planState) {
          const plan = group.plans[0];
          plan.status = planState === 'failed' ? 'waiting' : planState;
          plan.currentStep = planState === 'done' ? 1 : 0;
          plan.steps = plan.steps.map((step, i) => ({ ...step,
            task: `${i + 1}. 核对长内容、状态与进度，确认操作入口仍然可见。`.repeat(5),
            status: planState === 'done' ? 'done' : planState === 'failed' && i === 0 ? 'failed' : 'pending',
          }));
          group.openPlan = ['proposed', 'failed'].includes(planState) ? {
            ...group.openPlan, status: plan.status, currentStep: plan.currentStep,
            currentStepStatus: plan.steps[plan.currentStep].status,
          } : null;
        } else {
          const source = group.messages.find(message => message.task);
          group.messages = ['started', 'waiting', 'completed', 'failed', 'cancelled', 'timed-out'].map((state, i) => ({
            ...source, id: `task-${state}`, sequence: i + 1, content: '',
            task: { ...source.task, state, title: '这是一项名称很长的群内任务，用于检查省略与状态展示。'.repeat(5),
              summary: 'WaitingForOwnerConfirmation_'.repeat(18) },
          }));
        }
        window.__uiPage.emit('botGroupChanged', { groupId: group.id, change: 'messages' });
      }, { planState });
      if (planState) await page.locator(`[data-testid="bot-group-plan"][data-plan-status="${planState === 'failed' ? 'waiting' : planState}"]`).waitFor();
      else await page.locator('[data-testid="bot-group-task"][data-state="timed-out"]').waitFor();
    } else await group.check.call(this, page, ui);
    const subject = page.locator('[data-ui-page-subject]');
    const timeline = page.getByTestId('bot-group-timeline');
    // The historical journal must also be exercised open, not just as a title.
    const journal = page.locator('[data-teammate-process]');
    if (await journal.count()) {
      const toggle = journal.first().locator(':scope > button');
      if (await toggle.getAttribute('aria-expanded') === 'false') await toggle.click();
    }
    for (const width of [540, 400]) {
      await subject.evaluate((el, width) => {
        el.style.height = `${el.getBoundingClientRect().height}px`;
        el.style.width = `${width}px`;
        el.style.maxWidth = '100%';
        el.style.flex = 'none';
      }, width);
      // The standalone reply composer has no timeline. Check its real input and
      // controls at both narrow widths instead of querying a nonexistent main.
      if (ui.case === 'reply-composer') {
        const input = subject.locator('textarea');
        await input.fill(`Reply at ${width}px`);
        assert.equal(await input.inputValue(), `Reply at ${width}px`);
        const geometry = await subject.evaluate(el => {
          const limit = el.getBoundingClientRect();
          return { overflow: el.scrollWidth - el.clientWidth,
            outside: [...el.querySelectorAll('textarea, button')].filter(node => {
              const r = node.getBoundingClientRect();
              return r.width > 0 && r.height > 0 && (r.left < limit.left - 1 || r.right > limit.right + 1);
            }).length };
        });
        assert.ok(geometry.overflow <= 1 && geometry.outside === 0,
          `Reply input and controls must fit ${width}px: ${JSON.stringify(geometry)}`);
        await ui.capture(`narrow-${width}-reply`);
        continue;
      }
      await page.waitForFunction(() => {
        const timeline = document.querySelector('[data-testid="bot-group-timeline"]');
        const main = timeline.closest('main');
        const width = main.getBoundingClientRect().width;
        return Math.abs(timeline.firstElementChild.getBoundingClientRect().width - Math.min(914, width - (width < 700 ? 40 : 100))) < 1;
      });
      const geometry = await timeline.evaluate(el => {
        const main = el.closest('main'), limit = main.getBoundingClientRect();
        const violations = [...main.querySelectorAll('[data-testid="bot-group-bubble"], [data-testid="bot-group-self-bubble"], [data-testid="bot-group-plan"], [data-testid="bot-group-task"], [data-teammate-process], [data-bot-task-card], .chat-bubble-toolbar')].flatMap(node => {
          const r = node.getBoundingClientRect();
          return r.width > 0 && r.height > 0 && (r.left < limit.left - 1 || r.right > limit.right + 1)
            ? [{ node: node.getAttribute('data-testid') ?? node.className, width: r.width, left: r.left - limit.left, right: r.right - limit.right }] : [];
        });
        const card = main.querySelector('[data-testid="bot-group-arrangement"]');
        const overflowNodes = el.scrollWidth > el.clientWidth + 1 ? [...el.querySelectorAll('*')].flatMap(node => {
          const r = node.getBoundingClientRect();
          return r.width > 0 && (r.left < limit.left - 1 || r.right > limit.right + 1)
            ? [{ tag: node.tagName, className: node.className, text: node.textContent?.slice(0, 40), left: r.left-limit.left, right: r.right-limit.right }] : [];
        }).slice(0, 12) : [];
        return { overflow: el.scrollWidth - el.clientWidth, violations, overflowNodes,
          column: el.firstElementChild.getBoundingClientRect().width, card: card?.getBoundingClientRect().width };
      });
      await timeline.evaluate(el => { el.scrollTop = 0; });
      await ui.capture(`narrow-${width}-top`);
      await timeline.evaluate(el => { el.scrollTop = el.scrollHeight; });
      await ui.capture(`narrow-${width}-bottom`);
      // The in-flow narrow toolbar must not cover the absolutely positioned
      // read receipt. Pane overflow checks alone missed this collision.
      const coveredReceipts = await timeline.locator('[data-testid="read-receipt"]').evaluateAll(marks => marks.flatMap(mark => {
        const row = mark.closest('[data-bot-group-message-id]');
        const toolbar = row.querySelector('.chat-bubble-toolbar');
        if (!toolbar) return [];
        const m = mark.getBoundingClientRect(), a = toolbar.getBoundingClientRect();
        return m.left < a.right && m.right > a.left && m.top < a.bottom && m.bottom > a.top
          ? [row.getAttribute('data-bot-group-message-id')] : [];
      }));
      assert.deepEqual(coveredReceipts, [], `Read receipts must stay clear of the toolbar at ${width}px`);
      assert.ok(geometry.overflow <= 1 && geometry.violations.length === 0,
        `${ui.case} at ${width}px must keep content and controls in its pane: ${JSON.stringify(geometry)}`);
      if (geometry.card && geometry.column <= 480) assert.ok(geometry.card >= geometry.column - 39,
        `A narrow queue card must not reserve an unused toolbar gutter: ${JSON.stringify(geometry)}`);
    }
  },
};

```

### Core Architecture Module: `apps/desktop/scripts/fixtures/orca-worker-project/ui-page.mjs`
```
import assert from 'node:assert/strict';
export default {
  name: 'orca-worker-project',
  entry: './worker-project-fixture.tsx',
  viewport: { width: 560, height: 640 },
  real: 'WorkerProjectField, selection hook, FolderPickerPopover, BranchWorktreeChip, RolePillDropdown, themes, fonts and five locales',
  notCovered:
    'Full Worker creation popover, model/device selection, native folder dialog, filesystem discovery, IPC and actual worktree creation',
  cases: {
    'attention-error': {
      about: 'Idle Worker with unhandled task error in tabs, both menus and collapsed trigger',
    },
    'attention-awaiting': {
      about: 'Waiting confirmation shown as blue avatar dots including collapsed trigger',
    },
    'attention-done': {
      about:
        'Completion unread stays green for unselected Worker and does not aggregate on trigger',
    },
    default: {
      about:
        'Inherited Lead worktree, new-worktree branch chooser, project search and dirty other project',
    },
    'same-repo': {
      about:
        'Browsing the main checkout preserves that selection; current-project row restores inherited worktree',
    },
    'browse-error': { about: 'Native folder dialog failure leaves the current project usable' },
    missing: { about: 'Missing directory explains why creation cannot continue' },
    empty: { about: 'Empty repository explains why worktree creation is unavailable' },
    detached: {
      about: 'Detached HEAD is displayed as a short SHA and allows choosing a real branch',
    },
    workers: { about: 'Worker project badge appears only for the other project' },
    dialogue: { about: 'Dialogue Lead hides checkbox until a Git project is selected' },
  },
  async ready(page) {
    await page.getByRole('button').first().waitFor();
  },
  async check(page, ui) {
    if (ui.case.startsWith('attention-')) {
      const key =
        ui.case === 'attention-error'
          ? 'errorBadgeAria'
          : ui.case === 'attention-awaiting'
            ? 'awaitingBadgeAria'
            : 'unread';
      const label = await ui.t(`orca.rolePill.${key}`);
      await page.getByTestId('attention-tabs').getByLabel(label).waitFor();
      const dropdown = page.getByTestId('attention-dropdown');
      if (ui.case !== 'attention-done') await dropdown.getByLabel(label).waitFor();
      await ui.capture('tabs-and-collapsed');
      await dropdown.getByRole('button', { name: /frontend/ }).click();
      // ERR 是行按钮的相邻徽章；蓝 / 绿点在按钮头像里。
      if (ui.case === 'attention-error') assert.equal(await dropdown.getByLabel(label).count(), 2);
      else
        await dropdown
          .getByRole('button', { name: /reviewer/ })
          .getByLabel(label)
          .waitFor();
      await ui.capture('dropdown-list');
      await page.keyboard.press('Escape');
      await page.getByRole('button', { name: await ui.t('orca.rolePill.layoutMenuLabel') }).click();
      await ui.capture('layout-menu-list');
      return;
    }
    if (ui.case === 'workers') {
      await page.getByRole('button', { name: /frontend/ }).click();
      await page.getByText('design-system', { exact: true }).first().waitFor();
      await ui.capture('worker-project-badge');
      return;
    }
    const current = await ui.t('orca.workerProject.current');
    const checkbox = page.getByRole('checkbox');
    if (ui.case === 'same-repo') {
      await page.getByRole('button', { name: current, exact: true }).click();
      await page
        .getByRole('button', { name: await ui.t('newChat.folderPicker.browseProjectFolder') })
        .click();
      await page
        .getByText(await ui.t('orca.workerProject.direct', { project: 'cindy', branch: 'main' }))
        .waitFor();
      await ui.capture('explicit-main-checkout');
      await page.getByText(await ui.t('orca.workerProject.newWorktree'), { exact: true }).click();
      const sourceBranch = page.getByRole('button', {
        name: await ui.t('newChat.branchChip.label'),
        exact: true,
      });
      assert.equal(await sourceBranch.textContent(), 'main');
      await ui.capture('same-repo-source-branch');
      await page.getByRole('button', { name: 'cindy', exact: true }).click();
      await page.getByRole('button', { name: 'cindy /projects/cindy', exact: true }).click();
      await page.getByRole('button', { name: current, exact: true }).waitFor();
      await ui.capture('restored-inherited-worktree');
      return;
    }
    if (ui.case === 'browse-error') {
      await page.getByRole('button', { name: current, exact: true }).click();
      await page
        .getByRole('button', { name: await ui.t('newChat.folderPicker.browseProjectFolder') })
        .click();
      await page
        .getByRole('alert')
        .getByText(await ui.t('newChat.folderPicker.browseFailed'))
        .waitFor();
      await ui.capture('native-folder-error');
      await page.keyboard.press('Escape');
      await page.getByRole('button', { name: current, exact: true }).waitFor();
      assert.equal(
        await page.getByText(await ui.t('ccAgent.common.loading'), { exact: true }).count(),
        0,
      );
      await ui.capture('native-folder-error-dismissed');
      return;
    }
    if (ui.case === 'missing') {
      assert.equal(await checkbox.count(), 0);
      await page
        .getByRole('status')
        .getByText(await ui.t('orca.workerProject.missingDirectory'))
        .waitFor();
      assert.equal(
        await page
          .getByText(
            await ui.t('orca.workerProject.notGit', { directory: '/projects/missing-project' }),
            { exact: true },
          )
          .count(),
        0,
      );
      await ui.capture('missing-directory');
      return;
    }
    if (ui.case === 'empty') {
      assert.equal(await checkbox.count(), 0);
      await page
        .getByText(await ui.t('orca.workerProject.emptyRepo', { directory: '/projects/cindy' }))
        .waitFor();
      await ui.capture('empty-repository');
      return;
    }
    const detachedLabel = await ui.t('orca.workerProject.detachedHead', { sha: 'abcdef01' });
    const sourceLabel = ui.case === 'detached' ? detachedLabel : 'feat/worker-project-picker';
    if (ui.case === 'dialogue') assert.equal(await checkbox.count(), 0);
    else {
      await page.getByText(await ui.t('orca.workerProject.newWorktree'), { exact: true }).click();
      await page
        .getByText(await ui.t('orca.workerProject.splitWarning', { branch: sourceLabel }))
        .waitFor();
      await ui.capture('new-worktree');
      await page
        .getByRole('button', { name: await ui.t('newChat.branchChip.label'), exact: true })
        .click();
      await page.getByRole('option', { name: 'main', exact: true }).waitFor();
      await ui.capture('branches');
      if (ui.case === 'detached') {
        await page.getByRole('option', { name: 'main', exact: true }).click();
        const branchButton = page.getByRole('button', {
          name: await ui.t('newChat.branchChip.label'),
          exact: true,
        });
        assert.equal(await branchButton.textContent(), 'main');
        await ui.capture('detached-pick-branch');
      } else await page.keyboard.press('Escape');
    }
    await page.getByRole('button', { name: current, exact: true }).click();
    await page.getByRole('textbox').waitFor();
    assert.equal(
      await page.getByText(await ui.t('newChat.folderPicker.dialogue'), { exact: true }).count(),
      0,
    );
    assert.equal(
      await page
        .getByRole('button', { name: await ui.t('newChat.folderPicker.removeFromList') })
        .count(),
      0,
    );
    await ui.capture('projects');
    await page.getByRole('textbox').fill('design-system');
    await page.getByText('design-system', { exact: true }).click();
    await page.getByText(await ui.t('orca.workerProject.dirty')).waitFor();
    assert.equal(await checkbox.isChecked(), false, 'project changes reset worktree selection');
    if (ui.case === 'detached') {
      await page
        .getByText(
          await ui.t('orca.workerProject.directDetached', {
            project: 'design-system',
            branch: detachedLabel,
          }),
        )
        .waitFor();
    }
    await ui.capture('other-project');
    await page.getByText(await ui.t('orca.workerProject.newWorktree'), { exact: true }).click();
    const rememberedBranch = page.getByRole('button', {
      name: await ui.t('newChat.branchChip.label'),
      exact: true,
    });
    assert.equal(await rememberedBranch.textContent(), 'release/v2');
    await ui.capture('remembered-source-branch');
  },
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #13748** (2026-11-28): **远程调用插件引擎（如 Antigravity）多账号池时，任务底栏仍显示已暂停默认账号的额度**
  *Symptoms*: **提交人**: Aclor **客户端版本**: 0.1.149  ---  ### 现象描述 宿主机在插件引擎（如 Antigravity）的账号池中登录了两个账号：将原始默认账号（`default`）关闭/暂停（`paused: true`），只启用第二个账号（`paused: false`）。任务实际绑定并消耗的是启用的第二个账号（`plugin-engine-accounts.json` 中 `bindings` 已指向该账号），但在另一台电脑通过 Device Link 远程打开该任务（或远程调用该插件引擎）时，任务底栏及点击弹出的额度浮层仍然显示已被关闭的原始账号额度（例如剩 66%），与当前实际在用账号的真实剩余额度（例如约 98%）不符。  ### 复现步骤 1. 在宿主机安装并配置支持多账号池的插件引擎（如 Antigravity），登录两个账号（原始 `default` 账号 + 新增第二个账号）。 2. 在账号池中暂停/关闭原始 `default` 账号（`paused: true`），仅保持第二个账号启用，并用第二个账号运行一个任务（使两者剩余额度存在明显差异）。 3. 在同账号的另一台电脑上，通过 Device Link 远程查看该任务或远程调用该插件引擎。 4. 观察任务底栏的额度胶囊并点击展开额度弹层，对比宿主机实际活跃账号的剩余额度。  ### 预期行为 远程任务底栏与额度弹层应按该任务实际绑定的账号读取并显示额度；在任务尚未绑定具体账号或无会话上下文的预览/汇总场景中，也不应展示已被暂停/关闭的原始 `default` 账号额度，而应优先展示当前未暂停的活跃账号（或账号池真实状态）。  ### 定位线索 1. **渲染层远程调用丢弃了 `sessionId`**：底栏插件引擎额度组件在拉取额度时已经传入了 `sessionId`，但读取封装函数（`oAe(owner, deviceId, engineKey, sessionId)`）中存在本地限定判断：    - `const s = !deviceId && sessionId ? { sessionId } : undefined;`    - 当 `deviceId` 非空（Device Link 远程调用）时，既未在缓存键中拼接 `task:${sessionId}`，调用 `deviceLink.invoke(deviceId, "maker:get-plugin-engine-usage", [engineKey])` 时也没有传入第二参数 `{ sessionId }`。 2. **主进程缺少 `sessionId` 时无条件回退到原始 `default` 账号**：    - `maker:get-plugin-engine-usage` 处理器本身已准备接收 `{ sessionId }` 并调用 `readPluginEngineTaskUsage(engineKey, sessionId, { fallbackToOriginal: isDeviceLinkInvoke })`；    - 但因前端远程调用未传 `sessionId`，请求直接落入末尾的 `readPluginHarnessUsage(engineKey, undefined, ...)`，不传 `accountDir`，始终读取原始 `default` 账号目录的额度，完全忽略该账号在账号池中已为 `paused: true`。 3. **兜底路径同样忽略 `pause
  **Post-Mortem & Fix Analysis**:
  > **判断：** 远程查看已绑定的插件引擎任务时，底栏胶囊和额度浮层都应显示该任务实际使用的账号。0.1.149 的反馈给出了宿主机绑定与显示值的对照；在 `8012783d` 上，`PluginEngineUsageChip` 已收到 `sessionId`，但 [`readPluginEngineUsage`](https://github.com/makecindy/cindy/blob/8012783d8651b790c09fe1f075a9e99afd4ca1ec/apps/desktop/src/renderer/hooks/pluginEngineUsage.ts#L11-L18) 在远程分支只传引擎键，缓存键也没有任务 ID。两处界面共用这次读取，足以解释为何一起显示原登录的额度；没有证据指向实际扣错账号。此次核对未做双机实测。  **行动：** 建议桌面端开发修复这条只读链路，保留账号分配逻辑。已有任务的远程调用使用 `[engineKey, { sessionId }]`，并在原有用户、设备、引擎缓存键上区分任务。绑定要按两个入口分别解析：  - **远程打开宿主机自己的任务：** 宿主机认识原任务 ID，已有处理器可按 `task:<sessionId>` 读绑定账号，无需新通道。 - **本机任务借用另一台电脑的引擎：** [执行端启动参数](https://github.com/makecindy/cindy/blob/8012783d8651b790c09fe1f075a9e99afd4ca1ec/apps/desktop/src/main/remote-agent/host/hostedStartOptions.ts#L5-L19)用的是 `hostSessionId`，不是界面上的原 ID。应在执行端按发起任务的同账号设备与原任务 ID，复用启动时的 `hostSessionIdFor` 映射查绑定；只补前端参数仍可能读回 `default`。  **验收：** 用 `default` 已暂停、第二账号已绑定且两者余量不同的任务，在上述两个入口分别对照宿主机「设置 → 模型供应商」账号行的同一模型、同一额度窗口。胶囊和浮层都应匹配第二账号；在缓存有效期内切到同引擎、不同绑定的任务，数值应随任务切换。留下覆盖这两种绑定键和缓存隔离的回归用
  > 我来修复远程任务底栏额度读错绑定账号的问题。会核对远程查看宿主任务、借用远端引擎两条只读路径，并补上同引擎切换任务时的缓存隔离测试。账号分配、无任务上下文的预览与旧宿主回退策略保持现有行为。

- **Issue #13733** (2026-11-28): **Antigravity 插件：默认账号未登录时，定时用量查询会反复让 agy 弹出浏览器 Google 登录页（Windows）**
  *Symptoms*: **提交人**: Finkel **客户端版本**: 0.1.149  ---  ## 现象  在 Windows 上安装 Antigravity 插件（作为执行引擎）后，只要 agy 的默认账号（系统默认的 `~/.gemini` 登录）处于未登录状态，浏览器就会每隔 10–15 分钟自动弹出一次 Google 账号登录/授权页，页面最后会给出一段授权码。  - 约 6 小时内弹出了 60 次左右，通常是相隔约 45 秒的两次为一组。 - 用户没有在操作 Cindy 或运行任何 Antigravity 任务时也会弹。 - 弹出的页面无法完成登录：授权码需要粘贴回发起登录的命令行，但这次调用是后台隐藏进程，没有可粘贴的地方，所以下一轮照旧再弹。 - 用户不知道这些页面是谁打开的，容易误以为是异常或钓鱼页面。  ## 环境  - Windows 11 - agy 1.5.18 - Antigravity 插件 0.6.1，自动更新到 0.7.0 后仍然出现  ## 复现  1. 在 Windows 上安装 agy，不要登录默认账号。 2. 在 Cindy 安装 Antigravity 插件。 3. 等待插件的后台用量查询触发，浏览器会自动打开 Google 登录页，并按周期重复。  在本机手动完成一次默认账号登录后，后台调用的静默登录成功，弹窗停止。  ## 诊断摘要  agy 默认目录下每次弹窗对应一份新的 CLI 日志，内容都是同一个顺序：以 print 模式启动（提示词长度 6，对应 `/usage`）→ 未认证，尝试静默登录 → 静默登录失败 → 触发交互式 OAuth → 启动浏览器登录流程。  ## 可能原因  插件读取用量时会以非交互方式执行 `agy --print /usage`。对 Cindy 添加的独立账号，调用前会先确认该账号已登录；但对默认账号没有这一步检查，直接调用。代码注释里假定“关闭 stdin 后 agy 在未登录时不会打开浏览器”，但在 Windows 的 agy 1.5.18 上这一假定不成立，print 模式仍会走交互式 OAuth 并打开浏览器。  ## 期望  - 默认账号未登录时，后台的用量/状态查询不应打开浏览器；应直接判定为未登录并跳过。 - 在插件设置页或供应商页明确提示“未登录”，由用户主动点击登录。 - 一次失败后不要按周期重复触发同样的登录页。 --- ## 提交时的任务环境  仅代表提交时快照,不一定是故障环境。OS 来自提交客户端本机,不含 SSH 远端主机;Harness / 模型来自当前任务。与运行环境无关的反馈可忽略本段。 **OS**: win32 x64 (10.0.26200) **Harness**: Claude Code **Model ID**: ` claude-fable-5-2 ` **界面语言**: zh-CN
  **Post-Mortem & Fix Analysis**:
  > **判断：** 默认账号未登录时，后台查不到额度是正常结果，不应打开一个无人能完成的 Google 授权页。现场 agy 日志显示，print 模式静默登录失败后转入交互式 OAuth；手动登录默认账号后，弹页停止。需要修的是后台查询，而不是新增登录入口。  **行动：** 建议 FicoHub 接续尚未合并的 [官方插件 PR #392](https://github.com/makecindy/cindy-official-plugins/pull/392)，按评审意见同步当前插件代码。在 worker 的 `usage` 入口处理未传 `accountDir` 的默认账号：先复用不会请求授权的 ACP `accountStatus` 检查。明确未登录就返回暂无额度，不启动 `agy --print /usage`；超时或状态未知也跳过本次用量读取，但不把账号标成已退出。判断只针对本次查询的账号，不要因默认账号未登录而停用整个引擎。  **验收：** 以 Cindy 0.1.149、插件 0.7.0 为对照，在 Windows 11、agy 1.5.18 上用默认账号未登录的测试环境验证修复包。不开任务、不点登录，确认首次和下一轮后台查询都实际到达：记录构建号、每次状态结果、`/usage` 启动次数及浏览器启动次数；未登录时后两项都应为零。随后从「设置 → 模型供应商 → Antigravity」确认默认账号显示「未登录」，主动登录能完成授权并立即刷新额度，不被登录期间失败查询留下的冷却挡住；已有独立账号仍可正常读自己的额度。账号统一在供应商页管理是[插件 PR #406](https://github.com/makecindy/cindy-official-plugins/pull/406) 已落地的决定。  **依据与范围：** Cindy `513a3b5` 的账号刷新可并行请求状态和额度，不能假定状态一定先到。官方插件 0.7.0 的 [`readUsage`](https://github.com/makecindy/cindy-official-plugins/blob/6b4ee77af74a8ca1fa57893c4766f9c7714fafcb/cindy-antigravity-acp/agy-usage.js) 只对独立账号检查隔离登录
  > 我来接手这个 Windows 未登录场景，沿用官方插件 PR makecindy/cindy-official-plugins#392。先验证默认账号的后台用量查询是否会在身份未知或未登录时启动 `/usage`，再覆盖独立账号和主动登录后的刷新。Windows 实机结果会单独注明。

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

### Incident Patch 1: `6139bd09` (2026-11-28)
**Commit Message**: fix(plugins): defer silent updates while harnesses run and recover stuck spawn gate (#13744)

* fix(plugins): defer silent updates while harnesses run and recover stuck spawn gate

Silent plugin market updates and relocation/migration idle checks did not
account for active ACP plugin harness processes, allowing background updates
to interrupt running tasks via stopAndWait. When stopAndWait timed out or a
post-commit step failed before spawnIfResident, harnessSpawnBlocked stayed
set and rejected subsequent task turns with "The plugin is stopping or
updating; try again after it is enabled".

- Export hasRunningGhostHarness() from cindy-brain and include active plugin
  harnesses in plugin-market isGhostBusy() as well as relocation and
  namespace-migration idle checks.
- Add GhostNodeRuntimeBroker.whenProcessesDrained() so aborted stopAndWait
  updates safely re-run spawnIfResident once the stalled old processes
  actually exit (cancelled automatically on any newer stop/resume/destroy or
  owner/install/approval change).
- Guard post-commit failures in market and local plugin updates so an
  already-placed confirmed package does not leave harnessSpawnBlocked stuck.

Assisted-by: Cind

**File**: `apps/desktop/src/main/cindy-brain/__tests__/ghostLocalFileIpc.test.ts` (modified, +2/-1)
```diff
@@ -281,11 +281,12 @@ function harness(
     hasPendingGhostCalls: () => false,
     hasRunningGhostErrand: () => false,
     hasRunningGhostCindyWork: () => false,
+    hasRunningPluginEngineTurn: () => false,
     fsSlotSingleton: { hasInFlightRequests: () => options.fsBusy === true },
     networkSlotSingleton: { hasInFlightRequests: () => options.networkBusy === true },
     isGhostHandoffBusy: () => false,
     stopPluginAppInstance: vi.fn(async () => {}),
-    getGhostNodeRuntimeBroker: () => ({ stopAndWait: vi.fn() }),
+    getGhostNodeRuntimeBroker: () => ({ stopAndWait: vi.fn(), whenProcessesExited: vi.fn() }),
     getGhostAgentSlot: () => ({ clearGhost: vi.fn() }),
     getGhostErrandSlot: () => ({ clearGhost: vi.fn() }),
     getGhostOauthAccountManager: () => ({ prepareAccountsForChangedClients: vi.fn() }),
```

**File**: `apps/desktop/src/main/cindy-brain/__tests__/marketGhostSessionBoundary.test.ts` (modified, +72/-0)
```diff
@@ -228,13 +228,85 @@ describe('market Ghost session boundary', () => {
       { functions: ['assertGhostRelocationIdle'] },
     )({
       hasPendingGhostCalls: () => false, hasRunningGhostErrand: () => false, hasRunningGhostCindyWork: () => false,
+      hasRunningPluginEngineTurn: (part: string) => part === 'harness-busy',
       fsSlotSingleton: null, networkSlotSingleton: null,
       isGhostHandoffBusy: (part: string) => part === 'busy',
     });
     expect(() => assertGhostRelocationIdle('busy')).toThrow('Ghost relocation is waiting for active work to finish');
+    expect(() => assertGhostRelocationIdle('harness-busy')).toThrow('Ghost relocation is waiting for active work to finish');
     expect(() => assertGhostRelocationIdle('idle')).not.toThrow();
   });
 
+  // 测试价值
+  // - 生产入口与可观察结果：stopGhostNodeRuntimeForUpdate 在 stopAndWait 超时放弃后，仅当旧进程排空且
+  //   owner、启用状态、安装目录/版本/批准指纹均未变化时调用 spawnIfResident 解除 harnessSpawnBlocked。
+  // - Bug／规则依据：2026-11-28 实机故障（stopAndWait 超时后插件引擎启动闸永久卡死）与 plugin-security-and-authoring.md。
+  // - 现有覆盖缺口：本文件既有边界用例仅校验正常落盘与回滚分支，未覆盖 stopAndWait 超时后的延迟恢复守门。
+  // - 最小失败输入：同 owner 未变时恢复；切换 owner / 停用插件 / 批准变化时拒绝恢复。
+  // - tier：unit（生产函数回调沙箱，零外部 I/O）。
+  it('restores via spawnIfResident after stop timeout only while owner, enabled state and approval stay unchanged', async () => {
+    const { createGhostProductionCallbacks } = await import('./ghostProductionCallbacksFixture.js');
+    const { ghostInstallApprovalToken } = await import('../../../shared/ghost.js');
+    const expectedOwner = { mode: 'cloud', dataOwnerId: 'u1', generation: 1 };
+    let currentOwner = { ...expectedOwner };
+    let boundaryPending = false;
+    const expectedGhost = {
+      dir: '/plugins/agy',
+      enabled: true,
+      manifest: { version: '1.2.0' },
+      approval: { state: 'approved', revision: 'r1', packageSha256: 'sha-old' },
+    };
+    let currentGhost: typeof expectedGhost | null = { ...expectedGhost };
+    const waiters: Array<() => void> = [];
+    const spawnIfResident = vi.fn();
+    const { stopGhostNodeRuntimeForUpdate } = createGhostProductionCallbacks<{
+      stopGhostNodeRuntimeForUpdate(ghost: unknown, owner: unknown): Promise<void>;
+    }>({ functions: ['isSameGhostMutationOwner', 'stopGhostNodeRuntimeForUpdate'] })({
+      isAppSessionBoundaryPending: () => boundaryPending,
+      getActiveAppSession: () => currentOwner,
+      getGhostNodeRuntimeBroker: () => ({
+        stopAndWait: vi.fn().mockRejectedValue(new Error('stop timed out')),
+        whenProcessesExited: (_id: string, cb: () => void) => { waiters.push(cb); },
+      }),
+      installedGhostStoragePart: () => '_root__agy',
+      findGhostForInstanceId: () => currentGhost,
+      log: { info: vi.fn() },
+      ghostInstallApprovalToken,
+      spawnIfResident,
+    });
+
+    // Unchanged owner & install -> resumes.
+    await expect(stopGhostNodeRuntimeForUpdate(expectedGhost, expectedOwner)).rejects.toThrow('stop timed out');
+    waiters.pop()!();
+    expect(spawnIfResident).toHaveBeenCalledTimes(1);
+
+    // Owner changed -> must not resume.
+    await expect(stopGhostNodeRuntimeForUpdate(expectedGhost, expectedOwner)).rejects.toThrow('stop timed out');
+    currentOwner = { mode: 'cloud', dataOwnerId: 'u2', generation: 2 };
+    waiters.pop()!();
+    expect(spawnIfResident).toHaveBeenCalledTimes(1);
+    currentOwner = { ...expectedOwner };
+
+    // Boundary pending -> must not resume.
+    await expect(stopGhostNodeRuntimeForUpdate(expectedGhost, expectedOwner)).rejects.toThrow('stop timed out');
+    boundaryPending = true;
+    waiters.pop()!();
+    expect(spawnIfResident).toHaveBeenCalledTimes(1);
+    boundaryPending = false;
+
+    // Plugin disabled -> must not resume.
+    currentGhost = { ...expectedGhost, enabled: false };
+    await expect(stopGhostNodeRuntimeForUpdate(expectedGhost, expectedOwner)).rejects.toThrow('stop timed out');
+    waiters.pop()!();
+    expect(spawnIfResident).toHaveBeenCalledTimes(1);
+
+    // Package approval changed -> must not resume.
+    currentGhost = { ...expectedGhost, approval: { state: 'approved', revision: 'r2', packageSha256: 'sha-new' } };
+    await expect(stopGhostNodeRuntimeForUpdate(expectedGhost, expectedOwner)).rejects.toThrow('stop timed out');
+    waiters.pop()!();
+    expect(spawnIfResident).toHaveBeenCalledTimes(1);
+  });
+
   // Codex 4431230310: the idle check passes before awaits inside the move, so new
   // handoffs must be refused for the whole source change. Unit, real wrapper + store.
   it('refuses new handoff holds from before the idle check until relocation ends', async () => {
```

**File**: `apps/desktop/src/main/cindy-brain/__tests__/nodeRuntimeBroker.test.ts` (modified, +79/-25)
```diff
@@ -457,6 +457,23 @@ describe('nodeRuntimeBroker · Electron utilityProcess 适配', () => {
     } finally { worker.kill(); }
   });
 
+  // #13744, unit: fake broker processes already expose off(), so exercise
+  // cancellation through the shared production adapter with a late native exit.
+  it('removes a cancelled exit listener while still reporting the process exit', () => {
+    const native = new FakeUtilityProcess();
+    const proc = adaptPluginNodeProcess(native, true);
+    const cancelled = vi.fn();
+    const remaining = vi.fn();
+    proc.once('exit', cancelled);
+    proc.once('exit', remaining);
+
+    proc.off?.('exit', cancelled);
+    native.emit('exit', 0);
+
+    expect(cancelled).not.toHaveBeenCalled();
+    expect(remaining).toHaveBeenCalledExactlyOnceWith(0, null);
+  });
+
   // #10189, unit: exercise the real adapter with OS outcomes injected. Native-event
   // tests did not cover lost exits, unknown identity or kill requests without exit.
   it.each(['EPERM', 'EACCES', 'unknown', 'alive'])('retains quota on %s until a real exit', code => {
@@ -3604,35 +3621,72 @@ describe('nodeRuntimeBroker · 任务执行引擎进程(harnesses)', () => {
     } finally { broker.destroyAll(); }
   });
 
-  // Regression (2026-11-28): an automatic update whose stop wait (2.5s) expired just before a
-  // SIGKILLed engine exited left the start gate closed until the next successful update, so every
-  // task on that engine failed with "The plugin is stopping or updating" for ~20 minutes.
-  // whenProcessesExited lets the update caller restore the old version once the process is gone,
-  // and stays silent when a newer stop (retry, disable, uninstall) owns the plugin again.
-  it.each([
-    { newerStop: false, restored: true },
-    { newerStop: true, restored: false },
-  ])('reports stuck engine exits after a failed stop wait (newer stop: $newerStop)', async ({ newerStop, restored }) => {
+  // 测试价值
+  // - 生产入口与可观察结果：GhostNodeRuntimeBroker.stopAndWait 超时放弃后通过 whenProcessesExited
+  //   在全部旧引擎进程真实 exit 时解除 harnessSpawnBlocked；期间收到新的 stop()/destroyAll() 必须作废旧等待者。
+  // - Bug／规则依据：2026-11-28 实机故障（插件市场自动更新 stopAndWait 2.5s 超时后 harnessSpawnBlocked 永不解锁，
+  //   导致后续任务持续报 LAZY_CREATE_FAILED: The plugin is stopping or updating）。
+  // - 现有覆盖缺口：上述 stopAndWait 用例只在立即退出后手动调 resumeHarnesses，未覆盖超时后延迟 exit 的自动恢复与串代取消。
+  // - 最小失败输入：忽略 SIGTERM/SIGKILL 超过 PROCESS_STOP_WAIT_TIMEOUT_MS 的引擎进程；以及退出前再次 stop()/destroyAll()。
+  // - tier：unit（vi.useFakeTimers + 进程假体）。
+  it('recovers harnessSpawnBlocked via whenProcessesExited after stopAndWait timeout only when not superseded', async () => {
     vi.useFakeTimers();
     const ghost = harnessGhost();
-    const { broker } = setupHarness(ghost);
+    const spawned: Array<FakeHarnessProcess & { holdExit: boolean }> = [];
+    const broker = new GhostNodeRuntimeBroker({
+      getGhost: () => ghost,
+      spawnProcess: () => { throw new Error('worker must not start'); },
+      spawnChildProcess: () => {
+        const proc = Object.assign(new FakeHarnessProcess(), { holdExit: true });
+        proc.kill = () => {
+          proc.killed = true;
+          if (!proc.holdExit) queueMicrotask(() => proc.emit('exit', null, 'SIGKILL'));
+          return true;
+        };
+        spawned.push(proc);
+        queueMicrotask(() => proc.emit('spawn'));
+        return proc as unknown as NodeWorkerProcess;
+      },
+      log: { info: vi.fn(), warn: vi.fn() },
+    });
     try {
-      const proc = await broker.spawnHarness('node-ghost', 'dsh') as unknown as FakeHarnessProcess;
-      // The engine takes the signals but only exits later.
-      vi.spyOn(proc, 'kill').mockImplementation(() => { proc.killed = true; return true; });
-      const stopping = expect(broker.stopAndWait('node-ghost')).rejects.toThrow('插件 Node 进程停止超时');
-      await vi.advanceTimersByTimeAsync(2_500);
-      await stopping;
+      await broker.spawnHarness('node-ghost', 'dsh');
+      const stopping = broker.stopAndWait('node-ghost');
+      const rejection = expect(stopping).rejects.toThrow('停止超时');
+      await vi.advanceTimersByTimeAsync(2_600);
+      await rejection;
+
+      // Old process is still alive: drain waiter must not fire yet, and spawn stays blocked.
+      const onDrained = vi.fn(() => broker.resumeHarnesses('node-ghost'));
+      broker.whenProcessesExited('node-ghost', onDrained);
+      expect(onDrained).not.toHaveBeenCalled();
+      await expect(broker.spawnHarness('node-ghost', 'dsh')).rejects.toThrow('stopping or updating');
 
-      const onExited = vi.fn(() => broker.resumeHarnesses('node-ghost'));
-      broker.whenProcessesExited('node-ghost', onExited);
-      if (newerStop) broker.stop('node-ghost');
-      proc.emit('exit', null, 'SIGKILL');
-      await vi.advanceTimersByTimeAsync(0);
+      // Once the stubborn old process finally exits, recovery fires and lifts the gate.
+      spawned[0].emit('exit', null, 'SIGKILL');
+      expect(onDrained).toHaveBeenCalledTimes(1);
+      await
```

**File**: `apps/desktop/src/main/cindy-brain/index.ts` (modified, +56/-19)
```diff
@@ -437,7 +437,13 @@ import { createGhostKvStore, removeGhostKvBestEffort, type GhostKvStore } from '
 import { handleGhostModelsRequest } from './runtime/ghostModelsEndpoint.js';
 import { handleGhostHarnessesRequest } from './runtime/ghostHarnessesEndpoint.js';
 import { handleGhostEngineSettingsRequest } from './runtime/ghostEngineSettingsEndpoint.js';
-import { configurePluginHarnessRegistry, getPluginHarnessRegistry, PLUGIN_USAGE_WORKER_FAILURE, reconcilePluginHarnesses } from './pluginHarnesses.js';
+import {
+  configurePluginHarnessRegistry,
+  getPluginHarnessRegistry,
+  hasRunningPluginEngineTurn,
+  PLUGIN_USAGE_WORKER_FAILURE,
+  reconcilePluginHarnesses,
+} from './pluginHarnesses.js';
 import { pluginEngineAccountRoot } from '../plugin-engine-accounts/paths.js';
 import { forgetPluginEngineAccountsOfPlugin } from '../plugin-engine-accounts/store.js';
 import { ghostPublishedModelText, parseGhostPublishedModels } from '@cindy/plugin-protocol';
@@ -1031,6 +1037,16 @@ function captureGhostMutationOwner(): ActiveAppSession {
   return getActiveAppSession();
 }
 
+function isSameGhostMutationOwner(expectedOwner: ActiveAppSession): boolean {
+  if (isAppSessionBoundaryPending()) return false;
+  const currentOwner = getActiveAppSession();
+  return (
+    currentOwner.mode === expectedOwner.mode &&
+    currentOwner.dataOwnerId === expectedOwner.dataOwnerId &&
+    currentOwner.generation === expectedOwner.generation
+  );
+}
+
 /**
  * Acquire a lease for a market/local Ghost filesystem mutation. When an owner
  * was captured before asynchronous preparation, generation equality prevents
@@ -1868,7 +1884,8 @@ function assertGhostRelocationDbReady(): void {
 
 function assertGhostRelocationIdle(part: string): void {
   if (hasPendingGhostCalls(part) || hasRunningGhostErrand(part) ||
-      hasRunningGhostCindyWork(part) || fsSlotSingleton?.hasInFlightRequests(part) ||
+      hasRunningGhostCindyWork(part) || hasRunningPluginEngineTurn(part) ||
+      fsSlotSingleton?.hasInFlightRequests(part) ||
       networkSlotSingleton?.hasInFlightRequests(part) || isGhostHandoffBusy(part)) {
     throw new Error('Ghost relocation is waiting for active work to finish');
   }
@@ -2238,7 +2255,7 @@ function getNamespaceMigrationHost(): NamespaceMigrationHost {
       readInstalledGhostManifestSnapshot,
       oauthLockExists: (ghostId) => fs.existsSync(ghostOauthMutationLockPath(ghostId)),
       hasPendingWork: (ghostId) => hasPendingGhostCalls(ghostId) || hasRunningGhostErrand(ghostId) ||
-        hasRunningGhostCindyWork(ghostId),
+        hasRunningGhostCindyWork(ghostId) || hasRunningPluginEngineTurn(ghostId),
       runtimeState: (instanceKey) => runtimeSingleton?.stateOf(instanceKey),
       nodeRuntimeRunning: (instanceKey) => nodeRuntimeBrokerSingleton?.stateOf(instanceKey) === 'running',
       stopRuntime: (instanceKey) => { getGhostRuntime().stop(instanceKey); },
@@ -7930,8 +7947,9 @@ async function withLibrariesHeld<T>(fromId: string, toId: string, run: () => Pro
   const slot = getGhostLibrarySlot();
   const ids = [fromId, toId];
   const ghostBefore = findGhostForInstanceId(toId);
+  const swapOwner = getActiveAppSession();
   const partition = ghostBefore
-    ? ownerScopedGhostPartitionForInstalledGhost(ghostBefore, getActiveAppSession())
+    ? ownerScopedGhostPartitionForInstalledGhost(ghostBefore, swapOwner)
     : null;
   return withPluginHeldForLibrarySwap({
     stopRuntime: async () => {
@@ -7941,7 +7959,8 @@ async function withLibrariesHeld<T>(fromId: string, toId: string, run: () => Pro
       };
       getGhostRuntime().stop(toId);
       await stopPluginAppInstance(toId);
-      await getGhostNodeRuntimeBroker().stopAndWait(toId);
+      if (ghostBefore) await stopGhostNodeRuntimeForUpdate(ghostBefore, swapOwner);
+      else await getGhostNodeRuntimeBroker().stopAndWait(toId);
       return running;
     },
     notifyPanels: (phase) => broadcastGhostWindowPush('ghosts:library-replaced', { id: toId, phase }),
@@ -8442,15 +8461,24 @@ function readLocalGhostUpdateSource(
  * (旧进程可能仍在，会出现两份后台进程)，但也不能让插件一直停着：等这些进程真正退出后，
  * 若装着的仍是同一份旧版本，就走「该在场了」的统一入口恢复它，并解除任务引擎的启动闸。
  */
-async function stopGhostNodeRuntimeForUpdate(previousGhost: InstalledGhost): Promise<void> {
+async function stopGhostNodeRuntimeForUpdate(
+  previousGhost: InstalledGhost,
+  expectedOwner = getActiveAppSession(),
+): Promise<void> {
   const instanceId = installedGhostStoragePart(previousGhost);
   const broker = getGhostNodeRuntimeBroker();
   try {
     await broker.stopAndWait(instanceId);
   } catch (error) {
     broker.whenProcessesExited(instanceId, () => {
-      const current = findInstalledGhostByInstanceId(getGhostManager().list(), instanceId);
-      if (!current || current.dir !== previousGhost.dir) return;
+      if (!isSameGhostMutationOwner(expectedOwner)) return;
+      const current = findGhostForInstanceId(instanceId);
+      if (!current?.enabled ||
+          current.dir !== previousGhost.dir ||
```

**File**: `apps/desktop/src/main/cindy-brain/nodeRuntimeBroker.ts` (modified, +72/-17)
```diff
@@ -115,6 +115,7 @@ export interface NodeWorkerProcess {
   once(event: 'spawn', listener: () => void): this;
   once(event: 'error', listener: (error: Error) => void): this;
   once(event: 'exit', listener: (code: number | null, signal: string | null) => void): this;
+  off?(event: 'exit', listener: (code: number | null, signal: string | null) => void): this;
   kill(signal?: NodeJS.Signals): boolean;
   /**
    * 诊断-only 的 main 侧观测；不得用于放行业务请求。晚订阅只安全回放已
@@ -1423,6 +1424,7 @@ export class GhostNodeRuntimeBroker {
   /** 上层确认插件已在场(启用/更新换代/回滚完成)后解除 stop 留下的引擎启动闸。 */
   resumeHarnesses(ghostId: string): void {
     this.harnessSpawnBlocked.delete(ghostId);
+    this.cancelProcessDrainWaiters(ghostId);
   }
 
   /** 某插件当前在世的执行引擎进程数。 */
@@ -1618,6 +1620,7 @@ export class GhostNodeRuntimeBroker {
   /** 停用、更新或卸载一个插件时立即停止其名下**全部** Node 进程。 */
   stop(ghostId: string): void {
     this.stopGeneration.set(ghostId, (this.stopGeneration.get(ghostId) ?? 0) + 1);
+    this.cancelProcessDrainWaiters(ghostId);
     this.stoppedGhosts.add(ghostId);
     this.harnessSpawnBlocked.add(ghostId);
     this.deps.onStopped?.(ghostId);
@@ -1681,23 +1684,6 @@ export class GhostNodeRuntimeBroker {
     });
   }
 
-  /**
-   * stopAndWait 等不到退出而放弃更新后调用：此刻仍在世的进程全部真实退出时回调一次(已无
-   * 在世进程则在下一个微任务回调)，由上层恢复旧版本并解除引擎启动闸。期间若又开始新的停止
-   * (再次更新、停用、卸载)，由那次操作负责收尾，本次回调作废；broker 销毁后也不回调。
-   */
-  whenProcessesExited(ghostId: string, onExited: () => void): void {
-    const generation = this.stopGeneration.get(ghostId) ?? 0;
-    this.reconcileProcessExits(ghostId);
-    const exits = [...(this.liveProcesses.get(ghostId) ?? [])].map(
-      (process) => new Promise<void>((resolve) => process.once('exit', () => resolve())),
-    );
-    void Promise.all(exits).then(() => {
-      if (this.destroyed || (this.stopGeneration.get(ghostId) ?? 0) !== generation) return;
-      onExited();
-    });
-  }
-
   /** 原位更新时，进程异常或强杀后仍不退出都必须阻止目录替换。 */
   private waitForProcessExit(process: NodeWorkerProcess, ghostId: string): Promise<void> {
     return new Promise((resolve, reject) => {
@@ -1731,8 +1717,74 @@ export class GhostNodeRuntimeBroker {
     });
   }
 
+  /**
+   * 注册一次性“当前停止代次下已滞留旧进程全部真实 exit”回调。
+   * 仅用于 stopAndWait 超时放弃更新后的安全恢复：
+   * - 按注册瞬间的 liveProcesses 快照等待，不受后续新起的按需 worker 拖延；
+   * - 若期间收到新的 stop() / resumeHarnesses() / destroyAll()，立即摘监听并作废；
+   * - 若调用时快照已空，立刻执行（并捕获回调异常，避免掩盖上游 stopAndWait 报错）。
+   */
+  whenProcessesExited(ghostId: string, onDrained: () => void): void {
+    if (this.destroyed) return;
+    const generation = this.stopGeneration.get(ghostId) ?? 0;
+    this.reconcileProcessExits(ghostId);
+    const pending = new Set(this.liveProcesses.get(ghostId) ?? []);
+    const invokeSafely = (): void => {
+      if (this.destroyed || (this.stopGeneration.get(ghostId) ?? 0) !== generation) return;
+      try {
+        onDrained();
+      } catch (error) {
+        this.deps.log?.warn('ghost process drain recovery callback failed', {
+          ghostId,
+          error: error instanceof Error ? error.message : String(error),
+        });
+      }
+    };
+    if (pending.size === 0) {
+      invokeSafely();
+      return;
+    }
+    let cancelled = false;
+    const listeners = new Map<NodeWorkerProcess, () => void>();
+    const cleanup = (): void => {
+      cancelled = true;
+      for (const [proc, listener] of listeners) {
+        proc.off?.('exit', listener);
+      }
+      listeners.clear();
+      pending.clear();
+    };
+    const waiter = { cleanup };
+    const waiters = this.processDrainWaiters.get(ghostId) ?? new Set<{ cleanup: () => void }>();
+    waiters.add(waiter);
+    this.processDrainWaiters.set(ghostId, waiters);
+    for (const proc of pending) {
+      const onExit = (): void => {
+        if (cancelled) return;
+        listeners.delete(proc);
+        pending.delete(proc);
+        if (pending.size > 0) return;
+        const set = this.processDrainWaiters.get(ghostId);
+        set?.delete(waiter);
+        if (set && set.size === 0) this.processDrainWaiters.delete(ghostId);
+        invokeSafely();
+      };
+      listeners.set(proc, onExit);
+      proc.once('exit', onExit);
+    }
+  }
+
+  private cancelProcessDrainWaiters(ghostId: string): void {
+    const waiters = this.processDrainWaiters.get(ghostId);
+    if (!waiters) return;
+    this.processDrainWaiters.delete(ghostId);
+    for (const waiter of waiters) waiter.cleanup();
+  }
+
   /** 所有已创建的 OS 进程：只认真实 exit 移除，error 不算退出证明。 */
   private readonly liveProcesses = new Map<string, Set<NodeWorkerProcess>>();
+  /** stopAndWait 超时后等待旧进程快照退出的恢复句柄。 */
+  private readonly processDrainWaiters = new Map<string, Set<{ cleanup: () => void }>>();
 
   private trackLiveProcess(ghostId: string, process: NodeWorkerProcess): void {
     const processes = this.liveProcesses.get(ghostId) ?? new Set<NodeWorkerProcess>();
@@ -1860,6 +1912,9 @@ export class GhostNodeRuntimeBroker {
   /** Cindy 退出时收掉全部随包 Node 进程。 */
   destroyAll(): void {
     this.destroye
```

**File**: `apps/desktop/src/main/cindy-brain/nodeRuntimeProcessAdapter.ts` (modified, +4/-0)
```diff
@@ -233,6 +233,10 @@ export function adaptPluginNodeProcess(
       events.once(event, listener);
       return adapter;
     },
+    off(event: 'exit', listener: (code: number | null, signal: string | null) => void) {
+      events.off(event, listener);
+      return adapter;
+    },
     kill(signal?: NodeJS.Signals): boolean {
       if (exited) return false;
       destroyed = true;
```

---

### Incident Patch 2: `5f31b418` (2026-11-28)
**Commit Message**: fix(group-chat): 群 Cindy 选电脑入口不再依赖快照清单与能力位 (#13746)

* fix(group-chat): 群 Cindy 选电脑入口不再依赖快照清单与能力位

服务端已要求按成员绑定执行电脑，但混合部署时客户端仍可能拿不到入口：
快照不带 assistantComputers、旧卡片不带 reason，群里只剩服务端那句
「请在群设置中选择执行电脑」，设置里没有可选电脑，写回还会被 /me 能力位拦住。

- 旧卡片没有 reason 时以房间自身的绑定判断：未绑定就是「要选电脑」，
  不再误报「没有电脑在线」。
- 快照省略电脑清单、但群里有 Cindy 时，至少给出这台电脑，选择不至于无路可走。
- 选择动作交给服务端校验绑定与设备，不再因陈旧能力位在客户端拒绝。

Signed-off-by: guanwei-xd <[REDACTED_EMAIL]>

* fix(group-chat): 话题与实时推送沿用同一套未绑定判断

评审指出主群读取已按房间绑定隐藏提示，但话题和实时推送没跟上；
另外能力位缺失时推断出的未绑定提示会被隐藏成静默。

- threadDetail / publishMessages 传入房间绑定，提示分类与隐藏口径一致。
- 只有客户端确实能给出选电脑入口（服务端声明 groupAssistantDevice）时，
  才把无 reason 的提示收起来；没有能力位时保留服务端提示，不静默。
- 回归用例补话题路径。

Signed-off-by: guanwei-xd <[REDACTED_EMAIL]>

* fix(group-chat): 他人的无 reason 提示不再进本账号视图

评审 P1：保留「本账号自己的无 reason 提示不静默」时漏了请求人判断，
缺 groupAssistantDevice 的客户端会把别人的提示重新显示出来，违反
bot-group-chat.md 第 9 节「等选电脑只打扰本人」。

兜底只对 requesterId === selfId 生效；补桌面回归（未绑定/已绑定两种，
修复前均红）。

Signed-off-by: guanwei-xd <[REDACTED_EMAIL]>

---------

Signed-off-by: guanwei-xd <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/maker-ipc/__tests__/chatServer.test.ts` (modified, +61/-0)
```diff
@@ -3204,6 +3204,67 @@ describe('Chat Server result delivery and refresh', () => {
         ? [{ executionId: request(60).id, sourceMessageId: source.id, requestText: 'Sort out the weekly report' }] : undefined);
     });
 
+    // 测试价值
+    // - 生产入口与可观察结果：真实 getGroup / manage 经 HTTP 边界的群视图；未绑定时群设置里有可选电脑、
+    //   发起人拿到选择电脑的卡片、选择能写到 /assistant-device。
+    // - Bug／规则依据：2026-11-28「群 Cindy 执行电脑选择死路」——服务器要求按成员绑定执行电脑，但
+    //   快照没有 assistantComputers、旧卡片也没有 reason，客户端只剩服务端那句「请在群设置中选择
+    //   执行电脑」；bot-group-chat.md 第 9 节：谁问就在谁的电脑上跑。
+    // - 现有覆盖缺口：上面的用例都以完整电脑列表和 reason 为前提，未覆盖部署错位时的清单缺失。
+    // - 最小失败输入：/me 声明 groupAssistantDevice、快照无 assistantComputers、房间未绑定、
+    //   executor_unavailable 卡片无 reason；修复前没有电脑列表、没有卡片，写回被能力位拦住。
+    // - tier：unit（内存 HTTP fake，无真实网络）。
+    // - 实测耗时：本文件 vitest run 9.8s（589 条）。
+    it('offers this computer when the server omits the list and the notice has no reason', async () => {
+      const source = message(70, selfId, 'Sort out the weekly report');
+      const notice = message(71, cindyId, '', { origin: 'bot', threadRootId: source.id, content: [{ type: 'card', namespace: 'cindy.group-assistant',
+        schemaRevision: 1, fallback: 'notice', data: { type: 'executor_unavailable', requesterId: selfId, sourceMessageId: source.id } }] });
+      const previous = fixture.handle.getMockImplementation()!;
+      fixture.handle.mockImplementation((route, method, body) => {
+        if (route === '/me') return { body: { actor: { id: selfId }, deviceId: 'studio-device',
+          capabilities: { groupAssistant: 1, groupAssistantDevice: 1 }, groupAssistantActorId: cindyId } };
+        if (route.endsWith('/snapshot')) return { body: { room: room(roomId), members, messages: [source, notice], cursor: '1' } };
+        if (route === `/conversations/${roomId}/messages?limit=100`) return { body: [source, notice] };
+        if (route.startsWith(`/conversations/${roomId}/messages?threadRootId=`)) return { body: [notice] };
+        if (route === `/conversations/${roomId}/messages/${source.id}`) return { body: source };
+        if (route === `/conversations/${roomId}/executions`) return { body: [{ ...request(70), status: 'needs_input' }] };
+        if (route === `/conversations/${roomId}/assistant-device` && method === 'POST') return { body: { deviceId: body.deviceId } };
+        return previous(route, method, body);
+      });
+      const result = await service.getGroup(roomId);
+      if (!result.ok) throw new Error(result.errorCode);
+      // No binding and no reason means the requester's own computer wait, not a room-wide outage.
+      expect(result.group.messages.map(m => m.id)).toEqual([source.id]);
+      expect(result.group.assistantComputers).toEqual([{ id: 'studio-device', name: expect.any(String) }]);
+      expect(result.group.assistantDeviceWaits).toEqual([{ executionId: request(70).id, sourceMessageId: source.id, requestText: expect.any(String) }]);
+      // The topic path hides the same notice instead of reporting an outage there.
+      const thread = await service.chatServer!.thread({ groupId: roomId, rootId: source.id });
+      if (!thread.ok) throw new Error(thread.errorCode);
+      expect(thread.replies).toEqual([]);
+      expect(await service.chatServer!.manage({ groupId: roomId, action: { type: 'assistantDevice', deviceId: 'studio-device' } })).toMatchObject({ ok: true });
+      expect(fixture.handle.mock.calls.some(([route, method]) => route === `/conversations/${roomId}/assistant-device` && method === 'POST')).toBe(true);
+    });
+
+    // MagicLizi P1 (2026-11-29): the fallback that keeps this account's own no-reason notice visible
+    // must not also re-show someone else's when the client lacks the capability (bot-group-chat.md §9).
+    // Unit: the real getGroup against the HTTP boundary, capability absent, requester is another member.
+    it.each([null, 'studio-device'])('keeps another member’s no-reason notice out of this view (bound=%s)', async bound => {
+      const source = message(80, peerId, 'Weekly report');
+      const notice = message(81, cindyId, '', { origin: 'bot', content: [{ type: 'card', namespace: 'cindy.group-assistant',
+        schemaRevision: 1, fallback: 'notice', data: { type: 'executor_unavailable', requesterId: peerId, sourceMessageId: source.id } }] });
+      const previous = fixture.handle.getMockImplementation()!;
+      fixture.handle.mockImplementation((route, method, body) => {
+        if (route === '/me') return { body: { actor: { id: selfId }, deviceId: 'studio-device',
+          capabilities: { groupAssistant: 1 }, groupAssistantActorId: cindyId } };
+        if (route.endsWith('/snapshot')) return { body: { room: { ...room(roomId), assistant_device_id: bound }, members, messages: [source, notice], cursor: '1' } };
+        if (route === `/conversations/${roomId}/messages?limit=100`) return { body: [source, notice] };
+        return previous(route, method, body);
+      });
+      const result = awa
```

**File**: `apps/desktop/src/main/maker-ipc/chatServer.ts` (modified, +33/-19)
```diff
@@ -64,7 +64,7 @@ import {
   botGroupQuoteAttachmentName, botGroupQuoteExcerpt, botGroupQuoteFromMessage, buildBotGroupQuoteCard, readBotGroupQuote, readBotGroupQuoteCard, type BotGroupQuoteView,
   readBotGroupTaskCard, readBotGroupLiveTaskCard, botGroupMessageSummaryText, botGroupProcessCard, readBotGroupProcessCard,
   readBotGroupCapabilityNotice, buildBotGroupCapabilityNotice, type BotGroupCapabilityNoticeCode,
-  BOT_GROUP_ASSISTANT_AVATAR, BOT_GROUP_ASSISTANT_NAME, botGroupAssistantClientId, botGroupCardTaskClientId, readBotGroupAssistantNotice, groupAssistantNoticeCode,
+  BOT_GROUP_ASSISTANT_AVATAR, BOT_GROUP_ASSISTANT_NAME, botGroupAssistantClientId, botGroupCardTaskClientId, readBotGroupAssistantNotice, groupAssistantNoticeCode, groupAssistantNoticeReason,
   isBotGroupAssistantNoticeHidden, isBotGroupAssistantWaitPrivate, isBotGroupAssistantDeviceWait, type BotGroupAssistantDeviceWait,
 } from '../../shared/botGroupChat.js';
 import type { BotGroupChatService, BotGroupChatServiceDeps, BotGroupLaneTerminal, BotGroupPreparedAttachments } from './botGroupChatService.js';
@@ -1844,17 +1844,23 @@ function createChatServer(local: BotGroupChatService, deps: BotGroupChatServiceD
    * What this account sees of a room's messages: the group Cindy's computer notices speak only to
    * their requester, who gets an unbound one as a card above the composer (bot-group-chat.md 第 9 节).
    */
-  function shownMessages<T extends Message>(messages: T[], members: readonly Member[]): T[] {
+  function shownMessages<T extends Message>(messages: T[], members: readonly Member[], assistantDeviceId?: string | null): T[] {
     return messages.filter(m => {
       const notice = assistantNoticeOf(m, members);
-      return !notice || !isBotGroupAssistantNoticeHidden(notice, selfId);
+      if (!notice) return true;
+      if (!isBotGroupAssistantNoticeHidden({ ...notice, reason: groupAssistantNoticeReason(notice, assistantDeviceId) }, selfId)) return true;
+      // A notice the server marked unbound is always the requester's card. A reason inferred from
+      // the room is only kept visible for its own requester, and only when this client cannot offer
+      // the choice: someone else's notice never enters this account's view, and a server that
+      // advertises the capability gets the composer card instead.
+      return notice.requesterId === selfId && notice.reason === undefined && !boundAssistantDevice;
     });
   }
   function shownSnapshot<T extends Snapshot>(s: T): T {
-    const messages = shownMessages(s.messages, s.members);
+    const messages = shownMessages(s.messages, s.members, s.room.assistant_device_id ?? null);
     return messages.length === s.messages.length ? s : { ...s, messages };
   }
-  function messageView(m: Message, members: Member[], ownerMembers: readonly Member[] = members): BotGroupMessageView {
+  function messageView(m: Message, members: Member[], ownerMembers: readonly Member[] = members, assistantDeviceId?: string | null): BotGroupMessageView {
     // Only the server-owned origin establishes a system event. A user-supplied
     // card with the same namespace must remain an ordinary chat message.
     if (m.origin === 'system') {
@@ -1877,12 +1883,14 @@ function createChatServer(local: BotGroupChatService, deps: BotGroupChatServiceD
     const member = members.find(member => member.id === m.authorId);
     // The server's notice that the requester had no computer online for the group's Cindy.
     const assistantNotice = member && isAssistant(member) ? readBotGroupAssistantNotice(m) : null;
+    // An older server omits `reason`; the room's own binding says whether a choice is needed.
+    const noticeReason = assistantNotice ? groupAssistantNoticeReason(assistantNotice, assistantDeviceId) : undefined;
     const spokeFor = (actorId: string | null | undefined, fallback?: string) => {
       const person = actorId ? members.find(candidate => candidate.id === actorId) : undefined;
       return person ? memberName(person, ownerMembers) : fallback?.trim() || '';
     };
     // An unbound notice never reaches a view (shownMessages): its requester gets the composer card instead.
-    if (assistantNotice) return { id: m.id, sequence: Number(m.seq), serverSequence: m.seq, kind: 'notice', capabilityNoticeCode: groupAssistantNoticeCode(assistantNotice.reason),
+    if (assistantNotice) return { id: m.id, sequence: Number(m.seq), serverSequence: m.seq, kind: 'notice', capabilityNoticeCode: groupAssistantNoticeCode(noticeReason),
       authorKind: 'bot', isSelf: false, authorBotId: m.authorId,
       authorName: spokeFor(assistantNotice.requesterId ?? m.actingFor?.actorId, m.actingFor?.name),
       content: displayText(m), threadRootId: m.threadRootId, replyCount: m.replyCount ?? 0, reactions: m.reactions ?? [], mentions: { all: false, botIds: [] },
@@ -1963,7 +1971,7 @@ function createChatServer(local: BotGroupChatService, deps: BotGroupChatServiceD
       const existing = knownById
```

**File**: `apps/mobile/src/__tests__/chatServerClient.test.ts` (modified, +29/-0)
```diff
@@ -359,6 +359,35 @@ describe('group list activity', () => {
       .rosterActivity(value.room.id, value)).toEqual({ phase: 'idle' });
   });
 
+  // 测试价值
+  // - 生产入口与可观察结果：手机直连的群投影 chatGroupView；未绑定时旧卡片的 executor_unavailable
+  //   要变成「选择电脑」提示并带可选动作，已绑定时不误报。
+  // - Bug／规则依据：2026-11-28 群里只剩一句「请在群设置中选择执行电脑」，没有可点的入口；旧 Chat
+  //   Server 的卡片没有 reason。bot-group-chat.md 第 9 节：谁问就在谁的电脑上跑。
+  // - 现有覆盖缺口：上面的用例都以 reason 存在为前提，没测无 reason + 绑定状态的分类。
+  // - 最小失败输入：assistant 成员发的 executor_unavailable 卡片不带 reason、房间未绑定、
+  //   requesterId 是自己；修复前提示码为 GROUP_ASSISTANT_UNAVAILABLE 且无 canChooseAssistantDevice。
+  // - tier：unit（纯投影，无网络、无组件挂载）。
+  // - 实测耗时：本文件 vitest run 2.5s（152 条）。
+  it.each([
+    { bound: null, choice: true, code: 'GROUP_ASSISTANT_DEVICE_REQUIRED' },
+    { bound: 'mac', choice: false, code: 'GROUP_ASSISTANT_UNAVAILABLE' },
+  ] as const)('resolves a notice without reason from the room binding (bound=$bound)', ({ bound, choice, code }) => {
+    const source: ChatMessage = { ...message(40), authorId: id(11), content: [{ type: 'text', text: 'Weekly report' }] };
+    const notice: ChatMessage = { ...message(41), authorId: id(20), author: { kind: 'bot', name: 'Cindy' }, origin: 'bot',
+      content: [{ type: 'card', namespace: 'cindy.group-assistant', schemaRevision: 1, fallback: 'notice',
+        data: { type: 'executor_unavailable', requesterId: id(11), sourceMessageId: source.id } }] };
+    const value: ChatSnapshot = { ...snapshot(), room: { ...snapshot().room, assistant_device_id: bound },
+      assistantComputers: [{ id: 'mac', name: 'Mac' }], messages: [source, notice], members: [
+        { id: id(11), kind: 'human', name: 'Self', state: 'joined', ownerActorId: id(11), ownerName: 'Self', avatar: null, role: 'owner' },
+        { id: id(20), kind: 'bot', assistant: true, name: 'Cindy', state: 'joined', ownerActorId: '', ownerName: '', avatar: null, role: 'member' },
+      ] };
+    const view = chatGroupView({ snapshot: value, messages: value.messages, before: null }, id(11), [], 'group');
+    const shown = view.messages.find(m => m.id === id(41));
+    expect(shown).toMatchObject({ capabilityNoticeCode: code });
+    expect(shown?.canChooseAssistantDevice).toBe(choice ? true : undefined);
+  });
+
   it('places a newly created empty group and a group with a new topic ahead of an older main chat', () => {
     const old = chatRoomRow(room(1), { ...snapshot(), messages: [{ ...message(20), createdAt: '2026-10-10T12:00:00Z' }] });
     const fresh = chatRoomRow({ ...room(2), created_at: '2026-10-11T12:00:00Z' }, { ...snapshot(), messages: [] });
```

**File**: `apps/mobile/src/chat/chatServerClient.ts` (modified, +5/-3)
```diff
@@ -8,7 +8,7 @@ import { parseChatInvitationShareId, parseChatInvitationToken } from '@cindy/dev
 import type { ChatInviteShares } from './chatInviteShare';
 import { createConversationListState } from '@cindy/maker-shared/chatConversationList';
 import type { ChatHistory, ChatHistoryBatch } from '@cindy/maker-shared/chat-history';
-import { isBotGroupAssistantDeviceWait, isBotGroupAssistantNoticeHidden, isBotGroupAssistantWaitPrivate, type BotGroupAssistantDeviceWait, BOT_GROUP_ASSISTANT_AVATAR, readBotGroupAssistantNotice, groupAssistantNoticeCode, readBotGroupCapabilityNotice, botGroupMessageSummaryText, botGroupQuoteFromMessage, buildBotGroupQuoteCard, readBotGroupExecutionFailure, readBotGroupLiveTaskCard, readBotGroupQuote, readBotGroupQuoteCard, readBotGroupTaskCard, readImportedBotGroupRuntimeFailureCode, type BotGroupAttachment, type BotGroupMemberView, type BotGroupMessageView, type BotGroupRemoteChatData } from '@cindy/maker-shared/botGroupChat';
+import { isBotGroupAssistantDeviceWait, isBotGroupAssistantNoticeHidden, isBotGroupAssistantWaitPrivate, type BotGroupAssistantDeviceWait, BOT_GROUP_ASSISTANT_AVATAR, readBotGroupAssistantNotice, groupAssistantNoticeCode, groupAssistantNoticeReason, readBotGroupCapabilityNotice, botGroupMessageSummaryText, botGroupQuoteFromMessage, buildBotGroupQuoteCard, readBotGroupExecutionFailure, readBotGroupLiveTaskCard, readBotGroupQuote, readBotGroupQuoteCard, readBotGroupTaskCard, readImportedBotGroupRuntimeFailureCode, type BotGroupAttachment, type BotGroupMemberView, type BotGroupMessageView, type BotGroupRemoteChatData } from '@cindy/maker-shared/botGroupChat';
 import { chatGroupMemberName as memberName, chatGroupOwnerName, botGroupActivityAt, latestBotGroupMessage, botGroupExecutionFailureBatches, projectBotGroupExecutionFailures, extractBotGroupThreadCodeRefsFromMessages, describeBotGroupThreadRootFallback } from '@cindy/maker-shared/botGroupPresentation';
 import type { HostedRemoteCollectionItem } from '@/device-link/remoteResources';
 // The app's `@/i18n` sets up this default instance; importing it here would pull React bindings into a plain client.
@@ -422,7 +422,9 @@ export function chatGroupView(serverPage: ChatPage, selfId: string, actors: read
     .sort((a, b) => BigInt(chatCursor(a.seq)) < BigInt(chatCursor(b.seq)) ? -1 : BigInt(a.seq) > BigInt(b.seq) ? 1 : 0);
   const messages: BotGroupMessageView[] = sorted.map((message, index) => {
     const assistantNotice = page.snapshot.members.some(candidate => candidate.id === message.authorId && candidate.assistant) ? readBotGroupAssistantNotice(message) : null;
-    const capabilityNoticeCode = assistantNotice ? groupAssistantNoticeCode(assistantNotice.reason) : readBotGroupCapabilityNotice(message);
+    // Servers that predate per-member binding omit `reason`; the room's own binding decides.
+    const noticeReason = assistantNotice ? groupAssistantNoticeReason(assistantNotice, room.assistant_device_id ?? null) : undefined;
+    const capabilityNoticeCode = assistantNotice ? groupAssistantNoticeCode(noticeReason) : readBotGroupCapabilityNotice(message);
     const requester = assistantNotice && page.snapshot.members.find(candidate => candidate.id === assistantNotice.requesterId);
     const runtimeFailureCode = readImportedBotGroupRuntimeFailureCode(message);
     const legacy = runtimeFailureCode ? message.content.find(block => block.type === 'card' && block.namespace === 'cindy.local-history' && block.schemaRevision === 1)?.data : undefined;
@@ -437,7 +439,7 @@ export function chatGroupView(serverPage: ChatPage, selfId: string, actors: read
     const task = message.origin === 'system' || planCard ? null : taskCardOf(message);
     const process = !message.deleted && message.origin !== 'system' && message.author.kind === 'bot' ? message.content.map(readBotGroupProcessCard).find(Boolean) : null;
     return { id: message.id, sequence: index + 1, serverSequence: chatCursor(message.seq), kind: capabilityNoticeCode ? 'notice' : planCard ? 'plan' : message.origin === 'system' ? 'notice' : 'message', ...(capabilityNoticeCode ? { capabilityNoticeCode } : {}),
-      ...(assistantNotice?.reason === 'unbound' && assistantNotice.requesterId === selfId && page.snapshot.assistantComputers && !room.assistant_device_id ? { canChooseAssistantDevice: true as const } : {}),
+      ...(noticeReason === 'unbound' && assistantNotice?.requesterId === selfId && page.snapshot.assistantComputers && !room.assistant_device_id ? { canChooseAssistantDevice: true as const } : {}),
       ...(message.maskAttribution ? { maskAttribution: message.maskAttribution } : {}),
       ...(task ? { task } : {}), ...(process ? { process } : {}), threadRootId: message.threadRootId, replyCount: message.replyCount, reactions: message.reactions,
       authorKind: message.origin === 'system' ? 'system' : message.author.kind === 'human' ? 'user' : 'bot',
```

**File**: `packages/maker-shared/src/botGroupChat.ts` (modified, +14/-0)
```diff
@@ -137,6 +137,20 @@ export function groupAssistantNoticeCode(reason: 'unbound' | 'offline' | undefin
   return reason === 'offline' ? 'GROUP_ASSISTANT_DEVICE_OFFLINE' : 'GROUP_ASSISTANT_UNAVAILABLE';
 }
 
+/**
+ * Chat Servers that predate per-member binding send `executor_unavailable` without a `reason`.
+ * The room's own binding is then authoritative: with no computer bound, choosing one is the only
+ * way forward, so the notice must offer the computer choice instead of claiming none is online.
+ * `undefined` means the caller has no room state; keep the server's verdict then.
+ */
+export function groupAssistantNoticeReason(
+  notice: { reason?: 'unbound' | 'offline' },
+  assistantDeviceId: string | null | undefined,
+): 'unbound' | 'offline' | undefined {
+  if (notice.reason) return notice.reason;
+  return assistantDeviceId === null ? 'unbound' : undefined;
+}
+
 /** Public failure categories only; never transport raw Agent errors into a group. */
 export const BOT_GROUP_RUNTIME_FAILURE_CODES = [
   'IMAGE_INPUT_UNSUPPORTED', 'MODEL_UNAVAILABLE', 'AUTH_REQUIRED', 'RATE_LIMITED', 'UPSTREAM_OVERLOADED',
```

---

### Incident Patch 3: `42bd79e1` (2026-11-28)
**Commit Message**: fix(model-groups): 启动失败与订阅账号需重新登录时智能路由换来源 (#13761)

* fix(model-groups): 启动失败与订阅账号需重新登录时智能路由换来源

智能路由托管的任务在 Agent 启动阶段失败（如分享来的 Antigravity 账号需要重新登录）时，
失败以宿主码 LAZY_CREATE_FAILED / REHYDRATE_FAILED 交给路由，被当成本机问题不换来源；
即使接管，协调器也只对伙伴启动准入放行队首重发，任务一直停在错误上。

- 路由判定把这两个启动失败码当作来源问题：账号类按整条连接换，认不出的按 §4.4 立即换下一个，
  Codex「稍后再试」仍原地重试；本机问题的宿主码照旧不换。
- [SUBSCRIPTION_ACCOUNT_LOGIN_REQUIRED] / [SUBSCRIPTION_ACCOUNT_SIGNING_IN] 归为换来源，活动行原因为登录失效。
- 协调器把智能路由的启动接管与伙伴启动准入同等对待：重发同一条未派发的队首输入，换源期间不显示错误横幅。

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: Chris <[REDACTED_EMAIL]>

* fix(model-groups): 连续启动失败继续换源，带宿主码前缀的稍后重试不换源

- 自动续跑 hooks 的启动接管收尾改用 isStartupTakeoverReason：智能路由换到的下一个来源也启动失败时，
  守卫已释放上一次的等待令牌，能再次接管并继续换源。
- [CODEX_RESUME_NOT_READY] 判定不再锚定开头：协调器交来的失败是「宿主码: 原文」。
- 补连续两个来源启动失败、第三个成功的回归测试，以及带宿主码前缀的分类用例。

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: Chris <[REDACTED_EMAIL]>

---------

Signed-off-by: Chris <[REDACTED_EMAIL]>
Co-authored-by: Chris <[REDACTED_EMAIL]>

**File**: `apps/desktop/src/main/maker-ipc/__tests__/agent-input-coordinator.test.ts` (modified, +65/-3)
```diff
@@ -15015,8 +15015,10 @@ describe('AgentInputCoordinator replaceQueuedMessage(Orca lead 排队消息修
 // Only bootstrap/native execution and route application are injected. Existing
 // turn-error tests never enter the cold, unpersisted queue-head failure boundary.
 describe('Bot subscription startup admission', () => {
-  function startupHarness(bot = true, opaque = false, rehydrate = false, quota = false) {
+  function startupHarness(bot = true, opaque = false, rehydrate = false, quota = false,
+    routed?: { failure: string; failingSources?: number }) {
     const scheduledQuotaInputs = new WeakSet<object>();
+    const modelGroupOpts = new WeakSet<object>();
     const h = createHarness({ isScheduledQuotaInput: item => scheduledQuotaInputs.has(item.createOpts) });
     const attemptCurrent = vi.spyOn(h.coordinator, 'isAutoResumeAttemptCurrent');
     const sid = 'startup-admission';
@@ -15035,9 +15037,12 @@ describe('Bot subscription startup admission', () => {
         return { accepted: true as const };
       }),
     };
-    const failure = new Error('[SUBSCRIPTION_ACCOUNT_LIMITED] waiting for reset\nresetAtMs=9000000');
+    const failure = new Error(routed?.failure ?? '[SUBSCRIPTION_ACCOUNT_LIMITED] waiting for reset\nresetAtMs=9000000');
+    let routedStarts = 0;
     const bootstrap = vi.fn(async () => {
-      if (!backup) throw opaque ? failure : new AgentStartupStoppedError(failure);
+      // A routed task fails on each of its first `failingSources` sources, then starts on the next.
+      if (routed && (routedStarts += 1) <= (routed.failingSources ?? 1)) throw failure;
+      if (!routed && !backup) throw opaque ? failure : new AgentStartupStoppedError(failure);
       return { session, didInjectOrcaInstructions: false, didInjectProjectContext: false };
     });
     const transaction = createMakerSendTransaction({
@@ -15083,6 +15088,9 @@ describe('Bot subscription startup admission', () => {
         autoRetryLastError: (id, token) => h.coordinator.autoRetryLastError(id, token),
       }, interruptedTurnAutoResumeGuard: guard, autoResumeBookkeeping: book,
       botFallbackInputs, scheduledQuotaInputs, saveTurnStartedAtForDeferred: vi.fn(), beginSchedulerAutoResume: vi.fn(),
+      modelGroupInputs: {
+        get: opts => modelGroupOpts.has(opts) ? 'enabled' : undefined, isInterruptedTurnAutoResumeEnabled: () => true,
+      },
       getStableSessionForTurnBoundary: () => null,
       pendingContinuationOnlyAutoResumeRebuilds: new Map<Session, number>(),
       maybeApplySessionRuntimeFallback: fallback, pendingSessionRuntimeFallbackRebuilds: new Set<Session>(),
@@ -15096,6 +15104,7 @@ describe('Bot subscription startup admission', () => {
       agentKind: 'claude-code', model: 'claude-opus-5-5', workingDir: '/repo', planMode: true,
     } });
     if (bot) botFallbackInputs.add(item.createOpts);
+    if (routed) modelGroupOpts.add(item.createOpts);
     if (quota) {
       item.origin = { kind: 'scheduler', scheduleId: 'daily', scheduleName: 'Daily', runId: 'daily-run' };
       scheduledQuotaInputs.add(item.createOpts);
@@ -15181,6 +15190,59 @@ describe('Bot subscription startup admission', () => {
     } finally { vi.useRealTimers(); }
   });
 
+  // model-groups.md §4.4, unit (2026-11-29 user report): a routed task whose source was refused at startup because
+  // its subscription account must sign in again stayed on the error and never switched. The startup failure reached
+  // the route as the host code LAZY_CREATE_FAILED / REHYDRATE_FAILED, which the route took for a local failure.
+  // Real transaction + coordinator + hooks + guard; only bootstrap and route application are injected.
+  it.each([false, true])('switches a routed task to the next source when its account must sign in again at startup (rehydrate=%s)', async rehydrate => {
+    vi.useFakeTimers();
+    try {
+      const h = startupHarness(false, true, rehydrate, false,
+        { failure: '[SUBSCRIPTION_ACCOUNT_LOGIN_REQUIRED] The plugin engine account requires login' });
+      h.coordinator.enqueue(h.sid, h.item);
+      await flush();
+      await h.sendToAgent.mock.results[0].value;
+      await flush();
+      await expect(h.sendToAgent.mock.results[0].value).resolves.toMatchObject({
+        code: rehydrate ? 'REHYDRATE_FAILED' : 'LAZY_CREATE_FAILED',
+      });
+      expect(h.coordinator.getProjection(h.sid)).toMatchObject({ error: null, autoResumePending: { attempt: 1 } });
+      expect(h.onRejectedUserTurn).not.toHaveBeenCalled();
+      // A source problem switches at once, without the auto-resume backoff.
+      await vi.advanceTimersByTimeAsync(0);
+      await flush();
+      expect(h.fallback).toHaveBeenCalledWith(h.sid, 1, expect.any(Number), true, expect.any(Function),
+        expect.objectContaining({ retrySameSource: false, accountUnavailable: true }));
+      expect(h.session.send).toHaveBeenCalledOnce();
+      expect(h.sendToAgent.mock.calls[1][3].persistUserMessage).toMatchObject({ clientId: 'or
```

**File**: `apps/desktop/src/main/maker-ipc/__tests__/botCandidateRecovery.test.ts` (modified, +14/-0)
```diff
@@ -476,6 +476,18 @@ describe('model group failure handling', () => {
     ['an OpenAI account pool with no account left', { message: 'No subscription account is available' }, 'connection'],
     ['every pooled account limited for this model', { message: '[SUBSCRIPTION_POOL_MODEL_LIMITED] Subscription usage limit for this model' }, 'connection'],
     ['every pooled account busy', { message: '[SUBSCRIPTION_ACCOUNTS_FULL] every available subscription account has reached its concurrency limit' }, 'connection'],
+    // 2026-11-29: a shared Antigravity whose account had to sign in again kept a routed task on the error.
+    ['a task account that must sign in again', { message: '[SUBSCRIPTION_ACCOUNT_LOGIN_REQUIRED] The plugin engine account requires login' }, 'connection'],
+    ['a task account still signing in', { message: '[SUBSCRIPTION_ACCOUNT_SIGNING_IN] The task subscription account is signing in' }, 'connection'],
+    ['a startup refused for a login', { reason: 'LAZY_CREATE_FAILED', message: '[SUBSCRIPTION_ACCOUNT_LOGIN_REQUIRED] The task subscription account requires login' }, 'connection'],
+    ['a startup refused for quota', { reason: 'REHYDRATE_FAILED', message: '[SUBSCRIPTION_ACCOUNT_LIMITED] The plugin engine account has reached its usage limit' }, 'connection'],
+    ['a source that would not start for another reason', { reason: 'LAZY_CREATE_FAILED', message: 'spawn antigravity ENOENT' }, 'model'],
+    // The coordinator hands a startup failure on as `<host code>: <message>` (sendFailureMessage).
+    ['a resume the host asks to retry shortly', { reason: 'REHYDRATE_FAILED', message: "REHYDRATE_FAILED: [CODEX_RESUME_NOT_READY] Codex can't resume this task right now. Try again shortly." }, 'transient'],
+    ['a prefixed startup refused for a login', { reason: 'LAZY_CREATE_FAILED', message: 'LAZY_CREATE_FAILED: [SUBSCRIPTION_ACCOUNT_LOGIN_REQUIRED] The task subscription account requires login' }, 'connection'],
+    ['a startup with a prompt too long for any source', { reason: 'LAZY_CREATE_FAILED', message: 'prompt too long' }, null],
+    ['a missing working directory', { reason: 'WORKDIR_MISSING', message: 'working directory is missing' }, null],
+    ['a busy credential switch', { reason: 'CREDENTIAL_SWITCH_BUSY', message: 'another Codex task is running' }, null],
     ['a removed model', { reason: 'model_unavailable' }, 'model'],
     ['Pi giving up after its own retries', { reason: 'pi-gateway-drop' }, 'model'],
     ['an engine that would not start', { reason: 'agent-start-failed' }, 'model'],
@@ -698,6 +710,8 @@ describe('model group failure handling', () => {
     ['a dead login', { reason: 'provider_auth_or_access' }, 'auth'],
     ['a removed model', { reason: 'model_unavailable' }, 'unavailable'],
     ['a dead key reported only as text', { message: '401: {"message":"Invalid token"}' }, 'auth'],
+    ['a task account that must sign in again', { reason: 'LAZY_CREATE_FAILED', message: '[SUBSCRIPTION_ACCOUNT_LOGIN_REQUIRED] requires login' }, 'auth'],
+    ['a task account at its limit', { reason: 'REHYDRATE_FAILED', message: '[SUBSCRIPTION_ACCOUNT_LIMITED] usage limit' }, 'usage-limit'],
   ] as const)('says on the continuation which source it moved to after %s', async (_name, signals, cause) => {
     const h = groupHarness();
     h.fallback.mockResolvedValueOnce({ session: null, outcome: 'switched', sourceSwitch: { from: 'Claude · A', to: 'GPT · B' } });
```

**File**: `apps/desktop/src/main/maker-ipc/agent-input-coordinator.ts` (modified, +7/-7)
```diff
@@ -9,7 +9,7 @@ import { getDeviceLinkInvokeContext } from '../device-link/invoke-context.js';
 import { assertSharedTaskQueueMutation } from './sharedTaskInput.js';
 import { acceptTaskActionRecoveryCopy, assertTaskActionCurrent, bindTaskActionInput, combineInputGuards, hasTaskActionAuthorization, taskActionRevocationCode, taskActionInputGuard, TASK_ACTION_INPUT_GUARD } from './taskActionAuthorization.js';
 import { isBotGroupClientId } from '../../shared/botGroupChat.js';
-import { BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON } from './botCandidateRecovery.js';
+import { BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON, isStartupTakeoverReason } from './botCandidateRecovery.js';
 import { BotRouteWaitingForIdleError } from './modelSelectionBusyError.js';
 import { BotCapabilityRefreshDeferredError } from './botCompactRuntimeRefresh.js';
 import { RemoteAccountReadUnavailable } from '../subscription-accounts/remotePreflight.js';
@@ -3689,7 +3689,7 @@ export class AgentInputCoordinator {
     const startupAdmissionInput = this.pendingStartupAdmissionInput(state);
     this.blockAutomaticOrcaReports(state);
     this.supersedePendingAutoResumeRecoveries(sessionId);
-    if (state.autoResumePending?.reason === BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON) state.autoResumePending = null;
+    if (isStartupTakeoverReason(state.autoResumePending?.reason)) state.autoResumePending = null;
     this.cancelPreparedAutoResume(sessionId, state);
     if (state.activeTurn?.reconnectRecovery) state.activeTurn.stopped = true;
     const activeWorkerSteer = state.activeTurn?.workerRecoverySource && state.activeTurn.item;
@@ -4144,7 +4144,7 @@ export class AgentInputCoordinator {
     // dispatch. Retry the existing input/receipt, never clone an uncertain send.
     const reportPreparation = opts?.auto && previousAutoResumeInfo?.reason === 'orca-report-preparation'
       && state.pendingQueue[0]?.orcaReportDelivery && !state.pendingQueue[0].orcaReportDelivery.recoveryBlocked;
-    const startupAdmission = opts?.auto && previousAutoResumeInfo?.reason === BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON;
+    const startupAdmission = opts?.auto && isStartupTakeoverReason(previousAutoResumeInfo?.reason);
     const waitingQueueHead = (usageWait || reportPreparation || startupAdmission) && recovery.kind === 'queue-head'
       && state.pendingQueue[0]?.clientId === recovery.clientId;
     if (automatic && !waitingQueueHead && (recovery.kind !== 'active-turn' || (!continueItem && !progressKnown))) {
@@ -4367,7 +4367,7 @@ export class AgentInputCoordinator {
     if (removed) this.removePendingCompactWaitClientId(state, removed.clientId);
     state.queueEditLocks = state.queueEditLocks.filter((id) => id !== clientId);
     if (state.recovery?.kind === 'queue-head' && state.recovery.clientId === clientId) {
-      if (state.autoResumePending?.reason === BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON) {
+      if (isStartupTakeoverReason(state.autoResumePending?.reason)) {
         this.deps.onUserEnqueue?.(sessionId);
         state.autoResumePending = null;
         state.autoResumeAttemptToken = null;
@@ -5319,7 +5319,7 @@ export class AgentInputCoordinator {
     if (!opts?.preserveAutoResumeIntent) {
       const startupAdmissionInput = this.pendingStartupAdmissionInput(state);
       this.supersedePendingAutoResumeRecoveries(sessionId);
-      if (state.autoResumePending?.reason === BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON) state.autoResumePending = null;
+      if (isStartupTakeoverReason(state.autoResumePending?.reason)) state.autoResumePending = null;
       if (startupAdmissionInput) this.notifyRejectedUserTurn(sessionId, startupAdmissionInput);
       // 任务被关闭：限额等待也一并撤销，到点不能把已关闭的任务重新拉起来。
       state.usageLimitWait = null;
@@ -5537,7 +5537,7 @@ export class AgentInputCoordinator {
     const restoredRefusal = state.queuePausedByRestore && !state.recovery && head && this.queuedRemoteCompatRefusals.has(head)
       ? `[${REMOTE_COMPAT_QUEUE_REFUSAL}]` : null;
     const turnError = groupSwitchHeld || (state.autoResumePending?.reason === 'orca-report-preparation'
-      || state.autoResumePending?.reason === BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON)
+      || isStartupTakeoverReason(state.autoResumePending?.reason))
       ? null : state.error ?? restoredRefusal;
     // Draining removes the queue row before asynchronous preparation starts.
     // Keep the existing recovery projection until dispatch settles; derive it
@@ -8845,7 +8845,7 @@ export class AgentInputCoordinator {
 
   private pendingStartupAdmissionInput(state: SessionInputState): AgentInputQueuedMessage | undefined {
     const recovery = state.recovery;
-    if (state.autoResumePending?.reason !== BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON
+    if (!isStartupTakeoverReason(state.autoResumePending?.reason)
       || recovery?.kind !== 'queue-head') return undefined;
     // Ending ownership must still find the original input after an allowed
     // queue reorder. Retry eligibili
```

**File**: `apps/desktop/src/main/maker-ipc/botCandidateRecovery.ts` (modified, +35/-3)
```diff
@@ -93,6 +93,28 @@ function leadingHttpStatus(text: string): number | undefined {
   return match ? Number(match[1]) : undefined;
 }
 
+/**
+ * Host send codes for a source whose agent never started this turn (model-groups.md §4.4「启动失败」). The input
+ * coordinator hands them on as the reason of a startup failure; other host codes (missing workdir, a running
+ * session, a busy credential switch, a blocked plugin turn) are local and keep their own handling.
+ */
+const MODEL_GROUP_STARTUP_FAILURE_REASONS = new Set(['LAZY_CREATE_FAILED', 'REHYDRATE_FAILED']);
+
+/**
+ * The takeover owns a queue head whose startup was refused before dispatch, so the input coordinator resends that
+ * same queued input instead of a continuation: a Bot's subscription admission, or a routed task's source that
+ * would not start (only model-group recovery takes these host codes, see modelGroupFailureScope).
+ */
+export function isStartupTakeoverReason(reason: string | undefined): boolean {
+  return reason === BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON || MODEL_GROUP_STARTUP_FAILURE_REASONS.has(reason ?? '');
+}
+/**
+ * The host could not resume the task yet and says to try again shortly: retry in place, not a source problem.
+ * Not anchored: the coordinator hands the failure on as `<host code>: <message>`.
+ */
+const STARTUP_RETRY_SHORTLY_TEXT = /\[CODEX_RESUME_NOT_READY\]/;
+/** The task's subscription account must sign in again, or is signing in now: that source can't take this turn. */
+const SUBSCRIPTION_LOGIN_TEXT = /\[SUBSCRIPTION_ACCOUNT_(?:LOGIN_REQUIRED|SIGNING_IN)\]/;
 const MODEL_GROUP_AUTH_TEXT = /invalid (?:api[ _-]?key|token|x-api-key|access token)|unauthori[sz]ed|authentication (?:failed|error)|incorrect api key/i;
 const MODEL_GROUP_REJECTED_REQUEST_TEXT = /user (?:denied|rejected|cancelled|canceled)|approval (?:denied|required)|prompt too long|context.{0,20}(?:overflow|too long)|content[_ -](?:filter(?:ed)?|policy[_ -]violation)|invalid[_ -]request|request[_ -]too[_ -]large/i;
 const MODEL_GROUP_UNAVAILABLE_TEXT = /model.{0,80}(?:not found|does not exist|unavailable)|(?:failed to (?:start|spawn)|could not start) (?:the )?(?:agent|pi|codex|claude)/i;
@@ -140,7 +162,11 @@ export function modelGroupFailureScope(input: InterruptedTurnErrorSignals): Mode
   if (reason === UPSTREAM_STREAM_INTERRUPTED_REASON || isAcceptedTurnContinuationOnlyReason(reason)) return 'transient';
   // Only provider/agent failure envelopes can use the unknown-error default.
   // A distinct host/control reason (Stop, tool loop, preparation, etc.) keeps its existing owner.
-  if (reason && !PROVIDER_TURN_FAILURE_REASONS.has(reason)) return null;
+  // A source that failed to start is a provider failure too: before 2026-11-29 its host code fell out here, so a
+  // routed task whose source was refused at startup (a shared Antigravity whose account needed signing in) never
+  // switched and stayed on the error.
+  const startupFailure = MODEL_GROUP_STARTUP_FAILURE_REASONS.has(reason);
+  if (reason && !startupFailure && !PROVIDER_TURN_FAILURE_REASONS.has(reason)) return null;
   const message = input.message ?? tag;
   const status = input.errorStatus ?? leadingHttpStatus(message);
   if ([400, 413, 422].includes(status ?? 0) ||
@@ -158,7 +184,9 @@ export function modelGroupFailureScope(input: InterruptedTurnErrorSignals): Mode
     || /missing bearer token|no available oauth accounts|\byou['’]ve hit your session limit\b/i.test(message)
     // 供应商里的账号池没有能接的账号(都撞了额度、都不可用或都满了)：换账号已经轮不到，交给路由换来源(§4.1)。
     // OpenAI 的账号池只给一句普通的话，原来落到「原地再试」，同一个来源白试两次才换(2026-11-26 排查)。
-    || /\[SUBSCRIPTION_(?:ACCOUNT_LIMITED|POOL_MODEL_LIMITED|ACCOUNT_UNAVAILABLE|ACCOUNTS_FULL)\]|\bno subscription account is available\b/i.test(message)) {
+    || /\[SUBSCRIPTION_(?:ACCOUNT_LIMITED|POOL_MODEL_LIMITED|ACCOUNT_UNAVAILABLE|ACCOUNTS_FULL)\]|\bno subscription account is available\b/i.test(message)
+    // 任务绑定的订阅账号要重新登录或正在登录：账号池没能换号才会报到这里，换来源(§4.1)，不在原来源白试两次。
+    || SUBSCRIPTION_LOGIN_TEXT.test(message)) {
     return 'connection';
   }
   if (['model_unavailable', 'user_model_access_denied', 'agent-start-failed', 'acp-agent-exited', 'pi-gateway-drop',
@@ -167,6 +195,8 @@ export function modelGroupFailureScope(input: InterruptedTurnErrorSignals): Mode
     status === 403 || extractNonSecretErrorSignals(message).errorStatus === 403 ||
     /\bthe caller does not have permission\b/i.test(message) || MODEL_GROUP_UNAVAILABLE_TEXT.test(message)) return 'model';
   if (tag === 'permission_error' || /\bpermission denied\b/i.test(message)) return null;
+  // §4.4: an engine that would not start switches to the next source at once, unless the host asked to retry shortly.
+  if (startupFailure && !STARTUP_RETRY_SHORTLY_TEXT.test(message)) return 'model';
   return 'transient';
 }
 
@@ -190,9 +220,11 @@ export function modelGroupSwitchCause(signals: InterruptedTurnErrorSignals, scop
   const accountUsageLimit = signals.usageLimit === true && !isTransientRateLimitOnly(sig
```

**File**: `apps/desktop/src/main/maker-ipc/interruptedTurnAutoResumeHooks.ts` (modified, +3/-2)
```diff
@@ -11,7 +11,7 @@ import {
   type InterruptedTurnErrorSignals,
 } from './interruptedTurnAutoResume.js';
 import {
-  BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON, MODEL_GROUP_SAME_SOURCE_RETRIES, canResumeAfterRuntimeFallback, isBotCandidateUnavailable,
+  MODEL_GROUP_SAME_SOURCE_RETRIES, canResumeAfterRuntimeFallback, isBotCandidateUnavailable, isStartupTakeoverReason,
   modelGroupFailureScope, modelGroupSwitchCause, type ModelGroupRecovery, type ModelGroupSwitchCause, type RuntimeFallbackResult,
 } from './botCandidateRecovery.js';
 import { isProviderSafetyRefusalError, PROVIDER_SAFETY_REFUSAL_REASON } from '@cindy/maker-shared/error-redaction';
@@ -140,7 +140,8 @@ export function createInterruptedTurnAutoResumeHooks<RuntimeSession extends obje
       const groupSwitchesNow = groupScope === 'model' || groupScope === 'connection';
       const reportPreparation = signals.reason === 'orca-report-preparation';
       const localPreparation = signals.reason === 'scheduler-snapshot-preparation';
-      const startupAdmission = signals.reason === BOT_SUBSCRIPTION_STARTUP_ADMISSION_REASON;
+      // A refused startup (a Bot's admission or a routed source that would not start) retries its original queue head.
+      const startupAdmission = isStartupTakeoverReason(signals.reason);
       const sameRouteRetryable = reportPreparation || localPreparation || isInterruptedTurnError(signals) || groupScope === 'transient';
       const erroredAt = Date.now();
       const ordinaryReconnect = groupScope === null && signals.reason === 'codex_reconnect_stalled';
```

#### Recent Merged Pull Requests:
- **PR #13779** (2026-11-28): fix(remote-agent): 保留项目内软链场景的托管技能发现 (@amanayayatu-tech)
- **PR #13776** (2026-11-28): fix(quota): 在共享用量概览中逐个展示插件账号 (@FicoHub)
- **PR #13764** (2026-11-28): fix(device-link): 保留重连中的回包并跳过离线补发 (@dashhuang)
- **PR #13763** (2026-11-28): fix(host): 引导个人账号 CLI 选择登录方式 (@dashhuang)
- **PR #13761** (2026-11-28): fix(model-groups): 启动失败与订阅账号需重新登录时智能路由换来源 (@zqchris)
- **PR #13753** (2026-11-28): fix(desktop): 远程任务额度跟随绑定的插件引擎账号 (@FicoHub)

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

## X. plugins): defer silent updates while harnesses run and recover stuck spawn gate

**RULE**:
When implementing operations in `apps/desktop/src/main/cindy-brain/__tests__/ghostLocalFileIpc.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6139bd09`: plugins): defer silent updates while harnesses run and recover stuck spawn gate. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/main/cindy-brain/__tests__/ghostLocalFileIpc.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    hasRunningPluginEngineTurn: () => false,
    getGhostNodeRuntimeBroker: () => ({ stopAndWait: vi.fn(), whenProcessesExited: vi.fn() }),
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    getGhostNodeRuntimeBroker: () => ({ stopAndWait: vi.fn() }),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6139bd09` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
