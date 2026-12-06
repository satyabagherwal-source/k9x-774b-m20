# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: makecindy-cindy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "makecindy-cindy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T03:15:42.386Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-makecindy-cindy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [makecindy-cindy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T03:15:42.386Z`  
> **Learning ID**: `LEARN-EVO-makecindy-cindy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from makecindy-cindy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/makecindy-cindy-learnings.md`  
> **Source**: github ([https://github.com/makecindy/cindy](https://github.com/makecindy/cindy))  
> **Source Version**: `6e70a971`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T03:15:32.661Z  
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
> **Harvest Timestamp**: 2026-12-06T03:15:32.655Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `makecindy/cindy`
- **Description**: Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11010 stars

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

### Core Architecture Module: `apps/desktop/scripts/fixtures/header-icon-states.mjs`
```
import assert from 'node:assert/strict';

// UI regression for group/private production headers (DESIGN §4, §14.2/14.6).
// Existing click tests do not resolve CSS or keyboard/press paint. One ordinary
// action row is the minimum input; screenshots keep its complete header in view.
export function readHeaderIconStyle(button) {
  return button.evaluate(element => {
    const style = getComputedStyle(element);
    const face = getComputedStyle(element, '::before');
    return { color: style.color, background: face.backgroundColor, focus: style.boxShadow,
      width: element.getBoundingClientRect().width, height: element.getBoundingClientRect().height,
      opacity: Number(style.opacity), disabled: element.disabled };
  });
}

// #14061 Windows feedback: the same production buttons must sit below the
// window drag bar on Windows and inside it on macOS. DOM-only tests cannot
// detect geometry; one loaded conversation per entry point suffices (UI tier).
export function chatActionsInContent(ui) {
  return ui.platform === 'win32' && ui.role !== 'before';
}

export async function checkChatActionPlacement(page, ui, controls) {
  const titlebar = await page.locator('header[data-plugin-ui-element="header"]').boundingBox();
  assert.ok(titlebar, 'window title bar is visible');
  for (const control of controls) {
    const box = await control.boundingBox();
    assert.ok(box, 'the conversation action is visible');
    if (chatActionsInContent(ui)) {
      assert.ok(box.y >= titlebar.y + titlebar.height, 'Windows conversation action is below the window title bar');
    } else {
      assert.ok(box.y >= titlebar.y && box.y + box.height <= titlebar.y + titlebar.height,
        'conversation action remains inside the window title bar');
    }
  }
  if (ui.platform === 'win32') await ui.capture('windows-chat-layout');
}

export async function checkHeaderIconStates(page, ui, { controls, header, widths }) {
  const titlebarColor = await header.evaluate(element => {
    const probe = document.createElement('span');
    probe.style.color = 'hsl(var(--titlebar-icon))';
    element.append(probe);
    const color = getComputedStyle(probe).color;
    probe.remove();
    return color;
  });
  const measured = {};
  await page.mouse.move(0, 0);
  measured.default = await Promise.all(controls.map(readHeaderIconStyle));
  await ui.capture('header-default', { locator: header });
  for (const state of ['hover', 'pressed', 'focus']) {
    measured[state] = [];
    for (const [index, button] of controls.entries()) {
      await page.mouse.move(0, 0);
      if (state === 'focus') {
        await button.focus();
        await page.keyboard.press('Shift+Tab');
        await page.keyboard.press('Tab');
        assert.equal(await button.evaluate(element => element === document.activeElement), true);
      } else {
        await button.hover();
        if (state === 'pressed') await page.mouse.down();
      }
      measured[state].push(await readHeaderIconStyle(button));
      await ui.capture(`header-${state}-${index}`, { locator: header });
      if (state === 'pressed') {
        // Menus open on pointer-down; release outside and close that real menu
        // before measuring the next action. Click-only actions stay closed.
        await page.mouse.move(0, 0);
        await page.mouse.up();
        await page.keyboard.press('Escape');
      }
    }
  }
  console.log('HEADER_ICON_STATES', ui.case, ui.role, ui.theme, JSON.stringify(measured));
  for (const [state, values] of Object.entries(measured)) {
    for (const [index, value] of values.entries()) {
      assert.equal(value.color, values[0].color, `${state}: same ordinary-action foreground`);
      assert.equal(value.background, values[0].background, `${state}: same button face`);
      assert.equal(value.width, widths[index]);
      assert.equal(value.height, widths[index]);
      if (state === 'focus') assert.equal(value.focus, values[0].focus, 'same keyboard focus ring');
    }
  }
  assert.equal(measured.default[0].color, titlebarColor, 'ordinary actions use the existing titlebar token');
  assert.notEqual(measured.focus[0].focus, 'none', 'keyboard focus remains visible');
  return measured;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #15856** (2026-12-05): **bug(desktop): 默认 DropdownMenu 退场动画期间点击触发器无法重开（#15600 回归）**
  *Symptoms*: ## 问题描述 / What happened  合入 #15600（`249c73cb88`，`perf(renderer): 消除下拉菜单回流、隔离局部布局根并优化空载绘制`）后，任意使用默认非显式 `modal` 的 `<DropdownMenu>`（例如左上角 `MenuButton`）在菜单关闭并播放 `animate-float-out` 退场动画期间，再次点击触发按钮时，菜单无法重新打开（这次点击会被静默吞掉）。  ## 复现步骤 / Steps to reproduce  1. 打开 Cindy Desktop 主界面，点击左上角「菜单」（`MenuButton`）展开下拉菜单。 2. 点击菜单中的任意不跳转页面的项（如「检查更新」），或关闭菜单。 3. 在菜单退场动画 `animate-float-out`（`--motion-instant`）尚未结束前，立即再次点击左上角「菜单」按钮。  （也可通过 Desktop E2E 冒烟用例 `session.settings_about_page` 稳定复现：`cindy-merge batch #213` `80756f74af21` 与 `batch #214` `192c39c93c00` 均在此处 100% 稳定复现；`#15600` 之前的 `b69f92886c98` 正常通过。）  ## 实际结果 / Actual result  触发按钮的 `pointerdown` 先将 `open` 切换为 `true`，但同一事件立刻又把 `open` 置回 `false`，菜单不展开。  ## 期望结果 / Expected result  在菜单退场动画期间点击触发按钮，应能正常重新打开下拉菜单，而不是吞掉本次点击。  ## 根因分析 / Root cause  1. `#15600` 将 `apps/desktop/src/renderer/components/ui/dropdown-menu.tsx` 中默认 `<DropdownMenu>`（未显式传 `modal`）改为向 Radix 传 `modal={false}`（走 `MenuRootContentNonModal`），并用自定义 `document` capture `pointerdown` 监听器模拟外部点击拦截。 2. 改动前（`modal={true}`，`MenuRootContentModal`）：菜单在 `Presence` 播放 `animate-float-out` 退场期间仍挂载，并通过 `hideOthers(content)` 保持外层元素不可交互，因此退场期间不会收到重开点击。 3. 改动后（`modal={false}`，`MenuRootContentNonModal`）：    - 菜单关闭后 `outsideGuard.open` 变为 `false`，自定义 `onDocumentPointerDown` 已移除；    - 但 `DropdownMenuPrimitive.Content` 在 `animate-float-out` 完成前仍挂载于 Radix `Presence` 中，其内部 Radix `DismissableLayer` 的 `ownerDocument.addEventListener('pointerdown', handlePointerDown)` **依然处于激活状态**；    - 此时点击 `<DropdownMenuTrigge

- **Issue #15765** (2026-12-05): **个人微信渠道：排在后面的消息 30 分钟后被静默标为过期，不回任何话**
  *Symptoms*: **提交人**: CAN **客户端版本**: 0.1.160  ---  **现象**  - 用户在微信里连发两条（一个链接，紧跟一句“分析一下”）。第一条的任务卡住了（电脑睡眠、模型服务连不上）。第二条在 `wechat_inbox` 里排队，收到 30 分钟后被改成 `expired`／`TASK_EXPIRED`（`taskStore.ts` 的 `DEFAULT_TASK_TTL_MS = 30 * 60_000`，`wechatTx.ts` 的 `expirePendingTasks`）。 - 这一步不给微信回任何话，桌面端对应的任务里也看不到这条；同时还会释放这条消息暂存的附件（`releaseTerminalMediaRefs`），带图的话图也找不回来。第一条后来报错回来了，第二条用户以为发出去了，其实丢了。 - 另外，第一条报错的那条消息，`wechat_inbox.status` 也记成 `completed`（只有 `wechat_outbox.kind` 是 `error`），从状态上看不出没办成。  **希望**  1. 过期时至少给微信回一句“这条没来得及处理，请重发”，并在对应任务里留一条记录； 2. 或者同一个聊天里排队的消息不按收到时间过期，等前一条结束后再处理，或并进下一轮； 3. 要是保留 30 分钟过期，在设置或文档里写明。  **环境**：Cindy 0.1.155（对照 0.1.160 源码同样如此），macOS，Apple 芯片；个人微信渠道，伙伴用 Codex 引擎。  相关：#15756（同一场景下的「任务仍在处理中」刷屏） --- ## 提交时的任务环境  仅代表提交时快照,不一定是故障环境。OS 来自提交客户端本机,不含 SSH 远端主机;Harness / 模型来自当前任务。与运行环境无关的反馈可忽略本段。 **OS**: macOS arm64 (27.2.1 · Darwin 27.2.0) **Harness**: Claude Code **Model ID**: ` claude-opus-5-5 ` **界面语言**: zh-CN
  **Post-Mortem & Fix Analysis**:
  > 判断：排队消息现在可以在前一条任务仍运行时收敛为可见结果：微信收到重发提示，原桌面任务保留过期记录，过期消息不会启动模型轮次。当前核查基线 `main@5f20403151d73423a5fe50e3df17df10e50d71f8` 已包含这条实现；#713 既定的“未受理任务从接收起 30 分钟过期”语义不需要改成无限等待或合并消息。  行动：建议发布/版本负责人先生成并标识一个包含 [PR #15771](https://github.com/makecindy/cindy/pull/15771) 合并提交 `dfdcd6aa6768fa57e483d44864df92185c6c3e2f` 的构建，再由微信渠道开发/QA 在该构建完成一次原场景验收。当前可查的 [`v0.1.162-beta`](https://github.com/makecindy/cindy/releases/tag/v0.1.162-beta) 源码仍没有 `expired` 回执的上下文刷新和独立过期扫描；它相对该合并提交落后，不能作为修复已发布的依据。  通过条件：同一聊天中首条任务保持 accepted/running，第二条带图排队；将时钟推进到第二条 `received_at + 30 分钟`，触发出站扫描或重启恢复。第二条必须只产生一条带原接收时间和重发指引的微信回执、一条原桌面任务历史记录，不能调用模型；暂存媒体引用释放应视为既定行为，提示用户连同附件重发。重复扫描或重启不得重复建回执或历史，发送重试沿用同一 `clientId`；新联系人上下文可恢复投递，旧绑定不得补发。首条随后报错时，其 `outbox.kind=error` 回执仍须独立送达。同步核对中英文帮助文案说明期限从接收时间计算。  证据边界：当前源码可见 [`taskStore.ts`](https://github.com/makecindy/cindy/blob/5f20403151d73423a5fe50e3df17df10e50d71f8/apps/desktop/src/main/im/wechat/taskStore.ts) 会为 `expired` 待发项刷新上下文，`WechatIM` 有独立期限扫描，数据库回归覆盖出站循环与重启路径。PR 的验证使用真实 SQLite、生产收发循环和合
  > 我来跟进排队消息过期后没有回执的问题。已经定位到标记 `TASK_EXPIRED` 和释放暂存附件的事务。我会用同一聊天的两条合成消息复验：第一条一直处理中，第二条带图等到过期，再核对微信侧能否收到一次对应的重发提示、桌面任务能否查到原因，以及重启后是否重复提示。第一条任务的错误回执会单独核对。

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

### Incident Patch 1: `d748e72c` (2026-12-06)
**Commit Message**: fix(orca): 回复引用了协议里不存在的派发结果值时，收口当场纠正 (#10477)

* refactor(orca): keep only the dispatch claim judge and ledger

The host chat-correction channel, its storage source, its renderers, the
13+13 locale keys and the desktop preload/handoff plumbing are gone: a
dispatch claim is now a pure judge plus a per-session ledger, with no
message injection and no UI change.

The prompt-side changes (do not claim a dispatch without a receipt,
end-the-turn wording, merged multi-role closing rule) also live in

Signed-off-by: Zhang Yunjin <[REDACTED_EMAIL]>
#12418, so this PR no longer carries them.

* fix(orca): reclaim the dispatch claim ledger with the session and tighten the wake_kind pattern

MagicLizi review 2026-12-06 (3x P1 + 2 observations):
- P1 ledger wiring untested: add assertion tests through the production
  createOrcaTeamService entry (success records, failure/throw records
  nothing, cancel drops by the queued message id key).
- P1 host-side ledger leak: the ledger was only reclaimed on the desktop
  launcher; add forgetSessionMemoryState to the shared team service and
  wire it on the host session-close path (main.ts session:closed) so the
  Node host no longer accumulates entries.

**File**: `apps/desktop/src/main/maker-ipc/__tests__/orcaDispatchClaims.test.ts` (added, +283/-0)
```diff
@@ -0,0 +1,283 @@
+import { afterEach, describe, expect, it, vi } from 'vitest';
+import {
+  consumeDispatchClaimReminder,
+  dispatchFactsForTurn,
+  dropLeadDispatchFact,
+  findUnbackedDispatchClaim,
+  noteLeadDispatchFact,
+  resetDispatchClaimState,
+  sessionInstanceToken,
+  type LeadDispatchFact,
+} from '../orcaDispatchClaims';
+
+function fact(overrides: Partial<LeadDispatchFact> = {}): LeadDispatchFact {
+  return {
+    workerId: 'worker-1',
+    workerLabel: 'research',
+    dispatchId: 'mq-1',
+    turnGeneration: 0,
+    delivery: 'queued',
+    at: Date.now(),
+    ...overrides,
+  };
+}
+
+afterEach(() => {
+  resetDispatchClaimState();
+});
+
+describe('host dispatch fact ledger', () => {
+  it('keeps a rebuilt instance first dispatch when the turn counter restarts', () => {
+    const oldSession = {};
+    const newSession = {};
+
+    noteLeadDispatchFact(
+      'lead-1',
+      fact({
+        dispatchId: 'mq-old',
+        turnGeneration: 8,
+        instanceToken: sessionInstanceToken(oldSession),
+      }),
+    );
+    expect(dispatchFactsForTurn('lead-1', 8)).toHaveLength(1);
+
+    noteLeadDispatchFact(
+      'lead-1',
+      fact({
+        dispatchId: 'mq-new',
+        turnGeneration: 1,
+        instanceToken: sessionInstanceToken(newSession),
+      }),
+    );
+
+    expect(dispatchFactsForTurn('lead-1', 1).map((entry) => entry.dispatchId)).toEqual(['mq-new']);
+  });
+
+  it('keeps the current ledger when a late fact from an older turn lands', () => {
+    noteLeadDispatchFact('lead-1', fact({ dispatchId: 'mq-1', turnGeneration: 4 }));
+    // 投递落地晚于所属轮次收口：迟到的旧凭据不改账本轮次，也不抹掉现有凭据。
+    noteLeadDispatchFact('lead-1', fact({ dispatchId: 'mq-2', turnGeneration: 2 }));
+
+    expect(dispatchFactsForTurn('lead-1', 4).map((entry) => entry.dispatchId)).toEqual([
+      'mq-1',
+      'mq-2',
+    ]);
+  });
+
+  it('drops a dispatch fact when the dispatch is withdrawn', () => {
+    noteLeadDispatchFact('lead-1', fact({ dispatchId: 'mq-1' }));
+    noteLeadDispatchFact('lead-1', fact({ dispatchId: 'mq-2' }));
+
+    dropLeadDispatchFact('lead-1', 'mq-1');
+
+    expect(dispatchFactsForTurn('lead-1', 0).map((entry) => entry.dispatchId)).toEqual(['mq-2']);
+  });
+
+  it('forgets facts older than the retention window', () => {
+    noteLeadDispatchFact('lead-1', fact({ dispatchId: 'mq-old', at: Date.now() - 25 * 60 * 60 * 1000 }));
+    noteLeadDispatchFact('lead-1', fact({ dispatchId: 'mq-new' }));
+
+    expect(dispatchFactsForTurn('lead-1', 0).map((entry) => entry.dispatchId)).toEqual(['mq-new']);
+  });
+
+  it('misses an ASCII-paren receipt on purpose — pinned as a known gap, not a bug', () => {
+    // 中文叙述用全角括号（上面的用例）；ASCII `(` 紧跟 wake_kind 前面会被当作代码语境放行。
+    // 这是已知取舍：宁可放行不可误标（维护者口径：查不到就纠是红线）。
+    expect(findUnbackedDispatchClaim('(wake_kind=dispatched) 纯 ASCII 括号')).toBeNull();
+  });
+
+  it('caps the ledger at MAX_FACTS by evicting the oldest', () => {
+    for (let i = 0; i < 205; i += 1) {
+      noteLeadDispatchFact('lead-cap', fact({ dispatchId: `mq-${String(i).padStart(4, '0')}` }));
+    }
+    const facts = dispatchFactsForTurn('lead-cap', 0);
+    expect(facts.length).toBeLessThanOrEqual(200);
+    expect(facts.some((entry) => entry.dispatchId === 'mq-0000')).toBe(false);
+    expect(facts.some((entry) => entry.dispatchId === 'mq-0204')).toBe(true);
+  });
+
+  it('resets one lead without touching another', () => {
+    noteLeadDispatchFact('lead-1', fact());
+    noteLeadDispatchFact('lead-2', fact());
+
+    resetDispatchClaimState('lead-1');
+
+    expect(dispatchFactsForTurn('lead-1', 0)).toEqual([]);
+    expect(dispatchFactsForTurn('lead-2', 0)).toHaveLength(1);
+  });
+});
+
+describe('unbacked dispatch claim detection', () => {
+  it('flags a wake_kind the protocol never issues', () => {
+    expect(findUnbackedDispatchClaim('已派修（wake_kind=dispatched），等它交回。')).toEqual({
+      kind: 'wake-kind',
+      token: 'dispatched',
+      label: 'wake_kind',
+    });
+  });
+
+  it('flags a protocol-external value in a later reference', () => {
+    // 只看第一处会漏检：第一处合法就放行，后面的假值再也没人看。
+    expect(
+      findUnbackedDispatchClaim('A: wake_kind=queued；B: wake_kind=dispatched'),
+    ).toMatchObject({ kind: 'wake-kind', token: 'dispatched' });
+  });
+
+  it('reads the whole value before checking it', () => {
+    // 值要读到分隔符为止：`queued_v2` 不是闭集里的值，不能被截成 `queued` 而放行。
+    expect(findUnbackedDispatchClaim('已派（wake_kind=queued_v2），在跑。')).toMatchObject({
+      kind: 'wake-kind',
+      token: 'queued_v2',
+    });
+  });
+
+  it('flags a fabricated wake_kind even when the host dispatched in this session', () => {
+    noteLeadDispatchFact('lead-1', fact());
+
+    expect(findUnbackedDispatchClaim('派了（wake_kind=dispatched），在跑。')).toMatchObject({
+      kind: 'wake-kind',
+      token: 'dispatched',
+    });
+  });
+
+  it('accepts every wake_kind value the protocol can return', () => {
+    // provisioning = send_to_session 的 worktree 后台准备；accepted = 共享任务投递被接受。
+    for 
```

**File**: `apps/desktop/src/main/maker-ipc/__tests__/orcaTeamService.test.ts` (modified, +164/-1)
```diff
@@ -1,10 +1,11 @@
 import { createOrcaTeamEnd } from '../orcaTeamEnd.js';
 import { admitTaskAction, captureTaskActionGuard } from '../taskActionAuthorization.js';
-import { describe, expect, it, vi } from 'vitest';
+import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
 import {readFileSync} from 'node:fs';
 import ts from 'typescript';
 import { CONTINUE_AFTER_APP_EXIT_PROMPT } from '@cindy/maker-shared/synthetic-trigger';
 import { AcceptedCallbackDispatchCancelled, runAcceptedCallback } from '../acceptedCallbackRunner';
+import { dispatchFactsForTurn, resetDispatchClaimState } from '../orcaDispatchClaims';
 import { AgentInputCoordinator } from '../agent-input-coordinator.js';
 import { createOrcaInterAgentDispatcher } from '../orcaInterAgentDispatcher.js';
 
@@ -458,6 +459,7 @@ describe('OrcaTeamService updateWorker', () => {
 
 });
 
+
 function createDeps(overrides: Partial<OrcaTeamServiceDeps> = {}) {
   const calls: string[] = [];
   let workers = [createWorker()];
@@ -492,6 +494,7 @@ function createDeps(overrides: Partial<OrcaTeamServiceDeps> = {}) {
     listWorkersByLead: vi.fn(async (leadSessionId: string) =>
       workers.filter((worker) => worker.leadSessionId === leadSessionId),
     ),
+
     getLiveSession: vi.fn(() => null),
     resumeWorkerSession: vi.fn(async () => {}),
     updateWorkerStatus: vi.fn(async (workerId, status) => {
@@ -4996,3 +4999,163 @@ describe('Orca delivery scope', () => {
     expect(evaluate({ row: null })).toBe('task-gone');
   });
 });
+
+describe('dispatch claim ledger wiring through the production entry', () => {
+  // P1（2026-12-06 评审）：记账/扣账此前只有实现没有断言。用例全部从生产入口
+  // createOrcaTeamService 走，锁住「成功才记账、失败不记、取消/合并按同键扣」的契约。
+  // 账本是模块级全局，本文件前面几百个用例也往 lead-1 记过账，每个用例前先清场。
+  beforeEach(() => {
+    resetDispatchClaimState();
+  });
+  afterEach(() => {
+    resetDispatchClaimState();
+  });
+
+  function queuedEntry(clientId: string): AgentInputQueuedMessage {
+    const text = `text-${clientId}`;
+    return {
+      clientId,
+      text,
+      persistedContent: text,
+      model: 'gpt-5.4',
+      effort: 'medium',
+      permissionMode: 'bypassPermissions',
+      workingDir: '/repo',
+      chatMessage: {
+        clientId,
+        role: 'user',
+        content: text,
+        createdAt: '2026-07-21T00:00:00.000Z',
+      },
+      createOpts: {
+        agentKind: 'codex',
+        workingDir: '/repo',
+        model: 'gpt-5.4',
+      },
+      origin: { kind: 'orca', senderLabel: 'Lead', displayText: text },
+    };
+  }
+
+  function queueSnapshot(...clientIds: string[]) {
+    return {
+      pendingQueue: clientIds.map((id) => queuedEntry(id)),
+      steeringClientIds: [],
+      consumingClientIds: [],
+      isWorking: false,
+      willQueue: clientIds.length > 0,
+      queuePaused: false,
+    };
+  }
+
+  it('records a claim fact only after a successful dispatch', async () => {
+    const { service } = createDeps();
+    await service.sendToWorker({
+      callerLeadSessionId: 'lead-1', targetSessionId: 'worker-1', message: '继续',
+    });
+    expect(dispatchFactsForTurn('lead-1', 0)).toEqual([
+      expect.objectContaining({
+        dispatchId: 'client-1',
+        workerId: 'worker-1',
+        workerLabel: 'research',
+        delivery: 'direct',
+      }),
+    ]);
+  });
+
+  it('records nothing when the vendor dispatch reports failure', async () => {
+    const { service } = createDeps({
+      dispatchWorkerMessage: vi.fn(async (params): Promise<DispatchWorkerMessageResult> => ({
+        ok: false,
+        dispatchOutcome: {
+          kind: 'host-send',
+          accepted: false,
+          code: 'DELIVERY_UNKNOWN',
+          message: 'delivery unknown',
+          source: params.dispatchMeta.source,
+          context: params.dispatchMeta.context,
+        },
+      })),
+    });
+    await expect(service.sendToWorker({
+      callerLeadSessionId: 'lead-1', targetSessionId: 'worker-1', message: '继续',
+    })).resolves.toMatchObject({ ok: false });
+    expect(dispatchFactsForTurn('lead-1', 0)).toEqual([]);
+  });
+
+  it('records nothing when the vendor dispatch throws', async () => {
+    const { service } = createDeps({
+      dispatchWorkerMessage: vi.fn(async () => {
+        throw new Error('vendor socket reset');
+      }),
+    });
+    // 生产入口把 vendor 抛错归一成 ok:false（AGENT_NOT_READY），两形态都不得记账。
+    await expect(service.sendToWorker({
+      callerLeadSessionId: 'lead-1', targetSessionId: 'worker-1', message: '继续',
+    })).resolves.toMatchObject({ ok: false });
+    expect(dispatchFactsForTurn('lead-1', 0)).toEqual([]);
+  });
+
+  it('drops the queued fact on cancel using the shared dispatch-id/queued-message-id key', async () => {
+    const { deps, service } = createDeps({
+      getSessionQueueSnapshot: vi.fn(async () => queueSnapshot('qm-1', 'qm-2')),
+      dispatchWorkerMessage: vi.fn(async (params): Promise<DispatchWorkerMessageResult> => {
+        await params.onAccepted?.();
+        retur
```

**File**: `apps/desktop/src/main/maker-ipc/orcaDispatchClaims.ts` (added, +256/-0)
```diff
@@ -0,0 +1,256 @@
+/**
+ * 宿主侧的派发凭据账，以及「引用了协议里根本不存在的派发结果值」的核对。
+ *
+ * 派发由宿主自己记账：send_to_worker 被接受的那一刻就写下凭据，只来自真实动作。
+ *
+ * 核对只判闭集：`wake_kind=<值>` 的值不在协议定义的集合里，就不可能是任何一次派发的
+ * 结果，这与账本里存了多少条、会话是否重启过都无关。
+ *
+ * 编号一律不核对。账本只在内存里、有保留期与条数上限：重启之后或过了保留期，一条真实
+ * 编号与编造的编号在账本里看起来完全一样。查不到不等于编造，所以缺席一律放行——
+ * 这条规则是维护者 2026-11-26 在 PR #10477 上明确要求的，别再改回「查不到就纠」。
+ */
+
+/** 投递方式：direct = 本轮直接唤醒/立即执行，queued = 进队列等 Worker 自己取。 */
+export type OrcaDispatchDelivery = 'direct' | 'queued';
+
+/** 宿主自己的一个派发凭据：只由真实派发写下，不来自模型输出。 */
+export interface LeadDispatchFact {
+  workerId: string;
+  workerLabel: string;
+  dispatchId: string;
+  turnGeneration: number;
+  delivery: OrcaDispatchDelivery;
+  queuedMessageId?: string;
+  at: number;
+  /**
+   * 写下这条凭据的会话实例。投递落地可能晚于换实例，只靠轮次分不开「新实例第 1 轮」
+   * 与「旧实例迟到的第 1 轮」，所以凭据自带实例身份。
+   */
+  instanceToken?: number;
+}
+
+const instanceTokens = new WeakMap<object, number>();
+let nextInstanceToken = 1;
+
+/** 会话实例的稳定标记：同一个运行时对象始终得到同一个号。 */
+export function sessionInstanceToken(session: object): number {
+  let token = instanceTokens.get(session);
+  if (token === undefined) {
+    token = nextInstanceToken++;
+    instanceTokens.set(session, token);
+  }
+  return token;
+}
+
+interface LeadLedger {
+  /** 最近一次收口看到的轮次；变小说明换了会话实例，账本整体作废。 */
+  turnGeneration: number;
+  facts: LeadDispatchFact[];
+  /** 已经就哪一轮的不实凭据提醒过。同一轮只提醒一次，避免空转。 */
+  remindedGeneration: number | null;
+  /**
+   * 已经提醒过的凭据身份（`kind:token`）及时间。纠正会开启新一轮、轮次号前进，
+   * 只按轮次去重会让同一条假凭据在每一轮被重新提醒一次。
+   */
+  remindedClaims: Map<string, number>;
+  /** 账本属于哪个会话实例。换实例后旧账整体作废，新实例从第一条凭据重新记。 */
+  instanceToken?: number;
+}
+
+const ledgers = new Map<string, LeadLedger>();
+/** 派发凭据只在本轮有用，留一天足够覆盖跨重启的收口。 */
+const FACT_RETENTION_MS = 24 * 60 * 60 * 1000;
+/** 同一条不实凭据的重复提醒窗口：纠正会让轮次号前进，只按轮次去重挡不住复述。 */
+const CLAIM_REMINDER_RETENTION_MS = 30 * 60 * 1000;
+const MAX_FACTS = 200;
+
+function ledgerFor(leadSessionId: string): LeadLedger {
+  let ledger = ledgers.get(leadSessionId);
+  if (!ledger) {
+    ledger = {
+      turnGeneration: 0,
+      facts: [],
+      remindedGeneration: null,
+      remindedClaims: new Map(),
+    };
+    ledgers.set(leadSessionId, ledger);
+  }
+  return ledger;
+}
+
+/** 轮次回退 = 换了会话实例，旧账本不能继续用（否则上一实例的提醒状态会压住新实例）。 */
+function observeGeneration(ledger: LeadLedger, turnGeneration: number): void {
+  if (turnGeneration >= ledger.turnGeneration) {
+    ledger.turnGeneration = turnGeneration;
+    return;
+  }
+  ledgersReset(ledger);
+  ledger.turnGeneration = turnGeneration;
+}
+
+function ledgersReset(ledger: LeadLedger): void {
+  ledger.facts = [];
+  ledger.remindedGeneration = null;
+  // remindedClaims 不清：它的去重对象是「同一条假凭据」本身，跨轮次、跨实例重建
+  // 都成立；30 分钟 TTL 自己会过期。清掉它，纠正循环就会在换实例后从头再来。
+  ledger.instanceToken = undefined;
+}
+
+/** 记一条宿主派发凭据。 */
+export function noteLeadDispatchFact(leadSessionId: string, fact: LeadDispatchFact): void {
+  const ledger = ledgerFor(leadSessionId);
+  if (
+    fact.instanceToken !== undefined &&
+    ledger.instanceToken !== undefined &&
+    fact.instanceToken !== ledger.instanceToken
+  ) {
+    // 换了会话实例：旧账本作废，并把轮次降到新实例这一轮，
+    // 否则随后的收口按「轮次回退」再清一次，会把这条新凭据一起抹掉。
+    ledgersReset(ledger);
+    ledger.turnGeneration = fact.turnGeneration;
+  }
+  if (fact.instanceToken !== undefined) ledger.instanceToken = fact.instanceToken;
+  ledger.facts.push(fact);
+  // 写入时顺手按保留期回收：账本在收口前没有读取方，靠读方清理等于不清理。
+  const cutoff = Date.now() - FACT_RETENTION_MS;
+  ledger.facts = ledger.facts.filter((entry) => entry.at >= cutoff);
+  if (ledger.facts.length > MAX_FACTS) ledger.facts.splice(0, ledger.facts.length - MAX_FACTS);
+  // 凭据不参与轮次观察：投递落地可能晚于它所属的轮次收口，迟到的旧凭据既不能抹掉
+  // 当前账本，也不能替已经提醒过的那一轮作废记录。
+}
+
+/** 派发被撤回（恢复草稿）时扣掉凭据：它没真正交到 Worker 手上。 */
+export function dropLeadDispatchFact(leadSessionId: string, dispatchId: string): void {
+  const ledger = ledgers.get(leadSessionId);
+  if (!ledger) return;
+  ledger.facts = ledger.facts.filter((fact) => fact.dispatchId !== dispatchId);
+}
+
+/** 账本里的全部派发凭据。窗口不是墙钟也不是单轮：判断「派过没有」要看整本账。 */
+export function dispatchFactsForTurn(
+  leadSessionId: string,
+  turnGeneration: number,
+): LeadDispatchFact[] {
+  const ledger = ledgerFor(leadSessionId);
+  observeGeneration(ledger, turnGeneration);
+  const cutoff = Date.now() - FACT_RETENTION_MS;
+  ledger.facts = ledger.facts.filter((fact) => fact.at >= cutoff);
+  return [...ledger.facts];
+}
+
+/**
+ * 会话终结：销毁该 lead 的整本账（已记账凭据 + 提醒去重）。挂在共用服务生命周期上，
+ * Desktop（register.ts 的 finalizeClosedSession）与 Host（maker 的 session:closed）走同一条路。
+ */
+export function forgetLeadDispatchLedger(leadSessionId: string): void {
+  ledgers.delete(leadSessionId);
+}
+
+/** 回复里引用了一个协议里不可能出现的派发结果值。 */
+export interface UnbackedDispatchClaim {
+  kind: 'wake-kind';
+  /** 回复里出现的那个值。 */
+  token: string;
+  /** 回复里使用的标签，用于回话时指出是哪一处。 */
+  label: string;
+}
+
+/**
+ * 派发结果值的引用形状：`wake_kind=<值>`。
+ *
+ * 值读到分隔符为止（字母、数字、下划线、连字符），所以 `queued_v2` 整段读完，
+ * 不会被截成合法的 `queued` 而漏检。先断言值真正结束（后随非标识符字符）再查边界：贪婪捕获无法回溯，
+ * 边界判定不会打在值中间（否则 
```

**File**: `apps/desktop/src/main/maker-ipc/orcaTeamService.ts` (modified, +39/-0)
```diff
@@ -10,6 +10,12 @@ import type {
   CollabDispatchSuccessOutcome,
 } from './collabSendOutcome.js';
 import { AcceptedCallbackDispatchCancelled } from './acceptedCallbackRunner.js';
+import {
+  dropLeadDispatchFact,
+  forgetLeadDispatchLedger,
+  noteLeadDispatchFact,
+  sessionInstanceToken,
+} from './orcaDispatchClaims.js';
 import { rebuildQueuedOrcaLeadMessage } from './orcaInterAgentDispatcher.js';
 import { isOrcaCollaborationMessage } from './orcaQueueNote.js';
 import {
@@ -684,6 +690,12 @@ export interface OrcaTeamService {
   }): Promise<{ ok: true; released: true } | WorkerQueuedMessageFailure>;
   captureWorkerText(sessionId: string, text: string, opts?: { isFinal?: boolean }): void;
   clearAutoBridgeState(sessionId: string): void;
+  /**
+   * 会话终结时丢掉它名下的内存账（派发凭据 + 提醒去重）。两端（Desktop/Host）的
+   * 会话关闭都从这里收口：账由本服务写下，回收就挂在本服务上，而不是某个宿主
+   * 启动器自己的关闭路径——否则换个宿主，账本就永久留在进程内存里。
+   */
+  forgetSessionMemoryState(sessionId: string): void;
   /**
    * The receipt says how an accepted report was taken: delivered to the Lead now (direct send or
    * same-turn steer) or waiting in the Lead's queue under `queuedMessageId`. It only feeds
@@ -1503,6 +1515,9 @@ export function createOrcaTeamService(deps: OrcaTeamServiceDeps): OrcaTeamServic
       };
 
       const wasLiveBeforeDispatch = deps.getLiveSession(target.sessionId) !== null;
+      // 轮次在**请求时**取：排队投递可能晚于本轮收口才落地，落地时才读会把它记到下一轮头上。
+      const leadRuntime = deps.getLiveSession(link.leadSessionId);
+      const dispatchTurnGeneration = leadRuntime?.getTurnGeneration?.() ?? 0;
       let result: DispatchWorkerMessageResult;
       try {
         await params.assertCurrent?.();
@@ -1572,6 +1587,19 @@ export function createOrcaTeamService(deps: OrcaTeamServiceDeps): OrcaTeamServic
         }
         return { result, wasLiveBeforeDispatch };
       }
+      // 派发凭据只认宿主这次成功落地的投递，供 Lead 收口时的主张对账使用。
+      const workerLabel = target.label ?? target.role ?? target.id;
+      const delivery = result.mode === 'queued' ? 'queued' : 'direct';
+      noteLeadDispatchFact(link.leadSessionId, {
+        dispatchId: result.clientId,
+        turnGeneration: dispatchTurnGeneration,
+        workerId: target.id,
+        workerLabel,
+        delivery,
+        ...(delivery === 'queued' ? { queuedMessageId: result.clientId } : {}),
+        ...(leadRuntime ? { instanceToken: sessionInstanceToken(leadRuntime) } : {}),
+        at: Date.now(),
+      });
       if (result.mode === 'dispatched') {
         // The dependency result is the direct vendor-dispatch settlement. Keep this idempotent
         // fallback even though the dispatcher also reports commit through the callback.
@@ -2258,6 +2286,7 @@ export function createOrcaTeamService(deps: OrcaTeamServiceDeps): OrcaTeamServic
             },
     });
     if (!controlled.ok) return mapWorkerQueueControlFailure(controlled);
+    dropLeadDispatchFact(params.callerLeadSessionId, params.queuedMessageId);
     deps.log.info('orca lead cancelled queued worker message', {
       workerId: found.worker.id,
       workerSessionId: found.worker.sessionId,
@@ -2367,6 +2396,12 @@ export function createOrcaTeamService(deps: OrcaTeamServiceDeps): OrcaTeamServic
         messages,
       };
     }
+    // 合并没有把这几条消息投递出去：它们作为独立凭据已经不成立，留着只会让账本比
+    // 真实派发多，核对随之偏放行。合并后的那条代表全部（survivor=targets[0]），
+    // 所以只扣被并掉的其余几条。
+    for (const id of params.queuedMessageIds.slice(1)) {
+      dropLeadDispatchFact(params.callerLeadSessionId, id);
+    }
     deps.log.info('orca lead merged queued worker messages', {
       workerId: found.worker.id,
       workerSessionId: found.worker.sessionId,
@@ -2490,6 +2525,9 @@ export function createOrcaTeamService(deps: OrcaTeamServiceDeps): OrcaTeamServic
     clearAutoBridgeState(sessionId) {
       clearRuntimeState(sessionId);
     },
+    forgetSessionMemoryState(sessionId) {
+      forgetLeadDispatchLedger(sessionId);
+    },
     captureLocalWorkerReport(sessionId) {
       const state = autoBridge.get(sessionId);
       // Direct user turns have no Lead obligation. In particular, a late callback must
@@ -2572,6 +2610,7 @@ export function createOrcaTeamService(deps: OrcaTeamServiceDeps): OrcaTeamServic
     },
     captureWorkerTerminalTurn,
     noteWorkerProductTerminal,
+
     async handleWorkerTurnStarted(sessionId) {
       const link = await deps.getWorkerLinkBySessionId(sessionId);
       if (!link) return;
```

**File**: `apps/desktop/src/main/maker-ipc/register.ts` (modified, +3/-0)
```diff
@@ -8016,6 +8016,9 @@ const sessionBindings = createSessionBindingLifecycle<WiredSession, WiredSession
         sessionTurnActivityTracker.deleteSession(session.id);
         sessionListActivityTracker.deleteSession(session.id);
         turnNotificationRegistry.clearSession(session.id);
+        // 派发主张账本跟着会话走：会话关了，账与提醒状态一起销毁。销毁挂在共用
+        // 服务生命周期上（Host 走 maker 的 session:closed），两侧同一条路。
+        orcaTeamServiceForEvents?.forgetSessionMemoryState(session.id);
         getAgentIslandService()?.releaseSilentTurnHold(session.id);
         sessionTurnBoundaryGenerationById.delete(session.id);
         markSessionTurnEnded(session.id, undefined, {
```

**File**: `apps/host/src/agent/orca.test.mjs` (modified, +10/-0)
```diff
@@ -53,6 +53,7 @@ import { createFakeMaker } from '../test-support/input-queue-maker.mjs';
 import { createInputQueue } from './input-queue.mjs';
 import { createHostOrca } from './orca.ts';
 import { createHostOrcaMcp } from './orca-mcp.ts';
+import { dispatchFactsForTurn, noteLeadDispatchFact } from '../../../desktop/src/main/maker-ipc/orcaDispatchClaims.ts';
 import { createHostRemoteWorker } from './orca-remote-worker.ts';
 import { createHostReviewContextResolver } from './review-context.ts';
 import { createHostSessionHandoff } from './session-handoff.ts';
@@ -299,6 +300,15 @@ test('controllers share the authoritative Orca team, permission decisions and pe
       hasConfirmationChannel: id => host.hasOrcaConfirmationChannel(id), confirmationTimeoutMs, t: key => key, publish: hub.publish,
     });
     await orca.initialize();
+    // 派发主张账本（P1 2026-12-06）：Host 的记账主体就是 createHostOrca 暴露的同一个
+    // team；会话终结（main.ts 收口 session:closed）调 forgetSessionMemoryState 整本销毁，
+    // 不会随 Node 常驻进程无限累积。断言后清场，不污染后续派发流。
+    noteLeadDispatchFact('lead', {
+      dispatchId: 'client-host-1', turnGeneration: 0, workerId: 'worker',
+      workerLabel: 'Worker', delivery: 'direct', at: Date.now(),
+    });
+    orca.team.forgetSessionMemoryState('lead');
+    assert.equal(dispatchFactsForTurn('lead', 0).length, 0, 'host team forget clears the dispatch claim ledger');
     bindOrcaTeamStoreOutput({ broadcastSessionPatch: (sessionId, patch) => hub.publish({ type: 'session_changed', sessionId, patch }),
       compactSessionToolResults: async () => {} });
     const approval = createOrcaWorkerApprovalContext({
```

**File**: `apps/host/src/main.ts` (modified, +10/-0)
```diff
@@ -1086,6 +1086,8 @@ let currentMcpProviders: McpProvider[] = [];
 let taskRuntimePlugins: ReturnType<typeof createHostTaskRuntimePlugins> | null = null;
 /** The maker's session-closed subscription of the current agent graph (runtime-selection.ts). */
 let offMakerSessionClosed: (() => void) | null = null;
+/** The orca dispatch-claim ledger session-closed subscription (ownerOrca.team.forgetSessionMemoryState). */
+let offOrcaLedgerSessionClosed: (() => void) | null = null;
 /** The desktop Git snapshot coordinator for this owner's tasks (agent/git-snapshot.ts). */
 let gitSnapshot: HostGitSnapshot | null = null;
 const hostLog = createLogger('host');
@@ -1853,6 +1855,12 @@ async function ensureRuntime(ownerId: string): Promise<void> {
     // delete, shutdown): the Maker emits it from the session's own close, as the desktop's per-session
     // status listener finalizes it (sessionBindingLifecycle.ts).
     offMakerSessionClosed = runtimeSelection.attachMaker(agentGraph.maker);
+    // The dispatch-claim ledger dies with the session: Host's every session close funnels through the
+    // Maker event above, so wire the shared team teardown here (desktop finalizes it via
+    // register.ts's clearTurnState — both sides call team.forgetSessionMemoryState).
+    offOrcaLedgerSessionClosed = agentGraph.maker.on(event => {
+      if (event.type === 'session:closed') ownerOrca.team.forgetSessionMemoryState(event.sessionId);
+    });
     gitSnapshot = createHostGitSnapshot(agentGraph.maker);
     agentAuth = createHostAgentAuth({ maker: agentGraph.maker, readApiKey: () => gateway?.credential ?? null,
       publish: (channel, payload) => eventHub.publish({ type: 'plugin_push', channel, payload }) });
@@ -3778,6 +3786,8 @@ async function disposeOwnerRuntime(): Promise<void> {
     hostConfirmations = null;
     offMakerSessionClosed?.();
     offMakerSessionClosed = null;
+    offOrcaLedgerSessionClosed?.();
+    offOrcaLedgerSessionClosed = null;
     agentGraph = null;
     currentMcpProviders = [];
     gitSnapshot = null;
```

---

### Incident Patch 2: `6e70a971` (2026-12-06)
**Commit Message**: fix(desktop): 禁用主进程 undici v8 的 HTTP/2 协商，避免 node:http2 原生 OOM 崩溃 (#15944)

* fix(desktop): pin main-process undici dispatchers to HTTP/1.1 to prevent node:http2 OOM crashes

Undici v8 enables HTTP/2 ALPN by default (allowH2: true). On Electron 42 /
Node 24, aborted or stalled HTTP/2 streams with request bodies during
network disruptions can trigger a native node:http2 loop in
Http2Session::SendPendingData -> CopyDataIntoOutgoing -> PushOutgoingBuffer,
growing outgoing_buffers_ to 2 GiB (0x80000008) and terminating the main
process via PartitionAlloc EXC_BREAKPOINT / SIGTRAP.

- Install an HTTP/1.1-only global npm undici dispatcher at desktop main
  bootstrap (after initLogger, before services issue outbound requests).
- Explicitly set allowH2: false across outbound-fetch (direct agent,
  outboundUndiciFetch direct fallback, SOCKS5 TLS connector & agent, and
  HTTP/HTTPS ProxyAgent with proxyTls while preserving upstream TLS SNI),
  refinerHttpDispatcher, and mobilePreview.
- Add real-socket TLS ClientHello ALPN & SNI regression tests covering
  global, direct, HTTP CONNECT proxy, SOCKS5 proxy, and refiner paths.

Assisted-by: Cindy (https://cindy.app)
Signed-off-by: Chris <[REDACT

**File**: `apps/desktop/src/main/bootstrap-electron.ts` (modified, +4/-0)
```diff
@@ -1,3 +1,4 @@
+import { configureUndiciHttp1GlobalDispatcher } from './maker-host/undiciHttp1Policy.js';
 import { createCompanyTokenReporting } from './usage/companyTokenReporting.desktop.js';
 import { LOCKED_SECURE_WEB_PREFERENCES } from './security/secureWebPreferences.js';
 import type { HostConnectionState } from '@cindy/maker-shared/host-event-stream';
@@ -196,6 +197,9 @@ import {
 
 let retryPiRuntimeAfterNetworkRecovery: (() => void) | null = null;
 let disposePiRuntimeRecovery: (() => void) | null = null;
+// Pin npm undici (v8+) global dispatcher to HTTP/1.1 before any service issues requests.
+configureUndiciHttp1GlobalDispatcher();
+
 // Background Pi recovery has a bounded download budget; startup only uses local assets.
 const PI_AGENT_INSTALL_STARTUP_DEADLINE_MS = 60_000;
 
```

**File**: `apps/desktop/src/main/cindy-brain/mobilePreview.ts` (modified, +1/-1)
```diff
@@ -87,7 +87,7 @@ export class MobilePluginPreview {
   }
 }
 
-const directAgent = new Agent();
+const directAgent = new Agent({ allowH2: false });
 const directFetch: typeof fetch = (url, init) =>
   undiciFetch(String(url), { ...init, dispatcher: directAgent } as Parameters<
     typeof undiciFetch
```

**File**: `apps/desktop/src/main/maker-host/__tests__/outboundFetch.test.ts` (modified, +12/-3)
```diff
@@ -652,8 +652,7 @@ describe('outboundFetch', () => {
     expect(firstInit.redirect).toBe('manual');
     expect(firstInit.dispatcher).toBeDefined();
     expect(secondUrl).toBe('https://cdn.example.net/final');
-    // 第二跳解析为直连 → 不带 dispatcher(走 undici 自己的全局池)。
-    expect(secondInit.dispatcher).toBeUndefined();
+    expect(secondInit.dispatcher).toBeInstanceOf(UndiciAgent);
     expect(resolverState.resolve).toHaveBeenCalledWith('https://cdn.example.net/final');
   });
 
@@ -836,9 +835,19 @@ describe('outboundUndiciFetch', () => {
   it('keeps using undici on both paths (callers consume undici Response)', async () => {
     await outboundUndiciFetch('https://api.openai.com/v1/models');
     expect(undiciState.fetch).toHaveBeenCalledTimes(1);
+    const [, directInit] = undiciState.fetch.mock.calls[0] as unknown as [unknown, Record<string, unknown>];
+    expect(directInit.dispatcher).toBeInstanceOf(UndiciAgent);
+    const customDispatcher = new UndiciAgent({ allowH2: false });
+    try {
+      await outboundUndiciFetch('https://api.openai.com/v1/models', { dispatcher: customDispatcher });
+      const [, customInit] = undiciState.fetch.mock.calls[1] as unknown as [unknown, Record<string, unknown>];
+      expect(customInit.dispatcher).toBe(customDispatcher);
+    } finally {
+      await customDispatcher.close();
+    }
     resolverState.resolve.mockResolvedValue('http://127.0.0.1:7890');
     await outboundUndiciFetch('https://api.openai.com/v1/models');
-    const [, init] = undiciState.fetch.mock.calls[1] as unknown as [unknown, Record<string, unknown>];
+    const [, init] = undiciState.fetch.mock.calls[2] as unknown as [unknown, Record<string, unknown>];
     expect(pick(init.dispatcher, 'https://api.openai.com/v1/models')).toBeInstanceOf(ProxyAgent);
   });
 });
```

**File**: `apps/desktop/src/main/maker-host/__tests__/undiciHttp1Policy.test.ts` (added, +284/-0)
```diff
@@ -0,0 +1,284 @@
+import { createServer as createHttpServer } from 'node:http';
+import { createConnection, createServer as createTcpServer, type AddressInfo, type Socket } from 'node:net';
+import { afterEach, describe, expect, it } from 'vitest';
+import { Agent, fetch as undiciFetch, getGlobalDispatcher, setGlobalDispatcher } from 'undici';
+
+import { createOutboundTransport } from '../outbound-fetch.js';
+import { configureUndiciHttp1GlobalDispatcher } from '../undiciHttp1Policy.js';
+import { createRefinerHttpDispatcher } from '../../voice-input/refinerHttpDispatcher.js';
+
+interface ParsedClientHello {
+  alpn: string[];
+  sni: string | null;
+}
+
+/** Parses TLS ClientHello SNI (0x0000) and ALPN (0x0010) extensions from raw bytes. */
+function parseTlsClientHello(buf: Buffer): ParsedClientHello | null {
+  if (buf.length < 9 || buf[0] !== 0x16) return null;
+  const recordLen = buf.readUInt16BE(3);
+  if (buf.length < 5 + recordLen) return null;
+  let offset = 5;
+  if (buf[offset] !== 0x01) return null; // ClientHello
+  offset += 4; // handshake header
+  offset += 2 + 32; // legacy_version + random
+  if (offset >= buf.length) return null;
+  const sessionIdLen = buf[offset]!;
+  offset += 1 + sessionIdLen;
+  if (offset + 2 > buf.length) return null;
+  const cipherSuitesLen = buf.readUInt16BE(offset);
+  offset += 2 + cipherSuitesLen;
+  if (offset + 1 > buf.length) return null;
+  const compressionLen = buf[offset]!;
+  offset += 1 + compressionLen;
+  if (offset + 2 > buf.length) return { alpn: [], sni: null };
+  const extensionsEnd = Math.min(buf.length, offset + 2 + buf.readUInt16BE(offset));
+  offset += 2;
+
+  const alpn: string[] = [];
+  let sni: string | null = null;
+  while (offset + 4 <= extensionsEnd) {
+    const extType = buf.readUInt16BE(offset);
+    const extLen = buf.readUInt16BE(offset + 2);
+    const extStart = offset + 4;
+    const extEnd = extStart + extLen;
+    if (extEnd > extensionsEnd) break;
+
+    if (extType === 0x0000 && extLen >= 5) {
+      // server_name extension
+      let p = extStart + 2; // list length
+      while (p + 3 <= extEnd) {
+        const nameType = buf[p]!;
+        const nameLen = buf.readUInt16BE(p + 1);
+        p += 3;
+        if (p + nameLen > extEnd) break;
+        if (nameType === 0x00) sni = buf.subarray(p, p + nameLen).toString('ascii');
+        p += nameLen;
+      }
+    } else if (extType === 0x0010 && extLen >= 2) {
+      // ALPN extension
+      let p = extStart + 2; // list length
+      while (p + 1 <= extEnd) {
+        const protoLen = buf[p]!;
+        p += 1;
+        if (p + protoLen > extEnd) break;
+        alpn.push(buf.subarray(p, p + protoLen).toString('ascii'));
+        p += protoLen;
+      }
+    }
+    offset = extEnd;
+  }
+  return { alpn, sni };
+}
+
+/** Captures the first TLS ClientHello on a loopback TCP listener, then closes the socket. */
+async function startClientHelloCaptureServer(): Promise<{
+  port: number;
+  nextHello: () => Promise<ParsedClientHello>;
+  close: () => Promise<void>;
+}> {
+  const pendingResolvers: Array<(hello: ParsedClientHello) => void> = [];
+  const captured: ParsedClientHello[] = [];
+
+  const server = createTcpServer((socket: Socket) => {
+    const chunks: Buffer[] = [];
+    socket.on('data', (chunk) => {
+      chunks.push(typeof chunk === 'string' ? Buffer.from(chunk) : chunk);
+      const parsed = parseTlsClientHello(Buffer.concat(chunks));
+      if (!parsed) return;
+      socket.destroy();
+      const resolve = pendingResolvers.shift();
+      if (resolve) resolve(parsed);
+      else captured.push(parsed);
+    });
+    socket.on('error', () => {});
+  });
+
+  await new Promise<void>((resolve) => server.listen(0, '127.0.0.1', resolve));
+  const { port } = server.address() as AddressInfo;
+
+  return {
+    port,
+    nextHello: () => {
+      const queued = captured.shift();
+      if (queued) return Promise.resolve(queued);
+      return new Promise<ParsedClientHello>((resolve) => {
+        pendingResolvers.push(resolve);
+      });
+    },
+    close: () => new Promise<void>((resolve) => server.close(() => resolve())),
+  };
+}
+
+/** Minimal HTTP CONNECT proxy forwarding every CONNECT tunnel to `targetPort` on 127.0.0.1. */
+async function startHttpConnectProxy(targetPort: number): Promise<{
+  url: string;
+  close: () => Promise<void>;
+}> {
+  const server = createHttpServer();
+  server.on('connect', (_req, clientSocket, head) => {
+    const upstream = createConnection({ host: '127.0.0.1', port: targetPort }, () => {
+      clientSocket.write('HTTP/1.1 200 Connection Established\r\n\r\n');
+      if (head.length > 0) upstream.write(head);
+      upstream.pipe(clientSocket);
+      clientSocket.pipe(upstream);
+    });
+    upstream.on('error', () => clientSocket.destroy());
+    clientSocket.on('error', () => upstream.destroy());
+  });
+  await new Promise<void>((resolve) => server.listen(0, '127.0.0.1', resolve));
+  const { port } = ser
```

**File**: `apps/desktop/src/main/maker-host/outbound-fetch.ts` (modified, +19/-7)
```diff
@@ -112,9 +112,10 @@ const warnedOrigins = new Set<string>();
 const proxyDecisionCache = new Map<string, { raw: string | null; expiresAt: number }>();
 let directAgent: UndiciAgent | null = null;
 
-/** 重定向落到 loopback / 已知直连 origin 时用的直连池(与代理池同握手调优)。 */
+/** 重定向落到 loopback / 已知直连 origin 时用的直连池(与代理池同握手调优,禁用 H2 防 node:http2 OOM)。 */
 function getDirectAgent(): UndiciAgent {
   directAgent ??= new UndiciAgent({
+    allowH2: false,
     connect: { autoSelectFamilyAttemptTimeout: CONNECT_ATTEMPT_TIMEOUT_MS },
   });
   return directAgent;
@@ -429,22 +430,30 @@ function createProxyDispatcher(
     // 自带 connector 无法复用 —— 那时 TLS 段退回默认握手参数。
     const tlsOptions =
       typeof connect === 'function'
-        ? { autoSelectFamilyAttemptTimeout: CONNECT_ATTEMPT_TIMEOUT_MS }
+        ? { autoSelectFamilyAttemptTimeout: CONNECT_ATTEMPT_TIMEOUT_MS, allowH2: false }
         : {
             ...((connect ?? {}) as Record<string, unknown>),
             ...(targetServername ? { servername: targetServername } : {}),
+            allowH2: false,
           };
     return new UndiciAgent({
       ...agentOptions,
+      allowH2: false,
       connect: createSocks5Connector(proxy, tlsOptions),
     });
   }
+  // 注意：不要在没有 targetServername 时传 `requestTls: { allowH2: false }`。
+  // undici ProxyAgent 在 `this[kRequestTls]` 为真时会直接取 `this[kRequestTls].servername`，
+  // 不再回退到 `opts.servername`，会导致常规代理 HTTPS 请求丢失 TLS SNI。
+  // 顶层 `allowH2: false` 已让 ProxyAgent 走内建的 `kConnectEndpointHTTP1`（固定 HTTP/1.1）。
   return new ProxyAgent({
     ...agentOptions,
+    allowH2: false,
     uri: proxy.url,
     ...(proxy.authHeader ? { token: proxy.authHeader } : {}),
     connect,
-    ...(targetServername ? { requestTls: { servername: targetServername } } : {}),
+    proxyTls: { allowH2: false },
+    ...(targetServername ? { requestTls: { servername: targetServername, allowH2: false } } : {}),
   });
 }
 
@@ -899,7 +908,7 @@ async function followRedirectsThroughProxy(
   let method = String(request.init.method ?? 'GET');
   let body = request.init.body as Buffer | undefined;
   const headers = new Headers(request.init.headers as Array<[string, string]>);
-  let dispatcher: Dispatcher | undefined = initialDispatcher;
+  let dispatcher = initialDispatcher;
 
   for (let hop = 0; ; hop += 1) {
     const res = (await undiciFetch(url as never, {
@@ -908,7 +917,7 @@ async function followRedirectsThroughProxy(
       ...(body ? { body } : {}),
       redirect: 'manual',
       ...(signal ? { signal } : {}),
-      ...(dispatcher ? { dispatcher } : {}),
+      dispatcher,
     } as never)) as unknown as {
       status: number;
       headers: { get(name: string): string | null };
@@ -952,7 +961,8 @@ async function followRedirectsThroughProxy(
     // 3xx 的 body 不会被消费,显式取消以归还连接。
     await res.body?.cancel().catch(() => undefined);
     url = next.href;
-    dispatcher = await resolveOutboundDispatcher(url, { signal });
+    // Node Host does not install Desktop's global HTTP/1.1 dispatcher.
+    dispatcher = (await resolveOutboundDispatcher(url, { signal })) ?? getDirectAgent();
   }
 }
 
@@ -1005,7 +1015,9 @@ const outboundUndiciFetch: typeof undiciFetch = async (input, init) => {
     init as Parameters<typeof globalThis.fetch>[1],
   );
   const dispatcher = await resolveOutboundDispatcher(target, { signal });
-  if (!dispatcher) return undiciFetch(input, init);
+  if (!dispatcher) {
+    return undiciFetch(input, init?.dispatcher ? init : { ...init, dispatcher: getDirectAgent() });
+  }
   const request = await normalizeForUndici(
     input as Parameters<typeof globalThis.fetch>[0],
     init as Parameters<typeof globalThis.fetch>[1],
```

**File**: `apps/desktop/src/main/maker-host/undiciHttp1Policy.ts` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+import { Agent, setGlobalDispatcher } from 'undici';
+
+/**
+ * Happy Eyeballs per-address attempt timeout matching `main/index.ts`
+ * (`setDefaultAutoSelectFamilyAttemptTimeout(2500)`) and `outbound-fetch.ts`.
+ */
+export const MAIN_UNDICI_CONNECT_ATTEMPT_TIMEOUT_MS = 2500;
+
+/**
+ * Pins npm `undici` (v8+) global dispatcher to HTTP/1.1 (`allowH2: false`).
+ *
+ * Undici v8 enabled HTTP/2 ALPN by default (`allowH2: true`). On Electron 42 /
+ * Node 24, aborted or stalled HTTP/2 streams with request bodies during network
+ * drops can trigger a native `node:http2` loop in
+ * `Http2Session::SendPendingData` -> `CopyDataIntoOutgoing` ->
+ * `PushOutgoingBuffer`, growing `outgoing_buffers_` to 2 GiB and crashing the
+ * main process with PartitionAlloc `EXC_BREAKPOINT` / `SIGTRAP`.
+ *
+ * Keeping the global dispatcher HTTP/1.1-only covers every main-process caller
+ * of npm `undici`'s `fetch` / `request` that does not pass a custom dispatcher
+ * (e.g. `plugin-publisher/putObject.ts`, `im/host.ts`).
+ */
+export function configureUndiciHttp1GlobalDispatcher(): Agent {
+  const dispatcher = new Agent({
+    allowH2: false,
+    connect: {
+      autoSelectFamilyAttemptTimeout: MAIN_UNDICI_CONNECT_ATTEMPT_TIMEOUT_MS,
+    },
+  });
+  setGlobalDispatcher(dispatcher);
+  return dispatcher;
+}
```

**File**: `apps/desktop/src/main/voice-input/refinerHttpDispatcher.ts` (modified, +2/-1)
```diff
@@ -54,9 +54,10 @@ export function createRefinerHttpDispatcher(): Agent {
   return new Agent(refinerAgentOptions(resolveRefinerHttpDispatcherOptions()));
 }
 
-/** 上面两种池共用的 undici Agent 配置(直连池与代理池同调优)。 */
+/** 上面两种池共用的 undici Agent 配置(直连池与代理池同调优,显式固定 HTTP/1.1)。 */
 function refinerAgentOptions(options: RefinerHttpDispatcherOptions): Agent.Options {
   return {
+    allowH2: false,
     keepAliveTimeout: options.keepAliveMs,
     keepAliveMaxTimeout: 600_000,
     connections: 4,
```

---

### Incident Patch 3: `a3cd340f` (2026-12-06)
**Commit Message**: fix(worktree): Host 只读分支状态不再运行 filter 与自定义 merge driver (#15940)

* 🐛 fix(worktree): keep host status reads off clean filters

- :bug: Host branch-sync status reads ran external programs that can write into the repository even under a profile hold (Git LFS stores objects under .git/lfs). `GIT_OPTIONAL_LOCKS=0` and the temporary object store only stop Git's own writes. `git status` now blanks every configured clean/process driver, so a stat-changed filtered file may be over-reported as dirty. It also no longer recurses into submodules, which read their own filter config; a populated submodule makes the status unknown. The diverged merge-tree preflight fails closed when a custom `merge.<name>.driver` is configured, or when `merge.renormalize` would run smudge or clean filters.

Signed-off-by: Kros Dai <[REDACTED_EMAIL]>
Amp-Thread-ID: https://ampcode.com/threads/T-01a24865-af3b-71ae-97df-f814b2481f3b

* 🐛 fix(worktree): cover empty-named filter and merge drivers

- :bug: Git accepts `[filter ""]` / `[merge ""]` selected by `filter=` / `merge=`, and runs them, but the driver probes required a non-empty name, so a Host read could still run them

Signed-off-by: Kros Dai <[REDACTED_EMA

**File**: `apps/desktop/src/main/worktree/branchSync.ts` (modified, +9/-2)
```diff
@@ -2,10 +2,12 @@ import path from 'node:path';
 import { access, realpath } from 'node:fs/promises';
 import { gitExec, GitExecError, type GitExecOpts, type GitExecResult } from './gitExec';
 import {
+  assertMergeTreeRunsNoProgram,
   assertReadOnlyGitReady,
   createReadOnlyGitBudget,
   isMissingObjectError,
   readOnlyGitExec,
+  readOnlyStatusArgs,
   ReadOnlyGitUnavailableError,
   withTemporaryObjectStore,
 } from './readOnlyGit';
@@ -143,7 +145,8 @@ const MERGE_TREE_ARGS = ['merge-tree', '--write-tree', '--name-only', '--no-mess
 /**
  * Zero-mutation conflict preflight between local and remote refs via `git merge-tree --write-tree`.
  * A read-only caller runs it against a disposable object store so the tree object never lands in
- * the repository; if that store cannot be prepared the result stays conservative (conflict).
+ * the repository; if that store cannot be prepared, or a merge driver or renormalization would run
+ * an external program, the result stays conservative (conflict).
  * Fail-closed: if git is too old or the command fails unexpectedly, report conflict=true.
  */
 export async function preflightDivergedMergeTree(
@@ -156,6 +159,7 @@ export async function preflightDivergedMergeTree(
   const args = [...MERGE_TREE_ARGS, localRef, remoteRef];
   try {
     if (git.readOnly) {
+      await assertMergeTreeRunsNoProgram(baseRepo, git.budget);
       await withTemporaryObjectStore(baseRepo, git.budget, (extraEnv) => git.run(args, baseRepo, extraEnv));
     } else {
       await gitExec(args, baseRepo, localOpts);
@@ -308,7 +312,10 @@ async function readBranchSyncStatusWithin(
     ? dirtyPaths(
         (
           await git.run(
-            ['status', '--porcelain', '-z', '--untracked-files=all'],
+            [
+              ...(git.readOnly ? await readOnlyStatusArgs(status.checkoutPath, git.budget) : ['status']),
+              '--porcelain', '-z', '--untracked-files=all',
+            ],
             status.checkoutPath,
           )
         ).stdout,
```

**File**: `apps/desktop/src/main/worktree/readOnlyGit.ts` (modified, +84/-3)
```diff
@@ -3,10 +3,10 @@
  *
  * A Host read must never change the repository it is asked about: no index refresh, no
  * auto-maintenance, no global trust repair, no lazy fetch of missing objects in a partial clone,
- * and no loose objects from a merge-tree preflight. Desktop keeps its historical behaviour; only
- * callers that opt into this budget get the stricter contract.
+ * no filter programs, and no loose objects from a merge-tree preflight. Desktop keeps its
+ * historical behaviour; only callers that opt into this budget get the stricter contract.
  */
-import { mkdir, mkdtemp, rm, writeFile } from 'node:fs/promises';
+import { lstat, mkdir, mkdtemp, rm, writeFile } from 'node:fs/promises';
 import os from 'node:os';
 import path from 'node:path';
 
@@ -163,6 +163,87 @@ export function readOnlyGitExec(
   });
 }
 
+/** Names of configured filter drivers that define one of `kinds` (e.g. `clean|process`). */
+async function configuredFilterDrivers(cwd: string, budget: ReadOnlyGitBudget, kinds: string): Promise<Set<string>> {
+  const names = await configOrAbsent(
+    ['config', '--name-only', '-z', '--get-regexp', `^filter\\..*\\.(${kinds})$`],
+    cwd,
+    readOnlyGitOptions(budget),
+  );
+  return new Set(
+    (names ?? '').split('\0').filter(Boolean).map((name) => name.slice('filter.'.length, name.lastIndexOf('.'))),
+  );
+}
+
+/**
+ * Git inspects a submodule's worktree only when `<path>/.git` exists. That child `git status`
+ * reads the submodule's own config, whose filter drivers the parent cannot list or override.
+ */
+async function assertNoPopulatedSubmodule(cwd: string, budget: ReadOnlyGitBudget): Promise<void> {
+  let stdout: string;
+  try {
+    ({ stdout } = await readOnlyGitExec(['ls-files', '-z', '--stage'], cwd, budget));
+  } catch (error) {
+    if (error instanceof GitExecError && error.cause?.code === 'ERR_CHILD_PROCESS_STDIO_MAXBUFFER') {
+      throw new ReadOnlyGitUnavailableError('index is too large to check for submodules');
+    }
+    throw error;
+  }
+  for (const entry of stdout.split('\0')) {
+    if (!entry.startsWith('160000 ')) continue;
+    const gitlink = entry.slice(entry.indexOf('\t') + 1);
+    const populated = await lstat(path.join(cwd, gitlink, '.git')).then(() => true, () => false);
+    if (populated) throw new ReadOnlyGitUnavailableError('a populated submodule may run its own filters');
+  }
+}
+
+/**
+ * Leading options and subcommand for a dirty-state read (`git status`) that runs no filter
+ * program. A clean or process filter is external, and Git LFS stores objects under .git/lfs while
+ * it cleans, so every configured driver is blanked. Without the filter Git hashes the raw bytes: a
+ * filtered file whose stat changed may be reported as modified, an over-count rather than a write.
+ * Submodules are not recursed into; a populated one makes the dirty state unknown.
+ */
+export async function readOnlyStatusArgs(cwd: string, budget: ReadOnlyGitBudget): Promise<string[]> {
+  const drivers = await configuredFilterDrivers(cwd, budget, 'clean|process');
+  await assertNoPopulatedSubmodule(cwd, budget);
+  const args: string[] = [];
+  for (const driver of drivers) {
+    // `-c` splits at the first "=", so such a driver cannot be overridden.
+    if (driver.includes('=')) throw new ReadOnlyGitUnavailableError('filter driver name contains "="');
+    // A required driver with no command makes Git fail instead of comparing raw bytes.
+    args.push('-c', `filter.${driver}.clean=`, '-c', `filter.${driver}.process=`, '-c', `filter.${driver}.required=false`);
+  }
+  // Without recursion a populated submodule could appear between the check and the status.
+  return [...args, 'status', '--ignore-submodules=dirty'];
+}
+
+/**
+ * merge-tree runs a configured `merge.<name>.driver` on files both sides changed, and with
+ * `merge.renormalize` also their smudge and clean filters. A temporary object store redirects
+ * Git's own writes, not an external program's, so refuse the read. Built-in drivers such as
+ * `union` or `binary` run inside Git and need no configuration.
+ */
+export async function assertMergeTreeRunsNoProgram(cwd: string, budget: ReadOnlyGitBudget): Promise<void> {
+  const drivers = await configOrAbsent(
+    ['config', '--name-only', '-z', '--get-regexp', '^merge\\..*\\.driver$'],
+    cwd,
+    readOnlyGitOptions(budget),
+  );
+  if (drivers?.split('\0').some(Boolean)) {
+    throw new ReadOnlyGitUnavailableError('a custom merge driver would run');
+  }
+  const renormalize = await configOrAbsent(
+    ['config', '--type=bool', '--get', 'merge.renormalize'],
+    cwd,
+    readOnlyGitOptions(budget),
+  );
+  if (renormalize?.trim() !== 'true') return;
+  if ((await configuredFilterDrivers(cwd, budget, 'clean|smudge|process')).size > 0) {
+    throw new ReadOnlyGitUnavailableError('merge.renormalize would run filter drivers');
+  }
+}
+
 /** Missing objects mean the answer cannot be proven without fetching; callers report unknown. */
 
```

**File**: `apps/host/src/ipc-bindings/batch6a-git-worktree-guards.test.mjs` (modified, +158/-2)
```diff
@@ -3,9 +3,11 @@
  * - 生产入口：Desktop Host IPC proxy → 回环 HTTP → 通用 route → git-worktree 生产绑定、真实 git 仓库、
  *   真实 worktree 注册表/资料目录与临时 SQLite。
  * - 依据／缺口：6A 首轮复审发现 hold 下 Git 读会写仓库、资料读会恢复 .bak 并建目录、路径只做语法校验、
- *   注册表跨账号共享、取消后仍派发 Git。这里逐项给出可复现的反例。
+ *   注册表跨账号共享、取消后仍派发 Git；复审又发现 status 比较内容、递归子模块以及 merge-tree（自定义
+ *   merge driver、renormalize）会运行可写仓库的外部程序。这里逐项给出可复现的反例。
  * - 最小失败输入：ahead/behind 各 1 的合成仓库、只有 worktrees.json.bak 的资料根、项目外的目录与
- *   symlink、另一位账号绑定的注册项、取消中的 check-ref-format。
+ *   symlink、另一位账号绑定的注册项、取消中的 check-ref-format、同长度改动的 filter 文件、只在子模块
+ *   配置 filter 的已检出子模块、开启 merge.renormalize 或配置自定义 merge driver 且双方都改了同一文件的分叉。
  * - tier：进程内联调，临时目录/临时 SQLite/真实回环，无窗口、无真实资料。
  */
 import assert from 'node:assert/strict';
@@ -297,6 +299,160 @@ test('host Git reads never modify the repository or the profile', { timeout: 30_
   assert.deepEqual(harness.logs.filter(event => event.outcome === 'result_mismatch'), []);
 });
 
+// An empty driver name (`[filter ""]` selected by `filter=`) is valid Git config and runs too.
+for (const driver of ['probe', '']) test(`the dirty-state read never runs a clean filter that writes into the repository (driver ${JSON.stringify(driver)})`, { timeout: 30_000 }, async context => {
+  const harness = await hostHarness(context, 'cindy-git-filter-');
+  const repo = path.join(harness.root, 'repo');
+  fs.mkdirSync(repo);
+  const git = gitIn(repo);
+  git('init', '-b', 'main');
+  git('config', 'user.email', 'fixture@example.invalid');
+  git('config', 'user.name', 'Fixture');
+  // Like Git LFS, the clean filter stores the content in the repository and outputs a pointer.
+  git('config', `filter.${driver}.clean`, 'git hash-object -w --stdin');
+  git('config', `filter.${driver}.required`, 'true');
+  fs.writeFileSync(path.join(repo, '.gitattributes'), `*.bin filter=${driver}\n`);
+  const tracked = path.join(repo, 'data.bin');
+  fs.writeFileSync(tracked, 'one\n');
+  git('add', '.gitattributes', 'data.bin');
+  git('commit', '-m', 'initial');
+  harness.insertSession('session-a', repo);
+  // Same size, older mtime: Git must compare content, which is where it would run the filter.
+  fs.writeFileSync(tracked, 'two\n');
+  fs.utimesSync(tracked, new Date(2_000_000_000), new Date(2_000_000_000));
+
+  const indexFile = path.join(repo, '.git', 'index');
+  const before = { objects: objectFingerprint(repo), index: sha256(indexFile) };
+  harness.setHeld(true);
+  try {
+    const status = await harness.invoke('worktree:branch-sync-status', [{ baseRepo: repo, branch: 'main' }]);
+    assert.equal(status.dirtyFiles, 1);
+  } finally { harness.setHeld(false); }
+  assert.deepEqual(objectFingerprint(repo), before.objects, 'the clean filter must not run during a read');
+  assert.equal(sha256(indexFile), before.index);
+});
+
+/** A filter or merge-driver command that leaves `marker` behind when Git runs it; no shell syntax. */
+function recordingFilter(marker) {
+  return 'git config --file "' + marker.split(path.sep).join('/') + '" probe.ran true';
+}
+
+test('a populated submodule with its own filter makes the dirty state unknown', { timeout: 30_000 }, async context => {
+  const harness = await hostHarness(context, 'cindy-git-submodule-');
+  const repo = path.join(harness.root, 'repo');
+  fs.mkdirSync(repo);
+  const git = gitIn(repo);
+  git('init', '-b', 'main');
+  git('config', 'user.email', 'fixture@example.invalid');
+  git('config', 'user.name', 'Fixture');
+  fs.writeFileSync(path.join(repo, 'README.md'), 'fixture\n');
+  git('add', 'README.md');
+  git('commit', '-m', 'initial');
+  const sub = path.join(repo, 'sub');
+  fs.mkdirSync(sub);
+  const subGit = gitIn(sub);
+  subGit('init', '-b', 'main');
+  subGit('config', 'user.email', 'fixture@example.invalid');
+  subGit('config', 'user.name', 'Fixture');
+  fs.writeFileSync(path.join(sub, '.gitattributes'), '*.bin filter=subonly\n');
+  const tracked = path.join(sub, 'data.bin');
+  fs.writeFileSync(tracked, 'one\n');
+  subGit('add', '.gitattributes', 'data.bin');
+  subGit('commit', '-m', 'sub');
+  git('-c', 'advice.addEmbeddedRepo=false', 'add', 'sub');
+  git('commit', '-m', 'add submodule');
+  // Only the submodule knows this driver, so the parent cannot list or override it.
+  const marker = path.join(sub, '.git', 'filter-ran');
+  subGit('config', 'filter.subonly.clean', recordingFilter(marker));
+  harness.insertSession('session-a', repo);
+  fs.writeFileSync(tracked, 'two\n');
+  fs.utimesSync(tracked, new Date(2_000_000_000), new Date(2_000_000_000));
+
+  harness.setHeld(true);
+  let status;
+  try {
+    status = await harness.invoke('worktree:branch-sync-status', [{ baseRepo: repo, branch: 'main' }]);
+  } finally { harness.setHeld(false); }
+  assert.equal(fs.existsSync(marker), false, 'the submodule filter must not run during a read');
+  assert.equal(status.divergedConflict, true, 'a skipped submodule is unknown, not clean');
+});
+
+test('a renormalizing diverged preflight never runs filter prog
```

#### Recent Merged Pull Requests:
- **PR #15948** (2026-12-06): chore(terminology): 统一全仓称谓规范，移除主仆用语并增加 CI 门禁 (@zqchris)
- **PR #15944** (2026-12-06): fix(desktop): 禁用主进程 undici v8 的 HTTP/2 协商，避免 node:http2 原生 OOM 崩溃 (@zqchris)
- **PR #15940** (2026-12-06): fix(worktree): Host 只读分支状态不再运行 filter 与自定义 merge driver (@xdanger)
- **PR #15938** (2026-12-06): fix(git-context): Host 读取 .git 指针与 commondir 改为有界读取并在出错时拒绝授权 (@xdanger)
- **PR #15937** (2026-12-06): fix(desktop): 其他窗口淘汰草稿缓存时不再清空本窗口未发送的草稿 (@xdanger)
- **PR #15936** (2026-12-06): fix(worktree): GIT_NO_LAZY_FETCH 门槛改为 Git 2.45 (@xdanger)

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

## X. orca): 回复引用了协议里不存在的派发结果值时，收口当场纠正

**RULE**:
When implementing operations in `apps/desktop/src/main/maker-ipc/__tests__/orcaDispatchClaims.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in makecindy/cindy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d748e72c`: orca): 回复引用了协议里不存在的派发结果值时，收口当场纠正. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/main/maker-ipc/__tests__/orcaDispatchClaims.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { afterEach, describe, expect, it, vi } from 'vitest';
import {
  consumeDispatchClaimReminder,
  dispatchFactsForTurn,
  dropLeadDispatchFact,
  findUnbackedDispatchClaim,
  noteLeadDispatchFact,
  resetDispatchClaimState,
  sessionInstanceToken,
  type LeadDispatchFact,
} from '../orcaDispatchClaims';

function fact(overrides: Partial<LeadDispatchFact> = {}): LeadDispatchFact {
  return {
    workerId: 'worker-1',
    workerLabel: 'research',
    dispatchId: 'mq-1',
    turnGeneration: 0,
    delivery: 'queued',
    at: Date.now(),
    ...overrides,
  };
}

afterEach(() => {
  resetDispatchClaimState();
});

describe('host dispatch fact ledger', () => {
  it('keeps a rebuilt instance first dispatch when the turn counter restarts', () => {
    const oldSession = {};
    const newSession = {};

    noteLeadDispatchFact(
      'lead-1',
      fact({
        dispatchId: 'mq-old',
        turnGeneration: 8,
        instanceToken: sessionInstanceToken(oldSession),
      }),
    );
    expect(dispatchFactsForTurn('lead-1', 8)).toHaveLength(1);

    noteLeadDispatchFact(
      'lead-1',
      fact({
        dispatchId: 'mq-new',
        turnGeneration: 1,
        instanceToken: se
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d748e72c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
