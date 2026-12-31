# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: runmaestro-maestro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "runmaestro-maestro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T06:59:05.428Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-runmaestro-maestro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [runmaestro-maestro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T06:59:05.428Z`  
> **Learning ID**: `LEARN-EVO-runmaestro-maestro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from runmaestro-maestro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/runmaestro-maestro-learnings.md`  
> **Source**: github ([https://github.com/RunMaestro/Maestro](https://github.com/RunMaestro/Maestro))  
> **Source Version**: `c87a2ccc`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T06:58:04.920Z  
> **Learning ID**: `learn-github-runmaestro-maestro`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): RunMaestro/Maestro

> **Canonical Artifact**: `07_PROJECT_LEARNING/runmaestro-maestro-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/RunMaestro/Maestro](https://github.com/RunMaestro/Maestro))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T06:58:04.744Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RunMaestro/Maestro`
- **Description**: Agent Orchestration Command Center
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 3701 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `scripts/lib/release-queue.mjs`
```
/**
 * The release that waits for the branch cascade.
 *
 * `release.mjs kickoff` parks its request here when the branches are not in step
 * yet, and `cascade.mjs` starts it once every branch is. On 2026-12-26 a release
 * was kicked off by hand two minutes into a cascade, with 6 main commits not yet
 * in rc. Only the check in `release.mjs tag` kept them from being left out.
 */

import fs from 'node:fs';
import path from 'node:path';

/** The kickoff options that survive the wait. */
const KEPT = ['scope', 'mainAgent', 'rcAgent', 'siteAgent', 'moderator', 'supervisor', 'supervise'];

const queueFile = (root) => path.join(root, '.maestro', 'queued-release.json');

/**
 * Why a release must wait for a cascade, or null when it can start now.
 * @param {{ cascadePid: number | null, mainMissing?: number }} state
 *   mainMissing: main commits that rc lacks; undefined when rc is not in scope
 */
export function cascadeReason({ cascadePid, mainMissing = 0 }) {
	if (cascadePid) return `a cascade is running (pid ${cascadePid})`;
	if (mainMissing > 0) return `${mainMissing} origin/main commit(s) are not in rc`;
	return null;
}

/** @returns {{ queuedAt: string, options: Record<string, string | boolean> } | null} */
export function readQueuedRelease(root) {
	try {
		return JSON.parse(fs.readFileSync(queueFile(root), 'utf-8'));
	} catch (error) {
		if (error.code === 'ENOENT') return null;
		throw error;
	}
}

/** Park a kickoff. A second one replaces the first: there is one next release. */
export function queueRelease(root, options) {
	const kept = Object.fromEntries(
		KEPT.filter((key) => options[key] !== undefined).map((key) => [key, options[key]])
	);
	fs.mkdirSync(path.dirname(queueFile(root)), { recursive: true });
	fs.writeFileSync(
		queueFile(root),
		`${JSON.stringify({ queuedAt: new Date().toISOString(), options: kept }, null, '\t')}\n`
	);
}

/** Take the parked kickoff out of the queue, so it can start only once. */
export function takeQueuedRelease(root) {
	const queued = readQueuedRelease(root);
	if (queued) fs.rmSync(queueFile(root), { force: true });
	return queued;
}

/** The `release.mjs` arguments that start a parked kickoff. */
export function kickoffArgs({ options }) {
	const flags = Object.entries(options).flatMap(([key, value]) => {
		const flag = key.replace(/[A-Z]/g, (c) => `-${c.toLowerCase()}`);
		if (value === false) return [`--no-${flag}`];
		return value === true ? [`--${flag}`] : [`--${flag}`, String(value)];
	});
	return ['kickoff', ...flags, '--after-cascade'];
}

```

### Core Architecture Module: `scripts/render-dmg-background.mjs`
```
#!/usr/bin/env node
/**
 * Render build/dmg/background.svg to build/dmg/background.tiff, the art behind
 * the icons in the macOS DMG window.
 *
 * The TIFF holds a 1x and a 2x image, so Finder stays sharp on Retina while
 * electron-builder still reads the 1x size, which it uses as the window size.
 * A lone 2x PNG would open a window twice as large.
 *
 * Run by hand on macOS after an edit to the SVG, and commit the TIFF. CI does
 * not render it: the text would change with the fonts on the runner.
 *
 * Needs `rsvg-convert` (brew install librsvg) and `tiffutil` (macOS).
 */

import { execFileSync } from 'node:child_process';
import { mkdtempSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const dmgDir = path.join(path.dirname(fileURLToPath(import.meta.url)), '..', 'build', 'dmg');
const source = path.join(dmgDir, 'background.svg');
const output = path.join(dmgDir, 'background.tiff');
const tempDir = mkdtempSync(path.join(tmpdir(), 'maestro-dmg-'));

try {
	const layers = [1, 2].map((zoom) => {
		const layer = path.join(tempDir, `background@${zoom}x.png`);
		execFileSync('rsvg-convert', ['--zoom', String(zoom), source, '-o', layer]);
		return layer;
	});
	execFileSync('tiffutil', ['-cathidpicheck', ...layers, '-out', output], { stdio: 'inherit' });
} finally {
	rmSync(tempDir, { recursive: true, force: true });
}

```

### Core Architecture Module: `scripts/setup-git-hooks.mjs`
```
import { existsSync } from 'node:fs';
import { spawnSync } from 'node:child_process';

function runGit(args) {
	const result = spawnSync('git', args, { stdio: 'pipe', encoding: 'utf8' });
	if (result.error) throw result.error;
	if (result.status !== 0) {
		throw new Error(result.stderr.trim() || `git ${args.join(' ')} failed`);
	}
	return result.stdout.trim();
}

function getGitConfig(key) {
	const result = spawnSync('git', ['config', '--get', key], { stdio: 'pipe', encoding: 'utf8' });
	if (result.error) throw result.error;
	if (result.status !== 0) return '';
	return result.stdout.trim();
}

if (!existsSync('.git')) {
	console.log('[setup-git-hooks] Skipping hook installation because .git is not present.');
	process.exit(0);
}

// Check if git is available before attempting hook setup
const gitCheck = spawnSync('git', ['--version'], { stdio: 'pipe', encoding: 'utf8' });
if (gitCheck.error || gitCheck.status !== 0) {
	console.log('[setup-git-hooks] Skipping hook installation because git is not available.');
	process.exit(0);
}

const desiredHooksPath = '.husky';
const currentHooksPath = getGitConfig('core.hooksPath');

if (currentHooksPath !== desiredHooksPath) {
	runGit(['config', 'core.hooksPath', desiredHooksPath]);
	console.log(`[setup-git-hooks] Set core.hooksPath=${desiredHooksPath}`);
} else {
	console.log(`[setup-git-hooks] core.hooksPath already set to ${desiredHooksPath}`);
}

```

### Core Architecture Module: `src/cli/commands/auto-run-queue.ts`
```
// `auto-run-queue` - read and manage the document Auto Runs stacked behind an
// agent's current run with `auto-run --queue`. With no action it lists the
// queue (every agent's queue when no --agent is given); --remove, --clear and
// --resume change it and print the queue as it stands afterwards.

import { withMaestroClient } from '../services/maestro-client';
import { errorFrameMessage, failCommand, resolveAgentOrFail } from '../services/session-command';
import { formatRelativeTime } from '../../shared/formatters';
import { queuedAutoRunDocumentNames, type AutoRunQueueSnapshot } from '../../shared/autoRunQueue';

interface AutoRunQueueOptions {
	agent?: string;
	remove?: string;
	clear?: boolean;
	resume?: boolean;
	json?: boolean;
}

interface AutoRunQueueReply {
	success: boolean;
	error?: string;
	queue?: AutoRunQueueSnapshot;
	queues?: AutoRunQueueSnapshot[];
	removed?: string;
	cleared?: number;
	started?: boolean;
}

type QueueAction = 'list' | 'remove' | 'clear' | 'resume';

export async function autoRunQueue(options: AutoRunQueueOptions): Promise<void> {
	const actions: QueueAction[] = [
		...(options.remove !== undefined ? (['remove'] as const) : []),
		...(options.clear ? (['clear'] as const) : []),
		...(options.resume ? (['resume'] as const) : []),
	];
	if (actions.length > 1) {
		failCommand('Pass only one of --remove, --clear, --resume', options.json);
	}
	const action: QueueAction = actions[0] ?? 'list';
	if (action !== 'list' && !options.agent) {
		failCommand(`--${action} needs --agent <id>`, options.json);
	}
	const sessionId = options.agent ? resolveAgentOrFail(options.agent, options.json) : undefined;

	let reply: AutoRunQueueReply;
	try {
		reply = await withMaestroClient((client) =>
			client.sendCommand<AutoRunQueueReply>(
				{
					type: 'auto_run_queue',
					action,
					...(sessionId && { sessionId }),
					...(action === 'remove' && { queueId: options.remove }),
				},
				'auto_run_queue_result'
			)
		);
	} catch (error) {
		failCommand(error instanceof Error ? error.message : String(error), options.json);
	}
	const frameError = errorFrameMessage(reply);
	if (frameError) failCommand(frameError, options.json);

	if (options.json) {
		console.log(JSON.stringify(reply));
		if (!reply.success) process.exit(1);
		return;
	}
	if (!reply.success) failCommand(reply.error || 'Command failed');

	if (action === 'remove') console.log(`Removed queued Auto Run ${reply.removed}.`);
	if (action === 'clear') {
		console.log(`Cleared ${reply.cleared} queued Auto Run${reply.cleared === 1 ? '' : 's'}.`);
	}
	if (action === 'resume') {
		console.log(
			reply.started
				? 'Queue resumed: the next Auto Run is starting.'
				: 'Queue resumed: the next Auto Run starts when the current one finishes.'
		);
	}

	const queues = reply.queues ?? (reply.queue ? [reply.queue] : []);
	const withItems = queues.filter((queue) => queue.items.length > 0);
	if (withItems.length === 0) {
		console.log(
			sessionId ? `No Auto Runs queued for ${sessionId}.` : 'No Auto Runs queued on any agent.'
		);
		return;
	}
	for (const queue of withItems) printQueue(queue);
}

function printQueue(queue: AutoRunQueueSnapshot): void {
	const state = queue.held
		? queue.holdReason === 'stopped'
			? 'HELD (the run ahead was stopped)'
			: 'HELD (the next run failed to start)'
		: queue.running
			? 'waiting for the current Auto Run'
			: 'agent idle';
	console.log(`${queue.agentId}: ${queue.items.length} queued, ${state}`);
	if (queue.lastError) console.log(`  Last error: ${queue.lastError}`);
	queue.items.forEach((item, index) => {
		const loop = item.config.loopEnabled
			? item.config.maxLoops
				? `, loop x${item.config.maxLoops}`
				: ', loop'
			: '';
		const model = item.config.model ? `, model ${item.config.model}` : '';
		console.log(
			`  ${index + 1}. [${item.id}] ${queuedAutoRunDocumentNames(item).join(', ')}${loop}${model} (queued ${formatRelativeTime(item.queuedAt)})`
		);
	});
	if (queue.held || !queue.running) {
		console.log(`  Start the next run: maestro-cli auto-run-queue --resume -a ${queue.agentId}`);
	}
}

```

### Core Architecture Module: `src/cli/commands/encore.ts`
```
// Encore Features commands - list and toggle Maestro's Encore Features in the
// running desktop app. Toggling routes through the set_setting
// WS message (key: encoreFeatures), so changes apply live and persist. Mirrors
// the Settings -> Encore Features toggles.

import { resolveEncoreFeatures } from '../../shared/encoreFeatureDefaults';
import { readSettingValue } from '../services/storage';
import { sendSimpleCommand, reportResult, failCommand } from '../services/session-command';

// Feature ID -> display name. Keys mirror EncoreFeatureFlags in
// src/shared/encoreFeatures.ts. Aliases let an agent say "symphony" or "cue".
// Group Chat is a core feature with no Encore flag, so it has no alias here:
// mapping it to Symphony once made `encore disable group-chat` turn off the
// wrong feature.
const FEATURES: Record<string, string> = {
	directorNotes: "Director's Notes",
	usageStats: 'Usage Dashboard',
	symphony: 'Maestro Symphony',
	maestroCue: 'Maestro Cue',
	pianola: 'Pianola (Manager Agent)',
	promptLinks: 'Prompt Links',
};

const ALIASES: Record<string, string> = {
	'director-notes': 'directorNotes',
	directornotes: 'directorNotes',
	notes: 'directorNotes',
	'usage-stats': 'usageStats',
	usagestats: 'usageStats',
	usage: 'usageStats',
	stats: 'usageStats',
	dashboard: 'usageStats',
	'maestro-symphony': 'symphony',
	cue: 'maestroCue',
	maestrocue: 'maestroCue',
	'auto-pilot': 'pianola',
	autopilot: 'pianola',
	pilot: 'pianola',
	manager: 'pianola',
	'manager-agent': 'pianola',
	'prompt-links': 'promptLinks',
	promptlinks: 'promptLinks',
	'prompt-link': 'promptLinks',
};

interface EncoreOptions {
	json?: boolean;
}

function readFlags(): Record<string, boolean> {
	// Resolve against the shared defaults, not against `false`: on an install
	// where the user has never opened the Encore tab nothing is persisted yet,
	// and reporting every feature as off would contradict the running app.
	const resolved = resolveEncoreFeatures(readSettingValue('encoreFeatures'));
	const flags: Record<string, boolean> = {};
	for (const key of Object.keys(FEATURES)) {
		flags[key] = resolved[key as keyof typeof resolved];
	}
	return flags;
}

function resolveFeature(input: string): string | null {
	const q = input.trim();
	if (FEATURES[q]) return q;
	const lower = q.toLowerCase();
	if (ALIASES[lower]) return ALIASES[lower];
	// Case-insensitive direct match on canonical keys
	const direct = Object.keys(FEATURES).find((k) => k.toLowerCase() === lower);
	return direct ?? null;
}

export function encoreList(options: EncoreOptions): void {
	const flags = readFlags();
	if (options.json) {
		console.log(JSON.stringify({ features: flags }));
		return;
	}
	console.log('Encore Features:');
	for (const [key, label] of Object.entries(FEATURES)) {
		console.log(
			`  ${flags[key] ? 'on ' : 'off'}  ${key}${' '.repeat(Math.max(1, 16 - key.length))}${label}`
		);
	}
}

export async function encoreSet(
	feature: string,
	enabled: boolean,
	options: EncoreOptions
): Promise<void> {
	const key = resolveFeature(feature);
	if (!key) {
		failCommand(
			`Unknown Encore feature "${feature}". Valid features: ${Object.keys(FEATURES).join(', ')}.`,
			options.json
		);
	}

	// Write EVERY flag back, not just the ones this command lists: `set_setting`
	// replaces the whole `encoreFeatures` object, so a partial write silently
	// reset each unlisted feature (Web Login, Concerto, ...) to its default.
	const flags: Record<string, boolean> = {
		...resolveEncoreFeatures(readSettingValue('encoreFeatures')),
	};
	flags[key] = enabled;

	try {
		const result = await sendSimpleCommand(
			{ type: 'set_setting', key: 'encoreFeatures', value: flags },
			'set_setting_result'
		);
		reportResult(result, {
			json: options.json,
			successMessage: `${enabled ? 'Enabled' : 'Disabled'} Encore feature: ${FEATURES[key]}`,
			jsonExtra: { feature: key, enabled },
		});
	} catch (error) {
		failCommand(error instanceof Error ? error.message : String(error), options.json);
	}
}

```

### Core Architecture Module: `src/cli/commands/queue.ts`
```
// Queue commands - inspect and manage the desktop execution queue that
// `dispatch --queue` feeds. The queue lives authoritatively in the desktop
// renderer; these verbs proxy to it over the same WebSocket the `dispatch`
// verb uses, so they fail with MAESTRO_NOT_RUNNING when the app is down.

import { withMaestroClient } from '../services/maestro-client';
import { resolveAgentId } from '../services/storage';

interface QueueListItem {
	id: string;
	timestamp: number;
	tabId: string;
	type: string;
	text?: string;
	command?: string;
	commandArgs?: string;
	tabName?: string;
	paused?: boolean;
}

interface QueueListSession {
	sessionId: string;
	name: string;
	state: string;
	items: QueueListItem[];
}

export interface QueueListOptions {
	agent?: string;
}

export interface QueueRemoveOptions {
	agent?: string;
}

function emitError(error: string, code: string): void {
	console.log(JSON.stringify({ success: false, error, code }, null, 2));
}

/**
 * Map a thrown queue-command error to the same "app down" vs "generic failure"
 * codes the dispatch verb uses, so scripts can branch on `code` consistently.
 */
function mapQueueError(error: unknown): { error: string; code: string } {
	const msg = error instanceof Error ? error.message : String(error);
	const lower = msg.toLowerCase();
	if (
		lower.includes('econnrefused') ||
		lower.includes('connection refused') ||
		lower.includes('websocket') ||
		lower.includes('enotfound') ||
		lower.includes('etimedout') ||
		lower.includes('maestro desktop app is not running') ||
		lower.includes('discovery file is stale') ||
		lower.includes('not connected to maestro')
	) {
		return {
			error: 'Maestro desktop is not running or not reachable',
			code: 'MAESTRO_NOT_RUNNING',
		};
	}
	return { error: `Command failed: ${msg}`, code: 'COMMAND_FAILED' };
}

/**
 * `maestro-cli queue list [--agent <id>]` - print the desktop execution queue
 * as JSON. With --agent, only that agent's queue is returned (even when empty);
 * without it, every agent that currently has queued items.
 */
export async function queueList(options: QueueListOptions): Promise<void> {
	let sessionId: string | undefined;
	if (options.agent) {
		try {
			sessionId = resolveAgentId(options.agent);
		} catch (error) {
			emitError(error instanceof Error ? error.message : 'Unknown error', 'AGENT_NOT_FOUND');
			process.exit(1);
			return;
		}
	}

	try {
		const result = await withMaestroClient((client) =>
			client.sendCommand<{ success?: boolean; queues?: QueueListSession[]; error?: string }>(
				{ type: 'list_queue', ...(sessionId ? { sessionId } : {}) },
				'list_queue_result'
			)
		);
		if (result.success === false) {
			emitError(result.error ?? 'Failed to list queue', 'LIST_FAILED');
			process.exit(1);
			return;
		}
		const queues = result.queues ?? [];
		console.log(JSON.stringify({ success: true, queues, totalItems: countItems(queues) }, null, 2));
	} catch (error) {
		const mapped = mapQueueError(error);
		emitError(mapped.error, mapped.code);
		process.exit(1);
	}
}

function countItems(queues: QueueListSession[]): number {
	return queues.reduce((sum, q) => sum + (q.items?.length ?? 0), 0);
}

/**
 * `maestro-cli queue remove <item-id> --agent <id>` - drop a queued item by id
 * from the desktop execution queue. Fails with ITEM_NOT_FOUND when no item with
 * that id exists for the agent.
 */
export async function queueRemove(itemId: string, options: QueueRemoveOptions): Promise<void> {
	if (!options.agent) {
		emitError('queue remove requires --agent <id>', 'INVALID_OPTIONS');
		process.exit(1);
		return;
	}

	let sessionId: string;
	try {
		sessionId = resolveAgentId(options.agent);
	} catch (error) {
		emitError(error instanceof Error ? error.message : 'Unknown error', 'AGENT_NOT_FOUND');
		process.exit(1);
		return;
	}

	try {
		const result = await withMaestroClient((client) =>
			client.sendCommand<{ success?: boolean; removed?: boolean; error?: string }>(
				{ type: 'remove_queue_item', sessionId, itemId },
				'remove_queue_item_result'
			)
		);
		if (result.success === false) {
			emitError(result.error ?? 'Remove failed', 'REMOVE_FAILED');
			process.exit(1);
			return;
		}
		if (!result.removed) {
			emitError(`No queued item with id ${itemId} for agent ${sessionId}`, 'ITEM_NOT_FOUND');
			process.exit(1);
			return;
		}
		console.log(
			JSON.stringify({ success: true, agentId: sessionId, itemId, removed: true }, null, 2)
		);
	} catch (error) {
		const mapped = mapQueueError(error);
		emitError(mapped.error, mapped.code);
		process.exit(1);
	}
}

```

### Core Architecture Module: `src/cli/services/git-utils.ts`
```
// Small git helpers shared by the CLI. Mirrors the read-only subset of
// `src/main/ipc/handlers/git.ts` and `src/renderer/services/git.ts` that the
// CLI needs without pulling in Electron/IPC machinery.

import { execFileSync } from 'child_process';

export function getGitBranch(cwd: string): string | undefined {
	try {
		const branch = execFileSync('git', ['rev-parse', '--abbrev-ref', 'HEAD'], {
			cwd,
			encoding: 'utf-8',
			stdio: ['pipe', 'pipe', 'pipe'],
		}).trim();
		return branch || undefined;
	} catch {
		return undefined;
	}
}

export function isGitRepo(cwd: string): boolean {
	try {
		execFileSync('git', ['rev-parse', '--is-inside-work-tree'], {
			cwd,
			encoding: 'utf-8',
			stdio: ['pipe', 'pipe', 'pipe'],
		});
		return true;
	} catch {
		return false;
	}
}

```

### Core Architecture Module: `src/cli/utils/owning-agent.ts`
```
/**
 * Which agent owns a path on disk.
 *
 * Several verbs take a file rather than an agent (`open-file`, `open-graph`,
 * `image save`'s file-tree nudge) and have to answer "whose workspace is this
 * in?". The rule is one rule: every agent whose `cwd` contains the path is a
 * candidate, the deepest cwd wins (nested worktrees), and a genuine tie goes to
 * whichever of those agents was active most recently by history-file mtime.
 *
 * Written once because it had already been written twice, byte for byte, in
 * `open-file.ts` and `open-graph.ts`. Two copies of a resolution rule is two
 * answers to the same question the moment one of them is tuned.
 */

import * as path from 'path';
import type { SessionInfo } from '../../shared/types';
import { readShellOwnerAgentId } from '../../shared/agentDelegation';
import { getSessionById, getSessionHistoryMtimeMs, readSessions } from '../services/storage';

/**
 * True if `target` is `parent` itself or lives strictly inside it. Uses a
 * trailing-separator prefix check to avoid `/foo/bar` matching `/foo/barbaz`.
 */
export function isPathInside(target: string, parent: string): boolean {
	const resolvedParent = path.resolve(parent);
	const resolvedTarget = path.resolve(target);
	if (resolvedTarget === resolvedParent) return true;
	return resolvedTarget.startsWith(resolvedParent + path.sep);
}

/**
 * Every agent whose working directory contains `absolutePath`, narrowed to the
 * deepest cwd. Sessions with shorter cwds are dropped only when a deeper one
 * also owns the path (e.g. nested worktrees).
 */
export function findOwningSessions(
	absolutePath: string,
	sessions: SessionInfo[] = readSessions()
): SessionInfo[] {
	const owners = sessions.filter((s) => s.cwd && isPathInside(absolutePath, s.cwd));
	if (owners.length <= 1) return owners;
	const maxLen = Math.max(...owners.map((s) => path.resolve(s.cwd).length));
	return owners.filter((s) => path.resolve(s.cwd).length === maxLen);
}

/** Tie-breaker: the candidate whose history file was written most recently. */
export function pickMostRecentlyActive(sessions: SessionInfo[]): SessionInfo {
	let best = sessions[0];
	let bestMtime = getSessionHistoryMtimeMs(best.id);
	for (let i = 1; i < sessions.length; i++) {
		const mtime = getSessionHistoryMtimeMs(sessions[i].id);
		if (mtime > bestMtime) {
			best = sessions[i];
			bestMtime = mtime;
		}
	}
	return best;
}

/**
 * The single agent that owns `absolutePath`, or null when nothing does.
 *
 * `others` names the candidates that lost a tie, so a caller can say which
 * agent it picked and how to override the choice. It is empty for the common
 * single-owner case, which is how a caller tells "obvious" from "a guess".
 */
export function resolveOwningAgent(
	absolutePath: string,
	sessions: SessionInfo[] = readSessions()
): { agent: SessionInfo; others: SessionInfo[] } | null {
	const owners = findOwningSessions(absolutePath, sessions);
	if (owners.length === 0) return null;
	if (owners.length === 1) return { agent: owners[0], others: [] };
	const agent = pickMostRecentlyActive(owners);
	return { agent, others: owners.filter((s) => s.id !== agent.id) };
}

/** Which agent a path-taking verb acts on, and why that one. */
export type TargetAgentResolution =
	| { agent: SessionInfo; others: SessionInfo[] }
	| { error: string };

/**
 * The agent a path-taking verb (`open-file`, `open-graph`) acts on.
 *
 * In order: `--agent` (the caller asserting which agent it means), then the
 * agent that owns the shell the CLI runs in (an agent's own turn, or a terminal
 * tab's agent: see `readShellOwnerAgentId`), then the agent whose workspace
 * holds the path. The shell owner beats the path because a path outside every
 * workspace (`~/.bashrc`) is exactly what someone in a terminal tab opens, and
 * the tab already says which agent they are in. A shell owner that no longer
 * exists is ignored rather than fatal, so a stale env never blocks a command.
 * `null` for `absolutePath` skips the path rule (a URL lives in no workspace).
 */
export function resolveTargetAgent(
	absolutePath: string | null,
	agentFlag: string | undefined,
	env: Record<string, string | undefined> = process.env,
	sessions: SessionInfo[] = readSessions()
): TargetAgentResolution {
	if (agentFlag) {
		const session = getSessionById(agentFlag);
		return session ? { agent: session, others: [] } : { error: `Agent not found: ${agentFlag}` };
	}

	const shellOwnerId = readShellOwnerAgentId(env);
	const shellOwner = shellOwnerId ? sessions.find((s) => s.id === shellOwnerId) : undefined;
	if (shellOwner) return { agent: shellOwner, others: [] };

	const where = absolutePath ?? process.cwd();
	const owned = resolveOwningAgent(where, sessions);
	if (owned) return owned;
	return {
		error: `${absolutePath ?? 'the current directory'} is not inside any agent's working directory. Pick an agent with --agent <id>.`,
	};
}

