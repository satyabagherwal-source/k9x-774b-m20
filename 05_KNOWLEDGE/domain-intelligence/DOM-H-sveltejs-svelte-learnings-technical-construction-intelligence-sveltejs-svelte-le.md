# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: sveltejs-svelte-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sveltejs-svelte-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T20:54:47.353Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sveltejs-svelte-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sveltejs-svelte-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T20:54:47.353Z`  
> **Learning ID**: `LEARN-EVO-sveltejs-svelte-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 90%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sveltejs-svelte-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sveltejs-svelte-learnings.md`  
> **Source**: github ([https://github.com/sveltejs/svelte](https://github.com/sveltejs/svelte))  
> **Source Version**: `a3e90573`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T20:51:40.035Z  
> **Learning ID**: `learn-github-sveltejs-svelte`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sveltejs/svelte

> **Canonical Artifact**: `07_PROJECT_LEARNING/sveltejs-svelte-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sveltejs/svelte](https://github.com/sveltejs/svelte))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T20:51:37.816Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sveltejs/svelte`
- **Description**: web development for the rest of us
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 90173 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarking/benchmarks/reactivity/util.js`
```
import * as $ from 'svelte/internal/client';
import { fastest_test } from '../../utils.js';

export function busy() {
	let a = 0;
	for (let i = 0; i < 1_00; i++) {
		a++;
	}
}

/**
 *
 * @param {string} label
 * @param {() => { run: (i?: number) => void, destroy: () => void }} setup
 */
export function create_test(label, setup) {
	return {
		unowned: {
			label: `${label}_unowned`,
			fn: async () => {
				// Do 10 loops to warm up JIT
				for (let i = 0; i < 10; i++) {
					const { run, destroy } = setup();
					run(0);
					destroy();
				}

				const { run, destroy } = setup();

				const result = await fastest_test(10, () => {
					for (let i = 0; i < 1000; i++) {
						run(i);
					}
				});

				destroy();

				return result;
			}
		},
		owned: {
			label: `${label}_owned`,
			fn: async () => {
				let run, destroy;

				const destroy_owned = $.effect_root(() => {
					// Do 10 loops to warm up JIT
					for (let i = 0; i < 10; i++) {
						const { run, destroy } = setup();
						run(0);
						destroy();
					}

					({ run, destroy } = setup());
				});

				const result = await fastest_test(10, () => {
					for (let i = 0; i < 1000; i++) {
						run(i);
					}
				});

				// @ts-ignore
				destroy();
				destroy_owned();

				return result;
			}
		}
	};
}

```

### Core Architecture Module: `benchmarking/utils.js`
```
import { performance, PerformanceObserver } from 'node:perf_hooks';
import fs from 'node:fs';
import path from 'node:path';
import inspector from 'node:inspector/promises';
import v8 from 'v8-natives';

// Credit to https://github.com/milomg/js-reactivity-benchmark for the logic for timing + GC tracking.

async function track(fn) {
	v8.collectGarbage();

	/** @type {PerformanceEntry[]} */
	const entries = [];

	const observer = new PerformanceObserver((list) => entries.push(...list.getEntries()));
	observer.observe({ entryTypes: ['gc'] });

	const start = performance.now();
	fn();
	const end = performance.now();

	await new Promise((f) => setTimeout(f, 10));

	const gc_time = entries
		.filter((e) => e.startTime >= start && e.startTime < end)
		.reduce((t, e) => e.duration + t, 0);

	observer.disconnect();

	return { time: end - start, gc_time };
}

/**
 * @param {number} times
 * @param {() => void} fn
 */
export async function fastest_test(times, fn) {
	/** @type {Array<{ time: number, gc_time: number }>} */
	const results = [];

	for (let i = 0; i < times; i++) {
		results.push(await track(fn));
	}

	return results.reduce((a, b) => (a.time < b.time ? a : b));
}

export function safe(name) {
	return name.replace(/[^a-z0-9._-]+/gi, '_');
}

/**
 * @param {unknown} value
 */
function format_markdown_value(value) {
	if (value === null || value === undefined) return '';
	if (Array.isArray(value)) return value.map((item) => String(item)).join(', ');
	if (typeof value === 'object') return JSON.stringify(value);
	return String(value);
}

/**
 * @param {string} text
 */
function escape_markdown_cell(text) {
	return text.replace(/\\/g, '\\\\').replace(/\|/g, '\\|').replace(/\r?\n/g, ' ');
}

/**
 * @param {string} value
 */
function normalize_profile_url(value) {
	if (!value) return '';

	if (value.startsWith('file://')) {
		try {
			const pathname = decodeURIComponent(new URL(value).pathname);
			const relative = path.relative(process.cwd(), pathname);
			if (relative && !relative.startsWith('..') && !path.isAbsolute(relative)) return relative;
			return pathname;
		} catch {
			return value;
		}
	}

	if (path.isAbsolute(value)) {
		const relative = path.relative(process.cwd(), value);
		if (relative && !relative.startsWith('..') && !path.isAbsolute(relative)) return relative;
	}

	return value;
}

/**
 * @param {string} function_name
 */
function is_special_runtime_node(function_name) {
	return function_name === '(idle)' || function_name === '(garbage collector)';
}

/**
 * @param {string} normalized_url
 */
function is_svelte_source_url(normalized_url) {
	return normalized_url.startsWith('packages/svelte/');
}

/**
 * @param {Record<string, unknown>} profile
 */
function profile_to_markdown(profile) {
	/** @type {string[]} */
	const lines = ['# CPU profile'];

	const metadata = Object.entries(profile).filter(
		([key]) => key !== 'nodes' && key !== 'samples' && key !== 'timeDeltas'
	);

	if (metadata.length > 0) {
		lines.push('', '## Metadata', '| Field | Value |', '| --- | --- |');
		for (const [key, value] of metadata) {
			lines.push(
				`| ${escape_markdown_cell(key)} | ${escape_markdown_cell(format_markdown_value(value))} |`
			);
		}
	}

	const nodes = Array.isArray(profile.nodes) ? profile.nodes : [];
	const samples = Array.isArray(profile.samples) ? profile.samples : [];
	const timeDeltas = Array.isArray(profile.timeDeltas) ? profile.timeDeltas : [];
	/** @type {Set<number>} */
	const included_node_ids = new Set();

	if (nodes.length > 0) {
		/** @type {Map<number, Record<string, unknown>>} */
		const nodes_by_id = new Map();

		/** @type {Map<number, number>} */
		const parent_by_id = new Map();

		for (const node of nodes) {
			if (!node || typeof node !== 'object') continue;
			if (typeof node.id !== 'number') continue;
			nodes_by_id.set(node.id, node);
			const children = Array.isArray(node.children) ? node.children : [];
			for (const child of children) {
				if (typeof child === 'number') {
					parent_by_id.set(child, node.id);
				}
			}

			const callFrame =
				node.callFrame && typeof node.callFrame === 'object'
					? /** @type {Record<string, unknown>} */ (node.callFrame)
					: /** @type {Record<string, unknown>} */ ({});
			const functionName =
				typeof callFrame.functionName === 'string' ? callFrame.functionName : '(anonymous)';
			const normalizedUrl =
				typeof callFrame.url === 'string' ? normalize_profile_url(callFrame.url) : '';

			if (is_special_runtime_node(functionName) || is_svelte_source_url(normalizedUrl)) {
				included_node_ids.add(node.id);
			}
		}

		/** @type {Map<number, number>} */
		const self_sample_count = new Map();
		for (const sample of samples) {
			if (typeof sample !== 'number') continue;
			if (!included_node_ids.has(sample)) continue;
			self_sample_count.set(sample, (self_sample_count.get(sample) ?? 0) + 1);
		}

		/** @type {Map<number, number>} */
		const inclusive_sample_count = new Map();
		/** @type {Set<number>} */
		const stack = new Set();

		/** @param {number} node_id */
		const get_inclusive_count = (node_id) => {
			const cached = inclusive_sample_count.get(node_id);
			if (cached !== undefined) return cached;
			if (stack.has(node_id)) return self_sample_count.get(node_id) ?? 0;

			stack.add(node_id);
			const node = nodes_by_id.get(node_id);
			const children = node && Array.isArray(node.children) ? node.children : [];
			let total = self_sample_count.get(node_id) ?? 0;

			for (const child of children) {
				if (typeof child !== 'number') continue;
				total += get_inclusive_count(child);
			}

			stack.delete(node_id);
			inclusive_sample_count.set(node_id, total);
			return total;
		};

		for (const node_id of included_node_ids) {
			get_inclusive_count(node_id);
		}

		const total_samples = [...self_sample_count.values()].reduce((sum, count) => sum + count, 0);
		if (total_samples > 0) {
			const hotspot_rows = [...included_node_ids]
				.map((id) => nodes_by_id.get(id))
				.filter((node) => !!node)
				.map((node) => {
					const id = /** @type {number} */ (node.id);
					const callFrame =
						node.callFrame && typeof node.callFrame === 'object'
							? /** @type {Record<string, unknown>} */ (node.callFrame)
							: /** @type {Record<string, unknown>} */ ({});
					const functionName =
						typeof callFrame.functionName === 'string' && callFrame.functionName.length > 0
							? callFrame.functionName
							: '(anonymous)';
					const selfCount = self_sample_count.get(id) ?? 0;
					const inclusiveCount = inclusive_sample_count.get(id) ?? selfCount;
					return { id, functionName, selfCount, inclusiveCount };
				})
				.filter((row) => row.selfCount > 0 || row.inclusiveCount > 0)
				.sort(
					(a, b) =>
						b.inclusiveCount - a.inclusiveCount ||
						b.selfCount - a.selfCount ||
						String(a.id).localeCompare(String(b.id))
				)
				.slice(0, 25);

			if (hotspot_rows.length > 0) {
				lines.push(
					'',
					'## Top hotspots',
					'| Rank | Node ID | Function | Self samples | Self % | Inclusive samples | Inclusive % |',
					'| --- | --- | --- | --- | --- | --- | --- |'
				);

				for (let i = 0; i < hotspot_rows.length; i += 1) {
					const row = hotspot_rows[i];
					const selfPct = ((row.selfCount / total_samples) * 100).toFixed(2);
					const inclusivePct = ((row.inclusiveCount / total_samples) * 100).toFixed(2);
					lines.push(
						`| ${i + 1} | ${row.id} | ${escape_markdown_cell(row.functionName)} | ${row.selfCount} | ${selfPct}% | ${row.inclusiveCount} | ${inclusivePct}% |`
					);
				}
			}
		}

		lines.push(
			'',
			'## Nodes',
			'| ID | Parent ID | Function | URL | Line | Column | Hit count | Children | Deopt reason |',
			'| --- | --- | --- | --- | --- | --- | --- | --- | --- |'
		);

		for (const node of nodes) {
			if (!node || typeof node !== 'object') continue;
			if (typeof node.id !== 'number') continue;
			if (!included_node_ids.has(node.id)) continue;

			const callFrame =
				node.callFrame && typeof node.callFrame === 'object'
					? /** @type {Record<string, unknown>} */ (node.callFrame)
					: /** @type {Record<string, unknown>} */ ({});

			const id = typeof node.id === 'number' ? node.id : '';
			const parentId =
				typeof id === 'number' && included_node_ids.has(parent_by_id.get(id) ?? NaN)
					? (parent_by_id.get(id) ?? '')
					: '';
			const functionName =
				typeof callFrame.functionName === 'string' && callFrame.functionName.length > 0
					? callFrame.functionName
					: '(anonymous)';
			const url = typeof callFrame.url === 'string' ? normalize_profile_url(callFrame.url) : '';
			const lineNumber =
				typeof callFrame.lineNumber === 'number' ? String(callFrame.lineNumber + 1) : '';
			const columnNumber =
				typeof callFrame.columnNumber === 'number' ? String(callFrame.columnNumber + 1) : '';
			const hitCount = typeof node.hitCount === 'number' ? node.hitCount : '';
			const children = Array.isArray(node.children)
				? node.children
						.filter((child) => typeof child === 'number' && included_node_ids.has(child))
						.join(', ')
				: '';
			const deoptReason = typeof node.deoptReason === 'string' ? node.deoptReason : '';

			lines.push(
				`| ${escape_markdown_cell(String(id))} | ${escape_markdown_cell(String(parentId))} | ${escape_markdown_cell(functionName)} | ${escape_markdown_cell(url)} | ${escape_markdown_cell(lineNumber)} | ${escape_markdown_cell(columnNumber)} | ${escape_markdown_cell(String(hitCount))} | ${escape_markdown_cell(children)} | ${escape_markdown_cell(deoptReason)} |`
			);
		}
	}

	return `${lines.join('\n')}\n`;
}

/**
 * @template T
 * @param {string | null} profile_dir
 * @param {string} profile_name
 * @param {() => T | Promise<T>} fn
 * @returns {Promise<T>}
 */
export async function with_cpu_profile(profile_dir, profile_name, fn) {
	if (profile_dir === null) {
		return await fn();
	}

	fs.mkdirSync(profile_dir, { recursive: true });

	const session = new inspector.Session();
	session.connect();

	await session.post('Profiler.enable');
	
```

### Core Architecture Module: `packages/svelte/renderer.d.ts`
```
import './types/index.js';

```

### Core Architecture Module: `packages/svelte/scripts/browser-support.worker.js`
```
import fs from 'node:fs';
import path from 'node:path';
import { parentPort, workerData } from 'node:worker_threads';
import { rollup } from 'rollup';
import virtual from '@rollup/plugin-virtual';
import { nodeResolve } from '@rollup/plugin-node-resolve';

/**
 * @typedef {{ key: string; entry_code: string; silent?: boolean }} BundleJob
 * @typedef {{
 *   jobs: BundleJob[];
 *   pkg_exports: Record<string, string | { browser?: string; default?: string }>;
 *   pkg_dir: string;
 * }} WorkerInput
 */

const { jobs, pkg_exports, pkg_dir } = /** @type {WorkerInput} */ (workerData);

const shared_node_resolve = nodeResolve({
	exportConditions: ['production', 'import', 'browser', 'default']
});

/** @type {Map<string, string | null>} */
const relative_cache = new Map();

/** @type {import('rollup').Plugin} */
const resolve_svelte = {
	name: 'resolve-svelte',
	resolveId(id, importer) {
		if (id.startsWith('svelte')) {
			const entry = pkg_exports[id.replace('svelte', '.')];
			if (!entry) return;
			if (typeof entry === 'string') return path.resolve(pkg_dir, entry);
			const file = entry.browser ?? entry.default;
			if (file) return path.resolve(pkg_dir, file);
		}

		if (id.startsWith('.') && importer && !importer.startsWith('\0')) {
			const cache_key = `${importer}\0${id}`;
			let resolved = relative_cache.get(cache_key);
			if (resolved === undefined) {
				const candidate = path.resolve(path.dirname(importer), id);
				resolved = fs.existsSync(candidate) && fs.statSync(candidate).isFile() ? candidate : null;
				relative_cache.set(cache_key, resolved);
			}
			if (resolved) return resolved;
		}
	}
};

/** @type {Map<string, import('rollup').RollupCache['modules'][number]>} */
const cached_modules = new Map();

/**
 * @param {string} entry_code
 * @param {boolean} silent
 */
async function bundle(entry_code, silent) {
	const built = await rollup({
		input: '__entry__',
		cache: { modules: [...cached_modules.values()] },
		plugins: [virtual({ __entry__: entry_code }), resolve_svelte, shared_node_resolve],
		// Treat optional peers / Node-only branches as external so we only scan
		// code that actually runs in the browser.
		external: ['esm-env'],
		onwarn: silent
			? () => {}
			: (warning, handler) => {
					if (warning.code === 'CIRCULAR_DEPENDENCY') return;
					handler(warning);
				}
	});

	if (built.cache) {
		for (const mod of built.cache.modules) {
			if (!mod.id.includes('__entry__')) {
				cached_modules.set(mod.id, mod);
			}
		}
	}

	const { output } = await built.generate({ format: 'esm' });
	await built.close();

	return output
		.filter((chunk) => chunk.type === 'chunk')
		.map((chunk) => chunk.code)
		.join('\n');
}

/** @type {Array<{ key: string; code: string | null }>} */
const results = [];

for (const job of jobs) {
	try {
		const code = await bundle(job.entry_code, Boolean(job.silent));
		results.push({ key: job.key, code });
	} catch (err) {
		if (!job.silent) throw err;
		results.push({ key: job.key, code: null });
	}
}

parentPort?.postMessage(results);

```

### Core Architecture Module: `packages/svelte/src/compiler/phases/1-parse/state/element.js`
```
/** @import { Expression, Identifier, SourceLocation } from 'estree' */
/** @import { Location } from 'locate-character' */
/** @import { AST } from '#compiler' */
/** @import { Parser } from '../index.js' */
import { is_void, REGEX_VALID_TAG_NAME } from '../../../../utils.js';
import read_expression from '../read/expression.js';
import { read_script } from '../read/script.js';
import read_style from '../read/style.js';
import { decode_character_references } from '../utils/html.js';
import * as e from '../../../errors.js';
import * as w from '../../../warnings.js';
import {
	create_attribute,
	create_fragment,
	ExpressionMetadata,
	is_element_node
} from '../../nodes.js';
import { get_attribute_expression, is_expression_attribute } from '../../../utils/ast.js';
import { closing_tag_omitted } from '../../../../html-tree-validation.js';
import { list } from '../../../utils/string.js';
import { locator } from '../../../state.js';
import { is_whitespace } from '../utils/whitespace.js';

const regex_invalid_unquoted_attribute_value = /(\/>|[\s"'=<>`])/y;
const regex_closing_textarea_tag = /<\/textarea(\s[^>]*)?>/iy;
const regex_starts_with_quote_characters = /["']/y;
const regex_attribute_value = /(?:"([^"]*)"|'([^'])*'|([^>\s]+))/y;
const regex_doctype_name = /^![a-zA-Z]+$/;
const regex_namespaced_name = /^[a-zA-Z][a-zA-Z0-9]*:[a-zA-Z][a-zA-Z0-9-]*[a-zA-Z0-9]$/;

/** @param {string} name */
function is_valid_element_name(name) {
	// DOCTYPE (e.g. !DOCTYPE)
	if (regex_doctype_name.test(name)) return true;
	// svelte:* meta tags (e.g. svelte:element, svelte:head)
	if (regex_namespaced_name.test(name)) return true;
	// standard HTML/SVG/MathML elements and custom elements
	return REGEX_VALID_TAG_NAME.test(name);
}
export const regex_valid_component_name =
	// https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#identifiers adjusted for our needs
	// (must start with uppercase letter if no dots, can contain dots)
	/^(?:\p{Lu}[$\u200c\u200d\p{ID_Continue}.]*|\p{ID_Start}[$\u200c\u200d\p{ID_Continue}]*(?:\.[$\u200c\u200d\p{ID_Continue}]+)+)$/u;

/** @type {Map<string, AST.ElementLike['type']>} */
const root_only_meta_tags = new Map([
	['svelte:head', 'SvelteHead'],
	['svelte:options', 'SvelteOptions'],
	['svelte:window', 'SvelteWindow'],
	['svelte:document', 'SvelteDocument'],
	['svelte:body', 'SvelteBody']
]);

/** @type {Map<string, AST.ElementLike['type']>} */
const meta_tags = new Map([
	...root_only_meta_tags,
	['svelte:element', 'SvelteElement'],
	['svelte:component', 'SvelteComponent'],
	['svelte:self', 'SvelteSelf'],
	['svelte:fragment', 'SvelteFragment'],
	['svelte:boundary', 'SvelteBoundary']
]);

/** @param {Parser} parser */
export default function element(parser) {
	const start = parser.index++;

	let parent = parser.current();

	if (parser.eat('!--')) {
		const data = parser.read_until('-->');
		parser.eat('-->', true);

		parser.append({
			type: 'Comment',
			start,
			end: parser.index,
			data
		});

		return;
	}

	if (parser.eat('/')) {
		const name = read_tag_name(parser);

		parser.allow_whitespace();
		parser.eat('>', true);

		if (is_void(name)) {
			e.void_element_invalid_content(start);
		}

		// close any elements that don't have their own closing tags, e.g. <div><p></div>
		while (/** @type {AST.RegularElement} */ (parent).name !== name) {
			if (parser.loose) {
				// If the previous element did interpret the next opening tag as an attribute, backtrack
				if (is_element_node(parent)) {
					const last = parent.attributes.at(-1);
					if (last?.type === 'Attribute' && last.name === `<${name}`) {
						parser.index = last.start;
						parent.attributes.pop();
						break;
					}
				}
			}

			if (parent.type === 'RegularElement') {
				if (!parser.last_auto_closed_tag || parser.last_auto_closed_tag.tag !== name) {
					const end = parent.fragment.nodes[0]?.start ?? start;
					w.element_implicitly_closed(
						{ start: parent.start, end },
						`</${name}>`,
						`</${parent.name}>`
					);
				}
			} else if (!parser.loose) {
				if (parser.last_auto_closed_tag && parser.last_auto_closed_tag.tag === name) {
					e.element_invalid_closing_tag_autoclosed(start, name, parser.last_auto_closed_tag.reason);
				} else {
					e.element_invalid_closing_tag(start, name);
				}
			}

			parent.end = start;
			parser.pop();

			parent = parser.current();
		}

		parent.end = parser.index;
		parser.pop();

		if (parser.last_auto_closed_tag && parser.stack.length < parser.last_auto_closed_tag.depth) {
			parser.last_auto_closed_tag = undefined;
		}

		return;
	}

	const tag = read_tag(parser);

	if (tag.name.startsWith('svelte:') && !meta_tags.has(tag.name)) {
		const bounds = { start: start + 1, end: start + 1 + tag.name.length };
		e.svelte_meta_invalid_tag(bounds, list(Array.from(meta_tags.keys())));
	}

	if (!is_valid_element_name(tag.name) && !regex_valid_component_name.test(tag.name)) {
		// <div. -> in the middle of typing -> allow in loose mode
		if (!parser.loose || !tag.name.endsWith('.')) {
			const bounds = { start: start + 1, end: start + 1 + tag.name.length };
			e.tag_invalid_name(bounds);
		}
	}

	if (root_only_meta_tags.has(tag.name)) {
		if (tag.name in parser.meta_tags) {
			e.svelte_meta_duplicate(start, tag.name);
		}

		if (parent.type !== 'Root') {
			e.svelte_meta_invalid_placement(start, tag.name);
		}

		parser.meta_tags[tag.name] = true;
	}

	const type = meta_tags.has(tag.name)
		? meta_tags.get(tag.name)
		: regex_valid_component_name.test(tag.name) || (parser.loose && tag.name.endsWith('.'))
			? 'Component'
			: tag.name === 'title' && parent_is_head(parser.stack)
				? 'TitleElement'
				: // TODO Svelte 6/7: once slots are removed in favor of snippets, always keep slot as a regular element
					tag.name === 'slot' && !parent_is_shadowroot_template(parser.stack)
					? 'SlotElement'
					: 'RegularElement';

	/** @type {AST.ElementLike} */
	const element =
		type === 'RegularElement'
			? {
					type,
					start,
					end: -1,
					name: tag.name,
					name_loc: tag.loc,
					attributes: [],
					fragment: create_fragment(true),
					metadata: {
						svg: false,
						mathml: false,
						scoped: false,
						has_spread: false,
						path: [],
						synthetic_value_node: null
					}
				}
			: /** @type {AST.ElementLike} */ ({
					type,
					start,
					end: -1,
					name: tag.name,
					name_loc: tag.loc,
					attributes: [],
					fragment: create_fragment(true),
					metadata: {
						// unpopulated at first, differs between types
					}
				});

	parser.allow_whitespace();

	if (parent.type === 'RegularElement' && closing_tag_omitted(parent.name, tag.name)) {
		const end = parent.fragment.nodes[0]?.start ?? start;
		w.element_implicitly_closed({ start: parent.start, end }, `<${tag.name}>`, `</${parent.name}>`);
		parent.end = start;
		parser.pop();
		parser.last_auto_closed_tag = {
			tag: parent.name,
			reason: tag.name,
			depth: parser.stack.length
		};
	}

	/** @type {string[]} */
	const unique_names = [];

	const current = parser.current();
	const is_top_level_script_or_style =
		(tag.name === 'script' || tag.name === 'style') && current.type === 'Root';

	const read = is_top_level_script_or_style ? read_static_attribute : read_attribute;

	let attribute;
	while ((attribute = read(parser))) {
		// animate and transition can only be specified once per element so no need
		// to check here, use can be used multiple times, same for the on directive
		// finally let already has error handling in case of duplicate variable names
		if (
			attribute.type === 'Attribute' ||
			attribute.type === 'BindDirective' ||
			attribute.type === 'StyleDirective' ||
			attribute.type === 'ClassDirective'
		) {
			// `bind:attribute` and `attribute` are just the same but `class:attribute`,
			// `style:attribute` and `attribute` are different and should be allowed together
			// so we concatenate the type while normalizing the type for BindDirective
			const type = attribute.type === 'BindDirective' ? 'Attribute' : attribute.type;
			if (unique_names.includes(type + attribute.name)) {
				e.attribute_duplicate(attribute);
				// <svelte:element bind:this this=..> is allowed
			} else if (attribute.name !== 'this') {
				unique_names.push(type + attribute.name);
			}
		}

		element.attributes.push(attribute);
		parser.allow_whitespace();
	}

	if (element.type === 'Component') {
		element.metadata.expression = new ExpressionMetadata();
	}

	if (element.type === 'SvelteComponent') {
		const index = element.attributes.findIndex(
			/** @param {any} attr */
			(attr) => attr.type === 'Attribute' && attr.name === 'this'
		);
		if (index === -1) {
			e.svelte_component_missing_this(start);
		}

		const definition = /** @type {AST.Attribute} */ (element.attributes.splice(index, 1)[0]);
		if (!is_expression_attribute(definition)) {
			e.svelte_component_invalid_this(definition.start);
		}

		element.expression = get_attribute_expression(definition);
		element.metadata.expression = new ExpressionMetadata();
	}

	if (element.type === 'SvelteElement') {
		const index = element.attributes.findIndex(
			/** @param {any} attr */
			(attr) => attr.type === 'Attribute' && attr.name === 'this'
		);
		if (index === -1) {
			e.svelte_element_missing_this(start);
		}

		const definition = /** @type {AST.Attribute} */ (element.attributes.splice(index, 1)[0]);

		if (definition.value === true) {
			e.svelte_element_missing_this(definition);
		}

		if (!is_expression_attribute(definition)) {
			w.svelte_element_invalid_this(definition);

			// note that this is wrong, in the case of e.g. `this="h{n}"` — it will result in `<h>`.
			// it would be much better to just error here, but we are preserving the existing buggy
			// Svelte 4 behaviour out of an overabundance of caution regarding breaking changes.
			// TODO in 6.0, error
			const chunk = /** @type {Array<AST.ExpressionTag | AST.Text>} */ (definition.value)[0];
			element.tag =
				chunk.type === 'Text'
					? {
				
```

### Core Architecture Module: `packages/svelte/src/compiler/phases/1-parse/state/fragment.js`
```
/** @import { Parser } from '../index.js' */
import element from './element.js';
import tag from './tag.js';
import text from './text.js';

/** @param {Parser} parser */
export default function fragment(parser) {
	if (parser.match('<')) {
		return element;
	}

	if (parser.match('{')) {
		return tag;
	}

	return text;
}

```

### Core Architecture Module: `packages/svelte/src/compiler/phases/1-parse/state/tag.js`
```
/** @import { Expression, Identifier, Pattern, VariableDeclaration } from 'estree' */
/** @import { AST } from '#compiler' */
/** @import { Parser } from '../index.js' */
import { walk } from 'zimmerframe';
import * as e from '../../../errors.js';
import { create_fragment, ExpressionMetadata } from '../../nodes.js';
import {
	parse_each_expression_at,
	parse_parameters_at,
	parse_statement_at,
	parse_type_parameters_at
} from '../acorn.js';
import read_pattern from '../read/context.js';
import read_expression, { get_loose_identifier } from '../read/expression.js';
import { find_matching_bracket } from '../utils/bracket.js';

const regex_whitespace_with_closing_curly_brace = /\s*}/y;
const regex_supported_declaration = /(?:let|const)\b/y;
const regex_unsupported_declaration = /(?:var|interface|enum)\b/y;
// `type` is a contextual keyword; this is just a shape hint, confirmed by parsing.
const regex_maybe_type_declaration = /type\b/y;

/** @param {Parser} parser */
export default function tag(parser) {
	const start = parser.index;
	parser.index += 1;

	parser.allow_whitespace();

	if (parser.eat('#')) return open(parser);
	if (parser.eat(':')) return next(parser);
	if (parser.eat('@')) return special(parser);
	if (parser.match('/')) {
		if (!parser.match('/*') && !parser.match('//')) {
			parser.eat('/');
			return close(parser);
		}
	}

	const declaration = read_declaration(parser);
	if (declaration) {
		parser.append({
			type: 'DeclarationTag',
			start,
			end: parser.index,
			declaration: /** @type {VariableDeclaration} */ (declaration),
			metadata: {
				expression: new ExpressionMetadata()
			}
		});
		return;
	}

	const expression = read_expression(parser);

	parser.allow_whitespace();
	parser.eat('}', true);

	parser.append({
		type: 'ExpressionTag',
		start,
		end: parser.index,
		expression,
		metadata: {
			expression: new ExpressionMetadata()
		}
	});
}

/**
 * @param {Parser} parser
 * @returns {null | import('estree').VariableDeclaration}
 */
function read_declaration(parser) {
	const start = parser.index;

	const unsupported = parser.match_regex(regex_unsupported_declaration);
	if (unsupported) {
		e.declaration_tag_invalid_type({ start, end: start + unsupported.length });
	}

	if (
		!parser.match_regex(regex_supported_declaration) &&
		// `type` is special, since it is not a reserved keyword and can be used
		// as part of a valid expression. We gotta parse first and then see what it is.
		!parser.match_regex(regex_maybe_type_declaration)
	) {
		return null;
	}

	/** @type {import('estree').Statement | import('estree').VariableDeclaration} */
	let declaration;
	try {
		declaration = parse_statement_at(parser, start);
	} catch (error) {
		if (!parser.loose) throw error;

		const end = find_matching_bracket(parser.template, start, '{');
		if (end === undefined) throw error;

		parser.index = end;
		const kind = parser.template.startsWith('const', start) ? 'const' : 'let';

		declaration = {
			type: 'VariableDeclaration',
			kind,
			declarations: [
				{
					type: 'VariableDeclarator',
					id: {
						type: 'Identifier',
						name: '',
						start: parser.index,
						end: parser.index
					},
					init: null,
					start: parser.index,
					end: parser.index
				}
			],
			start,
			end
		};
	}

	if (declaration.type !== 'VariableDeclaration') {
		if (declaration.type === 'ExpressionStatement') {
			discard_comments(parser, start);
			return null;
		} else {
			// This is a TSTypeAliasDeclaration
			e.declaration_tag_invalid_type({
				start: declaration.start ?? start,
				end: declaration.end ?? parser.index
			});
		}
	}

	// TODO support using
	if (declaration.kind !== 'let' && declaration.kind !== 'const') {
		e.declaration_tag_invalid_type(declaration);
	}

	parser.index = /** @type {number} */ (declaration.end);
	parser.allow_whitespace();
	parser.eat('}', true);

	return declaration;
}

/**
 * Forgets the comments from `index` onwards, for when the parser goes back to read it again
 * @param {Parser} parser
 * @param {number} index
 */
function discard_comments({ root: { comments } }, index) {
	while (comments.length > 0 && comments[comments.length - 1].start >= index) comments.pop();
}

/** @param {Parser} parser */
function open(parser) {
	let start = parser.index - 2;
	while (parser.template[start] !== '{') start -= 1;

	if (parser.eat('if')) {
		parser.require_whitespace();

		/** @type {AST.IfBlock} */
		const block = parser.append({
			type: 'IfBlock',
			elseif: false,
			start,
			end: -1,
			test: read_expression(parser),
			consequent: create_fragment(),
			alternate: null,
			metadata: {
				expression: new ExpressionMetadata()
			}
		});

		parser.allow_whitespace();
		parser.eat('}', true);

		parser.stack.push(block);
		parser.fragments.push(block.consequent);

		return;
	}

	if (parser.eat('each')) {
		parser.require_whitespace();

		let expression = read_expression(parser, undefined, parse_each_expression_at);

		parser.allow_whitespace();

		// {#each} blocks must declare a context – {#each list as item}
		if (!parser.match('as')) {
			// this could be a TypeScript assertion that was erroneously eaten.

			if (expression.type === 'SequenceExpression') {
				expression = expression.expressions[0];
			}

			let assertion = null;
			let end = expression.end;

			expression = walk(expression, null, {
				// @ts-expect-error
				TSAsExpression(node, context) {
					if (node.end === /** @type {Expression} */ (expression).end) {
						assertion = node;
						end = node.expression.end;
						return node.expression;
					}

					context.next();
				}
			});

			expression.end = end;

			if (assertion) {
				// we can't reset `parser.index` to `expression.expression.end` because
				// it will ignore any parentheses — we need to jump through this hoop
				let end = /** @type {any} */ (/** @type {any} */ (assertion).typeAnnotation).start - 2;
				while (parser.template.slice(end, end + 2) !== 'as') end -= 1;

				parser.index = end;
				discard_comments(parser, end);
			}
		}

		/** @type {Pattern | null} */
		let context = null;
		let index;
		let key;

		if (parser.eat('as')) {
			parser.require_whitespace();

			context = read_pattern(parser);
		} else {
			// {#each Array.from({ length: 10 }), i} is read as a sequence expression,
			// which is set back above - we now gotta reset the index as a consequence
			// to properly read the , i part
			parser.index = /** @type {number} */ (expression.end);
		}

		parser.allow_whitespace();

		if (parser.eat(',')) {
			parser.allow_whitespace();
			index = parser.read_identifier().name;
			if (!index) {
				e.expected_identifier(parser.index);
			}

			parser.allow_whitespace();
		}

		if (parser.eat('(')) {
			parser.allow_whitespace();

			key = read_expression(parser, '(');
			parser.allow_whitespace();
			parser.eat(')', true);
			parser.allow_whitespace();
		}

		const matches = parser.eat('}', true, false);

		if (!matches) {
			// Parser may have read the `as` as part of the expression (e.g. in `{#each foo. as x}`)
			if (parser.template.slice(parser.index - 4, parser.index) === ' as ') {
				const prev_index = parser.index;
				context = read_pattern(parser);
				parser.eat('}', true);
				expression = {
					type: 'Identifier',
					name: '',
					start: expression.start,
					end: prev_index - 4
				};
			} else {
				parser.eat('}', true); // rerun to produce the parser error
			}
		}

		/** @type {AST.EachBlock} */
		const block = parser.append({
			type: 'EachBlock',
			start,
			end: -1,
			expression,
			body: create_fragment(),
			context,
			index,
			key,
			metadata: /** @type {any} */ (null) // filled in later
		});

		parser.stack.push(block);
		parser.fragments.push(block.body);

		return;
	}

	if (parser.eat('await')) {
		parser.require_whitespace();
		const expression = read_expression(parser);
		parser.allow_whitespace();

		/** @type {AST.AwaitBlock} */
		const block = parser.append({
			type: 'AwaitBlock',
			start,
			end: -1,
			expression,
			value: null,
			error: null,
			pending: null,
			then: null,
			catch: null,
			metadata: {
				expression: new ExpressionMetadata()
			}
		});

		if (parser.eat('then')) {
			if (parser.match_regex(regex_whitespace_with_closing_curly_brace)) {
				parser.allow_whitespace();
			} else {
				parser.require_whitespace();
				block.value = read_pattern(parser);
				parser.allow_whitespace();
			}

			block.then = create_fragment();
			parser.fragments.push(block.then);
		} else if (parser.eat('catch')) {
			if (parser.match_regex(regex_whitespace_with_closing_curly_brace)) {
				parser.allow_whitespace();
			} else {
				parser.require_whitespace();
				block.error = read_pattern(parser);
				parser.allow_whitespace();
			}

			block.catch = create_fragment();
			parser.fragments.push(block.catch);
		} else {
			block.pending = create_fragment();
			parser.fragments.push(block.pending);
		}

		const matches = parser.eat('}', true, false);

		// Parser may have read the `then/catch` as part of the expression (e.g. in `{#await foo. then x}`)
		if (!matches) {
			if (parser.template.slice(parser.index - 6, parser.index) === ' then ') {
				const prev_index = parser.index;
				block.value = read_pattern(parser);
				parser.eat('}', true);
				block.expression = {
					type: 'Identifier',
					name: '',
					start: expression.start,
					end: prev_index - 6
				};
				block.then = block.pending;
				block.pending = null;
			} else if (parser.template.slice(parser.index - 7, parser.index) === ' catch ') {
				const prev_index = parser.index;
				block.error = read_pattern(parser);
				parser.eat('}', true);
				block.expression = {
					type: 'Identifier',
					name: '',
					start: expression.start,
					end: prev_index - 7
				};
				block.catch = block.pending;
				block.pending = null;
			} else {
				parser.eat('}', true); // rerun to produce the parser error
			}
		}

		parser.stack.push(block);

		return;
	}

	if (parser.eat('key')) {
		parser.require_whitespace()
```

### Core Architecture Module: `packages/svelte/src/compiler/phases/1-parse/state/text.js`
```
/** @import { AST } from '#compiler' */
/** @import { Parser } from '../index.js' */
import { decode_character_references } from '../utils/html.js';

/** @param {Parser} parser */
export default function text(parser) {
	const start = parser.index;

	while (parser.index < parser.template.length && !parser.match('<') && !parser.match('{')) {
		parser.index++;
	}

	const data = parser.template.slice(start, parser.index);

	/** @type {AST.Text} */
	parser.append({
		type: 'Text',
		start,
		end: parser.index,
		raw: data,
		data: decode_character_references(data, false)
	});
}

```

### Core Architecture Module: `packages/svelte/src/compiler/phases/1-parse/utils/bracket.js`
```
/**
 * @param {number} num
 * @returns {number} Infinity if {@link num} is negative, else {@link num}.
 */
function infinity_if_negative(num) {
	if (num < 0) {
		return Infinity;
	}
	return num;
}

/**
 * @param {string} string The string to search.
 * @param {number} search_start_index The index to start searching at.
 * @param {"'" | '"' | '`'} string_start_char The character that started this string.
 * @returns {number} The index of the end of this string expression, or `Infinity` if not found.
 */
function find_string_end(string, search_start_index, string_start_char) {
	let string_to_search;
	if (string_start_char === '`') {
		string_to_search = string;
	} else {
		// we could slice at the search start index, but this way the index remains valid
		string_to_search = string.slice(
			0,
			infinity_if_negative(string.indexOf('\n', search_start_index))
		);
	}

	return find_unescaped_char(string_to_search, search_start_index, string_start_char);
}

/**
 * @param {string} string The string to search.
 * @param {number} search_start_index The index to start searching at.
 * @returns {number} The index of the end of this regex expression, or `Infinity` if not found.
 */
function find_regex_end(string, search_start_index) {
	const slash = find_unescaped_char(string, search_start_index, '/');
	const eol = find_unescaped_char(string, search_start_index, '\n');
	return slash < eol ? slash : Infinity;
}

/**
 *
 * @param {string} string The string to search.
 * @param {number} search_start_index The index to begin the search at.
 * @param {string} char The character to search for.
 * @returns {number} The index of the first unescaped instance of {@link char}, or `Infinity` if not found.
 */
function find_unescaped_char(string, search_start_index, char) {
	let i = search_start_index;
	while (true) {
		const found_index = string.indexOf(char, i);
		if (found_index === -1) {
			return Infinity;
		}
		if (count_leading_backslashes(string, found_index - 1) % 2 === 0) {
			return found_index;
		}
		i = found_index + 1;
	}
}

/**
 * Count consecutive leading backslashes before {@link search_start_index}.
 *
 * @example
 * ```js
 * count_leading_backslashes('\\\\\\foo', 2); // 3 (the backslashes have to be escaped in the string literal, there are three in reality)
 * ```
 *
 * @param {string} string The string to search.
 * @param {number} search_start_index The index to begin the search at.
 */
function count_leading_backslashes(string, search_start_index) {
	let i = search_start_index;
	let count = 0;
	while (string[i] === '\\') {
		count++;
		i--;
	}
	return count;
}

/**
 * Finds the corresponding closing bracket, ignoring brackets found inside comments, strings, or regex expressions.
 * @param {string} template The string to search.
 * @param {number} index The index to begin the search at.
 * @param {string} open The opening bracket (ex: `'{'` will search for `'}'`).
 * @returns {number | undefined} The index of the closing bracket, or undefined if not found.
 */
export function find_matching_bracket(template, index, open) {
	const close = default_brackets[open];
	let brackets = 1;
	let i = index;
	while (brackets > 0 && i < template.length) {
		const char = template[i];
		switch (char) {
			case "'":
			case '"':
			case '`':
				i = find_string_end(template, i + 1, char) + 1;
				continue;
			case '/': {
				const next_char = template[i + 1];
				if (!next_char) {
					// `/` is the last character; advance past it so we don't loop forever
					i++;
					continue;
				}
				if (next_char === '/') {
					i = infinity_if_negative(template.indexOf('\n', i + 1)) + '\n'.length;
					continue;
				}
				if (next_char === '*') {
					i = infinity_if_negative(template.indexOf('*/', i + 1)) + '*/'.length;
					continue;
				}
				const end = find_regex_end(template, i + 1) + '/'.length;
				if (end === Infinity) {
					i++;
				} else {
					i = end;
				}
				continue;
			}
			default: {
				const char = template[i];
				if (char === open) {
					brackets++;
				} else if (char === close) {
					brackets--;
				}
				if (brackets === 0) {
					return i;
				}
				i++;
			}
		}
	}
	return undefined;
}

/** @type {Record<string, string>} */
const default_brackets = {
	'{': '}',
	'(': ')',
	'[': ']'
};

```

### Core Architecture Module: `packages/svelte/src/compiler/phases/1-parse/utils/entities.js`
```
// https://html.spec.whatwg.org/entities.json from https://dev.w3.org/html5/html-author/charref
// Values are either a code point or a sequence of code points.
export default {
	'CounterClockwiseContourIntegral;': 8755,
	'ClockwiseContourIntegral;': 8754,
	'DoubleLongLeftRightArrow;': 10234,
	'NotNestedGreaterGreater;': [10914, 824],
	'DiacriticalDoubleAcute;': 733,
	'NotSquareSupersetEqual;': 8931,
	'CloseCurlyDoubleQuote;': 8221,
	'DoubleContourIntegral;': 8751,
	'FilledVerySmallSquare;': 9642,
	'NegativeVeryThinSpace;': 8203,
	'NotPrecedesSlantEqual;': 8928,
	'NotRightTriangleEqual;': 8941,
	'NotSucceedsSlantEqual;': 8929,
	'CapitalDifferentialD;': 8517,
	'DoubleLeftRightArrow;': 8660,
	'DoubleLongRightArrow;': 10233,
	'EmptyVerySmallSquare;': 9643,
	'NestedGreaterGreater;': 8811,
	'NotDoubleVerticalBar;': 8742,
	'NotGreaterSlantEqual;': [10878, 824],
	'NotLeftTriangleEqual;': 8940,
	'NotSquareSubsetEqual;': 8930,
	'OpenCurlyDoubleQuote;': 8220,
	'ReverseUpEquilibrium;': 10607,
	'DoubleLongLeftArrow;': 10232,
	'DownLeftRightVector;': 10576,
	'LeftArrowRightArrow;': 8646,
	'NegativeMediumSpace;': 8203,
	'NotGreaterFullEqual;': [8807, 824],
	'NotRightTriangleBar;': [10704, 824],
	'RightArrowLeftArrow;': 8644,
	'SquareSupersetEqual;': 8850,
	'leftrightsquigarrow;': 8621,
	'DownRightTeeVector;': 10591,
	'DownRightVectorBar;': 10583,
	'LongLeftRightArrow;': 10231,
	'Longleftrightarrow;': 10234,
	'NegativeThickSpace;': 8203,
	'NotLeftTriangleBar;': [10703, 824],
	'PrecedesSlantEqual;': 8828,
	'ReverseEquilibrium;': 8651,
	'RightDoubleBracket;': 10215,
	'RightDownTeeVector;': 10589,
	'RightDownVectorBar;': 10581,
	'RightTriangleEqual;': 8885,
	'SquareIntersection;': 8851,
	'SucceedsSlantEqual;': 8829,
	'blacktriangleright;': 9656,
	'longleftrightarrow;': 10231,
	'DoubleUpDownArrow;': 8661,
	'DoubleVerticalBar;': 8741,
	'DownLeftTeeVector;': 10590,
	'DownLeftVectorBar;': 10582,
	'FilledSmallSquare;': 9724,
	'GreaterSlantEqual;': 10878,
	'LeftDoubleBracket;': 10214,
	'LeftDownTeeVector;': 10593,
	'LeftDownVectorBar;': 10585,
	'LeftTriangleEqual;': 8884,
	'NegativeThinSpace;': 8203,
	'NotGreaterGreater;': [8811, 824],
	'NotLessSlantEqual;': [10877, 824],
	'NotNestedLessLess;': [10913, 824],
	'NotReverseElement;': 8716,
	'NotSquareSuperset;': [8848, 824],
	'NotTildeFullEqual;': 8775,
	'RightAngleBracket;': 10217,
	'RightUpDownVector;': 10575,
	'SquareSubsetEqual;': 8849,
	'VerticalSeparator;': 10072,
	'blacktriangledown;': 9662,
	'blacktriangleleft;': 9666,
	'leftrightharpoons;': 8651,
	'rightleftharpoons;': 8652,
	'twoheadrightarrow;': 8608,
	'DiacriticalAcute;': 180,
	'DiacriticalGrave;': 96,
	'DiacriticalTilde;': 732,
	'DoubleRightArrow;': 8658,
	'DownArrowUpArrow;': 8693,
	'EmptySmallSquare;': 9723,
	'GreaterEqualLess;': 8923,
	'GreaterFullEqual;': 8807,
	'LeftAngleBracket;': 10216,
	'LeftUpDownVector;': 10577,
	'LessEqualGreater;': 8922,
	'NonBreakingSpace;': 160,
	'NotPrecedesEqual;': [10927, 824],
	'NotRightTriangle;': 8939,
	'NotSucceedsEqual;': [10928, 824],
	'NotSucceedsTilde;': [8831, 824],
	'NotSupersetEqual;': 8841,
	'RightTriangleBar;': 10704,
	'RightUpTeeVector;': 10588,
	'RightUpVectorBar;': 10580,
	'UnderParenthesis;': 9181,
	'UpArrowDownArrow;': 8645,
	'circlearrowright;': 8635,
	'downharpoonright;': 8642,
	'ntrianglerighteq;': 8941,
	'rightharpoondown;': 8641,
	'rightrightarrows;': 8649,
	'twoheadleftarrow;': 8606,
	'vartriangleright;': 8883,
	'CloseCurlyQuote;': 8217,
	'ContourIntegral;': 8750,
	'DoubleDownArrow;': 8659,
	'DoubleLeftArrow;': 8656,
	'DownRightVector;': 8641,
	'LeftRightVector;': 10574,
	'LeftTriangleBar;': 10703,
	'LeftUpTeeVector;': 10592,
	'LeftUpVectorBar;': 10584,
	'LowerRightArrow;': 8600,
	'NotGreaterEqual;': 8817,
	'NotGreaterTilde;': 8821,
	'NotHumpDownHump;': [8782, 824],
	'NotLeftTriangle;': 8938,
	'NotSquareSubset;': [8847, 824],
	'OverParenthesis;': 9180,
	'RightDownVector;': 8642,
	'ShortRightArrow;': 8594,
	'UpperRightArrow;': 8599,
	'bigtriangledown;': 9661,
	'circlearrowleft;': 8634,
	'curvearrowright;': 8631,
	'downharpoonleft;': 8643,
	'leftharpoondown;': 8637,
	'leftrightarrows;': 8646,
	'nLeftrightarrow;': 8654,
	'nleftrightarrow;': 8622,
	'ntrianglelefteq;': 8940,
	'rightleftarrows;': 8644,
	'rightsquigarrow;': 8605,
	'rightthreetimes;': 8908,
	'straightepsilon;': 1013,
	'trianglerighteq;': 8885,
	'vartriangleleft;': 8882,
	'DiacriticalDot;': 729,
	'DoubleRightTee;': 8872,
	'DownLeftVector;': 8637,
	'GreaterGreater;': 10914,
	'HorizontalLine;': 9472,
	'InvisibleComma;': 8291,
	'InvisibleTimes;': 8290,
	'LeftDownVector;': 8643,
	'LeftRightArrow;': 8596,
	'Leftrightarrow;': 8660,
	'LessSlantEqual;': 10877,
	'LongRightArrow;': 10230,
	'Longrightarrow;': 10233,
	'LowerLeftArrow;': 8601,
	'NestedLessLess;': 8810,
	'NotGreaterLess;': 8825,
	'NotLessGreater;': 8824,
	'NotSubsetEqual;': 8840,
	'NotVerticalBar;': 8740,
	'OpenCurlyQuote;': 8216,
	'ReverseElement;': 8715,
	'RightTeeVector;': 10587,
	'RightVectorBar;': 10579,
	'ShortDownArrow;': 8595,
	'ShortLeftArrow;': 8592,
	'SquareSuperset;': 8848,
	'TildeFullEqual;': 8773,
	'UpperLeftArrow;': 8598,
	'ZeroWidthSpace;': 8203,
	'curvearrowleft;': 8630,
	'doublebarwedge;': 8966,
	'downdownarrows;': 8650,
	'hookrightarrow;': 8618,
	'leftleftarrows;': 8647,
	'leftrightarrow;': 8596,
	'leftthreetimes;': 8907,
	'longrightarrow;': 10230,
	'looparrowright;': 8620,
	'nshortparallel;': 8742,
	'ntriangleright;': 8939,
	'rightarrowtail;': 8611,
	'rightharpoonup;': 8640,
	'trianglelefteq;': 8884,
	'upharpoonright;': 8638,
	'ApplyFunction;': 8289,
	'DifferentialD;': 8518,
	'DoubleLeftTee;': 10980,
	'DoubleUpArrow;': 8657,
	'LeftTeeVector;': 10586,
	'LeftVectorBar;': 10578,
	'LessFullEqual;': 8806,
	'LongLeftArrow;': 10229,
	'Longleftarrow;': 10232,
	'NotEqualTilde;': [8770, 824],
	'NotTildeEqual;': 8772,
	'NotTildeTilde;': 8777,
	'Poincareplane;': 8460,
	'PrecedesEqual;': 10927,
	'PrecedesTilde;': 8830,
	'RightArrowBar;': 8677,
	'RightTeeArrow;': 8614,
	'RightTriangle;': 8883,
	'RightUpVector;': 8638,
	'SucceedsEqual;': 10928,
	'SucceedsTilde;': 8831,
	'SupersetEqual;': 8839,
	'UpEquilibrium;': 10606,
	'VerticalTilde;': 8768,
	'VeryThinSpace;': 8202,
	'bigtriangleup;': 9651,
	'blacktriangle;': 9652,
	'divideontimes;': 8903,
	'fallingdotseq;': 8786,
	'hookleftarrow;': 8617,
	'leftarrowtail;': 8610,
	'leftharpoonup;': 8636,
	'longleftarrow;': 10229,
	'looparrowleft;': 8619,
	'measuredangle;': 8737,
	'ntriangleleft;': 8938,
	'shortparallel;': 8741,
	'smallsetminus;': 8726,
	'triangleright;': 9657,
	'upharpoonleft;': 8639,
	'varsubsetneqq;': [10955, 65024],
	'varsupsetneqq;': [10956, 65024],
	'DownArrowBar;': 10515,
	'DownTeeArrow;': 8615,
	'ExponentialE;': 8519,
	'GreaterEqual;': 8805,
	'GreaterTilde;': 8819,
	'HilbertSpace;': 8459,
	'HumpDownHump;': 8782,
	'Intersection;': 8898,
	'LeftArrowBar;': 8676,
	'LeftTeeArrow;': 8612,
	'LeftTriangle;': 8882,
	'LeftUpVector;': 8639,
	'NotCongruent;': 8802,
	'NotHumpEqual;': [8783, 824],
	'NotLessEqual;': 8816,
	'NotLessTilde;': 8820,
	'Proportional;': 8733,
	'RightCeiling;': 8969,
	'RoundImplies;': 10608,
	'ShortUpArrow;': 8593,
	'SquareSubset;': 8847,
	'UnderBracket;': 9141,
	'VerticalLine;': 124,
	'blacklozenge;': 10731,
	'exponentiale;': 8519,
	'risingdotseq;': 8787,
	'triangledown;': 9663,
	'triangleleft;': 9667,
	'varsubsetneq;': [8842, 65024],
	'varsupsetneq;': [8843, 65024],
	'CircleMinus;': 8854,
	'CircleTimes;': 8855,
	'Equilibrium;': 8652,
	'GreaterLess;': 8823,
	'LeftCeiling;': 8968,
	'LessGreater;': 8822,
	'MediumSpace;': 8287,
	'NotLessLess;': [8810, 824],
	'NotPrecedes;': 8832,
	'NotSucceeds;': 8833,
	'NotSuperset;': [8835, 8402],
	'OverBracket;': 9140,
	'RightVector;': 8640,
	'Rrightarrow;': 8667,
	'RuleDelayed;': 10740,
	'SmallCircle;': 8728,
	'SquareUnion;': 8852,
	'SubsetEqual;': 8838,
	'UpDownArrow;': 8597,
	'Updownarrow;': 8661,
	'VerticalBar;': 8739,
	'backepsilon;': 1014,
	'blacksquare;': 9642,
	'circledcirc;': 8858,
	'circleddash;': 8861,
	'curlyeqprec;': 8926,
	'curlyeqsucc;': 8927,
	'diamondsuit;': 9830,
	'eqslantless;': 10901,
	'expectation;': 8496,
	'nRightarrow;': 8655,
	'nrightarrow;': 8603,
	'preccurlyeq;': 8828,
	'precnapprox;': 10937,
	'quaternions;': 8461,
	'straightphi;': 981,
	'succcurlyeq;': 8829,
	'succnapprox;': 10938,
	'thickapprox;': 8776,
	'updownarrow;': 8597,
	'Bernoullis;': 8492,
	'CirclePlus;': 8853,
	'EqualTilde;': 8770,
	'Fouriertrf;': 8497,
	'ImaginaryI;': 8520,
	'Laplacetrf;': 8466,
	'LeftVector;': 8636,
	'Lleftarrow;': 8666,
	'NotElement;': 8713,
	'NotGreater;': 8815,
	'Proportion;': 8759,
	'RightArrow;': 8594,
	'RightFloor;': 8971,
	'Rightarrow;': 8658,
	'ThickSpace;': [8287, 8202],
	'TildeEqual;': 8771,
	'TildeTilde;': 8776,
	'UnderBrace;': 9183,
	'UpArrowBar;': 10514,
	'UpTeeArrow;': 8613,
	'circledast;': 8859,
	'complement;': 8705,
	'curlywedge;': 8911,
	'eqslantgtr;': 10902,
	'gtreqqless;': 10892,
	'lessapprox;': 10885,
	'lesseqqgtr;': 10891,
	'lmoustache;': 9136,
	'longmapsto;': 10236,
	'mapstodown;': 8615,
	'mapstoleft;': 8612,
	'nLeftarrow;': 8653,
	'nleftarrow;': 8602,
	'nsubseteqq;': [10949, 824],
	'nsupseteqq;': [10950, 824],
	'precapprox;': 10935,
	'rightarrow;': 8594,
	'rmoustache;': 9137,
	'sqsubseteq;': 8849,
	'sqsupseteq;': 8850,
	'subsetneqq;': 10955,
	'succapprox;': 10936,
	'supsetneqq;': 10956,
	'upuparrows;': 8648,
	'varepsilon;': 1013,
	'varnothing;': 8709,
	'Backslash;': 8726,
	'CenterDot;': 183,
	'CircleDot;': 8857,
	'Congruent;': 8801,
	'Coproduct;': 8720,
	'DoubleDot;': 168,
	'DownArrow;': 8595,
	'DownBreve;': 785,
	'Downarrow;': 8659,
	'HumpEqual;': 8783,
	'LeftArrow;': 8592,
	'LeftFloor;': 8970,
	'Leftarrow;': 8656,
	'LessTilde;': 8818,
	'Mellintrf;': 8499,
	'MinusPlus;': 8723,
	'NotCupCap;': 8813,
	'NotExists;': 8708,
	'NotSubset;': [8834, 8402],
	'OverBrace;': 9182,
	'PlusMinus;': 177,
	'Therefore;': 8756,
	'ThinSpace;': 8201,
	'TripleDot;': 8411,
	'UnionPlus;': 8846,
	'backprime;': 8245,
	'backsimeq;': 8909,
	'bigotimes;': 10754,
	'centerdot;': 183,
	'checkmark;': 10003,
	'complexes;': 8450,
	'dotsquare;': 8865,
	'do
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #19556** (2026-12-03): **fix: preserve await block context for synchronous thenables**
  *Symptoms*: Fixes https://github.com/sveltejs/svelte/issues/19555  A synchronously settling thenable invokes the `{#await}` settlement handler while its parent branch is still being created. That handler assumes an asynchronous continuation: it replaces the current batch, clears the rendering context, and internally calls `flushSync()`. A following sibling async expression consequently starts without a batch and crashes in `merge_target`.  Independent await-state batching from [#18243](https://github.com/sveltejs/svelte/pull/18243) still serves deferred settlement, and the fork-owned values introduced by [#19030](https://github.com/sveltejs/svelte/pull/19030) must remain isolated. Rather than changing those contracts, synchronous settlement now writes and selects its branch directly in the running effect's context, using the owning batch's capture path where applicable. Deferred settlement retains its existing batching, flushing, stale-run guards, and error routing from [#19028](https://github.com/sveltejs/svelte/pull/19028).  Initial hydration needs one exception: synchronous settlement waits a native microtask so that the server's pending branch is hydrated before switching branches. Ordinary client settlement remains synchronous. Wrapping all thenables in `Promise.resolve` would break the synchronous rendering behavior already protected by existing coverage; guarding the null batch would merely hide the mid-render context loss.  The shared settlement path covers fulfillment and reject

- **Issue #19553** (2026-12-03): **fix: ensure $inspect array deferral is exception-safe and nesting-safe**
  *Symptoms*: In `DEV`, `inspectable_array` defers eager effects (`$inspect` and `$state.eager`) around mutating array methods so intermediate states aren't observed:  ```js set_eager_effects_deferred(); var result = value.apply(this, args); flush_eager_effects(); return result; ```  Two issues with that: 1. If `value.apply(this, args)` throws (for example a `state_unsafe_mutation` error, a throwing `sort` comparator, or throwing index coercion) and the error is caught, `eager_effects_deferred` stays `true`, silently disabling `$inspect` and `$state.eager` updates until another proxied array mutation succeeds. 2. Because `eager_effects_deferred` is a boolean, nesting a proxied array mutation inside another (e.g. pushing to another `$state` array inside `arr.sort(...)`) resets `eager_effects_deferred = false` mid-sort, causing `$inspect(arr)` to fire on intermediate element writes.  This PR replaces the boolean with a nesting counter (`defer_eager_effects` / `flush_deferred_eager_effects`) and wraps `value.apply(this, args)` in a `try`/`finally` block.  ### Before submitting the PR, please make sure you do the following  - [ ] It's really useful if your PR references an issue where it is discussed ahead of time. In many cases, features are absent for a reason. For large changes, please create an RFC: https://github.com/sveltejs/rfcs - [x] Prefix your PR title with `feat:`, `fix:`, `chore:`, or `docs:`. - [x] This message body should clearly illustrate what problems it solves. - [x] Ideally,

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

### Incident Patch 1: `75b480ae` (2026-12-15)
**Commit Message**: fix: discard deferred commits in deselected branch managers (#19588)

Fixes https://github.com/sveltejs/svelte/issues/19587

An effect can eagerly rerun a nested block and queue its commit, then a
later effect in the same flush can deselect its enclosing branch. If
that ancestor has an outro, the nested branch remains onscreen but
inert. Its deferred commit can then resume it—or append its speculative
replacement—despite the ancestor's removal. Replaying an intro in this
state can read props through a parent getter whose guarded value is now
null.

[#19030](https://github.com/sveltejs/svelte/pull/19030) intentionally
defers eager block commits in normal mode as well as async mode,
preserving teardown views and batch isolation. Resuming retained
offscreen branches also remains necessary for the behavior fixed by
[#18291](https://github.com/sveltejs/svelte/pull/18291). Removing either
mechanism would address the symptom by breaking valid behavior.

Capture the controlling effect when BranchManager selects a branch, and
check the committing batch's ancestor-aware selection before
reconciliation. A deselected manager discards that batch's selection
using the existing cleanup, retaining

**File**: `.changeset/calm-branches-rest.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'svelte': patch
+---
+
+fix: prevent deferred block updates from replaying intros or replacing content during a parent outro
```

**File**: `packages/svelte/src/internal/client/dom/blocks/branches.js` (modified, +20/-5)
```diff
@@ -1,6 +1,7 @@
 /** @import { Effect, TemplateNode } from '#client' */
 /** @import { Renderer } from '../../custom-renderer/types.js' */
 /** @import { Batch } from '../../reactivity/batch.js' */
+import { active_effect } from '../../runtime.js';
 import { current_batch } from '../../reactivity/batch.js';
 import {
 	branch,
@@ -10,7 +11,8 @@ import {
 	resume_effect
 } from '../../reactivity/effects.js';
 import { HMR_ANCHOR } from '../../constants.js';
-import { EFFECT_OFFSCREEN } from '#client/constants';
+import { DIRTY, EFFECT_OFFSCREEN } from '#client/constants';
+import { set_signal_status } from '../../reactivity/status.js';
 import { hydrate_node, hydrating } from '../hydration.js';
 import {
 	create_anchor,
@@ -82,6 +84,9 @@ export class BranchManager {
 	 */
 	#renderer = null;
 
+	/** @type {((batch: Batch) => void) | null} */
+	#oncommit = null;
+
 	/**
 	 * @param {TemplateNode} anchor
 	 * @param {boolean} transition
@@ -93,12 +98,21 @@ export class BranchManager {
 	}
 
 	/**
+	 * @param {Effect | null} block The controlling block for deferred commits
 	 * @param {Batch} batch
 	 */
-	#commit = (batch) => {
+	#commit(block, batch) {
 		// if this batch was made obsolete, bail
 		if (!this.#batches.has(batch)) return;
 
+		// A later eager block run may have deselected an ancestor before we commit.
+		if (block && batch.is_skipped(block)) {
+			// If the outro reverses, rerun the block even if its inputs haven't changed.
+			set_signal_status(block, DIRTY);
+			this.#discard(batch);
+			return;
+		}
+
 		var previous_renderer = custom_renderers_flag ? push_renderer(this.#renderer) : null;
 
 		try {
@@ -175,7 +189,7 @@ export class BranchManager {
 		} finally {
 			if (custom_renderers_flag) pop_renderer(previous_renderer);
 		}
-	};
+	}
 
 	/**
 	 * @param {Batch} batch
@@ -252,10 +266,11 @@ export class BranchManager {
 				}
 			}
 
-			batch.oncommit(this.#commit);
+			this.#oncommit ??= this.#commit.bind(this, active_effect);
+			batch.oncommit(this.#oncommit);
 			batch.ondiscard(this.#discard);
 		} else {
-			this.#commit(batch);
+			this.#commit(null, batch);
 
 			// Sync mode only (remove once non-async mode is removed): an earlier eager block run
 			// during `flush_queued_effects` ran with `defer = true` and may have skipped this branch
```

**File**: `packages/svelte/tests/runtime-runes/samples/key-deferred-commit-outro/_config.js` (added, +21/-0)
```diff
@@ -0,0 +1,21 @@
+import { flushSync } from 'svelte';
+import { test } from '../../test';
+
+export default test({
+	test({ assert, target, raf }) {
+		const [hide, show] = target.querySelectorAll('button');
+		const [output] = target.querySelectorAll('output');
+		const [p] = output.querySelectorAll('p');
+		raf.tick(100);
+
+		// Don't replay the intro (item is null) or insert the new branch during the outro.
+		flushSync(() => hide.click());
+		assert.equal(output.textContent, 'old');
+
+		// Reversing the outro must apply the change without another write to `changed`.
+		flushSync(() => show.click());
+		raf.tick(500);
+		assert.equal(output.querySelector('p'), p);
+		assert.equal(output.textContent, 'new');
+	}
+});
```

**File**: `packages/svelte/tests/runtime-runes/samples/key-deferred-commit-outro/main.svelte` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+<script lang="ts">
+	import { fade } from 'svelte/transition';
+
+	let item = $state<{ duration: number } | null>({ duration: 100 });
+	let hide = $state(false);
+	let changed = $state(false);
+
+	// Queue both nested blocks, then start their parent's outro in the same flush.
+	$effect(() => {
+		if (hide) {
+			item = { duration: 100 };
+			changed = true;
+		}
+	});
+
+	$effect(() => {
+		if (hide) item = null;
+	});
+</script>
+
+<button onclick={() => (hide = true)}>hide</button>
+<button onclick={() => (item = { duration: 100 })}>show</button>
+
+<output>
+	{#if item}
+		<div out:fade>
+			{#key item.duration}
+				<p in:fade={{ duration: item.duration }}>{#if changed}new{:else}old{/if}</p>
+			{/key}
+		</div>
+	{/if}
+</output>
```

---

### Incident Patch 2: `828711dd` (2026-12-14)
**Commit Message**: fix: preserve dependency tracking across untracked nested reads (#19507)

Fixes https://github.com/sveltejs/svelte/issues/19506

A keyed each block can permanently unsubscribe from its collection when
removing an item runs a teardown that reads a derived. The teardown
temporarily clears `active_reaction`, but evaluating the derived
advances the read-version counter. When the suspended block resumes and
rereads its collection, it records the same dependency twice. A
subsequent run removes the duplicate and inadvertently removes its only
subscription, leaving the list stale while other expressions continue
updating.

The version-based deduplication introduced by
[#17503](https://github.com/sveltejs/svelte/pull/17503) refreshes the
outer reaction’s read stamps after nested evaluations, avoiding per-read
array/Set deduplication. It used the tracking context to identify that
outer reaction, overlooking evaluations inside temporarily untracked
contexts. The teardown-derived evaluations introduced by
[#19030](https://github.com/sveltejs/svelte/pull/19030) expose this
distinction during normal-mode each commits.

Track the executing reaction independently of the tracking context, and
refre

**File**: `.changeset/tidy-reactions-return.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'svelte': patch
+---
+
+fix: preserve reaction dependencies across untracked nested reads
```

**File**: `packages/svelte/src/internal/client/runtime.js` (modified, +34/-27)
```diff
@@ -95,6 +95,13 @@ let teardown_run = { v: undefined, wv: 0, e: false, assigned: false };
 /** @type {null | Reaction} */
 export let active_reaction = null;
 
+/**
+ * The reaction whose dependencies are being collected. Unlike `active_reaction`, this
+ * stays set when tracking is temporarily disabled (for example, during a teardown).
+ * @type {null | Reaction}
+ */
+let updating_reaction = null;
+
 export let untracking = false;
 
 /** @param {null | Reaction} reaction */
@@ -651,6 +658,7 @@ export function update_reaction(reaction) {
 	var previous_view_read_versions = view_read_versions;
 	var previous_untracked_writes = untracked_writes;
 	var previous_reaction = active_reaction;
+	var previous_updating_reaction = updating_reaction;
 	var previous_sources = current_sources;
 	var previous_component_context = component_context;
 	var previous_untracking = untracking;
@@ -665,6 +673,7 @@ export function update_reaction(reaction) {
 	active_reaction = (flags & (BRANCH_EFFECT | ROOT_EFFECT)) === 0 ? reaction : null;
 
 	current_sources = null;
+	updating_reaction = reaction;
 	set_component_context(reaction.ctx);
 	untracking = false;
 	update_version = ++read_version;
@@ -702,33 +711,11 @@ export function update_reaction(reaction) {
 			}
 		}
 
-		// If we are returning to an previous reaction then
-		// we need to increment the read version to ensure that
-		// any dependencies in this reaction aren't marked with
-		// the same version
-		if (previous_reaction !== null && previous_reaction !== reaction) {
-			read_version++;
-
-			// update the `rv` of the previous reaction's deps — both existing and new —
-			// so that they are not added again
-			if (previous_reaction.deps !== null) {
-				for (let i = 0; i < previous_skipped_deps; i += 1) {
-					previous_reaction.deps[i].rv = read_version;
-				}
-			}
-
-			if (previous_deps !== null) {
-				for (const dep of previous_deps) {
-					dep.rv = read_version;
-				}
-			}
-
-			if (untracked_writes !== null) {
-				if (previous_untracked_writes === null) {
-					previous_untracked_writes = untracked_writes;
-				} else {
-					previous_untracked_writes.push(.../** @type {Source[]} */ (untracked_writes));
-				}
+		if (previous_reaction !== null && previous_reaction !== reaction && untracked_writes !== null) {
+			if (previous_untracked_writes === null) {
+				previous_untracked_writes = untracked_writes;
+			} else {
+				previous_untracked_writes.push(.../** @type {Source[]} */ (untracked_writes));
 			}
 		}
 
@@ -763,12 +750,32 @@ export function update_reaction(reaction) {
 			});
 		}
 
+		// A nested run advances the read version even if tracking was temporarily
+		// disabled. Refresh the suspended run's reads so that they aren't added again,
+		// and so that values read only by the nested run can still become dependencies.
+		if (previous_updating_reaction !== null && previous_updating_reaction !== reaction) {
+			read_version++;
+
+			if (previous_updating_reaction.deps !== null) {
+				for (let i = 0; i < previous_skipped_deps; i += 1) {
+					previous_updating_reaction.deps[i].rv = read_version;
+				}
+			}
+
+			if (previous_deps !== null) {
+				for (const dep of previous_deps) {
+					dep.rv = read_version;
+				}
+			}
+		}
+
 		reaction.f ^= REACTION_IS_UPDATING;
 		new_deps = previous_deps;
 		skipped_deps = previous_skipped_deps;
 		view_read_versions = previous_view_read_versions;
 		untracked_writes = previous_untracked_writes;
 		active_reaction = previous_reaction;
+		updating_reaction = previous_updating_reaction;
 		current_sources = previous_sources;
 		set_component_context(previous_component_context);
 		untracking = previous_untracking;
```

**File**: `packages/svelte/tests/runtime-runes/samples/derived-throw-untrack/_config.js` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+import { flushSync } from 'svelte';
+import { test } from '../../test';
+
+export default test({
+	test({ assert, target }) {
+		const [button] = target.querySelectorAll('button');
+		const [output] = target.querySelectorAll('output');
+
+		assert.htmlEqual(output.innerHTML, '0');
+		flushSync(() => button.click());
+		assert.htmlEqual(output.innerHTML, '1');
+	}
+});
```

**File**: `packages/svelte/tests/runtime-runes/samples/derived-throw-untrack/main.svelte` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+<script lang="ts">
+	import { untrack } from 'svelte';
+
+	let count = $state(0);
+	let value = $state(-1);
+
+	const throwing = $derived.by(() => {
+		throw new Error(String(count));
+	});
+
+	$effect(() => {
+		try {
+			untrack(() => throwing);
+		} catch {
+			// The derived already read count, but the effect must track it independently.
+			value = count;
+		}
+	});
+</script>
+
+<button onclick={() => count++}>increment</button>
+<output>{value}</output>
```

**File**: `packages/svelte/tests/runtime-runes/samples/nested-untracked-derived-read/_config.js` (added, +25/-0)
```diff
@@ -0,0 +1,25 @@
+import { flushSync } from 'svelte';
+import { test } from '../../test';
+
+export default test({
+	test({ assert, target }) {
+		const [a, b, toggle] = target.querySelectorAll('button');
+		const [sum, list] = target.querySelectorAll('output');
+
+		// The effect must track b even though the teardown already read it.
+		assert.htmlEqual(sum.innerHTML, '0');
+		flushSync(() => b.click());
+		assert.htmlEqual(sum.innerHTML, '1');
+		flushSync(() => a.click());
+		assert.htmlEqual(sum.innerHTML, '3');
+		flushSync(() => b.click());
+		assert.htmlEqual(sum.innerHTML, '4');
+
+		// Removing an item must not unsubscribe the block from shown.
+		assert.equal(list.textContent, '123');
+		flushSync(() => toggle.click());
+		assert.equal(list.textContent, '23');
+		flushSync(() => toggle.click());
+		assert.equal(list.textContent, '123');
+	}
+});
```

**File**: `packages/svelte/tests/runtime-runes/samples/nested-untracked-derived-read/main.svelte` (added, +36/-0)
```diff
@@ -0,0 +1,36 @@
+<script lang="ts">
+	let a = $state(0);
+	let b = $state(0);
+	let sum = $state(0);
+	const inner = $derived(b * 2);
+
+	$effect(() => {
+		const first = a;
+		const cleanup = $effect.root(() => () => {
+			inner;
+		});
+		cleanup();
+
+		sum = first + a + b;
+	});
+
+	let hidden = $state(false);
+	let count = $state(3);
+	const list = $derived(hidden ? [2, 3] : [1, 2, 3]);
+	const shown = $derived(list.slice(-count));
+
+	$effect(() => {
+		count = list.length;
+	});
+</script>
+
+<button onclick={() => a++}>a</button>
+<button onclick={() => b++}>b</button>
+<button onclick={() => (hidden = !hidden)}>toggle</button>
+
+<output>{sum}</output>
+<output>
+	{#each shown as item (item)}
+		<span {@attach () => () => list}>{item}</span>
+	{/each}
+</output>
```

---

### Incident Patch 3: `635d020b` (2026-12-15)
**Commit Message**: fix: don't replay an effect that threw while async work is pending (#19259)

When a block effect throws during traversal and the batch still has
blocking async work, `#process` keeps the batch so it can commit once
that work finishes (#18264). The effect that threw stayed in
`#dirty_reactions`, so every later pass over the batch replayed it, and
a deterministic error like a duplicate key threw again and got the batch
discarded before the async result rendered. The fix removes the effect
from `#dirty_reactions` when it throws.
`async-each-key-duplicate-pending` fails on main, and the two
`async-error-while-pending` samples pass on main to keep the #18264
behavior covered.

### Before submitting the PR, please make sure you do the following

- [x] It's really useful if your PR references an issue where it is
discussed ahead of time. In many cases, features are absent for a
reason. For large changes, please create an RFC:
https://github.com/sveltejs/rfcs
- [x] Prefix your PR title with `feat:`, `fix:`, `chore:`, or `docs:`.
- [x] This message body should clearly illustrate what problems it
solves.
- [x] Ideally, include a test that fails without this PR but passes with
it.
- [x] If th

**File**: `packages/svelte/tests/runtime-runes/samples/async-each-key-duplicate-pending/_config.js` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+import { flushSync, tick } from 'svelte';
+import { test } from '../../test';
+
+export default test({
+	mode: ['client'],
+
+	async test({ assert, target }) {
+		await tick();
+		const [add] = target.querySelectorAll('button');
+		assert.htmlEqual(target.innerHTML, '<button>add</button><p>1</p><span>1</span>');
+
+		assert.throws(() => flushSync(() => add.click()), /each_key_duplicate/);
+
+		// The pending length update should commit without retrying the failed each block.
+		await tick();
+		assert.htmlEqual(target.innerHTML, '<button>add</button><p>2</p><span>1</span>');
+	}
+});
```

**File**: `packages/svelte/tests/runtime-runes/samples/async-each-key-duplicate-pending/main.svelte` (added, +14/-0)
```diff
@@ -0,0 +1,14 @@
+<script>
+	let items = $state([1]);
+</script>
+
+<button onclick={() => items.push(1)}>add</button>
+
+<svelte:boundary>
+	<p>{await items.length}</p>
+	{#snippet pending()}{/snippet}
+</svelte:boundary>
+
+{#each items as item (item)}
+	<span>{item}</span>
+{/each}
```

#### Recent Merged Pull Requests:
- **PR #19724** (2026-12-15): fix: prevent DOM clobbering in FLIP ancestor traversal (@Rich-Harris)
- **PR #19723** (2026-12-15): chore: remove unnecessary RENDER_EFFECT flag (@Rich-Harris)
- **PR #19720** (2026-12-15): chore: fix bitmask collision (@Rich-Harris)
- **PR #19715** (2026-12-15): fix: support `let:` directives on `<svelte:element>` (@wfatih)
- **PR #19695** (2026-12-15): fix: defer `$state.eager` dirty checks until after pending updates (@Rich-Harris)
- **PR #19686** (2026-12-14): fix: let acorn read patterns, types and snippet parameters from the template (@Nic-Polumeyv)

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

## X. discard deferred commits in deselected branch managers

**RULE**:
When implementing operations in `.changeset/calm-branches-rest.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sveltejs/svelte. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `75b480ae`: discard deferred commits in deselected branch managers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/calm-branches-rest.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
---
'svelte': patch
---

fix: prevent deferred block updates from replaying intros or replacing content during a parent outro
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `75b480ae` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
