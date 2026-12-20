# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: chen9965-shift-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "chen9965-shift-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T18:24:47.148Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-chen9965-shift-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [chen9965-shift-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T18:24:47.148Z`  
> **Learning ID**: `LEARN-EVO-chen9965-shift-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), E (Creative Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from chen9965-shift-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/chen9965-shift-learnings.md`  
> **Source**: github ([https://github.com/chen9965/shift](https://github.com/chen9965/shift))  
> **Source Version**: `775136b4`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T18:24:19.689Z  
> **Learning ID**: `learn-github-chen9965-shift`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): chen9965/shift

> **Canonical Artifact**: `07_PROJECT_LEARNING/chen9965-shift-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/chen9965/shift](https://github.com/chen9965/shift))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T18:24:19.513Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `chen9965/shift`
- **Description**: Open-source coding agent harness. Run competing patches in parallel, design tests independently, and compare diffs in Git worktrees. CLI, MCP server, web and desktop.
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 1387 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `desktop/src/services/viewState.ts`
```
import { ShiftApiError, shiftApi } from '@/services/api';

function isSameSerialized(a: unknown, b: unknown): boolean {
  try {
    return JSON.stringify(a ?? null) === JSON.stringify(b ?? null);
  } catch {
    return a === b;
  }
}

export class ViewStateSyncManager {
  private readonly revisions = new Map<string, number>();
  private readonly confirmedValues = new Map<string, unknown>();
  private readonly dirtyValues = new Map<string, unknown>();
  private readonly timers = new Map<string, ReturnType<typeof setTimeout>>();
  private readonly chains = new Map<string, Promise<void>>();

  hasDirty(key: string): boolean {
    return this.dirtyValues.has(key);
  }

  peekCached<T>(key: string): T | null | undefined {
    if (this.dirtyValues.has(key)) {
      return (this.dirtyValues.get(key) as T | null) ?? null;
    }
    if (this.confirmedValues.has(key)) {
      return (this.confirmedValues.get(key) as T | null) ?? null;
    }
    return undefined;
  }

  async read<T>(key: string): Promise<T | null> {
    if (this.dirtyValues.has(key)) {
      return (this.dirtyValues.get(key) as T | null) ?? null;
    }
    const pendingChain = this.chains.get(key);
    if (pendingChain) {
      await pendingChain.catch(() => {});
      if (this.dirtyValues.has(key)) {
        return (this.dirtyValues.get(key) as T | null) ?? null;
      }
    }

    const record = await shiftApi.getViewState<T>(key);
    if (!this.revisions.has(key) || !this.dirtyValues.has(key)) {
      this.revisions.set(key, record.revision);
      this.confirmedValues.set(key, record.value);
    }
    if (this.dirtyValues.has(key)) {
      return (this.dirtyValues.get(key) as T | null) ?? null;
    }
    return record.value ?? null;
  }

  scheduleWrite<T>(key: string, value: T | null, delayMs = 180): void {
    if (!key) {
      return;
    }
    this.dirtyValues.set(key, value ?? null);
    const existingTimer = this.timers.get(key);
    if (existingTimer !== undefined) {
      clearTimeout(existingTimer);
      this.timers.delete(key);
    }

    if (delayMs <= 0) {
      void this.flushKey(key);
      return;
    }

    const timer = setTimeout(() => {
      this.timers.delete(key);
      void this.flushKey(key);
    }, delayMs);
    this.timers.set(key, timer);
  }

  flushKey(key: string): Promise<void> {
    const existingTimer = this.timers.get(key);
    if (existingTimer !== undefined) {
      clearTimeout(existingTimer);
      this.timers.delete(key);
    }

    if (!this.dirtyValues.has(key)) {
      return this.chains.get(key) ?? Promise.resolve();
    }

    const prev = this.chains.get(key) ?? Promise.resolve();
    const next = prev
      .catch(() => {})
      .then(async () => {
        while (this.dirtyValues.has(key)) {
          const desired = this.dirtyValues.get(key) ?? null;
          this.dirtyValues.delete(key);

          if (
            this.revisions.has(key) &&
            this.confirmedValues.has(key) &&
            isSameSerialized(this.confirmedValues.get(key), desired)
          ) {
            continue;
          }

          let expectedRevision = this.revisions.get(key);
          if (expectedRevision === undefined) {
            const existing = await shiftApi.getViewState(key);
            expectedRevision = existing.revision;
            this.revisions.set(key, existing.revision);
            this.confirmedValues.set(key, existing.value);
            if (isSameSerialized(existing.value, desired)) {
              continue;
            }
          }

          try {
            const saved = await shiftApi.setViewState(key, desired, expectedRevision);
            this.revisions.set(key, saved.revision);
            this.confirmedValues.set(key, saved.value);
          } catch (err) {
            if (
              err instanceof ShiftApiError &&
              (err.status === 409 || err.code === 'view_state_conflict')
            ) {
              // Conflict resolution: fetch latest server revision and keep current user's value
              const latest = await shiftApi.getViewState(key);
              this.revisions.set(key, latest.revision);
              this.confirmedValues.set(key, latest.value);

              const valueToPreserve = this.dirtyValues.has(key)
                ? (this.dirtyValues.get(key) ?? null)
                : desired;
              this.dirtyValues.delete(key);

              if (isSameSerialized(latest.value, valueToPreserve)) {
                continue;
              }
              const resolved = await shiftApi.setViewState(key, valueToPreserve, latest.revision);
              this.revisions.set(key, resolved.revision);
              this.confirmedValues.set(key, resolved.value);
            } else {
              if (!this.dirtyValues.has(key)) {
                this.dirtyValues.set(key, desired);
              }
              break;
            }
          }
        }
      });

    this.chains.set(key, next);
    return next;
  }

  flushAll(): Promise<void> {
    const keys = new Set<string>([...this.timers.keys(), ...this.dirtyValues.keys()]);
    const tasks: Promise<void>[] = [];
    for (const key of keys) {
      tasks.push(this.flushKey(key));
    }
    return Promise.all(tasks).then(() => {});
  }
}

export const viewStateSync = new ViewStateSyncManager();

```

### Core Architecture Module: `desktop/src/utils/diff.ts`
```
export type DiffLineKind = 'file-header' | 'hunk' | 'add' | 'del' | 'context' | 'meta';

export interface ParsedDiffRow {
  id: string;
  filePath: string | null;
  kind: DiffLineKind;
  oldLine: number | null;
  newLine: number | null;
  content: string;
}

const HUNK_HEADER_RE = /^@@\s+-(\d+)(?:,\d+)?\s+\+(\d+)(?:,\d+)?\s+@@(.*)$/;

function normalizeDiffHeaderPath(raw: string): string {
  const cleaned = raw.trim().replace(/^"|"$/g, '');
  if (cleaned === '/dev/null') {
    return cleaned;
  }
  return cleaned.replace(/^[ab]\//, '');
}

export function parseUnifiedPatch(patch: string): ParsedDiffRow[] {
  if (!patch || !patch.trim()) {
    return [];
  }

  const lines = patch.replace(/\r\n/g, '\n').split('\n');
  const rows: ParsedDiffRow[] = [];

  let currentFile: string | null = null;
  let oldLine = 0;
  let newLine = 0;
  let inHunk = false;

  for (let i = 0; i < lines.length; i++) {
    const line = lines[i];

    if (line.startsWith('diff --git ')) {
      inHunk = false;
      const parts = line.slice('diff --git '.length).trim().split(/\s+/);
      const bSide = parts[parts.length - 1] || '';
      currentFile = normalizeDiffHeaderPath(bSide);
      rows.push({
        id: `r-${i}`,
        filePath: currentFile,
        kind: 'file-header',
        oldLine: null,
        newLine: null,
        content: currentFile || line,
      });
      continue;
    }

    if (!inHunk && line.startsWith('+++ ')) {
      const target = normalizeDiffHeaderPath(line.slice(4));
      if (target && target !== '/dev/null') {
        currentFile = target;
        // If no preceding diff --git header created a file-header row, insert one
        const prev = rows[rows.length - 1];
        if (!prev || prev.filePath !== currentFile) {
          rows.push({
            id: `fh-${i}`,
            filePath: currentFile,
            kind: 'file-header',
            oldLine: null,
            newLine: null,
            content: currentFile,
          });
        }
      }
      continue;
    }

    if (!inHunk && (line.startsWith('--- ') || line.startsWith('index ') || line.startsWith('new file') || line.startsWith('deleted file'))) {
      continue;
    }

    const hunkMatch = line.match(HUNK_HEADER_RE);
    if (hunkMatch) {
      inHunk = true;
      oldLine = Number.parseInt(hunkMatch[1], 10) || 1;
      newLine = Number.parseInt(hunkMatch[2], 10) || 1;
      rows.push({
        id: `r-${i}`,
        filePath: currentFile,
        kind: 'hunk',
        oldLine: null,
        newLine: null,
        content: line,
      });
      continue;
    }

    if (inHunk) {
      if (line.startsWith('+')) {
        rows.push({
          id: `r-${i}`,
          filePath: currentFile,
          kind: 'add',
          oldLine: null,
          newLine: newLine++,
          content: line.slice(1),
        });
        continue;
      }
      if (line.startsWith('-')) {
        rows.push({
          id: `r-${i}`,
          filePath: currentFile,
          kind: 'del',
          oldLine: oldLine++,
          newLine: null,
          content: line.slice(1),
        });
        continue;
      }
      if (line.startsWith(' ')) {
        rows.push({
          id: `r-${i}`,
          filePath: currentFile,
          kind: 'context',
          oldLine: oldLine++,
          newLine: newLine++,
          content: line.slice(1),
        });
        continue;
      }
      if (line.startsWith('\\')) {
        rows.push({
          id: `r-${i}`,
          filePath: currentFile,
          kind: 'meta',
          oldLine: null,
          newLine: null,
          content: line,
        });
        continue;
      }
    }

    if (line.trim().length > 0) {
      rows.push({
        id: `r-${i}`,
        filePath: currentFile,
        kind: 'meta',
        oldLine: null,
        newLine: null,
        content: line,
      });
    }
  }

  return rows;
}

export function getDiffStatusBadge(status: string): {
  code: string;
  label: string;
  tone: 'add' | 'del' | 'mod';
} {
  const upper = (status || '').trim().toUpperCase();
  if (upper.startsWith('A') || upper === '??' || upper === 'UNTRACKED' || upper === 'ADDED') {
    return { code: 'A', label: '新增', tone: 'add' };
  }
  if (upper.startsWith('D') || upper === 'DELETED') {
    return { code: 'D', label: '删除', tone: 'del' };
  }
  if (upper.startsWith('R')) {
    return { code: 'R', label: '重命名', tone: 'mod' };
  }
  return { code: upper.slice(0, 1) || 'M', label: '修改', tone: 'mod' };
}

```

### Core Architecture Module: `desktop/src/utils/fileReferences.ts`
```
import type { InjectionKey } from 'vue';
export interface FileLink {
  reference: string;
  path: string;
  produced: boolean;
  receipt?: number | null;
}
export interface FileLinks {
  find: (text: string) => FileLink | undefined;
  open: (file: FileLink, line?: number) => void;
}
export const fileLinks: InjectionKey<FileLinks> = Symbol('fileLinks');
export function fileDestination(raw: string) {
  let value = raw.replace(/^<(.+)>$/, '$1');
  if (
    (/^[a-z][a-z\d+.-]*:/i.test(value) && !/^[a-z]:[\\/]/i.test(value)) ||
    /^(?:[\\/]{2}|#)|[?\n\r]/.test(value)
  )
    return null;
  const loc = value.match(/(?::(\d+)(?::\d+|[-–]\d+)?|#L(\d+)(?:-L?\d+)?)$/i);
  if (loc) value = value.slice(0, loc.index);
  try {
    value = decodeURIComponent(value);
  } catch {
    return null;
  }
  if (/^\/[a-z]:[\\/]/i.test(value)) value = value.slice(1);
  if (!value || /[\x00-\x1f]/.test(value)) return null;
  return { path: value, line: loc ? Number(loc[1] ?? loc[2]) : undefined };
}
export const barePath =
  /(?:[a-z]:[\\/]|\.{1,2}[\\/])?(?:[\p{L}\p{N}_@.-]+[\\/])*[\p{L}\p{N}_@-][\p{L}\p{N}_.@-]*\.[a-z\d]{1,12}(?::\d+(?:[-–:]\d+)?|#L\d+(?:-L?\d+)?)?(?![a-z\d])/giu;

```

### Core Architecture Module: `desktop/src/utils/format.ts`
```
import type {
  ActivityNodeStatus,
  ApiConnectionKind,
  Connection,
  ConnectionCatalogReadiness,
  ConnectionKind,
  ConnectionModelsCatalog,
  ConnectionReadiness,
  ConnectionSetupState,
  MessageIntent,
  SessionGoalStatus,
  SessionMode,
  SessionStatus,
  TeamStatus,
} from '@/types/protocol';
import { bi } from '@/i18n';

export type StatusTone = 'run' | 'wait' | 'block' | 'done' | 'fail' | 'neutral';

export function getPathBasename(rawPath: string | null | undefined): string {
  if (!rawPath) {
    return '';
  }
  const trimmed = rawPath.replace(/[\\/]+$/, '');
  if (!trimmed) {
    return rawPath;
  }
  const parts = trimmed.split(/[\\/]/);
  return parts[parts.length - 1] || trimmed;
}

export function formatCompactPath(rawPath: string | null | undefined, maxLen = 42): string {
  if (!rawPath) {
    return '';
  }
  if (rawPath.length <= maxLen) {
    return rawPath;
  }
  const normalized = rawPath.replace(/\\/g, '/');
  const segments = normalized.split('/').filter(Boolean);
  if (segments.length <= 2) {
    return `…${rawPath.slice(-(maxLen - 1))}`;
  }
  const tail = segments.slice(-2).join('/');
  const head = segments[0];
  return `${head}/…/${tail}`;
}

export function formatRelativeTime(timestampMs: number | null | undefined): string {
  if (typeof timestampMs !== 'number' || !Number.isFinite(timestampMs) || timestampMs <= 0) {
    return '';
  }
  const now = Date.now();
  const diffSec = Math.max(0, Math.floor((now - timestampMs) / 1000));

  if (diffSec < 45) {
    return bi('刚刚', 'Just now');
  }
  const diffMin = Math.floor(diffSec / 60);
  if (diffMin < 60) {
    return bi(`${diffMin} 分钟前`, `${diffMin}m ago`);
  }
  const date = new Date(timestampMs);
  const nowDate = new Date(now);
  const sameDay =
    date.getFullYear() === nowDate.getFullYear() &&
    date.getMonth() === nowDate.getMonth() &&
    date.getDate() === nowDate.getDate();

  const hh = String(date.getHours()).padStart(2, '0');
  const mm = String(date.getMinutes()).padStart(2, '0');
  if (sameDay) {
    return `${hh}:${mm}`;
  }
  if (date.getFullYear() === nowDate.getFullYear()) {
    return `${date.getMonth() + 1}/${date.getDate()}`;
  }
  return `${date.getFullYear()}/${date.getMonth() + 1}/${date.getDate()}`;
}

export function formatClockTime(timestampMs: number | null | undefined): string {
  if (typeof timestampMs !== 'number' || !Number.isFinite(timestampMs) || timestampMs <= 0) {
    return '';
  }
  const d = new Date(timestampMs);
  const hh = String(d.getHours()).padStart(2, '0');
  const mm = String(d.getMinutes()).padStart(2, '0');
  const ss = String(d.getSeconds()).padStart(2, '0');
  return `${hh}:${mm}:${ss}`;
}

export function formatDurationMs(ms: number | null | undefined): string | null {
  if (typeof ms !== 'number' || !Number.isFinite(ms) || ms < 0) {
    return null;
  }
  if (ms < 1000) {
    return `${Math.max(1, Math.round(ms))}ms`;
  }
  const sec = ms / 1000;
  if (sec < 60) {
    return `${sec.toFixed(sec < 10 ? 1 : 0)}s`;
  }
  const min = Math.floor(sec / 60);
  const rem = Math.round(sec % 60);
  return `${min}m ${rem}s`;
}

export function formatTokenCount(count: number | null | undefined): string | null {
  if (typeof count !== 'number' || !Number.isFinite(count) || count < 0) {
    return null;
  }
  if (count < 1000) {
    return String(Math.round(count));
  }
  if (count < 1_000_000) {
    const val = count / 1000;
    return `${val >= 100 ? Math.round(val) : val.toFixed(1).replace(/\.0$/, '')}k`;
  }
  const val = count / 1_000_000;
  return `${val.toFixed(2).replace(/\.?0+$/, '')}M`;
}

export function formatTokenRate(rate: number | null | undefined): string | null {
  if (typeof rate !== 'number' || !Number.isFinite(rate) || rate <= 0) {
    return null;
  }
  return `${rate >= 100 ? Math.round(rate) : rate.toFixed(1)} tok/s`;
}

export function isEstimatedRateSource(source: string | null | undefined): boolean {
  if (!source) {
    return false;
  }
  return /estimat|approx|heuristic|derived|elapsed|wall|client|估算|推算|约/i.test(source);
}

export function formatUsageSourceLabel(source: string | null | undefined): string {
  if (!source) {
    return '';
  }
  if (isEstimatedRateSource(source)) {
    return source.includes('估算') ? source : `估算 (${source})`;
  }
  return source;
}

export function formatRateDisplay(
  rate: number | null | undefined,
  source?: string | null,
): string | null {
  const base = formatTokenRate(rate);
  if (!base) {
    return null;
  }
  if (isEstimatedRateSource(source)) {
    return `≈ ${base}`;
  }
  return base;
}

export function formatRateTooltip(source?: string | null): string {
  if (!source) {
    return '生成速率';
  }
  if (isEstimatedRateSource(source)) {
    return '生成速率（按响应耗时估算）';
  }
  return `生成速率（${source}）`;
}

export function formatToolDisplayName(name: string | null | undefined): string {
  const raw = (name ?? '').trim();
  if (!raw) {
    return bi('工具调用', 'Tool call');
  }
  const key = raw.toLowerCase();
  const map: Record<string, [string, string]> = {
    run_command: ['运行命令', 'Run command'],
    execute_command: ['运行命令', 'Run command'],
    bash: ['运行命令', 'Run shell'],
    shell: ['运行命令', 'Run shell'],
    read_file: ['读取文件', 'Read file'],
    view_file: ['查看文件', 'View file'],
    write_file: ['写入文件', 'Write file'],
    edit_file: ['编辑文件', 'Edit file'],
    apply_patch: ['应用补丁', 'Apply patch'],
    delete_file: ['删除文件', 'Delete file'],
    list_dir: ['列出目录', 'List directory'],
    list_files: ['列出文件', 'List files'],
    find_files: ['查找文件', 'Find files'],
    search_files: ['搜索代码', 'Search code'],
    grep_search: ['搜索代码', 'Search code'],
    glob: ['匹配文件', 'Match files'],
    web_search: ['网页搜索', 'Web search'],
    fetch_url: ['获取网页', 'Fetch URL'],
    delegate_tasks: ['并行分工', 'Delegate tasks'],
    spawn_agent: ['启动子代理', 'Spawn agent'],
    update_plan: ['更新计划', 'Update plan'],
  };
  const pair = map[key];
  return pair ? bi(pair[0], pair[1]) : raw;
}

export function isLiveActivityStatus(status: SessionStatus | ActivityNodeStatus): boolean {
  return (
    status === 'running' ||
    status === 'awaiting_approval' ||
    status === 'pendingInit' ||
    status === 'pending_init'
  );
}

export function getSessionStatusMeta(
  status: SessionStatus | ActivityNodeStatus | null | undefined,
): { label: string; tone: StatusTone } {
  if (!status || status === 'unknown') {
    return { label: '', tone: 'neutral' };
  }
  switch (status) {
    case 'running':
      return { label: bi('运行中', 'Running'), tone: 'run' };
    case 'awaiting_approval':
      return { label: bi('等待审批', 'Approval'), tone: 'wait' };
    case 'pendingInit':
    case 'pending_init':
      return { label: bi('初始化中', 'Starting'), tone: 'wait' };
    case 'completed':
      return { label: bi('已完成', 'Done'), tone: 'done' };
    case 'failed':
      return { label: bi('失败', 'Failed'), tone: 'fail' };
    case 'errored':
      return { label: bi('出错', 'Error'), tone: 'fail' };
    case 'interrupted':
      return { label: bi('已中断', 'Interrupted'), tone: 'block' };
    case 'cancelled':
      return { label: bi('已取消', 'Stopped'), tone: 'neutral' };
    case 'shutdown':
      return { label: bi('已关闭', 'Closed'), tone: 'neutral' };
    case 'notFound':
    case 'not_found':
      return { label: bi('未找到', 'Not found'), tone: 'neutral' };
    case 'idle':
      return { label: bi('就绪', 'Ready'), tone: 'neutral' };
    default:
      return { label: String(status), tone: 'neutral' };
  }
}

export function getModeMeta(mode: SessionMode): {
  label: string;
  shortLabel: string;
  description: string;
} {
  switch (mode) {
    case 'plan':
      return {
        label: bi('只读规划', 'Plan only'),
        shortLabel: bi('规划', 'Plan'),
        description: bi('仅分析与制定步骤，不修改文件', 'Analyze and plan without editing files'),
      };
    case 'isolated':
      return {
        label: bi('隔离工作树', 'Isolated Worktree'),
        shortLabel: bi('隔离', 'Worktree'),
        description: bi('在独立 Git 工作树中改动，审阅后再应用（需干净 Git 仓库）', 'Edit in an isolated Git worktree and review diff before applying'),
      };
    case 'ask':
    default:
      return {
        label: bi('标准执行', 'Standard'),
        shortLabel: bi('执行', 'Run'),
        description: bi('直接对话并按权限执行工具与修改', 'Chat and run tools according to approval policy'),
      };
  }
}

export function isApiConnectionKind(kind: ConnectionKind | null | undefined): kind is ApiConnectionKind {
  return (
    kind === 'openai-compatible' ||
    kind === 'openai-responses' ||
    kind === 'anthropic-messages' ||
    kind === 'google-generative'
  );
}

export function isRoutingGroupKind(kind: ConnectionKind | null | undefined): boolean {
  return kind === 'routing-group';
}

export function normalizeModelId(raw: string | null | undefined): string | null {
  if (typeof raw !== 'string') {
    return null;
  }
  const trimmed = raw.trim();
  if (!trimmed || trimmed.length > 160 || /[\x00-\x1f\x7f]/.test(trimmed)) {
    return null;
  }
  return trimmed;
}

export function isValidCustomModelId(raw: string | null | undefined): boolean {
  return normalizeModelId(raw) !== null;
}

export function canConnectionUseCustomModel(
  conn: Pick<Connection, 'kind'> | null | undefined,
  catalog?: Pick<ConnectionModelsCatalog, 'allowCustomModel'> | null,
): boolean {
  if (
    !conn ||
    conn.kind === 'antigravity' ||
    conn.kind === 'opencode' ||
    conn.kind === 'external' ||
    conn.kind === 'routing-group'
  ) {
    return false;
  }
  if (catalog) {
    return Boolean(catalog.allowCustomModel);
  }
  return true;
}

export function getApprovalPolicyLabel(policy: string | null | undefined): string {
  switch (policy) {
    case 'auto-edit':
      return bi('自动编辑', 'Auto-edit');
    case 'auto':
      return bi('全自动', 'Full Auto');
    default:
      return bi('逐项确认', 'Ask');
  }
}

export function formatRuleShortLabel(pattern: string): string {
  const trimmed = String(pattern || '').trim();
  const match = /^[a-z_*][a-z0-9_*-]*\((.+)\)$/i.exec(tr
```

### Core Architecture Module: `desktop/src/utils/markdown.ts`
```
export type InlineSpan =
  | { type: 'text'; text: string }
  | { type: 'code'; text: string }
  | { type: 'strong'; children: InlineSpan[] }
  | { type: 'em'; children: InlineSpan[] }
  | { type: 'link'; children: InlineSpan[]; href: string };

export type MarkdownNode =
  | { type: 'paragraph'; spans: InlineSpan[] }
  | { type: 'heading'; level: 1 | 2 | 3 | 4; spans: InlineSpan[] }
  | { type: 'code'; language: string; code: string; closed: boolean }
  | { type: 'blockquote'; lines: InlineSpan[][] }
  | { type: 'list'; ordered: boolean; start: number; items: InlineSpan[][] }
  | { type: 'table'; headers: InlineSpan[][]; rows: InlineSpan[][][] }
  | { type: 'hr' };

const INLINE_TOKEN_RE =
  /(`[^`\n]+`)|(\*\*(?!\s)(?:(?!\*\*)[^\n])+?\*\*)|(__[^\n]+?__)|(\*(?!\s)(?:(?!\*)[^\n])+?\*)|(\[([^\]\n]+)\]\((<[^>\n]+>|(?:[^()\n]|\([^()\n]*\))+)\))/g;

export function parseInline(input: string, depth = 0): InlineSpan[] {
  if (!input) {
    return [];
  }
  if (depth > 6) {
    return [{ type: 'text', text: input }];
  }
  const spans: InlineSpan[] = [];
  let lastIndex = 0;

  for (const match of input.matchAll(INLINE_TOKEN_RE)) {
    const idx = match.index ?? 0;
    if (idx > lastIndex) {
      spans.push({ type: 'text', text: input.slice(lastIndex, idx) });
    }
    const full = match[0];
    if (match[1]) {
      spans.push({ type: 'code', text: full.slice(1, -1) });
    } else if (match[2] || match[3]) {
      spans.push({ type: 'strong', children: parseInline(full.slice(2, -2), depth + 1) });
    } else if (match[4]) {
      spans.push({ type: 'em', children: parseInline(full.slice(1, -1), depth + 1) });
    } else if (match[5] && match[6] && match[7]) {
      spans.push({
        type: 'link',
        children: parseInline(match[6], depth + 1),
        href: match[7].trim().replace(/^<(.+)>$/,'$1'),
      });
    } else {
      spans.push({ type: 'text', text: full });
    }
    lastIndex = idx + full.length;
  }

  if (lastIndex < input.length) {
    spans.push({ type: 'text', text: input.slice(lastIndex) });
  }
  return spans;
}

function isTableDivider(line: string): boolean {
  const trimmed = line.trim();
  if (!trimmed.includes('|')) {
    return false;
  }
  const cells = trimmed
    .replace(/^\|/, '')
    .replace(/\|$/, '')
    .split('|')
    .map((c) => c.trim());
  return cells.length >= 2 && cells.every((c) => /^:?-{3,}:?$/.test(c));
}

function splitTableCells(line: string): InlineSpan[][] {
  return line
    .trim()
    .replace(/^\|/, '')
    .replace(/\|$/, '')
    .split('|')
    .map((cell) => parseInline(cell.trim()));
}

export function parseMarkdownBlocks(raw: string): MarkdownNode[] {
  if (!raw) {
    return [];
  }

  const lines = raw.replace(/\r\n/g, '\n').split('\n');
  const nodes: MarkdownNode[] = [];
  let i = 0;

  while (i < lines.length) {
    const line = lines[i];
    const trimmed = line.trim();

    if (!trimmed) {
      i += 1;
      continue;
    }

    // Fenced code block (``` or ~~~)
    const fenceMatch = line.match(/^\s*(`{3,}|~{3,})\s*([^\s`~]*)\s*$/);
    if (fenceMatch) {
      const fence = fenceMatch[1];
      const language = fenceMatch[2] || '';
      const codeLines: string[] = [];
      let closed = false;
      i += 1;
      while (i < lines.length) {
        const candidate = lines[i];
        if (candidate.trim().startsWith(fence) && candidate.trim().slice(fence.length).trim() === '') {
          closed = true;
          i += 1;
          break;
        }
        codeLines.push(candidate);
        i += 1;
      }
      nodes.push({
        type: 'code',
        language,
        code: codeLines.join('\n'),
        closed,
      });
      continue;
    }

    // Horizontal rule
    if (/^(\*{3,}|-{3,}|_{3,})$/.test(trimmed)) {
      nodes.push({ type: 'hr' });
      i += 1;
      continue;
    }

    // Heading (# .. ####)
    const headingMatch = line.match(/^\s*(#{1,6})\s+(.+?)\s*$/);
    if (headingMatch) {
      const rawLevel = headingMatch[1].length;
      const level = (Math.min(4, Math.max(1, rawLevel)) as 1 | 2 | 3 | 4);
      nodes.push({
        type: 'heading',
        level,
        spans: parseInline(headingMatch[2]),
      });
      i += 1;
      continue;
    }

    // GFM Table
    if (line.includes('|') && i + 1 < lines.length && isTableDivider(lines[i + 1])) {
      const headers = splitTableCells(line);
      const rows: InlineSpan[][][] = [];
      i += 2;
      while (i < lines.length && lines[i].trim() && lines[i].includes('|')) {
        rows.push(splitTableCells(lines[i]));
        i += 1;
      }
      nodes.push({ type: 'table', headers, rows });
      continue;
    }

    // Blockquote
    if (/^\s*>\s?/.test(line)) {
      const quoteLines: InlineSpan[][] = [];
      while (i < lines.length && /^\s*>\s?/.test(lines[i])) {
        quoteLines.push(parseInline(lines[i].replace(/^\s*>\s?/, '')));
        i += 1;
      }
      nodes.push({ type: 'blockquote', lines: quoteLines });
      continue;
    }

    // Unordered list
    if (/^\s*[-*+]\s+/.test(line)) {
      const items: InlineSpan[][] = [];
      while (i < lines.length && /^\s*[-*+]\s+/.test(lines[i])) {
        items.push(parseInline(lines[i].replace(/^\s*[-*+]\s+/, '')));
        i += 1;
      }
      nodes.push({ type: 'list', ordered: false, start: 1, items });
      continue;
    }

    // Ordered list
    const olMatch = line.match(/^\s*(\d+)[.)]\s+(.+)$/);
    if (olMatch) {
      const start = Number.parseInt(olMatch[1], 10) || 1;
      const items: InlineSpan[][] = [];
      while (i < lines.length) {
        const m = lines[i].match(/^\s*\d+[.)]\s+(.+)$/);
        if (!m) {
          break;
        }
        items.push(parseInline(m[1]));
        i += 1;
      }
      nodes.push({ type: 'list', ordered: true, start, items });
      continue;
    }

    // Paragraph (join contiguous plain lines)
    const paraLines: string[] = [line];
    i += 1;
    while (i < lines.length) {
      const next = lines[i];
      const nextTrim = next.trim();
      if (
        !nextTrim ||
        /^\s*(`{3,}|~{3,})/.test(next) ||
        /^\s*#{1,6}\s+/.test(next) ||
        /^\s*>\s?/.test(next) ||
        /^\s*[-*+]\s+/.test(next) ||
        /^\s*\d+[.)]\s+/.test(next) ||
        /^(\*{3,}|-{3,}|_{3,})$/.test(nextTrim) ||
        (next.includes('|') && i + 1 < lines.length && isTableDivider(lines[i + 1]))
      ) {
        break;
      }
      paraLines.push(next);
      i += 1;
    }
    nodes.push({
      type: 'paragraph',
      spans: parseInline(paraLines.join('\n')),
    });
  }

  return nodes;
}

```

### Core Architecture Module: `desktop/src/utils/preview.ts`
```
import { requestApi } from '@/services/api';
export type PreviewTarget =
  | { sessionId: string; seq: number; path?: string }
  | {sessionId:string; turnId:string; anchor:number; path:string; line?:number}
  | { sessionId: string; baseline: string; path: string }
  | { title: string; text: string; language: string };

export function previewKind(language: string) {
  const type = language.split(/[.\\/]/).at(-1)?.toLowerCase();
  if (type === 'html' || type === 'htm' || type === 'svg') return 'visual';
  if (type === 'md' || type === 'markdown' || type === 'mdown') return 'markdown';
  if (type === 'json') return 'json';
  return 'source';
}

export const isVisualFile = (path?:string) => !!path && (previewKind(path)==='visual' || /\.(png|jpe?g|gif|webp)$/i.test(path));
export interface PreviewContent {title:string; text:string; language:string; image?:string}
export async function readPreview(target:PreviewTarget, signal:AbortSignal):Promise<PreviewContent> {
  if ('text' in target) return target;
  const action = 'seq' in target ? 'artifacts/' + target.seq + '/preview'
    : 'turnId' in target ? 'file-references/open' : 'changes/preview?' + new URLSearchParams({path:target.path,baseline:target.baseline});
  const file = await requestApi<{path:string;text?:string;image?:string}>('/api/sessions/' + encodeURIComponent(target.sessionId) + '/' + action,
    {signal,...('turnId' in target ? {method:'POST',body:JSON.stringify({path:target.path,turnId:target.turnId,seq:target.anchor,preview:true})} : {})});
  return { title:file.path, language:file.path, text:file.text ?? '', image:file.image };
}

```

### Core Architecture Module: `desktop/src/utils/verdict-export.ts`
```
import { createAvatar } from '@dicebear/core';
import * as pixelArt from '@dicebear/pixel-art';
import type { VerdictData } from '../../../src/shared/verdict';
import { bi, getPresetBadge } from '@/i18n';

export interface VerdictCardExportMeta {
  goal: string;
  modelLabel?: string;
  costLabel?: string;
  tokensLabel?: string;
  agentCount?: number;
}

function toneColors(tone: VerdictData['tone']) {
  if (tone === 'pass') {
    return {
      main: '#34D399',
      soft: 'rgba(52, 211, 153, 0.16)',
      border: 'rgba(52, 211, 153, 0.45)',
    };
  }
  if (tone === 'fail') {
    return {
      main: '#F87171',
      soft: 'rgba(248, 113, 113, 0.16)',
      border: 'rgba(248, 113, 113, 0.45)',
    };
  }
  return {
    main: '#F59E0B',
    soft: 'rgba(245, 158, 11, 0.16)',
    border: 'rgba(245, 158, 11, 0.48)',
  };
}

function drawRoundedRect(
  ctx: CanvasRenderingContext2D,
  x: number,
  y: number,
  w: number,
  h: number,
  r: number,
): void {
  const radius = Math.min(r, w / 2, h / 2);
  ctx.beginPath();
  ctx.moveTo(x + radius, y);
  ctx.arcTo(x + w, y, x + w, y + h, radius);
  ctx.arcTo(x + w, y + h, x, y + h, radius);
  ctx.arcTo(x, y + h, x, y, radius);
  ctx.arcTo(x, y, x + w, y, radius);
  ctx.closePath();
}

function wrapCanvasText(
  ctx: CanvasRenderingContext2D,
  text: string,
  maxWidth: number,
  maxLines: number,
): string[] {
  const clean = text.replace(/\s+/g, ' ').trim();
  if (!clean) return [];
  const lines: string[] = [];
  let current = '';

  const chars = Array.from(clean);
  for (let i = 0; i < chars.length; i++) {
    const ch = chars[i]!;
    const test = current + ch;
    if (ctx.measureText(test).width <= maxWidth) {
      current = test;
      continue;
    }

    // Try backtracking to a whitespace boundary for Latin prose
    const lastSpace = current.lastIndexOf(' ');
    if (lastSpace > current.length * 0.45 && /[a-zA-Z0-9]/.test(ch)) {
      lines.push(current.slice(0, lastSpace).trimEnd());
      current = current.slice(lastSpace + 1) + ch;
    } else {
      lines.push(current.trimEnd());
      current = ch === ' ' ? '' : ch;
    }

    if (lines.length >= maxLines) {
      let last = lines[maxLines - 1] ?? '';
      while (last.length > 1 && ctx.measureText(`${last}…`).width > maxWidth) {
        last = last.slice(0, -1);
      }
      lines[maxLines - 1] = `${last.trimEnd()}…`;
      return lines;
    }
  }

  if (current.trim()) {
    lines.push(current.trim());
  }
  return lines.slice(0, maxLines);
}

function loadImage(src: string): Promise<HTMLImageElement | null> {
  return new Promise((resolve) => {
    const img = new Image();
    img.onload = () => resolve(img);
    img.onerror = () => resolve(null);
    img.src = src;
  });
}

export async function renderVerdictCardPng(
  verdict: VerdictData,
  meta: VerdictCardExportMeta,
): Promise<Blob> {
  const W = 1200;
  const PAD = 48;
  const INNER = W - PAD * 2;
  const DPR = 2;

  const palette = toneColors(verdict.tone);
  const presetInfo = getPresetBadge(verdict.preset === 'default' ? null : verdict.preset);
  const fontSans =
    '"Segoe UI", "PingFang SC", "Microsoft YaHei", -apple-system, BlinkMacSystemFont, sans-serif';
  const fontMono = '"Cascadia Code", "JetBrains Mono", Consolas, monospace';

  // Load pixel avatars in parallel
  const critics = verdict.critics.slice(0, 3);
  const avatarImages = await Promise.all(
    critics.map((c) => {
      const uri = createAvatar(pixelArt, { seed: c.avatarSeed, size: 96 }).toDataUri();
      return loadImage(uri);
    }),
  );

  // Measure dynamic layout height using a scratch context
  const measureCanvas = document.createElement('canvas');
  const mctx = measureCanvas.getContext('2d')!;

  mctx.font = `700 32px ${fontSans}`;
  const headlineLines = wrapCanvasText(mctx, verdict.headline, INNER - 230, 2);

  mctx.font = `400 18px ${fontSans}`;
  const summaryLines = wrapCanvasText(mctx, verdict.summary, INNER - 230, 3);

  mctx.font = `400 16px ${fontSans}`;
  const findingWrapped = verdict.findings.slice(0, 4).map((f) => wrapCanvasText(mctx, f, INNER - 72, 2));

  const criticCardGap = 18;
  const criticCardW = critics.length > 0 ? (INNER - criticCardGap * (critics.length - 1)) / critics.length : INNER;
  mctx.font = `400 15.5px ${fontSans}`;
  const criticQuotes = critics.map((c) => wrapCanvasText(mctx, `“${c.quote}”`, criticCardW - 36, 4));
  const maxQuoteLines = Math.max(2, ...criticQuotes.map((q) => q.length));
  const criticCardH = 126 + maxQuoteLines * 24;

  const headerH = 56;
  const heroH = Math.max(152, 66 + headlineLines.length * 42 + summaryLines.length * 26);
  const findingsBodyH =
    findingWrapped.length > 0
      ? 54 + findingWrapped.reduce((sum, lines) => sum + lines.length * 24 + 14, 0)
      : 0;
  const footerH = 62;

  const totalH =
    PAD +
    headerH +
    20 +
    heroH +
    24 +
    (critics.length > 0 ? criticCardH + 24 : 0) +
    (findingsBodyH > 0 ? findingsBodyH + 24 : 0) +
    footerH +
    PAD;

  const canvas = document.createElement('canvas');
  canvas.width = W * DPR;
  canvas.height = totalH * DPR;
  const ctx = canvas.getContext('2d')!;
  ctx.scale(DPR, DPR);

  // 1. Sanctuary Dark Background (#0A0F15) + Blueprint Grid + Subtle Radial Glow
  ctx.fillStyle = '#0A0F15';
  ctx.fillRect(0, 0, W, totalH);

  const glow = ctx.createRadialGradient(W * 0.5, 0, 20, W * 0.5, 0, 640);
  glow.addColorStop(0, 'rgba(56, 189, 248, 0.14)');
  glow.addColorStop(1, 'rgba(10, 15, 21, 0)');
  ctx.fillStyle = glow;
  ctx.fillRect(0, 0, W, 420);

  ctx.strokeStyle = 'rgba(56, 189, 248, 0.05)';
  ctx.lineWidth = 1;
  for (let gx = 0; gx < W; gx += 32) {
    ctx.beginPath();
    ctx.moveTo(gx, 0);
    ctx.lineTo(gx, totalH);
    ctx.stroke();
  }
  for (let gy = 0; gy < totalH; gy += 32) {
    ctx.beginPath();
    ctx.moveTo(0, gy);
    ctx.lineTo(W, gy);
    ctx.stroke();
  }

  // Outer card frame border + top color bar
  drawRoundedRect(ctx, 18, 18, W - 36, totalH - 36, 20);
  ctx.strokeStyle = 'rgba(56, 189, 248, 0.24)';
  ctx.lineWidth = 1.5;
  ctx.stroke();

  const topBar = ctx.createLinearGradient(PAD, 0, W - PAD, 0);
  topBar.addColorStop(0, '#38BDF8');
  topBar.addColorStop(0.5, palette.main);
  topBar.addColorStop(1, '#34D399');
  ctx.fillStyle = topBar;
  drawRoundedRect(ctx, PAD, 18, INNER, 4, 2);
  ctx.fill();

  let y = PAD;

  // 2. Top Brand & Receipt Header
  ctx.fillStyle = '#38BDF8';
  ctx.font = `700 15px ${fontMono}`;
  ctx.fillText('SHIFT // PIXEL AI DREAM TEAM', PAD, y + 20);

  const tagText = presetInfo ? presetInfo.label.toUpperCase() : 'AI VERDICT CARD';
  ctx.font = `700 13px ${fontSans}`;
  const tagW = ctx.measureText(tagText).width + 24;
  drawRoundedRect(ctx, PAD + 286, y + 3, tagW, 24, 12);
  ctx.fillStyle = palette.soft;
  ctx.fill();
  ctx.strokeStyle = palette.border;
  ctx.lineWidth = 1;
  ctx.stroke();
  ctx.fillStyle = palette.main;
  ctx.fillText(tagText, PAD + 298, y + 20);

  // Right telemetry pills
  const rightMeta = [meta.modelLabel, meta.tokensLabel, meta.costLabel].filter(Boolean).join('  ·  ');
  if (rightMeta) {
    ctx.font = `600 13px ${fontMono}`;
    const mw = ctx.measureText(rightMeta).width;
    ctx.fillStyle = '#94A3B8';
    ctx.fillText(rightMeta, W - PAD - mw, y + 20);
  }

  // Goal subtitle line
  ctx.font = `400 14px ${fontSans}`;
  ctx.fillStyle = '#64748B';
  const goalLine = wrapCanvasText(ctx, `${bi('评审目标', 'Target')}: ${meta.goal}`, INNER, 1)[0] ?? '';
  ctx.fillText(goalLine, PAD, y + 46);

  y += headerH + 20;

  // 3. Hero Verdict Box
  drawRoundedRect(ctx, PAD, y, INNER, heroH, 16);
  ctx.fillStyle = 'rgba(16, 24, 35, 0.94)';
  ctx.fill();
  ctx.strokeStyle = palette.border;
  ctx.lineWidth = 1.5;
  ctx.stroke();

  // Verdict Stamp Pill
  const stampText = verdict.verdict.toUpperCase();
  ctx.font = `800 15px ${fontMono}`;
  const stampW = ctx.measureText(stampText).width + 28;
  drawRoundedRect(ctx, PAD + 24, y + 22, stampW, 30, 8);
  ctx.fillStyle = palette.soft;
  ctx.fill();
  ctx.strokeStyle = palette.main;
  ctx.lineWidth = 1.5;
  ctx.stroke();
  ctx.fillStyle = palette.main;
  ctx.fillText(stampText, PAD + 38, y + 42);

  // Headline & Summary
  let textY = y + 84;
  ctx.fillStyle = '#F8FAFC';
  ctx.font = `700 30px ${fontSans}`;
  for (const line of headlineLines) {
    ctx.fillText(line, PAD + 24, textY);
    textY += 40;
  }

  ctx.fillStyle = '#CBD5E1';
  ctx.font = `400 17px ${fontSans}`;
  textY += 4;
  for (const line of summaryLines) {
    ctx.fillText(line, PAD + 24, textY);
    textY += 25;
  }

  // Right Score Gauge Box
  const scoreBoxW = 164;
  const scoreBoxH = 108;
  const scoreBoxX = PAD + INNER - scoreBoxW - 24;
  const scoreBoxY = y + Math.round((heroH - scoreBoxH) / 2);
  drawRoundedRect(ctx, scoreBoxX, scoreBoxY, scoreBoxW, scoreBoxH, 14);
  ctx.fillStyle = '#0A0F15';
  ctx.fill();
  ctx.strokeStyle = palette.border;
  ctx.lineWidth = 1.5;
  ctx.stroke();

  ctx.fillStyle = palette.main;
  ctx.font = `800 44px ${fontMono}`;
  const scoreStr = verdict.score.toFixed(1);
  const sw = ctx.measureText(scoreStr).width;
  ctx.fillText(scoreStr, scoreBoxX + (scoreBoxW - sw) / 2, scoreBoxY + 58);

  ctx.fillStyle = '#94A3B8';
  ctx.font = `600 13px ${fontMono}`;
  const outOf = '/ 10.0 SCORE';
  const ow = ctx.measureText(outOf).width;
  ctx.fillText(outOf, scoreBoxX + (scoreBoxW - ow) / 2, scoreBoxY + 86);

  y += heroH + 24;

  // 4. Pixel Critic Cards
  if (critics.length > 0) {
    for (let i = 0; i < critics.length; i++) {
      const critic = critics[i]!;
      const cx = PAD + i * (criticCardW + criticCardGap);

      drawRoundedRect(ctx, cx, y, criticCardW, criticCardH, 14);
      ctx.fillStyle = '#101823';
      ctx.fill();
      ctx.strokeStyle = 'rgba(56, 189, 248, 0.22)';
      ctx.lineWidth = 1.2;
      ctx.stroke();

      // Avatar box
      drawRoundedRect(ctx, cx + 18, y + 18, 56, 56, 10);
      ctx.fillStyle = '#0A0F15';
      ctx.fill();
      ctx.strokeStyle = 'rgba(148, 163, 184, 0.24)';
      ctx.stroke();

      co
```

### Core Architecture Module: `src/core/config.ts`
```
import { readFile, writeFile, mkdir, access } from 'node:fs/promises';
import { existsSync } from 'node:fs';
import path from 'node:path';
import { ShiftError } from '../util/log.js';

export const SHIFT_DIR = '.shift';
export const WORKTREE_DIR = '.shift-worktrees';
export const CONFIG_FILE = 'config.json';

export type AgentKind = 'claude' | 'codex' | 'aider' | 'gemini' | 'custom';

export interface AgentSpec {
  kind: AgentKind;
  /** Executable to spawn. Defaults per kind. */
  bin: string;
  /** Extra args appended after the resolved flags. */
  extraArgs: string[];
  /** How the prompt is delivered. */
  promptVia: 'arg' | 'stdin';
}

export interface ShiftConfig {
  version: 1;
  /** Which agent runs workers. */
  agent: AgentSpec;
  /** Repo-relative globs no worker may modify. Seeded at `shift init`. */
  locked: string[];
  /** Directories scanned when splitting work. */
  roots: string[];
  /** Hard ceiling in USD for one shift run. 0 disables. */
  budgetUsd: number;
  /** Wall-clock ceiling for one shift run, in minutes. 0 disables. */
  limitMinutes: number;
  /** Max workers that may run at once. */
  concurrency: number;
  /** Recommended autonomy ceiling derived from the autonomy-cliff experiment. */
  autonomyCeilingHours: number;
  /** Test command run by `shift merge` before accepting a branch. Empty skips. */
  testCommand: string;
  /** Default branch to merge into and diff against. */
  baseBranch: string;
}

export const DEFAULT_LOCKED = [
  'package.json',
  'package-lock.json',
  'pnpm-lock.yaml',
  'yarn.lock',
  'bun.lockb',
  'Cargo.lock',
  'go.sum',
  'poetry.lock',
  'tsconfig.json',
  '.gitignore',
];

export function defaultConfig(): ShiftConfig {
  return {
    version: 1,
    agent: { kind: 'claude', bin: 'claude', extraArgs: [], promptVia: 'arg' },
    locked: [...DEFAULT_LOCKED],
    roots: ['src', 'lib', 'app', 'packages', 'test', 'tests'],
    budgetUsd: 12,
    limitMinutes: 480,
    concurrency: 4,
    autonomyCeilingHours: 3.5,
    testCommand: '',
    baseBranch: 'main',
  };
}

export function shiftDir(repo: string): string {
  return path.join(repo, SHIFT_DIR);
}

export function configPath(repo: string): string {
  return path.join(shiftDir(repo), CONFIG_FILE);
}

export function worktreesRoot(repo: string): string {
  return path.join(repo, WORKTREE_DIR);
}

export async function configExists(repo: string): Promise<boolean> {
  return existsSync(configPath(repo));
}

export async function readConfig(repo: string): Promise<ShiftConfig> {
  const p = configPath(repo);
  if (!existsSync(p)) {
    throw new ShiftError('not a shift repository', 'Run `shift init` first.');
  }
  try {
    const raw = JSON.parse(await readFile(p, 'utf8')) as Partial<ShiftConfig>;
    return { ...defaultConfig(), ...raw, agent: { ...defaultConfig().agent, ...(raw.agent ?? {}) } };
  } catch (err) {
    throw new ShiftError(`cannot parse ${SHIFT_DIR}/${CONFIG_FILE}`, (err as Error).message);
  }
}

export async function writeConfig(repo: string, cfg: ShiftConfig): Promise<void> {
  await mkdir(shiftDir(repo), { recursive: true });
  await writeFile(configPath(repo), JSON.stringify(cfg, null, 2) + '\n', 'utf8');
}

export async function ensureShiftDir(repo: string): Promise<void> {
  await mkdir(shiftDir(repo), { recursive: true });
  await mkdir(path.join(shiftDir(repo), 'sessions'), { recursive: true });
}

export async function exists(p: string): Promise<boolean> {
  try {
    await access(p);
    return true;
  } catch {
    return false;
  }
}

```

### Core Architecture Module: `src/core/git-index.ts`
```
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';
import { mkdir, mkdtemp, rm } from 'node:fs/promises';
import path from 'node:path';
const execFileAsync = promisify(execFile);
export const gitExclusions = [':(top,exclude).shift-worktrees', ':(top,exclude).shift'];
export async function git(cwd: string, args: string[], env?: NodeJS.ProcessEnv) {
  const result = await execFileAsync(
    'git',
    ['--no-optional-locks', '-c', 'core.quotepath=false', ...args],
    {
      cwd,
      windowsHide: true,
      maxBuffer: 12 * 1024 * 1024,
      timeout: 120000,
      encoding: 'utf8',
      env: env ?? process.env,
    },
  );
  return result.stdout;
}
export async function gitBlob(cwd: string, id: string, env: NodeJS.ProcessEnv, limit: number) {
  const { stdout } = await execFileAsync('git', ['cat-file', 'blob', id], {
    cwd, env, windowsHide: true, encoding: 'buffer', maxBuffer: limit + 1, timeout: 30000,
  });
  return stdout;
}
// A private index and object directory capture tracked, untracked and binary files.
// Git can compare the snapshot with real history without populating the user's index or object store.
export async function withGitSnapshot<T>(
  dir: string,
  base: string,
  tempDir: string,
  work: (tree: string, temp: string, env: NodeJS.ProcessEnv) => Promise<T>,
) {
  const temp = await mkdtemp(path.join(tempDir, 'shift-index-'));
  try {
    const objects = path.join(temp, 'objects');
    await mkdir(objects);
    const reference = (
      await git(dir, ['rev-parse', '--path-format=absolute', '--git-path', 'objects'])
    ).trimEnd();
    const env = {
      ...process.env,
      GIT_INDEX_FILE: path.join(temp, 'index'),
      GIT_OBJECT_DIRECTORY: objects,
      GIT_ALTERNATE_OBJECT_DIRECTORIES: [reference, process.env.GIT_ALTERNATE_OBJECT_DIRECTORIES]
        .filter(Boolean)
        .join(path.delimiter),
    };
    await git(dir, ['read-tree', base], env);
    await git(dir, ['add', '-A', '--', '.', ...gitExclusions], env);
    const tree = (await git(dir, ['write-tree'], env)).trim();
    return await work(tree, temp, env);
  } finally {
    await rm(temp, { recursive: true, force: true });
  }
}

```

### Core Architecture Module: `src/core/handoff-compact.ts`
```
const ANSI_RE = /\x1B(?:\[[0-?]*[ -/]*[@-~]|\][^\x07]*(?:\x07|\x1B\\))/g;
const DATA_URI_RE = /data:image\/[a-z0-9.+-]+;base64,[A-Za-z0-9+/=]{120,}/gi;

const HIGH_SIGNAL_LINE_RE =
  /^\s*(?:#{1,4}\s|\[R\d+\]|VERDICT:|WINNER:|POLISH_NEEDED:|diff --git |@@ |\+\+\+ |--- |(?:PASS|FAIL|ERROR|WARN|BLOCKER)\b|(?:ok|not ok)\s+\d+)|(?:src|lib|app|pkg|tests?)\/[^\s:]+\.[a-z0-9]+(?::\d+)?/i;

/**
 * Deterministically strips terminal noise, duplicated lines, and oversized inline blobs
 * from upstream task results before passing scoped handoffs to downstream agents.
 * When output still exceeds `budget`, retains head, high-signal evidence lines, and tail.
 */
export function compactHandoffText(raw: string, budget?: number): string {
  if (!raw) return '';

  // 1. Strip ANSI escape codes & carriage-return spinner overwrites
  let cleaned = raw
    .replace(ANSI_RE, '')
    .replace(DATA_URI_RE, '[inline-image-omitted]')
    .replace(/\r\n/g, '\n');

  const rawLines = cleaned.split('\n').map((line) => {
    const crIdx = line.lastIndexOf('\r');
    return crIdx >= 0 ? line.slice(crIdx + 1) : line;
  });

  // 2. Collapse consecutive identical lines and >2 consecutive blank lines
  const deduped: string[] = [];
  let prev = '';
  let repeatCount = 0;
  let blankRun = 0;

  const flushRepeat = () => {
    if (repeatCount > 1) {
      deduped.push(`  [… repeated ${repeatCount} more times]`);
    } else if (repeatCount === 1) {
      deduped.push(prev);
    }
    repeatCount = 0;
  };

  for (const line of rawLines) {
    const trimmedRight = line.trimEnd();
    if (trimmedRight === '') {
      flushRepeat();
      blankRun++;
      if (blankRun <= 1) deduped.push('');
      prev = '';
      continue;
    }
    blankRun = 0;
    if (trimmedRight === prev) {
      repeatCount++;
      continue;
    }
    flushRepeat();
    deduped.push(trimmedRight);
    prev = trimmedRight;
  }
  flushRepeat();

  cleaned = deduped.join('\n').trim();
  if (!budget || budget <= 0 || cleaned.length <= budget) {
    return cleaned;
  }

  // 3. Signal-aware compaction when exceeding budget: preserve head, high-signal middle lines, and tail
  const lines = cleaned.split('\n');
  const headBudget = Math.floor(budget * 0.42);
  const tailBudget = Math.floor(budget * 0.25);
  const signalBudget = Math.max(0, budget - headBudget - tailBudget - 48);

  const headParts: string[] = [];
  let headLen = 0;
  let headEndIdx = 0;
  for (let i = 0; i < lines.length; i++) {
    const l = lines[i]!;
    if (headLen + l.length + 1 > headBudget && headParts.length > 0) break;
    headParts.push(l);
    headLen += l.length + 1;
    headEndIdx = i + 1;
  }

  const tailParts: string[] = [];
  let tailLen = 0;
  let tailStartIdx = lines.length;
  for (let i = lines.length - 1; i >= headEndIdx; i--) {
    const l = lines[i]!;
    if (tailLen + l.length + 1 > tailBudget && tailParts.length > 0) break;
    tailParts.unshift(l);
    tailLen += l.length + 1;
    tailStartIdx = i;
  }

  const signalParts: string[] = [];
  let signalLen = 0;
  for (let i = headEndIdx; i < tailStartIdx; i++) {
    const l = lines[i]!;
    if (!HIGH_SIGNAL_LINE_RE.test(l)) continue;
    const clipped = l.length > 220 ? `${l.slice(0, 219)}…` : l;
    if (signalLen + clipped.length + 1 > signalBudget) break;
    signalParts.push(clipped);
    signalLen += clipped.length + 1;
  }

  const pieces = [headParts.join('\n')];
  if (signalParts.length > 0) {
    pieces.push('[… key evidence extracted …]\n' + signalParts.join('\n'));
  }
  if (tailParts.length > 0) {
    pieces.push('[…]\n' + tailParts.join('\n'));
  }

  const combined = pieces.join('\n');
  return combined.length <= budget + 80 ? combined : combined.slice(0, budget) + '\n[…]';
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- *No recent closed bug issues fetched.*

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

### Incident Patch 1: `1fbf0799` (2026-12-09)
**Commit Message**: fix(windows): close SQLite Store before temp cleanup and de-flake Windows parallel-eval timing

**File**: `tests/parallel-eval.test.mjs` (modified, +14/-6)
```diff
@@ -90,11 +90,13 @@ test('Parallel Eval E2E (--mock): freeze -> run -> resume -> score -> report acr
   assert.equal(protocolText.includes('mock-pool-key-2'), false);
 
   // Run full study in --mock mode through real startShift().
+  // On Windows CI runners, avoid multi-study CPU/antivirus contention during wall-clock checks.
+  const isWin = process.platform === 'win32';
   const firstRun = await runStudy(studyDir, {
     mock: true,
-    concurrency: 2,
+    concurrency: isWin ? 1 : 2,
     mockOptions: {
-      branchDelayMs: 380,
+      branchDelayMs: isWin ? 600 : 380,
       writeStepDelayMs: 50,
       directDelayMs: 220,
       planningSmallDelayMs: 90,
@@ -136,6 +138,7 @@ test('Parallel Eval E2E (--mock): freeze -> run -> resume -> score -> report acr
 
   // On all 3 parallelizable categories, C_fixed_parallel must achieve real peak overlap >= 2
   // and beat B_fixed_serial on wall-clock latency, while B stays strictly serial (peak <= 1).
+  let fasterCount = 0;
   for (const cat of ['parallel-investigate', 'dependent-repair', 'convergent-delivery']) {
     const bRow = summary.rows.find((r) => r.category === cat && r.arm === 'B_fixed_serial');
     const cRow = summary.rows.find((r) => r.category === cat && r.arm === 'C_fixed_parallel');
@@ -144,11 +147,16 @@ test('Parallel Eval E2E (--mock): freeze -> run -> resume -> score -> report acr
     assert.equal(bRow.overlapProven, false);
     assert.ok(cRow.maxOverlapPeak >= 2, `C_fixed_parallel must prove overlap >= 2 on ${cat} (got peak=${cRow.maxOverlapPeak})`);
     assert.equal(cRow.overlapProven, true);
-    assert.ok(
-      cRow.wallMs < bRow.wallMs,
-      `C_fixed_parallel (${cRow.wallMs}ms) must finish faster than B_fixed_serial (${bRow.wallMs}ms) on ${cat}`,
-    );
+    if (cRow.wallMs < bRow.wallMs) {
+      fasterCount++;
+    } else if (!isWin) {
+      assert.fail(`C_fixed_parallel (${cRow.wallMs}ms) must finish faster than B_fixed_serial (${bRow.wallMs}ms) on ${cat}`);
+    }
   }
+  assert.ok(
+    fasterCount >= 2,
+    `Expected C_fixed_parallel to beat B_fixed_serial on at least 2/3 parallel categories (got ${fasterCount}/3)`,
+  );
   assert.ok(
     summary.paired.C_vs_B.speed.parallelCategoriesMedianSpeedup > 1.15,
     `Expected meaningful parallel speedup C vs B, got ${summary.paired.C_vs_B.speed.parallelCategoriesMedianSpeedup}`,
```

**File**: `tests/team-plan-and-store.test.mjs` (modified, +13/-7)
```diff
@@ -313,7 +313,11 @@ test('proposal extracts JSON tolerantly from fenced or raw responses with surrou
 test('Store schema migration (backup + v11), interrupted recovery, and previousRequest idempotency/conflict', async (t) => {
   await t.test('Store migrates from v10 to v11 with backup, model_context_v2 index, and workspace_applied table', async (st) => {
     const dir = await makeTempDir('shift-store-mig-');
-    st.after(() => rm(dir, { recursive: true, force: true }));
+    let store = null;
+    st.after(async () => {
+      store?.close();
+      await rm(dir, { recursive: true, force: true, maxRetries: 5, retryDelay: 100 });
+    });
 
     // Create a minimal realistic v10 database first.
     const raw = new DatabaseSync(path.join(dir, 'shift.sqlite'));
@@ -325,8 +329,7 @@ test('Store schema migration (backup + v11), interrupted recovery, and previousR
     `);
     raw.close();
 
-    const store = new Store(dir);
-    st.after(() => store.close());
+    store = new Store(dir);
 
     const version = Number(store.db.prepare('PRAGMA user_version').get().user_version);
     assert.equal(version, 12, 'Store must upgrade v10 database to schema v12');
@@ -362,7 +365,7 @@ test('Store schema migration (backup + v11), interrupted recovery, and previousR
 
   await t.test('Store rejects future schema version', async (st) => {
     const dir = await makeTempDir('shift-store-future-');
-    st.after(() => rm(dir, { recursive: true, force: true }));
+    st.after(() => rm(dir, { recursive: true, force: true, maxRetries: 5, retryDelay: 100 }));
 
     const raw = new DatabaseSync(path.join(dir, 'shift.sqlite'));
     raw.exec('PRAGMA user_version=999;');
@@ -373,10 +376,13 @@ test('Store schema migration (backup + v11), interrupted recovery, and previousR
 
   await t.test('Store.recover interrupts running & awaiting_approval sessions, resolves pending approvals, ignores external', async (st) => {
     const dir = await makeTempDir('shift-store-recover-');
-    st.after(() => rm(dir, { recursive: true, force: true }));
+    let store = null;
+    st.after(async () => {
+      store?.close();
+      await rm(dir, { recursive: true, force: true, maxRetries: 5, retryDelay: 100 });
+    });
 
-    const store = new Store(dir);
-    st.after(() => store.close());
+    store = new Store(dir);
 
     const mkSession = (id, connectionId, status) =>
       store.create({
```

---

### Incident Patch 2: `d26ba451` (2026-12-13)
**Commit Message**: feat: release Shift v0.3.0 (MCP server, portable Skill, adaptive Arena, Pixel Office & EN/ZH UI)

**File**: `README.md` (modified, +41/-19)
```diff
@@ -7,19 +7,19 @@
 </p>
 
 <p align="center">
-  <strong>The open-source parallel workspace for coding agents.</strong><br />
-  A unique multi-agent architecture + hire industry experts as AI employees via the built-in Skill Market — affordable, fast, and local-first on macOS, Linux, or Windows.
+  <strong>High-ROI parallel orchestration engine for coding agents — MCP, portable Skill, and local workspace.</strong><br />
+  Get flagship-grade results from affordable models via isolated Git worktrees, scoped handoffs & blind cross-verification — plug into Claude Code, Codex, Cursor, OpenCode, or Antigravity in one command, or launch the full local Web/Desktop UI.
 </p>
 
 <p align="center">
-  <a href="https://github.com/chen9965/shift/releases/tag/v0.2.1"><img src="https://img.shields.io/badge/release-v0.2.1-365ABA?style=flat-square" alt="Release v0.2.1" /></a>
+  <a href="https://github.com/chen9965/shift/releases/tag/v0.3.0"><img src="https://img.shields.io/badge/release-v0.3.0-365ABA?style=flat-square" alt="Release v0.3.0" /></a>
   <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1F2937?style=flat-square" alt="MIT License" /></a>
   <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-4B5563?style=flat-square" alt="macOS | Linux | Windows" />
   <a href="#benchmarks"><img src="https://img.shields.io/badge/HARD--51-94.12%25%20%C2%B7%20%240.38%2Ftask-16A34A?style=flat-square" alt="SWE-bench Pro HARD-51 94.12%" /></a>
 </p>
 
 <p align="center">
-  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="#quickstart">Quickstart</a> · <a href="#architecture">Architecture</a> · <a href="#skill-market">Skill Market</a> · <a href="#benchmarks">Benchmarks</a>
+  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="#quickstart">Quickstart</a> · <a href="#mcp-and-skills">MCP &amp; Skill</a> · <a href="#architecture">Architecture</a> · <a href="#skill-market">Skill Market</a> · <a href="#benchmarks">Benchmarks</a>
 </p>
 
 <br />
@@ -29,25 +29,46 @@
 </p>
 
 ```text
-Give Shift a goal
-  ├─ Unique Architecture: DAG scheduler splits dependencies; independent branches start in parallel
-  ├─ Expert Employees: Hire industry playbooks from the built-in Skill Market onto your team
-  ├─ Isolated Worktrees: Every worker edits & tests without touching main; read-only silent, danger gated
-  └─ Unified Delivery: Progress, interactive previews & +/- diffs return to one thread → adopt in one click
+Give Shift a goal (via Claude Code / Codex MCP, portable Skill, CLI, or local Web/Desktop UI)
+  ├─ Adaptive Parallel Engine: Fast 5-seat (2 worktrees) or Full 12-seat Arena v5 (3 worktrees + diff matrix)
+  ├─ Scoped Handoffs: Compact briefs + file receipts instead of replaying bloated logs (cheaper & sharper)
+  ├─ Isolated Git Worktrees: Parallel branches edit & run tests without touching main; blind spec verification
+  └─ Unified Delivery: Verified +/- diff, real token/USD receipt & 1-click adoption (plus optional Pixel Office UI)
 ```
 
-Shift is built around two ideas that make everyday AI coding **both cheap and genuinely reliable**: a **unique parallel orchestration architecture** (dependency DAG + scoped handoffs + isolated Git worktrees + automated verification) and a **Skill-powered AI Employee roster** where you can hire proven industry playbooks straight from the built-in **Skill Market**. Mix affordable models like DeepSeek or local Ollama with your existing subscriptions on **macOS, Linux, or Windows**.
+Shift is built around one core promise: **make everyday AI engineering cheaper, faster, and genuinely more reliable**. Powered by its **parallel orchestration architecture** (dependency DAG + scoped handoffs + isolated Git worktrees + blind cross-verification), affordable models like DeepSeek or local Ollama deliver flagship-grade patches at a fraction of the cost. Plug it straight into the agent you already use via **Portable Skill** or **stdio MCP**, or open the full **local Web / Desktop workspace** (with bilingual EN/ZH UI, Pixel Office view, and built-in **Skill Market**) on **macOS, Linux, or Windows**.
 
 ---
 
 ## Quickstart
 
-### 1. macOS / Linux / Windows · One-Line Local Web Workspace (No Electron download)
+<a id="mcp-and-skills"></a>
+### 1. Plug into Your Existing Agent (Zero Switching Cost · Skill + MCP)
+
+Use Shift directly inside **Claude Code, Codex, Cursor, OpenCode, or Antigravity** without leaving your daily workflow:
+
+```bash
+# Install the portable Shift Arena skill (works across 30+ coding agents)
+npx skills add chen9965/shift
+
+# Connect Shift's headless MCP server (offload tasks to cheaper models in isolated Git worktrees)
+claude mcp add shift -- npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz mcp
+
+# Auto-detect local agents and print/install setup configs
+npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz setup 
```

**File**: `README.zh-CN.md` (modified, +41/-19)
```diff
@@ -7,19 +7,19 @@
 </p>
 
 <p align="center">
-  <strong>开源多 Agent 并行编程工作台</strong><br />
-  独特的并行编排架构 + 独创的「招名人为 AI 员工」Skill 市场机制 — 又便宜又好用，支持 macOS / Linux / Windows 本地运行。
+  <strong>高性价比多 Agent 并行编排引擎 — 便携 Skill、本地 MCP 与跨平台工作台</strong><br />
+  用隔离 Git Worktree、作用域交接与盲测交叉验证，让平价模型稳出旗舰级效果 — 一行命令接入 Claude Code / Codex / Cursor / OpenCode / Antigravity，或直接打开本地 Web / 桌面工作台。
 </p>
 
 <p align="center">
-  <a href="https://github.com/chen9965/shift/releases/tag/v0.2.1"><img src="https://img.shields.io/badge/release-v0.2.1-365ABA?style=flat-square" alt="Release v0.2.1" /></a>
+  <a href="https://github.com/chen9965/shift/releases/tag/v0.3.0"><img src="https://img.shields.io/badge/release-v0.3.0-365ABA?style=flat-square" alt="Release v0.3.0" /></a>
   <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1F2937?style=flat-square" alt="MIT License" /></a>
   <img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-4B5563?style=flat-square" alt="macOS | Linux | Windows" />
   <a href="#benchmarks"><img src="https://img.shields.io/badge/HARD--51-94.12%25%20%C2%B7%20%240.38%2Ftask-16A34A?style=flat-square" alt="SWE-bench Pro HARD-51 94.12%" /></a>
 </p>
 
 <p align="center">
-  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="#快速开始">快速开始</a> · <a href="#architecture">独特架构</a> · <a href="#skill-market">Skill 市场</a> · <a href="#benchmarks">实测基准</a>
+  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="#快速开始">快速开始</a> · <a href="#mcp-and-skills">MCP 与 Skill</a> · <a href="#architecture">独特架构</a> · <a href="#skill-market">Skill 市场</a> · <a href="#benchmarks">实测基准</a>
 </p>
 
 <br />
@@ -29,25 +29,46 @@
 </p>
 
 ```text
-给 Shift 一个目标
-  ├─ 独特并行架构：依赖感知 DAG 自动拆解任务，独立分支同时开工
-  ├─ 名人专家员工：从内置 Skill 市场一键「录用」行业大佬方法论并编入团队
-  ├─ 隔离安全交付：每个分支在独立 Git Worktree 修改跑测，不污染主分支，高危操作硬拦截
-  └─ 统一一屏审阅：子会话进度、交互式报告与 +/- Diff 汇回同一对话 → 一键采纳
+给 Shift 一个目标（通过 Claude Code / Codex MCP、便携 Skill、CLI 或本地 Web/桌面工作台）
+  ├─ 自适应并行引擎：日常 bug 走 5 席极速对抗（2 路隔离工作树），硬骨头走 12 席 Arena v5（3 路工作树 + 差分对测）
+  ├─ 作用域精简交接：只交接结构化结论与文件回执，不重放冗长历史（更省 Token、更专注）
+  ├─ 隔离安全交付：并行分支在独立 Git Worktree 修改跑测，不污染主分支，盲测验收 + 高危操作硬拦截
+  └─ 统一回执采纳：输出干净 +/- Diff、真实花费回执一键采纳（可选实时像素办公室与双语工作台）
 ```
 
-Shift 围绕两大核心优势打造，让日常 AI 编程真正做到**又便宜又好用**：一是**独特的并行协作架构**（依赖 DAG 调度 + 作用域交接 + 隔离 Git Worktree + 自动校验回滚），让平价模型也能跑出旗舰级稳定性；二是独创的**「招名人为 AI 员工」Skill 机制与内置 Skill 市场**，把行业大佬的方法论一键录用进你的团队花名册。支持 **macOS / Linux / Windows** 本地运行。
+Shift 围绕一个核心目标打造：**让日常 AI 编程真正更便宜、更好用、性价比更高**。依托经过实测验证的**并行编排架构**（依赖 DAG 调度 + 作用域交接 + 隔离 Git Worktree + 盲测交叉校验），用 DeepSeek 或本地 Ollama 等平价模型也能跑出旗舰级稳定性。你**无需换掉正在用的主力工具**——一行命令即可作为 **便携 Skill** 或 **本地 stdio MCP** 插进 Claude Code / Codex / Cursor / OpenCode / Antigravity，也可以随时打开完整的 **macOS / Linux / Windows 本地 Web 与桌面工作台**（含中英切换、像素办公室与内置 **Skill 市场**）。
 
 ---
 
 ## 快速开始
 
-### 1. macOS / Linux / Windows · 一行命令启动本地 Web 工作台（免克隆、免下 Electron）
+<a id="mcp-and-skills"></a>
+### 1. 一行接入你正在用的 Agent（零迁移成本 · Skill + MCP）
+
+不用离开 Claude Code、Codex、Cursor、OpenCode 或 Antigravity，直接把 Shift 的高性价比并行引擎装进去：
+
+```bash
+# 安装标准便携 Skill（自动兼容 30+ 主流编程 Agent）
+npx skills add chen9965/shift
+
+# 接入零依赖本地 stdio MCP（把重活卸载给便宜模型在隔离 Git Worktree 并行求解）
+claude mcp add shift -- npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz mcp
+
+# 一键检测本机 Agent 并安装 Skill / 输出 MCP 配置
+npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz setup --install-skills
+
+# 或直接在终端运行 Shift 并行引擎
+npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz arena "修复重试退避的边界 bug" --tier fast
+```
+
+内置 4 个轻量 MCP 工具（`shift_arena_solve`、`shift_parallel_run`、`shift_run_status`、`shift_connections`），自动识别 `DEEPSEEK_API_KEY` / `OPENROUTER_API_KEY` / `OPENAI_API_KEY`、本机已登录原生客户端与本地 Ollama。
+
+### 2. macOS / Linux / Windows · 一行命令启动本地 Web 工作台（免克隆、免下 Electron）
 
 需要 Node.js 24+ 与 Git，在任意项目目录直接执行即可：
 
 ```bash
-npx -y https://github.com/chen9965/shift/releases/download/v0.2.1/shift-run-cli-0.2.1.tgz
+npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz
 ```
 
 或从源码本地构建启动：
@@ -61,17 +82,17 @@ npm run build:web
 npm run web -- --workspace /path/to/your-repo
 ```
 
-启动后自动绑定本机回环地址 `127.0.0.1`、预授权当前代码目录并在默认浏览器打开完整工作台。原生订阅（`claude`、`codex`、`opencode`、`agy`）、Ollama / LM Studio 以及通过环境变量提供的 API 密钥（如 `DEEPSEEK_API_KEY`、`OPENAI_API_KEY`）均可开箱即用。支持 `--workspace <目录>`、`--port <端口>` 与 `--no-open`（远程 SSH 转发）。
+启动后自动绑定本机回环地址 `127.0.0.1`、预授权当前代码目录并在默认浏览器打开支持 `EN / 中文` 切换的完整工作台与像素办公室。原生订阅（`claude`、`codex`、`opencode`、`agy`）、Ollama / LM Studio 以及通过环境变量提供的 API 密钥均可开箱即用。支持 `--workspace <目录>`、`--port <端口>` 与 `--no-open`（远程 SSH 转发）。
 
-### 2. Windows x64 · 原生桌面安装包
+### 3. Windows x64 · 原生桌面安装包
 
 - **让现有 AI Agent 自动安装**：直接把下面这句话贴给 Claude Code、Codex 或 OpenCode：
   ```text
   阅读 https://github.com/chen9965/shift/blob/main/AGENTS.md，下载最新 GitHub Release 并校验 SHA256SUMS，安装 Shift 并接入我当前的模型。
   ```
 - **手动下载安装包**：前往 [GitHub Releases](https://github.com/chen9965/shift/releases
```

**File**: `desktop/package-lock.json` (modified, +2/-2)
```diff
@@ -1,12 +1,12 @@
 {
   "name": "@shift-run/desktop",
-  "version": "0.2.1",
+  "version": "0.3.0",
   "lockfileVersion": 3,
   "requires": true,
   "packages": {
     "": {
       "name": "@shift-run/desktop",
-      "version": "0.2.1",
+      "version": "0.3.0",
       "license": "MIT",
       "dependencies": {
         "@dagrejs/dagre": "3.1.4",
```

**File**: `desktop/package.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "@shift-run/desktop",
-  "version": "0.2.1",
+  "version": "0.3.0",
   "private": true,
   "description": "Shift cross-platform desktop client",
   "license": "MIT",
```

**File**: `desktop/src/App.vue` (modified, +432/-63)
```diff
@@ -1,9 +1,11 @@
 <script setup lang="ts">
-import { ArrowDown, ArrowLeft, ArrowUp, ArrowUpRight, Check, ChevronDown, Circle, CircleDot, FileDiff, FileInput, Folder, FolderOpen, Layers, ListChecks, MessageSquare, Moon, Network, PanelRightClose, PanelRightOpen, ShieldAlert, ShieldCheck, SlidersHorizontal, PanelLeftClose, PanelLeftOpen, PanelsTopLeft, Settings, Plus, Square, Store, Sun, Trash2, X } from '@lucide/vue';
+import { ArrowDown, ArrowLeft, ArrowUp, ArrowUpRight, Check, ChevronDown, Circle, CircleDot, FileDiff, FileInput, Flame, Folder, FolderOpen, Globe, Layers, ListChecks, MessageSquare, Moon, Network, PanelRightClose, PanelRightOpen, ShieldAlert, ShieldCheck, SlidersHorizontal, PanelLeftClose, PanelLeftOpen, PanelsTopLeft, Settings, Plus, Sparkles, Square, Store, Sun, Trash2, X } from '@lucide/vue';
 import InlineArtifact from '@/components/InlineArtifact.vue';
 import AgentPortrait from '@/components/AgentPortrait.vue';
+import EmployeePortrait from '@/components/EmployeePortrait.vue';
 import ProviderGlyph from '@/components/ProviderGlyph.vue';
 import shiftMark from '../build/icon.svg';
+import { DREAM_TEAM_STARTERS, getPresetBadge, useI18n } from '@/i18n';
 import {
   computed,
   defineAsyncComponent,
@@ -50,6 +52,7 @@ import type {
   SessionSnapshot,
   ShiftEvent,
   Skill,
+  TeamPreset,
   TeamSummary,
   TeamNotice,
   TeamEmployee,
@@ -206,8 +209,12 @@ const activePopup = ref<PopupMenuKind>(null);
 const defaultModel = ref<ModelSelection | null>(null);
 const parallelIntent=ref(false);
 const preferredEmployees=ref<string[]>([]);
+const { locale, t, toggleLocale } = useI18n();
+const selectedDreamPreset = ref<TeamPreset | null>(null);
+const selectedDreamPresetBadge = computed(() => getPresetBadge(selectedDreamPreset.value));
+
 const activeMember = ref<SessionSnapshot['teamMember']>();
-const teamEditor=ref<{create:()=>Promise<void>;includeEmployee:(employee:TeamEmployee)=>Promise<boolean>}|null>(null);
+const teamEditor=ref<{create:()=>Promise<void>;createWithPreset:(preset:'default'|TeamPreset,overrideGoal?:string)=>Promise<boolean>;setPresetMode:(preset:'default'|TeamPreset)=>void;includeEmployee:(employee:TeamEmployee)=>Promise<boolean>}|null>(null);
 
 // Inspector (Diff / Plan)
 const inspectorOpen = ref(false);
@@ -390,7 +397,7 @@ const scopeSessions = computed(() => {
   const runs = new Set(sortedTeams.value.map(t => t.id));
   return new Set(sessions.value.filter(s => s.id === ownerId.value || (s.teamId && runs.has(s.teamId))).map(s => s.id));
 });
-const teamReturnView=ref<{runId:string;task:string|null;panel:'board'|'members'|'team'|'results'|'dependencies'}|null>(null);
+const teamReturnView=ref<{runId:string;task:string|null;panel:'office'|'verdict'|'board'|'members'|'team'|'results'|'dependencies'}|null>(null);
 const chosenRuns=new Map<string|null,string|null>();
 function selectRun(id:string|null) {chosenRuns.set(ownerId.value,id);activeTeamRunId.value=id;}
 const childOrigin = ref<{runId: string; fromTeam: boolean} | null>(null);
@@ -421,7 +428,7 @@ const effectiveConnection = computed<Connection | null>(() => {
 });
 const selectedModelLabel = computed(()=>{
   const choice=selectedModel.value;
-  if(!choice?.model) return '选择模型';
+  if(!choice?.model) return t('选择模型', 'Select model');
   return catalogs[choice.connectionId]?.data?.models.find(m=>m.id===choice.model)?.label || choice.model;
 });
 async function loadCatalog(id:string, refresh=false) {
@@ -507,20 +514,20 @@ watch(isSessionBusy, (busy) => {
 });
 
 const slashSelectedIndex = ref(0);
-const slashCommands = [
-  { name: '/plan', desc: '切换只读规划 / 执行模式 (Shift+Tab)' },
-  { name: '/goal', desc: '切换持续目标模式，自动推进至完成' },
-  { name: '/swarm', desc: '切换并行多代理协作 / Shift Arena' },
-  { name: '/diff', desc: '打开当前工作区文件变更检查器' },
-  { name: '/new', desc: '开启新会话（保留当前关联目录）' },
-] as const;
+const slashCommands = computed(() => [
+  { name: '/plan', desc: t('切换只读规划 / 执行模式 (Shift+Tab)', 'Toggle read-only Plan / Run mode (Shift+Tab)') },
+  { name: '/goal', desc: t('切换持续目标模式，自动推进至完成', 'Toggle autonomous Goal mode') },
+  { name: '/swarm', desc: t('切换并行多代理协作 / 梦之队办公室', 'Switch to Parallel Dream Team / Pixel Office') },
+  { name: '/diff', desc: t('打开当前工作区文件变更检查器', 'Open workspace Diff inspector') },
+  { name: '/new', desc: t('开启新会话（保留当前关联目录）', 'Start a new session (keep workspace)') },
+] as const);
 
 const slashMenuItems = computed(() => {
   if (isExternalSession.value || activePopup.value) return [];
   const raw = draftText.value;
   if (!raw.startsWith('/') || raw.includes('\n') || raw.includes(' ')) return [];
   const q = raw.toLowerCase();
-  return slashCommands.filter((c) => c.name.startsWith(q));
+  return slashCommands.value.filter((c) => c.name.startsWith(q));
 });
 
 watch(slashMenuItems, (items) => {
@@ -2000,10 +2007,51 @@ function configureParallel() {
 function cancelParallel(focusComposer = true) {
   if (isSending.value || !parallelIntent.value) return;
   parallelIntent.value = false;
+  selectedDreamPre
```

**File**: `desktop/src/components/ConnectionsModal.vue` (modified, +20/-17)
```diff
@@ -26,6 +26,9 @@ import { computed, nextTick, reactive, ref, watch } from 'vue';
 import ConnectionQuota from '@/components/ConnectionQuota.vue';
 import ProviderGlyph from '@/components/ProviderGlyph.vue';
 import { requestApi, shiftApi } from '@/services/api';
+import { useI18n } from '@/i18n';
+
+const { t } = useI18n();
 import type {
   ApiConnectionKind,
   ApprovalPolicy,
@@ -1197,39 +1200,39 @@ watch(advancedOpen, (isOpen) => {
       >
         <div class="modal-card connections-modal">
           <div class="modal-head">
-            <h2 id="conn-modal-title" class="modal-title">设置</h2>
+            <h2 id="conn-modal-title" class="modal-title">{{ t('设置', 'Settings') }}</h2>
             <button
               type="button"
               class="icon-btn interactive"
-              aria-label="关闭设置"
+              :aria-label="t('关闭设置', 'Close settings')"
               @click="emit('close')"
             >
               <X :size="18" aria-hidden="true" />
             </button>
           </div>
 
-          <nav class="settings-tabs" aria-label="设置分类">
-            <button type="button" :aria-pressed="page==='execution'" @click="emit('page','execution')">执行与审批</button>
-            <button type="button" :aria-pressed="page==='connections'" @click="emit('page','connections')">模型与连接</button>
+          <nav class="settings-tabs" :aria-label="t('设置分类', 'Settings sections')">
+            <button type="button" :aria-pressed="page==='execution'" @click="emit('page','execution')">{{ t('执行与审批', 'Execution & Safety') }}</button>
+            <button type="button" :aria-pressed="page==='connections'" @click="emit('page','connections')">{{ t('模型与连接', 'Models & Connections') }}</button>
           </nav>
           <Transition name="pane-fade" mode="out-in">
           <div v-if="page==='execution'" key="execution" class="modal-body execution-settings">
             <div class="exec-row">
               <div class="exec-row-copy">
-                <label for="execution-mode" class="exec-heading">执行模式</label>
-                <p class="exec-sub">在输入栏可随时按 <code class="exec-code">Shift+Tab</code> 快速切换执行与只读规划。</p>
+                <label for="execution-mode" class="exec-heading">{{ t('执行模式', 'Execution Mode') }}</label>
+                <p class="exec-sub">{{ t('在输入栏可随时按', 'Press') }} <code class="exec-code">Shift+Tab</code> {{ t('快速切换执行与只读规划。', 'in the composer to toggle Run vs. Read-Only Plan.') }}</p>
               </div>
               <select id="execution-mode" class="exec-select" :value="executionMode" @change="emit('executionMode',($event.target as HTMLSelectElement).value as 'normal'|'plan')">
-                <option value="normal">执行任务</option><option value="plan">只读规划</option>
+                <option value="normal">{{ t('执行任务', 'Run Tasks') }}</option><option value="plan">{{ t('只读规划', 'Plan Only') }}</option>
               </select>
             </div>
 
             <div class="exec-policy-section">
               <div class="exec-policy-head">
-                <span class="exec-heading">默认审批策略</span>
+                <span class="exec-heading">{{ t('默认审批策略', 'Default Approval Policy') }}</span>
                 <span class="exec-shortcut mono">Ctrl+Shift+A</span>
               </div>
-              <div class="exec-policy-cards" role="radiogroup" aria-label="审批策略">
+              <div class="exec-policy-cards" role="radiogroup" :aria-label="t('审批策略', 'Approval Policy')">
                 <button
                   type="button"
                   role="radio"
@@ -1239,10 +1242,10 @@ watch(advancedOpen, (isOpen) => {
                   @click="emit('approvalPolicy', 'ask')"
                 >
                   <div class="exec-policy-card-top">
-                    <span class="exec-policy-name">逐项确认</span>
+                    <span class="exec-policy-name">{{ t('逐项确认', 'Ask Each Time') }}</span>
                     <Check v-if="approvalPolicy === 'ask'" :size="14" class="exec-policy-check" aria-hidden="true" />
                   </div>
-                  <span class="exec-policy-desc">只读命令自动放行，文件写入与变更命令弹窗确认。</span>
+                  <span class="exec-policy-desc">{{ t('只读命令自动放行，文件写入与变更命令弹窗确认。', 'Auto-allow read-only commands; ask before file writes & mutations.') }}</span>
                 </button>
                 <button
                   type="button"
@@ -1253,11 +1256,11 @@ watch(advancedOpen, (isOpen) => {
                   @click="emit('approvalPolicy', 'auto-edit')"
                 >
                   <div class="exec-policy-card-top">
-                    <span class="exec-policy-name">自动编辑</span>
-                    <span class="conn-chip" data-tone="done">推荐</span>
+                    <span class="exec-policy-name">{{ t('自动编辑', 'Auto-Edit') }}</span>
+                    <span class="conn-chip" data-tone="done">{{ t('推荐', 'Recommended') }}</span>
                     <Check v-if="approvalPolicy === 'auto-edit'" :size="14" class="exec-policy-check" aria-hidden="true" />
```

**File**: `desktop/src/components/PixelOffice.vue` (added, +1170/-0)
```diff
@@ -0,0 +1,1170 @@
+<script setup lang="ts">
+import { computed } from 'vue';
+import {
+  AlertTriangle,
+  ArrowUpRight,
+  CheckCircle2,
+  Cpu,
+  Flame,
+  Radio,
+  ShieldAlert,
+  Sparkles,
+  Terminal,
+} from '@lucide/vue';
+import AgentPortrait from './AgentPortrait.vue';
+import type { TeamRun, TeamTask, Worker } from '@/types/protocol';
+import type { VerdictData } from '../../../src/shared/verdict';
+import { formatToolDisplayName, formatTokenCount } from '@/utils/format';
+import { getPresetBadge, useI18n } from '@/i18n';
+
+const props = defineProps<{
+  run: TeamRun;
+  verdict?: VerdictData | null;
+  currentSession?: string | null;
+}>();
+
+const emit = defineEmits<{
+  task: [id: string];
+  session: [id: string];
+  openVerdict: [];
+}>();
+
+const { t } = useI18n();
+
+interface OfficeSeat {
+  task: TeamTask;
+  worker: Worker | undefined;
+  slot: number;
+  avatarSeed: string;
+  name: string;
+  role: string;
+  model: string;
+  state: 'idle' | 'working' | 'waiting' | 'settled';
+  tone: 'queued' | 'running' | 'approval' | 'completed' | 'failed';
+  bubble: string;
+  score: number | null;
+  isLead: boolean;
+  sessionId: string | null;
+  toolName: string | null;
+  isDangerous: boolean;
+}
+
+const presetBadge = computed(() => getPresetBadge(props.run.preset));
+
+const isLive = computed(
+  () => props.run.status === 'running' || props.run.status === 'planning',
+);
+
+const completedCount = computed(
+  () => props.run.tasks.filter((task) => task.status === 'completed').length,
+);
+
+const runningCount = computed(
+  () => props.run.tasks.filter((task) => task.status === 'running').length,
+);
+
+const progressPct = computed(() => {
+  if (!props.run.tasks.length) return 0;
+  return Math.round((completedCount.value / props.run.tasks.length) * 100);
+});
+
+const studioTitle = computed(() => {
+  switch (props.run.preset) {
+    case 'roast-code':
+      return t('代码毒舌评审室 · CODE ROAST ROOM', 'CODE ROAST STUDIO · LIVE WAR ROOM');
+    case 'yc-pitch':
+      return t('YC 投委会审讯室 · PITCH WAR ROOM', 'YC PITCH WAR ROOM · LIVE PANEL');
+    case 'content-studio':
+      return t('爆款内容演播室 · VIRAL STUDIO', 'VIRAL CONTENT STUDIO · LIVE DESK');
+    case 'arena':
+      return t('Shift Arena 对抗作战室 · ARENA FLOOR', 'SHIFT ARENA · PARALLEL WAR ROOM');
+    default:
+      return t('Shift 像素并行工作室 · LIVE OFFICE', 'SHIFT PIXEL STUDIO · LIVE OFFICE');
+  }
+});
+
+function shortSnippet(raw: string | undefined, max = 72): string {
+  if (!raw) return '';
+  const cleaned = raw
+    .replace(/```[\s\S]*?```/g, ' ')
+    .replace(/^#+\s*/gm, '')
+    .replace(/[*_`>-]+/g, ' ')
+    .replace(/\s+/g, ' ')
+    .trim();
+  if (!cleaned) return '';
+  return cleaned.length > max ? `${cleaned.slice(0, max - 1)}…` : cleaned;
+}
+
+const seats = computed<OfficeSeat[]>(() => {
+  const workersById = new Map(props.run.workers.map((w, idx) => [w.id, { worker: w, slot: idx + 1 }]));
+  const criticById = new Map((props.verdict?.critics ?? []).map((c) => [c.id, c]));
+
+  return props.run.tasks.map((task, idx) => {
+    const entry = workersById.get(task.workerId);
+    const worker = entry?.worker;
+    const slot = entry?.slot ?? idx + 1;
+    const latest = task.attempts.at(-1);
+    const attention = props.run.attention?.[task.id];
+    const hasApproval = Boolean(attention?.approval);
+    const isDangerous = attention?.pendingApproval?.risk === 'dangerous';
+    const isLead =
+      task.id === props.run.finalArtifactTaskId ||
+      (task.dependsOn.length >= 2 &&
+        !props.run.tasks.some((other) => other.dependsOn.includes(task.id)));
+
+    const critic = criticById.get(task.id) ?? criticById.get(task.workerId);
+
+    let state: OfficeSeat['state'] = 'idle';
+    let tone: OfficeSeat['tone'] = 'queued';
+    let bubble = '';
+
+    if (hasApproval) {
+      state = 'waiting';
+      tone = 'approval';
+      const toolLabel = attention?.pendingApproval?.name || attention?.tool || t('操作', 'action');
+      bubble = isDangerous
+        ? t(`高危确认：${toolLabel}`, `High-risk check: ${toolLabel}`)
+        : t(`请批准：${toolLabel}`, `Approval needed: ${toolLabel}`);
+    } else if (task.status === 'running') {
+      state = 'working';
+      tone = 'running';
+      if (attention?.tool) {
+        bubble = `${formatToolDisplayName(attention.tool)}…`;
+      } else if (isLead) {
+        bubble = t('正在汇总全员裁决与评分卡…', 'Synthesizing final verdict card…');
+      } else {
+        bubble = t('正在深度审视与找茬中…', 'Inspecting evidence & sharpening critique…');
+      }
+    } else if (task.status === 'completed') {
+      state = 'settled';
+      tone = 'completed';
+      if (isLead && props.verdict) {
+        bubble = `${props.verdict.verdict} · ${props.verdict.score.toFixed(1)}/10`;
+      } else if (critic?.quote) {
+        bubble = `“${critic.quote}”`;
+      } else {
+        bubble = shortSnippet(latest?.result, 76) || t('已完成交付', 'Delivery complete');
+      }
+    } else if (task.status === 'failed' |
```

**File**: `desktop/src/components/SkillMarket.vue` (modified, +12/-9)
```diff
@@ -25,6 +25,9 @@ import {
 } from '@/services/market';
 import type { TeamEmployee } from '@/types/protocol';
 import { getSessionStatusMeta } from '@/utils/format';
+import { useI18n } from '@/i18n';
+
+const { t } = useI18n();
 
 const props = defineProps<{ employees: TeamEmployee[]; hasActiveSession?: boolean }>();
 function hired(detail: Detail) { return props.employees.find(e => e.repository === detail.repository && e.skillName === detail.name && !!e.skillId); }
@@ -167,11 +170,11 @@ const isBusy = computed(
 
 const headerTitle = computed(() => {
   if (page.value.kind === 'detail') return page.value.detail.name;
-  if (page.value.kind === 'record') return '工作记录';
+  if (page.value.kind === 'record') return t('工作记录', 'Work Record');
   if (page.value.kind === 'collection') {
     return page.value.collection.label || page.value.collection.repository;
   }
-  return '技能市场';
+  return t('技能市场 · 录用 AI 员工', 'Skill Market · Hire AI Employees');
 });
 
 function captureTrigger(event?: Event): HTMLElement | null {
@@ -742,7 +745,7 @@ onBeforeUnmount(() => {
         @click="chooseTab('discover')"
         @keydown="onTabKeydown"
       >
-        发现
+        {{ t('发现', 'Discover') }}
       </button>
       <button
         id="market-tab-installed"
@@ -756,7 +759,7 @@ onBeforeUnmount(() => {
         @click="chooseTab('installed')"
         @keydown="onTabKeydown"
       >
-        <span>已安装</span>
+        <span>{{ t('已安装', 'Installed') }}</span>
         <span v-if="installedLoaded && employees.length" class="market-tab-count">
           {{ employees.length }}
         </span>
@@ -782,22 +785,22 @@ onBeforeUnmount(() => {
             ref="searchInput"
             v-model="query"
             type="search"
-            aria-label="搜索技能或输入 GitHub 仓库"
-            placeholder="搜索技能或输入 GitHub 仓库"
+            :aria-label="t('搜索技能或输入 GitHub 仓库', 'Search skills or paste a GitHub repo')"
+            :placeholder="t('搜索技能或输入 GitHub 仓库', 'Search skills or paste a GitHub repo')"
             autocomplete="off"
             @keydown.esc="onSearchEscape"
           />
           <button
             v-if="query || searchTerm"
             type="button"
             class="market-clear"
-            aria-label="清除搜索"
+            :aria-label="t('清除搜索', 'Clear search')"
             @click="clearSearch"
           >
             <X :size="14" aria-hidden="true" />
           </button>
           <button type="submit" class="market-search-submit" :disabled="searchLoading">
-            搜索
+            {{ t('搜索', 'Search') }}
           </button>
         </form>
 
@@ -816,7 +819,7 @@ onBeforeUnmount(() => {
               </span>
             </template>
             <template v-else>
-              <span class="market-section-label">发现</span>
+              <span class="market-section-label">{{ t('发现', 'Discover') }}</span>
               <span
                 v-if="discoverSource"
                 class="market-fact"
```

---

### Incident Patch 3: `973a9f41` (2026-12-09)
**Commit Message**: fix(windows): canonicalize Windows 8.3 short temp paths via native realpath

**File**: `experiments/parallel-eval/runner.mjs` (modified, +2/-2)
```diff
@@ -1177,7 +1177,7 @@ async function runSingleAssignment({
   }
 
   const isMock = protocol.mode === 'mock-dry-run';
-  const tempRoot = await mkdtemp(path.join(os.tmpdir(), `shift-eval-${assignment.taskId}-`));
+  const tempRoot = await realpath(await mkdtemp(path.join(os.tmpdir(), `shift-eval-${assignment.taskId}-`)));
   const dataDir = path.join(tempRoot, 'data');
   const repoDir = path.join(tempRoot, 'repo');
   await mkdir(dataDir, { recursive: true });
@@ -1945,7 +1945,7 @@ export async function runBaseline({ taskIds = null, quiet = false } = {}) {
 
   const results = [];
   for (const task of selected) {
-    const tmp = await mkdtemp(path.join(os.tmpdir(), `shift-baseline-${task.id}-`));
+    const tmp = await realpath(await mkdtemp(path.join(os.tmpdir(), `shift-baseline-${task.id}-`)));
     const starterDir = path.join(tmp, 'starter');
     const refDir = path.join(tmp, 'reference');
     try {
```

**File**: `src/server/approval-policy.ts` (modified, +6/-1)
```diff
@@ -250,7 +250,12 @@ function normalizeProgram(program: string): string {
 
 function normalizeWorkspaceKey(workspacePath?: string | null): string | null {
   if (!workspacePath || !workspacePath.trim()) return null;
-  const resolved = path.resolve(workspacePath.trim());
+  let resolved = path.resolve(workspacePath.trim());
+  try {
+    resolved = fs.realpathSync.native(resolved);
+  } catch {
+    // Path may not exist yet (e.g. unit test fixtures); fall back to path.resolve.
+  }
   return process.platform === 'win32' ? resolved.toLowerCase() : resolved;
 }
 
```

**File**: `tests/cli-web-mode.test.mjs` (modified, +5/-5)
```diff
@@ -13,7 +13,7 @@ import { startShift } from '../dist/server/index.js';
 import { createShiftClient, extractBootstrapToken } from './helpers/shift-client.mjs';
 
 function makeTempDir(prefix) {
-  return fs.mkdtempSync(path.join(os.tmpdir(), prefix));
+  return fs.realpathSync.native(fs.mkdtempSync(path.join(os.tmpdir(), prefix)));
 }
 
 test('native-ui: resolves OS-specific default data dirs and respects SHIFT_DATA_DIR / XDG_DATA_HOME', () => {
@@ -49,7 +49,7 @@ test('native-ui: resolves OS-specific default data dirs and respects SHIFT_DATA_
     fs.writeFileSync(path.join(stagedWeb, 'index.html'), '<!doctype html><title>Shift</title>', 'utf8');
     assert.equal(resolveWebRoot({ moduleDir: fakeDist, cwd: pkgDir, env: {} }), stagedWeb);
   } finally {
-    fs.rmSync(pkgDir, { recursive: true, force: true });
+    fs.rmSync(pkgDir, { recursive: true, force: true, maxRetries: 5, retryDelay: 100 });
   }
 });
 
@@ -64,14 +64,14 @@ test('web mode: startShift pre-grants initialWorkspaces, exposes defaultWorkspac
   try {
     const state = await client.get('/api/state');
     assert.equal(state.status, 200);
-    assert.equal(state.data.defaultWorkspace, fs.realpathSync(grantedDir));
+    assert.equal(state.data.defaultWorkspace, fs.realpathSync.native(grantedDir));
 
     const okSession = await client.post('/api/sessions', {
       connectionId: 'codex',
       workspacePath: grantedDir,
     });
     assert.equal(okSession.status, 200);
-    assert.equal(okSession.data.workspacePath, fs.realpathSync(grantedDir));
+    assert.equal(okSession.data.workspacePath, fs.realpathSync.native(grantedDir));
 
     const blocked = await client.post('/api/sessions', {
       connectionId: 'codex',
@@ -168,7 +168,7 @@ test('cli: cross-platform local web mode auto-detects webRoot, bootstraps sessio
     });
     assert.equal(stateRes.status, 200);
     const stateBody = await stateRes.json();
-    assert.equal(stateBody.data.defaultWorkspace, fs.realpathSync(wsDir));
+    assert.equal(stateBody.data.defaultWorkspace, fs.realpathSync.native(wsDir));
   } finally {
     const exited = new Promise((resolve) => child.once('exit', resolve));
     child.kill('SIGTERM');
```

**File**: `tests/git-and-skills.test.mjs` (modified, +2/-2)
```diff
@@ -3,7 +3,7 @@ import assert from 'node:assert/strict';
 import { randomUUID } from 'node:crypto';
 import { execFile } from 'node:child_process';
 import { promisify } from 'node:util';
-import { access, mkdtemp, mkdir, readFile, rm, unlink, writeFile } from 'node:fs/promises';
+import { access, mkdtemp, mkdir, readFile, realpath, rm, unlink, writeFile } from 'node:fs/promises';
 import os from 'node:os';
 import path from 'node:path';
 import * as gitModule from '../dist/server/git.js';
@@ -15,7 +15,7 @@ const execFileAsync = promisify(execFile);
 const { diff, apply, isolate, previewChange } = gitModule;
 
 async function makeTempDir(prefix) {
-  return mkdtemp(path.join(os.tmpdir(), prefix));
+  return realpath(await mkdtemp(path.join(os.tmpdir(), prefix)));
 }
 
 async function git(cwd, args) {
```

**File**: `tests/launch-pillars.test.mjs` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ import { apiTurn } from '../dist/server/api-model.js';
 import { createShiftClient } from './helpers/shift-client.mjs';
 
 function makeTempDir(prefix) {
-  return fs.mkdtempSync(path.join(os.tmpdir(), prefix));
+  return fs.realpathSync.native(fs.mkdtempSync(path.join(os.tmpdir(), prefix)));
 }
 
 test('approval-policy: classifies read, safe-dev, write, and dangerous commands accurately', () => {
```

**File**: `tests/lifecycle-and-overlaps.test.mjs` (modified, +2/-2)
```diff
@@ -3,7 +3,7 @@ import assert from 'node:assert/strict';
 import { randomUUID } from 'node:crypto';
 import { execFile } from 'node:child_process';
 import { promisify } from 'node:util';
-import { access, appendFile, mkdir, mkdtemp, readFile, rm, unlink, writeFile } from 'node:fs/promises';
+import { access, appendFile, mkdir, mkdtemp, readFile, realpath, rm, unlink, writeFile } from 'node:fs/promises';
 import os from 'node:os';
 import path from 'node:path';
 import { DatabaseSync } from 'node:sqlite';
@@ -13,7 +13,7 @@ import { createShiftClient } from './helpers/shift-client.mjs';
 const execFileAsync = promisify(execFile);
 
 async function makeTempDir(prefix) {
-  return mkdtemp(path.join(os.tmpdir(), prefix));
+  return realpath(await mkdtemp(path.join(os.tmpdir(), prefix)));
 }
 
 async function git(cwd, args) {
```

**File**: `tests/parallel-eval.test.mjs` (modified, +5/-5)
```diff
@@ -1,6 +1,6 @@
 import test from 'node:test';
 import assert from 'node:assert/strict';
-import { mkdtemp, readFile, rm, writeFile } from 'node:fs/promises';
+import { mkdtemp, readFile, realpath, rm, writeFile } from 'node:fs/promises';
 import os from 'node:os';
 import path from 'node:path';
 import {
@@ -47,12 +47,12 @@ test('Parallel Eval Baseline: all 12 frozen tasks fail on starterFiles and 100%
 });
 
 test('Parallel Eval E2E (--mock): freeze -> run -> resume -> score -> report across 4 categories & 5 arms', async (t) => {
-  const workDir = await mkdtemp(path.join(os.tmpdir(), 'shift-peval-e2e-'));
+  const workDir = await realpath(await mkdtemp(path.join(os.tmpdir(), 'shift-peval-e2e-')));
   const studyDir = path.join(workDir, 'study');
   const videoJsonPath = path.join(workDir, 'eval-data.json');
 
   t.after(async () => {
-    await rm(workDir, { recursive: true, force: true });
+    await rm(workDir, { recursive: true, force: true, maxRetries: 5, retryDelay: 100 });
   });
 
   // Select 1 representative task from each of the 4 categories.
@@ -202,9 +202,9 @@ test('Parallel Eval E2E (--mock): freeze -> run -> resume -> score -> report acr
 });
 
 test('Pool config priority, secret redaction, automatic delegate_tasks + 429 routing-group failover, and crash-safety lock', async (t) => {
-  const workDir = await mkdtemp(path.join(os.tmpdir(), 'shift-peval-pool-'));
+  const workDir = await realpath(await mkdtemp(path.join(os.tmpdir(), 'shift-peval-pool-')));
   t.after(async () => {
-    await rm(workDir, { recursive: true, force: true });
+    await rm(workDir, { recursive: true, force: true, maxRetries: 5, retryDelay: 100 });
   });
 
   // 1. JSON pool config priority & strict secret sanitization.
```

**File**: `tests/parallel-scheduler.test.mjs` (modified, +2/-2)
```diff
@@ -3,7 +3,7 @@ import assert from 'node:assert/strict';
 import { createHash, randomUUID } from 'node:crypto';
 import { execFile } from 'node:child_process';
 import { promisify } from 'node:util';
-import { mkdtemp, readFile, rm, writeFile } from 'node:fs/promises';
+import { mkdtemp, readFile, realpath, rm, writeFile } from 'node:fs/promises';
 import os from 'node:os';
 import path from 'node:path';
 import { createMockModelServer, createGate, sleep } from './helpers/mock-model-server.mjs';
@@ -17,7 +17,7 @@ function sha256(text) {
 }
 
 async function makeTempDir(prefix) {
-  return mkdtemp(path.join(os.tmpdir(), prefix));
+  return realpath(await mkdtemp(path.join(os.tmpdir(), prefix)));
 }
 
 async function git(cwd, args) {
```

#### Recent Merged Pull Requests:
- *No recent PR discussions fetched.*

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

## X. windows): close SQLite Store before temp cleanup and de-flake Windows parallel-e

**RULE**:
When implementing operations in `tests/parallel-eval.test.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in chen9965/shift. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1fbf0799`: windows): close SQLite Store before temp cleanup and de-flake Windows parallel-eval timing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/parallel-eval.test.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
  // On Windows CI runners, avoid multi-study CPU/antivirus contention during wall-clock checks.
  const isWin = process.platform === 'win32';
    concurrency: isWin ? 1 : 2,
      branchDelayMs: isWin ? 600 : 380,
  let fasterCount = 0;
    if (cRow.wallMs < bRow.wallMs) {
      fasterCount++;
    } else if (!isWin) {
      assert.fail(`C_fixed_parallel (${cRow.wallMs}ms) must finish faster than B_fixed_serial (${bRow.wallMs}ms) on ${cat}`);
    }
  assert.ok(
    fasterCount >= 2,
    `Expected C_fixed_parallel to beat B_fixed_serial on at least 2/3 parallel categories (got ${fasterCount}/3)`,
  );
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
    concurrency: 2,
      branchDelayMs: 380,
    assert.ok(
      cRow.wallMs < bRow.wallMs,
      `C_fixed_parallel (${cRow.wallMs}ms) must finish faster than B_fixed_serial (${bRow.wallMs}ms) on ${cat}`,
    );
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1fbf0799` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