```

### Core Architecture Module: `src/cli/utils/parse.ts`
```
// Argument parsing helpers shared by CLI commands.
//
// These exist so every verb spells the same value the same way: `--bookmark
// true`, `tab read-only yes`, and `--sync-history-to-remote 1` all accept the
// same vocabulary. Three near-identical copies of the boolean parser had
// already drifted (one accepted on/off, the others didn't).

import * as path from 'path';
import { expandTilde } from '../../shared/pathUtils';
import { isWindows } from '../../shared/platformDetection';

/** Values that read as `true` / `false` on the command line. */
const TRUE_WORDS = new Set(['true', '1', 'yes', 'on']);
const FALSE_WORDS = new Set(['false', '0', 'no', 'off']);

/**
 * Parse a CLI boolean argument. Accepts true/false, 1/0, yes/no, on/off
 * (case-insensitive). Throws with the offending flag named so the caller can
 * report it however it reports its other errors.
 */
export function parseCliBool(value: string, flag: string): boolean {
	const v = String(value).trim().toLowerCase();
	if (TRUE_WORDS.has(v)) return true;
	if (FALSE_WORDS.has(v)) return false;
	throw new Error(`${flag} expects true or false, got "${value}"`);
}

/**
 * Words that clear a per-tab or per-agent override so the value is inherited
 * again (from the agent, or from the global setting). Distinct from `false`:
 * clearing enter-to-send returns the tab to the `enterToSendAI` setting rather
 * than pinning it off.
 */
