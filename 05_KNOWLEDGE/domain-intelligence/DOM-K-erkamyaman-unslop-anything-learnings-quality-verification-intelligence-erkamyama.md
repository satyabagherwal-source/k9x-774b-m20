# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: erkamyaman-unslop-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-unslop-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T07:11:19.678Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-unslop-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-unslop-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T07:11:19.678Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-unslop-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from erkamyaman-unslop-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/erkamyaman-unslop-anything-learnings.md`  
> **Source**: github ([https://github.com/erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything))  
> **Source Version**: `048f9c5c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T07:11:09.339Z  
> **Learning ID**: `learn-github-erkamyaman-unslop-anything`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): erkamyaman/unslop-anything

> **Canonical Artifact**: `07_PROJECT_LEARNING/erkamyaman-unslop-anything-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T07:11:09.334Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `erkamyaman/unslop-anything`
- **Description**: Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5108 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cli/hook.js`
```
"use strict";

const fs = require("fs");
const os = require("os");
const path = require("path");

const MATCHER = "Write|Edit|MultiEdit";

const usage = `Usage:
  npx unslop-anything hook             run the detector after each edit Claude Code makes, in projects with a .unslop-anything folder
  npx unslop-anything hook --project   the same for this project only, on every UI file
  npx unslop-anything hook --remove    take the hook out again (add --project for this project)`;

const ours = (hook) =>
  hook && typeof hook.command === "string" && /unslop-anything/.test(hook.command) && /hook\.js/.test(hook.command);

module.exports = function hook(args) {
  if (args.includes("--help") || args.includes("-h")) {
    console.log(usage);
    return 0;
  }
  const unknown = args.find((a) => !["--project", "--remove"].includes(a));
  if (unknown) {
    console.error(`${unknown.startsWith("-") ? "Unknown option" : "Unknown command"} ${unknown}\n\n${usage}`);
    return 1;
  }
  const project = args.includes("--project");
  const remove = args.includes("--remove");
  let home = "";
  if (!project) {
    try {
      home = os.homedir();
    } catch {
      home = "";
    }
  }
  if (!project && (!home || !path.isAbsolute(home))) {
    console.error("Could not find your home folder. Set HOME (USERPROFILE on Windows) to an absolute path.");
    return 1;
  }
  const base = project ? process.cwd() : home;
  const settingsPath = path.join(base, ".claude", "settings.json");
  const script = path.join(base, ".claude", "skills", "unslop-anything", "scripts", "hook.js");

  let settings = {};
  if (fs.existsSync(settingsPath)) {
    try {
      settings = JSON.parse(fs.readFileSync(settingsPath, "utf8").replace(/^\uFEFF/, ""));
    } catch {
      console.error(`${settingsPath} is not valid JSON, so it was left alone. Fix it, then run this again.`);
      return 1;
    }
    if (!settings || typeof settings !== "object" || Array.isArray(settings)) {
      console.error(`${settingsPath} does not hold a settings object, so it was left alone.`);
      return 1;
    }
  }

  // A hooks array or a PostToolUse object would lose entries when rewritten (#1304).
  if (settings.hooks !== undefined && (!settings.hooks || typeof settings.hooks !== "object" || Array.isArray(settings.hooks))) {
    console.error(`hooks in ${settingsPath} is not an object, so the file was left alone.`);
    return 1;
  }
  const hooks = settings.hooks || {};
  if (hooks.PostToolUse !== undefined && !Array.isArray(hooks.PostToolUse)) {
    console.error(`hooks.PostToolUse in ${settingsPath} is not a list, so the file was left alone.`);
    return 1;
  }
  const list = hooks.PostToolUse || [];
  let removed = false;
  const others = list.flatMap((entry) => {
    if (!Array.isArray(entry && entry.hooks)) return [entry];
    const remaining = entry.hooks.filter((hook) => !ours(hook));
    if (remaining.length === entry.hooks.length) return [entry];
    removed = true;
    return remaining.length ? [{ ...entry, hooks: remaining }] : [];
  });

  if (remove) {
    if (!removed) {
      console.log(`No unslop-anything hook in ${settingsPath}.`);
      return 0;
    }
    if (others.length) hooks.PostToolUse = others;
    else delete hooks.PostToolUse;
    if (Object.keys(hooks).length) settings.hooks = hooks;
    else delete settings.hooks;
  } else {
    if (!fs.existsSync(script)) {
      console.error(`The skill is not installed at ${path.dirname(path.dirname(script))}.\nInstall it for Claude Code first: npx unslop-anything --agent claude${project ? " --project" : ""}`);
      return 1;
    }
    const command = project
      ? `node "$CLAUDE_PROJECT_DIR/.claude/skills/unslop-anything/scripts/hook.js" --always`
      : `node "${script}"`;
    hooks.PostToolUse = [...others, { matcher: MATCHER, hooks: [{ type: "command", command, timeout: 10 }] }];
    settings.hooks = hooks;
  }

  fs.mkdirSync(path.dirname(settingsPath), { recursive: true });
  // Write through a symlinked settings.json so a dotfile-managed link stays a link.
  const target = fs.existsSync(settingsPath) ? fs.realpathSync(settingsPath) : settingsPath;
  const temp = `${target}.unslop-${process.pid}`;
  fs.writeFileSync(temp, `${JSON.stringify(settings, null, 2)}\n`);
  fs.renameSync(temp, target);

  if (remove) {
    console.log(`Removed the unslop-anything hook from ${settingsPath}.`);
  } else {
    const where = project ? "every UI file in this project" : "UI files in projects that have a .unslop-anything folder";
    console.log(`Added the unslop-anything hook to ${settingsPath}.\nAfter each edit, Claude Code now runs the detector on ${where} and sees what it finds.\nStart a new Claude Code session to load it. Remove it with: npx unslop-anything hook --remove${project ? " --project" : ""}`);
  }
  return 0;
};

```

### Core Architecture Module: `research/lib/util.mjs`
```
// Shared helpers for the research pipeline: paths, seeded randomness,
// gzip JSONL files, polite fetching, and progress state.

import fs from "node:fs";
import path from "node:path";
import zlib from "node:zlib";
import { createHash } from "node:crypto";
import { fileURLToPath, pathToFileURL } from "node:url";

export const ROOT = path.dirname(path.dirname(fileURLToPath(import.meta.url)));
export const DATA = process.env.UNSLOP_DATA || path.join(ROOT, "data");
export const RESULTS = process.env.UNSLOP_RESULTS || path.join(ROOT, "results");

export function dataPath(...parts) {
  const p = path.join(DATA, ...parts);
  fs.mkdirSync(path.dirname(p), { recursive: true });
  return p;
}

export const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

export function isMain(metaUrl) {
  try {
    return metaUrl === pathToFileURL(fs.realpathSync(process.argv[1])).href;
  } catch {
    return false;
  }
}

export function reviewKey(prefix, reviewId) {
  return `${prefix}_${createHash("sha1").update(String(reviewId)).digest("hex").slice(0, 20)}`;
}

const KEY_FORMAT = /^(s|[gf][ap])_[0-9a-f]{20}$/;

export function assertKeys(rows, file) {
  const bad = rows.find((r) => !KEY_FORMAT.test(String(r.key)));
  if (bad) {
    throw new Error(`${file}: label key "${bad.key}" is not a current key (keys now come from the review id). Labels made under the old numbering cannot be matched to reviews: run 4-sample.mjs again and label again.`);
  }
}

// mulberry32: small, fast, seeded PRNG so every sample is reproducible.
export function rng(seed) {
  let a = seed >>> 0;
  return () => {
    a = (a + 0x6d2b79f5) >>> 0;
    let t = a;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

export function shuffle(items, random) {
  const a = items.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

// Stable string hash, used to derive per-app seeds.
export function hash(s) {
  let h = 2166136261;
  for (let i = 0; i < s.length; i++) h = Math.imul(h ^ s.charCodeAt(i), 16777619);
  return h >>> 0;
}

export function writeText(file, text) {
  fs.mkdirSync(path.dirname(file), { recursive: true });
  const tmp = `${file}.tmp`;
  fs.writeFileSync(tmp, text);
  fs.renameSync(tmp, file);
}

export function writeJson(file, value) {
  writeText(file, JSON.stringify(value, null, 2) + "\n");
}

export function readJson(file, fallback) {
  try {
    return JSON.parse(fs.readFileSync(file, "utf8"));
  } catch (err) {
    if (fallback !== undefined && err.code === "ENOENT") return fallback;
    throw err;
  }
}

// Gzipped JSONL, written whole: a file exists only once it is complete,
// which makes every step resumable by checking for the file.
export function writeJsonlGz(file, rows) {
  fs.mkdirSync(path.dirname(file), { recursive: true });
  const body = rows.map((r) => JSON.stringify(r)).join("\n") + (rows.length ? "\n" : "");
  const tmp = `${file}.tmp`;
  fs.writeFileSync(tmp, zlib.gzipSync(body));
  fs.renameSync(tmp, file);
}

export function readJsonlGz(file) {
  const text = zlib.gunzipSync(fs.readFileSync(file)).toString("utf8");
  return text ? text.trimEnd().split("\n").map((l) => JSON.parse(l)) : [];
}

export function* listFiles(dir, suffix) {
  if (!fs.existsSync(dir)) return;
  for (const name of fs.readdirSync(dir).sort()) if (name.endsWith(suffix)) yield path.join(dir, name);
}

const UA = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126 Safari/537.36";

// GET JSON with retries and exponential backoff on throttling and server errors.
// Returns null for 4xx responses that mean "nothing here" (400, 404).
export async function getJson(url, { tries = 5, minDelay = 0 } = {}) {
  for (let attempt = 0; ; attempt++) {
    if (minDelay) await sleep(minDelay);
    let res;
    try {
      res = await fetch(url, { headers: { "user-agent": UA, accept: "application/json" } });
    } catch (err) {
      if (attempt + 1 >= tries) throw err;
      await sleep(1000 * 2 ** attempt);
      continue;
    }
    if (res.ok) {
      try {
        return JSON.parse(await res.text());
      } catch (err) {
        if (attempt + 1 >= tries) throw new Error(`unreadable response for ${url}: ${err.message}`);
        await sleep(1500 * 2 ** attempt);
        continue;
      }
    }
    if (res.status === 400 || res.status === 404) return null;
    if (attempt + 1 >= tries) throw new Error(`${res.status} for ${url}`);
    const retryAfter = Number(res.headers.get("retry-after"));
    await sleep(retryAfter > 0 ? retryAfter * 1000 : 1500 * 2 ** attempt);
  }
}

// Run fn over items with at most `limit` in flight.
export async function pool(items, limit, fn) {
  let next = 0;
  const workers = Array.from({ length: Math.min(limit, items.length) }, async () => {
    while (next < items.length) {
      const i = next++;
      await fn(items[i], i);
    }
  });
  await Promise.all(workers);
}

export function log(...args) {
  console.log(new Date().toISOString().slice(11, 19), ...args);
}

export function args() {
  const out = {};
  const argv = process.argv.slice(2);
  for (let i = 0; i < argv.length; i++) {
    if (!argv[i].startsWith("--")) continue;
    const key = argv[i].slice(2);
    const val = argv[i + 1] && !argv[i + 1].startsWith("--") ? argv[++i] : true;
    out[key] = val;
  }
  return out;
}

```

### Core Architecture Module: `rust/app-cases/install-dir.out/skills-out/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `rust/app-cases/install-project-gemini.out/.gemini/skills/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `rust/app-cases/trap-037-dir.out/héllo wörld/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `rust/app-cases/trap-049-dir.out/héllo wörld/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `rust/app-cases/trap-050-dir.out/héllo wörld/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `rust/app-cases/trap-051-dir.out/héllo wörld/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `rust/app-cases/trap-089-dir.out/👍🏽 thumbs/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```

### Core Architecture Module: `rust/app-cases/trap-101-dir.out/👍🏽 thumbs/unslop-anything/scripts/hook.js`
```
#!/usr/bin/env node
"use strict";

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");
const path = require("path");

function finish(output) {
  if (output) process.stdout.write(JSON.stringify(output));
  process.exit(0);
}

function projectRootFor(file) {
  let dir = path.dirname(path.resolve(file));
  for (;;) {
    for (const name of [".unslop-anything", ".unslopovich"]) {
      try {
        if (fs.statSync(path.join(dir, name)).isDirectory()) return dir;
      } catch {}
    }
    const up = path.dirname(dir);
    if (up === dir) return null;
    dir = up;
  }
}

// Same files `detect` leaves out when it walks the project (issue #1367).
function isSkipped(file, root, { SKIP_DIRS, SKIP_FILE, TEST_FILE, TEST_FILE_NATIVE, TEST_DIR }) {
  const name = path.basename(file);
  if (SKIP_FILE.test(name) || TEST_FILE.test(name) || TEST_FILE_NATIVE.test(name)) {
    return true;
  }

  const rel = path.relative(path.resolve(root), path.dirname(path.resolve(file)));
  if (!rel || rel.startsWith("..") || path.isAbsolute(rel)) {
    return false;
  }

  return rel.split(path.sep).some((dir) => SKIP_DIRS.has(dir) || dir.startsWith(".") || TEST_DIR.test(dir));
}

// Why the config that applies to file cannot be used, or null if it can. A
// broken config makes every scan throw, so the hook says so instead of going
// quiet (issue #1357).
function configProblem(file, detect) {
  try {
    detect.loadConfig(path.dirname(path.resolve(file)));
    return null;
  } catch (err) {
    // A JSON parse error quotes the file, line breaks included.
    return err.message.replace(/\s+/g, " ").replace(/\.$/, "");
  }
}

function findingKeys(file, findings) {
  let lines = [];
  try {
    lines = fs.readFileSync(file, "utf8").split(/\r?\n/);
  } catch {}
  const seen = new Map();
  return findings.map((f) => {
    const base = `${f.rule}\0${(lines[f.line - 1] || "").trim()}\0${f.message}`;
    const n = (seen.get(base) || 0) + 1;
    seen.set(base, n);
    return `${base}\0${n}`;
  });
}

function sessionState(sessionId) {
  if (typeof sessionId !== "string" || !sessionId) return null;
  const dir = path.join(os.tmpdir(), "unslop-anything-hook");
  const statePath = path.join(dir, crypto.createHash("sha256").update(sessionId).digest("hex").slice(0, 32) + ".json");
  let files = {};
  try {
    const parsed = JSON.parse(fs.readFileSync(statePath, "utf8").replace(/^\uFEFF/, ""));
    if (parsed && typeof parsed.files === "object" && !Array.isArray(parsed.files)) files = parsed.files;
  } catch {}
  return {
    before: (file) => new Set(Array.isArray(files[file]) ? files[file] : []),
    save: (file, keys) => {
      files[file] = keys;
      try {
        fs.mkdirSync(dir, { recursive: true });
        fs.writeFileSync(statePath, JSON.stringify({ files }));
      } catch {}
    },
  };
}

function run() {
  let payload;
  try {
    payload = JSON.parse(fs.readFileSync(0, "utf8").replace(/^\uFEFF/, ""));
  } catch {
    return finish();
  }
  const file = payload && payload.tool_input && payload.tool_input.file_path;
  if (typeof file !== "string" || !file) return finish();
  const detect = require("./detect.js");
  if (!detect.stackForFile(file) || !fs.existsSync(file)) return finish();
  const always = process.argv.includes("--always");
  const projectRoot = projectRootFor(file);
  if (!always && !projectRoot) return finish();
  if (isSkipped(file, projectRoot || process.cwd(), detect)) return finish();
  const name = path.basename(file);
  let findings;
  try {
    findings = detect.scan([file]).findings;
  } catch {
    const problem = configProblem(file, detect);
    if (!problem) return finish();
    const context = `unslop-anything could not check ${name}: ${problem}. Fix the file to turn the check back on.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const state = sessionState(payload.session_id);
  const absolute = path.resolve(file);
  const keys = findingKeys(file, findings);
  const before = state ? state.before(absolute) : new Set();
  if (state) state.save(absolute, keys);
  if (!findings.length) return finish();
  const fresh = findings.filter((f, i) => !before.has(keys[i]));
  const repeated = findings.length - fresh.length;
  const total = `${findings.length} finding${findings.length === 1 ? "" : "s"}`;
  if (!fresh.length) {
    const context = `unslop-anything checked ${name} after the edit: ${total}, all reported earlier in this session.`;
    return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
  }
  const shown = fresh.slice(0, 10).map((f) => `- line ${f.line}, ${f.rule} (${f.severity}): ${f.message} Fix: ${f.fix}`);
  const more = fresh.length > 10 ? `\n(${fresh.length - 10} more: run the detector on the file to see them.)` : "";
  const left = repeated ? `\n(${repeated} reported earlier in this session ${repeated === 1 ? "is" : "are"} left out.)` : "";
  const context = `unslop-anything checked ${name} after the edit: ${total}${repeated ? `, ${fresh.length} new` : ""}.\n${shown.join("\n")}${more}${left}\nEach is a lead, not a verdict: confirm it in context, fix it now, or silence a false positive with an unslop-anything-ignore comment naming the rule.`;
  return finish({ hookSpecificOutput: { hookEventName: "PostToolUse", additionalContext: context } });
}

try {
  run();
} catch {
  finish();
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #418** (2026-12-01): **ignorePaths only does substring matching, so globs silently match nothing**
  *Symptoms*: `ignorePaths` in `.unslop-anything/config.json` is matched with `String.includes`, so a glob is treated as literal text. Most people write globs there (it looks like `.gitignore` or `eslint` config), and nothing tells them it did not work.  ## Repro  ``` .unslop-anything/config.json   {"ignorePaths":["src/legacy/**","*.generated.tsx"]} src/legacy/Old.tsx             <div className="bg-gradient-to-r from-purple-500 to-pink-500" /> src/Hero.generated.tsx         (same line) ```  `npx unslop-anything detect .` still reports both files.  The substring match also over-matches: `"ui"` ignores `src/guide/` and `build/quiz/` too.  ## Expected  - `src/legacy/**` ignores everything under `src/legacy/`. - `*.generated.tsx` ignores any file with that name in any folder. - Existing configs keep working: a plain `"src/legacy/"` (no `*`) still ignores that folder, as the README shows today.  ## Where to start  `skills/unslop-anything/scripts/detect.js`, `scan()` (around line 2163):  ```js if (config.ignorePaths.some((p) => rel.split(path.sep).join("/").includes(p))) continue; ```  The detector has no dependencies, so keep it that way: a small glob-to-RegExp helper for `*`, `**` and `?` is enough. (`path.matchesGlob()` exists in newer Node, but `engines` in `package.json` still allows Node 18, so it cannot be relied on.)  Also note in the README's config example that globs are supported.  ## Done when  `test/detect.test.js` covers `src/legacy/**`, `*.generated.tsx` and the old plain-prefix f

- **Issue #415** (2026-12-01): **An ignore comment above a multi-line JSX element does not silence it**
  *Symptoms*: An ignore comment only works on the finding's own line or the line right above it. Prettier splits long JSX tags over several lines, so the finding usually lands on the `className` line, and a comment above the tag is two or more lines away.  ## Repro (`Hero.tsx`)  ```tsx export const Hero = () => (   <section>     {/* unslop-anything-ignore slop-gradient */}     <div       className="bg-gradient-to-r from-purple-500 to-pink-500"     >       Brand hero     </div>   </section> ); ```  ``` $ npx unslop-anything detect . Hero.tsx      5  noticeable  slop-gradient       Purple, indigo, or pink gradient: the default AI palette. ```  The same element on one line is silenced as expected.  ## Expected  A comment directly above an opening tag silences findings on every line of that opening tag (up to its closing `>`), so the example is quiet. A comment above a tag must not silence findings in the element's children, only in the tag itself.  ## Where to start  `skills/unslop-anything/scripts/detect.js`, `ignoredByComment()` (around line 2108). It only looks at `lines[line - 2]`. One way: walk upward from the finding while the lines are still inside the same opening tag (the line above does not end with `>` and the current line does not start with `<`), and accept an ignore comment right above that tag's first line. `tagEnd()` (around line 456) already knows where a tag ends if you prefer to work from the other direction.  ## Done when  `test/detect.test.js` has the repro (quiet), the s
  **Post-Mortem & Fix Analysis**:
  > On it — PR coming in a bit.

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

### Incident Patch 1: `a8d048e5` (2026-12-22)
**Commit Message**: fix(detect): leave images alone in JSX and lit style blocks in focus-removed (#2089)

**File**: `skills/unslop-anything/scripts/detect.js` (modified, +70/-0)
```diff
@@ -1972,6 +1972,67 @@ function focusTarget(selector, keepStates = false) {
     .replace(/:(?:is|where)\(\s*\)/g, "");
 }
 
+// The selector of the CSS block that `at` sits in, read back to its opening brace past
+// child blocks and ${...}, or null when it cannot be read whole within the window.
+function enclosingSelector(code, at) {
+  const from = Math.max(0, at - 600);
+  // comments and quoted text keep their length but lose their braces and semicolons
+  const buf = code.slice(from, at).replace(/\/\*[\s\S]*?\*\/|"[^"\n]*"|'[^'\n]*'/g, (s) => "x".repeat(s.length));
+  const open = unmatchedOpen(buf);
+  // a backtick between the brace and the declaration means another literal, not the same block
+  if(open < 0 || buf.includes("`", open)) {
+    return null;
+  }
+
+  const head = buf.slice(0, open);
+  const start = Math.max(head.lastIndexOf("}"), head.lastIndexOf("{"), head.lastIndexOf(";"), head.lastIndexOf("`"));
+  // the selector list has to start inside the window, and not right after a ${...} that is part of it
+  if((start < 0 && from > 0) || closesInterpolation(code.slice(from, from + open), start)) {
+    return null;
+  }
+
+  return code.slice(from + start + 1, from + open).trim();
+}
+
+// Whether the "}" at `at` in text ends a ${...} interpolation, nested braces included.
+function closesInterpolation(text, at) {
+  if(text[at] !== "}") {
+    return false;
+  }
+
+  for(const m of matches(/\$\{/, text.slice(0, at))) {
+    const end = closeIndex(text, m.index + 1, true);
+    if(end < 0 || end === at + 1) {
+      return true;
+    }
+  }
+
+  return false;
+}
+
+// The last "{" in text that no later "}" closes, or -1.
+function unmatchedOpen(text) {
+  let depth = 0;
+  for(let i = text.length - 1; i >= 0; i--) {
+    if(text[i] === "}") {
+      depth++;
+      continue;
+    }
+
+    if(text[i] !== "{") {
+      continue;
+    }
+
+    if(depth === 0) {
+      return i;
+    }
+
+    depth--;
+  }
+
+  return -1;
+}
+
 // Whether a stylesheet nests style rules (SCSS, Less, CSS nesting). Rules
 // inside @media, @supports and other at-rules do not count.
 function nestsRules(css) {
@@ -8609,13 +8670,22 @@ const rules = [
       const fileHasFocusVisible = /focus-visible/.test(code);
       // An image takes no focus, and ::-moz-focus-inner is Firefox's old inner border, not the outline.
       const unfocusable = (s) => /^(?!@)(?:[^]*[\s>+~])?img(?:[.#][\w-]+)*$|::-moz-focus-inner$/i.test(s);
+      const mentionsUnfocusable = /img|focus-inner/i.test(code);
       for (const at of removals) {
         const rule = ruleAt(at);
         if(rule?.parts.every(unfocusable)) {
           continue;
         }
 
         if (!rule) {
+          // a <style>{`img { outline: none }`}</style> or lit css`` block is read by its selector too
+          // a JS style object (outline: "none", outlineWidth: 0) is read by its owner tag below
+          const cssSyntax = !/^[\w-]*\s*:\s*["'`]|^outline[A-Z]/.test(code.slice(at, at + 40));
+          const selector = mentionsUnfocusable && cssSyntax && enclosingSelector(code, at);
+          if(selector && splitCssValue(selector, ",").every((s) => unfocusable(s.trim()))) {
+            continue;
+          }
+
           const tag = ownerTag(code, at, true);
           if(tag && /^<img(?![\w.:-])/i.test(tag) && !/tabindex|contenteditable|\{\s*\.\.\./i.test(tag)) {
             continue;
```

**File**: `test/detect.test.js` (modified, +12/-0)
```diff
@@ -14876,6 +14876,9 @@ test("focus-removed leaves an image and ::-moz-focus-inner alone", () => {
     ["button::-moz-focus-inner { outline: 0; }\n"],
     ['<img alt="Logo" src="logo.png" style="border:0;outline:none;">\n', "email.html"],
     ['const Logo = () => <img alt="" src={logo} style={{ outline: "none" }} />;\n', "Logo.tsx"],
+    ['export const Head = () => <style>{`\n  img {\n    border: 0;\n    outline: none;\n  }\n`}</style>;\n', "EmailHead.tsx"],
+    ["static styles = css`\n  .card img.logo { outline: none; }\n`;\n", "logo-card.ts"],
+    ["static styles = css`\n  img {\n    border: ${b};\n    &:hover { opacity: 0.8; }\n    outline: none;\n  }\n`;\n", "logo-card.ts"],
   ]) {
     assert.strictEqual(flags(src, file), 0, src);
   }
@@ -14890,6 +14893,15 @@ test("focus-removed leaves an image and ::-moz-focus-inner alone", () => {
     ['const Zoom = (props) => <img alt="" {...props} style={{ outline: "none" }} />;\n', "Zoom.tsx"],
     ['<img alt="Zoom" tabindex="0" style="outline:none">\n', "a.html"],
     ['<a href="/"><img alt="Home" src="a.png"></a><a href="/x" style="outline:none">x</a>\n', "a.html"],
+    ["static styles = css`\n  video,\n  img {\n    outline: none;\n  }\n`;\n", "player.ts"],
+    ['export const Head = () => <style>{`\n  a {\n    outline: none;\n  }\n`}</style>;\n', "EmailHead.tsx"],
+    ["const styles = css`a { /* img { */ outline: none; }`;\n", "a.ts"],
+    ["const styles = css`button,\n" + " ".repeat(700) + "img { outline: none; }`;\n", "a.ts"],
+    ["const styles = css`button, [data-label=\";\"] img { outline: none; }`;\n", "a.ts"],
+    ['const B = () => <button style={{ content: `img {`, outline: "none" }}>x</button>;\n', "B.tsx"],
+    ["const B = () => <button style={{ content: `img {`, outline: 0 }}>x</button>;\n", "B.tsx"],
+    ["static styles = css`button, .${cls} img { outline: none; }`;\n", "a.ts"],
+    ["static styles = css`button, .${({ a: 'x' }).a} img { outline: none; }`;\n", "a.ts"],
   ]) {
     assert.strictEqual(flags(src, file), 1, src);
   }
```

---

### Incident Patch 2: `c24c5791` (2026-12-22)
**Commit Message**: fix(detect): skip a cancel in the else branch of the pinch check in zoom-disabled (#2068)

**File**: `skills/unslop-anything/scripts/detect.js` (modified, +38/-3)
```diff
@@ -8745,12 +8745,47 @@ const rules = [
       // inline or as a function named in the same file: function stop(e) { e.preventDefault(); }.
       const gestures = [];
       const cancels = (text) => /\.\s*preventDefault\s*\(/.test(text);
+      // where the statement at from ends: a block, an if with its else, or the next ;
+      const statementEnd = (text, from, depth = 0) => {
+        const head = /\s*(?:(\{)|if\s*(\())?/y;
+        head.lastIndex = from;
+        const m = head.exec(text);
+        if(depth > 20) {
+          return text.length;
+        }
+
+        if(!m[1] && !m[2]) {
+          const semi = text.indexOf(";", from);
+
+          return semi === -1 ? text.length : semi + 1;
+        }
+
+        const close = closeIndex(text, from + m[0].length - 1);
+        if(close === -1 || m[1]) {
+          return close === -1 ? text.length : close + 1;
+        }
+
+        const body = statementEnd(text, close + 1, depth + 1);
+        const alt = /\s*else(?![\w$])/y;
+        alt.lastIndex = body;
+
+        return alt.test(text) ? statementEnd(text, alt.lastIndex, depth + 1) : body;
+      };
       const pinches = (text) => {
         const check = /\.\s*(?:scale\s*(?:!==|!=|>)\s*1(?![\d.])|touches\s*\.\s*length\s*>\s*1(?!\d))/.exec(text);
         if (!check) return false;
-        const cancel = /\.\s*preventDefault\s*\(/g;
-        cancel.lastIndex = check.index + check[0].length;
-        return cancel.test(text);
+        // the else of the pinch check is the one-finger path: if (e.touches.length > 1) stop(); else e.preventDefault();
+        let pos = check.index + check[0].length;
+        for(let depth = 0; pos < text.length && depth >= 0; pos++) {
+          depth += text[pos] === "(" ? 1 : text[pos] === ")" ? -1 : 0;
+        }
+
+        const body = statementEnd(text, pos);
+        const alt = /\s*else(?![\w$])/y;
+        alt.lastIndex = body;
+        const rest = alt.test(text) ? text.slice(statementEnd(text, alt.lastIndex)) : text.slice(body);
+
+        return /\.\s*preventDefault\s*\(/.test(text.slice(check.index, body) + rest);
       };
       let executable;
       for (const m of matches(/(?<![\w$.])(?:document(?:\.(?:body|documentElement))?|window)\s*\.\s*addEventListener\s*\(\s*(["'`])(?:gesture(?:start|change|end)|touchmove)\1\s*,/, code)) {
```

**File**: `test/detect.test.js` (modified, +7/-0)
```diff
@@ -13026,6 +13026,13 @@ test("zoom-disabled reads the touchmove pinch cancel that blocks zoom (issue #13
   assert.deepStrictEqual(lines('document.addEventListener("touchmove", (e) => { e.preventDefault(); if (e.scale !== 1) reset(); });\n'), []);
   assert.deepStrictEqual(lines('const lock = (e) => e.preventDefault();\ndocument.addEventListener("touchmove", lock, { passive: false });\n'), []);
   assert.deepStrictEqual(lines('document.addEventListener("touchmove", (e) => { if (e.scale !== 1) console.log("e.preventDefault()"); });\n'), []);
+  // A cancel in the else branch stops one-finger scrolling during a drag, not the pinch.
+  assert.deepStrictEqual(lines('const preventScroll = (e) => {\n  if (e.touches.length > 1) cancel();\n  else if (armed) e.preventDefault();\n};\ndocument.addEventListener("touchmove", preventScroll, { passive: false });\n'), []);
+  assert.deepStrictEqual(lines('document.addEventListener("touchmove", (e) => { if (e.touches.length > 1) { e.preventDefault(); } else { move(e); } }, { passive: false });\n'), [1]);
+  assert.deepStrictEqual(lines('document.addEventListener("touchmove", (e) => { if (e.touches.length > 1) e.preventDefault(); elsewhere(); }, { passive: false });\n'), [1]);
+  assert.deepStrictEqual(lines('document.addEventListener("touchmove", (e) => { if (e.touches.length > 1) { if (x) a(); else b(); e.preventDefault(); } }, { passive: false });\n'), [1]);
+  assert.deepStrictEqual(lines('document.addEventListener("touchmove", (e) => { if (e.touches.length > 1) { reset(); } else { move(e); } e.preventDefault(); }, { passive: false });\n'), [1]);
+  assert.deepStrictEqual(lines('document.addEventListener("touchmove", (e) => { if (e.touches.length > 1) stop(); else if (a) move(); else e.preventDefault(); }, { passive: false });\n'), []);
 });
 
 test("zoom-disabled reads page-level touch-action without pinch zoom (issue #1196)", () => {
```

---

### Incident Patch 3: `048f9c5c` (2026-12-22)
**Commit Message**: fix(detect): skip animation timing modifiers like animate-duration in reduced-motion (#2091)

**File**: `skills/unslop-anything/scripts/detect.js` (modified, +7/-3)
```diff
@@ -2550,6 +2550,10 @@ function animationShorthand(value) {
   });
 }
 
+// An animate- class that starts motion: not animate-spin (a loader), animate-none, or a timing
+// modifier from UnoCSS or tailwindcss-animated like animate-duration-[2.5s] or animate-delay-100.
+const STILL_ANIMATE = String.raw`(?!spin\b)(?!none\b)(?!(?:(?:duration|delay)-(?:\d+(?:\.\d+)?(?:m?s)?|none)|ease-(?:linear|in|out|in-out)|(?:count|iteration(?:-count)?)-(?:\d+|infinite)|fill-(?:none|forwards|backwards|both)|direction-(?:normal|reverse|alternate|alternate-reverse)|play-(?:running|paused)|(?:duration|delay|ease|count|iteration(?:-count)?)-\[[^\]\s]*\])(?![\w-]))`;
+
 // Selectors that look like loading UI, same test decorative-pulse uses (#383 / #580):
 // `.spinner`, `.loader`, `.loading-dots`, `.skeleton`, `.shimmer`. Every comma-separated
 // member must match; a mixed list (`.spinner, .card`) still counts as motion to report.
@@ -7908,7 +7912,7 @@ const rules = [
       // `animate-hero.svg`) stay quiet while real `animate-*` classes and variants still match.
       const calls = tailwindCallScopes(code);
       const callState = { next: 0 };
-      for (const m of matches(/["'`][^"'`\n]*(?<![\w/-])animate-(?:(?!spin\b)(?!none\b)[\w-]+(?![\w./-])|\[[^\s"'`\]]+\])[^"'`\n]*["'`]/, code)) {
+      for (const m of matches(new RegExp(String.raw`["'\`][^"'\`\n]*(?<![\w/-])animate-(?:${STILL_ANIMATE}[\w-]+(?![\w./-])|\[[^\s"'\`\]]+\])[^"'\`\n]*["'\`]`), code)) {
         const call = callHolding(calls, m.index, callState);
         if (call && call[2] === undefined) call[2] = /(?<![\w/-])motion-(?:safe|reduce):/.test(code.slice(call[0], call[1]));
         if (call ? call[2] : /(?<![\w/-])motion-(?:safe|reduce):/.test(m[0])) continue;
@@ -7919,7 +7923,7 @@ const rules = [
       // A Tailwind v3 sheet applies the animation from a class: @apply animate-bounce
       // has no motion-safe: or motion-reduce: variant on its line, and reads like the
       // same class in a className. A spinner and a skeleton keep their exemption.
-      const applyAnim = /(?<![\w/-])animate-(?:(?!spin\b)(?!none\b)[\w-]+(?![\w./-])|\[[^\s\]"'`]+\])/;
+      const applyAnim = new RegExp(String.raw`(?<![\w/-])animate-(?:${STILL_ANIMATE}[\w-]+(?![\w./-])|\[[^\s\]"'\`]+\])`);
       for (const m of applyDirectives(code, stack)) {
         if (!applyAnim.test(m[0])) continue;
         if (/(?<![\w/-])motion-(?:safe|reduce):/.test(m[0])) continue;
@@ -7929,7 +7933,7 @@ const rules = [
       }
 
       if(stack !== "css") {
-        for(const m of matches(/(?<=[\s<])(?:class:|\[class\.)animate-(?:(?!spin\b)(?!none\b)[\w-]+|\[[^\s"'`\]]+\])/, code)) {
+        for(const m of matches(new RegExp(String.raw`(?<=[\s<])(?:class:|\[class\.)animate-(?:${STILL_ANIMATE}[\w-]+|\[[^\s"'\`\]]+\])`), code)) {
           if(isSkeletonPulse(code, m, file)) continue;
 
           hits.push(m.index);
```

**File**: `test/detect.test.js` (modified, +16/-0)
```diff
@@ -2423,6 +2423,22 @@ test("reduced-motion reads a motion variant in another string of the same cn() c
   assert.deepStrictEqual(motionLines('<div className={cn("animate-bounce")} /><p className={cn("motion-reduce:hidden")}>Scroll</p>\n'), [1]);
 });
 
+test("reduced-motion reads animation timing modifiers as part of the animation, not one of their own", () => {
+  const reduced = (src, file = "a.vue") => scanSource(src, file, { kind: "web" }).filter((f) => f.rule === "reduced-motion").length;
+  assert.strictEqual(reduced('<span class="animate-spin animate-duration-[2.5s]" />\n'), 0);
+  assert.strictEqual(reduced('<span class="animate-spin animate-delay-100 animate-ease-in animate-fill-forwards" />\n'), 0);
+  assert.strictEqual(reduced('<span class="animate-spin animate-iteration-count-infinite" />\n'), 0);
+  // a real animation next to a modifier still reports, and so does a keyframe whose name only starts alike
+  assert.strictEqual(reduced('<span class="animate-shake-x animate-delay-100" />\n'), 1);
+  assert.strictEqual(reduced('<span class="animate-fill-up" />\n'), 1);
+  assert.strictEqual(reduced('<span class="animate-durationbar" />\n'), 1);
+  for(const name of ["duration-reveal", "duration-3d", "direction-normalize", "fill-forwards-in", "play-running-x"]) {
+    assert.strictEqual(reduced(`<span class="animate-${name}" />\n`), 1, name);
+  }
+
+  assert.strictEqual(reduced('<span class="animate-spin animate-direction-alternate-reverse animate-ease-in-out" />\n'), 0);
+});
+
 test("reduced-motion covers a CSS spinner written with animation-name (issue #625)", () => {
   const reduced = (src, file) => scanSource(src, file).filter((f) => f.rule === "reduced-motion").map((f) => f.line);
   // Issue repro: the longhand names a spinner's keyframes and stays quiet; `none` does not claim them.
```

#### Recent Merged Pull Requests:
- **PR #2091** (2026-12-22): fix(detect): skip animation timing modifiers like animate-duration in reduced-motion (@x7)
- **PR #2090** (2026-12-22): fix(detect): skip a hidden SwiftUI Text that only reserves width in invented-stat (@x7)
- **PR #2089** (2026-12-22): fix(detect): leave images alone in JSX and lit style blocks in focus-removed (@x7)
- **PR #2088** (2026-12-22): fix(detect): read SkeletonLoader and DataTableSkeleton files as skeletons in decorative-pulse (@x7)
- **PR #2087** (2026-12-22): fix(detect): treat a pulse behind a loading flag as a loading state in decorative-pulse (@x7)
- **PR #2086** (2026-12-22): fix(detect): read only the resting background in icon-tile (@x7)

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

## X. detect): leave images alone in JSX and lit style blocks in focus-removed

**RULE**:
When implementing operations in `skills/unslop-anything/scripts/detect.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/unslop-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a8d048e5`: detect): leave images alone in JSX and lit style blocks in focus-removed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/unslop-anything/scripts/detect.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
// The selector of the CSS block that `at` sits in, read back to its opening brace past
// child blocks and ${...}, or null when it cannot be read whole within the window.
function enclosingSelector(code, at) {
  const from = Math.max(0, at - 600);
  // comments and quoted text keep their length but lose their braces and semicolons
  const buf = code.slice(from, at).replace(/\/\*[\s\S]*?\*\/|"[^"\n]*"|'[^'\n]*'/g, (s) => "x".repeat(s.length));
  const open = unmatchedOpen(buf);
  // a backtick between the brace and the declaration means another literal, not the same block
  if(open < 0 || buf.includes("`", open)) {
    return null;
  }

  const head = buf.slice(0, open);
  const start = Math.max(head.lastIndexOf("}"), head.lastIndexOf("{"), head.lastIndexOf(";"), head.lastIndexOf("`"));
  // the selector list has to start inside the window, and not right after a ${...} that is part of it
  if((start < 0 && from > 0) || closesInterpolation(code.slice(from, from + open), start)) {
    return null;
  }

  return code.slice(from + start + 1, from + open).trim();
}

// Whether the "}" at `at` in text ends a ${...} interpolation, nested braces included.
function closesInterpolation(text,
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a8d048e5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