const INHERIT_WORDS = new Set(['', 'inherit', 'default', 'none', 'clear', 'unset']);

/** True when an argument means "drop the override and inherit". */
export function isInheritValue(value: string): boolean {
	return INHERIT_WORDS.has(String(value).trim().toLowerCase());
}

/**
 * Resolve a path the user typed: `~` expanded, then made absolute against the
 * CLI's cwd. The desktop app's cwd is unrelated (`/` for a Finder launch), so
 * a path must be absolute before it crosses the bridge.
 */
export function resolveCliPath(input: string): string {
	return path.resolve(process.cwd(), expandTilde(input.trim()));
}

/**
 * Resolve an agent working directory the user typed (`--cwd`). Same as
 * `resolveCliPath()`, except on Windows a POSIX absolute path such as
 * `/home/me/repo` is kept as typed: it names a directory on an SSH remote
 * (Linux, WSL), and `path.resolve` would turn it into `C:\home\me\repo`.
 * `--ssh-cwd` is already passed through verbatim for the same reason. It is
 * not normalized either: on the remote, `link/..` follows the symlink, so
 * collapsing `..` locally could name a different directory. A UNC path
 * (`//server/share`) still resolves with the Windows rules.
 */
export function resolveAgentCwdArg(input: string): string {
	const trimmed = input.trim();
	if (isWindows() && trimmed.startsWith('/') && !trimmed.startsWith('//')) {
		return trimmed;
	}
	return resolveCliPath(trimmed);
}

```

### Core Architecture Module: `src/main/agents/claudeSpawnCore.ts`
```
/**
 * Claude Spawn Core (bundle-safe)
 *
 * The pure, dependency-injected heart of the Claude token-source decision:
 * given a token mode and the injected collaborators, decide whether a Claude
 * Code spawn runs the maestro-p TUI (Max-plan quota) or `claude --print` (API
 * credit), and produce the command/args/env transform that realizes it.
 *
 * This module has NO native/Electron imports (no electron-store, no SQLite, no
 * desktop logger) so it can be bundled into BOTH surfaces:
 *   - the desktop app, via `resolveClaudeSpawnMode.ts`, which supplies the real
 *     native-backed default deps; and
 *   - the standalone `maestro-cli` (Auto Run playbooks, batch, `send`), which
 *     supplies lightweight CLI deps.
 *
 * Keeping ONE decision function shared by every surface is what makes the
 * per-agent token source honored "across the board" - chat, Auto Run, tab
 * naming, history synopsis, group chat, Cue - with no second implementation to
 * drift out of sync.
 *
 * maestro-p is a Node script that allocates its OWN PTY internally (node-pty)
 * to drive the claude TUI, so it runs fine over plain pipe stdio - callers do
 * not need to allocate a PTY. They only invoke it via `process.execPath`, set
 * `MAESTRO_CLAUDE_BIN`, and deliver the prompt the same way they would to
 * `claude` (stdin / CLI arg per agent capability).
 */

import * as fs from 'fs';
import * as os from 'os';
import * as path from 'path';
import { selectMode as builtinSelectMode } from './claude-mode-selector';
import type { SelectModeInput, SelectModeResult, UsageSnapshot } from './claude-mode-selector';
import type { ClaudeTokenMode } from '../../shared/claudeTokenMode';
import { isBlankEnvValue } from '../../shared/agentEnvironment';
import { effectiveAgentCustomEnvVars } from '../../shared/providerProfiles';
import { normalizeWorktreePath } from '../../shared/worktreePaths';

const LOG_CONTEXT = 'ClaudeSpawnCore';

/**
 * Minimal agent shape the core needs. Declared locally (not `Pick<AgentConfig>`)
 * so the core stays free of the desktop agent-definitions import graph and
 * remains bundle-safe for the CLI.
 */
export interface ResolverAgent {
	id: string;
	interactiveCommand?: string;
	interactiveModeArgs?: string[];
	defaultEnvVars?: Record<string, string>;
}

/** Minimal logger the core writes fallback/warn diagnostics through (injectable). */
export interface CoreLogger {
	warn: (message: string, context?: string, meta?: unknown) => void;
	debug: (message: string, context?: string, meta?: unknown) => void;
}

/**
 * Return true when `binaryPath` looks like a maestro-p binary (by basename).
 *
 * Canonical implementation shared by every surface. Recognises the bundled
 * `maestro-p.js` script, a packaged `maestro-p` executable, and the Windows
 * `.exe` variant. Used to detect power-user setups where the `Path` field
 * points directly at maestro-p (bypassing the token-source toggle) so the
 * resolved mode still surfaces as `interactive`, and to avoid pointing
 * `MAESTRO_CLAUDE_BIN` at maestro-p itself (which would make it drive itself
 * instead of the claude TUI).
 */
export function isMaestroPBinaryPath(binaryPath: string | undefined | null): boolean {
	if (!binaryPath) return false;
	// Split on both `/` and `\` so a Windows-style path resolves correctly when
	// this code runs on POSIX (path.basename on POSIX doesn't treat `\` as a
	// separator, which would otherwise leave the whole `C:\…` string as the
	// "basename" and miss the match).
	const base = (binaryPath.split(/[\\/]/).pop() ?? '').toLowerCase();
	return base === 'maestro-p' || base === 'maestro-p.js' || base === 'maestro-p.exe';
}

/**
 * Canonical CLAUDE_CONFIG_DIR key: the absolute path of `$CLAUDE_CONFIG_DIR`
 * (or `~/.claude`). Pure. Shared so the desktop usage store and the CLI compute
 * the same key from the same env.
 *
 * Callers pass the env as CONFIGURED (`mergeClaudeSpawnEnvLayers()` below),
 * not the env the child finally receives, so this applies
 * the same two rules `buildChildProcessEnv()` does at spawn time. Without them
 * the key names a directory claude never writes to, and the API-resume
 * sanitizer that uses it silently skips the real transcript:
 *
 * - A blank value means "unset" (see `isBlankEnvValue`), so the child gets no
 *   CLAUDE_CONFIG_DIR and claude uses `~/.claude`. `path.resolve('')` would
 *   instead return the main process's own cwd.
 * - A leading `~/` is expanded against the home directory. `path.resolve()`
 *   does not know `~`, and would turn `~/.claude-work` into `<cwd>/~/.claude-work`.
 */
export function resolveConfigDirKeyFromEnv(env: NodeJS.ProcessEnv): string {
	const configured = env.CLAUDE_CONFIG_DIR;
	if (configured === undefined || isBlankEnvValue(configured)) {
		return path.resolve(path.join(os.homedir(), '.claude'));
	}
	if (configured.startsWith('~/')) {
		return path.resolve(path.join(os.homedir(), configured.slice(2)));
	}
	return path.resolve(configured);
}

/**
 * The user-editable env layers a Claude spawn receives, as configured (blank
 * values and `~/` still raw; `resolveConfigDirKeyFromEnv` normalizes those).
 */
export interface ClaudeSpawnEnvLayers {
	/** `agent.defaultEnvVars` from the agent definition. */
	agentDefaultEnvVars?: Record<string, string>;
	/** Global Shell Configuration vars (`settingsStore.get('shellEnvVars')`). */
	globalShellEnvVars?: Record<string, string>;
	/** Agent-level (provider) custom vars (`agentConfigValues.customEnvVars`). */
	agentCustomEnvVars?: Record<string, string>;
	/** The agent's own per-session override vars. */
	sessionCustomEnvVars?: Record<string, string>;
}

/**
 * Merge the env layers in the order the spawn applies them, so a lookup keyed
 * on the result (the CLAUDE_CONFIG_DIR key) names the directory the child
 * actually uses. Lowest to highest:
 *
 *   process env < global shell vars < agent defaults < (session ?? agent-level)
 *
 * That is not a guess at "sensible" precedence, it is what the desktop spawn
 * does: `applyAgentConfigOverrides()` builds `{ ...defaults, ...user }` and
 * `buildChildProcessEnv()` lays that over the global vars. The user set is ONE
 * set - the agent's own vars REPLACE the provider-level ones rather than
 * layering over them (`effectiveAgentCustomEnvVars`), so a merge of the two
 * would describe a process nobody runs.
 *
 * Every Claude config-dir lookup must go through this: the key used to be
 * built from process env + defaults + session vars only, so a
 * CLAUDE_CONFIG_DIR set globally or at the provider level sent the API-resume
 * sanitizer to `~/.claude` while claude wrote somewhere else.
 */
export function mergeClaudeSpawnEnvLayers(
	layers: ClaudeSpawnEnvLayers,
	processEnv: NodeJS.ProcessEnv = process.env
): NodeJS.ProcessEnv {
	return {
		...processEnv,
		...(layers.globalShellEnvVars ?? {}),
		...(layers.agentDefaultEnvVars ?? {}),
		...effectiveAgentCustomEnvVars(layers.sessionCustomEnvVars, layers.agentCustomEnvVars),
	};
}

/** Injectable collaborators. Every surface supplies these; none are defaulted here. */
export interface ClaudeSpawnCoreDeps {
	/** Resolve the bundled/installed maestro-p script path, or null if none found. */
	getMaestroPBinPath: () => string | null;
	/** Basename check for a maestro-p binary (defaults available as the exported fn). */
	isMaestroPBinaryPath: (p: string | null | undefined) => boolean;
	/** Canonical CLAUDE_CONFIG_DIR key from an env. */
	resolveConfigDirKey: (env: NodeJS.ProcessEnv) => string;
	/** Latest usage snapshot for the config-dir key, or null when unavailable. */
	getUsageSnapshot: (key: string) => UsageSnapshot | null;
	/** Filesystem existence check (injectable for tests / alternate runtimes). */
	fileExists: (p: string) => boolean;
	/**
	 * Cached result of probing an SSH remote for `maestro-p` on its PATH.
	 * `false` = known-absent (fall the remote TUI spawn back to API), `true` =
	 * present, `undefined` = never probed (stay optimistic).
	 */
	getRemoteMaestroPAvailable: (remoteId?: string | null) => boolean | undefined;
	/** Pure dynamic-mode selector (defaults to the shared claude-mode-selector). */
	selectMode: (input: SelectModeInput) => SelectModeResult;
	/** Optional diagnostics sink. */
	logger?: CoreLogger;
}

export interface ResolveClaudeSpawnModeCoreInput {
	/** Resolved agent definition (from the agent detector / CLI definitions). */
	agent: ResolverAgent | null;
	/** Canonical token mode for this spawn (see getClaudeTokenMode). */
	tokenMode: ClaudeTokenMode;
	/**
	 * SSH-enabled spawn. Interactive (TUI) mode runs maestro-p on the remote
	 * host; it falls back to API when the remote probe says maestro-p is absent.
	 */
	sshEnabled: boolean;
	/**
	 * SSH remote id, used to look up the cached remote maestro-p availability so
	 * a remote TUI spawn can fall back to API when the remote can't run it.
	 */
	sshRemoteId?: string;
	/** Base command that would otherwise spawn (the claude binary path). */
	command: string;
	/** Per-session custom Path override, if any. */
	sessionCustomPath?: string;
	/** Per-session custom env vars (feed the CLAUDE_CONFIG_DIR key resolution). */
	sessionCustomEnvVars?: Record<string, string>;
	/**
	 * Global Shell Configuration vars and the provider-level custom vars. Both
	 * reach the spawned claude, so both feed the key (see
	 * `mergeClaudeSpawnEnvLayers`). Optional: a caller that omits them keys as
	 * it did before they existed.
	 */
	globalShellEnvVars?: Record<string, string>;
	agentCustomEnvVars?: Record<string, string>;
	/** Per-session maestro-p script override. Empty falls back to the bundled script. */
	maestroPPath?: string;
	/** Previously-persisted claudeInteractive state, for sticky-limit + stale clear. */
	persisted?: { mode?: 'interactive' | 'api'; modeReason?: 'auto' | 'limit' };
	/** Injected wall clock (selectMode needs it). */
	now: Date;
}

export interface ClaudeSpawnDecision {
	mode: 'interactive' | 'api';
	reason: 'auto' | 'limit';
	/**
	 * Resolved maestro-p script to invoke v
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2534** (2026-12-31): **Bug: Auto Run rejects the official Documentation Coverage playbook’s bundled prompt**
  *Symptoms*: ## Summary  Importing **Documentation Coverage** by Pedram Amini from the Playbook Exchange leaves Auto Run blocked by prompt validation before the first task runs.  ## Steps to reproduce  1. Import **Development → Documentation → Documentation Coverage** from the Exchange. 2. Keep the supplied settings (90% coverage, PUBLIC and INTERNAL, CRITICAL and HIGH). 3. Open Auto Run with the five imported documents and the supplied agent prompt. Select **Task** for fresh context. 4. Check the Agent Prompt field and **Go** button.  ## Actual result  Auto Run recognizes 25 tasks but disables **Go** and displays this error:  > Agent prompt must reference Markdown tasks (e.g., include checkbox syntax like "- [ ]" or the phrase "markdown task").  ## Expected result  The official playbook should pass validation and allow the run to start without manually editing the prompt.  ## Likely cause  The [Exchange manifest for development-documentation](https://github.com/RunMaestro/Maestro-Playbooks/blob/375b72611f4ed517c8b0db02864831118951c804/manifest.json#L486-L512) supplies a custom coverage prompt. It describes the loop and filters but lacks both Markdown task references suggested by the validator. The [playbook README](https://github.com/RunMaestro/Maestro-Playbooks/blob/375b72611f4ed517c8b0db02864831118951c804/Development/Documentation/README.md#requirements) says the default agent prompt works without custom configuration.  Could the importer preserve Maestro’s default task selection and c

- **Issue #2506** (2026-12-30): **Mobile deep link opens the agent but not the tab named in the link**
  *Symptoms*: ## Summary  A `maestro://session/<agent id>/tab/<tab id>` link (the desktop's Copy Deep Link output) opens the agent on a mobile client, but it does not select the tab. The mobile client lands on whichever tab is already active for that agent.  ## Steps to reproduce  1. On the desktop, make tab A the active tab of an agent (for example, a busy tab). 2. Switch the active tab to tab B (an idle tab of the same agent). 3. Open `maestro://session/<agent id>/tab/<tab A id>` on a phone running the Maestro mobile client.  ## Expected  The phone opens the agent on tab A.  ## Actual  The phone opens the agent on tab B, the desktop's active tab. The tab id in the link is not read.  ## Why it matters  The desktop's Copy Deep Link gives a tab-specific URL, so tab targeting is the whole point of the link. Without it, links from a notification or another app go to the wrong conversation.  ## What the web app does today  The mobile client focuses an agent by writing `maestro:web-desktop:activeSessionId` before the page loads. The web app persists per-agent view state under `maestro:web-desktop:session-view:<agent id>`, but I found no stored active-tab key that a client can set the same way.  ## Possible directions  - A stored active-tab key (for example `maestro:web-desktop:activeTabId`) that the web app reads on load, the same way it reads the active agent. - Or a bridge request that the desktop answers by activating a tab.  Related: #2462 (push tab and queue changes to typed sockets). This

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

### Incident Patch 1: `67b492f0` (2026-12-28)
**Commit Message**: fix(ssh): give back stalled file-read slots and resume batches cut short

File operations took a host slot without the lease the limiter documents, so
four stalled previews could hold every slot and block git and agent probes.
Both paths now go through runInSshHostSlot(), once per attempt, and a retry
backoff holds no slot. A preview cancelled while it waits for a slot no longer
starts.

A batched read that passes the output buffer or the command timeout keeps the
files it finished and resumes at the first unfinished one. A file that cannot
finish by itself fails alone, and repeated timeouts with no progress stop the
read. Results are handed over as each command returns, so Auto Run no longer
holds every document while it counts tasks.

**File**: `docs/agent-guides/CANONICAL-UTILITIES.md` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ Grep-verified 2026-11-05 (`npm run docs:verify` checks that every path below sti
 - **An Error in a log entry or any JSON payload:** `serializeError(err)`, `toLoggableData(data)` in `src/shared/serializeError.ts`. `JSON.stringify(new Error('x'))` is `{}` because `name`, `message` and `stack` are not enumerable, so a raw Error passed as logger `data` reached the System Log Viewer as `{}` and the reason for the failure was lost (a failed SSH save logged `Failed to save file: {}`). Both loggers already route `data` through `toLoggableData()` (the renderer before IPC, the main logger in `addLog`), which also flattens an Error held by a plain object's own key (`{ error }`), so callers just pass the Error. It used to be a private `serializeError` in `src/main/utils/ipcHandler.ts`. Do NOT add another `{ message: err.message, stack: err.stack }` mapper. `ipcErrorMessage(err, fallback?)` in the same file is the DISPLAY side: Electron wraps a main-process throw as `Error invoking remote method '<channel>': Error: <message>`, and a handler that re-throws adds another `: Error: ` layer, so a toast read `err.message` and showed the whole stack of prefixes. It returns the innermost message. Three surfaces hand-rolled a regex or a `split(': Error: ')` for this before (Web Login users, the remote group chat service, the group chat create toast); do not add a fourth.
 - **An ssh run that never reached the host:** `isSshConnectionFailure(exitCode)`, `describeSshUnreachable(remote, stderr)` in `src/shared/sshConnection.ts`. `ssh` exits 255 for its OWN failures (host down, `ProxyCommand` tunnel dead, auth refused); a remote command that ran exits with its own code. `execRemoteCommand()` in `src/main/utils/remote-fs.ts` rewrites a 255 result's stderr to `Unable to connect to "<remote name>" over SSH. <detail>` after its retries, so every remote file operation (save, read, stat, list) reports an unreachable host as one, instead of `Connection closed by UNKNOWN port 65535` or a caller's own mapping turning `Permission denied (publickey)` into a file-permission error. Unknown transport text (tailcat, cloudflared) is kept verbatim as the detail because it is the only diagnostic there is. A renderer caller must let that throw reach the user: the File Preview save used to read any `fs.stat` throw as "file deleted" and offered a LOCAL save dialog for a remote file.
 - **Telling the user an SSH remote went down:** `noteSshExit(remote, exitCode)`, `checkSshRemote(remoteId)`, `getUnreachableSshRemotes()` in `src/main/ssh-reachability.ts`, and `execSshCommand(config, sshCommand, options?)` in `src/main/utils/ssh-command-builder.ts` for any one-shot remote command. Every path that runs ssh reports its exit here: `execRemoteCommand()` (all of remote-fs), `execGitRemote()` / `execShellRemote()`, agent detection, model discovery and the maestro-p probe (through `execSshCommand`), `SshCommandRunner`, `ExitHandler` for agent turns, SSH terminal tabs, and Cue shell runs. Exit 255 (ssh's own failure) or a caller's `ETIMEDOUT` only makes a remote SUSPECT; one single-flight probe (`SshRemoteManager.probeReachability`, `ssh ... true`, 60s cap) decides, so a tailcat collision or a slow iCloud `git status` never raises a dialog. A confirmed outage pushes ONE `ssh-remote:reachability` event, re-probes every `SSH_RECOVERY_PROBE_INTERVAL_SECONDS`, and pushes the recovery; any later ssh run that gets through also ends it. The renderer holds it in `sshOutageStore` (`isSshRemoteDown()`, `isSshTransportError()`), draws `SshUnreachableModal` (one per remote, listing its agents, and ONLY for the active agent's remote or an outage a live turn died on: `surface()`; with 100+ agents some remote is always down, so background-only outages stay silent and their recovery raises no toast), and routes an agent's SSH `network_error` there instead of stacking a per-agent `AgentErrorModal`. CLI: `ssh-remote-status [--check]`. Do NOT call `execFileNoThrow(sshCommand.command, sshCommand.args)` for a new remote command, and do NOT add a modal for one more SSH failure path: report the exit and the one dialog covers it. A stopped turn (`interrupted`) or our own timeout kill must not be reported, since the killed ssh client exits 255 too.
-- **Running a one-shot command on an SSH host (concurrency, timeout, dedupe):** `execSshCommand()` and `execSshProbe(config, sshCommand, timeoutMs, message)` in `src/main/utils/ssh-command-builder.ts`, both over the per-host slots in `src/main/utils/ssh-host-limiter.ts` that `execRemoteCommand()` in `remote-fs.ts` also takes. With `ControlMaster` on, every command is a session on one connection and sshd allows 10 (`MaxSessions`); past that OpenSSH silently opens a separate full connection per command. File operations had a cap of 4 while git, detection and model discovery had none, so a workspace restore sent dozens at once. Do NOT add a second limiter or spawn `ssh` for a one-shot command outside these. A slot is held for a
```

**File**: `src/__tests__/main/ipc/handlers/autorun.test.ts` (modified, +16/-7)
```diff
@@ -900,12 +900,20 @@ describe('autorun IPC handlers', () => {
 		});
 
 		it('reads all remote documents in one batched SSH read', async () => {
-			mockReadManyFilesRemote.mockImplementation(async (remotePaths: string[]) =>
-				remotePaths.map((remotePath) =>
-					remotePath === '/remote/folder/doc.md'
-						? { success: true, data: '- [x] done\n- [ ] todo' }
-						: { success: false, error: 'No such file' }
-				)
+			mockReadManyFilesRemote.mockImplementation(
+				async (
+					remotePaths: string[],
+					_remote: unknown,
+					onFile: (result: unknown, index: number) => void
+				) =>
+					remotePaths.forEach((remotePath, i) =>
+						onFile(
+							remotePath === '/remote/folder/doc.md'
+								? { success: true, data: '- [x] done\n- [ ] todo' }
+								: { success: false, error: 'No such file' },
+							i
+						)
+					)
 			);
 
 			const handler = handlers.get('autorun:countTasks');
@@ -923,7 +931,8 @@ describe('autorun IPC handlers', () => {
 			expect(mockReadManyFilesRemote).toHaveBeenCalledTimes(1);
 			expect(mockReadManyFilesRemote).toHaveBeenCalledWith(
 				['/remote/folder/doc.md', '/remote/folder/missing.md'],
-				sampleSshRemote
+				sampleSshRemote,
+				expect.any(Function)
 			);
 			expect(mockReadFileRemote).not.toHaveBeenCalled();
 			expect(fs.readFile).not.toHaveBeenCalled();
```

**File**: `src/__tests__/main/utils/remote-fs.test.ts` (modified, +112/-11)
```diff
@@ -17,6 +17,7 @@ import {
 	deleteManyRemote,
 	readManyFilesRemote,
 	type RemoteFsDeps,
+	type RemoteFsResult,
 } from '../../../main/utils/remote-fs';
 import { __resetSshHostLimitersForTest } from '../../../main/utils/ssh-host-limiter';
 import type { SshRemoteConfig } from '../../../shared/types';
@@ -1579,8 +1580,29 @@ describe('remote-fs', () => {
 	});
 
 	describe('readManyFilesRemote', () => {
-		/** Answer a batched read the way the remote loop does, from `files`. */
-		function remoteWith(files: Record<string, string>): { deps: RemoteFsDeps; commands: string[] } {
+		/** Read `paths` and collect what `onFile` reports, checking its order. */
+		async function readAll(paths: string[], deps: RemoteFsDeps) {
+			const results: RemoteFsResult<string>[] = [];
+			await readManyFilesRemote(
+				paths,
+				baseConfig,
+				(result, index) => {
+					expect(index).toBe(results.length);
+					results.push(result);
+				},
+				deps
+			);
+			return results;
+		}
+
+		/**
+		 * Answer a batched read the way the remote loop does, from `files`. With
+		 * `cutOff`, output past `limit` is lost and the command reports `result`.
+		 */
+		function remoteWith(
+			files: Record<string, string>,
+			cutOff?: { limit: number; result: Omit<ExecResult, 'stdout'> }
+		): { deps: RemoteFsDeps; commands: string[] } {
 			const commands: string[] = [];
 			const deps: RemoteFsDeps = {
 				execSsh: vi.fn().mockImplementation(async (_cmd: string, args: string[]) => {
@@ -1591,6 +1613,9 @@ describe('remote-fs', () => {
 					const stdout = paths
 						.map((p) => `${files[p] ?? ''}\n${marker}${p in files ? 0 : 1}\n`)
 						.join('');
+					if (cutOff && stdout.length > cutOff.limit) {
+						return { ...cutOff.result, stdout: stdout.slice(0, cutOff.limit) };
+					}
 					return { stdout, stderr: '', exitCode: 0 } satisfies ExecResult;
 				}),
 				buildSshArgs: vi.fn().mockReturnValue(['testuser@dev.example.com']),
@@ -1606,7 +1631,7 @@ describe('remote-fs', () => {
 			};
 			const { deps, commands } = remoteWith(files);
 
-			const results = await readManyFilesRemote(Object.keys(files), baseConfig, deps);
+			const results = await readAll(Object.keys(files), deps);
 
 			expect(commands).toHaveLength(1);
 			expect(results).toEqual(Object.values(files).map((data) => ({ success: true, data })));
@@ -1615,11 +1640,7 @@ describe('remote-fs', () => {
 		it('fails only the file that cannot be read', async () => {
 			const { deps } = remoteWith({ '/docs/a.md': 'a', '/docs/c.md': 'c' });
 
-			const results = await readManyFilesRemote(
-				['/docs/a.md', '/docs/gone.md', '/docs/c.md'],
-				baseConfig,
-				deps
-			);
+			const results = await readAll(['/docs/a.md', '/docs/gone.md', '/docs/c.md'], deps);
 
 			expect(results).toEqual([
 				{ success: true, data: 'a' },
@@ -1634,7 +1655,7 @@ describe('remote-fs', () => {
 			);
 			const { deps, commands } = remoteWith(files);
 
-			const results = await readManyFilesRemote(Object.keys(files), baseConfig, deps);
+			const results = await readAll(Object.keys(files), deps);
 
 			expect(commands).toHaveLength(3);
 			expect(results.map((r) => r.data)).toEqual(Object.values(files));
@@ -1643,7 +1664,7 @@ describe('remote-fs', () => {
 		it('fails the whole chunk on a lost connection without retrying file by file', async () => {
 			const deps = createMockDeps({ stdout: '', stderr: 'Host key failed', exitCode: 255 });
 
-			const results = await readManyFilesRemote(['/a.md', '/b.md'], baseConfig, deps);
+			const results = await readAll(['/a.md', '/b.md'], deps);
 
 			expect(deps.execSsh).toHaveBeenCalledTimes(1);
 			expect(results.map((r) => r.success)).toEqual([false, false]);
@@ -1652,9 +1673,89 @@ describe('remote-fs', () => {
 
 		it('sends no command for an empty list', async () => {
 			const { deps, commands } = remoteWith({});
-			expect(await readManyFilesRemote([], baseConfig, deps)).toEqual([]);
+			expect(await readAll([], deps)).toEqual([]);
 			expect(commands).toHaveLength(0);
 		});
+
+		const overflow = {
+			stderr: 'stdout maxBuffer length exceeded',
+			exitCode: 'ERR_CHILD_PROCESS_STDIO_MAXBUFFER',
+		};
+		// ssh traps the kill and exits 255, the same code as an unreachable host.
+		const timeout = { stderr: 'Command failed', exitCode: 255, timedOut: true as const };
+
+		it('reads every file of a batch whose combined output is over the limit', async () => {
+			const files = Object.fromEntries(
+				Array.from({ length: 10 }, (_, i) => [`/docs/${i}.md`, `${i}`.repeat(400)])
+			);
+			const { deps, commands } = remoteWith(files, { limit: 1500, result: overflow });
+
+			const results = await readAll(Object.keys(files), deps);
+
+			expect(results).toEqual(Object.values(files).map((data) => ({ success: true, data })));
+			// Three files fit in one command, so finished files are not read again.
+			expect(commands).toHaveLength(4);
+		});
+
+		it('fails a file that is over the limit by itself once, and reads the rest', async () => {
+			// Text 
```

**File**: `src/__tests__/main/utils/ssh-host-limiter.test.ts` (modified, +73/-2)
```diff
@@ -1,14 +1,19 @@
+import { EventEmitter } from 'events';
 import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
 
-const { execFileNoThrow } = vi.hoisted(() => ({ execFileNoThrow: vi.fn() }));
+const { execFileNoThrow, spawn } = vi.hoisted(() => ({ execFileNoThrow: vi.fn(), spawn: vi.fn() }));
+vi.mock('child_process', async (importOriginal) => {
+	const actual = await importOriginal<typeof import('child_process')>();
+	return { ...actual, default: { ...actual, spawn }, spawn };
+});
 vi.mock('../../../main/utils/execFile', () => ({ execFileNoThrow }));
 // The real lookup does file I/O, which fake timers cannot flush.
 vi.mock('../../../main/utils/cliDetection', async (importOriginal) => ({
 	...(await importOriginal<typeof import('../../../main/utils/cliDetection')>()),
 	resolveSshPath: async () => 'ssh',
 }));
 
-import { readFileRemote } from '../../../main/utils/remote-fs';
+import { readFileRemote, readFileRemoteAbortable } from '../../../main/utils/remote-fs';
 import { execSshCommand, execSshProbe } from '../../../main/utils/ssh-command-builder';
 import {
 	MAX_CONCURRENT_SSH_PER_HOST,
@@ -115,4 +120,70 @@ describe('per-host SSH slots', () => {
 			timeout: 5000,
 		});
 	});
+
+	it('gives the slots of stalled previews back when their lease ends', async () => {
+		// Processes that never print and never exit until they are killed.
+		spawn.mockReset().mockImplementation(() => {
+			const child = new EventEmitter() as EventEmitter & { kill: () => void };
+			child.kill = () => child.emit('close', 255);
+			return child;
+		});
+		const controller = new AbortController();
+		const stalled = Array.from({ length: MAX_CONCURRENT_SSH_PER_HOST }, (_, i) =>
+			readFileRemoteAbortable(`/file-${i}`, remote, controller.signal)
+		);
+		await flush();
+		expect(spawn).toHaveBeenCalledTimes(MAX_CONCURRENT_SSH_PER_HOST);
+
+		const git = execSshCommand(remote, command);
+		await vi.advanceTimersByTimeAsync(SSH_SLOT_LEASE_MS - 1);
+		expect(running).toHaveLength(0);
+		await vi.advanceTimersByTimeAsync(1);
+		expect(running).toHaveLength(1);
+		running.shift()!();
+		await expect(git).resolves.toMatchObject({ exitCode: 0 });
+
+		// The reads themselves are still running and can still be cancelled.
+		controller.abort();
+		await expect(Promise.all(stalled)).resolves.toEqual(
+			stalled.map(() => ({ success: false, error: 'Aborted' }))
+		);
+	});
+
+	it('does not start a preview that was cancelled while it waited for a slot', async () => {
+		spawn.mockReset();
+		const busy = Array.from({ length: MAX_CONCURRENT_SSH_PER_HOST }, () =>
+			execSshCommand(remote, command)
+		);
+		await flush();
+		const controller = new AbortController();
+		const read = readFileRemoteAbortable('/file', remote, controller.signal);
+		await flush();
+		controller.abort();
+		running.splice(0).forEach((finish) => finish());
+
+		await expect(read).resolves.toEqual({ success: false, error: 'Aborted' });
+		expect(spawn).not.toHaveBeenCalled();
+		await Promise.all(busy);
+	});
+
+	it('holds no slot while a failed file operation waits to retry', async () => {
+		execFileNoThrow.mockImplementation(async () => ({
+			stdout: '',
+			stderr: 'Connection reset by peer',
+			exitCode: 255,
+		}));
+		const reads = Array.from({ length: MAX_CONCURRENT_SSH_PER_HOST }, (_, i) =>
+			readFileRemote(`/file-${i}`, remote)
+		);
+		await flush();
+		expect(execFileNoThrow).toHaveBeenCalledTimes(MAX_CONCURRENT_SSH_PER_HOST);
+
+		execFileNoThrow.mockImplementation(async () => ok);
+		await expect(execSshCommand(remote, command)).resolves.toMatchObject({ exitCode: 0 });
+		expect(execFileNoThrow).toHaveBeenCalledTimes(MAX_CONCURRENT_SSH_PER_HOST + 1);
+
+		await vi.runAllTimersAsync();
+		await Promise.all(reads);
+	});
 });
```

**File**: `src/main/ipc/handlers/autorun.ts` (modified, +18/-18)
```diff
@@ -367,26 +367,27 @@ async function readLocalDocumentForCount(
 }
 
 /**
- * Read many remote Auto Run documents for task counting, in one batched SSH
- * read. Returns one entry per document, null when it cannot be read.
+ * Read many remote Auto Run documents for task counting, in batched SSH reads.
+ * `tally` gets each document as it arrives, with null when it cannot be read,
+ * so the contents of a whole folder are never held at once.
  */
-async function readRemoteDocumentsForCount(
+async function tallyRemoteDocuments(
 	folderPath: string,
 	documents: string[],
-	sshRemote: SshRemoteConfig
-): Promise<Array<string | null>> {
-	const filenames = documents.map(countableFilename);
-	const readable = filenames.filter((name): name is string => name !== null);
-	const reads = await readManyFilesRemote(
-		readable.map((name) => `${folderPath}/${name}`),
-		sshRemote
+	sshRemote: SshRemoteConfig,
+	tally: (docPath: string, content: string | null) => void
+): Promise<void> {
+	const readable: Array<{ docPath: string; remotePath: string }> = [];
+	for (const docPath of documents) {
+		const filename = countableFilename(docPath);
+		if (filename === null) tally(docPath, null);
+		else readable.push({ docPath, remotePath: `${folderPath}/${filename}` });
+	}
+	await readManyFilesRemote(
+		readable.map((doc) => doc.remotePath),
+		sshRemote,
+		(read, i) => tally(readable[i].docPath, read.success ? (read.data ?? null) : null)
 	);
-	let next = 0;
-	return filenames.map((name) => {
-		if (name === null) return null;
-		const read = reads[next++];
-		return read.success && read.data !== undefined ? read.data : null;
-	});
 }
 
 /**
@@ -538,8 +539,7 @@ export function registerAutorunHandlers(
 				};
 
 				if (sshConfig) {
-					const contents = await readRemoteDocumentsForCount(folderPath, documents, sshConfig);
-					documents.forEach((docPath, i) => tally(docPath, contents[i]));
+					await tallyRemoteDocuments(folderPath, documents, sshConfig, tally);
 				} else {
 					await mapWithConcurrency(documents, LOCAL_SESSION_READ_CONCURRENCY, async (docPath) => {
 						tally(docPath, await readLocalDocumentForCount(folderPath, docPath).catch(() => null));
```

**File**: `src/main/utils/remote-fs.ts` (modified, +131/-93)
```diff
@@ -19,7 +19,7 @@ import { logger } from './logger';
 import { resolveSshPath } from './cliDetection';
 import { describeSshUnreachable, isSshConnectionFailure } from '../../shared/sshConnection';
 import { noteSshExit } from '../ssh-reachability';
-import { getSshHostLimiter } from './ssh-host-limiter';
+import { runInSshHostSlot } from './ssh-host-limiter';
 
 /**
  * File or directory entry returned from readDir operations.
@@ -129,6 +129,9 @@ const DEFAULT_RETRY_CONFIG = {
  */
 const SSH_COMMAND_TIMEOUT_MS = 30000;
 
+/** `ExecResult.exitCode` when Node killed a command for printing too much. */
+const MAX_BUFFER_EXIT_CODE = 'ERR_CHILD_PROCESS_STDIO_MAXBUFFER';
+
 /**
  * Sleep for a specified duration with jitter.
  */
@@ -168,63 +171,65 @@ function withConnectionFailureMessage(result: ExecResult, config: SshRemoteConfi
  * @param config SSH remote configuration
  * @param remoteCommand The shell command to execute on the remote
  * @param deps Optional dependencies for testing
+ * @param input Optional stdin for the remote command
+ * @param keepPartialOutput Return a timed-out attempt as it is instead of
+ *   retrying, for a caller that can use the output so far and resume after it
  * @returns ExecResult with stdout, stderr, and exitCode
  */
 async function execRemoteCommand(
 	config: SshRemoteConfig,
 	remoteCommand: string,
 	deps: RemoteFsDeps = defaultDeps,
-	input?: string
+	input?: string,
+	keepPartialOutput = false
 ): Promise<ExecResult> {
 	const { maxRetries, baseDelayMs, maxDelayMs } = DEFAULT_RETRY_CONFIG;
 	let lastResult: ExecResult | null = null;
 
 	// Resolve SSH binary path (critical for Windows where spawn() doesn't search PATH)
 	const sshPath = await resolveSshPath();
 
-	// Cap concurrent SSH commands per host. Tunneled transports (e.g.,
-	// cloudflared) drop connections under burst load; throttling here prevents
-	// a recursive file scan from starving unrelated SSH consumers (agent spawn,
-	// terminal, git). Acquired once for the whole retry loop so retries don't
-	// double-count against the cap.
-	const limiter = getSshHostLimiter(config);
-	await limiter.acquire();
-
-	try {
-		for (let attempt = 0; attempt <= maxRetries; attempt++) {
-			const sshArgs = deps.buildSshArgs(config);
-			sshArgs.push(remoteCommand);
-
-			const result = await deps.execSsh(sshPath, sshArgs, input);
-			lastResult = result;
-
-			// Success - return immediately
-			if (result.exitCode === 0) {
-				noteSshExit(config, 0);
-				return result;
-			}
+	for (let attempt = 0; attempt <= maxRetries; attempt++) {
+		const sshArgs = deps.buildSshArgs(config);
+		sshArgs.push(remoteCommand);
 
-			// Check if this is a recoverable error
-			const combinedOutput = `${result.stderr} ${result.stdout}`;
-			const isNodeTimeout = result.exitCode === 'ETIMEDOUT';
-			if ((isRecoverableSshError(combinedOutput) || isNodeTimeout) && attempt < maxRetries) {
-				const delay = getBackoffDelay(attempt, baseDelayMs, maxDelayMs);
-				logger.debug(
-					`[remote-fs] SSH transient error (attempt ${attempt + 1}/${maxRetries + 1}), retrying in ${delay}ms: ${result.stderr.slice(0, 100)}`
-				);
-				await sleep(delay);
-				continue;
-			}
+		// One slot per attempt, so the backoff below does not hold one.
+		const result = await runInSshHostSlot(config, () => deps.execSsh(sshPath, sshArgs, input));
+		lastResult = result;
+
+		// Success - return immediately
+		if (result.exitCode === 0) {
+			noteSshExit(config, 0);
+			return result;
+		}
 
-			// Non-recoverable error or max retries reached - return the result
-			return withConnectionFailureMessage(result, config);
+		// The output is too big and will be again. Returned before the pattern
+		// match below, which would otherwise search file contents.
+		if (result.exitCode === MAX_BUFFER_EXIT_CODE) return result;
+
+		if (keepPartialOutput && result.timedOut) {
+			// Output proves the host answered, so only silence counts against it.
+			return result.stdout ? result : withConnectionFailureMessage(result, config);
 		}
 
-		// Should never reach here, but return last result as fallback
-		return withConnectionFailureMessage(lastResult!, config);
-	} finally {
-		limiter.release();
+		// Check if this is a recoverable error
+		const combinedOutput = `${result.stderr} ${result.stdout}`;
+		const isNodeTimeout = result.exitCode === 'ETIMEDOUT';
+		if ((isRecoverableSshError(combinedOutput) || isNodeTimeout) && attempt < maxRetries) {
+			const delay = getBackoffDelay(attempt, baseDelayMs, maxDelayMs);
+			logger.debug(
+				`[remote-fs] SSH transient error (attempt ${attempt + 1}/${maxRetries + 1}), retrying in ${delay}ms: ${result.stderr.slice(0, 100)}`
+			);
+			await sleep(delay);
+			continue;
+		}
+
+		// Non-recoverable error or max retries reached - return the result
+		return withConnectionFailureMessage(result, config);
 	}
+
+	// Should never reach here, but return last result as fallback
+	return withConnectionFailureMessage(lastResult!, config);

```

**File**: `src/main/utils/ssh-host-limiter.ts` (modified, +1/-1)
```diff
@@ -44,7 +44,7 @@ function sshHostKey(config: SshRemoteConfig): string {
 }
 
 /** The limiter every one-shot command to this host shares. */
-export function getSshHostLimiter(config: SshRemoteConfig): ConcurrencyLimiter {
+function getSshHostLimiter(config: SshRemoteConfig): ConcurrencyLimiter {
 	const key = sshHostKey(config);
 	let limiter = hostLimiters.get(key);
 	if (!limiter) {
```

---

### Incident Patch 2: `2fad56ac` (2026-12-28)
**Commit Message**: fix(ssh): keep one-shot commands to a host under the server's session limit

With ControlMaster on, every remote command is a session on one shared
connection, and sshd allows 10 of those by default (MaxSessions). Past that
OpenSSH silently opens a separate full connection per command. Remote file
operations were capped at 4 per host, but git, agent detection and model
discovery ran outside the cap, so restoring a workspace sent dozens at once.

- One per-host limiter (4 slots) for file operations, git, detection and
  discovery. A slot has a 30 s lease, so a long clone or setup script does not
  block file reads and git polls.
- Concurrent probes for the same agent on the same host share one run, as do
  full scans and model discovery.
- Auto Run task counts read all remote documents in one command per 100 files
  instead of one ssh command per file.
- A probe's deadline starts when it runs, not while it queues, and a probe that
  misses it is killed. It used to be abandoned while still holding its session.
- The limiter hands a freed slot straight to the next waiter. A caller arriving
  in between could take it as well and exceed the cap.
- The detection log no longer prints the 

**File**: `CLAUDE.md` (modified, +1/-0)
```diff
@@ -95,6 +95,7 @@ Grep-verified 2026-11-05 (`npm run docs:verify` re-checks every path). This is t
 - **An Error in a log entry or JSON payload:** `serializeError()`, `toLoggableData()` in `src/shared/serializeError.ts`, with `ipcErrorMessage(err, fallback?)` beside them for the text to SHOW from a rejected `window.maestro.*` call.
 - **An ssh run that never reached the host (exit 255):** `isSshConnectionFailure()`, `describeSshUnreachable(remote, stderr)` in `src/shared/sshConnection.ts`, applied to every remote file op by `execRemoteCommand()` in `src/main/utils/remote-fs.ts`.
 - **An SSH remote went down (one dialog per remote):** `noteSshExit()`, `checkSshRemote()` in `src/main/ssh-reachability.ts`; run one-shot remote commands with `execSshCommand()` in `src/main/utils/ssh-command-builder.ts`.
+- **Running a one-shot command on an SSH host (per-host cap, deadline, sharing a run, many files):** `execSshCommand()` / `execSshProbe()` in `src/main/utils/ssh-command-builder.ts` over `src/main/utils/ssh-host-limiter.ts`, `createSingleFlight()` in `src/main/utils/concurrency.ts`, `readManyFilesRemote()` in `src/main/utils/remote-fs.ts`.
 - **Strip ANSI / collapse progress overwrites:** `stripAnsiCodes()`, `processCarriageReturns()` in `src/shared/stringUtils.ts`
 - **Pasting text without the blank lines around it:** `stripBlankLineEdges()` in `src/shared/stringUtils.ts`, `pasteTextWithoutBlankLineEdges()` in `src/renderer/utils/pasteText.ts`.
 - **Reading what a TUI painted from a raw capture:** `replayTerminalScreen()`, `capturedAlternateScreen()` in `src/maestro-p/screen-replay.ts`, with `TerminalScreen` beside them for a live stream.
```

**File**: `docs/agent-guides/CANONICAL-UTILITIES.md` (modified, +1/-0)
```diff
@@ -50,6 +50,7 @@ Grep-verified 2026-11-05 (`npm run docs:verify` checks that every path below sti
 - **An Error in a log entry or any JSON payload:** `serializeError(err)`, `toLoggableData(data)` in `src/shared/serializeError.ts`. `JSON.stringify(new Error('x'))` is `{}` because `name`, `message` and `stack` are not enumerable, so a raw Error passed as logger `data` reached the System Log Viewer as `{}` and the reason for the failure was lost (a failed SSH save logged `Failed to save file: {}`). Both loggers already route `data` through `toLoggableData()` (the renderer before IPC, the main logger in `addLog`), which also flattens an Error held by a plain object's own key (`{ error }`), so callers just pass the Error. It used to be a private `serializeError` in `src/main/utils/ipcHandler.ts`. Do NOT add another `{ message: err.message, stack: err.stack }` mapper. `ipcErrorMessage(err, fallback?)` in the same file is the DISPLAY side: Electron wraps a main-process throw as `Error invoking remote method '<channel>': Error: <message>`, and a handler that re-throws adds another `: Error: ` layer, so a toast read `err.message` and showed the whole stack of prefixes. It returns the innermost message. Three surfaces hand-rolled a regex or a `split(': Error: ')` for this before (Web Login users, the remote group chat service, the group chat create toast); do not add a fourth.
 - **An ssh run that never reached the host:** `isSshConnectionFailure(exitCode)`, `describeSshUnreachable(remote, stderr)` in `src/shared/sshConnection.ts`. `ssh` exits 255 for its OWN failures (host down, `ProxyCommand` tunnel dead, auth refused); a remote command that ran exits with its own code. `execRemoteCommand()` in `src/main/utils/remote-fs.ts` rewrites a 255 result's stderr to `Unable to connect to "<remote name>" over SSH. <detail>` after its retries, so every remote file operation (save, read, stat, list) reports an unreachable host as one, instead of `Connection closed by UNKNOWN port 65535` or a caller's own mapping turning `Permission denied (publickey)` into a file-permission error. Unknown transport text (tailcat, cloudflared) is kept verbatim as the detail because it is the only diagnostic there is. A renderer caller must let that throw reach the user: the File Preview save used to read any `fs.stat` throw as "file deleted" and offered a LOCAL save dialog for a remote file.
 - **Telling the user an SSH remote went down:** `noteSshExit(remote, exitCode)`, `checkSshRemote(remoteId)`, `getUnreachableSshRemotes()` in `src/main/ssh-reachability.ts`, and `execSshCommand(config, sshCommand, options?)` in `src/main/utils/ssh-command-builder.ts` for any one-shot remote command. Every path that runs ssh reports its exit here: `execRemoteCommand()` (all of remote-fs), `execGitRemote()` / `execShellRemote()`, agent detection, model discovery and the maestro-p probe (through `execSshCommand`), `SshCommandRunner`, `ExitHandler` for agent turns, SSH terminal tabs, and Cue shell runs. Exit 255 (ssh's own failure) or a caller's `ETIMEDOUT` only makes a remote SUSPECT; one single-flight probe (`SshRemoteManager.probeReachability`, `ssh ... true`, 60s cap) decides, so a tailcat collision or a slow iCloud `git status` never raises a dialog. A confirmed outage pushes ONE `ssh-remote:reachability` event, re-probes every `SSH_RECOVERY_PROBE_INTERVAL_SECONDS`, and pushes the recovery; any later ssh run that gets through also ends it. The renderer holds it in `sshOutageStore` (`isSshRemoteDown()`, `isSshTransportError()`), draws `SshUnreachableModal` (one per remote, listing its agents, and ONLY for the active agent's remote or an outage a live turn died on: `surface()`; with 100+ agents some remote is always down, so background-only outages stay silent and their recovery raises no toast), and routes an agent's SSH `network_error` there instead of stacking a per-agent `AgentErrorModal`. CLI: `ssh-remote-status [--check]`. Do NOT call `execFileNoThrow(sshCommand.command, sshCommand.args)` for a new remote command, and do NOT add a modal for one more SSH failure path: report the exit and the one dialog covers it. A stopped turn (`interrupted`) or our own timeout kill must not be reported, since the killed ssh client exits 255 too.
+- **Running a one-shot command on an SSH host (concurrency, timeout, dedupe):** `execSshCommand()` and `execSshProbe(config, sshCommand, timeoutMs, message)` in `src/main/utils/ssh-command-builder.ts`, both over the per-host slots in `src/main/utils/ssh-host-limiter.ts` that `execRemoteCommand()` in `remote-fs.ts` also takes. With `ControlMaster` on, every command is a session on one connection and sshd allows 10 (`MaxSessions`); past that OpenSSH silently opens a separate full connection per command. File operations had a cap of 4 while git, detection and model discovery had none, so a workspace restore sent dozens at once. Do NOT add a second limiter or spawn `ssh` for a one-shot command outside these. A slot is held for a
```

**File**: `src/__tests__/main/agents/probeRemoteMaestroP.test.ts` (modified, +6/-0)
```diff
@@ -103,6 +103,12 @@ describe('probeRemoteMaestroP', () => {
 		expect(r).toBeNull();
 		expect(getRemoteMaestroPAvailable('remote-1')).toBeUndefined();
 	});
+
+	it('returns null and leaves the cache unknown when the probe times out', async () => {
+		execFileNoThrow.mockResolvedValue({ exitCode: 255, stdout: '', stderr: '', timedOut: true });
+		expect(await probeRemoteMaestroP(remote)).toBeNull();
+		expect(getRemoteMaestroPAvailable('remote-1')).toBeUndefined();
+	});
 });
 
 describe('ensureRemoteMaestroPProbed', () => {
```

**File**: `src/__tests__/main/ipc/handlers/agents.test.ts` (modified, +43/-0)
```diff
@@ -617,6 +617,49 @@ describe('agents IPC handlers', () => {
 				expect(claude.path).toBeUndefined();
 			});
 
+			describe('concurrent probes of one host', () => {
+				const found = { exitCode: 0, stdout: '/usr/local/bin/claude\n', stderr: '' };
+
+				it('answers simultaneous agents:get calls with one probe, then probes again', async () => {
+					vi.mocked(execFileNoThrow).mockReset().mockResolvedValue(found);
+					const get = handlers.get('agents:get')!;
+
+					const results = await Promise.all(
+						Array.from({ length: 20 }, () => get({} as any, 'claude-code', 'remote-1'))
+					);
+
+					expect(execFileNoThrow).toHaveBeenCalledTimes(1);
+					for (const agent of results) expect(agent.path).toBe('/usr/local/bin/claude');
+
+					// Shared while running, never cached.
+					await get({} as any, 'claude-code', 'remote-1');
+					expect(execFileNoThrow).toHaveBeenCalledTimes(2);
+				});
+
+				it('shares one full scan between simultaneous agents:detect calls', async () => {
+					vi.mocked(execFileNoThrow).mockReset().mockResolvedValue(found);
+					const detect = handlers.get('agents:detect')!;
+
+					await Promise.all([detect({} as any, 'remote-1'), detect({} as any, 'remote-1')]);
+
+					// One probe per agent, plus the maestro-p launch test.
+					expect(execFileNoThrow).toHaveBeenCalledTimes(
+						agentCapabilities.AGENT_DEFINITIONS.length + 1
+					);
+				});
+
+				it('reports a probe killed at its deadline as a timeout, not an unreachable host', async () => {
+					vi.mocked(execFileNoThrow)
+						.mockReset()
+						.mockResolvedValue({ exitCode: 255, stdout: '', stderr: '', timedOut: true });
+
+					const claude = await handlers.get('agents:get')!({} as any, 'claude-code', 'remote-1');
+
+					expect(claude.error).toBe('Failed to connect: SSH connection timed out after 10s');
+					expect(vi.mocked(execFileNoThrow).mock.calls[0][3]).toEqual({ timeout: 10000 });
+				});
+			});
+
 			// Issue #2338: a probe that never ran must not mark providers not_installed.
 			describe('failed probes (issue #2338)', () => {
 				const SECRET = 'sk-remote-env-secret';
```

**File**: `src/__tests__/main/ipc/handlers/autorun.test.ts` (modified, +18/-8)
```diff
@@ -109,6 +109,7 @@ const {
 	mockMkdirRemote,
 	mockDeleteRemote,
 	mockListTreeRemote,
+	mockReadManyFilesRemote,
 } = vi.hoisted(() => ({
 	mockReadDirRemote: vi.fn(),
 	mockReadFileRemote: vi.fn(),
@@ -117,11 +118,13 @@ const {
 	mockMkdirRemote: vi.fn(),
 	mockDeleteRemote: vi.fn(),
 	mockListTreeRemote: vi.fn(),
+	mockReadManyFilesRemote: vi.fn(),
 }));
 
 vi.mock('../../../../main/utils/remote-fs', () => ({
 	readDirRemote: mockReadDirRemote,
 	readFileRemote: mockReadFileRemote,
+	readManyFilesRemote: mockReadManyFilesRemote,
 	writeFileRemote: mockWriteFileRemote,
 	existsRemote: mockExistsRemote,
 	mkdirRemote: mockMkdirRemote,
@@ -896,26 +899,33 @@ describe('autorun IPC handlers', () => {
 			expect(result.unreadable.sort()).toEqual(['../escape', 'locked']);
 		});
 
-		it('reads remote documents over SSH', async () => {
-			mockReadFileRemote.mockImplementation(async (remotePath: string) =>
-				remotePath === '/remote/folder/doc.md'
-					? { success: true, data: '- [x] done\n- [ ] todo' }
-					: { success: false, error: 'No such file' }
+		it('reads all remote documents in one batched SSH read', async () => {
+			mockReadManyFilesRemote.mockImplementation(async (remotePaths: string[]) =>
+				remotePaths.map((remotePath) =>
+					remotePath === '/remote/folder/doc.md'
+						? { success: true, data: '- [x] done\n- [ ] todo' }
+						: { success: false, error: 'No such file' }
+				)
 			);
 
 			const handler = handlers.get('autorun:countTasks');
 			const result = await handler!(
 				{} as any,
 				'/remote/folder',
-				['doc', 'missing'],
+				['../escape', 'doc', 'missing'],
 				'ssh-remote-1',
 				'doc'
 			);
 
 			expect(result.counts).toEqual({ doc: { completed: 1, total: 2 } });
-			expect(result.unreadable).toEqual(['missing']);
+			expect(result.unreadable).toEqual(['../escape', 'missing']);
 			expect(result.capturedContent).toBe('- [x] done\n- [ ] todo');
-			expect(mockReadFileRemote).toHaveBeenCalledWith('/remote/folder/doc.md', sampleSshRemote);
+			expect(mockReadManyFilesRemote).toHaveBeenCalledTimes(1);
+			expect(mockReadManyFilesRemote).toHaveBeenCalledWith(
+				['/remote/folder/doc.md', '/remote/folder/missing.md'],
+				sampleSshRemote
+			);
+			expect(mockReadFileRemote).not.toHaveBeenCalled();
 			expect(fs.readFile).not.toHaveBeenCalled();
 		});
 
```

**File**: `src/__tests__/main/utils/concurrency.test.ts` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+import { describe, expect, it, vi } from 'vitest';
+import { createSingleFlight } from '../../../main/utils/concurrency';
+
+describe('createSingleFlight', () => {
+	it('shares a running call per key and starts a new one after it settles', async () => {
+		const share = createSingleFlight<string>();
+		const start = vi.fn(async () => 'done');
+
+		await expect(
+			Promise.all([share('a', start), share('a', start), share('b', start)])
+		).resolves.toEqual(['done', 'done', 'done']);
+		expect(start).toHaveBeenCalledTimes(2);
+
+		await share('a', start);
+		expect(start).toHaveBeenCalledTimes(3);
+	});
+
+	it('rejects every sharer and does not remember the failure', async () => {
+		const share = createSingleFlight<string>();
+		const fail = vi.fn(async (): Promise<string> => {
+			throw new Error('down');
+		});
+
+		const settled = await Promise.allSettled([share('a', fail), share('a', fail)]);
+		expect(settled.map((s) => s.status)).toEqual(['rejected', 'rejected']);
+		await expect(share('a', async () => 'up')).resolves.toBe('up');
+	});
+});
```

**File**: `src/__tests__/main/utils/execFile.test.ts` (modified, +24/-0)
```diff
@@ -871,11 +871,34 @@ describe('execFile.ts', () => {
 				});
 
 				expect(result.exitCode).toBe('ETIMEDOUT');
+				expect(result.timedOut).toBe(true);
 				expect(result.stderr).toContain('ETIMEDOUT');
 				expect(result.stderr).toContain('30000ms');
 				expect(result.stdout).toBe('partial');
 			});
 
+			it('flags a timeout when the killed process exits with a code of its own', async () => {
+				// ssh traps SIGTERM and exits 255.
+				const error = Object.assign(new Error('Command failed'), {
+					killed: true,
+					code: 255,
+					stdout: '',
+					stderr: '',
+				});
+				mockExecFile.mockImplementation(
+					(_cmd: string, _args: readonly string[], _options: any, callback?: any) => {
+						if (callback) callback(error, '', '');
+						return {} as any;
+					}
+				);
+
+				const { execFileNoThrow } = await import('../../../main/utils/execFile');
+				const result = await execFileNoThrow('ssh', ['host'], undefined, { timeout: 1000 });
+
+				expect(result.exitCode).toBe(255);
+				expect(result.timedOut).toBe(true);
+			});
+
 			it('should NOT return ETIMEDOUT for maxBuffer kills', async () => {
 				const error = new Error('maxBuffer exceeded') as any;
 				error.killed = true;
@@ -896,6 +919,7 @@ describe('execFile.ts', () => {
 				const result = await execFileNoThrow('cat', ['bigfile'], undefined, { timeout: 30000 });
 
 				expect(result.exitCode).toBe('ERR_CHILD_PROCESS_STDIO_MAXBUFFER');
+				expect(result.timedOut).toBeUndefined();
 				expect(result.stderr).not.toContain('ETIMEDOUT');
 			});
 
```

**File**: `src/__tests__/main/utils/remote-fs.test.ts` (modified, +82/-2)
```diff
@@ -15,9 +15,10 @@ import {
 	bulkStatFileInSubdirsRemote,
 	listTreeRemote,
 	deleteManyRemote,
-	__resetHostLimitersForTest,
+	readManyFilesRemote,
 	type RemoteFsDeps,
 } from '../../../main/utils/remote-fs';
+import { __resetSshHostLimitersForTest } from '../../../main/utils/ssh-host-limiter';
 import type { SshRemoteConfig } from '../../../shared/types';
 import type { ExecResult } from '../../../main/utils/execFile';
 
@@ -1476,7 +1477,7 @@ describe('remote-fs', () => {
 	// (agent spawn, terminal, git) until cloudflared rate-limits.
 	describe('per-host SSH concurrency limit', () => {
 		beforeEach(() => {
-			__resetHostLimitersForTest();
+			__resetSshHostLimitersForTest();
 		});
 
 		/** execSsh stub whose resolution is deferred until release() is called. */
@@ -1577,6 +1578,85 @@ describe('remote-fs', () => {
 		});
 	});
 
+	describe('readManyFilesRemote', () => {
+		/** Answer a batched read the way the remote loop does, from `files`. */
+		function remoteWith(files: Record<string, string>): { deps: RemoteFsDeps; commands: string[] } {
+			const commands: string[] = [];
+			const deps: RemoteFsDeps = {
+				execSsh: vi.fn().mockImplementation(async (_cmd: string, args: string[]) => {
+					const command = args[args.length - 1];
+					commands.push(command);
+					const marker = /__MAESTRO_EOF_[0-9a-f-]+__/.exec(command)![0];
+					const paths = [...command.split("' sh ")[1].matchAll(/'([^']*)'/g)].map((m) => m[1]);
+					const stdout = paths
+						.map((p) => `${files[p] ?? ''}\n${marker}${p in files ? 0 : 1}\n`)
+						.join('');
+					return { stdout, stderr: '', exitCode: 0 } satisfies ExecResult;
+				}),
+				buildSshArgs: vi.fn().mockReturnValue(['testuser@dev.example.com']),
+			};
+			return { deps, commands };
+		}
+
+		it('reads every file in one command and returns contents exactly as stored', async () => {
+			const files = {
+				'/docs/a.md': '# A\n\n- [ ] one\n',
+				'/docs/b.md': 'no final newline',
+				'/docs/empty.md': '',
+			};
+			const { deps, commands } = remoteWith(files);
+
+			const results = await readManyFilesRemote(Object.keys(files), baseConfig, deps);
+
+			expect(commands).toHaveLength(1);
+			expect(results).toEqual(Object.values(files).map((data) => ({ success: true, data })));
+		});
+
+		it('fails only the file that cannot be read', async () => {
+			const { deps } = remoteWith({ '/docs/a.md': 'a', '/docs/c.md': 'c' });
+
+			const results = await readManyFilesRemote(
+				['/docs/a.md', '/docs/gone.md', '/docs/c.md'],
+				baseConfig,
+				deps
+			);
+
+			expect(results).toEqual([
+				{ success: true, data: 'a' },
+				{ success: false, error: 'Failed to read file: /docs/gone.md' },
+				{ success: true, data: 'c' },
+			]);
+		});
+
+		it('splits a large set into chunks and keeps input order', async () => {
+			const files = Object.fromEntries(
+				Array.from({ length: 250 }, (_, i) => [`/docs/${i}.md`, `doc ${i}`])
+			);
+			const { deps, commands } = remoteWith(files);
+
+			const results = await readManyFilesRemote(Object.keys(files), baseConfig, deps);
+
+			expect(commands).toHaveLength(3);
+			expect(results.map((r) => r.data)).toEqual(Object.values(files));
+		});
+
+		it('fails the whole chunk on a lost connection without retrying file by file', async () => {
+			const deps = createMockDeps({ stdout: '', stderr: 'Host key failed', exitCode: 255 });
+
+			const results = await readManyFilesRemote(['/a.md', '/b.md'], baseConfig, deps);
+
+			expect(deps.execSsh).toHaveBeenCalledTimes(1);
+			expect(results.map((r) => r.success)).toEqual([false, false]);
+			expect(results[0].error).toContain('Host key failed');
+		});
+
+		it('sends no command for an empty list', async () => {
+			const { deps, commands } = remoteWith({});
+			expect(await readManyFilesRemote([], baseConfig, deps)).toEqual([]);
+			expect(commands).toHaveLength(0);
+		});
+	});
+
 	describe('deleteManyRemote', () => {
 		const ok: ExecResult = { stdout: '', stderr: '', exitCode: 0 };
 
```

---

### Incident Patch 3: `1f8a868e` (2026-12-28)
**Commit Message**: fix(web): send Mark as Unread from the browser to the desktop

A mark made in the browser was only written there, so the next tabs_changed
frame, in which the desktop still said read, cleared it. The tab menu, the
unread toggle and the palette command now go through the new
web:requestMarkTabUnread, over the desktop's existing updateSessionConfig
callback. The toggle sends the read direction too. A dot cleared by looking
at the tab stays local.

The desktop can answer before it sends the frame that shows the mark, so
holdUnreadMarks() keeps older frames from clearing it. The hold ends when a
frame shows the mark, when the request fails, or 2 seconds after the desktop
took it, and the last frame's value then wins.

**File**: `CLAUDE.md` (modified, +2/-2)
```diff
@@ -326,8 +326,8 @@ Grep-verified 2026-11-05 (`npm run docs:verify` re-checks every path). This is t
 - **Rendering raw terminal output (ANSI):** `useAnsiConverter(theme)` in `src/renderer/hooks/ui/useAnsiConverter.ts` for the theme-aware `ansi-to-html` converter, then `getCachedAnsiHtml(text, theme.id, converter)` in `src/renderer/utils/textProcessing.ts` to convert, sanitize (DOMPurify), and cache.
 - **Any CLI verb that can move the Maestro view:** `resolveBackgroundFlag()` (CLI side) / `readBackgroundField()` (handler side) in `src/shared/focusPlacement.ts`.
 - **Repairing a client's tab selection after its tabs changed under it:** `getValidTabSelection()` in `src/renderer/utils/tabHelpers/index.ts`
-- **Settling a desktop tab frame (`tabs_changed`) against what a browser user changed:** `reconcileTabInventory(session, frame, { lastFrame, isActiveAgent })` in `src/renderer/utils/tabHelpers/inventorySync.ts`.
-- **Renaming or starring an AI tab from the browser:** `renameTabThroughDesktop()`, `starTabThroughDesktop()` in `src/renderer/services/desktopTabEdit.ts`, only behind `isWebDesktop()`.
+- **Settling a desktop tab frame (`tabs_changed`) against what a browser user changed:** `reconcileTabInventory(session, frame, { lastFrame, isActiveAgent, heldUnreadTabIds })` in `src/renderer/utils/tabHelpers/inventorySync.ts`.
+- **Renaming, starring, or marking an AI tab read / unread from the browser:** `renameTabThroughDesktop()`, `starTabThroughDesktop()`, `markTabUnreadThroughDesktop()` in `src/renderer/services/desktopTabEdit.ts`, only behind `isWebDesktop()`.
 - **Making a tab the visible one:** the four `*FocusFields` helpers in `src/renderer/utils/tabHelpers/focusFields.ts` (`aiTabFocusFields`, `fileTabFocusFields`, `browserTabFocusFields`, `terminalTabFocusFields`), re-exported from `tabHelpers`.
 - **Record view for one table row:** `<RecordDetailModal>` in `src/renderer/components/ui/RecordDetailModal.tsx`.
 - **A dropdown that picks one of many options by typing (filterable select):** `<FilterableSelect>` in `src/renderer/components/ui/FilterableSelect.tsx`
```

**File**: `docs/agent-guides/CANONICAL-UTILITIES.md` (modified, +2/-2)
```diff
@@ -288,8 +288,8 @@ Grep-verified 2026-11-05 (`npm run docs:verify` checks that every path below sti
 - **Filing GitHub feedback (check gh, search, +1, submit):** the service functions in `src/main/feedback/index.ts` (`checkFeedbackGhAuth`, `searchFeedbackIssues`, `subscribeFeedbackIssue`, `submitFeedbackConversation`, `buildFeedbackConversationPrompt`). The `feedback:*` IPC handlers and the WS bridge (`maestro-cli feedback`) are both thin wrappers over them, so the CLI files the byte-identical issue the Send Feedback modal does. Wire contract, category aliases and attachment limits are in `src/shared/feedback.ts`. Do NOT put feedback logic back inside `ipcMain.handle` bodies - that is what made it unreachable from the CLI.
 - **Any CLI verb that can move the Maestro view:** `resolveBackgroundFlag()` (CLI side) / `readBackgroundField()` (handler side) in `src/shared/focusPlacement.ts`. **Focus belongs to the human operator**: an agent may create a surface, it may not decide the human should be looking at it. `background: true` means the active AGENT does not change AND the active TAB inside any agent does not change - the surface is still created and addressable, so "created but invisible" is a different bug. **The flag is ADDITIVE: only one verb's default changed.** `open-file`, `open-terminal`, `open-browser`, `tab new`, `dispatch` (the plain `send_command` path, which selects the target agent "for visual feedback"), `create-agent`, `create-worktree` and `switch-mode` all still focus when the flag is absent; `refresh-auto-run` is background by default (CLI side only, `--focus` to switch), because its focusing default only moved the view when the target was off screen, so every unflagged refresh from a Cue script or agent turn pulled the user away; `dispatch --new-tab` is still background-by-default with `--focus`, which is also its pre-existing behaviour. `focus-agent`, `send --tab`, `open` and `open-graph` exist TO move the view and carry no flag at all - a full-window overlay whose only effect IS being looked at has no background reading. `refresh-files` accepts `--background` and IGNORES it (`ALREADY_QUIET_VERBS` / `isAlreadyQuietVerb`): it renders no notice and moves no selection, so there is nothing to suppress, but commander rejects an unknown option, and one verb that refused the flag would turn "pass `--background` unless the user asked to be taken there" from a rule into a lookup table. A verb belongs on that list only while it moves nothing; the moment it grows a notice or a selection it moves into `CLI_BACKGROUND_DEFAULTS` and the flag starts meaning something, with no call site changing. `readBackgroundField` is an OPT-IN - only a literal `true` counts. **Never write `message.background !== false` in a handler**: that reads an absent field as an opt-in and silently stops the verb from focusing, breaking every existing caller at once. Defaults are keyed by VERB, not message, because `tab new --prompt` and `dispatch --new-tab` share `new_ai_tab_with_prompt` and disagree. `--no-switch` on `open-file` is NOT a spelling of `--background`: it stays on the current agent but still activates the tab there, while `--background` changes nothing rendered anywhere (both may be passed; background wins). On the renderer, background placement is simply not spreading a focus patch - `createTab({ activate: false })`, `addTerminalTab(s, tab, { activate: false })`, `handleOpenFileTab(file, { activate: false })`. **A verb that fans out into a second message must CARRY its resolved bit, not let the second message re-resolve**: `create-worktree --background <msg>` created the agent quietly and was then yanked to it one message later, because the follow-on `send_command` re-resolved as `dispatch`, which focuses. **`--background` never costs the work, only the trip**: `refresh-auto-run --background` still re-reads the documents (for a non-active agent, doing nothing IS the refresh - the loader effect reads the folder fresh on switch), and it drops only the success flash, which confirms an action the USER took and not one an agent took. See [CLI-UI-PARITY.md → Focus belongs to the human](docs/agent-guides/CLI-UI-PARITY.md#focus-belongs-to-the-human---background----focus).
 - **Repairing a client's tab selection after its tabs changed under it:** `getValidTabSelection(session, previous?)` in `src/renderer/utils/tabHelpers/index.ts`. Which tab is in front belongs to each client, but the tabs it points at are shared: another client can close any of them. It returns the selection fields checked against the tabs the session now holds, and drops a selection whose tab is gone. Pass `previous`, the client's session before the change: if the AI tab in front is the one that closed, focus moves to its neighbor through the same `closedAiTabFocusPatch()` that `closeTab()` uses. Web-Desktop needs this for its OWN closes, which the desktop performs and the browser learns of from the `tabs_changed` inventory sync in `useRemoteIntegrat
```

**File**: `docs/agent-guides/WEB-MOBILE.md` (modified, +11/-8)
```diff
@@ -148,17 +148,20 @@ These rules keep the clients in sync:
   leaves the desktop free to save the conversation again, and closing the last
   tab in both clients would mint two different replacement ids. Failed delivery
   preserves the browser tab and draft and shows a retryable error.
-- **A name or star made in the browser goes through the desktop too.**
-  `renameTabThroughDesktop()` and `starTabThroughDesktop()`
-  (`src/renderer/services/desktopTabEdit.ts`) show the edit at once, send it
-  through `web.requestRenameTab` / `web.requestStarTab`, and put the old value
-  back if the desktop refuses. Automatic tab names use the same path. A snooze
-  does NOT reach the desktop, so its tab comes back with the next frame.
+- **A name, star or unread mark made in the browser goes through the desktop
+  too.** `renameTabThroughDesktop()`, `starTabThroughDesktop()` and
+  `markTabUnreadThroughDesktop()` (`src/renderer/services/desktopTabEdit.ts`)
+  show the edit at once, send it through `web.requestRenameTab` /
+  `web.requestStarTab` / `web.requestMarkTabUnread`, and put the old value back
+  if the desktop refuses. Automatic tab names use the same path. A dot cleared
+  by looking at the tab stays local. A snooze does NOT reach the desktop, so its
+  tab comes back with the next frame.
 - **A `tabs_changed` frame is the whole inventory, not a list of changes.** It is
   sent when any tab of the agent changes, so `reconcileTabInventory()`
   (`src/renderer/utils/tabHelpers/inventorySync.ts`) compares it with the last
-  frame, and keeps this client's read state, names and stars when the desktop
-  only repeated its old values.
+  frame, and keeps this client's names, stars and cleared dots when the desktop
+  only repeated its old values. The desktop can always clear a dot, except while
+  an unread mark made here is on its way (`holdUnreadMarks()`).
 - **Focus the composer INSIDE the tap, never when the round trip answers.** iOS
   raises the on-screen keyboard only for a `focus()` that runs in the user
   gesture's own call stack. Deferred into a `.then()`, the caret moves and the
```

**File**: `src/__tests__/main/ipc/handlers/web.test.ts` (modified, +2/-0)
```diff
@@ -104,6 +104,7 @@ describe('web handlers', () => {
 			requestCloseTab: vi.fn().mockResolvedValue(true),
 			requestRenameTab: vi.fn().mockResolvedValue({ success: true }),
 			requestStarTab: vi.fn().mockResolvedValue({ success: true }),
+			requestMarkTabUnread: vi.fn().mockResolvedValue({ success: true }),
 			broadcastSessionStateChange: vi.fn(),
 			getWebClientCount: vi.fn().mockReturnValue(1),
 			getSecurityToken: vi.fn().mockReturnValue('mock-security-token'),
@@ -224,6 +225,7 @@ describe('web handlers', () => {
 	describe.each([
 		['web:requestRenameTab', 'requestRenameTab', 'New name'],
 		['web:requestStarTab', 'requestStarTab', true],
+		['web:requestMarkTabUnread', 'requestMarkTabUnread', false],
 	] as const)('%s', (channel, method, value) => {
 		it('returns the answer of the desktop, a refusal included', async () => {
 			const handler = registeredHandlers.get(channel);
```

**File**: `src/__tests__/main/preload/web.test.ts` (modified, +8/-1)
```diff
@@ -70,13 +70,14 @@ describe('Web Preload API', () => {
 			});
 		});
 
-		describe('requestRenameTab and requestStarTab', () => {
+		describe('requestRenameTab, requestStarTab and requestMarkTabUnread', () => {
 			it('forward the edit to the desktop and return its answer', async () => {
 				const answer = { success: false, error: 'Tab not found: tab-1' };
 				mockInvoke.mockResolvedValue(answer);
 
 				await expect(api.requestRenameTab('session-123', 'tab-1', 'New')).resolves.toBe(answer);
 				await expect(api.requestStarTab('session-123', 'tab-1', true)).resolves.toBe(answer);
+				await expect(api.requestMarkTabUnread('session-123', 'tab-1', false)).resolves.toBe(answer);
 
 				expect(mockInvoke).toHaveBeenCalledWith(
 					'web:requestRenameTab',
@@ -85,6 +86,12 @@ describe('Web Preload API', () => {
 					'New'
 				);
 				expect(mockInvoke).toHaveBeenCalledWith('web:requestStarTab', 'session-123', 'tab-1', true);
+				expect(mockInvoke).toHaveBeenCalledWith(
+					'web:requestMarkTabUnread',
+					'session-123',
+					'tab-1',
+					false
+				);
 			});
 		});
 
```

**File**: `src/__tests__/main/web-server/WebServer.test.ts` (modified, +14/-0)
```diff
@@ -260,6 +260,20 @@ describe('WebServer listening socket errors', () => {
 		vi.restoreAllMocks();
 	});
 
+	it('marks a tab unread through the session config callback', async () => {
+		const server = new WebServer(0);
+		const updateSessionConfig = vi.fn().mockResolvedValue({ success: true });
+		server.setUpdateSessionConfigCallback(updateSessionConfig);
+
+		expect(await server.requestMarkTabUnread('session-1', 'tab-1', false)).toEqual({
+			success: true,
+		});
+		expect(updateSessionConfig).toHaveBeenCalledWith('session-1', {
+			tabId: 'tab-1',
+			hasUnread: false,
+		});
+	});
+
 	// A failed accept() (MAESTRO-19C: `accept UNKNOWN` on Windows) is emitted as
 	// 'error' on the http server. Fastify removes its own listener once listen()
 	// resolves, so without one of ours the emit throws into uncaughtException.
```

**File**: `src/__tests__/renderer/components/QuickActionsModal/commands/commandBuilders.test.ts` (modified, +8/-5)
```diff
@@ -492,10 +492,13 @@ describe('QuickActions command builders', () => {
 		});
 	});
 
-	it('stars through the desktop in the browser', async () => {
+	it.each([
+		['toggleStarTab', 'requestStarTab'],
+		['markTabUnread', 'requestMarkTabUnread'],
+	])('runs %s through the desktop in the browser', async (commandId, method) => {
 		runtimeMocks.isWebDesktop.mockReturnValueOnce(true);
-		const requestStarTab = vi.fn().mockResolvedValue({ success: true });
-		Object.assign(window.maestro.web, { requestStarTab });
+		const request = vi.fn().mockResolvedValue({ success: true });
+		Object.assign(window.maestro.web, { [method]: request });
 		const session = createMockSession({
 			id: 's1',
 			activeTabId: 'tab-1',
@@ -513,9 +516,9 @@ describe('QuickActions command builders', () => {
 			flashCopiedToClipboard: vi.fn(),
 		});
 
-		await commands.find((a) => a.id === 'toggleStarTab')!.action();
+		await commands.find((a) => a.id === commandId)!.action();
 
-		expect(requestStarTab).toHaveBeenCalledWith('s1', 'tab-1', true);
+		expect(request).toHaveBeenCalledWith('s1', 'tab-1', true);
 		expect(setSessionsHere).not.toHaveBeenCalled();
 	});
 
```

**File**: `src/__tests__/renderer/hooks/tabs/internal/useAITabHandlers.test.ts` (modified, +15/-0)
```diff
@@ -139,6 +139,21 @@ describe('useAITabHandlers', () => {
 		expect(session.activeTabId).toBe('ai-2');
 	});
 
+	it('sends an unread mark made in the browser to the desktop', async () => {
+		setupSession({ id: 'session-1', aiTabs: [createMockAITab({ id: 'ai-1' })] });
+		runtimeMocks.isWebDesktop.mockReturnValue(true);
+		const requestMarkTabUnread = vi.fn().mockResolvedValue({ success: true });
+		Object.assign(window.maestro.web, { requestMarkTabUnread });
+		const { result } = renderHook(() => useAITabHandlers());
+
+		await act(async () => {
+			result.current.handleTabMarkUnread('ai-1');
+		});
+
+		expect(requestMarkTabUnread).toHaveBeenCalledWith('session-1', 'ai-1', true);
+		expect(getSession().aiTabs[0].hasUnread).toBe(true);
+	});
+
 	it('sends browser stars and names to the desktop', async () => {
 		setupSession({
 			id: 'session-1',
```

#### Recent Merged Pull Requests:
- **PR #2545** (2026-12-31): Merge main into rc (History default for new tabs, CI for the merge queue) (@pedramamini)
- **PR #2542** (2026-12-31): ci: prepare rc for the merge queue (@pedramamini)
- **PR #2541** (2026-12-31): ci: prepare main for the merge queue (@pedramamini)
- **PR #2539** (2026-12-31): docs: cut CLAUDE.md turn-1 bloat by 79% and deduplicate CONTRIBUTING.md (@jSydorowicz21)
- **PR #2538** (2026-12-31): fix(snooze): keep the reply of a turn that ends while its tab sleeps (@pedramamini)
- **PR #2537** (2026-12-31): feat(scripts): universal CLI PR screenshot uploader for agents (@jSydorowicz21)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
